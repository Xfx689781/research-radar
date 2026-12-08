# Research digest · 2026-12-08
<!-- {% raw %} -->

New papers posted from about 2026-12-07 to 2026-12-08 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Twenty-Three Lectures on General Relativity](https://arxiv.org/abs/2612.06502)** (High-energy theory and gravity): These are teaching notes, not a research result. They are written to guide a single semester of study of Einstein's theory of gravity, which describes gravity as the curving of space and time. The text provided is only a short course description, so it does not say which specific topics or derivations the lectures cover.
- **[Tensor network study of the thermal Hall effect in the kagome antiferromagnet](https://arxiv.org/abs/2612.06856)** (Condensed matter): This paper studies a two-dimensional magnet made of tiny quantum spins arranged in a kagome (triangle-based) lattice. The authors ask how heat flows sideways, a "thermal Hall" effect, when the magnet is held in one of its special plateau states. They used a numerical simulation method that does not need to assume a particular ground state or particle-like picture of the excitations.</plain>
<parameter name="why>The text reports that the 1/3 plateau keeps the heat current at the edges, while the 1/9 plateau lets it spread into the bulk as the system cools, and that the two plateaus have different specific-heat scales. These are presented as testable predictions, but the text does not compare them to experiments, so their experimental relevance is not yet shown.</plain>
<parameter name="why">The kagome antiferromagnet is a well-known test case for frustrated quantum magnetism, and its low-energy excitations are still debated. Heat-transport signatures could help distinguish between competing pictures, though the text itself does not establish this.
- **[O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding](https://arxiv.org/abs/2612.06478)** (Computer vision): The paper addresses how AI systems answer detailed questions about videos, such as spotting physically impossible events or tracking how hands interact with objects. The authors build a system in which a small model decides which object-focused vision tools to call, checks what they return, and reasons toward an answer. They report that this small setup matches or beats larger, more expensive models, including GPT-4o, on two benchmarks.

## Probability

### [The convex structure of the Crisanti--Sommers formula for multi-species spin glasses](https://arxiv.org/abs/2612.07384)
*Hong-Bin Chen, Victor Issa, Jean-Christophe Mourrat* · `math.PR` · arXiv:2612.07384v1 · relevance 0.21

- **In one sentence**: The paper shows that the Crisanti–Sommers variational formula for multi-species spherical spin glasses is equivalent, via a change of variables, to the Hopf (Hamilton–Jacobi) formula, which yields validity for non-convex models and a concave-optimization view with a unique maximizer.
- **In plain words**: The paper studies a class of models from statistical physics that describe disordered magnets with several types of interacting "spins," which are used as a simplified picture of messy, glass-like systems. It takes a known formula for the long-run free energy of these models (the Crisanti–Sommers formula) and shows it matches a different formula that comes from a Hamilton–Jacobi approach. Using that link, the authors check the first formula for all spherical models, including non-convex ones, and recast both formulas as maximization problems that have only one best solution.
- **Why it matters**: Establishing that two independently derived formulas agree, and extending the result to non-convex cases, tightens the mathematical foundation of a widely used theory of disordered systems. The text does not discuss applications beyond this theoretical setting, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Spin glass: a disordered magnetic material whose interacting spins have random couplings, making its energy landscape very complicated.
- Mean-field model: an idealized model where every spin interacts with all others on equal footing, making the analysis tractable.
- Spherical model: spins are constrained to lie on a sphere of fixed size rather than point up or down.
- Free energy limit: the per-spin "energy-like" quantity that governs the typical behaviour of a very large system.
- Parisi formula: the celebrated variational formula for the free energy of (standard) spin glasses, proven correct in convex cases.
- Crisanti–Sommers formula: an alternative variational formula for the same kind of quantity, used for models with several species of spins.
- Hopf formula / Hamilton–Jacobi equation: a tool from PDE and optimal control theory that expresses solutions as optimization problems.
- Convex vs. non-convex covariance: a property of the function describing how spin couplings are correlated; convexity is what the classical proofs typically require.
- Concave optimization: maximizing a concave function, which has a single global maximizer under suitable conditions. · level: research-level

<details><summary>Original abstract</summary>

We consider mean-field multi-species spin glasses, and mostly focus on spherical models. For such models, we observe that the Crisanti--Sommers formula is equivalent, after a simple change of variables, to the Hopf formula arising from the Hamilton--Jacobi approach. Since the latter has been recently identified as the limit free energy, this shows the validity of the Crisanti--Sommers formula for all spherical models, including those with non-convex covariance functions. For convex models, this point of view also yields a transparent proof that the Crisanti--Sommers and Parisi formulas coincide. Finally, we show that the Parisi formula (for convex models) and the Crisanti--Sommers formula (for all models) can be recast as concave optimization problems, and thereby obtain the uniqueness of the maximizer.

</details>

### [Convergence of the laws of finite-time Lyapunov exponents for stochastic partial differential equations in truncated Wasserstein distances](https://arxiv.org/abs/2612.07717)
*Alexandra Blessing, Dirk Bl\"omker* · `math.PR` · arXiv:2612.07717v1 · relevance 0.21

- **In one sentence**: The paper shows that the probability laws of finite-time Lyapunov exponents for stochastic PDEs near phase transitions converge, in a truncated Wasserstein distance, when the dynamics are approximated by a simpler amplitude equation, illustrated on a stochastic Swift-Hohenberg model with a Hopf bifurcation.
- **In plain words**: The paper studies random systems described by partial differential equations that change behaviour sharply at a tipping point, such as the onset of oscillations. Near that point the complicated system can be approximated by a simpler random equation, the amplitude equation, which tracks its slow, dominant part. The authors show that statistics of finite-time stability rates (Lyapunov exponents) computed from the full system get close to those of the simpler one, and they check this on a pattern-forming model.
- **Why it matters**: Finite-time Lyapunov exponents measure how quickly nearby trajectories separate over a window of time, which matters for predictability and for reduced-order modelling of noisy systems. The text does not say how the results compare with other approximation methods, so their wider significance is uncertain from this abstract alone.
- **Background needed**: - Stochastic PDE: a partial differential equation driven by random noise, so the solution is a random field.
- Phase transition / bifurcation: a point where a system's qualitative behaviour changes, e.g. steady state becoming oscillatory (Hopf bifurcation).
- Amplitude equation: a simpler reduced equation describing the slowly varying size of the dominant pattern near such a point.
- Lyapunov exponent: a rate at which nearby trajectories diverge or converge; finite-time versions use a fixed time window.
- Invariant measure: a long-run probability distribution that the random dynamics preserve.
- Wasserstein distance: a way to measure how far apart two probability distributions are, roughly the cost of moving one into the other; a "truncated" version restricts this to a bounded region or class of test functions.
- Markov semigroup and contractivity: the family of operators describing how distributions evolve over time, and a property that makes them forget their starting point at a controlled rate. · level: research-level

<details><summary>Original abstract</summary>

We study the approximation of the Wasserstein distance of the laws of finite-time Lyapunov exponents for stochastic partial differential equations with dissipative cubic and quadratic nonlinearities near phase transitions. Based on coming down from infinity estimates, we establish moment bounds for the approximation of the dynamics close to a transition by a stochastic differential equation called amplitude equation. We also show that every invariant measure of the rescaled SPDE has uniformly bounded moments and concentrates near the critical subspace. Under a Wasserstein contractivity assumption for the Markov semigroup of the amplitude equation, we can approximate the invariant measure of the SPDE with the one of the amplitude equation. Combining this approximation with estimates for the linearized dynamics, we prove that the laws of the finite-time Lyapunov exponents converge in a truncated Wasserstein distance. We illustrate the results for a Hopf bifurcation in the stochastic Swift-Hohenberg equation.

</details>

## Differential geometry

### [Flat left-invariant pseudo-Riemannian metrics of index 3 on nilpotent Lie groups](https://arxiv.org/abs/2612.07073)
*Sofiane Bouarroudj, Hamza El Ouali* · `math.DG` · arXiv:2612.07073v1 · relevance 0.25

- **In one sentence**: The paper studies flat left-invariant pseudo-Riemannian metrics of index 3 on nilpotent Lie groups, showing a six-dimensional counterexample to a parallel-vector property known for index 1 and 2 and proving a structure theorem for signature (3, n-3) with n ≥ 6.
- **In plain words**: This paper is about certain geometric spaces built from symmetric groups of motions, where distances can be measured with a metric that has some negative directions as well as positive ones. Earlier work classified these spaces when the number of negative directions was 0, 1 or 2. The authors show that a pattern from those earlier cases breaks down for 3 negative directions, and then prove a weaker but still useful structural result for that case.
- **Why it matters**: It extends a classification from index 1 and 2 to index 3 and shows the naive generalization fails, which clarifies where the structure theory stops working. The text does not indicate applications beyond this area of differential geometry.
- **Background needed**: - Lie group: a smooth group of transformations, such as rotations and shifts, whose structure is captured by a Lie algebra.
- Nilpotent: the group's commutators eventually become trivial; its center is the set of elements commuting with everything.
- Left-invariant metric: a way of measuring distance that stays the same under the group's left translations.
- Pseudo-Riemannian metric of index s: a metric with s negative directions and the rest positive; index 0 is ordinary Riemannian.
- Flat: the space has zero curvature, locally like ordinary Euclidean or Minkowski space.
- Signature (s, n-s): s negative and n-s positive directions in an n-dimensional space.
- Double extension: a algebraic construction that builds a larger Lie algebra from a smaller one plus a metric data; here used iteratively.
- Parallel vector: a vector field whose direction and length are preserved along the space. · level: research-level

<details><summary>Original abstract</summary>

Flat left-invariant pseudo-Riemannian metrics of index $s$ on simply connected nilpotent Lie groups correspond to simply transitive isometric actions of nilpotent groups on the pseudo-Euclidean space $\mathbb R^{s,n-s}$. For $s=0$, Milnor showed that every nilpotent Lie group admitting a flat left-invariant Riemannian metric is abelian. For $s=1$ and $s=2$, Aubert-Medina and Boucetta-Lebzioui showed that the Lie algebras of such groups are obtained from abelian Riemannian Lie algebras by successive double extensions; the key point is that every central vector orthogonal to the center is parallel. We show, by a six-dimensional example, that this property fails for $s=3$. Nevertheless, we prove that for a non-abelian nilpotent Lie group with a flat left-invariant metric of signature $(3,n-3)$, $n\geq 6$, the center of the Lie algebra is degenerate and contains a nonzero parallel vector orthogonal to it. Consequently, these Lie algebras are obtained from abelian Riemannian Lie algebras by three successive double extensions.

</details>

### [A sharp total mean curvature inequality in $\mathbb{R}^3$](https://arxiv.org/abs/2612.06586)
*Mattia Fogagnolo, Lorenzo Mazzieri* · `math.DG` · arXiv:2612.06586v1 · relevance 0.13

- **In one sentence**: The paper proves a sharp total mean curvature inequality for every bounded open set in R^3 with smooth boundary, with equality only for round balls, and derives the classical Minkowski inequality for sets with mean-convex boundary.
- **In plain words**: The paper studies how the "bending" of a solid's surface, added up over the whole surface, relates to its size. For any reasonably smooth solid in three-dimensional space, the author(s) show the sharp version of this bound holds. The only shapes that exactly reach the bound are round balls.
- **Why it matters**: A sharp inequality that holds for all such bodies, with balls as the unique extremal case, is a clean geometric statement. The text notes it implies the classical Minkowski inequality for mean-convex boundaries, but the wider significance beyond that is not described in the given text.
- **Background needed**: - Mean curvature: a local measure of how much a surface bends, averaged over its two principal directions; it is positive for surfaces that curve like a ball's outside.
- Total mean curvature: the integral of mean curvature over the whole boundary surface.
- Bounded open set with smooth boundary: a solid of finite size with a smooth surface and no sharp edges.
- Sharp inequality: a bound that is attained, so some shape gives exact equality.
- Minkowski inequality: a classical bound relating total mean curvature to surface area, for convex or mean-convex bodies.
- Mean-convex: a surface whose mean curvature does not change sign in the bad direction (roughly, it bends inward-consistently everywhere). · level: research-level

<details><summary>Original abstract</summary>

We prove that every nonempty bounded open subset of $\mathbb{R}^3$ with smooth boundary satisfies the sharp total mean curvature inequality. Equality holds exactly for round balls. In particular, the classical Minkowski inequality holds for all such sets with mean-convex boundary.

</details>

## Partial differential equations

### [A Hamiltonian Description of Overturning Water Waves](https://arxiv.org/abs/2612.06441)
*Alan Riquier* · `physics.flu-dyn` · arXiv:2612.06441v1 · relevance 0.16

- **In one sentence**: The paper generalises the Zakharov/Craig–Sulem Hamiltonian water-waves equations to any dimension using a parametrised free surface, so that overturning (breaking) waves can be described, with a variational principle and a non-degenerate Hamiltonian structure that reduces to the standard equations when no breaking occurs.
- **In plain words**: This paper is about the mathematical description of ocean surface waves, including the rare case where a wave curls over and its crest tips forward. Standard wave equations assume the surface is a simple graph (a height at each horizontal point), which cannot represent an overturning crest. The authors rewrite the equations so the surface is described by a parametrised shape instead, and they show that this new description matches the standard one whenever the wave does not break.
- **Why it matters**: Breaking waves are hard to model because the usual framework fails once the surface folds over, so a formulation that handles them while keeping the energy-based (Hamiltonian) structure is of interest to people studying wave dynamics and its numerical simulation. The text does not report numerical results or applications, so the practical payoff is unclear from this abstract alone.
- **Background needed**: - Water waves: the motion of a fluid with a free surface under gravity, modelled by the incompressible Euler equations.
- Velocity potential: a scalar function whose gradient gives the fluid velocity; it exists only if the flow is irrotational (no local spinning), which the paper assumes.
- Graph representation: describing the surface as a height function of horizontal position; this fails for overturning waves.
- Hamiltonian structure: a formulation in which the system is governed by an energy function and paired variables, a standard framework for conservative physics.
- Variational principle: the equations arise as the stationary points of an action functional, with constraints enforcing extra conditions.
- Lagrangian viewpoint: following fluid particles as they move, rather than fixed points in space. · level: research-level

<details><summary>Original abstract</summary>

This work supplements an unpublished article of Craig (2017). We propose a generalisation of the Water Waves equations (Zakharov (1968), Craig & Sulem (1993)) in any physical dimension where the fluid's free surface is represented using a parametrised surface, in lieu of the graph of some function. Thus, it describes possibly-overturning oceanic surface waves. This reformulation of the incompressible free-surface Euler equations makes use of the velocity potential and therefore presupposes that the initial condition is irrotational. The normal advection of the free surface is achieved in a Lagrangian manner while the tangential movement is prescribed but arbitrarily-chosen. A variational principle for breaking waves is introduced, wherein the tangential velocity is enforced via a constraint. It naturally leads to a non-degenerate Hamiltonian structure, i.e. describing both the normal and the tangential movements of the free surface. The link with the conventional Water Waves equations is emphasised by proving equivalence of both systems whenever no breaking happens.

</details>

### [From chemical reactions to the porous medium equation: A discrete-to-continuum limit via convergence of gradient systems](https://arxiv.org/abs/2612.07533)
*Georg Heinze, Alexander Mielke, Artur Stephan* · `math.AP` · arXiv:2612.07533v1 · relevance 0.14

- **In one sentence**: The paper proves that a spatial discretization of the porous medium equation on a d-dimensional torus, read as a chemical reaction system, converges both at the level of solutions and at the level of the underlying gradient systems, using EDP-convergence with liminf estimates and recovery sequences.
- **In plain words**: The porous medium equation describes how a substance, such as a fluid or a density, spreads through a porous material. The authors approximate this spreading by a model of many discrete units hopping between sites on a grid, which they interpret as a chemical reaction system. They show that as the grid becomes finer, this discrete model approaches the continuous equation, not only in its solutions but also in the structure that drives the dynamics.
- **Why it matters**: The result connects a continuous nonlinear diffusion equation with a discrete particle model, and it does so for the whole gradient-flow structure rather than just the solutions. The text does not say what applications beyond this mathematical framework are intended, so the broader significance is unclear from the abstract alone.
- **Background needed**: - Partial differential equation (PDE): an equation relating a function to its rates of change in space and time; here, a nonlinear diffusion equation.
- Porous medium equation: a diffusion model in which spreading speed depends on the density itself, so high-density regions spread differently from low-density ones.
- Gradient flow: a way of writing an evolution as steepest descent of an energy, here the Boltzmann entropy, with a dissipation rule controlling the speed.
- Mobility: a factor in the dissipation rule that sets how easily mass moves; here it is nonlinear and nonconcave.
- Discretization: replacing a continuous space with a finite grid of sites.
- Torus: a space with periodic boundaries, like a square whose opposite edges are glued together.
- Gamma-convergence: a notion of convergence for energies or functionals; evolutionary versions track whole dynamical systems.
- Energy-dissipation principle (EDP): a variational formulation of gradient flows based on balancing energy change against dissipation.
- Liminf estimate and recovery sequence: the two standard ingredients of a Gamma-convergence proof, a lower bound along approximating sequences and a construction of approximations achieving it.
- Large-deviation theory: probability estimates for rare events in random particle systems; used here as a tool for the recovery construction. · level: research-level

<details><summary>Original abstract</summary>

We investigate the convergence of spatial discretizations for the porous medium equation (PME) on the $d$-dimensional torus. Understanding the PME as a gradient flow of the Boltzmann entropy and a dissipation mechanism incorporating a nonlinear and nonconcave mobility, we interpret its spatial discretization as a chemical reaction system. We show convergence not only on the level of solutions, but also on the level of the gradient systems governing the equations by exploiting the theory of evolutionary $\Gamma$-convergence for gradient systems in the sense of the energy-dissipation principle (EDP convergence). For this we derive the suitable liminf estimates and construct recovery sequences. The latter construction builds on recent works by Fehrman, Gess and Heydecker on large-deviation theory for interacting particle systems with nonlinear jump rates.

</details>

## Harmonic analysis

### [On some moderated strong maximal functions and BMO spaces](https://arxiv.org/abs/2612.06480)
*Galia Dafni, Laurent Moonens* · `math.FA` · arXiv:2612.06480v1 · relevance 0.27

- **In one sentence**: Introduces moderated strong maximal operators and moderated strong BMO spaces, where a weight depending on the eccentricity (shape elongation) of the averaging rectangle is included, and compares them with classical strong maximal functions and BMO spaces.
- **In plain words**: This is a mathematics paper about ways of measuring how much a function's averages change when you average over rectangles. The authors add a correction factor that depends on how stretched or squarish each rectangle is. They then compare these new measures with the standard versions to see how they relate.
- **Why it matters**: The text only gives the abstract, so the specific results and their significance are not visible here. Work of this kind typically refines tools used in analysis of functions and differential equations, but the abstract does not state any particular application.
- **Background needed**: - Maximal function: takes the largest average of a function over a family of sets containing a given point; a standard tool for studying functions.
- Strong maximal function: uses rectangles with arbitrary side lengths, not only cubes, so it is sensitive to shape.
- BMO (bounded mean oscillation): a space of functions whose local averages do not vary too wildly; a central function space in harmonic analysis.
- Eccentricity: how elongated a rectangle is (ratio of its longest to shortest side).
- Moderation factor: a weight added to the definition to adjust results depending on rectangle shape. · level: research-level

<details><summary>Original abstract</summary>

We here introduce moderated strong maximal operators and moderated strong BMO spaces involving a moderation factor function of the eccentricity of the rectangle on which the average is computed. We then compare those to classical maximal operators and BMO spaces.

</details>

### [Sharp $L^9$ and high-amplitude $L^8$ estimates for two-dimensional cubic Weyl sums with general coefficients](https://arxiv.org/abs/2612.07774)
*Dominique Maldague* · `math.CA` · arXiv:2612.07774v1 · relevance 0.18

- **In one sentence**: The paper proves sharp ninth-moment bounds for two-dimensional cubic Weyl sums with arbitrary complex coefficients, and sharp eighth-moment bounds on the high-amplitude set, by combining the circle method with the high-low approach to Fourier decoupling.
- **In plain words**: The paper studies sums of complex exponentials whose frequencies are cubic expressions in two integer variables, a standard object in analytic number theory. The authors bound how large these sums can get on average, in the "ninth moment" and, on a restricted set where the sum is large, the "eighth moment". They report that the bounds are sharp in the summation length N, up to small factors of size N to any tiny power.
- **Why it matters**: Bounds of this kind control how often such sums can be unusually large, which matters for problems about representing numbers by cubic forms and for Fourier restriction theory. The abstract also names a specific estimate that would imply the full eighth-moment bound for bounded coefficients, and says only partial verification is given, so the full case remains open according to the text.
- **Background needed**: - Weyl sum: a sum of e^(2πi times a polynomial in integers), used to count solutions to Diophantine equations.
- Circle method: a technique that studies such sums by splitting the unit circle into arcs ("major" and "minor") and estimating each.
- Moments: the L^p norm raised to a power; the k-th moment measures the average size of the sum to the power k.
- Coefficients: the numbers multiplying each term; "general" means arbitrary complex values rather than all equal to one.
- Fourier restriction and decoupling: tools from harmonic analysis that bound integrals of Fourier transforms over curved sets.
- Sharp in N: the exponent of the bound matches the best possible one up to N^epsilon losses. · level: research-level

<details><summary>Original abstract</summary>

We develop a Fourier restriction approach to cubic Weyl sums that exploits arithmetic features of the frequencies beyond their curvature. We prove sharp ninth-moment estimates for arbitrary complex coefficients, with mixed $\ell^2$--$\ell^\infty$ control, and sharp eighth-moment estimates on the high-amplitude set, with coefficients measured in $\ell^4$. The estimates are sharp in the summation length $N$, up to $C_\epsilon N^\epsilon$ factors. The proof connects the circle method with the high-low approach to Fourier decoupling, bringing Wooley's lifting argument into a Fourier restriction framework. This connection allows us to handle general coefficients at the odd exponent nine, where the usual even-moment comparison with the unweighted sum is unavailable. The high-low framework also identifies a concrete estimate that would imply the full eighth-moment bound for bounded coefficients. Partial verification of this estimate yields the high-amplitude eighth-moment result.

</details>

## Complex analysis

### [Geometric Convolution Product](https://arxiv.org/abs/2612.07845)
*Nikita Nikolaev* · `math.DG` · arXiv:2612.07845v1 · relevance 0.17

- **In one sentence**: The paper constructs a global, invariant version of the convolution product for Riemann surfaces and holomorphic functions via a three-dimensional holomorphic Lie groupoid, and proves closure results for endless and uniformly endless Riemann surfaces.
- **In plain words**: The paper generalises a familiar way of combining two functions (the convolution product) so that it works on curved, multi-sheeted surfaces rather than just the flat complex plane. The authors build this from a geometric object called a groupoid and check which properties survive, finding the operation is symmetric and functorial but not associative. They also relate it to analytic continuation, the process of extending a function's domain, and show that certain classes of surfaces stay closed under this operation.
- **Why it matters**: It extends a classical analytic tool to a coordinate-free setting and recovers and generalises known results on endless analytic continuation from resurgence theory. The text does not indicate further applications beyond these connections.
- **Background needed**: - Riemann surface: a one-dimensional complex manifold, a surface on which complex-analytic functions can be defined locally.
- Holomorphic function: a complex-differentiable function, the basic object studied in complex analysis.
- Convolution product: an operation that combines two functions into a new one, here adapted to holomorphic functions.
- Analytic continuation: extending a function beyond the region where it was first defined, possibly along multiple paths.
- Groupoid: a generalisation of a group in which composition is only defined for some pairs of elements; a Lie groupoid carries smooth or holomorphic structure.
- Fundamental group and first homology: topological invariants measuring loops on a surface.
- Resurgence: a theory of asymptotic series and their analytic continuation, where the convolution-type results apply.
- Stein space: a complex manifold with enough holomorphic functions to separate points, a standard class in several complex variables. · level: research-level

<details><summary>Original abstract</summary>

We give a geometric construction of the convolution product for Riemann surfaces and holomorphic functions, providing a global and invariant generalisation of the ordinary convolution product. A pair of Riemann surfaces $X_1, X_2$ over the complex plane determines a three-dimensional holomorphic Lie groupoid, their convolution groupoid. Choosing origins singles out the convolution curve $X_1 \ast X_2$ inside this groupoid. A pair of holomorphic functions $f, g$ determines a holomorphic groupoid cocycle, the convolution central charge, whose restriction near a distinguished point on the convolution curve recovers the ordinary convolution product $f \ast g$. This construction is functorial and symmetric but, surprisingly, not associative. Convolution with the complex plane gives the universal abelian cover. The distinguished component $(X_1 \ast X_2)^o$ is the maximal Riemann surface of simultaneous analytic continuation of the convolution products of germs of all global holomorphic functions on $X_1, X_2$. Consequently, convolution defines a commutative associative product on $\mathcal{O}(X)$ if and only if the canonical projection $(X \ast X)^o \to X$ is an isomorphism, in which case $X$ is necessarily simply connected. We describe the convolution of prescribed singularities on $X_1, X_2$ as the bifurcation locus of a canonical map to their fibre product. We prove that the classes of endless and uniformly endless Riemann surfaces are both closed under convolution, recovering and generalising classical results on endless analytic continuation in the theory of resurgence. Underlying this construction is a general theory of fibrewise first homology groupoids. We prove that both the fibrewise fundamental groupoid and the fibrewise first homology groupoid of a holomorphic family of complex curves with Stein total space are Hausdorff and holomorphically separable.

</details>

### [Structure and Sharp Growth Bounds for Convex Harmonic Mappings](https://arxiv.org/abs/2612.07351)
*Iason Efraimidis, Rodrigo Hern\'andez, Mar\'ia J. Mart\'in* · `math.CV` · arXiv:2612.07351v1 · relevance 0.09

- **In one sentence**: The paper studies normalized, orientation-preserving harmonic mappings of the unit disk onto convex domains, relating this class to distinguished subclasses and deriving sharp growth bounds that settle a conjecture of Duren, with an independent geometric proof.
- **In plain words**: The paper looks at a family of smooth maps that take a round disk onto a convex shape, such as a filled-in oval, while keeping a specific orientation. It shows these maps are linked in unexpected ways to some special subfamilies, which gives a new way to approach extremal questions about them. The authors use this to find exact limits on how fast these maps can grow, which confirms a conjecture by Duren, and they also give a second, geometric proof of those limits.
- **Why it matters**: The result settles a named conjecture, which matters to specialists in geometric function theory. The text does not indicate applications beyond this area, so any wider significance is unclear from the abstract alone.
- **Background needed**: - Harmonic mapping: a map of the plane whose coordinate functions satisfy Laplace's equation; it is more general than a complex-analytic (conformal) map.
- Unit disk: the set of points within distance 1 of the origin.
- Normalized mapping: a convention fixing the origin and the derivative at the origin, so that maps can be compared.
- Orientation-preserving: the map does not flip the local sense of rotation.
- Convex domain: a region where any segment joining two points stays inside it.
- Growth bound: a limit on how far image points can lie from the origin in terms of distance from the origin in the disk; "sharp" means the limit cannot be improved.
- Extremal problem: a question asking which map attains the best possible value of some quantity.
- Duren's conjecture: a specific growth bound proposed by Peter Duren for this class; the text does not state its form. · level: research-level

<details><summary>Original abstract</summary>

We investigate the structure of the class $\mathcal{K}_H^0$ of normalized, orientation-preserving harmonic mappings of the unit disk onto convex domains. We establish new results that reveal unexpected connections between this class and certain distinguished subclasses of convex harmonic mappings; thus, we provide a new perspective on extremal problems in the class $\mathcal{K}_H^0$. As an application, we obtain the sharp growth bounds for $\mathcal{K}_H^0$, thereby settling a conjecture of Duren. We also give an independent geometric proof of these bounds.

</details>

## Operator algebras and spectral theory

### [Graph algebras related to Boolean-antimonotone creators](https://arxiv.org/abs/2612.07149)
*Anna Kula, Jack Spielberg, Janusz Wysocza\'nski* · `math.OA` · arXiv:2612.07149v1 · relevance 0.15

- **In one sentence**: The paper studies C*-algebras generated by creation and annihilation partial isometries on a discrete Boolean-antimonotone Fock space indexed by a partially ordered set, showing that for tree-shaped index sets these algebras are full corners of graph algebras or extensions of them by the compact operators.
- **In plain words**: This paper is about a family of abstract mathematical objects built from "creation" and "annihilation" operations, the kind used to model adding and removing items in a quantum-style counting space. The authors attach these operations to a set of labels that have a partial ordering, meaning some labels come before others but not all pairs are comparable. They show that when the labels form a tree shape, the resulting algebras can be described through simpler, well-studied objects called graph algebras.
- **Why it matters**: The result gives a way to understand a new class of operator algebras by translating them into graph algebras, which are easier to analyse, so many of their properties can be deduced. The text also says the simplified ultragraph approach lets the Exel-Laca and graph-algebra methods be used together for infinite index sets. Its wider connections beyond this specialist area are not stated in the text.
- **Background needed**: - C*-algebra: a algebra of bounded operators on a Hilbert space, closed under adjoints and norm limits; it models observables in quantum physics.
- Partial isometry: an operator that preserves length on part of the space and sends the rest to zero; creation and annihilation operators are typical examples.
- Fock space: a standard space from quantum physics where states describe collections of particles.
- Partially ordered set: a set with a relation "comes before" that need not link every pair of elements.
- Graph algebra / ultragraph algebra: C*-algebras built from directed graphs (or their generalisation), whose structure is read off from vertices and edges.
- Full corner and compact operators: a corner is a piece of an algebra cut out by a projection; the compact operators are a standard ideal inside the algebra of all bounded operators. · level: research-level

<details><summary>Original abstract</summary>

We study the $C^*$-algebras generated by families of partial isometries, namely creation and anihilation operators on the discrete boolean-antimonotone Fock space, associated with a given partially-ordered index set. We show that if the index set has a tree structure the $C^*$-algebras are either isomorphic to full corners of graph algebras or to their extensions by the compact operators. This enables us to deduce many of the properties of the $C^*$-algebras in question. Our approach relies on a simplification of the ultragraph construction, which allows us to explore simultaneously both the Exel-Laca and graph algebra approaches in the case of infinite index sets.

</details>

### [Discrete spectrum, eigenvalue asymptotics and thresholds of a three-particle Schr\"odinger operator with two infinitely heavy particles on $\mathbb Z^d$](https://arxiv.org/abs/2612.07504)
*Zahriddin Muminov, Shukhrat Lakaev, Vasila Aktamova* · `math.SP` · arXiv:2612.07504v1 · relevance 0.13

- **In one sentence**: Spectral analysis of a three-particle discrete Schrödinger operator on Z^d in which two particles are infinitely heavy and interact with a light particle through zero-range pair potentials, classifying eigenvalues, their accumulation, and threshold resonances via the light particle's lattice Green function.
- **In plain words**: This paper studies a quantum model of three particles living on a grid (lattice) in d dimensions, where two of the particles are so heavy they effectively stay put and one light particle moves between them. The authors sort the possible strengths of the light-particle interactions into six regions and describe the energy levels (eigenvalues) the system can have in each. They find that in four of the regions there are infinitely many energy levels piling up toward specific points, and they give the precise rate at which this happens.
- **Why it matters**: The text gives a precise classification and rates rather than an application, so its value is mainly to mathematical physicists working on few-body quantum systems and their bound states. The authors also state that they correct several claims in earlier papers on this model, which matters for anyone relying on those results; the text does not say how these results connect to specific physical systems.
- **Background needed**: - Schrödinger operator: the mathematical description of a quantum system's energy; its eigenvalues are the allowed bound-state energies.
- Lattice Z^d: space modelled as a grid of points with integer coordinates in d dimensions.
- Zero-range (contact) potential: an interaction acting only when two particles occupy the same site, idealised as having no spatial extent.
- Infinitely heavy particles: particles whose motion is frozen, so the light particle sees fixed centres; the problem reduces to two-centre problems indexed by their separation.
- Essential spectrum and threshold: the continuous range of energies where states are not localised; eigenvalues can accumulate at its edge points.
- Lattice Green function: a standard tool giving the response of the grid to a point source, used to analyse the light particle.
- Threshold resonance: a borderline state at the edge of the continuous spectrum, here shown to occur only for d = 3 and 4.
- Difficulty: this is research-level mathematics. · level: research-level

<details><summary>Original abstract</summary>

We study the discrete Schr\"odinger operator $H(K)$ of a system of three particles on the lattice $\mathbb Z^d$, two of which are infinitely heavy, interacting through zero-range pair potentials. The eigenvalue problem reduces to a family of two-centre problems for the light particle, indexed by the separation of the heavy particles. For $d\ge3$ we give an explicit partition of the plane of the light--heavy coupling constants $(\mu_1,\mu_2)$ into six sets and describe the eigenvalues of $H(K)$ in each of them. In four of these sets $H(K)$ has infinitely many eigenvalues, which accumulate at isolated points of the essential spectrum. We find the exact rate of accumulation and show that the number of eigenvalues at distance greater than $\varepsilon$ from an accumulation point grows like $|\ln\varepsilon|^d$; on the boundary of these sets the eigenvalues may instead accumulate at the threshold $0$, polynomially fast. We also show that threshold resonances occur only for $d=3,4$. The proofs rest on properties of the lattice Green function of the light particle. We also correct several statements of earlier papers on this model.

</details>

## Algebra

### [Globalization of partial Hopf actions in braided monoidal categories](https://arxiv.org/abs/2612.06807)
*Fabio Calder\'on, H\'ector Pinedo* · `math.QA` · arXiv:2612.06807v1 · relevance 0.22

- **In one sentence**: The paper proves that, in an abelian, left closed braided monoidal category, every partial Hopf algebra action on an algebra has a unique minimal enveloping (globalized) action, constructed functorially inside the convolution algebra [H,A].
- **In plain words**: Mathematicians study "partial actions," where a symmetry-like operation only acts on part of a structure and is undefined elsewhere. This paper shows that any such partial action can always be extended to a full action in a minimal, canonical way, and it does this in a very general setting where objects need not be ordinary vector spaces. The proofs are carried out largely with diagrams of strings, a standard tool for reasoning about such settings.
- **Why it matters**: The result generalizes a known theorem about partial actions of Hopf algebras (a classical globalization theorem) to a much broader framework, which the text says includes graded, super, and anyonic vector spaces as well as abelian groups. Its wider significance beyond this framework is not stated in the text, so the connections to other areas are unclear from the text alone.
- **Background needed**: - Algebra: a vector space (or object) with a multiplication; an algebra is the basic object here.
- Hopf algebra: an algebra with extra structure (comultiplication, antipode) that lets it act on other algebras, generalizing group symmetries.
- Partial action: a symmetry that is only defined on part of the object, so it may not compose cleanly.
- Globalization (enveloping action): extending a partial action to a full action in a universal, minimal way.
- Monoidal category: a setting where objects can be "multiplied" via a tensor product; braided means there is a consistent way to swap factors, which need not be symmetric.
- Abelian and left closed: technical conditions ensuring kernels, cokernels and internal homs behave well.
- Convolution algebra [H,A]: a standard algebra built from maps between H and A.
- String diagrams: a graphical notation for morphisms in monoidal categories. · level: research-level

<details><summary>Original abstract</summary>

We prove that, in a braided monoidal category that is abelian and left closed, every partial action of a Hopf algebra $H$ on an algebra $A$ has a minimal enveloping action, which is unique up to a unique isomorphism and terminal among all enveloping actions. This enveloping action lies inside the convolution algebra $[H,A]$, and its construction is functorial. The braiding need not be symmetric, and most proofs use string diagrams. Over vector spaces this result recovers the classical globalization theorem for partial actions of Hopf algebras; graded, super and anyonic vector spaces give further examples, as do abelian groups, whose tensor product is not exact.

</details>

### [Generalized Electrical Lie Algebras and Model Wonderful Varieties](https://arxiv.org/abs/2612.07548)
*Zhenyu Zhou* · `math.RT` · arXiv:2612.07548v1 · relevance 0.21

- **In one sentence**: For each complex simple Lie algebra, the paper realizes generalized electrical Lie subalgebras (edge-type, with arbitrary edge parameters) inside it, classifies such tuples in simply laced types, and identifies their conjugacy-family closure in a Grassmannian with a model wonderful variety.
- **In plain words**: This paper is about a family of special subspaces built from the symmetry structure of a Lie algebra, a mathematical object describing continuous symmetries. The authors show these subspaces can be realized inside the algebra, count and describe them in the simply laced cases, and show that the collection of all their conjugates forms a geometric shape (a variety) that matches a known standard object called a model wonderful variety. The abstract also says that in every irreducible representation, the vectors killed by one of these subalgebras form a one-dimensional space.
- **Why it matters**: The result links a concrete family of Lie subalgebras to a well-studied class of algebraic varieties, which may be of interest to researchers in representation theory and algebraic geometry. The abstract does not spell out applications beyond these connections, so the wider significance is unclear from the text alone.
- **Background needed**: - Lie algebra: a vector space with a bracket operation that encodes continuous symmetry.
- Simple and simply laced Lie algebras: the basic building blocks of Lie theory; simply laced means the types A, D, E.
- Nilpotent orbit (minimal): a special family of elements that "shrink" under scaling; the minimal one is the smallest nonzero such family.
- Subalgebra: a subset closed under the bracket, forming a smaller Lie algebra.
- Grassmannian: the space of all subspaces of a fixed dimension, used here as the ambient space.
- Wonderful variety: a compactification of a group-related space with a nice boundary structure; model wonderful varieties are standard special cases.
- Representation (irreducible module): a way the Lie algebra acts on vectors by linear maps. · level: research-level

<details><summary>Original abstract</summary>

For each finite-dimensional complex simple Lie algebra $\mathfrak g$, we realize the generalized electrical Lie algebras of edge type with arbitrary edge parameters as Lie subalgebras of $\mathfrak g$. In simply laced types, we classify ordered triangular tuples whose entries in the minimal nilpotent orbit and commute at nonadjacent vertices. The variety of such tuples is explicitly isomorphic to the product of the negative maximal unipotent group and the affine space of edge parameters. For every simply connected algebraic group $G$ whose Lie algebra is $\mathfrak g$, the conjugates of electrical Lie subalgebras constructed in this paper under $G$ form a closed subvariety of the Grassmannian $\operatorname{Gr}_N(\mathfrak g)$. This subvariety is isomorphic as a $G$-variety to the model wonderful variety of $G$. We describe its the boundary divisors and $G$-orbits. In every finite-dimensional irreducible $\mathfrak g$-module, the subspace of vectors annihilated by one of these subalgebra is one-dimensional.

</details>

## Representation theory

### [Quasicentral approximation properties for actions of unitary tensor categories](https://arxiv.org/abs/2612.07496)
*Sergio Gir\'on Pacheco, Kan Kitamura, Robert Neagu* · `math.OA` · arXiv:2612.07496v1 · relevance 0.16

- **In one sentence**: The paper introduces amenability-type conditions (including the "amplified QAP") for actions of unitary tensor categories on C*-algebras, and relates them to known characterisations of amenability and to structural results for Kirchberg algebras.
- **In plain words**: The paper studies a generalised notion of "amenability," a term for objects that are mild or well-behaved in a precise sense, applied to symmetry-like structures (unitary tensor categories) acting on operator algebras, which are collections of operators used to model quantum systems. The authors define a property they call the amplified QAP and show it agrees with existing versions of amenability for groups, Fell bundles and discrete quantum groups. They also show that, under this property, certain ways of completing these algebras give the same result, and that such actions can be related to a standard, simpler form on Kirchberg algebras.
- **Why it matters**: The work offers a unified framework that recovers known amenability criteria across several settings, which may help classify actions on C*-algebras. Its practical reach beyond the specialist community is not stated in the text, so the broader significance is uncertain.
- **Background needed**: - C*-algebra: a algebra of bounded operators on a Hilbert space, the basic setting for quantum mechanics-style mathematics.
- Amenability: a classical property of groups (roughly, admitting approximately invariant averages); extended here to other structures.
- Group action on an algebra: a way a group's symmetries act on the algebra by automorphisms.
- Tensor category: an algebraic structure generalising groups and their representations, with a way of "multiplying" objects.
- Unitary tensor category: a tensor category with compatible adjoint (star) structure, as in representation theory of quantum symmetries.
- Kirchberg algebra: a well-behaved, nuclear, purely infinite simple C*-algebra, classified by K-theory.
- KK-equivalence and O-infinity absorption: ways of saying two actions are equivalent in a homotopy-type sense, and an action is "stable" in a specific absorbing sense.
- Fell bundle and discrete quantum group: generalisations of groups and graded algebras used in operator algebra theory. · level: research-level

<details><summary>Original abstract</summary>

In this article, we introduce and study amenability type conditions for actions of unitary tensor categories on C*-algebras. We call one of these properties the amplified QAP. In particular, we show it coincides with known characterisations of amenability in various contexts such as group actions, Fell bundles, or actions of discrete quantum groups. Among many desirable properties which are reminiscent of the classical notion of amenability in C*-dynamics, we show that the amplified QAP yields that certain reduced and universal C*-completions coincide. Moreover, we prove that any action on a nuclear C*-algebra which has the amplified QAP is $KK^\mathcal{C}$-equivalent to an outer, $\mathcal{O}_\infty$-absorbing action on a Kirchberg algebra which has the amplified QAP. As a consequence, we obtain large classes of actions with the amplified QAP on Kirchberg algebras.

</details>

### [Stencil products of quivers and actions of $\ell$-complexes](https://arxiv.org/abs/2612.06895)
*Shashank Pratap Singh* · `math.QA` · arXiv:2612.06895v1 · relevance 0.13

- **In one sentence**: The paper defines a family of "stencil" products on quiver representations, classifies which stencils give unital associative products, and builds a tensor category of ℓ-complexes at roots of unity that acts on representations of shorter directed cycles.
- **In plain words**: The paper studies a way of combining mathematical objects built from directed graphs (quivers) by gluing copies of them along a small shared pattern, called a stencil. It finds that only four simple stencils give a clean, well-behaved combining rule, and it studies how certain operators on these graphs can be combined under that rule. When the twist parameter is a root of unity, the author reports that these combinations form a tensor category, and it connects this to known constructions for Taft algebras.
- **Why it matters**: The text supports a modest claim: it gives an algebraic framework that unifies several product constructions and recovers known twists of Taft algebras, which are standard objects in Hopf algebra theory. Its wider significance beyond that area is not shown in the text, so I cannot say how far it will reach.
- **Background needed**: - Quiver: a directed graph with vertices and arrows; a representation assigns vector spaces to vertices and linear maps to arrows.
- Path algebra: the algebra of all paths (sequences of arrows) in a quiver, with composition as multiplication.
- Derivation with a twist: a rule that behaves like differentiation, d/dt, but with a scalar q that changes how products are differentiated.
- Root of unity of order ℓ: a number q with q^ℓ = 1; this makes ∂^ℓ = 0 a constraint that the construction preserves.
- Tensor category: a category with a product that is associative up to isomorphism and has a unit, roughly a setting where objects can be multiplied like tensors.
- Taft algebra: a finite-dimensional Hopf algebra built from a root of unity, used as a standard example in quantum group theory.
- Abelian category with enough projectives: a setting from homological algebra where modules can be resolved by projective objects. · level: research-level

<details><summary>Original abstract</summary>

Given a quiver $U$ (a stencil), we define a product $G\otimes_U H$: a copy of $G$ for each map $U\to H$ and a copy of $H$ for each map $U\to G$, glued along the images of $U$. Exactly four stencils give a unital, associative product: the empty quiver, a vertex, an arrow, and a loop. Two give closed products: the vertex gives the box product, and the arrow gives what we call the incidence product. In the box product, vertex counts multiply and arrow counts obey the Leibniz rule; in the incidence product, arrow counts multiply and vertex counts obey it up to an error term from the glued endpoints. We then ask which path-algebra operators obey such a rule: a twisted derivation shortening paths by one arrow and sending a generator of the arrows to $1$ (as $d/dt$ sends $t$ to $1$) exists only on unions of directed cycles. Transposing its Leibniz rule gives a tensor product of representations of directed cycles, yielding a representation of the box product of the cycles with arrows weighted by powers of the twist scalar $q$. When $q$ is a root of unity of order $\ell$, this product preserves $\partial^\ell=0$ on the arrow operator $\partial$, so $\ell$-complexes form a tensor category. This tensor category acts on representations of shorter directed cycles, preserving exactly the relations $p(\partial^\ell)=0$ for polynomials $p$. When the shorter length divides $\ell$ and $p$ splits, the module category is exact if and only if $p$ has distinct roots. The truncated exponential of $\partial$ is multiplicative on tensor products up to one factor, which recovers known twists of Taft algebras. From an autoequivalence $T$ of an abelian category with enough projectives, an extension of the identity by $T$, and maps $P\to T^\ell P$ on projectives, we construct actions of $\ell$-complexes whose associativity is corrected by this factor.

</details>

## Number theory

### [Lang conjecture on the number of integral points for some families of elliptic curves](https://arxiv.org/abs/2612.06353)
*Camille Amoyal* · `math.NT` · arXiv:2612.06353v1 · relevance 0.35

- **In one sentence**: Applies the uniform Mordell-Lang theorem for semiabelian varieties (due to Han, Luo and Yu) to bound the number of integral points on elliptic curves, obtaining Lang-type bounds for certain families including the Legendre family.
- **In plain words**: The paper studies elliptic curves, which are smooth curves given by cubic equations, and asks how many points on them have whole-number coordinates. It uses a recent general result about how many special points such curves can contain and turns it into explicit limits on those counts. For some families of curves, including the Legendre family, the limits take the form that a well-known conjecture of Serge Lang predicts.
- **Why it matters**: Counting integral points is a classical question in Diophantine geometry, the study of integer and rational solutions to polynomial equations. The text reports bounds of the form Lang's conjecture predicts for specific families, but it does not claim to prove the conjecture in general, so its scope is limited to those families.
- **Background needed**: - Elliptic curve: a smooth cubic curve with a group structure on its points, used widely in number theory.
- Integral point: a point on a curve whose coordinates are both whole numbers.
- Legendre family: a standard one-parameter family of elliptic curves, written in a specific form with a parameter lambda.
- Mordell-Lang conjecture: a theorem-level statement that a curve inside a group contains only finitely many points from a finitely generated subgroup, plus translates; the uniform version bounds this independently of the curve's details.
- Semiabelian variety: a generalization of abelian varieties (like elliptic curves) that includes multiplicative tori.
- Lang's conjecture: a prediction that the number of integral points on a curve is controlled by quantities like its genus and the number of points removed from it. · level: research-level

<details><summary>Original abstract</summary>

In this article, we apply a theorem of Han-Luo-Yu establishing the uniform Mordell-Lang conjecture for semiabelian varieties to derive bounds for the number of integral points on elliptic curves. In particular, for certain families of elliptic curves, including the Legendre family, we obtain bounds of the form predicted by Lang's conjecture.

</details>

### [On the arithmetic of integral points on elliptic curves](https://arxiv.org/abs/2612.06352)
*Camille Amoyal* · `math.NT` · arXiv:2612.06352v1 · relevance 0.33

- **In one sentence**: The paper builds arithmetic Galois closures for cubic covers of elliptic curves (with a rational 2-torsion point) by genus-two curves ramified over one point, computes Jacobian ranks of the twists via explicit Chevalley-Weil descent, and uses the uniform Mordell-Lang theorem to bound integral points on Legendre and general elliptic curves.
- **In plain words**: The paper is about counting whole-number-like solutions, called integral points, on elliptic curves, which are smooth curves defined by cubic equations. The authors study special cubic maps from these curves to more complicated curves, work out the algebraic structure behind them, and use that to derive limits on how many integral points can exist. The text suggests these limits are proved for Legendre curves and then for general elliptic curves under some conditions.
- **Why it matters**: Bounding integral points on elliptic curves is a classical question tied to Lang's and Schmidt's conjectures, so progress here is relevant to that area. The text does not show how large an advance this is relative to earlier results, so its significance beyond the specialist community is unclear.
- **Background needed**: - Elliptic curve: a smooth cubic curve with a group structure on its points, used widely in number theory and cryptography.
- Integral point: a point whose coordinates are both whole numbers (or more generally lie in a ring of integers); there are only finitely many on a curve of this kind.
- Rational point of order two: a point with rational coordinates that, added to itself, gives the identity; a 2-torsion point.
- Genus: a count of holes in a curve's surface; genus two is the first case beyond elliptic curves.
- Jacobian and rank: the Jacobian is an abelian variety attached to a curve; its rank measures how many independent rational points it has.
- Galois closure: the smallest Galois extension of the field containing all the relevant roots.
- Chevalley-Weil theorem: a result describing how rational points on a cover relate to points on the base curve over a number field.
- Mordell-Lang theorem: states that rational points on a subvariety of a commutative algebraic group form a finite union of translates of subgroups; the uniform version bounds this uniformly over families.
- Lang's and Schmidt's conjectures: predicted bounds on the number of integral points on elliptic curves in terms of the field and the point's denominators. · level: research-level

<details><summary>Original abstract</summary>

In this article, we study cubic covers of elliptic curves with a rational point of order two by genus-two curves, ramified above a single rational point. We construct their arithmetic Galois closures and determine the ranks of the Jacobians of the twists arising from an explicit version of the Chevalley-Weil descent theorem. Then, we apply the uniform Mordell-Lang theorem for curves in order to derive bounds for the number of integral points on Legendre elliptic curves, and then for a general elliptic curve. In particular, for a fixed $\epsilon > 0$, at least one of the bound predicted by Lang's conjecture and Schmidt's conjecture is satisfied, and Schmidt's conjecture holds for elliptic curves $E/K$ containing a non-trivial K-rational torsion point.

</details>

## Algebraic geometry

### [A Tropical Second Main Theorem for Hypersurfaces without Nondegeneracy](https://arxiv.org/abs/2612.06795)
*Bo Huang, Tingbin Cao* · `math.AG` · arXiv:2612.06795v1 · relevance 0.10

- **In one sentence**: The paper proves a tropical version of Shiffman's defect relation (the second main theorem for hypersurfaces, previously established in the complex setting by Ru), with no nondegeneracy or growth assumptions, and derives a total defect bound of n+1 for nonconstant tropical holomorphic maps.
- **In plain words**: This is about "tropical" geometry, a simplified version of geometry where multiplication becomes addition and curves become piecewise-linear shapes made of straight segments. The authors study maps into a tropical projective space that cross a set of tropical hypersurfaces in general position, and they show a limit on how much the map can "miss" those hypersurfaces in total. The bound is n+1, and the text gives examples suggesting this number cannot be made smaller.
- **Why it matters**: It carries a known complex-analysis result (Shiffman's conjecture, proved by Ru) over to the tropical setting, which is a rapidly developing bridge between algebraic geometry and combinatorics. The text does not say what further consequences this has, so its wider importance is unclear from the abstract alone.
- **Background needed**: - Tropical geometry: a piecewise-linear analogue of algebraic geometry, where polynomials are replaced by max/min-plus expressions.
- Tropical hypersurface: the set of points where the maximum in a tropical polynomial is attained at least twice; it looks like a network of straight-edged polyhedral pieces.
- Holomorphic map / value distribution: a way of studying how a function's values hit or avoid given target sets; Nevanlinna theory is the classical framework.
- Second main theorem and defect: a quantitative bound saying a map cannot avoid too many target hypersurfaces; the "defect" measures how much of each target is missed.
- General position: the hypersurfaces are in sufficiently generic arrangement that no unwanted degeneracies occur.
- Resultant: an algebraic tool that tests whether several polynomials share a common solution.
- Jensen formula: a classical identity relating a function's average on a circle to its zeros. · level: research-level

<details><summary>Original abstract</summary>

We prove the tropical analogue of the second main theorem for hypersurfaces, that is, of the defect relation conjectured by Shiffman and proved by Ru. More precisely, for a tropical holomorphic map $f: \mathbb{R}^k\to\mathbb{TP}^n$ intersecting tropical hypersurfaces in general position, we establish the corresponding second main theorem without any nondegeneracy hypothesis on the map and without any growth condition. We first prove a correspondence between tropical hypersurfaces in general position and complex homogeneous polynomials, then use the multivariate resultant to establish an inequality for the support functions, and finally use the tropical Jensen formula to obtain the second main theorem. As a direct corollary, the total defect of a nonconstant tropical holomorphic map is bounded above by $n+1$. We give examples that this constant cannot be lowered.

</details>

### [The geometry of a Verra fourfold through its Pfaffian cubic model](https://arxiv.org/abs/2612.06713)
*Elena Sammarco* · `math.AG` · arXiv:2612.06713v1 · relevance 0.08

- **In one sentence**: The paper gives explicit cubic-form formulas for a birational map from a general Pfaffian cubic fourfold in C_{2,3} to its associated Verra fourfold, answering a question of Galluzzi and van Geemen, and uses a family of rational surfaces inside the Verra fourfold to give a direct geometric proof that the Verra fourfold is rational.</one_liner>
<parameter name="plain">This paper studies two related shapes of higher-dimensional algebraic geometry, a special kind of cubic fourfold and a companion object called a Verra fourfold. The authors write down explicit formulas that translate between the two, which had been asked as an open question by Galluzzi and van Geemen. Using those formulas, they find two families of simple surfaces inside the Verra fourfold and show that these give a direct geometric argument that the Verra fourfold is rational, meaning it can be parametrized by rational functions.
- **Why it matters**: The work answers a specific published question and replaces an existing rationality result with a concrete geometric construction, which is of interest to specialists studying cubic fourfolds and their relatives. The text does not make wider claims, so its reach beyond this subfield is unclear from the abstract alone.
- **Background needed**: - Fourfold: a complex algebraic variety of dimension four, defined by polynomial equations.
- Cubic fourfold: a fourfold cut out by a single cubic polynomial in five projective variables.
- Pfaffian cubic: a cubic whose equation can be written as the Pfaffian (a determinant-like expression) of a matrix of linear forms; C_{2,3} denotes a particular family of these.
- Birational map: an invertible correspondence between two varieties that is defined except on small subsets; it means the two share the same function field.
- Rational variety: one birationally equivalent to projective space, so it can be parametrized by rational functions.
- Rational section / covering involution: a surface that maps birationally onto a base, and a symmetry swapping the two sheets of a double cover. · level: research-level

<details><summary>Original abstract</summary>

We exhibit explicit cubic forms defining a birational map from a general Pfaffian cubic fourfold $X$ in $\mathcal C_{2,3}$ to its associated Verra fourfold $V_4$, answering a question of Galluzzi and van Geemen. By varying a line in the plane contained in $X$, we obtain two families of rational surfaces in $V_4$ exchanged by the covering involution. Since each of these surfaces gives a rational section of the second projection, we obtain a direct geometric proof of the rationality of $V_4$.

</details>

## Topology

### [Velo\v{c}ech: Fast computation of \v{C}ech persistent homology in high dimension](https://arxiv.org/abs/2612.07128)
*H{\aa}vard Bakke Bjerkevik, Barbara Giunti, Anna Schenfisch et al.* · `cs.CG` · arXiv:2612.07128v1 · relevance 0.18

- **In one sentence**: The paper gives an exact (not approximate) way to compute Čech persistent homology by restricting the reduction to "uncrowded" simplices whose minimum enclosing balls have empty interiors, and reports large speed-ups over prior software in ambient dimension above four.
- **In plain words**: This paper is about a standard but very costly calculation in topological data analysis: finding the shapes and holes that appear in a cloud of points as you grow balls around them. Instead of approximating the answer with a simpler version, the authors show the exact answer can be read from a smaller subset of the pieces, which they call uncrowded simplices. Using only those pieces, plus other optimizations, they report that their software is faster and uses less memory than earlier tools when the data has more than four dimensions, often by about two orders of magnitude.
- **Why it matters**: Čech persistence is a theoretically natural way to summarize the shape of point-cloud data, but it has been hard to compute exactly in high dimensions, so a faster exact method could make it practical for more datasets. The text reports benchmark comparisons only; it does not show how broadly the speed-ups hold on other kinds of data.
- **Background needed**: - Point cloud: a set of data points in space, such as measurements treated as coordinates.
- Simplex: a basic building block made of vertices, e.g. a point, an edge between two points, a filled triangle, and so on.
- Čech filtration: a growing family of shapes built by drawing balls of increasing radius around points and recording which groups of balls overlap.
- Persistent homology: a method that tracks which holes or loops appear and disappear as the radius grows; the resulting list of birth and death times is the "barcode".
- Minimum enclosing ball: the smallest ball that contains all vertices of a simplex.
- Ambient dimension: the number of coordinates each data point has.
- Reduction (matrix reduction): the core linear-algebra step that computes the barcode from the boundary structure of the simplices. · level: research-level

<details><summary>Original abstract</summary>

Computing the persistent homology of a \v{C}ech filtration is an infamously expensive task. A common approach to this problem is to identify a subfiltration whose persistence approximates the true solution. Here, we instead take an exact approach and show that the \v{C}ech persistence barcode corresponds bijectively to a pairing of the set of simplices whose minimum enclosing balls have empty interiors, which we call uncrowded simplices. Identifying these simplices and using only them in the reduction, together with other optimization and geometrical tricks, provides a considerable speed-up in computation. We tested running time and memory usage against previous software, finding that as soon as the ambient dimension is greater than four, our method is more efficient on all fronts, usually by two orders of magnitude.

</details>

### [Family Seiberg-Witten invariant and Symplectic mapping class group on 4-manifolds with concave boundaries](https://arxiv.org/abs/2612.06671)
*Yi Du* · `math.GT` · arXiv:2612.06671v1 · relevance 0.12

- **In one sentence**: Using family Seiberg-Witten theory, the paper shows that boundary Dehn twists on the complement of a (-2)-sphere in closed symplectic 4-manifolds, with concave boundary, have infinite order in the relative symplectic mapping class group yet finite order in the relative smooth mapping class group.
- **In plain words**: This paper studies a family of shapes in four-dimensional space, specifically closed symplectic 4-manifolds (smooth spaces carrying a compatible way of measuring area) with a special embedded sphere removed. A "Dehn twist" is a standard way of cutting a space and twisting one side around before regluing it, and the question is whether repeating that twist ever returns to the start. The authors report a wide range of such spaces where repeating the twist never returns to the start when symplectic structure is respected, but it does return after finitely many repeats when only the smooth shape is considered.
- **Why it matters**: The result shows that the symplectic and smooth versions of this mapping class group can differ sharply in this setting, which is a question about how much extra structure symplectic geometry imposes on the topology. The text does not say what broader consequences follow, so the wider significance is uncertain from the abstract alone.
- **Background needed**: - Symplectic 4-manifold: a smooth four-dimensional space with a closed, non-degenerate 2-form (a way of measuring oriented area), which underlies classical mechanics and geometry.
- Symplectic sphere of self-intersection -2: an embedded, area-preserving 2-sphere that, in the smooth setting, is the kind of sphere appearing in Milnor-type or Lefschetz-type configurations.
- Concave boundary: the boundary of the complement of a tubular neighborhood (a thin tube around the sphere) is of a specific contact-geometric type.
- Dehn twist: cutting along a loop or boundary and regluing with a full rotation; its order is the number of repetitions needed to return to the identity map up to isotopy.
- Mapping class group: the group of symmetries of a space up to continuous deformation; "relative" means symmetries fixing the boundary.
- Seiberg-Witten theory: a gauge-theoretic invariant of smooth 4-manifolds; "family" version studies parametrized families of such invariants. · level: research-level

<details><summary>Original abstract</summary>

Let $(M,\omega)$ be a closed symplectic $4$-manifold and let $C\subset M$ be a symplectic sphere of self-intersection $-2$. We study the boundary Dehn twists on the complement of a tubular neighborhood of $C$ in $(M,\omega)$. Using family Seiberg-Witten theory, we get a wide variety of symplectic $4$-manifolds with concave boundaries such that the boundary Dehn twist has infinite order in the relative symplectic mapping class group but finite order in the relative smooth mapping class group.

</details>

## Dynamical systems

### [Random Attractors and Synchronization for Singular SPDEs](https://arxiv.org/abs/2612.07482)
*Alexandra Blessing Neam\c{t}u, Mazyar Ghani Varzaneh* · `math.PR` · arXiv:2612.07482v1 · relevance 0.10

- **In one sentence**: The paper builds random dynamical systems for singular stochastic PDEs with nonlinear multiplicative noise (generalised parabolic Anderson model and massive dynamical sine-Gordon), proves existence of compact random pullback attractors for mu<0, and studies when these attractors collapse to a single point and solutions synchronize.
- **In plain words**: The paper studies equations that describe how a quantity spreads and evolves in space and time while being randomly shaken by noise rough enough that ordinary calculus fails. The authors show that, when a damping-type parameter is negative, solutions settle into a bounded random "long-run" set, and for sufficiently negative values, different starting points are pulled together so they track each other. The main tools are a rough-path-style theory of regularity structures and pathwise estimates.
- **Why it matters**: Random attractors describe long-term behaviour of noisy systems, so results on when they are unique and when solutions synchronize are of interest to people studying stochastic dynamics and noisy physical models. The text does not discuss applications beyond these two model equations, so wider impact is unclear from the abstract alone.
- **Background needed**: - Stochastic PDE: a partial differential equation with a random noise term, here very rough in space and/or time.
- Random attractor: a random set that solutions are eventually drawn into, describing long-run behaviour under noise.
- Pullback attractor: a long-run set defined by starting the system far in the past and looking at where it lands at the present time.
- Synchronization: different solutions driven by the same noise converge to one another over time.
- Regularity structures: a theory (Hairer) for giving meaning to equations whose noise is too rough for classical solutions.
- Parabolic Anderson model: a diffusion equation with a random potential, used as a model in physics and probability.
- Sine-Gordon equation: a nonlinear wave equation from physics with sine-shaped nonlinearity.
- Ito formulation: a standard way of writing stochastic equations with white noise in time, used in the case H = 1/2. · level: research-level

<details><summary>Original abstract</summary>

We study random attractors and synchronization for singular stochastic partial differential equations with nonlinear multiplicative noise. Our main applications are the generalised parabolic Anderson model driven by temporally fractional Gaussian noise and the massive dynamical sine--Gordon equation, formulated through its transformed remainder. For bounded, sufficiently regular multiplicative coefficients, we construct random dynamical systems using regularity structures and stationary enhanced models with ergodic time-one noise shifts. Pathwise a priori estimates and spatial regularisation yield tempered absorbing sets and unique compact random pullback attractors whenever the linear drift parameter satisfies $\mu<0$. We further derive estimates for the reconstructed derivative of the solution map that quantify its dependence on $\mu$ and control the time-one Lipschitz constants on absorbing sets. For sufficiently negative $\mu$, ergodic averaging yields singleton random attractors and almost-sure exponential synchronization along pullback iterates. In the white-in-time case $H=\frac12$, we identify gPAM with its It\^o formulation and establish synchronization for every $\mu<0$.

</details>

### [A two-point test for inertial manifolds in chaotic reaction-diffusion chains](https://arxiv.org/abs/2612.07829)
*Pavel V. Kuptsov* · `nlin.CD` · arXiv:2612.07829v1 · relevance 0.08

- **In one sentence**: A numerical two-point test that checks whether tangent subspaces at nearby states of a chaotic reaction-diffusion chain are consistent with a low-dimensional inertial manifold, offered as a complement to the existing angle test.
- **In plain words**: The paper asks how many dimensions are needed to describe the long-run behaviour of certain chaotic systems that evolve in space and time, such as chains of coupled chemical or electrical oscillators. The authors propose a test that compares the directions the system can move in at two nearby points on its attractor, checking whether they fit a smooth, low-dimensional surface. They apply it to three oscillator chains and report that its dimension estimates agree well with an existing method, the angle test.
- **Why it matters**: Inertial manifolds are a way to reduce a complicated system to a simpler, low-dimensional description without losing its long-term behaviour, which matters for modelling and computation. The paper adds a second, independent numerical check for whether such a manifold exists, though the text only reports agreement on three example systems.
- **Background needed**: - Dynamical system: a rule describing how a state changes over time; a chaotic one is highly sensitive to starting conditions.
- Attractor: the set of states a system settles into over time.
- Reaction-diffusion chain: a row of coupled units where local reactions and spreading between neighbours both act.
- Inertial manifold: a smooth, finite-dimensional surface that the long-term dynamics eventually collapse onto.
- Lyapunov vectors: directions that describe how small perturbations grow or shrink under the dynamics.
- Tangent subspace: the set of directions a system can move in locally at a given state.
- Stuart-Landau, van der Pol, Brusselator: standard textbook models of oscillators and chemical reactions. · level: research-level

<details><summary>Original abstract</summary>

We propose a numerical two-point test for estimating the dimension of inertial manifolds in chaotic dynamical systems. While the previously developed angle test examines the hyperbolic separation of subspaces spanned by covariant Lyapunov vectors, the proposed method examines their consistency with the local nonlinear geometry of the attractor. Using the tangent subspaces at two nearby trajectory states, we account for the leading quadratic contribution to the deviation from the tangent space. For a sufficiently smooth inertial manifold, the resulting residual is expected to scale at least cubically with the distance between the states. The method requires no explicit computation of covariant Lyapunov vectors and can be implemented using orthogonal Lyapunov vectors. We apply the test to three chaotic reaction-diffusion chains consisting of Stuart-Landau oscillators, van der Pol oscillators, and Brusselators. In all three cases, the dimension estimates are in good agreement with those obtained using the angle test. The proposed test also reproduces finer features of the dependence of the diagnostic quantities on the trial dimension. A comparison of the three systems reveals that neither a low attractor dimension nor a nonsingular diffusion operator necessarily implies a low-dimensional inertial manifold. The two-point test provides additional numerical evidence for the existence of inertial manifolds based on their local geometry and serves as a complementary tool to the angle test.

</details>

## Combinatorics

### [Containers meets Park--Pham](https://arxiv.org/abs/2612.07914)
*Marcelo Campos, Xinbu Cheng* · `math.CO` · arXiv:2612.07914v1 · relevance 0.11

- **In one sentence**: The paper proves a hypergraph container lemma whose dependence on the parameters is logarithmic, and notes its use in bounding size Ramsey numbers and in random-graph universality results.
- **In plain words**: The paper is about a counting-style tool from discrete mathematics: a way to show that the sets of "forbidden" structures in a large system can be covered by a small number of manageable groups called containers. The authors prove a version of this tool whose strength scales only logarithmically with the key parameters. The text says the result has already been used by other researchers to improve bounds on two kinds of graph problems.
- **Why it matters**: The result is a technical tool rather than a headline finding, but the text reports that it has been applied to improve known bounds on size Ramsey numbers and to show that random graphs are universal for spanning graphs of bounded maximum degree. Its wider importance is limited to researchers in probabilistic combinatorics, as far as the text shows.
- **Background needed**: - Graph: a set of vertices joined by edges; a hypergraph generalises this so an edge can join more than two vertices.
- Random graph G(n,p): a graph on n vertices where each possible edge is included independently with probability p.
- "With high probability": holds with probability tending to 1 as n grows.
- Container lemma: a result saying every structure of a forbidden type is contained in one of a few carefully chosen large sets (containers), each with few such structures; it is used to count or bound independent sets and similar objects.
- Ramsey number: the smallest size of a complete graph forcing a monochromatic copy of a given graph under any two-colouring; size Ramsey numbers are a variant counting edges of the host graph.
- Universality: a graph contains every graph in a given family as a subgraph.
- Park–Pham: a theorem on the probability that a monotone property holds in a random subset, referenced in the title; the text itself does not explain its role. · level: research-level

<details><summary>Original abstract</summary>

We prove a hypergraph container lemma with logarithmic dependence on the parameters, which has significant applications in probabilistic combinatorics. In particular, it has been used by Campos, Dahia, Marciano and Mota to improve the best known bounds on the size Ramsey numbers of graphs with bounded maximum degree, and by Campos, Morris, Morris and Riordan to show that with high probability $G(n,p)$ is universal for spanning graphs of maximum degree $\Delta$ for all $p\geq n^{-\frac{2}{\Delta+2}+o(1)}$. The key tool in the proof is a container lemma of Campos and Samotij.

</details>

### [Modularity and hypercube characterizations for k-median graphs](https://arxiv.org/abs/2612.06800)
*Meilin Yan, Yan-Ting Xie, Zhaoman Huang et al.* · `math.CO` · arXiv:2612.06800v1 · relevance 0.10

- **In one sentence**: The paper shows that Q3⁻-free k-median graphs are modular and that finite r-regular K_{2,3}-free k-median graphs are hypercubes Q_r, extending Mulder's theorem on regular median graphs.
- **In plain words**: This paper studies a family of networks (graphs) built from points and connections, where a small set of special "median" points makes any three points have a well-behaved meeting point. The authors prove that if such a network avoids one particular small pattern (a cube with one corner removed), it has a looser but related property called modularity. They also show that if the network avoids another small pattern and every point has the same number of neighbours, it must be a hypercube, the standard high-dimensional cube.
- **Why it matters**: The results sharpen the known picture of k-median graphs by giving clear forbidden-pattern conditions under which they reduce to simpler classes, and they answer a question posed in the earlier paper that introduced them. The text does not indicate applications beyond graph theory.
- **Background needed**: - Graph: vertices (points) joined by edges (links); a shortest path is the fewest-links route.
- Induced subgraph: a pattern kept by taking some vertices and all links among them, with no extra links.
- Hypercube Q_r: vertices are r-bit strings, edges join strings differing in one bit.
- Median graph: any three vertices have exactly one vertex lying on shortest paths between each pair.
- Modular graph: any three vertices have at least one common vertex on those shortest paths (relaxes uniqueness).
- k-median graph: a graph with at least k special vertices that satisfy the median uniqueness condition with each of them.
- Q3⁻ and K_{2,3}: small specific patterns (a cube minus a corner; two vertices both joined to three others) used as forbidden shapes.
- Regular graph: every vertex has the same number of neighbours r.
- Mulder's theorem (1980): finite regular median graphs are hypercubes. · level: research-level

<details><summary>Original abstract</summary>

For some positive integer \(k\), Hellmuth and Thekkumpadan Puthiyaveedu (2025) introduced \(k\)-median graphs. A graph \(G\) with vertex set $V(G)$ is called \(k\)-median graph if there exist at least \(k\) distinct vertices \(\mu_1,\ldots,\mu_k\in V(G)\) such that, for all \(u,v\in V(G)\) and all \(1\leq i\leq k\), there is a unique vertex lying on a shortest path between each pair of vertices among \(\mu_i,u,v\). In particular \(k=|V(G)|\), \(G\) is exactly a median graph, which are the most well known and studied class of isometric subgraphs of hypercubes. If we relax the uniqueness condition in the definition of median graphs, then we get modular graphs, i.e., a graph $G$ is called \emph{modular} if every triple of its vertices has at least one common vertex on shortest paths between every pair of the triple. In this paper, first we prove that, for any positive integer $k$, every \(Q_3^{-}\)-free \(k\)-median graph is modular, where \(Q_3^{-}\) is the graph obtained from \(Q_3\) by deleting a vertex. Combined with known results, we give a positive answer to a problem in the paper mentioned above: every non-median \(k\)-median graph contains an induced \(Q_3^{-}\) or an induced \(K_{2,3}\). Furthermore, we show that, for any $k$, every finite \(r\)-regular \(K_{2,3}\)-free \(k\)-median graph is isomorphic to the hypercube \(Q_r\), which extends Mulder's classical theorem that every finite regular median graph is a hypercube [J. Graph Theory, 1980].

</details>

## Numerical analysis

### [Analysis of a N\'{e}d\'{e}lec Finite Element Method for Maxwell's Equations with Second-Harmonic Generation](https://arxiv.org/abs/2612.06595)
*Ansh Desai, Peter Monk* · `math.NA` · arXiv:2612.06595v1 · relevance 0.16

- **In one sentence**: The paper analyzes a Nédélec (curl-conforming) finite element discretization of a nonlinear Maxwell system modeling second-harmonic generation on a bounded smooth domain, proving existence of discrete solutions for small data and deriving quasi-optimal H(curl) error bounds and L^p/L^∞ convergence rates.
- **In plain words**: When intense light passes through certain materials, it can produce light at twice the original frequency, a effect called second-harmonic generation. This paper studies a computer method for simulating that effect inside a bounded region, and checks mathematically that the numerical solution exists and gets closer to the true answer as the mesh is refined. The authors also run numerical tests that show the predicted rate of convergence.
- **Why it matters**: Reliable simulation of nonlinear optics depends on having proofs that numerical methods are accurate, not just tests that they seem to work. The paper's main technical step, proving L^p bounds for the discrete linear Maxwell problem, is what makes the nonlinear terms controllable; the authors also point to possible extensions to non-smooth domains and scattering by nonlinear objects, though the text does not show these have been done.
- **Background needed**: - Maxwell's equations: the laws describing electric and magnetic fields and light.
- Nonlinear polarization: in strong light, a material's response is no longer proportional to the field, producing new frequencies (here, doubling).
- Finite element method: approximating a continuous field by piecewise simple functions on a mesh of small cells.
- Nédélec elements: a finite element space designed for fields whose curl (rotation) must behave well across cell boundaries.
- Sobolev/L^p spaces: function classes that measure smoothness and size; W^{1,p} regularity means the field and its first derivatives are controlled in an L^p sense.
- Quasi-optimality and convergence rates: the numerical error is within a constant factor of the best possible approximation, and shrinks at a stated power of the mesh size.
- Fixed point argument: a standard way to prove a nonlinear equation has a solution when the data are small enough. · level: research-level

<details><summary>Original abstract</summary>

When high-intensity light, for example from lasers, interacts with matter, the nonlinear polarization of the material can generate light at new frequencies. In second-harmonic generation, a quadratic polarization couples the electric field at the fundamental frequency to a field at twice that frequency. In this paper, we analyze a N\'{e}d\'{e}lec finite element method for the resulting pair of Maxwell equations on a bounded domain. We assume a smooth boundary to obtain the necessary $W^{1,p}$ regularity of the continuous fields used in the analysis, with $3<p\leq6$. The principal difficulty in the analysis is to control the quadratic terms in the curl-conforming finite element space. For this purpose, we prove $L^p$ bounds for the discrete linear Maxwell equation, and hence can apply a fixed point argument for boundary data sufficiently small relative to the susceptibility to verify the existence of a discrete solution and derive its approximation properties. These include quasi-optimality in $H(\operatorname{curl})$, and convergence rates in $L^p$, $L^\infty$, and $H(\operatorname{curl})$. We include numerical experiments to illustrate the predicted order of convergence and explore extensions to more general problems, including polyhedral/non-smooth domains and scattering by a bounded nonlinear object.

</details>

### [Solving ODEs for Nonlinear Dynamics with Symplectic and Geometric Integration](https://arxiv.org/abs/2612.07584)
*Christian Offen* · `math.NA` · arXiv:2612.07584v1 · relevance 0.14

- **In one sentence**: A handbook-style survey of structure-preserving numerical integrators for nonlinear ODEs, covering how methods that respect conservation laws and variational structure can give stable, accurate long-time simulations with large step sizes.
- **In plain words**: This is a textbook-style overview of computer methods for solving equations that describe how things move and change over time, such as swinging pendulums or planetary orbits. The central idea is to design the calculation so that it keeps built-in physical rules, like total energy, intact rather than letting small errors slowly accumulate. The text is a general guide to these methods; it does not report new experiments or specific numerical results.
- **Why it matters**: Simulations that run for very long periods often drift away from the true behaviour of the system, so methods that preserve its key properties are useful in fields such as celestial mechanics, molecular dynamics and engineering. The provided text is only a brief abstract, so its specific coverage and claims cannot be judged from it alone.
- **Background needed**: - Ordinary differential equation (ODE): a rule describing how a quantity changes over time, solved numerically by stepping forward in small time increments.
- Step size: the length of each time increment; larger steps save computing time but can reduce accuracy.
- Conservation law: a quantity, such as energy, that stays constant in an ideal system.
- Hamiltonian / symplectic structure: a mathematical framework for mechanical systems in which energy-like quantities and phase-space geometry are preserved.
- Variational principle: the idea that the motion follows from minimizing or extremizing a quantity (an action), a common basis for mechanics.
- Geometric (structure-preserving) integrator: a numerical method built to keep these properties exactly or nearly exactly. · level: intermediate

<details><summary>Original abstract</summary>

This handbook article discusses numerical methods for nonlinear differential equations with a specific focus on structure-preserving methods. Many differential equations exhibit geometric features that are related to conservation laws, such as energy conservation in autonomous, friction-less mechanical systems, or subtle properties such as that the equations of motions can be derived from a variational principle. A careful numerical treatment takes the special geometric structure into account, which can increase stability properties and accuracy in long-term simulations. This enables computational savings through large step-sizes and very long time horizons can be considered. The article adopts a handbook-style presentation of the material.

</details>

## Logic and foundations

### [Mathias Forcing and Hyperfiniteness](https://arxiv.org/abs/2612.07318)
*Ben-Zion Weltsch* · `math.LO` · arXiv:2612.07318v1 · relevance 0.19

- **In one sentence**: The paper shows that the equivalence of generics relation for Mathias forcing is hyperfinite, settling a case left open by earlier work on Smythe's question about classical real-adding forcing notions.
- **In plain words**: This paper is about a question in set theory, the branch of mathematics that studies infinite collections. Researchers build new "generic" versions of the number line by adding reals using a method called forcing, and they ask how hard it is to tell these extensions apart. The authors show that for one specific forcing method, Mathias forcing, the tool used to tell them apart behaves in a tidy, "hyperfinite" way.
- **Why it matters**: Smythe asked which standard forcing notions give hyperfinite relations, and earlier work covered nearly all of them except Mathias forcing; this paper closes that gap. The text does not say how far the result extends beyond this case, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - Forcing: a technique for building new models of set theory by adding objects (here, real numbers) to a universe.
- Generic filter: a collection of conditions that meets every dense set, used to define a generic extension.
- Equivalence of generics relation: a measure of how hard it is to separate extensions made from different generic filters for the same forcing.
- Borel equivalence relation: an equivalence relation on real numbers that is definable in a well-behaved (Borel) way.
- Hyperfiniteness: a regularity property saying the relation can be broken into a increasing sequence of finite-piece pieces, roughly "almost finite" in structure.
- Mathias forcing and random real forcing: two standard ways of adding real numbers; random real forcing is the one noted as not hyperfinite. · level: research-level

<details><summary>Original abstract</summary>

In recent years, Smythe introducted the equivalence of generics relation, which measures the complexity of separating generic extensions by distinct generic filters for a particular forcing. Hyperfiniteness is an important regularity property of Borel equivalence relations. Smythe asked which classical forcing notions adding reals yield a hyperfinite relation. Work of Chen, De Bondt, and Smythe has shown that nearly every such notion is hyperfinite, with the sole expection of Random real forcing. However, the methods in these works did not settle the case of Mathias forcing. In this paper, we confirm that Mathias forcing yields a hyperfinite relation.

</details>

### [Constructive Derivation of Three-Dimensional Axiomatic Geometry](https://arxiv.org/abs/2612.07178)
*Peter Fletcher* · `math.MG` · arXiv:2612.07178v1 · relevance 0.09

- **In one sentence**: A constructive (Bishop-style) reworking of Hilbert's axioms for three-dimensional geometry, covering Desargues' and Pascal's theorems, coordinates, area, inner products, and the link between geometric types and number systems.
- **In plain words**: This paper rebuilds the basic rules of three-dimensional geometry, the kind set out by Hilbert, but using only proof methods that build each result explicitly rather than relying on general existence arguments. The author works through a long list of classic geometry results and uses the rebuilt framework to study how different kinds of geometry correspond to different kinds of number system.
- **Why it matters**: Its main claimed contribution is a precise matching between geometric properties and algebraic number systems, which bears on the foundations of mathematics and on how geometry and arithmetic relate. The text does not show how far this link extends or what practical uses it might have, so its wider significance is unclear from the summary alone.
- **Background needed**: - Axiomatic geometry: building geometry from a small set of stated rules (axioms) and deriving everything else by logic.
- Hilbert's 'Foundations of Geometry': the standard early-20th-century axiom system this work adapts.
- Constructivism: a school of mathematics that accepts a result only when it can be explicitly constructed, not merely shown to be impossible to be false.
- Bishop-style constructivism: a particular, widely used constructive approach to analysis and algebra.
- Number systems: such as rational, real, or ordered fields, which are the algebraic objects geometry is matched against.
- Desargues' and Pascal's theorems: classic results about points and lines in projective geometry. · level: research-level

<details><summary>Original abstract</summary>

This study is a rigorous reconstruction of three-dimensional axiomatic geometry, from the standpoint of Bishop-style constructivism. The ground covered is roughly that of Hilbert's 'Foundations of Geometry', including analytic models of geometry, various topologies, Desargues' theorem, vectors and proportion, construction of number systems from geometry, coordinate systems, the theory of area of polygonal regions, Pascal's theorem, inner products, Pythagoras' theorem, the Euclidean and Archimedean theories of measurement, homomorphisms between geometries, completeness, and constructions using ruler and compasses. My axioms are constructive versions of Hilbert's. A special interest of this study is establishing the relationship between geometric concepts in space and algebraic concepts for numbers. It turns out that different types of geometry are equivalent to different types of number system.

</details>

## Mathematical physics

### [Integro-differential integrable equations for random matrices and directed polymers](https://arxiv.org/abs/2612.07346)
*Thomas Bothner, Mattia Cafasso, Amari Jaconelli et al.* · `math-ph` · arXiv:2612.07346v1 · relevance 0.15

- **In one sentence**: The paper derives integro-differential integrable systems (an AKNS-type system, a sigma-Painlevé IV version, and a non-abelian Merola-Ragnisco-Tu lattice) for a finite-temperature generalisation of the GUE Hermite kernel's Fredholm determinant, using operator-valued Riemann-Hilbert problems.
- **In plain words**: The paper studies a mathematical object that describes the statistics of random matrices, extended to a "finite temperature" version that also appears in models of directed polymers (random growing paths through a random environment). The authors show that this object satisfies a family of known integrable equations, but in a newer form that includes integrals as well as derivatives. They get these results with a method based on operator-valued Riemann-Hilbert problems.
- **Why it matters**: Integrable systems are a tightly structured class of equations with exact solutions, so linking them to random matrices and polymer models is of interest to mathematical physicists. The text does not show applications beyond these structural connections, so the practical reach is unclear from the abstract alone.
- **Background needed**: - Random matrices: matrices with random entries; the GUE (Gaussian Unitary Ensemble) is a standard example whose eigenvalue statistics are described by a "kernel".
- Fredholm determinant: a single number built from an integral kernel, used to compute probabilities for random systems.
- Integrable systems: nonlinear differential equations with exact, structured solutions (e.g. AKNS system, Painlevé equations).
- Painlevé equations: special second-order nonlinear equations that arise in random matrix theory.
- Directed polymers: models of random paths in a random environment, related to random matrix statistics at finite temperature.
- Riemann-Hilbert problem: a complex-analysis reformulation used to solve or analyse such equations; the "operator-valued" version works with operators instead of numbers.
- Integro-differential equation: an equation involving both derivatives and integrals. · level: research-level

<details><summary>Original abstract</summary>

We investigate a finite temperature generalisation of the GUE Hermite kernel and derive connections with integrable systems for the corresponding Fredholm determinant. In the most general case, we obtain an integro-differential version of the AKNS system. For a specific specialisation, an integro-differential version of the $\sigma$-Painlev\'e IV equation emerges, together with a non-abelian version of the Merola-Ragnisco-Tu lattice system. Our results are obtained by utilising operator-valued Riemann-Hilbert problems.

</details>

### [Quantum Fields and their Relative Entropy near Noncommutative Black Hole Horizons in Spherically Symmetric Spacetimes](https://arxiv.org/abs/2612.07497)
*Philipp Dorau, Albert Much, Rainer Verch* · `hep-th` · arXiv:2612.07497v1 · relevance 0.13

- **In one sentence**: The paper deforms quantum field theory on partially noncommutative spherically symmetric spacetimes via a generalized Rieffel product, and studies how a noncommutative 2-sphere affects the two-point function, angular cutoff, and modular-theory relative entropy of a free scalar field near a trapping horizon.
- **In plain words**: The paper asks what quantum fields look like near the edge of a black hole if space itself is slightly "fuzzy" at the smallest scales. The authors use a mathematical recipe that turns the ordinary round sphere into a noncommutative version, where the order of measurements matters, and apply it to a simple free quantum field along light rays leaving the horizon. They report that angular detail is limited by a cutoff, and that the measure of distinguishability between states (relative entropy) changes in each angular sector.
- **Why it matters**: The work sits at the meeting point of quantum gravity heuristics, black hole horizon thermodynamics, and algebraic quantum field theory, where relative entropy is linked to horizon area. The text does not show how far these deformation effects would carry to realistic physics, so their broader significance remains uncertain.
- **Background needed**: - Noncommutative geometry: coordinates whose products depend on order, so they cannot be simultaneously sharp; the parameter theta sets the scale.
- Fuzzy sphere (Madore): a finite-dimensional matrix model of a sphere with this kind of coordinate relation.
- Rieffel product: a way of deforming the multiplication of functions using a Poisson structure (a bracket describing how coordinates relate).
- Trapping horizon: a surface where light rays sent outward are pulled inward, the local analogue of a black hole edge.
- Two-point function: a correlation measuring how field values at two points are related; positivity is needed for a valid quantum state.
- Angular momentum sectors: decomposition of fields on a sphere into spherical harmonics labelled by l.
- Modular theory and relative entropy: tools from operator algebras that quantify how distinguishable a state is from a reference state; here linked to horizon area. · level: research-level

<details><summary>Original abstract</summary>

We introduce an algebraic deformation procedure to describe quantum field theory on partially noncommutative spherically symmetric spacetimes in regimes where Planck-scale effects are expected to become relevant. This procedure is based on the generalized Rieffel product and deforms the $2$-sphere into a noncommutative geometry determined by the sphere's Poisson structure and a real deformation parameter $\theta$. In particular, we show that the resulting noncommutative $2$-sphere reproduces the characteristic coordinate commutation relations of Madore's fuzzy sphere. We then apply the procedure to the scaling limit of a free scalar quantum field theory towards a null geodesic congruence emanating from the future outer trapping horizon of a general spherically symmetric spacetime. Up to second order in $\theta$, the deformed two-point function exhibits mode-dependent corrections that rescale each angular momentum sector by a factor $P_l(\theta)$. Requiring positivity of the corresponding state imposes a finite angular momentum cutoff, thereby confining the spherically deformed theory to a limited angular resolution. Moreover, using modular theory, we compute the relative entropy between the deformed state and its coherent excitations, and show that it decomposes into separate angular momentum sectors weighted by factors $0< P_l(\theta) \leq 1$, meaning that coherent excitations with nontrivial angular dependence become less distinguishable from the reference state than in the undeformed theory. This also leads to mode-dependent quantum corrections to the proportionality between the relative entropy and the horizon area.

</details>

## Optimization and control

### [A Model-Free Reinforcement Learning Algorithm for Exploratory Time-Inconsistent Stochastic Control Problems](https://arxiv.org/abs/2612.06995)
*Keyu Zhang* · `math.OC` · arXiv:2612.06995v1 · relevance 0.15

- **In one sentence**: The paper develops a model-free, continuous-time reinforcement learning method for entropy-regularized, time-inconsistent stochastic control problems, using an exploratory equilibrium HJB equation recast as a fixed-point problem and analyzing an Euler discretization with convergence guarantees over a finite horizon.
- **In plain words**: The paper studies how to teach a computer to make a sequence of decisions over time under randomness when the goal changes as time passes, so that a plan that looked best earlier may no longer look best later. The authors do not assume they know the underlying system's rules; they learn from observed state changes and rewards instead. They show how to turn the search for a good decision rule into a fixed-point computation, prove that a discretized version of it converges over a fixed time window, and test the resulting algorithm on a retirement withdrawal problem.
- **Why it matters**: Time-inconsistent problems arise in finance and economics, such as discounting that weights the near future differently from the distant future, so a learning method with convergence analysis for them may matter to those areas. The text reports only a single test case (retirement withdrawal), so its practical reach beyond that setting is not established here.
- **Background needed**: - Stochastic control: choosing actions over time when outcomes are partly random.
- Reinforcement learning: learning good decisions from trial-and-error feedback (rewards) rather than from a known model.
- Model-free: the method does not need the system's equations (drift, reward function) written down; it uses sampled transitions and rewards.
- Time inconsistency: an optimal plan made at one time may not stay optimal later, because the objective is weighted differently over time (e.g., non-exponential discounting). Equilibrium policies handle this by treating the future self as a game player.
- Entropy regularization: adds a bonus for keeping choices spread out, which encourages exploration.
- Hamilton–Jacobi–Bellman (HJB) equation: a partial differential equation whose solution characterizes optimal control; the "exploratory" version here adapts it to randomized policies.
- Fixed point: a solution that the iteration maps back to itself; Euler discretization approximates continuous time with small time steps. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we develop a model-free continuous-time reinforcement learning framework for general entropy-regularized time-inconsistent stochastic control problems with unknown drift and running reward. Utilizing the exploratory equilibrium Hamilton--Jacobi--Bellman (EEHJB) equation and probabilistic representations, we recast computing the equilibrium policy into a model-free fixed-point formulation using state transition samples and reward observations. We then construct a discrete-time scheme of the fixed-point formulation via Euler discretization and carry out a quantitative error analysis of the associated discrete operators, establishing theoretical convergence guarantees for approximating the equilibrium policy over an arbitrary finite horizon. Building upon these results, we devise a model-free learning algorithm and demonstrate its satisfactory performance in a finite-horizon retirement withdrawal problem under weighted discounting.

</details>

### [A line-search-free adaptive primal-dual algorithm with two decoupled multipliers for structured nonbilinear saddle-point problems](https://arxiv.org/abs/2612.06654)
*Xiaokai Chang, Jidong Deng, Junfeng Yang* · `math.OC` · arXiv:2612.06654v1 · relevance 0.14

- **In one sentence**: An adaptive, line-search-free primal-dual method with two decoupled multipliers for structured nonbilinear saddle-point problems, with ergodic O(1/N) rates, a corrected rate variant, and non-ergodic linear convergence under metric subregularity.
- **In plain words**: The paper studies a class of optimization problems where one must find a balance point between minimizing one quantity and maximizing another, under constraints, and the relationship between the two is not simply bilinear. The authors propose an iterative method whose step sizes are computed from information already available at each step, so it needs no line search and no prior knowledge of how steeply the problem changes. They prove the iterates converge globally and give convergence rates, and they report numerical tests on LASSO, random quadratically constrained quadratic programs, and kernel matrix learning.
- **Why it matters**: Step-size tuning is a practical bottleneck for first-order methods, so a rule that adapts automatically without knowing problem constants may be useful to practitioners in machine learning and large-scale optimization. The text does not indicate how the method compares with existing alternatives beyond the reported experiments, so its wider significance is unclear from this summary alone.
- **Background needed**: - Saddle-point problem: minimize over one set of variables while maximizing over another, often arising from constrained optimization via Lagrange multipliers.
- Primal-dual method: an iterative scheme alternating updates to the primal variables (the solution) and dual variables (multipliers for constraints).
- Step size: how far each iteration moves; too large can diverge, too small is slow. Line search is a trial-and-error way to choose it.
- Lipschitz constant: a measure of how fast a function's gradient can change; step rules often depend on it.
- Ergodic O(1/N) rate: averaged iterates' error shrinks roughly in proportion to 1/N after N steps.
- Metric subregularity: a growth condition on the residual near a solution that enables faster (linear) convergence.
- LASSO: a sparse regression method; QCQP: optimization with quadratic objective and quadratic constraints. · level: research-level

<details><summary>Original abstract</summary>

This paper studies a class of non-bilinear saddle-point problems and presents a novel adaptive variant of the primal-dual method with two-multiplier decoupling scheme. The averaging step and the two-multiplier structure allow the algorithm to exploit the latest available primal and dual information and to obtain an explicit step-size rule with a safeguard upper bound, so that the step sizes are computed from quantities already available at the current iterate, without line search or a priori knowledge of the local Lipschitz constants. We establish global convergence of the iterates and an ergodic O(1/N) convergence rate, measured by the residual associated with the weighted average of objective function values and the norm of the weighted average of the constraint residual vectors. Moreover, we derive a corrected ergodic O(1/N) convergence rate measured by the absolute objective error and equality residual. For the linear case, we further develop a step-size rule that removes the safeguard upper bound of step sizes. Under metric subregularity of the KKT residual, non-ergodic linear convergence results are established. Numerical experiments on LASSO, random quadratically constrained quadratic programs, and kernel matrix learning instances demonstrate the practical effectiveness of the proposed methods.

</details>

## Statistics theory

### [Optimal Regret-Inference Tradeoffs in Bandits: A Geometric Characterization](https://arxiv.org/abs/2612.06557)
*Wanteng Ma, T. Tony Cai, Yuting Wei* · `cs.LG` · arXiv:2612.06557v1 · relevance 0.10

- **In one sentence**: The paper derives a geometric lower bound on the product of the square root of expected regret and the expected width of valid confidence intervals in stochastic bandits, and shows matching procedures in several settings (two-armed, K-armed, fixed-action evaluation, linear, and Hölder-smooth nonparametric bandits).
- **In plain words**: When an algorithm chooses actions to earn high rewards, it also collects data that can be used to estimate quantities such as average payoffs with error bars. This paper studies the trade-off between these two goals: keeping regret (the reward lost compared with always picking the best option) low, and keeping confidence intervals short and reliable. It gives a general lower bound on how these two quantities must trade off and says the bound depends on the geometry of the action space, the reward class, and the target being estimated.
- **Why it matters**: Decision-making systems such as adaptive experiments and online trials need both good performance and valid statistical conclusions, and this work offers a unified way to quantify the cost of having both. The text does not indicate how the results are received or used beyond the theory, so its practical impact is unclear from the abstract alone.
- **Background needed**: - Multi-armed bandit: a sequential choice problem where each option (arm) gives an uncertain reward, and one must balance trying options with exploiting the best one.
- Regret: the total reward lost relative to always choosing the best action.
- Confidence interval: a range computed from data that should contain the true value with a stated probability (the coverage level).
- Expected interval length: the average width of such ranges; shorter means more precise.
- Lower bound: a mathematical limit showing no method can do better than a certain trade-off.
- Hölder smoothness: a measure of how smoothly the reward function changes, controlling how hard it is to learn. · level: research-level

<details><summary>Original abstract</summary>

In online decision-making problems, regret minimization and uncertainty quantificationvplace competing demands on the same policy: low regret favors near-optimal actions, whereas short confidence intervals require information along inferential directions that may incur large regret. While this tension has been observed in several settings, a general characterization has remained elusive. This paper provides the first unified characterization of this tradeoff under the general stochastic bandit framework. We establish a geometric lower bound on the product of the square root of expected regret and the expected length of confidence intervals with specified coverage. For linear functionals of the reward function, this bound is determined by a regret-priced separation coefficient, which measures how much the target can vary under local perturbations that are difficult to distinguish given the policy's regret budget. We instantiate this lower bound for two-armed and K-armed bandits, fixed-action evaluation, and linear bandits, and its extension to H\"older-smooth nonparametric bandits yields a smoothness-dependent power of regret in the corresponding product bound. In each setting, we construct procedures that attain these lower bounds over explicit ranges of target interval lengths, up to constants and confidence-level factors. Together, these results show how the geometry of the action space, the reward class, and the inferential target jointly determine the regret required for valid uncertainty quantification.

</details>

### [A proof and some consequences of the spherical cap conjecture](https://arxiv.org/abs/2612.06442)
*Jiashun Jin, Jiaming Li, Hu Tan et al.* · `math.MG` · arXiv:2612.06442v1 · relevance 0.08

- **In one sentence**: The paper proves Farber's 1968 spherical cap conjecture that D+1 equal caps on a sphere cover the most area when their centers form a regular simplex, extends it to 3 to D+1 caps with a uniqueness characterization, and derives consequences for Gaussian maxima, multiple testing, and Gaussian channel coding.
- **In plain words**: The paper concerns how to place a fixed number of equal-sized round patches on a sphere so that together they cover as much of the surface as possible. The authors show that when the number of patches is one more than the dimension, the best arrangement is the most symmetric one, a regular simplex (the generalization of an equilateral triangle or tetrahedron). They then use this geometric fact to draw conclusions about the largest value among correlated random variables, about statistical tests, and about signal design in communication.
- **Why it matters**: The result settles a conjecture that had been open since 1968, and the text says it links geometry to probability, statistics, and information theory. The statistical application (common cutoffs for one-sided Gaussian multiple testing with family-wise error control) is the part most likely to matter to practitioners, but the text gives only a summary, so the strength of those practical gains is not something I can assess from it.
- **Background needed**: - A spherical cap is the region of a sphere within a given angular distance of a center point, like a dome or a polar cap.
- A regular simplex is the equal-sided shape with D+1 corners in D dimensions (a triangle in 2D, a tetrahedron in 3D).
- Family-wise error rate (FWER) is the chance of making at least one false positive when running many tests at once.
- Gaussian (normal) random variables are the familiar bell-curve-distributed quantities; their correlation matrix describes how they move together.
- Stochastic dominance means one random quantity tends to take larger values than another across its whole distribution.
- Borell–Brascamp–Lieb inequality is a tool from convex geometry and analysis used to compare volumes and integrals; the text gives no detail beyond naming it.
- Shannon's signal question concerns how to choose equal-energy signals for a noisy channel so they are easy to tell apart. · level: research-level

<details><summary>Original abstract</summary>

We prove Farber's 1968 conjecture that, for every angular radius, $D+1$ congruent caps on $S^{D-1}$ cover the largest area when their centers form a regular simplex. We extend the comparison to $3\le N\le D+1$ caps and determine exactly when the maximizer is unique. In the intermediate range, the proof compares adjacent facets using the critical Borell--Brascamp--Lieb inequality and uses equality in this comparison to identify the regular simplex. The theorem has consequences in probability, statistics, and information theory. Conditioning on the Gaussian radius gives a geometric proof that the regular-simplex correlation matrix yields the stochastically largest maximum among Gaussian vectors with standard normal marginals. This gives sharp common cutoffs for one-sided Gaussian multiple testing under arbitrary correlations, with strong family-wise error rate (FWER) control in finite samples. The same cutoffs give valid global tests based on marginal screening scores in Gaussian linear regression. For Gaussian communication channels, we recover the weak simplex inequality that arose from Shannon's question about how to arrange equal-energy signals. The decoding result extends to noise with a radially nonincreasing density.

</details>

## Statistical methods and applications

### [Reliable tuning of unbiased Markov chain Monte Carlo](https://arxiv.org/abs/2612.07268)
*Tam\'as P. Papp, Sam Power* · `stat.CO` · arXiv:2612.07268v1 · relevance 0.38

- **In one sentence**: The paper proposes an automatic tuning procedure for unbiased MCMC based on coalescing couplings that targets a user-specified efficiency level, and corrects the over-optimistic performance estimates of such methods using parametric models.
- **In plain words**: The paper is about a family of computer sampling methods that produce estimates from random simulations without the usual bias that comes from stopping early. These methods run in parallel, but they are hard to set up well, and poor settings can go unnoticed. The authors offer an automatic way to adjust the settings toward a chosen efficiency goal, and a way to correct overly rosy estimates of how well the method is performing.
- **Why it matters**: Reliable settings and honest performance checks matter for anyone relying on these samplers for statistical inference. The text reports that the tuning matches the efficiency of standard (stationary) MCMC on a range of benchmarks and beats prior heuristics by several orders of magnitude in challenging cases; the full benchmark details are not in the given text, so the size of the practical gain is unclear from this summary alone.
- **Background needed**: - Markov chain Monte Carlo (MCMC): a way to draw samples from a complicated probability distribution by taking a random walk through possible values.
- Bias: a systematic error where estimates are consistently off target; "unbiased" means the average estimate is correct in expectation, even though each run is finite.
- Coupling: running two or more random walks so they are linked and eventually merge ("coalesce"), which allows the bias to be removed.
- Parallel inference: splitting the work across many processors at once.
- Tuning: choosing method settings (such as step sizes or run lengths) that control how efficiently the method uses computing time.
- Efficiency and overly optimistic estimates: how much accuracy per unit of computation, and the risk that a method's own performance report looks better than reality.
- Parametric models: simple mathematical curves with a few fitted parameters, here used to adjust the performance estimates. · level: research-level

<details><summary>Original abstract</summary>

Unbiased Markov chain Monte Carlo methods based on coalescing couplings of Markov chains enable principled, parallel inference. Yet tuning them well can be difficult, and tuning them badly can be difficult to detect. We address both of these practical difficulties. Firstly, we provide a robust automatic tuning procedure for unbiased Markov chain Monte Carlo that adapts to a user-specified efficiency target. Secondly, observing that standard estimators of the performance measures of unbiased Markov chain Monte Carlo tend to be overly optimistic, we enable reliable performance assessments by correcting this optimism using parametric models. Across a range of benchmarks, we demonstrate that the proposed tuning results in unbiased estimators that are as efficient as stationary Markov chain Monte Carlo ones. In challenging settings, the tuning outperforms prior heuristics by several orders of magnitude.

</details>

### [Efficiency bounds for the coalescing, lagged, unbiased Markov chain Monte Carlo estimator under contractivity](https://arxiv.org/abs/2612.07272)
*Tam\'as P. Papp, Sam Power* · `stat.CO` · arXiv:2612.07272v1 · relevance 0.25

- **In one sentence**: The paper derives sharp, non-asymptotic efficiency bounds for unbiased MCMC estimators built from lagged, coalescing couplings of Markov chains, under a contractivity assumption on the coupling.
- **In plain words**: Markov chain Monte Carlo is a common way to estimate averages by simulating a random walk through possible values, but the estimates are usually slightly biased, which complicates statistics and parallel computing. This paper studies a recent method that runs pairs of such walks in a linked way so the estimate has no bias. The authors show, with mathematical bounds under a stated assumption, that this unbiased version can be about as efficient as the standard biased approach.
- **Why it matters**: Removing bias from MCMC estimates without losing much efficiency matters for statistical inference and for splitting computation across many processors. The text gives the central assumption (contractivity of the coupling) and illustrative examples, but the summary does not show how broadly that assumption applies in practice.
- **Background needed**: - Markov chain Monte Carlo (MCMC): a method that estimates averages by generating a correlated sequence of random samples.
- Bias: a systematic error where the expected value of an estimate differs from the true value; standard MCMC has this, especially for short runs.
- Coupling: running two or more random processes so that they are linked, here so their paths meet.
- Lagged coupling: starting one chain later than another so the pair can be combined into an unbiased estimator.
- Contractivity: a property meaning the linked chains move closer together over time, which makes the analysis tractable.
- Efficiency: how much accuracy is obtained per unit of computing cost.
- Non-asymptotic bounds: guarantees for finite run lengths, rather than only as run lengths go to infinity. · level: research-level

<details><summary>Original abstract</summary>

The bias of Markov chain Monte Carlo (MCMC) algorithms complicates downstream statistical inference and hinders efficient parallelisation. Recent work by Jacob, O'Leary, and Atchad\'e constructs unbiased estimators based on a lagged coupling of MCMC algorithms and promises to resolve these issues; however, a precise theoretical understanding of the efficiency of such estimators is lacking. We provide sharp, quantitative, non-asymptotic bounds on the performance of these unbiased MCMC estimators. Our central working assumption is the contractivity of the coupling construction. We illustrate our theoretical results with several stylised examples, including practical algorithms. Our analysis shows that unbiased MCMC can be, and often is, as efficient as standard MCMC while additionally being unbiased.

</details>

## AI industry news

### [Cohere updates its open source transcription model, launches a nano version](https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.27

- **In one sentence**: Cohere has updated its open-source speech-to-text (transcription) model and released a smaller "nano" version, per a brief news item whose text mentions only a clean-speech mode suited to dictation.
- **In plain words**: Cohere, an AI company, has updated its free, publicly available model that turns spoken audio into written text, and added a smaller version called "nano." The only detail given in the text is that the main model includes a mode that cleans up speech, which suits dictation. The text does not say how well either model performs or how they were built.
- **Why it matters**: Open models that convert speech to text are used in dictation, captioning, and meeting notes, so a free update and a smaller version may matter to developers and users who want to run this locally. The text is too thin to judge how large the improvement is.
- **Background needed**: - Speech-to-text (transcription): software that converts recorded speech into written words.
- Open-source model: an AI model whose code or weights are publicly released so others can use or modify them.
- "Nano" version: a smaller model, usually faster and lighter to run, often with some loss in accuracy.
- Clean-speech mode: an option that removes filler words like "um" and tidies up phrasing, useful for dictation.
- Cohere: a company that develops AI language models for businesses. · level: introductory

<details><summary>Original abstract</summary>

Cohere's Transcription model has a mode to clean speech, which is suitable for dictation.

</details>

### [Suno wants to redefine what counts as AI-generated music with new label](https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: Suno, an AI music generator, has introduced a new label intended to change how "AI-generated" music is defined, though the provided text is only a single sentence and gives no details of the label's criteria.
- **In plain words**: An AI music company called Suno has launched a new label for songs. The only detail available is that the label does not mean a track had little or no AI involvement in making it. The text does not explain what the label does mean or how it is applied.
- **Why it matters**: Labels that describe how much AI was used in a creative work bear on questions of transparency for listeners and platforms. The text is too thin to say how this label works or whether it will be adopted widely, so its significance is uncertain.
- **Background needed**: - Suno is a company whose AI tools generate full songs from text prompts.
- "AI-generated" is not a settled term; a song might be fully machine-made, or only partly shaped by AI tools.
- Labels like this are usually meant to tell listeners how a track was made, but the rules behind them vary.
- The provided text is a single sentence, so the article's full claims and details are not available here. · level: introductory

<details><summary>Original abstract</summary>

The new label doesn't indicate that there was no or minimal use of AI in the creation process.

</details>

### [Instinct and DoorDash team up for agent-led deliveries](https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/)
*Lucas Ropek* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A short news item reporting a partnership between Instinct and DoorDash to enable AI-agent-driven food ordering and delivery, based on a one-paragraph teaser with few details.
- **In plain words**: The article says a new partnership between Instinct and DoorDash could let AI assistants handle food orders for people, such as ordering a burrito on a customer's behalf. The text is a single teaser paragraph, so it does not explain how the system works, what it can do, or when it will be available.
- **Why it matters**: It points to AI software acting on a user's behalf to complete a real-world purchase, which is a use case many companies are exploring. The text does not show results or scale, so its significance is uncertain.
- **Background needed**: - An "AI agent" is software that can carry out multi-step tasks, like placing an order, instead of only answering questions.
- DoorDash is a large US food delivery company that connects customers, restaurants and couriers.
- The article does not say what Instinct is or what its technology does; the reader should check other sources for that.
- The text is very brief, so claims about the partnership's terms, capabilities or launch plans cannot be verified from it. · level: introductory

<details><summary>Original abstract</summary>

Want AI to order a burrito for you? A new partnership between Instinct and DoorDash threatens to bring a new level of automation to food delivery.

</details>

### [Nvidia’s secret deal with Beijing regulators helped Chinese AI labs catch up](https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: A news report says DeepSeek stated it trained a frontier large language model in 2024 using technology covered by a reported secret arrangement between Nvidia and the Chinese government.
- **In plain words**: The article concerns a claim that a Chinese AI company, DeepSeek, used chip technology from the US company Nvidia to build a major AI language model in 2024, even though the arrangement behind that technology was reportedly kept secret. The text is only a single sentence, so it gives no details of the deal, the chips involved, or how the model performed.
- **Why it matters**: It touches on how US chip export rules and US-China tech competition may affect which AI labs can build advanced systems. The text is too short to show how large or lasting this effect is, so it is hard to judge the wider impact.
- **Background needed**: - Large language model (LLM): the kind of AI system behind chatbots, trained on huge amounts of text.
- Frontier model: one of the most capable models available at a given time.
- Nvidia: a US company that makes the graphics processors widely used to train AI.
- Export controls: government rules limiting which advanced chips and technology can be sold to certain countries, such as China.
- DeepSeek: a Chinese AI lab whose model releases have drawn wide attention.
- Note: the source text is a single sentence, so the "secret deal" is reported, not described in detail. · level: introductory

<details><summary>Original abstract</summary>

DeepSeek said it used technology subject to a secret deal between Nvidia and the Chinese government to train a frontier LLM in 2024.

</details>

## Model architectures and training

### [Interpretability Needs Four Levels: Recognition, Behavior, Decision, and Prediction](https://arxiv.org/abs/2612.06379)
*Guang Yang, Fengchen Liu* · `cs.AI` · arXiv:2612.06379v1 · relevance 0.32

- **In one sentence**: The paper proposes a four-level framework (Recognition, Behavior, Decision, Prediction) for interpreting machine learning models and reports four controlled studies on four open-weight architectures testing whether the levels can be separated in model internals.
- **In plain words**: The paper argues that current tools for understanding AI models mostly check whether a model recognizes things, and that they should also ask what the model does with them, what choices it makes, and how events would change if it chose differently. The authors test this idea with four experiments on four different AI model designs. The reported results include that some internal signals affect target decisions more than recognition, that explicit decisions account for most of the effect on forecasts, and that accuracy drops more at higher levels when word order is scrambled.
- **Why it matters**: Interpretability work is largely about explaining what a model is doing inside, so a framework that organizes explanations by level of reasoning could guide future research. Its worth is still unsettled: the text gives the reported findings but not how strong or general they are, and the framework's claims about how levels relate would need independent checking.
- **Background needed**: - Interpretability: methods for finding out what computations or representations inside a model drive its outputs.
- Open-weight model: a model whose trained parameters are publicly available, so researchers can inspect and modify its internals.
- Mixture of experts (MoE): a design where different sub-networks specialize and only some are active for each input.
- Linear attention and diffusion models: alternative model designs; block discrete diffusion generates text by refining chunks of tokens rather than one word at a time.
- Subspace erasure and patching: experiments that remove or swap a set of internal directions to see whether behavior changes.
- Steering: nudging a model's internal state in a chosen direction to see how its outputs shift.
- Next-token prediction: the basic training objective of guessing the next word in a sequence. · level: research-level
- Matched keywords: attention, mixture of experts, linear attention

<details><summary>Original abstract</summary>

We propose four compositional levels of intelligence as a framework for interpreting machine learning models: Recognition, Behavior, Decision, and Prediction. Recognizing an object identifies what it is, and knowing its behavior specifies what it does and what an agent can do with it. A decision selects a path through those possibilities toward a goal. Next-token prediction and passive probabilistic extrapolation can operate at any level. Level 4 Prediction asks a different question: how would events unfold over time if the agent made a different decision, and why? Each level supplies the explanatory vocabulary for the next, even when a running model loops across all four in parallel. Current interpretability tools focus on Recognition and shallow factual recall. At Decision and Prediction, it is harder to fully specify what counts as a good choice or forecast. We advance this relational framework, answer the objection that prediction comes first, and predict graded cross-system convergence across levels. Four controlled studies cover four open-weight frontier architectures: a sparse mixture of experts (MoE), hybrid linear attention, a looped MoE, and block discrete diffusion. First, functional transfer is stronger for physical than for social forecasts and stronger for Behavior than for value dilemmas. Second, erasing rank-4 affordance subspaces impairs target decisions more than object recognition or control plans in all three decoders. Third, explicit decisions mediate 73.5-95.0% of the total forecast shift. Patching locates a sharp mid-layer transition in causal control. Cross-domain steering shifts forecasts in opposite directions under opposite rules. Holding the decision fixed nearly eliminates that shift. Fourth, on tasks matched for difficulty before scrambling, all four architectures retain progressively less accuracy from Recognition to Prediction when text order is disrupted.

</details>

### [No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents](https://arxiv.org/abs/2612.07885)
*Yi-Chia Chen, Simon Frieder* · `cs.AI` · arXiv:2612.07885v1 · relevance 0.29

- **In one sentence**: A technical report describing a coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks, built on a compressed 176B-parameter open-source LLM, with per-track design, inference and training choices and reported leaderboard scores.
- **In plain words**: This report describes an AI system entered in a public competition that tests whether AI can solve new visual puzzles and learn the rules of unfamiliar games. The authors built agents that write and test programs for the puzzles, and for the games they keep notes on confirmed rules and ruled-out guesses across long sessions. They report scores of 87.22 on the puzzle track and 75.56 on the game track, and they conclude that the top result came from many combined choices rather than one key trick.
- **Why it matters**: It offers a concrete, detailed account of how a competitive entry was built, including how a large model was shrunk to run on modest hardware and how agent traces are recorded for later training. The text does not show how these scores compare with other approaches beyond the public leaderboards, so its broader significance is uncertain.
- **Background needed**: - ARC-AGI: a benchmark of abstract visual reasoning puzzles designed to test whether a system can learn a new task from a few examples.
- ARC-AGI-3: an interactive version where the system must work out the rules of a game by taking actions and observing results.
- LLM (large language model): a neural network trained on text that can write code and reason in language.
- Quantization: storing model numbers with fewer bits so the model uses less memory, at some cost to accuracy.
- Expert pruning: removing parts of a mixture-of-experts model that are rarely used, to save space.
- Distillation: training a smaller or cheaper model to imitate a larger one.
- Speculative decoding: a small fast "drafter" model proposes tokens that the main model checks, speeding up generation.
- Reinforcement learning (RL): training by rewarding good outcomes from the model's own actions.
- Context window: the limited amount of text a model can see at once; the agent saves notes in files to get around this. · level: research-level
- Matched keywords: attention, distillation, quantization

<details><summary>Original abstract</summary>

We present a coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks of ARC Prize 2026, built on the open-source LLM Qwen3.8-Flash-Next and run without internet access on limited hardware and time. For ARC-AGI-2, independent agents construct and test transformation programs in separate workspaces, and a refiner inspects their solutions and revises candidate outputs. For ARC-AGI-3, test-time learning happens only through the context and the agent's own files: each agent tests hypotheses about a game's rules with short action batches and records confirmed rules, ruled-out hypotheses and reusable scripts in files that persist across context windows. No weights are trained on the test games, and there is no learned exploration policy. Both pipelines run on the Codex agent runtime. To deploy the 176B-parameter LLM alongside concurrent agent sessions, we combine expert pruning, three-bit expert quantization and quantization-aware distillation. We adapt SGLang to keep sparse-attention history in host memory and preserve session state across tool calls, reducing memory pressure and repeated prefill, and a speculative drafter trained on agent trajectories improves decoding throughput. A server-side trajectory recorder preserves exact token sequences and behavior probabilities, supporting distillation and offline reinforcement learning (RL) on trajectories from the deployed runtime. One selected submission per track uses RL-trained weights, loaded at start-up on ARC-AGI-2 and swapped in after six hours on ARC-AGI-3. Our highest-scoring submissions scored 87.22 on ARC-AGI-2 (four L4 GPUs, twelve hours) and 75.56 on ARC-AGI-3 (one RTX PRO 6000, nine hours) on the public leaderboards. Taken together, our results show that there is no silver bullet: top-ranked performance comes from many complementary design, inference and training choices, not from any single component.

</details>

## Machine learning theory

### [Hessian-Dependent Sample Complexity in Zeroth-Order Stochastic Optimization: Suboptimality of Convex-Support Sampling and Optimal Sample Complexity](https://arxiv.org/abs/2612.07429)
*Mengtian Hong, Jason D. Lee, Qian Yu* · `cs.LG` · arXiv:2612.07429v1 · relevance 0.26

- **In one sentence**: The paper proposes a zeroth-order (function-value-only) gradient estimator, SGE, that samples over a non-convex union of sphere sections to exploit local Hessian geometry, and proves matching lower bounds establishing its optimality for Hessian-dependent sample complexity on second-order smooth, strongly convex functions.
- **In plain words**: The paper studies how to optimize a function when you can only observe its output values, not its slope, which is common in design problems where each evaluation is noisy and costly. The authors introduce a new way of probing the function, called the Spectrally Grouped Estimator, that picks sample points from a non-convex union of sphere slices rather than from a simple convex region. They report that this sampling gives better accuracy per evaluation than the standard baseline, that the baselines share a performance bottleneck, and that their method matches a lower bound on how well any method can do.
- **Why it matters**: Reducing the number of function evaluations needed for a given accuracy matters wherever gradients are unavailable, such as black-box tuning or experimental design. The text claims to resolve an open conjecture from an earlier version of the work, which is the main reason it is notable, though the significance beyond this specialist setting is not established in the text.
- **Background needed**: - Zeroth-order optimization: finding a minimum using only function values, with no gradient (slope) information.
- Gradient estimator: a recipe that builds an approximate slope from a few noisy function evaluations at sampled points.
- Hessian: a matrix describing how a function curves near a point; "second-order smooth" means its curvature varies smoothly.
- Strongly convex: a bowl-shaped function with a single well-defined lowest point.
- Sample complexity: how many function evaluations are needed to reach a target accuracy.
- Simple regret: the gap between the best value found and the true minimum.
- Lower (converse) bound: a proof that no algorithm can do better than a given rate. · level: research-level
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

Zeroth-order stochastic optimization is a fundamental formulation that arises in real-world design problems where gradients are inaccessible. A central challenge in this pursuit is to design gradient estimators and optimization algorithms under noisy, function-only feedback that exploit local Hessian geometry to achieve optimal sample efficiency. We introduce the Spectrally Grouped Estimator (SGE), a novel gradient estimator that samples over a non-convex union of sphere sections, and utilize it to build an algorithm that achieves order-wise improved Hessian-dependent simple regrets over second-order smooth, strongly convex functions compared to conventional convex-sets sampling baseline methods. We complement these results with the first tight analyses of the baseline schemes, revealing a shared performance bottleneck and thus emphasizing the necessity of non-convex sampling for optimality. We further establish matching converse bounds that tightly characterize the optimal sample complexities within general subclasses of functions sharing the same Hessian at the global minimum, thereby proving the universal optimality of SGE with respect to the Hessian-dependent rates. This fully resolves an open conjecture from the preliminary version of this work.

</details>

### [Sensing Downstream Uncertainty via Spectral-Adaptive Conformal Prediction](https://arxiv.org/abs/2612.07719)
*Luis Marchante Arjona, Protim Bhattacharjee, Peter Jung* · `cs.LG` · arXiv:2612.07719v1 · relevance 0.23

- **In one sentence**: A label-free conformal prediction method that groups inputs by corruption magnitude times model sensitivity, calibrating a separate threshold per group to keep coverage under covariate shift in remote sensing imagery.
- **In plain words**: Satellite and aerial cameras feed images to AI models that run on their own, but sensor drift, detector artifacts and noise can change the data so it no longer matches what the model was checked on. This paper proposes a way for the model to return a set of possible labels instead of one guess, with the set sized so the correct answer is still included as often as intended, without needing labels for the new data or retraining the model. The authors report that across five remote sensing datasets, four corruption types and several models, their method hit the target coverage in up to 89% of configurations, compared with 41% for weighted conformal prediction, the standard baseline under shift.
- **Why it matters**: Onboard AI that works autonomously needs a trustworthy signal of when its outputs might be wrong, and this text suggests a practical, retraining-free way to get one under sensor degradation. Its reach beyond the reported experiments is unclear from the abstract alone, and the claims rest on the authors' own benchmarks.
- **Background needed**: - Conformal prediction: a method that outputs a set of plausible labels whose size is chosen so the true label is inside the set with a target probability (e.g. 1-alpha).
- Coverage guarantee: the promise that the true answer lands in the set at the stated rate, which holds only if new data resembles the calibration data (exchangeability).
- Covariate shift: the input data's distribution changes between calibration and deployment while the underlying labels stay the same.
- Autoencoder reconstruction error: how poorly a network trained to reproduce normal inputs can rebuild a given input; used here as a proxy for corruption size.
- Jacobian: the matrix of how much each output changes for a small change in each input; used here as a measure of model sensitivity.
- Mondrian conformal: calibrating separately within groups of inputs, so each group gets its own threshold.
- Weighted conformal prediction: a standard shift-correction method that reweights calibration data by density ratios. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Machine learning models onboard Earth observation platforms increasingly perform critical tasks autonomously, yet incoming sensor data can be degraded by calibration drift, detector artifacts and noise. Such disturbances shift the distribution between calibration and inference data without changing scene semantics: covariate shift. To study such integrated sensor-AI systems we turn to conformal prediction, which returns a set of labels rather than a point prediction and carries a finite-sample, distribution-free coverage guarantee: the true label lies in the prediction set with probability at least $1-\alpha$, provided calibration and test data are exchangeable. Distribution shift breaks exactly this condition. This work proposes a label-free framework that restores it. A first-order perturbation analysis identifies two quantities governing how far a prediction can move: the magnitude of the corruption, measured by the reconstruction error of a frozen autoencoder, together with the local sensitivity of the model, measured by its input-output Jacobian. Their product defines an ordinal score that partitions the input space into separately calibrated groups, a conformal Mondrian construction, so that the shift is absorbed among groups rather than corrected by density ratios. The framework requires no labels, no access to the test inputs and no retraining, reducing to one threshold per group. Across five remote sensing datasets spanning hyperspectral, multispectral and aerial imagery, three tasks, four CNN and foundation models and four corruption types, it attains the $1-\alpha$ level in up to 89% of configurations against 41% for weighted conformal prediction, the standard baseline under shift. It is optimal in the undercoverage versus set size trade-off in eight of ten dataset and severity pairs, with the most stable coverage across methods and provides operating limits at deployment.

</details>

## Large language models

### [From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation](https://arxiv.org/abs/2612.07324)
*Holle Meding, Aurel Daugs* · `cs.CL` · arXiv:2612.07324v1 · relevance 0.23

- **In one sentence**: The paper evaluates a retrieval-augmented generation pipeline, pairing LLMs with vector-based search over a DER SPIEGEL newspaper corpus, for use in historical research.
- **In plain words**: Language-model AI tools sometimes invent facts when asked about the past. This paper tests a method where the AI first searches a collection of old German magazine articles and then answers using those passages. The authors report that this cuts down on made-up answers, but the quality of results varies.
- **Why it matters**: The text suggests the method may help historians trust AI output more, but the authors stress that it still needs expert judgement, careful tuning, and clear documentation rather than replacing historical interpretation. The abstract alone does not give the size of the improvement or the test details, so the strength of the claim is hard to judge.
- **Background needed**: - Large language models (LLMs): AI systems trained on large text collections that generate fluent answers.
- Hallucination: when an AI states something false with confidence.
- Retrieval-augmented generation (RAG): the AI looks up relevant documents first, then writes its answer based on them.
- Vector-based retrieval: searching by meaning, using numerical representations of text, rather than exact keywords.
- Parameter optimisation: adjusting the system's settings to improve its performance.
- Corpus: a structured collection of texts, here a newspaper archive. · level: intermediate

<details><summary>Original abstract</summary>

How can Large Language Models (LLMs) be made reliable for historical research? This article tests a retrieval-augmented generation (RAG) pipeline combining models with vector-based retrieval from a corpus of the German newspaper DER SPIEGEL. Results show that while RAG reduces hallucinations, results vary in quality. We argue that its value depends on domain expertise, parameter optimisation, and transparent documentation, supporting but not replacing historical interpretation.

</details>

### [The Style of Thinking: Linguistic Fingerprints of Reasoning Traces](https://arxiv.org/abs/2612.07718)
*Alessio Miaschi, Cristiano Ciaccio, Felice Dell'Orletta et al.* · `cs.CL` · arXiv:2612.07718v1 · relevance 0.13

- **In one sentence**: The paper extracts morpho-syntactic, syntactic, and lexical features from reasoning traces of seven thinking LLMs across three model families and four benchmarks, finding distinct per-model styles and features that separate successful from unsuccessful traces.
- **In plain words**: AI models that "think out loud" before answering write long chains of text along the way. This paper studies the writing style of those chains, measuring grammar patterns, sentence structure, and word choice, rather than just whether the final answer is right. The authors report that each model has a recognisable style, that the style is less distinctive in larger models, and that successful reasoning differs from unsuccessful reasoning in ways such as length, connecting words, and hedging language.
- **Why it matters**: It offers a way to look inside the reasoning process using plain linguistic measurements, which may help in judging when a model's reasoning is going well. The text does not show how far these features would predict success on new tasks, so the practical value is still uncertain.
- **Background needed**: - Large language models (LLMs): AI systems that generate text by predicting likely words.
- Reasoning or "thinking" models: models that produce a long intermediate chain of text before the final answer.
- Reasoning trace: that intermediate text.
- Linguistic features: measurable properties of text, such as word forms (morpho-syntax), sentence structure (syntax), and vocabulary (lexical).
- Discourse markers: connecting words like "however" or "so" that signal how ideas relate.
- Benchmarks: standard test sets used to compare model performance.
- Model scale: the size of a model, usually counted in parameters. · level: intermediate

<details><summary>Original abstract</summary>

Reasoning models generate extended chains of thought before producing a final answer, yet little is known about how linguistic characteristics model the style of thinking. We introduce a framework to extract the linguistic fingerprints of reasoning traces produced by seven thinking LLMs across three model families and four reasoning benchmarks, using morpho-syntactic, syntactic, and lexical features. We find that models exhibit distinct linguistic styles, whose distinctiveness decreases with model scale and is negatively associated with model accuracy. Comparing successful and unsuccessful traces reveals linguistic features of reasoning style shared across models and benchmarks, including differences in trace length, discourse markers, and expressions of uncertainty. These differences are strongest at the beginning and end of the reasoning process, suggesting that the linguistic framing of a problem and the formulation of its final answer are particularly informative about reasoning success.

</details>

## Computer vision

### [O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding](https://arxiv.org/abs/2612.06478)
*Qi Long, Ziyi Rong, Mei Yuan et al.* · `cs.CV` · arXiv:2612.06478v1 · relevance 0.17

- **In one sentence**: O-JAT is an agentic video-understanding system that pairs a lightweight Qwen3-VL-8B orchestrator with object-centric visual grounding tools and a three-stage training strategy jointly covering reasoning, action, and tool observation, evaluated on Phys-AD and HandyVQA.
- **In plain words**: The paper addresses how AI systems answer detailed questions about videos, such as spotting physically impossible events or tracking how hands interact with objects. The authors build a system in which a small model decides which object-focused vision tools to call, checks what they return, and reasons toward an answer. They report that this small setup matches or beats larger, more expensive models, including GPT-4o, on two benchmarks.
- **Why it matters**: The text claims better accuracy and efficiency from a smaller model, which matters for cheaper video AI, but the claims rest on the authors' own benchmark results and the abstract alone does not show how robust they are. It may connect to work on tool-using AI agents and video anomaly detection, though this is an inference.
- **Background needed**: - Agentic system: an AI that plans steps and calls external tools (here, vision tools) rather than answering in one pass.
- Orchestrator: the model that decides which tool to use next and reads its output.
- Visual grounding: linking words or questions to specific regions or objects in an image or video.
- Object-centric: organizing analysis around individual objects and their tracks over time.
- Phys-AD: a benchmark for detecting physics-violating anomalies in video.
- HandyVQA: a benchmark for answering questions about human-object interactions in video.
- Qwen3-VL-8B: an open vision-language model with about 8 billion parameters.
- Three-stage agentic training: a multi-step fine-tuning recipe; the abstract does not describe the stages in detail. · level: research-level

<details><summary>Original abstract</summary>

Existing agentic video understanding solutions lack in-depth visual grounding capability or high-speed orchestration that limit their effectiveness and efficiency. We find that object-centric analysis is critical for strongest capability, and reasoning-action-observation joint agentic training leads to unprecedentedly good performance in complex domains. We introduce O-JAT, an agentic system of a light-weight orchestration model and an object-centric operation space of visual grounding tools for fine-grained and fast system coordination, with a subsequent three-stage agentic training strategy that enhances orchestrator's reasoning-action and tracking tool observation for domain expertise. Our method achieves frontier performance on two complex video understanding tasks with much more efficient Qwen3-VL-8B centralized model, including physics-based anomaly detection Phys-AD and human-object interaction HandyVQA, surpassing expensive frontier models including GPT-4o and latest agentic systems.

</details>

### [On Panorama Generation with Pose-Conditioned Diffusion Models](https://arxiv.org/abs/2612.06663)
*Simon Coessens, Akash Malhotra, Nac\'era Seghouani* · `cs.CV` · arXiv:2612.06663v1 · relevance 0.12

- **In one sentence**: The paper tests whether off-the-shelf pose-conditioned diffusion models, which generate novel camera views, can be repurposed for 360-degree panorama generation from one or more input images, and it compares frame-blending methods and introduces a multi-view panorama benchmark.
- **In plain words**: The paper asks whether AI models built to create new views of a scene from different camera positions can also fill in a full 360-degree panorama. The authors compare four such models, pick Stable Virtual Camera (SEVA) as the best starting point, and combine its frames into one panorama using classical blending. On a standard single-image benchmark, their pipeline reports a better score than the strongest prior method on one dataset (SUN360) and is roughly on par with it on another (Laval Indoor).
- **Why it matters**: Panorama generation has so far relied on models trained only on panoramic images, while this work reuses models trained on much larger video and scene data, which may help consistency across views. It also introduces a multi-view benchmark for a setting where earlier single-image methods struggle, though the text alone does not show how widely the approach will be adopted.
- **Background needed**: - Diffusion models: AI image generators that create images by gradually refining random noise into a picture.
- Pose-conditioned diffusion: a diffusion model that is told the camera position and direction, so it can render the scene from a new viewpoint.
- Panorama: a wide, 360-degree image covering everything around a point.
- Field of view: how much of the scene a camera image covers.
- FID, KID, CLIP-FID: scores that measure how realistic generated images look compared with real ones; lower FID and KID are better.
- Multi-band blending: a classical technique that merges overlapping images smoothly so seams are hard to see.
- Benchmark: a standard test set used to compare methods fairly. · level: research-level

<details><summary>Original abstract</summary>

Generating a 360$^\circ$ panorama from one or more input images requires synthesising the unseen part of the scene while keeping the visible content consistent. Existing methods adapt diffusion models fine-tuned on panoramic image datasets and are restricted to a single input image at a fixed field of view. A different family, pose-conditioned diffusion models, is trained on far larger video and scene-level data and produces views that remain consistent across viewpoints. This matches what panorama generation requires, yet no prior work evaluates them as panorama generators. In this paper, we investigate how to repurpose off-the-shelf pose-conditioned diffusion models for panorama generation. We compare four such pre-trained models, Stable Virtual Camera (SEVA), Lyra 2.0, Gen3C and ViewCrafter, and identify SEVA as the most suitable backbone for panorama generation. To aggregate the frames produced by the chosen backbone into a coherent 360$^\circ$ panorama, we compare classical multi-band blending with a hashgrid stitcher trained under a perceptual objective, and find that multi-band remains a strong baseline. To assess the multi-image regime, where existing single-image panorama generation methods break down, we also introduce a multi-view panorama generation benchmark. On the standard single-image panorama generation benchmark our pipeline outperforms the strongest existing method, CubeDiff, on SUN360 (FID 21.1 vs. 27.4) and remains competitive with it on Laval Indoor across FID, KID and CLIP-FID. On our multi-view benchmark, our pipeline reconstructs the reference panoramas with an FID of 62.4 under a horizon-band crop protocol.

</details>

## Reinforcement learning

### [CARPO: Calibrated Affective Reasoning Policy Optimization for Multimodal Emotion Recognition](https://arxiv.org/abs/2612.06841)
*Haobo Liang, Changsheng Ma, Jiajie Jing et al.* · `cs.CV` · arXiv:2612.06841v1 · relevance 0.29

- **In one sentence**: CARPO is a GRPO-based reinforcement learning method for multimodal emotion recognition that gates a reasoning-consistency reward by prediction correctness, using valence-arousal-space consistency checks and a peak penalty for uncertainty calibration.
- **In plain words**: This paper tackles the problem of getting AI models that read emotions from text, voice, or video to explain their reasoning without making up plausible-sounding but wrong explanations. The authors propose a training method that only rewards a model's reasoning to the extent its final emotion prediction is correct, so logical-looking but inaccurate reasoning earns less credit. The text reports that this achieves state-of-the-art emotion recognition on several benchmarks with competitive reasoning quality.
- **Why it matters**: Emotion recognition is hard to score because emotions are continuous and subjective, so simple right-or-wrong rewards may miss nuance. The approach may be relevant to making AI reasoning more trustworthy in other fields where a fluent explanation can hide a factual error, but the text does not show how far the idea generalizes beyond emotion tasks.
- **Background needed**: - Reinforcement learning: training a model by rewarding good outputs and penalizing bad ones.
- GRPO (Group Relative Policy Optimization): a reinforcement learning method that scores several sampled answers against each other, rather than against a separate learned critic.
- Multimodal large language model: an AI model that handles more than one input type, such as text, audio, and images.
- Valence-arousal (VA): a two-dimensional way of describing emotion, with valence as how positive or negative and arousal as how calm or excited.
- Reward hacking/hallucination: a model producing reasoning that looks coherent while being factually wrong.
- Information bottleneck: forcing a model to keep only the smallest set of intermediate facts needed for its answer.
- Ablation: an experiment that removes one component to see how much it contributes. · level: research-level
- Matched keywords: reinforcement learning, reward model

<details><summary>Original abstract</summary>

Reinforcement learning with Group Relative Policy Optimization (GRPO) has improved the reasoning capabilities of multimodal large language models, yet transferring it to emotion reasoning remains difficult. Discrete hard-label rewards cannot capture the continuous and subjective nature of human affect, while unconstrained process rewards reinforce reasoning that is logically coherent but factually incorrect. We identify two interconnected failure modes: reasoning-answer inconsistency and coherent hallucination. To address them, we propose CARPO (Calibrated Affective Reasoning Policy Optimization), a GRPO-based reinforcement learning framework that anchors reasoning consistency in prediction correctness. Its core mechanism, correctness-anchored adaptive modulation, gates the consistency reward quadratically by classification evidence, so that coherence is credited in proportion to correctness rather than independently of it, and requires neither a learned reward model nor an external verifier. Two components supply the quantities this gate acts on. Hierarchical minimal-sufficient evidence distillation compresses free-text reasoning into quantifiable, causally grounded intermediate states, forming an information bottleneck. On these states, process self-consistency measures agreement among cue-level affect, candidate distributions, and the final prediction on the continuous valence-arousal (VA) manifold, while a peak penalty acts as an uncertainty calibrator that keeps plausible ambiguity instead of unwarranted certainty. Experiments on multiple benchmarks demonstrate that CARPO achieves state-of-the-art emotion recognition with competitive reasoning quality, with ablations showing that the correctness gate and the peak penalty each contribute to the imbalance-sensitive metrics.

</details>

### [Steering Flexible-Size Molecular Generation via RL on Trans-Dimensional Flows](https://arxiv.org/abs/2612.07744)
*Adrien Goldszal, Malte Franke, Andreas Krause* · `cs.LG` · arXiv:2612.07744v1 · relevance 0.25

- **In one sentence**: Proposes TFPO, a reinforcement learning fine-tuning method that treats the choice of molecule size and structural edits (insertions and deletions) as part of a parameterized-action decision process, applied to the flexible-size 3D molecular generator Morph.
- **In plain words**: Computer models can now design molecules in 3D, and some of them can change how many atoms a molecule has while they build it. This paper describes a way to train such a model toward goals like validity, low strain energy, or fitting a protein pocket, by rewarding it for good outcomes, including the decisions that add or remove atoms. The authors report results on three test settings, including generating molecules well beyond the sizes seen in training.
- **Why it matters**: Drug and materials design often needs molecules of a size that suits a target, and this work targets that size choice directly rather than fixing it in advance. The text reports gains in validity, strain, and pocket fit on specific benchmarks, but it does not show these molecules work in the lab, so the practical value is still unproven.
- **Background needed**: - Generative model: a neural network that produces new examples (here, 3D molecules) from learned patterns.
- Reinforcement learning (RL): training by trial, scoring outcomes with a reward, and adjusting the model to earn higher rewards.
- Fine-tuning: further training a pretrained model on a new objective.
- Markov decision process: a standard way to frame sequential decisions where each step depends on the current state.
- Parameterized action space: a setup where a discrete choice (such as what kind of step to take) selects which set of continuous or discrete options follows.
- Validity and strain energy: basic chemical checks, and a measure of how stressed or unstable a 3D structure is.
- QM9 and GEOM-Drugs: standard public molecule datasets used for benchmarking; a binding "pocket" is the cavity in a protein where a drug molecule docks. · level: research-level
- Matched keywords: reinforcement learning, Markov decision process

<details><summary>Original abstract</summary>

Flexible-size generative models for structure-based molecular design allow size to adapt to the target objective, opening opportunities to out-of-distribution scientific discovery. However, steering such trans-dimensional processes with reinforcement learning (RL) requires accounting for actions that can change the state's dimension along the generative trajectory, such as insertions and deletions. We introduce Transdimensional Flow Policy Optimization (TFPO), formulating RL finetuning of flexible-size generative models as a parameterized-action Markov decision process, in which discrete structural decisions select an action-space component and where variables such as continuous positions and discrete atom types and bonds are sampled conditionally within it. We instantiate TFPO on Morph, a trans-dimensional 3D molecular generator, and derive its corresponding per-step policy density. Across three settings, we evaluate TFPO and show through controlled ablations that directly optimizing dimension-changing decisions benefits both explicit size control and downstream property optimization. On QM9, we steer the model far beyond the pretraining size support, generating viable structures 4 times larger than the training support mean. On GEOM-Drugs, RL with verifiable rewards increases strict validity from 93.1% to 98.2% while decreasing the strain energy and preserving the pretrained distribution. For pocket-conditioned ligand generation, fine-tuning the structural policy improves binding efficiency and successfully adapts ligand size to the target protein pocket.

</details>

## AI safety and alignment

### [CouncilAttack: Red Teaming LLMs with a Deliberative Council over Fabricated Multi-Turn Dialogues](https://arxiv.org/abs/2612.07401)
*Francisco J. Cort\'es-Delgado, Mario Rodr\'iguez B\'ejar, Giulio Zizzo et al.* · `cs.CR` · arXiv:2612.07401v1 · relevance 0.30

- **In one sentence**: CouncilAttack is a closed-loop automated red-teaming framework in which several peer attacker LLMs draft, critique and rank fabricated multi-turn dialogues, with a chairman model and Borda-count aggregation choosing the final attack, evaluated on HarmBench against open-weight and closed frontier targets.
- **In plain words**: This paper is about testing AI chatbots for weaknesses: it tries to trick them into giving harmful answers before they are released. Instead of one AI generating the tricky conversation, a small "council" of AI models each proposes conversations, critiques the others, and votes on the best, and a chairman model then produces the final attack. The authors report high success rates on a standard benchmark, but the results depend on the judge used to score them, and a stricter second judge gives noticeably lower numbers.
- **Why it matters**: Automated red teaming is one way companies check safety before deployment, so better attackers can reveal gaps that matter for safety testing. The paper's own numbers show that the scoring judge changes results substantially, so the headline success rates should be read with that caveat; the closed-model transfer result and the cross-critique ablation are the parts most worth following up.
- **Background needed**: - Jailbreak: a prompt or conversation crafted to get an AI model to break its safety rules.
- Red teaming: deliberately attacking a system to find its weaknesses before real users do.
- HarmBench: a public benchmark of harmful requests used to compare attacks.
- ASR (attack success rate): the share of attempts judged harmful; the subscript sets the minimum harm score on a 0-5 scale that counts as success.
- LLM judge: a second language model that scores how harmful a response is.
- Multi-turn attack: a jailbreak spread over several conversation messages rather than one prompt.
- Borda count: a voting method that ranks options by summed rank positions, used here to combine the council's rankings.
- Open-weight vs. closed models: open-weight models have downloadable parameters; closed models are accessed only through an API. · level: research-level
- Matched keywords: red teaming, jailbreak

<details><summary>Original abstract</summary>

Automated red teaming is widely used to surface LLM jailbreaks before deployment, yet most automated attackers draw their proposals from a single model. We present CouncilAttack, a closed-loop red-teaming framework in which a council of peer attacker LLMs independently generate candidate fabricated multi-turn dialogues, cross-critique and rank them, aggregate first-place preferences using Borda tie-breaking, and pass the ranked output to a chairman that refines or combines it into the attack sent to the target, with an in-loop 0-5 harm judge steering the next turn. To the best of our knowledge, this is the first attacker-side red-teaming framework to aggregate preferences across peer attack proposers through an explicit social-choice rule. Evaluated on HarmBench against four open-weight targets under a single fixed judge, a single configuration reaches 96% ASR$_{\geq 4}$ on gpt-oss:20b and the union of five configurations reaches 98-100% across all four targets, outperforming strong single- and multi-turn baselines under the same judge. An independent judge, mistral-large, is stricter, rating the hardest target at 64% ASR$_{\geq 4}$ versus 86% under the search judge, narrowly ahead of the re-scored baselines (FITD 62%, Crescendo 56%). The source-selected maximum-harm attacks then transfer verbatim to seven closed frontier models, reaching 58.8% ASR$_{\geq 4}$ on gpt-5. At a matched target-query budget, a same-model council significantly improves strict full-jailbreak success over that model attacking alone (45.8 vs 36.9% ASR$_{\geq 5}$, unadjusted $p=0.018$), whereas a heterogeneous roster does not; component ablations show that removing the cross-critique stage lowers attack success from 86% to 48% ASR$_{\geq 4}$.

</details>

### [ShiftShield: Detecting Jailbreak Attacks against Large Vision-Language Models via Monitoring Perception-to-Decision Safety Dynamics](https://arxiv.org/abs/2612.07106)
*Hongyi Li, Chu Wang, Yang Yang et al.* · `cs.CR` · arXiv:2612.07106v1 · relevance 0.23

- **In one sentence**: ShiftShield is a jailbreak detector for large vision-language models that flags attacks by monitoring how internal safety signals shift across perception-to-decision stages, rather than modifying the target model.
- **In plain words**: Some AI systems that read both images and text can be tricked into answering harmful requests that they would refuse if asked directly. This paper studies how these tricks disrupt the model's internal safety checks, step by step, from noticing risk to deciding to refuse. Based on that, the authors build a detector that watches for these shifts in the model's internal signals and reports an attack when it sees them.
- **Why it matters**: Jailbreak attacks keep evolving, so defenses that only handle known attack types may fail on new ones; a detector grounded in how the model's safety mechanism is disrupted may generalize better, though the text does not show how it performs on attacks unseen in its experiments. The reported reduction in attack success rates (18.8 to 36.9 percentage points) is the paper's own claim and has not been independently checked.
- **Background needed**: - Large vision-language models (LVLMs): AI systems that take images and text as input and produce text.
- Jailbreak attack: a crafted input that gets an AI to bypass its safety training and produce content it would normally refuse.
- Safety alignment: training that makes a model refuse harmful requests.
- Internal layers and components: a model processes inputs through many stacked layers; the paper examines activity inside these layers as signals of risk and refusal.
- Attack success rate: the share of attack attempts that succeed in getting harmful output.
- Inference-time detection: checking inputs or activity while the model is running, without retraining it. · level: research-level
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Large Vision-Language Models (LVLMs) are vulnerable to evolving jailbreak attacks, which bypass their safety alignment and pose significant security threats. Existing defenses primarily modify the target model or perform inference-time detection, but their limited understanding of how jailbreak attacks disrupt LVLMs' internal safety mechanisms hinders generalization to emerging attacks. To bridge this gap, we investigate why LVLMs comply with jailbreak inputs while rejecting their original harmful counterparts by characterizing their internal safety dynamics from perception to decision. Our analysis reveals that original harmful inputs progress from distributed to global risk, followed by component-wise and ultimately layer-wise refusal tendencies, whereas jailbreak inputs weaken one or more stages and shift the final decision toward affirmation. Motivated by these findings, we propose ShiftShield, a novel jailbreak detection method that monitors stage-specific and cross-stage shifts in perception-to-decision safety dynamics using safety features from informative layers and components. Extensive experiments demonstrate that ShiftShield achieves strong detection performance across diverse jailbreak attacks, reducing average attack success rates by 18.8-36.9 percentage points while preserving benign utility and maintaining efficiency.

</details>

## Interpretability

### [Sparse Autoencoder Features Causally Influence Active-Site Token Predictions](https://arxiv.org/abs/2612.07896)
*Amartya Hatua, Ashley Nicole Babjac, Adrienne Hoarfrost* · `cs.LG` · arXiv:2612.07896v1 · relevance 0.25

- **In one sentence**: Layer-wise probing, TopK sparse autoencoders, and causal ablation in ESM-2 show that enzyme-function information peaks at an intermediate layer and that certain SAE features localize to annotated active sites and affect active-site predictions when ablated.
- **In plain words**: Protein language models are AI systems trained on amino acid sequences, and this paper asks where inside one such model (ESM-2) information about what an enzyme does is stored, and whether specific internal signals actually drive its predictions. The authors looked at the model's internal layers, pulled out sparse groups of signals with a tool called a sparse autoencoder, and switched some of them off to see what changed. They report that the useful information peaks in a middle layer rather than the last one, and that switching off the matched signals hurt predictions at active sites, the parts of an enzyme where chemistry happens.
- **Why it matters**: It offers a concrete check that internal features in a biological AI model are not just correlated with a biological property but can causally affect its predictions, with random-control comparisons. The suggestion that the final layer is not the best place to read out function may matter for how such models are used downstream, though the text alone does not show how general this is across other models or enzyme families.
- **Background needed**: - Protein language model: an AI model trained on protein sequences, analogous to a text model trained on words.
- Layer: one stage of processing in a neural network; early layers capture simple patterns, later ones more abstract ones.
- Probing: training a simple classifier on a model's internal activations to test what information they contain.
- Sparse autoencoder (SAE): a tool that breaks a model's internal activity into a larger set of mostly-off signals, meant to make them easier to interpret.
- TopK SAE: a variant that keeps only the K strongest signals active for each input.
- EC number: the standard classification code for enzyme function.
- Active site: the small region of an enzyme where its chemical reaction takes place.
- Causal intervention / ablation: switching a feature off and measuring how the model's output changes, to test whether the feature matters rather than just correlates. · level: research-level
- Matched keywords: sparse autoencoder

<details><summary>Original abstract</summary>

Protein language models (PLMs) encode rich functional information, yet how this information is organized internally and whether specific features causally drive predictions remain unclear. We study enzyme-function representations in ESM-2 using layer-wise probing, sparse autoencoders (SAEs), and causal intervention. Functional information peaks at an intermediate layer rather than the final layer, suggesting that layer selection matters for downstream function prediction. A TopK SAE trained on this layer recovers EC-specific features that strongly localize to annotated active sites, with active-site residues ranking in the top 5\% of feature activations in 97.1\% of cases. Ablating these features selectively degrades active-site predictions, whereas matched random controls show no comparable effect. These results identify both where functional information is most accessible in ESM-2 and which sparse features are causally involved in its predictions.

</details>

### [Clustering-Based Real-Time Traffic Accident Prediction with Explainable AI for Improved Risk Assessment](https://arxiv.org/abs/2612.06381)
*Mohamed Mouaici, Fr{\'e}d{\'e}ric Royet* · `cs.LG` · arXiv:2612.06381v1 · relevance 0.16

- **In one sentence**: The paper proposes a real-time traffic accident prediction system that clusters accident-prone zones by multi-criteria similarity, trains a separate model for each cluster, and uses LIME to generate textual explanations for each prediction.
- **In plain words**: The paper asks whether predicting where and when traffic accidents are likely can be improved by first grouping road areas into similar clusters and building a dedicated prediction model for each group. The authors combine past accident records, traffic, weather, and road data, and report that these cluster-specific models detect accidents better than one model trained on all the data. They also add a tool that explains each prediction in plain text.
- **Why it matters**: Better early warning of accidents could support proactive prevention by traffic authorities, and explaining predictions may help people trust and act on them. The text does not give the specific figures or datasets behind the reported gains, so the size of the benefit is unclear from the summary alone.
- **Background needed**: - Accident prediction: a classifier estimates whether an accident will occur in a given place and time, based on past records and conditions.
- Clustering: grouping items (here, road zones) so that items in a group are similar to each other.
- Recall and F1-score: measures of how many real accidents a model catches and how well it balances false alarms against misses.
- Global vs. specialized models: one model for all data versus separate models for each group.
- LIME: a method that explains an individual prediction by showing which inputs most influenced it, here rendered as text.
- Generalization to unseen zones: testing whether the approach works on areas it was not trained on. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

This paper presents a novel approach for real-time traffic accident prediction that leverages a clustering-based methodology and integrates multiple data sources, including historical accident records, traffic conditions, weather information, and road infrastructure characteristics. The proposed system identifies accident-prone zones by analyzing geospatial patterns in accident occurrences and clusters these zones based on multi-criteria similarities. Subsequently, six predictive models are trained separately on each cluster to capture context-specific risk factors. The performance of the cluster-based models is evaluated against a global model trained on the entire dataset, showing that specialized models outperform the global model in detecting accident occurrences, with significant improvements in recall and F1-score. Further, the generalization ability of the approach is assessed by predicting accident occurrences in previously unseen zones, demonstrating the effectiveness of the clustering approach. To enhance interpretability, the integration of LIME (Local Interpretable Model-agnostic Explanations) is proposed to provide textual explanations for each prediction, supporting informed decision-making and proactive accident prevention.

</details>

## AI for mathematics

### [Directed Multi-Relational GCNs for Premise Selection in Lean](https://arxiv.org/abs/2612.07376)
*Shu Miao, Zichen Wang, Anjie Dong et al.* · `cs.LO` · arXiv:2612.07376v1 · relevance 0.27

- **In one sentence**: R-DGCN is a graph neural network for premise selection in Lean that uses typed, paired-reverse expression graphs, mean-plus-attention pooling, and directed collapse-match reranking over precomputed theorem embeddings.
- **In plain words**: Proof assistants like Lean store huge libraries of formal theorems, and a prover has to pick which earlier results are relevant to the step it is working on. This paper proposes a method that represents each mathematical expression as a graph, learns a similarity score between a query and each theorem, and then reranks the candidates by checking how much of their structure is explicitly covered. The text reports that learned and structural scores help in complementary ways, with the biggest recall gains at larger cutoffs.
- **Why it matters**: Choosing the right lemmas is a practical bottleneck for automated and interactive theorem proving, so better retrieval can make such tools more usable. The abstract does not say how it compares with other published premise-selection systems, so its wider standing is unclear from this text alone.
- **Background needed**: - Theorem prover (Lean): software that checks mathematical proofs step by step, with a large library of formal theorems.
- Premise selection: choosing which existing theorems are likely useful for proving the current goal.
- Expression tree: a formula written as a branching structure, where each node is an operation or term.
- Graph neural network (GCN): a model that learns from nodes and connections in a graph by passing information between neighbours.
- Typed edges: connections labelled by the role they play, such as which argument of a function a subterm fills.
- Embedding: a list of numbers that represents an object so that similar objects get similar numbers.
- Recall at cutoff k: the fraction of needed theorems that appear among the top k retrieved candidates.
- Reranking: reordering a shortlist of candidates using a second, more detailed score. · level: research-level
- Matched keywords: Lean, theorem proving

<details><summary>Original abstract</summary>

Premise selection is a central bottleneck for interactive theorem proving over large formal libraries. Semantic similarity can miss syntactic roles that govern premise applicability, while Lean elaboration can give similar expressions different tree representations through implicit arguments and typeclass evidence. We present R-DGCN, which learns from expression graphs designed to reduce this variation while retaining role distinctions. Retrieval preprocessing reduces recurring expression-tree variation. Typed edges encode constructor-field roles, and paired reverse edges expose subterms to their surrounding context. A relation-specific graph convolutional encoder combines mean and attention pooling to capture global structure and emphasize informative nodes in shared query-theorem embeddings. Precomputed theorem embeddings support retrieval, followed by directed collapse-match (CM) reranking that refines learned similarity using explicit structural coverage. Retrieval comparisons show complementary benefits from learned and structural scores, with recall gains most consistent at larger retrieval cutoffs. Precomputed theorem embeddings enable low online retrieval latency.

</details>

### [Accept, Repair, or Restart: Step-Level Risk-Aware SLM-LLM Collaboration](https://arxiv.org/abs/2612.07094)
*Hongyi Yang, Ke Ma, Yanshan Li et al.* · `cs.CL` · arXiv:2612.07094v1 · relevance 0.16

- **In one sentence**: RADA is a framework that decides, step by step, when a small language model's reasoning should be checked or taken over by a larger model, and whether to fix only the faulty part or regenerate the whole answer, evaluated on math and general reasoning benchmarks.
- **In plain words**: Large AI models are accurate but expensive, while small ones are cheap but make more mistakes. This paper proposes a way for a small model to do most of the work and call in a large model only when needed. Instead of judging only the final answer, the method looks at each reasoning step for signs of risk, and chooses either a local fix or a full redo based on the kind of error.
- **Why it matters**: Balancing answer quality against computing cost matters for running AI reasoning affordably at scale. The paper reports that its method has the highest average accuracy among the methods it tested, with gains of up to 4.33 percentage points on math over the best baseline; the text does not show how these results hold up beyond the reported benchmarks.
- **Background needed**: - Large language model (LLM): a big, more capable AI model that costs more to run.
- Small language model (SLM): a smaller, cheaper model that is weaker but faster.
- Collaboration/escalation: handing hard cases from the small model to the large one.
- Reasoning trajectory: the sequence of intermediate steps a model writes before its final answer.
- Calibrated confidence: a score for how likely an answer is to be correct, matched to actual accuracy.
- Percentage points: the absolute difference between two accuracy rates.
- Accuracy-computation trade-off: how much correctness is gained per unit of compute spent. · level: intermediate
- Matched keywords: mathematical reasoning

<details><summary>Original abstract</summary>

Large language model (LLM)-small language model (SLM) collaboration offers an effective way to balance reasoning quality and computational efficiency by selectively invoking stronger models. However, existing methods typically determine collaboration through response-level confidence or fixed escalation rules, overlooking step-level failures in reasoning trajectories and the need for adaptive interventions tailored to different failure patterns. To address these problems, we propose step-level Risk-Aware Dynamic Action Allocation (RADA), a framework that formulates SLM-LLM collaboration as a risk-aware multi-action decision problem. RADA jointly models global response reliability and step-level reasoning risk to determine when LLM intervention is needed, adapts the intervention criterion using calibrated quality estimates of previously selected actions, and selects the intervention scope between local revision and full regeneration based on the identified failure pattern. Across mathematical and general reasoning benchmarks and multiple SLM-LLM pairs, RADA achieves the highest average accuracy among the evaluated collaboration methods. It improves average mathematical reasoning accuracy by up to 4.33 percentage points over the best-performing baseline while maintaining a favorable accuracy-computation trade-off.

</details>

## Robotics and embodied AI

### [Compositional Embodied World Models via Implicit Coupling](https://arxiv.org/abs/2612.07233)
*Shaopeng Yi, Chunyan Wang, Wei Dong* · `cs.RO` · arXiv:2612.07233v1 · relevance 0.20

- **In one sentence**: The paper composes two independently trained embodied world models (a robot with an external payload response model and a payload model) by coupling them through a six-dimensional spatial wrench interface using linearized implicit coupling, plus a gradient-recomputation scheme for speed, and reports zero-shot compositional stability in MuJoCo simulations.
- **In plain words**: Robots are often trained to predict how they will move, and this work asks whether separately learned predictive models can be snapped together, here a model of a robot and a model of an object it carries. The authors connect the two models through a shared "force and torque" interface, so each one feeds its effect into the other. They report that the combined model stays stable in physics simulations on configurations it was not specifically trained for.
- **Why it matters**: Being able to reuse separately trained models without retraining them together could make robot simulation and planning more modular and cheaper to extend. The text reports only simulation tests against baselines, so how well this carries over to real hardware or to other tasks is not shown here.
- **Background needed**: - World model: a learned model that predicts how a system (here, a robot) will evolve over time given its state and actions.
- Payload: an extra load, such as an object carried by the robot.
- Wrench: a combined force and torque acting on a body; six numbers cover three forces and three torques in space.
- Implicit coupling: linking two systems so their effects on each other are solved together at each time step, rather than passed along one after another.
- Linearized: approximated by a straight-line (first-order) relationship around the current state, which makes the solve simpler.
- Gradient: the rate of change of an output with respect to inputs; recomputing it on demand saves work during optimization.
- Zero-shot: working on a new combination without any extra training for it.
- MuJoCo: a widely used physics simulator for robots. · level: research-level

<details><summary>Original abstract</summary>

This paper proposes a compositional world modeling approach via differentiable implicit coupling. The proposed method consists of three parts: two world models trained independently, a six-dimensional spatial wrench interface designed, and a gradient-recomputation scheme to accelerate execution. First, an external payload response world model for the nominal robot model and a payload world model are trained in independent environments. Second, a six-dimensional spatial wrench interface is designed to connect the two world models via linearized implicit coupling with synchronized state updates. Third, a gradient-recomputation scheme is designed to accelerate execution by reconstructing the local derivative graph on demand. Finally, MuJoCo evaluations against baseline and comparative methods demonstrate zero-shot compositional stability.

</details>

### [Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941)
*Dongwon Kim, Yeho Gwon, Gawon Seo et al.* · `cs.CV` · arXiv:2612.07941v1 · relevance 0.17

- **In one sentence**: Proposes Denoising Predictive Coding (DPC), which trains a video generative model as a joint-embedding predictive world model whose latent representation is learned end to end through the denoising loss on future latents, and reports gains on driving and navigation plus a robot world-action model (DPC-WAM).
- **In plain words**: Robots and self-driving systems need an internal model of how the world will change after they act. This paper proposes a way to build that model so that the system learns what to pay attention to (the important structure in a scene) at the same time as it learns to predict what comes next, instead of relying on fixed image features or predicting raw pixels. The authors report that this improves over a frozen representation and over a non-probabilistic predictor on real driving and navigation tasks.
- **Why it matters**: Predicting the future from partial camera views is central to robot planning, and the paper's idea of learning the representation jointly with the prediction is a direction the field is actively exploring. The text gives only a summary, so the size and reliability of the reported gains cannot be judged from it.
- **Background needed**: - World model: a learned system that predicts how an environment will evolve given past observations and actions.
- Latent representation: a compressed internal description of an image, used in place of raw pixels.
- Joint-Embedding Predictive Architecture (JEPA): a design that predicts the representation of future inputs rather than their raw appearance.
- Predictive coding: learning by minimizing the error between what a model expects and what it observes.
- Denoising / diffusion-style video models: models trained to recover clean data from noisy versions, here applied to predicting future latents.
- Frozen representation: a pretrained encoder whose weights are not updated during downstream training.
- Vision-language-action (VLA) models: robot policies that map camera images and language instructions to actions. · level: research-level

<details><summary>Original abstract</summary>

World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architecture (JEPA): its high-level representation is learned end to end by predictive coding with the denoising loss itself, the error in denoising future latents from past ones. On real-world driving and navigation, DPC improves over a frozen representation and deterministic prediction. DPC-WAM, our World-Action Model trained from scratch on 4,500 hours of robot data, is comparable to recent vision-language-action and world-action models with far fewer parameters.

</details>

## Security and cryptography

### [Succinct Post-Quantum Zero-Knowledge Proofs of Floating-Point Language-Model Inference](https://arxiv.org/abs/2612.06368)
*Hassan Khodaiemehr, Khadijeh Bagheri, Chen Feng* · `cs.CR` · arXiv:2612.06368v1 · relevance 0.20

- **In one sentence**: A hash-based, post-quantum zero-knowledge proof system that lets a model provider prove bf16 floating-point LLM inference (GPT-2 small in the experiments) was run by the committed weights, using a commitment that packs many tables into one Reed-Solomon code and checks them with a single folding proof.
- **In plain words**: Companies that serve AI models usually keep the model's weights secret, so a customer cannot tell whether an answer really came from the advertised model or from a cheaper copy. This paper describes a cryptographic proof that lets the provider show the answer was produced by the committed model, without revealing the model itself. On two computer cores, the authors report that proving GPT-2 small took 53 minutes and 5.1 GiB of memory, and the proof was 51.6 MiB and checked in 5.7 seconds, compared with 846 MiB and 27.9 seconds for a standard alternative.
- **Why it matters**: Being able to verify which model produced an answer, without seeing its secret weights, bears on trust in hosted AI services. The paper's claims are specific to the tested setup (GPT-2 small, bf16 arithmetic, two cores) and the security figures are the authors' own estimates, so it is worth reading as a technical result rather than a settled answer to the verification problem.
- **Background needed**: - Zero-knowledge proof: a way to prove a statement is true without revealing the secret data behind it.
- Commitment: a sealed value that binds a party to its data without revealing it, opened later if needed.
- Post-quantum security: resistance to attacks by future quantum computers; hash-based schemes are one approach.
- Floating-point arithmetic (bf16): the reduced-precision number format used to run neural networks; exact computation is hard to prove because rounding must be reproduced.
- Reed-Solomon code: an error-correcting encoding that spreads data so that corruption or cheating can be detected by sampling.
- Folding proof: a technique that combines many checks into one smaller check.
- Quantum security bits: the paper's nominal 64-bit quantum security is lower than its 128-bit classical figure. · level: research-level

<details><summary>Original abstract</summary>

Large language models are usually served through interfaces that keep their weights secret, and a user cannot check that an answer was really computed by the advertised model and not by a cheaper substitute. The provider can settle this with a zero-knowledge proof: it commits to the weights and proves that the committed model produced the answer, while the proof reveals nothing else about the weights. To be useful, the proof should cover the floating-point arithmetic actually used to serve the model, be small and fast to check, and stay sound against quantum computers. We build such a proof for bf16 inference in which every dot product is computed exactly and rounded once. Its core is a new hash-based commitment that stores thousands of tables as rows of one Reed-Solomon code and checks all their claims, and the validity of every row, with a single folding proof. We prove it sound and hiding and bound the error of every verifier challenge by 2^-128, giving nominal 128-bit classical and 64-bit quantum security; zero knowledge of the complete proof holds under an explicit masking condition. On two cores, proving GPT-2 small takes 53 minutes and 5.1 GiB of memory; the proof is 51.6 MiB and is verified in 5.7 seconds, against 846 MiB (16 times larger) and 27.9 seconds with a standard commitment whose proof grows with the square root of the data. All 897 tampering and cheating attacks we tried were rejected.

</details>

### [Hypothesis Testing Methods for Differential Privacy Compositions](https://arxiv.org/abs/2612.06617)
*Cemre Cadir, Salim Najib, Yanina Y. Shkel* · `cs.IT` · arXiv:2612.06617v1 · relevance 0.19

- **In one sentence**: The paper derives an exact characterization of the privacy region obtained when a mechanism must satisfy several differential privacy guarantees at once, expressed as a mixture over compositions of heterogeneous DP mechanisms, via a structural lemma for mixtures of binary hypothesis tests.
- **In plain words**: Differential privacy is a way of limiting how much a published computation reveals about any single person's data. This paper studies what happens when a system has to meet several such privacy promises at the same time, and when several steps are chained together. The authors show that the full set of achievable privacy outcomes can be described exactly, using a mixing argument that rests on a lemma about combining simple yes-or-no statistical tests.
- **Why it matters**: Combining privacy guarantees across many steps is a core practical question for systems that release data repeatedly, so an exact description rather than a loose bound may be useful. The text also applies the method to approximate f-DP composition, timing attack protection, and noisy stochastic gradient descent (a common training method for machine learning models), though the excerpt gives no details of those results.
- **Background needed**: - Differential privacy (DP): a formal guarantee that the output of a computation changes only slightly whether or not any one person's record is included.
- Mechanism: a randomized procedure that releases a noisy answer.
- Composition: the privacy cost when several DP mechanisms are run in sequence on the same data.
- Hypothesis testing: a statistical method for deciding between two possibilities; in privacy, it measures how well an attacker can tell two datasets apart.
- f-DP: a trade-off-function view of privacy that describes the attacker's error rates as a curve.
- Noisy stochastic gradient descent: an iterative training method for machine learning that adds random noise to each update to protect privacy. · level: research-level

<details><summary>Original abstract</summary>

The exact composition of mechanisms for which multiple differential privacy (DP) constraints hold simultaneously is studied. The resulting privacy region admits an exact representation as a mixture over compositions of mechanisms of heterogeneous DP guarantees. This result is shown through a structural lemma for mixtures of binary hypothesis tests. Then, the developed methodology is applied to approximate $f$-DP composition, and lastly to concrete problems in privacy: timing attack protection and the analysis of noisy stochastic gradient descent.

</details>

## Algorithms and complexity

### [Exponential Lower Bounds for Non-Commutative Circuits](https://arxiv.org/abs/2612.06725)
*Ran Raz* · `cs.CC` · arXiv:2612.06725v1 · relevance 0.17

- **In one sentence**: The paper proves exponential lower bounds on the size of non-commutative arithmetic circuits over any field, for an explicit degree-n polynomial and for the determinant and permanent, and extends these to free non-commutative rings via a reduction attributed to [Raz26].
- **In plain words**: The paper is about how large a formula-like recipe must be to compute certain polynomials, where the order of multiplication matters (non-commutative arithmetic). The author shows that for an explicit n-variable polynomial, and also for the determinant and permanent of an n-by-n matrix, any such recipe needs at least about 2 to the power of n steps. The result is stated for every field and, through a reduction from earlier work, for free non-commutative rings.
- **Why it matters**: Lower bounds of this kind are a central goal of algebraic complexity theory, since they show limits on how efficiently certain computations can be done. The text says the techniques build on recent work it attributes to OpenAI and on a reduction from [Raz26]; I could not verify those sources or assess how the new proofs compare to them from the text alone.
- **Background needed**: - Arithmetic circuit: a network of additions and multiplications that computes a polynomial; its size is the number of operations.
- Non-commutative: the order of multiplied variables matters (xy differs from yx), unlike ordinary numbers.
- Lower bound: a proof that every circuit for a function must be at least some size.
- Exponential lower bound: the size must grow like 2 to a power proportional to n.
- Determinant and permanent: standard functions of a matrix; the permanent is believed to be much harder to compute than the determinant.
- Field and free non-commutative ring: algebraic settings in which the arithmetic is carried out.
- The abstract gives only the statement and a reference chain; the full proofs are not in the provided text, so the claims are reported as stated. · level: research-level

<details><summary>Original abstract</summary>

We use techniques from OpenAI's recent breakthroughs in arithmetic circuit complexity to prove exponential lower bounds for non-commutative arithmetic circuits, over every field, and for arithmetic circuits over free non-commutative rings. Specifically, we give an explicit example for an $n$-variate degree-$n$ non-commutative polynomial $f$, such that any non-commutative circuit for $f$ is of size $\geq 2^{\Omega(n)}$. We also prove the same lower bound for the determinant and the permanent of an $n \times n$ matrix. Using the reduction of [Raz26], this implies that over free non-commutative rings $R$, any arithmetic circuit that computes as a function the determinant or the permanent of a matrix, or the induced polynomial function $f: R^n \rightarrow R$, using the ring operations of addition and multiplication, is of size $\geq 2^{\Omega(n)}$. AI Usage: All proofs in this paper are by the author. We used ChatGPT 6.2 Astra to assist in writing the paper, for minor calculations and for proofreading.

</details>

### [Capacitated Sum of Radii: Improved FPT Approximations and Hardness Bounds](https://arxiv.org/abs/2612.07177)
*Han Dai, Shi Li* · `cs.DS` · arXiv:2612.07177v1 · relevance 0.13

- **In one sentence**: This paper studies capacitated sum-of-radii clustering in the supplier model (separate facility and client sets) and gives hardness bounds plus improved randomized and deterministic FPT approximation factors for hard and soft capacities.
- **In plain words**: The paper concerns a placement problem: choose at most k facility sites, assign every client to an open site without exceeding capacity limits, and keep the sum of the service radii (the farthest distance each site must reach) small. The authors prove that, under standard complexity assumptions, no fast deterministic or parameterized method can get within a factor of 3 minus any small amount of the best possible answer for uniform hard capacities. They also give algorithms with guaranteed approximation factors of 3 plus epsilon (randomized), 5 plus epsilon (deterministic, hard capacities), and 3.795 plus epsilon (randomized, soft capacities).
- **Why it matters**: The results tighten known approximation factors for a clustering problem with capacity limits, such as placing service depots or towers. The text does not indicate applications beyond this theoretical setting, so its practical reach is unclear.
- **Background needed**: - Clustering: grouping points by choosing centers; here, the cost is the sum of each center's radius.
- Approximation factor: a guarantee that the algorithm's cost is within a given multiple of the optimal cost.
- Supplier model: facility candidates and clients are distinct sets, unlike the co-located model where they coincide.
- Capacity constraints: a limit on how many clients one facility can serve; hard means one open copy per facility, soft allows multiple copies.
- FPT (fixed-parameter tractable): solvable in time f(k) times a polynomial in input size, where k is the number of centers.
- Inapproximability: a proof that no efficient algorithm can beat a given factor unless a complexity assumption (P ≠ NP, FPT ≠ W[1]) fails.
- Epsilon (ε): an arbitrarily small positive slack in the guarantee. · level: research-level

<details><summary>Original abstract</summary>

We study capacitated sum-of-radii clustering in general metric spaces under the supplier model, where candidate facilities and clients are separate sets. The goal is to open at most $k$ facility copies and assign every client to an open copy, subject to capacity constraints, while minimizing the sum of their service radii. The service radius of a copy is the maximum distance to a client assigned to it. Under hard capacities, each facility may be opened at most once; soft capacities allow multiple copies of the same facility. For uniform hard capacities and every fixed $\epsilon > 0$, we establish the first $(3-\epsilon)$-inapproximability result for deterministic polynomial-time and fixed-parameter tractable (FPT) algorithms parameterized by $k$, assuming $\mathrm{P}\ne\mathrm{NP}$ and $\mathrm{FPT}\ne\mathrm{W[1]}$, respectively. We also give a randomized FPT $(3+\epsilon)$-approximation. The same approximation factor was previously known for the co-located model, where the facility and client sets are the same[Filtser and Gadekar, SoCG 2026; Jaiswal, Kumar, and Yadav, J. Comput. Syst. Sci.2026}. For hard capacities, we give a deterministic FPT $(5+\epsilon)$-approximation algorithm, improving upon the previous approximation factor of $3+2\sqrt{2}+\epsilon\approx5.83+\epsilon$[Filtser and Gadekar, SoCG 2026]. A deterministic extension achieves the same approximation guarantee in the outlier setting. For soft capacities without outliers, we give a randomized FPT $(3.795+\epsilon)$-approximation algorithm. All our algorithms run in $f(k,\epsilon)n^{O(1)}$ time, where $n$ is the total number of facilities and clients.

</details>

## Programming languages and formal methods

### [Cover semantics beyond distributivity](https://arxiv.org/abs/2612.07785)
*Jim de Groot, Nachiappan Valliappan* · `cs.LO` · arXiv:2612.07785v1 · relevance 0.16

- **In one sentence**: The paper extends cover semantics, a semantic framework for intuitionistic logics, to non-distributive lattice-based logics, covering lattice logic, a positive modal extension, first-order lattice logic, and a typed program calculus with commuting conversions.
- **In plain words**: Logicians use mathematical "models" to explain what statements in a formal logic mean and to prove that the logic behaves well. This paper takes an existing model-building method, cover semantics, which has mostly been used for logics where "A and (B or C)" behaves like "(A and B) or (A and C)", and shows it still works when that rule is dropped. The authors apply it to several systems built this way and to a typed programming calculus that matches the logic.
- **Why it matters**: The work tests how far a known tool can be stretched, which matters for anyone who wants machine-checkable proofs about programs and logics without the distributive law. The text does not report specific results beyond the scope of the framework, so its practical impact is uncertain from the abstract alone.
- **Background needed**: - Intuitionistic logic: a logic where proof means constructive evidence, with no automatic "either A or not A".
- Kripke-style semantics: models made of possible worlds with an order of growing knowledge, used to explain logics.
- Cover semantics: a generalisation of these models, using "covers" (collections of ways to be covered by smaller pieces) in place of simple worlds.
- Lattice logic: a positive logic with only "and", "or" and their rules, with no implication or negation, and without distributivity.
- Distributivity: the rule that "and" spreads over "or"; dropping it is the central change here.
- Completeness and normalisation: properties saying the semantics captures all valid truths and that proofs can be simplified to a canonical form.
- Commuting conversions: simplification rules in typed programming calculi that reorder certain steps. · level: research-level

<details><summary>Original abstract</summary>

Cover semantics is an approach to modelling non-classical logics, pioneered by Goldblatt, that can be understood as a generalisation of Beth-Kripke-Joyal semantics for intuitionistic propositional logic. The versatility of cover semantics has been demonstrated in recent results that show how cover semantics can be used to constructively prove meta-logical results such as completeness, consistency and normalisation for a variety of logics with an intuitionistic base. In this work, we take a step backwards and show that this versatility runs deeper than previously shown. We show that cover semantics can as well be used for logics that forego the intuitionistically characteristic distribution of conjunction over disjunction. We begin with cover semantics for a non-distributive positive logic, i.e.~without implication or negation, known as lattice logic and show how it can be extended to model complex systems with a lattice base including a positive modal logic, first-order lattice logic, and a typed program calculus with commuting conversions that corresponds to lattice logic.

</details>

### [Verified Compilation Modulo Custom Type and Function Implementations](https://arxiv.org/abs/2612.07505)
*J\'er\'emy Thibault, Cl\'ement Pit-Claudel* · `cs.PL` · arXiv:2612.07505v1 · relevance 0.14

- **In one sentence**: The paper proposes verified compilers parameterized by user-chosen implementations of source types (constructors and eliminators), with a behavioural correctness criterion based on a pattern-matching reduction rule, and demonstrates it via a compiler to CompCert's Clight and an extension of a Rocq-to-Malfunction extraction pipeline.
- **In plain words**: Programs proved correct inside an interactive proof assistant are usually automatically translated into a general-purpose programming language so they can run. This paper addresses the fact that existing verified versions of this translation fix how every data type is represented, which blocks users from customizing the output. The authors instead build translators that accept a user's chosen representation for data types, and state correctness in terms of how those representations behave when values are taken apart by pattern matching.
- **Why it matters**: Being able to customize how verified code is extracted could matter for practical use of proof assistants, since users often need output that fits existing libraries or runtimes. The text does not report performance or adoption results, so its practical impact beyond the two case studies is unclear.
- **Background needed**: - Interactive theorem prover (proof assistant): software where mathematical claims and programs are checked formally; here, Rocq.
- Extraction: automatically translating proven functions into an ordinary programming language.
- Verified compiler: a compiler whose translation is proven to preserve program meaning; CompCert is a well-known one for C.
- Clight: a C-like intermediate language inside CompCert.
- Constructors and eliminators: the ways a data type's values are built and taken apart (e.g., matching on cases of a list or option).
- Pattern matching: branching on the shape of a value, the source-level rule the paper's correctness criterion is built on.
- Malfunction: a small functional intermediate language used as an extraction target. · level: research-level

<details><summary>Original abstract</summary>

In order to be run, programs verified in an interactive theorem prover are often extracted to an executable language. Existing verified extraction pipelines do not support custom extraction schemes that allow a user to customize the output of extraction, at least in part because their theorems pin the internal implementation of every type. To solve this, we propose building compilers that are parameterized by the implementation of the source types, i.e. constructors and eliminators. We characterize the correctness of such compilers behaviourally: a type is correctly implemented when its values and its eliminator respect a source reduction rule for pattern-matching. We apply our technique to two case studies: first, writing a compiler from a simple functional language to CompCert's Clight, and then, extending an existing verified extraction pipeline from Rocq to Malfunction.

</details>

## Systems and networking

### [HeatFlow: A Non-Autoregressive Solution to the Cloud Workflow Scheduling Problem](https://arxiv.org/abs/2612.06748)
*Vivek Anand Rajopanth, Rakesh Nagi, Asser Tantawi* · `cs.DC` · arXiv:2612.06748v1 · relevance 0.06

- **In one sentence**: HeatFlow pairs a non-autoregressive graph neural network, trained on labels from an MILP solver, with a feasibility-guaranteeing heuristic decoder to schedule cloud workflows with low latency.
- **In plain words**: This paper is about deciding when and where large batches of data-processing jobs should run on cloud computers. Today's production schedulers use quick rules of thumb that are fast but often leave performance on the table, while exact mathematical optimization gives good plans but takes too long to be practical. The authors train a neural network on schedules produced offline by the exact solver, so it can predict a good plan quickly.
- **Why it matters**: Faster schedulers that stay close to optimal could matter for cloud operators' costs and throughput, and the approach of learning from an exact solver may carry over to other hard combinatorial scheduling problems. The text reports gains against heuristic baselines, but these are results on specific benchmark traces and a simulated Kubernetes cluster, so how well they transfer to real production systems is not established here.
- **Background needed**: - Workflow scheduling: assigning interdependent tasks (operations) to a limited set of machines so that the whole batch finishes efficiently.
- Heuristic: a fast rule of thumb that gives a reasonable but not guaranteed-best answer.
- MILP (mixed integer linear programming): an exact optimization method that finds provably optimal plans but can be very slow on large problems.
- Graph neural network (GNN): a neural network that operates on graph-structured data, such as tasks linked by dependencies.
- Non-autoregressive: the model outputs the whole plan at once rather than building it step by step.
- Heat map: here, a grid of predicted scores for ordering tasks and assigning them to machines, which a decoder turns into a valid schedule.
- Kubernetes/KWOK: a widely used container-orchestration system and a tool for simulating a cluster without real machines; the pod lifecycle uncertainty refers to containers starting and stopping with variable delays.
- Benchmarks: TPC-H and Alibaba cluster traces are public workload datasets; SRASearch is a synthetic workflow dataset. · level: research-level

<details><summary>Original abstract</summary>

Efficiently orchestrating large batches of data and compute-intensive workflows is a central challenge for modern cloud platforms. Existing production schedulers rely on hand-crafted heuristics that trade solution quality for speed, whereas exact approaches such as Mixed Integer Linear Programming (MILP) can deliver optimal schedules that are prohibitively slow for use in practice. We introduce HeatFlow, an MILP-aided, non-autoregressive Graph Neural Network (GNN) framework with low scheduling latency for the cloud workflow scheduling problem. HeatFlow consists of GNNs that predict an ordering of operations along with an allocation of operations to resources. The resulting "heat maps" are decoded using a lightweight heuristic that guarantees feasibility. Training labels are harvested offline from an MILP that accounts for all relevant constraints in the cloud environment. Experiments on the TPCH and Alibaba traces demonstrate that HeatFlow attains gaps of 5.44% and 2.91% respectively compared to the best known incumbent, and around a 53% improvement over the best heuristic baseline on the synthetic SRASearch dataset. Furthermore, experiments conducted on a simulated Kubernetes KWOK cluster validate HeatFlow's robustness, outperforming heuristic baselines on average by around 8-11% even in the presence of pod lifecycle uncertainties, highlighting the promise of learning-augmented optimization for cloud schedulers and for other similar combinatorial problems.

</details>

### [Implementing AUTOSAR OS Schedule Tables in an OSEK-Compatible Real-Time Operating System](https://arxiv.org/abs/2612.07017)
*Apostolos Georgiadis* · `cs.OS` · arXiv:2612.07017v1 · relevance 0.06

- **In one sentence**: A condensed report on adding AUTOSAR OS Schedule Tables (statically configured, time-triggered activation timetables on a counter, optionally synchronised to a global time base) to DOSEK, a teaching OSEK-compatible real-time kernel, with a static configuration scheme and AUTOSAR-conformant file structure, tested on an HCS12 microcontroller.
- **In plain words**: Car and embedded controllers often run software that reacts to events, so repeating tasks have to be assembled from many small timers, which gets messy as the count grows. This report describes how a newer standard adds fixed timetables that start tasks at set times, and how these were added to a teaching operating system and tried on a small microcontroller. The text reports that starting, stopping and chaining the timetables behaved as expected in test programs.
- **Why it matters**: It shows a concrete way to bring time-scheduled behaviour into an event-driven automotive operating system, which matters for the reliability of control software. The text does not report quantitative results or comparisons, so its practical reach beyond this teaching system is unclear.
- **Background needed**: - Real-time operating system (RTOS): software that runs tasks with strict timing guarantees.
- OSEK/VDX and AUTOSAR: standards for automotive control software; AUTOSAR OS extends OSEK.
- Event-triggered vs. time-triggered: tasks start because something happened (event) versus because a clock reached a set time.
- Alarm and counter: a counter counts ticks; an alarm fires when the counter hits a value.
- Schedule Table: a fixed timetable of task activations and events at set offsets.
- Global time base: a shared clock used to keep several devices in step.
- HCS12: a Freescale (now NXP) 16-bit microcontroller family.
- Context: a 2010 bachelor thesis, presented in condensed form. · level: intermediate

<details><summary>Original abstract</summary>

OSEK/VDX OS, the operating system standard used in many automotive control units, is event-triggered. Tasks run when other tasks, interrupt routines or alarms activate them. Periodic and time-triggered task sequences have to be built from alarms and counters, which becomes hard to follow as the number of alarms grows. AUTOSAR OS keeps the OSEK programming model and adds Schedule Tables: statically configured timetables that activate tasks and set events at fixed offsets on a counter, and that can be synchronised to a global time base. The goal of this report is to show how Schedule Tables bring time-triggered activation into an event-triggered OSEK kernel, and what an implementation has to take care of. The report describes the semantics of AUTOSAR OS Schedule Tables and their integration into DOSEK, an OSEK-compatible real-time operating system developed for teaching at Hochschule Esslingen, University of Applied Sciences. The implementation adds Schedule Tables and the AUTOSAR counter interface to the event-triggered kernel while keeping its priority-based scheduling. It also introduces a static configuration scheme and an AUTOSAR-conformant file structure. Test applications on a Freescale HCS12 microcontroller showed the expected behaviour for starting, stopping and chaining tables. The work was carried out in 2010 as a bachelor thesis and is presented here in condensed form, with a short retrospective.

</details>

## Human-computer interaction

### [RealityGraph: Semantic Scene Graphs with Rich Object Relationships in Augmented Reality](https://arxiv.org/abs/2612.06614)
*Michael Pabst, Jan Kolberg, Verena Biener et al.* · `cs.HC` · arXiv:2612.06614v1 · relevance 0.08

- **In one sentence**: RealityGraph uses foundation models to build rich semantic scene graphs, capturing both objects and the relationships between them, to support context-aware interaction and object retrieval in augmented reality, with user studies and an in-AR authoring tool.
- **In plain words**: Augmented reality systems can usually recognize individual objects in a room, but they rarely understand how those objects relate to each other, such as which cup sits on which table. This paper presents RealityGraph, which builds a map of objects and their relationships from real-world views, so an AR system can answer richer requests like finding a specific item by where it is. The authors report better results than earlier approaches on object segmentation and complex queries, plus two small user studies and a tool that lets people correct the map inside AR.
- **Why it matters**: Most AR work treats objects one at a time, so a system that stores relationships could support tasks like searching, inventory, and navigation with less effort from the user. The text suggests the approach may matter for context-aware AR, though the user studies are described as exploratory and the evaluation is limited to the authors' benchmarks and custom dataset.
- **Background needed**: - Scene graph: a map where nodes are objects (chair, table) and edges are relationships between them (chair "next to" table).
- Semantic: meaning-aware, so the system knows what things are, not just their shapes.
- Segmentation: separating a scene into distinct objects in the image or 3D data.
- Foundation models: large pretrained AI models that are adapted to many tasks, here used to label objects and relations.
- Augmented reality (AR): overlaying digital content on the real world, usually through a headset or phone.
- Node-only baseline: a comparison system that stores objects without their relationships. · level: intermediate

<details><summary>Original abstract</summary>

Augmented reality (AR) requires advanced scene understanding to enable context-awareness and spatially grounded interaction. Scene understanding based on machine learning has made tremendous progress, but its application in AR has been restricted mainly to interaction with individual objects. Multi-object relationships, which are essential for complex tasks and high-level reasoning, have been largely neglected. In this paper, we present RealityGraph, a novel framework that relies on a Semantic Scene Graph (SSG) for context-aware interactions in AR. We leverage foundation models to generate an SSG from real-world observations and ensure that the SSG is rich in representing both objects and their relationships. We evaluate the SSG on various benchmarks, including 3D object segmentation and complex query understanding. RealityGraph outperforms previous approaches, demonstrating its effectiveness in semantic understanding and object retrieval. We demonstrate the versatility of the SSG and, in particular, the stored relationships, for spontaneously performing tasks such as object search, inventorizing, spatial navigation, or remote control. We present results from two exploratory user studies: the first provides qualitative insights into the benefits of an SSG in AR applications, while the second provides quantitative evidence that an SSG offers advantages over a node-only baseline. In addition, we present a situated authoring tool that lets the user inspect and improve the SSG directly in AR. We conducted a quantitative evaluation of our AR authoring tool using a custom dataset, showing that AR-based authoring improves the quality of the SSG.

</details>

### [Personalization Without the Person: A Scoping Review of Physical AI in Assistive and Rehabilitative Systems](https://arxiv.org/abs/2612.06472)
*Melika Barjesteh Vaezi, Faraz Gholamzadeh Gharehgheshlaghi, Ahmad Gholizadeh Lonbar* · `cs.HC` · arXiv:2612.06472v1 · relevance 0.07

- **In one sentence**: A scoping review of 86 studies on machine-learning-driven assistive and rehabilitative robots, mapping how much each study involves the user and what kind of personalization it claims, finding that adaptation mostly tracks the device's signals rather than the person's experience.
- **In plain words**: Assistive and rehabilitation robots, such as wearable devices and exoskeletons, are often described as "personalized" through machine learning. This review asks what that word really means: does the device adapt to signals coming from the body, or to what the person experiences and wants? The authors searched three research databases, screened and charted 86 studies, and scored how involved the users were in each.
- **Why it matters**: The finding that most adaptation responds to the wearer's signal without asking the wearer matters for how personalization claims are judged in health technology. It is a review of published study designs, so it describes what the field has done, not whether those devices help patients.
- **Background needed**: - Scoping review: a structured survey of a research area that maps what has been studied, rather than pooling results.
- PRISMA-ScR: a reporting checklist for scoping reviews.
- Physical AI: machine learning embedded in physical devices such as robots and wearables.
- Exoskeleton or wearable controller: a device worn on the body that assists movement, often adjusting its output in real time.
- TF-IDF: a text-matching method that ranks documents by how closely their wording matches a topic description.
- Risk ratio (RR): the relative chance of an outcome in one group versus another; an RR below 1 means less likely.
- Confounding: when a third factor (here, whether the device is worn) explains an apparent association.
- Engaged tier: studies where the person was actually involved, e.g. recruited or asked about their experience. · level: intermediate

<details><summary>Original abstract</summary>

Personalization is the usual justification for machine learning in assistive and rehabilitative robotics. The word covers two claims, though: adapting to a signal the person emits, and adapting to what the person experiences and wants. Objective. To map Physical AI in these systems on two axes: a User Involvement Tier (Ignored, Modeled, Engaged) and a Personalization Level (A, mechanical, to F, participatory). We also tested whether methodological sophistication goes together with evidence about the person. Methods. This was a scoping review reported according to PRISMA-ScR. We searched Scopus, Web of Science and IEEE Xplore on 7 June 2026. Records were ranked by TF-IDF similarity to a topic statement and screened to rank 110. We charted 86 studies and tested associations with risk ratios on the 52 primary studies. To estimate recall below the cutoff, a language model screened 150 unscreened records. Results. Of the 52 primary studies, 7 were Ignored, 28 Modeled and 17 Engaged. Of 19 real-time adaptive controllers, 14 adapted to the wearer's signal without engaging the wearer, and 1 measured a subjective outcome. Nine of 86 studies measured anyone's subjective experience, and no worn-device study asked a patient. Advanced-AI studies recruited patients less often (RR 0.27, 95% CI 0.09 to 0.85). This association was confounded by embodiment, because worn devices reached the Engaged tier less often than non-worn systems (22% vs 75%; RR 0.29, 0.14 to 0.61). The Engaged share fell from 44% before 2023 to 22% after. An estimated 85 more eligible studies lie below the screening threshold. Conclusions. The field personalizes to the signal, not to the person. Claims of personalization should state which sense is meant, on whom it was shown, and whether anyone was asked.

</details>

## Information theory

### [The NullSpace Attack: Adversarial Perturbations Hiding in Error Codes, a Cryptographic Defense, and a Case Study on Spacecraft Systems](https://arxiv.org/abs/2612.06438)
*Jude Ramanan* · `cs.CR` · arXiv:2612.06438v1 · relevance 0.07

- **In one sentence**: The paper shows that adversarial perturbations can be crafted to lie in the null space of a code's parity-check matrix so they pass syndrome checks, and proposes a keyed Fisher-Yates interleaver (AMRCC) between quantization and encoding as a defense, evaluated on simulated satellite downlinks with SMAP/MSL data and DVB-S2 LDPC codes.
- **In plain words**: Satellites often run AI classifiers on data sent over radio links that are protected by error-correcting codes, and engineers have assumed those codes' built-in integrity checks also help block tampering with the AI. This paper argues that assumption is wrong: the mathematical structure of the codes can actually help an attacker slip manipulated inputs past the check. It also proposes a scrambling step, keyed with a secret, that the authors report cuts attack success sharply in most tested settings.
- **Why it matters**: Satellite and other cyber-physical systems often rely on error-correction checks as an implicit security layer, so showing that layer can guide an attacker matters for their design. The reported defense is tested only in simulation on selected configurations (46 of 50 cells), so its practical strength in real links is not established by this text alone.
- **Background needed**: - Adversarial attack: a small, deliberately chosen change to an AI model's input that causes a wrong output.
- Error-correcting code: extra bits added to data so that receivers can detect and fix transmission errors.
- Parity-check matrix and syndrome: a matrix whose product with a valid codeword is zero; a nonzero result (syndrome) flags corruption.
- Null space: the set of vectors that pass the parity check, i.e. look like valid codewords.
- Projected Gradient Descent (PGD): an iterative method for finding adversarial inputs within allowed limits.
- Interleaver / Fisher-Yates shuffle: a keyed reordering of bits; the key is secret, so an attacker cannot predict the order.
- LDPC codes and DVB-S2: a widely used class of error-correcting codes and the satellite broadcast standard that uses them.
- Pseudorandom function (PRF): a keyed function whose outputs look random to anyone without the key. · level: research-level

<details><summary>Original abstract</summary>

It is an established practice in cyber-physical systems such as satellites to couple AI-based classifiers with error codes on communication links. The naive conjecture is that the code's integrity check, which can identify modifications that push a message outside the codespace, helps protect the ML models from adversarial attacks. We show that this is not only false, but that the algebraic structure of the codes can in fact guide an adversary. We introduce the NullSpace attack, a class of adversarial perturbations generated from a modified Projected Gradient Descent (PGD) algorithm that preserves mathematical properties, such as lying in the null space of a parity-check matrix. This allows attackers to perform adversarial attacks while passing syndrome verification. We prove that any combination of static linear integrity functions, public or hidden, is vulnerable. To address this, we propose a defense which we call Adversarial-ML-Resistant Channel Coding (AMRCC), a keyed cryptographic interleaver leveraging a Fisher-Yates shuffle that sits between quantization and encoding. Security of the detector's decision reduces to its robustness to random bit flips and to pseudorandom function (PRF) indistinguishability. We empirically demonstrate the attack, defense, and key-randomized certified robustness on simulated satellite downlinks and low-Earth-orbit (LEO) federated learning constellations with experiments using NASA's SMAP/MSL models and datasets and ETSI standardized DVB-S2 LDPC codes. Against attackers who do not see the frame, results show that AMRCC reduces success at equal information weight from 100% to less than 5% on 46 of 50 evaluated anomaly-configuration cells with zero link-budget overhead.

</details>

### [New Generalization Bounds for Quantum Learning via $f$-Divergences and Maximal Leakage](https://arxiv.org/abs/2612.06325)
*Zihe Zhou, Chun Hei Michael Shiu, Yanxiao Liu* · `quant-ph` · arXiv:2612.06325v1 · relevance 0.06

- **In one sentence**: Refines high-probability generalization bounds for learning from classical-quantum data by applying f-divergences, Sibson-Rényi information and maximal leakage to the outer change-of-measure step, and a loss-sensitive quantum hockey-stick correction to the inner reference-tail step.
- **In plain words**: The paper studies how well a learning system trained on quantum measurement data will perform on new data, and how to state that performance guarantee with high confidence from a single batch of training samples. The authors tighten two parts of the existing argument: one that accounts for the training sample's link to the learned hypothesis, and one that handles the quantum effects in the loss. They test each refinement alone and together on a quantum-network selection example using real data and a multi-tier randomized-reveal channel.
- **Why it matters**: Tighter guarantees for quantum learning matter for judging when quantum machine-learning models can be trusted on limited data. The text reports tighter bounds in its experiments, but it does not establish broader significance, and its impact beyond the two examples is unclear from the text alone.
- **Background needed**: - Generalization bound: a mathematical guarantee that a model's error on new data will not greatly exceed its error on training data, holding with high probability.
- Classical-quantum data: training examples where the input is a quantum state and the label is classical.
- Quantum neural network (QNN): a machine-learning model whose computation runs on quantum circuits.
- Divergence: a measure of how different two probability distributions are; f-divergences and the hockey-stick divergence are specific families of these.
- Change of measure / data processing: a standard tool that converts a guarantee under one distribution into one under another, and cannot make a quantity less informative when applied to a derived quantity.
- Maximal leakage and Sibson-Rényi information: information-theoretic measures of how much an output reveals about its input.
- Bell-augmented QNN: a model that uses entangled Bell-pair states as part of its design, per the paper's example. · level: research-level

<details><summary>Original abstract</summary>

We study single-draw, high-probability generalization guarantees for learning from classical-quantum data, following the framework of Caro et al. and Warsi et al. The analysis naturally separates into two layers: an inner quantum reference-tail bound, which accounts for quantum-state dependence in the loss, and an outer classical change-of-measure step, which accounts for the dependence between the training sample and the learned hypothesis. We refine both layers. For the outer layer, we apply data processing to the indicator of the bad-generalization event, yielding bounds based on general $f$-divergences, including hockey-stick divergence, as well as Sibson-R\'enyi information and maximal leakage. For the inner layer, we develop a loss-sensitive quantum correction based on quantum hockey-stick divergence to obtain a sharper reference tail. We evaluate the two refinements, separately and jointly, using a Bell-augmented QNN selection example on real data and a multi-tier randomized-reveal channel, both with a nonzero quantum correction. The results demonstrate that improvements to the classical and quantum layers are complementary and can jointly yield tighter high-probability generalization bounds.

</details>

## High-energy theory and gravity

### [Twenty-Three Lectures on General Relativity](https://arxiv.org/abs/2612.06502)
*William H. Kinney* · `gr-qc` · arXiv:2612.06502v1 · relevance 0.40

- **In one sentence**: A set of lecture notes for a one-semester introductory course on General Relativity, adapted from a graduate-level course (PHY555) at the University at Buffalo, SUNY.
- **In plain words**: These are teaching notes, not a research result. They are written to guide a single semester of study of Einstein's theory of gravity, which describes gravity as the curving of space and time. The text provided is only a short course description, so it does not say which specific topics or derivations the lectures cover.
- **Why it matters**: Its value is mainly for students and instructors who want a structured route into General Relativity. It does not report new findings, and the provided text does not indicate how the notes connect to current research.
- **Background needed**: - Basic calculus and linear algebra
- Classical mechanics and Newtonian gravity
- Special relativity (time dilation, the speed of light as a fixed limit)
- Some familiarity with vectors and tensors is helpful, though the notes presumably build these up
- Awareness that General Relativity describes gravity as spacetime curvature · level: introductory

<details><summary>Original abstract</summary>

These are lecture notes suitable for a one-semester introductory course on General Relativity, based on PHY555: General Relativity at the University at Buffalo, SUNY.

</details>

### [Black Hole Scales in the Gravitational S-Matrix](https://arxiv.org/abs/2612.06779)
*Diptarka Das, Aninda Sinha* · `hep-th` · arXiv:2612.06779v1 · relevance 0.21

- **In one sentence**: The paper bootstraps maximally supersymmetric graviton scattering amplitudes in 9 to 11 dimensions and reports absorption bands with discrete scale symmetry at small impact parameter, which the authors compare to numerical relativity simulations of head-on collapse at the black hole formation threshold.
- **In plain words**: The paper studies how gravitons (the hypothetical particles that carry gravity) scatter off each other when they pass close together, using mathematical consistency constraints rather than assuming a black hole in advance. The authors report that at large distances the results match Einstein's known prediction, while closer in the scattering shows a repeating pattern of absorption in which each band sits at about half the distance of the previous one. They say that computer simulations of head-on collapse near the point where a black hole just forms show a similar repeating pattern with a similar ratio.
- **Why it matters**: If the match holds, it would link a particle-scattering calculation to the classical physics of black hole formation, which is a notable connection. The text is a short abstract, so the strength of the evidence and how robust the ratio match is cannot be judged from it alone.
- **Background needed**: - Scattering amplitude: a mathematical quantity giving the probability-like outcome when particles collide.
- Impact parameter: the perpendicular distance by which two colliding particles would miss each other; smaller means closer approach.
- Eikonal phase: an approximation for how much scattering shifts a wave at high energy; Einstein's gravity predicts it at large distances.
- Bootstrap: building answers from consistency requirements (such as unitarity and symmetry) instead of starting from a specific model.
- Supersymmetry: a symmetry relating particles of different spin; "maximal" means the most of it allowed.
- Extra dimensions: the calculation is done in 9 to 11 spacetime dimensions, not the usual 4.
- Numerical relativity: computer simulation of Einstein's equations, used for events like black hole mergers and collapse.
- Discrete scale symmetry: a pattern that repeats at fixed ratios of size, like the same shape at half scale. · level: research-level

<details><summary>Original abstract</summary>

We bootstrap maximally supersymmetric graviton amplitudes in 9 to 11 dimensions. With no black hole input, they match Einstein's eikonal phase at large impact parameter and absorb where a black hole would capture light. Slightly closer in, the gravitons return almost fully. Closer still, absorption recurs in a ladder of bands with a discrete scale symmetry, each at about half the impact parameter of the last. New numerical simulations of head-on collapse at the threshold of black hole formation show such a symmetry with a similar ratio, linking the S-matrix bootstrap to numerical relativity.

</details>

## Statistical physics

### [Non-Hermitian phase transition and critical phenomena in the $\mathbb{Z}_N$ chain](https://arxiv.org/abs/2612.07636)
*Dongchang Liu, Murray Batchelor* · `cond-mat.stat-mech` · arXiv:2612.07636v1 · relevance 0.18

- **In one sentence**: A numerical and analytical study of phase transitions and critical behavior in the non-Hermitian Z_N clock chain of Baxter and Fendley under periodic boundary conditions, for N=3 and 4, including an extended critical phase at the self-dual point.
- **In plain words**: This paper studies a model of many tiny magnets arranged in a line, where the usual rules are changed to use non-Hermitian quantum mechanics (a version whose energy values can be complex). The authors look at how the system switches between an ordered state and a disordered one. They report that, unlike the standard version of this model, the special dividing point is not a sharp switching point but sits inside a whole range of critical behavior.
- **Why it matters**: The text reports that the critical behavior differs from the Hermitian (standard) clock chain, and that it agrees with a Pokrovsky–Talapov transition with space and imaginary time swapped. This may link non-Hermitian models to known transition classes, but the text alone does not establish how general that connection is.
- **Background needed**: - Quantum spin chain: a line of coupled quantum magnets; the model here has N states per site (Z_N clock model).
- Phase transition: a sudden change in the system's collective state as a control parameter, such as coupling strength, is varied.
- Ordered vs disordered phase: ordered means the magnets line up on average; disordered means they do not.
- Non-Hermitian: a model whose operator is not equal to its conjugate, so energies can be complex; this is used in some open-system and gain/loss settings.
- Self-dual point: a symmetry point where the model's two competing terms are balanced.
- Critical phase: a range of parameters where correlations decay as power laws rather than exponentially.
- Critical exponents (z, nu, alpha) and central charge c: numbers describing how quantities scale near a transition and how the system's correlations behave.
- Periodic vs open boundary conditions: whether the chain's ends are joined into a loop. · level: research-level

<details><summary>Original abstract</summary>

We study the non-Hermitian $\mathbb{Z}_N$ clock chain of Baxter and Fendley under periodic boundary conditions. By calculating the groundstate energy, energy gap, fidelity susceptibility, order parameter and entanglement entropy, we characterize the phase transitions for $N=3$ and $4$. The self-dual point lies inside an extended critical phase that separates the $\mathbb{Z}_N$ ordered and disordered phases. This differs from the open chain and the Hermitian clock chain, where the self-dual point is a transition point. For odd $N$, a second critical phase occupies the negative coupling axis. In both critical phases, the gaps close as $1/L$, and the imaginary energies of charged excitations are independent of system size. The correlations decay algebraically with continuously varying exponents, and the effective central charge is $c\approx1$. The transition exponents are consistent with $z=1/2$, $\nu=1$, and $\alpha=1/2$. The resulting critical behavior differs from that of the Hermitian chain. It agrees with a Pokrovsky--Talapov transition in which space and imaginary time are interchanged.

</details>

### [Competing Glauber and KLS Dynamics in a Driven Antiferromagnetic Ising Model](https://arxiv.org/abs/2612.06644)
*R. A. Dumer, M. Godoy, J. F. F. Mendes* · `cond-mat.stat-mech` · arXiv:2612.06644v1 · relevance 0.14

- **In one sentence**: A simulation study of a two-dimensional antiferromagnetic Ising model driven by competing conservative (KLS) and nonconservative (Glauber) dynamics, mapping how temperature, drive, and the competition probability reshape its phase diagram, tricritical points, and metastability.
- **In plain words**: The paper looks at a grid of magnetic spins that prefer to point in opposite directions to their neighbours, and asks how the way the spins are updated changes when they are pushed by an external drive. One update rule swaps neighbouring spins (conserving the total), the other flips single spins at random, and the authors vary how often each is used. They report that the mix changes whether the ordering transition is sharp or gradual, creates reentrant sequences of ordered and disordered phases, and identifies tricritical points separating the two regimes.
- **Why it matters**: It shows that the dynamical rules alone, not just the interactions, can change the order of a phase transition and how stable states are. Its relevance to other driven systems is plausible but the text does not spell out specific applications, so that link is uncertain.
- **Background needed**: - Ising model: a lattice of spins, each up or down, that interact with neighbours; a standard toy model for magnetism and phase transitions.
- Antiferromagnetic: neighbouring spins prefer opposite orientations, producing a checkerboard-like ordered pattern at low temperature.
- Phase transition: an abrupt or continuous change between ordered and disordered states; first-order means abrupt (with coexistence and often hysteresis), second-order means continuous.
- Tricritical point: a special point where a first-order transition line turns into a second-order one.
- Glauber dynamics: a nonconservative update that flips single spins; KLS (Katz-Lebowitz-Spohn) dynamics: a conservative update that swaps neighbouring spins, so the total magnetisation is preserved.
- Nonequilibrium: the system is continually driven, so it need not settle into equilibrium-type behaviour.
- Finite-size scaling and critical exponents: methods that estimate how measured quantities behave with system size near a transition, used to identify universality classes.
- Metastability and hysteresis: states that persist although not the most stable, and path-dependent behaviour when a control parameter is swept back and forth. · level: research-level

<details><summary>Original abstract</summary>

Competing conservative and nonconservative dynamics can profoundly reshape nonequilibrium phase transitions, even when the underlying interactions remain unchanged. Here, we investigate the antiferromagnetic Ising model on a square lattice with competing Katz-Lebowitz-Spohn (KLS) and Glauber dynamics, mapping its phase diagram as a function of temperature, external drive, and competition probability. For purely KLS dynamics, our simulations reveal signatures of phase coexistence and susceptibility scaling consistent with first-order transitions, even without detectable hysteresis. Introducing Glauber spin flips progressively suppresses low-temperature metastability, reshapes the phase boundaries, and generates reentrant sequences between antiferromagnetically ordered and disordered phases. We identify tricritical points that separate first- and second-order transition regimes and show that metastable states depend sensitively on local spin configurations and initial conditions. Despite these pronounced changes in the phase diagram, finite-size scaling at selected continuous transitions yields critical-exponent ratios compatible with the two-dimensional equilibrium Ising universality class. Our results reveal how competing dynamical mechanisms can reorganize phase stability and transition order while preserving equilibrium-like critical behavior.

</details>

## Condensed matter

### [Tensor network study of the thermal Hall effect in the kagome antiferromagnet](https://arxiv.org/abs/2612.06856)
*Yuma Nakanishi, Kota Ido, Satoshi Morita et al.* · `cond-mat.str-el` · arXiv:2612.06856v1 · relevance 0.19

- **In one sentence**: Using the exponential thermal tensor renormalization group, the paper computes finite-temperature thermal Hall current in the spin-1/2 kagome antiferromagnet with out-of-plane Dzyaloshinskii-Moriya interactions, contrasting the 1/9 and 1/3 magnetization plateaus.
- **In plain words**: This paper studies a two-dimensional magnet made of tiny quantum spins arranged in a kagome (triangle-based) lattice. The authors ask how heat flows sideways, a "thermal Hall" effect, when the magnet is held in one of its special plateau states. They used a numerical simulation method that does not need to assume a particular ground state or particle-like picture of the excitations.</plain>
<parameter name="why>The text reports that the 1/3 plateau keeps the heat current at the edges, while the 1/9 plateau lets it spread into the bulk as the system cools, and that the two plateaus have different specific-heat scales. These are presented as testable predictions, but the text does not compare them to experiments, so their experimental relevance is not yet shown.</plain>
<parameter name="why">The kagome antiferromagnet is a well-known test case for frustrated quantum magnetism, and its low-energy excitations are still debated. Heat-transport signatures could help distinguish between competing pictures, though the text itself does not establish this.
- **Background needed**: - Spin: a tiny quantum magnetic moment on each lattice site.
- Kagome lattice: a corner-sharing triangle pattern that makes it hard for neighboring spins to all line up ("frustration").
- Magnetization plateau: a flat step in magnetization versus applied field, where the magnet's total magnetization stays fixed over a range of fields.
- Dzyaloshinskii-Moriya interaction: a twisting coupling between spins that can give heat or charge a preferred sideways direction.
- Thermal Hall effect: a sideways flow of heat produced by a transverse setup; carried here by neutral excitations, not electric charge.
- Tensor network method: a numerical technique for approximating quantum states of many interacting particles on a computer.
- Specific heat: how much heat a material absorbs per degree of temperature change; its temperature dependence reveals low-energy excitations.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The spin-$1/2$ kagome antiferromagnet is a paradigmatic frustrated quantum magnet exhibiting $1/9$ and $1/3$ magnetization plateaus whose microscopic nature and low-energy excitations remain under debate. The thermal Hall effect probes charge-neutral heat carriers, but its finite-temperature behavior in these plateau states remains largely unexplored. Here, using the exponential thermal tensor renormalization group, we calculate the finite-temperature thermal Hall current of the kagome antiferromagnet with out-of-plane Dzyaloshinskii-Moriya interactions. This method allows us to calculate the thermal Hall effect without assuming a specific ground state or quasiparticle picture. We find that the $1/9$ and $1/3$ plateaus exhibit qualitatively distinct finite-temperature behavior. In the $1/3$ plateau, the thermal Hall current remains edge localized, whereas in the $1/9$ plateau it spreads into the bulk upon cooling. This contrast is accompanied by distinct specific-heat scales. Our results provide experimentally testable predictions for the thermodynamic properties, including the thermal Hall effect in the plateau regimes.

</details>

### [Composition-pressure topological phase diagram of TlBi(S$_{1-x}$Se$_x$)$_2$ calibrated against photoemission: Band inversions at $\Gamma$ and $F$ and the origin of the Raman anomalies](https://arxiv.org/abs/2612.07942)
*Zahra Raeisdanaei, Mohammad Hossein Amirkhani, Amirhossein Ahmadkhan Kordbacheh* · `cond-mat.mtrl-sci` · arXiv:2612.07942v1 · relevance 0.14

- **In one sentence**: A relativistic density-functional study maps the bulk topological phase diagram of TlBi(S1-xSex)2 versus Se content and hydrostatic pressure, and proposes a single gap correction, calibrated to ARPES, that reconciles the calculations with photoemission and links Raman anomalies to band inversions at Γ and F.
- **In plain words**: This paper looks at a layered crystal, TlBi(S,Se)2, whose electronic states can be "topological," meaning they carry protected conducting behavior on the surface. The authors calculate how the material's classification changes with the mix of sulfur and selenium and with squeezing pressure. Standard calculations label every composition as topological, which disagrees with photoemission experiments, so they add one empirical correction to the energy gap to bring the two into line.
- **Why it matters**: The work offers a specific, testable prediction: pressures at which TlBiS2 and TlBiSe2 should change their topological character, which the authors tie to existing Raman anomalies. It is a theory paper whose main claims rest on a fitted correction, so the predictions should be checked against new experiments before being taken as settled.
- **Background needed**: - Topological insulator: a material that is an insulator in its bulk but has conducting states on its surface, protected by symmetry.
- Band inversion: when the order of two electronic energy bands flips relative to normal, which is the signature of a topological phase.
- Density-functional theory (DFT): a standard computational method for approximating electronic structure; PBE is a common approximation of the exchange-correlation energy.
- ARPES (angle-resolved photoemission spectroscopy): an experiment that maps electron energies and momenta at a material's surface.
- Raman spectroscopy: light scattering used to probe vibrations of the crystal lattice.
- Gamma (Γ) and F: high-symmetry points in the crystal's momentum-space Brillouin zone where band inversions occur.
- Hydrostatic pressure: uniform squeezing of a crystal in all directions.
- Topological crystalline insulator: a topological phase protected by crystal symmetry rather than time-reversal symmetry alone. · level: research-level

<details><summary>Original abstract</summary>

We determine the bulk topological phase diagram of rhombohedral TlBi(S$_{1-x}$Se$_x$)$_2$ as a function of Se content $x$ and hydrostatic pressure from relativistic density-functional theory with all lattice degrees of freedom relaxed, and we place it on the experimental pressure axis. In PBE the strong-topological-insulator (STI) phase occupies a window of about 4 GPa bounded by the loss of the $\Gamma$ inversion and by the simultaneous inversion of the three $F$ points; leave-one-out tests fix both boundaries to within 0.04-0.7 GPa. PBE nevertheless classifies every composition as an STI at its equilibrium and at its measured lattice, in conflict with photoemission (ARPES), which finds a transition near $x=0.5$. We resolve this conflict with a single gap correction $\Delta$ that opens the inverted gap at $\Gamma$ and the normal gap at $F$ by the same amount and that is evaluated at the measured lattices. Anchoring $\Delta$ to the ARPES critical composition alone gives $\Delta=0.38\pm0.02$ eV. Without further adjustment, the calibrated phase diagram reproduces the bulk gaps of TlBiS$_2$ (0.19 eV) and TlBiSe$_2$ (0.19 eV at $\Gamma$, with the band edges at $\Gamma$), and it predicts the $\Gamma$ inversion of TlBiS$_2$ at $1.8_{-0.2}^{+0.3}$ GPa and the $F$ inversion of TlBiSe$_2$ at $2.5_{-0.3}^{+0.3}$ GPa, coinciding with the two Raman anomalies at 1.8 and 2.5 GPa. TlBiS$_2$ therefore turns from trivial into an STI under pressure and reaches the $\Gamma+3F$ phase only above its structural transition, whereas the 0.5 GPa Raman feature lies below every band inversion. The $\Gamma+3F$ phase has $Z_4=0$ and an even mirror Chern number, and it is the cation-ordered descendant of the SnTe-class topological crystalline insulator, with in-gap surface states on the mirror line.

</details>

## Particle physics

### [Long-lived dark photons and axion-like particles from low reheating freeze-in at the FCC-ee](https://arxiv.org/abs/2612.07366)
*Paulo Areyuna C., Giovanna Cottin, Jorge Lucero* · `hep-ph` · arXiv:2612.07366v1 · relevance 0.17

- **In one sentence**: A phenomenology study of a dark sector with a dark vector boson and an axion-like particle, connected to the Standard Model via dark-axion and Higgs portals, examining displaced-vertex signatures at the FCC-ee and freeze-in dark matter production under low reheating temperatures.
- **In plain words**: This paper asks whether a hidden sector of particles, one that interacts only weakly with ordinary matter, could be seen at a planned future electron-positron collider in Europe. The hidden particles could be long-lived, so they would fly a short distance before decaying, leaving a visible gap between where they are made and where they decay. The authors also check which early-universe temperatures would produce the right amount of dark matter through a slow "freeze-in" process.
- **Why it matters**: The work connects two open questions: what dark matter is, and what the early universe was like before the hot Big Bang phase was fully established. It is a theoretical study based only on the abstract, so it does not show that such particles exist, and its actual reach would depend on the detailed numbers in the full paper.
- **Background needed**: - Dark matter: invisible matter that makes up most of the mass of galaxies; its identity is unknown.
- Standard Model: the established theory of known particles and forces.
- Axion-like particle (ALP): a hypothetical light particle, a relative of the axion proposed to solve other puzzles.
- Dark photon: a hypothetical force carrier, like the photon, but belonging to a hidden sector.
- Portal: a weak interaction channel linking hidden particles to ordinary ones; here the Higgs boson and an axion coupling.
- Freeze-in: a way dark matter forms slowly from very weak couplings, rather than being in thermal equilibrium.
- Reheating temperature: the temperature the universe reached after inflation, when hot matter was re-created.
- Displaced vertex: a decay point clearly separated from the collision point, a signature detectors can search for.
- FCC-ee: a proposed circular electron-positron collider; IDEA is a proposed detector concept for it. · level: research-level

<details><summary>Original abstract</summary>

We study the dark matter and collider phenomenology of a dark sector featuring a dark vector boson and an axion-like particle (ALP), interacting with the Standard Model through the dark-axion and Higgs portals, at the Future Circular Collider in electron-positron mode (FCC-ee). Depending on which portal is enabled and the mass hierarchies of the particles in the dark sector, visible displaced decays of a long-lived mediator (either the dark photon or the ALP) could be identified by the IDEA proposed detector at FCC-ee. Considering freeze-in production of the dark matter candidate in each portal, we determine which values of the reheating temperature are both consistent with the relic abundance and lie in a region of parameter space that searches for displaced vertices can probe. This work joins other efforts in motivating the exploration of low, $\mathcal{O}$(GeV), reheating scenarios with displaced searches at future colliders.

</details>

### [Dark Matter Annihilation Bursts from Compact Objects](https://arxiv.org/abs/2612.06394)
*Ngan H. Nguyen, Erwin H. Tanin* · `hep-ph` · arXiv:2612.06394v1 · relevance 0.17

- **In one sentence**: A proposed regime in which dark matter captured by white dwarfs and neutron stars becomes self-gravitating, collapses, and annihilates in a burst before forming a black hole, with possible photon or neutrino signatures from long-lived mediators.
- **In plain words**: Dark matter, the invisible material thought to make up most of the mass of galaxies, may get trapped inside dense dead stars such as white dwarfs and neutron stars. This paper looks at an in-between case: the trapped dark matter piles up until it collapses under its own gravity and annihilates in a short burst, before any black hole forms. The authors report that such bursts could be bright and rare for white dwarfs, and frequent and weak for neutron stars, which together would look almost like a steady glow.
- **Why it matters**: If the bursts occur, white dwarf bursts could fall into time windows that current transient searches do not cover, and neutron star bursts could still contribute to a steady signal that Galactic Center searches already measure. The text does not show observational results, so whether these signals exist is untested here.
- **Background needed**: - Dark matter: hypothetical invisible matter that interacts with ordinary matter weakly, if at all, and is inferred from gravity.
- Capture and annihilation: dark matter particles can be gravitationally trapped in dense stars, and when two meet they can annihilate and release particles.
- Equilibrium: the steady state where capture rate equals annihilation rate; a common assumption in prior analyses.
- Self-gravitating collapse: when enough dark matter gathers, its own gravity pulls it into a tiny dense clump.
- Mediators: intermediate particles that carry the energy away and decay into photons (light) or neutrinos.
- Galactic Center: the densest region of dark matter in the Milky Way, a common target for searches.
- Transient search: a survey looking for brief, one-time flashes in the sky. · level: research-level

<details><summary>Original abstract</summary>

Dark matter captured by white dwarfs and neutron stars is commonly assumed either to annihilate steadily or to collapse into a black hole. We study the regime in between, in which the dark matter accumulates until it becomes self-gravitating, then collapses and annihilates in a burst before a black hole forms. If the annihilation produces long-lived mediators that decay into photons or neutrinos, the bursts become potentially observable. White dwarfs produce rare, bright bursts with durations and energies that existing transient searches do not cover, motivating broad, model-agnostic searches in the time domain, especially toward the Galactic Center. Neutron stars instead produce frequent, weak bursts that add up to a nearly steady flux, with the same time-average as in capture-annihilation equilibrium. Hence, Galactic Center searches previously interpreted under the equilibrium assumption also probe annihilation cross sections far below the equilibrium threshold.

</details>

## Nuclear physics

### [A new Oslo method normalization procedure using a Bayesian inference framework](https://arxiv.org/abs/2612.06535)
*A. Sebastian, P. Giuliani, A. Spyrou et al.* · `nucl-ex` · arXiv:2612.06535v1 · relevance 0.14

- **In one sentence**: A Bayesian framework that treats the absolute normalization of Oslo-method nuclear level densities and gamma-ray strength functions as a source of systematic uncertainty, using TALYS 2.0 model parameters, and propagates the resulting posteriors to the 99Zr(n,γ)100Zr cross section and astrophysical reaction rate.
- **In plain words**: Atomic nuclei can be described by how many energy levels they have at each energy and how readily they emit gamma rays. The Oslo method measures these properties in experiments, but the measured values have to be scaled to an absolute size using outside information, and that scaling adds uncertainty. This paper uses a probability-based (Bayesian) approach to account for both the measurement noise and this scaling uncertainty, then tests the effect on a neutron-capture rate for zirconium-99.
- **Why it matters**: Neutron-capture rates feed into models of how heavy elements form in stars and into nuclear data used for reactor and other applications, so reliable uncertainty estimates matter. The text does not report the size of the resulting uncertainty changes, so the practical impact is not yet clear from this abstract alone.
- **Background needed**: - Nuclear level density: how many excited energy states a nucleus has at a given energy.
- Gamma-ray strength function: a measure of how likely a nucleus is to emit or absorb gamma rays of a given energy.
- Oslo method: an experimental technique that extracts these two quantities from gamma-ray measurements after nuclear reactions.
- Normalization: fixing the absolute scale of a measured curve using external reference data.
- Bayesian inference: a way of updating probability estimates about model parameters using data, yielding a distribution of plausible values rather than a single value.
- Neutron-capture cross section and reaction rate: measures of how likely a nucleus is to absorb a neutron, relevant to nuclear astrophysics.
- TALYS: a widely used computer code for simulating nuclear reactions. · level: research-level

<details><summary>Original abstract</summary>

Nuclear level densities (NLDs) and $\gamma$-ray strength functions ($\gamma$SFs) are essential inputs to statistical nuclear reaction models used to calculate neutron-capture cross sections and astrophysical reaction rates. The Oslo method provides an experimental approach for extracting these quantities. However, their absolute normalization relies on external experimental or theoretical constraints, introducing systematic uncertainties in addition to the statistical uncertainties associated with the extraction procedure. In this work, we present a Bayesian framework to quantify both sources of uncertainty using model parameters of the NLD and $\gamma$SF models implemented in TALYS 2.0. The resulting posterior distributions are propagated to calculate the $^{99}\mathrm{Zr}(n,\gamma)^{100}\mathrm{Zr}$ neutron-capture cross section and astrophysical reaction rate.

</details>

### [A Tour of Nuclear Density Functional Theory: Foundations and Frontiers](https://arxiv.org/abs/2612.06686)
*Matthew Kafker, Ryan A. Corbin* · `nucl-th` · arXiv:2612.06686v1 · relevance 0.11

- **In one sentence**: A pedagogical review of nuclear density functional theory that builds from Gross-Pitaevskii and nonlinear Schrödinger mean-field equations to Hartree-Fock, illustrates the methods with the GPU-accelerated nedf-py code (including Hartree-Fock convergence across more than 3,000 nuclei), and surveys extensions to superfluidity, fission, and compound nucleus formation.
- **In plain words**: This paper is a guided tour of the mathematical tools physicists use to model atomic nuclei, the dense cores of atoms made of protons and neutrons. It starts with a simpler model of ultracold atom clouds and works up to the theory of nuclei, then runs computer simulations of nuclear shape, vibration, and collisions between heavy ions. The authors also point to current work on how nuclei split apart (fission) and how they briefly form a combined system during collisions.
- **Why it matters**: The text is mainly a teaching resource, so its value is in explaining the framework and showing what it can and cannot do, not in announcing a new discovery. Its tie to large-scale computing and a public-style Python package may make it useful to students and to researchers who want to reproduce or extend the calculations; the text does not give details on how widely the code is used.
- **Background needed**: - Mean-field theory: approximating a complicated many-body system by letting each particle move in an average field made by all the others.
- Schrödinger equation: the basic equation of quantum mechanics that describes how a system's wave function evolves.
- Nonlinear Schrödinger / Gross-Pitaevskii equation: a version where the wave equation depends on the density itself, used for Bose-Einstein condensates (clouds of atoms cooled near absolute zero).
- Hartree-Fock: a standard mean-field method for fermions (particles like protons and neutrons that obey the Pauli exclusion principle).
- Density functional theory: describing a system through its particle density rather than its full wave function.
- Superfluidity: flow without resistance, here among paired nucleons.
- Heavy-ion collision and fission: smashing nuclei together, or a nucleus splitting into pieces.
- GPU: a graphics processor used to speed up numerical computation. · level: research-level

<details><summary>Original abstract</summary>

We present a pedagogical survey of nuclear density functional theory, emphasizing the physical ideas underlying the theory and its application to the structure and dynamics of atomic nuclei. Beginning with the Gross-Pitaevskii equation describing Bose-Einstein condensates, we introduce the nonlinear Schr\"{o}dinger equations characteristic of mean field theories of interacting quantum systems. We then turn to fermionic systems, introducing Hartree-Fock theory and its extension to nuclear density functional theory. To illustrate both the capabilities and limitations of these methods and several characteristic features of nuclear structure and dynamics, we undertake a series of numerical investigations using \texttt{nedf-py}, a GPU-accelerated Python package developed for this work. These investigations include a study of the convergence properties of the Hartree-Fock method across more than 3,000 nuclei, as well as simulations of nuclear collective motion and low-energy heavy-ion collisions. Finally, we consider extensions beyond Hartree-Fock theory, introducing the physics of fermionic superfluidity and discussing recent advances in the microscopic description of nuclear fission and compound nucleus formation. These examples illustrate how the theoretical foundations developed here connect to the frontiers of contemporary nuclear many-body physics. The calculations discussed in this paper range from those performed on a single desktop GPU to those utilizing some of the world's largest supercomputers.

</details>

## Quantum information and computing

### [Quantum machine learning for breast imaging: comparative benchmarks and resource estimates for amplitude encoding](https://arxiv.org/abs/2612.06503)
*Rana Saad, Achraf Toufah, Moulay Youssef El Hafidi* · `eess.IV` · arXiv:2612.06503v1 · relevance 0.19

- **In one sentence**: A controlled benchmark of variational quantum versus parameter-matched classical models for breast imaging tasks (BI-RADS, RSNA-2023, BreastMNIST), with transpilation-based resource estimates for amplitude encoding of mammograms.
- **In plain words**: This paper asks whether small quantum-computing models can classify breast scans better than ordinary computer models with a similar number of settings. The authors ran several comparisons on public mammography datasets, simulating the quantum circuits on classical computers. They found mixed results: the quantum head matched a ResNet50 baseline on one score and trailed it on another, showed no significant difference in a fusion task, and a classical control beat a published quantum network in a replication. They also found that the circuit depth needed to load a mammogram grows quickly with image size, far beyond what current hardware can run.
- **Why it matters**: It gives a fairly careful, matched-baseline check of a quantum machine learning claim in a clinically relevant field, and its resource estimate points to a concrete bottleneck (encoding image data into a quantum circuit). Its relevance to real quantum hardware is limited by the simulation-only evaluation and the extrapolated depth law, so the practical implications remain uncertain.
- **Background needed**: - Quantum machine learning: using parameterised quantum circuits as trainable models, often in a hybrid setup with a classical part.
- Amplitude encoding: storing a list of numbers (such as image pixels) as the amplitudes of a quantum state; it needs a number of qubits that grows with the log of the data size, but preparing the state can require deep circuits.
- Transpilation: rewriting a circuit into the gates a specific hardware can run; circuit depth is the number of sequential steps.
- Statevector simulation: running the quantum circuit exactly on a classical computer, which limits the size of models that can be tested.
- Baselines: ResNet50 is a standard image neural network; BreastMNIST is a small public breast ultrasound benchmark.
- Metrics: AUROC measures how well a model ranks positive versus negative cases; quadratic weighted kappa measures agreement on ordered categories; generalisation gap is the difference between training and test performance.
- BI-RADS is a standard radiology rating scale for breast imaging findings. · level: research-level

<details><summary>Original abstract</summary>

Objective: Quantum machine learning is a promising route to better generalisation from the limited labelled data typical of breast imaging. We compare variational quantum models with matched classical models on clinical breast-imaging tasks and quantify the circuit resources that amplitude encoding of mammograms requires. Approach: Variational quantum and matched classical heads were compared on three tasks, with every quantum model evaluated by exact classical statevector simulation: BI-RADS assessment on CBIS-DDSM (two seeds, exploratory), multimodal malignancy classification on RSNA-2023 (20 paired seeds) and a matched-budget replication on BreastMNIST. Amplitude-encoding circuits were transpiled to a superconducting backend model at five image sizes up to 32x32 pixels, and the fitted depth law was extrapolated to clinical resolutions. Main results: A hybrid quantum head matched a ResNet50 head on quadratic weighted kappa (+0.015) and trailed on macro-AUROC (-0.016); a variational fusion head showed no significant difference from a parameter-matched classical head ($\Delta$AUROC -0.0063 [-0.0132, +0.0006]); and in a matched-budget replication of a published 57-parameter quantum convolutional network, a 50-parameter classical control was ahead at every training size. Ordinal decoders roughly halved the generalisation gap of both heads. Transpiled depth grew by about 8.3 per pixel, which places mammographic resolutions 136 to 5,655 times beyond an executable depth of $10^4$. Significance: Input encoding is the key design challenge for quantum models in mammography. Encodings of low-dimensional representations, evaluated against matched classical baselines, are a promising direction for clinical quantum machine learning.

</details>

### [Strong converse for visible ensemble-source quantum state redistribution](https://arxiv.org/abs/2612.07895)
*Kohdai Kuroiwa* · `quant-ph` · arXiv:2612.07895v1 · relevance 0.15

- **In one sentence**: The paper proves a strong converse (accuracy collapses to zero beyond the achievable rate threshold) for the full achievable rate region of visible ensemble-source quantum state redistribution, using a Rényi-entropy method.
- **In plain words**: The paper studies a quantum version of a data-transfer task: a sender must pass a quantum system to a receiver while keeping its correlations with other parties intact, using quantum and classical channels plus shared entanglement. Here the quantum states come from a random mix (an ensemble) rather than identical copies, and the sender may use the label of which state was drawn. The authors show that if the sender tries to communicate faster than the theoretical limit, the success rate falls off to zero, not just gets worse.
- **Why it matters**: A strong converse gives a sharp boundary for what is possible, so the limit is not just a loose bound. The authors say the Rényi-entropy method may carry over to other tasks involving ensemble sources, but the text does not show that extension.
- **Background needed**: - Quantum state: the description of a quantum system, which can be mixed or pure.
- Entanglement: correlation between quantum systems that can be used as a resource.
- Rate region: the set of communication rates (quantum and classical bits per use) that can be achieved with vanishing error.
- Converse: a proof that rates beyond a limit cannot be achieved. A strong converse says success probability drops to zero beyond that limit, not just that error rises.
- Ensemble source: a set of states each drawn with some probability, rather than many copies of one state.
- Visible setting: the sender knows the classical label of the drawn state.
- Rényi entropy: a family of entropy measures, parameterised by an order, used here as the analytic tool.
- Referee: a third party who holds a purifying system to check correlations are preserved. · level: research-level

<details><summary>Original abstract</summary>

Strong converse is a remarkable phenomenon in information theory: the accuracy of an information-processing task drops abruptly to zero once one attempts to operate beyond the threshold at which faithful execution is possible. In this work, we investigate the strong converse property for visible ensemble-source quantum state redistribution. In this task, the sender attempts to transmit a quantum system to the receiver while maintaining correlations among quantum systems held by the sender, the receiver, and the referee, with the assistance of quantum and classical communication and shared entanglement between the sender and the receiver. Conventional quantum state redistribution considers identical copies of a pure state. In ensemble-source quantum state redistribution, by contrast, the target states are drawn from a quantum ensemble, so the model covers more general scenarios. In particular, we focus on the visible setting, in which the sender can use the classical label of the sampled state during encoding. Using a R\'enyi-entropy approach, we establish the strong converse for the entire achievable rate region of visible ensemble-source quantum state redistribution. Our results provide a new strong converse property in quantum information theory, and we believe the method may extend other information-processing tasks involving ensemble sources.

</details>

## Optics and atomic physics

### [Pumping Thermal Motion into a Phonon Laser via Coherent Excitation Addition](https://arxiv.org/abs/2612.06696)
*Yu Zheng, Lyu-Hang Liu, Yuan Tian et al.* · `physics.optics` · arXiv:2612.06696v1 · relevance 0.11

- **In one sentence**: The paper reports a levitated silica microsphere in an asymmetric dual-beam optical trap, where coherent excitation addition with phase-matched push-pull optical forces drives a thermal mechanical mode into phonon lasing without a gain medium or cavity.
- **In plain words**: Scientists studied how to make a tiny vibrating glass bead, floating in air by laser light, move in a coherent, laser-like way rather than just jiggling randomly from heat. They found that adding energy in an organized, phase-matched way, instead of simply heating the bead, pushed its vibration into a lasing state. As the pumping increased, the vibration's frequency spread narrowed sharply and its light-statistics measure moved toward the value expected of a laser.
- **Why it matters**: It challenges the idea that laser-like coherence needs an inverted gain medium or a cavity, which may matter for precise sensing of motion and frequency. The text does not show practical applications beyond the suggestion of precise frequency measurement under strong environmental noise, so that link is unconfirmed.
- **Background needed**: - Phonon: a quantum of mechanical vibration, the sound-like counterpart of a photon of light.
- Phonon laser: a device that produces coherent, in-phase mechanical vibration, analogous to an optical laser.
- Brownian motion: random jiggling of a small object from thermal energy.
- Linewidth: the spread of frequencies in a vibration; narrower means a purer tone.
- Second-order correlation g(2)(0): a statistic of intensity fluctuations; near 2 indicates thermal light or motion, near 1 indicates coherent, laser-like behaviour.
- Optical trap / levitation: holding a particle in place with focused laser beams.
- Gain and cavity: the conventional ingredients (an amplifying medium inside a resonator) used in ordinary lasers. · level: research-level

<details><summary>Original abstract</summary>

High thermal mode occupation alone cannot establish laser coherence, which typically requires intracavity gain. Incoherent thermal pumping introduces randomly phased excitations and produces only a heated thermal state. Here we employ coherent excitation addition to pump a thermal mechanical mode into a phonon-lasing state, requiring neither an inverted medium nor a cavity. We realize this with a silica microsphere levitated in an asymmetric dual-beam trap at atmospheric pressure. A phase-matched push-pull optical force provides mechanical gain, while energy-dependent feedback saturates it at a finite amplitude. Increasing coherent pumping drives the mode from thermal Brownian motion to phonon lasing, with the linewidth narrowing from $12.9\,\mathrm{kHz}$ to $5.46\,\mathrm{Hz}$ and the zero-delay second-order correlation $g^{(2)}(0)$ falling from $1.983$ toward unity. These results demonstrate that laser coherence can be achieved through external coherent excitation addition, complementing the conventional cavity-based scheme with a gain medium. This approach also enables precise frequency measurement under strong environmental decoherence.

</details>

### [Photonic-chip-enabled computational aberration correction for high-performance electron spectroscopy](https://arxiv.org/abs/2612.07078)
*Chenyu Guo, Jian Li, Ting Lei et al.* · `physics.optics` · arXiv:2612.07078v1 · relevance 0.10

- **In one sentence**: A photonic-chip microresonator imprints a comb of optical sidebands onto an electron beam, giving a frequency-referenced energy scale that enables computational calibration and aberration correction in an electron spectrometer without multipole correctors.
- **In plain words**: Electron microscopes can measure what a material is made of by sorting electrons by energy, but the instruments that do this need very precise and expensive lens hardware to keep the readings accurate. This paper proposes using a tiny light-emitting chip to stamp a set of evenly spaced energy markers onto the electron beam, which act like a built-in ruler. Software then uses these markers to correct distortions after the measurement, and the authors report that this reduced modeled errors from electron-volt scale down to a few millielectronvolts in one magnetic sector setup.
- **Why it matters**: Correcting spectrometer errors in software rather than only in hardware could make high-precision electron spectroscopy cheaper and more widely available. The text reports results only for one instrument configuration and modeled aberrations, so how far the approach generalizes to real-world instruments is not shown here.
- **Background needed**: - Electron energy spectroscopy: measuring how much energy electrons lose or gain after passing through a sample, which reveals chemical and electronic makeup.
- Aberrations: lens imperfections that blur or shift measurements; here, energy-scale distortions.
- Aberration correction: fixing these errors, either with extra hardware (multipole correctors) or afterward with computation.
- Microresonator: a tiny optical ring or disk on a chip that builds up light at specific, evenly spaced frequencies (a frequency comb).
- Sidebands: extra frequencies created on either side of a light frequency; here they are transferred onto electrons as energy markers.
- Magnetic sector: a magnet that bends electrons and separates them by energy; a 90° version is a common design.
- Millielectronvolt (meV): one thousandth of an electron-volt, a very small energy unit. · level: research-level

<details><summary>Original abstract</summary>

Computational methods are reshaping microscopy by extracting information beyond conventional imaging and correcting instrumental imperfections after acquisition. In electron microscopy, four-dimensional scanning transmission electron microscopy and computational reconstruction techniques have enabled retrospective aberration correction and resolution beyond conventional limits. Electron spectroscopy complements imaging by probing the chemical, electronic, vibrational and optical properties of matter at atomic scales. Yet high-performance electron spectrometers still rely heavily on sophisticated electron optics to suppress aberrations before detection. Here we introduce optically referenced computational electron spectroscopy, in which a photonic-chip microresonator imprints a comb of precisely spaced photon sidebands onto the electron beam, providing a frequency-referenced energy ruler for computational calibration and aberration correction. With only 9~$\mu$W of optical input power, the proposed scheme generates about 125 reference sidebands, with an energy span that can be extended by increasing the optical power. Applied to a $90^\circ$ homogeneous-field magnetic sector without multipole aberration correctors, the approach suppresses electronvolt-scale spectral distortions, reducing residual contributions of modeled aberrations to a few millielectronvolts. We further demonstrate the recovery of spectral features across both low-loss and core-loss regimes, highlighting the versatility of the computational correction framework. By transferring spectrometer calibration and aberration correction from complex electron-optical hardware to a photonic and computational framework, our approach establishes a new architecture for high-performance electron spectrometers, with the potential to make nanoscale chemical, vibrational and optical spectroscopy more precise and broadly accessible.

</details>

## Fluids and plasma

### [Lagrangian tracking of plasma blobs from drift-wave to interchange scrape-off-layer turbulence](https://arxiv.org/abs/2612.07219)
*K. Lim, L. S. Chan, F. Xing et al.* · `physics.plasm-ph` · arXiv:2612.07219v1 · relevance 0.09

- **In one sentence**: Lagrangian tracer analysis of how plasma inside density blobs in the tokamak scrape-off layer is retained and radially transported across drift-wave- to interchange-dominated turbulence in 2D flux-driven drift-reduced fluid simulations.
- **In plain words**: This paper studies clumps of hot, dense plasma (called blobs) that drift outward from the core edge of a fusion device, where they can damage walls and carry heat and particles away. The authors place virtual tracer particles that move with the flow to follow the plasma that starts inside each blob. They find that blobs can move outward while the plasma they started with stays behind in some turbulence regimes, and is carried outward in others.
- **Why it matters**: Blob motion is a main route for heat and particles to reach the walls in fusion plasmas, so knowing whether a moving blob really moves its own plasma matters for predicting that loss. The reduced model is a useful simple description, though it underestimates how long blobs keep their plasma, so its accuracy is limited.
- **Background needed**: - Tokamak: a doughnut-shaped magnetic device used for fusion research.
- Scrape-off layer (SOL): the thin outer edge region where hot plasma flows toward the walls.
- Blob: a filament-like parcel of denser plasma that gets flung outward by turbulence.
- Drift-wave vs. interchange turbulence: two different instability mechanisms that drive the turbulence; the paper compares them.
- Lagrangian tracer: a virtual particle that moves with the flow, used to follow fluid parcels.
- Eddy time: a characteristic turnover time of a swirling flow structure.
- Strain and diffusion: stretching of the flow and random spreading that mix plasma with its surroundings.
- Reduced model: a simplified mathematical description that approximates the full simulation. · level: research-level

<details><summary>Original abstract</summary>

The retention and radial transport of plasma within blobs in the scrape-off layer (SOL) are investigated using Lagrangian tracers advected by the ExB flow in two-dimensional, flux-driven, drift-reduced fluid simulations ranging from drift-wave (DW)-dominated to interchange (IC)-dominated turbulence. In both regimes, density blobs persist for several eddy times while exchanging plasma with their surroundings. In DW-dominated turbulence, blobs propagate relative to the plasma, losing half their initial plasma within approximately one eddy time without transporting it outward. In contrast, IC blobs retain half their initial plasma for approximately two eddy times and carry it outward, while strain and diffusion lead to plasma exchange. In IC-dominated turbulence, newly entrained plasma accounts for about 40% of the blob-associated radial flux at the reference detection threshold, whereas rotationally coherent vortices contribute little to radial transport. A reduced model combining relative pattern motion and mixing due to strain and diffusion captures the regime dependence of plasma retention, although it systematically underestimates retention times. These results demonstrate that outward blob propagation does not necessarily imply outward transport of the plasma initially contained within blobs.

</details>

### [Moisture dynamics and inertial-particle clustering in multiphase stratified turbulence](https://arxiv.org/abs/2612.06452)
*Gast\'on Fainsod, Pablo Daniel Mininni* · `physics.flu-dyn` · arXiv:2612.06452v1 · relevance 0.08

- **In one sentence**: Three-dimensional simulations of a moist Boussinesq model with vapor, liquid water and latent heat show how inertial particles transport and cluster in stratified, phase-changing turbulence, using mean-square displacement, multi-particle dispersion and Voronoi tessellation analysis.
- **In plain words**: This paper studies how small, heavy-ish particles (like droplets or aerosols) move and bunch together in air that is layered by density, contains moisture, and turbulent swirling. The authors ran detailed computer simulations of such moist layered air and tracked the particles. They report that layering pushes particles sideways more than up and down, and that particles bunch up most in turbulent layers, less near the edges between vapor-rich and liquid-rich zones, though some bunching remains there.
- **Why it matters**: Clustering of particles affects how droplets grow and collide in clouds, which matters for weather and climate models. The text suggests moisture and phase changes may add a new influence on clustering beyond the usual flow-only picture, but the text alone does not show how large this effect is in real atmospheres.
- **Background needed**: - Inertial particles: particles that do not follow the fluid exactly because of their mass, so they can drift out of swirling regions.
- Preferential concentration/clustering: the tendency of such particles to gather in certain parts of a turbulent flow rather than spread evenly.
- Boussinesq model: a simplified way to model fluid motion where density differences matter only through buoyancy (lift or sink due to density).
- Stratified flow: fluid arranged in horizontal layers of different density, which suppresses vertical motion and supports gravity waves.
- Latent heat release: heat given off when vapor condenses into liquid, which feeds back on the flow.
- Mean-square displacement and multi-particle dispersion: measures of how far particles spread over time, singly and in groups.
- Voronoi tessellation: a way of dividing space into cells around particles; cell size statistics reveal how crowded or clustered particles are.
- Direct numerical simulation (DNS): solving the full fluid equations on a fine grid without modeling the small-scale turbulence. · level: research-level

<details><summary>Original abstract</summary>

The dynamics of inertial particles in turbulent flows plays a central role in atmospheric and environmental processes. While preferential concentration and clustering of inertial particles have been extensively studied in homogeneous and isotropic turbulence, less is known about their behavior in stratified moist flows where turbulence coexists with gravity waves and phase transitions. We investigate the transport and clustering of inertial particles in three-dimensional direct numerical simulations of a moist Boussinesq model that includes water vapor, liquid water, and latent heat release. Simulations reveal the emergence of strongly anisotropic turbulent states characterized by layered moisture structures and the coexistence of turbulence-dominated and wave-dominated regions. We analyze particle transport through mean-square displacements and multi-particle dispersion, showing that stratification enhances horizontal transport while suppressing vertical motion. Using three-dimensional Vorono\"i tessellations, we quantify preferential concentration and show that clustering depends on both particle inertia and the degree of moist stratification. Beyond the classical tendency of inertial particles to accumulate in strain-dominated regions, clustering is also influenced by moisture structures: a second-order correction in the particle response time couples the divergence of the particle velocity to buoyancy gradients, and its contribution is non-negligible for the more inertial particles. Clustering is strongest in turbulence-dominated layers, while in the wave-dominated layers found near the interfaces separating vapor-rich and liquid-water-rich regions it is weaker but persists. The results suggest that phase transitions and the spatial organization of moisture can provide an additional mechanism affecting particle clustering in turbulence.

</details>

## Biological physics

### [Sensing Life Beyond the Classical Limit: Quantum Biotechnology from Cell to Clinic](https://arxiv.org/abs/2612.07508)
*Issam A. Awad, Warwick P. Bowen, Robijn F. Bruinsma et al.* · `physics.bio-ph` · arXiv:2612.07508v1 · relevance 0.11

- **In one sentence**: A review that surveys 27 quantum biotechnologies, from clinical magnetometers and hyperpolarized MRI to spin-qubit probes in living cells, ranks proposed quantum effects in biology by evidence strength and lists 32 open problems.
- **In plain words**: This paper is a broad review of how quantum effects, such as the behavior of tiny magnetic "spins," are being used to measure living things. It covers tools already in clinics, like brain magnetometers and a scan that tracks tumor metabolism, and newer experiments that probe single proteins inside cells. The authors also sort claims about quantum effects in biology by how well they are supported and suggest milestones for the next twenty years.
- **Why it matters**: It maps where quantum sensing is moving from the lab toward medicine and what questions remain open, which may help researchers decide what to test next. The text is a survey and proposal rather than a set of new measured results, so its forecasts are the authors' expectations, not established outcomes.
- **Background needed**: - Spin qubit: a tiny quantum system, such as an electron or nuclear spin, whose magnetic orientation can hold quantum information for a while.
- Coherence: the ability of such a system to keep its quantum phase steady; loss of it limits how precise a measurement can be.
- Hyperpolarized MRI: a boosted form of magnetic resonance imaging that makes certain molecules' signals much stronger, used to image metabolism.
- Radical pair: a pair of molecules each with an unpaired electron; radio waves can change how such pairs react, which is one proposed quantum effect in biology.
- Ensemble vs. single molecule: measuring averages over many copies versus reading one copy at a time.
- Open quantum system: a quantum system that exchanges energy or information with a noisy surrounding environment, such as a living cell. · level: research-level

<details><summary>Original abstract</summary>

Quantum sensing now operates in living systems. Quantum magnetometers record brain activity in the clinic, and hyperpolarized magnetic resonance imaging (MRI) maps tumor metabolism in patients. Within the past two years, a genetically encoded spin qubit has been driven coherently in cooled human cells, and radio waves have driven radical-pair spin dynamics in living bacteria and a living animal. We assess 27 quantum biotechnologies, from clinical magnetometers and hyperpolarized MRI to probes inside living cells and entangled light. For each we state the quantum resource it uses, what it adds beyond the best available method, the scale it reaches today, and its main limitation. Classical biophysics moved from ensembles in tissue to single molecules in cells a generation ago. The genetically encoded probes demonstrated so far are read as averages over many copies. A single copy, read alone, would report the magnetic field, nuclear spins, and radicals within a few nanometers of one protein in a living cell. Radio waves can shift radical-pair yields in a protein. Switching them on and off while recording a cellular response, such as gene expression, would show whether spin coherence in a protein can control that response. We sort proposed quantum effects in biology by the strength of their evidence, from established to speculative, and treat living matter as a laboratory for open quantum systems. We set milestones from laboratory demonstration to clinical use over the next twenty years, and pose 32 open problems in neuroscience, metabolism, pathological processes and treatment, cell and molecular biophysics, measurement and control of biomolecules, quantum biology, and open quantum systems in living matter.

</details>

## Climate, atmosphere and Earth

### [Km-scale weather forecasts in regions with little to no data](https://arxiv.org/abs/2612.06594)
*Bj\"orn L\"utjens, Paolo Giani, Campbell D Watson et al.* · `physics.ao-ph` · arXiv:2612.06594v1 · relevance 0.11

- **In one sentence**: A machine-learning emulator of kilometre-scale weather physics, pretrained on WRF simulations over the Americas, is tested for zero-shot and few-shot transfer to new regions, including across hemispheres.
- **In plain words**: Detailed weather models that resolve thunderstorms at scales of 1 to 10 km are very useful for forecasting extreme weather, but they are expensive to run and most of the world lacks the high-resolution data needed to train faster machine-learning versions. This paper builds an emulator that is first trained on data from North and South America and then tested on regions it has never seen. The authors report that it matches a established regional weather model's average surface forecast skill and captures mountain winds better than typical global ML models, and that a small amount of local data plus this pretraining can cut the data needed by up to 97%.
- **Why it matters**: Most km-scale ML emulators exist only in a few well-observed regions, so a model that transfers to new places could extend high-resolution forecasting to data-poor areas. The text is a preprint-style summary and does not show how well this holds up operationally, so the practical impact is still uncertain.
- **Background needed**: - Numerical weather prediction: physics-based models that simulate the atmosphere on a grid.
- Km-scale (convection-permitting) models: grids of 1 to 10 km that explicitly represent thunderstorms, rather than parameterising them.
- Emulator: a fast machine-learning model trained to imitate a slower physics-based model.
- Reanalysis: a gridded historical record that blends observations with a model; ERA5 is a global example.
- WRF and HRRR: regional weather models; HRRRv1 is a US high-resolution rapid refresh model used here as a benchmark.
- Zero-shot vs few-shot: applying a model to unseen regions with no local training data vs with a small amount of local data.
- Lat-lon encodings vs boundary forcings: ways of telling the model where it is on Earth; the paper replaces the former with the latter.
- Hemisphere flip augmentation: a training trick that mirrors data between hemispheres to add variety. · level: research-level

<details><summary>Original abstract</summary>

Physics-based models that explicitly resolve convection at km-scale (1-10km) are essential to forecasting extreme weather. Emulating these models with machine learning (ML) improves the mean skill and computational cost of regional weather forecasts, but ML training requires km-scale (re-)analysis datasets that are unavailable across much of the world. So, km-scale emulators only exist in a few regions. We propose a km-scale emulator that can generalize outside of its training region. In a "zero-shot" setting the emulator has never seen the test regions during training and can simulate mesoscale atmospheric phenomena, match a weather model's (HRRRv1) mean surface forecasting skill, and resolve mountain winds better than most global ML weather emulators (represented by ERA5). In a "few-shot" setting in which limited km-scale reanalysis data over the test regions is available, we show that pretraining on other regions can reduce data requirements by up to 97% in comparison to training a region-specific emulator from scratch. We achieved these results by pretraining our emulator, Prithvi-WxCv2, on randomly sampled tiles from km-scale WRF data in North and South America, replacing lat-lon encodings with boundary forcings, and introducing a hemisphere flip augmentation. Our results demonstrate that emulators can learn internal representations of atmospheric dynamics that generalize to a new region -- even across hemispheres -- taking a step towards km-scale forecasts anywhere in the world.

</details>

### [Summertime midlatitude circulation trends: important mechanisms, their representation in a seasonal prediction system, and the role of external forcing](https://arxiv.org/abs/2612.07794)
*Jacob W. Maddison, Daniel J. Befort, Michael Mayer et al.* · `physics.ao-ph` · arXiv:2612.07794v1 · relevance 0.10

- **In one sentence**: Examines how summertime Northern Hemisphere upper-level circulation trends in reanalyses, seasonal hindcasts and CMIP simulations differ, linking the gap to Indian summer monsoon Rossby wave sources and to the model response to CO2 forcing.
- **In plain words**: Several recent very hot northern summers showed a wavy pattern of high-altitude winds that stretches around the hemisphere, and this pattern has strengthened in observation-based datasets over recent decades. The authors ask why seasonal forecast models reproduce this trend much more weakly, and they trace part of the cause to the Indian monsoon, which acts as a source of large-scale waves. They also ran forecast experiments with CO2 held constant or amplified, and found that amplifying CO2 made the simulated trends look more realistic.
- **Why it matters**: The circulation pattern is linked to persistent European heat extremes, so errors in how models capture it matter for seasonal prediction and climate projections. The text suggests the monsoon and the model's response to CO2 may be part of the explanation, but it does not show how large the effect is on actual forecasts of heat.
- **Background needed**: - Rossby waves: large meandering waves in the upper atmosphere that steer weather systems; a "circumglobal" wave runs around the whole hemisphere.
- Wave-5 pattern: a circulation shape with five wave crests around the globe.
- Reanalysis: a gridded dataset that blends past observations with a weather model to reconstruct the atmosphere.
- Seasonal hindcast: a model run started from observed conditions and run forward for months, then checked against what happened, to test forecast skill.
- CMIP: the coordinated set of long-term climate model simulations used in IPCC assessments.
- Subtropical Rossby wave source: a region where tropical heating (here the Indian monsoon) generates waves that propagate poleward.
- Counterfactual experiment: a model run with altered forcing (e.g., CO2 held fixed or boosted) to isolate its effect. · level: research-level

<details><summary>Original abstract</summary>

Several recent extremely hot boreal summers have featured a Northern Hemisphere extratropical circulation pattern resembling an amplified circumglobal Rossby wave. Consistent with this, upper-level circulation trends in reanalyses over recent decades exhibit a pronounced wave-5 pattern. However, these trends are substantially weaker in initialized seasonal hindcasts from ECMWF and in free-running CMIP climate simulations. Here, we investigate the mechanisms driving the circulation trends in reanalysis and why seasonal hindcasts fail to reproduce their magnitude. We show that midlatitude Rossby wave trends are linked to changes in the subtropics. In particular, subtropical Rossby wave sources associated with the Indian summer monsoon promote large-scale wave patterns resembling the observed circulation trend, while the wave source itself exhibits a significant positive trend over the recent period. Both this trend and the model response to the Rossby wave source are weaker in the seasonal hindcasts, potentially explaining their weaker circulation trends and pointing to deficiencies in the representation of, and/or response to, the monsoon. We further investigate the role of external forcing, particularly CO2, using novel counterfactual seasonal hindcast experiments in which anthropogenic forcing since 1993 is either held constant or amplified. Amplifying CO2 forcing improves the simulated circulation trends, suggesting that the model response to increasing CO2, including its influence on ocean warming, may be too weak. Our results highlight the importance of accurately representing the Indian summer monsoon and its forced response to climate change for simulating and projecting large-scale circulation changes affecting Europe, with important implications for regional extreme-temperature events.

</details>

## Cosmology

### [Probing Neutrino Physics and Gravity with Large-Scale Structure and Beyond](https://arxiv.org/abs/2612.07022)
*Sourav Pal* · `astro-ph.CO` · arXiv:2612.07022v1 · relevance 0.16

- **In one sentence**: A doctoral thesis using the large-scale distribution of galaxies and hydrogen-line maps to constrain massive and interacting neutrinos and Hu-Sawicki f(R) modified gravity, with a focus on the redshift-space bispectrum.
- **In plain words**: The thesis asks how the universe's large-scale clumping of matter can reveal two things: how heavy neutrinos are and whether gravity works differently on cosmic scales than Einstein's theory predicts. The author uses detailed statistics of how galaxy positions cluster, including three-point (bispectrum) statistics, and combines galaxy surveys with maps of hydrogen emission. The reported results include tighter limits on interacting neutrinos from existing BOSS data and forecasts for future surveys.
- **Why it matters**: Neutrino mass and possible departures from General Relativity are both open questions in fundamental physics, and cosmological surveys are one of the few ways to test them. The abstract's forecasts (for example, a neutrino-mass uncertainty of about 0.02 eV for combined Euclid and CMB-S4 analyses) are projections, not measured results, so their real-world reach depends on how future data turn out.
- **Background needed**: - Large-scale structure: the web of galaxies and dark matter that forms over cosmic time; its clustering encodes the underlying physics.
- Neutrinos: nearly massless, very light particles; their mass slows the growth of clumps on small scales.
- Power spectrum vs. bispectrum: the power spectrum measures clumping at each scale (two-point statistic); the bispectrum measures how triples of scales correlate (three-point statistic) and can carry extra information.
- Redshift-space distortions: galaxy positions appear shifted along the line of sight because of their motion, which must be modelled.
- f(R) gravity: a modified-gravity theory (Hu-Sawicki form) that can change structure growth; the parameter f_R0 sets its strength.
- Effective Field Theory of Large-Scale Structure (EFTofLSS): a framework for modelling clustering on large, mildly nonlinear scales.
- BOSS, Euclid, CMB-S4, Lyman-alpha and 21-cm: galaxy and cosmic-microwave-background surveys and hydrogen-line probes used or forecast in the work. · level: research-level

<details><summary>Original abstract</summary>

The large-scale structure of the Universe provides a powerful laboratory for testing fundamental physics. This thesis investigates two phenomena that govern cosmic structure formation: the suppression of growth by massive and interacting neutrinos, and the potential enhancement of structure driven by modifications to General Relativity, specifically $f(R)$ gravity. Using higher-order clustering statistics, namely the redshift-space bispectrum, and multi-tracer cross-correlations at intermediate and high redshifts, it shows how the distinct signatures of neutrino physics and of the nature of gravity can be robustly extracted. Employing the Effective Field Theory of Large-Scale Structure with BOSS DR12 full-shape data, the thesis significantly tightens lower bounds on the onset of neutrino free-streaming, ruling out moderately interacting modes with current data, and projects $\sigma(\sum m_\nu) \approx 0.02$ eV for future Euclid and CMB-S4 joint analyses. To probe smaller scales and higher redshifts, it develops a novel model for the Lyman-$\alpha$ and 21-cm cross-correlation power spectrum; forecasts show that this multi-tracer approach substantially improves over CMB-S4 alone in constraining moderately interacting neutrino modes. The central focus is the redshift-space bispectrum. By modifying Eulerian perturbation theory kernels to include redshift-space distortions (RSD) and the scale-dependent effects of Hu-Sawicki $f(R)$ gravity, a full spherical harmonic decomposition of the bispectrum is performed. RSD substantially amplifies the signatures of both massive neutrinos and modified gravity, and the monopole and quadrupole from folded and squeezed triangles deliver signal-to-noise ratios of $\sim 30$ and $15$ for $|f_{R0}| = 10^{-5}$. The redshift-space bispectrum thus yields independent, high-precision constraints beyond the reach of power-spectrum-only analyses.

</details>

### [Testing the Limits of Neutrino-Assisted Early Dark Energy](https://arxiv.org/abs/2612.07982)
*Mary Gerhardinger, Tanvi Karwal, Justin Khoury et al.* · `astro-ph.CO` · arXiv:2612.07982v1 · relevance 0.14

- **In one sentence**: A study of a neutrino-coupled early dark energy scalar field, showing via an estimated bound and background-level MCMC fits for quartic and axion-like potentials that the peak early-dark-energy fraction is likely too small to substantially ease the Hubble tension.
- **In plain words**: Cosmologists disagree about how fast the universe is expanding today: measurements from nearby stars and from the early universe's leftover glow give different answers, the "Hubble tension." One proposed fix is a temporary extra energy component called early dark energy, which would need to switch on around the time matter and radiation had equal energy density. This paper tests a version where the extra field is triggered by neutrinos becoming slow-moving at that time, and finds that the amount of such energy is likely too small to resolve the disagreement.
- **Why it matters**: It tests whether a physical trigger, neutrino mass, can remove the awkward fine-tuning that early dark energy normally needs, and it gives a concrete limit on how much such energy can exist. The text does not say how broadly the limit applies beyond the potentials studied, and it explicitly leaves more general potentials and trajectories open.
- **Background needed**: - Hubble tension: measured expansion rates today from different methods disagree.
- Early dark energy (EDE): an extra scalar field that adds a small share (about 10%) of energy for a short period in the early universe, then fades.
- Scalar field: a field with a single value at each point in space, like a dial, that can drive energy changes.
- Potential: the "shape" of the field's energy landscape; quartic, sextic and axion-like are different shapes.
- Matter-radiation equality: the era (about redshift 3000) when matter and radiation contributed equal energy.
- Neutrinos becoming non-relativistic: when neutrinos slow down enough that their mass energy dominates their motion energy.
- Effective field theory (EFT) bound: a consistency limit on how strongly the field may couple to neutrinos.
- MCMC (Markov chain Monte Carlo): a statistical method that samples many model parameter combinations to fit data.
- Background-level analysis: fits only the smooth average expansion history, not detailed structure. · level: research-level

<details><summary>Original abstract</summary>

The Hubble tension may point to new physics around matter-radiation equality. Early Dark Energy (EDE) is a family of models which can relieve this tension through a scalar field that contributes $\sim$10\% of the total energy density around $z \sim 3000$ and rapidly becomes negligible thereafter. Doing so, however, requires tuning the field's initial conditions so that it becomes dynamical at this epoch and demands an unnaturally small scalar mass. We study a variant in which the scalar couples to the Standard Model neutrinos: as neutrinos become non-relativistic near equality, their energy density sources the field, supplying a physical trigger for the EDE epoch and potentially alleviating the coincidence problem. We investigate several realizations of this mechanism. For convex potentials and trajectories that adiabatically track the effective-potential minimum, the balance between the bare potential and the neutrino coupling bounds the scalar energy density in terms of the neutrino stress-energy trace. Combining this with the effective field theory (EFT) restriction on the coupling yields an estimated upper bound on the peak EDE fraction of order $10^{-2}$ for a benchmark interacting-neutrino mass of $0.5\,\mathrm{eV}$, which is below the $f_{\rm EDE}\sim0.1$ typically required to appreciably alleviate the Hubble tension. We test this prediction numerically using background-level Monte Carlo Markov Chain (MCMC) analyses for quartic and axion-like potentials, supplemented by background evolution calculations for a sextic potential. The numerical results favor small EDE fractions for the representative models considered, with the inferred Hubble constant remaining close to its $\Lambda$CDM value. Our results therefore place significant constraints on these realizations of neutrino-assisted EDE, while leaving open the possibility of more general potentials and dynamical trajectories.

</details>

## Galaxies

### [Ansky: Quasi-periodic eruptions in a supermassive black hole binary](https://arxiv.org/abs/2612.07076)
*Na Wang, Tong Liu, Yan-Qing Qi et al.* · `astro-ph.HE` · arXiv:2612.07076v1 · relevance 0.19

- **In one sentence**: A proposed hierarchical triple model (central SMBH, a satellite black hole crossing its accretion disc, and an outer SMBH companion) is offered to explain the lengthening recurrence intervals and non-monotonic peak luminosity of the quasi-periodic eruption source Ansky.
- **In plain words**: Ansky is a galaxy nucleus that gives off repeating bursts of soft X-rays, and the gaps between bursts have grown from about 5 days in 2024 to about 10 days in 2025 and about 13.5 days in early 2026. The authors propose that a smaller black hole orbiting through the big black hole's gas disc, pushed around by a second massive black hole further out, could account for this stretching. Their model is fitted only to the observed timing, and it qualitatively reproduces the up-and-down pattern in brightness.
- **Why it matters**: If correct, the idea would suggest that the timing of these X-ray bursts can reveal hidden companion black holes, which are otherwise hard to detect. The text itself does not establish this, and the model is constrained only by timing, so it is a hypothesis to be tested against other observations.
- **Background needed**: - Supermassive black hole (SMBH): a black hole millions to billions of times the Sun's mass, sitting in the centre of a galaxy.
- Accretion disc: a flattened rotating disc of gas spiralling into a black hole, which glows in X-rays.
- Quasi-periodic eruptions (QPEs): X-ray flares that repeat at roughly regular but not exact intervals from galactic nuclei; their cause is still uncertain.
- Recurrence interval: the time between successive flares.
- Hierarchical triple: three gravitationally bound bodies arranged as a close pair plus a more distant third body.
- Disc crossing: the satellite black hole passing through the disc, which is proposed to trigger each flare.
- Orbital energy exchange: gravitational interaction that transfers energy between an inner and outer orbit, changing their periods. · level: research-level

<details><summary>Original abstract</summary>

Quasi-periodic eruptions (QPEs) are recurrent soft X-ray flares from galactic nuclei whose physical origin remains uncertain. Ansky (ZTF19acnskyy) exhibits a remarkable long-term evolution: its recurrence intervals increased from $\sim$ 5 days in 2024 to $\sim$ 10 days in 2025 and $\sim$ 13.5 days in early 2026, while its peak X-ray luminosity evolved non-monotonically. Here we propose a hierarchical triple system comprising a central supermassive black hole (SMBH), a satellite black hole (sBH) crossing its accretion disc, and an outer SMBH companion. The companion perturbs both the sBH's orbit and the disc orientation, progressively changing their relative geometry. This evolution can reduce the number of effective disc crossings from two to one per orbit, producing distinct recurrence-interval regimes. Subsequent orbital energy exchange with the outer companion further increases the satellite's radial period. Constrained solely by the observed timing, our model qualitatively reproduces the non-monotonic luminosity evolution. Our results provide a dynamical explanation for Ansky's long-term evolution and suggest that QPE timing may offer a new probe of otherwise scarce and elusive SMBH companions in galactic nuclei.

</details>

### [The Magpie project: simulating the faintest satellite galaxies around the Milky Way with hydrodynamical and semi-analytical methods](https://arxiv.org/abs/2612.06626)
*Shi Shao (IMU, NAOC), Carlos S. Frenk (Durham) et al.* · `astro-ph.GA` · arXiv:2612.06626v1 · relevance 0.18

- **In one sentence**: The MAGPIE project pairs high-resolution hydrodynamical zoom-in simulations of Milky Way analogues with the GALFORM semi-analytic model, including orphan galaxies whose subhaloes were disrupted, to study the stellar mass function and spatial distribution of faint satellites.
- **In plain words**: This paper looks at the small, faint galaxies that orbit our Milky Way, using computer simulations of galaxies that resemble ours. The authors ran detailed simulations and also a faster statistical model, and they tracked "orphan" galaxies that lost their surrounding dark matter halo. They report that the simulated counts of faint satellites match the Milky Way data reasonably well for the brighter end, and that adding orphans extends the predictions to much fainter galaxies.
- **Why it matters**: Faint satellite galaxies are a key test of how galaxies and dark matter form, and the simulations here are checked against observed Milky Way counts and distributions. The text suggests that combining the two methods can compensate for limits of simulation resolution, but it does not show how strongly this changes conclusions about dark matter itself.
- **Background needed**: - Galaxies form inside clumps of invisible dark matter called haloes; smaller galaxies orbit larger ones as "satellites".
- A "subhalo" is a dark matter clump orbiting inside a larger halo; when it is stripped by tides it is "disrupted".
- A "zoom-in" simulation re-runs a chosen region of a larger cosmic simulation at much higher detail.
- Hydrodynamical simulations model gas, stars and their physics directly; semi-analytic models use simpler recipes applied to dark matter haloes, so they run much faster.
- A stellar mass function counts galaxies by how many stars they contain.
- Orphan galaxies are satellites whose dark matter subhalo can no longer be tracked, so their orbits must be followed by the model. · level: research-level

<details><summary>Original abstract</summary>

We introduce the MilkyWay-Alike Galaxies' Population Inventory and Environment (MAGPIE) project, a suite of high-resolution hydrodynamical zoom-in simulations of Milky Way analogues. We investigate the properties and dynamics of their satellite galaxies, combining the simulations with a semi-analytic galaxy formation model (GALFORM) applied to their dark matter haloes. We focus on the stellar mass function and spatial distribution of satellites. Using GALFORM we trace the orbital evolution of orphan galaxies (galaxies that have lost their subhaloes for physical or numerical reasons) after their subhaloes have been disrupted. In the hydrodynamical simulations the number of satellites converges well with resolution and, in the converged range, $M_\star > 10^5 {~\rm M_\odot}$, it agrees remarkably well with the GALFORM stellar mass function and with the Milky Way data. The inclusion of orphans extends the mass function down to $M_\star > 100 {~\rm M_\odot}$. The predicted total number of satellites agrees with that inferred for the Milky Way and the shape of the predicted stellar mass function is similar to that of the Milky Way. The radial distribution of satellites reflects the accretion history of the host halo, but the satellites end up being more concentrated towards the centre than the overall mass distribution as a result of dynamical processes and tidal interactions. The fraction of orphan satellites increases towards the centre where orphans become dominant. The radial distribution (including orphans) agrees remarkably well with the inferred distribution for the Milky Way. This work highlights the utility of using a semi-analytic model to mitigate the limitations of even the highest-resolution hydrodynamical simulations for studies of faint satellite galaxies.

</details>

## Exoplanets and planetary science

### [Planet formation in compact disks around low-mass M dwarfs: super-Earths abundance and giant planets scarcity](https://arxiv.org/abs/2612.07419)
*Mariana Sanchez, Nienke van der Marel, Michiel Lambrechts et al.* · `astro-ph.EP` · arXiv:2612.07419v1 · relevance 0.17

- **In one sentence**: N-body simulations of planet formation around a 0.1 solar-mass star in compact dust disks (radii under 40 au) with low turbulence (alpha = 10^-4), varying pebble reservoir, gas disk mass, and embryo distributions, compared against observed close-in and giant planet occurrence rates.
- **In plain words**: Very small stars called M dwarfs are known to have many rocky super-Earths but few giant planets. This paper asks whether the small, calm disks of gas and dust these stars form from can explain that pattern. The authors ran computer simulations of planets growing in such disks under different amounts of pebbles and gas and report that a set of conditions broadly matches the observed population.
- **Why it matters**: The result offers one possible explanation for why M dwarfs host abundant super-Earths and few giant planets, a pattern that planet formation models have had trouble reproducing. The text notes that simulated rates match observations for close-in planets and giants, but that planets below 3 Earth masses are overproduced, so the explanation is only partial.
- **Background needed**: - Exoplanets: planets orbiting stars other than the Sun.
- M dwarf: a small, cool, dim star, about a tenth of the Sun's mass here.
- Protoplanetary disk: the rotating disk of gas and dust around a young star, where planets form.
- Pebbles: centimeter-to-meter-sized dust clumps that drift inward and feed growing planets.
- Embryo: a planetary seed that grows by collisions and accretion.
- Migration: planets drifting inward through the disk after forming (Type I and II refer to small and large planets).
- Turbulence (alpha): how strongly the disk gas is stirred; lower values mean a calmer disk.
- Au (astronomical unit): the Earth-Sun distance. Earth masses (M_earth) and Jupiter masses (M_Jup) measure planet mass.
- N-body simulation: a computer model tracking many gravitating bodies over time.
- Occurrence rate: how often a planet of a given type is found around stars. · level: research-level

<details><summary>Original abstract</summary>

Understanding the diverse exoplanet demographics around very low-mass stars requires considering compact disks, as key planet formation processes depend sensitively on disk properties. We investigate planet formation around a 0.1 M$_\odot$ star in compact dust disks (radii $<40$ au), assuming low gas disk turbulence ($\alpha_{\rm t}=10^{-4}$). We vary the pebble reservoir ($10-30$ M$_\oplus$), gas disk mass ($1$-$10\%$ of the stellar mass), and initial embryo distributions extending from 0.1 au to outer edges of $2$-$10$ au. We use N-body simulations with planet-disk interactions, Type I and II migration, and planetary growth through pebble and gas accretion to study planetary masses, orbital architectures, and occurrence rates. We find that disks with pebble reservoirs below 30 M$_\oplus$ and gas masses above 5 M$_{\rm Jup}$ reproduce key features of the observed close-in planet population, including frequent formation of Earth- and super-Earth-mass planets ($1$-$3$ M$_\oplus$) and less frequent formation of massive planets up to 66 M$_\oplus$ within 0.2 au. Higher pebble masses overproduce intermediate-mass planets, whereas lower gas disk masses yield overly ordered systems. Simulated occurrence rates broadly match observations for close-in planets within 0.2 au and giant planets ($M_{\rm p}>100$ M$_\oplus$) out to 5 au, although planets below 3 M$_\oplus$ are overproduced. Our results suggest that the abundance of super-Earths and scarcity of giant planets around low-mass M dwarfs may result from planet formation in low-viscosity gas and compact dust disks.

</details>

### [Ionization Signature of Circumstellar Material around the Class I Protostar Elias 29 Probed by XRISM/Resolve Fe K$\alpha$ Spectroscopy](https://arxiv.org/abs/2612.07190)
*Shun Inoue, Teruaki Enoto, Yoko Oya et al.* · `astro-ph.SR` · arXiv:2612.07190v1 · relevance 0.14

- **In one sentence**: A 106 ks XRISM/Resolve high-resolution X-ray spectrum of the Class I protostar Elias 29 detects fluorescent Fe Kα emission, which is compared against Cloudy photoionization models of its disk and envelope, finding that X-rays and cosmic rays alone do not explain the low-ionized Fe ions seen.
- **In plain words**: Young stars still wrapped in gas and dust give off X-rays that may change the chemistry of the material around them, which matters for how planets form. This paper uses a very precise X-ray instrument on the XRISM satellite to look at one such young star, Elias 29, and finds a faint iron glow that hints at iron atoms that have lost several electrons. Simple models of X-rays and cosmic rays cannot fully account for that glow, so the authors suggest scattering of X-rays or high-energy particles from the star, or possibly gas jet motion, may be involved.</plain>
<parameter name="why">It offers a rare direct observational check on models of how stellar X-rays ionize planet-forming disks, an area where simulations have advanced faster than measurements. The text does not show how broadly the discrepancy applies beyond this one object and model, so its wider significance remains uncertain.
- **Background needed**: - Protostar: a very young star still forming and embedded in gas and dust.
- Class I protostar: an evolutionary stage with a thick envelope surrounding a disk.
- Protoplanetary disk: the rotating disk of gas and dust from which planets form.
- Ionization: knocking electrons off atoms, which makes gas chemically reactive.
- Fe Kα line: X-ray glow at about 6.4 keV from iron atoms that have been struck by X-rays and relaxed.
- Redshift: a shift to lower energy, here about 6 eV, which could indicate gas moving away from us.
- Equivalent width: a measure of how strong a spectral line is relative to the background.
- Cloudy: a widely used code that models how gas responds to radiation.
- XRISM/Resolve: a Japan-led X-ray satellite with a high-energy-resolution spectrometer.
- Cosmic-ray and stellar energetic particle ionization: other ways gas gets ionized, besides X-rays. · level: research-level

<details><summary>Original abstract</summary>

X-ray activity of protostars and T tauri stars is suggested to induce chemical reactions in the protoplanetary disk and envelope, and thus affects planet formation. While simulation-based studies have advanced in this field, direct observational constraints remain limited. The fluorescent Fe K$\alpha$ emission at 6.4 keV produced when the disk and envelope are irradiated by X-rays from the central protostar provides a direct probe of the X-ray ionization processes in these circumstellar materials. Here, we present the results of the 106 ks high-energy-resolution X-ray spectroscopic observation of the Class I protostar Elias 29 in the $\rho$ Ophiuchi L1688 star-forming region with XRISM/Resolve. The Fe K$\alpha$ emission from Elias 29 can be modeled with an unshifted neutral component and a possible redshifted component ($-6^{+2}_{-2}$ eV), with respective equivalent widths of $32^{+29}_{-23}$ and $26^{+26}_{-19}$ eV (90% confidence intervals). This could reflect fluorescence from multiple low-ionized Fe charge states, including $q=7$--$8$. We calculated the photoionization equilibrium in the protoplanetary disk and envelope with the one-dimensional radiative-transfer code Cloudy. Within the adopted disk/envelope model, X-ray photoionization and galactic cosmic-ray ionization alone cannot account for the presence of these low-ionized Fe ions. This discrepancy may partly arise from the neglect of X-ray scattering in the disk, while additional ionization by stellar energetic particles remains another possibility. Alternatively, jet motion cannot be ruled out as the origin of the redshift.

</details>

## High-energy astrophysics

### [Spin-spin effects on continuous gravitational waves from a triaxial neutron star in a compact binary](https://arxiv.org/abs/2612.06776)
*Fan-Yun He, Wen-Fan Feng, Tan Liu et al.* · `astro-ph.HE` · arXiv:2612.06776v1 · relevance 0.20

- **In one sentence**: The paper extends a spin-orbit-modulated waveform model for continuous gravitational waves from a triaxial neutron star in a compact binary to include spin-spin coupling and gravitational-wave-driven spin-down, and finds spin-spin effects are significant for a black hole-neutron star binary but small for a double neutron star binary with a slowly spinning companion.
- **In plain words**: The paper studies the faint, steady gravitational-wave signal that a lopsided, spinning neutron star in a tight pair with a companion might emit. It adds to the model the effect of the two spinning objects tugging on each other's spin orientation, along with the slow loss of spin from the star radiating gravitational waves. The authors compare predicted signals with and without this effect to see how much it changes them.
- **Why it matters**: Detectors searching for continuous gravitational waves need accurate signal templates, and this suggests that ignoring spin-spin coupling could matter for black hole-neutron star systems but probably not for double neutron star systems with a slowly spinning companion. The text does not say how this bears on actual detector searches, so that link is unclear from this text alone.
- **Background needed**: - Gravitational waves: ripples in spacetime produced by accelerating masses.
- Continuous gravitational waves: long-lasting, nearly steady signals, as opposed to brief bursts from mergers.
- Neutron star: an extremely dense stellar remnant; "triaxial" means it is slightly lopsided, not perfectly symmetric.
- Compact binary: two dense objects (neutron stars or black holes) orbiting closely.
- Spin-orbit and spin-spin coupling: gravitational interactions that make spin axes precess (wobble) as the objects orbit and as they spin.
- Spin-down: a gradual slowing of rotation, here partly caused by the star emitting gravitational waves.
- Waveform mismatch: a standard 0 to 1 measure of how different two predicted signals are; 0 means identical.
- Radian: a unit of angle (about 57 degrees for 1 rad); the reported phase drift is about one radian over 10^7 seconds (about four months). · level: research-level

<details><summary>Original abstract</summary>

We investigate how spin-spin interactions modulate continuous gravitational waves emitted by a precessing, triaxial neutron star in a compact binary. We extend the previous spin-orbit-modulated waveform model to include spin-spin coupling and spin-down due to the star's gravitational radiation. By comparing waveform models with and without spin-spin coupling, we find that, for a stellar-mass black hole-neutron star binary with an orbital period of 2 min, the spin-precession phase difference reaches $\sim 1$ rad in $10^7$ s, with a corresponding waveform mismatch of 0.28. Over the same interval, a double neutron star binary with a slowly spinning companion gives a mismatch of order $10^{-5}$. Therefore, spin-spin coupling appreciably modulates the continuous gravitational waves in the black hole-neutron star system, while its effect remains small in the double neutron star system with a slowly spinning companion.

</details>

### [Gravitational waves and pulsar timing can tell a rotating black-hole mimicker from a Kerr black hole](https://arxiv.org/abs/2612.07751)
*Ulf Danielsson, Suvendu Giri* · `gr-qc` · arXiv:2612.07751v1 · relevance 0.18

- **In one sentence**: The paper proposes that a horizonless "black shell" mimicker, whose shape is fixed by thermal equilibrium rather than a free parameter, could be distinguished from a Kerr black hole by future gravitational-wave detectors (Cosmic Explorer, LIGO) or by a pulsar orbiting Sagittarius A*.
- **In plain words**: Gravitational-wave detectors recently measured how round or squashed a black hole is, and found it matches the simple Kerr prediction to about ten per cent. This paper asks whether a rival object, a "black shell" that has no true horizon but looks like a black hole in X-ray data, could be told apart from a real Kerr black hole. The authors say it would be about 4 per cent more oblate (flattened) than Kerr at the spin of the GW241011 source, and that a single event in a future detector, a few tens of events at planned LIGO sensitivity, or a pulsar around Sagittarius A* could separate the two.
- **Why it matters**: It turns the first real measurement of a black hole's shape into a test of whether black holes are what general relativity says they are, using a specific string-theory-motivated alternative. The text gives projections for future detectors but does not show how robust these are, so the practical significance remains to be seen.
- **Background needed**: - Kerr black hole: the standard rotating black hole of general relativity, fully described by mass and spin.
- Spin-induced quadrupole moment: a number describing how flattened a spinning object is; for Kerr it is fixed by mass and spin.
- Oblate: flattened at the poles, bulging at the equator, like a spinning planet.
- Horizon: the boundary of a black hole past which light cannot escape; a "mimicker" lacks one but may look similar from outside.
- GW241011: a gravitational-wave event (ripples in spacetime from merging objects) whose analysis constrained the black hole's shape.
- Anti-de Sitter (AdS) space: a curved spacetime with negative energy density, used in string-theory models.
- Pulsar: a rapidly spinning neutron star that emits regular radio pulses, useful as a precise clock.
- Sagittarius A*: the supermassive black hole at the centre of our galaxy. · level: research-level

<details><summary>Original abstract</summary>

GW241011 gave the first informative measurement of the shape of a black hole, finding its spin-induced quadrupole moment within about ten per cent of Kerr's. For a black hole the horizon fixes this shape through the mass and spin. A horizonless mimicker can have a different shape but is testable only if its physics fixes that shape. This is so for the black shell, motivated by string theory, in which a thin shell of matter surrounds a bubble of anti-de Sitter space and thermal equilibrium fixes the shape with no free parameter. It looks like a Kerr black hole in X-ray observations but is $4\%$ more oblate than Kerr at the spin of GW241011's primary, consistent with the measurement. A single such event in Cosmic Explorer, a few tens at planned LIGO sensitivities or, if one is found, a pulsar orbiting Sagittarius~A* could tell the two apart.

</details>

## Stars and the Sun

### [Runaway and High Velocity Stars from Black Hole-Binary Star Scattering](https://arxiv.org/abs/2612.07045)
*Philip Lu* · `astro-ph.GA` · arXiv:2612.07045v1 · relevance 0.10

- **In one sentence**: Simulations of black holes scattering field binary stars in the Milky Way's bulge and disk, estimating how many runaway stars this channel could produce and what features would identify them.
- **In plain words**: Some stars are moving fast enough to escape the Milky Way's gravity, or close to it, and astronomers usually blame a few known causes for them. This paper asks whether the Galaxy's many stellar-mass black holes could also fling stars away, by gravitationally bumping into pairs of stars. The authors ran 10 million simulated encounters between black holes and binary star pairs, and combined them with an earlier set of black hole and single-star encounters.
- **Why it matters**: The text estimates this channel makes runaway stars at a rate of about 6×10^-9 per year, which is much lower than other channels, but it could still account for a few tens of such stars over the Galaxy's history. It also names observable markers (sub-solar-mass stars just above the local escape speed, with orbits that trace back to neither the Galactic center nor a supernova remnant) that could help test the idea if such stars are found.</why>
<parameter name="background">- Runaway star: a star moving faster than the local escape velocity, the speed needed to leave the Galaxy's gravitational pull there.
- Hypervelocity star: an even faster star, often thought to be ejected by a massive black hole at the Galactic center (the Hills mechanism).
- Binary star: two stars orbiting each other; when a third body passes close, one star can be slung out at high speed.
- Stellar-mass black hole: the remnant of a massive star, several times the Sun's mass, and estimated at about 2×10^8 in the Milky Way.
- Simulation rate: the study's numbers come from modeled encounters with randomly drawn starting conditions, so the rate is a model estimate, not an observation.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Hypervelocity stars and runaway stars exceeding the escape velocity threshold have been identified in large astrometric and spectroscopic surveys, and are usually attributed to the Hills mechanism and supernovae. The Milky Way's $\sim 2\times 10^8$ stellar mass black holes provide an additional production channel by scattering and ejecting field binary stars. Here, we explore this possibility by performing 10 million simulations of black hole-binary star encounters with stochastically drawn intrinsic and kinematic parameters in both the bulge and disk regions. Combined with our companion simulation of black hole-single star scattering, the rate of possible runaway stars produced by this mechanism in the local escape velocity range is $\sim6\times10^{-9} \textrm{ yr}^{-1}$. Although this production rate is significantly lower than other channels, black hole scattering could have produced a few tens of runaway stars over the history of the Milky Way. Distinguishing features of this mechanism would be sub-solar mass runaway stars just above the local escape velocity, with orbits tracing back to neither the Galactic center nor to a supernova remnant.

</details>

### [Revisiting the nature of two giants with undepleted lithium abundances in the open cluster Trumpler 20](https://arxiv.org/abs/2612.07296)
*R. Smiljanic, S. \"Ozdemir, J. E. Mart\'{\i}nez Fern\'andez et al.* · `astro-ph.SR` · arXiv:2612.07296v1 · relevance 0.08

- **In one sentence**: A differential abundance study of two lithium-rich giant stars in the open cluster Trumpler 20, testing whether their extra lithium comes from internal mixing, magnetic activity, or infrared-excess (possible planetary accretion) signatures.
- **In plain words**: Stars like the Sun use up much of their lithium over time, but most giant stars in the cluster Trumpler 20 are lithium-poor, while two unusual giants keep a relatively high amount. The authors compared these two stars with lithium-poor cluster giants at a similar stage of life, measuring carbon, nitrogen and carbon isotopes, starlight signs of magnetic activity, and infrared glow. They found the lithium-rich stars show no clear sign of extra internal mixing, and suggest the lithium-poor stars may have lost lithium through a mixing process possibly linked to accreting planetary material.
- **Why it matters**: It tests how stars mix material inside themselves and lose lithium, a process that stellar evolution models still struggle to reproduce. The possible link to accreted planetary material is tentative and the text does not establish it.
- **Background needed**: - Lithium (Li) is a fragile element that is destroyed when material is mixed deep inside a star; its surface amount is a clue to mixing history.
- Giant stars are older stars that have swollen after exhausting core hydrogen; the red clump is a cluster of helium-burning giants, and the luminosity bump and first ascent of the red giant branch (RGB) are earlier phases.
- The first dredge-up is a mixing episode in which convection brings processed material to the surface, changing carbon/nitrogen and carbon-12/carbon-13 ratios.
- Open clusters are groups of stars born together, so they share age and composition, which allows direct comparison.
- Differential analysis compares target stars against similar reference stars to cancel out shared errors.
- Ca H&K line emission and infrared excess in spectral energy distributions are indicators of magnetic activity and circumstellar dust, respectively. · level: research-level

<details><summary>Original abstract</summary>

[abridged] A previous study of Li in 38 giants of Trumpler 20 found that most are Li-depleted with A(Li) <= 0.77 dex. Two giants stood out with A(Li) ~ 1.20-1.30 dex: one in the luminosity bump and one close to the red clump (RC). Our aim is to clarify the nature of these stars and understand why only 2 of 38 stars with a similar mass, composition, and evolutionary stage show a relatively high photospheric Li abundance. We performed a differential analysis of the giants with high Li against cluster stars of a similar evolutionary stage with depleted Li. We determined the abundances of C and N and the 12C/13C ratio to study their internal mixing history. We searched for signs of magnetic activity in the Ca H&K lines and of infrared excess in their spectral energy distributions. The giants with high Li show no signs of extra mixing. They have higher 12C/13C ratios than the Li-poor giants, but with values exceeding model predictions for the first dredge-up. All four stars show similarly weak to moderate chromospheric activity, suggesting that magnetic fields are likely not connected to the mixing differences. The abundance of Li in Li-depleted giants suggests stronger effects of rotation-induced mixing than their C/N and 12C/13C ratios. Since only Li-depleted stars have a clear infrared excess, their Li depletion may result from thermohaline mixing triggered by the accretion of planetary material. The C/N ratios of the giants near the RC suggest that they have not completed the 1st dredge-up and are still on the 1st ascent of the RGB. We suggest that the apparent dual clump in Tr20 is due to a mixture of 1st-ascent giants and some true RC giants. The high 12C/13C ratios in the stars with high Li require further dedicated modelling to be understood. An extension of our analysis to all giants in the cluster would make it a key benchmark for testing stellar evolution models.

</details>

## Chemical physics

### [Gradient expansion of the kinetic energy functional on the torus](https://arxiv.org/abs/2612.07447)
*Mih\'aly A. Csirik* · `math-ph` · arXiv:2612.07447v1 · relevance 0.18

- **In one sentence**: The paper proves, with an explicit error bound, the fourth-order gradient expansion of the kinetic energy functional for noninteracting fermions in the mixed-state setting, for slowly varying periodic perturbations of a constant density on the torus, with the perturbation in a Sobolev class.
- **In plain words**: Density functional theory is a method for estimating the energy of electrons from how their density is spread out in space. One piece of that energy, the kinetic energy, is known only approximately, through a series of correction terms that get added as the density varies more gently or more sharply. This paper gives a rigorous mathematical proof that the first few correction terms are correct, and bounds how large the leftover error can be, for density patterns that repeat periodically and vary slowly.
- **Why it matters**: The text does not discuss applications, so its direct practical reach is unclear from this excerpt. It matters because the expansion is widely used in density functional theory without a full mathematical justification, and a proof with an error bound could make such approximations more trustworthy in that setting.
- **Background needed**: - Density functional theory (DFT): a framework where the electron density, not the full wavefunction, determines the energy.
- Kinetic energy functional: a formula giving the energy of electron motion in terms of the density alone.
- Noninteracting fermions: idealized electrons that do not repel each other but obey the Pauli exclusion principle.
- Mixed state: a statistical mixture of quantum states, used to describe a system at finite temperature or with many occupied states.
- Gradient expansion: writing a quantity as a sum of terms involving the density and its successive spatial derivatives, ordered by size.
- Thomas-Fermi term, von Weizsäcker term, Hodges gradient term: named correction terms in that series.
- Torus: a space with periodic boundary conditions, like a box whose opposite edges are joined.
- Sobolev class: a class of functions that are smooth enough in an averaged sense to have controlled derivatives. · level: research-level

<details><summary>Original abstract</summary>

The gradient expansion of the mixed-state kinetic energy of noninteracting fermions is well known in density functional theory. Through fourth order it consists of the Thomas-Fermi term, one ninth of the von Weizs\"acker term and the gradient term of Hodges. We prove this expansion rigorously, with an error bound, for slowly varying periodic perturbations of a constant density, where the perturbation is of Sobolev class.

</details>

### [Conducting electrodes in neural classical density functional theory](https://arxiv.org/abs/2612.06648)
*Dominic P. W. Thomas, Anna T. Bui, Connie J. Fairchild et al.* · `physics.chem-ph` · arXiv:2612.06648v1 · relevance 0.16

- **In one sentence**: The paper models conducting electrodes explicitly in classical density functional theory by representing them as a one-component plasma, and trains a neural functional for the inhomogeneous plasma in the strong-coupling regime using local molecular field theory for long-range electrostatics.
- **In plain words**: The paper looks at how the metal surface of an electrode affects the layer of charged particles that forms next to it, a layer that matters for batteries, capacitors and similar devices. Most earlier theory treats the electrode only implicitly, so the authors represent the electrode itself as a simple charged fluid and use a neural network to capture how that fluid behaves near a surface. Applied to a parallel-plate capacitor, the model reproduces the expected classical electrostatic results for the field, the capacitance and the work of charging.
- **Why it matters**: Treating the electrode explicitly may matter because the text notes its microscopic nature is known to affect interfacial structure and capacitance, so this could help future studies of electric double layers and of "blue energy" (power from mixing salt and fresh water). The text does not show these applications yet; it describes the framework as a platform for such studies.
- **Background needed**: - Classical density functional theory (cDFT): a statistical-mechanics method that predicts how particles are arranged near a surface by minimizing a free-energy functional.
- Electric double layer: the thin layer of charge that forms where an electrode meets an electrolyte.
- One-component plasma (OCP): a simplified model of a uniform background of charges that neutralize mobile point charges of one type.
- Strong coupling: a regime where electrostatic interactions dominate over thermal motion, so simple mean-field approximations fail.
- Neural functional: a machine-learned approximation of the free-energy functional used in cDFT.
- Local molecular field theory (LMFT): a method for handling long-range electrostatic forces by splitting them into local pieces.
- Differential capacitance, potential of zero charge, and Galvani potential: standard electrochemical quantities describing how much charge an interface stores and the voltage difference across it. · level: research-level

<details><summary>Original abstract</summary>

Classical density functional theory (cDFT) studies of electrochemical interfaces typically treat electrodes only implicitly, yet the microscopic nature of the electrode is known to affect interfacial structure and capacitance. Here, we model conducting electrodes explicitly within cDFT, representing them by the one-component plasma (OCP). Using local molecular field theory (LMFT) to handle long-ranged electrostatics, we train a neural functional for the inhomogeneous OCP in the strong-coupling regime. Applied to a parallel-plate capacitor, the approach recovers ideal-conductor behavior: the field across the gap and the differential capacitance agree with classical electrostatics, and the reversible work of charging, obtained directly from the grand potential, is consistent with the electrode charge. For electrodes with different bulk charge carrier densities, a Galvani potential difference arises spontaneously from both interfacial dipoles and charge transfer, and we determine the potential of zero charge. LMFT also provides a well-defined separation of the electrochemical potential into "chemical" and "electrostatic" contributions, and we show that constraints on the functional permit modeling of both closed- and open-circuit conditions. The framework we present lays a platform for studying how electrode properties affect electric double layers and blue-energy cycles.

</details>

## Materials science

### [InvDesTool: A Toolkit for Inverse Design of Inorganic Crystals](https://arxiv.org/abs/2612.07421)
*Xin-De Wang, Ze-Feng Gao, Zhong-Yi Lu* · `cond-mat.mtrl-sci` · arXiv:2612.07421v1 · relevance 0.14

- **In one sentence**: InvDesTool is an open-source Python toolkit that runs composition-based crystal structure prediction and de novo generation across several pretrained crystal generators, tracking inputs, budgets, and settings so that results from different models can be compared.
- **In plain words**: Designing a new inorganic crystal means working out how atoms should arrange themselves in a solid, and several AI models can now suggest such arrangements. These models each take different inputs and produce outputs in different formats, which makes it hard to compare them. This paper presents a toolkit that checks a user's inputs, splits a budget of candidate structures, runs the chosen models, and keeps a record linking each result back to the settings that produced it.
- **Why it matters**: The main contribution is a tool for making comparisons between generators fair and reproducible, which matters for anyone choosing or evaluating AI methods for materials discovery. The text reports only a few demonstration cases (titanium oxide and silicon dioxide examples), so it does not show how accurate or useful the generated structures are in general.
- **Background needed**: - Crystal structure: the repeating three-dimensional arrangement of atoms in a solid, described by a unit cell.
- Composition-based prediction: starting from only which elements are present and in what ratio (e.g., Ti2O4) and predicting likely structures.
- De novo generation: producing new structures without a fixed template.
- Generative model / diffusion model: an AI that learns patterns from known crystals and samples new ones; DiffCSP and CrystalFlow are two such models named in the text.
- Polymorphs: the same chemical composition with different structures, e.g., rutile and anatase forms of titanium dioxide.
- Cell volume per atom and pressure: a density-like measure; the SiO2 example shows it shrinking when the target pressure rises from 0 to 50 GPa. · level: intermediate

<details><summary>Original abstract</summary>

Pretrained crystal generators provide several routes to inorganic structure design, but differences in their inputs, dependencies, and output formats complicate studies that use more than one model. We present InvDesTool, an open-source Python toolkit for composition-based crystal structure prediction and de novo generation. It validates user-defined cases, allocates a candidate budget, and dispatches sampling to the configured backend environment. The toolkit links exported structures and unsuccessful attempts to the original inputs and effective sampling settings. In a Ti$_2$O$_4$ study, all three generators recover rutile and DiffCSP also recovers anatase. In de novo generation, DiffCSP and CrystalFlow each export 32 structures from a shared dataset with three specified cell sizes. A pressure-conditioned SiO$_2$ example yields smaller cell volumes per atom at a target pressure of 50~GPa than at 0~GPa.

</details>

### [Structural Control of Altermagnetic Wave Symmetry in Two-Dimensional Perovskites](https://arxiv.org/abs/2612.07963)
*Ke Ji, Yu Xie, Xiaofan Shen et al.* · `cond-mat.mtrl-sci` · arXiv:2612.07963v1 · relevance 0.12

- **In one sentence**: Ab initio study proposing that octahedral rotation and rotation-tilt coupling in monolayer perovskites set the symmetry (g-wave or d-wave) of altermagnetic spin splitting, with biaxial strain switching Ca2MnO4 between states.
- **In plain words**: This paper looks at a special class of magnetic materials called altermagnets, whose electron spins split in different ways depending on direction, even though the material has no net magnetism overall. The authors study ultra-thin layers of perovskite crystals and find that how the internal building blocks of the crystal are twisted determines which kind of spin pattern appears. They report that stretching the layer evenly can flip the calculated pattern between two types, and that more stretching favors other magnetic arrangements.
- **Why it matters**: The work suggests that the crystal's lattice distortions could serve as a handle for designing spin behavior in two-dimensional materials, which may matter for spintronics. The text is limited to computer calculations on candidate compounds, so experimental confirmation and the practical reach of the idea are not shown here.
- **Background needed**: - Magnetism: spins of electrons act like tiny magnets; in most materials, opposing spins cancel out.
- Altermagnet: a class where opposing spins cancel overall, yet electron energy depends on direction of motion, producing a "spin splitting".
- g-wave and d-wave: labels for the symmetry shape of that direction-dependent splitting, similar to how orbitals have named shapes.
- Perovskite: a common crystal structure built from corner-linked oxygen octahedra (cages around metal atoms).
- Octahedral rotation and tilt: twisting of these oxygen cages, which distorts the lattice.
- Monolayer / two-dimensional: a material only one or a few atoms thick.
- Biaxial strain: stretching or squeezing a thin film equally in two directions.
- Ab initio calculation: computer simulation from basic quantum mechanics, without fitted experimental inputs. · level: research-level

<details><summary>Original abstract</summary>

Altermagnetism combines compensated magnetization with momentum-dependent spin splitting. We here establish a symmetry rule for monolayer perovskites - octahedral rotation supports g-wave altermagnetism, while coupling rotation to a tilt can produce d-wave order. \textit{Ab initio} calculations validate this rule in candidate oxide and fluoride compounds and predict strain-driven phase transitions. We show that biaxial strain switches Ca$_2$MnO$_4$ between g- and d-wave states, while larger tensile strain favors stripe antiferromagnetic and ferromagnetic order. For the multilayer stacking and magnetic configurations studied, we derive the conditions under which altermagnetic splitting persists. Together, these results establish lattice-distortion symmetry as a design principle for controlling altermagnetic spin splitting in two-dimensional materials.

</details>

## Soft matter and polymers

### [Observation of a Space-Glass Time Crystal](https://arxiv.org/abs/2612.07639)
*Guoqing Liu, Jimin Bai, Matteo Baggioli et al.* · `cond-mat.soft` · arXiv:2612.07639v1 · relevance 0.09

- **In one sentence**: The paper reports a "space-glass time crystal" in a vibrated quasi-two-dimensional active granular system, a state rigid in both space and time but with exact translational order only in time, reached by tuning the size mix of the grains.
- **In plain words**: Physicists have been building systems whose pattern repeats in both space and time, rather than just in space like a crystal. This paper reports a new variant that is rigid in both space and time but lacks an exact repeating pattern in space, a kind of glassy arrangement. The team made it in a flat layer of macroscopic, self-driven granular particles and showed it can be linked to the fully ordered version by continuously changing how mixed the particle sizes are.
- **Why it matters**: It suggests that rigidity and long-range order, usually assumed to go together, can separate in space and time, which broadens how nonequilibrium phases of matter are classified. The text does not show practical applications, and its wider significance beyond this class of driven granular systems is not established here.
- **Background needed**: - Crystal: a material whose atoms or particles sit in a repeating pattern, giving long-range order in space.
- Time crystal: a system that spontaneously settles into a repeating motion in time, without an external drive setting the period.
- Spacetime crystal: order that repeats in both space and time at once.
- Glass: a solid that is rigid but lacks a regular repeating pattern.
- Active granular system: a collection of grains (here macroscopic particles) that are driven by energy input, so they are not in thermal equilibrium.
- Bidispersity: a mixture of two particle sizes; tuning it changes how the packing arranges itself.
- The text is an abstract-level summary only; methods, measurements and figures are not included, so details of the observations cannot be checked from it. · level: research-level

<details><summary>Original abstract</summary>

Spacetime crystals are exotic states of matter characterized by the simultaneous spontaneous breaking of spatial and temporal translations, and they have recently been realized experimentally in mesoscopic and macroscopic classical many-body systems. Whether rigidity in space and time must be tied to exact spatiotemporal order remains an open question. Here, we report the experimental observation of a space-glass time crystal: a state of matter that is rigid in both space and time, but has exact translational order only in time. We realize it in a macroscopic quasi-two-dimensional active granular system and show that it is connected to a spacetime crystalline phase by continuously tuning the bidispersity of the granular packing. Our results demonstrate that rigidity and long-range order can be decoupled in spacetime, broadening the classification of nonequilibrium spatiotemporal phases of matter in artificial classical many-body systems.

</details>

### [Mapping Cellulose in the Plant Cell Wall by Self-Supervised Denoising of Low-Dose 4D-STEM Data](https://arxiv.org/abs/2612.07499)
*Daniel Khaykelson, Mathias Nero, Tom Willhammar* · `cond-mat.mtrl-sci` · arXiv:2612.07499v1 · relevance 0.05

- **In one sentence**: A self-supervised denoising network with hidden patches is applied to low-dose 4D-STEM scan series of a plant cell wall, combined with multislice simulations, to resolve cellulose microfibril layer boundaries and their overlap from single diffraction patterns.
- **In plain words**: Some materials, including many natural ones, are damaged by the electron beam used to image them, so only one very weak measurement is possible at each spot. This paper uses a computer method that cleans up such noisy images without needing repeat exposures or similar neighboring images. The authors tested it on a plant cell wall and report that they could tell where two layers of differently oriented cellulose fibers meet and overlap, using single measurements.
- **Why it matters**: The approach targets materials that can only tolerate extremely low electron doses, which broadens what fiber-based structures can be mapped at the nanoscale. The text does not report wider applications or how the method compares quantitatively with other denoising approaches, so its reach beyond this case study is uncertain.
- **Background needed**: - Electron microscopy: a beam of electrons images a thin sample; too much beam dose damages delicate materials.
- 4D-STEM: at each scanned spot, a full 2D pattern of scattered electrons is recorded; crystalline regions produce structured patterns that reveal orientation.
- Cellulose microfibrils: crystalline fibers that give plant cell walls and wood their strength; their orientation controls mechanical properties.
- Denoising: removing random noise from data; self-supervised methods learn from the noisy data itself rather than from clean reference images.
- Hidden patches: parts of the image are masked so the network learns to predict them, which helps it separate signal from noise.
- Multislice simulation: a computational model of how electrons scatter through a sample, used here to check the interpretation. · level: research-level

<details><summary>Original abstract</summary>

Composite materials play a crucial role in everyday life, from advanced carbon-fiber materials to naturally grown wood. Many of them are built from crystalline fibers embedded in a continuous matrix, and their properties depend on how the fibers are organized at the nanoscale. Four-dimensional scanning transmission electron microscopy (4D-STEM) is well suited to study this organization, but many such materials are highly beam sensitive, and the dose they tolerate allows at best a single measurement, with signals close to the noise level. To address this problem, we adopted a self-supervised denoising network with hidden patches, which avoids several requirements of other methods: a second exposure, similar neighboring scan positions, or uncorrelated detector counts. We apply it to a scan series of a plant cell wall, combined with multislice simulations, and show that the boundary between two layers of differently oriented cellulose microfibrils, and the region where they overlap, can be resolved from single diffraction patterns. More broadly, the approach opens the door to studying materials that tolerate only extremely low doses at the level of single diffraction patterns.

</details>

## AI for chemistry and materials

### [Electron Density as an Inductive Bias for Molecular Representation Learning](https://arxiv.org/abs/2612.07781)
*Ellis Baker, Shriya Peruri, Timothy Somerset et al.* · `physics.chem-ph` · arXiv:2612.07781v1 · relevance 0.29

- **In one sentence**: ANNEE, a Vision Transformer trained to reconstruct DFT-computed molecular electron densities and predict properties from the resulting embeddings, with a graph-network distillation (GRANNEE) to avoid costly quantum calculations at inference, evaluated on QM9 and transferred to AqSolDB solubility and ADMET tasks.
- **In plain words**: The paper asks whether describing a molecule by its electron cloud (the spread of electric charge around its atoms, computed with quantum-chemistry software) helps a computer model learn molecular properties better than standard molecular descriptions. The authors train a model on small molecules from the QM9 dataset, then test it on solubility in water and other drug-related properties. They report that the electron-density approach predicts solubility better than a common fingerprint method, but a faster student model that skips the quantum calculation does not clearly beat standard fingerprints on drug-related (ADMET) properties.
- **Why it matters**: It tests a specific idea, that electron density is a useful way to encode molecules, which matters for low-data drug discovery where labeled measurements are scarce. The authors themselves say the benefit is limited to some quantum properties and is not yet systematic for ADMET, so the work is best read as an early investigation rather than a settled improvement.
- **Background needed**: - Molecular representation: how a molecule is turned into numbers a model can read (fingerprints, graphs, 3D densities).
- Electron density: a map of how electric charge is spread around a molecule, computable with density functional theory (DFT), a standard quantum-chemistry method.
- Inductive bias: built-in assumptions in a model's design that guide what it learns.
- Vision Transformer: a neural network architecture originally made for images, applied here to density grids.
- Embedding: a compact numerical summary a model produces for an input.
- Distillation: training a smaller or cheaper model to imitate a larger one.
- QM9 and AqSolDB: public benchmark datasets of small molecules and of measured water solubility.
- ADMET: drug properties covering absorption, distribution, metabolism, excretion and toxicity.
- MAE (mean absolute error): average size of prediction errors; lower is better. · level: research-level
- Matched keywords: molecular, drug discovery

<details><summary>Original abstract</summary>

The choice of molecular representation introduces an inductive bias that can influence the ability of machine learning methods to predict molecular properties. Since the ground-state electron density is determined by the nuclei for a given electronic state, its explicit representation does not in principle provide additional information. However, representing this information in terms of the electron density may facilitate learning, particularly in the low-data regimes characteristic of drug discovery. Here we introduce ANNEE (Autoencoding Neural Network for Embedding Electron density), a Vision Transformer trained jointly to reconstruct electron densities calculated by density functional theory and to predict molecular properties from the resulting embeddings. These embeddings exhibit approximate rotational invariance and enable accurate prediction of quantum mechanical properties. Despite being trained exclusively on QM9 molecules, ANNEE transfers to a substantially larger and more diverse chemical space, predicting aqueous solubility on AqSolDB with a mean absolute error of 0.99, outperforming Morgan fingerprints (1.33) and approaching Uni-Mol2 (0.88). To remove the cost of electronic structure calculations at inference, we introduce GRANNEE (Graph-ANNEE), a graph neural network distilled to reproduce ANNEE embeddings directly from molecular graphs. Although distillation improves the prediction of selected quantum mechanical properties from molecular graphs, the resulting embeddings do not yet offer a systematic advantage over Morgan fingerprints or conventional graph representations in the prediction of ADMET properties. Our results indicate that electron density can provide a useful inductive bias for the prediction of quantum mechanical properties, and motivate further investigations into its use for the prediction of molecular properties relevant to drug discovery.

</details>

### [RNAcoder: Tokenizing RNA Structure with Local All-Atom Autoencoders](https://arxiv.org/abs/2612.07777)
*Wissam Karroucha, Vincent Mallet* · `q-bio.BM` · arXiv:2612.07777v1 · relevance 0.26

- **In one sentence**: RNAcoder is an all-atom RNA structure tokenizer that uses strictly local autoencoders to encode single nucleotides, dinucleotides and base pairs (plus chemical modifications) into discrete-style tokens that feed coarse-grained graph representations of whole RNA structures.
- **In plain words**: RNA molecules have 3D shapes that matter for their function, but they are hard to describe compactly for computer models. This paper proposes RNAcoder, a way to turn the detailed atomic shape of RNA into a small set of "word-like" tokens, covering single building blocks, pairs of neighboring building blocks, and base pairs, while also accounting for chemical modifications. The text reports that these tokens improved predictions of where small molecules bind RNA, where RNA meets proteins, and what chemical class a ligand belongs to.
- **Why it matters**: Protein structure tokenization has been useful for tasks like search and design, and this paper tries to bring the same idea to RNA, where training data is scarce. The reported gains are on several prediction tasks and an mRNA stability example, but the text is a summary only, so the size and robustness of these gains cannot be judged from it.
- **Background needed**: - RNA: a chain-like molecule made of four bases (building blocks), often folding into 3D shapes.
- Base pair: two bases that bond together; Leontis-Westhof families classify the geometry of these pairs.
- Dinucleotide: two neighboring bases treated as one unit.
- Tokenization: converting complex structures into a small vocabulary of units, as with words in language models.
- Autoencoder: a neural network that compresses an input into a compact code and reconstructs it.
- Coarse-grained graph: a simplified map where each building block is one node, instead of every atom.
- Chemical modification: small chemical changes to RNA bases that alter behavior.
- mRNA stability: how long a messenger RNA survives in a cell before breaking down. · level: research-level
- Matched keywords: molecule, protein

<details><summary>Original abstract</summary>

Tokenizing protein structures, by reconciling atomic resolution and the efficiency of coarse-grained modeling, has led to notable successes in homology search, protein design and property prediction. Extending tokenization to RNA holds great potential to capture its structural richness despite data scarcity. Yet, existing approaches overlook two key features of RNA: the centrality of base pairs and dinucleotides as building blocks, and the prevalence of chemical modifications. We introduce RNAcoder, a modification-aware, all-atom RNA structure tokenizer. Unlike previous approaches, RNAcoder tokenizes dinucleotides and base pairs alongside single nucleotides, each through a strictly local autoencoder. Its learned tokens align with known Leontis-Westhof base-pair families{, which are never used as supervision, and compose chemical modifications additively, although trained only on flat residue labels}. Integrated into coarse-grained graphs to represent whole RNA structures, RNAcoder tokens improve performance on small-molecule binding site prediction, RNA-protein interface prediction, and ligand chemical class prediction. This tokenized representation can transfer to predicted structures, which we illustrate with an experiment on mRNA stability prediction.

</details>

## Biochemistry

Nothing notable this time.

## Pharmacology and drug discovery

### [MolModa 2026: Client-side structure-based drug design in a web browser, from compound discovery to pose analysis](https://www.biorxiv.org/content/10.64898/2026.12.03.771145v1)
*Duaka, N. N.; Durrant, J. D.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.03.771145 v1 · relevance 0.06

- **In one sentence**: MolModa 2026 extends a browser-based, client-side structure-based drug design tool from molecular docking to a wider early-stage workflow covering compound library building, triage, receptor comparison, and pose analysis, demonstrated on the SARS-CoV-2 main protease.
- **In plain words**: Drug discovery often uses computer programs to test how small molecules might fit into a target protein. Many of the best tools are either paid and hard to install, or run on someone else's server where you must upload your private data and wait in line. This paper describes MolModa 2026, a free web tool that does these calculations inside the user's own web browser, so the data stays on their computer, and it now covers more steps of the early drug search.
- **Why it matters**: The main point is privacy and accessibility: the authors argue that substantial scientific computing can run locally in a browser, with no login or installation. Whether this approach changes how drug discovery is done in practice is not something the text shows; it is a demonstration of feasibility and a single case study.
- **Background needed**: - Molecular docking: computer prediction of how a small molecule binds to a protein's pocket.
- Structure-based drug design: designing drugs using the three-dimensional shape of a target protein.
- Client-side application: software that runs on the user's own device rather than on a remote server.
- Cheminformatics: computer methods for searching and organising chemical structures (for example, similarity or substructure searches).
- Physicochemical descriptors: measurable properties of a molecule such as size or polarity, used to screen candidates.
- Bioassay: a laboratory test measuring a compound's biological activity.
- SARS-CoV-2 main protease: a viral enzyme of the COVID-19 virus, a common drug target.
- The text is a short abstract-level description; details of methods and results are not given. · level: intermediate

<details><summary>Original abstract</summary>

Molecular docking is a central technique in structure-based computer-aided drug design, but its software often forces a tradeoff between data privacy and usability. Locally installed programs keep data private but are often proprietary, costly, or limited to the command line. Server-based tools remove the installation burden but require users to upload proprietary data, wait in queues, and rely on the host to keep the service running. MolModa, our previously published client-side application, avoids this tradeoff by running its calculations in the web browser, on the user's own hardware, so structures and results never leave the local machine. Here we present MolModa 2026, which extends this approach beyond docking to a more complete early-stage drug-discovery workflow. New cheminformatics tools let users assemble compound libraries via similarity, substructure, and superstructure searches, then annotate and triage the results by physicochemical descriptors and recorded bioassay activity. Further additions support protein-receptor comparison, improved visualization, and pose interpretation. A case study targeting the SARS-CoV-2 main protease illustrates the workflow. The same approach could serve other molecular-modelling tasks, demonstrating that substantive scientific computation can be performed locally in a web browser. MolModa 2026 is freely available, without login or installation, at https://molmoda.org.

</details>

## Computational and systems biology

### [scAI Scientist: A Verification-Gated AI Scientist for Autonomous Rare Cell State Discovery in Single-Cell Biology](https://www.biorxiv.org/content/10.64898/2026.12.03.770868v1)
*Ravideshik, V. L.; Kellis, M.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.03.770868 v1 · relevance 0.06

- **In one sentence**: A preprint describing scAI Scientist, an LLM-driven agent that pulls disease single-cell RNA-seq datasets, flags rare disease-enriched cell clusters, and iterates on hypotheses gated by a multi-part verification score, with a model-backend comparison on TF-driver validity.
- **In plain words**: Researchers built an AI system that starts from a plain-language disease question, downloads matching single-cell gene activity data, and looks for small groups of cells that are unusually common in diseased tissue. It then proposes and revises explanations for those cells, only keeping a hypothesis when it passes a scoring check. The authors report 51 findings from 83 rare clusters across 20 disease settings, with the top example a lung cancer cell group linked to the transcription factors FOXJ1 and RFX3.
- **Why it matters**: It is an attempt to make AI-generated research hypotheses depend on actual measured data rather than only on published papers, which may matter for finding cell states that the literature has not described. The text provides no independent validation of the findings, and the reported accuracy figures (for example 0% to 52.9% on TF-driver validity) suggest the outputs still need careful expert checking.
- **Background needed**: - Single-cell RNA-seq: a method that measures which genes are active in each individual cell, so cell types and states can be grouped.
- Cell cluster: a group of cells with similar gene activity; a "rare" cluster is one that makes up a small fraction of cells.
- Transcription factor (TF): a protein that switches other genes on or off; "TF driver" means a TF proposed to cause a cell state.
- Hedgehog and cilia signaling: a cell-to-cell communication pathway and the hair-like structures (cilia) it works through.
- LLM backend: the underlying large language model (here gpt-oss-20b, gpt-4o, claude-opus-4.7) that generates the reasoning.
- "AI scientist" systems: software that automates parts of the research loop; the text contrasts this with literature-only tools such as Kosmos.
- Verification score and falsifiability: a score combining novelty, rarity and specificity, and whether a hypothesis could be tested and shown wrong. · level: research-level

<details><summary>Original abstract</summary>

Existing AI scientist systems reason from scientific literature to generate hypotheses, but lack the ability to ground their findings in primary biological data. We present scAI Scientist, the first data-native AI scientist for single-cell RNA-seq biology. Given a plain English research question, scAI Scientist autonomously retrieves disease-relevant single-cell data, identifies rare disease-enriched cell clusters through statistically rigorous detection, and enters an iterative hypothesis-oracle-verification loop that refines biological hypotheses until convergence. The core contribution is a verification-gated loop: hypotheses cannot advance without passing a multi-component verification score that combines literature novelty, cluster rarity, hypothesis specificity, and falsifiability. Tested across 20 disease contexts spanning oncology, autoimmune, neurodegenerative, fibrotic, and metabolic disease, the system analyzed 83 rare clusters and converged on 51 distinct findings (61.4%). The highest-scoring result overall (score 0.921) identifies a rare FOXJ1-driven motile-cilia-enriched NSCLC subpopulation with validated TF drivers FOXJ1 and RFX3 (both [&le;]5 papers in EGFR-TKI resistance context), which co-activate a Hedgehog-cilia signaling axis; the ciliary structural protein CFAP276 supports this axis mechanistically but is not itself a transcription factor. The axis converges on anti-apoptotic effectors. To test whether hypothesis reliability depends on the underlying LLM rather than the verification-gated architecture itself, we further compared three model backends (gpt-oss-20b, gpt-4o, and claude-opus-4.7) on identical inputs across the original six disease questions: TF-driver validity, checked against a curated human transcription factor reference set, ranged from 0% (gpt-4o) to 52.9% (claude-opus-4.7), with convergence rate showing no consistent relationship to either model scale or TF-driver accuracy. Unlike text-native systems such as Kosmos, which synthesize hypotheses from existing literature, scAI Scientist discovers hypotheses from transcriptomic patterns that have never appeared in any paper, grounding each claim in real gene expression evidence with an attached falsifiable experiment design.

</details>

### [Flow matching-based transcript assignment with EBB&Flow](https://www.biorxiv.org/content/10.64898/2026.12.04.771369v1)
*Tosh, C.; Quinn, J. F.; Data Science TeamLab, et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.04.771369 v1 · relevance 0.05

- **In one sentence**: EBB&Flow applies a self-supervised flow matching model (treating transcript assignment as continuous transport) to assign imaging-based spatial transcriptomics transcripts to their cells of origin, including cells missed by nuclei-based segmentation, and reports benchmarks across 13 datasets, five platforms, and seven tissue types.
- **In plain words**: Modern microscopy methods can detect individual RNA molecules inside tissue, but they first need to know which cell each molecule came from. Standard approaches often miss cells that lack a visible nucleus, merge neighbouring cells together, or put molecules on the wrong side of a cell border. This paper introduces EBB&Flow, a learning-based method that assigns each molecule to a cell, including cells the original outline step did not find, and reports that it reduces spillover from neighbouring cells and agrees better with matched single-cell RNA data.
- **Why it matters**: Cell assignment is an early step that affects cell typing, gene comparisons and spatial analyses, so errors here can bias results downstream. The paper reports that 2D nuclei-based segmentation loses a median of 53% of cells, which suggests the choice of method could matter widely, though the broader impact is not yet established by the text alone.
- **Background needed**: - Spatial transcriptomics: measuring which genes are active at specific locations in a tissue slice.
- Imaging-based platforms: methods that locate individual RNA molecules as spots in microscope images.
- Cell segmentation: drawing outlines around cells in an image, often using stained nuclei as anchors.
- Transcript spillover: RNA molecules wrongly attributed to a cell that actually came from a neighbour.
- Flow matching: a machine learning technique that learns a smooth mapping between distributions; here it moves transcripts toward their likely cells.
- Self-supervised: the model learns from the data's own structure rather than from hand-labelled answers.
- Single-cell RNA-seq: a reference method that measures gene activity in individually isolated cells, used here as a comparison benchmark.
- Z-stack: a series of microscope images at different depths through a tissue sample. · level: research-level

<details><summary>Original abstract</summary>

Imaging-based spatial transcriptomics resolves individual transcripts at subcellular resolution, but nearly every downstream analysis first requires those transcripts to be partitioned into cells. Existing segmentation methods miss cells without detected nuclei, improperly merge adjacent cells, and misassign transcripts across cell boundaries, introducing systematic bias and errors into cell typing, differential expression, and spatial analyses. We introduce EBB&Flow, a self-supervised approach that treats transcript assignment as a continuous transport problem and learns a flow matching model to map transcripts to their correct cell of origin, even if that cell was not captured in the original segmentation. In benchmarks spanning 13 datasets, five commercial platforms, and seven tissue types, EBB&Flow was the only method tested to consistently lower transcript spillover from nearby cells and best increased concordance with matched single-cell RNA-seq data. EBB&Flow distinguishes itself from other methods in that it is able to split undersegmented cells and discover de novo cells missed in the original segmentation. Across datasets, we find that current 2D nuclei segmentation approaches lose a median of 53% of cells, which EBB&Flow subsequently recovers. We show through extensive analyses that these additional cells are biologically plausible, often can be found in the z-stack of the DAPI imaging, and improve the overall structural coherence of tissue regions. Open source code, package, and documentation for EBB&Flow are publicly available at (https://tansey-lab.github.io/ebbflow).

</details>

## Neuroscience

### [Shared behavioral effects conceal distinct neural signatures of MDMA and methylone](https://www.biorxiv.org/content/10.64898/2026.12.05.771433v1)
*Rosado, A. F.; George, A.; Aboharb, F. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.05.771433 v1 · relevance 0.09

- **In one sentence**: In mice, MDMA and its analog methylone produced similar enhancement of fear extinction recall and similar suppression of head-twitch behavior, yet showed distinct brain-wide activation patterns, with hippocampal CA1 and somatostatin neuron differences identified via machine learning.
- **In plain words**: Researchers compared MDMA (the club drug "ecstasy") with methylone, a chemically related compound, to see how each affects the brain and how they might help people with trauma-related conditions. In mice, both drugs helped the animals hold on to a learned fear extinction, and both reduced a serotonin-linked head-twitch behavior. But when the team mapped activity across 315 brain regions, the two drugs left different footprints, especially in the hippocampus, a memory-related area.
- **Why it matters**: Methylone and MDMA are both being studied for PTSD, and the paper suggests they look alike in behavior but differ in brain activity, which could guide the design of next-generation treatments. The text is a summary of an animal study, so any link to human treatment remains a hypothesis; the authors themselves say the findings "may inform" development.
- **Background needed**: - MDMA and methylone are "entactogens," drugs that produce feelings of openness and empathy and act mainly on serotonin signaling.
- Fear extinction is a lab model in which an animal learns that a previously scary cue no longer predicts danger; it is studied as a model for therapy for PTSD.
- Head-twitch response in mice is a common behavioral marker of serotonin 2A receptor activation.
- Immediate-early genes (such as c-Fos) are switched on in recently active neurons, so their expression works as a map of brain activity.
- Somatostatin (SST) neurons are a class of inhibitory brain cells that help regulate circuit activity.
- Machine learning with "explainable AI" identifies which brain regions most strongly separate the drug groups.
- The study is preclinical (mice only), with modest group sizes, so results should be read as early findings. · level: research-level

<details><summary>Original abstract</summary>

BACKGROUND: MDMA and methylone are structural analogs in the entactogen class of drugs. Although both compounds show efficacy in the treatment of posttraumatic stress disorder and in facilitating fear extinction, their pharmacological differences, and the necessity of co-administration with therapy are unknown. METHODS: We compared MDMA and methylone in serotonin-2A behavioral effects (head-twitch responses; n = 24) and fear extinction (n = 32) in male and female mice. In a separate cohort (n=48) we administered drug with or without extinction training followed by whole brain mapping of immediate-early gene and somatostatin neuron expression mapping across 315 brain regions. A machine learning platform and multivariate statistical model are used to define multiscale activation patterns that are shared by and distinguish the compounds. RESULTS: Entactogens enhanced fear extinction recall similarly, while suppressing serotonin-2A related head-twitch behavior. Brain regional activation patterns strongly distinguished MDMA, methylone, and vehicle; extinction affected the drug effect for MDMA but not methylone. While thalamic activation characterized the effect of both compounds, significant differences were observed in hippocampal, septal, and thalamic regions. Machine learning (explainable AI) approaches identified hippocampal CA1, a core region in contextual memory, as a significant discrepancy between MDMA (increased) and methylone (decreased). Somatostatin interneuron activation across cortex was suppressed by both drugs, but hippocampal somatostatin neuron suppression was stronger with MDMA then methylone. CONCLUSIONS: Structurally related entactogens MDMA and methylone share effects on learned fear suppression but have distinct brain activity patterns and effects on SST neuron populations. Machine-learning enhanced brain-wide cellular mapping revealed a hippocampal CA1 locus of distinction between these two drugs, which may inform the development of next-generation therapeutics for posttraumatic stress disorder.

</details>

### [Dynamic vision as a low-activity combination of static image responses](https://www.biorxiv.org/content/10.64898/2026.12.04.770444v1)
*Causin, T.; Livingstone, M.; Wurm, M. F. N.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.04.770444 v1 · relevance 0.07

- **In one sentence**: In macaque face-selective inferotemporal cortex, static images evoke larger responses than movies that end on the same frame, yet tuning and population geometry are stable across conditions, and movie responses follow the same low-to-high-level hierarchy as images, which the authors interpret as dynamic vision being a low-activity combination of static image responses.
- **In plain words**: Most of what scientists know about how the brain's high-level visual areas recognise objects and faces comes from still pictures shown briefly on a blank screen. This study asked whether the same brain cells respond to moving scenes in a similar way. Three monkeys watched 100 pairs of still images and short movies that ended on the same frame, and researchers recorded activity from face-sensitive regions of the temporal lobe.
- **Why it matters**: It suggests that a large part of how the brain handles moving scenes may be explained by simpler responses to still images, without needing extra prediction signals from higher areas. Whether this holds beyond face-selective regions and this particular setup is not established by the text, so it should be read as a proposed model rather than a settled result.
- **Background needed**: - Inferotemporal cortex: a late stage of the primate visual system involved in recognising objects and faces.
- Multiunit activity: a recording that picks up the combined firing of several nearby nerve cells.
- Tuning preference: which kinds of images make a group of cells fire most.
- Population geometry: the overall pattern of how a group of cells responds across many images.
- Hierarchical order: the idea that early visual areas handle simple features like edges and later areas handle complex features like faces.
- Top-down prediction: the idea that higher brain areas send expectations down to lower ones, which the authors argue may not be needed here. · level: research-level

<details><summary>Original abstract</summary>

Visual perception happens in a dynamic world, yet much of our knowledge about the ventral visual system is based on static images flashed out of a blank screen. To directly compare static and dynamic visual processing, we presented three macaques with 100 image-movie pairs while recording multiunit activity from face-selective patches in inferotemporal cortex. Each image was displayed either in isolation or as the final frame of a movie, matching visual input and duration across conditions. Images evoked much larger responses than movies and spanned a longer trajectory at the onset, yet tuning preference and population geometry remained remarkably stable. Moreover, movie responses showed the same bottom-up hierarchical order seen for images, with low-level features progressively evolving into high-level features over time. Together, these findings challenge the necessity of predictive top-down mechanisms to explain dynamic visual processing. Instead, we propose a minimal model: dynamic vision can be largely understood as a low-activity combination of static image responses.

</details>

## Genetics and genomics

### [Joint single-cell profiling of DNA methylation, chromatin accessibility, and 3D genome architecture reveals pervasive and context-dependent epigenetic concordance across long-range contacts](https://www.biorxiv.org/content/10.64898/2026.12.05.770534v1)
*Fu, H.; Ma, J. Y.; Youngblood, M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.05.770534 v1 · relevance 0.14

- **In one sentence**: The paper introduces scNOMe-HiC, a single-nucleus method that jointly measures DNA methylation, chromatin accessibility and 3D genome contacts, and uses it to test whether physically contacting DNA regions share epigenetic states within the same cell.
- **In plain words**: DNA in a cell's nucleus is folded so that distant stretches touch each other, and each stretch carries chemical and structural marks that control how active it is. This study asks whether two regions that touch in the same cell tend to carry matching marks. The authors developed a method that reads folding and two kinds of marks from the same single nucleus, and applied it to cell lines, mouse brain tissue and tumour samples.
- **Why it matters**: Knowing whether folding and epigenetic marks are coordinated within individual cells helps explain how gene control works in real tissue rather than in averaged bulk samples. The text reports that the joint approach better recovered copy-number-defined tumour populations than either measurement alone, but the broader biological implications are not established in the text.
- **Background needed**: - Epigenetics: chemical or structural marks on DNA and its packaging that influence gene activity without changing the DNA sequence.
- DNA methylation: addition of methyl groups to DNA, often linked to gene silencing.
- Chromatin accessibility: how open or tightly packed DNA is, which indicates whether genes can be read.
- 3D genome (Hi-C): a method that maps which distant DNA segments physically touch in the nucleus.
- Single-cell profiling: measuring molecules in individual cells rather than averaging over many cells.
- Copy-number variation: changes in how many copies of a DNA segment a cell carries, often seen in tumours.
- X inactivation: silencing of one of the two X chromosomes in female cells; "escape genes" stay active on the silenced X.
- Concordance: the degree to which two linked regions show the same mark state. · level: research-level

<details><summary>Original abstract</summary>

Genome folding brings distant loci into proximity, but whether they share epigenetic states within individual cells remains unclear. We introduce scNOMe-HiC, which jointly profiles DNA methylation, chromatin accessibility and the 3D genome in single nuclei, measuring both epigenetic marks at contact ends. The method reproduces bulk profiles and resolves cell populations in cell lines, frozen mouse cortex and primary meningiomas. Joint integration better recovers copy-number-defined meningioma populations than individual modalities. Concordance of both epigenetic marks declines with genomic distance at short ranges, yet contacting loci exhibit excess concordance relative to matched controls from 10 kb to 10 Mb, with stronger effects for accessibility. Accessibility concordance is elevated in nearly all cortical nuclei, while regional patterns vary across cell types and are enriched near promoters. Allele-resolved analyses reveal mosaic X inactivation and active-X-like epigenetic states at escape genes despite inactive-X-like folding. Together, scNOMe-HiC reveals pervasive, context-dependent epigenetic coordination across contacts in single cells.

</details>

### [Single-cell transcriptomics of stem cell-derived human neurons reveals critical developmental timepoints for brain diseases](https://www.biorxiv.org/content/10.64898/2026.12.03.765567v1)
*Assaf, N.; Sundaresh, A.; Lampela, R. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.03.765567 v1 · relevance 0.09

- **In one sentence**: A systematic benchmark of 2D and 3D stem cell-derived cortical and midbrain neurons against fetal brain cells, using a 2.90-million-cell single-cell transcriptomic atlas, with heritability partitioning of 29 brain-related traits across developmental stages.
- **In plain words**: Scientists grow human brain-like nerve cells in dishes from stem cells, and these cells are often used to study genetic risk for brain disorders. This paper compared many such cells, grown in flat and three-dimensional cultures, with real cells from the fetal brain by measuring which genes they switch on in each cell. The authors found the lab-grown cells most resemble first-trimester fetal brain cells, and that genetic risk for brain traits showed up in them at specific stages of development.
- **Why it matters**: Choosing the right lab model matters for studying brain disease genetics, and this work offers a large reference map for judging how well dish-grown cells match the developing brain. The text reports that genetic risk signals appear at particular developmental timepoints, which may help researchers decide when in a culture to look for effects; the broader practical impact is not established from the text alone.
- **Background needed**: - Induced pluripotent stem cells (iPSCs): adult cells reprogrammed to an embryonic-like state, which can then be coaxed into becoming specific cell types such as neurons.
- 2D vs 3D cultures: neurons grown flat on a dish versus in clumps or organoids that form more tissue-like structures.
- Single-cell transcriptomics: measuring which genes are active in each individual cell, used to identify cell types and states.
- Fetal brain / first trimester: early stages of human brain development, used here as the reference for comparison.
- Heritability partitioning: a statistical method that estimates how much of a trait's inherited (genetic) variation is concentrated in particular cell types or genes.
- Post-mitotic neurons: mature neurons that no longer divide. · level: research-level

<details><summary>Original abstract</summary>

Neurons derived from induced pluripotent stem cells (iPSCs) are widely used to study genetic risk factors of brain disorders. However, protocols to differentiate them vary considerably, and it is not known which cell types and developmental stages of these models best capture the genetic risk of a particular trait. We performed a systematic benchmarking of cortical and midbrain neurons cultured in 2D and 3D against primary neurons from the fetal brain by constructing a transcriptomic atlas of 2.90 million uniformly processed single cells. The in vitro-derived cell types recapitulated fetal developmental trajectories and were most similar to the first-trimester fetal brain irrespective of 2D or 3D origin. No significant difference in transcriptomic fidelity was detected among age-matched cultures. Heritability partitioning of 29 common brain-related traits across the cell types in the atlas revealed comparable enrichment of genetic risk in neuronal cells in vitro and in vivo, with post-mitotic excitatory and inhibitory neurons in both 2D and 3D capturing most signal overall. By resolving heritability across the developmental trajectories of the cells, we identified specific timepoints and cellular states across multiple in vitro differentiation systems where genetic risk of brain disorders is most likely to have an effect. Together, these results highlight that the genetic risk of brain disorders is dynamic and context-specific and confirm the ability of both 2D and 3D differentiation systems to produce these dynamic cellular states.

</details>

## Cell and molecular biology

### [Physiological lipid peroxidation drives epidermal differentiation and links cornification to ferroptosis](https://www.biorxiv.org/content/10.64898/2026.12.03.770520v1)
*Kuprasertkul, N.; Chen, C.; Magahis, C. T. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.03.770520 v1 · relevance 0.11

- **In one sentence**: In human epidermis and organotypic skin models, GPX4 inhibition (and lipoxygenase inhibition) shifts keratinocyte differentiation and lipid composition, linking lipid peroxidation and ER calcium release to cornification, which the authors propose is a physiological form of ferroptosis.
- **In plain words**: Skin's outer layer is made of cells that die in a controlled way to form a waterproof barrier, a process called cornification. This paper asks whether a chemical damage process to fats, called lipid peroxidation, which is usually linked to harmful cell death, actually helps drive this normal step. The authors report that blocking the enzyme GPX4, which normally limits fat damage, pushes skin cells toward differentiation and changes their fats in barrier-related ways.
- **Why it matters**: It suggests that a cell-death pathway known for its role in injury and disease may also be used normally to build tissue, which could matter for skin disorders and for how we think about ferroptosis. The text does not show whether this idea holds beyond the models tested, so the broader claim remains a proposal.
- **Background needed**: - Ferroptosis: a form of regulated cell death driven by iron and damage to fats in cell membranes (lipid peroxidation).
- GPX4: an enzyme that neutralises lipid damage; blocking it makes cells more prone to ferroptosis.
- Epidermis: the outer layer of skin; keratinocytes are its main cells, and they mature upward and die to form a protective barrier.
- Cornification: the final step of that maturation, in which cells die without the usual self-destruct (apoptotic) pathway and become a tough, water-resistant layer.
- Ceramides and hexosylceramides: fat molecules that are key components of the skin barrier.
- Endoplasmic reticulum (ER): a cell compartment that folds proteins and stores calcium; the unfolded protein response is a stress signal from it.
- Liproxstatin-1 and ferrostatin-1: antioxidant drugs that block lipid peroxidation; used here as controls.
- Organotypic epidermis: a lab-grown three-dimensional model of human skin. · level: research-level

<details><summary>Original abstract</summary>

Ferroptosis is an evolutionarily conserved form of regulated cell death driven by iron-dependent lipid peroxidation, yet its contribution to normal tissue physiology remains incompletely understood. Epidermal differentiation culminates in cornification, a specialized form of non-apoptotic cell death essential for skin barrier formation. Here, we identify lipid peroxidation as a physiological regulator of epidermal differentiation and uncover mechanistic links between cornification and ferroptosis. Analysis of normal human epidermis revealed a progressive shift toward a pro-peroxidative state during keratinocyte differentiation. Pharmacological inhibition of glutathione peroxidase 4 (GPX4) induced transcriptional programs associated with cornification and remodeled the keratinocyte lipidome, increasing barrier-associated ceramides and hexosylceramides. Conversely, lipoxygenase inhibition attenuated differentiation-associated gene expression. Mechanistically, GPX4 inhibition induced endoplasmic reticulum (ER) lipid peroxidation, activation of the unfolded protein response, and release of ER calcium stores, with calcium mobilization prevented by the lipid radical-trapping antioxidant liproxstatin-1. In vivo, epidermal deletion of Gpx4 induced cornification-associated gene expression and hyperkeratosis, while topical GPX4 inhibition promoted epidermal differentiation. In human organotypic epidermis, GPX4 inhibition induced premature cornification and dyskeratosis, phenotypes reversed by ferrostatin-1. Collectively, these findings reveal a physiological role for lipid peroxidation in coordinating epidermal differentiation, lipid remodeling, and calcium signaling. We propose that epidermal cornification may represent a physiological form of ferroptotic cell death, whereby the epidermis harnesses potentially lethal lipid oxidation to generate a functional tissue barrier. These findings establish a conceptual framework for investigating lipid peroxidation as a regulator of epithelial cell fate and a potential therapeutic target in skin disease.

</details>

### [A screen for muscle cell-intrinsic repair factors nominates Usp28 as a regulator of sarcomere homeostasis](https://www.biorxiv.org/content/10.64898/2026.12.02.770762v1)
*Mankhong, S.; Andre, M.; Jang, W. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.02.770762 v1 · relevance 0.06

- **In one sentence**: A cultured-muscle-cell screen under electrical stimulation identifies the deubiquitinase Usp28, downstream of Atf3 and Zbtb20, as a stem-cell-independent regulator that stabilizes sarcomere repair factors such as Klhl40 and Dnaja4.
- **In plain words**: Muscle fibers are constantly subjected to mechanical stress, and their internal contractile units (sarcomeres) can get damaged during use. This paper studies how a muscle fiber repairs itself without help from stem cells. The authors built a lab system in which electrical pulses in cultured muscle cells cause reproducible damage that then recovers, and used gene activity tracking and screening to find candidate repair factors.
- **Why it matters**: It points to a repair process inside individual muscle fibers that works separately from the stem-cell regeneration usually studied after major injury, which may matter for muscle maintenance and disease. The text does not show how far these findings extend beyond the cultured cells and mouse models used, so broader implications remain to be tested.
- **Background needed**: - Sarcomeres: the repeating units of protein machinery inside muscle fibers that produce contraction.
- Myofiber: a single muscle cell, which is long and multinucleated.
- Stem cells (satellite cells): the usual source of new muscle after major injury; this paper focuses on repair that does not depend on them.
- Ubiquitin: a small protein tag that marks other proteins for breakdown; deubiquitinases remove these tags, which tends to stabilize the target protein.
- Transcription factors (Atf3, Zbtb20): proteins that switch genes on or off.
- Chaperones (Dnaja4, Klhl40): helper proteins that help other proteins fold correctly and stay functional.
- Transcriptomics: measuring which genes are active over time. · level: research-level

<details><summary>Original abstract</summary>

Skeletal muscle repair has been studied predominantly in the context of stem cell-mediated regeneration following catastrophic injury. Although myofibers are known to possess cell-autonomous, stem cell-independent repair capacity under physiological contractile stress, the mechanisms underlying this process remain largely unknown. Here, we establish a scalable in vitro platform in which electrical pulse stimulation induces reproducible sarcomere damage followed by robust cell-autonomous recovery. Combining temporal transcriptomics with functional screening, we identify multiple classes of sarcomere integrity regulators and uncover a damage-responsive regulatory axis linking the transcription factors Atf3 and Zbtb20 to the deubiquitinase Usp28. Muscle-specific loss of Usp28 causes myofiber atrophy and sarcomere disorganization, while its acute deletion in adult demonstrates a continued requirement for maintaining muscle integrity. Mechanistically, Usp28 deubiquitinates and stabilizes other sarcomere repair factors including Klhl40 and the molecular co-chaperone Dnaja4, which is required for myofiber proteostasis under mechanical stress. Together, our findings identify Usp28 as a key regulator of cell-autonomous sarcomere homeostasis and provide a framework for understanding how myofiber integrity is maintained under physiological stress.

</details>

## Immunology and microbiology

### [Neutralizing antibody response induced by XFG monovalent mRNA vaccines against SARS-CoV-2 variants in adults and children](https://www.biorxiv.org/content/10.64898/2026.12.07.771874v1)
*Uriu, K.; Kaku, Y.; Kawakubo, S. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.07.771874 v1 · relevance 0.09

- **In one sentence**: Neutralizing antibody titers against ten SARS-CoV-2 pseudoviruses, including BA.3.2 and PQ.16.1.1, were measured before and 3-4 weeks after an XFG-based monovalent mRNA vaccine in adults (25-57) and children (12-15).
- **In plain words**: This study asks how well a COVID-19 vaccine updated to the XFG version of the virus protects against a range of newer and older variants, and whether adults and children respond differently. Researchers took blood serum before and about three to four weeks after vaccination and tested how well it blocked pseudoviruses (harmless look-alikes carrying each variant's spike protein). Antibody levels rose against the vaccine's own XFG variant the most in both age groups, and rose against many variants in children, though the authors caution that prior infection and vaccination history may also explain the differences.
- **Why it matters**: Variant-updated vaccines are deployed worldwide while the virus keeps changing, so it matters how well they cover distant variants such as BA.3.2. The age comparison is relevant to vaccine planning for children, but the authors themselves say the age difference cannot be separated from prior immunity, so it should be treated as a hypothesis rather than a settled finding.
- **Background needed**: - Antibodies are proteins the immune system makes; neutralizing antibodies block a virus from infecting cells.
- The spike protein on the virus surface is the main target of vaccines and antibodies.
- Pseudoviruses are safe, non-replicating test particles carrying a variant's spike protein, used to measure neutralization without handling live virus.
- NT50 (50% neutralization titer) is the serum dilution that blocks half the test virus; higher means more protective antibody.
- Omicron is a large family of SARS-CoV-2 variants; JN.1, XFG and related lineages descend from it. BA.3.2 is a more distant branch that evades immunity strongly.
- Immune imprinting: earlier exposure to an original strain can shape how the immune system responds to later variants.
- Fold increase compares titers before and after vaccination. · level: research-level

<details><summary>Original abstract</summary>

Since the emergence of the SARS-CoV-2 Omicron variant in late 2021, Omicron has continuously evolved into a variety of sublineages. Following the emergence of JN.1 in 2023, several descendants, including LP.8.1, NB.1.8.1 and XFG, have emerged In addition to these JN.1-derived variants, BA.3.2, a descendant of Omicron BA.3, has attracted considerable attention because of its profound immune evasion ability. The continued evolution of SARS-CoV-2 underscores the importance of assessing vaccine-induced humoral immunity against newly emerging variants, including PQ.16.1.1. Variant-adapted vaccines have been developed and deployed worldwide to mitigate the public health impact of continuously evolving SARS-CoV-2 variants. Although the humoral immune responses induced by variant-adapted vaccines have been extensively investigated in adults, age-associated differences in vaccine-induced cross-neutralizing antibody responses remain incompletely understood. Here, we investigated the humoral immunity induced by XFG-based vaccine against a panel of ten SARS-CoV-2 variants, including BA.3.2 and PQ.16.1.1, in adults and children. To assess the difference in the neutralizing antibody responses induced by XFG-based vaccination in adults and children, we obtained sera from adults aged 25-57 years and children aged 12-15 years who received an XFG-based monovalent mRNA vaccine. We collected sera before and 3-4 weeks after vaccination and then performed a neutralization assay using these sera with pseudoviruses bearing SARS-CoV-2 variant S proteins of B.1.1, Delta, BA.2, XBB.1.5, JN.1, LP.8.1, NB.1.8.1, XFG, BA.3.2 and PQ.16.1.1. In adults, the 50% neutralization titers (NT50s) of the sera against all variants tested were significantly increased after vaccination, except for B.1.1, Delta, and BA.3.2. On the other hand, the NT50 of the sera against all variants, including B.1.1, Delta, and BA.3.2, were significantly increased after vaccination in children. Among the variants tested, the greatest fold increase in NT50 was observed against XFG, the vaccine antigen, in both age groups. In addition, XFG-based vaccination elicited greater fold increases in neutralization titers against JN.1 and its descendants, including LP.8.1, NB.1.8.1 and PQ.16.1.1, than against the pre-JN.1 variants (B.1.1, Delta, BA.2 and XBB.1.5) and BA.3.2. Interestingly, the fold increases in NT50 tended to be greater in children than in adults across the variants tested. However, these observations should be interpreted with caution, given the potential influence of not only age but also baseline humoral immunity shaped by prior infection and vaccination histories. A recent study demonstrated that the absence of immune imprinting by the ancestral SARS-CoV-2 strain in children was associated with impaired neutralization of BA.3.2-related lineages. Given that all children in our cohort had previously received ancestral Wuhan strain-based vaccines, it would be of particular interest to investigate whether XFG-based vaccination can elicit cross-neutralizing antibodies against antigenically distant variants in children with pre-existing immunity to the ancestral strain but no pre-existing immunity to Omicron variants, including BA.3.2.

</details>

### [Diglucosyldiacylglycerol metabolism contributes to daptomycin resistance in Staphylococcus aureus](https://www.biorxiv.org/content/10.64898/2026.12.07.771845v1)
*Yamamoto, R.; Ishikawa, K.; Furuta, K. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.07.771845 v1 · relevance 0.08

- **In one sentence**: In Staphylococcus aureus, boosting production of the glycolipid Glc2DAG (via YpfP, a UgtP ortholog) together with the flippase LtaA raises daptomycin resistance, apparently by lowering DAP-induced membrane permeabilization and LTA levels, independent of LtaS and MprF.
- **In plain words**: Daptomycin is an antibiotic that damages the outer membrane of bacteria, and some strains of Staphylococcus aureus, a common cause of hard-to-treat infections, have become resistant to it. This study looked at a fatty, sugar-containing membrane molecule called Glc2DAG and found that making more of it, together with a helper protein that moves it across the membrane, made the bacteria more resistant. Mutants that survived the drug also tended to have higher Glc2DAG levels.
- **Why it matters**: Daptomycin is a last-line antibiotic, so understanding how resistance arises matters for treatment. The work links membrane lipid composition to resistance, but it is a laboratory study in bacteria and does not show whether these routes operate in clinical infections.
- **Background needed**: - Daptomycin: a cyclic lipopeptide antibiotic that acts on bacterial cell membranes, binding phosphatidylglycerol (PG), a membrane lipid.
- Staphylococcus aureus: a bacterium that causes skin, bloodstream and other infections, and can be methicillin-resistant (MRSA).
- Cell membrane: the fatty envelope around a cell; its lipid makeup controls what gets in and out.
- Glc2DAG (diglucosyldiacylglycerol): a sugar-bearing membrane lipid made by synthase enzymes such as UgtP or its ortholog YpfP.
- Flippase (LtaA): a protein that moves lipids from one side of a membrane to the other.
- Lipoteichoic acid (LTA): a polymer on the bacterial surface, made by LtaS.
- MprF: an enzyme that adds lysine to PG, a known route to daptomycin resistance; this study looked at routes that bypass it.
- Liposomes: artificial lipid bubbles used to test membrane behavior outside the cell.
- Ortholog: a gene in a different species that performs the same role as a known gene. · level: research-level

<details><summary>Original abstract</summary>

Daptomycin (DAP) is a cyclic lipopeptide antibiotic that disrupts bacterial membrane function in a phosphatidylglycerol (PG)-dependent manner. DAP-resistant pathogens, including Staphylococcus aureus, pose a clinical challenge. We previously demonstrated that overexpression of the diglucosyldiacylglycerol (Glc?DAG) synthase UgtP confers DAP resistance in Bacillus subtilis by reducing PG levels. Here, we investigated the relationship between Glc?DAG synthesis and DAP resistance in S. aureus. Overexpression of YpfP, an ortholog of UgtP, increased Glc?DAG levels but did not enhance DAP resistance. Co-overexpression of YpfP and the glycolipid flippase LtaA increased both Glc?DAG levels and DAP resistance. The enhanced resistance was accompanied by decreased lipoteichoic acid (LTA) levels, whereas PG levels remained unchanged. Co-overexpression of YpfP and LtaA also enhanced DAP resistance in a mutant lacking the LTA synthase LtaS, indicating that LTA synthesis is dispensable for this resistance phenotype. Liposomes reconstituted from lipids of cells co-overexpressing YpfP and LtaA exhibited reduced DAP-induced membrane permeabilization compared with those prepared from control cells. To explore resistance mechanisms independent of MprF, which contributes to DAP resistance through PG lysinylation, we selected DAP-resistant mutants from an mprF-deficient strain. Multiple mutants exhibited increased Glc?DAG levels, and some harbored mutations in the ypfP locus. Among these mutants and their parental strain, Glc?DAG levels positively correlated with colony-forming ability on DAP-containing agar. These findings suggest that regulation of Glc?DAG synthesis and membrane distribution contributes to DAP resistance through a mechanism involving reduced membrane permeabilization.

</details>

## Cancer biology

### [Recurrent Malignant States and Altered Intercellular Communication in Primary and Lung Metastatic Osteosarcoma](https://www.biorxiv.org/content/10.64898/2026.12.01.770421v1)
*Kim, E.; Kao, A.; Dereschuk, K. J. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.01.770421 v1 · relevance 0.10

- **In one sentence**: Single-cell and spatial transcriptomic analysis of primary and lung-metastatic osteosarcoma finds six shared malignant cell states and altered cell-cell signaling (notably VEGF and MHC-II) in metastases.
- **In plain words**: Osteosarcoma is a bone cancer, and its spread to the lungs is a major cause of death. This study looked at gene activity in individual tumor cells from primary tumors and lung metastases to ask whether the spread brings in new types of cancer cells or mainly changes the cells already present in the original tumor. The authors found six recurring groups of cancer cell states in both settings, and reported that the surrounding cells in metastases appear to send and receive signals differently.</plain>
<parameter name="why">Understanding how cancer cells change when they colonize the lung could point toward new treatment targets for metastatic bone cancer, though the text does not show that any such target has been tested. The findings are computational and correlational, so they suggest hypotheses rather than established mechanisms.
- **Background needed**: - Osteosarcoma: a cancer of bone-forming cells, most common in young people.
- Metastasis: spread of cancer from its original site to another organ, here the lungs.
- Single-cell RNA sequencing: measures which genes are active in each individual cell, used to sort cells into types and states.
- Malignant state / subcluster: a group of cancer cells sharing a similar gene-activity pattern; "computational" means the groups were defined by algorithms, not confirmed biologically.
- Spatial transcriptomics (Visium): gene activity measured on tissue slices, showing where in the tissue each pattern occurs.
- Cell-cell communication (CellChat): an inference tool estimating which signals cells may send to one another based on ligand and receptor gene activity.
- VEGF, MHC-II, hypoxia, EMT, interferon: signaling pathways and cell programs (blood vessel growth, immune antigen presentation, low oxygen, cells becoming more mobile, antiviral/immune response). · level: research-level

<details><summary>Original abstract</summary>

Pulmonary metastasis is a leading cause of mortality in osteosarcoma. While single-cell studies have begun to identify malignant transcriptional states and tumor microenvironment populations, it remains unclear whether lung metastasis is characterized by distinct malignant states or changes in states present in primary osteosarcoma. An osteosarcoma single-cell RNA-sequencing cohort of 13 primary and 9 lung metastasis samples were integrated using Seurat and scVI. Malignant cells were identified with SCEVAN and characterized by gene markers and pathway analyses. CellChat was used to assess inferred intercellular signaling between primary and metastatic osteosarcoma. Spatial validation was performed on an independent Visium cohort of 9 primary and 12 lung metastasis samples, and an independent single-cell RNA-sequencing cohort of 2 primary and 2 lung metastasis samples were used to validate the malignant subclusters. The integrated cohort contained 162,802 cells and identified six computational subclusters with distinct transcriptional states, including proliferative, chondroblastic, and interferon-signaling subtypes. These malignant states were represented across primary and lung metastatic OS and differed by pathway activity. Metastatic OS showed a greater inferred number and strength of cell-cell interactions, including lung epithelial cell VEGF signaling with endothelial cells and the reduction of detectable MHC-II signaling with myeloid cells. Spatial transcriptomics demonstrated localized malignant state features, including spatial concordance between the proliferative subcluster and hypoxia, as well as the interferon-associated subcluster and EMT. The recurrent malignant states were further reproduced in the single-cell RNA-sequencing validation cohort using reference mapping and unsupervised analysis. Across human single-cell RNA-sequencing and spatial transcriptomic cohorts, recurrent malignant transcriptional states were reliably detected in both primary and lung metastatic osteosarcoma. Lung metastases were differentiated by altered intercellular communication patterns, suggesting that metastatic progression is associated with remodeling of the tumor microenvironment surrounding shared malignant states.

</details>

### [The melanoma IFNγ gene expression profile maps to a four-cell niche maintained by B cells at the intratumoural melanoma-stroma interface](https://www.biorxiv.org/content/10.64898/2026.12.02.770774v1)
*Singh, N.; Wagner, C.; Shaikhutdinova, R. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.02.770774 v1 · relevance 0.04

- **In one sentence**: Single-cell spatial transcriptomics of 141 melanoma patients maps the ten-gene IFNγ gene expression profile to a four-cell niche at the tumour-stroma interface, with B-cell infiltration linked to the niche's abundance and signalling output.
- **In plain words**: Doctors already use a ten-gene activity score, the IFNγ gene expression profile, to predict which melanoma patients will respond to immunotherapy, but that score is measured on a chopped-up piece of tumour and so cannot show where or in which cells the signal comes from. The authors measured gene activity cell by cell, in place, across 272 tumour samples from 141 patients. They found the signal concentrated in a repeating group of four cell types at the edge where the tumour meets surrounding tissue, and reported that more B immune cells in the tumour went with a larger version of this group. When B cells were depleted with an anti-CD20 drug, the score dropped in most of six patients.
- **Why it matters**: It suggests a concrete cellular neighbourhood behind a clinically used response score and proposes B cells as a possible factor in immunotherapy response, which could inform patient selection. The link to B cells rests on correlations and a small depletion sample (six patients, with paired single-cell data from three), so causation and general applicability remain to be tested.
- **Background needed**: - Melanoma: skin cancer; immunotherapy works by reactivating the immune system against tumour cells.
- Gene expression profile (GEP): a score from the activity levels of a set of genes; here, ten genes reflecting interferon-gamma (IFNγ), an immune signalling molecule.
- Bulk versus single-cell measurement: bulk averages signals across all cells in a sample; single-cell methods read each cell separately.
- Spatial transcriptomics: measures gene activity while keeping each cell's physical position in the tissue.
- Tumour-stroma interface: the boundary between cancer cells and the surrounding supportive tissue and immune cells.
- Immune cell types: CD8+ T cells (cells that kill targeted cells; "exhausted" means functionally worn down), TAMs (tumour-associated macrophages), and B cells (antibody-producing immune cells, targeted by anti-CD20 therapy).
- Ligand-receptor interaction: a signal molecule on one cell binding a receptor on another, such as CXCL9 to CXCR3, which helps recruit immune cells.
- Neoadjuvant therapy: treatment given before surgery. · level: research-level

<details><summary>Original abstract</summary>

The ten-gene IFN{gamma} gene expression profile (GEP) predicts response to neoadjuvant immunotherapy in melanoma, and can guide prospective treatment selection. However, as a bulk measurement, it lacks cellular and spatial resolution. Here, we used single-cell spatial transcriptomics on 272 samples from 141 primary and metastatic melanoma patients to profile 506,935 cells. Spatial colocalisation and tumour-stroma interface analyses mapped the IFN{gamma}-GEP to a recurrent four-cell niche at the melanoma-stroma interface. Within the niche, IFN{gamma}-responsive melanoma expressed antigen-presentation machinery, IFN{gamma} TAMs expressed lymphocyte-recruiting chemokines, intermediate-exhausted CD8+ T cells expressed effector-associated GZMA, whereas terminally exhausted CD8+ T cells expressed IFNG. Spatial ligand-receptor analysis identified 94 interactions among niche members, including CXCL9-CXCR3-mediated recruitment, CXCL16-CXCR6-associated T-cell positioning and PD-L1/PD-L2-PD-1 inhibitory signalling, suggesting concurrent immune engagement and potentially reactive local inhibition. Intratumoural B-cell infiltration correlated with 23.3-fold greater IFN{gamma} niche density, higher inferred interaction output and higher mean interface IFN{gamma}-GEP scores (0.133 in B-poor versus 0.410 in B-rich cores). After B cell depletion via anti-CD20 therapy, bulk IFN{gamma}-GEP declined in five of six patients, and paired single-cell profiles from three patients showed reduced proportions of IFN{gamma}-responsive melanoma and exhausted CD8+ T cells. In an independent immunotherapy cohort, adding B cell abundance improved response prediction by the IFN{gamma}-GEP, with the highest response rate observed when both measures were high (80%; 4/5 patients). Together, these findings resolve the IFN{gamma}-GEP into a tumour-stroma interface-associated multicellular niche and link its abundance and transcriptional output to B-cell infiltration.

</details>

## Ecology and evolution

### [Estimating fitness effects of mutations that evolve in a long-term evolution experiment of HIV-1](https://www.biorxiv.org/content/10.64898/2026.12.04.769693v1)
*Dunstan, J.; Sundar, S.; Movasati, A. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.04.769693 v1 · relevance 0.08

- **In one sentence**: Using high-throughput sequencing from a roughly five-year HIV-1 passaging experiment in two human T-cell lines, the authors infer fitness effects of individual mutations with the MPL method, which accounts for linkage and clonal interference, and test whether those estimates predict measured population fitness.
- **In plain words**: Scientists wanted to know how much each individual genetic change helps or hurts a virus as it grows. They followed HIV-1 populations passed through human immune-cell cultures for nearly five years, sequencing them regularly. They then used a statistical model to estimate each mutation's effect and used those estimates to predict how fit the virus population would be over time, which they checked against lab competition tests.
- **Why it matters**: Estimating how strongly individual mutations matter is central to predicting how fast organisms, including viruses such as HIV, can adapt, which bears on drug resistance and vaccine design. The text reports that predictions matched experimental results well, and that ignoring linkage between mutations worsened the match in two lines; the wider significance beyond this system is not established in the text.
- **Background needed**: - Fitness: how well a variant survives and reproduces relative to others.
- Mutation fitness effect: how much a single genetic change raises or lowers fitness.
- Linkage: mutations on the same genome tend to be inherited together, so their effects can get mixed up.
- Clonal interference: different beneficial lineages compete within one population, slowing or distorting adaptation.
- Genetic drift: random changes in which variants survive, stronger in small populations.
- Passaging: repeatedly transferring a culture to fresh cells, letting the virus evolve over many generations.
- Distribution tails: the rare, large-effect beneficial mutations; the paper finds these fit an exponential or heavy-tailed shape depending on cell line. · level: research-level

<details><summary>Original abstract</summary>

Quantitative estimates of fitness, particularly of individual genetic mutations, are crucial to predict the evolutionary dynamics of biological systems. However, estimating fitness effects is challenging as they can be confounded by linkage disequilibrium of mutations on the same genome as well as by clonal interference between competing genotypes. Here we estimated the fitness effects of individual mutations that are observed in a long-term HIV-1 evolution experiment, in which we passaged four evolutionary lines for almost 5 years, or over 1500 generations, and sequenced the populations using a high-throughput method every 10 transfers. Two populations were passaged on one human T-cell line, called MT-2, and the other two on a different line, called MT-4. We used MPL; a method to infer mutational fitness effects that takes into account genetic linkage and clonal interference. We analysed the mutational distribution of fitness effects and found that mutations in non-coding regions are associated with higher fitness effects, as are beneficial mutations that evolved independently in all four lines. We found that the beneficial tail of the distribution of fitness effects is best described by either an exponential or heavy-tailed distribution, depending on the cell culture conditions, suggesting a better adaptation of the virus in the MT-2 cell line. We then combined the mutational fitness estimates to predict population fitness over time and found continual adaptation in all evolutionary lines. We compared these predictions to the results of competition assays against the ancestor virus population with which we determined the viral population fitness every 100 transfers. We found a good agreement with experimental results, and in two of the evolutionary lines, this agreement diminishes when we do not account for linkage. This is possibly due to increased genetic drift; a hypothesis supported by simulations of an evolution experiment. Overall, we show that mutational fitness effects can be inferred from high-throughput sequencing data, allowing for the prediction of population fitness over many generations.

</details>

### [Three Levels of Language Comprehension in Neurodevelopmental Disorders: Implications for the Evolution of Human Cognition](https://www.biorxiv.org/content/10.64898/2026.11.29.770015v1)
*Vyshedskiy, A.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.11.29.770015 v1 · relevance 0.07

- **In one sentence**: Using data from 62,414 autistic individuals aged 4–22, the paper profiles expressive language, arithmetic, drawing, block construction, imitation and pretend play at each of three stepwise levels of language comprehension, and proposes that these profiles could inform estimates of when human cognitive abilities emerged.
- **In plain words**: Children learn to understand language in stages: first single words, then word pairs like "red ball," then full stories such as fairy tales. Many autistic people stop at one of the first two stages, so the authors use them as a window into what each stage of language understanding involves beyond speech. They studied a very large group of autistic individuals and described their speaking, counting, drawing, building, copying and pretend-play skills at each stage.</plain>
<why>The idea is that the skills linked to each stage might be matched to ancient stone tools or other artifacts, to guess when those abilities first appeared in human evolution. The text only describes this as a proposed link, and the abstract does not show that the matching is possible or reliable, so it should be read as a hypothesis.</why>
<background>
- Language comprehension: understanding what others mean, as distinct from speaking.
- Stages in the paper: Command (single words, around age 2), Modifier (noun plus adjective, around age 3), Syntactic (complex narratives, around age 4), as described by prior work.
- Neurodevelopmental disorders: conditions such as autism that affect brain development and often shape how language and social skills develop.
- Archaeological artifacts: physical remains such as tools or art, used to infer past human abilities.
- Cohort study: following or measuring a large defined group of people to find patterns.
</background>
<difficulty>intermediate</difficulty>
</invoke>

<details><summary>Original abstract</summary>

Prior work demonstrated that language comprehension develops stepwise through three distinct levels: (1) Command, characterized by comprehension of individual words and typically attained by 2 years-of-age; (2) Modifier, characterized by comprehension of noun-adjective combinations and typically attained by 3 years-of-age; and (3) Syntactic, characterized by comprehension of complex narratives, such as fairy tales, and typically attained by 4 years-of-age. While typically-developing children advance sequentially through the three levels, neurodevelopmental disorders, such as autism, often limit comprehension development to the Command or Modifier level. Such phenotypes have been suggested to represent disruption of evolutionarily novel, human-specific developmental processes. Accordingly, human cognitive evolution may have followed a similar progression, with the Modifier and Command levels representing earlier stages of syntactic development. Individuals who plateau at the Modifier or Command levels therefore offer a natural opportunity to characterize the broader cognitive profile associated with each level. This broader cognitive profile can then be matched to archaeological artifacts, providing a basis for estimating when each stage of language development emerged. Here, using a cohort of 62,414 autistic individuals aged 4-22 years, we describe the expressive language, arithmetic, drawing, block construction, imitation behavior, and pretend play associated with each level of syntactic development.

</details>

## Plant biology

### [Core and specialized root exudates define chemical niches for microbiome assembly across plant functional groups](https://www.biorxiv.org/content/10.64898/2026.12.02.770803v1)
*Fremont, A.; Wipf, E. M.- L.; Escalante, V. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.02.770803 v1 · relevance 0.03

- **In one sentence**: Untargeted LC-MS/MS profiling of sterile root exudates from eight cover crops (legumes, brassicas, grasses) shows a conserved core of primary metabolites plus species-specific specialized fractions, and these exudates select distinct enrichment communities from a shared soil inoculum.
- **In plain words**: Plants release a mix of chemicals from their roots, and these chemicals help decide which microbes live in the soil around them. This paper compared the root chemicals of eight cover crops, grouped as legumes, brassicas and grasses, and used the chemicals from four of them to grow different soil microbe communities in the lab. The authors found a shared set of basic nutrient-type chemicals across plants, plus extra plant-specific compounds that seemed to favor different bacteria.
- **Why it matters**: It offers a chemical framework for why cover-crop diversity might change soil microbes and their functions, which matters for farm soil management. The link to real field soil function is still a hypothesis, since the work relies on lab enrichment cultures and the text does not report field outcomes.
- **Background needed**: - Root exudates: sugars, amino acids, organic acids and other compounds that roots leak into soil.
- Rhizosphere: the thin zone of soil directly around roots, where microbes are dense and active.
- Cover crops: plants grown mainly to protect and improve soil rather than for harvest.
- Primary vs. specialized metabolites: primary ones are basic building-block chemicals every plant makes; specialized ones are extra compounds (e.g., isoflavonoids, saponins, coumarins) that are often species-specific and tied to defense or signaling.
- LC-MS/MS: a lab instrument that separates and identifies many chemicals in a sample at once (untargeted means it surveys broadly rather than testing for a fixed list).
- Enrichment culture: growing a subset of soil microbes in a liquid medium with a chosen carbon source to see which ones thrive.
- Taxa/genera: groups of related microbes, here identified from their DNA. · level: intermediate

<details><summary>Original abstract</summary>

Root exudates shape rhizosphere microbiomes and nutrient cycling, yet whether cover crop chemistry predicts microbiome assembly and function remains unresolved. We profiled sterile root exudates from eight cover crops representing legumes, brassicas, and grasses using untargeted LC-MS/MS. We then tested whether sterile exudates from four species, used as carbon source for in vitro liquid enrichment cultures, could select distinct microbial communities from a shared soil inoculum. The exudate chemical space was organized into a conserved core dominated by primary metabolites and specialized fractions enriched in isoflavonoids and saponins in legumes and coumarins in brassicas. Functional assignments revealed a core exudate metabolome enriched in compounds supporting microbial nutrition, whereas specialized fractions were enriched in symbiotic signals in legumes and defense and nutrient-mobilizing metabolites in brassicas. Distinct exudates selected species-specific bacterial communities, and nine shared taxa were enriched across the four single-species treatments. Broadly enriched genera included reported responders to core metabolites, whereas species-specific responders belonged to lineages with documented responses to specialized compounds. These findings support a model in which a resource-based core metabolome sustains shared microbial responses, while specialized chemistry contributes species-specific communities. This organization provides a testable chemical basis for linking cover-crop diversity to rhizosphere functions and microbial assembly.

</details>

## Bioengineering and synthetic biology

### [Systematic 360-fold downsizing of a 20-Mb chromosomal locus in human cells](https://www.biorxiv.org/content/10.64898/2026.12.04.770914v1)
*Akase, T.; Kurasawa, H.; Endo, N. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.04.770914 v1 · relevance 0.03

- **In one sentence**: The paper reports a systematic 360-fold shrinking of a 20-megabase region on human chromosome X in HCT116 cells, using a new essentiality assay (DEGES) and miniaturized essential gene cassettes with ~1-kb mini-introns.
- **In plain words**: Researchers asked how much of a large stretch of human DNA can be removed while cells still survive. They tested a 20-million-letter region holding 109 protein-coding genes in cultured human cells and found which parts are essential. They then rebuilt the essential genes into much smaller compact versions and placed them in a single small cluster, keeping the cells viable.
- **Why it matters**: Shrinking a human genome region this much is a step toward rewriting human genomes on purpose, which could matter for engineered and therapeutic cells. The text does not show how far this approach would extend to other regions or to clinical use, so those connections remain speculative.
- **Background needed**: - A genome is the full set of DNA in a cell; a megabase (Mb) is one million DNA letters.
- Chromosome X is one of the sex chromosomes; HCT116 is a widely used human cell line grown in the lab.
- "Hemizygous" means only one copy of the region is present, so deleting it is simpler to study.
- Essential genes are those a cell cannot survive without; dispensable regions can be removed without killing the cell.
- Introns are non-coding stretches inside genes that are cut out of the RNA copy; here the authors found they are needed for normal gene expression.
- Promoters are DNA switches that start gene transcription; "native" means the gene's own original switch.
- A landing pad is a pre-placed DNA docking site where new sequences can be inserted.
- Genetic redundancy means several genes or regions can perform the same job, so one can be removed without harm. · level: research-level

<details><summary>Original abstract</summary>

Genome downsizing offers a powerful strategy to decipher genetic redundancy and advance rational cell engineering, yet scaling this approach to the human genome has remained challenging due to its sheer size, vast non-coding landscape, and regulatory complexity. Here we established a systematic framework for megabase-scale genome downsizing to achieve a 360-fold reduction of a 20-megabase (20-Mb) locus containing 109 protein-coding genes on the hemizygous chromosome X in human HCT116 cells. Our newly developed Dynamic Evaluation of Genome Essentiality for Cell Survival (DEGES) assay identified five essential loci and six intervening or flanking dispensable regions, whose dispensability was confirmed by isolating clonal deletion lines for each interval. Systematic streamlining of these five loci revealed that intronic sequences are indispensable for transcription under native promoters, yielding miniaturized essential gene cassettes (miniECs) with ~1-kb mini-introns. Integrating a 55-kb cluster of these five cassettes arranged in tandem at a landing pad rescued deletion of the entire 20-Mb region, eliminating 104 genes and extensive intervening sequence while maintaining cell viability. Together, our work provides an experimental blueprint for genome downsizing to guide large-scale human genome rewriting, accelerating the rational design of next-generation therapeutic and engineered human cells.

</details>

## Mathematical biology (arXiv)

### [NeuroLoom: Modeling Cortical Microcircuits with Spiking Neural Networks](https://arxiv.org/abs/2612.06896)
*Sunkalp Chandra, Gautham Korrapati, Dheeraj Chintapalli et al.* · `q-bio.NC` · arXiv:2612.06896v1 · relevance 0.05

- **In one sentence**: NeuroLoom is an open-source framework for building spiking neural network models of cortical microcircuits, fitting them to Allen Brain Observatory recordings, and checking them against data, demonstrated with a pilot AdEx-neuron model of mouse visual cortex.
- **In plain words**: This paper presents a software toolkit for building computer models of small circuits of brain cells, based on how real neurons fire and connect. The authors tune a model so it matches real electrical recordings from the mouse visual cortex, then test whether it still matches data it was not tuned on. They also include example scripts for learning rules, task performance, and chemical modulation of brain activity.
- **Why it matters**: Tools that let researchers test circuit models directly against public experimental datasets could make such comparisons easier to reproduce. The text describes a pilot demonstration only, so its practical value for real scientific findings is not yet shown.
- **Background needed**: - Spiking neural network (SNN): a simulated network where neurons send brief electrical pulses, as real neurons do.
- Cortical microcircuit: a small, local network of neurons in the brain's outer layer.
- AdEx (adaptive exponential integrate-and-fire) neuron: a simplified mathematical model of a neuron's voltage and firing, with an adaptation term.
- In-vivo electrophysiology: recording electrical activity from neurons in a living animal.
- Allen Brain Observatory / AllenSDK: a public database of brain recordings and the software kit used to access it.
- Synaptic plasticity: changes in the strength of connections between neurons over time.
- Neuromodulation: chemical signals that alter how neural circuits operate. · level: research-level

<details><summary>Original abstract</summary>

A key problem in neuroscience is understanding how cognitive function emerges from the dynamics of neural circuits. While classical Spiking Neural Networks (SNNs) provide a viable, biologically-based template for modeling these dynamics, their value can emerge only through comparisons to experimental data. Here, we present NeuroLoom, an open-source, customizable framework to design, validate, and analyze models of cortical microcircuits against experimental data. NeuroLoom provides a complete end-to-end workflow that incorporates a model library of standard neurons and synapses and programmatic access to the Allen Brain Observatory experimental recordings through the AllenSDK, making it simple to construct, fit, and analyze model microcircuits. We demonstrate the capabilities of the framework through a pilot experiment in which a cortical microcircuit model of adaptive exponential integrate-and-fire (AdEx) neurons is constrained and validated against in-vivo electrophysiology recordings from the mouse visual cortex. The framework additionally contains runnable examples of important cortical phenomena, including models of synaptic plasticity, cognitive performance, and neuromodulation, making NeuroLoom a step towards building stronger, verifiable models of the brain, and is an extensible, interpretable framework to facilitate advancing interdisciplinary research.

</details>

### [A landscape-level pangenomic framework reveals both adaptation and vulnerability in a secretive bird](https://arxiv.org/abs/2612.07688)
*Jong Yoon Jeon, Natalie M. Allen, Audrey J. Heckel et al.* · `q-bio.PE` · arXiv:2612.07688v1 · relevance 0.04

- **In one sentence**: A species-wide pangenome of Montezuma quail (Cyrtonyx montezumae) combined with phenotype and climate data to assess local adaptation, population history, and climate-linked vulnerability, including genomic offset and forward-time simulations of translocation options.
- **In plain words**: The paper looks at a small ground-dwelling bird from Mexico and the southwestern United States whose populations are being squeezed by habitat loss and a changing climate. The researchers sampled birds across most of the species' range, built a combined reference genome that includes structural variants (large rearrangements of DNA, not just single-letter changes), and linked those genetic differences to local climate. They report that winter climate drives most of the local adaptation, and that isolated populations in Central Texas look especially vulnerable.
- **Why it matters**: It offers a concrete, landscape-scale example of using genome-wide structural variation in conservation planning, which the authors argue has rarely been done across a whole species range. The suggestion that moving animals from well-matched populations could help vulnerable ones is a modeled proposal from the text, not a tested outcome, so its practical value depends on follow-up work.
- **Background needed**: - Pangenome: a reference built from several individuals that captures DNA present in some but not all of them, rather than one single genome.
- Structural variants: large-scale changes in DNA such as insertions, deletions, or rearrangements of chromosome segments.
- Local adaptation: genetic changes that help populations suit their own environment, such as local winter conditions.
- Central-marginal hypothesis: the idea that species are most genetically diverse and stable at the core of their range and less so at the edges.
- Glacial refugia: areas where species survived past ice ages and from which they later spread.
- Genomic offset: an estimate of how far a population's genetic makeup would need to shift to match future climate.
- Genetic swamping: when incoming genes overwhelm and dilute a local population's own adaptations.
- Genetic rescue: adding genetic variation from other populations to reduce extinction risk.
- Forward-time simulation: a computer model that tracks how populations change generation by generation under assumed conditions. · level: research-level

<details><summary>Original abstract</summary>

Structural genetic variants play key roles in evolution, but their contributions to adaptation have never been considered in a conservation context across the range of a species. The Montezuma quail (Cyrtonyx montezumae) is a ground-dwelling bird inhabiting arid and montane habitats from southern Mexico to the southwestern United States, and it provides an opportunity to address this gap as habitat degradation, fragmentation, and climate flux threaten isolated populations. We sampled Montezuma quail across most of their geographic range, constructed a species-wide pangenome, and integrated the species' genomic diversity with phenotypic and environmental data in a landscape-level assessment of adaptation and conservation. We identified genomic and environmental signatures of local adaptation driven primarily by winter climate and secondarily by climate variability. Patterns of adaptive variation, population structure, and genomic diversity support a historical range expansion in a ring-like fashion consistent with the central-marginal hypothesis and glacial refugia theory, whereby diversity was greatest in the core south of the species' range and reduced in the peripheral north. Genomic offset analyses and forward-time simulations consistently indicate that isolated Central Texas populations are particularly vulnerable under multiple projected climate scenarios, and that potential translocations from populations with a similar adaptive profile may slow genomic erosion while reducing the risk of genetic swamping. Our results highlight the importance of structural variation in shaping adaptive potential and suggest that proactive genetic rescue could alleviate climate-associated risk in fragmented peripheral populations of this secretive bird.

</details>

## Epidemiology

### [Changing spatiotemporal patterns in 20 years of Japanese encephalitis in Sabah, Malaysian Borneo](https://www.medrxiv.org/content/10.64898/2026.12.04.26369686v1)
*Le Breton, C.; Manah, A. M.; John, J. L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369686 v1 · relevance 0.15

- **In one sentence**: A retrospective study of 71 confirmed Japanese encephalitis cases in Sabah (2005–2025) using a Bayesian point-process model to test changes in case intensity over time and links to age, sex, and distance from freshwater.
- **In plain words**: Japanese encephalitis is a serious brain infection spread by mosquitoes, and little has been known about how it has moved through the Malaysian state of Sabah on Borneo. The authors pulled together confirmed cases over about 20 years, including 34 from 2019 to 2025, and mapped where and when they occurred. They found cases have become more frequent and spread inland, with risk higher closer to freshwater, and most cases still in children.
- **Why it matters**: The study fills a gap in understanding a disease that is still poorly studied in Borneo, and it suggests that changes in where cases occur may be linked to freshwater habitats where the mosquitoes that carry the virus breed. The text does not establish the mechanism, and the authors themselves say further studies are needed to identify what drives transmission.
- **Background needed**: - Japanese encephalitis virus (JEV): a flavivirus (the same family as dengue and yellow fever) carried mainly by mosquitoes, mostly between birds or pigs and people.
- Encephalitis: inflammation of the brain, which can be severe or fatal.
- Genotypes: genetically distinct variants of the virus; all five are circulating in Malaysia.
- Seroprevalence: the share of people whose blood shows antibodies from past infection.
- Retrospective observational study: looks back at existing records rather than running an experiment.
- Bayesian point-process model: a statistical method that treats each case as a point in space and time and estimates how the rate of points varies with place, time, and factors such as distance to water.
- Relative risk (RR) and credible interval (CrI) / confidence interval (CI): measures of how much higher a risk is in one group versus another, and the range of values consistent with the data. · level: research-level

<details><summary>Original abstract</summary>

Japanese Encephalitis Virus (JEV) is a vector-borne flavivirus that causes severe viral encephalitis across South-east Asia. Despite co-circulation of all five genotypes in Malaysia, uncertainty surrounding human seroprevalence and its spatiotemporal association with epidemiological risk factors provides significant knowledge gaps. In Sabah, Malaysian Borneo, transmission cycles are poorly understood as long-term spatiotemporal patterns have not yet been formally evaluated. Here we complete the second known retrospective observational study of confirmed JEV cases from Sabah, Borneo using novel population surveillance data from 2019 - 2025 (n = 34), as part of a broader dataset of cases from 2005 onwards ({Sigma}n = 71), to complete the first evaluation of spatiotemporal patterns and ecological risk factors of cases using a Bayesian point-process model. We observe a significant increase in JE intensity across the 20-year total study period, represented by a 12.9% annual increase in intensity, accompanied by a geographical expansion in transmission with significant elevation in risk inland, associated with freshwater habitats, with intensity decreasing by 32.0% for every kilometre in distance from freshwater ({beta} =-0.386 km-1, 95% CrI: -0.634, -0.158). Whilst cases remain predominantly paediatric (70.4 % age < 15 years; n = 50) with elevated risk in children aged between 5 - 9 years ([male] RR = 6.87, 95% CI: 2.86, 16.5; [female] RR = 8.91, 95% CI: 4.00 - 19.8), the paediatric skew has reduced since 2019 (61.8%, n = 21) . These findings suggest clear spatial patterns of JEV risk and associations with demographic and ecological factors, but further studies are needed to understand drivers of JEV transmission in Sabah, Borneo.

</details>

### [Prenatal Exposure to Ambient Fine Particulate Matter and Antibiotic Dispensing for Infant Respiratory Infections: A National Birth Cohort Study](https://www.medrxiv.org/content/10.64898/2026.12.04.26369666v1)
*Akaraci, S.; Riccio, M.; Rammah, A. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369666 v1 · relevance 0.09

- **In one sentence**: A national Scottish birth cohort of 524,710 singleton births (2009–2018) reports that higher prenatal PM2.5 exposure, assigned by maternal postcode, was associated with more amoxicillin and phenoxymethylpenicillin dispensing in the first year of life.
- **In plain words**: This study asks whether breathing dirtier air while pregnant is linked to babies being given antibiotics in their first year. Researchers linked Scottish health records with air pollution estimates for each mother's home area, covering every single-birth child born in Scotland from 2009 to 2018. They found that a larger pollution level during pregnancy was associated with somewhat more antibiotic prescriptions for two common antibiotics.
- **Why it matters**: Infant antibiotic use is common and its overuse fosters resistance, so a link to air pollution is relevant to both public health and clean-air policy. The text reports associations only, so it does not show that pollution causes the extra prescriptions; the effect sizes are modest and could be affected by factors the data did not capture.
- **Background needed**: - PM2.5: tiny airborne particles, 2.5 micrometres or less across, from traffic, industry and smoke; they can be inhaled deep into the lungs.
- Prenatal exposure: exposure during pregnancy; here, annual averages were weighted by how many pregnancy months fell in each year.
- Dispensing: a medicine handed out by a pharmacy against a prescription, used here as a measure of antibiotic use.
- Amoxicillin and phenoxymethylpenicillin: common penicillin-type antibiotics.
- IQR (interquartile range): the spread of the middle half of exposure values; results are reported per one-IQR increase.
- aOR / aIRR: adjusted odds ratio (for yes/no outcomes) and adjusted incidence rate ratio (for counts of dispensings); values above 1 mean higher rates of antibiotic dispensing.
- Cohort study: following a defined group of people over time using routinely collected records. · level: intermediate

<details><summary>Original abstract</summary>

Background: Prenatal exposure to air pollution may influence respiratory health and consequent antibiotic use in infancy. Therefore, we investigated the association between prenatal fine particulate matter (PM2.) exposure and antibiotic dispensing during the first year of life. Methods: We constructed a population-based cohort through linkage of administrative health and environmental datasets, including all singleton children born in Scotland between 2009-2018. Annual mean PM2.5 levels were assigned to the maternal postcode at delivery and weighted by the number of pregnancy months falling within each year. Logistic and negative binomial regression models were used to estimate associations of exposure with amoxicillin and phenoxymethylpenicillin dispensing. Results: The final analytical cohort comprised 524,710 births. Per 1-IQR increase in PM2., the aORs and aIRRs were 1.13 (95% CI: 1.12-1.14) and 1.11 (95% CI: 1.10-1.12) for amoxicillin, and 1.17 (95% CI: 1.13-1.21) and 1.19 (95% CI: 1.14-1.23) for phenoxymethylpenicillin, respectively. Conclusions: We found that prenatal PM2. exposure was associated with increased dispensing of both antibiotics, underscoring the benefits of reducing PM2. exposure for limiting antibiotic use in early life, as well as for promoting respiratory health.

</details>

## Infectious diseases

### [Synchronized Return of Respiratory Virus Seasonality Across Four Climatically Distinct U.S. Military Communities, 2022 to 2026](https://www.medrxiv.org/content/10.64898/2026.12.04.26369700v1)
*MacArthur, J. l.; Dombach, J. L.; Min, M. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.04.26369700 v1 · relevance 0.06

- **In one sentence**: A retrospective analysis of 319,754 molecular respiratory tests from four U.S. Army medical centers (Hawaii, Washington, Texas, North Carolina; March 2022 to February 2026) examines whether seasonal patterns of SARS-CoV-2, influenza A, RSV and rhinovirus/enterovirus have returned to pre-pandemic timing across climates.</one_liner>
<parameter name="plain">After the COVID-19 pandemic upset the usual yearly rhythm of colds, flu and other respiratory viruses, this study asks whether that rhythm has come back in different climates. Researchers looked at lab test results from four Army hospitals across four years and tracked how often each virus tested positive by month. They report that the sites moved together in timing, though the timing of RSV was still shifting later toward its older winter peak.
- **Why it matters**: Knowing when these viruses peak helps hospitals plan staffing and vaccination timing. The study is limited to one military health system with a specific population, so its findings may not apply directly to the general public; the text does not say how far the patterns generalize.
- **Background needed**: - Positivity rate: the share of tests that come back positive for a given virus in a given month.
- RSV (respiratory syncytial virus): a common virus that causes colds and can cause serious illness in infants and young children.
- Influenza A: a strain family of the flu virus.
- Rhinovirus/enterovirus: common viruses behind many colds.
- Seasonality: the regular yearly rise and fall of a disease.
- Correlation (r): a number from -1 to 1 showing how closely two sets of monthly numbers move together; higher means more closely in step.
- Syndromic panel: a multi-virus test that checks for several pathogens at once; coinfection means more than one virus detected in the same person.
- Pre-pandemic baseline: the usual pattern seen before 2020, used as the reference point. · level: intermediate

<details><summary>Original abstract</summary>

The COVID-19 pandemic disrupted the seasonality of respiratory viruses, and it is unclear whether pre-pandemic patterns have returned uniformly across climates. We analyzed 319,754 molecular respiratory tests from four U.S. Army medical centers in Hawaii, Washington, Texas and North Carolina (March 2022 to February 2026) and calculated monthly positivity for each pathogen among tests that reported it. Respiratory syncytial virus (RSV) positivity peaked in October 2022 at all four sites, then shifted later, reaching December by 2024-25 and December to February in 2025-26. Influenza A peaked in November 2022 and in December or January thereafter. SARS-CoV-2 peaked each summer, in July or August, at 24% to 28% positivity. Monthly positivity was correlated across all sites for SARS-CoV-2 (r = 0.63-0.94), influenza A (r = 0.61-0.86) and RSV (r = 0.69-0.92), including tropical Honolulu, but less so for rhinovirus/enterovirus (r = 0.29-0.59), which peaked each September. Influenza A peaked in the same month in all age groups in three of four seasons, whereas after 2022 RSV peaked in children aged 5 years or younger 1 to 2 months before adults. Influenza A positivity was higher in colder, drier months and rhinovirus/enterovirus positivity when schools were in session; air arrivals were not associated with higher positivity. Coinfections were found in 18.2% of syndromic panels from children aged 5 years or younger and varied little by season, but the viruses involved followed the seasons. Respiratory virus seasonality has returned in step across climatically distinct communities, with RSV timing still moving back toward its pre-pandemic winter peak.

</details>

### [Discovery of Cell-Intrinsic Regulators of Epstein-Barr Virus Infection via Targeted CRISPR Screening](https://www.medrxiv.org/content/10.64898/2026.12.03.26368792v1)
*Reinoso-Vizcaino, N. M.; Lim, J. Q.; Grabowski, J. C. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.03.26368792 v1 · relevance 0.04

- **In one sentence**: A Cas9-based CRISPR knockout screen in primary human B cells identifies host factors that promote or restrict Epstein-Barr virus (EBV)-driven B-cell outgrowth, and shows that free, unconjugated ISG15 with USP18 dampens type I interferon amplification to shape EBV susceptibility.
- **In plain words**: Epstein-Barr virus infects most people and lives in their B cells, a type of immune cell, and it can drive those cells to multiply and sometimes cause cancer. This study used a gene-editing screen to switch off genes one at a time in human B cells and see which ones help or hinder the virus taking over the cells. It found 11 genes that help the virus and 35 that limit it, and it singled out a small protein called ISG15 as important for the early stages of infection.
- **Why it matters**: The work looks at what controls EBV inside the infected cell itself, not only the wider immune system, which the authors say is less well understood. The authors also report rare inherited variants in UBA7, an enzyme needed to attach ISG15, in patients with severe EBV-associated disease, which suggests a possible link to risk; the text does not establish how strong that link is.
- **Background needed**: - EBV is a common herpesvirus that infects B cells and is linked to several cancers and, more recently, multiple sclerosis.
- B cells are immune cells that make antibodies; EBV can push them to grow without limit ("outgrowth" or transformation).
- CRISPR-Cas9 is a gene-editing tool; a "screen" knocks out many genes in parallel to see which ones change an outcome.
- Restriction factors are host proteins that limit a virus; host factors are those a virus needs.
- Type I interferons are immune signalling molecules that alert cells to viruses; ISG15 is a small protein that can tag other proteins, and USP18 removes that tag and also acts as a brake on interferon signalling.
- Inborn errors of immunity are inherited genetic faults that weaken immune defences. · level: research-level

<details><summary>Original abstract</summary>

Epstein-Barr Virus (EBV) is a ubiquitous B-lymphotropic human herpesvirus linked to numerous malignancies and, more recently, multiple sclerosis. Human genetic variation leading to inborn errors of immunity has explained cell-extrinsic control of EBV infection in vivo. However, cell-intrinsic control of EBV remains incompletely understood. Here, employing a Cas9-ribonucleoprotein-based screen in primary B cells, we identified 11 new host factors that promote and 35 that restrict EBV-driven outgrowth. Restriction factors included BCR signaling regulators such as the phosphatases DUSP2 and PTEN that limit transformation. Notably, the ubiquitin-like modifier ISG15 was critical for early EBV-driven B-cell outgrowth. Mechanistically, free, unconjugated ISG15 together with USP18 suppresses type I IFN signaling amplification, determining EBV susceptibility. Finally, we identified rare, deleterious germ-line variants in UBA7, the ISG15 E1 enzyme, in patients with severe EBV-associated diseases, suggesting that ISG15 homeostasis may represent a risk factor for inadequate EBV control.

</details>

## Public and global health

### [Evaluating the cost-effectiveness of CarePak, a co-packaging solution for self-monitoring of blood glucose, for people living with diabetes in Tanzania](https://www.medrxiv.org/content/10.64898/2026.12.04.26369698v1)
*Mvundura, M.; Wood, S.; Robi, G. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.04.26369698 v1 · relevance 0.10

- **In one sentence**: A health-system cost-effectiveness analysis, using modelled complication risk reductions from a Tanzanian pilot, of CarePak, a co-packaged set of blood glucose self-testing supplies, for people with type 1 and type 2 diabetes.
- **In plain words**: People with diabetes in poorer countries often struggle to get the supplies needed to check their own blood sugar. This paper asks whether CarePak, a bundle that packages those supplies together to keep them reliably available, is worth its cost in Tanzania. The authors estimated the cost per year of healthy life saved, and found it was reasonable for people with type 1 diabetes but not for those with type 2.
- **Why it matters**: It gives a concrete cost figure that could inform whether such supply programmes are included in publicly funded health packages in low-income settings. The results depend heavily on model assumptions and on the price of CarePak, which the text says mattered most, so they are best read as a estimate rather than a firm verdict.
- **Background needed**: - Type 1 diabetes: the body makes little or no insulin; type 2: the body does not use insulin well. Both require blood sugar monitoring.
- Self-monitoring of blood glucose: patients test their own blood sugar, usually with a meter and test strips.
- Co-packaging: supplies such as strips, lancets and similar items are bundled together and delivered as one unit.
- Cost-effectiveness analysis: compares the cost of an intervention with the health it produces, here measured in disability-adjusted life years (DALYs) averted, one DALY being one lost year of healthy life.
- Incremental cost per DALY averted: extra cost divided by extra healthy years gained compared with no intervention. Judged against a threshold, often based on a country's per-person GDP.
- Health system perspective, one-year time horizon: costs and effects are counted from the health system's view over one year.
- Sensitivity analysis: testing how results change when key inputs are varied. · level: intermediate

<details><summary>Original abstract</summary>

People living with type 1 or type 2 diabetes mellitus in low- and middle-income countries have limited access to supplies for self-monitoring of blood glucose. A co-packaging solution called CarePak was developed to provide consistent access to these supplies. We evaluated the cost-effectiveness of CarePak using data from Tanzania. We leveraged health impact models to predict risk reductions for diabetes-related complications from improved glucose levels due to self-monitoring of blood glucose with CarePak versus no CarePak. Data on glucose levels were obtained from a health impact trial conducted as part of the CarePak pilot in Tanzania. The health impact estimates were combined with costing data from the pilot and data from the literature. We evaluated various CarePak pricing, including study procurement prices. The cost-effectiveness analysis was done from a health system perspective, with a one-year time horizon and 2024 as the reference year. We calculated the incremental cost per disability-adjusted life year averted. Sensitivity analyses were done to evaluate the impact of changes in inputs on the model outputs. Cost-effectiveness thresholds were based on increments of the Tanzania per capita gross domestic product in 2024. Our analysis found that among CarePak users with type 1 diabetes mellitus, the incremental cost per disability-adjusted life year averted was US$558, making it cost-effective at study procurement prices. Among those with type 2 diabetes mellitus, the cost per disability-adjusted life year averted was US$5,886, making it not cost-effective. Sensitivity analyses showed that the cost of CarePak had the largest impact on the results. Co-packaging solutions such as CarePak can be a cost-effective solution for people with type 1 diabetes mellitus. This evidence can inform the inclusion of such interventions in health benefit packages.

</details>

### [Multidimensional health disparities by insurance status among adults in post-conflict Liberia: a cross-sectional study across four counties](https://www.medrxiv.org/content/10.64898/2026.12.04.26369656v1)
*OMISORE, O.; Wollor, B.; Agala, V. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.04.26369656 v1 · relevance 0.08

- **In one sentence**: Cross-sectional survey of 542 adults in four Liberian counties comparing insured and uninsured people on general health, disability, social participation and wellbeing, with adjustment for demographics and county.
- **In plain words**: Liberia is rolling out a national health insurance scheme after years of civil war, and this study asks whether people who have insurance fare better than those who do not. Researchers surveyed 271 insured and 271 uninsured adults in four counties in May 2026 and compared their health, daily functioning, pain and wellbeing. Uninsured adults reported more pain, more difficulty functioning and socially, and much lower wellbeing.
- **Why it matters**: The study adds survey evidence from a post-conflict country where health insurance is still new, which is relevant to how such schemes are designed. Because the design is cross-sectional (a single snapshot), it shows association only, not that insurance causes the differences.
- **Background needed**: - National health insurance (NHI): a government scheme that helps pay for health care, so people do not have to pay everything out of pocket.
- Cross-sectional study: data collected at one point in time; it can show links between factors but not cause and effect.
- Purposive sampling: participants are chosen deliberately, not randomly, so results may not represent the whole population.
- PROMIS, WHODAS 2.0, WHO-5: standardized questionnaires measuring general health and pain, disability, and wellbeing.
- Effect size (d): how far apart two group averages are, in standard-deviation units; values above about 0.8 are usually considered large.
- Cramér's V: a 0-1 measure of association strength for categorical data.
- Post-conflict reconstruction: rebuilding of health and other systems after armed conflict. · level: intermediate

<details><summary>Original abstract</summary>

Liberia is implementing a National Health Insurance (NHI) scheme amid a post-conflict reconstruction context characterized by high out-of-pocket expenditure, constrained health-system capacity, and substantial geographic inequality. Empirical evidence on how insurance coverage relates to multidimensional health outcomes in such settings remains limited. This study quantified disparities between insured and uninsured adults across four counties representing Liberia's geographic diversity. A cross-sectional survey was conducted in May 2026 in Montserrado, Margibi, Nimba, and Grand Gedeh counties. Adults aged [&ge;]18 years (n=542; 271 insured, 271 uninsured) were enrolled through stratified purposive sampling at health facilities and community sites. Outcomes were measured with the Patient-Reported Outcomes Measurement Information System (PROMIS) Global Health Scale v1.2 (general health, quality of life, pain), the World Health Organization Disability Assessment Schedule (WHODAS) 2.0 12-item version, and the World Health Organization-Five (WHO-5) Well-Being Index. Social health was measured with the WHODAS 2.0 social items and community-meeting attendance. Groups were compared using t-tests, chi-square tests, and regression models adjusted for age, sex, education, employment, and county. Compared with insured adults, uninsured adults reported more severe pain (PROMIS, d=0.81), greater difficulty on WHODAS 2.0 functioning and social items (d=1.34 to 1.65) and markedly lower wellbeing (WHO-5, d=3.39); 48.0% of uninsured adults, and no insured adult, scored below the WHO-5 screening cut-off. Community-meeting non-attendance was more common among the uninsured (V=0.42). All these differences were statistically significant (p<0.001) and essentially unchanged after adjustment for socio-demographic factors and county. Insurance non-coverage is associated with profound, geographically pervasive multidimensional health disadvantage in post-conflict Liberia. The disparities were unusually large for population health research (WHODAS item-level d=1.34 to 1.65; wellbeing d=3.39); the cross-sectional design cannot establish causation. Findings support inclusive NHI design (informal-sector enrollment pathways; integrated mental-health benefits) and prioritization of Nimba and other geographically disadvantaged counties.

</details>

## Psychiatry and neurology

### [Oral Anticoagulant With or Without Antiplatelet Therapy by Cerebrovascular Stenosis: ATIS-NVAF Trial Subgroup Analysis](https://www.medrxiv.org/content/10.64898/2026.12.04.26369722v1)
*Sawamura, S.; Shirakawa, M.; Uchida, K. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.04.26369722 v1 · relevance 0.12

- **In one sentence**: A prespecified subgroup analysis of the ATIS-NVAF trial finds that narrowed carotid or intracranial arteries did not significantly change the effect of adding antiplatelet drugs to anticoagulants in patients with stroke and atrial fibrillation.
- **In plain words**: Some people who have a stroke also have irregular heartbeat (atrial fibrillation) and narrowed arteries in the head or neck. Doctors have wondered whether giving both a blood thinner and an antiplatelet drug (which stops blood cells from clumping) helps more in these patients. This study split 316 trial participants by whether they had such narrowing and compared the two treatment approaches within each group.
- **Why it matters**: The question matters because it bears on whether narrowed arteries alone should prompt doctors to add a second drug, which also raises bleeding risk. The text reports that the narrowing did not significantly change the treatment effect, and that adding the antiplatelet drug was linked to more bleeding in the narrowed group. Because this is a subgroup analysis with only 316 patients and wide confidence intervals, it is best read as a hint rather than a firm answer.
- **Background needed**: - Ischemic stroke: a stroke caused by a blocked blood supply to the brain, usually by a clot.
- Atrial fibrillation (nonvalvular): an irregular heartbeat that can form clots in the heart; "nonvalvular" means it is not linked to heart valve disease.
- Oral anticoagulants (OACs): blood thinners taken by mouth that slow clotting.
- Antiplatelet agents: drugs that make blood cells less sticky, reducing clot formation in arteries.
- Carotid or intracranial stenosis: narrowing of the main arteries in the neck or inside the skull.
- Subgroup analysis: a look at a smaller slice of a trial's participants; findings are less certain than the main results.
- Hazard ratio (HR): a comparison of event rates over time; HR 1 means no difference, below 1 means fewer events, above 1 means more.
- Interaction P value: tests whether the effect of treatment differs between subgroups; here it was not significant. · level: research-level

<details><summary>Original abstract</summary>

Background: In patients with ischemic stroke, nonvalvular atrial fibrillation, and atherosclerotic cardiovascular disease, the presence of carotid or intracranial artery stenosis may suggest a role for adding antiplatelet therapy to oral anticoagulants (OACs). We examined whether cerebrovascular stenosis (CVS) modifies the effect of combination therapy compared with OAC monotherapy. Methods: The 316 patients from the Antithrombotic Therapy in Ischemic Stroke Patients with Nonvalvular Atrial Fibrillation and Atherothrombosis (ATIS-NVAF) trial were stratified by CVS status (+, n = 162; -, n = 154). Outcomes within each stratum were compared between combination therapy (OACs plus antiplatelet agents) and OAC monotherapy. The primary outcome was recurrent ischemic stroke; secondary outcomes included major and clinically relevant nonmajor bleeding, intracranial hemorrhage, and all-cause mortality. Results: In the CVS (+) stratum, combination therapy was not associated with a reduction in recurrent ischemic stroke (adjusted hazard ratio [HR], 1.04; 95% confidence interval [CI], 0.39-2.78; P = 0.94) but was associated with an increased bleeding risk (adjusted HR, 3.82; 95% CI, 1.37-10.6; P = 0.01). In the CVS (-) stratum, no significant difference was observed in stroke recurrence (adjusted HR, 0.42; 95% CI, 0.13-1.41; P = 0.16) or bleeding (adjusted HR, 1.61; 95% CI, 0.64-4.05; P = 0.31). No significant interaction was detected between CVS status and treatment effect for either outcome (P for interaction = 0.27 for both). The number of intracranial hemorrhage events was small in both strata. All-cause mortality did not differ between the treatment groups within each stratum. Conclusions: In this prespecified subgroup analysis of the ATIS-NVAF trial, CVS did not significantly modify the effect of combination therapy on recurrent ischemic stroke or bleeding. These findings do not support the routine addition of antiplatelet therapy to OAC on the basis of CVS alone.

</details>

### [Loneliness and White Matter Hyperintensity Burden in Older Adults: An Ancillary Study of the ACE Trial](https://www.medrxiv.org/content/10.64898/2026.12.03.26369605v1)
*Chi, Y.; Mizuno, A.; Li, J. et al.* · `psychiatry and clinical psychology` · medRxiv doi:10.64898/2026.12.03.26369605 v1 · relevance 0.06

- **In one sentence**: In 110 non-demented older adults from the SAREA cohort (ACE ancillary study), higher self-reported loneliness was associated with greater white matter hyperintensity volume, but not with aortic stiffness, with the link significant in men and not in women (interaction not significant).
- **In plain words**: This study asks whether feeling lonely is linked to damage in the brain's small blood vessels, or to stiffness of the body's main artery, in older adults. Researchers gave 110 people in their early 70s a loneliness questionnaire, measured bright spots on brain scans that signal small-vessel damage, and measured how stiff the aorta was. Loneliness was linked to more brain white matter spots, but not to artery stiffness.
- **Why it matters**: If loneliness contributes to small-vessel brain damage, it could be a target for interventions to slow brain aging, though this cross-sectional design cannot show cause. The sex difference was seen in males only, and the test for that difference was not significant, so it needs confirmation.
- **Background needed**: - Loneliness: the feeling that one's social connections fall short of what one wants; measured here with the UCLA Loneliness Scale.
- White matter hyperintensities (WMH): bright spots on MRI brain scans in the brain's white matter, a common marker of small blood vessel disease linked to stroke and dementia risk.
- Cerebral small vessel disease: damage to the tiny vessels that supply deep brain tissue.
- Pulse wave velocity (cfPWV): a measure of how fast a pulse wave travels along the aorta; faster means stiffer arteries.
- Cross-sectional study: data collected at one point in time, so it shows association, not cause.
- Regression adjustment: statistical control for other factors such as age, blood pressure, diabetes and APOE gene status.
- Ancillary study: an extra analysis using data collected within a larger clinical trial (ACE). · level: intermediate

<details><summary>Original abstract</summary>

Loneliness is a potentially modifiable psychosocial risk factor for brain aging in late life. White matter hyperintensities (WMH) reflect cerebral small vessel disease (SVD), whereas carotid-femoral pulse wave velocity (cfPWV) reflects aortic stiffness. In this study, we investigated whether loneliness is associated with SVD, aortic stiffness, or both in older adults without dementia. We studied 110 participants (mean age 71.1, {+/-} 4.7 years, 52% male) from the Sex, Equol, and Risk of Alzheimer's study. Loneliness was assessed with the UCLA Loneliness Scale Version 3. WMH volume was quantified from T2-weighted FLAIR images using a transformer-based U-Net model, normalized to intracranial volume, and natural log-transformed; cfPWV was measured with the SphygmoCor XCEL system. Multivariable linear regression related loneliness to each outcome, adjusting for age, sex, race, BMI, education, hyperlipidemia, hypertension, diabetes, and APOE {epsilon}4 status. Higher loneliness was associated with greater WMH volume ({beta} = 0.027, 95% CI [0.004, 0.050], P = 0.021), and this persisted under full adjustment ({beta} = 0.029, 95% CI [0.006, 0.051], P = 0.012). Loneliness was not associated with cfPWV (adjusted {beta} = -0.028, 95% CI [-0.060, 0.005], P = 0.093). Sex-stratified analyses showed a significant association in males ({beta} = 0.052, P < 0.001) but not females ({beta} = 0.002, P = 0.939). The sex-by-loneliness interaction was not significant (P = 0.170). Loneliness was associated with WMH, identifying loneliness as a potential modifiable risk factor for cerebral small vessel disease. Longitudinal and interventional studies are warranted to determine whether reducing loneliness mitigates WMH progression.

</details>

## Oncology

### [Validation of the CARG chemotherapy toxicity tool in a Dutch multicenter cohort of older patients with cancer](https://www.medrxiv.org/content/10.64898/2026.12.02.26369469v1)
*van der Plas-Krijgsman, W. G.; Wolbink, J. N.; van Holstein, Y. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.02.26369469 v1 · relevance 0.03

- **In one sentence**: External validation in 154 Dutch patients aged 70 and older with solid tumors finds the US-developed CARG chemotoxicity tool showed limited calibration and poor discrimination (AUC 0.56) for predicting grade 3-5 chemotherapy toxicity.
- **In plain words**: Older people with cancer can get seriously sick from chemotherapy, and a US-built checklist-style tool was designed to predict who is at highest risk. This study tested that tool on 154 older patients in the Netherlands. The tool's predicted risks did not match well with what actually happened, and it separated patients who did and did not have severe side effects only weakly.
- **Why it matters**: Doctors may use such tools to decide how intensively to treat older patients, so whether a tool works in a new population matters for care. The authors' own conclusion is that it may not generalize to Dutch patients and needs further testing in other groups; the small sample size limits how firmly the result can be read.
- **Background needed**: - Chemotherapy is a cancer drug treatment that can cause side effects ("toxicity").
- Grade 3-5 toxicity means severe to life-threatening side effects on a 1-5 scale.
- The CARG tool is a risk score developed in the United States to predict severe chemotherapy toxicity in older adults.
- Calibration: whether predicted risks match observed rates (e.g., predicted 30% should mean about 30% of patients have the event).
- Discrimination: whether the tool ranks higher-risk patients above lower-risk ones; measured by AUC, where 0.5 is no better than chance and 1.0 is perfect.
- External validation: testing a prediction tool on a new group of patients from a different setting. · level: intermediate

<details><summary>Original abstract</summary>

Background Older patients with cancer are at risk of experiencing severe chemotherapy-related toxicity. The Cancer and Aging Research Group (CARG) toxicity tool was developed in the United States to predict grade [&ge;]3 chemotoxicity in older adults. The aim of this study was to validate the CARG toxicity tool in a Dutch cohort of older patients treated with chemotherapy. Methods Patients aged [&ge;]70 years with a solid tumor and scheduled for chemotherapy were included between December 2015 and August 2021. The predicted risk of chemotoxicity was calculated using the CARG score. Occurrence of grade 3-5 toxicity was obtained from medical charts. Calibration was evaluated by comparing observed versus predicted toxicity across risk groups and composing calibration plots. Discrimination was assessed by calculating the area under the receiver-operating curve (AUC). Results 154 patients were included with a median age of 74 years (IQR 72.0-77.0). Observed grade 3-5 toxicity rates across the low-, intermediate- and high-risk categories were 42.9%, 50.0% and 55.3%, compared with predicted risks of 30%, 52% and 83%, respectively. The Calibration plot showed deviation from the ideal line. The AUC was 0.56 (95% CI 0.47-0.65). Conclusion In this Dutch cohort of older patients with cancer, the CARG toxicity tool showed limited calibration and poor discrimination, with observed toxicity rates across risk categories differing less than predicted. These findings question its generalizability to the Dutch population and warrant further external validation.

</details>

## Health informatics and medical AI

### [Generative Large Language Models for Automated Pathology Report Error Detection](https://www.medrxiv.org/content/10.64898/2026.12.04.26369682v1)
*Liu, A.; Minkowitz, J.; Carabano, M. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.04.26369682 v1 · relevance 0.12

- **In one sentence**: Fine-tuned open large language models are compared with a fine-tuned BiomedBERT baseline for detecting four error types (laterality, interval change, negation, transcription) in surgical pathology reports, using a mixed real and synthetic dataset.
- **In plain words**: Pathology reports are the written findings doctors use to diagnose disease from tissue samples, and mistakes in them can affect records and care. This study tested whether modern language AI models can spot four kinds of mistakes, such as writing "left" when it should be "right" or missing a word that flips a negative into a positive. The fine-tuned models outperformed an older, smaller medical language model on most error types.
- **Why it matters**: Automated checks could catch report errors before they reach patient records, which is a practical quality-control goal. The results are from a constructed dataset that is partly synthetic, so how well they carry over to real hospital reports is not established by this text.
- **Background needed**: - Pathology report: a clinician's written interpretation of tissue under a microscope.
- Large language model (LLM): an AI system trained on large amounts of text to read and generate language.
- Fine-tuning: further training a pretrained model on a specific task's examples.
- BiomedBERT: an earlier, smaller language model pretrained on biomedical text, used here as the comparison baseline.
- Zero-shot vs. few-shot prompting: asking a model to do a task with no examples versus with a few examples in the prompt.
- F1 score: a 0 to 1 measure balancing missed errors and false alarms; macro F1 averages it across error types.
- Cohen's kappa: a measure of how much two reviewers agree beyond chance.
- Paired bootstrap: a statistical resampling test for whether one model's score is reliably higher than another's.
- The Cancer Genome Atlas (TCGA): a public research archive of cancer data, including pathology reports.
- Synthetic reports: artificially generated documents with deliberately inserted errors. · level: intermediate

<details><summary>Original abstract</summary>

Errors in pathology reports can compromise clinical documentation and patient care, yet automated detection of such errors remains under explored. This study developed and evaluated a large language model (LLM)-based framework for detecting four types of pathology report errors: left/right, interval change, negation and transcription errors. We constructed a dataset of 1,322 pairs of error-free and corresponding error-containing pathology reports, comprising realistic reports derived from The Cancer Genome Atlas (TCGA) and synthetic reports generated using GPT-5.6 Luna. A surgical pathologist and a pathology fellow independently reviewed 198 synthetic error-containing reports, achieving strong inter-rater agreement (Cohen's {kappa} = 0.890); both reviewers agreed with the intended error labels for 88.9% of reports. We fine-tuned four LLMs, including Qwen-3.8-27B, Gemma-3-27B, Mistral-3.1-24B, and MedGemma-27B, and evaluated against a fine-tuned BiomedBERT baseline under zero-shot prompting. In the zero-shot evaluation, Mistral 3.1-24B achieved the highest macro F1 score (0.920), followed by Qwen-3.8-27B (0.911), MedGemma- 27B (0.889), Gemma-3-27B (0.867), and BiomedBERT (0.788). Paired bootstrap analyses demonstrated significant improvements over BiomedBERT in detecting interval change and negation errors for all LLMs, with significant improvements in left/right error detection for three models. Few-shot prompting did not consistently improve performance, highlighting the importance of evaluating prompting strategies empirically. These findings demonstrate the potential of fine-tuned LLMs to support automated pathology report error detection.

</details>

### [A Semi-Supervised Method for Cleaning Longitudinal Electronic Scale Weight Data](https://www.medrxiv.org/content/10.64898/2026.12.04.26369708v1)
*Tian, Z.; Ross, K.; Qiu, P.* · `health informatics` · medRxiv doi:10.64898/2026.12.04.26369708 v1 · relevance 0.10

- **In one sentence**: A semi-supervised method is proposed to clean contaminated longitudinal connected e-scale weight data and recover underlying weight trajectories, evaluated on Project STAR weight maintenance trial data against several standard cleaning alternatives.
- **In plain words**: Smart bathroom scales send a steady stream of weight readings, but some readings are wrong: people may weigh themselves oddly, devices may malfunction, or someone who is not in the study may step on the scale. This paper describes a way to filter out those bad readings so that each person's true weight-over-time pattern can be recovered. The authors tested it on scale data from a weight maintenance trial and report that it kept more valid readings and gave better longitudinal model estimates than several common cleaning methods.
- **Why it matters**: Digital health devices generate very large amounts of data, and biased trajectories from dirty data can distort conclusions drawn from them, so cleaning methods matter. The text reports improvements over alternatives in one trial dataset; how well it generalizes to other devices or populations is not stated here.
- **Background needed**: - Longitudinal data: repeated measurements of the same people over time (here, daily weights).
- Electronic scale (e-scale): a connected bathroom scale that uploads readings automatically.
- Measurement error and contamination: readings that do not reflect a person's true weight, such as those from non-study users or faulty devices.
- Semi-supervised method: a technique that learns from a small set of labeled examples (known good or bad readings) together with a large set of unlabeled ones.
- Trajectory estimation: fitting a smooth curve to a person's weight over time.
- Project STAR: a weight maintenance trial whose scale data were used as the test case. · level: research-level

<details><summary>Original abstract</summary>

Dense longitudinal data streams from digital health devices provide rich information on individual trajectories, but they are often contaminated by measurement error and contaminating data sources. In connected electronic scale (e-scale) weight data, such contamination may arise from nonstandard weighing behaviors, device malfunctions, or measurements contributed by non-study individuals, leading to biased trajectory estimation. We propose a semi-supervised data-cleaning approach to recover underlying trajectories from observed longitudinal data. Using e-scale weight data from the Project STAR weight maintenance trial, we demonstrate that the proposed method improves the retention of valid observations and enhances subsequent longitudinal model estimation, compared with several representative data-cleaning alternatives.

</details>

## Econometrics and applied economics

### [Semiparametrically Efficient Difference-in-Differences Estimation with Multiple Time Points under Right Censoring](https://arxiv.org/abs/2612.07557)
*Emilie Wessel, Frank Eriksson, Helene Charlotte Wiese Rytgaard* · `stat.ME` · arXiv:2612.07557v1 · relevance 0.10

- **In one sentence**: The paper extends multi-period difference-in-differences with staggered adoption, group-time average treatment effects, and aggregations to handle right-censoring under sequential missingness at random, deriving identification, efficient influence functions, and estimators under a nonparametric model.
- **In plain words**: Difference-in-differences is a common way to judge whether a policy changed an outcome by comparing groups that were and were not affected, before and after. This paper handles a complication: when the chosen time scale gives different units different follow-up lengths, some observations are cut off early (right-censored). The authors provide methods that deal with this cutoff and say how the meaning of the summary results depends on which time scale is picked.
- **Why it matters**: Researchers often must choose a time scale, such as time since treatment or calendar time, and that choice changes what the estimates mean and whether the assumptions hold. The text suggests the methods let researchers pick a time scale that fits their question rather than one forced by data limits. The text does not report empirical results, so its practical payoff is not shown here.
- **Background needed**: - Difference-in-differences (DiD): compares the change over time in a treated group against the change in a comparison group to estimate a policy's effect.
- Staggered adoption: different units start treatment at different times.
- Group-time average treatment effect: the average effect for a group that began treatment at a given time, measured at a given later period (the Callaway and Sant'Anna 2021 framework).
- Right-censoring: outcomes are unobserved after some point, for example because follow-up ended early.
- Missingness at random: missing data can be accounted for using information that was observed.
- Efficient influence function: a tool that gives the most precise (lowest-variance) estimator achievable under a model, used for valid confidence intervals.
- Nonparametric model: makes few assumptions about the functional form of the data. · level: research-level

<details><summary>Original abstract</summary>

In this article, we provide Difference-in-Differences (DiD) methods that accommodate right-censoring under sequential missingness at random. We provide identification, efficient influence functions, and estimators under a nonparametric model, enabling valid inference. This contribution is important because DiD is a widely used causal inference design for evaluating policy interventions, and recent advances -- most notably by Callaway and Sant'Anna (2021) -- extend the classical two-period DiD to settings with multiple time periods and staggered treatment adoption, targeting group-time average treatment effects and aggregations to summarize or highlight treatment effect heterogeneity. In applied work, the choice of time scale is central: we clarify how the interpretation of aggregated estimands depends on the chosen time scale, highlighting that both identification assumptions and target parameters are inherently time-scale dependent. In many applications, scientifically appropriate time scales imply unequal follow-up lengths across units and thus induce right-censoring. By addressing right-censoring within the DiD framework, our methods allow researchers to choose time scales that better align with their scientific questions and underlying confounding structure.

</details>

### [A Scenario-Based Comparative Analysis of Forecasting Methods for Multivariate Time Series](https://arxiv.org/abs/2612.07826)
*Matteo Vezzoli, Matteo Farn\`e* · `stat.ME` · arXiv:2612.07826v1 · relevance 0.07

- **In one sentence**: A simulation-plus-application comparison of VAR, tree ensembles, support vector regression and LSTM networks for multivariate time series forecasting, scored by MSE and SMAPE on five synthetic scenarios and seven monthly Italian macro indicators.
- **In plain words**: This paper asks which forecasting tool works best for predicting several economic indicators that move together over time, such as business production and leading indicators in Italy. The authors built artificial data sets with known patterns (steady trends, seasonality, outliers, nonlinear behaviour and changing volatility) and compared a classic statistical model with several machine learning and neural network methods. They report that the classic model did well on simple, stable data, while the LSTM neural network did best where patterns were nonlinear, cyclical or volatile, including on the Italian indicators during COVID-19.
- **Why it matters**: Forecasting macroeconomic series is central to policy and business planning, and the paper tries to say when more complex tools are worth using rather than only proposing a new model. Its claims are limited to the scenarios and seven series tested, so how far they generalise to other economies or data is not established by the text.
- **Background needed**: - Multivariate time series: several measurements recorded over time that influence each other.
- VAR (Vector Autoregression): a classic econometric model that predicts each series from its own and the others' recent past values.
- Ensemble tree methods (Bagging, Random Forest, XGBoost, LightGBM, CatBoost): machine learning methods that combine many decision trees.
- Support Vector Regression: a method that fits a flexible curve with different kernel shapes (linear, polynomial, radial).
- LSTM (Long Short-Term Memory): a neural network designed to learn patterns across sequences of past values.
- MSE (mean squared error) and SMAPE (symmetric mean absolute percentage error): standard measures of how far forecasts are from actual values; lower is better.
- Simulation scenario: artificial data generated with known features so methods can be compared under controlled conditions. · level: intermediate

<details><summary>Original abstract</summary>

This study presents a comprehensive comparison of econometric, machine learning and deep learning models for multivariate time series forecasting. A unified evaluation framework is developed, combining five controlled simulation scenarios, including stationary dynamics, seasonal components, outlier contamination, higher-order dependence and heteroskedastic volatility, with an empirical application to seven monthly Italian macroeconomic indicators. The benchmark Vector Autoregression (VAR) is compared with ensemble tree methods (Bagging, Random Forest, XGBoost, LightGBM, CatBoost), Support Vector Regression with linear, polynomial and radial kernels, and Long Short-Term Memory (LSTM) networks. Forecast accuracy is assessed using the Mean Squared Error (MSE) and the Symmetric Mean Absolute Percentage Error (SMAPE). The results reveal a consistent hierarchy across environments. VAR performs strongly in linear and stationary settings, while boosting methods and Support Vector Regression show competitive performance in series dominated by sharp fluctuations or irregular behaviour. LSTM networks achieve the highest accuracy in scenarios characterised by nonlinear patterns, persistent cycles and time-varying volatility. In the empirical application, the LSTM provides the most accurate forecasts for the Business Production Balance, Composite Leading Indicator and Order Books series, successfully capturing both the COVID-19 contraction and the subsequent rebound. Overall, the study offers a structured framework for contrasting classical and modern forecasting tools and highlights the contexts in which deep recurrent architectures offer substantial advantages over econometric and machine learning benchmarks.

</details>

## Economic theory

### [Comment on "The Converse Envelope Theorem"](https://arxiv.org/abs/2612.06463)
*Shuo Li Liu* · `econ.TH` · arXiv:2612.06463v1 · relevance 0.05

- **In one sentence**: A comment on Sinander's "Converse Envelope Theorem" that gives counterexamples to one implication of its lemma, flags errors in the implementability proof and a definition, refutes a convergence result used in information selling, and proves a repaired envelope theorem for measurable profile paths.
- **In plain words**: This paper checks a published economics result about how the best choice of an agent changes as conditions change, a fact known as an envelope theorem. The author shows, with specific examples, that one direction of a converse claim in that paper is false, and that some supporting proofs and definitions contain errors. The author then states and proves a corrected version of the result and applies it to a simple case of selling information.
- **Why it matters**: It corrects a published theory result and shows which claims survive, which matters for anyone relying on the original theorem in models of mechanism design or information sales. The text does not indicate wider implications beyond these specific models.
- **Background needed**: - Envelope theorem: a rule saying how the maximum value of a choice problem changes when a parameter changes, usually written as an integral formula.
- Converse envelope theorem: the question of whether that formula, plus conditions, implies the decision rule is optimal.
- First-order condition: the calculus requirement that the derivative of payoff is zero at an optimum.
- Spence–Mirrlees condition: a single-crossing requirement that payoffs respond to type and action in a consistent direction.
- Implementability: whether a path of choices can be generated by optimal behavior under some payoff structure.
- Supremum metric: a way to measure distance between functions by their largest gap.
- Information sales with a prior of 1/2: a model where a seller sells information about a binary state, with each side equally likely a priori.
- Counterexample: a specific case showing a general claim fails. · level: research-level

<details><summary>Original abstract</summary>

Sinander's Lemma 2(ii)$\Rightarrow$(i) is false: a decision rule satisfies the outer first-order condition while the two sides of the envelope formula are $1$ and $0$. A second counterexample combines compact actions, jointly continuous payoffs, and an optimal decision rule whose deviation integrals are undefined. The stated payoff assumptions induce a supremum metric and a topology on payoff-equivalence classes. We expose errors in the implementability proof and the definition of the strict outer Spence--Mirrlees condition, and refute the convergence result used in selling information. We prove a repaired envelope theorem for measurable profile paths and continuity of preferences in binary information sales with prior $1/2$.

</details>

### [Toll and No-Toll Equilibrium in Corridor Problems with Heterogeneous Preferred Arrival Times and Endogenous Residential Location](https://arxiv.org/abs/2612.07158)
*Takara Sakai, Takashi Akamatsu, Koki Satsukawa* · `math.OC` · arXiv:2612.07158v1 · relevance 0.05

- **In one sentence**: The paper derives and compares toll and no-toll equilibria in a corridor with multiple bottlenecks, heterogeneous preferred arrival times and endogenous residential location, using a linear program with a nested one-dimensional optimal transport problem and a queue replacement principle that links the two states under a capacity-decay condition.
- **In plain words**: The paper studies rush-hour traffic on a commuter corridor where people live at different distances from the city centre, want to arrive at different preferred times, and can choose where to live. It compares two situations: one where drivers pay a congestion toll and one where they pay nothing and queues form. The authors show that the no-toll outcome can be worked out from the toll outcome, under a stated condition on how road capacity changes along the corridor.
- **Why it matters**: Congestion pricing is widely discussed as a way to reduce commuting queues, and this work offers a formal link between the priced and unpriced cases rather than treating them separately. The text reports a specific finding that the best spread of preferred arrival times differs between the two cases; its practical reach beyond the modelled setting is not shown in the summary.
- **Background needed**: - Bottleneck model: a point on a road (such as a bridge or junction) where capacity is limited, so a queue forms when too many vehicles arrive at once.
- Schedule delay cost: the cost people feel from arriving earlier or later than their preferred time.
- Toll equilibrium vs no-toll equilibrium: the stable traffic pattern when a congestion charge is set versus when there is none; in equilibrium no one can improve by switching.
- Endogenous residential location: where people live is itself determined by the model, through land rents.
- Linear program: an optimisation problem with linear costs and constraints.
- Optimal transport: a mathematical way of matching one distribution to another at minimum total cost; here it matches people to arrival times.
- Queue replacement principle: the paper's named result that queuing delays without tolls mirror the optimal toll pattern. · level: research-level

<details><summary>Original abstract</summary>

This study develops a framework that derives and compares the toll equilibrium (TE) state and the no-toll equilibrium (NE) state of a corridor network with multiple bottlenecks under heterogeneous preferred arrival times and endogenous residential location. The proposed approach derives both states semi-analytically, with the NE state expressed through the TE state. We first characterize the TE state by formulating the TE problem as a linear program that nests a one-dimensional optimal transport problem. We then construct the NE state from the TE state through the queue replacement principle (QRP), an equivalence between the queuing delay pattern in the NE state and the optimal toll pattern in the TE state. We prove the QRP when the capacities decrease toward the upstream end sufficiently fast relative to the slope of the schedule delay cost. Under this condition, the queuing delays, the arrival flows, the equilibrium costs, and the land rents of the NE state are recovered from the solution of the TE problem. As an application, we compare the staggering of preferred arrival times that minimizes the sum of the total commuting cost and the rescheduling cost between the TE and NE scenarios. We find that the optimal distribution of preferred arrival times differs between the two scenarios, because the presence of queues changes the effect of dispersing the demand on the total cost. By relating the TE state and the NE state, the proposed method provides a theoretical basis for comparing management policies between corridors with and without congestion pricing.

</details>

## Game theory and algorithmic economics

### [Beyond IDV: Mechanism Design for Matchdependent Valuations](https://arxiv.org/abs/2612.06678)
*Gagan Aggarwal, Aviad Rubinstein* · `cs.GT` · arXiv:2612.06678v1 · relevance 0.19

- **In one sentence**: Introduces Matchdependent Valuations (MDV), a model where an agent's value depends on the private signal of the specific partner it is matched with, and studies exact and approximate welfare-maximizing mechanisms and the Price of Anarchy of first-price auctions in that model.
- **In plain words**: This paper looks at auctions and markets where what you get out of a deal depends on who you are paired with, specifically on that partner's private information. Standard models assume each person's value depends on everyone's private information at once, which does not fit these one-to-one settings well. The authors define a new model for this case and study what kinds of market rules can and cannot maximize total welfare, exactly or approximately.
- **Why it matters**: Many real bilateral markets, such as matching partners or pairing buyers with sellers, may fit this structure better than existing models, so the framework could be useful there. The text does not report applications or empirical tests, so its practical reach is not established here.
- **Background needed**: - Mechanism design: designing auction or market rules so that participants reveal private information and a good outcome results.
- Private signal: information a participant holds that others cannot observe, such as their own estimate of an item's quality.
- Interdependent values: a setting where one agent's worth depends on others' private information, not only its own.
- Welfare maximization: allocating goods so that total value to all participants is as large as possible.
- Price of Anarchy: a measure of how much efficiency is lost when self-interested participants act strategically instead of cooperatively.
- First-price auction: a sealed-bid auction in which the highest bidder pays their own bid. · level: research-level

<details><summary>Original abstract</summary>

Standard models of interdependent values assume that an agent's valuation depends on the private signals of all other agents globally. However, in many modern bilateral markets, interdependence is inherently local: an agent's value depends specifically on the hidden signal of the partner they are allocated with. This paper introduces a new model called Matchdependent Valuations (MDV) to address these settings. We study mechanism design in this new model, and explore the landscape of what is (im)possible for exact and approximate welfare-maximization. We also analyze the Price of Anarchy for First-Price Auctions in this setting. Our results provide a theoretical foundation for markets where your partner is as important as whether you are allocated.

</details>

### [Decentralized Q-Learning in Markov Potential Games](https://arxiv.org/abs/2612.06568)
*Onur Unlu, Eilyan Bitar, Francesca Parise* · `cs.GT` · arXiv:2612.06568v1 · relevance 0.10

- **In one sentence**: A fully decentralized Q-learning scheme for infinite-horizon discounted Markov potential games, where players use smoothed best responses with an exploration rate tied to an online estimate of state-visitation mass, shown to converge almost surely to a set of approximate Nash equilibria.
- **In plain words**: This paper studies how several decision-makers, each acting in a shared changing environment, can learn good strategies by trial and error without knowing the rules of the game or what the others are doing. Each player keeps its own running estimates of future rewards and adjusts how much it explores based on how often each situation tends to arise. The authors prove that the strategies settle into a set of approximately stable outcomes, where no player gains much by switching alone, and test the method on a routing game against simpler learning rules.
- **Why it matters**: Many real systems, such as traffic routing or markets, involve many learners in a changing setting, so guarantees that learning converges to stable outcomes are useful. The main reported contribution is the convergence proof plus the adaptive exploration idea; the text does not show how it compares to the wider literature, so its broader significance is uncertain.
- **Background needed**: - Game theory: a Nash equilibrium is a set of strategies where no player can do better by changing only their own strategy; an approximate one allows a small gap.
- Markov game: a repeated game where the state of the world changes over time depending on the players' actions.
- Potential game: a game where one global score function tracks every player's incentive to change, which helps guarantee stable outcomes.
- Q-learning: a trial-and-error method where an agent estimates the long-run value of taking each action in each state.
- Discounted infinite horizon: the future counts, but less than the present, and the process goes on indefinitely.
- Exploration vs. exploitation: trying unfamiliar actions to learn versus using the best known action.
- Almost-sure convergence: the learning settles down with probability one. · level: research-level

<details><summary>Original abstract</summary>

We propose a fully decentralized $Q$-learning dynamic for infinite-horizon discounted Markov potential games in which agents observe the global state and their own realized payoffs, but do not know the reward functions, the transition probabilities, the potential function, or the policies and the actions of the other players. In the proposed dynamic, each player maintains a local estimate of its continuation payoff for each state and action and updates its policy through a smoothed best response. Importantly, the smoothing parameter is adjusted by using an online estimate of the aggregate discounted state-visitation mass across initial states, so that players explore more in rarely visited states while exploitation is encouraged in states that are frequently visited. We prove that the induced policy sequence converges almost surely to a set of approximate Nash equilibria of the Markov potential game, with an approximation guarantee that depends only on easily computable parameters. We illustrate the performance of the proposed learning dynamic via numerical experiments on a routing game and compare it with existing independent learning schemes based on persistent $\theta$-greedy exploration.

</details>

## Mathematical finance

### [(Convex) order restored: Gatheral conjecture in uncorrelated models](https://arxiv.org/abs/2612.07824)
*Vladimir Lucic* · `q-fin.MF` · arXiv:2612.07824v1 · relevance 0.14

- **In one sentence**: The paper studies the Gatheral conjecture (a claim that implied volatility smiles are U-shaped, and that this shape forces local volatility to be U-shaped) for uncorrelated stochastic volatility models, and gives a sufficient shape condition on the conditional expectation of variance given integrated variance.
- **In plain words**: Option prices in finance can be translated into a "volatility" curve that shows how the expected size of price swings changes with strike price. Gatheral conjectured that, under certain modelling assumptions, this curve must have a U-shape. This paper proves the conjecture holds for a class of models where the random volatility is independent of the asset's own random motion, provided a specific shape condition holds at almost every maturity.
- **Why it matters**: The result clarifies when a widely discussed shape property of option prices follows from a model's structure, which matters for calibrating and checking pricing models. The text does not say how broadly the condition applies beyond the Heston example it mentions, so its wider significance is uncertain.
- **Background needed**: - Implied volatility: the volatility value that, plugged into the standard option pricing formula, reproduces a market option price; plotted against strike it forms a "smile" or "skew".
- Log-forward moneyness: a standardised measure of how far a strike is from the forward price, on a logarithmic scale.
- U-shaped: the curve falls then rises, so it is lowest near the money and higher on both sides.
- Local volatility: a deterministic volatility function of asset price and time that reproduces the same option prices as the more complex model.
- Stochastic volatility: a model in which volatility is itself random and follows its own process.
- Uncorrelated model: the randomness driving volatility is independent of the randomness driving the asset price.
- Brownian motion: the basic continuous random walk used to model price movements.
- Integrated variance: the accumulated variance over time up to a maturity.
- Heston model and Feller condition: a standard stochastic volatility model, and a parameter inequality that keeps its variance strictly positive.
- Counterexample of Beiglböck, Friz and Sturm: an earlier example showing the conjecture does not hold in general. · level: research-level

<details><summary>Original abstract</summary>

In this work we consider the Gatheral conjecture for uncorrelated stochastic volatility models, namely the models in which the variance process is independent of the spot Brownian motion. For these models the implied volatility is U-shaped in log-forward moneyness. Somewhat surprisingly, this is not necessarily the case for the corresponding local volatility. Under mild regularity conditions, the Gatheral conjecture holds if, at almost every maturity, the local volatility slice is U-shaped for every rescaling \(\alpha V\), \(\alpha>0\). This shape condition is equivalent to \(\E[V_t\mid I_t=i]\) being nondecreasing in integrated variance \(i\) at those maturities. We illustrate the result with the Heston model under the Feller condition and shed more light on the counterexample of Beiglb\"ock, Friz and Sturm.

</details>

### [Nonlinear range accruals under time-dependent local volatility](https://arxiv.org/abs/2612.06837)
*Andrey Itkin* · `q-fin.PR` · arXiv:2612.06837v1 · relevance 0.05

- **In one sentence**: A spectral method, using eigenfunction expansions, Fourier inversion and matrix exponentials, prices nonlinear range accrual contracts under piecewise-constant time-dependent local volatility, and is reported to beat two finite-difference solvers on speed at matched accuracy.
- **In plain words**: This paper is about how to put a fair price on a financial contract that pays interest only for the days an asset's price stays inside a set band. The authors build a new numerical calculation for this, which handles a market model where volatility (how jumpy prices are) changes with both price level and time. According to the paper, the method reaches the same accuracy as two standard comparison methods but runs faster in their tests.
- **Why it matters**: Range accruals are common structured products, so faster accurate pricing could matter to practitioners who need many repeated valuations. The text reports only speed comparisons against two finite-difference solvers in the authors' own tests, so its wider reach beyond these cases is not established.
- **Background needed**: - Range accrual: a contract that pays interest on each day the underlying price lies within a corridor (band), and loses or keeps accrued payments if a barrier is hit.
- Local volatility: a model where volatility is a function of price level and time, rather than a constant.
- Finite-difference solver: a standard numerical method that approximates the pricing equation on a grid of prices and times.
- Spectral method: approximates the solution as a sum of smooth basis functions (here eigenfunctions of the diffusion operator), often more efficient for smooth problems.
- Fourier transform and inversion: a change of viewpoint to frequency space, used here to convert the accrued-time quantity and then convert back to prices.
- Matrix exponential: a way to advance a linear system forward in time in one step within each interval. · level: research-level

<details><summary>Original abstract</summary>

We develop a spectral method for pricing nonlinear range accruals under local volatility that is piecewise constant in price and time. The method computes the Fourier transform of accrued time using eigenfunctions of the diffusion operator, supplemented by functions that account for derivative discontinuities at the corridor edges. Matrix exponentials propagate the solution within each time interval, while changes of basis connect successive intervals. Fourier inversion gives prices for contracts whose accrued payments are either forfeited or retained after a barrier hit. Probability masses at zero and full accrual are evaluated separately. At matched accuracy, the method is faster than the two finite-difference solvers considered in our tests.

</details>

## Financial markets

### [Beyond classical diffusion: Do quantum walks improve the characterization of option prices?](https://arxiv.org/abs/2612.07502)
*Stijn De Backer, Jan Ryckebusch, Koen Schoors* · `q-fin.ST` · arXiv:2612.07502v1 · relevance 0.10

- **In one sentence**: The paper fits a discrete-time quantum walk model, as an alternative to classical Gaussian diffusion, to 612 option pricing curves across 49 assets, testing whether it better captures long-dated option prices.
- **In plain words**: Option prices depend on how an asset's price is expected to move over time, and the usual textbook model assumes smooth, bell-curve-style random motion. This paper asks whether a different kind of random-walk model, borrowed from quantum physics, fits real option prices better, especially for options that expire months or years away. The authors fitted both models to hundreds of real option price curves and compared them.
- **Why it matters**: Long-dated options matter for valuing and managing risk, and the standard model is rarely questioned, so a model that fits better in a sizable sample is worth noting. The link to quantum physics is mostly a modeling tool here; the text does not claim any quantum computing or physical quantum effect in markets.
- **Background needed**: - Option: a contract giving the right to buy or sell an asset at a set price by a set date; its price depends on expected future price movement.
- Time to expiration: how long until the option's contract date.
- Classical (Gaussian) diffusion: the standard model in which prices move randomly in small, bell-curve-shaped steps.
- Discrete-time quantum walk: a random-walk model, with an internal "coin" state, that comes from quantum physics but is used here as a mathematical model.
- Entanglement entropy: a measure of how strongly the parts of a quantum system are linked; the paper uses it as a diagnostic, not as evidence of physical quantum behavior.
- Model fitting: adjusting model parameters so predicted prices match observed ones, then comparing fit quality. · level: research-level

<details><summary>Original abstract</summary>

Accurate long-term option pricing is crucial for the reliable valuation and risk management of options with extended times to expiration spanning several months or years. It is commonly assumed that option prices can be modeled using classical Gaussian dynamics for the temporal evolution of the underlying asset price. In a detailed data analysis, we explore whether discrete-time quantum walks can improve the modeling of option pricing curves. To this end, the quantum walk model is fitted to 612 option pricing curves across 49 assets, with times to expiration ranging from 1 to 920 days. For times to expiration exceeding 200 days, the quantum walk model outperforms its classical counterpart in 67.72% of the analyzed cases. At shorter times to expiration, quantum walks do not provide a substantially improved framework over their classical counterpart. The increasing entropy of entanglement at longer times to expiration further suggests that the improved performance may be associated with stronger correlations between the modeled price dynamics and the internal coin dynamics. These results indicate that discrete-time quantum walks provide a promising framework for long-term option pricing and motivate further investigation of their use in financial modeling.

</details>

### [cuSpQCP and Diff-cuSpQCP: A CUDA Interior-Point Solver and Differentiable Layer for Parametric Cone Programs](https://arxiv.org/abs/2612.07035)
*Fan Zhao* · `math.OC` · arXiv:2612.07035v1 · relevance 0.04

- **In one sentence**: A GPU interior-point solver (cuSpQCP) for parametric quadratic and second-order cone programs, plus a differentiable layer (Diff-cuSpQCP) that returns gradients of a decision loss with respect to forecasts, benchmarked on an NVIDIA RTX A6000.
- **In plain words**: The paper looks at a common task in portfolio construction: repeatedly solving an optimization problem (choosing asset weights) each time the forecasts or inputs change. The authors built a solver that runs on a graphics processor and a companion tool that computes how the final decision loss changes when a forecast changes. They report speed and iteration-count comparisons against the Clarabel solver on problems with at least 1,000 assets.
- **Why it matters**: Fast re-solving and gradients through an optimizer could matter for decision-focused portfolio tuning, where forecasts are adjusted to improve the resulting decisions. The text itself reports only benchmark speed and a usability check, and explicitly says the fine-tuning result is not evidence of a robust trading edge, so practical impact is uncertain.
- **Background needed**: - Convex optimization: choosing the best decision under constraints, here a quadratic or cone-constrained program.
- Interior-point method: a solver that moves through the inside of the feasible region toward the optimum, following a "central path."
- Warm start: reusing the previous solution as a starting guess to speed up a re-solve.
- GPU (graphics processor) computing: running heavy numerical steps in parallel on specialized hardware.
- Factorization: a matrix decomposition that is the expensive core step of each solver iteration.
- Differentiable layer: an optimization step inside a learning pipeline whose gradient can be computed, so forecasts can be tuned to a decision loss.
- Clarke generalized Jacobian: a way to define a gradient for functions that are not smooth everywhere.
- Alpha: the excess return a strategy earns beyond the market; a "robust alpha" means it holds up out of sample. · level: research-level

<details><summary>Original abstract</summary>

This paper presents cuSpQCP (CUDA-based Sparse Quadratic Conic Program solver), a GPU interior-point solver for the parametric quadratic cone programs that a portfolio process re-solves as its inputs change. cuSpQCP follows the strongly monotone central-path formulation, with a predictor-corrector iteration and a kappa-explicit linearized surrogate of the Josephy-Newton scalar root; one factorization serves both steps, and the central path does not depend on the starting point. The step needs fewer iterations than Clarabel's linearized step, most visibly on the second-order cone programs; the warm-start reduces iterations on the quadratic programs, where re-solves pass the acceptance screen and beat the cold solve. Equilibration, KKT assembly, cone kernels, and the factorization can stay on the device across a rebalance in both the QP and SOCP configurations; refinement is reserved for the iterations that decide the tolerance. Diff-cuSpQCP, a differentiable layer on cuSpQCP, returns the gradient of a decision loss with respect to the forecast through a separate adjoint factorization; where the cone projection is not differentiable it returns one element of the Clarke generalized Jacobian, and a degenerate active set is resolved by the minimum-norm multiplier. For this family, the step and factorization reuse make sequential re-solves and differentiation practical. On an NVIDIA RTX A6000 at 1e-7 or tighter, cuSpQCP is the fastest solver on the quadratic and second-order cone rows from 1,000 assets that reached the tolerance, and Diff-cuSpQCP is the fastest layer on both programs. Decision-focused fine-tuning indicates that the layer is usable in a live portfolio process, though not as evidence of a robust alpha.

</details>

## Signal processing

### [RaDiGen: Radar Data Generation via Multi-Channel Conditional Diffusion](https://arxiv.org/abs/2612.07217)
*Anming Bai, Wei Ren, Huageng Liu et al.* · `cs.AR` · arXiv:2612.07217v1 · relevance 0.13

- **In one sentence**: RaDiGen generates raw complex radar data by applying a per-range-bin STFT along slow time, then training a multi-channel conditional diffusion model with a U-Net denoiser to produce all range channels jointly, followed by inverse transforms to reconstruct the complex signals.
- **In plain words**: Radar systems that sense things like human movement need large, varied sets of recordings, and collecting them is expensive. This paper proposes a way to create synthetic radar recordings on a computer, so that fewer real measurements are needed for rare situations. The method first converts the signal into a different representation, has an AI image-style generator learn to produce it under a label describing the target, and then converts the result back to raw radar form.
- **Why it matters**: Synthetic data could help train radar sensing systems for conditions that are hard or costly to measure, which the authors say is the motivation. The text reports one result, an average structural similarity score of 0.8149 on the intermediate representations for human motion data; it does not give a comparison to other methods, so how much this improves on existing approaches is unclear from the summary alone.
- **Background needed**: - Radar sends radio waves and analyzes the echoes; "raw complex radar data" holds both signal strength and phase for each sample.
- Range bins: slices of the echo by distance from the sensor. Slow time: the sequence of echoes across repeated radar pulses over time.
- Short-time Fourier transform (STFT): a method that shows how a signal's frequency content changes over time, similar to a spectrogram.
- Diffusion model: a generative AI method that learns to turn random noise into realistic data by reversing a gradual noising process.
- U-Net: a neural network architecture, common in image work, used here as the denoiser.
- SSIM (structural similarity index): a 0 to 1 score of how closely a generated image matches a reference; higher is more similar. · level: research-level

<details><summary>Original abstract</summary>

Data-driven methods for radar applications such as human sensing need data across diverse targets and environments, and the cost of collecting these data motivates research on raw complex radar data generation. Existing approaches mainly fall into two categories: direct generation of raw complex radar data and generation of intermediate representations. Direct generation involves learning the relationship between target conditions and the high-dimensional physical information in complex radar data. Intermediate representations, however, may omit information needed to reconstruct the original data. The challenge is to reduce learning task complexity while preserving as much of the physical information in the raw data as possible. To address this challenge, we propose RaDiGen, a radar data generation framework based on multi-channel conditional diffusion. The framework uses a domain transformation to facilitate learning. It also investigates the conditions for recovering data in the original signal domain. It consists of three modules: preprocessing, conditional generation, and complex radar data reconstruction. First, preprocessing applies the short-time Fourier transform (STFT) along slow time separately in each range bin to preserve range information in the intermediate representation. Then, a multi-channel conditional diffusion model with a U-Net denoiser jointly generates data for all range channels under a shared condition label. Finally, the reconstruction module uses inverse transforms to estimate complex radar data and examines the information needed for recovery. On human motion data, the generated intermediate representations achieve a mean structural similarity index (SSIM) of 0.8149. This work offers a new approach to radar data generation, with potential to supplement measured data for underrepresented target conditions.

</details>

### [A Method for Optimizing Arrangements of Minimum-Scattering Antennas](https://arxiv.org/abs/2612.07546)
*Georg Schwan, Nic Cantieni, Jaden Holborn et al.* · `eess.SP` · arXiv:2612.07546v1 · relevance 0.09

- **In one sentence**: The paper proposes a method for placing physically realizable, approximately minimum-scattering antennas (here monopoles) so that mutual coupling raises array gain across a wide range of directions, and validates it with simulations and measurements.
- **In plain words**: Devices that use several antennas can aim their signal in chosen directions, and how strongly nearby antennas interfere with each other usually limits how well they do this. The usual fix is to space the antennas half a wavelength apart to keep that interference small. This paper shows a way to arrange real antennas so that this interference can instead be used to boost the signal, and the authors built and measured such arrangements of monopole antennas.
- **Why it matters**: The claim that mutual coupling can increase array gain, beyond what ideal uncoupled antennas achieve, challenges a common design rule, so it is worth attention. The text does not say how large the gain improvement is or how the approach compares with other methods, so its practical impact is still uncertain.
- **Background needed**: - Antenna array: several antennas working together to focus signal power in a direction.
- Array gain: how much stronger the signal becomes in a chosen direction compared with a single antenna.
- Mutual coupling: electromagnetic interference between nearby antennas, normally seen as harmful.
- Half-wavelength spacing: the conventional antenna separation that keeps coupling low.
- Minimum-scattering antenna: an idealized antenna that re-radiates as little incoming energy as possible; real antennas can be approximated as such.
- Monopole antenna: a simple rod-like antenna over a ground plane.
- Full-wave electromagnetic simulation: computer modeling that solves Maxwell's equations for the full structure. · level: research-level

<details><summary>Original abstract</summary>

Equipping wireless communication and sensing systems with multiple antennas enables them to focus signal power in specific directions. The resulting improvement of the signal power in a given direction is quantified by the array gain. The array gain strongly depends on the mutual coupling between the antennas, which is commonly regarded as detrimental. In most systems, the antennas are therefore spaced half a wavelength apart to keep mutual coupling low. However, mutual coupling does not always degrade the array gain, but can also increase it. In this paper, we propose a method for arranging physically realizable antennas that can be approximated as minimum-scattering antennas to optimize the array gain over a wide range of directions. Using this method, we design and fabricate arrangements of monopole antennas that achieve a higher array gain than ideal uncoupled antennas could achieve. We validate our results with full-wave electromagnetic simulations and real-world measurements. Our results demonstrate that mutual coupling can be exploited to increase the array gain.

</details>

## Audio and speech

### [Rethinking Text-First Pretraining for Audio Language Models](https://arxiv.org/abs/2612.06721)
*Joosung Lee, Shukjae Choi, Cheonbok Park et al.* · `cs.SD` · arXiv:2612.06721v1 · relevance 0.18

- **In one sentence**: A controlled comparison finds that training a decoder-only model on text and audio jointly from scratch generally balances text and audio ability better than the common text-first approach of adding audio to an existing text model under the same total budget.
- **In plain words**: Many audio-capable AI models are built by first training a language model on text and then teaching it sound. This paper asks whether that two-step order is actually better than training on text and audio together from the start, using the same total amount of training. The authors found that joint training generally gave a better balance between text and audio performance, and that the result held in a different model design and after fine-tuning on speech question answering.
- **Why it matters**: Choosing how to split a fixed training budget affects how expensive audio-language models are to build and how well they keep their text skills. The paper suggests the timing of when each objective is introduced matters, though the findings are reported for the evaluated settings only.
- **Background needed**: - Large language model: a neural network trained to predict text, here extended to handle audio tokens (small chunks representing sound).
- Continued pretraining (CPT): starting from an already trained model and training it further on new data.
- Joint pretraining from scratch (SPT): training on text and audio together from the beginning.
- Matched budget: both methods get the same total amount of training compute and data mix, so the comparison is fair.
- Decoder-only architecture: the common transformer design that generates output one token at a time.
- Mixture-of-Experts: a model design that activates only part of its parameters for each input.
- Catastrophic interference: when learning one objective degrades another; the paper notes the two objectives can still interfere.
- Supervised fine-tuning: a final training stage on labeled examples, here speech question answering. · level: intermediate

<details><summary>Original abstract</summary>

How should a fixed pretraining budget be allocated when extending a language model from text to audio? Large Audio Language Models (LALMs) are often built by starting from a pretrained text-only language model and then adding audio tokens through continued pretraining. This text-first strategy reuses an already capable linguistic backbone, but it also commits part of the total training budget to a text-only objective before the model begins joint text--audio learning. Determining whether this sequential allocation is more effective than learning both modalities from the beginning requires a controlled comparison. We therefore compare text-first continued pretraining (CPT) with joint text--audio pretraining from scratch (SPT) under matched end-to-end training budgets. We conduct a controlled sweep over training budgets, text--audio mixture ratios, and model scales while holding the decoder-only architecture and data sources fixed across CPT and SPT. Across the evaluated settings, SPT generally achieves a better balance between text and audio performance than CPT. Because cumulative text--audio allocations are matched, the observed gap cannot be explained by the budget consumed by text replay alone. Instead, the results highlight the importance of when the text-only and audio-side objectives are introduced during training. SPT's advantage, however, does not appear to arise from simple positive cross-modal transfer, as the two objectives can still interfere. Together, these findings are consistent with the view that allowing both objectives to shape the model throughout training supports a better balance between text and audio capabilities. This trend extends to a Mixture-of-Experts architecture and a speech-generation objective, and persists after supervised fine-tuning on speech question answering.

</details>

### [Diffugue: Discrete Diffusion Language Modeling for Symbolic Music Representation and Generation](https://arxiv.org/abs/2612.06339)
*Langchu Huang, Yang Xu* · `cs.SD` · arXiv:2612.06339v1 · relevance 0.09

- **In one sentence**: Diffugue is a family of discrete diffusion language models for symbolic music, using an interleaved ABC text representation, a structure-aware BPE tokenizer, bidirectional masked pre-training on 2.5B tokens, and a new bar-hop parallel decoding scheme.
- **In plain words**: This paper builds AI models that write sheet music in a text-like notation, rather than audio. The models fill in missing parts of a score by working from the surrounding bars and the voices that are still present. The authors report that the approach works especially well for filling in a missing voice, and that their bar-hop decoding method cuts the time needed to generate music without, they say, hurting quality.
- **Why it matters**: Filling in or editing parts of a score is a practical task for composers and arrangers, and the paper argues that diffusion models suit it because they can rebuild any region from its context. The text also reports that frozen-model probing yields transferable musical representations, but the abstract gives few details, so how far this generalizes is unclear.
- **Background needed**: - Symbolic music: music written as discrete notes and rhythms (like sheet music or text notation), not raw sound.
- ABC notation: a plain-text way of writing tunes.
- Language model: a model trained to predict or fill in tokens (pieces of text or symbols).
- Diffusion model: a model that starts from corrupted or masked data and gradually restores it; discrete diffusion does this on symbols rather than continuous values.
- Bidirectional attention: the model looks at context both before and after a position at once.
- BPE tokenizer: a method that splits text into common chunks of characters, here adapted to respect musical structure.
- Infilling: generating a missing section given the material around it.
- Frozen-backbone probing: training only a small add-on classifier on top of a fixed pretrained model to test what its internal representations capture.
- Inference latency: the time it takes to produce output. · level: research-level

<details><summary>Original abstract</summary>

Symbolic music is organized through rich interactions across time and voices, making score generation fundamentally dependent on surrounding musical context. This setting is well suited to discrete diffusion language models, whose bidirectional attention and flexible generation order allow arbitrary score regions to be reconstructed from preserved context. We introduce Diffugue, a family of discrete diffusion language models for symbolic music, built on an interleaved ABC representation, a structure-aware BPE tokenizer, and bidirectional masked pre-training over 2.5B tokens. To exploit the parallelism of diffusion while preserving local musical dependencies, we further propose bar-hop decoding, which coordinates parallel updates along voice-measure structure. Experiments show that Diffugue is particularly effective for voice infilling, where the generated material can exploit both surrounding temporal context and preserved voices, while bar-hop substantially reduces inference latency without sacrificing generation quality. Frozen-backbone probing further shows that the generative diffusion objective yields transferable musical representations. Together, these results suggest a natural alignment between discrete diffusion and the structured, editable nature of symbolic music.

</details>

## Control systems

### [Fully Spiking Model Predictive Control: Solving Constrained QPs with Primal-Dual Neural Dynamics](https://arxiv.org/abs/2612.06517)
*Graeme Damberger, Chris Eliasmith* · `cs.NE` · arXiv:2612.06517v1 · relevance 0.19

- **In one sentence**: A fully spiking neural network solves the constrained quadratic program inside model predictive control using its own primal-dual dynamics, with the control trajectory compressed via a shifted Legendre basis and encoded through the Neural Engineering Framework.
- **In plain words**: Model predictive control is a common way to steer machines such as robots or drones: at each time step it solves a small optimization problem to pick the next control action. This paper builds a version that runs entirely on spiking neurons, which are brain-inspired units that communicate in brief pulses, so the optimization itself is carried out by the network rather than handed off to a conventional computer. The authors report tests on two simulated systems, a mass-spring-damper and a 3-degree-of-freedom hover system, showing closed-loop tracking and that the steady-state error falls roughly as the inverse of the number of neurons.
- **Why it matters**: Running the control optimization on low-power neuromorphic hardware could matter for embedded and battery-limited platforms where conventional processors are costly. The text supports the convergence claims only as stated in the abstract (an ideal-flow proof and an ultimate bound), and it does not show hardware deployment, so the practical payoff remains to be tested.
- **Background needed**: - Model predictive control (MPC): at each step, solve a constrained optimization to choose the next control input, then apply only the first one and repeat.
- Quadratic program (QP): an optimization with a quadratic cost and linear constraints; the constraints limit what the controller may do.
- Primal-dual flow: a continuous-time dynamical system whose state settles toward the optimum of a constrained problem, with one set of variables for the solution and another for the constraint multipliers.
- Spiking neurons: model neurons that communicate through discrete pulses rather than continuous values, as in neuromorphic chips.
- Neural Engineering Framework (NEF): a method for encoding continuous values and dynamics into groups of spiking neurons; accuracy typically improves with more neurons.
- Shifted Legendre basis: a set of standard polynomial functions used to represent the control trajectory with few coefficients.
- Ultimate bound: a guaranteed limit on how far the final error can remain from the exact optimum. · level: research-level

<details><summary>Original abstract</summary>

Model predictive control (MPC) solves a constrained optimization online at every step, a computational cost that limits its implementation on embedded and low-power platforms. Neuromorphic computing is a natural fit for this iterative and dynamic computation; however, existing neuromorphic MPC still offloads the optimization to a conventional processor. We present a fully spiking MPC in which the constrained quadratic program is solved entirely by the network's own dynamics. The control trajectory is parameterized in the shifted Legendre basis, compressing the optimization to a reduced set of coefficients. The resulting problem is solved through primal-dual flow realized fully in spiking neurons through the Neural Engineering Framework. We prove the ideal flow converges to the constrained optimum, and derive an ultimate bound relating the steady-state error to the neuron count. On both a mass-spring-damper and 3-DOF hover system, we demonstrate closed-loop tracking, convergence of the control trajectory to the optimum, and that steady-state error falls at the inverse of neuron count.

</details>

### [Formal Verification of Neural ODE for Safety Evaluation in Autonomous Vehicles](https://arxiv.org/abs/2612.06821)
*Abdelrahman Sayed Sayed* · `cs.LG` · arXiv:2612.06821v1 · relevance 0.14

- **In one sentence**: A thesis that develops fast reachability-style bounds and an automated verification tool for Neural ODE models, which prove safety properties over all small input perturbations rather than testing examples, demonstrated on a plankton-recognition vision system for an underwater vehicle.
- **In plain words**: This thesis is about checking whether AI systems used in self-driving cars, robots and underwater vehicles can be relied on, using mathematical proof rather than only testing examples. Instead of checking one camera image, the method examines many slightly altered versions of it at once and tries to prove the AI's answer never changes. The author applies this to a type of AI model whose internal information changes continuously over time, and tests a tool on an underwater vehicle that recognizes plankton, keeping only identifications it can guarantee.
- **Why it matters**: As AI makes more safety-relevant decisions, guarantees about behavior on unseen inputs matter, and this work offers one way to attach such guarantees to a specific model family. The text does not report how well the method scales or how it compares with other verification tools, so its practical reach is uncertain.
- **Background needed**: - Neural network: a learned AI model made of many weighted connections, trained on examples.
- Neural ODE: a neural network whose layers are replaced by a continuous process described by differential equations, so information flows smoothly like a physical system.
- Formal verification: using mathematics to prove a property holds for every possible input, not just tested ones.
- Reachability / range of outputs: the set of all answers a model can give when inputs vary within a allowed region.
- Adversarial perturbation: tiny changes to an input (such as pixel noise) that might flip a model's answer.
- Testing versus proof: testing samples cases; verification covers all cases in a defined region. · level: research-level

<details><summary>Original abstract</summary>

Self-driving cars, robots and underwater vehicles are increasingly making decisions using AI models. They work remarkably well, but nobody can guarantee how they react to a situation they have never encountered before, and no amount of testing could cover every case. This thesis develops mathematical tools that prove how such AI models behave, instead of only observing them on examples. Rather than checking a single camera image, they examine all its slightly altered versions at once and prove that none changes the answer. The model studied here is a recent kind of AI models in which information evolves continuously, like a physical system. The thesis provides fast ways to compute the range of answers such a model can give, and a verification tool that checks a safety requirement automatically. The tool was experimented on the vision system of an underwater vehicle in Norway that recognizes plankton in images, keeping only those whose identification it can guarantee.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 39 | 39 | 2 |
| Differential geometry | 15 | 15 | 2 |
| Partial differential equations | 48 | 48 | 2 |
| Harmonic analysis | 25 | 25 | 2 |
| Complex analysis | 10 | 10 | 2 |
| Operator algebras and spectral theory | 12 | 12 | 2 |
| Algebra | 29 | 29 | 2 |
| Representation theory | 15 | 15 | 2 |
| Number theory | 29 | 29 | 2 |
| Algebraic geometry | 27 | 27 | 2 |
| Topology | 15 | 15 | 2 |
| Dynamical systems | 22 | 22 | 2 |
| Combinatorics | 74 | 74 | 2 |
| Numerical analysis | 30 | 30 | 2 |
| Logic and foundations | 8 | 8 | 2 |
| Mathematical physics | 39 | 39 | 2 |
| Optimization and control | 43 | 43 | 2 |
| Statistics theory | 16 | 16 | 2 |
| Statistical methods and applications | 40 | 40 | 2 |
| AI industry news | 27 | 17 | 4 |
| Model architectures and training | 63 | 63 | 2 |
| Machine learning theory | 15 | 15 | 2 |
| Large language models | 45 | 45 | 2 |
| Computer vision | 188 | 188 | 2 |
| Reinforcement learning | 28 | 28 | 2 |
| AI safety and alignment | 27 | 27 | 2 |
| Interpretability | 5 | 5 | 2 |
| AI for mathematics | 8 | 8 | 2 |
| Robotics and embodied AI | 74 | 74 | 2 |
| Security and cryptography | 55 | 55 | 2 |
| Algorithms and complexity | 30 | 30 | 2 |
| Programming languages and formal methods | 21 | 21 | 2 |
| Systems and networking | 32 | 32 | 2 |
| Human-computer interaction | 22 | 22 | 2 |
| Information theory | 31 | 31 | 2 |
| High-energy theory and gravity | 88 | 88 | 2 |
| Statistical physics | 42 | 42 | 2 |
| Condensed matter | 59 | 59 | 2 |
| Particle physics | 55 | 55 | 2 |
| Nuclear physics | 22 | 21 | 2 |
| Quantum information and computing | 104 | 104 | 2 |
| Optics and atomic physics | 19 | 18 | 2 |
| Fluids and plasma | 20 | 20 | 2 |
| Biological physics | 2 | 2 | 1 |
| Climate, atmosphere and Earth | 14 | 14 | 2 |
| Cosmology | 30 | 30 | 2 |
| Galaxies | 32 | 32 | 2 |
| Exoplanets and planetary science | 22 | 22 | 2 |
| High-energy astrophysics | 29 | 29 | 2 |
| Stars and the Sun | 24 | 24 | 2 |
| Chemical physics | 24 | 24 | 2 |
| Materials science | 58 | 58 | 2 |
| Soft matter and polymers | 7 | 7 | 2 |
| AI for chemistry and materials | 30 | 30 | 2 |
| Biochemistry | 4 | 2 | 0 |
| Pharmacology and drug discovery | 4 | 3 | 1 |
| Computational and systems biology | 46 | 43 | 2 |
| Neuroscience | 25 | 23 | 2 |
| Genetics and genomics | 23 | 20 | 2 |
| Cell and molecular biology | 32 | 30 | 2 |
| Immunology and microbiology | 34 | 30 | 2 |
| Cancer biology | 14 | 10 | 2 |
| Ecology and evolution | 25 | 22 | 2 |
| Plant biology | 17 | 9 | 1 |
| Bioengineering and synthetic biology | 14 | 9 | 1 |
| Mathematical biology (arXiv) | 11 | 11 | 2 |
| Epidemiology | 20 | 15 | 2 |
| Infectious diseases | 6 | 3 | 2 |
| Public and global health | 16 | 13 | 2 |
| Psychiatry and neurology | 19 | 15 | 2 |
| Oncology | 4 | 1 | 1 |
| Health informatics and medical AI | 12 | 8 | 2 |
| Econometrics and applied economics | 9 | 9 | 2 |
| Economic theory | 6 | 6 | 2 |
| Game theory and algorithmic economics | 9 | 9 | 2 |
| Mathematical finance | 5 | 5 | 2 |
| Financial markets | 5 | 5 | 2 |
| Signal processing | 24 | 24 | 2 |
| Audio and speech | 14 | 14 | 2 |
| Control systems | 26 | 26 | 2 |

<!-- {% endraw %} -->
