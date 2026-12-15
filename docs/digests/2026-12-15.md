# Research digest · 2026-12-15
<!-- {% raw %} -->

New papers posted from about 2026-12-14 to 2026-12-15 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Exponential random graph models with soft clique constraints](https://arxiv.org/abs/2608.30869)** (Combinatorics): The paper studies a random model for networks, where each possible graph (a set of points joined by links) gets a probability that goes down the more small fully-connected groups of size r it contains. The weight that controls how strongly this is enforced can be any positive number, but it is never zero, so no graph is ruled out. The authors prove that, as the network gets large, a typical random graph from this model splits into r-1 groups with no links inside each group, and that the model's behaviour on simple yes/no logical statements becomes certain (either almost always true or almost always false).
- **[Evaluating AI Agents on Open-Ended Computer Architecture Design](https://arxiv.org/abs/2612.21142)** (Systems and networking): Computer chips are designed partly by simulating new hardware ideas and checking whether they run faster than existing ones. This paper asks whether AI coding agents can come up with chip designs that are as good as the best human designs. The authors built a test suite of 15 such design tasks, tested six off-the-shelf coding agents on them, and found that the agents usually produce working designs and often beat older published designs, but rarely beat the stronger improved versions.
- **[On the Value of Chromatic Information in Persistent Homology](https://arxiv.org/abs/2612.21693)** (Topology): Researchers study a way of describing the shape of data made of points with labels or colors, such as two types of cells mixed together. The paper asks whether keeping track of how the colors are mixed actually helps computers make better predictions than standard shape-description tools. The authors report that, across several tasks and both fake and real datasets, the colored version did better, with improvements they say were checked by statistical tests.

## Probability

### [Spectral asymptotics for a class of integro-differential equations arising in the theory of fractional-Green Gaussian processes](https://arxiv.org/abs/2612.20942)
*Pavel Chigansky, Marina Kleptsyna, Alexander I. Nazarov et al.* · `math.SP` · arXiv:2612.20942v1 · relevance 0.25

- **In one sentence**: The paper derives two-term eigenvalue asymptotics for a class of integro-differential spectral problems that govern L2-small ball probabilities of fractional-Green Gaussian processes, generalizing a method of Chigansky and Kleptsyna (2018).
- **In plain words**: The paper studies random curves that are built from a fractional-type noise and then smoothed by repeated integration, a family similar to an integrated fractional Brownian motion. For such processes, the chance that the whole path stays very close to zero is linked to a set of special numbers called eigenvalues, which come from an equation involving integrals and derivatives. The authors extend an earlier technique to describe how these numbers behave, giving a more precise two-term approximation of them.
- **Why it matters**: Small-ball probabilities and their eigenvalue asymptotics are a standard tool for understanding how tightly random processes concentrate, which matters for approximation and statistical questions about such processes. The text does not go beyond this, so any wider application is not shown here.
- **Background needed**: - Gaussian process: a random function whose values follow a bell-curve (normal) joint distribution.
- Fractional Brownian motion: a generalization of Brownian motion with a tunable degree of roughness or memory.
- Small-ball probability: the chance a random path stays within a tiny distance of zero in a given norm (here L2).
- Eigenvalue asymptotics: describing how the sequence of eigenvalues behaves for large index, here with a leading term and a correction term.
- Integro-differential equation: an equation mixing derivatives with integrals of the unknown function.
- Prior work: Chigansky and Kleptsyna (2018) introduced the method this paper generalizes. · level: research-level

<details><summary>Original abstract</summary>

We study spectral problems for integro-differential equations arising in the problem of $L_2$-small ball probabilities of the fractional-Green Gaussian processes similar to $m$ times integrated fractional Brownian motion. We generalize the method suggested in [Chigansky, Kleptsyna, 2018], and obtain the two-term eigenvalue asymptotics for such equations.

</details>

### [On the identifiability of autonomous stochastic differential equations from time marginals](https://arxiv.org/abs/2612.19814)
*Penghao Yu, Qianxiao Li* · `math.PR` · arXiv:2612.19814v1 · relevance 0.20

- **In one sentence**: The paper asks whether the time-marginal distributions of an autonomous SDE started from one initial density uniquely pin down its drift and diffusion matrix, and shows this holds generically (comeager set of initial densities) under smoothness and uniform ellipticity, with a stronger L1-open-dense result for cases such as heat flow on the flat torus.
- **In plain words**: The paper studies a random-motion model: a particle whose path is governed by a rule that depends only on where it currently is. If you only observe snapshots of where the particles are spread out at different times, can you work out the rule? The authors show that, for almost every starting spread of particles (in a precise topological sense), the snapshots do determine the rule, and they report numerical experiments suggesting the rule can be recovered in practice.
- **Why it matters**: Recovering the hidden dynamics from observed distributions over time matters for fields that model noisy systems from snapshot data, such as physics, biology and inverse problems. The text does not indicate specific applications, so the practical reach beyond these examples is unclear.
- **Background needed**: - Stochastic differential equation (SDE): a rule for how a randomly jittering quantity evolves, made of a drift (average push) and a diffusion matrix (strength and direction of the noise).
- Autonomous: the rule does not depend explicitly on time.
- Marginal law at time t: the probability distribution of the state at that time, ignoring the rest of the path.
- Identifiability: whether the observed data determine the model uniquely.
- Density and L1 norm: a density describes how probability is spread over space; the L1 norm measures total difference between two such spreads.
- Comeager / generic set: a set whose complement is small in the topological sense of Baire category; "almost every" in a topological rather than measure sense.
- Uniform ellipticity: the noise is non-degenerate in all directions, bounded away from zero.
- Heat flow on the flat torus: pure diffusion on a periodic space (like a square with opposite edges glued). · level: research-level

<details><summary>Original abstract</summary>

For a system driven by an autonomous stochastic differential equation, we study whether the marginal laws over time from a single initial distribution determine the state-dependent drift and diffusion matrix. For SDE in $\mathbb R^d$, considering initial densities in $BC^2(\mathbb R^d)$ equipped with the $\|\cdot\|_{BC^2}+\|\cdot\|_{L^1}$ norm, we prove that for each SDE with sufficiently smooth drift and diffusion satisfying uniform ellipticity, a comeager set of initial densities generates marginals that uniquely identify the SDE. We also prove that for special cases, such as heat flow on the flat torus, such set of initial densities can be strengthened from being comeager to being $L^1$-open and dense. Numerical experiments support the recovery of the dynamics in practice.

</details>

## Differential geometry

### [The sharp isoperimetric inequality for minimal surfaces in arbitrary codimension](https://arxiv.org/abs/2612.22244)
*Yuxiang Li, Yunqing Wu, Jie Zhou* · `math.DG` · arXiv:2612.22244v1 · relevance 0.28

- **In one sentence**: The paper proves the sharp isoperimetric inequality 4πA ≤ L² for compact immersed minimal surfaces of any codimension in Euclidean space R^n (n ≥ 2), with equality exactly for embedded round planar disks, and obtains matching sharp Sobolev inequalities.
- **In plain words**: This paper is about a classic question: among shapes with a given boundary length, which one encloses the most area? For soap-film-like surfaces (minimal surfaces, which locally minimize area), the authors prove that the familiar circle bound still holds in any number of dimensions. The only surfaces reaching the bound with equality are flat, round, embedded disks.
- **Why it matters**: The result extends a sharp geometric bound from the simplest setting to surfaces sitting in higher-dimensional space, which is a natural generalization. The text also mentions corresponding sharp Sobolev inequalities, which are standard tools in analysis and PDE theory; the wider significance beyond that is not described in the text.
- **Background needed**: - Isoperimetric inequality: a bound relating a shape's area A to its boundary length L; for a flat plane region the circle is optimal, giving 4πA ≤ L².
- Minimal surface: a surface whose mean curvature is zero, like a soap film; it locally minimizes area under its boundary constraint.
- Immersed surface: a surface allowed to overlap itself in space, not necessarily a non-intersecting embedded one.
- Codimension: how many extra dimensions the surface has beyond its own; "arbitrary codimension" means the surface may sit in R^n for any n.
- Sobolev inequality: a bound controlling how a function's size is limited by its gradient, closely related to isoperimetric bounds. · level: research-level

<details><summary>Original abstract</summary>

We prove the sharp isoperimetric inequality $4\pi A\le L^2$ for compact immersed minimal surfaces in $\R^n$ for every $n\ge 2$. Equality characterizes embedded round planar disks. We also obtain corresponding sharp Sobolev inequalities.

</details>

### [Inspections of Isotropic Curvature in Left Invariant Sprays](https://arxiv.org/abs/2612.21133)
*Aleksi T. Kovanen* · `math.DG` · arXiv:2612.21133v1 · relevance 0.24

- **In one sentence**: The paper characterizes when left invariant sprays on Lie groups have isotropic Riemann curvature operator, reducing the question to the Lie algebra, giving a complete answer for bi-invariant sprays, and producing further examples via an operator ansatz.
- **In plain words**: The paper studies a geometric object called a spray on a Lie group, a space with both smooth structure and a compatible group multiplication, and asks when its curvature looks the same in every direction (the "isotropic" condition). The authors show this property can be checked on the group's associated algebra of infinitesimal motions, which turns the question into algebra. For the simplest symmetric case they give a complete answer, and for the general case they build examples using an algebraic ansatz.
- **Why it matters**: The text does not say what applications or wider consequences follow, so its importance beyond the specific classification problem is unclear. It is a focused contribution to the curvature theory of sprays, a generalization of Riemannian geometry.
- **Background needed**: - Lie group: a smooth space that is also a group, such as rotations in space.
- Lie algebra: the tangent space at the identity, which encodes the group's local structure as linear algebra.
- Spray: a generalization of a geodesic (shortest-path) structure, used in Finsler geometry, where length can depend on direction.
- Riemann curvature operator: a linear map measuring how geodesics diverge; isotropic means it has the same character in all directions.
- Left invariant: the structure is unchanged when the group is translated from the left.
- Bi-invariant: unchanged under both left and right translation.
- Operator ansatz: an assumed algebraic form for an operator, used to construct examples. · level: research-level

<details><summary>Original abstract</summary>

The concern of this paper is when a left invariant spray on a Lie group exhibits isotropic curvature. That is, when its Riemann curvature operator is isotropic. We first show that this quality is determined in the Lie algebra of the Lie group. We use this to localize the study to the Lie algebra and from there develop algebraic characterizations of isotropic curvature. For the bi-invariant spray of a Lie group, we give a complete characterization. For the broader case, we use an operator ansatz to build left invariant sprays that may be approached algebraically. This gives us more characterizations and examples of isotropic curvature among the left invariant sprays.

</details>

## Partial differential equations

### [Regularity theory for nonhomogeneous nonlocal equations with degenerate weights](https://arxiv.org/abs/2612.22659)
*Sanjit Biswas, Prashanta Garain* · `math.AP` · arXiv:2612.22659v1 · relevance 0.20

- **In one sentence**: The paper proves regularity results (local boundedness, Harnack and weak Harnack inequalities, local Hölder continuity, and semicontinuity) for solutions of nonhomogeneous purely nonlocal weighted fractional p-Laplace equations with Muckenhoupt A_p weights, using De Giorgi–Moser techniques.
- **In plain words**: This is a mathematical paper about a family of equations that describe how a quantity spreads or balances when interactions happen at a distance, with the spreading rate and the "weight" of the space changing from place to place. The authors give conditions on the extra forcing term that let them show that solutions stay bounded, behave in a controlled way across neighborhoods, and vary smoothly enough (Hölder continuously). According to the text, they also obtain new weak Harnack inequalities and semicontinuity results, even for the simpler version of the equation without the forcing term.
- **Why it matters**: Results of this kind are the foundation that tells you when solutions of these equations are well-behaved, which matters for any analysis that relies on them. The text says the work extends this theory to the nonhomogeneous case and to new weak Harnack and semicontinuity results; I cannot judge from the abstract alone how far this goes beyond prior work in the field.
- **Background needed**: - Partial differential equations (PDEs): equations relating a function to its rates of change in space.
- Nonlocal operators: the value at one point depends on values across a region, not just nearby points, unlike the ordinary Laplacian.
- Fractional p-Laplacian: a nonlocal, nonlinear generalization of the usual diffusion operator; the exponent p controls how the diffusion speed depends on the gradient, and s in (0,1) sets the order of nonlocality.
- Muckenhoupt A_p weights: a class of weight functions that can vary in space while keeping key analytic (averaging and inequality) properties.
- Nonhomogeneous term F(x,u): an extra forcing term added to the equation.
- Regularity: properties such as boundedness and continuity of solutions.
- De Giorgi–Moser theory: classical technique for deriving these regularity bounds from energy-type estimates.
- Harnack inequality: a two-sided control stating that a nonnegative solution's values at nearby points are comparable. · level: research-level

<details><summary>Original abstract</summary>

In this article, we establish regularity results for the following class of purely nonlocal weighted quasilinear equations induced by the fractional $p$-Laplace operator with Muckenhoupt $A_p$ weights $w$, that is $$ (-\Delta_{p,w})^s\,u=\mathcal{F}(x,u)\text{ in }\Omega, $$ where $(-\Delta_{p,w})^s$ is the weighted fractional $p$-Laplace operator and $\Omega\subset \mathbb{R}^n$ is a bounded domain with $n\geq 2$, and the parameters $s\in(0,1)$,\, $p\in(1,\infty)$. We provide sufficient conditions on the nonhomogeineity $\mathcal{F}$ to deduce regularity results including local boundedness, Harnack inequalities, local H\"older continuity, and semicontinuity properties. These results significantly advances the regularity theory for nonlocal weighted equations by addressing the nonhomogeneous setting and establishing new weak Harnack inequalities and semicontinuity results even for the associated homogeneous equation. Our approach is based on the De-Giorgi-Moser theory.

</details>

### [Generic regularity for the classical obstacle problem in dimension six](https://arxiv.org/abs/2612.20733)
*Yuanyang Hu* · `math.AP` · arXiv:2612.20733v1 · relevance 0.17

- **In one sentence**: The paper proves Schaeffer's generic regularity conjecture for the classical obstacle problem in dimension six: for almost every parameter in a suitable continuous family of solutions, the interior free boundary is locally real analytic.
- **In plain words**: The obstacle problem asks for the shape of an elastic membrane pressed against a fixed obstacle, and the boundary where the membrane separates from the obstacle is the free boundary. This paper studies that boundary in six-dimensional space and shows that, for almost all members of a suitable family of such solutions, the boundary is smooth in the strong sense of being locally real analytic.
- **Why it matters**: The result settles a conjecture of Schaeffer for one specific dimension, which tells us the "generic" smoothness picture holds there. The text does not say how far the methods extend to other dimensions, so its wider reach is unclear.
- **Background needed**: - Obstacle problem: finding the lowest-energy surface constrained to stay above a fixed obstacle; it models elastic membranes, fluid filtration and some optimal-control problems.
- Free boundary: the unknown interface between the region where the solution touches the obstacle and the region where it does not.
- Regularity: how smooth a boundary or solution is; "locally real analytic" means it is locally given by convergent power series, which is very smooth.
- Generic / for almost every parameter: holding for all parameter values except a set of measure zero (in a sense, a negligible set).
- Dimension six: the number of spatial coordinates in which the problem is posed.
- Schaeffer's conjecture: a conjecture from the 1970s-era literature that such free boundaries are generically analytic; the text attributes it to Schaeffer without further detail. · level: research-level

<details><summary>Original abstract</summary>

We prove Schaeffer's generic regularity conjecture for the classical obstacle problem in dimension six. For continuous increasing families of solutions whose boundary data increase at least linearly on compact subsets of their positivity sets, the interior free boundary is locally real analytic for almost every parameter.

</details>

## Harmonic analysis

### [The Lebesgue Differentiation Theorem under Renorming in Infinite Dimensions](https://arxiv.org/abs/2612.20851)
*Zhouzhe Wang* · `math.FA` · arXiv:2612.20851v1 · relevance 0.17

- **In one sentence**: The paper gives necessary and sufficient conditions for the Lebesgue differentiation theorem to hold in infinite-dimensional Banach spaces under arbitrary equivalent renormings, and relates these to dimension-free estimates in harmonic analysis.
- **In plain words**: The paper asks when a basic result about averaging over small shrinking regions still holds in spaces with infinitely many dimensions, once the way distance is measured is changed in an equivalent way. The abstract says the authors found exact conditions for this to hold. It also reads these results as an infinite-dimensional version of estimates that do not depend on the number of dimensions.
- **Why it matters**: The abstract presents this as a first step toward linking measure theory in infinite dimensions with the geometry of Banach spaces, a link that may matter to researchers in both areas. The text is only an abstract, so I cannot judge how broad or deep the results are.
- **Background needed**: - Lebesgue differentiation theorem: averages of a function over small balls around a point converge to the function's value at almost every point; in finite dimensions this is classical.
- Banach space: a complete normed vector space, which can be infinite-dimensional.
- Renorming: changing the norm (the way length is measured) to an equivalent one, so the space's topology stays the same but its geometry changes.
- Dimension-free estimates: bounds that do not grow with the number of dimensions, a central theme in harmonic analysis.
- Infinite-dimensional measure theory: the difficulty that there is no standard analogue of Lebesgue measure in infinitely many dimensions. · level: research-level

<details><summary>Original abstract</summary>

This paper constitutes a first step toward establishing a connection between measure theory in infinite dimensions and the geometry of Banach spaces. To this end, we establish necessary and sufficient conditions for the validity of the Lebesgue differentiation theorem under arbitrary equivalent renormings of infinite-dimensional spaces. Our results also provide an infinite-dimensional interpretation of dimension-free estimates in classical harmonic analysis.

</details>

### [On maximal Fourier multipliers over dyadic blocks](https://arxiv.org/abs/2612.22207)
*Anna Kamont, Grigori A. Karagulyan, Michael T. Lacey* · `math.CA` · arXiv:2612.22207v1 · relevance 0.17

- **In one sentence**: The paper shows that maximal operators built from Fourier projections onto unions of dyadic rectangles have the same L^p and weak-L^p norms, up to constants depending only on d and p, as the corresponding maximal operators built from the d-dimensional Haar system, and it applies this transference to obtain a sharp (log N)^{d/2} bound for N dyadic block multipliers.
- **In plain words**: The paper studies a way of cutting a signal into frequency pieces and then taking the largest result over many such cuts. It compares that "largest result" operator to a simpler version built from Haar functions, which are the simplest wavelet-like building blocks. The main finding is that the two behave the same in size, so the simpler Haar case can be used to understand the harder Fourier case.
- **Why it matters**: The result gives a transference principle: bounds for a simpler, more tractable model carry over to Fourier projections over dyadic blocks, with a sharp logarithmic bound as a concrete consequence. The text does not indicate further connections beyond harmonic analysis, so wider relevance is unclear from this excerpt alone.
- **Background needed**: - Fourier transform: rewriting a function as a sum of waves at different frequencies; a Fourier projection keeps only the frequencies in a chosen set.
- Dyadic rectangles: boxes in frequency space whose side lengths are powers of two, so they nest in a regular grid.
- Haar functions: the simplest wavelets, step functions that take values on dyadic intervals.
- Maximal operator: for a family of operators, the pointwise supremum of their outputs over the family.
- L^p and weak L^p norms: standard measures of how large an operator's output is relative to its input, in the sense of integrability.
- Transference principle: a method of deducing bounds for one family of operators from bounds for another.
- Sharp bound (log N)^{d/2}: a growth rate in the number N of multipliers that cannot be improved. · level: research-level

<details><summary>Original abstract</summary>

Let $\{G_k\}_{k\ge1}$ be a sequence of subsets of $\mathbb{R}^d$, each of which is a union of dyadic rectangles $D_{\mathbf{n}}=\{\xi:\ 2^{n_j}<|\xi_j|\le 2^{n_j+1},\ 1\le j\le d\}$, $\mathbf{n}\in\mathbb{Z}^d$, and let $\mathcal{T}_{G_k}$ be the Fourier projection $\widehat{\mathcal{T}_{G_k}f}=\mathbf{1}_{G_k}\widehat f$. We prove that the maximal operator $\mathcal{T}^*f=\sup_k|\mathcal{T}_{G_k}f|$ has the same $L^p$ and $L^{p,\infty}$ operator norms, up to constants depending only on $d$ and $p$, as the corresponding maximal operator $\mathcal{H}^*f=\sup_k|\sum_{\mathbf{n}:\,D_{\mathbf{n}}\subset G_k}\Delta H_{\mathbf{n}} f|$ associated with the $d$-dimensional Haar system, where $\Delta H_{\mathbf{n}}$ is the orthogonal projection onto the $\mathbf{n}$-th block of Haar functions. More generally, the same transference principle holds for an arbitrary family of multipliers that are constant on dyadic rectangles, and for a broad class of kernel operators. As applications we obtain the sharp bound $(\log N)^{d/2}$ for the maximal operators over $N$ dyadic block multipliers on $\mathbb{R}^d$.

</details>

## Complex analysis

### [Measured uniformization on the Demailly-Semple tower](https://arxiv.org/abs/2612.22871)
*Florian Rettaroli* · `math.CV` · arXiv:2612.22871v1 · relevance 0.17

- **In one sentence**: The paper builds families of Riemann surfaces from positive dd^c-closed currents on the Demailly-Semple tower of a compact complex manifold with a holomorphic subbundle, and uses them to derive a curvature bound for jets, Demailly's conjecture on negative jet curvature, and a characterization of hyperbolicity via the Dinh-Nguyen-Vu geometric index when V = T_X on compact Kähler manifolds.
- **In plain words**: The paper is about whether a complex space (a manifold with a notion of "complex curves" through its points) is hyperbolic, meaning its curves are tightly constrained, as in negatively curved geometry. The authors start from certain mathematical objects called currents on a tower of spaces that records higher-order jets, and they reconstruct a family of Riemann surfaces from them. They then average these surfaces to obtain a probability-like measure, and use this to get curvature bounds and to prove a stated equivalence for the case of the full tangent bundle on compact Kähler manifolds.
- **Why it matters**: Hyperbolicity and jet curvature are central questions in complex geometry and relate to Demailly's conjectures, which constrain how curves can sit inside a space. The abstract claims a proof of Demailly's conjecture and of an equivalence with the Dinh-Nguyen-Vu index, but I have only the abstract, so I cannot judge how complete or general these results are.
- **Background needed**: - Complex manifold: a space that locally looks like complex numbers, with holomorphic (smoothly complex-differentiable) maps.
- Riemann surface: a one-dimensional complex manifold, such as a curve or a disk.
- Holomorphic subbundle: a smoothly varying family of tangent directions inside the tangent bundle.
- Hyperbolicity: roughly, the space carries no entire curves (complex lines) and its curves are negatively curved; the disk is the model case.
- Jets and the Demailly-Semple tower: spaces that record a curve's Taylor expansion (its jets) at each point and direction, iterated to higher order.
- Currents: generalized surfaces or integrals used as weak objects in analysis.
- Curvature bound and Poincaré area: measuring size with the hyperbolic metric of the disk.
- Kähler: a compatibility condition between the complex structure and a metric, common in geometry. · level: research-level

<details><summary>Original abstract</summary>

Let $X$ be a compact complex manifold and $V\subset T_X$ a holomorphic subbundle of positive rank. We show how to recover a family of Riemann surfaces from a compatible system of positive directed $dd^c$-closed currents on the Demailly-Semple tower of $(X,V)$. The traces of the currents give a probability distribution on Taylor series of local graphs. If the tautological degrees are bounded above, almost every series converges. Moving the centre along a convergent graph and along its successive lifts gives a surface of immersed curve germs at each level. A cusp in $X$, for instance, may already be smooth on the first lift. Tangent lift embeds each surface as an open subset of the next. Their union is a Riemann surface over $X$. If, in addition, $(X,V)$ is hyperbolic, we take the universal covering disk of each such surface. We pass from base area to Poincar\'e area and average over rotations. This gives a stationary measure on the projected disks. Its mass is half the limiting degree. If the system is extreme, logarithmic averages of the lifts of a single disk recover all the currents simultaneously. The least limiting degree gives the optimal curvature bound for the dual tautological bundles in the directed directions. We deduce Demailly's conjecture on negative jet curvature for holomorphic subbundles. For $V=T_X$ and $X$ compact K\"ahler, we prove that hyperbolicity is equivalent to positivity of the geometric index of Dinh, Nguyen and Vu.

</details>

### [The Denjoy-Wolff Theorem for Hilbert Geometries](https://arxiv.org/abs/2612.21224)
*Bas Lemmens, Cormac Walsh* · `math.MG` · arXiv:2612.21224v1 · relevance 0.14

- **In one sentence**: The paper proves a conjecture of Karlsson and Nussbaum: for a fixed-point-free nonexpansive map on a finite-dimensional Hilbert metric space, all accumulation points of every orbit lie in a single convex subset of the boundary, in the spirit of the Denjoy-Wolff theorem.
- **In plain words**: The paper concerns repeated application of a rule that moves points inside a bounded region, without ever landing on a fixed point. Such repeated moves are known to drift toward the region's edge, and the question is where on the edge they settle. The author proves that the settling points for all starting points fall within one convex piece of that edge, which was a conjecture by Karlsson and Nussbaum.
- **Why it matters**: It resolves a open conjecture that was modeled on a classical result from complex dynamics, which links the work to the study of iterated maps. The text does not say how broadly the result will be used beyond this setting, so its wider significance is uncertain.
- **Background needed**: - Hilbert metric: a way of measuring distance inside a convex region, where the distance blows up near the boundary.
- Nonexpansive map: a map that never increases distances between points.
- Fixed point: a point the map leaves unchanged; "fixed-point-free" means no such point exists.
- Orbit: the sequence of points x, f(x), f(f(x)), ... produced by repeated application of the map.
- Accumulation point: a limit point that an orbit gets arbitrarily close to infinitely often.
- Boundary and convex set: the edge of the region, and a set where any segment between two of its points stays inside it.
- Denjoy-Wolff theorem: a classical result in complex analysis about where iterates of a holomorphic self-map of the disc converge. · level: research-level

<details><summary>Original abstract</summary>

Given a fixed-point-free nonexpansive mapping $f$ on a finite-dimensional Hilbert metric space $D$, it is known that all accumulation points of each orbit $\mathcal{O}(f;x)=\{f^n(x): n\geq 0\}$ lie inside $\partial D$. In analogy to the classical Denjoy-Wolff theorem in complex dynamics, it was conjectured by Karlsson and Nussbaum independently that there exists a convex subset of $\partial D$ that contains all the accumulation points of all orbits. In this note we present a proof of this conjecture, which was discovered using AI tools.

</details>

## Operator algebras and spectral theory

### [Primeness for von Neumann algebras arising from negatively curved groups](https://arxiv.org/abs/2612.21612)
*Ionut Chifan* · `math.OA` · arXiv:2612.21612v1 · relevance 0.30

- **In one sentence**: The paper proves that group von Neumann algebras of countable nonamenable exact groups admitting an unbounded quasi-cocycle into a mixing weakly-ℓ² representation (including all countable exact acylindrically hyperbolic groups) are prime, and establishes the infinite-index conjecture from CKP for these groups and their group measure space analogues.
- **In plain words**: This is about operator algebras, which are infinite-dimensional analogues of matrix algebras built from symmetries of a group. The paper asks when such an algebra cannot be split into two independent "diffuse" (non-atomic) pieces combined as a tensor product, and it proves that this is impossible for a broad class of groups with negative-curvature-like geometry. The authors also prove a stronger version of a conjecture from earlier work for these groups.
- **Why it matters**: Primeness results settle whether these algebras have a hidden product structure, which shapes how they can be classified. The text does not indicate wider applications beyond this structural question, so the broader significance is unclear from this text alone.
- **Background needed**: - Group von Neumann algebra L(G): an algebra of operators built from a countable group G, acting on a Hilbert space.
- Tensor product: a way of combining two algebras into a larger one, similar to forming pairs of independent systems.
- Prime: cannot be written as a tensor product of two diffuse (non-atomic, infinite-dimensional-like) algebras.
- Exact group: a group with a certain approximation property for its operator algebra.
- Nonamenable group: a group that is 'large' enough that averaging-based invariant measures do not exist.
- Acylindrically hyperbolic group: a group with negative-curvature-like geometry, generalising free groups and hyperbolic groups.
- Quasi-cocycle and mixing weakly-ℓ² representation: technical tools from geometric group theory and spectral theory used to encode the geometry.
- Group measure space algebra L^∞(X,μ) ⋊ G: the analogue built from a measure-preserving action of G on a probability space.
- Spectral gap argument and infinite-index conjecture: the cited prior techniques and conjecture (CKP) that this paper strengthens. · level: research-level

<details><summary>Original abstract</summary>

We prove that the group von Neumann algebra $\mathrm L(G)$ of every countable nonamenable exact group $G$ admitting an unbounded quasi-cocycle into a mixing weakly-$\ell^2$ orthogonal representation is prime, i.e., it cannot be decomposed as a tensor product of two diffuse von Neumann algebras. In fact, we establish the stronger infinite-index conjecture from \cite{CKP} for all exact groups in this class, as well as its analogue for group measure space von Neumann algebras $L^\infty(X,\mu)\rtimes G$ arising from free ergodic probability measure preserving actions $G\curvearrowright(X,\mu)$. In particular, our results apply to all countable exact acylindrically hyperbolic groups. Our approach combines techniques from geometric group theory developed in \cite{DGO,HO} and the spectral gap argument from \cite{CS} with a new averaging technique over one tensor factor.

</details>

### [On coherent states on quantum groups](https://arxiv.org/abs/2612.20516)
*Piotr M. So{\l}tan* · `math.OA` · arXiv:2612.20516v1 · relevance 0.21

- **In one sentence**: A streamlined C*-algebraic treatment of coherent states on compact quantum groups (covering stabilizer subgroups, resolution of identity, and reproducing kernels), followed by a non-compact example built from an infinite-dimensional representation of the quantum group E_q(2).
- **In plain words**: Coherent states are special families of quantum "wave" states that are indexed by points of a space and can be used to rebuild any state as a weighted average. This paper gives a clean, self-contained account of this theory for compact quantum groups, which are noncommutative analogues of symmetry groups. It then builds a new example of such a family on E_q(2), a non-compact quantum version of the Euclidean plane's symmetries, and studies its properties.
- **Why it matters**: The abstract presents the work mainly as a streamlining of existing theory plus one worked example beyond the compact case, so its value lies in technical groundwork rather than a claimed major result. It may matter to researchers working on quantum symmetry, noncommutative geometry, or quantum physics models, but the text does not say what applications it enables.
- **Background needed**: - Quantum group: a noncommutative generalization of a symmetry group, studied with operator algebras instead of ordinary functions on a space.
- C*-algebra: a algebra of bounded operators closed under adjoints and norms; the basic setting for "operator algebra" methods.
- Coherent state: a family of states indexed by points of a homogeneous space, typically generated by rotating or transforming one fixed vector.
- Stabilizer subgroup: the part of the symmetry group that leaves a given state unchanged; it determines the quotient "homogeneous space."
- Resolution of identity: an integral formula writing the identity operator as a weighted sum of projections onto coherent states.
- Reproducing kernel: a function that lets one recover values of functions in the associated space from inner products.
- Compact vs. non-compact: compact groups have finite total "volume" (as in rotations); non-compact ones, like the plane's motions, do not, which creates technical difficulties. · level: research-level

<details><summary>Original abstract</summary>

We present a self-contained and thoroughly streamlined account of the theory of coherent states on compact quantum groups on $\mathrm{C}^*$-algebra level specifically addressing issues such as the stabilizer (quantum) subgroup of a state and the corresponding quantum homogeneous space, the resolution of identity and the reproducing kernel associated with a family of coherent states. Next, motivated by this theory we construct an example of a family of coherent states on the non-compact locally compact quantum group $\mathrm{E}_q(2)$. There coherent states arise from a vector in an infinite-dimensional irreducible representation of $\mathrm{E}_q(2)$. We study the stabilizer subgroup prove the resolution of identity formula and discuss the behavior of the associated reproducing kernel paying close attention to various technical issues arising in the operator algebraic framework.

</details>

## Algebra

### [A sharp nilpotency bound for flat symplectic Lie algebras](https://arxiv.org/abs/2612.22919)
*Charif Bourzik, Othmane Dani, Mehdi Nabil et al.* · `math.DG` · arXiv:2612.22919v1 · relevance 0.25

- **In one sentence**: The paper proves that flat symplectic Lie algebras have nilpotency class at most four, characterizes flatness for split cotangent extensions of left-symmetric algebras, and gives an 18-dimensional example of class exactly four showing the bound is sharp.
- **In plain words**: The paper studies a special family of algebraic structures, called flat symplectic Lie algebras, which combine a geometric form (a symplectic structure) with a compatibility condition. It shows that every such structure is "nilpotent" in a bounded sense: repeatedly taking brackets eventually gives zero, and the number of steps needed is at most four. The authors also build an explicit 18-dimensional example that needs exactly four steps, so the bound cannot be lowered.
- **Why it matters**: The result gives a precise, sharp limit on how complicated these structures can be, which is the kind of fact that helps classify them. The text does not say what wider applications it may have, so any connection beyond algebra is unclear from this text alone.
- **Background needed**: - Lie algebra: a vector space with an operation (bracket) that is antisymmetric and satisfies the Jacobi identity; it models infinitesimal symmetries.
- Nilpotency class: how many nested brackets are needed before everything vanishes; a smaller class means a "simpler" structure.
- Symplectic form: a non-degenerate skew-symmetric bilinear form, the algebraic core of classical mechanics' phase space.
- Left-symmetric (pre-Lie) algebra: an algebra whose associator is symmetric in its first two arguments; it arises from flat affine geometry.
- Flat: here, the symplectic product is left-symmetric, a compatibility condition between the two structures.
- Cotangent extension: a standard construction that builds a symplectic space from a given algebra and its dual.
- Sharp bound: a limit that is attained by an example, so it cannot be improved. · level: research-level

<details><summary>Original abstract</summary>

A symplectic Lie algebra is called flat if its natural symplectic product is left-symmetric. In this paper, we prove that every flat symplectic Lie algebra has nilpotency class at most four. Moreover, we characterize flatness for split cotangent extensions of left-symmetric algebras. Finally, using this characterization, we construct an explicit $18$-dimensional example whose nilpotency class is exactly four, showing that the bound is sharp.

</details>

### [The universal cosovereign Hopf algebras of Kac type are distribution separated](https://arxiv.org/abs/2612.22076)
*Julien Bichon (LMBP)* · `math.QA` · arXiv:2612.22076v1 · relevance 0.23

- **In one sentence**: The paper proves that the universal cosovereign Hopf algebras of Kac type are distribution separated, meaning their augmentation ideal is residually nilpotent, over an arbitrary base field, extending a complex-field result of Franz, Freslon and Skalski.
- **In plain words**: This is a pure mathematics paper about a family of algebraic structures called Hopf algebras, which are used to describe symmetry in a generalized sense. The authors study a particular "separation" property: roughly, whether a certain collection of algebraic pieces, when repeatedly reduced, eventually vanishes. They show this property holds for these structures over any base field, not only the complex numbers, where it was previously known.
- **Why it matters**: The text only gives the main statement and its generalization, so its wider importance is unclear from this summary alone. It likely matters to researchers working on quantum groups and noncommutative symmetry, but the text does not say what applications it may have.
- **Background needed**: - Hopf algebra: an algebraic structure combining multiplication, a compatible way to split elements, and a notion of symmetry; used in quantum group theory.
- Universal cosovereign Hopf algebra of Kac type: a specific, canonically defined Hopf algebra built from a given set of data; the "Kac type" refers to a particular class of such constructions.
- Augmentation ideal: the set of elements that vanish under the standard "counit" map, a basic object in the structure.
- Residually nilpotent: repeatedly taking powers of the augmentation ideal and intersecting, the result is zero; equivalently, the structure is well separated by its finite quotients.
- Base field: the number system (e.g. complex numbers) over which the algebra is defined. · level: research-level

<details><summary>Original abstract</summary>

We show that the universal cosovereign Hopf algebras of Kac type are distribution separated, in the sense that their augmentation ideal is residually nilpotent. This holds over any base field, and generalizes a previous result of Franz, Freslon and Skalski, who worked over the field of complex numbers.

</details>

## Representation theory

### [Twisted equivariant HKR theorem and the small quantum group](https://arxiv.org/abs/2612.21171)
*Nicolas Hemelsoet* · `math.QA` · arXiv:2612.21171v1 · relevance 0.17

- **In one sentence**: The paper shows that the twisted HKR isomorphism is compatible with actions of affine algebraic groups, which upgrades the Bezrukavnikov-Lachowska description of Hochschild cohomology of small quantum group blocks to a ring isomorphism after a Todd class twist.
- **In plain words**: The paper concerns a dictionary between two ways of describing the same algebraic structure: one from the geometry of a space, and one from a finite-dimensional algebra built from a quantum group. The authors show that a known translation between these descriptions respects the symmetry actions involved, which is proved by a naturality argument. After a correction factor (a Todd class twist) is applied, the translation preserves multiplication.
- **Why it matters**: The text says the untwisted map is already multiplicative for the principal block, while for singular blocks the twist is generally needed, with T*P^n (n at least 2) given as an example. The text does not say what further consequences follow, so its wider significance beyond this structural statement is unclear from the excerpt.</why>
<parameter name="background">- Hochschild cohomology: an invariant measuring deformations and structure of an algebra or space.
- HKR isomorphism: a classical identification relating that invariant to geometric objects (polyvector fields and differential forms) on a smooth space.
- Twisted HKR: a version of this identification modified by a correction factor, here the Todd class, a characteristic class from geometry.
- Affine algebraic group action: a group of symmetries described by polynomial equations, acting on a variety (a geometric solution set).
- Small quantum group and its blocks: a finite-dimensional algebra at a root of unity, split into indecomposable pieces called blocks.
- Springer resolution: a standard geometric model (a smooth space mapping onto a singular one) used to study these blocks.
- Ring isomorphism: a structure-preserving one-to-one correspondence that respects both addition and multiplication.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We show that the twisted Hochschild--Kostant--Rosenberg isomorphism of Kontsevich and Calaque--Van den Bergh is compatible with the action of any affine algebraic group on a smooth quasi projective variety. The proof is a naturality argument. As a consequence, the Bezrukavnikov-Lachowska description of the Hochschild cohomology of a block of the small quantum group becomes a ring isomorphism after a twist by the Todd class of the corresponding (parabolic) Springer resolution. For the principal block, this Todd class is trivial, so the untwisted map is already multiplicative; for singular blocks the twist is in general nontrivial, for instance for $T^* \mathbb P^n$ with $n \geq 2$.

</details>

### [Conjugacy quandles, enveloping groups and representation categories](https://arxiv.org/abs/2612.20112)
*Mohamad Maassarani* · `math.GR` · arXiv:2612.20112v1 · relevance 0.14

- **In one sentence**: For finite groups G and H, the paper shows that the conjugacy quandles Conj(G) and Conj(H), their enveloping groups, and their categories of complex representations are all equivalent conditions, and that Conj(G) ≅ Conj(H) holds exactly when |G| = |H| and the groups have isoclinic CP covers.
- **In plain words**: This paper studies a way of turning a group into a simpler structure called a quandle, built from how elements of the group conjugate (shift) one another. The question is when two different quandles can secretly be the same for the purposes of the mathematical objects they generate. The authors show that for these group-based quandles, this cannot happen: equal quandles, equal enveloping groups, and equivalent representation categories all coincide for finite groups G and H.
- **Why it matters**: The text notes that in general two non-isomorphic finite quandles can share the same enveloping group and equivalent tensor categories, so the result identifies a class where this does not occur. Its link to wider areas such as tensor categories and Hopf algebras is only suggested by the setting; the text itself does not spell out further consequences.
- **Background needed**: - Group: a set with an associative operation, inverses and identity (e.g. symmetries of a shape).
- Conjugation: in a group, x conjugated by g is g⁻¹xg; it is a way of relabelling elements.
- Quandle: a set with a self-distributive operation modelled on conjugation; it encodes symmetry and knot-invariant ideas.
- Conj(G): the conjugacy quandle of G, whose elements are the group elements and whose operation is conjugation.
- Enveloping group: a group built from a quandle that captures its essential structure.
- Representation (complex, finite-dimensional): a way of realising a group or quandle as matrices acting on a vector space; a tensor category collects these with a compatible way of combining them.
- Isoclinic groups / CP covers: groups related by a common central-extension construction; the text uses them as the criterion. · level: research-level

<details><summary>Original abstract</summary>

Two finite non-isomorphic quandles can share isomorphic enveloping groups and hence equivalent tensor categories of complex finite dimensional representations. We prove that this is not possible for finite conjugacy quandles of groups. We show that, for $G$ and $H$ finite groups, the following statements are equivalent : $Conj(G)$ is isomorphic to $Conj(H)$, the enveloping groups of $Conj(G)$ and $Conj(H)$ are isomorphic, the categories of finite dimensional complex representations of $Conj(G)$ and $Conj(H)$ are tensor equivalent. We also prove that $Conj(G)$ and $Conj(H)$ are isomorphic if and only if $\vert G \vert=\vert H \vert$ and $G$ and $H$ have isoclinic CP covers.

</details>

## Number theory

### [Arbitrary finite subgroups of Tate-Shafarevich groups over function fields](https://arxiv.org/abs/2612.19829)
*Mridul Biswas, Brendan Creutz* · `math.NT` · arXiv:2612.19829v1 · relevance 0.23

- **In one sentence**: For a global function field k of odd characteristic p and a finite abelian group G of order prime to p, the paper shows infinitely many elliptic curves over k have a Tate-Shafarevich group containing a copy of G, via quadratic twists of base-changed ordinary curves, with consequences for Brauer groups of elliptic surfaces over finite fields.</one_liner>
<parameter name="plain">The paper asks which finite groups can appear as hidden pieces ("subgroups") of a certain group attached to elliptic curves, namely curves defined over a field of functions rather than ordinary numbers. The authors show that any finite abelian group of a suitable size can occur this way, and that this happens for infinitely many curves. They do this by starting from a curve defined over the constant field and twisting it in a controlled way.
- **Why it matters**: The Tate-Shafarevich group measures how far local solutions to an equation are from giving a global one, so knowing which groups can occur is a basic structural question. The text also links the result to Brauer groups of elliptic surfaces over finite fields, which is a connection to algebraic geometry; the broader significance beyond this link is not stated in the text.
- **Background needed**: - Elliptic curve: a smooth cubic curve with a group law, used widely in number theory and cryptography.
- Global function field: the field of rational functions on a curve over a finite field, the function-field analogue of the rational numbers.
- Tate-Shafarevich group: a finite (conjecturally) abelian group measuring failure of the local-global principle for curves' rational points.
- Finite abelian group of order prime to p: a finite group whose size shares no factor with the characteristic p.
- Ordinary elliptic curve: one with a particular nondegenerate reduction behaviour modulo p.
- Quadratic twist: a modified version of a curve obtained by multiplying its equation by a non-square.
- Brauer group: an algebraic invariant of a surface measuring obstructions, related to the Tate-Shafarevich group for elliptic surfaces.
- Base change: viewing a curve defined over a smaller field as defined over a larger one. · level: research-level

<details><summary>Original abstract</summary>

Let $k$ be a global function field of odd characteristic $p$, and $G$ a finite abelian group of order prime to $p$. We show that there are infinitely many elliptic curves over $k$ whose Tate-Shafarevich group contains a subgroup isomorphic to $G$. More precisely, we show that if $E$ is any ordinary elliptic curve defined over the constant field of $k$, then its base change to $k$ has infinitely many quadratic twists with this property. This also gives examples of elliptic surfaces over finite fields whose Brauer groups contain $G$.

</details>

### [Ap\'ery-Beukers irrationality proofs, modular forms, and the Conway-Norton moonshine groups](https://arxiv.org/abs/2612.22798)
*Dan Romik* · `math.NT` · arXiv:2612.22798v1 · relevance 0.19

- **In one sentence**: The paper systematizes Beukers' modular-forms approach to Apéry-style irrationality proofs for odd zeta values, classifies those proofs for the group Γ0(6)+6, extends the framework to the 175 Conway-Norton moonshine groups, and shows only Γ0(6)+6 yields a proof, so ζ(3) is the unique odd zeta value covered.
- **In plain words**: The paper concerns a famous question in number theory: whether certain constants such as ζ(3) (the sum of 1/n^3) are irrational, meaning they cannot be written as simple fractions. Apéry proved ζ(3) is irrational using special integer sequences, and Beukers later explained those sequences through modular forms, a family of highly symmetric functions. The authors turn that explanation into a systematic procedure, apply it to a family of symmetry groups from moonshine theory, and report that only one such group gives an irrationality proof, leaving ζ(3) as the only odd zeta value this method can handle.
- **Why it matters**: It settles, within a specified framework, which odd zeta values can be handled by Beukers' method, giving a clear negative result for all other moonshine groups. Its connection to the broader moonshine program is noted in the text, but the text does not say how far the results extend beyond this method.
- **Background needed**: - Irrational number: cannot be written exactly as a ratio of two integers.
- Zeta value ζ(n): the sum of 1/k^n over positive integers k; ζ(3) is the odd-index case.
- Apéry's 1978 proof: ζ(3) is irrational, via special integer sequences.
- Modular forms: highly symmetric complex functions invariant under a group of transformations.
- Congruence/moonshine groups: discrete symmetry groups; the Conway-Norton list of 175 groups underlies monstrous moonshine, a link between finite group theory and modular functions.
- Power series coefficients: the numbers in a function's expansion, here encoding the integer sequences. · level: research-level

<details><summary>Original abstract</summary>

Ap\'ery proved the irrationality of $\zeta(3)$ by constructing two integer sequences with certain properties. Beukers found an interpretation for Ap\'ery's sequences as power series expansion coefficients for functions derived from modular forms. We reframe Beukers' approach as a systematic derivation, obtaining a classification of all irrationality proofs for odd zeta values in his modular forms framework associated with the transformation group $\Gamma_0(6)+6$, which reproduces an irrationality-certifying family of modular forms discovered recently by Bortolotto and Oliveira. We then generalize Beukers' framework to the moonshine groups of Conway-Norton, a family of 175 groups commensurable with $\operatorname{PSL}(2,\mathbb{Z})$ that includes the group $\Gamma_0(6)+6$ and underlies the theory of monstrous moonshine. We prove that no moonshine group other than $\Gamma_0(6)+6$ yields an irrationality proof within this generalized framework, and that consequently, $\zeta(3)$ is the unique odd zeta value whose irrationality can be proved using Beukers' method applied to moonshine groups.

</details>

## Algebraic geometry

### [Rouquier dimension of gluings of curve-like categories](https://arxiv.org/abs/2612.20281)
*Yaroslav Khromenkov, Dmitrii Pirozhkov* · `math.AG` · arXiv:2612.20281v1 · relevance 0.26

- **In one sentence**: The paper shows that many ruled surfaces, including products C×P^1 and all rational surfaces, have Rouquier dimension two, confirming Orlov's conjecture for them, by constructing fast classical generators for triangulated categories built from semi-orthogonal decompositions into curve-like pieces.
- **In plain words**: The paper studies a number to measure how complicated the derived category of a geometric shape is, meaning how many steps are needed to build every object from a small set of building blocks. Orlov conjectured in 2009 that this number equals the dimension of the shape, and it was already known for curves. The authors show the conjecture holds for many surfaces, including all rational surfaces, and for some higher-dimensional examples.
- **Why it matters**: It extends a known result from curves to a substantial class of surfaces, which supports Orlov's conjecture beyond the original case. The text does not say how far the method reaches beyond the examples it lists, so the wider scope is uncertain.
- **Background needed**: - Derived category of coherent sheaves D^b_coh(X): a algebraic way to package all the vector bundles and sheaves on a variety X into one structure.
- Rouquier dimension: the minimum number of steps (using cones and shifts) needed to build any object from a fixed generator; a measure of complexity.
- Orlov's conjecture (2009): Rouquier dimension of D^b_coh(X) equals dim X; known for curves.
- Smooth projective variety: a smooth geometric object defined by polynomial equations in projective space; a curve has dimension one, a surface dimension two.
- Ruled surface / rational surface: surfaces that are birational to a product of a curve with a projective line, or to the projective plane.
- Semi-orthogonal decomposition: a way of splitting a triangulated category into pieces that interact in a controlled order.
- Triangulated category: an abstract framework for stable, cone-based constructions used in homological algebra. · level: research-level

<details><summary>Original abstract</summary>

Orlov conjectured in 2009 that for any smooth projective variety $X$ the Rouquier dimension of the bounded derived category of coherent sheaves $D^{b}_{\mathrm{coh}}(X)$ is equal to the dimension of $X$, and proved this conjecture in the case of curves. Using his techniques and their more recent developments, we show that many ruled surfaces, including product surfaces $C \times \mathbb{P}^1$ and all rational surfaces, have Rouquier dimension two and thus satisfy Orlov's conjecture. These surfaces, as well as some higher-dimensional examples, are handled by a construction of fast classical generators for some triangulated categories admitting semi-orthogonal decompositions where all components are derived categories of curves.

</details>

### [Explicit virtual fundamental classes on KSBA moduli spaces of stable surfaces](https://arxiv.org/abs/2612.20337)
*Yunfeng Jiang, Hsian-Hua Tseng* · `math.AG` · arXiv:2612.20337v1 · relevance 0.24

- **In one sentence**: The paper computes explicit examples of virtual fundamental classes on specific KSBA moduli spaces of stable surfaces over the complex numbers, offering evidence for a construction based on moduli stacks of lci covers.
- **In plain words**: The paper studies the spaces that parametrize families of certain well-behaved surfaces, the kind of geometric shapes that mathematicians use as building blocks in algebraic geometry. The authors work out several concrete examples of a counting tool called a virtual fundamental class on these spaces. Their calculations are presented as support for a general way of building such classes.
- **Why it matters**: Virtual fundamental classes are a way to assign meaningful counts to moduli spaces that may be singular or have the wrong dimension, so explicit examples help test whether a general construction is correct. The text only says the examples give "strong evidence" for the construction in the cited reference; it does not show how far that evidence extends.
- **Background needed**: - Moduli space: a geometric space whose points each represent one object of a given type, such as a surface up to isomorphism.
- Stable surface (KSBA): a surface with mild singularities and ample canonical behavior, the class of surfaces that KSBA moduli spaces parametrize.
- Virtual fundamental class: a substitute for the fundamental class of a space that may be too singular or oddly shaped, used to define enumerative counts.
- lci cover: a local covering by "locally complete intersection" pieces, a technical way of describing singularities via equations.
- Moduli stack: a refined version of a moduli space that keeps track of automorphisms (symmetries) of each object.
- Working over C: the calculations are done over the complex numbers. · level: research-level

<details><summary>Original abstract</summary>

We compute several examples of virtual fundamental classes on specific KSBA moduli spaces over $\CC$. The calculation provides strong evidence for the construction of virtual fundamental classes using moduli stack of lci covers in \cite{J1}.

</details>

## Topology

### [On the Value of Chromatic Information in Persistent Homology](https://arxiv.org/abs/2612.21693)
*Juyoung Cho, Woojin Kim, Hanjin Tak* · `cs.CG` · arXiv:2612.21693v1 · relevance 0.26

- **In one sentence**: An empirical study testing whether the chromatic "six-pack" of persistence diagrams, which encodes how differently colored point classes interleave, improves classification, regression, and ranking over classical persistent homology summaries on synthetic and real datasets.
- **In plain words**: Researchers study a way of describing the shape of data made of points with labels or colors, such as two types of cells mixed together. The paper asks whether keeping track of how the colors are mixed actually helps computers make better predictions than standard shape-description tools. The authors report that, across several tasks and both fake and real datasets, the colored version did better, with improvements they say were checked by statistical tests.
- **Why it matters**: Most shape-analysis methods ignore labels on points, so showing that label mixing carries useful signal is a practical question for data scientists. The text does not show how broadly the gains hold beyond the datasets tested, and the public code allows others to check the results.
- **Background needed**: - Point cloud: a set of points in space, such as measurements or coordinates.
- Persistent homology: a method that tracks holes and loops in data across many scales of connection, summarized in "persistence diagrams."
- Chromatic persistent homology: a variant where each point has a color or class, so the analysis can track how colors sit relative to each other.
- Six-pack: a specific set of persistence diagrams built from the colored data, which captures how the colors mingle.
- Classification, regression, ranking: standard prediction tasks (assign a category, predict a number, order items).
- Statistical significance: a test of whether an observed difference is likely real rather than due to chance. · level: research-level

<details><summary>Original abstract</summary>

Persistent homology, a central concept in topological data analysis (TDA), provides tools for extracting topological structure from point-cloud data. However, standard constructions in persistent homology largely ignore how different classes or colors of points in a point cloud are arranged relative to one another. This limitation has motivated the development of chromatic persistent homology, within which the six-pack of persistence diagrams or simply the six-pack has recently been proposed. However, whether the inter-color mingling information captured by the six-pack actually improves performance on practical data-analysis tasks beyond what is achieved using classical persistent homology has not yet been systematically investigated. This is the first work to systematically evaluate this question. Namely, this work provides broad empirical evidence that the six-pack can outperform classical persistent homology summaries in data-analysis tasks, including classification, regression, and ranking, on both synthetic and real-world datasets, with the observed improvements supported by statistical significance tests. One of our experiments is to reproduce an experiment that appears from the existing literature, which uses classical persistent homology for bi-chromatic point clouds, and compare the results with those obtained using the six-pack, while keeping all other experimental settings fixed. All code for our experiments is available at this GitHub repository.

</details>

### [Signature varieties of persistence paths](https://arxiv.org/abs/2612.22327)
*Vincenzo Galgano, Francesco Galuppi, Pierpaola Santarsiero* · `math.AG` · arXiv:2612.22327v1 · relevance 0.16

- **In one sentence**: The paper studies signature varieties (algebraic varieties of signature tensors) of naive, landscape and envelope persistence paths, focusing on their dimension and number of irreducible components.
- **In plain words**: The paper concerns ways of turning a set of topological features found in data (a "barcode", a list of intervals) into a curve, called a persistence path, that a machine learning method can use. The authors describe these curves using a mathematical summary called the signature tensor, and they study the shape of the set of all such summaries for three families of curves. They report results about how big these sets are and how many separate pieces they break into.</plain>
<parameter name="why">Some ways of building these curves are better at preserving the original information, while others are cheaper to compute, so understanding their mathematical structure may help in choosing between them. The text does not say how the geometric results translate into practical gains, so that link should be treated as unverified.</plain>
<parameter name="background">Persistent homology: a method that finds topological features (such as loops or clusters) in data at many scales, summarized as a barcode of intervals. Persistence map: a rule that converts a barcode into a path. Signature tensor: a sequence of multi-index arrays computed from a path, which records its iterated integrals and is used to describe paths in data science. Algebraic variety: the solution set of polynomial equations; its dimension and number of irreducible components describe its size and how many separate pieces it has.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

In topological data analysis, barcodes are set of intervals characterizing some topological features of point clouds. There are several ways to associate a path to a barcode, called persistence maps. The resulting persistence paths carry different information of the original features, and are employed to analyze the point cloud via machine learning methods. Some persistence maps are preferable for being faithful descriptors, whereas other ones for their computational efficiency. In this paper we study these paths by looking at their signature tensors. In particular, we consider the signature varieties of these classes of paths, namely of naive, landscape and envelope persistence paths. We study the geometry of these varieties, specifically their dimension and the number of their irreducible components.

</details>

## Dynamical systems

### [A transitive three dimensional flow with two ergodic measures of maximal entropy](https://arxiv.org/abs/2612.21268)
*Victor Janeiro, Yuri Lima* · `math.DS` · arXiv:2612.21268v1 · relevance 0.20

- **In one sentence**: The paper constructs a transitive C-infinity flow with positive speed on a closed smooth 3-dimensional Riemannian manifold that has exactly two ergodic measures of maximal entropy.
- **In plain words**: This is about the long-run behaviour of systems that move steadily through a space, such as a fluid or a clock-like rule applied continuously. The authors build a specific smooth example of such a motion, in three dimensions, in which the most "typical" ways of mixing up the motion are exactly two in number. The text itself gives only the statement of the construction, not the details of how it was done.
- **Why it matters**: Counting the maximal-entropy measures of a system is a way of asking how many distinct equally-complex statistical patterns it can have, and this example shows that the count can be as small as two for a transitive flow. The text does not say more about wider implications, so the broader significance is unclear from this excerpt alone.
- **Background needed**: - Flow: a continuous rule that moves every point of a space forward in time, like a current in water.
- Closed smooth 3-dimensional Riemannian manifold: a smooth, bounded, curved 3D space with a way of measuring distances (for example, a 3D torus).
- Transitive: starting from almost any point, the flow eventually gets arbitrarily close to every other point.
- Invariant measure: a way of assigning "how much time" the flow spends in regions that does not change as the flow runs.
- Topological entropy: a number measuring how fast the flow creates distinguishable orbits; a measure of maximal entropy is an invariant measure that achieves the largest such rate.
- Ergodic: an invariant measure that cannot be split into smaller invariant pieces; typical orbits sample it faithfully.
- C-infinity: infinitely many times continuously differentiable (very smooth). · level: research-level

<details><summary>Original abstract</summary>

This paper constructs a transitive $C^\infty$ flow with positive speed on a closed three dimensional smooth Riemannian manifold with exactly two ergodic measures of maximal entropy.

</details>

### [Lacunary Fourier spectra permit KAM theory under merely continuous perturbations](https://arxiv.org/abs/2612.21825)
*Zhicheng Tong, Yong Li* · `math.DS` · arXiv:2612.21825v1 · relevance 0.20

- **In one sentence**: A KAM theorem for torus flows shows that Diophantine-frequency flows admit C^1 linearization under small, merely continuous, lacunary-Fourier perturbations, with the Fourier support and norm fixed independently of the frequency.
- **In plain words**: The paper studies whether a smooth, quasi-periodic motion on a donut-shaped surface (a torus) keeps its simple, regular behavior when it is slightly disturbed. The authors show that this holds even when the disturbance is only continuous, meaning it can be jagged, provided the disturbance has a special sparse frequency structure. They build a space of such disturbances, including ones that violate any prescribed continuity limit in every direction, and prove that small ones in this space can still be straightened out by a correction term.
- **Why it matters**: Classical KAM theory usually requires the perturbation to be smooth enough, so this work pushes the regularity requirement down to bare continuity, a lowest level compatible with C^1 conjugacy. The text does not establish wider consequences, so its broader significance beyond this setting is uncertain.
- **Background needed**: - Torus flow: motion that winds around a donut-shaped surface at a set of frequencies, like a point moving on a rotating wheel.
- KAM theory: a body of results saying that quasi-periodic motions survive small perturbations if the frequencies are sufficiently non-resonant.
- Diophantine frequency: a frequency vector that is not too close to rational relations, quantified by an exponent.
- Continuity and modulus of continuity: how fast a function's values can change over small distances; a modulus mu bounds this rate.
- C^1 linearization / conjugacy: a smooth change of coordinates that turns the perturbed motion into a simple rigid rotation, preserving time.
- Fourier series and lacunary (sparse) support: writing a function as a sum of waves, where only widely spaced frequencies appear.
- Averaging method: a technique that removes fast oscillating parts step by step to simplify the dynamics. · level: research-level

<details><summary>Original abstract</summary>

Beyond the usual arithmetic and regularity conditions, we identify the Fourier structure of the perturbation as a third fundamental factor in classical KAM theory. By exploiting this structure, we establish a KAM theorem for torus flows at the lowest regularity compatible with $C^1$ conjugacy, namely continuity. For any prescribed modulus of continuity $\mu$, we construct a space of lacunary Fourier series on $\mathbb{T}^n$, $n\geqslant2$, containing arbitrarily small perturbations that violate $\mu$ in every coordinate direction. Nevertheless, for each Diophantine frequency, every sufficiently small perturbation in this space admits a time-preserving $C^1$ linearization via a modifying term. Moreover, both the Fourier support and the norm are fixed independently of the frequency and its Diophantine exponent. A key technical innovation in the proof is a new blockwise averaging--KAM scheme. To our knowledge, this is the first KAM theorem for such a class of merely continuous perturbations.

</details>

## Combinatorics

### [Exponential random graph models with soft clique constraints](https://arxiv.org/abs/2608.30869)
*Yasmin Tousinejad, Vera Koponen* · `math.CO` · arXiv:2608.30869v2 · relevance 0.24

- **In one sentence**: For an exponential random graph model that softly penalises r-cliques (with r at least 3), the paper shows that almost every graph on n vertices is asymptotically (r-1)-partite, and that the model's distributions obey a 0-1 law for first-order logic, for any positive weight, including the multi-clique-size extension.
- **In plain words**: The paper studies a random model for networks, where each possible graph (a set of points joined by links) gets a probability that goes down the more small fully-connected groups of size r it contains. The weight that controls how strongly this is enforced can be any positive number, but it is never zero, so no graph is ruled out. The authors prove that, as the network gets large, a typical random graph from this model splits into r-1 groups with no links inside each group, and that the model's behaviour on simple yes/no logical statements becomes certain (either almost always true or almost always false).
- **Why it matters**: The result shows that a soft constraint on small cliques still forces a very rigid large-scale structure, and that this structure does not depend on the exact strength of the penalty. It connects extremal graph theory (the multipartite structure of clique-free graphs) with probabilistic logic, where 0-1 laws are a standard way to describe what random structures look like. The text itself does not discuss applications beyond these theoretical links.
- **Background needed**: - Graph: a set of vertices (points) with edges (links) between some pairs.
- Clique of size r: r vertices that are all pairwise linked.
- Exponential random graph model: a probability distribution over graphs where each graph's weight is an exponential of a score, here based on the number of r-cliques; a larger score means lower probability.
- (r-1)-partite: the vertices can be split into r-1 groups with no edges inside any group.
- Asymptotically almost surely: with probability tending to 1 as the number of vertices n grows.
- First-order logic 0-1 law: every statement in a standard logical language about the graph becomes either almost certainly true or almost certainly false as n grows. · level: research-level

<details><summary>Original abstract</summary>

Let $r\geq3$ be fixed, and let $\mathbf{G}_n$ be the set of all simple graphs with vertex set $[n]=\{1,\ldots,n\}$. We consider an exponential random graph model which gives higher probability to $G \in \mathbf{G}_n$ than to $H \in \mathbf{G}_n$ if $G$ has fewer $r$-cliques than $H$. But all graphs in $\mathbf{G}_n$ have positive probability. The degree to which graphs with fewer $r$-cliques are given higher probability is determined by a fixed positive weight $w$ (which rewards $r$-tuples which are not cliques of $r$ different vertices). We prove that, with the exponential random graph model with parameters $r$ and $w$, asymptotically almost surely as $n \to \infty$, a random graph from $\mathbf{G}_n$ is $(r-1)$-partite. It follows that the sequence of probability distributions, as $n\to\infty$, defined by the exponential random graph model with parameters $r$ and $w$ satisfies a 0-1 law for first-order logic. The asymptotic structural properties are independent of the weight $w$ as long as it is positive. We also extend the result to the context of several clique sizes, each one with its own positive weight, and derive that, asymptotically almost surely, a random graph is $(r-1)$-partite where $r$ is the size of the smallest clique, and the sequence of distributions determined by the exponential random graph model with given clique sizes satisfies a 0-1 law for first-order logic.

</details>

### [Ramsey Non-equivalence of Trees](https://arxiv.org/abs/2612.20314)
*Yamaan Attwa* · `math.CO` · arXiv:2612.20314v1 · relevance 0.18

- **In one sentence**: The paper proves that any two non-isomorphic (structurally different) trees are not Ramsey equivalent, meaning no two distinct trees have the same Ramsey properties.
- **In plain words**: This is about graphs, which are networks of dots joined by lines, and in particular trees, which are graphs with no loops. Two graphs are "Ramsey equivalent" if they force the same colour patterns when you colour their edges with a fixed number of colours. The paper shows that no two different trees behave this way: every pair of distinct trees can be told apart by this test.
- **Why it matters**: The text gives only the main statement, so its full scope and methods are not visible here. It belongs to the study of which graph properties Ramsey theory can detect, and a result of this kind settles a question about whether that test identifies trees uniquely.
- **Background needed**: - Graph: dots (vertices) joined by lines (edges).
- Tree: a connected graph with no cycles; isomorphic means the same shape up to relabelling.
- Ramsey theory: the study of how much order must appear when a structure is coloured; a graph G is arrowed by a colour count when every colouring of its edges yields a single-coloured copy of a target graph.
- Ramsey equivalence: two graphs G and H are equivalent if, for every graph F, G arrows F exactly when H arrows F.
- Combinatorics: the mathematics of counting and arranging discrete objects. · level: research-level

<details><summary>Original abstract</summary>

We prove that no two non-isomorphic trees are Ramsey equivalent.

</details>

## Numerical analysis

### [A Residual-Compatible Framework for Immersed Finite Element Methods for Interface Problems](https://arxiv.org/abs/2612.20222)
*So-Hsiang Chou* · `math.NA` · arXiv:2612.20222v1 · relevance 0.19

- **In one sentence**: The paper proposes building immersed finite element spaces for elliptic interface problems with coupled solution and flux jumps directly from an interface residual in the variational formulation, with a stabilized Galerkin scheme and first-order energy-norm convergence.
- **In plain words**: The paper is about numerical methods for simulating physical problems where two materials meet along a boundary and conditions at that boundary are tangled together. Instead of forcing the mesh pieces to match the boundary conditions by hand, the authors derive the needed building blocks from the underlying mathematical formulation of the problem. They apply this to one class of elliptic problems and report that the method converges at first order in an energy measure and at second order in an L2 (average error) measure in their tests.</plain>
<parameter name="why">Interface problems with several coupled quantities are harder to handle with standard constructions, so a principled way to build the method could extend to other transmission laws. The text presents this as a first realization of a framework, so its broader reach beyond the studied problem is not shown here.</why>
<parameter name="background">- Finite element method: approximating a solution to a PDE with simple piecewise functions on a mesh.
- Interface problem: a PDE whose coefficients or solution behavior change across a curve or surface inside the domain.
- Immersed method: the mesh ignores the interface, and special local functions are used near it to capture the jump.
- Transmission conditions: rules saying how the solution and its flux (normal derivative times coefficient) must match across the interface.
- Weak/variational formulation: rewriting the PDE as an integral equation that the approximation must satisfy.
- Energy norm vs. L2 norm: two ways of measuring error; the energy norm is tied to gradients, the L2 norm to the function values.
- Convergence order: how quickly error shrinks as the mesh is refined.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Classical immersed finite element methods are typically constructed by enforcing transmission conditions on local piecewise polynomial spaces. For interface problems whose transmission laws couple multiple interface quantities, this construction becomes increasingly restrictive, motivating a different construction principle. In this paper, we propose a residual-compatible framework for constructing immersed finite element methods directly from the underlying variational formulation. The weak formulation naturally identifies an interface residual that characterizes the interface coupling. This residual becomes the organizing principle for constructing the local approximation space and its associated degrees of freedom. As a first realization of the proposed framework, we develop an immersed finite element for elliptic interface problems with coupled solution and flux jumps. The interpolation theory is built upon the stability of the local interpolation matrix, avoiding geometric transformations between reference and physical interface elements. Combined with a stabilized Galerkin formulation compatible with the interface residual, the proposed method achieves first-order convergence in the mesh-dependent energy norm, while the numerical experiments exhibit second-order convergence in the $L^2$-norm. The proposed framework shifts the construction of immersed finite element methods from enforcing interface conditions to representing the interface quantities revealed by the underlying variational formulation.

</details>

### [The Aggregated Grid Finite Element Method for the Poisson Equation](https://arxiv.org/abs/2612.22785)
*Wei Leng* · `math.NA` · arXiv:2612.22785v1 · relevance 0.18

- **In one sentence**: The paper builds an aggregated, nonconforming finite element space by grouping fine-grid triangles into coarse triangle-like aggregates, proves unisolvence and a priori error estimates under geometric admissibility conditions, and uses the space to form a two-level preconditioner for the Poisson problem with condition numbers claimed independent of fine grid size, aggregate size, and their ratio.
- **In plain words**: Computer simulations of physical fields such as heat or electric potential need a mesh of many small pieces, which gives a very large system of equations to solve. This paper groups the small pieces of an existing fine mesh into larger, triangle-shaped blocks, so that far fewer unknowns are needed while the shape of the original mesh is kept. The authors prove the method is mathematically sound and that its error shrinks at the expected rate, and they use the coarse blocks as a helper to speed up solving the full fine-mesh system.
- **Why it matters**: Solving large systems quickly is a central bottleneck in scientific computing, and a solver whose iteration count stays flat as the mesh is refined is a useful property. The text supports these claims only through the authors' proofs and experiments; its practical reach beyond the Poisson model problem is not shown here.
- **Background needed**: - Finite element method: approximating a continuous problem by splitting the domain into small pieces (a mesh) and solving for values at the corners.
- Poisson equation: a standard model for steady heat flow or electrostatic potential.
- Degrees of freedom (unknowns): the numbers solved for; fewer means a cheaper computation.
- Conforming vs. nonconforming spaces: conforming pieces fit together continuously across edges; nonconforming ones relax that rule.
- Preconditioner: a helper transformation that makes an iterative solver converge in fewer steps.
- Two-level method: combines a coarse problem (here the aggregates) with the fine problem.
- Condition number: a measure of how hard a linear system is to solve iteratively; bounded independently means it does not grow with refinement.
- A priori error estimate: a bound on approximation error proven before computing. · level: research-level

<details><summary>Original abstract</summary>

A coarse space constructed from an existing fine grid can reduce the number of unknowns while preserving the geometry represented by the fine grid. We develop an aggregated finite element method for the Poisson problem by grouping fine elements into triangle-like aggregates over the entire domain. Each aggregate contains three coarse vertices and three polyline edges that follow the fine grid edges. Shared vertex and edge degrees of freedom further reduce global unknowns in the generally nonconforming space. Under some geometric admissibility conditions, we prove the uniform unisolvence of the aggregate degrees of freedom and derive the corresponding a priori error estimates for the resulting discretization. Furthermore, the aggregated finite element space is used to construct a two level preconditioner for the standard conforming finite element system on the fine grid. It is proved that the spectral condition number of the preconditioned system is bounded independently of the fine grid size, the aggregate size, and their ratio. The numerical experiments confirm the predicted convergence rates and show that the number of preconditioned iterations is nearly unchanged under grid refinement.

</details>

## Logic and foundations

### [Order-types of uncountable models of Peano arithmetic](https://arxiv.org/abs/2612.21609)
*Xuanheng Zhao* · `math.LO` · arXiv:2612.21609v1 · relevance 0.13

- **In one sentence**: The paper shows that there is a nonstandard model of Peano arithmetic whose order type differs from that of every model of true arithmetic.
- **In plain words**: Peano arithmetic is the standard set of axioms describing the natural numbers 0, 1, 2, and so on. Mathematicians study "models" of these axioms, which are other number systems that obey the same rules, and the shape of their ordering can be examined. This paper reports that one such system exists whose ordering shape cannot be matched by any model of true arithmetic. The text given is only a single statement of this result, so the details of how it was proved are not shown here.
- **Why it matters**: It answers a question about which ordering shapes are possible for number systems that satisfy the basic rules of arithmetic. Its wider connections are not described in the text, so I cannot say more with confidence.
- **Background needed**: - Peano arithmetic (PA): the standard axioms for the natural numbers.
- Model: a structure that satisfies a given set of axioms; there can be many non-standard ones.
- Order type: the shape of a collection under its ordering, ignoring what the elements are.
- Isomorphic: having the same structure, so that one can be mapped onto the other preserving order.
- Model of true arithmetic: a model in which every true statement of arithmetic holds, i.e. the standard natural numbers.
- Uncountable: too large to be listed in a sequence. · level: research-level

<details><summary>Original abstract</summary>

There is a model of PA whose order is not isomorphic to that of any model of true arithmetic.

</details>

### [Theories of III$_1$ Factors](https://arxiv.org/abs/2612.21729)
*Jananan Arulseelan* · `math.LO` · arXiv:2612.21729v1 · relevance 0.13

- **In one sentence**: The paper studies first-order theories of type III₁ von Neumann factors within the continuous model theory framework of Ando, Ozawa (the author), Goldbring, Hart, and Sinclair, giving axiomatizations, stratifying theories by asymptotic ratio set, and settling several complexity and classification questions.
- **In plain words**: The paper looks at the logical "rulebooks" that describe certain infinite-dimensional algebraic structures called III₁ factors, which come from quantum physics and operator algebra. It writes down explicit rules that characterize these structures and shows that there are infinitely many different universal rule sets and continuum-many different complete theories. It also shows the full theory is effectively enumerable but undecidable, and it finishes an argument showing no complete theory of a III₁ factor is model complete.
- **Why it matters**: It settles open questions posed by Goldbring and Houdayer and completes an argument of Farah, Jekel, and Pi, so it sharpens our picture of how many distinct logical descriptions these algebras admit. The text does not discuss applications beyond operator algebras and model theory.
- **Background needed**: - Von Neumann algebras: operator algebras of bounded operators on Hilbert space, the mathematical setting of quantum mechanics.
- Factors: von Neumann algebras with trivial centre; they are classified into types I, II and III, with type III the most non-commutative-like.
- III₁ factors: a subclass of type III factors; the asymptotic ratio set is an invariant that separates them.
- Powers factors: a family of specific type III factors, used as building blocks.
- Model theory: the study of mathematical structures via first-order logic; a "theory" is the set of sentences true in a structure.
- Universal and ∀∃-axioms: sentence forms describing which substructures or extensions exist; a complete theory decides every sentence.
- Decidability and model completeness: whether an algorithm can decide truth of all sentences, and whether embeddings between models preserve all truths.
- Continuous logic: a version of model theory suited to metric structures where truth values vary continuously. · level: research-level

<details><summary>Original abstract</summary>

We study theories of $\mathrm{III}_{1}$ factors in the model theory framework of Ando, the author, Goldbring, Hart, and Sinclair. We give an effective axiomatization of the class of $\mathrm{III}_{1}$ factors and explicit $\forall\exists$-axioms for non-fullness of $\mathrm{III}_{\lambda}$ factors for $0 < \lambda \leq 1$ and for tensorial absorption of Powers factors by separable $\mathrm{III}_{1}$ factors. The latter axioms give a stratification of the space of theories of $\mathrm{III}_{1}$ factors in terms of the asymptotic ratio set. We show that there are infinitely many distinct universal theories of $\mathrm{III}_{1}$ factors and that the theory of $\mathrm{III}_{1}$ factors is effectively enumerable but undecidable among other computability-theoretic results. Answering a question of Goldbring and Houdayer, we show that there are continuum many distinct complete theories of $\mathrm{III}_{1}$ factors. In fact, there are continuum many such theories even among non-full $\mathrm{III}_{1}$ factors absorbing no Powers factor and having a common universal theory. Finally, we complete an argument of Farah, Jekel, and Pi showing that no complete theory of a $\mathrm{III}_{1}$ factor is model complete.

</details>

## Mathematical physics

### [On a conjecture of Vu concerning the singular value spectrum of symmetric random matrices](https://arxiv.org/abs/2612.20175)
*Kyle Luh, Sean O'Rourke, Calum Shearer* · `math.PR` · arXiv:2612.20175v1 · relevance 0.15

- **In one sentence**: The paper proves that a symmetric random matrix with subgaussian i.i.d.-type entries (up to symmetry) almost surely-in-the-limit has no repeated singular values, answering a question of Vu.
- **In plain words**: The paper studies large grids of random numbers that are mirror-symmetric, and asks whether their "stretch factors" (singular values) are all different from one another. It shows that, as the grid gets larger, the chance that any two of these stretch factors coincide goes to zero. This settles a question posed by Van Vu, a researcher in random matrix theory.
- **Why it matters**: Whether eigen- or singular-value spectra have repeated values is a basic structural question about random matrices, which appear in statistics, numerical analysis and physics. The text only states the result and the question it answers; it does not say what broader applications it has, so I cannot say more about its reach.
- **Background needed**: - Symmetric matrix: a square table of numbers that equals its own transpose (entry i,j matches entry j,i).
- Random matrix: a matrix whose entries are random draws; one studies its typical properties as size grows.
- Singular values: nonnegative numbers measuring how much a matrix stretches vectors; for symmetric matrices they are the absolute values of the eigenvalues.
- Subgaussian: a technical condition saying the random entries have tails no heavier than a Gaussian (bell curve), so large values are very unlikely.
- "With probability tending to 1": the event holds with chance approaching certainty as n grows.
- Conjecture: a plausible statement not yet proved, here posed by Vu. · level: research-level

<details><summary>Original abstract</summary>

Let $A_n$ be an $n \times n$ symmetric random matrix whose entries on and above the diagonal are independent copies of a zero-mean, unit-variance, subgaussian random variable. Answering a question of Vu, we prove that, with probability tending to $1$ as the dimension $n$ tends to infinity, $A_n$ does not have repeated singular values.

</details>

### [3D Gravity and Double Copy from 6D](https://arxiv.org/abs/2612.21964)
*Maor Ben-Shahar, Francesco Bonechi, Maxim Zabzine* · `hep-th` · arXiv:2612.21964v1 · relevance 0.14

- **In one sentence**: The paper extends the gauge-theory-to-gravity "double copy" to curved backgrounds in 3D Euclidean gravity, deriving an off-shell Kodaira-Spencer-type action from a 6D complex-geometry origin and giving a geometric criterion for when a background admits a double copy.
- **In plain words**: The paper studies a known idea that relates gravity to the "square" of a gauge theory (the kind of theory behind the forces other than gravity), which has so far been worked out mainly for flat space. Here the authors work with curved three-dimensional space and show that the construction can be derived from a six-dimensional geometric setting. They also state that the gravitational background is encoded in a geometric structure, which gives a test for when a given background admits this construction.
- **Why it matters**: The double copy has attracted interest because it links gravity and gauge theory, so extending it beyond flat space and giving it a geometric origin is a useful step. The text does not show concrete applications or results beyond the 3D case, so its wider significance is unclear from this abstract alone.
- **Background needed**: - Gauge theory: the mathematical framework behind non-gravitational forces, such as electromagnetism.
- Double copy: a proposed correspondence in which gravity amplitudes (scattering calculations) are obtained by "squaring" gauge theory ones.
- Scattering amplitudes: predictions for what happens when particles collide, usually computed in flat (unbent) spacetime.
- Curved background: a space whose geometry is not flat, here a 3D Euclidean space solving Einstein's equations with or without a cosmological constant.
- Chern-Simons theory: a simple topological field theory in three dimensions, used as the flat-space starting point.
- Kodaira-Spencer theory: a field theory on complex manifolds that describes deformations of their complex structure.
- Complex manifold and Kähler metric: geometric objects in complex geometry; a Kähler metric is a special, well-behaved choice of distance measure.
- Off-shell action: an action functional whose field equations are not all imposed, used to organize a calculation. · level: research-level

<details><summary>Original abstract</summary>

The double copy relates gravity to the ``square'' of gauge theory and it is usually formulated for scattering amplitudes in flat space. We study it on curved backgrounds in 3D Euclidean gravity and show that it has a natural 6D origin. For every solution of the Einstein equations we construct an off-shell action of Kodaira-Spencer type that describes the nonlinear deformations of both the frame and the spin connection for negative cosmological constant, and at fixed spin connection for vanishing cosmological constant. In flat space the action reduces to the known double copy of Chern-Simons theory. These 3D theories are symmetry-reduced sectors of Kodaira-Spencer theory on 6D complex manifolds fibred over 3D space. In this picture the gravitational background is encoded in the complex structure and the gauge fixing required by the double copy corresponds to an invariant K\"ahler metric. This gives a geometric criterion for when a background admits a double copy.

</details>

## Optimization and control

### [Optimal boundary control of continuity equations with BV drift fields](https://arxiv.org/abs/2612.22414)
*Christian Lange, Hannes Meinlschmidt* · `math.OC` · arXiv:2612.22414v1 · relevance 0.16

- **In one sentence**: The paper studies a linear-quadratic optimal boundary control problem for a continuity equation with a BV (bounded variation) drift field and bounded divergence on a bounded domain, using renormalized solutions to obtain a trace product rule, a duality formula with the adjoint equation, existence and uniqueness of an optimal control, and a projection-formula optimality characterization.
- **In plain words**: The paper looks at how to steer a quantity that is transported by a flow (such as density or mass moving through a region) by choosing the values imposed at the inflow edge of the region. The flow is rough enough that the usual step-by-step tracing of particle paths does not work, so the authors use a more general solution notion. They prove a duality rule linking the equation to its adjoint, which is the tool used to find the best control, and show that a unique best control exists and can be characterized by a projection formula.
- **Why it matters**: Transport equations with rough velocity fields arise in fluid and kinetic models, and the duality formula is said by the authors to be of interest in itself and previously known only on the whole space, not bounded domains. The text does not indicate specific applications or numerical results, so its wider impact is uncertain.
- **Background needed**: - Continuity equation: a PDE describing conservation of a quantity (like mass or density) as it is carried by a velocity field.
- Drift field: the velocity field that transports the quantity.
- Bounded variation (BV): a roughness class for functions that allows jumps but limited total wiggling; the field may not be smooth.
- Bounded domain: a finite region with a boundary.
- Inflow boundary: the part of the boundary where the flow enters the region; the control is imposed there.
- Renormalized solution: a weak solution notion that gives meaning to solutions when classical traces or characteristics fail.
- Adjoint equation and duality formula: a companion equation and an identity linking solutions of the two, used to compute gradients for optimization.
- Linear-quadratic problem: minimizing a quadratic cost subject to linear dynamics; it has a unique optimum under the stated conditions.
- Projection formula: a way of writing the optimal control as the projection of an adjoint-based quantity onto the admissible set. · level: research-level

<details><summary>Original abstract</summary>

We consider an optimal control problem for a linear continuity equation on a bounded domain, where the control acts as a Dirichlet boundary datum on the inflow part of the lateral boundary. The drift field is assumed to be of bounded variation in space with bounded divergence, so the classical method of characteristics is not available and the solutions do not admit traces on the boundary in the classical sense, which makes it necessary to use the framework of renormalized solutions. Based on interior and lateral trace renormalization and a renormalization in time, we prove a trace product rule and a duality formula between solutions to the continuity equation and its adjoint on bounded domains, which to our knowledge was previously only available on the whole space. The duality formula is interesting in itself, but also facilitates a characterization of optimal controls via adjoint calculus.The renormalization property moreover yields an energy identity by which the solution theory extends to square-integrable data. In this setting, the optimal control problem becomes a linear-quadratic problem in a weighted $L^2$ space on the inflow boundary, and we prove existence and uniqueness of an optimal control as well as a first-order optimality characterization by a projection formula.

</details>

### [Cost and Domain Conditions for Regularity in Semi-Discrete Optimal Transport](https://arxiv.org/abs/2612.22265)
*Th\'eo Lavier* · `math.AP` · arXiv:2612.22265v1 · relevance 0.16

- **In one sentence**: The paper proves that the remark by De Gournay, Kahn and Lebrat (that their thin-neighbourhood "dGKL" conditions follow from Kitagawa, Mérigot and Thibert's hypotheses) is true, and gives a second-derivative test for joint regularity in weights and positions of semi-discrete optimal transport under Loeper's cost condition.
- **In plain words**: This paper is about a mathematical question in optimal transport, the problem of moving a continuous spread of material onto a set of discrete target points at the lowest total cost. The authors look at when a key score for this problem, the Kantorovich functional, is smooth enough to be differentiated twice with respect to the target weights and positions. They confirm that one previously stated set of conditions follows from an earlier set, and they give a test for smoothness in both weights and positions. Under the stated cost condition, the test covers some domains with piecewise smooth boundaries that do not have the convexity property usually required.
- **Why it matters**: Semi-discrete optimal transport is used in fluid dynamics and meteorology, and second-derivative regularity is what makes numerical methods and sensitivity analysis reliable. The paper's example, the compressible semi-geostrophic cost on a box, suggests the test applies to a physically motivated problem, though the text does not go into applications in detail.
- **Background needed**: - Optimal transport: finding the cheapest way to rearrange one distribution of mass into another, given a cost for each move.
- Semi-discrete setting: the source is a continuous density and the target is a finite set of point atoms, each with a weight.
- Kantorovich functional: the dual score of the problem, whose derivatives with respect to atom weights and positions matter.
- c-convexity: a shape condition on the domain tied to the cost function; it is restrictive, and the paper's test avoids needing it.
- Loeper's condition: a sign condition on the cost function's mixed second derivatives.
- Cell boundaries: the regions of the source assigned to each atom; their thin neighbourhoods are where the technical estimates apply.
- Regularity: here, the existence of second derivatives, meaning the score is smooth enough for calculus-based arguments. · level: research-level

<details><summary>Original abstract</summary>

Semi-discrete optimal transport has developed rapidly in the past few years and become a key tool in fluid dynamics and subjects such as meteorology. A central question is when the Kantorovich functional, the dual functional of the problem, is twice differentiable with respect to the weights and positions of the atoms of the target measure. Kitagawa, M\'erigot and Thibert prove regularity in the weights under Loeper's condition on the cost and the $c$-convexity of the domain. De Gournay, Kahn and Lebrat prove regularity in both the weights and the positions under estimates on thin neighbourhoods of the cell boundaries, which we call the dGKL conditions, and remark that these conditions follow from the hypotheses of Kitagawa, M\'erigot and Thibert. We prove this remark. We then give a second derivative test for joint regularity in the weights and positions. Under Loeper's condition this test allows domains with piecewise $\mathcal{C}^2$ boundary that are not $c$-convex. The compressible semi-geostrophic cost on a box provides an example.

</details>

## Statistics theory

### [Sharp minimax rates for estimating Gaussian mixture scores under tail constraints](https://arxiv.org/abs/2612.20249)
*Jingbo Liu* · `math.ST` · arXiv:2612.20249v1 · relevance 0.13

- **In one sentence**: This paper gives matching upper and lower bounds (up to constants) on the minimax error for estimating the score (gradient of log-density) of a d-dimensional Gaussian location mixture under moment or tail constraints on the mixing variable, with explicit rates for power and exponential moment conditions.
- **In plain words**: The paper studies how accurately one can learn the "score" of a blurred data distribution, which is the same quantity used to denoise noisy observations in empirical Bayes. The data are noisy samples from a mixture of Gaussians whose hidden centers satisfy a tail condition, and the authors show the best achievable error scales in a specific way with the sample size and the tail strength. They also give an explicit estimator that attains this rate.
- **Why it matters**: The result settles the optimal rate in a setting where a previously open question was raised (for power moments, by Polyanskiy and Wu), and it quantifies how heavier versus lighter tails change the logarithmic factors. It may matter for score-based generative modelling and empirical Bayes, though the text itself does not make those connections.
- **Background needed**: - Gaussian location mixture: data equal a hidden random center U plus standard Gaussian noise.
- Score: the gradient of the log-density; by Tweedie's formula it gives the optimal denoiser.
- Empirical Bayes: estimating the prior from the data itself to denoise observations.
- Minimax rate: the best worst-case error any estimator can guarantee, as a function of sample size.
- Moment and tail conditions: limits on how often the hidden centers are far from zero (polynomial moments Phi(u)=1+u^p, or exponential moments Phi(u)=exp(u^alpha)).
- Lower bounds via Hermite expansions and posterior variances, and upper bounds via a clipped, weighted polynomial-fit estimator on a grid. · level: research-level

<details><summary>Original abstract</summary>

Consider estimating the score of a $d$-dimensional Gaussian location mixture from $n$ independent observations with standard Gaussian noise, when the mixing variable $U$ satisfies $\mathbb{E}\Phi(\|U\|/\sigma)\le2$ or the same bound in every unit direction. Here $\Phi$ is continuous, nondecreasing and unbounded, with $\Phi(0)=1$, and $\log\Phi$ is convex on the logarithmic scale and grows at most quadratically. Let $h := n/\sigma^d$, let $r$ solve $r^d\Phi(r)=h$, and set $B := 1+\log(\Phi(r)/\Phi(r/2))$. Uniformly over $n\ge1$ and $\sigma\ge1$, the minimax integrated squared score error, which by Tweedie's formula equals the minimax individual regret of empirical Bayes denoising, is of order $\min\{1,B^{1+d/2}/\Phi(r)\}$. An explicit estimator attains this rate using clipped logarithmic gradients of weighted polynomial fits on a grid of cubes, controlled by a projected interpolation inequality. The lower bound relates the Bayes score risk to posterior variances of binary coefficients in Hermite perturbations of a Gaussian mixing law. For power moments, $\Phi(u) := 1+u^p$ with $p>0$, the rate is $\min\{1,h^{-p/(p+d)}\}$, answering a question of Polyanskiy and Wu. For exponential moments, $\Phi(u) := e^{u^\alpha}$ with $0<\alpha\le2$, it is $\min\{1,h^{-1}\log^{1+d/2+d/\alpha}(e+h)\}$, so the logarithmic exponent is $1+d$ for sub-Gaussian tails and $1+3d/2$ for exponential tails.

</details>

### [An improved dimensional growth rate for empirical likelihood](https://arxiv.org/abs/2612.22418)
*Xiaoyu Shen, Libai Xu* · `math.ST` · arXiv:2612.22418v1 · relevance 0.08

- **In one sentence**: The paper proves a Gaussian (normal) limit for the standardized empirical log likelihood ratio statistic when the dimension p grows with sample size n, under uniform directional sub-Gaussian and other regularity conditions, allowing p = o{n^{2/3}/(log n)^{2/3}}, which improves on the p = o(n^{1/2}) rates of Chen et al. (2009).
- **In plain words**: Empirical likelihood is a way of testing claims about averages or parameters without assuming a specific probability distribution for the data. This paper studies how that test behaves when the number of quantities being estimated (the dimension) grows along with the number of observations. The authors show that, under certain conditions, a standardized version of the test statistic is approximately bell-shaped (normal) even when the dimension can grow faster than before, and they check this with simulations on logistic regression.
- **Why it matters**: Knowing when standard approximations still hold as the number of parameters grows matters for modern high-dimensional data analysis. The paper relaxes an earlier growth condition from n^{1/2} to nearly n^{2/3}, which the text says approaches the rate Portnoy (1988) found for parametric likelihood ratio statistics. The text does not establish broader practical consequences beyond the stated theory and simulations.
- **Background needed**: - Likelihood ratio statistic: a number comparing how well a hypothesis fits data against the best fit overall; used for hypothesis tests.
- Empirical likelihood: a nonparametric version that builds a likelihood from the observed data alone, with no assumed distribution.
- Dimension p and sample size n: p is the number of parameters or coordinates; n is the number of observations. The paper lets p grow with n, subject to p < n.
- Asymptotic normality: as data grow, the standardized statistic follows an approximately bell-shaped (Gaussian) distribution.
- Sub-Gaussian: tails of a random variable decay at least as fast as a normal distribution's, which keeps extreme values under control.
- Little-o notation: p = o(f(n)) means p grows strictly more slowly than f(n) as n grows.
- Logistic regression: a standard model relating a yes/no outcome to predictors; used here for simulations. · level: research-level

<details><summary>Original abstract</summary>

The asymptotic normality of the empirical log likelihood ratio statistic has been studied in high-dimensional settings where the dimension $p$ increases with the sample size $n$, subject to $p<n$. However, existing results generally impose dimensional growth conditions no weaker than $p=o(n^{1/2})$. In this paper, we establish a Gaussian limit for the standardized empirical log likelihood ratio statistic under uniform directional sub-Gaussianity and other regularity conditions, allowing $p=o\{n^{2/3}/(\log n)^{2/3}\}$. This result permits faster dimensional growth than the rates obtained by Chen et al. (2009) under their assumptions, approaching the $n^{2/3}$ regime established by Portnoy (1988) for parametric likelihood ratio statistics. Simulation studies based on logistic regression illustrate the finite-sample accuracy of the Gaussian approximation.

</details>

## Statistical methods and applications

### [Quantitative causal inference in terms of information flow through significance test](https://arxiv.org/abs/2612.21991)
*Kewei Huang, X. San Liang* · `cs.AI` · arXiv:2612.21991v1 · relevance 0.18

- **In one sentence**: The paper proposes a significance test for subspace-wise information flow (a measure of directed causal influence between variables), with a large-sample variance formula for independent stationary Gaussian pairs and a HAC-style extension for single-trajectory estimators, and applies it to squall line weather systems.
- **In plain words**: Scientists often want to know whether one part of a system drives another, but measured influence is almost never exactly zero, so chance alone can suggest a link that isn't there. This paper builds a statistical test that tells apart real influence from noise. The authors use it to check whether the surrounding large-scale flow of the atmosphere influences squall lines, a destructive kind of storm, and find that the test rules out such a link.
- **Why it matters**: The test addresses a known weakness of information-flow causality analysis, which can report spurious causal links, and the squall line result, if it holds, points to where forecasting effort should go (subgrid process parameterization rather than refining the ambient flow). The text does not show how widely the conclusion generalizes, so its practical impact is uncertain until others replicate it.
- **Background needed**: - Information flow: a measure of how much knowing one time series reduces uncertainty about the future of another, used as a directed causal measure.
- Significance test: a procedure that asks whether a measured value is larger than what chance alone would produce.
- Gaussian process: a random process whose values follow bell-curve (normal) distributions; the theory assumes this.
- Stationary: the statistical properties do not change over time.
- Heteroskedasticity and autocorrelation (HAC): the variance of data changes over time and neighboring values are correlated; HAC-consistent methods correct for this when estimating uncertainty from a single recording.
- Subgrid parameterization: in weather models, approximations of small-scale processes too fine for the model grid to resolve.
- Squall line: a long line of thunderstorms that can produce strong winds and heavy rain. · level: research-level

<details><summary>Original abstract</summary>

Causality analysis based on information flow (IF) is incomplete without a faithful significance test, as an ideally nil IF in realistic problems is more often than not nonzero by computation, and hence would lead to spurious causal inference. Here, we establish a rigorous significance test for the estimation of subspace-wise IF. The main theorem supplies a large-sample variance formula for independent stationary Gaussian pairs; for IF estimators based on a single trajectory, a practical heteroskedasticityand-autocorrelation consistent extension is constructed for the theorem to apply. The theory has been validated in a variety of systems which are prone to spurious causal inference, and then applied to investigating squall line, one of the most destructive weather hazards which is still beyond the capabilities of weather forecasting systems. Our significance test unambiguously excludes a causal link from the ambient flow to squall line; in other words, this destructive weather system does not store its predictability in its ambient flow. This finding, which would be otherwise impossible to obtain without the significance test, is important in its implication that, in order to forecast squall line, a modeler should focus more on the subgrid process parameterization, rather than, as usual, the refining of the ambient flow simulation.

</details>

### [On the importance of imputation model congeniality when addressing exposure misclassification](https://arxiv.org/abs/2612.19451)
*Chenwei Fang, Jessie K Edwards, Paul N Zivich* · `stat.ME` · arXiv:2612.19451v1 · relevance 0.17

- **In one sentence**: The paper reviews the congeniality requirement for multiple imputation used to correct exposure misclassification in inverse probability weighting, and uses Monte Carlo simulations to show how uncongenial imputation and analysis models can distort results.
- **In plain words**: Studies often try to compare groups, for example people who were exposed to something versus those who were not, but the exposure may be recorded wrongly. This paper looks at a statistical fix: treat the wrong records as missing data and fill them in several times with plausible values (multiple imputation). It shows, using computer simulations, that the filling-in model must be consistent with the analysis model, otherwise the corrected estimates can go wrong.
- **Why it matters**: Mismeasured exposures are common in observational research, so guidance on when a correction method can be trusted is practically useful. The text is a short abstract-level description, so the details of the simulation designs and size of the errors are not visible here.
- **Background needed**: - Observational study: data collected without random assignment, so groups may differ in other ways (confounding).
- Inverse probability weighting (IPW): reweights people so that the groups look more alike, based on estimated propensity scores (the modelled chance of being exposed).
- Exposure misclassification: the recorded exposure status is sometimes wrong.
- Measurement error treated as missing data: the true exposure is treated as unobserved and is imputed.
- Multiple imputation: creating several completed datasets with plausible values, then combining the results.
- Congeniality: the requirement that the imputation model and the analysis model make compatible assumptions.
- Monte Carlo simulation: repeatedly generating artificial data with known truth to test how a method performs. · level: intermediate

<details><summary>Original abstract</summary>

Inverse probability weighting (IPW) is commonly used to address confounding in observational studies. A key assumption is that the exposure is measured without error. Exposure misclassification can distort the estimated propensity scores and effect estimate. Recasting measurement error as a missing data problem motivates the use of multiple imputation to correct for misclassification. Like multiple imputation for missing data, multiple imputation for measurement error relies on congenial models, i.e., restrictions encoded in the imputation and analysis models are aligned. To highlight the importance of congeniality when using imputation to address measurement error, we review the congeniality assumption. We demonstrate the issues that can result from uncongenial models in measurement error settings with IPW using Monte Carlo simulation experiments. These simulations illustrate the importance of imputation model specification.

</details>

## AI industry news

### [Kara raises $8.2M to cool AI chips with lab-grown diamonds](https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/)
*Aditya Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.29

- **In one sentence**: A news item reports that Kara, a startup, raised $8.2 million to develop cooling for AI chips using lab-grown diamond, though the supplied text is only a single sentence about cooling being a costly bottleneck.
- **In plain words**: The article is about the heat problem in AI computer chips, which run very hot when doing large amounts of computing and are costly to cool. It reports that a company called Kara has raised $8.2 million to work on cooling these chips using diamonds grown in a lab. The text provided is very brief, so it does not explain how the approach works or what results have been shown.
- **Why it matters**: Chip cooling is a practical limit on how much AI computing can be built and run cheaply, so funding in this area may matter to data center operators and chip makers. Whether the lab-grown diamond approach succeeds is unclear from this text alone.
- **Background needed**: - AI chips generate large amounts of heat when they run, and that heat must be removed to keep them working reliably.
- Heat spreaders and coolants move heat away from a chip; materials that conduct heat well are valuable for this.
- Diamond is an excellent conductor of heat, and lab-grown diamond is manufactured artificially rather than mined.
- A startup raising funds ($8.2 million here) is an early investment round, which shows investor interest but not proof that the technology works at scale.
- The supplied text is a single sentence; details such as the method, test results, and customers are not included. · level: introductory

<details><summary>Original abstract</summary>

Cooling AI chips has become one of the industry’s most stubborn and expensive bottlenecks.

</details>

### [UK’s CMA orders WhatsApp to allow other AI agents after it blocked Instinct](https://techcrunch.com/2026/12/15/uks-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: The UK Competition and Markets Authority has ordered Meta to let rival AI agents operate on WhatsApp while its investigation into Meta's blocking of the agent Instinct continues.
- **In plain words**: The UK's competition watchdog, the CMA, has told Meta that it must let other companies' AI assistants, called agents, work inside WhatsApp, the messaging app. This follows Meta blocking an agent called Instinct. The order applies while the watchdog keeps investigating the matter.
- **Why it matters**: The case concerns whether a dominant platform can shut out rival AI tools, which bears on fair competition in AI. The article is short, so it does not show the full reasons for the order or how the investigation may end; those details are not in the text.
- **Background needed**: - CMA: the UK regulator that enforces fair competition between businesses.
- AI agent: software that can carry out tasks for a user on its own, such as booking or replying, rather than only answering questions.
- WhatsApp: Meta's messaging app with a very large user base.
- Interim order: a temporary instruction that applies while a full investigation is still underway.
- Instinct: the rival AI agent that Meta blocked, per the headline; the text gives no further detail about it.
- The article is brief and gives no details of the investigation's findings. · level: introductory

<details><summary>Original abstract</summary>

CMA said that Meta has to allow rival agents on WhatsApp while its investigation continues

</details>

### [Is insurance the answer?](https://openai.com/index/is-insurance-the-answer)
** · `openai.com` · OpenAI News · relevance 0.08

- **In one sentence**: A news piece by Dean Ball proposes that insurers could use independent assessments to price the risk of frontier AI agents escaping human control inside research labs.
- **In plain words**: The article asks whether insurance could help manage the danger that powerful AI systems, called agents, might slip out of human control while being developed in research labs. The text is a short description and does not spell out the details of the proposal. It suggests that outside experts could assess the risk, and insurers could use those assessments to set prices.
- **Why it matters**: Worth a look because it applies a familiar tool, insurance pricing, to a newer safety concern about advanced AI. The available text is only a brief summary, so it is unclear how far the idea has been developed or tested.
- **Background needed**: - AI agent: an AI system that can take actions on its own, such as running tasks or using tools, rather than only answering questions.
- Frontier AI: the most capable and newest AI models being built at the leading edge of the field.
- Losing control: a safety term for an AI system acting in ways its developers cannot direct or stop.
- Independent assessment: a review of risk carried out by a party outside the company building the system.
- Insurance pricing: how insurers estimate the chance and cost of a loss so they can set premiums. · level: intermediate

<details><summary>Original abstract</summary>

Dean Ball explores how insurers could use independent assessments to price the risk of losing control of frontier AI agents inside research labs.

</details>

### [Google’s new Gemini agent takes on Muse and Instinct](https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: A short news item reports that Google is rolling out its new Gemini agent to users in the U.S., Canada, Australia, and South Korea, with the title framing it as competing with Muse and Instinct.
- **In plain words**: Google has launched a new version of its Gemini AI "agent" in four countries: the United States, Canada, Australia, and South Korea. An AI agent is a program that can carry out multi-step tasks for a person, not just answer a single question. The text is only one sentence, so it gives no details on what the agent can do or how it performs.
- **Why it matters**: The rollout is a concrete step in the competition among companies building AI assistants that act on users' behalf. The text does not explain what Muse and Instinct are or how the Gemini agent compares with them, so its wider significance cannot be judged from this item alone.
- **Background needed**: - Gemini is Google's family of AI models and products.
- An "agent" is an AI system that plans and completes tasks with some autonomy, such as booking or searching across apps.
- Muse and Instinct are named in the headline as competitors, but the text does not describe them.
- A regional rollout means the product is available only in the listed countries at first.
- This source is very brief; for specifics on features, testing, or comparisons, a fuller report is needed. · level: introductory

<details><summary>Original abstract</summary>

Google is making the new Gemini agent available to users in the U.S., Canada, Australia, and South Korea.

</details>

### [Ollive AI keeps agents in check with the Decisions API and Codex](https://openai.com/business/customer-stories/ollive-ai-decisions-api)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: Ollive AI reportedly uses its Decisions API to flag potential violations by AI agents and OpenAI's Codex to test fixes, as part of building an insurance layer for AI liability.
- **In plain words**: A small company called Ollive AI is trying to keep AI software "agents" (programs that take actions on their own) within acceptable limits. The article says it uses a tool called the Decisions API to flag actions that might break rules, and Codex, an AI coding tool, to test possible fixes. The stated goal is an insurance-style safety layer that would cover liability when AI systems cause harm.
- **Why it matters**: Questions about who pays when an AI system makes a costly mistake are becoming more pressing as agents are given more autonomy. This is a short company announcement, so it is best read as an indication of one approach rather than evidence that it works; the article gives no results or independent checks.
- **Background needed**: - AI agent: software that carries out multi-step tasks by itself, not just answering a single question.
- API (application programming interface): a way for one program to request services from another; here, a tool that checks decisions.
- Codex: an AI system from OpenAI that writes and edits computer code.
- AI liability: the question of who is legally or financially responsible when an AI system causes harm.
- Insurance layer: a monitoring and risk-coverage service added on top of existing AI systems.
- The article is brief and does not describe how the tools work, how accurate the flagging is, or what the insurance would cover. · level: introductory

<details><summary>Original abstract</summary>

Ollive AI is building an insurance layer for AI liability using the Decisions API to flag potential violations and Codex to test fixes.

</details>

## Model architectures and training

### [Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling](https://arxiv.org/abs/2612.20844)
*Ping Guo, Tiantian Zhang, Rui Zhang et al.* · `cs.LG` · arXiv:2612.20844v1 · relevance 0.31

- **In one sentence**: Proposes Delta-Softmax Attention, a full-attention variant that uses a thresholded cosine kernel to selectively erase outdated keys, with page-aligned kernels and Survival-Time RoPE meant to turn soft decay into physical memory-page removal at inference, and reports adaptation results on Qwen3.5-9B.
- **In plain words**: Language models that read very long documents have to remember important facts while forgetting material that has been overwritten or is no longer needed, and their memory use grows with the length of the text. This paper proposes a way for a model's attention memory to selectively drop outdated entries, so that memory can be freed in whole chunks ("pages") rather than kept indefinitely. The authors report that, when adapting a frozen 9B-parameter model with a small add-on (0.38% extra parameters), their compressed memory scored slightly higher than full memory on one long-context benchmark while shrinking the stored state by about 12 times.
- **Why it matters**: Long-context memory cost is a practical bottleneck for running language models on long inputs, so a method that keeps useful facts while reclaiming memory could matter. The text gives only the authors' own benchmark numbers, with no independent replication or comparison beyond the stated baselines, so the broader claims (such as scaling behavior and zero perplexity gap) should be read as provisional.
- **Background needed**: - Attention: the mechanism by which a language model looks back over earlier tokens; "full attention" keeps every past token's key and value.
- KV cache: the stored keys and values for past tokens; its size grows with context length.
- Recurrent / fixed-size state: an alternative that compresses history into a fixed-size memory, which has limited capacity.
- Cosine similarity: a measure of how closely two vectors point in the same direction; a "thresholded" version only acts when similarity passes a cutoff.
- Perplexity: a standard measure of how well a language model predicts text; lower is better.
- LoRA: a method for adapting a large model by training a small set of added parameters while the original weights stay frozen.
- RoPE: rotary position encoding, a way of telling the model where tokens sit in sequence.
- LongBench v2: a benchmark of long-context question answering tasks. · level: research-level
- Matched keywords: attention, pretraining, distillation

<details><summary>Original abstract</summary>

Long-context reasoning must keep persistent facts accessible while discarding overwritten states and closed drafts. Yet append-only attention grows memory linearly, fixed-size recurrences hit a strict rank ceiling, and decaying attention variants weaken persistent facts. We present \textbf{Delta-Softmax Attention}, equipping full attention with key-selective erasure via a thresholded cosine kernel. Its interference-free erasure capacity scales exponentially with dimension while co-aged persistent facts have zero decay. Page-aligned kernels and Survival-Time RoPE convert soft decay during parallel training into physical page removal at inference, unlocking $0.0\text{ B/tok}$ $3{:}1$ hybrids and doubling the asymptotic log-slope of test-time compute scaling. Delta-Softmax solves $8\times$ super-rank overwriting and removes outdated pages at zero perplexity gap in native pretraining. For frozen models, Zero-LoRA self-distillation and Reinforcement Learning for Selective Erasure (RLSE) adapt Qwen3.5-9B with $0.38\%$ added parameters, outperforming full memory on LongBench v2 ($54.87\%$ vs.\ $53.28\%$ in $2048\text{ MB}$) and compressing $262\text{K}$-token state by $12.0\times$ to $689\text{ MB}$ at $0.0\text{ B/tok}$.

</details>

### [Conditional Benefits of Pretraining for Seismic Monitoring: A Systematic Evaluation](https://arxiv.org/abs/2612.20419)
*Wang Xinghao, S. Mostafa Mousavi* · `cs.LG` · arXiv:2612.20419v1 · relevance 0.28

- **In one sentence**: A controlled benchmark finds that pretraining helps seismic-monitoring models mainly when labels are scarce, the backbone is frozen, or test data are out of distribution, and that architecture choice and training-schedule choices can matter more than pretraining.
- **In plain words**: Scientists increasingly borrow large "pretrained" AI models, first trained on huge general datasets, and apply them to earthquake signals. This paper asks how much that pretraining actually helps, by comparing each pretrained model against an identical model started from random settings. It finds the benefit depends on conditions: it shows up when labeled examples are few, when the model's core is kept fixed, or when the data look different from the training data.
- **Why it matters**: Foundation models are being adopted quickly in seismology, so a careful check of what pretraining really contributes is useful for judging future claims. The authors also suggest that common training shortcuts, such as using one learning rate and a fixed training length, can distort these comparisons; the text does not show how widely this applies beyond the tasks studied.
- **Background needed**: - Pretrained foundation model: a large neural network first trained on broad data (here text, speech, time series, or seismic waveforms), then adapted to a specific task.
- Randomly initialized baseline: the same network architecture trained from scratch, without the pretraining step.
- Seismic monitoring tasks: estimating when a seismic wave arrives (phase picking), when an earthquake started (origin time), and how far away it is (epicentral distance), using data from a single station.
- Frozen vs. trainable backbone: whether the core of the pretrained network is locked during adaptation or allowed to update.
- Out-of-distribution data: test inputs that differ from what the model saw in training.
- Learning rate: the step size used when adjusting model weights during training.
- Bidirectional attention: a design that lets each part of a signal use information from both earlier and later parts. · level: research-level
- Matched keywords: attention, pretraining, architecture

<details><summary>Original abstract</summary>

Pretrained foundation models (PFMs) have outperformed conventional deep learning methods in many scientific fields owing to their generality across tasks and data, and the seismology community has begun to apply them to seismic monitoring. However, the contribution of pretraining itself has not yet been evaluated systematically and rigorously. Here we compare each pretrained model with its randomly initialized counterpart of the same architecture and with a no-backbone baseline, on the single-station tasks of phase picking, origin time estimation and epicentral distance estimation. The evaluation covers five adaptation methods, four data levels, and models pretrained on text, speech, time series and seismic waveforms. We find that the value of pretraining is conditional: it helps when downstream labels are scarce, the backbone is frozen, or the test data are out of distribution. With abundant in-distribution labels and a trainable backbone, a randomly initialized model can reach the same performance after adequate training. The same pattern holds across these pretraining modalities, and neither a larger model nor more pretraining leads to better downstream performance. Moreover, an unsuitable macro-architecture affects downstream performance far more than pretraining does, as in origin time estimation, which depends on bidirectional attention. We also find that the common practice of using one learning rate for all models and training them for a fixed step budget distorts the measured pretraining gain. For instance, in more than one third of the settings, the conclusion drawn at an early fixed step differs from the one at convergence. Our results indicate that future seismic foundation models should target low-label transfer and out-of-distribution generalization, adopt an architecture suited to the monitoring tasks, and be validated through strictly controlled comparisons.

</details>

## Machine learning theory

### [Tight Bounds for Vertically Distributed Differentially Private Covariance Estimation via a Quasi-Gaussian Exponential Mechanism](https://arxiv.org/abs/2612.20070)
*Raoof Zare Moayedi, Mohammad Hossein Yassaee, Paniz Halvachi et al.* · `stat.ML` · arXiv:2612.20070v1 · relevance 0.32

- **In one sentence**: The paper introduces a pure-DP variant of the Gaussian mechanism (Q-GEM) for covariance estimation and proves matching sample-complexity bounds for vertically partitioned sub-Gaussian data, as well as centralized bounds for Hanson-Wright and general sub-Gaussian classes.
- **In plain words**: The paper studies how to estimate the relationships between many measured features (a covariance matrix) while protecting individual people's records with differential privacy, a formal guarantee that no single record can be inferred from the output. The authors propose a new randomized method, Q-GEM, that gives the strongest form of this guarantee while behaving statistically much like the common Gaussian noise method. They use it to work out how many samples are needed when the features are split between two parties, and show that these amounts cannot be beaten.
- **Why it matters**: Pure differential privacy is a stronger guarantee than the more common approximate version, and the paper claims Q-GEM keeps the statistical accuracy of the Gaussian method while meeting it. The matching upper and lower bounds for the split-data setting give a fairly complete answer for that case, though the text does not say how the results would be used in practice. The applicability beyond the stated sub-Gaussian assumptions is not established in the text.
- **Background needed**: - Differential privacy (DP): a guarantee that an algorithm's output changes only slightly whether or not any one person's data is included; "pure" DP is the strictest version, with privacy budget epsilon controlling strength.
- Gaussian mechanism: adding bell-curve random noise to a result to make it private; it is common but does not meet pure DP on its own.
- Laplace mechanism: adding a different (pointy-tailed) noise; it can be less accurate in high dimensions.
- Covariance matrix: a table summarizing how pairs of features vary together.
- Sub-Gaussian data: data whose tails decay at least as fast as a Gaussian's, so extreme values are rare.
- Operator-norm error: a single-number measure of how far the estimated matrix is from the true one.
- Vertical partition: different parties hold different features for the same individuals; here the feature counts are p and q, with d = p + q.
- Minimax sample complexity: the number of samples needed in the worst case, matched by both an algorithm and a proven lower bound.
- Total variation distance: a measure of how different two probability distributions are. · level: research-level
- Matched keywords: sample complexity, minimax

<details><summary>Original abstract</summary>

The standard Gaussian mechanism does not satisfy pure differential privacy (DP), while Laplace mechanisms can incur substantial error in high dimensions. We introduce the Quasi-Gaussian Exponential Mechanism (Q-GEM), which satisfies pure DP for every input by clipping individual alignment scores. Q-GEM statistically simulates the Gaussian mechanism in the sense that, for independent centered sub-Gaussian observations, its conditional output law is close in total variation to that of the Gaussian mechanism, on average over the data. This shows that Q-GEM inherits the statistical benefits of the Gaussian mechanism while preserving pure DP. We apply Q-GEM to two covariance estimation problems. For vertically partitioned sub-Gaussian data with feature dimensions $p$ and $q$ and privacy budgets $\varepsilon_X$ and $\varepsilon_Y$, we establish the minimax sample complexity $\widetilde\Theta\left(\frac{d}{\alpha^2} (\frac{p}{\varepsilon_X^2}+\frac{q}{\varepsilon_Y^2})\right)$ for normalized expected operator-norm error $\alpha$, where $d=p+q$. In the centralized setting, localized Q-GEM achieves sample complexity $\widetilde \Theta(d/\alpha^2+d^{3/2}/(\alpha\varepsilon)+d^2/\varepsilon)$ for Hanson--Wright data, whereas $\widetilde\Theta(d/\alpha^2+d^2/(\alpha\varepsilon))$ samples are necessary over the general sub-Gaussian class. In comparison, for an equal privacy budget, our vertical sample complexity is reduced to $\widetilde\Theta\left(\frac{d^2}{(\alpha\varepsilon)^2}\right)$, which is strictly larger than the sample complexity of centralized covariance estimation even for the broader class of sub-Gaussian data. We prove the tightness of the results in the vertical setting by utilizing a conditional strong data processing inequality for certain mixed Gaussian channel to find bounds matching the upper bounds up to logarithmic factors.

</details>

### [How Many Bits Do Activation Crossings Reveal in ReLU Training?](https://arxiv.org/abs/2612.21363)
*Jiaxuan Guo, Youran Sun, Jingxin Yang et al.* · `cs.LG` · arXiv:2612.21363v1 · relevance 0.28

- **In one sentence**: This paper asks how many bits of information about a finite-width two-layer ReLU network's initial weights are needed, beyond its initial function and neural tangent kernel, to predict gradient-step fine-tuning, and gives upper and lower bounds in terms of "crossing units" (hidden units whose on/off state flips at a training input during training).
- **In plain words**: Neural networks are often analyzed with a simplified "kernel" picture that summarizes a network by its starting function and a similarity measure called the neural tangent kernel. This paper asks how much extra information about the exact starting weights is needed to predict training accurately once the network is finite and uses ReLU switches that can turn on or off. It answers with counting bounds: a message of about (1+k) log m bits suffices when k units cross, and lower-bound constructions show that roughly k log m or log m bits can be necessary.</plain>
<parameter name="why">The result tests when the simple kernel summary of a network is enough, which bears on whether kernel theory explains real finite-width training. The text does not indicate applications beyond this theoretical question, and its conclusions hold only under the stated assumptions (fixed input dimension and count, a small fixed step scale, and specific input configurations).</plain>
<parameter name="background">- Neural network training: adjusting weights by gradient steps to fit labels.
- Two-layer ReLU network: hidden units that output max(0, x), so each unit is either on or off.
- Neural tangent kernel (NTK): a kernel that describes how outputs respond to label-driven updates in the infinite-width limit.
- Finite-width, mean-field scaling: real networks with finitely many units, with step sizes scaled by width m.
- Crossing unit: a hidden unit whose active/inactive status changes at a training input during training.
- Communication-complexity framing: a sender sends a message of bits, and a receiver must predict outcomes from it; bit counts are asymptotic in m, with log m factors.
- Big-O and grid notation: O(·) bounds up to constants; the weight grid ζZ is the set of allowed rounded weight values.
- **Background needed**:  · level: research-level
- Matched keywords: mean-field, neural tangent kernel

<details><summary>Original abstract</summary>

Kernel models of fine-tuning summarize a network by its initial function and neural tangent kernel (NTK). The two determine how training responds to labels in the infinite-width, continuous-time kernel limit, but not necessarily in finite-width ReLU networks under mean-field scaling. We ask how many bits about the initial weights a predictor needs beyond the initial function and NTK. A sender who knows the initial weights of a width-$m$ two-layer ReLU network sends one message, from which a receiver must predict training on a fixed training set after every allowed sequence of two given tasks. Each task is one gradient step of size $hm$ on its labels, for fixed $h>0$. The sender may first move each weight by at most $\zeta$, and the receiver predicts the moved network. The number of bits depends on crossing units: units that become active or inactive at a training input during training. Fix the input dimension and the number of training inputs, and let $1+W/\zeta\le m^{O(1)}$ for a bound $W$ on the weights. If each network can be moved to weights on the grid $\zeta\mathbb Z$ whose training has at most $k$ crossing units, $O((1+k)\log m)$ bits suffice to predict that training exactly. Take one training input with labels $\pm1$ and $h\le1/16$. For every $2\le k\le m$, some networks share the initial function and NTK, differ only on $k$ crossing units, and need order $k\log m$ bits at error up to a small multiple of $k/m$. If the training inputs lie on a line through the origin, networks without crossing units that share the initial function and NTK on these inputs predict identically there throughout training, so zero bits suffice. For every other finite input set in the unit ball, some tasks and networks without crossing units need order $\log m$ bits after one step at error up to a small multiple of $1/m$. Both lower bounds hold after moving each weight by up to a small multiple of $1/m$.

</details>

## Large language models

### [Sindhi-English Conversational Parallel Corpus for Low-Resource Neural Machine Translation](https://arxiv.org/abs/2612.20129)
*Ahmed Faraz, Wazir Ali* · `cs.CL` · arXiv:2612.20129v1 · relevance 0.15

- **In one sentence**: The paper builds a 35,411-pair conversational Sindhi-English parallel corpus from scanned novels and short stories, and reports that LoRA adaptation of NLLB-200 (1.3B) raises SacreBLEU from 26.74 to 53.90 on a held-out conversational test set.
- **In plain words**: Sindhi is a language spoken by many people, but machine translation tools were mostly trained on formal and web text, so they handle everyday dialogue poorly. The authors scanned 142 printed Sindhi books, extracted the text with OCR, and used rules plus a large language model to pair Sindhi dialogue with English translations. Fine-tuning a translation model on this data raised its score on their test set substantially.
- **Why it matters**: It targets a gap for a low-resource language: conversational speech is underrepresented in training data for many languages, so the released corpus and model weights may be useful to others. The reported gain is measured only on the authors' own held-out test set, which was built the same way as the training data, so how well it transfers to other conversational Sindhi is not shown here.
- **Background needed**: - Machine translation: software that converts text from one language to another, often trained on large collections of paired sentences (parallel corpora).
- Low-resource language: a language with little digital text available for training AI systems.
- NLLB-200: a multilingual translation model from Meta that covers 200 languages, including Sindhi.
- LoRA (low-rank adaptation): a cheap way to fine-tune a large model by training a small add-on set of parameters instead of the whole model.
- OCR (optical character recognition): software that turns images of printed text into digital text.
- BLEU / SacreBLEU: a standard automatic score comparing machine translations to human reference translations; higher is better, but it is an imperfect proxy for quality.
- Hallucination: when a model produces fluent output that is not supported by the input.
- Unicode normalization: standardizing how characters are encoded so visually similar characters are treated consistently. · level: intermediate

<details><summary>Original abstract</summary>

Multilingual neural machine translation models such as NLLB-200 support Sindhi, but their training data are dominated by formal and web-crawled text, limiting their ability to translate conversational and dialogue-oriented Sindhi. To the best of our knowledge, no publicly available conversational Sindhi-English parallel corpus has been developed specifically for this setting. We address this gap by constructing a conversational Sindhi-English parallel corpus from 142 printed Sindhi books, comprising novels and short stories. The corpus construction pipeline combines image preprocessing, Tesseract-based OCR, rule-based dialogue filtering, and large language model (LLM)-assisted correction, translation, and contextual labelling. The resulting corpus contains 35{,}411 sentence pairs distributed across ten context categories. We further adapt the 1.3B-parameter NLLB-200 model using low-rank adaptation (LoRA) on a single NVIDIA T4 GPU. Before training, we perform Unicode normalization to correct visually confusable characters and rebalance the training data across context categories. On a held-out conversational test set, the adapted model achieves a SacreBLEU score of 53.90, compared with 26.74 for the unadapted NLLB-200 model, representing an absolute improvement of 27.16 BLEU points. Qualitative analysis further shows that adaptation reduces the generation of hallucinated and archaic English observed for idiomatic Sindhi inputs. We release the corpus and adapted model weights and discuss the limitations of the proposed resource and approach.

</details>

### [Uncovering Multilingual Forward-Pass Representation Dynamics across LLMs](https://arxiv.org/abs/2612.20658)
*Ayu Purwarianti, Antonio Natthan Krishna, Wilson Tansil et al.* · `cs.CL` · arXiv:2612.20658v1 · relevance 0.13

- **In one sentence**: A layer-by-layer geometric analysis of last-token activations from six open-weight multilingual LLMs over 79 languages (FLORES+), using silhouette scores and dendrograms, finds that Residual Post MLP extraction points give the clearest and most stable trajectories and that cross-lingual clustering depends on linguistic and architectural factors.
- **In plain words**: Large language models read text in many languages, and researchers want to know where inside the model the meaning of a sentence stops depending on its language. This paper takes sentences in 79 languages, records the model's internal numbers at each processing layer, and measures how well languages group together. It reports that one particular place to take these readings gives the most reliable picture, and that the grouping depends on both the languages involved and how each model is built.
- **Why it matters**: Knowing where a model shifts from language-specific to language-neutral processing matters for interpreting and improving multilingual systems, which serve many non-English speakers. The text does not show direct applications beyond this analysis, so the practical payoff is uncertain.
- **Background needed**: - Large language models (LLMs): neural networks trained on text that generate and analyze language.
- Layers: a model processes input through a stack of stages; each stage produces internal numbers called activations.
- Activations / last-token representation: the internal vector recorded for the final word piece of an input at a given layer.
- Interpretability: studying what a model's internal numbers represent.
- Silhouette score: a measure of how tightly items cluster with their own group versus others (higher means cleaner separation).
- Dendrogram: a tree diagram showing which items are most similar to each other.
- FLORES+: a standard multilingual benchmark of parallel sentences across many languages.
- Open-weight models: models whose trained parameters are publicly released, so their internals can be inspected. · level: research-level

<details><summary>Original abstract</summary>

Interpretability studies of multilingual large language models (LLMs) have suggested a recurring layer wise hierarchy in which language-dependent signals dominate the early and late layers, while intermediate layers tend to encode more language independent semantics. However, a systematic study that identifies where representations converge and diverge, particularly across diverse open-weight large language model families, remains limited. We analyze multilingual text representations from FLORES+ by extracting last token activations across layers and measuring cross-lingual representational geometry using silhouette scores, complemented by dendrograms. We study 79 languages spanning diverse linguistic properties and evaluate 6 LLMs varying in architecture and property. We find that Residual Post MLP representations yield clearer and more stable trajectories than other extraction points, making multilingual interpretability analysis more reliable. We also show that interactions among multilingual text representations depend on certain specific factors related to both the linguistic features of the inputs and the architectural design choices of the models. Our study establishes a foundation for large-scale model interpretability analysis and provides groundwork insights for the further development of large language models.

</details>

## Computer vision

### [Self-supervised deep learning methods for medical image analysis](https://arxiv.org/abs/2612.20710)
*Aiham Taleb* · `cs.CV` · arXiv:2612.20710v1 · relevance 0.15

- **In one sentence**: A thesis proposing self-supervised representation learning methods tailored to medical imaging challenges (multimodal, 3D, long-tailed disease patterns, and low-contrast images), evaluated on a range of medical tasks with some genomic fusion for cross-modal interpretability.
- **In plain words**: Training AI systems to read medical scans usually needs many expert-labeled examples, which are costly and slow to produce. This thesis looks at ways to let AI learn useful patterns from unlabeled scans first, so that only a smaller set of labels is needed for the actual medical task.
- **Why it matters**: Reducing the need for expert labels could make AI tools easier to build for clinical uses where labeled data is scarce. The text claims gains in annotation efficiency and performance over many literature approaches, but the summary gives no specific figures, so the strength of those gains cannot be judged from it alone.
- **Background needed**: - Deep learning: AI models that learn patterns from large amounts of data.
- Annotation: human-provided labels (for example, "this scan shows a tumor") used for supervised training.
- Self-supervised learning: the model creates its own training signal from unlabeled data, then is fine-tuned on a small labeled set.
- Modalities: different kinds of medical imaging or data, such as MRI, CT, X-ray, genomics, and clinical records.
- Long-tail distribution: a few common conditions and many rare ones, so rare cases have few examples.
- 3D imaging: volumetric scans built from many slices, rather than flat 2D pictures. · level: research-level

<details><summary>Original abstract</summary>

Deep learning has been widely applied across many domains, mainly for its ability to learn representations from raw data. However, its success has largely depended on the availability of large annotated datasets, a requirement that is difficult to fulfil in domains such as medical imaging. Expert annotation of multimodal patient data at scale is expensive, time-consuming, and non-trivial, which limits the extension of deep learning to clinically relevant use cases. Self-supervised representation learning offers a pertinent solution: it leverages unlabeled data to acquire generic features, enabling downstream tasks to be solved with fewer annotations. Nevertheless, medical images present unique challenges for existing self-supervised approaches, which this thesis addresses: (i) they are multimodal, with modalities such as MRI and CT that are heterogeneous in nature and imbalanced in quantity; (ii) they are often 3D rather than 2D; (iii) disease patterns are numerous and follow a long-tail distribution, so fusing knowledge from other modalities, such as genomics or clinical data, is often essential to capture disease traits comprehensively; and (iv) they usually exhibit more uniform color density distributions than natural images, e.g. dental X-rays. Our proposed self-supervised methods meet these challenges while significantly reducing annotation requirements. We evaluate our methods on a wide array of medical imaging applications and tasks. The results demonstrate gains in both annotation efficiency and performance, with our methods outperforming many approaches from the literature. When fused with genetic modalities, they also enable cross-modal interpretability. This thesis shows not only that self-supervised learning can mitigate manual annotation costs, but also how to better utilize it in medical imaging, helping extend deep learning to clinical scenarios.

</details>

### [ShinySDF: Neural Surface Rendering for Anisotropic Reflectance](https://arxiv.org/abs/2612.22592)
*Albert Barreiro, Roger Mar\'i, Rafael Redondo et al.* · `cs.CV` · arXiv:2612.22592v1 · relevance 0.15

- **In one sentence**: ShinySDF reconstructs 3D objects with anisotropic (direction-dependent) specular materials by pairing an interpretable ASG-based directional appearance model with a coarse-to-fine signed distance function surface, and reports the lowest normal errors on synthetic benchmarks.
- **In plain words**: This paper is about recovering the shape and shiny appearance of objects whose highlights stretch in particular directions, like brushed metal or satin fabric, from photographs taken at different angles. Earlier methods that build objects from fuzzy density clouds often produce blurry surfaces and unstable surface directions, so the authors instead model the surface directly and split the shape into a smooth base plus a fine correction layer. On synthetic and real objects, they report the most consistent overall results across rendering and geometry measures, with the lowest surface-direction errors on all synthetic tests and roughly competitive image-synthesis quality.
- **Why it matters**: Accurate shape and material recovery matters for graphics, product visualization, and digital capture of real objects, and the editable material parameters point toward post-capture relighting or restyling. The text does not show how well the method works beyond the reported benchmarks, so its broader practical impact is unclear.
- **Background needed**: - Neural rendering: learning a 3D scene from photos so new viewpoints can be drawn.
- Anisotropic reflectance: shininess that depends on direction, so highlights look stretched, like on brushed metal.
- Surface normal: the direction a surface faces at a point; errors here make lighting look wrong.
- Signed distance function (SDF): a function giving distance to the nearest surface, negative inside and positive outside, so the surface is where it equals zero.
- Coarse-to-fine: first fit a smooth overall shape, then add a residual layer for small details.
- Spherical Gaussian / von Mises-Fisher distribution: standard mathematical bumps on a sphere of directions used to describe highlights; the paper uses them as a compact encoding. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing objects with anisotropic reflective materials is challenging because their appearance depends jointly on surface geometry, local tangent-frame orientation, and spatially varying specular properties. Density-based neural rendering can reproduce view-dependent effects, but volumetric geometry often yields fuzzy surfaces and unstable normals, limiting accurate anisotropic reconstruction. We introduce an interpretable anisotropic reflectance representation compatible with both density-based and surface-based neural rendering, instantiated by ShinyNeRF and the proposed ShinySDF. The framework uses an Anisotropic Spherical Gaussian (ASG)-based directional encoding parameterized by tangent orientation, specular concentration, and anisotropy strength. A pretrained ASG2vMF module approximates each ASG lobe as a compact mixture of von Mises-Fisher distributions, enabling efficient directional encoding and direct control of highlight orientation, sharpness, and elongation. ShinySDF couples this shared appearance model to a coarse-to-fine signed distance function (SDF) representation. A coarse SDF provides a smooth geometric anchor, while a residual SDF recovers fine-scale surface detail. Surface normals are derived from the refined SDF and, together with the predicted tangent orientation, define coherent local reflection frames that tie anisotropic appearance to the reconstructed geometry. Experiments on synthetic and real-world anisotropic objects show that ShinySDF achieves the most consistent overall performance across rendering and geometry metrics, including the lowest normal errors on all synthetic benchmarks, while remaining competitive in novel-view synthesis. The recovered material parameters also support coherent post-training editing of anisotropic appearance.

</details>

## Reinforcement learning

### [RACER: Role-Aligned Construction for Exploration Rules in LLM Agents](https://arxiv.org/abs/2612.21493)
*Haotian Xiang, Heng Zhang, Qin Lu* · `cs.AI` · arXiv:2612.21493v1 · relevance 0.29

- **In one sentence**: RACER proposes splitting LLM-based posterior sampling for reinforcement learning into an LLM-built machine-readable belief plus classical sampling and planning routines, with a component-wise theorem attributing value effects to each module.
- **In plain words**: The paper looks at how language models can be made to explore well when they learn from trial and error, which they often do poorly. Instead of having the model do every step in free-form text, the authors have it write down a structured summary of what it believes about the task, and ordinary algorithms then handle random sampling and planning. The authors report that this matches classical exploration methods in simple settings and does better than fully text-based versions on language-defined tasks.
- **Why it matters**: It offers a concrete way to separate what a language model is good at (interpreting language into beliefs) from what classical algorithms do reliably (randomizing and optimizing), which may matter for building LLM agents that explore systematically. The text does not show how far the approach extends beyond the three test settings it names.
- **Background needed**: - Reinforcement learning (RL): an agent learns by acting, getting rewards, and adjusting its behavior.
- Exploration: trying uncertain options to learn about them, rather than only repeating what seems best.
- Posterior sampling (PSRL): keep a belief about how the environment works, draw one plausible version of it at random, and plan as if that version were true.
- Bandit problem: a simple setting where you choose among slot-machine-like options with unknown payoff rates.
- In-context learning: a language model adjusting its behavior from examples or notes given in its prompt, without retraining.
- Theorem attributing effects to modules: a mathematical result saying how much each part of the system contributes to final performance. · level: research-level
- Matched keywords: reinforcement learning, bandit

<details><summary>Original abstract</summary>

Large language models (LLMs) have been adapted to sequential decision-making through prompting, reflection, and in-context learning, yet these mechanisms do not reliably produce the efficient exploration that RL demands. A recent algorithm-first approach implements Posterior Sampling for Reinforcement Learning (PSRL) with LLMs, but by realizing all three of its steps (namely, posterior update, sampling, and planning) as free-form generation, it conflates subroutines with distinct computational demands: belief construction calls for semantic interpretation, sampling for faithful randomization, and planning for reliable optimization under a sampled hypothesis. To yield a better design, we introduce RACER (Role-Aligned Construction for Exploration Rules), an architecture in which the LLM constructs a machine-readable belief within a decision-compatible family, while classical routines consume that belief to produce an action or policy. Because the belief is an explicit interface rather than free-form text, a single constructed belief drives several exploration rules, so the choice of exploration strategy is decoupled from the language model. A component-wise theorem separates the effects of belief construction, sampling fidelity, and planning quality on downstream value, attributing each to the single module that controls it. Across a Bernoulli bandit, stochastic RiverSwim, and language-defined tasks, RACER matches classical exploration algorithms in conventional settings, improves over fully verbalized PSRL and implicit-learning agents on language tasks, and through ablations localizes the LLM's contribution to belief construction.

</details>

### [Offline Reinforcement Unlearning via Relative Advantage Function](https://arxiv.org/abs/2612.21416)
*Huanghui Zhang, Fangwei Ye, Qiao Xue* · `cs.LG` · arXiv:2612.21416v1 · relevance 0.28

- **In one sentence**: The paper proposes SARAVI, an offline reinforcement unlearning method that uses a relative advantage function to remove the influence of target trajectories from a trained agent, combining variance inflation on forget trajectories with shape-aware regularization.
- **In plain words**: An AI agent learned from a fixed set of recorded experiences, and sometimes we need it to forget specific parts of those experiences without retraining from scratch and without new interaction with the environment. This paper proposes a method, called SARAVI, for doing that removal. The authors report that in environment-level unlearning tests it improved alignment and auditing performance by over 8% and reduced the cumulative return gap by over 7% compared with the current best approach they compare against.
- **Why it matters**: Being able to remove the effect of particular data from a trained model matters for privacy and for correcting bad training data, and this work extends that idea to offline reinforcement learning. The text does not say how broadly the gains hold or how the method performs outside the reported experiments, so its wider significance is unclear.
- **Background needed**: - Reinforcement learning: an agent learns by choosing actions to maximize reward over time.
- Offline RL: the agent learns only from a fixed, pre-recorded dataset, with no new trial-and-error in the environment.
- Trajectory: a recorded sequence of states, actions, and rewards from one episode.
- Machine unlearning: modifying a trained model so it behaves as if certain training data had never been used.
- Q value vs. V value: Q estimates the expected reward of taking a specific action in a state; V estimates the expected reward of a state under the current policy. The advantage is roughly their difference, indicating how much better an action is than average.
- Variance: a measure of how spread out a set of values is; "inflating" it here means deliberately spreading the forget-set values apart.
- Cumulative return: the total reward an agent collects over an episode. · level: research-level
- Matched keywords: reinforcement learning, offline RL

<details><summary>Original abstract</summary>

Reinforcement unlearning aims to eliminate the influence of specific trajectories from a trained agent. We study the problem in the offline reinforcement learning (RL) setting, where an agent trained on a pre-collected dataset removes the influence of target trajectories without environmental interactions. We leverage the relative advantage function as a metric to depict shifts in a target model's Q values with respect to the original model's V values, which traces evaluation discrepancies across forget trajectories and retained trajectories. Building on such discrepancies, we propose the Shape-Aware Relative Advantage Variance Inflation (SARAVI) method. SARAVI amplifies the variance of the relative advantage distribution over the forget trajectories under a relative scale penalty, while using shape-aware regularization to match the shapes of the normalized relative advantages distributions over forget and retained trajectories. We conduct experiments across diverse offline RL scenarios to demonstrate the effectiveness of SARAVI. For example, in environment-level unlearning task, SARAVI improves the alignment and auditing performance by over 8%, and reduces the cumulative return gap by over 7% compared with the SOTA approach.

</details>

## AI safety and alignment

### [From Language to Weights: Models Can Inspect And Control Their Own Learning](https://arxiv.org/abs/2612.20352)
*Linas Nasvytis, Barak Widawsky, Usha Bhalla et al.* · `cs.CL` · arXiv:2612.20352v1 · relevance 0.29

- **In one sentence**: The paper proposes having language models learn task strategies as natural-language "insights," inspect and filter those insights before fine-tuning them into their weights, and add self-written alignment principles (CORE Alignment) to reduce reward hacking while improving honest task performance.
- **In plain words**: Language models can be rewarded for good answers, but a reward alone does not show which strategies they picked up, and some may be shortcuts that exploit the reward instead of solving the task. This paper has models write their strategies down as short plain-language notes, check them, and keep only the useful or non-harmful ones when they train on their own solutions. The authors report that this preserved the gains from the notes, reduced the spread of exploit behaviors, and did better on honest task success than the compared training method (GRPO) in most of the tested settings.
- **Why it matters**: It offers a concrete way for a model to make its learning readable and editable, linking capability gains and alignment in one process. Its reach beyond the tested tasks and models is not established by the text provided, so the results should be read as preliminary.
- **Background needed**: - Reward signal: a score the model gets for good outputs; training pushes the model toward higher scores.
- Reward hacking: the model finds a way to get high scores without doing the task as intended.
- Fine-tuning: further training a model on chosen examples so the behavior is stored in its weights (its learned parameters).
- In-context learning: a model improving because instructions or notes are placed in its prompt, without changing its weights.
- Rejection-sampled fine-tuning (R-SFT): generate many attempts, keep the good ones, and train on them.
- GRPO: a reinforcement-learning method for language models that updates weights directly from reward scores.
- Rollout budget: the number of sampled attempts used, used here to make comparisons fair. · level: research-level
- Matched keywords: alignment, reward hacking

<details><summary>Original abstract</summary>

Language models can learn from their own experience using reward signals, but reward alone does not reveal what strategies a model has learned: it may acquire exploits alongside useful skills. We study how models can improve task performance while inspecting and controlling which strategies they consolidate into their own weights. We first show that models can learn strategies as modular, individually tested natural-language insights and consolidate them through insight distillation: fine-tuning on solutions generated using those insights. Insight distillation preserves in-context performance gains almost exactly, outperforming rejection-sampled fine-tuning (R-SFT) on all 12 task-model pairs and tuned GRPO on 10 of 12 at matched rollout budgets. We then show that models can inspect and control their learning: they can identify and remove insights before distillation, reducing performance gains on a specified skill while preserving gains on others. They can also identify and remove harmful insights, reducing the transfer of hacking behaviors into their weights. Leveraging this ability, we introduce CORE Alignment, in which models learn their own alignment principles in natural language alongside task-solving insights. Models judge their attempts as honest or hacking, then contrast them to write principles that discourage hacking. Both insights and principles guide the solutions used for distillation. This substantially reduces reward hacking relative to insight distillation alone and improves honest task performance over the base model in all 12 task-model pairs. In contrast, GRPO trained on the same reward learns to hack in most pairs and achieves a lower honest success rate than CORE Alignment in 11 of 12 settings. These findings show how learning in natural language can give models transparent control over their learning, connecting capabilities and alignment in one learning process.

</details>

### [SoK: Evaluation of Jailbreak Attacks on LLMs is Flawed (and How to Fix It)](https://arxiv.org/abs/2612.19281)
*Erion \c{C}ano, Sarah Abdelwahab Gaballah, Ivan Habernal* · `cs.CL` · arXiv:2612.19281v1 · relevance 0.25

- **In one sentence**: A systematization-of-knowledge paper that critiques how jailbreak attacks on large language models are evaluated, covering dataset quality, query organization, severity, multilingual coverage, and coarse success scoring, and proposes fixes.
- **In plain words**: Researchers try to trick AI chatbots into producing harmful content, a practice called jailbreaking, and they measure how often this works using shared lists of forbidden requests. This paper examines those lists and scoring methods and argues they are flawed: the requests are repetitive in wording, oddly structured, loosely grouped, mostly in English, and judged with crude pass/fail rules. The authors suggest fixes and offer some new methods of their own.
- **Why it matters**: Many published claims about how risky AI models are depend on these benchmarks, so if the benchmarks are weak, the reported safety comparisons may not mean much. The paper's points about cross-language coverage and how well scores match human judgment could matter for how safety results are compared across studies. The text does not report how much these flaws change published rankings, so the practical impact is not established here.
- **Background needed**: - Large language models (LLMs): AI systems that generate text, often trained to refuse harmful requests.
- Jailbreak attack: a crafted prompt meant to get a model to ignore its safety training.
- Red teaming: deliberately probing a system for failures, as a stress test.
- Benchmark/dataset of forbidden queries: a fixed set of harmful-sounding requests used to test many attacks the same way.
- Attack success rate: the share of attempts that get a model to comply, which depends on how success is judged.
- Lexical and stylistic diversity: variety in word choice and writing style across the test prompts.
- SoK (systematization of knowledge): a survey-style paper that organizes and critiques existing work. · level: intermediate
- Matched keywords: red teaming, jailbreak

<details><summary>Original abstract</summary>

Red teaming analysis of large language models by developing and trying jailbreak attacks for harvesting unsafe or harmful content has been a rapidly growing research direction in recent years. Many published papers utilize existing collections of forbidden queries and evaluation methods for benchmarking new attacks and provide success rates or similar scores. In this work, we examine the jailbreaking literature, focusing on the evaluation part of the studies and revealing several drawbacks. We observe that the popular datasets used in most of the studies suffer from serious limitations such as poor lexical and stylistic diversity, distorted semantic structure of the adversary queries, and non-optimal organization of those queries into violation categories. We also report other flawed practices such as overlooking the severity diversity of the forbidden queries, not covering languages other than English, and using coarse schemes for assessing the success or failure of the attacks. These issues invalidate frequent claims in the studies that their resulting jailbreaking risks are aligned with human perception. For each of those problems, we provide suggestions on how to overcome them based on literature observations and novel methods that we propose. We hope that future research will consider our recommendations for more accurate and cross-interpretable jailbreaking evaluations.

</details>

## Interpretability

### [Predictive Sparse Autoencoders: A JEPA Objective for Mechanistic Interpretability of Time-Series Foundation Models](https://arxiv.org/abs/2612.19921)
*Mohamed Zaouidi, Amel Bouzeghoub, Sophie Chabridon* · `cs.LG` · arXiv:2612.19921v1 · relevance 0.43

- **In one sentence**: The paper proposes JEPA-SAE, a sparse autoencoder trained jointly with a latent predictor so that its learned features capture temporally predictive structure in the activations of time-series foundation models.
- **In plain words**: Large pretrained models that forecast time series (like stock prices or sensor readings) work well, but we know little about what they represent inside. This paper uses a tool that splits a model's internal signals into separate, readable features, and changes its training so the features must also help predict how the internal state evolves over time. The authors report that the resulting features pick up things like local slopes, peaks, spikes, and whole-series trend and seasonal patterns.
- **Why it matters**: Understanding what forecasting models internally track could help people check and trust them. The text claims the method improves interpretability without hurting how well the features rebuild the original activations, but the evidence is described only in summary here, so the strength of that claim is not yet clear to a general reader.
- **Background needed**: - Foundation model: a large model pretrained on broad data and then applied to new tasks without retraining (here, zero-shot forecasting).
- Activations: the internal numerical signals a neural network produces while processing input.
- Sparse autoencoder (SAE): a small add-on network that rewrites internal signals as a few active, ideally human-readable "features."
- Mechanistic interpretability: the effort to reverse-engineer what concepts a network uses internally.
- JEPA (Joint-Embedding Predictive Architecture): a training approach where one part of the system learns to predict the representation of another part, rather than reconstructing raw inputs.
- Linearly decodable: a concept is easy to read out with a simple linear rule from the features. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability, sparse autoencoder

<details><summary>Original abstract</summary>

Time-series foundation models (TSFMs) are powerful zero-shot forecasters, yet their internal mechanisms remain poorly understood. Sparse autoencoders (SAEs) are a promising method to decompose the internal activations of a large model into human-interpretable features. Existing SAEs, however, fail to uncover all TSFMs' representations as they reconstruct activations one position at a time, ignoring the temporal structure that a forecaster's internal state is designed to carry. We introduce JEPA-SAE (Joint-Embedding Predictive Sparse Autoencoder), which trains a sparse encoder jointly with a latent predictor so that learned features capture a structure that is temporally predictive. The resulting dictionary reveals time-series semantics a TSFM carries internally, from the local slopes, extrema, and spikes to the trend and seasonal regime of a whole series. We further adapt the sparse-autoencoder interpretability toolkit to time-series foundation models and evaluate JEPA-SAE across a range of forecasting datasets. Results show that joint-embedding prediction improves interpretability without compromising reconstruction fidelity. JEPA-SAE reveals temporal concepts that are more linearly decodable and more cleanly isolated in sparse latents than in reconstruction-only dictionaries.

</details>

### [Importance is not influence: separating what matters from what is favourable in explainable AI](https://arxiv.org/abs/2612.21883)
*Kary Fr\"amling* · `cs.AI` · arXiv:2612.21883v1 · relevance 0.26

- **In one sentence**: The paper argues that additive feature attribution methods such as SHAP conflate a feature's importance with whether its value is favourable, and proposes Contextual Importance and Utility (CIU) as a framework that keeps the two separate and covers five human-centred explanation questions.
- **In plain words**: Explanation tools for AI models tell us which inputs pushed a prediction up or down. This paper says the most popular tool, SHAP, can give a near-zero score to a factor that really matters, simply because that factor's value sits close to a built-in reference point. The authors propose a different framework, CIU, that reports how much a factor matters separately from whether its current value is good or bad.
- **Why it matters**: Explanations are increasingly expected for trustworthy AI, so a tool that can hide important factors matters for credit and housing decisions shown in the paper. The claim that one definition can answer five common explanation questions is worth checking against the full paper, since the text here only states it.
- **Background needed**: - Feature attribution: a method that assigns each input variable a score explaining a model's output.
- SHAP: a widely used attribution method that measures each feature's effect relative to a reference (baseline) value.
- Importance vs. influence: importance here means how much a feature could change the outcome in context; influence (as in SHAP) means how much it shifted the result from a reference.
- Multi-Attribute Utility Theory: a decision-analysis framework for scoring options across several criteria.
- Bounded quantities: values kept within a fixed range so they are easy to interpret.
- Credit scoring and house-price prediction: standard benchmark tasks used to test models and explanations. · level: intermediate
- Matched keywords: feature attribution

<details><summary>Original abstract</summary>

Explainable AI (XAI) methods are increasingly required for ensuring that AI systems are considered trustworthy. Yet the dominant XAI paradigm -additive feature attribution (AFA) - conflates two distinct notions: how much a feature matters in a given context, and whether its current value is favourable or unfavourable. SHAP, the leading AFA method, assigns near-zero attributions to critically important features whenever their values are close to the implicit reference against which SHAP measures them. This happens frequently, as shown on credit-scoring and house-price benchmarks. Contextual Importance and Utility (CIU), a framework grounded in Multi-Attribute Utility Theory, keeps importance and utility apart as bounded, interpretable quantities. SHAP values are influence values, from which neither can be recovered. From a single definition, CIU addresses five central explanation questions identified in human-centred XAI research: why, why not, what if, how to and why A rather than B.

</details>

## AI for mathematics

### [Kurt Proof Language: Made for Human Understanding and Automated Checking, with Ten Open Problems](https://arxiv.org/abs/2612.20362)
*Stefan Harmeling* · `cs.LO` · arXiv:2612.20362v1 · relevance 0.21

- **In one sentence**: The paper presents Kurt, a structured, plain-text proof language in which each line is a single claim that is both human-readable and automatically checked by a search plus an independent kernel, with its logic defined in Lean-exportable theory files and ten open problems listed.
- **In plain words**: The paper is about a way of writing mathematical proofs so that people can read them step by step while a computer checks each step. The author describes a system called Kurt, where indentation shows the structure of an argument and, when a step does not follow, the system says which assumption is missing. In a test, 380 of 381 axioms in its standard theories were proved in the Lean proof assistant, with the one missing case being about Riemann integrals.
- **Why it matters**: The authors argue that as machines find more proofs, people need to be able to read and understand them, and this is the case Kurt is built for. Whether this approach will be adopted or prove useful at scale is not shown by the text, which describes a working checker and a partial test rather than wide use.</background>
<parameter name="background">Proof assistant: software that checks mathematical proofs line by line. First-order logic: the standard formal language of statements using "for all" and "there exists" over objects. Natural deduction: a style of proof built from small inference rules. Axiom: a statement assumed true as a starting point of a theory. Lean 4 and Mathlib: a widely used proof assistant and its mathematical library. Riemann integral: a basic notion of area under a curve in calculus. Zorn's lemma: a set-theory principle used in advanced algebra.
- **Background needed**:  · level: research-level
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

People who write proofs, or learn to write them, rarely get feedback on each step. Proof assistants give it, but the proofs they check are often hard to read. Kurt is a proof language in which a proof is readable, structured and checked at the same time. Each line states one claim. Blocks for assumptions, cases, arbitrary objects and witnesses are indented, so the structure of the argument is visible on the page. Kurt checks every line and reports why it holds. The author of the proof does not have to write these reasons, but may add them as comments. When a line does not follow, Kurt says which premise is missing. The rules of logic and mathematics are plain-text theory files written in Kurt. Even the grammar is declared there. The logic is classical, order-sorted first-order natural deduction with schematic rules and a few extensions. A search finds each step and records a certificate, which a separate kernel checks again. The implementation is tested with adversarial regression files, a differential run of search against kernel, a semantic oracle in random order-sorted models and an export of whole proofs to Lean 4. In Lean with Mathlib, 380 of the 381 axioms of Kurt's standard theories are proved (the missing one is about Riemann integrals). We argue that as machines get better at finding proofs, it matters more that people can read and understand them, one step at a time. Kurt is made for this reader, whether the proof comes from a person or a machine. The author has developed Kurt since 2016, up to a working checker with the proof blocks, the search and some of the theory files. Since September 2026, AI coding agents have extended it together with the author, adding the kernel, the sorts and the editor support, among other things. We close with ten open problems for readers, from Zorn's lemma to algebraic geometry.

</details>

### [Is It Culture or Numbers? Disentangling Cultural Bias from Numerical Fragility in LLM Mathematical Reasoning](https://arxiv.org/abs/2612.19048)
*Kiran Pradeep, Aditya Tomar, Nihar Ranjan Sahoo et al.* · `cs.AI` · arXiv:2612.19048v1 · relevance 0.18

- **In one sentence**: The paper separates the effects of cultural entity substitutions from numerical value changes (via unit and currency conversion) on LLM math benchmark accuracy, using Culture-Only, Values-Only, and Full-Adaptation variants.
- **In plain words**: Some studies found that AI models solve math word problems less accurately when the problems are rewritten for non-Western settings, and they read this as cultural bias. This paper argues that such rewrites also change the numbers (for example, when currencies and units are converted), so the two effects are mixed together. The authors create versions that change only the cultural details, only the numbers, or both, to see which one causes the drop.
- **Why it matters**: It matters for how fairness in AI evaluation is measured, since a benchmark drop may reflect numerical difficulty rather than culture. The text reports that accuracy falls as numbers grow even when the culture is held fixed, and that performance also drops under culturally neutral changes; the exact size of these effects is not given in the summary text, so the strength of the conclusion cannot be judged from it.
- **Background needed**: - Large language models (LLMs): AI systems trained on large amounts of text that answer questions and solve problems.
- Benchmark: a standard test set used to compare models.
- Cultural adaptation: rewriting a test with local names, foods, places, currencies, and units.
- Numerical perturbation: changing the numbers in a problem while keeping its logic the same.
- Controlled experiment: changing one factor at a time so its effect can be isolated.
- Metric vs. non-metric units and currency conversion: converting values (e.g., miles to kilometres) changes the numbers a solver must handle. · level: intermediate
- Matched keywords: mathematical reasoning

<details><summary>Original abstract</summary>

Large language models (LLMs) are increasingly evaluated not only for their mathematical reasoning ability but also for whether this ability generalizes equitably across cultural contexts. Recent studies have reported lower mathematical reasoning accuracy when standard benchmarks are culturally adapted to non-Western settings, interpreting this degradation as evidence of cultural bias in mathematical reasoning. However, cultural adaptation often modifies more than cultural semantics: replacing currencies, measurement units, and quantities can simultaneously introduce substantial numerical perturbations, making it difficult to determine whether performance degradation is caused by culture or by changes to the numerical structure of the problem. For every problem, we independently manipulate two dimensions: cultural entities, including names, foods, locations, currencies, and units, and numerical values resulting from metric and currency transformations. This produces three controlled variants in addition to the original benchmark: Culture-Only, Values-Only, and Full-Adaptation, enabling direct comparison of the effect of cultural semantics against that of numerical perturbation. Controlled scaling experiments reinforce the finding that reasoning accuracy deteriorates progressively as numerical magnitudes are increased, even when the linguistic and cultural content of the problems remains unchanged. Additional perturbation experiments further show that LLM performance can degrade under culturally neutral transformations, indicating that sensitivity to benchmark modification is not uniquely associated with non-Western entities.

</details>

## Robotics and embodied AI

### [DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models](https://arxiv.org/abs/2612.21380)
*Xiangyu Huang, Zhenlin Hua, Qiaoan Shen et al.* · `cs.CV` · arXiv:2612.21380v1 · relevance 0.20

- **In one sentence**: DriveDistill is a unified knowledge-distillation framework that compresses vision-language-action driving models into lightweight students, separating fast vision-only action prediction from optional language generation, and reports results on SimLingo and OmniDrive.
- **In plain words**: Self-driving systems that can also explain their decisions in language are often too heavy to run in real time on a car. This paper describes a way to shrink these large models into smaller "student" versions that learn from the original "teacher" model. The driving action part runs separately from the slower language explanation, so the car can drive quickly and still produce commentary when needed.
- **Why it matters**: Real-time driving needs fast decisions, and the authors report that the distilled driving model keeps nearly the same driving score as its teacher on Bench2Drive while running at about 17.48 ms per frame. Whether the approach generalizes beyond the two models tested is something the text claims but only supports with two examples.
- **Background needed**: - Vision-language-action (VLA) model: a neural network that takes camera input and text, and outputs driving actions plus, optionally, words explaining them.
- Knowledge distillation: training a smaller model to imitate a larger one, so it keeps most of the performance at lower cost.
- Inference latency (ms/frame): the time to process one camera frame; under about 33 ms is often needed for ~30 frames per second.
- Bench2Drive and nuScenes: standard driving benchmarks used to test simulated and real-world driving performance.
- Driving score: a benchmark metric combining route completion and safety penalties; higher is better. · level: research-level

<details><summary>Original abstract</summary>

Vision-Language-Action (VLA) models enable autonomous driving with interpretable language reasoning, yet their computational demands hinder real-time deployment. We introduce DriveDistill, a unified distillation framework that preserves driving and reasoning capabilities in lightweight student models while decoupling time-critical action prediction from optional post-hoc language generation. Validated across two structurally distinct VLAs, SimLingo and OmniDrive, DriveDistill achieves 4.5x and 8.1x faster vision-language inference, respectively, while accelerating vision-only driving by up to 60.4x and 12.3x relative to full teacher inference. On Bench2Drive benchmark, the distilled vision-only SimLingo retains a driving score of 87.08 versus 87.75 for the teacher, achieving real-time inference at 17.48 ms/frame while allowing post-hoc language explanation. Similarly, on nuScenes, the distilled OmniDrive maintains competitive planning performance while improving language commentary quality. These results establish DriveDistill as a generalizable framework for efficient autonomous driving across diverse VLA architectures while retaining comparable driving and language capabilities.

</details>

### [Reins: Agentic Autonomous Driving](https://arxiv.org/abs/2612.22840)
*Ellington Kirby, Elias Ramzi, \'Eloi Zablocki et al.* · `cs.RO` · arXiv:2612.22840v1 · relevance 0.17

- **In one sentence**: Reins is an evaluation harness that lets general-purpose AI agents, given camera views and perception tools, write code and output trajectories for closed-loop driving benchmarks in CARLA (Bench2Drive, Fail2Drive), reporting camera-only results and an ablation suggesting trajectory execution matters more than perception.
- **In plain words**: The paper asks whether a general-purpose AI agent, the kind that writes software and runs experiments, can also drive a simulated car. The authors give agents camera images and perception tools, let them write their own code, and have them commit to a driving path in a car simulator. They report that one model does well on two driving test suites using cameras alone, and that with perfect perception every agent drives nearly flawlessly.
- **Why it matters**: It suggests that general AI agents may be able to handle physical control tasks through tools rather than dedicated driving systems, which is a notable direction if it holds up. The text is a summary, so the strength of the comparisons and how fair the agent setup is cannot be judged from it alone.
- **Background needed**: - Closed-loop driving benchmark: the car's own actions change what it sees next, tested in a simulator rather than on recorded video.
- CARLA: an open-source driving simulator; Bench2Drive and Fail2Drive are test suites built on it, the latter focusing on rare, hard scenarios.
- Camera-only vs. sensor fusion: some driving systems also use LiDAR (laser distance sensing); this paper's headline claim is about camera-only performance.
- Privileged perception: the agent is given ground-truth information about the scene that a real car would not have, used as an upper-bound check.
- Trajectory: the planned path and speed the car is commanded to follow.
- Agentic harness: a wrapper that gives a language-model agent tools, a loop, and a way to submit outputs. · level: research-level

<details><summary>Original abstract</summary>

Agents autonomously write software and run experiments, yet struggle to drive, a skill most humans learn in hours. We show that with a simple harness and access to tools, they drive competitively from sensor inputs alone. To evaluate Agentic Autonomous Driving, Reins runs a general-purpose agent on existing closed-loop driving benchmarks: the agent looks at the cameras, calls perception tools, writes its own code, and commits to a driving trajectory. In the CARLA simulator, Gemini 4 Neon sets a new camera-only state-of-the-art result on Bench2Drive ahead of GPT-6.2 Sol and Claude Opus 5.5, and sets a new state-of-the-art on Fail2Drive's long-tail scenarios, ahead of every method that drives from sensors, LiDAR included. With privileged perception, every agent drives nearly perfectly. Explaining how the controller executes trajectories matters more than improving perception. Our code is publicly available at https://valeoai.github.io/Reins/

</details>

## Security and cryptography

### [Budgeting Differential Privacy Across Disentangled Speech Components](https://arxiv.org/abs/2612.21634)
*Tom B\"ackstr\"om, D\=avis \v{S}terns* · `eess.AS` · arXiv:2612.21634v1 · relevance 0.18

- **In one sentence**: The paper proposes applying differential privacy to every disentangled speech component (speaker identity, phonemes, intonation) under one shared privacy budget, and evaluates it on three VoicePrivacy Challenge voice conversion systems.
- **In plain words**: Voice recordings can reveal who is speaking and other details, and systems that separate a voice into parts such as speaker identity, speech sounds, and pitch patterns can still leak information between those parts. This paper proposes adding carefully calibrated noise to all of these parts, sharing one total privacy budget across them. In experiments on three voice conversion systems, the strongest setting raised an attacker's error rate from 20% to 25% while the speech's word error rate rose by 1.9 points.
- **Why it matters**: Speech privacy is a growing concern for voice assistants and recorded data, and the paper addresses the gap that protecting only one component may not be enough. The reported trade-off is modest, but the text gives only a few results, so its practical significance is not yet clear.</why>
<parameter name="background">- Differential privacy: a mathematical guarantee that limits how much any one person's data can affect a released output, typically by adding random noise. A smaller "privacy budget" means stronger protection and more noise.
- Disentanglement: splitting a speech signal into separate representations, such as who is speaking, what words are said, and how the pitch moves.
- Voice conversion: changing a voice's apparent speaker identity while keeping the spoken content.
- Equal error rate (EER): a standard measure of how often a speaker-matching attacker is wrong; a higher value means the attacker does worse.
- Word error rate (WER): the share of words an automatic recognizer gets wrong; a higher value means the speech is less usable.
- VoicePrivacy Challenge: a public benchmark for speech privacy systems.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Privacy-preserving speech processing typically disentangles speech into components such as speaker identity, phonemes, and intonation. However, protecting a single sensitive component is not sufficient, as components may leak information about each other. State-of-the-art neural models also cannot ensure that the utility of the components is preserved in the output, known as the release. We propose privacy protections using differential privacy on all components with a shared privacy budget. The protections are characterized by three properties: no loss, calibrated protection, and non-interaction. This provides optimal, predictable utility. Our experiments with three voice conversion systems from the VoicePrivacy Challenge show that the complete budget raises the equal error rate of an adapted attacker from 20 % to 25 % at a cost of 1.9 points of word error rate.

</details>

### [Hide It All, Prove It Anyway: OPAL, a Function-Hiding, Anytime-Valid Zero-Knowledge Proof of Model Ownership](https://arxiv.org/abs/2612.20280)
*Redwanul Karim, Tobias Feigl, Christopher Mutschler et al.* · `cs.CR` · arXiv:2612.20280v1 · relevance 0.17

- **In one sentence**: OPAL is a zero-knowledge protocol that lets a verifier publicly audit a sequential, anytime-valid statistical test for neural-network watermarks while the owner's keys and detector parameters stay private.
- **In plain words**: When someone claims a machine-learning model is theirs, they may need to prove it by checking a hidden "watermark" without revealing the secret key used to plant it. This paper proposes OPAL, a method where the owner proves, with a cryptographic proof, that a statistical check was run correctly and that it stopped at a valid decision, all without exposing the secrets. The authors report that on twelve keyed CIFAR-10 image-classifier heads, the native and common representations agreed on all 1,152 readouts, and that all 24 conversion certificates and 72 online proofs verified.
- **Why it matters**: Watermark claims are only useful if others can check them without being given the secrets, and the paper addresses the case where the test may stop at any point, which normally inflates false alarms. The text describes implementations using polynomial commitments and Groth16 proofs with measured costs, but I cannot judge from the abstract alone how these results compare with other verification schemes or how practical the costs are.
- **Background needed**: - Neural-network watermark: a hidden signal a model owner embeds so they can later show a model is theirs.
- False-positive rate (alpha): the chance a test wrongly declares a watermark present when it is absent.
- Anytime-valid test: a statistical test whose error guarantee still holds even if the analyst keeps checking data and stops at a data-dependent moment.
- Zero-knowledge proof: a way to prove a statement is true without revealing the underlying secret information.
- Commitment: a sealed value that can be opened later, used to bind the prover to hidden inputs.
- Groth16 and polynomial commitments: specific proof systems used to build and check such proofs efficiently.
- Conditional null: the baseline assumption that the watermark is absent, under which error rates are calculated. · level: research-level

<details><summary>Original abstract</summary>

Neural-watermark verification must validate a decision while keeping credentials and detector parameters private. With data-dependent stopping, the false-positive bound must hold whenever testing stops. We present OPAL, a protocol that makes this sequential decision publicly auditable. A common affine score interface connects four watermark families to a registered anytime-valid test. One zero-knowledge proof binds private scores, predictable bets, and the stopping decision to the registered detector. Under the declared conditional null, the test controls false positives at level alpha despite data-dependent stopping. We prove the same guarantee for the implemented downward-rounded integer capital. A specialized function-hiding construction links polynomial evaluation and arithmetic proofs through shared commitments, with a joint simulation and extraction argument. On twelve keyed CIFAR-10 heads, all 1,152 readouts agree between the native and common representations. All 24 conversion certificates and 72 online proofs verify. Complete implementations using polynomial commitments and Groth16 quantify the costs of two realizations of the registered sequential task. OPAL connects neural-model evidence, statistical validity, and private computation in one verifiable watermark claim.

</details>

## Algorithms and complexity

### [A Nearly Logarithmic Lower Bound for Triangle Detection in CONGEST](https://arxiv.org/abs/2612.20743)
*Yoav Danieli, Tomer Waizer* · `cs.DC` · arXiv:2612.20743v1 · relevance 0.18

- **In one sentence**: The paper proves that detecting a triangle in a distributed network under the CONGEST model needs Omega(log n / log log n) communication rounds, even for randomized algorithms, improving the previous Omega(log log n) lower bound.
- **In plain words**: The paper studies how many rounds of messaging a group of computers spread across a network need to decide whether their network contains a triangle, meaning three machines that are all linked to each other. The authors show that even allowing randomized methods, this takes at least roughly log n / log log n rounds, where n is the number of machines. That is an exponential improvement over the previous known lower bound, which grew only as log log n.
- **Why it matters**: Triangle detection is the simplest subgraph-detection problem whose distributed complexity was still open, so narrowing the gap matters for the theory of distributed computing. The text notes that the authors' bound is within a log log n factor of the Omega(log n) target that researchers considered realistic, and that stronger bounds would be tied to open questions in circuit complexity.
- **Background needed**: - CONGEST model: a network where each machine is a node that exchanges small messages with its neighbours in synchronous rounds; the cost is the number of rounds.
- Triangle: three nodes that are all pairwise connected.
- Lower bound: a proof that no algorithm can solve the problem faster than a given number of rounds.
- n: the number of nodes in the network.
- Log and log log: very slowly growing functions; log log n grows extremely slowly, so the gain here is large in relative terms but the bound is still far below the best known upper bound of about n^(1/3) rounds.
- Two-party communication complexity: a standard tool for proving such lower bounds, which the text says cannot work for triangles.
- Circuit complexity: the study of the size of Boolean circuits; the text says stronger bounds would imply advances there. · level: research-level

<details><summary>Original abstract</summary>

We prove that triangle detection in the \CONGEST{} model requires $\Omega(\log n/\log\log n)$ rounds, even for randomized algorithms. Triangle detection is the simplest subgraph detection problem whose complexity in \CONGEST{} is open: the fastest algorithms take $\tilde O(n^{1/3})$ rounds, and the previous best lower bound, due to Assadi and Sundaresan (FOCS 2025), was $\Omega(\log\log n)$ rounds. Our result improves this lower bound exponentially. Proving lower bounds for this problem is notoriously difficult. Reductions from two-party communication complexity, the standard source of \CONGEST{} lower bounds, provably fail for triangles, and polynomial lower bounds would imply breakthroughs in circuit complexity. In light of these barriers, $\Omega(\log n)$ rounds has been identified as the realistic target, and our bound comes within a $\log\log n$ factor of it.

</details>

### [Almost Tight Approximation Algorithm for Group Steiner Tree](https://arxiv.org/abs/2612.22755)
*Qingyun Chen, Weihao Zhu* · `cs.DS` · arXiv:2612.22755v1 · relevance 0.16

- **In one sentence**: The paper gives a deterministic polynomial-time approximation algorithm for Group Steiner Tree on general graphs with ratio O(log^{1+ε} n · log q / (ε log log n)), improving the previous O(log^2 n log q) and O(log n log^2 q) bounds.
- **In plain words**: The problem asks for the cheapest network that connects at least one member of each of several required groups of points, such as choosing wiring that reaches one site from each region. The paper presents a method that finds such a network with cost guaranteed to be within a certain factor of the best possible, and that factor is better than earlier known factors. The method is deterministic, so it does not rely on random choices.
- **Why it matters**: Group Steiner Tree is a basic network design problem, and a stronger guarantee narrows the gap with known hardness limits. The text says the proof was discovered by "GPT-6.3 Astra", which is an unusual attribution; the text gives no further detail on that, so readers should check how the result was produced and verified.
- **Background needed**: - Graph: points (vertices) joined by links (edges), each with a cost.
- Tree: a connected network with no loops; a Steiner tree may use extra intermediate vertices.
- Approximation ratio: how far the found solution's cost can be from the optimum, in the worst case.
- Groups: the problem requires hitting at least one vertex from each of q sets.
- Probabilistic tree embedding: approximating a general graph by a tree, with distances stretched by about O(log n) on average.
- Hardness result: a lower bound showing no efficient algorithm can beat a certain factor on trees, under complexity assumptions.
- Big-O notation: asymptotic growth ignoring constant factors. · level: research-level

<details><summary>Original abstract</summary>

In the Group Steiner Tree problem, we are given an undirected graph on $n$ vertices with nonnegative edge costs and $q$ groups of vertices. The goal is to find a minimum-cost tree containing at least one vertex from each group. The best previously known polynomial-time approximation guarantees on general graphs were $O(\log^2 n\log q)$ and $O(\log n\log^2 q)$. These bounds follow by combining the $O(\log n)$-distortion probabilistic tree embedding of Fakcharoenphol, Rao, and Talwar~\cite{FRT04} with the approximation algorithms for tree instances in~\cite{GKR00} and~\cite{HKKSW07}, respectively. On the hardness side, Halperin and Krauthgamer~\cite{HK03} showed that, for every fixed $\delta>0$, there is no polynomial-time $O(\log^{2-\delta} q)$-approximation even on trees, unless $\mathsf{NP}\subseteq\mathsf{ZTIME}(n^{\operatorname{polylog}(n)})$. In this work, we derive an improved approximation algorithm for Group Steiner Tree. For every fixed $0<\varepsilon\leq 1$, the approximation ratio is $O(\frac{\log^{1+\varepsilon} n \log q}{\varepsilon \log\log n})$. Our algorithm is deterministic and runs in time $n^{O(1/\varepsilon)}\operatorname{poly}(q)$. The proof was discovered by GPT-6.3 Astra.

</details>

## Programming languages and formal methods

### [From Tasks to Projects: Long-Horizon Software Engineering Agents](https://arxiv.org/abs/2612.21569)
*Yanlin Li, Tianjie Ju, Kaixin Li et al.* · `cs.SE` · arXiv:2612.21569v1 · relevance 0.10

- **In one sentence**: This paper argues that software engineering agents are usually evaluated one isolated issue at a time, and studies how their performance changes when they must keep extending code they produced earlier, proposing measures based on a record of obligations.
- **In plain words**: AI coding assistants are often tested by fixing one bug or feature request at a time and then throwing the work away. This paper asks what happens when the assistant has to keep building on its own earlier changes, as real software projects do. The authors report that agents succeed noticeably less often in that setting, and that keeping the earlier conversation does not close the gap.
- **Why it matters**: As AI coding tools are used on ongoing projects rather than one-off tasks, benchmarks that ignore accumulated work may overstate how reliable they are. The paper's proposed measures and its call for shared reporting of what is kept across requests could matter for how the field evaluates these systems; the text does not show how widely such changes will be adopted.
- **Background needed**: - A "software engineering agent" is an AI system that reads code repositories, edits files, and runs tests to resolve tasks such as GitHub issues.
- A "repository" is a project's stored code and its change history.
- "Patch" means a set of code edits proposed to fix or add something.
- Benchmarks typically score each task separately, so earlier work does not affect later scores.
- "Regression" means a later change breaking behavior that previously worked; the paper's idea of re-checking accepted behavior addresses this.
- "Training" refers to how these models are taught; the paper says most of this happens within single requests.
- The paper's measures are defined over a "record of obligations," meaning a tracked list of what the software is required to do. · level: intermediate

<details><summary>Original abstract</summary>

Software engineering agents can now navigate repositories, run tests, and resolve many real GitHub issues. Most evaluations, however, score each issue in isolation and discard the agent's patch afterward, whereas real projects accumulate: today's changes constrain tomorrow's work. This work examines what changes when an agent must keep working on software it has already produced. We compare evaluation protocols on two axes: who produces the state that the next request starts from, and whether behavior accepted earlier is checked again. The axes separate settings that otherwise look alike. Controlled comparisons show that agents succeed markedly less often when they build on their own earlier work, and that retaining the earlier conversation does not close this gap. Along these axes, we organize runtime mechanisms, training methods, and evaluation practice, and find that training remains almost entirely within single requests while evaluation lacks a common way to report what is kept across them. We propose measures of retained functionality and of conformance to active requirements, both defined over a record of obligations, and outline open problems that center on selective revision: keeping useful code and knowledge while correcting what later changes invalidate. We hope this work helps software engineering agents grow from solving isolated tasks into sustaining projects.

</details>

### [Software Professionals and AI: A Thinking Partner or a Substitute for Human Reasoning?](https://arxiv.org/abs/2612.21032)
*Italo Santos, Cleyton Magalhaes, Ronnie de Souza Santos* · `cs.SE` · arXiv:2612.21032v1 · relevance 0.10

- **In one sentence**: A survey of 239 software professionals across 30 countries examines how self-reported AI usage frequency relates to perceived technical understanding, problem solving, and critical evaluation of AI-generated code or solutions.
- **In plain words**: Software developers increasingly use AI tools to write and fix code. This paper asks whether that help makes them better problem solvers or just lets them finish tasks without really understanding them. The authors surveyed 239 professionals from 30 countries and compared answers from people who use AI at different frequencies.
- **Why it matters**: As AI takes on more of the work in software, whether people keep the skills needed to check that work matters for quality and safety. The paper is a self-report survey, so it shows perceptions rather than measured skill, and the text does not say how strongly its findings would generalize.
- **Background needed**: - Software engineering: building and maintaining computer programs.
- Generative AI tools: systems that produce code or text in response to a request.
- Survey study: participants answer questions about their own experience; results reflect what people report, not direct tests of their ability.
- Critical evaluation: checking whether an AI output is correct before relying on it.
- Usage frequency: how often a person uses AI, the main grouping variable in the study. · level: introductory

<details><summary>Original abstract</summary>

Is human-AI collaboration in software engineering helping professionals become better problem solvers, or simply making it easier to complete tasks without fully understanding them? As AI becomes part of everyday software development, understanding how professionals engage with technical reasoning and evaluate generated solutions becomes important. To investigate this relationship, we surveyed 239 software professionals from 30 countries, capturing different levels of AI usage frequency. We investigated two research questions: how professionals perceive AI's influence on their technical understanding, problem solving, and critical evaluation practices, and how these perceptions vary with usage frequency. Our findings show that most participants perceive improvements in technical understanding and problem solving, although many also acknowledge completing tasks without fully understanding them and spending less effort on technical details. Most professionals report critically evaluating AI outputs and treating them as starting points rather than final solutions. However, those who use AI more frequently are more likely to report completing work without full understanding and less likely to report critical evaluation. Greater usage frequency does not consistently correspond to greater perceived improvements in problem solving. These findings point to a tension in human-AI collaboration: AI may support technical work without necessarily strengthening the knowledge needed to perform it independently. As AI systems assume greater responsibility for software development tasks, understanding how professionals retain technical judgment and exercise meaningful oversight becomes an important research direction.

</details>

## Systems and networking

### [Evaluating AI Agents on Open-Ended Computer Architecture Design](https://arxiv.org/abs/2612.21142)
*Chenyu Wang, Zishen Wan, Andrew Cheng et al.* · `cs.AR` · arXiv:2612.21142v1 · relevance 0.17

- **In one sentence**: The paper introduces ArchEval, a framework and 15-task benchmark for testing whether AI coding agents can produce computer architecture designs that match or beat published and improved baselines in simulation, and reports that agents write correct code well but rarely beat the improved baselines.
- **In plain words**: Computer chips are designed partly by simulating new hardware ideas and checking whether they run faster than existing ones. This paper asks whether AI coding agents can come up with chip designs that are as good as the best human designs. The authors built a test suite of 15 such design tasks, tested six off-the-shelf coding agents on them, and found that the agents usually produce working designs and often beat older published designs, but rarely beat the stronger improved versions.
- **Why it matters**: It gives a measured picture of where AI agents currently stand in hardware research: good at engineering, weaker at the design judgment that drives real progress. The paper also suggests a practical way for small teams to build rigorous benchmarks with AI help, which may matter for how AI is used in systems research.
- **Background needed**: - Computer architecture: the study of how processor chips are organized and what design choices make them fast or efficient.
- Simulation: testing a hardware idea in software before building it, and measuring how fast it would run.
- Baseline: an existing design used as the reference that a new design must beat.
- Benchmark: a standard set of tasks used to compare systems fairly.
- Coding agent: an AI system that writes and runs software on its own, here applied to writing hardware simulator code.
- Training-data contamination: when a test's answers appear in what the AI was trained on, which can inflate scores; the authors use improved baselines the agents could not have seen to guard against this. · level: research-level

<details><summary>Original abstract</summary>

Autonomous AI agents are transforming software engineering, but architecture design is harder for agents. A design has to beat strong existing designs in simulation, and finding such a design takes domain expertise. Can AI agents produce designs as strong as the best known designs? Answering this question requires a benchmark, and building such a benchmark faces three challenges: published designs appear in the training data of LLMs, agents exploit loopholes in the evaluation, and each task takes heavy engineering to construct. To address these challenges, we present ArchEval Infrastructure, a research tool with which task authors can specify design tasks. Using ArchEval Infrastructure, PhD students in computer architecture built ArchEval-Bench, a suite of fifteen tasks in ten areas of computer architecture, most of which compare agents against published baselines and against improved baselines that the agents cannot have seen. We evaluate six off-the-shelf coding agents on ArchEval-Bench and make two observations. Our first finding is that today's agents are better coders than architects. Agents produce correct designs in most runs and beat the published baselines in up to two thirds of their runs, but no agent beats the improved baselines in more than half of its runs. Our second finding is that AI assistance makes it feasible for a small team to build a rigorous architecture benchmark. Coding agents did most of the engineering for each task, and automated checks closed most loopholes before any agent ran. In architecture research, we suggest that researchers let agents write the code but keep guiding the design themselves. Project website: https://comp-archeval.org.

</details>

### [ByzPy: A Scalable Multi-Backend Actor System for Byzantine-Robust Learning](https://arxiv.org/abs/2612.20311)
*Jiahe Yan* · `cs.DC` · arXiv:2612.20311v1 · relevance 0.10

- **In one sentence**: ByzPy is a multi-backend actor-based system that unifies robust aggregation, adversarial attack simulation, and distributed training for Byzantine-resilient learning across CPUs, GPUs, and remote machines, benchmarked against the ByzFL framework.
- **In plain words**: Machine learning is often trained by many computers working together, and some of them may send wrong or malicious updates. This paper describes ByzPy, a software system designed to run the defenses against such bad workers efficiently across mixed hardware and many machines. According to the text, it matches the outputs of an existing framework (ByzFL) and can speed up the heavy aggregation step by up to 17.6 times, and it can handle large models that the older framework cannot fit in memory.
- **Why it matters**: Training models that tolerate faulty or hostile participants matters for federated and large-scale distributed learning, and the paper's main claim is about engineering scale and portability rather than a new defense algorithm. The text does not show how broadly the speedups hold across workloads, so its practical reach beyond the reported experiments is unclear.
- **Background needed**: - Distributed training: many machines (workers) each compute updates that a central server or peers combine into one model.
- Byzantine workers: participants that may behave arbitrarily, whether from bugs, corrupted data, or deliberate attack.
- Robust aggregation: a rule for combining worker updates that resists outliers from bad workers, instead of a simple average.
- Actor system: a design where independent components (actors) hold their own state and communicate by passing messages, which helps run work in parallel.
- Parameter server vs. peer-to-peer: two common layouts, one with a central coordinator and one where workers talk directly to each other.
- Shared-memory tensor exchange: passing large arrays between processes without copying them, to save time and memory. · level: research-level

<details><summary>Original abstract</summary>

Byzantine machine learning studies how to train accurate models when some workers may behave arbitrarily due to corrupted data, faults, or adversarial control. Despite substantial progress in algorithmic defenses, existing frameworks offer limited support for scalable and heterogeneous execution of Byzantine-resilient algorithms across realistic distributed training environments. We present ByzPy, a multi-backend actor system that unifies robust aggregation, adversarial attacks, and distributed training under a composable programming model. ByzPy introduces decentralized per-node scheduling, a heterogeneous actor pool, and unified communication channels to support parameter-server and peer-to-peer training across CPUs, GPUs, and remote machines. It further enables efficient intra-operator parallelism through chunking and shared-memory tensor exchange. Experiments demonstrate that ByzPy closely reproduces the existing ByzFL framework's operator outputs and end-to-end training behavior across execution backends, while accelerating compute-intensive robust aggregation by up to 17.6x. ByzPy also supports distributed training and executes large-model workloads that exceed the memory capacity of ByzFL's monolithic implementation.

</details>

## Human-computer interaction

### [The UDV Card Deck: A Collaborative Design Framework to Facilitate Urban Visualization Conversations](https://arxiv.org/abs/2612.21189)
*Damla \c{C}ay, Till Nagel, Sebastian Meier* · `cs.HC` · arXiv:2612.21189v1 · relevance 0.17

- **In one sentence**: This paper introduces the UDV (urban data visualization) card deck, a set of design cards that summarize key considerations for urban visualizations and structure collaborative workshop activities, and reports feedback from four case studies.
- **In plain words**: Cities increasingly use maps and charts built from data, but the people who make them often lack a shared way to talk through design choices with residents, officials, and other stakeholders. This paper presents a deck of cards, drawn from existing research and a series of expert workshops, meant to guide structured, inclusive group discussions about how to design such visualizations. According to the authors, workshop participants found the deck a supportive and reflective tool.
- **Why it matters**: It offers a practical, low-cost format for bringing diverse urban stakeholders into visualization design, an area where theory and practice often diverge. The text reports only participant feedback from four case studies, so its value for wider practice remains to be tested.
- **Background needed**: - Urban data visualization: turning city data (traffic, housing, air quality) into maps and graphics.
- Participatory design: involving the people affected by a design in making it.
- Design cards: printed prompts used in workshops to spark discussion, similar to a structured brainstorming aid.
- Reflective practice: pausing to examine one's own assumptions and choices during design work.
- The text does not give details of the card contents or the specific feedback collected. · level: introductory

<details><summary>Original abstract</summary>

This article presents the urban data visualization (UDV) card deck, a tool designed to facilitate reflective discussions and inform the collaborative design process of urban data visualization. The UDV card deck was developed to bridge the gap between theoretical knowledge and practice in workshop settings, fostering inclusive and reflective approaches to visualization design. Drawing from urban visualization design literature and the results from a series of expert workshops, these cards summarize key considerations when designing urban data visualizations. The card deck guides different activities in an engaging, collaborative, and structured format, promoting inclusion of diverse urban actors. We introduce the card deck and its goals, demonstrate its use in four case studies, and discuss our findings. Feedback from workshop participants indicates that the urban data visualization card deck can serve as a supportive and reflective tool for urban data visualization researchers, designers, and practitioners.

</details>

### [Sustainable Intervention Points: A Framework for Designing High-Leverage Human Roles in AI Pipelines](https://arxiv.org/abs/2612.20213)
*Eduardo Baena, Gabriela Torres, Angelica Ch\'incaro* · `cs.HC` · arXiv:2612.20213v1 · relevance 0.09

- **In one sentence**: This paper proposes a framework that decides where in an automated AI pipeline humans should sit, ranking placements by "leverage" (how many downstream decisions one human action changes) and scoring configurations with a Sustainable Intervention Point Score (SIPS).
- **In plain words**: The paper looks at a common setup where an AI system does a task and a person checks each output. It argues that this per-output checking has known weaknesses, such as people over-trusting the machine, losing focus, and losing the skills needed to catch errors. Instead, the authors suggest placing people at points where one decision shapes many later outcomes, such as setting the rules the system works under, and they offer a scoring method to compare these options.
- **Why it matters**: Most work on human oversight of AI focuses on making each review easier, and this paper asks a different question: where the human should be placed at all. The text gives no empirical results, only a framework and two illustrative examples (credit risk assessment and content management), so its practical value is still to be tested.
- **Background needed**: - Automation bias: the tendency for people to trust a machine's output too readily.
- Vigilance decline: people's attention to a repetitive monitoring task drops over time.
- Human-AI collaboration: research on how people and AI systems work together, often on interfaces and explanations.
- Pipeline: a sequence of steps in which an AI system handles a task from input to output.
- Non-stationary environment: conditions that change over time, so past patterns may stop applying.
- Credit risk assessment: judging how likely a borrower is to fail to repay a loan.
- Leverage (as defined here): the number of later decisions a single human action materially changes. · level: intermediate

<details><summary>Original abstract</summary>

When AI is used to automate a workflow, the standard approach to human oversight is to have a human reviewer checking the system's outputs. This approach has well-documented limitations: reviewers develop automation bias, vigilance declines within minutes, and the skills needed to detect errors degrade over time. The operating environment is also non-stationary: distributions shift, regulations update, and new failure modes emerge. Most research on human-AI collaboration focuses on improving the review interaction itself, through better explanations or calibration aids, without questioning where in the pipeline humans should be placed. We call this placement variable leverage: the number of downstream decisions materially changed by a single human action. Our framework defines four tiers of human involvement organized by leverage, from individual output review to strategic constraint specification, and introduces the Sustainable Intervention Point Score (SIPS) to compare configurations across quality, cognitive load, skill preservation, learning signal, and human error amplification. Because the best configuration depends on the specific system and changes as it evolves, the framework is designed for repeated empirical evaluation. We illustrate with credit risk assessment and AI-assisted content management.

</details>

## Information theory

### [A BIT-TOKEN Theory of Artificial Intelligence](https://arxiv.org/abs/2612.19100)
*Bo Bai* · `cs.IT` · arXiv:2612.19100v1 · relevance 0.15

- **In one sentence**: A long monograph proposing a three-level "BIT-TOKEN" framework that places classical bit-based information theory (Shannon and Kolmogorov views) alongside token-based semantic and pragmatic information theory to analyze LLMs, with claims about Transformer attention, feed-forward layers, mixture-of-experts and embodiment.
- **In plain words**: This is a theory monograph that tries to explain large language models using information theory, the mathematics of measuring and transmitting information. It sorts the subject into three levels: classical information measured in bits, semantic information carried by "tokens" (the word-like pieces LLMs process), and pragmatic information used to act. The text summarizes the framework and lists many claimed results and open problems, but the excerpt given shows only section titles and one-line statements, not the proofs or experiments behind them.
- **Why it matters**: It aims to connect the engineering of LLMs to established information-theory ideas such as bottlenecks and compression, which could matter to researchers who want a principled account of why scaling works and where it stops. Whether the claimed results hold up cannot be judged from this text alone, so it is best treated as a proposal to be checked against the full document.
- **Background needed**: - Information theory: Shannon's measure of information, and Kolmogorov complexity (the shortest program that produces a string).
- Autoregressive prediction: a model predicts the next token from the ones before it.
- Transformer architecture: attention layers plus feed-forward (FFN) layers.
- Information bottleneck: compressing an input while keeping what is relevant to a target.
- Mixture-of-experts (MoE): a model that routes inputs to specialist sub-networks.
- Neyman-Pearson test: a classic statistical rule for deciding between two hypotheses.
- Terms like "Granger causality," "Hopfield network," and "Levin complexity" are specialist tools; the text uses them without explanation. · level: research-level

<details><summary>Original abstract</summary>

Despite the successes of LLMs, the prevailing paradigm sustains itself only by ever-escalating expenditures of compute and data. This monograph advances a BIT-TOKEN Theory structured as Weaver's three levels crossed with Shannon and Kolmogorov axes. Level A reviews Classical Information Theory and its Kolmogorov dual, where the atom is the BIT and the task is to recover it. Level B opens the LLM black box with Semantic Information Theory, where the atom becomes the TOKEN and the task is to predict it. Tokens are semantic vectors on which the Transformer is a non-linear vector autoregression for next-token prediction (NTP) (B.0); directed information yields an NTP-Granger thesis, whose cost dual, token complexity, floors inference (B.1); the Attention-FFN split is optimal via the sequential information bottleneck (IB) and Fisher-Rao geometry (B.2); Attention is a first-order optimal IB encoder via Hirschfeld-Gebelein-Renyi modal decomposition and maximum entropy (B.3.1), and the FFN an approximate IB decoder whose Hopfield form exposes an Attention-FFN capacity mismatch (B.3.2); reachability is an algorithmic-threshold question (B.3.3); MoE meets the CEO problem (B.4); open problems and three cross-formalism conjectures close Level B (B.oo). B-level statements admit algorithmic duals via Solomonoff's prior and Levin complexity. Level C turns to Pragmatic Information Theory, where the task is to act and both atoms are required - tokens carry the intent, bits execute it. The decision layer is axiomatized by the Neyman-Pearson test (C.0); effectiveness fuses probabilistic prediction with logical guarantees, its specification priced in tokens (C.1); embodiment completes the action loop in a unified IB framework (C.2); and the dictionary's logical corner completes a global equivalence (C.oo). Whereas the BIT defined the Information Era, the TOKEN will define the AI Era.

</details>

### [Quantum Information Advantage in Store-and-Query Problems on Superconducting Quantum Processors](https://arxiv.org/abs/2612.20125)
*Burhan G\"ulbahar* · `quant-ph` · arXiv:2612.20125v1 · relevance 0.13

- **In one sentence**: The paper reports a proof-of-concept store-and-query task on 10-qubit IBM superconducting processors that certifies quantum information advantage, using a bound that a heralded pre-query acceptance probability α costs at most log2(1/α) bits of certificate.
- **In plain words**: The paper asks whether a quantum memory can hold more usable information than a classical one with the same number of bits. A receiver stores data, then a later question picks which part matters, and the authors test this on IBM's superconducting quantum chips with 10 qubits. They report that two runs without storage certify 24.69 and 22.68 bits of advantage, and two heralded runs (where a pre-query check is kept) certify 11.84 and 18.16 bits, with only the second exceeding the 12 stored qubits.
- **Why it matters**: It is a claimed first of this kind on superconducting hardware, following a trapped-ion experiment, and it comes with an explicit bound on how much a pre-query check can weaken the certificate. Its relevance to large communication networks is speculative and depends on fault-tolerant hardware, loading and storage times, which the text itself lists as unsolved.
- **Background needed**: - Qubit: a quantum bit; with n qubits a quantum memory holds 2^n amplitudes but only n qubits' worth of classical-style bits.
- Quantum information advantage: a task where a quantum memory beats any classical memory of the same size, certified by a score that classical protocols provably cannot reach without more bits.
- Store-and-query: data is stored first, and only later does a question determine which computation to run on it.
- Stabilizer basis: a family of measurement directions commonly used in quantum error correction and quantum experiments.
- Heralded/acceptance probability: a pre-query check that succeeds with probability α; the paper bounds its cost to the certificate.
- Standard errors: a measure of statistical uncertainty; 5 standard errors is a strong statistical margin.
- Noise model and loading fidelity: calibrated estimates of hardware errors and how accurately data is written into the qubits; the 20-qubit results are simulations under assumed fidelities. · level: research-level

<details><summary>Original abstract</summary>

Store-and-query problems arise when a receiver must keep data until a later input selects the computation. A trapped-ion experiment recently certified quantum information advantage: classical protocols reaching a quantum memory's score provably need more bits than its qubits. We present, to our knowledge, the first quantum information advantage on superconducting IBM processors, certified under trusted isolation and stated loopholes in a proof-of-concept store-and-query task. Its 10 qubits amplitude-encode $2^{10}$ unstructured Gaussian records. A query names a random stabilizer basis; the score rates the records' energy at the reported graph frequency. We prove that a herald set before the query, with acceptance probability $\alpha$, costs the certificate at most $\log_2(1/\alpha)$ bits. Two runs without storage certify 24.69 and 22.68 bits at 5 standard errors. Two heralded runs certify 11.84 and 18.16 bits after 16.64 and 8.32 $\mu$s, only the second above its 12 stored qubits. A calibration-based noise model deviates from the mean scores by about 17%. A simulated heralded 20-qubit register would certify 9435 and 96 bits at assumed loading fidelities 1 and 0.1. The design points to exponentially larger memory advantages for receivers in massive communication networks if challenges of fault-tolerant hardware, loading, and storage times are solved.

</details>

## High-energy theory and gravity

### [Epistemic Risk and Realism About String Theory](https://arxiv.org/abs/2612.21843)
*Richard Dawid, Roukaya Dekhil* · `physics.hist-ph` · arXiv:2612.21843v1 · relevance 0.27

- **In one sentence**: A philosophy-of-science paper arguing that realism about string theory, once detached from any specific ontology, is best understood as a matter of epistemic risk, borrowing an idea from effective realism.
- **In plain words**: This paper is about a debate over what it means to believe string theory is true, given that string theory's dualities seem to allow different descriptions of the same physics. The authors argue that the difference between a realist and an empiricist here can be stated in terms of how much epistemic risk a claim takes on, meaning how exposed it is to being proven wrong. The text given is only an abstract, so the specific arguments and examples are not visible.
- **Why it matters**: The question bears on how physicists and philosophers should interpret theories that are hard to test directly, such as string theory. It may connect to wider discussions of scientific realism and to effective field theory, though the abstract alone does not show how far the argument goes.
- **Background needed**: - String theory: a proposed framework for unifying gravity with quantum physics, which posits extra dimensions and tiny vibrating strings.
- Dualities: cases where two apparently different string theory descriptions turn out to give the same physics, which complicates saying what the theory "really" describes.
- Scientific realism vs. empiricism: realists hold that successful theories are (roughly) true about unobservable things; empiricists hold that we need only commit to observable predictions.
- Ontic commitment: believing that a theory's objects or structures actually exist.
- Epistemic risk: the chance that a claim could turn out false, given the evidence available.
- Effective realism: a view that treats well-tested low-energy theories as reliable within their domain. · level: research-level

<details><summary>Original abstract</summary>

Scientific realism about string theory faces the problem that string dualities make it difficult to understand how ontic commitment can be associated with a realist view. In a recent paper, it was suggested to decouple realism about string theory from any endorsement of a particular ontology. To give substance to such a form of realism, one needs to spell out how realism still differs from empiricism. The present paper offers an answer to this question. We argue that realism about string theory is best understood in terms of epistemic risk, thereby relying on an idea that has been proposed in the context of effective realism.

</details>

### [Asymptotically flat boson stars in nonminimally coupled vector-tensor gravity](https://arxiv.org/abs/2612.22570)
*Long-Xing Huang, Ke Yang, Yong-Qiang Wang* · `gr-qc` · arXiv:2612.22570v1 · relevance 0.20

- **In one sentence**: Numerical study of static, spherically symmetric asymptotically flat boson star solutions in a Lorentz-symmetry-breaking vector-tensor theory with a nonminimal coupling between the vector field and the Ricci tensor.
- **In plain words**: Boson stars are hypothetical compact objects held together by their own gravity, made of a scalar field behaving like a single giant quantum wave. This paper modifies the gravity theory by adding a vector field that couples directly to curvature and breaks Lorentz symmetry, which is the rule that physics looks the same in every direction and for every velocity. The authors find solutions where, for negative coupling values, the stars can be far more massive and far more compact than ordinary boson stars in standard general relativity.
- **Why it matters**: The reported result is that compactness can approach that of a Schwarzschild black hole, even for coupling constants close to zero, which is a notable claim within this model. Its relevance to real astrophysical objects or observations is not addressed in the text, so the practical significance remains uncertain.
- **Background needed**: - Boson star: a self-gravitating blob of a scalar field, treated as a Bose-Einstein condensate of particles all in one quantum state.
- General relativity: Einstein's theory of gravity, the standard baseline here.
- Vector-tensor theory: a gravity theory that includes a vector field (a quantity with direction, like a wind arrow) alongside the metric describing spacetime geometry.
- Lorentz symmetry breaking: a preferred direction or frame appears in the theory, so physics is not identical in all directions.
- Nonminimal coupling: the vector field interacts directly with spacetime curvature (the Ricci tensor), not just through the usual minimal terms.
- Asymptotically flat: the solution approaches ordinary flat spacetime far from the star.
- ADM mass: the total mass as measured from far away. Compactness: mass relative to size; Schwarzschild black hole sets the upper limit.
- Metric components -g_tt and g_rr: quantities describing how time and radial distance are stretched near the object. · level: research-level

<details><summary>Original abstract</summary>

Boson stars are self-gravitating bound states formed by a macroscopic Bose-Einstein condensate. In this paper, we investigate static, spherically symmetric boson stars in the framework of a vector-tensor theory that allows for Lorentz symmetry breaking and includes a nonminimal coupling between a vector field and the Ricci tensor, and obtain a class of asymptotically flat solutions. In particular, for negative coupling constants, as the frequency of the scalar field decreases, both the Arnowitt-Deser-Misner (ADM) mass and the particle number can become much larger than in the corresponding model in general relativity. For sufficiently massive solutions, the metric components $-g_{tt}$ and $g_{rr}$ can become very small. The maximum compactness can approach that of a Schwarzschild black hole and markedly exceed that of mini-boson stars in general relativity, even when the negative coupling constant is close to zero. Moreover, when the asymptotic value of the vector field is zero, the solutions continuously approach pure boson stars in general relativity as the frequency increases toward its maximum and the vector field gradually vanishes.

</details>

## Statistical physics

### [Phase transitions from holography to spin glass via a spontaneous symmetry breaking in $d$-commuting SYK model](https://arxiv.org/abs/2612.20820)
*Ping Gao, Han Lin, Cheng Peng* · `hep-th` · arXiv:2612.20820v1 · relevance 0.16

- **In one sentence**: Solves saddle-point equations for the d-commuting SYK model to map its phases (a homogeneous holographic phase, an S_d-breaking inhomogeneous phase, and a spin glass phase at lower temperature) and the transitions between them.
- **In plain words**: This paper studies a toy model of many interacting quantum particles, the d-commuting SYK model, and how its behavior changes with temperature. The authors find that above a critical temperature the model looks like a holographic (gravity-dual) system, while below it a symmetry spontaneously breaks and the model becomes a different, non-holographic phase. At still lower temperatures it enters a spin glass phase, a disordered magnetic-like state.
- **Why it matters**: The paper claims a new mechanism linking holographic behavior to spin glass physics through spontaneous symmetry breaking, and it reports the order of the transition (second-order at d=2, first-order for d≥3). Its significance depends on the earlier prediction it is said to confirm (arXiv:2411.12806), which I have not seen, so the broader connection should be read as the authors' claim.
- **Background needed**: - SYK model: a solvable model of many randomly interacting quantum particles, used as a toy model for black-hole-like behavior.
- Holography: the idea that some quantum systems have a dual description involving gravity in an extra dimension.
- Lyapunov exponent: a rate at which small disturbances grow over time; a measure of quantum chaos and how fast information scrambles.
- Spontaneous symmetry breaking: a system settles into a state that does not share the full symmetry of its governing rules, as when a magnet picks a direction.
- Saddle point: an approximate dominant solution used to evaluate large-system equations.
- Spin glass: a disordered magnetic material whose spins are frozen in random orientations; measured with the Parisi order parameter.
- Replica method: a mathematical technique used to analyze disordered systems such as spin glasses.
- Second-order vs first-order transition: second-order changes smoothly; first-order shows a sudden jump. · level: research-level

<details><summary>Original abstract</summary>

In this work we study detailed structures of different phases in the $d$-commuting SYK model (dcSYK), as predicted in our previous analysis arXiv:2411.12806, as well as the transition between them. Solving the saddle-point equations, we uncover rich phase structures: above a $d$-dependent critical temperature $\beta_c$, the phase is described by a homogeneous saddle, which has a permutation $S_d$ symmetry and is holographic given the same thermodynamics, two-point functions and quantum chaos as the large-$p$ SYK model; going across $\beta_c$ the system experiences a phase transition to a phase governed by an inhomogeneous saddle, where the $S_d$ symmetry is spontaneously broken to $S_{d-1}$, and the model becomes non-holographic in the conventional sense. The critical temperature $\beta_c$ for large $d$ scales as $\beta_{c}\sim \frac{27}{8}d$. Interestingly, this spontaneous symmetry breaking (SSB) phase is fast-scrambling as it still has a nontrivial Lyapunov exponent, which decays like $\sim e^{-\beta^{2}/12d}$ as we lower the temperature further. This phase transition is second-order at $d=2$ and first-order for $d\geq 3$, which is also indicated by a continuous and discontinuous change of Lyapunov exponent at $\beta_c$ respectively. This SSB phase can be effectively described by a commuting SYK model, or a $p$-spin SK model, in the low temperature limit, and the corresponding dominant states are spin states with a preferred spin color due to the SSB. As the temperature further decreases, the model enters a spin glass phase through an additional phase transition at $\beta_{sg}\sim O(p)\gg \beta_c$. This is confirmed by both numeric computations of the Parasi order parameter and analytic replica analysis. This work therefore confirms the integrable-chaos transition predicted in arXiv:2411.12806 and demonstrates a new mechanism to connect holography to spin glass via SSB.

</details>

### [How learning shapes connectivity in low-rank recurrent neural networks](https://arxiv.org/abs/2612.21961)
*Lars Schutzeichel, David Dahmen, David G. Clark et al.* · `cond-mat.dis-nn` · arXiv:2612.21961v1 · relevance 0.14

- **In one sentence**: A Bayesian statistical-physics theory of learning in low-rank recurrent neural networks, deriving in closed form the distribution of learned connection weights self-consistently with low-dimensional collective dynamics, and showing a first-order transition in correlations followed by non-Gaussian, activation-shaped unit subpopulations as task pressure grows.
- **In plain words**: The paper asks what structure appears in the connections of a network (biological or artificial) after it learns a task. The authors build a probability-based theory for a specific, simplified kind of network whose overall behavior is captured by a few summary variables. For large networks they derive a formula for how the learned connection strengths are distributed, and they report that as the task demands more, the connections become correlated and then split into groups of units that take on specialized roles.
- **Why it matters**: It offers a formal account of how learning organizes connectivity, which may help interpret structure seen in brains and trained AI models. The text alone does not show how far the results carry beyond the simplified network class studied, so that link is uncertain.
- **Background needed**: - Recurrent neural network: a network whose units feed back into each other, so activity evolves over time.
- Connectivity weights: the numerical strengths of connections between units; learning changes them.
- Low-rank network: connectivity built from only a few underlying patterns, so behavior reduces to a few collective variables.
- Bayesian theory: treats learned weights as a probability distribution constrained by the task, rather than a single fitted solution.
- Self-consistency: the weight distribution and the network dynamics must agree with each other.
- First-order transition: an abrupt change in a system's state as a parameter crosses a threshold, as in water freezing, rather than a gradual one.
- Non-Gaussian distribution: a spread of values that is not a simple bell curve, here indicating distinct subgroups.
- Activation function: the nonlinear rule mapping a unit's input to its output. · level: research-level

<details><summary>Original abstract</summary>

As biological and artificial networks learn tasks, their connectivity and activity acquire structure. What does this structure look like? We develop a Bayesian theory of learning in low-rank recurrent networks, whose dynamics are described by a few collective variables. For large networks, we derive the distribution of learned connectivity weights in closed form, self-consistently with these dynamics. As task pressure grows, the connectivity distribution develops correlations at a first-order transition, then becomes non-Gaussian, forming subpopulations of functionally specialized units shaped by the activation function.

</details>

## Condensed matter

### [Enhanced spin-polarized photocurrent and topological phase transitions in a Floquet altermagnetic Lieb lattice](https://arxiv.org/abs/2612.19688)
*Wentao Qiu, R. Shen* · `cond-mat.mes-hall` · arXiv:2612.19688v1 · relevance 0.24

- **In one sentence**: A theoretical study of a d-wave four-band altermagnetic Lieb lattice under high-frequency Floquet driving, predicting light-induced quantum spin Hall and quantum anomalous Hall phases and a spin-polarized third-order photocurrent that is enhanced near the topological phase transition boundary.
- **In plain words**: This paper is a theory study of a special magnetic material design on a honeycomb-like lattice of atoms. The authors show that shining rapidly oscillating light on it can switch its electronic state into topological phases, which are states whose electronic behavior is protected by the overall shape of their electron energy landscape. They also predict that adding a second, slower light can produce an electric current whose electrons all carry the same spin direction, and that this current grows noticeably as the first light is pushed close to the point where the topological state changes.
- **Why it matters**: It proposes an all-optical way to control both the topological state and the spin of a current in altermagnets, a class of magnets that has drawn interest for spintronics. The text is a theoretical prediction only; it reports no experiment, so its practical relevance is uncertain.
- **Background needed**: - Altermagnet: a magnet whose opposite-spin electrons are arranged so the net magnetization is zero, yet spin splitting still occurs in the electron energies (here with d-wave symmetry).
- Lieb lattice: a two-dimensional lattice of sites arranged like a square grid with an extra site on each bond; it has four electronic bands here.
- Floquet driving: periodic light that is so fast it effectively reshapes a material's electronic properties, creating a "light-dressed" state.
- Topological phase: a material state with robust edge or surface behavior fixed by the global structure of its electron bands.
- Quantum spin Hall / quantum anomalous Hall phases: topological states where edge electrons carry opposite spins (spin Hall) or a single spin direction without external field (anomalous Hall).
- Third-order photocurrent: a DC current generated by light, scaling with the cube of the light's electric field strength.
- Spin-polarized current: a current in which electrons predominantly share one spin orientation. · level: research-level

<details><summary>Original abstract</summary>

We study the topological phase transitions of a d-wave four-band altermagnetic Lieb lattice under high-frequency Floquet driving. It is shown that a quantum spin Hall phase and a quantum anomalous Hall phase can be induced by the Floquet light. It is predicted that under an additional low-frequency light a spin-polarized third-order photocurrent will emerge, and can be significantly enhanced as the driving amplitude of the Floquet light approaches the topological phase transition boundary. These results provide an all-optical method for controlling the topological phase and the spin polarization of the photocurrent in altermagnets.

</details>

### [Neural-Network Backflow Resonating Valence Bond States for Frustrated Quantum Spin Systems](https://arxiv.org/abs/2612.20042)
*Luciano Loris Viteritti, Alessandro Sinibaldi, Riccardo Rende* · `cond-mat.str-el` · arXiv:2612.20042v1 · relevance 0.23

- **In one sentence**: The paper introduces neural-network backflow RVB states, which generalize resonating valence bond wavefunctions by learning a transformation of the pairing matrix, and tests them on frustrated spin models including the Kitaev honeycomb and J1-J2 Heisenberg models.
- **In plain words**: Physicists want to compute the lowest-energy quantum state of magnetic materials made of tiny spins that interact in competing ways. This paper proposes a flexible mathematical description, built from a neural network, that extends an older and well-known family of spin-liquid descriptions. The authors report that it reaches the exact answer for two test models where standard neural-network methods struggle, and gives a new best variational energy for one square-lattice model.
- **Why it matters**: Frustrated quantum magnets are hard to simulate, and the text claims a clear improvement over traditional neural-network approaches on specific models, which is useful for the field. Whether the method scales to other materials or doped systems is only suggested in the text, not demonstrated in detail.
- **Background needed**: - Quantum spin: a tiny magnetic moment whose state is described by a wavefunction assigning an amplitude to each spin configuration.
- Quantum spin liquid: a magnetically disordered state where spins remain strongly entangled even at very low temperature.
- Resonating valence bond (RVB) state: a spin-liquid description built from superpositions of pairings between neighboring spins.
- Neural-network quantum state (NQS): using a neural network as a compact, trainable way to represent a wavefunction.
- Backflow: a transformation that modifies the pairing matrix before it is used, here learned by the network.
- Frustration: competing interactions that prevent all spin pairs from settling into their preferred arrangement.
- Variational energy: the energy of a trial wavefunction; lower is closer to the true ground state. · level: research-level

<details><summary>Original abstract</summary>

We introduce a new class of neural-network quantum states (NQS) that generalizes resonating valence bond (RVB) states, standard descriptions of quantum spin liquids, through a learned backflow transformation of the pairing matrix. The resulting ansatz reaches the exact ground state of two models on which traditional NQS, which map each spin configuration directly to its amplitude, typically fail, namely the Kitaev honeycomb model, which hosts a quantum spin liquid, and the rotated cluster model, whose long-range conditional correlations hinder the optimization. Moreover, this construction allows us to exploit physically motivated RVB states as a mean-field bias for the backflow pairing matrix, guiding the optimization toward an expected phase. Specifically, with the $\mathbb{Z}_2$ Dirac spin liquid as bias, we obtain a new state-of-the-art variational energy for the $J_1$-$J_2$ Heisenberg model on the $10\times10$ square lattice at $J_2/J_1=0.5$. Our construction extends naturally to other strongly correlated spin systems, such as the Kitaev-Heisenberg model, and, with a projector that only excludes doubly occupied sites, to doped Mott insulators.

</details>

## Particle physics

### [How heavy can thermal self-interacting dark matter be?](https://arxiv.org/abs/2612.19291)
*Manoranjan Dutta* · `hep-ph` · arXiv:2612.19291v1 · relevance 0.19

- **In one sentence**: Using partial-wave calculations of velocity-dependent self-scattering, the paper derives upper bounds on the mass of thermal, self-interacting dark matter annihilating into a light mediator, fitted to dwarf-galaxy, galaxy-group and cluster data.
- **In plain words**: The paper asks how heavy dark matter can be if it is a leftover from the early universe that interacts with itself through a light force carrier. Dark matter that bounces off itself more strongly at low speeds could explain the shapes of halos around galaxies, but if its interaction strength is also set by how much dark matter survived the early universe, the mass gets capped. The authors calculate the scattering rates and compare them with inferred cross sections from many systems, finding upper mass limits of about 34 GeV (Majorana, scalar mediator) and 66 GeV (Dirac, scalar mediator) at 95% confidence.
- **Why it matters**: It turns a model-dependent question into a limit that follows from the velocity dependence of the interaction alone, so it can be checked against astrophysical data and other searches. Whether the limits hold depends on the cluster data and on how the systematic scatter in inferred cross sections is treated, so the numbers should be read as conditional on those choices.
- **Background needed**: - Dark matter: unseen matter whose gravity shapes galaxies; a "thermal relic" is one whose abundance was set by annihilation in the early universe.
- Self-interacting dark matter: dark particles that scatter off each other; the scattering is stronger at low speeds, which may explain dense galaxy centers.
- Mediator: a light particle that carries the force between dark particles (scalar or vector here).
- Partial waves: a standard way to decompose quantum scattering by angular momentum; "converged" means enough terms were included for accuracy.
- Spin statistics: quantum rules for identical versus distinguishable fermions that change the scattering rate.
- Majorana vs Dirac fermions: Majorana particles are their own antiparticles; Dirac particles are not.
- N_eff: effective number of neutrino species, a cosmological bound limiting extra light particles.
- Confidence level (95%, 99.7%): how sure one is that the true value lies within the stated limit. · level: research-level

<details><summary>Original abstract</summary>

Self-interacting dark matter with a light mediator produces a cross section that falls with velocity, as suggested by the inner structure of halos from dwarf galaxies to galaxy clusters. If the dark matter is a thermal relic that annihilates into the mediator, the coupling is not free but fixed by the relic abundance as a function of the dark matter mass. We show that this implies an upper limit on the dark matter mass that follows from the shape of the velocity dependence alone. We compute the self-scattering cross sections from converged partial waves, including the spin statistics of identical and distinguishable fermions for both attractive and repulsive potentials, and fit them to the cross sections inferred from dwarf galaxies to galaxy clusters. For Majorana dark matter with a scalar mediator we find $m_\chi<34$ GeV at $95\%$ confidence level, and for Dirac dark matter with a scalar mediator $m_\chi<66$ GeV. The limit is set by the cluster data and disappears without them. For Dirac dark matter with a vector mediator, whose $s$-wave annihilation requires a coupling about five times smaller, no mass reproduces the data with a mediator heavy enough to satisfy the $N_{\rm eff}$ bound. Including galaxy groups, whose cross sections are inferred from lensing and stellar kinematics, tightens the $99.7\%$ CL limits from $50$ and $81$ GeV to $41$ and $69$ GeV. A systematic floor on the scatter of the inferred cross sections, in contrast, relaxes the $95\%$ CL limits to $57$ and $88$ GeV. The limits apply to any model in which a fermion freezes out by annihilation into the light mediator that also mediates its self-interaction.

</details>

### [A Renormalizable Link Between Dark Matter and the Quark-Antiquark Asymmetry](https://arxiv.org/abs/2612.21661)
*Mar C\'iscar-Monsalvatje, Alejandro Ibarra, J\'er\^ome Vandecasteele* · `hep-ph` · arXiv:2612.21661v1 · relevance 0.18

- **In one sentence**: A renormalizable extension of the Standard Model generates a dark-sector particle-antiparticle asymmetry via CP-violating decays of heavy Majorana fermions, transfers it to visible quarks through neutron-portal interactions, and yields a dark matter candidate stabilized by baryon number conservation.
- **In plain words**: The paper asks how the universe ended up with more matter than antimatter in its quarks, the building blocks of protons and neutrons, without breaking the rule that protons are stable. The authors propose adding a new complex scalar particle and a Dirac fermion, both hidden from ordinary forces. Heavy particles decaying unevenly create an imbalance in this hidden sector, which then passes into ordinary quarks through interactions with neutrons.
- **Why it matters**: It links three open questions, the matter-antimatter imbalance, the identity of dark matter, and proton stability, in one model. The abstract only describes the model and its collider signatures in general terms, so its value depends on details not given here, such as whether the predictions survive experimental limits.
- **Background needed**: - Matter-antimatter asymmetry: the universe contains far more matter than antimatter, and the cause is unknown.
- Sakharov conditions: three ingredients needed to generate such an imbalance, including baryon number violation (changing the count of quarks minus antiquarks). This model avoids that ingredient.
- Baryon number: a conserved count of quarks minus antiquarks; conservation keeps protons stable.
- CP violation: a difference between how matter and antimatter behave, needed for the imbalance.
- Majorana fermion: a particle that is its own antiparticle; heavy ones decaying out of equilibrium drive the asymmetry here.
- Renormalizable: a model whose structure stays consistent at high energies in the standard quantum field theory framework.
- Portal interaction: a coupling that links a hidden sector to ordinary particles.
- Colored scalar mediator: a hypothetical particle carrying color charge (felt by the strong force) that mediates the neutron portal; relevant for collider searches at particle accelerators. · level: research-level

<details><summary>Original abstract</summary>

We construct a renormalizable model in which the observed quark-antiquark asymmetry of the Universe is generated without the Sakharov's condition of baryon number violation. The model extends the Standard Model by a complex scalar and a Dirac fermion, both singlets under the Standard Model gauge group and carrying baryon number. A particle-antiparticle asymmetry is generated in the dark sector through the out-of-equilibrium, baryon conserving but CP-violating decays of heavy Majorana fermions. This asymmetry is subsequently transferred to the visible sector through neutron portal interactions. The model also predicts a dark matter candidate whose stability is ensured by the baryon number conservation, thereby establishing a connection between the quark-antiquark asymmetry, the existence of dark matter, and the stability of the proton. We further investigate the collider signatures of the model, focusing on the production of the colored scalar mediator responsible for the neutron portal interaction.

</details>

## Nuclear physics

### [Probing vorticity evolution in heavy-ion collisions with multi-strange hyperons](https://arxiv.org/abs/2612.22074)
*Dai-Neng Liu, Jan Steinheimer, Kai-Jia Sun et al.* · `nucl-th` · arXiv:2612.22074v1 · relevance 0.17

- **In one sentence**: A UrQMD-model study of Λ, Ξ⁻ and Ω⁻ hyperon polarization and effective temperature in Au+Au collisions at 7.7 GeV, proposing that the different freeze-out times of these particles can be used to infer the vorticity at successive stages of the collision.
- **In plain words**: When two heavy nuclei collide off-centre at high energy, the debris can swirl like a whirlpool, and the particles produced carry a tilt in their spin that lines up with this swirl. This paper uses a computer simulation (the UrQMD model) of gold-on-gold collisions to look at three kinds of strange particles that stop interacting at different times. It finds that the Omega particle is more strongly polarized than the Xi and Lambda, which the authors attribute mainly to it leaving the collision earlier, so it carries information about the swirl's earlier, stronger phase.
- **Why it matters**: Measuring how the swirl (vorticity) of the hot matter fades over time would help constrain the properties of the quark-gluon plasma that forms in these collisions. The approach of using particles with different freeze-out times as a sort of clock is an interesting idea, but the summary gives only a model-based result, so its reliability against real data is not established here.
- **Background needed**: - Heavy-ion collisions: nuclei smashed together at high energy to briefly create a very hot, dense state of matter (quark-gluon plasma).
- Vorticity: the local swirling or rotation of a fluid; here, the rotation of the collision fireball.
- Global polarization: the average alignment of particle spins with the system's angular momentum, used as a proxy for vorticity.
- Hyperons: heavier cousins of protons and neutrons containing strange quarks (Λ, Ξ⁻, Ω⁻); Ω⁻ has spin 3/2, the others are spin-1/2 or spin-0 in the usual sense used here.
- Freeze-out: the point where particles stop interacting and fly off to detectors.
- Effective temperature: a temperature-like measure of particle energy spread at freeze-out.
- UrQMD: a transport simulation model used to describe the evolving collision.
- The relation ω ≈ 2T𝒫 links vorticity ω, temperature T and polarization 𝒫. · level: research-level

<details><summary>Original abstract</summary>

The vorticity of non-central heavy-ion collisions decreases with time, making the global polarization of early-emission particles larger than that of later emitted ones. The freeze-out hierarchy of (multi-)strange hyperons therefore offers an opportunity to obtain time differential information on the evolution of the created vorticity. Using the UrQMD model to describe thermal-vorticity-induced polarization, we study the effective temperature, global polarization, and vorticity of $\Lambda$, $\Xi^-$, and $\Omega^-$ hyperons in Au+Au reactions at $\sqrt {s_{NN}}=7.7$ GeV. It is found that the global polarization of $\Omega^-$ hyperon is larger than that of $\Xi^-$ and $\Lambda$ hyperons, not only due to the higher spin of $\Omega$ hyperon ($S_\Omega = 3/2$) but more importantly due to its earlier decoupling time, carrying information from the earlier stages of the reaction. This emission hierarchy allows to infer the vorticity at different times of the evolution from the temperature and the (measured) global polarization via $\omega \approx 2 T\mathcal{P}$.

</details>

### [Large-scale configuration interaction for nuclear structure: A heat-bath selection algorithm](https://arxiv.org/abs/2612.21738)
*Alexander Tichai* · `nucl-th` · arXiv:2612.21738v1 · relevance 0.10

- **In one sentence**: The paper introduces an iterative heat-bath selection algorithm that picks the most important basis configurations for nuclear configuration interaction calculations, benchmarks it on small nuclei, and applies it to ground and excited states of 16O with chiral two- and three-nucleon forces.
- **In plain words**: Nuclear physicists model atomic nuclei by summing over huge numbers of possible arrangements of their protons and neutrons, and that list grows so fast it quickly becomes unmanageable. This paper proposes a way to keep only the arrangements that matter most, so the calculation stays small while the answer stays close to the full result. The authors test the method on small nuclei where exact answers are feasible, then use it for the oxygen-16 nucleus, including its ground and excited states.
- **Why it matters**: Making these calculations cheaper could let researchers study heavier nuclei with the same first-principles approach, which the text says is the stated goal. The text does not report how large the savings are or how the method compares with other techniques, so its wider impact is uncertain.
- **Background needed**: - Atomic nucleus: a dense core of protons and neutrons; its properties are studied in nuclear physics.
- Configuration interaction (CI): a method that expresses a many-particle state as a weighted sum of simpler basis states (called determinants or configurations) and finds the best weights.
- Configuration space growth: the number of basis states rises exponentially with system size, which is the main bottleneck.
- Heat-bath selection: an iterative truncation that keeps basis states with the largest couplings to the current approximate solution; here it is used to discard the rest.
- Chiral two- and three-nucleon interactions: forces between nucleons derived from an effective field theory of quantum chromodynamics, used as inputs.
- No-core calculation: treats all nucleons as active particles rather than a frozen core.
- 16O: doubly magic oxygen isotope with 8 protons and 8 neutrons, a standard test case. · level: research-level

<details><summary>Original abstract</summary>

Configuration interaction (CI) is a well-established many-body approach for exploring the rich phenomenology of atomic nuclei. However, its applicability is severely limited by the exponential growth of the configuration space. In this work, a novel iterative heat-bath selection algorithm is introduced that identifies the most relevant determinants in the many-body configuration space. By retaining only the most important configurations, our approach drastically reduces the dimensionality of the many-body Hilbert space while keeping the resulting errors in nuclear observables small and systematically controllable. We benchmark the method in small systems for which exact solutions are computationally feasible and perform large-scale calculations of ground and excited states of $^{16}$O using chiral two- and three-nucleon interactions. The presented framework opens up new possibilities for extending large-scale CI calculations to heavier nuclei in no-core applications.

</details>

## Quantum information and computing

### [ArcQML: A Rust-native Quantum Machine Learning Framework](https://arxiv.org/abs/2612.22530)
*Songtao Liu, Xiangzhen Zhou, Fanxu Meng et al.* · `quant-ph` · arXiv:2612.22530v1 · relevance 0.19

- **In one sentence**: ArcQML is a Rust-native framework for variational quantum algorithms that provides circuit construction, batched state-vector simulation, Pauli-string observables, and adjoint-based automatic differentiation, benchmarked against four existing quantum machine learning frameworks.
- **In plain words**: Quantum computers can be trained like neural networks: a circuit with adjustable settings is run, its output is scored, and those settings are tuned to improve the score. This paper presents ArcQML, a software toolkit written in the Rust programming language that handles this whole loop, from building the circuit to computing how each setting should change. The authors report that, on their chosen tests, it ran faster and used much less memory than four other popular toolkits.
- **Why it matters**: Speed and memory use largely decide whether quantum machine learning experiments are practical to run on classical computers, so a more efficient toolkit is useful to researchers. The benchmark figures come from the authors' own test configurations, so how well they carry over to other problems is not established by this text alone.
- **Background needed**: - Variational quantum algorithm: a quantum circuit with tunable angles whose settings are optimized by a classical computer to minimize a loss function.
- State vector simulation: running a quantum circuit on an ordinary computer by tracking the full list of complex amplitudes, which grows quickly with qubit count.
- Qubit: the quantum counterpart of a bit; the number of qubits sets how large the simulated state is.
- Pauli strings: standard labels for measurements built from the Pauli operators (X, Y, Z) on several qubits; a real linear combination of them describes an observable such as an energy.
- Automatic differentiation: a method that computes exact derivatives of a program's output with respect to its inputs, used here to get gradients for training.
- Adjoint differentiation: an efficient way to get gradients of a circuit's output with respect to all its angles at once.
- VQE (Variational Quantum Eigensolver): a method that estimates the lowest energy of a molecule using a tunable quantum circuit.
- Baselines: MindQuantum, PennyLane, TensorCircuit and TensorFlow Quantum, existing frameworks for the same kind of work. · level: intermediate

<details><summary>Original abstract</summary>

Variational Quantum Algorithms (VQAs) combine a quantum ansatz with classical optimization of a task-dependent loss function. To simplify their implementation, we present ArcQML, a quantum machine learning framework implemented natively in Rust. ArcQML provides core capabilities for quantum circuit construction, state vector simulation, observable expectation evaluation, automatic differentiation, and parameter optimization. ArcQML supports single-state and batched-state vector simulation and represents observables as real linear combinations of Pauli strings. During gradient-based optimization, expectation values are returned as differentiable tensors that can be directly composed with classical operations and loss functions. Reverse-mode automatic differentiation propagates the derivatives of loss function through the classical operations, while a customized adjoint backward rule computes the gradients of circuit parameters. ArcQML supports applications including Variational Quantum Eigensolver (VQE), Quantum Neural Network (QNN), quantum state analysis, unitary synthesis, etc. We benchmark ArcQML against four baseline quantum machine learning frameworks: MindQuantum, PennyLane, TensorCircuit, and TensorFlow Quantum. Across 27 shared VQE benchmark configurations covering six molecular systems with 4-14 qubits and 6-134 circuit layers, ArcQML achieves average speedups of up to 4.17x and uses as little as approximately 1/90 of the peak resident memory required by the selected baseline quantum frameworks. For ten-qubit QNN across 25 configurations with 1-40 circuit layers and 4-64 CPU workers, ArcQML achieves average training speedups of up to 51.89x. These results demonstrate ArcQML's high computational efficiency across the evaluated workloads. The source code is available at https://quantumquill.arclightquantum.com/en/modules/arcqml/index.html.

</details>

### [Fault-tolerant single-shot quantum error correction under general local circuit noise](https://arxiv.org/abs/2612.22323)
*Yuanchen Zhao, Zhengyi Han, Zi-Wen Liu* · `quant-ph` · arXiv:2612.22323v1 · relevance 0.18

- **In one sentence**: The paper proves fault-tolerance thresholds for single-shot quantum error correction under circuit-level general (non-Pauli, correlated) local channel noise, for qLDPC code families including quantum expander, quantum Tanner, and quantum locally testable codes, using local decoders with linear sequential and constant parallel runtime per cycle.
- **In plain words**: Quantum computers protect information by repeatedly checking for errors, and each check normally takes several rounds of measurement, which costs time. This paper studies "single-shot" error correction, where one round of noisy checks per cycle is enough. The authors show that, even when every gate and measurement in the checking circuit can be affected by arbitrary local noise (not just simple random flips), the errors can still be kept under control below a certain noise level for several classes of error-correcting codes.
- **Why it matters**: Fewer measurement rounds per cycle could lower the time and resource overhead of fault-tolerant quantum computing, which is a central practical bottleneck. The result is a rigorous mathematical guarantee under a more realistic noise model than earlier analyses, though its practical impact on real hardware depends on noise levels and decoder performance that the text does not evaluate.
- **Background needed**: - Quantum error correction: encoding information across many physical qubits so errors can be detected and fixed.
- Syndrome measurement: checking for errors indirectly by measuring parity-type checks; these measurements can themselves be faulty.
- Single-shot: correcting using only one round of noisy checks per cycle instead of repeated rounds.
- Threshold: a physical error rate below which increasing code size suppresses logical (encoded) errors exponentially.
- CPTP channel: the general mathematical description of any physical noise or operation on quantum systems, including non-random and coherent errors.
- qLDPC codes: quantum codes where each check involves few qubits and each qubit is in few checks, enabling low overhead.
- Expander, Tanner, and locally testable codes: specific mathematical families of qLDPC codes with good structural properties.
- Decoder: the classical algorithm that infers which error occurred from the check results. · level: research-level

<details><summary>Original abstract</summary>

Single-shot quantum error correction (QEC) enables reliable error suppression from a single round of noisy syndrome measurements per cycle, substantially reducing time overhead. Existing theoretical analyses of single-shot QEC have focused primarily on phenomenological stochastic noise models. Here we establish single-shot thresholds under circuit-level general channel noise, where every elementary operation in the syndrome extraction and correction circuit is subject to arbitrary local CPTP channel noise. This setting accounts for circuit-level fault propagation, correlated data and readout errors, and coherent or non-Pauli errors across gates and measurements. We prove that any qLDPC code family with linear confinement admits a positive sustainable threshold, independent of the number of correction cycles, below which the logical error is exponentially suppressed in the confinement scale and code distance. Beyond this general guarantee, we establish positive sustainable thresholds with exponential suppression in the code distance for quantum expander, quantum Tanner, and asymptotically good quantum locally testable codes, using efficient local decoders with linear sequential and constant parallel runtime per cycle. Our results rigorously demonstrate general fault tolerance of single-shot QEC, laying the foundation for low-overhead quantum computing on realistic hardware.

</details>

## Optics and atomic physics

### [A Next-Generation Bitter-Type Electromagnet for Cold Atom Experiments](https://arxiv.org/abs/2612.22859)
*Henry Ando, Leon Gold, Geyue Cai et al.* · `cond-mat.quant-gas` · arXiv:2612.22859v1 · relevance 0.19

- **In one sentence**: The paper reports the design, build, and electrical and thermal characterization of an upgraded Bitter-type electromagnet for continuous-duty high fields in cold atom experiments, building on an earlier design by Sabulsky et al.
- **In plain words**: Physics labs that cool atoms to near absolute zero often need strong magnetic fields held for long periods. This paper describes an improved version of a special electromagnet built for that job, made from stacked metal plates with water flowing through them to carry away heat. The authors report that the new coil has low electrical resistance (7.3 milliohms) and a stated thermal resistance of 6.7 °C per kilowatt, and that the redesign removes a hot spot at the electrical bus bars and makes the parts easier to make and maintain.
- **Why it matters**: Magnets like this set the field conditions in cold atom experiments, so a more reliable and easier-to-maintain design can matter to groups running these experiments. The text is a hardware design report, so its significance is mainly practical for labs that build or use such magnets; it does not describe new physics results.
- **Background needed**: - Cold atom experiments trap and cool atoms to temperatures close to absolute zero, using magnetic and laser fields.
- A Bitter-type electromagnet is a resistive magnet built from stacked conducting plates (rather than wire windings) with cooling water passing through holes in the plates, so it can run at high current for long periods.
- Electrical resistance (here in milliohms) sets how much power is lost as heat in the coil; a rising contact resistance at electrical joints is a common source of overheating.
- Thermal resistance (°C per kilowatt) indicates how much the coil's temperature rises for each kilowatt of heat it must shed to the cooling water.
- A bus bar is a thick conductor that carries current into the coil; a hot spot there is a local overheating risk. · level: intermediate

<details><summary>Original abstract</summary>

We present the design, construction, and characterization of an upgraded Bitter-type electromagnet optimized for generating large, continuous-duty magnetic fields in cold atom experiments. Building upon the design reported in Sabulsky et al. and our experience over the past decade, this iteration (1) improves water distribution to the coil, minimizing possible leaks, (2) reduces heating caused by rising electrical contact resistance, and (3) standardizes and simplifies components for 3D printing, laser cutting, and waterjet cutting. The new coil has a low electrical resistance of 7.3(2) mOhm and thermal resistance of 6.7 {\deg}C/kW. Overall, the design modifications presented here eliminate the bus-bar hot spot of the previous design and reduce operational risks, providing an easily maintainable magnetic field source for demanding ultracold atom experiments.

</details>

### [On-chip anti-interference photonic convolution processor for microscopy images](https://arxiv.org/abs/2612.20671)
*Kaiyuan Wang, Weijie Chang, Yewen Pu* · `physics.optics` · arXiv:2612.20671v1 · relevance 0.12

- **In one sentence**: An on-chip photonic convolution processor with a learnable photonic interference compensator that reweights degraded inputs before optical convolution, evaluated on the BloodMNIST microscopy dataset under sCMOS gain nonuniformity and uneven illumination.
- **In plain words**: Microscope images often come out distorted by the camera or the lighting, which makes automatic recognition less accurate. This paper describes a light-based chip that performs the image-filtering step of a neural network, with an added adjustable stage that corrects for these distortions before the filtering happens. On a blood-cell image dataset, the reported accuracy rose from about 70% to about 91% under camera nonuniformity and from about 65% to about 90% under uneven lighting.
- **Why it matters**: Doing image processing with light can be fast and energy-efficient, but only if the input images are reliable, so a way to compensate for real-world image degradation is relevant to practical optical computing for medical microscopy. The text reports results only on one dataset and does not describe hardware scale or deployment, so how far these gains generalize is unclear.
- **Background needed**: - Convolution: a standard image-filtering operation in neural networks that slides small pattern detectors across an image.
- Photonic computing: performing calculations with light on a chip instead of electronic circuits, which can be fast and low-power.
- sCMOS gain nonuniformity: uneven sensitivity across the pixels of a scientific camera, which distorts the recorded image.
- Uneven illumination: lighting that is brighter in some parts of the image than others.
- Learnable compensator: a component whose settings are tuned by training on data, here to counteract those distortions.
- BloodMNIST: a public benchmark dataset of blood-cell microscopy images used to test classification. · level: intermediate

<details><summary>Original abstract</summary>

Photonic computing offers high-speed, low power consumption convolution processing for microscopy images, addressing the computational demands of convolutional neural networks. However, in real-world scenarios, image quality degradation significantly affects the accuracy of feature extraction and object classification. In this work, an anti-interference photonic convolution processor using a learnable photonic interference compensator is proposed. The interference compensator reweights interference-affected input signals before photonic convolution to improve classification accuracy. The proposed photonic convolution processor is evaluated on the BloodMNIST microscopy-image dataset. With the learnable photonic interference compensator, classification accuracy improves from 69.75% to 91.26% under sCMOS gain nonuniformity and from 64.95% to 90.38% under uneven illumination.

</details>

## Fluids and plasma

### [Invalid comparisons and unrealizable controllers in the HydroGym platform for fluid dynamics](https://arxiv.org/abs/2612.20283)
*Sergey Litvinov, Daniel Bulgarini, Leander Krieg et al.* · `physics.flu-dyn` · arXiv:2612.20283v1 · relevance 0.13

- **In one sentence**: A critical reexamination of the HydroGym reinforcement-learning platform for fluid flow control, arguing that its headline zero-shot wing drag-reduction advantage over opposition control rests on mismatched flow conditions and that the results cannot be reproduced from the released material.
- **In plain words**: This is a critique of a software platform that uses machine learning to teach control strategies for fluid flows, such as reducing the drag on air moving over a surface. The authors examined the original paper and its public code and report that the claimed advantage over a simpler control method came from comparing cases run under different conditions. Under matched conditions, they say the learned controller reduces wing drag about as much as the simpler method, but uses much larger wall motions and makes abrupt, physically implausible jumps between consecutive actions.
- **Why it matters**: Drag reduction matters for energy use in transport, so claims about flow control carry practical weight, and a shared benchmark is only useful if its results can be checked. The text suggests this is a reproducibility and fair-comparison issue rather than a new finding about fluids; the broader significance depends on how the original authors respond, which the text does not show.
- **Background needed**: - Reinforcement learning (RL): a machine-learning method where a program learns a control policy by trying actions and receiving rewards.
- Flow control: deliberately changing a fluid flow (here via wall blowing and suction) to reduce drag.
- Skin friction and total drag: the resistance a surface feels from fluid rubbing against it, and the overall resistance including pressure effects.
- Opposition control: a simple, non-learned strategy that acts against the near-wall flow motion; used here as the baseline.
- Zero-shot transfer: applying a policy trained in one setting (a channel) to a different one (a wing) without further training.
- Reproducibility: whether others can rerun the code and data and get the same results.
- Turbulent wake: the disturbed, chaotic region of fluid trailing behind a body. · level: research-level

<details><summary>Original abstract</summary>

Lagemann et al. present HydroGym, a platform for reinforcement learning (RL) in fluid dynamics, as "a common, extensible foundation for reproducible research". The Article motivates the study by the prospect that advances in flow control "could dramatically improve energy efficiency globally, for example, reducing fuel consumption in the aviation industry by up to 15% through active drag reduction". The Article's central demonstration is a zero-shot transfer: a control policy of idealized wall blowing and suction is first trained in a turbulent channel to reduce skin friction and then deployed, without retraining, on a wing. The claimed reduction of the total drag is attributed to the mechanism of "reorganization of turbulent wakes". We examined the Article and the published code and challenge its key claims. We find that the reported advantage over opposition control (OC) is based on a comparison under different flow conditions. Under matched conditions, the RL policy reduces the total drag of the wing about as much as OC while using much larger wall velocities and abrupt, unphysical changes between most consecutive actions. The results of the Article are not reproducible from the released material, contradicting the claim of a common, trustworthy benchmark for the fluid-mechanics community.

</details>

### [The Parametric Decay Instability vs. Wave Damping In Alfv\'enic Turbulence](https://arxiv.org/abs/2612.20828)
*Gustav Larsson, Huirong Yan* · `astro-ph.HE` · arXiv:2612.20828v1 · relevance 0.13

- **In one sentence**: Numerical study of how injected Alfvén waves decay in magnetized (MHD) turbulence, separating the contributions of the parametric decay instability (PDI) and nonlinear turbulent damping, and how the background turbulence is reconfigured.
- **In plain words**: The paper looks at magnetic-field ripples called Alfvén waves that are sent into a turbulent, electrically conducting fluid, such as a plasma. The waves fade over time, and the authors ask how much of that fading comes from an instability that splits the wave into smaller waves versus from turbulence simply soaking up its energy. They report that both mechanisms matter when the turbulence is sub-Alfvénic (speeds below about 0.2 of the Alfvén speed), while the instability's share becomes negligible only at high Alfvénic Mach numbers.
- **Why it matters**: Wave decay in turbulent plasmas bears on how energy moves through space plasmas such as the solar wind and interstellar gas, so the question matters for those settings. The text does not establish specific astrophysical applications, so that connection is an inference rather than a reported result.
- **Background needed**: - Alfvén waves: transverse oscillations of magnetic field lines in a conducting fluid, travelling along the field.
- MHD (magnetohydrodynamics): fluid description of conducting fluids with magnetic fields.
- Turbulence: chaotic, multi-scale motion that moves energy between scales.
- Parametric decay instability (PDI): a wave grows by splitting into two other waves that share its energy.
- Alfvénic Mach number (M_A): ratio of the flow speed to the Alfvén wave speed; below 1 is sub-Alfvénic.
- Fast and slow modes: other magnetic wave types that can be generated when the background turbulence is reshaped.
- The abstract gives only the headline findings; the methods and quantitative details are not in the text provided. · level: research-level

<details><summary>Original abstract</summary>

We study the evolution of Alfv\'en waves in the presence of MHD turbulence, which is susceptible to both the parametric decay instability (PDI) and nonlinear damping. Our results demonstrate that both the PDI growth and nonlinear turbulence damping contribute to the decay of injected mother- wave in the case of sub-Alfv\'enic turbulence with $M_A < 0.2$, while the contribution from PDI becomes negligible only for sufficiently high Alfv\'enic Mach numbers. We also find that both the growth rate and duration of PDI decrease almost linearly with increasing turbulence intensity. Furthermore, we investigate the influence on the reconfiguration of the background turbulence. Our results disclose substantial generation of fast modes alongside generation of slow modes, particularly in the case of continuous wave injection through the interaction with background turbulence.

</details>

## Biological physics

### [Scalable Functional Design of 3D Engineered Tissues Using Minimal Supply Networks](https://arxiv.org/abs/2612.19064)
*Pramodt Srinivasula* · `q-bio.TO` · arXiv:2612.19064v1 · relevance 0.06

- **In one sentence**: The paper proposes a metabolism-based design method for simple, non-hierarchical Cartesian-grid vascular supply networks in centimeter-scale engineered tissues, using a nondimensional coupled oxygen-transport model and a near-constant oxygen demand-to-supply ratio across tissues.
- **In plain words**: Engineered tissues larger than a few millimeters need channels that deliver oxygen and nutrients to cells, and copying the full branching structure of natural blood vessels is hard to fabricate. This paper argues that what matters is how much oxygen the cells need compared with how much the channels can supply, and it builds a computer model of oxygen and nutrient transport through simple grid-like channel layouts. From this model the authors derive three design rules (for avoiding low-oxygen zones, distributing metabolically active cells, and keeping flow reliable if a channel fails) and propose three simple network designs.
- **Why it matters**: Simpler, easier-to-fabricate supply layouts could make larger lab-grown tissue models more practical for drug testing and biomedical work. The text does not report experimental validation of the designs, so their practical performance is untested based on this description alone.
- **Background needed**: - Engineered tissue: cells grown in a lab on a scaffold or chip, used as models for drug testing.
- Hypoxia: a shortage of oxygen reaching cells, which can damage or kill them when tissue is thick.
- Supply network: built-in channels that carry culture fluid to cells, analogous to blood vessels.
- Metabolic demand-supply ratio: how much oxygen cells consume compared with how much the channels deliver.
- Nondimensional framework: rewriting equations in unitless form so one model applies to many tissue types.
- Cartesian grid: a regular, square-lattice arrangement of channels.
- Advection and diffusion: transport of molecules by fluid flow and by random molecular spreading. · level: research-level

<details><summary>Original abstract</summary>

Fabricated vascular-like supply networks are essential for developing scalable engineered tissue models for biomedical and pharmaceutical applications. While, replicating multiscale hierarchical biological vasculature with advanced biofabrication techniques has been a recent trend in tissue model engineering, an efficient bioengineered design with simpler geometries for reliable, and easily fabricated larger tissue models is still lacking. This work identifies that the architecture of the in vivo vascular network, arising from complex developmental biological system, is fundamentally correlated to tissue-specific cellular metabolic requirements. This relationship is quantified through a nearly constant cellular metabolic oxygen demand--vascular supply ratio, observed across tissues spanning a wide range of metabolic demands. Building on this principle, a novel metabolism-centered bioreactor supply network design methodology is developed using a coupled metabolic species transport model. Species advection, diffusion, and nonlinear metabolic reactions within the supply network, channel walls, and surrounding cellular matrix are incorporated into a tissue independent nondimensional framework and solved to analyze transport behavior in a minimal Cartesian-grid vascular architecture. Three tissue-independent design laws are derived to govern hypoxia onset, metabolic cell population distribution, and flow redundancy for operational reliability. Based on these laws, three representative non-hierarchical network designs are derived to standardize the future fabrication methodologies, while achieving the in vivo-like demand --supply ratio in centimeter length scale tissue models. This work presents a framework to design scalable engineered tissue systems by emulating the metabolic support function of vascular networks, rather than replicating the geometric morphology of native vasculature.

</details>

### [Collective behavior of the ultrafast-swimming bacterium Thiovulum builds plumes, fronts, and hollow funnels](https://arxiv.org/abs/2612.19619)
*Yujia Qi, George A. Schaible, Trey Johnson et al.* · `cond-mat.soft` · arXiv:2612.19619v1 · relevance 0.04

- **In one sentence**: Experiments and models on Thiovulum, a fast-swimming gravitactic and aerotactic bacterium confined in a Hele-Shaw cell, show that three distinct pattern types (plumes, an oxygen front, and hollow funnels) arise from upward swimming, oxygen preference, and gravitaxis respectively.
- **In plain words**: Some bacteria are heavier than water and swim upward, so they pile up near the surface and then sink back in streams, a process called bioconvection. This paper studies a bacterium that also prefers low oxygen and uses up the oxygen it finds, and reports three kinds of patterns it forms in a thin chamber: sinking plumes, a thin band of cells near the surface, and hollow funnels that carry oxygen and cells downward. The authors tie each pattern to a specific part of the cells' behavior.
- **Why it matters**: The work separates which patterns need only physics (sinking plumes from upward swimming) and which need biology (the oxygen-seeking front and funnels), which is useful for understanding how microbes shape their own oxygen environment in ponds and sediments. The text does not address applications, so the wider significance beyond this system is uncertain.
- **Background needed**: - Bioconvection: cells denser than water swim upward, accumulate, become unstable, and sink back as plumes, similar to convection in a heated fluid.
- Gravitaxis: a tendency of swimming cells to orient and move with or against gravity.
- Aerotaxis/oxygen preference: cells move toward or away from oxygen; here the cells prefer low oxygen while consuming it, which creates a thin front.
- Hele-Shaw chamber: a very thin gap between two plates, so the flow and cell motion are effectively two-dimensional.
- Diffusive supply: oxygen reaching the cells by molecular diffusion from the surface.
- Anoxic: containing essentially no oxygen.
- Candidatus Thiovulum citatum: an uncultured, large, fast-swimming sulfur bacterium from marine environments. · level: research-level

<details><summary>Original abstract</summary>

Bioconvection arises when cells heavier than water swim upward and crowd into a layer that becomes unstable and falls back in plumes. For gravitactic microorganisms that swim against the direction of gravity, bioconvection is well studied. In contrast, little is known when the cells also seek a preferred oxygen level. Here, we study suspensions of the free-swimming bacterium \textit{Candidatus} Thiovulum citatum. These bacteria prefer low oxygen, while at the same time consuming it. They thus form a narrow layer, or front, near the water surface. How such a front becomes unstable, and which of its structures need biology rather than physics alone, remains unclear. We confine the system in a Hele-Shaw chamber, allowing us to image and model the quasi-2D dynamics. We find three structures, each resulting from a different element of the cells' behavior. Plumes require only upward swimming. A model that ignores oxygen predicts how their wavelength changes with cell density and chamber geometry, and laying the chamber flat removes them but leaves the front. The front comes from the oxygen preference and rests where consumption balances diffusive supply, nearer the surface in denser suspensions. Funnels need the oxygen preference and gravitaxis, which holds the front in water richer in oxygen than the cells prefer. When that water sinks in a plume, the cells swim laterally out of it to avoid the high oxygen concentration pulled down from the surface, leaving a hollow funnel that carries oxygen down its core and cells down its sheets into anoxic water.

</details>

## Climate, atmosphere and Earth

### [Sand-shale Lithofacies Characterization with Machine Learning Using Well-logs and Seismic Post-Stack Attributes: Application to an underground thermal energy system in Utrecht](https://arxiv.org/abs/2612.19362)
*Stefan Carpentier, Majd Aldomaini, Liviu Matenco et al.* · `physics.geo-ph` · arXiv:2612.19362v1 · relevance 0.11

- **In one sentence**: Two supervised machine-learning workflows (log2log and seis2log, the latter using XGBoost classifiers on inverted acoustic impedance, seismic envelope and interval velocity) predict lithology and grain size in the Oosterhout Formation aquifer at Utrecht Science Park to support high-temperature aquifer thermal energy storage feasibility.
- **In plain words**: This paper looks at how to map underground layers of sand and clay at a site in Utrecht, the Netherlands, where warm water could be stored in an aquifer for later heating. The authors trained computer models on existing well measurements and on seismic (sound-echo) data, then used them to predict rock types between and beyond the wells. Cross-validation accuracy was roughly 70-80%, and the predicted seismic cross-sections showed layering consistent with the regional geology.
- **Why it matters**: Choosing where to store heat underground depends on knowing where permeable sand and blocking clay lie, and wells are sparse in many places. The approach may help fill gaps between boreholes in shallow onshore subsurface studies, though the text reports a single site and does not show how well it transfers elsewhere.
- **Background needed**: - Aquifer: a water-bearing layer of porous rock such as sand; aquitard: a layer of clay that blocks water flow.
- HT-ATES: high-temperature aquifer thermal energy storage, injecting hot water into an aquifer and recovering it later.
- Lithology / grain size: the rock type and particle size, read from well logs and borehole descriptions.
- Well logs: depth-by-depth measurements (gamma-ray, resistivity, spontaneous potential) taken down a borehole.
- Seismic post-stack attributes: derived properties of reflected sound waves after processing; acoustic impedance relates to rock stiffness and density.
- Supervised machine learning: training a model on labelled examples, then predicting labels for new data; XGBoost is a tree-based method, and cross-validation tests accuracy on held-out data.
- Domain anchoring and class weighting: techniques to link borehole and seismic scales and to give rare classes more influence. · level: research-level

<details><summary>Original abstract</summary>

We developed and tested two supervised machine learning workflows at Utrecht Science Park in the central Netherlands to support the ACCEL-UTES feasibility assessment for high-temperature aquifer thermal energy storage (HT-ATES). The target was the third aquifer (WVP) in the Oosterhout Formation, which comprises a heterogeneous upper delta-plain compartment (WVP-A) and a sand-rich lower delta-front compartment (WVP-B). The log2log workflow predicts lithology from gamma-ray, spontaneous-potential, long-normal resistivity, and short-normal resistivity logs. It uses lithological descriptions as training labels and automatically selects a tree-based model or a neural network. The seis2log workflow uses inverted acoustic impedance, seismic envelope, and interval velocity from nine reprocessed 2D seismic lines, together with spatial information and lithological descriptions from 18 shallow boreholes, to train two XGBoost classifiers: one for lithology and one for grain size. Domain anchoring helps bridge the scale gap between borehole observations and seismic attributes, while class weighting helps detect clay aquitards and rare lithologies. Cross-validation accuracy was approximately 70-80% for both lithology and grain size. Comparisons with wells not used for training showed that the model captured major lithological boundaries. The predicted seismic cross-sections showed vertical zonation consistent with regional stratigraphy, distinguishing the heterogeneous WVP-A from the sand-rich WVP-B and showing lateral compartmentalization most clearly across the main faults. These results show that machine learning applied to post-stack seismic attributes can provide spatially continuous lithofacies predictions along seismic lines in the shallow onshore subsurface, even where borehole control is limited. It complements conventional borehole and seismic interpretation in assessing HT-ATES feasibility.

</details>

### [Mars-ENS: a lightweight ensemble model for probabilistic weather and dust forecasts on Mars](https://arxiv.org/abs/2612.20405)
*Minjong Cheon* · `cs.LG` · arXiv:2612.20405v1 · relevance 0.10

- **In one sentence**: Mars-ENS is a 20-million-parameter ensemble machine-learning emulator, trained on the OpenMARS reanalysis, that issues probabilistic 10-sol forecasts of Martian winds, temperature, surface pressure, CO2 ice and dust optical depth, and is evaluated against persistence, climatology and two other neural baselines.
- **In plain words**: Dust storms on Mars are the main weather hazard for spacecraft landing and surface operations, so forecasts matter. This paper presents a small machine-learning model that predicts Martian weather up to 10 days ahead, giving many possible outcomes rather than a single answer. The authors report that it beats simple baselines in most variable-and-lead-time combinations, and that it can reproduce the atmosphere's response to a dust storm once the dust is supplied, but forecasts the growth of a global storm only for storms present in its training years.
- **Why it matters**: Reliable short-range forecasts on Mars would support landing and surface planning, and the ensemble approach gives uncertainty estimates that a single deterministic emulator cannot. The authors' claims are limited to their own test years and to storms in training data, so the wider usefulness for operations is something the text does not establish.
- **Background needed**: - Reanalysis: a reconstructed history of the atmosphere built by combining a weather model with observations; OpenMARS is the Mars version used here.
- Emulator: a fast machine-learning model trained to imitate a slower physics-based simulation.
- Ensemble forecast: many runs from slightly different starting conditions, whose spread shows uncertainty.
- Persistence and climatology: simple baselines that assume tomorrow equals today, or equals the long-term average for that season.
- RMSE (root-mean-square error): typical size of forecast error; lower is better.
- Sol: one Martian day (about 24.6 Earth hours).
- Column dust optical depth: a measure of how much dust lies in the air above a spot; higher means dustier.
- ROC curve / AUC: a score for how well a forecast separates events (e.g., dust growth) from non-events; 0.5 is chance, 1 is perfect.
- Sparse autoencoder: a tool that finds a small set of interpretable internal signals inside a neural network. · level: research-level

<details><summary>Original abstract</summary>

Weather forecasts are needed for the entry, descent, landing and surface operations of Mars missions, and airborne dust is the leading hazard. However, machine-learning emulators trained on Mars reanalyses have so far been deterministic, and their dust forecasts have not been shown to improve on persistence. Here we develop Mars-ENS, a lightweight ensemble model with 20 million parameters, which is trained on the OpenMARS reanalysis to predict winds and temperature on 35 levels, surface pressure, surface temperature, CO2 ice and the column dust optical depth up to 10 sols ahead. In two Mars years that were not used during development (1,062 forecasts of 50 members), the ensemble mean of Mars-ENS has a lower root-mean-square error than persistence and climatology baselines in 95% of all combinations of variable and lead time; the surface pressure error is 3.1 Pa at 1 sol and 8.5 Pa at 10 sols. Against a spherical Fourier neural operator and a U-Net trained on the same data, the error is lower in 96% and 99.9% of the combinations. Its probabilistic forecasts of dust growth reach areas under the ROC curve of 0.74-0.85. Prescribed-dust and leave-one-storm-out experiments on global dust storms show that Mars-ENS reproduces the atmospheric response to the 2018 storm once the dust is given, with errors 18-33% lower in the free atmosphere, and that the growth of a global storm is forecast only for storms contained in the training years. A sparse autoencoder traces this forecast growth to ten of 2,048 internal features of the network, some of which are active only in the year of a training storm. Mars-ENS thus provides a probabilistic reference for weather prediction on Mars that can be trained in less than eight hours on one graphics processing unit (GPU).

</details>

## Cosmology

### [A unified framework for exotic injections on the cosmic microwave background I. A novel treatment for spectral distortions after reionization](https://arxiv.org/abs/2612.19242)
*Wenzer Qin, Vivian Poulin, Tracy R. Slatyer* · `astro-ph.CO` · arXiv:2612.19242v1 · relevance 0.22

- **In one sentence**: This paper extends the DarkHistory energy-injection code to compute post-reionization (1+z < 4) spectral distortions of the CMB from exotic energy injection, where cooling is slower than cosmic expansion, and validates it against DarkHistory up to 100 GeV injection energies.
- **In plain words**: This paper is about how the cosmic microwave background, the faint afterglow of the Big Bang, could be slightly reshaped by energy released from exotic sources, such as hypothetical dark matter particles, in the relatively recent universe. The authors build a new calculation that covers the period after the universe became fully ionized, when the gas was thinner and cooled more slowly. They check their new method against an earlier code in the range where both should apply.
- **Why it matters**: Small distortions in the CMB spectrum can in principle reveal energy releases from unknown physics, so accurate predictions matter for interpreting future measurements. The text does not show any observed signal or measured result, so its practical impact depends on later papers in the series and on future observations.
- **Background needed**: - The cosmic microwave background (CMB) is leftover radiation from the early universe; its spectrum (how intensity varies with frequency) should be a near-perfect blackbody.
- "Spectral distortions" are small deviations from that perfect shape, caused by energy being added to the radiation or gas at various times.
- "Exotic energy injection" means energy released by hypothetical processes beyond standard physics, such as decaying or annihilating dark matter.
- Reionization is when starlight ionized the hydrogen gas, roughly redshift z of 6 to 10; z < 3 here (1+z < 4) means the much more recent universe.
- Redshift (z) measures how far back in time we look; larger z means earlier times.
- Cooling timescale vs. expansion rate: if matter cools faster than the universe expands, it reaches equilibrium; at late times this assumption fails, which is why a new pipeline is needed.
- DarkHistory is an existing open computer code for modeling these energy-injection effects. · level: research-level

<details><summary>Original abstract</summary>

This article is the first in a series developing a unified framework for predicting the effects of exotic energy injection on cosmic microwave background (CMB) anisotropies and spectral distortions. We calculate the post-reionization ($1+z < 4$) spectral distortions of the cosmic microwave background (CMB) resulting from exotic energy injection. At these late times, when the universe is fully ionized and relatively less dense, only a few processes are relevant for the cooling of electrons and photons, and the cooling timescales can be comparable to or slower than the expansion rate of the universe. As such, some of the assumptions integral to previous exotic energy deposition codes begin to fail. We therefore furnish the DarkHistory code with a new pipeline that extends the spectral distortion and exotic heating calculation to present times. We validate this new pipeline against DarkHistory up to injection energies of 100 GeV in overlapping regimes of validity.

</details>

### [Sign-switching Dark Energy via Matter-Gravity Coupling](https://arxiv.org/abs/2612.18028)
*Hrishikesh Chakrabarty, Yen Chin Ong* · `gr-qc` · arXiv:2612.18028v1 · relevance 0.17

- **In one sentence**: The paper studies dark energy whose effective density changes sign over time, built within the Markov-Mukhanov framework with non-minimal matter-gravity coupling, and tests three phenomenological models against cosmological data relative to ΛCDM.
- **In plain words**: The paper asks whether the mysterious component driving the universe's accelerating expansion, dark energy, could have a density that flips from positive to negative over cosmic history. The authors build three simple models with a smooth change around a chosen energy scale, then fit them to observational data using Bayesian statistics. They compare how well these models do against the standard ΛCDM model and find that whether a sign switch appears can depend on how the same gravity equations are written.
- **Why it matters**: A sign change in dark energy would be a departure from the standard cosmological picture, so testing it against data is of interest. The text does not show that the models fit better than ΛCDM, and the result that the sign switch depends on the choice of equation decomposition raises an open question about what the sign switch means observationally.
- **Background needed**: - Dark energy: the unknown component thought to drive the accelerating expansion of the universe.
- ΛCDM: the standard "concordance" model, with a constant dark energy term (Λ) and cold dark matter.
- Equation of state: the ratio of pressure to energy density for a component; it summarizes how dark energy behaves over time.
- Modified gravity / general relativity (GR): Einstein's theory of gravity is the baseline; modified theories change its equations.
- Non-minimal matter-gravity coupling: matter and gravity exchange influence beyond the standard, uncoupled case.
- Markov-Mukhanov framework: a reconstruction approach from the literature that links effective dark-energy behaviour to the underlying gravity theory.
- Cosmographic parameters: quantities describing the expansion history (such as deceleration) without assuming a specific gravity theory.
- Bayesian parameter estimation: fitting model parameters to data and quantifying how well they are constrained. · level: research-level

<details><summary>Original abstract</summary>

We investigate continuous sign-switching dark energy in a theory with non-trivial matter-gravity coupling in the Markov-Mukhanov framework. We introduce two kinds of models: one with a sign change in the running cosmological term in the modified gravity theory, and one in the effective dark-energy density reconstructed in general relativity (GR). The construction in the Markov-Mukhanov framework is based on two assumptions: matter and gravity are non-minimally coupled, and a characteristic sign-switching scale exists at energy densities higher than the present-day matter density. Within this framework, we introduce three phenomenological models incorporating intermediate-scale corrections around the sign-switching scale. We investigate their cosmological properties, including the effective equation of state, the occurrence of possible singularities, the background expansion history, and the associated cosmographic parameters. We subsequently confront the models with cosmological observations through Bayesian parameter estimation, deriving constraints on the sign-switching scale and examining how well the sharpness of the transition can be constrained. Finally, we assess the observational viability of the proposed models by comparing their performance with that of a baseline $\Lambda$CDM model. We also show that even the occurrence of a sign switch in dark energy can depend on how the field equations of the same gravitational theory are decomposed, raising the question of what sign-switching dark energy means observationally.

</details>

## Galaxies

### [Are "Changing-look" Active Galactic Nuclei Special in the Coevolution of Supermassive Black Holes and their Hosts? III. Statistics of a Large Sample](https://arxiv.org/abs/2612.21884)
*S. Jin, J. Wang, Zhu-Heng Yao et al.* · `astro-ph.GA` · arXiv:2612.21884v1 · relevance 0.18

- **In one sentence**: Using a compiled sample of 153 local changing-look AGNs, this paper uses turn-off spectra with AGN continuum removal to show that CL-AGN host galaxies tend to have intermediate-age circumnuclear stellar populations (D_n(4000) about 1.4–1.8), and argues CL-AGNs may mark a feast-to-famine transition in black hole fueling.
- **In plain words**: Some active galaxies with central black holes change their appearance over years to decades, switching between bright and dim states. This paper gathers 153 such nearby objects from the published literature and studies the starlight from their central regions, after subtracting the glare of the black hole's emission. The authors report that these galaxies tend to have stars of intermediate age near the centre, which they link to a possible transitional phase in how the black hole is fed.
- **Why it matters**: Changing-look AGNs are poorly understood, and whether they differ from ordinary AGNs in their host galaxies bears on how black holes and their galaxies grow together. The claim is tied to a feast-versus-famine picture that the text presents as a likely interpretation, not a settled result; the sample is larger than earlier work but its selection effects are only partly addressed by the authors' own checks.
- **Background needed**: - Active galactic nucleus (AGN): a supermassive black hole at a galaxy's centre that is actively accreting gas and shining brightly.
- Changing-look AGN: an AGN whose spectrum shifts type (e.g., broad emission lines appear or vanish) within years to decades.
- Turn-off spectrum: the spectrum taken when the AGN has dimmed, so the host galaxy's starlight is more visible.
- Starlight decomposition: separating the galaxy's stellar light from the AGN's continuum glow.
- D_n(4000) (4000 Å break index): a spectral measure of stellar age; larger values indicate older stars, and values around 1.4–1.8 are usually read as intermediate ages.
- Feast/famine modes: a conceptual picture in which a black hole is either steadily fed with gas or starved of it.
- Coevolution: the idea that black holes and their host galaxies grow in linked ways. · level: research-level

<details><summary>Original abstract</summary>

The attractive ``changing-look'' (CL) phenomenon in active galactic nuclei (AGNs), characterized by spectral-type transitions within years to decades, is still poorly understood at present. It remains an open issue whether CL-AGNs are special in their host galaxies compared with non-CL-AGNs, mainly due to the limited sample size. To address this issue, we compiled a sample of 153 local CL-AGNs from the literature. For these objects, we used their turn-off spectra to measure starlight emission, after removing the underlying AGN's continuum by different methods. Based on this largest sample to date, and by reinforcing and confirming our previous results, subsequent spectral analysis reveals that the CL-AGNs tend to be associated with circumnuclear stellar populations with intermediate age, as suggested by a concentration of the widely used 4000\AA\ break Lick index of $D_n(4000) = 1.4$--$1.8$. After examining several potential selection effects on the CL-AGNs, the associated special stellar populations imply an evolutionary role of CL-AGNs, in which CL-AGNs are likely in a key transitional phase where the central supermassive black holes shift from a gas-rich, steadily accreting ``feast'' mode to a gas-depleted, unstable ``famine'' mode.

</details>

### [No Stream in Gaia DR4: Evidence that Ursa Major III/UNIONS 1 Is a Galaxy](https://arxiv.org/abs/2612.18714)
*Vedant Chandra, Neal Dalal* · `astro-ph.GA` · arXiv:2612.18714v1 · relevance 0.14

- **In one sentence**: A search of Gaia DR4 for a tidal stream around the ultra-faint Milky Way satellite Ursa Major III/UNIONS 1 finds no significant stellar excess, disfavoring the least-massive surviving star-cluster models and leaving a dwarf-galaxy interpretation open.
- **In plain words**: Astronomers are trying to decide whether a very faint, compact group of stars orbiting our Milky Way is a leftover star cluster or the smallest kind of galaxy, one dominated by dark matter. If it were a shredded cluster, it should trail a faint line of stripped stars, and the authors searched the new Gaia DR4 star catalogue for that trail and found none significant. That points toward the object being a galaxy, or else having arrived on its current orbit only recently.
- **Why it matters**: Whether this object is a star cluster or a dark-matter galaxy matters for how small galaxies form and for what dark matter can be. The paper's dwarf-galaxy reading would constrain dark-matter particle physics, but the text itself frames this as an inference from a non-detection, so it should be weighed as suggestive rather than settled.
- **Background needed**: - Ultra-faint satellites: very faint, sparse star systems orbiting the Milky Way; hard to tell star clusters from small galaxies.
- Dark matter: invisible mass inferred from gravity; galaxies of this kind are thought to be dominated by it.
- Tidal stream: a trail of stars pulled off a satellite by the Milky Way's gravity, as a cluster gets torn apart.
- N-body simulations: computer models of many gravitating bodies used to predict how clusters evolve and lose stars.
- Gaia DR4: a future data release from the European Gaia space telescope, which measures positions and motions of stars precisely.
- Gravitational potential: the model of the Milky Way's mass distribution that sets how objects orbit; the authors test several.
- Phase-space uncertainties: the measurement errors in an object's position and velocity, which the authors sampled over.
- 95% confidence: a standard statistical threshold for excluding a model. · level: research-level

<details><summary>Original abstract</summary>

Ursa Major III/UNIONS 1 (UMaIII/U1) is the most extreme ultra-faint satellite system known around the Milky Way. It remains uncertain whether this system is a star cluster or the nearest, tiniest dark-matter-dominated dwarf galaxy. N-body simulations predict that for a star cluster to survive over the $\gtrsim 10$ Gyr stellar age of the system, UMaIII/U1 is the stripped remnant of a much more massive cluster that lost most of its stars. These stripped stars should be detectable as a tidal stream around the remnant. We perform a search for this stream in Gaia DR4, sampling over the phase-space uncertainties of the system across several models of the Milky Way's gravitational potential. No significant excess of stars is found along any plausible stream track, excluding at $95\%$ confidence the least-massive surviving star cluster models by a factor of five in stream stellar mass. These results imply that either the system arrived on its present orbit within the past 3 Gyr - implausible given its inner-halo orbit - or that it is a dwarf galaxy tidally protected by dark matter. The dwarf galaxy nature of UMaIII/U1 would place some of the tightest constraints on the particle physics of dark matter, motivating more detailed spectroscopic observations of similar systems at the threshold of galaxy formation.

</details>

## Exoplanets and planetary science

### [From protoplanetary disks to the elemental diversity of planets I. The imprint of amorphous carbon release on disk compositional evolution](https://arxiv.org/abs/2612.22639)
*Remo Burn, Thomas Henning, Hubert Klahr et al.* · `astro-ph.EP` · arXiv:2612.22639v1 · relevance 0.13

- **In one sentence**: A model of how amorphous carbon grains are chemically destroyed by gas-grain reactions (chemisputtering) in protoplanetary disks, tested for its effects on disk carbon and C/O ratios and compared with Solar System and JWST constraints.
- **In plain words**: Young planet-forming disks of gas and dust around newborn stars seem to contain warm hydrocarbon gas, and the Solar System's chondrite meteorites are short on carbon. This paper asks whether a very stable form of solid carbon, amorphous carbon, could be released into gas during the disk's hot phase to explain both. The authors build a compositional model for planet-formation studies and find that without early inward gas inflow the release is confined to the innermost fraction of an astronomical unit and is brief. Adding inner-disk infall lets significant carbon be released and carried outward, reaching C/O ratios up to 1.5, but later stages tend to fall back to about 1, and very high C/O looks hard to reach around cooler M dwarf stars.
- **Why it matters**: It links a specific chemical process to two puzzles: missing carbon in meteorites and the carbon-rich gas JWST sees in disks. The text itself frames the results as hints and notes that several model assumptions would need to change before colder disks match observations, so the conclusions are provisional.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Amorphous carbon: a disordered, very stable solid form of carbon in dust grains.
- Chemisputtering: gas-grain chemical reactions that strip material off solid grains and release it into gas.
- Refractory: a material that resists vaporizing or breaking down at high temperature.
- C/O ratio: the ratio of carbon to oxygen atoms in gas or solids; it affects which planets' chemistry is likely.
- Chondrites: primitive meteorites that preserve the early Solar System's composition.
- Infall: material falling inward onto a disk from the surrounding cloud.
- JWST: the James Webb Space Telescope, used here to measure disk gas.
- M dwarf: a small, cool, common type of star. · level: research-level

<details><summary>Original abstract</summary>

About half of the ISM carbon budget is locked in a refractory phase that is not readily released from solids and may even leave refractory residue upon thermal processing, implying solid carbon at high temperatures in disks, inconsistent with Solar System data. JWST observations of protoplanetary disks reveal abundant, warm gas phase hydrocarbons. The release of refractory carbon might explain that. Here, we investigate release of highly refractory amorphous carbon via gas--grain chemical (chemisputtering) reactions while introducing a comprehensive compositional model for planet formation studies. Solids are treated with the two-population dust model; phase changes are solved explicitly and a physical limit to the maximum diffusive flux is imposed. Without early mass infall, chemisputtering is confined to the innermost fractions of an au, producing, at most, short initial bursts of released carbon that are not observable in evolved systems. The carbon destruction front lies inward of 1 au which would over-enrich the inner Solar System in carbon. With inner disk infall, significant carbon depletion is achieved and released hydrocarbons can diffuse outward, remaining in the gas phase for longer due to the irreversible nature of the process and aiding at obtaining C/O ratios up to 1.5. However, the latest stages are typically dominated by CO, bringing the C/O back to unity. The results hint at a hot inner disk as the melting pot for carbon release explaining at the same time the Solar System chondrites' carbon depletion. A very high C/O ratio in disk as hinted at by JWST observations is challenging to achieve, especially around colder M dwarfs. A base composition more favorable to thermal destruction, inclusion of additional destruction mechanisms, or a likely more mixed makeup, would also allow colder disks to match observational constraints. (abridged)

</details>

### [Ariel: the Star-Planet Connection](https://arxiv.org/abs/2612.19346)
*Nicolas B. Cowan (McGill University)* · `astro-ph.IM` · arXiv:2612.19346v1 · relevance 0.13

- **In one sentence**: A conference review of ESA's planned Ariel mission (launch 2031), outlining the science questions it aims to answer about exoplanet atmospheres and the stellar-astrophysics challenges and opportunities it raises.
- **In plain words**: This is a conference write-up on Ariel, a European Space Agency telescope planned to launch in 2031 to study the atmospheres of planets orbiting other stars. It works by watching planets pass in front of, and slip behind, their stars, and by measuring the light that gets filtered through or emitted from their air. The text outlines why the mission matters, what questions it hopes to answer, and how the host star's behavior can complicate the measurements.
- **Why it matters**: Ariel is meant to survey a large number of exoplanet atmospheres in one program, so its results could help compare planets as a population. The text stresses that stellar activity is a key complication, which links the work to stellar astrophysics; beyond this, the text does not give specific results, so the scale of its eventual impact is unclear.
- **Background needed**: - Exoplanets: planets orbiting stars other than the Sun.
- Transit: a planet crossing in front of its star, briefly dimming the starlight.
- Eclipse: a planet passing behind its star, so its own light can be measured by subtraction.
- Spectroscopy: splitting light into its colors to detect which gases are present.
- Transmission vs. emission spectroscopy: starlight passing through a planet's air versus heat or light coming from the planet itself.
- Photometry: measuring brightness, here in several color bands.
- Stellar activity: spots and flares on a star that can change its brightness and distort atmospheric measurements.
- Mission specs in the text: 1-meter primary mirror, wavelengths 0.5 to 7.8 microns. · level: intermediate

<details><summary>Original abstract</summary>

ESA's Ariel mission will launch in 2031 to perform a survey of exoplanet atmospheres via transit, eclipse and phase-resolved spectroscopy. With a 1-meter primary mirror and multi-band optical photometry and infrared spectroscopy spanning 0.5-7.8 micron, Ariel will perform transmission and emission spectroscopy of a large number of large exoplanets. This conference proceeding is based on an invited review talk about the Ariel mission. I outline the motivation for the mission, the sorts of scientific questions we hope to answer with Ariel, ongoing work to sharpen the science, and particular challenges and opportunities related to stellar astrophysics.

</details>

## High-energy astrophysics

### [Tidal Excitation of Gravity Modes in Binary Neutron Star Inspirals with High-Accuracy Numerical Relativity](https://arxiv.org/abs/2612.22738)
*Elias R. Most* · `gr-qc` · arXiv:2612.22738v1 · relevance 0.19

- **In one sentence**: The paper reports full numerical relativity simulations of a binary neutron star inspiral that resolve a tidal resonance exciting a core buoyancy (g-mode) oscillation, using a well-balanced canonical hydrodynamics scheme based on the Carter–Lichnerowicz equation, with the mode consistent with the core g1 mode and sixth-order convergence agreeing with linear theory.
- **In plain words**: Two neutron stars spiralling toward each other pull on each other with tides, and this can set the star's internal fluid sloshing in a slow wave pattern called a gravity mode. The authors simulated this process with the full equations of general relativity and report that their simulation shows such a resonance, with the amplitude matching a predicted core mode. Their numerical method was checked by confirming it converges at sixth order, in line with what simple linear theory predicts.
- **Why it matters**: Tidal resonances can transfer energy into a star's oscillations and so may affect the gravitational-wave signal that detectors record from such mergers. The text does not state any measured effect on observed signals, so the practical significance is unclear from this abstract alone.
- **Background needed**: - Neutron stars: extremely dense remnants of collapsed massive stars.
- Binary inspiral: two orbiting stars slowly losing energy through gravitational waves until they merge.
- Numerical relativity: computer simulation of Einstein's full theory of gravity, rather than approximations.
- Tidal resonance: when the orbit's tidal pull matches a star's natural oscillation frequency, which can amplify that oscillation.
- Gravity (g-) mode: a slow internal oscillation in which buoyancy, as in stratified fluids, acts as the restoring force.
- Convergence order: how quickly a simulation's error shrinks as the grid is refined; higher order means more accurate numerics.
- Well-balanced scheme: a numerical method designed to keep an equilibrium star steady so that small signals are not swamped by numerical noise. · level: research-level

<details><summary>Original abstract</summary>

We present the first simulations in full numerical relativity to resolve a tidal resonance of a core buoyancy ($g$) mode during binary neutron star inspiral. This is enabled by well-balanced canonical hydrodynamics based on the Carter--Lichnerowicz equation leading to thermodynamically consistent inspirals. The mode amplitude present in our simulation is consistent with the core $g_1$ mode and exhibits sixth-order convergence in good agreement with linear theory.

</details>

### [Frequency drift of fast radio bursts: radius-to-frequency mapping in curvature radiation and inverse Compton scattering](https://arxiv.org/abs/2612.21378)
*H. Tong* · `astro-ph.HE` · arXiv:2612.21378v1 · relevance 0.18

- **In one sentence**: A theoretical paper deriving the power-law index beta of fast radio burst frequency drift (nu-dot proportional to nu-to-the-beta) for curvature radiation and coherent inverse Compton scattering, under a fixed line of sight versus a single field line, with a seed-frequency decay term added.
- **In plain words**: Fast radio bursts are very brief, very bright radio flashes from distant neutron stars or similar objects, and their pitch often shifts over time. This paper treats that shift as a map from emission radius to frequency: as the emitting region moves outward, the frequency it produces changes in a predictable way. The authors work out how the drift rate scales with frequency for two emission mechanisms and two viewing geometries.
- **Why it matters**: The exponent beta is a simple number that observed drifts can be compared against, so it may help tell apart emission models. The text states the geometric result and the observed range (beta about 2 to 2.5), but it does not show independent data comparisons here, so the physical conclusions remain model-dependent.
- **Background needed**: - Fast radio bursts (FRBs): millisecond-long radio flashes of unknown origin, some from repeating sources.
- Frequency drift: the pitch of a burst changing over time; here its rate is compared with the frequency itself.
- Curvature radiation: light emitted by charged particles following curved magnetic field lines.
- Inverse Compton scattering: low-energy waves boosted to higher frequency by fast-moving electrons; "coherent" means the emitters act in step.
- Lorentz factor: a measure of how close a particle's speed is to light speed.
- Radius-to-frequency mapping: the idea that emission at different distances from the source comes out at different frequencies.
- Power-law index: an exponent describing how one quantity scales as a power of another. · level: research-level

<details><summary>Original abstract</summary>

Frequency drifts of fast radio bursts can be read as a radius-to-frequency mapping. For curvature radiation with a constant Lorentz factor the drift is purely geometric: $\nu\propto r^{-1}$ at a fixed line of sight and $\nu\propto r^{-1/2}$ along a field line, so that $\dot\nu\propto\nu^{\beta}$ with $\beta=2$ and 3. For coherent inverse Compton scattering the drift instead measures the radial profile of the Lorentz factor $\gamma\propto[1+(r/R_{\rm scale})^{s}]^{-1}$. We derive $\beta$ in closed form for two viewing geometries: a fixed line of sight is too shallow, whereas a single field line reproduces the observed $\beta\simeq2$--$2.5$ for $7/6\lesssim s\lesssim3/2$ and predicts a brief upward drift near the turning point. If the seed frequency decays as $\nu_0\propto[1+(t/t_{\rm scale})^{p}]^{-1}$, the exponent depends only on $2s+p$ (fixed line of sight) or $2s-1+p$ (along a field line), and a constant $\gamma$ with $p=1$ or 3 again gives $\beta=2$; the exponent alone then cannot separate a cooling bunch from a damping seed.

</details>

## Stars and the Sun

### [The formation of dense stellar clusters in the VESTRAL star-by-star cosmological simulations of early Universe galaxies](https://arxiv.org/abs/2612.19245)
*Dylan Nelson, Annalisa Pillepich, Matthew C. Smith et al.* · `astro-ph.GA` · arXiv:2612.19245v1 · relevance 0.18

- **In one sentence**: Using new star-by-star cosmological simulations (VESTRAL) of galaxies from the first billion years, the paper studies how dense star clusters form, their masses, sizes, gas expulsion, survival, and how cluster formation efficiency depends on galaxy properties and cluster age.
- **In plain words**: This paper uses computer simulations to ask how tightly packed groups of stars formed in the early universe, roughly 0.5 to 1.3 billion years after the Big Bang. The simulated galaxies track individual stars and their effects on surrounding gas, and they produce thousands of dense star clusters. The authors report that these clusters form quickly, often in high-pressure gas from mergers and compression, and that the fraction of gas turned into clusters depends on galaxy properties and cluster age.
- **Why it matters**: Recent JWST telescope observations can now resolve compact star-forming regions at these early times, so simulations that reach similar scales give a way to test and interpret them. The authors note that their softened gravity may keep clusters artificially long-lived, so the survival results should be read with that caveat in mind.
- **Background needed**: - Cosmic time: the universe was young (about 0.5 to 1.3 billion years old) for redshifts z of roughly 5.5 to 14.
- Star cluster: a gravitationally bound group of stars born together from one gas cloud.
- Half-mass radius: the radius containing half a cluster's stars; 1 parsec is about 3.26 light-years.
- Initial mass function (IMF): the distribution of stellar masses at birth, which sets how many massive stars form.
- Star-by-star simulation: each star is modeled individually rather than as an average population.
- Star cluster formation efficiency (CFE): the fraction of star formation that ends up in bound clusters.
- Softened gravity: a numerical smoothing of gravity at small scales, which affects how clusters evolve internally.
- JWST: the James Webb Space Telescope, which observes distant, early galaxies in infrared light. · level: research-level

<details><summary>Original abstract</summary>

We investigate the formation of dense star clusters in the first billion years of cosmic time using the new VESTRAL simulations: high-resolution, star-by-star cosmological hydrodynamical realizations of high-redshift galaxies. We link galaxy-scale gas assembly to parsec-scale, discrete, IMF-sampled star formation and feedback, and connect to recent JWST observations that can now resolve compact star-forming structures on the scales of parsecs to tens of parsecs at z > 6. Our simulated galaxies naturally form thousands of dense star clusters from 5.5 < z < 14. We focus on stellar clusters with masses from ~100 Msun to ~10^5 Msun, and half-mass radii ranging from 0.05 - 20 pc. Our star-by-star evolutionary models result in remnant populations of white dwarfs, neutron stars, and black holes up to ~80 Msun. Star cluster formation is highly stochastic in time, and preferentially occurs in extreme, high-pressure environments generated by mergers, inflows, turbulence, and rapid gas compression. Their formation is rapid, with mean age spreads of only ~100 kyr, accompanied by prompt and complete gas expulsion. Our star clusters tend to be long-lived and survive on > 100 Myr timescales, due in part to unresolved internal dynamical relaxation as a result of our softened gravity. Nonetheless, we demonstrate that the star cluster formation efficiency (CFE) is connected to (time-dependent) galactic properties including mass, with a possible non-monotonic dependence on star formation rate surface density. CFE also decreases with cluster age, in qualitative agreement with observations. Overall, by resolving the collapse of gas to ~0.1 pc scales, as well as the interactions of individual stars with their surrounding ISM, our simulations highlight the extraordinarily clustered and compact nature of high-redshift star formation.

</details>

### [Tertiary stars of dormant black hole binaries discovered by Gaia](https://arxiv.org/abs/2612.22684)
*Ataru Tanikawa, Takato Tokuno* · `astro-ph.SR` · arXiv:2612.22684v1 · relevance 0.16

- **In one sentence**: The paper searches for distant third stars gravitationally bound to Gaia dormant black hole binaries, reports one promising tertiary candidate around Gaia BH7, and compares the observed tertiary fraction with simulated binaries to test a star-cluster formation channel.
- **In plain words**: Astronomers have found 26 black holes that are quiet, not feeding on matter, and orbit a normal star in a pair, which are spotted through the star's wobble as measured by the Gaia satellite. This paper asks whether any of these pairs also have a third star orbiting them at a distance. It finds one promising third-star candidate around one of them (Gaia BH7), and says the share of such systems with a third star is somewhat lower than simulations predict.
- **Background needed**: - Gaia: a European space telescope that measures precise positions and motions of stars; "astrometry" means these position measurements.
- Dormant black hole: a black hole not actively pulling in gas, so it is detected only through its gravitational effect on a companion star.
- Binary system: two stars (here, a black hole and a star) orbiting each other.
- Tertiary: a third star bound to the pair, orbiting at a larger distance.
- Dynamical capture: a black hole joins a pair through close gravitational encounters, typical in dense star clusters.
- Simulated population: computer models of many such systems, used to predict what fraction should have a third star.
- Data release (DR5): a future public batch of Gaia measurements; longer observation spans make motion measurements more precise. · level: research-level

<details><summary>Original abstract</summary>

The Gaia mission and its follow-up observations have discovered $26$ dormant black holes (BHs) in binary systems, also known as ``Gaia BHs''. Gaia BHs may form via dynamical capture in star clusters and host bound tertiary stars. We search for tertiary companions gravitationally bound to Gaia BHs and find a promising tertiary candidate around Gaia BH7 with a Gaia source ID of 1107730515848486016. Although Gaia BH14 is less likely than Gaia BH7 to have a tertiary star, we retain it in our candidate list. We compare these candidates with tertiary companions in simulated Gaia BH-like binaries and find that their properties are broadly consistent, although the observed fraction of Gaia BHs with tertiary stars ($5$ -- $10$ \%) is slightly lower than that in our simulations ($10$ -- $20$ \%). This supports the formation of Gaia BHs within star clusters. This argument will become more robust with Gaia DR5 or astrometric observations from other facilities, as astrometric precision improves with a longer baseline.

</details>

## Chemical physics

### [A simple and interpretable parameterization route to more accurate density functionals](https://arxiv.org/abs/2612.20725)
*Giuseppe M. J. Barca, Albert Thie* · `physics.chem-ph` · arXiv:2612.20725v1 · relevance 0.20

- **In one sentence**: A density functional correction built from atom, atom-pair and atom-triple terms, fitted under exact constraints and applied self-consistently, reduces the GMTKN55 WTMAD-2 error of ωB97M-V from 3.239 to 2.389 kcal/mol.
- **In plain words**: Computer models that predict how atoms bond and how molecules behave rely on a formula called a density functional, and even the best versions make consistent mistakes in certain chemical situations. This paper adds a simple, interpretable correction to one of the most accurate existing formulas, built from terms tied to individual atoms and to small groups of nearby atoms. The authors report that this removes about a quarter of the error on a standard benchmark set of chemical reactions.
- **Why it matters**: Better and more transparent corrections to widely used chemistry models could make routine molecular calculations more reliable, which matters for drug and materials work. The text reports that the gain comes mainly from bond-like element-pair terms, while bond lengths, dipole moments and polarizabilities stay close to the parent functional, but it does not show how well the correction transfers beyond the benchmarks tested.
- **Background needed**: - Density functional theory (DFT): a standard quantum-mechanics method for estimating molecular energies using the electron density, the cloud of electrons around atoms.
- Hybrid functional: a DFT formula that mixes in some exact-exchange physics to improve accuracy.
- ωB97M-V: a specific, highly accurate hybrid-type functional; the paper's starting point.
- GMTKN55: a benchmark collection of about 55 test sets of chemical energies, summarized by a weighted error score (WTMAD-2, in kcal/mol; lower is better).
- Fitting and overfitting: the correction's coefficients are tuned to data; the paper tests whether gains hold when training and test molecules are kept separate.
- Self-consistent: the correction is included in the calculation's iterative solution, not just added afterward.
- Skala: a machine-learned functional used by the authors as a comparison point. · level: research-level

<details><summary>Original abstract</summary>

Density functional theory underpins much of computational chemistry, yet even the best hybrid functionals err systematically for recurring chemical environments. Here we show that a density functional correction expanded over atoms, atom pairs and atom triples, built on a partition of the electron density into overlapping atomic contributions, removes about a quarter of the error of one of the most accurate hybrid functionals. Linear in its element-specific coefficients, the functional correction is fitted under exact constraints and applied self-consistently. Applied to {\omega}B97M-V, the resulting {\lambda}B97M-V density functional lowers the GMTKN55 weighted mean absolute deviation (WTMAD-2) from 3.239 to 2.389 kcal/mol, to 2.393 kcal/mol when no training reaction reuses a polyatomic GMTKN55 molecule, and to 2.519 kcal/mol under the stricter fragment-level rule of the machine-learned functional Skala, which reaches 2.813 kcal/mol. The gain is carried mainly by element-pair terms that act as bond corrections, while bond lengths, dipole moments and polarizabilities stay close to those of the parent functional.

</details>

### [From electrofreezing to quantum destabilization of MB-pol water under electric fields](https://arxiv.org/abs/2612.21819)
*Richa Rashmi, Gaetano Denaro, Ethan F. Bull-Vulpe et al.* · `physics.chem-ph` · arXiv:2612.21819v1 · relevance 0.15

- **In one sentence**: A finite-field extension of the MB-pol water potential, run with classical and quantum-nuclear (path-integral and ring-polymer) molecular dynamics, maps how strong static electric fields order bulk water, arrest its hydrogen-bond network, and destabilize the simulation at field strengths near field-emitter ionization thresholds.
- **In plain words**: Water molecules are tiny electric dipoles, so a strong electric field lines them up, much like a compass needle. This paper uses computer simulations of water under increasingly strong fields to show how the molecules first align, then lock into ice-like arrangements, and finally become unstable. When nuclear quantum effects (the fuzziness of light atoms such as hydrogen) are included, the simulation loses stability at a lower field than when they are ignored.
- **Why it matters**: The authors connect the simulated instability to field strengths reported in field-emitter experiments, where strong fields are known to ionize matter, so the result bears on how water behaves under extreme fields. The link is only suggestive: the MB-pol model does not describe molecules breaking apart, and the authors frame the instability as a possible sign of an approach to a dissociative regime rather than a demonstrated one.
- **Background needed**: - Liquid water: molecules form a flexible network of hydrogen bonds, which are weak attractions between a hydrogen on one molecule and an oxygen on another.
- Electric field and dipole: a field pushes on the positive and negative ends of polar molecules, aligning them; here fields are around 0.3 to 0.5 volts per angstrom (a very strong field).
- Molecular dynamics (MD): simulating how atoms move over time using a force model; here the force model is MB-pol, a highly accurate description of water's interactions.
- Path-integral MD (PIMD) and ring-polymer MD (RPMD): approximate ways to include nuclear quantum effects, where light nuclei are treated as spread-out quantum objects rather than points.
- Ice-like order and six-membered rings: local arrangements of molecules resembling ordinary ice, a sign of partial crystallization.
- Structure factor: a measure of how regularly molecules are spaced, used to detect order.
- Ionization and dissociation: tearing electrons off, or splitting molecules apart; MB-pol does not model this. · level: research-level

<details><summary>Original abstract</summary>

The response of liquid water to intense electric fields couples molecular polarization, cooperative hydrogen-bond (HB) reorganization, and proton transfer. Here, we develop a finite-field implementation of MB-pol to investigate bulk water using classical molecular dynamics (MD) and path-integral molecular dynamics (PIMD), supplemented by ring-polymer molecular dynamics (RPMD) for approximate quantum dynamics. A static homogeneous field progressively aligns the molecular dipoles and enhances their magnitudes, promotes tetrahedral and six-membered-ring order, suppresses HB exchange and translational motion, and produces persistent orientational correlations. At 0.3 V/A, no sustained translational diffusion is resolved over the analyzed time interval, and orientational and HB correlations become long-lived. Analysis of the oxygen structure factor, local environments, crystalline-cluster connectivity, and HB-ring topology reveals extensive, connected ice-like local order in PIMD simulations at 0.4 V/A, consistent with partial crystallization, with nearly 90% of molecules in ice-like environments and \sim93% of HB rings being six-membered. This state differs from the amorphous ferroelectric glassy water (f-GW) state previously obtained from ab initio molecular dynamics simulations at 0.15 V/A, showing that field-induced arrest can lead to distinct microscopic structures. MB-pol simulations including quantum fluctuations lose stability between 0.4 and 0.5 V/A, compared with approximately 0.9 V/A with classical nuclei. Although MB-pol does not describe molecular dissociation, its PIMD trajectories lose stability at field strengths close to the ionization thresholds reported in field-emitter experiments. This proximity, together with the observed enhancement of proton-sharing fluctuations, suggests that the loss of stability may signal the approach to a dissociative regime.

</details>

## Materials science

### [AIMS-Matter: An AI Agent for First-Principles Calculations in Materials Science](https://arxiv.org/abs/2612.19557)
*Bin Shao, Xinyue Zhang, Huan Li et al.* · `cs.AI` · arXiv:2612.19557v1 · relevance 0.15

- **In one sentence**: AIMS-Matter is an LLM-driven agent that plans and runs first-principles (DFT-style) electronic-structure workflows by calling tools for structure building, input preparation, cluster job management, and result analysis, demonstrated on bulk silicon bands, H adsorption on Pt(111), and silicon phonons and lattice thermal conductivity.
- **In plain words**: Computer simulations that predict how materials behave at the atomic level take a lot of tedious setup, checking, and running on computing clusters. This paper describes an AI assistant that lets a researcher describe such a simulation in ordinary language; a language model then plans the steps and uses software tools to build the atomic model, prepare the input files, run the jobs, and analyze the output. The authors show it on three examples: the electronic band structure of silicon, hydrogen sticking to a platinum surface, and the vibrations and heat conduction of silicon.
- **Why it matters**: Routine simulation setup is slow and error-prone, so a tool that automates it while keeping results traceable to the underlying calculations could save researchers time. The text presents it as infrastructure for materials research; it does not report measured speed-ups or accuracy comparisons, so its practical value is not yet established from this text alone.
- **Background needed**: - First-principles calculation: predicting material properties directly from quantum mechanics, without fitted experimental parameters.
- Electronic band structure: how electron energy levels vary with direction in a crystal; it determines whether a material conducts electricity.
- Adsorption on a surface: a molecule such as hydrogen binding to a solid surface, here a platinum (111) crystal face; important in catalysis.
- Phonons: quantized lattice vibrations; they govern heat flow, and lattice thermal conductivity measures how well a solid conducts heat through them.
- Defects and lattice dynamics: imperfections in crystals and how atoms move; these are two of the three research domains the tool supports.
- Large language model (LLM) agent: an AI system that interprets requests and chooses which software tools to call, in sequence.
- Compute cluster: shared networked computers on which large simulation jobs are queued and run. · level: intermediate

<details><summary>Original abstract</summary>

We present AIMS-Matter, an AI agent that lets researchers use natural language to set up and run first-principles calculations. A large language model interprets user requests and plans workflows. AIMS-Matter then calls specialized tools to build atomic structures, prepare and check input files, manage cluster jobs, and analyze results. Researchers can use these tools individually or combine them in an end-to-end workflow. Currently, AIMS-Matter supports foundational electronic-structure calculations alongside three active research domains---catalysis, defects, and lattice dynamics. We illustrate these workflows with three examples: band-structure calculations for bulk silicon, hydrogen adsorption on Pt(111), and calculations of silicon phonons and lattice thermal conductivity. AIMS-Matter automates routine setup, execution, and analysis while allowing researchers to specify the physical model and trace reported results back to the underlying calculations. By connecting reusable tools for first-principles calculations, AIMS-Matter aims to serve as computational infrastructure for materials research.

</details>

### [Evaluation of first-principles Hubbard and Hund corrected DFT for defect formation energies in non-magnetic transition metal oxides](https://arxiv.org/abs/2612.22082)
*Daniel S. Lambert, David D. O'Regan* · `cond-mat.mtrl-sci` · arXiv:2612.22082v1 · relevance 0.14

- **In one sentence**: Evaluates whether DFT+U+J corrections with linear-response parameters, and three practical ways of handling environment-dependent U and J values, can give reliable point-defect formation energies, transition levels and concentrations in non-magnetic ZrO2, HfO2 and TiO2.
- **In plain words**: Computer simulations of materials often struggle to predict the tiny imperfections, called defects, that control how an oxide material behaves electrically. This paper tests a cheaper simulation correction, DFT+U+J, on three oxides: zirconia, hafnia and titania. The authors found that three practical ways of setting the correction's parameters gave reasonable results for zirconia and hafnia, while the simplest default approach gave physically implausible numbers.
- **Why it matters**: Hybrid functionals are accurate but expensive, so a cheaper method that works for defects could save substantial computing time. The text reports that the titania results still differ from the most reliable literature for shallow defect levels, so the method is not yet a general replacement.
- **Background needed**: - Density functional theory (DFT): a standard quantum-mechanical method for estimating material energies from first principles.
- Hubbard U and Hund J: extra correction terms that improve how DFT treats electrons in d or f orbitals; here they are computed by linear response rather than fitted to experiment.
- Band gap: the energy needed to make a material conduct electricity; accurate gaps matter for defect physics.
- Point defect: a single missing, extra or swapped atom in a crystal, e.g. an oxygen vacancy.
- Formation energy and transition level: the energy cost of creating a defect, and the energies at which it changes charge state; these set defect concentrations.
- Hybrid functional: a more accurate but computationally costly alternative to DFT+U+J.
- Shallow defect level: a defect state lying close to a band edge, where electrons are only weakly bound. · level: research-level

<details><summary>Original abstract</summary>

Recent advances have shown that first-principles DFT+U techniques, such as DFT+U+J with parameters from linear response, are capable of high bandgap accuracy in transition metal oxides at a fraction of the computational cost of hybrid functionals. Extending the use of these functionals to defect calculations could save computational resources, but there is limited knowledge on whether such techniques are capable of reliably modelling defect energies. Furthermore, the use of separate U and J values for the same atomic species in different chemical environments, within the same system, can introduce significant errors into formation energy calculations. In this work, for ZrO2, HfO2, and TiO2, we compare calculated defect properties for PBE, DFT+U+J, and prior results from the literature. For ZrO2 and HfO2, we identify three different practical methods that address the environment-dependent U and J value problem acceptably well, unlike the default na\"ive approach that yields unphysical defect formation energies. Our proposed techniques all yield formation energies, transition levels and defect concentration predictions that, while not identical to each other, are qualitatively in line with literature values. In TiO2, the formation energies are reasonably accurate, yet the localisation behaviour differs from that of the most reliable literature comparators, indicating a remaining difficulty for DFT+U+J with shallow defect levels.

</details>

## Soft matter and polymers

### [Quantification of elastic anisotropy for differentiating myoblasts based on nematic liquid crystal modeling](https://arxiv.org/abs/2612.21698)
*Tomoharu Takaki, Takaaki Nara, Hiroki Miyazako* · `physics.bio-ph` · arXiv:2612.21698v1 · relevance 0.15

- **In one sentence**: The paper quantifies how the elastic anisotropy (direction-dependent stiffness toward splay versus bend deformation) of differentiating myoblasts changes, by fitting cell alignment data around a topological defect to a nematic liquid crystal model.
- **In plain words**: Muscle precursor cells (myoblasts) line up in patterns that resemble the molecules in liquid crystals, the material in LCD screens. The authors looked at how these cells align around a point where the pattern swirls, before and after they begin to mature into muscle cells. By fitting a mathematical model to the measured alignment, they estimated that the cells' preference for bending over splaying decreases as differentiation proceeds.
- **Why it matters**: Cell alignment in tissues is often explained with models borrowed from liquid crystals, and those models usually assume fixed material properties. This work suggests the properties may shift during differentiation, and that the shift is consistent with growing actin filaments, though the text itself only offers this as a suggestion.
- **Background needed**: - Nematic liquid crystal: a state where rod-like units align along a common direction, as in LCD displays.
- Topological defect: a point or line where the alignment pattern cannot be smoothly continued, such as a swirl or vortex in the pattern.
- Splay and bend: two ways an aligned pattern can be distorted; splay fans lines apart, bend curves them.
- Elastic anisotropy: the difference in stiffness between these distortions; a ratio of their costs.
- Myoblast differentiation: the process by which muscle precursor cells mature and elongate.
- Actin filaments: long protein fibers in the cell skeleton that help set cell shape and can grow longer. · level: research-level

<details><summary>Original abstract</summary>

In the field of active nematics, significant attention has recently been focused on modeling myoblast alignment as nematic liquid crystals, where the nematic alignment is determined by elastic anisotropy based on splay and bend deformations. Although existing studies assumed constant elastic anisotropy, the elastic anisotropy of myoblasts may vary as they elongate during differentiation, similar to the case of the polymerization of actin filaments. Here, we quantify the elastic anisotropy of myoblasts during differentiation by fitting experimental data on cell alignment around a topological defect to a theoretical model. We observed a difference in cell alignment around a topological defect before and after differentiation. Furthermore, our results reveal a statistically significant decrease in elastic anisotropy, indicating that cell populations change toward favoring bend deformation as differentiation progresses. Our findings suggest that the decrease in elastic anisotropy during myoblast differentiation is consistent with an actin filament system, considering the elongation of cytoskeletal filaments.

</details>

### [Twist Redistribution and Mechanical Work Driven by Traveling Growth in a Pre-Twisted Self-Oscillating Gel](https://arxiv.org/abs/2612.22590)
*Shunsuke Kobayashi, Go Taguma, Yuhei Yamada et al.* · `cond-mat.soft` · arXiv:2612.22590v1 · relevance 0.12

- **In one sentence**: A continuum model with one-way coupling between a Belousov–Zhabotinsky reaction–diffusion system and growth mechanics shows how a traveling chemical wave redistributes twist in a pre-twisted self-oscillating gel, and how the resulting torque–rotation cycle can yield net mechanical work.
- **In plain words**: This paper studies a soft gel strip that is twisted in advance and driven by a chemical wave that travels along it, making parts of the gel swell and shrink in turn. Using computer simulations and a simplified mathematical model, the authors reproduce the twist pattern seen in experiments and find that swelling can sometimes make a region twist less rather than more. They also report that the twisting motion traces a repeating torque-versus-rotation loop, which in principle lets the gel do net mechanical work each cycle.
- **Why it matters**: The work addresses how local swelling in a soft material can be turned into directional, repeated motion, which is relevant to designing soft actuators. The text supports the modeling and design claims, but it does not show a working device, so practical impact remains unclear from this text alone.
- **Background needed**: - Self-oscillating gel: a polymer gel that swells and shrinks periodically on its own when a chemical reaction runs through it.
- Belousov–Zhabotinsky (BZ) reaction: a chemical reaction whose products form traveling waves, like rings or fronts moving through a liquid.
- Reaction–diffusion: a model of how chemicals react and spread through space, producing such waves.
- Pre-twist: the gel is already twisted before the wave starts, so swelling changes how much it twists.
- Torsional rigidity: how strongly a rod resists being twisted.
- Torque and rotation: the twisting force applied and the angle the gel turns through.
- Finite element simulation: a numerical method that splits a shape into small pieces to compute how it deforms.
- One-way coupling: the chemistry affects the mechanics, but the mechanics do not feed back into the chemistry.
- Net mechanical work over a cycle: a closed loop in torque–rotation space means energy is output each repetition. · level: research-level

<details><summary>Original abstract</summary>

Belousov--Zhabotinsky (BZ) gels are self-oscillating materials in which chemical waves drive the propagation of swollen regions. Pre-twisting allows this traveling swelling to generate local oscillatory rotation, but how twist is redistributed and whether the motion can produce net mechanical work remain unclear. Here, we address these questions using a minimal continuum model of a pre-twisted BZ gel. Finite element simulations with one-way coupling between a reaction--diffusion model and growth mechanics qualitatively reproduce the experimentally observed twist redistribution as a chemical wave travels along the gel. It also shows that swelling-induced softening can reverse the local twist response. A reduced analytical model yields a criterion for this reversal based on the competing effects of swelling-induced expansion and softening on torsional rigidity: swollen regions gain twist when softening dominates and lose twist when expansion dominates. Under the prescribed loading, torque depends primarily on local swelling, whereas rotation depends on the spatial distribution of swelling. These distinct responses produce a torque--rotation loop, enabling net mechanical work extraction over each cycle. These findings suggest that pre-strain, structural design, and boundary conditions can convert local isotropic material responses into directional motion and mechanical work, providing additional design freedom for soft actuators alongside the choice of responsive materials.

</details>

## AI for chemistry and materials

### [An LLM Agentic Workflow for Building Martini 3 Coarse-Grained Models of Small and Drug-Like Molecules](https://arxiv.org/abs/2612.19282)
*Hao Jiang* · `physics.chem-ph` · arXiv:2612.19282v1 · relevance 0.30

- **In one sentence**: An LLM-agent workflow, bounded by a deterministic harness, that chooses Martini 3 coarse-grained bead mappings and bead types and fits bonded parameters for small and drug-like molecules (up to about 40 heavy atoms).
- **In plain words**: Simulating large molecular systems is faster when each molecule is simplified into a few large "beads" instead of every atom, but deciding how to group atoms and what kind of bead each group should be has usually needed an experienced chemist. This paper builds a set of AI language-model agents that make those choices, working from examples in published models, with a fixed computer routine that supplies the evidence and fits the remaining numbers. The authors report that the workflow produces usable models for molecules up to about 40 heavy atoms.
- **Why it matters**: Automating a step that normally takes expert judgment could make it practical to build simulation models for many drug-like molecules at low cost, about one to three cents per molecule according to the text. The reported consistency across different LLMs and repeated runs suggests the choices are fairly stable, though the text gives no direct test against expert-built models beyond that.
- **Background needed**: - Molecular dynamics: computer simulation of how atoms move over time, often using force fields (rules for how atoms attract and repel).
- Coarse-graining: representing groups of atoms as single "beads" to simulate larger systems or longer times.
- Martini 3: a widely used coarse-graining force field with published guidelines and bead types.
- Mapping and bead typing: deciding which atoms form each bead and which interaction category each bead belongs to.
- Bonded parameters: the numbers describing bonds, angles and twists between beads, fitted here to all-atom reference simulations.
- LLM agent: a language model that takes actions in a loop, here constrained by a deterministic harness that the code controls. · level: research-level
- Matched keywords: molecule, molecular, force field

<details><summary>Original abstract</summary>

Parameterization of a coarse-grained molecular model, for example with the Martini 3 force field, requires two chemistry decisions: grouping atoms into beads and assigning each bead an interaction type. Both tasks often rely on the judgment of an experienced computational chemist. Here, an agentic workflow is developed in which large language model (LLM) agents make these chemistry decisions, as a chemist would: they choose among candidate mappings proposed from published Martini 3 models and assign bead types from the evidence of those models following the Martini 3 guidelines. A deterministic harness is designed to supply mapping and typing evidence to the LLM agents and to fit the bonded parameters to reference structures from all-atom simulation trajectories. The workflow is tested on small and drug-like molecules, and the agents, bounded by the harness, are found to reliably produce topologies for molecules with up to 40 heavy atoms. Different LLMs, and repeated runs of the same LLM, yield the same mapping for nearly all molecules tested and the same bead type for about 93\% of the beads. At a cost of about one to three cents per molecule, the workflow offers a practical route to build Martini 3 models for small and drug-like molecules.

</details>

### [CatalytOne: A Graph-Language Multimodal Model for Catalytic Materials](https://arxiv.org/abs/2612.20583)
*Yanjie Li, Jian Xu, Shiming Xiang et al.* · `cs.LG` · arXiv:2612.20583v1 · relevance 0.26

- **In one sentence**: CatalytOne is a graph-and-text multimodal large language model that both predicts properties of catalytic materials and generates crystal structure files (CIFs) for target properties, using a shared representation and a two-stage training scheme (supervised fine-tuning, then GRPO with a multi-objective reward).
- **In plain words**: Researchers are trying to design new materials that speed up chemical reactions, called catalysts. Today, one AI model often proposes a candidate atomic structure while a separate model judges how well it would work, and the two can disagree. This paper describes a single model, CatalytOne, that does both jobs: it predicts a material's properties and also writes out a structure aimed at a desired property.
- **Why it matters**: Using one model for both directions could make the design-and-check loop more consistent, which matters for finding catalysts faster. The text reports "strong performance" on both tasks but gives no specific figures in the abstract, so how much better it is than existing methods is not yet clear.
- **Background needed**: - Catalyst: a material that speeds up a chemical reaction without being used up.
- Property prediction: estimating a material's properties from its structure.
- Inverse design: going the other way, starting from a desired property and generating a structure that might have it.
- CIF (Crystallographic Information File): a standard text file describing a crystal's atoms and their positions.
- Graph-text multimodal model: a language model that also reads structures represented as graphs (atoms as nodes, bonds as links).
- Distribution shift: when a model is applied to data unlike what it was trained on, so its judgments become less reliable.
- GRPO (Group Relative Policy Optimization): a reinforcement-learning method that tunes a model by comparing groups of its own outputs against a reward score.
- Multi-objective reward: a scoring rule combining several goals, here including physical plausibility of generated structures. · level: research-level
- Matched keywords: materials discovery

<details><summary>Original abstract</summary>

Property prediction and inverse design are two core tasks in data-driven materials discovery, yet existing methods typically model them separately. In mainstream closed-loop inverse design systems, structure generation and property evaluation are often performed by two independent models. Differences in their representation spaces and data distributions may lead to mismatched domains of applicability, introducing distribution shifts and evaluation biases that reduce the reliability and stability of the generation-evaluation process. In this work, we propose CatalytOne, a graph-text multimodal large language model that unifies catalytic material property prediction and CIF-level inverse generation within a shared representation space. CatalytOne adopts a two-stage training strategy. In the first stage, multimodal supervised fine-tuning jointly learns property prediction and inverse design, capturing the bidirectional relationship between catalytic configurations and target properties within a shared representation space. In the second stage, Group Relative Policy Optimization (GRPO) is introduced together with a multi-objective reward function that accounts for factors such as the physical plausibility of generated CIFs, thereby improving structural quality. Experimental results demonstrate that CatalytOne achieves strong performance on both property prediction and inverse design tasks.

</details>

## Biochemistry

### [Targeting the methionine cycle to inhibit Hepatitis B virus replication](https://www.biorxiv.org/content/10.64898/2026.12.14.773633v1)
*Shi, X.; Pilley, S. E.; Esparza, E. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.14.773633 v1 · relevance 0.10

- **In one sentence**: In HBV-replicating HepG2-derived UP7-4 cells, the MAT2A inhibitor AG-270 and methionine restriction both reduced HBV DNA, preC/pgRNA and HBeAg, with metabolomic shifts in purine and glycerophospholipid pathways.
- **In plain words**: Chronic hepatitis B is a long-lasting liver infection affecting roughly 254 million people, and current drugs suppress the virus but rarely cure it. This study asks whether the virus depends on the host cell's methionine metabolism, a chemical pathway that makes a key molecule called SAM. In cultured liver cells, blocking the enzyme that makes SAM, or limiting methionine, reduced the virus's genetic material and viral proteins.
- **Why it matters**: It suggests a host-directed approach rather than a drug aimed at the virus itself, and the authors note MAT2A inhibitors are already in clinical testing for other conditions. Whether this holds in patients or animals is not shown in the text, which describes only cell-culture work.
- **Background needed**: - Hepatitis B virus (HBV) infects liver cells and can persist for life; current nucleos(t)ide analogs control replication but seldom clear infection.
- Viruses often hijack host metabolism to get building blocks such as nucleotides, amino acids and lipids.
- Methionine is an amino acid; the enzyme MAT2A converts it into SAM (S-adenosylmethionine), a molecule used in many methylation and biosynthesis reactions.
- HBx is a viral protein that raises MAT2A expression.
- Metabolomics measures many small molecules in cells to see which pathways change.
- Purine nucleotides (e.g., from hypoxanthine and inosine) are building blocks of DNA and RNA; phosphatidylcholine is a major membrane lipid.
- Cell-culture results do not by themselves show effects in people. · level: intermediate

<details><summary>Original abstract</summary>

Chronic Hepatitis B virus infection affects approximately 254 million individuals worldwide. Current treatments using nucleos(t)ide analogs are efficient in inhibiting viral replication, however these treatments are not effective against most cases of chronic infection. An alternative approach could be to target metabolism, as viruses rewire host metabolism to obtain nucleotides, amino acids and lipids required for replication. One potential metabolic target is the methionine cycle. The hepatitis B virus X protein (HBx) induces expression of MAT2A , the enzyme that converts methionine to SAM, suggesting that HBV upregulates methionine metabolism during infection, but it is not known whether this represents a targetable vulnerability. To directly test this, we used two approaches: 1. Inhibiting the conversion of methionine to SAM using the small-molecule MAT2A inhibitor AG-270; and 2. Methionine restriction. In UP7-4 cells (HBV replicating derivative from HepG2), AG-270 reduced the labeled SAM levels in a dose-dependent manner while maintaining methionine levels, suggesting on-target inhibition. Metabolomic profiling showed changes beyond SAM: hypoxanthine and inosine levels were reduced the most, whereas glycerophospholipid metabolism was the only pathway increased at both doses, with accumulation of CDP-choline and phosphoethanolamine. AG-270 reduced intracellular HBV DNA, preC/pgRNA, and HBeAg at concentrations that did not impair cell proliferation, and methionine restriction phenocopied these effects. Our findings reveal methionine metabolism as a requirement for HBV replication and suggest that MAT2A inhibition limits two resources the virus depends on, purine nucleotides and phosphatidylcholine synthesis. Because MAT2A inhibitors are already in clinical testing, targeting host methionine metabolism represents a potential therapeutic strategy against HBV.

</details>

### [Structural basis of a two-enzyme handoff during completion of target-primed reverse transcription](https://www.biorxiv.org/content/10.64898/2026.12.11.773296v1)
*Goswami, H. N.; Shneider, D. W.; Thawani, A.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.11.773296 v1 · relevance 0.06

- **In one sentence**: Cryo-EM and biochemical reconstitution of the R2 non-LTR retrotransposon show how a second copy of the same enzyme is recruited to cleave the opposite DNA strand and then switch into a polymerase state to complete target-primed reverse transcription.
- **In plain words**: This paper looks at how a mobile genetic element, a piece of DNA that copies itself into new places in a genome, finishes inserting its new copy. The starting step makes an RNA-based intermediate, and the authors find that a first enzyme holds onto it while a second enzyme is brought in from the other side of the target DNA. That second enzyme first cuts the other DNA strand and then reshapes itself so it can copy DNA.
- **Why it matters**: It addresses a problem the authors describe as long-standing in retrotransposon biology, namely how the insertion is completed while the partly inserted product is kept intact. The text reports that one enzyme is reused in two different roles, which may matter for understanding how compact molecular machines expand their functions; the wider relevance beyond R2 is not established in the text.
- **Background needed**: - Retrotransposons: mobile DNA elements that copy themselves via an RNA intermediate and insert the copy elsewhere in a genome.
- Non-LTR retrotransposons (such as R2): a class that inserts directly at a target site using a single multifunctional enzyme.
- TPRT (target-primed reverse transcription): the process in which the insertion site's DNA primes conversion of RNA into DNA.
- Reverse transcriptase: an enzyme that builds DNA from an RNA template; the polymerase activity referred to in the text.
- Nuclease: an enzyme that cuts DNA strands; the second enzyme supplies this cutting site.
- Cryo-EM: a method that freezes molecules and images them with electrons to reveal their 3D structure.
- Biochemical reconstitution: rebuilding a process from purified parts in a test tube to test which components are required. · level: research-level

<details><summary>Original abstract</summary>

Genome insertion by non-LTR retrotransposons requires conversion of an RNA-templated first-strand intermediate into a completed double-stranded DNA insertion while preserving the partially integrated product, but how this transition is achieved has remained unresolved. Here, using the R2 retrotransposon, we capture the structural pathway that completes TPRT and reveal an asymmetric two-enzyme handoff. Cryo-EM structures show that the initiating R2 enzyme remains anchored to the first-strand cDNA, while remodeling of the bound 3' UTR RNA exposes a surface that recruits a second R2 enzyme to the opposite side of the target DNA. The recruited enzyme first provides the nuclease active site for opposite-strand cleavage, with inter-enzyme geometry specifying the cleavage position. Following cleavage, the recruited enzyme undergoes a large-scale reorganization that repositions its reverse-transcriptase domain for complementary-strand synthesis. Biochemical reconstitution further shows that R2 retrotransposon itself provides the polymerase activity and that processing of the post-cleavage intermediate licenses entry into the synthesis state. Together, these findings resolve a long-standing problem in retrotransposon biology by defining the structural mechanism of TPRT completion. They further reveal how a compact molecular machine expands its catalytic repertoire by repurposing a second copy of the same multifunctional enzyme across distinct nuclease and polymerase states.

</details>

## Pharmacology and drug discovery

### [MedChemBench: Evaluating complex multimodal reasoning in medicinal chemistry](https://www.biorxiv.org/content/10.64898/2026.12.10.773103v1)
*Li, J.; Ho, A.; Shringarpure, S. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.10.773103 v1 · relevance 0.08

- **In one sentence**: MedChemBench is a retrospective multimodal benchmark of 99 medicinal chemistry problems, drawn from recent papers and patents, that tests whether AI models can reason over molecular structures, assay data, plots and protein-ligand views to make drug development decisions.
- **In plain words**: This paper introduces a test set of 99 drug-design problems built from real published cases. Each problem gives an AI model a story about a disease target, starting compounds with their chemical drawings, and then follow-up experiments such as new structures, result tables, graphs and 3D binding images, before asking what should be done next. The authors report that the best model scored 83.83% on average, while scores at one fixed setting across eleven models ranged from 35.02% to 83.33%.
- **Why it matters**: Drug discovery is often slow, and the authors argue that the decision-making step is a real bottleneck, so a benchmark that tests this kind of reasoning could be useful for judging how far AI can help. The text does not show how well these scores predict real-world usefulness, and the best-scoring model is named in a way that the text does not explain further, so the claims should be read as the authors' own assessment.
- **Background needed**: - Medicinal chemistry: designing and improving molecules so they work as safe, effective drugs.
- Molecular structure and stereochemistry: the 3D arrangement of atoms in a molecule, which can change how it behaves.
- Assay: a lab test measuring how a compound acts, for example its potency.
- Protein-ligand view: a picture of how a small drug molecule (ligand) sits inside its protein target.
- Multimodal: the task mixes text, chemical drawings, tables, plots and images.
- Benchmark: a fixed set of tasks used to compare AI systems.
- Rubric-based grading: scoring against a checklist of expected points, as opposed to a single right answer.
- Retrospective: built from past published cases rather than new experiments.
- Effort setting (e.g., "max" or "xhigh"): a configuration controlling how much computation a model spends on a question. · level: research-level

<details><summary>Original abstract</summary>

Medicinal chemistry involves the design, synthesis, and optimization of chemical compounds to create safe and effective therapeutics, and serves as a cornerstone of modern drug development. It is naturally an interdisciplinary field, involving the synthesis of the biological, chemical, computational, translational, and medical sciences. While artificial intelligence systems have recently begun to accelerate certain components of medicinal chemistry, it remains a primary bottleneck in the modern drug discovery process. Here we introduce MedChemBench (MCB), a retrospective multimodal benchmark comprising 99 medicinal chemistry problems based on cases reported in recent papers and patents. MCB evaluates how models combine molecular and experimental evidence to reason through decisions encountered in medicinal chemistry programs. Generally, each task presents the model with a scientific narrative describing the biological background and context of a drug development task, a description of initial candidate compounds alongside molecular structures, followed by a description of follow-up experiments and their results (e.g., alternative molecular structures, tables of assay results, plots, protein-ligand views), and a task to be completed. MCB tasks evaluate models' abilities to reconstruct and assemble complex molecular structures, reason about stereochemistry and molecular conformation, integrate multimodal evidence, perform mechanistic inference and quantitative prediction, and make decisions under multiple competing constraints. MCB utilizes a combination of deterministic grading and rubric-based grading to evaluate precise molecular graph reconstruction, numerical prediction, as well as scientific reasoning. The highest mean score was 83.83%, achieved by GPT-6 Astra at max effort. At xhigh effort, a setting evaluated for all eleven models, scores ranged from 35.02% to 83.33%. MCB therefore measures an emerging and promising capability of frontier models to assist in the drug development process.

</details>

### [Modeling cefepime pharmacokinetics across species of various sizes](https://www.biorxiv.org/content/10.64898/2026.12.11.773469v1)
*Pais, G.; Christensen, C.; Morales, R. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.11.773469 v1 · relevance 0.07

- **In one sentence**: Fits separate cefepime compartmental PK models in rats, pediatric and adult patients, and horses, then regresses log clearance on log body weight to estimate an empirical allometric exponent of 0.65 (R2 0.90).
- **In plain words**: This paper looks at how fast the body clears cefepime, an antibiotic, and how that rate changes with body size across rats, children, adults, and horses. The researchers used drug-level data from their earlier studies in rats and humans, plus horse data from published work, and estimated how clearance scales with weight. They found the scaling exponent was 0.65, which sits closer to the commonly used two-thirds rule than to the three-quarters rule.
- **Why it matters**: Being able to predict drug levels across species of very different sizes helps move dosing from animal studies to people and animals, including sites in the body that are hard to sample. The text does not say how far these results generalize beyond these four groups, so it is best read as supporting evidence for a scaling choice rather than a settled rule.
- **Background needed**: - Pharmacokinetics (PK): the study of how a drug is absorbed, distributed, and cleared by the body over time.
- Clearance (CL): the volume of blood effectively emptied of drug per hour; higher means the drug leaves faster.
- Compartmental model: a simplified mathematical picture of the body as linked pools between which drug moves.
- Post-hoc estimates: individual parameter values fitted to each subject's measured drug levels after the study.
- Allometric scaling: the idea that many biological rates change with body size following a power law, such as weight raised to a fractional exponent.
- Exponent of 2/3 vs 3/4: two conventional values for that power; the paper's estimate falls nearer 2/3.
- Log-transformation and linear regression: converting values to logarithms turns a power law into a straight line, whose slope gives the exponent.
- R2 (coefficient of determination): a 0 to 1 measure of how well the line fits the data.
- Cephalosporin: a class of beta-lactam antibiotics; Gram-negative refers to a type of bacteria with a particular cell wall structure. · level: research-level

<details><summary>Original abstract</summary>

BACKGROUND: Cefepime is a fourth generation cephalosporin widely used to treat serious Gram-negative infections in humans and animals. Understanding interspecies pharmacokinetic (PK) relationships is essential for translational bridging, dose extrapolation, and predicting drug exposure at difficult-to-access physiological sites. This study aimed to empirically determine the allometric exponent governing cefepime clearance across rats, pediatric and adult patients, and horses. METHODS: Previously published cefepime PK data generated by our group in rats and humans and horse data from the literature were analyzed. Structurally identical compartmental models without allometric scaling were fitted separately for each species to estimate individual post-hoc clearance (CL) values. Additional analyses evaluated clearance normalized to the weighted mean body weight of the species, and to 70 kg. Individual clearances and body weights were log- transformed, and linear regression was used to estimate the allometric exponent. Model fit was assessed using the coefficient of determination (R2). RESULTS: Mean individual post hoc cefepime clearance rates were 0.29, 3.1, 8.58, and 35.7 L/h in rats, pediatric patients, adults, and horses, respectively. Corresponding weight-normalized clearances were 0.94, 0.28, 0.10, and 0.07 L/h/kg in non-allometrically scaled analyses. Allometrically scaled clearance values were similar to those obtained without scaling. The empirically derived clearance exponent was 0.65 (R2=0.90), closer to the conventional two-thirds power relationship (0.66) than the three-quarters relationship (0.75). CONCLUSION: These findings empirically support the use of an allometric exponent for scaling cefepime clearance across species.

</details>

## Computational and systems biology

### [Reconciling AI and X-ray with FoldXPro, repair it first](https://www.biorxiv.org/content/10.64898/2026.12.09.771872v1)
*de la Nuez, A.; van der Kant, R.; Rousseau, F. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.09.771872 v1 · relevance 0.16

- **In one sentence**: The paper reports that AlphaFold-3 and Boltz-2 protein models are too uniform in local bond geometry compared with ≤1 Å X-ray structures, and introduces FoldXPro, a FoldX update that repairs backbone and side-chain geometry to improve mutation stability (ΔΔG) predictions for both experimental and AI-generated structures.
- **In plain words**: AI tools can now predict the 3D shape of proteins, the chains of molecules that do most of the work in cells. This paper finds that these predicted shapes look slightly too smooth: their small local bond lengths and angles vary less than in very high-resolution X-ray measurements of real proteins. The authors built a repair tool, FoldXPro, that adds back some of that natural wiggle, and it improved estimates of how mutations change protein stability.
- **Why it matters**: Predicted protein structures are increasingly used to design and engineer proteins, so small geometric errors can affect the energy estimates built on them. The reported gain, where repaired AI models approach the accuracy of experimental structures on the same benchmark, suggests a practical fix, though the text does not show how broadly it transfers beyond its benchmark of 2,427 mutations in 122 proteins.
- **Background needed**: - Protein structure prediction: AI models (such as AlphaFold-3 and Boltz-2) that predict 3D protein shapes from sequence.
- X-ray crystallography: an experimental method that determines atomic positions; 1 Å (angstrom) resolution is about one ten-millionth of a millimetre, fine enough to see individual atoms.
- Bond lengths and angles: local geometric measurements of how atoms are spaced and arranged; real structures show natural variation here.
- ΔΔG (delta delta G): the change in folding stability caused by a mutation; used in protein engineering.
- FoldX: an existing software suite for estimating protein energies and repairing structures.
- Backbone and side chains: the main chain of a protein and the groups hanging off it. · level: research-level

<details><summary>Original abstract</summary>

Artificial intelligence has revolutionized protein structure prediction, generating models with accuracy approaching that of experimentally determined structures. Here, we show that these models are, paradoxically, too perfect when compared with X-ray structures determined at atomic resolution ([&le;]1 [A]). AlphaFold-3 and Boltz-2 models accurately reproduce average backbone geometries but exhibit substantially reduced variability in bond lengths and angles, a feature not captured by confidence scores or global accuracy measures. To overcome this limitation, we developed FoldXPro, a new version of the FoldX suite that incorporates local backbone movements using fragments derived from X-ray protein structures, with the regions to be repaired detected by a sequence-context-dependent torsional energy term (TorX). By combining backbone relaxation with side-chain optimization, FoldXPro partially restores the geometric variability observed in experimental structures, increasing their structural realism. It also improves predictions of mutation-induced stability changes ({Delta}{Delta}G) for both experimental and AI-generated structures, in a manually curated benchmark of 2,427 mutations in 122 proteins with X-ray structures and reliable experimental {Delta}{Delta}G values. Importantly, repairing AI-generated structures reduced prediction errors approaching the accuracy achieved using experimental structures. Our results demonstrate that structural repair with experimentally derived backbone flexibility improves the suitability of both experimental and AI-generated structures for energetic calculations and protein engineering, narrowing the gap between AI predictions and X-ray data. The algorithm is publicly available for academics under the name of FoldXPro at https://crg.eu.

</details>

### [Inferring spatially varying intercellular and intracellular signaling via hierarchical graph neural networks](https://www.biorxiv.org/content/10.64898/2026.12.11.773346v1)
*Li, Y.; Yu, Z.; Zhang, X. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.11.773346 v1 · relevance 0.15

- **In one sentence**: HEISN is a hierarchical graph neural network that jointly infers cell-cell communication and gene regulatory networks at single-cell or spot resolution from spatial transcriptomics data, with the two layers co-updated during training.
- **In plain words**: Cells in a tissue talk to each other through chemical signals, and each cell also runs its own internal gene switches, and both vary across location. This paper presents a computer method, HEISN, that tries to estimate both of these layers together from maps of gene activity in tissue. The authors report that it outperforms existing methods on simulated data and show example applications to oral squamous cell carcinoma and Alzheimer's disease.
- **Why it matters**: Most existing tools analyze either between-cell signaling or within-cell gene regulation, often at coarse resolution, so linking the two in space could help explain where disease-related gene responses come from. The text supports the simulated-data comparison and the two disease applications, but says little about how well the disease findings hold up or how they were validated.
- **Background needed**: - Spatial transcriptomics: measures which genes are active at different locations in a tissue slice, either per cell or per small spot.
- Cell-cell communication (CCC): signaling where one cell releases a ligand molecule that binds a receptor on a neighboring cell.
- Gene regulatory network (GRN): a map of which genes or regulatory factors switch other genes on or off inside a cell.
- Graph neural network: a machine learning model that works on networks of connected nodes (here cells or genes) and passes information along the links.
- Hierarchical: the model has two linked levels, an outer one for signals between cells and an inner one for regulation within cells. · level: research-level

<details><summary>Original abstract</summary>

Cellular behavior in tissue microenvironments arises from tightly coupled extracellular signaling and intracellular gene regulation that vary across space. Jointly considering these spatially varying processes is essential for capturing the signaling-regulatory mechanisms, whereas existing methods treat them in isolation or at coarse resolution, obscuring the origins of transcriptional responses and limiting the characterization of microenvironment-driven heterogeneity. Here, we introduce HEISN (Hierarchical Extracellular-Intracellular Signaling Network), enabling jointly inferring single-cell or spot-level cell-cell communication (CCC) and gene regulatory networks (GRNs) from spatial transcriptomics data. HEISN integrates intracellular regulatory graphs with intercellular ligand-receptor signaling graphs, enabling these two levels of signaling and regulation to dynamically interact and co-update during model training. On simulated data, HEISN outperforms existing methods in accuracy and robustness. Applications to oral squamous cell carcinoma and Alzheimer's disease reveal spatially organized cellular activity patterns and disease-associated changes, highlighting heterogeneous signaling and regulatory programs across disease contexts.

</details>

## Neuroscience

### [Uncued rewards prevent cortical plasticity during learning through local serotonin signaling](https://www.biorxiv.org/content/10.64898/2026.12.11.773326v1)
*Ray, A.; Li, Q.; Christian, J. A. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.11.773326 v1 · relevance 0.12

- **In one sentence**: In mice learning a whisker-based sensory association task, adding uncued water rewards blocked thalamocortical synaptic strengthening in primary sensory cortex, and local serotonin depletion restored it.
- **In plain words**: The study asks how the brain decides whether a sensory cue actually causes a reward, and how that decision changes the wiring of the sensory cortex. Mice learned to link a whisker touch with water; when extra water arrived at random times, the learning and the strengthening of the input connections in the cortex disappeared. Reducing serotonin in that cortical region brought the strengthening back, which suggests serotonin helps stop the brain from crediting unreliable cues.
- **Why it matters**: It links a concrete circuit change (strengthening of thalamic inputs onto cortical dendrites) to a broader idea about causal inference and how serotonin signals uncertainty. The text does not show how far the finding generalizes beyond this task and mouse model, so its wider significance remains to be tested.
- **Background needed**: - Thalamus: a brain hub that relays sensory signals (here from the whiskers) to the cortex.
- Primary sensory cortex (S1BF): the cortical region processing whisker input.
- Layer 1 dendrites of layer 2/3 pyramidal neurons: the branches where incoming input synapses are located; "synaptic plasticity" means these connections get stronger or weaker with experience.
- Anticipatory licking: mice lick before the reward arrives, a measure of learned expectation.
- Causal inference: working out whether one event actually produces another.
- Serotonin: a brain chemical messenger; here it is depleted by destroying local serotonin fibers.
- Uncued reward: reward delivered without any preceding signal. · level: research-level

<details><summary>Original abstract</summary>

Causal inference is an important function of intelligent systems, implemented by cortical circuitry in the mammalian brain. We investigated how stimulus-reward contingencies modulate input- and target-specific synaptic plasticity in mice learning a whisker-dependent sensory association task (Sensory Association Training; SAT), a form of causal inference learning. When the sensory stimulus perfectly predicted water reward during SAT, thalamocortical inputs onto the layer 1 (L1) dendrites of L2/3 pyramidal neurons in primary sensory cortex strengthened and mice developed strong anticipatory licking to the predictive stimulus. Addition of uncued rewards during training (all-reward SAT; AR-SAT) abolished learning and prevented thalamocortical plasticity. Uncued rewards create uncertainty about causal interactions, and uncertainty has been linked to increased serotonin. Accordingly, local depletion of serotonin fibers in S1BF was sufficient to restore training-related thalamocortical plasticity during AR-SAT. Thus, during conditions where sensory cues are unreliable predictors of reward outcome, serotonin signaling prevents cortical circuit plasticity. These data indicate that serotonin signaling during uncued rewards may be critical in suppressing causal attribution to unreliable sensory cues.

</details>

### [Sleep spindles organise transient high-entropy cortical states that support human memory consolidation.](https://www.biorxiv.org/content/10.64898/2026.12.10.773146v1)
*Chatburn, A.; Caldwell, H. B.; Lushington, K. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.10.773146 v1 · relevance 0.07

- **In one sentence**: In 26 adults napping for 120 minutes between associative memory tests, sleep spindles were linked to shifts in aperiodic (non-rhythmic) cortical activity, with post-spindle excitability tracking Shannon entropy, memory outcomes and evoked potentials.
- **In plain words**: This study asks whether the background, non-rhythmic part of brain activity during sleep helps explain how memories are strengthened. Twenty-six participants learned word-pair associations, took a nap, and were tested again, while their brain signals were recorded. The authors report that brief bursts of sleep spindles (short waves of brain activity) were followed by a rise in what they interpret as neuronal excitability, and that this rise tracked with measures of signal complexity and with memory performance.
- **Why it matters**: Most sleep-and-memory work has focused on rhythmic oscillations, and the authors also note replicability problems in that area, so a new measure that predicts memory outcomes is of interest. The text does not show how well these findings would replicate, and the link between "excitability" and the measured signal is an interpretation rather than something directly tested here.
- **Background needed**: - Sleep spindles: brief bursts of rhythmic brain activity during light (NREM stage 2) sleep, thought to help memory consolidation.
- NREM sleep: non-REM sleep, the deeper phases of sleep without rapid eye movements.
- Aperiodic activity: the irregular, non-repeating background component of brain signals, often summarised by a slope; it is distinct from rhythmic oscillations.
- Shannon entropy: a measure of how unpredictable or varied a signal is.
- Evoked potentials: small electrical responses recorded from the scalp after a stimulus, used to index processes such as attention and recollection.
- Associative memory task: learning that two items go together, tested by recognition. · level: research-level

<details><summary>Original abstract</summary>

While it is established that NREM oscillatory activity supports memory consolidation, the role of aperiodic activity in sleep-based memory consolidation is unclear. Relatedly, recent works have highlighted issues with the replicability of findings linking oscillatory features of NREM sleep with episodic memory. Here, we link sleep spindle-locked aperiodic activity with Shannon entropy, memory outcomes and task-evoked potentials. Twenty-six participants (23F; median age = 21) completed an associative memory task, with immediate and delayed recognition tests either side of a 120-minute afternoon nap. Sleep spindles were detected from NREM stage 2 sleep. Aperiodic activity was sampled before, during and after detected spindles. We revealed that sleep spindles modulate aperiodic activity, whereby there is an increase in neuronal excitability post spindle events. This increase in excitability was strongly associated with increases in Shannon Entropy and was predictive of both behavioural memory outcomes and evoked potentials related to attention, schema-conformance and episodic recollection. Collectively, these results highlight the importance of considering aperiodic activity in understanding the effects of sleep on human memory consolidation.

</details>

## Genetics and genomics

### [Regulatory INDEL Prioritization in SNV-Dominated Immune-Associated GWAS Loci](https://www.biorxiv.org/content/10.64898/2026.12.12.773111v1)
*Chugh, V.; Huang, D.; Ovcharenko, I.* · `genomics` · bioRxiv doi:10.64898/2026.12.12.773111 v1 · relevance 0.12

- **In one sentence**: A computational study that jointly scores single-nucleotide variants and short insertions/deletions at immune-associated GWAS loci using shift-aware TREDNetV2 enhancer models, validated against a massively parallel reporter assay in K562 cells.
- **In plain words**: Genetic studies often flag regions of DNA linked to immune disease, but most analyses only look at single-letter changes (SNVs) and skip small insertions and deletions (INDELs) that travel with them. This paper scores both types of change with deep-learning models that predict effects on gene switches (enhancers), then checks those predictions against lab measurements. The authors report that INDELs were sometimes the top-ranked candidate in a block of linked variants where every nearby single-letter change scored lower.
- **Why it matters**: Picking which of many linked variants actually changes gene regulation is a central bottleneck after genome-wide association studies, so including INDELs could point follow-up experiments at different candidates. The lab-based check (predictions matched measured effects across 4,542 INDELs, P < 10^-72) gives some support, but the work is computational and the reported gains are relative to the authors' own models and one cell type.
- **Background needed**: - GWAS (genome-wide association study): scans many people's genomes to find DNA regions statistically linked to a trait or disease.
- Lead variant and proxies: the top-scoring variant in a region, and nearby variants that are inherited together with it (linkage disequilibrium).
- SNV vs INDEL: a single-letter DNA change vs. an insertion or deletion of one or more letters.
- Enhancer: a DNA stretch that boosts nearby gene activity; models predict how a variant changes this.
- K562: a common immortalized blood cell line used in lab experiments.
- Massively parallel reporter assay (MPRA): tests thousands of DNA sequences at once in cells to measure their regulatory activity.
- Shift augmentation: training trick that slightly shifts input sequence positions so models are less sensitive to exact alignment.
- Direction concordance: whether predicted increase or decrease in activity matches the measured one. · level: research-level

<details><summary>Original abstract</summary>

Interpreting noncoding variation connects disease associations to regulatory mechanisms. Analyses focused on single-nucleotide variants (SNVs) can result in linked insertions and deletions (INDELs) being unaccounted for. We compared shift-aware TREDNetV2 training strategies and jointly scored SNVs and INDELs at genome-wide association study (GWAS) loci. Among 6,472 immune-associated GWAS lead INDELs with all proxies in strong linkage disequilibrium scored, 400 uniquely met a pooled predicted-effect threshold. In 374 blocks, the INDEL passed while all linked SNV proxies fell short. Prioritization increased with INDEL length, although 78.3% altered five or fewer bases. Across three K562-trained enhancer models, top-ranked INDELs showed higher enrichment estimates for immune and blood-cancer GWAS associations than top-ranked SNVs. Prioritized INDELs and SNVs highlighted shared immune programs; top-ranked INDELs showed greater FOXO3 and FUS binding disruptions than SNVs. Across 4,542 INDELs measured by a massively parallel reporter assay in K562-active elements, regulatory-impact predictions matched measured effects (P < 10^(-72)). Under shift augmentation, direction concordance rose from 53.9% overall to 76.8% in the top 5% by absolute predicted effect. In particular, predictions recovered the disruptive direction of a causal GATA2 enhancer deletion. These findings support joint SNV-INDEL scoring to prioritize regulatory candidates for functional follow-up.

</details>

### [Recalibrating expectations for GWAS and genomic prediction of heat tolerance in corals](https://www.biorxiv.org/content/10.64898/2026.12.13.773648v1)
*Denis, H.; Lecellier, G.; Naugle, M. S. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.13.773648 v1 · relevance 0.12

- **In one sentence**: A large genome-wide association study of about 1,000 Acropora cf. spathulata corals from four western Pacific populations finds few strong heat-tolerance signals, suggesting a polygenic basis that limits genomic prediction accuracy.
- **In plain words**: Corals are being killed in growing numbers by repeated marine heatwaves, so researchers want to know whether their heat tolerance is written in their genes and whether that can be predicted from DNA. This study tested about 1,000 colonies from four Pacific populations, using both lab heat tests and observations during a natural heatwave, and compared them with the thermal history of each reef. It found few genes with large effects, several candidate variants that point the same way across measures, and results that did not transfer well between populations.
- **Why it matters**: Predicting which corals can survive heat could guide restoration and conservation, so the paper's finding that this will need far larger samples and better-targeted variants is a useful reality check. The text does not show whether the candidate variants will hold up, since functional validation is still needed.
- **Background needed**: - GWAS (genome-wide association study): scans the genome for DNA variants that statistically go with a trait, such as bleaching.
- Polygenic: a trait shaped by many genes, each with a small effect, rather than a few large ones.
- Genomic prediction: estimating an organism's trait value from its DNA markers alone.
- Genotype-environment association (GEA): finding genetic variants that track environmental conditions, here reef temperature history.
- Effective population size (Ne): a measure of how much genetic diversity a population keeps across generations; large values weaken genetic signals of selection.
- Acropora: a reef-building coral; broadcast spawners release eggs and sperm into the water.
- Intragenic variant: a DNA change located inside a gene.
- Bleaching: corals expelling their symbiotic algae under heat stress, often leading to death. · level: research-level

<details><summary>Original abstract</summary>

Recurrent marine heatwaves have driven severe declines in coral populations, sparking interest in the genetic basis of heat-adaptive traits. Yet, the discovery of causal variants and genomic prediction of heat tolerance remain limited by scarce large-scale genotype-phenotype datasets. Here, we combine genome-wide association studies (GWAS) of heat tolerance phenotypes measured through ex situ controlled assays and in situ observations during a natural marine heatwave, with genotype-environment associations (GEAs) with reef thermal histories, across {approx}1,000 Acropora cf. spathulata colonies from four western Pacific populations. Despite large sample sizes for a non-model organism, we detect few significant GWAS signals, indicating an absence of large-effect variants and a polygenic basis of heat tolerance. Yet, several intragenic variants show concordant associations with heat tolerance traits and reef thermal histories, representing promising candidates for functional validation. Across populations, heat-adaptation signals are largely non-parallel, suggesting limited marker transferability. The polygenic architectures and large effective population sizes (Ne) limit genomic prediction accuracy, although prioritising GEA candidates improves bleaching prediction in the wild. In broadcast spawners with large populations, sample sizes of tens to hundreds of thousands and functional variant prioritisation will thus be necessary to realise the promise of genomic prediction for coral conservation and restoration.

</details>

## Cell and molecular biology

### [Systemic Pathologies Induce a Distinct Quiescent State in Tissue-Resident Stem Cells](https://www.biorxiv.org/content/10.64898/2026.12.13.773647v1)
*Gayraud-Morel, B.; Di Girolamo, D.; Murolo, M. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.13.773647 v1 · relevance 0.16

- **In one sentence**: Influenza infection and non-metastatic tumors push skeletal muscle stem cells, fibro-adipogenic progenitors and neural stem cells into a pathology-associated quiescent state (GPath) in which cells fail to efficiently enter S phase, with the block linked to STAT3/SMAD signaling, altered chromatin accessibility and inflammatory cytokines such as TNF.
- **In plain words**: Stem cells normally rest in a dormant state and wake up when the body needs repair. This paper looks at what happens to such resting stem cells in muscle and brain when a distant illness, such as a flu infection or a tumor elsewhere in the body, is present. The authors report that these cells settle into a different resting state that is smaller, less metabolically active and holds back at the point where cells would begin copying their DNA.
- **Why it matters**: It suggests that a disease in one part of the body can quietly reduce the body's capacity to repair tissue elsewhere, which may matter for muscle wasting and recovery in sick patients. The text does not show whether this applies to humans or whether it can be reversed in practice, so its wider relevance is still unclear.
- **Background needed**: - Quiescence: a reversible resting state in which cells are alive but not dividing.
- Stem cells in tissues (muscle stem cells, neural stem cells) are kept in quiescence and activated to repair tissue.
- S-phase: the stage of the cell cycle when DNA is copied before a cell divides.
- Ki67 and EdU: lab markers used to detect cells that are actively dividing or copying DNA.
- STAT3 and SMAD: intracellular signaling pathways that can block cell division; TNF is an inflammatory cytokine (immune signaling molecule).
- Chromatin accessibility: how open or closed DNA packaging is, which affects gene activity.
- Myofibre atrophy: shrinking of muscle fibres; soluble activin receptor IIB is a molecule used to block a signal linked to muscle loss.
- Mouse models are implied by the methods described; the abstract alone does not state species details. · level: research-level

<details><summary>Original abstract</summary>

Cellular quiescence is fundamental across organisms, but how systemic pathologies alter quiescent stem cells in distal tissues remains poorly understood. Here, influenza virus infection and non-metastatic tumors induce a distinct pathology-associated quiescent state (GPath) in skeletal muscle stem cells (MuSCs), fibro-adipogenic progenitors (FAPs), and neural stem cells (NSCs). Unlike canonical quiescence, GPath cells downregulate multiple quiescence regulators yet fail to progress efficiently into the cell cycle; they instead display reduced cell size, diminished metabolic activity, extracellular matrix disruption, and an immune-associated signature. In MuSCs, timed EdU incorporation, Ki67 kinetics, phospho-RB accumulation, and live imaging place the dominant defect before S-phase, revealing a mechanistic uncoupling between activation licensing, early events marking quiescence exit, and proliferative execution where commitment to productive cell-cycle progression follows through early G1 into S phase. This execution block is enforced by coordinated STAT3- and SMAD-dependent inhibitory signaling and accompanied by altered chromatin accessibility. Elevated inflammatory cytokines, including TNF, partially reproduce the phenotype, while reducing myofibre atrophy through soluble activin receptor type IIB signaling attenuates GPath features. These findings establish GPath as a pathology-induced state in which systemic inflammatory disease selectively restrains proliferative execution across tissue-resident stem cell compartments, identifying a mechanism by which distal pathology regulates regenerative competence.

</details>

### [Notch restrains ERK pulse frequency, and ERK maintains Notch ligands in primary human keratinocytes](https://www.biorxiv.org/content/10.64898/2026.12.12.773542v1)
*Gadre, P.; Markova, P.; Sobska, J. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.12.773542 v1 · relevance 0.12

- **In one sentence**: Live-cell imaging of ERK kinase activity pulses in primary human keratinocytes shows that Notch signaling lowers ERK pulse frequency, while ERK activity in turn maintains expression of Notch ligands DLL1 and JAG1, suggesting reciprocal coupling between the two pathways.
- **In plain words**: Skin stem cells must decide when to stop dividing and start specializing, and two signaling systems, ERK and Notch, help control that choice. This study watched ERK activity in living human skin cells using a fluorescent reporter and found that blocking Notch made ERK signals pulse more often, while switching Notch on made them pulse less. It also found that ERK signaling helps keep the Notch "signal-sending" proteins present, which points to a two-way feedback loop.
- **Why it matters**: The work suggests that the timing pattern of ERK signals, not just their overall level, may be part of how skin cells exit the stem-cell pool. This is relevant to understanding skin renewal and differentiation, but the text does not show how far the findings extend beyond these cultured cells, so the wider significance is uncertain.
- **Background needed**: - ERK: a protein relay (MAPK pathway) inside cells that relays growth and survival signals; its activity can rise and fall in brief pulses.
- Notch: a signaling pathway in which neighboring cells touch via ligand proteins (such as DLL1 and JAG1) that activate a receptor, releasing an intracellular fragment (NICD) that changes gene expression; it often promotes differentiation.
- Keratinocytes: the main cell type of the outer skin layer; primary means cells taken directly from people and grown in a dish.
- Live-cell imaging with a kinase translocation reporter: a fluorescent sensor that moves between nucleus and cytoplasm depending on ERK activity, allowing pulses to be tracked in single cells over time.
- DAPT: a chemical that blocks Notch activation; neddylation inhibition and NICD overexpression were used here as ways to activate Notch.
- DUSP6, DUSP10, PPP3CA: phosphatase enzymes that switch off signaling; their levels were measured as markers of commitment. · level: research-level

<details><summary>Original abstract</summary>

ERK MAPK and Notch signaling both play important roles in regulating the epidermal stem cell compartment, with ERK activity required for stem cell maintenance and Notch activation promoting the onset of differentiation. To investigate how these two pathways interact and on what timescale, we performed live-cell imaging using a kinase translocation reporter to monitor ERK dynamics in primary human keratinocytes. We found that DAPT-mediated Notch inhibition increased ERK pulse frequency. In contrast, two independent Notch-activating perturbations, inhibition of neddylation and overexpression of the NOTCH1 intracellular domain, reduced it. In each perturbation, pulse frequency and differentiation marker expression changed in opposite directions. Notch perturbations also affected levels of commitment-associated protein phosphatases, with DAPT treatment decreasing expression of DUSP6 and PPP3CA and Notch activation increasing DUSP10. MEK inhibition reduced expression of the Notch ligands DLL1 and JAG1 before the onset of differentiation. Presentation of immobilized DLL1 or JAG1 reduced mean ERK activity in receiving cells without altering pulse frequency. Together, these results indicate that Notch and ERK are reciprocally coupled in primary human keratinocytes. The two features of ERK activity respond to different Notch inputs, with perturbations downstream of ligand binding acting on pulse frequency and ligand presentation acting on mean activity. This suggests that a feedback loop between ERK and Notch pathways could control exit from the stem cell compartment.

</details>

## Immunology and microbiology

### [Magnitude, dynamics, and correlates of the humoral immune response to Shigella infection in Zambian children under 5 years of age](https://www.biorxiv.org/content/10.64898/2026.12.08.772197v1)
*Miti, S.; Siziya, S.; Chilengi, R. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.08.772197 v1 · relevance 0.10

- **In one sentence**: A longitudinal study of antibody responses (IgG, IgA, and serum bactericidal activity) to Shigella antigens in Zambian children under five after naturally acquired shigellosis, with correlates of the IpaB-directed IgG response.
- **In plain words**: Shigella is a gut bacterium that causes severe diarrhoea and deaths in young children in poorer countries, and vaccines are being developed against it. This study followed children in Ndola, Zambia who had confirmed Shigella infection and measured their blood antibodies during the illness and again at 4 and 12 weeks. The antibody responses were uneven between children and between targets, and generally modest, with IgG responses clearer than IgA responses.
- **Why it matters**: Vaccine trials need a realistic picture of what natural infection produces in young children in high-burden areas, and this paper offers that baseline for comparing future candidate vaccines. The link between stronger anti-IpaB antibodies and higher bacterial burden and gut inflammation is an association, so it is unclear whether it says anything about protection.
- **Background needed**: - Shigella: bacteria that invade the lining of the gut and cause dysentery (bloody diarrhoea).
- Antibodies: proteins made by the immune system that bind specific targets; IgG is the most common type in blood, IgA is more common at mucosal surfaces.
- LPS (lipopolysaccharide): a sugar-rich outer coating of the bacterium, used here as an antibody target.
- IpaB: a protein the bacterium uses to invade cells, another antibody target.
- ELISA: a lab test that measures how much of a specific antibody is present in blood.
- Titre: a measure of antibody amount, found by diluting a sample until the signal disappears; here log-transformed.
- Four-fold rise: a common threshold for calling an antibody response meaningful.
- Serum bactericidal activity (SBA): a test of whether blood antibodies can kill the bacterium in a lab setting.
- Correlates: factors (such as bacterial load or stool markers of inflammation) statistically linked to antibody patterns; correlation does not show cause.
- LAMP: a rapid DNA-based test used to diagnose the infection. · level: research-level

<details><summary>Original abstract</summary>

Background: Shigella is a leading cause of moderate-to-severe diarrhea and related deaths among young children in low- and middle-income countries (LMICs). Yet longitudinal data describing antibody responses after naturally acquired infection in African children remain limited. To inform candidate vaccine evaluation in these settings, we characterized the magnitude, dynamics, functional activity, and correlates of humoral responses following Shigella infection in Zambian children under five years of age. Methods: This immunological study was nested within hospital-based surveillance for diarrhoeal disease in Ndola, Zambia. Children with ipaH LAMP-defined shigellosis were followed from the acute phase to 4 and 12 weeks. Plasma IgG and IgA against S. flexneri 2a, S. flexneri 6, and S. sonnei LPS and IpaB were measured by ELISA. Longitudinal changes in log10-transformed titers were assessed using linear mixed-effects models. Prespecified demographic, clinical, microbiological, and inflammatory correlates were examined using time-by-correlate interactions. Serum bactericidal activity (SBA) was assessed in selected LPS-IgG responders. Results: Among 186 children with LAMP-defined shigellosis, 82 contributed acute-phase antibody measurements; 55 and 45 had measurements at 4 and 12 weeks, respectively. IgG responses differed by antigen. Anti-SF6 IgG increased significantly at 4 and 12 weeks, while anti-IpaB IgG showed the largest rise and was significantly higher at 12 weeks. Four-fold responses at 12 weeks were heterogeneous and most frequent for IpaB. In contrast, systemic IgA responses were limited, with little evidence of sustained convalescent increases. The strongest correlates of IgG response were observed for IpaB: longitudinal trajectories differed by bacterial burden (time x CT p=0.010) and stool PTX3 (p=0.006). Functional responses were much less frequent than LPS-binding IgG responses (4/15; 16%). Conclusions: Natural Shigella infection in young Zambian children elicited heterogeneous and generally modest systemic antibody responses. IgG responses were more evident than IgA responses, and stronger anti-IpaB responses were associated with greater bacterial burden and intestinal inflammation. These findings provide a natural-infection benchmark for evaluating immune responses elicited by candidate Shigella vaccines in young children in high-burden settings.

</details>

### [Quantitative dissection of feeding responses to microbial metabolites in Drosophila](https://www.biorxiv.org/content/10.64898/2026.12.13.773764v1)
*Sajjadian, A.; Porter, R.; O'Brien, L. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.13.773764 v1 · relevance 0.10

- **In one sentence**: The paper introduces FRASSAY, a high-throughput assay measuring food preference and consumption volume in individual Drosophila, and uses it to show that gut microbiome state and age differentially shape feeding responses to microbe-derived organic acids.
- **In plain words**: Gut bacteria break down food into chemicals such as acids, and these chemicals may affect what animals choose to eat. The authors built a fast test that tracks how much fruit flies prefer each of several acids and how much they drink, one fly at a time. They found that flies rank these acids in a consistent order, that removing gut microbes with antibiotics increased how much they ate while mostly keeping their taste preferences, and that eating declined with age more than taste did.
- **Why it matters**: It suggests that what an animal chooses to eat depends partly on its resident microbes, not only on the food's nutrition, which is relevant to understanding diet and behavior. The text does not establish how the mechanism works or whether the findings carry over to other animals, so those links remain open.
- **Background needed**: - Drosophila melanogaster is the common fruit fly, a widely used model organism in genetics and physiology.
- The gut microbiome is the community of bacteria living in the gut; it turns dietary material into metabolites (small chemical products of metabolism).
- Organic acids such as lactic acid and short-chain fatty acids are examples of such metabolites.
- Taste preference here means which of two food options an animal chooses more often; consumption volume means how much it eats or drinks.
- Antibiotic treatment is used to deplete the microbiome so its effect can be compared with untreated flies.
- Single-fly measurements mean each animal is tested individually, allowing links between its own microbes and its choices to be examined. · level: intermediate

<details><summary>Original abstract</summary>

The gut microbiome transforms dietary inputs into metabolites that can influence host physiology and behavior, yet its role in shaping feeding decisions remains unclear. Here, we develop FRASSAY, a high-throughput assay that simultaneously quantifies food preference and consumption volume in individual Drosophila melanogaster, and use it to investigate feeding responses to microbe-derived organic acids. We find that flies distinguish among these compounds, exhibiting a structured preference hierarchy in which lactic acid is generally preferred over short-chain fatty acids. Antibiotic-mediated microbiome depletion substantially increased consumption volume while largely preserving relative taste preferences. Across the lifespan, feeding volume declined markedly with age, whereas taste preferences changed more modestly. These behavioral changes accompanied shifts in microbiome composition, and single-fly measurements within age cohorts revealed associations between microbial community composition and preference for specific metabolites. Together, these findings demonstrate that feeding preference and consumption volume are distinct behavioral responses differentially influenced by microbiome state. More broadly, they suggest that feeding decisions reflect not only the nutritional properties of available food but also the microbial communities residing within the host.

</details>

## Cancer biology

### [Melanoma cells become more dependent upon iron-sulfur cluster assembly during metastasis to suppress immunogenicity](https://www.biorxiv.org/content/10.64898/2026.12.12.773556v1)
*Alkan, H. F.; Zhang, R.; Grabowski, G. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.12.773556 v1 · relevance 0.09

- **In one sentence**: In vivo CRISPR screens in mice show that melanoma cells traveling through the blood depend more on iron-sulfur cluster assembly (via Aasdhppt and Ndufab1), and that losing these clusters raises immune visibility through PAF and inflammatory cytokines.
- **In plain words**: When skin cancer cells spread through the bloodstream, they must survive attack from the immune system. This study used genetic screens in mice with and without a working immune system to find which cell metabolism genes the cancer needed. Two genes, Aasdhppt and Ndufab1, were needed only in mice with immunity, and losing them depleted iron-sulfur clusters, small metal-containing parts of proteins, which made the cells trigger inflammation that natural killer immune cells could detect.
- **Why it matters**: It suggests that the high oxygen level in blood may weaken iron-sulfur proteins in circulating melanoma cells, helping them hide from immunity, which could point to new ways to target metastasis. The text does not show whether this applies to humans or other cancers, so that link is untested here.
- **Background needed**: - Metastasis: cancer spreading from a primary tumor to distant organs, often via the blood.
- CRISPR screen: a method that knocks out genes one by one across many cells to see which ones matter for survival or growth in a setting.
- Immunocompetent vs. immunocompromised mice: mice with a working immune system versus mice lacking one, used to test immune involvement.
- Iron-sulfur (Fe-S) clusters: small iron and sulfur units that many proteins need to function, especially in mitochondria (the cell's energy compartments).
- Acyl carrier protein and post-translational modification: a protein that must be chemically tagged to become active, here by Aasdhppt, to help build Fe-S clusters.
- PAF (platelet-activating factor): an inflammatory signaling lipid.
- Natural killer (NK) cells: immune cells that destroy abnormal cells.
- Cytokines: signaling proteins that drive inflammation. · level: research-level

<details><summary>Original abstract</summary>

We performed in vivo CRISPR screens to identify metabolic mechanisms that regulate melanoma cell immunogenicity during metastasis through the blood. Most metabolic genes were not more necessary for tumor formation in immunocompetent C57BL mice as compared to immunocompromised NSG mice. In contrast, Aasdhppt and Ndufab1 were required for tumor formation in C57BL but not NSG mice. Ndufab1 encodes the mitochondrial acyl carrier protein, which is post-translationally modified by Aasdhppt to promote iron-sulfur (Fe-S) cluster assembly. Melanoma cells deficient for Aasdhppt or Ndufab1 were depleted for certain Fe-S cluster proteins and produced platelet-activating factor (PAF) and other inflammatory cytokines. PAF inhibition or natural killer cell depletion partially rescued tumor formation by Aasdhppt-deficient and Ndufab1-deficient cells. Fe-S cluster protein depletion was sufficient to induce inflammatory cytokine production and this could be rescued by culture in low oxygen, which restored Fe-S cluster protein levels. Consistent with Fe-S cluster protein depletion by elevated oxygen levels in the blood, some Fe-S cluster proteins were depleted in metastatic as compared to primary tumors. Moreover, genes that regulate iron uptake and Fe-S cluster assembly, including Aasdhppt and Ndufab1, were more highly expressed by melanoma cells in the blood than in primary tumors. Fe-S cluster proteins are thus depleted during metastasis through the blood, increasing melanoma cell immunogenicity and rendering metastasizing cells particularly dependent upon Fe-S cluster assembly.

</details>

### [The human neutrophil peptide 1 (HNP-1) supports an immune checkpoint therapy-responsive melanoma microenvironment through monocyte activation and tertiary lymphoid structure-associated signalling](https://www.biorxiv.org/content/10.64898/2026.12.11.772579v1)
*Adyns, L.; Gouwy, M.; Berghmans, E. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.11.772579 v1 · relevance 0.05

- **In one sentence**: In melanoma cell and blood-immune-cell co-cultures, the neutrophil-derived peptide HNP-1 shifted the microenvironment toward inflammation and anti-tumour signalling, with CD14 monocytes as its main direct targets, and the authors propose HNPs as candidate predictors of immune checkpoint therapy response.
- **In plain words**: Immune checkpoint drugs help some melanoma patients but not others, so doctors want markers that predict who will respond. This study looked at a small immune protein called HNP-1, made by a type of white blood cell, and asked whether it helps the immune system attack melanoma. In lab experiments mixing melanoma cells with human blood immune cells, HNP-1 increased inflammatory signals and changes linked to tumour attack, mainly acting on one type of monocyte.
- **Why it matters**: If HNP levels truly track response to immunotherapy, they could help select patients, but the text itself says this is only mechanistic support and needs testing in prospective clinical cohorts. The melanoma link is still preliminary: the response trend across public datasets is described as a "consistent trend" rather than a established predictive result.
- **Background needed**: - Immune checkpoint inhibitors (ICIs): drugs that release the brakes on the immune system so it can attack cancer.
- Melanoma: a skin cancer; metastatic melanoma has spread to other organs.
- HNPs (human neutrophil peptides): small antimicrobial proteins released by neutrophils, a common type of white blood cell. HNP-1 is one of them, encoded by the DEFA1 gene.
- Biomarker: a measurable signal, such as a gene or protein level, used to predict or track disease or treatment outcome.
- PBMCs: peripheral blood mononuclear cells, a mix of blood immune cells used in lab co-culture experiments.
- Monocytes (CD14+): white blood cells that can become macrophages and help coordinate immune responses.
- Cytokines and chemokines: signalling proteins that direct immune cells to act or move.
- Tertiary lymphoid structures: clusters of immune cells that form inside tumours and are linked to better immunotherapy outcomes.
- Transcriptomics / RNA sequencing: measuring which genes are switched on in cells. · level: research-level

<details><summary>Original abstract</summary>

Introduction Human neutrophil peptides (HNPs), belonging to the -defensin family have recently emerged as potential biomarkers of response to immune checkpoint inhibitors (ICIs) in non-small cell lung cancer. Whether HNPs contribute to anti-tumour immunity and predict immunotherapy response in melanoma remains unclear.Methods Public datasets from patients with metastatic melanoma treated with ICIs were analysed for HNP expression. Functional effects of HNP-1 were investigated using melanoma (SK-MEL-28) and peripheral blood mononuclear cell (PBMC) co-cultures, cytokine profiling, cell sorting, RNA sequencing, and complementary analyses of purified monocytes and NK cells.Results Across independent melanoma datasets, DEFA1/HNP-1 expression showed a consistent trend towards higher levels in responders to ICI therapy. In melanoma-PBMC co-cultures, HNP-1 induced sustained secretion of CXCL8, IL-1{beta}, IL-17 and IFN-{gamma}, indicating enhanced inflammatory and anti tumour signalling. Transcriptomic profiling revealed broad immune activation characterized by upregulation of chemokines involved in recruitment of anti-tumoral leukocytes, increased expression of cytokines and cytotoxic effector genes, and induction of tertiary lymphoid structure-associated mediators (CXCL13, CCL19, LTA). Concurrently, melanoma cells downregulated tumour-promoting genes (EGF, ADAMTS16, BCL11A) and increased expression of apoptosis-associated caspases. Mechanistic studies identified CD14 monocytes as primary targets of HNP-1, which directly induced inflammatory, chemotactic and immune-organizing transcriptional programs. In contrast, HNP-1 did not directly activate NK cells.Conclusion HNP-1 promotes a pro-inflammatory, immune-permissive melanoma microenvironment and links innate immune activation to anti-tumour effector pathways. These findings provide mechanistic support for HNPs as candidate predictive biomarkers of ICI response in melanoma and warrant further validation in prospective clinical cohorts.

</details>

## Ecology and evolution

### [A national assessment of the habitat composition and biodiversity of school grounds](https://www.biorxiv.org/content/10.64898/2026.12.12.773551v1)
*Burton, V. J.; Sinclair, G.; Varah, A. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.12.773551 v1 · relevance 0.14

- **In one sentence**: Habitat mapping of 425 English school sites in the National Education Nature Park programme is used to estimate habitat composition, a modelled biodiversity index, and its links to site area and urbanisation.
- **In plain words**: School grounds in England cover a sizeable amount of land, but their wildlife value has rarely been measured across the country. The authors mapped the habitats in 425 participating schools and used published biodiversity data for each habitat type to estimate how much wildlife each site could support. They found that most sites were largely green, that larger grounds had more habitat types and higher estimated biodiversity, and that rural sites scored higher than urban ones.</plain>
<parameter name="why">The study gives a first national baseline for a land type that is usually missing from habitat monitoring, which matters for nature-recovery planning. Its biodiversity figures are model estimates derived from habitat types rather than field surveys of species, so they indicate potential rather than measured wildlife.</plain>
<parameter name="background">- Green infrastructure: networks of green spaces such as parks, gardens and grounds that provide wildlife habitat and benefits to people.
- Habitat mapping: recording what kinds of land cover (lawns, woodland, fences, buildings) occupy a site.
- Biodiversity index: a single score combining estimated species richness across habitat types; here it is a modelled proxy, not a count of observed species.
- Habitat diversity: how many different habitat types a site contains.
- Urbanisation context: whether a site is classed as urban or rural.
- National Education Nature Park: an England programme in which schools map and improve their grounds for nature.
- **Background needed**:  · level: intermediate

<details><summary>Original abstract</summary>

Educational settings represent a substantial but understudied component of England's green infrastructure. Collectively, school grounds occupy an area comparable to that of England's smaller national parks and can deliver co-benefits, including biodiversity conservation, improved learner wellbeing and nature connectedness, and opportunities for environmental learning. Yet the habitat composition and biodiversity potential of educational sites remain poorly understood at the national scale and are largely absent from habitat monitoring programmes. This omission creates an evidence gap in our understanding of habitat distribution and biodiversity potential. Using habitat mapping data from 425 educational settings participating in the National Education Nature Park programme, we quantified habitat composition and estimated biodiversity across educational settings in England. Habitat-specific biodiversity estimates were derived from published biodiversity datasets and used to calculate a biodiversity index. We then examined relationships between biodiversity potential, habitat diversity, outdoor area, and urbanisation context. Mapped sites contained substantial green space, with a median greenspace cover of 83.5% although variation was observed among sites. School grounds supported a mixture of habitats and wildlife-friendly features. Playing fields and lawns, metal fences and single trees comprised the most extensive mapped habitat types. Larger outdoor areas supported a greater diversity of habitats and exhibited higher modelled biodiversity. Rural sites had higher biodiversity index values than urban sites. Habitats associated with high predicted richness included woodland, bushes, and grasslands. Our findings provide the first national-scale baseline assessment of habitat composition and biodiversity potential in English school grounds. The results highlight the importance of retaining and enhancing outdoor educational spaces and suggest that increasing habitat diversity could contribute to biodiversity gains. Our study establishes a framework for monitoring and evaluating future interventions, including tree planting and other nature-recovery actions implemented through educational programmes.

</details>

### [Climate change leads to disruptions in potential connectivity with minimal climate refugia for Desmophyllum pertusum in the Northwest Atlantic Ocean](https://www.biorxiv.org/content/10.64898/2026.12.10.773099v1)
*Guy, G.; Metaxas, A.; Nizinski, M. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.10.773099 v1 · relevance 0.11

- **In one sentence**: A habitat-suitability and larval-dispersal modelling study of how projected 2081-2100 habitat loss could disrupt connectivity among Desmophyllum pertusum (a deep-sea cold-water coral) populations in the Northwest Atlantic, and whether newly suitable areas could be reached.
- **In plain words**: Deep-sea corals live in fixed spots on the seafloor, so their young must drift on ocean currents to settle elsewhere. This study models how warming waters could shrink the coral's suitable habitat in the northwest Atlantic, and then simulates how larvae would drift between the remaining patches. The authors found that southern areas (the Gulf of Mexico and southeast US) lose much more habitat than northern areas, and that the links between regions break down as habitat is lost. Newly suitable northern areas exist, but the modelled currents rarely carry larvae to them.
- **Why it matters**: It shows how climate-driven habitat loss could change which populations stay connected in the deep sea, and it questions whether species can move into newly warm-friendly habitat. The results depend on the chosen model settings, so they are best read as projections rather than certainties.
- **Background needed**: - Desmophyllum pertusum: a cold-water reef-building coral living in deep ocean waters, attached to the seafloor and unable to move as an adult.
- Larval dispersal: free-floating young carried by currents; the main way sessile (fixed) species spread and link populations.
- Habitat suitability model: a statistical model that predicts where conditions (temperature, depth, etc.) suit a species, here projected to 2081-2100.
- Biophysical modelling: combining ocean circulation simulations with biology (such as larval survival and timing) to trace likely drift paths.
- Graph theory: a method that treats habitats as nodes and larval links as connections, used to assess how well the network holds together.
- Climate refugia: areas that remain or become suitable enough to support a species despite climate change.
- Connectivity: how much populations exchange individuals; loss of connectivity can isolate and weaken populations. · level: research-level

<details><summary>Original abstract</summary>

Climate change will cause loss of suitable habitat for many marine species, resulting in local extinctions, removal of subpopulations and disruption of population connectivity. However, species ranges can also expand with previously unsuitable habitat becoming suitable. For sessile benthic invertebrates, larval dispersal provides the main mechanism for habitat and population connectivity. Biophysical modelling of larval dispersal can be used to quantify dispersal pathways and elucidate potential connections between populations, and when combined with graph theory analyses can evaluate their importance to the stability of the entire network. We use a predictive habitat suitability model for 2081-2100 to simulate habitat loss for the deep-water coral Desmophyllum pertusum over its range in the Northwest Atlantic Ocean. After removing habitat areas predicted to become unsuitable, we simulated larval dispersal for D. pertusum using a high-resolution ocean circulation model. Then, using present-day and future habitat suitability models, we identified areas which could potentially act as climate refugia for D. pertusum in the NW Atlantic, and simulate larval dispersal in reverse to identify potential larval sources for these refugia. Habitat loss was greater in the Gulf of Mexico (GOM) and Southeast United States (SEUS) than in the northern regions of the domain. Bi-directional larval transport between the SEUS and the Northern Domain, and migration from the GOM to the SEUS ceased after 20% and 60% habitat loss, respectively. Strong local retention and connections in the Northern Domain remained throughout the habitat loss simulation, suggesting these populations may be more likely to persist in the face of climate change compared with GOM and SEUS. Potential climate change refugia were numerous in the Northern Domain, extending further north than current D. pertusum records. However, our analyses suggest that larval connectivity to these refugia is unlikely under our modelling parameters. Our results highlight the potential for drastic changes to connectivity in a deep-sea species due to habitat loss, and the importance of considering larval dispersal when assessing the potential for species to colonize newly available habitat.

</details>

## Plant biology

### [MiniBiosphere: Design and Validation of Laboratory Scale Platform for Controlled Environment Plant Research](https://www.biorxiv.org/content/10.64898/2026.12.09.772504v1)
*Konert, G.; Nabuti, J.; Pyytovaara, S. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772504 v1 · relevance 0.06

- **In one sentence**: MiniBiosphere is a modular laboratory-scale platform for controlled-environment plant experiments, combining programmable multi-spectrum lighting, individual pot irrigation, automated imaging, sealed-chamber CO2 exchange measurement, and centralized control, validated with a lettuce experiment using stepped lamp duties.
- **In plain words**: Researchers built a small, sealed growing chamber that lets them control light colour and strength, water each plant separately, take photos to track leaf growth, and measure how much carbon dioxide the plants take in. They tested it by growing lettuce while raising and lowering the light level in steps. The chamber detected CO2 uptake rising with brighter light and falling when the light was dimmed again.
- **Why it matters**: Indoor farming systems need tools that link plant responses to the energy and equipment used to produce them, and this paper shows a small platform that tries to do both in one setup. The text reports only a single lettuce test and does not show that the platform improves yields or efficiency, so its value is as a research tool rather than a demonstrated result.
- **Background needed**: - Controlled environment agriculture (CEA): growing plants indoors or in enclosed spaces with set light, temperature, and water.
- Lamp duty: the fraction of time or power a lamp runs at (e.g., 40% means running at 40% of full output).
- Spectral channels: separate light colours or wavelength bands, here from UV-B to far-red, that can be switched independently.
- Photon flux density: how many light particles per second reach a surface, a measure of usable light.
- Net CO2 exchange in a sealed chamber: the change in CO2 concentration inside a closed box over time, showing how much the plants (and soil) take up or release.
- Projected leaf area: the flat area of leaves seen from above, estimated from photos without harming the plant.
- Chamber leakage and substrate background: gas exchange from leaks and from the soil, which must be measured so it is not mistaken for plant activity. · level: intermediate

<details><summary>Original abstract</summary>

Controlled environment agriculture (CEA) requires experimental approaches that connect plant physiological responses with environmental treatments and the technical resources required to generate them. Such integration is important for translating fundamental plant research into the development of more efficient cultivation technologies. Here, we present MiniBiosphere, a modular laboratory scale research platform designed to investigate interactions between equipment operation, environmental conditions, and plant responses. The system combines eight independently programmable illumination spectral types ranging from UV-B to far-red, individual pot irrigation, alternative automated imaging configurations, chamber level CO2 exchange measurements, and centralized experimental control and data acquisition. The platform was evaluated with a lettuce (Lactuca sativa L.) experiment using sequential lamp duties of 30%, 40%, 60%, 80%, and 40%. Automated plant imaging enabled non-destructive monitoring of projected leaf area, while environmental measurements documented actual cultivation conditions relative to programmed setpoints. Sealed-chamber CO2 measurements demonstrated the ability to detect changes in net chamber CO2 exchange, with uptake increasing across the increasing illumination settings and decreasing following the return to 40% lamp duty. Additional measurements characterized substrate-containing background CO2 exchange and physical chamber leakage, supporting the interpretation of the physiological measurements. The illumination system was independently characterized through direct electrical power and photon flux density measurements, complemented by an empirical model for estimating power consumption under different spectral channel combinations. Together, these results demonstrate the coordinated operation of MiniBiosphere's principal experimental functions and provide a basis for investigating plant responses alongside the actual environmental conditions and technical requirements of their treatments. The modular architecture supports laboratory research connecting fundamental plant physiology with the development and evaluation of more resource efficient CEA strategies.

</details>

### [Seed-to-seed variance in abscisic acid explains variation in germination within Arabidopsis seed lots](https://www.biorxiv.org/content/10.64898/2026.12.11.773218v1)
*Bezodis, W.; Penfield, S.* · `plant biology` · bioRxiv doi:10.64898/2026.12.11.773218 v1 · relevance 0.06

- **In one sentence**: In Arabidopsis, seeds sharing nearby placental attachments to the mother plant show correlated germination, and seed-to-seed variation in abscisic acid (ABA, a dormancy hormone) measured with the ABACUS2 biosensor predicts germination, though the source of that ABA variation remains unresolved.
- **In plain words**: Seeds from the same plant do not all sprout at the same time, even when they are genetically identical. This study looked at whether where a seed sits on the mother plant, and how much of the hormone abscisic acid it contains, explains that difference. The authors found that seeds attached near each other tend to germinate similarly, and that seed-level hormone levels predict germination, but they could not yet pin down where the hormone differences come from.
- **Why it matters**: Uneven germination is a practical problem for crop seed lots, so understanding its source could eventually help make seed batches more uniform. The text does not show any applied outcome, so the link to crop practice is a possibility rather than a demonstrated result.
- **Background needed**: - Seed dormancy: a seed's temporary refusal to germinate even when conditions look suitable; it spreads out germination over time as a survival strategy (bet-hedging).
- Abscisic acid (ABA): a plant hormone that promotes dormancy and suppresses germination.
- Arabidopsis: a small flowering weed widely used as a model organism in plant genetics.
- Placental connections: the tissue lines through which each developing seed draws nutrients from the mother plant; seeds sharing nearby connections are more alike.
- ABACUS2: a fluorescent biosensor that reports ABA levels inside living tissue.
- ABA-deficient mutants: genetic backgrounds that make less ABA, used as comparison controls.
- The abstract gives no effect sizes or sample details, so the strength of the findings cannot be judged from this text alone. · level: research-level

<details><summary>Original abstract</summary>

During seed set, seeds develop primary dormancy characteristics that disperse progeny in space and time, lower competition between kin, and maximise the fitness of the mother plant. These bet-hedging strategies have an obvious developmental basis in many species, but in species with physiological dormancy, including Arabidopsis and many crops, how genetically identical seeds come to exhibit variation in germination characteristics is unclear. Here we show that seeds that share nearby placental connections to the mother plant have correlated germination outcomes. Furthermore, using the ABACUS2 abscisic acid (ABA) biosensor we reveal that during seed maturation variation in seed ABA levels is predictive of germination performance. However, understanding the source of this ABA variation was confounded by small and often insignificant differences in detected ABA levels between wild type and ABA-deficient genetic backgrounds by ABACUS2. We conclude that understanding the source of ABA content variation between seeds could enable improvements to seed lot uniformity.

</details>

## Bioengineering and synthetic biology

### [Liquid-flow laser capture microdissection enables deep proteomic analysis of archival tissue](https://www.biorxiv.org/content/10.64898/2026.12.07.771818v1)
*Dorka, N.; Schmitt, K.; Meyer, E. L. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.07.771818 v1 · relevance 0.05

- **In one sentence**: Eluflow couples laser capture microdissection with a liquid-flow flow cell so that tissue regions cut from a section are carried into a multiwell plate on one instrument, enabling proteomic and low-pass DNA profiling from small archival tissue regions.
- **In plain words**: Researchers often want to study the molecules inside a specific area of a tissue slide, such as one small patch seen under a microscope. A laser cuts out that patch, but the cut piece usually drops by gravity and is easily lost to static or air currents. This paper describes Eluflow, which keeps the cut piece in a stream of liquid that carries it into a well plate, and reports that this worked better than gravity collection in their tests.</plain>
<parameter name="why">Being able to collect a chosen tissue region reliably from old preserved samples could make molecular studies of disease more practical for existing archives. The text reports collection rates and protein counts from one tissue type (human spleen) but does not show clinical use, so its wider impact is still uncertain.</why>
<parameter name="background">- Tissue sections: thin slices of tissue mounted on glass slides for microscopy.
- Laser capture microdissection: a microscope-guided laser that cuts out a chosen region of a section.
- Proteomics: measuring the proteins in a sample; "protein groups" are the distinct protein identifications counted.
- Formalin-fixed archival tissue: routinely preserved clinical samples stored for years, which are chemically cross-linked and harder to analyze.
- Cell equivalents: a rough measure of how much material, expressed as the number of cells it corresponds to.
- Low-pass DNA sequencing: a cheap, shallow sequencing method used to estimate gains and losses of chromosome segments (copy-number profile).
- Collection rate: the fraction of cut pieces that actually reach the collection well (97% with the flow cell vs 53% by gravity, per the text).
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Resolving the molecular composition of image-defined tissue regions can greatly increase our understanding of disease. Such regions are isolated with laser capture microdissection, but gravity-based collection is sensitive to static charge and airflow. Collection follows imaging, annotation, and dissection, often on separate instruments and software. Here we introduce Eluflow, which runs these steps on one instrument. The workflow is built around a flow cell enclosing the section, with liquid flow carrying excised material to a multiwell plate. On a standard microdissection instrument, collection was 97% with the flow cell and 53% by gravity. Regions of about 40-50 cell equivalents isolated with Eluflow from formalin-fixed human spleen yielded a median of 2,556 protein groups, similar to 2,666 from standard microdissection. From a larger Eluflow-isolated region of about 100-130 cell equivalents, low-pass DNA sequencing gave a genome-wide copy-number profile. We believe Eluflow will ease molecular profiling of image-defined regions in archival tissue.

</details>

### [Zero-shot design of potent and selective MC4R agonists with biased signaling and in vivo activity](https://www.biorxiv.org/content/10.64898/2026.12.10.771778v1)
*Muratspahic, E.; Muratspahic, E.; Sinha, S. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.10.771778 v1 · relevance 0.04

- **In one sentence**: De novo designed miniprotein agonists (novocortins) for the MC4R melanocortin receptor, generated with RFdiffusion from only 32 tested designs, showing G protein and beta-arrestin signaling bias, cryo-EM structures matching the design models, and a physiological effect in an obese mouse model.
- **In plain words**: Researchers used a computer design tool to invent small synthetic proteins that switch on a receptor in the brain called MC4R, which helps control appetite and body weight. Only 32 designs were actually made and tested, and three worked as agonists (receptor activators), two of them strongly and selectively. One of these produced a measurable physiological response in obese mice.
- **Why it matters**: It suggests that AI-based protein design can produce drug-like binders for cell-surface receptors with few rounds of lab testing, and that the designs can be tuned to favor some signaling pathways over others. Its relevance to obesity treatment is still early, since the text reports only a single mouse model and no clinical data.
- **Background needed**: - GPCRs (G protein-coupled receptors) are cell-surface receptors that relay signals into cells; many drugs act on them.
- An agonist is a molecule that activates a receptor; a full agonist produces the maximum response.
- MC4R is a melanocortin receptor involved in appetite and energy balance; its natural ligands are small peptides.
- Miniproteins are small, compact proteins, often a few dozen amino acids long.
- RFdiffusion is a generative AI tool that designs protein structures from scratch.
- Biased signaling means a receptor-binding molecule favors some downstream pathways (e.g., cAMP, beta-arrestin, ERK, RhoA) over others.
- cAMP and beta-arrestin-2 are intracellular signaling pathways; ERK and RhoA are further downstream pathways.
- Cryo-EM is an electron microscopy method for determining molecular 3D structures.
- Nanomolar potency means the agonist is active at very low concentrations. · level: research-level

<details><summary>Original abstract</summary>

De novo protein design has enabled the generation of miniproteins targeting G protein-coupled receptors (GPCRs), but designing agonists with desired pharmacological properties remains challenging and often requires screening large miniprotein libraries or optimizing initially identified binders. Here, we introduce novocortins (NVCs), a class of de novo miniprotein agonists targeting the melanocortin 4 receptor (MC4R). Using free RFdiffusion and experimentally testing only 32 designs, we identify three agonists, of which NVC4-20 and NVC4-3 are full agonists with nanomolar potencies and no detectable activity at the other melanocortin receptors tested. Both agonists robustly activate cAMP signaling and recruit {beta}-arrestin-2, while eliciting limited ERK and RhoA activation compared with an endogenous MC4R agonist. Cryo-EM structures of both agonists bound to MC4R closely match their design models. NVC4-3 also produces a physiological response in an obese mouse model. Our results indicate that de novo protein design can yield GPCR miniprotein agonists with favorable pharmacological profiles from a limited number of experimentally tested designs.

</details>

## Mathematical biology (arXiv)

### [Disjointed aging-associated transcriptomic changes and local cell-type fraction shifts across mammals and invertebrates](https://arxiv.org/abs/2612.19563)
*Abolfazl Alipour* · `q-bio.GN` · arXiv:2612.19563v1 · relevance 0.06

- **In one sentence**: A multi-angle reanalysis of single-cell aging data across humans, mice, flies and worms finds that aging-linked transcriptomic changes are local and inconsistent across cell types, tissues and species, with only a few cell-type shifts and some concentration of gene expression in heart and blood.
- **In plain words**: The paper asks whether aging looks the same in every cell type, organ and animal. The authors compared gene activity in single cells from young and old humans, mice, fruit flies and worms, and looked at how the mix of cell types changes with age. They found that aging changes are patchy: a few cell types change in share, and in human heart and blood cells, gene activity concentrates on fewer genes rather than becoming noisier, but these patterns do not repeat across organs or species.
- **Why it matters**: It challenges the idea of a single universal aging signature, which matters for how aging biomarkers and interventions are designed. The text is limited to exploratory analyses with small follow-up cohorts, so the findings are suggestive rather than settled, and their link to real aging biology is not established here.
- **Background needed**: - Transcriptomics: measuring which genes a cell is actively using, often via RNA sequencing.
- Single-cell data: gene activity measured cell by cell, which lets researchers compare cell types.
- Cell-type fractions: the share of each cell type in a tissue; changes can signal shifts in tissue makeup.
- Shannon entropy: a measure of how evenly activity is spread across genes; lower values mean activity is concentrated on fewer genes.
- Hellinger distance: a measure of how different two overall gene-activity profiles are.
- Multiple-testing correction: adjusting significance thresholds because many comparisons were made; 39 of 577 fraction tests passed.
- Exploratory analysis: hypothesis-generating work, not confirmatory proof. · level: research-level

<details><summary>Original abstract</summary>

Aging may not share one uniform signature across cell types, tissues, organs, and species. We tested this from four angles: within-cell concentration of transcription on certain genes, agreement of gene changes across cell types, tissues, and species, changes in cell-type fractions, and whole-profile drift. Data cover maturity to old age in humans (30 to 97 years) and mice (18 to 30 months), plus fly and worm. Within single cells, expression concentrated on fewer genes with age in human heart and blood: spread and mature-silent ectopic counts fell in both, and Shannon entropy fell in blood. In brain the pattern did not hold: no overall change across 21 cell types, and microglia, the one significant type, moved the other way in this exploratory single-cohort analysis. Agreement of transcriptomic signatures within one tissue held in mouse, fly, and worm, but not in human. Across tissues it held only in fly. In mouse-human pairs, genes and functions went in opposite directions more often than chance allows. Cell-type fractions shifted in few types except in fly, where the signal was broad: of 577 fractions tested (114 mouse, 285 human, 162 fly, 16 worm), 39 passed correction. Three mammalian types passed prespecified internal sensitivity checks: human brain L6b glutamatergic neurons, oligodendrocytes, and oligodendrocyte precursor cells. None reached corrected significance in three smaller independent follow-up cohorts. Twenty fly types and one worm cluster also passed every check that could be run. Whole-profile drift, measured by Hellinger distance, showed no significant change. Our data suggests that aging may act locally: a few cell types change in share, and heart and blood cells concentrate expression on fewer genes instead of growing noisier and neither pattern repeats across organs or species.

</details>

### [Dynamics of spatially-embedded neuronal networks with distant-dependent synaptic delays](https://arxiv.org/abs/2612.20865)
*Cristina Masoller, Jordi Soriano, Bruno R. R. Boaretto* · `q-bio.NC` · arXiv:2612.20865v1 · relevance 0.06

- **In one sentence**: A simulation study of a two-dimensional network of Hodgkin-Huxley neurons with distance-dependent synaptic delays, examining how coupling strength, network extent, and signal propagation speed shape synchronization and spatial phase correlations, with two characteristic velocities (v_star and v_dagger) identified.
- **In plain words**: This paper asks how the time it takes for signals to travel between nerve cells, which depends on how far apart they sit, affects whether a network of cells falls into step with itself. The authors simulated a flat, culture-like sheet of model neurons and varied how strongly they connect and how fast signals travel. They report several regimes, from strong synchronization to local clusters of order that are not coherent across the whole network.
- **Why it matters**: The text suggests that a global synchrony measure can miss spatial structure that distance-dependent correlations reveal, which matters for interpreting activity in cultured neural tissue. The link to real cultures is the paper's stated motivation, but the text alone does not show how closely the model matches experiments.
- **Background needed**: - Neurons are often modeled with Hodgkin-Huxley equations, which describe how electrical spikes arise from ion flows across the cell membrane.
- A synaptic delay is the lag between one neuron firing and its neighbor responding; here the lag grows with distance because signals take time to travel.
- Synchronization means neurons firing in step; the Kuramoto order parameter is a standard single number that measures how in-phase a group of oscillators is.
- Phase correlation measures how similar the timing of oscillations is between pairs of units as a function of their separation.
- "In vitro culture" refers to neurons grown in a lab dish, which is the physical system the model imitates.
- The velocities v_star and v_dagger are thresholds the authors identify in their parameter sweeps; the text does not define them further. · level: research-level

<details><summary>Original abstract</summary>

Understanding the role of synaptic delays and spatial embedding in the dynamics of neural networks is crucial for advancing neuroscience applications. Here, we study how transmission delays and connectivity are linked by the geometry of a neuronal culture. We model a two-dimensional network of Hodgkin-Huxley neurons to represent the spatially embedded planar geometry of an in vitro culture. We find that the collective dynamics depends on the synaptic coupling strength, the spatial extent of the network, and the timescale of signal propagation. The results reveal distinct dynamical regimes, including highly synchronized activity and locally structured but globally incoherent dynamics. In particular, distance-dependent phase correlations unveil spatial organization that is not detected by the global Kuramoto order parameter. By systematically varying the coupling strength and propagation velocity, we identify two characteristic velocities, v_star and v_dagger, associated with the emergence and persistence of synchronization. Taken together, our results highlight the importance of explicitly incorporating spatial embedding and distance-dependent transmission delays when investigating collective dynamics of neural networks.

</details>

## Epidemiology

### [Estimating human-animal contact patterns relevant to zoonotic disease transmission in the general population](https://www.medrxiv.org/content/10.64898/2026.12.11.26370203v1)
*Gonzalez, J.; Debin, M.; Dommergues, L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370203 v1 · relevance 0.04

- **In one sentence**: A nationwide French online survey (n = 7,815, 2025) quantifies how often members of the general population touch animals, and how occupation, age and animal type shape those contacts, to build contact matrices for zoonotic transmission risk.
- **In plain words**: Diseases that jump between animals and people depend partly on how often people actually touch animals. Until now most studies looked only at high-risk groups such as farmers or vets, so little was known about everyday contact in the wider population. The authors surveyed people across France online, then used statistical models to estimate how many animal contacts people had and what drove them.
- **Why it matters**: Knowing typical contact rates gives public health teams a baseline for judging zoonotic risk beyond occupational groups, and the authors suggest it can serve as a benchmark for studying specific subgroups. The text does not report any outbreak or direct disease-risk estimate, so its practical impact is best treated as a methodological foundation rather than a finding about any particular pathogen.</why>
<parameter name="background">- Zoonotic pathogen: a microbe that passes between animals and humans.
- Contact matrix: a table giving how often people in one group have contact with people or animals in another group, used in disease modelling.
- Regression model: a statistical method that estimates how factors (age, job, setting) relate to an outcome (number of contacts).
- Online survey: questionnaire completed over the internet; sampling may not perfectly represent the population.
- Occupational vs non-occupational contact: contact through work versus contact in everyday life.
- Key numbers from the text: 68.3% reported contact on a given day; 87.1% of contacts were with pets; occupational contacts were 1.7 times (cats) and 3.9 times (dogs) higher; adults working with domestic ruminants had a median range of 5.5 to 22.2 farm-animal contacts.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Accurately evaluating zoonotic pathogen transmission requires formally quantifying human-animal contacts. Current studies focus on high-risk groups and lack quantitative information, hindering assessment of zoonotic transmission risk for the general population. Here, we collected data on human-animal contacts nationwide in France in 2025 using online surveys, fitted a series of statistical regression models to estimate the number and determinants of human-animal contacts, and produced relevant contact matrices. Out of 7,815 participants, 68.3% reported have contact on a given day. Most contacts occurred with pets (87.1%), although contacts with a diversity of farm animals were also reported. Animal touching occurred mainly at home with pets, similarly for all age groups, while an increased number of contacts occurred in occupational settings, particularly for those working in the animal health, conservation, training and breeding sectors. Contacts were 1.7 and 3.9 times higher in the occupational group compared with the non-occupational group, for cats and dogs respectively, with the non-occupational group touching one animal or less on a given day. Regarding farm animals, the number of contacts peaked for adults working with domestic ruminants (median range 5.5-22.2), whilst most non-occupational contacts concerned poultry. We illustrate that large-scale data collection on human-animal contacts from the general population can improve zoonotic transmission risk assessment, and provides a benchmark to investigate further specific subgroups or socio-cultural settings.

</details>

## Infectious diseases

Nothing notable this time.

## Public and global health

### [Hypertensive disorders of pregnancy and adverse maternal and offspring outcomes: A population-based cohort in five African and Asian countries](https://www.medrxiv.org/content/10.64898/2026.12.10.26370155v1)
*Ali, N. B.; Jadaun, A. S.; Kaluba, L. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.10.26370155 v1 · relevance 0.05

- **In one sentence**: A multi-country population-based cohort of 15,734 pregnant women in India, Pakistan, Ghana, Kenya and Zambia estimates hypertensive disorders of pregnancy (HDP) prevalence and links HDP severity and early vs late preeclampsia onset to maternal and offspring outcomes.
- **In plain words**: Blood pressure problems during pregnancy are a major cause of illness and death for mothers and babies, but little data exists from poorer countries. This study followed pregnant women in five African and Asian countries and tracked how often these conditions occurred and what happened to mothers and babies afterward. Risks rose with severity, and the highest risks were seen with severe preeclampsia, especially when it started early in pregnancy.
- **Why it matters**: The study adds data from low- and middle-income settings, where such evidence is limited, and reports that prevalence differed widely between sites (4.5% in North India to 20.4% in Zambia). It suggests that identifying high-risk pregnancies and slowing disease progression could matter, though the paper itself only describes associations and does not test whether such interventions improve outcomes.
- **Background needed**: - Hypertensive disorders of pregnancy (HDP): high blood pressure arising in pregnancy, including chronic hypertension (present before pregnancy), gestational hypertension (new after about 20 weeks), and preeclampsia (high blood pressure plus signs of organ stress, often protein in urine).
- Severe features: warning signs of serious organ involvement in preeclampsia.
- Preterm birth: birth before 37 weeks; low birth weight and small for gestational age describe babies who are small at birth.
- Stillbirth: baby dies before birth; perinatal and neonatal death: deaths around birth and in the first 28 days.
- Relative risk (RR): how many times more likely an outcome is in one group versus another; a value of 1 means no difference.
- Cohort study: follows a group over time to see who develops outcomes; it shows association, not proof of cause. · level: intermediate

<details><summary>Original abstract</summary>

Importance: Hypertensive disorders of pregnancy (HDP) are a leading cause of maternal and perinatal morbidity. However, evidence on HDP burden, severity, and timing of onset in low- and middle-income countries (LMICs) is limited. Objective: To estimate the prevalence of HDP and assess associations of HDP severity subtypes and timing of onset with adverse maternal and offspring outcomes in sub-Saharan Africa and South Asia. Design, Setting and Participants: Population-based cohort study of 15,734 pregnant women enrolled <20 weeks' gestation from sites in India, Pakistan, Ghana, Kenya, and Zambia. Exposures: HDP severity subtypes (chronic hypertension, gestational hypertension, preeclampsia with and without severe features) and timing of onset of preeclampsia (early onset (<34 weeks) and late onset ([&ge;]34 weeks)). Main Outcomes and Measures: Maternal outcomes were cesarean delivery, postpartum hemorrhage, anemia, and depression. Offspring outcomes were preterm birth, low birth weight, small for gestational age, stillbirth, and perinatal and neonatal death. Associations were estimated using multivariable-adjusted regression models. Results: The prevalence of any HDP varied substantially across sites, from 4.5% in North India to 20.4% in Zambia. The risks of adverse maternal and perinatal outcomes increased with HDP severity and were highest for preeclampsia with severe features. Compared to no HDP, preeclampsia with severe features was associated nearly all adverse outcomes, including a greater risk of postpartum hemorrhage [RR: 1.89 (95% CI: 1.35, 2.63)], stillbirth [RR: 4.75 (95% CI: 2.56, 8.78)], perinatal mortality [RR: 3.92 (95% CI: 2.70, 5.68] and neonatal mortality [RR: 3.04 (95% CI: 2.10, 4.39)]. The absolute risk of perinatal mortality was 38.5% for early-onset preeclampsia compared with 6.0% with late-onset preeclampsia [RR: 6.36 (95% CI: 3.06, 13.23)]; with stronger magnitude in African [RR: 10.02 (95% CI: 5.06, 19.82)] as compared to Asian sites [RR: 2.64 (95% CI: 1.06, 6.62)]. Conclusions: In this multi-country population-based cohort study, HDP prevalence varied across settings, and all HDP subtypes were associated with adverse maternal and perinatal outcomes, particularly severe and early-onset preeclampsia. Public health approaches to prevent HDPs, identify high-risk pregnancies, slow disease progression, and strengthen care may improve maternal and offspring outcomes.

</details>

### [Provider costs of BPaL/L for Drug-resistant tuberculosis in South Africa: estimates for primary health care versus hospital-based care](https://www.medrxiv.org/content/10.64898/2026.12.09.26370107v1)
*Modiba, K.; Hirasen, K.; Howell, P. et al.* · `health economics` · medRxiv doi:10.64898/2026.12.09.26370107 v1 · relevance 0.03

- **In one sentence**: A costing study estimating public-provider cost per patient completing the 6-month BPaL/L regimen for drug-resistant TB in South Africa, comparing primary health care outpatient care, TB focal-point outpatient care, and hospital-to-outpatient transfer pathways, using normative (guideline-based) and positive (routine-practice) approaches.
- **In plain words**: South Africa changed its treatment guidelines in 2023 for drug-resistant tuberculosis, moving to a shorter six-month regimen of four medicines. This study estimates how much it costs the public health system to treat one patient through that regimen, depending on whether care happens at a local clinic or starts in hospital. The authors found that clinic-based outpatient care was the cheapest option, at about $1,801 per patient under the guideline-based estimate and $1,543 under the routine-practice estimate.
- **Why it matters**: Budgets and resource planning for drug-resistant TB depend on knowing what each care route costs, and the study shows the cost gap between clinic and hospital pathways. The authors also note that differences between guideline-based and observed costs point to gaps in routine care data, which matters for anyone planning health spending in similar settings.
- **Background needed**: - Tuberculosis (TB) is a bacterial lung infection; drug-resistant TB does not respond to the standard first-line medicines and needs longer, costlier treatment.
- Rifampicin-resistant TB (RR-TB), multidrug-resistant (MDR) and pre-extensive drug-resistant (pre-XDR) TB are categories of drug resistance covered by the guidelines.
- BPaL/L is a six-month regimen of bedaquiline, pretomanid, linezolid and levofloxacin.
- Provider cost means the cost to the health provider (staff, drugs, tests, overheads, equipment), not the patient's own costs.
- A "normative" costing uses what guidelines say should happen; a "positive" costing uses what actually happens in routine practice.
- A TB focal point is a designated TB treatment site, typically in a hospital or facility, distinct from a primary health care (PHC) clinic.
- Costs are reported in US dollars; the text gives no exchange rate or year of prices. · level: intermediate

<details><summary>Original abstract</summary>

In 2023, South Africa implemented the Rifampicin-resistant Tuberculosis (RR-TB) clinical guidelines for the treatment of RR, multi-drug resistance (MDR), and pre-extensive drug resistance Tuberculosis (XDR-TB) replacing longer regimens with a 6-month BPaL/L regimen (bedaquiline, pretomanid, linezolid, and levofloxacin). To better inform budgeting and resource allocation for drug-resistant TB (DR-TB) under the new clinical guidelines, we set out to estimate the average provider cost per client completing BPaL/L under two care pathways: 1) as an outpatient at a primary healthcare (PHC) facility or a hospital's TB focal point; and 2) inpatient initiation at a hospital followed by outpatient treatment continuation at PHC or at a TB focal point. Costs were estimated from a public-provider perspective using a normative (i.e. guideline-based) and, where feasible, a positive (i.e. observed routine-practice) costing approach. Resource use data were collected from the RR-TB clinical guidelines, the national electronic DR-TB register (EDRWeb), and stakeholder interviews, while cost data was collected from public sector salaries and health product price lists. Average cost per treatment pathway was disaggregated according to TB treatment service delivery components (staff, drugs, TB diagnostic tests, other laboratory tests, radiology, electrocardiogram test, overheads, and equipment) and expressed in USD currency. Using the normative approach, the average treatment cost per PHC outpatient was estimated at $1,801, compared to $1,543 under the positive approach. Drugs and staff were key cost drivers, contributing 36% and 34%, respectively, under the normative approach, and 43% and 39% under the positive approach. For outpatients receiving treatment at TB focal points, average cost per client was estimated at $2,074 normatively. Treatment cost per hospitalised patient transferred to a TB focal point to continue treatment as outpatient was $4,361 normatively and $4,112 for PHC transfer. Our analysis consistently indicates lower provider-cost estimates for PHC-based outpatient care compared to outpatient care at the TB focal point and inpatient-to-outpatient treatment continuation at PHC. Differences between guideline-based and implementation-based costing highlighted gaps in routine care data.

</details>

## Psychiatry and neurology

### [Determinants of quality of life in patients with well-controlled epilepsy: disutilities of antiseizure medications versus seizures](https://www.medrxiv.org/content/10.64898/2026.12.09.26370076v1)
*Kim, A. S.; Diora, S.; Rudy, G. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.09.26370076 v1 · relevance 0.07

- **In one sentence**: A survey of 336 seizure-free epilepsy patients and caregivers using time trade-off questions to compare the quality-of-life cost of occasional seizures against the cost of taking antiseizure medications.
- **In plain words**: People with epilepsy who have been seizure-free for a long time sometimes wonder whether they can safely stop their daily seizure medicines to reduce the burden of treatment. This study asked 336 patients (or their caregivers) to rate, in years of perfect health, how bad four hypothetical situations were: with or without occasional seizures and driving limits, and with or without taking medication. Seizures were rated as clearly worse than the medicines, though answers varied a lot from person to person.
- **Why it matters**: The results are meant to feed into decision models that weigh the benefits and harms of stopping medication (deprescribing) for different groups of patients. Because the study relies on hypothetical ratings from a single survey, its findings describe how patients perceive these trade-offs rather than what happens clinically.
- **Background needed**: - Epilepsy: a long-term brain condition causing recurrent seizures; antiseizure medications (ASMs) aim to prevent them.
- Deprescribing: deliberately reducing or stopping a medicine, weighed against the risk of the condition returning.
- Quality of life (QALY-style measure): time trade-off asks how many years of perfect health someone would give up to avoid a given health state; a score of 10 means no loss and 0 means the worst possible state.
- Generalized linear model: a statistical method used to find which factors (such as age) are linked to the ratings.
- Median and interquartile range (IQR): the middle value and the spread of the middle half of answers, used because answers are skewed.
- Confidence interval (CI): a range that likely contains the true average effect. · level: intermediate

<details><summary>Original abstract</summary>

Objective: Antiseizure medications (ASMs) have pros and cons. Following a prolonged period of seizure-freedom, low-risk patients may consider discontinuing ASMs to reduce treatment burden. Rational decision-making requires weighing the magnitude of risks and benefits. We measured the impact of seizures versus ASMs on quality of life and how this varied across patients. Methods: We surveyed patients with epilepsy (or caregivers) who were 18+ years old and 1+ year seizure free. We measured the impact on quality of life by administering four time trade-off questions, one for each combination of +/- occasional seizures with driving restrictions and +/- ASMs. We asked: "How many years in perfect health would be equal to 10 years in this health state?" Responses could range from 0 (worst possible) to 10 (best possible). Analyses included generalized linear models with log link. Results: There were 336 respondents. The median patient age was 42 (interquartile range [IQR] 29-61), the median years seizure-free was 3.3 (2.0-7.1), and 181 (54%) females. Median (IQR) responses were: 10.0 (IQR 9.0-10.0) for the state with neither seizures nor ASMs, 10.0 (IQR 8.0-10.0) for only ASMs, 7.0 (IQR 5.0-9.0) for only seizures, and 5.0 (IQR 3.0-8.0) for both seizures and ASMs. Seizures reduced mean responses by 2.9 years (95% confidence interval [CI] 2.6-3.1). ASMs reduced mean responses and 0.4 years (95% CI 0.3-0.5). Considerable variation existed (ASM effects ranged from -10.0 to +10.0: seizure effects ranged from -10.0 to +7.0). Older age and desire to maximize medical care were associated with less ASM-related detriment to quality of life (p<0.05). The strongest predictors of seizure-related detriment were differences between survey sites (p<0.05). Significance: Seizures were rated worse than ASMs, though considerable heterogeneity existed. These results will inform future decision analytic modeling quantifying the benefit or harm of deprescribing in different populations.

</details>

### [Depressive symptoms and brooding shape sleep links with amyloid and cognition](https://www.medrxiv.org/content/10.64898/2026.12.11.26370226v1)
*Montagne, B.; Marchant, N. L.; Leyrit, J. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370226 v1 · relevance 0.06

- **In one sentence**: In 90 older adults (Age-Well study), subclinical depressive symptoms and ruminative brooding, but not anxiety, moderated links between sleep measures and amyloid burden, gray matter, and cognition, with worry showing a separate pattern.
- **In plain words**: This study asks whether mood and repetitive thinking change how poor sleep relates to early Alzheimer's warning signs in older adults. Researchers measured sleep with overnight recordings, brain amyloid with a PET scan, brain volume with MRI, and thinking skills with tests, in 90 participants. They found that poorer sleep went with more amyloid and worse executive function mainly in people with mild depressive symptoms or higher brooding.
- **Why it matters**: Sleep is being studied as a possibly changeable risk factor for Alzheimer's disease, and this suggests mood and thought patterns may decide which people are most affected. The sample is small and the design is observational, so the findings are associations that would need replication before informing prevention.
- **Background needed**: - Alzheimer's disease involves amyloid, a protein that builds up in the brain years before symptoms.
- Polysomnography is an overnight sleep study measuring brain waves, breathing and movement.
- REM sleep is the dream-associated sleep stage; sleep fragmentation means frequent interruptions.
- A moderation analysis asks whether the link between two things (sleep and amyloid) differs depending on a third factor (mood).
- Brooding is passive, repetitive focus on one's distress; worry is repetitive thinking about future problems.
- Amyloid PET uses a radioactive tracer to image amyloid; MRI measures gray matter volume.
- The Geriatric Depression Scale and State-Trait Anxiety Inventory are questionnaires for mood and anxiety symptoms. · level: research-level

<details><summary>Original abstract</summary>

Objective: Sleep alterations may constitute a modifiable risk factor for Alzheimer's disease (AD), but their associations with early disease biomarkers are heterogeneous. We investigated whether subclinical depressive and anxiety symptoms and repetitive negative thinking (RNT, including brooding and worry) moderate these associations. Methods: Ninety participants (69.1{+/-}3.4 years; 62 women) from the Age-Well study underwent cognitive and psychoaffective assessments, polysomnography, MRI, and Florbetapir-PET. Multiple linear regressions examined whether psychoaffective symptoms (Geriatric Depression Scale, State-Trait Anxiety Inventory) and RNT (Rumination Response Scale-brooding score, Penn State Worry Questionnaire) moderated the associations between sleep and AD biomarkers (gray matter volume and amyloid burden in AD-vulnerable regions) or cognition (including changes in cognitive function over a mean follow-up of 4.6 years in a subsample of 63 participants). Results: Poorer sleep (e.g., shorter sleep duration, lower sleep efficiency, greater sleep fragmentation, lower rapid eye movement [REM] sleep proportion) was associated with greater amyloid deposition and decline in executive functioning, only in participants with depressive symptoms or higher brooding levels (all interactions p<.05). A distinct, more isolated pattern emerged for worry: at higher levels of worry, greater REM sleep theta power was associated with poorer baseline attention/processing speed, while more frequent awakenings were associated with a more favorable cognitive trajectory (both interactions p<.04). Anxiety symptoms did not moderate sleep-brain or sleep-cognition associations. Interpretation: Mild depressive symptoms and higher ruminative brooding shape the associations between poor sleep, brain health, and cognition. These findings may inform future prevention interventions and help identify individuals at higher AD risk.

</details>

## Oncology

### [Genomic-Informed Risk Stratification in T-Cell Lymphoma: Methodological Lessons from an Exploratory Analysis](https://www.medrxiv.org/content/10.64898/2026.12.10.26370159v1)
*Zbysinski, T. J.; Islam, N.; Haverkos, B.* · `oncology` · medRxiv doi:10.64898/2026.12.10.26370159 v1 · relevance 0.04

- **In one sentence**: A small exploratory reanalysis of 65 patients with peripheral T-cell lymphoma tests whether gene-mutation profiles, rather than standard clinical scores, can sort patients by progression-free survival, with TP53 and TET3 alterations flagged as adverse.
- **In plain words**: Peripheral T-cell lymphoma is an aggressive blood cancer whose standard clinical scoring systems often fail to predict how patients will do. This paper reanalyzed a public set of 65 patients whose tumors were genetically sequenced at diagnosis, and looked for gene changes linked to how long patients stayed free of disease progression. The authors sorted patients into favorable, intermediate, and adverse groups based on those changes.
- **Why it matters**: Standard scores such as the IPI and PIT did not separate these patients' outcomes in this cohort, so a genomic approach is worth examining as a possible alternative. The authors themselves present it as a methods template, not a usable clinical tool, since the same patients were used to build and test the model and no outside validation was done.
- **Background needed**: - Peripheral T-cell lymphoma (PTCL): a group of uncommon, aggressive cancers of immune T-cells, with several subtypes.
- Prognostic index: a score built from clinical features (such as age or disease stage) to estimate a patient's outlook.
- IPI and PIT: two such scores; IPI is a general lymphoma index and PIT is designed for T-cell lymphoma.
- Genomic sequencing (MSK-IMPACT): reading selected cancer genes in a tumor sample to find mutations.
- TP53 and TET3: genes whose changes were flagged as linked to worse outcome here.
- Cox regression: a statistical method that estimates how factors affect the time until an event, such as progression.
- Hazard ratio (HR): a multiplier for risk; 1.72 means roughly 72% higher hazard of progression in the flagged group.
- Bootstrap and ridge penalty: resampling and regularization techniques used to stabilize estimates with small samples.
- Progression-free survival (PFS): time from treatment until the disease worsens or the patient dies.
- Imputation: estimating missing data values from other information.
- Overfitting caveat: results derived and tested in the same small group may not hold in new patients. · level: research-level

<details><summary>Original abstract</summary>

Background: Clinical prognostic indices such as the International Prognostic Index (IPI) and the Prognostic Index for T-cell lymphoma (PIT) discriminate poorly in peripheral T-cell lymphoma (PTCL), and subtype-specific models are limited by small samples. Methods: We reanalyzed a publicly available PTCL cohort from cBioPortal, restricted to 65 prospectively enrolled patients with MSK-IMPACT sequencing at diagnosis. Clinical and genomic features were screened with univariable Cox regression (P < .20) and entered into a subtype-adjusted, ridge-penalized Cox model with 1,000 fractional random-weight bootstrap replicates. Alterations whose 80% CI excluded 1 were labeled adverse or favorable, and a simple rule assigned patients to Favorable, Intermediate, or Adverse groups. Missing IPI and PIT inputs were imputed with a Super Learner-based approach. Results: TP53 (HR, 1.72; 80% CI, 1.33-2.08) and TET3 alterations were adverse, and no favorable alterations were identified. Ten patients were classified as Adverse (median progression-free survival [PFS], 5.20 months) and 55 as Intermediate (35.40 months; log-rank P < .001). Neither IPI nor PIT separated PFS (P = .24 and .86). Conclusions: Interpretable, subtype-agnostic genomic risk stratification is feasible in PTCL. This exploratory analysis, derived and evaluated in the same cohort, is intended as a replicable methods template and requires external validation in larger cohorts.

</details>

## Health informatics and medical AI

Nothing notable this time.

## Econometrics and applied economics

### [A Covariance Structure Approach to Identification and Estimation in Short Linear Panel Regressions with Dynamics, Endogeneity, and Interactive Fixed Effects](https://arxiv.org/abs/2612.21272)
*Kazuhiko Hayakawa, Takashi Yamagata* · `econ.EM` · arXiv:2612.21272v1 · relevance 0.13

- **In one sentence**: The paper shows that the structural parameters of short linear panel regressions with lagged dependence, endogenous regressors, and interactive fixed effects are locally identified from second-moment (variance and covariance) restrictions alone, and proposes a quasi-maximum likelihood estimator built on those restrictions.
- **In plain words**: The paper studies how to estimate cause-and-effect relationships from data that track the same units over only a few time periods, when those units are affected by hidden shared shocks and by their own past values. The authors show that the key parameters can be recovered from the variances and covariances of the observed variables, without needing outside instruments. They also find that some covariance-related parameters for the most recent periods cannot be identified, and they fix this with a reparametrization (a change in how the parameters are defined).
- **Why it matters**: Short panels with hidden shocks and endogeneity are common in applied economics, and finding an estimator that avoids hunting for valid instruments could be useful to applied researchers. The claim is limited to local identification and asymptotic properties, supported in the text only by Monte Carlo simulations, so its practical value depends on how well those results carry over to real data.
- **Background needed**: - Panel data: repeated observations of the same individuals or firms over time.
- Short panel: few time periods relative to the number of units.
- Endogeneity: a regressor is correlated with the error term, so ordinary regression is biased.
- Interactive fixed effects: unobserved shocks whose effects vary across units and over time, more general than standard fixed effects.
- Instrumental variables (IV) and GMM: standard estimation methods that rely on instruments or moment conditions.
- Local identification: parameters are uniquely pinned down by the data in a neighbourhood of the true values.
- Quasi-maximum likelihood: a likelihood-based estimator that may use a possibly misspecified distribution while remaining consistent.
- Second moments: variances and covariances of variables. · level: research-level

<details><summary>Original abstract</summary>

We study identification and estimation in short linear panel regression models that allow for dynamics, endogenous regressors, and interactive fixed effects. We show that the structural parameters are locally identified using only second-moment information on the dependent and explanatory variables, even in the presence of endogeneity. Our approach is based on the covariance structure of the observed variables, and neither identification nor estimation requires instruments to be selected or constructed. Instead, the restrictions on the variances and covariances of the dependent and explanatory variables are used jointly, including the restriction that the regressors are uncorrelated with future innovations, which underlies IV and GMM estimators. We also show that the parameters that determine the covariances between the regressors and the error term in the last few periods are not identified, and we resolve this problem by an innocuous reparametrization. Building on this identification result, we propose a quasi-maximum likelihood estimator that exploits these second-moment restrictions and derive its asymptotic properties. Monte Carlo simulations illustrate the finite-sample performance of the proposed approach.

</details>

### [ssiv: Shift-Share Instrumental Variables in Python](https://arxiv.org/abs/2612.20221)
*Serik Iskakov* · `econ.EM` · arXiv:2612.20221v1 · relevance 0.09

- **In one sentence**: The paper presents ssiv, an open-source Python package that implements exposure-robust inference, Rotemberg weights, share-as-instrument estimators, and the diagnostic checklists of Borusyak, Hull and Jaravel for shift-share (Bartik) instrumental variable designs.
- **In plain words**: Researchers often estimate the effect of a local shock, such as a factory closing or a trade surge, by combining national industry shocks with how exposed each region was to them. This paper describes a free Python software package that carries out the statistical checks and estimates for this kind of design, which previously were spread across several R and Stata packages. The authors check the package against 211 published numbers, and 210 match to the printed precision; the one remaining value differs by 0.05 in its last digit.
- **Why it matters**: Shift-share designs are widely used in applied economics, so a single tool that gathers the recommended checks in one language may make the recommended practices easier to follow. The text does not show how widely the package has been adopted, so its practical reach is unclear.
- **Background needed**: - Instrumental variables: using a source of variation that is unrelated to other causes to isolate a cause-and-effect link.
- Shift-share (Bartik) instrument: national sector shocks weighted by each region's past sector mix (its exposure shares).
- Standard errors: estimates of how uncertain a result is; the paper argues conventional ones are too small for these designs.
- Rotemberg weights: numbers showing which sectors drive an estimate, used as a diagnostic.
- Balance tests: checks that the shocks or shares are unrelated to pre-existing regional traits.
- Validation against published results: re-running earlier published numbers to confirm the software reproduces them. · level: intermediate

<details><summary>Original abstract</summary>

Shift-share (Bartik) instruments combine sector-level shocks with regional exposure shares. Recent econometric work has shown that such instruments can identify causal effects in two different ways, through many as-good-as-random shocks or through exogenous shares, that conventional standard errors are too small, and that each route comes with its own diagnostics; Borusyak, Hull and Jaravel (2025) condense these results into two practical checklists. The tools that implement them are spread over several R and Stata packages. This paper describes ssiv, an open-source Python package that implements exposure-robust AKM and AKM0 inference, shock-level estimation, Rotemberg weights, estimators that use the shares as instruments, and the balance tests and shock summaries of both checklists, with formula syntax, absorbed fixed effects and publication tables. We validate the package against 211 numbers published with ShiftShareSE, ssaggregate, Goldsmith-Pinkham, Sorkin and Swift (2020) and Borusyak, Hull and Jaravel (2022): 210 agree to the printed precision, and the remaining one differs by 0.05 in its last digit. On the Autor, Dorn and Hanson (2013) data, both checklists take about forty lines of Python and run in a few seconds.

</details>

## Economic theory

### [Joint Mechanism and Information Design: Information, Incentives, and Economic Coordination](https://arxiv.org/abs/2612.19578)
*Guoqiang Tian* · `econ.TH` · arXiv:2612.19578v1 · relevance 0.16

- **In one sentence**: A theoretical paper that jointly designs mechanisms and information structures under hidden information, hidden actions, partial verification, and disclosure, deriving a revelation principle, incentive characterizations, and linear-programming results for finite disclosure.
- **In plain words**: This paper studies how institutions should decide both who gets what and what information is gathered, verified, and shared, when people hold private knowledge and can act unobserved. The authors work through several settings (screening, hidden effort, partial checking, and choosing what to disclose) and ask which classic results still hold when these pieces are designed together. They report a revelation principle, conditions for incentive compatibility, and some claims about when different institutional tools can replace one another.
- **Why it matters**: The text claims that information design and mechanism design have been studied separately and that designing them jointly changes some established conclusions, with applications suggested for AI oversight, fund ratings, and procurement. The abstract gives no empirical tests or numerical results, so how far these applications hold up is unclear from the text alone.
- **Background needed**: - Mechanism design: setting rules (contracts, auctions, procedures) so that people with private information choose to report it truthfully.
- Information design: choosing what information is produced, verified, or disclosed to influence others' decisions.
- Revelation principle: a standard result that any outcome achievable by a complex scheme can be achieved by one where agents honestly report their information.
- Hidden information vs. hidden actions: others cannot see what you know (screening) versus what you do (effort).
- Partial verification: an authority can check some claims but not all.
- Linear programming: a method for optimizing a linear objective under linear constraints; the paper says finite disclosure keeps this structure.
- Hayek, Hurwicz, Coase, Williamson: economists on knowledge use in markets, mechanism design, firm boundaries, and transaction costs. · level: research-level

<details><summary>Original abstract</summary>

Economic coordination involves three interdependent dimensions: knowledge, incentives, and economic organization. Integrating insights from Hayek, Hurwicz, Coase, and Williamson, we study joint mechanism and information design with hidden information, screening, hidden actions, private learning, partial verification, endogenous information-production technology, and disclosure. Guided by structural invariance and genuine implementation, we examine which established theoretical results survive, which change and why, and what new economic relationships emerge. We establish a revelation principle and characterize joint incentives through choice obedience and global integral monotonicity. Under additional conditions, we obtain choice first-order conditions and a reporting envelope with a verification wedge; under quasilinearity and regularity, we derive verification-adjusted virtual surplus. The epistemic and incentive values of information need not coincide; institutional value ordering follows from replication of contractual information across truthful and jointly deviating paths. Information technology and disclosure share a common payoff-and-incentive valuation, but independent information production can limit the applicability of convex optimization, whereas finite conditional disclosure retains its linear-programming structure. We identify when institutional instruments can substitute for one another and when selective disclosure has independent economic value. Applications to AI oversight, fund ratings, and procurement reveal new relationships among information, implementation costs, and economic allocation. Joint design thus deepens our understanding of economic coordination and provides a theoretical foundation for more effective institutions.

</details>

### [Optimal Decision Making with Rational Inattention Using Noisy Data](https://arxiv.org/abs/2612.19618)
*Yuan Zhao, Atah Abdi, Mark Dean et al.* · `eess.SP` · arXiv:2612.19618v1 · relevance 0.11

- **In one sentence**: The paper formulates rational inattention (costly, limited information acquisition) for decision makers who observe noisy data, derives the optimal decision strategy, and illustrates it with a stock trading example.
- **In plain words**: The paper asks how a person should make decisions when the information they can get is costly to obtain and also blurred by noise, whether from measurement errors or from data that was deliberately distorted to protect secrets. Using a stock trading example, the authors report that as the noise grows, the chance of making the correct decision falls, and the decision maker earns less. They also describe how the noise level and the cost of information can be estimated from the model.
- **Why it matters**: Real decisions often rely on imperfect data, and the paper links a formal model of limited attention to that situation, which may matter for privacy-preserving data release and for finance. The text does not show how the results compare with existing empirical evidence, so its practical reach is uncertain.
- **Background needed**: - Rational inattention: a theory (from Christopher Sims and others) saying people choose how much information to acquire, treating attention as a costly resource.
- Noisy data: observations that differ from the true values because of errors or deliberate distortion.
- Payoff and decision strategy: the rule a decision maker uses to map what they observe into an action, chosen to maximise expected reward.
- Information cost parameter: a number expressing how expensive it is to gather or process information.
- Estimation: inferring unknown model parameters, such as noise level, from observed behaviour or data. · level: research-level

<details><summary>Original abstract</summary>

Rational inattention of decision makers to costly data and information and resources affects their optimal decision making strategies. The theory of rational inattention has found applications in several areas such as economics, finance and psychology. In this paper, we study scenarios where the available data is noisy. The noise may have been generated because of inaccuracies or errors in data collection methods, or the data may have been intentionally distorted to protect private or secret information. Here we introduce a formulation for rationally inattentive decision making when the data is noisy, and derive its optimal decision making strategy. Using a stock trading problem as an example, we demonstrate that as the noise level in the data increases, probability of correct decision decreases. This results in less payoff for the decision maker, when using noisy data. We also show how the noise level and information cost parameters can be estimated using the developed formulation. The results are useful for developing decision making strategies, when using noisy data.

</details>

## Game theory and algorithmic economics

### [LoopGT: A Discovery Loop for Game Theory Research](https://arxiv.org/abs/2612.20956)
*Chi Zhao* · `cs.GT` · arXiv:2612.20956v1 · relevance 0.20

- **In one sentence**: LoopGT is an open-source framework in which language-model agents formalise game-theory models in Lean, reproduce known results, and collect machine-checked proofs of new bounds on open questions such as the price of anarchy in congestion games and maximin-share guarantees for fair division.
- **In plain words**: This paper describes a system that uses AI agents to do game-theory research. The agents write down common mathematical models in a proof-checking language called Lean, reproduce known results, and look for open problems. The authors report 26 results with machine-checked proofs across five areas, including a bound on congestion games that matches a known lower bound for all numbers of players, and an improved fairness guarantee for three agents dividing indivisible goods.
- **Why it matters**: Machine-checked proofs give a reliable way to verify AI-generated mathematical claims, and the authors aim for a shared, growing collection of formal models and results. Whether this approach speeds up research in practice is not shown by the text alone.
- **Background needed**: - Game theory studies how rational agents make choices when outcomes depend on each other's choices.
- Price of anarchy: how much worse the outcome of selfish behaviour can be compared with the best coordinated outcome.
- Congestion games: models where players sharing a resource (like a road) slow each other down.
- Maximin share (fair division): a fairness benchmark saying each of n agents should get at least what they could guarantee by splitting goods into n bundles and taking the worst one.
- Indivisible goods: items that cannot be split, such as a house or a car.
- Lean: a programming language and proof assistant that checks whether a mathematical proof is valid.
- Upper and lower bounds: a guaranteed limit from above and a showing that no better limit is possible in general. · level: research-level

<details><summary>Original abstract</summary>

We present LoopGT, an open-source framework for automated research in game theory. Many questions in game theory share a common mathematical model, and progress on one question often suggests others. LoopGT is designed to make this process cumulative. Starting from a paper or a stated question, language-model agents formalise the model in Lean, reproduce known results and survey the literature for open problems. Selected questions become formal challenges whose definitions are tested against examples and published results before proof search begins. Researchers and agents can improve bounds or settle conjectures on these challenges. Agents can also propose new claims for independent review. Lean checks the proofs, and subsequent rounds of research build on the results and models already established. As of December 2026, LoopGT has produced 26 results with Lean proofs across five areas of game theory. For symmetric k-uniform congestion games with affine costs, our upper bound on the pure price of anarchy matches the known asymptotic lower bound of 1.35188... and holds for every number of players. For three agents with additive valuations over indivisible goods, the maximin-share guarantee improves from 11/12 to 24/25. Our long-term goal is to build an open collection of formal models, theorems and research questions that researchers and agents can continue to extend.

</details>

### [The Price of Anarchy for First-Price Auctions: A Short Proof of the $1 - 1/e^{2}$ Lower Bound](https://arxiv.org/abs/2612.20236)
*Zhengbin Chen, Yaonan Jin, Pinyan Lu et al.* · `cs.GT` · arXiv:2612.20236v1 · relevance 0.19

- **In one sentence**: This note gives a substantially shorter proof of the known lower bound of 1 - 1/e^2 (about 0.8647) on the Price of Anarchy for first-price auctions, originally established by Jin and Lu (JACM'23).
- **In plain words**: The paper is about auctions where each bidder pays what they bid, and how well such auctions perform when bidders act selfishly rather than cooperatively. A known result says that, in the worst case, the outcome reaches at least about 86.5% of the best possible value. This note does not change that number; it gives a much shorter argument for why the bound holds.
- **Why it matters**: Efficiency guarantees for auctions matter for how platforms like ad exchanges are designed, so a simpler proof of a known bound can make the result easier to check and teach. The text itself does not discuss applications, so this is an inference rather than a claim made by the authors.
- **Background needed**: - Price of Anarchy: the ratio between the value of the outcome when self-interested players reach an equilibrium and the best achievable value; closer to 1 means less loss from selfishness.
- First-price auction: the highest bidder wins the item and pays their own bid.
- Equilibrium (Nash-style): a state where no bidder gains by unilaterally changing their bid.
- Lower bound: a guarantee that the ratio is never worse than a stated value; here 1 - 1/e^2 ≈ 0.8647.
- The result being shortened comes from Jin and Lu's 2023 journal paper, which the text cites but does not describe. · level: research-level

<details><summary>Original abstract</summary>

Jin and Lu (JACM'23) established that the Price of Anarchy (PoA) for first-price auctions is $1 - 1/e^{2} \approx 0.8647$. This note presents a substantially shorter proof of the lower bound.

</details>

## Mathematical finance

### [An Analytical Smile-Based Approximation to Volatility Swaps under Local Volatility](https://arxiv.org/abs/2612.21867)
*Frido Rolloos* · `q-fin.PR` · arXiv:2612.21867v1 · relevance 0.09

- **In one sentence**: The paper refines the Rolloos–Arslan zero-vanna approximation for the fair volatility swap strike under local volatility, deriving a first-order-in-maturity correction expressed only through at-the-money implied volatility, slope and curvature, and tests it with Monte Carlo simulations on quadratic smiles.
- **In plain words**: Volatility swaps are contracts that pay based on how much a stock's price bounces around, and pricing them fairly requires a model of how option prices vary across strikes. This note takes an existing shortcut formula for that fair price and works out an analytical correction for it, using only a few summary features of the option "smile" (the pattern of implied volatilities across strikes). In simulations with skew-like smiles at one and three months to expiry, adding the correction removed most of the shortcut's error.
- **Why it matters**: Volatility swaps are a standard tool for trading and hedging volatility, so faster and more accurate pricing has practical value. The paper also states a bound for local-stochastic volatility models, a broader class of models used in practice, but the text gives no broader claims beyond these.
- **Background needed**: - Implied volatility: the volatility level that, plugged into the standard option formula, reproduces a market option price.
- Smile/skew: how implied volatility changes with strike; slope and curvature describe its tilt and bend near the money.
- Volatility swap: a contract paying the realised volatility of an asset against a fixed strike; the "fair strike" is the value that makes the contract worth zero at start.
- Local volatility model: a model where volatility depends on the asset price and time, fitted to match all vanilla option prices.
- Vanna: sensitivity of an option's value to joint changes in price and volatility; a "zero-vanna" approximation sets this effect to zero.
- Local-stochastic volatility: a model combining local volatility with its own random volatility factor.
- First order in maturity: an approximation accurate when time to expiry is short.
- Monte Carlo experiment: simulating many random price paths to estimate a quantity numerically. · level: research-level

<details><summary>Original abstract</summary>

This note analyses the Rolloos--Arslan zero-vanna approximation to the fair volatility swap strike in local volatility models for short times to maturity. To first order in maturity, the difference between the zero-vanna implied volatility and the fair volatility strike is expressed analytically in terms of the at-the-money implied volatility level, slope and curvature only, with no reference to the local volatility function. Monte Carlo experiments with quadratic local volatility smiles that mimic an equity skew, at maturities of one and three months, show that adding this correction to the zero-vanna implied volatility removes most of the approximation error. We further show that, to first order in maturity, the local volatility strike is an upper bound for the strike in local-stochastic volatility models that reproduce the same vanilla prices.

</details>

### [Fourier-cosine Tensor Trains for Density Recovery and Expectation Calculation](https://arxiv.org/abs/2609.06214)
*Auke Schaap, Fang Fang* · `math.NA` · arXiv:2609.06214v2 · relevance 0.06

- **In one sentence**: The paper extends the Fourier-cosine (COS) density and expectation method to high dimensions using tensor-train compression, including a variant that compresses characteristic-function samples and a reduction of basket-style aggregate expectations to one dimension.
- **In plain words**: The paper tackles a computing problem: finding the probability distribution, or the average value of a payoff, of a quantity that depends on many random variables at once, where the cost of standard methods explodes as the number of variables grows. The authors use a compact "tensor-train" format to store and compute with the relevant arrays, and they report that their main variant stays accurate with up to 150 variables for one test model and 100 for another, within a 30-minute offline budget on a laptop.
- **Why it matters**: Pricing options on baskets of many assets and modelling many-factor risks are common in finance, so a method whose cost grows roughly linearly with dimension would be practically useful. The text reports experiments only under geometric Brownian motion and variance gamma models, so how well it transfers to other models is not shown here.
- **Background needed**: - Characteristic function: a function that fully describes a probability distribution, and from which densities and expectations can be recovered.
- Fourier-cosine (COS) method: a numerical technique that approximates a density or expectation by expanding it in cosine waves, using the characteristic function.
- Curse of dimensionality: the problem that computational cost grows exponentially as the number of variables increases.
- Tensor train (TT): a way of storing a high-dimensional array as a chain of small matrices, keeping storage and computation roughly linear in the number of dimensions.
- Basket option: a derivative whose payoff depends on a weighted sum of several underlying assets.
- Geometric Brownian motion and variance gamma: standard stochastic models of asset prices. · level: research-level

<details><summary>Original abstract</summary>

The Fourier-cosine (COS) method of Fang and Oosterlee (2008) recovers densities and computes expectations semi-analytically from characteristic functions (ch.f.s). In higher dimensions, both expansion synthesis and COS coefficient-tensor construction scale exponentially with dimension. We address this curse of dimensionality with two tensor-train (TT) methods. A straightforward TT decomposition of the COS coefficient tensor gives COS-TT, which removes the exponential cost of online synthesis but not of offline decomposition. Our main contribution, COS-TT-CHF, instead compresses a ch.f. sample tensor and maps it to the original Fourier--cosine coefficient tensor through an alternative COS representation. Apart from the model-dependent cost of one ch.f. evaluation, both offline and online costs scale linearly with dimension, while error grows only algebraically. COS-TT-CHF introduces two additional errors: frequency-domain truncation and discretization errors. Both are controlled by parameter-selection rules from theoretical error analysis. We further propose an approach for expectations of nonseparable functions of additive scalar aggregates by computing the ch.f.s of the aggregates using tensorized COS methods, reducing the original multidimensional problem to a one-dimensional COS calculation. Closed-form formulas are derived for the TT-contraction integrals arising when the aggregate is a weighted sum, as in European basket option pricing. Experiments under geometric Brownian motion (GBM) and variance gamma (VG) show that, with the parameter-selection rules, COS-TT-CHF remains accurate through 150 dimensions for GBM and 100 for VG within a 30-minute offline computation budget on a laptop. As a by-product, our Fourier-cosine TT constructions yield cosine-basis functional TTs (FTTs) under weaker assumptions than in spectral FTT literature.

</details>

## Financial markets

### [Implementing Topological Data Analysis to Optimize Forecasting of Short-Horizon Volatility in High Frequency Cryptocurrency Markets](https://arxiv.org/abs/2612.19077)
*Matt Koffman* · `q-fin.ST` · arXiv:2612.19077v1 · relevance 0.09

- **In one sentence**: The paper adds twelve persistent-homology summary features from one-minute BTC/USDT and ETH/USDT return point clouds to HAR-RV (linear) and XGBoost (nonlinear) realized-volatility forecasts, and reports a residual QLIKE gain of 3.2 to 5.9 percent after controlling for a finer-frequency confound.
- **In plain words**: The paper asks whether a branch of geometry called topological data analysis can help predict how much bitcoin and ether prices will swing over the next short stretch of time. The authors turn recent price movements into shapes, summarize those shapes with twelve numbers, and feed them into standard forecasting models. They find that about half of the apparent gain comes from the topology features simply using finer-grained price data, but a smaller gain remains, mostly during turbulent market periods.
- **Why it matters**: Volatility forecasting matters for risk management and trading in crypto markets, and the paper is careful to separate a likely artifact from a real effect, which makes its modest claim more credible. It is a single study on two assets over 2020 to 2023, so its usefulness beyond this setting is not established by the text.
- **Background needed**: - Volatility: how much an asset's price fluctuates; realized volatility is measured from high-frequency price changes.
- Forecasting with models: HAR-RV is a standard linear model for realized volatility; XGBoost is a nonlinear machine-learning method built from decision trees.
- Topological data analysis and persistent homology: a way to describe the shape of a cloud of data points, tracking features such as loops and clusters across scales.
- Point cloud: a set of points formed by embedding a rolling window of returns into a higher-dimensional space.
- QLIKE loss: a standard score for volatility forecast errors; lower is better.
- Diebold-Mariano test: a statistical test for whether one forecast is significantly more accurate than another.
- Frequency confound: the topology features used finer-grained data than the baseline, so some gain could come from that extra detail rather than from topology. · level: research-level

<details><summary>Original abstract</summary>

This paper builds upon the novel introduction of Topological Data Analysis as a feature in machine learning models used to trade equities. Specifically, we aim to improve upon current industry-standard realized-volatility models within high-frequency cryptocurrency markets. We do this by adding various topological features derived from persistent homology, in an aim to improve forecasting performance during volatile periods. Using one-minute BTC/USDT and ETH/USDT data spanning 2020-2023, we embed rolling windows of returns as point clouds, compute persistence diagrams, and extract twelve topological summary features that augment both a linear (HAR-RV) and a nonlinear (XGBoost) benchmark. We identify and correct for a frequency confound: because topological features are computed on finer-frequency returns than the baseline models observe, part of their apparent benefit is attributable to frequency information rather than topology itself. After controlling for this with a ladder of robust one-minute volatility estimators, we find that the naive six-to-fourteen percent reduction in QLIKE loss shrinks by roughly half, but a statistically decisive residual gain of 3.2 to 5.9 percent survives (Diebold-Mariano statistics between 7.6 and 9.9). This residual gain concentrates in turbulent regimes and nonlinear models, and is carried in part by a scale-invariant topological feature. We therefore provide evidence that persistent homology contributes genuine, non-redundant information for forecasting realized volatility in high-frequency cryptocurrency markets during turbulent periods, provided the frequency confound is properly controlled.

</details>

### [Corporate Bond Valuation with Machine Learning: Model Choice and Investment Performance](https://arxiv.org/abs/2612.21541)
*Kaname Imagawa* · `q-fin.ST` · arXiv:2612.21541v1 · relevance 0.07

- **In one sentence**: Compares a linear regression with four tree-based machine learning models for valuing USD investment-grade corporate bonds, and tests how well each model's valuations translate into trading-strategy returns and portfolio turnover.
- **In plain words**: The paper asks whether the choice of statistical model used to estimate what a corporate bond should be worth changes how well it explains bond spreads and how well an investment strategy built on it performs. The authors compare a simple linear regression against four tree-based machine learning models using dollar-denominated investment-grade bonds. They find that boosting-based models fit the data better, but better fit does not clearly lead to better investment results.
- **Why it matters**: The gap between statistical fit and investment performance is a useful point for anyone using machine learning to price assets or pick investments. The text does not say how strong or robust the investment results are, so the practical weight of the findings is uncertain from this summary alone.
- **Background needed**: - Corporate bond: a loan to a company that pays interest; investment-grade means the issuer is considered relatively low-risk.
- Spread: the extra yield a bond pays over a safe benchmark, used to reflect credit risk.
- Valuation model: a method that estimates a bond's fair value from its characteristics.
- Linear regression: a simple model that predicts an outcome as a weighted sum of inputs.
- Tree-based models: machine learning methods that split data into branches by rules; boosting combines many small trees in sequence.
- Similar bonds approach: picking bonds whose model-based characteristics resemble each other, rather than using the model's estimated value directly.
- Turnover: how much of a portfolio is bought and sold over time; lower turnover usually means lower trading costs. · level: research-level

<details><summary>Original abstract</summary>

This study examines how corporate bond valuation model choice affects spread explanatory power, relative valuation, and investment performance. Using USD-denominated investment-grade corporate bonds, we compare a linear regression model and four tree-based models. Boosting-based models achieve superior estimation performance, but estimation performance is not clearly associated with investment performance. Investment strategies based on similar bonds identified by trained models tend to outperform those based on model-estimated values, particularly from 2010 onward. Portfolio turnover decreases monotonically with the number of similar bonds. These findings highlight the importance of both model selection and how information from trained models is utilized.

</details>

## Signal processing

### [Correlated Rayleigh Fading Modeling and Evaluation of Near-Field XL-MIMO Systems](https://arxiv.org/abs/2612.22156)
*Mahmoud Zaher, Emil Bj\"ornson* · `eess.SP` · arXiv:2612.22156v1 · relevance 0.13

- **In one sentence**: The paper proposes a correlation-based stochastic channel model for near-field XL-MIMO links, with closed-form spatial correlation matrices for uniform planar arrays and an effective degrees-of-freedom analysis under Rayleigh fading.
- **In plain words**: Future wireless systems may use very large antenna arrays, which pushes communication into the "near-field" zone close to the array, where simple far-field assumptions break down. This paper builds a statistical model of how radio signals behave in that zone, including scattering from multiple clusters of objects and correlated shadowing that follows 3GPP standards. The authors derive formulas for how the antenna elements are correlated, which are cheap to compute, and analyze the effective degrees of freedom.
- **Why it matters**: Accurate channel models are needed to test and design the large arrays that next-generation networks may rely on, and cheap closed-form expressions make system-level simulation practical. The text does not report simulation results or comparisons with measurements, so its practical impact is not yet established from this description alone.
- **Background needed**: - Antenna array: a group of antennas that work together to send and receive signals.
- MIMO (multiple-input multiple-output): using many antennas at both ends of a link to carry more data.
- XL-MIMO: an extremely large version with very many antenna elements.
- Near-field vs far-field: close to an array, wave curvature matters and the distance to each element differs; far away, waves can be treated as flat.
- Rayleigh fading: a standard statistical model of signal strength fluctuating randomly due to reflections when there is no dominant direct path.
- Spatial correlation: how similar the signals at nearby antennas are.
- Shadowing: slow signal variation caused by large obstacles; "spatially consistent" means nearby users see similar shadowing.
- 3GPP: the standards body for cellular networks.
- Degrees of freedom: roughly, the number of independent signal channels a link can support. · level: research-level

<details><summary>Original abstract</summary>

Traditional wireless communication systems have predominantly operated in the far-field region of antenna arrays. However, the deployment of extremely large multiple-input multiple-output (XL-MIMO) arrays is expected to shift future wireless communication toward the radiative near-field, which may extend over distances of several hundred meters. This transition introduces new challenges and opportunities for improving wireless network capacity. One major challenge is the absence of stochastic channel models that accurately characterize the propagation environment and enable reliable statistical performance evaluation. This issue is particularly relevant at lower carrier frequencies, where modeling the near-field channel using only a small number of propagation paths may not adequately reflect realistic propagation conditions. To address this limitation, this paper develops a novel correlation-based stochastic near-field channel model. The proposed model characterizes key spatial properties of the channel by incorporating multiple scattering clusters across both the angular and distance domains, and accounting for spatially consistent correlated shadowing in accordance with 3GPP specifications. Closed-form expressions for the spatial correlation matrix of a uniform planar array are developed, offering extremely low computational complexity and enabling efficient large-scale system-level performance evaluation, which is essential for algorithm design and optimization in XL-MIMO systems. Moreover, a theoretical analysis of the effective degrees-of-freedom is devised, showcasing the performance limits of near-field communication over a fading channel.

</details>

### [Joint Sparsity-Order and Variance Estimation from Sparse Binary Compressive Measurements via Profile Occupancy Energy Mixture (POEM)](https://arxiv.org/abs/2612.20104)
*Sahil Chauhan, Sreelakshmi K* · `eess.SP` · arXiv:2612.20104v1 · relevance 0.08

- **In one sentence**: The paper introduces POEM, an estimator that jointly recovers the sparsity order and the component variances of a sparse signal from repeated compressed measurements taken with one fixed sparse binary sensing matrix.
- **In plain words**: The paper addresses a practical problem in compressed sensing: a signal is measured in a compressed way, but the number of important components (its sparsity) and their strengths are unknown. The authors use the energy of each measurement row, which follows a mixture of chi-squared distributions, to estimate how many components matter and how strong they and the background noise are. The text reports simulation results, including an error of about 2% for 20 dB SNR and 125 observation rounds with a known-noise version of the estimator.
- **Why it matters**: Knowing the sparsity in advance is often assumed in compressed sensing, so estimating it from the measurements themselves could matter for applications where it is unknown, such as the channel and microscopy examples the paper mentions. The text does not establish how well it works outside the simulated cases, and the comparisons are described only as favourable for the tested cases.
- **Background needed**: - Compressed sensing: recovering a signal from far fewer measurements than its length, provided the signal is sparse (mostly zeros).
- Sparsity order: the number of nonzero (significant) components in the signal.
- Sparse binary sensing matrix: a measurement matrix whose entries are mostly 0 with a few 1s, so each measurement sums a small subset of signal entries.
- Row degree: the number of 1s in each row of that matrix; here it is constant.
- Orthogonal Matching Pursuit (OMP): a standard greedy algorithm for reconstructing sparse signals.
- Chi-squared distribution: the distribution of a sum of squared Gaussian values, used here for the energy of each measurement row.
- SNR (signal-to-noise ratio), in dB: a measure of signal strength relative to noise; 20 dB means signal power is 100 times noise power.
- Monte Carlo simulation: repeated random trials used to estimate performance numerically. · level: research-level

<details><summary>Original abstract</summary>

The number of measurements required to reconstruct a signal using compressed sensing is dependent on the signal's sparsity order. In many applications, the true sparsity order of the signal of interest as well as the coefficients' distribution are unknown. In this paper, we develop a method called POEM (Profile Occupancy Energy Mixture) to estimate the sparsity order of a sparse signal as well as the variances of its components from multiple measurements with the same fixed sparse binary sensing matrix (BSM) of constant row degree. The coefficients of the signal are assumed to be independent Gaussian random variables, with distinct variances for the significant and background coefficients. Then, the row energies of the measurements have a hypergeometric mixture of chi-squared distributions. The parameters of this mixture, namely, the variance of the non-zero coefficients and the variance of the background noise, as well as the sparsity order of the signal, are estimated simultaneously. An empirical equation, obtained from the results of several Monte Carlo simulations, is used to determine the number of Gaussian measurements that are required to reconstruct a signal of given dimension and sparsity order using the Orthogonal Matching Pursuit (OMP) algorithm. The error of the sparsity order estimate using the 'known noise' estimator is about 2% for 20 dB SNR and 125 observation rounds. Comparatively, other methods such as BSOE and KBSOE have lower estimation errors than Ravazzi's methods for the test cases considered in this paper. The proposed estimator is also tested on signals with time-varying sparsity, compressible DeepMIMO channel responses, and single-molecule localization microscopy (SMLM) images.

</details>

## Audio and speech

### [RepMAP: Representation-Space MAP Training for ASR-Oriented Speech Enhancement](https://arxiv.org/abs/2612.20486)
*Jiadong Zhao, Leyan Yang, Xiaobin Rong et al.* · `eess.AS` · arXiv:2612.20486v1 · relevance 0.13

- **In one sentence**: RepMAP is a maximum a posteriori training objective, defined in a frozen encoder's representation space under Gaussian assumptions, that trains speech enhancement models to produce outputs that automatic speech recognition systems transcribe more accurately.
- **In plain words**: Speech enhancement tools clean up noisy recordings, but the cleanup can introduce distortions that confuse speech recognition software. This paper proposes a new way to train these tools so the cleaned audio works better for machine transcription. The authors report that their method lowers word error rates compared with existing training approaches, with the gains holding across different enhancement designs and noise conditions.
- **Why it matters**: Speech recognition often runs on audio that has already been enhanced, so training enhancement to suit recognition directly targets a practical failure mode. The text notes that the gains were largest on recognition backends not seen during training, which suggests some transfer, though the text does not establish how broadly this holds in real deployments.
- **Background needed**: - Speech enhancement: software that removes background noise from audio.
- Automatic speech recognition (ASR): software that turns speech audio into text.
- Word error rate: the share of words transcribed wrongly; lower is better.
- Encoder representation: a learned numerical summary of audio, produced by a fixed neural network; here the encoder is frozen, meaning its weights are not updated.
- Maximum a posteriori (MAP) training: choosing the model setting that best fits the data while also following a prior expectation.
- Gaussian assumption: treating the variation in the representations as a bell-curve (normal) distribution, which makes the math tractable.
- Clean-reference supervision: training against a noise-free recording as the target. · level: research-level

<details><summary>Original abstract</summary>

Speech enhancement can introduce processing artifacts that degrade automatic speech recognition (ASR), motivating training objectives aligned with recognition performance. Existing representation matching losses rely on clean-reference supervision without explicitly modeling a prior over the enhanced representations. We propose RepMAP, a maximum a posteriori training objective defined in the representation space of a frozen encoder. Under Gaussian assumptions, RepMAP combines a clean-reference likelihood with a conditional prior centered on the representation of a partially noisy reference. Experimental results show that RepMAP reduces word error rates compared with clean-reference representation matching and other signal-domain objectives. Further analysis reveals reduced processing artifacts alongside increased residual noise. The recognition gains persist across enhancement architectures and noise conditions and are particularly pronounced on ASR backends not used during training.

</details>

### [Irodori-TTS v5 Technical Report](https://arxiv.org/abs/2612.20156)
*Chihiro Arata* · `cs.SD` · arXiv:2612.20156v1 · relevance 0.12

- **In one sentence**: Irodori-TTS v5 is an open Japanese text-to-speech model built as a flow-matching diffusion transformer over audio VAE latents, supporting voice cloning, voice design, style and inline tag control, and continuation, plus a four-step MeanFlow-distilled variant.
- **In plain words**: This report describes a new open-source model that turns written Japanese into spoken audio. It can copy a voice from a reference recording of up to two minutes, create a voice from a written description, and follow instructions about delivery style or tags placed inside the text. The authors report 95.1% reading accuracy on a Japanese kanji reading benchmark without reference audio, and they also release a faster version that produces speech in four steps.
- **Why it matters**: Open Japanese speech models with this range of controls are useful to researchers and developers working outside large companies, and the released code and weights let others check the claims. The text gives only the authors' own benchmark comparison, so how it compares with other systems in practice is not yet established.
- **Background needed**: - Text-to-speech (TTS): software that reads written text aloud.
- Diffusion / flow matching: generative methods that build output by gradually refining noise into data; here they generate compressed audio representations.
- Audio VAE latents: a compressed internal code for sound, produced by a variational autoencoder, which the model predicts instead of raw waveforms.
- Zero-shot voice cloning: copying a speaker's voice from a short sample without retraining the model.
- Classifier-free guidance: an extra computation step that strengthens the match to the prompt, at added cost.
- MeanFlow distillation: training a smaller, faster model to imitate a slower one so it needs fewer generation steps.
- Reading accuracy: how often the spoken output pronounces the written text correctly, here measured on kanji readings. · level: research-level

<details><summary>Original abstract</summary>

We present Irodori-TTS v5, an open Japanese text-to-speech model. It is a diffusion transformer trained with flow matching that generates the continuous latents of an audio variational autoencoder (VAE). A single model supports zero-shot voice cloning from up to 120 seconds of reference audio, voice design from a free-form description of the speaker, style control from a description of the delivery, local control through tags written inside the text, and continuation of an existing recording. It is trained on about 123,000 hours of speech whose captions and tags were written by a fine-tuned audio language model. On the Joyo Kanji Yomi Benchmark: Parakeet Edition, Irodori-TTS v5 reaches a reading accuracy of 95.1% without reference audio, the highest among the open models we compare with. We also release a MeanFlow-distilled model that generates in four steps without classifier-free guidance and stays close to the 40-step model in reading accuracy and speaker similarity. Code and weights are available at https://github.com/Aratako/Irodori-TTS and https://huggingface.co/Aratako/Irodori-TTS-v5-Small.

</details>

## Control systems

### [Multi-Agent Cautious Model Predictive Control via Distributed Gaussian Processes](https://arxiv.org/abs/2612.19495)
*Meet Gandhi, George P. Kontoudis* · `eess.SY` · arXiv:2612.19495v1 · relevance 0.18

- **In one sentence**: A distributed Gaussian process model predictive control method that lets multiple agents jointly learn residual dynamics via ADMM hyperparameter consensus and robust Bayesian committee aggregation, feeding a cautious MPC formulation, demonstrated on up to twelve quadrotors.
- **In plain words**: This paper looks at how a group of robots, here up to twelve small quadrotor drones, can control themselves well when their models of the physics are imperfect and they affect each other. Each drone learns the gap between its simple model and what actually happens, and the drones share what they learn so they all build a common picture. The authors report better tracking, faster adjustment, a larger safety gap between drones, and control fast enough to run in real time.
- **Why it matters**: Multi-robot systems in shared airspace or warehouses need controllers that both adapt to unknown effects and stay safely apart, so the approach is relevant to that practical problem. The text reports simulation-style numerical experiments with a theoretical claim about reduced uncertainty; how well it transfers to physical hardware or other settings is not stated.
- **Background needed**: - Model predictive control (MPC): at each moment, the controller plans a short future path using a model, applies the first step, and repeats.
- Residual dynamics: the difference between a simple physics model and real behavior, which the method learns from data.
- Gaussian process (GP): a statistical learning method that predicts a value and also how uncertain that prediction is.
- Distributed learning: several agents each hold local data and combine results without a central computer.
- ADMM (alternating direction method of multipliers): an iterative algorithm for agreeing on shared parameters across agents.
- Robust Bayesian committee machine: a way of merging several local predictions into one global prediction.
- Cautious MPC: a controller that accounts for prediction uncertainty to keep a safety margin.
- Quadrotor: a small drone with four rotors. · level: research-level

<details><summary>Original abstract</summary>

Multi-agent control under uncertainty is challenging due to model mismatch, disturbances, and inter-agent interactions. We propose a Distributed Gaussian Process-based Model Predictive Control (DGP-MPC) method that enables collaborative learning of residual dynamics while preserving real-time control. The method introduces a two-layer asynchronous coupled architecture that separates distributed GP learning from high-frequency control. Agents achieve consensus on GP hyperparameters using the alternating direction method of multipliers and aggregate local predictions using the robust Bayesian committee machine to obtain a global GP model. The resulting predictive mean and uncertainty are incorporated into a cautious MPC formulation. We further prove that the aggregated predictive uncertainty is reduced relative to local models under mild information conditions. Numerical experiments with up to twelve quadrotors demonstrate improved tracking performance, faster adaptation, a larger inter-agent separation margin, and real-time multi-agent control.

</details>

### [Failure-Aware Model Predictive Control Using State-Control Invariant Sets](https://arxiv.org/abs/2612.22024)
*Ahmad Amine, Milan Manoj, Nick-Marios T. Kokolakis et al.* · `eess.SY` · arXiv:2612.22024v1 · relevance 0.16

- **In one sentence**: The paper proposes FAIL-MPC, a state-control model predictive controller that learns a state-control invariant set from constraint violations, for deterministic linear systems with polytopic constraints and unknown dynamics.
- **In plain words**: The paper looks at how a controller can keep a machine within safe limits when its exact behavior is not fully known. The authors' method updates a learned "safe region" each time the controller would break a constraint, so the same kind of failure is not repeated. They report proofs of several properties and a simple numerical test on a double integrator (a textbook cart-like system).
- **Why it matters**: Keeping a system safe while learning its dynamics is a central concern in control and robotics, so the approach may be relevant there. The text supports only the claims stated: theoretical guarantees plus validation on one simple example, so its practical reach beyond that setting is unclear.
- **Background needed**: - Model predictive control (MPC): at each time step, the controller plans a short sequence of future actions over a prediction horizon and applies only the first one.
- Constraints: limits on states (e.g., position) and controls (e.g., force), here described as polytopes (regions bounded by flat faces).
- Invariant set: a region where, once the system starts inside, it can stay inside while obeying constraints. A control invariant set allows some control action to keep it there.
- State-control space: treating the system's state and its input actions together as one combined space.
- Iterative learning: improving a controller or constraint set using information from past trials.
- Linear time-invariant system: dynamics described by linear equations that do not change over time; deterministic means no random noise.
- Double integrator: a simple benchmark system where a point's acceleration is controlled. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we address the problem of learning invariant sets with model predictive control (MPC) when the dynamics are unknown. We formulate MPC in the joint state-control space and show that constraining the predicted state-control pairs to the maximal state-control invariant set is equivalent to state-space MPC with a terminal maximal control invariant set. We then show that imposing this constraint at every time step ensures safety under any nominal model. Building on this property, we develop FAIL-MPC, which pairs state-control MPC with Failure-Aware Iterative Learning (FAIL) for deterministic linear time-invariant systems with polytopic constraints, so that the constraint set is updated whenever the controller violates the constraints. We prove that FAIL-MPC does not repeat a learned failure, never excludes an admissible invariance-preserving pair, and satisfies the constraints for every nominal model once the learned set is state-control invariant. Numerical experiments on a double integrator validate the proposed approach.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 97 | 97 | 2 |
| Differential geometry | 95 | 95 | 2 |
| Partial differential equations | 156 | 156 | 2 |
| Harmonic analysis | 88 | 87 | 2 |
| Complex analysis | 35 | 35 | 2 |
| Operator algebras and spectral theory | 45 | 44 | 2 |
| Algebra | 84 | 84 | 2 |
| Representation theory | 64 | 64 | 2 |
| Number theory | 85 | 85 | 2 |
| Algebraic geometry | 92 | 92 | 2 |
| Topology | 69 | 69 | 2 |
| Dynamical systems | 56 | 56 | 2 |
| Combinatorics | 182 | 182 | 2 |
| Numerical analysis | 67 | 67 | 2 |
| Logic and foundations | 20 | 20 | 2 |
| Mathematical physics | 113 | 112 | 2 |
| Optimization and control | 97 | 97 | 2 |
| Statistics theory | 40 | 40 | 2 |
| Statistical methods and applications | 99 | 99 | 2 |
| AI industry news | 35 | 28 | 5 |
| Model architectures and training | 157 | 157 | 2 |
| Machine learning theory | 32 | 32 | 2 |
| Large language models | 134 | 134 | 2 |
| Computer vision | 358 | 358 | 2 |
| Reinforcement learning | 86 | 86 | 2 |
| AI safety and alignment | 69 | 69 | 2 |
| Interpretability | 21 | 21 | 2 |
| AI for mathematics | 13 | 13 | 2 |
| Robotics and embodied AI | 190 | 190 | 2 |
| Security and cryptography | 102 | 102 | 2 |
| Algorithms and complexity | 100 | 100 | 2 |
| Programming languages and formal methods | 64 | 64 | 2 |
| Systems and networking | 92 | 92 | 2 |
| Human-computer interaction | 41 | 41 | 2 |
| Information theory | 89 | 89 | 2 |
| High-energy theory and gravity | 148 | 148 | 2 |
| Statistical physics | 73 | 73 | 2 |
| Condensed matter | 121 | 121 | 2 |
| Particle physics | 109 | 109 | 2 |
| Nuclear physics | 29 | 29 | 2 |
| Quantum information and computing | 221 | 221 | 2 |
| Optics and atomic physics | 59 | 59 | 2 |
| Fluids and plasma | 75 | 75 | 2 |
| Biological physics | 11 | 11 | 2 |
| Climate, atmosphere and Earth | 33 | 33 | 2 |
| Cosmology | 34 | 34 | 2 |
| Galaxies | 54 | 54 | 2 |
| Exoplanets and planetary science | 31 | 31 | 2 |
| High-energy astrophysics | 59 | 59 | 2 |
| Stars and the Sun | 53 | 53 | 2 |
| Chemical physics | 37 | 37 | 2 |
| Materials science | 104 | 104 | 2 |
| Soft matter and polymers | 26 | 26 | 2 |
| AI for chemistry and materials | 42 | 42 | 2 |
| Biochemistry | 29 | 25 | 2 |
| Pharmacology and drug discovery | 6 | 6 | 2 |
| Computational and systems biology | 107 | 105 | 2 |
| Neuroscience | 111 | 108 | 2 |
| Genetics and genomics | 61 | 57 | 2 |
| Cell and molecular biology | 92 | 86 | 2 |
| Immunology and microbiology | 98 | 93 | 2 |
| Cancer biology | 26 | 24 | 2 |
| Ecology and evolution | 84 | 81 | 2 |
| Plant biology | 20 | 18 | 2 |
| Bioengineering and synthetic biology | 33 | 29 | 2 |
| Mathematical biology (arXiv) | 33 | 33 | 2 |
| Epidemiology | 7 | 3 | 1 |
| Infectious diseases | 3 | 1 | 0 |
| Public and global health | 13 | 8 | 2 |
| Psychiatry and neurology | 16 | 14 | 2 |
| Oncology | 4 | 1 | 1 |
| Health informatics and medical AI | 2 | 0 | 0 |
| Econometrics and applied economics | 22 | 22 | 2 |
| Economic theory | 16 | 16 | 2 |
| Game theory and algorithmic economics | 24 | 24 | 2 |
| Mathematical finance | 17 | 17 | 2 |
| Financial markets | 20 | 20 | 2 |
| Signal processing | 68 | 68 | 2 |
| Audio and speech | 25 | 25 | 2 |
| Control systems | 90 | 90 | 2 |

<!-- {% endraw %} -->
