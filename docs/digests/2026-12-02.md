# Research digest · 2026-12-02
<!-- {% raw %} -->

New papers posted from about 2026-12-01 to 2026-12-02 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[SCapyNetworks: a web server for single-cell transcriptomics data analysis pipeline for inferring gene regulatory networks](https://www.biorxiv.org/content/10.64898/2026.11.30.768344v1)** (Computational and systems biology): Single-cell RNA sequencing measures which genes are active in thousands of individual cells, but turning that raw data into a picture of how genes control one another usually requires many separate tools and programming skill. This paper describes SCapyNetworks, a web platform and downloadable program that bundles the steps from cleaning the data through finding genes that differ between cell groups to estimating the gene regulatory network. The authors present its features, how it is built, and one example use case.
- **[Ramsey theory for trees without amalgamation](https://arxiv.org/abs/2612.00253)** (Combinatorics): This paper is about Ramsey theory, the branch of mathematics that asks what kinds of order must appear inside large structures no matter how they are coloured. The authors work with infinite tree-shaped structures and with two well-known infinite objects, the rational numbers and the Rado graph. The abstract only states that they prove several theorems and give a natural case where a general result still holds under a weaker notion, so the specific findings are not described in the text provided.
- **[CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models](https://arxiv.org/abs/2612.01116)** (AI safety and alignment): Chatbots are trained to refuse harmful requests, but people can try to get around that by rewording the request. This paper tests a new way of rewording: it expresses the same harmful request using local cultural references, symbols, and figures of speech in English, Bengali, Hindi, Marathi, Punjabi, and Urdu. The authors report that this approach weakened the safety behavior of most of the 13 models they tested, with some models refusing very rarely.

## Probability

### [Absorbing Empirical Strata for Interacting Particle Systems](https://arxiv.org/abs/2612.02435)
*Jean-Gabriel Attali* · `math.PR` · arXiv:2612.02435v1 · relevance 0.21

- **In one sentence**: The paper proves that, almost surely, the limiting spatial empirical profiles of finite-spin interacting particle systems evolve under the measure semigroup, yielding absorbing stationary strata, moving tunnels, and historic classes, and applies this to low-temperature 2D Glauber–Ising and voter model dynamics.
- **In plain words**: The paper studies large systems of many small interacting units, such as spins on a grid that flip over time, and asks what the overall spatial pattern of states does in the long run. The authors show that, with probability one, the possible limiting patterns follow a deterministic evolution rule, and that certain sets of patterns act like one-way traps or walls that the system cannot cross at finite times. They illustrate this with the 2D Ising model at low temperature, where the pattern splits into three sectors, and with the voter model.
- **Why it matters**: The work gives a precise, pathwise sense in which some large-scale patterns are dynamically isolated, which matters for understanding metastability and why systems can stay trapped in a phase. The text does not say how far these results extend beyond the two examples given, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Interacting particle system: many units on a lattice, each with a few possible states, updated by local random rules.
- Empirical profile: the observed fraction of each state across space in a large region, as a function of time.
- Measure semigroup: the rule describing how probability distributions over configurations evolve in time.
- Glauber–Ising model: a standard model of magnetism where spins flip at random, with temperature controlling how ordered they are.
- Low temperature and pure phases: below a critical temperature the model tends to settle into mostly-up or mostly-down patterns.
- Voter model: a simple model where each site copies a random neighbour's opinion.
- Absorbing / invariant set: a set of states that, once entered, the dynamics cannot leave (or, for stationary strata, cannot enter from outside at finite time).
- Topological entropy and Ising pressure: measures of how many distinct patterns a system can produce, from dynamical systems and statistical mechanics. · level: research-level

<details><summary>Original abstract</summary>

We prove a pathwise transport principle for spatial empirical profiles of finite-spin interacting particle systems: almost surely, empirical limit sets evolve under the measure semigroup. This yields absorbing stationary strata, moving empirical tunnels, and historic classes. When local observables evolve analytically under the measure semigroup, the associated pathwise macroscopic cores are dynamically isolated: they can neither be entered nor left at finite time. Under finite-time injectivity, this rigidity extends to complete empirical profiles: distinct tunnels cannot merge and stationary strata are dynamically isolated. For low-temperature two-dimensional Glauber--Ising dynamics, this gives three invariant sectors associated with the two pure empirical phases and their complement. The centered sector contains both a stationary coexistence stratum and a nonstationary Bernoulli tunnel which never reaches it at finite time. The centered core is equilibrium-null but has full topological entropy and full Ising pressure. We also obtain absorbing historic regions and analogous confined empirical tunnels for the voter model.

</details>

### [Elephant random walks and fractional Brownian motions](https://arxiv.org/abs/2612.01525)
*Yuzaburo Nakano* · `math.PR` · arXiv:2612.01525v1 · relevance 0.15

- **In one sentence**: The paper gives sufficient conditions under which the scaling limit of nearest-neighbor elephant random walks is a Gaussian Volterra process, and shows that suitably parameterized walks converge to fractional Brownian motion and Riemann–Liouville fractional Brownian motion with Hurst parameter H > 1/2.
- **In plain words**: This paper studies a simple random walk in which each step tends to copy a randomly chosen earlier step, so the walker has a long memory of its past. The authors ask which smooth, random-curve limit such walks approach when zoomed out over long times. They give conditions under which the limit is a known family of Gaussian processes (random curves with bell-curve statistics), and show that with the right parameter choice the limit is fractional Brownian motion, a random path whose correlations decay slowly.
- **Why it matters**: Standard random walks have no lasting memory, so getting a long-memory limit from a simple walk is a useful bridge between discrete models and the continuous processes used in fields like statistics of time series and physics. The text does not say what applications the authors intend beyond this scaling result, so any wider connection is uncertain.
- **Background needed**: - Random walk: a path made of repeated random steps; its long-run zoomed-out shape is often a Brownian motion.
- Elephant random walk: a walk where each new step repeats or reverses a randomly chosen past step, with a parameter controlling how strongly the past is remembered.
- Scaling limit: the continuous random curve obtained by shrinking time and space of a discrete walk.
- Gaussian process: a random curve whose values follow joint bell-curve (normal) distributions.
- Fractional Brownian motion: a Gaussian process with a Hurst parameter H; H > 1/2 means increments are positively correlated, i.e. long-range memory.
- Volterra process: a Gaussian process built as a weighted sum of past noise through a kernel; the Riemann–Liouville version is one such construction. · level: research-level

<details><summary>Original abstract</summary>

We investigate what class of Gaussian processes appears as the scaling limit of nearest-neighbor elephant random walks (ERWs), and consider the problem of how to obtain a long-range memory Gaussian process as the limiting process. We provide a set of sufficient conditions for the scaling limit of nearest-neighbor ERWs to be a Gaussian Volterra process. As an application, we show that nearest-neighbor ERWs with an appropriate choice of parameters scale to a fractional Brownian motion and the Riemann--Liouville fractional Brownian motion with Hurst parameter $H>1/2$.

</details>

## Differential geometry

### [Ricci flow from Reshetnyak surfaces](https://arxiv.org/abs/2612.02291)
*Marco Flaim, Andoni Royo Abrego* · `math.DG` · arXiv:2612.02291v1 · relevance 0.27

- **In one sentence**: The paper proves existence and uniqueness of Ricci flow starting from compact Reshetnyak surfaces (surfaces with bounded integral curvature), extending earlier results for Alexandrov surfaces by combining the Topping–Yin construction with Chen–Li convergence results and an a priori estimate from the monotonicity of the L^1 norm of scalar curvature.
- **In plain words**: The paper studies a way of smoothing out a curved surface over time, called Ricci flow, but starting from a rougher kind of surface that may not be smooth or have well-defined curvature at every point. The authors show that such a flow exists and is unique when the surface is compact and its curvature is bounded in an integral (averaged) sense. The argument builds on existing methods for measure-valued curvature and on a quantity that does not grow along the flow, which gives the key estimate.
- **Why it matters**: It extends the existence theory of Ricci flow from fairly regular surfaces to a broader class that arises as limits of Riemannian surfaces, which is a natural step for the geometric analysis of singular spaces. The text does not claim wider consequences, so its reach beyond this setting is unclear from the abstract alone.
- **Background needed**: - Riemannian surface: a smooth 2D surface with a notion of distance and curvature, like a sphere or torus.
- Ricci flow: an evolution equation that deforms a surface's metric over time, tending to even out its curvature; it is a standard tool in geometry.
- Alexandrov surface: a surface whose curvature is bounded above or below in a synthetic, non-smooth sense.
- Reshetnyak surface: a more general class of surfaces with bounded integral curvature, i.e. curvature measured as a total amount over regions rather than pointwise.
- Radon measure: a generalized way of assigning "amount" (here, curvature) to regions, allowing concentrated or singular contributions.
- Scalar curvature and its L^1 norm: a single number summarizing local curvature, and the total size of its absolute value; the paper uses its monotonicity along the flow as an estimate.
- A priori estimate: a bound derived before knowing the solution exists, used to guarantee existence. · level: research-level

<details><summary>Original abstract</summary>

Reshetnyak surfaces, or Alexandrov surfaces with bounded integral curvature, are a natural generalization of Alexandrov surfaces with curvature bounded below or above, and they arise as limits of Riemannian surfaces with uniformly bounded integral curvature. In this paper, we address the existence and uniqueness of Ricci flow starting from compact Reshetnyak surfaces, thereby extending previous results on Alexandrov surfaces. We combine the construction of Topping--Yin for Ricci flows from general Radon measures with recent convergence results for Reshetnyak surfaces by Chen--Li, and use the monotonicity of the $L^1$ norm of the scalar curvature along Ricci flow to obtain the main a priori estimate.

</details>

### [Morse Index and Multiplicity One in One-Parameter Anisotropic Min--Max Theory](https://arxiv.org/abs/2612.00891)
*Xiaoxiang Jiao, Wenduo Zou* · `math.DG` · arXiv:2612.00891v1 · relevance 0.12

- **In one sentence**: In closed three-dimensional Riemannian manifolds, the paper proves existence of a minimal surface of Morse index at most one for every smooth even elliptic integrand, and for a residual set of integrands, a multiplicity-one two-sided minimal surface of index exactly one realizing the first anisotropic width, via one-parameter min-max with prescribed anisotropic mean curvature.
- **In plain words**: The paper studies special curved surfaces that are "minimal," meaning they are locally as small as possible, in a setting where the cost of area can depend on the direction a surface faces. The authors show that every such setting has at least one such surface that is only barely unstable (Morse index at most one), and that for a generic choice of cost rule the surface found by their sweeping search is a simple, non-repeated one. The text is a technical abstract, so the full details of the arguments are not available here.
- **Why it matters**: Existence and classification of minimal surfaces in three-manifolds is a central topic in geometric analysis, and results about Morse index are a standard route to understanding how many such surfaces must exist. The direction-dependent (anisotropic) setting extends classical results, and the abstract suggests links to min-max methods used elsewhere in geometry; the broader significance beyond this field is not clear from the text.
- **Background needed**: - Riemannian three-manifold: a curved three-dimensional space with a rule for measuring lengths and angles.
- Minimal surface: a surface whose mean curvature is zero, so small deformations do not decrease area to first order (like a soap film).
- Anisotropic integrand: an area-cost rule where the price of a surface depends on its tilt, not just its size.
- Elliptic and even integrand: technical conditions ensuring the cost rule behaves well and is symmetric under flipping a surface's orientation.
- Morse index: the number of independent ways a surface can be deformed to decrease area; index zero means stable, index one means barely unstable.
- Min-max theory: a method that finds surfaces by sweeping a family of shapes across the space and tracking the largest area encountered.
- Multiplicity one: the surface appears once in the min-max sweep, not as several copies stacked together.
- Residual set: a set that is generic in the sense of Baire category, meaning most integrands in a natural sense have the property. · level: research-level

<details><summary>Original abstract</summary>

Let $(M^3,g)$ be a closed Riemannian three-manifold. We prove that every smooth even elliptic integrand $\Phi$ admits a nonempty smooth closed embedded $\Phi$-minimal surface of Morse index at most one. For a residual set of smooth elliptic integrands, we also show that the first anisotropic width is realized by a smooth closed embedded two-sided boundary with multiplicity one and Morse index exactly one. Our proof is based on the min--max theory for prescribed anisotropic mean curvature. We establish compactness theorems for surfaces of bounded Morse index and develop interpolation and deformation results that preserve uniform mass-ratio bounds. We also prove a bumpy integrand theorem and use prescribed anisotropic mean curvature surfaces to obtain multiplicity one. Finally, we establish the exact Morse index by ruling out stability of the surface realizing the first width.

</details>

## Partial differential equations

### [Notes on Eigenvalue Problems Associated with a Wave Equation on Open Domains](https://arxiv.org/abs/2612.01808)
*Jeffrey W. Banks, William D. Henshaw, Ngan Le et al.* · `math.NA` · arXiv:2612.01808v1 · relevance 0.19

- **In one sentence**: This note studies eigenvalue problems for the wave equation on open and truncated domains, including finite difference discretizations, and energy decay bounds that place eigenvalues in a half of the complex plane.
- **In plain words**: The paper looks at the natural "resonant frequencies" of waves spreading out into unbounded space, such as sound or light radiating away from a source, and at how these behave when space is cut off for computer simulation. The text reports that some continuous versions of the problem have no finite eigenvalues, while their discrete computer versions always do. It also gives energy estimates showing that waves in open domains generally lose energy over time.
- **Why it matters**: The eigenvalues matter for whether numerical schemes for the wave equation stay stable, and for the convergence of the WaveHoltz method for Helmholtz problems, according to the text. The link to practical computing is stated in the text, but the note itself is brief and the broader impact is not assessed.
- **Background needed**: - Wave equation: a PDE describing how waves such as sound or light propagate over time.
- Eigenvalue problem: finding special frequencies or modes for which the system's behaviour keeps the same shape, here for the wave operator.
- Open (unbounded) domain: a region extending to infinity; a far-field condition such as the Sommerfeld radiation condition says outgoing waves leave without reflecting back.
- Absorbing/radiation boundary conditions (ABCs/RBCs): artificial edge conditions that let waves exit a truncated computational box.
- Finite difference approximation: replacing derivatives with differences on a grid so a computer can solve the equations.
- Complex plane: eigenvalues can be complex numbers; energy decay restricts where they can lie.
- WaveHoltz: an iterative solver for Helmholtz (steady-wave) problems that uses the wave equation. · level: research-level

<details><summary>Original abstract</summary>

This note contains a brief discussion of eigenvalue problems associated with the wave equation on open domains. These eigenvalue problems play an important role in understanding the stability of numerical schemes for solving the wave equation, as well as the convergence theory of the WaveHoltz algorithm for solving Helmholtz problems. We consider continuous problems on infinite or semi-infinite domains subject to a far-field condition such as the Sommerfeld radiation condition. For numerical simulations, unbounded domains are often truncated using absorbing boundary conditions (ABCs) or radiation boundary conditions (RBCs). Thus, we also consider associated eigenvalue problems for these bounded domains subject to RBCs, and their discrete counterparts using finite difference approximations. Some of the continuous problems are shown to have no finite eigenvalues whereas the discrete versions always have eigenvalues. Energy estimates for the wave equation on domains with open boundaries are also given. These estimates show that the energy generally decays for problems on open domains, and for problems on bounded domains with RBCs. This implies that, in general, the eigenvalues are expected to lie in a certain half of the complex plane.

</details>

### [Partial segregation of arbitrary order: regularity and free boundaries](https://arxiv.org/abs/2612.01239)
*Lorenzo Giaretto, Nicola Soave* · `math.AP` · arXiv:2612.01239v1 · relevance 0.17

- **In one sentence**: This paper studies energy-minimizing configurations of R^d-valued functions under partial segregation constraints (at most k-1 components positive at each point), giving a sharp free-boundary structure theorem for d=k, Hölder regularity results for k=4 in the plane, and new singular and branching behavior for (d,k)=(4,3).
- **In plain words**: The paper concerns several substances (components) spread over a region so that, at every point, only a limited number of them may be present, while the overall arrangement minimizes a smoothness-type energy. It asks how smooth these arrangements must be and what their boundaries between regions look like when more substances and more general rules are allowed. The authors prove a sharp boundary-structure result for the case where the number of components equals the dimension, establish smoothness bounds for four components in the plane, and report that a one-dimensional blow-up limit does not guarantee a regular boundary in one specific case, where they also construct an example with a branching point.
- **Why it matters**: Segregation problems connect pure analysis of minimizers with models of competing populations or phases, so sharp regularity and free-boundary results help clarify when such interfaces are well-behaved. The text shows the specific technical claims (for example, that the four-component case matches the three-component optimal exponent and that a branching point occurs), but the wider applications are not discussed in the excerpt, so its broader impact is uncertain.</why>
<parameter name="background">- Dirichlet energy: a measure of how much a function varies; minimizers are the most "even" configurations satisfying constraints.
- Segregation: different components are pushed apart so they rarely overlap in space; "partial" segregation allows up to k-1 of k components to coexist at a point.
- Hölder regularity with exponent alpha: a quantitative smoothness measure; a larger exponent means smoother functions. The "sharp threshold 3/4" is the best exponent the theory allows here.
- Free boundary: the interface where a component starts or stops being positive.
- Blow-up limit: a zoomed-in view of the configuration near a point, used to classify local behavior.
- Homogeneous profile: a scale-invariant model solution used to test which local behaviors are possible.
- Branching point: a place where an interface splits into several interfaces.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We consider nonnegative $\mathbf{R}^d$-valued configurations minimizing the Dirichlet energy under partial segregation constraints, which allow at most $k-1$ components to be positive at each point. Previous studies of optimal regularity and free-boundary structure have focused on the cases $k=2$ (total segregation) and $d=k=3$ (three-component partial segregation). In this paper, we investigate how more general choices of $d$ and $k$ affect the optimal regularity of minimizing configurations and the structure of their free boundaries, establishing general results and identifying new phenomena in selected cases. For $d=k$, we prove a sharp structure theorem for the free boundary in arbitrary space dimension. For $k=4$ in the plane, we establish H\"older regularity for every exponent below the sharp threshold $3/4$, for all $d\ge4$, and prove $C^{0,3/4}$ regularity when $d=4$. Thus, the four-component problem has the same optimal regularity as the three-component case; the key point is that energy minimality now excludes the homogeneous profile with the lowest admissible degree, in contrast to what happens for $k=2$ or $k=3$. Finally, for $(d,k)=(4,3)$, we show that a one-dimensional blow-up limit does not imply regularity of the free boundary, and describe the possible behaviors at singular points. We also construct an extremal configuration with a branching point, a further new phenomenon in segregation problems.

</details>

## Harmonic analysis

### [Dimension-free estimates for Stein's maximal functions](https://arxiv.org/abs/2612.00719)
*Panwang Wang, Xudong Nie* · `math.CA` · arXiv:2612.00719v1 · relevance 0.25

- **In one sentence**: The paper proves dimension-free L^p bounds for Stein's maximal functions M^α on R^d for 3/2 < p ≤ 2 and Re α > (3−d)/2, with constants that do not depend explicitly on the dimension d ≥ 3.
- **In plain words**: The paper studies a way of averaging a function over spheres of many sizes around each point, and asks whether the size of the resulting bound stays under control as the number of dimensions grows. The authors show that, for a certain range of exponents p and α, the bound holds with a constant that does not depend explicitly on the dimension. The text given is only the abstract, so the methods and any comparison with earlier results are not visible here.
- **Why it matters**: Dimension-free estimates are useful because many problems in analysis become harder in high dimensions, and a bound that does not blow up with the dimension can be applied across all dimensions at once. The connection to other work is not described in the text, so its wider significance is uncertain from this abstract alone.
- **Background needed**: - Maximal function: a tool that takes the largest average of a function over a family of sets (here spheres of varying radius) centered at each point.
- L^p norm: a way of measuring the size of a function; the inequality says the maximal function is no larger than a constant times the original function, measured in L^p.
- Dimension d: the number of coordinates of the space R^d; "dimension-free" means the constant does not grow explicitly with d.
- Stein's maximal function M^α: a fractional-order version of the spherical maximal function, where α is a complex parameter controlling smoothness of the averaging.
- Exponent p: lies in the range 3/2 < p ≤ 2 here; the condition on α depends on d. · level: research-level

<details><summary>Original abstract</summary>

We mainly study the dimension-free $L^p$-inequalities of Stein's maximal functions ${M}^{\alpha}$. We prove that there is a constant $C_{p,\alpha}$ such that $$ \left\|{M}^{\alpha}f\right\|_{L^p(\mathbb{R}^{d})}\leq C_{p,\alpha}\|f\|_{L^p(\mathbb{R}^{d})} $$ for $3/2<p\leq2$, ${\rm{Re}}\,\alpha>\frac{3-d}{2}$, where $C_{p,\alpha}$ is a constant which may depend on $p$ and $\alpha$, but not explicitly on the dimension $d\geq3$.

</details>

### [Sharp logarithmic bounds and endpoint estimates for multilinear rough singular integral operators](https://arxiv.org/abs/2612.01785)
*Xi Cen* · `math.CA` · arXiv:2612.01785v1 · relevance 0.14

- **In one sentence**: The paper settles the remaining logarithmic-power range for mean-zero multilinear rough singular integral operators and their maximal truncations, giving matching upper and lower bounds, plus an L^1 endpoint estimate on the real line that resolves a question posed by Honzík.
- **In plain words**: The paper studies a family of averaging operators from harmonic analysis, which are weighted sums of many function values that take a function in several inputs and produce a new function. It asks how strong the assumptions on the kernel (the weighting pattern) must be, measured by logarithmic factors, for these operators to map function spaces boundedly. The authors show the sharp condition is an L log L size requirement, prove matching lower bounds, and handle an endpoint case with a single L^1 input.
- **Why it matters**: The work pins down exactly how much integrability a kernel needs, closing a question left open by earlier papers in this line. The text does not indicate applications beyond this area of analysis, so its wider significance is unclear from the excerpt.
- **Background needed**: - Singular integral operator: an averaging operator whose kernel is singular at the origin, typically defined as a principal value (a symmetric cut-off limit).
- Rough kernel: a kernel Omega that is only measurable on the sphere, with no smoothness assumed.
- Mean-zero condition: the kernel averages to zero over the sphere, which provides cancellation.
- L log L: a slightly-better-than-L^1 integrability class, where the function times its logarithm is integrable.
- Multilinear operator: takes several functions as inputs; L^p spaces measure size of functions, with Holder-type exponent relation 1/p = sum 1/p_i.
- Maximal truncation: the supremum over cut-off radii of the truncated operator.
- BMO: functions of bounded mean oscillation, a substitute for bounded functions at the endpoint.
- Weak L^p (L^{p,infty}): a looser size notion for functions with controlled distribution.
- Fourier analysis: decomposing functions into frequencies, used to obtain decay estimates. · level: research-level

<details><summary>Original abstract</summary>

We resolve the remaining range of the logarithmic-power question of Dosidis, Park, and Slav\'ikov\'a~\Fullcite[Trans. Amer. Math. Soc., 2026, (1.16)]{DPS}. For arbitrary $m\ge2$ and $d\ge1$, we establish $\prod_{i=1}^m L^{p_i}\to L^p$ estimates for the principal-value multilinear rough singular integral operator $T_\Omega$ and its classical maximal truncation $T_\Omega^{*}$ under the mean-zero condition on $\Omega\in L\log L(\Sph^{md-1})$, where $1<p_i\le\infty$, $1\le p<\infty$, and $1/p=\sum_{i=1}^m1/p_i$. We obtain matching quantitative lower bounds and show that for $p<1$ even weak boundedness can fail for a fixed kernel belonging to every $L(\log L)^A$, $A\ge0$. For a fixed continuous odd kernel, the principal-value and maximal truncated operators fail the bound $(L^\infty)^m\to\BMO$. We also resolve the single-$L^1$ problem for these operators posed by Honz\'ik~\Fullcite[2026, Section~5]{Honzik} on the real line, establishing $L^1\times\prod_{i=2}^m L^{p_i}\to L^{p,\infty}$ for bounded mean-zero kernels with $1<p_i\le\infty$ $(i\ge2)$ and $1/p=1+\sum_{i=2}^m1/p_i$. At $p=1$, the sharp condition is again $L\log L$. Radial square-function averaging and local Fourier decay reduce the frequency sum to one logarithm. For the weak endpoint, cancellation-weighted logarithmic Fourier sampling combines modes of equal total frequency to obtain summable decay away from the bad intervals.

</details>

## Complex analysis

### [Face-Constraint Independence, a Hall Criterion, and the Combinatorial Immersion C_{g-1} -> C_g for Hyperelliptic Surfaces of Arbitrary Genus](https://arxiv.org/abs/2612.02288)
*Armando Rodado Amaris* · `math.GT` · arXiv:2612.02288v1 · relevance 0.11

- **In one sentence**: The paper extends Delaunay realizability of hyperelliptic Riemann surfaces from genus two to all genera g >= 2, reducing realizability of planar dual graphs to a strict Hall-type matching condition and constructing a combinatorial immersion between successive genus cell decompositions.
- **In plain words**: The paper studies which combinatorial patterns can be realized as shapes of hyperelliptic surfaces, a special family of curved two-dimensional surfaces with symmetry, and extends an earlier genus-two theory to surfaces of any genus. The author reports that the question reduces to checking a matching condition on a graph, and that the resulting cell decomposition of the space of such surfaces is computed for genus 2 and 3. The abstract also says some parts were checked in the Lean 4 proof assistant, but the text itself gives no further detail on how.
- **Why it matters**: The paper gives a general criterion that is claimed to hold in every genus and recovers known orbifold Euler characteristics in genus 2 and 3, which makes it a concrete check on the theory. Its link to wider areas such as moduli spaces of curves is plausible from the subject matter, but the text does not spell out broader consequences, so the significance beyond this specialist setting is unclear.</even>
<parameter name="background">- Riemann surface: a one-dimensional complex space, viewed as a curved surface, with a notion of angle.
- Hyperelliptic surface: a surface with a two-to-one map onto a sphere; its branch points are the Weierstrass points.
- Delaunay decomposition: a way of cutting a surface into triangles or polygons with circumscribed circles, as in planar Delaunay triangulations.
- Realizability: whether a given combinatorial graph actually arises as such a decomposition of some surface.
- Fractional perfect matching and Hall's condition: graph-theory tools for pairing up vertices or edges with weights; Berge's theorem concerns regularizable graphs.
- Moduli space / orbifold Euler characteristic: a count-like invariant of the space of all such surfaces, adjusted for symmetries.
- Lean 4: an interactive theorem prover used to machine-check proofs.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

We extend the Delaunay realizability theory of hyperelliptic Riemann surfaces, developed in genus two in the author's thesis and in companion papers, to every genus g >= 2. The Weierstrass points of a hyperelliptic surface of genus g give a Delaunay decomposition of the quotient sphere, which has 2g+2 cone points of angle pi; it is dual to a planar graph G, and its realizability is governed by Springborn's circle-pattern system. We prove: (i) the face inequalities of this system follow from the vertex equations and positivity, by one Euler-characteristic argument valid in every genus and at every level of degeneracy; (ii) hence G is realizable if and only if its dual triangulation has a strictly positive fractional perfect matching, which by Berge's theorem on regularizable graphs is a strict Hall condition, with a bipartite exception exactly at the degenerate levels where all vertex degrees are even; (iii) a realization theorem identifying the solutions with the Delaunay decompositions of hyperelliptic surfaces with respect to their Weierstrass points, and a homeomorphism between the solution polytope and the realization space; (iv) a combinatorial immersion C_{g-1} -> C_g by chord insertion, with an exact criterion, through a demand-weighted Hall theorem, for which chords lift a realizable solution; and (v) a parity criterion for one-step vertex expansions: the graphs with no realizable expansion are exactly the realizable 4-regular ones, which generalizes the exceptional graph CE(160) of the thesis. A computation of the resulting cell decomposition of the hyperelliptic locus in genus 2 and 3 recovers the orbifold Euler characteristics -1/240 and -1/672 and the rational cohomology. The genus-2 and genus-3 instances of the counting lemma and of the Hall criterion are verified in Lean 4.

</details>

### [Cyclic functions in polydiscs and balls via free polynomials and Fourier spectral smoothness](https://arxiv.org/abs/2612.00397)
*Evgeny Abakumov, Nikolai Nikolski* · `math.FA` · arXiv:2612.00397v1 · relevance 0.10

- **In one sentence**: The paper studies cyclicity (whether a function's multiples by polynomials can approximate 1) in Banach spaces of holomorphic functions on Reinhardt domains, using free polynomials, Fourier spectra, and weighted Drury–Arveson spaces on ℓ^{p'}-balls.
- **In plain words**: The paper asks when a complex-valued function on a special multidimensional region is "cyclic," meaning that its multiples by polynomials can get arbitrarily close to the constant function 1. It shows that, for a product of certain "free" functions, having no zeros in the region is enough for this property in suitable function spaces. It also studies a second family of spaces on balls, where a one-variable reduction gives a clean criterion: the function is cyclic exactly when it has no zeros on the closed ball.
- **Why it matters**: Cyclicity is a basic question about which functions generate a whole space, and the paper sharpens when "no zeros" suffices, which is a useful kind of answer. The text does not indicate wider applications beyond function theory and operator theory on these spaces, so its reach outside that area is uncertain.
- **Background needed**: - Holomorphic function: a complex-differentiable function of one or several complex variables, often written as a power series.
- Reinhardt domain: a region in complex space that is unchanged when each coordinate is rotated independently; polydiscs and ℓ^p-balls are examples.
- Cyclic function: a function f such that the closure of {p·f : p a polynomial} is the whole space; intuitively, f "generates" the space.
- Banach space: a complete normed vector space; ℓ^p spaces are sequence spaces with a p-norm.
- Zeros: points where a function equals zero; non-vanishing means it has none in the region.
- Hardy and Bergman spaces: standard spaces of holomorphic functions defined by integral or boundary-growth conditions.
- Drury–Arveson space: a space of holomorphic functions on the ball with a specific kernel, central in multivariable operator theory.
- Banach algebra: a Banach space closed under multiplication with a norm compatible with it. · level: research-level

<details><summary>Original abstract</summary>

We study cyclicity in Banach spaces $BX$ of holomorphic functions on Reinhardt domains, obtained as Fourier--Bohr transforms of invariant sequence lattices $X$. Our framework extends beyond the Hilbert space setting and includes weighted $\ell^p$ spaces for arbitrary $p$. Non-vanishing in the domain is a necessary condition for cyclicity. In the first part, we introduce the Wiener algebra $W(\Omega)$ of absolutely bounded power series over a complete Reinhardt domain $\Omega \subset \mathbb{C}^N$ and show that, unlike the classical case of the polydisc $\mathbb{D}^N$, it is non-separable for domains with strictly convex modulus image (e.g. $\ell^p$-balls, $1<p<\infty$); this is why we work with its polynomially generated subalgebra $W_0(\Omega)$. We define free functions and free polynomials, characterize free polynomials in terms of the Fourier spectrum and the arguments of the coefficients, and discuss the dependence of this property on $\Omega$. We prove that for a finite product of free functions non-vanishing in $\Omega$ is also sufficient for the weak cyclicity in $W(\Omega)$, and hence for the norm cyclicity in reflexive spaces $BX \supset W_0(\Omega)$, in particular in weighted Hardy-type spaces of the polydisc. In the second part, we consider the weighted Drury--Arveson spaces $\mathfrak{D}^p_s$ on $\ell^{p'}$-balls and their ``spectral subalgebras'' generated by monomials from a restricted subgroup of $\mathbb{Z}_+^N$. In the one-generator case, we identify such a subalgebra with a one-variable weighted space and obtain an explicit range of parameters in which it is a Banach algebra of functions extending continuously to the boundary, so that a function is cyclic if and only if it has no zeros on the closed ball. The same reduction transfers known results on Bergman, Dirichlet and Korenblum-type spaces of the disc to subspaces of $\mathfrak{D}^p_s$.

</details>

## Operator algebras and spectral theory

### [Cotype $2$ for Hardy quotients of noncommutative $L^1$-spaces](https://arxiv.org/abs/2612.01294)
*Yi Gao, Jinghao Huang, Ran Xu et al.* · `math.OA` · arXiv:2612.01294v1 · relevance 0.26

- **In one sentence**: The paper proves that Hardy quotients L^1(M)/H^1(M) attached to any subdiagonal algebra in an arbitrary von Neumann algebra M have cotype 2, answering questions of Randrianantoanina (1998) and Pisier and Xu (2003).
- **In plain words**: This work is about a space of "noncommutative" measurable quantities, built from operators on a quantum-style setting, and a specific structural property of it called cotype 2. Cotype describes how far apart certain combinations of vectors must be on average, and the paper shows this property holds for these quotient spaces in full generality. The result settles two questions that earlier researchers had posed.
- **Why it matters**: Two specific open questions from the literature are resolved, so the result matters to people working on noncommutative function spaces and Hardy spaces. The abstract does not say what applications beyond this area it may have, so I cannot judge that.
- **Background needed**: - Von Neumann algebra: a large algebra of bounded operators on a Hilbert space, the standard setting for noncommutative (quantum) measure theory.
- Noncommutative L^1-space: a generalization of the familiar space of integrable functions, where functions are replaced by operators and the order of multiplication matters.
- Subdiagonal algebra: a subalgebra with a special triangular-type structure, generalizing the analytic functions (Hardy spaces) in classical analysis.
- Hardy space H^1 and the quotient L^1/H^1: the space of integrable functions modulo the analytic ones; a central object in function theory.
- Cotype: a Banach-space property measuring how "spread out" random sign sums are; cotype 2 is a fairly strong, well-behaved case.
- Banach space: a complete normed vector space, the basic setting for this kind of analysis. · level: research-level

<details><summary>Original abstract</summary>

We prove that for every subdiagonal algebra in an arbitrary von Neumann algebra $M$, the associated Hardy quotient $L^1(M)/H^1(M)$ has cotype $2$. This answers questions posed by Randrianantoanina (1998) and by Pisier and Xu (2003).

</details>

### [Solidity and ultrapowers of tracial von Neumann algebras](https://arxiv.org/abs/2612.01201)
*Xinyan Cao* · `math.OA` · arXiv:2612.01201v1 · relevance 0.22

- **In one sentence**: The paper studies solidity and semisolidity of II_1 factors and tracial von Neumann algebras, relating them to their ultrapowers, and proves results on unitary orbits, spectral gap of subfactors, and a non-solid example.
- **In plain words**: This paper is about a classification-style question in the theory of operator algebras, which are infinite-dimensional analogues of matrix algebras that model quantum systems. The authors ask when such an algebra is "solid," meaning its large sub-pieces are well-behaved, and they test whether this property is preserved when you pass to an ultrapower, a limit construction built from a free ultrafilter. They prove several equivalences and structural statements, and they also build a specific example of an algebra that is not solid but still has a certain rigidity property inside its corners.
- **Why it matters**: Solidity is a central notion for recognizing and distinguishing von Neumann algebras, so equivalences that reduce it to a question about ultrapowers make the notion easier to check. The text does not say how these results will be used beyond the stated theorems, so broader significance is uncertain.
- **Background needed**: - Von Neumann algebra: a closed algebra of bounded operators on a Hilbert space, the basic object of operator algebra theory.
- II_1 factor: a von Neumann algebra with trivial centre that has a finite trace (a normalized way of measuring size) and no minimal projections.
- Tracial von Neumann algebra: a von Neumann algebra equipped with a faithful normalized trace.
- Amenable / nonamenable: a roughly "averageable" or "tame" versus "wild" property of the algebra.
- Solid / semisolid: properties saying that the relative commutant of a diffuse subalgebra is amenable, in a strong sense.
- Ultrapower: a limit construction along a free ultrafilter on the natural numbers, used to build new algebras from a sequence of algebras.
- Spectral gap (weak): a rigidity property for subalgebras, here stated for nonamenable subfactors of solid factors. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we first prove that a type $\mathrm{II}_1$ factor is solid if and only if it is $\omega$-solid for any free ultrafilter $\omega$ on $\N$. We also prove that semisolidity and $\omega$-semisolidity are equivalent for tracial von Neumann algebras. Among $\mathrm{II}_1$ factors with separable predual, we show that unitary orbits of embeddings of nonamenable factors into solid factors are closed in the pointwise $\|\cdot\|_2$-topology and that every unital nonamenable subfactor of a solid factor has weak spectral gap. Finally, we construct a non-solid type $\mathrm{II}_1$ factor $M$ such that for every nonzero projection $p\in M$, each irreducible nonamenable subfactor of $pMp$ remains irreducible in $(pMp)^\omega$.

</details>

## Algebra

### [Stable wildness and tame quotients of free metabelian Lie algebras](https://arxiv.org/abs/2612.01590)
*Alexei G. Miasnikov, Ivan P. Shestakov* · `math.RA` · arXiv:2612.01590v1 · relevance 0.17

- **In one sentence**: The paper defines a GL(V)-equivariant invariant ω from IA automorphisms of the free metabelian Lie algebra M_n into Λ²V, uses it to detect stably wild automorphisms, and identifies the quotient of IA automorphisms by tame ones (for n≥5) with Λ²V.
- **In plain words**: The paper studies a class of symmetry-like transformations of a particular algebraic structure built from n generators, asking which of them can be built from simple elementary steps ("tame") and which cannot. The author attaches to each transformation an invariant, a kind of obstruction value living in a fixed vector space, and shows it vanishes on the simple ones. Using this, the paper shows that certain specific transformations, including a cubic example and an exponential-type example, are wild, and that for n at least 5 the non-tame part is exactly described by this invariant.
- **Why it matters**: The question of which automorphisms are tame is a classical open problem in algebra, related to the analogous problem for polynomial maps and free groups. The paper gives a concrete invariant that separates tame from wild cases and claims complete answers in some ranks; its significance depends on how these results are received by specialists, and the text alone does not show its wider connections.
- **Background needed**: - Free Lie algebra: algebra of bracketed words in generators, with the bracket [x,y] = xy - yx.
- Metabelian: the commutator of commutators is zero, so the algebra is "two levels" of commutation deep.
- Automorphism: a structure-preserving reshuffling of the generators back into the algebra.
- IA automorphism: one that acts trivially on the abelianized quotient V = M_n/M_n'.
- Tame vs. wild: tame automorphisms are compositions of elementary triangular steps; wild ones are not.
- Stably tame: remains tame after adding extra free generators.
- Equivariant homomorphism: a map that respects the symmetry action of GL(V).
- Exterior square Λ²V: a vector space of antisymmetric pairs of basis vectors.
- Fox calculus and K_1: algebraic tools for tracking how words change under substitution. · level: research-level

<details><summary>Original abstract</summary>

Let $M_n$ be the free metabelian Lie algebra of rank $n$ over a field $F$, and let $V=M_n/M_n'$. To every IA automorphism $\varphi$ of $M_n$ we attach an element $\omega(\varphi)\in\Lambda_F^2V$: the trace of a relative $K_1$ class of a noncommutative Fox Jacobian whose coefficient algebra has square-zero commutator ideal. The map $\omega$ is a $GL(V)$-equivariant homomorphism, vanishes on tame automorphisms, and is compatible with adjoining free generators. Consequently the cubic Chein automorphism $w\mapsto w+[[t,z],w]$, fixing the other free generators, is stably wild for every $n\geq 3$, and so is the four-variable Lie analogue of Anick's automorphism. An exponential automorphism $exp(\operatorname{ad}m)$ has invariant $-(n-1)m_2$, where $m_2$ is the quadratic component of $m$. For $n\geq 5$, explicit finite commutator identities together with Umirbaev's generation theorem show that $\omega$ identifies the quotient of IA automorphisms by tame IA automorphisms with $(\Lambda_F^2V,+)$; in particular, $exp(\operatorname{ad}m)$ is then tame exactly when $(n-1)m_2=0$. In every rank, an automorphism is stably tame if and only if $\omega$ vanishes on its IA part; for $n\geq 5$ every primitive element of $M_n$ is tame, whereas some primitive systems of $n-1$ elements are not. For free Lie algebras and free metabelian groups the analogous invariants vanish identically, and $\omega$ obstructs lifting automorphisms of $M_n$ already to the free solvable Lie algebra of derived length three; for $n\geq 5$, an automorphism of $M_n$ lifts to that algebra if and only if it is tame. Finally, for $n\geq 4$ we approximate the cubic Chein automorphism to every finite degree by words of eight elementary automorphisms, all fixing $t$ and $z$. All results hold over arbitrary fields.

</details>

### [Brauer's problem 21](https://arxiv.org/abs/2612.02126)
*Xiang Fan* · `math.GR` · arXiv:2612.02126v1 · relevance 0.14

- **In one sentence**: The paper gives an explicit bound on the order of defect groups of a finite group block in terms of its number of ordinary irreducible characters (answering Brauer's Problem 21), and proves the Héthelyi–Külshammer conjecture for primes p ≥ 14401.
- **In plain words**: This is about the representation theory of finite groups, which are collections of symmetries with a well-defined multiplication. For each prime number p, such a group splits into pieces called blocks, and each block has a "defect group" that measures how much of the group's p-structure it carries. The paper shows that the size of this defect group is limited by how many basic building blocks of symmetry (irreducible characters) the block contains, and it confirms a related conjectured lower bound for large primes.
- **Why it matters**: Brauer's problems are a long-standing list of open questions that shape modular representation theory, so resolving one with an explicit bound is a substantive step. The text does not say what wider applications it has, and the proof's dependence on large primes (p ≥ 14401) means the conjecture is only established in that range.
- **Background needed**: - Finite group: a group with finitely many elements, such as the symmetries of a polyhedron or permutations of a set.
- Prime p and modular representation theory: studying how a group acts on vector spaces over fields whose characteristic is p.
- Block: an indecomposable piece of the group algebra, grouping together characters that are linked modulo p.
- Defect group: a p-subgroup attached to a block that measures its p-part; its order is the quantity being bounded.
- Ordinary irreducible character: a basic "trace-type" invariant of a group's linear representations, the count of which is the bound's input.
- Héthelyi–Külshammer conjecture: a lower bound on how many irreducible characters a block must contain, in terms of p.
- Quasisimple groups and primitive linear groups: standard building blocks in the classification of finite groups, used as tools in the proof. · level: research-level

<details><summary>Original abstract</summary>

For a block of a finite group, we bound the order of its defect groups explicitly in terms of the number of its ordinary irreducible characters, answering Brauer's Problem~21. We also establish the H\'ethelyi--K\"ulshammer conjecture for $p\geqslant14401$: every $p$-block of positive defect contains at least $2\sqrt{p-1}$ ordinary irreducible characters. The proof uses primitive linear groups and blocks of quasisimple groups.

</details>

## Representation theory

### [On the structure of simple and Verma modules for the tetrahedron small quantum group](https://arxiv.org/abs/2612.00259)
*Juan David Ferreira, Agust\'in Garc\'ia Iglesias* · `math.QA` · arXiv:2612.00259v1 · relevance 0.16

- **In one sentence**: The paper computes simple and Verma module structure, graded characters, and blocks for the small quantum group of the tetrahedron rack (built from a 72-dimensional Nichols algebra over F_4 ⋊ C_6), and shows a weight permutation comes from a braided autoequivalence.
- **In plain words**: This paper studies the building blocks of a particular algebraic structure, a "small quantum group" linked to a finite geometric pattern called the tetrahedron rack. The authors work out the sizes and symmetry patterns of its 56 basic building blocks (simple modules) and how the larger standard building blocks (Verma modules) break into them. They also show that a certain rearrangement of labels on these blocks is induced by a structure-preserving symmetry of the surrounding category.
- **Why it matters**: The text reports explicit computations for one concrete, fairly large example, and it says the computational method and GAP code are meant to be reused on other examples. Its link to broader topics (such as braided categories and Hopf algebra classification) is only indicated by the abstract, so the wider significance is not established from the text alone.
- **Background needed**: - Representation theory: studying an algebra by how it acts on vector spaces; a "simple module" is an irreducible building block, and a "Verma module" is a standard larger one.
- Hopf algebras and quantum groups: algebraic structures generalizing symmetry groups; "small quantum group" is a finite-dimensional version tied to a root-of-unity parameter.
- Nichols algebras and racks: a rack is a set with a self-compatible operation (here the tetrahedron), and a Nichols algebra is a graded algebra attached to it.
- Characters and Hilbert series: generating functions that record dimensions of the graded pieces of a module; "palindromic" means the sequence reads the same forwards and backwards.
- Blocks: groups of modules that cannot be separated from one another within the category.
- Braided autoequivalence: a self-map of a braided monoidal category that preserves its structure.
- GAP: a computer algebra system used for the computations. · level: research-level

<details><summary>Original abstract</summary>

We study the irreducible representations of the small quantum group attached to the tetrahedron rack, namely the Drinfeld double of the bosonization of the $72$-dimensional Nichols algebra $\mathfrak{B}(\operatorname{Aff}(4,\omega),-1)$ over $G=\mathbb{F}_4\rtimes C_6$. We compute the dimensions, Hilbert series and graded characters of its $56$ simple modules and show that all the Hilbert series are palindromic. We express the characters of the Verma modules as $\mathbb{Z}_{\ge0}[q^{-1}]$-combinations of shifted irreducible characters, which yields the blocks of the representation category. Finally, we show that the permutation of the weights sending the top weight of each simple module to its bottom weight is induced by a braided autoequivalence of the category of $\mathrm{D}(\Bbbk G)$-modules. Along the way we survey the algebraic framework, propose a systematic approach to these computations, and provide GAP algorithms that can be applied to other examples.

</details>

### [Classification of spherical nilcones](https://arxiv.org/abs/2612.01908)
*Eric Yen-Yo Chen* · `math.RT` · arXiv:2612.01908v1 · relevance 0.10

- **In one sentence**: The paper determines exactly when the nilcone of an irreducible representation V of G' · G_m (G' semisimple over C) is a spherical G-variety, motivated by automorphic period computations in relative Langlands duality.
- **In plain words**: The paper studies a geometric shape, the "nilcone," built from a symmetry group acting on a space of vectors. It asks for which symmetry setups this shape has a particularly tidy structure, called "spherical," where a single symmetry-driven orbit is dense. The text states that the authors give a complete answer to this question.
- **Why it matters**: The question is motivated by automorphic period computations in relative Langlands duality, a large program connecting number theory and representation theory. The abstract alone does not show how the classification will be used there, so that connection should be treated as the authors' motivation rather than a demonstrated result.
- **Background needed**: - Representation theory: a group acting on a vector space by linear maps, and irreducible representations as its building blocks.
- Semisimple group: a group with no nontrivial solvable normal part; a broad class including most classical symmetry groups.
- Nilcone: the set of vectors in V whose invariants (polynomial functions invariant under the group) all vanish; a cone of "nilpotent" elements.
- G_m: the multiplicative group of nonzero scalars, here acting by scaling.
- Spherical variety: a space with a group action containing an open orbit of a Borel subgroup (a maximal solvable subgroup), so the geometry is controlled by a small amount of data.
- Relative Langlands duality and automorphic periods: advanced number-theory frameworks; only the motivation is given in the text. · level: research-level

<details><summary>Original abstract</summary>

Let $G'$ be a semisimple group over $\mathbf{C}$, $V$ an irreducible representation of $G'$, and $G = G' \cdot \mathbf{G}_m$, with $\mathbf{G}_m$ acting on $V$ by scalars. Motivated by automorphic period computations in relative Langlands duality, we determine when the nilcone $\mathcal{N}(V)$ is a spherical $G$-variety.

</details>

## Number theory

### [Moments of the number of integral points on quadratic twists of elliptic curves](https://arxiv.org/abs/2612.01601)
*Seokhyun Choi* · `math.NT` · arXiv:2612.01601v1 · relevance 0.21

- **In one sentence**: The paper studies moments of the number of integral points on quadratic twists of a fixed elliptic curve over Q, proving that the analytic rank one contribution to each fixed moment tends to zero, unconditionally when rational 2-torsion is excluded and under Goldfeld's conjecture for the full family.
- **In plain words**: The paper looks at a family of curves built from one fixed elliptic curve by rescaling it with a number D, and asks how many whole-number solutions these curves have on average. It shows that a particular part of those averages, the part coming from curves whose rank is one (a measure of how many independent rational solutions they have), shrinks to zero as the family grows. The authors also estimate averages where the solutions are counted only within chosen size ranges.
- **Why it matters**: Counting points on families of curves is a central question in number theory, and results about averages over whole families tell us what typical members look like. The text does not say how far the result reaches beyond this specific setting, so its wider significance is uncertain.
- **Background needed**: - Elliptic curve: a smooth cubic curve y^2 = x^3 + Ax + B, whose rational points form a group.
- Integral points: points whose coordinates are both whole numbers.
- Quadratic twist: a related curve obtained by rescaling the equation with a number D; here E_D uses D^2 and D^3.
- Rank: the number of independent rational points of infinite order; rank one means exactly one such independent direction.
- Analytic rank: a value read off from an L-function, which is conjectured to equal the true rank.
- Moments: averages of a quantity raised to a fixed power (first moment is the mean, second is related to variance).
- Goldfeld's conjecture: a conjecture that in quadratic twist families, almost all curves have rank 0 or 1.
- 2-torsion: points of order two on the curve; these are excluded in the main unconditional result. · level: research-level

<details><summary>Original abstract</summary>

We study moments of the number of integral points on the quadratic twists $E_D : y^2=x^3+D^2Ax+D^3B$ of a fixed elliptic curve $E:y^2=x^3+Ax+B$ over $\mathbb{Q}$. Excluding rational $2$-torsion points, we prove that the analytic rank one contribution to every fixed moment tends to zero. Under Goldfeld's conjecture, we prove the same conclusion over the full family. We also estimate moments of the number of integral points in prescribed height ranges.

</details>

### [L-functions from nothing](https://arxiv.org/abs/2612.02193)
*Andrew R. Booker, Andrew V. Sutherland* · `math.NT` · arXiv:2612.02193v1 · relevance 0.17

- **In one sentence**: The paper refines the Farmer–Koutsoliotas–Lemurell method for enumerating L-functions of abelian surfaces over Q with small conductor, giving a complete list up to conductor 1500 under standard conjectures and partial results up to 3125, and proves there are exactly two isogeny classes of modular abelian surfaces with good reduction outside {7}.
- **In plain words**: The paper is about cataloguing a specific family of mathematical objects, called L-functions, that are linked to two-dimensional shapes defined by polynomial equations with rational coefficients. The authors improve an existing computer-based search method and use it to list all such objects whose "conductor" (a number that measures how much the object's arithmetic is tangled up with prime numbers) is at most 1500, with partial lists going up to 3125. From this they state a specific result: exactly two classes of these surfaces have good behaviour everywhere except at the prime 7.
- **Why it matters**: Lists like this test and organise conjectures that connect number theory with geometry, and they give concrete examples for researchers to check. The text does not say what wider consequences the work has, so its significance beyond this catalogue is unclear from the abstract alone.
- **Background needed**: - Q means the rational numbers (fractions).
- An abelian surface is a two-dimensional geometric object (a surface with a group structure) defined by equations with rational coefficients.
- An L-function is an infinite series built from counting solutions to equations modulo primes; it encodes arithmetic information about the object.
- The conductor is an integer measuring how "bad" the object is at primes; small conductor means few bad primes.
- Good reduction at a prime means the object still behaves well when reduced modulo that prime.
- Isogeny classes group objects that are closely related by maps preserving their structure.
- Modular means the L-function comes from a modular form, a highly symmetric function on the complex plane.
- "Subject to standard conjectures" means the complete enumeration relies on widely expected but unproven statements. · level: research-level

<details><summary>Original abstract</summary>

We make several improvements to the method of Farmer, Koutsoliotas, and Lemurell for enumerating L-functions associated to abelian surfaces over Q of small conductor. Subject to standard conjectures, we provide a complete enumeration for all conductors N <= 1500, and partial results for some N as large as 3125. In particular, we prove that there are exactly two isogeny classes of modular abelian surfaces with good reduction outside of {7}.

</details>

## Algebraic geometry

### [Finite generation of Cox rings of Kontsevich spaces of rational quartics](https://arxiv.org/abs/2612.02266)
*Alex Massarenti* · `math.AG` · arXiv:2612.02266v1 · relevance 0.20

- **In one sentence**: The paper proves that the Cox ring of the Kontsevich moduli space of degree-4 rational curves in P^r is finitely generated for every r ≥ 1, by showing these spaces are of Fano type (Mori dream spaces with log terminal total coordinate spaces).
- **In plain words**: The paper studies a geometric space whose points parametrize rational curves of degree 4 sitting inside projective space of dimension r. It asks whether a certain algebraic object built from the space, its Cox ring, can be described by finitely many generators. The authors show that it can, for every dimension r, by proving the space has a "Fano type" structure.
- **Why it matters**: Finite generation of Cox rings is a sign that a space is well-behaved enough to be studied through tools like toric-style combinatorics and birational geometry. The text does not say more about wider applications, so the broader significance is uncertain from this abstract alone.
- **Background needed**: - Projective space P^r: the space of lines, planes and higher-dimensional analogues of the ordinary plane, viewed through homogeneous coordinates.
- Kontsevich moduli space M̄_{0,0}(P^r, d): a compactified space parametrizing rational curves of degree d in P^r (here d = 4).
- Cox ring: a graded algebra recording all the sections of line bundles on a variety; it encodes its birational geometry.
- Finite generation: the ring can be built from finitely many elements, which is a strong structural property.
- Mori dream space: a variety whose birational models behave nicely, guaranteed when its Cox ring is finitely generated.
- Fano type and log terminal singularities: conditions on the variety's singularities and canonical divisor that imply the Cox ring is finitely generated. · level: research-level

<details><summary>Original abstract</summary>

We prove that the Cox ring of the Kontsevich moduli space $\overline M_{0,0}(\mathbb{P}^r,4)$ is finitely generated for every $r\ge1$. More precisely, these spaces are of Fano type; that is, they are Mori dream spaces and their total coordinate spaces have log terminal singularities.

</details>

### [The categorical Hilbert square and the two double EPW sextics of a Gushel-Mukai fourfold](https://arxiv.org/abs/2612.00526)
*Lucas Li Bassi* · `math.AG` · arXiv:2612.00526v1 · relevance 0.17

- **In one sentence**: The paper shows that the derived category of each smooth double EPW sextic attached to an ordinary Gushel-Mukai fourfold is equivalent to the categorical Hilbert square of the fourfold's Kuznetsov component, realizes these covers as moduli spaces of stable objects, and constructs untwisted Fourier-Mukai equivalences between such moduli spaces and the categorical Hilbert square.
- **In plain words**: The paper studies a four-dimensional geometric shape (a Gushel-Mukai fourfold) that carries two associated "double cover" shapes, called double EPW sextics. The authors show these associated shapes can be described through a kind of hidden algebraic structure built from the fourfold, and that they can be rebuilt as spaces of stable objects, which are well-behaved mathematical building blocks. They also find that for some special fourfolds, the two smooth covers are linked by a transformation that is not the one previously known.
- **Why it matters**: Equivalences between derived categories tell mathematicians when two very different-looking geometric objects carry the same underlying information, which is a central theme in modern algebraic geometry and its links to string theory and mirror symmetry. The abstract's claim that one equivalence cannot come from a vector bundle in degree zero, unlike the known rank-eight transform, is the specific point of novelty; the wider significance is not stated in the text.
- **Background needed**: - Gushel-Mukai fourfold: a special smooth four-dimensional variety inside projective space, defined by polynomial equations.
- Double EPW sextic: a related 4-dimensional variety that double-covers a certain sextic-type space; each fourfold has two of them here.
- Derived category: a richer bookkeeping of a space's sheaves and their relations, where two spaces with equivalent derived categories share much structure.
- Kuznetsov component: a piece of the derived category of a Fano fourfold that is often a natural "non-trivial" part to study.
- Categorical Hilbert square: a construction built from a category that mimics the symmetric square of a space.
- Moduli space of stable objects: a parameter space of well-behaved objects (such as sheaves) with a chosen stability condition.
- Fourier-Mukai equivalence: a standard kind of transform between derived categories, given by a kernel object; "untwisted" means no Brauer-type twist is involved.
- Mukai vector and stability condition: algebraic invariants and a selection criterion used to define the moduli spaces. · level: research-level

<details><summary>Original abstract</summary>

A smooth ordinary complex Gushel-Mukai fourfold determines two double EPW sextics. We show that the derived category of each smooth cover is equivalent to the categorical Hilbert square of the Kuznetsov component of the fourfold. We realize each such cover, with its hyperplane polarization, as a moduli space of stable objects. When both covers are smooth, the same stability condition realizes both. More generally, for every primitive algebraic Mukai class v of square two and every v-generic stability condition in the distinguished component, we construct an untwisted Fourier-Mukai equivalence from the derived category of the moduli space to the categorical Hilbert square. It sends the ideal of each point to the determinant-normalized equivariant square of the corresponding stable object. For some fourfolds of discriminant twenty, a suitable choice of stability condition and phase lifts gives an equivalence between the smooth covers that admits no vector bundle kernel in degree zero and hence differs from the known rank-eight transform.

</details>

## Topology

### [Decomposing Persistence Modules Efficiently in Theory and Practice](https://arxiv.org/abs/2612.00575)
*Tamal K. Dey, Maksim Lavrenko* · `math.AT` · arXiv:2612.00575v1 · relevance 0.20

- **In one sentence**: The paper gives polynomial-time preprocessing that splits finitely generated persistence modules into smaller pieces, then applies the AIDA decomposition algorithm to the reduced pieces, and reports severalfold speedups over the state-of-the-art software on typical TDA inputs.
- **In plain words**: The paper studies how to break a complicated mathematical object, called a persistence module, into its simplest building blocks. Such objects arise when researchers analyse the shape of data across many scales. The authors add steps that first split the input into smaller parts and simplify each part, so that a faster existing method can finish the job, and they report that this combined pipeline runs several times faster than the current best software in their experiments.
- **Why it matters**: Faster decomposition matters for topological data analysis, where large inputs make existing general-purpose tools slow. The text reports speedups only on the authors' experiments, so the practical impact beyond those tests is not established.
- **Background needed**: - Persistence module: an algebraic object recording how topological features of data appear and disappear across a growing scale parameter.
- Finitely generated module: one described by a finite set of generators and relations, which is the "presentation" the input comes from.
- Indecomposable: a module that cannot be split into a direct sum of smaller nonzero modules; decomposition means writing the module as such a sum.
- Finite field: a number system with finitely many elements (such as the integers mod a prime), over which the algorithms work.
- Meat-Axe: a general-purpose algorithm and software for decomposing modules over finite fields.
- AIDA: a decomposition algorithm from topological data analysis whose running time grows exponentially in the maximum number of relations sharing one grade.
- Grade: the index or position at which a generator or relation sits in the scale parameter.
- Polynomial time: running time that grows at a manageable rate with input size, as opposed to exponentially. · level: research-level

<details><summary>Original abstract</summary>

We consider the problem of computing a decomposition of a finitely generated persistence module into indecomposables from its presentation. Over a fixed finite field, a polynomial-time algorithm for the problem is known, but the existing general-purpose software (Meat-Axe) runs slowly on typical large inputs in topological data analysis (TDA). On the other hand, a recent algorithm (AIDA) designed in topological data analysis runs much faster in practice but has exponential complexity in terms of a parameter dictated by the maximum number of relations sharing a grade. This exponential dependence slows down its associated software when this parameter reaches a modest value. We propose polynomial-time preprocessing techniques that split the input module into smaller direct summands and identify summands that are already indecomposable. For each remaining summand, we compute a change of generator basis and refine its grading to make the generator grades distinct while preserving an indecomposable decomposition. Applying AIDA to the resulting anti-transposed matrices then recovers the remaining indecomposables in polynomial time. Our experiments show that this entire polynomial-time pipeline beats the state of the art severalfold.

</details>

### [Cup-length of oriented Grassmann manifolds $\widetilde G_{n,4}$](https://arxiv.org/abs/2612.00495)
*Antonije Suboti\'c* · `math.AT` · arXiv:2612.00495v1 · relevance 0.12

- **In one sentence**: The paper computes the exact Z_2-cup-length of the oriented Grassmann manifold G~(n,4) of oriented 4-planes in R^n for every n ≥ 4.
- **In plain words**: This paper is about a geometric shape called an oriented Grassmann manifold: the space of all ways to pick an oriented 4-dimensional flat slice through n-dimensional space. The author works out one precise number, the cup-length, which measures how many independent "twisted" features of the shape can be multiplied together without the product vanishing. The result is an exact value for every size of the ambient space n of at least 4.
- **Why it matters**: Cup-length is a standard topological invariant, so an exact formula for this family of spaces adds a fully worked case to the known picture. The text does not say how it connects to wider applications, so any broader significance is unclear from this text alone.
- **Background needed**: - Grassmann manifold: the space of k-dimensional subspaces of R^n; the oriented version also records a direction (orientation) on each subspace.
- Cohomology: an algebraic bookkeeping system that assigns invariants to a space and detects its shape.
- Z_2 coefficients: calculations done modulo 2, where a quantity is either 0 or 1.
- Cup product: a way of multiplying cohomology classes; the cup-length is the longest nonzero product of positive-degree classes.
- Lower bounds: cup-length gives a lower bound on topological complexity-type and category-type invariants, which is the usual motivation for computing it. · level: research-level

<details><summary>Original abstract</summary>

In this paper we calculate the exact value of the $\mathbb{Z}_2$-cup-length of the Grassmann manifold $\widetilde G_{n,4}$ of oriented $4$-planes in $\mathbb R^n$ for all $n\ge 4$.

</details>

## Dynamical systems

### [Characterizations of Amenable $W^{*}$-Dynamical Systems via Furstenberg Entropy](https://arxiv.org/abs/2612.01306)
*Beomrae Jang, Hun Hee Lee, Ebrahim Samei* · `math.OA` · arXiv:2612.01306v1 · relevance 0.18

- **In one sentence**: The paper studies when W*-dynamical systems (noncommutative analogues of group actions on measure spaces) are amenable, using the maximality of Furstenberg entropy as the criterion, and gives a noncommutative counterexample to the converse of the classical implication.
- **In plain words**: This paper is about a mathematical question: when does a symmetry-driven system, built from a group acting on a space of "quantum-style" measurements, behave in a sufficiently tame, averageable way? The authors link this tameness to a quantity called Furstenberg entropy, which measures how much randomness a random walk on the group leaves behind in the boundary. They show some one-way links between tameness and maximal entropy, and find that in the noncommutative setting the expected reverse link does not always hold.
- **Why it matters**: The text indicates the paper gives sufficient conditions and characterizations of amenability in noncommutative dynamics, and that a classical equivalence fails in the noncommutative case. Its broader significance beyond this specialist setting is not established in the text, so I cannot say more with confidence.
- **Background needed**: - Group action: a group (e.g. symmetries) acting on a space; a dynamical system.
- W*-algebra: a noncommutative generalization of algebras of bounded functions on a space, used in quantum physics and operator theory.
- Crossed product: a construction combining a group action with an algebra into a single larger algebra.
- Amenability: roughly, a group or system admits invariant averaging, so it is "not too large" in a precise sense.
- Rapid decay property: a technical growth condition on a group's norms, used to control certain operators.
- Furstenberg entropy: a measure of randomness left in the boundary of a group after a random walk, used to study boundaries and symmetry.
- Poisson boundary: the space at infinity describing where random walks on a group end up.
- Radon–Nikodym factor: a density-type object comparing two measures, here in the noncommutative setting. · level: research-level

<details><summary>Original abstract</summary>

We study characterizations of amenable $W^{*}$-dynamical systems via Furstenberg entropy. We first show that, if a countable discrete group has the rapid decay property, then the Furstenberg entropy of the associated crossed product is maximal. Conversely, we prove that maximality of the Furstenberg entropy implies amenability under different assumption. In contrast to the classical setting, however, we also show that the converse fails in general by constructing a genuinely noncommutative counterexample. Finally, we obtain several equivalent characterizations of the maximality of Furstenberg entropy in terms of the Poisson boundary and the noncommutative Radon--Nikodym factor.

</details>

### [A Poincar\'e-Birkhoff Theorem for Non-Convex Billiard Tables](https://arxiv.org/abs/2612.00462)
*Tobias Witt* · `math.SG` · arXiv:2612.00462v1 · relevance 0.18

- **In one sentence**: For billiard tables with possibly non-convex boundary, the paper proves infinitely many primitive periodic orbits with prescribed linkings and quadratic growth in bounce count, under a sharp condition on the lengths and endpoint curvatures of an intersecting pair of 2-bounce orbits, using a generalized Morse index tied to symplectic field theory.
- **In plain words**: This paper studies how a ball bouncing inside a disk-shaped table can repeat its path exactly, for tables whose edge may curve inward as well as outward. The authors show that, under a specific condition on two particular bouncing paths that cross each other, there are infinitely many such repeating paths, and their number grows quickly as the number of bounces increases. For elliptic tables, the authors note these paths differ from those the classical Poincaré-Birkhoff theorem would predict.</plain>
<parameter name="why">It extends a classical existence result about periodic billiard orbits beyond convex tables, which is where the standard tools are most straightforward. The text links the work to holomorphic curve methods from symplectic field theory, a connection that suggests broader relevance, though the text does not spell out further consequences.
- **Background needed**: - Billiard: a ball moving in straight lines and reflecting off a table's edge, with angle in equals angle out.
- Periodic orbit: a path that eventually repeats exactly; a "2-bounce orbit" returns after two reflections.
- Convex vs. non-convex: a convex table bulges outward everywhere; a non-convex one has inward-curving parts.
- Curvature at endpoints: how sharply the boundary bends where a bouncing path touches it.
- Linking: a topological way of describing how periodic paths wind around each other or the table's center.
- Poincaré-Birkhoff theorem: a classical result guaranteeing periodic orbits of certain twist maps, here applied to billiards.
- Morse index: a counting tool that measures the number of independent directions in which a path can be deformed while lowering its length.
- Symplectic field theory: an advanced framework from geometry that counts holomorphic curves; used here as a tool. · level: research-level

<details><summary>Original abstract</summary>

Consider a disk-like billiard table with smooth, possibly non-convex boundary, admitting an intersecting pair of 2-bounce orbits A and B. Under a sharp condition on the lengths and endpoint curvatures of A and B, we prove the existence of infinitely many primitive periodic orbits with prescribed linkings and quadratic growth in the number of bounce points. For elliptic billiard tables, these are distinct from the orbits predicted by the classical Poincar\'e-Birkhoff theorem. The proof builds on a generalization of the Morse index that ties the billiard geometry and holomorphic curve methods from symplectic field theory in a sharp quantitative way.

</details>

## Combinatorics

### [Ramsey theory for trees without amalgamation](https://arxiv.org/abs/2612.00253)
*Stevo Todorcevic, Spencer Unger* · `math.LO` · arXiv:2612.00253v1 · relevance 0.29

- **In one sentence**: A research paper in infinite-dimensional Ramsey theory that studies tree structures, spaces of copies of the rationals and the Rado graph, a topological characterization behind Devlin's big Ramsey degrees result for the rationals, and an abstract Ramsey theorem in a weaker setting where amalgamation fails.
- **In plain words**: This paper is about Ramsey theory, the branch of mathematics that asks what kinds of order must appear inside large structures no matter how they are coloured. The authors work with infinite tree-shaped structures and with two well-known infinite objects, the rational numbers and the Rado graph. The abstract only states that they prove several theorems and give a natural case where a general result still holds under a weaker notion, so the specific findings are not described in the text provided.
- **Why it matters**: The paper extends a known result (Devlin's theorem on big Ramsey degrees of the rationals) and proposes a generalisation in a setting where a standard axiom fails. The abstract gives no evidence of its wider impact, so its significance beyond specialist combinatorics is unclear.
- **Background needed**: - Ramsey theory: when a structure is split into finitely many colours, some large substructure stays monochromatic or well-ordered.
- Big Ramsey degrees: a count of how many colourings of smaller pieces are needed to capture the full colouring behaviour of an infinite structure.
- Rational numbers and Rado graph: standard infinite countable structures; the Rado graph is the random-like graph where any finite pattern of vertices can be extended.
- Trees: branching structures in which each point has a unique path back to a root.
- Amalgamation: a property saying two finite pieces sharing a common part can be combined consistently; its failure is what the paper's weaker framework must handle.
- Topological characterization: describing a property using open and closed sets rather than counting. · level: research-level

<details><summary>Original abstract</summary>

We prove some theorems about the infinite dimensional Ramsey theory of trees and apply the ideas to the study of spaces of copies of the rationals and the Rado graph. We also prove a topological characterization underlying the first author's proof of Devlin's theorem that the rationals have finite big Ramsey degrees. Finally, we give a natural instance where a version of the first author's ``Abstract Ramsey Theorem" holds for a weak notion of Ramsey where underlying finite approximations fail the amalgamation axiom.

</details>

### [A new characterization of designs and an associated LP bound](https://arxiv.org/abs/2612.00648)
*Michael Kiermaier, Lukas Klawuhn* · `math.CO` · arXiv:2612.00648v1 · relevance 0.19

- **In one sentence**: The paper gives a Cauchy–Schwarz-based characterization of t-designs in regular semilattices via averaged intersection distributions, and derives a combinatorial linear programming bound on simple t-design sizes that is compared with Delsarte's spectral LP bound.
- **In plain words**: The paper studies "designs," which are carefully balanced collections of sets, such as blocks of items where every small group of items appears in the same number of blocks. It shows that balance at a given level can be checked with a single equality taken from a set of inequalities derived with the Cauchy–Schwarz argument. From this it builds a size limit on such collections using only counting, and it shows that the existing Delsarte bound from spectral methods is at least as strong in the more restricted setting.
- **Why it matters**: The authors say the single-equality criterion appears new even for classical combinatorial designs, and that the combinatorial bound can give non-elementary results and applies to regular semilattices that lack an association scheme structure. The text does not show how widely these results will be used, so their significance beyond this setting is unclear.
- **Background needed**: - Design (combinatorial): a collection of subsets chosen so that small subsets are covered evenly; a t-design balances all groups of size t.
- Semilattice: a partially ordered structure of subsets or objects where intersections behave in a regular way; "regular" means a uniform counting property holds.
- Intersection distribution: how often pairs of blocks overlap in each possible amount.
- Cauchy–Schwarz inequality: a standard inequality bounding squared averages, used here to get constraints that become equalities exactly for designs.
- Linear programming (LP) bound: an upper limit on object size obtained by optimizing a linear objective under linear constraints.
- Delsarte's bound: a classical LP bound from association schemes, based on spectral (eigenvalue) quantities.
- Association scheme: a highly symmetric algebraic structure on a finite set of objects. · level: research-level

<details><summary>Original abstract</summary>

We study designs in regular semilattices through their averaged intersection distribution. By a Cauchy--Schwarz argument, we obtain a system of inequalities such that equality at level $t$ is equivalent to the $t$-design property. This single-equality criterion appears to be new even for classical combinatorial designs. It also leads to an entirely combinatorial linear programming bound on the size of a simple $t$-design, analogous to Delsarte's spectral bound. In the more restrictive Delsarte-regular setting, we identify the averaged intersection distribution as the $\nu$-transform of the inner distribution and relate the resulting $\nu$-distribution explicitly to Delsarte's dual distribution. This shows that Delsarte's LP bound is at least as strong as the new combinatorial bound. The latter can nevertheless yield non-elementary results and remains available for regular semilattices without an association scheme structure.

</details>

## Numerical analysis

### [Regularized Learning for Partial Differential Equations by Nonlinear-Functional Data](https://arxiv.org/abs/2612.01693)
*Qi Ye* · `math.NA` · arXiv:2612.01693v1 · relevance 0.16

- **In one sentence**: The paper extends regularized learning in Banach spaces from linear-functional data to nonlinear-functional data, proving weak* convergence of learned solutions and deriving local error bounds, with examples on steady-state Allen-Cahn, Lane-Emden and Monge-Ampère PDEs.
- **In plain words**: This paper is about teaching a computer model to find solutions of equations that describe physical systems, such as heat or shape-change problems, using measurements taken at specific local spots rather than global data. The authors extend an existing mathematical framework so it can handle observations that come from nonlinear models, where effects do not simply add up. They prove that the learned solutions converge in a specified weak sense and show how error can be bounded for test data drawn from different subregions of a problem.
- **Why it matters**: Learning solutions to partial differential equations from data is an active area that links numerical analysis with machine learning, so a rigorous convergence and error-bound theory for nonlinear observations is relevant to that work. The text does not discuss practical performance or comparisons with other methods, so its broader impact is unclear from this abstract alone.
- **Background needed**: - Partial differential equations (PDEs): equations relating a function to its rates of change in space, used to model physical processes.
- Banach space: a complete normed vector space, a general setting for studying functions and their limits.
- Weak* convergence: a looser notion of convergence for functions, where sequences settle down when tested against a class of probes.
- Regularization: adding a penalty or constraint so that a learning problem has a stable, unique-enough answer.
- Nonlinear vs. linear data: linear observations combine proportionally; nonlinear ones do not, which makes the theory harder.
- Allen-Cahn, Lane-Emden, Monge-Ampère: standard nonlinear PDEs used as test cases. · level: research-level

<details><summary>Original abstract</summary>

In this article, we extend the theory of regularized learning in Banach spaces from linear-functional data to nonlinear-functional data. Nonlinear-functional data are interpreted as information obtained from local observations of nonlinear models. By extending the pseudo-approximation and convergence theorems, we establish the weak* convergence of learning solutions trained on nonlinear-functional data. Moreover, we derive local error bounds for learning solutions using testing data arising from distinct subdomains of application problems. Finally, we illustrate the construction of learning solutions to nonlinear partial differential equations through several representative examples, including steady-state Allen-Cahn equations, Lane-Emden equations, and Monge-Ampere equations.

</details>

### [Improving the accuracy of the fictitious domain method in domains with embedded inclusions](https://arxiv.org/abs/2612.00346)
*Gregorio Casella, Francesco Regazzoni* · `math.NA` · arXiv:2612.00346v1 · relevance 0.16

- **In one sentence**: The paper proposes an unfitted finite element method, built on the augmented boundary Lagrange multiplier fictitious domain approach, that enforces a smoother extension of the solution into the fictitious region to restore optimal convergence for elliptic problems with embedded inclusions, and analyzes it via generalized saddle-point theory with quadrature error estimates for inexact integration.
- **In plain words**: Engineers and scientists often simulate physical fields (such as heat or pressure) in a region that contains solid objects, like inclusions, embedded inside it. Fictitious domain methods handle this by solving on a simple background grid and enforcing the object's boundary through extra constraints, but their accuracy often drops. This paper introduces a modified version that keeps the solution smoother in the extended area, and the authors report that it recovers the expected accuracy while staying simple to implement.
- **Why it matters**: Getting accurate answers around embedded objects without building a mesh that fits their shape is a practical problem in engineering simulation. The text claims improved accuracy over standard fictitious domain methods and supports this with 2D and 3D experiments, but its broader significance beyond this class of problems is not stated.
- **Background needed**: - Finite element method: approximating a solution to a partial differential equation by splitting the domain into small pieces (a mesh) and using simple functions on each piece.
- Elliptic problem: a steady-state partial differential equation, such as one describing heat distribution or electrostatic potential.
- Fictitious domain (unfitted) method: solving on a simple background mesh that does not conform to internal boundaries, and imposing those boundaries with extra coupling terms.
- Lagrange multiplier: an extra unknown used to enforce a constraint, here the condition on the inclusion's boundary.
- Saddle-point problem: a type of coupled system with both primary unknowns and constraint multipliers, whose well-posedness must be checked.
- Convergence rate: how quickly the numerical error shrinks as the mesh is refined; "optimal" means as fast as theory allows.
- Quadrature: approximating integrals numerically; inexact quadrature introduces extra error that the paper bounds. · level: research-level

<details><summary>Original abstract</summary>

We introduce a novel unfitted finite element method for elliptic problems posed on domains with embedded inclusions. Building upon the augmented boundary Lagrange multiplier fictitious domain (A-BLM/FD) approach originally developed for interface problems, the proposed approach extends the standard fictitious domain framework by enforcing a more regular extension of the solution inside the fictitious region. This property allows the method to attain optimal convergence rates in settings where classical fictitious domain formulations usually exhibit reduced accuracy. The method is simple to implement, does not require any enrichment of the finite element space, and provides an improved trade-off between computational cost and accuracy. We analyze the method within the framework of generalized saddle-point problems, establishing the well-posedness of both the continuous and discrete formulations. Two different inexact integration strategies are presented for the coupling terms, and analytical estimates for the resulting quadrature errors are derived. Although these strategies introduce additional quadrature errors, the corresponding estimates show that, for continuous piecewise linear finite elements, the global convergence of the method is not affected by the inexact integration. These theoretical findings are supported by numerical experiments in two and three dimensions, which confirm the predicted convergence behavior and demonstrate the improved accuracy of the proposed method compared with standard fictitious domain formulations.

</details>

## Logic and foundations

### [Homotopy Type Theory and Elementary $\infty$-Toposes: Proof of the Internal Language Conjecture](https://arxiv.org/abs/2612.00624)
*Yoshihiro Maruyama* · `cs.LO` · arXiv:2612.00624v1 · relevance 0.16

- **In one sentence**: The paper proves that elementary ∞-toposes and homotopy type theory with enough univalent universes correspond exactly, via context localization, and extends this to diagrams, universes, and mapping spaces.
- **In plain words**: This paper is about two different ways of doing mathematics with "spaces" and "types": one based on categories called ∞-toposes, and one based on a formal language called homotopy type theory. The authors show that these two frameworks match up exactly, in the sense that each can be translated into the other in a way that preserves structure. They also show that this matching holds for families of such spaces and for versions that track a specified universe of types.
- **Why it matters**: This settles a long-standing question, known as the internal language conjecture, by giving a full proof rather than a partial result, which matters for anyone relying on the link between logic and higher-dimensional geometry. The text itself does not say what applications it may have beyond foundations; its direct significance lies in the foundations of mathematics and the semantics of type theory.
- **Background needed**: - ∞-category: a setting where objects have not only maps between them but also maps between maps, and so on, used to model spaces with higher structure.
- Topos: a category that behaves like a universe of sets and supports logic; an elementary ∞-topos is a higher, more abstract version of this.
- Homotopy type theory: a formal logical language in which types behave like spaces, and equality is treated as a path between points.
- Univalence: the principle that equivalent types can be identified, which is a key feature of the type theory discussed.
- Internal language: the logic that a categorical setting can be read as speaking.
- Context localization: a construction that turns a type-theoretic model into a categorical one.
- Equivalence of ∞-categories: a weak, up-to-coherent-equivalence notion of two frameworks being the same. · level: research-level

<details><summary>Original abstract</summary>

We prove an exact correspondence between elementary $\infty$-toposes and homotopy type theory with enough univalent universes. We define an elementary $\infty$-topos as a finitely complete, locally cartesian closed $\infty$-category in which every morphism belongs to a pullback-stable class $S_p$ that is classified by a univalent morphism $p$, contains the identity of the terminal object and the relative diagonal of $p$, and is closed under composition and dependent products. Specifically, we prove that context localization induces an equivalence between the $\infty$-category of elementary $\infty$-toposes and the $\infty$-category of models of homotopy type theory with enough univalent universes. Every small coherent diagram of elementary $\infty$-toposes lifts, up to natural equivalence, to the localization of strict models. For an ordinary indexing category, a strict realization on a full sieve extends, up to objectwise weak equivalence, to a strict realization of the whole diagram. The equivalence induced by context localization extends to models with a specified universe and elementary $\infty$-toposes with a specified closed univalent classifier. The mapping space between such objects is the union of components represented by locally cartesian closed functors that preserve the specified classifier up to equivalence.

</details>

### [On a fragment of the universal theory of the real exponential field and $x^y$-integer parts of its models](https://arxiv.org/abs/2612.01938)
*Konstantin Kovalyov* · `math.LO` · arXiv:2612.01938v1 · relevance 0.13

- **In one sentence**: The paper shows that a specific axiom system T2 for real exponential fields captures a substantial fragment of the universal theory of (R, e^x), and uses this to prove a Shepherdson-type characterization of x^y-integer parts of real closed exponential models of T2.
- **In plain words**: This is mathematical logic about the real numbers with the exponential function e^x added. The author studies a list of extra rules (axioms) for this setting and shows they correctly describe a large class of true simple statements about exp, though not yet all of them. The rules are then used to describe which "integer parts" are possible in such number systems.
- **Why it matters**: The work sits on the question of which statements about the real exponential function can be proved from a finite, checkable set of rules, a question tied to decidability in model theory. The text does not say how far the results reach beyond this area, and the open question of whether the full universal theory is provable remains unresolved.
- **Background needed**: - Field (algebra): a number system with addition, multiplication and division, such as the real numbers.
- Real closed field: a field that behaves like the reals for polynomial equations and inequalities.
- Exponential field: a real closed field with an added exponential function exp(x) = e^x.
- Universal sentence: a statement of the form "for all x, ... " with no "there exists" parts; its truth can be checked on all inputs.
- Axiomatization / universal theory: a finite or listed set of rules from which a class of true statements can be derived.
- Integer part: in a model of arithmetic, the part that behaves like the whole numbers; Shepherdson's theorem describes such parts for real closed fields.
- Open induction (IOpen): a restricted form of the principle of mathematical induction, limited to quantifier-free formulas.
- Bernoulli inequality: the classic bound (1+x)^n ≥ 1+nx, here generalized to the exponential setting. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study the theory of exponential fields augmented by the axioms \[ \exp(x) \geq 1 + x + \dots + \frac{x^n}{n!} \] for each odd $n \in \mathbb N$, studied in [1], where it is denoted by $\mathsf{T_2}$. We prove that $\mathsf{T_2}$ axiomatizes a substantial fragment of the universal theory of the real exponential field $(\mathbb R, e^x)$. Namely, every true purely universal sentence in which exponentiation occurs only in subterms of the form $\exp(x)$ for a fixed variable $x$ is provable in $\mathsf{T_2}$. It remains unknown whether the universal theory of $(\mathbb R, e^x)$ is provable in $\mathsf{T_2}$. Based on this result, we establish an analogue of Shepherdson's Theorem for real closed exponential fields satisfying $\mathsf{T_2}$. Namely, the $x^y$-integer parts (that is, integer parts whose positive parts are closed under $x^y=\exp(y\log x)$) of models $\mathsf{RCF} + \mathsf{T_2}$ are exactly the models of the theory of quantifier-free induction $\mathsf{IOpen}$ together with a finite set of natural axioms for $x^y$ and a scheme of generalized Bernoulli inequalities.

</details>

## Mathematical physics

### [The single-trace BPS cohomology in 4d and 3d](https://arxiv.org/abs/2612.00271)
*Connor Behan, Davide Gaiotto* · `hep-th` · arXiv:2612.00271v1 · relevance 0.14

- **In one sentence**: The paper uses twisted holography, where a B-model topological string theory is matched to the BPS operators of 4d N=1 and 3d N=2 gauge theories, to compute single-trace BPS spectra at large N and tree level.
- **In plain words**: The paper deals with counting the simplest stable configurations ("BPS states") in certain supersymmetric quantum field theories, which are idealized models of particle physics. The authors borrow ideas from a correspondence between gauge theories and a simpler string-theory-like model, which they use to organize and simplify these counts. They report that the counts agree with predictions from supergravity for three specific theories: Leigh-Strassler, conifold and ABJM.
- **Why it matters**: Checking that a simpler mathematical model reproduces the protected states of known theories is a way to test the holographic dictionary, and it may make such calculations more tractable. The text does not say more about wider implications, so the broader significance is unclear from this excerpt alone.
- **Background needed**: - Gauge theory: a quantum field theory built from symmetry groups such as SU(N), the basis of the Standard Model.
- Supersymmetry (N=1, N=2): a symmetry relating particles of different spin; the number indicates how many such symmetry generators there are.
- BPS states: special states whose energy is tied to their charges, so they are protected from change and can be counted exactly.
- Single-trace operators: gauge-invariant combinations built from one trace of matrix fields; at large N these dominate some counts.
- Holography / twisted holography: the idea that a gauge theory can be dual to a gravity or string theory in one more dimension; the twisted version relates it to a simpler topological B-model string theory.
- Superpotential and Chern-Simons couplings: interaction terms in supersymmetric theories that deform the theory.
- Supergravity: the low-energy gravity theory used on the dual side for comparison. · level: research-level

<details><summary>Original abstract</summary>

We apply ideas from twisted holography to organize and simplify the calculation of spaces of BPS states in several 4d ${\cal N}=1$ and 3d ${\cal N}=2$ gauge theories. At large $N$ and tree level, single-trace BPS operators match B-model closed strings, and superpotential and Chern-Simons couplings match deformations of the B-model background. Our results agree with the supergravity BPS spectra of the Leigh-Strassler, conifold and ABJM theories.

</details>

### [Anomaly cancellation and the existence of gauge-invariant Weyl measures on the lattice](https://arxiv.org/abs/2612.01398)
*Xing-Bo Yuan* · `hep-lat` · arXiv:2612.01398v1 · relevance 0.11

- **In one sentence**: The paper shows that, on rectangular lattice four-tori and for sufficiently smooth gauge fields, a local, smooth, gauge-invariant integration measure for overlap Weyl fermions exists for every compact connected gauge group if and only if the cubic anomaly (including mixed terms) and Witten's SU(2) anomaly on the long-root SU(2) of each simple factor cancel, extending Craig's construction.
- **In plain words**: The paper concerns how to put chiral particles (fermions whose handedness matters) onto a computer lattice, a grid-like discretisation of space and time, without breaking the gauge symmetry that governs their forces. The authors find exactly when such a consistent lattice definition is possible: the known mathematical obstructions, called anomalies, must cancel. They also show that some anomaly-free spectra are fine on the lattice, while the lattice misses certain other anomalies that only show up on other spacetime shapes.
- **Why it matters**: Chiral gauge theories such as the Standard Model are hard to define on a lattice, so a precise criterion for when this can be done is of interest to lattice field theorists and mathematical physicists. The text states the result is restricted to rectangular four-tori and smooth gauge fields, and that lattice tori miss some anomalies, so its reach is limited; its connection to broader physics is not assessed in the text.
- **Background needed**: - Weyl fermion: a particle with a definite handedness (chirality), the building block of the Standard Model's left-handed matter.
- Lattice field theory: defining quantum fields on a discrete grid of points, which makes computer simulation and rigorous treatment possible.
- Overlap fermions: a particular lattice formulation of chiral fermions.
- Gauge symmetry and gauge field: the internal symmetry behind forces; a gauge-invariant object is unchanged by these symmetry transformations.
- Integration measure: the rule that weights field configurations when summing over them in a path integral.
- Anomaly: a quantum obstruction that breaks a classical symmetry; anomalies must cancel for a chiral theory to be consistent.
- Cubic and mixed anomalies, Witten's SU(2) anomaly: specific anomaly types that the paper's criterion involves.
- Lie group, simple factor, long-root SU(2), Spin(10), 16 representation: group-theory terms describing the symmetry and the particle content.
- Torus, fundamental group, torsion: topological features of the space on which the theory is placed. · level: research-level

<details><summary>Original abstract</summary>

Overlap Weyl fermions define chiral gauge theories on the lattice once a smooth, local and gauge-invariant integration measure is found. L\"uscher constructed such a measure for anomaly-free abelian theories, under an additional odd-charge multiplicity assumption in sectors with magnetic flux. We show that, for every compact connected gauge group, on rectangular lattice four-tori at Wilson parameter and kernel mass one and for sufficiently smooth gauge fields, such a measure exists if and only if two anomalies cancel: the cubic anomaly on the whole Lie algebra, including its mixed terms, and Witten's $\mathrm{SU}(2)$ anomaly on the long-root $\mathrm{SU}(2)$ of every simple factor. The proof constructs the current explicitly, and its key steps do not depend on the representation: ordered colour traces control locality, and a reduction of five-dimensional histories to long-root subgroups controls integrability. Every spectrum that is anomaly-free in the continuum thus admits the lattice measure, but the converse fails: lattice tori do not detect the mixed gauge-gravitational anomaly and, when the torsion of the fundamental group is not cyclic, certain further global anomalies; for example, a trifundamental Weyl fermion admits a lattice measure on every lattice torus but is anomalous on other spacetimes. The result extends Craig's recent construction to every spectrum satisfying the two anomaly-cancellation conditions. In particular, it treats the Standard Model directly and establishes the existence of a local measure for a single $\mathbf{16}$ of $\mathrm{Spin}(10)$.

</details>

## Optimization and control

### [Super- and Quadratic-Hedging Mean-Field Games as Risk Aversion Limits of Portfolio Games](https://arxiv.org/abs/2612.00558)
*Dirk Becherer, Stefanie Hesse, Ludovic Tangpi* · `q-fin.MF` · arXiv:2612.00558v1 · relevance 0.30

- **In one sentence**: The paper introduces a superhedging mean-field game, obtained as an infinite risk-aversion limit of an exponential-utility portfolio-and-hedging mean-field game, and also identifies a quadratic hedging mean-field game as the vanishing-risk-aversion limit, with existence and uniqueness of equilibria and BSDE-based single-agent characterizations.
- **In plain words**: The paper studies a large population of investors who each choose how to invest and how to hedge a liability, where each investor's choices depend on what the crowd is doing. The authors look at two extreme limits of how cautious the investors are: when they become infinitely risk-averse, the problem turns into a superhedging game, and when risk aversion vanishes, it turns into a quadratic hedging game. For each of the three versions they prove that a stable crowd-wide equilibrium exists and is unique, and they show how it can be built from a simpler one-agent problem.
- **Why it matters**: This connects a standard model of risk-averse investing with two limiting cases that are easier to analyze, which may help in understanding how many interacting agents hedge risk. The text does not indicate applications or empirical consequences, so its practical reach is unclear from the abstract alone.
- **Background needed**: - Mean-field game: a model where a very large number of agents each optimize while reacting to the average behavior of the whole group.
- Exponential utility: a way of scoring gains and losses that captures risk aversion; a higher risk-aversion parameter means more caution.
- Hedging: taking positions that offset the risk of a liability or loss.
- Superhedging: choosing a strategy guaranteed to cover a liability in all scenarios, with no risk left.
- Backward stochastic differential equation (BSDE): an equation solved backward in time from a terminal condition, commonly used to price and hedge under uncertainty; McKean-Vlasov means its coefficients depend on the distribution of the population.
- Supersolution: a solution to an inequality version of such an equation, used to describe the cheapest feasible hedge.
- Equilibrium existence and uniqueness: whether a stable outcome exists for the group and whether only one such outcome exists. · level: research-level

<details><summary>Original abstract</summary>

We introduce a novel superhedging mean-field game and show that it arises as an infinite risk aversion limit of a mean-field game of competitive investment and hedging under exponential utility preferences, as relevant mean-field quantities converge. In the opposite regime of vanishing risk aversion, we identify another limiting game, namely a quadratic hedging mean-field game. Moreover, we reveal a further connection between the exponential and quadratic hedging games through an analytic expansion of equilibrium strategies under liability perturbations. For each of the three games, we establish existence and uniqueness of the mean-field equilibrium. Our analysis reveals one-to-one connections between equilibria of the superhedging mean-field game, minimal supersolutions of an associated McKean-Vlasov BSDE, and minimal supersolutions of a corresponding non-McKean-Vlasov BSDE. The latter characterize the solution of an associated single-agent control problem, from which the mean-field equilibrium can be constructed directly. Analogous correspondences and single-agent characterizations are established for the other two mean-field games.

</details>

### [Optimal control of chaotic systems with state constraints and target objectives: Application to the Lorenz-63 system](https://arxiv.org/abs/2612.00789)
*Ihtisham Ul Haq, Serge Richard* · `math.OC` · arXiv:2612.00789v1 · relevance 0.22

- **In one sentence**: The paper applies optimal control with state and control constraints to the chaotic Lorenz-63 system, comparing a reference-tracking formulation and two state-constraint formulations (zero-triggered and early-triggered) against control simulation experiments and model predictive control.
- **In plain words**: The paper looks at how to steer a chaotic system, one whose motion is very sensitive to small changes, so that it stays in a chosen region or follows a chosen path. The model is the Lorenz-63 system, a simple set of equations often used as a toy model of weather-like unpredictability. The authors test several ways of applying small nudges to the system and report that an "early-triggered" version raised the success rate and needed smaller nudges.
- **Why it matters**: Keeping chaotic systems in a desired region with small, cheap corrections is a question of interest in control and forecasting. The text only covers this one toy system, so any link to real-world systems such as weather or engineering processes is a possibility the abstract does not establish.
- **Background needed**: - Chaotic system: a deterministic system whose long-term behaviour is hard to predict because tiny differences grow quickly.
- Lorenz-63: a three-variable set of equations, a standard simple model of chaos.
- Optimal control: choosing inputs over time to achieve a goal while minimising a cost, here the size of the nudges (control effort).
- State and control constraints: limits on where the system may go and how large the inputs may be.
- Model predictive control: a method that repeatedly re-plans control over a short look-ahead window.
- Success rate and perturbation magnitude: the fraction of trials where the goal is met and how large the applied nudges are. · level: research-level

<details><summary>Original abstract</summary>

In this work, we apply optimal control (OPC) theory with state and control constraints to the Lorenz--63 system. Firstly, we develop an OPC framework to guide the system along a reference trajectory while minimizing the control effort. Secondly, we provide an OPC setting with state and control constraints to keep the system within a desired region. We consider two state-constraint functions that correspond to zero-triggered optimal control and early-triggered optimal control. The performance of these methods is examined for different perturbation limits and control-window lengths. We also compare the success rates and perturbation magnitudes of our methods with those of control simulation experiments and model predictive control. The results show that the early-triggered optimal control increases the success rate and reduces the required perturbation magnitude.

</details>

## Statistics theory

### [Volatility of volatility and leverage under infinite-variation jumps: a square-root law](https://arxiv.org/abs/2612.00542)
*Yi Liu* · `math.ST` · arXiv:2612.00542v1 · relevance 0.13

- **In one sentence**: Minimax rates for estimating volatility of volatility and leverage from high-frequency observations of an Itô semimartingale whose jump compensator is bounded in the Blumenthal-Getoor norm of index β<2, with the rate n^{-1/4} ∨ n^{-(2-β)/4} over the standard nonparametric class.
- **In plain words**: This paper studies how accurately two hidden quantities of a fast-moving random price process can be estimated when prices are recorded very often. The quantities are how strongly the volatility (the size of price swings) itself fluctuates, and how strongly price moves are tied to changes in volatility. The authors find that when the process has many small jumps, the achievable accuracy is limited by those jumps, and they give matching upper and lower bounds on that accuracy.
- **Why it matters**: The text gives precise rates and states which assumptions change them, such as whether the jump behaviour is Itô-type or Lévy-type, so it is a specific technical result rather than a general claim. It may matter for financial risk modelling that relies on estimating these quantities from high-frequency data, but the text does not discuss applications directly.
- **Background needed**: - Semimartingale: a general class of random processes, combining continuous drift-and-noise parts with jumps, used to model asset prices.
- Volatility: the local size of random price fluctuations; "volatility of volatility" measures how much that size itself varies.
- Leverage: here, the covariation between the price noise and the volatility noise, which captures whether prices fall when volatility rises.
- High-frequency observations: data sampled at small time intervals, with n observations over a fixed period.
- Jumps and compensator: sudden moves in the process, and the predictable average part of how jumps arise.
- Blumenthal-Getoor index β: a number measuring how many small jumps occur; smaller β means milder jump activity.
- Minimax rate: the best worst-case accuracy any estimator can achieve, expressed as a power of n.
- Lévy process: a process with stationary, independent increments, a special case of the general model. · level: research-level

<details><summary>Original abstract</summary>

We determine the minimax rates for estimating the volatility of volatility $\langle c,c\rangle_1$ (under a standard regularity condition on the volatility coefficients) and the leverage $\langle X,c\rangle_1$ from $n$ high-frequency observations of an It\^o semimartingale whose jump compensator is bounded in the Blumenthal-Getoor norm of index $\beta<2$. The rates depend on how the compensator may vary in time. Over the standard nonparametric class, which leaves this variation unrestricted, the minimax rate is $n^{-1/4}\vee n^{-(2-\beta)/4}$. Its jump term is the square root of the jump bias of spot-variance estimation at a fixed frequency, so the jump-free rate $n^{-1/4}$ is attained only for $\beta\le1$. If the compensator is an It\^o process this critical index rises to $3/2$, and L\'evy jumps impose no barrier. Whether the logarithm of the Jacod-Reiss rate for integrated volatility enters these rates is determined by the regularity of the compensator at the sampling scale. Jumps that react to the price within a sampling interval also show that, for indices above one, the Jacod-Reiss rate is not attainable over their general class. The lower bounds over the standard class use a hidden spot-variance shift that moves both functionals by the square root of its size, and characteristic-function estimators on blocks of class-dependent length attain the rates.

</details>

### [Central Limit Theorem for Linear Spectral Statistics of High-Dimensional Separable Covariance Matrices under General Conditions](https://arxiv.org/abs/2612.01336)
*Jinyi Ren, Xiao Han, Qing Yang et al.* · `math.ST` · arXiv:2612.01336v1 · relevance 0.09

- **In one sentence**: Proves a joint central limit theorem for linear spectral statistics of separable sample covariance matrices under only finite fourth moments, with non-diagonal and possibly indefinite population factors, using a new linearization argument for Stieltjes transforms.
- **In plain words**: The paper studies large tables of random numbers that are arranged so that the rows and columns each have their own structure, and it asks how summary measures of the matrix built from them behave when the table is big. It shows that these summaries settle into a predictable bell-shaped pattern of random fluctuation, and it does so under weaker assumptions than earlier work: the entries need only finite fourth moments, and the structuring matrices need not be diagonal or positive. The authors also run two Monte Carlo simulation experiments to check that the theory matches numerical behaviour.
- **Why it matters**: Results of this type are used to judge whether statistical procedures based on large covariance matrices are reliable when the number of variables is comparable to the sample size. The text does not discuss specific applications, so the practical reach beyond this theory is not established here.
- **Background needed**: - Covariance matrix: a table summarising how many measured variables vary together.
- High-dimensional regime: the number of variables grows in proportion to the number of samples, so classical limit results can fail.
- Linear spectral statistic: an average of a function applied to all eigenvalues (the matrix's characteristic values) of the matrix.
- Central limit theorem: the statement that such sums of many small random effects look approximately normal (bell-shaped).
- Separable model: the randomness is factored into row and column structures, written as matrix products.
- Fourth moment: a measure of how heavy the tails of the entry distribution are; finiteness is a mild technical condition.
- Stieltjes transform: an analytic tool that encodes a matrix's eigenvalue distribution and is used to derive such theorems.
- Monte Carlo experiment: a computer simulation using random draws to check a theoretical claim. · level: research-level

<details><summary>Original abstract</summary>

We establish a joint central limit theorem for linear spectral statistics of high-dimensional separable sample covariance matrices \[ \mathbf S_n=n^{-1}\mathbf{T}_{1n}\mathbf{X}_n\mathbf{T}_{2n}\mathbf{X}_n^*\mathbf{T}_{1n}^*. \] Our result allows for general finite fourth moments of the entries of $\mathbf X_n$ without imposing Gaussian moment-matching conditions. In addition, neither $\mathbf T_{1n}^*\mathbf T_{1n}$ nor $\mathbf T_{2n}$ is required to be diagonal, and $\mathbf T_{2n}$ may be indefinite. The proof relies on a novel linearization technique for the analysis of the Stieltjes transform. Two Monte Carlo experiments illustrate the accuracy of our theoretical results.

</details>

## Statistical methods and applications

### [Multilevel Markov Chain Monte Carlo for a Class of Partially Observed Diffusions with Noiseless Observations](https://arxiv.org/abs/2612.00241)
*Riccardo Saporiti, Fabio Nobile, Ajay Jasra* · `stat.CO` · arXiv:2612.00241v1 · relevance 0.27

- **In one sentence**: The paper develops multilevel Markov chain Monte Carlo algorithms, built on a particle filter, for Bayesian inference in partially observed diffusions with noiseless, linear, low-frequency observations, and conjectures an O(ε^-2 log(ε)^2) cost for mean-square error O(ε^2).
- **In plain words**: The paper studies how to estimate unknown parameters of a randomly evolving system (a diffusion, like a drifting particle) when we only see exact, noise-free snapshots of part of it at widely spaced times. Because each snapshot pins the hidden state to a specific set, the usual statistical tools struggle, and the system must also be approximated on a time grid. The authors build a multilevel sampling method that combines coarse and fine approximations to reduce computing cost, and they state a conjecture about how the cost scales with the desired accuracy, supported by numerical examples.
- **Why it matters**: Estimating hidden dynamics from exact but sparse measurements arises in areas such as finance and tracking, and the paper addresses a case where standard methods are hard to apply. The central cost claim is a conjecture supported only by numerical examples, not a proof, so it should be read as a promising but unconfirmed result.
- **Background needed**: - Diffusion process: a random process that evolves continuously over time, like a jittering particle or a fluctuating price.
- Partially observed: only some components, or only sparse time points, of the process are measured.
- Noiseless observation: the measurement is exact, which forces the hidden state onto a constrained set rather than just a blurred neighborhood.
- Bayesian estimation: combining prior beliefs about unknown parameters with data to get a posterior distribution.
- Markov chain Monte Carlo (MCMC): a method that generates random samples from a complicated distribution by taking a random walk through parameter space.
- Particle filter: a method that tracks many weighted guesses of a hidden state as new data arrive.
- Multilevel method: estimates a quantity by combining cheap coarse approximations with fewer expensive fine ones to save computation.
- Mean-square error: the average squared gap between an estimate and the true value; smaller means more accurate.
- Time discretization: approximating a continuous process by steps on a time grid. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we consider Bayesian estimation of partially observed diffusions and associated parameters when the data are observed at regular and low-frequency time intervals as linear and noiseless functions of the diffusion at the given time point. This problem is particularly challenging because it constrains the diffusion process, at observation times, to particular manifolds defined by the noiseless data. Moreover, in most applications one must also time-discretize the diffusion process, further complicating matters. Using the particle filter of Zhumekenov et al. (arXiv:2601.08411), we develop new multilevel Markov chain Monte Carlo algorithms to estimate expectations of the posterior distribution. We conjecture that to achieve a mean-square error in estimation of $\mathcal{O}(\epsilon^2)$ for $\epsilon>0$, the computational effort required is $\mathcal{O}(\epsilon^{-2}\log(\epsilon)^2)$. Several numerical examples support this claim.

</details>

### [Forecasting Network-Linked Functional Time Series](https://arxiv.org/abs/2612.01135)
*Wenjun Yang, Haixu Wang, Han Lin Shang et al.* · `stat.ME` · arXiv:2612.01135v1 · relevance 0.20

- **In one sentence**: Proposes a graph-temporal functional additive model (GTFAM) that forecasts collections of functional time series linked by a graph, splitting the signal into within-node temporal and cross-node network parts, with an estimation error bound and simulation and Japanese mortality experiments.
- **In plain words**: The paper looks at data where each measurement is a whole curve (such as a death rate at every age) recorded over time for many connected places, like neighboring regions on a map. The authors built a forecasting model that predicts future curves by combining each region's own history with information from its neighbors. In simulations it beat several benchmark methods, and on Japanese prefecture mortality data it performed competitively while keeping the forecast easy to split into understandable parts.
- **Why it matters**: Many real datasets, such as regional health, climate, or economic records, pair time series with geographic or network structure, and methods that ignore that structure may miss useful information. The text reports theoretical error bounds and competitive results on one real dataset, but the evidence shown is limited to simulations and a single application.
- **Background needed**: - Functional time series: each observation is a whole curve (e.g., mortality rate as a function of age), recorded repeatedly over time.
- Graph (network): a set of nodes (here, regions) with links marking which ones are neighbors or potentially related.
- Additive model: a prediction built as a sum of separate parts, each capturing a different source of information, so the contribution of each part can be inspected.
- Regularization: a penalty added during fitting that discourages overly complex solutions and here helps the two parts capture different information.
- Estimation error bound: a mathematical guarantee on how far the estimate can be from the truth in finite samples; the paper says this bound shrinks as more forecast time points are used.
- Benchmarks: established competing forecasting methods used for comparison. · level: research-level

<details><summary>Original abstract</summary>

Functional time series often arise in network-linked settings. A representative example is the collection of age-specific mortality curves observed over time across geographically connected regions. Each region corresponds to a node in a graph, and connections between neighboring regions represent potential dependence in the mortality patterns. We refer to collections of functional time series connected through a graph as network-linked functional time series. Existing forecasting methods, however, typically either ignore the network structure or are not designed for functional observations on a graph. To address this, we develop a graph-temporal functional additive model (GTFAM) that combines a within-node temporal component with a cross-node graph component to forecast future functional observations. Regularization encourages the two components to capture distinct predictive information. We study the finite-sample properties of the proposed estimator by establishing an estimation error bound. Under suitable assumptions, this bound decreases as the number of forecast time points increases. Simulation studies show that GTFAM improves forecasting accuracy relative to several benchmarks. In an application to Japanese prefecture-level age-specific mortality data, the model achieves competitive forecasting performance while providing an interpretable decomposition.

</details>

## AI industry news

### [Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
*Julie Bort* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.25

- **In one sentence**: Amazon Web Services (AWS) reportedly released Ergo, its first internally developed open-weight AI model, positioned as a U.S.-made alternative that keeps enterprise prompts and data away from proprietary model makers.
- **In plain words**: Amazon's cloud division has put out a new AI model called Ergo that companies can download and run themselves. The article says the goal is to let businesses use AI without sending their questions and data to outside companies that keep their own models closed. The text is very short, so it gives no details on how Ergo performs or how it was built.
- **Why it matters**: Open-weight models, which can be downloaded and run on a company's own machines, are a growing alternative to closed services, so a major cloud provider entering this space is worth noting. The article's framing as a U.S. rather than Chinese model suggests a link to competition and trust concerns, but the text itself does not explain those concerns in depth.
- **Background needed**: - "Open-weight model": an AI system whose trained settings (weights) are publicly available, so others can download and run it, unlike closed services accessed only through a website or API.
- "Weights": the numerical settings a model learns during training; they determine how it responds.
- "Prompts" and "exhaust": the questions, instructions and data users send to an AI, and the trail of such data a service collects as a byproduct, which the headline suggests companies want to avoid sharing.
- "Enterprise": a business or organization, as opposed to individual consumers.
- AWS (Amazon Web Services): Amazon's cloud computing arm, which rents computing resources to businesses. · level: introductory

<details><summary>Original abstract</summary>

AWS's first internally developed open weight AI model is intended to be a U.S. (not Chinese) model that will protect enterprises from sharing their prompts and data with proprietary model makers.

</details>

### [Ambani’s Jio takes aim at the U.S. enterprise AI market in $480M venture with Accenture](https://techcrunch.com/2026/12/02/ambanis-jio-takes-aim-at-the-u-s-enterprise-ai-market-in-480m-venture-with-accenture/)
*Jagmeet Singh* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.15

- **In one sentence**: Reliance Jio and Accenture are setting up a $480M joint venture that will use Reliance's businesses to develop and test AI products and use Accenture's global customer base to sell them, with a focus on the U.S. enterprise AI market.
- **In plain words**: India's Reliance group, through its telecom arm Jio, is teaming up with the consulting and IT firm Accenture on a joint business worth $480 million. The partnership aims to build and try out artificial intelligence tools using Reliance's own companies, then sell them to large business customers through Accenture's worldwide client list. The article is a short announcement and gives few details beyond that.
- **Why it matters**: It shows a large Indian conglomerate moving into selling AI to businesses in the United States, a market dominated by existing tech firms. Whether it succeeds will depend on details the short article does not provide, such as the products, timelines, or ownership split.
- **Background needed**: - Reliance Industries is a large Indian conglomerate led by Mukesh Ambani; Jio is its telecom and digital services unit.
- Accenture is a global consulting and IT services company that works with many large corporations.
- A joint venture is a business that two companies create and share together, usually with a shared investment.
- "Enterprise AI" means artificial intelligence tools sold to companies and organizations, rather than to individual consumers.
- The article is brief and does not state the products, deal structure, or expected results, so conclusions about its impact are tentative. · level: introductory

<details><summary>Original abstract</summary>

The venture will use Reliance's businesses to develop and test AI products and tap Accenture's global customer base to sell them.

</details>

### [OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026)
** · `openai.com` · OpenAI News · relevance 0.14

- **In one sentence**: A short news item reporting that OpenAI and Amazon Web Services (AWS) are expanding their partnership to help enterprises improve cyber defenses and move AI into production use.
- **In plain words**: OpenAI, the company behind ChatGPT, and Amazon's cloud division AWS say they are widening their working arrangement. The stated aims are to help businesses strengthen their defenses against cyber threats and to get AI tools running in real day-to-day operations. The text is a single summary sentence, so it gives no details on how this will work.
- **Why it matters**: Large cloud providers and AI developers partnering on enterprise security and deployment shows where AI sales are heading. The text does not include specifics, so its practical impact is unclear beyond the announcement itself.
- **Background needed**: - OpenAI: developer of the GPT family of AI models and ChatGPT.
- AWS (Amazon Web Services): Amazon's cloud computing platform that hosts servers, storage and software for businesses.
- re:Invent: AWS's annual conference, where it typically announces new products and partnerships.
- "Into production": moving a tool from testing into live, everyday use in a company.
- "Cyber defenses": tools and practices that protect computer systems from attacks and intrusions.
- Enterprise: a large organization or business customer.
- The source text is very brief; check the full announcement for terms, products and timelines. · level: introductory

<details><summary>Original abstract</summary>

OpenAI and AWS are expanding their partnership to help enterprises strengthen cyber defenses and bring AI into production.

</details>

### [Huang defends China chip strategy, denies national security violations](https://techcrunch.com/2026/12/01/huang-defends-china-chip-strategy-denies-national-security-violations/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.13

- **In one sentence**: Nvidia CEO Jensen Huang, in congressional testimony, defended his company's sales of AI chips to China and denied export control violations, while addressing his ties to a suspected Chinese intelligence asset.
- **In plain words**: Nvidia's chief executive, Jensen Huang, appeared before Congress to explain why his company sells advanced AI chips to China. He said the company has not broken rules that limit such exports, and he discussed his relationship with a person suspected of working for Chinese intelligence. The article is short and does not give details of the testimony beyond these points.
- **Why it matters**: Chips are a central part of the US-China technology rivalry, and national security concerns can shape what companies are allowed to sell. The text does not show what lawmakers decided or whether any charges followed, so the outcome remains unclear.
- **Background needed**: - Export controls are US government rules that restrict selling certain technologies, such as advanced AI chips, to specific countries, including China.
- Nvidia makes the graphics processors widely used to train and run AI systems.
- Congressional testimony is a formal statement given under oath to lawmakers, often during an investigation.
- "Suspected Chinese intelligence asset" means a person thought to be working for or helping Chinese state intelligence; the article does not confirm details.
- National security scrutiny refers to government review of whether business activity could help a foreign rival's military or spying efforts. · level: introductory

<details><summary>Original abstract</summary>

Nvidia CEO Jensen Huang defended selling AI chips to China in congressional testimony, denying export control violations and addressing his relationship with a suspected Chinese intelligence asset amid national security scrutiny.

</details>

### [SpaceX is planning to launch $19 billion of chips into space every year](https://techcrunch.com/2026/12/01/spacex-is-planning-to-launch-19-billion-of-chips-into-space-every-year/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.11

- **In one sentence**: A short news item reporting that SpaceX and Nvidia have disclosed a chip configuration for Elon Musk's planned "Starmind" satellite constellation, with a headline claim of roughly $19 billion in chips launched into space each year.
- **In plain words**: The article is about a plan by the rocket and satellite company SpaceX, working with the chipmaker Nvidia, to put computer chips into orbit as part of a future group of satellites called Starmind. The headline says the plan would involve about $19 billion of chips launched each year. The text itself is only one sentence, so it gives no details on how many chips, what they would do, or when this would happen.
- **Why it matters**: Putting large amounts of computing hardware in orbit would be an unusual idea, and it ties together space launch and AI chip supply. However, the text is too thin to judge how realistic the plan is, and the figure comes only from the headline.
- **Background needed**: - SpaceX is Elon Musk's rocket and satellite company; it launches satellites and runs a large satellite network.
- Nvidia makes graphics processors (GPUs), the chips widely used to train and run AI systems.
- A "constellation" is a group of satellites working together, usually in coordinated orbits.
- "Starmind" is named only in this article; no other description of it is given here.
- Chip "configuration" means how the chips are arranged and set up in the system; the text does not explain the specifics.
- The $19 billion figure is a dollar value of hardware per year, not a count of chips or a confirmed budget. · level: introductory

<details><summary>Original abstract</summary>

SpaceX and Nvidia revealed the chip configuration for Elon Musk's future Starmind constellation.

</details>

## Model architectures and training

### [Cognitive Chunking in Digital Brains? Function-Specific Expert Sets in Mixture of Experts Language Models (Preliminary Report)](https://arxiv.org/abs/2612.00738)
*Jei Blanchard* · `cs.LG` · arXiv:2612.00738v1 · relevance 0.31

- **In one sentence**: A preliminary study of Qwen3-30B-A3B, a mixture-of-experts language model, finds that which experts are activated (measured by their contribution to layer output) depends more on the task function (reading, reasoning, writing, tool use) than on the domain (math or code), with implications for expert caching.
- **In plain words**: Large language models are often built from many specialist sub-networks, and only a few of them handle each word. This preliminary report asks whether that choice follows the meaning of the text or the kind of work the model is doing. The authors ran one model on 400 math and coding problems under four kinds of work (reading, reasoning, writing, tool use) and found that the kind of work explained more of the variation in which specialists were used than the subject did.
- **Why it matters**: If expert use is organized by function and stays fairly consistent across problems, a system could keep the likely experts in fast memory and load the rest only when needed, which might let these models run on less expensive hardware. The text only suggests this link; it does not test caching or measure memory savings, and the study covers one model and two domains.
- **Background needed**: - Mixture of Experts (MoE): a model design where a router sends each token to a small subset of many expert sub-networks, so only part of the model runs per token.
- Routing: the step that decides which experts handle a given token.
- Expert caching: keeping frequently needed experts in fast memory to reduce the hardware needed to serve the model.
- Traces: recorded runs of the model on a problem, here 1,600 in total.
- Variance explained (48% for function, 37% for domain): the share of differences in expert use attributed to each factor.
- Contribution to layer output: a measure of how much each expert actually changes the result, rather than just how often it is picked.
- Chance overlap: the amount of shared experts expected if choices were random; the study found less overlap than this across functions. · level: research-level
- Matched keywords: mixture of experts

<details><summary>Original abstract</summary>

Mixture of Experts (MoE) language models route tokens to a subset of experts, but it is not yet clear whether routing follows the meaning of the text or what the model does with it. To investigate this, we identified and tested four common functions a model can perform when working on a problem - reading, reasoning, writing, and tool use - across two domains, mathematics (math) and programming (code). We ran Qwen3-30B-A3B on 400 problems under each of the four functions, generating 1,600 traces. We measured expert use by each expert's contribution to layer output, rather than by frequency of selection. We found that function accounted for 48% of the variation in expert use and domain for 37%; experts used for different functions within the same problem overlapped less than chance would predict, and the difference persisted for identical tokens. Our results suggest that expert use is organized by function and stable enough across items to support expert caching mechanisms, which would reduce the memory needed to serve these models outside high-performance data centers.

</details>

### [Beyond Reweighting: Architectural Post-Training for Reasoning LLMs](https://arxiv.org/abs/2612.02014)
*BoHao Chen* · `cs.AI` · arXiv:2612.02014v1 · relevance 0.28

- **In one sentence**: Proposes Architectural Post-Training (APT), which rewires a pretrained reasoning language model's computation graph, freezes the backbone, and trains only inserted modules, illustrated with a decision head and a looped three-stage Transformer.
- **In plain words**: Today, adapting AI reasoning models mostly means changing their training data or the instructions wrapped around them, without changing how the model computes. This paper proposes changing the model's internal structure instead: it adds new modules to a pretrained model, keeps the original parts frozen, and trains only the new pieces. The authors give two examples, one that makes a model decide quickly with stated probabilities instead of writing long step-by-step reasoning, and one that loops a middle section of the network to do more hidden computation.
- **Why it matters**: It offers a different axis for post-training, the model's architecture rather than its data, which could cut the cost of building new reasoning behavior. The text only sketches two instantiations and a proposed evaluation protocol, so whether the approach works well in practice is not shown here.
- **Background needed**: - Pretraining: the large initial training on general text that gives a model its knowledge.
- Post-training: further tuning (for example on examples or feedback) that shapes behavior after pretraining.
- Chain-of-thought: a model writing out intermediate reasoning steps as text before answering.
- Transformer: the neural network design used by most current language models, organized into stacked layers.
- Frozen parameters: weights that are kept fixed during further training, so only added parts learn.
- Looped or recurrent computation: reusing the same block of layers several times on the input to get more computation without writing more text.
- SWE-bench Verified: a public benchmark of fixing real software bugs, used here to measure cost in time and tokens. · level: research-level
- Matched keywords: transformer, pretraining, architecture

<details><summary>Original abstract</summary>

Adaptation of reasoning language models is dominated by data-driven post-training: parameter reweighting tunes the values of existing parameters and harness adaptation tunes the surrounding scaffold, but neither changes what the model computes. We propose Architectural Post-Training (APT), a post-training paradigm whose primary free variable is the architecture rather than the data: APT rewires the pretrained computation graph in place, freezes the backbone, and trains only the inserted modules, preserving the world knowledge and behavioral conventions acquired during pretraining and post-training while costing orders of magnitude less data and compute than training a new architecture from scratch. We validate the paradigm on two model families that are otherwise trained from scratch. Attaching a decision head to a long-context reasoning model turns it into an instant decision model that emits explicit probabilities over a small action set in a single step, replacing verbose chain-of-thought generation with committed decisions. Splitting the Transformer into three stages and iterating a frozen middle core a variable number of times turns it into a looped reasoner, trading explicit chain-of-thought tokens for latent computation. These instantiations are evidence for the paradigm, not its definition. We separate the loosely related work that circulates under the "System One model" and "Recursive Language model" labels, formulate APT as constrained adaptation of new modules, specify an evaluation protocol on a public leaderboard and on SWE-bench Verified in both wall-clock time and token consumption, and provide a reference implementation.

</details>

## Machine learning theory

### [Fine-Grained Analysis of Adam's Implicit Bias Near the Minimizer Manifold](https://arxiv.org/abs/2612.00236)
*Kaixin Zhang, Haodong Wen, Xinghan Li et al.* · `cs.LG` · arXiv:2612.00236v1 · relevance 0.28

- **In one sentence**: This paper derives limiting dynamics and the resulting implicit bias of Adam and related adaptive gradient methods for the regime where the second-moment decay scales as 1-β2 = Θ(η^α) with 1 ≤ α < 2, extending prior analysis of the α = 2 case.
- **In plain words**: Training a neural network means nudging its settings until its error is low, and many different settings can reach low error. This paper studies which of those settings Adam, a widely used training method, tends to settle on. It covers a range of how fast Adam's internal running averages update relative to the step size, and reports what Adam prefers in that range, including a case where an extra drift term changes the outcome.
- **Why it matters**: Understanding which solutions an optimizer favors helps explain why trained models generalize, and the paper extends an existing characterization to a wider range of settings. Its practical relevance beyond the stated scaling regimes is not established in the text.
- **Background needed**: - Gradient descent: iteratively adjusting parameters to reduce a loss (error) function.
- Implicit bias: the tendency of a training method to pick particular solutions among many that fit the data equally well.
- Adam: an adaptive optimizer that keeps running averages of gradients and their squares to set per-parameter step sizes.
- Learning rate η: the step size; β2 is the decay factor of the squared-gradient average, so 1−β2 sets how quickly that average updates.
- Timescales: the parameters and Adam's preconditioner (the per-parameter scaling) can move at different speeds, which complicates analysis.
- Minimizer manifold: a set of parameter settings that all achieve minimal loss.
- Sharpness: a measure of how sensitive the loss is to small parameter changes; flatter minima are often linked to better generalization.
- Label noise: randomly corrupted training labels, used here to probe the dynamics. · level: research-level
- Matched keywords: implicit bias

<details><summary>Original abstract</summary>

The implicit bias of stochastic gradient descent (SGD) has been widely studied. But the implicit bias of Adam, one of the most widely used adaptive gradient methods (AGMs), remains less well understood. A key difficulty is that the model parameters and the adaptive preconditioner evolve on different timescales, depending on how $1-\beta_2$ scales with the learning rate $\eta$, where $\beta_2$ is the second-moment decay coefficient. Under the scaling $1-\beta_2=\Theta(\eta^2)$, termed the "2-scheme", Li et al. (2025) characterized Adam's dynamics near a manifold of loss minimizers and showed that Adam implicitly reduces a form of sharpness different from that associated with SGD. In practice, however, $1-\beta_2$ can be much larger than $\eta^2$, motivating the study of the scaling $1-\beta_2=\Theta(\eta^\alpha)$ with $\alpha < 2$. In this work, we resolve the case where $1 \leq \alpha < 2$. We derive the limiting dynamics of AGMs, including Adam, over $O(\eta^{-2})$ iterations and characterize the resulting implicit bias with $1 \leq \alpha < 2$, along with the convergence guarantees for approaching and remaining near the minimizer manifold. Under label noise, we recover the sharpness characterization of the 2-scheme for $1 < \alpha < 2$, while an additional drift arising from third-order terms leads to a different implicit bias at $\alpha=1$. To obtain these results, we develop a new framework for analyzing coupled stochastic dynamics with multiple timescales near a manifold. Technically, this framework generalizes the ideas of Katzenberger (1991) and sheds light on the limiting behavior characterization of a broader class of stochastic processes.

</details>

### [Conformal Structure Optimisation under a Matched Guarantee](https://arxiv.org/abs/2612.00622)
*Fanyi Wu, Zihan Yu, Samuel Kaski et al.* · `cs.LG` · arXiv:2612.00622v1 · relevance 0.22

- **In one sentence**: The paper builds and optimises Bayesian conformal prediction sets that use highest predictive density regions under multimodal predictive distributions, and compares conformal optimisation strategies under a PAC coverage guarantee.
- **In plain words**: Conformal prediction is a way to attach a range of likely answers to a model's prediction, with a statistical promise that the true answer falls inside the range as often as stated. This paper asks when a Bayesian version, which uses the most probable regions of the model's predicted distribution, gives smaller and more useful ranges. The authors report that these regions shrink the sets by up to 47% in their tests, with the biggest gains when the possible outcomes form clearly separated clusters.
- **Why it matters**: Smaller prediction sets with the same coverage promise matter for any decision that relies on uncertainty ranges, such as medical or safety settings. The text is only an abstract, so the reported gains and their conditions are as far as the evidence goes; the details of the experiments are not available here.
- **Background needed**: - Prediction set: a range or collection of candidate outcomes given instead of a single guess.
- Coverage guarantee: a promise that the set contains the true outcome at least a stated fraction of the time.
- Conformal prediction: a model-agnostic method that calibrates such sets using held-out data.
- Posterior predictive distribution: the Bayesian forecast of new outcomes, given the data seen so far.
- Highest predictive density (HPD) region: the smallest region containing a chosen share of the forecast probability.
- Multimodal: having several separate peaks, rather than one.
- PAC guarantee: a probably-approximately-correct promise that the coverage holds with high probability over the calibration data. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Conformal prediction (CP) is a widely used model-free uncertainty quantification technique that provides prediction sets with finite sample statistical coverage guarantees. While CP guarantees marginal coverage, the size and shape of its prediction sets depend on the choice of non-conformity scores and the underlying predictive model. When the underlying predictive model is complex or multimodal, incorporating the highest predictive density (HPD) regions derived from Bayesian posterior predictive distributions can give more adaptive and substantially smaller prediction sets. However, it remains unclear when and to what extent HPD regions improve CP set efficiency, and how different conformal optimisation strategies affect this improvement. Here, we provide a systematic construction and optimisation framework for Bayesian CP under multimodal predictive distribution, and study when HPD set geometry produces material efficiency gains. We also evaluate different conformal optimisation approaches under the same PAC coverage guarantee and quantify their relative efficiency across unimodal, multimodal, overlapping distributions, and under model misspecification. Across the four settings, HPD candidates reduce CP set size by up to 47%. The gain will be the most obvious when the multimodal distribution is well-separated. Our results also demonstrate that Bayesian CP-set efficiency depends jointly on HPD geometry, statistical coverage, data splitting allocation, and the characteristics of the optimisation parameters.

</details>

## Large language models

### [Evaluating Sparse, Dense, and Hybrid Retrieval-Augmented Generation for Sinhala Question Answering](https://arxiv.org/abs/2612.01982)
*Aneegha Thithiesha Mahabaduge, Nisansa de Silva* · `cs.CL` · arXiv:2612.01982v1 · relevance 0.16

- **In one sentence**: An empirical comparison of sparse (BM25), dense (BGE-M3), and hybrid retrieval for retrieval-augmented question answering in Sinhala, across three datasets and three language models, with paired bootstrap significance testing and human evaluation of lexical metrics.
- **In plain words**: Language models often answer questions better when they first look up relevant passages from a document collection. This paper checks how well that works for Sinhala, a language with far fewer resources than English. The authors compared three ways of searching for passages and tested the answers from three language models on three Sinhala question datasets.
- **Why it matters**: Most retrieval-augmented generation research is done in English, so results for lower-resource languages like Sinhala are less well known. The paper's main message is that search quality limits answer quality, since perfect ("oracle") retrieval beat the hybrid method in most comparisons. The text does not say how these findings would transfer to other languages.
- **Background needed**: - Retrieval-augmented generation (RAG): the model is given passages found by a search step before it writes an answer.
- Sparse retrieval (BM25): ranks documents by exact keyword overlap.
- Dense retrieval (BGE-M3): uses neural embeddings to match meaning, not just words.
- Hybrid retrieval: combines keyword and meaning-based search.
- Oracle retrieval: uses the known correct passages, giving an upper bound.
- Paired bootstrap test: a statistical check of whether one system's score advantage is likely real rather than chance.
- Sinhala: an Indic language with its own script and relatively little digital text resources. · level: intermediate

<details><summary>Original abstract</summary>

Retrieval-Augmented Generation (RAG) can improve question answering by providing language models with relevant external context, but its effectiveness for Sinhala remains underexplored. This study evaluates sparse, dense, and hybrid retrieval strategies for Sinhala question answering across three datasets: SQAD, SiQuAD, and SinhalaMMLU. We compare BM25, dense retrieval using BGE-M3, and hybrid retrieval, alongside no-retrieval and oracle conditions where applicable, and evaluate downstream generation using three language models. On SQAD and SiQuAD, BGE-M3 substantially outperformed BM25, while hybrid retrieval achieved the strongest overall retrieval performance. Hybrid retrieval also generally achieved the best non-oracle generation performance across all three datasets. Paired bootstrap analysis found that 87 of 126 generation-level comparisons were statistically significant, with hybrid retrieval outperforming the no-retrieval baseline in all 27 comparisons. Oracle retrieval significantly outperformed hybrid retrieval in 16 of 18 comparisons where available, indicating that retrieval errors remain an important limitation. Human evaluation further highlighted the limitations of automatic lexical metrics for Sinhala answers. These findings demonstrate the importance of retrieval quality for Sinhala RAG.

</details>

### [Tree-Constrained Adaptive Coverage Search for Knowledge Extraction Attacks against Retrieval-Augmented Generation](https://arxiv.org/abs/2612.00801)
*Wenyun Li, Guiping Cao, Xiangyuan Lan et al.* · `cs.CL` · arXiv:2612.00801v1 · relevance 0.14

- **In one sentence**: TCACS is a black-box knowledge extraction attack that uses a topic taxonomy and a tree-structured frontier search, guided by novelty and redundancy signals, to recover corpus chunks from RAG systems under limited query budgets.
- **In plain words**: Many AI tools answer questions by first looking up passages in a private document collection, a setup called retrieval-augmented generation (RAG). This paper studies how an outsider who can only ask questions might gradually pull out the sensitive text stored in that collection. The authors propose a method that organizes possible topics as a tree, finds which branches relate to the hidden documents, and searches more widely and then more deeply where new content keeps appearing. The paper reports that this method recovered more content than existing approaches in most of its tests.
- **Why it matters**: It points to a concrete privacy risk: a RAG system can leak its underlying documents through ordinary-looking queries, even when defenses are applied at different stages. The text reports results only on three datasets and three commercial RAG backbones, so how far it generalizes is not established here.
- **Background needed**: - RAG: an AI system that retrieves passages from a document store and uses them to write answers.
- Knowledge extraction attack: repeatedly querying a system to reconstruct the private data behind it.
- Black-box: the attacker sees only inputs and outputs, not the internals.
- Chunk Recovery Rate: the share of stored text pieces (chunks) the attack manages to reconstruct.
- Shadow response: an answer generated without retrieval, used as a reference to spot where the target's answer differs.
- Taxonomy: a structured hierarchy of topics, here used to guide which queries to send.
- Exploration vs. exploitation: trying new areas versus digging deeper into productive ones. · level: intermediate

<details><summary>Original abstract</summary>

Retrieval-augmented generation (RAG) enhances the reliability of large language models by grounding their outputs in external knowledge bases. However, the same retrieval interface can be exploited by knowledge extraction attacks (KEAs) to systematically recover sensitive corpus content. Existing KEAs often assume prior knowledge of corpus topics and lack an effective mechanism for balancing broad exploration with focused exploitation, leaving long-tail knowledge poorly covered under limited query budgets. To address these limitations, we propose Tree-Constrained Adaptive Coverage Search (TCACS), a black-box extraction framework that probes a dataset-agnostic taxonomy and uses semantic discrepancies between target and retrieval-free shadow responses to identify corpus-relevant branches. TCACS then performs feedback-aware frontier search, combining structural priors with novelty--redundancy signals to prioritize promising regions and progressively refine saturated nodes. Experiments across three datasets and three commercial RAG backbones show that TCACS achieves the best or tied-best results in 24 of 27 settings, improving the Chunk Recovery Rate by up to 12.07% over the strongest baseline. Its resilience to defenses at different RAG stages further exposes the difficulty of preventing cumulative leakage through natural interactions, highlighting practical privacy risks in deployed RAG systems.

</details>

## Computer vision

### [Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models](https://arxiv.org/abs/2612.00656)
*Hikaru Shijo, Yutaka Yoshihama, Yasunori Ishii et al.* · `cs.CV` · arXiv:2612.00656v1 · relevance 0.13

- **In one sentence**: A fine-tuning method for CLIP-style vision-language models that uses soft visibility scores from a large vision-language model to penalize contrastive alignment with attributes not present in the image, evaluated on CUB and Oxford-IIIT Pet.
- **In plain words**: Image-and-text AI models like CLIP can confidently claim an image has a feature, such as a bird's wing color, that is not actually visible in it. This paper proposes a way to retrain these models so they stop rewarding matches to features that are likely absent. The authors report that the approach reduces these made-up attributes on two image datasets (bird species and pet breeds) while also improving classification.
- **Why it matters**: Hallucination, where a model asserts things it cannot see, limits how far zero-shot image recognition can be trusted. The idea of explicitly penalizing absent concepts, rather than only ranking matches against mismatches, may be relevant to making such models more reliable. The text is brief and reports results on only two datasets, so its broader impact is not yet clear.
- **Background needed**: - CLIP: a model trained to match images with text descriptions, so it can classify images by comparing them to written labels without task-specific training (zero-shot recognition).
- Contrastive learning: a training method that pulls matching image-text pairs together in an embedding space (a numeric representation) and pushes mismatched pairs apart.
- Hallucination: in AI, a confident output that is not supported by the input, here claiming a visual attribute that is not in the picture.
- Large vision-language model (LVLM): a bigger AI model that takes images and text and answers questions about them; here it provides visibility scores.
- Soft visibility score: a graded estimate (rather than yes/no) of how likely a concept is visible in the image.
- CUB and Oxford-IIIT Pet: standard labeled image datasets of bird species and pet breeds, used as test benchmarks. · level: intermediate

<details><summary>Original abstract</summary>

Vision-Language Models (VLMs) such as CLIP achieve strong performance in zero-shot recognition, but often suffer from hallucination, assigning high confidence to visual attributes absent from the image. This issue arises because conventional contrastive learning optimizes only relative similarity between positive and negative pairs and does not explicitly penalize alignment with absent concepts. In this work, we propose a fine-tuning framework to mitigate hallucination in VLMs. Based on concept visibility scores predicted by a large vision-language model (LVLM), we introduce a contrastive learning objective with soft concept visibility that aligns image embeddings with visually supported concepts while suppressing responses to likely invisible ones. Experiments on CUB and Oxford-IIIT Pet show that the proposed method effectively reduces hallucinated attributes while improving classification performance.

</details>

### [Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution](https://arxiv.org/abs/2612.00983)
*Luyang Xiao, Zijiu Yang, Yong Liu et al.* · `cs.CV` · arXiv:2612.00983v1 · relevance 0.12

- **In one sentence**: Proposes XSR, a one-step diffusion model for real-world image super-resolution that uses x-prediction (predicting the clean image features directly) and is distilled from a multi-step model to improve fidelity to the low-resolution input.
- **In plain words**: This paper is about making blurry or low-quality photos sharper without inventing details that aren't really there. Existing AI methods that do this often make textures that look good but do not match the original small image. The authors train a model that predicts the clean image directly, and then compress its many processing steps into a single step so it runs faster.
- **Why it matters**: Faithfulness to the input is a known weak point of generative upscalers, so a method that targets it while also cutting inference to one step may matter for practical photo restoration. The text reports state-of-the-art results on several benchmarks, but the abstract gives no specific numbers, so the size of the gain is not something I can judge from this text alone.
- **Background needed**: - Image super-resolution: recovering a high-resolution image from a low-resolution one.
- Diffusion models: generative AI that creates images by gradually removing noise, usually over many steps.
- Fidelity vs. perceptual quality: whether the output matches the input faithfully versus simply looks realistic.
- x-prediction vs. velocity prediction: two ways a network can be trained to remove noise; the paper says x-prediction (predicting the clean image itself) is more accurate here.
- DiT (diffusion transformer): a transformer-based diffusion architecture.
- LoRA adapters: small add-on weight modules that adapt a large pre-trained model cheaply.
- Distillation: training a fast student model to mimic a slower teacher model, here reducing many steps to one. · level: research-level

<details><summary>Original abstract</summary>

Diffusion models substantially improve perceptual quality in real-world image super-resolution through rich generative priors. However, existing methods still struggle to preserve fidelity to the low-resolution input, often leading to inconsistencies in reconstructed textures. Recently, JiT has demonstrated that x-prediction, which directly predicts clean features, enables more accurate denoising than velocity prediction, offering a new perspective for improving reconstruction fidelity. Motivated by this insight, we propose XSR, a one-step x-prediction diffusion model for faithful image super-resolution. Specifically, we introduce a training-friendly three-stage training pipeline: (i) training a multi-step super-resolution model by integrating low-resolution guidance into the attention mechanism of a pre-trained DiT-based diffusion model; (ii) developing an x-Predict transformation block alongside LoRA adapters in the model, enabling it to directly predict clean features from noisy ones; and (iii) distilling the multi-step super-resolution model into a one-step super-resolution model. As a result, XSR achieves state-of-the-art performance in both reconstruction fidelity and perceptual quality across multiple benchmark datasets while enabling efficient inference with only a single diffusion step.

</details>

## Reinforcement learning

### [$\delta$-APO: Domain Adaptive Policy Optimization for Large Multimodal Learning](https://arxiv.org/abs/2612.02008)
*Thanh-Dat Truong, Huu-Thien Tran, Vinh-Tiep Nguyen et al.* · `cs.LG` · arXiv:2612.02008v1 · relevance 0.30

- **In one sentence**: The paper proposes δ-APO, a reinforcement-learning method that adapts large multimodal models to unlabeled target domains using sequence-level rewards derived from Maximum Mean Discrepancy objectives, with Group Relative Policy Optimization as the update rule.
- **In plain words**: Large AI models that read images and text often perform worse when deployed on data that looks different from their training data, and the new data usually has no answer labels. This paper proposes a way to adjust such a model using only labeled examples from the original data and unlabeled examples from the new setting. It does this by giving the model scores on its own answers, based on how closely its behavior matches the original domain and how consistent its answers are with the input.
- **Why it matters**: Adapting models without labels for each new setting is a practical problem for deployed AI systems, so the approach may matter for that use. The text reports state-of-the-art results on several benchmarks, but gives no specific numbers in the excerpt, so the strength of that claim is hard to judge from this text alone.
- **Background needed**: - Large Multimodal Model (LMM): an AI model that handles both images and text.
- Distribution shift: when the data a model sees at deployment differs from its training data.
- Unsupervised domain adaptation: adjusting a model to a new data source without answer labels for that source.
- Reinforcement learning (RL): training by giving the model reward scores on its outputs and updating it to get higher scores.
- Policy gradient: the update direction that increases expected reward.
- Group Relative Policy Optimization (GRPO): an RL method that scores a group of sampled answers against each other, avoiding a separate value model.
- Maximum Mean Discrepancy (MMD): a statistical distance measuring how different two sets of data samples are.
- Frozen reference model: a fixed copy of a model whose internal representations are used but not trained.
- Target-risk bound: a mathematical guarantee on expected error in the new domain. · level: research-level
- Matched keywords: policy gradient, reward model

<details><summary>Original abstract</summary>

Large Multimodal Models (LMMs) encounter distribution shifts when deployed in environments without target response annotations. Unsupervised domain adaptation addresses this setting, but adapting variable-length responses requires feedback that guides transfer while preserving multimodal correctness. To address this problem, we propose Domain-Adaptive Policy Optimization DAPO or ($\delta$-APO), which derives sequence-level rewards from labeled source pairs and unlabeled target inputs without a learned reward model. Our $\delta$-APO approach presents two complementary signals: a domain discrepancy reward that guides target behavior toward correct source behavior, and a compatibility reward that discourages input-inconsistent alignment. Both arise as analytical witnesses of explicit Maximum Mean Discrepancy objectives over frozen reference-model representations. Group Relative Policy Optimization uses these rewards to update the LMM without human preferences or a learned value function. We establish that the dual rewards recover the adaptation policy gradient, characterize compatibility separation, and derive a target-risk bound under behavior sufficiency. Experimental results across different multimodal domain adaptation benchmarks show the State-of-the-Art (SOTA) performance of our proposed method.

</details>

### [Instability of Meta-Learning Intrinsic Rewards for Policy Gradient Reinforcement Learning](https://arxiv.org/abs/2612.00694)
*Dilith Jayakody, Domenic Rosati, Janarthanan Rajendran* · `cs.LG` · arXiv:2612.00694v1 · relevance 0.23

- **In one sentence**: The paper shows that meta-learned intrinsic rewards (LIRPG-style) collapse to near-random policies in high-dimensional domains with a shared encoder, attributes this to dense, non-stationary rewards producing large, high-variance value losses that swamp encoder updates, and reports that decoupling policy and value optimization via phasic policy gradient methods helps.
- **In plain words**: Reinforcement learning systems learn by trying actions and getting rewards, and sometimes a learned "bonus" signal is added to nudge them along. This paper studies a known method for learning such bonus signals and finds that, in complex inputs like images, it can fail badly, with the agent's behaviour falling to near-random, especially when it relies only on these bonus signals. The authors trace the cause to the bonus signal changing constantly and being dense, which creates large, noisy training errors that drown out the learning of the action-choosing part of the system; separating the two learning tasks was a simple fix that worked in their tests.
- **Why it matters**: It points to a specific, reproducible weakness in a foundational line of work on learned rewards, which matters for anyone building agents that learn from self-generated signals. The text does not show how broadly the fix generalises beyond the domains it tested, so its wider significance is uncertain.
- **Background needed**: - Reinforcement learning: an agent learns by acting and receiving reward signals.
- Extrinsic vs. intrinsic reward: external task reward versus an internal bonus the agent gives itself to encourage exploration or learning.
- Meta-learning: learning how to learn, here learning the intrinsic reward function itself.
- Policy gradient: a method that adjusts the agent's action-choosing rules directly based on reward.
- Value function: a learned estimate of future reward, used to guide policy updates.
- Shared encoder: one neural network front end (e.g., processing images) feeding both the policy and value parts, so their training losses both change it.
- Phasic policy gradient: a variant that trains policy and value with separate updates to reduce interference. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Meta-learned intrinsic rewards are a powerful tool for shaping policy learning in reinforcement learning, particularly when extrinsic rewards are sparse, delayed, or unavailable. Learning Intrinsic Rewards for Policy Gradient (LIRPG) RL methods introduced this paradigm and serves as the foundation on which subsequent meta-learned intrinsic reward methods are built. While LIRPG and LIRPG-based methods have shown strong results in low-dimensional domains, their behavior in high-dimensional domains, where the policy and value networks use a shared encoder, remains poorly understood. In this work, we analyze meta-learned intrinsic rewards in high-dimensional domains and uncover a consistent failure mode, particularly when training with intrinsic rewards alone, where performance collapses to near-random behavior. We identify the root cause as dense, non-stationary intrinsic rewards inducing large and high-variance value losses that dominate shared encoder updates, suppressing policy learning. We further demonstrate that decoupling policy and value optimization, using existing phasic policy gradient methods, is one simple and effective approach to addressing this issue.

</details>

## AI safety and alignment

### [CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models](https://arxiv.org/abs/2612.01116)
*Saikat Mondal, Deeksha Varshney, Mamta et al.* · `cs.CL` · arXiv:2612.01116v1 · relevance 0.25

- **In one sentence**: CulturaVerse is a black-box, single-turn jailbreak framework that rewrites harmful queries using culturally grounded figurative language in six Indian languages and reports high attack success rates across 13 LLMs.
- **In plain words**: Chatbots are trained to refuse harmful requests, but people can try to get around that by rewording the request. This paper tests a new way of rewording: it expresses the same harmful request using local cultural references, symbols, and figures of speech in English, Bengali, Hindi, Marathi, Punjabi, and Urdu. The authors report that this approach weakened the safety behavior of most of the 13 models they tested, with some models refusing very rarely.
- **Why it matters**: It points to a gap in safety testing: defenses that work on plain or translated prompts may miss harmful intent hidden in culturally specific language, which matters for multilingual deployments. The text does not describe defenses or how broadly the results generalize beyond the models and languages tested, so the practical impact is still unclear.
- **Background needed**: - Jailbreak attack: a prompt crafted to get an AI model to produce content its safety training should block.
- Alignment and post-training: methods such as instruction tuning and preference optimization that teach models to refuse harmful requests.
- Attack Success Rate (ASR): the share of attack prompts that get a non-refusal or harmful answer; higher means the model is more vulnerable.
- Black-box, single-turn: the attacker sees only inputs and outputs, and uses one prompt per request, with no back-and-forth.
- Multilingual safety: safety training is often tested mainly in English, so behavior in other languages can differ.
- Figurative language: metaphor, symbolism, and idiom, which can hide meaning from simple keyword filters. · level: intermediate
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Large language models (LLMs) are aligned through instruction tuning, preference optimization, and other post-training techniques intended to align their behavior with human values and safety policies. These techniques aim to make models refuse requests for harmful content. However, aligned LLMs still remain vulnerable to jailbreak attacks that preserve harmful intent while altering the surface form of a request. While prior work has examined multilingual jailbreaks, most approaches rely on translated prompts or generic stylistic obfuscation, and overlook harmful intent expressed through culturally grounded figurative language. In this work, we introduce CulturaVerse, the first multilingual attack framework to evaluate robustness of LLM safety alignment using culturally grounded figurative transformations across Indian languages. CulturaVerse transforms harmful queries using language-specific cultural references, symbolism, and figurative expression across English, Bengali, Hindi, Marathi, Punjabi, and Urdu. We evaluate 12 open-source and one proprietary LLMs under a black-box single-turn setting. Our experiments demonstrate that CulturaVerse significantly weaken the safety alignment across models and languages. Large models such as Gemma3-27B and Gemini2.0-Flash frequently achieve more than 93% Attack Success Rates (ASR) on average with very low refusal behavior, while models focused on Indian languages such as Krutrim-1 and Sarvam-M also exhibit substantial vulnerabilities across Indian languages

</details>

### [Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior](https://arxiv.org/abs/2612.00242)
*Daniel Vennemeyer, Saptarshi Ghosh, Yidan Jin et al.* · `cs.CL` · arXiv:2612.00242v1 · relevance 0.19

- **In one sentence**: The paper proposes Natural Language Dictionaries (NLD), which learns a small set of natural-language descriptions of an LLM behavior (such as sycophancy) from examples, trains each as a soft prompt that rates responses, and pairs each with activation directions that track and steer it, reporting gains over PCA and sparse autoencoders on social sycophancy, deception, and emotion.</one_liner>
<parameter name="plain">Researchers often lump a broad behavior, such as a chatbot flattering users, into one category, but different responses may reflect different underlying tendencies inside the model. This paper offers a method that automatically learns a short list of plain-language labels for those separate tendencies, along with internal signals in the model that match each label. According to the text, the labels match their internal signals more closely than those from two common automated methods, and they hold up on new datasets.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text to generate responses.
- Sycophancy: a model telling users what they want to hear, such as agreeing or praising excessively.
- Activations: the internal numerical signals a neural network produces while processing an input.
- Steering: nudging a model's internal signals in a chosen direction to change its behavior.
- Soft prompt: a learned, trainable block of input embeddings that guides the model, not written in ordinary words.
- PCA (principal component analysis): a standard method that finds the main directions of variation in data.
- Sparse autoencoder (SAE): a tool that breaks internal activations into a larger set of simpler, mostly-inactive features.
- Expert taxonomy: a categorization of behaviors made by human specialists. · level: research-level
- Matched keywords: deception, sycophancy

<details><summary>Original abstract</summary>

Large language model (LLM) research often treats broad behaviors such as sycophancy as a single unit. Yet responses that share a broad behavior can reflect separate underlying behaviors. One sycophantic response may agree with the user, while another praises them. These are more than differences in wording, since the model itself represents these behaviors separately. But splitting a broad behavior by hand may miss this internal structure, and methods such as PCA and sparse autoencoders (SAEs) produce descriptions that often sound plausible but fail to track their directions. We propose Natural Language Dictionaries (NLD), which learns a small set of natural-language descriptions directly from examples of the behavior. Each description starts as a trainable soft prompt that the model uses to rate how strongly a response expresses it. NLD trains these prompts so that their ratings together explain how responses with the behavior differ from one another, and then finds directions in the model's activations that track and steer each one. Across social sycophancy, deception, and emotion, NLD's descriptions consistently match their directions more closely than those of PCA and SAEs. NLD dictionaries are also more selective, as steering along one entry changes its own behavior more than the others. Finally, both NLD's descriptions and its directions detect the behavior in new datasets, matching or exceeding PCA, SAEs, and expert taxonomies.

</details>

## Interpretability

### [A Time Series is Worth 24 Features: Reading Time Series Shapes with Sparse Autoencoders](https://arxiv.org/abs/2612.01593)
*Ilya Kuleshov, Artyom Sabitov, Alexey Zaytsev* · `cs.LG` · arXiv:2612.01593v1 · relevance 0.25

- **In one sentence**: The paper trains a sparse autoencoder on a vision-language model's internal activations for time-series plots, using palette augmentations to split features into content (signal shape) and style (color) banks, and finds that the content bank carries most of the information the model uses to answer questions.
- **In plain words**: Some AI models can look at a chart of data and answer questions about it, such as whether a line is rising or has spikes. This paper asks which parts of the model's internal signals actually track the data rather than the chart's colors. The authors recolored the same plots to teach a tool to separate "what the data looks like" from "how the chart is colored," and then removed each group to see what the model relied on.
- **Why it matters**: Showing that a model's internal features can be split into meaningful parts, and that one part does most of the work, is a useful step toward checking why AI systems answer as they do. The text does not say how far the result generalizes beyond the setup described, so its wider importance is unclear.
- **Background needed**: - Vision-language model: an AI that takes both images and text and answers questions about the images.
- Time series: data recorded over time, such as prices, temperatures, or sensor readings, often shown as a line plot.
- Sparse autoencoder: a tool that compresses a model's internal activity into a small set of mostly-off features, each ideally standing for one recognizable pattern.
- Palette augmentation: recoloring the same chart to create training examples where only the colors differ.
- Zero-out intervention: switching off a group of features and measuring how much the model's answers change, to see how much that group contributed. · level: research-level
- Matched keywords: sparse autoencoder

<details><summary>Original abstract</summary>

Plots let vision-language models answer questions about time series by reading patterns such as trends, cycles, and spikes. The model sees those patterns alongside the colors used to draw them, so a simple change of palette can alter its visual representation even when the underlying signal is identical. In fact, the very features that respond to a change in the signal often respond to recoloring as well. We use palette augmentations to train a sparse autoencoder to separate these two sources of variation into content and style banks. Zero-out interventions show that the content bank carries most of the information the reconstructed model uses to answer questions about the time series, with little contribution from the style bank.

</details>

### [Exact Solutions and Topological Phase Transitions to Boolean Logic in Minimal RNNs](https://arxiv.org/abs/2611.38168)
*Damiano Anselmi* · `cs.LG` · arXiv:2611.38168v1 · relevance 0.25

- **In one sentence**: A minimal tanh RNN trained on binary addition with carry is reported to converge to exact, Boolean-like latent regions, with claimed zero-error guarantees for latent dimensions d=2,3,4 and a neural-ALU extension to multiplication.
- **In plain words**: The paper asks whether a small neural network that processes numbers one bit at a time can learn to add exactly, rather than approximately. The authors add a special penalty (called a repulsive dead-zone loss) and report that training then settles into a few compact regions that behave like clean logic gates, which they say keeps the answer correct for sequences of any length. They also use this adder as a building block for a simple multiplication routine.
- **Why it matters**: Interpretability work often struggles to show that a network computes an exact rule rather than an approximation, so a claimed exact, verifiable solution is of interest if the proofs hold. However, the text's broader claims about a "Super AI" and infinite-horizon reasoning go well beyond a small addition task, and the text does not show how the result would scale to realistic models.
- **Background needed**: - Recurrent neural network (RNN): a network that processes a sequence step by step, carrying a hidden "memory" vector forward.
- Binary addition with carry: adding two bit strings, where a carry bit passes from one column to the next.
- Tanh activation: a squashing function that maps values into the range -1 to 1.
- Latent space: the internal numerical state the network uses, here of dimension 2 to 4.
- Mechanistic interpretability: trying to understand which internal computations a network performs.
- Dyadic rationals: numbers like 1/2, 3/4 that have exact finite binary representations.
- Zero-error / structural stability: the claim that small parameter perturbations do not break correctness; the text asserts this but the details are in the full paper. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

The mechanistic interpretability of Recurrent Neural Networks (RNNs) executing exact algorithmic tasks remains challenging, as continuous latent spaces typically entangle logic within approximate, non-convex manifolds. We study continuous binary addition with carry using a minimal RNN with hyperbolic tangent activation. Introducing a saturated penalty---the repulsive dead-zone loss---on datasets of 256, 64, and even 16 additions, we show that the optimization landscape abruptly undergoes a topological phase transition to Boolean logic. Rather than stagnating in local minima, this transition quantizes the dynamics into compact, infinitely stable logical regions separated by a finite gap and mapped into their interiors, guaranteeing zero error over arbitrary sequence lengths. We prove exact invariance and zero-error execution in latent dimensions $d=2,3,4$. Crucially, the domain of structurally stable exact solutions includes nonempty open subsets in parameter space encompassing a dense set of dyadic rationals, ensuring that an appropriately optimized RNN inevitably converges into error-absorbing logical regions with infinite zero-error stability without requiring infinite precision. We further demonstrate hierarchical composability by using the exact neural adder as an immutable Arithmetic Logic Unit directed by a lightweight, memoryless neural controller to orchestrate sequential shift-and-add multiplication with absolute zero error over arbitrary lengths. Decomposing complex tasks into a hierarchy of topologically protected, statistically certain micro-tasks thus enables continuous dynamical systems to construct exact logical scaffolding. Serving as a proof of concept for the verticalization of AI via structurally stable neural modules, this result provides a robust path toward a "Super AI'' capable of infinite-horizon reasoning.

</details>

## AI for mathematics

### [Formal Semantics and Machine-Checked Metatheory for General Fault Trees in Lean 4](https://arxiv.org/abs/2612.02057)
*Adnan Rashid* · `cs.LO` · arXiv:2612.02057v1 · relevance 0.38

- **In one sentence**: A reusable, machine-checked Lean 4 semantics for general fault trees (AND, OR, NOT, NAND, NOR gates) with proofs of Boolean laws, semantic equivalence and monotonicity for positive trees, demonstrated on a satellite solar-array deployment case study.
- **In plain words**: Fault trees are diagrams engineers use to work out how a system fails when smaller parts break, for example in aircraft or spacecraft. This paper builds a shared, formal definition of what such diagrams mean inside a computer proof assistant, so that different analyses can rely on the same verified foundation. The authors check a range of general logical properties of these trees and prove that trees built only from AND and OR gates (no NOT-type gates) always behave monotonically, meaning more failures never make the top-level failure less likely. They then apply the framework to a satellite solar-array deployment model.
- **Why it matters**: Safety-critical engineering relies on fault-tree analyses, and reusable verified foundations could make such analyses more trustworthy and less costly to redo for each new system. The text does not give evidence beyond this one case study, so its wider practical impact is unclear from the abstract alone.
- **Background needed**: - Fault tree: a diagram of logic gates (AND, OR, NOT, etc.) showing which combinations of basic component failures cause a top-level system failure.
- Boolean semantics: treating each component as failed or working (true or false) and computing the system outcome by logic.
- Monotonicity: if more components fail, the system failure cannot become less likely; holds for AND/OR-only trees but not once NOT-type gates are added.
- Lean 4: an interactive theorem prover, a programming language where statements and proofs are checked by computer.
- Metatheory: proofs about the formal system itself (e.g., that rewriting rules preserve meaning), not about a specific system. · level: research-level
- Matched keywords: Lean, theorem proving, theorem prover

<details><summary>Original abstract</summary>

Fault Tree Analysis (FTA) is widely used to model and analyze failure propagation in safety-critical systems. While interactive theorem proving has been applied to formalize fault-tree analyses, comparatively less attention has been devoted to reusable semantic foundations upon which multiple verified analyses can be systematically developed. This paper presents an executable semantic framework for general fault trees in the Lean 4 interactive theorem prover. The framework defines a unified abstract syntax supporting AND, OR, NOT, NAND, and NOR gates, together with Boolean semantics over finite sets of failed basic events. We develop a machine-checked metatheory covering structural properties, Boolean algebraic laws, semantic equivalence, and monotonicity. The positive fragment is characterized within the general language, and we formally prove that every positive fault tree is semantically monotone. The effectiveness of the framework is demonstrated through the formalization of a satellite solar-array mechanical deployment. The case study shows that realistic engineering fault trees can be represented, executed, and verified using the generic semantic infrastructure without requiring model-specific semantic definitions or monotonicity proofs.

</details>

### [LeanExplore Bench: A Benchmark for Lean 4 Declaration Search](https://arxiv.org/abs/2612.00494)
*Justin Asher, Pietro Pellegrino* · `cs.LG` · arXiv:2612.00494v1 · relevance 0.26

- **In one sentence**: LeanExplore Bench is a 3,200-query benchmark for evaluating search engines over Lean 4 Mathlib declarations, covering name, natural-language, formal-statement, and Zulip-derived queries, and it reports scores for hosted engines, BM25, and the authors' own Lumen system.
- **In plain words**: Lean is a computer language used to write mathematical proofs that a computer can check, and Mathlib is its large library of stored results. This paper builds a test set of 3,200 questions that people might ask when looking for a result in that library, and uses it to score several search tools. The authors report that one hosted tool scored highest, that a simple keyword-matching baseline was included for comparison, and that the authors' own tool, which was tuned on part of this same test data, scored highest overall.
- **Why it matters**: Finding the right existing theorem is a daily bottleneck for people writing formal proofs, so a shared, public benchmark gives search tools a common yardstick. Because the authors' own tool was designed on the benchmark's development split, its top score is less independent evidence than the hosted-engine comparisons. The text does not say how these engines would perform on other libraries or in real proof-writing workflows.
- **Background needed**: - Lean 4: a programming language and proof assistant where mathematical statements and proofs are checked by computer.
- Mathlib: the large community library of formalized mathematics in Lean.
- Declaration: a named theorem, definition, or lemma stored in a library.
- Search benchmark: a fixed set of queries with known correct answers used to compare search systems.
- MRR@10 (mean reciprocal rank at 10): a score for how high the first correct answer appears in the top 10 results; higher is better.
- BM25: a classic keyword-matching ranking method, used here as a baseline.
- Development split: the part of a dataset used for tuning, kept separate from the test part. · level: intermediate
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

We present LeanExplore Bench, a benchmark for search engines that index Lean 4 declarations. It consists of 3,200 queries about Mathlib, split evenly across four types of query: names and keywords; natural language; formal statements and proof states; and questions derived from Lean Zulip threads. Every query is paired with one or more Mathlib declarations that answer it. We report scores for four hosted engines, a BM25 baseline, and Lumen, the development version of LeanExplore. Among the hosted engines, Lean Finder leads with an MRR@10 of 83.4, ahead of LeanSearch at 73.6, Octo Search at 67.0, and LeanExplore at 48.4. Lumen, which we designed on the benchmark's development split and which searches the descriptions that the query writer saw, scores 92.5. A query often has correct answers beyond the declaration it was written for, and counting them raises the scores of the hosted engines by 8 to 12 points. The dataset and the code are public.

</details>

## Robotics and embodied AI

### [DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation](https://arxiv.org/abs/2612.00916)
*Yuheng Zhao, Jianshu Hu, Zhiyuan Guan et al.* · `cs.RO` · arXiv:2612.00916v1 · relevance 0.16

- **In one sentence**: DexLaWAM is a language-conditioned bimanual dexterous manipulation policy that predicts future visual features in a latent space and uses future object poses and their relation to the hands as training-time geometric supervision, reporting 42.7% overall task performance on DexJoCo.
- **In plain words**: The paper addresses how robots with two multi-fingered hands can learn to handle objects. Earlier approaches that predict the future in a compressed "latent" form work well with simple two-finger grippers but tend to miss fine detail when hands touch objects. The authors add object-pose information during training, so the robot's action generator learns object-aware behavior without needing object poses as input at run time.
- **Why it matters**: Dexterous hands are much harder to control than simple grippers, so better object-aware action generation matters for general-purpose robot manipulation. The text reports that DexLaWAM outperforms pi0.5, GR00T-N1.5, and LaWAM on DexJoCo bimanual tasks, but it is a single benchmark result; how well it transfers to real robots or other tasks is not stated in the text.
- **Background needed**: - Robot policy: a learned mapping from camera observations and language instructions to motor actions.
- Latent world model: a model that predicts how the scene will look next, in a compressed feature space rather than raw pixels.
- Latent action model: a model that learns compact representations of actions or motion from video.
- Dexterous manipulation: using multi-fingered robot hands to grasp and move objects, as opposed to simple grippers.
- Bimanual: using two arms or hands together.
- Object pose: an object's position and orientation in 3D space.
- Action expert and action chunk: a module that outputs short sequences of future motor commands.
- VLM (vision-language model): a pretrained model that combines image and text understanding.
- Supervision: training signal; here, object poses are used only during training, not at inference. · level: research-level

<details><summary>Original abstract</summary>

Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric data, but extending their success to dexterous manipulation tasks remains challenging because the coarse-grained nature of latent feature representations makes it difficult to fully model the fine details of interactions between dexterous hands and objects. To better incorporate object-awareness into action generation, we introduce DexLaWAM, a geometry-supervised latent world-action framework for language-conditioned bimanual dexterous manipulation. Building on a pretrained latent action model, the policy predicts future visual features from the current observation and instruction. A joint interaction encoder aggregates the predicted future features into compact tokens via learnable queries, which are then applied to the action expert. During policy training, future object poses and their relation with end-effectors are used as supervision for grounding the generation of tokens with geometric knowledge. Conditioned on the combination of generated visual tokens, predicted world states, and semantics from VLM, an object-aware action expert would be able to generate action chunks without explicit object pose inputs at inference time. On the bimanual tasks of DexJoCo, DexLaWAM reaches 42.7$\%$ in terms of overall task performance, significantly surpassing $\pi_{0.5}$, GR00T-N1.5, and LaWAM.

</details>

### [Can Policy Structure Compensate for Simplified Training Environments in Autonomous Driving?](https://arxiv.org/abs/2612.02001)
*Simon Idoko, Arun Kumar Singh* · `cs.RO` · arXiv:2612.02001v1 · relevance 0.16

- **In one sentence**: A learned cross-entropy-method trajectory optimizer, trained with imitation and reinforcement learning only on straight roads in a lightweight simulator, transfers zero-shot to CARLA and is evaluated on Longest6 v2 and custom traffic scenarios.
- **In plain words**: Self-driving software usually learns in detailed, expensive simulators with many road types and traffic situations. This paper asks whether a well-designed control structure can make up for training in a much simpler virtual world that has only straight roads. The authors trained a driving policy in that simple setting and moved it, without retraining, to the more complex CARLA driving simulator.
- **Why it matters**: It suggests that how a policy is structured may reduce how much costly simulation is needed for training. The text also reports that the quality of route reference waypoints strongly affects the results, which is a practical factor for anyone reusing such policies. Whether this holds beyond the reported benchmarks is not shown in the text.
- **Background needed**: - Autonomous driving policy: the software that decides steering, speed and braking.
- Simulator: a virtual world used to train and test driving software safely and cheaply.
- CARLA and Longest6 v2: a standard open driving simulator and a benchmark of long driving routes used to compare agents.
- Driving score and route completion: measures of how well and how far an agent drives a route without errors.
- Cross-entropy method: a search technique that samples many candidate action plans, keeps the best, and repeats; the learned variant uses a trained model for this.
- Imitation learning (copying expert behavior) and reinforcement learning (learning from reward signals) are the two training methods combined here.
- Privileged information: the agent is given exact positions and velocities of nearby vehicles and lane boundaries, rather than inferring them from camera or lidar.
- Zero-shot transfer: running the trained policy in a new environment without any additional training there.
- Waypoints: points along the intended route that guide the agent. · level: research-level

<details><summary>Original abstract</summary>

Autonomous driving requires policies that can handle different road layouts, traffic conditions, and the behavior of surrounding vehicles. However, training across these diverse scenarios in an advanced simulator can be computationally expensive. In this work, we investigate whether the policy structure can compensate for simplified training environments and support transfer to more complex driving conditions. We propose a structured, continuous-action driving policy modeled as a learned trajectory optimizer. Specifically, we develop a learned variant of the cross-entropy method (LCEM), trained exclusively in a lightweight simulator containing only straight roads using a combination of Imitation and Reinforcement Learning. Operating on privileged information---specifically instantaneous actor positions, velocities, and lane boundaries---the policy transfers directly to CARLA without fine-tuning. On the standard Longest6 v2 benchmark, the transferred policy achieves a driving score of 61 and 91\% route completion, with results comparable to other evaluated baselines and higher scores than Think2Drive and Roach on both metrics. Moreover, in custom scenarios involving slow-moving traffic and static parked vehicles, our approach substantially outperforms all evaluated baselines. We also discuss several factors that help or prevent the successful transfer from simple training environments to more complex CARLA scenarios. Specifically, we show that route reference waypoints play a key role -- preprocessing the agent's reference lines on Longest6 v2 improves the driving score to 68 and route completion to 98\%, leaving a five-point driving score gap to PDM-Lite and CaRL.

</details>

## Security and cryptography

### [zk-Sable: Per-Client Zero-Knowledge Proofs of Batched, Bit-Exact LLM Inference with Open Weights](https://arxiv.org/abs/2612.01392)
*Tomer Solberg* · `cs.CR` · arXiv:2612.01392v1 · relevance 0.17

- **In one sentence**: zk-Sable adds a zero-knowledge recursive layer on top of the Sable proof system so each client gets a roughly 0.8 MiB proof that a batched, integer-quantized open-weight LLM produced their reply bit-exactly, without revealing other clients' prompts or replies.
- **In plain words**: The paper is about proving that an AI model really produced a specific reply to a specific prompt, without showing anyone else's prompts or replies that were processed in the same batch. The authors take an earlier proof method, Sable, whose proofs were hundreds of megabytes and revealed everything, and wrap it in extra layers so each client gets a proof of about 0.8 MiB that a single client can check in about a second. The model weights themselves are public, and the proved version of the model is a quantized (integer-approximated) one.
- **Why it matters**: Being able to check that a hosted AI model ran as claimed, while keeping users' data private, is a practical question for AI services. The work reports real timings on named GPUs and openly states the cost: the integer version of the model is somewhat less accurate than the BF16 original (perplexity 1.9 to 8.3% higher). Its security claims also rest on stated assumptions, so how far they hold is for specialists to judge.
- **Background needed**: - Zero-knowledge proof: a way to prove a statement is true while revealing nothing beyond its truth.
- Recursive proofs: a proof that checks another proof, so several layers can be compressed into one small proof.
- Quantization: storing model numbers as low-precision integers to make computation cheaper and exactly reproducible.
- Bit-exact inference: the model output is reproduced exactly, bit for bit, not just approximately.
- Perplexity and MMLU: standard measures of language-model quality; higher perplexity and lower MMLU scores mean worse performance.
- Random oracle and Fiat-Shamir: idealized hash-based tools used to make interactive proofs non-interactive; the soundness figures depend on these assumptions.
- BF16: a 16-bit floating-point number format commonly used for running models. · level: research-level

<details><summary>Original abstract</summary>

Sable proves that a committed, integer-quantized transformer produced a given reply from a given prompt, bit for bit, but its proofs are hundreds of MiB, are not zero-knowledge, and reveal every sequence of a batch. zk-Sable turns a Sable proof of a batch into a zero-knowledge proof of about 0.8 MiB per client, which reveals that client's own statement and hides the other clients' prompts and replies, the trace and the main proof; the model and its weights are public. Two recursive layers in Sable's proof system prove the main verifier, then the first layer's verifier and the batch statement; a third proves the second's verifier in zero knowledge. We prove the final layer statistical zero-knowledge (honest-verifier; non-interactive in the programmable random-oracle model; computational as implemented with ChaCha20) and knowledge sound in the random-oracle model. Each layer's round-by-round soundness error is at most 2^-103.4 per hash evaluation, and the composition's 2^-101.4 in an ideal-permutation model of Poseidon2, assuming that the recorded circuits compute their verifiers, which we test, and that Fiat-Shamir keeps the per-layer bound for the main proof and the inner layers. On one RTX PRO 6000 GPU, for Qwen2.5-32B, Qwen3-32B and Qwen3-30B-A3B with up to four sequences of 4,096 tokens or one of 16,384, each ending in a 16-token greedy reply, the main proof takes 99 to 713 s and the recursion adds a median of 17 to 32%, after a one-time preparation per model and shape; each client's proof verifies in about 1 s. On eight GPUs, under the same assumptions and our argument for forked transcripts, the 45-layer GLM-5.3-Flash is proved at 4K and 16K tokens in 147 to 396 s, and warm recursion adds 186 to 316 s per batch. The proved integer function loses accuracy: WikiText-2 perplexity is 1.9 to 8.3% above BF16 (up to 9.9% on 16K-token PG-19 windows) and MMLU 1.4 to 1.6 points lower.

</details>

### [Verifiable Tabular Foundation Models](https://arxiv.org/abs/2612.00649)
*Ulrich A\"ivodji, L\'eo Gagnon, Marc-Olivier Killijian et al.* · `cs.CR` · arXiv:2612.00649v1 · relevance 0.13

- **In one sentence**: The paper builds a SNARK-based verifiable computation system that proves correct classification by TabPFN v2, an open-weight tabular foundation model, split into an offline phase (in-context learning, once per training set) and an online phase (per-query inference), and reports online proving times under 2 seconds.
- **In plain words**: Companies increasingly run AI models that outsiders cannot inspect, so the question is how to prove that a model's answer was computed correctly. This paper shows that a model designed for spreadsheet-style (tabular) data can be wrapped in such a proof, with each classification proved in a few seconds and proofs under 2 MB. The authors also split the work so the expensive setup happens once per training set, and the per-prediction step is much cheaper.
- **Why it matters**: Verifiable computation could let people check that a deployed AI service really ran the model it claims, which matters for auditing high-stakes decisions. The paper claims up to 50x, 12x and 100x improvements over prior work on proving LLM inference, but these comparisons come from the authors and depend on their setup, so they should be checked against independent benchmarks.
- **Background needed**: - Tabular data: rows and columns, like spreadsheets or databases, as opposed to text or images.
- Foundation model: a large model pretrained once and then reused for many tasks; TabPFN v2 is an open-weight example for tables.
- In-context learning: the model learns from examples supplied in its input at prediction time, without weight updates.
- Verifiable computation / SNARK: a cryptographic proof that a computation was done correctly, which a verifier can check much faster than redoing the computation.
- Zero-knowledge: the proof reveals nothing beyond the claim's truth; this paper explicitly does not claim it.
- Offline/online split: heavy precomputation done once, then light work per query.
- Context compression: shrinking the example data the model must process, trading some accuracy for speed. · level: research-level

<details><summary>Original abstract</summary>

With the increasing ubiquity of AI systems comes the need for more robust guarantees with respect to those deployed systems. Cryptographic primitives such as Verifiable Computation are appropriate tools for certifying critical properties about deployed services in general. In this work, we demonstrate for the first time that Tabular Foundation Models (TFMs) can be subjected to Verifiable Computation techniques while maintaining practical performance levels. More precisely, our prototype proves correct classification in the order of seconds. To achieve this, we build off of TabPFN v2, an open-weight TFM, and design an efficient SNARK system to prove its correct execution. Practical efficiency is attained by exploiting the structure of TabPFN v2 to separate our protocol in offline/online phases, where the offline phase proves in-context learning and may be executed once per training set while the online phase supplies proofs of correct inference. Interestingly and of independent interest, this separation yields a new notion of Proof of Learning for free. We provide a detailed discussion on this matter highlighting properties specific to this new notion, which we call Proof of In-Context Learning. We also make use of recent advances in context compression to make gains in online efficiency at a small cost in offline efficiency and accuracy. Our experiments demonstrate online proving times in less than $2$ seconds with proofs smaller than $2$MB verifiable in hundreds of milliseconds. We do not claim zero-knowledge for these proofs. Compared to prior art focused on proving LLM inference in zero-knowledge, this represents an improvement of up to $50\times$, $12\times$ and $100\times$ respectively.

</details>

## Algorithms and complexity

### [Circuit complexity of $\operatorname{CLIQUE}$ with a logarithmic negation budget](https://arxiv.org/abs/2611.41792)
*Bruno Andrades* · `cs.CC` · arXiv:2611.41792v1 · relevance 0.21

- **In one sentence**: The paper proves that any polynomial-size circuit deciding whether an n-vertex graph has a clique of size n/2 needs at least about (1/2)log n − log log n − O(1) NOT gates, which matches an earlier upper bound by Fischer up to a constant factor.
- **In plain words**: The paper studies how many "negation" switches a computer circuit needs in order to solve a hard graph problem: given a network of n people, is there a group of n/2 of them who all know each other? Circuits are built from simple logic gates, and NOT gates are the ones that flip a 0 to a 1 or back. The authors show that a small circuit for this problem cannot get away with fewer than roughly half the logarithm of n such flips, and that this lower bound is essentially tight.
- **Why it matters**: Lower bounds on how many NOT gates are needed are a classic way to probe the limits of circuit models, which in turn bear on how hard problems like CLIQUE are for computers. The text only states the bound and says it matches a known result up to a constant factor, so its wider significance beyond that is not something the text establishes.
- **Background needed**: - A Boolean circuit is a network of logic gates (AND, OR, NOT) that computes a yes/no answer from input bits.
- Circuit complexity asks how large or how costly such networks must be for a given problem.
- CLIQUE(n,k) asks whether an n-vertex graph contains k vertices that are all pairwise connected.
- "Polynomial-size" means the number of gates grows at most like a fixed power of n.
- log n is the logarithm of n; "optimal up to a constant factor" means the lower and upper bounds differ only by a fixed multiplicative factor.
- The NOT-gate count is a restricted resource: circuits may use AND and OR gates freely but are limited in how many negations they contain. · level: research-level

<details><summary>Original abstract</summary>

We show that any polynomial-size circuit computing $\operatorname{CLIQUE}(n,\lfloor n/2\rfloor)$ uses at least $\frac12\log n-\log\log n-O(1)$ $\operatorname{NOT}$ gates. This is optimal up to a constant factor by a result of Fischer.

</details>

### [Exponential Lower Bounds on Semidefinite Programming Relaxations for CSPs](https://arxiv.org/abs/2612.02300)
*Pravesh K. Kothari, Andrew D. Lin* · `cs.CC` · arXiv:2612.02300v1 · relevance 0.14

- **In one sentence**: The paper proves that semidefinite extended formulations approximating Max 3-XOR within a factor of 2−ε need size exp(√n), improving the earlier exp(log²n/log log n) bound of [LRS15], and extends the bound to other CSPs whose predicates support pairwise uniform distributions.
- **In plain words**: The paper studies how large a computer program must be to solve certain hard puzzle-like optimization problems approximately, when the program is restricted to a specific style of mathematical relaxation. It shows that the required size grows very fast (exponentially in the square root of the problem size), which is a stronger limit than was previously known. The authors say the result comes from improving a lower bound on a matrix-rank measure tied to these problems.
- **Why it matters**: Lower bounds like this show limits of a widely used family of approximation methods, so they matter to anyone designing algorithms for constraint problems. The text does not say how this bears on practical solvers or on open questions such as the broader hardness of approximation, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Constraint satisfaction problem (CSP): a set of yes/no conditions on many variables; the goal is to satisfy as many as possible.
- Max 3-XOR: a CSP where each condition involves three variables and XOR (parity); approximating it to a factor 2−ε means getting close to the best possible.
- Semidefinite programming (SDP): a type of convex optimization over matrices, used as a relaxation that gives approximate answers to hard problems.
- Extended formulation: a way of describing an optimization problem using auxiliary variables; its "size" measures how big the description must be.
- Positive semidefinite (PSD) rank: a matrix-rank-like measure that controls the size of such formulations.
- Pairwise uniform distribution: a distribution where any two variables look like independent random coin flips.
- Prior work [LRS15]: Lee, Raghavendra and Steurer's earlier lower bound that this paper improves. · level: research-level

<details><summary>Original abstract</summary>

We prove that every semidefinite extended formulation that approximates Max 3-XOR to within a factor of $2-\epsilon$ requires $\exp(\sqrt{n})$ size, improving the previous lower bound of $\exp(\log^2 n/\log\log n)$ [LRS15]. More generally, our lower bound extends to approximating any constraint satisfaction problem to a factor better than a uniformly random assignment whenever the predicate supports a pairwise uniform probability distribution. Our results follow from improving the lower bound of [LRS15] on the positive semidefinite rank of a matrix associated with a CSP instance. The proof was developed by trying to tinker with the argument of [LRS15] with GPT-6 Astra Pro. We asked GPT to factorize the noisy $\mathrm{T}_\rho Q$ factor in the positive semidefinite decomposition of the pattern matrix and bound the separating functional in terms of the high-degree Fourier moments of the factor. All technical ideas in executing this plan are due to GPT Astra Pro.

</details>

## Programming languages and formal methods

### [Quantum Program Verification Needs a New SAT/SMT Solver](https://arxiv.org/abs/2612.00595)
*Mingsheng Ying* · `cs.PL` · arXiv:2612.00595v1 · relevance 0.21

- **In one sentence**: The paper identifies a new kind of SAT/SMT satisfiability problem over quantum predicates (effects), gives a logic with laws and an additive normal form for them, and sketches algorithms for solving the problem in that normal form.
- **In plain words**: Computer tools that check whether programs are correct rely heavily on solvers that decide yes-or-no logic questions. This paper argues that checking quantum programs needs a similar kind of solver for a different sort of logical statement, called quantum predicates. The authors define a syntax and a set of algebraic rules for these statements, and develop methods for deciding them in a standard simplified form.
- **Why it matters**: Verification of quantum programs is a young area, and the paper claims that this solver problem is a bottleneck for building efficient tools. The text does not report any experimental performance or implemented tool, so the practical payoff is still a proposal, though it provides theoretical groundwork for such solvers.
- **Background needed**: - SAT/SMT solver: software that decides whether a logical formula can be made true; widely used to check classical software.
- Quantum program verification: proving that a program on a quantum computer behaves as intended.
- Quantum predicate (effect): a mathematical object that plays the role of a true/false condition in quantum physics, but can take graded values between "never" and "always" when measured.
- Boolean propositional logic: ordinary and/or/not logic, which the paper uses as the model to extend.
- Normal form: a standard rewritten shape for expressions, which makes them easier to compare and solve.
- Additive normal form: a standard shape built from sums of simpler terms. · level: research-level

<details><summary>Original abstract</summary>

SAT/SMT solvers have become an enabling technology in classical program verification. In this paper, we show that a new form of SAT/SMT problem arises naturally in quantum program verification and has become a key bottleneck in the development of efficient verification tools. We then formalise this problem in a logical language of quantum predicates (also called effects in the quantum foundations literatures), analogous to Boolean propositional logic. Technically, we introduce the syntax of quantum predicates and develop a series of logical laws that enable their symbolic manipulation and reasoning. In particular, we establish an additive normal form for quantum predicates. Building on these results, we develop algorithms for solving the SAT/SMT problems for quantum predicates in additive normal form. We hope that these ideas and results lay a theoretical and algorithmic foundation for the design and implementation of dedicated SAT/SMT solvers for quantum program verification.

</details>

### [Software Engineering After Human Comprehension? Review the Checks Instead of Code](https://arxiv.org/abs/2612.01434)
*Christoph Treude* · `cs.SE` · arXiv:2612.01434v1 · relevance 0.15

- **In one sentence**: The paper argues that AI coding agents outpace human code review, and proposes "review by exception," where code is accepted on independently established verification criteria and humans review only changes to specifications, verification mechanisms, or actions outside pre-authorized classes.
- **In plain words**: AI tools can now write software faster than people can read and check it. The authors suggest that instead of having a person look at every change, software should be accepted based on automatic checks that were set up independently, and people should step in only for certain high-risk changes. The text is a position argument; it outlines this approach and its limits rather than reporting experimental results.
- **Why it matters**: It addresses a practical bottleneck as AI-written code grows, and it connects to older concerns about people overseeing automated systems and losing the skills to step in when they fail. How well the idea works in practice is not shown in the text, and the paper also raises AI safety and governance questions it only discusses.
- **Background needed**: - Code review: a developer reads someone else's code changes before they are accepted into a project.
- Formal verification and automated tests: machine checks that code meets stated requirements, without a person reading every line.
- Specifications: written statements of what software is supposed to do; checks are judged against them.
- Bainbridge's "Ironies of Automation" (1983): a classic observation that automating a task can make rare failures harder for humans to catch and can erode the skills needed to take over.
- Review by exception: a management idea where people act only on cases that fall outside set rules.
- AI governance: the rules and oversight arrangements for how AI systems are built and used. · level: intermediate

<details><summary>Original abstract</summary>

Coding agents can write code faster than developers can review it. Simply attempting to accelerate code review does not address two problems that Bainbridge identified more than 40 years ago: human operators struggle to detect infrequent failures and gradually lose the skills required to intervene when automation fails. To establish a more scalable approach to accepting agent-written code, we argue that acceptance should be based on independently established verification criteria rather than manual review of every change. We propose \emph{review by exception}, in which human review is required for changes to specifications and verification mechanisms and for changes outside predefined, authorized classes. We also discuss the limitations of review by exception and its implications for software engineering practice, AI safety, and AI governance.

</details>

## Systems and networking

### [Multi-Tier Autonomic Resource Orchestration Framework for Dynamic Service Elasticity across Federated Cloud Environments](https://arxiv.org/abs/2612.00723)
*Nitin Sikri* · `cs.DC` · arXiv:2612.00723v1 · relevance 0.15

- **In one sentence**: Proposes Cloud-SAP, a five-layer autonomic (self-adjusting) framework that coordinates feedback-driven horizontal and vertical scaling across execution environments, containers, application stacks, instance provisioning, and federated cloud negotiation, with a proof-of-concept on OpenNebula.
- **In plain words**: Cloud services need enough computing capacity to stay fast and reliable when demand rises and falls, without wasting money on idle machines. This paper describes a framework that manages that capacity in five stacked layers, from individual machines up to negotiating with several cloud providers, so the layers adjust together rather than separately. The authors report a proof-of-concept on the OpenNebula cloud software plus experiments and simulations, and say it cut deployment cost by 20% compared with single-layer scaling.
- **Why it matters**: Keeping applications responsive while controlling cloud bills across several providers is a practical problem for enterprises. The multi-layer coordination idea may be relevant to hybrid and federated cloud operators, though the text gives little detail on how the 20% figure was measured or how it compares with other methods, so it should be read as the authors' claim.
- **Background needed**: - Cloud autoscaling: automatically adding or removing computing resources as load changes.
- Horizontal vs. vertical scaling: adding more machines versus giving existing machines more CPU or memory.
- Feedback control loop: measure a system, compare to a target, and adjust, repeatedly.
- Autonomic computing: systems that manage themselves with little human intervention.
- Federated cloud: several independent cloud providers cooperating to serve one workload.
- Containers: lightweight packaged software units that are easy to start and move.
- OpenNebula: an open-source platform for managing private and hybrid clouds.
- Quality of Service (QoS): the performance level promised to users, such as speed and availability. · level: research-level

<details><summary>Original abstract</summary>

The Cloud-SAP framework employs a layered autonomic computing strategy to retain Quality of Service (QoS) of tenant applications in heterogeneous and distributed cloud environments. Cloud computing uses a layered architecture composed of five levels: first, execution environment controllers (EAC); second, containerised workload orchestrators (CWO); third, application stack managers (AS); fourth, cloud instance provisioners (CP); and fifth, "federated cloud" (FC) manager for negotiating between providers. Adaptive scaling through horizontal and vertical provisioning is facilitated by feedback control loops at all levels. A proof-of-concept implementation on OpenNebula and extensive experiments and simulations validate the approach. The results indicate that the solution reduces the cost of deployment by 20% as compared to single-layer scaling solutions, while enabling consistent application performance through coordinated decisions made across abstraction layers. The architecture is ideal for hybrid and federated clouds with efficient collaboration of multiple providers for dynamic workloads. This approach offers an agnostic federation model for providers and a reference architecture that can be reused for enterprise cloud systems with complex multi-layered resource management.

</details>

### [Effective Parallel Discrete Event Simulation on NUMA Machines through Ubiquitous Simulation-Object State](https://arxiv.org/abs/2612.01528)
*Francesco Quaglia* · `cs.DC` · arXiv:2612.01528v1 · relevance 0.10

- **In one sentence**: The paper proposes replicating the state of every simulation object across all (or several) NUMA nodes of a shared-memory multiprocessor so that parallel discrete event simulation threads can read local copies, and reports integrating this into the PARSIR platform.
- **In plain words**: Modern computers with many processors split their memory into zones that are fast for some processors and slow for others. This paper looks at running large simulations, made of many interacting objects, on such machines. The authors keep a copy of each object's state in every memory zone, so whichever processor handles an object can read it quickly, and they note that most real workloads read far more than they write, which keeps the cost of updating copies low.
- **Why it matters**: Simulation speed on multicore servers is limited by memory access costs, and the text argues that moving objects around statically or dynamically is hard when workloads shift over time, which replication sidesteps. The text does not report measured speedups in the portion provided, so its practical benefit remains to be checked against the full results.
- **Background needed**: - Discrete event simulation: a model advances through timestamped events, such as messages between objects, rather than through continuous time.
- Parallel discrete event simulation (PDES): running such a model on several processors at once while keeping events in correct order.
- NUMA (Non-Uniform Memory Access): in multiprocessor machines, each processor has nearby memory that is faster to reach than memory attached to other processors.
- Replication: storing identical copies of data in several places so each reader can use a nearby copy, with the trade-off that writes must update all copies.
- Shared-memory multiprocessor and Linux/POSIX: the hardware and operating-system setting the PARSIR platform targets. · level: research-level

<details><summary>Original abstract</summary>

One of the characteristics of modern multiprocessor machines is Non-Uniform-Memory-Access (NUMA). It has been integrated in the chipset in order to enable scalability of memory accesses by different CPUs to different RAM zones, in particular the NUMA-local ones. At the same time, NUMA-remote zones of memory are accessed with higher latency and imposing higher traffic on the interconnection network across memory components. We face this problem in the context of Parallel Discrete Event Simulation (PDES) by proposing a ubiquity-based solution where the state of any simulation object is present at any time instant in all (or multiple) NUMA-nodes. It can therefore be accessed by the CPU running a worker thread of the PDES engine exploiting NUMA locality. Our solution provides the support for managing the object-state replicas transparently via instrumentation and operating system services. Also, it allows the exploitation of the natural read-intensiveness of real-world workloads for making the cost to update the state replicas negligible. Our solution addresses the core problem related to the impossibility of optimizing (either statically or dynamically) the placement of simulation objects (their states) on the different NUMA-nodes. This is typical in scenarios of non-isotropic variable workloads along the simulation time axis. We integrated our NUMA-ubiquity proposal in the open source PARSIR (PARallel SImulation Runner) platform, which has been recently developed for effectively running PDES on top of shared-memory multiprocessor machines and Posix/Linux operating systems.

</details>

## Human-computer interaction

### [Practice improves performance with uncertainty visualization tasks](https://arxiv.org/abs/2612.00309)
*Benjamin T. Files, Laura R. Marusich, Mark S. Dennison* · `cs.HC` · arXiv:2612.00309v1 · relevance 0.18

- **In one sentence**: A short review arguing that practice with an uncertainty visualization can substantially change task performance, and that the ranking of visualizations by performance can shift before versus after practice, so evaluations should account for practice effects.
- **In plain words**: This paper looks at charts and graphics that show how uncertain a estimate or prediction is, such as the spread around a forecast. It reviews evidence that people get noticeably better at reading these graphics with practice, and that which graphic seems best can change once people have had time to learn each one. The authors suggest that when testing such graphics, researchers should measure how performance changes with practice.
- **Why it matters**: Studies comparing visualization designs may pick a winner based on first-time use, which could misstate which design people can use best. The text is a short review, so it does not give the specific studies, sample sizes, or effect sizes, and its broader reach beyond the evidence it cites is unclear.
- **Background needed**: - Uncertainty visualization: graphics that show how reliable a number or forecast is (for example, error bars or probability ranges).
- Decision-making under uncertainty: choosing well when outcomes are not known for sure.
- Practice effect: performance improving simply from repeated exposure or training with a tool.
- Rank ordering: which option scores highest compared with the others.
- Evaluation design: how researchers test whether one visual design beats another, often in short lab tasks. · level: intermediate

<details><summary>Original abstract</summary>

Uncertainty visualization is an important tool for helping people make decisions based on estimates, predictions, and other sources of uncertain information. Designing and evaluating the extent to which different visualizations support optimal decision-making is an ongoing effort. In this short paper, we review evidence that purposeful practice with a visualization can substantially improve task performance, and that the rank ordering of task performance using visualizations can change before and after practice. Providing opportunities for practice might not always be practical in every application, but during evaluation it can be helpful to characterize how performance changes with practice to provide a fuller understanding of performance attributable to the visualization used.

</details>

### [Visualizing distributions of vehicle trajectories through naturalistic environments](https://arxiv.org/abs/2612.00233)
*Benjamin T. Files, Laura R. Marusich, Mark S. Dennison* · `cs.HC` · arXiv:2612.00233v1 · relevance 0.14

- **In one sentence**: Two online experiments (N=256 and N=250) compare five ways of visualizing spread-out vehicle trajectories through mixed urban/rural areas, measuring how well people perform an interception task with each display over practice.
- **In plain words**: This study asks how best to draw many possible paths a car might take through towns and countryside, so that people can use the picture to judge where a vehicle will be. Participants did a task of intercepting a moving vehicle, each seeing one of five kinds of picture. Showing all the possible paths (as a tangle of lines or as a density contour) helped more than showing only one most likely path, and both beat showing just the start and end points.
- **Why it matters**: Showing uncertainty about where vehicles go matters for road safety and traffic tools, and the results suggest that displays of the full spread of paths help people more than a single best guess. The text reports that the two best displays performed similarly after practice, so the advantage between them may fade with learning; the text does not say how these lab tasks map onto real driving.
- **Background needed**: - Trajectory: the path a moving object follows over time.
- Spaghetti plot: many paths drawn as overlaid lines, like strands of spaghetti.
- Density contour plot: shaded or outlined regions showing where paths are concentrated.
- Interception task: a task where the participant must predict where a moving vehicle will be and reach that spot.
- Online experiment: a study run over the internet with many volunteer participants, here 256 and 250.
- Distributional display: a visual that shows the full range of possible outcomes, not just one. · level: intermediate

<details><summary>Original abstract</summary>

Distributions of vehicle trajectories through mixed urban/rural environments are challenging to visualize for a number of reasons. To assess which candidate visualizations of trajectories might support better task performance across the course of practice, we conducted two online experiments with human participants. In each experiment, participants completed a trajectory interception task in one of five possible visualization conditions. In the first experiment (N=256), after substantial improvements in task performance due to practice, the spaghetti plot and density contour plot slightly out-performed two visualizations that showed a single most likely trajectory, with all four far out-performing a visualization that showed only the start- and end-points for each trajectory. Experiment 2 (N=250) used a more complex version of the task, with results indicating that the spaghetti and density contour visualizations substantially out-performed the others. Taken together, these findings illustrate the advantages of visualizations that explicitly represent the distribution of trajectories, rather than showing only a single most likely trajectory. The surprisingly similar performance of the spaghetti and density contour visualizations following practice suggest that performance differences among distributional displays might be short-lived when participants have the opportunity to learn from iterated task performance with feedback.

</details>

## Information theory

### [Approaching the Bit Limit: Lossless Latent Compression with Rate-Verifiable Environments](https://arxiv.org/abs/2612.01165)
*Yu-Chieh Chao, Weyl Lu, Yubei Chen et al.* · `cs.CV` · arXiv:2612.01165v1 · relevance 0.13

- **In one sentence**: The paper builds synthetic visual environments whose semantic entropy is exactly known and uses them to test Progressive Lossless Latent Compression (PLLC), a latent-space method that compresses the intermediate representations of downstream classification and segmentation models while keeping their task performance.
- **In plain words**: Compressing images usually gets judged by comparing methods against each other, because nobody knows the true minimum amount of information a natural image needs. This paper builds simple artificial image sets where that minimum is known exactly, so a compression method can be checked against a real limit. The proposed method, PLLC, squeezes the internal representations of task models and, on these test sets, gets close to the known limit while keeping task accuracy; on real Caltech-101 and Cityscapes data it compresses the representations without losing the original models' performance.
- **Why it matters**: It offers a way to measure how far a learned compressor is from the best possible rate, rather than only ranking methods against one another. The link to practice is still tentative: the synthetic environments are deliberately simpler than natural images, and the text does not show the real-data minimum rates.
- **Background needed**: - Entropy (in information theory): the average amount of information, in bits, needed to describe something; it sets a floor on how much a lossless code can shrink it.
- Coding rate: how many bits per symbol or per image a compressor uses.
- Lossless vs. lossy compression: lossless keeps all information needed for the task; lossy discards some.
- Latent representation: the compact internal numerical summary a neural network computes from its input.
- Quantized bottleneck: a narrow layer that rounds values to a small set of levels, so they can be stored in fewer bits.
- Rate regularization: a training penalty that pushes the model toward using fewer bits.
- Downstream task: a later goal such as classification (naming an image's category) or segmentation (labeling each pixel). · level: research-level

<details><summary>Original abstract</summary>

Classical compression theory follows a rate-verification paradigm: prove a lower bound on the achievable coding rate, then design codes that approach this bound. Learned image compression has largely advanced through empirical comparison instead, partly because the entropy of natural images is unknown and the distance to the optimal rate cannot be directly measured. This paper proposes a step toward bringing rate verification back into learned compression. We construct a series of simple controlled visual environments whose task-relevant semantic entropy is exactly computable, making it possible to evaluate learned compressors by their distance to a known lower bound. These environments are not intended to match the full complexity of natural images; rather, they provide rate-verifiable testbeds for developing and diagnosing compression methods before transferring them to real-world data. Within this framework, we propose Progressive Lossless Latent Compression (PLLC), a unified latent-space method that compresses latent representations of downstream task models. PLLC first learns a quantized bottleneck that meets reference performance, defined as the downstream performance of the original task model before the compression module is inserted. It then progressively strengthens rate regularization. In controlled classification and segmentation environments, this strategy preserves reference performance at coding rates approaching the known semantic entropy lower bounds. We then apply PLLC to real-world Caltech-101 classification and Cityscapes segmentation, where the exact minimum rates for preserving task performance are unknown. On both benchmarks, PLLC compresses the latent representations while maintaining the original task models' downstream performance.

</details>

### [Weight-$6$ Generalized Bicycle Codes with Growing Dimension and Minimum Distance](https://arxiv.org/abs/2611.37930)
*Thamadathil Aswanth, Sakshi Dang, Gyanendra K. Verma et al.* · `quant-ph` · arXiv:2611.37930v1 · relevance 0.13

- **In one sentence**: The paper gives a polynomial description of generalized bicycle (GB) quantum codes, derives a minimum-distance formula in terms of polynomial weights, and builds infinite families of weight-6 LDPC GB codes whose dimension and distance both grow as Θ(n^{1/3}).
- **In plain words**: The paper studies a family of error-correcting codes meant to protect quantum computers from noise. It uses a compact algebraic description of these codes to work out exactly which errors they can detect and which logical operations they support, and to give a formula for their minimum distance. It then builds infinite families of such codes in which each check involves only six bits, and shows that both the number of protected bits and the minimum distance grow with the code length, at a rate proportional to the cube root of the length.
- **Why it matters**: Quantum codes whose checks touch few bits (sparse, LDPC-type codes) are attractive for hardware, and a provable growth rate for both dimension and distance is the kind of concrete result that the field needs to compare designs. The text does not say how these codes compare with other known constructions, so their practical standing is unclear from this abstract alone.
- **Background needed**: - Quantum error-correcting code: encodes logical quantum information in many physical qubits so errors can be detected and fixed.
- CSS framework: a construction that builds a quantum code from two classical parity-check matrices.
- Block-circulant matrix: a matrix made of shifted copies of a single row pattern, which keeps the algebra manageable.
- Stabilizers and logical operators: the checks that define the code space, and the operations that act on the protected information.
- Minimum distance: the smallest number of qubit errors that can produce an undetectable logical error; larger is better.
- LDPC (low-density parity-check): each check involves only a few bits, which eases decoding and hardware.
- Dimension k and blocklength n: k is the number of logical qubits and n the number of physical qubits; Θ(n^{1/3}) means both grow proportionally to the cube root of n. · level: research-level

<details><summary>Original abstract</summary>

Generalized Bicycle (GB) codes form an important class of quantum error-correcting codes constructed within the Calderbank-Shor-Steane (CSS) framework using block-circulant matrices. In this work, we study the polynomial description of GB codes to obtain explicit characterizations of their stabilizers and logical operators, and derive a formula for the minimum distance in terms of polynomial weights. Using this framework, we prove a distance lower bound for a broader construction and prove equality in two parameter regimes. We present explicit constructions of infinite families of GB codes with weight-$6$ stabilizer generators, arising from an asymmetric $(2,4)$ split of row weights in the two circulant blocks. These constructions preserve the low-density parity-check (LDPC) property and achieve dimension and minimum distance both growing as $\Theta(n^{1/3})$, where $n$ denotes the blocklength.

</details>

## High-energy theory and gravity

### [A Variational Approach to Quantum Field Theory](https://arxiv.org/abs/2612.01827)
*Mart\'i Rovira, Vincenzo Greco, Robert Perry et al.* · `hep-th` · arXiv:2612.01827v1 · relevance 0.20

- **In one sentence**: The paper tests whether a neural network can serve as the trial wave function in the variational method to obtain upper bounds on low-energy states of strongly coupled scalar field theories with quartic couplings, as a step toward QCD-like theories.
- **In plain words**: Physicists want to know the lowest energy states of particle theories where the interactions are too strong for standard step-by-step approximations to work. This paper asks whether a neural network, a flexible pattern-fitting computer model, can be used to guess the shape of those states. The authors study simpler test theories first, as a stepping stone toward theories like the one describing the strong nuclear force.
- **Why it matters**: Strongly coupled theories such as QCD are central to understanding matter, but they are hard to calculate. The text only says the work is a first step and that the approach is viability-testing, so its broader payoff is uncertain and the abstract does not report specific results.
- **Background needed**: - Quantum field theory: a framework where particles are excitations of underlying fields.
- Coupling strength: how strongly particles interact; weak coupling allows perturbation theory (approximating in small steps), strong coupling does not.
- Energy eigenstates: the allowed stable energy configurations of a quantum system; the ground state is the lowest.
- Variational method: pick a trial wave function (a mathematical guess for the state), compute its energy; the result is always an upper bound on the true lowest energy, so better guesses give tighter bounds.
- Neural network as ansatz: using a machine-learning model with adjustable parameters as the trial guess.
- Scalar field theory with quartic coupling: a simple toy model where particles interact through a four-particle term.
- QCD: quantum chromodynamics, the theory of the strong nuclear force. · level: research-level

<details><summary>Original abstract</summary>

In strongly coupled field theories, perturbation theory cannot be employed to study the low-energy spectrum. Thus, non-perturbative techniques are required. We employ the variational method, a rigorous, non-perturbative approach which provides variational upper bounds on the energy eigenstates of the theory. An essential step in the variational method is the choice of trial wave function. In this work, we study the viability of employing a neural network as our variational ansatz. As a first step towards phenomenologically interesting strongly coupled theories like quantum chromodynamics, we study scalar field theories with quartic couplings.

</details>

### [The Proper-Time Geometry of Scattering Amplitudes](https://arxiv.org/abs/2612.00178)
*Yingxuan Xu* · `hep-ph` · arXiv:2612.00178v1 · relevance 0.20

- **In one sentence**: The paper proposes writing multiloop scattering amplitudes in Schwinger proper-time form, where diagrams share one geometric space, and reports two-loop Higgs-pair and triple-Higgs calculations with exact masses in the physical region.
- **In plain words**: Particle physicists predict the outcome of collisions using "scattering amplitudes," which are usually built from many separate, hard-to-evaluate integrals, one per Feynman diagram (a bookkeeping picture of how particles interact). This paper rewrites these calculations in a different mathematical form, called Schwinger proper time, where the diagrams sit in one shared geometric space. The authors use this to compute two-loop corrections to Higgs-pair and triple-Higgs production, which they say take seconds and minutes on a laptop.
- **Why it matters**: If the approach holds up, it could make high-precision collider predictions for multi-particle final states far cheaper to compute, which matters for studying the Higgs self-interaction. The text does not compare its speed or accuracy with existing methods, so the practical impact is not yet established.
- **Background needed**: - Scattering amplitude: the quantity whose square gives the probability of a particle collision outcome.
- Feynman diagram: a sketch of particle interactions; each one contributes a mathematical integral.
- Loop: an internal closed path in a diagram; "two-loop" means calculations with two such closed paths, so more complex.
- Higgs boson: the particle that gives others mass; Higgs-pair and triple-Higgs production probe its self-interaction and its coupling to the top quark.
- Proper time: an auxiliary parameter from a standard alternative formulation of quantum field integrals.
- Exact masses in the physical region: computing with real particle masses for actual collision energies, rather than approximations.
- Gauge invariance, UV/IR singularities, causality: consistency properties and infinities that theorists must handle in these calculations. · level: research-level

<details><summary>Original abstract</summary>

The simplicity of scattering amplitudes is lost when they are expressed in terms of individual Feynman integrals. We show that this simplicity can be preserved in Schwinger proper time, where different Feynman diagrams form a common geometric space. Gauge invariance, ultraviolet and infrared singularities, and causality can thus be understood within a unified geometric framework. By eliminating the need to solve individual Feynman integrals, this representation turns otherwise intractable multiloop amplitude calculations into routine numerical computations. We demonstrate its power by calculating two-loop top-Yukawa and Higgs self-coupling contributions to Higgs-pair and triple-Higgs production with exact masses in the physical scattering region, requiring only seconds and minutes, respectively, on a personal laptop.

</details>

## Statistical physics

### [Phase transitions of centrally grafted copolymers and formation of aggregates by the segments](https://arxiv.org/abs/2612.00533)
*Binghao Tian, Michael Bachmann* · `cond-mat.stat-mech` · arXiv:2612.00533v1 · relevance 0.14

- **In one sentence**: Using microcanonical inflection-point analysis and replica-exchange Monte Carlo simulations, this paper maps the phase behavior of a coarse-grained model of a centrally grafted branched copolymer attached to a solid substrate, identifying expanded, adsorbed/desorbed globular, and crystalline phases and composite aggregates formed by the polymer segments.
- **In plain words**: This paper studies a long flexible polymer chain that is attached to a surface by its middle point, so it branches into two arms. Using computer simulations of a simplified model, the authors examine how the chain changes between stretched-out, compact, and ordered states as conditions shift. They report distinct transitions between these states and the formation of stable clusters made of parts of the chain.
- **Why it matters**: Understanding how grafted polymers switch between states matters for designing surface coatings, sensors, and soft materials that respond to their environment. The text describes a general simulation-based method for locating such transitions, but it does not give application claims, so any practical link is unconfirmed.
- **Background needed**: - Polymer: a long chain of repeating units (monomers); here a flexible chain.
- Copolymer: a chain made of more than one monomer type, with different attraction strengths between them.
- Grafting: attaching one point of a molecule to a surface; here the middle monomer is the anchor, giving two subchains.
- Coarse-grained model: a simplified representation that groups atoms into single beads to make simulation feasible.
- Phase transition: an abrupt change in the collective state of a system, such as melting or freezing.
- Microcanonical entropy analysis: studying how entropy (a count of possible arrangements) at fixed energy changes, to locate transitions.
- Replica-exchange Monte Carlo: a simulation method that runs several copies at different conditions and swaps them to sample states more thoroughly. · level: research-level

<details><summary>Original abstract</summary>

The branched copolymer-substrate system we investigate in this study represents a hybrid interface where the central monomer of a flexible polymer chain is grafted to a solid substrate. The presence of two subchains extending from the grafted monomer introduces additional structural complexity compared to end-grafted polymers. Different energy scales for interchain and intrachain monomer-monomer interactions cause even more heterogeneity. We employ the microcanonical inflection-point analysis method to study the phase behavior of a coarse-grained model for this system. For this purpose, extensive replica-exchange Monte Carlo simulations of the model were performed. Microcanonical statistical analyses of the entropy and its derivatives, combined with a detailed analysis of structural phase parameters, reveal distinct transitions between expanded, desorbed/adsorbed globular, and crystalline phases. This combined analysis uncovers the emergence of stable composite aggregates in several structural phases.

</details>

### [Yang-Lee zeros in machine learning: speciation and collapse in generative diffusion models](https://arxiv.org/abs/2612.02062)
*McKinley K. Paul* · `cond-mat.stat-mech` · arXiv:2612.02062v1 · relevance 0.11

- **In one sentence**: The paper locates complex-time zeros of the partition function for the speciation and collapse transitions in a generative diffusion model on a two-class Gaussian mixture, classifying speciation as second-order (via a mapping to the Curie-Weiss magnet) and collapse as first-order (via a time-parameterized random energy model).
- **In plain words**: Diffusion models generate new images by starting from noise and gradually turning it into a sample. Along the way, a sample first commits to one category (speciation) and later locks onto one specific training example (collapse), which is when the model stops generalizing and starts memorizing. The paper uses a mathematical tool from physics, the locations of special complex-valued zeros, to classify how sharp each of these two changes is, and reports that speciation is a smooth-type change while collapse is an abrupt one.
- **Why it matters**: It applies a established physics method (Yang-Lee zeros of the partition function) to a machine-learning model for the first time, as far as the text states, which may offer a new way to understand when memorization begins. The text only covers one simplified model with an exact score, so how far the results carry over to real diffusion models is not shown here.
- **Background needed**: - Partition function: a sum over all configurations of a physical system that encodes its thermodynamics; its zeros, when treated as complex numbers, reveal phase transitions.
- Yang-Lee zeros: zeros of the partition function that move toward the real axis as system size grows; how they approach the axis indicates the order of a transition.
- First-order vs second-order transition: first-order changes are abrupt (like boiling); second-order changes are gradual, with smooth onset (like magnetization in a magnet).
- Curie-Weiss magnet: a simple, exactly solvable model of magnetism in which every spin interacts with every other.
- Random energy model (REM): a toy model in which energies are assigned at random, often used to study disordered systems.
- Diffusion model: a generative AI method that learns to reverse a process of adding noise to data, producing new samples.
- Memorization vs generalization: whether a generative model reproduces training examples or creates new ones. · level: research-level

<details><summary>Original abstract</summary>

Yang and Lee showed that phase transitions are signaled by zeros of the partition function that approach the physical axis in the thermodynamic limit. Later work showed that the way in which the zeros approach the axis gives the order of the transition. However, partition-function zeros have not been located for any statistical-mechanics model of machine learning. Biroli and coworkers showed that the backward trajectories of a generative diffusion model on a two-class Gaussian mixture, with the exact empirical score, pass through two transitions: speciation, at which a trajectory commits to a class, and collapse, at which it commits to a single training image and can no longer generalize. This work presents the first computation of the zero loci of these transitions in complex diffusion time, thus extending Yang-Lee analysis to models of learning. For speciation, the joint density of $N$ cloned backward trajectories, introduced here, is shown to be identical to the partition function of the Curie-Weiss magnet and thus shares its well-known zero locus. These zeros approach the real axis along $45^\circ$ rays, identifying speciation as a second-order transition. The rays also follow from K.C. Lee's two-phase cumulant expansion of the zero condition, which was developed for first-order transitions and is here extended to a second-order transition. For collapse, the training point on which a trajectory ends competes with a time-parameterized random energy model (REM) formed by the rest of its class, as found by Biroli and coworkers. The zeros show that collapse, which heralds the onset of memorization, is a first-order transition. Furthermore, its leading zero determines the width of the memorization regime at the finite training-set size conditions relevant to real diffusion models.

</details>

## Condensed matter

### [Scatterings of ultracold atoms in mixed dimensions](https://arxiv.org/abs/2612.01370)
*Chenzheng Yu, Shina Tan* · `cond-mat.quant-gas` · arXiv:2612.01370v1 · relevance 0.21

- **In one sentence**: Theoretical study of two-body scattering of ultracold atoms in mixed dimensions, where one atom moves freely in 3D and the other is trapped to quasi-2D or quasi-1D by a harmonic potential, including elastic and inelastic cross sections, scattering parameters, and resonance positions.
- **In plain words**: The paper studies what happens when two very cold atoms collide, with one atom free to move in all three directions and the other squeezed by a trap so that it can only move in two (or one) directions. The authors define scattering measures for this mixed-dimension setting, work out how they relate to each other, and compute them numerically. They report a series of resonances as the inverse scattering length is varied, and give approximate resonance positions for the case where the scattering length is positive and small compared with the trap size.
- **Why it matters**: Mixed-dimensional setups are a way to study how atom interactions depend on confinement, which matters for experiments with ultracold gases. The text does not discuss specific experiments or applications, so its broader connections are unclear from this excerpt alone.
- **Background needed**: - Ultracold atoms: atoms cooled to temperatures near absolute zero, studied in traps made of laser or magnetic fields.
- Scattering length (a): a single number summarizing how strongly two atoms interact at low energy; its inverse (1/a) is varied in the paper.
- Harmonic confinement: a trap whose potential grows like a spring, here squeezing one atom so its motion is effectively two- or one-dimensional; l_perp is the width of that confinement.
- Scattering cross section: a measure of how likely collisions are, in elastic (no energy loss) or inelastic (internal energy changes) form.
- Resonance: a sharp increase in interaction strength at specific parameter values.
- Expansion in powers of a: approximating results as a series in the small scattering length, valid when |a| is much smaller than l_perp. · level: research-level

<details><summary>Original abstract</summary>

Based on previous studies in Y. Nishida and S. Tan, Phys. Rev. Lett. 101, 170401 (2008) and Phys. Rev. A 82, 062713 (2010), we investigate the scatterings of two ultracold atoms in mixed dimensions (with one atom being free to move in three dimensions, while the other atom being confined by some harmonic potential to quasi-two-dimensions or quasi-one-dimension), with particular emphasis on the low-energy regime. We define the elastic and the inelastic scattering cross sections and many scattering parameters in mixed dimensions, find their relationships, and numerically compute them. These numerical results demonstrate the presence of a series of resonances as one varies $1/a$, where $a$ is the atomic scattering length. We show approximate formulas for the resonance positions when $a$ is positive and much smaller than the harmonic confinement length $l_\perp$. For $|a|\ll l_\perp$ we expand the scattering cross sections and the scattering parameters in powers of $a$.

</details>

### [Half-integer non-Abelian topological insulators](https://arxiv.org/abs/2612.01899)
*Hanchao Wu, Huisheng Xu, Luqi Yuan et al.* · `cond-mat.mes-hall` · arXiv:2612.01899v1 · relevance 0.17

- **In one sentence**: The paper proposes half-integer non-Abelian topological phases in band structures without inversion-type symmetry, using a combined description of a Hamiltonian and its inversion partner, a gap-resolved bulk-boundary correspondence, and a tunable multiband lattice model.
- **In plain words**: The paper studies a kind of topological order in the energy bands of crystal-like materials, where the electron states are "tangled" and their geometric phases are not whole numbers. The authors show that these phases can take half-integer values and that pairing a system with its mirror-image (inverted) counterpart gives a whole-number description. They test this on a tunable model and report edge-state behavior, including switching of where edge states sit and signatures in temporal-interface scattering.
- **Why it matters**: Non-Abelian topology has grown as a way to classify band structures, but it has been hard to extend beyond systems with inversion-type symmetry; the text suggests this framework offers a route to do so. Its practical relevance for materials or devices is not established in the text, so that connection should be treated as speculative.
- **Background needed**: - Topological band theory: classifies electron energy bands by global properties that cannot change without closing an energy gap.
- Bloch bands: energy bands of electrons in a periodic crystal, labelled by momentum.
- Geometric (Berry-type) phase: a phase acquired by a quantum state as its parameters change; when quantized, it gives a topological invariant.
- Non-Abelian: bands that are coupled and mix, so their phases do not commute and must be treated together as a group.
- Inversion symmetry: a system looks the same when its coordinates are flipped through a point; it is often used to make topological invariants whole numbers.
- Edge states: electronic states confined to the boundary of a material, a hallmark of topological phases.
- Non-Hermitian analytic continuation: a mathematical extension of the Hamiltonian to complex values used to reveal hidden structure.
- Temporal interface: a boundary in time where a system's parameters change abruptly, used here to probe wave scattering. · level: research-level

<details><summary>Original abstract</summary>

Integer non-Abelian topological phases with inversion symmetry or related combined symmetries have expanded the scope of topological band theory; however, further exploration of non-Abelian topology without these symmetries has been hindered by non-quantized geometric phases arising from tangled Bloch bands. Here, we discover half-integer non-Abelian topological phases and develop a unified framework by treating a Hamiltonian and its inversion counterpart on equal footing. We demonstrate that the geometric phases of corresponding bands obey a quantized sum rule; the combined description admits an integer-valued topological characterization, whereas either Hamiltonian alone can exhibit half-integer topology associated with unpaired edge states. Through non-Hermitian analytic continuation, we reveal the geometric origin of half-integer topology and establish a gap-resolved bulk-boundary correspondence predicting the number of edge states in each band gap. Applying this framework to a tunable multiband lattice model, we demonstrate unique half-integer topological phenomena, including topological-phase-transition-induced switching of edge state localization and arrangement-dependent interface phenomena. Temporal-interface scattering provides signatures of these transitions. Our findings pave the way for the characterization and manipulation of half-integer non-Abelian topology, opening new opportunities for engineering topological matter.

</details>

## Particle physics

### [Fermionic Dark Matter Absorption: Supernova Bounds and the Geochemical Ceiling](https://arxiv.org/abs/2612.00994)
*Nicole F. Bell, Jayden L. Newstead, Michael B. G. Verde* · `hep-ph` · arXiv:2612.00994v1 · relevance 0.23

- **In one sentence**: A study of a dimension-six charged-current operator coupling nucleons, electrons and a light fermionic dark matter candidate, using supernova 1987A cooling/production limits together with geochemical detection projections for the LOREX solar-neutrino experiment.
- **In plain words**: The paper looks at a hypothetical light particle of dark matter that could be absorbed by atomic nuclei in a way that mimics neutrino-induced beta decay. Because the same interaction could also let dark matter be produced when electrons are captured inside a supernova, the authors use the 1987A supernova to set limits on how strong this interaction can be. They also propose looking for traces of the process in ancient minerals, and give projections for the LOREX experiment.
- **Why it matters**: The supernova argument sets bounds that the text says are much stronger, and reach lower dark matter masses, than existing bounds, which matters for a poorly explored region of light dark matter. The text does not establish whether such a particle exists, and the geochemical method is only a proposal with projected sensitivity.
- **Background needed**: - Dark matter: unseen material making up most of the matter in galaxies; here a hypothetical light fermion (a class of particles that includes electrons and neutrinos).
- Charged current operator: an interaction in which a particle changes identity by exchanging a charged W-type boson, as in beta decay.
- Dimension-six operator: a standard way of writing an effective interaction at low energies; a higher number means a weaker, more suppressed coupling.
- Beta decay / electron capture: a nucleus converts a proton and electron into a neutron (with a neutrino emitted or, here, a dark fermion).
- Transmutation: one element turning into another through nuclear change, which could leave a detectable chemical signature in minerals.
- Supernova 1987A: a nearby stellar explosion whose neutrino burst is used to test how much unexpected energy loss a new particle could cause.
- Solar neutrino experiment: a detector sensitive to neutrinos from the Sun; LOREX is named in the text as the experiment used for projections. · level: research-level

<details><summary>Original abstract</summary>

Fermionic dark matter absorption on nucleons through the charged current operator permits processes which mimic neutrino-induced beta decay. These processes can result in the transmutation of long lived elements in detectors and ancient terrestrial minerals. However, the same operator permits the production of dark matter through electron capture in supernovae. In this work, we use supernova 1987A to derive stringent constraints on dimension-six charged current operators which couple nucleons, electrons, and a new dark fermion. These constraints are much stronger, and extend to much lower dark matter masses, when compared to existing bounds. We also propose a new detection method based on the geochemical detection of dark matter and provide sensitivity projections using the solar neutrino experiment LOREX. Together, the supernova constraints and LOREX projections provide sensitivity to a large region of previously inaccessible parameter space of light dark matter.

</details>

### [Supernova 1987A strongly constrains light dark matter-nucleon scattering](https://arxiv.org/abs/2612.01000)
*Jayden L. Newstead* · `hep-ph` · arXiv:2612.01000v1 · relevance 0.21

- **In one sentence**: The paper argues that light dark matter particles produced in the hot proto-neutron star after supernova SN1987A would have drained energy and shortened the observed neutrino signal, so the cooling rate sets strong limits on spin-independent dark matter-nucleon scattering at MeV masses.
- **In plain words**: When a massive star collapses into a supernova, the newborn neutron star cools mainly by emitting neutrinos, and the neutrinos seen from SN1987A match that cooling. The paper asks whether hypothetical light dark matter particles, if they bump into ordinary nuclear matter inside the star, could be produced and escape, carrying away energy too fast. The authors report that this effect can rule out dark matter interaction strengths far weaker than current direct-detection experiments can reach.
- **Why it matters**: The text claims the supernova bound reaches cross sections down to about 4 x 10^-48 cm^2 for a 1 MeV Dirac-fermion dark matter with a heavy scalar mediator, which the authors say is far below future direct-detection reach. It also says the bound complements kaon-decay limits and could test freeze-in dark matter models that are otherwise hard to probe; the strength of these claims depends on the authors' astrophysical modelling, which this brief does not check.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies; its particle nature is unknown.
- Direct detection: experiments that look for dark matter hitting atomic nuclei in a detector underground.
- Cross section: a measure of how likely two particles are to interact; smaller means weaker coupling.
- Spin-independent scattering: a type of interaction whose strength grows with the number of nucleons in a target.
- Proto-neutron star: the hot, newly formed neutron star right after a supernova, which cools by emitting neutrinos.
- SN1987A: the supernova observed in 1987 in the Large Magellanic Cloud; its neutrino burst is used to test cooling theory.
- Trapping: if the interaction is too strong, particles are reabsorbed in the star and cannot escape, so the bound weakens at large cross sections.
- Freeze-in: a production scenario in which dark matter is made slowly through very weak interactions in the early universe.
- Kaon decays: rare decays of K mesons used to constrain light particles coupled to quarks. · level: research-level

<details><summary>Original abstract</summary>

The cooling rate of SN1987A provides a sensitive probe of new light particles coupled to the Standard Model. If dark matter scatters from nucleons, then the proto-neutron star could radiate light dark matter pairs. Using the leading production channel, we show that this mechanism can place strong constraints on the spin-independent dark matter-nucleon cross section at MeV masses. We find that cross sections down to $\sigma_{\chi N} \simeq 4 \times 10^{-48}~{\rm cm^2}$ can be probed for Dirac-fermion dark matter with $m_\chi \sim 1~{\rm MeV}$, coupled via a heavy scalar mediator. This is far below the reach of future direct-detection experiments and complements bounds from kaon decays, which exclude larger cross sections where trapping precludes the supernova bound. This mechanism can be used to constrain models of dark matter produced by freeze-in, which are otherwise difficult to test.

</details>

## Nuclear physics

### [Sub-Threshold $\mathrm{^{99m}Tc}$ Production Suggests Formation of a Bound Dineutron State](https://arxiv.org/abs/2612.01361)
*Lars Eggimann, Borys Bondar, Gaia Dellepiane et al.* · `nucl-ex` · arXiv:2612.01361v1 · relevance 0.18

- **In one sentence**: The authors measure sub-threshold production of technetium-99m from proton bombardment of enriched molybdenum-100 and argue that this points to a bound two-neutron (dineutron) state, constraining its binding energy to about 1.5–2.5 MeV.
- **In plain words**: The paper asks whether two neutrons can stick together briefly as a pair, which standard nuclear theory says should not happen. The team fired protons at molybdenum targets at energies too low to normally make technetium-99m, and still saw a clear amount of it. They attribute the excess to a dineutron escaping from the reaction, after subtracting all known background reactions.
- **Why it matters**: If confirmed, a bound dineutron would matter for understanding how neutrons interact and for models of neutron-rich nuclei and nuclear astrophysics. The text does not establish how robust the excess signal is, and the binding-energy range depends on combining the measurement with earlier Big Bang nucleosynthesis limits, so the result should be treated as suggestive pending independent checks.
- **Background needed**: - Threshold: the minimum energy a proton needs for a reaction to occur; here 7.8 MeV for the molybdenum-100 to technetium-99m reaction.
- Sub-threshold: measurements made below that minimum energy, where the reaction should be essentially absent.
- Dineutron: a hypothetical pair of neutrons bound together; most theories say it is unbound or only marginally bound.
- Binding energy: the energy needed to pull a bound system apart; lowering the effective threshold by this amount is the paper's key idea.
- Technetium-99m: a metastable (short-lived, excited) isotope whose activity is measured to quantify the reaction.
- Big Bang nucleosynthesis: the early-universe production of light elements, used here to set upper limits on dineutron binding. · level: research-level

<details><summary>Original abstract</summary>

We investigate the possible formation of a bound dineutron $^2\mathrm{n}$ via the $\mathrm{^{100}Mo(p,\,^{2}n)^{99m}Tc}$ nuclear reaction by performing sub-threshold cross-section measurements of the $\mathrm{^{100}Mo(p,{2n})^{99m}Tc}$ nuclear reaction. The escape of a dineutron in the outgoing channel would effectively lower the $7.8 \, \text{MeV}$ threshold of the $\mathrm{^{100}Mo(p,{2n})^{99m}Tc}$ reaction by its binding energy. Following the irradiation of highly enriched $\mathrm{^{100}Mo}$ targets with proton beams below the threshold energy, significant $\mathrm{^{99m}Tc}$ activity was observed, after accounting for all known proton and neutron-induced nuclear reactions as background contributions. This observation suggests the formation of a bound dineutron state. Combining our experimental observations with upper limits obtained from Big Bang nucleosynthesis calculations reported in previous studies, we constrain the dineutron binding energy to $1.5(7) \, \text{MeV} \lesssim B_{^2\mathrm{n}} \lesssim 2.5 \, \text{MeV}$.

</details>

### [Dyson-Schwinger equation studies of neutron star matter: Roles of vertex corrections and momentum dependence of renormalization functions](https://arxiv.org/abs/2612.02134)
*Zhao-Kun Yang, Jie Huang, Hao-Fu Zhu et al.* · `nucl-th` · arXiv:2612.02134v1 · relevance 0.18

- **In one sentence**: This paper extends Dyson-Schwinger equation calculations of neutron-star matter by solving for full frequency-momentum dependence of the renormalization functions and including lowest-order vertex corrections, with refitted quantum hadrodynamics parameters and a matched core-crust equation of state.
- **In plain words**: Neutron stars are extremely dense remnants of collapsed stars, and their size and maximum mass depend on how matter behaves at those densities. This paper refines an earlier theoretical model by relaxing two simplifications, and it reports that the resulting model gives neutron-star radii in reasonable agreement with observations, including a radius compatible with a very small, low-mass star (HESS J1731-347).
- **Why it matters**: The paper tries to make a theoretical description of neutron-star matter more reliable and to quantify how much the earlier approximations mattered. Its claims are tied to astrophysical observations (radii, tidal deformability, maximum mass), so it may matter for how such observations constrain dense-matter theory, though the text alone does not establish how robust these agreements are.
- **Background needed**: - Neutron stars: city-sized stellar remnants with more mass than the Sun, whose radius and maximum mass are probed by astronomical observations.
- Equation of state: the rule relating pressure to density for a material; it fixes how a star's mass and radius relate.
- Mass-radius relation and tidal deformability: observable quantities that a star's internal matter affects; tidal deformability measures how easily a star is stretched by a companion's gravity.
- Quantum hadrodynamics: an effective field theory in which nucleons (protons and neutrons) exchange mesons; its parameters are fitted to properties of ordinary nuclear matter.
- Dyson-Schwinger equations: nonperturbative equations from quantum field theory describing how particles' effective properties are modified by the surrounding many-body medium.
- Renormalization functions and vertex corrections: technical quantities that modify particle propagation and interactions; here they are computed with full dependence on energy and momentum.
- Core-crust matching: joining the dense inner core model to the less dense outer crust, which is needed for a complete star. · level: research-level

<details><summary>Original abstract</summary>

Dyson-Schwinger equations provide a nonperturbative field-theoretical framework to incorporate quantum many-body effects in dense matter beyond conventional relativistic mean-field theory. In a recent work, this framework was adopted to investigate the influence of nuclear quantum many-body effects on the equation of state of neutron stars, where the momentum dependence of renormalization functions $A_{0,1,2}(p_0,|\mathbf{p}|)$ and the vertex corrections to the nucleon self-energy were omitted. Those calculations gave rise to predictions broadly consistent with astrophysical observations but tended to yield overly large neutron-star radii and excessively high tidal deformabilities, in part due to the lack of a self-consistent core-crust treatment. To quantify the uncertainties from such approximations and improve the theoretical description, here we relax both simplifications and solve the coupled equations of $A_{0,1,2}(p_0,|\mathbf{p}|)$ with full frequency-momentum dependence together with the lowest-order vertex corrections. We refit the parameters of quantum hadrodynamics models, constrained by the empirical saturation properties of nuclear matter. We furthermore implement smooth matching between the core and realistic crust equations of state. With the resulting unified equation of state, we compute the mass--radius relation of neutron stars and the tidal deformability $\Lambda_{1.4}$. Our theoretical results are in reasonable agreement with astrophysical observations. In particular, our models produce neutron-star radii compatible with the extremely small radius ($R \approx 10.4\,\mathrm{km}$) of the recently observed ultra-low-mass neutron star HESS J1731-347 ($M \approx 0.77\,M_\odot$). Remarkably, the same models support a maximum neutron-star mass up to $M_{\mathrm{TOV}} \approx 2.5\,M_\odot$, which can accommodate all currently known massive neutron stars.

</details>

## Quantum information and computing

### [Scaling Laws for Neural Quantum Error Decoding](https://arxiv.org/abs/2612.02250)
*Zhai Wang, Muchun Yang, Boyu Jin et al.* · `quant-ph` · arXiv:2612.02250v1 · relevance 0.20

- **In one sentence**: The paper derives low-noise scaling laws for the mutual information between syndromes and logical outcomes in CSS quantum codes under independent Pauli noise, and uses the geometric coefficient to motivate memory (RNN width) choices for generative neural decoders.
- **In plain words**: Quantum computers make errors, and a decoder is the software that reads the error-detection measurements and works out what went wrong. This paper asks how much useful information those measurements carry about the hidden logical outcome, and how that amount grows when the physical error rate is small. It reports a leading term proportional to p·log2(1/p), with a coefficient counting single faults that touch both sides of a chosen cut in the code, and checks this against exact and Monte Carlo calculations for toric, 2D color, and bivariate-bicycle codes.
- **Why it matters**: It offers a way to connect the physical structure of a code and its noise to how much memory a neural decoder needs, which could help in designing such decoders. The text does not show how well the resulting width choices perform in practice, so the practical payoff is unclear from this summary alone.
- **Background needed**: - Quantum error correction (QEC): encoding logical information redundantly across many physical qubits so errors can be detected and fixed.
- CSS codes: a family of QEC codes built from two classical error-checking codes.
- Syndrome: the pattern of parity-check measurement results that signals errors without revealing the encoded data.
- Logical outcome: the actual encoded information that a decoder must infer.
- Independent Pauli noise: a simple error model where each qubit flips or phases independently with some probability p.
- Mutual information: a measure, in bits, of how much knowing one variable tells you about another.
- Low-noise scaling: how a quantity behaves as the error rate p goes to zero; p·log2(1/p) grows more slowly than p alone.
- Recurrent neural network (RNN): a neural network with internal memory, here used as a decoder; "width" means the size of its hidden memory.
- Toric, color, and bivariate-bicycle codes: specific families of QEC codes with different geometric layouts. · level: research-level

<details><summary>Original abstract</summary>

We derive geometric and noise scaling laws for predictive information in quantum error correction (QEC) and use them to guide the design of generative neural decoders. For finite Calderbank-Shor-Steane (CSS) codes under independent Pauli noise, the mutual information across a cut in the joint syndrome-logical distribution has a leading low-noise term proportional to $p\log_2(1/p)$. Its coefficient is a channel-weighted count of single faults affecting both sides of the cut, linking code geometry and noise to a necessary memory bound for recurrent neural network (RNN) decoders. Exact and Monte Carlo calculations test the information scaling for toric, 2D color, and bivariate-bicycle (BB) codes. We use the geometric coefficient and noise dependence to calibrate empirical RNN-width relations and select candidate widths for generative decoding under specified likelihood-based performance criteria. Together, these scaling law results connect the physical fault structure of quantum error correction codes to practical choices of neural decoder capacity.

</details>

### [Quantum Machine Learning for State Tomography Using Classical Data](https://arxiv.org/abs/2507.01246)
*Shabnam Jabeen, Dmytro Kurdydyk, Aadi Palnitkar et al.* · `quant-ph` · arXiv:2507.01246v2 · relevance 0.17

- **In one sentence**: A variational quantum circuit is trained on classical measurement outcomes to reconstruct unknown quantum states, tested in simulation and on IBM and IonQ hardware, including with incomplete measurement bases.
- **In plain words**: Quantum computers hold information in states that cannot be read directly, so scientists must rebuild a full description of a state from many repeated measurements. This paper proposes a machine-learning method that does this using only those ordinary measurement results, with no direct access to the quantum state, and that is designed to run on today's small, noisy quantum machines. The authors report simulated reconstructions of several kinds of states and test the approach on hardware from IBM and IonQ, with fidelity (a 0-to-1 score of how close the rebuilt state is to the true one) reaching 90% or higher in various scenarios.
- **Why it matters**: Full state tomography becomes impractical as systems grow, so a method that works on real hardware with only classical measurement data could matter for scaling up quantum devices. The text does not give details of the scaling behaviour or compare against standard tomography methods, so its practical advantage is not established here.
- **Background needed**: - Quantum state tomography: reconstructing the full description of an unknown quantum state from repeated measurements.
- Fidelity: a score from 0 to 1 measuring how closely a reconstructed state matches the true state.
- Variational quantum circuit: a adjustable quantum circuit whose settings are tuned by a classical optimizer, as in machine learning.
- NISQ (noisy intermediate-scale quantum) devices: current small quantum computers with significant errors.
- Measurement bases: the set of directions in which a qubit is measured; "incomplete" means not all standard bases are used.
- GHZ states and spin chain ground states: standard test states of several entangled qubits. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing quantum states from measurement data represents a formidable challenge in quantum information science, especially as system sizes grow beyond the reach of traditional tomography methods. While recent studies have explored quantum machine learning (QML) for quantum state tomography (QST), nearly all rely on idealized assumptions, such as direct access to the unknown quantum state as quantum data input, which are incompatible with current hardware constraints. In this work, we present a QML-based tomography protocol that operates entirely on classical measurement data and is fully executable on noisy intermediate-scale quantum (NISQ) devices. Our approach employs a variational quantum circuit trained to reconstruct quantum states based solely on measurement outcomes. We test the method in simulation, achieving high-fidelity reconstructions of diverse quantum states, including GHZ states, spin chain ground states, and states generated by random circuits. The protocol is then validated on quantum hardware from IBM and IonQ. Additionally, we demonstrate accurate tomography is possible using incomplete measurement bases, a crucial step towards scaling up our protocol. Our results in various scenarios illustrate successful state reconstruction with fidelity reaching 90% or higher. To our knowledge, this is the first QML-based tomography scheme that has been implemented on real quantum processors using exclusively classical measurements. This work establishes the feasibility of QML-based tomography on current quantum platforms and offers a scalable pathway for practical quantum state reconstruction.

</details>

## Optics and atomic physics

### [Single-pixel computational spectroscopy via reconfigurable multimode-fiber encoding](https://arxiv.org/abs/2612.00883)
*Dongxu Zhu, Sen Geng, Yuanhao Li et al.* · `physics.optics` · arXiv:2612.00883v1 · relevance 0.13

- **In one sentence**: A single-pixel computational spectrometer uses reconfigurable modal excitation in a multimode fiber as encoding patterns, reconstructing broadband spectra and resolving two lines about half the fiber's nominal correlation width apart.
- **In plain words**: The paper is about measuring the colors (wavelengths) of light very precisely using only one light detector instead of an array of many. The authors send light through a multimode optical fiber, where the light's spatial pattern can be reshaped, so each setting produces a different wavelength-dependent signal. From these signals a computer rebuilds the spectrum, and the team reports reconstructing a 60 nm-wide band from only 2.5% of the available settings and separating two laser lines 30 MHz (0.24 pm) apart.
- **Why it matters**: Resolving spectral features far finer than the fiber's own correlation width with a single detector is the central claim, and it could matter for molecular spectroscopy and remote sensing. The text does not show how the approach compares with existing high-resolution spectrometers, so its practical advantage is unclear from this abstract alone.
- **Background needed**: - Spectrum: the breakdown of light into its wavelengths (colors); spectral resolution is how finely two nearby wavelengths can be told apart.
- Single-pixel detection: measuring light with one detector and reconstructing an image or spectrum computationally from many patterned measurements.
- Multimode fiber: an optical fiber that carries light in many spatial patterns ("modes"); reshaping the input changes how light exits.
- Correlation width: the wavelength range over which the fiber's wavelength-dependent response stays similar; features much finer than this are hard to resolve by ordinary means.
- Units: 1 pm (picometer) is a trillionth of a meter; 30 MHz at telecom wavelengths corresponds to about 0.24 pm.
- Compressive reconstruction: recovering a full spectrum from far fewer measurements than normally needed, which the 2.5% figure refers to. · level: research-level

<details><summary>Original abstract</summary>

Single-pixel computational spectroscopy offers a powerful approach to molecular spectroscopy and remote sensing, yet achieving sub-picometer spectral resolution remains challenging. Here, we demonstrate single-pixel computational spectroscopy with sub-correlation-width super-resolution enabled by reconfigurable multimode-fiber (MMF) encoding. By reconfiguring the modal excitation while maintaining a fixed projection onto a single-mode fiber, we generate diverse wavelength-dependent intensity responses that serve as encoding patterns for computational spectral reconstruction. In a broadband configuration, we reconstruct spectra spanning 60 nm (1540-1600 nm) using only 2.5% of the available modulation states, with a residual standard deviation below 8%. In a separate high-resolution configuration, we track single-frequency laser shifts in 2 MHz increments and resolve two spectral lines separated by 30 MHz (0.24 pm), corresponding to approximately half the nominal MMF correlation width. These results demonstrate both broadband spectral reconstruction and sub-correlation-width resolution in a single-pixel architecture, offering a versatile approach to high-resolution computational spectroscopy.

</details>

### [A zero-dead-time optical lattice clock with continuously renewed atoms](https://arxiv.org/abs/2612.00620)
*Ryoto Takeuchi, Koki Nishida, Shigenori Tsuji et al.* · `physics.atom-ph` · arXiv:2612.00620v1 · relevance 0.12

- **In one sentence**: A two-zone optical lattice clock in which a moving lattice carries a continuous stream of 88Sr atoms, so the clock laser gets feedback without the dead time that causes Dick-effect noise, and the stabilised light is used to probe an independent 87Sr transition.
- **In plain words**: Atomic clocks keep time by locking a laser to the vibration frequency of atoms, but in standard designs the laser is only checked in short bursts with gaps in between, and those gaps let laser noise leak into the result. This paper describes a clock that avoids the gaps by moving atoms through a light trap, so that different stages of the measurement happen at different positions along the stream rather than one after another. The authors report that this setup can lock a laser well enough to see the expected interference patterns with a 12-second dark time, and reach a stability of about 5 parts in 10^18 after a few hundred seconds.
- **Why it matters**: Reducing the dead-time noise that limits optical clocks matters for precision timing, tests of fundamental physics and gravity sensing. The text is limited to a single demonstration, and it does not show how the approach compares with existing zero-dead-time clocks beyond the stated figures; its suggested use in compact clocks with centimetre-scale cavities is a stated aim rather than a shown result.
- **Background needed**: - Optical atomic clock: uses a laser locked to a very narrow light-absorbing transition in atoms, such as strontium.
- Optical lattice: a standing pattern of laser light that traps atoms in a grid of small wells.
- Dick effect: noise in a clock's output caused by gaps in measurement, during which the laser drifts unobserved.
- Dead time: the idle gap between measurements when the clock is not interrogating atoms.
- Ramsey fringes: interference patterns obtained by probing atoms twice with a laser, used to pin down the laser frequency.
- Fractional frequency instability: how much a clock's frequency wanders, expressed as a fraction of the frequency itself.
- Flicker floor: a noise level that stops improving with averaging time.
- Two isotopes: 88Sr is used for the laser stabilisation stream and 87Sr for the independent clock transition. · level: research-level

<details><summary>Original abstract</summary>

Optical clocks use atomic transitions to control laser frequency and resolve fractional frequency shifts at the $10^{-18}$ level, enabling precision tests and gravitational sensing. Their performance relies on an ultrastable laser preserving phase between atomic measurements. In conventional optical lattice clocks, atoms are prepared, interrogated and detected serially in time; the gaps alias laser noise through the Dick effect. Existing zero-dead-time clocks fill these gaps by alternating between independently prepared ensembles. Longitudinal interrogation of transported atoms offers a single-stream alternative, but its ability to stabilise a clock laser has not been demonstrated. Here we show that a moving optical lattice maps the clock sequence from time into space, providing uninterrupted feedback from a continuously renewed stream of $^{88}\mathrm{Sr}$ atoms. The stabilised light resolves Ramsey fringes with a 12-s dark time on an independent $^{87}\mathrm{Sr}$ clock transition and reaches a fractional comparison instability of $5\times10^{-18}$ after a few hundred seconds. At higher transport speed, feedback suppresses added laser noise with a $1\times10^{-15}$ flicker floor. These modes demonstrate the complementary functions of a two-zone clock: narrow-linewidth frequency discrimination and rapid stabilisation. Together, these results provide an experimental blueprint for compact optical clocks targeting $10^{-18}$-level stability using centimetre-scale reference cavities.

</details>

## Fluids and plasma

### [A Variational Lattice Boltzmann Approach to Quantum Computational Fluid Dynamics: Platform, Error Budget, and Verification](https://arxiv.org/abs/2612.02030)
*Madhava Syamlal, Carter Copen, Prakash Saini et al.* · `quant-ph` · arXiv:2612.02030v1 · relevance 0.13

- **In one sentence**: The paper presents QubitFlux, a platform for a variational quantum lattice Boltzmann fluid solver (VQCFD) with a nine-level error budget, verified on plane Couette flow on a 4x4 lattice using simulated quantum backends, and explicitly makes no claim of quantum advantage.
- **In plain words**: Computer simulations of fluid flow, like air over a wing, need huge amounts of memory on ordinary computers. This paper tests whether a quantum computer could store the flow compactly and run a simple flow simulation, and it builds a software platform and a way to track each source of error. On a small test case run on simulated quantum computers, the method matched the classical calculation exactly when there was no sampling noise, but repeated measurements (shots) and simulated device noise added errors that grew over the run.
- **Why it matters**: It is a careful, self-critical status report: it sets out what would have to be true for quantum computers to speed up fluid simulation, and it shows the error sources that block that. It matters mainly to researchers in quantum computing and computational fluid dynamics, and the authors state that no advantage has been shown.
- **Background needed**: - Computational fluid dynamics (CFD): simulating how fluids move by computing values on a grid of points.
- Lattice Boltzmann Method (LBM): a CFD approach that tracks particle-like distributions on a grid and steps them forward in time.
- Qubit: the basic unit of quantum information; n qubits can encode 2^n values, so log2 N qubits can hold a grid of N points.
- Hybrid quantum-classical: part of the calculation runs on a quantum circuit, part on an ordinary computer.
- Shots: repeated measurements of a quantum circuit; each measurement gives a random sample, so fewer shots means noisier results.
- Plane Couette flow: a simple benchmark flow between two parallel plates, one moving relative to the other.
- Quantum advantage: a clear speed or capability gain over the best classical method; the paper says this is not shown. · level: research-level

<details><summary>Original abstract</summary>

High-fidelity Computational Fluid Dynamics (CFD) on classical computers is limited by memory and data movement. Quantum computers offer a different trade: a flow field on N grid points can be held in log_2 N qubits. Whether this compact representation can yield a faster solver is an open question. This paper reports the status of one approach, Variational Quantum Computational Fluid Dynamics (VQCFD), which casts the Lattice Boltzmann Method (LBM) as a hybrid quantum-classical computation. We describe QubitFlux, a platform that hosts VQCFD solvers and runs an OpenFOAM-compatible case on classical, simulated-quantum, and quantum-hardware backends. The solver studied here holds each distribution function as M cosine modes and needs no optimizer. We also introduce a nine-level error budget that lets the errors of a quantum CFD solution be switched on one at a time, and apply it to plane Couette flow on a 4x4 lattice on simulated-quantum backends. For this case, the reformulation reproduces classical LBM to machine precision, and with an exact state preparation the representation error is at round-off. In contrast, the sampling error from a finite number of repetitions (shots) per circuit accumulates along the trajectory: at 10^5 shots per circuit, the velocity error after 100 steps is about 10%. Simulated device noise adds a bias that takes the solution past a pre-specified acceptance threshold within five steps. For this case the solver also has a cheap classical counterpart, so the case is a testbed, not a route to advantage. Quantum advantage is realizable only if both errors are under control, the mode count grows slowly enough with N, the quantities of interest stay few as N grows, and the representation has no classical counterpart of similar cost. We claim none here. The results establish a verified baseline, a platform, and a method for measuring progress toward advantage.

</details>

### [Hidden wave turbulence of a fragmenting fluid interface](https://arxiv.org/abs/2612.01322)
*Saini Jatin Rao, Akhil Aravind, Akarsh Choudhary et al.* · `physics.flu-dyn` · arXiv:2612.01322v1 · relevance 0.10

- **In one sentence**: The paper argues that the edge of a liquid jet torn apart by blast waves (Weber number about 10^3 to 10^5) contains both sparse shock-like jumps and a background interface that may follow capillary wave turbulence with a k^(-15/4) spectrum.
- **In plain words**: When a blast wave hits a liquid jet, the liquid surface breaks into fragments in a violent way. This paper looks closely at the edge of such a jet and reports two kinds of motion: rare sharp, shock-like jumps where the surface folds over, and a calmer, roughly Gaussian background between them. The authors suggest that this calmer background may still behave like a turbulent field of small ripples, even though the overall breakup is catastrophic.
- **Why it matters**: It challenges the assumption that catastrophic fragmentation is purely chaotic, and it proposes that organized wave turbulence could persist underneath it. The text does not show how far this applies beyond blast-driven jets, so the wider significance remains uncertain.
- **Background needed**: - Weber number: ratio of inertial (flow) forces to surface tension; large values mean strong aerodynamic forcing.
- Blast wave: a sudden pressure pulse moving through air that pushes on the liquid.
- Wavenumber spectrum: a way of showing how much ripple energy sits at each spatial scale; k is wavenumber (1/wavelength).
- k^(-2) and k^(-15/4): power-law slopes describing how energy falls off with scale; the second is the predicted capillary (surface-tension-driven) turbulence law.
- Burgers-like intermittency: rare, sharp shock-like jumps in a field, similar to those in a simplified model of fluid turbulence.
- Gaussian: a statistically ordinary, bell-curve-like distribution of fluctuations, as opposed to one dominated by rare spikes.
- Capillary dispersion: the relation between wave speed/frequency and wavelength for surface-tension waves. · level: research-level

<details><summary>Original abstract</summary>

Whether a liquid interface fragmenting under strong aerodynamic forcing is turbulent remains unclear. The edge of liquid jets fragmented by blast waves (Weber number $We \sim 10^{3}-10^{5}$) reveals two components. Sparse shock-like jumps, formed by interface steepening and folding, set $k^{-2}$ wavenumber spectra and Burgers-like intermittency. Between them, the interface is nearly Gaussian and relaxes toward the capillary Kolmogorov--Zakharov spectrum $k^{-15/4}$, with intrinsic frequency spectra that follow capillary dispersion. Capillary wave turbulence may therefore persist beneath catastrophic fragmentation.

</details>

## Biological physics

### [GPU-parallel flicker spectroscopy of red blood cell populations](https://arxiv.org/abs/2612.02317)
*Jorge Barcenilla Gonz\'alez, Sandra Montalvo-Quir\'os, Claudia Varela-Guisasola et al.* · `physics.bio-ph` · arXiv:2612.02317v1 · relevance 0.12

- **In one sentence**: The paper extends contour-based red blood cell flicker spectroscopy from single cells to populations by GPU-parallel tracking of all eligible cells in a brightfield video, fitting a confined Helfrich model to get cell-resolved bending rigidity, tension and confinement.
- **In plain words**: Red blood cells constantly shimmer slightly, and this shimmer carries information about how stiff and tense their outer membrane is. Until now, measuring it has been done one cell at a time, which is slow for studying many cells. The authors built a method that tracks all suitable cells in one ordinary microscope recording at once, and applied it to 4,729 cells from six healthy donors.
- **Why it matters**: Measuring the mechanics of many individual cells at once could help population-scale studies of blood cell health, and the paper reports detecting a response to the drug quercetin. The text does not establish clinical relevance, so its broader use remains to be shown.
- **Background needed**: - Red blood cell membrane: a thin lipid-and-protein skin over an internal scaffold (cytoskeleton) that gives the cell its shape and flexibility.
- Flickering: small, random, spontaneous wobbles of the membrane, visible under a microscope.
- Helfrich model: a standard physics description of how curved membranes bend, using bending rigidity (resistance to bending), tension, and confinement from the scaffold.
- Flicker spectroscopy: analyzing the frequency content of the wobbles to estimate those mechanical properties.
- GPU-parallel processing: using graphics-card hardware to run many calculations simultaneously.
- Brightfield microscopy: ordinary light microscopy without special staining or labels.
- Quercetin: a plant-derived compound used here as a controlled perturbation of the membrane. · level: research-level

<details><summary>Original abstract</summary>

The spontaneous membrane fluctuations of red blood cells (RBCs), known as flickering, provide access to membrane mechanics within Helfrich's curvature-elasticity framework. However, contour-based flicker spectroscopy has remained predominantly a single-cell technique, limiting its applicability to population-scale studies. Here, we introduce GPU-parallel flicker spectroscopy to interrogate simultaneously all eligible RBCs within a conventional brightfield recording. Combining deep-learning-based cell selection with GPU-batched sub-pixel contour tracking and motion correction, the method preserves the spatial, temporal and modal structure of individual membrane fluctuations. Increasing the number of tracked cells from one to seven increases the tracking time by only 11%. An instrument-corrected, confined Helfrich model yields cell-resolved estimates of effective bending rigidity, tension and cytoskeletal confinement, complemented by spatially resolved descriptors of membrane dynamics. This multiscale representation transforms conventional videomicroscopy into mechanical maps of cell populations. We demonstrate the method on 4,729 RBCs from six healthy donors, resolving donor-dependent mechanical heterogeneity and detecting the response to a controlled membrane perturbation by quercetin. By extending Helfrich-based membrane fluctuation spectroscopy to the population scale, this technology provides a framework for fluctuation-based mechano-cytometry.

</details>

### [Spheroid rounding conceals lasting changes in cell contacts](https://arxiv.org/abs/2612.01642)
*Liyang Wang, Tao Zhang* · `cond-mat.soft` · arXiv:2612.01642v1 · relevance 0.07

- **In one sentence**: In a three-dimensional vertex model of a spheroid, cell-neighbor rearrangements persist after the outline recovers from a motility pulse, and early measurements of contact change improve forecasts of late remodeling, including in mouse mammary organoid movies.
- **In plain words**: The paper asks whether a ball of cells keeps a lasting record of being pushed and pulled, even after its outside looks round again. Using a computer model of cell packing and a set of mouse mammary organoid movies, the authors found that cells keep swapping neighbors well after the shape recovers. Tracking how many cell contacts changed early on made later changes easier to predict.
- **Why it matters**: Shape and cell movement are the usual ways tissue mechanics is read, and this work suggests that counting changed cell contacts can reveal a hidden memory that those measures miss. The link to real tissue is supported only by the organoid forecasting result; whether the approach generalizes to other tissues is not shown in the text.
- **Background needed**: - Vertex model: a computer model that represents each cell as a polyhedron-like shape whose faces and edges can change, used to simulate tissue mechanics.
- Spheroid: a roughly spherical clump of cells, used here as a simplified stand-in for tissue.
- Topological memory: a lasting record in how cells are connected to their neighbors, as opposed to where they sit in space.
- Contact change: the fraction of a cell's original neighbors it has lost or gained over time.
- Solid-like vs fluid-like tissue: tissues that hold their arrangement versus ones where cells flow and rearrange more freely.
- Organoid: a small lab-grown tissue structure derived from cells, here from mouse mammary glands.
- Degeneracy: many different internal cell arrangements can produce the same outer shape. · level: research-level

<details><summary>Original abstract</summary>

Macroscopic shape and cell-displacement fields are standard readouts of tissue mechanics, yet many internal cell packings share the same spherical outline and cells can slide past one another without swapping partners. What breaks this degeneracy -- what determines how much topological memory survives a deformation cycle, and what minimal observable captures it? As a spheroid in a three-dimensional vertex model regains its round outline after a motility pulse, its cells continue to lose their original neighbors. A weak pulse leaves a stable excess of altered contacts in solid-like tissue relative to age-matched undriven controls. In fluid-like tissue the gap narrows as the controls catch up. Pausing between equal bursts lets cells in fluid-like tissue move farther relative to their neighbors during the second burst while changing fewer partners on balance. Sliding along shared faces could accommodate this extra motion. Measuring excess contact change early in recoil improves forecasts based on pulse parameters and peak deformation. The error in predicting late remodeling falls by more than half after continuous pulses and by over a third after interrupted pulses. In membrane movies of six mouse mammary organoids growing without an imposed pulse, adding the first 33 minutes of contact change to shape and cell count cuts the error in forecasting cumulative remodeling over 132 minutes by 43% across held-out organoids.

</details>

## Climate, atmosphere and Earth

### [Generative emulation of past and near-future climate variability](https://arxiv.org/abs/2612.02227)
*Violette Launeau, Mathieu Vrac, Francesco Immorlano et al.* · `physics.ao-ph` · arXiv:2612.02227v1 · relevance 0.19

- **In one sentence**: The paper trains a flow-matching generative model (Genevra) on an Earth System Model large ensemble, then fine-tunes it on reanalysis data, to emulate joint monthly temperature and precipitation anomalies conditioned on CO2, aerosols, and month.
- **In plain words**: Climate simulations are expensive and biased, so they give only a limited number of examples of rare extreme weather, such as heat combined with rain deficits. This paper uses a machine-learning model that learns the pattern of monthly temperature and rainfall from existing simulations, then adjusts it to match observed historical data. The authors report that it matches established statistical correction methods on average conditions, extreme-value statistics, and how temperature and rainfall relate, while being able to generate far more samples than the simulations provide.
- **Why it matters**: Better estimates of rare extremes matter for risk planning, and this approach tries to get more samples out of limited simulation budgets. The text does not show how well the extra samples hold up for the rarest events beyond the stated comparisons, so the "unprecedented sampling" claim should be read as the authors' own assessment.
- **Background needed**: - Earth System Model (ESM): a computer model of climate; a "large ensemble" is many runs with slightly different starting conditions.
- Reanalysis: a gridded record of past weather built by combining observations with a model.
- Bias correction: statistical adjustment that makes model output match observations.
- Anomaly: departure from a typical (average) value for that month and place.
- Extreme-value statistics: methods for estimating how often rare events occur.
- Generative model / flow matching: a machine-learning method that learns a probability distribution and can produce new samples from it.
- Fine-tuning: further training a pretrained model on a smaller, different dataset. · level: research-level

<details><summary>Original abstract</summary>

Recent climate extremes have exceeded many historical observational records. Yet, estimating changes in those extremes with Earth System Models is limited by their biases and the cost of those simulations, inherently limiting the sampling of the rarest extreme events. To address this gap, we train Genevra, a flow-matching generative model on an Earth System Model large ensemble to learn the joint distribution of monthly temperature and precipitation anomalies as a function of CO2 concentration, aerosols, and month, and fine-tune on reanalysis correcting both mean and rare-event statistics. On mean state, extreme-value statistics and temperature-precipitation dependence, the fine-tuned model performs on par with established statistical bias correction methods. Whereas these methods are limited to the number of realizations the Earth System Model provides, Genevra is able to achieve unprecedented sampling of past and future climate variability at the global scale, including the simulation of rare extreme events.

</details>

### [A stage-by-stage checklist for responsible AI in weather and climate modelling](https://arxiv.org/abs/2612.01953)
*Amirpasha Mozaffari, Filippo Dainelli, Marina Casta\~no et al.* · `physics.ao-ph` · arXiv:2612.01953v1 · relevance 0.15

- **In one sentence**: A proposed stage-by-stage checklist that helps weather and climate modellers assess their machine learning projects against environmental sustainability, equity and fairness, and trustworthiness and transparency, with examples drawn from existing literature.
- **In plain words**: Scientists are increasingly using AI and machine learning to build weather and climate models, but turning ideas about doing this responsibly into everyday research decisions is hard. This paper pulls together discussions from the existing literature into a practical list of questions that researchers can ask themselves at each step of building a model. The text does not report experiments or measured results; it describes the checklist and points to examples and suggestions from other work.
- **Why it matters**: Weather and climate models inform decisions that affect many people, and the energy use of AI training is a growing concern, so a practical tool for checking these choices may be useful to practitioners. The text itself does not show how widely the checklist has been adopted or tested, so its practical impact remains unclear.
- **Background needed**: - Machine learning (ML) / AI: computer methods that learn patterns from data, here used to emulate or speed up parts of weather and climate models.
- Earth system modelling: computer simulations of the atmosphere, oceans, land and ice together.
- Responsible AI: a set of principles (sustainability, fairness, transparency, trustworthiness) for designing AI systems well.
- Environmental sustainability here means the energy and computing cost of building and running models.
- Equity and fairness refers to who benefits from or is affected by a model, including communities and regions that may be underrepresented in data.
- Trustworthiness and transparency concern whether results can be explained, checked, and relied upon.
- Model development pipeline: the sequence of steps from collecting data through designing, training, testing and releasing a model. · level: introductory

<details><summary>Original abstract</summary>

As machine learning and artificial intelligence find their way into nearly every aspect of climate, weather, and Earth system modelling, it is worth analysing how our design decisions shape the science, the computational resources required, and the communities affected by our models. A growing body of literature discusses the ethical, equitable, green, transparent, and trustworthy implementation of ML/AI in Earth and environmental sciences, yet translating these principles into day-to-day research practice remains a challenge. Here, we distill these discussions into a practical checklist that ML/AI and Earth science practitioners can use to assess their own applications across three dimensions of responsible AI: environmental sustainability, equity and fairness, and trustworthiness and transparency. For each question, we point to concrete examples and actionable suggestions from recent literature, in order to bridge the gap between aspirational principles and the decisions researchers face at every stage of the model development pipeline.

</details>

## Cosmology

### [Studies on clustering of dynamical dark energy](https://arxiv.org/abs/2612.02032)
*Yunliang Ren, Hoernisa Iminniyaz, Xiaofeng Yang et al.* · `astro-ph.CO` · arXiv:2612.02032v1 · relevance 0.17

- **In one sentence**: A cosmology study that tests whether a time-evolving dark energy (CPL w0-wa parametrization, PPF perturbation framework) clusters, by fitting rest-frame sound speed priors against CMB, lensing, supernova, BAO and Weyl-potential data.
- **In plain words**: Dark energy is the unknown cause of the universe's accelerating expansion. Recent DESI measurements hint that it may change over time, so this paper asks whether dark energy also clumps, or "clusters", as matter does. The authors fit a model to several combined datasets and find that clustering is only weakly constrained, with no clear sound speed and no strong sign of substantial clustering.
- **Why it matters**: Whether dark energy clusters bears directly on how the universe's structure grows and on whether the cosmological constant model is adequate. The paper's main contribution is a careful statement of what current data cannot yet settle, rather than a new detection.
- **Background needed**: - Dark energy: the unknown component driving cosmic acceleration; standard model (LambdaCDM) treats it as a constant.
- Equation of state w: ratio of dark energy pressure to density; CPL form lets w change with time (parameters w0, wa).
- Sound speed c_s^2: sets how dark energy perturbations (clumps) propagate; c_s^2 = 0 means it clusters like matter.
- Priors: uniform on c_s^2 versus uniform on log10 c_s^2 change how much weight small values receive.
- Datasets: Planck and ACT CMB, CMB lensing, DESI BAO (galaxy-distance rulers), PantheonPlus and DES supernovae, cosmic chronometers, Weyl potential (gravity-lensing measurements).
- Model comparison: asks whether extra parameters improve fit enough to justify them. · level: research-level

<details><summary>Original abstract</summary>

Recent results from the Dark Energy Spectroscopic Instrument (DESI) suggest that the dark energy equation of state may evolve, motivating a test of its clustering properties. We use the Chevallier--Polarski--Linder (CPL) parametrization and the parameterized post-Friedmann (PPF) framework for dark energy perturbations, exploring the rest-frame sound speed with uniform priors on $c_s^2$ and $\log_{10}c_s^2$ and considering the limiting case $c_s^2=0$. The main data combination includes Planck primary cosmic microwave background (CMB) data, the joint CMB lensing likelihood from the Atacama Cosmology Telescope (ACT) DR6 and Planck PR4, PantheonPlus supernovae, DESI DR2 baryon acoustic oscillation (BAO) data, and Weyl potential measurements. Alternative combinations include DES-Dovekie supernovae and a late-time combination with cosmic chronometer (CC) data. For the full data combination, the uniform $c_s^2$ prior gives an almost featureless posterior, while the logarithmic prior yields a broad non-Gaussian distribution with greater weight at larger $c_s^2$, although small values remain allowed. Model comparison indicates that the improvement over the standard $\Lambda$ cold dark matter ($\Lambda$CDM) model arises mainly from allowing the CPL equation of state to evolve, whereas introducing the sound speed as an additional free parameter provides no consistent advantage over smooth $w_0w_a$CDM. Overall, current observations leave the clustering properties of dynamical dark energy only weakly constrained, with no clear determination of a characteristic sound speed and no statistically compelling indication of substantial dark energy clustering.

</details>

### [Charged-lepton asymmetries reshape neutrino flavor evolution in the early Universe](https://arxiv.org/abs/2612.02366)
*Julien Froustey, Cyril Pitrou* · `hep-ph` · arXiv:2612.02366v1 · relevance 0.16

- **In one sentence**: The paper shows that charged-lepton asymmetries, previously neglected, add a mean-field term to neutrino oscillations that delays and alters flavor conversions of neutrinos in the MeV era before big-bang nucleosynthesis, and it introduces a multi-momentum treatment of these asymmetries.
- **In plain words**: Soon after the Big Bang, the early universe may have had imbalances between particles and antiparticles of certain types, called lepton asymmetries, and these may have been much larger than the matter imbalance we see today. Neutrinos swap between three types, and this swapping can redistribute those imbalances before light elements form. The authors argue that earlier studies left out the small charged-lepton imbalances, and that including them substantially changes how the neutrinos swap types.
- **Why it matters**: Lepton asymmetries affect predictions for light-element abundances and the cosmic microwave background, so getting their evolution right matters for linking early-universe physics to observations. The text does not show how large the observational consequences are, so the practical impact remains to be judged from the full paper.
- **Background needed**: - Big-bang nucleosynthesis: the formation of light elements (hydrogen, helium, lithium) in the first few minutes after the Big Bang.
- Lepton asymmetry: an excess of particles over antiparticles for leptons (electrons, muons, taus and their neutrinos), measured as a net imbalance.
- Neutrino flavor oscillation: neutrinos change between three types (electron, muon, tau) as they travel, a quantum effect.
- Mean-field contribution: an effective push on neutrinos from the surrounding medium of particles, which shifts how they oscillate.
- MeV era: the period when the universe was at temperatures of about a million electron-volts, just before nucleosynthesis.
- Multi-momentum treatment: tracking neutrinos with a range of energies rather than a single average energy. · level: research-level

<details><summary>Original abstract</summary>

Primordial lepton asymmetries, possibly orders of magnitude larger than the baryon asymmetry, are key properties of particle physics in the early Universe. However, connecting them to cosmological observables, such as light-element abundances or cosmic microwave background anisotropies, requires an accurate treatment of their redistribution by neutrino oscillations prior to big-bang nucleosynthesis. We show that this evolution is dramatically altered when one includes the effect of charged-lepton asymmetries, which were prematurely neglected in previous studies. Indeed, even if small, they have a mean-field contribution to neutrino oscillations that strongly delays and eventually alters flavor conversions in the MeV era. We introduce a consistent, multi-momentum treatment of lepton asymmetries throughout this epoch, obtaining new preferred directions in the parameter space of flavor-dependent asymmetries.

</details>

## Galaxies

### [Formation of supermassive black holes in galactic nuclei. III. Merging intermediate-mass black holes and intermediate-mass ratio inspirals as LISA probes of seed growth](https://arxiv.org/abs/2612.00175)
*Abbas Askar* · `astro-ph.GA` · arXiv:2612.00175v1 · relevance 0.24

- **In one sentence**: A population-synthesis study predicting how many gravitational-wave mergers of intermediate-mass black holes (IMBHs) falling into galactic nuclei LISA could detect, and how gas accretion onto the central black hole changes the expected intermediate-mass-ratio inspiral (IMRI) fraction.
- **In plain words**: Some black holes of intermediate mass may form in dense star clusters, then sink to the centre of a galaxy when their host clusters merge into the galaxy's nucleus. This paper models how often such black holes would merge with the central black hole and how many of these mergers the planned space gravitational-wave detector LISA could see. The authors find that LISA would likely detect only a few such events, with gas feeding the central black hole raising the share of detectable "heavy" inspirals.
- **Why it matters**: The study suggests LISA could test whether massive black holes grow from early seeds fed by gas, which bears on how supermassive black holes form. The authors note that a high share of IMRIs alone would not prove this, because mergers with an existing massive black hole also produce them, so the link to the seed scenario is indirect.
- **Background needed**: - Black hole mass classes: stellar-mass (a few to tens of solar masses), intermediate-mass (roughly 100 to 100,000 solar masses), and supermassive (millions to billions).
- Dynamical friction: drag from surrounding stars that makes clusters and heavy objects sink toward a galaxy's centre.
- Nuclear star cluster (NSC): a dense star cluster at the centre of many galaxies.
- Gravitational waves: ripples in spacetime from merging black holes; LISA is a planned space-based detector sensitive to them.
- Mass ratio q: the smaller black hole's mass divided by the larger one's. IMRIs have 10^-4 ≤ q < 10^-2.
- Eddington rate: the maximum steady accretion rate before radiation pressure halts gas infall; the fiducial model accretes at about 10% of this.
- Population synthesis: simulating many galaxies with assumed rules to predict statistics rather than observing one object.
- Gravitational-wave recoil: a kick a merged black hole can receive, which may eject it from the nucleus. · level: research-level

<details><summary>Original abstract</summary>

Intermediate-mass black holes (IMBHs) formed in dense star clusters can reach galactic centres when their host clusters sink by dynamical friction and merge into nuclear star clusters (NSCs). These IMBHs could seed supermassive black holes or contribute to their growth. We predict the number and properties of mergers detectable with the Laser Interferometer Space Antenna (LISA) when multiple IMBHs reach the same nucleus, and assess whether these observations could constrain this formation and growth scenario. We extend our population synthesis of galaxies and NSCs to follow IMBH delivery, central black hole growth through gas accretion, mergers, and gravitational-wave recoil. We compute expected LISA detections for 42 models. In our fiducial model, the central black hole doubles its mass every 300 Myr, about 10% of the Eddington rate. We expect 2.3 detections in four years using the present-day number density of galaxies, or 0.76 using the observed number density of galaxies of the same stellar mass at the merger redshift. For NSCs assembled between redshifts 4 and 1, our models give 0.1-6 detections, depending mainly on how many IMBHs reach the nucleus and when they arrive. Gas accretion increases the fraction of detected heavy intermediate-mass ratio inspirals (IMRIs; mass ratios $10^{-4} \le q < 10^{-2}$) from 2.3% to 23%. This difference remains when less favourable assumptions are combined, but with six times fewer detections. LISA could constrain this scenario, although few detections are expected. In our fiducial models, the probability of detecting at least one IMRI in four years is 41% with accretion and 5% without it. However, IMBHs merging with a pre-existing massive black hole also produce IMRIs. A high IMRI fraction alone would therefore not establish growth of a delivered seed by gas accretion. Other formation channels and model uncertainties must be considered.

</details>

### [Cosmic Distances from Neutrino Spectra](https://arxiv.org/abs/2612.00166)
*Gonzalo Herrera* · `astro-ph.CO` · arXiv:2612.00166v1 · relevance 0.18

- **In one sentence**: The paper proposes using the energy spectrum of high-energy neutrinos from accreting supermassive black hole coronae, via a luminosity-hardness relation calibrated on nearby sources, as a new distance indicator that could constrain the Hubble constant and neutrino opacity of the Universe.
- **In plain words**: Astronomers measure how far away things are mostly using light (photons), through rungs of standard objects such as type Ia supernovae. This paper proposes that very high-energy neutrinos, ghostly particles from around black holes, could serve as a similar yardstick through the shape of their energy spectrum. The authors argue that brighter sources look "harder" (more high-energy) and that this link could be calibrated on nearby galaxies with known distances.
- **Why it matters**: If the relation holds, it would give a distance method that does not rely on light, which could give an independent check on the Hubble constant, the rate at which the Universe expands, where current methods disagree. The text only says the two brightest Seyfert galaxies in IceCube data, NGC 1068 and NGC 4151, are consistent with the predicted relation, so the idea is at an early, unvalidated stage.
- **Background needed**: - Cosmic distance ladder: a chain of distance methods, each calibrated on the one before, used to measure how far galaxies are.
- Hubble constant: the present expansion rate of the Universe; measurements from different methods currently disagree.
- Neutrinos: nearly massless, weakly interacting particles; IceCube is a detector at the South Pole that records them.
- Accreting supermassive black hole: a black hole at a galaxy's centre pulling in matter; its hot surrounding "corona" is thought to produce neutrinos.
- Seyfert galaxy: a type of galaxy with a bright, active central black hole.
- Spectral index: a number describing how the brightness of a source falls off across energies; "harder" means more high-energy particles.
- Opacity to neutrinos: how much high-energy neutrinos are absorbed or scattered while travelling through the Universe.
- Type Ia supernova: an exploding white dwarf whose known peak brightness makes it a standard distance marker. · level: research-level

<details><summary>Original abstract</summary>

The cosmic distance ladder has so far been built almost entirely with photons. Here we show that high-energy neutrinos can measure cosmic distances with their own spectra. In the coronae of accreting supermassive black holes, the maximum proton energy sets both the neutrino luminosity and the spectral index seen by neutrino telescopes, so that brighter sources appear harder, much as brighter type Ia supernovae fade more slowly. The spectrum fixes where the proton cutoff lies but not how much power is injected below it, but in coronal models that normalization is expected to follow the black hole mass. Calibrated on nearby sources with redshift-independent distances, the relation would turn neutrino telescopes into a distance ladder able to measure the Hubble constant below 10% precision and to test the opacity of the Universe to high-energy neutrinos. The two currently brightest Seyfert galaxies in IceCube data, NGC 1068 and NGC 4151, are consistent with the predicted relation. Once established with a larger population of sources, this luminosity-hardness calibration would enable an independent, direct neutrino cosmology.

</details>

## Exoplanets and planetary science

### [The Rarity of Accreting Protoplanets in the Full VLT/MUSE H$\alpha$ Census](https://arxiv.org/abs/2612.00183)
*Zhuhai Li, Ruobing Dong, Jun Hashimoto et al.* · `astro-ph.EP` · arXiv:2612.00183v1 · relevance 0.13

- **In one sentence**: A VLT/MUSE H-alpha survey of 60 protoplanetary disks finds no new accreting planet in its most sensitive subsample, placing a 95% upper limit of 14% on the fraction of disks with such a planet between 40 and 100 au, and shows that fainter accretors remain poorly constrained.
- **In plain words**: Young stars are surrounded by disks of gas and dust, and planets that are still growing can glow faintly in a specific color of light (H-alpha) as they pull in material. This paper reports a search for such glowing baby planets across 60 disks using the MUSE instrument on the Very Large Telescope. The team recovered the known glowing planets, flagged one new candidate around HD 34282, and found that only the brightest kind of accreting planet could have been reliably ruled out in most disks.
- **Why it matters**: Direct detections of forming planets are rare, so knowing how common they are helps test theories of how giant planets form. The result is a statistical limit rather than a discovery, and it depends on assumed relations between H-alpha brightness and accretion rate, so its conclusions about fainter planets are tentative.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Accreting protoplanet: a young planet still gaining mass from the surrounding disk.
- H-alpha: a red wavelength of light emitted by hydrogen gas falling onto a forming planet; used as a tracer of accretion.
- VLT/MUSE: an integral-field spectrograph on the Very Large Telescope in Chile that records an image and spectrum at each pixel.
- Millimeter-continuum substructure: rings and gaps seen in dust emission at millimeter wavelengths, often hinting at unseen planets.
- Astronomical unit (au): the Earth-Sun distance; 40-100 au is roughly 40-100 times that distance.
- Upper limit / sensitivity: the faintest signal the survey could have detected; no detection below that level says little about planets fainter than it.
- Benchmarks PDS 70 b, PDS 70 c, WISPIT 2b: known accreting planets used to calibrate what the survey could detect. · level: research-level

<details><summary>Original abstract</summary>

Accreting protoplanets embedded in protoplanetary disks provide a direct view of ongoing planet formation. Yet confirmed examples remain rare, and their occurrence rate is poorly constrained. Here we present a systematic VLT/MUSE H$\alpha$ search for accreting protoplanets in 60 protoplanetary disks, the largest survey of this kind to date. Over 85% of the targets show resolved millimeter-continuum substructures. Using a uniform reduction and sensitivity-estimation framework, we recover all previously reported companions in the usable field of view, identify a new H$\alpha$ companion candidate around HD 34282, and derive $5\sigma$ H$\alpha$ line-luminosity limits for all targets. We use three known H$\alpha$-emitting protoplanets, PDS 70 b, PDS 70 c, and WISPIT 2b, as empirical benchmarks for interpreting these limits. Twenty observations are sensitive to planets no fainter in H$\alpha$ than WISPIT 2b throughout projected separations of 40-100 au. No such planet is detected in this sensitivity-selected subsample, yielding a one-sided 95% upper limit of 14% on the fraction of disks hosting at least one such planet. By contrast, only six and two observations reach the H$\alpha$ luminosities of PDS 70 b and c, respectively, throughout the same interval, leaving the occurrence of these fainter accreting planets poorly constrained. For a fiducial PDS 70 c-like planet, our H$\alpha$ limits also imply typical planet-to-star accretion-rate ratio upper limits of $\lesssim 0.01$, assuming negligible local extinction and the adopted H$\alpha$--accretion relations. These results provide a statistical benchmark for the occurrence and growth of H$\alpha$-bright giant planets, while highlighting the limited sensitivity to fainter accretors.

</details>

### [Study of D-region Ionospheric Response to Solar Ionization Using Electron Continuity-Based Modeling and Very Low Frequency Signal Propagation Analysis](https://arxiv.org/abs/2612.00893)
*Sayak Chakraborty* · `astro-ph.SR` · arXiv:2612.00893v1 · relevance 0.11

- **In one sentence**: A thesis that models electron density in Earth's lower ionosphere (the D-region) during solar flares and quiet periods using an electron continuity equation, and links the results to simulated very low frequency (VLF) radio signal amplitudes.
- **In plain words**: The paper studies the thin, electrically charged layer of Earth's upper atmosphere about 60 to 90 km up, which changes when the Sun flares. The author builds a physics-based computer model of how many free electrons this layer holds, and checks it against 455 solar flares, the solar cycle from 2008 to 2019, and radio signals received in India. The reported result is that the model reproduces observed signal changes in several flare events and in quiet-time daily and seasonal patterns.
- **Why it matters**: Radio signals that bounce off this layer are a practical way to monitor space weather and how the Sun affects the upper atmosphere, so a model that predicts them without tuning to observations could be useful. The text does not show how it relates to exoplanet research, which is the field tag given, so that connection is unclear from this text alone.
- **Background needed**: - Ionosphere: the charged region of the upper atmosphere, split into layers; the D-region is the lowest, roughly 60 to 90 km up.
- Solar flare: a sudden burst of X-rays and extreme ultraviolet light from the Sun that ionizes this layer, adding free electrons.
- Electron density: how many free electrons there are per unit volume; the main quantity modeled here.
- Electron continuity equation: a bookkeeping equation that balances how electrons are produced, lost and moved over time.
- Solar zenith angle: how high the Sun sits in the sky, which sets how much radiation reaches a given spot.
- VLF (very low frequency) radio: signals around 3 to 30 kHz that travel between the ground and the lower ionosphere; their amplitude changes when that layer changes.
- Solar cycle: the roughly 11-year rise and fall of solar activity; solar maximum is its peak.
- IRI model: an international reference model of the ionosphere, used here as a comparison.
- Gnevyshev gap: a known dip between two peaks in solar activity during a solar cycle maximum. · level: research-level

<details><summary>Original abstract</summary>

This thesis presents a comprehensive investigation of the Earth's lower ionosphere (D-region) using a physics-based numerical modeling framework. The Electron Continuity Equation (ECE) is solved to simulate electron density (Ne) variations during solar flares, primarily driven by solar X-ray radiation. The effects of solar zenith angle are incorporated to examine the spatio-temporal evolution of Ne across different latitudes and seasons. A key contribution is the characterization of the D-region electron density response time delay (dt), defined as the time lag between peak solar X-ray flux and the corresponding peak in Ne. Annual variations reveal the influence of solar zenith angle and slant radiation effects. Statistical analysis of 455 solar flares shows a weak and dispersed inverse relationship between dt and peak X-ray flux. Altitude-dependent analysis across 60-80 km reveals a non-monotonic variation in dt, with a transition near 74-75 km. The model is further extended to incorporate solar EUV radiation under quiet conditions during Solar Cycle 24 (2008-2019). The resulting electron density profiles exhibit a dual-peak structure during solar maximum, consistent with the Gnevyshev gap, and are validated against the IRI model. An integrated autonomous framework couples the ECE-based model with log-linear extraction of Wait's parameters and the LWPC propagation model to simulate sub-ionospheric VLF signal amplitudes without observational tuning. The simulations show strong agreement with observations for multiple solar flare events and propagation paths. Finally, the framework is applied to quiet-time multi-station VLF observations over India, reproducing diurnal, seasonal, and geographical variations. This work establishes a physics-based approach linking solar forcing, D-region dynamics, and VLF propagation.

</details>

## High-energy astrophysics

### [Cosmic Rays from High-z Massive Halos](https://arxiv.org/abs/2612.00621)
*Zhi-Qiu Huang, Yutaka Ohira* · `astro-ph.HE` · arXiv:2612.00621v1 · relevance 0.18

- **In one sentence**: A theoretical study of how accretion shocks in massive dark matter halos at redshift ~10 may accelerate cosmic-ray electrons and protons, and what the resulting X-ray emission and IGM heating could look like.
- **In plain words**: This paper asks whether the very first high-energy charged particles, called cosmic rays, could have affected the early universe about 13 billion years ago. The authors model gas falling into massive clumps of dark matter, where shock waves may speed particles up to high energies. They report that the accelerated electrons could produce detectable X-rays, that only the most energetic protons would escape into the surrounding gas, and that collective effects among these particles could heat that gas more efficiently than simple collisions.
- **Why it matters**: Early cosmic rays are proposed to heat and ionize the intergalactic medium and to seed large-scale magnetic fields, so their role bears on how the early universe evolved. The text does not establish how strong these effects are or whether the X-rays are observable with current instruments, so the practical significance remains uncertain.
- **Background needed**: - Cosmic rays: fast-moving charged particles (mostly protons, plus electrons) that are accelerated in space.
- Redshift (z ~ 10): a measure of how far back in time we look; light from z ~ 10 comes from roughly 500 million years after the Big Bang.
- Dark matter halos: invisible mass clumps that gravity pulls ordinary gas into; their infall creates shock waves.
- Accretion shock: a boundary where infalling gas slams into the halo's hot interior and gets heated.
- Intergalactic medium (IGM): the diffuse gas filling space between galaxies.
- Inverse Compton scattering: a process where fast electrons give energy to low-energy photons, here cosmic microwave background photons, boosting them to X-ray energies.
- Collective processes: effects from many particles acting together (e.g., plasma waves), as opposed to one-on-one collisions. · level: research-level

<details><summary>Original abstract</summary>

The impacts of cosmic rays (CRs) on cosmological evolution at the early universe are still an open question. These first-generation CRs are proposed to heat up and ionize intergalactic medium (IGM) and generate magnetic fields in large scales. In this work, we investigate CR acceleration by accretion shocks in massive dark matter halos at the redshift of $\sim 10$, where the cooling of shocked thermal gas can be ignored. The maximum accelerated energies of both electrons and protons are discussed. A potential detectable X-ray emission is expected, which is produced by inverse-Compton scattering between CR electrons and cosmic microwave background photons. These X ray could heat the IGM. Only CR protons with energy close to the maximum energy could escape into the IGM, whose cooling timescales due to collision with thermal particles are longer than the age of the universe at high redshift. Although two body scattering with these CRs can hardly heat up IGM, collective processes of CRs in IGM could efficiently heat IGM.

</details>

### [Starclashes: X-Ray Bursts from Relativistic Stellar Collisions near Massive Black Holes](https://arxiv.org/abs/2611.40309)
*Huan Yang, Mengqi Yang, Houyi Sun et al.* · `astro-ph.HE` · arXiv:2611.40309v1 · relevance 0.17

- **In one sentence**: Proposes that stars orbiting close to supermassive black holes collide with surrounding stars at relativistic speeds, producing shock-heated fireballs whose X-ray, optical and radio signatures are predicted via Fokker-Planck cluster models and 3D radiation hydrodynamics simulations.
- **In plain words**: The paper looks at a possible explanation for flashes of X-rays from galaxy centres around giant black holes. The idea is that a star orbiting very close to the black hole is hit by other stars at high speed, and the impact heats gas into a bright fireball. The authors estimate how often such collisions might happen and simulate the X-ray bursts they would produce.
- **Why it matters**: If correct, these collisions could give a new way to detect and count stars packed around supermassive black holes, and could link to quasi-periodic eruptions, a puzzling class of repeating X-ray outbursts. The text gives predictions (bursts lasting hours, possible optical and radio counterparts) but no observations, so this remains a theoretical proposal to be tested.
- **Background needed**: - Supermassive black hole: a black hole millions to billions of times the Sun's mass, found in most galaxy centres.
- Quasi-periodic eruptions (QPEs): repeating X-ray bursts from galaxy nuclei, thought to involve a star interacting with a disk of gas around a black hole.
- Gravitational radius: a unit of distance set by the black hole's mass; hundreds of them is a very close orbit.
- Nuclear star cluster: a dense group of stars surrounding a galaxy's central black hole.
- Fokker-Planck model: a statistical method for how stars' orbits and velocities evolve over time in a dense cluster.
- Radiation hydrodynamics: computer simulation of gas flow together with the light it emits.
- Tidal disruption: a star torn apart by a black hole's gravity. · level: research-level

<details><summary>Original abstract</summary>

The star-disk collision interpretation of quasi-periodic eruptions suggests that some supermassive black holes host stellar companions at orbital separations of order hundreds of gravitational radii. Using time-dependent Fokker-Planck models of nuclear star clusters, we estimate that these companions undergo collisions with surrounding stars at rates of $O(10^{-5}-10^{-4})\,\mathrm{yr}^{-1}$ per companion for black hole masses of $10^6-10^8 M_\odot$. With relative velocities of order $0.1c$, such starclashes generate energetic, shock-heated fireballs. Our three-dimensional radiation hydrodynamics simulations predict luminous X-ray bursts lasting one to several hours. Reprocessing of the fireball radiation by nearby gas clouds and interaction of the ejecta with the gaseous medium may produce optical and radio counterparts, respectively. Subsequent tidal disruption and accretion of the collision debris may power additional emission. These transients may provide an independent probe of stellar populations in the immediate vicinity of supermassive black holes.

</details>

## Stars and the Sun

### [Large-sample Statistics of Flares in Eclipsing Binaries Based on TESS and Gaia Data](https://arxiv.org/abs/2612.01822)
*Yu-Fei Chen, Sheng-Bang Qian, Li-Ying Zhu et al.* · `astro-ph.SR` · arXiv:2612.01822v1 · relevance 0.08

- **In one sentence**: A statistical survey of flares in 3420 TESS eclipsing binaries, using Gaia DR3 component parameters, reporting flare rates by spectral type, a flare frequency slope of about 1.68, and differences between binary and single-star flares.
- **In plain words**: Stars sometimes suddenly brighten for a short time, which is called a flare. This paper looks for these flares across a large set of pairs of stars that pass in front of each other (eclipsing binaries), using data from NASA's TESS satellite. The authors built an automatic method to find flares and estimate their energy, then compared the flares with the properties of each star.
- **Why it matters**: Most earlier flare studies focused on single stars, especially very energetic "superflares," so a large sample is a useful complement. The findings may bear on how stellar magnetism evolves and on whether flaring stars are hospitable to planets, but the text does not establish these links firmly.
- **Background needed**: - Stellar flare: a sudden, short-lived burst of brightness on a star's surface, linked to magnetic activity.
- Eclipsing binary: two stars orbiting each other so that one periodically blocks the other's light, producing regular dips in brightness.
- TESS: a NASA space telescope that measures starlight brightness over time (a "light curve").
- Gaia DR3: a catalogue of precise stellar positions, brightnesses and other properties, used here to determine each star's type.
- Spectral types A to M: a classification of stars by surface temperature, from hotter (A) to cooler, dimmer red dwarfs (M).
- Flare frequency distribution dN/dE: how many flares occur at each energy level; a steeper slope means small flares are much more common than large ones.
- Superflare: an unusually energetic flare, far larger than typical solar flares. · level: research-level

<details><summary>Original abstract</summary>

Stellar flares are one of the most prominent phenomena on the surface of stars, and they can have a profound impact on the space environment, constrain the stellar magnetic evolution theory, and support livable exoplanet surveys. Limited by observations, previous research was aimed at individual flaring stars, especially those with superflares. Here we searched for flares in a large-scale eclipsing-binary catalog to check their overall behavior. We constructed a new method to automatically recognize flares, extract the flare signal from a light-curve base on the adjacent flux-difference array, and calculate flare energy in terms of the synthetic luminosity of binaries. Utilizing this method, we analyzed 3420 Transiting Exoplanet Survey Satellite (TESS) eclipsing binaries, 1330 of which return 9090 flare signals. Based on the result, we provide statistics that show relations between flare behavior and individual component parameters that are obtained from Gaia DR3. The main conclusions include: (1) the flare rate among different spectral types of stars increases from A to M types, and over 60% of M-type stars in binaries have flares; (2) the frequency of flares $dN/dE \sim 1.68 \pm 0.05$, and this is similar to the most active G-type dwarfs; (3) flares on binaries emit more energy and last longer than those on single stars; (4) the peak ratio of flares is constrained partly by tidal potential, which may lead to multiple nanoflares causing an extended cooling timescale.

</details>

### [The Deep Euclid Bulge Survey: 150 million stars, the IMF across the bulge, and the discovery of wide binaries](https://arxiv.org/abs/2612.00156)
*Cheyanne Shariat, Daniel R. Weisz, Kareem El-Badry et al.* · `astro-ph.GA` · arXiv:2612.00156v1 · relevance 0.06

- **In one sentence**: Using deep Euclid imaging of the Galactic Bulge combined with 2004–2005 HST images, this paper presents a ~150-million-star catalog, measures a nearly uniform stellar initial mass function and a reduced wide-binary fraction, and attributes the deficit to flyby disruption.
- **In plain words**: This paper maps about 150 million stars in the central region of our Milky Way, the dense central bulge, using images from the Euclid space telescope. The authors used careful software and artificial test stars to measure how many faint stars they miss, and they tracked how some stars move over 20 years. They report that the mix of star sizes looks nearly the same across the inner bulge, and that pairs of stars orbiting each other at very wide separations are less common there than near the Sun.
- **Why it matters**: The catalog is meant as a reference for NASA's future Roman telescope, which will monitor these same stars, so it sets up that mission's bulge observations. The finding that wide binaries are rarer in the dense bulge, which the authors attribute to close passes by other stars, is a testable link between star density and how star systems survive; the authors' interpretation is theirs and rests on the modelling described in the text.
- **Background needed**: - Galactic Bulge: the dense, central spherical region of the Milky Way, full of old stars and heavy dust.
- Euclid: a European space telescope whose wide-field imager is used here.
- HST (Hubble Space Telescope) images from 2004–2005, used with Euclid to measure motion over about 20 years.
- Photometry: measuring star brightness; crowded-field photometry handles images where stars overlap.
- Completeness: the fraction of stars of a given brightness that a survey actually detects; artificial star tests estimate this.
- Initial mass function (IMF): the relative number of stars born at each mass; the slope describes how steeply numbers fall with mass.
- Wide binary: two stars gravitationally bound but far apart (here ~1,000–5,000 astronomical units, where one AU is the Earth–Sun distance).
- Stellar flyby: a close pass of another star that can break weakly bound pairs apart.
- Roman telescope: NASA's upcoming wide-field infrared observatory. · level: research-level

<details><summary>Original abstract</summary>

We present a deep photometric and astrometric catalog of the Galactic Bulge with Euclid, containing about 150 million stars over 5.1 deg$^2$ at 0.1 arcsec resolution. By performing crowded-field photometry of all 16 exposures with DOLPHOT, we resolve about three times more stars and reach 2--3 mag deeper than the public Q2 catalog. Using artificial star tests, we quantify the survey sensitivity, finding 50% completeness at $I_E\approx24$ (AB) in crowded fields and $I_E\approx26.5$ in the sparsest (dustiest) regions. We calibrate stellar positions to the Gaia DR3 reference frame, reaching a precision of 0.7 mas at $I_E<20$ and 2.8 mas at $I_E\approx24.3$. After correcting for extinction and incompleteness, the density of G/K stars falls from about 6,500 arcmin$^{-2}$ at 200 pc from the Galactic Center to about 2,700 arcmin$^{-2}$ at 400 pc. Scaling these densities, we predict that the five Roman bulge fields contain 120--260 million stars brighter than F146 = 23--25. The completeness-corrected catalog indicates a nearly uniform initial mass function across the inner bulge. The IMF slope ranges from $\alpha=-2.31$ to $-2.50$ over 0.66--0.84 $M_\odot$, with a mean of $-2.39\pm0.05$. Combining Euclid with HST images from 2004--2005, we measure 20-year proper motions in two small regions with a precision of $\sim0.1$ mas yr$^{-1}$. Both regions show an excess of comoving pairs at 1,000--4,100 au, revealing a population of wide binaries in the bulge. We infer an intrinsic wide binary fraction of about 2% at 1,000--5,000 au, roughly one-third that of the solar neighborhood. This deficit is well explained by disruption from stellar flybys in the dense bulge over about 10 Gyr. The catalog has roughly the resolution and depth of the Roman Galactic Bulge Time Domain Survey and provides an early astrometric epoch, optical reference and short-baseline light curves for stars Roman will monitor.

</details>

## Chemical physics

### [Real-Time TDDFT with the Skala Neural-Network Functional: Excitation Energies and Current-Density Correction](https://arxiv.org/abs/2612.02286)
*Pulkit Joshi, Marek Sierka* · `physics.chem-ph` · arXiv:2612.02286v1 · relevance 0.15

- **In one sentence**: The paper implements the Skala neural-network exchange-correlation functional in TURBOMOLE via GauXC and tests it in real-time TDDFT with a current-corrected kinetic energy density, benchmarking vertical excitation energies on QUEST valence, charge-transfer and Rydberg states.
- **In plain words**: This paper tests a machine-learned formula used in computer simulations of molecules, called Skala, for predicting the energies at which molecules absorb light. The authors built it into a chemistry software package and compared its errors against several established formulas on a standard set of molecular test cases. They also checked a correction that accounts for electric current flowing in the electron cloud, which lowered all 50 energies examined but changed the average errors by only 0.02 eV or less.
- **Why it matters**: It gives a measured, benchmark-based look at whether a neural-network functional trained only on ground-state data can predict light absorption competitively, with clear weak spots (charge-transfer and Rydberg states). It is mainly of interest to computational chemists choosing methods; the text does not show broader impact beyond that.
- **Background needed**: - Density functional theory (DFT): a common way to compute molecular electron behaviour from the electron density, with an approximate "exchange-correlation" term that carries most of the difficulty.
- Time-dependent DFT (TDDFT): extends DFT to excited states, i.e. the energies at which molecules absorb light, which set colours and spectra.
- Real-time TDDFT: simulates how the electron cloud evolves in time under a light pulse, rather than solving for excitations directly.
- Neural-network functional: an exchange-correlation formula whose parameters were fitted by machine learning rather than derived by hand.
- Meta-GGA: a rung of functionals using the kinetic energy density; the current correction modifies this quantity.
- Benchmarks: QUEST is a standard database of excitation energies; mean absolute error (MAE) is the average size of the miss, in electronvolts (eV).
- Charge-transfer and Rydberg states: excitations where electrons move a long distance between parts of a molecule, or into large, diffuse orbitals; these are known to be hard for many functionals. · level: research-level

<details><summary>Original abstract</summary>

We report the implementation of the neural-network exchange-correlation functional Skala in TURBOMOLE through GauXC and its use in real-time time-dependent density functional theory with the current-corrected kinetic energy density. Although Skala contains no exact exchange and was trained without molecular excitation energies, it gives a mean absolute error of 0.21 eV for 34 bright valence states selected from the QUEST database, compared with 0.26 eV for CAM-B3LYP and 0.39 eV for the meta-generalized gradient approximations TPSS and r$^2$SCAN, and for the 26 $\pi\to\pi^*$ states among them it has the smallest mean absolute error of the nine functionals tested. It is less accurate than PBE0 and CAM-B3LYP for the compounds of the QUEST charge-transfer set, where its error increases with the charge-transfer character assigned in QUEST, and for Rydberg states in the def2-TZVPD basis set; over all 49 valence states its mean absolute error of 0.24 eV is close to the 0.23 eV of CAM-B3LYP. The current correction lowers all 50 valence excitation energies examined, by 0.022 eV on average for $\pi\to\pi^*$ states and by up to 0.306 eV for $n\to\pi^*$ and $\sigma\to\pi^*$ states of small molecules, in agreement with a first-order estimate, and changes the mean absolute errors by 0.02 eV or less.

</details>

### [Exact virial relation linking kinetic correlation and total energy for approximate density functionals](https://arxiv.org/abs/2612.02427)
*Raina Y. Xu, Viktor N. Staroverov* · `physics.chem-ph` · arXiv:2612.02427v1 · relevance 0.15

- **In one sentence**: The paper shows that the total energy from common density-functional approximations satisfies the virial relation T_s + T_c = -E (for atoms and stationary molecular geometries in the complete-basis-set limit), with T_c defined via uniform coordinate scaling of the correlation functional, and it extends the relation to nonstationary geometries with a nuclear-force term.
- **In plain words**: Computer models of electrons in atoms and molecules are often built from approximate formulas, and this paper checks one exact physical rule that those formulas should follow. The authors report that the energies from common approximations obey the rule as if the formulas were exact, for atoms and molecules at rest in their stable shapes. The result also means a hard-to-compute piece of the energy, the kinetic correlation energy, can be recovered from quantities that are easier to get.
- **Why it matters**: Density-functional theory is the workhorse method for computing molecular energies, so a relation that approximate versions satisfy exactly could help in checking and deriving them. The text does not show how widely the result will be used in practice, so its practical impact is uncertain.
- **Background needed**: - Density-functional theory (DFT): a method that computes a molecule's energy from its electron density rather than from every electron's wavefunction.
- Density functional: a formula that maps a density to an energy; "approximate" functionals are practical but not exact.
- Virial relation: an exact link between kinetic (motion) energy and potential (interaction) energy, familiar from classical mechanics and used here for electrons.
- Kinetic correlation energy (T_c): the part of the electrons' motion energy that comes from their mutual avoidance, not captured by the simplest noninteracting picture.
- Uniform coordinate scaling: imagining all electron positions stretched or squeezed by the same factor, used to define T_c.
- Complete-basis-set limit: the idealized case where the mathematical building blocks used in calculations are made arbitrarily flexible.
- Nuclear gradient: how the energy changes when atomic nuclei are moved; it is zero at stable geometries, which is why the extra force term matters only away from them. · level: research-level

<details><summary>Original abstract</summary>

We show that the self-consistent total energy $E$ obtained with common density-functional approximations obeys the virial relation $T_{\rm s}+T_{\rm c}=-E$ for atoms and stationary molecular geometries in the complete-basis-set limit, as though the functional were exact. Here, $T_{\rm s}$ is the noninteracting kinetic energy and $T_{\rm c}$ is the kinetic correlation energy defined by the uniform-coordinate-scaling response of the correlation functional. Although approximate correlation functionals are generally nonhomogeneous under this scaling, the coordinate-scaling expression for $T_{\rm c}$ provides precisely the kinetic$\unicode{x2013}$potential weighting required for the virial relation to hold. For nonstationary molecular geometries, the relation includes an additional nuclear-force term. It follows that, with sufficiently flexible basis sets, $T_{\rm c}$ can be evaluated for approximate density functionals directly from $E$, $T_{\rm s}$, and nuclear gradients when necessary.

</details>

## Materials science

### [Guided wave spectral monitoring for defect detection in moving wires](https://arxiv.org/abs/2612.01441)
*Georg Watzl, Wolfgang Haderer, Klarissa Meirer et al.* · `physics.class-ph` · arXiv:2612.01441v1 · relevance 0.14

- **In one sentence**: A laser-ultrasound study showing that the motion of an aluminum wire can act as a scan, so that a local 2D Fourier transform of guided-wave space-time data reveals defect-scattering branches in the spectrum that improve weak-signal visibility.
- **In plain words**: Wires are often drawn through several stages in factories, and hidden flaws inside them can cause breaks that stop production. This paper describes a way to spot such flaws while the wire is still moving, by sending sound waves along it and watching how the waves change as a flaw passes by. The authors report that analysing the recorded signals in a local frequency-style breakdown made the faint echoes from defects easier to see than in the raw recording, using laser-generated ultrasound on aluminum wires with artificial defects.
- **Why it matters**: In-line inspection of moving wire could catch defects before they cause breakage, which matters for manufacturing quality and downtime. The text says the approach may also help locate and classify defects and is not tied to laser ultrasound, but these extensions are stated as possibilities, not shown in the paper.
- **Background needed**: - Guided waves: ultrasound (sound above human hearing) that travels along a thin structure such as a wire, confined by its boundaries, in several possible "modes" with different speeds.
- Wavenumber: how many wave cycles fit per unit length; the spatial counterpart of frequency.
- Space-time data: a recording of signal amplitude across both position and time.
- Two-dimensional Fourier transform: a mathematical breakdown of such a recording into its component wave patterns, here applied to a short local window that moves with the data.
- Laser ultrasound: generating and detecting sound waves with pulsed lasers, without touching the wire.
- Scattering: the reflection or redirection of a wave when it meets a defect. · level: research-level

<details><summary>Original abstract</summary>

Wire manufacturing commonly relies on multi-stage drawing, during which embedded defects may cause wire breakage and production interruptions. This motivates non-destructive inspection methods capable of detecting defects in moving wires between drawing stages. We present an ultrasonic guided-wave monitoring approach that exploits the inherent motion of the wire as a scanning mechanism. As a defect moves relative to fixed excitation and detection positions, the changing propagation paths of incident and scattered waves produce characteristic position-dependent structures in the measured space-time data. A local two-dimensional Fourier transform yields a spatiotemporal spectrum whose scattering-related branches correspond to sums or differences of the incident and scattered modal wavenumbers, depending on the relative defect position. Laser-ultrasonic measurements on aluminum wires containing artificial defects demonstrate the formation and position-dependent evolution of these spectral signatures. The results show that local spectral analysis can improve the visibility of weak defect-scattered signals compared with the original space-time representation. The finite spatial analysis window enables continuously updated spectral evaluation, providing a basis for future in-line monitoring applications. Beyond defect detection, the resulting spectral signatures may also provide information for defect localization and classification. The underlying monitoring principle is not restricted to laser ultrasound.

</details>

### [Influence of the reduction temperature of TiO2rGO nanotubes on the structural defects studied by Raman spectroscopy](https://arxiv.org/abs/2612.01579)
*T. S. Pinheiro, W. Rondan, M. F. Malateaux et al.* · `cond-mat.mes-hall` · arXiv:2612.01579v1 · relevance 0.11

- **In one sentence**: Study of how heat-treatment temperature affects defects in TiO2 nanotubes coated with reduced graphene oxide, tracked mainly with Raman spectroscopy, identifying 420 °C as the best-performing temperature in this work.
- **In plain words**: Titanium dioxide is a material that can use ultraviolet light to break down pollutants, but it only responds to UV. The authors coated tiny titanium dioxide tubes with graphene oxide, a carbon sheet material, and heated them to different temperatures to see how the carbon changed. They report that 420 °C gave the fewest defects, based on Raman light-scattering measurements.
- **Why it matters**: Making a catalyst that works under more of the light spectrum is a longstanding goal in environmental materials research, so the question is relevant. The text reports only one temperature-dependence study with Raman measurements, and it does not show pollutant-degradation or CO2-storage results, so those applications remain untested here.
- **Background needed**: - Photocatalyst: a material that speeds up chemical reactions, such as breaking down pollutants, when light hits it.
- Band gap: the energy needed for a material to absorb light and start that reaction; TiO2's value (3.2 eV) means it mainly needs UV light.
- Graphene oxide (GO): a sheet of carbon atoms with oxygen-containing groups; heating partly removes these groups, giving "reduced" graphene oxide (rGO).
- Nanotubes: hollow structures about a billionth of a meter across.
- Dip-coating: dipping an object into a liquid and pulling it out to leave a thin film.
- Raman spectroscopy: shining laser light on a material and reading the shifted scattered light to identify its chemical structure and defects. Key readouts include the D and G bands and the ratio ID/IG, where a lower value usually means fewer defects.
- Thermogravimetric analysis (TGA): measuring weight change as a sample is heated. · level: intermediate

<details><summary>Original abstract</summary>

Titanium oxide (TiO2) is an excellent photocatalyst, under ultraviolet light irradiation, for the degradation of various organic pollutants. However, TiO2 is limited by its high band gap value (3.2 eV). To overcome this limitation, graphene oxide (GO) and its derivatives, with their high specific surface area and excellent light absorption properties, can enhance the efficiency of the photocatalytic properties of TiO2 nanotubes. In this study, a material with potential use in photocatalysis was prepared by thermally incorporating GO into titanium oxide nanotubes (TiO2NTs) using dip-coating deposition. The samples were characterized by Raman spectroscopy, field emission gun scanning electron microscopy (FEG-SEM), Fourier transform infrared spectroscopy (FTIR), Thermogravimetric analysis/differential scanning calorimetry/differential thermogravimetry and UV Vis spectroscopy. These techniques allowed for the observation of the effect of thermal treatment on the nanocomposite. It was determined that the optimum temperature for the thermal treatment of the TiO2NTs/GO nanocomposite is 420 {\deg}C, evidenced by the analyzed Raman parameters (G-band, FWHM, ID/IG, distance between defects - LD and G-band position), which are consistent with a material that has few defects (increased LD). Furthermore, the characterizations demonstrated the satisfactory formation of a reduction of functional groups for the formation of uniform TiO2/rGO nanotubes, decrease in the edge defects of GO, tuning of the diameter TiO2 and confirming the efficiency of the synthesis process of these nanostructures. Finally, the results are promising for potential applications in devices for photocatalysis and CO2 storage.

</details>

## Soft matter and polymers

### [Topological Origins of the Entanglement Length in Linear Polymers](https://arxiv.org/abs/2612.00051)
*Kasturi Barkataki, Yunqi Li, Benjamin Aspinall et al.* · `cond-mat.soft` · arXiv:2612.00051v1 · relevance 0.14

- **In one sentence**: Molecular dynamics simulations of coarse-grained linear polymer melts use knot and linking invariants (Jones polynomial, second Vassiliev measure, Gauss linking integral, Milnor triple-linking) to quantify single-chain, pairwise and triple-chain topological entanglement and relate it to the entanglement length.
- **In plain words**: Long plastic-like molecules in a melt get tangled with each other, and this tangling controls how the material flows. The authors used computer simulations of simplified polymer chains and mathematical tools from knot theory to measure how tangled the chains are at several levels. They report a change in behaviour near a chain length of about 90 units, which they link to the entanglement length.
- **Why it matters**: Entanglement is a central but poorly quantified reason polymer melts behave the way they do, so a measurable topological link to the entanglement length could help connect molecular structure to flow properties. The text does not show how far the approach generalises beyond these simulated coarse-grained chains, so its wider significance remains to be tested.
- **Background needed**: - Entanglement length: a characteristic number of chain units between effective entanglement points; it sets how polymer melts flow (rheology).
- Coarse-grained simulation: a simplified model where groups of atoms are represented as single beads, run on a computer to mimic a melt.
- Topology: properties that survive stretching or bending without cutting, such as whether a loop is knotted.
- Knot invariants (Jones polynomial): mathematical fingerprints used to detect and classify knots; a trefoil is the simplest non-trivial knot.
- Linking numbers (Gauss linking integral, Milnor triple linking): measures of how two or three closed curves wrap around one another. The paper applies these to open linear chains, which is a non-standard step.
- Molecular weight: the chain length; longer chains are more entangled. · level: research-level

<details><summary>Original abstract</summary>

Polymer entanglement plays a central role in determining the dynamics and rheology of materials. Its microscopic origins however remain challenging to understand, partially due to the lack of meaningful quantitative approaches to account for the interplay of local topological constraints and the global polymer chain conformational complexity. Using molecular dynamics simulations of coarse-grained linear polymers in a melt, we develop a quantitative topological framework for measuring the single chain, pairwise and triple-chain entanglement and its relation to the entanglement length, a key parameter in describing polymer rheology. Our method is based on the Jones polynomial, the second Vassiliev measure, the Gauss linking integral, and the Milnor triple-linking measure, all of which are evaluated directly on linear polymers. We show that topological complexity at all levels grows systematically with molecular weight with a distinct hierarchy showcasing single and triple linking as more relevant to polymer entanglement effects. In particular, we find a topological transition at $N_e \approx 90$ (the entanglement length) which signals the appearance of highly complex chain conformations analogous to classical knots and the emergence of a rare special type of triple linking. We find that knotting becomes tighter with molecular weight, with trefoil knots occupying a progressively smaller fraction of the polymer contour while retaining an approximately constant knot length, equal to $N_e$. These results suggest that the emergence of the entangled regime in linear polymers is accompanied by topological organization across multiple levels, extending beyond pairwise interaction (contacts) of chains alone.

</details>

### [Charged Colloidal Crystals as a Third Soft-Matter Brazovskii Platform](https://arxiv.org/abs/2612.00441)
*Hao Wu* · `cond-mat.soft` · arXiv:2612.00441v1 · relevance 0.11

- **In one sentence**: A theoretical derivation, using a Gaussian shell-softening kernel built from screened electrostatics and nonlocal lattice rigidity with the dilation field as order parameter, argues that charged colloidal crystals can host Brazovskii-type fluctuation-induced first-order transitions and makes quantitative predictions for structure-factor width, onset period, and decay wave vectors.
- **In plain words**: The paper asks whether a crystal made of charged colloidal particles (tiny charged particles suspended in liquid) can undergo a particular kind of structural change, where random fluctuations rather than a single strong force drive the transition. The authors build a mathematical model in which electrostatic screening softens a band of wavelengths and the lattice's stiffness resists it, and they work out where the instability starts. They report that the model gives a specific onset length scale, a peak width that narrows in a stated way, and a numerical exponent of about 0.502 from a fit over a finite range.
- **Why it matters**: If the model holds, colloidal crystals with tunable charge and salt could serve as an experimental testbed for fluctuation-driven transitions already studied in liquid crystals and block copolymers. The text is a theory-only derivation with no experimental comparison shown, so its relevance to real systems remains unverified.
- **Background needed**: - Colloid: microscopic particles dispersed in a liquid; charged colloids repel each other and are screened by dissolved ions.
- Debye screening length: the distance over which ions shield electric charge in a salty liquid; it sets how far electrostatic effects reach.
- Brazovskii mechanism: a theory in which thermal fluctuations at a preferred wavelength, rather than a uniform mode, make a transition abrupt (first-order) instead of gradual.
- Order parameter: a single quantity that measures how ordered a system is; here the scalar dilation (local volume change of the lattice, the divergence of the displacement field).
- Structure factor: a measure of which spatial wavelengths are present in a material, often probed by scattering experiments.
- Spinodal: the boundary where a state becomes unstable and begins to change spontaneously.
- Fisher–Widom line: a boundary in the phase behavior of fluids where correlations change from monotonic to oscillatory decay.
- Finite-range central-force lattice: a crystal model in which each particle interacts only with neighbors within a set distance through pairwise springlike forces. · level: research-level

<details><summary>Original abstract</summary>

The Brazovskii mechanism describes fluctuation-induced first-order transitions associated with soft modes on a finite-wave-vector shell. Here we derive a Gaussian shell-softening kernel for charged colloidal crystals from screened electrostatic softening and nonlocal elastic rigidity, using the scalar dilation field $\theta=\nabla\cdot\mathbf u$ as the order parameter. A finite-range central-force lattice supplies the positive strain-gradient term, and Gaussian integration of the electrostatic field supplies the screened softening term. The kernel reaches its Gaussian spinodal at $\xi_c=(1+\sqrt{\gamma})^2$ and yields the onset period $L\approx2\pi\sqrt{\ell\lambda_D}$. The structure-factor width scales as $(\xi_c-\xi)^{1/2}$; a full-kernel numerical fit over a finite interval gives exponent $0.502$. The same kernel predicts a Fisher--Widom boundary and explicit oscillation and decay wave vectors. Peak position, peak width, and real-space decay are therefore related experimental probes of one microscopic action. Since particle charge, ionic strength, and lattice interactions provide distinct controls, these results establish charged colloidal crystals as a third soft-matter Brazovskii platform alongside liquid crystals and block copolymers.

</details>

## AI for chemistry and materials

### [Equivariant Neural Network-Augmented Polarizable Force Fields for Solvent Simulations: Water as an Example](https://arxiv.org/abs/2612.00567)
*Anoop Ajaya Kumar Nair, Moritz Sallermann, Magnus Andreas Hilduberg Christiansen et al.* · `physics.chem-ph` · arXiv:2612.00567v1 · relevance 0.31

- **In one sentence**: SCME-MACE couples a physics-based polarizable multipole water model (SCME) with an equivariant message-passing neural network (MACE), trained by difference learning from the mace-mp-0 foundation model to correct only the short-range residual, and validates it against DFT for water clusters, liquid water and ice.
- **In plain words**: Simulating water accurately requires handling both long-range electric effects, where each molecule's charge distribution responds to all its neighbours, and short-range quantum effects such as hydrogen bonds. This paper pairs a traditional physics-based water model that handles the long-range part with a machine-learned model that fixes only the short-range errors. The combined model was checked against quantum-chemistry reference calculations for small water clusters, liquid water and ice.
- **Why it matters**: Standard machine-learned potentials cut off interactions at a finite distance, so they miss long-range electrostatics; this hybrid recovers the correct long-range decay and reproduces infrared spectra, which suggests a route to more reliable solvent simulations. The text does not show how it performs on systems beyond water, so its wider usefulness is untested here.
- **Background needed**: - Molecular force field: a set of equations giving the energy of a molecular arrangement, used to run simulations.
- Polarizable force field: one where charge distributions shift in response to their surroundings, rather than being fixed.
- Multipole expansion: describing a molecule's charge distribution by terms (charge, dipole, quadrupole, and higher) instead of individual point charges.
- Machine-learned interatomic potential: a neural network trained on quantum calculations to predict atomic energies and forces quickly.
- Cutoff radius: the distance beyond which a model ignores interactions between atoms.
- Equivariance: the model's predictions rotate consistently with the molecule, so physical symmetry is respected.
- Foundation model / difference learning: a model pre-trained on broad data, then adjusted to correct a specific residual error.
- DFT (density-functional theory): a standard quantum-mechanical method used here as the reference.
- Hydrogen bonding: a moderately strong attraction between a hydrogen atom and a nearby oxygen or nitrogen, central to water's behaviour. · level: research-level
- Matched keywords: molecular, force field

<details><summary>Original abstract</summary>

Accurate molecular simulations of water require a faithful description of both the long-range, self-consistent electrostatic polarization response and the short-range quantum-mechanical interactions that govern hydrogen bonding. Physically motivated polarizable force fields capture the former with well-defined, transferable parameters, while machine-learned interatomic potentials excel at the latter but, due to their finite atomic cutoffs, cannot represent long-range and many-body electrostatic effects without additional architecture-specific machinery. Here we present SCME-MACE, a hybrid potential that combines the Single-Center Multipole Expansion (SCME), a polarizable force field built on geometry-dependent multipole moments up to the hexadecapole and self-consistently induced dipole and quadrupole moments, with an equivariant graph neural network based on the Message Passing Atomic Cluster Expansion (MACE) architecture. The neural network component is trained, via a difference-learning approach starting from the mace-mp-0 foundation model, to correct only the residual short-range interactions not captured by SCME, avoiding double counting of long-range electrostatics. We validate SCME-MACE against density-functional-theory reference data for water dimers, trimers, and clusters up to hexamers, as well as for liquid water and ice. The hybrid model reproduces reference interaction energies with sub-meV-per-atom accuracy, correctly recovers the long-range asymptotic decay of the interaction energy beyond the neural network's cutoff radius, where standard MACE fails, captures the induction-driven anisotropy of cluster polarizabilities, and reproduces infrared vibrational spectra, demonstrating a transferable and interpretable route to combining physical and data-driven potentials.

</details>

### [Dual-Loop Active Learning for Low-Data De Novo Molecular Generation under CNS and Docking Constraints](https://arxiv.org/abs/2612.01907)
*Shahzeb Khan, Chiara Pallara, Barbara Monti et al.* · `q-bio.BM` · arXiv:2612.01907v1 · relevance 0.25

- **In one sentence**: A nested active-learning loop adapts a pretrained chemical language model with 138 SIK3-related seed molecules, using drug-likeness/BBB filters in an inner loop and Glide docking in an outer loop to write selected molecules back into training data.
- **In plain words**: The paper looks at how to design new drug-like molecules aimed at brain-related targets when only a small amount of target data exists. The authors ran a computer loop in which an AI model proposes molecules, cheap rule-based filters screen them for drug-likeness, synthesis ease, novelty and brain-barrier properties, and a docking simulation (a computer estimate of how well a molecule fits a protein) picks the best ones to feed back into training. Over six rounds, the share passing filters and the share scoring as docking hits rose modestly, and a control that did not update its training data did not show the same gain.
- **Why it matters**: It is a low-data strategy for a hard problem, relevant to drug discovery where experimental data is expensive. The results are purely computational, and the text itself says experimental validation is still required, so the practical value is not yet established.
- **Background needed**: - Chemical language model: an AI model trained on molecule text notations (such as SMILES strings) that can generate new molecules.
- Active learning: a loop where the model's own selected outputs are checked and added back to its training data.
- Docking: a computer simulation estimating how tightly a molecule binds a protein target; Glide is one such software tool.
- CNS (central nervous system) targets and BBB (blood-brain barrier) penetration: brain-related drug targets and the need for molecules to cross into the brain.
- SA (synthetic accessibility): an estimate of how easy a molecule is to make in a lab.
- Drug-likeness and novelty filters: rule-based screens for properties typical of oral drugs and for molecules not already known.
- Chemformer with beam search: an alternative model setup that decodes outputs by keeping a few top candidates at each step. · level: research-level
- Matched keywords: molecular, drug discovery

<details><summary>Original abstract</summary>

In drug discovery, designing new molecules for CNS targets is challenging when target-specific data is scarce and desirable properties cannot be reduced to a single reward. We study whether a pretrained chemical language model can be adapted under a constrained regime using nested active learning (AL). Starting with $138$ Salt-Inducible Kinase~3 (SIK3) related molecules, the inner loop filters new chemical entities (NCEs) for drug-likeness, synthetic accessibility (SA), novelty, and BBB-relevant descriptors; an outer loop uses Glide Standard Precision docking to select molecules and write them back into the training corpus. Across six iterations, the model repeatedly improves within fixed constraint levels: property-filter pass rates increase from $54.3\%$ to $60.9\%$ and docking-hit rates from $6.4\%$ to $7.4\%$ in the first iteration pair, with analogous recovery under stricter cutoffs. A fixed-corpus control does not show this recovery, supporting a role for iterative training corpus updating in guiding the search toward the desired chemical space. An alternative Chemformer setup with beam search decoding loses diversity under the same schedule. We therefore present AL as a promising low-data strategy for computationally constrained tasks such as CNS molecular design, while emphasising that the reported evidence is computational and requires experimental validation.

</details>

## Biochemistry

### [Uptake and role of asparagine in the energy metabolism of Trypanosoma cruzi](https://www.biorxiv.org/content/10.64898/2026.11.30.770420v1)
*Marchese, L.; Damasceno, F. S.; Souza, R. O. O. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.30.770420 v1 · relevance 0.08

- **In one sentence**: In Trypanosoma cruzi, the parasite behind Chagas disease, asparagine is taken up by an active, proton-gradient-driven, low-specificity transporter and serves as an energy substrate that outperforms aspartate, partly via an aspartate-independent catabolic route yielding alanine.
- **In plain words**: This study looks at how the parasite that causes Chagas disease takes in and burns a particular amino acid, asparagine, for energy. The researchers found that the parasite pulls asparagine across its outer membrane using a energy-requiring pump-like system, and that asparagine kept cells alive during starvation, boosted oxygen use and membrane charge in mitochondria, and worked better as fuel than the related amino acid aspartate.
- **Why it matters**: It adds to the picture of how this parasite fuels itself, which matters because its amino acid metabolism is a possible target for new treatments, though the text does not test any drug. The finding that asparagine can be broken down by a route that bypasses aspartate is the most notable point, and its wider significance for Chagas disease is not established here.
- **Background needed**: - Trypanosoma cruzi is a single-celled parasite that causes Chagas disease, spread mainly by insect vectors.
- Epimastigotes are one of the parasite's life-cycle forms, grown in the lab; mammalian stages infect host cells.
- Amino acids are building blocks of proteins that cells can also burn for energy.
- Asparagine is an amino acid; aspartate is closely related, and asparagine is essentially its amide form.
- Active uptake means a cell uses energy to pull a substance in against its concentration gradient; here the driving force is a gradient of protons (H+) across the membrane.
- Mitochondria are the cell's energy-producing compartments; oxygen consumption and membrane potential are standard measures of their activity.
- 1H-NMR is a spectroscopy method that identifies small molecules in a sample, used here to detect excreted alanine. · level: intermediate

<details><summary>Original abstract</summary>

The protozoan parasite Trypanosoma cruzi, the causative agent of Chagas disease, depends on amino acids for core bioenergetic and developmental functions, including ATP production and host cell invasion. While aspartate's role in energy metabolism and cell differentiation has been reported, the uptake and bioenergetic potential of its amidated form, asparagine, remain unknown. Here, we investigated asparagine uptake and its metabolic role in T. cruzi. Our results show that the uptake of asparagine in T. cruzi epimastigotes is an active process dependent on the plasma membrane H+ gradient, driven by a low-specificity, non-stereoselective system. Additionally, this transport system retains its activity at up to 50{degrees}C and is more active in T. cruzi mammalian developmental stages. Asparagine was able to sustain cell viability during starvation, trigger mitochondrial O2 consumption, and maintain mitochondrial inner membrane potential. Remarkably, asparagine resulted in a more effective energy source than aspartate. 1H-NMR analysis revealed that asparagine catabolism leads to the excretion of alanine, an end-product not observed during aspartate utilization. These findings establish asparagine as a key bioenergetic substrate in T. cruzi and indicate that its superior bioenergetic performance arises from a markedly more efficient uptake and from a catabolism that can proceed both through conversion to aspartate and through an alternative, aspartate-independent route.

</details>

### [Gestational Estrogen Suppression Alters Serine Racemase Expression in the Nonhuman Primate Placenta and Developing Fetal Brain](https://www.biorxiv.org/content/10.64898/2026.11.30.767447v1)
*Khoshravesh, S.; Liu, A.; Aberdeen, G. W. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.30.767447 v1 · relevance 0.07

- **In one sentence**: In pregnant baboons, blocking estrogen synthesis with letrozole raised serine racemase (the enzyme that makes D-serine) in the placenta and fetal prefrontal cortex, while estradiol replacement altered it in mixed ways.
- **In plain words**: This study asks whether the mother's estrogen levels during pregnancy affect an enzyme that makes D-serine, a signaling molecule used by brain cells, in both the placenta and the developing fetal brain. Researchers gave pregnant baboons a drug that blocks estrogen production, some of them also received estrogen back, and some were left untreated. Blocking estrogen raised the enzyme's levels in both the placenta and the fetal brain's prefrontal cortex.
- **Why it matters**: Estrogen is known to matter for placental function and fetal brain development, and D-serine helps regulate a key brain receptor involved in learning and neuron signaling. The paper shows an association, not a functional effect, and the authors state that whether these changes alter D-amino acid metabolism or brain development is still unknown.
- **Background needed**: - Estrogen: a sex hormone that rises strongly during pregnancy, partly made by the placenta.
- Letrozole: a drug that blocks the body's own estrogen synthesis (an aromatase inhibitor).
- Placenta: the organ linking mother and fetus, supplying oxygen and nutrients.
- Serine racemase: an enzyme that converts L-serine into D-serine, a mirror-image form of an amino acid.
- D-serine: a brain signaling molecule that helps activate NMDA receptors, which are involved in neuron communication and learning.
- Western blotting and immunofluorescence: lab methods to measure how much protein is present and where it sits in tissue.
- Nonhuman primate model: baboons are used because their pregnancy and brain development are closer to humans than rodents. · level: research-level

<details><summary>Original abstract</summary>

Gestational estrogen availability contributes to placental function and fetal brain development, yet its association with D-amino acid metabolism remains poorly understood. Serine racemase (SR) produces D-serine, an endogenous N-methyl-D-aspartate receptor co-agonist involved in neuronal signaling and neurodevelopment. Using a nonhuman primate model, we investigated whether suppression of endogenous estrogen synthesis alters SR expression in the placenta and developing fetal brain. Pregnant baboons received letrozole, letrozole with estradiol (E2) replacement, or no treatment during the second half of gestation. SR expression and localization were assessed in placenta and fetal prefrontal cortex by Western blotting and immunofluorescence. Letrozole increased SR protein abundance in the placenta (3.1-fold) and fetal prefrontal cortex (3.5-fold). E2 replacement attenuated placental SR expression by both methods. In the fetal brain, E2 replacement reduced SR-positive area by immunofluorescence, whereas SR protein abundance did not differ significantly between the letrozole and letrozole + E2 groups by Western blotting. SR was detected in CK7-positive trophoblasts and in neuronal, astrocytic, and vascular compartments of the fetal cortex. These findings show that gestational estrogen suppression is associated with increased SR expression in the primate placenta and developing fetal brain. Whether these changes alter D-amino acid metabolism or fetal neurodevelopment remains to be determined.

</details>

## Pharmacology and drug discovery

### [Development, Physicochemical Characterization of Ocimum tenuiflorum Leaves Extract-Alginate-Gelatin hydrogels and its antimicrobial activity](https://www.biorxiv.org/content/10.64898/2026.12.01.770443v1)
*Barik, S. K.; Ghume, P.; Apsingekar, D. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.01.770443 v1 · relevance 0.05

- **In one sentence**: A feasibility study developing a calcium-crosslinked alginate–gelatin hydrogel loaded with Ocimum tenuiflorum (tulsi) leaf extract, characterized by swelling, gel fraction, moisture, biodegradation, FTIR, and tested against Staphylococcus aureus by agar well diffusion.
- **In plain words**: Researchers tried making a soft, gel-like wound dressing from two natural materials, alginate (from seaweed) and gelatin (from animal collagen), and mixed in an extract from tulsi, the holy basil plant. They measured how the gel swells, how much water it holds, how it breaks down, and how it looks chemically. They also tested whether it could slow the growth of Staphylococcus aureus, a common skin bacterium.
- **Why it matters**: Wound infections are a common problem, and plant-based dressings are being explored as an alternative to synthetic antimicrobials. The text is only a summary of aims and methods, so it does not show the actual results; how well the gel works is not yet clear from this text.
- **Background needed**: - Hydrogel: a water-holding, jelly-like material used as a wound dressing.
- Alginate: a natural polymer from seaweed that forms a gel when calcium is added (ionic crosslinking with calcium chloride).
- Gelatin: a protein derived from collagen, often used to make gels more biocompatible.
- Plant extract: a liquid made by soaking plant material; tulsi contains compounds such as eugenol and rosmarinic acid that are reported to have antimicrobial effects.
- Swelling, gel fraction, and moisture content: measures of how much water the gel absorbs, how much of it stays intact as a network, and how much water it contains.
- FTIR: a method that identifies chemical bonds by how they absorb infrared light.
- Agar well diffusion: a lab test where a substance is placed in a hole in agar with bacteria; a clear zone around it indicates antibacterial activity.
- Staphylococcus aureus: a bacterium that commonly causes skin and soft tissue infections. · level: intermediate

<details><summary>Original abstract</summary>

Ocimum Tenuiflorum commonly known as holy basil is a medicinal plant long valued for its therapeutic properties. It contains bioactive compounds like eugenol, rosmarinic acid, flavonoids, and various phenolic compounds, which together give it well documented antimicrobial, antioxidant, and anti-inflammatory effects. This study sets out to develop and characterize an alginate gelatin hydrogel loaded with Ocimum tenuiflorum leaves extract, aimed at treating skin and soft tissue infections. The hydrogel was prepared by ionic crosslinking using calcium chloride. Once developed, its physicochemical properties will be evaluated, including swelling behavior, surface pH, gel fraction, moisture content, biodegradation, and water uptake capacity. Structural characterization was performed using FTIR spectroscopy. To assess how well the hydrogel performs against infection causing organisms, its antimicrobial activity was tested against Staphylococcus aureus using the agar well diffusion method. Overall, this study hopes to shed light on how Ocimum tenuiflorum-loaded natural hydrogels could serve as a biocompatible, antimicrobial option for wound dressings in managing skin and soft tissue infections. This study investigated the feasibility of using Tulsi leaf extract as a plant-derived antimicrobial agent in an alginate gelatin hydrogel. The findings from the evaluation may contribute to further research on natural polymer based hydrogels and their potential pharmaceutical and biomedical applications

</details>

### [Inverse Design of Multi-Material Nanocarrier Architectures: A Multi-Criteria Distance-Based Framework](https://www.biorxiv.org/content/10.64898/2026.11.30.770202v1)
*Rahdar, A.; Fathi-karkan, S.; Amorim de Alencar, S.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.11.30.770202 v1 · relevance 0.04

- **In one sentence**: A data-driven "inverse design" method ranks 116 literature-derived paclitaxel nanocarrier formulations by normalized Euclidean distance to a target performance vector, then reports the closest multi-material architecture and checks it against 11 held-out formulations.
- **In plain words**: Drug delivery researchers usually design nanoparticles that carry cancer drugs by testing many combinations of materials, coatings, and targeting parts one at a time. This paper flips that approach: it starts with the performance it wants and searches a list of 116 previously published particle designs for the one closest to that goal. The authors report that the closest match was a human serum albumin core with a hyaluronic acid shell, which they say reached 98% encapsulation efficiency and over 93% normal cell viability.
- **Why it matters**: It offers a transparent, reproducible way to pick among many design options using a small set of criteria, which could help narrow experiments. The text does not show how well the approach works beyond its own dataset, and the validation rests on a surrogate selectivity index rather than direct clinical or full experimental results, so its practical value is still uncertain.
- **Background needed**: - Nanocarriers: tiny particles that carry a drug to target tissue, here paclitaxel (a chemotherapy drug).
- Encapsulation efficiency: the share of drug successfully loaded into the particle.
- Zeta potential: a measure of surface electric charge that affects particle stability.
- Cell viability and IC50: how many healthy or cancer cells survive, and the drug concentration that kills half of them.
- Selectivity index: a ratio comparing harm to normal cells versus cancer cells; higher is better.
- Distance-to-ideal methods (such as TOPSIS): ranking options by how close they are to an ideal set of scores.
- Literature-derived dataset: the study relies on results already published, not new lab experiments. · level: intermediate

<details><summary>Original abstract</summary>

Conventional design of paclitaxel (PTX) nanocarriers relies on iterative empirical screening of an expansive combinatorial space encompassing carrier materials, surface coatings, targeting ligands, and stimuli-responsive mechanisms. This trial-and-error paradigm is resource-intensive and rarely converges on globally optimal multi-material configurations. Here, a data-driven inverse design framework is introduced that reverses the conventional design logic: rather than iteratively testing candidate formulations, the method begins with a desired performance vector and identifies, within a curated dataset, the multi-material architecture closest to it. The formulation is posed as a multi-criteria decision problem and solved by a normalized distance criterion, in the same family as distance-to-ideal-point methods such as TOPSIS, applied here to a discrete, categorically encoded design space. A dataset of 116 unique PTX-loaded nanocarrier formulations, extracted from peer-reviewed literature (2021-2025), was compiled and encoded using a five-phase topology scheme T = (Core, Shell, Targeting, Stimulus, Payload). Each formulation was described by a performance vector P comprising encapsulation efficiency (EE), normal cell viability (NCV), zeta potential, pH-triggered release ratio, and active targeting status. A normalized Euclidean distance between the performance vector of each formulation and a target vector P* was computed, and the architecture minimizing this distance was taken as the inverse solution. A sensitivity analysis quantified how the selected architecture responds to changes in the target vector and in criterion weights. The optimal topology identified was: HSA core, hyaluronic acid (HA) shell, CD44-mediated active targeting, pH-sensitive release, and free PTX payload (HSA-ICG-PTX@HA), achieving EE of 98%, NCV greater than 93%, and zeta potential of -10.3 mV. Validation on 11 unseen formulations demonstrated a surrogate selectivity index (SI = IC50_normal / IC50_cancer) of 11.8, representing a 3.8-fold improvement over the median validation SI of 3.1. The framework reformulates nanocarrier selection as a transparent, reproducible multi-criteria decision problem over a discrete architectural space, and is applicable to any design domain in which candidate configurations are categorically encoded and characterized by a common set of performance criteria.

</details>

## Computational and systems biology

### [SCapyNetworks: a web server for single-cell transcriptomics data analysis pipeline for inferring gene regulatory networks](https://www.biorxiv.org/content/10.64898/2026.11.30.768344v1)
*Basu, S.; Das, T.; Tiwari, S. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.11.30.768344 v1 · relevance 0.27

- **In one sentence**: SCapyNetworks is a web-based and standalone pipeline that chains single-cell RNA-seq preprocessing, differential gene expression analysis, and gene regulatory network inference into one accessible tool.
- **In plain words**: Single-cell RNA sequencing measures which genes are active in thousands of individual cells, but turning that raw data into a picture of how genes control one another usually requires many separate tools and programming skill. This paper describes SCapyNetworks, a web platform and downloadable program that bundles the steps from cleaning the data through finding genes that differ between cell groups to estimating the gene regulatory network. The authors present its features, how it is built, and one example use case.
- **Why it matters**: Making network inference from single-cell data usable without heavy coding could help labs that lack bioinformatics specialists. The text does not report benchmark accuracy or comparisons with existing tools, so its practical advantage over alternatives is unverified from this description alone.
- **Background needed**: - Single-cell RNA-seq (scRNA-seq): a method that measures gene activity in each cell separately, revealing differences between cell types.
- Gene expression: how strongly a gene is switched on, roughly how much of its product a cell makes.
- Differential gene expression analysis: finding genes whose activity differs between groups of cells.
- Gene regulatory network (GRN): a map of which genes influence the activity of other genes, often drawn as a graph of nodes and links.
- Network inference: estimating such a map statistically from measured data, since it cannot be observed directly.
- Web server: a tool run on a website, so users need no installation or coding. · level: intermediate

<details><summary>Original abstract</summary>

Analysis of single-cell transcriptomics data (scRNA-seq) provides insight into cellular het-erogeneity and cell type-specific variation in gene expression patterns. However, inference of the un-derlying gene regulatory network is often less investigated. Also, existing tools for single-cell data analysis often require significant computational expertise and cover only limited parts of the analytical pipeline. Here we present SCapyNetworks, a web-based platform and standalone tool that integrates single-cell RNA-seq (scRNA-seq) data analysis steps, from preprocessing and differential gene ex-pression analysis to gene regulatory network (GRN) inference. Designed to be intuitive and easily accessible, our tool simplifies the analysis of diverse single-cell datasets. The key features of our tool, its implementation, and a demonstration of its utility through a representative use case are presented here.

</details>

### [RNA profile selection and reuse in pseudo-multiome construction influence downstream gene regulatory network inference](https://www.biorxiv.org/content/10.64898/2026.11.24.768982v1)
*Zheng, C.; Zhai, T.; Wang, Z. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.11.24.768982 v1 · relevance 0.15

- **In one sentence**: This paper shows that how single-cell RNA and chromatin accessibility profiles are paired computationally, and how often RNA profiles are reused, can substantially change the gene regulatory networks inferred with SCENIC+ in a pediatric AML cohort and in benchmark datasets.
- **In plain words**: Researchers often measure gene activity (RNA) and DNA accessibility (ATAC) in different cells and then computationally match them up to infer which switches control which genes. This study tests how sensitive the resulting maps are to the matching method and to reusing the same RNA profile for several cells. It finds that the choice of matching method and reuse level can change the inferred networks a lot, and that good cell matching or similar cell-type activity does not guarantee the networks agree.
- **Why it matters**: The work is a caution for anyone building multi-omic regulatory maps from separately measured data, since results can depend on pipeline choices rather than biology alone. It reports a candidate set of 55 relapse-associated regulators in pediatric AML, with directional agreement in 59 paired adult patients, but the text does not establish that these are validated disease drivers.
- **Background needed**: - Single-cell RNA-seq measures which genes are active in each cell.
- scATAC-seq measures which stretches of DNA are open (accessible), often marking enhancers.
- A gene regulatory network (GRN) is a map of which regulators control which target genes.
- SCENIC+ is a tool that builds such networks from paired RNA and ATAC data; "eRegulons" are its regulator-plus-target modules.
- "Pseudo-multiome" means RNA and ATAC data from different cells are computationally joined as if they came from the same cell.
- "Reuse" means one RNA profile is assigned to several ATAC cells, which can distort results.
- Jaccard index measures overlap between two sets (1 means identical).
- AML is acute myeloid leukemia, a blood cancer; relapse means the disease returns. · level: research-level

<details><summary>Original abstract</summary>

Computational integration of separately measured single-cell RNA sequencing (scRNA-seq) and chromatin accessibility (scATAC-seq) enables enhancer-linked gene regulatory network (GRN) inference, but the effects of RNA-ATAC partner selection and repeated RNA profile assignments on downstream networks remain incompletely characterized. In this study, we applied two previously published pairing constructions to a longitudinal pediatric acute myeloid leukemia cohort as inputs to SCENIC+ and found that they produced substantially divergent inferred networks: shared eRegulons exhibited median cell-type activity correlations of 0.72 to 0.81, whereas median target-gene Jaccard indices ranged from 0.07 to 0.10 across diagnosis and relapse samples. To separately quantify the effects of RNA partner selection and RNA reuse on the downstream network, we benchmarked pairing constructions against native-pairing SCENIC+ networks in peripheral blood and bone marrow datasets, with reuse multiplicities matched in the bone marrow comparison. In the bone marrow benchmark, inference-based pairing recovered more native RNA-ATAC partners than random pairing (982 versus 209 of 69,249 cells at reuse 2.008) but showed lower agreement across all seven network metrics. Across increasing reuse levels, the relative advantage of inference-based pairing reversed, accompanied by lower retention of within-cell-type AUCell variance than reuse-matched random pairing (94.9% versus 99.9% at reuse 2.008). A low-reuse random pairing approach was subsequently applied to the longitudinal leukemia cohort, substantially altering the inferred networks and yielding 55 candidate relapse-associated eRegulons, whose expression-score changes showed directional agreement in 59 paired adult AML patients. Our study demonstrates that cell-matching accuracy and cell-type activity correlation do not necessarily predict downstream GRN agreement, highlighting the importance of evaluating RNA reuse and input-construction sensitivity in multimodal regulatory inference.

</details>

## Neuroscience

### [Engram neurons retain a causal role in memory retrieval for up to one year](https://www.biorxiv.org/content/10.64898/2026.11.27.769755v1)
*Rashid, A. J.; Golbabaei, A.; Josselyn, S. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.27.769755 v1 · relevance 0.09

- **In one sentence**: Using activity-dependent tagging and optogenetic inhibition and activation, this paper reports that fear-learning engram neurons in the amygdala and hippocampus remain causally involved in memory expression for up to one year, even as the underlying circuits change.
- **In plain words**: The question is how a memory stays stored in the brain for a long time when the activity of the brain cells involved may shift. The researchers tagged the brain cells that were active while mice learned a fear association, then used light-controlled switches to turn those cells off or on at later times. They report that these tagged cells still played a causal role in recalling the fear memory after up to a year.
- **Why it matters**: Long-term memory storage is a central open question, and the finding that the same tagged cells still matter after a year speaks to how durable memory traces are. The abstract does not give the wider implications, so how far this generalizes to other memories or species is unclear from this text alone.
- **Background needed**: - Engram: the set of neurons whose activity is thought to store a specific memory.
- Activity-dependent tagging: a genetic method that marks cells that were active during a particular experience.
- Optogenetics: using light to switch specific neurons on or off in living animals.
- Amygdala: a brain region involved in emotional and fear responses.
- Hippocampus: a brain region important for forming and recalling memories of events.
- Fear conditioning: a training procedure where an animal learns to associate a neutral cue with an unpleasant event, such as a mild shock.
- Causal role: showing that manipulating cells changes behavior, not just that the cells are active during it. · level: intermediate

<details><summary>Original abstract</summary>

Neural representations change over time, raising questions about how memories persist. Using activity-dependent tagging, we labeled neurons recruited during fear learning and examined their contribution to memory across extended retention intervals. Optogenetic inhibition and activation revealed that amygdala and hippocampal engram neurons retain a causal role in memory expression for up to one year, even as the neural circuits supporting memory evolve over time.

</details>

### [Directional motor encoding captured in human micro-ECoG enables brain-computer interface cursor control](https://www.biorxiv.org/content/10.64898/2026.11.13.766241v1)
*Lehner, K. R.; Greene, R. J.; Luo, S. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.13.766241 v1 · relevance 0.08

- **In one sentence**: A high-density thin-film micro-electrocorticography (micro-ECoG) array on human hand motor cortex captured direction-specific population activity that supported real-time two-dimensional cursor control, with dimensionality-reduction and permutation analyses linking directional encoding to the timing and spatial coordination of the population.
- **In plain words**: Brain-computer interfaces read brain signals to let people control things like a cursor, which can help people with paralysis. This paper reports that a very dense, thin sheet of electrodes resting on the surface of the brain, without going into it, carried information about which direction a person intended to move, not just how fast. Participants were able to move a cursor in two dimensions in real time after a few minutes of training.
- **Why it matters**: Surface recordings were previously thought to show only movement speed, so showing direction information challenges that view and could make less invasive long-term brain implants more practical. The text does not report comparisons on clinical outcomes or long-term stability, so those remain open questions.
- **Background needed**: - Electrocorticography (ECoG): electrodes placed on the brain's outer surface, under the skull but not inside brain tissue, so less invasive than implanted probes.
- Micro-ECoG: the same idea with much smaller, more densely packed electrodes on a thin flexible film.
- Brain-computer interface (BCI): software that decodes brain activity into commands, such as moving a cursor.
- Population dynamics: the idea that many neurons together form patterns that change over time, which can be studied as a trajectory.
- Dimensionality reduction: a statistical way to summarize many signals into a few main patterns.
- Permutation analysis: shuffling parts of the data to test whether a observed pattern is more than chance.
- Intracortical recordings: electrodes inserted into brain tissue, which the paper's dynamical models were previously applied to. · level: research-level

<details><summary>Original abstract</summary>

Brain-computer interfaces translate neural activity into control signals, restoring autonomy for people with paralysis. Electrocorticography, in which thin electrodes rest on the cortical surface without penetrating the brain, offers a promising path to long-term neural interfaces, yet prior surface recordings have not achieved continuous, intuitive directional cursor control. Prior approaches required indirect decoding strategies and achieved only modest performance, leading to a prevailing view that surface field potentials encode only movement speed, but not direction. Here we show that a high-density thin-film micro-electrocorticography array captures direction-specific population dynamics in human hand motor cortex that support real-time closed-loop two-dimensional cursor control after minutes of training. Moreover, dimensionality reduction and permutation analyses show that directional encoding depends jointly on the temporal evolution and spatial coordination of distributed population activity. These findings overturn the view that surface recordings lack directional content and extend dynamical-systems models of motor control, previously restricted to intracortical recordings, to mesoscopic population responses at the cortical surface, establishing a platform for the study of human motor computation and the development of clinical neural interfaces.

</details>

## Genetics and genomics

### [exploreSE: interactive exploration of RNA-Seq data in the context of human genetic evidence](https://www.biorxiv.org/content/10.64898/2026.11.25.769159v1)
*Spitzer, J.; Krause, C.; Maniezki, L. M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.11.25.769159 v1 · relevance 0.11

- **In one sentence**: exploreSE is an R package and Shiny web app that lets wet-lab and clinical scientists interactively explore RNA-seq expression data, differential expression results, and their links to human genetic evidence after a data analyst has completed the statistical processing.
- **In plain words**: RNA-seq measures how actively each gene is being used in samples such as tissue or cells. Analysts usually process this data first, but the biologists and clinicians who then have to interpret it often lack the programming skills to dig into the results. This paper presents exploreSE, a software tool with a point-and-click interface that lets them look at their data, compare results, and check whether their genes of interest appear in human disease genetics studies.
- **Why it matters**: It targets a real gap between data analysis and interpretation, making downstream exploration accessible to non-programmers and linking results to human genetic disease evidence. The text describes the tool's features but does not report any user evaluation or validation, so its practical value is not yet shown here.
- **Background needed**: - RNA-seq: a method that counts how much of each gene's messenger RNA is present, as a proxy for gene activity.
- Differential expression: statistical comparison of gene activity between conditions (e.g., treated vs. control).
- Dimensionality reduction: methods (such as PCA) that compress many gene measurements into a few plottable dimensions to show sample patterns.
- R and Shiny: R is a statistical programming language; Shiny turns R code into an interactive web app.
- Human genetic evidence: genes linked to disease through genome-wide association studies (common variants), rare-variant burden tests, and monogenic (single-gene) disorders. · level: intermediate

<details><summary>Original abstract</summary>

RNA-seq is a central technique for basic and translational biomedical research. While processing and initial analysis are often performed by technology platforms or more specialised analysts, the interpretation and downstream tasks require wet-lab or clinician scientists. We present exploreSE, an R package and Shiny app that helps these scientists make choices about central research questions, results interpretation and follow-up experiments, once a data analyst made the prior statistical choices. Scientists with minimal computational training can explore their data's description, both through dimensionality reduction and expression plotting, investigate and interpret differential expression analysis results, compare effects across results, and integrate their findings in the context of human genetic evidence, i.e. genes implicated by genome-wide association studies, rare-variant burden analyses and monogenic forms of disease.

</details>

### [Memory genes respond strongly to genetic perturbations and have CpG-depleted promoters](https://www.biorxiv.org/content/10.64898/2026.11.28.769752v1)
*Buschel, I.; Nahrstedt, V.; Kuznets-Speck, B. et al.* · `genomics` · bioRxiv doi:10.64898/2026.11.28.769752 v1 · relevance 0.11

- **In one sentence**: Four statistical methods agree on a shared set of "memory genes" whose expression persists across cell divisions; these genes have slow mRNA turnover and CpG-depleted promoters, and they respond more strongly to CRISPR perturbations than expression-matched controls, which the authors tie to a single relaxation rate in a theoretical model.
- **In plain words**: Genetically identical cells in the same surroundings still differ in how active their genes are, and for some genes those differences carry over from one cell division to the next. This paper asks which genes show this kind of "memory" and how they behave inside gene networks. The authors found that four different detection methods pick out largely the same genes, and that these genes tend to have long-lived messenger RNA and a particular DNA feature near the gene's start. Across many large genetic-knockdown experiments, these genes reacted more strongly when perturbed.
- **Why it matters**: It suggests that how long a gene's expression persists can predict how strongly that gene responds to disruption, which could help interpret large CRISPR screens. The text does not show how far this generalises beyond the datasets studied, so the broader significance remains to be tested.
- **Background needed**: - Gene expression: how much a gene is turned into RNA and protein in a cell.
- Messenger RNA (mRNA) half-life: how long an RNA molecule lasts before being broken down; longer means slower turnover.
- Promoter: the DNA region just before a gene that helps switch it on; CpG (a C next to a G in DNA) depletion is a sequence feature found in some promoters.
- Transcriptional bursting: genes often switch on and off in short bursts; the paper reports memory is not explained by burst frequency or length.
- CRISPR screen: a method that knocks out or disrupts many genes in cells one at a time and measures the effects.
- Expression-matched controls: comparison genes chosen to have similar expression levels, so differences are not just due to how active the gene is.
- Relaxation rate: the speed at which a system returns to its normal state after being disturbed. · level: research-level

<details><summary>Original abstract</summary>

Genetically identical cells in the same environment differ in gene expression. For some genes, differences persist across cell divisions. Available methods identify such memory genes using different statistics and have never been compared on the same cells. What distinguishes memory genes, and how they act within a regulatory network, is unknown. Here we show that four methods converge on a common set of memory genes, which are characterized by slow turnover, with longer mRNA half-lives and CpG-depleted promoters, but not by more frequent or longer bursts. Across 21 CRISPR screens covering 78,210 perturbations and 22 million cells, these genes responded more strongly to perturbation than expression-matched controls, while perturbing them produced no larger response than perturbing any other gene. A theoretical model, validated empirically across datasets, traces their stability and responsiveness to a single relaxation rate. Expression memory therefore has a hitherto unappreciated function: predicting how strongly a gene responds to perturbation.

</details>

## Cell and molecular biology

### [CUSSCO: A clearing method optimised for large and complex organoids](https://www.biorxiv.org/content/10.64898/2026.11.30.770157v1)
*Verger, L.; Gauthier, V.; Moran, D. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.11.30.770157 v1 · relevance 0.16

- **In one sentence**: CUSSCO is a staining and optical clearing workflow, using a new refractive-index matching reagent called OrganoRIM, for whole-mount high-resolution 3D imaging of organoids up to about 3 mm in diameter, with an extension (E-CUSSCO) to murine organs and human biopsies.
- **In plain words**: Lab-grown mini-organs (organoids) have become large and complex, sometimes several millimetres across, but the standard methods for making them see-through so their insides can be imaged are mostly designed for pieces under about 0.3 mm. This paper describes a protocol that uses a new clearing liquid, OrganoRIM, to make organoids up to about 3 mm clear enough to image deep inside in full, and the authors report it takes about four days from fixing the sample to imaging. They also adapt the approach to whole mouse organs and human tissue samples.
- **Why it matters**: Being able to image an intact, thick sample in 3D without slicing it lets researchers see how cells are arranged and interact across the whole structure, which matters for studying development and disease models. The text describes the method as low-toxicity and compatible with several organoid types, but it does not show how it compares with other clearing methods in detail, so its wider impact is still to be judged.
- **Background needed**: - Organoids: small 3D structures grown in the lab from stem cells that mimic parts of real organs.
- Optical clearing: chemical treatment that makes tissue transparent so light, and microscope imaging, can pass through it.
- Refractive index: how strongly a material bends light; matching it across a sample reduces light scattering, so deeper imaging is possible.
- Whole-mount imaging: imaging an intact sample rather than thin slices.
- Immuno-labelling: tagging specific proteins with antibodies that carry fluorescent markers.
- Endogenous reporter fluorescence: light-emitting markers that cells produce naturally from genetic engineering, which the method reportedly preserves. · level: intermediate

<details><summary>Original abstract</summary>

Organoids are powerful three-dimensional (3D) models of human tissue development, homeostasis, and disease. Advances in organoid engineering, including increased cellular diversity, spatial organisation, and long-term maturation, have yielded larger, more complex structures, routinely reaching several hundred micrometres to multiple millimetres in diameter. While such organoids enable the study of intricate cell-cell interactions and responses to environmental exposures, existing optical clearing techniques are largely optimised for samples under ~300 um, and dedicated protocols allowing deep, high-resolution whole-mount imaging in these larger models remain lacking. Here, we describe a Combined User-Friendly Strategy for the Staining and Clearing of large Organoids (CUSSCO). This clearing protocol leverages a novel refractive-index matching reagent, OrganoRIM, to enable efficient optical clearing of organoids up to ~3 mm in diameter. This low-toxicity approach is compatible with diverse organoid types, preserves endogenous reporter fluorescence, supports immuno-labelling and requires only 4 days from sample fixation to imaging. We further extend the workflow to whole murine organs and human biopsies through E-CUSSCO. Together, CUSSCO and E-CUSSCO provide flexible and scalable optical clearing workflows for large organoids, murine and human tissues, enabling high-resolution 3D imaging across increasingly complex biological systems, supporting investigations of tissue organisation, cellular interactions and responses to environmental perturbations.

</details>

### [Rivenprost, a Selective EP4 Receptor Agonist, Promotes Osteogenic Differentiation of Human Dental Pulp Stem Cells: Influence of a Collagen Membrane](https://www.biorxiv.org/content/10.64898/2026.11.29.770047v1)
*Bastidas-Gomez, M.-C.; Bendahan, Z. C.; Escobar, L. M. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.11.29.770047 v1 · relevance 0.11

- **In one sentence**: In vitro study testing whether the selective EP4 receptor agonist Rivenprost (ONO-4819) promotes osteoblastic differentiation of human dental pulp stem cells, alone and on a porcine pericardium collagen membrane, compared with PGE2.
- **In plain words**: Researchers asked whether a drug that selectively switches on one signaling receptor, called EP4, can push stem cells from the tooth pulp to become bone-building cells. They grew these cells in a dish and on a collagen sheet, then compared a candidate drug, Rivenprost, with the natural signal PGE2 and with a standard bone-inducing medium. Rivenprost produced stronger bone-cell markers than PGE2 in the dish, with mineral deposits about the same.
- **Why it matters**: Bone repair in dentistry and medicine often needs better ways to get stem cells to build bone, so a receptor-selective drug that works at low concentrations is of interest. The work is limited to cell cultures, though, and the text does not show whether it would help bone form or heal in a living body.
- **Background needed**: - Stem cells can be coaxed to become specific cell types, here bone-forming osteoblasts.
- PGE2 (prostaglandin E2) is a natural signaling molecule that acts on several receptors; EP4 is one of them, and selectively activating it is being studied as a way to build bone.
- Markers used: RUNX2, osterix and osteocalcin are genes that switch on during bone-cell development; alkaline phosphatase (ALP) is an early enzyme activity; alizarin red and von Kossa stain calcium mineral.
- In vitro means in a lab dish, not in a living animal or person.
- The "CC50" is the concentration that kills half the cells, used here as a safety ceiling. · level: research-level

<details><summary>Original abstract</summary>

Introduction: Selective activation of the prostaglandin E2 (PGE2) receptor EP4 is anabolic in bone, but its effect on human dental pulp stem cells (hDPSCs) is unknown. Objective: To evaluate the effect of the EP4 agonist Rivenprost (ONO-4819) on the proliferation and osteoblastic differentiation of hDPSCs cultured in monolayer and on a collagen membrane, compared with PGE2. Methodology: hDPSCs were isolated from premolars and characterized by flow cytometry, and the 50% cytotoxic concentration (CC50) of each compound was determined. Cells were treated with Rivenprost or PGE2 (1 M and 1 nM) for 3 and 7 days in monolayer and on a porcine pericardium collagen membrane; osteoinduction medium (OIM) was the positive control. Proliferation, alkaline phosphatase (ALP) activity, mineralization (alizarin red, von Kossa), gene expression of RUNX2, osteocalcin (OCN), osterix (OSX), osteopontin and type I collagen (RT-qPCR), RUNX2, OCN, OSX and IBSP protein (immunofluorescence, Western blot) and cell morphology on the membrane (scanning electron microscopy, SEM) were evaluated. Results: The CC50 was 1.6 mM for PGE2 and 25 M for Rivenprost. In monolayer, both compounds transiently increased cell number on day 3. Rivenprost increased ALP activity on day 3, and all treatments increased alizarin red staining. On day 7 in monolayer, Rivenprost increased RUNX2 more than 150-fold and OCN about 200-fold, exceeding PGE2 and OIM, whereas OSX responded mainly to OIM. RUNX2 protein was more intense with Rivenprost. On SEM, Rivenprost-treated cells showed long dendrite-like filopodia, and cells treated with 1 nM PGE2 showed bleb-like surface protrusions. Conclusions: Rivenprost induced osteoblastic differentiation of hDPSCs more strongly than PGE2, increasing ALP activity and RUNX2 and OCN expression at concentrations as low as 1 nM, with comparable mineralization. The collagen membrane supported cell adhesion, where Rivenprost 1 nM produced the highest ALP activity and type I collagen expression.

</details>

## Immunology and microbiology

### [Multi-Platform Vaccine Comparison Establishes CPS-CRM197 as a Benchmark Protective Antigen for Inhalational Melioidosis](https://www.biorxiv.org/content/10.64898/2026.11.30.770262v1)
*Lasrado, N.; Biryukov, S. S.; Davies, M. L. et al.* · `immunology` · bioRxiv doi:10.64898/2026.11.30.770262 v1 · relevance 0.12

- **In one sentence**: A mouse aerosol-challenge study comparing Hcp1 delivered by six vaccine platforms, alone or with a CPS-CRM197 glycoconjugate, against Burkholderia pseudomallei K96243, finding CPS-CRM197 to be the dominant protective antigen and Hcp1 to add no measurable protection in the regimens tested.
- **In plain words**: Melioidosis is a serious infection caused by a soil and water bacterium, and no licensed vaccine exists yet. The researchers tested a protein called Hcp1 delivered in several different vaccine formats, alone or together with a sugar-coated antigen (CPS-CRM197), then exposed mice to the bacterium through the air. The sugar-based antigen was the one linked to better survival and lower bacterial levels, while Hcp1 alone did not prevent deaths.
- **Why it matters**: It gives a clearer reference point for judging future melioidosis vaccines: the authors argue new candidates should be compared against CPS-CRM197 alone. The findings come from mice and one bacterial strain, so how they carry over to humans is not established by this text.
- **Background needed**: - Melioidosis: a potentially fatal infection caused by Burkholderia pseudomallei, which can be inhaled.
- Antigen: a molecule that the immune system learns to recognize; vaccines present antigens to trigger protection.
- Hcp1: a bacterial protein previously studied as a vaccine candidate.
- CPS-CRM197: a bacterial sugar coat (capsular polysaccharide) chemically attached to a carrier protein to make it trigger a stronger immune response.
- Vaccine platforms: different ways of delivering an antigen, such as purified protein, DNA, mRNA, self-amplifying RNA, bacterial membrane vesicles, or a modified adenovirus vector.
- IgG antibodies: immune proteins in blood that bind specific targets; "correlates of protection" are immune measurements linked to survival or lower infection.
- Aerosol challenge: exposing animals to infectious particles in the air to mimic inhaled infection. · level: research-level

<details><summary>Original abstract</summary>

Burkholderia pseudomallei, a gram-negative bacterium that causes melioidosis, remains a major public health and biodefense concern, and no licensed vaccine is currently available. Previous studies have identified a capsular polysaccharide CPS-CRM197 glycoconjugate and hemolysin co-regulated protein 1 (Hcp1) as among the most advanced protective antigens for melioidosis vaccine development, yet the relative contribution of Hcp1 to protection across vaccine platforms remains incompletely defined. Here, we compared Hcp1 delivered as a recombinant protein, or by DNA, mRNA, self-amplifying RNA (saRNA), as an outer membrane vesicle-associated antigen, or using rhesus adenovirus (RhAd)52 vector, either alone or in combination with CPS-CRM197, in a mouse aerosol challenge model using B. pseudomallei K96243. CPS-CRM197-containing regimens induced robust CPS-specific serum IgG responses and were associated with improved survival and reduced acute bacterial burden compared with Hcp1-only regimens. Hcp1 immunogenicity was platform-dependent, with measurable Hcp1-specific humoral and cellular responses in selected protein-, saRNA-, and RhAd52-based regimens. However, Hcp1-only vaccination did not provide protection against mortality, and addition of Hcp1 did not improve CPS-CRM197-mediated protection in the regimens tested. Correlates of protection analyses showed that CPS-specific IgG consistently correlated with reduced bacterial burden whereas Hcp1-specific IgG or T cell responses did not. These data support CPS-CRM197 as the dominant protective antigen in this platform-comparison study and suggest that next-generation melioidosis vaccines should be benchmarked against CPS-CRM197 alone to identify adjunct antigens and formulations that provide reproducible added protection.

</details>

### [Age-associated remodelling of peripheral immune cell states and circulating inflammatory proteins in childhood.](https://www.biorxiv.org/content/10.64898/2026.11.29.770087v1)
*Du, M. R. M.; Gubbels, L.; Davies, K. et al.* · `immunology` · bioRxiv doi:10.64898/2026.11.29.770087 v1 · relevance 0.10

- **In one sentence**: Single-cell transcriptomic profiling of blood immune cells from 60 children aged 1-16, combined with plasma proteomics, maps how interferon, proliferation, IL-2/STAT5 and extracellular matrix signatures shift with age across childhood.
- **In plain words**: The study looks at how the immune system of healthy children changes as they grow up, since children respond to infections and disease differently from adults. The researchers took blood samples from 60 children aged 1 to 16 and examined individual immune cells and the proteins circulating in their plasma. They report that, with age, certain alarm-type interferon signals fall, memory T cells make up a growing share of cells, and several blood proteins change in step.
- **Why it matters**: It offers a detailed, cell-by-cell reference for what "normal" immune maturation looks like in childhood, which may help interpret paediatric immune responses. The text does not test any clinical outcome, so its link to disease susceptibility or treatment is a possibility rather than a demonstrated result.
- **Background needed**: - Immune cells in blood (peripheral blood mononuclear cells) include B cells, T cells, natural killer cells and monocytes.
- Single-cell transcriptomics measures which genes each individual cell is switching on, showing its functional state.
- Plasma proteomics measures the proteins circulating in the liquid part of blood.
- Interferons are signalling proteins the immune system releases during viral infections and other alarms; interferon-response signatures are groups of genes activated by them.
- IL-2/STAT5 is a cytokine signalling pathway that drives T cell and B cell activity and growth.
- Memory T cells are cells that remember past infections and respond faster on re-exposure.
- Matrix metalloproteinases (MMP10, MMP12, MMP13) are enzymes that remodel the extracellular matrix, the scaffolding between cells.
- The study is observational and cross-sectional in a sample of 60 children; it describes associations with age rather than causes. · level: research-level

<details><summary>Original abstract</summary>

Children differ from adults in their susceptibility to disease and their immune responses, yet age-associated changes in the healthy paediatric immune system remain incompletely characterised. Here, we used single cell transcriptomic profiling of peripheral blood mononuclear cells from 60 children aged 1-16 years and plasma proteomics to define how cellular and systemic immune states change across childhood. We found that age was associated with widespread transcriptional remodelling across immune populations, including downregulation of type I and type II interferon response signatures across multiple B cell, monocyte and T cell populations. In contrast, IL-2 STAT5 associated transcriptional programmes increased with age in B and conventional T cell populations, while cell cycle and proliferation associated signatures decreased in natural killer cells and effector T cell populations. These changes were accompanied by increasing memory T cell proportions and age-associated reductions in circulating proteins linked to interferon responses (CXCL9, LAMP3, CSF2RB, ITGB7, CD86) and cellular proliferation (TK1 and TYMS). Age was also associated with broader remodelling of cellular regulatory programmes, including post transcriptional regulation, metabolic processes and immune tissue interactions, alongside circulating protein changes associated with extracellular matrix regulation (MMP10, MMP12, MMP13). Together, these findings characterise childhood immune maturation as coordinated changes in immune cell composition and functional state, marked by a declining interferon-response signature, shifts in proliferative and cytokine signalling activity, and broader remodelling of immune-tissue regulatory programmes.

</details>

## Cancer biology

### [Astrocyte-mediated immune shielding protects melanoma brain metastases from microglia/macrophage induced Interferon stress and metabolic collapse](https://www.biorxiv.org/content/10.64898/2026.11.22.767511v1)
*Herrero, A.; Chen, Y.; Soria, F. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.22.767511 v1 · relevance 0.07

- **In one sentence**: In a transgenic mouse model of intracranial melanoma, selective depletion of tumor-reactive proliferating astrocytes (TARA) reduced late tumor growth and shifted the brain tumor microenvironment toward inflammatory microglia/macrophage infiltration, interferon and p53 stress responses, and altered ligand-receptor signaling in surviving cancer cells (preprint).
- **In plain words**: Melanoma that spreads to the brain is hard to treat, and support cells in the brain, called astrocytes, appear to help the tumor grow. This preprint tested what happens when a specific group of proliferating astrocytes that react to the tumor is removed in mice with brain melanoma. Removing them slowed tumor growth (the authors report a 34-fold reduction in late growth), and immune cells in the brain became more inflammatory while the cancer cells appeared stressed and stopped dividing.
- **Why it matters**: It suggests that the non-cancer cells surrounding a brain tumor can shield it from immune attack, so targeting them could be a way to help the immune system act against brain metastasis. This is a single preprint from mouse work, and the text does not show whether the approach would translate to patients, so the connection to treatment remains speculative.
- **Background needed**: - Brain metastasis: cancer that spreads from another part of the body (here, melanoma skin cancer) into the brain.
- Tumor microenvironment: the surrounding non-cancer cells and tissue that a tumor relies on.
- Astrocytes: star-shaped support cells of the brain that normally maintain brain tissue.
- Microglia and macrophages: immune cells of the brain and body that can attack tumors or, in some settings, help them.
- Interferon response: an immune alarm signal that can make cells fight infection or tumors.
- p53: a protein that acts as a cell's stress brake, halting division when cells are damaged.
- Spatial transcriptomics: a method that measures which genes are active at specific locations within a tissue slice.
- Preprint: a research report posted publicly before formal peer review. · level: research-level

<details><summary>Original abstract</summary>

Brain metastasis severely limits melanoma prognosis driven by permissive brain tumor microenvironment (TME), wherein astrocytes actively favor progression. Yet the microenvironmental consequences of disrupting tumor-reactive proliferating astrocytes (TARA) remain uncharacterized. Using transgenic mouse model, we selectively eliminated TARA in intracranial melanoma. Immunohistochemistry and spatial transcriptomics uncovered that TARA are essential for early and late tumor growth; notably, TARA depletion reduced 34-fold late melanoma growth. This depletion triggered proinflammatory, antigen presenting microglial/macrophage infiltration leading to melanoma cell tumorostatic reaction. Mechanistically, TARA ablation abrogated melanoma cell cycle machinery, upregulated interferon response and p53 pathways, resulting in stress-mediated, cytostatic and hypertrophic phenotype. Spatial transcriptome identified TARA-melanoma interaction through Lgals1-Itgb1, Vim-Cd44, reduced following TARA depletion. Moreover, increased Mif-Cd74 and Apoe-Scarb1 signaling in surviving cancer cells suggests potential activation feedback loops as a last resort to evade immune clearance. Targeting TARA rewires the metastatic TME, unleashing antitumor immunity to suppress brain metastasis. Graphical abstract O_FIG O_LINKSMALLFIG WIDTH=200 HEIGHT=200 SRC="FIGDIR/small/767511v1_ufig1.gif" ALT="Figure 1"> View larger version (76K): org.highwire.dtl.DTLVardef@1b9a85corg.highwire.dtl.DTLVardef@1dc4464org.highwire.dtl.DTLVardef@e0857org.highwire.dtl.DTLVardef@145c554_HPS_FORMAT_FIGEXP M_FIG C_FIG

</details>

### [Therapy-driven clonal selection links genomic heterogeneity to transcriptional cell-state adaptation in small cell lung cancer.](https://www.biorxiv.org/content/10.64898/2026.11.26.769450v1)
*Kaiser, L. C.; Jaoui, W.; Müller, C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.26.769450 v1 · relevance 0.07

- **In one sentence**: In 85 patient-derived xenograft models of small cell lung cancer, the authors combine mutation-based phylogenies and single-cell transcriptomics to show how chemotherapy selects resistant subclones that are linked to epithelial-mesenchymal transition (EMT)-like cell states.
- **In plain words**: Small cell lung cancer usually responds to chemotherapy at first but then comes back harder to treat. This study grew tumours from patients inside mice, tracked how they changed over time under treatment, and looked at their genetic and cell-level makeup. The authors report that chemotherapy favoured some pre-existing tumour subgroups and new ones carrying chemotherapy-related DNA damage, and that the surviving cells often shifted toward a more mobile, EMT-like state.
- **Why it matters**: Relapse after chemotherapy is a central problem in this cancer, and the paper ties genetic change and cell-state change together in a single in vivo framework. The text does not show clinical outcomes or test whether blocking the EMT-like states would help, so its therapeutic value remains to be determined.
- **Background needed**: - Small cell lung cancer (SCLC): an aggressive lung cancer; platinum-based chemotherapy is the standard first-line treatment.
- Patient-derived xenograft (PDX): a patient's tumour piece implanted into an immunodeficient mouse so it can be studied and grown.
- Clonal selection / subclones: a tumour contains genetically distinct groups of cells; treatment can kill most and let resistant groups expand.
- Phylogeny: a family-tree reconstruction of how tumour groups descend from one another, built from mutations.
- Single-cell transcriptomics: measuring which genes are active in individual cells, to classify cell states.
- EMT (epithelial-mesenchymal transition): a shift in which cells lose sticky epithelial traits and gain more mobile, mesenchymal-like traits; linked to drug resistance.
- Optimal-transport modelling: a mathematical method for matching one set of cell populations to another over time. · level: research-level

<details><summary>Original abstract</summary>

Platinum-based chemotherapy is the standard first-line treatment for patients with small cell lung cancer (SCLC), yet the scarcity of tumor specimens limits our understanding of how genetic and transcriptional heterogeneity interact to shape therapeutic resistance. To reconstruct tumor evolution in vivo, we leveraged a clinically annotated cohort of 85 SCLC patient-derived xenotransplant (PDX) models, and longitudinally profiled 33 models spanning distinct chemotherapy responses using mutation-based phylogenies and single-cell transcriptomics. Chemotherapy-sensitive tumors underwent extensive genomic evolution following treatment, driven by the selection of pre-existing subclones and the emergence of de novo clones harboring platinum-associated DNA damage. Prolonged chemotherapy exposure repeatedly selected alterations in SCLC-relevant genes, including TP73 implicating these events in therapeutic resistance. Across models, genomic heterogeneity was linked to transcriptional diversification and adaptive changes in tumor cell states. Integrating single-cell analyses of evolutionary dynamics with optimal-transport modeling and experimental interrogation of cell-state dynamics during chemotherapy revealed convergent enrichment of epithelial-mesenchymal transition (EMT)-associated states across distinct models, linking the persistence of resistant clones with transcriptional adaptation. Together, these findings establish an experimental in vivo framework for modelling clinically relevant tumor evolution in SCLC and elucidate how therapy-driven clonal selection links genomic heterogeneity to transcriptional cell-state adaptation to shape SCLC chemotherapy resistance.

</details>

## Ecology and evolution

### [Assessing the effect of biogeography on the evolutionary conservatism of species interactions](https://www.biorxiv.org/content/10.64898/2026.11.30.770173v1)
*Ibos, Y.; Sagnard, A.; Perez-Lamarque, B.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.11.30.770173 v1 · relevance 0.20

- **In one sentence**: A permutation framework (implemented in the R package EVOLI) that tests whether geographic co-occurrence, rather than conserved traits, can produce phylogenetic and cophylogenetic signal in species interaction networks.
- **In plain words**: Scientists often see that closely related species tend to interact with the same partners, such as gut microbes in animals or fungi in plant roots, and they usually credit shared traits for this. This paper asks whether the pattern could instead come from geography, since related species often live in the same places and only the species that share a location can interact. The authors built a test that reshuffles species only within the same geographic area, then checked whether the pattern survives.
- **Why it matters**: Many studies interpret tree-like patterns in ecological networks as evidence of evolutionary conservatism, so a test for a geographic explanation could change how such results are read. The text reports that the signal in vertebrate gut microbiomes persisted after accounting for geography, while the weak plant-fungus signal did not, but it does not establish how general either result is.
- **Background needed**: - Phylogenetic signal: a tendency for close relatives to be similar in some trait or behavior, reflected in a family tree (phylogeny).
- Cophylogenetic signal: a tendency for the family trees of two interacting groups (e.g., hosts and their symbionts) to mirror each other.
- Phylosymbiosis: when the communities of microbes living in hosts track the host's evolutionary relationships.
- Biogeography: the study of where species live geographically; related species often share regions.
- Permutation test: a statistical check that shuffles the data under a null assumption to see whether an observed pattern is stronger than chance.
- Mycorrhizal fungi: fungi that form partnerships with plant roots. · level: research-level

<details><summary>Original abstract</summary>

Species interactions between two ecological guilds often exhibit phylogenetic structure, a pattern usually attributed to conserved traits. Yet, because species can only interact if they co-occur, and geographic distributions are themselves phylogenetically conserved, biogeography alone can generate (co)phylogenetic signals in interaction networks. This confounding effect is rarely tested. Here, we develop a permutation-based framework to assess the potential contribution of biogeography to phylogenetic structure in interaction networks, by shuffling species among phylogenetic tips only when they share the same biogeographic area. Simulations show that our framework distinguishes scenarios where biogeography contributes to (co)phylogenetic signal from those where it does not. In vertebrate gut microbiomes, phylosymbiosis persists after accounting for biogeography, whereas the weak cophylogenetic signal between plants and mycorrhizal fungi is no longer significant and could be partly attributed to biogeography. Implemented in the R-package EVOLI, our framework helps separate biogeographic constraints from other processes shaping species interactions.

</details>

### [Founder effects -- the initiation of population dynamics](https://www.biorxiv.org/content/10.64898/2026.11.29.770066v1)
*Scharf, A.; Anderson, A. M.; Kornfeld, W. O. et al.* · `ecology` · bioRxiv doi:10.64898/2026.11.29.770066 v1 · relevance 0.19

- **In one sentence**: A lab study of C. elegans populations founded from small numbers, combined with an agent-based simulation, links the number of founders, food supply, and daf-2 mutant traits (egg-laying and dauer formation) to early population growth.
- **In plain words**: This paper looks at what happens in the first stage after a small group of animals is placed in a new environment and begins to grow. The researchers used tiny roundworms in the lab and a computer model that copies their life cycle. They found that the starting number of animals and the amount of food shape how the population begins, and that a mutant worm with a changed gene takes much longer to build up its numbers.
- **Why it matters**: Early population growth matters for conservation efforts such as reintroducing species that are close to extinction, although the text is about a worm model and does not test any wild species directly. The idea that specific individual traits can be traced to population-level behavior is the paper's main contribution, and its wider reach beyond this system is not shown in the text.
- **Background needed**: - Population dynamics: how the number and age mix of a group rises and falls over time as individuals are born and die.
- Founder effect: the patterns that arise when a population starts from a small number of individuals.
- C. elegans: a microscopic roundworm widely used as a lab model organism because its genes and life cycle are well studied.
- daf-2 gene: a gene that affects lifespan, a larval resting stage called dauer, and egg-laying; a loss-of-function mutation disables it partly or fully.
- Dauer: an alternative larval stage that worms enter under harsh conditions such as crowding or scarce food.
- Agent-based simulation: a computer model in which each individual is represented separately and rules govern its birth, growth, reproduction, and death.
- Steady state capacity: the population size a given environment can support in the long run, set here by the amount of food. · level: intermediate

<details><summary>Original abstract</summary>

Population dynamics is an emergent property built from the level of individuals; as individuals are born and die, the number, mass, and age structure of individuals in the population fluctuates. Population dynamics are central to some of the most serious and difficult problems faced by humanity, such as the accelerating extinction of species and loss of biodiversity. To understand how traits of individuals and their life course trajectories result in the emergent property of population dynamics, we utilized two tools: 1) A lab population system with the genetic model organism Caenorhabditis elegans; 2) An agent-based computational simulation that realistically models the lab population system. Here we focus on the initiation of a population in a new environment. This phase of population dynamics has many important implications, including reintroduction of species in the wild that are close to extinction. Here we demonstrate that two external factors are important for the initial behavior of the population - the number of animals that initiates the population, and the magnitude of the food in the environment, which establishes the steady state capacity of the system. To address how the traits of individual animals affect this process, we analyzed a loss-of-function mutation of the daf-2 gene; the mutants take much longer to establish a population, and the first maximum peak number is lower. daf-2 mutants display multiple defects, including changes in adult longevity, dauer formation, and egg laying. Using the simulation model, we analyzed virtual worms with some or all of these changes. This analysis suggests that defects in egg-laying and dauer formation are the key drivers of population dynamic changes displayed by the population of daf-2 mutants. This study establishes rigorously how specific traits of individual animals contribute to the emergent property of population dynamics.

</details>

## Plant biology

### [Prime editing validates the major functional variant of the flowering time gene Photoperiod-H1 in barley](https://www.biorxiv.org/content/10.64898/2026.11.30.770425v1)
*Liu, S.; Buchmann, G.; Rütjes, T. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.11.30.770425 v1 · relevance 0.14

- **In one sentence**: Using the PE5max prime-editing system, the authors introduced a single G-to-T change in barley's Ppd-H1 gene encoding G659W and show it reproduces the delayed flowering and reduced spike fertility of the natural ppd-H1 allele, implicating it as the major functional variant.
- **In plain words**: Barley varieties in European spring fields carry a natural version of a gene (Ppd-H1) that delays flowering and affects how the grain-bearing head develops and how well it sets seed. Several nearby genetic differences were suspected to cause these effects, so the researchers used a precise gene-editing tool to change just one letter of the DNA in a standard barley variety and see what happened. The edited plants showed the same delayed flowering and reduced fertility as the natural version, and they produced much less of the flowering signal gene FT1.
- **Why it matters**: It pins down one specific amino-acid change as the main cause of several linked traits in a crop, which matters for breeding barley for different climates. The text supports the claim for this one variety and conditions; whether the result generalises to other backgrounds is not shown in the abstract.
- **Background needed**: - Flowering time (photoperiod response): plants sense day length to decide when to flower; Ppd-H1 is a key regulator of this in barley.
- Haplotype/allele: a version of a gene, here the natural ppd-H1 version carrying several linked changes.
- Non-synonymous polymorphism: a DNA difference that changes the protein's amino acid; G659W swaps glycine for tryptophan within the CCT domain, a protein region that binds DNA or other proteins.
- Prime editing: a gene-editing method that rewrites a chosen DNA sequence without cutting both strands; PE5max is a particular, improved version.
- FT1 (florigen): a signal protein made in leaves that travels to the shoot apex to trigger flowering.
- Core clock genes: genes that keep a roughly 24-hour internal rhythm.
- Pleiotropic: one gene affecting several traits at once. · level: research-level

<details><summary>Original abstract</summary>

Prime editing enables to uncover the functional significance of natural genetic variation and harnessing it for crop improvement. The natural ppd-H1 haplotype of the barley photoperiod-response gene Ppd-H1 selected in European spring barley has pleiotropic effects on developmental timing, shoot and spike architecture, and stress susceptibility. Several linked non-synonymous polymorphisms have been proposed as the functional variants, but their individual contributions to these pleiotropic effects remain unresolved. In silico structural analyses suggested a natural glycine-to-tryptophan change (G659W) within the conserved CCT domain as a primary candidate for altering Ppd-H1 function. Using the PE5max prime-editing system, we introduced the corresponding G-to-T nucleotide substitution into a wild-type Ppd-H1 allele introgressed into the spring barley cultivar Golden Promise. The resulting Ppd-H1G659W line reconstituted the pleiotropic effects associated with the natural ppd-H1 variant, including delayed inflorescence development and flowering, and reduced spike fertility under both control and elevated temperatures. Ppd-H1G659W caused a strong downregulation of the florigen FLOWERING LOCUS T1 (FT1) but did not alter diurnal expression of core clock genes. Together, these findings provide direct experimental evidence that G659W is the major pleiotropic variant within the natural ppd-H1 allele and highlight the potential of prime editing in targeted allele transfer for crop improvement.

</details>

### [Genome-Wide Analysis Reveals an Immune-Response-Like Transcriptional Program in Aluminum-Exposed Arabidopsis thaliana Roots](https://www.biorxiv.org/content/10.64898/2026.11.30.770132v1)
*Zhang, L.; Bao, X.; Ding, Y. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.11.30.770132 v1 · relevance 0.12

- **In one sentence**: Reanalysis of two public Arabidopsis root RNA-seq datasets shows that aluminum exposure preferentially upregulates core defense/immune-response genes, with partial overlap to flg22 and abiotic stress transcriptional profiles.
- **In plain words**: Aluminum dissolved in soil can harm plant roots, especially in acidic soils. This paper re-examined existing gene-activity measurements from a model plant's roots exposed to aluminum for a few hours and found that many genes normally switched on by the plant's immune system were also switched on.
- **Why it matters**: It suggests aluminum stress may trigger part of the same defense program that plants use against microbes, which could matter for understanding how crops sense metal stress. The text is based only on reanalysis of existing data, so the functional meaning of the overlap is not established here.
- **Background needed**: - Arabidopsis thaliana: a small flowering plant widely used as a lab model.
- Aluminum (Al): a metal that becomes toxic to roots when soil is acidic.
- Transcriptomics / RNA-seq: measuring which genes are switched on (more RNA made) under a given condition.
- Immune response: plants detect microbial signals (elicitors such as flg22, a bacterial flagellum peptide) and switch on defense genes.
- Core immunity response (CIR) genes: a reference set of defense genes used for comparison.
- Gene Ontology (GO) analysis: a method for finding groups of genes with shared functions that are over-represented.
- Odds ratio: how much more likely a gene is to be upregulated in one group than another; values above 1 indicate enrichment.
- Hypoxia: low oxygen conditions; oxidative stress: damage from reactive oxygen molecules. · level: research-level

<details><summary>Original abstract</summary>

Previous transcriptomic studies of aluminum (Al) stress have largely focused on toxicity and tolerance, leaving its relationship with plant immune-response signatures poorly understood. We examined genome-wide transcriptional responses in two public Arabidopsis thaliana root RNA-sequencing datasets (25 {micro}M AlCl3 for 3 h and 10 {micro}M AlCl3 for 6 h). Gene Ontology analysis highlighted hypoxia- and defense-related responses at 3 h. Core defense/immune genes were preferentially upregulated in both datasets (odds ratios of 2.76 and 1.95), with enrichment persisting after expression stratification and exclusion of selected hypoxia- and oxidative-stress-associated genes. Immune-associated genes, including BIK1, PBL2, WRKY33, and CERK1, were significantly upregulated in both experiments. Among common elicitor-upregulated genes excluding core immunity response (CIR) members, 84.7% and 43.7% were upregulated, compared with 21.4% and 21.3% of genes outside these reference sets. Nine CIR genes were upregulated in both datasets, with no preferential upregulation relative to other common elicitor-responsive genes. Cross-stress comparisons revealed varying degrees of transcriptional similarity with elicitor and abiotic stress responses. The rapid stress response element (RSRE) was enriched among genes jointly upregulated by Al and flg22. Together, these findings reveal an immune-response-like transcriptional program in aluminum-exposed Arabidopsis roots.

</details>

## Bioengineering and synthetic biology

### [Dual-Enzyme Nanomotors Cross and Remodel the Vitreoretinal Interface to Support Intravitreal mRNA-LNP Delivery within the Retina](https://www.biorxiv.org/content/10.64898/2026.11.26.769474v1)
*Fraire, J. C.; Toulis, V.; de Clerck, K. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.11.26.769474 v1 · relevance 0.11

- **In one sentence**: Urease- and collagenase-co-functionalized biodegradable PLGA nanomotors that use urea as fuel are shown to cross and locally loosen the inner limiting membrane in bovine explants and mouse eyes, improving intravitreal delivery of mRNA-loaded lipid nanoparticles to inner retina.
- **In plain words**: The retina at the back of the eye is hard to reach with gene-delivery particles injected into the eye's gel-like interior, because a thin membrane (the inner limiting membrane) and the surrounding gel block them. This paper describes tiny biodegradable particles coated with two enzymes: one runs on urea, which lets them move, and the other breaks down collagen, the fibrous protein in that membrane. In lab tissue and mice, the particles crossed the membrane, made small gaps in it, and helped a carrier of green fluorescent protein genetic instructions reach the inner retina, with no widespread cell death or lasting damage reported after 30 days.
- **Why it matters**: Getting non-viral gene carriers into the retina without viral vectors is a long-standing challenge for treating eye diseases, so an approach that physically opens a route through the barrier is of interest. The text is a preprint-style abstract on early animal and tissue work, so its usefulness for patients is still uncertain; the claims rest on the reported short-term safety and transgene readouts.
- **Background needed**: - Intravitreal injection: delivering drugs or genes into the vitreous, the clear gel filling the eye's interior.
- Inner limiting membrane (ILM): a thin layer of collagen-rich tissue at the retina's surface that acts as a barrier.
- Retina and ganglion cell layer: light-sensing tissue at the back of the eye; ganglion cells are the inner neurons that send signals to the brain.
- mRNA-LNP: messenger RNA (genetic instructions) packaged in fatty lipid nanoparticles, the same general carrier type used in some mRNA vaccines.
- Non-viral delivery: getting genetic material into cells without using engineered viruses.
- Enzyme-powered nanomotor: a tiny particle that moves by catalyzing a chemical reaction; here urease converts urea, producing gas-like propulsion.
- Collagenase: an enzyme that breaks down collagen.
- PLGA: a biodegradable polymer already used in medical devices.
- Explants and mouse models: tissue removed from an animal and studied outside the body, and whole living mice used for testing. · level: research-level

<details><summary>Original abstract</summary>

Intravitreal delivery is an attractive route for retinal gene therapy, but the vitreous and inner limiting membrane restrict how non-viral vectors access and distribute cargo within the retina. Here we report biodegradable dual-enzyme PLGA nanomotors (Col/Ur NMs), co-functionalized with collagenase and urease, that act as active modulators of the vitreoretinal interface to support intravitreal mRNA-loaded lipid nanoparticle (LNP) delivery. NMs combine urease-dependent fuel responsiveness with collagenase-mediated matrix remodeling, enhancing transport in collagen-rich and vitreous environments. In the presence of urea, they displayed fuel-dependent motion and enhanced spreading in bovine vitreous explants. In bovine vitreoretinal explants, fuel-activated NMs accumulated at and crossed the inner limiting membrane (ILM), generating localized discontinuities of the barrier, whereas urease-only and collagenase-only systems failed to efficiently cross the barrier. In mouse, intravitreal administration resulted in nanomotor penetration beyond the ILM, without widespread acute cell death, progressive long-term inflammation, or measurable photoreceptor degeneration after 30 days. Co-administration with GFP mRNA-loaded LNPs preserved LNP stability and resulted in transgene expression in the inner retina and ganglion cell layer. These findings establish enzyme-powered NMs as active barrier-modulating adjuvants for spatially controlled intravitreal non-viral gene delivery.

</details>

### [Comparative Transcriptomic Analysis of a Kluyveromyces marxianus Chassis Expressing Heterologous Proteins with Different Expression Efficiencies](https://www.biorxiv.org/content/10.64898/2026.11.26.769105v1)
*zhao, w.; Ren, H.; Zhou, J. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.11.26.769105 v1 · relevance 0.06

- **In one sentence**: Transcriptomic comparison in an engineered Kluyveromyces marxianus yeast chassis expressing five heterologous proteins with different expression efficiencies, identifying candidate host genes (ILV2, LYS21, LAA1, MNN1) and pathways for rational chassis optimization.
- **In plain words**: Researchers used a yeast strain as a tiny factory to make useful proteins from other organisms. Some proteins were made well, others poorly, so the team compared the yeast's gene activity across these cases to see which host genes go along with good or bad production. They suggest that boosting certain amino-acid-making genes, keeping protein-building machinery running, and improving protein folding may help with hard-to-make proteins.
- **Why it matters**: Yeast hosts are used to manufacture food and pharmaceutical proteins, so knowing which host genes limit production could guide strain design. The text reports candidate targets only; whether engineering these genes actually improves yields is not shown in the summary.
- **Background needed**: - Recombinant protein: a protein made by a host cell after its DNA has been added to it.
- Chassis: a standard, engineered host organism used as a base for production.
- Kluyveromyces marxianus: a heat-tolerant yeast used in industrial biotechnology.
- Transcriptomics: measuring which genes are switched on, and how strongly, in cells (via their RNA).
- Soluble vs. insoluble: a soluble protein stays dissolved and folded in the cell; an insoluble one clumps up and is often not useful.
- Secretion: the cell exports the protein out of itself, which can make collection easier.
- Protein folding: the process by which a chain of amino acids takes its correct three-dimensional shape.
- Fed-batch cultivation: growing cells in a tank with nutrients added over time; g/L is grams of product per litre. · level: intermediate

<details><summary>Original abstract</summary>

Kluyveromyces marxianus (KM) is a promising host for recombinant protein production, yet host transcriptional responses associated with different protein expression efficiencies remain poorly understood. Here, we constructed an engineered KM chassis, FDHY232, by combining multiple expression-enhancing genetic traits and evaluated the production of five heterologous proteins. Human ferritin heavy chain achieved efficient intracellular soluble expression, reaching an estimated titer of 14.73 g/L in 5 L fed-batch cultivation. Feruloyl esterase and {beta}-lactoglobulin variant B were efficiently secreted, whereas bovine lysozyme and human lactoferrin were poorly expressed and predominantly accumulated in intracellular insoluble fractions. Comparative transcriptomic analysis identified 18 candidate genes associated with protein expression efficiency and 29 candidate features distinguishing efficient intracellular expression from secretion. ILV2 and LYS21 were consistently expressed at higher levels in the efficiently expressed protein group, whereas LAA1 and MNN1 were associated with efficient secretion. Functional enrichment analysis revealed negative enrichment of translation and amino acid biosynthesis pathways in the poorly expressed protein group and positive enrichment of protein folding in the efficient secretion subgroup. These findings suggest that enhancing amino acid biosynthesis through ILV2 and LYS21, maintaining translational capacity, and enhancing oxidative folding may improve the production of difficult-to-express proteins. This study provides insights into protein-dependent host transcriptional responses and potential engineering targets for rational chassis optimization in KM.

</details>

## Mathematical biology (arXiv)

### [What's in a contact? Limited contact time reshapes epidemics on networks](https://arxiv.org/abs/2612.00120)
*Akshara Aravinda, Ari S. Freedman, Ulrik Hvid et al.* · `q-bio.PE` · arXiv:2612.00120v1 · relevance 0.12

- **In one sentence**: Edge-based analysis of epidemics on contact networks shows that when total contact time does not scale with the number of contacts, scale-free social networks keep an epidemic threshold while sexual networks remain threshold-free, with the degree-time relation governing degree bias, transmission tree shape and epidemic curves.
- **In plain words**: The paper asks whether the standard way of modelling how diseases spread through social networks is right. Those models assume that a person with more contacts also spends proportionally more total time in contact with others. Using social and sexual contact data, the authors find this holds reasonably for sexual networks but is strongly violated for ordinary social contact.
- **Why it matters**: The classic result that epidemic thresholds vanish on scale-free networks is a well-known idea, and this work suggests it depends on how contact time is modelled, which matters for public health predictions. It may be of interest to researchers studying how infections spread through everyday social mixing, though the text alone does not show how broadly the findings apply.
- **Background needed**: - Contact network: a graph where people are points and contacts are links between them.
- Degree: the number of contacts a person has.
- Epidemic threshold: the transmission level below which an outbreak dies out instead of spreading widely.
- Scale-free network: a network where a few people have very many contacts and most have few.
- Edge-based framework: a modelling approach that tracks infection along individual links rather than along individuals.
- Degree-time relation: how total contact time grows (or fails to grow) with the number of contacts. · level: research-level

<details><summary>Original abstract</summary>

Models of epidemics on networks generally assume total contact time scales with degree. Examining social and sexual contact data, we find this holds for sexual networks but is strongly violated for social contact. Using an edge-based framework, we show that (scale-free) social contact networks retain an epidemic threshold - contradicting the classic result that thresholds vanish - while sexual networks remain threshold-free. The degree-time relation $\tau_k$ emerges as the central object governing degree bias, transmission tree topology and epidemic curve shape.

</details>

### [Vortex-Like Patterns in Coupled-Oscillator Networks and Neuronal Networks](https://arxiv.org/abs/2611.41630)
*Ram\'{o}n Nartallo-Kaluarachchi, David Beers, Elvira G. Guzm\'{a}n et al.* · `q-bio.NC` · arXiv:2611.41630v1 · relevance 0.07

- **In one sentence**: The paper introduces "Hodge vorticity," a vortex measure based on discrete Hodge theory that works on general undirected networks, and applies it to XY-model simulations and to brain-network and functional neuroimaging data.
- **In plain words**: Researchers often look for swirling, vortex-like activity in brain signals by treating the cortex as a flat grid of tiles, which does not match how brain regions are actually wired together. This paper offers a way to measure swirling patterns directly on a network of connected regions, without needing a grid. The authors test the method on simulated oscillators and brain networks, then on human brain imaging data.
- **Why it matters**: It offers a way to study brain dynamics on the network structure itself rather than on an idealized grid, which may matter for understanding how coordinated activity is organized. The reported finding that task-activated dynamics show more vortex-like activity and more complexity than resting state is the main application result, but the text gives limited detail on how robust it is, so its broader significance is still unclear.
- **Background needed**: - Coupled phase oscillators: units that each have a timing (phase) and influence their neighbours; used as simple models of brain activity.
- XY model: a standard physics model of such oscillators on a lattice; Monte-Carlo simulation is a computer method for sampling its states.
- Vortex: a whirlpool-like pattern in which phases rotate around a central point; a measure called vorticity quantifies how much rotation there is.
- Plaquette: a small closed loop of connections (a tile of a grid, or a cycle in a network).
- Discrete Hodge theory: a framework from topology that splits flows on a network into gradient, curl and harmonic parts, letting "rotation" be defined on any network.
- Hodge Laplacian and eigenmodes: matrices whose characteristic patterns (eigenmodes) decompose a signal; the text uses them to build a complexity measure.
- Functional neuroimaging: recordings of brain activity over time (e.g., fMRI); resting state means no task is performed. · level: research-level

<details><summary>Original abstract</summary>

The dynamics of brain networks include complex and coordinated spatiotemporal patterns, and it is thus common to model brain dynamics using coupled phase oscillators on networks. They provide an important lens to study vortex-like dynamics in the human brain. Approaches to identify vortices in neuronal dynamics have relied on a geometric picture of the brain, and they have approximated the cortex as a regular grid of plaquettes (i.e., the small regions of a regular lattice), rather than as a network of interconnected regions. The reason for this is that traditional approaches to identify vortices rely on a regular organization of plaquettes. In this paper, we introduce a framework that is based on discrete Hodge theory to identify and quantify the amount of vortex-like dynamics on networks with general undirected topologies. We evaluate our approach, in which we calculate a generalized notion of vorticity that we call \emph{Hodge vorticity}, using Monte-Carlo (MC) simulations of the XY model on a two-dimensional square lattice, MC simulations on structural brain networks of different sizes, and comparisons of} our results with a traditional vortex-identification approach. We then apply our vortex-identification approach to human functional neuroimaging data and provide evidence that task-activated dynamics have higher vorticities than the resting state. Finally, we expand the neuroimaging data in eigenmodes of a normalized Hodge Laplacian, and we use them to calculate a measure of the complexity of the dynamics. We thereby illustrate that task-activated vortex-like neuronal dynamics are more complex than resting-state neuronal dynamics.

</details>

## Epidemiology

### [Prescribing of glucagon-like peptide-1 receptor agonists for type 2 diabetes by severe mental illness status: a UK primary care cohort study, 2005-2025](https://www.medrxiv.org/content/10.64898/2026.11.27.26369133v1)
*Wu, S. M.; Picton, S.; Richards-Belle, A. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.11.27.26369133 v1 · relevance 0.06

- **In one sentence**: A UK primary care cohort study (2005–2025, Clinical Practice Research Datalink) describing GLP-1 receptor agonist prescribing for type 2 diabetes by severe mental illness status, including adjusted odds of initiation at each treatment intensification step by SMI subtype.
- **In plain words**: This study looks at whether people with serious mental illnesses, such as schizophrenia, bipolar disorder or severe depression, are given a newer diabetes drug class (GLP-1 receptor agonists, often used for weight loss as well as blood sugar control) as often as others with type 2 diabetes. Using UK GP records covering two decades, the researchers found that overall prescribing was higher in people with severe mental illness, but people with schizophrenia or other psychosis were less likely to be started on these drugs when a stronger treatment was needed. Over half of those who started the drug stopped at some point, and about 60% of those later restarted.
- **Why it matters**: People with serious mental illness already face higher rates of type 2 diabetes and heart-related risk, so uneven access to a drug that helps with both matters for fairness in care. The text does not show whether the gap reflects clinical choice, patient preference, or other factors, and it is an observational study, so it cannot establish cause.
- **Background needed**: - Type 2 diabetes: a long-term condition where the body does not control blood sugar well; treatment is usually added in steps (first-line, second-line, third-line) when blood sugar stays high.
- GLP-1 receptor agonists: a class of injected or tablet diabetes drugs that lower blood sugar and also cause weight loss.
- Severe mental illness (SMI): a diagnostic group that includes schizophrenia, other psychoses, bipolar disorder and severe depression.
- Clinical Practice Research Datalink (CPRD): a UK database of anonymised primary care (GP) records used for research.
- Odds ratio (OR): a measure comparing how likely an event is in one group versus another; OR above 1 means more likely, below 1 means less likely.
- Incident vs prevalent: "incident" means newly diagnosed cases; "prevalence" means the share of people with the drug at a given time.
- HbA1c: a blood test showing average blood sugar over about three months; mmol/mol is the UK unit. · level: research-level

<details><summary>Original abstract</summary>

Abstract Background: People diagnosed with severe mental illness (SMI) have higher rates of type 2 diabetes mellitus (T2DM), but GLP-1 receptor agonist (GLP-1RA) prescribing in this population remains poorly understood. Objective: To describe GLP-1RA prescribing for T2DM in UK primary care by SMI status. Methods: Using Clinical Practice Research Datalink data (2005-2025), we described GLP-1RA initiators, incidence, prevalence, treatment-pathway position, discontinuation and prescribing continuity. Among adults with incident T2DM, logistic regression compared receipt of a GLP-1RA versus another antidiabetic at each treatment intensification, by SMI status. Findings: Among 1,145,907 adults with incident T2DM, 320,751 (27.9%) had SMI and 102,041 (8.9%) initiated GLP-1RAs. Initiators had high metabolic burden (median HbA1c 71 mmol/mol, BMI 36.5 kg/m2). Although crude prescribing was higher in SMI overall, associations differed by subtype. At third-line intensification, adjusted odds of GLP-1RA initiation were higher in severe depression (OR 1.16, 95% CI 1.13-1.20) but lower in schizophrenia (OR 0.72, 95% CI 0.62-0.84) and other psychosis (OR 0.82, 95% CI 0.69-0.96), compared to no SMI. Over half discontinued after initiation, around 60% of whom later restarted. Prescribing continuity was highest in bipolar disorder and schizophrenia. Conclusions: Higher overall prescribing in SMI masked lower GLP-1RA initiation among people with schizophrenia or other psychosis despite substantial cardiometabolic risk. Clinical implications: Services should routinely assess GLP-1RA eligibility in people with SMI, particularly those with psychotic disorders, and monitor prescribing across SMI subtypes as eligibility expands. Shared protocols across primary care, diabetes and mental health services may support equitable initiation and sustained treatment.

</details>

### [Within-Visit Blood Pressure Change Is Mostly State Variation and Does Not Improve Prediction of Hypertension Beyond Blood Pressure Level: A Prospective Cohort Analysis in UK Biobank](https://www.medrxiv.org/content/10.64898/2026.11.28.26369193v1)
*xu, b.; Li, Q.; Yang, T. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.11.28.26369193 v1 · relevance 0.04

- **In one sentence**: Re-analysis in UK Biobank finds that the difference between two consecutive clinic systolic blood pressure readings is mostly within-person noise, and its link to new hypertension is largely explained by blood pressure level and adds no predictive value.
- **In plain words**: Blood pressure is often measured twice in a clinic visit, and an earlier study suggested that how much the two readings differ can predict who later develops high blood pressure. This paper re-checks that claim using the UK Biobank cohort of several hundred thousand people. The authors found the difference is mostly random variation from one moment to the next rather than a stable personal trait, and that its apparent predictive link mostly disappears once the overall blood pressure level is accounted for.
- **Why it matters**: It matters for how clinicians and researchers interpret routine repeat blood pressure readings, and for whether a within-visit "reactivity" measure should be used to flag risk. The paper's conclusions are limited to this two-reading setup, as the authors themselves state.
- **Background needed**: - Systolic blood pressure (SBP): the top number in a blood pressure reading, measured in mmHg.
- Hypertension: persistently high blood pressure, a major risk factor for heart disease and stroke.
- UK Biobank: a large UK cohort study following participants over time, with repeated measurements.
- Prospective cohort: people are followed forward in time to see who develops a condition.
- Hazard ratio (HR): how much faster or slower an event occurs in one group compared with another; 1.20 means about 20% higher rate.
- Intraclass correlation (ICC): the share of variation that is stable between people across repeat measures; values near 0 mean mostly random fluctuation, near 1 mean mostly stable.
- C statistic: a measure of how well a model separates people who will and will not develop a condition; a change under 0.0001 is negligible.
- Pre-specified analysis: the analysis plan was written before looking at the data, with later changes labelled as amendments or post hoc. · level: research-level

<details><summary>Original abstract</summary>

Background: A UK Biobank study reported that the difference between 2 consecutive clinic systolic blood pressure (BP) readings predicts new-onset hypertension independently of BP level. Whether it is a stable trait, or survives appropriate BP adjustment, is unknown. Methods: In this prospective cohort, following a protocol written before analysis (pre-specified gate; robustness analyses as pre-run amendments; later analyses post hoc), we estimated the intraclass correlation (ICC) across visits of ?SBP, the systolic change from reading 1 to 2 (gate, ICC ?0.10), reproduced the published association with incident hypertension, decomposed it by BP adjustment including BP from another visit, and assessed added predictive value. Results: Among 39,699 participants remeasured a median 9.4 years later, the ICC of ?SBP was 0.054 (95% CI, 0.043?0.064; 0.11 [0.09?0.13] extrapolated to zero interval), versus 0.56?0.68 for mean SBP. Among 409,437 participants (97,447 events), the top-versus-bottom-quartile hazard ratio (HR) for |?SBP| was 1.20 (1.18?1.22) without BP (published, 1.19); 1.20 with the original lower-reading adjustment; and 1.02 (1.00?1.04) with mean BP. With BP from a later visit, the pooled HR was 1.00 (0.92?1.09). Adjusting for reading 1 or 2 alone gave 0.87?0.94 and 1.08?1.12, reproduced by a no-effect simulation. A residual association with a later-visit baseline (HR 1.10?1.16) persisted after stricter exclusions. Adding |?SBP| changed the C statistic by <0.0001. Conclusions: The 2-reading difference is mostly within-person variation; its association with hypertension is mostly explained by BP level and adds no predictive value. Within this 2-reading paradigm it should not mark reactivity or hypertension risk.

</details>

## Infectious diseases

### [Pilot long-read amplicon sequencing of clinical malaria infections from the R21/Matrix-M Phase III vaccine trial](https://www.medrxiv.org/content/10.64898/2026.11.24.26368765v1)
*Jennings, L. J.; Forster, A. J.; Docker, J. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.11.24.26368765 v1 · relevance 0.08

- **In one sentence**: A pilot study applies a long-read amplicon sequencing panel (adapted from NOMADS to the PacBio platform) to dried blood spot DNA from 319 children in the R21/Matrix-M Phase III malaria vaccine trial, profiling the PfCSP gene and nine other P. falciparum loci for haplotypes and polyclonality.
- **In plain words**: Malaria vaccines now in use target a protein on the malaria parasite, and there is concern the parasite could evolve versions that the vaccine no longer recognises. This pilot project sequenced the relevant parasite genes from small blood samples taken from children in a large vaccine trial in Burkina Faso, Mali and Kenya. The team found that about half the infections contained more than one parasite strain, and that the common versions of the target gene varied a great deal, but the small pilot could not show whether vaccinated and unvaccinated children carried different parasite versions.
- **Why it matters**: Tracking whether parasites change in response to vaccination is important for judging how long liver-stage malaria vaccines will keep working as they are rolled out across sub-Saharan Africa. The paper's main value is as a method and a baseline dataset; the authors state that the methods are now being applied to more than 4,500 trial timepoints, but the pilot itself cannot say whether vaccine escape is happening.
- **Background needed**: - Malaria is caused by Plasmodium falciparum parasites, spread by mosquitoes.
- R21/Matrix-M is a malaria vaccine that targets the circumsporozoite protein (CSP), the parasite protein coated on its surface at the earliest stage of infection.
- Vaccine escape means the parasite changing its genetic code so the vaccine's target no longer matches well enough to be recognised.
- Amplicon sequencing copies specific chunks of DNA so they can be read; long-read sequencing reads long stretches in one piece, which keeps linked variants together.
- Haplotype: a combination of variants that sit together on the same DNA strand.
- Polyclonal infection: an infection containing more than one distinct parasite strain.
- Dried blood spots: small dried samples of blood on paper, commonly stored from clinical studies.
- Antimalarial resistance markers: genetic changes linked to drugs failing; the paper also reports these. · level: research-level

<details><summary>Original abstract</summary>

With the rollout of effective liver-stage vaccines against Plasmodium falciparum (P. falciparum) malaria across sub-Saharan Africa, a major concern is that parasite populations might evolve genetic forms of vaccine resistance. Here, we describe a pilot project to sequence the PfCSP gene, which encodes the major immunological target of the currently approved vaccines, and nine other gene regions in infections of children in the R21/Matrix-M vaccine Phase III trial. Our approach uses DNA extracted from study dried blood spots, and adapts the recently-developed NOMADS long-read amplicon panel to the PacBio platform. We develop a pipeline to call full-length amino acid sequences and infer polyclonality, and apply this to a single clinical infection from each of 319 children recruited at age 5-17 months, from four study sites in Burkina Faso, Mali, and Kenya. Approximately half of these infections are inferred to be polyclonal; we observed lower levels of polyclonality in infections of R21-vaccinated individuals, and in individuals who experienced fewer episodes in the year following vaccination. At CSP, we find that no study haplotype perfectly matches the full CSP reference coding sequence, and only 8% fully match the vaccine-encoded C-terminal sequence. The majority of haplotype variation was observed in the central NANP/NVDP repeat (37-46 repeats), in the Th2R and Th3R epitope regions, and at a common 19-residue deletion variant. No major differences in variant frequencies were observed between R21-vaccinated and control participants, but we caution that these pilot data are not sufficiently powered to detect plausible true vaccine escape effects. Our data provide a new resource of P. falciparum haplotype data across CSP and multiple other loci in these populations, and we illustrate this by analysing antimalarial resistance profiles in detail. The methods described here are now being applied across more than 4,500 trial timepoints in the R21/Matrix-M Phase III study.

</details>

### [Active case finding detects earlier-stage tuberculosis among hard-to-reach people who smoke drugs](https://www.medrxiv.org/content/10.64898/2026.11.28.26369140v1)
*Niemand, N.; Bouton, T.; Malatesta, S. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.11.28.26369140 v1 · relevance 0.04

- **In one sentence**: A South African observational comparison of tuberculosis (TB) cases among people who smoke drugs, finding that active case finding via peer recruitment detected cases with less smear-positive disease, slower culture growth, and less lung involvement than passive self-referral.
- **In plain words**: This study looks at how tuberculosis, a lung infection spread through the air, is found in people who smoke drugs and are hard to reach through normal clinic visits. Researchers compared 188 confirmed TB cases in Worcester, South Africa: 134 people who came forward on their own and 54 found by peer recruitment, where participants referred people they knew. The peer-found group tended to be at an earlier stage of illness and to have more contact with prison and less schooling.
- **Why it matters**: Finding TB earlier, before it spreads, matters for controlling it in groups who rarely reach clinics. The text suggests this approach could reach people who would otherwise delay care, but it is a single-site comparison of 188 cases, so how well the results generalise to other places is not shown.
- **Background needed**: - Tuberculosis (TB) is a bacterial lung infection that spreads through the air when people cough.
- "Passive case finding" means waiting for people with symptoms to come to a clinic; "active case finding" means going out to look for cases, here via peer referral.
- "Smear positive" means a sputum sample shows many bacteria under a microscope, which usually signals more infectious disease.
- "Culture time-to-positivity" is how many days bacteria take to grow in a lab sample; longer times usually mean fewer bacteria.
- "Adjusted odds ratio" compares the chance of a characteristic between groups after accounting for other factors; values above 1 mean higher odds, below 1 lower odds.
- Respondent-driven recruitment uses participants' social networks to reach more people. · level: intermediate

<details><summary>Original abstract</summary>

Introduction Early identification and treatment of tuberculosis (TB) disease are critical to reducing community transmission and improving outcomes. Methods We compared characteristics of people who smoke drugs (PWSD) with microbiologically confirmed TB (N=188) in Worcester South Africa: diagnosed through passive case finding (PCF; self-referral, N=134) or active case finding (ACF; respondent-driven peer recruitment, N=54). Descriptive statistics and adjusted regression models compared participant characteristics, smear grade, culture time-to-positivity (TTP), and radiographic disease burden by approach. Results Participants were predominantly male (N=151, 80.3%), unemployed (N=156, 83.0%), and previously imprisoned (N=115, 61.2%). Compared with PCF, ACF participants were more likely to have a history of imprisonment (adjusted odds ratio [aOR] 7.94, 95%CI 2.97, 21.33), have less education (aOR 0.35, 95%CI 0.16, 0.75), and were less underweight (aOR 0.34, 95%CI 0.16, 0.73). ACF participants were 88% less likely smear positive (aOR 0.12, 95%CI 0.05, 0.28, p<0.01), had 1.43 days longer culture TTP (exp[beta] 1.43, 95%CI 1.21,1.7, p<0.01), and 39% lower percent lung involvement (beta -0.39, 95%CI -0.73,-0.04, p=0.03). Conclusion ACF can identify early, subclinical TB among vulnerable populations such as PWSD, who might otherwise delay care. By reaching different subpopulations and earlier than PCF, ACF could reduce transmission among hard-to-reach groups.

</details>

## Public and global health

### [Factors influencing outbreak and routine vaccination in Nigeria: a qualitative comparative study of adult COVID-19 and childhood measles and malaria programs](https://www.medrxiv.org/content/10.64898/2026.11.27.26369149v1)
*Ojumu, A.; Seale, A. C.; Fayehun, O. et al.* · `public and global health` · medRxiv doi:10.64898/2026.11.27.26369149 v1 · relevance 0.07

- **In one sentence**: A qualitative study of 132 participants in three Nigerian states, using focus groups and interviews analysed through the socio-ecological model, examines factors shaping adult COVID-19 vaccination, childhood measles vaccination, and anticipated childhood malaria vaccination.
- **In plain words**: The paper looks at why vaccination programs in Nigeria went the way they did: a COVID-19 shot for adults, routine measles shots for children, and a malaria vaccine that was not yet rolled out. The researchers held eight group discussions and 53 one-on-one interviews with 132 people across three states. They found that factors such as health-clinic readiness, political support, and people's personal doubts about a specific vaccine affected uptake in different ways for each program.
- **Why it matters**: Many lower- and middle-income countries have limited evidence on newer vaccine programs, so this adds local perspective to the question of whether lessons from one program carry over to another. The authors state that approaches effective for one program may not transfer without modification; the text does not show how well the findings generalise beyond the three study states.
- **Background needed**: - Socio-ecological model: a framework that organises influences on behaviour into levels, from the individual and family up to community, health system, and national policy.
- Qualitative study: research that gathers people's experiences and views through conversations rather than counting outcomes.
- Focus group discussion: a guided conversation with several people at once.
- Thematic analysis: grouping recurring ideas in the transcripts into themes.
- Vaccine hesitancy: delay or refusal of a vaccine despite it being available, which can be specific to one vaccine.
- Routine versus outbreak-response vaccination: ongoing childhood schedules versus emergency campaigns during a crisis such as COVID-19.
- Measles and malaria: measles is a preventable childhood viral disease; malaria is a parasite-borne disease for which a childhood vaccine is being introduced in some African countries. · level: intermediate

<details><summary>Original abstract</summary>

Evidence on factors influencing implementation and uptake of specific, less-established adult and childhood vaccination programs in LMICs, including Nigeria, is limited. We explored factors influencing implementation and uptake of COVID-19 vaccination for adults, and measles and malaria vaccination for children in Nigeria. We conducted eight focus group discussions and 53 interviews with 132 purposively selected participants across three Nigerian states. Data were analyzed using inductive thematic analysis and subsequently mapped to the socio-ecological model. Factors operated across individual, interpersonal, community, health-system, and policy levels. Some were crosscutting; others were program-specific. Health systems readiness for vaccine delivery and program adaptations influenced the implementation of adult and childhood vaccination. Adaptive service delivery and high-level political commitment shaped the COVID-19 vaccination effort. Vaccine-specific hesitancy emerged among individuals who vaccinated their children against measles but declined COVID-19 vaccination. Additional vaccination touchpoints posed challenges for childhood programs. For prospective malaria vaccination, participants anticipated caregiver interest alongside concerns about completing the dosing schedule. Findings underscore the need to tailor communication and delivery strategies to vaccination programs and contexts. Shared implementation challenges suggest opportunities to strengthen delivery capabilities across routine and outbreak-response vaccination, without assuming that approaches effective for one program will be transferable without modification.

</details>

### [Utilization profile and diagnostic completeness in a hospital emergency service in Medio Paraiba Fluminense, Brazil: an observational study from 2023 to 2025](https://www.medrxiv.org/content/10.64898/2026.11.26.26368978v1)
*Soares, A. R. d. S.; Cardoso, T. S. S.; Lessa, Y. A. et al.* · `public and global health` · medRxiv doi:10.64898/2026.11.26.26368978 v1 · relevance 0.05

- **In one sentence**: A single-center observational study of 175,004 emergency visits (2023–2025) at a tertiary hospital in Barra Mansa, Brazil, linking low-complexity demand, Manchester-protocol triage, geographic mapping of nearby Basic Health Units, and a 24.33% medical record incompleteness rate.
- **In plain words**: This paper looks at a hospital emergency room in a city in Brazil. It finds that about two-thirds of visits were for non-urgent problems that could often be handled in local clinics, and that roughly one in four patient records was incomplete, mostly for less serious visits. The authors link these two problems and argue that the overload makes health information less reliable for tracking disease and planning services.
- **Why it matters**: Crowded emergency rooms and gaps in patient records affect how well public health data can be trusted, which matters for surveillance and planning. The text does not show how well the single-hospital findings generalize, and the causal claim that overload directly produces incomplete records is stated more strongly than a descriptive, single-center design can fully establish.
- **Background needed**: - Emergency services: hospital departments for urgent care, which in Brazil are often used for non-urgent needs.
- Primary Health Care (Atenção Primária): community clinics (Basic Health Units) meant to handle routine and low-complexity care first.
- Manchester protocol: a standard triage system that sorts patients by urgency, usually into colour-coded levels.
- Low-complexity cases: visits for problems that do not need intensive hospital treatment.
- Medical record incompleteness: patient charts missing required information, which weakens later data analysis.
- Geoprocessing: mapping locations to see how facilities are spatially distributed.
- Epidemiological surveillance: systematic tracking of disease and health events to guide public response.
- Observational, descriptive study: observes and summarizes real-world data without intervening or randomizing; it can show associations but not prove cause. · level: intermediate

<details><summary>Original abstract</summary>

High demand for low-complexity care in emergency services reflects structural and operational failures in Primary Health Care, incomplete medical records. This article measures the impact of care overload on the rate of medical record incompleteness in a tertiary reference hospital complex. This is a single-center, observational, descriptive, and analytical study of emergency visits conducted between 2023 and 2025 at Santa Casa de Misericordia in Barra Mansa, RJ, utilizing the Manchester protocol, geoprocessing, and descriptive/analytical statistics. Out of 175,004 total admissions, low-complexity cases accounted for 67.85% of the demand, and georeferencing demonstrated a strong concentration of Basic Health Units in the immediate surroundings of the hospital, exacerbated by a lack of extended-hours care coverage, alongside an alarming medical record incompleteness rate of 24.33%, which was concentrated in lower-severity visits. The study demonstrates that saturation by low- complexity demands and the high rate of incomplete records reflect a direct consequence of the inversion of care flow. This overload degrades the quality of health information, creating critical gaps for epidemiological surveillance and public management.

</details>

## Psychiatry and neurology

### [Incremental value of routine blood markers for cognitive screening in Parkinson's disease: a cross-cohort evaluation](https://www.medrxiv.org/content/10.64898/2026.11.30.26369257v1)
*Wang, J.; Chen, Y.; Xia, K.* · `neurology` · medRxiv doi:10.64898/2026.11.30.26369257 v1 · relevance 0.12

- **In one sentence**: A cross-cohort evaluation finds that adding routine blood markers to basic clinical predictors gave no consistent gain in discriminating cognitively impaired from unimpaired Parkinson's patients across six machine-learning algorithms, with external calibration varying widely.
- **In plain words**: Researchers asked whether cheap, routine blood tests could help flag which people with Parkinson's disease have thinking and memory problems, beyond what is already known such as age and basic clinical information. They built many prediction models on one large research cohort, tested them internally, and then checked them on a separate cohort from Luoyang. Overall, the blood tests did not reliably improve the models, and in the outside cohort they often made predictions worse.
- **Why it matters**: Cognitive decline is common and easy to miss in Parkinson's, so a low-cost blood-based screen would be useful if it worked. The paper is a useful caution: an added marker can look promising in one dataset yet fail to add value, or distort probability estimates, when tested elsewhere.
- **Background needed**: - Parkinson's disease is a movement disorder that often also affects thinking and memory.
- Cognitive impairment here was defined by a low score on the Montreal Cognitive Assessment (under 26) or a positive answer on an MDS-UPDRS item about cognitive problems.
- AUROC (area under the receiver operating characteristic curve) measures how well a model separates impaired from unimpaired people; 0.5 is chance and 1.0 is perfect.
- Brier error and calibration measure whether predicted probabilities match actual rates; a well-calibrated model's risk estimates are trustworthy in absolute terms.
- Models were compared across three predictor sets: age only, five basic predictors, and those plus 21 blood-based predictors.
- Bootstrapping means repeatedly resampling the data to estimate how uncertain a difference is; a confidence interval that includes zero means no clear difference.
- Training used automated hyperparameter tuning (tree-structured Parzen estimator) across six algorithms, including logistic regression, random forest, XGBoost, and neural networks. · level: research-level

<details><summary>Original abstract</summary>

Background: Routine blood markers are accessible candidates for cognitive screening in Parkinson's disease (PD), but their added value beyond basic information may depend on algorithm and cohort. Methods: Models used 969 Parkinson's Progression Markers Initiative training participants, 416 internal-test participants, and 197 Luoyang PD cohort external-validation participants. Positivity required Montreal Cognitive Assessment <26 or Movement Disorder Society-sponsored revision of the Unified Parkinson's Disease Rating Scale (MDS-UPDRS) I cognitive-impairment item score [&ge;]1, with both observed. Six algorithms were crossed with age alone (Age-only set), five basic predictors (Basic set), and 21 basic and blood predictors (Full set), yielding 18 strategies. Each used 100 training-only tree-structured Parzen estimator trials. Full set minus Basic set differences used 2,000 paired outcome-stratified participant bootstrap samples. Results: Internally, area under the receiver operating characteristic curve (AUROC) across algorithms was 0.540-0.560 for Age-only set, 0.549-0.588 for Basic set, and 0.513-0.581 for Full set, with all internal Full set minus Basic set intervals including zero. Externally, Full set had lower AUROC point estimates (0.607-0.687) than Basic set (0.701-0.728) and Age-only set (0.693-0.724) across all six algorithms. Difference intervals excluded zero for logistic regression (LR; -0.064, 95% confidence interval -0.124 to -0.004), support vector machine, XGBoost, and neural network. External Brier error decreased in LR, random forest, and CatBoost, increased in XGBoost and neural network, and was uncertain in support vector machine. External probability calibration was uneven across strategies, with LR slopes of 1.193-4.181 and compressed XGBoost probabilities. Conclusions: The routine blood panel showed no consistent discrimination increment beyond basic information across six algorithms, while probability-error changes were algorithm-dependent and external calibration varied widely. Within-algorithm predictor-set comparisons and calibration assessment are needed before inferring screening value from routine-marker models.

</details>

### [Does Nucleus Basalis-Network Functional Connectivity Explain Cognition in Parkinson's Disease Beyond Structural and Free-Water Imaging?](https://www.medrxiv.org/content/10.64898/2026.11.28.26369194v1)
*Negida, A.; Zaman, A.; Wyman-Chick, K. A. et al.* · `neurology` · medRxiv doi:10.64898/2026.11.28.26369194 v1 · relevance 0.10

- **In one sentence**: Cross-sectional study of 81 Parkinson's patients (normal cognition, mild cognitive impairment, or dementia) testing whether functional connectivity of the nucleus basalis of Meynert (Ch4) adds explanatory value to its gray-matter density and free-water measures for global cognition.
- **In plain words**: The study looks at a small, deep brain region that supplies chemical messengers to the cortex, and asks whether how it "talks" with other brain networks in Parkinson's disease helps explain thinking ability. The researchers scanned 81 patients grouped by cognitive status and compared connectivity across 12 brain networks. They found that connectivity with the salience, action-mode and language networks was lower as cognition worsened, and that salience-network connectivity added explanatory power beyond structural scan measures.
- **Why it matters**: It suggests that functional MRI of this region may capture cognitive impairment in Parkinson's better than structural measures alone, which could matter for tracking decline. The text does not show clinical use, and the small sample (10 with dementia, 16 controls used only as a reference) and cross-sectional design limit how far the findings can be generalized.
- **Background needed**: - Parkinson's disease is a movement disorder that often also affects thinking and memory.
- The nucleus basalis of Meynert (Ch4) is a small region at the base of the brain that sends acetylcholine, a chemical messenger, to the cortex; it supports attention and executive functions.
- Gray-matter density (from structural MRI) reflects how much nerve-cell tissue is present; free water is a diffusion MRI measure of fluid-like tissue, often read as a sign of tissue loss.
- Functional connectivity measures how strongly activity in one region co-varies with activity in others over time, using resting-state MRI.
- Brain networks such as the salience network (detecting important events) and the action-mode network (controlling goal-directed action) are groups of regions that work together.
- Linear regression tests how one measure relates to another; adjusting for variables (age, sex, head motion, education) removes their influence.
- Cross-validation checks whether a model's gain in explained variance holds on held-out data. · level: research-level

<details><summary>Original abstract</summary>

Background: The nucleus basalis of Meynert (Ch4) supplies most cortical cholinergic innervation, including regions supporting attention and executive functions. Previous studies linked lower Ch4 gray-matter density (GMD) and higher free water (FW) to cognitive impairment in Parkinson's disease (PD), but the added value of Ch4 functional connectivity (FC) remains unclear. Objectives: To map Ch4 FC across PD cognitive groups and test whether FC adds to Ch4 GMD and FW in explaining differences in global cognition. Methods: This cross-sectional study included 81 PD participants (37 with normal cognition, 34 with mild cognitive impairment, 10 with dementia); 16 healthy controls served as a descriptive reference. We averaged Ch4 seed-to-voxel FC within 12 brain networks. We tested FC trends across cognitive groups using linear regression with robust standard errors, adjusted for age, sex, and head motion. Models of FC and global cognition (one per network) were further adjusted for education, Ch4 GMD, and Ch4 FW. Results: Ch4 FC with the salience, action-mode, and language networks was lower across the PD cognitive spectrum (q <= 0.034). Higher Ch4-salience FC was associated with better global cognition after adjustment for Ch4 GMD and FW (0.30 per SD; 95% CI 0.13 to 0.47; p < 0.001) and explained 9.2 percentage points more variance (R-squared 0.385 to 0.477; 9.5 points in cross-validation). Conclusions: Ch4-salience FC complemented Ch4 GMD and FW in explaining global cognition. Combining Ch4 functional and structural MRI may better characterize cognitive impairment in PD than structure alone.

</details>

## Oncology

### [Machine-learning inference of alternative lengthening of telomeres (ALT) from tumor sequencing defines the pan-cancer ALT landscape](https://www.medrxiv.org/content/10.64898/2026.11.30.26369337v1)
*Sahay, H.; Koyyalagunta, D.; Rex, M. et al.* · `oncology` · medRxiv doi:10.64898/2026.11.30.26369337 v1 · relevance 0.06

- **In one sentence**: A machine-learning classifier trained on off-target reads from the MSK-IMPACT clinical sequencing panel, benchmarked against C-circle assays, is used to map alternative lengthening of telomeres (ALT) across 78,709 tumors from 81 cancer types.
- **In plain words**: Some cancer cells keep their chromosome caps (telomeres) from wearing down by a backup method called ALT, rather than the usual enzyme telomerase. Doctors have had no easy, routine test for ALT, so this study built a computer model that estimates it from genetic data already collected during standard tumor sequencing. The authors used it to survey tens of thousands of tumors and report that ALT prevalence differs widely between cancer types.
- **Why it matters**: If the approach holds up, ALT could be flagged in routine tumor testing, which may help identify patients for ALT-targeted treatments that are still being developed. The text does not show how well the predictions perform against independent clinical outcomes, so the clinical value remains to be confirmed.
- **Background needed**: - Telomeres are protective caps at the ends of chromosomes that shorten as cells divide.
- Most cancers maintain telomeres with the enzyme telomerase; roughly 10-15% use ALT instead.
- C-circles are small circular DNA fragments that are a laboratory marker of ALT activity; they were used here as the reference for training the model.
- ATRX and DAXX are genes whose mutations have been used as imperfect stand-ins for ALT; the paper reports they misclassify ALT in both directions.
- Off-target reads are DNA fragments captured incidentally by a sequencing panel designed for other genes.
- RB1 is a tumor suppressor gene; its loss was associated with ALT in this study.
- A pan-cancer analysis looks across many cancer types at once. · level: research-level

<details><summary>Original abstract</summary>

Alternative lengthening of telomeres (ALT) sustains replicative immortality in 10-15% of cancers, yet clinical detection remains limited by the lack of scalable assays and unreliable ATRX/DAXX genetic surrogates. We developed a machine learning classifier using off-target reads from the FDA-authorized MSK-IMPACT sequencing panel, trained against C-circle measurements, and mapped ALT across 78,709 tumors representing 81 cancer types. Predicted ALT prevalence varied by more than 40-fold across lineages, revealing previously unrecognized ALT-positive subsets in cancers traditionally considered ALT-negative. ATRX/DAXX genotype misclassified ALT in both directions, while ATRX helicase-domain missense variants emerged as an ALT-permissive class beyond truncation mutations. ALT was associated with RB1 loss, genomic instability, and lineage-specific patterns of metastasis and clinical outcome. This pan-cancer atlas establishes a scalable approach to identify ALT in routine tumor sequencing, enabling patient stratification for ALT-targeted therapies while providing a resource to study the genetic determinants and biology of this telomere maintenance mechanism.

</details>

## Health informatics and medical AI

### [LUMEN: Longitudinal Unified Multimodal Foundation Learning with Explainable Integration across Imaging, Wearables, and Genomics](https://www.medrxiv.org/content/10.64898/2026.11.28.26368093v1)
*Liu, R.; Zhang, D.; Wang, Y.* · `health informatics` · medRxiv doi:10.64898/2026.11.28.26368093 v1 · relevance 0.04

- **In one sentence**: LUMEN is a longitudinal multimodal foundation-learning framework that pretrains separate encoders for structural MRI, resting-state connectivity, BOLD time series, wearables, and genomics, then fuses repeated visits across modalities to forecast later health and developmental outcomes in ABCD Study participants.
- **In plain words**: Researchers built a computer model that combines brain scans, wearable device readings, and genetic data collected over several visits, so that it can handle people who are missing some of these measurements. Using data from about 11,865 adolescents in a long-running US study, they tested whether earlier information could predict later body mass index, thinking ability, emotional and behavior symptoms, and starting substance use. The combined model did best on most of these outcomes, for example on general cognitive ability and substance-use initiation, though the reported scores are modest.
- **Why it matters**: Work like this tries to make use of many kinds of health data at once, which matters for studying how development and health change over time. The text reports attribution and missing-data analyses meant to make predictions easier to interpret, but it does not show clinical use, and the reported accuracy values (for example R² of 0.276 for cognition) suggest the predictions are far from perfect.
- **Background needed**: - Foundation model: a large model first trained on broad data, then reused for specific prediction tasks.
- Encoder: the part of a model that turns raw data (a brain scan, a gene profile) into a compact set of numbers.
- Multimodal: using several different types of data together.
- Longitudinal: data collected repeatedly from the same people over time.
- Structural MRI: a brain scan showing brain anatomy. Resting-state functional connectivity and BOLD time series: measures of how brain regions communicate and fluctuate over time, taken from functional MRI.
- Genome-wide variation: differences in DNA across the genome, used as predictors.
- R²: share of outcome variation a model explains (0 means none, 1 means all).
- AUROC: a 0.5-to-1 score for how well a model ranks cases above non-cases; 0.5 is chance.
- Shapley attribution: a method for estimating how much each input contributed to a prediction.
- ABCD Study: a large US study following children and adolescents over time. · level: research-level

<details><summary>Original abstract</summary>

Multimodal biomedical data provide complementary information about human health and development, but longitudinal integration remains challenging when modalities differ in structure, are acquired at irregular visits, and are incompletely observed. We introduce LUMEN, a longitudinal unified multimodal foundation learning framework that integrates imaging, wearable, and genomic data. Modality-specific encoders are first pretrained for structural MRI, resting-state functional connectivity, BOLD time series, wearable measurements, and genome-wide variation, enabling each modality to retain its native spatial, temporal, or genomic structure. The learned representations are subsequently integrated through a longitudinal multimodal fusion module that summarizes available visits within each modality and fuses information across modalities under incomplete observations. We pretrained and evaluated LUMEN using longitudinal data from 11,865 participants in the Adolescent Brain Cognitive Development Study, with additional lifespan neuroimaging data used for modality-specific pretraining. Prospective prediction was evaluated for body mass index, general cognitive ability, internalizing symptoms, externalizing symptoms, and substance-use initiation. LUMEN was evaluated for prospective forecasting of later outcomes from earlier longitudinal multimodal observations. Compared with matched single-modality models and existing foundation-model baselines, multimodal LUMEN achieved the strongest performance for most outcomes, including general cognitive ability ($R^2=0.276$) and substance-use initiation (AUROC $=0.617$). For BMI, the LUMEN structural MRI encoder achieved the best performance ($R^2=0.378$). Exact Shapley attribution, leave-one-modality-out analysis, and demographic and socioeconomic sensitivity analyses further characterized modality contributions, robustness to missing inputs, and predictive information beyond measured covariates. We provides a unified longitudinal representation across imaging, wearable, and genomic data while accommodating incomplete modality and visit availability. Its combination of prospective prediction, modality attribution, missing-modality evaluation, and covariate-adjusted sensitivity analysis enables both predictive and interpretable assessment of heterogeneous longitudinal biomedical data.

</details>

### [Event-Proximity Organ Clocks in Humans Link Multi-organ Biology to Disease and Mortality](https://www.medrxiv.org/content/10.64898/2026.11.25.26369010v1)
*WEN, J.; Chen, Y.; Song, Z. et al.* · `health informatics` · medRxiv doi:10.64898/2026.11.25.26369010 v1 · relevance 0.03

- **In one sentence**: The paper introduces EPOCH, a framework that trains organ- and omics-specific "clocks" on imaging, proteomic and metabolomic data to estimate how close a person is to future disease onset or death, and compares them with conventional biological aging clocks.
- **In plain words**: Researchers wanted a body "clock" that tracks how near a person is to a bad health event, such as dying or developing a disease, rather than just how far they have aged from their birth year. They built clocks for individual organs using scan images, blood-protein and metabolite measurements, and reported that these clocks predicted future disease better than standard aging clocks in the text's account. The abstract gives few numerical details, so the size and strength of these gains cannot be judged from it alone.
- **Why it matters**: Standard aging clocks measure general age-related wear, which may not map well onto specific clinical risk. If the approach holds up, it could help flag which organs are under strain and who may need closer monitoring, though the abstract itself does not establish clinical use.
- **Background needed**: - A "biological aging clock" is a statistical model that estimates a person's biological age from measurements such as blood markers or scans, which can differ from chronological age.
- Imaging, proteomic (blood proteins) and metabolomic (small molecules in blood) features are the kinds of data used as inputs.
- "Organ-specific" means a separate model is built for each organ, such as the heart, liver or brain.
- "Mortality" and "disease onset" are the outcomes the models are trained to anticipate, using follow-up records of people over time.
- The abstract is a summary only; methods, datasets, sample sizes and effect sizes are not given in the provided text. · level: research-level

<details><summary>Original abstract</summary>

Biological aging clocks have transformed aging research by quantifying individual variation in aging. However, these clocks are trained to estimate chronological age and therefore capture broad aging variance rather than direct biological proximity to adverse clinical events. Here, we introduce EPOCH (Event-Proximity Organ Clocks in Humans), a general framework that learns organ- and omics-specific signatures of proximity to future disease onset and mortality. We first develop mortality EPOCH clocks from organ-specific imaging, proteomic, and metabolomic features to model proximity to all-cause mortality. These clocks reveal a pervasive, interconnected whole-body genetic and clinical risk architecture linked to systemic disease endpoints. Critically, mortality EPOCH clocks outperform biological aging clocks in predicting future disease onset, while their complementary biology enables the joint modeling of aging resilience, such as individuals with advanced biological aging but unexpectedly low mortality vulnerability. Longitudinal mortality EPOCHs capture within-person longitudinal changes, with longitudinal changes providing information beyond baseline EPOCH. Finally, we demonstrate the broad applicability and generalizability of EPOCH through disease-specific clocks spanning neurodegenerative, respiratory, vascular, and cardiometabolic conditions. Together, EPOCH represents a scalable, organ- and modality-resolved biological clock framework that extends and complements, rather than replaces, existing biological aging clocks for adverse-event prognostication and whole-body modeling.

</details>

## Econometrics and applied economics

### [Efficient learning using U-statistics with a valid instrumental variable](https://arxiv.org/abs/2612.01415)
*Shuyuan Chen, Yifan Cui* · `stat.ML` · arXiv:2612.01415v1 · relevance 0.18

- **In one sentence**: The paper extends U-statistic estimators of rank-type causal effects (probabilistic index, win ratio) to settings with unmeasured confounding by using a valid instrumental variable, deriving efficient influence functions and cross-fitted debiased-machine-learning estimators for overall, complier, and nudge populations.
- **In plain words**: When people are assigned a treatment by chance, such as through a random encouragement, researchers want to know how often one group's results beat another's. Standard tools for this assume nothing important is hidden from the data, which is often false. This paper shows how to make these comparisons when a hidden factor is present, using an instrument (an outside factor that nudges people toward treatment without affecting the outcome directly).
- **Why it matters**: Comparing whole distributions of outcomes, rather than only averages, is useful in medicine and policy, and hidden confounding is a common obstacle. The text claims the estimators are asymptotically normal and reach the semiparametric efficiency bound, which would allow valid confidence intervals; the text does not show empirical results, so the practical payoff is unverified from this excerpt alone.
- **Background needed**: - U-statistic: an average over all pairs of observations, used to estimate comparisons like "how often a treated person does better than an untreated one."
- Probabilistic index and win ratio: rank-type summaries of how two groups compare; the win ratio is common in clinical trials.
- Unmeasured (hidden) confounding: a factor that affects both treatment and outcome and is not recorded, which biases naive comparisons.
- Instrumental variable: a factor that influences treatment but affects the outcome only through treatment; used to recover causal effects despite hidden confounding.
- Complier and nudge populations: subgroups defined by how the instrument changes treatment choice (compliers follow the nudge; nudge-affected units are those whose treatment the instrument shifts).
- Semiparametric efficiency and debiased machine learning: ways to get the most precise estimate possible while letting flexible machine-learning models handle nuisance parts, with cross-fitting to avoid overfitting bias. · level: research-level

<details><summary>Original abstract</summary>

$U$-statistics provide a principled way to compare potential outcomes across treatment groups, especially for rank-type estimands such as the probabilistic index and win ratio. However, most of the existing methods rely on the strong assumption of no unmeasured confounding. In this paper, we extend $U$-statistic estimation to settings with hidden confounders by leveraging instrumental variables. We consider three target populations: overall, complier, and nudge, and present identification results under appropriate structural assumptions. Building upon the framework of debiased machine learning, we derive semiparametric efficient influence functions for these estimands and introduce a tailored cross-fitting strategy that facilitates theoretical analysis. The resulting estimators are asymptotically normal and achieve the semiparametric efficiency bound, thereby enabling valid inference for the target causal estimands.

</details>

### [Defense Dynamics: A Quantitative Model of War](https://arxiv.org/abs/2612.00224)
*Galo Nuno, Philipp Renner, Dominic Rohner et al.* · `econ.GN` · arXiv:2612.00224v1 · relevance 0.11

- **In one sentence**: A computational general-equilibrium model of defensive interstate war that tracks how macroeconomic and military variables evolve jointly during and after conflict, and identifies an intertemporal "guns versus butter" trade-off.
- **In plain words**: This paper asks how a major war between countries affects an economy over both the short and long term. The authors build a simulation model of an economy under defensive war, where the government decides how much to spend on weapons versus everyday consumption. They report that the model reproduces the patterns seen in past wars and that it shows the government giving up some consumption to make weapons in order to limit wartime damage.
- **Why it matters**: Past studies have measured war's effects on specific things one at a time, so this work tries to link them into one framework. Its value depends on how well the model's assumptions match reality, which the short summary does not let a reader judge.
- **Background needed**: - Macroeconomics: studies whole-economy outcomes such as output, consumption and investment.
- General-equilibrium model: a simulation where households, firms and government interact and prices adjust until markets balance.
- "Guns versus butter": the trade-off between spending on military goods and on civilian goods.
- Intertemporal trade-off: a choice whose costs and benefits fall at different times, here present consumption versus future damage reduction.
- Reduced-form evidence: statistical estimates of one cause-and-effect link, as opposed to a full model of the whole system.
- Calibration: setting a model's parameters so its outputs match observed data. · level: research-level

<details><summary>Original abstract</summary>

It is hard to think of shocks more consequential in the long run than major interstate wars. Yet, while past research has documented reduced-form effects of war exposure on a series of specific dimensions, we lack an overall understanding of how all bits and pieces fit together. For gaining this big-picture understanding of the short- and long-run macroeconomic effects of interstate war, we build the first computational general-equilibrium framework of defensive war, allowing us to track and quantify the joint evolution of key macroeconomic and military variables during and after conflict. We identify an inter-temporal ``guns versus butter'' trade-off, which forces the government to sacrifice consumption by producing weapons in order to reduce wartime damage. Our model replicates the empirical evidence regarding aggregate dynamics during conflicts.

</details>

## Economic theory

### [Betweenness-based comparability and independence of irrelevant alternatives](https://arxiv.org/abs/2612.01319)
*Hidekazu Anno* · `econ.TH` · arXiv:2612.01319v1 · relevance 0.06

- **In one sentence**: The paper studies social welfare functions when agents compare alternatives via betweenness preferences, introducing one-sided comparability and linking it to Arrow's IIA, Wilson's theorem, and strong strategy-proofness.
- **In plain words**: This paper is about how a group can combine the rankings of its members into one group ranking when each member's preferences follow a particular rule for comparing options (betweenness, where a middle option is ranked between two others). The authors introduce a new condition called one-sided comparability and show that it by itself guarantees Arrow's independence of irrelevant alternatives, meaning the group's ranking of two options depends only on how members rank those two options. They also characterize which group rules satisfy this condition, and relate it to resistance to manipulation.
- **Why it matters**: Arrow's independence condition is a central requirement in social choice theory, so showing that a weaker-looking comparability assumption already implies it clarifies what is really needed for it. The text does not indicate applications beyond this theoretical setting, so its wider significance is uncertain.
- **Background needed**: - Social welfare function: a rule that turns individual rankings of options into one group ranking.
- Arrow's independence of irrelevant alternatives (IIA): the group's ranking of two options should depend only on individuals' rankings of those two options.
- Betweenness preferences (Grandmont, 1978): preferences defined over lotteries where a mixture of two options is ranked between them, rather than assuming full expected-utility behavior.
- Comparability: an assumption that any two options can be ranked against each other.
- Wilson's theorem: a classic result characterizing social welfare functions that satisfy IIA-type conditions, which the paper builds on.
- Non-imposition: every strict ranking of options is possible as a group outcome.
- Strategy-proofness: no agent can gain by misreporting its true preferences; "strong" versions are stricter.
- Dictatorial / null: a dictatorial rule follows one agent's preferences; a null rule ignores preferences entirely. · level: research-level

<details><summary>Original abstract</summary>

We study preference aggregation when agents compare social preferences using betweenness (Grandmont, 1978). We introduce a new comparability condition, one-sided comparability, and show that it alone implies Arrow's independence of irrelevant alternatives. Building on Wilson's theorem, we characterize social welfare functions satisfying one-sided comparability and non-imposition. We further establish that a social welfare function satisfies strong strategy-proofness and non-imposition if and only if it is strongly dictatorial or null. Consequently, under non-imposition, one-sided comparability is equivalent to independence of irrelevant alternatives on the strict preference domain and to strong strategy-proofness on the weak preference domain.

</details>

### [Betweenness-based comparability and dictatorship: Two-agent case](https://arxiv.org/abs/2612.01355)
*Hidekazu Anno* · `econ.TH` · arXiv:2612.01355v1 · relevance 0.05

- **In one sentence**: A social choice paper showing that, with two agents, a comparability condition on betweenness-based social orderings together with unanimity implies dictatorship.
- **In plain words**: The paper asks how a group of people can combine their individual rankings of options into one group ranking. It studies a version where the rankings are compared using "betweenness," a relation in which one option lies between two others, and reports a main theorem for the case of exactly two people. The text states that a comparability requirement plus unanimity forces the group ranking to simply follow one person's preferences.
- **Why it matters**: The result is a negative possibility result: it shows that a fairly weak-sounding set of conditions can collapse into dictatorship in the two-agent case. The provided text does not say how far it extends beyond two agents or how it relates to other results, so its wider significance is unclear from this excerpt alone.
- **Background needed**: - Social choice theory: studying how individual preferences are aggregated into a collective ordering.
- Unanimity: if everyone prefers one option to another, so does the group.
- Dictatorship: the group ordering always matches one fixed individual's ordering.
- Betweenness relation: a way of comparing orderings where one ordering is judged to lie "between" others, introduced by Grandmont (1978).
- Comparability condition: a requirement that the relevant orderings can be compared in a specified way; the exact form is not given in the text. · level: research-level

<details><summary>Original abstract</summary>

We study preference aggregation when agents compare social orderings based on betweenness (Grandmont, 1978). Our main theorem establishes that a comparability condition combined with unanimity implies dictatorship when the number of agents is two.

</details>

## Game theory and algorithmic economics

### [Strategyproof Mechanisms Without Money for 2-Exchange Systems](https://arxiv.org/abs/2612.01278)
*Javier Cembrano, Max Klimm, Martin Knaack et al.* · `cs.GT` · arXiv:2612.01278v1 · relevance 0.12

- **In one sentence**: The paper gives a 6.018-approximate strategyproof (no-incentive-to-misreport, money-free) mechanism for independence systems defined by 2-exchange systems, with logarithmic guarantees for generalized assignment and sharper bounds for unit-weight matching.
- **In plain words**: The paper studies how to pick a good set of items when each item is owned by a self-interested agent who could gain by hiding some of their items, and no payments are allowed. The authors design a selection rule that keeps agents from benefiting by withholding items, and show it gets within a constant factor (about 6) of the best possible total weight for a broad class of combinatorial constraints. They also report weaker but still logarithmic guarantees for assignment problems and sharper results for matchings with equal weights.
- **Why it matters**: Designing selection rules that resist strategic behavior without money matters for settings like matching jobs to machines or allocating resources among parties who control them. The text does not say how it would be applied in practice, so the practical reach is uncertain.
- **Background needed**: - Mechanism design: creating rules for a system where participants act in their own interest.
- Strategyproof: no participant can gain by misreporting or hiding what they own.
- Without money: the rule cannot use payments to encourage honest behavior.
- Approximation factor: how close the chosen solution's total weight is to the best possible one; a factor of 6 means within about a sixth of optimal.
- Independence system and matroid: a family of feasible item sets with a closure property; matroids are a special, well-studied case.
- Matching and b-matching: pairing items or nodes in a graph, with capacity limits for b-matchings.
- Generalized assignment: assigning jobs to machines with capacity and compatibility limits.
- Greedy mechanism: a simple rule that picks items in order of weight, used here as a baseline. · level: research-level

<details><summary>Original abstract</summary>

We study a mechanism design problem in which a ground set of items $E$ is distributed among self-interested agents. The existence of an item is private information of the agent owning it. A mechanism takes as input a set of reported items together with their intrinsic weights and returns a feasible set of items. A mechanism is strategyproof if no agent can increase the total weight of their items in the solution by withholding a subset of their items from the mechanism. It is $\alpha$-approximate if the total weight of items selected is at least a $1/\alpha$-fraction of the total weight of an optimal solution. Our main result is a $6.018$-approximate strategyproof mechanism for feasibility constraints defined by a $2$-exchange system. This class of independence systems is defined by a combinatorial exchange condition and includes, for example, $b$-matchings in general graphs, intersections of strongly base-orderable matroids, and unit interval scheduling. This constant-factor approximation generalizes and improves over a logarithmic approximation for matchings. We also obtain a strategyproof mechanism with logarithmic approximation for generalized assignment instances, where items represent compatibilities between jobs and machines. While prior work focused on the special case in which each agent controls a single job, we provide the first logarithmic approximation guarantee for the general setting in which agents may control multiple jobs. We finally provide improved approximation guarantees for matching instances with unit weights, beating the $2$-approximation given by a simple greedy mechanism for any finite number of agents and showing a strict separation between deterministic and randomized mechanisms for the case of two agents.

</details>

### [When Your Signal Matters to a Rival: Truthful Auctions with Interdependent Values](https://arxiv.org/abs/2612.01633)
*Michal Feldman* · `cs.GT` · arXiv:2612.01633v1 · relevance 0.08

- **In one sentence**: The paper studies approximate welfare guarantees for truthful single-item auctions with interdependent values, establishing tight factors under submodularity over signals and c-single crossing, and characterizing the universally truthful factor for dependency-graph valuations via the fractional chromatic number.
- **In plain words**: This work looks at how to sell one item to several bidders when each bidder's private information can also change what the others think the item is worth. The goal is an auction that is truthful, meaning bidders gain nothing by lying, and that still achieves a good share of the best possible total welfare. The authors report exact guarantees for several classes of such valuations and improved guarantees for others.
- **Why it matters**: Auctions where one bidder's information affects rivals are a natural model for things like spectrum or advertising sales, where value depends on shared information. The text claims several tight bounds, including closing a gap from 2 to 4 down to exactly 3 for one class, but the practical reach beyond theory is not discussed in the text.
- **Background needed**: - Single-item auction: one object sold to one of n bidders; the winner should ideally be the bidder who values it most.
- Truthful mechanism: a rule where reporting your true value is the best strategy.
- Interdependent values: each bidder's value depends on other bidders' private signals, not only on their own.
- Welfare approximation factor: how far the achieved total value falls short of the best possible; a factor of 3 means at least one third of optimal welfare.
- Submodularity and single crossing: mathematical conditions on how values change with signals (diminishing returns; limited switching of rankings).
- Universally truthful (randomized) vs deterministic mechanisms: randomized rules that are truthful in expectation over their coins, versus fixed rules.
- Fractional chromatic number: a graph measure related to how many colors are needed to color vertices when colors can be shared fractionally. · level: research-level

<details><summary>Original abstract</summary>

We study welfare approximation in one of the most basic auction settings, where a single item is sold to one of $n$ bidders. Values are {\em interdependent}, so one bidder's signal can affect a rival's value. Despite extensive work on this problem, the best approximation factor achievable by truthful mechanisms has remained unknown even for some basic valuation classes. We establish tight factors for several of these classes and improve the known guarantees for others. Under submodularity over signals (SOS), we prove that the tight approximation factor for universally truthful mechanisms is $3$, closing the gap between the previous lower bound of $2$ and upper bound of $4$. When valuations also satisfy $c$-single crossing, we give a \emph{deterministic} truthful mechanism that achieves a $c$-approximation, matching the known lower bound for deterministic mechanisms. Under $c$-single crossing alone, we give two universally-truthful mechanisms. For each fixed $c>1$, the first improves the dependence on $n$ from $O_c(\sqrt{n})$ to $O_c(\log n)$ for arbitrary finite signal spaces. The second removes the dependence on $n$ altogether: its approximation factor depends only on $c$ and the maximum number of signal levels per bidder. Finally, when each bidder's value depends on her own signal and on at most one rival's signal, we show that the tight universally-truthful approximation factor equals the fractional chromatic number of the dependency graph. This characterization requires neither SOS nor single crossing.

</details>

## Mathematical finance

### [Uniform Estimation of Portfolio Fourth Moments in a Basis of Sign Symmetry](https://arxiv.org/abs/2612.01061)
*Xiaoyu Li, Zhizhou Sha, Shuozhe Li* · `math.ST` · arXiv:2612.01061v1 · relevance 0.04

- **In one sentence**: The paper studies uniform estimation of portfolio fourth moments over all weight vectors, showing that estimation becomes tractable under sign-symmetry in an orthogonal basis, with rates, lower bounds, and a factor-model extension.
- **In plain words**: The paper is about estimating how much a portfolio's returns are prone to large, extreme swings (the fourth moment) for every possible mix of assets at once, using a limited history of daily returns. The authors show that if the returns have a certain symmetry in a chosen coordinate system, the problem reduces to estimating a matrix entry by entry, which can be done in polynomial time. They also give matching lower bounds on accuracy, a factor-model extension, and tests on 49 daily industry portfolios.
- **Why it matters**: Estimating higher moments across all portfolios is a known obstacle in portfolio risk management, and the text reports that without structure, the best rate needs exponential-time methods or far more data than typical. Whether the sign-symmetry assumptions hold for real markets is not settled by the text; the empirical results it reports suggest that simple Gaussian and elliptical baselines remain competitive at moderate sample sizes.
- **Background needed**: - Portfolio weights: the fractions of money put in each asset; a portfolio's return is a weighted sum of asset returns.
- Fourth moment: the average of the fourth power of portfolio returns; it grows when extreme outcomes are common. Cokurtosis tensor is its multi-asset version.
- Minimax rate: the best accuracy any estimator can achieve in the worst case; matching lower bounds show the rate cannot be beaten.
- Sign-symmetric distribution: one whose sign pattern is unchanged when coordinates are flipped in sign, a symmetry that simplifies the estimation.
- Orthogonal basis and eigenbasis: a rotated coordinate system (e.g. from principal components of the covariance matrix).
- Factor model: returns driven by a few common factors plus noise; "effective rank" measures how many directions really matter.
- Median-of-means: a robust averaging method that resists heavy-tailed outliers.
- Eigengap: the gap between the largest eigenvalues, controlling how stable eigenvectors are. · level: research-level

<details><summary>Original abstract</summary>

We study uniform estimation of the portfolio fourth moment $m_4(w) = \mathbb{E}\langle w,x\rangle^4$ over weights $w\in\mathbb{R}^n$ of $n$ assets from $T$ i.i.d. observations. Without structure, the minimax rate $\sqrt{n/T}$ is attained only by exponential-time estimators, the sample cokurtosis tensor needs $T$ of order $n^2$ (sub-Gaussian case), and no polynomial-time procedure is known to succeed when $T$ is of order $n$. Motivated by even-core estimators, we analyze laws sign-symmetric in an orthogonal basis. In a known basis, normalizing $m_4(w)$ by the squared variance gives a quadratic form on the probability simplex, reducing uniform tensor control to entrywise matrix control: an $O(n^2T)$ median-of-means estimator attains uniform relative error $\sqrt{\mu\log n/T}$ under eighth moments bounded by $\mu$, matched by minimax lower bounds in $(n,T)$ for fixed $\mu$ and jointly in $(n,\mu,T)$ for $T\ge\mu\log n$. For an eigenbasis of an independent covariance estimate $\widehat{\Sigma}$ in a factor model with $r$ sign-symmetric factors and a rotation-invariant bulk, only the $r$ factor directions matter, adding error $\sqrt{\mu_* r}\|\widehat{\Sigma}-\Sigma\|_{\mathrm{op}}/g$ on the scale $\|\Sigma\|_{\mathrm{op}}^2\|w\|^4$ ($g$ the eigengap). A one-factor Gaussian lower bound of order $\sqrt{n\sigma^2/(\theta T)}$ (for $T$ above a threshold of order $n\sigma^2\theta/g^2$) links the rate to effective rank. We also derive the exact expectation of the HOSVD Gram matrix. Simulations confirm the contrast between relative and absolute scales and the bias floor without bulk rotation invariance, while studies on 49 daily industry portfolios show how non-stationarity and extreme-day concentration keep Gaussian and elliptical baselines competitive at moderate $T$.

</details>

### [A Note on Geometric Spot Response and Smile Transport](https://arxiv.org/abs/2612.01555)
*Tatsuki Nakajima* · `q-fin.MF` · arXiv:2612.01555v1 · relevance 0.03

- **In one sentence**: The paper gives a geometric reading of the short-maturity spot response of the implied-volatility smile for Markov diffusions, and studies the resulting smile transport in translation-invariant one-factor stochastic-volatility models via a Hamilton–Jacobi relation.
- **In plain words**: The paper looks at how the pattern of option implied volatilities (the "smile" across strike prices) shifts when the underlying asset price moves, for options that expire soon. It treats this shift as a directional change measured with the geometry of the model's underlying randomness. For one common family of models, the authors report that the leading terms are tied to a known universal ratio, and that the next term can be written using the Gaussian curvature of a related geometric surface.
- **Why it matters**: The result offers a geometric reformulation of a known static-versus-dynamic restriction in these models, which may help connect option pricing with differential geometry. The text is a short note, so its broader significance and any practical use are not established here.
- **Background needed**: - Implied volatility: the volatility value that makes a option's market price match a standard pricing formula; plotted against strike, it forms a "smile" or "skew".
- Short-maturity regime: the behaviour of the smile as the time to expiry shrinks toward zero.
- Diffusion model: a random process, like a stock price that jitters continuously, described by stochastic differential equations.
- Stochastic volatility: a model in which the volatility itself is random and follows its own process.
- Quadratic covariation: a measure of how two random processes move together over small time steps.
- Log-forward level sets: curves of constant log of the forward price, used as reference surfaces.
- Metric and Gaussian curvature: notions from differential geometry describing distances on a surface and how it bends.
- Hamilton–Jacobi relation: a partial differential equation linking a value function to its derivatives, here used to constrain the transport terms. · level: research-level

<details><summary>Original abstract</summary>

We study the spot response of the implied-volatility smile in the short-maturity regime and relate it to the geometry of the underlying diffusion. A spot response defined through quadratic covariation admits a geometric interpretation, for Markov diffusions, as a directional derivative along the metric normal to log-forward level sets. Applying this response to short-maturity implied volatility defines a model-induced smile transport field. For a translation-invariant one-factor stochastic-volatility (1FSV) model, the Hamilton--Jacobi relation constrains the leading finite-moneyness transport in terms of the least action and its strike derivative. Its at-the-money expansion recovers the known universal short-maturity skew-stickiness ratio and shows that the first non-universal transport coefficient can be expressed using Gaussian curvature of the diffusion metric. The resulting framework provides a geometric reformulation of the known static--dynamic restriction in 1FSV models, linking quadratic-covariation response to short-time diffusion geometry.

</details>

## Financial markets

### [Augmenting LSTM performance on financial time series forecasting via architecture search](https://arxiv.org/abs/2612.01811)
*Gianluca Peri, Francesco D'Angelo, Andrea Nocentini et al.* · `cs.LG` · arXiv:2612.01811v1 · relevance 0.27

- **In one sentence**: The paper proposes using neural architecture search to tune plain LSTM networks for financial time series forecasting, as an alternative to hand-built architectures like DeepLOB, and benchmarks them with a classification-with-rejection framing.
- **In plain words**: The paper looks at predicting short-term price moves from market order-book data, the record of buy and sell offers. Instead of relying on specially designed neural networks built for this data, the authors automatically search for a good network design around a standard type of model called an LSTM. They report that this reaches performance close to the specialised designs, and the same setup works across different kinds of order-book data without changes.
- **Why it matters**: If a general-purpose model can match custom-built ones, it would lower the effort needed to apply machine learning to new market datasets. The text does not give enough detail to judge how large the performance gap is, and the claim of "minimal losses" should be checked against the full results.
- **Background needed**: - Time series forecasting: predicting future values from a sequence of past measurements.
- Limit order book (LOB): the live list of outstanding buy and sell offers at each price in a market; "top-of-the-book" means only the best offers.
- LSTM (Long Short-Term Memory): a neural network type that processes sequences and keeps a memory of earlier inputs.
- DeepLOB: an existing neural network designed specifically for order-book data.
- Neural Architecture Search (NAS): an automated method that tries many network designs and keeps the best one.
- Inductive bias: built-in assumptions in a model's design about what patterns to expect.
- Classification with rejection: the model may decline to make a prediction when unsure, and performance is judged on the predictions it does make. · level: research-level

<details><summary>Original abstract</summary>

Modern machine learning models for financial time series forecasting, e.g. DeepLOB, leverage ad hoc architectures, characterized by strong inductive biases, to achieve state-of-the-art performance. We show that the architectural tailoring can be avoided, with minimal performance losses, by deploying appropriate NAS (Neural Architecture Search) techniques on LSTM (Long Short-Term Memory) models. The result of this novel paradigm is a machine learning framework capable of working on diverse kinds of financial time series data (e.g. top-of-the-book data, full LOB, etc.) without any adjustments. Furthermore, our benchmarking efforts employ the lens of classification-with-rejection, that to the best of the authors' knowledge has not been used before in this context, despite its relevance for it.

</details>

### [Exposure of Virtual Asset Service Providers to Quantum Cryptanalysis: A Comparative Analysis with the Banking System and Public Blockchains in Brazil and the United](https://arxiv.org/abs/2612.02245)
*Luciano Juvinski* · `cs.CR` · arXiv:2612.02245v1 · relevance 0.06

- **In one sentence**: A comparative policy analysis of how quantum-computing risk to public-key cryptography exposes virtual asset service providers in Brazil and the US, set against banks and public blockchains, with case studies of named firms and estimates of exposed keys in Bitcoin, Ethereum, and Solana.
- **In plain words**: This paper asks how a future quantum computer could threaten the digital locks that protect crypto assets, and who is most exposed. It argues that crypto exchanges and custodians (firms that hold assets for clients) look more like banks than like public blockchains, because a single company can coordinate a move to safer locks. The authors compare these three setups, gather recent counts of vulnerable keys on Bitcoin, Ethereum, and Solana, and look at several firms as examples.
- **Why it matters**: Quantum threats to crypto keys are a live question for financial regulators and custodians, so a comparison of who can act and how quickly is relevant to that discussion. The text does not show how far its conclusions would hold beyond the cases it names, and the specific firm examples are described only briefly in the summary given here.
- **Background needed**: - Public-key cryptography: a pair of keys (one private, one public) used to prove ownership and sign transactions; a private key is the "password" to an asset.
- Quantum computing risk: a sufficiently powerful future quantum computer could, in principle, derive a private key from its public key, which would let someone steal the funds it controls.
- Virtual asset service provider (VASP): a company, such as an exchange or custodian, that holds or moves crypto assets for clients.
- Custody: holding assets on behalf of someone else, so the client does not control the keys directly.
- Public blockchain: an open network (such as Bitcoin or Ethereum) with no single operator; upgrades require broad agreement among many participants.
- Tokenized assets: traditional assets (such as bonds or funds) represented as digital tokens, with ownership records that may also be kept off-chain.
- Prudential supervision: regulatory oversight of financial firms' safety and soundness, such as capital and risk rules. · level: intermediate

<details><summary>Original abstract</summary>

This paper examines the risk that quantum computing poses to public-key cryptography from the perspective of virtual asset service providers, or VASPs, in Brazil and the United States. It argues that, in the face of this risk, these providers have more in common with banks than with the public blockchains where their assets live. Like banks, they operate under prudential supervision, concentrate the migration decision in a single organization, protect keys in their own infrastructure, and can migrate all client assets in a coordinated way. Public blockchains, on the other hand, expose keys permanently and depend on distributed governance and on the individual action of millions of users. The paper compares the three exposure profiles, gathers recent estimates of exposed keys in Bitcoin, Ethereum, and Solana, and analyzes cases such as Anchorage Digital, DTCC, Nuclea, Parfin, and Liqi. It finds that the remaining exposure is concentrated in native crypto assets held in custody, which follow the upgrade schedule of each protocol, while tokenized assets with off-chain ownership records can be reconciled even after a severe event.

</details>

## Signal processing

### [Steering a Hive: Scale-Free Beamforming for Very Large Antenna Arrays](https://arxiv.org/abs/2612.00290)
*Raghu Mudumbai, Bradley Hamilton, Soura Dasgupta* · `eess.SP` · arXiv:2612.00290v1 · relevance 0.18

- **In one sentence**: A distributed, scale-free scheme in which the elements of a very large antenna array adaptively learn zero-forcing beamforming weights from only aggregate feedback from the array processor, without prior channel knowledge.
- **In plain words**: Large antenna arrays can pick up faint signals better, but the central computer that combines their signals becomes a bottleneck as the array grows. This paper proposes a design where the array processor only ever sees combined, whole-array information and never the raw signals from each element, so the workload does not grow with the number of elements. The authors demonstrate this with an iterative method in which the elements adjust themselves using a small amount of feedback from the processor.
- **Why it matters**: As arrays get larger, the cost of central processing and communication can limit how useful they are, so a design whose cost does not scale with size is relevant to wireless and sensing systems. The text does not report performance numbers or comparisons, so how well the method works in practice is not established by this summary.
- **Background needed**: - Beamforming: combining signals from many antennas so they add up constructively toward a desired signal and cancel interference.
- Antenna array: a group of antennas whose combined gain grows with their number.
- Zero-forcing: a beamforming approach that steers nulls toward unwanted signals or other users.
- Channel knowledge: information about how signals travel from transmitter to each antenna; the method is designed to work without it.
- Scale-free: the processing cost does not grow as elements are added.
- Iterative optimization: repeatedly adjusting settings using feedback until they converge on a good solution. · level: research-level

<details><summary>Original abstract</summary>

We consider the general problem of a very large antenna array that seeks to detect a desired signal by optimally combining the signals received by each array element at an array processor without prior channel knowledge. While large arrays can deliver proportionally large beamforming gains, the array size is limited in practice by computational and bandwidth requirements that grow with the number of elements with classical array processing techniques. We propose a novel method to overcome this bottleneck that imposes a constraint that the array must always function as a hive collective. Specifically, we require that the array processor can only access aggregate information from the array as a whole and has no access to the raw received signals or other local information at individual array nodes. Likewise, all information from the array processor must be addressed to the array as a whole and be independent of the array size. Thus individual array nodes are rendered entirely invisible to each other and to the array processor. This ensures that all processing in the array is completely scale-free. We demonstrate this concept with an iterative optimization algorithm that allows the array elements to adaptively learn the optimal zero-forcing beamforming weights in a distributed fashion guided by a small amount of feedback from the array processor without requiring any prior channel knowledge.

</details>

### [Blind Equalization for Underwater Acoustic Channels Using Bernoulli Sparse Variational Autoencoders](https://arxiv.org/abs/2612.00882)
*Kaixuan Cong, Jun Tao, Yulin Wang* · `cs.LG` · arXiv:2612.00882v1 · relevance 0.10

- **In one sentence**: A variational autoencoder blind equalizer that uses Bernoulli-distributed channel-support variables to exploit channel sparsity, trained with a closed-form sparsity-regularized evidence lower bound, for underwater acoustic communications.
- **In plain words**: Underwater sound is a poor carrier for data: echoes smear each message over time and the signal is often weak and noisy. This paper proposes a machine-learning method that tries to undo that distortion without being told the channel's exact behaviour ("blind" equalization), by building in the assumption that the underwater channel has only a few strong paths. The authors report that their method beat a classic baseline (the constant modulus algorithm) and earlier learning-based equalizers in their experiments.
- **Why it matters**: Reliable underwater communication matters for ocean monitoring and submarine or diver networks, where radio does not travel well. The paper is a modest, method-level contribution; the text does not give details of the test setup or the size of the gains, so its practical significance is unclear from the abstract alone.
- **Background needed**: - Equalizer: a receiver stage that reverses distortion a channel adds to a signal.
- Blind equalization: equalizing without known training data or channel measurements.
- Multipath/dispersive channel: echoes arrive at different times and blur symbols into each other.
- Sparse channel: most possible delay paths carry little or no energy, so only a few matter.
- Variational autoencoder (VAE): a neural network that learns a compressed probabilistic model of data, trained by maximizing a lower bound (ELBO) on how well it explains the data.
- Bernoulli variable: a yes/no switch, here indicating whether a given delay path is active.
- Constant modulus algorithm (CMA): a classic blind equalizer that assumes the transmitted signal has constant amplitude.
- SNR: signal-to-noise ratio, a measure of how strong the signal is relative to background noise. · level: research-level

<details><summary>Original abstract</summary>

Blind equalization for underwater acoustic (UWA) communications remains challenging in highly dispersive and low signal-to-noise ratio (SNR) channels. Motivated by the success of variational autoencoder (VAE) blind equalization in wireless communications, we propose a VAE equalizer tailored for UWA communications. It makes use of the sparse property of UWA channels by introducing Bernoulli-distributed channel-support variables into the physical generative model, and is named the Bernoulli sparse variational autoencoder (BS-VAE) equalizer. An analytically tractable evidence lower bound (ELBO) with a closed-form sparsity regularization term, is derived. It was employed to drive the training of the equalizer. Pool experimental results showed the proposed BS-VAE equalizer consistently outperforms conventional constant modulus algorithm (CMA) and existing VAE blind equalizers.

</details>

## Audio and speech

### [Speaker Separation via Audio Language Modeling](https://arxiv.org/abs/2612.01470)
*Luca A. Lanzend\"orfer, Constantin Pinkl, Florian Gr\"otschla et al.* · `cs.SD` · arXiv:2612.01470v1 · relevance 0.16

- **In one sentence**: LlaSep applies a causal language model over discrete audio codec tokens to generate separate per-speaker token streams from a mixed-speech input, conditioned on the mixture and pretrained speech-encoder semantic features, and reports competitive separation/diarization on LibriCSS and CallHome.
- **In plain words**: When several people talk at once, a recording mixes their voices together, and the task is to pull apart who said what. This paper proposes LlaSep, which treats the problem like text generation: the mixed audio is turned into a sequence of short digital "audio tokens", and a language model writes out a separate token stream for each speaker. The authors trained it on about 15,000 hours of synthetic multilingual conversations and report that it performs competitively on two standard test sets while producing noticeably higher audio quality than earlier methods.
- **Why it matters**: It suggests that the same kind of model used for language could handle sound separation directly, without the specialized components that older systems rely on. Whether this approach scales beyond the tested datasets and languages is not shown in the text given.
- **Background needed**: - Speaker separation: splitting a mixed recording into one audio track per speaker.
- Diarization: working out when each speaker is talking.
- Audio codec tokens: compressing sound into a sequence of discrete symbols, similar to words, that a model can predict.
- Causal language model: a model that generates output one step at a time, each step depending only on earlier steps.
- Supervised fine-tuning: further training on examples where the correct answer is known.
- LibriCSS and CallHome: standard benchmark recordings for multi-speaker speech. · level: research-level

<details><summary>Original abstract</summary>

We propose LlaSep, an autoregressive approach for speaker separation. LlaSep uses discrete audio tokens with a causal language model to generatively separate mixed speech signals. Unlike existing methods that rely on continuous spectral representations and task-specific components our system operates entirely in the discrete token domain. LlaSep generates per-speaker codec token streams in a single decoding pass, conditioned on the tokenized mixture and semantic features from a pretrained speech encoder. LlaSep is trained via supervised fine-tuning on ground-truth speaker tokens from a large-scale synthetic multilingual conversation dataset spanning seven languages and 15k hours. Evaluation on LibriCSS and CallHome demonstrates competitive separation and diarization performance and substantially higher audio quality compared to previous baselines, demonstrating that token-level language modeling is a viable paradigm for multi-speaker speech processing.

</details>

### [UTMOST: A Multi-Task Model for Assessing Emotional Speech Synthesis](https://arxiv.org/abs/2612.00824)
*Joonyong Park, Hounsu Kim, Yoonjeong Park et al.* · `cs.SD` · arXiv:2612.00824v1 · relevance 0.13

- **In one sentence**: UTMOST is a single multi-task model that predicts speech quality (qMOS), emotion similarity to a target (eMOS), valence, arousal, dominance, and perceived emotion category for emotional text-to-speech output, consolidated from a VoiceMOS Challenge 2026 Track 2 system.
- **In plain words**: Researchers build computer-generated emotional speech and usually judge it by asking human listeners to rate two things: how good it sounds, and how well it conveys the intended feeling. Until now, automatic predictors covered only the first. This paper presents UTMOST, one model that estimates both kinds of rating along with the emotional tone and category a listener would hear.
- **Why it matters**: Human listening tests are slow and costly, so an automatic predictor for emotional expressiveness could speed up development of expressive speech systems. The text reports that the model's predecessor ranked highest among challenge submissions on the two required metrics, and that the single model performs comparably; its use beyond the benchmarks is not established here.
- **Background needed**: - MOS (mean opinion score): an average human rating, usually on a 1-5 scale, used to judge speech.
- qMOS / eMOS: predicted MOS for overall quality and for how closely emotion matches the intended one.
- Emotional text-to-speech (TTS): software that turns text into speech with a chosen emotional style.
- Valence, arousal, dominance: standard psychology dimensions for emotion (pleasant vs unpleasant, calm vs excited, in control vs submissive).
- VoiceMOS Challenge: a public competition for automatic speech quality prediction.
- emotion2vec+: a pretrained model for recognizing emotion in speech, used here as a comparison.
- Rank correlation: how well predicted scores order samples the same way as human scores. · level: research-level

<details><summary>Original abstract</summary>

Subjective evaluation of emotional speech synthesis rates two properties of each sample: its quality and how well it conveys the intended emotion. However, no automatic predictor has covered the second property. This paper presents UTMOST, a single model that returns quality MOS (qMOS), emotion-similarity MOS (eMOS), valence, arousal, dominance, and the perceived emotion category of the input speech. The UTMOST model originates from our T02 system for Track 2 of the VoiceMOS Challenge 2026, which achieved the highest utterance-level rank correlation among submitted systems for both required metrics, qMOS and eMOS. UTMOST consolidates this multi-model system into one model trained on the full training set, with comparable predictive performance. UTMOST outperforms the official qMOS baseline on the challenge evaluation set and five public MOS predictors on the development set, while remaining competitive on general English and Spanish TTS corpora. On the challenge evaluation set, it also outperforms emotion2vec+ in perceived-emotion classification and predicts listener-rated emotion similarity more accurately than an emotion2vec+-based category-probability proxy. We release UTMOST and the T02 system at https://github.com/sarulab-speech/UTMOST.

</details>

## Control systems

### [Robust and Nonsmooth Control Barrier Functions Based on Captivity-Escape Games](https://arxiv.org/abs/2612.00793)
*Manuel Hess, Janne Bosch, Christopher Bohn et al.* · `eess.SY` · arXiv:2612.00793v1 · relevance 0.21

- **In one sentence**: The paper builds nonsmooth control barrier functions from captivity-escape differential games of kind to certify robust control invariance of sets with nonsmooth boundaries, and pairs them with an optimal-decay CBF-QP for runtime safety filtering.
- **In plain words**: The paper is about keeping a controlled machine inside a permitted region of its state, even when disturbances push against it. Smooth-boundary safety tools can be overly cautious when the largest safe region has a jagged edge. The authors describe a way to represent that jagged safe region with a barrier function, and a real-time safety filter that adjusts how fast the barrier may change.
- **Why it matters**: Safety filters for autonomous systems often lose performance because they must use smooth boundaries; handling nonsmooth boundaries may reduce that conservatism. The text reports a numerical example and a link between the barrier and a game-theoretic value function under stated assumptions, but the text does not show how broadly the approach applies or how it compares with other methods.
- **Background needed**: - Control invariant set: a region where, once the system starts inside, a controller can keep it there.
- Robust version: the guarantee holds despite bounded unknown disturbances.
- Control barrier function (CBF): a function whose sign marks safe versus unsafe states, used to enforce safety through constraints on the controller.
- Nonsmooth function: one that may have sharp corners or kinks, so ordinary derivatives may not exist everywhere.
- Quadratic program (QP): a fast optimization problem solved at each time step to pick the control input.
- Differential game: a two-player model where a controller and a disturbance act against each other; a "game of kind" asks whether a goal can be met, a "game of degree" asks how well.
- Value function: the optimal outcome measure of such a game, here linked to the barrier. · level: research-level

<details><summary>Original abstract</summary>

This paper presents a method for constructing control barrier functions (CBFs) that ensure robust control invariance for sets with potentially nonsmooth boundaries. In general, the maximal robust control invariant set of constrained systems exhibits a nonsmooth boundary. However, existing approaches rely on smooth CBFs, which induce conservatism, as invariance can only be ensured for subsets with smooth boundaries. This motivates the use of nonsmooth CBFs that have the potential to capture the maximal robust control invariant set. Therefore, we complement an existing method for constructing robust control invariant sets through a captivity-escape differential game of kind to provide a CBF representation of the resulting set. To enable runtime intervention for safety-critical control, we employ an optimal-decay CBF-quadratic program (QP). The optimal-decay CBF-QP determines an admissible rate of change of the barrier function along the system dynamics online, thereby ensuring feasibility of the optimization problem without compromising invariance. In addition, we propose a CBF construction method that uses nested invariant sets obtained via the game of kind. We show that the resulting barrier function coincides with the value function of the related game of degree under given assumptions. We demonstrate the proposed construction methods in a numerical example and illustrate the effectiveness of the runtime intervention.

</details>

### [Recovery-Aware Energy-Limiting Control Barrier Functions for Input-Constrained Quadrotors](https://arxiv.org/abs/2612.00945)
*WangYang Liu, Shuling Wang* · `eess.SY` · arXiv:2612.00945v1 · relevance 0.15

- **In one sentence**: Proposes Budget-CBLF, a two-stage quadratic-program safety filter for quadrotors near thrust and body-rate limits that adds a recovery-aware energy-limiting control barrier function above a lateral control-barrier-Lyapunov function and a vertical high-order CBF, evaluated in PX4/AirSim software-in-the-loop tests under wind fields.
- **In plain words**: Small drones sometimes have to brake sideways hard to avoid an obstacle, which tilts the body and uses up the motors' spare lifting power, so they can lose altitude or saturate their motors. This paper presents a control layer that limits how much "energy" (tilt and spin effort) the drone spends during such maneuvers, temporarily allowing more effort when it is recovering and then easing back. In simulated flights with wind, the authors report shorter time near the safety boundary and less actuator saturation than several baseline methods.
- **Why it matters**: Safety filters that keep a robot inside safe limits without also exhausting its motors matter for drones flying in gusty, cluttered spaces. The reported gains come only from software-in-the-loop simulation with specific wind fields and a chosen set of baselines, so they show promise rather than proven performance on real hardware.
- **Background needed**: - Quadrotor: a drone with four rotors; its thrust and body-rate (rotation speed) are limited.
- Control barrier function (CBF): a mathematical "safety fence" that a controller must keep a system inside; a safety filter adjusts commands minimally to respect it.
- Control-barrier-Lyapunov function (CBLF): a related tool that combines safety fences with a stability target.
- High-order CBF: a fence version for constraints that depend on higher derivatives, such as altitude through acceleration.
- Quadratic program (QP): an optimization problem solved at each control step to choose the safest nearby command.
- Software-in-the-loop (SITL): testing the real flight software against a physics simulator, without real hardware.
- Saturation / PWM: motors hitting their maximum output, which removes control authority.
- Wind fields: modeled gust patterns used to stress-test the drone. · level: research-level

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
| AI industry news | 41 | 40 | 5 |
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
| Biochemistry | 30 | 27 | 2 |
| Pharmacology and drug discovery | 13 | 11 | 2 |
| Computational and systems biology | 173 | 168 | 2 |
| Neuroscience | 156 | 153 | 2 |
| Genetics and genomics | 48 | 43 | 2 |
| Cell and molecular biology | 76 | 73 | 2 |
| Immunology and microbiology | 96 | 92 | 2 |
| Cancer biology | 41 | 39 | 2 |
| Ecology and evolution | 92 | 87 | 2 |
| Plant biology | 31 | 29 | 2 |
| Bioengineering and synthetic biology | 37 | 33 | 2 |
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
