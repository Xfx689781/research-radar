# Research digest · 2026-12-08
<!-- {% raw %} -->

New papers posted from about 2026-12-07 to 2026-12-08 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Twenty-Three Lectures on General Relativity](https://arxiv.org/abs/2612.06502)** (High-energy theory and gravity): These are teaching notes for a single-semester class on Einstein's theory of gravity, which describes gravity as the curving of space and time. The text given is only a short course description, so it does not say which specific topics or results the notes cover in detail.
- **[Tensor network study of the thermal Hall effect in the kagome antiferromagnet](https://arxiv.org/abs/2612.06856)** (Condensed matter): This paper studies a magnetic material modeled as spins on a kagome lattice (a pattern of corner-sharing triangles) and asks how heat flows sideways when a temperature gradient is applied across it. The authors used a numerical method that does not assume a particular ground state or particle picture to simulate this at finite temperature. They report that in the 1/3 plateau the sideways heat flow stays near the edges, while in the 1/9 plateau it spreads into the interior as the material is cooled.
- **[O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding](https://arxiv.org/abs/2612.06478)** (Computer vision): This paper is about getting an AI system to answer questions about videos by breaking the job into steps and calling small visual tools, such as ones that find and track specific objects. The authors built a system around a fairly small model and trained it in three stages to reason, choose actions, and use what the tools return. They report that it beats some larger models, including GPT-4o, on two tasks: spotting physics-violating anomalies and recognizing how people interact with objects.

## Probability

### [The convex structure of the Crisanti--Sommers formula for multi-species spin glasses](https://arxiv.org/abs/2612.07384)
*Hong-Bin Chen, Victor Issa, Jean-Christophe Mourrat* · `math.PR` · arXiv:2612.07384v1 · relevance 0.21

- **In one sentence**: The paper shows that the Crisanti–Sommers variational formula for multi-species spherical spin glasses equals the Hopf (Hamilton–Jacobi) formula after a change of variables, extends its validity to non-convex covariances, and recasts the Parisi and Crisanti–Sommers formulas as concave maximization problems with a unique maximizer.
- **In plain words**: This paper studies a mathematical model of disordered magnets, called spin glasses, where many interacting particle types are mixed together. Its central question is how to compute the long-run free energy of such systems, which the field describes with two known formulas. The authors show that one of these formulas can be rewritten as a different one, and that this rewriting lets them handle a wider class of models and prove that the optimal value is unique.
- **Why it matters**: Free-energy formulas for spin glasses are central to probability and statistical physics, and this work links two separate approaches (the physics-derived Crisanti–Sommers formula and a Hamilton–Jacobi/Hopf formula from analysis). The text does not say how far the results reach beyond spherical models, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Spin glass: a disordered magnetic system where interactions are random, so the energy landscape is complicated.
- Multi-species model: the system contains several types of spins, each with its own interaction strength.
- Free energy: a scalar summary of the system's typical behavior in the large-size limit; here it is given by a variational (optimization-based) formula.
- Parisi formula: the classic formula for the free energy of spin glasses, used for convex covariance functions.
- Crisanti–Sommers formula: an alternative variational formula from physics that is meant to cover the same models.
- Hopf / Hamilton–Jacobi formula: a formula from the theory of first-order PDEs, used as a variational representation.
- Convex vs. non-convex covariance: a property of the function describing how interaction strength depends on overlap between configurations.
- Concave optimization: maximizing a concave function, which has a unique maximizer under suitable conditions. · level: research-level

<details><summary>Original abstract</summary>

We consider mean-field multi-species spin glasses, and mostly focus on spherical models. For such models, we observe that the Crisanti--Sommers formula is equivalent, after a simple change of variables, to the Hopf formula arising from the Hamilton--Jacobi approach. Since the latter has been recently identified as the limit free energy, this shows the validity of the Crisanti--Sommers formula for all spherical models, including those with non-convex covariance functions. For convex models, this point of view also yields a transparent proof that the Crisanti--Sommers and Parisi formulas coincide. Finally, we show that the Parisi formula (for convex models) and the Crisanti--Sommers formula (for all models) can be recast as concave optimization problems, and thereby obtain the uniqueness of the maximizer.

</details>

### [Convergence of the laws of finite-time Lyapunov exponents for stochastic partial differential equations in truncated Wasserstein distances](https://arxiv.org/abs/2612.07717)
*Alexandra Blessing, Dirk Bl\"omker* · `math.PR` · arXiv:2612.07717v1 · relevance 0.21

- **In one sentence**: The paper proves that the laws (probability distributions) of finite-time Lyapunov exponents for stochastic PDEs near phase transitions converge in a truncated Wasserstein distance, using approximation by an amplitude equation and an invariant-measure argument, illustrated on a stochastic Swift-Hohenberg equation with a Hopf bifurcation.
- **In plain words**: The paper studies randomly driven pattern-forming systems that are close to a tipping point, where the behaviour of the system changes qualitatively. It looks at finite-time Lyapunov exponents, which measure how fast nearby trajectories separate over a fixed time window, and asks whether their probability distributions can be approximated by those of a simpler random equation. The authors show this approximation works under stated conditions and illustrate it on a specific example.
- **Why it matters**: Finite-time Lyapunov exponents are used to gauge sensitivity and predictability in random dynamical systems, so controlled approximations of their distributions near bifurcations may help in analysing such systems. The text does not say how far the results reach beyond the stated example, so the wider significance is uncertain.
- **Background needed**: - Stochastic PDE: a partial differential equation with random noise, describing a spatially extended system (here, pattern formation).
- Phase transition / bifurcation: a parameter value at which the qualitative behaviour of a system changes, such as the onset of oscillations (Hopf bifurcation).
- Amplitude equation: a simpler, low-dimensional random equation capturing the slow dynamics near such a transition.
- Lyapunov exponent: a rate at which nearby trajectories diverge; finite-time versions use a fixed time window.
- Wasserstein distance: a way of measuring how far apart two probability distributions are, based on the cost of moving mass between them.
- Invariant measure: a probability distribution that is preserved by the system's dynamics over time.
- Markov semigroup and contractivity: the family of operators describing how distributions evolve, and a condition under which they get closer together over time. · level: research-level

<details><summary>Original abstract</summary>

We study the approximation of the Wasserstein distance of the laws of finite-time Lyapunov exponents for stochastic partial differential equations with dissipative cubic and quadratic nonlinearities near phase transitions. Based on coming down from infinity estimates, we establish moment bounds for the approximation of the dynamics close to a transition by a stochastic differential equation called amplitude equation. We also show that every invariant measure of the rescaled SPDE has uniformly bounded moments and concentrates near the critical subspace. Under a Wasserstein contractivity assumption for the Markov semigroup of the amplitude equation, we can approximate the invariant measure of the SPDE with the one of the amplitude equation. Combining this approximation with estimates for the linearized dynamics, we prove that the laws of the finite-time Lyapunov exponents converge in a truncated Wasserstein distance. We illustrate the results for a Hopf bifurcation in the stochastic Swift-Hohenberg equation.

</details>

## Differential geometry

### [Flat left-invariant pseudo-Riemannian metrics of index 3 on nilpotent Lie groups](https://arxiv.org/abs/2612.07073)
*Sofiane Bouarroudj, Hamza El Ouali* · `math.DG` · arXiv:2612.07073v1 · relevance 0.25

- **In one sentence**: The paper studies flat left-invariant pseudo-Riemannian metrics of index 3 on simply connected nilpotent Lie groups, showing via a six-dimensional counterexample that the known "parallel central vector" property fails for index 3, and proving a weaker replacement that yields a structure theorem via three successive double extensions.
- **In plain words**: This is a pure mathematics paper about a particular family of curved-space shapes, the "flat" ones, built on groups of symmetries that can be composed in a nilpotent way. The question is how such spaces can be built up step by step from simpler pieces, and it is known how to do this for the two smallest cases of a certain sign-count (index 1 and 2). The authors show that the neat rule that works in those cases breaks for the next case (index 3) with an explicit six-dimensional example, and then prove a replacement result for index 3 that still gives a step-by-step construction.
- **Why it matters**: It closes a gap in the classification of flat metrics of each index by showing the natural generalisation of the earlier method does not carry over. The text does not say what wider applications it has; its link to other areas is not stated.
- **Background needed**: - Pseudo-Riemannian metric: a way of measuring lengths and angles in which some directions count as negative; the "index" is the number of negative directions.
- Flat metric: one with no intrinsic curvature, locally like ordinary space.
- Lie group and Lie algebra: a smooth group of symmetries and its linearised version (a vector space with a bracket).
- Nilpotent: the bracket operations eventually vanish after repeated application; such groups are "mildly" non-commutative.
- Left-invariant metric: a metric that looks the same from every point when viewed through the group's own translations.
- Center: elements that commute with everything; degenerate means the metric restricted to it has zero-length directions.
- Double extension: a algebraic construction that builds a bigger Lie algebra from a smaller one by adding two dimensions.
- Parallel vector: a direction field that stays constant as one moves along the space. · level: research-level

<details><summary>Original abstract</summary>

Flat left-invariant pseudo-Riemannian metrics of index $s$ on simply connected nilpotent Lie groups correspond to simply transitive isometric actions of nilpotent groups on the pseudo-Euclidean space $\mathbb R^{s,n-s}$. For $s=0$, Milnor showed that every nilpotent Lie group admitting a flat left-invariant Riemannian metric is abelian. For $s=1$ and $s=2$, Aubert-Medina and Boucetta-Lebzioui showed that the Lie algebras of such groups are obtained from abelian Riemannian Lie algebras by successive double extensions; the key point is that every central vector orthogonal to the center is parallel. We show, by a six-dimensional example, that this property fails for $s=3$. Nevertheless, we prove that for a non-abelian nilpotent Lie group with a flat left-invariant metric of signature $(3,n-3)$, $n\geq 6$, the center of the Lie algebra is degenerate and contains a nonzero parallel vector orthogonal to it. Consequently, these Lie algebras are obtained from abelian Riemannian Lie algebras by three successive double extensions.

</details>

### [A sharp total mean curvature inequality in $\mathbb{R}^3$](https://arxiv.org/abs/2612.06586)
*Mattia Fogagnolo, Lorenzo Mazzieri* · `math.DG` · arXiv:2612.06586v1 · relevance 0.13

- **In one sentence**: The paper proves a sharp total mean curvature inequality for every bounded open set in R^3 with smooth boundary, with equality exactly for round balls, and notes that this yields the classical Minkowski inequality for sets with mean-convex boundary.
- **In plain words**: The paper looks at solid shapes in three-dimensional space and how much the curvature of their surfaces adds up over the whole boundary. It shows that for any reasonable solid with a smooth surface, this total "bending" is at least a certain amount, and the only shapes that reach that minimum exactly are round balls.
- **Why it matters**: This sharpens a classical geometric inequality (Minkowski's) and extends it beyond the convex case, as far as the abstract states. The text does not say what further applications it has, so its wider significance is unclear from this summary alone.
- **Background needed**: - Mean curvature: at each point of a surface, a measure of how much it bends, averaged over directions.
- Total mean curvature: that bending summed over the entire surface.
- Bounded open set with smooth boundary: a solid region of finite size whose outer surface has no sharp corners or edges.
- Mean-convex boundary: a surface whose mean curvature has a consistent sign, so it bends in a uniform way.
- Minkowski inequality: a classical bound relating a surface's total mean curvature to its area, with equality for round spheres.
- Sharp inequality: one where the bound cannot be improved, and equality is attained by specific shapes (here, round balls). · level: research-level

<details><summary>Original abstract</summary>

We prove that every nonempty bounded open subset of $\mathbb{R}^3$ with smooth boundary satisfies the sharp total mean curvature inequality. Equality holds exactly for round balls. In particular, the classical Minkowski inequality holds for all such sets with mean-convex boundary.

</details>

## Partial differential equations

### [A Hamiltonian Description of Overturning Water Waves](https://arxiv.org/abs/2612.06441)
*Alan Riquier* · `physics.flu-dyn` · arXiv:2612.06441v1 · relevance 0.16

- **In one sentence**: The paper generalises the Zakharov/Craig–Sulem Hamiltonian water-wave equations to any physical dimension by parametrising the free surface, so that overturning (breaking) waves can be described, and proves equivalence with the standard formulation when no breaking occurs.
- **In plain words**: The paper is about the mathematical description of ocean surface waves, including waves that curl over and break. The standard equations work only when the surface is a simple graph, meaning it cannot fold over itself. The author builds an alternative formulation that tracks the surface as a parametrised shape, which allows overturning, and shows it matches the standard equations whenever a wave does not break.
- **Why it matters**: Breaking waves are hard to model with the usual equations, so a framework that handles them while keeping a Hamiltonian (energy-conserving, variational) structure could matter for wave theory. The text does not report numerical results or applications, so its practical reach is unclear from this abstract alone.
- **Background needed**: - Free-surface Euler equations: the equations of incompressible, inviscid fluid motion with a moving boundary (the water surface).
- Velocity potential: a scalar function whose gradient gives the fluid velocity; it exists only if the flow is irrotational (no local spinning).
- Graph of a function: a surface written as height over a horizontal position; overturning waves cannot be written this way.
- Hamiltonian structure: a formulation in which the system is governed by an energy function and paired variables, typically conserving energy.
- Variational principle: the equations arise as the stationary points of an action, with a constraint enforcing the tangential velocity.
- Lagrangian versus Eulerian description: following fluid particles versus watching fixed points in space. · level: research-level

<details><summary>Original abstract</summary>

This work supplements an unpublished article of Craig (2017). We propose a generalisation of the Water Waves equations (Zakharov (1968), Craig & Sulem (1993)) in any physical dimension where the fluid's free surface is represented using a parametrised surface, in lieu of the graph of some function. Thus, it describes possibly-overturning oceanic surface waves. This reformulation of the incompressible free-surface Euler equations makes use of the velocity potential and therefore presupposes that the initial condition is irrotational. The normal advection of the free surface is achieved in a Lagrangian manner while the tangential movement is prescribed but arbitrarily-chosen. A variational principle for breaking waves is introduced, wherein the tangential velocity is enforced via a constraint. It naturally leads to a non-degenerate Hamiltonian structure, i.e. describing both the normal and the tangential movements of the free surface. The link with the conventional Water Waves equations is emphasised by proving equivalence of both systems whenever no breaking happens.

</details>

### [From chemical reactions to the porous medium equation: A discrete-to-continuum limit via convergence of gradient systems](https://arxiv.org/abs/2612.07533)
*Georg Heinze, Alexander Mielke, Artur Stephan* · `math.AP` · arXiv:2612.07533v1 · relevance 0.14

- **In one sentence**: The paper proves that a spatial discretization of the porous medium equation on a d-dimensional torus, viewed as a chemical reaction system, converges both at the level of solutions and at the level of the underlying gradient systems, using EDP-convergence and liminf and recovery-sequence arguments built on Fehrman, Gess and Heydecker's large-deviation work.
- **In plain words**: The porous medium equation describes how a substance such as fluid or heat spreads through a material whose spreading speed depends on how much is already there. This paper approximates that smooth spreading by a model made of discrete particles that jump between sites, similar to a set of chemical reactions. It shows that as the grid gets finer, the discrete model converges to the continuous equation, not just in its solutions but also in the energy-and-dissipation structure that drives the flow.
- **Why it matters**: The result connects a classical nonlinear diffusion equation to particle and reaction models, and the convergence is established at the level of the gradient-flow structure rather than only the solutions. The text does not discuss applications beyond this mathematical link, so the wider significance is uncertain from the abstract alone.
- **Background needed**: - Porous medium equation: a diffusion equation where spreading slows or speeds depending on local density, modeling things like groundwater flow or gas in porous rock.
- Torus: a space with no edges, like a square with opposite sides glued together, used to avoid boundary effects.
- Gradient flow: evolution of a system that always moves downhill in some energy, here the Boltzmann entropy.
- Mobility and dissipation: a measure of how easily mass moves, which here is nonlinear and nonconcave.
- Spatial discretization: replacing a continuous space with a finite grid of sites.
- Chemical reaction system: a model where particles convert or move between states at rates, used here as the discrete model.
- Gamma-convergence (evolutionary): a notion of convergence for families of energy functionals and their flows; EDP convergence is the energy-dissipation version.
- liminf estimate and recovery sequence: the two standard halves of proving such convergence (a lower bound along sequences, and constructing approximating sequences that achieve it).
- Large-deviation theory: the study of unlikely random behavior in particle systems, used here as a tool. · level: research-level

<details><summary>Original abstract</summary>

We investigate the convergence of spatial discretizations for the porous medium equation (PME) on the $d$-dimensional torus. Understanding the PME as a gradient flow of the Boltzmann entropy and a dissipation mechanism incorporating a nonlinear and nonconcave mobility, we interpret its spatial discretization as a chemical reaction system. We show convergence not only on the level of solutions, but also on the level of the gradient systems governing the equations by exploiting the theory of evolutionary $\Gamma$-convergence for gradient systems in the sense of the energy-dissipation principle (EDP convergence). For this we derive the suitable liminf estimates and construct recovery sequences. The latter construction builds on recent works by Fehrman, Gess and Heydecker on large-deviation theory for interacting particle systems with nonlinear jump rates.

</details>

## Harmonic analysis

### [On some moderated strong maximal functions and BMO spaces](https://arxiv.org/abs/2612.06480)
*Galia Dafni, Laurent Moonens* · `math.FA` · arXiv:2612.06480v1 · relevance 0.27

- **In one sentence**: Introduces moderated strong maximal operators and moderated strong BMO spaces, where a weight depending on the eccentricity (shape) of the averaging rectangle is built in, and compares them with the classical versions.
- **In plain words**: This paper is about a way of measuring the typical size of a function by averaging it over rectangles, where the averages are adjusted depending on how long and thin the rectangle is. The authors define new versions of two standard tools, a maximal operator and a space of functions with bounded mean oscillation (BMO), that include this shape-dependent adjustment. They then compare these new tools with the classical ones.
- **Why it matters**: Maximal operators and BMO spaces are basic tools in harmonic analysis, used in studying how functions behave and in the theory of differential equations. The text gives only the definitions and the goal of comparison, so it is unclear from this summary how significant the comparison results are or what applications they might have.
- **Background needed**: - Averages: the mean value of a function over a region, such as a rectangle.
- Maximal operator: takes the largest such average over all rectangles containing a point.
- Strong maximal operator: uses rectangles with sides in arbitrary directions and lengths (product-type sets), not only cubes.
- Eccentricity: how elongated a rectangle is, i.e. the ratio of its longest to shortest side.
- BMO (bounded mean oscillation): functions whose averages do not vary too wildly across regions; a substitute for bounded functions with many uses.
- A "moderation factor" is a weight that changes the penalty or emphasis based on rectangle shape. · level: research-level

<details><summary>Original abstract</summary>

We here introduce moderated strong maximal operators and moderated strong BMO spaces involving a moderation factor function of the eccentricity of the rectangle on which the average is computed. We then compare those to classical maximal operators and BMO spaces.

</details>

### [Sharp $L^9$ and high-amplitude $L^8$ estimates for two-dimensional cubic Weyl sums with general coefficients](https://arxiv.org/abs/2612.07774)
*Dominique Maldague* · `math.CA` · arXiv:2612.07774v1 · relevance 0.18

- **In one sentence**: The paper proves sharp ninth-moment bounds for two-dimensional cubic Weyl sums with arbitrary complex coefficients (mixed ℓ²–ℓ^∞ control) and sharp eighth-moment bounds on the high-amplitude set, by combining the circle method with the high-low approach to Fourier decoupling.
- **In plain words**: The paper studies sums of complex waves whose frequencies are built from squares and cubes of whole numbers, a classic object in number theory and harmonic analysis. The authors bound how large these sums can get when averaged over a space of possible inputs, and they show the bounds are sharp (cannot be improved) up to small losses of size N^ε, where N is the length of the sum. The text indicates the main gain is handling general coefficients at the odd exponent nine, where earlier comparison methods do not apply.
- **Why it matters**: Sharp moment bounds for Weyl sums are central tools for questions about how integers are distributed and about the Vinogradov mean value problem, so the results are of interest to specialists in those areas. The paper also says it identifies a specific estimate that would give the full eighth-moment bound for bounded coefficients, but the text does not say how far that estimate is from being settled, so its wider significance is unclear from this text alone.
- **Background needed**: - Weyl sum: a sum of e^(2πi·(frequency)·x) over whole numbers up to N; here the frequencies involve cubes (cubic Weyl sum) in two dimensions.
- Moment estimate: a bound on the average of the sum raised to a power p (here 8 or 9) over a set of inputs; "sharp" means the bound matches the best possible size.
- Coefficients: the complex numbers weighting each term; "general" means arbitrary, not special choices.
- Circle method: a number-theory technique that splits the sum into major and minor arcs and estimates each.
- Fourier restriction / decoupling: harmonic-analysis tools that bound integrals of Fourier transforms over curved sets; the high-low method is a way of splitting frequencies into scales to apply them.
- ℓ² and ℓ^∞ norms: ways of measuring the size of a sequence of coefficients (root-sum-of-squares and largest entry).
- N^ε: a factor that is at most a small power of N for any ε>0, so the bound is sharp up to negligible losses. · level: research-level

<details><summary>Original abstract</summary>

We develop a Fourier restriction approach to cubic Weyl sums that exploits arithmetic features of the frequencies beyond their curvature. We prove sharp ninth-moment estimates for arbitrary complex coefficients, with mixed $\ell^2$--$\ell^\infty$ control, and sharp eighth-moment estimates on the high-amplitude set, with coefficients measured in $\ell^4$. The estimates are sharp in the summation length $N$, up to $C_\epsilon N^\epsilon$ factors. The proof connects the circle method with the high-low approach to Fourier decoupling, bringing Wooley's lifting argument into a Fourier restriction framework. This connection allows us to handle general coefficients at the odd exponent nine, where the usual even-moment comparison with the unweighted sum is unavailable. The high-low framework also identifies a concrete estimate that would imply the full eighth-moment bound for bounded coefficients. Partial verification of this estimate yields the high-amplitude eighth-moment result.

</details>

## Complex analysis

### [Geometric Convolution Product](https://arxiv.org/abs/2612.07845)
*Nikita Nikolaev* · `math.DG` · arXiv:2612.07845v1 · relevance 0.17

- **In one sentence**: The paper gives a geometric, coordinate-free construction of the convolution product for Riemann surfaces and holomorphic functions, built from a three-dimensional holomorphic Lie groupoid, and proves closure results for endless and uniformly endless Riemann surfaces.
- **In plain words**: The paper generalises the ordinary "convolution" operation, a way of combining two functions into a new one, from the plane to general complex surfaces (Riemann surfaces) that may wrap around in complicated ways. It builds this combination from geometric objects rather than from explicit formulas, so it does not depend on a chosen coordinate system. The authors report that the construction is symmetric and functorial but not associative, and they relate it to analytic continuation, the process of extending a function beyond its original domain.
- **Why it matters**: Convolution of functions is central in analysis, and the paper's geometric version is meant to handle functions whose domains have nontrivial topology, which matters for analytic continuation. The reported link to resurgence theory (a area of asymptotic analysis) suggests possible applications there, but the text itself does not spell out those applications, so the broader significance is not yet clear.
- **Background needed**: - Riemann surface: a one-dimensional complex manifold, a surface on which complex-analytic functions make sense.
- Holomorphic function: a complex-differentiable function on such a surface.
- Analytic continuation: extending a function's definition beyond its original region, possibly along different paths that give different results.
- Convolution product: a rule combining two functions into a third, here generalised beyond the plane.
- Lie groupoid: a geometric structure generalising groups, with many "arrows" between points rather than one group of symmetries.
- Fundamental group / first homology: standard measures of loops and holes in a surface.
- Simply connected: a space in which every loop can be shrunk to a point.
- Resurgence: a theory in asymptotic analysis studying how divergent series encode information through analytic continuation. · level: research-level

<details><summary>Original abstract</summary>

We give a geometric construction of the convolution product for Riemann surfaces and holomorphic functions, providing a global and invariant generalisation of the ordinary convolution product. A pair of Riemann surfaces $X_1, X_2$ over the complex plane determines a three-dimensional holomorphic Lie groupoid, their convolution groupoid. Choosing origins singles out the convolution curve $X_1 \ast X_2$ inside this groupoid. A pair of holomorphic functions $f, g$ determines a holomorphic groupoid cocycle, the convolution central charge, whose restriction near a distinguished point on the convolution curve recovers the ordinary convolution product $f \ast g$. This construction is functorial and symmetric but, surprisingly, not associative. Convolution with the complex plane gives the universal abelian cover. The distinguished component $(X_1 \ast X_2)^o$ is the maximal Riemann surface of simultaneous analytic continuation of the convolution products of germs of all global holomorphic functions on $X_1, X_2$. Consequently, convolution defines a commutative associative product on $\mathcal{O}(X)$ if and only if the canonical projection $(X \ast X)^o \to X$ is an isomorphism, in which case $X$ is necessarily simply connected. We describe the convolution of prescribed singularities on $X_1, X_2$ as the bifurcation locus of a canonical map to their fibre product. We prove that the classes of endless and uniformly endless Riemann surfaces are both closed under convolution, recovering and generalising classical results on endless analytic continuation in the theory of resurgence. Underlying this construction is a general theory of fibrewise first homology groupoids. We prove that both the fibrewise fundamental groupoid and the fibrewise first homology groupoid of a holomorphic family of complex curves with Stein total space are Hausdorff and holomorphically separable.

</details>

### [Structure and Sharp Growth Bounds for Convex Harmonic Mappings](https://arxiv.org/abs/2612.07351)
*Iason Efraimidis, Rodrigo Hern\'andez, Mar\'ia J. Mart\'in* · `math.CV` · arXiv:2612.07351v1 · relevance 0.09

- **In one sentence**: The paper studies the class K_H^0 of normalized, orientation-preserving harmonic maps from the unit disk onto convex domains, relates it to distinguished subclasses of convex harmonic mappings, and uses this to prove sharp growth bounds that settle a conjecture of Duren, with an independent geometric proof.
- **In plain words**: This paper looks at a family of smooth "stretching" maps that take a round disk and reshape it into a convex shape, such as a filled-in oval with no dents. The authors show these maps are linked to some special, more tightly controlled subfamilies, and use that link to find the exact limit on how fast such maps can grow. They also give a second proof of that limit based on geometry.
- **Why it matters**: The result settles an open conjecture of Duren, so it closes a specific question in the area rather than opening a broad new field. The text does not say how widely the methods apply beyond this class, so any wider significance is unclear from the abstract alone.
- **Background needed**: - Harmonic mapping: a map of the plane whose two real coordinate functions each satisfy Laplace's equation, a generalization of ordinary complex-analytic functions.
- Unit disk: the set of points within distance 1 of the origin.
- Normalized: the map sends the origin to the origin and has a fixed scaling at the origin.
- Orientation-preserving: the map does not flip the local sense of rotation.
- Convex domain: a region with no inward dents, where any segment joining two points stays inside.
- Growth bound: an upper limit on how large the map's values can get at a given distance from the origin; "sharp" means the limit cannot be improved.
- Conjecture of Duren: a proposed result by the mathematician Peter Duren that this paper proves. · level: research-level

<details><summary>Original abstract</summary>

We investigate the structure of the class $\mathcal{K}_H^0$ of normalized, orientation-preserving harmonic mappings of the unit disk onto convex domains. We establish new results that reveal unexpected connections between this class and certain distinguished subclasses of convex harmonic mappings; thus, we provide a new perspective on extremal problems in the class $\mathcal{K}_H^0$. As an application, we obtain the sharp growth bounds for $\mathcal{K}_H^0$, thereby settling a conjecture of Duren. We also give an independent geometric proof of these bounds.

</details>

## Operator algebras and spectral theory

### [Graph algebras related to Boolean-antimonotone creators](https://arxiv.org/abs/2612.07149)
*Anna Kula, Jack Spielberg, Janusz Wysocza\'nski* · `math.OA` · arXiv:2612.07149v1 · relevance 0.15

- **In one sentence**: The paper studies C*-algebras generated by creation and annihilation partial isometries on a discrete Boolean-antimonotone Fock space indexed by a partially ordered set, showing that tree-structured index sets yield algebras that are full corners of graph algebras or their extensions by the compact operators, via a simplified ultragraph construction.
- **In plain words**: This paper is about a family of algebraic objects built from "creation" and "annihilation" operators, which add and remove items in a combinatorial space of configurations. The authors look at the case where the items are organised by a partial ordering shaped like a tree. They show that the resulting algebras can be described in terms of simpler, well-understood structures called graph algebras, either directly or with a small extra piece added.
- **Why it matters**: The text suggests this gives a route to deducing many properties of these algebras by translating them into graph algebras, which are well studied. Its connection to wider work is not described in the text, so the broader significance is unclear from this summary alone.
- **Background needed**: - C*-algebra: a collection of bounded operators on a Hilbert space closed under addition, multiplication, scalar multiples and adjoints; the main object of operator algebra theory.
- Partial isometry: an operator that preserves length on part of the space and kills the rest; creation and annihilation operators are typical examples.
- Fock space: an infinite-dimensional space of states built from combinations of basic particles, used in physics and combinatorics.
- Partially ordered set: a set with a "comes before or equal to" relation that need not compare every pair; a tree is one such shape.
- Graph algebra: a C*-algebra built from a directed graph, whose structure is read off from the graph's vertices and edges.
- Corner and compact operators: a corner is a piece cut out by a projection; compact operators are the "small" operators forming an ideal inside the algebra.
- Ultragraph: a generalisation of a directed graph allowing edges to point to sets of vertices, used in the Exel-Laca framework for infinite settings. · level: research-level

<details><summary>Original abstract</summary>

We study the $C^*$-algebras generated by families of partial isometries, namely creation and anihilation operators on the discrete boolean-antimonotone Fock space, associated with a given partially-ordered index set. We show that if the index set has a tree structure the $C^*$-algebras are either isomorphic to full corners of graph algebras or to their extensions by the compact operators. This enables us to deduce many of the properties of the $C^*$-algebras in question. Our approach relies on a simplification of the ultragraph construction, which allows us to explore simultaneously both the Exel-Laca and graph algebra approaches in the case of infinite index sets.

</details>

### [Discrete spectrum, eigenvalue asymptotics and thresholds of a three-particle Schr\"odinger operator with two infinitely heavy particles on $\mathbb Z^d$](https://arxiv.org/abs/2612.07504)
*Zahriddin Muminov, Shukhrat Lakaev, Vasila Aktamova* · `math.SP` · arXiv:2612.07504v1 · relevance 0.13

- **In one sentence**: Spectral analysis of a three-particle discrete Schrödinger operator on the lattice Z^d with two infinitely heavy particles and zero-range pair interactions, giving a phase partition, eigenvalue accumulation rates, and threshold resonance results for d≥3.
- **In plain words**: The paper studies a quantum model in which one light particle moves on a grid of points and interacts with two very heavy particles that act as fixed centres. Depending on the strengths of the two attractions, the light particle can form bound states with energies that pile up toward certain special energy values. The authors sort all the possible strength combinations into six regions, describe the bound states in each, and measure how fast they crowd together.
- **Why it matters**: The text gives a fairly complete classification for this lattice model and notes that it corrects several statements in earlier papers on the same model. Its relevance beyond this specific model is not stated in the text, so broader significance is unclear.
- **Background needed**: - Discrete Schrödinger operator: a quantum energy operator for a particle hopping between lattice sites of Z^d, with Z^d the d-dimensional integer grid.
- Essential spectrum and eigenvalues: the continuous range of energies versus isolated energy levels (bound states) that sit outside it.
- Zero-range (point) interaction: a potential acting only at a single site.
- Infinitely heavy particles: treated as fixed centres, so the problem reduces to one light particle in a field of two fixed sources.
- Lattice Green function: a standard tool giving the response of the lattice to a point source; the proofs rely on its properties.
- Threshold resonance and accumulation at threshold: borderline states at the edge of the continuous spectrum, and bound states piling up toward that edge. · level: research-level

<details><summary>Original abstract</summary>

We study the discrete Schr\"odinger operator $H(K)$ of a system of three particles on the lattice $\mathbb Z^d$, two of which are infinitely heavy, interacting through zero-range pair potentials. The eigenvalue problem reduces to a family of two-centre problems for the light particle, indexed by the separation of the heavy particles. For $d\ge3$ we give an explicit partition of the plane of the light--heavy coupling constants $(\mu_1,\mu_2)$ into six sets and describe the eigenvalues of $H(K)$ in each of them. In four of these sets $H(K)$ has infinitely many eigenvalues, which accumulate at isolated points of the essential spectrum. We find the exact rate of accumulation and show that the number of eigenvalues at distance greater than $\varepsilon$ from an accumulation point grows like $|\ln\varepsilon|^d$; on the boundary of these sets the eigenvalues may instead accumulate at the threshold $0$, polynomially fast. We also show that threshold resonances occur only for $d=3,4$. The proofs rest on properties of the lattice Green function of the light particle. We also correct several statements of earlier papers on this model.

</details>

## Algebra

### [Globalization of partial Hopf actions in braided monoidal categories](https://arxiv.org/abs/2612.06807)
*Fabio Calder\'on, H\'ector Pinedo* · `math.QA` · arXiv:2612.06807v1 · relevance 0.22

- **In one sentence**: The paper proves that partial actions of a Hopf algebra on an algebra in an abelian, left closed braided monoidal category always admit a minimal, terminal enveloping action, constructed functorially inside a convolution algebra.
- **In plain words**: Mathematicians study ways that a symmetry-like structure (a Hopf algebra) can act on an algebra, but only partially, so some operations are defined only on parts of the algebra. This paper shows that any such partial action can be extended to a full action in a minimal, canonical way. The authors prove this in a much more general setting than ordinary vector spaces, where the ordering of multiplication may matter.
- **Why it matters**: The result generalizes a known theorem about partial actions over vector spaces to a wide range of settings, including graded, super and anyonic examples, which gives one argument covering many cases at once. Its connection to other areas is not spelled out in the text, so its wider relevance is unclear from this summary alone.
- **Background needed**: - Algebra: a vector space with a multiplication rule.
- Hopf algebra: an algebraic structure with compatible multiplication and comultiplication, which generalizes groups' symmetries.
- Action: a way a structure "moves" or transforms another; a partial action is defined only on some pieces.
- Enveloping action: a full action that contains the partial one; a minimal, terminal one is the most economical such extension.
- Monoidal and braided categories: a framework for multiplying objects (like tensor products) with a rule for swapping them that need not be symmetric.
- Convolution algebra: a way to multiply maps between structures.
- String diagrams: a graphical notation for calculations in these categories. · level: research-level

<details><summary>Original abstract</summary>

We prove that, in a braided monoidal category that is abelian and left closed, every partial action of a Hopf algebra $H$ on an algebra $A$ has a minimal enveloping action, which is unique up to a unique isomorphism and terminal among all enveloping actions. This enveloping action lies inside the convolution algebra $[H,A]$, and its construction is functorial. The braiding need not be symmetric, and most proofs use string diagrams. Over vector spaces this result recovers the classical globalization theorem for partial actions of Hopf algebras; graded, super and anyonic vector spaces give further examples, as do abelian groups, whose tensor product is not exact.

</details>

### [Generalized Electrical Lie Algebras and Model Wonderful Varieties](https://arxiv.org/abs/2612.07548)
*Zhenyu Zhou* · `math.RT` · arXiv:2612.07548v1 · relevance 0.21

- **In one sentence**: For each finite-dimensional complex simple Lie algebra, the paper realizes generalized electrical Lie algebras of edge type as Lie subalgebras, classifies such tuples in simply laced types, and identifies the resulting conjugate family with the model wonderful variety of the group.
- **In plain words**: This paper studies a family of special symmetry-related structures (subalgebras) inside the standard algebraic objects that describe continuous symmetries. The authors build these structures for every simple type of symmetry and show that the collection of all their conjugates forms a geometric space that matches a known object called a model wonderful variety. They also describe that space's boundary pieces and its orbits under the symmetry group.
- **Why it matters**: The text links a concrete family of Lie subalgebras to a well-known class of geometric objects (wonderful varieties), which is the kind of bridge that can matter for representation theory and algebraic geometry. The abstract does not show applications beyond these areas, so its wider significance is unclear from the text alone.
- **Background needed**: - Lie algebra: a linear-algebra object encoding continuous symmetries, here complex and simple (cannot be broken into smaller pieces).
- Simply laced type: the Lie algebras whose root diagrams are ADE-type (no double or triple bonds).
- Nilpotent orbit, minimal orbit: a special family of elements in a Lie algebra that squash to zero under repeated bracketing; the minimal one is the smallest nonzero such family.
- Subalgebra: a subset closed under the algebra's operation.
- Grassmannian Gr_N(g): the space of N-dimensional subspaces of g.
- Wonderful variety: a smooth compactification of a group-orbit with nice boundary divisors; a model wonderful variety is a canonical special case tied to a group G.
- G-orbit and boundary divisor: the sets reached by acting with G, and the lower-dimensional pieces forming the edge of the space.
- Irreducible module: a building block of representations of the Lie algebra. · level: research-level

<details><summary>Original abstract</summary>

For each finite-dimensional complex simple Lie algebra $\mathfrak g$, we realize the generalized electrical Lie algebras of edge type with arbitrary edge parameters as Lie subalgebras of $\mathfrak g$. In simply laced types, we classify ordered triangular tuples whose entries in the minimal nilpotent orbit and commute at nonadjacent vertices. The variety of such tuples is explicitly isomorphic to the product of the negative maximal unipotent group and the affine space of edge parameters. For every simply connected algebraic group $G$ whose Lie algebra is $\mathfrak g$, the conjugates of electrical Lie subalgebras constructed in this paper under $G$ form a closed subvariety of the Grassmannian $\operatorname{Gr}_N(\mathfrak g)$. This subvariety is isomorphic as a $G$-variety to the model wonderful variety of $G$. We describe its the boundary divisors and $G$-orbits. In every finite-dimensional irreducible $\mathfrak g$-module, the subspace of vectors annihilated by one of these subalgebra is one-dimensional.

</details>

## Representation theory

### [Quasicentral approximation properties for actions of unitary tensor categories](https://arxiv.org/abs/2612.07496)
*Sergio Gir\'on Pacheco, Kan Kitamura, Robert Neagu* · `math.OA` · arXiv:2612.07496v1 · relevance 0.16

- **In one sentence**: The paper introduces amenability-type conditions (including the "amplified QAP") for actions of unitary tensor categories on C*-algebras, and studies their consequences for C*-completions and classification-style results on Kirchberg algebras.
- **In plain words**: The paper studies a property that generalises the classical idea of "amenability," a notion of mathematical tameness for symmetries acting on algebras of operators. The authors check that their version agrees with known versions for group actions, quantum-group actions and related settings. They then show that this property makes certain ways of completing these algebras coincide, and that such actions on nuclear algebras can be related to nicer actions on Kirchberg algebras.
- **Why it matters**: The work extends a well-established framework to a broader setting that includes quantum symmetries, so it may matter to specialists in operator algebras and quantum groups. The abstract gives no wider applications beyond these structural results, so its reach beyond this area is unclear.
- **Background needed**: - C*-algebra: a algebra of bounded operators on a Hilbert space, used as a mathematical model for quantum systems.
- Amenability: a tameness property (originally for groups) that makes certain averaging arguments possible.
- Unitary tensor category: an abstract framework of symmetries that can be combined, generalising groups and quantum groups.
- Action: a way a symmetry structure acts on an algebra by transformations.
- Quasicentral approximation property (QAP): an approximation condition on actions that serves as an amenability-type criterion.
- Nuclear and Kirchberg algebras: well-behaved classes of C*-algebras; Kirchberg algebras are simple, purely infinite, nuclear, and are classified by K-theory.
- KK-equivalence: a notion of sameness of C*-algebras up to K-theoretic invariants, here applied to actions. · level: research-level

<details><summary>Original abstract</summary>

In this article, we introduce and study amenability type conditions for actions of unitary tensor categories on C*-algebras. We call one of these properties the amplified QAP. In particular, we show it coincides with known characterisations of amenability in various contexts such as group actions, Fell bundles, or actions of discrete quantum groups. Among many desirable properties which are reminiscent of the classical notion of amenability in C*-dynamics, we show that the amplified QAP yields that certain reduced and universal C*-completions coincide. Moreover, we prove that any action on a nuclear C*-algebra which has the amplified QAP is $KK^\mathcal{C}$-equivalent to an outer, $\mathcal{O}_\infty$-absorbing action on a Kirchberg algebra which has the amplified QAP. As a consequence, we obtain large classes of actions with the amplified QAP on Kirchberg algebras.

</details>

### [Stencil products of quivers and actions of $\ell$-complexes](https://arxiv.org/abs/2612.06895)
*Shashank Pratap Singh* · `math.QA` · arXiv:2612.06895v1 · relevance 0.13

- **In one sentence**: The paper defines a family of "stencil" products on quiver representations, classifies which stencils give unital associative products, and builds a tensor category of ℓ-complexes (for roots of unity q of order ℓ) that acts on representations of shorter directed cycles.
- **In plain words**: The paper studies a way of combining mathematical objects built from directed graphs (quivers) by gluing copies of them along a small shared pattern, called a stencil. It finds which stencils give a well-behaved, order-independent way of combining, and it shows how a twisted version of differentiation on paths, which works only on loops of arrows, leads to a structured way of combining representations when a special number q is a root of unity.
- **Why it matters**: The text gives a specific classification and a link to known objects (twisted Taft algebras), which may interest people working on quantum groups and tensor categories. The abstract alone does not show how broadly the construction applies, so its wider significance is uncertain.
- **Background needed**: - Quiver: a directed graph whose vertices and arrows define a path algebra.
- Representation: an assignment of vector spaces to vertices and linear maps to arrows.
- Tensor product / tensor category: a way of multiplying objects that is associative up to coherent isomorphism.
- Root of unity of order ℓ: a number q with q^ℓ = 1 (and no smaller power equal to 1).
- Nilpotent operator: an operator ∂ with ∂^ℓ = 0 for some power ℓ.
- Taft algebra: a small finite-dimensional Hopf algebra built from a root of unity.
- Leibniz rule: the product rule for derivatives, here adapted to a twisted setting.
- Exact module category: a category where the relevant sequences behave well under the action. · level: research-level

<details><summary>Original abstract</summary>

Given a quiver $U$ (a stencil), we define a product $G\otimes_U H$: a copy of $G$ for each map $U\to H$ and a copy of $H$ for each map $U\to G$, glued along the images of $U$. Exactly four stencils give a unital, associative product: the empty quiver, a vertex, an arrow, and a loop. Two give closed products: the vertex gives the box product, and the arrow gives what we call the incidence product. In the box product, vertex counts multiply and arrow counts obey the Leibniz rule; in the incidence product, arrow counts multiply and vertex counts obey it up to an error term from the glued endpoints. We then ask which path-algebra operators obey such a rule: a twisted derivation shortening paths by one arrow and sending a generator of the arrows to $1$ (as $d/dt$ sends $t$ to $1$) exists only on unions of directed cycles. Transposing its Leibniz rule gives a tensor product of representations of directed cycles, yielding a representation of the box product of the cycles with arrows weighted by powers of the twist scalar $q$. When $q$ is a root of unity of order $\ell$, this product preserves $\partial^\ell=0$ on the arrow operator $\partial$, so $\ell$-complexes form a tensor category. This tensor category acts on representations of shorter directed cycles, preserving exactly the relations $p(\partial^\ell)=0$ for polynomials $p$. When the shorter length divides $\ell$ and $p$ splits, the module category is exact if and only if $p$ has distinct roots. The truncated exponential of $\partial$ is multiplicative on tensor products up to one factor, which recovers known twists of Taft algebras. From an autoequivalence $T$ of an abelian category with enough projectives, an extension of the identity by $T$, and maps $P\to T^\ell P$ on projectives, we construct actions of $\ell$-complexes whose associativity is corrected by this factor.

</details>

## Number theory

### [Lang conjecture on the number of integral points for some families of elliptic curves](https://arxiv.org/abs/2612.06353)
*Camille Amoyal* · `math.NT` · arXiv:2612.06353v1 · relevance 0.35

- **In one sentence**: Applies the uniform Mordell-Lang theorem for semiabelian varieties (due to Han, Luo and Yu) to bound the number of integral points on elliptic curves, obtaining Lang-type bounds for certain families including the Legendre family.
- **In plain words**: This paper is about counting whole-number solutions to equations that define elliptic curves, which are smooth curves studied in number theory. The authors use a recent general result about how rational points behave on certain algebraic groups to limit how many such solutions can exist. For some families of curves, including the Legendre family, they get limits of the shape that a well-known conjecture of Serge Lang predicts.
- **Why it matters**: Lang's conjecture is a long-standing guiding question about how many integral points a curve can have depending on its genus and the number of points removed, so concrete bounds for specific families test and support that picture. The text does not indicate wider applications beyond these families.
- **Background needed**: - Elliptic curve: a smooth cubic curve over the rationals, with a group law on its points.
- Integral point: a point whose coordinates are both whole numbers (or integers in a ring), as opposed to rational points.
- Legendre family: a one-parameter family of elliptic curves, y^2 = x(x-1)(x-λ), with λ varying.
- Mordell-Lang conjecture: a theorem-type statement that rational points on a subvariety of a commutative algebraic group form a finite union of translates of subgroups; the "uniform" version bounds this uniformly over families.
- Semiabelian variety: a commutative algebraic group that is an extension of an abelian variety by a torus.
- Lang's conjecture: a predicted bound on integral points on curves in terms of genus and the number of punctures (missing points). · level: research-level

<details><summary>Original abstract</summary>

In this article, we apply a theorem of Han-Luo-Yu establishing the uniform Mordell-Lang conjecture for semiabelian varieties to derive bounds for the number of integral points on elliptic curves. In particular, for certain families of elliptic curves, including the Legendre family, we obtain bounds of the form predicted by Lang's conjecture.

</details>

### [On the arithmetic of integral points on elliptic curves](https://arxiv.org/abs/2612.06352)
*Camille Amoyal* · `math.NT` · arXiv:2612.06352v1 · relevance 0.33

- **In one sentence**: The paper builds arithmetic Galois closures for cubic covers of elliptic curves (with a rational 2-torsion point) by genus-two curves ramified over one point, computes Jacobian ranks of twists via explicit Chevalley-Weil descent, and uses the uniform Mordell-Lang theorem to bound integral points on Legendre and general elliptic curves.</one_liner>
<parameter name="plain">The paper is about counting "integral points" on elliptic curves, meaning solutions to certain polynomial equations in whole numbers, and asking how many such solutions there can be. The authors study a specific family of geometric objects that map onto elliptic curves, work out their symmetry structure, and calculate the sizes of certain associated algebraic groups. They then use these results to derive upper bounds on how many integral points can exist, first for Legendre curves and then for general elliptic curves.
- **Why it matters**: Bounding integral points is a classical question in Diophantine geometry, and the paper relates the bounds to two named conjectures, Lang's and Schmidt's. The text indicates that Schmidt's conjecture is proven for curves with a nontrivial rational torsion point, but it does not show how broadly the results go beyond that case, so their wider significance is uncertain from this summary alone.
- **Background needed**: - Elliptic curve: a smooth cubic curve with a group structure on its rational points, a central object in number theory.
- Integral point: a point on a curve whose coordinates are both whole numbers (integers).
- Rational point of order two (torsion point): a point with rational coordinates that returns to the origin after being added to itself twice in the curve's group law.
- Cover / ramification: a map between curves; ramification is where the map folds or branches.
- Genus: a count of "holes" in a curve; genus two is a curve with two holes.
- Jacobian: an abelian variety attached to a curve; its rank measures the size of its group of rational points.
- Galois closure: the smallest extension of the field of definition that makes a cover behave symmetrically.
- Mordell-Lang theorem: a finiteness result about rational points lying on subvarieties of groups.
- Lang's and Schmidt's conjectures: predictions bounding the number of integral points on curves in terms of genus and the number of points removed. · level: research-level

<details><summary>Original abstract</summary>

In this article, we study cubic covers of elliptic curves with a rational point of order two by genus-two curves, ramified above a single rational point. We construct their arithmetic Galois closures and determine the ranks of the Jacobians of the twists arising from an explicit version of the Chevalley-Weil descent theorem. Then, we apply the uniform Mordell-Lang theorem for curves in order to derive bounds for the number of integral points on Legendre elliptic curves, and then for a general elliptic curve. In particular, for a fixed $\epsilon > 0$, at least one of the bound predicted by Lang's conjecture and Schmidt's conjecture is satisfied, and Schmidt's conjecture holds for elliptic curves $E/K$ containing a non-trivial K-rational torsion point.

</details>

## Algebraic geometry

### [A Tropical Second Main Theorem for Hypersurfaces without Nondegeneracy](https://arxiv.org/abs/2612.06795)
*Bo Huang, Tingbin Cao* · `math.AG` · arXiv:2612.06795v1 · relevance 0.10

- **In one sentence**: The paper proves a tropical version of Shiffman's defect relation (Ru's second main theorem) for tropical holomorphic maps intersecting hypersurfaces in general position, with no nondegeneracy or growth assumptions, giving a total defect bound of n+1.
- **In plain words**: This paper works in "tropical geometry," a version of geometry where multiplication becomes addition and curves become piecewise-linear shapes. It studies how a map from a space of dimension k into n-dimensional tropical projective space meets a set of tropical hypersurfaces (the tropical analogue of curves or surfaces). The authors prove a tropical analogue of a known result from complex value distribution theory, which limits how much the map can "miss" those hypersurfaces in total.
- **Why it matters**: The result carries a known complex-analytic inequality over to the tropical setting without the extra hypotheses that earlier tropical versions needed, and it gives an explicit bound (n+1) that the authors show cannot be lowered. Its wider connections are to the tropical versions of value distribution theory; the text does not discuss applications beyond this area.
- **Background needed**: - Tropical geometry: algebra where addition is replaced by taking a minimum (or maximum) and multiplication by ordinary addition, so shapes become piecewise-linear.
- Tropical hypersurface: the tropical analogue of a zero set of a polynomial, a polyhedral complex.
- Tropical holomorphic map: a piecewise-linear map playing the role of a holomorphic (complex-differentiable) map.
- Second main theorem (Nevanlinna theory): a inequality bounding how many times a map can avoid a family of targets; Shiffman conjectured its hypersurface version and Ru proved it in the complex setting.
- Defect: a measure of how much of the target a map fails to hit, counted with multiplicity.
- General position: the hypersurfaces are in a generic arrangement so intersections are as transverse as possible.
- Tools used: multivariate resultant (an algebraic elimination quantity), support functions, and the tropical Jensen formula. · level: research-level

<details><summary>Original abstract</summary>

We prove the tropical analogue of the second main theorem for hypersurfaces, that is, of the defect relation conjectured by Shiffman and proved by Ru. More precisely, for a tropical holomorphic map $f: \mathbb{R}^k\to\mathbb{TP}^n$ intersecting tropical hypersurfaces in general position, we establish the corresponding second main theorem without any nondegeneracy hypothesis on the map and without any growth condition. We first prove a correspondence between tropical hypersurfaces in general position and complex homogeneous polynomials, then use the multivariate resultant to establish an inequality for the support functions, and finally use the tropical Jensen formula to obtain the second main theorem. As a direct corollary, the total defect of a nonconstant tropical holomorphic map is bounded above by $n+1$. We give examples that this constant cannot be lowered.

</details>

### [The geometry of a Verra fourfold through its Pfaffian cubic model](https://arxiv.org/abs/2612.06713)
*Elena Sammarco* · `math.AG` · arXiv:2612.06713v1 · relevance 0.08

- **In one sentence**: The paper gives explicit cubic-form equations for a birational map from a general Pfaffian cubic fourfold in C_{2,3} to its associated Verra fourfold, answering a question of Galluzzi and van Geemen, and uses families of rational surfaces in the Verra fourfold to give a direct geometric proof that the Verra fourfold is rational.
- **In plain words**: The paper studies two related shapes of four-dimensional algebraic varieties, defined by polynomial equations, that are believed to be linked. The authors write down explicit cubic equations that translate one shape into the other, which answers a question posed by earlier researchers. Using this translation, they find two families of rational surfaces (surfaces whose points can be described by fractions of polynomials) and use them to show directly that the second shape is rational.
- **Why it matters**: The result turns a known fact (that the Verra fourfold is rational) into an explicit geometric construction, which is the kind of concrete link that can help researchers study these objects. The text does not state wider consequences, so its importance beyond this specialist setting is unclear from the text alone.
- **Background needed**: - Fourfold: a four-dimensional algebraic variety, i.e. a solution set of polynomial equations in several variables.
- Cubic fourfold: a fourfold cut out by a single polynomial equation of degree three.
- Pfaffian cubic: a special cubic fourfold that can be written as the Pfaffian (a determinant-like expression of a skew-symmetric matrix).
- Birational map: a correspondence between two varieties that is one-to-one on dense open pieces, so they share the same underlying geometry in most places.
- Rational variety: one whose points can be parametrized by rational functions, making it "explicitly solvable" in a strong sense.
- Rational surface: a two-dimensional version of the same idea, and a rational section is a way of picking out such surfaces that map back onto the base.
- Covering involution: a symmetry that swaps pairs of points in a two-to-one correspondence. · level: research-level

<details><summary>Original abstract</summary>

We exhibit explicit cubic forms defining a birational map from a general Pfaffian cubic fourfold $X$ in $\mathcal C_{2,3}$ to its associated Verra fourfold $V_4$, answering a question of Galluzzi and van Geemen. By varying a line in the plane contained in $X$, we obtain two families of rational surfaces in $V_4$ exchanged by the covering involution. Since each of these surfaces gives a rational section of the second projection, we obtain a direct geometric proof of the rationality of $V_4$.

</details>

## Topology

### [Velo\v{c}ech: Fast computation of \v{C}ech persistent homology in high dimension](https://arxiv.org/abs/2612.07128)
*H{\aa}vard Bakke Bjerkevik, Barbara Giunti, Anna Schenfisch et al.* · `cs.CG` · arXiv:2612.07128v1 · relevance 0.18

- **In one sentence**: The paper gives an exact (not approximate) way to compute Čech persistent homology by restricting the reduction to "uncrowded" simplices whose minimum enclosing balls have empty interiors, plus further optimizations, and reports large speed-ups over prior software in ambient dimension above four.
- **In plain words**: The paper is about a costly task in topological data analysis: finding the shapes and holes in a cloud of points at many scales. Earlier methods often used approximations to make this feasible. Here the authors show how to get the exact answer by focusing only on a special subset of simplices (the building blocks of the shape), which they call "uncrowded," and they report that this runs much faster and with less memory than previous software once the data lives in more than four dimensions.</plain>
<parameter name="why">Speed matters for applying persistent homology to high-dimensional data, where exact computation has been impractical. The reported gains are the authors' own benchmark results against earlier software; the text does not say how broadly they will carry over to other datasets.
- **Background needed**: - Simplex: a point, edge, triangle, or its higher-dimensional analogue, used as a building block of a shape.
- Persistent homology: a method that tracks holes (loops, voids) in a shape as a scale parameter grows, summarized as a "barcode" of when each hole appears and disappears.
- Čech filtration: a family of shapes built by covering each data point with a ball of growing radius and recording where balls overlap.
- Minimum enclosing ball: the smallest ball containing a given simplex's vertices.
- Ambient dimension: the number of coordinates each data point has.
- Reduction: the matrix-elimination step that extracts the barcode from the simplices. · level: research-level

<details><summary>Original abstract</summary>

Computing the persistent homology of a \v{C}ech filtration is an infamously expensive task. A common approach to this problem is to identify a subfiltration whose persistence approximates the true solution. Here, we instead take an exact approach and show that the \v{C}ech persistence barcode corresponds bijectively to a pairing of the set of simplices whose minimum enclosing balls have empty interiors, which we call uncrowded simplices. Identifying these simplices and using only them in the reduction, together with other optimization and geometrical tricks, provides a considerable speed-up in computation. We tested running time and memory usage against previous software, finding that as soon as the ambient dimension is greater than four, our method is more efficient on all fronts, usually by two orders of magnitude.

</details>

### [Family Seiberg-Witten invariant and Symplectic mapping class group on 4-manifolds with concave boundaries](https://arxiv.org/abs/2612.06671)
*Yi Du* · `math.GT` · arXiv:2612.06671v1 · relevance 0.12

- **In one sentence**: Using family Seiberg-Witten theory, the paper shows that boundary Dehn twists on the complement of a (-2)-symplectic sphere in a closed symplectic 4-manifold have infinite order in the relative symplectic mapping class group but finite order in the relative smooth mapping class group, for a broad family of concave-boundary examples.
- **In plain words**: This paper is about shapes in four-dimensional space that carry a symplectic structure, a geometric rule that governs areas and volumes. The authors look at a standard "twisting" motion applied at the edge of a piece cut out around a special smooth sphere inside such a shape. They find many examples where repeating this twist never returns to the start if you respect the symplectic rules, yet it does return to the start after finitely many repeats if you only respect the ordinary smooth shape.
- **Why it matters**: It shows a difference between the symplectic and smooth ways of classifying deformations of 4-manifolds, a question where gauge-theory tools such as Seiberg-Witten invariants have been especially useful. The text does not say what broader consequences follow, so the wider impact is uncertain from this excerpt alone.
- **Background needed**: - A 4-manifold is a four-dimensional smooth shape; a symplectic structure is an extra geometric form that measures area in pairs of directions.
- A symplectic sphere of self-intersection -2 is a sphere embedded in such a shape, with a specific negative "self-intersection" number that measures how it sits in the space.
- A Dehn twist is a motion that cuts along a curve, twists one side a full turn, and glues back; it is a basic symmetry tool in topology.
- A mapping class group collects the distinct ways a shape can be mapped onto itself, up to continuous deformation; "relative" means the boundary is held fixed.
- Order of an element: the smallest number of repetitions that returns to the start; infinite order means it never does.
- Seiberg-Witten theory is a gauge-theoretic invariant from physics-inspired equations that distinguishes smooth 4-manifolds; "family" means it is applied to a continuous family of such structures.
- Concave boundary: the boundary of the piece is shaped so the symplectic form points inward in a specific way. · level: research-level

<details><summary>Original abstract</summary>

Let $(M,\omega)$ be a closed symplectic $4$-manifold and let $C\subset M$ be a symplectic sphere of self-intersection $-2$. We study the boundary Dehn twists on the complement of a tubular neighborhood of $C$ in $(M,\omega)$. Using family Seiberg-Witten theory, we get a wide variety of symplectic $4$-manifolds with concave boundaries such that the boundary Dehn twist has infinite order in the relative symplectic mapping class group but finite order in the relative smooth mapping class group.

</details>

## Dynamical systems

### [Random Attractors and Synchronization for Singular SPDEs](https://arxiv.org/abs/2612.07482)
*Alexandra Blessing Neam\c{t}u, Mazyar Ghani Varzaneh* · `math.PR` · arXiv:2612.07482v1 · relevance 0.10

- **In one sentence**: The paper builds random dynamical systems for singular stochastic PDEs with nonlinear multiplicative noise (the generalised parabolic Anderson model and the massive dynamical sine-Gordon equation), proves existence of compact random pullback attractors when the drift parameter μ is negative, and studies synchronization of solutions for sufficiently negative μ and for every μ<0 in the white-noise case H=1/2.
- **In plain words**: The paper studies long-term behaviour of certain randomly driven wave and diffusion equations, where the noise is so rough that the equations need special tools to even make sense. The authors show that, when a damping-type parameter is negative, solutions settle into a compact set of possible long-run behaviours, called a random attractor. For sufficiently negative values, they also show that solutions started from different initial states come together over time, which they call synchronization.
- **Why it matters**: It extends the theory of random attractors and synchronization to equations driven by very rough, singular noise, where earlier arguments do not directly apply. The connection to physical models such as the Anderson model (waves or particles in random media) and sine-Gordon equations is stated in the text, but the wider practical significance is not assessed here.
- **Background needed**: - Stochastic PDE: a partial differential equation with a random noise term that changes in space and time.
- Multiplicative noise: the randomness scales with the solution itself, not just adds on.
- Singular SPDE: the noise is rough enough that the solution is not a classical function and needs regularity structures (a framework for giving meaning to such equations) to be defined.
- Random dynamical system: a way of evolving states forward in time that depends on a random input.
- Random pullback attractor: a random set that captures where solutions end up in the long run, viewed from the distant past.
- Synchronization: different solutions driven by the same noise converge to one another over time.
- Fractional Gaussian noise: a family of Gaussian noises with memory; H=1/2 is the standard white-in-time case.
- Itô formulation: a standard way of writing stochastic equations for the white-noise case. · level: research-level

<details><summary>Original abstract</summary>

We study random attractors and synchronization for singular stochastic partial differential equations with nonlinear multiplicative noise. Our main applications are the generalised parabolic Anderson model driven by temporally fractional Gaussian noise and the massive dynamical sine--Gordon equation, formulated through its transformed remainder. For bounded, sufficiently regular multiplicative coefficients, we construct random dynamical systems using regularity structures and stationary enhanced models with ergodic time-one noise shifts. Pathwise a priori estimates and spatial regularisation yield tempered absorbing sets and unique compact random pullback attractors whenever the linear drift parameter satisfies $\mu<0$. We further derive estimates for the reconstructed derivative of the solution map that quantify its dependence on $\mu$ and control the time-one Lipschitz constants on absorbing sets. For sufficiently negative $\mu$, ergodic averaging yields singleton random attractors and almost-sure exponential synchronization along pullback iterates. In the white-in-time case $H=\frac12$, we identify gPAM with its It\^o formulation and establish synchronization for every $\mu<0$.

</details>

### [A two-point test for inertial manifolds in chaotic reaction-diffusion chains](https://arxiv.org/abs/2612.07829)
*Pavel V. Kuptsov* · `nlin.CD` · arXiv:2612.07829v1 · relevance 0.08

- **In one sentence**: The paper proposes a two-point numerical test, based on local nonlinear geometry and orthogonal Lyapunov vectors, for estimating the dimension of inertial manifolds in chaotic reaction-diffusion chains, and benchmarks it against the existing angle test.
- **In plain words**: The paper is about estimating how many degrees of freedom are really needed to describe a chaotic spatially extended system, such as a chain of coupled oscillators. The authors build a new numerical check that looks at two nearby points on the system's trajectory and asks whether their local tangent directions fit a smooth, low-dimensional curved surface. They apply it to three chains of coupled oscillators and report that its dimension estimates agree well with those from an older method, the angle test.
- **Why it matters**: Knowing whether a complicated system's long-term behaviour lives on a low-dimensional smooth surface (an inertial manifold) can simplify modelling and prediction. The text presents the test as additional numerical evidence and a complement to the angle test, not as a proof, so its value depends on how well it generalises beyond the three examples given.
- **Background needed**: - Chaotic dynamical system: a deterministic system whose trajectories are highly sensitive to starting conditions.
- Attractor: the set of states a system settles onto over time.
- Reaction-diffusion chain: a row of coupled local oscillating or reacting units that also exchange material or signal with neighbours.
- Inertial manifold: a smooth, finite-dimensional curved surface inside an infinite-dimensional state space that attracts all trajectories and contains the long-term dynamics.
- Lyapunov vectors: directions in state space that grow or shrink at characteristic exponential rates under the dynamics; covariant vectors are a specific, more demanding version of these.
- Tangent space: the flat set of directions locally available to a curved surface at a given point.
- Angle test: an existing method that checks whether subspaces spanned by Lyapunov vectors are separated in angle.
- Stuart-Landau, van der Pol, Brusselator: standard model oscillators used in nonlinear science. · level: research-level

<details><summary>Original abstract</summary>

We propose a numerical two-point test for estimating the dimension of inertial manifolds in chaotic dynamical systems. While the previously developed angle test examines the hyperbolic separation of subspaces spanned by covariant Lyapunov vectors, the proposed method examines their consistency with the local nonlinear geometry of the attractor. Using the tangent subspaces at two nearby trajectory states, we account for the leading quadratic contribution to the deviation from the tangent space. For a sufficiently smooth inertial manifold, the resulting residual is expected to scale at least cubically with the distance between the states. The method requires no explicit computation of covariant Lyapunov vectors and can be implemented using orthogonal Lyapunov vectors. We apply the test to three chaotic reaction-diffusion chains consisting of Stuart-Landau oscillators, van der Pol oscillators, and Brusselators. In all three cases, the dimension estimates are in good agreement with those obtained using the angle test. The proposed test also reproduces finer features of the dependence of the diagnostic quantities on the trial dimension. A comparison of the three systems reveals that neither a low attractor dimension nor a nonsingular diffusion operator necessarily implies a low-dimensional inertial manifold. The two-point test provides additional numerical evidence for the existence of inertial manifolds based on their local geometry and serves as a complementary tool to the angle test.

</details>

## Combinatorics

### [Containers meets Park--Pham](https://arxiv.org/abs/2612.07914)
*Marcelo Campos, Xinbu Cheng* · `math.CO` · arXiv:2612.07914v1 · relevance 0.11

- **In one sentence**: The paper proves a hypergraph container lemma whose dependence on the parameters is logarithmic, and notes its use in improving size Ramsey number bounds and in a universality result for random graphs G(n,p), with the Campos–Samotij container lemma as the key tool.
- **In plain words**: This paper is about a counting-style tool from combinatorics: a way to show that the many "bad" structures in a large system can be covered by a small number of representative sets, called containers. The authors prove a version of this tool where the cost grows only logarithmically with the parameters involved. The text reports that other researchers have already used this result to improve bounds in graph theory and random graph theory.
- **Why it matters**: The text says the lemma has been applied to two specific problems (size Ramsey numbers of bounded-degree graphs, and universality of random graphs for spanning bounded-degree graphs), which suggests it is a useful general technique. The provided text is only an abstract, so I cannot judge the full technical details or how large the improvement is.
- **Background needed**: - Graph: a set of vertices joined by edges; a hypergraph generalizes this so each edge can join more than two vertices.
- Random graph G(n,p): a graph on n vertices where each possible edge appears independently with probability p.
- Container lemma: a result saying every independent-type object in a structure lies inside one of a few chosen "container" sets, which limits how many objects must be counted.
- Ramsey number: the smallest size of a graph guaranteeing a monochromatic pattern; the size Ramsey number asks for the smallest graph that forces such a pattern in a colored version.
- Maximum degree: the largest number of edges meeting at any single vertex.
- Universality: a random graph contains every graph from a given family as a subgraph, with high probability.
- With high probability: holds with probability tending to 1 as n grows. · level: research-level

<details><summary>Original abstract</summary>

We prove a hypergraph container lemma with logarithmic dependence on the parameters, which has significant applications in probabilistic combinatorics. In particular, it has been used by Campos, Dahia, Marciano and Mota to improve the best known bounds on the size Ramsey numbers of graphs with bounded maximum degree, and by Campos, Morris, Morris and Riordan to show that with high probability $G(n,p)$ is universal for spanning graphs of maximum degree $\Delta$ for all $p\geq n^{-\frac{2}{\Delta+2}+o(1)}$. The key tool in the proof is a container lemma of Campos and Samotij.

</details>

### [Modularity and hypercube characterizations for k-median graphs](https://arxiv.org/abs/2612.06800)
*Meilin Yan, Yan-Ting Xie, Zhaoman Huang et al.* · `math.CO` · arXiv:2612.06800v1 · relevance 0.10

- **In one sentence**: The paper shows that Q3^- -free k-median graphs are modular and that finite r-regular K_{2,3}-free k-median graphs are hypercubes Q_r, extending Mulder's theorem on regular median graphs.
- **In plain words**: The paper studies networks of points (graphs) that have a "centre-like" structure defined by a set of special reference points, a generalisation of a well-known class called median graphs. It asks when such networks have simpler, more regular shapes. The authors prove that under certain exclusions of small forbidden patterns, these networks are "modular" (every three points share a meeting point on shortest routes), and that regular networks of this kind are exactly hypercubes, the familiar cube-like structures in any number of dimensions.
- **Why it matters**: It sharpens the known picture of which graphs are median-like and gives a partial answer to an open question posed in the original paper introducing k-median graphs. The text does not discuss applications beyond discrete mathematics.
- **Background needed**: - Graph: vertices (points) joined by edges; a shortest path is a route with the fewest edges.
- Median graph: a graph where any three vertices have exactly one vertex lying on shortest paths between each pair of them.
- Modular graph: a relaxed version where that common vertex need not be unique.
- k-median graph: a graph with at least k reference vertices satisfying the median-type uniqueness condition with each of them.
- Hypercube Q_r: the graph of r-dimensional cube corners, where each vertex has r neighbours.
- Induced subgraph: a smaller graph formed by some vertices and all edges between them; Q_3^- (a cube with one corner removed) and K_{2,3} (two vertices joined to three others) are small forbidden patterns.
- r-regular: every vertex has exactly r neighbours.
- Mulder's theorem (1980): every finite regular median graph is a hypercube. · level: research-level

<details><summary>Original abstract</summary>

For some positive integer \(k\), Hellmuth and Thekkumpadan Puthiyaveedu (2025) introduced \(k\)-median graphs. A graph \(G\) with vertex set $V(G)$ is called \(k\)-median graph if there exist at least \(k\) distinct vertices \(\mu_1,\ldots,\mu_k\in V(G)\) such that, for all \(u,v\in V(G)\) and all \(1\leq i\leq k\), there is a unique vertex lying on a shortest path between each pair of vertices among \(\mu_i,u,v\). In particular \(k=|V(G)|\), \(G\) is exactly a median graph, which are the most well known and studied class of isometric subgraphs of hypercubes. If we relax the uniqueness condition in the definition of median graphs, then we get modular graphs, i.e., a graph $G$ is called \emph{modular} if every triple of its vertices has at least one common vertex on shortest paths between every pair of the triple. In this paper, first we prove that, for any positive integer $k$, every \(Q_3^{-}\)-free \(k\)-median graph is modular, where \(Q_3^{-}\) is the graph obtained from \(Q_3\) by deleting a vertex. Combined with known results, we give a positive answer to a problem in the paper mentioned above: every non-median \(k\)-median graph contains an induced \(Q_3^{-}\) or an induced \(K_{2,3}\). Furthermore, we show that, for any $k$, every finite \(r\)-regular \(K_{2,3}\)-free \(k\)-median graph is isomorphic to the hypercube \(Q_r\), which extends Mulder's classical theorem that every finite regular median graph is a hypercube [J. Graph Theory, 1980].

</details>

## Numerical analysis

### [Analysis of a N\'{e}d\'{e}lec Finite Element Method for Maxwell's Equations with Second-Harmonic Generation](https://arxiv.org/abs/2612.06595)
*Ansh Desai, Peter Monk* · `math.NA` · arXiv:2612.06595v1 · relevance 0.16

- **In one sentence**: The paper analyzes a Nédélec (edge-element) finite element discretization of a nonlinear Maxwell system modeling second-harmonic generation, proving existence of discrete solutions via a fixed-point argument for small data and deriving quasi-optimal H(curl) error bounds and L^p/L^∞ convergence rates on smooth bounded domains.
- **In plain words**: When intense light passes through certain materials, the material's nonlinear response can produce light at double the original frequency; this is second-harmonic generation. The paper studies a standard computer method for simulating this process on a bounded region, and proves that the numerical solution exists and gets closer to the true solution as the mesh is refined. The key difficulty is controlling the nonlinear terms within the special finite element space used for the electric and magnetic fields.
- **Why it matters**: Reliable numerical simulation of nonlinear optics depends on having proven error guarantees, not just experiments that appear to work. The authors also note that extensions to non-smooth domains and scattering by nonlinear objects are possible, though the text does not establish these.
- **Background needed**: - Maxwell's equations: the classical equations governing electric and magnetic fields.
- Second-harmonic generation: a nonlinear optical effect in which light at frequency ω produces light at 2ω.
- Finite element method: approximating a continuous problem by solving it on a mesh of small pieces.
- Nédélec elements: finite element spaces designed for vector fields whose curl must behave well, which is natural for electromagnetic fields.
- H(curl) and L^p spaces: function spaces measuring the size and smoothness of vector fields and their curls; L^∞ measures worst-case size.
- Quasi-optimality: the numerical error is within a fixed constant of the best possible error for that space.
- Fixed-point argument: a standard tool showing a nonlinear equation has a solution when the data are small enough. · level: research-level

<details><summary>Original abstract</summary>

When high-intensity light, for example from lasers, interacts with matter, the nonlinear polarization of the material can generate light at new frequencies. In second-harmonic generation, a quadratic polarization couples the electric field at the fundamental frequency to a field at twice that frequency. In this paper, we analyze a N\'{e}d\'{e}lec finite element method for the resulting pair of Maxwell equations on a bounded domain. We assume a smooth boundary to obtain the necessary $W^{1,p}$ regularity of the continuous fields used in the analysis, with $3<p\leq6$. The principal difficulty in the analysis is to control the quadratic terms in the curl-conforming finite element space. For this purpose, we prove $L^p$ bounds for the discrete linear Maxwell equation, and hence can apply a fixed point argument for boundary data sufficiently small relative to the susceptibility to verify the existence of a discrete solution and derive its approximation properties. These include quasi-optimality in $H(\operatorname{curl})$, and convergence rates in $L^p$, $L^\infty$, and $H(\operatorname{curl})$. We include numerical experiments to illustrate the predicted order of convergence and explore extensions to more general problems, including polyhedral/non-smooth domains and scattering by a bounded nonlinear object.

</details>

### [Solving ODEs for Nonlinear Dynamics with Symplectic and Geometric Integration](https://arxiv.org/abs/2612.07584)
*Christian Offen* · `math.NA` · arXiv:2612.07584v1 · relevance 0.14

- **In one sentence**: A handbook-style overview of structure-preserving numerical integrators for nonlinear ODEs, covering how geometric features such as energy conservation and variational structure are kept intact in long-time simulations.
- **In plain words**: This is a textbook-style survey about how computers should step forward in time when simulating systems that change smoothly, like swinging pendulums or planetary motion. The main point is that methods which respect the built-in rules of the system, such as energy staying constant when nothing rubs or pushes, tend to stay reliable over very long simulations. The text describes these methods as a general approach rather than reporting a new experiment or specific result.
- **Why it matters**: Long simulations of physical systems, such as orbits or molecular motion, can drift into nonsense if the numerical method ignores conservation laws, so this overview is useful as a guide to choosing methods. The provided text is only an abstract-level description, so it does not show specific results or which applications the article covers in detail.
- **Background needed**: - Ordinary differential equation (ODE): a rule that says how a quantity changes over time, such as how a position changes with velocity.
- Numerical integration: approximating the solution by taking small time steps on a computer.
- Nonlinear: the rules involve products or powers of the changing quantities, so the behavior can be complicated and is rarely solvable by hand.
- Conservation law: a quantity, such as total energy, that stays fixed as the system evolves.
- Symplectic / geometric integrator: a time-stepping method built to preserve the mathematical structure (such as energy or the variational, least-action form) of the original equations.
- Step size: the length of each time increment; larger steps save computing time but risk error. · level: intermediate

<details><summary>Original abstract</summary>

This handbook article discusses numerical methods for nonlinear differential equations with a specific focus on structure-preserving methods. Many differential equations exhibit geometric features that are related to conservation laws, such as energy conservation in autonomous, friction-less mechanical systems, or subtle properties such as that the equations of motions can be derived from a variational principle. A careful numerical treatment takes the special geometric structure into account, which can increase stability properties and accuracy in long-term simulations. This enables computational savings through large step-sizes and very long time horizons can be considered. The article adopts a handbook-style presentation of the material.

</details>

## Logic and foundations

### [Mathias Forcing and Hyperfiniteness](https://arxiv.org/abs/2612.07318)
*Ben-Zion Weltsch* · `math.LO` · arXiv:2612.07318v1 · relevance 0.19

- **In one sentence**: The paper shows that the equivalence of generics relation for Mathias forcing is hyperfinite, settling a case left open by earlier work by Chen, De Bondt, Smythe and others.
- **In plain words**: This paper is about a question in set theory, the branch of mathematics that studies infinite collections. Researchers build new "generic" versions of the number line by adding reals using a rule called a forcing notion, and they ask how hard it is to tell apart the results of using different generic choices. The author confirms that for one specific rule, Mathias forcing, the problem is as tame as possible in a technical sense called hyperfiniteness.
- **Why it matters**: Earlier work had shown that almost every classical forcing notion adding reals gives a hyperfinite relation, with random real forcing as the known exception, so Mathias forcing was a remaining open case. Closing it adds to the picture Smythe asked about, though the text does not say what broader consequences follow.
- **Background needed**: - Forcing: a method in set theory for extending a model of mathematics by adding new objects, such as real numbers, that satisfy chosen properties.
- Generic filter: a suitably "typical" selection of conditions from a forcing notion, used to build the extension.
- Equivalence of generics relation (Smythe): asks when two different generic filters produce the same extension; measures how complicated this sameness test is.
- Borel equivalence relation: an equivalence relation on real numbers whose graph is a Borel set, a well-behaved class of sets.
- Hyperfiniteness: a regularity property saying the relation can be approximated by a increasing sequence of finite pieces, meaning it is tame in a precise sense.
- Mathias forcing and random real forcing: two specific classical ways of adding real numbers. · level: research-level

<details><summary>Original abstract</summary>

In recent years, Smythe introducted the equivalence of generics relation, which measures the complexity of separating generic extensions by distinct generic filters for a particular forcing. Hyperfiniteness is an important regularity property of Borel equivalence relations. Smythe asked which classical forcing notions adding reals yield a hyperfinite relation. Work of Chen, De Bondt, and Smythe has shown that nearly every such notion is hyperfinite, with the sole expection of Random real forcing. However, the methods in these works did not settle the case of Mathias forcing. In this paper, we confirm that Mathias forcing yields a hyperfinite relation.

</details>

### [Constructive Derivation of Three-Dimensional Axiomatic Geometry](https://arxiv.org/abs/2612.07178)
*Peter Fletcher* · `math.MG` · arXiv:2612.07178v1 · relevance 0.09

- **In one sentence**: A constructive (Bishop-style, no unrestricted proof by contradiction) reconstruction of Hilbert's axioms for three-dimensional geometry, covering Desargues and Pascal's theorems, coordinates, area, inner products, and ruler-and-compass constructions, and relating geometric types to types of number systems.
- **In plain words**: This paper rebuilds the standard logical foundations of three-dimensional geometry, the kind set out by Hilbert, using a stricter style of mathematical reasoning in which every claim must be backed by an explicit construction. It walks through the usual landmark results, such as Desargues' and Pascal's theorems, Pythagoras' theorem, and constructions with ruler and compass. The author reports that different kinds of geometry correspond to different kinds of number system.
- **Why it matters**: It shows how much of classical geometry can be established without non-constructive arguments, and it links geometric structure to algebraic structure on numbers, a connection that matters in foundations of mathematics. The text does not say how widely the result will be used or taken up, so its wider impact is uncertain.
- **Background needed**: - Axiomatic geometry: deriving theorems from a list of basic assumptions (axioms), as in Hilbert's 'Foundations of Geometry'.
- Constructive mathematics: a style that rejects some standard logical shortcuts, such as proof by contradiction for existence claims, and requires explicit ways to build objects. Bishop's school is a well-known version.
- Number systems: fields and similar algebraic structures, such as the rationals or real numbers, that support addition and multiplication.
- Desargues' and Pascal's theorems: classical results about intersecting lines and points on conics.
- Ruler-and-compass constructions: geometric figures built using only an unmarked straightedge and compass. · level: research-level

<details><summary>Original abstract</summary>

This study is a rigorous reconstruction of three-dimensional axiomatic geometry, from the standpoint of Bishop-style constructivism. The ground covered is roughly that of Hilbert's 'Foundations of Geometry', including analytic models of geometry, various topologies, Desargues' theorem, vectors and proportion, construction of number systems from geometry, coordinate systems, the theory of area of polygonal regions, Pascal's theorem, inner products, Pythagoras' theorem, the Euclidean and Archimedean theories of measurement, homomorphisms between geometries, completeness, and constructions using ruler and compasses. My axioms are constructive versions of Hilbert's. A special interest of this study is establishing the relationship between geometric concepts in space and algebraic concepts for numbers. It turns out that different types of geometry are equivalent to different types of number system.

</details>

## Mathematical physics

### [Integro-differential integrable equations for random matrices and directed polymers](https://arxiv.org/abs/2612.07346)
*Thomas Bothner, Mattia Cafasso, Amari Jaconelli et al.* · `math-ph` · arXiv:2612.07346v1 · relevance 0.15

- **In one sentence**: The paper derives integro-differential integrable systems (an AKNS-type system, a sigma-Painlevé IV version, and a non-abelian Merola-Ragnisco-Tu lattice) for a finite-temperature generalisation of the GUE Hermite kernel's Fredholm determinant, using operator-valued Riemann-Hilbert problems.
- **In plain words**: The paper studies a mathematical object that arises in random matrix theory, where random grids of numbers have eigenvalues with predictable statistics. The authors add a "finite temperature" version of a standard random-matrix kernel and show that the quantity built from it (a Fredholm determinant) obeys a family of structured equations of the kind that describe exactly solvable systems. The equations are of an integro-differential type, meaning they mix derivatives with integrals over a range of values.
- **Why it matters**: Connections between random matrices, directed polymer models and integrable systems are an active research area, so the results may matter to people working on those links. The text does not say what concrete applications follow, so the wider significance is uncertain from the abstract alone.
- **Background needed**: - Random matrices: matrices with random entries whose eigenvalue statistics are studied; GUE is the Gaussian Unitary Ensemble, a standard model.
- Kernel and Fredholm determinant: a kernel is a function encoding correlations; a Fredholm determinant is a single number computed from it that often generates probabilities.
- Integrable systems: nonlinear equations with many exact solutions and conserved structure (e.g. Painlevé equations, AKNS system).
- Directed polymers: random path models in which a growing path accumulates random weights; "finite temperature" refers to a smoothing parameter in such models.
- Riemann-Hilbert problems: a technique that recasts solving certain equations as finding a matrix-valued function with prescribed jumps across a contour. · level: research-level

<details><summary>Original abstract</summary>

We investigate a finite temperature generalisation of the GUE Hermite kernel and derive connections with integrable systems for the corresponding Fredholm determinant. In the most general case, we obtain an integro-differential version of the AKNS system. For a specific specialisation, an integro-differential version of the $\sigma$-Painlev\'e IV equation emerges, together with a non-abelian version of the Merola-Ragnisco-Tu lattice system. Our results are obtained by utilising operator-valued Riemann-Hilbert problems.

</details>

### [Quantum Fields and their Relative Entropy near Noncommutative Black Hole Horizons in Spherically Symmetric Spacetimes](https://arxiv.org/abs/2612.07497)
*Philipp Dorau, Albert Much, Rainer Verch* · `hep-th` · arXiv:2612.07497v1 · relevance 0.13

- **In one sentence**: The paper deforms quantum field theory on partially noncommutative spherically symmetric spacetimes via a generalized Rieffel product, then uses modular theory to compute relative entropy for a scalar field near a trapping horizon, finding angular-momentum-dependent corrections and a cutoff.
- **In plain words**: The paper studies how quantum fields would behave near the edge of a black hole if space itself had a fuzzy, non-commuting structure at the smallest scales. The authors build a mathematical deformation of the 2-sphere, which reproduces a known "fuzzy sphere" model, and apply it to a free scalar field near a horizon. They report that each angular mode of the field gets rescaled, that positivity forces a cutoff on angular resolution, and that the relative entropy (a measure of how distinguishable two states are) shrinks for angularly varying excitations.
- **Why it matters**: It offers a concrete, calculable way to ask how Planck-scale geometry might change horizon-related quantities such as the entropy-area relation, which is a central theme in quantum gravity. The text does not show that these effects are observable or that the framework is the correct description of real spacetime, so its connection to physical black holes remains speculative.
- **Background needed**: - Noncommutative geometry: coordinates whose products depend on order, so they cannot be pinned down to sharp points at small scales.
- Fuzzy sphere (Madore): a finite-dimensional, noncommutative version of the 2-sphere.
- Poisson structure: an extra algebraic structure on a space that controls how its coordinates fail to commute; the deformation parameter theta sets the strength of this effect.
- Quantum field theory on curved spacetime: fields are treated as operators on a background geometry, here a spherically symmetric one.
- Trapping horizon: a surface where light rays sent outward are pulled inward, a general notion of black hole boundary.
- Two-point function and positivity: correlations of the field that must be non-negative for a valid quantum state.
- Modular theory and relative entropy: tools from operator algebras that quantify how distinguishable a state is from a reference state; relative entropy is linked to horizon area in some frameworks.
- Spherical harmonics and angular momentum l: the standard decomposition of functions on a sphere into angular modes. · level: research-level

<details><summary>Original abstract</summary>

We introduce an algebraic deformation procedure to describe quantum field theory on partially noncommutative spherically symmetric spacetimes in regimes where Planck-scale effects are expected to become relevant. This procedure is based on the generalized Rieffel product and deforms the $2$-sphere into a noncommutative geometry determined by the sphere's Poisson structure and a real deformation parameter $\theta$. In particular, we show that the resulting noncommutative $2$-sphere reproduces the characteristic coordinate commutation relations of Madore's fuzzy sphere. We then apply the procedure to the scaling limit of a free scalar quantum field theory towards a null geodesic congruence emanating from the future outer trapping horizon of a general spherically symmetric spacetime. Up to second order in $\theta$, the deformed two-point function exhibits mode-dependent corrections that rescale each angular momentum sector by a factor $P_l(\theta)$. Requiring positivity of the corresponding state imposes a finite angular momentum cutoff, thereby confining the spherically deformed theory to a limited angular resolution. Moreover, using modular theory, we compute the relative entropy between the deformed state and its coherent excitations, and show that it decomposes into separate angular momentum sectors weighted by factors $0< P_l(\theta) \leq 1$, meaning that coherent excitations with nontrivial angular dependence become less distinguishable from the reference state than in the undeformed theory. This also leads to mode-dependent quantum corrections to the proportionality between the relative entropy and the horizon area.

</details>

## Optimization and control

### [A Model-Free Reinforcement Learning Algorithm for Exploratory Time-Inconsistent Stochastic Control Problems](https://arxiv.org/abs/2612.06995)
*Keyu Zhang* · `math.OC` · arXiv:2612.06995v1 · relevance 0.15

- **In one sentence**: The paper builds a model-free, continuous-time reinforcement learning method for entropy-regularized, time-inconsistent stochastic control problems, with convergence guarantees for an Euler-discretized scheme over a finite horizon.
- **In plain words**: The paper studies how an agent can learn a good decision-making rule over time when it does not know the underlying dynamics or the reward formula, and when its preferences change as time passes. The authors turn the problem of finding a self-consistent "equilibrium" policy into a fixed-point problem that can be solved using only observed state transitions and rewards. They then discretize it into a computable scheme, analyze the error, and test a learning algorithm on a retirement withdrawal problem.
- **Why it matters**: It combines reinforcement learning with time-inconsistent preferences, a setting where standard optimal-control theory does not directly apply, and gives convergence analysis rather than only empirical results. The text reports only one test case (retirement withdrawal under weighted discounting), so its practical reach beyond that is not shown.
- **Background needed**: - Stochastic control: choosing actions over time when outcomes are partly random.
- Reinforcement learning: learning good actions from trial and error and observed rewards, without a full model of the system.
- Model-free: the method does not need the equations describing how the system evolves, only sampled data from it.
- Time inconsistency: a plan that is optimal today may not remain optimal later because preferences such as discounting change with time.
- Equilibrium policy: a strategy that a future self would not want to deviate from, given the same rule applies later.
- Entropy regularization: rewarding randomness in actions so the agent keeps exploring.
- Hamilton–Jacobi–Bellman equation: a partial differential equation whose solution characterizes optimal control; the exploratory version here is the EEHJB equation.
- Fixed point: a solution that is unchanged when the update rule is applied to it; iterating toward it is the learning idea.
- Euler discretization: approximating a continuous-time process by small time steps. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we develop a model-free continuous-time reinforcement learning framework for general entropy-regularized time-inconsistent stochastic control problems with unknown drift and running reward. Utilizing the exploratory equilibrium Hamilton--Jacobi--Bellman (EEHJB) equation and probabilistic representations, we recast computing the equilibrium policy into a model-free fixed-point formulation using state transition samples and reward observations. We then construct a discrete-time scheme of the fixed-point formulation via Euler discretization and carry out a quantitative error analysis of the associated discrete operators, establishing theoretical convergence guarantees for approximating the equilibrium policy over an arbitrary finite horizon. Building upon these results, we devise a model-free learning algorithm and demonstrate its satisfactory performance in a finite-horizon retirement withdrawal problem under weighted discounting.

</details>

### [A line-search-free adaptive primal-dual algorithm with two decoupled multipliers for structured nonbilinear saddle-point problems](https://arxiv.org/abs/2612.06654)
*Xiaokai Chang, Jidong Deng, Junfeng Yang* · `math.OC` · arXiv:2612.06654v1 · relevance 0.14

- **In one sentence**: An adaptive primal-dual method for nonbilinear saddle-point problems that sets step sizes from current iterate quantities (no line search, no known Lipschitz constants), with ergodic O(1/N) rates, a corrected rate variant, and linear convergence under metric subregularity.
- **In plain words**: This paper looks at a class of optimization problems where you must balance two competing sets of variables at once, a "min-max" or saddle-point structure. The authors propose an iterative method whose step sizes are chosen automatically from information the method already has at each step, rather than by repeated trial or by knowing hard-to-get constants in advance. The text reports convergence guarantees for the method and numerical tests on LASSO, random quadratically constrained programs, and kernel matrix learning.
- **Why it matters**: Choosing step sizes without a line search or prior constants can make such methods cheaper and easier to apply in practice. The work is mainly of interest to researchers in convex and nonconvex optimization and machine learning; the abstract alone does not show how much it improves on existing methods.
- **Background needed**: - Saddle-point problem: minimize over one set of variables while maximizing over another, often arising from constrained optimization via Lagrange multipliers.
- Primal-dual method: an iterative scheme that alternately updates the primal (decision) variables and dual (multiplier) variables.
- Step size: how far each update moves; too large can diverge, too small is slow.
- Line search: a trial-and-error procedure to pick step sizes; the paper avoids it.
- Lipschitz constant: a bound on how fast a function's gradient can change; the method does not need its local value in advance.
- Ergodic O(1/N) rate: the averaged iterates' error shrinks roughly in proportion to 1/N after N steps.
- Metric subregularity: a regularity condition on the problem that can yield faster (linear) convergence of the iterates.
- LASSO: sparse regression with an L1 penalty; QCQP: quadratic programs with quadratic constraints. · level: research-level

<details><summary>Original abstract</summary>

This paper studies a class of non-bilinear saddle-point problems and presents a novel adaptive variant of the primal-dual method with two-multiplier decoupling scheme. The averaging step and the two-multiplier structure allow the algorithm to exploit the latest available primal and dual information and to obtain an explicit step-size rule with a safeguard upper bound, so that the step sizes are computed from quantities already available at the current iterate, without line search or a priori knowledge of the local Lipschitz constants. We establish global convergence of the iterates and an ergodic O(1/N) convergence rate, measured by the residual associated with the weighted average of objective function values and the norm of the weighted average of the constraint residual vectors. Moreover, we derive a corrected ergodic O(1/N) convergence rate measured by the absolute objective error and equality residual. For the linear case, we further develop a step-size rule that removes the safeguard upper bound of step sizes. Under metric subregularity of the KKT residual, non-ergodic linear convergence results are established. Numerical experiments on LASSO, random quadratically constrained quadratic programs, and kernel matrix learning instances demonstrate the practical effectiveness of the proposed methods.

</details>

## Statistics theory

### [Optimal Regret-Inference Tradeoffs in Bandits: A Geometric Characterization](https://arxiv.org/abs/2612.06557)
*Wanteng Ma, T. Tony Cai, Yuting Wei* · `cs.LG` · arXiv:2612.06557v1 · relevance 0.10

- **In one sentence**: This paper derives a geometric lower bound on the product of the square root of expected regret and expected confidence-interval length for linear functionals in stochastic bandits, and shows matching procedures in several settings (two-armed, K-armed, fixed-action evaluation, linear, and Hölder-smooth nonparametric bandits).
- **In plain words**: When an algorithm chooses actions to earn high rewards, it also collects the data used to estimate quantities such as average outcomes, and those two goals can conflict. This paper studies how much extra regret (lost reward compared with the best choice) is needed to get tight, valid error bars on a chosen quantity. The authors give a general lower bound on this trade-off and show that, in several standard settings, procedures can reach that bound.
- **Why it matters**: Online experiments such as adaptive A/B testing need both good payoffs and trustworthy uncertainty statements, so a precise statement of the cost of having both is useful for designing such methods. The text presents this as a unified characterization of a tension previously seen only in particular settings; I cannot judge from the text alone how it compares with prior work in depth.
- **Background needed**: - Multi-armed bandit: repeatedly choosing among options (arms) with unknown rewards, learning as you go.
- Regret: the total shortfall in reward relative to always picking the best option.
- Confidence interval: a range that should contain the true value with a stated probability (coverage).
- Linear functional: a weighted combination of the reward values, the kind of target being estimated.
- Lower bound: a limit showing no method can do better than a given trade-off.
- Hölder smoothness: a measure of how smooth the reward function is, controlling how hard it is to learn. · level: research-level

<details><summary>Original abstract</summary>

In online decision-making problems, regret minimization and uncertainty quantificationvplace competing demands on the same policy: low regret favors near-optimal actions, whereas short confidence intervals require information along inferential directions that may incur large regret. While this tension has been observed in several settings, a general characterization has remained elusive. This paper provides the first unified characterization of this tradeoff under the general stochastic bandit framework. We establish a geometric lower bound on the product of the square root of expected regret and the expected length of confidence intervals with specified coverage. For linear functionals of the reward function, this bound is determined by a regret-priced separation coefficient, which measures how much the target can vary under local perturbations that are difficult to distinguish given the policy's regret budget. We instantiate this lower bound for two-armed and K-armed bandits, fixed-action evaluation, and linear bandits, and its extension to H\"older-smooth nonparametric bandits yields a smoothness-dependent power of regret in the corresponding product bound. In each setting, we construct procedures that attain these lower bounds over explicit ranges of target interval lengths, up to constants and confidence-level factors. Together, these results show how the geometry of the action space, the reward class, and the inferential target jointly determine the regret required for valid uncertainty quantification.

</details>

### [A proof and some consequences of the spherical cap conjecture](https://arxiv.org/abs/2612.06442)
*Jiashun Jin, Jiaming Li, Hu Tan et al.* · `math.MG` · arXiv:2612.06442v1 · relevance 0.08

- **In one sentence**: The paper proves Farber's 1968 conjecture that, among congruent spherical caps on a sphere, D+1 caps cover the most area when their centers form a regular simplex, extends this to 3 to D+1 caps with a uniqueness characterization, and draws consequences for Gaussian maxima, multiple testing, and communication channels.
- **In plain words**: The paper settles a long-standing geometry question: if you place several equal-sized round patches on the surface of a high-dimensional ball, how should you arrange them so they cover the most area? The answer proposed by Farber in 1968 is that the centers should form a regular simplex, the most symmetric arrangement, and the paper proves this. The same geometry is then used to get results in statistics and communication theory, such as sharp cutoffs for testing many hypotheses at once.
- **Why it matters**: A conjecture from 1968 is now proven, with a precise statement of when the optimal arrangement is unique. The text links the geometry to Gaussian maxima, multiple testing with family-wise error control, and an old question of Shannon about equal-energy signals, so it has reach beyond pure geometry; the text does not show how far these applications will be taken.
- **Background needed**: - Spherical cap: the region of a sphere within a fixed angular distance of a center point, like a dome or polar cap.
- Regular simplex: the most symmetric arrangement of points, e.g. a triangle in 2D or a tetrahedron in 3D, where all points are equally far apart.
- Dimension D: the paper works on a sphere in D-dimensional space, so the ideas apply well beyond ordinary 3D.
- Gaussian (normal) random variables and their correlations: a maximum over many correlated bell-curve variables; the geometry describes which correlation pattern gives the largest maximum.
- Family-wise error rate (FWER): the chance of making at least one false positive when testing many hypotheses at once.
- Borell–Brascamp–Lieb inequality: a classical tool from geometric analysis about how volumes behave under certain averaging; the abstract calls its critical form the key step.
- Shannon's signal question: how to arrange a set of equal-energy signals so they are as easy to tell apart as possible in a noisy channel. · level: research-level

<details><summary>Original abstract</summary>

We prove Farber's 1968 conjecture that, for every angular radius, $D+1$ congruent caps on $S^{D-1}$ cover the largest area when their centers form a regular simplex. We extend the comparison to $3\le N\le D+1$ caps and determine exactly when the maximizer is unique. In the intermediate range, the proof compares adjacent facets using the critical Borell--Brascamp--Lieb inequality and uses equality in this comparison to identify the regular simplex. The theorem has consequences in probability, statistics, and information theory. Conditioning on the Gaussian radius gives a geometric proof that the regular-simplex correlation matrix yields the stochastically largest maximum among Gaussian vectors with standard normal marginals. This gives sharp common cutoffs for one-sided Gaussian multiple testing under arbitrary correlations, with strong family-wise error rate (FWER) control in finite samples. The same cutoffs give valid global tests based on marginal screening scores in Gaussian linear regression. For Gaussian communication channels, we recover the weak simplex inequality that arose from Shannon's question about how to arrange equal-energy signals. The decoding result extends to noise with a radially nonincreasing density.

</details>

## Statistical methods and applications

### [Reliable tuning of unbiased Markov chain Monte Carlo](https://arxiv.org/abs/2612.07268)
*Tam\'as P. Papp, Sam Power* · `stat.CO` · arXiv:2612.07268v1 · relevance 0.38

- **In one sentence**: The paper proposes an automatic tuning procedure for unbiased MCMC based on coalescing couplings that targets a user-specified efficiency level, and corrects the overly optimistic performance estimates these methods typically report using parametric models.
- **In plain words**: The paper is about a statistical sampling method that produces estimates by running several simulated random walks side by side, so they can be run in parallel without the usual built-in error from stopping too early. Choosing the settings for this method is hard, and bad settings are easy to miss. The authors offer an automatic way to set these choices toward a chosen efficiency goal, and a way to check how well the method is really performing.
- **Why it matters**: Sampling methods like this are used to estimate quantities that are hard to compute directly, so better and more trustworthy tuning could make them easier to use in practice. The text reports that the tuned estimators matched the efficiency of standard stationary MCMC on benchmarks and beat prior heuristics by several orders of magnitude in hard cases, but these claims come from the authors' own benchmarks and I have not checked them beyond the abstract.
- **Background needed**: - Markov chain Monte Carlo (MCMC): a method that estimates quantities by generating a long chain of random samples, each depending on the previous one.
- Unbiased MCMC: a variant whose estimates have no systematic error from finite run length, which allows parallel runs.
- Coupling: running two or more chains together so they merge ("coalesce") at some point, which signals when the estimate is complete.
- Tuning: choosing algorithm settings (such as run lengths or step sizes) that control speed and accuracy.
- Efficiency: how much accuracy is obtained per unit of computing cost.
- Optimism bias: performance estimates that look better than the true performance, which can mislead users about tuning quality.
- Parametric model: a simple mathematical curve with a few fitted parameters, used here to correct the optimistic estimates. · level: research-level

<details><summary>Original abstract</summary>

Unbiased Markov chain Monte Carlo methods based on coalescing couplings of Markov chains enable principled, parallel inference. Yet tuning them well can be difficult, and tuning them badly can be difficult to detect. We address both of these practical difficulties. Firstly, we provide a robust automatic tuning procedure for unbiased Markov chain Monte Carlo that adapts to a user-specified efficiency target. Secondly, observing that standard estimators of the performance measures of unbiased Markov chain Monte Carlo tend to be overly optimistic, we enable reliable performance assessments by correcting this optimism using parametric models. Across a range of benchmarks, we demonstrate that the proposed tuning results in unbiased estimators that are as efficient as stationary Markov chain Monte Carlo ones. In challenging settings, the tuning outperforms prior heuristics by several orders of magnitude.

</details>

### [Efficiency bounds for the coalescing, lagged, unbiased Markov chain Monte Carlo estimator under contractivity](https://arxiv.org/abs/2612.07272)
*Tam\'as P. Papp, Sam Power* · `stat.CO` · arXiv:2612.07272v1 · relevance 0.25

- **In one sentence**: The paper gives sharp non-asymptotic efficiency bounds for unbiased MCMC estimators built from lagged, coalescing couplings of Markov chains, under a contractivity assumption on the coupling.
- **In plain words**: Markov chain Monte Carlo is a common way to estimate averages by simulating a random walk through possible answers, but the estimates are usually slightly biased. This paper studies a recent method that runs two linked random walks so the final estimate has no bias, and asks how efficient that estimate is compared with the standard biased approach. The authors derive quantitative bounds on this efficiency and illustrate them on several simple examples and some practical algorithms.
- **Why it matters**: Removing bias from MCMC estimates matters for statistical inference and for running many simulations in parallel. The paper's main claim is that the unbiased version can be about as efficient as standard MCMC; the result depends on the contractivity assumption, so its reach beyond the stated conditions is not established by the text.
- **Background needed**: - MCMC: a method that samples from a complicated probability distribution by simulating a random walk whose long-run behaviour matches it.
- Bias: a systematic error in an estimate that does not shrink simply by running more samples.
- Unbiased estimator: an estimate whose expected value equals the true quantity exactly.
- Coupling: running two or more random processes with shared randomness so they meet (coalesce) at some point.
- Lagged coupling: one chain is started earlier than the other so that the pair can meet later.
- Contractivity: a condition under which the coupled chains move closer together on average, making meeting time controllable.
- Non-asymptotic bounds: guarantees for finite sample sizes rather than only as the number of samples grows to infinity. · level: research-level

<details><summary>Original abstract</summary>

The bias of Markov chain Monte Carlo (MCMC) algorithms complicates downstream statistical inference and hinders efficient parallelisation. Recent work by Jacob, O'Leary, and Atchad\'e constructs unbiased estimators based on a lagged coupling of MCMC algorithms and promises to resolve these issues; however, a precise theoretical understanding of the efficiency of such estimators is lacking. We provide sharp, quantitative, non-asymptotic bounds on the performance of these unbiased MCMC estimators. Our central working assumption is the contractivity of the coupling construction. We illustrate our theoretical results with several stylised examples, including practical algorithms. Our analysis shows that unbiased MCMC can be, and often is, as efficient as standard MCMC while additionally being unbiased.

</details>

## AI industry news

### [Cohere updates its open source transcription model, launches a nano version](https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.27

- **In one sentence**: Cohere has released an update to its open-source Transcription model and a smaller "nano" variant, with the update including a mode that cleans up speech for dictation.
- **In plain words**: Cohere, an AI company, has updated its open-source model that turns spoken audio into written text, and added a smaller version called "nano." The source text notes one feature: a mode that cleans up speech so it reads well as dictated writing. The text is very brief, so it does not say how well the models perform or how they compare to others.
- **Why it matters**: Speech-to-text tools matter for anyone who dictates notes, captions, or meetings, and open-source releases let developers build on them freely. The source gives no benchmark or pricing details, so its wider significance is unclear.
- **Background needed**: - Transcription model: AI software that converts spoken words into text.
- Open source: the model's code or weights are published so anyone can use or modify them.
- Nano version: a smaller, typically lighter model meant to run faster or on less powerful hardware.
- Dictation mode / speech cleanup: removing filler words and false starts so the text reads cleanly, as opposed to a verbatim record.
- Cohere: a company that builds AI language models for businesses. · level: introductory

<details><summary>Original abstract</summary>

Cohere's Transcription model has a mode to clean speech, which is suitable for dictation.

</details>

### [Suno wants to redefine what counts as AI-generated music with new label](https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: Suno, an AI music generation company, has introduced a new label intended to change how "AI-generated" music is defined, though the source text is only a single sentence and gives few details.
- **In plain words**: Suno, a company that makes AI tools for creating songs, has announced a new label for music. The only detail available here is that the label does not mean a track had little or no AI involved in making it. The article text is too short to say what the label actually certifies or how it would be applied.
- **Why it matters**: Questions about how music made with AI should be labelled matter to listeners, artists and streaming platforms. The text does not show how the label works or whether other companies have adopted it, so its wider impact is unclear.
- **Background needed**: - Suno is a company whose AI tools can generate complete songs from text prompts.
- "AI-generated" can mean anything from fully machine-made audio to a human song with some AI help, so labels can be ambiguous.
- Music labels of this kind are usually meant to tell listeners how a track was made.
- The source provides only one sentence, so the label's rules, scope and purpose are not known from this text alone. · level: introductory

<details><summary>Original abstract</summary>

The new label doesn't indicate that there was no or minimal use of AI in the creation process.

</details>

### [Instinct and DoorDash team up for agent-led deliveries](https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/)
*Lucas Ropek* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A short news item reporting a partnership between Instinct and DoorDash to enable AI-agent-led food ordering and delivery, with the text giving few details beyond the announcement itself.
- **In plain words**: Two companies, Instinct and DoorDash, have announced a partnership aimed at letting AI assistants handle food orders, such as ordering a burrito on a person's behalf. The article is brief and says the arrangement "threatens" to bring more automation to food delivery, but it does not describe how the system works, what it can do, or when it will be available.
- **Why it matters**: It is a sign of AI tools moving from answering questions toward carrying out everyday purchases for people, which could affect how delivery apps and restaurants reach customers. The text is too thin to judge how large or practical the change will be.
- **Background needed**: - "AI agent": software that can take actions for a user (such as placing an order), not just generate text.
- DoorDash: a large US food delivery platform connecting customers, restaurants and couriers.
- Instinct: named in the article as the partner; the text gives no further description of it.
- Partnerships like this are usually announced before products are widely available, so claims about impact are often early.
- The article gives no figures, customer data, or technical details, so readers should treat it as an announcement only. · level: introductory

<details><summary>Original abstract</summary>

Want AI to order a burrito for you? A new partnership between Instinct and DoorDash threatens to bring a new level of automation to food delivery.

</details>

### [Nvidia’s secret deal with Beijing regulators helped Chinese AI labs catch up](https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: A news report says DeepSeek stated it used Nvidia technology covered by a reported secret arrangement between Nvidia and Chinese government regulators to train a frontier large language model in 2024.
- **In plain words**: This news item is about a claim that a Chinese AI company, DeepSeek, trained a powerful AI language model in 2024 using chip technology from the American company Nvidia. According to the headline, that use was tied to a secret deal between Nvidia and Chinese regulators, which the headline suggests helped Chinese AI labs catch up with rivals. The text provided is only a single sentence, so it does not give the details of the deal or how the claim was checked.
- **Why it matters**: Access to advanced AI chips is a central issue in the competition between US and Chinese AI developers and in government export controls. The text is too short to show what the deal involved, so its significance is uncertain until more reporting is available.
- **Background needed**: - Large language model (LLM): an AI system trained on huge amounts of text to generate and understand language, such as chatbots.
- Frontier model: one of the most capable AI systems available at a given time.
- Nvidia: a US company whose graphics processing chips (GPUs) are widely used to train AI models.
- Export controls: government rules that limit which advanced chips and technology can be sold to certain countries, such as China.
- Chinese AI labs: AI research groups in China, including DeepSeek, that build and release their own models.
- Caveat: the source text is one sentence, so the existence and terms of the "secret deal" are not confirmed here. · level: introductory

<details><summary>Original abstract</summary>

DeepSeek said it used technology subject to a secret deal between Nvidia and the Chinese government to train a frontier LLM in 2024.

</details>

## Model architectures and training

### [Interpretability Needs Four Levels: Recognition, Behavior, Decision, and Prediction](https://arxiv.org/abs/2612.06379)
*Guang Yang, Fengchen Liu* · `cs.AI` · arXiv:2612.06379v1 · relevance 0.32

- **In one sentence**: The paper proposes a four-level framework (Recognition, Behavior, Decision, Prediction) for interpreting machine learning models and reports four controlled studies on four open-weight architectures testing how these levels relate inside the models.
- **In plain words**: The paper argues that AI models should be studied at four stacked levels: recognizing what something is, knowing what it does and what you can do with it, choosing a course of action toward a goal, and predicting how events would unfold if a different choice were made. The authors ran four experiments on different model designs, including some that interfere with internal representations and some that scramble word order. They report, for example, that explicit decisions account for most of the change in forecasts, and that accuracy drops more at the higher levels when word order is disrupted.
- **Why it matters**: Most interpretability work today focuses on the lowest level, recognition and simple fact recall, so a shared vocabulary for the higher levels could matter for judging whether models plan or reason. Whether the framework is the right way to carve up intelligence, and whether the reported effects hold up, is not something the summary can settle.
- **Background needed**: - Interpretability: methods for finding out what information and computations are inside a trained neural network.
- Next-token prediction: the basic training objective of language models, guessing the next word or chunk of text.
- Open-weight model: a model whose trained parameters are publicly released, so researchers can inspect and modify them.
- Mixture of experts (MoE): a design where only some specialized sub-networks run for each input.
- Linear attention and diffusion models: alternative model architectures to the standard transformer.
- Subspace erasure and patching: techniques that remove or swap parts of a model's internal activations to test whether they matter.
- Steering: nudging a model's internal activations to push its output in a chosen direction.
- Mediation: a statistical way to say how much of an effect passes through an intermediate step. · level: research-level
- Matched keywords: attention, mixture of experts, linear attention

<details><summary>Original abstract</summary>

We propose four compositional levels of intelligence as a framework for interpreting machine learning models: Recognition, Behavior, Decision, and Prediction. Recognizing an object identifies what it is, and knowing its behavior specifies what it does and what an agent can do with it. A decision selects a path through those possibilities toward a goal. Next-token prediction and passive probabilistic extrapolation can operate at any level. Level 4 Prediction asks a different question: how would events unfold over time if the agent made a different decision, and why? Each level supplies the explanatory vocabulary for the next, even when a running model loops across all four in parallel. Current interpretability tools focus on Recognition and shallow factual recall. At Decision and Prediction, it is harder to fully specify what counts as a good choice or forecast. We advance this relational framework, answer the objection that prediction comes first, and predict graded cross-system convergence across levels. Four controlled studies cover four open-weight frontier architectures: a sparse mixture of experts (MoE), hybrid linear attention, a looped MoE, and block discrete diffusion. First, functional transfer is stronger for physical than for social forecasts and stronger for Behavior than for value dilemmas. Second, erasing rank-4 affordance subspaces impairs target decisions more than object recognition or control plans in all three decoders. Third, explicit decisions mediate 73.5-95.0% of the total forecast shift. Patching locates a sharp mid-layer transition in causal control. Cross-domain steering shifts forecasts in opposite directions under opposite rules. Holding the decision fixed nearly eliminates that shift. Fourth, on tasks matched for difficulty before scrambling, all four architectures retain progressively less accuracy from Recognition to Prediction when text order is disrupted.

</details>

### [No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents](https://arxiv.org/abs/2612.07885)
*Yi-Chia Chen, Simon Frieder* · `cs.AI` · arXiv:2612.07885v1 · relevance 0.29

- **In one sentence**: A technical report describing a coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks, built on a compressed 176B-parameter open-source LLM, with a set of inference, memory and training choices that together reached leaderboard scores of 87.22 (ARC-AGI-2) and 75.56 (ARC-AGI-3).
- **In plain words**: The paper describes an entry in a public competition that tests whether AI systems can solve abstract puzzle-style reasoning tasks, including interactive games whose rules must be figured out by trial and error. The authors ran a language model under tight limits of no internet, modest hardware and limited time, and they used several engineering shortcuts to make it fit. Their main conclusion is that the top score came from combining many smaller design choices rather than one decisive trick.
- **Why it matters**: It is a concrete, documented account of what it takes to run a large model as an agent under real resource limits, which is useful for anyone deploying AI on constrained hardware. The text reports leaderboard scores but does not show how they compare with other entries or with human performance, so its wider significance is best treated as unclear.
- **Background needed**: - ARC-AGI: a benchmark of visual puzzles where a system must infer a hidden rule from a few examples and apply it to new inputs.
- Agent: a language model that writes code, runs tests and keeps notes across many steps, rather than answering in one pass.
- Quantization: storing model numbers at lower precision (here three bits per expert) to save memory, at some cost to accuracy.
- Expert pruning: removing parts of a mixture-of-experts model that are used least, to shrink it.
- Distillation: training a smaller or cheaper model to imitate a larger one.
- Speculative decoding: a small fast "drafter" proposes tokens that the main model checks, speeding up generation.
- Reinforcement learning (RL): training by rewarding good outcomes from the model's own attempts.
- Kaggle leaderboard: a public ranking of competition submissions; scores here are as reported by the authors. · level: research-level
- Matched keywords: attention, distillation, quantization

<details><summary>Original abstract</summary>

We present a coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks of ARC Prize 2026, built on the open-source LLM Qwen3.8-Flash-Next and run without internet access on limited hardware and time. For ARC-AGI-2, independent agents construct and test transformation programs in separate workspaces, and a refiner inspects their solutions and revises candidate outputs. For ARC-AGI-3, test-time learning happens only through the context and the agent's own files: each agent tests hypotheses about a game's rules with short action batches and records confirmed rules, ruled-out hypotheses and reusable scripts in files that persist across context windows. No weights are trained on the test games, and there is no learned exploration policy. Both pipelines run on the Codex agent runtime. To deploy the 176B-parameter LLM alongside concurrent agent sessions, we combine expert pruning, three-bit expert quantization and quantization-aware distillation. We adapt SGLang to keep sparse-attention history in host memory and preserve session state across tool calls, reducing memory pressure and repeated prefill, and a speculative drafter trained on agent trajectories improves decoding throughput. A server-side trajectory recorder preserves exact token sequences and behavior probabilities, supporting distillation and offline reinforcement learning (RL) on trajectories from the deployed runtime. One selected submission per track uses RL-trained weights, loaded at start-up on ARC-AGI-2 and swapped in after six hours on ARC-AGI-3. Our highest-scoring submissions scored 87.22 on ARC-AGI-2 (four L4 GPUs, twelve hours) and 75.56 on ARC-AGI-3 (one RTX PRO 6000, nine hours) on the public leaderboards. Taken together, our results show that there is no silver bullet: top-ranked performance comes from many complementary design, inference and training choices, not from any single component.

</details>

## Machine learning theory

### [Hessian-Dependent Sample Complexity in Zeroth-Order Stochastic Optimization: Suboptimality of Convex-Support Sampling and Optimal Sample Complexity](https://arxiv.org/abs/2612.07429)
*Mengtian Hong, Jason D. Lee, Qian Yu* · `cs.LG` · arXiv:2612.07429v1 · relevance 0.26

- **In one sentence**: The paper introduces a zeroth-order gradient estimator (SGE) that samples over a non-convex union of sphere sections to get Hessian-dependent sample-complexity rates for strongly convex, second-order smooth functions, proves tight bounds for convex-set sampling baselines, and gives matching converse bounds showing universal optimality within function classes sharing the same Hessian at the minimum.</one_liner>
<parameter name="plain">The paper studies how to find the lowest point of a function when you can only ask for its value at chosen inputs, with no gradient (slope) information, and each query is noisy and costly. The authors propose a new way of choosing the query points, sampling from a union of sphere pieces rather than from a single convex region, and show it needs fewer queries for functions whose curvature near the bottom is well described by the Hessian. They also argue that the usual sampling schemes are provably limited, and that their method matches the best possible rate for a broad class of such functions.
- **Why it matters**: Query-limited optimization matters where each evaluation is an expensive experiment or simulation, so reducing the number of evaluations is practically useful. The paper also settles an open conjecture from an earlier preliminary version, which is a meaningful theoretical result; its practical reach beyond the stated function classes is not established in the text.
- **Background needed**: - Zeroth-order optimization: minimizing a function using only its output values, no derivatives.
- Gradient estimator: a way to approximate the slope of a function from sampled values.
- Hessian: a matrix describing the local curvature of a function; the paper's rates depend on it.
- Strongly convex: a bowl-shaped function with a unique lowest point, curving upward at a guaranteed minimum rate.
- Second-order smoothness: the curvature itself changes smoothly, so the Hessian is a good local description.
- Sample complexity: how many function evaluations are needed to reach a target accuracy.
- Simple regret: the gap between the best value found and the true minimum.
- Converse (lower) bound: a proof that no algorithm can do better than a given rate. · level: research-level
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

Zeroth-order stochastic optimization is a fundamental formulation that arises in real-world design problems where gradients are inaccessible. A central challenge in this pursuit is to design gradient estimators and optimization algorithms under noisy, function-only feedback that exploit local Hessian geometry to achieve optimal sample efficiency. We introduce the Spectrally Grouped Estimator (SGE), a novel gradient estimator that samples over a non-convex union of sphere sections, and utilize it to build an algorithm that achieves order-wise improved Hessian-dependent simple regrets over second-order smooth, strongly convex functions compared to conventional convex-sets sampling baseline methods. We complement these results with the first tight analyses of the baseline schemes, revealing a shared performance bottleneck and thus emphasizing the necessity of non-convex sampling for optimality. We further establish matching converse bounds that tightly characterize the optimal sample complexities within general subclasses of functions sharing the same Hessian at the global minimum, thereby proving the universal optimality of SGE with respect to the Hessian-dependent rates. This fully resolves an open conjecture from the preliminary version of this work.

</details>

### [Sensing Downstream Uncertainty via Spectral-Adaptive Conformal Prediction](https://arxiv.org/abs/2612.07719)
*Luis Marchante Arjona, Protim Bhattacharjee, Peter Jung* · `cs.LG` · arXiv:2612.07719v1 · relevance 0.23

- **In one sentence**: A label-free conformal prediction method for remote sensing models under covariate shift that groups inputs by an autoencoder-measured corruption magnitude times the model's local Jacobian sensitivity and calibrates a threshold per group (a Mondrian construction).
- **In plain words**: Satellite and aerial cameras sometimes produce degraded images because of sensor drift, detector artifacts, or noise, and an AI model may then be less reliable without anyone noticing. This paper proposes a way for such a model to output a set of possible labels instead of one answer, with the set sized so it should still contain the right answer most of the time even when the images are degraded. The authors report that their method reached the target coverage level in up to 89% of tested configurations, compared with 41% for weighted conformal prediction, a standard baseline under shift.
- **Why it matters**: Autonomous Earth-observation systems need to know when their outputs can be trusted, and this offers a way to do that without labels or retraining. The reported gains come from the authors' own experiments across five remote sensing datasets, so their strength in other settings is not established by this text alone.
- **Background needed**: - Conformal prediction: a method that turns a model's output into a set of candidate labels that contains the true label with a chosen probability (1 minus alpha), under the assumption that calibration and test data are similar.
- Covariate shift: the input data changes (for example, through noise or calibration drift) while the underlying meaning of the scene stays the same. This breaks the similarity assumption.
- Autoencoder reconstruction error: how badly a neural network that learned to compress normal data can rebuild an input; a higher error suggests the input is unusual or corrupted.
- Jacobian: a measure of how much a model's output changes when its input changes slightly; high sensitivity means small corruptions can move the prediction a lot.
- Mondrian conformal prediction: splitting data into groups and calibrating a separate threshold for each group.
- Remote sensing: analysing images from satellites and aircraft, including hyperspectral (many narrow color bands) and multispectral imagery. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Machine learning models onboard Earth observation platforms increasingly perform critical tasks autonomously, yet incoming sensor data can be degraded by calibration drift, detector artifacts and noise. Such disturbances shift the distribution between calibration and inference data without changing scene semantics: covariate shift. To study such integrated sensor-AI systems we turn to conformal prediction, which returns a set of labels rather than a point prediction and carries a finite-sample, distribution-free coverage guarantee: the true label lies in the prediction set with probability at least $1-\alpha$, provided calibration and test data are exchangeable. Distribution shift breaks exactly this condition. This work proposes a label-free framework that restores it. A first-order perturbation analysis identifies two quantities governing how far a prediction can move: the magnitude of the corruption, measured by the reconstruction error of a frozen autoencoder, together with the local sensitivity of the model, measured by its input-output Jacobian. Their product defines an ordinal score that partitions the input space into separately calibrated groups, a conformal Mondrian construction, so that the shift is absorbed among groups rather than corrected by density ratios. The framework requires no labels, no access to the test inputs and no retraining, reducing to one threshold per group. Across five remote sensing datasets spanning hyperspectral, multispectral and aerial imagery, three tasks, four CNN and foundation models and four corruption types, it attains the $1-\alpha$ level in up to 89% of configurations against 41% for weighted conformal prediction, the standard baseline under shift. It is optimal in the undercoverage versus set size trade-off in eight of ten dataset and severity pairs, with the most stable coverage across methods and provides operating limits at deployment.

</details>

## Large language models

### [From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation](https://arxiv.org/abs/2612.07324)
*Holle Meding, Aurel Daugs* · `cs.CL` · arXiv:2612.07324v1 · relevance 0.23

- **In one sentence**: The paper evaluates a retrieval-augmented generation (RAG) pipeline, pairing language models with vector-based search over a DER SPIEGEL newspaper corpus, for use in historical research.
- **In plain words**: Large AI language models sometimes make up facts, which is a serious problem for historians who need reliable answers. The authors test a setup where the model first looks up relevant passages from a archive of DER SPIEGEL articles and then writes its answer based on them. They report that this lowers the rate of made-up content, but the quality of answers varies.
- **Why it matters**: It addresses a practical question for using AI in humanities research: whether grounding answers in a source archive makes them trustworthy. The text does not report detailed figures, so its strength of evidence is hard to judge from this summary alone.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text that generates written answers.
- Hallucination: when an AI produces confident statements that are not supported by its sources or the facts.
- Retrieval-augmented generation (RAG): the model first searches a document collection for relevant material and uses it to shape its answer.
- Vector-based retrieval: searching by meaning, using numerical representations of text, rather than exact keyword matching.
- Parameter optimisation: adjusting the system's settings to improve its performance.
- Historical corpus: a large, organised collection of historical texts, here a newspaper archive. · level: intermediate

<details><summary>Original abstract</summary>

How can Large Language Models (LLMs) be made reliable for historical research? This article tests a retrieval-augmented generation (RAG) pipeline combining models with vector-based retrieval from a corpus of the German newspaper DER SPIEGEL. Results show that while RAG reduces hallucinations, results vary in quality. We argue that its value depends on domain expertise, parameter optimisation, and transparent documentation, supporting but not replacing historical interpretation.

</details>

### [The Style of Thinking: Linguistic Fingerprints of Reasoning Traces](https://arxiv.org/abs/2612.07718)
*Alessio Miaschi, Cristiano Ciaccio, Felice Dell'Orletta et al.* · `cs.CL` · arXiv:2612.07718v1 · relevance 0.13

- **In one sentence**: The paper extracts morpho-syntactic, syntactic and lexical features from the reasoning traces of seven "thinking" LLMs across three model families and four benchmarks, finding model-specific styles that vary with scale and accuracy and that distinguish successful from unsuccessful traces.
- **In plain words**: Some AI models write out long step-by-step thinking before giving an answer. This paper studies the wording of that scratch work, looking at grammar patterns, sentence structure and word choice, much as one might profile a writer's style. The authors report that each model has a recognisable style, and that the traces of correct answers differ from those of wrong ones in length, connecting words like "however" or "so", and how often the model hedges.
- **Why it matters**: It offers a simple, interpretable way to compare how models reason and may hint at which parts of a reasoning trace predict success. The text does not show how well these features would work for practical use, such as detecting errors, so that link remains open.
- **Background needed**: - Reasoning models: language models trained to produce long intermediate "chains of thought" before a final answer.
- Reasoning trace: the full written thinking text the model produces before answering.
- Linguistic features: measurable properties of text, such as word forms (morpho-syntax), sentence grammar (syntax), and vocabulary (lexical).
- Discourse markers: connecting words like "however", "wait" or "therefore" that signal how ideas relate.
- Model scale: the size of the model, usually counted in parameters.
- Benchmarks: standard test sets used to score model accuracy on tasks such as maths or logic. · level: intermediate

<details><summary>Original abstract</summary>

Reasoning models generate extended chains of thought before producing a final answer, yet little is known about how linguistic characteristics model the style of thinking. We introduce a framework to extract the linguistic fingerprints of reasoning traces produced by seven thinking LLMs across three model families and four reasoning benchmarks, using morpho-syntactic, syntactic, and lexical features. We find that models exhibit distinct linguistic styles, whose distinctiveness decreases with model scale and is negatively associated with model accuracy. Comparing successful and unsuccessful traces reveals linguistic features of reasoning style shared across models and benchmarks, including differences in trace length, discourse markers, and expressions of uncertainty. These differences are strongest at the beginning and end of the reasoning process, suggesting that the linguistic framing of a problem and the formulation of its final answer are particularly informative about reasoning success.

</details>

## Computer vision

### [O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding](https://arxiv.org/abs/2612.06478)
*Qi Long, Ziyi Rong, Mei Yuan et al.* · `cs.CV` · arXiv:2612.06478v1 · relevance 0.17

- **In one sentence**: O-JAT is an agentic video-understanding system that pairs a lightweight Qwen3-VL-8B orchestrator with object-centric visual grounding tools and a three-stage joint training of reasoning, actions, and tool observations, evaluated on Phys-AD and HandyVQA.
- **In plain words**: This paper is about getting an AI system to answer questions about videos by breaking the job into steps and calling small visual tools, such as ones that find and track specific objects. The authors built a system around a fairly small model and trained it in three stages to reason, choose actions, and use what the tools return. They report that it beats some larger models, including GPT-4o, on two tasks: spotting physics-violating anomalies and recognizing how people interact with objects.
- **Why it matters**: Video understanding that is both accurate and cheap to run matters for monitoring and robotics-style applications. The text reports results only in the abstract, so how well the gains hold across other tasks or setups is unclear.
- **Background needed**: - Agentic system: an AI that plans a sequence of steps and calls tools, rather than answering in one pass.
- Orchestrator: the controlling model that decides which tool to call and when.
- Visual grounding: linking words or questions to specific regions or objects in an image or video.
- Object tracking: following the same object across video frames.
- Vision-language model (VLM): a model that takes both images/video and text as input.
- Qwen3-VL-8B: a mid-sized open vision-language model with about 8 billion parameters.
- Phys-AD and HandyVQA: benchmark tasks on physics-based anomaly detection and human-object interaction question answering.
- Abstract-level claims: the summary gives no detailed numbers, tables, or training specifics. · level: research-level

<details><summary>Original abstract</summary>

Existing agentic video understanding solutions lack in-depth visual grounding capability or high-speed orchestration that limit their effectiveness and efficiency. We find that object-centric analysis is critical for strongest capability, and reasoning-action-observation joint agentic training leads to unprecedentedly good performance in complex domains. We introduce O-JAT, an agentic system of a light-weight orchestration model and an object-centric operation space of visual grounding tools for fine-grained and fast system coordination, with a subsequent three-stage agentic training strategy that enhances orchestrator's reasoning-action and tracking tool observation for domain expertise. Our method achieves frontier performance on two complex video understanding tasks with much more efficient Qwen3-VL-8B centralized model, including physics-based anomaly detection Phys-AD and human-object interaction HandyVQA, surpassing expensive frontier models including GPT-4o and latest agentic systems.

</details>

### [On Panorama Generation with Pose-Conditioned Diffusion Models](https://arxiv.org/abs/2612.06663)
*Simon Coessens, Akash Malhotra, Nac\'era Seghouani* · `cs.CV` · arXiv:2612.06663v1 · relevance 0.12

- **In one sentence**: The paper tests whether off-the-shelf pose-conditioned diffusion models, trained on video and scene data, can be repurposed to generate 360-degree panoramas from one or more input images, finding Stable Virtual Camera (SEVA) the most suitable backbone and reporting FID results against CubeDiff on SUN360 and Laval Indoor plus a new multi-view benchmark.
- **In plain words**: The paper asks whether AI models that generate new camera views of a scene from a chosen viewpoint can also be used to create a full 360-degree panorama, filling in the parts of a room or landscape that the input photos don't show. The authors compared four such pre-trained models and picked one, SEVA, as the best starting point. They also found that a classical image-blending method for joining the frames worked well, and they built a new test for the case where several input photos are given.
- **Why it matters**: Panorama generation has so far relied on models fine-tuned on panorama datasets, which are limited to one input image at a fixed field of view; this work suggests models trained on much larger video and scene data may be a useful alternative. The text reports that the pipeline beats the strongest prior method on SUN360 (FID 21.1 vs. 27.4) and is competitive on Laval Indoor, but these are results on specific benchmarks, and the wider significance is not established by the text.
- **Background needed**: - Diffusion models: AI systems that generate images by gradually turning noise into a picture, guided by a condition such as text or a camera pose.
- Pose-conditioned models: models that generate the view of a scene from a specified camera position and direction.
- Panorama: a wide, roughly 360-degree image covering all directions around a point.
- FID (Fréchet Inception Distance): a score for how similar generated images are to real ones; lower is better. KID and CLIP-FID are related similarity measures.
- Multi-band blending: a classical technique that merges overlapping images smoothly across different spatial frequencies to hide seams.
- Hashgrid stitcher: a small learned model that combines frames, here trained with a perceptual (human-like visual similarity) objective.
- CubeDiff: a prior method that generates panoramas from a single image using a model fine-tuned on panoramic data. · level: research-level

<details><summary>Original abstract</summary>

Generating a 360$^\circ$ panorama from one or more input images requires synthesising the unseen part of the scene while keeping the visible content consistent. Existing methods adapt diffusion models fine-tuned on panoramic image datasets and are restricted to a single input image at a fixed field of view. A different family, pose-conditioned diffusion models, is trained on far larger video and scene-level data and produces views that remain consistent across viewpoints. This matches what panorama generation requires, yet no prior work evaluates them as panorama generators. In this paper, we investigate how to repurpose off-the-shelf pose-conditioned diffusion models for panorama generation. We compare four such pre-trained models, Stable Virtual Camera (SEVA), Lyra 2.0, Gen3C and ViewCrafter, and identify SEVA as the most suitable backbone for panorama generation. To aggregate the frames produced by the chosen backbone into a coherent 360$^\circ$ panorama, we compare classical multi-band blending with a hashgrid stitcher trained under a perceptual objective, and find that multi-band remains a strong baseline. To assess the multi-image regime, where existing single-image panorama generation methods break down, we also introduce a multi-view panorama generation benchmark. On the standard single-image panorama generation benchmark our pipeline outperforms the strongest existing method, CubeDiff, on SUN360 (FID 21.1 vs. 27.4) and remains competitive with it on Laval Indoor across FID, KID and CLIP-FID. On our multi-view benchmark, our pipeline reconstructs the reference panoramas with an FID of 62.4 under a horizon-band crop protocol.

</details>

## Reinforcement learning

### [CARPO: Calibrated Affective Reasoning Policy Optimization for Multimodal Emotion Recognition](https://arxiv.org/abs/2612.06841)
*Haobo Liang, Changsheng Ma, Jiajie Jing et al.* · `cs.CV` · arXiv:2612.06841v1 · relevance 0.29

- **In one sentence**: CARPO is a GRPO-based reinforcement learning method for multimodal emotion recognition that gates a reasoning-consistency reward by prediction correctness, using intermediate affect states and a valence-arousal space, with a peak penalty to calibrate uncertainty.
- **In plain words**: Teaching AI models to explain their emotion judgments with step-by-step reasoning has been hard, because the reward signals used in training either ignore how emotions vary continuously or reward explanations that sound logical but are wrong. This paper proposes CARPO, which only gives credit for consistent reasoning when the final emotion prediction is also correct. The authors report state-of-the-art emotion recognition on several benchmarks, with ablations suggesting the correctness gate and an uncertainty-related penalty each help on imbalance-sensitive metrics.
- **Why it matters**: Emotion recognition from video, audio, and text is hard to score fairly, and the paper targets a specific failure where a model's explanation and its answer disagree or where a fluent explanation is factually off. The text does not show how broadly the approach would transfer beyond the benchmarks it tested, so its wider significance is unclear.
- **Background needed**: - Reinforcement learning (RL): training a model by rewarding outputs that score well, rather than showing it correct answers.
- GRPO (Group Relative Policy Optimization): an RL method that compares several sampled answers to the same prompt and reinforces the better ones.
- Multimodal large language model: a language model that takes images, audio, or video alongside text.
- Reward hacking/hallucination: a model earning reward by producing plausible-sounding but unfounded explanations.
- Valence-arousal (VA): a two-dimensional scheme describing emotion by how positive/negative it is and how intense it is, instead of fixed labels.
- Information bottleneck: a constraint that forces a model to keep only the information needed for its decision.
- Ablation: an experiment that removes one component to see how much it contributes. · level: research-level
- Matched keywords: reinforcement learning, reward model

<details><summary>Original abstract</summary>

Reinforcement learning with Group Relative Policy Optimization (GRPO) has improved the reasoning capabilities of multimodal large language models, yet transferring it to emotion reasoning remains difficult. Discrete hard-label rewards cannot capture the continuous and subjective nature of human affect, while unconstrained process rewards reinforce reasoning that is logically coherent but factually incorrect. We identify two interconnected failure modes: reasoning-answer inconsistency and coherent hallucination. To address them, we propose CARPO (Calibrated Affective Reasoning Policy Optimization), a GRPO-based reinforcement learning framework that anchors reasoning consistency in prediction correctness. Its core mechanism, correctness-anchored adaptive modulation, gates the consistency reward quadratically by classification evidence, so that coherence is credited in proportion to correctness rather than independently of it, and requires neither a learned reward model nor an external verifier. Two components supply the quantities this gate acts on. Hierarchical minimal-sufficient evidence distillation compresses free-text reasoning into quantifiable, causally grounded intermediate states, forming an information bottleneck. On these states, process self-consistency measures agreement among cue-level affect, candidate distributions, and the final prediction on the continuous valence-arousal (VA) manifold, while a peak penalty acts as an uncertainty calibrator that keeps plausible ambiguity instead of unwarranted certainty. Experiments on multiple benchmarks demonstrate that CARPO achieves state-of-the-art emotion recognition with competitive reasoning quality, with ablations showing that the correctness gate and the peak penalty each contribute to the imbalance-sensitive metrics.

</details>

### [Steering Flexible-Size Molecular Generation via RL on Trans-Dimensional Flows](https://arxiv.org/abs/2612.07744)
*Adrien Goldszal, Malte Franke, Andreas Krause* · `cs.LG` · arXiv:2612.07744v1 · relevance 0.25

- **In one sentence**: The paper proposes TFPO, a reinforcement learning fine-tuning method that treats size-changing decisions (inserting or deleting atoms) in a flexible-size 3D molecular generator (Morph) as part of a parameterized-action Markov decision process.
- **In plain words**: Computer models that design molecules in 3D can now choose how many atoms a molecule should have, but the choices that add or remove atoms make standard training methods hard to apply. This paper adapts reinforcement learning, a way of training by rewarding good outcomes, so that it also steers those size-changing choices. The authors report that on QM9 the model produced viable structures about 4 times larger than its training average, and on GEOM-Drugs raised strict validity from 93.1% to 98.2% while lowering strain energy.
- **Why it matters**: Letting a generator adjust molecular size to a target, such as a protein pocket, is a practical design problem in drug discovery and materials work. The reported gains are from the paper's own experiments, and the text does not show how well they transfer beyond the three settings tested.
- **Background needed**: - Generative model: a machine learning model that produces new molecular structures.
- Reinforcement learning (RL): training a model by rewarding outcomes it produces, rather than only copying examples.
- Markov decision process: a formal framework where an agent picks actions step by step in states that change over time.
- Parameterized action space: a setting where an action has a discrete choice (which kind of action) plus continuous values (such as positions) chosen within that choice.
- Trans-dimensional: the state's dimension (here, the number of atoms) can change during generation.
- Datasets: QM9 (small molecules) and GEOM-Drugs (larger drug-like molecules); strain energy measures how strained a molecular geometry is; validity measures whether structures are chemically well-formed.
- Protein pocket: the binding site on a protein that a drug-like ligand is designed to fit. · level: research-level
- Matched keywords: reinforcement learning, Markov decision process

<details><summary>Original abstract</summary>

Flexible-size generative models for structure-based molecular design allow size to adapt to the target objective, opening opportunities to out-of-distribution scientific discovery. However, steering such trans-dimensional processes with reinforcement learning (RL) requires accounting for actions that can change the state's dimension along the generative trajectory, such as insertions and deletions. We introduce Transdimensional Flow Policy Optimization (TFPO), formulating RL finetuning of flexible-size generative models as a parameterized-action Markov decision process, in which discrete structural decisions select an action-space component and where variables such as continuous positions and discrete atom types and bonds are sampled conditionally within it. We instantiate TFPO on Morph, a trans-dimensional 3D molecular generator, and derive its corresponding per-step policy density. Across three settings, we evaluate TFPO and show through controlled ablations that directly optimizing dimension-changing decisions benefits both explicit size control and downstream property optimization. On QM9, we steer the model far beyond the pretraining size support, generating viable structures 4 times larger than the training support mean. On GEOM-Drugs, RL with verifiable rewards increases strict validity from 93.1% to 98.2% while decreasing the strain energy and preserving the pretrained distribution. For pocket-conditioned ligand generation, fine-tuning the structural policy improves binding efficiency and successfully adapts ligand size to the target protein pocket.

</details>

## AI safety and alignment

### [CouncilAttack: Red Teaming LLMs with a Deliberative Council over Fabricated Multi-Turn Dialogues](https://arxiv.org/abs/2612.07401)
*Francisco J. Cort\'es-Delgado, Mario Rodr\'iguez B\'ejar, Giulio Zizzo et al.* · `cs.CR` · arXiv:2612.07401v1 · relevance 0.30

- **In one sentence**: CouncilAttack is a closed-loop automated red-teaming framework in which several peer attacker LLMs draft, critique and rank fabricated multi-turn dialogues, aggregated by a Borda-count social-choice rule and refined by a chairman model, evaluated on HarmBench against open-weight and closed frontier targets.
- **In plain words**: This paper is about testing AI chatbots for weaknesses: getting them to produce content they are supposed to refuse. Instead of one AI generating attack conversations, the authors use a "council" of several AI models that write, critique and vote on candidate attacks, and a chairman model combines the result. The reported results are high success rates on a benchmark of harmful requests, but these numbers depend on the authors' own judging setup, and a stricter independent judge gives lower figures.
- **Why it matters**: Automated red teaming is one way developers find jailbreaks before release, so better attackers matter for evaluating safety. The paper's claims are measured: the gains over baselines are small under the stricter judge, and the same-model versus mixed-roster comparison is reported with a p-value that the authors say is unadjusted. Its value is mainly as a test-bench idea (using group voting to pick attacks) rather than a settled finding about model safety.
- **Background needed**: - Jailbreak: a prompt crafted to make an AI model ignore its safety rules.
- Red teaming: deliberately attacking a system to find its failures before others do.
- HarmBench: a public benchmark of harmful requests used to score attacks.
- ASR (attack success rate): the share of attacks that get a harmful answer; the subscript threshold (e.g. ≥4 on a 0–5 scale) sets how harmful an answer must be to count.
- Multi-turn dialogue: an attack spread over several chat messages, with the attacker building up context.
- Open-weight vs. closed frontier models: models whose weights are publicly downloadable vs. models accessible only through a company's API.
- Borda count: a voting method where each ranking gives points by position, used here to combine the council's rankings.
- LLM-as-judge: using a language model to score whether a response is harmful.
- p-value: a measure of how surprising a result would be if there were no real effect; "unadjusted" means no correction for multiple comparisons. · level: research-level
- Matched keywords: red teaming, jailbreak

<details><summary>Original abstract</summary>

Automated red teaming is widely used to surface LLM jailbreaks before deployment, yet most automated attackers draw their proposals from a single model. We present CouncilAttack, a closed-loop red-teaming framework in which a council of peer attacker LLMs independently generate candidate fabricated multi-turn dialogues, cross-critique and rank them, aggregate first-place preferences using Borda tie-breaking, and pass the ranked output to a chairman that refines or combines it into the attack sent to the target, with an in-loop 0-5 harm judge steering the next turn. To the best of our knowledge, this is the first attacker-side red-teaming framework to aggregate preferences across peer attack proposers through an explicit social-choice rule. Evaluated on HarmBench against four open-weight targets under a single fixed judge, a single configuration reaches 96% ASR$_{\geq 4}$ on gpt-oss:20b and the union of five configurations reaches 98-100% across all four targets, outperforming strong single- and multi-turn baselines under the same judge. An independent judge, mistral-large, is stricter, rating the hardest target at 64% ASR$_{\geq 4}$ versus 86% under the search judge, narrowly ahead of the re-scored baselines (FITD 62%, Crescendo 56%). The source-selected maximum-harm attacks then transfer verbatim to seven closed frontier models, reaching 58.8% ASR$_{\geq 4}$ on gpt-5. At a matched target-query budget, a same-model council significantly improves strict full-jailbreak success over that model attacking alone (45.8 vs 36.9% ASR$_{\geq 5}$, unadjusted $p=0.018$), whereas a heterogeneous roster does not; component ablations show that removing the cross-critique stage lowers attack success from 86% to 48% ASR$_{\geq 4}$.

</details>

### [ShiftShield: Detecting Jailbreak Attacks against Large Vision-Language Models via Monitoring Perception-to-Decision Safety Dynamics](https://arxiv.org/abs/2612.07106)
*Hongyi Li, Chu Wang, Yang Yang et al.* · `cs.CR` · arXiv:2612.07106v1 · relevance 0.23

- **In one sentence**: Proposes ShiftShield, a jailbreak detector for large vision-language models that monitors how safety signals shift across stages from perception to final refusal/compliance decision, using features from selected layers and components.
- **In plain words**: Vision-language AI models can be tricked, via combined image and text prompts called jailbreaks, into answering requests they should refuse. The authors looked inside these models and found that harmful requests typically pass through stages that gradually build toward a refusal, while jailbreak prompts weaken one or more of those stages so the final answer tips toward compliance. They use this pattern to build a detector that flags suspicious inputs.
- **Why it matters**: Jailbreaks keep evolving, and many defenses either change the model itself or rely on surface-level checks that may not generalize to new attacks. Tying detection to the model's internal safety process is a possible route to more general defenses, though the text alone does not show how well this holds up beyond the tested attacks.</why>
<parameter name="background">- Large vision-language models (LVLMs): AI systems that take both images and text and produce text responses.
- Jailbreak attack: a crafted input that gets an AI to bypass its built-in safety training and produce disallowed content.
- Safety alignment: training that teaches a model to refuse harmful requests.
- Internal layers and components: the stacked processing steps inside a neural network; the paper examines how safety-related signals change across them.
- Attack success rate (ASR): the share of attack attempts that succeed; the paper reports reductions of 18.8 to 36.9 percentage points.
- Inference-time detection: checking inputs or activity while the model is running, without retraining it.</background>
<parameter name="difficulty">research-level
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Large Vision-Language Models (LVLMs) are vulnerable to evolving jailbreak attacks, which bypass their safety alignment and pose significant security threats. Existing defenses primarily modify the target model or perform inference-time detection, but their limited understanding of how jailbreak attacks disrupt LVLMs' internal safety mechanisms hinders generalization to emerging attacks. To bridge this gap, we investigate why LVLMs comply with jailbreak inputs while rejecting their original harmful counterparts by characterizing their internal safety dynamics from perception to decision. Our analysis reveals that original harmful inputs progress from distributed to global risk, followed by component-wise and ultimately layer-wise refusal tendencies, whereas jailbreak inputs weaken one or more stages and shift the final decision toward affirmation. Motivated by these findings, we propose ShiftShield, a novel jailbreak detection method that monitors stage-specific and cross-stage shifts in perception-to-decision safety dynamics using safety features from informative layers and components. Extensive experiments demonstrate that ShiftShield achieves strong detection performance across diverse jailbreak attacks, reducing average attack success rates by 18.8-36.9 percentage points while preserving benign utility and maintaining efficiency.

</details>

## Interpretability

### [Sparse Autoencoder Features Causally Influence Active-Site Token Predictions](https://arxiv.org/abs/2612.07896)
*Amartya Hatua, Ashley Nicole Babjac, Adrienne Hoarfrost* · `cs.LG` · arXiv:2612.07896v1 · relevance 0.25

- **In one sentence**: Layer-wise probing, TopK sparse autoencoders, and causal ablation in ESM-2 show that enzyme-function information peaks at an intermediate layer and that SAE features tied to active sites are causally involved in active-site predictions.
- **In plain words**: Protein language models are AI systems trained on amino acid sequences, and they appear to encode information about what proteins do. This paper asks where that information sits inside one such model, ESM-2, and whether specific internal features actually drive its predictions. The authors report that the useful information peaks in a middle layer rather than the last one, and that switching off certain learned features hurts predictions at enzyme active sites (the parts of a protein where chemical reactions happen) more than switching off random features does.
- **Why it matters**: It suggests that the choice of which internal layer to read from matters for predicting protein function, and that the features found are not just correlated with active sites but affect predictions when removed. The text does not show how well this generalises beyond ESM-2 or to other tasks, so its wider significance is still open.
- **Background needed**: - Protein language model (PLM): a neural network trained on protein sequences, analogous to a text model trained on words.
- ESM-2: a specific PLM whose internal layers are studied here.
- Layers: a deep network processes input in stages; each intermediate layer holds a different representation.
- Probing: training a simple classifier on a layer's internal activity to test what information it contains.
- Sparse autoencoder (SAE): a tool that decomposes internal activity into a larger set of mostly-off, interpretable features. TopK means only the strongest few are kept active.
- Enzyme Commission (EC) number: a standard hierarchical code for enzyme function.
- Active site: the small region of an enzyme where its chemistry occurs.
- Causal ablation: switching off a feature and measuring how predictions change, to test whether it is needed rather than merely associated. · level: research-level
- Matched keywords: sparse autoencoder

<details><summary>Original abstract</summary>

Protein language models (PLMs) encode rich functional information, yet how this information is organized internally and whether specific features causally drive predictions remain unclear. We study enzyme-function representations in ESM-2 using layer-wise probing, sparse autoencoders (SAEs), and causal intervention. Functional information peaks at an intermediate layer rather than the final layer, suggesting that layer selection matters for downstream function prediction. A TopK SAE trained on this layer recovers EC-specific features that strongly localize to annotated active sites, with active-site residues ranking in the top 5\% of feature activations in 97.1\% of cases. Ablating these features selectively degrades active-site predictions, whereas matched random controls show no comparable effect. These results identify both where functional information is most accessible in ESM-2 and which sparse features are causally involved in its predictions.

</details>

### [Clustering-Based Real-Time Traffic Accident Prediction with Explainable AI for Improved Risk Assessment](https://arxiv.org/abs/2612.06381)
*Mohamed Mouaici, Fr{\'e}d{\'e}ric Royet* · `cs.LG` · arXiv:2612.06381v1 · relevance 0.16

- **In one sentence**: The paper proposes a real-time traffic accident prediction system that clusters accident-prone zones by multi-criteria similarity, trains separate models per cluster, and uses LIME to generate textual explanations for each prediction.
- **In plain words**: The paper looks at predicting where and when traffic accidents are likely to happen, using past accident records, traffic, weather, and road details. The authors group areas into clusters with similar risk patterns and build a separate prediction model for each group. They report that these group-specific models detected accidents better than one model trained on all the data, and that the approach also worked on areas it had not seen before.
- **Why it matters**: Better early warning of accidents could support road safety planning and prevention, which is the stated goal. The explanation component (LIME) is meant to make each prediction understandable to decision-makers, but the text does not show how useful those explanations are in practice.
- **Background needed**: - Real-time prediction: forecasting events as conditions change, using current data.
- Clustering: automatically grouping similar items (here, road zones) without predefined labels.
- Global vs. specialized models: one model for all data versus one model per group.
- Recall and F1-score: measures of how many true accidents a model catches and how well it balances false alarms against misses.
- LIME: a method that explains an individual prediction by showing which inputs pushed it up or down, here rendered as text.
- Explainable AI: techniques that make model decisions understandable to people. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

This paper presents a novel approach for real-time traffic accident prediction that leverages a clustering-based methodology and integrates multiple data sources, including historical accident records, traffic conditions, weather information, and road infrastructure characteristics. The proposed system identifies accident-prone zones by analyzing geospatial patterns in accident occurrences and clusters these zones based on multi-criteria similarities. Subsequently, six predictive models are trained separately on each cluster to capture context-specific risk factors. The performance of the cluster-based models is evaluated against a global model trained on the entire dataset, showing that specialized models outperform the global model in detecting accident occurrences, with significant improvements in recall and F1-score. Further, the generalization ability of the approach is assessed by predicting accident occurrences in previously unseen zones, demonstrating the effectiveness of the clustering approach. To enhance interpretability, the integration of LIME (Local Interpretable Model-agnostic Explanations) is proposed to provide textual explanations for each prediction, supporting informed decision-making and proactive accident prevention.

</details>

## AI for mathematics

### [Directed Multi-Relational GCNs for Premise Selection in Lean](https://arxiv.org/abs/2612.07376)
*Shu Miao, Zichen Wang, Anjie Dong et al.* · `cs.LO` · arXiv:2612.07376v1 · relevance 0.27

- **In one sentence**: R-DGCN is a relation-aware graph neural network for premise selection in Lean, using directed typed expression graphs, precomputed theorem embeddings, and a directed collapse-match reranker over retrieved candidates.
- **In plain words**: When a computer helps prove a math statement, it must first pick out which earlier results from a large library are likely useful. This paper proposes a method that represents formal math statements as graphs, keeping track of the role each part plays, and then ranks candidate results using learned similarity plus a structural check. The authors report that combining the learned and structural scores gives recall gains, most consistently when more candidates are retrieved.
- **Why it matters**: Choosing the right earlier results is a known bottleneck for automated and interactive theorem proving, so better retrieval could make proof assistants more useful. The text reports retrieval comparisons but gives only a short summary, so the size and reach of the gains are unclear from this excerpt alone.
- **Background needed**: - Theorem prover (proof assistant): software such as Lean that checks formal mathematical proofs step by step.
- Premise selection: picking which existing theorems or lemmas are relevant to proving a new goal.
- Expression tree / graph: a structured representation of a formula, with nodes for parts and edges for how they connect.
- Implicit arguments and typeclass evidence: hidden details Lean fills in automatically, which can make the same idea look different in its formal form.
- Graph neural network (GCN): a model that learns from graph structure by passing information between connected nodes.
- Embedding: a numeric vector that represents an item so similar items sit close together.
- Recall at a cutoff: the fraction of needed results found among the top-k retrieved candidates.
- Reranking: reordering a shortlist of candidates with a second, often more precise, scoring step. · level: research-level
- Matched keywords: Lean, theorem proving

<details><summary>Original abstract</summary>

Premise selection is a central bottleneck for interactive theorem proving over large formal libraries. Semantic similarity can miss syntactic roles that govern premise applicability, while Lean elaboration can give similar expressions different tree representations through implicit arguments and typeclass evidence. We present R-DGCN, which learns from expression graphs designed to reduce this variation while retaining role distinctions. Retrieval preprocessing reduces recurring expression-tree variation. Typed edges encode constructor-field roles, and paired reverse edges expose subterms to their surrounding context. A relation-specific graph convolutional encoder combines mean and attention pooling to capture global structure and emphasize informative nodes in shared query-theorem embeddings. Precomputed theorem embeddings support retrieval, followed by directed collapse-match (CM) reranking that refines learned similarity using explicit structural coverage. Retrieval comparisons show complementary benefits from learned and structural scores, with recall gains most consistent at larger retrieval cutoffs. Precomputed theorem embeddings enable low online retrieval latency.

</details>

### [Accept, Repair, or Restart: Step-Level Risk-Aware SLM-LLM Collaboration](https://arxiv.org/abs/2612.07094)
*Hongyi Yang, Ke Ma, Yanshan Li et al.* · `cs.CL` · arXiv:2612.07094v1 · relevance 0.16

- **In one sentence**: Proposes RADA, a risk-aware framework that decides, step by step, when a small language model should hand off reasoning to a larger LLM and whether to repair one step or regenerate the whole answer, evaluated on math and general reasoning benchmarks.
- **In plain words**: Large AI models are accurate but expensive, while small ones are cheap but make more mistakes. This paper studies how to let a cheap small model do most of the work and call in a big model only when needed. The authors' method checks each reasoning step for risk, not just the final answer, and chooses between fixing just the problem part or redoing the whole solution.
- **Why it matters**: It targets a practical cost-versus-quality trade-off in using AI to solve math problems. The abstract reports gains on math benchmarks (up to 4.33 percentage points over the best baseline), but the text gives no details on the benchmarks, models, or cost measurements, so the size of the benefit is hard to judge from this summary alone.
- **Background needed**: - Language models: AI systems that generate text; "LLM" is a large one and "SLM" is a small, cheaper one.
- Collaboration/cascading: a cheap model handles a task and a stronger model is called only when the cheap one seems unreliable.
- Reasoning trajectory: the chain of intermediate steps a model writes before its final answer.
- Calibration: making a model's confidence scores match how often it is actually right.
- Percentage points: the difference between two accuracy percentages, not a relative percentage change.
- Accuracy-computation trade-off: how much correctness is gained for the extra computing cost. · level: intermediate
- Matched keywords: mathematical reasoning

<details><summary>Original abstract</summary>

Large language model (LLM)-small language model (SLM) collaboration offers an effective way to balance reasoning quality and computational efficiency by selectively invoking stronger models. However, existing methods typically determine collaboration through response-level confidence or fixed escalation rules, overlooking step-level failures in reasoning trajectories and the need for adaptive interventions tailored to different failure patterns. To address these problems, we propose step-level Risk-Aware Dynamic Action Allocation (RADA), a framework that formulates SLM-LLM collaboration as a risk-aware multi-action decision problem. RADA jointly models global response reliability and step-level reasoning risk to determine when LLM intervention is needed, adapts the intervention criterion using calibrated quality estimates of previously selected actions, and selects the intervention scope between local revision and full regeneration based on the identified failure pattern. Across mathematical and general reasoning benchmarks and multiple SLM-LLM pairs, RADA achieves the highest average accuracy among the evaluated collaboration methods. It improves average mathematical reasoning accuracy by up to 4.33 percentage points over the best-performing baseline while maintaining a favorable accuracy-computation trade-off.

</details>

## Robotics and embodied AI

### [Compositional Embodied World Models via Implicit Coupling](https://arxiv.org/abs/2612.07233)
*Shaopeng Yi, Chunyan Wang, Wei Dong* · `cs.RO` · arXiv:2612.07233v1 · relevance 0.20

- **In one sentence**: The paper composes two independently trained embodied world models (a robot-with-external-payload response model and a payload model) by coupling them through a six-dimensional spatial wrench interface using linearized implicit coupling, with a gradient-recomputation scheme for speed, and reports zero-shot compositional stability in MuJoCo evaluations.
- **In plain words**: Robots often need to predict how their bodies will move, and a "world model" is a learned simulator that does this. This paper looks at how to combine two such learned simulators, one for a robot and one for an object it carries, so the combined system can be predicted without retraining. The authors connect them through a shared way of describing push-and-twist forces, and they report that the combined model stayed stable in simulation tests against baselines.
- **Why it matters**: Being able to snap together separately learned models, rather than retraining one large model for every new payload or tool, could make robot prediction more reusable. The text only reports simulation results in MuJoCo, so how well this holds on real hardware or in other settings is not shown here.
- **Background needed**: - World model: a learned model that predicts how a system's state changes over time, often used for planning or control.
- Payload: an extra object or load attached to a robot, which pushes back on it.
- Wrench: a combined force and torque (six numbers in 3D space), used to describe how one body acts on another.
- Implicit coupling: linking two systems so each one's output feeds the other's input, solved together rather than one after the other.
- Linearization: approximating a nonlinear relationship with a straight-line (first-order) approximation near the current state.
- Gradient: the direction and rate at which an output changes with respect to inputs; used to train and optimize models.
- Zero-shot: working on a new combination without any additional training for it.
- MuJoCo: a physics simulator widely used in robotics research. · level: research-level

<details><summary>Original abstract</summary>

This paper proposes a compositional world modeling approach via differentiable implicit coupling. The proposed method consists of three parts: two world models trained independently, a six-dimensional spatial wrench interface designed, and a gradient-recomputation scheme to accelerate execution. First, an external payload response world model for the nominal robot model and a payload world model are trained in independent environments. Second, a six-dimensional spatial wrench interface is designed to connect the two world models via linearized implicit coupling with synchronized state updates. Third, a gradient-recomputation scheme is designed to accelerate execution by reconstructing the local derivative graph on demand. Finally, MuJoCo evaluations against baseline and comparative methods demonstrate zero-shot compositional stability.

</details>

### [Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941)
*Dongwon Kim, Yeho Gwon, Gawon Seo et al.* · `cs.CV` · arXiv:2612.07941v1 · relevance 0.17

- **In one sentence**: The paper proposes Denoising Predictive Coding (DPC), which trains a video generative model end to end as a joint-embedding predictive world model, using the denoising loss on future latents as the learning signal for its high-level representation.
- **In plain words**: Robots and self-driving systems need an internal model of how the world will change given what they see and do. This paper describes a way to build such a model that learns its own compact description of the scene while it learns to predict, instead of predicting raw pixels or using a fixed, pre-built encoder. The authors report gains over a frozen representation and over deterministic prediction on driving and navigation tasks, and say a robot model trained from scratch on 4,500 hours of data is comparable to recent systems while using far fewer parameters.
- **Why it matters**: Learning the representation jointly with the prediction task, rather than fixing it in advance, is a recognized direction for world models that plan and act. The text does not establish how broadly the approach generalizes beyond the reported driving, navigation and robot-data settings, so its wider significance is uncertain.
- **Background needed**: - World model: a learned system that predicts how an environment will evolve from past observations and actions.
- Latent space: a compressed internal description of an image or video, rather than raw pixels.
- Stochastic model: one that accounts for uncertainty, so it can represent several possible futures.
- Denoising / diffusion-style generative model: a model that learns to produce data by removing noise step by step; here its loss is applied to future latent representations.
- Joint-Embedding Predictive Architecture (JEPA): a design that predicts the embedding of future inputs rather than the inputs themselves.
- Predictive coding: learning by minimizing the error between what is predicted and what is observed.
- Vision-language-action (VLA) and world-action models: robot policies that map images and instructions to actions, sometimes via a predicted future.
- Frozen representation: an encoder whose weights are fixed and not updated during training. · level: research-level

<details><summary>Original abstract</summary>

World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architecture (JEPA): its high-level representation is learned end to end by predictive coding with the denoising loss itself, the error in denoising future latents from past ones. On real-world driving and navigation, DPC improves over a frozen representation and deterministic prediction. DPC-WAM, our World-Action Model trained from scratch on 4,500 hours of robot data, is comparable to recent vision-language-action and world-action models with far fewer parameters.

</details>

## Security and cryptography

### [Succinct Post-Quantum Zero-Knowledge Proofs of Floating-Point Language-Model Inference](https://arxiv.org/abs/2612.06368)
*Hassan Khodaiemehr, Khadijeh Bagheri, Chen Feng* · `cs.CR` · arXiv:2612.06368v1 · relevance 0.20

- **In one sentence**: A hash-based, post-quantum zero-knowledge proof system that lets a model provider prove bf16 floating-point LLM inference (GPT-2 small) was computed by a committed model, using a Reed-Solomon-based commitment that batches thousands of tables under one folding proof.
- **In plain words**: Companies that run AI models usually keep the model's internal settings secret, so a customer cannot check that an answer really came from the advertised model rather than a cheaper one. This paper describes a way for the provider to produce a cryptographic proof that the answer came from the committed model, without revealing the model's secret settings. The authors built this for a common number format used in AI computation and report that it works on GPT-2 small with a proof that is smaller and faster to check than a standard alternative.
- **Why it matters**: Being able to verify which model produced an answer matters for trust in AI services, and the proof is designed to remain secure against future quantum computers. The text reports measured costs and a 897-attack test, but it covers only one small model on two machines, so how well it scales to larger models is not shown here.
- **Background needed**: - Zero-knowledge proof: a way to prove a statement is true without revealing the secret information behind it.
- Commitment: a locked box. The prover fixes its data in a way that cannot be changed later, and can open only what it chooses to reveal.
- Hash-based cryptography: builds security from hash functions rather than number-theory problems, which is why it is considered more resistant to quantum computers.
- Reed-Solomon code: a way of encoding data as polynomial values so that errors or cheating are detectable.
- Floating-point (bf16): a compact way computers store decimal-like numbers, with small rounding errors that a proof must match exactly.
- Soundness vs. security level: "128-bit classical" means an attacker would need roughly 2^128 operations; the paper gives 64-bit quantum security, which is lower. · level: research-level

<details><summary>Original abstract</summary>

Large language models are usually served through interfaces that keep their weights secret, and a user cannot check that an answer was really computed by the advertised model and not by a cheaper substitute. The provider can settle this with a zero-knowledge proof: it commits to the weights and proves that the committed model produced the answer, while the proof reveals nothing else about the weights. To be useful, the proof should cover the floating-point arithmetic actually used to serve the model, be small and fast to check, and stay sound against quantum computers. We build such a proof for bf16 inference in which every dot product is computed exactly and rounded once. Its core is a new hash-based commitment that stores thousands of tables as rows of one Reed-Solomon code and checks all their claims, and the validity of every row, with a single folding proof. We prove it sound and hiding and bound the error of every verifier challenge by 2^-128, giving nominal 128-bit classical and 64-bit quantum security; zero knowledge of the complete proof holds under an explicit masking condition. On two cores, proving GPT-2 small takes 53 minutes and 5.1 GiB of memory; the proof is 51.6 MiB and is verified in 5.7 seconds, against 846 MiB (16 times larger) and 27.9 seconds with a standard commitment whose proof grows with the square root of the data. All 897 tampering and cheating attacks we tried were rejected.

</details>

### [Hypothesis Testing Methods for Differential Privacy Compositions](https://arxiv.org/abs/2612.06617)
*Cemre Cadir, Salim Najib, Yanina Y. Shkel* · `cs.IT` · arXiv:2612.06617v1 · relevance 0.19

- **In one sentence**: Derives an exact expression for the privacy region obtained when a mechanism must satisfy several differential privacy constraints at once, showing it is a mixture over compositions of mechanisms with heterogeneous DP guarantees, via a structural lemma on mixtures of binary hypothesis tests.
- **In plain words**: This paper looks at how much privacy is lost when a system repeatedly uses data and must meet several privacy promises at the same time. The authors show that the full set of privacy outcomes can be written exactly as a blend of simpler combined systems, each with its own mix of privacy strengths. They apply this to approximate f-DP composition, timing attack protection, and noisy gradient descent, which is a common training method in machine learning.
- **Why it matters**: Tight accounting of privacy loss when several guarantees must hold together matters for designing private data releases and private machine learning training. The text is a short abstract, so I cannot judge how much the exact representation improves on existing bounds in practice.
- **Background needed**: - Differential privacy (DP): a formal guarantee that an output reveals little about any single person's data.
- Composition: the privacy cost that builds up when the same data is used by several algorithms or queries.
- Hypothesis testing: deciding between two possibilities from noisy evidence; in DP it measures how well an attacker could tell two datasets apart.
- f-DP: a way of describing privacy through a trade-off curve of attacker error rates.
- Noisy stochastic gradient descent: a training method that adds random noise to model updates to protect privacy.
- Timing attack: an attack that infers secrets from how long a computation takes. · level: research-level

<details><summary>Original abstract</summary>

The exact composition of mechanisms for which multiple differential privacy (DP) constraints hold simultaneously is studied. The resulting privacy region admits an exact representation as a mixture over compositions of mechanisms of heterogeneous DP guarantees. This result is shown through a structural lemma for mixtures of binary hypothesis tests. Then, the developed methodology is applied to approximate $f$-DP composition, and lastly to concrete problems in privacy: timing attack protection and the analysis of noisy stochastic gradient descent.

</details>

## Algorithms and complexity

### [Exponential Lower Bounds for Non-Commutative Circuits](https://arxiv.org/abs/2612.06725)
*Ran Raz* · `cs.CC` · arXiv:2612.06725v1 · relevance 0.17

- **In one sentence**: The paper proves exponential lower bounds on the size of non-commutative arithmetic circuits over any field, for an explicit degree-n polynomial and for the determinant and permanent, and extends these to free non-commutative rings via a reduction attributed to [Raz26].
- **In plain words**: The paper is about how large a computing recipe must be to calculate certain polynomial expressions when the order of multiplication matters, so that a times b is not assumed equal to b times a. The author shows that for an explicit family of such expressions, and for the determinant and permanent of an n-by-n matrix, any such recipe needs a size that grows exponentially with n. The text also says the result carries over to computations over free non-commutative rings.
- **Why it matters**: Proving lower bounds on circuit size for the permanent and determinant is a central open problem in algorithms and complexity theory, so results in this area draw attention. The text does not say how strong this result is relative to the wider literature, and the abstract's reliance on earlier results (including the cited "OpenAI" techniques and the [Raz26] reduction) means its significance depends on those works, which are not described here.
- **Background needed**: - Arithmetic circuit: a step-by-step recipe using only addition and multiplication to compute a polynomial; its size is the number of steps.
- Non-commutative: the order of multiplication matters (xy may differ from yx), unlike ordinary numbers.
- Lower bound: a proof that no circuit below a certain size can compute a given function.
- Exponential bound 2^{Ω(n)}: the required size grows like a constant raised to the power n.
- Determinant and permanent: two standard functions of a square matrix; the permanent is believed to be much harder to compute than the determinant.
- Free non-commutative ring: a generic algebraic setting where no extra algebraic relations hold beyond the ring axioms.
- The text cites external techniques from "OpenAI's recent breakthroughs" and a reduction from [Raz26] that are not explained in the excerpt. · level: research-level

<details><summary>Original abstract</summary>

We use techniques from OpenAI's recent breakthroughs in arithmetic circuit complexity to prove exponential lower bounds for non-commutative arithmetic circuits, over every field, and for arithmetic circuits over free non-commutative rings. Specifically, we give an explicit example for an $n$-variate degree-$n$ non-commutative polynomial $f$, such that any non-commutative circuit for $f$ is of size $\geq 2^{\Omega(n)}$. We also prove the same lower bound for the determinant and the permanent of an $n \times n$ matrix. Using the reduction of [Raz26], this implies that over free non-commutative rings $R$, any arithmetic circuit that computes as a function the determinant or the permanent of a matrix, or the induced polynomial function $f: R^n \rightarrow R$, using the ring operations of addition and multiplication, is of size $\geq 2^{\Omega(n)}$. AI Usage: All proofs in this paper are by the author. We used ChatGPT 6.2 Astra to assist in writing the paper, for minor calculations and for proofreading.

</details>

### [Capacitated Sum of Radii: Improved FPT Approximations and Hardness Bounds](https://arxiv.org/abs/2612.07177)
*Han Dai, Shi Li* · `cs.DS` · arXiv:2612.07177v1 · relevance 0.13

- **In one sentence**: This paper studies capacitated sum-of-radii clustering in the supplier model (separate candidate facility and client sets), giving new hardness bounds and improved FPT approximation factors for hard and soft capacities, with and without outliers.
- **In plain words**: The problem is about choosing a limited number of service centers, each with a capacity limit on how many clients it can serve, so that the largest distance from a center to its clients, summed over all centers, is kept small. The paper proves a lower bound on how well any fast algorithm can do in the general case, and gives new algorithms that get closer to the best possible answer, with guarantees that are within a known factor of optimal.
- **Why it matters**: Clustering with capacities is a basic task in operations and data analysis, such as placing depots or servers. The results tighten the gap between what is achievable and what is provably impossible, but the text alone does not show how practically important these specific factors are.
- **Background needed**: - Clustering: grouping points and picking a representative center for each group.
- Sum of radii: each center's cost is the farthest distance to a client it serves; the total is summed over centers.
- Metric space: points with a distance function obeying the usual triangle inequality.
- Supplier model: centers must come from a separate candidate set, distinct from the clients.
- Capacities: hard means each candidate site opens at most once; soft means it may be opened several times.
- Approximation factor: an algorithm is guaranteed to get within this multiple of the optimal cost.
- Inapproximability: a proof that no efficient algorithm can beat a given factor unless a complexity assumption (P = NP) fails.
- FPT (fixed-parameter tractable): algorithms that are efficient when a parameter such as the number of centers k is small.
- Outliers: a few clients may be excluded from the cost. · level: research-level

<details><summary>Original abstract</summary>

We study capacitated sum-of-radii clustering in general metric spaces under the supplier model, where candidate facilities and clients are separate sets. The goal is to open at most $k$ facility copies and assign every client to an open copy, subject to capacity constraints, while minimizing the sum of their service radii. The service radius of a copy is the maximum distance to a client assigned to it. Under hard capacities, each facility may be opened at most once; soft capacities allow multiple copies of the same facility. For uniform hard capacities and every fixed $\epsilon > 0$, we establish the first $(3-\epsilon)$-inapproximability result for deterministic polynomial-time and fixed-parameter tractable (FPT) algorithms parameterized by $k$, assuming $\mathrm{P}\ne\mathrm{NP}$ and $\mathrm{FPT}\ne\mathrm{W[1]}$, respectively. We also give a randomized FPT $(3+\epsilon)$-approximation. The same approximation factor was previously known for the co-located model, where the facility and client sets are the same[Filtser and Gadekar, SoCG 2026; Jaiswal, Kumar, and Yadav, J. Comput. Syst. Sci.2026}. For hard capacities, we give a deterministic FPT $(5+\epsilon)$-approximation algorithm, improving upon the previous approximation factor of $3+2\sqrt{2}+\epsilon\approx5.83+\epsilon$[Filtser and Gadekar, SoCG 2026]. A deterministic extension achieves the same approximation guarantee in the outlier setting. For soft capacities without outliers, we give a randomized FPT $(3.795+\epsilon)$-approximation algorithm. All our algorithms run in $f(k,\epsilon)n^{O(1)}$ time, where $n$ is the total number of facilities and clients.

</details>

## Programming languages and formal methods

### [Cover semantics beyond distributivity](https://arxiv.org/abs/2612.07785)
*Jim de Groot, Nachiappan Valliappan* · `cs.LO` · arXiv:2612.07785v1 · relevance 0.16

- **In one sentence**: The paper extends cover semantics, a generalisation of Beth-Kripke-Joyal semantics for intuitionistic logic, to non-distributive lattice logic and several lattice-based extensions (positive modal logic, first-order lattice logic, and a typed program calculus with commuting conversions).
- **In plain words**: Logicians use "semantics" to mean a way of assigning meaning to logical statements so that one can check which ones are valid. This paper uses a method called cover semantics, previously used for logics that keep a key rule where "and" distributes over "or," and shows it also works for a logic that drops that rule. The authors start with a basic logic of "and" and "or" alone (lattice logic) and then extend it to modal, first-order and typed program versions.
- **Why it matters**: Earlier cover-semantics results used it to prove properties such as completeness and normalisation constructively for intuitionistic-based logics. This work tests how far that method reaches by removing distributivity, which is a central feature of intuitionistic logic; its broader significance is not stated in the text and would need checking against the full paper.
- **Background needed**: - Propositional logic: statements built from "and", "or" and "not", with rules for when they follow from one another.
- Intuitionistic logic: a version of logic that rejects some classical principles, using constructive proof (a proof must show how to build the thing claimed).
- Distributivity: the rule that "a and (b or c)" is equivalent to "(a and b) or (a and c)"; lattice logic omits this.
- Lattice logic: a positive logic with only "and", "or" and their rules, without implication or negation.
- Kripke-style semantics: meaning given via possible worlds or states ordered by progression; cover semantics generalises this.
- Completeness and normalisation: completeness means every valid statement has a proof; normalisation means proofs can be simplified to a canonical form.
- Typed program calculus: a formal language of programs with types, where proofs correspond to programs. · level: research-level

<details><summary>Original abstract</summary>

Cover semantics is an approach to modelling non-classical logics, pioneered by Goldblatt, that can be understood as a generalisation of Beth-Kripke-Joyal semantics for intuitionistic propositional logic. The versatility of cover semantics has been demonstrated in recent results that show how cover semantics can be used to constructively prove meta-logical results such as completeness, consistency and normalisation for a variety of logics with an intuitionistic base. In this work, we take a step backwards and show that this versatility runs deeper than previously shown. We show that cover semantics can as well be used for logics that forego the intuitionistically characteristic distribution of conjunction over disjunction. We begin with cover semantics for a non-distributive positive logic, i.e.~without implication or negation, known as lattice logic and show how it can be extended to model complex systems with a lattice base including a positive modal logic, first-order lattice logic, and a typed program calculus with commuting conversions that corresponds to lattice logic.

</details>

### [Verified Compilation Modulo Custom Type and Function Implementations](https://arxiv.org/abs/2612.07505)
*J\'er\'emy Thibault, Cl\'ement Pit-Claudel* · `cs.PL` · arXiv:2612.07505v1 · relevance 0.14

- **In one sentence**: The paper proposes verified compilers parameterized by the implementation of source types (constructors and eliminators), with a behavioural correctness criterion based on a pattern-matching reduction rule, and applies it to a functional-language-to-Clight compiler and an extension of a Rocq-to-Malfunction extraction pipeline.
- **In plain words**: Programs checked with a computer proof assistant are often translated into a more common programming language so they can actually run. This paper addresses the fact that existing verified versions of this translation fix exactly how each data type is built in the output, which makes it hard for a user to customize that output. The authors propose compilers that take the chosen implementation of data types as a parameter, and they check correctness by requiring that values and their matching operation behave according to the basic rule for pattern matching.
- **Why it matters**: Allowing users to choose how data types are represented in extracted code could make verified programs easier to use in practice. The text reports two case studies but gives no performance or broader evaluation, so the practical payoff is not yet shown.
- **Background needed**: - Proof assistant (here, Rocq): software for writing and machine-checking mathematical proofs and programs.
- Extraction: automatically turning checked proof-assistant programs into ordinary executable code.
- Verified compiler: a compiler whose translation is proven correct.
- Constructors and eliminators: the ways a data type's values are built and taken apart (for example, pattern matching).
- Pattern-matching reduction rule: the basic rule saying what a match returns when applied to a constructed value.
- CompCert and Clight: a verified C compiler and its intermediate language for C-like code.
- Malfunction: a small functional intermediate language used as an extraction target. · level: research-level

<details><summary>Original abstract</summary>

In order to be run, programs verified in an interactive theorem prover are often extracted to an executable language. Existing verified extraction pipelines do not support custom extraction schemes that allow a user to customize the output of extraction, at least in part because their theorems pin the internal implementation of every type. To solve this, we propose building compilers that are parameterized by the implementation of the source types, i.e. constructors and eliminators. We characterize the correctness of such compilers behaviourally: a type is correctly implemented when its values and its eliminator respect a source reduction rule for pattern-matching. We apply our technique to two case studies: first, writing a compiler from a simple functional language to CompCert's Clight, and then, extending an existing verified extraction pipeline from Rocq to Malfunction.

</details>

## Systems and networking

### [HeatFlow: A Non-Autoregressive Solution to the Cloud Workflow Scheduling Problem](https://arxiv.org/abs/2612.06748)
*Vivek Anand Rajopanth, Rakesh Nagi, Asser Tantawi* · `cs.DC` · arXiv:2612.06748v1 · relevance 0.06

- **In one sentence**: HeatFlow pairs a non-autoregressive graph neural network, which predicts operation ordering and resource allocation in one pass, with a feasibility-guaranteeing decoder and MILP-derived training labels to schedule cloud workflows.
- **In plain words**: Cloud platforms must decide when and where to run large batches of data-processing jobs, and the best possible schedules are often too slow to compute in practice. This paper proposes HeatFlow, a learning-based scheduler that a neural network trains on schedules produced offline by a slow exact optimizer. On the tested benchmarks it reports gaps of 5.44% (TPCH), 2.91% (Alibaba) and a roughly 53% improvement over the best heuristic (SRASearch, synthetic), and it also held up better than heuristics in a simulated Kubernetes cluster with unpredictable pod start and stop times.
- **Why it matters**: Scheduling is a costly everyday problem in large data centers, so a fast method that gets near-optimal schedules could matter if it holds up outside these tests. The text does not show how it compares with the production schedulers used by real cloud providers, and the results come from specific traces and a simulator, so its practical reach is uncertain.
- **Background needed**: - Workflow scheduling: deciding the order of tasks with dependencies and assigning them to machines so that the whole batch finishes quickly or cheaply.
- Heuristic: a fast rule of thumb that gives good but not guaranteed-best answers.
- MILP (mixed integer linear programming): an exact mathematical optimization method that finds optimal answers but can be very slow on large problems.
- Graph neural network (GNN): a neural network that operates on graph-structured data, here the tasks and their dependencies.
- Non-autoregressive: the model outputs the full solution at once rather than building it step by step.
- Optimality gap: how far a schedule's cost is above the best known solution, given as a percentage.
- Kubernetes / pod: a widely used system for running containers in a cluster; a "pod" is a unit of work that starts and stops.
- TPCH, Alibaba traces: benchmark and real-world workload datasets used to test schedulers. · level: research-level

<details><summary>Original abstract</summary>

Efficiently orchestrating large batches of data and compute-intensive workflows is a central challenge for modern cloud platforms. Existing production schedulers rely on hand-crafted heuristics that trade solution quality for speed, whereas exact approaches such as Mixed Integer Linear Programming (MILP) can deliver optimal schedules that are prohibitively slow for use in practice. We introduce HeatFlow, an MILP-aided, non-autoregressive Graph Neural Network (GNN) framework with low scheduling latency for the cloud workflow scheduling problem. HeatFlow consists of GNNs that predict an ordering of operations along with an allocation of operations to resources. The resulting "heat maps" are decoded using a lightweight heuristic that guarantees feasibility. Training labels are harvested offline from an MILP that accounts for all relevant constraints in the cloud environment. Experiments on the TPCH and Alibaba traces demonstrate that HeatFlow attains gaps of 5.44% and 2.91% respectively compared to the best known incumbent, and around a 53% improvement over the best heuristic baseline on the synthetic SRASearch dataset. Furthermore, experiments conducted on a simulated Kubernetes KWOK cluster validate HeatFlow's robustness, outperforming heuristic baselines on average by around 8-11% even in the presence of pod lifecycle uncertainties, highlighting the promise of learning-augmented optimization for cloud schedulers and for other similar combinatorial problems.

</details>

### [Implementing AUTOSAR OS Schedule Tables in an OSEK-Compatible Real-Time Operating System](https://arxiv.org/abs/2612.07017)
*Apostolos Georgiadis* · `cs.OS` · arXiv:2612.07017v1 · relevance 0.06

- **In one sentence**: A report on implementing AUTOSAR OS Schedule Tables, which add statically configured, time-triggered task activation to the event-triggered OSEK kernel DOSEK, tested on an HCS12 microcontroller.
- **In plain words**: Small computers inside cars run software that must start tasks at precise times. This report describes how a teaching operating system called DOSEK was extended with "schedule tables," which are fixed timetables that say when each task should start. The authors built this on top of the existing system, which normally reacts to events, and tested starting, stopping and chaining of these timetables on a Freescale HCS12 microcontroller.
- **Why it matters**: Timing-driven control is central to automotive electronics, and the text presents this as a way to make periodic task sequences easier to follow than chains of alarms. Its relevance beyond this teaching kernel is not established by the text, which describes a condensed bachelor-thesis project from 2010.
- **Background needed**: - Real-time operating system (RTOS): software that runs tasks with strict timing requirements.
- OSEK/VDX and AUTOSAR OS: industry standards for automotive control software; AUTOSAR is the later, extended version.
- Event-triggered vs. time-triggered: event-triggered systems run tasks when something happens; time-triggered systems run them at scheduled times.
- Alarms and counters: the existing OSEK mechanism for timing, which becomes hard to manage as alarms multiply.
- Schedule table: a fixed timetable of task activations and event settings at set offsets.
- Microcontroller (HCS12): a small, cheap processor of the kind used in embedded devices. · level: intermediate

<details><summary>Original abstract</summary>

OSEK/VDX OS, the operating system standard used in many automotive control units, is event-triggered. Tasks run when other tasks, interrupt routines or alarms activate them. Periodic and time-triggered task sequences have to be built from alarms and counters, which becomes hard to follow as the number of alarms grows. AUTOSAR OS keeps the OSEK programming model and adds Schedule Tables: statically configured timetables that activate tasks and set events at fixed offsets on a counter, and that can be synchronised to a global time base. The goal of this report is to show how Schedule Tables bring time-triggered activation into an event-triggered OSEK kernel, and what an implementation has to take care of. The report describes the semantics of AUTOSAR OS Schedule Tables and their integration into DOSEK, an OSEK-compatible real-time operating system developed for teaching at Hochschule Esslingen, University of Applied Sciences. The implementation adds Schedule Tables and the AUTOSAR counter interface to the event-triggered kernel while keeping its priority-based scheduling. It also introduces a static configuration scheme and an AUTOSAR-conformant file structure. Test applications on a Freescale HCS12 microcontroller showed the expected behaviour for starting, stopping and chaining tables. The work was carried out in 2010 as a bachelor thesis and is presented here in condensed form, with a short retrospective.

</details>

## Human-computer interaction

### [RealityGraph: Semantic Scene Graphs with Rich Object Relationships in Augmented Reality](https://arxiv.org/abs/2612.06614)
*Michael Pabst, Jan Kolberg, Verena Biener et al.* · `cs.HC` · arXiv:2612.06614v1 · relevance 0.08

- **In one sentence**: RealityGraph uses foundation models to build semantic scene graphs, which encode objects and the relationships between them, to support context-aware interaction and object retrieval in augmented reality, and includes a situated AR tool for authoring and correcting the graph.
- **In plain words**: Augmented reality systems can recognize individual objects in a room, but they usually ignore how those objects relate to each other, such as "the cup is on the table." This paper presents RealityGraph, which builds a map of objects and their relationships from what a camera sees, so an AR system can answer richer requests like finding an item by where it sits. The authors report that their graph beat earlier approaches on object segmentation and complex queries, and that users found it helpful in exploratory studies.
- **Why it matters**: Most AR work treats objects one at a time, so a system that understands relationships could support more useful tasks such as search, inventory, navigation, and remote control. The text is a paper abstract only, so the size of the gains and how well this generalizes beyond the authors' own benchmarks and small user studies are not clear.
- **Background needed**: - Augmented reality (AR): digital content overlaid on the real world through a headset or phone.
- Scene graph: a map where nodes are objects and edges are relationships between them (for example, "on," "next to").
- Semantic: meaning-based, meaning the system knows what things are, not just where they are.
- Foundation models: large, general-purpose AI models trained on broad data, reused for many tasks.
- 3D object segmentation: marking the exact region in 3D space that belongs to each object.
- Baseline: a simpler comparison method used to judge whether a new approach helps.
- Authoring tool: software that lets a user create or edit content, here the scene graph, from inside AR. · level: research-level

<details><summary>Original abstract</summary>

Augmented reality (AR) requires advanced scene understanding to enable context-awareness and spatially grounded interaction. Scene understanding based on machine learning has made tremendous progress, but its application in AR has been restricted mainly to interaction with individual objects. Multi-object relationships, which are essential for complex tasks and high-level reasoning, have been largely neglected. In this paper, we present RealityGraph, a novel framework that relies on a Semantic Scene Graph (SSG) for context-aware interactions in AR. We leverage foundation models to generate an SSG from real-world observations and ensure that the SSG is rich in representing both objects and their relationships. We evaluate the SSG on various benchmarks, including 3D object segmentation and complex query understanding. RealityGraph outperforms previous approaches, demonstrating its effectiveness in semantic understanding and object retrieval. We demonstrate the versatility of the SSG and, in particular, the stored relationships, for spontaneously performing tasks such as object search, inventorizing, spatial navigation, or remote control. We present results from two exploratory user studies: the first provides qualitative insights into the benefits of an SSG in AR applications, while the second provides quantitative evidence that an SSG offers advantages over a node-only baseline. In addition, we present a situated authoring tool that lets the user inspect and improve the SSG directly in AR. We conducted a quantitative evaluation of our AR authoring tool using a custom dataset, showing that AR-based authoring improves the quality of the SSG.

</details>

### [Personalization Without the Person: A Scoping Review of Physical AI in Assistive and Rehabilitative Systems](https://arxiv.org/abs/2612.06472)
*Melika Barjesteh Vaezi, Faraz Gholamzadeh Gharehgheshlaghi, Ahmad Gholizadeh Lonbar* · `cs.HC` · arXiv:2612.06472v1 · relevance 0.07

- **In one sentence**: A scoping review of 86 studies on machine-learning-driven assistive and rehabilitative robots, mapping how much each system engages the actual user and what kind of personalization it claims, and finding that most personalization adapts to the device's sensor signals rather than to the person's experience or wishes.
- **In plain words**: Robots and wearable devices that help people move, such as exoskeletons and prosthetics, are often described as "personalized" because their machine-learning software adapts to each user. This paper asks what that adaptation actually reaches: the body's signals, or the person's own experience and preferences. The authors reviewed published studies and rated how much each one involved the user, finding that most adapted to signals from the body and few asked the people wearing the devices how they felt about them.
- **Why it matters**: It challenges a common justification in assistive technology, that "personalized" systems are person-centred, and proposes that papers state which kind of personalization they mean and whether anyone was asked. The findings come from a single scoping review with a search cutoff and an estimated set of unscreened records, so they describe the literature sampled rather than the whole field.
- **Background needed**: - Scoping review: a systematic survey of published literature that maps what exists, rather than pooling results to test one effect.
- PRISMA-ScR: a reporting checklist for scoping reviews.
- Physical AI: machine-learning systems that act through physical bodies or devices, such as robots and wearables.
- Assistive and rehabilitative robotics: devices that help people with disabilities or injuries move, or help them recover movement (exoskeletons, prostheses, therapy robots).
- Personalization: tailoring a system to an individual; this paper splits it into adapting to the person's signals versus to their experience and wishes.
- TF-IDF: a standard text-matching method that ranks documents by word overlap with a topic description.
- Risk ratio (RR): the relative chance of an outcome in one group compared with another; RR below 1 means less likely. The 95% confidence interval shows the range of plausible values.
- Confounding: when a third factor (here, whether a device is worn) explains an apparent association. · level: intermediate

<details><summary>Original abstract</summary>

Personalization is the usual justification for machine learning in assistive and rehabilitative robotics. The word covers two claims, though: adapting to a signal the person emits, and adapting to what the person experiences and wants. Objective. To map Physical AI in these systems on two axes: a User Involvement Tier (Ignored, Modeled, Engaged) and a Personalization Level (A, mechanical, to F, participatory). We also tested whether methodological sophistication goes together with evidence about the person. Methods. This was a scoping review reported according to PRISMA-ScR. We searched Scopus, Web of Science and IEEE Xplore on 7 June 2026. Records were ranked by TF-IDF similarity to a topic statement and screened to rank 110. We charted 86 studies and tested associations with risk ratios on the 52 primary studies. To estimate recall below the cutoff, a language model screened 150 unscreened records. Results. Of the 52 primary studies, 7 were Ignored, 28 Modeled and 17 Engaged. Of 19 real-time adaptive controllers, 14 adapted to the wearer's signal without engaging the wearer, and 1 measured a subjective outcome. Nine of 86 studies measured anyone's subjective experience, and no worn-device study asked a patient. Advanced-AI studies recruited patients less often (RR 0.27, 95% CI 0.09 to 0.85). This association was confounded by embodiment, because worn devices reached the Engaged tier less often than non-worn systems (22% vs 75%; RR 0.29, 0.14 to 0.61). The Engaged share fell from 44% before 2023 to 22% after. An estimated 85 more eligible studies lie below the screening threshold. Conclusions. The field personalizes to the signal, not to the person. Claims of personalization should state which sense is meant, on whom it was shown, and whether anyone was asked.

</details>

## Information theory

### [The NullSpace Attack: Adversarial Perturbations Hiding in Error Codes, a Cryptographic Defense, and a Case Study on Spacecraft Systems](https://arxiv.org/abs/2612.06438)
*Jude Ramanan* · `cs.CR` · arXiv:2612.06438v1 · relevance 0.07

- **In one sentence**: The paper shows that adversarial perturbations can be crafted to lie in the null space of a parity-check matrix, passing syndrome checks on AI classifiers protected by linear error-correcting codes, and proposes a keyed interleaver (AMRCC) as a defense.
- **In plain words**: Satellites often send data with error-correction codes, which check whether a message was garbled in transit, and these codes are often paired with AI classifiers. The authors argue that the usual belief that this integrity check also protects the AI model from deliberately crafted input changes is wrong, and that the code's mathematical structure can actually help an attacker. They also propose a defense that shuffles the bits with a secret key before encoding, and report experiments on simulated satellite links and NASA anomaly-detection datasets.
- **Why it matters**: It challenges a common assumption in satellite and cyber-physical system design, where integrity codes are treated as a security layer for machine learning. The reported results are from simulations and specific datasets, so their reach beyond those settings is not established by the text.
- **Background needed**: - Error-correcting codes add redundant bits so receivers can detect or fix corrupted messages.
- A parity-check matrix defines which bit patterns are valid codewords; a "syndrome" of zero means the check passed.
- The "null space" of that matrix is the set of changes that leave the syndrome unchanged, so they pass the check.
- Adversarial perturbations are small, deliberate input changes that cause a machine learning model to misclassify.
- Projected Gradient Descent (PGD) is a standard iterative method for finding such perturbations.
- An interleaver reorders bits; a keyed, pseudorandom shuffle (Fisher-Yates) hides the order from an attacker who does not know the key.
- LDPC codes are a family of error-correcting codes; DVB-S2 is a satellite broadcast standard that uses them. · level: research-level

<details><summary>Original abstract</summary>

It is an established practice in cyber-physical systems such as satellites to couple AI-based classifiers with error codes on communication links. The naive conjecture is that the code's integrity check, which can identify modifications that push a message outside the codespace, helps protect the ML models from adversarial attacks. We show that this is not only false, but that the algebraic structure of the codes can in fact guide an adversary. We introduce the NullSpace attack, a class of adversarial perturbations generated from a modified Projected Gradient Descent (PGD) algorithm that preserves mathematical properties, such as lying in the null space of a parity-check matrix. This allows attackers to perform adversarial attacks while passing syndrome verification. We prove that any combination of static linear integrity functions, public or hidden, is vulnerable. To address this, we propose a defense which we call Adversarial-ML-Resistant Channel Coding (AMRCC), a keyed cryptographic interleaver leveraging a Fisher-Yates shuffle that sits between quantization and encoding. Security of the detector's decision reduces to its robustness to random bit flips and to pseudorandom function (PRF) indistinguishability. We empirically demonstrate the attack, defense, and key-randomized certified robustness on simulated satellite downlinks and low-Earth-orbit (LEO) federated learning constellations with experiments using NASA's SMAP/MSL models and datasets and ETSI standardized DVB-S2 LDPC codes. Against attackers who do not see the frame, results show that AMRCC reduces success at equal information weight from 100% to less than 5% on 46 of 50 evaluated anomaly-configuration cells with zero link-budget overhead.

</details>

### [New Generalization Bounds for Quantum Learning via $f$-Divergences and Maximal Leakage](https://arxiv.org/abs/2612.06325)
*Zihe Zhou, Chun Hei Michael Shiu, Yanxiao Liu* · `quant-ph` · arXiv:2612.06325v1 · relevance 0.06

- **In one sentence**: Refines single-draw, high-probability generalization bounds for learning from classical-quantum data by applying f-divergences, Sibson-Rényi information and maximal leakage to the outer change-of-measure step, and a loss-sensitive quantum hockey-stick correction to the inner reference-tail step.
- **In plain words**: This paper is about how well a learning method trained on quantum data can be expected to perform on new data, and how to certify that with high probability. The authors tighten two parts of an existing argument: one that handles the quantum nature of the states involved, and one that handles the statistical link between the training sample and the learned model. They test the two improvements separately and together on a quantum neural network selection example and a randomized channel example.</plain>
<parameter name="why">Tighter guarantees make it easier to trust learned quantum models with a stated confidence level. The text reports that the two refinements are complementary, but it does not compare these bounds against a wider set of alternatives, so their practical significance beyond these examples is unclear.</why>
<parameter name="background">- Generalization bound: a guarantee that a model's error on new data is not much worse than its error on training data, usually holding with high probability.
- Classical-quantum data: training examples where the input is a quantum state and the label is classical.
- Divergence: a measure of how different two probability distributions are; f-divergences and hockey-stick divergence are specific families.
- Change of measure: a technique that switches from one probability distribution to another while controlling the error introduced.
- Maximal leakage and Sibson-Rényi information: information-theoretic measures of how much a output reveals about its input.
- Data processing inequality: processing data cannot increase the divergence between two distributions.
- Quantum neural network (QNN): a parameterized quantum circuit trained like a neural network.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We study single-draw, high-probability generalization guarantees for learning from classical-quantum data, following the framework of Caro et al. and Warsi et al. The analysis naturally separates into two layers: an inner quantum reference-tail bound, which accounts for quantum-state dependence in the loss, and an outer classical change-of-measure step, which accounts for the dependence between the training sample and the learned hypothesis. We refine both layers. For the outer layer, we apply data processing to the indicator of the bad-generalization event, yielding bounds based on general $f$-divergences, including hockey-stick divergence, as well as Sibson-R\'enyi information and maximal leakage. For the inner layer, we develop a loss-sensitive quantum correction based on quantum hockey-stick divergence to obtain a sharper reference tail. We evaluate the two refinements, separately and jointly, using a Bell-augmented QNN selection example on real data and a multi-tier randomized-reveal channel, both with a nonzero quantum correction. The results demonstrate that improvements to the classical and quantum layers are complementary and can jointly yield tighter high-probability generalization bounds.

</details>

## High-energy theory and gravity

### [Twenty-Three Lectures on General Relativity](https://arxiv.org/abs/2612.06502)
*William H. Kinney* · `gr-qc` · arXiv:2612.06502v1 · relevance 0.40

- **In one sentence**: A set of lecture notes for a one-semester introductory course on General Relativity, adapted from a university course (PHY555 at the University at Buffalo).
- **In plain words**: These are teaching notes for a single-semester class on Einstein's theory of gravity, which describes gravity as the curving of space and time. The text given is only a short course description, so it does not say which specific topics or results the notes cover in detail.
- **Why it matters**: It is a course text rather than a new research finding, so its value is mainly for students and teachers learning the subject. The text does not indicate any new results or connections to current research.
- **Background needed**: - Basic calculus and linear algebra
- Familiarity with classical mechanics and special relativity is typically expected for a course like this
- Some comfort with vectors and tensors (mathematical objects used to describe curved space) · level: introductory

<details><summary>Original abstract</summary>

These are lecture notes suitable for a one-semester introductory course on General Relativity, based on PHY555: General Relativity at the University at Buffalo, SUNY.

</details>

### [Black Hole Scales in the Gravitational S-Matrix](https://arxiv.org/abs/2612.06779)
*Diptarka Das, Aninda Sinha* · `hep-th` · arXiv:2612.06779v1 · relevance 0.21

- **In one sentence**: The paper bootstraps maximally supersymmetric graviton scattering amplitudes in 9 to 11 dimensions and reports absorption bands at small impact parameter with a discrete scale ratio near one half, which the authors link to numerical-relativity simulations of threshold black hole formation.
- **In plain words**: The paper studies how two particles that carry gravity scatter off each other when they pass close by, in a set of theoretical universes with 9 to 11 dimensions. The authors build the scattering answers from consistency conditions alone, without putting a black hole in by hand. They report that at large distances the result matches Einstein's known prediction, and that at closer distances it shows a repeating pattern of absorption bands, each about half the distance of the last.
- **Why it matters**: A repeating scale pattern near the black hole threshold is a notable claim, and the paper says new simulations of head-on collapse show a similar ratio, which could tie particle-scattering theory to black hole formation. The text does not establish how general or robust this link is, so it should be read as a suggestive connection rather than a settled result.
- **Background needed**: - Scattering amplitude: a mathematical prediction for the probability and outcome of particles colliding.
- Impact parameter: the perpendicular distance by which two colliding objects would miss each other if they did not interact.
- Eikonal phase: an approximation for how much a passing particle's wave is shifted by gravity at high energy and large distance.
- Bootstrap: building a physical answer from consistency requirements (such as symmetry and unitarity) instead of from a full model.
- Maximal supersymmetry: a very symmetric version of string-style theory linking particle types to one another.
- Dimensions 9 to 11: extra spatial dimensions beyond the familiar three, in which these theories are consistent.
- Numerical relativity: computer simulation of Einstein's equations, used here to model black hole formation.
- Discrete scale symmetry: a pattern that repeats at fixed ratios of size, like a self-similar spiral. · level: research-level

<details><summary>Original abstract</summary>

We bootstrap maximally supersymmetric graviton amplitudes in 9 to 11 dimensions. With no black hole input, they match Einstein's eikonal phase at large impact parameter and absorb where a black hole would capture light. Slightly closer in, the gravitons return almost fully. Closer still, absorption recurs in a ladder of bands with a discrete scale symmetry, each at about half the impact parameter of the last. New numerical simulations of head-on collapse at the threshold of black hole formation show such a symmetry with a similar ratio, linking the S-matrix bootstrap to numerical relativity.

</details>

## Statistical physics

### [Non-Hermitian phase transition and critical phenomena in the $\mathbb{Z}_N$ chain](https://arxiv.org/abs/2612.07636)
*Dongchang Liu, Murray Batchelor* · `cond-mat.stat-mech` · arXiv:2612.07636v1 · relevance 0.18

- **In one sentence**: A numerical and analytical study of the non-Hermitian Z_N clock chain (Baxter-Fendley model) under periodic boundary conditions for N=3 and 4, finding an extended critical phase around the self-dual point and critical exponents that the authors link to a Pokrovsky-Talapov transition with space and imaginary time interchanged.
- **In plain words**: This paper studies a model of many tiny magnetic-like units arranged in a ring, where the energy rules are non-Hermitian, meaning they are not the usual kind that guarantee real energies. The authors compute several standard measures of the system (energy levels, how sensitively the ground state responds to changes, a measure of magnetic order, and entanglement) to map out where the system changes its behavior. They report that, instead of a sharp boundary, the self-dual point sits inside a wide region that behaves critically, with power-law correlations, and that this differs from the ordinary, Hermitian version of the model.
- **Why it matters**: The non-Hermitian setting changes which phase transitions appear and how they behave, which is a question of interest for theories of open or dissipative quantum systems. The text links the results to a Pokrovsky-Talapov transition, but it does not establish how closely that connection holds, so the significance beyond this model is unclear from the text alone.
- **Background needed**: - Phase transition: a qualitative change in a system's collective behavior, such as a material switching from ordered to disordered as temperature or a parameter changes.
- Critical phase: a range of parameters over which correlations decay slowly as a power law instead of quickly, so there is no single length scale.
- Z_N clock chain: a one-dimensional chain of sites, each with N possible states arranged like clock hours; a generalization of the Ising model.
- Non-Hermitian: a rule set whose operators are not self-adjoint; energies can become complex, which models gain or loss or non-standard setups.
- Periodic boundary conditions: the chain is closed into a ring so the last site connects back to the first.
- Energy gap, fidelity susceptibility, entanglement entropy, order parameter: standard diagnostics for locating and classifying transitions.
- Critical exponents (z, nu, alpha) and central charge c: numbers describing how quantities scale near a transition; the central charge characterizes the underlying critical theory.
- Pokrovsky-Talapov transition: a known type of transition in some one-dimensional systems, used here only as a comparison the authors draw. · level: research-level

<details><summary>Original abstract</summary>

We study the non-Hermitian $\mathbb{Z}_N$ clock chain of Baxter and Fendley under periodic boundary conditions. By calculating the groundstate energy, energy gap, fidelity susceptibility, order parameter and entanglement entropy, we characterize the phase transitions for $N=3$ and $4$. The self-dual point lies inside an extended critical phase that separates the $\mathbb{Z}_N$ ordered and disordered phases. This differs from the open chain and the Hermitian clock chain, where the self-dual point is a transition point. For odd $N$, a second critical phase occupies the negative coupling axis. In both critical phases, the gaps close as $1/L$, and the imaginary energies of charged excitations are independent of system size. The correlations decay algebraically with continuously varying exponents, and the effective central charge is $c\approx1$. The transition exponents are consistent with $z=1/2$, $\nu=1$, and $\alpha=1/2$. The resulting critical behavior differs from that of the Hermitian chain. It agrees with a Pokrovsky--Talapov transition in which space and imaginary time are interchanged.

</details>

### [Competing Glauber and KLS Dynamics in a Driven Antiferromagnetic Ising Model](https://arxiv.org/abs/2612.06644)
*R. A. Dumer, M. Godoy, J. F. F. Mendes* · `cond-mat.stat-mech` · arXiv:2612.06644v1 · relevance 0.14

- **In one sentence**: A simulation study of a two-dimensional antiferromagnetic Ising model driven by competing conservative (KLS) and nonconservative (Glauber) dynamics, mapping how temperature, drive, and the mixing probability reshape its phase diagram, tricritical points, and metastability.
- **In plain words**: The paper studies a simple grid model of magnets whose neighboring spins prefer to point in opposite directions, and asks what happens when the rules for changing the spins are mixed. One rule swaps neighboring spins and is pushed by an external drive; the other flips single spins at random, as in ordinary heating. The authors map out where the system orders or stays disordered as they vary temperature, drive, and how often each rule is used.
- **Why it matters**: The text reports that adding spin flips changes whether transitions are sharp (first-order) or smooth (second-order), and that the continuous transitions still show equilibrium-like critical exponents. This is relevant to understanding how nonequilibrium driving can alter phase behavior, though the text alone does not establish broader applications.
- **Background needed**: - Ising model: a grid of spins, each up or down, with nearest neighbors interacting; an antiferromagnet prefers neighbors to be opposite.
- Phase transition: an abrupt (first-order) or smooth, continuous (second-order) change between ordered and disordered states; a tricritical point marks where the two kinds meet.
- Glauber dynamics: random single-spin flips that drive the system toward thermal equilibrium.
- KLS (Katz-Lebowitz-Spohn) dynamics: conservative moves that swap neighboring particles or spins under an external drive, so the total number is conserved.
- Metastability and hysteresis: a system stuck in a state that is not its most stable one, which can depend on history.
- Critical exponents and finite-size scaling: numbers describing how quantities diverge near a transition, estimated from simulations of increasingly large systems; matching ratios suggest a shared universality class. · level: research-level

<details><summary>Original abstract</summary>

Competing conservative and nonconservative dynamics can profoundly reshape nonequilibrium phase transitions, even when the underlying interactions remain unchanged. Here, we investigate the antiferromagnetic Ising model on a square lattice with competing Katz-Lebowitz-Spohn (KLS) and Glauber dynamics, mapping its phase diagram as a function of temperature, external drive, and competition probability. For purely KLS dynamics, our simulations reveal signatures of phase coexistence and susceptibility scaling consistent with first-order transitions, even without detectable hysteresis. Introducing Glauber spin flips progressively suppresses low-temperature metastability, reshapes the phase boundaries, and generates reentrant sequences between antiferromagnetically ordered and disordered phases. We identify tricritical points that separate first- and second-order transition regimes and show that metastable states depend sensitively on local spin configurations and initial conditions. Despite these pronounced changes in the phase diagram, finite-size scaling at selected continuous transitions yields critical-exponent ratios compatible with the two-dimensional equilibrium Ising universality class. Our results reveal how competing dynamical mechanisms can reorganize phase stability and transition order while preserving equilibrium-like critical behavior.

</details>

## Condensed matter

### [Tensor network study of the thermal Hall effect in the kagome antiferromagnet](https://arxiv.org/abs/2612.06856)
*Yuma Nakanishi, Kota Ido, Satoshi Morita et al.* · `cond-mat.str-el` · arXiv:2612.06856v1 · relevance 0.19

- **In one sentence**: Using the exponential thermal tensor renormalization group, this paper computes the finite-temperature thermal Hall current in a spin-1/2 kagome antiferromagnet with out-of-plane Dzyaloshinskii-Moriya interactions, contrasting its 1/9 and 1/3 magnetization plateau regimes.
- **In plain words**: This paper studies a magnetic material modeled as spins on a kagome lattice (a pattern of corner-sharing triangles) and asks how heat flows sideways when a temperature gradient is applied across it. The authors used a numerical method that does not assume a particular ground state or particle picture to simulate this at finite temperature. They report that in the 1/3 plateau the sideways heat flow stays near the edges, while in the 1/9 plateau it spreads into the interior as the material is cooled.
- **Why it matters**: The thermal Hall effect is a way to detect heat carried by charge-neutral excitations, which is relevant to the open question of what low-energy excitations these frustrated magnets host. The paper offers specific, experimentally testable predictions (thermal Hall response and specific heat scales), but the text alone does not show how these would compare with existing measurements.
- **Background needed**: - Kagome antiferromagnet: spins on a lattice of corner-sharing triangles that prefer to point in opposite directions, so they cannot all satisfy this preference (frustration).
- Magnetization plateau: a range of applied magnetic field over which the material's magnetization stays at a fixed fraction (here 1/9 or 1/3) of its maximum.
- Dzyaloshinskii-Moriya interaction: a spin coupling that favors tilting neighboring spins and can give rise to topological or chiral effects.
- Thermal Hall effect: a sideways heat current produced by a temperature gradient, carried by neutral excitations rather than electrons.
- Tensor network methods: numerical techniques that approximate quantum many-body states efficiently; the exponential thermal variant targets finite temperatures.
- Specific heat: the amount of heat needed to raise a material's temperature, which reveals its characteristic energy scales. · level: research-level

<details><summary>Original abstract</summary>

The spin-$1/2$ kagome antiferromagnet is a paradigmatic frustrated quantum magnet exhibiting $1/9$ and $1/3$ magnetization plateaus whose microscopic nature and low-energy excitations remain under debate. The thermal Hall effect probes charge-neutral heat carriers, but its finite-temperature behavior in these plateau states remains largely unexplored. Here, using the exponential thermal tensor renormalization group, we calculate the finite-temperature thermal Hall current of the kagome antiferromagnet with out-of-plane Dzyaloshinskii-Moriya interactions. This method allows us to calculate the thermal Hall effect without assuming a specific ground state or quasiparticle picture. We find that the $1/9$ and $1/3$ plateaus exhibit qualitatively distinct finite-temperature behavior. In the $1/3$ plateau, the thermal Hall current remains edge localized, whereas in the $1/9$ plateau it spreads into the bulk upon cooling. This contrast is accompanied by distinct specific-heat scales. Our results provide experimentally testable predictions for the thermodynamic properties, including the thermal Hall effect in the plateau regimes.

</details>

### [Composition-pressure topological phase diagram of TlBi(S$_{1-x}$Se$_x$)$_2$ calibrated against photoemission: Band inversions at $\Gamma$ and $F$ and the origin of the Raman anomalies](https://arxiv.org/abs/2612.07942)
*Zahra Raeisdanaei, Mohammad Hossein Amirkhani, Amirhossein Ahmadkhan Kordbacheh* · `cond-mat.mtrl-sci` · arXiv:2612.07942v1 · relevance 0.14

- **In one sentence**: A relativistic density-functional study maps the bulk topological phase diagram of TlBi(S1-xSex)2 versus Se content and hydrostatic pressure, and calibrates a single gap correction against ARPES to match the observed transition near x=0.5 and two Raman anomalies.
- **In plain words**: This paper looks at a layered crystal, TlBi(S,Se)2, whose electronic states can be either "topological" (conducting on the surface, insulating inside) or ordinary, depending on how much sulfur is swapped for selenium and how hard the crystal is squeezed. The standard calculation labels every composition as topological, which disagrees with photoemission measurements that find a switch near x=0.5. The authors fix this mismatch with one adjustable correction to the energy gaps, and then use the corrected model to predict pressures at which the crystal's electronic character changes, which they link to two Raman spectroscopy features.
- **Why it matters**: It offers a concrete, testable link between pressure-induced Raman anomalies and changes in band topology, which matters for the search for topological materials. The main claims rest on one fitted correction, so they are model-dependent and should be treated as predictions to be checked experimentally.
- **Background needed**: - Topological insulator: a material that is insulating in its bulk but has protected conducting states on its surface.
- Band inversion: when the normal ordering of electron energy levels swaps at a point in momentum space; this swap is what usually signals topology.
- Density-functional theory (DFT): a standard computer method for estimating a material's electronic structure from first principles; PBE is a common approximation within it.
- ARPES (angle-resolved photoemission): an experiment that maps electron energies and momenta at a surface, used here as the benchmark.
- Raman spectroscopy: measuring how light is inelastically scattered by a crystal, revealing vibrational features that can shift at phase changes.
- Gamma (Γ) and F: high-symmetry points in the crystal's momentum-space Brillouin zone where band inversions occur.
- Hydrostatic pressure and Se content x: the two tuning knobs in the phase diagram. · level: research-level

<details><summary>Original abstract</summary>

We determine the bulk topological phase diagram of rhombohedral TlBi(S$_{1-x}$Se$_x$)$_2$ as a function of Se content $x$ and hydrostatic pressure from relativistic density-functional theory with all lattice degrees of freedom relaxed, and we place it on the experimental pressure axis. In PBE the strong-topological-insulator (STI) phase occupies a window of about 4 GPa bounded by the loss of the $\Gamma$ inversion and by the simultaneous inversion of the three $F$ points; leave-one-out tests fix both boundaries to within 0.04-0.7 GPa. PBE nevertheless classifies every composition as an STI at its equilibrium and at its measured lattice, in conflict with photoemission (ARPES), which finds a transition near $x=0.5$. We resolve this conflict with a single gap correction $\Delta$ that opens the inverted gap at $\Gamma$ and the normal gap at $F$ by the same amount and that is evaluated at the measured lattices. Anchoring $\Delta$ to the ARPES critical composition alone gives $\Delta=0.38\pm0.02$ eV. Without further adjustment, the calibrated phase diagram reproduces the bulk gaps of TlBiS$_2$ (0.19 eV) and TlBiSe$_2$ (0.19 eV at $\Gamma$, with the band edges at $\Gamma$), and it predicts the $\Gamma$ inversion of TlBiS$_2$ at $1.8_{-0.2}^{+0.3}$ GPa and the $F$ inversion of TlBiSe$_2$ at $2.5_{-0.3}^{+0.3}$ GPa, coinciding with the two Raman anomalies at 1.8 and 2.5 GPa. TlBiS$_2$ therefore turns from trivial into an STI under pressure and reaches the $\Gamma+3F$ phase only above its structural transition, whereas the 0.5 GPa Raman feature lies below every band inversion. The $\Gamma+3F$ phase has $Z_4=0$ and an even mirror Chern number, and it is the cation-ordered descendant of the SnTe-class topological crystalline insulator, with in-gap surface states on the mirror line.

</details>

## Particle physics

### [Long-lived dark photons and axion-like particles from low reheating freeze-in at the FCC-ee](https://arxiv.org/abs/2612.07366)
*Paulo Areyuna C., Giovanna Cottin, Jorge Lucero* · `hep-ph` · arXiv:2612.07366v1 · relevance 0.17

- **In one sentence**: A phenomenology study of a dark sector with a dark vector boson and an axion-like particle, coupled to the Standard Model via dark-axion and Higgs portals, examining freeze-in dark matter production with low reheating temperatures and displaced-vertex signatures at FCC-ee with the IDEA detector.
- **In plain words**: This paper asks whether hidden particles that barely interact with ordinary matter could be made at a planned future electron-positron collider, the FCC-ee, and whether they could leave signals that show up as decays away from where they were created. The authors consider two ways the hidden sector could connect to ordinary particles and check which early-universe temperatures would produce the observed amount of dark matter while also landing in a region the collider could search. The abstract describes the setup and the question; the excerpt given does not report specific numerical results.
- **Why it matters**: If dark matter was produced in a hot early universe that only reached a few GeV, that would change which collider searches are relevant, and this work connects that cosmology question to a concrete detector search. The excerpt does not show how strong the constraints are, so its practical importance is best judged from the full paper.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies; its identity is unknown.
- Freeze-in: a way dark matter could be produced slowly from very weak couplings to ordinary particles, rather than being in equilibrium early on.
- Reheating temperature: the temperature the universe reached after inflation, when hot particles refilled the cosmos; here considered as low as a few GeV.
- Dark photon: a hypothetical heavy cousin of the photon that belongs to a hidden sector.
- Axion-like particle (ALP): a hypothetical light, weakly coupled spin-zero particle.
- Portals: weak connections, such as the Higgs boson or an ALP coupling, linking hidden and ordinary particles.
- Long-lived particle and displaced vertex: a particle that travels some distance before decaying, leaving a decay point visibly away from the collision point.
- FCC-ee: a proposed future circular electron-positron collider at CERN; IDEA is a proposed detector for it. · level: research-level

<details><summary>Original abstract</summary>

We study the dark matter and collider phenomenology of a dark sector featuring a dark vector boson and an axion-like particle (ALP), interacting with the Standard Model through the dark-axion and Higgs portals, at the Future Circular Collider in electron-positron mode (FCC-ee). Depending on which portal is enabled and the mass hierarchies of the particles in the dark sector, visible displaced decays of a long-lived mediator (either the dark photon or the ALP) could be identified by the IDEA proposed detector at FCC-ee. Considering freeze-in production of the dark matter candidate in each portal, we determine which values of the reheating temperature are both consistent with the relic abundance and lie in a region of parameter space that searches for displaced vertices can probe. This work joins other efforts in motivating the exploration of low, $\mathcal{O}$(GeV), reheating scenarios with displaced searches at future colliders.

</details>

### [Dark Matter Annihilation Bursts from Compact Objects](https://arxiv.org/abs/2612.06394)
*Ngan H. Nguyen, Erwin H. Tanin* · `hep-ph` · arXiv:2612.06394v1 · relevance 0.17

- **In one sentence**: Proposes a intermediate regime for dark matter captured by white dwarfs and neutron stars, where it collapses and annihilates in a burst before forming a black hole, and examines the observable photon and neutrino signals of these bursts.
- **In plain words**: The paper looks at dark matter particles that get trapped inside dense dead stars such as white dwarfs and neutron stars. Instead of the usual assumptions that the particles either annihilate at a steady rate or pile up into a black hole, the authors consider a middle case: the dark matter gathers until its own gravity pulls it into a dense clump, which then annihilates in a short burst. The authors find that white dwarf bursts would be rare and bright, while neutron star bursts would be frequent and faint enough to blend into a nearly steady glow.
- **Why it matters**: If correct, it suggests that existing searches for steady signals from the Galactic Center, which were read under the assumption of steady annihilation, could also constrain much weaker dark matter interactions than previously thought. It also motivates new time-domain searches for short bursts, which current transient surveys do not fully cover. The text does not show experimental results, so the practical reach remains to be checked.
- **Background needed**: - Dark matter: an unseen form of matter that makes up most of the mass of galaxies; its particle identity is unknown.
- Capture and annihilation: dense stars can trap dark matter particles by gravity; trapped particles can meet and annihilate, releasing energy.
- Equilibrium: when capture and annihilation rates balance, the annihilation rate becomes steady and depends only on capture.
- White dwarfs and neutron stars: burned-out stellar remnants, extremely dense; neutron stars are denser and more compact.
- Mediators: intermediate particles that carry the annihilation energy and can travel far before decaying into photons or neutrinos.
- Galactic Center: a region near the center of our galaxy, a common target for dark matter searches.
- Transient searches: observations looking for brief, one-time events in the sky. · level: research-level

<details><summary>Original abstract</summary>

Dark matter captured by white dwarfs and neutron stars is commonly assumed either to annihilate steadily or to collapse into a black hole. We study the regime in between, in which the dark matter accumulates until it becomes self-gravitating, then collapses and annihilates in a burst before a black hole forms. If the annihilation produces long-lived mediators that decay into photons or neutrinos, the bursts become potentially observable. White dwarfs produce rare, bright bursts with durations and energies that existing transient searches do not cover, motivating broad, model-agnostic searches in the time domain, especially toward the Galactic Center. Neutron stars instead produce frequent, weak bursts that add up to a nearly steady flux, with the same time-average as in capture-annihilation equilibrium. Hence, Galactic Center searches previously interpreted under the equilibrium assumption also probe annihilation cross sections far below the equilibrium threshold.

</details>

## Nuclear physics

### [A new Oslo method normalization procedure using a Bayesian inference framework](https://arxiv.org/abs/2612.06535)
*A. Sebastian, P. Giuliani, A. Spyrou et al.* · `nucl-ex` · arXiv:2612.06535v1 · relevance 0.14

- **In one sentence**: The paper introduces a Bayesian framework that quantifies both statistical and normalization uncertainties in Oslo-method extractions of nuclear level densities and gamma-ray strength functions, using TALYS 2.0 model parameters, and propagates them to the 99Zr(n,γ)100Zr cross section and astrophysical reaction rate.
- **In plain words**: Nuclear physicists measure how atomic nuclei store energy and release it as gamma rays, and these measurements feed into models that predict how nuclei capture neutrons. The Oslo method extracts these properties from experiments, but the absolute scale of the results depends on outside constraints that add their own uncertainty. This paper uses a Bayesian approach, a way of combining prior knowledge with data to get probability ranges for model settings, to measure that extra uncertainty and carry it through to a neutron-capture calculation for zirconium-99.
- **Why it matters**: Neutron-capture rates for nuclei like zirconium-99 matter for modeling how heavy elements form in stars and for nuclear reactor and data-library work. The text does not give the size of the resulting uncertainties or how they compare with earlier methods, so the practical impact is not yet shown in this summary.
- **Background needed**: - Nuclear level density: how many energy states a nucleus has at a given excitation energy.
- Gamma-ray strength function: a measure of how strongly a nucleus emits or absorbs gamma rays at a given energy.
- Oslo method: an experimental technique that extracts these two quantities from gamma-ray measurements after nuclear reactions.
- Normalization: fixing the absolute scale of measured data, which here needs outside reference information.
- Bayesian inference: estimating probability distributions for model parameters by combining prior assumptions with data.
- Neutron-capture cross section: the likelihood that a nucleus absorbs a neutron; the reaction rate is the astrophysical counterpart used in stellar models.
- TALYS: a widely used computer code for simulating nuclear reactions. · level: research-level

<details><summary>Original abstract</summary>

Nuclear level densities (NLDs) and $\gamma$-ray strength functions ($\gamma$SFs) are essential inputs to statistical nuclear reaction models used to calculate neutron-capture cross sections and astrophysical reaction rates. The Oslo method provides an experimental approach for extracting these quantities. However, their absolute normalization relies on external experimental or theoretical constraints, introducing systematic uncertainties in addition to the statistical uncertainties associated with the extraction procedure. In this work, we present a Bayesian framework to quantify both sources of uncertainty using model parameters of the NLD and $\gamma$SF models implemented in TALYS 2.0. The resulting posterior distributions are propagated to calculate the $^{99}\mathrm{Zr}(n,\gamma)^{100}\mathrm{Zr}$ neutron-capture cross section and astrophysical reaction rate.

</details>

### [A Tour of Nuclear Density Functional Theory: Foundations and Frontiers](https://arxiv.org/abs/2612.06686)
*Matthew Kafker, Ryan A. Corbin* · `nucl-th` · arXiv:2612.06686v1 · relevance 0.11

- **In one sentence**: A pedagogical survey of nuclear density functional theory that builds from Gross-Pitaevskii and nonlinear Schrödinger mean-field equations to Hartree-Fock and nuclear DFT, with numerical studies (via the GPU-accelerated nedf-py package) of Hartree-Fock convergence across more than 3,000 nuclei, collective motion, heavy-ion collisions, and extensions to superfluidity, fission, and compound nucleus formation.
- **In plain words**: This paper is a guided tour of the mathematical tools physicists use to model atomic nuclei, the dense cores of atoms, as collections of many interacting particles. The author starts with a simpler theory developed for ultracold gases and works up to models of nuclei, then runs computer simulations of nuclear shape changes, nuclei colliding at low energy, and how nuclei split apart. The text describes these as illustrations of what the methods can and cannot do, rather than as new discoveries.
- **Why it matters**: It is useful as a teaching resource that connects a widely used but hard-to-learn framework to its physical foundations, and it reports a large-scale convergence test across more than 3,000 nuclei. The text does not say how these tools will be applied beyond nuclear physics, so any wider connection is uncertain.
- **Background needed**: - Atomic nucleus: a tiny dense core of protons and neutrons; nuclear physics studies its structure and reactions.
- Many-body problem: predicting the behavior of many interacting particles is very hard to solve exactly, so approximations are used.
- Mean-field theory: each particle is treated as moving in an average field produced by all the others.
- Schrödinger equation: the basic equation of quantum mechanics describing how a wave function evolves; "nonlinear" versions include extra terms that depend on the wave function itself.
- Gross-Pitaevskii equation: a nonlinear equation describing Bose-Einstein condensates, clouds of atoms cooled near absolute zero that behave as one quantum wave.
- Hartree-Fock: a standard mean-field method for fermions (particles such as protons and neutrons that obey the Pauli exclusion principle).
- Density functional theory: a method that describes a system through its particle density rather than full wave functions.
- Superfluidity: flow without resistance, here applied to paired nucleons.
- Heavy-ion collision: two heavy nuclei smashed together in an accelerator. · level: research-level

<details><summary>Original abstract</summary>

We present a pedagogical survey of nuclear density functional theory, emphasizing the physical ideas underlying the theory and its application to the structure and dynamics of atomic nuclei. Beginning with the Gross-Pitaevskii equation describing Bose-Einstein condensates, we introduce the nonlinear Schr\"{o}dinger equations characteristic of mean field theories of interacting quantum systems. We then turn to fermionic systems, introducing Hartree-Fock theory and its extension to nuclear density functional theory. To illustrate both the capabilities and limitations of these methods and several characteristic features of nuclear structure and dynamics, we undertake a series of numerical investigations using \texttt{nedf-py}, a GPU-accelerated Python package developed for this work. These investigations include a study of the convergence properties of the Hartree-Fock method across more than 3,000 nuclei, as well as simulations of nuclear collective motion and low-energy heavy-ion collisions. Finally, we consider extensions beyond Hartree-Fock theory, introducing the physics of fermionic superfluidity and discussing recent advances in the microscopic description of nuclear fission and compound nucleus formation. These examples illustrate how the theoretical foundations developed here connect to the frontiers of contemporary nuclear many-body physics. The calculations discussed in this paper range from those performed on a single desktop GPU to those utilizing some of the world's largest supercomputers.

</details>

## Quantum information and computing

### [Quantum machine learning for breast imaging: comparative benchmarks and resource estimates for amplitude encoding](https://arxiv.org/abs/2612.06503)
*Rana Saad, Achraf Toufah, Moulay Youssef El Hafidi* · `eess.IV` · arXiv:2612.06503v1 · relevance 0.19

- **In one sentence**: A benchmark study comparing variational quantum models with matched classical models on breast-imaging tasks, with resource estimates showing how amplitude encoding of mammograms scales in circuit depth.
- **In plain words**: This paper asks whether quantum machine learning can help read breast scans, where labelled training examples are scarce. The authors trained small quantum models and carefully size-matched classical models on three tasks and mostly found no clear advantage for the quantum side. They also estimated that encoding full-resolution mammograms into a quantum circuit would need far more circuit depth (roughly, the number of sequential steps) than current hardware can run.
- **Why it matters**: It is a fairly rigorous, matched-baseline check of a popular claim, and its scaling estimate suggests that how images are loaded into a quantum circuit is the bottleneck. Its relevance to near-term clinical use is limited by the simulation-only evaluation and the small images tested.
- **Background needed**: - Quantum machine learning: using small quantum circuits with tunable settings as a learning model, trained by classical optimisers.
- Variational circuit: a quantum circuit whose gate angles are adjusted during training, like weights in a neural network.
- Amplitude encoding: storing a list of numbers (for example, image pixels) in the amplitudes of a quantum state; it is compact but often needs deep circuits to prepare.
- Statevector simulation: running the quantum circuit exactly on a classical computer, so results are noise-free but limited to small sizes.
- Circuit depth: the number of sequential layers of operations; hardware can only run circuits up to a certain depth before noise dominates.
- Matched classical baseline: a conventional model with a similar number of parameters or training budget, used for fair comparison.
- Metrics: AUROC (ability to rank positive cases above negative ones) and quadratic weighted kappa (agreement on ordered categories such as BI-RADS grades).
- Generalisation gap: the difference between performance on training data and on new data. · level: research-level

<details><summary>Original abstract</summary>

Objective: Quantum machine learning is a promising route to better generalisation from the limited labelled data typical of breast imaging. We compare variational quantum models with matched classical models on clinical breast-imaging tasks and quantify the circuit resources that amplitude encoding of mammograms requires. Approach: Variational quantum and matched classical heads were compared on three tasks, with every quantum model evaluated by exact classical statevector simulation: BI-RADS assessment on CBIS-DDSM (two seeds, exploratory), multimodal malignancy classification on RSNA-2023 (20 paired seeds) and a matched-budget replication on BreastMNIST. Amplitude-encoding circuits were transpiled to a superconducting backend model at five image sizes up to 32x32 pixels, and the fitted depth law was extrapolated to clinical resolutions. Main results: A hybrid quantum head matched a ResNet50 head on quadratic weighted kappa (+0.015) and trailed on macro-AUROC (-0.016); a variational fusion head showed no significant difference from a parameter-matched classical head ($\Delta$AUROC -0.0063 [-0.0132, +0.0006]); and in a matched-budget replication of a published 57-parameter quantum convolutional network, a 50-parameter classical control was ahead at every training size. Ordinal decoders roughly halved the generalisation gap of both heads. Transpiled depth grew by about 8.3 per pixel, which places mammographic resolutions 136 to 5,655 times beyond an executable depth of $10^4$. Significance: Input encoding is the key design challenge for quantum models in mammography. Encodings of low-dimensional representations, evaluated against matched classical baselines, are a promising direction for clinical quantum machine learning.

</details>

### [Strong converse for visible ensemble-source quantum state redistribution](https://arxiv.org/abs/2612.07895)
*Kohdai Kuroiwa* · `quant-ph` · arXiv:2612.07895v1 · relevance 0.15

- **In one sentence**: The paper proves a strong converse for the full achievable rate region of visible ensemble-source quantum state redistribution, using a Rényi-entropy method.
- **In plain words**: The paper studies a quantum version of sending information between parties while keeping the correlations among them intact. Here the quantum states being sent come from a known mixture (an ensemble) rather than identical copies, and the sender may use the label of each sampled state. The authors show that if the communication rate goes beyond the limit, the chance of success drops sharply to zero, not just gradually.
- **Why it matters**: Strong converses pin down exactly where a task stops being possible, which makes the achievable-rate limits sharp rather than approximate. The authors say their Rényi-entropy method may carry over to other tasks with ensemble sources, but the text does not show any such extension.
- **Background needed**: - Quantum state: a description of a quantum system, which can be in superpositions and entangled with other systems.
- Quantum state redistribution: moving part of a quantum system from sender to receiver while preserving correlations with a referee, using quantum and classical communication plus shared entanglement.
- Ensemble source: a probabilistic mix of quantum states, each drawn with a known probability.
- Visible setting: the sender knows which state was drawn and can use that label when encoding.
- Achievable rate region: the set of communication rates at which the task can be done with high accuracy.
- Strong converse: beyond the rate limit, success probability falls toward zero, rather than just becoming imperfect.
- Rényi entropy: a family of information measures that generalizes Shannon and von Neumann entropy and is used here as the analysis tool. · level: research-level

<details><summary>Original abstract</summary>

Strong converse is a remarkable phenomenon in information theory: the accuracy of an information-processing task drops abruptly to zero once one attempts to operate beyond the threshold at which faithful execution is possible. In this work, we investigate the strong converse property for visible ensemble-source quantum state redistribution. In this task, the sender attempts to transmit a quantum system to the receiver while maintaining correlations among quantum systems held by the sender, the receiver, and the referee, with the assistance of quantum and classical communication and shared entanglement between the sender and the receiver. Conventional quantum state redistribution considers identical copies of a pure state. In ensemble-source quantum state redistribution, by contrast, the target states are drawn from a quantum ensemble, so the model covers more general scenarios. In particular, we focus on the visible setting, in which the sender can use the classical label of the sampled state during encoding. Using a R\'enyi-entropy approach, we establish the strong converse for the entire achievable rate region of visible ensemble-source quantum state redistribution. Our results provide a new strong converse property in quantum information theory, and we believe the method may extend other information-processing tasks involving ensemble sources.

</details>

## Optics and atomic physics

### [Pumping Thermal Motion into a Phonon Laser via Coherent Excitation Addition](https://arxiv.org/abs/2612.06696)
*Yu Zheng, Lyu-Hang Liu, Yuan Tian et al.* · `physics.optics` · arXiv:2612.06696v1 · relevance 0.11

- **In one sentence**: The paper reports a levitated silica microsphere in an asymmetric dual-beam trap, where coherent optical pumping with phase-matched push-pull forces and energy-dependent feedback turns a thermally moving mechanical mode into a phonon laser, with no gain medium or cavity.
- **In plain words**: The researchers studied how to make a tiny vibrating object move in a single, coherent, organized way instead of jiggling randomly from heat. They levitated a small glass sphere with laser light in open air and pushed on its motion in a carefully timed way. As the pushing increased, the sphere's vibration went from random heat-driven motion to a steady, laser-like oscillation.
- **Why it matters**: The claim is that laser-like coherence can be produced by adding coherent energy to a mode, rather than by the usual gain medium inside a cavity. This could matter for precision frequency measurement in noisy environments, but the text does not show how broadly the approach applies beyond this levitated-particle setup.
- **Background needed**: - A phonon laser is the mechanical analogue of a light laser: it produces coherent vibrations rather than coherent light.
- Thermal Brownian motion is the random jiggling of an object caused by heat; it is incoherent.
- Coherence means the oscillation has a stable phase and frequency; a narrower linewidth indicates a purer frequency.
- g²(0) is a measure of photon or phonon statistics at zero time delay; a value near 2 indicates thermal randomness, and a value near 1 indicates a steady, laser-like state.
- Optical levitation uses focused laser beams to hold a particle without physical contact.
- Conventional lasers need a gain medium (a material with population inversion) and a cavity (mirrors that feed light back). · level: research-level

<details><summary>Original abstract</summary>

High thermal mode occupation alone cannot establish laser coherence, which typically requires intracavity gain. Incoherent thermal pumping introduces randomly phased excitations and produces only a heated thermal state. Here we employ coherent excitation addition to pump a thermal mechanical mode into a phonon-lasing state, requiring neither an inverted medium nor a cavity. We realize this with a silica microsphere levitated in an asymmetric dual-beam trap at atmospheric pressure. A phase-matched push-pull optical force provides mechanical gain, while energy-dependent feedback saturates it at a finite amplitude. Increasing coherent pumping drives the mode from thermal Brownian motion to phonon lasing, with the linewidth narrowing from $12.9\,\mathrm{kHz}$ to $5.46\,\mathrm{Hz}$ and the zero-delay second-order correlation $g^{(2)}(0)$ falling from $1.983$ toward unity. These results demonstrate that laser coherence can be achieved through external coherent excitation addition, complementing the conventional cavity-based scheme with a gain medium. This approach also enables precise frequency measurement under strong environmental decoherence.

</details>

### [Photonic-chip-enabled computational aberration correction for high-performance electron spectroscopy](https://arxiv.org/abs/2612.07078)
*Chenyu Guo, Jian Li, Ting Lei et al.* · `physics.optics` · arXiv:2612.07078v1 · relevance 0.10

- **In one sentence**: A photonic-chip microresonator imprints a frequency comb of photon sidebands onto an electron beam, giving an optical energy reference for computationally calibrating and correcting aberrations in a magnetic-sector electron spectrometer.
- **In plain words**: Electron microscopes can measure the energy of electrons that have interacted with a sample, which reveals chemistry and materials properties. The spectrometers that do this normally need bulky, complicated electron optics to correct distortions before the signal is recorded. This paper instead uses a tiny light-based chip to put a ladder of evenly spaced energy markers onto the electron beam, and then uses those markers to correct the distortions in software.
- **Why it matters**: The approach moves part of the job of spectrometer calibration and aberration correction from hardware into a photonic chip plus computation, which could make precise electron spectroscopy cheaper and more widely available. The text reports results for one spectrometer type and does not show how well it would transfer to other instruments, so its broader impact is still an open question.
- **Background needed**: - Electron spectroscopy: measuring how much energy electrons lose or gain when they pass through a sample, which identifies the chemical and electronic makeup of the material.
- Aberration: a systematic distortion in an instrument's optics that blurs or shifts the measurement.
- Magnetic sector spectrometer: a device that bends electrons with a magnetic field, spreading them by energy so they can be counted.
- Microresonator frequency comb: a tiny optical ring on a chip that produces many light frequencies at evenly spaced intervals, like the markings on a ruler.
- Photon sidebands: small energy packets of light that are absorbed or emitted alongside the electron, creating reference peaks at known energy offsets.
- Computational correction: fixing distortions after data are collected using software models rather than adjusting physical lenses. · level: research-level

<details><summary>Original abstract</summary>

Computational methods are reshaping microscopy by extracting information beyond conventional imaging and correcting instrumental imperfections after acquisition. In electron microscopy, four-dimensional scanning transmission electron microscopy and computational reconstruction techniques have enabled retrospective aberration correction and resolution beyond conventional limits. Electron spectroscopy complements imaging by probing the chemical, electronic, vibrational and optical properties of matter at atomic scales. Yet high-performance electron spectrometers still rely heavily on sophisticated electron optics to suppress aberrations before detection. Here we introduce optically referenced computational electron spectroscopy, in which a photonic-chip microresonator imprints a comb of precisely spaced photon sidebands onto the electron beam, providing a frequency-referenced energy ruler for computational calibration and aberration correction. With only 9~$\mu$W of optical input power, the proposed scheme generates about 125 reference sidebands, with an energy span that can be extended by increasing the optical power. Applied to a $90^\circ$ homogeneous-field magnetic sector without multipole aberration correctors, the approach suppresses electronvolt-scale spectral distortions, reducing residual contributions of modeled aberrations to a few millielectronvolts. We further demonstrate the recovery of spectral features across both low-loss and core-loss regimes, highlighting the versatility of the computational correction framework. By transferring spectrometer calibration and aberration correction from complex electron-optical hardware to a photonic and computational framework, our approach establishes a new architecture for high-performance electron spectrometers, with the potential to make nanoscale chemical, vibrational and optical spectroscopy more precise and broadly accessible.

</details>

## Fluids and plasma

### [Lagrangian tracking of plasma blobs from drift-wave to interchange scrape-off-layer turbulence](https://arxiv.org/abs/2612.07219)
*K. Lim, L. S. Chan, F. Xing et al.* · `physics.plasm-ph` · arXiv:2612.07219v1 · relevance 0.09

- **In one sentence**: Lagrangian tracer analysis of how plasma inside density blobs in the tokamak scrape-off layer is retained and transported radially across drift-wave-dominated and interchange-dominated turbulence regimes in 2D flux-driven drift-reduced fluid simulations.
- **In plain words**: This paper studies lumps of hot plasma, called blobs, that drift outward from the edge of a fusion device (a tokamak) and can damage the walls. Instead of only tracking where the blobs move, the authors follow virtual tracer particles carried by the flow to see how much of the plasma originally inside a blob actually leaves with it. They find that blobs can move outward while losing their original plasma, and that the answer depends on which turbulence regime dominates.
- **Why it matters**: Blobs are a major route for heat and particles to reach the reactor wall, so knowing whether the blob's motion really carries its plasma matters for edge-transport models. The text is a simulation study and does not show the result directly in experiments; its link to real devices is implied rather than demonstrated.
- **Background needed**: - Scrape-off layer (SOL): the thin outer edge region of magnetically confined plasma where open field lines carry heat and particles outward.
- Blob: a filament-like packet of denser, hotter plasma that is ejected outward across magnetic field lines.
- Drift-wave vs. interchange turbulence: two instability types driving edge turbulence; drift waves are wave-like, interchange is buoyancy-driven, and the regime changes how blobs behave.
- ExB flow: the drift motion of charged particles caused by electric and magnetic fields; a Lagrangian tracer is a virtual particle that follows this flow.
- Eddy time: a characteristic turnover time of a swirling turbulent structure.
- Strain and diffusion: stretching of the flow and random spreading that mix plasma between a blob and its surroundings.
- Flux-driven simulation: a model where turbulence is sustained by sources rather than imposed gradients. · level: research-level

<details><summary>Original abstract</summary>

The retention and radial transport of plasma within blobs in the scrape-off layer (SOL) are investigated using Lagrangian tracers advected by the ExB flow in two-dimensional, flux-driven, drift-reduced fluid simulations ranging from drift-wave (DW)-dominated to interchange (IC)-dominated turbulence. In both regimes, density blobs persist for several eddy times while exchanging plasma with their surroundings. In DW-dominated turbulence, blobs propagate relative to the plasma, losing half their initial plasma within approximately one eddy time without transporting it outward. In contrast, IC blobs retain half their initial plasma for approximately two eddy times and carry it outward, while strain and diffusion lead to plasma exchange. In IC-dominated turbulence, newly entrained plasma accounts for about 40% of the blob-associated radial flux at the reference detection threshold, whereas rotationally coherent vortices contribute little to radial transport. A reduced model combining relative pattern motion and mixing due to strain and diffusion captures the regime dependence of plasma retention, although it systematically underestimates retention times. These results demonstrate that outward blob propagation does not necessarily imply outward transport of the plasma initially contained within blobs.

</details>

### [Moisture dynamics and inertial-particle clustering in multiphase stratified turbulence](https://arxiv.org/abs/2612.06452)
*Gast\'on Fainsod, Pablo Daniel Mininni* · `physics.flu-dyn` · arXiv:2612.06452v1 · relevance 0.08

- **In one sentence**: Direct numerical simulations of a moist, stratified Boussinesq flow with water vapor, liquid water and latent heat show how inertial particle transport and Voronoi-based clustering are shaped by turbulence, gravity waves and moisture structure.
- **In plain words**: This paper studies how tiny particles carried by air move and bunch together in a layered, moist atmosphere, where turbulence mixes with gravity waves and water can change between vapor and liquid. The authors ran three-dimensional computer simulations and found that stratification boosts sideways spreading of particles while damping up-and-down motion. They also found that particles cluster most in turbulent layers, and less (but still noticeably) near the boundaries between vapor-rich and liquid-rich air.
- **Why it matters**: Clustering of droplets or aerosols affects processes such as cloud formation and rain development, so how moisture organization changes it may matter for atmospheric modeling. The text does not quantify how large this effect is in real clouds, so its practical reach is uncertain.
- **Background needed**: - Inertial particles: particles heavy or large enough that they do not follow the air exactly, so they drift relative to it.
- Preferential concentration: inertial particles gather in some regions of turbulence rather than spreading evenly; this is usually linked to strain-dominated regions of the flow.
- Stratification: layering of air by density, as in the atmosphere, which suppresses vertical motion and supports gravity waves.
- Boussinesq model: a simplified fluid model that treats density changes as small except where they drive buoyancy.
- Latent heat: heat released or absorbed when water changes phase (condensation or evaporation).
- Direct numerical simulation (DNS): solving the full flow equations on a fine grid without turbulence modeling.
- Voronoi tessellation: a way of dividing space into cells around each particle; small cells indicate crowding.
- Mean-square displacement and multi-particle dispersion: measures of how far particles spread over time, alone and in groups. · level: research-level

<details><summary>Original abstract</summary>

The dynamics of inertial particles in turbulent flows plays a central role in atmospheric and environmental processes. While preferential concentration and clustering of inertial particles have been extensively studied in homogeneous and isotropic turbulence, less is known about their behavior in stratified moist flows where turbulence coexists with gravity waves and phase transitions. We investigate the transport and clustering of inertial particles in three-dimensional direct numerical simulations of a moist Boussinesq model that includes water vapor, liquid water, and latent heat release. Simulations reveal the emergence of strongly anisotropic turbulent states characterized by layered moisture structures and the coexistence of turbulence-dominated and wave-dominated regions. We analyze particle transport through mean-square displacements and multi-particle dispersion, showing that stratification enhances horizontal transport while suppressing vertical motion. Using three-dimensional Vorono\"i tessellations, we quantify preferential concentration and show that clustering depends on both particle inertia and the degree of moist stratification. Beyond the classical tendency of inertial particles to accumulate in strain-dominated regions, clustering is also influenced by moisture structures: a second-order correction in the particle response time couples the divergence of the particle velocity to buoyancy gradients, and its contribution is non-negligible for the more inertial particles. Clustering is strongest in turbulence-dominated layers, while in the wave-dominated layers found near the interfaces separating vapor-rich and liquid-water-rich regions it is weaker but persists. The results suggest that phase transitions and the spatial organization of moisture can provide an additional mechanism affecting particle clustering in turbulence.

</details>

## Biological physics

### [Sensing Life Beyond the Classical Limit: Quantum Biotechnology from Cell to Clinic](https://arxiv.org/abs/2612.07508)
*Issam A. Awad, Warwick P. Bowen, Robijn F. Bruinsma et al.* · `physics.bio-ph` · arXiv:2612.07508v1 · relevance 0.11

- **In one sentence**: A review that surveys 27 quantum biotechnologies, sorts proposed quantum effects in biology by strength of evidence, and poses 32 open problems spanning neuroscience, metabolism, disease, molecular biophysics, and open quantum systems in living matter.
- **In plain words**: The paper asks how quantum physics, which normally shows up only at very small scales, is being used to measure living systems, from clinical brain sensors to probes inside single cells. It catalogues existing and proposed methods, saying for each what quantum resource it uses, what it adds over the best existing method, how far it reaches today, and its main limitation. It also ranks claims that quantum effects play a role in biology by how strong the evidence is, and suggests milestones for the next twenty years.</plain>
<parameter name="why">The text reports that quantum magnetometers are already used to record brain activity clinically and that hyperpolarized MRI is used on patients. Its proposed next steps, such as using radio waves to switch spin coherence in a protein on and off while watching gene expression, are speculative and are not shown to work here, so their promise is uncertain.</why>
<parameter name="background">- Quantum sensing: using quantum states, such as the spin of an electron or nucleus, as very sensitive detectors of magnetic fields or chemical environment.
- Spin qubit: a tiny quantum bit based on a particle's spin, which can be put into and held in a superposition of states for a short time (coherence).
- Hyperpolarized MRI: a method that boosts the magnetic signal of a molecule so MRI can image its chemistry, such as tumor metabolism.
- Radical pair: a pair of molecules each carrying an unpaired electron; their spin states can change reaction yields, and magnetic fields can influence this.
- Ensemble vs. single molecule: current genetically encoded probes report averages over many copies, while the paper argues single-copy readouts would be more informative.
- Open quantum system: a quantum system that exchanges energy or information with a noisy environment, as living tissue does.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Quantum sensing now operates in living systems. Quantum magnetometers record brain activity in the clinic, and hyperpolarized magnetic resonance imaging (MRI) maps tumor metabolism in patients. Within the past two years, a genetically encoded spin qubit has been driven coherently in cooled human cells, and radio waves have driven radical-pair spin dynamics in living bacteria and a living animal. We assess 27 quantum biotechnologies, from clinical magnetometers and hyperpolarized MRI to probes inside living cells and entangled light. For each we state the quantum resource it uses, what it adds beyond the best available method, the scale it reaches today, and its main limitation. Classical biophysics moved from ensembles in tissue to single molecules in cells a generation ago. The genetically encoded probes demonstrated so far are read as averages over many copies. A single copy, read alone, would report the magnetic field, nuclear spins, and radicals within a few nanometers of one protein in a living cell. Radio waves can shift radical-pair yields in a protein. Switching them on and off while recording a cellular response, such as gene expression, would show whether spin coherence in a protein can control that response. We sort proposed quantum effects in biology by the strength of their evidence, from established to speculative, and treat living matter as a laboratory for open quantum systems. We set milestones from laboratory demonstration to clinical use over the next twenty years, and pose 32 open problems in neuroscience, metabolism, pathological processes and treatment, cell and molecular biophysics, measurement and control of biomolecules, quantum biology, and open quantum systems in living matter.

</details>

## Climate, atmosphere and Earth

### [Km-scale weather forecasts in regions with little to no data](https://arxiv.org/abs/2612.06594)
*Bj\"orn L\"utjens, Paolo Giani, Campbell D Watson et al.* · `physics.ao-ph` · arXiv:2612.06594v1 · relevance 0.11

- **In one sentence**: A machine-learning emulator of km-scale (1-10 km) weather physics, pretrained on WRF simulations over the Americas, is tested zero-shot and few-shot on regions it never trained on, including across hemispheres.
- **In plain words**: Detailed weather models that capture thunderstorms and other small-scale events are slow and expensive to run, and they need high-resolution data that exists only in a few places. This paper trains a fast machine-learning stand-in on simulated data from North and South America and tests whether it works in regions it never saw. The authors report that it can reproduce some mesoscale weather and mountain winds, and that starting from this pretraining cut the local data needed by up to 97% compared with training from scratch.
- **Why it matters**: Many parts of the world lack the fine-resolution data needed to build forecasting tools, so a model that transfers to new regions could extend local forecasts to data-poor areas. The text does not show how well this holds up in practice beyond the tested regions, so its wider usefulness remains to be seen.
- **Background needed**: - Km-scale models: weather simulations with grid cells about 1-10 km wide, fine enough to represent convection (vertical, storm-like air motion).
- Emulator: a machine-learning model trained to imitate a slower physics-based model, but much faster to run.
- Reanalysis: a reconstructed historical weather record that blends observations with a model; ERA5 is a widely used global one.
- WRF and HRRR: physics-based regional weather models; HRRRv1 is a US forecasting system used here as a benchmark.
- Zero-shot vs few-shot: zero-shot means no training data from the target region; few-shot means a small amount of target data is used.
- Hemisphere flip augmentation: a data trick that mirrors training data across the equator so the model sees more varied examples.
- Mesoscale: weather features spanning roughly tens to hundreds of kilometres, such as sea breezes or storm complexes. · level: research-level

<details><summary>Original abstract</summary>

Physics-based models that explicitly resolve convection at km-scale (1-10km) are essential to forecasting extreme weather. Emulating these models with machine learning (ML) improves the mean skill and computational cost of regional weather forecasts, but ML training requires km-scale (re-)analysis datasets that are unavailable across much of the world. So, km-scale emulators only exist in a few regions. We propose a km-scale emulator that can generalize outside of its training region. In a "zero-shot" setting the emulator has never seen the test regions during training and can simulate mesoscale atmospheric phenomena, match a weather model's (HRRRv1) mean surface forecasting skill, and resolve mountain winds better than most global ML weather emulators (represented by ERA5). In a "few-shot" setting in which limited km-scale reanalysis data over the test regions is available, we show that pretraining on other regions can reduce data requirements by up to 97% in comparison to training a region-specific emulator from scratch. We achieved these results by pretraining our emulator, Prithvi-WxCv2, on randomly sampled tiles from km-scale WRF data in North and South America, replacing lat-lon encodings with boundary forcings, and introducing a hemisphere flip augmentation. Our results demonstrate that emulators can learn internal representations of atmospheric dynamics that generalize to a new region -- even across hemispheres -- taking a step towards km-scale forecasts anywhere in the world.

</details>

### [Summertime midlatitude circulation trends: important mechanisms, their representation in a seasonal prediction system, and the role of external forcing](https://arxiv.org/abs/2612.07794)
*Jacob W. Maddison, Daniel J. Befort, Michael Mayer et al.* · `physics.ao-ph` · arXiv:2612.07794v1 · relevance 0.10

- **In one sentence**: Attributes observed summertime Northern Hemisphere upper-level circulation trends to subtropical Rossby wave sources linked to the Indian summer monsoon, and examines why ECMWF seasonal hindcasts and CMIP simulations underestimate those trends, using counterfactual CO2-forcing hindcast experiments.
- **In plain words**: Several recent very hot northern summers have shown a large wave-like pattern in the high-altitude winds that circles the Northern Hemisphere. Reanalysis data (blended records of past weather) show this pattern strengthening over recent decades, but forecast models run for seasons ahead and long climate simulations show much weaker strengthening. The paper traces the cause to heat sources over the Indian monsoon region that send waves northward, and finds that the models represent these sources and their response too weakly.
- **Why it matters**: The pattern is linked to regional extreme heat in Europe, so a model that underestimates it may underestimate such risk. The text suggests the monsoon and CO2 response as likely causes, but the link to European extremes is stated as an implication rather than tested in the abstract.
- **Background needed**: - Rossby waves: large meandering waves in the upper atmosphere that steer weather systems; a "circumglobal" wave wraps around the whole hemisphere.
- Wave-5 pattern: a circulation shape with five crests around the globe.
- Reanalysis: a reconstruction of past weather that combines observations with a forecast model.
- Seasonal hindcast: a model run started from past observed conditions and run for months ahead, used to test how well the model predicts a season.
- CMIP: a multi-model set of long climate simulations used for climate projections.
- Subtropical Rossby wave source: a region of atmospheric forcing near the subtropics (here tied to the Indian monsoon) that generates Rossby waves.
- Counterfactual experiment: a model run with forcing altered (here, anthropogenic forcing held constant or amplified) to test its effect. · level: research-level

<details><summary>Original abstract</summary>

Several recent extremely hot boreal summers have featured a Northern Hemisphere extratropical circulation pattern resembling an amplified circumglobal Rossby wave. Consistent with this, upper-level circulation trends in reanalyses over recent decades exhibit a pronounced wave-5 pattern. However, these trends are substantially weaker in initialized seasonal hindcasts from ECMWF and in free-running CMIP climate simulations. Here, we investigate the mechanisms driving the circulation trends in reanalysis and why seasonal hindcasts fail to reproduce their magnitude. We show that midlatitude Rossby wave trends are linked to changes in the subtropics. In particular, subtropical Rossby wave sources associated with the Indian summer monsoon promote large-scale wave patterns resembling the observed circulation trend, while the wave source itself exhibits a significant positive trend over the recent period. Both this trend and the model response to the Rossby wave source are weaker in the seasonal hindcasts, potentially explaining their weaker circulation trends and pointing to deficiencies in the representation of, and/or response to, the monsoon. We further investigate the role of external forcing, particularly CO2, using novel counterfactual seasonal hindcast experiments in which anthropogenic forcing since 1993 is either held constant or amplified. Amplifying CO2 forcing improves the simulated circulation trends, suggesting that the model response to increasing CO2, including its influence on ocean warming, may be too weak. Our results highlight the importance of accurately representing the Indian summer monsoon and its forced response to climate change for simulating and projecting large-scale circulation changes affecting Europe, with important implications for regional extreme-temperature events.

</details>

## Cosmology

### [Probing Neutrino Physics and Gravity with Large-Scale Structure and Beyond](https://arxiv.org/abs/2612.07022)
*Sourav Pal* · `astro-ph.CO` · arXiv:2612.07022v1 · relevance 0.16

- **In one sentence**: A PhD thesis using the redshift-space bispectrum, multi-tracer cross-correlations (including Lyman-alpha and 21-cm), and EFT of Large-Scale Structure to constrain massive and interacting neutrinos and Hu-Sawicki f(R) modified gravity.
- **In plain words**: This thesis asks how two things, tiny neutrino masses and possible changes to Einstein's theory of gravity, leave fingerprints on how matter clumps together across the universe. The author uses detailed patterns in galaxy positions and other cosmic signals to look for those fingerprints. The text reports that current galaxy survey data rule out some moderately interacting neutrino scenarios, and that forecasts suggest future surveys could measure the total neutrino mass to about 0.02 eV.
- **Why it matters**: Neutrino mass and the nature of gravity are open questions in fundamental physics, and large galaxy surveys are one of the few tools that can test them at cosmic scales. The thesis's claims are framed as forecasts and analyses within its own models, so their real-world weight depends on how future surveys perform.
- **Background needed**: - Large-scale structure: the web of galaxies and dark matter that forms over cosmic time.
- Neutrinos: nearly massless, weakly interacting particles; their mass slows how fast matter clumps.
- General Relativity: Einstein's theory of gravity; f(R) gravity is one proposed modification.
- Power spectrum vs. bispectrum: the power spectrum measures clumping at each scale; the bispectrum measures correlations among three points, carrying extra information.
- Redshift-space distortions (RSD): galaxy positions appear shifted by their motion along our line of sight.
- Effective Field Theory of LSS (EFT of LSS): a framework for modelling clustering on large scales where simple theory works.
- BOSS DR12 and Euclid, CMB-S4: galaxy survey data and future surveys/experiments used or forecast.
- Lyman-alpha and 21-cm: hydrogen-based signals used as tracers at high redshift (early cosmic times). · level: research-level

<details><summary>Original abstract</summary>

The large-scale structure of the Universe provides a powerful laboratory for testing fundamental physics. This thesis investigates two phenomena that govern cosmic structure formation: the suppression of growth by massive and interacting neutrinos, and the potential enhancement of structure driven by modifications to General Relativity, specifically $f(R)$ gravity. Using higher-order clustering statistics, namely the redshift-space bispectrum, and multi-tracer cross-correlations at intermediate and high redshifts, it shows how the distinct signatures of neutrino physics and of the nature of gravity can be robustly extracted. Employing the Effective Field Theory of Large-Scale Structure with BOSS DR12 full-shape data, the thesis significantly tightens lower bounds on the onset of neutrino free-streaming, ruling out moderately interacting modes with current data, and projects $\sigma(\sum m_\nu) \approx 0.02$ eV for future Euclid and CMB-S4 joint analyses. To probe smaller scales and higher redshifts, it develops a novel model for the Lyman-$\alpha$ and 21-cm cross-correlation power spectrum; forecasts show that this multi-tracer approach substantially improves over CMB-S4 alone in constraining moderately interacting neutrino modes. The central focus is the redshift-space bispectrum. By modifying Eulerian perturbation theory kernels to include redshift-space distortions (RSD) and the scale-dependent effects of Hu-Sawicki $f(R)$ gravity, a full spherical harmonic decomposition of the bispectrum is performed. RSD substantially amplifies the signatures of both massive neutrinos and modified gravity, and the monopole and quadrupole from folded and squeezed triangles deliver signal-to-noise ratios of $\sim 30$ and $15$ for $|f_{R0}| = 10^{-5}$. The redshift-space bispectrum thus yields independent, high-precision constraints beyond the reach of power-spectrum-only analyses.

</details>

### [Testing the Limits of Neutrino-Assisted Early Dark Energy](https://arxiv.org/abs/2612.07982)
*Mary Gerhardinger, Tanvi Karwal, Justin Khoury et al.* · `astro-ph.CO` · arXiv:2612.07982v1 · relevance 0.14

- **In one sentence**: A study of a neutrino-coupled early dark energy scalar field, showing via an estimated bound and background-level MCMC fits for quartic and axion-like potentials that the peak early-dark-energy fraction is small (order 10^-2 estimated) and that these realizations do little to relieve the Hubble tension.
- **In plain words**: The Hubble tension is a mismatch between two ways of measuring how fast the universe is expanding today. One proposed fix is "early dark energy," an extra field that briefly adds a little energy in the early universe. This paper tests a version where the field is triggered by neutrinos becoming slow-moving near the time matter took over from radiation. The authors find, both from a rough bound and from numerical fits, that the extra energy stays small, so these versions are unlikely to resolve the mismatch much.
- **Why it matters**: It tests whether a natural trigger (neutrinos) can make early dark energy work without fine-tuning, and the result constrains this class of models. The estimate and fits are limited to the representative potentials and trajectories studied, so the conclusions do not rule out more general models.
- **Background needed**: - Hubble tension: early-universe measurements (from the cosmic microwave background) and late-universe measurements of the expansion rate disagree.
- Dark energy / scalar field: a field whose energy density acts like a repulsive push; early dark energy means it matters only briefly around redshift z ~ 3000.
- Fine-tuning and coincidence problem: the field needs carefully chosen starting values and a very light mass; coupling to neutrinos is proposed as a natural trigger.
- Neutrinos becoming non-relativistic: neutrinos move slower near matter-radiation equality, changing their energy density.
- Effective field theory (EFT): a framework limiting couplings to those consistent with low-energy physics.
- MCMC: Markov Chain Monte Carlo, a statistical method for fitting model parameters to data.
- Peak EDE fraction f_EDE: the largest share of total energy density held by the early dark energy field. · level: research-level

<details><summary>Original abstract</summary>

The Hubble tension may point to new physics around matter-radiation equality. Early Dark Energy (EDE) is a family of models which can relieve this tension through a scalar field that contributes $\sim$10\% of the total energy density around $z \sim 3000$ and rapidly becomes negligible thereafter. Doing so, however, requires tuning the field's initial conditions so that it becomes dynamical at this epoch and demands an unnaturally small scalar mass. We study a variant in which the scalar couples to the Standard Model neutrinos: as neutrinos become non-relativistic near equality, their energy density sources the field, supplying a physical trigger for the EDE epoch and potentially alleviating the coincidence problem. We investigate several realizations of this mechanism. For convex potentials and trajectories that adiabatically track the effective-potential minimum, the balance between the bare potential and the neutrino coupling bounds the scalar energy density in terms of the neutrino stress-energy trace. Combining this with the effective field theory (EFT) restriction on the coupling yields an estimated upper bound on the peak EDE fraction of order $10^{-2}$ for a benchmark interacting-neutrino mass of $0.5\,\mathrm{eV}$, which is below the $f_{\rm EDE}\sim0.1$ typically required to appreciably alleviate the Hubble tension. We test this prediction numerically using background-level Monte Carlo Markov Chain (MCMC) analyses for quartic and axion-like potentials, supplemented by background evolution calculations for a sextic potential. The numerical results favor small EDE fractions for the representative models considered, with the inferred Hubble constant remaining close to its $\Lambda$CDM value. Our results therefore place significant constraints on these realizations of neutrino-assisted EDE, while leaving open the possibility of more general potentials and dynamical trajectories.

</details>

## Galaxies

### [Ansky: Quasi-periodic eruptions in a supermassive black hole binary](https://arxiv.org/abs/2612.07076)
*Na Wang, Tong Liu, Yan-Qing Qi et al.* · `astro-ph.HE` · arXiv:2612.07076v1 · relevance 0.19

- **In one sentence**: A proposed hierarchical triple model, with a satellite black hole crossing a supermassive black hole's accretion disc and an outer supermassive companion, is offered to explain the lengthening recurrence intervals of the quasi-periodic X-ray eruptions from Ansky (ZTF19acnskyy).
- **In plain words**: Some galaxy centres give off repeating bursts of soft X-rays, and the source called Ansky has been repeating them at gradually longer intervals, from about 5 days in 2024 to about 13.5 days in early 2026. The authors propose that a smaller black hole orbiting inside the disc of gas around the central giant black hole, pushed around by a second giant black hole further out, could cause this drift. Using only the observed timing, their model qualitatively matches the non-steady pattern of the flare brightness.
- **Why it matters**: If correct, the timing of these eruptions could act as a probe for hard-to-detect black hole companions in galactic nuclei. The text presents this as a proposal fitted to timing alone, so it remains a hypothesis that would need testing against further observations.
- **Background needed**: - Supermassive black hole (SMBH): a black hole millions to billions of times the Sun's mass, found at the centres of galaxies.
- Accretion disc: a flattened, rotating disc of gas spiralling into a black hole, which can glow brightly in X-rays.
- Quasi-periodic eruptions (QPEs): repeating X-ray flares that recur at roughly regular but not exactly fixed intervals, whose cause is still debated.
- Recurrence interval: the time between successive flares.
- Hierarchical triple: three gravitationally bound bodies arranged as a close pair orbited by a more distant third body.
- Orbital geometry: the shape and orientation of an orbit, which determines how often the smaller object crosses the disc. · level: research-level

<details><summary>Original abstract</summary>

Quasi-periodic eruptions (QPEs) are recurrent soft X-ray flares from galactic nuclei whose physical origin remains uncertain. Ansky (ZTF19acnskyy) exhibits a remarkable long-term evolution: its recurrence intervals increased from $\sim$ 5 days in 2024 to $\sim$ 10 days in 2025 and $\sim$ 13.5 days in early 2026, while its peak X-ray luminosity evolved non-monotonically. Here we propose a hierarchical triple system comprising a central supermassive black hole (SMBH), a satellite black hole (sBH) crossing its accretion disc, and an outer SMBH companion. The companion perturbs both the sBH's orbit and the disc orientation, progressively changing their relative geometry. This evolution can reduce the number of effective disc crossings from two to one per orbit, producing distinct recurrence-interval regimes. Subsequent orbital energy exchange with the outer companion further increases the satellite's radial period. Constrained solely by the observed timing, our model qualitatively reproduces the non-monotonic luminosity evolution. Our results provide a dynamical explanation for Ansky's long-term evolution and suggest that QPE timing may offer a new probe of otherwise scarce and elusive SMBH companions in galactic nuclei.

</details>

### [The Magpie project: simulating the faintest satellite galaxies around the Milky Way with hydrodynamical and semi-analytical methods](https://arxiv.org/abs/2612.06626)
*Shi Shao (IMU, NAOC), Carlos S. Frenk (Durham) et al.* · `astro-ph.GA` · arXiv:2612.06626v1 · relevance 0.18

- **In one sentence**: The MAGPIE project pairs high-resolution hydrodynamical zoom-in simulations of Milky Way analogues with the GALFORM semi-analytic model to study the stellar mass function and spatial distribution of faint satellites, including orphan galaxies whose dark matter subhaloes have been disrupted.
- **In plain words**: The paper asks how many small, faint satellite galaxies orbit the Milky Way and where they sit. The authors ran detailed computer simulations of galaxies resembling ours and combined them with a faster statistical model of galaxy formation. They report that the simulated satellite counts agree with what is inferred for the Milky Way above a certain mass, and that adding "orphan" galaxies, whose dark matter halos have been stripped away, extends the count to much fainter objects.
- **Why it matters**: Faint satellites are a test of how galaxies form and of the nature of dark matter, since their numbers and positions depend on both. The text suggests that combining simulations with a semi-analytic model can overcome limits of even the best simulations, but its connection to other observations is not covered here.
- **Background needed**: - Satellite galaxies: small galaxies orbiting a larger host, here the Milky Way.
- Dark matter halo (subhalo): an invisible mass cloud that surrounds a galaxy; a subhalo is one orbiting inside a larger halo.
- Hydrodynamical simulation: a computer model that tracks gas, stars and dynamics together, in detail.
- Zoom-in simulation: a method that re-simulates one region at very high resolution while keeping the large-scale surroundings.
- Semi-analytic model (GALFORM): a faster model that applies recipes for star formation and gas to the dark matter history of a simulation.
- Stellar mass function: how many galaxies exist at each stellar mass.
- Orphan galaxy: a galaxy that remains after its dark matter subhalo has been lost, for physical or numerical reasons, so its position must be tracked by other means. · level: research-level

<details><summary>Original abstract</summary>

We introduce the MilkyWay-Alike Galaxies' Population Inventory and Environment (MAGPIE) project, a suite of high-resolution hydrodynamical zoom-in simulations of Milky Way analogues. We investigate the properties and dynamics of their satellite galaxies, combining the simulations with a semi-analytic galaxy formation model (GALFORM) applied to their dark matter haloes. We focus on the stellar mass function and spatial distribution of satellites. Using GALFORM we trace the orbital evolution of orphan galaxies (galaxies that have lost their subhaloes for physical or numerical reasons) after their subhaloes have been disrupted. In the hydrodynamical simulations the number of satellites converges well with resolution and, in the converged range, $M_\star > 10^5 {~\rm M_\odot}$, it agrees remarkably well with the GALFORM stellar mass function and with the Milky Way data. The inclusion of orphans extends the mass function down to $M_\star > 100 {~\rm M_\odot}$. The predicted total number of satellites agrees with that inferred for the Milky Way and the shape of the predicted stellar mass function is similar to that of the Milky Way. The radial distribution of satellites reflects the accretion history of the host halo, but the satellites end up being more concentrated towards the centre than the overall mass distribution as a result of dynamical processes and tidal interactions. The fraction of orphan satellites increases towards the centre where orphans become dominant. The radial distribution (including orphans) agrees remarkably well with the inferred distribution for the Milky Way. This work highlights the utility of using a semi-analytic model to mitigate the limitations of even the highest-resolution hydrodynamical simulations for studies of faint satellite galaxies.

</details>

## Exoplanets and planetary science

### [Planet formation in compact disks around low-mass M dwarfs: super-Earths abundance and giant planets scarcity](https://arxiv.org/abs/2612.07419)
*Mariana Sanchez, Nienke van der Marel, Michiel Lambrechts et al.* · `astro-ph.EP` · arXiv:2612.07419v1 · relevance 0.17

- **In one sentence**: N-body simulations of planet formation around a 0.1 solar-mass star in compact dust disks (under 40 au) with low turbulence (alpha = 1e-4), varying pebble reservoir, gas disk mass, and embryo distribution, compared against observed close-in and giant planet occurrence rates.
- **In plain words**: Planets around very small, dim stars (M dwarfs) are mostly Earth-to-super-Earth sized, and giant planets are rare. This paper asks whether that pattern can come from planets forming in small, calm disks of gas and dust around such stars. The authors ran computer simulations varying the amount of pebbles, the gas mass, and where the starting seed bodies sit, and then compared the results with observed planet populations.
- **Why it matters**: It offers a specific, testable explanation for why M dwarfs host many super-Earths but few giants, linking disk size and turbulence to planet demographics. The text reports that some simulated rates match observations while small planets are overproduced, so the explanation is promising but not complete.
- **Background needed**: - M dwarf: a small, cool, low-mass star, here about 0.1 times the Sun's mass.
- Protoplanetary disk: the disk of gas and dust around a young star from which planets form.
- Compact disk: a disk that extends only to about 40 astronomical units (roughly 40 times the Earth-Sun distance).
- Pebbles: centimetre-to-metre sized dust clumps that drift inward and can feed growing planets.
- Embryos: early planetary seeds that merge into larger planets.
- N-body simulation: a computer model tracking the gravity of many bodies over time.
- Migration: planets drift inward through the disk (Type I for small planets, Type II for giants opening gaps).
- Alpha (turbulence parameter): a measure of how turbulent the disk gas is; lower values mean a calmer disk.
- Occurrence rate: the fraction of stars that host a planet of a given type.
- Earth masses (M_earth) and Jupiter masses (M_Jup) are the units of planet mass. · level: research-level

<details><summary>Original abstract</summary>

Understanding the diverse exoplanet demographics around very low-mass stars requires considering compact disks, as key planet formation processes depend sensitively on disk properties. We investigate planet formation around a 0.1 M$_\odot$ star in compact dust disks (radii $<40$ au), assuming low gas disk turbulence ($\alpha_{\rm t}=10^{-4}$). We vary the pebble reservoir ($10-30$ M$_\oplus$), gas disk mass ($1$-$10\%$ of the stellar mass), and initial embryo distributions extending from 0.1 au to outer edges of $2$-$10$ au. We use N-body simulations with planet-disk interactions, Type I and II migration, and planetary growth through pebble and gas accretion to study planetary masses, orbital architectures, and occurrence rates. We find that disks with pebble reservoirs below 30 M$_\oplus$ and gas masses above 5 M$_{\rm Jup}$ reproduce key features of the observed close-in planet population, including frequent formation of Earth- and super-Earth-mass planets ($1$-$3$ M$_\oplus$) and less frequent formation of massive planets up to 66 M$_\oplus$ within 0.2 au. Higher pebble masses overproduce intermediate-mass planets, whereas lower gas disk masses yield overly ordered systems. Simulated occurrence rates broadly match observations for close-in planets within 0.2 au and giant planets ($M_{\rm p}>100$ M$_\oplus$) out to 5 au, although planets below 3 M$_\oplus$ are overproduced. Our results suggest that the abundance of super-Earths and scarcity of giant planets around low-mass M dwarfs may result from planet formation in low-viscosity gas and compact dust disks.

</details>

### [Ionization Signature of Circumstellar Material around the Class I Protostar Elias 29 Probed by XRISM/Resolve Fe K$\alpha$ Spectroscopy](https://arxiv.org/abs/2612.07190)
*Shun Inoue, Teruaki Enoto, Yoko Oya et al.* · `astro-ph.SR` · arXiv:2612.07190v1 · relevance 0.14

- **In one sentence**: A 106 ks XRISM/Resolve high-resolution X-ray spectrum of the Class I protostar Elias 29 detects fluorescent Fe Kα emission, which is compared against Cloudy photoionization models of its disk and envelope, finding that X-ray and cosmic-ray ionization alone do not explain the low-ionized Fe ions seen.
- **In plain words**: This paper looks at how X-rays from a young, still-forming star can electrically charge (ionize) the gas and dust around it, which may influence the chemistry of the material that later becomes planets. The authors used the XRISM X-ray telescope to take a long, very detailed spectrum of Elias 29, a young star in the rho Ophiuchi star-forming cloud, and looked for a characteristic iron X-ray glow. They found that the glow is best matched by iron in low charge states, but their model of X-ray and cosmic-ray ionization cannot account for it on its own.
- **Why it matters**: Direct observational constraints on how protostellar X-rays ionize planet-forming disks are scarce, so this is a useful test of models that have mostly been simulation-based. The authors note that the mismatch may come from simplifications such as neglected X-ray scattering, or from extra ionization by energetic particles from the star, with a possible jet-motion explanation for the redshift; the text does not settle which is correct.
- **Background needed**: - Protostar: a very young star still gathering material from a surrounding envelope and disk.
- Class I protostar: an evolutionary stage in which the young star is embedded in a thick envelope, with a disk inside it.
- Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Ionization: knocking electrons off atoms or molecules, which makes chemistry in the gas proceed differently.
- Fe Kα line: a fluorescent X-ray glow at about 6.4 keV emitted by iron when X-rays strike it; the exact energy reveals how many electrons iron has lost.
- Equivalent width: a measure of how strong a spectral line is relative to the continuum.
- Redshift: a shift of a spectral line to lower energy, here only a few electronvolts, which could indicate motion away from us (the paper suggests jet motion as one possibility).
- XRISM/Resolve: a Japanese-led X-ray satellite with a high-energy-resolution microcalorimeter spectrometer.
- Cloudy: a widely used code that simulates the physics and chemistry of gas under radiation.
- Cosmic rays and stellar energetic particles: high-energy particles that can also ionize gas. · level: research-level

<details><summary>Original abstract</summary>

X-ray activity of protostars and T tauri stars is suggested to induce chemical reactions in the protoplanetary disk and envelope, and thus affects planet formation. While simulation-based studies have advanced in this field, direct observational constraints remain limited. The fluorescent Fe K$\alpha$ emission at 6.4 keV produced when the disk and envelope are irradiated by X-rays from the central protostar provides a direct probe of the X-ray ionization processes in these circumstellar materials. Here, we present the results of the 106 ks high-energy-resolution X-ray spectroscopic observation of the Class I protostar Elias 29 in the $\rho$ Ophiuchi L1688 star-forming region with XRISM/Resolve. The Fe K$\alpha$ emission from Elias 29 can be modeled with an unshifted neutral component and a possible redshifted component ($-6^{+2}_{-2}$ eV), with respective equivalent widths of $32^{+29}_{-23}$ and $26^{+26}_{-19}$ eV (90% confidence intervals). This could reflect fluorescence from multiple low-ionized Fe charge states, including $q=7$--$8$. We calculated the photoionization equilibrium in the protoplanetary disk and envelope with the one-dimensional radiative-transfer code Cloudy. Within the adopted disk/envelope model, X-ray photoionization and galactic cosmic-ray ionization alone cannot account for the presence of these low-ionized Fe ions. This discrepancy may partly arise from the neglect of X-ray scattering in the disk, while additional ionization by stellar energetic particles remains another possibility. Alternatively, jet motion cannot be ruled out as the origin of the redshift.

</details>

## High-energy astrophysics

### [Spin-spin effects on continuous gravitational waves from a triaxial neutron star in a compact binary](https://arxiv.org/abs/2612.06776)
*Fan-Yun He, Wen-Fan Feng, Tan Liu et al.* · `astro-ph.HE` · arXiv:2612.06776v1 · relevance 0.20

- **In one sentence**: The paper extends a spin-orbit-modulated waveform model for continuous gravitational waves from a triaxial neutron star in a compact binary to include spin-spin coupling and gravitational-wave-driven spin-down, and compares the results for black hole-neutron star and double neutron star systems.
- **In plain words**: Some neutron stars in tight pairs with another compact object may emit a steady, ripple-like gravitational-wave signal rather than a single burst. This paper asks whether the way the spinning star's axis wobbles is affected by the spin of its partner, not just by its orbit. The authors report that for a black hole-neutron star pair with a 2-minute orbit, the wobble phase shifts by about 1 radian over 10^7 seconds, which gives a waveform mismatch of 0.28, while a double neutron star pair with a slowly spinning companion shows a mismatch of only about 10^-5.
- **Why it matters**: If spin-spin coupling changes the predicted signal enough, searches that ignore it could miss or mis-model continuous-wave sources in black hole-neutron star systems. The text reports these numbers from a model comparison; it does not show a detection, and how far the result matters for real searches is not established in the text.
- **Background needed**: - Gravitational waves: tiny ripples in spacetime produced by accelerating masses, detected by instruments such as LIGO, Virgo and KAGRA.
- Continuous gravitational waves: long-lasting, nearly constant-frequency signals, expected from spinning, non-perfectly-symmetric neutron stars.
- Neutron star: an extremely dense stellar remnant, roughly city-sized but more massive than the Sun.
- Triaxial: the star is shaped unevenly, like a lopsided rugby ball, so it radiates gravitational waves as it spins.
- Compact binary: two dense objects (neutron stars or black holes) orbiting each other closely.
- Spin-orbit and spin-spin coupling: gravitational effects by which a spinning object's rotation affects its orbit or the rotation of its partner, causing precession (wobble).
- Spin-down: slowing of rotation as energy is lost, here partly through gravitational-wave emission.
- Waveform mismatch: a number between 0 and 1 measuring how different two predicted signals are; larger means more different. · level: research-level

<details><summary>Original abstract</summary>

We investigate how spin-spin interactions modulate continuous gravitational waves emitted by a precessing, triaxial neutron star in a compact binary. We extend the previous spin-orbit-modulated waveform model to include spin-spin coupling and spin-down due to the star's gravitational radiation. By comparing waveform models with and without spin-spin coupling, we find that, for a stellar-mass black hole-neutron star binary with an orbital period of 2 min, the spin-precession phase difference reaches $\sim 1$ rad in $10^7$ s, with a corresponding waveform mismatch of 0.28. Over the same interval, a double neutron star binary with a slowly spinning companion gives a mismatch of order $10^{-5}$. Therefore, spin-spin coupling appreciably modulates the continuous gravitational waves in the black hole-neutron star system, while its effect remains small in the double neutron star system with a slowly spinning companion.

</details>

### [Gravitational waves and pulsar timing can tell a rotating black-hole mimicker from a Kerr black hole](https://arxiv.org/abs/2612.07751)
*Ulf Danielsson, Suvendu Giri* · `gr-qc` · arXiv:2612.07751v1 · relevance 0.18

- **In one sentence**: The paper proposes that a horizonless "black shell" mimicker, whose shape is fixed by thermal equilibrium, could be distinguished from a Kerr black hole by future gravitational-wave detectors and pulsar timing, using the object's spin-induced quadrupole moment.
- **In plain words**: Gravitational waves are ripples in space produced when massive objects merge, and the GW241011 event gave the first useful measurement of how squashed a black hole is. This paper asks whether a different kind of compact object, a "black shell" that has no true event horizon, could look the same. It argues that the shell is about 4% flatter at the poles than a Kerr black hole with the same spin, a difference that future detectors or a pulsar orbiting the centre of our galaxy might be able to detect.
- **Why it matters**: Testing whether black holes are really the objects general relativity predicts is a central goal of gravitational-wave astronomy, and this paper suggests a concrete observational route to doing so. The text does not show how robust the black-shell model is beyond its string-theory motivation, so its relevance depends on that model being viable.
- **Background needed**: - Kerr black hole: the standard model of a spinning black hole, defined by its mass and spin.
- Quadrupole moment: a measure of how non-spherical (squashed or stretched) an object is; for a spinning object it is set by its spin.
- Event horizon: the boundary past which nothing can escape a black hole; a horizonless mimicker lacks one.
- Black shell: a hypothetical object, motivated by string theory, consisting of a thin shell of matter around a bubble of anti-de Sitter space (a negatively curved spacetime).
- Gravitational-wave detectors: LIGO (current), Cosmic Explorer (planned future), and pulsar timing (tracking the precise pulse arrival times of spinning neutron stars).
- Sagittarius A*: the supermassive black hole at the centre of the Milky Way. · level: research-level

<details><summary>Original abstract</summary>

GW241011 gave the first informative measurement of the shape of a black hole, finding its spin-induced quadrupole moment within about ten per cent of Kerr's. For a black hole the horizon fixes this shape through the mass and spin. A horizonless mimicker can have a different shape but is testable only if its physics fixes that shape. This is so for the black shell, motivated by string theory, in which a thin shell of matter surrounds a bubble of anti-de Sitter space and thermal equilibrium fixes the shape with no free parameter. It looks like a Kerr black hole in X-ray observations but is $4\%$ more oblate than Kerr at the spin of GW241011's primary, consistent with the measurement. A single such event in Cosmic Explorer, a few tens at planned LIGO sensitivities or, if one is found, a pulsar orbiting Sagittarius~A* could tell the two apart.

</details>

## Stars and the Sun

### [Runaway and High Velocity Stars from Black Hole-Binary Star Scattering](https://arxiv.org/abs/2612.07045)
*Philip Lu* · `astro-ph.GA` · arXiv:2612.07045v1 · relevance 0.10

- **In one sentence**: Simulations of stellar-mass black holes scattering field binary stars, estimating how often this ejects runaway stars that exceed the Milky Way's local escape velocity.
- **In plain words**: Some stars in the Milky Way are moving fast enough to leave the galaxy's gravitational pull, or come close to it. The usual explanations are a close encounter with the central black hole or a supernova explosion. This paper asks whether the Milky Way's many stellar-mass black holes could also fling stars out, by gravitationally bumping a pair of stars that are orbiting each other.
- **Why it matters**: It adds a possible source to the list of ways fast stars are produced, and it gives predicted features (low-mass stars, and orbits that trace back to neither the galactic center nor a supernova remnant) that could help identify such stars in surveys. The paper finds the channel is much less frequent than the others, so it is a modest contribution rather than a major change.
- **Background needed**: - Runaway star: a star moving faster than the local escape velocity, the speed needed to leave the galaxy's pull there.
- Hypervelocity star: an even faster star, often thought to come from the galactic center's black hole (the Hills mechanism).
- Binary star: two stars orbiting each other; a passing black hole can break the pair apart and send one star off at high speed.
- Stellar-mass black hole: a black hole formed from a collapsed massive star, estimated at about 2×10^8 in the Milky Way.
- Simulation approach: the authors ran 10 million randomized encounters, varying star and orbit properties, in the galactic bulge and disk, and combined them with an earlier study of single-star encounters.
- Result in brief: a production rate of about 6×10^-9 per year, implying a few tens of such stars over the galaxy's history. · level: research-level

<details><summary>Original abstract</summary>

Hypervelocity stars and runaway stars exceeding the escape velocity threshold have been identified in large astrometric and spectroscopic surveys, and are usually attributed to the Hills mechanism and supernovae. The Milky Way's $\sim 2\times 10^8$ stellar mass black holes provide an additional production channel by scattering and ejecting field binary stars. Here, we explore this possibility by performing 10 million simulations of black hole-binary star encounters with stochastically drawn intrinsic and kinematic parameters in both the bulge and disk regions. Combined with our companion simulation of black hole-single star scattering, the rate of possible runaway stars produced by this mechanism in the local escape velocity range is $\sim6\times10^{-9} \textrm{ yr}^{-1}$. Although this production rate is significantly lower than other channels, black hole scattering could have produced a few tens of runaway stars over the history of the Milky Way. Distinguishing features of this mechanism would be sub-solar mass runaway stars just above the local escape velocity, with orbits tracing back to neither the Galactic center nor to a supernova remnant.

</details>

### [Revisiting the nature of two giants with undepleted lithium abundances in the open cluster Trumpler 20](https://arxiv.org/abs/2612.07296)
*R. Smiljanic, S. \"Ozdemir, J. E. Mart\'{\i}nez Fern\'andez et al.* · `astro-ph.SR` · arXiv:2612.07296v1 · relevance 0.08

- **In one sentence**: A differential abundance study of two lithium-rich giants in the open cluster Trumpler 20, comparing their Li, C, N, 12C/13C, chromospheric activity and infrared excess against Li-poor cluster giants to probe their mixing history and the cluster's apparent dual red clump.
- **In plain words**: The paper looks at two old, cool giant stars in the star cluster Trumpler 20 that still have unusually high lithium in their outer layers, while nearly all their siblings have lost most of it. The authors compare these two stars with lithium-poor cluster giants of similar mass and age, measuring carbon, nitrogen, a carbon isotope ratio, signs of magnetic activity, and infrared glow from dust. They find the lithium-rich stars show no clear sign of extra mixing, and they suggest the lithium loss in the others may come from mixing triggered by swallowed planetary material.
- **Why it matters**: Lithium depletion in giant stars is a long-standing test of how stars mix material internally, and a cluster gives many stars of the same age and composition to compare. The possible link to accreted planetary material is tentative, since the text only notes that the Li-depleted stars are the ones with infrared excess; the authors also say the high 12C/13C ratios still need further modelling.
- **Background needed**: - Open cluster: a group of stars born together, sharing age and chemical makeup.
- Red giant branch (RGB): the stage after a Sun-like star leaves the main sequence and swells into a cool, luminous giant.
- Red clump (RC): a dense group of older giants burning helium in their cores; it is used as a standard distance and age marker.
- Lithium (Li) abundance: a fragile element that is destroyed in deep stellar interiors; low surface Li signals internal mixing.
- First dredge-up: the first deep mixing of material to the surface as a star becomes a giant, changing its C/N and 12C/13C ratios.
- Thermohaline mixing and rotation-induced mixing: slow mechanisms that carry material between a star's core and envelope.
- Differential analysis: comparing stars directly against each other, which cancels many systematic errors.
- Chromospheric activity (Ca H&K lines): a magnetic activity indicator in a star's outer atmosphere.
- Infrared excess: extra infrared light in a star's spectrum, which can indicate warm dust.
- dex: a logarithmic scale for abundances. · level: research-level

<details><summary>Original abstract</summary>

[abridged] A previous study of Li in 38 giants of Trumpler 20 found that most are Li-depleted with A(Li) <= 0.77 dex. Two giants stood out with A(Li) ~ 1.20-1.30 dex: one in the luminosity bump and one close to the red clump (RC). Our aim is to clarify the nature of these stars and understand why only 2 of 38 stars with a similar mass, composition, and evolutionary stage show a relatively high photospheric Li abundance. We performed a differential analysis of the giants with high Li against cluster stars of a similar evolutionary stage with depleted Li. We determined the abundances of C and N and the 12C/13C ratio to study their internal mixing history. We searched for signs of magnetic activity in the Ca H&K lines and of infrared excess in their spectral energy distributions. The giants with high Li show no signs of extra mixing. They have higher 12C/13C ratios than the Li-poor giants, but with values exceeding model predictions for the first dredge-up. All four stars show similarly weak to moderate chromospheric activity, suggesting that magnetic fields are likely not connected to the mixing differences. The abundance of Li in Li-depleted giants suggests stronger effects of rotation-induced mixing than their C/N and 12C/13C ratios. Since only Li-depleted stars have a clear infrared excess, their Li depletion may result from thermohaline mixing triggered by the accretion of planetary material. The C/N ratios of the giants near the RC suggest that they have not completed the 1st dredge-up and are still on the 1st ascent of the RGB. We suggest that the apparent dual clump in Tr20 is due to a mixture of 1st-ascent giants and some true RC giants. The high 12C/13C ratios in the stars with high Li require further dedicated modelling to be understood. An extension of our analysis to all giants in the cluster would make it a key benchmark for testing stellar evolution models.

</details>

## Chemical physics

### [Gradient expansion of the kinetic energy functional on the torus](https://arxiv.org/abs/2612.07447)
*Mih\'aly A. Csirik* · `math-ph` · arXiv:2612.07447v1 · relevance 0.18

- **In one sentence**: The paper proves, with an explicit error bound, the fourth-order gradient expansion of the mixed-state kinetic energy of noninteracting fermions for slowly varying periodic perturbations of a constant density on the torus.
- **In plain words**: Electrons in a solid can be described by their overall density, and a key quantity is how much kinetic energy they carry for a given density pattern. This paper looks at the case where the density is nearly uniform and only gently wavy, repeating periodically, and checks a known series of correction terms for that energy. The authors prove that the series is accurate, and they attach a bound on how large the error can be.
- **Why it matters**: Kinetic energy functionals are central to orbital-free density functional theory, a way of computing material properties from density alone, so a rigorous error bound for the standard approximation is useful to that community. The text does not say how the result will be used in practice, so its practical reach is uncertain.
- **Background needed**: - Density functional theory: computing a system's energy from its electron density rather than from full wavefunctions.
- Kinetic energy functional: the formula giving the motion energy of electrons as a function of density.
- Noninteracting fermions: particles (like electrons) that obey the Pauli exclusion principle but do not interact with each other.
- Gradient expansion: approximating a quantity as a sum of terms involving the density and its successive spatial derivatives (gradients), ordered by importance.
- Thomas-Fermi term, von Weizsäcker term, Hodges gradient term: specific named correction terms in that expansion.
- Torus: a periodic domain, like a box whose opposite faces are joined, used to avoid boundary effects.
- Sobolev class: a smoothness condition on functions that measures how well-behaved their derivatives are. · level: research-level

<details><summary>Original abstract</summary>

The gradient expansion of the mixed-state kinetic energy of noninteracting fermions is well known in density functional theory. Through fourth order it consists of the Thomas-Fermi term, one ninth of the von Weizs\"acker term and the gradient term of Hodges. We prove this expansion rigorously, with an error bound, for slowly varying periodic perturbations of a constant density, where the perturbation is of Sobolev class.

</details>

### [Conducting electrodes in neural classical density functional theory](https://arxiv.org/abs/2612.06648)
*Dominic P. W. Thomas, Anna T. Bui, Connie J. Fairchild et al.* · `physics.chem-ph` · arXiv:2612.06648v1 · relevance 0.16

- **In one sentence**: The paper models conducting electrodes explicitly in classical density functional theory by representing them as one-component plasmas, uses local molecular field theory to handle long-range electrostatics, and trains a neural functional for the strong-coupling regime of the inhomogeneous plasma.
- **In plain words**: Scientists who study the layer where a metal electrode meets a liquid often ignore the electrode's microscopic structure and treat it only as a background. This paper instead represents the electrode explicitly as a charged plasma inside a computer model of the interface. Applied to a simple parallel-plate capacitor, the model reproduces the textbook behavior of an ideal conductor, and it also predicts a voltage difference between two electrodes with different charge-carrier densities.
- **Why it matters**: Electrode microstructure is known to affect interfacial structure and capacitance, so an explicit electrode description could make these models more realistic. The authors say the framework is meant as a platform for studying electric double layers and blue-energy cycles (power harvested from salinity differences), but the text does not show results for those applications.
- **Background needed**: - Classical density functional theory (cDFT): a method that predicts how particles arrange near a surface by minimizing a free-energy functional, rather than simulating every particle.
- Electric double layer: the layer of charge that forms where an electrode meets an electrolyte.
- One-component plasma (OCP): a simplified model of charged particles moving in a uniform background of opposite charge, used here as a stand-in for a conductor.
- Local molecular field theory (LMFT): a way to split long-range electrostatic forces into a simpler reference part and a short-range correction.
- Neural functional: a machine-learning model trained to approximate the free-energy functional.
- Capacitance, Galvani potential, potential of zero charge: standard electrochemical quantities describing stored charge and voltage at an interface.
- Strong-coupling regime: where electrostatic interactions dominate over thermal motion. · level: research-level

<details><summary>Original abstract</summary>

Classical density functional theory (cDFT) studies of electrochemical interfaces typically treat electrodes only implicitly, yet the microscopic nature of the electrode is known to affect interfacial structure and capacitance. Here, we model conducting electrodes explicitly within cDFT, representing them by the one-component plasma (OCP). Using local molecular field theory (LMFT) to handle long-ranged electrostatics, we train a neural functional for the inhomogeneous OCP in the strong-coupling regime. Applied to a parallel-plate capacitor, the approach recovers ideal-conductor behavior: the field across the gap and the differential capacitance agree with classical electrostatics, and the reversible work of charging, obtained directly from the grand potential, is consistent with the electrode charge. For electrodes with different bulk charge carrier densities, a Galvani potential difference arises spontaneously from both interfacial dipoles and charge transfer, and we determine the potential of zero charge. LMFT also provides a well-defined separation of the electrochemical potential into "chemical" and "electrostatic" contributions, and we show that constraints on the functional permit modeling of both closed- and open-circuit conditions. The framework we present lays a platform for studying how electrode properties affect electric double layers and blue-energy cycles.

</details>

## Materials science

### [InvDesTool: A Toolkit for Inverse Design of Inorganic Crystals](https://arxiv.org/abs/2612.07421)
*Xin-De Wang, Ze-Feng Gao, Zhong-Yi Lu* · `cond-mat.mtrl-sci` · arXiv:2612.07421v1 · relevance 0.14

- **In one sentence**: InvDesTool is an open-source Python toolkit that runs composition-based crystal structure prediction and de novo generation across several pretrained crystal generators, tracking inputs, budgets, and settings for each run.
- **In plain words**: Scientists who design new inorganic crystals, such as ceramics or minerals, now have several AI models that propose atomic arrangements, but each model expects different inputs and outputs different file formats. This paper presents a software toolkit that checks the user's chosen compositions, divides a budget of candidate structures among the models, runs them, and keeps a record linking each result back to its original request. The authors demonstrate it on titanium dioxide (Ti2O4), where all three generators recovered the rutile form and one also recovered anatole, and on silicon dioxide, where a pressure setting produced smaller volume per atom at 50 GPa than at 0 GPa.
- **Why it matters**: Comparing AI crystal generators is hard when each uses its own setup, so a shared workflow with traceable records could make fair side-by-side tests easier. The text reports demonstrations rather than a broad benchmark, so its practical value for discovering new materials is not yet shown.
- **Background needed**: - Inorganic crystal: a solid whose atoms repeat in a regular 3D pattern, such as oxides.
- Composition: which elements are present and in what ratio (e.g., Ti2O4).
- Crystal structure prediction: finding likely atomic arrangements for a given composition.
- Generative model: an AI model trained on known crystals to propose new ones.
- Rutile and anatase: two common crystal forms of titanium dioxide.
- Cell volume per atom: a rough measure of how tightly packed the atoms are; pressure typically shrinks it.
- GPa (gigapascal): a unit of pressure; 50 GPa is very high, roughly 500,000 times atmospheric pressure.
- Backend environment: the separate software setup each underlying model needs to run. · level: intermediate

<details><summary>Original abstract</summary>

Pretrained crystal generators provide several routes to inorganic structure design, but differences in their inputs, dependencies, and output formats complicate studies that use more than one model. We present InvDesTool, an open-source Python toolkit for composition-based crystal structure prediction and de novo generation. It validates user-defined cases, allocates a candidate budget, and dispatches sampling to the configured backend environment. The toolkit links exported structures and unsuccessful attempts to the original inputs and effective sampling settings. In a Ti$_2$O$_4$ study, all three generators recover rutile and DiffCSP also recovers anatase. In de novo generation, DiffCSP and CrystalFlow each export 32 structures from a shared dataset with three specified cell sizes. A pressure-conditioned SiO$_2$ example yields smaller cell volumes per atom at a target pressure of 50~GPa than at 0~GPa.

</details>

### [Structural Control of Altermagnetic Wave Symmetry in Two-Dimensional Perovskites](https://arxiv.org/abs/2612.07963)
*Ke Ji, Yu Xie, Xiaofan Shen et al.* · `cond-mat.mtrl-sci` · arXiv:2612.07963v1 · relevance 0.12

- **In one sentence**: Ab initio study proposing that octahedral rotation and rotation-tilt coupling in monolayer perovskites set the symmetry (g-wave or d-wave) of altermagnetic spin splitting, with biaxial strain switching Ca2MnO4 between states.
- **In plain words**: This paper looks at a special kind of magnet, called an altermagnet, whose electron spins are arranged so that the net magnetism cancels out while the electrons still behave differently depending on their direction of motion. The authors study thin single-layer crystals with a perovskite structure (a common oxide arrangement) and find that how the crystal's building blocks are twisted or tilted sets which pattern of spin behavior appears. They also report that stretching the layer in two directions can flip Ca2MnO4 between two of these patterns.
- **Why it matters**: Altermagnets are a recent topic in magnetism because they may offer spin effects without a net magnetic field, which could matter for spin-based electronics. The text suggests lattice distortion could be used as a design knob, but it is based on calculations, not measurements, so practical use remains unproven.
- **Background needed**: - Magnetism: in ordinary antiferromagnets, opposite magnetic moments cancel; electron spin is the intrinsic angular momentum that makes a magnetic moment.
- Spin splitting: electron energy levels separate depending on spin direction and motion direction (momentum).
- Symmetry: the pattern of a crystal's geometry; here it classifies spin patterns as g-wave or d-wave, which are labels for how the splitting varies with direction.
- Perovskite: a crystal family of oxides or fluorides with corner-linked octahedra (six-atom cages around a metal atom).
- Octahedral rotation and tilt: twisting and tilting of these cages, which distorts the lattice.
- Biaxial strain: stretching or squeezing a thin film equally in two in-plane directions.
- Ab initio calculation: computing material properties from quantum mechanics without fitted experimental inputs. · level: research-level

<details><summary>Original abstract</summary>

Altermagnetism combines compensated magnetization with momentum-dependent spin splitting. We here establish a symmetry rule for monolayer perovskites - octahedral rotation supports g-wave altermagnetism, while coupling rotation to a tilt can produce d-wave order. \textit{Ab initio} calculations validate this rule in candidate oxide and fluoride compounds and predict strain-driven phase transitions. We show that biaxial strain switches Ca$_2$MnO$_4$ between g- and d-wave states, while larger tensile strain favors stripe antiferromagnetic and ferromagnetic order. For the multilayer stacking and magnetic configurations studied, we derive the conditions under which altermagnetic splitting persists. Together, these results establish lattice-distortion symmetry as a design principle for controlling altermagnetic spin splitting in two-dimensional materials.

</details>

## Soft matter and polymers

### [Observation of a Space-Glass Time Crystal](https://arxiv.org/abs/2612.07639)
*Guoqing Liu, Jimin Bai, Matteo Baggioli et al.* · `cond-mat.soft` · arXiv:2612.07639v1 · relevance 0.09

- **In one sentence**: The paper reports a "space-glass time crystal" in a vibrated quasi-2D active granular system, a state rigid in space and time but with exact translational order only in time, and shows it connects to a spacetime crystal as granular bidispersity is tuned.
- **In plain words**: Physicists studied a flat layer of grains that are driven by energy input so they keep moving. They report a new kind of organized state in which the pattern repeats regularly in time, and the arrangement is rigid like a solid but has no exact repeating order in space, like a glass. By gradually changing the mix of grain sizes, they show this state is linked to a fully ordered spacetime crystal.
- **Why it matters**: It tests whether rigidity in space and time has to come with perfect spatial order, a question about how order is classified in nonequilibrium matter. The text does not state applications, so any link to wider materials or technology is unclear.
- **Background needed**: - A time crystal is a state that repeats periodically in time without being driven by a periodic input at its own rhythm, in the way a crystal repeats in space.
- A spacetime crystal breaks translational symmetry (the rule that a pattern looks the same when shifted) in both space and time.
- A glass is rigid and solid-like but lacks long-range, exact repeating order.
- "Active granular system" means a collection of grains kept in motion by an external energy input, here in a quasi-two-dimensional (nearly flat) layer.
- "Bidispersity" means the packing contains two different grain sizes; tuning the size mix is the control parameter.
- Non-equilibrium means the system is continuously driven and does not settle into thermal equilibrium. · level: research-level

<details><summary>Original abstract</summary>

Spacetime crystals are exotic states of matter characterized by the simultaneous spontaneous breaking of spatial and temporal translations, and they have recently been realized experimentally in mesoscopic and macroscopic classical many-body systems. Whether rigidity in space and time must be tied to exact spatiotemporal order remains an open question. Here, we report the experimental observation of a space-glass time crystal: a state of matter that is rigid in both space and time, but has exact translational order only in time. We realize it in a macroscopic quasi-two-dimensional active granular system and show that it is connected to a spacetime crystalline phase by continuously tuning the bidispersity of the granular packing. Our results demonstrate that rigidity and long-range order can be decoupled in spacetime, broadening the classification of nonequilibrium spatiotemporal phases of matter in artificial classical many-body systems.

</details>

### [Mapping Cellulose in the Plant Cell Wall by Self-Supervised Denoising of Low-Dose 4D-STEM Data](https://arxiv.org/abs/2612.07499)
*Daniel Khaykelson, Mathias Nero, Tom Willhammar* · `cond-mat.mtrl-sci` · arXiv:2612.07499v1 · relevance 0.05

- **In one sentence**: The paper applies a self-supervised denoising network with hidden patches to low-dose 4D-STEM scans of a beam-sensitive plant cell wall, checked against multislice simulations, to map cellulose microfibril orientation from single diffraction patterns.
- **In plain words**: Electron microscopes can show how the tiny crystal fibers inside a material are arranged, but strong electron beams damage delicate samples like plant tissue. So each spot can only be measured once, and the data is very noisy. The authors used a computer method that cleans up such noisy images without needing a second exposure or repeated measurements, and used it on a plant cell wall to find where two layers of differently aligned cellulose fibers meet and overlap.
- **Why it matters**: Many natural and engineered composites are damaged by the beam, so being able to read their fiber structure from one measurement could extend this kind of imaging to more materials. The text does not go beyond the plant cell wall example, so wider applicability is a hope stated by the authors rather than something shown here.
- **Background needed**: - 4D-STEM: a scanning electron microscope records a full diffraction pattern (a pattern of spots showing crystal orientation and spacing) at every scanned point.
- Low dose: using very few electrons to avoid damaging the sample, which makes each pattern noisy.
- Denoising: removing random noise from data; self-supervised means the network learns from the noisy data itself, without clean reference images.
- Hidden patches: parts of the data are masked so the network must predict them from the rest, a training trick that avoids needing clean targets.
- Cellulose microfibrils: thin crystalline fibers that give plant cell walls their strength; their orientation determines the wall's structure.
- Multislice simulation: a computer model of how electrons scatter through a stack of material layers, used here to check interpretation. · level: research-level

<details><summary>Original abstract</summary>

Composite materials play a crucial role in everyday life, from advanced carbon-fiber materials to naturally grown wood. Many of them are built from crystalline fibers embedded in a continuous matrix, and their properties depend on how the fibers are organized at the nanoscale. Four-dimensional scanning transmission electron microscopy (4D-STEM) is well suited to study this organization, but many such materials are highly beam sensitive, and the dose they tolerate allows at best a single measurement, with signals close to the noise level. To address this problem, we adopted a self-supervised denoising network with hidden patches, which avoids several requirements of other methods: a second exposure, similar neighboring scan positions, or uncorrelated detector counts. We apply it to a scan series of a plant cell wall, combined with multislice simulations, and show that the boundary between two layers of differently oriented cellulose microfibrils, and the region where they overlap, can be resolved from single diffraction patterns. More broadly, the approach opens the door to studying materials that tolerate only extremely low doses at the level of single diffraction patterns.

</details>

## AI for chemistry and materials

### [Electron Density as an Inductive Bias for Molecular Representation Learning](https://arxiv.org/abs/2612.07781)
*Ellis Baker, Shriya Peruri, Timothy Somerset et al.* · `physics.chem-ph` · arXiv:2612.07781v1 · relevance 0.29

- **In one sentence**: ANNEE, a Vision Transformer trained to reconstruct DFT-computed molecular electron densities and predict properties from the embeddings, with a distilled graph-based variant (GRANNEE) that avoids the costly quantum calculation at inference.
- **In plain words**: This paper asks whether describing a molecule by its electron cloud (how electrons are spread through space, computed with quantum chemistry) helps a machine learning model predict molecular properties. The authors train a neural network on QM9 molecules to rebuild these electron density maps and use its internal summaries to predict properties. They report that the approach transfers to a larger, more varied set of molecules and predicts water solubility better than a common fingerprint method, though it does not yet beat standard methods on drug-related properties.
- **Why it matters**: It tests whether a physically grounded input can act as a useful prior when labelled data are scarce, as in drug discovery. The results are mixed: gains are shown for quantum properties and solubility, but the authors say the embeddings do not yet give a systematic advantage on ADMET properties, so the practical value is still unclear.
- **Background needed**: - Molecular representation: how a molecule is turned into numbers for a model (e.g., fingerprints, graphs, 3D maps).
- Inductive bias: built-in assumptions that help a model learn from limited examples.
- Electron density: the probability distribution of electrons around atoms, computed with density functional theory (DFT), a standard quantum chemistry method.
- QM9: a public dataset of small molecules with quantum-calculated properties.
- Vision Transformer: a neural network architecture originally made for images, applied here to 3D density grids.
- Distillation: training a cheaper model to imitate a more expensive one.
- ADMET: absorption, distribution, metabolism, excretion and toxicity, key drug properties.
- MAE (mean absolute error): average size of prediction error; lower is better. · level: research-level
- Matched keywords: molecular, drug discovery

<details><summary>Original abstract</summary>

The choice of molecular representation introduces an inductive bias that can influence the ability of machine learning methods to predict molecular properties. Since the ground-state electron density is determined by the nuclei for a given electronic state, its explicit representation does not in principle provide additional information. However, representing this information in terms of the electron density may facilitate learning, particularly in the low-data regimes characteristic of drug discovery. Here we introduce ANNEE (Autoencoding Neural Network for Embedding Electron density), a Vision Transformer trained jointly to reconstruct electron densities calculated by density functional theory and to predict molecular properties from the resulting embeddings. These embeddings exhibit approximate rotational invariance and enable accurate prediction of quantum mechanical properties. Despite being trained exclusively on QM9 molecules, ANNEE transfers to a substantially larger and more diverse chemical space, predicting aqueous solubility on AqSolDB with a mean absolute error of 0.99, outperforming Morgan fingerprints (1.33) and approaching Uni-Mol2 (0.88). To remove the cost of electronic structure calculations at inference, we introduce GRANNEE (Graph-ANNEE), a graph neural network distilled to reproduce ANNEE embeddings directly from molecular graphs. Although distillation improves the prediction of selected quantum mechanical properties from molecular graphs, the resulting embeddings do not yet offer a systematic advantage over Morgan fingerprints or conventional graph representations in the prediction of ADMET properties. Our results indicate that electron density can provide a useful inductive bias for the prediction of quantum mechanical properties, and motivate further investigations into its use for the prediction of molecular properties relevant to drug discovery.

</details>

### [RNAcoder: Tokenizing RNA Structure with Local All-Atom Autoencoders](https://arxiv.org/abs/2612.07777)
*Wissam Karroucha, Vincent Mallet* · `q-bio.BM` · arXiv:2612.07777v1 · relevance 0.26

- **In one sentence**: RNAcoder is an all-atom RNA structure tokenizer that uses strictly local autoencoders to encode single nucleotides, dinucleotides and base pairs, with tokens that align with Leontis-Westhof base-pair families and that improve several downstream prediction tasks.
- **In plain words**: RNA molecules have 3D shapes that matter for their function, but describing those shapes in a compact form that computer models can use is hard. This paper proposes a way to turn small pieces of RNA structure, including single building blocks, pairs of neighbouring ones, and base pairs, into short coded "tokens," while keeping full atomic detail and accounting for chemical modifications. The authors report that these tokens help predict where small molecules bind, how RNA meets proteins, and what class a ligand belongs to.
- **Why it matters**: Protein structure tokens have been useful for search, design and prediction, and this work tries to bring the same idea to RNA, where training data is scarce. The reported link between learned tokens and known base-pair families suggests the tokens capture meaningful chemistry, though the text itself does not show how broadly the approach will generalise beyond the tasks tested.
- **Background needed**: - RNA is a chain of nucleotide building blocks that often folds into 3D shapes; base pairs (two bases bonding together) largely determine these shapes.
- Tokenization: converting complex data into a small set of discrete codes, as language models do with words.
- Autoencoder: a neural network that compresses an input into a short code and reconstructs it; "strictly local" means each code depends only on a small neighbourhood of the structure.
- All-atom vs coarse-grained: all-atom keeps every atom; coarse-grained represents groups of atoms as single points to save computation.
- Leontis-Westhof classification: a standard scheme for naming how RNA base pairs are geometrically arranged.
- Chemical modifications: altered chemical groups on RNA bases, common in biological RNA.
- Downstream tasks: here, binding-site prediction, RNA-protein interface prediction, ligand class prediction and mRNA stability prediction. · level: research-level
- Matched keywords: molecule, protein

<details><summary>Original abstract</summary>

Tokenizing protein structures, by reconciling atomic resolution and the efficiency of coarse-grained modeling, has led to notable successes in homology search, protein design and property prediction. Extending tokenization to RNA holds great potential to capture its structural richness despite data scarcity. Yet, existing approaches overlook two key features of RNA: the centrality of base pairs and dinucleotides as building blocks, and the prevalence of chemical modifications. We introduce RNAcoder, a modification-aware, all-atom RNA structure tokenizer. Unlike previous approaches, RNAcoder tokenizes dinucleotides and base pairs alongside single nucleotides, each through a strictly local autoencoder. Its learned tokens align with known Leontis-Westhof base-pair families{, which are never used as supervision, and compose chemical modifications additively, although trained only on flat residue labels}. Integrated into coarse-grained graphs to represent whole RNA structures, RNAcoder tokens improve performance on small-molecule binding site prediction, RNA-protein interface prediction, and ligand chemical class prediction. This tokenized representation can transfer to predicted structures, which we illustrate with an experiment on mRNA stability prediction.

</details>

## Biochemistry

Nothing notable this time.

## Pharmacology and drug discovery

### [MolModa 2026: Client-side structure-based drug design in a web browser, from compound discovery to pose analysis](https://www.biorxiv.org/content/10.64898/2026.12.03.771145v1)
*Duaka, N. N.; Durrant, J. D.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.03.771145 v1 · relevance 0.06

- **In one sentence**: MolModa 2026 extends a browser-based, client-side molecular docking tool into a broader early-stage drug-discovery workflow covering compound library building, triage, receptor comparison, and pose analysis, demonstrated on the SARS-CoV-2 main protease.
- **In plain words**: Designing new drugs on a computer often means testing how candidate molecules fit into a target protein, but the best tools either need to be installed, cost money, or require uploading private data to a remote server. This paper describes MolModa 2026, a free website where all the calculations run on the user's own computer, so the data never leaves it. The authors add tools for building and sorting lists of candidate molecules, comparing protein structures, and interpreting how molecules sit in the protein, and show an example aimed at a SARS-CoV-2 enzyme.
- **Why it matters**: Keeping proprietary molecular data on the user's own machine while still offering a full workflow in a browser could make this kind of drug-design work easier to access for smaller labs and teams. The text does not report how well the predictions perform or how it compares with other tools, so its practical value for real drug discovery is not yet clear from this description alone.
- **Background needed**: - Molecular docking: a computer simulation that predicts how a small molecule (a possible drug) fits into a target protein, and how strongly it might bind.
- Structure-based drug design: choosing or improving drug candidates using the three-dimensional shape of their protein target.
- Client-side application: software that runs on the user's own device (here, inside a web browser) rather than on a remote server.
- Cheminformatics: computer methods for storing, searching, and analyzing chemical structures; similarity and substructure searches find molecules that resemble or contain a given chemical pattern.
- Physicochemical descriptors: measurable properties such as size, weight, and solubility-related traits used to judge whether a compound is drug-like.
- Bioassay: a laboratory experiment that measures a compound's biological activity.
- SARS-CoV-2 main protease: an enzyme essential to the COVID-19 virus and a common drug target. · level: intermediate

<details><summary>Original abstract</summary>

Molecular docking is a central technique in structure-based computer-aided drug design, but its software often forces a tradeoff between data privacy and usability. Locally installed programs keep data private but are often proprietary, costly, or limited to the command line. Server-based tools remove the installation burden but require users to upload proprietary data, wait in queues, and rely on the host to keep the service running. MolModa, our previously published client-side application, avoids this tradeoff by running its calculations in the web browser, on the user's own hardware, so structures and results never leave the local machine. Here we present MolModa 2026, which extends this approach beyond docking to a more complete early-stage drug-discovery workflow. New cheminformatics tools let users assemble compound libraries via similarity, substructure, and superstructure searches, then annotate and triage the results by physicochemical descriptors and recorded bioassay activity. Further additions support protein-receptor comparison, improved visualization, and pose interpretation. A case study targeting the SARS-CoV-2 main protease illustrates the workflow. The same approach could serve other molecular-modelling tasks, demonstrating that substantive scientific computation can be performed locally in a web browser. MolModa 2026 is freely available, without login or installation, at https://molmoda.org.

</details>

## Computational and systems biology

### [scAI Scientist: A Verification-Gated AI Scientist for Autonomous Rare Cell State Discovery in Single-Cell Biology](https://www.biorxiv.org/content/10.64898/2026.12.03.770868v1)
*Ravideshik, V. L.; Kellis, M.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.03.770868 v1 · relevance 0.06

- **In one sentence**: A preprint describing scAI Scientist, an LLM-driven agent that autonomously pulls single-cell RNA-seq datasets, flags rare disease-enriched cell clusters, and iterates on hypotheses gated by a multi-part verification score, with a comparison across three LLM backends.
- **In plain words**: Researchers built an AI system that starts from a plain-language question about a disease, downloads matching single-cell gene activity data, and looks for small groups of cells that are unusually common in diseased samples. It then proposes and refines explanations for those cells, keeping only the ideas that pass a scoring check. The authors report 51 candidate findings from 83 rare cell clusters across 20 disease settings.
- **Why it matters**: It tries to make AI-driven research grounded in measured data rather than only in published papers, which is the main claimed difference from text-based systems like Kosmos. Whether the candidate findings hold up is not shown by the text; they are computational hypotheses that would need lab validation.
- **Background needed**: - Single-cell RNA-seq: a method that measures which genes are active in each individual cell, used to find cell types and states.
- Cell cluster: a group of cells with similar gene activity; "rare" means it makes up a small fraction of the cells.
- Transcription factor (TF): a protein that switches other genes on or off; FOXJ1 and RFX3 are examples discussed here.
- Hedgehog signaling and cilia: a cell-to-cell communication pathway and hair-like cell structures involved in development and disease.
- LLM backend: the underlying large language model (here gpt-oss-20b, gpt-4o, claude-opus-4.7) that generates the hypotheses.
- Convergence: the point where the iterative refinement loop stops changing its answer.
- Falsifiable: a claim that could in principle be shown wrong by an experiment. · level: research-level

<details><summary>Original abstract</summary>

Existing AI scientist systems reason from scientific literature to generate hypotheses, but lack the ability to ground their findings in primary biological data. We present scAI Scientist, the first data-native AI scientist for single-cell RNA-seq biology. Given a plain English research question, scAI Scientist autonomously retrieves disease-relevant single-cell data, identifies rare disease-enriched cell clusters through statistically rigorous detection, and enters an iterative hypothesis-oracle-verification loop that refines biological hypotheses until convergence. The core contribution is a verification-gated loop: hypotheses cannot advance without passing a multi-component verification score that combines literature novelty, cluster rarity, hypothesis specificity, and falsifiability. Tested across 20 disease contexts spanning oncology, autoimmune, neurodegenerative, fibrotic, and metabolic disease, the system analyzed 83 rare clusters and converged on 51 distinct findings (61.4%). The highest-scoring result overall (score 0.921) identifies a rare FOXJ1-driven motile-cilia-enriched NSCLC subpopulation with validated TF drivers FOXJ1 and RFX3 (both [&le;]5 papers in EGFR-TKI resistance context), which co-activate a Hedgehog-cilia signaling axis; the ciliary structural protein CFAP276 supports this axis mechanistically but is not itself a transcription factor. The axis converges on anti-apoptotic effectors. To test whether hypothesis reliability depends on the underlying LLM rather than the verification-gated architecture itself, we further compared three model backends (gpt-oss-20b, gpt-4o, and claude-opus-4.7) on identical inputs across the original six disease questions: TF-driver validity, checked against a curated human transcription factor reference set, ranged from 0% (gpt-4o) to 52.9% (claude-opus-4.7), with convergence rate showing no consistent relationship to either model scale or TF-driver accuracy. Unlike text-native systems such as Kosmos, which synthesize hypotheses from existing literature, scAI Scientist discovers hypotheses from transcriptomic patterns that have never appeared in any paper, grounding each claim in real gene expression evidence with an attached falsifiable experiment design.

</details>

### [ProtFunc: A Shared Sequence-Structure Backbone for Joint and Task-Specialized Protein Function Prediction](https://www.biorxiv.org/content/10.64898/2026.12.02.770713v1)
*Voss, T.; Stickel, T.; Eisenhardt, D. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.02.770713 v1 · relevance 0.06

- **In one sentence**: ProtFunc is a single sequence-structure model that jointly predicts active-site residues, binding-site residues, ligand classes, and third-level EC classes from a shared protein representation, and feeds its own predicted sites into the downstream classifiers so no annotated sites are needed at inference.
- **In plain words**: Proteins do their jobs at several levels: specific amino acids carry out chemical reactions, pockets on the surface grab particular molecules, and the whole protein has an overall role. Most prediction tools handle only one of these levels, so answering a single question often means chaining several separate programs. This paper proposes one model that handles all four outputs together and reports that, when a ligand prediction must first find the pocket itself, it does better than a chain of specialist models.
- **Why it matters**: The most notable point is the end-to-end ligand evaluation, where the pocket has to be located before the ligand is identified, which is closer to real use than testing on known pockets. Its relevance beyond this benchmark is unclear from the text alone, since the comparisons are against a specific set of published tools under one data split.
- **Background needed**: - Protein function: what a protein does, such as speeding up a reaction or binding a molecule.
- Active site: the small set of amino acids where a chemical reaction happens.
- Binding site (pocket): a surface region where a ligand (a small molecule or partner) attaches.
- Enzyme Commission (EC) number: a hierarchical numbering system for enzyme reactions; EC3 is the third level of that hierarchy.
- F1 score: a 0-to-1 measure combining precision and recall; higher is better.
- Micro-F1: an F1 computed by pooling all predictions across classes.
- Sequence-structure model: a model that uses both the amino-acid sequence and the 3D shape of the protein.
- Cascade: running several models in sequence, where each stage's output feeds the next. · level: research-level

<details><summary>Original abstract</summary>

Protein function arises at several scales: catalytic residues drive enzymatic reactions, binding pockets determine which ligands a protein recognizes, and together they define its overall activity. Computational methods, however, largely treat these levels as separate problems, with dedicated tools for active- and binding-site detection, ligand identification, and Enzyme Commission (EC) classification. Answering a single functional question therefore requires chaining several models, each trained and evaluated in isolation. This is most limiting for ligand prediction, where classifiers are usually evaluated on known pockets, even though, in practice, the pocket must first be found. We introduce ProtFunc, a unified sequence-structure model that predicts active-site residues, binding-site residues, ligand classes, and third-level EC (EC3) classes from a shared protein representation. Predicted active- and binding-site states feed directly into the enzyme and ligand classifiers, so no annotated sites are needed at inference. Compared with specialists retrained on the same data split, ProtFunc reaches F1 scores of 0.870 for active sites (approximately 0.1% higher than MERA), 0.730 for binding sites (1.3% higher than CLAPE-SMB and 1.2% lower than MPBind), and 0.831 for EC3 (1.4% higher than CLEAN). Site specialists achieve higher average precision. In end-to-end ligand prediction across 29 classes, where pockets must first be located, ProtFunc reaches a micro-F1 of 0.739 versus 0.602 for the MPBind-ErePOC cascade, an approximately 23% relative improvement under the same pocket-matching and error-counting rules. These results show that ProtFunc can provide all four functional outputs in a single model while improving end-to-end ligand prediction over the evaluated cascade of specialized models. By connecting site localization directly with functional classification, ProtFunc integrates prediction across residue, pocket, and protein scales without requiring annotated sites at inference.

</details>

## Neuroscience

### [Shared behavioral effects conceal distinct neural signatures of MDMA and methylone](https://www.biorxiv.org/content/10.64898/2026.12.05.771433v1)
*Rosado, A. F.; George, A.; Aboharb, F. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.05.771433 v1 · relevance 0.09

- **In one sentence**: In mice, MDMA and its analog methylone produced similar enhancement of fear extinction recall and similar suppression of the serotonin-2A head-twitch response, yet differed in brain-wide activation patterns, notably in hippocampal CA1 and somatostatin neuron activity.
- **In plain words**: Researchers wanted to know whether two closely related drugs, MDMA and methylone, that are being studied for PTSD treatment work the same way in the brain. In mice, both drugs helped the animals' learned fear fade similarly, but their effects on brain activity differed, especially in a memory-related area of the hippocampus called CA1. The study suggests the drugs look alike on behavior while acting differently inside the brain.
- **Why it matters**: Understanding how these related drugs differ could guide the design of next-generation PTSD treatments with fewer side effects or different profiles. The text does not show whether these brain differences translate to people or to clinical benefit, so the link to therapy remains a hypothesis.
- **Background needed**: - MDMA (ecstasy) and methylone are "entactogens," drugs that increase social openness and affect serotonin signaling.
- Fear extinction: a learning process in which an animal stops reacting to a cue that once predicted harm; it is a model for exposure-based therapy.
- Head-twitch response: a rapid head movement in mice used as a marker of serotonin-2A receptor activation, often linked to hallucinogen-like effects.
- Immediate-early genes: genes switched on when neurons are active, used as a map of recent brain activity.
- Somatostatin (SST) neurons: a class of inhibitory brain cells that calm down circuits.
- Machine learning with "explainable AI" identifies which brain regions most strongly drive the group differences.
- The study is in mice with small group sizes (n = 24 to 48) and reports correlations and patterns, not causal treatment effects. · level: research-level

<details><summary>Original abstract</summary>

BACKGROUND: MDMA and methylone are structural analogs in the entactogen class of drugs. Although both compounds show efficacy in the treatment of posttraumatic stress disorder and in facilitating fear extinction, their pharmacological differences, and the necessity of co-administration with therapy are unknown. METHODS: We compared MDMA and methylone in serotonin-2A behavioral effects (head-twitch responses; n = 24) and fear extinction (n = 32) in male and female mice. In a separate cohort (n=48) we administered drug with or without extinction training followed by whole brain mapping of immediate-early gene and somatostatin neuron expression mapping across 315 brain regions. A machine learning platform and multivariate statistical model are used to define multiscale activation patterns that are shared by and distinguish the compounds. RESULTS: Entactogens enhanced fear extinction recall similarly, while suppressing serotonin-2A related head-twitch behavior. Brain regional activation patterns strongly distinguished MDMA, methylone, and vehicle; extinction affected the drug effect for MDMA but not methylone. While thalamic activation characterized the effect of both compounds, significant differences were observed in hippocampal, septal, and thalamic regions. Machine learning (explainable AI) approaches identified hippocampal CA1, a core region in contextual memory, as a significant discrepancy between MDMA (increased) and methylone (decreased). Somatostatin interneuron activation across cortex was suppressed by both drugs, but hippocampal somatostatin neuron suppression was stronger with MDMA then methylone. CONCLUSIONS: Structurally related entactogens MDMA and methylone share effects on learned fear suppression but have distinct brain activity patterns and effects on SST neuron populations. Machine-learning enhanced brain-wide cellular mapping revealed a hippocampal CA1 locus of distinction between these two drugs, which may inform the development of next-generation therapeutics for posttraumatic stress disorder.

</details>

### [Integration of unexpected emotional cues in face-body compounds during implicit processing: a predictive coding perspective](https://www.biorxiv.org/content/10.64898/2026.12.02.770526v1)
*Liu, J.; Chen, Y.; Ma, X. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.02.770526 v1 · relevance 0.07

- **In one sentence**: EEG and representational similarity analysis in 32 passive viewers show that face-body emotional congruence and body expression are represented early (from about 70 ms) and that vMMN prediction-error responses (170–360 ms) are modulated by how stable the environment's emotional statistics are.
- **In plain words**: This study asks how the brain combines the emotion shown on a person's face with the emotion shown by their body, even when people are not paying attention to it. Thirty-two people watched face-and-body pictures while their brain activity was recorded with EEG (electrodes on the scalp), in blocks where the emotions were either predictable or mixed up at random. The authors report that the brain picks up whether a face and body match within the first 100 milliseconds or so, and that its reactions to unexpected emotions depend on how predictable the surroundings were.</plain>
<parameter name="why">It offers a time-resolved look at how expectations shape the processing of social emotional signals, which bears on predictive coding theories of perception. The text is an abstract only, so details of the methods and the strength of the evidence cannot be judged from it.</why>
<parameter name="background">- EEG: records electrical activity from the scalp, with millisecond timing but coarse spatial detail.
- Representational similarity analysis (RSA): compares patterns of brain activity across conditions to see what information is encoded, rather than just comparing average signal levels.
- Predictive coding: the idea that the brain constantly predicts incoming input and responds most strongly to surprises (prediction errors).
- Oddball paradigm: a design where a rare stimulus is mixed among frequent ones; the brain's response to rare items reflects surprise.
- Visual mismatch negativity (vMMN): a brain response to an unexpected visual stimulus, typically measured as a negative deflection in the EEG roughly 150–350 ms after onset.
- Implicit processing: the brain handles the stimulus without the participant being asked to attend to or judge it.
- Congruent vs incongruent: whether the face and body show the same emotion (e.g., both fearful) or different ones (fearful face, happy body).</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The human brain efficiently integrates emotional cues from faces and bodies. However, the neural dynamics of this process under implicit predictive coding mechanisms are not fully understood. Using EEG and representational similarity analysis (RSA), we examined the neural dynamics of implicit processing of unexpected face-body expressions under varying environmental stability. Thirty-two participants passively viewed face-body compound stimuli across three oddball blocks (high-stability condition: neutral face-body compounds were presented with high probability to establish stable expectations, while emotional compounds were presented infrequently) and one equiprobable block (low stability: all emotional compounds were presented with equal probability). Emotional compounds included congruent (e.g., fearful face + fearful body), incongruent (e.g., fearful face + happy body), and uncorrelated (e.g., fearful face + neutral body) pairings. Our results revealed that in a stable environment, the brain rapidly forms distinct neural representations for body expression type and for the emotional congruence between face and body. This integrated representation emerged as early as 70 milliseconds after stimulus onset. We also found that environmental stability enhanced the neural representation strength for both body expression and consistency information. Moreover, we identified visual mismatch negativity (vMMN) responses between 170 and 360 milliseconds, demonstrating that prediction error signals were modulated by environmental stability. The amplitude of these vMMN responses was differentially modulated by bodily expression content or the specific face-body configuration across processing stages. Together, the findings illustrate how the brain preserves modality-specific details while constructing a unified emotional percept, which is exquisitely tuned by the statistical regularities of the environment.

</details>

## Genetics and genomics

### [Joint single-cell profiling of DNA methylation, chromatin accessibility, and 3D genome architecture reveals pervasive and context-dependent epigenetic concordance across long-range contacts](https://www.biorxiv.org/content/10.64898/2026.12.05.770534v1)
*Fu, H.; Ma, J. Y.; Youngblood, M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.05.770534 v1 · relevance 0.14

- **In one sentence**: A single-nucleus method (scNOMe-HiC) jointly measures DNA methylation, chromatin accessibility and 3D contacts, and uses it to test whether genomically contacting loci share epigenetic states within individual cells.
- **In plain words**: DNA folds inside the cell nucleus so that distant stretches of the genome touch each other. This paper asks whether touching stretches also tend to look alike in their chemical "switch" marks, such as methylation and openness, within the same cell. The authors built a method that reads these marks and the folding from individual nuclei, tested it on cell lines, mouse brain tissue and human meningioma tumours, and report that contacting loci tend to share marks more than random matched pairs do.
- **Why it matters**: It offers a single-cell view of how 3D genome structure relates to gene regulation, which bulk averages could blur. The reported patterns, including mosaic X inactivation at escape genes, may matter for understanding cell identity and tumour heterogeneity, though the text does not establish clinical or functional consequences.
- **Background needed**: - DNA methylation: chemical tags on DNA that are usually linked to gene silencing.
- Chromatin accessibility: how open or tightly packed DNA is; open regions are typically more active.
- 3D genome architecture (Hi-C-type contact maps): measurements of which DNA segments physically sit close together in the nucleus.
- Single-cell profiling: measuring each nucleus separately instead of averaging millions of cells.
- X inactivation: in female cells one X chromosome is silenced; "escape genes" stay active on the silent X.
- Copy-number variation: differences in how many copies of a chromosome segment a cell carries, used here to define tumour cell groups.
- Matched controls: random pairs of loci chosen to match the distance between contacting pairs, used as a baseline. · level: research-level

<details><summary>Original abstract</summary>

Genome folding brings distant loci into proximity, but whether they share epigenetic states within individual cells remains unclear. We introduce scNOMe-HiC, which jointly profiles DNA methylation, chromatin accessibility and the 3D genome in single nuclei, measuring both epigenetic marks at contact ends. The method reproduces bulk profiles and resolves cell populations in cell lines, frozen mouse cortex and primary meningiomas. Joint integration better recovers copy-number-defined meningioma populations than individual modalities. Concordance of both epigenetic marks declines with genomic distance at short ranges, yet contacting loci exhibit excess concordance relative to matched controls from 10 kb to 10 Mb, with stronger effects for accessibility. Accessibility concordance is elevated in nearly all cortical nuclei, while regional patterns vary across cell types and are enriched near promoters. Allele-resolved analyses reveal mosaic X inactivation and active-X-like epigenetic states at escape genes despite inactive-X-like folding. Together, scNOMe-HiC reveals pervasive, context-dependent epigenetic coordination across contacts in single cells.

</details>

### [Single-cell transcriptomics of stem cell-derived human neurons reveals critical developmental timepoints for brain diseases](https://www.biorxiv.org/content/10.64898/2026.12.03.765567v1)
*Assaf, N.; Sundaresh, A.; Lampela, R. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.03.765567 v1 · relevance 0.09

- **In one sentence**: A systematic benchmark of 2D and 3D stem cell-derived cortical and midbrain neurons against fetal brain cells, using a single-cell transcriptomic atlas of 2.90 million cells, with heritability partitioning of 29 brain-related traits across developmental timepoints.
- **In plain words**: Scientists grow human brain-like nerve cells from stem cells in dishes, and these cells are often used to study the inherited genetic risk behind brain disorders. This paper compares many such dish-grown cells, in flat and 3D cultures, with real nerve cells from early human fetal brains, measuring the activity of genes in millions of individual cells. The authors found that the dish cells look most like first-trimester fetal brain cells, and that the genetic risk for brain traits shows up in them about as strongly as in real brain cells.
- **Why it matters**: Choosing a good lab model matters for interpreting results on brain diseases, and this work offers a large reference for judging which culture systems and developmental stages reflect the genetic risk of specific traits. The text does not show how these findings translate to specific diseases or treatments, so its practical reach is still uncertain.
- **Background needed**: - Induced pluripotent stem cells (iPSCs): adult cells reprogrammed to an early, flexible state, which can be guided to become other cell types such as neurons.
- 2D vs 3D cultures: neurons grown flat on a dish versus in clumped, tissue-like structures.
- Single-cell transcriptomics: measuring which genes are active in each individual cell, here across 2.90 million cells.
- Fetal/first-trimester brain: early stages of human brain development, used here as the reference "real" tissue.
- Heritability partitioning: a statistical method that asks which cell types carry more of the inherited variation linked to a trait, such as a brain disorder.
- Post-mitotic neurons: mature neurons that have stopped dividing. · level: research-level

<details><summary>Original abstract</summary>

Neurons derived from induced pluripotent stem cells (iPSCs) are widely used to study genetic risk factors of brain disorders. However, protocols to differentiate them vary considerably, and it is not known which cell types and developmental stages of these models best capture the genetic risk of a particular trait. We performed a systematic benchmarking of cortical and midbrain neurons cultured in 2D and 3D against primary neurons from the fetal brain by constructing a transcriptomic atlas of 2.90 million uniformly processed single cells. The in vitro-derived cell types recapitulated fetal developmental trajectories and were most similar to the first-trimester fetal brain irrespective of 2D or 3D origin. No significant difference in transcriptomic fidelity was detected among age-matched cultures. Heritability partitioning of 29 common brain-related traits across the cell types in the atlas revealed comparable enrichment of genetic risk in neuronal cells in vitro and in vivo, with post-mitotic excitatory and inhibitory neurons in both 2D and 3D capturing most signal overall. By resolving heritability across the developmental trajectories of the cells, we identified specific timepoints and cellular states across multiple in vitro differentiation systems where genetic risk of brain disorders is most likely to have an effect. Together, these results highlight that the genetic risk of brain disorders is dynamic and context-specific and confirm the ability of both 2D and 3D differentiation systems to produce these dynamic cellular states.

</details>

## Cell and molecular biology

### [Physiological lipid peroxidation drives epidermal differentiation and links cornification to ferroptosis](https://www.biorxiv.org/content/10.64898/2026.12.03.770520v1)
*Kuprasertkul, N.; Chen, C.; Magahis, C. T. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.03.770520 v1 · relevance 0.11

- **In one sentence**: In human epidermis and organotypic skin models, GPX4 inhibition (and lipoxygenase inhibition) shifts keratinocyte differentiation and lipid composition, linking lipid peroxidation and ER calcium signalling to cornification, which the authors propose is a physiological form of ferroptosis.
- **In plain words**: Skin's outer layer is made of cells that differentiate and then die in a controlled way to form a waterproof barrier. This paper asks whether "lipid peroxidation," a kind of fat-damaging chemical reaction usually linked to a form of cell death called ferroptosis, is a normal part of this process. The authors used human skin samples, cell cultures, mice and skin models, and report that blocking the enzyme GPX4 (which normally limits this damage) pushed skin cells toward forming the barrier, changed their fats, and affected calcium signalling.
- **Why it matters**: It suggests that a process usually seen as harmful, lipid damage leading to cell death, may be used by healthy tissue to build a functional barrier. This could matter for understanding skin disease and for drugs that target lipid peroxidation, though the text itself only frames these as possibilities.
- **Background needed**: - Keratinocytes: the main skin cells; they move up through the epidermis, differentiate, and die to become the protective outer layer.
- Cornification: the specialised, non-apoptotic (not classic self-destruct) cell death that forms this barrier.
- Lipid peroxidation: oxidative damage to fats in cell membranes, which can be harmful.
- Ferroptosis: an iron-dependent, regulated form of cell death driven by lipid peroxidation.
- GPX4: an enzyme that protects membranes by neutralising lipid peroxides; inhibiting it promotes peroxidation.
- Ceramides and hexosylceramides: fat molecules that are key to the skin's barrier.
- Endoplasmic reticulum (ER): a cell compartment that folds proteins and stores calcium; ER stress and calcium release are reported here.
- Organotypic epidermis: a lab-grown, multilayered skin model. · level: research-level

<details><summary>Original abstract</summary>

Ferroptosis is an evolutionarily conserved form of regulated cell death driven by iron-dependent lipid peroxidation, yet its contribution to normal tissue physiology remains incompletely understood. Epidermal differentiation culminates in cornification, a specialized form of non-apoptotic cell death essential for skin barrier formation. Here, we identify lipid peroxidation as a physiological regulator of epidermal differentiation and uncover mechanistic links between cornification and ferroptosis. Analysis of normal human epidermis revealed a progressive shift toward a pro-peroxidative state during keratinocyte differentiation. Pharmacological inhibition of glutathione peroxidase 4 (GPX4) induced transcriptional programs associated with cornification and remodeled the keratinocyte lipidome, increasing barrier-associated ceramides and hexosylceramides. Conversely, lipoxygenase inhibition attenuated differentiation-associated gene expression. Mechanistically, GPX4 inhibition induced endoplasmic reticulum (ER) lipid peroxidation, activation of the unfolded protein response, and release of ER calcium stores, with calcium mobilization prevented by the lipid radical-trapping antioxidant liproxstatin-1. In vivo, epidermal deletion of Gpx4 induced cornification-associated gene expression and hyperkeratosis, while topical GPX4 inhibition promoted epidermal differentiation. In human organotypic epidermis, GPX4 inhibition induced premature cornification and dyskeratosis, phenotypes reversed by ferrostatin-1. Collectively, these findings reveal a physiological role for lipid peroxidation in coordinating epidermal differentiation, lipid remodeling, and calcium signaling. We propose that epidermal cornification may represent a physiological form of ferroptotic cell death, whereby the epidermis harnesses potentially lethal lipid oxidation to generate a functional tissue barrier. These findings establish a conceptual framework for investigating lipid peroxidation as a regulator of epithelial cell fate and a potential therapeutic target in skin disease.

</details>

### [A screen for muscle cell-intrinsic repair factors nominates Usp28 as a regulator of sarcomere homeostasis](https://www.biorxiv.org/content/10.64898/2026.12.02.770762v1)
*Mankhong, S.; Andre, M.; Jang, W. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.02.770762 v1 · relevance 0.06

- **In one sentence**: A cultured-muscle-cell platform using electrical stimulation to damage and then recover sarcomeres, combined with temporal transcriptomics and a functional screen, nominates the deubiquitinase Usp28 (acting downstream of Atf3 and Zbtb20) as a stabilizer of sarcomere repair factors Klhl40 and Dnaja4.</one_liner>
<parameter name="plain">Muscle fibers have a way of repairing their own internal contractile machinery during everyday stress, without needing stem cells. This paper studies that process by electrically stimulating cultured muscle cells to damage their sarcomeres, the repeating units that let muscle contract, and then watching them recover. The authors report that a protein called Usp28 helps keep sarcomeres intact, and that removing it makes muscle fibers shrink and their sarcomeres disorganized.
- **Why it matters**: It points to a stem-cell-independent repair mechanism inside muscle fibers themselves, which is relevant to understanding muscle wasting and maintenance under normal use. The text does not say how far these findings extend to human muscle disease, so that link remains open.
- **Background needed**: Sarcomeres are the repeating contractile units inside muscle fibers. Myofibers are individual muscle cells. Stem-cell-mediated regeneration is the usual model of muscle repair, typically after major injury. Deubiquitinases are enzymes that remove ubiquitin tags from proteins, which can stop those proteins from being degraded, so stabilizing them. Transcriptomics measures which genes are switched on or off over time. Chaperones are proteins that help other proteins fold correctly and maintain proteostasis (protein quality control). Knockout means deleting a gene; acute deletion in adults means removing it after development is complete. · level: research-level

<details><summary>Original abstract</summary>

Skeletal muscle repair has been studied predominantly in the context of stem cell-mediated regeneration following catastrophic injury. Although myofibers are known to possess cell-autonomous, stem cell-independent repair capacity under physiological contractile stress, the mechanisms underlying this process remain largely unknown. Here, we establish a scalable in vitro platform in which electrical pulse stimulation induces reproducible sarcomere damage followed by robust cell-autonomous recovery. Combining temporal transcriptomics with functional screening, we identify multiple classes of sarcomere integrity regulators and uncover a damage-responsive regulatory axis linking the transcription factors Atf3 and Zbtb20 to the deubiquitinase Usp28. Muscle-specific loss of Usp28 causes myofiber atrophy and sarcomere disorganization, while its acute deletion in adult demonstrates a continued requirement for maintaining muscle integrity. Mechanistically, Usp28 deubiquitinates and stabilizes other sarcomere repair factors including Klhl40 and the molecular co-chaperone Dnaja4, which is required for myofiber proteostasis under mechanical stress. Together, our findings identify Usp28 as a key regulator of cell-autonomous sarcomere homeostasis and provide a framework for understanding how myofiber integrity is maintained under physiological stress.

</details>

## Immunology and microbiology

### [Diglucosyldiacylglycerol metabolism contributes to daptomycin resistance in Staphylococcus aureus](https://www.biorxiv.org/content/10.64898/2026.12.07.771845v1)
*Yamamoto, R.; Ishikawa, K.; Furuta, K. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.07.771845 v1 · relevance 0.08

- **In one sentence**: In Staphylococcus aureus, boosting production of the glycolipid Glc2DAG (via the YpfP synthase, with the LtaA flippase) raises resistance to the antibiotic daptomycin, apparently by reducing membrane permeabilization, independently of the MprF lysinylation pathway.
- **In plain words**: Daptomycin is a last-resort antibiotic that attacks the fatty outer membrane of bacteria, and some strains, including the hospital pathogen Staphylococcus aureus, are learning to resist it. This study looks at a fat-like molecule, a glycolipid called Glc2DAG, and finds that making more of it, together with a protein that moves it to the other side of the membrane, makes the bacteria better able to survive the drug. The resistance appeared to come from less damage to the membrane, not from changes to the drug's usual target.
- **Why it matters**: Daptomycin resistance is a clinical problem, and this paper points to a membrane-lipid mechanism that is separate from the best-known resistance route (MprF). The text reports laboratory and liposome experiments only; whether this matters in patients is not addressed.
- **Background needed**: - Daptomycin: a cyclic lipopeptide antibiotic that punctures bacterial cell membranes, acting through a membrane fat called phosphatidylglycerol (PG).
- Staphylococcus aureus: a common bacterium that can cause serious infections and can become drug-resistant.
- Membrane lipids: fats that form the bacterial membrane barrier; glycolipids carry sugar groups on their fat tails.
- Glc2DAG (diglucosyldiacylglycerol): a sugar-bearing membrane lipid made by the synthase enzyme UgtP or its relative YpfP.
- LtaA and LtaS: proteins involved in lipoteichoic acid (LTA), a surface polymer; LtaA is described as a flippase that moves glycolipids across the membrane.
- MprF: an enzyme that adds lysine to PG, a known route to daptomycin resistance; this study looks at resistance that works without it.
- Liposomes: artificial lipid bubbles used to test how membranes respond to a drug.
- Earlier work: the same group reported that UgtP overexpression gave resistance in the model bacterium Bacillus subtilis. · level: research-level

<details><summary>Original abstract</summary>

Daptomycin (DAP) is a cyclic lipopeptide antibiotic that disrupts bacterial membrane function in a phosphatidylglycerol (PG)-dependent manner. DAP-resistant pathogens, including Staphylococcus aureus, pose a clinical challenge. We previously demonstrated that overexpression of the diglucosyldiacylglycerol (Glc?DAG) synthase UgtP confers DAP resistance in Bacillus subtilis by reducing PG levels. Here, we investigated the relationship between Glc?DAG synthesis and DAP resistance in S. aureus. Overexpression of YpfP, an ortholog of UgtP, increased Glc?DAG levels but did not enhance DAP resistance. Co-overexpression of YpfP and the glycolipid flippase LtaA increased both Glc?DAG levels and DAP resistance. The enhanced resistance was accompanied by decreased lipoteichoic acid (LTA) levels, whereas PG levels remained unchanged. Co-overexpression of YpfP and LtaA also enhanced DAP resistance in a mutant lacking the LTA synthase LtaS, indicating that LTA synthesis is dispensable for this resistance phenotype. Liposomes reconstituted from lipids of cells co-overexpressing YpfP and LtaA exhibited reduced DAP-induced membrane permeabilization compared with those prepared from control cells. To explore resistance mechanisms independent of MprF, which contributes to DAP resistance through PG lysinylation, we selected DAP-resistant mutants from an mprF-deficient strain. Multiple mutants exhibited increased Glc?DAG levels, and some harbored mutations in the ypfP locus. Among these mutants and their parental strain, Glc?DAG levels positively correlated with colony-forming ability on DAP-containing agar. These findings suggest that regulation of Glc?DAG synthesis and membrane distribution contributes to DAP resistance through a mechanism involving reduced membrane permeabilization.

</details>

### [MyD88 and TRIF trade dominance in directing B cell responses](https://www.biorxiv.org/content/10.64898/2026.12.03.771108v1)
*Gokcek, S.; Theall, B.; Roesler, A. S. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.03.771108 v1 · relevance 0.07

- **In one sentence**: In mouse B cells, the MyD88 and TRIF innate-signaling adaptors interact non-additively when combined with B cell receptor stimulation, shaping activation, survival, interferon-response genes, and cognate T cell help in coculture.
- **In plain words**: Immune B cells, which make antibodies, receive signals from both the antigen they recognize and from germ-like molecules that mimic microbes. This paper tests how three microbe-mimicking signals (CpG, poly(I:C) and LPS) act alone and together on B cells, and found their combined effects were more than the sum of their parts. It also reports that the two internal signaling routes, MyD88 and TRIF, divide up different jobs, such as survival versus proliferation and antibody build-up.
- **Why it matters**: It helps explain how a single antigen-activated B cell can end up expanding or stalling depending on which microbial cues it sees at the same time, which matters for vaccine adjuvant design and immune regulation. The text does not show direct clinical implications, so any link to therapy or vaccines is a possibility rather than a demonstrated result.
- **Background needed**: - B cells make antibodies after their receptor (BCR) recognizes an antigen, and they often need help from helper T cells.
- Toll-like receptors (TLRs) are sensors that detect microbial molecules; CpG (TLR9), poly(I:C) (TLR3) and LPS (TLR4) are standard lab stand-ins for bacterial or viral signals.
- MyD88 and TRIF are internal relay proteins (adaptors) that pass TLR signals on; LPS uses both, while CpG uses MyD88 and poly(I:C) uses TRIF.
- Type I interferons (IFN) are antiviral signaling proteins; IFNAR is their receptor, and knockout mice lacking it help show whether interferon feedback matters.
- Knockout mice lack a specific gene; MD4 and 3A9 are transgenic lines with defined antigen-specific B and T cells.
- RNA sequencing measures which genes are switched on; calcium and mitochondrial stress are cell-state readouts. · level: research-level

<details><summary>Original abstract</summary>

Upon antigenic stimulation, B cells must expand to build an antibody response and present antigen to helper T cells to compete for selection. During microbial exposure, these cells can receive several innate signals alongside antigen-receptor stimulation. We asked how MyD88- and TRIF-dependent innate immune pathways combine to shape B cell responses. We chose CpG to probe TLR9-MyD88 signaling, poly(I:C) to probe TLR3-TRIF signaling, and LPS to examine TLR4, which uses both adaptors. Testing these ligands alone, together, and during BCR engagement revealed that their effects on B cells were more than additive. CpG maintained nutrient-acquisition receptors while blunting BCR-induced CD86 and CCR6. Although it elicited no IFN-{beta} alone, CpG amplified the response to poly(I:C) through MyD88. IFNAR-deficient B cells revealed type I IFN feedback sustaining CD69 and CD317 during combined BCR and poly(I:C) stimulation. In LPS-stimulated B cells from knockout mice, MyD88 was permissive for survival and for relief of BCR-associated calcium and mitochondrial stress, whereas TRIF regulated the response of viable cells, supporting proliferation and IgM accumulation. RNA sequencing showed that MyD88 deficiency broadly altered the LPS-treated transcriptome, while TRIF deficiency disproportionately weakened a small set of strongly induced interferon-response genes. In cocultures of HEL-specific MD4 B cells and 3A9 T cells from transgenic mice, CpG and LPS favored B cell proliferation while curtailing cognate T cell proliferation; poly(I:C) largely preserved the T cell response. In conclusion, our data reveal a complex interplay among TLR-mediated pathways that subsequently determines the fate of an antigen-activated B cell.

</details>

## Cancer biology

### [The melanoma IFNγ gene expression profile maps to a four-cell niche maintained by B cells at the intratumoural melanoma-stroma interface](https://www.biorxiv.org/content/10.64898/2026.12.02.770774v1)
*Singh, N.; Wagner, C.; Shaikhutdinova, R. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.02.770774 v1 · relevance 0.04

- **In one sentence**: Single-cell spatial transcriptomics of 141 melanoma patients maps the ten-gene IFNγ expression profile to a four-cell niche at the tumour-stroma interface, with intratumoural B-cell infiltration linked to niche abundance and signal strength.
- **In plain words**: Doctors already use a ten-gene activity score, the IFNγ gene expression profile, to estimate which melanoma patients are likely to respond to immunotherapy, but that score is measured on a mixed chunk of tumour and gives no picture of which cells are responsible. The authors mapped individual cells and their positions in tumour samples from 141 patients and found the score comes from a repeating group of four cell types sitting where the cancer meets surrounding tissue. Tumours with more B immune cells had more of this group, and in a small set of patients treated to deplete B cells the score tended to fall.
- **Why it matters**: It offers a cellular explanation for a clinically used response marker and suggests B cells may help shape the immune activity that predicts treatment success. The link to B cells rests on correlations and a small number of patients, so it is a hypothesis that needs confirmation in larger, controlled studies.
- **Background needed**: - Immunotherapy (such as checkpoint inhibitors) works by unleashing the patient's own immune cells against cancer.
- Gene expression profile: a score built from the activity levels of a set of genes; here, ten genes reflecting interferon-gamma (IFNγ), an immune signalling molecule.
- Bulk versus single-cell measurement: bulk assays blend all cells in a sample; single-cell spatial transcriptomics measures gene activity in each cell while keeping its location.
- Tumour microenvironment and stroma: the non-cancer tissue around tumour cells, including immune cells and connective tissue.
- Key cell types: melanoma cells (cancer), tumour-associated macrophages (TAMs), CD8+ T cells (killer immune cells, which can become "exhausted"), and B cells.
- Ligand-receptor interactions: pairs of signalling molecules that let cells communicate; chemokines such as CXCL9 recruit immune cells.
- Anti-CD20 therapy depletes B cells. Results here come from six patients for the depletion part and three paired single-cell profiles, so the evidence is limited. · level: research-level

<details><summary>Original abstract</summary>

The ten-gene IFN{gamma} gene expression profile (GEP) predicts response to neoadjuvant immunotherapy in melanoma, and can guide prospective treatment selection. However, as a bulk measurement, it lacks cellular and spatial resolution. Here, we used single-cell spatial transcriptomics on 272 samples from 141 primary and metastatic melanoma patients to profile 506,935 cells. Spatial colocalisation and tumour-stroma interface analyses mapped the IFN{gamma}-GEP to a recurrent four-cell niche at the melanoma-stroma interface. Within the niche, IFN{gamma}-responsive melanoma expressed antigen-presentation machinery, IFN{gamma} TAMs expressed lymphocyte-recruiting chemokines, intermediate-exhausted CD8+ T cells expressed effector-associated GZMA, whereas terminally exhausted CD8+ T cells expressed IFNG. Spatial ligand-receptor analysis identified 94 interactions among niche members, including CXCL9-CXCR3-mediated recruitment, CXCL16-CXCR6-associated T-cell positioning and PD-L1/PD-L2-PD-1 inhibitory signalling, suggesting concurrent immune engagement and potentially reactive local inhibition. Intratumoural B-cell infiltration correlated with 23.3-fold greater IFN{gamma} niche density, higher inferred interaction output and higher mean interface IFN{gamma}-GEP scores (0.133 in B-poor versus 0.410 in B-rich cores). After B cell depletion via anti-CD20 therapy, bulk IFN{gamma}-GEP declined in five of six patients, and paired single-cell profiles from three patients showed reduced proportions of IFN{gamma}-responsive melanoma and exhausted CD8+ T cells. In an independent immunotherapy cohort, adding B cell abundance improved response prediction by the IFN{gamma}-GEP, with the highest response rate observed when both measures were high (80%; 4/5 patients). Together, these findings resolve the IFN{gamma}-GEP into a tumour-stroma interface-associated multicellular niche and link its abundance and transcriptional output to B-cell infiltration.

</details>

### [C* spliceosome interface mutations and YLPM1 loss drive aberrant splicing in cancer](https://www.biorxiv.org/content/10.64898/2026.12.01.770565v1)
*Hauck, Q.; Quan, J.; McDonough, M. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.01.770565 v1 · relevance 0.03

- **In one sentence**: A matrix-factorization method (Quetzal) applied to splice-junction counts from 10,608 TCGA tumors finds three genome-wide splicing programs tied to SF3B1 hotspot mutations, damaging mutations in four C* spliceosome proteins, and YLPM1 loss of function.
- **In plain words**: Cells cut out the non-coding pieces of their genetic messages (RNA splicing), and cancers often cut them wrongly. This paper introduces a computer method that finds patterns of miscutting directly from the data, without needing to know in advance which genes or mutations to compare. Run on about 10,600 tumor samples from 33 cancer types, it found three broad patterns, each linked to mutations in specific splicing-related genes.
- **Why it matters**: The authors suggest that splicing errors are more common in tumors than mutation rates in splicing-factor genes alone would suggest, which could widen the group of patients who might benefit from splicing-directed treatments. This is a computational finding from patient sequencing data; whether it changes treatment is not shown in the text.
- **Background needed**: - RNA splicing: cells remove introns and join exons to make mature messenger RNA; errors change which proteins get made.
- Splice junction: the join point between exons, whose read counts from sequencing measure how often a given cut is used.
- Spliceosome: the molecular machine that performs splicing; the C* stage is the step where exons are ligated.
- SF3B1: a splicing factor whose recurring "hotspot" mutations are a known driver of aberrant splicing in cancer.
- Matrix factorization: a method that decomposes a large data table into a small number of underlying patterns.
- TCGA: The Cancer Genome Atlas, a public collection of tumor sequencing data.
- Differential splicing analysis: comparing splicing between predefined groups, which this method avoids needing. · level: research-level

<details><summary>Original abstract</summary>

Splicing dysregulation is pervasive and therapeutically targetable in cancer, but only a few trans-acting drivers, such as SF3B1, have been characterized. Differential splicing analyses require sample groupings to be specified in advance, typically by mutation status in a candidate gene, and so they cannot recover programs driven by uncharacterized factors. Here we present Quetzal, a sequential matrix factorization approach that resolves axes of splicing variation from splice-junction counts alone, without phenotype labels or transcript annotation. We applied Quetzal to 10,608 TCGA tumor samples across 33 cancer types. Three genome-wide splicing programs were strongly associated with mutations in one or more trans-acting splicing factors. One recapitulated the SF3B1 hotspot phenotype, recovering 52 of 53 annotated hotspot mutants. A second was associated with damaging mutations in four physically interacting exon-ligation spliceosome (C* spliceosome) proteins, NKAP, PRPF8, FAM50A, and SLU7, and is marked by cryptic 3' splice-site use across tumor suppressors. A third was accounted for by YLPM1 loss of function, which is associated with widespread disruption of long-intron splicing. Splicing-disrupted tumors are therefore more common than splicing-factor mutation rates imply, enlarging the candidate population for splicing-directed therapy.

</details>

## Ecology and evolution

### [Estimating fitness effects of mutations that evolve in a long-term evolution experiment of HIV-1](https://www.biorxiv.org/content/10.64898/2026.12.04.769693v1)
*Dunstan, J.; Sundar, S.; Movasati, A. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.04.769693 v1 · relevance 0.08

- **In one sentence**: The paper estimates fitness effects of individual mutations from high-throughput sequencing of four HIV-1 lineages passaged for about 1500 generations in two T-cell lines, using the MPL method that accounts for linkage and clonal interference.
- **In plain words**: Researchers tracked a virus growing in human immune cells in the lab for nearly five years, sequencing the virus population regularly to see which genetic changes appeared. They used a statistical method to estimate how much each change helps or hurts the virus's ability to reproduce. They then used those estimates to predict the virus population's overall fitness over time and checked the predictions against lab competition tests.
- **Why it matters**: Predicting how a fast-changing pathogen will adapt depends on knowing how much individual mutations matter, so a method that works from routine sequencing data could be useful for that. The text does not show how widely the approach will transfer beyond this virus and these cell lines.
- **Background needed**: - Fitness: how well a virus or organism reproduces and passes on its genes; here measured relative to an ancestor virus.
- Mutation: a change in genetic code; a beneficial mutation raises fitness, a harmful one lowers it.
- Passaging: transferring infected cells to fresh cells repeatedly, so the virus evolves over many generations.
- Linkage: mutations on the same genome tend to be inherited together, which can blur the effect of each one.
- Clonal interference: different beneficial mutations in separate virus lineages compete, slowing or confusing adaptation.
- Genetic drift: random changes in which variants survive, stronger in small populations.
- Distribution of fitness effects: the spread of how strongly mutations help or harm; the paper examines the beneficial tail of this spread. · level: research-level

<details><summary>Original abstract</summary>

Quantitative estimates of fitness, particularly of individual genetic mutations, are crucial to predict the evolutionary dynamics of biological systems. However, estimating fitness effects is challenging as they can be confounded by linkage disequilibrium of mutations on the same genome as well as by clonal interference between competing genotypes. Here we estimated the fitness effects of individual mutations that are observed in a long-term HIV-1 evolution experiment, in which we passaged four evolutionary lines for almost 5 years, or over 1500 generations, and sequenced the populations using a high-throughput method every 10 transfers. Two populations were passaged on one human T-cell line, called MT-2, and the other two on a different line, called MT-4. We used MPL; a method to infer mutational fitness effects that takes into account genetic linkage and clonal interference. We analysed the mutational distribution of fitness effects and found that mutations in non-coding regions are associated with higher fitness effects, as are beneficial mutations that evolved independently in all four lines. We found that the beneficial tail of the distribution of fitness effects is best described by either an exponential or heavy-tailed distribution, depending on the cell culture conditions, suggesting a better adaptation of the virus in the MT-2 cell line. We then combined the mutational fitness estimates to predict population fitness over time and found continual adaptation in all evolutionary lines. We compared these predictions to the results of competition assays against the ancestor virus population with which we determined the viral population fitness every 100 transfers. We found a good agreement with experimental results, and in two of the evolutionary lines, this agreement diminishes when we do not account for linkage. This is possibly due to increased genetic drift; a hypothesis supported by simulations of an evolution experiment. Overall, we show that mutational fitness effects can be inferred from high-throughput sequencing data, allowing for the prediction of population fitness over many generations.

</details>

### [Three Levels of Language Comprehension in Neurodevelopmental Disorders: Implications for the Evolution of Human Cognition](https://www.biorxiv.org/content/10.64898/2026.11.29.770015v1)
*Vyshedskiy, A.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.11.29.770015 v1 · relevance 0.07

- **In one sentence**: This paper uses a large cohort of autistic children and young adults who plateau at particular stages of language comprehension to profile the cognitive skills linked to each stage, with the aim of relating those stages to human cognitive evolution.
- **In plain words**: Children usually learn to understand language in three steps: single words first, then pairs like "red ball," then full stories. Many autistic people stop at one of the first two steps, and this paper uses that pattern to study what skills go along with each step. The authors looked at data from 62,414 autistic people aged 4 to 22 and described their speech, arithmetic, drawing, block building, imitation, and pretend play at each level.
- **Why it matters**: The authors suggest that these developmental stages could be matched to archaeological evidence to estimate when each stage of human language emerged. The text only states this as a goal; it does not show that the link to fossils or artifacts can be made, so that connection remains speculative.
- **Background needed**: - Language comprehension here means understanding spoken language, not producing it.
- The three levels: Command (understanding single words, typically by about age 2), Modifier (understanding noun-adjective pairs, about age 3), and Syntactic (understanding complex narratives such as fairy tales, about age 4).
- Neurodevelopmental disorders are conditions that affect how the brain develops, such as autism.
- The idea is that some developmental disorders may disrupt processes that are unique to humans, so studying where development stops may reveal what those processes involve.
- Archaeological artifacts (such as tools or art) are used as indirect evidence of past human cognitive abilities.
- The abstract is the only source here; methods, results, and effect sizes are not included, so the findings cannot be assessed in detail. · level: research-level

<details><summary>Original abstract</summary>

Prior work demonstrated that language comprehension develops stepwise through three distinct levels: (1) Command, characterized by comprehension of individual words and typically attained by 2 years-of-age; (2) Modifier, characterized by comprehension of noun-adjective combinations and typically attained by 3 years-of-age; and (3) Syntactic, characterized by comprehension of complex narratives, such as fairy tales, and typically attained by 4 years-of-age. While typically-developing children advance sequentially through the three levels, neurodevelopmental disorders, such as autism, often limit comprehension development to the Command or Modifier level. Such phenotypes have been suggested to represent disruption of evolutionarily novel, human-specific developmental processes. Accordingly, human cognitive evolution may have followed a similar progression, with the Modifier and Command levels representing earlier stages of syntactic development. Individuals who plateau at the Modifier or Command levels therefore offer a natural opportunity to characterize the broader cognitive profile associated with each level. This broader cognitive profile can then be matched to archaeological artifacts, providing a basis for estimating when each stage of language development emerged. Here, using a cohort of 62,414 autistic individuals aged 4-22 years, we describe the expressive language, arithmetic, drawing, block construction, imitation behavior, and pretend play associated with each level of syntactic development.

</details>

## Plant biology

### [Core and specialized root exudates define chemical niches for microbiome assembly across plant functional groups](https://www.biorxiv.org/content/10.64898/2026.12.02.770803v1)
*Fremont, A.; Wipf, E. M.- L.; Escalante, V. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.02.770803 v1 · relevance 0.03

- **In one sentence**: Untargeted LC-MS/MS profiling of sterile root exudates from eight cover crops, paired with in vitro enrichment cultures, tests whether a shared "core" exudate chemistry and species-specific "specialized" chemistry shape which soil bacteria assemble.
- **In plain words**: Plants release a mix of sugars, acids, and other chemicals from their roots, and these shape which microbes live in the soil around them. This study collected these root releases from eight cover crops (legumes, brassicas, and grasses), sterilized them, and used four of them as the only food source for microbes taken from one soil sample. The researchers found that the chemistry split into a common core of basic nutrients plus species-specific compounds, and that each exudate tended to favor a different group of bacteria, with nine bacterial types enriched across all four treatments.
- **Why it matters**: It offers a chemical explanation for why different cover crops may support different soil microbes and functions, which could matter for designing cover-crop mixtures. The text is an abstract-level summary, so the strength of the links between specific compounds and specific bacteria is not clear from it alone.
- **Background needed**: - Root exudates: compounds plants leak from roots, including sugars, amino acids, and specialized compounds such as isoflavonoids, saponins, and coumarins.
- Rhizosphere: the thin soil zone directly around roots, where microbes are most influenced by the plant.
- Cover crops: plants grown mainly to protect and improve soil rather than for harvest; legumes, brassicas (mustard family), and grasses are common groups.
- LC-MS/MS: a lab method that separates and identifies many chemicals in a sample by mass.
- Untargeted profiling: measuring all detectable chemicals without starting from a fixed list.
- Enrichment culture: growing a microbial community in a lab medium with one added food source to see which microbes thrive.
- Core vs. specialized metabolites: core = widely shared primary metabolites; specialized = narrower, species-specific compounds. · level: intermediate

<details><summary>Original abstract</summary>

Root exudates shape rhizosphere microbiomes and nutrient cycling, yet whether cover crop chemistry predicts microbiome assembly and function remains unresolved. We profiled sterile root exudates from eight cover crops representing legumes, brassicas, and grasses using untargeted LC-MS/MS. We then tested whether sterile exudates from four species, used as carbon source for in vitro liquid enrichment cultures, could select distinct microbial communities from a shared soil inoculum. The exudate chemical space was organized into a conserved core dominated by primary metabolites and specialized fractions enriched in isoflavonoids and saponins in legumes and coumarins in brassicas. Functional assignments revealed a core exudate metabolome enriched in compounds supporting microbial nutrition, whereas specialized fractions were enriched in symbiotic signals in legumes and defense and nutrient-mobilizing metabolites in brassicas. Distinct exudates selected species-specific bacterial communities, and nine shared taxa were enriched across the four single-species treatments. Broadly enriched genera included reported responders to core metabolites, whereas species-specific responders belonged to lineages with documented responses to specialized compounds. These findings support a model in which a resource-based core metabolome sustains shared microbial responses, while specialized chemistry contributes species-specific communities. This organization provides a testable chemical basis for linking cover-crop diversity to rhizosphere functions and microbial assembly.

</details>

## Bioengineering and synthetic biology

### [Systematic 360-fold downsizing of a 20-Mb chromosomal locus in human cells](https://www.biorxiv.org/content/10.64898/2026.12.04.770914v1)
*Akase, T.; Kurasawa, H.; Endo, N. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.04.770914 v1 · relevance 0.03

- **In one sentence**: The paper reports a systematic shrinking of a 20-megabase region of the X chromosome in human HCT116 cells, using a new survival-based assay (DEGES) to find essential and dispensable segments and a compact set of miniaturized gene cassettes with short introns.
- **In plain words**: Researchers asked how much of a large stretch of human DNA can be removed while cells still survive. They built a method that tests which pieces of a 20-million-letter region are needed, then deleted the unneeded parts. The result was a 360-fold reduction of that region, with a compact set of five essential gene units kept in a small tandem cluster that preserved cell viability.
- **Why it matters**: Most human genome engineering works on single genes, so showing that megabase-scale regions can be cut down while cells keep growing is a step toward larger redesigns. The text does not show how far this approach would extend to whole chromosomes or to therapeutic use; those links remain speculative.
- **Background needed**: - A megabase (Mb) is one million DNA letters; this region is 20 Mb and holds 109 protein-coding genes.
- HCT116 is a common human colon cancer cell line used in lab research.
- Hemizygous means only one copy of the chromosome is present here (the X chromosome in this context).
- Essential genes are those a cell cannot lose; dispensable regions can be deleted without killing the cell.
- Introns are non-coding stretches inside genes that are spliced out of the RNA; the paper finds they are needed for transcription under native promoters.
- A landing pad is a pre-placed docking site where new DNA can be inserted precisely.
- Genome downsizing means deliberately removing non-essential DNA to simplify a genome. · level: research-level

<details><summary>Original abstract</summary>

Genome downsizing offers a powerful strategy to decipher genetic redundancy and advance rational cell engineering, yet scaling this approach to the human genome has remained challenging due to its sheer size, vast non-coding landscape, and regulatory complexity. Here we established a systematic framework for megabase-scale genome downsizing to achieve a 360-fold reduction of a 20-megabase (20-Mb) locus containing 109 protein-coding genes on the hemizygous chromosome X in human HCT116 cells. Our newly developed Dynamic Evaluation of Genome Essentiality for Cell Survival (DEGES) assay identified five essential loci and six intervening or flanking dispensable regions, whose dispensability was confirmed by isolating clonal deletion lines for each interval. Systematic streamlining of these five loci revealed that intronic sequences are indispensable for transcription under native promoters, yielding miniaturized essential gene cassettes (miniECs) with ~1-kb mini-introns. Integrating a 55-kb cluster of these five cassettes arranged in tandem at a landing pad rescued deletion of the entire 20-Mb region, eliminating 104 genes and extensive intervening sequence while maintaining cell viability. Together, our work provides an experimental blueprint for genome downsizing to guide large-scale human genome rewriting, accelerating the rational design of next-generation therapeutic and engineered human cells.

</details>

## Mathematical biology (arXiv)

### [NeuroLoom: Modeling Cortical Microcircuits with Spiking Neural Networks](https://arxiv.org/abs/2612.06896)
*Sunkalp Chandra, Gautham Korrapati, Dheeraj Chintapalli et al.* · `q-bio.NC` · arXiv:2612.06896v1 · relevance 0.05

- **In one sentence**: NeuroLoom is an open-source framework for building spiking neural network models of cortical microcircuits, fitting them to Allen Brain Observatory recordings, and running example models of plasticity, cognitive performance, and neuromodulation, with a pilot fit of AdEx neurons to mouse visual cortex data.
- **In plain words**: The paper presents a software toolkit for building computer models of small circuits of brain cells, then adjusting those models so they match real recordings of mouse brain activity. The authors tested it in a pilot study: a circuit model of simplified spiking neurons was tuned to data from the mouse visual cortex and then checked against separate data. The toolkit also includes ready-made examples of other brain processes, such as learning at connections, task performance, and chemical signaling that changes circuit behavior.
- **Why it matters**: Tools that connect brain-circuit models directly to public experimental datasets could make it easier for researchers to test whether models are realistic. The text describes a pilot demonstration only, so its usefulness for broader research is not yet shown.
- **Background needed**: - Spiking neural network: a simulation where model neurons fire discrete electrical pulses (spikes), as real neurons do.
- Cortical microcircuit: a small, local network of neurons within the brain's outer layer.
- AdEx (adaptive exponential integrate-and-fire) neuron: a simplified mathematical neuron model that captures spiking and slow adaptation.
- In-vivo electrophysiology: recording electrical activity from neurons in a living animal.
- Allen Brain Observatory: a public database of such recordings; AllenSDK is the software used to access it.
- Synaptic plasticity: changes in how strongly neurons influence one another over time, often linked to learning.
- Neuromodulation: chemical signals that change how neurons or circuits respond.
- Fitting and validation: tuning model parameters to one dataset, then testing on held-out data. · level: research-level

<details><summary>Original abstract</summary>

A key problem in neuroscience is understanding how cognitive function emerges from the dynamics of neural circuits. While classical Spiking Neural Networks (SNNs) provide a viable, biologically-based template for modeling these dynamics, their value can emerge only through comparisons to experimental data. Here, we present NeuroLoom, an open-source, customizable framework to design, validate, and analyze models of cortical microcircuits against experimental data. NeuroLoom provides a complete end-to-end workflow that incorporates a model library of standard neurons and synapses and programmatic access to the Allen Brain Observatory experimental recordings through the AllenSDK, making it simple to construct, fit, and analyze model microcircuits. We demonstrate the capabilities of the framework through a pilot experiment in which a cortical microcircuit model of adaptive exponential integrate-and-fire (AdEx) neurons is constrained and validated against in-vivo electrophysiology recordings from the mouse visual cortex. The framework additionally contains runnable examples of important cortical phenomena, including models of synaptic plasticity, cognitive performance, and neuromodulation, making NeuroLoom a step towards building stronger, verifiable models of the brain, and is an extensible, interpretable framework to facilitate advancing interdisciplinary research.

</details>

### [A landscape-level pangenomic framework reveals both adaptation and vulnerability in a secretive bird](https://arxiv.org/abs/2612.07688)
*Jong Yoon Jeon, Natalie M. Allen, Audrey J. Heckel et al.* · `q-bio.PE` · arXiv:2612.07688v1 · relevance 0.04

- **In one sentence**: A species-wide pangenome of Montezuma quail, combined with phenotype and climate data, identifies local adaptation to winter climate, a ring-like range expansion history, and genomic vulnerability in isolated Central Texas populations, with genetic rescue proposed as a response.
- **In plain words**: This paper looks at the Montezuma quail, a secretive ground-dwelling bird found from southern Mexico to the southwestern United States, whose isolated populations face habitat loss and a changing climate. The authors sampled birds across most of the range, built a combined reference genome for the whole species, and linked the genetic differences to climate and body traits. They found that winter climate mainly shapes local adaptation, and that the isolated Central Texas populations look the most vulnerable under the climate scenarios they tested.
- **Why it matters**: It applies genomic tools directly to a conservation question across a species' full range, rather than to a single population, which is a relatively uncommon approach. The authors' suggestion that moving birds between suitable populations could help fragmented groups is a proposal from their modelling, not a tested outcome.
- **Background needed**: - Pangenome: a reference built from the genomes of many individuals of a species, capturing variation that a single genome would miss.
- Structural genetic variants: large rearrangements of DNA (insertions, deletions, inversions), as opposed to single-letter changes.
- Local adaptation: when populations in different environments evolve traits suited to their own conditions.
- Central-marginal hypothesis: species tend to be most genetically diverse at the core of their range and less so at the edges.
- Glacial refugia: areas where species survived past ice ages and from which they later recolonized.
- Genomic offset: a estimate of how far a population's genetic makeup would need to shift to match future climate.
- Genetic swamping: when incoming individuals dilute a local population's unique genetic makeup.
- Genetic rescue: adding individuals from other populations to boost diversity and fitness of a small, isolated group.
- Forward-time simulation: computer models that replay evolution forward through generations under set assumptions. · level: research-level

<details><summary>Original abstract</summary>

Structural genetic variants play key roles in evolution, but their contributions to adaptation have never been considered in a conservation context across the range of a species. The Montezuma quail (Cyrtonyx montezumae) is a ground-dwelling bird inhabiting arid and montane habitats from southern Mexico to the southwestern United States, and it provides an opportunity to address this gap as habitat degradation, fragmentation, and climate flux threaten isolated populations. We sampled Montezuma quail across most of their geographic range, constructed a species-wide pangenome, and integrated the species' genomic diversity with phenotypic and environmental data in a landscape-level assessment of adaptation and conservation. We identified genomic and environmental signatures of local adaptation driven primarily by winter climate and secondarily by climate variability. Patterns of adaptive variation, population structure, and genomic diversity support a historical range expansion in a ring-like fashion consistent with the central-marginal hypothesis and glacial refugia theory, whereby diversity was greatest in the core south of the species' range and reduced in the peripheral north. Genomic offset analyses and forward-time simulations consistently indicate that isolated Central Texas populations are particularly vulnerable under multiple projected climate scenarios, and that potential translocations from populations with a similar adaptive profile may slow genomic erosion while reducing the risk of genetic swamping. Our results highlight the importance of structural variation in shaping adaptive potential and suggest that proactive genetic rescue could alleviate climate-associated risk in fragmented peripheral populations of this secretive bird.

</details>

## Epidemiology

### [Changing spatiotemporal patterns in 20 years of Japanese encephalitis in Sabah, Malaysian Borneo](https://www.medrxiv.org/content/10.64898/2026.12.04.26369686v1)
*Le Breton, C.; Manah, A. M.; John, J. L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369686 v1 · relevance 0.15

- **In one sentence**: A retrospective study of 71 confirmed Japanese encephalitis cases in Sabah, Malaysian Borneo (2005 onward, 34 from 2019–2025), using a Bayesian point-process model to test spatial, temporal and ecological risk patterns.
- **In plain words**: Japanese encephalitis is a serious brain infection spread by mosquitoes. This paper looks at two decades of confirmed cases in the Malaysian state of Sabah on the island of Borneo, to see where and when cases happen and what environmental features go with them. The authors report that cases have risen over the period, have spread inland, and are linked to nearness to freshwater, while most cases are still in children.
- **Why it matters**: The text reports a long-term rise in cases and a geographic spread, which matters for public health planning in a region where the virus circulates. The link to freshwater habitats suggests a possible environmental driver, but the text itself says further studies are needed to identify the actual causes of transmission.
- **Background needed**: - Japanese encephalitis virus (JEV): a flavivirus, the same broad virus family as dengue and Zika, carried by mosquitoes.
- Infection can cause severe swelling of the brain (encephalitis); many infections are mild or unnoticed.
- Seroprevalence: the share of people with antibodies showing past infection.
- Genotypes: genetic variants of the virus; all five are reported to circulate in Malaysia.
- Retrospective observational study: looks back at existing records rather than running a trial.
- Point-process model: a statistical method that treats each case as an event placed in space and time, to estimate where and when events cluster.
- Bayesian model: a statistical approach that combines prior assumptions with data and reports uncertainty as credible intervals (CrI).
- Relative risk (RR) and 95% confidence interval (CI): how much more likely a group is to be affected compared with a reference group, and the range of plausible values.
- Intensity: the rate of cases per unit of area and time in the model. · level: research-level

<details><summary>Original abstract</summary>

Japanese Encephalitis Virus (JEV) is a vector-borne flavivirus that causes severe viral encephalitis across South-east Asia. Despite co-circulation of all five genotypes in Malaysia, uncertainty surrounding human seroprevalence and its spatiotemporal association with epidemiological risk factors provides significant knowledge gaps. In Sabah, Malaysian Borneo, transmission cycles are poorly understood as long-term spatiotemporal patterns have not yet been formally evaluated. Here we complete the second known retrospective observational study of confirmed JEV cases from Sabah, Borneo using novel population surveillance data from 2019 - 2025 (n = 34), as part of a broader dataset of cases from 2005 onwards ({Sigma}n = 71), to complete the first evaluation of spatiotemporal patterns and ecological risk factors of cases using a Bayesian point-process model. We observe a significant increase in JE intensity across the 20-year total study period, represented by a 12.9% annual increase in intensity, accompanied by a geographical expansion in transmission with significant elevation in risk inland, associated with freshwater habitats, with intensity decreasing by 32.0% for every kilometre in distance from freshwater ({beta} =-0.386 km-1, 95% CrI: -0.634, -0.158). Whilst cases remain predominantly paediatric (70.4 % age < 15 years; n = 50) with elevated risk in children aged between 5 - 9 years ([male] RR = 6.87, 95% CI: 2.86, 16.5; [female] RR = 8.91, 95% CI: 4.00 - 19.8), the paediatric skew has reduced since 2019 (61.8%, n = 21) . These findings suggest clear spatial patterns of JEV risk and associations with demographic and ecological factors, but further studies are needed to understand drivers of JEV transmission in Sabah, Borneo.

</details>

### [Prenatal Exposure to Ambient Fine Particulate Matter and Antibiotic Dispensing for Infant Respiratory Infections: A National Birth Cohort Study](https://www.medrxiv.org/content/10.64898/2026.12.04.26369666v1)
*Akaraci, S.; Riccio, M.; Rammah, A. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369666 v1 · relevance 0.09

- **In one sentence**: A national Scottish birth cohort of 524,710 singleton births (2009–2018) reports that higher prenatal PM2.5 exposure, assigned by maternal postcode, was associated with more amoxicillin and phenoxymethylpenicillin dispensing in the first year of life.
- **In plain words**: This study asks whether breathing dirtier air while pregnant is linked to babies being given antibiotics in their first year. The researchers linked Scottish health records with air pollution estimates for each mother's home area, covering every single-birth child born in Scotland from 2009 to 2018. They found that a larger pollution level during pregnancy was associated with somewhat more antibiotic prescriptions for two common antibiotics.
- **Why it matters**: Antibiotic overuse in early life is a public health concern, and this links a common environmental exposure to that use. The text reports associations only, so it does not show that pollution causes the extra prescriptions; the effects are modest (about 11–19% per interquartile-range increase).
- **Background needed**: - PM2.5: tiny airborne particles (2.5 micrometres or less across) from traffic, industry and smoke, small enough to reach deep into the lungs.
- Prenatal exposure: pollution levels experienced during pregnancy.
- Postcode-level assignment: each mother is given the average pollution estimate for her home postcode, not measured personally.
- Amoxicillin and phenoxymethylpenicillin: common penicillin-type antibiotics.
- Odds ratio (aOR) and incidence rate ratio (aIRR): adjusted measures of how much more likely or how much more frequent dispensing is per step up in exposure; values above 1 mean more.
- IQR (interquartile range): the spread of the middle half of the exposure values, used as a standard step size.
- Observational cohort: records are followed over time, so confounding by other factors (e.g., deprivation, smoking) cannot be ruled out entirely. · level: intermediate

<details><summary>Original abstract</summary>

Background: Prenatal exposure to air pollution may influence respiratory health and consequent antibiotic use in infancy. Therefore, we investigated the association between prenatal fine particulate matter (PM2.) exposure and antibiotic dispensing during the first year of life. Methods: We constructed a population-based cohort through linkage of administrative health and environmental datasets, including all singleton children born in Scotland between 2009-2018. Annual mean PM2.5 levels were assigned to the maternal postcode at delivery and weighted by the number of pregnancy months falling within each year. Logistic and negative binomial regression models were used to estimate associations of exposure with amoxicillin and phenoxymethylpenicillin dispensing. Results: The final analytical cohort comprised 524,710 births. Per 1-IQR increase in PM2., the aORs and aIRRs were 1.13 (95% CI: 1.12-1.14) and 1.11 (95% CI: 1.10-1.12) for amoxicillin, and 1.17 (95% CI: 1.13-1.21) and 1.19 (95% CI: 1.14-1.23) for phenoxymethylpenicillin, respectively. Conclusions: We found that prenatal PM2. exposure was associated with increased dispensing of both antibiotics, underscoring the benefits of reducing PM2. exposure for limiting antibiotic use in early life, as well as for promoting respiratory health.

</details>

## Infectious diseases

### [Synchronized Return of Respiratory Virus Seasonality Across Four Climatically Distinct U.S. Military Communities, 2022 to 2026](https://www.medrxiv.org/content/10.64898/2026.12.04.26369700v1)
*MacArthur, J. l.; Dombach, J. L.; Min, M. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.04.26369700 v1 · relevance 0.06

- **In one sentence**: A retrospective analysis of 319,754 molecular respiratory tests from four U.S. Army medical centers (March 2022 to February 2026) examines whether seasonal patterns of RSV, influenza A, SARS-CoV-2 and rhinovirus/enterovirus have returned in step across climatically different sites.
- **In plain words**: After COVID-19 disrupted the usual yearly timing of colds, flu and other respiratory viruses, this study asks whether those patterns have settled back in different climates. Using lab test results from four U.S. Army medical centers in Hawaii, Washington, Texas and North Carolina, the authors tracked how often each virus was detected month by month from 2022 to 2026. They report that the sites moved together in timing, while RSV was still shifting back toward its earlier winter peak.
- **Why it matters**: Knowing whether respiratory virus seasons have normalized helps hospitals plan staffing and testing, and the comparison across very different climates, including tropical Honolulu, is the study's main point. The text does not show how far these patterns would generalize beyond military medical centers, so that remains open.
- **Background needed**: - Positivity: the share of tests that come back positive for a given virus in a given month.
- RSV (respiratory syncytial virus): a common virus that causes colds in most people but can be serious in infants and young children.
- Influenza A: a major type of flu virus.
- SARS-CoV-2: the virus that causes COVID-19.
- Rhinovirus/enterovirus: common cold-causing viruses.
- Seasonality: the regular yearly rise and fall of a disease.
- Correlation (r): a number from -1 to 1 showing how closely two patterns move together; higher means more closely.
- Coinfection: when a person has two or more viruses at the same time.
- Molecular test: a lab test that detects viral genetic material, such as PCR.
- Retrospective study: an analysis of records already collected, not a new trial. · level: intermediate

<details><summary>Original abstract</summary>

The COVID-19 pandemic disrupted the seasonality of respiratory viruses, and it is unclear whether pre-pandemic patterns have returned uniformly across climates. We analyzed 319,754 molecular respiratory tests from four U.S. Army medical centers in Hawaii, Washington, Texas and North Carolina (March 2022 to February 2026) and calculated monthly positivity for each pathogen among tests that reported it. Respiratory syncytial virus (RSV) positivity peaked in October 2022 at all four sites, then shifted later, reaching December by 2024-25 and December to February in 2025-26. Influenza A peaked in November 2022 and in December or January thereafter. SARS-CoV-2 peaked each summer, in July or August, at 24% to 28% positivity. Monthly positivity was correlated across all sites for SARS-CoV-2 (r = 0.63-0.94), influenza A (r = 0.61-0.86) and RSV (r = 0.69-0.92), including tropical Honolulu, but less so for rhinovirus/enterovirus (r = 0.29-0.59), which peaked each September. Influenza A peaked in the same month in all age groups in three of four seasons, whereas after 2022 RSV peaked in children aged 5 years or younger 1 to 2 months before adults. Influenza A positivity was higher in colder, drier months and rhinovirus/enterovirus positivity when schools were in session; air arrivals were not associated with higher positivity. Coinfections were found in 18.2% of syndromic panels from children aged 5 years or younger and varied little by season, but the viruses involved followed the seasons. Respiratory virus seasonality has returned in step across climatically distinct communities, with RSV timing still moving back toward its pre-pandemic winter peak.

</details>

### [Discovery of Cell-Intrinsic Regulators of Epstein-Barr Virus Infection via Targeted CRISPR Screening](https://www.medrxiv.org/content/10.64898/2026.12.03.26368792v1)
*Reinoso-Vizcaino, N. M.; Lim, J. Q.; Grabowski, J. C. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.03.26368792 v1 · relevance 0.04

- **In one sentence**: A targeted Cas9-ribonucleoprotein CRISPR screen in primary human B cells identifies host genes that promote or restrict Epstein-Barr virus-driven B-cell outgrowth, and links free ISG15 with USP18 to control of type I interferon signaling and EBV susceptibility.
- **In plain words**: Epstein-Barr virus (EBV) is a very common virus that infects a type of immune cell called B cells and is linked to several cancers and, more recently, multiple sclerosis. The researchers used gene-editing to switch off many human genes one at a time in B cells and watched which edits changed how strongly the virus made those cells multiply. They found 11 genes that help the virus and 35 that hold it back, and reported that a small protein tag called ISG15 helps the virus early on.
- **Why it matters**: The work points to how a cell's own defenses, rather than only the immune system as a whole, shape whether EBV takes hold. The report also describes rare inherited variants in the UBA7 gene in patients with severe EBV-associated disease, which suggests a possible link to human risk, though the text does not establish how common or strong this effect is.
- **Background needed**: - EBV is a herpesvirus that infects most adults and can transform B cells so they keep dividing.
- CRISPR is a gene-editing tool; a Cas9 ribonucleoprotein is a ready-made form of the editing machinery used in screens.
- A screen tests many gene knockouts at once to see which ones change an outcome.
- Type I interferons are signaling proteins that alert cells to viruses; ISG15 is a small protein that gets attached to other proteins in response to interferon, and free (unattached) ISG15 can act differently.
- USP18 is an enzyme that removes ISG15 tags and dampens interferon signaling.
- UBA7 is the enzyme that starts the process of attaching ISG15 to other proteins.
- Inborn errors of immunity are inherited gene variants that weaken immune defenses. · level: research-level

<details><summary>Original abstract</summary>

Epstein-Barr Virus (EBV) is a ubiquitous B-lymphotropic human herpesvirus linked to numerous malignancies and, more recently, multiple sclerosis. Human genetic variation leading to inborn errors of immunity has explained cell-extrinsic control of EBV infection in vivo. However, cell-intrinsic control of EBV remains incompletely understood. Here, employing a Cas9-ribonucleoprotein-based screen in primary B cells, we identified 11 new host factors that promote and 35 that restrict EBV-driven outgrowth. Restriction factors included BCR signaling regulators such as the phosphatases DUSP2 and PTEN that limit transformation. Notably, the ubiquitin-like modifier ISG15 was critical for early EBV-driven B-cell outgrowth. Mechanistically, free, unconjugated ISG15 together with USP18 suppresses type I IFN signaling amplification, determining EBV susceptibility. Finally, we identified rare, deleterious germ-line variants in UBA7, the ISG15 E1 enzyme, in patients with severe EBV-associated diseases, suggesting that ISG15 homeostasis may represent a risk factor for inadequate EBV control.

</details>

## Public and global health

### [Evaluating the cost-effectiveness of CarePak, a co-packaging solution for self-monitoring of blood glucose, for people living with diabetes in Tanzania](https://www.medrxiv.org/content/10.64898/2026.12.04.26369698v1)
*Mvundura, M.; Wood, S.; Robi, G. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.04.26369698 v1 · relevance 0.10

- **In one sentence**: A model-based cost-effectiveness analysis of CarePak, a co-packaged set of blood glucose self-testing supplies, for people with type 1 and type 2 diabetes in Tanzania, using pilot trial glucose data and disability-adjusted life years averted as the outcome.
- **In plain words**: People with diabetes in low- and middle-income countries often cannot get reliable supplies for checking their own blood sugar. CarePak is a bundle of those supplies meant to make access steady, and this study asks whether it is good value for money in Tanzania. The authors combined glucose results from a small pilot trial with cost data and published health models, and found it looked cost-effective for people with type 1 diabetes but not for those with type 2 diabetes.
- **Why it matters**: It gives a concrete, cost-based argument for including self-monitoring supplies in publicly funded health benefit packages in a resource-limited setting. Its conclusions depend heavily on modelled estimates and on the price of CarePak, so they are best read as a projection rather than a measured outcome.
- **Background needed**: - Type 1 diabetes: an autoimmune condition where the body makes little or no insulin; type 2: insulin resistance, often managed with lifestyle changes or tablets.
- Self-monitoring of blood glucose: a person checks their own blood sugar with a meter and test strips to guide treatment.
- Co-packaging: supplies bundled together and delivered as one package to ensure steady access.
- Health impact model: a simulation that estimates how better blood sugar control lowers future risk of complications.
- Disability-adjusted life year (DALY): one lost year of healthy life, counting both early death and disability.
- Incremental cost per DALY averted: extra cost divided by health gained, compared against a threshold tied to national income per person (here, multiples of Tanzania's GDP per capita).
- Sensitivity analysis: testing how results change when key assumptions change.
- Health system perspective: counts costs to the health system only, not to patients. · level: research-level

<details><summary>Original abstract</summary>

People living with type 1 or type 2 diabetes mellitus in low- and middle-income countries have limited access to supplies for self-monitoring of blood glucose. A co-packaging solution called CarePak was developed to provide consistent access to these supplies. We evaluated the cost-effectiveness of CarePak using data from Tanzania. We leveraged health impact models to predict risk reductions for diabetes-related complications from improved glucose levels due to self-monitoring of blood glucose with CarePak versus no CarePak. Data on glucose levels were obtained from a health impact trial conducted as part of the CarePak pilot in Tanzania. The health impact estimates were combined with costing data from the pilot and data from the literature. We evaluated various CarePak pricing, including study procurement prices. The cost-effectiveness analysis was done from a health system perspective, with a one-year time horizon and 2024 as the reference year. We calculated the incremental cost per disability-adjusted life year averted. Sensitivity analyses were done to evaluate the impact of changes in inputs on the model outputs. Cost-effectiveness thresholds were based on increments of the Tanzania per capita gross domestic product in 2024. Our analysis found that among CarePak users with type 1 diabetes mellitus, the incremental cost per disability-adjusted life year averted was US$558, making it cost-effective at study procurement prices. Among those with type 2 diabetes mellitus, the cost per disability-adjusted life year averted was US$5,886, making it not cost-effective. Sensitivity analyses showed that the cost of CarePak had the largest impact on the results. Co-packaging solutions such as CarePak can be a cost-effective solution for people with type 1 diabetes mellitus. This evidence can inform the inclusion of such interventions in health benefit packages.

</details>

### [Multidimensional health disparities by insurance status among adults in post-conflict Liberia: a cross-sectional study across four counties](https://www.medrxiv.org/content/10.64898/2026.12.04.26369656v1)
*OMISORE, O.; Wollor, B.; Agala, V. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.04.26369656 v1 · relevance 0.08

- **In one sentence**: A cross-sectional survey of 542 adults in four Liberian counties compares health, disability, pain, wellbeing and social participation between people with and without National Health Insurance coverage, reporting large associations that the design cannot prove are causal.
- **In plain words**: Liberia is rolling out a national health insurance scheme after years of civil war, and many people still pay for care out of their own pockets. This study surveyed 271 insured and 271 uninsured adults in four counties and compared how they rated their health, pain, daily functioning, wellbeing and social participation. Uninsured adults reported worse results on every measure, and about half of them scored in the range that screening tools flag for low wellbeing, while no insured adult did.
- **Why it matters**: The study adds survey evidence from a post-conflict country on how insurance coverage relates to health beyond disease diagnoses, which is relevant to designing health financing schemes in similar settings. The authors say the design is cross-sectional, so it shows association only, and the sampling was purposive (not random), which limits how far the results generalize.
- **Background needed**: - National Health Insurance (NHI): a government scheme that pays some or all of a person's health costs, so users pay less out of pocket.
- Cross-sectional study: a survey taken at one point in time; it can show that two things go together but not which causes which.
- Purposive sampling: participants chosen deliberately by researchers (here, through health facilities and community sites), not drawn at random from the population.
- PROMIS and WHODAS 2.0: standardized questionnaires measuring general health, pain and disability in daily life.
- WHO-5: a five-item wellbeing questionnaire; a low score below a cut-off suggests possible depression and warrants further assessment.
- Effect size (d, V): a standardized measure of how far apart two groups are. Values around 0.8 are usually called large; the reported d of 3.39 is extraordinarily large for population research, which the authors themselves note and which may partly reflect measurement or sampling choices.
- Adjusted regression: a statistical method that accounts for age, sex, education, employment and county so that these factors are not the explanation. · level: intermediate

<details><summary>Original abstract</summary>

Liberia is implementing a National Health Insurance (NHI) scheme amid a post-conflict reconstruction context characterized by high out-of-pocket expenditure, constrained health-system capacity, and substantial geographic inequality. Empirical evidence on how insurance coverage relates to multidimensional health outcomes in such settings remains limited. This study quantified disparities between insured and uninsured adults across four counties representing Liberia's geographic diversity. A cross-sectional survey was conducted in May 2026 in Montserrado, Margibi, Nimba, and Grand Gedeh counties. Adults aged [&ge;]18 years (n=542; 271 insured, 271 uninsured) were enrolled through stratified purposive sampling at health facilities and community sites. Outcomes were measured with the Patient-Reported Outcomes Measurement Information System (PROMIS) Global Health Scale v1.2 (general health, quality of life, pain), the World Health Organization Disability Assessment Schedule (WHODAS) 2.0 12-item version, and the World Health Organization-Five (WHO-5) Well-Being Index. Social health was measured with the WHODAS 2.0 social items and community-meeting attendance. Groups were compared using t-tests, chi-square tests, and regression models adjusted for age, sex, education, employment, and county. Compared with insured adults, uninsured adults reported more severe pain (PROMIS, d=0.81), greater difficulty on WHODAS 2.0 functioning and social items (d=1.34 to 1.65) and markedly lower wellbeing (WHO-5, d=3.39); 48.0% of uninsured adults, and no insured adult, scored below the WHO-5 screening cut-off. Community-meeting non-attendance was more common among the uninsured (V=0.42). All these differences were statistically significant (p<0.001) and essentially unchanged after adjustment for socio-demographic factors and county. Insurance non-coverage is associated with profound, geographically pervasive multidimensional health disadvantage in post-conflict Liberia. The disparities were unusually large for population health research (WHODAS item-level d=1.34 to 1.65; wellbeing d=3.39); the cross-sectional design cannot establish causation. Findings support inclusive NHI design (informal-sector enrollment pathways; integrated mental-health benefits) and prioritization of Nimba and other geographically disadvantaged counties.

</details>

## Psychiatry and neurology

### [Oral Anticoagulant With or Without Antiplatelet Therapy by Cerebrovascular Stenosis: ATIS-NVAF Trial Subgroup Analysis](https://www.medrxiv.org/content/10.64898/2026.12.04.26369722v1)
*Sawamura, S.; Shirakawa, M.; Uchida, K. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.04.26369722 v1 · relevance 0.12

- **In one sentence**: A prespecified subgroup analysis of the ATIS-NVAF trial finds that narrowed carotid or intracranial arteries did not significantly change the effect of adding antiplatelet drugs to anticoagulants in patients with ischemic stroke and atrial fibrillation.
- **In plain words**: This study looks at people who have had a stroke caused by a clot, who also have an irregular heartbeat (atrial fibrillation) and hardened, narrowed arteries. Doctors often wonder whether adding a second, clot-preventing drug (an antiplatelet) to a blood thinner (an anticoagulant) helps more in patients whose neck or brain arteries are narrowed. Using 316 patients from one trial, the researchers found that narrowing did not change whether the extra drug reduced new strokes, and the extra drug was linked to more bleeding in the narrowed-artery group.
- **Why it matters**: Choosing between blood thinners alone and blood thinners plus a second drug is a common, practical decision after a stroke, and this trial suggests artery narrowing alone is not a good reason to add the second drug. The conclusions rest on a small subgroup of one trial, and the confidence intervals are wide, so the findings are suggestive rather than definitive.
- **Background needed**: - Ischemic stroke: a stroke caused by a blocked blood vessel, often by a clot.
- Atrial fibrillation: an irregular heartbeat that can let clots form in the heart and travel to the brain.
- Anticoagulants (oral anticoagulants): blood thinners that slow clotting.
- Antiplatelet drugs: medicines that make blood cells (platelets) less sticky, reducing clot formation in arteries.
- Carotid or intracranial stenosis: narrowing of the main neck arteries or arteries inside the brain.
- Subgroup analysis: a look at one slice of a larger trial; such results are more prone to chance than the main findings.
- Hazard ratio (HR): a comparison of event rates over time; below 1 means fewer events in the treated group, above 1 means more.
- Interaction P value: tests whether the effect of treatment differs between subgroups; here it was not significant. · level: research-level

<details><summary>Original abstract</summary>

Background: In patients with ischemic stroke, nonvalvular atrial fibrillation, and atherosclerotic cardiovascular disease, the presence of carotid or intracranial artery stenosis may suggest a role for adding antiplatelet therapy to oral anticoagulants (OACs). We examined whether cerebrovascular stenosis (CVS) modifies the effect of combination therapy compared with OAC monotherapy. Methods: The 316 patients from the Antithrombotic Therapy in Ischemic Stroke Patients with Nonvalvular Atrial Fibrillation and Atherothrombosis (ATIS-NVAF) trial were stratified by CVS status (+, n = 162; -, n = 154). Outcomes within each stratum were compared between combination therapy (OACs plus antiplatelet agents) and OAC monotherapy. The primary outcome was recurrent ischemic stroke; secondary outcomes included major and clinically relevant nonmajor bleeding, intracranial hemorrhage, and all-cause mortality. Results: In the CVS (+) stratum, combination therapy was not associated with a reduction in recurrent ischemic stroke (adjusted hazard ratio [HR], 1.04; 95% confidence interval [CI], 0.39-2.78; P = 0.94) but was associated with an increased bleeding risk (adjusted HR, 3.82; 95% CI, 1.37-10.6; P = 0.01). In the CVS (-) stratum, no significant difference was observed in stroke recurrence (adjusted HR, 0.42; 95% CI, 0.13-1.41; P = 0.16) or bleeding (adjusted HR, 1.61; 95% CI, 0.64-4.05; P = 0.31). No significant interaction was detected between CVS status and treatment effect for either outcome (P for interaction = 0.27 for both). The number of intracranial hemorrhage events was small in both strata. All-cause mortality did not differ between the treatment groups within each stratum. Conclusions: In this prespecified subgroup analysis of the ATIS-NVAF trial, CVS did not significantly modify the effect of combination therapy on recurrent ischemic stroke or bleeding. These findings do not support the routine addition of antiplatelet therapy to OAC on the basis of CVS alone.

</details>

### [Loneliness and White Matter Hyperintensity Burden in Older Adults: An Ancillary Study of the ACE Trial](https://www.medrxiv.org/content/10.64898/2026.12.03.26369605v1)
*Chi, Y.; Mizuno, A.; Li, J. et al.* · `psychiatry and clinical psychology` · medRxiv doi:10.64898/2026.12.03.26369605 v1 · relevance 0.06

- **In one sentence**: In 110 older adults without dementia, higher self-reported loneliness was associated with greater white matter hyperintensity volume (a marker of cerebral small vessel disease) but not with aortic stiffness, with the link seen in males but not females, though the sex difference was not statistically significant.
- **In plain words**: This study asks whether feeling lonely is linked to changes in the brain's small blood vessels, or to stiffer major arteries, in people over about 70 who do not have dementia. Researchers measured loneliness with a standard questionnaire and used brain MRI scans to estimate white matter hyperintensities, which are bright spots that show up in scans when small vessels are damaged. They found that lonelier participants had more of these spots, while loneliness was not clearly tied to arterial stiffness.
- **Why it matters**: Loneliness is a possibly changeable factor, so if it contributes to brain small vessel damage, it could be a target for intervention. The paper is cross-sectional, so it shows an association rather than cause, and the sex-specific result is not a confirmed difference.
- **Background needed**: - White matter hyperintensities (WMH): bright patches on brain MRI scans, linked to damage in tiny blood vessels deep in the brain.
- Cerebral small vessel disease (SVD): gradual damage to the brain's smallest blood vessels, a common contributor to brain aging and dementia risk.
- Pulse wave velocity (cfPWV): a measure of how fast a pressure wave travels along the aorta; faster means stiffer arteries.
- Ancillary study: a secondary analysis using data collected for a larger trial (here, the ACE trial).
- Linear regression with adjustment: a statistical method that estimates an association while accounting for other factors such as age, sex, blood pressure, and diabetes.
- Beta and 95% confidence interval: beta is the size of the estimated effect; the interval shows the range of plausible values.
- Cross-sectional design: data collected at one point in time, so cause and effect cannot be established.
- APOE ε4: a gene variant linked to higher Alzheimer's risk. · level: research-level

<details><summary>Original abstract</summary>

Loneliness is a potentially modifiable psychosocial risk factor for brain aging in late life. White matter hyperintensities (WMH) reflect cerebral small vessel disease (SVD), whereas carotid-femoral pulse wave velocity (cfPWV) reflects aortic stiffness. In this study, we investigated whether loneliness is associated with SVD, aortic stiffness, or both in older adults without dementia. We studied 110 participants (mean age 71.1, {+/-} 4.7 years, 52% male) from the Sex, Equol, and Risk of Alzheimer's study. Loneliness was assessed with the UCLA Loneliness Scale Version 3. WMH volume was quantified from T2-weighted FLAIR images using a transformer-based U-Net model, normalized to intracranial volume, and natural log-transformed; cfPWV was measured with the SphygmoCor XCEL system. Multivariable linear regression related loneliness to each outcome, adjusting for age, sex, race, BMI, education, hyperlipidemia, hypertension, diabetes, and APOE {epsilon}4 status. Higher loneliness was associated with greater WMH volume ({beta} = 0.027, 95% CI [0.004, 0.050], P = 0.021), and this persisted under full adjustment ({beta} = 0.029, 95% CI [0.006, 0.051], P = 0.012). Loneliness was not associated with cfPWV (adjusted {beta} = -0.028, 95% CI [-0.060, 0.005], P = 0.093). Sex-stratified analyses showed a significant association in males ({beta} = 0.052, P < 0.001) but not females ({beta} = 0.002, P = 0.939). The sex-by-loneliness interaction was not significant (P = 0.170). Loneliness was associated with WMH, identifying loneliness as a potential modifiable risk factor for cerebral small vessel disease. Longitudinal and interventional studies are warranted to determine whether reducing loneliness mitigates WMH progression.

</details>

## Oncology

### [Validation of the CARG chemotherapy toxicity tool in a Dutch multicenter cohort of older patients with cancer](https://www.medrxiv.org/content/10.64898/2026.12.02.26369469v1)
*van der Plas-Krijgsman, W. G.; Wolbink, J. N.; van Holstein, Y. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.02.26369469 v1 · relevance 0.03

- **In one sentence**: External validation in 154 Dutch patients aged 70+ with solid tumors found the US-developed CARG tool showed limited calibration and poor discrimination (AUC 0.56) for predicting grade 3-5 chemotherapy toxicity.
- **In plain words**: Older people with cancer can have serious side effects from chemotherapy, and a US-built tool, the CARG score, was designed to estimate that risk beforehand. This study tested whether the tool works in a group of older Dutch patients treated between 2015 and 2021. The tool's predicted risks did not match what was observed well, and it did not reliably separate patients who would and would not have serious side effects.
- **Why it matters**: Doctors may use such tools to decide who needs closer monitoring or dose changes, so whether a tool transfers to another country matters for care. The authors say the results question generalizability to the Dutch population and call for further external validation, and the text does not show whether the tool should be dropped.
- **Background needed**: - Chemotherapy toxicity: harmful side effects of cancer drugs; "grade 3-5" means severe to fatal, on a standard 1-5 severity scale.
- Risk prediction tool: a scoring system that turns patient features (such as age or health status) into an estimated chance of a future event.
- Validation: testing a tool on new patients, ideally from a different setting, to see if it still works.
- Calibration: whether predicted risks match observed rates (e.g., predicted 30% should mean about 30% of patients have the event).
- Discrimination: whether the tool ranks higher-risk patients above lower-risk ones; measured by the AUC, where 0.5 is no better than chance and 1.0 is perfect.
- Cohort: the group of patients studied; here 154 patients, median age 74. · level: intermediate

<details><summary>Original abstract</summary>

Background Older patients with cancer are at risk of experiencing severe chemotherapy-related toxicity. The Cancer and Aging Research Group (CARG) toxicity tool was developed in the United States to predict grade [&ge;]3 chemotoxicity in older adults. The aim of this study was to validate the CARG toxicity tool in a Dutch cohort of older patients treated with chemotherapy. Methods Patients aged [&ge;]70 years with a solid tumor and scheduled for chemotherapy were included between December 2015 and August 2021. The predicted risk of chemotoxicity was calculated using the CARG score. Occurrence of grade 3-5 toxicity was obtained from medical charts. Calibration was evaluated by comparing observed versus predicted toxicity across risk groups and composing calibration plots. Discrimination was assessed by calculating the area under the receiver-operating curve (AUC). Results 154 patients were included with a median age of 74 years (IQR 72.0-77.0). Observed grade 3-5 toxicity rates across the low-, intermediate- and high-risk categories were 42.9%, 50.0% and 55.3%, compared with predicted risks of 30%, 52% and 83%, respectively. The Calibration plot showed deviation from the ideal line. The AUC was 0.56 (95% CI 0.47-0.65). Conclusion In this Dutch cohort of older patients with cancer, the CARG toxicity tool showed limited calibration and poor discrimination, with observed toxicity rates across risk categories differing less than predicted. These findings question its generalizability to the Dutch population and warrant further external validation.

</details>

## Health informatics and medical AI

### [Generative Large Language Models for Automated Pathology Report Error Detection](https://www.medrxiv.org/content/10.64898/2026.12.04.26369682v1)
*Liu, A.; Minkowitz, J.; Carabano, M. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.04.26369682 v1 · relevance 0.12

- **In one sentence**: Fine-tuned open large language models are compared with a fine-tuned BiomedBERT baseline for detecting four error types (laterality, interval change, negation, transcription) in surgical pathology reports, using a mix of TCGA-derived and synthetic report pairs.
- **In plain words**: Pathology reports are the written summaries doctors use to record what a lab found in a tissue sample, and mistakes in them can affect records and patient care. This study tested whether modern AI language models can automatically spot four kinds of mistakes, such as writing "left" when it should be "right" or missing a change from an earlier result. Most of the test reports were synthetic, with some based on real public cancer data, and four language models outperformed an older medical text model.
- **Why it matters**: Automatic checking of report text could help catch documentation errors before they reach patients, though the text does not show any clinical deployment or testing on real hospital error data. Because the error examples were largely synthetic and reviewed by only two experts on a subset, the results should be read as an early feasibility signal.
- **Background needed**: - Pathology report: a clinician's written findings from examining tissue, often used for cancer diagnosis.
- Large language model (LLM): an AI system trained on large amounts of text that can read and write language.
- Fine-tuning: further training a pre-trained model on a specific task with labeled examples.
- BiomedBERT: an earlier language model trained on biomedical text, used here as a comparison baseline.
- Zero-shot vs. few-shot prompting: asking a model to do a task with no examples versus with a few examples in the prompt.
- Macro F1 score: a single accuracy-style score (0 to 1) that balances precision and recall across error types, averaged equally across types.
- Cohen's kappa: a measure of how much two reviewers agree beyond chance.
- Paired bootstrap: a statistical resampling test for whether one model's score is reliably better than another's.
- TCGA: The Cancer Genome Atlas, a public database of cancer data. · level: intermediate

<details><summary>Original abstract</summary>

Errors in pathology reports can compromise clinical documentation and patient care, yet automated detection of such errors remains under explored. This study developed and evaluated a large language model (LLM)-based framework for detecting four types of pathology report errors: left/right, interval change, negation and transcription errors. We constructed a dataset of 1,322 pairs of error-free and corresponding error-containing pathology reports, comprising realistic reports derived from The Cancer Genome Atlas (TCGA) and synthetic reports generated using GPT-5.6 Luna. A surgical pathologist and a pathology fellow independently reviewed 198 synthetic error-containing reports, achieving strong inter-rater agreement (Cohen's {kappa} = 0.890); both reviewers agreed with the intended error labels for 88.9% of reports. We fine-tuned four LLMs, including Qwen-3.8-27B, Gemma-3-27B, Mistral-3.1-24B, and MedGemma-27B, and evaluated against a fine-tuned BiomedBERT baseline under zero-shot prompting. In the zero-shot evaluation, Mistral 3.1-24B achieved the highest macro F1 score (0.920), followed by Qwen-3.8-27B (0.911), MedGemma- 27B (0.889), Gemma-3-27B (0.867), and BiomedBERT (0.788). Paired bootstrap analyses demonstrated significant improvements over BiomedBERT in detecting interval change and negation errors for all LLMs, with significant improvements in left/right error detection for three models. Few-shot prompting did not consistently improve performance, highlighting the importance of evaluating prompting strategies empirically. These findings demonstrate the potential of fine-tuned LLMs to support automated pathology report error detection.

</details>

### [A Semi-Supervised Method for Cleaning Longitudinal Electronic Scale Weight Data](https://www.medrxiv.org/content/10.64898/2026.12.04.26369708v1)
*Tian, Z.; Ross, K.; Qiu, P.* · `health informatics` · medRxiv doi:10.64898/2026.12.04.26369708 v1 · relevance 0.10

- **In one sentence**: A semi-supervised method for removing contaminated or erroneous measurements from dense longitudinal connected-scale weight data, evaluated on Project STAR weight-maintenance trial data against several standard cleaning alternatives.
- **In plain words**: Smart bathroom scales record weight often, but some readings are wrong: people weigh themselves oddly, devices break, or someone else steps on the scale. This paper proposes a way to sort out the bad readings so that each person's true weight pattern over time can be recovered. The authors tested it on scale data from a weight-maintenance study and report that it kept more valid readings and gave better estimates of how weight changed over time than several common cleaning methods.
- **Why it matters**: Digital health devices generate large streams of data, and the quality of cleaning them affects any conclusion drawn from them. The text reports improvements over comparison methods on one trial dataset, but it does not show how well the approach generalizes to other devices or populations.
- **Background needed**: - Longitudinal data: repeated measurements of the same people over time, such as weight logged daily.
- Connected electronic scale (e-scale): a Wi-Fi or app-linked scale that uploads readings automatically.
- Data cleaning: identifying and removing or correcting erroneous measurements before analysis.
- Semi-supervised method: a technique that uses a small amount of labeled (checked) data together with a larger amount of unlabeled data.
- Trajectory estimation: estimating an individual's underlying pattern of change over time, here weight.
- Project STAR: a weight-maintenance trial whose scale data were used as the test case. · level: research-level

<details><summary>Original abstract</summary>

Dense longitudinal data streams from digital health devices provide rich information on individual trajectories, but they are often contaminated by measurement error and contaminating data sources. In connected electronic scale (e-scale) weight data, such contamination may arise from nonstandard weighing behaviors, device malfunctions, or measurements contributed by non-study individuals, leading to biased trajectory estimation. We propose a semi-supervised data-cleaning approach to recover underlying trajectories from observed longitudinal data. Using e-scale weight data from the Project STAR weight maintenance trial, we demonstrate that the proposed method improves the retention of valid observations and enhances subsequent longitudinal model estimation, compared with several representative data-cleaning alternatives.

</details>

## Econometrics and applied economics

### [Semiparametrically Efficient Difference-in-Differences Estimation with Multiple Time Points under Right Censoring](https://arxiv.org/abs/2612.07557)
*Emilie Wessel, Frank Eriksson, Helene Charlotte Wiese Rytgaard* · `stat.ME` · arXiv:2612.07557v1 · relevance 0.10

- **In one sentence**: The paper extends multi-period, staggered-adoption difference-in-differences (following Callaway and Sant'Anna 2021) to handle right-censored outcomes under sequential missingness at random, deriving identification results, efficient influence functions, and estimators under a nonparametric model.
- **In plain words**: Difference-in-differences is a common way to estimate the effect of a policy by comparing how outcomes changed over time for groups that were and were not affected. This paper handles a practical problem: when the time scale chosen is something like time since a starting event, people have different amounts of follow-up, so some observations are cut off partway (right-censored). The authors develop methods that account for this cutoff and show that the meaning of the summary effect depends on which time scale is used.
- **Why it matters**: Difference-in-differences is widely used for policy evaluation, and the paper argues that the choice of time scale affects both the assumptions and the target quantity, so it matters for applied researchers. The text does not report empirical results, so its practical impact is not shown here.
- **Background needed**: - Difference-in-differences (DiD): compares the change in outcomes over time between a treated group and an untreated comparison group to estimate a causal effect.
- Staggered adoption: different units start treatment at different times.
- Group-time average treatment effect: the average effect for a group that starts treatment at a given time, measured at a given later time (Callaway and Sant'Anna 2021).
- Time scale: the clock used to measure time (calendar time versus time since an event such as diagnosis); the choice changes what is compared.
- Right-censoring: outcomes are only partly observed because follow-up ends before the event of interest or before the study ends.
- Missingness at random: missing data can be accounted for using observed information.
- Efficient influence function: a tool for deriving the most precise (semiparametrically efficient) estimators in flexible models. · level: research-level

<details><summary>Original abstract</summary>

In this article, we provide Difference-in-Differences (DiD) methods that accommodate right-censoring under sequential missingness at random. We provide identification, efficient influence functions, and estimators under a nonparametric model, enabling valid inference. This contribution is important because DiD is a widely used causal inference design for evaluating policy interventions, and recent advances -- most notably by Callaway and Sant'Anna (2021) -- extend the classical two-period DiD to settings with multiple time periods and staggered treatment adoption, targeting group-time average treatment effects and aggregations to summarize or highlight treatment effect heterogeneity. In applied work, the choice of time scale is central: we clarify how the interpretation of aggregated estimands depends on the chosen time scale, highlighting that both identification assumptions and target parameters are inherently time-scale dependent. In many applications, scientifically appropriate time scales imply unequal follow-up lengths across units and thus induce right-censoring. By addressing right-censoring within the DiD framework, our methods allow researchers to choose time scales that better align with their scientific questions and underlying confounding structure.

</details>

### [A Scenario-Based Comparative Analysis of Forecasting Methods for Multivariate Time Series](https://arxiv.org/abs/2612.07826)
*Matteo Vezzoli, Matteo Farn\`e* · `stat.ME` · arXiv:2612.07826v1 · relevance 0.07

- **In one sentence**: A simulation-plus-empirical comparison of VAR, tree ensembles, support vector regression and LSTM networks for multivariate forecasting, judged by MSE and SMAPE across five synthetic scenarios and seven Italian monthly macro indicators.
- **In plain words**: This paper asks which forecasting tool works best when predicting several economic indicators over time at once. The authors tested a classic statistical model against machine learning and deep learning methods, first on computer-generated data with known patterns and then on seven monthly Italian economic series. They report that the classic model does well on simple, steady data, while a type of neural network called LSTM is most accurate when patterns are nonlinear, cyclical or volatile, including through the COVID-19 drop and rebound.
- **Why it matters**: Forecasts of production, orders and leading indicators matter to policymakers and businesses, and the paper gives a structured side-by-side comparison rather than a single winner. The text does not show how far the empirical LSTM advantage generalises beyond these seven series and one country, so the findings should be read as specific to this setup.
- **Background needed**: - Multivariate time series: several quantities measured over time that influence each other, such as production and orders.
- VAR (vector autoregression): a classic econometric model that predicts each series from past values of all series, assuming roughly linear relationships.
- Machine learning ensembles: many simple decision trees combined (Random Forest, XGBoost, LightGBM, CatBoost, Bagging).
- Support Vector Regression: a method that fits a curve with a chosen "kernel" shape (linear, polynomial, radial).
- LSTM: a neural network designed to remember patterns across sequences of past values.
- MSE (mean squared error) penalises large errors; SMAPE is a percentage-based error measure that treats over- and under-prediction more evenly.
- Simulation scenarios: artificial datasets built with known rules, used to see which method suits which kind of behaviour. · level: intermediate

<details><summary>Original abstract</summary>

This study presents a comprehensive comparison of econometric, machine learning and deep learning models for multivariate time series forecasting. A unified evaluation framework is developed, combining five controlled simulation scenarios, including stationary dynamics, seasonal components, outlier contamination, higher-order dependence and heteroskedastic volatility, with an empirical application to seven monthly Italian macroeconomic indicators. The benchmark Vector Autoregression (VAR) is compared with ensemble tree methods (Bagging, Random Forest, XGBoost, LightGBM, CatBoost), Support Vector Regression with linear, polynomial and radial kernels, and Long Short-Term Memory (LSTM) networks. Forecast accuracy is assessed using the Mean Squared Error (MSE) and the Symmetric Mean Absolute Percentage Error (SMAPE). The results reveal a consistent hierarchy across environments. VAR performs strongly in linear and stationary settings, while boosting methods and Support Vector Regression show competitive performance in series dominated by sharp fluctuations or irregular behaviour. LSTM networks achieve the highest accuracy in scenarios characterised by nonlinear patterns, persistent cycles and time-varying volatility. In the empirical application, the LSTM provides the most accurate forecasts for the Business Production Balance, Composite Leading Indicator and Order Books series, successfully capturing both the COVID-19 contraction and the subsequent rebound. Overall, the study offers a structured framework for contrasting classical and modern forecasting tools and highlights the contexts in which deep recurrent architectures offer substantial advantages over econometric and machine learning benchmarks.

</details>

## Economic theory

### [Comment on "The Converse Envelope Theorem"](https://arxiv.org/abs/2612.06463)
*Shuo Li Liu* · `econ.TH` · arXiv:2612.06463v1 · relevance 0.05

- **In one sentence**: A comment on Sinander's "Converse Envelope Theorem" that gives counterexamples to one implication of its lemma, flags errors in the implementability proof and a strict outer Spence–Mirrlees condition definition, refutes a convergence result used in information selling, and proves a repaired envelope theorem for measurable profile paths.
- **In plain words**: This is a critical follow-up to a published economics paper about when the way an optimal choice changes can be recovered from the payoff formula (the "envelope theorem"). The author shows that one direction of a key lemma fails, using explicit counterexamples, and points out errors in related proofs and definitions. The author then offers a corrected version of the envelope theorem and a result on how an information seller's preferences behave when the prior belief is one half.
- **Why it matters**: It matters for whether results that rely on the converse envelope theorem, such as mechanism design and information-sales models, still hold as stated. The text itself does not show how widely those downstream results are affected, so that is an open question.
- **Background needed**: - Envelope theorem: a rule saying how the best achievable payoff changes when a parameter changes, without needing to recompute the best choice.
- Converse envelope theorem: going the other way, asking whether a payoff formula plus conditions implies that the choices are optimal.
- First-order condition: a calculus test (set the slope to zero) used to find optimal choices.
- Spence–Mirrlees condition: a single-crossing style assumption that makes higher types choose higher actions.
- Decision rule / profile path: a mapping from types or states to actions, here assumed measurable over a range of parameters.
- Supremum metric and payoff-equivalence classes: ways of measuring distance between functions and treating functions that give the same payoffs as one object.
- Binary information sale with prior 1/2: a seller sells information about a two-state world to a buyer who initially believes each state is equally likely. · level: research-level

<details><summary>Original abstract</summary>

Sinander's Lemma 2(ii)$\Rightarrow$(i) is false: a decision rule satisfies the outer first-order condition while the two sides of the envelope formula are $1$ and $0$. A second counterexample combines compact actions, jointly continuous payoffs, and an optimal decision rule whose deviation integrals are undefined. The stated payoff assumptions induce a supremum metric and a topology on payoff-equivalence classes. We expose errors in the implementability proof and the definition of the strict outer Spence--Mirrlees condition, and refute the convergence result used in selling information. We prove a repaired envelope theorem for measurable profile paths and continuity of preferences in binary information sales with prior $1/2$.

</details>

### [Toll and No-Toll Equilibrium in Corridor Problems with Heterogeneous Preferred Arrival Times and Endogenous Residential Location](https://arxiv.org/abs/2612.07158)
*Takara Sakai, Takashi Akamatsu, Koki Satsukawa* · `math.OC` · arXiv:2612.07158v1 · relevance 0.05

- **In one sentence**: The paper derives and compares toll and no-toll equilibria in a corridor with multiple bottlenecks, heterogeneous preferred arrival times, and endogenous residential location, using a linear program with a nested one-dimensional optimal transport problem and a queue replacement principle that links the no-toll state to the toll state under a capacity-decline condition.
- **In plain words**: The paper studies rush-hour traffic on a road corridor where people choose where to live and when to travel, and compares two situations: one where drivers pay a congestion toll and one where they do not. The authors first solve the toll case as a mathematical optimization problem, then show how the no-toll case can be built from it, provided road capacity falls off fast enough toward the upstream end. They use this to ask how spreading out people's preferred arrival times should be done differently in the two situations.
- **Why it matters**: Congestion pricing is a widely discussed policy for crowded roads, and this work offers a way to compare tolled and untolled corridors within one theory, including where people live. The proposed link between the two states is the main contribution; the text does not report empirical tests, so its practical reach is untested here.
- **Background needed**: - Bottleneck model: a road section where cars queue because arrivals exceed capacity.
- Equilibrium: a state where no commuter can lower their own cost by changing behavior.
- Toll equilibrium vs. no-toll equilibrium: with a congestion charge versus without one.
- Schedule delay cost: the cost of arriving earlier or later than one's preferred time.
- Preferred arrival times: each commuter's ideal arrival moment, which varies across people.
- Endogenous residential location: where people live is determined by the model, not fixed.
- Land rent: the price of housing, which adjusts so that locations are equally attractive.
- Optimal transport: a method for matching one distribution to another at minimum total cost.
- Linear program: an optimization problem with linear costs and constraints. · level: research-level

<details><summary>Original abstract</summary>

This study develops a framework that derives and compares the toll equilibrium (TE) state and the no-toll equilibrium (NE) state of a corridor network with multiple bottlenecks under heterogeneous preferred arrival times and endogenous residential location. The proposed approach derives both states semi-analytically, with the NE state expressed through the TE state. We first characterize the TE state by formulating the TE problem as a linear program that nests a one-dimensional optimal transport problem. We then construct the NE state from the TE state through the queue replacement principle (QRP), an equivalence between the queuing delay pattern in the NE state and the optimal toll pattern in the TE state. We prove the QRP when the capacities decrease toward the upstream end sufficiently fast relative to the slope of the schedule delay cost. Under this condition, the queuing delays, the arrival flows, the equilibrium costs, and the land rents of the NE state are recovered from the solution of the TE problem. As an application, we compare the staggering of preferred arrival times that minimizes the sum of the total commuting cost and the rescheduling cost between the TE and NE scenarios. We find that the optimal distribution of preferred arrival times differs between the two scenarios, because the presence of queues changes the effect of dispersing the demand on the total cost. By relating the TE state and the NE state, the proposed method provides a theoretical basis for comparing management policies between corridors with and without congestion pricing.

</details>

## Game theory and algorithmic economics

### [Beyond IDV: Mechanism Design for Matchdependent Valuations](https://arxiv.org/abs/2612.06678)
*Gagan Aggarwal, Aviad Rubinstein* · `cs.GT` · arXiv:2612.06678v1 · relevance 0.19

- **In one sentence**: The paper introduces Matchdependent Valuations (MDV), a model where an agent's value depends on the hidden signal of its matched partner, and studies the possibilities and limits of exact and approximate welfare-maximizing mechanisms and the Price of Anarchy of first-price auctions in this setting.
- **In plain words**: In many markets, what a buyer gets from a deal depends on who they are paired with, such as a partner's private information. This paper proposes a new model, called Matchdependent Valuations, that captures this kind of local dependence instead of assuming everyone's value depends on everyone else's private information. The authors study which goals can and cannot be reached by market rules, both exactly and approximately, and analyze how well first-price auctions perform in this setting.
- **Why it matters**: Existing models of shared information assume dependence across all participants, which may not fit bilateral markets where only the chosen partner matters. The text presents the work as a theoretical foundation for such markets; its practical reach beyond the model is not shown in the summary.
- **Background needed**: - Mechanism design: designing auction or matching rules so that participants' self-interested behavior produces a desired outcome.
- Private signal: information a participant holds that others cannot observe, which affects their valuation.
- Interdependent values: a setting where one agent's value depends on others' private information, not only their own.
- Welfare maximization: choosing the allocation that maximizes total value across participants.
- Price of Anarchy: a measure of how much efficiency is lost when participants act selfishly rather than cooperatively.
- First-price auction: a sealed-bid auction in which the winner pays their own bid.
- Exact vs. approximate: whether a rule achieves the best outcome exactly or only within some guaranteed factor. · level: research-level

<details><summary>Original abstract</summary>

Standard models of interdependent values assume that an agent's valuation depends on the private signals of all other agents globally. However, in many modern bilateral markets, interdependence is inherently local: an agent's value depends specifically on the hidden signal of the partner they are allocated with. This paper introduces a new model called Matchdependent Valuations (MDV) to address these settings. We study mechanism design in this new model, and explore the landscape of what is (im)possible for exact and approximate welfare-maximization. We also analyze the Price of Anarchy for First-Price Auctions in this setting. Our results provide a theoretical foundation for markets where your partner is as important as whether you are allocated.

</details>

### [Decentralized Q-Learning in Markov Potential Games](https://arxiv.org/abs/2612.06568)
*Onur Unlu, Eilyan Bitar, Francesca Parise* · `cs.GT` · arXiv:2612.06568v1 · relevance 0.10

- **In one sentence**: A fully decentralized Q-learning scheme for infinite-horizon discounted Markov potential games, using smoothed best responses with an exploration rate tied to an online estimate of discounted state-visitation mass, shown to converge almost surely to a set of approximate Nash equilibria, and tested on a routing game against persistent θ-greedy independent learners.
- **In plain words**: The paper studies how several players who repeatedly interact in a changing environment can each learn a good strategy using only their own payoffs, without knowing the rules or what others are doing. The authors propose a learning rule where each player keeps its own estimates of future rewards and explores more in rarely visited situations and less in frequently visited ones. They prove that the players' strategies settle, with probability one, near an approximate equilibrium where no one gains much by switching, and they test this on a traffic-routing example.
- **Why it matters**: Many multi-agent systems, such as traffic, networks, and markets, face the same problem of learning without central coordination or full knowledge of the model. The paper gives a convergence guarantee for a decentralized learning method in a class of games where a single potential function describes incentives, and the guarantee's accuracy is stated in terms of computable parameters. Its practical reach beyond the routing experiments is not established by the text.
- **Background needed**: - Markov game: several players act over time; the state changes depending on everyone's actions, and rewards depend on state and actions.
- Potential game: a single hidden score function rises whenever a player improves its own payoff, so equilibria are easier to find.
- Nash equilibrium: a set of strategies where no player can gain by changing alone; an approximate one allows a small gain.
- Q-learning: a trial-and-error method where an agent estimates the long-run value of each action in each state.
- Discounted horizon: future rewards count for less than immediate ones.
- Smoothed best response: choosing actions with probabilities that favor the best option but keep some randomness.
- Exploration (θ-greedy): occasionally trying non-best actions to gather information.
- Almost sure convergence: the process settles down with probability one over long runs. · level: research-level

<details><summary>Original abstract</summary>

We propose a fully decentralized $Q$-learning dynamic for infinite-horizon discounted Markov potential games in which agents observe the global state and their own realized payoffs, but do not know the reward functions, the transition probabilities, the potential function, or the policies and the actions of the other players. In the proposed dynamic, each player maintains a local estimate of its continuation payoff for each state and action and updates its policy through a smoothed best response. Importantly, the smoothing parameter is adjusted by using an online estimate of the aggregate discounted state-visitation mass across initial states, so that players explore more in rarely visited states while exploitation is encouraged in states that are frequently visited. We prove that the induced policy sequence converges almost surely to a set of approximate Nash equilibria of the Markov potential game, with an approximation guarantee that depends only on easily computable parameters. We illustrate the performance of the proposed learning dynamic via numerical experiments on a routing game and compare it with existing independent learning schemes based on persistent $\theta$-greedy exploration.

</details>

## Mathematical finance

### [(Convex) order restored: Gatheral conjecture in uncorrelated models](https://arxiv.org/abs/2612.07824)
*Vladimir Lucic* · `q-fin.MF` · arXiv:2612.07824v1 · relevance 0.14

- **In one sentence**: The paper proves the Gatheral conjecture (that implied volatility smiles are U-shaped in log-forward moneyness) for uncorrelated stochastic volatility models, under a shape condition on the local volatility slices, and checks this on the Heston model and a counterexample of Beiglböck, Friz and Sturm.
- **In plain words**: This paper is about option prices in financial models where the randomness in how fast prices move is unrelated to the randomness in the prices themselves. Such models are used to describe the "smile" pattern in option prices, where options far from the current price look more expensive, relative to a standard measure, than those near it. The authors show that, under mild conditions, this U-shaped pattern holds whenever a certain simple condition on the average volatility holds at almost every maturity.
- **Why it matters**: Gatheral's conjecture is a long-standing question about the shape of option price smiles, which matters for pricing and risk tools used in finance. The text does not say how broadly the result applies beyond the models it names, so its wider significance should be read cautiously.
- **Background needed**: - Implied volatility: the volatility value that, plugged into a standard option pricing formula, reproduces the market price of an option.
- Log-forward moneyness: a way of measuring how far an option's strike is from the forward price, on a logarithmic scale.
- U-shaped smile: implied volatility is lowest near the current price and rises for strikes further away on either side.
- Stochastic volatility model: a model in which volatility itself is random and changes over time.
- Uncorrelated model: the volatility randomness is independent of the randomness driving the asset price.
- Local volatility: a related model in which volatility depends only on time and current price; its slices at each maturity are the object the condition is stated on.
- Integrated variance: the total accumulated variance of the asset over time.
- Heston model: a widely used stochastic volatility model; the Feller condition is a parameter restriction that keeps its variance process strictly positive.
- Conditional expectation: the average value of a quantity given some information. · level: research-level

<details><summary>Original abstract</summary>

In this work we consider the Gatheral conjecture for uncorrelated stochastic volatility models, namely the models in which the variance process is independent of the spot Brownian motion. For these models the implied volatility is U-shaped in log-forward moneyness. Somewhat surprisingly, this is not necessarily the case for the corresponding local volatility. Under mild regularity conditions, the Gatheral conjecture holds if, at almost every maturity, the local volatility slice is U-shaped for every rescaling \(\alpha V\), \(\alpha>0\). This shape condition is equivalent to \(\E[V_t\mid I_t=i]\) being nondecreasing in integrated variance \(i\) at those maturities. We illustrate the result with the Heston model under the Feller condition and shed more light on the counterexample of Beiglb\"ock, Friz and Sturm.

</details>

### [Nonlinear range accruals under time-dependent local volatility](https://arxiv.org/abs/2612.06837)
*Andrey Itkin* · `q-fin.PR` · arXiv:2612.06837v1 · relevance 0.05

- **In one sentence**: A spectral method, using eigenfunction expansions with corrections at corridor edges, prices nonlinear range accrual notes under piecewise-constant time-dependent local volatility, with matrix-exponential time stepping and Fourier inversion.
- **In plain words**: This paper is about pricing a type of structured financial contract whose payments build up only while an underlying price stays inside a set band (a "corridor"), and where the payout can be wiped out or kept if the price hits a barrier. The authors describe a numerical method that handles this by expanding the problem in mathematical building blocks and stepping forward through time in pieces. They report that, at matched accuracy, it runs faster than two standard finite-difference solvers used in their tests.
- **Why it matters**: Fast, accurate pricing of path-dependent contracts matters for banks that must value and risk-manage many such products. The text reports only a speed comparison against two finite-difference solvers in the authors' own tests, so its wider reach beyond those tests is not shown.
- **Background needed**: - Range accrual: a note that pays interest only on days an underlying rate or price stays within a set range.
- Nonlinear payoff: the payment is not a simple proportion of accrued time; here it can be forfeited or kept after a barrier hit.
- Local volatility: a model where price fluctuation size depends on the current price and time.
- Piecewise constant: parameters are fixed within each price band and time interval, then change.
- Eigenfunctions and spectral methods: expanding a solution in a basis of special functions, which can be very accurate for smooth problems.
- Finite-difference solver: a standard numerical method that approximates the pricing equation on a grid.
- Matrix exponential and Fourier inversion: tools for advancing the solution in time and recovering prices from transformed values. · level: research-level

<details><summary>Original abstract</summary>

We develop a spectral method for pricing nonlinear range accruals under local volatility that is piecewise constant in price and time. The method computes the Fourier transform of accrued time using eigenfunctions of the diffusion operator, supplemented by functions that account for derivative discontinuities at the corridor edges. Matrix exponentials propagate the solution within each time interval, while changes of basis connect successive intervals. Fourier inversion gives prices for contracts whose accrued payments are either forfeited or retained after a barrier hit. Probability masses at zero and full accrual are evaluated separately. At matched accuracy, the method is faster than the two finite-difference solvers considered in our tests.

</details>

## Financial markets

### [Beyond classical diffusion: Do quantum walks improve the characterization of option prices?](https://arxiv.org/abs/2612.07502)
*Stijn De Backer, Jan Ryckebusch, Koen Schoors* · `q-fin.ST` · arXiv:2612.07502v1 · relevance 0.10

- **In one sentence**: The paper fits a discrete-time quantum walk model, as an alternative to the classical Gaussian (diffusion-based) model, to 612 option pricing curves across 49 assets with expirations from 1 to 920 days, and reports where it does better.
- **In plain words**: Option prices are contracts that depend on how an asset's price might move before a deadline, and the standard models assume that movement looks like ordinary random noise. This paper tests whether a model based on a quantum walk, a kind of random process with quantum-style interference, describes these prices better. The authors fitted it to hundreds of real price curves and found it did better than the classical model in 67.72% of cases for options expiring after 200 days, but not clearly better for shorter ones.
- **Why it matters**: Long-dated options are important for valuing and managing risk, and the classical assumption may be too simple for them. The result is a data-based hint rather than a proven advantage, and the text does not show how much better the fit is or whether it holds out of sample.
- **Background needed**: - Option: a contract giving the right to buy or sell an asset at a set price by a set date; its price depends on expected future price moves.
- Time to expiration: how long until the contract ends.
- Classical Gaussian (diffusion) model: assumes prices move in small, random, bell-curve-shaped steps, like particles spreading in a liquid.
- Discrete-time quantum walk: a random walk on a grid where a internal "coin" state and interference between paths shape the spread; it is a quantum-physics analogue of a random walk.
- Entanglement entropy: a measure of how strongly the walker's position and internal coin state are linked; higher means stronger correlation.
- Model fitting: adjusting model parameters so its predictions match observed data. · level: research-level

<details><summary>Original abstract</summary>

Accurate long-term option pricing is crucial for the reliable valuation and risk management of options with extended times to expiration spanning several months or years. It is commonly assumed that option prices can be modeled using classical Gaussian dynamics for the temporal evolution of the underlying asset price. In a detailed data analysis, we explore whether discrete-time quantum walks can improve the modeling of option pricing curves. To this end, the quantum walk model is fitted to 612 option pricing curves across 49 assets, with times to expiration ranging from 1 to 920 days. For times to expiration exceeding 200 days, the quantum walk model outperforms its classical counterpart in 67.72% of the analyzed cases. At shorter times to expiration, quantum walks do not provide a substantially improved framework over their classical counterpart. The increasing entropy of entanglement at longer times to expiration further suggests that the improved performance may be associated with stronger correlations between the modeled price dynamics and the internal coin dynamics. These results indicate that discrete-time quantum walks provide a promising framework for long-term option pricing and motivate further investigation of their use in financial modeling.

</details>

### [cuSpQCP and Diff-cuSpQCP: A CUDA Interior-Point Solver and Differentiable Layer for Parametric Cone Programs](https://arxiv.org/abs/2612.07035)
*Fan Zhao* · `math.OC` · arXiv:2612.07035v1 · relevance 0.04

- **In one sentence**: A GPU interior-point solver (cuSpQCP) for parametric quadratic and second-order cone programs, plus a differentiable layer (Diff-cuSpQCP) that returns gradients of a decision loss with respect to forecasts, benchmarked on portfolio-style problems.
- **In plain words**: The paper is about the optimization step inside a portfolio process: each time market inputs change, the system must re-solve a constrained allocation problem, and it must also compute how the outcome shifts when the forecasts change. The authors build a solver that runs on a graphics processor (GPU) and reuse work between steps so repeated re-solves are faster. They report that it was the fastest of the solvers they tested on the quadratic and second-order cone problems with 1,000 or more assets that reached the stated tolerance on an NVIDIA RTX A6000.
- **Why it matters**: Faster, differentiable portfolio optimization could matter for systems that re-optimize frequently and tune forecasts against a decision loss. The text only reports benchmarks on one GPU and a limited fine-tuning test, and it explicitly says the fine-tuning result is not evidence of a robust alpha, so practical impact is unproven.
- **Background needed**: - Convex optimization: choosing the best allocation subject to constraints, where the problem is a quadratic program (QP) or a second-order cone program (SOCP).
- Parametric problem: the same problem structure is re-solved as inputs (such as forecasts) change, e.g., at each portfolio rebalance.
- Interior-point method: a standard solver approach that moves through the interior of the feasible region along a "central path"; the paper's variant uses a predictor-corrector scheme.
- Warm start: reusing the previous solution to speed up the next solve.
- GPU computing: running the linear algebra on graphics hardware; the paper keeps data on the device across rebalances.
- Differentiable layer: an optimization step whose output can be differentiated, so gradients of a loss flow back to the input forecasts; here via an adjoint factorization.
- Clarke generalized Jacobian: a generalized derivative used where the function is not smooth; the paper picks one element of it.
- Tolerance (1e-7): how precisely the solver must satisfy the conditions before stopping.
- Benchmark caveat: results depend on the specific hardware, problem families and comparison solver (Clarabel) used. · level: research-level

<details><summary>Original abstract</summary>

This paper presents cuSpQCP (CUDA-based Sparse Quadratic Conic Program solver), a GPU interior-point solver for the parametric quadratic cone programs that a portfolio process re-solves as its inputs change. cuSpQCP follows the strongly monotone central-path formulation, with a predictor-corrector iteration and a kappa-explicit linearized surrogate of the Josephy-Newton scalar root; one factorization serves both steps, and the central path does not depend on the starting point. The step needs fewer iterations than Clarabel's linearized step, most visibly on the second-order cone programs; the warm-start reduces iterations on the quadratic programs, where re-solves pass the acceptance screen and beat the cold solve. Equilibration, KKT assembly, cone kernels, and the factorization can stay on the device across a rebalance in both the QP and SOCP configurations; refinement is reserved for the iterations that decide the tolerance. Diff-cuSpQCP, a differentiable layer on cuSpQCP, returns the gradient of a decision loss with respect to the forecast through a separate adjoint factorization; where the cone projection is not differentiable it returns one element of the Clarke generalized Jacobian, and a degenerate active set is resolved by the minimum-norm multiplier. For this family, the step and factorization reuse make sequential re-solves and differentiation practical. On an NVIDIA RTX A6000 at 1e-7 or tighter, cuSpQCP is the fastest solver on the quadratic and second-order cone rows from 1,000 assets that reached the tolerance, and Diff-cuSpQCP is the fastest layer on both programs. Decision-focused fine-tuning indicates that the layer is usable in a live portfolio process, though not as evidence of a robust alpha.

</details>

## Signal processing

### [RaDiGen: Radar Data Generation via Multi-Channel Conditional Diffusion](https://arxiv.org/abs/2612.07217)
*Anming Bai, Wei Ren, Huageng Liu et al.* · `cs.AR` · arXiv:2612.07217v1 · relevance 0.13

- **In one sentence**: RaDiGen generates synthetic raw complex radar data by applying an STFT along slow time in each range bin and then using a multi-channel conditional diffusion model with a U-Net denoiser, followed by inverse transforms to reconstruct the complex data.
- **In plain words**: Radar systems that sense things like human movement need many recordings covering different targets and settings, and those recordings are expensive to collect. This paper proposes a way to create artificial radar data by first converting the signal into a different representation that is easier for a learning model to handle. The authors report one result: the generated intermediate representations reach a mean structural similarity score (SSIM, a measure of how alike two images are) of 0.8149 on human motion data.
- **Why it matters**: Synthetic radar data could help fill gaps for underrepresented conditions, which matters for data-hungry sensing work. The text does not show how well the reconstructed raw signals match real measurements, so the practical value is still unclear.
- **Background needed**: - Radar sends radio waves and records echoes; "raw complex radar data" holds both amplitude and phase.
- Slow time: the sequence of pulses over time for one range distance (range bin).
- Short-time Fourier transform (STFT): a method that shows how the frequencies of a signal change over time.
- Diffusion model: a generative AI method that learns to create data by reversing a gradual noising process.
- U-Net: a neural network architecture often used for image-like data.
- SSIM: a 0 to 1 score of structural similarity between two images; higher means more similar. · level: research-level

<details><summary>Original abstract</summary>

Data-driven methods for radar applications such as human sensing need data across diverse targets and environments, and the cost of collecting these data motivates research on raw complex radar data generation. Existing approaches mainly fall into two categories: direct generation of raw complex radar data and generation of intermediate representations. Direct generation involves learning the relationship between target conditions and the high-dimensional physical information in complex radar data. Intermediate representations, however, may omit information needed to reconstruct the original data. The challenge is to reduce learning task complexity while preserving as much of the physical information in the raw data as possible. To address this challenge, we propose RaDiGen, a radar data generation framework based on multi-channel conditional diffusion. The framework uses a domain transformation to facilitate learning. It also investigates the conditions for recovering data in the original signal domain. It consists of three modules: preprocessing, conditional generation, and complex radar data reconstruction. First, preprocessing applies the short-time Fourier transform (STFT) along slow time separately in each range bin to preserve range information in the intermediate representation. Then, a multi-channel conditional diffusion model with a U-Net denoiser jointly generates data for all range channels under a shared condition label. Finally, the reconstruction module uses inverse transforms to estimate complex radar data and examines the information needed for recovery. On human motion data, the generated intermediate representations achieve a mean structural similarity index (SSIM) of 0.8149. This work offers a new approach to radar data generation, with potential to supplement measured data for underrepresented target conditions.

</details>

### [A Method for Optimizing Arrangements of Minimum-Scattering Antennas](https://arxiv.org/abs/2612.07546)
*Georg Schwan, Nic Cantieni, Jaden Holborn et al.* · `eess.SP` · arXiv:2612.07546v1 · relevance 0.09

- **In one sentence**: The paper proposes a method for placing physically realizable, approximately minimum-scattering antennas (e.g., monopoles) so that their mutual coupling raises array gain over a wide range of directions, and validates it with simulations and measurements of fabricated arrays.
- **In plain words**: Antennas placed close together usually interfere with each other, which is normally seen as a problem. This paper shows that, with the right arrangement, that interference can be used to boost the signal an antenna array sends or receives in chosen directions. The authors designed and built small monopole antenna arrays, and report that their measurements and simulations match, with gain above what ideal, non-interacting antennas could reach.
- **Why it matters**: Antenna arrays are central to wireless communication and radar, and the common rule of spacing antennas half a wavelength apart may not always be the best choice. The work suggests that coupling between antennas can be a design resource, though the text does not indicate how broadly this applies beyond the monopole arrays tested.
- **Background needed**: - Antenna array: several antennas working together to focus signal power in a direction.
- Array gain: how much stronger the signal becomes in a given direction compared with a single antenna.
- Mutual coupling: energy exchanged between nearby antennas, which changes how each one radiates and receives.
- Wavelength: the length of one radio wave cycle; half-wavelength spacing is the usual rule of thumb.
- Minimum-scattering antenna: an idealized antenna that re-radiates little energy from incoming waves, used as a modeling reference.
- Monopole: a simple rod-like antenna over a ground plane.
- Full-wave electromagnetic simulation: computer modeling that solves the complete Maxwell equations for a structure. · level: research-level

<details><summary>Original abstract</summary>

Equipping wireless communication and sensing systems with multiple antennas enables them to focus signal power in specific directions. The resulting improvement of the signal power in a given direction is quantified by the array gain. The array gain strongly depends on the mutual coupling between the antennas, which is commonly regarded as detrimental. In most systems, the antennas are therefore spaced half a wavelength apart to keep mutual coupling low. However, mutual coupling does not always degrade the array gain, but can also increase it. In this paper, we propose a method for arranging physically realizable antennas that can be approximated as minimum-scattering antennas to optimize the array gain over a wide range of directions. Using this method, we design and fabricate arrangements of monopole antennas that achieve a higher array gain than ideal uncoupled antennas could achieve. We validate our results with full-wave electromagnetic simulations and real-world measurements. Our results demonstrate that mutual coupling can be exploited to increase the array gain.

</details>

## Audio and speech

### [Rethinking Text-First Pretraining for Audio Language Models](https://arxiv.org/abs/2612.06721)
*Joosung Lee, Shukjae Choi, Cheonbok Park et al.* · `cs.SD` · arXiv:2612.06721v1 · relevance 0.18

- **In one sentence**: A controlled comparison of text-first continued pretraining versus joint text-audio pretraining from scratch for large audio language models, under matched training budgets, finding that joint training generally gives a better text-audio balance.
- **In plain words**: Audio-capable AI models are often built by first training a model on text and then feeding it audio. This paper asks whether that two-step order is better than training on text and audio together from the start, using the same total amount of training. The authors found that training on both together generally left the model better balanced between text and audio skills, and the pattern held in some other model designs and after a fine-tuning step.
- **Why it matters**: Choosing how to spend a fixed training budget matters for building speech and audio assistants that keep their language skills. The paper's controlled setup makes the comparison fairer than many earlier informal choices, though the text does not say how broadly the results generalize beyond the settings tested.
- **Background needed**: - Pretraining: training a model on large amounts of data before any specific task.
- Continued pretraining: taking an already-trained text model and training it further on new data (here, audio).
- Large audio language model (LALM): a model that takes both audio and text as input and produces text (and in one case speech).
- Decoder-only architecture: the common transformer design used by chat-style language models.
- Mixture-of-Experts (MoE): a design where only part of the network is active for each input, which keeps computation lower.
- Supervised fine-tuning: a final training stage on labeled examples to teach a specific behavior.
- Cross-modal transfer: when learning one kind of data (e.g., text) helps with another (e.g., audio).
- Matched budget: both approaches get the same total amount of training compute and data counts. · level: research-level

<details><summary>Original abstract</summary>

How should a fixed pretraining budget be allocated when extending a language model from text to audio? Large Audio Language Models (LALMs) are often built by starting from a pretrained text-only language model and then adding audio tokens through continued pretraining. This text-first strategy reuses an already capable linguistic backbone, but it also commits part of the total training budget to a text-only objective before the model begins joint text--audio learning. Determining whether this sequential allocation is more effective than learning both modalities from the beginning requires a controlled comparison. We therefore compare text-first continued pretraining (CPT) with joint text--audio pretraining from scratch (SPT) under matched end-to-end training budgets. We conduct a controlled sweep over training budgets, text--audio mixture ratios, and model scales while holding the decoder-only architecture and data sources fixed across CPT and SPT. Across the evaluated settings, SPT generally achieves a better balance between text and audio performance than CPT. Because cumulative text--audio allocations are matched, the observed gap cannot be explained by the budget consumed by text replay alone. Instead, the results highlight the importance of when the text-only and audio-side objectives are introduced during training. SPT's advantage, however, does not appear to arise from simple positive cross-modal transfer, as the two objectives can still interfere. Together, these findings are consistent with the view that allowing both objectives to shape the model throughout training supports a better balance between text and audio capabilities. This trend extends to a Mixture-of-Experts architecture and a speech-generation objective, and persists after supervised fine-tuning on speech question answering.

</details>

### [Diffugue: Discrete Diffusion Language Modeling for Symbolic Music Representation and Generation](https://arxiv.org/abs/2612.06339)
*Langchu Huang, Yang Xu* · `cs.SD` · arXiv:2612.06339v1 · relevance 0.09

- **In one sentence**: Diffugue is a family of discrete diffusion language models for symbolic music, using an interleaved ABC notation, a structure-aware BPE tokenizer, bidirectional masked pre-training on 2.5B tokens, and a bar-hop decoding scheme for parallel score generation and voice infilling.
- **In plain words**: This paper looks at generating written music (sheet-music-style notation, not audio) with a model that fills in missing pieces by repeatedly guessing and refining hidden parts, somewhat like completing a sentence with blanks. The authors report that it works especially well for filling in one voice of a piece while the other voices stay fixed, and that a new decoding order, called bar-hop, makes generation faster without, they say, hurting quality. They also report that the model's internal representations can be reused for other tasks when its backbone is frozen.
- **Why it matters**: It applies a text-style diffusion approach to music scores, a setting where context from surrounding bars and voices matters a lot, and it offers a concrete speed-up idea for parallel decoding. The text does not show how it compares with other music models in detail, so its broader significance is still open.
- **Background needed**: - Symbolic music: music written as discrete notes and symbols (like a score or ABC text), not as sound waveforms.
- Language model: a system trained to predict and produce sequences of tokens; here the tokens are musical symbols.
- Discrete diffusion: a generation method that starts from a fully masked sequence and fills in tokens over several rounds, instead of writing left to right.
- Bidirectional attention: the model looks at context both before and after a position at once.
- BPE tokenizer: a method that splits text (here, music notation) into common chunks to shorten sequences.
- Voice infilling: regenerating one musical part (voice) given the rest of the piece.
- Frozen-backbone probing: keeping a trained model fixed and training only a small add-on to test what its internal features capture.
- Inference latency: how long generation takes at run time. · level: research-level

<details><summary>Original abstract</summary>

Symbolic music is organized through rich interactions across time and voices, making score generation fundamentally dependent on surrounding musical context. This setting is well suited to discrete diffusion language models, whose bidirectional attention and flexible generation order allow arbitrary score regions to be reconstructed from preserved context. We introduce Diffugue, a family of discrete diffusion language models for symbolic music, built on an interleaved ABC representation, a structure-aware BPE tokenizer, and bidirectional masked pre-training over 2.5B tokens. To exploit the parallelism of diffusion while preserving local musical dependencies, we further propose bar-hop decoding, which coordinates parallel updates along voice-measure structure. Experiments show that Diffugue is particularly effective for voice infilling, where the generated material can exploit both surrounding temporal context and preserved voices, while bar-hop substantially reduces inference latency without sacrificing generation quality. Frozen-backbone probing further shows that the generative diffusion objective yields transferable musical representations. Together, these results suggest a natural alignment between discrete diffusion and the structured, editable nature of symbolic music.

</details>

## Control systems

### [Fully Spiking Model Predictive Control: Solving Constrained QPs with Primal-Dual Neural Dynamics](https://arxiv.org/abs/2612.06517)
*Graeme Damberger, Chris Eliasmith* · `cs.NE` · arXiv:2612.06517v1 · relevance 0.19

- **In one sentence**: A fully spiking neural network solves the constrained quadratic program inside model predictive control using primal-dual flow dynamics, with the control trajectory compressed into shifted Legendre basis coefficients and neuron count governing steady-state error.
- **In plain words**: Model predictive control is a common way to steer machines, but it must solve an optimization problem at every time step, which is expensive for small, low-power hardware. This paper proposes doing that optimization entirely inside a network of spiking neurons, the brain-inspired units that communicate in brief pulses, rather than handing it to a conventional processor. The authors report a proof that the idealized dynamics converge to the constrained best answer, and simulations on two simple systems (a mass-spring-damper and a 3-degree-of-freedom hover system) showing closed-loop tracking and error that shrinks roughly as the inverse of the number of neurons.
- **Why it matters**: It addresses a practical bottleneck: running optimal control on embedded, low-power hardware without an external processor. It may matter for neuromorphic robotics and edge control, though the text covers only two simple simulated systems, so how it scales to real hardware or harder problems is not shown here.
- **Background needed**: - Model predictive control (MPC): at each step, solve a short optimization to pick the best control inputs, apply the first one, then repeat.
- Constrained quadratic program (QP): an optimization with a quadratic cost and limits (constraints) on the variables.
- Primal-dual flow: a continuous-time dynamical system whose state evolves so that it settles at the optimum, balancing the solution and the constraint multipliers.
- Spiking neurons / neuromorphic computing: brain-inspired units that communicate through discrete pulses, often run on low-power chips.
- Neural Engineering Framework (NEF): a method for designing spiking networks that represent and compute with continuous variables.
- Shifted Legendre basis: a set of standard polynomial functions used to describe the control trajectory with only a few coefficients.
- Steady-state error: the leftover gap between the system's settled value and the target. · level: research-level

<details><summary>Original abstract</summary>

Model predictive control (MPC) solves a constrained optimization online at every step, a computational cost that limits its implementation on embedded and low-power platforms. Neuromorphic computing is a natural fit for this iterative and dynamic computation; however, existing neuromorphic MPC still offloads the optimization to a conventional processor. We present a fully spiking MPC in which the constrained quadratic program is solved entirely by the network's own dynamics. The control trajectory is parameterized in the shifted Legendre basis, compressing the optimization to a reduced set of coefficients. The resulting problem is solved through primal-dual flow realized fully in spiking neurons through the Neural Engineering Framework. We prove the ideal flow converges to the constrained optimum, and derive an ultimate bound relating the steady-state error to the neuron count. On both a mass-spring-damper and 3-DOF hover system, we demonstrate closed-loop tracking, convergence of the control trajectory to the optimum, and that steady-state error falls at the inverse of neuron count.

</details>

### [Formal Verification of Neural ODE for Safety Evaluation in Autonomous Vehicles](https://arxiv.org/abs/2612.06821)
*Abdelrahman Sayed Sayed* · `cs.LG` · arXiv:2612.06821v1 · relevance 0.14

- **In one sentence**: A thesis developing fast reachability-based bounds and an automated verification tool for Neural ODE models, demonstrated on a plankton-recognition vision system in an underwater vehicle.
- **In plain words**: AI models that drive cars or steer underwater robots are hard to trust, because testing only covers the examples tried so far. This thesis builds mathematical methods that prove how a particular kind of AI model responds to all slightly altered versions of an input at once, rather than checking a few samples. The author applied the tool to an underwater vehicle's vision system that identifies plankton, keeping only identifications it can guarantee.
- **Why it matters**: Formal guarantees for learned models matter for safety-critical systems such as self-driving cars and marine robots, where unseen situations are a real risk. The text does not report how the methods compare with existing verification approaches, so its wider significance is unclear from this summary alone.
- **Background needed**: - Neural network: a learned model that maps inputs (such as images) to outputs (such as labels).
- Formal verification: using mathematical proof to show a model meets a requirement for every input in a defined range, not just tested ones.
- Neural ODE: a neural network whose computation is treated as a continuous process evolving over time, described by differential equations.
- Reachability / range of outputs: the set of all answers a model can give when inputs vary within a small region around a given input.
- Robustness: whether small changes to an input (noise, slight alterations) leave the model's answer unchanged. · level: research-level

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
| Computational and systems biology | 39 | 36 | 2 |
| Neuroscience | 21 | 19 | 2 |
| Genetics and genomics | 23 | 20 | 2 |
| Cell and molecular biology | 30 | 28 | 2 |
| Immunology and microbiology | 29 | 25 | 2 |
| Cancer biology | 12 | 8 | 2 |
| Ecology and evolution | 26 | 23 | 2 |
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
