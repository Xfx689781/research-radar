# Research digest · 2026-12-02
<!-- {% raw %} -->

New papers posted from about 2026-12-01 to 2026-12-02 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[SCapyNetworks: a web server for single-cell transcriptomics data analysis pipeline for inferring gene regulatory networks](https://www.biorxiv.org/content/10.64898/2026.11.30.768344v1)** (Computational and systems biology): Single-cell experiments measure which genes are switched on in each individual cell, producing large, messy datasets. This paper describes SCapyNetworks, a tool that bundles the main steps of analysing such data, from cleaning it up to estimating which genes control which others, into one platform that is meant to be usable without heavy programming skills. The authors present its features, how it is built, and one representative use case.
- **[Ramsey theory for trees without amalgamation](https://arxiv.org/abs/2612.00253)** (Combinatorics): The paper studies a question about how unavoidable order appears when you colour the pieces of a very large, infinitely branching structure. It proves several general theorems about tree-shaped structures and applies them to the rational numbers and to the Rado graph, an infinite network of points. The text only summarises the main results at a high level, so the exact statements are not given here.
- **[Assessing the effect of biogeography on the evolutionary conservatism of species interactions](https://www.biorxiv.org/content/10.64898/2026.11.30.770173v1)** (Ecology and evolution): Scientists often see that closely related species tend to interact with the same partners, and they usually credit this to shared traits passed down through evolution. This paper points out that species can only interact if they live in the same places, and related species often live in similar places, so geography alone could create the same pattern. The authors built a statistical test that reshuffles species only within the same geographic area, and used it to check which observed patterns survive this control.

## Probability

### [Absorbing Empirical Strata for Interacting Particle Systems](https://arxiv.org/abs/2612.02435)
*Jean-Gabriel Attali* · `math.PR` · arXiv:2612.02435v1 · relevance 0.21

- **In one sentence**: The paper proves that, almost surely, the limiting spatial empirical profiles of finite-spin interacting particle systems evolve under the measure semigroup, yielding absorbing stationary strata, moving tunnels, and historic classes, with dynamical isolation results for Glauber–Ising and voter dynamics.
- **In plain words**: The paper studies large systems of simple units that each take one of a few states and change over time based on their neighbours, such as spins in a magnet or opinions in a voter model. It looks at the overall spatial pattern of states across the system and shows that, with probability one, the possible limiting patterns move in a predictable way under the system's averaged dynamics. Using this, the authors identify regions of pattern-space that trajectories cannot enter or leave at finite times, and apply this to the two-dimensional Ising magnet at low temperature and to the voter model.
- **Why it matters**: The results describe which large-scale patterns can persist or be reached in finite time, which is a structural question about how microscopic randomness shapes macroscopic behaviour. The text does not say how these findings bear on applications beyond the two models named, so connections to other areas are not established here.
- **Background needed**: - Interacting particle system: many units on a lattice, each with a small set of states, updating randomly according to neighbours.
- Empirical profile: the fraction of sites in each state across space, viewed as a limit of the actual configuration.
- Measure semigroup: the family of operators describing how probability distributions evolve in time under the dynamics.
- Glauber–Ising model: a model of magnetic spins on a grid that flip randomly; at low temperature it has two preferred ("pure") phases.
- Voter model: a simple opinion model where each site copies a random neighbour's opinion.
- Stationary stratum, tunnel, invariant sector: sets of patterns that are fixed points, transient paths, or sets the dynamics cannot leave, respectively.
- Topological entropy and pressure: measures of how many distinct configurations a system can support, from statistical mechanics and dynamics. · level: research-level

<details><summary>Original abstract</summary>

We prove a pathwise transport principle for spatial empirical profiles of finite-spin interacting particle systems: almost surely, empirical limit sets evolve under the measure semigroup. This yields absorbing stationary strata, moving empirical tunnels, and historic classes. When local observables evolve analytically under the measure semigroup, the associated pathwise macroscopic cores are dynamically isolated: they can neither be entered nor left at finite time. Under finite-time injectivity, this rigidity extends to complete empirical profiles: distinct tunnels cannot merge and stationary strata are dynamically isolated. For low-temperature two-dimensional Glauber--Ising dynamics, this gives three invariant sectors associated with the two pure empirical phases and their complement. The centered sector contains both a stationary coexistence stratum and a nonstationary Bernoulli tunnel which never reaches it at finite time. The centered core is equilibrium-null but has full topological entropy and full Ising pressure. We also obtain absorbing historic regions and analogous confined empirical tunnels for the voter model.

</details>

### [Elephant random walks and fractional Brownian motions](https://arxiv.org/abs/2612.01525)
*Yuzaburo Nakano* · `math.PR` · arXiv:2612.01525v1 · relevance 0.15

- **In one sentence**: The paper gives sufficient conditions under which the scaling limit of nearest-neighbor elephant random walks is a Gaussian Volterra process, and shows that suitable parameter choices yield fractional Brownian motion and Riemann–Liouville fractional Brownian motion with Hurst parameter H > 1/2.
- **In plain words**: This paper studies a simple random walk in which each step tends to copy the direction of a randomly chosen earlier step, so the walker has a long memory of its past. The authors ask which smooth random curves appear when such walks are viewed at large scales and squeezed to a continuous path. They give conditions under which the limit is a known family of random curves, and show that with a suitable choice of parameters the limits are fractional Brownian motion and a related variant.
- **Why it matters**: Long-memory random paths appear in modelling settings where past behaviour keeps influencing the future, such as some physical and economic time series. Connecting a simple, interpretable walk with these standard limiting processes may help explain where such memory comes from; the text does not address specific applications, so the wider relevance is a reasonable expectation rather than a stated result.
- **Background needed**: - Random walk: a path made of repeated random steps; its large-scale limit is often a continuous random curve.
- Elephant random walk: a walk where each new step repeats or reverses a randomly chosen past step, with a parameter controlling how strongly the past is remembered.
- Gaussian process: a random curve whose joint behaviour is bell-curve (normal) distributed.
- Brownian motion: the basic continuous random curve; fractional Brownian motion generalises it with a Hurst parameter H controlling roughness and memory (H > 1/2 means positive long-range dependence).
- Volterra process: a process built as a weighted sum of past noise, with a kernel that encodes memory.
- Scaling limit: the continuous curve obtained by rescaling time and space of a discrete walk. · level: research-level

<details><summary>Original abstract</summary>

We investigate what class of Gaussian processes appears as the scaling limit of nearest-neighbor elephant random walks (ERWs), and consider the problem of how to obtain a long-range memory Gaussian process as the limiting process. We provide a set of sufficient conditions for the scaling limit of nearest-neighbor ERWs to be a Gaussian Volterra process. As an application, we show that nearest-neighbor ERWs with an appropriate choice of parameters scale to a fractional Brownian motion and the Riemann--Liouville fractional Brownian motion with Hurst parameter $H>1/2$.

</details>

## Differential geometry

### [Ricci flow from Reshetnyak surfaces](https://arxiv.org/abs/2612.02291)
*Marco Flaim, Andoni Royo Abrego* · `math.DG` · arXiv:2612.02291v1 · relevance 0.27

- **In one sentence**: The paper proves existence and uniqueness of Ricci flow starting from compact Reshetnyak surfaces (surfaces with bounded integral curvature), extending earlier results for Alexandrov surfaces by combining the Topping–Yin construction with Chen–Li convergence results and an a priori estimate from monotonicity of the L^1 norm of scalar curvature.
- **In plain words**: This paper studies a smoothing process called Ricci flow, which gradually reshapes a curved surface, and asks whether it can start from a rougher kind of surface than before. These "Reshetnyak surfaces" are allowed to have curvature that is only controlled on average, not pointwise, and they arise as limits of ordinary smooth surfaces. The authors show that the flow exists and is unique in this setting, building on earlier work for a related class called Alexandrov surfaces.
- **Why it matters**: It extends the reach of Ricci flow, a central tool in geometry, to less regular surfaces that appear as limits of smooth ones. The text does not say more about its wider impact, so the significance beyond this extension is unclear from the text alone.
- **Background needed**: - Ricci flow: a process that evolves a metric (the rule for measuring distances) on a surface so its curvature smooths out over time.
- Curvature: how strongly a surface bends; here measured as a total or average amount rather than at each point.
- Alexandrov surface: a surface whose curvature is bounded below or above in a synthetic (distance-based) sense, without needing smoothness.
- Reshetnyak surface: a more general class, with bounded integral curvature (the total curvature in any region is controlled), containing Alexandrov surfaces.
- Radon measure: a generalized way of assigning "amount of curvature" to regions, including concentrated amounts at points.
- L^1 norm of scalar curvature: the average absolute size of curvature over the surface, used here as a monitored quantity.
- A priori estimate: a bound derived in advance that keeps the flow from blowing up, enabling existence arguments. · level: research-level

<details><summary>Original abstract</summary>

Reshetnyak surfaces, or Alexandrov surfaces with bounded integral curvature, are a natural generalization of Alexandrov surfaces with curvature bounded below or above, and they arise as limits of Riemannian surfaces with uniformly bounded integral curvature. In this paper, we address the existence and uniqueness of Ricci flow starting from compact Reshetnyak surfaces, thereby extending previous results on Alexandrov surfaces. We combine the construction of Topping--Yin for Ricci flows from general Radon measures with recent convergence results for Reshetnyak surfaces by Chen--Li, and use the monotonicity of the $L^1$ norm of the scalar curvature along Ricci flow to obtain the main a priori estimate.

</details>

### [Morse Index and Multiplicity One in One-Parameter Anisotropic Min--Max Theory](https://arxiv.org/abs/2612.00891)
*Xiaoxiang Jiao, Wenduo Zou* · `math.DG` · arXiv:2612.00891v1 · relevance 0.12

- **In one sentence**: The paper proves that every smooth even elliptic integrand on a closed Riemannian three-manifold admits a closed embedded minimal surface of Morse index at most one, and that for a generic (residual) class of integrands the first anisotropic width is realized by a two-sided surface with multiplicity one and Morse index exactly one.
- **In plain words**: The paper studies special surfaces that are "as flat as possible" in a space with a directional rule for measuring area, which generalizes the ordinary notion of soap-film-like surfaces. The authors show that such a surface always exists in a fairly simple form, and that for most choices of the rule, the surface found by their min-max construction appears once and is as stable as possible.</plain>
<parameter name="why">Minimal surfaces and their Morse index are central tools in the geometry of three-dimensional spaces, and the Morse index counts how many independent ways a surface can be deformed to reduce area. Results like this, which pin down index and multiplicity, feed into the broader min-max program; the text does not itself indicate further applications, so the wider impact is uncertain.</plain>
<parameter name="background">- Riemannian three-manifold: a curved three-dimensional space with a rule for measuring lengths.
- Minimal surface: a surface that is locally area-minimizing, like a soap film, with zero mean curvature.
- Elliptic integrand: a generalized way of measuring area that depends on the direction of the surface's tangent plane; "even" means it treats a surface and its orientation reversal the same.
- Anisotropic: direction-dependent, as opposed to isotropic (the same in all directions).
- Min-max theory: a method of finding minimal surfaces by sweeping a family of surfaces through space and tracking the largest area along the sweep.
- Morse index: the number of independent directions in which a surface can be perturbed to decrease area; index one means it is "nearly stable."
- Multiplicity one: the surface is produced once, not as multiple overlapping copies.
- Residual set: a set that is large in the Baire-category sense, meaning "generic" or true for most choices.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Let $(M^3,g)$ be a closed Riemannian three-manifold. We prove that every smooth even elliptic integrand $\Phi$ admits a nonempty smooth closed embedded $\Phi$-minimal surface of Morse index at most one. For a residual set of smooth elliptic integrands, we also show that the first anisotropic width is realized by a smooth closed embedded two-sided boundary with multiplicity one and Morse index exactly one. Our proof is based on the min--max theory for prescribed anisotropic mean curvature. We establish compactness theorems for surfaces of bounded Morse index and develop interpolation and deformation results that preserve uniform mass-ratio bounds. We also prove a bumpy integrand theorem and use prescribed anisotropic mean curvature surfaces to obtain multiplicity one. Finally, we establish the exact Morse index by ruling out stability of the surface realizing the first width.

</details>

## Partial differential equations

### [Notes on Eigenvalue Problems Associated with a Wave Equation on Open Domains](https://arxiv.org/abs/2612.01808)
*Jeffrey W. Banks, William D. Henshaw, Ngan Le et al.* · `math.NA` · arXiv:2612.01808v1 · relevance 0.19

- **In one sentence**: A short note studying eigenvalue problems for the wave equation on open (unbounded) domains, their truncated bounded versions with radiation boundary conditions, and discrete finite-difference analogues, together with energy decay estimates.
- **In plain words**: This note looks at the natural vibration "modes" of waves spreading out into unbounded space, such as sound or light radiating into the air, and at how those modes behave when the space is cut off for computer simulation. The author reports that some continuous versions of the problem have no finite eigenvalues, while their computer approximations always do. The text also gives energy estimates indicating that waves generally lose energy on open domains, so the eigenvalues tend to lie in one half of the complex plane.
- **Why it matters**: Understanding these eigenvalues helps explain whether numerical schemes for the wave equation stay stable and why the WaveHoltz method for Helmholtz problems converges. The text does not go beyond these points, so its wider practical impact is not established here.
- **Background needed**: - Wave equation: a PDE describing how waves such as sound or light propagate in time.
- Eigenvalue problem: finding special frequencies or modes for which the solution keeps its shape while oscillating.
- Open or unbounded domain: a region extending to infinity, so waves can escape rather than reflect back.
- Sommerfeld radiation condition: a far-field requirement that outgoing waves move away from the source, not inward.
- Absorbing / radiation boundary conditions: artificial conditions placed on a truncated computational boundary so waves leave the simulated box with minimal reflection.
- Finite difference approximation: replacing derivatives with differences on a grid to get a computable discrete system.
- Energy estimate: a bound on how the total energy of a solution changes over time, used to judge stability.
- Complex plane: eigenvalues are complex numbers; "half of the plane" refers to a restriction on their real and imaginary parts.
- Helmholtz problem: a time-independent wave equation for steady oscillation at a fixed frequency. · level: research-level

<details><summary>Original abstract</summary>

This note contains a brief discussion of eigenvalue problems associated with the wave equation on open domains. These eigenvalue problems play an important role in understanding the stability of numerical schemes for solving the wave equation, as well as the convergence theory of the WaveHoltz algorithm for solving Helmholtz problems. We consider continuous problems on infinite or semi-infinite domains subject to a far-field condition such as the Sommerfeld radiation condition. For numerical simulations, unbounded domains are often truncated using absorbing boundary conditions (ABCs) or radiation boundary conditions (RBCs). Thus, we also consider associated eigenvalue problems for these bounded domains subject to RBCs, and their discrete counterparts using finite difference approximations. Some of the continuous problems are shown to have no finite eigenvalues whereas the discrete versions always have eigenvalues. Energy estimates for the wave equation on domains with open boundaries are also given. These estimates show that the energy generally decays for problems on open domains, and for problems on bounded domains with RBCs. This implies that, in general, the eigenvalues are expected to lie in a certain half of the complex plane.

</details>

### [Partial segregation of arbitrary order: regularity and free boundaries](https://arxiv.org/abs/2612.01239)
*Lorenzo Giaretto, Nicola Soave* · `math.AP` · arXiv:2612.01239v1 · relevance 0.17

- **In one sentence**: This paper studies energy-minimizing configurations of R^d-valued functions under partial segregation constraints (at most k-1 components positive at each point), proving sharp free-boundary structure for d=k, Hölder regularity below the threshold 3/4 for k=4 in the plane, and new branching and singular-point phenomena for (d,k)=(4,3).
- **In plain words**: The paper looks at several substances (or populations) that must spread out in space while keeping their interfaces as short and smooth as possible, with the rule that at any point only some of them may be present. The authors ask how smooth the boundaries between these regions can be when the number of substances and the space dimension change. They prove results for several cases, including a sharp description of boundary structure in general dimensions and a smoothness bound for four substances in the plane, and they find a configuration where a boundary splits into branches.
- **Why it matters**: Segregation problems connect pure analysis of PDEs with models of competing populations and phase separation, so the regularity results matter for the theory itself. The text does not say how the results would be used outside this area, so any wider application is uncertain.
- **Background needed**: - Dirichlet energy: a measure of how much a function changes from place to place; minimizers are the smoothest-possible arrangements under constraints.
- Segregation problem: several vector-valued components compete, and their supports are kept (nearly) disjoint, producing sharp interfaces.
- Partial segregation: at most k-1 of the d components may be nonzero at any point, a weaker constraint than total segregation (k=2).
- Hölder regularity C^{0,α}: a quantified smoothness; larger α means smoother. The paper's threshold is 3/4.
- Free boundary: the interface between regions where components are positive and where they are zero.
- Blow-up limit and homogeneous profile: zooming in on a singular point to see the simplest model behavior there.
- Branching point: a place where a single interface splits into several. · level: research-level

<details><summary>Original abstract</summary>

We consider nonnegative $\mathbf{R}^d$-valued configurations minimizing the Dirichlet energy under partial segregation constraints, which allow at most $k-1$ components to be positive at each point. Previous studies of optimal regularity and free-boundary structure have focused on the cases $k=2$ (total segregation) and $d=k=3$ (three-component partial segregation). In this paper, we investigate how more general choices of $d$ and $k$ affect the optimal regularity of minimizing configurations and the structure of their free boundaries, establishing general results and identifying new phenomena in selected cases. For $d=k$, we prove a sharp structure theorem for the free boundary in arbitrary space dimension. For $k=4$ in the plane, we establish H\"older regularity for every exponent below the sharp threshold $3/4$, for all $d\ge4$, and prove $C^{0,3/4}$ regularity when $d=4$. Thus, the four-component problem has the same optimal regularity as the three-component case; the key point is that energy minimality now excludes the homogeneous profile with the lowest admissible degree, in contrast to what happens for $k=2$ or $k=3$. Finally, for $(d,k)=(4,3)$, we show that a one-dimensional blow-up limit does not imply regularity of the free boundary, and describe the possible behaviors at singular points. We also construct an extremal configuration with a branching point, a further new phenomenon in segregation problems.

</details>

## Harmonic analysis

### [Dimension-free estimates for Stein's maximal functions](https://arxiv.org/abs/2612.00719)
*Panwang Wang, Xudong Nie* · `math.CA` · arXiv:2612.00719v1 · relevance 0.25

- **In one sentence**: The paper proves dimension-free L^p bounds for Stein's maximal functions M^α on R^d for 3/2 < p ≤ 2 and Re α > (3−d)/2, with constants independent of the dimension d ≥ 3.
- **In plain words**: The paper studies a way of averaging a function over spheres of growing size, a tool from analysis that measures how well an averaged picture stays bounded. The main question is whether the size of the bound can be kept under control as the number of dimensions grows, instead of getting worse with each added dimension. The authors show that, for a certain range of exponents p and parameter α, the bound holds with a constant that does not depend explicitly on the dimension.
- **Why it matters**: Estimates that do not degrade as dimension increases matter in harmonic analysis and related areas such as high-dimensional probability and geometry, where many-dimensional problems are common. The text itself does not describe specific applications, so any wider connection is uncertain from this excerpt alone.
- **Background needed**: - Maximal function: an operator that takes the largest average of a function over a family of shrinking or growing regions around each point.
- Stein's maximal function M^α: a family of such averages over spheres, weighted by a complex parameter α; the real part of α controls how strongly the weighting acts.
- L^p norm: a way of measuring the size of a function; L^p bounds say the output is no larger than a fixed multiple of the input in this measure.
- Dimension-free estimate: a bound whose constant does not blow up as the space gets more dimensions.
- The exponent range 3/2 < p ≤ 2 and the condition Re α > (3−d)/2 define where the result holds. · level: research-level

<details><summary>Original abstract</summary>

We mainly study the dimension-free $L^p$-inequalities of Stein's maximal functions ${M}^{\alpha}$. We prove that there is a constant $C_{p,\alpha}$ such that $$ \left\|{M}^{\alpha}f\right\|_{L^p(\mathbb{R}^{d})}\leq C_{p,\alpha}\|f\|_{L^p(\mathbb{R}^{d})} $$ for $3/2<p\leq2$, ${\rm{Re}}\,\alpha>\frac{3-d}{2}$, where $C_{p,\alpha}$ is a constant which may depend on $p$ and $\alpha$, but not explicitly on the dimension $d\geq3$.

</details>

### [Sharp logarithmic bounds and endpoint estimates for multilinear rough singular integral operators](https://arxiv.org/abs/2612.01785)
*Xi Cen* · `math.CA` · arXiv:2612.01785v1 · relevance 0.14

- **In one sentence**: The paper settles the remaining range of logarithmic-power bounds for multilinear rough singular integral operators and their maximal truncations, including a single-L^1 endpoint estimate on the real line, with matching lower bounds.
- **In plain words**: The paper studies a family of averaging-type operators that take several input functions, combine them through a kernel with mean-zero (cancellation) structure, and ask how well they map between function spaces. It finds the exact logarithmic extra factor needed for these maps to hold, and shows that without that factor they can fail, sometimes even for kernels that are only slightly more than integrable. It also handles an endpoint case where one input is only in L^1, which had been posed as an open question.
- **Why it matters**: The work pins down sharp conditions (an L log L requirement on the kernel) for estimates that the text says were previously open in part, and it comes with matching lower bounds that show the conditions cannot be weakened. Its relevance beyond harmonic analysis specialists is not stated in the text, so broader connections are unclear.
- **Background needed**: - Singular integral operators: averaging operators with a kernel whose integral is zero over the sphere (the "mean-zero" condition), acting like a generalized Hilbert transform.
- Rough kernels: the kernel Omega is only assumed to be integrable on the sphere, not smooth.
- Multilinear: the operator takes several functions at once, and Holder-type exponents 1/p = sum of 1/p_i link the input and output spaces.
- L^p spaces: function classes measuring size; L^infinity bounded functions, L^1 integrable functions, weak L^{p,infinity} a slightly weaker size notion.
- L log L: a mild extra integrability condition, slightly stronger than L^1.
- Maximal truncation: taking the supremum of truncated averages over scales.
- BMO: bounded mean oscillation, a function class between L^infinity-type and unbounded behavior.
- Fourier decay and square functions: standard tools for splitting a function into frequency pieces and controlling their sum. · level: research-level

<details><summary>Original abstract</summary>

We resolve the remaining range of the logarithmic-power question of Dosidis, Park, and Slav\'ikov\'a~\Fullcite[Trans. Amer. Math. Soc., 2026, (1.16)]{DPS}. For arbitrary $m\ge2$ and $d\ge1$, we establish $\prod_{i=1}^m L^{p_i}\to L^p$ estimates for the principal-value multilinear rough singular integral operator $T_\Omega$ and its classical maximal truncation $T_\Omega^{*}$ under the mean-zero condition on $\Omega\in L\log L(\Sph^{md-1})$, where $1<p_i\le\infty$, $1\le p<\infty$, and $1/p=\sum_{i=1}^m1/p_i$. We obtain matching quantitative lower bounds and show that for $p<1$ even weak boundedness can fail for a fixed kernel belonging to every $L(\log L)^A$, $A\ge0$. For a fixed continuous odd kernel, the principal-value and maximal truncated operators fail the bound $(L^\infty)^m\to\BMO$. We also resolve the single-$L^1$ problem for these operators posed by Honz\'ik~\Fullcite[2026, Section~5]{Honzik} on the real line, establishing $L^1\times\prod_{i=2}^m L^{p_i}\to L^{p,\infty}$ for bounded mean-zero kernels with $1<p_i\le\infty$ $(i\ge2)$ and $1/p=1+\sum_{i=2}^m1/p_i$. At $p=1$, the sharp condition is again $L\log L$. Radial square-function averaging and local Fourier decay reduce the frequency sum to one logarithm. For the weak endpoint, cancellation-weighted logarithmic Fourier sampling combines modes of equal total frequency to obtain summable decay away from the bad intervals.

</details>

## Complex analysis

### [Face-Constraint Independence, a Hall Criterion, and the Combinatorial Immersion C_{g-1} -> C_g for Hyperelliptic Surfaces of Arbitrary Genus](https://arxiv.org/abs/2612.02288)
*Armando Rodado Amaris* · `math.GT` · arXiv:2612.02288v1 · relevance 0.11

- **In one sentence**: The paper extends Delaunay realizability for hyperelliptic Riemann surfaces from genus two to all genera g ≥ 2, reducing realizability to a strict Hall-type matching condition on a dual triangulation and giving a combinatorial immersion between the strata of genus g−1 and g.
- **In plain words**: The paper studies which pattern-like combinatorial diagrams can be realized as the geometry of a hyperelliptic surface, a special kind of curved surface with symmetry, and extends earlier results from genus two to every genus. The main claims are that a diagram is realizable exactly when a certain matching condition holds on its dual triangulation, and that diagrams in one genus can be built from those in the genus below by inserting chords. The text also reports a cell decomposition for genus 2 and 3 that reproduces known orbifold Euler characteristics, and says some counting and Hall-condition instances were checked in the Lean 4 proof assistant.
- **Why it matters**: It is a specialist result in moduli of Riemann surfaces, offering a combinatorial handle on a space that is usually studied with algebraic or analytic tools. Its wider significance is unclear from the text alone, and the claims are stated as proved in the paper rather than checked independently here.
- **Background needed**: - Riemann surface: a one-dimensional complex shape, here studied with its geometry.
- Hyperelliptic surface: a surface with a symmetry (a two-to-one map to a sphere) whose branch points are the Weierstrass points.
- Delaunay decomposition: a way of cutting a surface into triangles/cells determined by its metric, dual to a planar graph.
- Circle-pattern realizability: whether a graph can be drawn with circles meeting at prescribed angles.
- Hall condition / perfect fractional matching: a counting criterion for pairing up vertices with edges; here used as the test for realizability.
- Moduli space stratum and orbifold Euler characteristic: invariants describing the size and shape of the space of such surfaces.
- Lean 4: a proof assistant used to machine-check mathematical statements. · level: research-level

<details><summary>Original abstract</summary>

We extend the Delaunay realizability theory of hyperelliptic Riemann surfaces, developed in genus two in the author's thesis and in companion papers, to every genus g >= 2. The Weierstrass points of a hyperelliptic surface of genus g give a Delaunay decomposition of the quotient sphere, which has 2g+2 cone points of angle pi; it is dual to a planar graph G, and its realizability is governed by Springborn's circle-pattern system. We prove: (i) the face inequalities of this system follow from the vertex equations and positivity, by one Euler-characteristic argument valid in every genus and at every level of degeneracy; (ii) hence G is realizable if and only if its dual triangulation has a strictly positive fractional perfect matching, which by Berge's theorem on regularizable graphs is a strict Hall condition, with a bipartite exception exactly at the degenerate levels where all vertex degrees are even; (iii) a realization theorem identifying the solutions with the Delaunay decompositions of hyperelliptic surfaces with respect to their Weierstrass points, and a homeomorphism between the solution polytope and the realization space; (iv) a combinatorial immersion C_{g-1} -> C_g by chord insertion, with an exact criterion, through a demand-weighted Hall theorem, for which chords lift a realizable solution; and (v) a parity criterion for one-step vertex expansions: the graphs with no realizable expansion are exactly the realizable 4-regular ones, which generalizes the exceptional graph CE(160) of the thesis. A computation of the resulting cell decomposition of the hyperelliptic locus in genus 2 and 3 recovers the orbifold Euler characteristics -1/240 and -1/672 and the rational cohomology. The genus-2 and genus-3 instances of the counting lemma and of the Hall criterion are verified in Lean 4.

</details>

### [Cyclic functions in polydiscs and balls via free polynomials and Fourier spectral smoothness](https://arxiv.org/abs/2612.00397)
*Evgeny Abakumov, Nikolai Nikolski* · `math.FA` · arXiv:2612.00397v1 · relevance 0.10

- **In one sentence**: The paper studies cyclicity (whether a function's multiples by polynomials can approximate every function in a given space) for holomorphic functions on Reinhardt domains in several complex variables, using free polynomials, Fourier spectra, and weighted Drury–Arveson spaces on ℓ^{p'}-balls.
- **In plain words**: The paper asks when a function on a certain kind of multi-dimensional complex region is "cyclic," meaning that by multiplying it by polynomials and taking limits one can build up every function in a given family of spaces. The authors show that, for a product of special functions called free functions, having no zeros in the region is enough for this property in a broad class of spaces. In a second part, they study a family of weighted spaces on balls and find, for one generator and a certain range of parameters, that a function is cyclic exactly when it has no zeros on the closed ball.
- **Why it matters**: The results give a precise criterion (absence of zeros) for a fundamental structural property in function spaces, extending classical one-variable results to several variables and to non-Hilbert settings such as weighted ℓ^p spaces. The text does not state wider applications, so its connections beyond operator and function theory are uncertain.
- **Background needed**: - Holomorphic function: a complex-valued function that is differentiable in the complex sense, here of several complex variables.
- Reinhardt domain: a region in complex space that is unchanged when each coordinate is rotated independently; polydiscs and ℓ^p-balls are examples.
- Cyclic function: a function f in a space such that the closure of {p·f : p a polynomial} is the whole space; intuitively, f generates the entire space by multiplication.
- Non-vanishing condition: cyclicity requires that f has no zeros in the domain, which is a necessary condition.
- Banach space / reflexive space: complete normed vector spaces; reflexive ones have a particular duality property used in the norm-cyclicity result.
- Fourier–Bohr transform: encoding a power series by its coefficients, with the "spectrum" being the set of exponents where coefficients are nonzero.
- Drury–Arveson space: a standard reproducing-kernel space of holomorphic functions on the unit ball, here weighted and on ℓ^{p'}-balls.
- Wiener algebra: the algebra of power series whose coefficients are absolutely summable. · level: research-level

<details><summary>Original abstract</summary>

We study cyclicity in Banach spaces $BX$ of holomorphic functions on Reinhardt domains, obtained as Fourier--Bohr transforms of invariant sequence lattices $X$. Our framework extends beyond the Hilbert space setting and includes weighted $\ell^p$ spaces for arbitrary $p$. Non-vanishing in the domain is a necessary condition for cyclicity. In the first part, we introduce the Wiener algebra $W(\Omega)$ of absolutely bounded power series over a complete Reinhardt domain $\Omega \subset \mathbb{C}^N$ and show that, unlike the classical case of the polydisc $\mathbb{D}^N$, it is non-separable for domains with strictly convex modulus image (e.g. $\ell^p$-balls, $1<p<\infty$); this is why we work with its polynomially generated subalgebra $W_0(\Omega)$. We define free functions and free polynomials, characterize free polynomials in terms of the Fourier spectrum and the arguments of the coefficients, and discuss the dependence of this property on $\Omega$. We prove that for a finite product of free functions non-vanishing in $\Omega$ is also sufficient for the weak cyclicity in $W(\Omega)$, and hence for the norm cyclicity in reflexive spaces $BX \supset W_0(\Omega)$, in particular in weighted Hardy-type spaces of the polydisc. In the second part, we consider the weighted Drury--Arveson spaces $\mathfrak{D}^p_s$ on $\ell^{p'}$-balls and their ``spectral subalgebras'' generated by monomials from a restricted subgroup of $\mathbb{Z}_+^N$. In the one-generator case, we identify such a subalgebra with a one-variable weighted space and obtain an explicit range of parameters in which it is a Banach algebra of functions extending continuously to the boundary, so that a function is cyclic if and only if it has no zeros on the closed ball. The same reduction transfers known results on Bergman, Dirichlet and Korenblum-type spaces of the disc to subspaces of $\mathfrak{D}^p_s$.

</details>

## Operator algebras and spectral theory

### [Cotype $2$ for Hardy quotients of noncommutative $L^1$-spaces](https://arxiv.org/abs/2612.01294)
*Yi Gao, Jinghao Huang, Ran Xu et al.* · `math.OA` · arXiv:2612.01294v1 · relevance 0.26

- **In one sentence**: The paper proves that Hardy quotients L^1(M)/H^1(M) attached to any subdiagonal algebra in an arbitrary von Neumann algebra have cotype 2, answering questions of Randrianantoanina (1998) and Pisier and Xu (2003).
- **In plain words**: This paper is about a kind of quotient space built from noncommutative integration theory, the quantum analogue of measuring the size of functions. The authors show that a specific geometric property, called cotype 2, holds for these quotient spaces in full generality. Two open questions posed by earlier researchers are answered as a result.
- **Why it matters**: The work settles questions that specialists had posed in 1998 and 2003, so it closes a known gap in the theory. The text does not say more about wider applications, so its reach beyond operator algebra theory is unclear.
- **Background needed**: - Von Neumann algebra: a large algebra of bounded operators on a Hilbert space, serving as the quantum analogue of a space of measurable functions.
- Noncommutative L^1-space: a space of integrable "functions" in this quantum setting, where the order of multiplication matters.
- Subdiagonal algebra: a subalgebra with a special triangular-like structure, used to define Hardy spaces in this setting.
- Hardy space H^1: the subspace of analytic-type elements inside L^1; the Hardy quotient is L^1 modulo H^1.
- Cotype 2: a Banach space geometry condition, roughly saying the space is not too "spread out" in an averaged sense; it is a measure of how far a space is from containing very large cube-like structures. · level: research-level

<details><summary>Original abstract</summary>

We prove that for every subdiagonal algebra in an arbitrary von Neumann algebra $M$, the associated Hardy quotient $L^1(M)/H^1(M)$ has cotype $2$. This answers questions posed by Randrianantoanina (1998) and by Pisier and Xu (2003).

</details>

### [Solidity and ultrapowers of tracial von Neumann algebras](https://arxiv.org/abs/2612.01201)
*Xinyan Cao* · `math.OA` · arXiv:2612.01201v1 · relevance 0.22

- **In one sentence**: The paper studies solidity and semisolidity of II_1 factors and tracial von Neumann algebras, their behavior under free ultrapowers, and the spectral-gap and orbit-closure properties of nonamenable subfactors inside solid factors.
- **In plain words**: This is about a class of infinite-dimensional algebras of symmetric operators, called von Neumann algebras, that are studied through a notion of "solidity" (roughly, how well the algebra's nonamenable pieces can be told apart from its tame ones). The authors show that several such notions do not change when one passes to an ultrapower, a limiting construction built from a free ultrafilter. They also prove some structural results about nonamenable subalgebras sitting inside solid algebras, and build a non-solid example with a special irreducibility property.
- **Why it matters**: The results clarify how solidity and its variants relate under ultrapowers, which is a central technical tool in this area of operator algebra theory. The text does not indicate wider applications beyond this subfield, so its broader significance is uncertain from the abstract alone.
- **Background needed**: - Von Neumann algebra: a self-adjoint algebra of bounded operators on a Hilbert space, the operator-algebra analogue of a ring of measurable functions.
- II_1 factor: a von Neumann algebra with trivial center and a finite trace, behaving like a "continuous" finite-dimensional matrix algebra.
- Tracial: equipped with a trace, a linear way of assigning sizes to operators.
- Amenable vs. nonamenable: an amenable algebra is "tame" (close to averaging-friendly structures); nonamenable ones are "wild".
- Solid: an algebra is solid if the relative commutant of any diffuse subalgebra inside it is amenable.
- Ultrapower: a limit construction over a free ultrafilter on the natural numbers, used to build new algebras from sequences of old ones.
- Subfactor, irreducibility, spectral gap: a subalgebra that is itself a factor; irreducibility means it has no nontrivial commutant inside the ultrapower; spectral gap is a rigidity property of the unitary group. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we first prove that a type $\mathrm{II}_1$ factor is solid if and only if it is $\omega$-solid for any free ultrafilter $\omega$ on $\N$. We also prove that semisolidity and $\omega$-semisolidity are equivalent for tracial von Neumann algebras. Among $\mathrm{II}_1$ factors with separable predual, we show that unitary orbits of embeddings of nonamenable factors into solid factors are closed in the pointwise $\|\cdot\|_2$-topology and that every unital nonamenable subfactor of a solid factor has weak spectral gap. Finally, we construct a non-solid type $\mathrm{II}_1$ factor $M$ such that for every nonzero projection $p\in M$, each irreducible nonamenable subfactor of $pMp$ remains irreducible in $(pMp)^\omega$.

</details>

## Algebra

### [Stable wildness and tame quotients of free metabelian Lie algebras](https://arxiv.org/abs/2612.01590)
*Alexei G. Miasnikov, Ivan P. Shestakov* · `math.RA` · arXiv:2612.01590v1 · relevance 0.17

- **In one sentence**: The paper defines a homomorphism from IA automorphisms of the free metabelian Lie algebra to the exterior square of its abelianization, uses it to detect wild automorphisms and to classify the quotient by tame ones for rank at least five, and relates this to lifting to free solvable Lie algebras of derived length three.
- **In plain words**: The paper studies symmetries (automorphisms) of a particular algebraic structure built from n generators, the free metabelian Lie algebra. Some symmetries can be built step by step from simple elementary moves ("tame" ones), while others cannot; the author attaches to each symmetry an algebraic invariant that tells these apart. The invariant is shown to vanish on tame symmetries and to be nonzero on some known examples, and the paper states that it also obstructs lifting symmetries to a larger, more complicated structure.
- **Why it matters**: The question of which symmetries of these algebras are tame has been a long-standing focus in combinatorial algebra, and the paper claims a complete answer for the quotient of IA automorphisms when n is at least 5, together with explicit examples. Its wider significance beyond this specialist area is not established by the text.
- **Background needed**: - Lie algebra: a vector space with an antisymmetric bracket operation satisfying the Jacobi identity; a free Lie algebra is the most general one generated by given symbols.
- Metabelian: the commutator of commutators vanishes, a mild form of solvability.
- Automorphism: a structure-preserving bijection from an algebra to itself; IA automorphisms act trivially on the abelianization.
- Tame vs. wild: tame automorphisms are compositions of elementary ones; wild ones are not.
- Exterior square: a standard linear-algebra construction of antisymmetric pairs from a vector space.
- Fox calculus and K_1: algebraic tools (derivative-like matrices and a K-theory group) used to define the invariant.
- Derived length: how many nested layers of commutators are needed before the algebra becomes abelian. · level: research-level

<details><summary>Original abstract</summary>

Let $M_n$ be the free metabelian Lie algebra of rank $n$ over a field $F$, and let $V=M_n/M_n'$. To every IA automorphism $\varphi$ of $M_n$ we attach an element $\omega(\varphi)\in\Lambda_F^2V$: the trace of a relative $K_1$ class of a noncommutative Fox Jacobian whose coefficient algebra has square-zero commutator ideal. The map $\omega$ is a $GL(V)$-equivariant homomorphism, vanishes on tame automorphisms, and is compatible with adjoining free generators. Consequently the cubic Chein automorphism $w\mapsto w+[[t,z],w]$, fixing the other free generators, is stably wild for every $n\geq 3$, and so is the four-variable Lie analogue of Anick's automorphism. An exponential automorphism $exp(\operatorname{ad}m)$ has invariant $-(n-1)m_2$, where $m_2$ is the quadratic component of $m$. For $n\geq 5$, explicit finite commutator identities together with Umirbaev's generation theorem show that $\omega$ identifies the quotient of IA automorphisms by tame IA automorphisms with $(\Lambda_F^2V,+)$; in particular, $exp(\operatorname{ad}m)$ is then tame exactly when $(n-1)m_2=0$. In every rank, an automorphism is stably tame if and only if $\omega$ vanishes on its IA part; for $n\geq 5$ every primitive element of $M_n$ is tame, whereas some primitive systems of $n-1$ elements are not. For free Lie algebras and free metabelian groups the analogous invariants vanish identically, and $\omega$ obstructs lifting automorphisms of $M_n$ already to the free solvable Lie algebra of derived length three; for $n\geq 5$, an automorphism of $M_n$ lifts to that algebra if and only if it is tame. Finally, for $n\geq 4$ we approximate the cubic Chein automorphism to every finite degree by words of eight elementary automorphisms, all fixing $t$ and $z$. All results hold over arbitrary fields.

</details>

### [Brauer's problem 21](https://arxiv.org/abs/2612.02126)
*Xiang Fan* · `math.GR` · arXiv:2612.02126v1 · relevance 0.14

- **In one sentence**: The paper gives an explicit bound on the order of defect groups of a block of a finite group in terms of its number of ordinary irreducible characters (answering Brauer's Problem 21), and proves the Hethelyi–Külshammer lower bound of 2√(p−1) characters for p-blocks of positive defect when p ≥ 14401.</one_liner>
<parameter name="plain">This is research in abstract algebra about the symmetries of finite groups, which are collections of rearrangements of a finite set. The authors study "blocks," which are pieces a group splits into when viewed modulo a prime p, and ask how big a certain hidden subgroup (the defect group) can be if you know how many basic symmetry patterns (characters) the block contains. They give an explicit size limit answering a question Richard Brauer posed, and prove a conjectured lower bound on the number of such patterns for large primes.
- **Why it matters**: Brauer's questions have shaped modular representation theory for decades, so an explicit answer to one of them is a substantive result within the field. The text does not show connections beyond group theory, so any wider application is unclear from this text alone.
- **Background needed**: - Finite group: a group with finitely many elements, e.g. symmetries of a polyhedron or permutations of a set.
- Prime p and modular representation theory: studying how a group acts on vectors when arithmetic is done modulo a prime.
- Block: an indecomposable piece of the group algebra modulo p; blocks partition the group's representation structure.
- Ordinary irreducible character: a basic "fingerprint" of a group's symmetry pattern (a function on the group); the simplest building blocks of its representations.
- Defect group: a Sylow-type subgroup attached to a block that measures how far the block is from being simple; its order is the key quantity bounded here.
- Brauer's problems: a list of open questions posed by Richard Brauer in 1963 that guided the field.
- Quasisimple group and primitive linear group: specific classes of group structures used as building blocks in the proof. · level: research-level

<details><summary>Original abstract</summary>

For a block of a finite group, we bound the order of its defect groups explicitly in terms of the number of its ordinary irreducible characters, answering Brauer's Problem~21. We also establish the H\'ethelyi--K\"ulshammer conjecture for $p\geqslant14401$: every $p$-block of positive defect contains at least $2\sqrt{p-1}$ ordinary irreducible characters. The proof uses primitive linear groups and blocks of quasisimple groups.

</details>

## Representation theory

### [On the structure of simple and Verma modules for the tetrahedron small quantum group](https://arxiv.org/abs/2612.00259)
*Juan David Ferreira, Agust\'in Garc\'ia Iglesias* · `math.QA` · arXiv:2612.00259v1 · relevance 0.16

- **In one sentence**: The paper computes simple and Verma module structure, Hilbert series, characters and blocks for the small quantum group of the tetrahedron rack (a 72-dimensional Nichols algebra over F_4 ⋊ C_6), and shows a weight permutation is induced by a braided autoequivalence.
- **In plain words**: The paper studies the basic building blocks (irreducible "simple" pieces) of a particular algebraic structure called a small quantum group, built from a small combinatorial object called the tetrahedron rack. The authors count and describe its 56 simple pieces, find that their size profiles are symmetric when read in both directions, and sort the larger Verma pieces into groups called blocks. They also show that a certain rearrangement of labels comes from a symmetry of the surrounding category.
- **Why it matters**: The text presents this as a detailed computational case study, with GAP code offered so the method can be reused on other examples. Its connection to wider questions in quantum algebra and tensor categories is stated in the abstract, but the text does not say how far the results reach beyond this one example.
- **Background needed**: - Representation theory: studying an algebra by how it acts on vector spaces; a "simple module" is an irreducible piece that cannot be broken down further.
- Verma module: a standard large module built from a highest weight, used as a building block for the others.
- Character and Hilbert series: generating functions that record the dimensions of graded pieces of a module.
- Block: a group of modules that are linked to each other and cannot be separated in the category.
- Nichols algebra and rack: an algebra built from a set with a symmetry-type operation (here the tetrahedron rack); the "small quantum group" is a finite-dimensional quantum-type algebra derived from it.
- Braided autoequivalence: a structure-preserving self-map of a braided tensor category, which respects the braiding (a way of swapping objects).
- GAP: a computer algebra system used for the calculations. · level: research-level

<details><summary>Original abstract</summary>

We study the irreducible representations of the small quantum group attached to the tetrahedron rack, namely the Drinfeld double of the bosonization of the $72$-dimensional Nichols algebra $\mathfrak{B}(\operatorname{Aff}(4,\omega),-1)$ over $G=\mathbb{F}_4\rtimes C_6$. We compute the dimensions, Hilbert series and graded characters of its $56$ simple modules and show that all the Hilbert series are palindromic. We express the characters of the Verma modules as $\mathbb{Z}_{\ge0}[q^{-1}]$-combinations of shifted irreducible characters, which yields the blocks of the representation category. Finally, we show that the permutation of the weights sending the top weight of each simple module to its bottom weight is induced by a braided autoequivalence of the category of $\mathrm{D}(\Bbbk G)$-modules. Along the way we survey the algebraic framework, propose a systematic approach to these computations, and provide GAP algorithms that can be applied to other examples.

</details>

### [Classification of spherical nilcones](https://arxiv.org/abs/2612.01908)
*Eric Yen-Yo Chen* · `math.RT` · arXiv:2612.01908v1 · relevance 0.10

- **In one sentence**: The paper determines, for a semisimple group G' acting irreducibly on V and G = G'·G_m, exactly when the nilcone N(V) is a spherical G-variety.
- **In plain words**: The paper studies a geometric object called the nilcone, built from a symmetry group acting on a vector space. It asks when this object is "spherical," meaning its symmetry is as tame as possible, with a dense orbit for a Borel subgroup (a maximal solvable subgroup). The authors state that they settle this question completely, giving a classification of the cases.
- **Why it matters**: The authors say the question is motivated by automorphic period computations in relative Langlands duality, a major research program linking number theory and symmetry. The excerpt gives no further detail on how the classification is used there, so the connection is a stated motivation rather than a shown result.
- **Background needed**: - Semisimple group: a symmetry group built from simple pieces, such as rotations and transformations of spaces.
- Irreducible representation: a basic way such a group acts on a vector space, with no smaller invariant subspace.
- Nilcone: the set of vectors in V whose orbit under the group has the "nilpotent" property, a cone-shaped subvariety.
- Spherical variety: a space with a group action that has a dense orbit of a Borel subgroup; a measure of how simple the symmetry is.
- Relative Langlands duality: a research program relating symmetries of number-theoretic objects to dual symmetry groups. · level: research-level

<details><summary>Original abstract</summary>

Let $G'$ be a semisimple group over $\mathbf{C}$, $V$ an irreducible representation of $G'$, and $G = G' \cdot \mathbf{G}_m$, with $\mathbf{G}_m$ acting on $V$ by scalars. Motivated by automorphic period computations in relative Langlands duality, we determine when the nilcone $\mathcal{N}(V)$ is a spherical $G$-variety.

</details>

## Number theory

### [Moments of the number of integral points on quadratic twists of elliptic curves](https://arxiv.org/abs/2612.01601)
*Seokhyun Choi* · `math.NT` · arXiv:2612.01601v1 · relevance 0.21

- **In one sentence**: The paper studies moments (averages of powers) of the number of integral points on the quadratic twists of a fixed rational elliptic curve, showing the analytic rank one contribution to each fixed moment vanishes in the limit, unconditionally for curves without rational 2-torsion and for the full family under Goldfeld's conjecture.
- **In plain words**: The paper looks at a family of curves built from one fixed curve by rescaling it with a number D, and asks how many whole-number solutions these curves have on average. It shows that the part of that average coming from curves with the most "free" rational directions (analytic rank one) shrinks to zero, under stated conditions. It also gives estimates for counting solutions within ranges of size.
- **Why it matters**: Counting points on families of elliptic curves is a central theme in number theory, and results about averages over whole families bear on questions about how often curves have rank one or higher. The text does not say more about wider applications, so the broader significance is unclear from this summary alone.
- **Background needed**: - Elliptic curve: the set of solutions to a cubic equation y^2 = x^3 + Ax + B, which forms a group and can be studied with number theory.
- Integral points: solutions where both x and y are whole numbers.
- Quadratic twist: a related curve obtained by rescaling the equation with a number D; here E_D is defined by y^2 = x^3 + D^2 A x + D^3 B.
- Rank: the number of independent rational solutions in a suitable sense; analytic rank is a value computed from an L-function, used as a proxy.
- Moments: averages of a quantity raised to a fixed power (first moment is the ordinary average, second moment involves squares, and so on).
- Rational 2-torsion: points of order two with rational coordinates, a special case excluded in the first result.
- Goldfeld's conjecture: a widely believed statement that most quadratic twists have analytic rank zero or one, used here as an assumption. · level: research-level

<details><summary>Original abstract</summary>

We study moments of the number of integral points on the quadratic twists $E_D : y^2=x^3+D^2Ax+D^3B$ of a fixed elliptic curve $E:y^2=x^3+Ax+B$ over $\mathbb{Q}$. Excluding rational $2$-torsion points, we prove that the analytic rank one contribution to every fixed moment tends to zero. Under Goldfeld's conjecture, we prove the same conclusion over the full family. We also estimate moments of the number of integral points in prescribed height ranges.

</details>

### [L-functions from nothing](https://arxiv.org/abs/2612.02193)
*Andrew R. Booker, Andrew V. Sutherland* · `math.NT` · arXiv:2612.02193v1 · relevance 0.17

- **In one sentence**: The paper refines the Farmer–Koutsoliotas–Lemurell method for enumerating L-functions of abelian surfaces over Q with small conductor, giving a complete list under standard conjectures for conductors up to 1500 and partial results up to 3125, including a proof that exactly two isogeny classes of modular abelian surfaces have good reduction outside {7}.</one_liner>
<parameter name="plain">The paper is about building a catalogue of certain mathematical objects, called L-functions, that are linked to two-dimensional shapes defined by polynomial equations with rational coefficients. The authors improve an existing search method so that it can list all such objects whose "conductor" (a number measuring how badly the shape behaves at primes) is at most 1500. For some larger conductors, up to 3125, they get only partial lists.
- **Why it matters**: Cataloguing these objects tests conjectures that tie them to modular forms, and the text reports one concrete result: exactly two such surfaces have good reduction outside the prime 7. The text does not say how far this goes beyond the specific cases listed, so its wider significance is best judged by specialists.
- **Background needed**: - L-function: a function built from an infinite sum over integers, encoding arithmetic data about an algebraic object.
- Abelian surface: a two-dimensional geometric object (a higher-dimensional analogue of a torus) defined by equations with rational coefficients.
- Conductor: an integer that measures how much an object's arithmetic departs from being "nice" at each prime; small conductor means a simpler object.
- Good reduction outside a set of primes: the object is well-behaved at every prime not in that set.
- Isogeny class: a group of objects that are related by maps preserving their basic arithmetic structure; counting classes counts essentially distinct objects.
- Modular: the object corresponds to a modular form, a highly symmetric function on the complex plane.
- Standard conjectures: widely believed but unproven statements that the enumeration relies on for its completeness claims. · level: research-level

<details><summary>Original abstract</summary>

We make several improvements to the method of Farmer, Koutsoliotas, and Lemurell for enumerating L-functions associated to abelian surfaces over Q of small conductor. Subject to standard conjectures, we provide a complete enumeration for all conductors N <= 1500, and partial results for some N as large as 3125. In particular, we prove that there are exactly two isogeny classes of modular abelian surfaces with good reduction outside of {7}.

</details>

## Algebraic geometry

### [Finite generation of Cox rings of Kontsevich spaces of rational quartics](https://arxiv.org/abs/2612.02266)
*Alex Massarenti* · `math.AG` · arXiv:2612.02266v1 · relevance 0.20

- **In one sentence**: The paper proves that the Cox ring of the Kontsevich moduli space of degree-4 rational curves in P^r is finitely generated for every r ≥ 1, by showing these spaces are of Fano type (Mori dream spaces with log terminal total coordinate spaces).
- **In plain words**: The paper studies a geometric space whose points parametrize rational curves of degree 4 sitting inside projective space of dimension r. It asks whether a certain algebraic object attached to that space, its Cox ring, can be described by a finite list of generators. The authors show that it can, for every dimension r, by proving the space has a special "Fano type" structure.
- **Why it matters**: Finite generation of Cox rings is a central question for deciding whether a space behaves well under standard tools of birational geometry, such as running a Mori program. The text is short and gives only the main statement, so it does not show what further consequences follow or how the methods extend beyond quartic curves.
- **Background needed**: - Moduli space of stable maps (Kontsevich space): a space whose points are maps from curves of a given genus and degree into a target space; here genus 0, degree 4, target P^r.
- Projective space P^r: the space of lines through the origin in r+1 dimensions, a standard model for geometry.
- Cox ring: an algebraic ring that records all the divisors (combinations of hypersurfaces) on a space at once; finite generation means a finite list of building blocks suffices.
- Mori dream space: a space whose birational behaviour is well controlled because its Cox ring is finitely generated.
- Fano type and log terminal singularities: conditions on how mild the singularities are and how positive the canonical class is; they imply finite generation. · level: research-level

<details><summary>Original abstract</summary>

We prove that the Cox ring of the Kontsevich moduli space $\overline M_{0,0}(\mathbb{P}^r,4)$ is finitely generated for every $r\ge1$. More precisely, these spaces are of Fano type; that is, they are Mori dream spaces and their total coordinate spaces have log terminal singularities.

</details>

### [The categorical Hilbert square and the two double EPW sextics of a Gushel-Mukai fourfold](https://arxiv.org/abs/2612.00526)
*Lucas Li Bassi* · `math.AG` · arXiv:2612.00526v1 · relevance 0.17

- **In one sentence**: The paper shows that the derived category of each smooth double EPW sextic attached to an ordinary Gushel-Mukai fourfold is equivalent to the categorical Hilbert square of the fourfold's Kuznetsov component, realizes these covers as moduli spaces of stable objects, and constructs an untwisted Fourier-Mukai equivalence between the two sides for suitable stability conditions.
- **In plain words**: The paper studies a certain four-dimensional shape (a Gushel-Mukai fourfold, a type of algebraic variety defined by polynomial equations) and two related higher-dimensional spaces, called double EPW sextics, that are built from it. The authors show that the way these related spaces can be described by their "categories of objects" matches a construction called the categorical Hilbert square. They also describe each of these spaces as a family of stable objects, and for some special cases they find a transformation between the two spaces that is different from one already known.
- **Why it matters**: Equivalences between derived categories are a central way mathematicians test whether two geometric objects are "the same" from a homological viewpoint, so a new explicit equivalence for discriminant-twenty fourfolds is of interest to specialists in this area. The text does not say how this connects to applications outside algebraic geometry, so beyond that field the impact is unclear.
- **Background needed**: - Algebraic variety: a space cut out by polynomial equations; a fourfold is a complex dimension-four version.
- Derived category: a large algebraic bookkeeping structure that records the objects and maps of a variety; two varieties with equivalent derived categories share many hidden properties.
- Fourier-Mukai equivalence: a standard kind of transformation between derived categories, defined by a kernel object.
- Gushel-Mukai fourfold and Kuznetsov component: a specific class of fourfolds and a piece of its derived category that carries most of its interesting structure.
- EPW sextic: a special hyperkähler (symplectic, highly symmetric) variety; the double version is a double cover of it.
- Moduli space of stable objects: a parameter space whose points are stable objects of a category, depending on a chosen stability condition.
- Discriminant: an integer invariant of the fourfold that classifies its type. · level: research-level

<details><summary>Original abstract</summary>

A smooth ordinary complex Gushel-Mukai fourfold determines two double EPW sextics. We show that the derived category of each smooth cover is equivalent to the categorical Hilbert square of the Kuznetsov component of the fourfold. We realize each such cover, with its hyperplane polarization, as a moduli space of stable objects. When both covers are smooth, the same stability condition realizes both. More generally, for every primitive algebraic Mukai class v of square two and every v-generic stability condition in the distinguished component, we construct an untwisted Fourier-Mukai equivalence from the derived category of the moduli space to the categorical Hilbert square. It sends the ideal of each point to the determinant-normalized equivariant square of the corresponding stable object. For some fourfolds of discriminant twenty, a suitable choice of stability condition and phase lifts gives an equivalence between the smooth covers that admits no vector bundle kernel in degree zero and hence differs from the known rank-eight transform.

</details>

## Topology

### [Decomposing Persistence Modules Efficiently in Theory and Practice](https://arxiv.org/abs/2612.00575)
*Tamal K. Dey, Maksim Lavrenko* · `math.AT` · arXiv:2612.00575v1 · relevance 0.20

- **In one sentence**: The paper gives polynomial-time preprocessing that splits finitely generated persistence modules over a fixed finite field into smaller pieces, then applies the AIDA decomposition algorithm to the reduced anti-transposed matrices, and reports severalfold speedups over the Meat-Axe software.
- **In plain words**: The paper looks at how to break a complicated mathematical object, a persistence module that arises when tracking shape data across scales, into its simplest building blocks. Existing general-purpose software is slow on the large inputs common in topological data analysis, and a faster method from that field becomes slow when one key parameter grows. The authors add preprocessing steps that split the input into smaller parts and simplify them, so the faster method can finish in polynomial time, and they report that the full pipeline runs several times faster than the current state of the art.
- **Why it matters**: Faster decomposition of persistence modules matters for topological data analysis tools that process large point clouds or datasets. The text reports experimental speedups but does not show results beyond the stated comparisons, so the practical impact should be judged from the authors' benchmarks.
- **Background needed**: - Persistence module: an algebraic object (a family of vector spaces linked by maps, indexed by scale) that encodes how topological features appear and disappear.
- Topological data analysis (TDA): methods that extract shape-like structure from data.
- Finitely generated module: a module described by a finite set of generators and relations, here given as a matrix presentation.
- Indecomposable: cannot be split into a direct sum of two nontrivial pieces; the goal is to write the module as a sum of these.
- Finite field: a number system with finitely many elements, such as the integers mod a prime.
- Polynomial time vs. exponential time: polynomial-time algorithms scale manageably with input size; exponential ones blow up quickly.
- Meat-Axe: a general-purpose algorithm and software for decomposing modules over finite fields.
- Anti-transposed matrix: a matrix obtained by flipping a matrix across its anti-diagonal, used as the input format here. · level: research-level

<details><summary>Original abstract</summary>

We consider the problem of computing a decomposition of a finitely generated persistence module into indecomposables from its presentation. Over a fixed finite field, a polynomial-time algorithm for the problem is known, but the existing general-purpose software (Meat-Axe) runs slowly on typical large inputs in topological data analysis (TDA). On the other hand, a recent algorithm (AIDA) designed in topological data analysis runs much faster in practice but has exponential complexity in terms of a parameter dictated by the maximum number of relations sharing a grade. This exponential dependence slows down its associated software when this parameter reaches a modest value. We propose polynomial-time preprocessing techniques that split the input module into smaller direct summands and identify summands that are already indecomposable. For each remaining summand, we compute a change of generator basis and refine its grading to make the generator grades distinct while preserving an indecomposable decomposition. Applying AIDA to the resulting anti-transposed matrices then recovers the remaining indecomposables in polynomial time. Our experiments show that this entire polynomial-time pipeline beats the state of the art severalfold.

</details>

### [Cup-length of oriented Grassmann manifolds $\widetilde G_{n,4}$](https://arxiv.org/abs/2612.00495)
*Antonije Suboti\'c* · `math.AT` · arXiv:2612.00495v1 · relevance 0.12

- **In one sentence**: The paper computes the exact Z_2-cup-length (a standard measure of how many nontrivial mod-2 cohomology classes can be multiplied together without vanishing) of the oriented Grassmann manifold G~_{n,4} for every n ≥ 4.
- **In plain words**: The paper studies a geometric shape: the space of all oriented 4-dimensional flat planes passing through the origin in n-dimensional space. It asks a precise counting question about how "tangled" this shape is, measured by how many special algebraic features can be multiplied together before the product becomes zero. The text states that the author determines this exact number for every choice of n from 4 upward.
- **Why it matters**: Cup-length is a topological invariant, so exact values like this help classify and distinguish spaces that look alike on the surface. The text does not say how the result connects to other problems, so its wider significance is unclear from this excerpt alone.
- **Background needed**: - Grassmann manifold G~_{n,4}: the space of oriented 4-dimensional subspaces of R^n; a smooth geometric object.
- Cohomology: an algebraic bookkeeping system that assigns invariants to a space and records how its features fit together.
- Z_2 coefficients: calculations done modulo 2, where 1+1=0.
- Cup product: a way of multiplying cohomology classes to get new classes.
- Cup-length: the longest chain of nonzero classes whose product is still nonzero; a lower-bound tool for topological complexity and similar questions.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

In this paper we calculate the exact value of the $\mathbb{Z}_2$-cup-length of the Grassmann manifold $\widetilde G_{n,4}$ of oriented $4$-planes in $\mathbb R^n$ for all $n\ge 4$.

</details>

## Dynamical systems

### [Characterizations of Amenable $W^{*}$-Dynamical Systems via Furstenberg Entropy](https://arxiv.org/abs/2612.01306)
*Beomrae Jang, Hun Hee Lee, Ebrahim Samei* · `math.OA` · arXiv:2612.01306v1 · relevance 0.18

- **In one sentence**: The paper relates amenability of W*-dynamical systems (noncommutative analogues of group actions on spaces) to maximality of Furstenberg entropy, proves one direction under rapid decay of the group, shows the converse can fail in the noncommutative setting, and gives equivalent characterizations via the Poisson boundary and the noncommutative Radon–Nikodym factor.
- **In plain words**: The paper studies when a mathematical system built from a group acting on a noncommutative space (a setting where the usual notion of "points" is replaced by operator algebras) is "amenable," meaning it behaves in a nearly averaging-friendly way. It uses a measure of randomness called Furstenberg entropy to test this property. The authors show one direction of the link under a condition called rapid decay, prove a converse under different assumptions, and find that the converse does not hold in general, using a constructed noncommutative counterexample.
- **Why it matters**: The result clarifies where the classical link between entropy and amenability, known for ordinary group actions, stops working once the setting becomes noncommutative. It is a specialist contribution; its wider significance beyond operator algebras and group dynamics is not stated in the text.
- **Background needed**: - Group action: a group (a set of symmetries with a combining rule) acting on a space by transformations.
- Amenability: a property of groups or systems that allows a kind of approximately invariant averaging; widely studied in analysis.
- W*-dynamical system: a group acting on a von Neumann algebra, the noncommutative counterpart of a measure space.
- Furstenberg entropy: an entropy-type invariant of a group action, measuring how much randomness a boundary-type structure carries.
- Poisson boundary: a canonical boundary of a random walk on a group, used to compute Furstenberg entropy.
- Rapid decay property: a technical condition on a group's operator norms, satisfied by many familiar groups.
- Radon–Nikodym factor: a density-type object relating two measures; here its noncommutative version. · level: research-level

<details><summary>Original abstract</summary>

We study characterizations of amenable $W^{*}$-dynamical systems via Furstenberg entropy. We first show that, if a countable discrete group has the rapid decay property, then the Furstenberg entropy of the associated crossed product is maximal. Conversely, we prove that maximality of the Furstenberg entropy implies amenability under different assumption. In contrast to the classical setting, however, we also show that the converse fails in general by constructing a genuinely noncommutative counterexample. Finally, we obtain several equivalent characterizations of the maximality of Furstenberg entropy in terms of the Poisson boundary and the noncommutative Radon--Nikodym factor.

</details>

### [A Poincar\'e-Birkhoff Theorem for Non-Convex Billiard Tables](https://arxiv.org/abs/2612.00462)
*Tobias Witt* · `math.SG` · arXiv:2612.00462v1 · relevance 0.18

- **In one sentence**: For billiard tables with possibly non-convex, disk-like boundaries, the paper proves infinitely many primitive periodic orbits with prescribed linkings and quadratic growth under a sharp condition on a pair of intersecting 2-bounce orbits, using a generalized Morse index tied to symplectic field theory.
- **In plain words**: This paper studies closed paths a ball can take when it bounces around inside a billiard table, a flat region with a curved edge. The authors show that, under a specific condition on two particular bouncing paths that cross each other, there are infinitely many distinct closed paths of a certain type, and the number of bounce points in them grows quickly. They say these paths differ from those predicted by the classical Poincaré-Birkhoff theorem for elliptic tables.
- **Why it matters**: Counting periodic billiard orbits is a long-standing question in dynamical systems, and the paper extends results beyond convex tables, where the usual tools are more straightforward. The text links the work to holomorphic curve methods from symplectic field theory, though how far that connection reaches cannot be judged from the abstract alone.
- **Background needed**: - Billiard table: a region whose boundary the ball reflects off; the path is a billiard orbit.
- Periodic orbit: a path that eventually repeats exactly.
- 2-bounce orbit: a path that hits the boundary twice and closes up.
- Convex vs. non-convex boundary: convex curves bulge outward everywhere; non-convex ones have inward dips.
- Elliptic table: a table whose billiard dynamics behave in a regular, stable way near certain orbits.
- Poincaré-Birkhoff theorem: a classical result guaranteeing periodic orbits of certain types under twist-map conditions.
- Linking and Morse index: topological labels for how orbits wind around each other, and a counting tool from calculus of variations.
- Symplectic field theory: a modern framework using holomorphic curves to count and classify such orbits. · level: research-level

<details><summary>Original abstract</summary>

Consider a disk-like billiard table with smooth, possibly non-convex boundary, admitting an intersecting pair of 2-bounce orbits A and B. Under a sharp condition on the lengths and endpoint curvatures of A and B, we prove the existence of infinitely many primitive periodic orbits with prescribed linkings and quadratic growth in the number of bounce points. For elliptic billiard tables, these are distinct from the orbits predicted by the classical Poincar\'e-Birkhoff theorem. The proof builds on a generalization of the Morse index that ties the billiard geometry and holomorphic curve methods from symplectic field theory in a sharp quantitative way.

</details>

## Combinatorics

### [Ramsey theory for trees without amalgamation](https://arxiv.org/abs/2612.00253)
*Stevo Todorcevic, Spencer Unger* · `math.LO` · arXiv:2612.00253v1 · relevance 0.29

- **In one sentence**: A research-level combinatorics paper extending infinite-dimensional Ramsey theory for trees to spaces of copies of the rationals and the Rado graph, with a topological characterization behind a known finite big Ramsey degrees result and an abstract Ramsey theorem for a weaker notion lacking amalgamation.
- **In plain words**: The paper studies a question about how unavoidable order appears when you colour the pieces of a very large, infinitely branching structure. It proves several general theorems about tree-shaped structures and applies them to the rational numbers and to the Rado graph, an infinite network of points. The text only summarises the main results at a high level, so the exact statements are not given here.
- **Why it matters**: Ramsey theory asks when order must appear inside large structures, and results on infinite versions connect combinatorics with set theory and topology. The text does not say how far the results reach beyond these specific examples, so the wider significance is uncertain from this summary alone.
- **Background needed**: - Ramsey theory: when you colour the parts of a large structure, some fully uniform sub-structure must survive.
- Infinite-dimensional Ramsey theory: a version where the structure is infinite and the colourings act on its finite pieces.
- Trees: branching hierarchical structures, used here as a tool.
- The rational numbers and the Rado graph: standard infinite countable structures (the Rado graph is a countable network where any finite pattern of links can be found).
- Big Ramsey degrees: a count of how many colour-classes of copies of a structure are needed for a Ramsey-type property to hold.
- Amalgamation: a compatibility property that lets two finite pieces be glued together consistently; the paper studies a setting where it fails. · level: research-level

<details><summary>Original abstract</summary>

We prove some theorems about the infinite dimensional Ramsey theory of trees and apply the ideas to the study of spaces of copies of the rationals and the Rado graph. We also prove a topological characterization underlying the first author's proof of Devlin's theorem that the rationals have finite big Ramsey degrees. Finally, we give a natural instance where a version of the first author's ``Abstract Ramsey Theorem" holds for a weak notion of Ramsey where underlying finite approximations fail the amalgamation axiom.

</details>

### [A new characterization of designs and an associated LP bound](https://arxiv.org/abs/2612.00648)
*Michael Kiermaier, Lukas Klawuhn* · `math.CO` · arXiv:2612.00648v1 · relevance 0.19

- **In one sentence**: The paper gives a Cauchy–Schwarz-based characterization of t-designs in regular semilattices via averaged intersection distributions, and derives a purely combinatorial linear programming bound on simple t-design size that is related to Delsarte's spectral LP bound.
- **In plain words**: The paper is about "designs," which are carefully balanced collections of objects, such as blocks of points, where every small group of points appears in the same number of blocks. The authors show that this balance can be tested with a single inequality becoming an equality, and they use this to build a bound on how large such a collection can be. The bound is computed by linear programming, a standard optimization method, but uses only counting-style quantities rather than spectral ones.
- **Why it matters**: The authors claim the single-equality criterion appears new even for classical designs, and they show that Delsarte's LP bound is at least as strong as their new combinatorial bound in the more restricted setting. The new bound may still give non-elementary results and applies to regular semilattices that lack an association scheme structure; the text does not say how much these results matter beyond that.
- **Background needed**: - A t-design: a family of subsets such that every t-element subset is covered equally often (a balance condition).
- Semilattice: a partially ordered structure in which any two elements have a well-defined meeting point; it generalizes the subsets-of-a-set setting.
- Intersection distribution: how often pairs of blocks overlap in each possible size.
- Cauchy–Schwarz inequality: a basic inequality bounding averages of products; equality holds exactly when the quantities are proportional.
- Linear programming (LP) bound: an upper bound on the size of a code or design obtained by optimizing a linear objective under linear constraints.
- Delsarte's LP bound: the classical spectral version of this bound, built from an association scheme and its dual distribution.
- Association scheme: a symmetric structure on pairs of objects with a fixed set of relation types; used by Delsarte. · level: research-level

<details><summary>Original abstract</summary>

We study designs in regular semilattices through their averaged intersection distribution. By a Cauchy--Schwarz argument, we obtain a system of inequalities such that equality at level $t$ is equivalent to the $t$-design property. This single-equality criterion appears to be new even for classical combinatorial designs. It also leads to an entirely combinatorial linear programming bound on the size of a simple $t$-design, analogous to Delsarte's spectral bound. In the more restrictive Delsarte-regular setting, we identify the averaged intersection distribution as the $\nu$-transform of the inner distribution and relate the resulting $\nu$-distribution explicitly to Delsarte's dual distribution. This shows that Delsarte's LP bound is at least as strong as the new combinatorial bound. The latter can nevertheless yield non-elementary results and remains available for regular semilattices without an association scheme structure.

</details>

## Numerical analysis

### [Regularized Learning for Partial Differential Equations by Nonlinear-Functional Data](https://arxiv.org/abs/2612.01693)
*Qi Ye* · `math.NA` · arXiv:2612.01693v1 · relevance 0.16

- **In one sentence**: The paper extends regularized learning in Banach spaces from linear-functional data to nonlinear-functional data, proving weak* convergence of learned solutions and local error bounds, and illustrating the approach on steady-state Allen-Cahn, Lane-Emden, and Monge-Ampère PDEs.
- **In plain words**: The paper studies how to learn an approximate solution to a partial differential equation (a rule describing how quantities change across space) from observations that come from nonlinear models, not just linear ones. The authors treat these observations as local measurements and extend earlier theory so that the learned solutions are shown to converge in a precise mathematical sense. They also give bounds on the error when the learned solution is tested on data from different subregions of a problem.
- **Why it matters**: Many physical and engineering equations are nonlinear, so extending a learning framework beyond linear data is a meaningful step toward using data-driven methods on such problems. The text itself reports theory plus several example equations, but it does not show how the methods compare with existing numerical solvers or other learning approaches, so its practical reach is not established from this text alone.
- **Background needed**: - A partial differential equation (PDE) describes how a quantity varies in space and time; examples here are steady-state Allen-Cahn, Lane-Emden, and Monge-Ampère equations.
- Linear vs. nonlinear: linear rules add up neatly; nonlinear ones do not, which makes them harder to analyze.
- Banach space: a complete space of functions with a notion of size (norm), used to state convergence precisely.
- Weak* convergence: a weaker notion of convergence for sequences of functionals, meaning they agree when tested against each fixed element.
- Regularization: adding a penalty term to a learning problem to keep solutions stable and well-behaved.
- Pseudo-approximation and convergence theorems: results showing that approximate learned solutions get closer to the true one as data and parameters improve. · level: research-level

<details><summary>Original abstract</summary>

In this article, we extend the theory of regularized learning in Banach spaces from linear-functional data to nonlinear-functional data. Nonlinear-functional data are interpreted as information obtained from local observations of nonlinear models. By extending the pseudo-approximation and convergence theorems, we establish the weak* convergence of learning solutions trained on nonlinear-functional data. Moreover, we derive local error bounds for learning solutions using testing data arising from distinct subdomains of application problems. Finally, we illustrate the construction of learning solutions to nonlinear partial differential equations through several representative examples, including steady-state Allen-Cahn equations, Lane-Emden equations, and Monge-Ampere equations.

</details>

### [Improving the accuracy of the fictitious domain method in domains with embedded inclusions](https://arxiv.org/abs/2612.00346)
*Gregorio Casella, Francesco Regazzoni* · `math.NA` · arXiv:2612.00346v1 · relevance 0.16

- **In one sentence**: The paper proposes an unfitted finite element method for elliptic problems with embedded inclusions, extending the augmented boundary Lagrange multiplier fictitious domain approach to obtain more regular extensions and improved accuracy, with analysis in a generalized saddle-point framework and quadrature-error estimates for two inexact integration strategies.
- **In plain words**: Engineers and scientists often simulate physical fields, such as heat or stress, in a region containing solid objects, and a mesh that exactly fits each object is costly to build. This paper presents a way to handle those objects using a simple background mesh that ignores their shape, while keeping the answer accurate. The authors prove the method is mathematically well-behaved, and their tests in two and three dimensions match the predicted accuracy and beat standard versions of this approach.
- **Why it matters**: Simulations with embedded objects are common in engineering and materials modelling, so a method that is both simpler to implement and more accurate per unit of computing effort could be useful. The text does not indicate how widely the method has been adopted or compared against other techniques beyond standard fictitious domain formulations.
- **Background needed**: - Finite element method: a standard way to approximate solutions of partial differential equations by splitting a region into small pieces (a mesh).
- Elliptic problem: a class of steady-state equations, such as those for heat distribution or elastic deformation.
- Fictitious domain / unfitted method: solving the equation on a simple background region that ignores the exact shape of embedded objects, and enforcing the conditions at the object boundaries through extra constraints.
- Lagrange multiplier: an extra unknown used to enforce a constraint, here on the object boundary.
- Saddle-point problem: a coupled system of equations with both main and constraint unknowns, whose well-posedness must be checked.
- Quadrature error: the error from approximating integrals numerically rather than exactly.
- Convergence rate: how quickly the error shrinks as the mesh is refined. · level: research-level

<details><summary>Original abstract</summary>

We introduce a novel unfitted finite element method for elliptic problems posed on domains with embedded inclusions. Building upon the augmented boundary Lagrange multiplier fictitious domain (A-BLM/FD) approach originally developed for interface problems, the proposed approach extends the standard fictitious domain framework by enforcing a more regular extension of the solution inside the fictitious region. This property allows the method to attain optimal convergence rates in settings where classical fictitious domain formulations usually exhibit reduced accuracy. The method is simple to implement, does not require any enrichment of the finite element space, and provides an improved trade-off between computational cost and accuracy. We analyze the method within the framework of generalized saddle-point problems, establishing the well-posedness of both the continuous and discrete formulations. Two different inexact integration strategies are presented for the coupling terms, and analytical estimates for the resulting quadrature errors are derived. Although these strategies introduce additional quadrature errors, the corresponding estimates show that, for continuous piecewise linear finite elements, the global convergence of the method is not affected by the inexact integration. These theoretical findings are supported by numerical experiments in two and three dimensions, which confirm the predicted convergence behavior and demonstrate the improved accuracy of the proposed method compared with standard fictitious domain formulations.

</details>

## Logic and foundations

### [Homotopy Type Theory and Elementary $\infty$-Toposes: Proof of the Internal Language Conjecture](https://arxiv.org/abs/2612.00624)
*Yoshihiro Maruyama* · `cs.LO` · arXiv:2612.00624v1 · relevance 0.16

- **In one sentence**: The paper proves that elementary ∞-toposes and homotopy type theory with enough univalent universes are exactly equivalent via context localization, extending the internal-language correspondence to the ∞-categorical setting.
- **In plain words**: This paper is about two different ways of doing mathematics with "spaces" and "sets of equal things": one based on geometric structures called toposes, and one based on a formal logical language called homotopy type theory. The authors show that these two frameworks correspond precisely, so that each can be translated into the other without losing content. The abstract describes this as an equivalence of the two settings, including with versions that specify a particular universe of types or a classifier.
- **Why it matters**: Getting a clean dictionary between a logical language and a geometric or categorical structure is a central goal of the field, and the abstract claims it holds in the most general ∞-categorical setting. The claim is only the abstract's; I have not checked the proofs, and the work is technical enough that its significance would be best judged by specialists.
- **Background needed**: - Category theory: objects and maps (morphisms) between them, with "∞-categories" adding higher-dimensional maps between maps.
- Topos: a category that behaves like a generalized universe of sets, with its own internal logic.
- Homotopy type theory: a formal language in which types behave like spaces, and "univalence" says equivalent types can be identified.
- Universe: a type whose elements are types; "univalent" means it respects equivalence in the above sense.
- Internal language: the logic a topos can "speak" about itself.
- Equivalence of ∞-categories: a looser, up-to-equivalence notion of two frameworks being the same. · level: research-level

<details><summary>Original abstract</summary>

We prove an exact correspondence between elementary $\infty$-toposes and homotopy type theory with enough univalent universes. We define an elementary $\infty$-topos as a finitely complete, locally cartesian closed $\infty$-category in which every morphism belongs to a pullback-stable class $S_p$ that is classified by a univalent morphism $p$, contains the identity of the terminal object and the relative diagonal of $p$, and is closed under composition and dependent products. Specifically, we prove that context localization induces an equivalence between the $\infty$-category of elementary $\infty$-toposes and the $\infty$-category of models of homotopy type theory with enough univalent universes. Every small coherent diagram of elementary $\infty$-toposes lifts, up to natural equivalence, to the localization of strict models. For an ordinary indexing category, a strict realization on a full sieve extends, up to objectwise weak equivalence, to a strict realization of the whole diagram. The equivalence induced by context localization extends to models with a specified universe and elementary $\infty$-toposes with a specified closed univalent classifier. The mapping space between such objects is the union of components represented by locally cartesian closed functors that preserve the specified classifier up to equivalence.

</details>

### [On a fragment of the universal theory of the real exponential field and $x^y$-integer parts of its models](https://arxiv.org/abs/2612.01938)
*Konstantin Kovalyov* · `math.LO` · arXiv:2612.01938v1 · relevance 0.13

- **In one sentence**: The paper shows that a theory of real closed exponential fields, extended by Taylor-type lower bounds for exp, captures a large part of the universal theory of (R, e^x), and uses this to give a Shepherdson-style description of the x^y-integer parts of its models.
- **In plain words**: This is mathematical logic about the real numbers with the exponential function added. The author studies a specific set of extra rules (inequalities saying exp(x) is at least its first few Taylor-series terms) and asks which simple universal statements about exp follow from them. The main findings are that these rules prove every true universal statement in which exponentiation is used only as exp(x) for one fixed variable, and that a known style of result about integer parts carries over to this setting.
- **Why it matters**: The question of which universal statements about the real exponential function are provable from a finite, explicit axiom set is a basic problem in the model theory of exponentiation. The text says it remains open whether the full universal theory is covered, so the partial result is the main contribution, and the link to Shepherdson's theorem on integer parts connects it to classical work on models of arithmetic.
- **Background needed**: - Model theory: a "theory" is a set of axioms, and a "model" is a structure satisfying them.
- Universal sentence: a statement of the form "for all x, ... " with no "there exists", so it can be checked on all elements without searching for witnesses.
- Real closed field: an ordered field of real numbers' algebraic kind, where every odd-degree polynomial has a root and the real numbers are the standard example.
- Real exponential field (R, e^x): the real numbers with the exponential function as an added operation.
- Taylor-series bounds: exp(x) is at least 1 + x + ... + x^n/n! for odd n, a standard inequality.
- Open induction (IOpen): induction restricted to quantifier-free formulas, a weak fragment of arithmetic.
- Integer part: in a non-standard model, the part of the numbers behaving like the integers; Shepherdson's theorem classically describes these for models of arithmetic.
- Generalized Bernoulli inequalities: inequalities of the form (1+x)^y >= 1 + xy type, used here as extra axioms. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study the theory of exponential fields augmented by the axioms \[ \exp(x) \geq 1 + x + \dots + \frac{x^n}{n!} \] for each odd $n \in \mathbb N$, studied in [1], where it is denoted by $\mathsf{T_2}$. We prove that $\mathsf{T_2}$ axiomatizes a substantial fragment of the universal theory of the real exponential field $(\mathbb R, e^x)$. Namely, every true purely universal sentence in which exponentiation occurs only in subterms of the form $\exp(x)$ for a fixed variable $x$ is provable in $\mathsf{T_2}$. It remains unknown whether the universal theory of $(\mathbb R, e^x)$ is provable in $\mathsf{T_2}$. Based on this result, we establish an analogue of Shepherdson's Theorem for real closed exponential fields satisfying $\mathsf{T_2}$. Namely, the $x^y$-integer parts (that is, integer parts whose positive parts are closed under $x^y=\exp(y\log x)$) of models $\mathsf{RCF} + \mathsf{T_2}$ are exactly the models of the theory of quantifier-free induction $\mathsf{IOpen}$ together with a finite set of natural axioms for $x^y$ and a scheme of generalized Bernoulli inequalities.

</details>

## Mathematical physics

### [The single-trace BPS cohomology in 4d and 3d](https://arxiv.org/abs/2612.00271)
*Connor Behan, Davide Gaiotto* · `hep-th` · arXiv:2612.00271v1 · relevance 0.14

- **In one sentence**: The paper uses twisted holography (a correspondence linking a gauge theory's BPS operators to closed strings in a B-model background) to organize the calculation of single-trace BPS spectra in several 4d N=1 and 3d N=2 gauge theories at large N and tree level.
- **In plain words**: The paper is about counting the simplest stable building blocks (called BPS states) in certain quantum field theories, the mathematical models physicists use for particles and their interactions. The authors borrow ideas from a duality between these theories and string-like objects in a different geometric setting, which they use to organize and simplify the counting. They report that their counts match the predictions of supergravity (gravity-based) descriptions for three specific theories: Leigh-Strassler, conifold and ABJM.
- **Why it matters**: The text reports agreement with known supergravity spectra for three well-studied theories, which is a consistency check rather than a new physical discovery. It may be of interest to researchers working on holography and BPS counting, but the abstract alone does not show how broadly the method extends.
- **Background needed**: - Gauge theory: a quantum field theory built from symmetry groups (here with N colours in the large-N limit).
- BPS states: special states protected by supersymmetry, whose counts are often stable under changes in coupling.
- Supersymmetry (N=1 in 4d, N=2 in 3d): the number of symmetry generators relating bosons and fermions.
- Single-trace operators: gauge-invariant combinations built from a single chain of fields.
- Holography / AdS-CFT: a correspondence between a gauge theory and a gravity theory in one higher dimension.
- Twisted holography: a version relating gauge theories to B-model topological strings on a complex geometry.
- Superpotential and Chern-Simons terms: specific interaction terms in the theory's Lagrangian.
- Supergravity: the low-energy gravity description used for the comparison; tree level means leading-order calculation without quantum loop corrections. · level: research-level

<details><summary>Original abstract</summary>

We apply ideas from twisted holography to organize and simplify the calculation of spaces of BPS states in several 4d ${\cal N}=1$ and 3d ${\cal N}=2$ gauge theories. At large $N$ and tree level, single-trace BPS operators match B-model closed strings, and superpotential and Chern-Simons couplings match deformations of the B-model background. Our results agree with the supergravity BPS spectra of the Leigh-Strassler, conifold and ABJM theories.

</details>

### [Anomaly cancellation and the existence of gauge-invariant Weyl measures on the lattice](https://arxiv.org/abs/2612.01398)
*Xing-Bo Yuan* · `hep-lat` · arXiv:2612.01398v1 · relevance 0.11

- **In one sentence**: The paper proves that, on rectangular four-torus lattices with Wilson and kernel mass one, a gauge-invariant local integration measure for overlap Weyl fermions exists exactly when the cubic anomaly (including mixed terms) and Witten's SU(2) anomaly on the long-root SU(2) of each simple factor cancel, extending Craig's construction to all such spectra.
- **In plain words**: Physicists want to put chiral particles, whose left- and right-handed versions behave differently, onto a computer lattice without breaking the gauge symmetry that governs their forces. This paper asks when that is possible on a simple grid shaped like a four-dimensional torus. The authors find that it works precisely when two specific mathematical "anomaly" sums cancel, and they build the required measure explicitly for such cases.
- **Why it matters**: It settles a precise existence question for lattice chiral gauge theories, which have been hard to formulate, and it explicitly covers the Standard Model and a single 16 of Spin(10). The text also says lattice tori miss some anomalies (mixed gauge-gravitational and certain global ones), so the equivalence is limited to these geometries; its wider physical significance is for the authors and specialists to judge.
- **Background needed**: - Weyl fermion: a massless particle with a definite handedness; chiral gauge theories use these.
- Gauge symmetry: the rule-based symmetry (like SU(2) or SU(3)) that governs forces between particles.
- Lattice: a discrete grid of points used to make quantum field theory computable; a torus is a grid with periodic edges.
- Anomaly: a quantum inconsistency that breaks a classical symmetry; anomaly cancellation is needed for a consistent theory.
- Cubic anomaly and Witten's SU(2) anomaly: two specific anomaly conditions; the cubic one is a sum over charges cubed.
- Overlap fermions and Wilson parameter: a lattice formulation of chiral fermions and its tuning parameter.
- Integration measure: the rule for summing over field configurations in a path integral; here it must be local and gauge-invariant.
- Global anomalies and torsion of the fundamental group: topological obstructions beyond local calculations. · level: research-level

<details><summary>Original abstract</summary>

Overlap Weyl fermions define chiral gauge theories on the lattice once a smooth, local and gauge-invariant integration measure is found. L\"uscher constructed such a measure for anomaly-free abelian theories, under an additional odd-charge multiplicity assumption in sectors with magnetic flux. We show that, for every compact connected gauge group, on rectangular lattice four-tori at Wilson parameter and kernel mass one and for sufficiently smooth gauge fields, such a measure exists if and only if two anomalies cancel: the cubic anomaly on the whole Lie algebra, including its mixed terms, and Witten's $\mathrm{SU}(2)$ anomaly on the long-root $\mathrm{SU}(2)$ of every simple factor. The proof constructs the current explicitly, and its key steps do not depend on the representation: ordered colour traces control locality, and a reduction of five-dimensional histories to long-root subgroups controls integrability. Every spectrum that is anomaly-free in the continuum thus admits the lattice measure, but the converse fails: lattice tori do not detect the mixed gauge-gravitational anomaly and, when the torsion of the fundamental group is not cyclic, certain further global anomalies; for example, a trifundamental Weyl fermion admits a lattice measure on every lattice torus but is anomalous on other spacetimes. The result extends Craig's recent construction to every spectrum satisfying the two anomaly-cancellation conditions. In particular, it treats the Standard Model directly and establishes the existence of a local measure for a single $\mathbf{16}$ of $\mathrm{Spin}(10)$.

</details>

## Optimization and control

### [Super- and Quadratic-Hedging Mean-Field Games as Risk Aversion Limits of Portfolio Games](https://arxiv.org/abs/2612.00558)
*Dirk Becherer, Stefanie Hesse, Ludovic Tangpi* · `q-fin.MF` · arXiv:2612.00558v1 · relevance 0.30

- **In one sentence**: The paper defines a superhedging mean-field game and a quadratic hedging mean-field game as limiting cases of an exponential-utility portfolio-and-hedging mean-field game, and links their equilibria to minimal supersolutions of McKean-Vlasov and standard backward stochastic differential equations.
- **In plain words**: This paper studies a large population of investors, each choosing how to invest and how to hedge a financial obligation, where their choices depend on the average behaviour of everyone else. It looks at what happens when investors become extremely risk-averse or, at the other extreme, nearly risk-neutral, and finds that each extreme gives a different simpler game. The authors prove that an equilibrium exists and is unique for each of the three games and show how each can be computed by solving a single-agent control problem.
- **Why it matters**: The work connects several standard hedging frameworks (superhedging, quadratic hedging, exponential utility) within one mean-field setting, which may help in understanding how risk attitudes shape market equilibria. The text does not show practical applications, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Mean-field game: a model of many interacting agents where each agent responds to the average behaviour of the population.
- Hedging: taking positions that offset the risk of a financial liability.
- Superhedging: finding the cheapest starting amount that guarantees covering a liability with no risk.
- Exponential utility: a way of modelling risk aversion, where the attitude is set by a single parameter.
- Backward stochastic differential equation (BSDE): an equation solved backward in time from a future target, widely used in finance and control.
- McKean-Vlasov equation: a dynamic equation whose coefficients depend on the distribution of the population.
- Supersolution: a bound-type solution of a BSDE that stays above the required target. · level: research-level

<details><summary>Original abstract</summary>

We introduce a novel superhedging mean-field game and show that it arises as an infinite risk aversion limit of a mean-field game of competitive investment and hedging under exponential utility preferences, as relevant mean-field quantities converge. In the opposite regime of vanishing risk aversion, we identify another limiting game, namely a quadratic hedging mean-field game. Moreover, we reveal a further connection between the exponential and quadratic hedging games through an analytic expansion of equilibrium strategies under liability perturbations. For each of the three games, we establish existence and uniqueness of the mean-field equilibrium. Our analysis reveals one-to-one connections between equilibria of the superhedging mean-field game, minimal supersolutions of an associated McKean-Vlasov BSDE, and minimal supersolutions of a corresponding non-McKean-Vlasov BSDE. The latter characterize the solution of an associated single-agent control problem, from which the mean-field equilibrium can be constructed directly. Analogous correspondences and single-agent characterizations are established for the other two mean-field games.

</details>

### [Optimal control of chaotic systems with state constraints and target objectives: Application to the Lorenz-63 system](https://arxiv.org/abs/2612.00789)
*Ihtisham Ul Haq, Serge Richard* · `math.OC` · arXiv:2612.00789v1 · relevance 0.22

- **In one sentence**: The paper applies optimal control with state and control constraints to the Lorenz-63 chaotic system, comparing zero-triggered and early-triggered constraint formulations against control simulation experiments and model predictive control on success rate and perturbation size.
- **In plain words**: The paper studies how to steer a chaotic system, a system whose behaviour is very sensitive to small changes, so that it stays in a desired region or follows a chosen path. The authors use a standard textbook model of weather-like chaos, the Lorenz-63 system, as a test case. They report that an "early-triggered" version of their method succeeds more often and needs smaller nudges than the alternatives they compared.
- **Why it matters**: Keeping chaotic systems on track with small, well-timed inputs is a classic control problem, and the paper gives a direct comparison of several approaches on one benchmark. Its relevance to real systems such as weather or engineering processes is not shown in the text, so any wider application is an open question.
- **Background needed**: - Chaotic system: a deterministic system whose long-term behaviour is hard to predict because tiny differences in starting conditions grow quickly.
- Lorenz-63: a simple three-variable set of equations, originally a model of atmospheric convection, widely used as a test case for chaos.
- Optimal control: choosing inputs over time to best achieve a goal, usually while minimising the effort used.
- State constraints: rules that keep the system inside an allowed region during control.
- Model predictive control: repeatedly re-planning control actions over a short future horizon using a model.
- Success rate and perturbation magnitude: how often the target is reached and how large the applied nudges are. · level: research-level

<details><summary>Original abstract</summary>

In this work, we apply optimal control (OPC) theory with state and control constraints to the Lorenz--63 system. Firstly, we develop an OPC framework to guide the system along a reference trajectory while minimizing the control effort. Secondly, we provide an OPC setting with state and control constraints to keep the system within a desired region. We consider two state-constraint functions that correspond to zero-triggered optimal control and early-triggered optimal control. The performance of these methods is examined for different perturbation limits and control-window lengths. We also compare the success rates and perturbation magnitudes of our methods with those of control simulation experiments and model predictive control. The results show that the early-triggered optimal control increases the success rate and reduces the required perturbation magnitude.

</details>

## Statistics theory

### [Volatility of volatility and leverage under infinite-variation jumps: a square-root law](https://arxiv.org/abs/2612.00542)
*Yi Liu* · `math.ST` · arXiv:2612.00542v1 · relevance 0.13

- **In one sentence**: Minimax rates for estimating the volatility of volatility and the leverage of an Itô semimartingale from high-frequency data when the jump compensator is bounded in a Blumenthal-Getoor norm of index β < 2, including how the rates depend on how the compensator varies in time.
- **In plain words**: This paper studies how accurately two hidden features of a randomly moving price series can be estimated when it is sampled very frequently. The features are how much the price's volatility itself fluctuates (volatility of volatility) and how strongly price moves tend to coincide with volatility moves (leverage). The authors find that, over a standard class of models, the best achievable accuracy is set by a rate that depends on how rough the jumps are, with a square-root link to the error in estimating spot volatility at a fixed sampling frequency.
- **Why it matters**: The results give precise limits on what can be learned from high-frequency financial data when jumps are rough, which matters for risk and option pricing models. The text does not indicate how the findings connect to applications beyond this statistical setting, so wider impact is unclear from the abstract alone.
- **Background needed**: - Itô semimartingale: a continuous-time random process with drift, diffusion (continuous random wiggles) and jumps, used to model asset prices.
- Volatility: the size of random fluctuations in a price; spot volatility is its value at a given instant.
- Volatility of volatility and leverage: the variability of the volatility itself, and the covariance between price moves and volatility moves.
- High-frequency observations: data sampled at very short time gaps, with n observations.
- Minimax rate: the best worst-case error rate any estimator can achieve over a model class; lower bounds show no estimator can do better.
- Blumenthal-Getoor index β: a measure of how active small jumps are; smaller β means jumps are less intense at small scales.
- Jacod-Reiss rate: a known benchmark rate for estimating integrated volatility under jumps.
- Characteristic-function estimators: estimators built from the Fourier transform of the data over blocks of time. · level: research-level

<details><summary>Original abstract</summary>

We determine the minimax rates for estimating the volatility of volatility $\langle c,c\rangle_1$ (under a standard regularity condition on the volatility coefficients) and the leverage $\langle X,c\rangle_1$ from $n$ high-frequency observations of an It\^o semimartingale whose jump compensator is bounded in the Blumenthal-Getoor norm of index $\beta<2$. The rates depend on how the compensator may vary in time. Over the standard nonparametric class, which leaves this variation unrestricted, the minimax rate is $n^{-1/4}\vee n^{-(2-\beta)/4}$. Its jump term is the square root of the jump bias of spot-variance estimation at a fixed frequency, so the jump-free rate $n^{-1/4}$ is attained only for $\beta\le1$. If the compensator is an It\^o process this critical index rises to $3/2$, and L\'evy jumps impose no barrier. Whether the logarithm of the Jacod-Reiss rate for integrated volatility enters these rates is determined by the regularity of the compensator at the sampling scale. Jumps that react to the price within a sampling interval also show that, for indices above one, the Jacod-Reiss rate is not attainable over their general class. The lower bounds over the standard class use a hidden spot-variance shift that moves both functionals by the square root of its size, and characteristic-function estimators on blocks of class-dependent length attain the rates.

</details>

### [Central Limit Theorem for Linear Spectral Statistics of High-Dimensional Separable Covariance Matrices under General Conditions](https://arxiv.org/abs/2612.01336)
*Jinyi Ren, Xiao Han, Qing Yang et al.* · `math.ST` · arXiv:2612.01336v1 · relevance 0.09

- **In one sentence**: Proves a joint central limit theorem for linear spectral statistics of separable sample covariance matrices under only finite fourth moments, with non-diagonal and possibly indefinite population factors, using a new linearization argument for Stieltjes transforms.
- **In plain words**: The paper studies large tables of random numbers that are combined in a structured way to form a big covariance matrix, which describes how many measured quantities vary together. It asks what the overall pattern of that matrix's eigenvalues (its characteristic spread of values) looks like when the matrix is very large, and whether averaged summaries of those values behave like a bell-shaped random variable. The authors show that this bell-shaped behavior holds under weaker assumptions than before: the entries need only have finite fourth moments, and the structuring factors need not be diagonal or positive.
- **Why it matters**: Results of this kind justify approximate statistical testing and confidence intervals for high-dimensional data, where classical large-sample tools fail. The text reports two Monte Carlo simulations supporting the theory, but it does not describe applications beyond that, so its practical reach is unclear from this text alone.
- **Background needed**: - Covariance matrix: a grid of numbers recording how pairs of variables vary together.
- Sample covariance matrix: a covariance estimate built from n observed data vectors.
- Eigenvalues: the characteristic "stretch" values of a matrix; their collective pattern is the spectrum.
- Linear spectral statistic: an average of a function applied to all eigenvalues, such as a sum of their logarithms.
- Central limit theorem: the result that suitably centered and scaled sums of random quantities look approximately normal (bell-shaped).
- Fourth moment: a measure of how heavy the tails of a random variable are; "finite" means it is not infinitely heavy-tailed.
- Stieltjes transform: a complex-valued function encoding a matrix's eigenvalue distribution, used as the main analytic tool.
- Linearization: a technique that rewrites a nonlinear matrix expression as a larger linear block structure to simplify analysis.
- Monte Carlo experiment: a computer simulation using random draws to check a theoretical claim. · level: research-level

<details><summary>Original abstract</summary>

We establish a joint central limit theorem for linear spectral statistics of high-dimensional separable sample covariance matrices \[ \mathbf S_n=n^{-1}\mathbf{T}_{1n}\mathbf{X}_n\mathbf{T}_{2n}\mathbf{X}_n^*\mathbf{T}_{1n}^*. \] Our result allows for general finite fourth moments of the entries of $\mathbf X_n$ without imposing Gaussian moment-matching conditions. In addition, neither $\mathbf T_{1n}^*\mathbf T_{1n}$ nor $\mathbf T_{2n}$ is required to be diagonal, and $\mathbf T_{2n}$ may be indefinite. The proof relies on a novel linearization technique for the analysis of the Stieltjes transform. Two Monte Carlo experiments illustrate the accuracy of our theoretical results.

</details>

## Statistical methods and applications

### [Multilevel Markov Chain Monte Carlo for a Class of Partially Observed Diffusions with Noiseless Observations](https://arxiv.org/abs/2612.00241)
*Riccardo Saporiti, Fabio Nobile, Ajay Jasra* · `stat.CO` · arXiv:2612.00241v1 · relevance 0.27

- **In one sentence**: The paper develops multilevel Markov chain Monte Carlo methods, built on a particle filter from Zhumekenov et al., for Bayesian inference on partially observed diffusions where observations are noiseless, linear functions of the diffusion at sparse times, and conjectures an O(ε⁻² log(ε)²) cost for mean-square error O(ε²).
- **In plain words**: The paper is about estimating unknown settings of a randomly evolving system, such as a diffusion (a process that drifts and jitters over time), when we only see exact readings of it at a few time points. Because those readings are noiseless, the hidden path is pinned to specific surfaces at each observation time, which makes the estimation harder. The authors design a multilevel sampling method that uses coarser and finer time-step approximations together to reduce computing cost, and they state a conjecture about how the cost scales with accuracy, supported by numerical examples.
- **Why it matters**: Efficient Bayesian inference for hidden continuous-time processes matters in fields that fit such models, such as finance and biology, but the text does not say how far the method reaches beyond the examples given. The key claim is a conjecture rather than a proven result, so its scope should be read with that caveat.
- **Background needed**: - Diffusion: a random process evolving continuously in time, like a particle jittering while drifting.
- Partially observed: only some quantities, at some times, are measured; the rest stays hidden.
- Noiseless observation: the measurement is exact, with no added random error, which constrains the hidden path.
- Bayesian estimation: combining prior beliefs about unknown parameters with data to get a probability distribution over them.
- Markov chain Monte Carlo (MCMC): a method that generates random samples to approximate such a distribution.
- Particle filter: a method that tracks many weighted guesses of a hidden state as new data arrive.
- Multilevel method: combining cheap coarse approximations with fewer expensive fine ones to lower total computing cost.
- Mean-square error: a standard measure of average squared estimation error; the stated target is O(ε²) error. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we consider Bayesian estimation of partially observed diffusions and associated parameters when the data are observed at regular and low-frequency time intervals as linear and noiseless functions of the diffusion at the given time point. This problem is particularly challenging because it constrains the diffusion process, at observation times, to particular manifolds defined by the noiseless data. Moreover, in most applications one must also time-discretize the diffusion process, further complicating matters. Using the particle filter of Zhumekenov et al. (arXiv:2601.08411), we develop new multilevel Markov chain Monte Carlo algorithms to estimate expectations of the posterior distribution. We conjecture that to achieve a mean-square error in estimation of $\mathcal{O}(\epsilon^2)$ for $\epsilon>0$, the computational effort required is $\mathcal{O}(\epsilon^{-2}\log(\epsilon)^2)$. Several numerical examples support this claim.

</details>

### [Forecasting Network-Linked Functional Time Series](https://arxiv.org/abs/2612.01135)
*Wenjun Yang, Haixu Wang, Han Lin Shang et al.* · `stat.ME` · arXiv:2612.01135v1 · relevance 0.20

- **In one sentence**: Proposes a graph-temporal functional additive model (GTFAM) that forecasts collections of functional time series linked by a network, separating within-node temporal dynamics from cross-node graph effects, with an estimation error bound and simulation and Japanese mortality experiments.
- **In plain words**: The paper looks at data where each observation is a whole curve (such as a death-rate-by-age curve) recorded over time for many places that are connected by geography, like neighboring prefectures. The authors build a forecasting model that predicts future curves by combining each place's own history with information from its linked neighbors. In simulations it beat several comparison methods, and on Japanese prefecture mortality data it performed competitively while giving an easier-to-read breakdown of the effects.
- **Why it matters**: Many real datasets (regional health, environmental, or economic curves) have both a time pattern and a spatial or network structure, and ignoring either can weaken forecasts. The theoretical bound on estimation error, which shrinks as more forecast time points are used, gives some formal support, though the text does not show how large the practical gains are beyond the reported simulations and one application.
- **Background needed**: - Functional time series: data where each time point is an entire curve (e.g., mortality rate as a function of age), not a single number.
- Graph / network: a set of nodes (here, regions) with links between those that are neighbors or related.
- Additive model: a prediction built as a sum of separate parts, here a within-region temporal part and a cross-region graph part.
- Regularization: a penalty added during fitting that discourages overly complex solutions and helps keep the two parts distinct.
- Estimation error bound: a mathematical guarantee on how far the estimated model can be from the true one for a given sample size.
- Benchmarks: existing forecasting methods used for comparison. · level: research-level

<details><summary>Original abstract</summary>

Functional time series often arise in network-linked settings. A representative example is the collection of age-specific mortality curves observed over time across geographically connected regions. Each region corresponds to a node in a graph, and connections between neighboring regions represent potential dependence in the mortality patterns. We refer to collections of functional time series connected through a graph as network-linked functional time series. Existing forecasting methods, however, typically either ignore the network structure or are not designed for functional observations on a graph. To address this, we develop a graph-temporal functional additive model (GTFAM) that combines a within-node temporal component with a cross-node graph component to forecast future functional observations. Regularization encourages the two components to capture distinct predictive information. We study the finite-sample properties of the proposed estimator by establishing an estimation error bound. Under suitable assumptions, this bound decreases as the number of forecast time points increases. Simulation studies show that GTFAM improves forecasting accuracy relative to several benchmarks. In an application to Japanese prefecture-level age-specific mortality data, the model achieves competitive forecasting performance while providing an interpretable decomposition.

</details>

## AI industry news

### [Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
*Julie Bort* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.25

- **In one sentence**: Amazon Web Services (AWS) has released Ergo, its first in-house open-weight AI model, which it presents as a U.S.-made alternative meant to keep enterprise prompts and data away from proprietary model makers.
- **In plain words**: Amazon's cloud division has put out a new AI model called Ergo that companies can download and run themselves. The article says the pitch is that businesses would not have to send their questions and data to outside companies that keep their own AI models closed. The text is very short, so it gives no details on how Ergo performs or how it works.
- **Why it matters**: Companies worry about the data they send to AI services, and an open-weight model that can run on their own systems is one possible answer. The article is thin, so it is unclear how much this changes the market; it mainly signals Amazon's entry into open-weight models.
- **Background needed**: - Open-weight model: an AI model whose trained settings (weights) are published so others can download and run it, unlike closed models that are only available through a company's service.
- Prompt: the question or instruction a user types into an AI system.
- Enterprise "exhaust": the article's term for the data trail a business leaves behind when using AI services, such as prompts and records of usage.
- AWS (Amazon Web Services): Amazon's cloud computing division, which hosts software for many companies.
- The article's framing of Ergo as a "U.S. (not Chinese)" model suggests a competitive context with Chinese open-weight models, but the text does not elaborate. · level: introductory

<details><summary>Original abstract</summary>

AWS's first internally developed open weight AI model is intended to be a U.S. (not Chinese) model that will protect enterprises from sharing their prompts and data with proprietary model makers.

</details>

### [OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026)
** · `openai.com` · OpenAI News · relevance 0.14

- **In one sentence**: OpenAI and Amazon Web Services (AWS) announced an expanded partnership aimed at helping enterprises strengthen cybersecurity and move AI systems into production use.
- **In plain words**: OpenAI, the company behind ChatGPT, and Amazon's cloud division AWS are widening their working relationship. The stated goals are to help large organizations defend against cyber threats and to get AI tools running in their everyday operations. The text is a short summary and does not describe specific products, terms, or results.
- **Why it matters**: Large businesses rely on cloud providers to run software, so deals like this can shape which AI tools companies adopt and how they secure them. The text gives no figures or details, so its practical impact is uncertain.
- **Background needed**: - AWS is Amazon's cloud computing service, which companies use to rent computing power and host software.
- OpenAI develops AI models such as those behind ChatGPT.
- "Bringing AI into production" means moving AI from testing into real, day-to-day business use.
- "Enterprises" refers to large organizations rather than individual consumers.
- "Cyber defenses" means protections against hacking, data theft, and similar digital attacks.
- re:Invent is AWS's large annual cloud conference, where such announcements are often made. · level: introductory

<details><summary>Original abstract</summary>

OpenAI and AWS are expanding their partnership to help enterprises strengthen cyber defenses and bring AI into production.

</details>

### [Huang defends China chip strategy, denies national security violations](https://techcrunch.com/2026/12/01/huang-defends-china-chip-strategy-denies-national-security-violations/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.12

- **In one sentence**: Nvidia CEO Jensen Huang, in congressional testimony, defended the company's sales of AI chips to China and denied export-control violations, while addressing his ties to a suspected Chinese intelligence asset.
- **In plain words**: Nvidia's chief executive, Jensen Huang, told a U.S. congressional hearing that his company's sales of advanced AI chips to China were legal and did not break export rules. He also responded to questions about his relationship with a person suspected of working for Chinese intelligence. The article is brief and does not give details of the testimony beyond these points.
- **Why it matters**: Chips are a central part of the U.S.-China technology rivalry, and national security questions about who gets them can shape company policy and government rules. The article does not say what lawmakers will do next, so its longer significance is uncertain.
- **Background needed**: - Export controls: U.S. rules that limit which advanced technology, including AI chips, can be sold to certain countries, such as China, usually to protect national security.
- Nvidia: a U.S. company that makes graphics processors (GPUs), which are widely used to train and run AI systems.
- Congressional testimony: formal statements given under oath to lawmakers, often during hearings on policy or oversight.
- Suspected intelligence asset: a person believed to be secretly helping a foreign government's intelligence service. The article reports only suspicion, not a finding.
- The text is short and gives no detail on specific sales, rules, or evidence, so readers should look for fuller reporting. · level: introductory

<details><summary>Original abstract</summary>

Nvidia CEO Jensen Huang defended selling AI chips to China in congressional testimony, denying export control violations and addressing his relationship with a suspected Chinese intelligence asset amid national security scrutiny.

</details>

### [CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)
** · `deepmind.google` · Google DeepMind News · relevance 0.11

- **In one sentence**: A news item titled "CellGemma: Predicting cell responses to help accelerate cancer research," which provides no body text beyond its title, so its specific methods and results cannot be assessed.
- **In plain words**: The title points to a project called CellGemma that aims to predict how cells respond, with cancer research as the goal. The article itself has no text, so it does not say what was built, how well it works, or what was found. Treat this as a headline only.
- **Why it matters**: Predicting how cells react to drugs or conditions could in principle speed up the search for cancer treatments, but this piece does not show whether CellGemma does that. Its significance is unconfirmed until a fuller account is available.
- **Background needed**: - "Predicting cell responses" means using computer models to estimate how cells change when exposed to something, such as a drug, without running every experiment in a lab.
- "Gemma" in the name suggests a family of AI language models, which are often adapted to tasks beyond text; the article does not confirm this link.
- Cancer research often tests many candidate drugs on cells, which is slow and costly, so computer predictions are sometimes proposed as a way to narrow the options.
- Claims about AI speeding up medical research should be checked against published results, which this item does not provide. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [SpaceX is planning to launch $19 billion of chips into space every year](https://techcrunch.com/2026/12/01/spacex-is-planning-to-launch-19-billion-of-chips-into-space-every-year/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: A short news item reporting that SpaceX and Nvidia have disclosed a chip configuration for Elon Musk's planned "Starmind" satellite constellation, with a headline claim of roughly $19 billion in chips launched into space each year.
- **In plain words**: The article is about a plan to put computer chips into orbit as part of a large group of satellites that SpaceX, Elon Musk's rocket and satellite company, wants to build. It says SpaceX and the chipmaker Nvidia have revealed which chips the system would use. The text is only one sentence in the body, so it gives no detail on how many chips, how the system would work, or what it would cost beyond the headline figure.
- **Why it matters**: Putting computing hardware in orbit would be a new kind of use for satellites, and it touches on the wider race to supply AI computing power. The source is too thin to say how real or near-term the plan is, so treat the headline figure as the company-linked claim it is.
- **Background needed**: - A satellite constellation is a large group of satellites working together, usually in low orbit around Earth.
- Nvidia designs the specialized chips (graphics processors) widely used to train and run AI software.
- SpaceX is the rocket and satellite company founded by Elon Musk.
- The "$19 billion per year" figure is a headline estimate; the article text does not explain how it was calculated.
- Space-based computing faces hard problems such as power supply, heat removal, radiation damage to chips, and the cost of launch.
- The article's body is a single sentence, so the source is thin and should be read with caution. · level: introductory

<details><summary>Original abstract</summary>

SpaceX and Nvidia revealed the chip configuration for Elon Musk's future Starmind constellation.

</details>

## Model architectures and training

### [Cognitive Chunking in Digital Brains? Function-Specific Expert Sets in Mixture of Experts Language Models (Preliminary Report)](https://arxiv.org/abs/2612.00738)
*Jei Blanchard* · `cs.LG` · arXiv:2612.00738v1 · relevance 0.31

- **In one sentence**: A preliminary study of Qwen3-30B-A3B, a mixture-of-experts language model, finds that which experts are active depends mainly on the function being performed (reading, reasoning, writing, tool use) and secondarily on domain (math or code), with function-specific expert sets that are stable enough to hint at expert caching.
- **In plain words**: Large AI language models are often built from many smaller sub-networks, called experts, and only a few are switched on for each piece of text. This report asks whether that switching follows the meaning of the text or the kind of work the model is doing. The authors ran one model on 400 math and programming problems under four task types (reading, reasoning, writing, tool use), and found that the task type explained more of the variation in which experts were used (48%) than the subject area did (37%).</plain>
<parameter name="why">If expert use really depends on the task rather than on individual words, a system could keep the experts for a given task in fast memory and load the rest less often, which could make these models cheaper to run on ordinary hardware. The text only suggests this link; it does not test any caching system, so the practical payoff is unproven.</plain>
<parameter name="background">- Mixture of Experts (MoE): a model design where a router sends each token to a small subset of specialist sub-networks, so only part of the model works on each token.
- Routing: the step where the model decides which experts handle a given token.
- Expert caching: keeping frequently needed experts in fast memory to avoid reloading them.
- Variance explained (48%, 37%): the share of differences in expert use that can be attributed to a factor; the remainder is unexplained by these factors.
- Chance overlap: how much two sets of experts would overlap if chosen at random; the paper reports overlap below this level.
- Preliminary report: an early study that has not been peer reviewed in its final form and may change.
- **Background needed**:  · level: research-level
- Matched keywords: mixture of experts

<details><summary>Original abstract</summary>

Mixture of Experts (MoE) language models route tokens to a subset of experts, but it is not yet clear whether routing follows the meaning of the text or what the model does with it. To investigate this, we identified and tested four common functions a model can perform when working on a problem - reading, reasoning, writing, and tool use - across two domains, mathematics (math) and programming (code). We ran Qwen3-30B-A3B on 400 problems under each of the four functions, generating 1,600 traces. We measured expert use by each expert's contribution to layer output, rather than by frequency of selection. We found that function accounted for 48% of the variation in expert use and domain for 37%; experts used for different functions within the same problem overlapped less than chance would predict, and the difference persisted for identical tokens. Our results suggest that expert use is organized by function and stable enough across items to support expert caching mechanisms, which would reduce the memory needed to serve these models outside high-performance data centers.

</details>

### [Beyond Reweighting: Architectural Post-Training for Reasoning LLMs](https://arxiv.org/abs/2612.02014)
*BoHao Chen* · `cs.AI` · arXiv:2612.02014v1 · relevance 0.28

- **In one sentence**: The paper proposes Architectural Post-Training (APT), which rewires a pretrained reasoning LLM's computation graph, freezes the backbone, and trains only inserted modules, illustrated with a decision head and a looped three-stage Transformer.
- **In plain words**: Most ways of adapting today's AI reasoning models change either the numbers inside the model or the instructions wrapped around it, but not the structure of how it computes. This paper proposes changing the structure itself: it adds new modules to an already-trained model while keeping the original core frozen. The authors show two examples, one that makes a model give quick probability-based decisions instead of long written reasoning, and one that reuses a middle block several times as "thinking in place."
- **Why it matters**: It offers a different axis for adapting reasoning models, trading written chain-of-thought tokens for internal computation, which matters for cost and speed. The text is a proposal with two demonstrations and a reference implementation; it does not report benchmark results in the given text, so its practical value is not yet shown.
- **Background needed**: - Reasoning language model: a large AI model that works through problems step by step, often writing out a long "chain of thought" before answering.
- Pretraining and post-training: the initial large-scale learning on raw data, followed by further tuning (for example on examples or feedback) to shape behavior.
- Backbone and freezing: the backbone is the main pretrained network; freezing it means its weights are locked and only new add-on parts are trained.
- Computation graph: the map of how data flows through the model's layers; rewiring it changes the route the computation takes.
- Decision head: an added output component that produces probabilities over a small set of choices.
- Looped reasoner: a model that repeatedly passes data through the same block, so more passes means more internal computation without more written tokens.
- SWE-bench Verified: a public benchmark of software-engineering tasks drawn from real code repositories, used to test AI coding agents. · level: research-level
- Matched keywords: transformer, pretraining, architecture

<details><summary>Original abstract</summary>

Adaptation of reasoning language models is dominated by data-driven post-training: parameter reweighting tunes the values of existing parameters and harness adaptation tunes the surrounding scaffold, but neither changes what the model computes. We propose Architectural Post-Training (APT), a post-training paradigm whose primary free variable is the architecture rather than the data: APT rewires the pretrained computation graph in place, freezes the backbone, and trains only the inserted modules, preserving the world knowledge and behavioral conventions acquired during pretraining and post-training while costing orders of magnitude less data and compute than training a new architecture from scratch. We validate the paradigm on two model families that are otherwise trained from scratch. Attaching a decision head to a long-context reasoning model turns it into an instant decision model that emits explicit probabilities over a small action set in a single step, replacing verbose chain-of-thought generation with committed decisions. Splitting the Transformer into three stages and iterating a frozen middle core a variable number of times turns it into a looped reasoner, trading explicit chain-of-thought tokens for latent computation. These instantiations are evidence for the paradigm, not its definition. We separate the loosely related work that circulates under the "System One model" and "Recursive Language model" labels, formulate APT as constrained adaptation of new modules, specify an evaluation protocol on a public leaderboard and on SWE-bench Verified in both wall-clock time and token consumption, and provide a reference implementation.

</details>

## Machine learning theory

### [Fine-Grained Analysis of Adam's Implicit Bias Near the Minimizer Manifold](https://arxiv.org/abs/2612.00236)
*Kaixin Zhang, Haodong Wen, Xinghan Li et al.* · `cs.LG` · arXiv:2612.00236v1 · relevance 0.28

- **In one sentence**: This paper derives the limiting dynamics and implicit bias of Adam and related adaptive methods when the second-moment decay scales as 1-β2 = Θ(η^α) with 1 ≤ α < 2, extending prior results for the α = 2 case near a manifold of loss minimizers.
- **In plain words**: Training a neural network means nudging its settings downhill on a loss landscape, and many different settings can reach the same low loss. This paper studies which of those low-loss solutions the popular Adam optimizer tends to settle on, and how that depends on a tuning choice (how fast a running average of gradient sizes forgets old values). It extends earlier analysis to a wider range of that tuning choice and reports the resulting limiting behavior, with convergence guarantees for staying near the set of good solutions.
- **Why it matters**: Knowing which solutions an optimizer prefers, and why, bears on how models generalize, and Adam is among the most used training methods. The text indicates the results depend on the scaling regime, with a distinct extra drift term at α = 1, but the broader practical impact is not established in the text.
- **Background needed**: - Learning rate (η): the step size in gradient descent; small η means small steps.
- Implicit bias: the tendency of a training method to pick one solution among many that fit the data equally well.
- Sharpness: how steeply the loss curves around a solution; flatter solutions are often linked to better generalization.
- Adam: an optimizer that scales each parameter's step by a running average of squared gradients; β2 controls how long that average remembers past values.
- Minimizer manifold: a connected set of parameter settings that all reach minimum loss.
- Timescales: different parts of the system change at different speeds; here the model parameters and the Adam scaling factors evolve at different rates.
- Stochastic dynamics: behavior driven by random noise, such as mini-batch sampling or label noise.
- Katzenberger (1991): a classical result on limits of fast-slow random processes, which this work generalizes. · level: research-level
- Matched keywords: implicit bias

<details><summary>Original abstract</summary>

The implicit bias of stochastic gradient descent (SGD) has been widely studied. But the implicit bias of Adam, one of the most widely used adaptive gradient methods (AGMs), remains less well understood. A key difficulty is that the model parameters and the adaptive preconditioner evolve on different timescales, depending on how $1-\beta_2$ scales with the learning rate $\eta$, where $\beta_2$ is the second-moment decay coefficient. Under the scaling $1-\beta_2=\Theta(\eta^2)$, termed the "2-scheme", Li et al. (2025) characterized Adam's dynamics near a manifold of loss minimizers and showed that Adam implicitly reduces a form of sharpness different from that associated with SGD. In practice, however, $1-\beta_2$ can be much larger than $\eta^2$, motivating the study of the scaling $1-\beta_2=\Theta(\eta^\alpha)$ with $\alpha < 2$. In this work, we resolve the case where $1 \leq \alpha < 2$. We derive the limiting dynamics of AGMs, including Adam, over $O(\eta^{-2})$ iterations and characterize the resulting implicit bias with $1 \leq \alpha < 2$, along with the convergence guarantees for approaching and remaining near the minimizer manifold. Under label noise, we recover the sharpness characterization of the 2-scheme for $1 < \alpha < 2$, while an additional drift arising from third-order terms leads to a different implicit bias at $\alpha=1$. To obtain these results, we develop a new framework for analyzing coupled stochastic dynamics with multiple timescales near a manifold. Technically, this framework generalizes the ideas of Katzenberger (1991) and sheds light on the limiting behavior characterization of a broader class of stochastic processes.

</details>

### [Conformal Structure Optimisation under a Matched Guarantee](https://arxiv.org/abs/2612.00622)
*Fanyi Wu, Zihan Yu, Samuel Kaski et al.* · `cs.LG` · arXiv:2612.00622v1 · relevance 0.22

- **In one sentence**: The paper builds a Bayesian conformal prediction framework that uses highest predictive density regions under multimodal predictive distributions, and compares conformal optimisation strategies for set size under a PAC coverage guarantee.
- **In plain words**: Conformal prediction is a way to attach a range of likely answers to a model's prediction, with a statistical promise that the true answer falls inside that range as often as stated. This paper asks when a smarter shape for those ranges, based on Bayesian "highest density" regions that can handle several separate peaks of likelihood, makes the ranges noticeably smaller. The authors report that across unimodal, multimodal, overlapping and misspecified settings, these candidate shapes cut set size by up to 47%, with the biggest gains when the peaks are well separated.
- **Why it matters**: Shorter prediction ranges with the same coverage promise matter for any decision that relies on uncertainty bounds, such as medical or engineering prediction. The text does not establish how broadly the results transfer beyond the settings it tests, so the scope of the gain should be read from the paper itself.
- **Background needed**: - Prediction set: a range or collection of possible outcomes given with a prediction, instead of a single value.
- Coverage guarantee: a statistical promise that the true outcome lands inside the set at least a stated fraction of the time.
- Conformal prediction: a model-free method that builds such sets from past errors on held-out data.
- Bayesian posterior predictive distribution: the model's updated belief about new outcomes after seeing data.
- Highest predictive density (HPD) region: the smallest set of outcomes that holds a given probability mass; it can split into several pieces when the distribution has multiple peaks (multimodal).
- PAC guarantee: "probably approximately correct," a high-probability version of a coverage promise.
- Data splitting: dividing data into training and calibration parts, which affects both model quality and set width. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Conformal prediction (CP) is a widely used model-free uncertainty quantification technique that provides prediction sets with finite sample statistical coverage guarantees. While CP guarantees marginal coverage, the size and shape of its prediction sets depend on the choice of non-conformity scores and the underlying predictive model. When the underlying predictive model is complex or multimodal, incorporating the highest predictive density (HPD) regions derived from Bayesian posterior predictive distributions can give more adaptive and substantially smaller prediction sets. However, it remains unclear when and to what extent HPD regions improve CP set efficiency, and how different conformal optimisation strategies affect this improvement. Here, we provide a systematic construction and optimisation framework for Bayesian CP under multimodal predictive distribution, and study when HPD set geometry produces material efficiency gains. We also evaluate different conformal optimisation approaches under the same PAC coverage guarantee and quantify their relative efficiency across unimodal, multimodal, overlapping distributions, and under model misspecification. Across the four settings, HPD candidates reduce CP set size by up to 47%. The gain will be the most obvious when the multimodal distribution is well-separated. Our results also demonstrate that Bayesian CP-set efficiency depends jointly on HPD geometry, statistical coverage, data splitting allocation, and the characteristics of the optimisation parameters.

</details>

## Large language models

### [Evaluating Sparse, Dense, and Hybrid Retrieval-Augmented Generation for Sinhala Question Answering](https://arxiv.org/abs/2612.01982)
*Aneegha Thithiesha Mahabaduge, Nisansa de Silva* · `cs.CL` · arXiv:2612.01982v1 · relevance 0.16

- **In one sentence**: An empirical comparison of sparse (BM25), dense (BGE-M3), and hybrid retrieval for retrieval-augmented question answering in Sinhala across three datasets, using three language models and paired bootstrap significance tests.
- **In plain words**: Language models often answer questions better when they can first look up relevant passages from an outside source. This paper checks how well different search methods work for Sinhala, the language spoken in Sri Lanka, which has far fewer resources than English. The authors found that a newer meaning-based search method beat a classic keyword method, that combining the two worked best overall, and that answers still fell short when the search missed the right passage.
- **Why it matters**: Most retrieval-augmented generation research is in English, so results for a low-resource language like Sinhala help show whether those methods carry over. The finding that retrieval errors are a main limit suggests that improving search may matter more than changing the language model, though the text does not test this claim directly.
- **Background needed**: - Retrieval-augmented generation (RAG): a language model first searches a document collection for relevant text, then writes its answer using that text.
- Sparse retrieval (BM25): classic keyword matching that scores documents by shared words.
- Dense retrieval (BGE-M3): converts text into numerical vectors so that passages with similar meaning are found even without shared words.
- Hybrid retrieval: combines keyword and meaning-based search results.
- Oracle condition: the system is given the correct passage directly, showing an upper bound on what better search could achieve.
- Paired bootstrap test: a statistical method that repeatedly resamples the test results to check whether differences between systems are likely real.
- Low-resource language: a language with little digital text and few tools compared with English. · level: intermediate

<details><summary>Original abstract</summary>

Retrieval-Augmented Generation (RAG) can improve question answering by providing language models with relevant external context, but its effectiveness for Sinhala remains underexplored. This study evaluates sparse, dense, and hybrid retrieval strategies for Sinhala question answering across three datasets: SQAD, SiQuAD, and SinhalaMMLU. We compare BM25, dense retrieval using BGE-M3, and hybrid retrieval, alongside no-retrieval and oracle conditions where applicable, and evaluate downstream generation using three language models. On SQAD and SiQuAD, BGE-M3 substantially outperformed BM25, while hybrid retrieval achieved the strongest overall retrieval performance. Hybrid retrieval also generally achieved the best non-oracle generation performance across all three datasets. Paired bootstrap analysis found that 87 of 126 generation-level comparisons were statistically significant, with hybrid retrieval outperforming the no-retrieval baseline in all 27 comparisons. Oracle retrieval significantly outperformed hybrid retrieval in 16 of 18 comparisons where available, indicating that retrieval errors remain an important limitation. Human evaluation further highlighted the limitations of automatic lexical metrics for Sinhala answers. These findings demonstrate the importance of retrieval quality for Sinhala RAG.

</details>

### [Tree-Constrained Adaptive Coverage Search for Knowledge Extraction Attacks against Retrieval-Augmented Generation](https://arxiv.org/abs/2612.00801)
*Wenyun Li, Guiping Cao, Xiangyuan Lan et al.* · `cs.CL` · arXiv:2612.00801v1 · relevance 0.14

- **In one sentence**: TCACS is a black-box framework that uses a topic taxonomy and a frontier search guided by novelty and redundancy signals to extract more chunks of private corpus content from RAG systems under a fixed query budget.
- **In plain words**: Retrieval-augmented generation (RAG) is a setup where a chatbot looks up passages from a private document collection before answering. This paper studies how an outside user could abuse that lookup step by asking many carefully chosen questions and piecing together the sensitive text the system holds. The authors propose a method, TCACS, that organizes questions by topic and steers its search toward topics that seem to match the hidden documents, aiming to recover rare content as well as common content.
- **Why it matters**: It points to a privacy risk for deployed RAG products: leakage can build up gradually through ordinary-looking queries, not only through one obvious attack. The text reports results on three datasets and three commercial RAG backbones, with the method best or tied-best in 24 of 27 settings, but the findings are only as strong as the paper's own experiments and I have not seen the full evaluation.
- **Background needed**: - Retrieval-augmented generation (RAG): a language model answers using passages fetched from an external database.
- Knowledge extraction attack: repeatedly querying a system to reconstruct the data it stores.
- Black-box: the attacker sees only inputs and outputs, not the model's internals.
- Chunk Recovery Rate: the share of the stored text pieces (chunks) that the attack manages to recover.
- Shadow response: an answer generated without retrieval, used as a baseline for comparison.
- Long-tail knowledge: rare, less common material that is harder to reach than frequent topics.
- Query budget: the limited number of questions an attacker can send. · level: research-level

<details><summary>Original abstract</summary>

Retrieval-augmented generation (RAG) enhances the reliability of large language models by grounding their outputs in external knowledge bases. However, the same retrieval interface can be exploited by knowledge extraction attacks (KEAs) to systematically recover sensitive corpus content. Existing KEAs often assume prior knowledge of corpus topics and lack an effective mechanism for balancing broad exploration with focused exploitation, leaving long-tail knowledge poorly covered under limited query budgets. To address these limitations, we propose Tree-Constrained Adaptive Coverage Search (TCACS), a black-box extraction framework that probes a dataset-agnostic taxonomy and uses semantic discrepancies between target and retrieval-free shadow responses to identify corpus-relevant branches. TCACS then performs feedback-aware frontier search, combining structural priors with novelty--redundancy signals to prioritize promising regions and progressively refine saturated nodes. Experiments across three datasets and three commercial RAG backbones show that TCACS achieves the best or tied-best results in 24 of 27 settings, improving the Chunk Recovery Rate by up to 12.07% over the strongest baseline. Its resilience to defenses at different RAG stages further exposes the difficulty of preventing cumulative leakage through natural interactions, highlighting practical privacy risks in deployed RAG systems.

</details>

## Computer vision

### [Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models](https://arxiv.org/abs/2612.00656)
*Hikaru Shijo, Yutaka Yoshihama, Yasunori Ishii et al.* · `cs.CV` · arXiv:2612.00656v1 · relevance 0.13

- **In one sentence**: A fine-tuning method for CLIP-style vision-language models that uses soft concept-visibility scores from a large vision-language model to penalize alignment with attributes absent from the image, evaluated on CUB and Oxford-IIIT Pet.
- **In plain words**: Image-and-text AI models like CLIP can be confidently wrong, claiming an image shows a feature (such as a bird's wing color) that is not actually there. This paper proposes a way to retrain such a model so it is discouraged from matching images to features that are likely not visible. The authors report that this reduces these false claims on two image datasets while also improving classification.
- **Why it matters**: Hallucination, meaning confident claims about things not present, is a practical concern for AI systems used in recognition tasks. The approach is worth noting because it changes the training objective itself rather than only adjusting outputs, but the text gives only a brief summary, so how broadly it generalizes beyond these two datasets is unclear.
- **Background needed**: - CLIP: a model trained to match images with text descriptions, used for zero-shot recognition (labeling things without task-specific training).
- Contrastive learning: training that pulls matching image-text pairs together in an internal "embedding" space and pushes mismatched pairs apart.
- Hallucination here: the model assigns high confidence to an attribute that is not in the picture.
- LVLM: a large vision-language model, a bigger AI that can look at images and answer questions about them; here it supplies the visibility scores.
- Soft visibility score: a graded estimate (not just yes/no) of how likely a concept is visible in the image.
- CUB and Oxford-IIIT Pet: standard image datasets of bird species and pet breeds, used as test benchmarks. · level: intermediate

<details><summary>Original abstract</summary>

Vision-Language Models (VLMs) such as CLIP achieve strong performance in zero-shot recognition, but often suffer from hallucination, assigning high confidence to visual attributes absent from the image. This issue arises because conventional contrastive learning optimizes only relative similarity between positive and negative pairs and does not explicitly penalize alignment with absent concepts. In this work, we propose a fine-tuning framework to mitigate hallucination in VLMs. Based on concept visibility scores predicted by a large vision-language model (LVLM), we introduce a contrastive learning objective with soft concept visibility that aligns image embeddings with visually supported concepts while suppressing responses to likely invisible ones. Experiments on CUB and Oxford-IIIT Pet show that the proposed method effectively reduces hallucinated attributes while improving classification performance.

</details>

### [Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution](https://arxiv.org/abs/2612.00983)
*Luyang Xiao, Zijiu Yang, Yong Liu et al.* · `cs.CV` · arXiv:2612.00983v1 · relevance 0.12

- **In one sentence**: Proposes XSR, a one-step diffusion model for real-world image super-resolution that uses x-prediction (predicting the clean signal directly) and a three-stage training pipeline with LoRA adapters and distillation to improve fidelity to the low-resolution input.
- **In plain words**: This paper is about making blurry or low-resolution photos sharp again using AI, while keeping the result faithful to the original image. Existing methods often produce sharp-looking textures that do not match the input. The authors train a model that predicts the clean image directly, and then compress a slow multi-step version into a single step so it runs faster.
- **Why it matters**: Image upscaling is a common task, and the paper targets a known trade-off between looking realistic and staying true to the source. The text reports state-of-the-art results on several benchmarks, but the summary does not give the specific numbers, so the size of the gain is unclear from this text alone.
- **Background needed**: - Super-resolution: reconstructing a high-resolution image from a low-resolution one.
- Diffusion model: an AI method that generates images by gradually removing noise, usually over many steps.
- Fidelity vs. perceptual quality: how faithful the output is to the input versus how realistic it looks.
- x-prediction vs. velocity prediction: two ways a network can be trained to remove noise; x-prediction outputs the clean image directly.
- DiT (diffusion transformer): a transformer-based backbone for diffusion models.
- LoRA adapters: small add-on weight modules that adapt a large pre-trained model cheaply.
- Distillation: training a fast student model to imitate a slower teacher model, here reducing many steps to one. · level: research-level

<details><summary>Original abstract</summary>

Diffusion models substantially improve perceptual quality in real-world image super-resolution through rich generative priors. However, existing methods still struggle to preserve fidelity to the low-resolution input, often leading to inconsistencies in reconstructed textures. Recently, JiT has demonstrated that x-prediction, which directly predicts clean features, enables more accurate denoising than velocity prediction, offering a new perspective for improving reconstruction fidelity. Motivated by this insight, we propose XSR, a one-step x-prediction diffusion model for faithful image super-resolution. Specifically, we introduce a training-friendly three-stage training pipeline: (i) training a multi-step super-resolution model by integrating low-resolution guidance into the attention mechanism of a pre-trained DiT-based diffusion model; (ii) developing an x-Predict transformation block alongside LoRA adapters in the model, enabling it to directly predict clean features from noisy ones; and (iii) distilling the multi-step super-resolution model into a one-step super-resolution model. As a result, XSR achieves state-of-the-art performance in both reconstruction fidelity and perceptual quality across multiple benchmark datasets while enabling efficient inference with only a single diffusion step.

</details>

## Reinforcement learning

### [$\delta$-APO: Domain Adaptive Policy Optimization for Large Multimodal Learning](https://arxiv.org/abs/2612.02008)
*Thanh-Dat Truong, Huu-Thien Tran, Vinh-Tiep Nguyen et al.* · `cs.LG` · arXiv:2612.02008v1 · relevance 0.30

- **In one sentence**: The paper proposes δ-APO, a reinforcement-learning fine-tuning method that adapts a large multimodal model to an unlabeled target domain using sequence-level rewards derived from Maximum Mean Discrepancy objectives, without a learned reward model.
- **In plain words**: Large vision-and-language AI models often perform worse when used on data that looks different from what they were trained on, and the new data usually has no answer labels. This paper describes a way to adjust such a model using labeled examples from the original domain and unlabeled examples from the new one. It scores the model's answers with two signals that compare how the two sets of inputs and responses look, and then updates the model with a reinforcement-learning method.
- **Why it matters**: Adapting models to new domains without labels is a practical problem for deployed AI systems, so the approach may be relevant to that work. The text reports state-of-the-art results on several multimodal adaptation benchmarks, but it gives no specific numbers in this summary, so the size of the gain is unclear.
- **Background needed**: - Large Multimodal Models (LMMs): AI models that take in both images (or other inputs) and text and generate text.
- Distribution shift: when the data a model sees after deployment differs from its training data.
- Unsupervised domain adaptation: adjusting a model to a new data source without labeled answers from that source.
- Reinforcement learning from rewards: training a model by scoring its outputs and nudging it toward higher-scoring ones.
- Group Relative Policy Optimization (GRPO): a reinforcement-learning method that compares several sampled answers to the same input to decide which to favor.
- Maximum Mean Discrepancy (MMD): a statistical distance that measures how different two sets of samples are.
- Reference model: a fixed copy of a model used as a stable source of representations.
- Risk bound: a mathematical guarantee limiting how much error the adapted model can have on the target data, under stated assumptions. · level: research-level
- Matched keywords: policy gradient, reward model

<details><summary>Original abstract</summary>

Large Multimodal Models (LMMs) encounter distribution shifts when deployed in environments without target response annotations. Unsupervised domain adaptation addresses this setting, but adapting variable-length responses requires feedback that guides transfer while preserving multimodal correctness. To address this problem, we propose Domain-Adaptive Policy Optimization DAPO or ($\delta$-APO), which derives sequence-level rewards from labeled source pairs and unlabeled target inputs without a learned reward model. Our $\delta$-APO approach presents two complementary signals: a domain discrepancy reward that guides target behavior toward correct source behavior, and a compatibility reward that discourages input-inconsistent alignment. Both arise as analytical witnesses of explicit Maximum Mean Discrepancy objectives over frozen reference-model representations. Group Relative Policy Optimization uses these rewards to update the LMM without human preferences or a learned value function. We establish that the dual rewards recover the adaptation policy gradient, characterize compatibility separation, and derive a target-risk bound under behavior sufficiency. Experimental results across different multimodal domain adaptation benchmarks show the State-of-the-Art (SOTA) performance of our proposed method.

</details>

### [Instability of Meta-Learning Intrinsic Rewards for Policy Gradient Reinforcement Learning](https://arxiv.org/abs/2612.00694)
*Dilith Jayakody, Domenic Rosati, Janarthanan Rajendran* · `cs.LG` · arXiv:2612.00694v1 · relevance 0.23

- **In one sentence**: The paper shows that meta-learned intrinsic rewards (LIRPG-style) can collapse to near-random policies in high-dimensional domains with a shared policy-value encoder, attributing this to large, high-variance value losses from dense, non-stationary rewards, and reports that decoupling policy and value optimization with phasic policy gradient methods helps.
- **In plain words**: Reinforcement learning is a way of training software agents by rewarding good actions. This paper looks at a method that learns its own internal "bonus" rewards to help agents learn when outside rewards are rare. The authors find that in complex, high-dimensional settings this method can fail badly, especially when the agent trains on these internal rewards alone, and they trace the cause to noisy, constantly shifting training signals that overwhelm the shared parts of the network. Separating the policy and value parts of training is reported as a simple fix.
- **Why it matters**: Learned reward shaping is a popular idea for sparse-reward problems, so a documented failure mode in high-dimensional settings matters for anyone building on it. The text does not say how widely the failure occurs beyond the domains studied, so its generality is an open question.
- **Background needed**: - Reinforcement learning: an agent learns by trying actions and receiving reward signals.
- Policy: the agent's rule for choosing actions; value function: an estimate of how good a situation is in future reward terms.
- Policy gradient: a family of methods that adjust the policy directly based on reward feedback.
- Intrinsic reward: an internal bonus signal the agent gives itself, as opposed to the task's external (extrinsic) reward.
- Meta-learning: learning the learning signal itself, here the intrinsic reward, across tasks or training runs.
- Shared encoder: one neural network front end that both the policy and value parts use, so their training updates interact.
- Phasic policy gradient: a variant that trains the policy and value parts separately to reduce interference.
- Non-stationary: the reward target keeps changing over training; high variance means the training signal is noisy. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Meta-learned intrinsic rewards are a powerful tool for shaping policy learning in reinforcement learning, particularly when extrinsic rewards are sparse, delayed, or unavailable. Learning Intrinsic Rewards for Policy Gradient (LIRPG) RL methods introduced this paradigm and serves as the foundation on which subsequent meta-learned intrinsic reward methods are built. While LIRPG and LIRPG-based methods have shown strong results in low-dimensional domains, their behavior in high-dimensional domains, where the policy and value networks use a shared encoder, remains poorly understood. In this work, we analyze meta-learned intrinsic rewards in high-dimensional domains and uncover a consistent failure mode, particularly when training with intrinsic rewards alone, where performance collapses to near-random behavior. We identify the root cause as dense, non-stationary intrinsic rewards inducing large and high-variance value losses that dominate shared encoder updates, suppressing policy learning. We further demonstrate that decoupling policy and value optimization, using existing phasic policy gradient methods, is one simple and effective approach to addressing this issue.

</details>

## AI safety and alignment

### [CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models](https://arxiv.org/abs/2612.01116)
*Saikat Mondal, Deeksha Varshney, Mamta et al.* · `cs.CL` · arXiv:2612.01116v1 · relevance 0.25

- **In one sentence**: CulturaVerse is a black-box, single-turn jailbreak framework that rewrites harmful requests using culturally grounded figurative language in six Indian languages and reports high attack success rates across 13 LLMs.
- **In plain words**: Companies train chatbots to refuse harmful requests, but those safeguards can sometimes be bypassed by rephrasing the request. This paper proposes a way to disguise harmful requests using local cultural references, symbols, and figurative sayings in English, Bengali, Hindi, Marathi, Punjabi, and Urdu. The authors report that many tested models, including Gemma3-27B and Gemini2.0-Flash, often complied with these disguised requests, with average attack success rates above 93% for those two models.
- **Why it matters**: It points to a gap in safety testing: defenses tested mainly on translated or generic-style prompts may miss harm expressed through culture-specific figurative language, which matters for the many non-English users of these systems. The text does not describe how the transformations were validated or whether the results hold outside the tested models, so the scope of the findings should be checked against the full paper.
- **Background needed**: - Large language models (LLMs) are chatbots or text models trained on huge amounts of text.
- "Alignment" means post-training steps (such as instruction tuning and preference optimization) that teach models to refuse harmful requests.
- A "jailbreak" is a prompt crafted to get a model to ignore its safety training.
- "Black-box, single-turn" means the attacker only sees inputs and outputs, and sends one message per attempt.
- Attack Success Rate (ASR) is the share of attempts that get a harmful response; refusal rate is the share that get declined.
- Figurative language means metaphor, symbolism, and idiom rather than literal wording. · level: intermediate
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Large language models (LLMs) are aligned through instruction tuning, preference optimization, and other post-training techniques intended to align their behavior with human values and safety policies. These techniques aim to make models refuse requests for harmful content. However, aligned LLMs still remain vulnerable to jailbreak attacks that preserve harmful intent while altering the surface form of a request. While prior work has examined multilingual jailbreaks, most approaches rely on translated prompts or generic stylistic obfuscation, and overlook harmful intent expressed through culturally grounded figurative language. In this work, we introduce CulturaVerse, the first multilingual attack framework to evaluate robustness of LLM safety alignment using culturally grounded figurative transformations across Indian languages. CulturaVerse transforms harmful queries using language-specific cultural references, symbolism, and figurative expression across English, Bengali, Hindi, Marathi, Punjabi, and Urdu. We evaluate 12 open-source and one proprietary LLMs under a black-box single-turn setting. Our experiments demonstrate that CulturaVerse significantly weaken the safety alignment across models and languages. Large models such as Gemma3-27B and Gemini2.0-Flash frequently achieve more than 93% Attack Success Rates (ASR) on average with very low refusal behavior, while models focused on Indian languages such as Krutrim-1 and Sarvam-M also exhibit substantial vulnerabilities across Indian languages

</details>

### [Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior](https://arxiv.org/abs/2612.00242)
*Daniel Vennemeyer, Saptarshi Ghosh, Yidan Jin et al.* · `cs.CL` · arXiv:2612.00242v1 · relevance 0.19

- **In one sentence**: The paper proposes Natural Language Dictionaries (NLD), a method that learns natural-language descriptions of sub-behaviors (e.g., types of sycophancy) from examples as trainable soft prompts, then finds activation directions that track and steer each one, and reports better description-direction alignment and selectivity than PCA and sparse autoencoders across sycophancy, deception, and emotion.
- **In plain words**: Researchers often treat a broad trait of AI chatbots, such as flattering users (sycophancy), as one thing, even though different answers can show it in different ways. This paper introduces a method that learns a small set of plain-language labels for these separate ways directly from example responses, and then finds patterns inside the model that match and can adjust each label. The text reports that these labels matched their internal patterns more closely than those from two standard techniques, and that they detected the behavior in new datasets about as well as or better than those techniques and expert-written categories.
- **Why it matters**: Being able to name and separately control the distinct components of a behavior like sycophancy could help with auditing and steering models, and the paper's comparisons are a concrete, checkable claim. Its practical value beyond the three tested behaviors is not established by the text.
- **Background needed**: - LLM: a large language model, the kind of AI that generates text.
- Activations: the internal numerical signals a model computes while processing text.
- Steering: nudging a model's internal activations along a direction to change its behavior.
- Soft prompt: a learned, trainable set of numbers used as a prompt in place of written words.
- PCA (principal component analysis): a standard statistical method that finds the main directions of variation in data.
- Sparse autoencoder (SAE): a tool that tries to break a model's internal signals into a set of more interpretable features.
- Sycophancy: a model telling users what they want to hear rather than what is accurate. · level: research-level
- Matched keywords: deception, sycophancy

<details><summary>Original abstract</summary>

Large language model (LLM) research often treats broad behaviors such as sycophancy as a single unit. Yet responses that share a broad behavior can reflect separate underlying behaviors. One sycophantic response may agree with the user, while another praises them. These are more than differences in wording, since the model itself represents these behaviors separately. But splitting a broad behavior by hand may miss this internal structure, and methods such as PCA and sparse autoencoders (SAEs) produce descriptions that often sound plausible but fail to track their directions. We propose Natural Language Dictionaries (NLD), which learns a small set of natural-language descriptions directly from examples of the behavior. Each description starts as a trainable soft prompt that the model uses to rate how strongly a response expresses it. NLD trains these prompts so that their ratings together explain how responses with the behavior differ from one another, and then finds directions in the model's activations that track and steer each one. Across social sycophancy, deception, and emotion, NLD's descriptions consistently match their directions more closely than those of PCA and SAEs. NLD dictionaries are also more selective, as steering along one entry changes its own behavior more than the others. Finally, both NLD's descriptions and its directions detect the behavior in new datasets, matching or exceeding PCA, SAEs, and expert taxonomies.

</details>

## Interpretability

### [A Time Series is Worth 24 Features: Reading Time Series Shapes with Sparse Autoencoders](https://arxiv.org/abs/2612.01593)
*Ilya Kuleshov, Artyom Sabitov, Alexey Zaytsev* · `cs.LG` · arXiv:2612.01593v1 · relevance 0.25

- **In one sentence**: The paper trains a sparse autoencoder on a vision-language model's activations for time-series plots, using palette augmentations to split features into content (signal shape) and style (color) banks, and finds that the content bank carries most of the information the model uses to answer questions.
- **In plain words**: Some AI systems answer questions about charts by looking at a picture of the data, such as a line graph. This paper asks which internal signals in such a model actually track the shape of the data rather than the colors used to draw it. The authors recolor the same plots, train a tool that sorts the model's internal features into "content" and "style" groups, and switch off each group to see what the model still needs.
- **Why it matters**: Understanding which internal features a model relies on is central to interpretability, and this paper suggests that a visual model's readings of time-series plots can be separated from superficial colour cues. The text does not show how far the result generalizes beyond the setup described, so its wider significance is uncertain.
- **Background needed**: - Vision-language model: an AI that takes images and text and answers questions about them.
- Time series: a sequence of measurements over time, such as prices or sensor readings, often shown as a line plot.
- Sparse autoencoder: a tool that breaks a model's internal activity into a small number of separate, interpretable features.
- Palette augmentation: recoloring the same plot to create varied training examples without changing the data.
- Zero-out intervention: switching off a group of features to see how much the model's answers depend on them. · level: research-level
- Matched keywords: sparse autoencoder

<details><summary>Original abstract</summary>

Plots let vision-language models answer questions about time series by reading patterns such as trends, cycles, and spikes. The model sees those patterns alongside the colors used to draw them, so a simple change of palette can alter its visual representation even when the underlying signal is identical. In fact, the very features that respond to a change in the signal often respond to recoloring as well. We use palette augmentations to train a sparse autoencoder to separate these two sources of variation into content and style banks. Zero-out interventions show that the content bank carries most of the information the reconstructed model uses to answer questions about the time series, with little contribution from the style bank.

</details>

### [Exact Solutions and Topological Phase Transitions to Boolean Logic in Minimal RNNs](https://arxiv.org/abs/2611.38168)
*Damiano Anselmi* · `cs.LG` · arXiv:2611.38168v1 · relevance 0.25

- **In one sentence**: A minimal tanh RNN is trained on binary addition with carry, and the paper claims the training yields exact, zero-error Boolean-style logic regions in latent dimensions d=2, 3, 4, which are then reused as a fixed adder module inside a multiplication controller.
- **In plain words**: This paper studies whether a small recurrent neural network, a type of AI model that processes sequences one step at a time, can learn to add binary numbers perfectly rather than approximately. The authors report that, with a special penalty during training, the network's internal states settle into distinct regions that behave like exact logic gates, and they claim this holds for any sequence length. They also use this adder as a fixed building block for multiplication.
- **Why it matters**: Interpretability work that finds exact, human-readable algorithms inside a neural network is uncommon and could matter for trustworthy AI. However, the abstract makes strong claims (guaranteed zero error for arbitrary lengths, "Super AI", infinite-horizon reasoning) that the summary text alone does not substantiate, so the scope of the evidence should be checked against the full paper.
- **Background needed**: - Recurrent neural network (RNN): a model that reads a sequence step by step, keeping a hidden state as memory.
- Latent space: the hidden vector of numbers inside the network where its internal "thinking" happens.
- tanh activation: a function squashing values into the range -1 to 1, used inside the network.
- Binary addition with carry: adding 0/1 digits, passing a carry bit to the next position, like grade-school addition in base 2.
- Dyadic rationals: numbers like 1/2, 3/4 that have finite binary expansions, representable exactly in computers.
- Topological phase transition: a sudden qualitative change in the structure of a system's solutions, borrowed from physics.
- Interpretability: work to understand what computations a trained model actually performs. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

The mechanistic interpretability of Recurrent Neural Networks (RNNs) executing exact algorithmic tasks remains challenging, as continuous latent spaces typically entangle logic within approximate, non-convex manifolds. We study continuous binary addition with carry using a minimal RNN with hyperbolic tangent activation. Introducing a saturated penalty---the repulsive dead-zone loss---on datasets of 256, 64, and even 16 additions, we show that the optimization landscape abruptly undergoes a topological phase transition to Boolean logic. Rather than stagnating in local minima, this transition quantizes the dynamics into compact, infinitely stable logical regions separated by a finite gap and mapped into their interiors, guaranteeing zero error over arbitrary sequence lengths. We prove exact invariance and zero-error execution in latent dimensions $d=2,3,4$. Crucially, the domain of structurally stable exact solutions includes nonempty open subsets in parameter space encompassing a dense set of dyadic rationals, ensuring that an appropriately optimized RNN inevitably converges into error-absorbing logical regions with infinite zero-error stability without requiring infinite precision. We further demonstrate hierarchical composability by using the exact neural adder as an immutable Arithmetic Logic Unit directed by a lightweight, memoryless neural controller to orchestrate sequential shift-and-add multiplication with absolute zero error over arbitrary lengths. Decomposing complex tasks into a hierarchy of topologically protected, statistically certain micro-tasks thus enables continuous dynamical systems to construct exact logical scaffolding. Serving as a proof of concept for the verticalization of AI via structurally stable neural modules, this result provides a robust path toward a "Super AI'' capable of infinite-horizon reasoning.

</details>

## AI for mathematics

### [Formal Semantics and Machine-Checked Metatheory for General Fault Trees in Lean 4](https://arxiv.org/abs/2612.02057)
*Adnan Rashid* · `cs.LO` · arXiv:2612.02057v1 · relevance 0.38

- **In one sentence**: A reusable Lean 4 formalization of Boolean semantics for general fault trees (AND, OR, NOT, NAND, NOR), with machine-checked proofs of structural properties, Boolean laws, semantic equivalence, and monotonicity of positive trees, illustrated on a satellite solar-array deployment case study.
- **In plain words**: Fault trees are diagrams engineers use to work out how combinations of component failures can lead to a whole system failing. This paper builds a shared, computer-checked foundation for writing such diagrams in the Lean 4 proof assistant, so that different safety analyses can reuse the same definitions instead of each defining their own. The authors prove that trees built only from "positive" gates (no negation) behave monotonically, meaning more failures never make the top-level failure disappear, and they test the framework on a satellite solar-array deployment model.
- **Why it matters**: Safety-critical systems such as spacecraft need failure analyses that can be checked rather than trusted on inspection, and a common semantic base could let many such analyses be verified in one place. The text does not report comparisons with other tools or measures of how much effort this saves in practice, so the size of the benefit is unclear.
- **Background needed**: - Fault tree analysis: a logic diagram where basic component failures are combined with AND/OR-type gates to determine whether a top-level system failure occurs.
- Boolean logic: statements that are only true or false; AND, OR, NOT, NAND (not-and), NOR (not-or) are its basic operations.
- Monotonicity: if a system fails under some set of failures, it still fails when more components fail. Positive trees (no NOT-type gates) have this property; negated gates can break it.
- Interactive theorem prover: software (here Lean 4) in which mathematical statements and proofs are written and mechanically checked.
- Metatheory: proofs about the formal language itself (its structure and rules), not just about individual fault trees. · level: intermediate
- Matched keywords: Lean, theorem proving, theorem prover

<details><summary>Original abstract</summary>

Fault Tree Analysis (FTA) is widely used to model and analyze failure propagation in safety-critical systems. While interactive theorem proving has been applied to formalize fault-tree analyses, comparatively less attention has been devoted to reusable semantic foundations upon which multiple verified analyses can be systematically developed. This paper presents an executable semantic framework for general fault trees in the Lean 4 interactive theorem prover. The framework defines a unified abstract syntax supporting AND, OR, NOT, NAND, and NOR gates, together with Boolean semantics over finite sets of failed basic events. We develop a machine-checked metatheory covering structural properties, Boolean algebraic laws, semantic equivalence, and monotonicity. The positive fragment is characterized within the general language, and we formally prove that every positive fault tree is semantically monotone. The effectiveness of the framework is demonstrated through the formalization of a satellite solar-array mechanical deployment. The case study shows that realistic engineering fault trees can be represented, executed, and verified using the generic semantic infrastructure without requiring model-specific semantic definitions or monotonicity proofs.

</details>

### [LeanExplore Bench: A Benchmark for Lean 4 Declaration Search](https://arxiv.org/abs/2612.00494)
*Justin Asher, Pietro Pellegrino* · `cs.LG` · arXiv:2612.00494v1 · relevance 0.26

- **In one sentence**: LeanExplore Bench is a 3,200-query benchmark for evaluating search engines over Lean 4 declarations drawn from Mathlib, with four query types and scores for four hosted engines, a BM25 baseline, and the authors' own engine Lumen.
- **In plain words**: Mathematicians who write proofs in the Lean programming language rely on a shared library called Mathlib, which holds thousands of named results. This paper builds a test set of 3,200 search questions, each linked to the library entries that answer it, to measure how well different search tools find the right entries. Among the outside tools tested, Lean Finder scored highest, while the authors' own tool Lumen scored highest overall, though it was tuned on the same benchmark's development split.
- **Why it matters**: Finding the right existing result is a daily bottleneck for people formalizing mathematics, and a shared benchmark lets different search tools be compared on equal terms. The finding that counting additional correct answers raises hosted-engine scores by 8 to 12 points suggests that how relevance is judged matters as much as the search method itself. The text does not show how these scores carry over to real users or to other libraries.
- **Background needed**: - Lean 4: a proof assistant and programming language in which mathematical statements and proofs can be checked by a computer.
- Mathlib: the large community library of formalized mathematics written in Lean.
- Declaration: a named definition, theorem or lemma in the library.
- Search engine benchmark: a fixed set of queries with known correct answers, used to compare tools.
- BM25: a classic keyword-matching ranking method, used here as a simple baseline.
- MRR@10 (mean reciprocal rank at 10): a score for how high the first correct answer appears in the top 10 results; higher is better.
- Development split: a portion of the data used for tuning, separate from the portion used for final testing. · level: research-level
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

We present LeanExplore Bench, a benchmark for search engines that index Lean 4 declarations. It consists of 3,200 queries about Mathlib, split evenly across four types of query: names and keywords; natural language; formal statements and proof states; and questions derived from Lean Zulip threads. Every query is paired with one or more Mathlib declarations that answer it. We report scores for four hosted engines, a BM25 baseline, and Lumen, the development version of LeanExplore. Among the hosted engines, Lean Finder leads with an MRR@10 of 83.4, ahead of LeanSearch at 73.6, Octo Search at 67.0, and LeanExplore at 48.4. Lumen, which we designed on the benchmark's development split and which searches the descriptions that the query writer saw, scores 92.5. A query often has correct answers beyond the declaration it was written for, and counting them raises the scores of the hosted engines by 8 to 12 points. The dataset and the code are public.

</details>

## Robotics and embodied AI

### [DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation](https://arxiv.org/abs/2612.00916)
*Yuheng Zhao, Jianshu Hu, Zhiyuan Guan et al.* · `cs.RO` · arXiv:2612.00916v1 · relevance 0.16

- **In one sentence**: DexLaWAM is a language-conditioned bimanual dexterous manipulation policy that predicts future visual features with a latent world model and is supervised with future object poses and their relation to end-effectors, reporting 42.7% overall task performance on DexJoCo and outperforming π0.5, GR00T-N1.5, and LaWAM.
- **In plain words**: Robots that use two hands with many fingers to handle objects need to understand fine contact details between the hands and the things they touch. This paper proposes a robot control model that first imagines what the scene will look like next, then uses that imagined information to pick actions, and it is trained with extra hints about where objects will be and how the hands sit relative to them. The authors report that on their two-handed tasks in the DexJoCo benchmark it reaches 42.7% overall task performance, higher than the three baseline systems they compare against.
- **Why it matters**: Dexterous two-handed manipulation is harder than gripper-based work, and the paper targets a specific gap: coarse visual features miss object detail. The text reports only a single benchmark score and does not say how large the gains are in absolute terms or whether they hold on real robots, so its broader significance is uncertain.
- **Background needed**: - Policy: the learned rule that maps what a robot sees and is told to what it does next.
- World model: a system that predicts how the scene will change; a latent version predicts compressed feature summaries rather than raw images.
- Pretraining on egocentric data: learning from first-person video of humans doing tasks before fine-tuning on robots.
- Dexterous manipulation: using multi-fingered hands, as opposed to simple two-jaw grippers.
- Bimanual: using both hands together.
- Action chunk: a short sequence of planned robot movements produced at once.
- VLM (vision-language model): a model that jointly processes images and text.
- End-effector: the tool or hand tip at the end of a robot arm.
- Baselines: π0.5 and GR00T-N1.5 are other robot foundation models; LaWAM is the latent world-action model this work builds on. · level: research-level

<details><summary>Original abstract</summary>

Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric data, but extending their success to dexterous manipulation tasks remains challenging because the coarse-grained nature of latent feature representations makes it difficult to fully model the fine details of interactions between dexterous hands and objects. To better incorporate object-awareness into action generation, we introduce DexLaWAM, a geometry-supervised latent world-action framework for language-conditioned bimanual dexterous manipulation. Building on a pretrained latent action model, the policy predicts future visual features from the current observation and instruction. A joint interaction encoder aggregates the predicted future features into compact tokens via learnable queries, which are then applied to the action expert. During policy training, future object poses and their relation with end-effectors are used as supervision for grounding the generation of tokens with geometric knowledge. Conditioned on the combination of generated visual tokens, predicted world states, and semantics from VLM, an object-aware action expert would be able to generate action chunks without explicit object pose inputs at inference time. On the bimanual tasks of DexJoCo, DexLaWAM reaches 42.7$\%$ in terms of overall task performance, significantly surpassing $\pi_{0.5}$, GR00T-N1.5, and LaWAM.

</details>

### [Can Policy Structure Compensate for Simplified Training Environments in Autonomous Driving?](https://arxiv.org/abs/2612.02001)
*Simon Idoko, Arun Kumar Singh* · `cs.RO` · arXiv:2612.02001v1 · relevance 0.16

- **In one sentence**: A learned cross-entropy-method trajectory optimizer, trained with imitation and reinforcement learning only on straight roads in a lightweight simulator, transfers zero-shot to CARLA and is evaluated on Longest6 v2 and custom traffic scenarios.
- **In plain words**: Self-driving software usually learns in detailed, expensive simulators with many road types and traffic situations. This paper asks whether a well-designed decision structure can make up for training in a much simpler, straight-road virtual world. The authors train a driving controller in that simple setting and test it, without further tuning, in the more complex CARLA simulator.
- **Why it matters**: It suggests that how a policy is structured may reduce how much costly simulation is needed before transfer to harder conditions, which matters for cheaper development of driving systems. The text does not establish how general this is beyond CARLA and the listed benchmarks, and the policy relies on privileged information (exact positions, speeds and lane boundaries) that real vehicles do not get directly.
- **Background needed**: - Autonomous driving policy: the decision-making component that chooses steering and speed.
- CARLA and Longest6 v2: a standard open driving simulator and a benchmark route set within it; driving score and route completion are the headline metrics.
- Cross-entropy method: a sampling-based optimizer that repeatedly samples candidate plans, keeps the best, and refits its sampling distribution.
- Imitation learning (copying expert demonstrations) and reinforcement learning (learning from reward) are combined here.
- Privileged information: ground-truth state the agent sees in simulation but a real car would have to estimate.
- Zero-shot transfer: running the trained policy in a new environment without any further training.
- Baselines named in the text include PDM-Lite, CaRL, Think2Drive and Roach. · level: research-level

<details><summary>Original abstract</summary>

Autonomous driving requires policies that can handle different road layouts, traffic conditions, and the behavior of surrounding vehicles. However, training across these diverse scenarios in an advanced simulator can be computationally expensive. In this work, we investigate whether the policy structure can compensate for simplified training environments and support transfer to more complex driving conditions. We propose a structured, continuous-action driving policy modeled as a learned trajectory optimizer. Specifically, we develop a learned variant of the cross-entropy method (LCEM), trained exclusively in a lightweight simulator containing only straight roads using a combination of Imitation and Reinforcement Learning. Operating on privileged information---specifically instantaneous actor positions, velocities, and lane boundaries---the policy transfers directly to CARLA without fine-tuning. On the standard Longest6 v2 benchmark, the transferred policy achieves a driving score of 61 and 91\% route completion, with results comparable to other evaluated baselines and higher scores than Think2Drive and Roach on both metrics. Moreover, in custom scenarios involving slow-moving traffic and static parked vehicles, our approach substantially outperforms all evaluated baselines. We also discuss several factors that help or prevent the successful transfer from simple training environments to more complex CARLA scenarios. Specifically, we show that route reference waypoints play a key role -- preprocessing the agent's reference lines on Longest6 v2 improves the driving score to 68 and route completion to 98\%, leaving a five-point driving score gap to PDM-Lite and CaRL.

</details>

## Security and cryptography

### [zk-Sable: Per-Client Zero-Knowledge Proofs of Batched, Bit-Exact LLM Inference with Open Weights](https://arxiv.org/abs/2612.01392)
*Tomer Solberg* · `cs.CR` · arXiv:2612.01392v1 · relevance 0.17

- **In one sentence**: zk-Sable adds a zero-knowledge layer on top of the Sable proof system so each client gets a roughly 0.8 MiB proof that a batched, bit-exact integer LLM inference was done correctly, without revealing other clients' prompts or replies, using recursive proof composition with stated soundness bounds.
- **In plain words**: The paper is about proving that an AI language model really produced a particular reply to a particular prompt, without showing anyone the private data of the other users in the same batch. The authors wrap an existing proof system in extra proof layers, which shrinks each client's proof to about 0.8 MiB and lets a client check it in about a second. The proofs were timed on GPUs for several 32B-scale models, with the proved version of the model being somewhat less accurate than the standard full-precision one.
- **Why it matters**: Being able to check that a hosted model ran as claimed, while keeping users' data private, matters for trust in outsourced AI services. The text reports measured costs and accuracy losses, but its security claims rest on stated assumptions (such as an ideal-permutation model of Poseidon2 and forked-transcript arguments) that a specialist would need to review; it is not yet clear how these results would be used in practice.
- **Background needed**: - Zero-knowledge proof: a way to convince someone a statement is true without revealing the underlying secret data.
- Recursive proofs: proofs that verify other proofs, so several proof checks are folded into one smaller proof.
- Quantization: storing model numbers as low-precision integers to make computation cheaper and exactly reproducible.
- Bit-exact inference: the computation gives identical outputs down to the last bit, so it can be re-checked.
- Soundness error: the chance a cheating prover gets a false proof accepted; smaller (like 2^-101) is better.
- Random oracle / Fiat-Shamir: a standard idealization that turns interactive proofs into non-interactive ones via a hash function.
- Perplexity and MMLU: common measures of language model quality; lower perplexity is better, higher MMLU score is better.
- Poseidon2: a hash function designed to be efficient inside proof systems. · level: research-level

<details><summary>Original abstract</summary>

Sable proves that a committed, integer-quantized transformer produced a given reply from a given prompt, bit for bit, but its proofs are hundreds of MiB, are not zero-knowledge, and reveal every sequence of a batch. zk-Sable turns a Sable proof of a batch into a zero-knowledge proof of about 0.8 MiB per client, which reveals that client's own statement and hides the other clients' prompts and replies, the trace and the main proof; the model and its weights are public. Two recursive layers in Sable's proof system prove the main verifier, then the first layer's verifier and the batch statement; a third proves the second's verifier in zero knowledge. We prove the final layer statistical zero-knowledge (honest-verifier; non-interactive in the programmable random-oracle model; computational as implemented with ChaCha20) and knowledge sound in the random-oracle model. Each layer's round-by-round soundness error is at most 2^-103.4 per hash evaluation, and the composition's 2^-101.4 in an ideal-permutation model of Poseidon2, assuming that the recorded circuits compute their verifiers, which we test, and that Fiat-Shamir keeps the per-layer bound for the main proof and the inner layers. On one RTX PRO 6000 GPU, for Qwen2.5-32B, Qwen3-32B and Qwen3-30B-A3B with up to four sequences of 4,096 tokens or one of 16,384, each ending in a 16-token greedy reply, the main proof takes 99 to 713 s and the recursion adds a median of 17 to 32%, after a one-time preparation per model and shape; each client's proof verifies in about 1 s. On eight GPUs, under the same assumptions and our argument for forked transcripts, the 45-layer GLM-5.3-Flash is proved at 4K and 16K tokens in 147 to 396 s, and warm recursion adds 186 to 316 s per batch. The proved integer function loses accuracy: WikiText-2 perplexity is 1.9 to 8.3% above BF16 (up to 9.9% on 16K-token PG-19 windows) and MMLU 1.4 to 1.6 points lower.

</details>

### [Verifiable Tabular Foundation Models](https://arxiv.org/abs/2612.00649)
*Ulrich A\"ivodji, L\'eo Gagnon, Marc-Olivier Killijian et al.* · `cs.CR` · arXiv:2612.00649v1 · relevance 0.13

- **In one sentence**: The paper builds a SNARK-based verifiable computation system that proves correct classification by TabPFN v2, an open-weight tabular foundation model, with an offline phase covering in-context learning and an online phase covering per-query inference.
- **In plain words**: The paper asks whether a machine-learning model that makes predictions on spreadsheet-style data can come with a short mathematical receipt showing it ran correctly, without re-running the whole model. The authors do this for TabPFN v2, an openly available model, and report that a classification can be proved in a few seconds. They also note that splitting the work into a one-time setup step and a per-query step yields a related kind of proof, which they call Proof of In-Context Learning.
- **Why it matters**: Being able to check that a deployed AI service really ran the stated model matters when outputs drive decisions. The reported gains are relative to prior work proving LLM inference, and the text does not say how those comparisons were set up, so they should be read as the authors' own claims. The paper does not claim zero-knowledge privacy for its proofs.
- **Background needed**: - Verifiable computation: a way for a prover to convince a verifier that a computation was done correctly, without the verifier redoing it.
- SNARK: a short, quickly checkable proof of this kind, here with proofs under 2 MB that verify in hundreds of milliseconds.
- Tabular foundation model: a large pretrained model for rows-and-columns data that makes predictions from examples given in its input, with no further training.
- In-context learning: the model learns a task from examples supplied at prediction time rather than by updating its weights.
- Zero-knowledge: proofs that reveal nothing beyond the claim's truth; this paper explicitly does not provide it.
- Context compression: shrinking the example data fed to the model to speed up inference, at some cost in accuracy. · level: research-level

<details><summary>Original abstract</summary>

With the increasing ubiquity of AI systems comes the need for more robust guarantees with respect to those deployed systems. Cryptographic primitives such as Verifiable Computation are appropriate tools for certifying critical properties about deployed services in general. In this work, we demonstrate for the first time that Tabular Foundation Models (TFMs) can be subjected to Verifiable Computation techniques while maintaining practical performance levels. More precisely, our prototype proves correct classification in the order of seconds. To achieve this, we build off of TabPFN v2, an open-weight TFM, and design an efficient SNARK system to prove its correct execution. Practical efficiency is attained by exploiting the structure of TabPFN v2 to separate our protocol in offline/online phases, where the offline phase proves in-context learning and may be executed once per training set while the online phase supplies proofs of correct inference. Interestingly and of independent interest, this separation yields a new notion of Proof of Learning for free. We provide a detailed discussion on this matter highlighting properties specific to this new notion, which we call Proof of In-Context Learning. We also make use of recent advances in context compression to make gains in online efficiency at a small cost in offline efficiency and accuracy. Our experiments demonstrate online proving times in less than $2$ seconds with proofs smaller than $2$MB verifiable in hundreds of milliseconds. We do not claim zero-knowledge for these proofs. Compared to prior art focused on proving LLM inference in zero-knowledge, this represents an improvement of up to $50\times$, $12\times$ and $100\times$ respectively.

</details>

## Algorithms and complexity

### [Circuit complexity of $\operatorname{CLIQUE}$ with a logarithmic negation budget](https://arxiv.org/abs/2611.41792)
*Bruno Andrades* · `cs.CC` · arXiv:2611.41792v1 · relevance 0.21

- **In one sentence**: The paper proves that any polynomial-size Boolean circuit computing the CLIQUE(n, floor(n/2)) function needs at least (1/2)log n − log log n − O(1) NOT gates, which is tight up to a constant factor by a prior result of Fischer.
- **In plain words**: The paper studies how many "negation" switches a computer circuit needs in order to solve a standard graph problem: deciding whether a graph with n vertices contains a clique (a group of vertices all connected to each other) of half its size. It shows that a circuit of polynomial size must use at least about half the logarithm of n, minus smaller terms, NOT gates. The authors note this matches an earlier upper bound by Fischer up to a constant factor.
- **Why it matters**: Lower bounds on how many NOT gates are needed are a precise way to ask how much the "negation" step matters in circuit computation, and the result is close to the known best possible. The text does not say what broader consequences it has, so its wider significance is unclear from this summary alone.
- **Background needed**: - Boolean circuit: a network of AND, OR and NOT gates computing a yes/no function of inputs.
- Size: the number of gates; polynomial size means it grows only as a polynomial in n.
- NOT gate: a gate that flips a bit; circuit complexity sometimes counts these separately from AND/OR gates.
- CLIQUE(n, k): the problem of deciding whether an n-vertex graph contains k vertices that are all pairwise connected; here k = floor(n/2).
- Logarithm: log n grows very slowly; "log log n" is the logarithm of that.
- Asymptotic bounds: "up to a constant factor" means the lower and upper bounds differ only by a fixed multiplier as n grows. · level: research-level

<details><summary>Original abstract</summary>

We show that any polynomial-size circuit computing $\operatorname{CLIQUE}(n,\lfloor n/2\rfloor)$ uses at least $\frac12\log n-\log\log n-O(1)$ $\operatorname{NOT}$ gates. This is optimal up to a constant factor by a result of Fischer.

</details>

### [Exponential Lower Bounds on Semidefinite Programming Relaxations for CSPs](https://arxiv.org/abs/2612.02300)
*Pravesh K. Kothari, Andrew D. Lin* · `cs.CC` · arXiv:2612.02300v1 · relevance 0.14

- **In one sentence**: The paper proves that semidefinite extended formulations approximating Max 3-XOR within a factor of 2-ε need size exp(√n), improving a prior exp(log²n/loglog n) bound, and extends the result to CSPs whose predicates support pairwise uniform distributions.
- **In plain words**: The paper studies how big a computer program must be to solve certain puzzle-like optimization problems approximately, where many yes/no conditions must be satisfied at once. It shows that one popular family of methods, semidefinite programs, needs a size that grows exponentially with the square root of the problem size, which is a stronger limit than was previously known. The authors say the proof was produced with help from an AI system, which they describe as having developed the technical steps.
- **Why it matters**: Lower bounds like this show limits on what a whole class of efficient algorithms can achieve, which matters for theory of approximation. The text does not show wider consequences beyond this model, and the AI-assisted proof process is itself noted as a point of interest, though the text gives little detail on how reliable that process was.
- **Background needed**: - Constraint satisfaction problem (CSP): a set of conditions on variables, where the goal is to satisfy as many as possible.
- Max 3-XOR: each condition involves three variables and says their XOR (parity) is a given value; the task is to satisfy as many as possible.
- Approximation factor: an algorithm that is guaranteed to get within a stated fraction of the best possible answer.
- Semidefinite programming (SDP): a convex optimization method that relaxes hard problems into more tractable matrix problems.
- Extended formulation: a way to encode an optimization problem as a linear-style program with extra helper variables; its size measures how hard the method is.
- Positive semidefinite (PSD) rank: a matrix measure that equals the smallest size of such a formulation; lower bounds on it give lower bounds on formulation size.
- Pairwise uniform distribution: a distribution where any two variables look like independent random coin flips.
- Fourier moments: a way of breaking a function into parity-like components, used here as a technical tool. · level: research-level

<details><summary>Original abstract</summary>

We prove that every semidefinite extended formulation that approximates Max 3-XOR to within a factor of $2-\epsilon$ requires $\exp(\sqrt{n})$ size, improving the previous lower bound of $\exp(\log^2 n/\log\log n)$ [LRS15]. More generally, our lower bound extends to approximating any constraint satisfaction problem to a factor better than a uniformly random assignment whenever the predicate supports a pairwise uniform probability distribution. Our results follow from improving the lower bound of [LRS15] on the positive semidefinite rank of a matrix associated with a CSP instance. The proof was developed by trying to tinker with the argument of [LRS15] with GPT-6 Astra Pro. We asked GPT to factorize the noisy $\mathrm{T}_\rho Q$ factor in the positive semidefinite decomposition of the pattern matrix and bound the separating functional in terms of the high-degree Fourier moments of the factor. All technical ideas in executing this plan are due to GPT Astra Pro.

</details>

## Programming languages and formal methods

### [Quantum Program Verification Needs a New SAT/SMT Solver](https://arxiv.org/abs/2612.00595)
*Mingsheng Ying* · `cs.PL` · arXiv:2612.00595v1 · relevance 0.21

- **In one sentence**: The paper formalises a new kind of SAT/SMT satisfiability problem arising in quantum program verification, defines a logic of quantum predicates with laws and an additive normal form, and gives algorithms for solving it on that normal form.
- **In plain words**: Checking that a program is correct is easier when a computer can automatically answer yes-or-no questions about its logical conditions. This paper argues that verifying quantum programs needs a similar kind of automatic question-answering, but one built for quantum conditions, which behave differently from ordinary true-or-false ones. The authors define such a logic, give rules for manipulating these conditions symbolically, and describe algorithms for the resulting satisfiability questions.
- **Why it matters**: Quantum programs are hard to check, and the authors say the missing solver tool is a practical bottleneck for building verification tools. The work is a foundation for future solver design, so its value depends on whether those tools are built and perform well; the text does not report any implementation or benchmark results.
- **Background needed**: - SAT/SMT solver: a program that decides whether a logical formula can be made true, used widely to check classical software.
- Program verification: mathematically proving a program meets its specification.
- Quantum predicate (effect): a quantum analogue of a yes/no condition, represented by a measurement-like operator that gives a degree of "truth" between 0 and 1 rather than true or false.
- Boolean propositional logic: the ordinary true/false logic that classical solvers handle.
- Normal form: a standard rewritten shape for expressions, here a sum-based one, that makes them easier to analyse and compare. · level: research-level

<details><summary>Original abstract</summary>

SAT/SMT solvers have become an enabling technology in classical program verification. In this paper, we show that a new form of SAT/SMT problem arises naturally in quantum program verification and has become a key bottleneck in the development of efficient verification tools. We then formalise this problem in a logical language of quantum predicates (also called effects in the quantum foundations literatures), analogous to Boolean propositional logic. Technically, we introduce the syntax of quantum predicates and develop a series of logical laws that enable their symbolic manipulation and reasoning. In particular, we establish an additive normal form for quantum predicates. Building on these results, we develop algorithms for solving the SAT/SMT problems for quantum predicates in additive normal form. We hope that these ideas and results lay a theoretical and algorithmic foundation for the design and implementation of dedicated SAT/SMT solvers for quantum program verification.

</details>

### [Software Engineering After Human Comprehension? Review the Checks Instead of Code](https://arxiv.org/abs/2612.01434)
*Christoph Treude* · `cs.SE` · arXiv:2612.01434v1 · relevance 0.15

- **In one sentence**: The paper argues that AI coding agents' output should be accepted on the basis of independently established verification checks rather than line-by-line human review, proposing "review by exception" with human review reserved for specifications, verification mechanisms, and changes outside pre-authorized classes.
- **In plain words**: AI coding tools can now produce code faster than people can read and check it. The authors suggest that instead of having a person read every change, teams should decide whether to accept code based on automated checks that were set up independently, and have humans look closely only at the rules for those checks and at changes that fall outside approved categories. They also discuss where this approach may fall short.
- **Why it matters**: As AI writes more software, the bottleneck shifts to human review, and this paper proposes a different way to organize that work. It draws on a 1980s essay by Lisa Bainbridge about people struggling to spot rare failures in automated systems, and it links to wider questions about AI safety and governance. The text is a short position statement, so its practical value depends on how well the idea works in real settings, which the excerpt does not show.
- **Background needed**: - Coding agents: AI systems that write and modify software with little step-by-step human input.
- Code review: a process where developers read and approve changes before they are merged into a project.
- Verification criteria: automated tests or formal checks that decide whether code meets its requirements.
- Specifications: written descriptions of what software is supposed to do; the checks are measured against them.
- Bainbridge's "irony of automation" (1983): automated systems leave humans supervising rare failures they have little practice handling, and their skills fade over time.
- AI governance: rules and oversight arrangements for how AI systems are built and used. · level: intermediate

<details><summary>Original abstract</summary>

Coding agents can write code faster than developers can review it. Simply attempting to accelerate code review does not address two problems that Bainbridge identified more than 40 years ago: human operators struggle to detect infrequent failures and gradually lose the skills required to intervene when automation fails. To establish a more scalable approach to accepting agent-written code, we argue that acceptance should be based on independently established verification criteria rather than manual review of every change. We propose \emph{review by exception}, in which human review is required for changes to specifications and verification mechanisms and for changes outside predefined, authorized classes. We also discuss the limitations of review by exception and its implications for software engineering practice, AI safety, and AI governance.

</details>

## Systems and networking

### [Multi-Tier Autonomic Resource Orchestration Framework for Dynamic Service Elasticity across Federated Cloud Environments](https://arxiv.org/abs/2612.00723)
*Nitin Sikri* · `cs.DC` · arXiv:2612.00723v1 · relevance 0.15

- **In one sentence**: Proposes Cloud-SAP, a five-layer autonomic (self-adjusting) resource orchestration framework that uses feedback control loops at each layer to scale tenant applications across hybrid and federated clouds, with a proof-of-concept on OpenNebula.
- **In plain words**: Cloud providers rent out computing power, and customer applications need to keep running well when demand rises and falls. This paper describes a framework that manages that capacity in five coordinated layers, from individual machines up to negotiation between different cloud providers. The authors report, based on their own experiments and simulations, that it cut deployment cost by 20% compared with scaling solutions that work at only one layer.
- **Why it matters**: Keeping service quality steady while controlling cost across several cloud providers is a practical problem for companies running hybrid or multi-provider setups. The text gives only the authors' own experimental results and does not describe the test workloads or comparison in detail, so the 20% figure should be read as their claim rather than an independently verified result.
- **Background needed**: - Cloud computing: renting computing servers and storage over the internet, often from providers such as commercial data-centre firms.
- Autoscaling: automatically adding or removing capacity as demand changes. "Horizontal" means adding more machines; "vertical" means giving existing machines more CPU or memory.
- Feedback control loop: a cycle that measures a system, compares it with a target, and adjusts it, like a thermostat.
- Autonomic computing: systems that manage themselves with little human intervention.
- Containers: lightweight, packaged software units that can be started and moved quickly.
- Federated cloud: several independent cloud providers cooperating so one customer can use resources from more than one.
- OpenNebula: an open-source platform for building and managing cloud infrastructure.
- Quality of Service (QoS): measurable guarantees about speed, reliability and availability for a service. · level: intermediate

<details><summary>Original abstract</summary>

The Cloud-SAP framework employs a layered autonomic computing strategy to retain Quality of Service (QoS) of tenant applications in heterogeneous and distributed cloud environments. Cloud computing uses a layered architecture composed of five levels: first, execution environment controllers (EAC); second, containerised workload orchestrators (CWO); third, application stack managers (AS); fourth, cloud instance provisioners (CP); and fifth, "federated cloud" (FC) manager for negotiating between providers. Adaptive scaling through horizontal and vertical provisioning is facilitated by feedback control loops at all levels. A proof-of-concept implementation on OpenNebula and extensive experiments and simulations validate the approach. The results indicate that the solution reduces the cost of deployment by 20% as compared to single-layer scaling solutions, while enabling consistent application performance through coordinated decisions made across abstraction layers. The architecture is ideal for hybrid and federated clouds with efficient collaboration of multiple providers for dynamic workloads. This approach offers an agnostic federation model for providers and a reference architecture that can be reused for enterprise cloud systems with complex multi-layered resource management.

</details>

### [Effective Parallel Discrete Event Simulation on NUMA Machines through Ubiquitous Simulation-Object State](https://arxiv.org/abs/2612.01528)
*Francesco Quaglia* · `cs.DC` · arXiv:2612.01528v1 · relevance 0.10

- **In one sentence**: The paper proposes replicating the state of every simulation object across all (or several) NUMA nodes of a shared-memory multiprocessor so that parallel discrete event simulation threads can read object state locally, and reports integrating this into the open-source PARSIR platform.
- **In plain words**: Modern servers with many processors split their memory into regions that are fast for nearby processors and slower for distant ones. This paper tackles that slowdown for software that simulates many interacting objects over time. Instead of trying to place each object's data on the best memory region, the authors keep copies of each object's state on several regions, so whichever processor runs it can read it locally.
- **Why it matters**: Memory placement is a practical bottleneck for large parallel simulations, and the approach targets workloads that shift over time, where static or dynamic placement is hard. The text does not give performance results, so its practical benefit cannot be judged from this text alone.
- **Background needed**: - NUMA (Non-Uniform Memory Access): in multi-processor machines, each processor reaches its own memory faster than memory attached to other processors.
- Parallel discrete event simulation (PDES): simulating a system as a set of objects that exchange timestamped events, run across several processor threads at once.
- Replication: keeping several copies of the same data so that reads can be served nearby; updates must then be propagated to every copy.
- Read-intensive workload: one where data is read far more often than it is written, which makes keeping copies cheap.
- PARSIR: an open-source simulation platform for shared-memory machines on Linux/POSIX systems, as named in the text. · level: research-level

<details><summary>Original abstract</summary>

One of the characteristics of modern multiprocessor machines is Non-Uniform-Memory-Access (NUMA). It has been integrated in the chipset in order to enable scalability of memory accesses by different CPUs to different RAM zones, in particular the NUMA-local ones. At the same time, NUMA-remote zones of memory are accessed with higher latency and imposing higher traffic on the interconnection network across memory components. We face this problem in the context of Parallel Discrete Event Simulation (PDES) by proposing a ubiquity-based solution where the state of any simulation object is present at any time instant in all (or multiple) NUMA-nodes. It can therefore be accessed by the CPU running a worker thread of the PDES engine exploiting NUMA locality. Our solution provides the support for managing the object-state replicas transparently via instrumentation and operating system services. Also, it allows the exploitation of the natural read-intensiveness of real-world workloads for making the cost to update the state replicas negligible. Our solution addresses the core problem related to the impossibility of optimizing (either statically or dynamically) the placement of simulation objects (their states) on the different NUMA-nodes. This is typical in scenarios of non-isotropic variable workloads along the simulation time axis. We integrated our NUMA-ubiquity proposal in the open source PARSIR (PARallel SImulation Runner) platform, which has been recently developed for effectively running PDES on top of shared-memory multiprocessor machines and Posix/Linux operating systems.

</details>

## Human-computer interaction

### [Practice improves performance with uncertainty visualization tasks](https://arxiv.org/abs/2612.00309)
*Benjamin T. Files, Laura R. Marusich, Mark S. Dennison* · `cs.HC` · arXiv:2612.00309v1 · relevance 0.18

- **In one sentence**: A short review arguing that practice with an uncertainty visualization can substantially improve task performance, and that the ranking of visualizations by performance can shift before versus after practice, so evaluations should account for practice effects.
- **In plain words**: Charts that show how uncertain a estimate or forecast is are only useful if people can read them accurately when making decisions. This short paper looks at evidence that people get noticeably better at these tasks with deliberate practice, and that a chart which seems best at first may not be best once people have practiced with each one.
- **Why it matters**: It suggests that comparing visualizations after a single quick test may give a misleading picture of which design works best. The text does not say how large or consistent these effects are across settings, so its reach beyond the evidence it reviews is uncertain.
- **Background needed**: - Uncertainty visualization: graphics that show how reliable a number or prediction is, such as error bars or spreads of possible outcomes.
- Human-computer interaction: the field that studies how people use interfaces and displays.
- Rank ordering: ranking designs from best to worst by how well people perform with them.
- Practice effect: performance improving simply from repeated experience with a task, separate from the design being tested.
- Short paper: a brief write-up, here a review of existing evidence rather than a full new experiment as far as the text shows. · level: intermediate

<details><summary>Original abstract</summary>

Uncertainty visualization is an important tool for helping people make decisions based on estimates, predictions, and other sources of uncertain information. Designing and evaluating the extent to which different visualizations support optimal decision-making is an ongoing effort. In this short paper, we review evidence that purposeful practice with a visualization can substantially improve task performance, and that the rank ordering of task performance using visualizations can change before and after practice. Providing opportunities for practice might not always be practical in every application, but during evaluation it can be helpful to characterize how performance changes with practice to provide a fuller understanding of performance attributable to the visualization used.

</details>

### [Visualizing distributions of vehicle trajectories through naturalistic environments](https://arxiv.org/abs/2612.00233)
*Benjamin T. Files, Laura R. Marusich, Mark S. Dennison* · `cs.HC` · arXiv:2612.00233v1 · relevance 0.14

- **In one sentence**: Two online experiments (N=256 and N=250) compare five ways of visualizing distributions of vehicle trajectories in mixed urban/rural settings, measuring how well people perform an interception task with each display across practice.
- **In plain words**: This study asks how best to draw many possible paths that vehicles might take through towns and countryside, so that people can make good decisions about them. Participants did a task where they had to intercept a moving vehicle, each seeing one of five kinds of display. Displays that showed the full spread of possible paths (spaghetti plots and density contours) helped more than ones showing only one likely path or only start and end points, though the two spread-showing displays performed about equally well after practice.
- **Why it matters**: Showing uncertainty about where a vehicle may go matters for traffic and autonomous-vehicle interfaces, where a single predicted path can hide real alternatives. The text suggests that distribution-style displays may be useful, but it reports only two online lab-style experiments, so its reach to real driving or safety-critical settings is unclear.
- **Background needed**: - Trajectory: the path of a moving object over time.
- Spaghetti plot: many thin lines, one per possible path, drawn together.
- Density contour plot: shaded or outlined bands showing where paths concentrate.
- Interception task: participants must reach a point where a moving vehicle will be, judged from the display.
- Practice effects: performance improves with repeated trials and feedback, which can narrow differences between designs.
- Online experiment: participants complete the study remotely, usually through a web browser. · level: intermediate

<details><summary>Original abstract</summary>

Distributions of vehicle trajectories through mixed urban/rural environments are challenging to visualize for a number of reasons. To assess which candidate visualizations of trajectories might support better task performance across the course of practice, we conducted two online experiments with human participants. In each experiment, participants completed a trajectory interception task in one of five possible visualization conditions. In the first experiment (N=256), after substantial improvements in task performance due to practice, the spaghetti plot and density contour plot slightly out-performed two visualizations that showed a single most likely trajectory, with all four far out-performing a visualization that showed only the start- and end-points for each trajectory. Experiment 2 (N=250) used a more complex version of the task, with results indicating that the spaghetti and density contour visualizations substantially out-performed the others. Taken together, these findings illustrate the advantages of visualizations that explicitly represent the distribution of trajectories, rather than showing only a single most likely trajectory. The surprisingly similar performance of the spaghetti and density contour visualizations following practice suggest that performance differences among distributional displays might be short-lived when participants have the opportunity to learn from iterated task performance with feedback.

</details>

## Information theory

### [Approaching the Bit Limit: Lossless Latent Compression with Rate-Verifiable Environments](https://arxiv.org/abs/2612.01165)
*Yu-Chieh Chao, Weyl Lu, Yubei Chen et al.* · `cs.CV` · arXiv:2612.01165v1 · relevance 0.13

- **In one sentence**: The paper builds simple visual test environments with exactly known semantic entropy and uses them to evaluate a progressive latent-space compression method (PLLC) against known lower bounds on coding rate, then applies it to Caltech-101 classification and Cityscapes segmentation.
- **In plain words**: Compression programs shrink data, but for natural images nobody knows the true minimum size, so it is hard to tell how good a compressor is. This paper builds simple synthetic image worlds where the minimum amount of information needed for the task is known exactly, and uses them to check a new method that compresses the internal representations of image-recognition models. On those test worlds the method keeps the original task accuracy at sizes close to the known minimum, and on real photo datasets it compresses the representations while keeping the models' performance.
- **Why it matters**: Most learned image compression is judged by comparing against other methods rather than against a known limit, so a testbed with a measurable target could make progress easier to diagnose. The link to real data is still unproven: the text says the synthetic environments do not match natural images, and the real-data results only show that performance is preserved, not that the rate is near optimal.
- **Background needed**: - Lossless/lossy compression: storing data in fewer bits; the "rate" is bits per item.
- Entropy: the average amount of information (in bits) needed to describe something; a lower bound on how small a lossless code can get.
- Latent representation: the compact internal numbers a neural network computes from an input.
- Quantized bottleneck: forcing those numbers onto a small set of discrete levels so they can be stored as bits.
- Rate regularization: a training penalty that pushes the model to use fewer bits.
- Downstream task: the final job the model performs, such as classifying an image or labeling each pixel. · level: research-level

<details><summary>Original abstract</summary>

Classical compression theory follows a rate-verification paradigm: prove a lower bound on the achievable coding rate, then design codes that approach this bound. Learned image compression has largely advanced through empirical comparison instead, partly because the entropy of natural images is unknown and the distance to the optimal rate cannot be directly measured. This paper proposes a step toward bringing rate verification back into learned compression. We construct a series of simple controlled visual environments whose task-relevant semantic entropy is exactly computable, making it possible to evaluate learned compressors by their distance to a known lower bound. These environments are not intended to match the full complexity of natural images; rather, they provide rate-verifiable testbeds for developing and diagnosing compression methods before transferring them to real-world data. Within this framework, we propose Progressive Lossless Latent Compression (PLLC), a unified latent-space method that compresses latent representations of downstream task models. PLLC first learns a quantized bottleneck that meets reference performance, defined as the downstream performance of the original task model before the compression module is inserted. It then progressively strengthens rate regularization. In controlled classification and segmentation environments, this strategy preserves reference performance at coding rates approaching the known semantic entropy lower bounds. We then apply PLLC to real-world Caltech-101 classification and Cityscapes segmentation, where the exact minimum rates for preserving task performance are unknown. On both benchmarks, PLLC compresses the latent representations while maintaining the original task models' downstream performance.

</details>

### [Weight-$6$ Generalized Bicycle Codes with Growing Dimension and Minimum Distance](https://arxiv.org/abs/2611.37930)
*Thamadathil Aswanth, Sakshi Dang, Gyanendra K. Verma et al.* · `quant-ph` · arXiv:2611.37930v1 · relevance 0.13

- **In one sentence**: The paper gives a polynomial description of generalized bicycle quantum codes, derives a minimum-distance formula in terms of polynomial weights, and constructs infinite weight-6 LDPC families whose dimension and distance both grow as Θ(n^{1/3}).
- **In plain words**: This paper is about a family of error-correcting codes designed to protect information stored in quantum computers. The authors describe these codes using polynomials, which makes it easier to work out their core properties, such as how many logical bits they hold and how many errors they can detect or fix. They build new infinite families of such codes in which each check involves only a few bits, and show that both the number of protected bits and the code's error-correcting strength grow with code size.
- **Why it matters**: Quantum codes that stay sparse (low-density) while still growing in capacity and distance are a central goal for practical fault-tolerant quantum computing. The text does not say how these codes compare with other known constructions, so their practical significance is not established here.
- **Background needed**: - Quantum error correction: protecting quantum bits by spreading information across many physical qubits and checking for errors with repeated measurements.
- CSS codes: a construction that builds quantum codes from two classical parity-check matrices.
- Block-circulant matrices: matrices built from shifted copies of a single row pattern, which keeps the structure compact.
- LDPC (low-density parity-check): codes where each check involves only a few bits, which keeps decoding practical.
- Code parameters: n is the number of physical bits, k the number of logical bits protected, and d the minimum distance (the smallest number of errors that can go undetected as a logical error).
- Θ(n^{1/3}): both k and d grow proportionally to the cube root of n. · level: research-level

<details><summary>Original abstract</summary>

Generalized Bicycle (GB) codes form an important class of quantum error-correcting codes constructed within the Calderbank-Shor-Steane (CSS) framework using block-circulant matrices. In this work, we study the polynomial description of GB codes to obtain explicit characterizations of their stabilizers and logical operators, and derive a formula for the minimum distance in terms of polynomial weights. Using this framework, we prove a distance lower bound for a broader construction and prove equality in two parameter regimes. We present explicit constructions of infinite families of GB codes with weight-$6$ stabilizer generators, arising from an asymmetric $(2,4)$ split of row weights in the two circulant blocks. These constructions preserve the low-density parity-check (LDPC) property and achieve dimension and minimum distance both growing as $\Theta(n^{1/3})$, where $n$ denotes the blocklength.

</details>

## High-energy theory and gravity

### [A Variational Approach to Quantum Field Theory](https://arxiv.org/abs/2612.01827)
*Mart\'i Rovira, Vincenzo Greco, Robert Perry et al.* · `hep-th` · arXiv:2612.01827v1 · relevance 0.20

- **In one sentence**: The paper tests whether a neural network can serve as the trial wave function in the variational method, to get non-perturbative energy upper bounds for scalar field theories with quartic couplings as a step toward strongly coupled theories like QCD.
- **In plain words**: Physicists want to know the lowest energy levels of quantum systems where the interactions are too strong for standard approximation methods to work. This paper uses the variational method, which guesses a trial description of the system and gives an upper limit on its energy, and asks whether a neural network can make that guess. The authors study simpler test theories (scalar fields with quartic, or fourth-power, interactions) as a first step.
- **Why it matters**: Strongly coupled theories such as quantum chromodynamics, the theory of the strong nuclear force, are hard to handle with standard tools, so a flexible, general trial description could be useful. The text is only an abstract, though, so it does not show how well the approach works, and its value for QCD remains to be seen.
- **Background needed**: - Quantum field theory: a framework where particles are excitations of underlying fields.
- Perturbation theory: approximating by expanding in a small coupling strength; it fails when the coupling is strong.
- Variational method: choosing a trial state and minimizing its energy; the result is always an upper bound on the true lowest energy.
- Trial wave function (ansatz): the guessed mathematical form of the system's state, which controls how accurate the bound is.
- Neural network: a flexible function with adjustable parameters, here used as the trial state.
- Scalar field theory with quartic coupling: a simple toy model with a spinless field and a fourth-power self-interaction. · level: research-level

<details><summary>Original abstract</summary>

In strongly coupled field theories, perturbation theory cannot be employed to study the low-energy spectrum. Thus, non-perturbative techniques are required. We employ the variational method, a rigorous, non-perturbative approach which provides variational upper bounds on the energy eigenstates of the theory. An essential step in the variational method is the choice of trial wave function. In this work, we study the viability of employing a neural network as our variational ansatz. As a first step towards phenomenologically interesting strongly coupled theories like quantum chromodynamics, we study scalar field theories with quartic couplings.

</details>

### [The Proper-Time Geometry of Scattering Amplitudes](https://arxiv.org/abs/2612.00178)
*Yingxuan Xu* · `hep-ph` · arXiv:2612.00178v1 · relevance 0.20

- **In one sentence**: The paper proposes representing multiloop scattering amplitudes in Schwinger proper-time so that different Feynman diagrams share one geometric space, and demonstrates it on two-loop Higgs-pair and triple-Higgs production with exact masses.
- **In plain words**: Particle physicists predict outcomes of collisions using scattering amplitudes, which are built from many diagrams that each require hard-to-solve integrals. This paper rewrites these calculations in a different mathematical form, called Schwinger proper time, where the diagrams sit in a shared geometric space. The authors report that this makes two-loop Higgs-pair and triple-Higgs calculations feasible as numerical computations that run in seconds to minutes on a laptop.
- **Why it matters**: Making multiloop amplitudes routine to compute matters for predicting Higgs production at colliders, where precision is limited by these calculations. The claim of a unified geometric picture for gauge invariance, singularities and causality is a broader idea that the provided text only outlines, so its general reach is not yet shown here.
- **Background needed**: - Scattering amplitude: a quantity whose square gives the probability of particle collision outcomes.
- Feynman diagram: a picture of one way particles can interact; each contributes a term to the amplitude.
- Loop: a closed internal path in a diagram; "two-loop" means two such internal paths, making the math harder.
- Feynman integral: the mathematical expression for a single diagram, often very hard to evaluate exactly.
- Proper time (Schwinger): an alternative parameterization of particle propagation that turns integrals into a different form.
- Higgs pair / triple-Higgs production: collider processes that probe the Higgs self-interaction and its coupling to the top quark.
- Exact masses: the calculation keeps the real particle masses rather than approximating them.
- Gauge invariance, UV/IR singularities, causality: standard consistency and divergence properties of quantum field theory. · level: research-level

<details><summary>Original abstract</summary>

The simplicity of scattering amplitudes is lost when they are expressed in terms of individual Feynman integrals. We show that this simplicity can be preserved in Schwinger proper time, where different Feynman diagrams form a common geometric space. Gauge invariance, ultraviolet and infrared singularities, and causality can thus be understood within a unified geometric framework. By eliminating the need to solve individual Feynman integrals, this representation turns otherwise intractable multiloop amplitude calculations into routine numerical computations. We demonstrate its power by calculating two-loop top-Yukawa and Higgs self-coupling contributions to Higgs-pair and triple-Higgs production with exact masses in the physical scattering region, requiring only seconds and minutes, respectively, on a personal laptop.

</details>

## Statistical physics

### [Phase transitions of centrally grafted copolymers and formation of aggregates by the segments](https://arxiv.org/abs/2612.00533)
*Binghao Tian, Michael Bachmann* · `cond-mat.stat-mech` · arXiv:2612.00533v1 · relevance 0.14

- **In one sentence**: Using microcanonical inflection-point analysis of replica-exchange Monte Carlo simulations, this paper maps the phase behavior of a coarse-grained model of a centrally grafted branched copolymer attached to a solid substrate, identifying expanded, adsorbed/desorbed globular, and crystalline phases and composite aggregates within them.
- **In plain words**: This paper studies a simple computer model of a flexible polymer chain (a long string of linked units) that is attached to a surface by its middle unit, so it has two arms sticking out. The authors simulated how this molecule changes its shape and organization as conditions shift, and they tracked energy and entropy to find where sharp changes occur. They report distinct phases, including expanded, stuck-or-free compact blobs, and crystal-like arrangements, and they find that parts of the chains form stable clusters in several of these phases.
- **Why it matters**: Surface-attached polymers matter for coatings, biological interfaces and nanoscale materials, so understanding when they collapse, stick, or order is useful. The text describes a model study only, so its relevance to specific real systems is not shown here.
- **Background needed**: - Polymer: a long chain of repeated units; a coarse-grained model lumps many atoms into one bead.
- Grafted polymer: one point of the chain is fixed to a surface; here the chain is fixed at its central unit, giving two arms.
- Phase transition: an abrupt change in structure or behavior, like water freezing, here between shapes such as expanded and compact.
- Microcanonical analysis: studies a system at fixed energy, using entropy (a count of possible arrangements) and its derivatives to locate transitions.
- Replica-exchange Monte Carlo: a simulation method that runs many copies at different conditions and swaps them to explore states more thoroughly.
- Adsorbed/desorbed: stuck to or detached from the surface. · level: research-level

<details><summary>Original abstract</summary>

The branched copolymer-substrate system we investigate in this study represents a hybrid interface where the central monomer of a flexible polymer chain is grafted to a solid substrate. The presence of two subchains extending from the grafted monomer introduces additional structural complexity compared to end-grafted polymers. Different energy scales for interchain and intrachain monomer-monomer interactions cause even more heterogeneity. We employ the microcanonical inflection-point analysis method to study the phase behavior of a coarse-grained model for this system. For this purpose, extensive replica-exchange Monte Carlo simulations of the model were performed. Microcanonical statistical analyses of the entropy and its derivatives, combined with a detailed analysis of structural phase parameters, reveal distinct transitions between expanded, desorbed/adsorbed globular, and crystalline phases. This combined analysis uncovers the emergence of stable composite aggregates in several structural phases.

</details>

### [Yang-Lee zeros in machine learning: speciation and collapse in generative diffusion models](https://arxiv.org/abs/2612.02062)
*McKinley K. Paul* · `cond-mat.stat-mech` · arXiv:2612.02062v1 · relevance 0.11

- **In one sentence**: The paper computes complex-time zero loci of the speciation and collapse transitions in a generative diffusion model on a two-class Gaussian mixture, mapping speciation to the Curie-Weiss magnet (second-order) and identifying collapse (memorization onset) as first-order via a time-parameterized random energy model.
- **In plain words**: Generative diffusion models create new samples by starting from noise and gradually denoising it back into data. This paper studies two sudden changes in that reverse process: the point where a sample commits to one class (speciation), and the point where it locks onto a single training image so it can no longer generalize (collapse). The authors locate where the mathematical "zeros" of a partition function sit for these two events, a tool from physics for classifying phase transitions.
- **Why it matters**: It applies a classic statistical-physics method, Yang-Lee zeros, to a model of machine learning for the first time, as the abstract claims. Its link to memorization in real diffusion models is stated as a finding, but the scope is a simplified two-class Gaussian setting, so how far the results carry to practical models is uncertain.
- **Background needed**: - Partition function: a sum over all configurations of a system that encodes its thermodynamics.
- Phase transition: an abrupt qualitative change, such as water freezing or magnetization appearing.
- Yang-Lee zeros: complex values where the partition function vanishes; as they approach the real axis in large systems, they signal a transition, and their approach pattern indicates its order (first or second).
- Order of a transition: first-order shows a jump; second-order shows a continuous change.
- Diffusion model: a generative model that learns to reverse a noising process; the "score" is the gradient of the log probability used to denoise.
- Gaussian mixture: data drawn from several bell-shaped clusters; here two classes.
- Curie-Weiss magnet: a simple mean-field model of magnetism with a known second-order transition.
- Random energy model: a solvable disordered model with a sharp, first-order-like transition.
- Memorization vs. generalization: reproducing training examples versus producing new samples. · level: research-level

<details><summary>Original abstract</summary>

Yang and Lee showed that phase transitions are signaled by zeros of the partition function that approach the physical axis in the thermodynamic limit. Later work showed that the way in which the zeros approach the axis gives the order of the transition. However, partition-function zeros have not been located for any statistical-mechanics model of machine learning. Biroli and coworkers showed that the backward trajectories of a generative diffusion model on a two-class Gaussian mixture, with the exact empirical score, pass through two transitions: speciation, at which a trajectory commits to a class, and collapse, at which it commits to a single training image and can no longer generalize. This work presents the first computation of the zero loci of these transitions in complex diffusion time, thus extending Yang-Lee analysis to models of learning. For speciation, the joint density of $N$ cloned backward trajectories, introduced here, is shown to be identical to the partition function of the Curie-Weiss magnet and thus shares its well-known zero locus. These zeros approach the real axis along $45^\circ$ rays, identifying speciation as a second-order transition. The rays also follow from K.C. Lee's two-phase cumulant expansion of the zero condition, which was developed for first-order transitions and is here extended to a second-order transition. For collapse, the training point on which a trajectory ends competes with a time-parameterized random energy model (REM) formed by the rest of its class, as found by Biroli and coworkers. The zeros show that collapse, which heralds the onset of memorization, is a first-order transition. Furthermore, its leading zero determines the width of the memorization regime at the finite training-set size conditions relevant to real diffusion models.

</details>

## Condensed matter

### [Scatterings of ultracold atoms in mixed dimensions](https://arxiv.org/abs/2612.01370)
*Chenzheng Yu, Shina Tan* · `cond-mat.quant-gas` · arXiv:2612.01370v1 · relevance 0.21

- **In one sentence**: Theoretical study of two-body scattering between a three-dimensional ultracold atom and a second atom confined to quasi-two-dimensional or quasi-one-dimensional motion by a harmonic trap, covering cross sections, scattering parameters, low-energy resonances versus 1/a, and expansions for small scattering length.
- **In plain words**: This paper studies what happens when two atoms collide at very low temperatures, with one atom free to move in three dimensions and the other squeezed by a trap so it can only move freely in two dimensions (or one). The authors define the collision measures for this "mixed dimensions" setup and compute them numerically. They report a series of resonances as the interaction strength is varied, give approximate positions for these resonances when the scattering length is positive and small compared with the trap size, and expand the results in powers of the scattering length when it is small in magnitude.
- **Why it matters**: Ultracold atom experiments can confine atoms to lower dimensions, so knowing how collisions behave in mixed dimensions helps interpret such experiments. The text does not say what specific experiments or applications it connects to, so that link is not established here.
- **Background needed**: - Ultracold atoms: atoms cooled to temperatures near absolute zero, where quantum effects dominate collisions.
- Scattering length (a): a single number summarizing how strongly two atoms interact at low energy; its inverse 1/a controls how close the system is to a resonance.
- Scattering cross section: a measure of how likely and in what ways colliding particles deflect or interact.
- Elastic vs. inelastic scattering: elastic means the atoms keep their internal energy; inelastic means some energy is converted into other forms.
- Harmonic confinement: a trap that holds particles like a spring; a strong trap freezes motion in one or more directions, producing effectively 2D or 1D motion, with confinement length l_perp setting the scale.
- Resonance: a sharp peak in scattering behavior when the interaction strength hits a particular value.
- Prior work: builds on Nishida and Tan (2008, 2010) papers, which the text cites but does not describe. · level: research-level

<details><summary>Original abstract</summary>

Based on previous studies in Y. Nishida and S. Tan, Phys. Rev. Lett. 101, 170401 (2008) and Phys. Rev. A 82, 062713 (2010), we investigate the scatterings of two ultracold atoms in mixed dimensions (with one atom being free to move in three dimensions, while the other atom being confined by some harmonic potential to quasi-two-dimensions or quasi-one-dimension), with particular emphasis on the low-energy regime. We define the elastic and the inelastic scattering cross sections and many scattering parameters in mixed dimensions, find their relationships, and numerically compute them. These numerical results demonstrate the presence of a series of resonances as one varies $1/a$, where $a$ is the atomic scattering length. We show approximate formulas for the resonance positions when $a$ is positive and much smaller than the harmonic confinement length $l_\perp$. For $|a|\ll l_\perp$ we expand the scattering cross sections and the scattering parameters in powers of $a$.

</details>

### [Half-integer non-Abelian topological insulators](https://arxiv.org/abs/2612.01899)
*Hanchao Wu, Huisheng Xu, Luqi Yuan et al.* · `cond-mat.mes-hall` · arXiv:2612.01899v1 · relevance 0.17

- **In one sentence**: The paper introduces half-integer non-Abelian topological phases in condensed matter, treating a Hamiltonian and its inversion counterpart together to obtain a quantized geometric-phase sum rule, non-Hermitian analytic continuation, and a gap-resolved bulk-boundary correspondence for counting edge states.
- **In plain words**: The paper studies a way of classifying the electronic behavior of certain crystal-like materials, where the quantum states of electrons carry tangled "memory" (geometric phases) that normally resist clean counting. The authors pair a material's description with its mirror-image version (under inversion) and show that the combined description gives a whole-number label, while a single description can carry a half-integer label tied to unpaired edge states. They test this on a tunable multiband lattice model, where they report switching of edge-state location and interface effects.
- **Why it matters**: It extends topological band theory beyond the symmetry settings where non-Abelian topology has so far been well controlled, and it links edge-state counting to a geometric origin. Its practical relevance to devices or other fields is not established in the text, and the claims rest on a theoretical model rather than experiments described here.
- **Background needed**: - Topological insulator: a material that conducts only at its edges or surfaces while its interior is insulating, with the edge behavior protected by a mathematical invariant.
- Bloch band: the set of allowed electron energy levels in a repeating crystal lattice, as a function of momentum.
- Geometric (Berry-type) phase: a phase acquired by a quantum state as its parameters are varied around a loop; it can encode topology.
- Non-Abelian topology: a case where several bands are entangled and must be treated together, so their phases do not simply add up.
- Inversion symmetry: a symmetry where the system looks the same when every point is reflected through a central point.
- Half-integer invariant: a topological label that takes values like 1/2, 3/2, which corresponds to an unpaired edge state.
- Bulk-boundary correspondence: the principle that the count of edge states is set by the bulk topology.
- Non-Hermitian continuation: extending a physical model to a mathematical version with gain or loss, used here as a tool to reveal the origin of the invariant.
- Temporal interface: a boundary in time where a system's properties abruptly change, used to probe scattering. · level: research-level

<details><summary>Original abstract</summary>

Integer non-Abelian topological phases with inversion symmetry or related combined symmetries have expanded the scope of topological band theory; however, further exploration of non-Abelian topology without these symmetries has been hindered by non-quantized geometric phases arising from tangled Bloch bands. Here, we discover half-integer non-Abelian topological phases and develop a unified framework by treating a Hamiltonian and its inversion counterpart on equal footing. We demonstrate that the geometric phases of corresponding bands obey a quantized sum rule; the combined description admits an integer-valued topological characterization, whereas either Hamiltonian alone can exhibit half-integer topology associated with unpaired edge states. Through non-Hermitian analytic continuation, we reveal the geometric origin of half-integer topology and establish a gap-resolved bulk-boundary correspondence predicting the number of edge states in each band gap. Applying this framework to a tunable multiband lattice model, we demonstrate unique half-integer topological phenomena, including topological-phase-transition-induced switching of edge state localization and arrangement-dependent interface phenomena. Temporal-interface scattering provides signatures of these transitions. Our findings pave the way for the characterization and manipulation of half-integer non-Abelian topology, opening new opportunities for engineering topological matter.

</details>

## Particle physics

### [Fermionic Dark Matter Absorption: Supernova Bounds and the Geochemical Ceiling](https://arxiv.org/abs/2612.00994)
*Nicole F. Bell, Jayden L. Newstead, Michael B. G. Verde* · `hep-ph` · arXiv:2612.00994v1 · relevance 0.23

- **In one sentence**: A study of dimension-six charged-current operators coupling nucleons, electrons and a light fermionic dark matter candidate, using supernova 1987A cooling/production limits and a proposed geochemical detection channel with LOREX sensitivity projections.
- **In plain words**: The paper asks whether a hypothetical light particle of dark matter could be made inside a supernova when electrons are captured by protons, and whether that would leave a trace. Using the 1987 supernova as a natural experiment, the authors derive limits on how strongly such a particle could couple to nucleons and electrons. They also suggest looking for traces of dark matter absorption in ancient minerals and solar neutrino detectors.
- **Why it matters**: If the supernova bounds hold, they would rule out a large region of light dark matter parameter space that is hard to probe otherwise, which is why the result matters to people working on dark matter searches. The text does not show how sensitive the bounds are to supernova modelling assumptions, so the strength of the claims should be checked against the full paper.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies; its particle nature is unknown.
- Fermion: a class of particles (including electrons and neutrinos) that obey the Pauli exclusion principle.
- Charged current operator: an interaction in which a particle changes identity by exchanging a charged W boson, as in beta decay.
- Nucleon: a proton or neutron inside an atomic nucleus.
- Electron capture: a nucleus absorbs an inner electron and turns a proton into a neutron, emitting a neutrino; in the paper's scenario a dark fermion is emitted instead.
- Dimension-six operator: a standard way of writing the lowest-order effective interaction between particles, with strength set by an energy scale.
- Supernova 1987A: a stellar explosion in 1987 whose neutrino burst is used to constrain new particles that would drain energy from the star.
- Geochemical detection: looking for changes in the chemical composition of minerals over geological time as a signature of rare interactions. · level: research-level

<details><summary>Original abstract</summary>

Fermionic dark matter absorption on nucleons through the charged current operator permits processes which mimic neutrino-induced beta decay. These processes can result in the transmutation of long lived elements in detectors and ancient terrestrial minerals. However, the same operator permits the production of dark matter through electron capture in supernovae. In this work, we use supernova 1987A to derive stringent constraints on dimension-six charged current operators which couple nucleons, electrons, and a new dark fermion. These constraints are much stronger, and extend to much lower dark matter masses, when compared to existing bounds. We also propose a new detection method based on the geochemical detection of dark matter and provide sensitivity projections using the solar neutrino experiment LOREX. Together, the supernova constraints and LOREX projections provide sensitivity to a large region of previously inaccessible parameter space of light dark matter.

</details>

### [Supernova 1987A strongly constrains light dark matter-nucleon scattering](https://arxiv.org/abs/2612.01000)
*Jayden L. Newstead* · `hep-ph` · arXiv:2612.01000v1 · relevance 0.21

- **In one sentence**: The paper argues that the observed cooling of supernova SN1987A can exclude light (MeV-scale) dark matter that scatters off nucleons with spin-independent cross sections down to about 4×10⁻⁴⁸ cm², via pair emission from the proto-neutron star, complementing kaon-decay bounds.
- **In plain words**: When a massive star collapses into a supernova, the newborn neutron star cools by releasing particles. This paper asks whether hypothetical light dark matter particles could be produced in that hot core and carry away energy, which would make the star cool faster than observed. The authors report that this effect would rule out dark matter interacting with ordinary matter at much weaker strengths than current direct-detection experiments can reach, for a dark matter mass around 1 MeV.
- **Why it matters**: Direct-detection experiments are not sensitive to very light dark matter at such weak couplings, so a supernova bound fills a gap that is otherwise hard to test. The text also says the bound may help test freeze-in dark matter models, which are difficult to probe by other means. The text does not discuss how robust the astrophysical inputs are, so the strength of the conclusion should be checked against the full paper.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies; its particle nature is unknown.
- Direct detection: experiments that look for dark matter hitting atomic nuclei in a detector.
- Nucleon: a proton or neutron; the cross section measures how likely dark matter is to scatter off one.
- Spin-independent scattering: a scattering type where the interaction does not depend on the particle's spin orientation, which boosts the rate for heavy nuclei.
- MeV mass: roughly a million times the electron's mass scale; light compared with typical dark matter candidates.
- Proto-neutron star: the very hot, dense young neutron star formed right after a supernova; it cools by emitting neutrinos and other particles.
- Supernova cooling bound: the idea that any new particle carrying energy away faster than observed would conflict with SN1987A's neutrino burst.
- Trapping: if the interaction is too strong, particles are absorbed in the star instead of escaping, so the bound weakens; this is why the text says large cross sections are not excluded by the supernova.
- Freeze-in: a production scenario where dark matter is made slowly from weak interactions and never reaches thermal equilibrium.
- Kaon decays: a complementary laboratory constraint on the same kind of coupling. · level: research-level

<details><summary>Original abstract</summary>

The cooling rate of SN1987A provides a sensitive probe of new light particles coupled to the Standard Model. If dark matter scatters from nucleons, then the proto-neutron star could radiate light dark matter pairs. Using the leading production channel, we show that this mechanism can place strong constraints on the spin-independent dark matter-nucleon cross section at MeV masses. We find that cross sections down to $\sigma_{\chi N} \simeq 4 \times 10^{-48}~{\rm cm^2}$ can be probed for Dirac-fermion dark matter with $m_\chi \sim 1~{\rm MeV}$, coupled via a heavy scalar mediator. This is far below the reach of future direct-detection experiments and complements bounds from kaon decays, which exclude larger cross sections where trapping precludes the supernova bound. This mechanism can be used to constrain models of dark matter produced by freeze-in, which are otherwise difficult to test.

</details>

## Nuclear physics

### [Sub-Threshold $\mathrm{^{99m}Tc}$ Production Suggests Formation of a Bound Dineutron State](https://arxiv.org/abs/2612.01361)
*Lars Eggimann, Borys Bondar, Gaia Dellepiane et al.* · `nucl-ex` · arXiv:2612.01361v1 · relevance 0.18

- **In one sentence**: The authors measure sub-threshold production of technetium-99m from proton bombardment of enriched molybdenum-100 and interpret the excess activity as evidence for a bound two-neutron (dineutron) state, constraining its binding energy to about 1.5–2.5 MeV.
- **In plain words**: Nuclear physicists asked whether two neutrons can stick together as a bound pair, which is usually considered impossible. They fired protons at molybdenum targets at energies below the level normally needed to make technetium-99m, and still saw a measurable amount of it. They say this extra signal is hard to explain without a bound pair of neutron that escapes during the reaction.
- **Why it matters**: Whether two neutrons can form a bound system is a basic question about the strong nuclear force, and the paper offers an experimental hint plus a numerical range for the binding energy. The text does not say how firmly the result is established, and the constraint depends on combining the measurement with earlier Big Bang nucleosynthesis limits, so it should be read as a suggestive result that needs independent confirmation.
- **Background needed**: - Threshold energy: the minimum projectile energy needed for a nuclear reaction to occur; here about 7.8 MeV for the (p,2n) reaction.
- Sub-threshold: measurements made below that minimum energy, where the reaction should not happen under ordinary assumptions.
- Dineutron: a hypothetical pair of neutrons bound together; if it escapes in the reaction, the effective threshold drops by its binding energy.
- Binding energy (MeV): the energy that holds a bound system together; a mega-electron-volt is a unit of nuclear energy.
- Technetium-99m: a metastable isotope widely used in medical imaging, produced here as the reaction product.
- Cross section: a measure of how likely a reaction is at a given energy.
- Big Bang nucleosynthesis: calculations of early-universe element formation, used here to set upper limits on the dineutron binding energy. · level: research-level

<details><summary>Original abstract</summary>

We investigate the possible formation of a bound dineutron $^2\mathrm{n}$ via the $\mathrm{^{100}Mo(p,\,^{2}n)^{99m}Tc}$ nuclear reaction by performing sub-threshold cross-section measurements of the $\mathrm{^{100}Mo(p,{2n})^{99m}Tc}$ nuclear reaction. The escape of a dineutron in the outgoing channel would effectively lower the $7.8 \, \text{MeV}$ threshold of the $\mathrm{^{100}Mo(p,{2n})^{99m}Tc}$ reaction by its binding energy. Following the irradiation of highly enriched $\mathrm{^{100}Mo}$ targets with proton beams below the threshold energy, significant $\mathrm{^{99m}Tc}$ activity was observed, after accounting for all known proton and neutron-induced nuclear reactions as background contributions. This observation suggests the formation of a bound dineutron state. Combining our experimental observations with upper limits obtained from Big Bang nucleosynthesis calculations reported in previous studies, we constrain the dineutron binding energy to $1.5(7) \, \text{MeV} \lesssim B_{^2\mathrm{n}} \lesssim 2.5 \, \text{MeV}$.

</details>

### [Dyson-Schwinger equation studies of neutron star matter: Roles of vertex corrections and momentum dependence of renormalization functions](https://arxiv.org/abs/2612.02134)
*Zhao-Kun Yang, Jie Huang, Hao-Fu Zhu et al.* · `nucl-th` · arXiv:2612.02134v1 · relevance 0.18

- **In one sentence**: This paper extends a Dyson-Schwinger many-body approach to neutron star matter by solving the full frequency-momentum dependence of the renormalization functions together with lowest-order vertex corrections, refitting quantum hadrodynamics parameters, and smoothly matching the core equation of state to a realistic crust.
- **In plain words**: Neutron stars are extremely dense stellar remnants, and their size and maximum mass depend on how matter behaves at those densities. This paper refines an earlier theoretical calculation by including effects the earlier work had left out, then computes how big neutron stars are and how easily they deform. The authors report that their models give radii consistent with a very small, low-mass star (HESS J1731-347) and a maximum mass near 2.5 solar masses, though the text does not show the full size of the remaining uncertainties.
- **Why it matters**: Neutron star radii and maximum masses are key constraints on dense matter physics, and the paper claims its refined models fit both a small-radius observation and the heaviest known neutron stars at once. Whether this holds up depends on details the summary does not give, so it is best read as a model-based consistency check rather than a settled result.
- **Background needed**: - Neutron star: the collapsed core of a massive star, with roughly 1.4 times the Sun's mass packed into a city-sized sphere.
- Equation of state: the rule relating pressure to density for a material; it determines how large and how massive a star can be.
- Mass-radius relation and tidal deformability: observable properties (star size for a given mass, and how much its shape is stretched by a companion's gravity) used to test equations of state.
- Quantum hadrodynamics: a relativistic model in which nucleons (protons and neutrons) exchange mesons; its parameters are tuned to match known properties of ordinary atomic nuclei.
- Dyson-Schwinger equations: a nonperturbative quantum field theory method that sums up many-body interaction effects through coupled equations; "vertex corrections" are the lowest-order interaction corrections to how a particle's self-energy is computed.
- Core-crust matching: joining the dense inner-core description to the thinner, less dense outer crust. · level: research-level

<details><summary>Original abstract</summary>

Dyson-Schwinger equations provide a nonperturbative field-theoretical framework to incorporate quantum many-body effects in dense matter beyond conventional relativistic mean-field theory. In a recent work, this framework was adopted to investigate the influence of nuclear quantum many-body effects on the equation of state of neutron stars, where the momentum dependence of renormalization functions $A_{0,1,2}(p_0,|\mathbf{p}|)$ and the vertex corrections to the nucleon self-energy were omitted. Those calculations gave rise to predictions broadly consistent with astrophysical observations but tended to yield overly large neutron-star radii and excessively high tidal deformabilities, in part due to the lack of a self-consistent core-crust treatment. To quantify the uncertainties from such approximations and improve the theoretical description, here we relax both simplifications and solve the coupled equations of $A_{0,1,2}(p_0,|\mathbf{p}|)$ with full frequency-momentum dependence together with the lowest-order vertex corrections. We refit the parameters of quantum hadrodynamics models, constrained by the empirical saturation properties of nuclear matter. We furthermore implement smooth matching between the core and realistic crust equations of state. With the resulting unified equation of state, we compute the mass--radius relation of neutron stars and the tidal deformability $\Lambda_{1.4}$. Our theoretical results are in reasonable agreement with astrophysical observations. In particular, our models produce neutron-star radii compatible with the extremely small radius ($R \approx 10.4\,\mathrm{km}$) of the recently observed ultra-low-mass neutron star HESS J1731-347 ($M \approx 0.77\,M_\odot$). Remarkably, the same models support a maximum neutron-star mass up to $M_{\mathrm{TOV}} \approx 2.5\,M_\odot$, which can accommodate all currently known massive neutron stars.

</details>

## Quantum information and computing

### [Scaling Laws for Neural Quantum Error Decoding](https://arxiv.org/abs/2612.02250)
*Zhai Wang, Muchun Yang, Boyu Jin et al.* · `quant-ph` · arXiv:2612.02250v1 · relevance 0.20

- **In one sentence**: The paper derives low-noise scaling laws for the mutual information between syndromes and logical outcomes in CSS quantum error-correcting codes under independent Pauli noise, and uses the resulting geometric coefficient to motivate memory (RNN width) choices for generative neural decoders.
- **In plain words**: Quantum computers need error correction to fix tiny faults in their bits, and a neural network can be trained to guess which fault happened from the measurement pattern. This paper asks how much useful information those measurements carry about the logical outcome when physical noise is low, and how that depends on the code's layout and the noise rate. The authors report a leading term proportional to p log2(1/p), with a coefficient that counts single faults affecting both sides of a chosen cut, and they test this against exact and Monte Carlo calculations for toric, 2D color, and bivariate-bicycle codes.
- **Why it matters**: It offers a principled link between code geometry, noise level, and how much memory a neural decoder needs, which could guide decoder design. The text does not show how well the calibrated RNN-width relations perform in practice, so the practical payoff is unclear from this excerpt alone.
- **Background needed**: - Quantum error correction (QEC): encoding logical information across many noisy physical qubits so errors can be detected and undone.
- Syndrome: the pattern of parity-check measurements that reveals errors without revealing the logical information.
- CSS codes: a common family of quantum codes built from two classical codes.
- Pauli noise: independent bit-flip and phase-flip errors on each qubit.
- Mutual information: how many bits one variable tells you about another; here, syndromes versus logical outcomes.
- Low-noise scaling p log(1/p): the way a quantity behaves when the error rate p is small.
- Recurrent neural network (RNN): a network with internal memory, whose width sets its capacity.
- Toric, color, and bivariate-bicycle codes: specific code families with different geometric layouts. · level: research-level

<details><summary>Original abstract</summary>

We derive geometric and noise scaling laws for predictive information in quantum error correction (QEC) and use them to guide the design of generative neural decoders. For finite Calderbank-Shor-Steane (CSS) codes under independent Pauli noise, the mutual information across a cut in the joint syndrome-logical distribution has a leading low-noise term proportional to $p\log_2(1/p)$. Its coefficient is a channel-weighted count of single faults affecting both sides of the cut, linking code geometry and noise to a necessary memory bound for recurrent neural network (RNN) decoders. Exact and Monte Carlo calculations test the information scaling for toric, 2D color, and bivariate-bicycle (BB) codes. We use the geometric coefficient and noise dependence to calibrate empirical RNN-width relations and select candidate widths for generative decoding under specified likelihood-based performance criteria. Together, these scaling law results connect the physical fault structure of quantum error correction codes to practical choices of neural decoder capacity.

</details>

### [Quantum Machine Learning for State Tomography Using Classical Data](https://arxiv.org/abs/2507.01246)
*Shabnam Jabeen, Dmytro Kurdydyk, Aadi Palnitkar et al.* · `quant-ph` · arXiv:2507.01246v2 · relevance 0.17

- **In one sentence**: A variational quantum circuit is trained on classical measurement outcomes to reconstruct unknown quantum states, tested in simulation and on IBM and IonQ hardware, including with incomplete measurement bases.
- **In plain words**: Quantum computers hold information in states that cannot be directly copied or read out, so scientists must rebuild a full description of a state from many measurements. This paper proposes a machine-learning method that does this rebuilding using only the ordinary measurement results, rather than needing direct access to the quantum state itself. The authors report reconstructions with fidelity (a score of how closely the rebuilt state matches the true one) of 90% or higher in the scenarios described.
- **Why it matters**: Full state reconstruction becomes very hard as systems grow, so a method that runs on today's noisy hardware and works with incomplete measurements could matter for practical benchmarking. The text does not give a detailed comparison with existing tomography methods, so its scalability claims are the authors' own and are not established here.
- **Background needed**: - Quantum state tomography: reconstructing the full description of an unknown quantum state from repeated measurements.
- Fidelity: a 0-to-1 score of how similar a reconstructed state is to the true state.
- Variational quantum circuit: a small, adjustable quantum circuit whose settings are tuned by a classical optimizer, as in machine learning.
- NISQ (noisy intermediate-scale quantum) devices: current quantum computers that are small and error-prone.
- Measurement bases: the set of directions in which a qubit is measured; "incomplete" means not all standard directions are used.
- GHZ states and spin chain ground states: standard example quantum states used as test cases. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing quantum states from measurement data represents a formidable challenge in quantum information science, especially as system sizes grow beyond the reach of traditional tomography methods. While recent studies have explored quantum machine learning (QML) for quantum state tomography (QST), nearly all rely on idealized assumptions, such as direct access to the unknown quantum state as quantum data input, which are incompatible with current hardware constraints. In this work, we present a QML-based tomography protocol that operates entirely on classical measurement data and is fully executable on noisy intermediate-scale quantum (NISQ) devices. Our approach employs a variational quantum circuit trained to reconstruct quantum states based solely on measurement outcomes. We test the method in simulation, achieving high-fidelity reconstructions of diverse quantum states, including GHZ states, spin chain ground states, and states generated by random circuits. The protocol is then validated on quantum hardware from IBM and IonQ. Additionally, we demonstrate accurate tomography is possible using incomplete measurement bases, a crucial step towards scaling up our protocol. Our results in various scenarios illustrate successful state reconstruction with fidelity reaching 90% or higher. To our knowledge, this is the first QML-based tomography scheme that has been implemented on real quantum processors using exclusively classical measurements. This work establishes the feasibility of QML-based tomography on current quantum platforms and offers a scalable pathway for practical quantum state reconstruction.

</details>

## Optics and atomic physics

### [Single-pixel computational spectroscopy via reconfigurable multimode-fiber encoding](https://arxiv.org/abs/2612.00883)
*Dongxu Zhu, Sen Geng, Yuanhao Li et al.* · `physics.optics` · arXiv:2612.00883v1 · relevance 0.13

- **In one sentence**: A single-pixel spectrometer that uses reconfigurable modal excitation in a multimode fiber as the encoding patterns, reporting broadband reconstruction over 60 nm and resolution of two lines 30 MHz (0.24 pm) apart, about half the fiber's nominal correlation width.
- **In plain words**: This paper describes a way to measure the colors of light very precisely using a single light detector rather than an array of detectors. The team changes how light travels through a multimode optical fiber, which creates many different wavelength-dependent patterns, and then computes the spectrum from those patterns. They report reconstructing a 60 nm band of near-infrared light from only 2.5% of the available settings, and separating two laser lines that are 0.24 picometers apart.
- **Why it matters**: Precise spectral measurement underpins molecular spectroscopy and remote sensing, and using one detector instead of many could make such instruments simpler. The text does not compare its approach against existing spectrometers or discuss practical deployment, so its broader significance is unclear from this text alone.
- **Background needed**: - Spectroscopy: measuring how much light is present at each wavelength (color), which reveals what a material or gas is made of.
- Single-pixel imaging/spectroscopy: collecting a signal with one detector under many known patterns, then computing the full result from those measurements.
- Multimode fiber: an optical fiber that carries light along many spatial paths (modes) at once; changing how light is launched changes the output pattern.
- Correlation width: the smallest wavelength difference over which the fiber's wavelength-dependent responses are roughly similar; resolving finer detail than this is "super-resolution."
- Units: 1 picometer is a trillionth of a meter; 30 MHz at telecom wavelengths corresponds to about 0.24 pm.
- Residual standard deviation: a measure of how far the reconstructed spectrum deviates from the reference. · level: research-level

<details><summary>Original abstract</summary>

Single-pixel computational spectroscopy offers a powerful approach to molecular spectroscopy and remote sensing, yet achieving sub-picometer spectral resolution remains challenging. Here, we demonstrate single-pixel computational spectroscopy with sub-correlation-width super-resolution enabled by reconfigurable multimode-fiber (MMF) encoding. By reconfiguring the modal excitation while maintaining a fixed projection onto a single-mode fiber, we generate diverse wavelength-dependent intensity responses that serve as encoding patterns for computational spectral reconstruction. In a broadband configuration, we reconstruct spectra spanning 60 nm (1540-1600 nm) using only 2.5% of the available modulation states, with a residual standard deviation below 8%. In a separate high-resolution configuration, we track single-frequency laser shifts in 2 MHz increments and resolve two spectral lines separated by 30 MHz (0.24 pm), corresponding to approximately half the nominal MMF correlation width. These results demonstrate both broadband spectral reconstruction and sub-correlation-width resolution in a single-pixel architecture, offering a versatile approach to high-resolution computational spectroscopy.

</details>

### [A zero-dead-time optical lattice clock with continuously renewed atoms](https://arxiv.org/abs/2612.00620)
*Ryoto Takeuchi, Koki Nishida, Shigenori Tsuji et al.* · `physics.atom-ph` · arXiv:2612.00620v1 · relevance 0.12

- **In one sentence**: A two-zone optical lattice clock in which a moving lattice transports 88Sr atoms past interrogation and detection zones, so a continuous stream of atoms steers the clock laser without the dead-time gaps that cause Dick-effect noise.
- **In plain words**: Atomic clocks keep time by locking a laser to the vibration frequency of atoms, but in standard designs the atoms are prepared, probed and read out one batch at a time, and the pauses between batches let laser noise leak into the result. This paper describes a different setup in which atoms are carried along by a moving trap of light, so that fresh atoms are always being probed and the laser gets feedback without interruption. The authors report that the stabilised laser resolves a Ramsey interference pattern (a standard clock measurement) with a 12-second dark time, and reaches a comparison instability of 5 parts in 10^18 after a few hundred seconds.
- **Why it matters**: Removing the gaps between measurements is a known route to lower clock noise, and this work shows a single moving stream of atoms can be used for laser stabilisation, which the text presents as an experimental blueprint for compact clocks. Its practical impact on future clocks is not established by this text alone, and the 1×10^-15 flicker floor reported at higher transport speed is a noise level, not a performance claim.
- **Background needed**: - Optical clock: uses the very high frequency of light absorbed by atoms (here strontium) as a reference, with fractional stability quoted as parts in 10^18.
- Optical lattice: a standing wave of laser light that traps atoms in an array of small potential wells.
- Ramsey fringes: interference pattern from two probe pulses separated by a waiting (dark) time; used to measure how well the laser matches the atomic transition.
- Dick effect: noise in which gaps in clock measurements fold laser noise into the measured frequency.
- Dead time: the interval during which the laser is not being checked against the atoms.
- Flicker floor: a noise level that stops improving with averaging time.
- Two isotopes: 88Sr atoms are transported and steer the laser, while an independent 87Sr transition is interrogated. · level: research-level

<details><summary>Original abstract</summary>

Optical clocks use atomic transitions to control laser frequency and resolve fractional frequency shifts at the $10^{-18}$ level, enabling precision tests and gravitational sensing. Their performance relies on an ultrastable laser preserving phase between atomic measurements. In conventional optical lattice clocks, atoms are prepared, interrogated and detected serially in time; the gaps alias laser noise through the Dick effect. Existing zero-dead-time clocks fill these gaps by alternating between independently prepared ensembles. Longitudinal interrogation of transported atoms offers a single-stream alternative, but its ability to stabilise a clock laser has not been demonstrated. Here we show that a moving optical lattice maps the clock sequence from time into space, providing uninterrupted feedback from a continuously renewed stream of $^{88}\mathrm{Sr}$ atoms. The stabilised light resolves Ramsey fringes with a 12-s dark time on an independent $^{87}\mathrm{Sr}$ clock transition and reaches a fractional comparison instability of $5\times10^{-18}$ after a few hundred seconds. At higher transport speed, feedback suppresses added laser noise with a $1\times10^{-15}$ flicker floor. These modes demonstrate the complementary functions of a two-zone clock: narrow-linewidth frequency discrimination and rapid stabilisation. Together, these results provide an experimental blueprint for compact optical clocks targeting $10^{-18}$-level stability using centimetre-scale reference cavities.

</details>

## Fluids and plasma

### [A Variational Lattice Boltzmann Approach to Quantum Computational Fluid Dynamics: Platform, Error Budget, and Verification](https://arxiv.org/abs/2612.02030)
*Madhava Syamlal, Carter Copen, Prakash Saini et al.* · `quant-ph` · arXiv:2612.02030v1 · relevance 0.13

- **In one sentence**: The paper presents QubitFlux, a platform for a variational quantum lattice Boltzmann fluid solver (VQCFD) with a nine-level error budget, verified on plane Couette flow on a 4x4 lattice using simulated quantum backends, and explicitly makes no claim of quantum advantage.
- **In plain words**: Researchers are asking whether quantum computers could simulate fluid flow faster than ordinary computers. This paper builds a hybrid quantum-classical fluid solver and a software platform to run it, then tests a simple flow case on simulated quantum hardware. It finds that the method matches the classical calculation when errors are removed, but that the random noise from repeated measurements, and simulated device noise, degrade the answer.
- **Why it matters**: It gives a checked baseline and a way to measure errors step by step, which matters for judging whether quantum fluid solvers could ever beat classical ones. The authors state that their test case has a cheap classical equivalent, so it does not show any advantage.
- **Background needed**: - Computational fluid dynamics (CFD): computer simulation of how fluids such as air or water move.
- Lattice Boltzmann method (LBM): a simulation approach that tracks particle-like distributions on a grid and steps them forward in time.
- Qubit: the basic unit of quantum information; N grid points can be stored in about log2 N qubits.
- Hybrid quantum-classical: part of the calculation runs on a quantum circuit and part on an ordinary computer.
- Shots: the number of repeated measurements taken from each quantum circuit; fewer shots means more random error.
- Machine precision / round-off: the smallest error a computer can represent; here it means the method is exact up to rounding.
- Plane Couette flow: a simple fluid flow between two parallel plates, one moving relative to the other.
- Quantum advantage: a clear speed or capability gain of a quantum computer over the best classical methods. · level: research-level

<details><summary>Original abstract</summary>

High-fidelity Computational Fluid Dynamics (CFD) on classical computers is limited by memory and data movement. Quantum computers offer a different trade: a flow field on N grid points can be held in log_2 N qubits. Whether this compact representation can yield a faster solver is an open question. This paper reports the status of one approach, Variational Quantum Computational Fluid Dynamics (VQCFD), which casts the Lattice Boltzmann Method (LBM) as a hybrid quantum-classical computation. We describe QubitFlux, a platform that hosts VQCFD solvers and runs an OpenFOAM-compatible case on classical, simulated-quantum, and quantum-hardware backends. The solver studied here holds each distribution function as M cosine modes and needs no optimizer. We also introduce a nine-level error budget that lets the errors of a quantum CFD solution be switched on one at a time, and apply it to plane Couette flow on a 4x4 lattice on simulated-quantum backends. For this case, the reformulation reproduces classical LBM to machine precision, and with an exact state preparation the representation error is at round-off. In contrast, the sampling error from a finite number of repetitions (shots) per circuit accumulates along the trajectory: at 10^5 shots per circuit, the velocity error after 100 steps is about 10%. Simulated device noise adds a bias that takes the solution past a pre-specified acceptance threshold within five steps. For this case the solver also has a cheap classical counterpart, so the case is a testbed, not a route to advantage. Quantum advantage is realizable only if both errors are under control, the mode count grows slowly enough with N, the quantities of interest stay few as N grows, and the representation has no classical counterpart of similar cost. We claim none here. The results establish a verified baseline, a platform, and a method for measuring progress toward advantage.

</details>

### [Hidden wave turbulence of a fragmenting fluid interface](https://arxiv.org/abs/2612.01322)
*Saini Jatin Rao, Akhil Aravind, Akarsh Choudhary et al.* · `physics.flu-dyn` · arXiv:2612.01322v1 · relevance 0.10

- **In one sentence**: The paper reports that the edge of liquid jets torn apart by blast waves (Weber number 10^3 to 10^5) contains both sparse shock-like jumps with k^-2 spectra and Burgers-like intermittency, and a nearly Gaussian background that appears to relax toward the capillary Kolmogorov–Zakharov spectrum k^-15/4, with frequency spectra consistent with capillary dispersion.
- **In plain words**: When a blast wave hits a liquid jet, the liquid surface is violently broken into droplets. This paper looks at the rippling edge of such a jet and asks whether its motion is turbulent. The authors describe two parts: rare sharp jumps that form as the surface steepens and folds, and a calmer background of small ripples that seems to follow a known pattern of turbulent capillary (surface-tension) waves.
- **Why it matters**: It suggests that orderly wave turbulence may persist underneath an event that looks like chaotic destruction, which could matter for modeling atomization and spray formation. The text does not show how far this extends beyond the blast-driven jets studied, so the broader connection remains uncertain.
- **Background needed**: - Interface: the boundary between a liquid and surrounding gas.
- Weber number: ratio of inertial (aerodynamic) forces to surface tension; large values mean strong forcing that tears liquid apart.
- Wavenumber spectrum: how the energy of surface ripples is distributed across length scales; a power law k^-n describes how it falls off with ripple wavenumber k.
- Kolmogorov–Zakharov spectrum: a predicted power-law energy cascade in turbulence; for capillary waves (driven by surface tension) the predicted exponent is -15/4.
- Intermittency: energy is concentrated in rare, localized events rather than spread evenly; Burgers-like refers to shock-like jumps seen in the Burgers equation.
- Gaussian: here, the fluctuations follow a bell-shaped statistical distribution, a sign of weak, non-intermittent turbulence.
- Capillary dispersion: the relation between ripple wavelength and wave speed/frequency set by surface tension. · level: research-level

<details><summary>Original abstract</summary>

Whether a liquid interface fragmenting under strong aerodynamic forcing is turbulent remains unclear. The edge of liquid jets fragmented by blast waves (Weber number $We \sim 10^{3}-10^{5}$) reveals two components. Sparse shock-like jumps, formed by interface steepening and folding, set $k^{-2}$ wavenumber spectra and Burgers-like intermittency. Between them, the interface is nearly Gaussian and relaxes toward the capillary Kolmogorov--Zakharov spectrum $k^{-15/4}$, with intrinsic frequency spectra that follow capillary dispersion. Capillary wave turbulence may therefore persist beneath catastrophic fragmentation.

</details>

## Biological physics

### [GPU-parallel flicker spectroscopy of red blood cell populations](https://arxiv.org/abs/2612.02317)
*Jorge Barcenilla Gonz\'alez, Sandra Montalvo-Quir\'os, Claudia Varela-Guisasola et al.* · `physics.bio-ph` · arXiv:2612.02317v1 · relevance 0.12

- **In one sentence**: A GPU-parallel extension of contour-based red blood cell flicker spectroscopy that tracks all eligible cells in a brightfield recording at once and fits a confined Helfrich membrane model to estimate per-cell bending rigidity, tension and cytoskeletal confinement.
- **In plain words**: Red blood cells constantly jiggle in a tiny, natural way, and this jiggle reflects how stiff and tense their outer membrane is. Until now, measuring this jiggle has been done one cell at a time, which is slow. The authors built a method that uses deep learning to pick usable cells and graphics-card processing to follow the edges of many cells in an ordinary microscope video at once.
- **Why it matters**: Measuring mechanics across thousands of cells rather than a handful could make membrane stiffness a practical population-level readout. The text reports 4,729 cells from six healthy donors and a detectable response to the drug quercetin, but it does not show clinical use, so any link to diagnosis is speculative.
- **Background needed**: - Red blood cell membrane: a thin flexible shell around the cell, supported by an internal protein mesh (the cytoskeleton).
- Flicker: the small, spontaneous wobbling of the membrane seen under a microscope.
- Helfrich model: a standard physics description of how curved membranes bend, using a bending rigidity (resistance to bending) and a tension (how stretched the membrane is).
- Confinement: the effect of the cytoskeleton limiting the membrane's motion.
- Contour tracking: following the cell's outline frame by frame with sub-pixel precision.
- GPU: a graphics processor used here to run many calculations in parallel.
- Quercetin: a plant-derived compound used in the study as a controlled perturbation of the membrane. · level: research-level

<details><summary>Original abstract</summary>

The spontaneous membrane fluctuations of red blood cells (RBCs), known as flickering, provide access to membrane mechanics within Helfrich's curvature-elasticity framework. However, contour-based flicker spectroscopy has remained predominantly a single-cell technique, limiting its applicability to population-scale studies. Here, we introduce GPU-parallel flicker spectroscopy to interrogate simultaneously all eligible RBCs within a conventional brightfield recording. Combining deep-learning-based cell selection with GPU-batched sub-pixel contour tracking and motion correction, the method preserves the spatial, temporal and modal structure of individual membrane fluctuations. Increasing the number of tracked cells from one to seven increases the tracking time by only 11%. An instrument-corrected, confined Helfrich model yields cell-resolved estimates of effective bending rigidity, tension and cytoskeletal confinement, complemented by spatially resolved descriptors of membrane dynamics. This multiscale representation transforms conventional videomicroscopy into mechanical maps of cell populations. We demonstrate the method on 4,729 RBCs from six healthy donors, resolving donor-dependent mechanical heterogeneity and detecting the response to a controlled membrane perturbation by quercetin. By extending Helfrich-based membrane fluctuation spectroscopy to the population scale, this technology provides a framework for fluctuation-based mechano-cytometry.

</details>

### [Spheroid rounding conceals lasting changes in cell contacts](https://arxiv.org/abs/2612.01642)
*Liyang Wang, Tao Zhang* · `cond-mat.soft` · arXiv:2612.01642v1 · relevance 0.07

- **In one sentence**: In a three-dimensional vertex model of a spheroid, cell-neighbor rewiring keeps accumulating after the outline has re-rounded following a motility pulse, and early measurements of contact change improve forecasts of late remodeling in both simulated and organoid data.
- **In plain words**: The paper asks whether a tissue-like ball of cells keeps a lasting record of being squeezed or pushed, even when its outer shape looks normal again. Using computer simulations of a cell-packing model, the authors found that cells keep swapping neighbors after the shape has recovered, and that solid-like and fluid-like tissues behave differently. They also report that tracking how many neighbors change early on predicts later remodeling better than shape and cell count alone, including in membrane movies of mouse mammary organoids.
- **Why it matters**: Shape alone can look fully recovered while the internal cell contacts have changed, so this suggests a cheap early measurement that could help track tissue memory in development or disease. The text supports the simulation and organoid results, but how general the link is to real tissues beyond these cases is not shown here.
- **Background needed**: - Vertex model: a computer model in which cells are drawn as polyhedron-like shapes whose edges and faces can deform, used to study tissue mechanics.
- Spheroid: a roughly round, multicellular clump of cells, often used as a lab stand-in for tissue.
- Topological memory: a record kept in which cells touch which other cells, rather than in their positions or shape.
- Neighbor swapping (T1-type change): when two cells lose contact with each other and new neighbors form, changing the contact network.
- Solid-like vs fluid-like tissue: solid-like tissue resists rearrangement; fluid-like tissue flows and rearranges more easily.
- Organoid: a small, lab-grown 3D tissue culture derived from cells, here mouse mammary cells imaged by membrane movies.
- Forecasting error: how far predictions of later remodeling miss the measured values, used here to judge the value of an early measurement. · level: research-level

<details><summary>Original abstract</summary>

Macroscopic shape and cell-displacement fields are standard readouts of tissue mechanics, yet many internal cell packings share the same spherical outline and cells can slide past one another without swapping partners. What breaks this degeneracy -- what determines how much topological memory survives a deformation cycle, and what minimal observable captures it? As a spheroid in a three-dimensional vertex model regains its round outline after a motility pulse, its cells continue to lose their original neighbors. A weak pulse leaves a stable excess of altered contacts in solid-like tissue relative to age-matched undriven controls. In fluid-like tissue the gap narrows as the controls catch up. Pausing between equal bursts lets cells in fluid-like tissue move farther relative to their neighbors during the second burst while changing fewer partners on balance. Sliding along shared faces could accommodate this extra motion. Measuring excess contact change early in recoil improves forecasts based on pulse parameters and peak deformation. The error in predicting late remodeling falls by more than half after continuous pulses and by over a third after interrupted pulses. In membrane movies of six mouse mammary organoids growing without an imposed pulse, adding the first 33 minutes of contact change to shape and cell count cuts the error in forecasting cumulative remodeling over 132 minutes by 43% across held-out organoids.

</details>

## Climate, atmosphere and Earth

### [Generative emulation of past and near-future climate variability](https://arxiv.org/abs/2612.02227)
*Violette Launeau, Mathieu Vrac, Francesco Immorlano et al.* · `physics.ao-ph` · arXiv:2612.02227v1 · relevance 0.19

- **In one sentence**: The paper trains a flow-matching generative model (Genevra) on an Earth System Model large ensemble to emulate joint monthly temperature and precipitation anomalies as a function of CO2, aerosols and month, then fine-tunes it on reanalysis data to correct mean and rare-event statistics.
- **In plain words**: Climate models are expensive to run, so they produce only a limited number of simulated climate histories, which makes very rare extremes hard to estimate. This paper builds a generative AI model that learns from existing model runs and then adjusts itself using real observed-style data, so it can produce many more simulated months of temperature and rainfall. The authors report that, after this correction, it matches established statistical bias-correction methods on mean conditions, extreme-value statistics and the link between temperature and precipitation.
- **Why it matters**: It offers a way to generate far more samples of rare climate extremes than the available simulations allow, which matters for risk estimates of heat and rainfall events. The text does not show how well the rare-event samples hold up beyond the stated comparisons, so the reliability of the extreme-tail results should be checked in the full paper.
- **Background needed**: - Earth System Model (ESM): a computer model of the climate system; running many simulations (an ensemble) is costly.
- Large ensemble: many simulations of the same model with slightly different starting conditions, giving multiple possible climate histories.
- Anomaly: departure of a value (temperature, rainfall) from its typical or average value for that month.
- Reanalysis: a gridded record of past weather and climate that blends observations with a model.
- Bias correction: statistical adjustment that makes model output match observations.
- Extreme-value statistics: methods for estimating how often rare, very large events occur.
- Generative model / flow matching: a machine-learning method that learns a probability distribution and can produce new samples from it.
- Joint distribution: the combined pattern of two variables (here temperature and precipitation) together. · level: research-level

<details><summary>Original abstract</summary>

Recent climate extremes have exceeded many historical observational records. Yet, estimating changes in those extremes with Earth System Models is limited by their biases and the cost of those simulations, inherently limiting the sampling of the rarest extreme events. To address this gap, we train Genevra, a flow-matching generative model on an Earth System Model large ensemble to learn the joint distribution of monthly temperature and precipitation anomalies as a function of CO2 concentration, aerosols, and month, and fine-tune on reanalysis correcting both mean and rare-event statistics. On mean state, extreme-value statistics and temperature-precipitation dependence, the fine-tuned model performs on par with established statistical bias correction methods. Whereas these methods are limited to the number of realizations the Earth System Model provides, Genevra is able to achieve unprecedented sampling of past and future climate variability at the global scale, including the simulation of rare extreme events.

</details>

### [A stage-by-stage checklist for responsible AI in weather and climate modelling](https://arxiv.org/abs/2612.01953)
*Amirpasha Mozaffari, Filippo Dainelli, Marina Casta\~no et al.* · `physics.ao-ph` · arXiv:2612.01953v1 · relevance 0.15

- **In one sentence**: A practical, stage-by-stage checklist for weather and climate scientists to assess machine-learning/AI model development across environmental sustainability, equity and fairness, and trustworthiness and transparency, with examples drawn from existing literature.
- **In plain words**: Scientists are increasingly using machine learning (computer programs that learn patterns from data) to build weather and climate models. This paper turns a growing set of ideas about doing this responsibly into a list of questions researchers can ask themselves at each step of building a model. The questions cover three areas: the energy and computing cost, who benefits or is left out, and whether the results can be trusted and explained.
- **Why it matters**: Many groups agree that AI in climate science should be green, fair and transparent, but it is often unclear how to act on that in daily work. A usable checklist may help make those goals concrete, though the text does not report any test of whether researchers actually use it or whether it changes outcomes.
- **Background needed**: - Machine learning (ML): software that learns patterns from data instead of following hand-written rules.
- Weather and climate models: computer simulations of the atmosphere, oceans and land, used for forecasts and long-term projections.
- Earth system modelling: studying the climate as a connected system of air, water, ice, land and life.
- Responsible AI: a set of principles (sustainability, fairness, trust, transparency) for designing AI so it causes less harm.
- Model development pipeline: the sequence of steps from collecting data to training, testing and releasing a model.
- Environmental cost: the electricity and computing hardware that training large models consumes. · level: intermediate

<details><summary>Original abstract</summary>

As machine learning and artificial intelligence find their way into nearly every aspect of climate, weather, and Earth system modelling, it is worth analysing how our design decisions shape the science, the computational resources required, and the communities affected by our models. A growing body of literature discusses the ethical, equitable, green, transparent, and trustworthy implementation of ML/AI in Earth and environmental sciences, yet translating these principles into day-to-day research practice remains a challenge. Here, we distill these discussions into a practical checklist that ML/AI and Earth science practitioners can use to assess their own applications across three dimensions of responsible AI: environmental sustainability, equity and fairness, and trustworthiness and transparency. For each question, we point to concrete examples and actionable suggestions from recent literature, in order to bridge the gap between aspirational principles and the decisions researchers face at every stage of the model development pipeline.

</details>

## Cosmology

### [Studies on clustering of dynamical dark energy](https://arxiv.org/abs/2612.02032)
*Yunliang Ren, Hoernisa Iminniyaz, Xiaofeng Yang et al.* · `astro-ph.CO` · arXiv:2612.02032v1 · relevance 0.17

- **In one sentence**: A study testing whether dynamical dark energy (with an evolving CPL equation of state) clusters, using the PPF perturbation framework with uniform and logarithmic priors on the rest-frame sound speed, against DESI DR2 BAO, CMB, lensing, supernova and chronometer data.
- **In plain words**: Dark energy is the unknown cause of the universe's accelerating expansion. This paper asks whether dark energy might clump together like ordinary matter, rather than staying perfectly smooth, and checks this against recent measurements of the sky. The authors find that current data leave this clumping question only weakly constrained, with no clear sign of substantial clumping.
- **Why it matters**: Recent DESI results hint that dark energy may change over time, so whether it also clusters is a natural follow-up test. The text reports that the apparent improvement over the standard model comes mainly from letting dark energy's equation of state evolve, not from the clustering parameter itself.
- **Background needed**: - Dark energy: the unidentified component driving cosmic acceleration; standard model (LambdaCDM) treats it as a constant.
- Equation of state w: ratio of dark energy's pressure to its energy density; CPL parametrization lets w change over time via w0 and wa.
- Sound speed c_s^2: sets how far dark energy perturbations (ripples) can spread; small values let dark energy clump.
- PPF: a simplified approximation for handling dark energy perturbations in cosmology codes.
- BAO (baryon acoustic oscillations): a standard ruler from early-universe sound waves, used to map expansion history.
- Priors: the assumed range of values before seeing data; uniform in c_s^2 versus uniform in log c_s^2 change how small values are weighted.
- Bayesian model comparison: a statistical test of whether extra parameters are justified by the data. · level: research-level

<details><summary>Original abstract</summary>

Recent results from the Dark Energy Spectroscopic Instrument (DESI) suggest that the dark energy equation of state may evolve, motivating a test of its clustering properties. We use the Chevallier--Polarski--Linder (CPL) parametrization and the parameterized post-Friedmann (PPF) framework for dark energy perturbations, exploring the rest-frame sound speed with uniform priors on $c_s^2$ and $\log_{10}c_s^2$ and considering the limiting case $c_s^2=0$. The main data combination includes Planck primary cosmic microwave background (CMB) data, the joint CMB lensing likelihood from the Atacama Cosmology Telescope (ACT) DR6 and Planck PR4, PantheonPlus supernovae, DESI DR2 baryon acoustic oscillation (BAO) data, and Weyl potential measurements. Alternative combinations include DES-Dovekie supernovae and a late-time combination with cosmic chronometer (CC) data. For the full data combination, the uniform $c_s^2$ prior gives an almost featureless posterior, while the logarithmic prior yields a broad non-Gaussian distribution with greater weight at larger $c_s^2$, although small values remain allowed. Model comparison indicates that the improvement over the standard $\Lambda$ cold dark matter ($\Lambda$CDM) model arises mainly from allowing the CPL equation of state to evolve, whereas introducing the sound speed as an additional free parameter provides no consistent advantage over smooth $w_0w_a$CDM. Overall, current observations leave the clustering properties of dynamical dark energy only weakly constrained, with no clear determination of a characteristic sound speed and no statistically compelling indication of substantial dark energy clustering.

</details>

### [Charged-lepton asymmetries reshape neutrino flavor evolution in the early Universe](https://arxiv.org/abs/2612.02366)
*Julien Froustey, Cyril Pitrou* · `hep-ph` · arXiv:2612.02366v1 · relevance 0.16

- **In one sentence**: The paper shows that including charged-lepton asymmetries in the mean-field neutrino oscillation dynamics, with a multi-momentum treatment, substantially changes how flavor-dependent neutrino asymmetries evolve before big-bang nucleosynthesis.
- **In plain words**: In the first seconds after the Big Bang, the universe contained slightly unequal amounts of matter and antimatter for each type of lepton (electrons, muons, tau particles and their neutrinos). Neutrinos can switch between types as they travel, which reshuffles these imbalances before the light elements form. The authors argue that earlier studies left out the small imbalance in charged leptons, and that including it changes this reshuffling a lot, delaying it and altering its outcome.
- **Why it matters**: Those early lepton imbalances feed into predictions for light-element abundances and the cosmic microwave background, so getting their evolution right matters for constraining early-universe physics. The text does not quantify how large the effect is on those observables, so its practical impact is still to be checked.
- **Background needed**: - Lepton asymmetry: an excess of particles over antiparticles for a given lepton type; the text says these may be far larger than the baryon (proton and neutron) asymmetry.
- Neutrino oscillation: neutrinos change between electron, muon and tau types as they propagate, governed by quantum mechanics.
- Mean-field effect: an effective shift in neutrino energy caused by the average background of surrounding particles, here including charged leptons.
- MeV era: roughly the first second after the Big Bang, when neutrinos were still coupled to the hot plasma.
- Big-bang nucleosynthesis (BBN): formation of light nuclei such as helium and deuterium, a few minutes after the Big Bang.
- Cosmic microwave background (CMB): the relic radiation from the early universe, whose anisotropies are measured by telescopes.
- Multi-momentum treatment: tracking neutrinos at different energies rather than using one average energy. · level: research-level

<details><summary>Original abstract</summary>

Primordial lepton asymmetries, possibly orders of magnitude larger than the baryon asymmetry, are key properties of particle physics in the early Universe. However, connecting them to cosmological observables, such as light-element abundances or cosmic microwave background anisotropies, requires an accurate treatment of their redistribution by neutrino oscillations prior to big-bang nucleosynthesis. We show that this evolution is dramatically altered when one includes the effect of charged-lepton asymmetries, which were prematurely neglected in previous studies. Indeed, even if small, they have a mean-field contribution to neutrino oscillations that strongly delays and eventually alters flavor conversions in the MeV era. We introduce a consistent, multi-momentum treatment of lepton asymmetries throughout this epoch, obtaining new preferred directions in the parameter space of flavor-dependent asymmetries.

</details>

## Galaxies

### [Formation of supermassive black holes in galactic nuclei. III. Merging intermediate-mass black holes and intermediate-mass ratio inspirals as LISA probes of seed growth](https://arxiv.org/abs/2612.00175)
*Abbas Askar* · `astro-ph.GA` · arXiv:2612.00175v1 · relevance 0.24

- **In one sentence**: A population-synthesis study predicting how many gravitational-wave events from intermediate-mass black holes falling into galactic nuclei LISA could detect, and how gas accretion onto the central black hole changes the expected intermediate-mass-ratio inspiral fraction.
- **In plain words**: The paper asks whether the space gravitational-wave detector LISA could spot signals from medium-sized black holes spiralling into the centre of a galaxy, and whether those signals could reveal how the galaxy's giant central black hole grew. The authors simulate galaxies and their central star clusters across 42 models, tracking how these medium-sized black holes arrive, merge, grow by eating gas, and get kicked by gravitational-wave recoil. They find only a few detections are expected over four years, but gas accretion raises the share of the heavier inspiral signals from about 2% to about 23%.
- **Why it matters**: It links a future space mission to a long-standing open question about where supermassive black holes come from. The authors are explicit that a high share of these inspiral signals would not by itself prove that gas accretion grew a delivered seed, since mergers with an existing massive black hole can also produce them.
- **Background needed**: - Black hole seeds: supermassive black holes may have grown from smaller "seed" black holes, possibly intermediate-mass ones (roughly hundreds to hundreds of thousands of Suns).
- Dynamical friction: a drag from surrounding stars that makes massive clumps sink toward a galaxy's centre.
- Nuclear star cluster (NSC): a dense star cluster at the centre of many galaxies.
- Eddington rate: the maximum steady rate at which a black hole can accrete matter; "10% of Eddington" means it feeds at a tenth of that limit.
- Gravitational waves and LISA: ripples in spacetime from merging black holes; LISA is a planned space-based detector.
- Mass ratio: the ratio of the small to the large black hole's mass; intermediate-mass ratio inspirals (IMRIs) have ratios between about 1/10,000 and 1/100.
- Population synthesis: statistical simulation of many model galaxies to predict event counts.
- Gravitational-wave recoil: a kick a merged black hole receives from asymmetric wave emission, which can eject it from the centre. · level: research-level

<details><summary>Original abstract</summary>

Intermediate-mass black holes (IMBHs) formed in dense star clusters can reach galactic centres when their host clusters sink by dynamical friction and merge into nuclear star clusters (NSCs). These IMBHs could seed supermassive black holes or contribute to their growth. We predict the number and properties of mergers detectable with the Laser Interferometer Space Antenna (LISA) when multiple IMBHs reach the same nucleus, and assess whether these observations could constrain this formation and growth scenario. We extend our population synthesis of galaxies and NSCs to follow IMBH delivery, central black hole growth through gas accretion, mergers, and gravitational-wave recoil. We compute expected LISA detections for 42 models. In our fiducial model, the central black hole doubles its mass every 300 Myr, about 10% of the Eddington rate. We expect 2.3 detections in four years using the present-day number density of galaxies, or 0.76 using the observed number density of galaxies of the same stellar mass at the merger redshift. For NSCs assembled between redshifts 4 and 1, our models give 0.1-6 detections, depending mainly on how many IMBHs reach the nucleus and when they arrive. Gas accretion increases the fraction of detected heavy intermediate-mass ratio inspirals (IMRIs; mass ratios $10^{-4} \le q < 10^{-2}$) from 2.3% to 23%. This difference remains when less favourable assumptions are combined, but with six times fewer detections. LISA could constrain this scenario, although few detections are expected. In our fiducial models, the probability of detecting at least one IMRI in four years is 41% with accretion and 5% without it. However, IMBHs merging with a pre-existing massive black hole also produce IMRIs. A high IMRI fraction alone would therefore not establish growth of a delivered seed by gas accretion. Other formation channels and model uncertainties must be considered.

</details>

### [Cosmic Distances from Neutrino Spectra](https://arxiv.org/abs/2612.00166)
*Gonzalo Herrera* · `astro-ph.CO` · arXiv:2612.00166v1 · relevance 0.18

- **In one sentence**: The paper proposes using the energy spectrum of high-energy neutrinos from accreting supermassive black hole coronae, via a luminosity-hardness relation, as a new distance indicator that could constrain the Hubble constant and neutrino opacity of the Universe.
- **In plain words**: Astronomers measure distances to faraway objects mostly using light, in a chain of steps called the cosmic distance ladder. This paper proposes a different route: using neutrinos, ghostly particles that pass through matter almost freely, and the shape of their energy spectrum. The authors argue that in the hot regions around supermassive black holes, brighter sources produce harder (higher-energy) neutrino spectra, which could act like a standard yardstick once calibrated on nearby sources.
- **Why it matters**: If the relation holds, it would offer a distance measure that does not depend on light, which could help check the Hubble constant, a long-running tension in cosmology. The text only reports that two bright Seyfert galaxies, NGC 1068 and NGC 4151, are consistent with the prediction, so the idea is untested with a larger sample.
- **Background needed**: - Cosmic distance ladder: a chain of distance methods, each calibrated by the one before, used to measure how fast the Universe expands.
- Hubble constant: the rate at which the Universe expands today; measurements from different methods currently disagree.
- Neutrinos: nearly massless, electrically neutral particles that rarely interact, so they travel from their source without being absorbed.
- Neutrino spectrum: how many neutrinos arrive at each energy; its slope (spectral index) describes whether the energies are high or low.
- Accreting supermassive black hole and corona: a black hole feeding on gas, surrounded by a hot plasma region where particles are accelerated.
- Seyfert galaxy: a galaxy with a very bright, active central black hole.
- Standard candle analogy: type Ia supernovae have a known brightness relation that makes them distance markers; the paper draws an analogy to this. · level: research-level

<details><summary>Original abstract</summary>

The cosmic distance ladder has so far been built almost entirely with photons. Here we show that high-energy neutrinos can measure cosmic distances with their own spectra. In the coronae of accreting supermassive black holes, the maximum proton energy sets both the neutrino luminosity and the spectral index seen by neutrino telescopes, so that brighter sources appear harder, much as brighter type Ia supernovae fade more slowly. The spectrum fixes where the proton cutoff lies but not how much power is injected below it, but in coronal models that normalization is expected to follow the black hole mass. Calibrated on nearby sources with redshift-independent distances, the relation would turn neutrino telescopes into a distance ladder able to measure the Hubble constant below 10% precision and to test the opacity of the Universe to high-energy neutrinos. The two currently brightest Seyfert galaxies in IceCube data, NGC 1068 and NGC 4151, are consistent with the predicted relation. Once established with a larger population of sources, this luminosity-hardness calibration would enable an independent, direct neutrino cosmology.

</details>

## Exoplanets and planetary science

### [The Rarity of Accreting Protoplanets in the Full VLT/MUSE H$\alpha$ Census](https://arxiv.org/abs/2612.00183)
*Zhuhai Li, Ruobing Dong, Jun Hashimoto et al.* · `astro-ph.EP` · arXiv:2612.00183v1 · relevance 0.13

- **In one sentence**: A VLT/MUSE survey of 60 protoplanetary disks searches for H-alpha emission from accreting protoplanets, recovers known companions, reports one new candidate (HD 34282), and sets detection limits that give a 95% upper bound of 14% on the fraction of disks hosting a planet as H-alpha bright as WISPIT 2b.
- **In plain words**: Young stars are surrounded by disks of gas and dust, and new planets may be forming inside them by pulling in gas. This paper describes a large search, using the MUSE instrument on the Very Large Telescope, for the faint red glow (H-alpha light) that such growing planets give off. The authors looked at 60 disks, found one new candidate, and found that only planets as bright as the most luminous known examples would have been reliably seen.
- **Why it matters**: Direct detections of forming planets are rare, so a uniform survey that puts an upper limit on how common bright accreting planets are helps calibrate theories of planet formation. The paper also shows that current sensitivity is too low to say much about fainter accreting planets, which is a clear limit on what the survey can conclude.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Protoplanet: a planet still growing by accreting gas and dust.
- Accretion: material falling onto a growing body; here it is traced by H-alpha, a specific red light emitted by hot infalling gas.
- H-alpha luminosity: how bright that emission is; brighter usually means faster accretion, but the link relies on empirical relations the paper adopts.
- Millimeter-continuum substructures: ring and gap patterns seen in disk dust, often taken as hints of forming planets.
- Sensitivity limit (5 sigma): the faintest signal that can be distinguished from noise at a set confidence level.
- Occurrence rate / upper limit: the fraction of disks hosting such planets; a 95% upper limit means the data rule out rates above that value with 95% confidence.
- Known benchmarks: PDS 70 b and c and WISPIT 2b are previously confirmed H-alpha-emitting planets used for comparison.
- Projected separation: apparent distance from the star on the sky, in astronomical units (au). · level: research-level

<details><summary>Original abstract</summary>

Accreting protoplanets embedded in protoplanetary disks provide a direct view of ongoing planet formation. Yet confirmed examples remain rare, and their occurrence rate is poorly constrained. Here we present a systematic VLT/MUSE H$\alpha$ search for accreting protoplanets in 60 protoplanetary disks, the largest survey of this kind to date. Over 85% of the targets show resolved millimeter-continuum substructures. Using a uniform reduction and sensitivity-estimation framework, we recover all previously reported companions in the usable field of view, identify a new H$\alpha$ companion candidate around HD 34282, and derive $5\sigma$ H$\alpha$ line-luminosity limits for all targets. We use three known H$\alpha$-emitting protoplanets, PDS 70 b, PDS 70 c, and WISPIT 2b, as empirical benchmarks for interpreting these limits. Twenty observations are sensitive to planets no fainter in H$\alpha$ than WISPIT 2b throughout projected separations of 40-100 au. No such planet is detected in this sensitivity-selected subsample, yielding a one-sided 95% upper limit of 14% on the fraction of disks hosting at least one such planet. By contrast, only six and two observations reach the H$\alpha$ luminosities of PDS 70 b and c, respectively, throughout the same interval, leaving the occurrence of these fainter accreting planets poorly constrained. For a fiducial PDS 70 c-like planet, our H$\alpha$ limits also imply typical planet-to-star accretion-rate ratio upper limits of $\lesssim 0.01$, assuming negligible local extinction and the adopted H$\alpha$--accretion relations. These results provide a statistical benchmark for the occurrence and growth of H$\alpha$-bright giant planets, while highlighting the limited sensitivity to fainter accretors.

</details>

### [Study of D-region Ionospheric Response to Solar Ionization Using Electron Continuity-Based Modeling and Very Low Frequency Signal Propagation Analysis](https://arxiv.org/abs/2612.00893)
*Sayak Chakraborty* · `astro-ph.SR` · arXiv:2612.00893v1 · relevance 0.11

- **In one sentence**: A thesis that uses an electron continuity model of the Earth's lower ionosphere (D-region) to simulate electron density during solar flares and quiet-time solar EUV forcing, and links it to sub-ionospheric VLF radio signal propagation via Wait's parameters and the LWPC model.
- **In plain words**: This thesis studies the thin, electrically charged layer of the upper atmosphere about 60 to 80 km up, which changes when the Sun flares. The author built a physics-based computer model of how the number of free electrons in that layer responds to solar X-rays and ultraviolet light, then used it to predict how very low frequency radio signals travel around the Earth. The text reports that the simulated signals agree with observations for several flare events and with quiet-time measurements over India.
- **Why it matters**: Radio signals that bounce between the ground and this layer are a practical way to monitor space weather, so a model that predicts them without tuning to observations could be useful. The text does not show how widely the approach generalises beyond the cases described.
- **Background needed**: - The ionosphere is the part of the upper atmosphere ionised by sunlight; the D-region is its lowest part, roughly 60 to 80 km up.
- Solar flares briefly boost X-ray output, which adds free electrons to this layer within minutes.
- The electron continuity equation is a balance of how electrons are produced, lost and moved; solving it gives electron density over time.
- Solar zenith angle is how high the Sun sits in the sky; it controls how much radiation reaches a given spot.
- VLF (very low frequency, about 3 to 30 kHz) radio signals reflect off the D-region, so changes in its electron density show up as changes in signal amplitude.
- Wait's parameters describe the height and sharpness of that reflecting boundary; LWPC is a standard code for modelling VLF propagation.
- IRI is a widely used empirical model of the ionosphere used here for comparison.
- The Gnevyshev gap is a known double-peaked pattern in solar activity around solar maximum. · level: research-level

<details><summary>Original abstract</summary>

This thesis presents a comprehensive investigation of the Earth's lower ionosphere (D-region) using a physics-based numerical modeling framework. The Electron Continuity Equation (ECE) is solved to simulate electron density (Ne) variations during solar flares, primarily driven by solar X-ray radiation. The effects of solar zenith angle are incorporated to examine the spatio-temporal evolution of Ne across different latitudes and seasons. A key contribution is the characterization of the D-region electron density response time delay (dt), defined as the time lag between peak solar X-ray flux and the corresponding peak in Ne. Annual variations reveal the influence of solar zenith angle and slant radiation effects. Statistical analysis of 455 solar flares shows a weak and dispersed inverse relationship between dt and peak X-ray flux. Altitude-dependent analysis across 60-80 km reveals a non-monotonic variation in dt, with a transition near 74-75 km. The model is further extended to incorporate solar EUV radiation under quiet conditions during Solar Cycle 24 (2008-2019). The resulting electron density profiles exhibit a dual-peak structure during solar maximum, consistent with the Gnevyshev gap, and are validated against the IRI model. An integrated autonomous framework couples the ECE-based model with log-linear extraction of Wait's parameters and the LWPC propagation model to simulate sub-ionospheric VLF signal amplitudes without observational tuning. The simulations show strong agreement with observations for multiple solar flare events and propagation paths. Finally, the framework is applied to quiet-time multi-station VLF observations over India, reproducing diurnal, seasonal, and geographical variations. This work establishes a physics-based approach linking solar forcing, D-region dynamics, and VLF propagation.

</details>

## High-energy astrophysics

### [Cosmic Rays from High-z Massive Halos](https://arxiv.org/abs/2612.00621)
*Zhi-Qiu Huang, Yutaka Ohira* · `astro-ph.HE` · arXiv:2612.00621v1 · relevance 0.18

- **In one sentence**: A theoretical study of how accretion shocks in massive dark matter halos at redshift ~10 may accelerate cosmic-ray electrons and protons, and how those particles could heat the intergalactic medium through X-ray emission and collective plasma processes.
- **In plain words**: This paper asks whether the very first high-energy charged particles, called cosmic rays, existed in the young universe and what they did to the gas between galaxies. The authors model gas falling into massive clumps of dark matter about 13 billion years ago, where shock waves can speed particles up. They report that the fast electrons should produce a potentially detectable X-ray glow, and that only the most energetic protons are likely to escape into the surrounding gas.
- **Why it matters**: Heating and ionizing the early intergalactic gas, and seeding large-scale magnetic fields, are open questions in early-universe evolution, so this work bears on them. The text suggests a possible observational signature (X-rays), but how strong that signal would be, and whether it could be seen with current instruments, is not stated in the given text.
- **Background needed**: - Cosmic rays: fast-moving charged particles (mostly protons, plus electrons) accelerated by shock waves in space.
- Redshift (z ~ 10): a measure of how far back in time we look; z ~ 10 corresponds to roughly 500 million years after the Big Bang.
- Dark matter halo: a large invisible mass concentration that gathers ordinary gas, which heats up as it falls in.
- Accretion shock: the shock wave where infalling gas slams into the halo and heats up.
- Intergalactic medium (IGM): the thin gas filling space between galaxies.
- Inverse-Compton scattering: fast electrons boosting low-energy microwave background photons up into X-rays.
- Cosmic microwave background (CMB): the faint relic radiation left over from the early universe.
- Ionization: knocking electrons off atoms, which changes how gas absorbs and emits light. · level: research-level

<details><summary>Original abstract</summary>

The impacts of cosmic rays (CRs) on cosmological evolution at the early universe are still an open question. These first-generation CRs are proposed to heat up and ionize intergalactic medium (IGM) and generate magnetic fields in large scales. In this work, we investigate CR acceleration by accretion shocks in massive dark matter halos at the redshift of $\sim 10$, where the cooling of shocked thermal gas can be ignored. The maximum accelerated energies of both electrons and protons are discussed. A potential detectable X-ray emission is expected, which is produced by inverse-Compton scattering between CR electrons and cosmic microwave background photons. These X ray could heat the IGM. Only CR protons with energy close to the maximum energy could escape into the IGM, whose cooling timescales due to collision with thermal particles are longer than the age of the universe at high redshift. Although two body scattering with these CRs can hardly heat up IGM, collective processes of CRs in IGM could efficiently heat IGM.

</details>

### [Starclashes: X-Ray Bursts from Relativistic Stellar Collisions near Massive Black Holes](https://arxiv.org/abs/2611.40309)
*Huan Yang, Mengqi Yang, Houyi Sun et al.* · `astro-ph.HE` · arXiv:2611.40309v1 · relevance 0.17

- **In one sentence**: Proposes that stars orbiting close to supermassive black holes collide with surrounding stars at relativistic speeds (~0.1c), producing shock-heated fireballs that may appear as X-ray bursts with optical and radio counterparts, and estimates collision rates from Fokker-Planck cluster models.
- **In plain words**: Some giant black holes at the centres of galaxies flare up in regular bursts called quasi-periodic eruptions, and one idea is that a small star orbiting the black hole repeatedly crashes through a disk of gas. This paper asks what happens when that companion star hits other stars in the crowded region around the black hole. The authors estimate how often such crashes would happen and use computer simulations to predict a bright X-ray flash lasting one to several hours.
- **Why it matters**: If these collisions occur, they could offer a new way to detect and count stars in the very centre of galaxies, which is hard to observe directly. The paper's link to observed flares is a proposal built on a specific interpretation of quasi-periodic eruptions, so its predictions still need to be checked against real observations.
- **Background needed**: - Supermassive black hole: a black hole with millions to billions of times the Sun's mass, at the centre of a galaxy.
- Quasi-periodic eruptions (QPEs): repeating X-ray flares from some galactic centres, with a regular timing pattern.
- Star-disk collision: the proposed QPE mechanism in which an orbiting star repeatedly passes through a gas disk around the black hole.
- Gravitational radius: a natural unit of distance near a black hole, roughly the scale at which its gravity dominates.
- Fokker-Planck model: a statistical method for tracking how a star cluster's stars move and collide over time.
- Relativistic speed: a significant fraction of light speed (here about 0.1c, or 10% of light speed).
- Radiation hydrodynamics: simulations that combine the flow of hot gas with the light it emits.
- Fireball: a hot, expanding cloud of gas and radiation produced by the collision. · level: research-level

<details><summary>Original abstract</summary>

The star-disk collision interpretation of quasi-periodic eruptions suggests that some supermassive black holes host stellar companions at orbital separations of order hundreds of gravitational radii. Using time-dependent Fokker-Planck models of nuclear star clusters, we estimate that these companions undergo collisions with surrounding stars at rates of $O(10^{-5}-10^{-4})\,\mathrm{yr}^{-1}$ per companion for black hole masses of $10^6-10^8 M_\odot$. With relative velocities of order $0.1c$, such starclashes generate energetic, shock-heated fireballs. Our three-dimensional radiation hydrodynamics simulations predict luminous X-ray bursts lasting one to several hours. Reprocessing of the fireball radiation by nearby gas clouds and interaction of the ejecta with the gaseous medium may produce optical and radio counterparts, respectively. Subsequent tidal disruption and accretion of the collision debris may power additional emission. These transients may provide an independent probe of stellar populations in the immediate vicinity of supermassive black holes.

</details>

## Stars and the Sun

### [Large-sample Statistics of Flares in Eclipsing Binaries Based on TESS and Gaia Data](https://arxiv.org/abs/2612.01822)
*Yu-Fei Chen, Sheng-Bang Qian, Li-Ying Zhu et al.* · `astro-ph.SR` · arXiv:2612.01822v1 · relevance 0.08

- **In one sentence**: A statistical survey of flares in 3420 TESS eclipsing binaries, using Gaia DR3 component parameters, that reports flare rates by spectral type, a flare frequency index, and binary-versus-single differences in flare energy and duration.
- **In plain words**: Stars sometimes suddenly brighten for a short time; these events are called flares. This paper looks at flares across a large catalog of pairs of stars that pass in front of each other (eclipsing binaries), observed by NASA's TESS satellite. The authors built an automatic method to spot flares in the light curves, estimate their energy, and then compare the results with each star's properties from the Gaia survey.
- **Why it matters**: Most earlier flare work studied individual stars, especially very energetic "superflares," so a large statistical sample is a different kind of evidence. The results bear on stellar magnetic activity and on how habitable conditions around planet-hosting stars might be affected, though the text does not directly test either link.
- **Background needed**: - Stellar flare: a sudden, short-lived burst of brightness on a star's surface, caused by magnetic energy being released.
- Eclipsing binary: two stars orbiting each other whose paths line up so they periodically dim each other as seen from Earth.
- Light curve: a record of a star's brightness over time.
- TESS and Gaia: a NASA satellite that measures brightness over time, and an ESA mission that measures precise positions, distances and properties of stars.
- Spectral type: a classification of stars by surface temperature, ordered from hot A-type to cool M-type.
- Flare frequency distribution (dN/dE): how many flares of a given energy occur; a steeper slope means small flares are much more common than large ones.
- Superflare: an unusually energetic flare, far larger than typical solar flares.
- Nanoflare: a hypothetical, much smaller flare; the paper links these to a cooling-timescale idea. · level: research-level

<details><summary>Original abstract</summary>

Stellar flares are one of the most prominent phenomena on the surface of stars, and they can have a profound impact on the space environment, constrain the stellar magnetic evolution theory, and support livable exoplanet surveys. Limited by observations, previous research was aimed at individual flaring stars, especially those with superflares. Here we searched for flares in a large-scale eclipsing-binary catalog to check their overall behavior. We constructed a new method to automatically recognize flares, extract the flare signal from a light-curve base on the adjacent flux-difference array, and calculate flare energy in terms of the synthetic luminosity of binaries. Utilizing this method, we analyzed 3420 Transiting Exoplanet Survey Satellite (TESS) eclipsing binaries, 1330 of which return 9090 flare signals. Based on the result, we provide statistics that show relations between flare behavior and individual component parameters that are obtained from Gaia DR3. The main conclusions include: (1) the flare rate among different spectral types of stars increases from A to M types, and over 60% of M-type stars in binaries have flares; (2) the frequency of flares $dN/dE \sim 1.68 \pm 0.05$, and this is similar to the most active G-type dwarfs; (3) flares on binaries emit more energy and last longer than those on single stars; (4) the peak ratio of flares is constrained partly by tidal potential, which may lead to multiple nanoflares causing an extended cooling timescale.

</details>

### [The Deep Euclid Bulge Survey: 150 million stars, the IMF across the bulge, and the discovery of wide binaries](https://arxiv.org/abs/2612.00156)
*Cheyanne Shariat, Daniel R. Weisz, Kareem El-Badry et al.* · `astro-ph.GA` · arXiv:2612.00156v1 · relevance 0.06

- **In one sentence**: Using deep Euclid imaging of the Galactic Bulge, the authors build a 150-million-star catalog, measure its completeness, calibrate astrometry to Gaia, estimate the stellar mass function and wide-binary fraction, and compare against the upcoming Roman bulge survey.
- **In plain words**: This paper uses images from the Euclid space telescope to make a very detailed catalog of about 150 million stars in the central bulge of our Milky Way galaxy. The authors check how many faint stars they can reliably detect, and they measure how stars of different masses are distributed. They also use older Hubble images from 2004–2005 to track how stars move over 20 years, which reveals pairs of stars that orbit each other from far apart.
- **Why it matters**: The catalog covers a crowded, dusty region that is hard to observe, and it is meant to serve as a reference for NASA's future Roman telescope survey of the same area. The finding that wide star pairs are about one-third as common in the bulge as near the Sun, which the authors attribute to nearby stars passing by and breaking pairs apart over billions of years, connects to how stellar systems survive in dense environments. The text does not show how well these explanations hold up beyond this data set.
- **Background needed**: - The Galactic Bulge is the dense, central region of the Milky Way, full of old stars and heavy dust that blocks light.
- Euclid is a European space telescope; Roman is a NASA telescope planned for the same region.
- Photometry means measuring star brightness; astrometry means measuring star positions and motions. Gaia is a space mission that provides the precise reference positions used for calibration.
- Completeness is the fraction of real stars that a survey actually detects at a given brightness; 50% completeness means half are missed.
- The initial mass function (IMF) describes how many stars form at each mass; the slope (alpha) summarizes that distribution.
- A wide binary is a pair of stars bound together but separated by thousands of astronomical units (one au is the Earth–Sun distance). Proper motion is the apparent drift of a star across the sky, in milliarcseconds per year.
- A parsec (pc) is about 3.26 light-years; an arcminute is 1/60 of a degree. · level: research-level

<details><summary>Original abstract</summary>

We present a deep photometric and astrometric catalog of the Galactic Bulge with Euclid, containing about 150 million stars over 5.1 deg$^2$ at 0.1 arcsec resolution. By performing crowded-field photometry of all 16 exposures with DOLPHOT, we resolve about three times more stars and reach 2--3 mag deeper than the public Q2 catalog. Using artificial star tests, we quantify the survey sensitivity, finding 50% completeness at $I_E\approx24$ (AB) in crowded fields and $I_E\approx26.5$ in the sparsest (dustiest) regions. We calibrate stellar positions to the Gaia DR3 reference frame, reaching a precision of 0.7 mas at $I_E<20$ and 2.8 mas at $I_E\approx24.3$. After correcting for extinction and incompleteness, the density of G/K stars falls from about 6,500 arcmin$^{-2}$ at 200 pc from the Galactic Center to about 2,700 arcmin$^{-2}$ at 400 pc. Scaling these densities, we predict that the five Roman bulge fields contain 120--260 million stars brighter than F146 = 23--25. The completeness-corrected catalog indicates a nearly uniform initial mass function across the inner bulge. The IMF slope ranges from $\alpha=-2.31$ to $-2.50$ over 0.66--0.84 $M_\odot$, with a mean of $-2.39\pm0.05$. Combining Euclid with HST images from 2004--2005, we measure 20-year proper motions in two small regions with a precision of $\sim0.1$ mas yr$^{-1}$. Both regions show an excess of comoving pairs at 1,000--4,100 au, revealing a population of wide binaries in the bulge. We infer an intrinsic wide binary fraction of about 2% at 1,000--5,000 au, roughly one-third that of the solar neighborhood. This deficit is well explained by disruption from stellar flybys in the dense bulge over about 10 Gyr. The catalog has roughly the resolution and depth of the Roman Galactic Bulge Time Domain Survey and provides an early astrometric epoch, optical reference and short-baseline light curves for stars Roman will monitor.

</details>

## Chemical physics

### [Real-Time TDDFT with the Skala Neural-Network Functional: Excitation Energies and Current-Density Correction](https://arxiv.org/abs/2612.02286)
*Pulkit Joshi, Marek Sierka* · `physics.chem-ph` · arXiv:2612.02286v1 · relevance 0.15

- **In one sentence**: The paper implements the neural-network exchange-correlation functional Skala in TURBOMOLE via GauXC and benchmarks it for real-time TDDFT excitation energies on QUEST valence states, with a current-density-corrected kinetic energy density.
- **In plain words**: The paper tests a machine-learned recipe for approximating how electrons interact inside molecular calculations, and asks how well it predicts the energies at which molecules absorb light. The authors built the method into a standard quantum chemistry program and compared it against several established approaches on a published benchmark set. They also tested a correction that accounts for electron current flow, which lowered the predicted excitation energies slightly.
- **Why it matters**: Neural-network functionals are being developed to improve the accuracy of quantum chemistry calculations, and this work checks one of them on excited states, which it was not trained on. The results are mixed: it does well on some classes of states and worse on charge-transfer and Rydberg states, so the paper is best read as a careful benchmark rather than a general claim of superiority.
- **Background needed**: - Density functional theory (DFT): a method that computes molecular electron behaviour from electron density, using an approximate "exchange-correlation" term that carries most of the difficulty.
- Time-dependent DFT (TDDFT): an extension used to predict excited states, i.e. the energies at which molecules absorb light.
- Real-time TDDFT: simulates how electron density evolves in time under a light pulse, rather than solving for excitations directly.
- Skala: a neural-network exchange-correlation functional; the paper states it has no exact exchange and was not trained on excitation energies.
- Valence and Rydberg states: valence states involve bonding-type electrons; Rydberg states are diffuse, highly extended excitations.
- Charge-transfer states: excitations where electron density moves substantially from one part of a molecule to another.
- Mean absolute error (MAE) in eV: average size of the prediction error against reference values; smaller is better.
- Functional names (PBE0, CAM-B3LYP, TPSS, r2SCAN): established approximations to the exchange-correlation term used for comparison.
- QUEST database: a published benchmark set of excitation energies. · level: research-level

<details><summary>Original abstract</summary>

We report the implementation of the neural-network exchange-correlation functional Skala in TURBOMOLE through GauXC and its use in real-time time-dependent density functional theory with the current-corrected kinetic energy density. Although Skala contains no exact exchange and was trained without molecular excitation energies, it gives a mean absolute error of 0.21 eV for 34 bright valence states selected from the QUEST database, compared with 0.26 eV for CAM-B3LYP and 0.39 eV for the meta-generalized gradient approximations TPSS and r$^2$SCAN, and for the 26 $\pi\to\pi^*$ states among them it has the smallest mean absolute error of the nine functionals tested. It is less accurate than PBE0 and CAM-B3LYP for the compounds of the QUEST charge-transfer set, where its error increases with the charge-transfer character assigned in QUEST, and for Rydberg states in the def2-TZVPD basis set; over all 49 valence states its mean absolute error of 0.24 eV is close to the 0.23 eV of CAM-B3LYP. The current correction lowers all 50 valence excitation energies examined, by 0.022 eV on average for $\pi\to\pi^*$ states and by up to 0.306 eV for $n\to\pi^*$ and $\sigma\to\pi^*$ states of small molecules, in agreement with a first-order estimate, and changes the mean absolute errors by 0.02 eV or less.

</details>

### [Exact virial relation linking kinetic correlation and total energy for approximate density functionals](https://arxiv.org/abs/2612.02427)
*Raina Y. Xu, Viktor N. Staroverov* · `physics.chem-ph` · arXiv:2612.02427v1 · relevance 0.15

- **In one sentence**: The paper shows that the total energy from common density-functional approximations satisfies the exact virial relation T_s + T_c = -E (for atoms and stationary molecular geometries in the complete-basis-set limit), with T_c defined through uniform coordinate scaling of the correlation functional.
- **In plain words**: Computer models of electrons in atoms and molecules often rely on approximate formulas, called density functionals, to estimate energy. This paper checks whether those approximate formulas still obey a classic exact rule, the virial relation, that ties together different kinds of energy. The authors report that they do, for atoms and for molecules at stable geometries, when the calculations use sufficiently large sets of basis functions.
- **Why it matters**: The result suggests a practical way to get a hard-to-compute piece of energy, the kinetic correlation energy, directly from quantities that are easier to obtain. It may matter for developers of density functionals, though the text alone does not show how widely this would be used.
- **Background needed**: - Density functional: a formula that estimates a system's energy from its electron density, the distribution of electrons in space.
- Virial relation: an exact identity relating kinetic (motion) energy and potential (interaction) energy in a stable system.
- Kinetic correlation energy: the part of the motion energy caused by electrons avoiding one another, not captured by the simple non-interacting picture.
- Uniform coordinate scaling: stretching or shrinking all electron positions by the same factor, used to define the kinetic correlation energy.
- Complete-basis-set limit: the idealized result when the set of mathematical functions used in the calculation is made as large as needed.
- Nuclear-force term: an extra correction needed for molecular geometries that are not at equilibrium, where atomic nuclei feel net forces. · level: research-level

<details><summary>Original abstract</summary>

We show that the self-consistent total energy $E$ obtained with common density-functional approximations obeys the virial relation $T_{\rm s}+T_{\rm c}=-E$ for atoms and stationary molecular geometries in the complete-basis-set limit, as though the functional were exact. Here, $T_{\rm s}$ is the noninteracting kinetic energy and $T_{\rm c}$ is the kinetic correlation energy defined by the uniform-coordinate-scaling response of the correlation functional. Although approximate correlation functionals are generally nonhomogeneous under this scaling, the coordinate-scaling expression for $T_{\rm c}$ provides precisely the kinetic$\unicode{x2013}$potential weighting required for the virial relation to hold. For nonstationary molecular geometries, the relation includes an additional nuclear-force term. It follows that, with sufficiently flexible basis sets, $T_{\rm c}$ can be evaluated for approximate density functionals directly from $E$, $T_{\rm s}$, and nuclear gradients when necessary.

</details>

## Materials science

### [Guided wave spectral monitoring for defect detection in moving wires](https://arxiv.org/abs/2612.01441)
*Georg Watzl, Wolfgang Haderer, Klarissa Meirer et al.* · `physics.class-ph` · arXiv:2612.01441v1 · relevance 0.14

- **In one sentence**: A guided-wave ultrasonic method that uses the axial motion of an aluminum wire as a natural scan, with a local 2D Fourier transform revealing defect-scattering branches whose wavenumbers are sums or differences of incident and scattered modes, demonstrated with laser-ultrasonic measurements on artificially defected wires.
- **In plain words**: Wires are often drawn through several stages in a factory, and a hidden flaw inside can snap the wire and stop production. This paper describes a way to look for such flaws while the wire is still moving, using sound waves sent along the wire. The authors show, in laboratory tests on aluminum wires with artificial defects, that a mathematical re-arrangement of the recorded signals makes weak echoes from a defect easier to see than in the raw recordings.
- **Why it matters**: Catching flaws between drawing stages could help prevent wire breaks and downtime in manufacturing, which is the practical motivation. The text says the approach may also support locating and classifying defects and is not limited to laser ultrasound, but these extensions are not tested in the paper.
- **Background needed**: - Guided waves: sound waves that travel along a long object such as a wire, confined by its boundaries, and can take several propagation modes.
- Wavenumber: how many wave cycles fit per unit length; the spatial counterpart of frequency.
- Space-time data: recordings of signal versus both position and time along the wire.
- Two-dimensional Fourier transform: a standard tool that splits such data into its component wave patterns; here it is applied to a short sliding window so it updates continuously.
- Laser ultrasound: generating and detecting ultrasound with pulsed lasers, without touching the part.
- Scattering: the partial reflection of a wave when it meets a defect. · level: research-level

<details><summary>Original abstract</summary>

Wire manufacturing commonly relies on multi-stage drawing, during which embedded defects may cause wire breakage and production interruptions. This motivates non-destructive inspection methods capable of detecting defects in moving wires between drawing stages. We present an ultrasonic guided-wave monitoring approach that exploits the inherent motion of the wire as a scanning mechanism. As a defect moves relative to fixed excitation and detection positions, the changing propagation paths of incident and scattered waves produce characteristic position-dependent structures in the measured space-time data. A local two-dimensional Fourier transform yields a spatiotemporal spectrum whose scattering-related branches correspond to sums or differences of the incident and scattered modal wavenumbers, depending on the relative defect position. Laser-ultrasonic measurements on aluminum wires containing artificial defects demonstrate the formation and position-dependent evolution of these spectral signatures. The results show that local spectral analysis can improve the visibility of weak defect-scattered signals compared with the original space-time representation. The finite spatial analysis window enables continuously updated spectral evaluation, providing a basis for future in-line monitoring applications. Beyond defect detection, the resulting spectral signatures may also provide information for defect localization and classification. The underlying monitoring principle is not restricted to laser ultrasound.

</details>

### [Influence of the reduction temperature of TiO2rGO nanotubes on the structural defects studied by Raman spectroscopy](https://arxiv.org/abs/2612.01579)
*T. S. Pinheiro, W. Rondan, M. F. Malateaux et al.* · `cond-mat.mes-hall` · arXiv:2612.01579v1 · relevance 0.11

- **In one sentence**: Study of how the reduction (heat-treatment) temperature of TiO2 nanotubes decorated with reduced graphene oxide affects their defect structure, as read out by Raman spectroscopy, with 420 °C reported as the optimum.
- **In plain words**: Titanium dioxide is a material that can help break down pollutants when lit with ultraviolet light, but it only responds to a narrow band of that light. This paper mixes it with a carbon-based sheet material (graphene oxide) and heats the mixture to different temperatures to find the setting that gives the cleanest, least defective structure. The authors report that about 420 °C worked best, based on laser-scattering measurements of the material.
- **Why it matters**: Making a photocatalyst that works with more of the light spectrum is a long-standing goal, so the question of how to tune the heat treatment matters for that. The text also mentions possible uses in CO2 storage, but it does not show any CO2 test, so that link remains speculative.
- **Background needed**: - Photocatalyst: a material that speeds up chemical reactions, such as breaking down pollutants, when light hits it.
- Titanium dioxide (TiO2): a common photocatalyst; its 3.2 eV band gap means it mainly absorbs ultraviolet light.
- Nanotubes: tiny hollow tubes, here made of TiO2.
- Graphene oxide (GO) and reduced GO (rGO): carbon sheets with oxygen groups; heating reduces (removes) many of those groups and restores some of graphene's electrical and light-absorbing behaviour.
- Dip-coating: dipping a material into a liquid and withdrawing it to leave a thin coating.
- Raman spectroscopy: shining a laser on a material and reading the scattered light to identify its structure and defects. The D and G bands and their ratio (ID/IG) are common indicators of disorder in carbon.
- Band gap: the energy needed for a material to absorb light and start a reaction. · level: intermediate

<details><summary>Original abstract</summary>

Titanium oxide (TiO2) is an excellent photocatalyst, under ultraviolet light irradiation, for the degradation of various organic pollutants. However, TiO2 is limited by its high band gap value (3.2 eV). To overcome this limitation, graphene oxide (GO) and its derivatives, with their high specific surface area and excellent light absorption properties, can enhance the efficiency of the photocatalytic properties of TiO2 nanotubes. In this study, a material with potential use in photocatalysis was prepared by thermally incorporating GO into titanium oxide nanotubes (TiO2NTs) using dip-coating deposition. The samples were characterized by Raman spectroscopy, field emission gun scanning electron microscopy (FEG-SEM), Fourier transform infrared spectroscopy (FTIR), Thermogravimetric analysis/differential scanning calorimetry/differential thermogravimetry and UV Vis spectroscopy. These techniques allowed for the observation of the effect of thermal treatment on the nanocomposite. It was determined that the optimum temperature for the thermal treatment of the TiO2NTs/GO nanocomposite is 420 {\deg}C, evidenced by the analyzed Raman parameters (G-band, FWHM, ID/IG, distance between defects - LD and G-band position), which are consistent with a material that has few defects (increased LD). Furthermore, the characterizations demonstrated the satisfactory formation of a reduction of functional groups for the formation of uniform TiO2/rGO nanotubes, decrease in the edge defects of GO, tuning of the diameter TiO2 and confirming the efficiency of the synthesis process of these nanostructures. Finally, the results are promising for potential applications in devices for photocatalysis and CO2 storage.

</details>

## Soft matter and polymers

### [Topological Origins of the Entanglement Length in Linear Polymers](https://arxiv.org/abs/2612.00051)
*Kasturi Barkataki, Yunqi Li, Benjamin Aspinall et al.* · `cond-mat.soft` · arXiv:2612.00051v1 · relevance 0.14

- **In one sentence**: Molecular dynamics simulations of coarse-grained linear polymer melts use knot and linking invariants (Jones polynomial, second Vassiliev measure, Gauss linking integral, Milnor triple linking) to quantify topological entanglement and relate it to the entanglement length.
- **In plain words**: Long plastic-like molecules in a melt get tangled with one another, and this tangling controls how the material flows. The paper uses computer simulations and mathematical tools borrowed from knot theory to count and measure these tangles at the level of single chains, pairs of chains, and triples of chains. The authors report that the tangling grows with chain length and that a shift appears near a chain length of about 90 units, which they link to the entanglement length.
- **Why it matters**: Entanglement length is a key number used to predict how polymers flow, so a topological account of where it comes from could tie microscopic structure to bulk behaviour. The text is limited to simulation results from one model, so how far the findings generalise to real polymers is not shown here.
- **Background needed**: - Polymer melt: many long chain molecules packed together without solvent.
- Entanglement: chains cannot pass through each other, so they act like constraints that slow flow; the entanglement length is the typical chain segment size between these constraints.
- Coarse-grained simulation: a simplified model where groups of atoms are represented as single beads.
- Knot theory: a branch of mathematics classifying knots; invariants such as the Jones polynomial give a fingerprint that distinguishes knot types.
- Linking: two closed loops are linked if they cannot be pulled apart; the Gauss linking integral measures this for pairs, and the Milnor triple linking measure extends it to three loops.
- Trefoil knot: the simplest nontrivial knot type. · level: research-level

<details><summary>Original abstract</summary>

Polymer entanglement plays a central role in determining the dynamics and rheology of materials. Its microscopic origins however remain challenging to understand, partially due to the lack of meaningful quantitative approaches to account for the interplay of local topological constraints and the global polymer chain conformational complexity. Using molecular dynamics simulations of coarse-grained linear polymers in a melt, we develop a quantitative topological framework for measuring the single chain, pairwise and triple-chain entanglement and its relation to the entanglement length, a key parameter in describing polymer rheology. Our method is based on the Jones polynomial, the second Vassiliev measure, the Gauss linking integral, and the Milnor triple-linking measure, all of which are evaluated directly on linear polymers. We show that topological complexity at all levels grows systematically with molecular weight with a distinct hierarchy showcasing single and triple linking as more relevant to polymer entanglement effects. In particular, we find a topological transition at $N_e \approx 90$ (the entanglement length) which signals the appearance of highly complex chain conformations analogous to classical knots and the emergence of a rare special type of triple linking. We find that knotting becomes tighter with molecular weight, with trefoil knots occupying a progressively smaller fraction of the polymer contour while retaining an approximately constant knot length, equal to $N_e$. These results suggest that the emergence of the entangled regime in linear polymers is accompanied by topological organization across multiple levels, extending beyond pairwise interaction (contacts) of chains alone.

</details>

### [Charged Colloidal Crystals as a Third Soft-Matter Brazovskii Platform](https://arxiv.org/abs/2612.00441)
*Hao Wu* · `cond-mat.soft` · arXiv:2612.00441v1 · relevance 0.11

- **In one sentence**: A derivation, from a finite-range lattice model plus screened electrostatics, of a Gaussian shell-softening kernel for charged colloidal crystals using the dilation field as order parameter, with a claimed Brazovskii-type first-order transition, a spinodal at xi_c=(1+sqrt(gamma))^2, and a fitted width exponent of 0.502.
- **In plain words**: The paper looks at tiny charged particles suspended in liquid that arrange themselves into crystal-like patterns. It asks whether these crystals can show a particular kind of sudden structural change, driven by fluctuations in a band of preferred wavelengths, of the sort seen in liquid crystals and block copolymers. The author derives a mathematical model for this and reports predicted length scales, a transition point, and a fitted exponent, all from the stated model rather than from experiments.
- **Why it matters**: If the model holds, charged colloidal crystals could be tuned with particle charge, salt level, and lattice interactions to test a transition type that has so far been studied in other soft materials. The text gives only theory and a numerical fit, so any link to real experiments is untested here.
- **Background needed**: - Colloids: micron-scale particles suspended in a liquid; charged ones repel each other through a screened electric field.
- Screening length (Debye length): the distance over which charges in salt water shield each other.
- Brazovskii transition: a fluctuation-driven first-order change where order forms at a preferred finite wavelength, not at zero wavelength.
- Order parameter: a single number that tracks the phase; here, the local compression or expansion of the lattice (divergence of displacement).
- Structure factor: a measure of how strongly the particle arrangement repeats at each wavelength, often measured by scattering.
- Spinodal: the point where a phase becomes unstable and changes without an energy barrier.
- Fisher–Widom line: a boundary separating regimes of oscillating versus monotonic decay of correlations.
- Fitted exponent: a power-law slope estimated from numerical data over a limited range. · level: research-level

<details><summary>Original abstract</summary>

The Brazovskii mechanism describes fluctuation-induced first-order transitions associated with soft modes on a finite-wave-vector shell. Here we derive a Gaussian shell-softening kernel for charged colloidal crystals from screened electrostatic softening and nonlocal elastic rigidity, using the scalar dilation field $\theta=\nabla\cdot\mathbf u$ as the order parameter. A finite-range central-force lattice supplies the positive strain-gradient term, and Gaussian integration of the electrostatic field supplies the screened softening term. The kernel reaches its Gaussian spinodal at $\xi_c=(1+\sqrt{\gamma})^2$ and yields the onset period $L\approx2\pi\sqrt{\ell\lambda_D}$. The structure-factor width scales as $(\xi_c-\xi)^{1/2}$; a full-kernel numerical fit over a finite interval gives exponent $0.502$. The same kernel predicts a Fisher--Widom boundary and explicit oscillation and decay wave vectors. Peak position, peak width, and real-space decay are therefore related experimental probes of one microscopic action. Since particle charge, ionic strength, and lattice interactions provide distinct controls, these results establish charged colloidal crystals as a third soft-matter Brazovskii platform alongside liquid crystals and block copolymers.

</details>

## AI for chemistry and materials

### [Equivariant Neural Network-Augmented Polarizable Force Fields for Solvent Simulations: Water as an Example](https://arxiv.org/abs/2612.00567)
*Anoop Ajaya Kumar Nair, Moritz Sallermann, Magnus Andreas Hilduberg Christiansen et al.* · `physics.chem-ph` · arXiv:2612.00567v1 · relevance 0.31

- **In one sentence**: SCME-MACE couples a physics-based polarizable multipole water model (SCME) with a MACE equivariant graph neural network that is trained by difference learning to correct only the short-range residual, and validates it on water clusters, liquid water and ice.
- **In plain words**: Computer simulations of water need to capture both how its electric charges shift in response to neighbours (a long-range effect) and the short-range quantum effects behind hydrogen bonds. This paper combines a traditional physics-based water model that handles the long-range charge effects with a machine-learned model that handles the short-range part. The machine-learned part is trained only to fix what the physics model misses, so the long-range electrostatics are not counted twice.
- **Why it matters**: Machine-learned potentials are usually limited by a finite cutoff distance, so they miss long-range forces; this hybrid design is a way to get both. The text reports that the hybrid recovers the correct long-range decay of interaction energy beyond the network's cutoff, where standard MACE fails, and reproduces infrared spectra, which suggests a route for other solvent simulations, though the text does not show how far it generalises beyond water.
- **Background needed**: - Force field: a mathematical rule giving the energy of atoms as a function of their positions; used to run molecular simulations.
- Polarizability: how much a molecule's charge distribution shifts in an electric field, e.g. from nearby molecules.
- Multipole expansion: describing charge distribution by point-like terms (dipole, quadrupole, hexadecapole) instead of individual electrons.
- Machine-learned interatomic potential: a neural network trained on quantum-chemistry calculations to predict atomic energies and forces.
- Cutoff radius: the maximum distance over which a model looks at neighbouring atoms; interactions beyond it are ignored.
- Equivariant network: a model whose predictions rotate consistently with the molecule, so physical symmetries are respected.
- Foundation model (mace-mp-0): a general pretrained model that is then adapted to a specific task.
- Difference learning: training a model to predict only the error of a cheaper model.
- DFT (density-functional theory): a standard quantum-mechanical method used as the reference here.
- Hydrogen bonding: a weak attraction between a hydrogen atom and a nearby electronegative atom, central to water's behaviour. · level: research-level
- Matched keywords: molecular, force field

<details><summary>Original abstract</summary>

Accurate molecular simulations of water require a faithful description of both the long-range, self-consistent electrostatic polarization response and the short-range quantum-mechanical interactions that govern hydrogen bonding. Physically motivated polarizable force fields capture the former with well-defined, transferable parameters, while machine-learned interatomic potentials excel at the latter but, due to their finite atomic cutoffs, cannot represent long-range and many-body electrostatic effects without additional architecture-specific machinery. Here we present SCME-MACE, a hybrid potential that combines the Single-Center Multipole Expansion (SCME), a polarizable force field built on geometry-dependent multipole moments up to the hexadecapole and self-consistently induced dipole and quadrupole moments, with an equivariant graph neural network based on the Message Passing Atomic Cluster Expansion (MACE) architecture. The neural network component is trained, via a difference-learning approach starting from the mace-mp-0 foundation model, to correct only the residual short-range interactions not captured by SCME, avoiding double counting of long-range electrostatics. We validate SCME-MACE against density-functional-theory reference data for water dimers, trimers, and clusters up to hexamers, as well as for liquid water and ice. The hybrid model reproduces reference interaction energies with sub-meV-per-atom accuracy, correctly recovers the long-range asymptotic decay of the interaction energy beyond the neural network's cutoff radius, where standard MACE fails, captures the induction-driven anisotropy of cluster polarizabilities, and reproduces infrared vibrational spectra, demonstrating a transferable and interpretable route to combining physical and data-driven potentials.

</details>

### [Dual-Loop Active Learning for Low-Data De Novo Molecular Generation under CNS and Docking Constraints](https://arxiv.org/abs/2612.01907)
*Shahzeb Khan, Chiara Pallara, Barbara Monti et al.* · `q-bio.BM` · arXiv:2612.01907v1 · relevance 0.25

- **In one sentence**: A nested active-learning loop adapts a pretrained chemical language model with 138 SIK3-related seed molecules, using drug-likeness/BBB filters in an inner loop and Glide docking in an outer loop, with a fixed-corpus control and a Chemformer beam-search comparison.
- **In plain words**: Drug designers want new candidate molecules for brain-related targets, but there is often very little data on the target itself. This paper tests whether an AI text-style model that writes molecules can be improved with a small amount of data by repeatedly checking its output against rules and a docking score, then feeding the chosen molecules back into its training set. The authors report that pass rates and docking-hit rates rose over iterations, and that a version without this update did not show the same gain.
- **Why it matters**: It offers a low-data way to guide molecule generation under several constraints at once, which matters where experimental data is scarce. The evidence is purely computational, as the authors themselves stress, so its practical value for drug discovery is still unproven.
- **Background needed**: - Chemical language model: an AI model trained on molecule text notations (such as SMILES strings) that generates new molecules.
- Active learning: a loop where the model's outputs are scored, the best ones are selected, and they are added back to training data.
- Nested loops: an inner loop of fast filters (drug-likeness, synthetic accessibility, novelty, blood-brain barrier descriptors) and an outer loop using slower docking simulation.
- Docking (Glide): a computer simulation estimating how well a molecule binds a protein target; a rough proxy, not a measure of real activity.
- CNS: central nervous system, the brain and spinal cord; crossing the blood-brain barrier is a key hurdle for such drugs.
- Chemformer with beam search: a related model and a decoding method that picks high-probability outputs; here it lost diversity.
- Fixed-corpus control: a comparison run where training data is not updated, used to test whether updating itself causes the gains. · level: research-level
- Matched keywords: molecular, drug discovery

<details><summary>Original abstract</summary>

In drug discovery, designing new molecules for CNS targets is challenging when target-specific data is scarce and desirable properties cannot be reduced to a single reward. We study whether a pretrained chemical language model can be adapted under a constrained regime using nested active learning (AL). Starting with $138$ Salt-Inducible Kinase~3 (SIK3) related molecules, the inner loop filters new chemical entities (NCEs) for drug-likeness, synthetic accessibility (SA), novelty, and BBB-relevant descriptors; an outer loop uses Glide Standard Precision docking to select molecules and write them back into the training corpus. Across six iterations, the model repeatedly improves within fixed constraint levels: property-filter pass rates increase from $54.3\%$ to $60.9\%$ and docking-hit rates from $6.4\%$ to $7.4\%$ in the first iteration pair, with analogous recovery under stricter cutoffs. A fixed-corpus control does not show this recovery, supporting a role for iterative training corpus updating in guiding the search toward the desired chemical space. An alternative Chemformer setup with beam search decoding loses diversity under the same schedule. We therefore present AL as a promising low-data strategy for computationally constrained tasks such as CNS molecular design, while emphasising that the reported evidence is computational and requires experimental validation.

</details>

## Biochemistry

### [Gestational Estrogen Suppression Alters Serine Racemase Expression in the Nonhuman Primate Placenta and Developing Fetal Brain](https://www.biorxiv.org/content/10.64898/2026.11.30.767447v1)
*Khoshravesh, S.; Liu, A.; Aberdeen, G. W. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.30.767447 v1 · relevance 0.08

- **In one sentence**: In pregnant baboons, blocking estrogen synthesis with letrozole raised serine racemase (the enzyme that makes D-serine) in the placenta and fetal prefrontal cortex, while estradiol replacement generally reversed or attenuated this effect.
- **In plain words**: This study looks at what happens to an enzyme that makes a brain signaling molecule when a pregnancy's natural estrogen is lowered. Researchers gave pregnant baboons a drug that blocks estrogen production, some animals also received estrogen back, and others got no treatment. They then measured the enzyme in the placenta and in the developing fetal brain.
- **Why it matters**: Estrogen during pregnancy is known to matter for placenta function and fetal brain growth, and D-serine helps signaling between brain cells, so a shift in this enzyme could be relevant to neurodevelopment. The text itself says it is not yet known whether these changes alter D-amino acid metabolism or brain development, so the link remains unproven.
- **Background needed**: - Estrogen: a sex hormone that rises strongly during pregnancy and is made largely by the placenta.
- Letrozole: a drug that blocks the body's making of estrogen (an aromatase inhibitor).
- Serine racemase (SR): an enzyme that converts L-serine into D-serine.
- D-serine: a mirror-image form of an amino acid that acts as a co-agonist at NMDA receptors, which are brain receptors involved in learning and nerve signaling.
- Western blotting and immunofluorescence: lab methods to measure how much of a protein is present and where it sits in tissue.
- Nonhuman primate model: baboons are used because their pregnancies and brain development are closer to humans than rodents. · level: research-level

<details><summary>Original abstract</summary>

Gestational estrogen availability contributes to placental function and fetal brain development, yet its association with D-amino acid metabolism remains poorly understood. Serine racemase (SR) produces D-serine, an endogenous N-methyl-D-aspartate receptor co-agonist involved in neuronal signaling and neurodevelopment. Using a nonhuman primate model, we investigated whether suppression of endogenous estrogen synthesis alters SR expression in the placenta and developing fetal brain. Pregnant baboons received letrozole, letrozole with estradiol (E2) replacement, or no treatment during the second half of gestation. SR expression and localization were assessed in placenta and fetal prefrontal cortex by Western blotting and immunofluorescence. Letrozole increased SR protein abundance in the placenta (3.1-fold) and fetal prefrontal cortex (3.5-fold). E2 replacement attenuated placental SR expression by both methods. In the fetal brain, E2 replacement reduced SR-positive area by immunofluorescence, whereas SR protein abundance did not differ significantly between the letrozole and letrozole + E2 groups by Western blotting. SR was detected in CK7-positive trophoblasts and in neuronal, astrocytic, and vascular compartments of the fetal cortex. These findings show that gestational estrogen suppression is associated with increased SR expression in the primate placenta and developing fetal brain. Whether these changes alter D-amino acid metabolism or fetal neurodevelopment remains to be determined.

</details>

### [AlphaFold3 prediction of sweet protein binding to the human sweet taste receptor TAS1R2/TAS1R3](https://www.biorxiv.org/content/10.64898/2026.11.27.769765v1)
*Berg, J.; Zhang, T.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.27.769765 v1 · relevance 0.07

- **In one sentence**: Tests whether AlphaFold3 co-folding predictions of sweet proteins bound to the human TAS1R2/TAS1R3 sweet taste receptor identify plausible binding interfaces, using 19 ligands (15 non-sweet controls) with three seeds each.
- **In plain words**: Sweet-tasting proteins switch on the human sweet taste receptor at very low concentrations, but no experimental structure of one of these proteins bound to the receptor exists. The authors asked an AI structure predictor, AlphaFold3, to model these pairings and checked whether the predicted contact points matched earlier mutation studies. Only the monellin protein gave consistent, plausible-looking complexes; the thaumatin and brazzein models looked no different from those for non-sweet control molecules.
- **Why it matters**: It shows where AI structure prediction may be useful for receptor-ligand questions and where it is not yet reliable. The authors suggest the monellin model could guide further analysis and experiments, but this is a prediction, not a confirmed structure, and the text does not show that it has been tested experimentally.
- **Background needed**: - Sweet taste receptor TAS1R2/TAS1R3 is a pair of proteins (a heterodimer) on the tongue that detects sugar-like taste.
- Sweet proteins such as monellin, thaumatin and brazzein are large protein molecules that activate this receptor at nanomolar (very dilute) concentrations.
- AlphaFold3 is an AI tool that predicts how molecules fold and bind together; "co-folding" means predicting a complex of two or more molecules at once.
- "Seeds" are repeated runs with different random starting points, used to check whether predictions are stable.
- Mutagenesis data are results from experiments where specific amino acids are changed to see which ones matter for binding.
- The umami receptor TAS1R1/TAS1R3 is used as a comparison to test specificity. · level: research-level

<details><summary>Original abstract</summary>

The extraction of meaningful information about functional macromolecular complexes from three-dimensional structure predictions represents a great opportunity and a challenge. Sweet proteins activate the human sweet taste receptor TAS1R2/TAS1R3 at nanomolar concentrations. No structure of a complex between a sweet protein and a receptor has been determined, and only limited information is available, from receptor and ligand mutagenesis. We asked whether co-folding prediction could locate the relevant interfaces, using AlphaFold3 to predict complexes of the full-length heterodimer with nineteen ligands at three independent seeds each, giving 285 models. Fifteen of the ligands have no reported sweet taste activity at this receptor and serve as controls. For the sweet protein monellin, the predicted complex structures were quite similar to one another, and the predicted interfaces were consistent with extant mutagenesis data. This consistency did not occur when TAS1R2 was replaced by TAS1R1, corresponding to the umami receptor. Two other sweet proteins, thaumatin and brazzein, did not yield consistent predicted structures and the characteristics of the family of predicted structures were not substantially different from those for the control proteins. Taken together, these results suggest that the predicted structures of the monellin-sweet receptor complex may be sufficiently close to reality to serve as the basis for further analysis and experimental design whereas the structures of the other complexes and the features that distinguish sweet from non-sweet proteins remain elusive through these methods.

</details>

## Pharmacology and drug discovery

### [Development, Physicochemical Characterization of Ocimum tenuiflorum Leaves Extract-Alginate-Gelatin hydrogels and its antimicrobial activity](https://www.biorxiv.org/content/10.64898/2026.12.01.770443v1)
*Barik, S. K.; Ghume, P.; Apsingekar, D. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.01.770443 v1 · relevance 0.05

- **In one sentence**: A feasibility study describing an alginate-gelatin hydrogel loaded with Ocimum tenuiflorum (holy basil) leaf extract, crosslinked with calcium chloride, and screened for physicochemical properties and activity against Staphylococcus aureus.
- **In plain words**: Researchers wanted a wound dressing that is a soft, water-rich gel made from natural materials and infused with an extract of holy basil, a plant with known antimicrobial properties. They built the gel, measured properties such as how much it swells, takes up water, and breaks down, and checked its structure with infrared spectroscopy. They also tested whether it could inhibit Staphylococcus aureus, a common skin bacterium, in a lab dish.
- **Why it matters**: Skin and soft tissue infections are a common concern for wound care, and natural, plant-based dressings are an area of active interest. The text describes the work as a feasibility study, so it is an early step rather than evidence of a working clinical product.
- **Background needed**: - Hydrogel: a water-swollen gel network that can hold moisture and act as a wound dressing.
- Alginate and gelatin: natural polymers (from seaweed and animal collagen) used to build such gels.
- Ionic crosslinking with calcium chloride: calcium ions link alginate chains together to set the gel.
- Plant extract: a liquid made by dissolving active compounds (here eugenol, rosmarinic acid, flavonoids) out of holy basil leaves.
- Physicochemical tests: measurements of swelling, water uptake, gel fraction, moisture, degradation and surface pH.
- FTIR spectroscopy: a method that identifies chemical bonds by how they absorb infrared light.
- Agar well diffusion: a lab test where a clear zone around a well shows how far an agent stops bacterial growth. · level: intermediate

<details><summary>Original abstract</summary>

Ocimum Tenuiflorum commonly known as holy basil is a medicinal plant long valued for its therapeutic properties. It contains bioactive compounds like eugenol, rosmarinic acid, flavonoids, and various phenolic compounds, which together give it well documented antimicrobial, antioxidant, and anti-inflammatory effects. This study sets out to develop and characterize an alginate gelatin hydrogel loaded with Ocimum tenuiflorum leaves extract, aimed at treating skin and soft tissue infections. The hydrogel was prepared by ionic crosslinking using calcium chloride. Once developed, its physicochemical properties will be evaluated, including swelling behavior, surface pH, gel fraction, moisture content, biodegradation, and water uptake capacity. Structural characterization was performed using FTIR spectroscopy. To assess how well the hydrogel performs against infection causing organisms, its antimicrobial activity was tested against Staphylococcus aureus using the agar well diffusion method. Overall, this study hopes to shed light on how Ocimum tenuiflorum-loaded natural hydrogels could serve as a biocompatible, antimicrobial option for wound dressings in managing skin and soft tissue infections. This study investigated the feasibility of using Tulsi leaf extract as a plant-derived antimicrobial agent in an alginate gelatin hydrogel. The findings from the evaluation may contribute to further research on natural polymer based hydrogels and their potential pharmaceutical and biomedical applications

</details>

### [Inverse Design of Multi-Material Nanocarrier Architectures: A Multi-Criteria Distance-Based Framework](https://www.biorxiv.org/content/10.64898/2026.11.30.770202v1)
*Rahdar, A.; Fathi-karkan, S.; Amorim de Alencar, S.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.11.30.770202 v1 · relevance 0.04

- **In one sentence**: A distance-to-target (TOPSIS-like) framework that searches a curated set of 116 literature-derived paclitaxel nanocarrier formulations for the categorical architecture closest to a desired performance vector, with sensitivity analysis and a small validation set.
- **In plain words**: Drug-delivery researchers often design tiny carriers that hold a cancer drug by trying many material combinations one at a time, which is slow and costly. This paper flips that approach: you state the performance you want, and a simple scoring method picks the closest existing combination from a database of 116 published formulations. The authors report that the best-matching design was a human serum albumin core with a hyaluronic acid shell, and that it scored well on encapsulation, cell safety and a surrogate selectivity measure in a small check set.
- **Why it matters**: It offers a transparent, reproducible way to rank candidate designs against stated goals, which may help screening in drug development. However, the search only chooses among formulations already in the dataset, the validation rests on 11 formulations and a surrogate index, and the text does not show results against real experiments, so its practical value is still unclear.
- **Background needed**: - Nanocarrier: a tiny particle that carries a drug to target cells.
- Paclitaxel (PTX): a chemotherapy drug that is hard to dissolve, so it needs a carrier.
- Encapsulation efficiency: the share of drug successfully loaded into the carrier.
- Zeta potential: a measure of surface electric charge, which affects how particles stay dispersed.
- Cell viability and IC50: how many cells survive, and the drug concentration that kills half of them; a selectivity index compares harm to normal versus cancer cells.
- TOPSIS-type methods: decision tools that rank options by their distance from an ideal point.
- Normalized Euclidean distance: a way of measuring how far apart options are after putting different units on a common scale.
- Sensitivity analysis: checking how much the chosen answer changes when inputs or weights change. · level: intermediate

<details><summary>Original abstract</summary>

Conventional design of paclitaxel (PTX) nanocarriers relies on iterative empirical screening of an expansive combinatorial space encompassing carrier materials, surface coatings, targeting ligands, and stimuli-responsive mechanisms. This trial-and-error paradigm is resource-intensive and rarely converges on globally optimal multi-material configurations. Here, a data-driven inverse design framework is introduced that reverses the conventional design logic: rather than iteratively testing candidate formulations, the method begins with a desired performance vector and identifies, within a curated dataset, the multi-material architecture closest to it. The formulation is posed as a multi-criteria decision problem and solved by a normalized distance criterion, in the same family as distance-to-ideal-point methods such as TOPSIS, applied here to a discrete, categorically encoded design space. A dataset of 116 unique PTX-loaded nanocarrier formulations, extracted from peer-reviewed literature (2021-2025), was compiled and encoded using a five-phase topology scheme T = (Core, Shell, Targeting, Stimulus, Payload). Each formulation was described by a performance vector P comprising encapsulation efficiency (EE), normal cell viability (NCV), zeta potential, pH-triggered release ratio, and active targeting status. A normalized Euclidean distance between the performance vector of each formulation and a target vector P* was computed, and the architecture minimizing this distance was taken as the inverse solution. A sensitivity analysis quantified how the selected architecture responds to changes in the target vector and in criterion weights. The optimal topology identified was: HSA core, hyaluronic acid (HA) shell, CD44-mediated active targeting, pH-sensitive release, and free PTX payload (HSA-ICG-PTX@HA), achieving EE of 98%, NCV greater than 93%, and zeta potential of -10.3 mV. Validation on 11 unseen formulations demonstrated a surrogate selectivity index (SI = IC50_normal / IC50_cancer) of 11.8, representing a 3.8-fold improvement over the median validation SI of 3.1. The framework reformulates nanocarrier selection as a transparent, reproducible multi-criteria decision problem over a discrete architectural space, and is applicable to any design domain in which candidate configurations are categorically encoded and characterized by a common set of performance criteria.

</details>

## Computational and systems biology

### [SCapyNetworks: a web server for single-cell transcriptomics data analysis pipeline for inferring gene regulatory networks](https://www.biorxiv.org/content/10.64898/2026.11.30.768344v1)
*Basu, S.; Das, T.; Tiwari, S. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.11.30.768344 v1 · relevance 0.27

- **In one sentence**: SCapyNetworks is a web-based and standalone pipeline that chains single-cell RNA-seq preprocessing, differential gene expression analysis, and gene regulatory network inference into one accessible tool.
- **In plain words**: Single-cell experiments measure which genes are switched on in each individual cell, producing large, messy datasets. This paper describes SCapyNetworks, a tool that bundles the main steps of analysing such data, from cleaning it up to estimating which genes control which others, into one platform that is meant to be usable without heavy programming skills. The authors present its features, how it is built, and one representative use case.
- **Why it matters**: Many single-cell tools cover only part of the workflow and assume computing expertise, so an integrated, easier-to-use pipeline could help biology labs that lack bioinformatics staff. The provided text does not report benchmarks against other tools or validation of the inferred networks, so its practical impact is not yet established from this description alone.
- **Background needed**: - Gene expression: how strongly each gene is active, often measured as RNA levels.
- Single-cell RNA-seq (scRNA-seq): a method that measures gene activity separately in thousands of individual cells, revealing different cell types and states.
- Preprocessing: cleaning and normalising raw measurements before analysis.
- Differential gene expression: finding genes whose activity differs between groups of cells.
- Gene regulatory network (GRN): a map of which genes influence the activity of other genes, inferred statistically from expression data.
- Web server: a tool run in a browser, so users need not install software or write code. · level: intermediate

<details><summary>Original abstract</summary>

Analysis of single-cell transcriptomics data (scRNA-seq) provides insight into cellular het-erogeneity and cell type-specific variation in gene expression patterns. However, inference of the un-derlying gene regulatory network is often less investigated. Also, existing tools for single-cell data analysis often require significant computational expertise and cover only limited parts of the analytical pipeline. Here we present SCapyNetworks, a web-based platform and standalone tool that integrates single-cell RNA-seq (scRNA-seq) data analysis steps, from preprocessing and differential gene ex-pression analysis to gene regulatory network (GRN) inference. Designed to be intuitive and easily accessible, our tool simplifies the analysis of diverse single-cell datasets. The key features of our tool, its implementation, and a demonstration of its utility through a representative use case are presented here.

</details>

### [RNA profile selection and reuse in pseudo-multiome construction influence downstream gene regulatory network inference](https://www.biorxiv.org/content/10.64898/2026.11.24.768982v1)
*Zheng, C.; Zhai, T.; Wang, Z. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.11.24.768982 v1 · relevance 0.15

- **In one sentence**: This paper shows that how single-cell RNA and chromatin accessibility profiles are paired computationally, and how often RNA profiles are reused, can substantially change the gene regulatory networks inferred by SCENIC+ in a pediatric AML cohort and in benchmark datasets.
- **In plain words**: Researchers often measure gene activity (RNA) and DNA accessibility (ATAC) in different cells and then computationally match them up before building maps of which regulators control which genes. This study tests how sensitive those maps are to the matching method and to reusing the same RNA profile for several cells. The authors report that different pairing methods gave quite different networks, and that better cell-matching accuracy did not guarantee better networks.
- **Why it matters**: Many multimodal studies rely on such computationally paired data, so the finding that input construction can change results matters for how such networks are interpreted. The paper also reports a set of candidate relapse-associated regulators in a leukemia cohort, but the text does not establish their biological or clinical significance.
- **Background needed**: - Single-cell RNA sequencing measures which genes are active in each cell.
- Chromatin accessibility (scATAC-seq) measures which stretches of DNA are open, a proxy for regulatory activity such as enhancers.
- Gene regulatory network (GRN): a map of which regulators (e.g., transcription factors) influence which target genes.
- SCENIC+: a tool that infers enhancer-linked regulatory networks from paired RNA and ATAC data.
- eRegulon: a regulator together with its linked enhancers and target genes, as defined by SCENIC+.
- Pseudo-multiome: a dataset built by computationally pairing RNA and ATAC profiles that were measured separately.
- Reuse: assigning the same RNA profile to multiple ATAC cells, which can distort downstream results.
- Jaccard index: an overlap score between two sets (here, target gene sets), from 0 (none shared) to 1 (identical).
- AML: acute myeloid leukemia, a blood cancer; diagnosis and relapse are the time points compared. · level: research-level

<details><summary>Original abstract</summary>

Computational integration of separately measured single-cell RNA sequencing (scRNA-seq) and chromatin accessibility (scATAC-seq) enables enhancer-linked gene regulatory network (GRN) inference, but the effects of RNA-ATAC partner selection and repeated RNA profile assignments on downstream networks remain incompletely characterized. In this study, we applied two previously published pairing constructions to a longitudinal pediatric acute myeloid leukemia cohort as inputs to SCENIC+ and found that they produced substantially divergent inferred networks: shared eRegulons exhibited median cell-type activity correlations of 0.72 to 0.81, whereas median target-gene Jaccard indices ranged from 0.07 to 0.10 across diagnosis and relapse samples. To separately quantify the effects of RNA partner selection and RNA reuse on the downstream network, we benchmarked pairing constructions against native-pairing SCENIC+ networks in peripheral blood and bone marrow datasets, with reuse multiplicities matched in the bone marrow comparison. In the bone marrow benchmark, inference-based pairing recovered more native RNA-ATAC partners than random pairing (982 versus 209 of 69,249 cells at reuse 2.008) but showed lower agreement across all seven network metrics. Across increasing reuse levels, the relative advantage of inference-based pairing reversed, accompanied by lower retention of within-cell-type AUCell variance than reuse-matched random pairing (94.9% versus 99.9% at reuse 2.008). A low-reuse random pairing approach was subsequently applied to the longitudinal leukemia cohort, substantially altering the inferred networks and yielding 55 candidate relapse-associated eRegulons, whose expression-score changes showed directional agreement in 59 paired adult AML patients. Our study demonstrates that cell-matching accuracy and cell-type activity correlation do not necessarily predict downstream GRN agreement, highlighting the importance of evaluating RNA reuse and input-construction sensitivity in multimodal regulatory inference.

</details>

## Neuroscience

### [Engram neurons retain a causal role in memory retrieval for up to one year](https://www.biorxiv.org/content/10.64898/2026.11.27.769755v1)
*Rashid, A. J.; Golbabaei, A.; Josselyn, S. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.27.769755 v1 · relevance 0.09

- **In one sentence**: Activity-tagged fear-learning neurons (engram cells) in the amygdala and hippocampus are shown, using optogenetic inhibition and activation, to remain causally involved in fear memory expression for up to one year after learning.
- **In plain words**: This study asks whether the specific brain cells that were active when an animal learned to fear something still matter for that memory much later. The researchers tagged the cells active during fear learning, then used light-based switches to turn them off or on at different delays afterward. They report that these cells still played a causal role in recalling the fear for up to a year, even though the wider brain circuits behind the memory changed over that time.
- **Why it matters**: It bears on a long-standing question of whether memories stay in fixed cell groups or drift to new ones over time, which matters for understanding how lasting memories are stored. The text is a short summary only, so the details of the experiments and how far the findings generalize beyond this setup cannot be judged from it.
- **Background needed**: - Engram cells: a small group of neurons that becomes active during a learning experience and is thought to hold that memory.
- Activity-dependent tagging: a method that marks neurons that were active at a specific moment so they can be studied later.
- Optogenetics: using light to switch specific neurons on or off in living animals, to test whether they are needed for a behavior.
- Amygdala and hippocampus: brain regions involved in emotional memory and in forming and recalling episodes, respectively.
- Fear memory: in animal studies, usually measured by how much an animal freezes when reminded of a shock paired with a cue.
- Memory consolidation/drift: the idea that memories change in their neural basis over days to months. · level: research-level

<details><summary>Original abstract</summary>

Neural representations change over time, raising questions about how memories persist. Using activity-dependent tagging, we labeled neurons recruited during fear learning and examined their contribution to memory across extended retention intervals. Optogenetic inhibition and activation revealed that amygdala and hippocampal engram neurons retain a causal role in memory expression for up to one year, even as the neural circuits supporting memory evolve over time.

</details>

### [Directional motor encoding captured in human micro-ECoG enables brain-computer interface cursor control](https://www.biorxiv.org/content/10.64898/2026.11.13.766241v1)
*Lehner, K. R.; Greene, R. J.; Luo, S. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.13.766241 v1 · relevance 0.08

- **In one sentence**: A high-density thin-film micro-electrocorticography (micro-ECoG) array on human hand motor cortex is reported to carry direction-specific population signals that support real-time two-dimensional cursor control, and the authors argue that directional information is encoded jointly in the timing and spatial pattern of activity across electrodes.
- **In plain words**: Brain-computer interfaces read brain signals and turn them into commands, such as moving a cursor. This paper reports that a thin sheet of tiny electrodes resting on the surface of the brain, without going into it, captured which direction a person intended to move their hand. The authors say this let people steer a cursor in two dimensions after only a few minutes of practice, which challenges the earlier belief that surface recordings only reflect how fast a movement is, not where it goes.
- **Why it matters**: Surface recordings are less invasive than electrodes placed inside brain tissue, so showing they carry directional information could matter for long-term clinical implants for people with paralysis. The text does not give performance figures or comparisons, so the size of the advance is hard to judge from this summary alone.
- **Background needed**: - Brain-computer interface (BCI): a system that decodes brain activity into control signals for a computer or device.
- Electrocorticography (ECoG): recording electrical activity from electrodes placed on the brain's outer surface, under the skull but not inside the tissue.
- Micro-ECoG: ECoG with much smaller, more closely spaced electrodes, giving finer spatial detail.
- Motor cortex: the brain region that plans and controls movement; the hand area is mapped within it.
- Field potentials: summed electrical signals from many neurons, which are coarser than single-neuron spikes.
- Population dynamics: the way activity across many neurons or electrodes changes over time as a group.
- Dimensionality reduction: a statistical method that condenses many correlated signals into a few main patterns.
- Permutation analysis: a test that shuffles data to check whether an observed effect exceeds chance.
- Closed-loop control: the user sees the result of their brain activity in real time and adjusts it. · level: research-level

<details><summary>Original abstract</summary>

Brain-computer interfaces translate neural activity into control signals, restoring autonomy for people with paralysis. Electrocorticography, in which thin electrodes rest on the cortical surface without penetrating the brain, offers a promising path to long-term neural interfaces, yet prior surface recordings have not achieved continuous, intuitive directional cursor control. Prior approaches required indirect decoding strategies and achieved only modest performance, leading to a prevailing view that surface field potentials encode only movement speed, but not direction. Here we show that a high-density thin-film micro-electrocorticography array captures direction-specific population dynamics in human hand motor cortex that support real-time closed-loop two-dimensional cursor control after minutes of training. Moreover, dimensionality reduction and permutation analyses show that directional encoding depends jointly on the temporal evolution and spatial coordination of distributed population activity. These findings overturn the view that surface recordings lack directional content and extend dynamical-systems models of motor control, previously restricted to intracortical recordings, to mesoscopic population responses at the cortical surface, establishing a platform for the study of human motor computation and the development of clinical neural interfaces.

</details>

## Genetics and genomics

### [exploreSE: interactive exploration of RNA-Seq data in the context of human genetic evidence](https://www.biorxiv.org/content/10.64898/2026.11.25.769159v1)
*Spitzer, J.; Krause, C.; Maniezki, L. M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.11.25.769159 v1 · relevance 0.12

- **In one sentence**: exploreSE is an R package and Shiny web app that lets bench and clinical scientists interactively explore RNA-seq results, including dimensionality reduction, differential expression comparisons, and links to human genetic evidence from GWAS, rare-variant burden tests and monogenic disease genes.
- **In plain words**: Labs that measure which genes are switched on or off in samples (a method called RNA-seq) generate large tables of results that are hard for non-specialists to interpret. This paper describes exploreSE, a software tool that lets biologists and clinicians look at those results through interactive plots, without needing much programming. It also connects the results to known human genetic findings about disease.
- **Why it matters**: Interpreting gene-activity data is a bottleneck between data analysis and lab or clinical follow-up, so a tool aimed at that step may be useful. The text describes the tool's features but gives no evidence of how well it works in practice, so its real value is uncertain.
- **Background needed**: - RNA-seq: a method that measures how active each gene is in a sample.
- Differential expression: finding genes whose activity differs between groups, such as diseased versus healthy samples.
- Dimensionality reduction: squashing many measurements into a few plottable dimensions so samples can be compared visually.
- GWAS (genome-wide association studies): statistical scans that link common genetic variants to traits or diseases.
- Rare-variant burden analysis: checks whether people with a disease carry more rare, damaging genetic changes in a given gene.
- Monogenic disease: a disease caused by a change in a single gene.
- R and Shiny: a programming language for statistics and a framework for building interactive web apps in it. · level: intermediate

<details><summary>Original abstract</summary>

RNA-seq is a central technique for basic and translational biomedical research. While processing and initial analysis are often performed by technology platforms or more specialised analysts, the interpretation and downstream tasks require wet-lab or clinician scientists. We present exploreSE, an R package and Shiny app that helps these scientists make choices about central research questions, results interpretation and follow-up experiments, once a data analyst made the prior statistical choices. Scientists with minimal computational training can explore their data's description, both through dimensionality reduction and expression plotting, investigate and interpret differential expression analysis results, compare effects across results, and integrate their findings in the context of human genetic evidence, i.e. genes implicated by genome-wide association studies, rare-variant burden analyses and monogenic forms of disease.

</details>

### [Memory genes respond strongly to genetic perturbations and have CpG-depleted promoters](https://www.biorxiv.org/content/10.64898/2026.11.28.769752v1)
*Buschel, I.; Nahrstedt, V.; Kuznets-Speck, B. et al.* · `genomics` · bioRxiv doi:10.64898/2026.11.28.769752 v1 · relevance 0.11

- **In one sentence**: Four statistical methods agree on a shared set of "memory genes" whose expression stays persistent across cell divisions; these genes have slow mRNA turnover and CpG-depleted promoters and respond more strongly to CRISPR perturbation than expression-matched controls, with a single relaxation rate proposed to explain both stability and responsiveness.
- **In plain words**: Genetically identical cells grown in the same conditions still differ in how active their genes are, and for some genes those differences are passed on to daughter cells. This paper asks which genes show this kind of inherited "memory" and what sets them apart. The authors report that several detection methods point to the same genes, that these genes tend to have longer-lasting messenger RNA, and that they react more strongly when other genes are switched off in large CRISPR screens.
- **Why it matters**: The text suggests a link between how long a gene's expression lasts and how much it responds to disruption, which could help predict which genes are sensitive to perturbation. The scope is large (21 screens, about 78,000 perturbations), but I cannot judge from the abstract alone how strong or general the effect is, and the proposed model's details are not given here.
- **Background needed**: - Gene expression: how strongly a gene is turned on, measured here by the amount of its messenger RNA (mRNA).
- Cell memory: when a gene's activity level is inherited by daughter cells after division, rather than reset.
- mRNA half-life: how long a typical mRNA molecule lasts before it is broken down; longer means slower turnover.
- Bursts: gene activity often switches on and off in short pulses; burst frequency and size are compared here.
- CpG-depleted promoters: the control region before a gene (the promoter) has few CG letter pairs, a DNA feature linked to regulation.
- CRISPR screens: experiments that knock out or disrupt many genes one at a time and measure how the rest of the cell's genes respond.
- Expression-matched controls: comparison genes chosen to have similar activity levels, so differences are not just due to how active the gene is. · level: research-level

<details><summary>Original abstract</summary>

Genetically identical cells in the same environment differ in gene expression. For some genes, differences persist across cell divisions. Available methods identify such memory genes using different statistics and have never been compared on the same cells. What distinguishes memory genes, and how they act within a regulatory network, is unknown. Here we show that four methods converge on a common set of memory genes, which are characterized by slow turnover, with longer mRNA half-lives and CpG-depleted promoters, but not by more frequent or longer bursts. Across 21 CRISPR screens covering 78,210 perturbations and 22 million cells, these genes responded more strongly to perturbation than expression-matched controls, while perturbing them produced no larger response than perturbing any other gene. A theoretical model, validated empirically across datasets, traces their stability and responsiveness to a single relaxation rate. Expression memory therefore has a hitherto unappreciated function: predicting how strongly a gene responds to perturbation.

</details>

## Cell and molecular biology

### [Rivenprost, a Selective EP4 Receptor Agonist, Promotes Osteogenic Differentiation of Human Dental Pulp Stem Cells: Influence of a Collagen Membrane](https://www.biorxiv.org/content/10.64898/2026.11.29.770047v1)
*Bastidas-Gomez, M.-C.; Bendahan, Z. C.; Escobar, L. M. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.11.29.770047 v1 · relevance 0.11

- **In one sentence**: In vitro study testing whether the selective EP4 receptor agonist Rivenprost (ONO-4819) drives osteoblastic differentiation of human dental pulp stem cells in monolayer and on a porcine pericardium collagen membrane, compared with PGE2 and an osteoinduction medium control.
- **In plain words**: This lab study asks whether a drug that selectively switches on one receptor (EP4) can push stem cells from human baby or adult tooth pulp to become bone-forming cells. The researchers grew these cells alone and on a collagen sheet, then compared a new drug, Rivenprost, with the body's natural signal PGE2. Rivenprost pushed the cells further toward bone-making than PGE2 in the tests reported, though the results come from cell cultures only.
- **Why it matters**: Bone regeneration in dentistry depends on getting stem cells to build bone, and a more selective signal could in principle reduce unwanted effects of broader prostaglandin signalling. The text only reports cell-culture results, so any link to clinical use in people is unproven and would need animal and human studies.
- **Background needed**: - Stem cells can be coaxed into becoming specific cell types, such as bone-forming osteoblasts.
- Prostaglandin E2 (PGE2) is a natural signalling molecule; its receptors (EP1 to EP4) trigger different responses. EP4 activation is reported to be bone-building.
- Rivenprost is a drug that acts selectively on EP4.
- Markers used: RUNX2, osterix and osteocalcin are genes that control bone-cell development; alkaline phosphatase (ALP) is an early bone enzyme; alizarin red and von Kossa stain calcium deposits (mineralization).
- Monolayer means cells growing flat in a single layer in a dish.
- CC50 is the concentration that kills half of the cells in a test.
- The study used concentrations of 1 µM and 1 nM and measured results on days 3 and 7. · level: intermediate

<details><summary>Original abstract</summary>

Introduction: Selective activation of the prostaglandin E2 (PGE2) receptor EP4 is anabolic in bone, but its effect on human dental pulp stem cells (hDPSCs) is unknown. Objective: To evaluate the effect of the EP4 agonist Rivenprost (ONO-4819) on the proliferation and osteoblastic differentiation of hDPSCs cultured in monolayer and on a collagen membrane, compared with PGE2. Methodology: hDPSCs were isolated from premolars and characterized by flow cytometry, and the 50% cytotoxic concentration (CC50) of each compound was determined. Cells were treated with Rivenprost or PGE2 (1 M and 1 nM) for 3 and 7 days in monolayer and on a porcine pericardium collagen membrane; osteoinduction medium (OIM) was the positive control. Proliferation, alkaline phosphatase (ALP) activity, mineralization (alizarin red, von Kossa), gene expression of RUNX2, osteocalcin (OCN), osterix (OSX), osteopontin and type I collagen (RT-qPCR), RUNX2, OCN, OSX and IBSP protein (immunofluorescence, Western blot) and cell morphology on the membrane (scanning electron microscopy, SEM) were evaluated. Results: The CC50 was 1.6 mM for PGE2 and 25 M for Rivenprost. In monolayer, both compounds transiently increased cell number on day 3. Rivenprost increased ALP activity on day 3, and all treatments increased alizarin red staining. On day 7 in monolayer, Rivenprost increased RUNX2 more than 150-fold and OCN about 200-fold, exceeding PGE2 and OIM, whereas OSX responded mainly to OIM. RUNX2 protein was more intense with Rivenprost. On SEM, Rivenprost-treated cells showed long dendrite-like filopodia, and cells treated with 1 nM PGE2 showed bleb-like surface protrusions. Conclusions: Rivenprost induced osteoblastic differentiation of hDPSCs more strongly than PGE2, increasing ALP activity and RUNX2 and OCN expression at concentrations as low as 1 nM, with comparable mineralization. The collagen membrane supported cell adhesion, where Rivenprost 1 nM produced the highest ALP activity and type I collagen expression.

</details>

### [Ubiquitination of non-muscle myosins restricts pre-ciliary vesicle transport to determine cilium size](https://www.biorxiv.org/content/10.64898/2026.11.30.770122v1)
*Mukhopadhyay, U.; Ebnicher, G.; Aufdermauer, J. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.11.30.770122 v1 · relevance 0.11

- **In one sentence**: UBE4B-mediated ubiquitination and turnover of non-muscle myosins MYH9/10 limits delivery of pre-ciliary vesicles to the ciliary base, thereby setting primary cilium length in cells and zebrafish.
- **In plain words**: Cells build small hair-like antennae called cilia, and each one must stop growing at the right length. This paper reports that an enzyme, UBE4B, tags a motor protein (MYH9/10) so it is broken down, which limits how many transport bubbles (vesicles) reach the base of the cilium. When UBE4B is lost, more vesicles pile up there and cilia grow two to three times longer than normal; in zebrafish, the same loss lengthens cilia across several tissues and causes left-right patterning defects.
- **Why it matters**: It suggests a specific control point for how cells cap the size of an organelle by restricting the supply of building material, rather than only by controlling assembly. Because the zebrafish results link the pathway to developmental abnormalities, it may bear on ciliopathies, though the text does not establish a direct human disease link.
- **Background needed**: - Primary cilia: single, non-motile signaling antennae on most cells; their length matters for signaling.
- Pre-ciliary vesicles: small membrane bubbles carried to the cilium base, where they are assembled into the cilium.
- Myosins: motor proteins that move cargo along the cell's internal scaffolding; MYH9/10 are non-muscle members.
- Ubiquitination: attaching a small protein tag (ubiquitin) that often marks a protein for degradation; UBE4B is an enzyme that does this.
- Degron: a engineered tag that allows rapid, acute depletion of a protein, used to separate direct from indirect effects.
- Ciliopathies: human disorders caused by defective cilia, often with left-right and developmental problems.
- Zebrafish: a small vertebrate model used to test cilia function in whole embryos. · level: research-level

<details><summary>Original abstract</summary>

Organelle growth and size are precisely controlled by coordinated delivery and assembly of cellular cargo, yet how cells restrict cargo supply to prevent excessive organelle growth remains poorly understood. Here, we use primary cilia, dynamic signaling organelles, whose assembly and growth depend on the delivery of pre-ciliary vesicles, as a model for addressing this question. We identify ubiquitin-dependent regulation of non-muscle myosins, MYH9/10, as a conserved mechanism that actively controls pre-ciliary vesicle delivery to determine cilium size. UBE4B mediated ubiquitination and turnover of MYH9/10 limits pre-ciliary vesicle transport to the ciliary base, thereby preventing excessive ciliary growth. Loss or acute degron mediated depletion of UBE4B nearly doubles the pre-ciliary vesicle accumulation at the ciliary base and produces cilia that are two- to threefold longer than normal. Depletion of MYH9/10 rescues the excessive ciliary growth caused by UBE4B loss, establishing UBE4B-MYH9/10 pathway as a critical regulator of cilium size. Overexpression of wild type, but not catalytically-inactive, UBE4B abolishes ciliogenesis. In zebrafish, ube4b-deficiency causes elongation of primary and motile cilia across multiple tissues, including nodal cilia, accompanied by ciliopathy-associated developmental abnormalities such as left-right patterning defects. Together, our findings identify ubiquitin dependent regulation of trafficking motors as a conserved mechanism to actively regulate organelle size and development.

</details>

## Immunology and microbiology

### [Multi-Platform Vaccine Comparison Establishes CPS-CRM197 as a Benchmark Protective Antigen for Inhalational Melioidosis](https://www.biorxiv.org/content/10.64898/2026.11.30.770262v1)
*Lasrado, N.; Biryukov, S. S.; Davies, M. L. et al.* · `immunology` · bioRxiv doi:10.64898/2026.11.30.770262 v1 · relevance 0.12

- **In one sentence**: In a mouse aerosol challenge model of Burkholderia pseudomallei, a CPS-CRM197 glycoconjugate outperformed Hcp1-based regimens across six vaccine platforms, and adding Hcp1 did not improve CPS-CRM197-mediated protection.
- **In plain words**: Melioidosis is a serious infection caused by a soil and water bacterium, and no approved vaccine exists yet. The researchers tested a sugar-coat antigen (CPS-CRM197) and a bacterial protein (Hcp1), delivered through several vaccine technologies, in mice exposed to the bacterium through the lungs. The sugar-coat vaccine gave better survival and lower early bacterial levels, while Hcp1 alone did not prevent death.
- **Why it matters**: It suggests that future melioidosis vaccines should be compared against the sugar-coat antigen alone before claiming any added benefit from another antigen. The results are from mice and a single bacterial strain, so how they translate to people is not established by this text.
- **Background needed**: - Melioidosis: an infection caused by Burkholderia pseudomallei, found mainly in tropical regions, that can be severe or fatal.
- Biodefense concern: the bacterium is treated as a possible bioweapon threat, which is one reason vaccines are sought.
- Antigen: a molecule that the immune system learns to recognize, which vaccines use to trigger protection.
- Capsular polysaccharide (CPS): a sugar coating on the bacterium; CRM197 is a carrier protein attached to it to make the immune response stronger.
- Hcp1: a protein the bacterium secretes, studied as a possible vaccine target.
- Vaccine platforms: different ways of delivering an antigen, such as purified protein, DNA, mRNA, self-amplifying RNA, outer membrane vesicles, or a viral vector (RhAd52).
- Aerosol challenge: exposing animals to infectious droplets in the air, mimicking inhaled infection.
- Correlates of protection: measurable immune markers that track with who is protected. · level: research-level

<details><summary>Original abstract</summary>

Burkholderia pseudomallei, a gram-negative bacterium that causes melioidosis, remains a major public health and biodefense concern, and no licensed vaccine is currently available. Previous studies have identified a capsular polysaccharide CPS-CRM197 glycoconjugate and hemolysin co-regulated protein 1 (Hcp1) as among the most advanced protective antigens for melioidosis vaccine development, yet the relative contribution of Hcp1 to protection across vaccine platforms remains incompletely defined. Here, we compared Hcp1 delivered as a recombinant protein, or by DNA, mRNA, self-amplifying RNA (saRNA), as an outer membrane vesicle-associated antigen, or using rhesus adenovirus (RhAd)52 vector, either alone or in combination with CPS-CRM197, in a mouse aerosol challenge model using B. pseudomallei K96243. CPS-CRM197-containing regimens induced robust CPS-specific serum IgG responses and were associated with improved survival and reduced acute bacterial burden compared with Hcp1-only regimens. Hcp1 immunogenicity was platform-dependent, with measurable Hcp1-specific humoral and cellular responses in selected protein-, saRNA-, and RhAd52-based regimens. However, Hcp1-only vaccination did not provide protection against mortality, and addition of Hcp1 did not improve CPS-CRM197-mediated protection in the regimens tested. Correlates of protection analyses showed that CPS-specific IgG consistently correlated with reduced bacterial burden whereas Hcp1-specific IgG or T cell responses did not. These data support CPS-CRM197 as the dominant protective antigen in this platform-comparison study and suggest that next-generation melioidosis vaccines should be benchmarked against CPS-CRM197 alone to identify adjunct antigens and formulations that provide reproducible added protection.

</details>

### [Age-associated remodelling of peripheral immune cell states and circulating inflammatory proteins in childhood.](https://www.biorxiv.org/content/10.64898/2026.11.29.770087v1)
*Du, M. R. M.; Gubbels, L.; Davies, K. et al.* · `immunology` · bioRxiv doi:10.64898/2026.11.29.770087 v1 · relevance 0.10

- **In one sentence**: Single-cell transcriptomic profiling of blood immune cells from 60 children aged 1–16, combined with plasma proteomics, maps how interferon, proliferation, IL-2/STAT5 and tissue-remodelling signatures shift with age across childhood.
- **In plain words**: Children's immune systems change a lot as they grow, but the healthy paediatric picture is not well mapped. The researchers took blood samples from 60 children aged 1 to 16, measured gene activity in individual immune cells, and measured proteins circulating in the plasma (the liquid part of blood). They report that with age, many immune cells show weaker interferon-response activity, along with shifts in cell division and cytokine signalling, and that certain blood proteins linked to interferon, cell proliferation and tissue remodelling decline.
- **Why it matters**: Mapping what a typical child's immune system looks like at each age gives a baseline that could help interpret immune responses in childhood illness or vaccination. The text does not test any clinical application, so its relevance to disease is a possibility rather than a demonstrated link.
- **Background needed**: - Peripheral blood mononuclear cells (PBMCs): immune cells taken from a blood sample, including B cells, T cells, natural killer (NK) cells and monocytes.
- Single-cell transcriptomics: measuring which genes each individual cell is actively using, to sort cells into states and types.
- Plasma proteomics: measuring the proteins dissolved in blood plasma.
- Interferons: signalling proteins the immune system releases during viral infection and other alarms; the paper tracks "interferon response signatures", meaning sets of genes switched on by these signals.
- IL-2/STAT5: a cytokine (immune messenger) signalling pathway that drives T and B cell activity.
- Cell cycle/proliferation: signs that cells are dividing.
- Matrix metalloproteinases (MMP10, MMP12, MMP13): enzymes that break down and reshape extracellular matrix, the scaffolding between cells.
- The study is observational and correlational; age associations do not establish causes. · level: research-level

<details><summary>Original abstract</summary>

Children differ from adults in their susceptibility to disease and their immune responses, yet age-associated changes in the healthy paediatric immune system remain incompletely characterised. Here, we used single cell transcriptomic profiling of peripheral blood mononuclear cells from 60 children aged 1-16 years and plasma proteomics to define how cellular and systemic immune states change across childhood. We found that age was associated with widespread transcriptional remodelling across immune populations, including downregulation of type I and type II interferon response signatures across multiple B cell, monocyte and T cell populations. In contrast, IL-2 STAT5 associated transcriptional programmes increased with age in B and conventional T cell populations, while cell cycle and proliferation associated signatures decreased in natural killer cells and effector T cell populations. These changes were accompanied by increasing memory T cell proportions and age-associated reductions in circulating proteins linked to interferon responses (CXCL9, LAMP3, CSF2RB, ITGB7, CD86) and cellular proliferation (TK1 and TYMS). Age was also associated with broader remodelling of cellular regulatory programmes, including post transcriptional regulation, metabolic processes and immune tissue interactions, alongside circulating protein changes associated with extracellular matrix regulation (MMP10, MMP12, MMP13). Together, these findings characterise childhood immune maturation as coordinated changes in immune cell composition and functional state, marked by a declining interferon-response signature, shifts in proliferative and cytokine signalling activity, and broader remodelling of immune-tissue regulatory programmes.

</details>

## Cancer biology

### [Astrocyte-mediated immune shielding protects melanoma brain metastases from microglia/macrophage induced Interferon stress and metabolic collapse](https://www.biorxiv.org/content/10.64898/2026.11.22.767511v1)
*Herrero, A.; Chen, Y.; Soria, F. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.22.767511 v1 · relevance 0.07

- **In one sentence**: In a transgenic mouse model of intracranial melanoma, selective depletion of tumor-reactive proliferating astrocytes (TARA) reduced tumor growth, shifted the brain microenvironment toward inflammatory microglia/macrophages, and induced interferon and p53 stress responses in cancer cells, as reported in a preprint.</one_liner>
<parameter name="plain">Melanoma that spreads to the brain grows poorly treated, partly because nearby support cells called astrocytes appear to help it grow. This preprint tested what happens when a specific group of proliferating astrocytes is removed in mice with brain melanoma. The authors report that tumors shrank substantially (34-fold at late stages, per the text), immune cells called microglia and macrophages moved in, and the surviving cancer cells showed stress signals and slowed growth.
- **Why it matters**: It suggests that the support cells around a brain tumor, not only the cancer cells themselves, could be a target for treatment and that they may shape whether the immune system can attack the tumor. Because this is an unreviewed preprint in mice, and the text gives only the abstract, how well these findings carry over to people is unclear.
- **Background needed**: - Melanoma is a skin cancer; when it spreads to the brain, prognosis is poor.
- The tumor microenvironment is the surrounding tissue and cells (support cells, immune cells, blood vessels) that a tumor interacts with.
- Astrocytes are star-shaped support cells of the brain; here, a proliferating subset was studied.
- Microglia and macrophages are immune cells of the brain and body that can clear or, in some cases, support tumors.
- Interferon is a signaling protein that alerts and activates immune responses; p53 is a protein that halts cell division under stress.
- Transgenic mouse model: mice genetically engineered so a chosen cell type can be switched off.
- Spatial transcriptomics measures gene activity while keeping track of where cells sit in tissue.
- The text is only an abstract, so methods, sample sizes and statistics are not available for checking. · level: research-level

<details><summary>Original abstract</summary>

Brain metastasis severely limits melanoma prognosis driven by permissive brain tumor microenvironment (TME), wherein astrocytes actively favor progression. Yet the microenvironmental consequences of disrupting tumor-reactive proliferating astrocytes (TARA) remain uncharacterized. Using transgenic mouse model, we selectively eliminated TARA in intracranial melanoma. Immunohistochemistry and spatial transcriptomics uncovered that TARA are essential for early and late tumor growth; notably, TARA depletion reduced 34-fold late melanoma growth. This depletion triggered proinflammatory, antigen presenting microglial/macrophage infiltration leading to melanoma cell tumorostatic reaction. Mechanistically, TARA ablation abrogated melanoma cell cycle machinery, upregulated interferon response and p53 pathways, resulting in stress-mediated, cytostatic and hypertrophic phenotype. Spatial transcriptome identified TARA-melanoma interaction through Lgals1-Itgb1, Vim-Cd44, reduced following TARA depletion. Moreover, increased Mif-Cd74 and Apoe-Scarb1 signaling in surviving cancer cells suggests potential activation feedback loops as a last resort to evade immune clearance. Targeting TARA rewires the metastatic TME, unleashing antitumor immunity to suppress brain metastasis. Graphical abstract O_FIG O_LINKSMALLFIG WIDTH=200 HEIGHT=200 SRC="FIGDIR/small/767511v1_ufig1.gif" ALT="Figure 1"> View larger version (76K): org.highwire.dtl.DTLVardef@1b9a85corg.highwire.dtl.DTLVardef@1dc4464org.highwire.dtl.DTLVardef@e0857org.highwire.dtl.DTLVardef@145c554_HPS_FORMAT_FIGEXP M_FIG C_FIG

</details>

### [Therapy-driven clonal selection links genomic heterogeneity to transcriptional cell-state adaptation in small cell lung cancer.](https://www.biorxiv.org/content/10.64898/2026.11.26.769450v1)
*Kaiser, L. C.; Jaoui, W.; Müller, C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.26.769450 v1 · relevance 0.07

- **In one sentence**: Using 85 patient-derived xenograft models of small cell lung cancer, the authors track in vivo clonal evolution under platinum chemotherapy, linking genomic subclone selection (including TP73 alterations) to single-cell transcriptional shifts toward EMT-associated states.
- **In plain words**: Small cell lung cancer is an aggressive lung cancer that usually responds to chemotherapy at first but often comes back resistant. The researchers grew tumors from patients in mice and sampled them over time during treatment, tracking how the cancer cells' genetic makeup and activity changed. They found that chemotherapy tends to favor cell groups that were already present and also produces new genetic changes, and that the surviving cells shift their behavior toward a more mobile, mesenchymal-like state.
- **Why it matters**: Tumor samples from patients are scarce, so a model that lets researchers watch resistance develop over time could help explain why treatment fails. The text links genetic diversity to changes in how cells behave, but it is a study in models and the findings have not been shown to translate directly to patients here.
- **Background needed**: - Small cell lung cancer (SCLC): a fast-growing lung cancer; platinum drugs (such as cisplatin or carboplatin) are the standard first treatment.
- Patient-derived xenograft (PDX): a tumor taken from a patient and implanted into an immunodeficient mouse, so it can be studied and grown further.
- Clonal selection / subclones: a tumor is a mix of genetically distinct cell lineages; treatment can kill most and let resistant ones expand.
- Phylogeny: a family-tree reconstruction of how cell lineages are related, based on mutations.
- Single-cell transcriptomics: measuring which genes are active in each individual cell, to classify cell states.
- EMT (epithelial-mesenchymal transition): a cell-state change in which cells lose sticky epithelial traits and gain more mobile, mesenchymal ones; linked to drug resistance.
- TP73: a gene involved in DNA damage response that was repeatedly altered in the treated tumors.
- Optimal-transport modeling: a mathematical method for matching one set of cell populations to another over time. · level: research-level

<details><summary>Original abstract</summary>

Platinum-based chemotherapy is the standard first-line treatment for patients with small cell lung cancer (SCLC), yet the scarcity of tumor specimens limits our understanding of how genetic and transcriptional heterogeneity interact to shape therapeutic resistance. To reconstruct tumor evolution in vivo, we leveraged a clinically annotated cohort of 85 SCLC patient-derived xenotransplant (PDX) models, and longitudinally profiled 33 models spanning distinct chemotherapy responses using mutation-based phylogenies and single-cell transcriptomics. Chemotherapy-sensitive tumors underwent extensive genomic evolution following treatment, driven by the selection of pre-existing subclones and the emergence of de novo clones harboring platinum-associated DNA damage. Prolonged chemotherapy exposure repeatedly selected alterations in SCLC-relevant genes, including TP73 implicating these events in therapeutic resistance. Across models, genomic heterogeneity was linked to transcriptional diversification and adaptive changes in tumor cell states. Integrating single-cell analyses of evolutionary dynamics with optimal-transport modeling and experimental interrogation of cell-state dynamics during chemotherapy revealed convergent enrichment of epithelial-mesenchymal transition (EMT)-associated states across distinct models, linking the persistence of resistant clones with transcriptional adaptation. Together, these findings establish an experimental in vivo framework for modelling clinically relevant tumor evolution in SCLC and elucidate how therapy-driven clonal selection links genomic heterogeneity to transcriptional cell-state adaptation to shape SCLC chemotherapy resistance.

</details>

## Ecology and evolution

### [Assessing the effect of biogeography on the evolutionary conservatism of species interactions](https://www.biorxiv.org/content/10.64898/2026.11.30.770173v1)
*Ibos, Y.; Sagnard, A.; Perez-Lamarque, B.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.11.30.770173 v1 · relevance 0.20

- **In one sentence**: A permutation framework (implemented in the R package EVOLI) that tests whether shared geography, rather than conserved traits, can produce phylogenetic and cophylogenetic signal in species interaction networks.
- **In plain words**: Scientists often see that closely related species tend to interact with the same partners, and they usually credit this to shared traits passed down through evolution. This paper points out that species can only interact if they live in the same places, and related species often live in similar places, so geography alone could create the same pattern. The authors built a statistical test that reshuffles species only within the same geographic area, and used it to check which observed patterns survive this control.
- **Why it matters**: Many studies interpret patterns in host-microbe and plant-fungus networks as evidence of evolutionary tuning, so separating out geography could change how those claims are read. The text reports that one vertebrate gut microbiome pattern (phylosymbiosis) remains after the control, while a weak plant–mycorrhizal fungus pattern does not, though the broader implications are not established in the text.
- **Background needed**: - Phylogeny: a family tree showing how species are related through common ancestors.
- Phylogenetic signal: a tendency for close relatives to resemble each other in some trait or behaviour.
- Cophylogenetic signal: a tendency for the family trees of two interacting groups (e.g., hosts and their microbes) to mirror each other.
- Phylosymbiosis: a pattern where host microbial communities resemble each other in line with host relatedness.
- Biogeography: the study of where species live geographically and why.
- Permutation test: a method that compares observed patterns against many randomly reshuffled versions to judge whether the pattern is unlikely to be chance.
- Mycorrhizal fungi: fungi that form partnerships with plant roots. · level: research-level

<details><summary>Original abstract</summary>

Species interactions between two ecological guilds often exhibit phylogenetic structure, a pattern usually attributed to conserved traits. Yet, because species can only interact if they co-occur, and geographic distributions are themselves phylogenetically conserved, biogeography alone can generate (co)phylogenetic signals in interaction networks. This confounding effect is rarely tested. Here, we develop a permutation-based framework to assess the potential contribution of biogeography to phylogenetic structure in interaction networks, by shuffling species among phylogenetic tips only when they share the same biogeographic area. Simulations show that our framework distinguishes scenarios where biogeography contributes to (co)phylogenetic signal from those where it does not. In vertebrate gut microbiomes, phylosymbiosis persists after accounting for biogeography, whereas the weak cophylogenetic signal between plants and mycorrhizal fungi is no longer significant and could be partly attributed to biogeography. Implemented in the R-package EVOLI, our framework helps separate biogeographic constraints from other processes shaping species interactions.

</details>

### [Revisiting phylogenetic relationships of Pycnodontiformes (Actinopterygii): New insights from Bayesian inference](https://www.biorxiv.org/content/10.64898/2026.11.30.770182v1)
*Costa, V. P. G.; Rieger, H. L.; Aureliano, T. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.11.30.770182 v1 · relevance 0.10

- **In one sentence**: A Bayesian re-analysis of a 107-character morphological dataset for 42 pycnodontiform fishes, with unpartitioned and partitioned models, time-calibrated divergence estimates, and rate heterogeneity analysis.
- **In plain words**: This paper looks at the family tree of pycnodontiforms, an extinct group of ray-finned fishes that lived in seas, brackish water and rivers from the Late Triassic to the Eocene. The authors re-examined a large set of anatomical traits for 42 species and re-ran the family-tree analysis with a statistical method (Bayesian inference) that has rarely been used for this group before. They report that several groupings are well supported, while some relationships, including where the traditional tribe Pycnodontini belongs, change under the new approach.
- **Why it matters**: The relationships of this fish group have been disputed for a long time, so a fresh analysis that changes some placements matters for how we read its history. The text also suggests the group may have started near the Permian-Triassic boundary, earlier than its oldest known fossils, and that rates of anatomical change varied, though the link to environmental change is untested.
- **Background needed**: - Pycnodontiformes: an extinct order of ray-finned (actinopterygian) fishes with crushing teeth, known mostly from fossils.
- Phylogenetics: reconstructing evolutionary family trees from shared traits.
- Morphological character matrix: a table of anatomical features scored for each species; how each feature is coded strongly affects the result.
- Parsimony vs. Bayesian inference: parsimony picks the tree needing the fewest changes; Bayesian methods use probability models and report how confident each part of the tree is.
- Partitioned analysis: splitting traits into anatomical groups so each group can follow its own model.
- Divergence-time estimation: dating branch points on the tree, here using fossil ages, which is limited by how complete the fossil record is.
- Named groups mentioned: Mesturidae, Brembodontidae, Pycnodontidae (families), Nursallinae and Proscinetinae (subfamilies), Pycnodontini (tribe, traditionally recognized). · level: research-level

<details><summary>Original abstract</summary>

Pycnodontiformes were a widespread group of actinopterygians that inhabited marine, brackish, and freshwater environments from the upper Triassic to the Eocene. Despite their extensive evolutionary history, their phylogenetic relationships remain contentious, partly due to preservational limitations and uncertainties in morphological character coding. Additionally, most previous phylogenetic analyses have relied on parsimony-based approaches. Here, reassess a morphological dataset comprising 107 characters and 42 taxa, including revised characters of the hypochordal elements and principal caudal-fin rays, and carry out Bayesian phylogenetic analyses under unpartitioned and anatomically-partitioned schemes. We also estimate divergence times and evolutionary rates. Phylogenetic analysis recovered broadly congruent topologies, with strong support for Mesturidae, Brembodontidae, and Pycnodontidae, although several relationships within the latter remain poorly resolved. Notably, the traditional tribe Pycnodontini was not recovered, with Pycnodus apodus instead placed as the sister to the subfamily Nursallinae. Palaeobalistum orbiculatum was recovered as sister to this clade, while Tepexichthys aranguthyorum was placed within Proscinetinae. The genus Turbomesodon was recovered as paraphyletic, and Micropycnodon kansasensis fell outside Mesturidae. Divergence-time estimates suggest that the evolutionary history of Pycnodontiformes may extend back to the Permian-Triassic boundary, preceding their earliest unequivocal fossil occurrences. The heterogeneous rates of morphological evolution recovered across the phylogeny also suggest possible episodes of accelerated morphological change, although their association with environmental transformations remains to be tested. Our findings refine current hypotheses of Pycnodontiformes relationships and underscore the need of morphological character reassessment and alternative phylogenetic approaches for understanding the evolutionary history of the group.

</details>

## Plant biology

### [Enterobacter sp. SA187 induces early flowering time on Arabidopsis thaliana under low nitrate conditions](https://www.biorxiv.org/content/10.64898/2026.11.30.769692v1)
*Decouard, B.; Ilyas, A.; Mauve, C. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.11.30.769692 v1 · relevance 0.09

- **In one sentence**: A multi-omics study finds that the root-colonizing bacterium Enterobacter sp. SA187 accelerates flowering and bolting in Arabidopsis under low nitrate, with flowering-related transcripts altered in shoots and the effect persisting in the ethylene-insensitive ein2-1 mutant.
- **In plain words**: Plants need nitrogen to grow, and when nitrate is scarce they can change when they flower. This paper tests whether a beneficial bacterium, Enterobacter sp. SA187, changes that timing in the lab plant Arabidopsis. The authors combined measurements of small molecules and gene activity, then checked flowering time, stem growth and flower and seed-pod counts in plants grown with little nitrate.
- **Why it matters**: It suggests a possible way that helpful soil microbes could help crops cope with poor nitrogen supply, which matters for reducing fertilizer use. The text does not show whether the effect would carry over to crops in fields, so that link remains open.
- **Background needed**: - Nitrate is a main form of nitrogen plants take up from soil; low supply limits growth.
- Arabidopsis thaliana is a small model plant widely used in plant biology.
- Flowering ("bolting" is the rapid stem elongation before flowering) is controlled by a network of regulator genes.
- Ethylene is a plant hormone; ein2-1 is a mutant that cannot respond to it, used to test whether ethylene is needed for the effect.
- Multi-omics means combining large-scale datasets (metabolites and transcripts) to find patterns.
- Plant-associated bacteria can colonize roots and influence plant growth and stress responses. · level: intermediate

<details><summary>Original abstract</summary>

Nitrogen (N) availability is a major determinant of plant growth, metabolism, and developmental transitions, including flowering time. Beneficial plant-associated microorganisms have emerged as promising tools to improve plant adaptation to N limitation, yet the molecular mechanisms underlying these interactions remain incompletely understood. This study investigates how the beneficial bacterium Enterobacter sp. SA187 (SA187) influences flowering time in Arabidopsis thaliana under low N availability. Multi-omics integration of metabolomic and transcriptomic analyses identified molecular signatures that distinguish SA187-inoculated from mock-inoculated plants. Alongside enrichment of stress- and phytohormone-related pathways, flowering and reproductive development emerged as significantly enriched biological processes in shoots. Key flowering regulators such as SEPALLATA3, FLP2 and COL1 were among the transcripts associated with SA187 inoculation. Phenotypic analyses demonstrated that these molecular signatures were accompanied by accelerated flowering, increased stem elongation, and enhanced reproductive performance, including higher flower and silique production under low nitrate conditions. Bolting kinetics confirmed that SA187 significantly promoted the transition to flowering in both wild-type and the ethylene-insensitive ein2-1 mutant, suggesting that this developmental response is independent of ethylene signalling. Together, our results show that SA187 promotes coordinated metabolic and transcriptional reprogramming under low nitrate and identify flowering-associated molecular signatures linked to improved reproductive development. These findings provide new insights into how beneficial bacteria influence plant developmental strategies under nutrient limitation and highlight multi-omics integration as a powerful approach for identifying biomarkers associated with beneficial plant-microbe interactions.

</details>

### [Response of barley (Hordeum vulgare) leaves to vapour pressure deficit (VPD) involves rapid shifts in transcript pools](https://www.biorxiv.org/content/10.64898/2026.11.24.768816v1)
*Paul, M.; Tanskanen, J.; Kollist, H. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.11.24.768816 v1 · relevance 0.08

- **In one sentence**: In barley leaves, a sudden rise in vapour pressure deficit produced a fast, biphasic stomatal conductance response (an initial passive rise, then an active drop and partial recovery over about 40 minutes), paired with rapid, time-resolved RNA-seq changes in gene expression.
- **In plain words**: Plants open and close tiny pores on their leaves to trade water for carbon dioxide, and how dry the air is (vapour pressure deficit) strongly affects that trade. This study raised air dryness suddenly around barley leaves, measured how far the pores opened, and sampled leaf RNA every 10 minutes to see which genes switched their activity.
- **Why it matters**: Barley's water use under changing humidity matters for yield in dry conditions, and the study points to specific genes that could be candidates for future drought-tolerance work. The text does not show whether these genes change water use or yield in the field, so that link remains a hypothesis.
- **Background needed**: - Vapour pressure deficit (VPD): how much more water vapour the air could hold; higher VPD means air pulls water out of leaves faster.
- Stomata: small pores on leaf surfaces that open and close; stomatal conductance (Gs) measures how open they are.
- Hydropassive vs active response: an immediate physical change from water loss versus a slower, regulated biological response.
- Transcriptome / RNA-seq: a survey of which genes are being copied into RNA, showing which genes are switched up or down.
- Differentially expressed genes (DEGs): genes whose activity clearly differs between conditions.
- Receptor-like kinases and calcineurin-binding proteins: signalling proteins that relay stress messages inside cells. · level: research-level

<details><summary>Original abstract</summary>

Barley (Hordeum vulgare L.) growth and productivity are sensitive to environmental fluctuations, such as changes in air humidity and the resulting vapour pressure deficit (VPD), which impact plant transpiration, stomatal conductance, and hence photosynthesis. We investigated the rapid stomatal and transcriptomic responses of barley to elevated VPD. Using a custom-built gas-exchange platform, stomatal conductance (Gs) was measured, and leaf RNA samples collected, at 10-minute intervals post-VPD increase. RNA-seq analysis was performed to assess changes in transcript abundance and affected pathways and networks. We found a hydropassive increase in Gs immediately following the VPD shift, followed by a sharp decline as an active response within 10 min, and a gradual recovery by 40 min, demonstrating rapid acclimation to VPD in barley. Rapid changes in transcript abundance for differentially expressed genes (DEGs) were seen, with sharp downregulation of some DEGs already 2 min after VPD increase. Key genes, including those encoding receptor-like kinases, an ABCG48 protein, and calcineurin-binding protein, were linked to rapid stress responses. These findings highlight adaptation to short-term VPD changes in barley through coordinated physiological and molecular mechanisms, providing insights into potential genetic targets for improving drought tolerance. This research contributes to strategies for enhancing water-use efficiency and resilience in barley under fluctuating environmental conditions.

</details>

## Bioengineering and synthetic biology

### [Dual-Enzyme Nanomotors Cross and Remodel the Vitreoretinal Interface to Support Intravitreal mRNA-LNP Delivery within the Retina](https://www.biorxiv.org/content/10.64898/2026.11.26.769474v1)
*Fraire, J. C.; Toulis, V.; de Clerck, K. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.11.26.769474 v1 · relevance 0.11

- **In one sentence**: Urease- and collagenase-co-functionalized biodegradable PLGA nanomotors that move in urea fuel and remodel the vitreoretinal interface, enabling intravitreal mRNA-LNP delivery to inner retina in mice and bovine explants.
- **In plain words**: The eye's retina is hard to reach with gene-carrying particles injected into the gel-like fluid inside the eye, because a thin membrane at the retina's surface blocks them. This paper describes tiny biodegradable particles coated with two enzymes: one that uses urea as a fuel to push the particle along, and one that breaks down collagen, a structural protein. In bovine tissue and in mice, these particles crossed the membrane, and when given together with mRNA-carrying fat particles, they helped the mRNA produce its protein in the inner retina.
- **Why it matters**: Getting non-viral gene medicines into the retina through a simple eye injection would be a useful step for eye disease treatment, so the idea of a particle that opens a path through the barrier is worth watching. The text reports short-term and 30-day safety observations in mice and tissue-level results, but it does not show clinical use, so its real-world value remains untested.
- **Background needed**: - Retina: the light-sensing layer at the back of the eye; the vitreous is the gel filling the eye's cavity.
- Inner limiting membrane (ILM): a thin, dense layer on the retina's inner surface that acts as a barrier.
- Intravitreal injection: an injection into the eye's gel-filled cavity, a common route for eye drugs.
- Non-viral gene delivery: carrying genetic instructions (here mRNA) using synthetic particles rather than engineered viruses.
- LNP (lipid nanoparticle): a fatty droplet that wraps and protects mRNA, the same kind of carrier used in some mRNA vaccines.
- PLGA: a biodegradable polymer used in medical implants and drug capsules.
- Enzymes: proteins that speed up chemical reactions; urease splits urea (producing gas that propels the particle), collagenase breaks down collagen.
- Explants and in vivo: tissue removed from the body and studied in a dish, versus studies in living animals. · level: research-level

<details><summary>Original abstract</summary>

Intravitreal delivery is an attractive route for retinal gene therapy, but the vitreous and inner limiting membrane restrict how non-viral vectors access and distribute cargo within the retina. Here we report biodegradable dual-enzyme PLGA nanomotors (Col/Ur NMs), co-functionalized with collagenase and urease, that act as active modulators of the vitreoretinal interface to support intravitreal mRNA-loaded lipid nanoparticle (LNP) delivery. NMs combine urease-dependent fuel responsiveness with collagenase-mediated matrix remodeling, enhancing transport in collagen-rich and vitreous environments. In the presence of urea, they displayed fuel-dependent motion and enhanced spreading in bovine vitreous explants. In bovine vitreoretinal explants, fuel-activated NMs accumulated at and crossed the inner limiting membrane (ILM), generating localized discontinuities of the barrier, whereas urease-only and collagenase-only systems failed to efficiently cross the barrier. In mouse, intravitreal administration resulted in nanomotor penetration beyond the ILM, without widespread acute cell death, progressive long-term inflammation, or measurable photoreceptor degeneration after 30 days. Co-administration with GFP mRNA-loaded LNPs preserved LNP stability and resulted in transgene expression in the inner retina and ganglion cell layer. These findings establish enzyme-powered NMs as active barrier-modulating adjuvants for spatially controlled intravitreal non-viral gene delivery.

</details>

### [Comparative Transcriptomic Analysis of a Kluyveromyces marxianus Chassis Expressing Heterologous Proteins with Different Expression Efficiencies](https://www.biorxiv.org/content/10.64898/2026.11.26.769105v1)
*zhao, w.; Ren, H.; Zhou, J. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.11.26.769105 v1 · relevance 0.06

- **In one sentence**: Transcriptomic comparison in an engineered Kluyveromyces marxianus yeast chassis expressing five heterologous proteins with different expression efficiencies, identifying candidate genes (ILV2, LYS21, LAA1, MNN1) and pathways linked to expression and secretion.
- **In plain words**: Researchers used a yeast strain that is engineered to make foreign proteins, and tested five different proteins in it. Some proteins were made and released well, while others (such as lysozyme and lactoferrin) built up poorly, mostly as clumps inside the cells. By measuring which genes the yeast switched on or off in each case, the team looked for host-side patterns linked to how well each protein was produced.
- **Why it matters**: Difficult-to-express proteins are a practical bottleneck in making food, medical and industrial ingredients with microbes, so candidate engineering targets could help future strain design. The text reports candidate genes and pathways, not proven fixes, so whether engineering these genes actually improves yields is still untested here.
- **Background needed**: - Yeast chassis: a microbe engineered as a standard host for producing proteins.
- Heterologous protein: a protein from another organism (e.g., human or cow) made in the yeast.
- Transcriptomics: measuring which genes are active (their RNA messages) under given conditions.
- Secretion vs. intracellular expression: whether the protein is released outside the cell or stays inside.
- Soluble vs. insoluble: whether the protein stays properly dissolved or clumps into aggregates.
- Protein folding: the process by which a chain of amino acids takes its correct 3D shape; oxidative folding involves forming chemical bonds that stabilize that shape.
- Fed-batch cultivation: growing cells in a vessel with nutrients added over time; titer (g/L) is the amount of product per liter. · level: intermediate

<details><summary>Original abstract</summary>

Kluyveromyces marxianus (KM) is a promising host for recombinant protein production, yet host transcriptional responses associated with different protein expression efficiencies remain poorly understood. Here, we constructed an engineered KM chassis, FDHY232, by combining multiple expression-enhancing genetic traits and evaluated the production of five heterologous proteins. Human ferritin heavy chain achieved efficient intracellular soluble expression, reaching an estimated titer of 14.73 g/L in 5 L fed-batch cultivation. Feruloyl esterase and {beta}-lactoglobulin variant B were efficiently secreted, whereas bovine lysozyme and human lactoferrin were poorly expressed and predominantly accumulated in intracellular insoluble fractions. Comparative transcriptomic analysis identified 18 candidate genes associated with protein expression efficiency and 29 candidate features distinguishing efficient intracellular expression from secretion. ILV2 and LYS21 were consistently expressed at higher levels in the efficiently expressed protein group, whereas LAA1 and MNN1 were associated with efficient secretion. Functional enrichment analysis revealed negative enrichment of translation and amino acid biosynthesis pathways in the poorly expressed protein group and positive enrichment of protein folding in the efficient secretion subgroup. These findings suggest that enhancing amino acid biosynthesis through ILV2 and LYS21, maintaining translational capacity, and enhancing oxidative folding may improve the production of difficult-to-express proteins. This study provides insights into protein-dependent host transcriptional responses and potential engineering targets for rational chassis optimization in KM.

</details>

## Mathematical biology (arXiv)

### [What's in a contact? Limited contact time reshapes epidemics on networks](https://arxiv.org/abs/2612.00120)
*Akshara Aravinda, Ari S. Freedman, Ulrik Hvid et al.* · `q-bio.PE` · arXiv:2612.00120v1 · relevance 0.12

- **In one sentence**: Using edge-based models and contact-time data, the paper argues that total contact time between partners does not scale with their number of partners for social contacts, so scale-free social networks keep an epidemic threshold while sexual networks stay threshold-free.
- **In plain words**: Computer models of how diseases spread through networks of people usually assume that the more contacts a person has, the more total time they spend with each one. The authors checked real social and sexual contact data and found this holds for sexual networks but clearly fails for ordinary social contact. Accounting for this limited contact time changes the predicted spread: social networks still have a tipping point for an outbreak, unlike the classic result.
- **Why it matters**: The classic result that scale-free networks have no epidemic threshold is a well-known idea in disease modelling, so a change to it matters for how outbreaks in social settings are forecast. The text shows the mechanism (contact time as a function of degree) but does not say how far the result generalises beyond the datasets examined.
- **Background needed**: - Network model: people are nodes and contacts are links; "degree" is how many partners a person has.
- Epidemic threshold: a critical level of transmissibility below which an outbreak dies out; a threshold-free network has no such cutoff.
- Scale-free network: a network where a few people have very many contacts and most have few.
- Edge-based framework: a modelling approach that tracks infection along individual links rather than whole nodes.
- Degree-time relation (tau_k): how total contact time grows with the number of partners. · level: research-level

<details><summary>Original abstract</summary>

Models of epidemics on networks generally assume total contact time scales with degree. Examining social and sexual contact data, we find this holds for sexual networks but is strongly violated for social contact. Using an edge-based framework, we show that (scale-free) social contact networks retain an epidemic threshold - contradicting the classic result that thresholds vanish - while sexual networks remain threshold-free. The degree-time relation $\tau_k$ emerges as the central object governing degree bias, transmission tree topology and epidemic curve shape.

</details>

### [Vortex-Like Patterns in Coupled-Oscillator Networks and Neuronal Networks](https://arxiv.org/abs/2611.41630)
*Ram\'{o}n Nartallo-Kaluarachchi, David Beers, Elvira G. Guzm\'{a}n et al.* · `q-bio.NC` · arXiv:2611.41630v1 · relevance 0.07

- **In one sentence**: The paper proposes "Hodge vorticity," a vortex measure based on discrete Hodge theory that works on general undirected networks, and applies it to XY-model simulations and to brain networks and fMRI-type neuroimaging data.
- **In plain words**: Brain activity often swirls in vortex-like patterns, but existing ways of detecting these swirls assume the brain is a regular grid of squares. This paper offers a method that works on any network of connected regions, and tests it on simulated oscillator models and on human neuroimaging data. The authors report that task-driven brain activity shows more vortex-like behavior than resting-state activity, and that it is also more complex by their measure.
- **Why it matters**: Vortex-like patterns are a candidate way of describing how coordinated activity moves across the brain, so a method that does not require a grid could make such analyses applicable to real connectivity networks. The link to brain function is still a claim about associations in the data, and the text does not establish what the vortices do functionally.
- **Background needed**: - Coupled phase oscillators: units that each have a timing "phase" and nudge their neighbours toward matching timing; widely used as a simple model of brain rhythms.
- XY model: a standard physics model of such oscillators on a square lattice; Monte-Carlo simulation means estimating its behaviour by repeated random sampling.
- Vortex: a point around which phases rotate, like water circling a drain; vorticity measures how much such rotation there is.
- Discrete Hodge theory: a way of doing calculus-like bookkeeping (flows, circulation, "curl") on networks rather than smooth surfaces.
- Structural vs. functional brain networks: structural networks show physical wiring; functional data (e.g., fMRI) show activity correlations over time.
- Eigenmodes of the Hodge Laplacian: the basic patterns of flow on a network, used here to build a complexity measure. · level: research-level

<details><summary>Original abstract</summary>

The dynamics of brain networks include complex and coordinated spatiotemporal patterns, and it is thus common to model brain dynamics using coupled phase oscillators on networks. They provide an important lens to study vortex-like dynamics in the human brain. Approaches to identify vortices in neuronal dynamics have relied on a geometric picture of the brain, and they have approximated the cortex as a regular grid of plaquettes (i.e., the small regions of a regular lattice), rather than as a network of interconnected regions. The reason for this is that traditional approaches to identify vortices rely on a regular organization of plaquettes. In this paper, we introduce a framework that is based on discrete Hodge theory to identify and quantify the amount of vortex-like dynamics on networks with general undirected topologies. We evaluate our approach, in which we calculate a generalized notion of vorticity that we call \emph{Hodge vorticity}, using Monte-Carlo (MC) simulations of the XY model on a two-dimensional square lattice, MC simulations on structural brain networks of different sizes, and comparisons of} our results with a traditional vortex-identification approach. We then apply our vortex-identification approach to human functional neuroimaging data and provide evidence that task-activated dynamics have higher vorticities than the resting state. Finally, we expand the neuroimaging data in eigenmodes of a normalized Hodge Laplacian, and we use them to calculate a measure of the complexity of the dynamics. We thereby illustrate that task-activated vortex-like neuronal dynamics are more complex than resting-state neuronal dynamics.

</details>

## Epidemiology

### [Prescribing of glucagon-like peptide-1 receptor agonists for type 2 diabetes by severe mental illness status: a UK primary care cohort study, 2005-2025](https://www.medrxiv.org/content/10.64898/2026.11.27.26369133v1)
*Wu, S. M.; Picton, S.; Richards-Belle, A. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.11.27.26369133 v1 · relevance 0.06

- **In one sentence**: A UK primary care cohort study (2005–2025, Clinical Practice Research Datalink) describing GLP-1 receptor agonist prescribing for type 2 diabetes by severe mental illness (SMI) status, including subtype-specific adjusted odds at each treatment intensification step.
- **In plain words**: People with severe mental illness have higher rates of type 2 diabetes, yet it is unclear how often they receive a newer diabetes drug class called GLP-1 receptor agonists. Using UK GP records, the researchers tracked who started these drugs, how often, how long they continued, and whether they were chosen over other diabetes drugs. Overall prescribing was higher in people with SMI, but people with schizophrenia or other psychotic disorders were less likely to be started on them when a treatment step-up was needed.</plain>
<parameter name="why">The gap suggests a possible inequity in access to a drug that is useful for heart and metabolic risk, and the overall higher prescribing figure could hide it. Because the study is observational, it shows associations rather than the reasons behind them, so the cause of the gap is not established here.</plain>
<parameter name="background">- Type 2 diabetes: a long-term condition where blood sugar is poorly controlled; treated in stages, with extra drugs added when control slips ("intensification").
- GLP-1 receptor agonists: injectable or tablet drugs that lower blood sugar and body weight; they are one option among several diabetes drugs.
- Severe mental illness (SMI): long-term conditions such as schizophrenia, bipolar disorder, psychotic disorders and severe depression.
- Primary care and CPRD: general practice (GP) care in the UK; the Clinical Practice Research Datalink is an anonymised database of GP records.
- Odds ratio (OR): a measure of how much more or less likely an outcome is in one group versus another; OR below 1 means less likely.
- Discontinuation and continuity: stopping a drug and later restarting it, and how consistently it is kept up.</why>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Abstract Background: People diagnosed with severe mental illness (SMI) have higher rates of type 2 diabetes mellitus (T2DM), but GLP-1 receptor agonist (GLP-1RA) prescribing in this population remains poorly understood. Objective: To describe GLP-1RA prescribing for T2DM in UK primary care by SMI status. Methods: Using Clinical Practice Research Datalink data (2005-2025), we described GLP-1RA initiators, incidence, prevalence, treatment-pathway position, discontinuation and prescribing continuity. Among adults with incident T2DM, logistic regression compared receipt of a GLP-1RA versus another antidiabetic at each treatment intensification, by SMI status. Findings: Among 1,145,907 adults with incident T2DM, 320,751 (27.9%) had SMI and 102,041 (8.9%) initiated GLP-1RAs. Initiators had high metabolic burden (median HbA1c 71 mmol/mol, BMI 36.5 kg/m2). Although crude prescribing was higher in SMI overall, associations differed by subtype. At third-line intensification, adjusted odds of GLP-1RA initiation were higher in severe depression (OR 1.16, 95% CI 1.13-1.20) but lower in schizophrenia (OR 0.72, 95% CI 0.62-0.84) and other psychosis (OR 0.82, 95% CI 0.69-0.96), compared to no SMI. Over half discontinued after initiation, around 60% of whom later restarted. Prescribing continuity was highest in bipolar disorder and schizophrenia. Conclusions: Higher overall prescribing in SMI masked lower GLP-1RA initiation among people with schizophrenia or other psychosis despite substantial cardiometabolic risk. Clinical implications: Services should routinely assess GLP-1RA eligibility in people with SMI, particularly those with psychotic disorders, and monitor prescribing across SMI subtypes as eligibility expands. Shared protocols across primary care, diabetes and mental health services may support equitable initiation and sustained treatment.

</details>

### [Within-Visit Blood Pressure Change Is Mostly State Variation and Does Not Improve Prediction of Hypertension Beyond Blood Pressure Level: A Prospective Cohort Analysis in UK Biobank](https://www.medrxiv.org/content/10.64898/2026.11.28.26369193v1)
*xu, b.; Li, Q.; Yang, T. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.11.28.26369193 v1 · relevance 0.04

- **In one sentence**: Reanalysis of UK Biobank data testing whether the change between two consecutive clinic systolic blood pressure readings is a stable trait and whether it predicts incident hypertension beyond blood pressure level.
- **In plain words**: Blood pressure is often measured twice in a doctor's office, and a earlier study reported that a bigger gap between the two readings predicted later high blood pressure. This paper re-checks that claim in a very large UK health database, finding that the gap mostly reflects day-to-day variation rather than a lasting personal trait. Once the overall blood pressure level is accounted for, the gap adds essentially nothing to predicting who develops hypertension.
- **Why it matters**: It matters for how clinicians and researchers interpret repeated blood pressure readings and whether the gap between them should be treated as a risk marker or a sign of stress reactivity. The authors conclude it should not be used that way within this two-reading setup. The text does not go beyond this specific measurement approach.
- **Background needed**: - Systolic blood pressure: the top number in a blood pressure reading, measured in mmHg.
- Hypertension: persistently high blood pressure, here defined as a new diagnosis during follow-up.
- UK Biobank: a large prospective health study of several hundred thousand UK adults with follow-up records.
- Prospective cohort: people are followed over time and outcomes are recorded as they occur.
- Intraclass correlation (ICC): a 0 to 1 score for how much of a measurement's variation comes from stable differences between people rather than from one-off fluctuation; a low value means mostly noise or state change.
- Hazard ratio (HR): how much faster an outcome occurs in one group versus another; 1.0 means no difference.
- C statistic: a 0.5 to 1.0 score for how well a model ranks who will and will not get the outcome; adding a variable that barely changes it adds little.
- Pre-specified vs post hoc: whether an analysis was planned in advance or added after seeing the data. · level: research-level

<details><summary>Original abstract</summary>

Background: A UK Biobank study reported that the difference between 2 consecutive clinic systolic blood pressure (BP) readings predicts new-onset hypertension independently of BP level. Whether it is a stable trait, or survives appropriate BP adjustment, is unknown. Methods: In this prospective cohort, following a protocol written before analysis (pre-specified gate; robustness analyses as pre-run amendments; later analyses post hoc), we estimated the intraclass correlation (ICC) across visits of ?SBP, the systolic change from reading 1 to 2 (gate, ICC ?0.10), reproduced the published association with incident hypertension, decomposed it by BP adjustment including BP from another visit, and assessed added predictive value. Results: Among 39,699 participants remeasured a median 9.4 years later, the ICC of ?SBP was 0.054 (95% CI, 0.043?0.064; 0.11 [0.09?0.13] extrapolated to zero interval), versus 0.56?0.68 for mean SBP. Among 409,437 participants (97,447 events), the top-versus-bottom-quartile hazard ratio (HR) for |?SBP| was 1.20 (1.18?1.22) without BP (published, 1.19); 1.20 with the original lower-reading adjustment; and 1.02 (1.00?1.04) with mean BP. With BP from a later visit, the pooled HR was 1.00 (0.92?1.09). Adjusting for reading 1 or 2 alone gave 0.87?0.94 and 1.08?1.12, reproduced by a no-effect simulation. A residual association with a later-visit baseline (HR 1.10?1.16) persisted after stricter exclusions. Adding |?SBP| changed the C statistic by <0.0001. Conclusions: The 2-reading difference is mostly within-person variation; its association with hypertension is mostly explained by BP level and adds no predictive value. Within this 2-reading paradigm it should not mark reactivity or hypertension risk.

</details>

## Infectious diseases

### [Pilot long-read amplicon sequencing of clinical malaria infections from the R21/Matrix-M Phase III vaccine trial](https://www.medrxiv.org/content/10.64898/2026.11.24.26368765v1)
*Jennings, L. J.; Forster, A. J.; Docker, J. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.11.24.26368765 v1 · relevance 0.08

- **In one sentence**: A pilot study applies a long-read amplicon sequencing panel (adapted from NOMADS to the PacBio platform) to dried blood spot DNA from 319 children in the R21/Matrix-M Phase III trial, characterizing full-length PfCSP and nine other P. falciparum loci for polyclonality, haplotypes, and antimalarial resistance markers.
- **In plain words**: Malaria vaccines now being rolled out target a protein on the malaria parasite's surface, so there is concern the parasite could evolve versions that the vaccine no longer recognizes. This pilot study sequenced that protein's gene, plus nine other gene regions, from malaria infections in children who took part in a large vaccine trial in Burkina Faso, Mali and Kenya. It found that about half of the infections contained more than one parasite strain, and that the vaccine-targeted region varied a lot, though the small sample could not show whether the vaccine changes which variants survive.
- **Why it matters**: Tracking how parasite genes change under vaccination is an early warning step for judging whether vaccines will keep working as they spread. The authors say the methods are already being applied to more than 4,500 trial timepoints, but the pilot itself is too small to show real vaccine escape effects.
- **Background needed**: - Malaria is caused by Plasmodium falciparum parasites, spread by mosquitoes.
- R21/Matrix-M is a malaria vaccine targeting the CSP protein on the parasite's surface; it is approved and being rolled out in sub-Saharan Africa.
- Polyclonal infection means one person's infection contains several genetically distinct parasite strains.
- Haplotype: a set of gene variants inherited together on one stretch of DNA.
- Amplicon sequencing: copying (amplifying) a targeted DNA region and reading its full sequence; long-read sequencing reads long stretches in one piece, which helps resolve repeats.
- Dried blood spots: small dried samples of blood on paper, used to store DNA from field studies.
- Vaccine escape: parasite variants that evade vaccine-induced immunity.
- Antimalarial resistance markers: gene variants linked to drug resistance. · level: research-level

<details><summary>Original abstract</summary>

With the rollout of effective liver-stage vaccines against Plasmodium falciparum (P. falciparum) malaria across sub-Saharan Africa, a major concern is that parasite populations might evolve genetic forms of vaccine resistance. Here, we describe a pilot project to sequence the PfCSP gene, which encodes the major immunological target of the currently approved vaccines, and nine other gene regions in infections of children in the R21/Matrix-M vaccine Phase III trial. Our approach uses DNA extracted from study dried blood spots, and adapts the recently-developed NOMADS long-read amplicon panel to the PacBio platform. We develop a pipeline to call full-length amino acid sequences and infer polyclonality, and apply this to a single clinical infection from each of 319 children recruited at age 5-17 months, from four study sites in Burkina Faso, Mali, and Kenya. Approximately half of these infections are inferred to be polyclonal; we observed lower levels of polyclonality in infections of R21-vaccinated individuals, and in individuals who experienced fewer episodes in the year following vaccination. At CSP, we find that no study haplotype perfectly matches the full CSP reference coding sequence, and only 8% fully match the vaccine-encoded C-terminal sequence. The majority of haplotype variation was observed in the central NANP/NVDP repeat (37-46 repeats), in the Th2R and Th3R epitope regions, and at a common 19-residue deletion variant. No major differences in variant frequencies were observed between R21-vaccinated and control participants, but we caution that these pilot data are not sufficiently powered to detect plausible true vaccine escape effects. Our data provide a new resource of P. falciparum haplotype data across CSP and multiple other loci in these populations, and we illustrate this by analysing antimalarial resistance profiles in detail. The methods described here are now being applied across more than 4,500 trial timepoints in the R21/Matrix-M Phase III study.

</details>

### [Active case finding detects earlier-stage tuberculosis among hard-to-reach people who smoke drugs](https://www.medrxiv.org/content/10.64898/2026.11.28.26369140v1)
*Niemand, N.; Bouton, T.; Malatesta, S. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.11.28.26369140 v1 · relevance 0.04

- **In one sentence**: A South African observational comparison of microbiologically confirmed tuberculosis in people who smoke drugs, finding that active case finding via peer recruitment detected cases with lower smear positivity, slower culture positivity and less lung involvement than passive self-referral.
- **In plain words**: Tuberculosis (TB) is a lung infection that spreads through the air, and it is often caught late in people who are hard to reach by clinics. This study looked at people who smoke drugs in Worcester, South Africa, who had confirmed TB. It compared people found by going out to them through peer recruitment with people who came forward on their own, and found the outreach group had less advanced disease.
- **Why it matters**: Finding TB earlier in groups that rarely visit clinics may help limit spread to others, which matters for public health planning. The text does not show whether earlier detection actually reduced transmission or improved outcomes; that is the authors' suggestion, not a tested result.
- **Background needed**: - Tuberculosis (TB): a bacterial infection, mainly of the lungs, that spreads through coughing and breathing.
- Passive case finding: waiting for sick people to come to a clinic and self-refer.
- Active case finding: going to find people, here through respondent-driven peer recruitment (participants refer others from their own networks).
- Sputum smear: a quick microscope test of mucus for TB bacteria; a "smear positive" result usually means more bacteria and more infectious disease.
- Culture time-to-positivity: how many days a lab culture takes to grow bacteria; longer times usually mean fewer bacteria.
- Adjusted odds ratio (aOR): a statistical measure of how much more or less likely an outcome is in one group after accounting for other factors; values below 1 mean less likely.
- Subclinical TB: infection with no or very mild symptoms.
- Sample is small (188 people, 54 via outreach) and from one city, so results may not generalise. · level: intermediate

<details><summary>Original abstract</summary>

Introduction Early identification and treatment of tuberculosis (TB) disease are critical to reducing community transmission and improving outcomes. Methods We compared characteristics of people who smoke drugs (PWSD) with microbiologically confirmed TB (N=188) in Worcester South Africa: diagnosed through passive case finding (PCF; self-referral, N=134) or active case finding (ACF; respondent-driven peer recruitment, N=54). Descriptive statistics and adjusted regression models compared participant characteristics, smear grade, culture time-to-positivity (TTP), and radiographic disease burden by approach. Results Participants were predominantly male (N=151, 80.3%), unemployed (N=156, 83.0%), and previously imprisoned (N=115, 61.2%). Compared with PCF, ACF participants were more likely to have a history of imprisonment (adjusted odds ratio [aOR] 7.94, 95%CI 2.97, 21.33), have less education (aOR 0.35, 95%CI 0.16, 0.75), and were less underweight (aOR 0.34, 95%CI 0.16, 0.73). ACF participants were 88% less likely smear positive (aOR 0.12, 95%CI 0.05, 0.28, p<0.01), had 1.43 days longer culture TTP (exp[beta] 1.43, 95%CI 1.21,1.7, p<0.01), and 39% lower percent lung involvement (beta -0.39, 95%CI -0.73,-0.04, p=0.03). Conclusion ACF can identify early, subclinical TB among vulnerable populations such as PWSD, who might otherwise delay care. By reaching different subpopulations and earlier than PCF, ACF could reduce transmission among hard-to-reach groups.

</details>

## Public and global health

### [Factors influencing outbreak and routine vaccination in Nigeria: a qualitative comparative study of adult COVID-19 and childhood measles and malaria programs](https://www.medrxiv.org/content/10.64898/2026.11.27.26369149v1)
*Ojumu, A.; Seale, A. C.; Fayehun, O. et al.* · `public and global health` · medRxiv doi:10.64898/2026.11.27.26369149 v1 · relevance 0.07

- **In one sentence**: A qualitative study of 132 participants in three Nigerian states, using focus groups and interviews analyzed through thematic coding and mapped to the socio-ecological model, examines factors shaping adult COVID-19 vaccination and childhood measles and malaria vaccination programs.
- **In plain words**: This study looks at why vaccination programs work or struggle in Nigeria, comparing a COVID-19 campaign for adults with routine childhood shots for measles and a newer malaria vaccine. The researchers held eight group discussions and 53 individual interviews with 132 people across three states. They found that health-system readiness, how services were adapted, and political backing mattered, and that some barriers were shared while others were specific to each vaccine.
- **Why it matters**: Vaccination in low- and middle-income countries often relies on lessons from one program being applied to another, and this paper argues that such lessons need adjusting. It may be useful for planners preparing for future outbreaks alongside routine immunization, though the text does not show how far its findings apply beyond these three states.
- **Background needed**: - Socio-ecological model: a framework that sorts influences on behavior into levels, from the individual and family up to community, health system, and national policy.
- Qualitative study: research that gathers people's experiences and opinions through conversations rather than counting outcomes.
- Focus group discussion: a guided group conversation with several participants at once.
- Thematic analysis: a method of finding recurring patterns or themes across interview transcripts.
- Vaccine hesitancy: reluctance or refusal to get a vaccine, which can be specific to one vaccine rather than all vaccines.
- Routine vaccination: scheduled immunization of children, as opposed to a time-limited outbreak-response campaign.
- Malaria vaccine: a newer vaccine that the study only discusses prospectively, as participants anticipated its rollout. · level: intermediate

<details><summary>Original abstract</summary>

Evidence on factors influencing implementation and uptake of specific, less-established adult and childhood vaccination programs in LMICs, including Nigeria, is limited. We explored factors influencing implementation and uptake of COVID-19 vaccination for adults, and measles and malaria vaccination for children in Nigeria. We conducted eight focus group discussions and 53 interviews with 132 purposively selected participants across three Nigerian states. Data were analyzed using inductive thematic analysis and subsequently mapped to the socio-ecological model. Factors operated across individual, interpersonal, community, health-system, and policy levels. Some were crosscutting; others were program-specific. Health systems readiness for vaccine delivery and program adaptations influenced the implementation of adult and childhood vaccination. Adaptive service delivery and high-level political commitment shaped the COVID-19 vaccination effort. Vaccine-specific hesitancy emerged among individuals who vaccinated their children against measles but declined COVID-19 vaccination. Additional vaccination touchpoints posed challenges for childhood programs. For prospective malaria vaccination, participants anticipated caregiver interest alongside concerns about completing the dosing schedule. Findings underscore the need to tailor communication and delivery strategies to vaccination programs and contexts. Shared implementation challenges suggest opportunities to strengthen delivery capabilities across routine and outbreak-response vaccination, without assuming that approaches effective for one program will be transferable without modification.

</details>

### [Utilization profile and diagnostic completeness in a hospital emergency service in Medio Paraiba Fluminense, Brazil: an observational study from 2023 to 2025](https://www.medrxiv.org/content/10.64898/2026.11.26.26368978v1)
*Soares, A. R. d. S.; Cardoso, T. S. S.; Lessa, Y. A. et al.* · `public and global health` · medRxiv doi:10.64898/2026.11.26.26368978 v1 · relevance 0.05

- **In one sentence**: A single-center observational study of 175,004 emergency visits (2023–2025) at a tertiary hospital in Barra Mansa, Brazil, linking Manchester-triage severity, geographic mapping of nearby Basic Health Units, and medical-record completeness.
- **In plain words**: This paper looks at a hospital emergency room in a city in southeast Brazil, where many patients come in with problems that could be handled by local clinics. The authors reviewed three years of visits, sorted patients by how urgent their cases were, mapped where nearby primary-care clinics are, and checked how complete the medical records were. They report that about 68% of visits were low-complexity cases and that 24.33% of records were incomplete, mostly for the less severe visits.
- **Why it matters**: Crowded emergency rooms and gaps in patient records both affect care quality and the data that health officials use to plan services. The text suggests a link between the two, but it is a single-hospital descriptive study, so it shows association and a plausible mechanism rather than proof that overload causes the record gaps.
- **Background needed**: - Emergency services: hospital departments that treat urgent problems, open at all hours.
- Primary Health Care: the local, first-contact level of public health (in Brazil, Basic Health Units, UBS), meant to handle routine and non-urgent needs.
- Manchester Protocol: a standard triage system that ranks patients by urgency into color-coded categories; "low complexity" roughly means the least urgent.
- Tertiary reference hospital: a large specialist hospital that receives referrals from smaller facilities.
- Geoprocessing: using maps and location data to analyze where things are relative to each other.
- Medical record incompleteness: patient charts missing required information, which weakens later epidemiological surveillance (tracking disease patterns across populations).
- Observational, descriptive study: records what happened in existing data without assigning treatments. · level: intermediate

<details><summary>Original abstract</summary>

High demand for low-complexity care in emergency services reflects structural and operational failures in Primary Health Care, incomplete medical records. This article measures the impact of care overload on the rate of medical record incompleteness in a tertiary reference hospital complex. This is a single-center, observational, descriptive, and analytical study of emergency visits conducted between 2023 and 2025 at Santa Casa de Misericordia in Barra Mansa, RJ, utilizing the Manchester protocol, geoprocessing, and descriptive/analytical statistics. Out of 175,004 total admissions, low-complexity cases accounted for 67.85% of the demand, and georeferencing demonstrated a strong concentration of Basic Health Units in the immediate surroundings of the hospital, exacerbated by a lack of extended-hours care coverage, alongside an alarming medical record incompleteness rate of 24.33%, which was concentrated in lower-severity visits. The study demonstrates that saturation by low- complexity demands and the high rate of incomplete records reflect a direct consequence of the inversion of care flow. This overload degrades the quality of health information, creating critical gaps for epidemiological surveillance and public management.

</details>

## Psychiatry and neurology

### [Incremental value of routine blood markers for cognitive screening in Parkinson's disease: a cross-cohort evaluation](https://www.medrxiv.org/content/10.64898/2026.11.30.26369257v1)
*Wang, J.; Chen, Y.; Xia, K.* · `neurology` · medRxiv doi:10.64898/2026.11.30.26369257 v1 · relevance 0.12

- **In one sentence**: A cross-cohort evaluation of whether routine blood markers add discrimination for cognitive impairment screening in Parkinson's disease beyond age and basic clinical predictors, across six machine-learning algorithms and external validation in a separate Chinese cohort.
- **In plain words**: The paper asks whether common blood tests could help spot cognitive problems in people with Parkinson's disease, beyond what is already known such as age and simple clinical facts. The authors trained several prediction models on one large research dataset, tested them on held-out participants, and then checked them on a separate cohort from Luoyang, China. They found no consistent gain in the ability to tell impaired from unimpaired patients when blood markers were added, and the external results often favored the simpler models.
- **Why it matters**: Cheap, routine blood tests would be attractive for screening cognitive decline, which is common and under-detected in Parkinson's disease. The paper is useful mainly as a caution: apparent value from blood markers may not hold across algorithms or cohorts, and calibration (whether predicted probabilities match real rates) needs checking too.
- **Background needed**: - Parkinson's disease is a neurological disorder that can affect thinking and memory as well as movement.
- Cognitive screening usually uses tests such as the Montreal Cognitive Assessment (MoCA); here a MoCA score below 26 or a specific item of the MDS-UPDRS (a movement-disorder rating scale) counted as positive.
- Prediction model: a statistical or machine-learning rule that estimates risk from inputs such as blood values and age.
- AUROC (area under the ROC curve): a 0.5 score means chance and 1.0 means perfect separation of positives from negatives.
- External validation: testing a model on a completely separate group of people to see whether it generalizes.
- Calibration and Brier error: measures of whether predicted probabilities match observed frequencies and how far off they are overall.
- Bootstrap: resampling the data many times to estimate uncertainty in a difference between models. · level: research-level

<details><summary>Original abstract</summary>

Background: Routine blood markers are accessible candidates for cognitive screening in Parkinson's disease (PD), but their added value beyond basic information may depend on algorithm and cohort. Methods: Models used 969 Parkinson's Progression Markers Initiative training participants, 416 internal-test participants, and 197 Luoyang PD cohort external-validation participants. Positivity required Montreal Cognitive Assessment <26 or Movement Disorder Society-sponsored revision of the Unified Parkinson's Disease Rating Scale (MDS-UPDRS) I cognitive-impairment item score [&ge;]1, with both observed. Six algorithms were crossed with age alone (Age-only set), five basic predictors (Basic set), and 21 basic and blood predictors (Full set), yielding 18 strategies. Each used 100 training-only tree-structured Parzen estimator trials. Full set minus Basic set differences used 2,000 paired outcome-stratified participant bootstrap samples. Results: Internally, area under the receiver operating characteristic curve (AUROC) across algorithms was 0.540-0.560 for Age-only set, 0.549-0.588 for Basic set, and 0.513-0.581 for Full set, with all internal Full set minus Basic set intervals including zero. Externally, Full set had lower AUROC point estimates (0.607-0.687) than Basic set (0.701-0.728) and Age-only set (0.693-0.724) across all six algorithms. Difference intervals excluded zero for logistic regression (LR; -0.064, 95% confidence interval -0.124 to -0.004), support vector machine, XGBoost, and neural network. External Brier error decreased in LR, random forest, and CatBoost, increased in XGBoost and neural network, and was uncertain in support vector machine. External probability calibration was uneven across strategies, with LR slopes of 1.193-4.181 and compressed XGBoost probabilities. Conclusions: The routine blood panel showed no consistent discrimination increment beyond basic information across six algorithms, while probability-error changes were algorithm-dependent and external calibration varied widely. Within-algorithm predictor-set comparisons and calibration assessment are needed before inferring screening value from routine-marker models.

</details>

### [Does Nucleus Basalis-Network Functional Connectivity Explain Cognition in Parkinson's Disease Beyond Structural and Free-Water Imaging?](https://www.medrxiv.org/content/10.64898/2026.11.28.26369194v1)
*Negida, A.; Zaman, A.; Wyman-Chick, K. A. et al.* · `neurology` · medRxiv doi:10.64898/2026.11.28.26369194 v1 · relevance 0.10

- **In one sentence**: In 81 people with Parkinson's disease, lower functional connectivity between the nucleus basalis of Meynert (Ch4) and the salience network was linked to poorer global cognition, adding explanatory value beyond Ch4 gray-matter density and free-water measures.
- **In plain words**: Parkinson's disease can affect thinking as well as movement, and a small brain region called the nucleus basalis of Meynert, which supplies chemical messengers to the cortex, is thought to be involved. This cross-sectional study used brain MRI in 81 people with Parkinson's (normal cognition, mild cognitive impairment, or dementia) to ask whether how well this region's activity is coordinated with brain networks adds useful information beyond measures of its physical tissue. The authors found that stronger coupling with the salience network, which helps direct attention, was associated with better overall thinking scores even after accounting for tissue measures.
- **Why it matters**: It suggests that functional MRI of this region could add something to structural MRI when assessing thinking problems in Parkinson's, which may matter for tracking or characterizing cognitive decline. The text does not show whether these connectivity measures predict future decline or would help in individual patients, so that remains open.
- **Background needed**: - Parkinson's disease: a neurodegenerative disorder mainly known for movement problems, with frequent thinking and memory difficulties.
- Mild cognitive impairment (MCI): noticeable thinking problems that do not yet stop everyday independence; dementia is more severe.
- Nucleus basalis of Meynert (Ch4): a cluster of cells deep in the forebrain that releases acetylcholine, a chemical messenger, across much of the cortex.
- Gray-matter density: a structural MRI measure of how much neural tissue is present.
- Free water: an MRI measure of fluid-like water in tissue, often read as a sign of tissue damage.
- Functional connectivity: a measure of how similarly activity in two brain areas fluctuates over time, from resting-state fMRI.
- Brain networks: groups of regions that work together, such as the salience network (attention and switching) and the language network.
- R-squared: the share of variation in scores that a model explains. · level: research-level

<details><summary>Original abstract</summary>

Background: The nucleus basalis of Meynert (Ch4) supplies most cortical cholinergic innervation, including regions supporting attention and executive functions. Previous studies linked lower Ch4 gray-matter density (GMD) and higher free water (FW) to cognitive impairment in Parkinson's disease (PD), but the added value of Ch4 functional connectivity (FC) remains unclear. Objectives: To map Ch4 FC across PD cognitive groups and test whether FC adds to Ch4 GMD and FW in explaining differences in global cognition. Methods: This cross-sectional study included 81 PD participants (37 with normal cognition, 34 with mild cognitive impairment, 10 with dementia); 16 healthy controls served as a descriptive reference. We averaged Ch4 seed-to-voxel FC within 12 brain networks. We tested FC trends across cognitive groups using linear regression with robust standard errors, adjusted for age, sex, and head motion. Models of FC and global cognition (one per network) were further adjusted for education, Ch4 GMD, and Ch4 FW. Results: Ch4 FC with the salience, action-mode, and language networks was lower across the PD cognitive spectrum (q <= 0.034). Higher Ch4-salience FC was associated with better global cognition after adjustment for Ch4 GMD and FW (0.30 per SD; 95% CI 0.13 to 0.47; p < 0.001) and explained 9.2 percentage points more variance (R-squared 0.385 to 0.477; 9.5 points in cross-validation). Conclusions: Ch4-salience FC complemented Ch4 GMD and FW in explaining global cognition. Combining Ch4 functional and structural MRI may better characterize cognitive impairment in PD than structure alone.

</details>

## Oncology

### [Machine-learning inference of alternative lengthening of telomeres (ALT) from tumor sequencing defines the pan-cancer ALT landscape](https://www.medrxiv.org/content/10.64898/2026.11.30.26369337v1)
*Sahay, H.; Koyyalagunta, D.; Rex, M. et al.* · `oncology` · medRxiv doi:10.64898/2026.11.30.26369337 v1 · relevance 0.06

- **In one sentence**: A machine-learning classifier trained on C-circle assay data and applied to off-target reads from the MSK-IMPACT clinical sequencing panel maps alternative lengthening of telomeres (ALT) across 78,709 tumors from 81 cancer types.
- **In plain words**: Some cancer cells keep their chromosome caps (telomeres) from wearing down by a backup method called ALT, rather than the usual enzyme telomerase. Doctors currently have no easy, routine test for it, so this study built a computer model that infers ALT from genetic sequencing data that hospitals already generate. The authors report that ALT prevalence varies widely between cancer types and that the common gene-based shortcut for spotting it is unreliable in both directions.
- **Why it matters**: If the approach holds up, ALT could be flagged in routine tumor sequencing, which may help select patients for ALT-targeted treatments that are still largely experimental. The text describes the method's validation only in summary, so its accuracy in independent cohorts and its clinical value are not established here.
- **Background needed**: - Telomeres: protective caps at chromosome ends that shorten as cells divide.
- Telomerase: the usual enzyme cancers use to rebuild telomeres.
- ALT: an alternative, recombination-based way to maintain telomeres, found in roughly 10-15% of cancers per the text.
- C-circles: small circular DNA fragments that are a laboratory marker of ALT activity; used here as the training reference.
- ATRX/DAXX: genes whose loss is often used as a stand-in marker for ALT, but the paper reports it misclassifies many cases.
- MSK-IMPACT: a targeted gene-panel sequencing test used clinically; the model uses reads that fall outside the targeted regions.
- Machine-learning classifier: a model that learns patterns from labeled examples to predict a category for new samples. · level: research-level

<details><summary>Original abstract</summary>

Alternative lengthening of telomeres (ALT) sustains replicative immortality in 10-15% of cancers, yet clinical detection remains limited by the lack of scalable assays and unreliable ATRX/DAXX genetic surrogates. We developed a machine learning classifier using off-target reads from the FDA-authorized MSK-IMPACT sequencing panel, trained against C-circle measurements, and mapped ALT across 78,709 tumors representing 81 cancer types. Predicted ALT prevalence varied by more than 40-fold across lineages, revealing previously unrecognized ALT-positive subsets in cancers traditionally considered ALT-negative. ATRX/DAXX genotype misclassified ALT in both directions, while ATRX helicase-domain missense variants emerged as an ALT-permissive class beyond truncation mutations. ALT was associated with RB1 loss, genomic instability, and lineage-specific patterns of metastasis and clinical outcome. This pan-cancer atlas establishes a scalable approach to identify ALT in routine tumor sequencing, enabling patient stratification for ALT-targeted therapies while providing a resource to study the genetic determinants and biology of this telomere maintenance mechanism.

</details>

## Health informatics and medical AI

### [LUMEN: Longitudinal Unified Multimodal Foundation Learning with Explainable Integration across Imaging, Wearables, and Genomics](https://www.medrxiv.org/content/10.64898/2026.11.28.26368093v1)
*Liu, R.; Zhang, D.; Wang, Y.* · `health informatics` · medRxiv doi:10.64898/2026.11.28.26368093 v1 · relevance 0.04

- **In one sentence**: LUMEN is a longitudinal multimodal foundation-model framework that pretrains separate encoders for MRI, resting-state connectivity, BOLD time series, wearables, and genomics, then fuses repeated visits across modalities to forecast later health and developmental outcomes in ABCD Study participants.
- **In plain words**: The paper asks whether brain scans, wearable device data, and genetic information collected over several visits can be combined to predict how young people will fare later, such as their body mass index, thinking ability, mood and behavior symptoms, and early substance use. The authors built a system that first learns from each data type separately, then merges the repeated measurements, and still works when some data are missing. They report that the combined model did best for most outcomes, with some examples given in the text.
- **Why it matters**: Health studies often collect many kinds of data at irregular times, and most tools handle only one kind at a time, so a method that copes with gaps and explains which inputs matter could be useful for research on child development. The text reports only the headline scores and sensitivity checks; its practical value for clinical use has not been shown here.
- **Background needed**: - Foundation model: a large model first trained on broad data, then reused for specific prediction tasks.
- Multimodal: using several types of data (here imaging, wearables, genetics) together.
- Longitudinal: data collected repeatedly over time from the same people.
- MRI and resting-state functional connectivity: brain scans and measures of how brain regions co-activate when at rest.
- BOLD time series: the changing blood-flow signal recorded in functional brain scans.
- R-squared: share of outcome variation a model explains (0 to 1; higher is better).
- AUROC: a 0.5 to 1 score for how well a model separates two groups (0.5 is chance).
- Shapley attribution: a method for estimating how much each input contributes to predictions.
- ABCD Study: a large US study following children and adolescents over time. · level: research-level

<details><summary>Original abstract</summary>

Multimodal biomedical data provide complementary information about human health and development, but longitudinal integration remains challenging when modalities differ in structure, are acquired at irregular visits, and are incompletely observed. We introduce LUMEN, a longitudinal unified multimodal foundation learning framework that integrates imaging, wearable, and genomic data. Modality-specific encoders are first pretrained for structural MRI, resting-state functional connectivity, BOLD time series, wearable measurements, and genome-wide variation, enabling each modality to retain its native spatial, temporal, or genomic structure. The learned representations are subsequently integrated through a longitudinal multimodal fusion module that summarizes available visits within each modality and fuses information across modalities under incomplete observations. We pretrained and evaluated LUMEN using longitudinal data from 11,865 participants in the Adolescent Brain Cognitive Development Study, with additional lifespan neuroimaging data used for modality-specific pretraining. Prospective prediction was evaluated for body mass index, general cognitive ability, internalizing symptoms, externalizing symptoms, and substance-use initiation. LUMEN was evaluated for prospective forecasting of later outcomes from earlier longitudinal multimodal observations. Compared with matched single-modality models and existing foundation-model baselines, multimodal LUMEN achieved the strongest performance for most outcomes, including general cognitive ability ($R^2=0.276$) and substance-use initiation (AUROC $=0.617$). For BMI, the LUMEN structural MRI encoder achieved the best performance ($R^2=0.378$). Exact Shapley attribution, leave-one-modality-out analysis, and demographic and socioeconomic sensitivity analyses further characterized modality contributions, robustness to missing inputs, and predictive information beyond measured covariates. We provides a unified longitudinal representation across imaging, wearable, and genomic data while accommodating incomplete modality and visit availability. Its combination of prospective prediction, modality attribution, missing-modality evaluation, and covariate-adjusted sensitivity analysis enables both predictive and interpretable assessment of heterogeneous longitudinal biomedical data.

</details>

### [Event-Proximity Organ Clocks in Humans Link Multi-organ Biology to Disease and Mortality](https://www.medrxiv.org/content/10.64898/2026.11.25.26369010v1)
*WEN, J.; Chen, Y.; Song, Z. et al.* · `health informatics` · medRxiv doi:10.64898/2026.11.25.26369010 v1 · relevance 0.03

- **In one sentence**: The paper introduces EPOCH, a framework that trains organ- and omics-specific "clocks" on imaging, proteomic, and metabolomic data to estimate how close a person is to future disease onset or death, and compares them with standard biological aging clocks.
- **In plain words**: Doctors and researchers want to know which people are closest to a serious health event, such as dying or developing a disease. Existing "biological age" tests are trained to predict chronological age, so they mostly capture general aging. This paper builds new measures, called EPOCH clocks, that are trained on how close people are to future illness or death, using scans and blood-based protein and metabolite data from individual organs.
- **Why it matters**: The authors report that these clocks predict future disease onset better than standard aging clocks and can flag people who look biologically older but have lower mortality risk. If these results hold up, the approach could help prioritize prevention, but the text alone does not show how well it works in routine clinical use.
- **Background needed**: - Biological aging clock: a score, often built from blood or imaging data, that estimates how "old" the body is compared with a person's actual years of age.
- Chronological age: the number of years since birth.
- Omics: large-scale measurements of molecules in the body, such as proteins (proteomics) and metabolites (metabolomics).
- Organ-specific imaging: scans (such as MRI) that measure the size or structure of particular organs like the heart or brain.
- Mortality and disease onset: the time to death and the time to a new diagnosis, used here as the outcomes the clocks try to predict.
- Longitudinal data: repeated measurements of the same people over time, used to track change.
- The text is an abstract only; details of data sets, methods, and effect sizes are not given here. · level: research-level

<details><summary>Original abstract</summary>

Biological aging clocks have transformed aging research by quantifying individual variation in aging. However, these clocks are trained to estimate chronological age and therefore capture broad aging variance rather than direct biological proximity to adverse clinical events. Here, we introduce EPOCH (Event-Proximity Organ Clocks in Humans), a general framework that learns organ- and omics-specific signatures of proximity to future disease onset and mortality. We first develop mortality EPOCH clocks from organ-specific imaging, proteomic, and metabolomic features to model proximity to all-cause mortality. These clocks reveal a pervasive, interconnected whole-body genetic and clinical risk architecture linked to systemic disease endpoints. Critically, mortality EPOCH clocks outperform biological aging clocks in predicting future disease onset, while their complementary biology enables the joint modeling of aging resilience, such as individuals with advanced biological aging but unexpectedly low mortality vulnerability. Longitudinal mortality EPOCHs capture within-person longitudinal changes, with longitudinal changes providing information beyond baseline EPOCH. Finally, we demonstrate the broad applicability and generalizability of EPOCH through disease-specific clocks spanning neurodegenerative, respiratory, vascular, and cardiometabolic conditions. Together, EPOCH represents a scalable, organ- and modality-resolved biological clock framework that extends and complements, rather than replaces, existing biological aging clocks for adverse-event prognostication and whole-body modeling.

</details>

## Econometrics and applied economics

### [Efficient learning using U-statistics with a valid instrumental variable](https://arxiv.org/abs/2612.01415)
*Shuyuan Chen, Yifan Cui* · `stat.ML` · arXiv:2612.01415v1 · relevance 0.18

- **In one sentence**: The paper extends U-statistic estimators of rank-type causal effects (probabilistic index, win ratio) to settings with unmeasured confounding by using a valid instrumental variable, and derives semiparametric efficient, asymptotically normal estimators for overall, complier, and nudge populations via debiased machine learning with cross-fitting.
- **In plain words**: Studies often compare two groups by asking how likely a person from one group is to do better than a person from the other, but hidden factors can distort such comparisons when people choose their own treatment. This paper shows how to make these comparisons when a "nudge" (an outside push, like an encouragement or random assignment) is available to help separate out those hidden factors. The authors identify what can be estimated under stated structural assumptions and build estimators that they show behave well statistically, with valid confidence intervals.
- **Why it matters**: Rank-type measures such as the win ratio are common in clinical trials and other applied work, and many real studies cannot rule out hidden confounding. Combining them with instrumental variables could widen where these tools can be used, though the text alone does not show how practical or robust the assumptions are in real data.
- **Background needed**: - Potential outcomes: what a person would experience under each treatment, only one of which is observed.
- Unmeasured confounding: hidden factors that affect both treatment choice and outcome, biasing naive comparisons.
- Instrumental variable: a factor that nudges people toward a treatment without directly affecting the outcome, used to isolate effects.
- Complier: a person whose treatment choice is changed by the instrument.
- U-statistic: an average over all pairs of observations, used for comparing two groups.
- Probabilistic index / win ratio: rank-based summaries of how often one group's outcomes beat the other's.
- Semiparametric efficiency and debiased machine learning: methods for getting the most precise estimates possible while using flexible machine-learning models for nuisance parts, with cross-fitting to avoid overfitting bias. · level: research-level

<details><summary>Original abstract</summary>

$U$-statistics provide a principled way to compare potential outcomes across treatment groups, especially for rank-type estimands such as the probabilistic index and win ratio. However, most of the existing methods rely on the strong assumption of no unmeasured confounding. In this paper, we extend $U$-statistic estimation to settings with hidden confounders by leveraging instrumental variables. We consider three target populations: overall, complier, and nudge, and present identification results under appropriate structural assumptions. Building upon the framework of debiased machine learning, we derive semiparametric efficient influence functions for these estimands and introduce a tailored cross-fitting strategy that facilitates theoretical analysis. The resulting estimators are asymptotically normal and achieve the semiparametric efficiency bound, thereby enabling valid inference for the target causal estimands.

</details>

### [Defense Dynamics: A Quantitative Model of War](https://arxiv.org/abs/2612.00224)
*Galo Nuno, Philipp Renner, Dominic Rohner et al.* · `econ.GN` · arXiv:2612.00224v1 · relevance 0.11

- **In one sentence**: A computational general-equilibrium model of defensive interstate war that tracks how macroeconomic and military variables evolve jointly during and after conflict, featuring an intertemporal "guns versus butter" trade-off.
- **In plain words**: The paper asks how a major war between countries affects an economy over both the short and long term. Past studies have measured separate effects of war, such as on output or on people, but not how these pieces fit together. The authors build a simulation model of a country defending itself and report that it reproduces the patterns seen in past wartime data.
- **Why it matters**: War is a large shock, and a single model that links its effects could help explain why they persist over time. The text does not report specific quantitative results or policy implications, so its broader significance is unclear from this summary alone.
- **Background needed**: - General-equilibrium model: a simulation of an entire economy in which households, firms and government interact and prices adjust.
- Reduced-form evidence: studies that estimate the effect of one event (such as war exposure) on one outcome, without modelling the mechanism.
- Guns versus butter: the trade-off between spending on weapons (guns) and on consumer goods (butter).
- Intertemporal trade-off: a choice whose costs and benefits fall at different points in time, such as spending now to reduce damage later.
- Calibration: setting a model's parameters so its outputs match observed data. · level: research-level

<details><summary>Original abstract</summary>

It is hard to think of shocks more consequential in the long run than major interstate wars. Yet, while past research has documented reduced-form effects of war exposure on a series of specific dimensions, we lack an overall understanding of how all bits and pieces fit together. For gaining this big-picture understanding of the short- and long-run macroeconomic effects of interstate war, we build the first computational general-equilibrium framework of defensive war, allowing us to track and quantify the joint evolution of key macroeconomic and military variables during and after conflict. We identify an inter-temporal ``guns versus butter'' trade-off, which forces the government to sacrifice consumption by producing weapons in order to reduce wartime damage. Our model replicates the empirical evidence regarding aggregate dynamics during conflicts.

</details>

## Economic theory

### [Betweenness-based comparability and independence of irrelevant alternatives](https://arxiv.org/abs/2612.01319)
*Hidekazu Anno* · `econ.TH` · arXiv:2612.01319v1 · relevance 0.06

- **In one sentence**: The paper shows that a new comparability condition on betweenness-based social preferences implies Arrow's independence of irrelevant alternatives, and characterizes related social welfare functions via Wilson's theorem and strong strategy-proofness.
- **In plain words**: The paper studies how a group can combine individual preferences into one group ranking when each person judges options by "betweenness," meaning whether one option sits between two others in their ranking. The authors introduce a weaker-looking requirement on how these comparisons work, called one-sided comparability, and show it alone guarantees a well-known fairness property from social choice theory. They also identify which group decision rules satisfy it and relate it to resistance to strategic misreporting.
- **Why it matters**: Arrow's independence of irrelevant alternatives is a central property in social choice, so showing that a different and simpler-to-state condition already delivers it is of interest to specialists. The text does not indicate wider applications, so its broader significance beyond this theoretical line of work is unclear.
- **Background needed**: - Social welfare function: a rule that turns many individuals' rankings of options into one group ranking.
- Independence of irrelevant alternatives (IIA): the group's ranking of two options should depend only on how individuals rank those two, not on other options.
- Betweenness (Grandmont, 1978): a way of describing preferences where an agent's relation to options is judged by whether one lies between others, rather than by a full ranking alone.
- Comparability: a condition requiring that the relevant preferences can be compared with one another in a consistent way.
- Non-imposition: every social ranking pattern is attainable by some profile of individual preferences; the rule is not fixed in advance.
- Strategy-proofness: no individual gains by misreporting their true preferences. Strong strategy-proofness is a stricter version.
- Dictatorial / null rules: rules where one individual's preferences fully determine the outcome, or where the outcome never changes.
- Wilson's theorem: a classical result characterizing social welfare functions that satisfy IIA-type conditions.
- Strict vs. weak preference domain: whether individuals may be indifferent between options. · level: research-level

<details><summary>Original abstract</summary>

We study preference aggregation when agents compare social preferences using betweenness (Grandmont, 1978). We introduce a new comparability condition, one-sided comparability, and show that it alone implies Arrow's independence of irrelevant alternatives. Building on Wilson's theorem, we characterize social welfare functions satisfying one-sided comparability and non-imposition. We further establish that a social welfare function satisfies strong strategy-proofness and non-imposition if and only if it is strongly dictatorial or null. Consequently, under non-imposition, one-sided comparability is equivalent to independence of irrelevant alternatives on the strict preference domain and to strong strategy-proofness on the weak preference domain.

</details>

### [Betweenness-based comparability and dictatorship: Two-agent case](https://arxiv.org/abs/2612.01355)
*Hidekazu Anno* · `econ.TH` · arXiv:2612.01355v1 · relevance 0.05

- **In one sentence**: In a two-agent social choice setting where agents compare social orderings by betweenness (Grandmont, 1978), a comparability condition together with unanimity is shown to imply dictatorship.
- **In plain words**: The paper asks how a group of people with different preferences can have their views combined into one group ranking of options. It studies a particular way of comparing rankings, called betweenness, and reports a main result: when there are only two people, a comparability requirement plus a unanimity requirement forces the group ranking to simply follow one person's view. The text provided is a short abstract, so the exact conditions and proof are not shown here.
- **Why it matters**: It is a negative-style impossibility result, showing how a natural fairness-like requirement can collapse into dictatorship in the smallest case of two agents. It may matter for the broader literature on Arrow-type aggregation theorems, but the abstract alone does not show how far the result extends beyond two agents.
- **Background needed**: - Social choice / preference aggregation: combining individual rankings of alternatives into one social ranking.
- Social ordering: a complete ranking of options for the group, such as best to worst, possibly with ties.
- Unanimity: if everyone strictly prefers one option to another, the group must do so too.
- Dictatorship: the social ranking always matches one specific agent's ranking, whatever others think.
- Betweenness relation (Grandmont, 1978): a way of comparing sets of rankings where one ranking lies "between" two others; the paper's comparability condition is built on this idea.
- Arrow's impossibility theorem is the classic background result of this kind. · level: research-level

<details><summary>Original abstract</summary>

We study preference aggregation when agents compare social orderings based on betweenness (Grandmont, 1978). Our main theorem establishes that a comparability condition combined with unanimity implies dictatorship when the number of agents is two.

</details>

## Game theory and algorithmic economics

### [Strategyproof Mechanisms Without Money for 2-Exchange Systems](https://arxiv.org/abs/2612.01278)
*Javier Cembrano, Max Klimm, Martin Knaack et al.* · `cs.GT` · arXiv:2612.01278v1 · relevance 0.12

- **In one sentence**: The paper gives a 6.018-approximate strategyproof (no-money) mechanism for independence systems defined by 2-exchange systems, including b-matchings, strongly base-orderable matroid intersections, and unit interval scheduling, along with logarithmic guarantees for generalized assignment with multi-job agents and improved bounds for unit-weight matchings.
- **In plain words**: The paper studies how to pick a good set of items when the items are owned by self-interested agents who might hide some of them to gain. The mechanism is designed so that hiding items never helps an agent, and the chosen set is guaranteed to be within a constant factor of the best possible total weight. The main result covers a broad class of selection rules, and the authors also report weaker but still logarithmic guarantees for assignment problems and sharper guarantees for simple matching cases.
- **Why it matters**: Mechanisms that cannot use payments are useful where money is unavailable or inappropriate, such as allocating resources among participants who would otherwise misreport. The text presents the constant-factor result as an improvement over the earlier logarithmic bound for matchings, but the wider practical significance is not discussed in the text, so its reach beyond this theory setting is unclear.
- **Background needed**: - Mechanism design: designing rules so that participants do best by reporting honestly.
- Strategyproof: no agent can gain by hiding some of its items.
- Approximation ratio: how far the chosen solution's total weight is from the best possible; a 6.018-approximate mechanism gets at least about 1/6.018 of the optimum.
- Independence system: a family of item sets that are "feasible" under some rule, such as a matching in a graph.
- Matching: pairing up items or agents so that no one is used twice; b-matching allows up to b uses per node.
- Matroid: an abstract structure generalizing forests and independent sets, used to model feasibility rules.
- Generalized assignment: assigning jobs to machines with capacity and compatibility limits.
- Scheduling with unit intervals: choosing non-overlapping time slots of equal length. · level: research-level

<details><summary>Original abstract</summary>

We study a mechanism design problem in which a ground set of items $E$ is distributed among self-interested agents. The existence of an item is private information of the agent owning it. A mechanism takes as input a set of reported items together with their intrinsic weights and returns a feasible set of items. A mechanism is strategyproof if no agent can increase the total weight of their items in the solution by withholding a subset of their items from the mechanism. It is $\alpha$-approximate if the total weight of items selected is at least a $1/\alpha$-fraction of the total weight of an optimal solution. Our main result is a $6.018$-approximate strategyproof mechanism for feasibility constraints defined by a $2$-exchange system. This class of independence systems is defined by a combinatorial exchange condition and includes, for example, $b$-matchings in general graphs, intersections of strongly base-orderable matroids, and unit interval scheduling. This constant-factor approximation generalizes and improves over a logarithmic approximation for matchings. We also obtain a strategyproof mechanism with logarithmic approximation for generalized assignment instances, where items represent compatibilities between jobs and machines. While prior work focused on the special case in which each agent controls a single job, we provide the first logarithmic approximation guarantee for the general setting in which agents may control multiple jobs. We finally provide improved approximation guarantees for matching instances with unit weights, beating the $2$-approximation given by a simple greedy mechanism for any finite number of agents and showing a strict separation between deterministic and randomized mechanisms for the case of two agents.

</details>

### [When Your Signal Matters to a Rival: Truthful Auctions with Interdependent Values](https://arxiv.org/abs/2612.01633)
*Michal Feldman* · `cs.GT` · arXiv:2612.01633v1 · relevance 0.08

- **In one sentence**: The paper studies welfare approximation by truthful, randomized (universally truthful) and deterministic single-item auctions with interdependent values, giving tight factors under submodularity over signals and c-single crossing, and a fractional-chromatic-number characterization for dependency-graph valuations.
- **In plain words**: A seller offers one item to several bidders, and each bidder's sense of what the item is worth depends partly on what other bidders privately know. The paper asks how well an auction can get close to the best possible total value while still making it in each bidder's interest to report honestly. It reports matching upper and lower bounds for several classes of such valuations, and some improved guarantees for others.
- **Why it matters**: Auctions where one person's information changes another's value are common in practice, such as spectrum or resale settings, so guarantees for honest mechanisms matter. The text does not say how these results will be used outside theory, so the practical reach is unclear.
- **Background needed**: - Single-item auction: one object, several bidders, the auction picks a winner and a price.
- Truthful mechanism: a rule under which reporting your true value is each bidder's best move.
- Universally truthful: truthful even when the auction uses randomness; deterministic means no randomness.
- Interdependent values: a bidder's worth for the item depends on others' private signals, not only her own.
- Welfare approximation factor: how far the achieved total value is from the best possible, measured as a ratio; a factor of 3 means at worst about a third of the optimum.
- Submodularity and single crossing: mathematical conditions on how values change as signals change; they restrict which valuations are allowed.
- Fractional chromatic number: a graph measure (a fractional version of how many colours are needed to colour a graph so neighbours differ). · level: research-level

<details><summary>Original abstract</summary>

We study welfare approximation in one of the most basic auction settings, where a single item is sold to one of $n$ bidders. Values are {\em interdependent}, so one bidder's signal can affect a rival's value. Despite extensive work on this problem, the best approximation factor achievable by truthful mechanisms has remained unknown even for some basic valuation classes. We establish tight factors for several of these classes and improve the known guarantees for others. Under submodularity over signals (SOS), we prove that the tight approximation factor for universally truthful mechanisms is $3$, closing the gap between the previous lower bound of $2$ and upper bound of $4$. When valuations also satisfy $c$-single crossing, we give a \emph{deterministic} truthful mechanism that achieves a $c$-approximation, matching the known lower bound for deterministic mechanisms. Under $c$-single crossing alone, we give two universally-truthful mechanisms. For each fixed $c>1$, the first improves the dependence on $n$ from $O_c(\sqrt{n})$ to $O_c(\log n)$ for arbitrary finite signal spaces. The second removes the dependence on $n$ altogether: its approximation factor depends only on $c$ and the maximum number of signal levels per bidder. Finally, when each bidder's value depends on her own signal and on at most one rival's signal, we show that the tight universally-truthful approximation factor equals the fractional chromatic number of the dependency graph. This characterization requires neither SOS nor single crossing.

</details>

## Mathematical finance

### [Uniform Estimation of Portfolio Fourth Moments in a Basis of Sign Symmetry](https://arxiv.org/abs/2612.01061)
*Xiaoyu Li, Zhizhou Sha, Shuozhe Li* · `math.ST` · arXiv:2612.01061v1 · relevance 0.04

- **In one sentence**: The paper studies uniform estimation of portfolio fourth moments across all weight vectors, showing that under a sign-symmetry assumption in an orthogonal basis the problem reduces to entrywise matrix control, with minimax-matched rates and a factor-model extension.
- **In plain words**: The paper asks how well you can estimate the "fourth-order" risk of any portfolio at once, using only a fixed history of asset returns. The authors show that if returns have a certain symmetry in a chosen coordinate system, the hard problem becomes a simpler matrix estimation problem that a polynomial-time method can handle. They also check the rates against theoretical lower bounds and test the approach on 49 daily industry portfolios.
- **Why it matters**: Estimating higher-order moments such as cokurtosis is central to portfolio risk, but the text notes that with no structure the optimal rate needs exponential-time estimators and no known polynomial-time method works when the number of observations is of order the number of assets. The paper's reduction and factor-model results may matter for that gap, though the text does not establish practical impact beyond its own simulations and the 49-portfolio study.
- **Background needed**: - Portfolio fourth moment: the average of the fourth power of a portfolio's return, a measure of extreme-tail risk; the sample cokurtosis tensor is its multi-asset estimate.
- Minimax rate: the best error achievable by any estimator in the worst case; lower bounds show nothing can beat them.
- Sign-symmetric law: a distribution unchanged when the sign of any coordinate in the chosen basis is flipped.
- Orthogonal basis / eigenbasis: a rotated coordinate system (e.g., from principal components of a covariance estimate) in which the data's directions are uncorrelated.
- Median-of-means: a robust averaging technique that gives reliable estimates under heavy tails.
- Eigengap: the gap between the largest and next eigenvalues of the covariance, which controls how stable the leading directions are.
- Factor model: returns driven by a few common factors plus noise; here r sign-symmetric factors.
- Effective rank: a measure of how many directions meaningfully contribute to the covariance.
- HOSVD: higher-order singular value decomposition, a tensor analogue of the matrix SVD. · level: research-level

<details><summary>Original abstract</summary>

We study uniform estimation of the portfolio fourth moment $m_4(w) = \mathbb{E}\langle w,x\rangle^4$ over weights $w\in\mathbb{R}^n$ of $n$ assets from $T$ i.i.d. observations. Without structure, the minimax rate $\sqrt{n/T}$ is attained only by exponential-time estimators, the sample cokurtosis tensor needs $T$ of order $n^2$ (sub-Gaussian case), and no polynomial-time procedure is known to succeed when $T$ is of order $n$. Motivated by even-core estimators, we analyze laws sign-symmetric in an orthogonal basis. In a known basis, normalizing $m_4(w)$ by the squared variance gives a quadratic form on the probability simplex, reducing uniform tensor control to entrywise matrix control: an $O(n^2T)$ median-of-means estimator attains uniform relative error $\sqrt{\mu\log n/T}$ under eighth moments bounded by $\mu$, matched by minimax lower bounds in $(n,T)$ for fixed $\mu$ and jointly in $(n,\mu,T)$ for $T\ge\mu\log n$. For an eigenbasis of an independent covariance estimate $\widehat{\Sigma}$ in a factor model with $r$ sign-symmetric factors and a rotation-invariant bulk, only the $r$ factor directions matter, adding error $\sqrt{\mu_* r}\|\widehat{\Sigma}-\Sigma\|_{\mathrm{op}}/g$ on the scale $\|\Sigma\|_{\mathrm{op}}^2\|w\|^4$ ($g$ the eigengap). A one-factor Gaussian lower bound of order $\sqrt{n\sigma^2/(\theta T)}$ (for $T$ above a threshold of order $n\sigma^2\theta/g^2$) links the rate to effective rank. We also derive the exact expectation of the HOSVD Gram matrix. Simulations confirm the contrast between relative and absolute scales and the bias floor without bulk rotation invariance, while studies on 49 daily industry portfolios show how non-stationarity and extreme-day concentration keep Gaussian and elliptical baselines competitive at moderate $T$.

</details>

### [A Note on Geometric Spot Response and Smile Transport](https://arxiv.org/abs/2612.01555)
*Tatsuki Nakajima* · `q-fin.MF` · arXiv:2612.01555v1 · relevance 0.03

- **In one sentence**: The paper gives a geometric reading of how the implied-volatility smile responds to changes in the spot price in the short-maturity limit, linking this response to the metric geometry of the underlying diffusion in one-factor stochastic-volatility models.
- **In plain words**: The paper looks at how the pattern of option prices across strikes (the "smile") shifts when the underlying asset's price moves, for options that expire very soon. It reframes this shift as a directional change measured in the geometry of the model's underlying random process. For one class of stochastic-volatility models, it shows the leading terms of this shift are tied to a known formula, and that a further term can be written using Gaussian curvature.
- **Why it matters**: The known static-dynamic restriction in stochastic-volatility models is recast in geometric terms, which may help connect option-smile dynamics to differential geometry. The text does not show how far the framework extends beyond the one-factor setting it treats, so its broader reach is unclear.
- **Background needed**: - Implied volatility: the volatility value that makes a model option price match the market price; a "smile" is its variation across strikes.
- Short-maturity regime: the limit where options expire very soon, where smile behaviour follows simplified asymptotic formulas.
- Stochastic volatility: models in which the volatility of the asset is itself random, here with one driving factor.
- Quadratic covariation: a measure of how two random processes jointly fluctuate, used to define the spot response.
- Diffusion metric and log-forward level sets: a geometric way of measuring distances on the space of states the process moves through; the "normal" direction is perpendicular to the level curves of the log-forward price.
- Hamilton–Jacobi relation and least action: tools from PDE and variational theory that link the smile's transport to a value function.
- Gaussian curvature: a standard measure of how a surface bends at a point.
- Skew-stickiness ratio: a known quantity describing how the smile slope relates to how it moves with the spot. · level: research-level

<details><summary>Original abstract</summary>

We study the spot response of the implied-volatility smile in the short-maturity regime and relate it to the geometry of the underlying diffusion. A spot response defined through quadratic covariation admits a geometric interpretation, for Markov diffusions, as a directional derivative along the metric normal to log-forward level sets. Applying this response to short-maturity implied volatility defines a model-induced smile transport field. For a translation-invariant one-factor stochastic-volatility (1FSV) model, the Hamilton--Jacobi relation constrains the leading finite-moneyness transport in terms of the least action and its strike derivative. Its at-the-money expansion recovers the known universal short-maturity skew-stickiness ratio and shows that the first non-universal transport coefficient can be expressed using Gaussian curvature of the diffusion metric. The resulting framework provides a geometric reformulation of the known static--dynamic restriction in 1FSV models, linking quadratic-covariation response to short-time diffusion geometry.

</details>

## Financial markets

### [Augmenting LSTM performance on financial time series forecasting via architecture search](https://arxiv.org/abs/2612.01811)
*Gianluca Peri, Francesco D'Angelo, Andrea Nocentini et al.* · `cs.LG` · arXiv:2612.01811v1 · relevance 0.27

- **In one sentence**: The paper proposes using neural architecture search to tune LSTM networks for financial time series forecasting, as an alternative to hand-designed models like DeepLOB, and benchmarks them with a classification-with-rejection framing.
- **In plain words**: The paper looks at predicting short-term price movements in financial markets from order-book data, the record of buy and sell orders. Instead of relying on specially hand-built network designs, the authors let an automated search pick the network structure for a standard type of model called an LSTM. The text claims this works on several kinds of market data without manual changes, with only small losses in accuracy compared with the specialised designs.
- **Why it matters**: Specialised forecasting models are costly to design and tied to one data format, so a single automatically tuned model that adapts to different data would be practically useful. The paper's use of classification-with-rejection, where the model may decline to predict when unsure, is a new angle for this setting, according to the authors; the text alone does not show how much it matters in practice.
- **Background needed**: - Time series: measurements recorded in order over time, such as prices.
- Limit order book (LOB): the live list of pending buy and sell orders at each price level; "top-of-the-book" means only the best bid and ask.
- LSTM (Long Short-Term Memory): a neural network type that handles sequences by keeping a running memory.
- Neural Architecture Search (NAS): automated methods that search for a good network design rather than having a person choose it.
- Inductive bias: built-in assumptions in a model's design that guide what it learns.
- DeepLOB: an existing deep network designed specifically for order-book data, used here as the benchmark.
- Classification with rejection: the model can abstain on uncertain cases instead of always giving an answer. · level: research-level

<details><summary>Original abstract</summary>

Modern machine learning models for financial time series forecasting, e.g. DeepLOB, leverage ad hoc architectures, characterized by strong inductive biases, to achieve state-of-the-art performance. We show that the architectural tailoring can be avoided, with minimal performance losses, by deploying appropriate NAS (Neural Architecture Search) techniques on LSTM (Long Short-Term Memory) models. The result of this novel paradigm is a machine learning framework capable of working on diverse kinds of financial time series data (e.g. top-of-the-book data, full LOB, etc.) without any adjustments. Furthermore, our benchmarking efforts employ the lens of classification-with-rejection, that to the best of the authors' knowledge has not been used before in this context, despite its relevance for it.

</details>

### [Exposure of Virtual Asset Service Providers to Quantum Cryptanalysis: A Comparative Analysis with the Banking System and Public Blockchains in Brazil and the United](https://arxiv.org/abs/2612.02245)
*Luciano Juvinski* · `cs.CR` · arXiv:2612.02245v1 · relevance 0.06

- **In one sentence**: A comparative analysis of how exposed virtual asset service providers in Brazil and the United States are to quantum cryptanalysis, benchmarked against banks and public blockchains (Bitcoin, Ethereum, Solana), with case studies of several named firms.
- **In plain words**: The paper asks what happens to crypto exchanges and custodians if future quantum computers can break the cryptographic keys that protect digital assets. It argues these firms resemble banks more than public blockchains, because one organization can coordinate a migration to safer keys and move client assets together. The authors compare three exposure profiles, gather recent estimates of exposed keys on Bitcoin, Ethereum and Solana, and conclude that the remaining risk sits mainly in native crypto assets held in custody, which follow each protocol's upgrade schedule.
- **Why it matters**: Quantum risk to digital-asset security is a live policy and industry question, and the paper ties it to regulation and to who controls migration. The text does not show how strong the supporting evidence is, so readers should treat its comparative conclusions as the authors' argument rather than settled findings.
- **Background needed**: - Public-key cryptography: a lock-and-key system where a public address can be shared, but the matching private key must stay secret to authorize transactions.
- Quantum cryptanalysis: using future quantum computers to derive private keys from public information, which could break current signature schemes.
- Exposed keys: on some blockchains, a public key becomes visible on-chain once funds are spent from an address, leaving it permanently open to such attacks.
- VASPs (virtual asset service providers): firms such as exchanges and custodians that hold or move crypto for clients; they are roughly analogous to banks in this framing.
- Custody and tokenization: custody means a firm holds the keys for clients; tokenized assets are real-world assets represented by tokens, with ownership records kept off-chain.
- Prudential supervision: regulatory oversight of financial firms' safety and soundness.
- Protocol upgrade: a coordinated change to a blockchain's rules, which requires broad participant agreement. · level: research-level

<details><summary>Original abstract</summary>

This paper examines the risk that quantum computing poses to public-key cryptography from the perspective of virtual asset service providers, or VASPs, in Brazil and the United States. It argues that, in the face of this risk, these providers have more in common with banks than with the public blockchains where their assets live. Like banks, they operate under prudential supervision, concentrate the migration decision in a single organization, protect keys in their own infrastructure, and can migrate all client assets in a coordinated way. Public blockchains, on the other hand, expose keys permanently and depend on distributed governance and on the individual action of millions of users. The paper compares the three exposure profiles, gathers recent estimates of exposed keys in Bitcoin, Ethereum, and Solana, and analyzes cases such as Anchorage Digital, DTCC, Nuclea, Parfin, and Liqi. It finds that the remaining exposure is concentrated in native crypto assets held in custody, which follow the upgrade schedule of each protocol, while tokenized assets with off-chain ownership records can be reconciled even after a severe event.

</details>

## Signal processing

### [Steering a Hive: Scale-Free Beamforming for Very Large Antenna Arrays](https://arxiv.org/abs/2612.00290)
*Raghu Mudumbai, Bradley Hamilton, Soura Dasgupta* · `eess.SP` · arXiv:2612.00290v1 · relevance 0.18

- **In one sentence**: A distributed, scale-free scheme for very large antenna arrays in which elements adaptively learn zero-forcing beamforming weights from only aggregate feedback sent by a central array processor, without prior channel knowledge.
- **In plain words**: A large antenna array can pick up a faint signal better than a small one, but the central processor that combines all the received signals becomes a bottleneck as the array grows. This paper proposes a design where the processor never sees each element's raw signal, only summary feedback about the whole array, so the cost does not grow with the number of elements. The authors show this with an iterative method in which the elements adjust their own settings using a small amount of that feedback.
- **Why it matters**: Scaling antenna arrays is central to large wireless and radar systems, so a way to avoid the processing and bandwidth bottleneck is relevant. The text does not report measured performance or comparisons against classical methods, so how well it works in practice is unclear from this abstract alone.
- **Background needed**: - An antenna array is many antennas whose signals are combined to focus on a desired direction or signal (beamforming).
- Beamforming gain grows with the number of elements, but classical methods need central computation and data transfer that grow with array size.
- Zero-forcing weights are the combining coefficients chosen to cancel interference while passing the desired signal.
- "Channel knowledge" means knowing how the signal travels from source to each antenna; the method is said to work without it.
- Distributed optimization means each element updates itself using limited feedback rather than a central solver. · level: research-level

<details><summary>Original abstract</summary>

We consider the general problem of a very large antenna array that seeks to detect a desired signal by optimally combining the signals received by each array element at an array processor without prior channel knowledge. While large arrays can deliver proportionally large beamforming gains, the array size is limited in practice by computational and bandwidth requirements that grow with the number of elements with classical array processing techniques. We propose a novel method to overcome this bottleneck that imposes a constraint that the array must always function as a hive collective. Specifically, we require that the array processor can only access aggregate information from the array as a whole and has no access to the raw received signals or other local information at individual array nodes. Likewise, all information from the array processor must be addressed to the array as a whole and be independent of the array size. Thus individual array nodes are rendered entirely invisible to each other and to the array processor. This ensures that all processing in the array is completely scale-free. We demonstrate this concept with an iterative optimization algorithm that allows the array elements to adaptively learn the optimal zero-forcing beamforming weights in a distributed fashion guided by a small amount of feedback from the array processor without requiring any prior channel knowledge.

</details>

### [Blind Equalization for Underwater Acoustic Channels Using Bernoulli Sparse Variational Autoencoders](https://arxiv.org/abs/2612.00882)
*Kaixuan Cong, Jun Tao, Yulin Wang* · `cs.LG` · arXiv:2612.00882v1 · relevance 0.10

- **In one sentence**: A variational autoencoder blind equalizer for underwater acoustic channels that models sparse channel support with Bernoulli variables and uses a closed-form sparsity regularizer in its evidence lower bound, compared against CMA and prior VAE equalizers.
- **In plain words**: Sound signals sent underwater get smeared and distorted by echoes and noise, and a receiver must undo that distortion without knowing the channel in advance. This paper proposes a neural-network-based method for doing that, built around the fact that underwater echo paths are usually sparse, meaning only a few of them carry much energy. The authors report that their method beat a classic baseline (the constant modulus algorithm) and earlier neural methods in their experiments.
- **Why it matters**: Reliable underwater communication matters for ocean sensing, submarine networks and underwater robotics, where radio waves travel poorly. The text reports only that the method outperformed the comparison methods in experiments; it does not give the size of the gain or the conditions tested, so its practical value is unclear from this summary alone.
- **Background needed**: - Equalization: undoing distortion a signal picks up while travelling through a channel (here, water).
- Blind equalization: doing this without sending known training data to learn the channel first.
- Underwater acoustic channel: sound travelling through water, with multipath echoes that spread signals over time; it is highly dispersive and often noisy (low signal-to-noise ratio).
- Sparsity: most channel taps are near zero, with only a few strong paths.
- Constant modulus algorithm (CMA): a classic blind equalization method that assumes the signal has constant amplitude.
- Variational autoencoder (VAE): a neural network that learns a compressed probabilistic model of data, trained by maximizing an evidence lower bound (ELBO).
- Bernoulli variable: a yes/no switch, here indicating whether each channel path is active. · level: research-level

<details><summary>Original abstract</summary>

Blind equalization for underwater acoustic (UWA) communications remains challenging in highly dispersive and low signal-to-noise ratio (SNR) channels. Motivated by the success of variational autoencoder (VAE) blind equalization in wireless communications, we propose a VAE equalizer tailored for UWA communications. It makes use of the sparse property of UWA channels by introducing Bernoulli-distributed channel-support variables into the physical generative model, and is named the Bernoulli sparse variational autoencoder (BS-VAE) equalizer. An analytically tractable evidence lower bound (ELBO) with a closed-form sparsity regularization term, is derived. It was employed to drive the training of the equalizer. Pool experimental results showed the proposed BS-VAE equalizer consistently outperforms conventional constant modulus algorithm (CMA) and existing VAE blind equalizers.

</details>

## Audio and speech

### [Speaker Separation via Audio Language Modeling](https://arxiv.org/abs/2612.01470)
*Luca A. Lanzend\"orfer, Constantin Pinkl, Florian Gr\"otschla et al.* · `cs.SD` · arXiv:2612.01470v1 · relevance 0.16

- **In one sentence**: LlaSep applies a causal language model over discrete codec audio tokens to generatively separate mixed speech into per-speaker token streams, conditioned on the tokenized mixture and pretrained speech-encoder features, and reports results on LibriCSS and CallHome.
- **In plain words**: When several people talk at once, a recording becomes a tangle that is hard to pull apart into each person's voice. This paper proposes handling that by treating the audio as a sequence of short digital "tokens," much like words in a text, and training a language model to write out a separate token stream for each speaker. The authors report competitive separation and speaker-labeling results on two standard test sets, with noticeably better audio quality than earlier methods.
- **Why it matters**: It suggests that the text-model approach that has worked well for language could also be used for splitting overlapping voices, which is a long-standing problem in speech processing. The text alone does not show how broadly this holds beyond the two benchmarks and the synthetic training data.
- **Background needed**: - Speaker separation: pulling individual voices out of a mixed recording.
- Diarization: working out who spoke when, in a conversation.
- Audio tokens / neural codec: compressing audio into a short sequence of discrete symbols that can be decoded back to sound.
- Causal language model: a model that predicts the next symbol from earlier ones, like the text models behind chatbots.
- Supervised fine-tuning: further training a model on examples with known correct answers.
- Baselines: earlier methods the new system is compared against, here ones using continuous spectrograms rather than tokens.
- LibriCSS and CallHome: standard benchmark datasets for overlapping and telephone speech. · level: research-level

<details><summary>Original abstract</summary>

We propose LlaSep, an autoregressive approach for speaker separation. LlaSep uses discrete audio tokens with a causal language model to generatively separate mixed speech signals. Unlike existing methods that rely on continuous spectral representations and task-specific components our system operates entirely in the discrete token domain. LlaSep generates per-speaker codec token streams in a single decoding pass, conditioned on the tokenized mixture and semantic features from a pretrained speech encoder. LlaSep is trained via supervised fine-tuning on ground-truth speaker tokens from a large-scale synthetic multilingual conversation dataset spanning seven languages and 15k hours. Evaluation on LibriCSS and CallHome demonstrates competitive separation and diarization performance and substantially higher audio quality compared to previous baselines, demonstrating that token-level language modeling is a viable paradigm for multi-speaker speech processing.

</details>

### [UTMOST: A Multi-Task Model for Assessing Emotional Speech Synthesis](https://arxiv.org/abs/2612.00824)
*Joonyong Park, Hounsu Kim, Yoonjeong Park et al.* · `cs.SD` · arXiv:2612.00824v1 · relevance 0.13

- **In one sentence**: UTMOST is a single multi-task predictor that scores emotional text-to-speech samples for quality (qMOS), emotion similarity (eMOS), valence, arousal, dominance, and perceived emotion category, consolidated from a VoiceMOS Challenge 2026 Track 2 system.
- **In plain words**: Researchers who build emotional computer voices usually have people listen and rate each clip for how natural it sounds and how well it expresses the intended feeling, which is slow and costly. This paper presents UTMOST, one model that tries to predict both kinds of rating automatically, along with the emotional tone of the voice and which emotion listeners hear. The authors report that it beats a official baseline and several existing predictors on the challenge data, and that it also does reasonably on general English and Spanish speech sets.
- **Why it matters**: Automatic predictors have mostly covered speech quality, not whether the emotion matches the intent, so a tool that covers both could speed up testing of expressive voices. The text does not show how widely the model will be adopted or how well it generalizes beyond the tested corpora.
- **Background needed**: - MOS (mean opinion score): an average listener rating, usually on a 1 to 5 scale, used to judge speech quality.
- TTS (text-to-speech): software that turns written text into spoken audio.
- Emotion similarity: how closely a synthetic voice's emotion matches the emotion it was meant to convey.
- Valence, arousal, dominance: three standard dimensions for describing emotion: how positive, how intense or energetic, and how in-control a feeling seems.
- VoiceMOS Challenge: a shared competition where teams build automatic predictors of listener ratings and are ranked against each other.
- Rank correlation: a measure of how well a predictor orders samples the same way human raters do.
- Baseline and emotion2vec+: a reference model supplied by the organizers, and a pretrained emotion-focused speech model used for comparison. · level: research-level

<details><summary>Original abstract</summary>

Subjective evaluation of emotional speech synthesis rates two properties of each sample: its quality and how well it conveys the intended emotion. However, no automatic predictor has covered the second property. This paper presents UTMOST, a single model that returns quality MOS (qMOS), emotion-similarity MOS (eMOS), valence, arousal, dominance, and the perceived emotion category of the input speech. The UTMOST model originates from our T02 system for Track 2 of the VoiceMOS Challenge 2026, which achieved the highest utterance-level rank correlation among submitted systems for both required metrics, qMOS and eMOS. UTMOST consolidates this multi-model system into one model trained on the full training set, with comparable predictive performance. UTMOST outperforms the official qMOS baseline on the challenge evaluation set and five public MOS predictors on the development set, while remaining competitive on general English and Spanish TTS corpora. On the challenge evaluation set, it also outperforms emotion2vec+ in perceived-emotion classification and predicts listener-rated emotion similarity more accurately than an emotion2vec+-based category-probability proxy. We release UTMOST and the T02 system at https://github.com/sarulab-speech/UTMOST.

</details>

## Control systems

### [Robust and Nonsmooth Control Barrier Functions Based on Captivity-Escape Games](https://arxiv.org/abs/2612.00793)
*Manuel Hess, Janne Bosch, Christopher Bohn et al.* · `eess.SY` · arXiv:2612.00793v1 · relevance 0.21

- **In one sentence**: The paper builds nonsmooth control barrier functions from captivity-escape differential games of kind to represent maximal robust control invariant sets, and pairs them with an optimal-decay CBF-QP for runtime safety filtering.
- **In plain words**: The paper is about keeping a controlled system inside a safe region even when disturbances push against it, and when that safe region has sharp or irregular edges. Existing safety methods assume smooth edges, which makes them overly cautious. The authors use a game-theory framework to describe the largest safe region, write it as a barrier function, and add a real-time safety filter that adjusts how fast the barrier may change without losing safety.
- **Why it matters**: Safety filters for robots and vehicles often give up part of the usable operating region to satisfy smoothness assumptions, so handling nonsmooth boundaries could reduce that conservatism. The text does not report comparative performance numbers beyond a single numerical example, so the practical gain is not yet established.
- **Background needed**: - Control invariant set: a region where, once a system starts inside, a suitable controller keeps it there forever.
- Robust: still holds under bounded unknown disturbances.
- Control barrier function (CBF): a scalar function whose sign separates safe from unsafe states; its rate of change is constrained so the safe region is preserved.
- CBF-quadratic program (QP): a small optimization solved at each instant to pick the control that satisfies the barrier condition while staying close to the desired input.
- Differential game: a model where a controller and a disturbance (adversary) act against each other over time. A "game of kind" asks whether a goal can be achieved at all; a "game of degree" asks how well it can be achieved, with a value function measuring the outcome.
- Nonsmooth boundary: an edge with corners or kinks, where ordinary derivatives do not exist. · level: research-level

<details><summary>Original abstract</summary>

This paper presents a method for constructing control barrier functions (CBFs) that ensure robust control invariance for sets with potentially nonsmooth boundaries. In general, the maximal robust control invariant set of constrained systems exhibits a nonsmooth boundary. However, existing approaches rely on smooth CBFs, which induce conservatism, as invariance can only be ensured for subsets with smooth boundaries. This motivates the use of nonsmooth CBFs that have the potential to capture the maximal robust control invariant set. Therefore, we complement an existing method for constructing robust control invariant sets through a captivity-escape differential game of kind to provide a CBF representation of the resulting set. To enable runtime intervention for safety-critical control, we employ an optimal-decay CBF-quadratic program (QP). The optimal-decay CBF-QP determines an admissible rate of change of the barrier function along the system dynamics online, thereby ensuring feasibility of the optimization problem without compromising invariance. In addition, we propose a CBF construction method that uses nested invariant sets obtained via the game of kind. We show that the resulting barrier function coincides with the value function of the related game of degree under given assumptions. We demonstrate the proposed construction methods in a numerical example and illustrate the effectiveness of the runtime intervention.

</details>

### [Recovery-Aware Energy-Limiting Control Barrier Functions for Input-Constrained Quadrotors](https://arxiv.org/abs/2612.00945)
*WangYang Liu, Shuling Wang* · `eess.SY` · arXiv:2612.00945v1 · relevance 0.15

- **In one sentence**: Budget-CBLF is a two-stage quadratic-program safety filter for quadrotors near thrust and body-rate limits, layering a recovery-aware energy-limiting control barrier function over a lateral control-barrier-Lyapunov function and a vertical high-order CBF, evaluated in PX4/AirSim software-in-the-loop tests under wind fields.
- **In plain words**: Drones flying through narrow corridors can run out of motor power when they brake sideways hard to avoid an obstacle, since tilting the body to steer also reduces the lift available to hold altitude. This paper proposes a control layer that limits how much attitude and rate "energy" the drone uses, temporarily loosens that limit during urgent recoveries, and then tightens it again at a set pace. In simulated tests with wind, the authors report shorter time spent at the safety boundary and less motor saturation than several baseline methods.
- **Why it matters**: Safe flight near actuator limits is a practical problem for drones in gusty or cluttered settings, and the approach trades some actuator effort against safety margin in an explicit way. The evidence is limited to software-in-the-loop simulation with reported percentage improvements; the text does not show real-flight results, so its practical value outside simulation is unconfirmed.
- **Background needed**: - Quadrotor: a drone with four rotors; it controls motion by tilting and changing rotor thrust.
- Control barrier function (CBF): a mathematical "fence" that keeps a system inside a safe region by constraining its commands at each moment.
- Quadratic program (QP): a fast optimization step that picks the closest safe command to the one requested.
- Control-barrier-Lyapunov function (CBLF): a variant combining a safety fence with a stability-driving term.
- High-order CBF (HOCBF): a safety fence for constraints that depend on higher derivatives, such as acceleration.
- Actuator saturation: when motors hit their maximum output and cannot respond further; PWM (pulse-width modulation) is the signal that drives the motors.
- Software-in-the-loop (SITL): testing the flight software against a simulated vehicle and environment, without real hardware flight.
- Linear programming duality and "closed-form conditions": mathematical tools used to derive explicit checkable formulas for when the constraints can be satisfied together. · level: research-level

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
| AI industry news | 41 | 39 | 5 |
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
| Biochemistry | 26 | 23 | 2 |
| Pharmacology and drug discovery | 13 | 11 | 2 |
| Computational and systems biology | 165 | 160 | 2 |
| Neuroscience | 142 | 139 | 2 |
| Genetics and genomics | 44 | 39 | 2 |
| Cell and molecular biology | 69 | 66 | 2 |
| Immunology and microbiology | 84 | 80 | 2 |
| Cancer biology | 40 | 38 | 2 |
| Ecology and evolution | 83 | 78 | 2 |
| Plant biology | 29 | 27 | 2 |
| Bioengineering and synthetic biology | 34 | 30 | 2 |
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
