# Research digest · 2026-12-09
<!-- {% raw %} -->

New papers posted from about 2026-12-08 to 2026-12-09 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Data-Driven Model Predictive Control for Distributed Markov Jump Systems with Unknown Time-Varying Transition Probabilities](https://arxiv.org/abs/2612.10735)** (Control systems): Many engineered systems, such as networked machines or power grids, switch between operating modes at random, and the odds of switching are not known in advance. This paper describes a controller that learns those switching odds from recent data as it runs, and adjusts its control actions accordingly. It also limits how often switches happen on average, which the authors show keeps the system stable even while the learned odds are temporarily off.
- **[The maximum degree of H-free process](https://arxiv.org/abs/2612.09053)** (Combinatorics): Start with n dots and add lines between them one at a time at random, but never add a line that completes a forbidden small shape H. The paper studies how many lines the most-connected dot ends up with at the end of this process. It confirms a conjecture that this maximum is bounded by a specific size, matching the known lower bound on the least-connected dot up to a constant.
- **[Mean-Field Limit and Long Time Stability of Stochastic Stein Interacting Particle Systems on Digraph Measures](https://arxiv.org/abs/2612.08490)** (Probability): The paper studies a large group of interacting "particles" that move randomly while being pulled toward a preferred configuration and influenced by one another along the links of a directed network. The authors show that the idealized limiting version of this system is well behaved and settles into a stable equilibrium at an exponential rate, provided the interaction is weak enough compared with the randomness. They also show that the finite particle system stays close to this limit over long times, with the error broken into parts for particle coupling, sampling, label discretization, and network approximation.

## Probability

### [Mean-Field Limit and Long Time Stability of Stochastic Stein Interacting Particle Systems on Digraph Measures](https://arxiv.org/abs/2612.08490)
*Haihan Yang, Xueru Liu, Yan Lv et al.* · `math.PR` · arXiv:2612.08490v1 · relevance 0.25

- **In one sentence**: The paper proves well-posedness, exponential convergence to a Gibbs equilibrium, and uniform-in-time mean-field and long-time stability estimates for stochastic Stein interacting particle systems on digraph measures, under convexity, regularity, and small-coupling conditions.
- **In plain words**: The paper studies a large group of interacting "particles" that move randomly while being pulled toward a preferred configuration and influenced by one another along the links of a directed network. The authors show that the idealized limiting version of this system is well behaved and settles into a stable equilibrium at an exponential rate, provided the interaction is weak enough compared with the randomness. They also show that the finite particle system stays close to this limit over long times, with the error broken into parts for particle coupling, sampling, label discretization, and network approximation.
- **Why it matters**: Stein-type particle methods are used for sampling from complicated probability distributions, so long-time guarantees on how close a finite system stays to its ideal limit bear on whether such methods can be trusted over long runs. The text does not say how the results compare with prior work or what practical applications are intended, so the wider significance is uncertain.
- **Background needed**: - Interacting particle system: many random processes that influence each other; here each particle has a position that evolves over time.
- Mean-field limit: the behavior of the system as the number of particles grows large, where each particle feels an average effect of the others.
- McKean–Vlasov dynamics: a random process whose drift depends on its own probability distribution.
- Stein interacting particles: a sampling method that moves particles using a gradient of the log-density, a Stein-type update.
- Digraph (directed graph) measure: a probability description of a directed network of interactions, used here for large networks.
- Gibbs equilibrium: a stable target distribution of the form exp(-potential), the long-run distribution the system settles into.
- Uniform convexity: a bowl-shaped condition on the confining potential that keeps the system from spreading out.
- Exponential convergence: approach to equilibrium that shrinks by a fixed fraction per unit time.
- Bounded Lipschitz distance: a way of measuring how close two probability distributions are. · level: research-level

<details><summary>Original abstract</summary>

We study stochastic Stein interacting particle systems on digraph measures associated with large network structures. Under uniform convexity and regularity conditions on the confining potential, we establish global well-posedness of the heterogeneous McKean--Vlasov dynamics. We prove exponential convergence of the limiting system to the Gibbs equilibrium when the interaction strength is sufficiently small relative to the squared noise intensity. To handle the long time behavior of empirical measures, we develop a weighted bounded Lipschitz framework and obtain a uniform-in-time mean-field approximation estimate under a sufficient coupling threshold that is uniform in the particle number. Combining these results, we derive a long time stability estimate for the particle system, with an error decomposition accounting for particle coupling and sampling, label discretization, and digraph measure approximation.

</details>

### [Probability density with respect to Lebesgue measure for the solution of the rough Feynman-Kac equation with Brownian input via Malliavin calculus](https://arxiv.org/abs/2612.08064)
*Mehdi Thaoui* · `math.PR` · arXiv:2612.08064v1 · relevance 0.17

- **In one sentence**: The paper shows, via Malliavin calculus, that the Feynman-Kac functional driven by a Brownian rough path is Malliavin differentiable with moments of all orders, and that under some conditions its Malliavin matrix is non-degenerate, which gives the law of the solution a Lebesgue density.
- **In plain words**: The paper studies a quantity u(s,x; W) that comes from a random differential equation whose randomness is driven by a Brownian rough path, a rigorous way of describing a noisy path that is too rough for ordinary calculus. The authors ask whether this quantity's probability distribution has a smooth density, meaning its values are spread out in a way described by a standard curve rather than concentrated on special points. Their answer, under some conditions, is yes.
- **Why it matters**: Knowing that a random quantity has a density is a basic step for estimating its behaviour and for analysing the equations it solves. The text does not say which specific applications it targets, so any wider connection is uncertain.
- **Background needed**: - Brownian motion: a random path that wiggles continuously; its increments are random and independent.
- Rough path: an extension of a noisy path that carries extra information (such as iterated integrals) so that equations driven by very irregular noise can be defined.
- Feynman-Kac functional: an expectation-type quantity linking a random differential equation to a potential, used to represent solutions of PDEs.
- Malliavin calculus: a calculus of derivatives with respect to randomness; "Malliavin differentiable" means this derivative exists.
- Malliavin matrix: a matrix built from these derivatives; if it is non-degenerate (invertible), it implies the distribution has a density.
- Lebesgue measure: the ordinary notion of length, area and volume; a density with respect to it is an ordinary probability density function. · level: research-level

<details><summary>Original abstract</summary>

We consider the Feynman--Kac functional \(u(s,x;\mathbf W)\) associated with a stochastic differential equation perturbed by a Brownian rough path \(\mathbf W\). We show that \(u(s,x;\mathbf W)\) is Malliavin differentiable with respect to \(\mathbf W\), that its derivative has moments of all orders, and that, under some conditions, its Malliavin matrix is non-degenerate. As a consequence, the law of \(u(s,x;\mathbf W)\) has a density with respect to Lebesgue measure.

</details>

## Differential geometry

### [Frobeniusian Invariants of Solvable Lie Groups](https://arxiv.org/abs/2612.09042)
*Abdelhak Abouqateb, Charif Bourzik, Othmane Dani et al.* · `math.DG` · arXiv:2612.09042v1 · relevance 0.19

- **In one sentence**: The paper studies which homogeneous spaces G/H of connected solvable Lie groups carry a G-invariant primitive of a symplectic form, gives an existence criterion via adjoint weights, and introduces a "Frobeniusian index" that bounds the dimension of such quotients, with explicit classifications for metabelian, almost abelian, and upper triangular 3×3 groups.
- **In plain words**: The paper looks at symmetric-looking spaces built from a group of smooth transformations by quotienting out a subgroup, and asks when these spaces carry a certain geometric structure (a primitive of a symplectic form, which is a kind of tracked "area" measure that is invariant under the group). The authors give a test for when this is possible and a way to compute which subgroups allow it. They also define a counting number, the Frobeniusian index, which the text says gives the largest dimension of such a quotient.
- **Why it matters**: The text states that two three-dimensional examples share the same ordinary index but differ in the new Frobeniusian index, which suggests the new index captures information the old one misses. The explicit classifications for the upper triangular 3×3 group are concrete results a specialist could check; the broader connections to other areas are not described in the text.
- **Background needed**: - Lie group: a continuous group of symmetries that is also a smooth manifold (e.g. rotations, or invertible matrices).
- Solvable group: a group built up step by step from abelian (commutative) pieces; a rough measure of how far it is from being commutative.
- Homogeneous space G/H: the set of cosets of a subgroup H inside G, viewed as a space that G acts on transitively.
- Symplectic form: a way of measuring oriented area in even dimensions, used in classical mechanics; a primitive is a form whose derivative gives it.
- Isotropy subgroup: the subgroup H that fixes a point, used to build G/H.
- Adjoint weights and Lie algebra: the linear-algebra data (the Lie algebra) describing the group near the identity.
- Automorphism class: sorting objects into groups that are equivalent under symmetries of the group. · level: research-level

<details><summary>Original abstract</summary>

We study the homogeneous spaces \(G/H\) of a connected solvable Lie group \(G\) that admit a \(G\)-invariant primitive of a symplectic form, with \(H\) closed and connected. Adjoint weights give an existence criterion, and restriction of covectors to the derived ideal yields a procedure for computing the admissible stabilizers. We give explicit formulas for metabelian and almost abelian Lie algebras and determine the automorphism classes in the simply connected almost abelian case when the abelian ideal is characteristic. The Frobeniusian index, obtained by restricting the ordinary index calculation to Frobeniusian covectors, determines the largest dimension of such a quotient. Two three-dimensional examples have the same ordinary index and different Frobeniusian indices. For the group of real upper triangular \(3\times3\) matrices with positive diagonal, we classify the connected isotropy subgroups up to automorphism. The four classes have quotient dimensions \(0,2,4,4\), and the two four-dimensional models are a product of affine groups and the symplectization of the Heisenberg group.

</details>

### [On Meeks' connected graph conjecture](https://arxiv.org/abs/2612.11404)
*Hongbing Qiu, Jiabin Yin* · `math.DG` · arXiv:2612.11404v1 · relevance 0.12

- **In one sentence**: The paper studies Meeks' connected graph conjecture for solutions of the minimal surface equation with continuous zero boundary values on open subsets of R^n, proving that such a solution is nonzero on at most two components of its domain (sharp in every dimension n≥2) and giving sublinear-growth results on the nonzero components and sign behavior.
- **In plain words**: The paper is about soap-film-like surfaces: shapes that minimize area for a given edge, described by a particular equation. It asks how many separate pieces of the region a surface can be nonzero on when its boundary values are zero, a question tied to a conjecture by Meeks. The authors show the surface can be nonzero on at most two pieces, that this limit cannot be improved, and they add results about surfaces that grow slowly.
- **Why it matters**: The result settles how many separate nonplanar pieces such a surface graph can have, which sharpens a known conjecture in the geometry of minimal surfaces. The text does not describe wider applications, so any further connections beyond this field are unclear from the text alone.
- **Background needed**: - Minimal surface equation: the equation whose solutions describe surfaces of least area, like soap films.
- Graph of a function: the surface drawn as the set of points (x, f(x)) above a region in space.
- Open subset and connected components: a region split into separate pieces that do not touch.
- Continuous zero boundary values: the surface is pinned to height zero at the edge of the region.
- Sublinear growth: the surface rises more slowly than any straight tilted plane would.
- Planar component: a piece of the graph that lies flat in a plane.
- Meeks' conjecture: a geometric question by William Meeks about whether such surface graphs must be connected.
- Sharp bound: a limit that cannot be lowered further, shown by an example. · level: research-level

<details><summary>Original abstract</summary>

We study Meeks' connected graph conjecture for solutions of the minimal surface equation with continuous zero boundary values on open subsets of $\R^n$. We prove that, in every dimension $n\ge2$, such a solution is nonzero on at most two components of its domain, and that this bound is sharp. Moreover, a nonzero component on which the solution has sublinear growth is the only nonzero component, and a solution of sublinear growth on its entire domain does not change sign. In geometric terms, the graph of such a solution has at most two nonplanar components, and it is connected if the solution has sublinear growth and the graph has no planar components.

</details>

## Partial differential equations

### [Optimal logarithmic stabilization for a weakly degenerate wave equation with boundary feedback](https://arxiv.org/abs/2612.10614)
*Dong-Hui Yang, Mengze Gu, Ghadir Shokor et al.* · `math.AP` · arXiv:2612.10614v1 · relevance 0.18

- **In one sentence**: The paper proves strong stability and an optimal logarithmic energy decay rate, [log(2+t)]^(-(2-α)), for a weakly degenerate wave equation on the unit square damped by velocity feedback on its top boundary, with quasimodes showing the rate cannot be improved.
- **In plain words**: The paper studies a vibrating system, modeled by a wave equation, on a square where the damping acts only at one edge and the wave speed weakens in part of the domain. The authors show that the vibrations still die out over time, but only slowly, following a logarithmic curve. They also build special test solutions showing that this slow rate cannot be made faster in general.
- **Why it matters**: Damping that is applied only at a boundary, and systems whose coefficients degenerate, are common in models of vibrating structures and wave propagation, so the result sheds light on how fast such systems settle. The text does not discuss specific applications, so the wider relevance is uncertain.
- **Background needed**: - A wave equation describes vibrations or waves travelling through a medium.
- "Degenerate" means a coefficient (here the wave speed or weight) goes to zero or blows up at some part of the domain, so the usual tools do not directly apply.
- "Boundary feedback" means damping is applied at the edge of the region, here by making the velocity at the top edge decay.
- Stabilization means the energy of the system goes to zero as time grows; "strong stability" means this happens for every starting state.
- A logarithmic decay rate is much slower than exponential decay: energy shrinks like one over a power of log(time).
- Weighted Sobolev spaces are function spaces that measure smoothness and size with a weight, used here to handle the degeneracy.
- The Lumer–Phillips theorem and semigroup theory give the framework for showing the evolution is well-posed and contracts energy.
- Resolvent analysis and the Batty–Duyckaerts theorem are the main tools for turning spectral estimates into decay rates.
- Quasimodes are approximate eigenfunctions used to show a rate is sharp (optimal). · level: research-level

<details><summary>Original abstract</summary>

This paper studies the boundary feedback stabilization of a degenerate wave equation on the unit square with velocity damping on the top boundary. Using weighted Sobolev spaces and the Lumer--Phillips theorem, we establish the generation of a contraction $C_0$-semigroup and obtain a modal decomposition. Through resolvent analysis and the Batty--Duyckaerts theorem, we prove strong stability and establish a logarithmic energy decay estimate of order $[\log(2+t)]^{-(2-\alpha)}$ for initial data in the domain of the generator. We construct quasimodes to show that this rate is optimal.

</details>

### [Finite-time blow-up for a dissipative $p$-biharmonic wave equation with logarithmic nonlinearity at arbitrary positive initial energy](https://arxiv.org/abs/2612.10850)
*Guangyang Fu, Yichun Zhao, Jiang Zhou* · `math.AP` · arXiv:2612.10850v1 · relevance 0.17

- **In one sentence**: Proves that weak solutions of a strongly damped fourth-order p-biharmonic wave equation with logarithmic nonlinearity blow up in finite time from arbitrarily large positive initial energy, using Galerkin local existence, an invariant unstable set and a modified concavity argument, with an explicit bound on the maximal existence time.
- **In plain words**: The paper studies a wave-like equation, with damping and a fourth-order spatial term, on a bounded region. It asks whether the solution can grow without limit and cease to exist within a finite time. The authors show that it does so for any starting energy above zero, and they give an explicit upper bound on how long the solution can last.
- **Why it matters**: Knowing when solutions of nonlinear wave equations blow up is a basic question in the analysis of partial differential equations, and the result removes a common restriction on initial energy. The text does not say how the result compares with earlier work or which applications it feeds into, so its wider significance is uncertain.
- **Background needed**: - Partial differential equation (PDE): an equation relating a function of several variables to its derivatives, here describing how a quantity changes over space and time.
- Wave equation: a PDE modelling vibrations or waves; the "p-biharmonic" and fourth-order terms are generalisations of the usual second-order Laplacian.
- Strong damping: a term that dissipates energy over time, slowing the motion.
- Logarithmic nonlinearity: a nonlinear term involving a logarithm, which makes the equation's behaviour differ from simple power-law models.
- Weak solution: a solution understood in an integrated sense, needed when classical smoothness is not guaranteed.
- Blow-up: the solution becomes unbounded in finite time, so it no longer exists beyond that time.
- Galerkin method: an approximation technique that solves the equation in a finite-dimensional subspace and passes to a limit.
- Concavity argument: a method that shows a suitable auxiliary function is concave and so must reach infinity in finite time. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates the initial-boundary value problem for a fourth-order strongly damped $p$-biharmonic wave equation with logarithmic nonlinearity in a bounded smooth domain. We first establish the local existence of weak solutions via the Galerkin method. By constructing an auxiliary functional and an invariant unstable set combined with a modified concavity argument, we prove finite-time blow-up of weak solutions at arbitrarily positive initial energy, and derive an explicit upper bound for the maximal existence time.

</details>

## Harmonic analysis

### [Gelfand-Shilov Operators and Quantum Time-Frequency Analysis](https://arxiv.org/abs/2612.11307)
*Franz Luef, Edoardo Pucci* · `math.FA` · arXiv:2612.11307v1 · relevance 0.15

- **In one sentence**: Defines Gelfand-Shilov classes of operators (the operator analogue of Gelfand-Shilov test functions), characterizes them via phase-space short-time Fourier transforms of Weyl symbols for polarized Cohen's class operators, and gives a characterization in terms of Garg-Thangavelu Hermite operators.
- **In plain words**: This paper studies a family of mathematical objects called operators, which act on functions and describe quantum-style measurements of position and frequency. The authors define an operator version of the Gelfand-Shilov classes, which are collections of very smooth, rapidly decaying functions. They then show that these operator classes can be described using a time-frequency tool called the short-time Fourier transform, and using a special family of Hermite operators.
- **Why it matters**: The text describes these as characterizations, meaning the classes can be identified by checkable conditions, which is the main contribution. The text does not state applications, so any link to quantum signal processing or physics is a plausible but unconfirmed connection.
- **Background needed**: - Operators: maps that take a function and return another function; in quantum mechanics they represent observables.
- Gelfand-Shilov classes: spaces of functions that are both very smooth and decay very fast, used as test functions in analysis.
- Short-time Fourier transform: a way to see how a signal's frequency content changes over time (a time-frequency picture).
- Weyl symbol: a function on phase space (position and momentum together) that encodes an operator.
- Cohen's class: a family of time-frequency distributions that smooth out the quantum-style phase-space picture.
- Hermite functions and operators: a standard orthogonal basis of functions tied to the quantum harmonic oscillator. · level: research-level

<details><summary>Original abstract</summary>

We introduce the class of Gelfand-Shilov operators that plays the same role as the class of test functions of Gelfand-Shilov plays in harmonic analysis, and the $\epsilon$-Gelfand-Shilov classes. In the case of functions, there is a characterization of these classes of functions in terms of the short-time Fourier transform. We derive analogous results for the polarized Cohen's class of operators, which rely on expressing the latter in terms of the phase space short-time Fourier transform of their respective Weyl symbols. Finally, we prove a characterization of the Gelfand-Shilov classes of operators in terms of Garg-Thangavelu's Hermite operators.

</details>

### [Sharp Lipschitz retraction constants for hyperspaces of convex sets](https://arxiv.org/abs/2612.09350)
*Leonid V. Kovalev* · `math.FA` · arXiv:2612.09350v1 · relevance 0.14

- **In one sentence**: The paper determines sharp Lipschitz retraction constants for the Hausdorff hyperspace of bounded closed convex subsets of a closed convex set in a real Banach space, including explicit values for Hilbert spaces and compact convex values.
- **In plain words**: The paper studies a space whose points are themselves convex blobs (sets) taken from a larger convex region, measured by the Hausdorff distance, which says how far apart two sets are. It asks how well one can "fold" or retract this big space back onto a smaller piece while keeping distances from stretching too much. The text reports the best possible stretch factor in general, 2e, and gives a sharper value, the square root of 8e, for Hilbert spaces.
- **Why it matters**: Sharp constants pin down exactly how much distortion is unavoidable, which is useful for judging what geometric structures can be embedded or retracted nicely. The text does not say what applications or further connections it has, so the wider significance is unclear from this excerpt alone.
- **Background needed**: - Banach space: a complete normed vector space, the general setting for infinite-dimensional geometry.
- Convex set: a set containing the straight segment between any two of its points.
- Hausdorff distance: a way to measure how far apart two sets are, by the largest gap from a point in one set to the nearest point in the other.
- Lipschitz map: a map whose output distances are at most a fixed multiple of input distances; the smallest such multiple is the Lipschitz constant.
- Retract / absolute Lipschitz retract: a space that can be mapped back onto a subset with bounded distortion, in every setting where it embeds.
- Hilbert space: an infinite-dimensional space with an inner product, where angles and lengths behave like Euclidean geometry.
- Reflexive and separable: technical conditions on the Banach space; separable means it has a countable dense subset. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathcal{H}(C)$ be the Hausdorff hyperspace of nonempty bounded closed convex subsets of a nonempty closed convex set $C$ in a real Banach space. We prove that $2e$ is the sharp universal absolute Lipschitz retract constant of $\mathcal{H}(C)$. A compact convex subset of a separable reflexive Banach space attains it. For Hilbert spaces the sharp bound is $\sqrt{8e}$, attained for every closed convex set of infinite affine dimension. For compact convex values the constant is below $14$ in separable Banach spaces and can be infinite in nonseparable ones.

</details>

## Complex analysis

### [Approximation in the mean and bounded point evaluations on reduced Stein curves](https://arxiv.org/abs/2612.10102)
*Mihai Putinar* · `math.CV` · arXiv:2612.10102v1 · relevance 0.13

- **In one sentence**: For an open Riemann surface with a finite positive measure of compact support, the analytic functions are non-dense in L^p(m) (p finite, at least 1) exactly when there is a nonempty open set of analytic bounded point evaluations, with extensions to reduced Stein curves and closed analytic curves in affine space.
- **In plain words**: This paper studies when simple "analytic" functions (smooth functions of a complex variable, defined on a curved complex surface) can approximate every reasonable function in an averaged-error sense, where the averaging is done with respect to a chosen measure. It shows a sharp yes-or-no dichotomy: either the approximation works everywhere, or there is an open region where the values of these functions are controlled by point evaluations. The authors extend the result from simple surfaces to more general singular curves and to polynomial and entire-function restrictions.</plain>
<why>The result gives a clean equivalence between a density property and a point-evaluation property, which is the kind of structural statement specialists in approximation theory look for. The text does not indicate applications beyond this setting, and it is not clear from the abstract how far the techniques reach outside complex analysis on curves.</why>
<background>
- Riemann surface: a one-dimensional complex manifold, essentially a surface that can be locally described by a complex coordinate.
- Analytic function: a function that is locally given by a convergent power series in the complex coordinate.
- L^p space: the set of functions whose p-th power has finite integral against a measure; the "error" is measured by that average.
- Density: a family is dense if its members can get arbitrarily close to every function in the space.
- Bounded point evaluation: a point where the function's value is controlled by its L^p norm, so nearby values cannot blow up.
- Analytic capacity: a planar measure of how large a set is for bounded analytic functions.
- Stein curve: a complex curve with good global analytic properties, allowing solutions to certain extension problems.
- Moment problem: a question about whether a sequence of integrals determines a measure or function.
</background>
<difficulty>research-level</difficulty>
</invoke>

<details><summary>Original abstract</summary>

Let M be an open Riemann surface and let m be a finite positive measure with compact support in M. For every p finite and greater or equal than 1, the analytic functions on M fail to be dense in Lebesgue space of order p associated to m, if and only if they admit a nonempty open set of analytic bounded point evaluations. The proof combines the planar analytic capacity estimates of Aleman, Richter, Sundberg and Tolsa with a global Cauchy kernel of Scheinberg-Forstneric type on the surface. Analytic normalization and a global conductor transfer the result to reduced Stein curves, allowing infinitely many singular points and atomic measures; on a closed analytic curve in complex affine space the same dichotomy holds for restrictions of polynomials and of entire functions. Explicit kernels on elliptic and transcendental curves, a Swiss-cheese example for unrestricted rational approximation, and a comparison with moment problems on non-compact one-dimensional supports delimit the hypotheses.

</details>

### [Spread relation for slowly moving hypersurfaces and growth of holomorphic curves into projective varieties with radially distributed targets](https://arxiv.org/abs/2612.08095)
*Duc Quang Si, Thi Nhung Nguyen* · `math.CV` · arXiv:2612.08095v1 · relevance 0.06

- **In one sentence**: The paper proves a spread relation for holomorphic curves from the complex plane into projective space, with respect to slowly moving hypersurfaces that are slow only outside a set of finite measure, and applies it to growth bounds for curves into projective varieties with deficient and radially distributed targets.
- **In plain words**: This is a pure mathematics paper about smooth "curves" of complex numbers mapped into higher-dimensional geometric spaces, and how fast such curves can grow. The authors study how these curves interact with families of surfaces (hypersurfaces) that change slowly, and they prove a relation describing how the curves are spread across those surfaces. They then use this to bound how quickly the curves can grow when certain surfaces are avoided in specified ways.
- **Why it matters**: Results of this kind extend classical value distribution theory (Nevanlinna theory) and come with examples showing the bounds are sharp and that some assumptions are needed. The text does not claim wider applications beyond this area.
- **Background needed**: - Holomorphic curve: a smooth map from the complex plane (or a disk) into a complex geometric space, roughly a complex-valued function of one variable.
- Projective space: the standard geometric setting in which lines and higher flat objects are built from ratios of coordinates.
- Hypersurface: a generalized surface defined by a polynomial equation, one dimension less than the ambient space.
- Slowly moving hypersurface: a surface whose defining equation grows slowly along the curve, so it can be treated as nearly fixed.
- Deficient hypersurface: one that the curve meets rarely, in a quantified sense.
- Nevanlinna theory: the classical framework measuring how often and how fast a complex function takes given values.
- Set of finite measure: a set small enough in a length-type sense that it can be ignored for growth estimates. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we give a spread relation for holomorphic curves from $\mathbb C$ into a projective space and slowly moving hypersurfaces. The hypersurfaces are slow only outside a set of finite measure. As an application, we study the growth of holomorphic curves from $\mathbb C$ into a projective variety with a deficient slowly moving hypersurface and an arbitrary family of radially distributed ones. Some consequences are given, and examples show that the bound is sharp and some assumptions cannot be omitted.

</details>

## Operator algebras and spectral theory

### [Proper infiniteness does not imply \(K_1\)-injectivity](https://arxiv.org/abs/2612.11305)
*Alexander G. Ravnanger, Mikael R{\o}rdam, Ryo Toyota* · `math.OA` · arXiv:2612.11305v1 · relevance 0.12

- **In one sentence**: The paper shows by construction that there is a properly infinite unital C*-algebra which fails to be K_1-injective, answering the question of whether proper infiniteness forces K_1-injectivity in the negative.
- **In plain words**: The paper concerns a class of mathematical objects called C*-algebras, which are collections of operators (generalized transformations) that can be added and multiplied. It asks whether one particular natural property, "proper infiniteness," automatically brings along another property, "K_1-injectivity," which concerns how these algebras behave under a certain invariant that measures their structure. The authors prove that the answer is no: there is a properly infinite unital C*-algebra that lacks K_1-injectivity.
- **Why it matters**: The result settles a question about how two structural properties of operator algebras relate, showing they are independent rather than linked. Its broader significance depends on the surrounding theory, which the short abstract does not spell out, so the wider impact is uncertain from this text alone.
- **Background needed**: - C*-algebra: a algebra of bounded operators on a Hilbert space, closed under adjoints and norm limits; "unital" means it contains an identity element.
- Proper infiniteness: a property saying an element can be split into pieces that are each equivalent to the whole in a suitable sense, a kind of "infinite" behavior.
- K-theory: a tool that assigns groups K_0 and K_1 to an algebra, capturing invariants about projections and unitaries.
- K_1-injectivity: a property relating the K_1-group of the algebra to that of larger algebras containing it; roughly, whether K_1 information embeds faithfully.
- Basic functional analysis (operators, norms, Hilbert spaces).</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We prove that there exists a properly infinite unital \(C^*\)-algebra that is not \(K_1\)-injective.

</details>

### [$\mathbb{R}$-linear preservers of nilpotence and quasinilpotence in semisimple Banach algebras](https://arxiv.org/abs/2612.08409)
*Zakariae Aznay, Fadil Chabbabi* · `math.FA` · arXiv:2612.08409v1 · relevance 0.12

- **In one sentence**: The paper classifies real-linear surjections between Banach algebras that preserve nilpotence (and related nilpotent-index and quasinilpotence properties), showing that under semisimplicity and spanning hypotheses they are central invertible multiples of Jordan isomorphisms, and gives kernel formulas via the prime and Jacobson radicals.
- **In plain words**: The paper studies maps between two mathematical systems of operators (Banach algebras) that send "nilpotent" elements to nilpotent elements and back, where a nilpotent element is one that becomes zero when multiplied by itself enough times. The authors ask what such maps must look like. Under stated conditions, they find that each map is essentially a Jordan isomorphism (a structure-preserving map that respects the symmetrised product of elements) scaled by a central invertible factor.
- **Why it matters**: This is a result in the family of "preserver problems," which ask how structure-preserving maps are forced to look once they respect a chosen property. It sits within spectral theory, since nilpotence and quasinilpotence are spectral notions, and the text does not claim wider consequences beyond this area.
- **Background needed**: - Banach algebra: a complete normed space of operators or functions that can be multiplied, with the norm compatible with multiplication.
- Nilpotent: an element x with x^k = 0 for some power k; quasinilpotent: its spectrum is {0}, a weaker condition.
- Semisimple: the algebra has no nonzero elements that behave like "hidden" nilpotent pieces; formally, its Jacobson radical is zero.
- Jordan isomorphism: a bijection preserving sums, scalar multiples and the Jordan product ab+ba, not necessarily the ordinary product.
- Central: the scaling factor commutes with everything in the algebra.
- Prime and Jacobson radicals: ideals capturing the "non-semisimple" part of an algebra.
- R-linear: linear over the real numbers only. · level: research-level

<details><summary>Original abstract</summary>

We study $\mathbb{R}$-linear surjections between Banach algebras preserving nilpotence, nilpotence of index at most $n$, nilpotence of index exactly $n$, or quasinilpotence in both directions. If the domain is semisimple and either algebra is spanned by the corresponding nilpotents, these maps are central invertible multiples of Jordan isomorphisms. For quasinilpotence preservers, the spanning hypothesis concerns all nilpotents. We also establish kernel formulas in terms of the prime and Jacobson radicals.

</details>

## Algebra

### [Post-Lie Structures on the Complex Four-Dimensional Oscillator Lie Algebra](https://arxiv.org/abs/2612.08520)
*Zhiqi Chen, Zhen Zheng, Yiyi Zhu* · `math.RT` · arXiv:2612.08520v1 · relevance 0.18

- **In one sentence**: The paper classifies, up to automorphisms, all post-Lie algebra structures on the complex four-dimensional oscillator Lie algebra, a solvable Lie algebra carrying a bi-invariant Lorentzian metric, reducing the post-Lie identities to thirty polynomial equations in twenty coefficients.
- **In plain words**: This paper is about a precise algebra problem: listing all the ways a particular four-dimensional algebraic structure (the complex oscillator Lie algebra) can be given a second kind of product that obeys a set of consistency rules. The author sorts these possibilities by a key operator tied to the centre of the algebra, and reports normal forms (standard representatives) for each case. The text says the result is a complete list of isomorphism classes, with no extra assumption placed on the product.
- **Why it matters**: A complete classification of this kind is a concrete, checkable contribution to the algebra literature on post-Lie structures, which are studied for their links to pre-Lie algebras, rooted trees and related structures. The text does not itself claim wider applications, so any further connections should be treated as speculative.
- **Background needed**: - Lie algebra: a vector space with a bracket operation satisfying the Jacobi identity; it encodes infinitesimal symmetries.
- Solvable Lie algebra: one that can be built up through a chain of simpler abelian pieces.
- Centre: the elements that commute with everything in the algebra.
- Bi-invariant Lorentzian metric: a non-degenerate inner product of signature (one time-like direction) that is preserved by the algebra's symmetries in both left and right senses.
- Post-Lie algebra structure: a second product on the same space, defined via left multiplications, that satisfies a compatibility identity with the Lie bracket.
- Automorphism: a structure-preserving change of basis; classification "up to automorphisms" means equivalent under such changes count as one.
- Normal form: a simplified standard representative of each equivalence class.
- Semisimple / nilpotent operator: linear maps that are, respectively, diagonalisable-type or eventually zero.
- Torus action: a continuous rescaling of coordinates used to identify equivalent solutions. · level: research-level

<details><summary>Original abstract</summary>

Up to automorphisms, we classify post-Lie algebra structures on the complex four-dimensional oscillator Lie algebra, which is solvable Lie algebras carrying bi-invariant Lorentzian metrics. We determine its derivation algebra and automorphism group, express the post-Lie identities as thirty polynomial equations in twenty coefficients. The classification is organized by the left multiplication associated with a generator of the centre. When this operator is nonzero, the identities force it to be either semisimple or nilpotent of square zero, and we obtain an irredundant list of normal forms. When it vanishes, we stratify the solution set by the diagonal parts of the left multiplications associated with the two noncentral generators of the derived ideal. The strata with one or two nonzero diagonal columns admit unique normal forms. For the remaining stratum, we describe the isomorphism classes by explicit torus actions on quotient vector spaces, together with the identifications induced by the second component of the automorphism group. These results give a complete description of the isomorphism classes without imposing an additional ansatz on the product.

</details>

### [Simple modules of restricted Lie algebras](https://arxiv.org/abs/2612.08351)
*Yu Shi* · `math.RT` · arXiv:2612.08351v1 · relevance 0.18

- **In one sentence**: The paper classifies simple modules of restricted Lie algebras in characteristic p > dim q, reduces them to a reductive Lie algebra via a matrix-algebra Morita-type functor, and derives corrected forms of the first and second Kac-Weisfeiler conjectures and Humphreys' conjecture for arbitrary p-maps, plus a partial proof of Kac's conjecture.</one_liner>
<parameter name="plain">This work is about the building blocks of symmetry-type structures (Lie algebras) when we do arithmetic modulo a prime p, where ordinary tools break down. The authors show that the simplest representations of a broad class of these structures can be matched, with a precise rule for dimensions, to those of a simpler reductive structure. From this they settle one long-standing conjecture and restate two others in corrected form.
- **Why it matters**: The Kac-Weisfeiler conjectures concern how the size of representations is constrained in positive characteristic, and the abstract says the first is now proved while the others hold once a corrected half-rank is used. Whether these results extend beyond the stated hypotheses (characteristic larger than the dimension, and the stated bounds on the group) is not addressed in the given text.</even>
<parameter name="background">- Lie algebra: a vector space with a bracket operation, encoding infinitesimal symmetries.
- Characteristic p: arithmetic modulo a prime p, where 1+1+...+1 (p times) equals 0.
- Restricted Lie algebra: a Lie algebra with an extra p-th power operation (a p-map).
- Simple module: a representation with no nontrivial proper subrepresentations; the basic building block of representations.
- Reductive group: a group like GL(n) whose representation theory is well understood.
- Nilradical: the largest nilpotent ideal, roughly the part that acts 'unipotently'.
- p-character: the linear-form data recording how the p-map acts; the key invariant used to sort modules.
- Half-rank d(v): half the rank of a skew form attached to a linear form; it measures how large a representation must be.
- Kac-Weisfeiler conjectures: bounds saying dimensions of simple modules are divisible by a power of p governed by this half-rank.
- Humphreys' conjecture and Kac's conjecture: related statements on representations and on subgroups of GL(E).
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Let $\mathfrak{q}$ be a restrictable Lie algebra over an algebraically closed field of characteristic $p>\dim\mathfrak{q}$. Then $\mathfrak{q}=(S\oplus T)\ltimes N$, with $N$ the nilradical and $S\oplus T$ the Lie algebra of a reductive group; $\mathfrak{q}$ has a $p$-map $P_0$ natural on $S\oplus T$ and zero on $N$; and every $p$-map is $P_0$ plus a central $p$-semilinear map. We classify the simple $\mathfrak{q}$-modules. For a linear form $v$ on a Lie algebra, let $d(v)$ be half the rank of the form $v([x,y])$. To every $u\in\mathfrak{q}^*$ we attach canonically the Lie algebra $\mathfrak{l}$ of a reductive group and a linear form $\psi$ on $\mathfrak{l}$, and prove that the simple $\mathfrak{l}$-modules with $p$-character $\psi$ correspond bijectively to the simple $\mathfrak{q}$-modules with $p$-character $u$ for $P_0$, with dimensions multiplied by $p^{d(u)-d(\psi)}$. This bijection comes from an exact, fully faithful functor induced by a surjection, with nilpotent kernel, of the reduced enveloping algebra of $\mathfrak{q}$ at $u$ onto a matrix algebra over that of $\mathfrak{l}$ at $\psi$. For another $p$-map $P$, the simple modules are the same, and an explicit surjective map $\mathfrak{q}^*\to\mathfrak{q}^*$ takes their $P_0$-characters to their $P$-characters. As corollaries we prove the first Kac-Weisfeiler conjecture, and we show that the second Kac-Weisfeiler conjecture and Humphreys' conjecture hold for every $p$-map once the half-rank $d(\chi)$ of a $p$-character $\chi$ is replaced by its corrected half-rank, the least $d(u)$ over the $P_0$-characters $u$ sent to $\chi$ by this map. This gives precise criteria for the original conjectures; for $P_0$, both original conjectures hold at every $p$-character. Finally, we prove Kac's conjecture for connected closed subgroups $G$ of $\mathrm{GL}(E)$ with $\dim G<p$ and $\dim E\le p$; the bound on $\dim E$ is sharp.

</details>

## Representation theory

### [Multicomponent bosonic hierarchies associated with affine and toroidal Lie algebras of type $A$](https://arxiv.org/abs/2612.10908)
*Yi Yang* · `math-ph` · arXiv:2612.10908v1 · relevance 0.10

- **In one sentence**: The paper builds affine and toroidal bosonic hierarchies of Hirota bilinear equations from level -1 charged-boson representations of sl_n-type Lie algebras, with multicomponent forms, a time-variable reduction for affine orbit vectors, and explicit tau-function solutions.
- **In plain words**: This paper works in the algebraic theory of symmetries of integrable equations, which are equations describing wave-like or flow-like systems that stay solvable. The authors start from a known algebraic structure (certain infinite-dimensional symmetry algebras) and translate it into families of nonlinear equations, written in a compact bilinear form. They report reducing these families to specific lower-order equations, including a cylindrical version of the KdV equation and Painlevé XXXIV, under stated assumptions, and they give explicit solutions built from group orbits.
- **Why it matters**: The work links abstract Lie algebra representations to concrete nonlinear differential equations and their special solutions, which is the kind of bridge that matters for integrable systems and random-matrix and special-function connections. The text does not show how far the results extend beyond the stated assumptions, so the scope of their significance is unclear from this abstract alone.
- **Background needed**: - Lie algebra: a mathematical structure describing continuous symmetries; sl_n is the family of traceless n-by-n matrix symmetries.
- Affine and toroidal Lie algebras: infinite-dimensional extensions of these symmetries, with extra loop or periodic parameters.
- Level: a fixed integer label on a representation that controls its structure; level -1 is the specific case used here.
- Boson representation: a way of realizing the algebra using bosonic (commuting) oscillator modes, here charged ones.
- Multicomponent form: splitting the modes into several groups indexed by a partition of n.
- Tau function: a scalar function whose logarithmic derivatives give the solutions of an integrable equation.
- Hirota bilinear equation: a compact polynomial-in-derivatives form of a nonlinear integrable equation.
- Time variables: parameters along which the solution flows; reducing them means restricting these flows.
- KdV equation: a classic nonlinear wave equation; Painlevé equations: nonlinear equations with special, non-elementary solutions. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we construct affine and toroidal bosonic hierarchies from level $-1$ charged-boson representations of affine Lie algebra $\widehat{\mathfrak{sl}}_n$ and toroidal Lie algebra $\mathfrak{sl}^{\mathrm{tor}}_n$. For each partition $[n_1,\ldots,n_N]$, relabelling the charged-boson modes yields their multicomponent forms. Applying multicomponent Friedan--Martinec--Shenker bosonization, we derive explicit Hirota bilinear equations. For affine orbit vectors $\tau_j$ with $|j|\leq n$, we establish a reduction of the time variables in the associated scalar tau functions. Under stated time assumptions, we derive low-order nonautonomous equations, including the cylindrical KdV and Painlev\'e XXXIV equations. We also construct explicit affine and toroidal tau-function solutions from group orbits.

</details>

### [Knizhnik--Zamolodchikov connection and a Kazhdan--Lusztig correspondence at admissible levels](https://arxiv.org/abs/2612.08440)
*Jianqi Liu, Xingting Wang* · `math.QA` · arXiv:2612.08440v1 · relevance 0.10

- **In one sentence**: The paper shows that the category of ordinary modules of the simple affine vertex operator algebra L_ℓ(g) at an admissible level is described by solutions of the KZ equations, and, for types A, D and E, is ribbon equivalent to semisimplified tilting modules of U_q(g) at a root of unity, which proves a conjecture of Creutzig, Huang and Yang in those types and (via a companion paper) in all types.
- **In plain words**: This paper is about a family of algebraic structures built from symmetries of physics-style models (Lie algebras at special "admissible" levels). It studies how the solutions of a differential equation, the Knizhnik-Zamolodchikov equations, encode the way these structures combine and move around each other. The authors show that these solutions match up with a different, well-studied family of objects from quantum algebra, and they prove this match in most cases, with the remaining cases handled by a companion paper.
- **Why it matters**: The result connects two areas that are usually studied separately: conformal field theory (vertex operator algebras and their differential equations) and quantum groups at roots of unity. It settles a conjecture of Creutzig, Huang and Yang across all finite-dimensional simple Lie algebras, though the full claim for the non-A, D, E types depends on the companion paper, which I have not seen.
- **Background needed**: - Lie algebra: a standard algebraic object encoding continuous symmetries, classified into types A, D, E and others.
- Affine Lie algebra and vertex operator algebra: an infinite-dimensional extension of a Lie algebra used in conformal field theory, a physics framework for two-dimensional systems.
- Admissible level: a special numerical parameter for which the vertex operator algebra has a well-behaved, tractable module theory.
- Knizhnik-Zamolodchikov (KZ) equations: differential equations whose solutions describe how the building blocks of the theory combine as points move in a configuration space.
- Braided tensor category: a collection of objects and maps that can be combined and reordered, with a rule for swapping neighbours; it captures the algebraic shadow of braiding strands.
- Quantum group at a root of unity and tilting modules: deformations of Lie algebra symmetry at a special complex number q; semisimplification is a standard way of discarding negligible objects.
- Ribbon equivalence: a structure-preserving equivalence between such categories that also respects twists, a notion of framing. · level: research-level

<details><summary>Original abstract</summary>

Let $g$ be a finite-dimensional simple Lie algebra, and let $\ell$ be an admissible level for the affine Lie algebra of $g$. In this paper, we study the Knizhnik-Zamolodchikov (KZ) connection on the vector bundles of coinvariants of the simple affine vertex operator algebra $L_\ell(g)$ over the configuration spaces $X_n$. We prove that the bundle of contracted products of ordinary $L_\ell(g)$-modules is the quotient of the trivial bundle with the KZ connection by an explicit flat subbundle, which is generated by the singular vectors. As a consequence, the morphism spaces of the braided tensor category $O_{\ell,Ord}$ of ordinary $L_\ell(g)$-modules are the spaces of solutions of the KZ equations that vanish on this subbundle, and the associativity isomorphisms and the braiding of $O_{\ell,Ord}$ are given by analytic continuation. As an application, for $g$ of type $A$, $D$ and $E$, we follow an idea of Finkelberg and show that the duality between the KZ connections at the shifted levels $\ell+h^\vee$ and $-\ell-h^\vee$ gives a ribbon equivalence between $O_{\ell,Ord}$ and the semisimplification of the category of tilting modules for the quantum group $U_q(g)$ at $q=e^{\pi i/(\ell+h^\vee)}$, which preserves the highest weights. This proves a conjecture of Creutzig, Huang and Yang in these types. For the other types, we obtain the same equivalence from the Kazhdan-Lusztig equivalence at the level $-\ell-2h^\vee$, which we prove in a forthcoming companion paper. Together, these results establish the conjecture of Creutzig, Huang and Yang for all finite-dimensional simple Lie algebras.

</details>

## Number theory

### [Cyclic Triple Covers of Elliptic Curves and a Hermitian Modular Fourfold I: The Prym Map](https://arxiv.org/abs/2612.10122)
*Ryunosuke Nakano* · `math.AG` · arXiv:2612.10122v1 · relevance 0.23

- **In one sentence**: The paper studies smooth cyclic triple covers of a varying complex elliptic curve branched at four points, showing that the polarized Prym variety with its automorphism determines the cover and identifying the moduli space with the complement of an irreducible divisor in a Hermitian modular fourfold.
- **In plain words**: The paper looks at a family of geometric objects: ways of stacking a three-sheeted "cover" over a doughnut-shaped curve, with the cover branching at four points. It shows that a related object, the Prym variety, carries enough information to pin down the cover, and that the full family of such covers can be described as a region inside a known higher-dimensional space. It also says that three specific equations, built from special functions on the Prym variety, recover the underlying curve and branch data.
- **Why it matters**: The result gives a concrete geometric description of a moduli space (the space of all such covers) through a Hermitian modular fourfold, a well-studied kind of object in arithmetic geometry. The text does not state wider applications, so any further connections are not established here.
- **Background needed**: - Elliptic curve: a smooth curve of genus one, the shape of a torus, often written in Hesse form.
- Cyclic triple cover: a map of curves where each point has three preimages, related by a cube-root symmetry.
- Branch points: points where the sheets of a cover come together.
- Prym variety: an abelian variety attached to a cover that captures the part not coming from the base curve.
- Moduli space: the space whose points parametrize isomorphism classes of a family of objects.
- Hermitian modular fourfold: a four-dimensional quotient of a complex domain by an arithmetic group, a type of symmetric space.
- Theta functions: special holomorphic functions on abelian varieties used to give explicit coordinates. · level: research-level

<details><summary>Original abstract</summary>

We study smooth cyclic triple covers of a complex elliptic curve that are branched at four points. Both the elliptic curve and the four branch points vary. We show that the polarized Prym variety with its induced automorphism determines the cover with its chosen deck generator. Moreover, the Prym map identifies the coarse moduli space of these covers with the complement of an irreducible divisor in a Hermitian modular fourfold. On a dense open subset of the moduli space, we recover the elliptic curve in Hesse form from three lines whose coefficients are values of theta functions on the Prym variety. These lines also recover the branch divisors and the cube root that defines the cover.

</details>

### [A classification of simple congruences for modular and mock modular forms of weights $1/2$ and $3/2$](https://arxiv.org/abs/2612.08983)
*Wei Wang* · `math.NT` · arXiv:2612.08983v1 · relevance 0.21

- **In one sentence**: Classifies which weight 1/2 and 3/2 (weakly holomorphic and mock) modular forms with rational coefficients have simple congruences at infinitely many primes, showing these are exactly unary theta series, and applies this to specific mock theta functions and the smallest parts function spt_omega.
- **In plain words**: The paper studies generating functions (infinite power series) whose coefficients follow patterns in number theory. A "simple congruence" means that, for a prime number, all coefficients on some fixed residue class of positions are divisible by that prime. The authors prove that only a specific family of series, called unary theta series, can have such patterns at infinitely many primes, and they determine all such patterns for several well-known functions.
- **Why it matters**: It gives a complete characterization in two weights, which is the kind of classification result that tells us exactly where a rare arithmetic pattern can occur. The connection to partition-type functions such as the smallest parts function suggests relevance to partition congruences, though the text itself does not go into those wider consequences.
- **Background needed**: - Power series (Fourier series): an infinite sum whose coefficients encode a counting or arithmetic sequence.
- Congruence modulo a prime: two integers are congruent if their difference is divisible by the prime; "vanishing modulo l" means all such coefficients are divisible by l.
- Modular forms: highly symmetric analytic functions; "weight" measures their transformation behaviour. Weakly holomorphic means they may have poles at cusps.
- Unary theta series: a simple family of series built from squares-type sums, the basic building blocks in weights 1/2 and 3/2.
- Mock modular forms: a generalization of modular forms whose failure to be modular is governed by a "shadow", itself a modular-type object.
- Mock theta functions: specific mock modular examples studied by Ramanujan, here f_R, omega, nu.
- Partition function variants: spt_omega counts a type of smallest parts in partitions. · level: research-level

<details><summary>Original abstract</summary>

A Fourier series has a simple congruence modulo a prime $\ell$ if its coefficients vanish modulo $\ell$ on some residue class modulo $\ell$. We prove that a weakly holomorphic modular form of weight $1/2$ or $3/2$ with rational Fourier coefficients admits simple congruences at infinitely many primes if and only if it is a linear combination of unary theta series. The same characterization holds for mock modular forms with rational Fourier coefficients whose shadows lie in the unary theta subspace. In both weights, we also study simple congruences for linear combinations of a fixed finite family of forms, allowing the scalars to depend on $\ell$. We apply our general results to determine all simple congruences for the third-order mock theta functions $f_{\mathrm R}$, $\omega$, and $\nu$, as well as for the smallest parts function $\spt_\omega$.

</details>

## Algebraic geometry

### [Semi-admissible toric resolution of Newton non-degenerate surface singularities](https://arxiv.org/abs/2612.11191)
*Christophe Eyral, Mutsuo Oka, \"Oznur Turhan* · `math.AG` · arXiv:2612.11191v1 · relevance 0.16

- **In one sentence**: The paper introduces a "semi-admissible" subdivision procedure for toric resolutions of Newton non-degenerate surface singularities, avoiding the non-compact exceptional divisors that standard admissible subdivisions produce in the non-convenient case.
- **In plain words**: The paper is about how to smooth out a certain kind of pointed or singular shape defined by polynomial equations, by cutting it up with a standard geometric tool called toric resolution. The usual method sometimes adds extra, unnecessary cutting steps when the shape is "non-convenient" (roughly, when it fails to meet one of the coordinate axes in the expected way). The authors propose a modified way of subdividing the relevant geometric diagram that avoids those extra steps while remaining practical to compute with.
- **Why it matters**: The text states only that the new procedure removes an unnecessary drawback of existing methods and stays efficient for computation; it does not give results or examples in the abstract. Its relevance lies in the practical computation of resolutions of singularities, though the text does not say what wider applications it may have.
- **Background needed**: - Singularity: a point where a geometric surface fails to be smooth, like the tip of a cone.
- Resolution of singularities: replacing a singular surface with a smooth one, usually by blowing up points and curves; the new pieces added are called exceptional divisors.
- Toric geometry: a way of studying shapes using lattice points and convex polygons (Newton diagrams) built from the exponents of a polynomial.
- Newton non-degenerate: a genericity condition on the polynomial's coefficients and its Newton diagram that makes the toric method work.
- Admissible vs. semi-admissible subdivision: ways of slicing the Newton diagram into cones that determine the blow-ups; "compact" pieces are the bounded, desirable ones. · level: research-level

<details><summary>Original abstract</summary>

Toric resolutions of Newton non-degenerate functions and surfaces with isolated singularities based on subdivisions of the dual Newton diagram (known as "admissible" subdivisions) typically produce non-compact exceptional divisors in the non-convenient case, thereby introducing unnecessary blow-ups in the resolution of the surface singularity. In the present paper, we introduce a new subdivision procedure, which we refer to as the "semi-admissible subdivision procedure", that overcomes this drawback and is still well-suited to effective computations.

</details>

### [Tropical algebraic dimensions](https://arxiv.org/abs/2612.08734)
*Shu Kawaguchi, Kazuhiko Yamaki* · `math.AG` · arXiv:2612.08734v1 · relevance 0.15

- **In one sentence**: The paper defines tropical algebraic dimension for certain polyhedral spaces via a tropical version of algebraic independence, and shows that smooth compact irreducible tropical varieties of every dimension n ≥ 2 can realize every tropical algebraic dimension from 0 to n, using real tori with integral structures and universal tropical abelian varieties.
- **In plain words**: Tropical geometry replaces ordinary algebraic shapes with piecewise-linear skeletons made of straight line segments and flat polygonal pieces. This paper sets up a notion of "dimension" for such skeletons, based on a tropical analogue of algebraic independence (whether quantities can be varied freely without satisfying a hidden polynomial relation). The authors show that for each dimension n of at least 2 and each value k from 0 to n, there is a compact, smooth, irreducible tropical variety of dimension n whose tropical algebraic dimension equals k.
- **Why it matters**: The result shows that this new dimension invariant does not always match the ordinary dimension, which is a useful fact for understanding how tropical objects differ from their classical counterparts. The text does not say how widely the notion will be used, so its broader significance is unclear from this abstract alone.
- **Background needed**: - Algebraic variety: the solution set of a system of polynomial equations, and its dimension (number of free parameters).
- Algebraic independence: a set of quantities is independent if no nonzero polynomial relation holds among them; the maximal size of such a set measures an object's algebraic dimension.
- Tropicalization: a limiting process that turns polynomial equations into piecewise-linear equations, producing a polyhedral skeleton.
- Polyhedral space / tropical variety: a space built from flat polyhedral pieces glued together, the tropical analogue of a variety.
- Irreducible, smooth, compact: the object cannot be split into smaller pieces, has no singular points, and is bounded.
- Real torus and abelian variety: standard examples of group-like spaces; "integral structure" refers to a lattice-based way of defining them. · level: research-level

<details><summary>Original abstract</summary>

Translating algebraic independence into tropical language yields the notion of tropical algebraic independence. Using this, we introduce the notion of tropical algebraic dimensions for certain classes of polyhedral spaces. A compact irreducible polyhedral curve has tropical algebraic dimension one, while the tropicalization of an irreducible projective variety of dimension $n$ has tropical algebraic dimension $n$. For any $n \geq 2$ and $0 \leq k \leq n$, we show the existence of a compact irreducible smooth tropical variety of dimension $n$ with tropical algebraic dimension $k$. In fact, such examples are given by real tori with integral structures. A key ingredient of the proof is universal tropical abelian varieties under real tori with integral structures, which are also of independent interest.

</details>

## Topology

### [Hard knot diagrams and hard triangulations](https://arxiv.org/abs/2612.08508)
*Alexander He, Corentin Lunel* · `cs.CG` · arXiv:2612.08508v1 · relevance 0.10

- **In one sentence**: The paper gives procedures that generate knot diagrams and triangulations of the solid torus and 3-sphere that are hard for Regina and SnapPy to simplify, including 8720 one-vertex 3-sphere triangulations that counter Burton's excess-height-2 conjecture.
- **In plain words**: This paper is about knots, which are tangled loops drawn as diagrams, and about triangulations, which are ways of cutting shapes into small triangles and tetrahedra. Software is used to simplify these diagrams and triangulations, and the authors build inputs that are hard for that software to simplify. They also share thousands of these hard examples in a public repository.
- **Why it matters**: Simplification is a basic task in low-dimensional topology, so inputs that stump standard software are useful test cases and show the limits of current heuristics. The reported 8720 counterexamples to Burton's conjecture, if confirmed, would directly bear on that conjecture about 3-spheres.
- **Background needed**: - Knot diagram: a 2D drawing of a knot with crossings; a knot is a closed loop tangled in 3D space.
- Reidemeister moves: local rewrites of a diagram that keep the knot the same; simplifying means reducing crossings using these moves.
- Trivial (unknot): a knot that can be untangled into a plain circle.
- Triangulation: a decomposition of a 3D space into tetrahedra glued along faces.
- Solid torus and 3-sphere: standard 3D spaces; the 3-sphere is the higher-dimensional analogue of a sphere.
- Excess height: a complexity measure for triangulations used in simplification algorithms (described in the full paper, not in this text).
- Regina and SnapPy: widely used software packages for working with triangulations and knots. · level: research-level

<details><summary>Original abstract</summary>

It is widely known that there exist diagrams of knots which require additional crossings to be simplified using Reidemeister moves. However, these diagrams are hard only in theory, and experimentally they are easily handled by long-refined heuristics. In this work, we provide procedures to generate diagrams of knots, including the trivial knot, that are hard in theory, and also hard in practice for the state-of-the-art software packages Regina and SnapPy. Furthermore, we exhibit the first ever experimentally hard triangulations of the solid torus and the $3$-sphere, together with procedures to generate them; this includes $8720$ triangulations which are counterexamples to Burton's conjecture that all $1$-vertex $3$-spheres can be simplified using excess height at most $2$. We compile thousands of such hard instances, together with implementations of our procedures, in a public repository.

</details>

### [Generation of Rational Hyperbolic Surfaces](https://arxiv.org/abs/2612.08907)
*Vincent Despr\'e, Auguste H. Gezalyan, Benedikt Kolbe et al.* · `cs.CG` · arXiv:2612.08907v1 · relevance 0.10

- **In one sentence**: The paper gives an exact-arithmetic method, implemented in CGAL, for generating fundamental polygons of closed genus-g (g ≥ 2) hyperbolic surfaces in the Poincaré disk, using Keen-style parametrized generators, and studies how translation length affects the resulting one-vertex Delaunay triangulations.
- **In plain words**: The paper describes a way to build exact, computer-checkable models of curved "hyperbolic" surfaces, the kind with negative curvature and several handles, drawn inside a disk. The surface is described by a polygon whose corners are found by repeatedly applying a set of carefully chosen geometric motions. The authors tested how the size of these motions affects the shape of the triangulations (meshes) built on those surfaces.
- **Why it matters**: Having exact rational coordinates for many test surfaces can help researchers in computational geometry and triangulation studies check ideas without rounding errors. The text reports that very large motion sizes stop changing the results much, but it does not claim wider impact beyond this setting.
- **Background needed**: - Hyperbolic surface: a closed surface with constant negative curvature, such as a pretzel-like shape with g holes (genus g).
- Poincaré disk model: a way to draw the whole hyperbolic plane inside a circle.
- Fundamental domain/polygon: a single polygon whose edge-pairings tile the surface.
- Fuchsian group: a group of hyperbolic motions that acts on the disk and yields the surface.
- Translation length: how far a hyperbolic motion shifts points along its axis.
- Delaunay triangulation: a mesh built so that each triangle's circumcircle contains no other vertices; a one-vertex version uses a single point.
- Moduli space: the space of all hyperbolic surfaces of a given genus, up to shape-preserving changes.
- Exact arithmetic: calculations with rational numbers rather than rounded decimals. · level: research-level

<details><summary>Original abstract</summary>

We present a practical method for generating fundamental domains of closed hyperbolic surfaces of genus $g\geq 2$ in the Poincar\'e disk model. Our construction is inspired by Keen's approach to canonical polygons for Fuchsian groups and uses parametrized hyperbolic generators whose translation axes have endpoints distributed around the boundary of the disk. Given a translation length range, we construct corresponding generators and obtain the vertices of a fundamental polygon by successively applying them from a given point according to the surface-group relation. The construction has both rational coordinates and matrix coefficients and is designed with exact arithmetic. We implemented the method using the CGAL library and conducted experiments to study the influence of the translation length on the generated surfaces. The results show that while sufficiently large translation lengths are needed to obtain valid configurations, further increases in translation length have little influence on the geometric characteristics of the resulting one-vertex Delaunay triangulations. We explain that the construction densely explores a restricted, non-degenerate region of the moduli space of hyperbolic surfaces. Our approach provides a simple and effective way to generate exact geometric instances of hyperbolic surfaces for the study of triangulations and other computational geometry problems.

</details>

## Dynamical systems

### [Weighted Entropy and Pressure of Induced Amenable Group Actions](https://arxiv.org/abs/2612.10441)
*Xiaochen Wang* · `math.DS` · arXiv:2612.10441v1 · relevance 0.14

- **In one sentence**: Establishes minimum/maximum weighted measure-theoretic entropies, barycentric pressure formulas, and zero-infinity dichotomies for weighted entropy on finite factor towers of amenable group actions, including a Z-action case and a counterexample for Feng-Huang weighted entropy of subsets.
- **In plain words**: This paper studies how chaotic or complicated a symmetry-driven system is, when each step of the system is scored with weights and the system is viewed through a stack of simpler systems mapped onto one another. The authors work out the smallest and largest possible weighted entropy (a measure of how spread out or unpredictable behaviour is) for given average points, and give exact formulas for a related quantity called pressure. They also show that, in several settings, the weighted entropy is either zero or infinite, and they note one case where the expected zero result fails.
- **Why it matters**: The text is a technical abstract and gives no applications, so its importance is hard to judge from it alone. It belongs to the study of entropy and pressure for group actions, a framework that links dynamical systems, probability and thermodynamic-style formalism; the weighted version is a generalization of established notions.
- **Background needed**: - A group action: a way a group (here countable, amenable, i.e. averageable in a precise sense) moves the points of a space around.
- Entropy: a number measuring how much new information or unpredictability a system generates over time.
- Factor map / factor tower: a structured mapping from a system onto a simpler system, stacked in layers.
- Empirical measure: the probability distribution formed by the points visited in a sample of fixed size.
- Barycenter: the average (center of mass) of a probability measure.
- Pressure: a generalization of entropy that incorporates a weighting function (potential), borrowed from statistical physics.
- Zero-infinity dichotomy: the quantity can only be either zero or infinite, with nothing in between. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a countably infinite discrete amenable group, and let $\mathbf X$ be a finite factor tower of compact metrizable $G$-systems. For nonnegative weights with a positive first weight, we determine the minimum and maximum weighted measure-theoretic entropies at a prescribed barycenter on empirical measure towers with a fixed sample size, and we obtain exact pressure formulas for barycentric potentials. We establish the zero--infinity dichotomy for the weighted topological entropy of the induced tower and classify its weighted pressure. For $\mathbb Z$-actions with a single factor map, we prove that the zero--infinity dichotomy of covering weighted entropy of subsets is preserved. For the Feng--Huang weighted entropy of subsets on finite towers, we illustrate that zero weighted entropy result no longer holds.

</details>

### [On the Dynamical Information Contained in Finite Koopman Models](https://arxiv.org/abs/2612.09023)
*Derek DeSantis, Yen Ting Lin* · `math.DS` · arXiv:2612.09023v1 · relevance 0.14

- **In one sentence**: The paper asks which dynamical properties (ergodicity, weak mixing, rotation factors, entropy) can actually be recovered from a fixed finite-dimensional Koopman model, showing that some can be certified while entropy is generally not identified except under restricted classes of baker maps.
- **In plain words**: Scientists often approximate a system's behaviour with a finite table of numbers derived from its Koopman operator, which tracks how measurements of the system evolve over time. This paper asks which facts about the underlying system such a finite table can really reveal, since converging to the full operator does not guarantee that. The authors find that some properties, such as failure of ergodicity or weak mixing, can be certified from a finite model, but that for general classes of systems the model cannot pin down entropy, a measure of how unpredictable the dynamics are.
- **Why it matters**: It cautions that good approximation of a system does not automatically license every conclusion drawn from a finite Koopman model, which matters for data-driven analysis. The text does not indicate direct applications beyond this theoretical framing, and its broader impact is hard to judge from the abstract alone.
- **Background needed**: - Dynamical system: a rule that evolves states over time, here studied in a measure-preserving setting (volume or probability is conserved).
- Koopman operator: a linear operator that acts on measurement functions (observables) rather than on states, tracking how they change along the dynamics.
- Finite Koopman model: a finite-dimensional matrix-like approximation of that operator, built on a chosen finite set of observables.
- Ergodicity and weak mixing: properties saying a system, over long times, explores its space thoroughly and forgets its starting point, in graded strengths.
- Kolmogorov–Sinai entropy: a number measuring the rate at which a system produces new information, i.e. its unpredictability.
- Baker map: a standard toy model of chaotic stretching and folding on a square, used as a test case. · level: research-level

<details><summary>Original abstract</summary>

Finite-dimensional approximations of the Koopman operator are widely used to study dynamical systems from data. However, convergence of these approximations to the full Koopman operator does not establish which dynamical properties can be recovered from a fixed finite model. In this work, we formulate a notion of dynamical identification for measure-preserving transformations, asking whether transformations within an admissible class that have identical finite Koopman models necessarily agree on a given dynamical quantity. We first show that a finite Koopman model determines the largest Koopman-invariant subspace contained in its observable space and the action of the Koopman operator on that subspace. These results yield finite certificates for the failure of ergodicity and weak mixing, as well as the identification of common compact rotation factors. In contrast, we show that, for every prescribed finite-dimensional observable space on the unit square, there exists a finite Koopman model compatible with automorphisms of every finite nonnegative Kolmogorov--Sinai entropy. This ambiguity persists even when finitely many exact lagged compressions are retained. However, by restricting the admissible class to generalized affine baker maps with a bounded number of branches, we show that a fixed polynomial observable space identifies entropy through the eigenvalues of the finite model. Together, these results demonstrate that dynamical identification depends jointly on the admissible class, the choice of observable space, and the dynamical quantity of interest. This work advocates for a complementary direction of research in Koopman theory centered on establishing which questions about dynamical systems finite Koopman models can answer, and under what assumptions their use is justified.

</details>

## Combinatorics

### [The maximum degree of H-free process](https://arxiv.org/abs/2612.09053)
*Changxiang He* · `math.CO` · arXiv:2612.09053v1 · relevance 0.17

- **In one sentence**: The paper proves the Bollobás–Riordan-era conjecture (as stated in the text, following Invent. Math. 2010) that, for strictly 2-balanced H, the maximum degree of the random maximal H-free graph produced by the H-free process is of the same order n^{1-(v_H-2)/(e_H-1)}(log n)^{1/(e_H-1)} as the known minimum-degree lower bound.
- **In plain words**: Start with n dots and add lines between them one at a time at random, but never add a line that completes a forbidden small shape H. The paper studies how many lines the most-connected dot ends up with at the end of this process. It confirms a conjecture that this maximum is bounded by a specific size, matching the known lower bound on the least-connected dot up to a constant.
- **Why it matters**: It settles a question left open by an earlier influential study of this random process, giving a tight picture of how evenly edges spread across vertices. The text does not discuss wider applications, so any connection beyond extremal and probabilistic graph theory is unclear from the text alone.
- **Background needed**: - Graph: vertices (dots) joined by edges (lines).
- Degree of a vertex: how many edges touch it.
- H-free graph: a graph containing no copy of a fixed small graph H.
- Random graph process: building a graph by adding random edges one at a time, under a rule.
- Strictly 2-balanced H: a technical condition on how densely the subgraphs of H are connected; it limits which H are covered.
- With high probability: the statement holds with probability tending to 1 as n grows.
- Logarithm and exponent notation: (log n) is a slowly growing function; the exponents depend on v_H (number of vertices of H) and e_H (number of edges of H).
- Conjecture: a claim believed true but unproven until this paper. · level: research-level

<details><summary>Original abstract</summary>

The $H$-free process, for some fixed graph $H$, is the random graph process defined by starting with an empty graph on $n$ vertices and then adding edges one at a time, chosen uniformly at random subject to the constraint that no $H$ subgraph is formed. Let $G$ be the random maximal $H$-free graph obtained at the end of the process. When $H$ is strictly $2$ -balanced, (\textit{ Invent. Math.} 181(2010), 291- 336 ) showed that for some $c> 0$, with high probability as $n\to\infty$, the minimum degree in $G$ is at least $cn^{1-\frac{v_H-2}{e_H-1}}(\log n)^{\frac{1}{e_H-1}}$, and conjectured that the maximum degree $\Delta(G)\leq c_Hn^{1-\frac{v_H-2}{e_H-1}}(\log n)^{\frac{1}{e_H-1}}$, where $c_H$ is a constant depending only on $H$. In this paper, we verify this conjecture.

</details>

### [Difference families of block size $6$ over non-abelian groups](https://arxiv.org/abs/2612.11212)
*Xiao-Nan Lu* · `math.CO` · arXiv:2612.11212v1 · relevance 0.13

- **In one sentence**: Studies difference families with block size 6 over odd-order groups, showing non-abelian groups are required and building new point-regular and 1-rotational Steiner systems S(2,6,v) for many orders.
- **In plain words**: This paper is about arranging items into small groups of six so that every pair of items appears together in exactly one group, a classic puzzle in combinatorial design. The authors show that, for this block size, the underlying symmetry group has to be non-abelian (the order of operations matters), unlike smaller block sizes. They then construct such arrangements for 15 new sizes of the total set and for 17 new sizes of a related symmetric variant, including ten orders that a standard handbook had listed as unsolved.
- **Why it matters**: It settles existence questions for these designs below 1000 points by combining new constructions with nonexistence results, which is a concrete, checkable advance in a well-studied area. Its reach beyond combinatorial design theory is not stated in the text.
- **Background needed**: - Steiner system S(2,k,v): a collection of k-element blocks on v points where every pair of points lies in exactly one block.
- Difference family: a way to build such a design from a group by taking differences of base blocks, which makes the construction systematic.
- Abelian vs non-abelian group: abelian groups commute (a*b = b*a); non-abelian groups do not.
- Point-regular and 1-rotational: two symmetry conditions that the designs are required to satisfy.
- Non-normal subgroup: a subgroup that is not preserved under conjugation by the whole group.
- Handbook of Combinatorial Designs: a standard reference listing known and open cases. · level: research-level

<details><summary>Original abstract</summary>

We study (relative) difference families of block size $6$ over groups of odd order. Such difference families give point-regular Steiner systems $S(2,6,v)$ with $v \equiv 21 \pmod{30}$ and $1$-rotational ones with $v \equiv 16 \pmod{30}$. In these two cases, short base blocks are unavoidable. We show that every short base block is a union of two cosets of a non-normal subgroup of order $3$. In contrast to block sizes $3$, $4$, and $5$, the group must be non-abelian. We also determine which odd integers are orders of groups with a non-normal subgroup of order $3$. We construct point-regular designs for $15$ new orders and $1$-rotational designs for $17$ new orders. These include the orders $v \in \{231,286,316,351,376,406,471,646,651,676\}$, which were listed as unsolved in the Handbook of Combinatorial Designs (2007). Together with nonexistence results, our constructions determine the existence of both types of designs for $v<1000$. For $A$ trivial or $A=\mathbb{Z}_5$, we determine the prime powers $q$ for which there is a difference family with only full base blocks over $A \times(\mathbb{F}_q \rtimes \mathbb{Z}_3)$ relative to the subgroup $A \times \mathbb{Z}_3$. A recursive construction based on these difference families then yields point-regular designs over $\mathbb{F}_q \rtimes \mathbb{Z}_3$ for infinitely many $q \equiv 7 \pmod{30}$ and $1$-rotational designs over $\mathbb{Z}_5 \times(\mathbb{F}_q \rtimes \mathbb{Z}_3)$ for infinitely many $q \equiv 1 \pmod 6$, and more generally over $R \rtimes \mathbb{Z}_3$ and $\mathbb{Z}_5 \times(R \rtimes \mathbb{Z}_3)$, where $R$ is a product of finite fields.

</details>

## Numerical analysis

### [Numerical Approximation of Quasilinear Hyperbolic Problems: A Comparison of PINNs and HHT-$\alpha$ Finite Element Methods](https://arxiv.org/abs/2612.08037)
*Ram Manohar, S. M. Mallikarjunaiah* · `math.NA` · arXiv:2612.08037v1 · relevance 0.15

- **In one sentence**: The paper compares a finite element method with HHT-α time integration against physics-informed neural networks (PINNs) for solving one-dimensional quasilinear hyperbolic problems from dynamic strain-limiting elasticity, using manufactured solutions with Dirichlet boundary conditions.
- **In plain words**: The paper looks at how to compute approximate solutions to a family of nonlinear wave-type equations that describe how a material vibrates when its strain (stretching) is limited. Two different computer methods are tried: a standard grid-based approach with a special time-stepping rule, and a neural network trained to satisfy the governing equations. The authors report that both methods agree well with known exact solutions on test problems.
- **Why it matters**: Reliable numerical tools for nonlinear wave equations matter for modelling materials under large or fast loads, and the paper gives a direct side-by-side comparison of a classical method and a neural-network method. The text reports only test cases built from manufactured solutions in one dimension, so its relevance to realistic three-dimensional problems is not shown here.
- **Background needed**: - Hyperbolic equations: partial differential equations describing waves and vibrations that travel through a medium.
- Quasilinear: the highest-order terms depend on the unknown solution itself, so the equation is nonlinear.
- Strain-limiting elasticity: a material model in which stress stays bounded even when strain grows, unlike classical elasticity.
- Finite element method: splits a domain into small pieces and approximates the solution piecewise on them.
- HHT-α scheme: a time-stepping rule that damps spurious high-frequency oscillations while keeping accuracy.
- Lifting technique: rewrites a problem with nonzero boundary values into one with zero boundary values.
- Newton's method: an iterative way to solve nonlinear equations.
- PINN: a neural network trained by penalising violations of the governing equations and boundary conditions.
- Convergence order: how quickly the error shrinks as the mesh is refined; second order in L2 and first order in H1 seminorm are reported. · level: research-level

<details><summary>Original abstract</summary>

The numerical approximation of a class of quasilinear hyperbolic problems occurring in dynamic strain-limiting elasticity is investigated in this article. To address these problems, two computational approaches are employed: a finite element technique combined with the Hilber-Hughes-Taylor ($HHT-\alpha$) time-integration scheme and a physics-informed neural network ($PINN$) technique. Furthermore, the lifting technique is utilized for the nonhomogeneous Dirichlet boundary value problem, and spatial discretization is performed using continuous piecewise linear elements. Newton's method is applied to solve the resulting nonlinear algebraic systems. The efficiency of the proposed $HHT-\alpha$ techniques is demonstrated for two manufactured solutions with both homogeneous and nonhomogeneous Dirichlet boundary conditions, exhibiting good agreement with exact solutions in key quantities such as displacement, velocity, acceleration, strain, stress, tangent wave speed, and mechanical energies. Additionally, roughly second-order convergence in the spatial $L^2$-norm is revealed by the finite element findings, whereas first-order convergence is observed in the $H^1$-seminorm. Excellent agreement with precise solutions is achieved by the PINN approximations, and the effects of network width and collocation points on approximation precision are highlighted through learning history and sensitivity investigations. Finally, the performance of both strategies in resolving the one-dimensional nonlinear strain-limiting elastodynamic challenges discussed in this investigation is confirmed by the numerical results.

</details>

### [Uncertainty quantification for nonlocal traffic flow: Sensitivity analysis and polynomial chaos methods](https://arxiv.org/abs/2612.09910)
*Jan Friedrich, Simone G\"ottlich, Elisa Iacomini et al.* · `math.NA` · arXiv:2612.09910v1 · relevance 0.14

- **In one sentence**: The paper applies generalized polynomial chaos methods (stochastic Galerkin and stochastic collocation) to a nonlocal traffic flow model with uncertain parameters, proving differentiability in the parameter and a first-order convergence rate for truncated Legendre expansions.
- **In plain words**: Traffic models use data and settings that are never known exactly, so their forecasts carry uncertainty. This paper studies how that uncertainty spreads through a particular traffic model that looks at traffic over a neighbourhood of nearby road conditions rather than a single point. The authors show the model's solution changes smoothly with the uncertain setting, and their numerical tests show two standard uncertainty-tracking techniques converge quickly when the dependence is smooth.
- **Why it matters**: Reliable traffic forecasts need known error bars, and this work gives mathematical support for using polynomial expansions to estimate them for a nonlocal model. The text does not say how these results would be used in practical traffic management, so that link remains unclear.
- **Background needed**: - Traffic flow model: equations describing how vehicle density evolves along a road over time.
- Nonlocal model: the rate of change at a point depends on conditions in a surrounding region, not just the point itself.
- Uncertainty quantification: estimating how uncertain inputs (parameters) affect the output.
- Generalized polynomial chaos (gPC): representing a quantity that depends on a random input as a sum of orthogonal polynomials in that input.
- Legendre polynomials: a specific family of polynomials used when the random input is uniformly distributed.
- Stochastic Galerkin vs. stochastic collocation: two ways to compute the polynomial coefficients; one builds a coupled system of equations, the other samples the model at chosen points.
- Hyperbolic equations: partial differential equations describing wave-like transport, such as traffic jams moving along a road.
- Convergence rate: how quickly the approximation error shrinks as more polynomial terms are used. · level: research-level

<details><summary>Original abstract</summary>

Traffic flow models depend on data and parameters that are inherently uncertain, so assessing the reliability of model forecasts requires understanding how this uncertainty propagates. In this work, we consider a nonlocal traffic flow model and focus on its approximation by generalized polynomial chaos methods. We show that the solution is differentiable with respect to the uncertain parameter. For a uniformly distributed parameter, this yields a first-order convergence rate for the truncated Legendre gPC expansion. Moreover, we consider both the stochastic Galerkin method and stochastic collocation with quadrature-based computation of the coefficients, and show that the stochastic Galerkin system consists of a symmetric hyperbolic principal part and a nonlocal term without derivatives of the modes. Numerical experiments show fast convergence of both methods when the dependence on the parameters is smooth.

</details>

## Logic and foundations

### [A solution to the Erd\H{o}s-Evans-Welsh problem](https://arxiv.org/abs/2612.09330)
*G Conant, J Freitag, D Mubayi et al.* · `math.CO` · arXiv:2612.09330v1 · relevance 0.13

- **In one sentence**: The paper proves that every finite partial projective plane embeds in a finite projective plane, answering a question posed by Evans, Welsh and Erdős, and confirms a stronger conjecture of Moorhouse and Williford.
- **In plain words**: The paper settles a long-open question about geometric structures called finite planes: whether a small, incomplete version of such a plane can always be filled in to form a complete one. The authors prove that it always can. The text also says the proof was found with help from ChatGPT and uses a known construction from the theory of semifields.
- **Why it matters**: The question had been open since 1960 and was raised again by Welsh and Erdős, so a full resolution is of interest to specialists in combinatorics and logic. The text also links the result to a model-theory description of "existentially closed" projective planes, though the text does not say more about wider applications.
- **Background needed**: - A projective plane: a set of points and lines where any two lines meet in exactly one point and any two points lie on exactly one line.
- A finite partial plane: an incomplete version of such a structure, where some required points or lines are missing.
- Embedding: showing that the partial structure fits inside a complete one without changing the parts that are already there.
- Semifield: an algebraic structure similar to a number field but with some properties relaxed; used here as a building tool.
- Model theory: the branch of logic that studies which mathematical structures satisfy a given set of statements.
- Existentially closed: a structure that already contains solutions to every finite extension question of a certain type. · level: research-level

<details><summary>Original abstract</summary>

We prove that any finite partial plane embeds in a finite projective plane. This answers a question asked by Evans in 1960, Welsh in 1976, and Erd\H{o}s in 1979. The proof also confirms a stronger conjecture of Moorhouse and Williford from 2009. Via work of the first author and Kruckman, we obtain a prime model for the theory of existentially closed projective planes. The proof of the main result was found with ChatGPT and uses a semifield construction due to Kantor and Williams.

</details>

### [On computability-theoretic aspects of infinite pictures](https://arxiv.org/abs/2612.09734)
*Nikolay Bazhenov, Manat Mustafa, Nuraly Yerimbet* · `math.LO` · arXiv:2612.09734v1 · relevance 0.11

- **In one sentence**: The paper classifies, using index sets from modern computability theory, how hard it is to decide whether infinite one- and two-dimensional patterns (periodic, quasiperiodic, multi-scale quasiperiodic, coverable) have these repetition properties, and shows the first-order theory of the coverability poset of finite pictures is undecidable.</one_liner>
<parameter name="plain">The paper studies repeating patterns in long sequences and grids of symbols, where a pattern counts as repetitive if smaller copies of a common block can cover the whole thing, even with overlaps. It asks how hard it is, in the sense of computability, to recognise such repetitive infinite words and pictures. It also shows that a certain logical theory about the collection of finite two-dimensional pictures, ordered by this covering relation, cannot be decided by any algorithm.</plain>
<possibly_wrong_placeholder>
</possibly_wrong_placeholder>
<why>Repetition structure underlies data compression and pattern analysis, so knowing the exact computational difficulty of recognising it clarifies what can be done algorithmically. The text does not indicate applications beyond this theoretical setting, so the practical reach is unclear.</why>
<background>- Infinite word: a sequence of symbols with no end, such as a string that continues forever.
- Periodic word: a sequence that repeats one block over and over.
- Quasiperiodic (coverable) word: a sequence that can be covered by copies of a shorter block, where copies may overlap.
- Infinite picture: a two-dimensional grid of symbols extended without bound.
- Computability theory: the study of which questions a computer can answer in principle; "index sets" measure how hard a class of objects is to identify.
- Poset: a set with a partial order, here finite pictures ordered by coverability.
- First-order theory undecidable: no algorithm can settle every true-or-false statement of a certain logical form about that structure.</background>
<difficulty>research-level</difficulty>
</invoke>

<details><summary>Original abstract</summary>

Repetitions play an important role in the compact representation of symbolic data. Coverability (or quasiperiodicity) captures a form of repetition in which occurrences of a common pattern may overlap. In this paper we investigate two-dimensional coverability for infinite pictures from the viewpoint of modern computability theory. We use the index sets technique to find the computability-theoretic complexity of the following classes of right-infinite words: periodic words, quasiperiodic words, multi-scale quasiperiodic words. We extend these results to coverable and multi-scale coverable infinite pictures. We also consider algebraic and structural properties of the poset of all finite two-dimensional pictures with respect to the coverability relation. In particular, we prove that the first-order theory of this poset is undecidable.

</details>

## Mathematical physics

### [Reduction and superselection of General Relativity on a null surface with boundary](https://arxiv.org/abs/2612.10036)
*Oleksandra Hrytseniak, Luca Mrini, Aldo Riello et al.* · `math-ph` · arXiv:2612.10036v1 · relevance 0.12

- **In one sentence**: Applies Kijowski–Tulczyjew covariant phase space and Hamiltonian reduction by stages to General Relativity on a null hypersurface with boundary, comparing three corner-term choices and deriving a partial Poisson structure on the fully reduced space with leaves labelled by coadjoint orbits of corner diffeomorphisms and Carrollian boosts.</one_liner>
<parameter name="plain">This paper studies the mathematical structure of gravity restricted to a special kind of surface, a "null" surface, which is the light-like boundary of a region of spacetime, with edges (corners). The authors build the space of all possible states of gravity on that surface and then remove redundant freedoms in stages, the way one removes symmetries to get a cleaner description. They report that three commonly used ways of handling the edges give equivalent spaces, up to a relabelling of the group of edge transformations.
- **Why it matters**: Null boundaries are used in approaches to gravitational edge modes, horizons and holography, so a clean, carefully reduced phase space is a useful foundation for those studies. The text itself does not claim consequences beyond the mathematical structure, so its wider relevance is something I cannot judge from this excerpt alone.</ringbreak>
<parameter name="background">- Phase space: the space of all possible states of a physical system, with a geometric structure (symplectic form) that governs how states evolve.
- Hamiltonian reduction: removing redundant variables generated by symmetries or constraints to obtain the physically meaningful space.
- Null (light-like) surface: a surface whose normal direction is lightlike, like a light cone; it has degenerate geometry, which is why it needs special treatment.
- Corners: the edges where a boundary surface meets another boundary; corner terms are extra pieces added to the symplectic form there.
- Carrollian boosts: the symmetry group of null surfaces, a limit of ordinary Lorentz boosts where light speed goes to zero.
- Coadjoint orbits, Lie algebroids, Poisson manifolds: standard geometric tools for symmetry-reduced spaces; a Poisson structure gives a bracket on functions, and a partial Poisson structure is one defined only on part of the space.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

We compute the fully reduced phase space of General Relativity on null hypersurfaces with boundary using the Kijowski--Tulczyjew (KT) procedure and Hamiltonian reduction by stages. We find that, for the main choices of corner terms for the codimension $1$ presymplectic form considered in the literature (Dirichlet, Iyer--Wald and ADM-compatible) the resulting KT symplectic spaces of kinematical codimension $1$ configurations are equivariantly symplectomorphic up to an identification of the respective flux groups. The resulting symplectic space admits a Hamiltonian action, setting up Hamiltonian reduction by stages of the Raychaudhuri and the Damour constraints, including reduction by the action of residual corner Carrollian boosts. The first-stage reduced space is weakly symplectic. Under regularity assumptions, the fully reduced phase space is given the structure of a partial Poisson manifold, whose admissible leaves are weakly symplectic and are labelled, at each of the two corners, by coadjoint orbits of the flux group $\mathrm{Diff}(S^2)\ltimes C^\infty(S^2)$ of corner diffeomorphisms and Carrollian boosts. Finally, we provide a description of reduction in terms of Hamiltonian Lie algebroids.

</details>

### [A q-deformed Hamiltonian for the one-dimensional Ising model](https://arxiv.org/abs/2612.08472)
*Ignacio S. Gomez, Ian de Jesus Fontenele Lopes* · `math-ph` · arXiv:2612.08472v1 · relevance 0.08

- **In one sentence**: The paper proposes a q-deformed one-dimensional Ising Hamiltonian built from the q-sum of nonextensive statistics, keeps the ordinary Boltzmann factor, and resums the finite periodic chain's zero-field expansion into sectors labeled by even numbers of domain walls.
- **In plain words**: The paper modifies the standard energy formula for a simple chain of magnetic spins, the one-dimensional Ising model, using a mathematical rule from "nonextensive" statistics (a generalization of ordinary statistical physics). The authors expand the resulting Boltzmann factor into a series of traces of small 2×2 matrices and, at zero field, sum that series exactly into a finite sum over domain-wall sectors. They report that this reduces the 2^N configurations of N spins to floor(N/2)+1 sectors, and that the ordinary Ising partition function is recovered when the deformation parameter q goes to 1.
- **Why it matters**: The work is a finite-size analytic framework, and the text presents it as groundwork for later studies of magnetization, nonextensivity and thermodynamic scaling; it does not report any physical result or comparison with data. Its relevance beyond this model is not established in the text.
- **Background needed**: - Ising model: a chain of spins (up or down) where neighboring spins prefer to align; energy is a sum over bonds.
- Partition function: a sum over all spin configurations weighted by exp(-energy/temperature), which encodes thermodynamics.
- Domain wall: a point where neighboring spins differ; counting walls is a way to group configurations.
- Transfer matrix: a small matrix whose products along the chain give the partition function.
- q-deformation / nonextensive statistics: a generalized algebra (q-sums, q-exponentials) that replaces ordinary addition and exponentials; q→1 recovers ordinary ones.
- Extensivity: energy of a large system scales with its size; nonadditive energies break this simple scaling. · level: research-level

<details><summary>Original abstract</summary>

We propose a deformation of the one-dimensional Ising Hamiltonian based on the $q$-sum associated with the algebra of nonextensive statistical mechanics. By introducing a fixed energy scale, the deformation acts directly on dimensional local energies and yields a temperature-independent, nonadditive Hamiltonian. Its product representation induces effective couplings between bonds at arbitrary separations, including many-spin contributions. In contrast to formulations based on generalized statistical weights, we retain the ordinary canonical Boltzmann factor. For a finite periodic chain in an arbitrary uniform magnetic field, expansion of this factor gives an absolutely convergent series of traces of $2\times2$ transfer matrices. At zero field, the binomial structure of the corresponding eigenvalues allows the series to be resummed exactly into a finite sum over even numbers of domain walls, with explicit combinatorial multiplicities. For $N$ spins, this reduces the sum over $2^N$ configurations to $\lfloor N/2\rfloor+1$ sectors. The conventional Ising partition function is recovered in the limit $q\to1$ at fixed $N$. These results establish a finite-size analytical framework for subsequent investigations of magnetic observables, nonextensivity and thermodynamic scaling.

</details>

## Optimization and control

### [On Pareto and Nash equilibria for Boussinesq fluids governed by multiplicative controls](https://arxiv.org/abs/2612.08343)
*E. Fern\'andez-Cara, J. L\'imaco, D. Menezes et al.* · `math.OC` · arXiv:2612.08343v1 · relevance 0.15

- **In one sentence**: The paper studies Pareto and Nash equilibrium problems in optimal control for a generalized Boussinesq fluid system (velocity, pressure, temperature) with multiplicative controls acting in both the velocity and temperature equations.
- **In plain words**: The paper looks at how to steer a heated, viscous, incompressible fluid when several parties each want something different from the same system. It considers controls that scale the fluid's velocity and temperature equations, so the velocity and heat effects are tightly linked. The authors report three things: the map from controls to the resulting fluid state is smooth, multiple goals can be combined into one weighted problem whose solutions are Pareto optimal, and a multi-player version admits at least one Nash quasi-equilibrium.
- **Why it matters**: Settings where several decision-makers act on one physical system, such as heating or flow control, are a natural area for game-theoretic control. The text is limited to the abstract, so it does not show how the results would be applied or tested in practice.
- **Background needed**: - Optimal control: choosing inputs (controls) to make a system's behaviour close to a target at low cost.
- Boussinesq model: a simplified set of equations for fluid flow where temperature changes drive buoyancy, valid when density changes are small.
- Multiplicative control: an input that scales an existing term in the equations rather than adding a new forcing term.
- Pareto optimal: a solution where no criterion can be improved without worsening another.
- Nash equilibrium: a set of strategies where no player can gain by changing only their own strategy; a quasi-equilibrium is a weaker version in which the usual convexity conditions are relaxed.
- Control-to-state mapping: the function that sends a chosen control to the resulting fluid state. · level: research-level

<details><summary>Original abstract</summary>

In this work, we analyze Pareto and Nash equilibrium problems in an optimal control setting for a generalized Boussinesq model describing the evolution of the velocity field, the pressure and the temperature of a viscous, incompressible fluid subject to thermal effects. The system features multiplicative controls acting simultaneously in the velocity and temperature equations, thereby creating a tightly coupled dynamical setting in which strategic interactions naturally emerge. The main contributions are as follows: (a) We show that the control-to-state mapping is of class $C^\infty$ with respect to the $L^\infty$ norm of the controls; (b) we present and analyze a framework to address multiple control criteria: by assigning positive weights to each criterion, the multi-criteria problem is reduced to a single minimization problem, whose solutions are shown to exist for every choice of the weights and to be Pareto optimal controls; (c) finally, we show that the competitive multiplayer model associated with the system, equipped with quadratic cost functions and appropriate control sets, admits at least one Nash quasi-equilibrium, which can be appropriately characterized by a coupled optimality system.

</details>

### [Gradient descent algorithm for lower-level constrained bilevel optimisation](https://arxiv.org/abs/2612.11217)
*Samuel J. Ward, Alain B. Zemkoho, Selin D. Ahipa\c{s}ao\u{g}lu* · `math.OC` · arXiv:2612.11217v1 · relevance 0.13

- **In one sentence**: Extends the Approximate Implicit Differentiation (AID) approach for bilevel programs to constrained, nonsmooth lower-level problems by computing generalised gradients (Clarke subdifferential elements) and proving a gradient descent convergence rate to Clarke stationarity under strong semismoothness.
- **In plain words**: This paper looks at "bilevel" optimisation, where one decision problem is nested inside another: an outer goal can only be pursued once an inner problem has been solved. The usual shortcut for these problems assumes the inner problem is smooth and unconstrained, which often fails in practice. The authors remove both assumptions by using a generalised notion of slope that still works at sharp corners, and they show how to pick valid slopes in a systematic way.
- **Why it matters**: Bilevel problems appear in machine learning tasks such as hyperparameter tuning and meta-learning, so a method that handles constrained, nonsmooth inner problems widens what these tools can cover. The text reports competitive results on small and medium problems and clear gains when the inner problem has tens of thousands of variables, though the evidence is limited to the authors' own experiments.
- **Background needed**: - Bilevel program: an outer optimisation problem whose constraints are defined by the solution of an inner optimisation problem.
- Gradient descent: an iterative method that repeatedly steps downhill along the slope of an objective function.
- Implicit function theorem: a calculus result that gives the derivative of a solution defined implicitly by equations, used here to get the hypergradient.
- Approximate Implicit Differentiation (AID): solve the inner problem only approximately, then estimate the outer slope from that approximation.
- Nonsmooth function: one with corners or kinks, so an ordinary derivative may not exist there.
- Clarke subdifferential / generalised gradient: a set of slopes that plays the role of the derivative at nonsmooth points.
- Semismoothness: a regularity property ensuring generalised derivatives behave well enough for convergence proofs.
- Stationarity: a point where no local descent direction is available in the generalised sense. · level: research-level

<details><summary>Original abstract</summary>

Finding a descent direction for a bilevel program is very difficult, because its feasible set depends on the optimality of the lower-level problem. A popular way to overcome this challenge is the Approximate Implicit Differentiation (AID) approach: the lower-level problem is first solved inexactly, and the hypergradient is then computed via the implicit function theorem. AID has good theoretical convergence rates and is well suited to parallelisation. However, it has typically been developed only for bilevel programs with unconstrained lower-level problems whose optimal solution mappings are differentiable. We drop both assumptions. Without differentiability, the hypergradient may not exist. We therefore introduce a mechanism for computing a generalised gradient within AID, together with a framework guaranteeing that it lies in the Clarke subdifferential of the implicit objective. We then derive a necessary and sufficient condition on the generalised Jacobians involved, along with an algorithmic procedure for selecting Jacobians that satisfy it. Together, these results extend AID to constrained lower-level problems with nonsmooth optimal solution mappings. Under a strong semismoothness assumption, we establish a gradient descent convergence rate to Clarke stationarity of the same order as in the unconstrained case. We also prove that our assumptions hold for four well-known machine learning applications. Numerical experiments compare our approach with the Karush--Kuhn--Tucker and value function reformulations, and other algorithms from the literature. Our method is competitive on small- and medium-scale problems, but significantly outperforms them once the lower-level problem is scaled up to tens of thousands of variables.

</details>

## Statistics theory

### [Mathematical Foundations of Statistical Distances and Divergences](https://arxiv.org/abs/2612.09398)
*Zhengqi Lin* · `math.ST` · arXiv:2612.09398v1 · relevance 0.08

- **In one sentence**: A set of mathematical lecture notes that organizes probability metrics, information divergences, integral probability metrics, kernel mean embeddings, energy distance, and optimal transport by the mechanism each uses to compare probability distributions, and relates these to convergence modes, variational forms, and statistical experiments.
- **In plain words**: This is a set of notes about the different mathematical yardsticks statisticians use to measure how far apart two probability distributions are, such as how different two patterns of random outcomes look. The notes sort these yardsticks by the mechanism that defines each one, explain which kinds of convergence each can detect, and separate the abstract measures from the estimators and algorithms used to compute them. They illustrate the distinctions with examples from hypothesis testing, distribution shift, model evaluation, and robust decision-making.
- **Why it matters**: Choosing the right distance between distributions affects which tests, model checks, and robustness guarantees are valid, so a clear map of these families is useful. The text itself does not report new results; its value lies in organizing existing theory and linking it to applications.
- **Background needed**: - A probability distribution assigns likelihoods to possible outcomes; comparing two distributions asks how different their outcome patterns are.
- A "distance" or "divergence" is a number that measures this difference; divergences need not be symmetric or satisfy the triangle inequality.
- Convergence of distributions means a sequence of distributions gets closer to a limit in some specified sense; different distances control different senses.
- Variational representations express a distance as a maximum or supremum over a family of test functions.
- Optimal transport asks for the cheapest way to reshape one distribution into another.
- Basic familiarity with measure-theoretic probability and statistical testing helps considerably. · level: research-level

<details><summary>Original abstract</summary>

These notes develop the mathematics of comparing probability laws. The treatment organizes probability metrics, information divergences, integral probability metrics, kernel mean embeddings, energy distance, and optimal transport by the mechanism that defines each comparison. It distinguishes the modes of convergence controlled by the different families, examines their variational representations, and separates population discrepancies from the estimators and algorithms used to compute them. The notes also treat the comparison of statistical experiments and contraction of Markov operators, and use examples from testing, distribution shift, model evaluation, and robust decision-making to connect the mathematical distinctions to applications.

</details>

### [Minimax Optimality of the Moderated MMD and Empirical Moderated MMD Based Two-Sample Test](https://arxiv.org/abs/2612.09468)
*Tong Li, Ming Yuan* · `math.ST` · arXiv:2612.09468v1 · relevance 0.07

- **In one sentence**: The paper analyzes a moderated maximum mean discrepancy (MMD) two-sample test, introducing the "maximal marginal degrees of freedom" to control its variance and establish minimax optimality, with adaptive versions and permutation-based calibration using Monte Carlo sampling.
- **In plain words**: The paper studies a statistical test for deciding whether two groups of data come from the same underlying distribution. The authors introduce a measure of how complex the mathematical space used by the test is, and show that under a stated assumption about this measure the test performs as well as is theoretically possible. They also propose adaptive versions that get close to optimal without needing to know the smoothness of the data in advance.
- **Why it matters**: Two-sample testing is a basic tool in statistics and machine learning, and minimax optimality gives a benchmark for how well any test can detect differences. The text does not say how these results compare with practical applications or other methods, so its wider significance is unclear from the excerpt alone.
- **Background needed**: A two-sample test asks whether two sets of samples come from the same distribution. Maximum mean discrepancy (MMD) is a distance between distributions computed using a kernel, a function that measures similarity between data points inside a mathematical space (a reproducing kernel Hilbert space). "Moderated" MMD refers to a variant that adjusts the kernel by choosing it from a family. Minimax optimality means no test can do better in the worst case over a class of problems. Degrees of freedom here measure the effective complexity of the space, similar to how the term is used in regression. Permutation testing shuffles labels to build a null distribution, and Monte Carlo approximation estimates this by random sampling, which keeps the type I error (false alarm rate) under control. Adaptive tests adjust to unknown smoothness of the data. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we consider the moderated MMD-based two-sample test. An important quantity called maximal marginal degrees of freedom is introduced. Similar in spirit to the effective degrees of freedom, the maximal marginal degrees of freedom can also represent the complexity of the reproducing kernel Hilbert space. In this work, it plays an important role in the following two aspects. First, it controls the variance of the moderated MMD-based test statistic and therefore determines whether the minimax optimality can be attained. Second, it determines how many samples are required to make the empirical moderated kernel sufficiently close to the moderated kernel. We show that under proper assumption of the maximal marginal degrees of freedom, the moderated MMD-based two-sample test is minimax optimal, and present a condition on the size of the empirical moderated kernel so that the associated test is minimax optimal as well. Adaptive tests are proposed, which achieve an almost optimal rate without having to know the regularity condition of the underlying distributions. All tests are performed using the permutation approach with Monte Carlo approximation so that the type I error rate is controlled rigorously. The number of required Monte Carlo samples is also provided.

</details>

## Statistical methods and applications

### [On empirical-measure large deviations for piecewise deterministic Markov processes](https://arxiv.org/abs/2612.11541)
*Cinja Arndt, Pierre Nyquist* · `math.PR` · arXiv:2612.11541v1 · relevance 0.15

- **In one sentence**: The paper proves empirical-measure large deviation upper and lower bounds, via the weak convergence approach and a control-theoretic rate function, for position-velocity piecewise deterministic Markov processes, with the zig-zag process as the main example.
- **In plain words**: The paper studies how unlikely it is for the long-run time-averaged behaviour of a certain randomly jumping particle process to stray from its expected equilibrium pattern. Such processes are used as sampling tools in computer simulations (continuous-time Monte Carlo sampling), so their empirical averages indicate how well a sampler works. The authors give general conditions under which the probability of such deviations decays at a known exponential rate, and for the one-dimensional zig-zag process they work out the rate explicitly.
- **Why it matters**: Large deviation rates describe how quickly a sampler's averages can settle, which is relevant to judging and comparing sampling methods used in statistics and computation. The text does not show how these results compare with existing sampler performance measures, so their practical impact beyond the zig-zag case is unclear.
- **Background needed**: - Markov process: a random process whose next step depends only on its current state.
- Piecewise deterministic process: moves smoothly along deterministic paths and changes at random jump times (here, the velocity flips).
- Zig-zag process: a particle that moves in straight lines with velocity that flips at random times; used for continuous-time MCMC sampling.
- MCMC (Markov chain Monte Carlo): a way to draw samples from a complicated probability distribution by simulating a random process that has that distribution as its equilibrium.
- Empirical measure: the distribution of states visited over a long time window.
- Large deviations: the theory of how the probability of rare averages decays exponentially, with a rate function giving the decay speed.
- Invariant measure: the long-run equilibrium distribution of the process.
- Lyapunov function: an auxiliary function used to show the process is stable and returns to equilibrium.
- Weak convergence approach: a method that expresses large deviation rates as optimal-control problems. · level: research-level

<details><summary>Original abstract</summary>

In this paper we consider empirical measure large deviations for position-velocity piecewise deterministic Markov processes (PDMPs), arising in applications such as continuous-time Markov chain Monte Carlo (MCMC) sampling. The empirical measures associated with such processes are natural candidates for assessing the performance of a given sampling method, and large deviation results can be used to study for example the speed of convergence to the target measure. We use the weak convergence approach to large deviations and provide a control-theoretic characterisation of deviations from the invariant measure of the underlying process. For a general class of position-velocity PDMPs we prove a large deviation upper bound under assumptions on existence of an appropriate Lyapunov function, and a matching lower bound under an additional approximation condition involving ergodic controlled processes. For the zig-zag process on $\mathbb{R} ^d$, we verify the assumptions for the upper bound in arbitrary dimension, and the lower-bound assumptions in dimension one. In the one-dimensional setting we also characterise the domain of finite cost for the underlying control problems, compute the optimal controls and derive an explicit formula for the large deviation rate function.

</details>

### [Survival analysis with nonrandomly missing censoring times](https://arxiv.org/abs/2612.11229)
*Takahiro Hoshino, Taisuke Otsu, Tomoki Toyabe* · `stat.ME` · arXiv:2612.11229v1 · relevance 0.15

- **In one sentence**: The paper proposes a likelihood for survival analysis when censoring times are missing not at random for participants without an observed event, and studies its efficiency under a structured recording model, with simulations and a fitted Duke breast cancer model.
- **In plain words**: In long clinical studies, some patients leave before an event happens, and the date they were last followed up (their censoring time) is sometimes not recorded, and whether it is recorded may depend on the time itself. Past analyses either dropped these patients or filled in times by assumption. The authors build a new estimation method that uses the recorded times and the count of missing ones, and show it can estimate survival under stated conditions.
- **Why it matters**: Many public clinical cohorts have this kind of gap, so a method that uses the available information without guessing missing values may matter for how such data are analysed. The text reports simulation gains over inverse probability weighting and multiple imputation, but these are results on the authors' own simulated settings and a single fitted example, so their wider reach is not yet established.
- **Background needed**: - Survival analysis: studying the time until an event (such as recurrence or death) when some subjects are still event-free at the end of observation.
- Censoring: when a subject's follow-up ends before the event is seen; the censoring time is the end-of-follow-up time.
- Missing not at random: the chance a value is missing depends on the value itself, so simply ignoring missing cases can bias results.
- Likelihood: a function scoring how well candidate parameters explain the data; maximising it gives estimates.
- Asymptotic variance bound: a theoretical lower limit on how precisely a quantity can be estimated in large samples.
- Inverse probability weighting and multiple imputation: standard ways of handling missing data, used here as comparison methods.
- Hazard ratio and standardized risk: a relative measure of event rate between groups, and an average risk over a population, respectively. · level: research-level

<details><summary>Original abstract</summary>

Investigators have excluded patients known to be alive or imputed follow-up for recurrence-free patients when censoring times were missing. To address this problem, which arises in several public clinical cohorts, we develop a new likelihood for estimating survival when censoring times of participants without an observed event may be missing not at random. We use the recorded times and the number missing, allowing recording to depend on the time itself at fixed covariates. Under conditional independent censoring and support conditions, the event status of the full cohort and complete event-censoring pairs for all positives identify survival through the analysis endpoint without censoring times of negatives. Retaining times leaves the asymptotic variance bound unchanged at distributions where unrestricted recording can offset local changes in the censoring-time distribution among negatives. Under a correctly specified structured recording model, we characterize exactly which targets gain precision with estimated recording coefficients. In a two-time example, only the later-risk variance bound falls. In two simulations with 800 subjects and preferential recording of long follow-up, inverse probability weighting and multiple imputation have 1.96-2.48 times the proposed estimator's mean squared error for standardized risk. In the fitted Duke breast cancer model, retaining times lowers the variance bound proportionally more for recurrence risk than for the log hazard ratio comparing oestrogen receptor groups.

</details>

## AI industry news

### [Nori launches an AI agent to help families manage their everyday lives](https://techcrunch.com/2026/12/08/nori-launches-an-ai-agent-to-help-families-manage-their-everyday-lives/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: A news item reports that Nori has launched SuperNori, an AI agent meant to handle household tasks such as meal planning, grocery ordering, phone calls, and organizing family documents.
- **In plain words**: A company called Nori has released a digital assistant, named SuperNori, aimed at helping families run their day-to-day lives. According to the article, it can plan meals, order groceries, make phone calls, and sort family paperwork. The text is very short, so it does not say how well any of this works or how it is set up.
- **Why it matters**: It is a clear example of companies moving AI from simple chat tools toward "agents" that take actions for people, such as placing orders or calling businesses. Whether this kind of product proves useful, and how it handles privacy and mistakes, is not addressed in the text.
- **Background needed**: - An "AI agent" is software that does multi-step tasks on a user's behalf, rather than only answering questions.
- Tasks like ordering groceries or making calls usually require access to accounts, payment details, and personal documents.
- Product launch announcements typically describe intended features; independent testing is needed to judge real performance.
- The article is a brief announcement with no details on pricing, availability, technology, or independent evaluation. · level: introductory

<details><summary>Original abstract</summary>

SuperNori can plan meals, order groceries, make phone calls, organize family documents, and more.

</details>

### [Suno wants to redefine what counts as AI-generated music with new label](https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: Suno, an AI music generation company, has introduced a new label intended to change how "AI-generated" music is defined, though the provided text is only one sentence and does not describe the label's criteria.
- **In plain words**: The AI music company Suno has announced a new label for songs, and it wants that label to shape what people think "AI-generated" means. The only sentence available says the label does not mean a song had little or no AI involvement. The text does not explain what the label does mean or how it is applied.
- **Why it matters**: Labels that mark how music was made could affect listeners, streaming platforms, and rules about AI-made content. The text is too thin to say how it would work in practice or whether other companies will adopt it.
- **Background needed**: - Suno is a company whose AI tools can generate complete songs from text prompts.
- "AI-generated" can mean anything from fully automated songs to human music with some AI assistance, so labels can be ambiguous.
- Platforms and regulators are increasingly discussing how to disclose AI use in creative work.
- The provided text is a single sentence, so details of the label's definition, rules, and reasons are missing. · level: introductory

<details><summary>Original abstract</summary>

The new label doesn't indicate that there was no or minimal use of AI in the creation process.

</details>

### [Nvidia’s secret deal with Beijing regulators helped Chinese AI labs catch up](https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: A news report says DeepSeek used Nvidia technology covered by a reported secret arrangement between Nvidia and Chinese government regulators to train a frontier large language model in 2024.
- **In plain words**: The article is about a claim that a Chinese AI company, DeepSeek, trained a leading AI language model in 2024 using chips and technology tied to a private agreement between the chipmaker Nvidia and Chinese authorities. The text is only a single sentence, so it does not give details of the deal, the model, or how the claim was checked.
- **Why it matters**: Access to advanced AI chips is a central issue in the competition between US and Chinese AI developers and in export controls. The text is too brief to show how much this deal mattered, so it is worth treating as an early report pending fuller reporting.
- **Background needed**: - A "large language model" (LLM) is the kind of AI system behind chatbots and text generators.
- "Frontier" models are the most capable systems being built at a given time.
- Nvidia makes the graphics processors (GPUs) most often used to train large AI models.
- Governments, including the US, restrict which advanced chips can be sold to China, so deals around those chips are politically sensitive.
- The article only states the claim in one sentence; the deal's terms, its source, and any response from Nvidia or regulators are not included in the text. · level: introductory

<details><summary>Original abstract</summary>

DeepSeek said it used technology subject to a secret deal between Nvidia and the Chinese government to train a frontier LLM in 2024.

</details>

### [Instinct and DoorDash team up for agent-led deliveries](https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/)
*Lucas Ropek* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: A short news item reporting a new partnership between Instinct and DoorDash aimed at letting AI agents place food delivery orders, with the text giving few concrete details.
- **In plain words**: The article covers a new partnership between two companies, Instinct and DoorDash, the food delivery service. The idea is that an AI assistant could handle ordering a meal for a customer, such as a burrito, with less manual work from the person. The text is brief and does not explain how the system works or what it has been tested on.
- **Why it matters**: It points to a possible shift in how people use delivery apps, where software acts on a person's behalf instead of a person tapping through menus. Whether this becomes common is unclear from this text alone, since it gives no details on performance, rollout, or customer use.
- **Background needed**: - An "AI agent" is software that can carry out multi-step tasks for a user, such as finding a menu, choosing items, and placing an order, rather than only answering questions.
- DoorDash is a large US-based food and goods delivery platform that connects customers, restaurants, and couriers.
- Instinct is named in the article as the partner; the text does not describe what it does.
- The article is a short news item, so it reports an announcement rather than a study or measured results. · level: introductory

<details><summary>Original abstract</summary>

Want AI to order a burrito for you? A new partnership between Instinct and DoorDash threatens to bring a new level of automation to food delivery.

</details>

### [Quiver debuts a newsreader that uses AI to organize articles by topic](https://techcrunch.com/2026/12/08/quiver-debuts-a-newsreader-that-uses-ai-to-organize-articles-by-topic/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: Quiver has launched a news reader app that merges articles, podcasts, videos, and social posts into one timeline and uses on-device AI to let users filter that content by topic.
- **In plain words**: A new app called Quiver collects news stories, podcasts, videos, and social media posts into one feed, so you do not have to hop between different apps. It uses AI that runs directly on your phone or computer to sort and filter this mixed content by subject. The text is a short announcement and does not say how well the sorting works.
- **Why it matters**: It is a small example of AI being used to organize information for individual readers rather than to generate it. Whether it matters more broadly is unclear from this brief note, since no user results or comparisons are given.
- **Background needed**: - A "timeline" here means a single scrolling feed of mixed content, ordered by time.
- "On-device AI" means the AI model runs on the user's own hardware instead of sending data to a remote server.
- Filtering by topic means the app groups or hides items based on their subject matter.
- Newsreaders are apps that aggregate articles from many publishers into one place.
- The source is a brief product announcement; it gives no technical details, pricing, or performance measures. · level: introductory

<details><summary>Original abstract</summary>

Quiver's new app brings news, podcasts, videos, and social media posts into a single timeline, using on-device AI to help you filter content by topic.

</details>

## Model architectures and training

### [All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis](https://arxiv.org/abs/2612.09309)
*David Litman, Terrence J. Sejnowski* · `cs.AI` · arXiv:2612.09309v1 · relevance 0.31

- **In one sentence**: Across chess-playing neural networks that differ in architecture, training method, and size, strong models appear to converge on similar internal board representations, which the authors read as evidence for the Platonic Representation Hypothesis in a controlled domain.
- **In plain words**: The paper asks whether different AI chess programs, built in different ways, end up "understanding" the board in the same internal way. The authors compared several public chess models and ran four tests, including swapping layers between models and checking whether the stitched models still played well. They report that strong models tend to share a common internal picture of the board, while their ability to spot blunders tracks playing strength rather than how they were trained.
- **Why it matters**: It offers a concrete, testable case for the idea that capable AI systems may converge on shared internal representations, which bears on interpretability and on how much training details matter. Chess is a clean setting because positions have known values, but whether the pattern holds in messier domains is not shown here, and the text mentions brain imaging only as early and open evidence about human experts.
- **Background needed**: - Neural network: a program that learns patterns from data; its "activations" are the numerical values inside it at each layer.
- Representation: how a network encodes information internally, such as the board position.
- Platonic Representation Hypothesis: the idea that stronger models trained on the same underlying world converge toward a shared internal model of it.
- Architecture and training objective: the network's design (e.g., transformer, convolutional) and how it learns (e.g., imitating humans, self-play, distillation).
- Attention head: a component of a transformer that weighs which parts of the input to focus on.
- Model stitching: connecting one network's early layers to another's later layers via a learned mapping, to test whether their internal languages match.
- Blunder: a move that is clearly bad compared with the best available move. · level: research-level
- Matched keywords: transformer, attention, distillation, architecture

<details><summary>Original abstract</summary>

The Platonic Representation Hypothesis posits that as neural networks become more capable, their internal representations converge toward a shared model of the world that generated their data, regardless of architectures, objectives, or modalities. Chess is a natural testbed: positions have ground truth value, and public models differ widely in training data, training objective (human imitation, self-play, distillation), architecture (square-token transformers, a convolutional network, a transformer that reads the position as text), and size. We began with the hypothesis that outcome-trained networks would build better machinery to recognize tempting blunders than imitation-trained ones. This prediction failed. The decodability of blunders from a model's activations follows playing strength, not training regime. We then directly tested the convergence of representations: (i) In middle layers, nearest neighbors are shared by each pair of models. (ii) A single learned linear map stitches the early layers of one model into the late layers of another, including a convolutional neural network stitched with a transformer, and the stitched models remain strong. (iii) Highly similar attention heads are learned independently across square-token transformers. (iv) Two networks with different architectures and data grow increasingly aligned with each other as they train. Together, these results indicate that strong chess models, however built, converge on a shared internal representation of the board, evidence for the Platonic Hypothesis in a controlled domain. Whether expert human brains converge on the same representations is an important open question, with early brain imaging evidence suggesting they do.

</details>

### [Hands-on Policy Distillation for Diffusion](https://arxiv.org/abs/2612.10977)
*Kuanning Wang, Tianyi Xu, Chuyu Shen et al.* · `cs.LG` · arXiv:2612.10977v1 · relevance 0.30

- **In one sentence**: HOPD is a distillation method for diffusion models that uses Additive Jump Backpropagation (AJB), which approximates long denoising trajectories with bounded error using sparsely selected steps, to transfer generative skills from a large teacher to a smaller student while keeping the original sampling schedule.
- **In plain words**: The paper looks at how to train a smaller image or video generator to learn from a larger, already-trained one, by passing learning signals back through the many steps the generator takes to produce an output. The authors report that naively sending feedback through all those steps is hard to make stable, and they propose a method that checks only a sparse set of steps and computes local gradients for each. They report that the approach transfers knowledge even between very different models, such as from a 22B teacher to a 1.3B student, and that adding it during pretraining raised a benchmark score (GenEval) to 66.55% with 9 extra GPU-hours, versus about 37.73% for standard pretraining with roughly ten times the compute.
- **Why it matters**: Reducing the compute needed to improve diffusion models could matter for both pretraining and post-training, if the reported gains hold up across other settings. The text is a summary only, so the strength of the comparison (single benchmark, one checkpoint, compute accounting) is not yet something a reader can fully judge.
- **Background needed**: - Diffusion models generate images or videos by starting from noise and removing it step by step over many denoising steps.
- Knowledge distillation: training a smaller "student" model to imitate a larger "teacher" model.
- Backpropagation: the standard way neural networks compute how to adjust their weights, by passing error signals backward through computation steps.
- Long trajectory: the full chain of denoising steps needed to produce one sample; backpropagating through all of it is costly and can be unstable.
- Reinforcement learning (RL): training by rewards on final outputs, which faces a similar credit-assignment difficulty.
- GenEval: a benchmark that scores how well text-to-image models follow prompt details.
- GPU-hours: a measure of compute used for training. · level: research-level
- Matched keywords: attention, pretraining, distillation

<details><summary>Original abstract</summary>

We study cross-space long-trajectory distillation, a setting that has received limited research attention despite its substantial potential to advance diffusion models across both pretraining and post-training. In this setting, diffusion students inherit generative skills from pretrained teachers while preserving their original sampling schedules. Nonetheless, backpropagating supervision from generated samples through long denoising trajectories remains challenging, as increasing computation alone does not ensure steady convergence, a limitation also well known in Reinforcement Learning (RL) when optimizing rewards on final outputs. We present Hands-on Policy Distillation (HOPD), which achieves stable learning even with a small backward budget by matching distributions in teacher space. At its core is Additive Jump Backpropagation (AJB), a novel method that approximates trajectory outputs with bounded error using sparsely selected rollout steps and propagates supervision through independent local gradients. Moreover, AJB extends to and improves conventional step distillation and RL. Experiments demonstrate effective knowledge transfer even between vastly different models, e.g., from 22B LTX-2.5 to a 1.3B Wan2.1 student. Notably, incorporating HOPD during pretraining boosts the GenEval score to 66.55% in just 9 additional GPU-hours, while standard pretraining from the same checkpoint hovers around 37.73% despite about ten times as much compute. Our project page is available at https://sressers.github.io/HOPD

</details>

## Machine learning theory

### [A Sample Complexity Bound for Deep Neural Networks with Frobenius and Operator Norm Constraints](https://arxiv.org/abs/2612.08890)
*Ohad Shamir* · `cs.LG` · arXiv:2612.08890v1 · relevance 0.25

- **In one sentence**: The paper proves a size-independent Rademacher complexity (a measure of how well a function class can fit random noise, which controls generalization) bound for feedforward networks with Lipschitz coordinate-wise activations, under operator and Frobenius norm constraints on the weight matrices.
- **In plain words**: The paper studies how much data a neural network needs before what it learns on that data carries over to new examples. It gives a mathematical guarantee of this kind for a broad family of networks, where the size of the guarantee depends on how large the weight matrices are rather than on how many neurons each layer has.
- **Why it matters**: Bounds that do not grow with network width matter because modern networks are very wide, and the paper claims its bound avoids that dependence while also scaling more gracefully with depth than existing bounds. Its practical relevance is not established by the text, which is a theoretical statement only.
- **Background needed**: - Neural network: layers of weighted sums passed through nonlinear functions (activations).
- Weight matrix: the table of numbers in a layer; its size is constrained here.
- Operator norm: the largest amount a matrix can stretch a vector; Frobenius norm: the overall size of all its entries together.
- Lipschitz activation: a nonlinearity that never changes its output faster than a fixed rate.
- Rademacher complexity: a score for how flexible a family of functions is; smaller means it needs less data to generalize.
- Sample complexity bound: a guarantee on how many training examples suffice for good performance on new data.
- Width vs depth: width is neurons per layer, depth is number of layers. · level: research-level
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

We prove a new size-independent Rademacher complexity bound (which implies sample complexity bounds) on the class of feedforward neural networks with Lipschitz activations, and weight matrices with bounded operator and Frobenius norms. For fixed operator norms, its dependence on the Frobenius norms scales as $\sum_{j}(b_jb_{j+1})^2$, where $b_j$ is a bound on the Frobenius norm of the matrix at layer $j$. Unlike existing bounds, it is simultaneously independent of the network width, has Frobenius-norm dependence that scales gracefully with the network depth, and applies to general Lipschitz coordinate-wise activations.

</details>

### [Optimal-Value Estimation in Linear Bandits: Geometry, Randomization, and Adaptivity](https://arxiv.org/abs/2612.11476)
*Amirhossein Meisami* · `cs.LG` · arXiv:2612.11476v1 · relevance 0.24

- **In one sentence**: The paper shows that estimating the optimal value of a linear bandit (without finding the best action) needs a sample complexity that depends on the geometry of the action set, with tight rates for the hypercube, the Euclidean ball, and the cross-polytope, and it answers a question by Maiti, Xu and Jamieson by showing their d-factor saving does not hold for every action set.
- **In plain words**: The question is how many noisy measurements you need to learn the best achievable score in a setting where you choose options and get noisy feedback, without having to pin down which option is best. The authors show the answer depends heavily on the shape of the set of options: a previously reported saving on a ball-shaped set does not carry over to a cube-shaped set, where the minimum number of samples is worked out with matching upper and lower bounds. They also study how randomized, fixed-in-advance and adaptive designs compare on the ball.
- **Why it matters**: It refines a recent result by pinning down exact sample-size rates (with matching upper and lower bounds) across several standard action-set shapes, so it clarifies when estimating a value is cheaper than finding the best action. The text does not claim applications beyond this theory.
- **Background needed**: - Linear bandit: a sequential decision problem where each choice gives a noisy reward that is a linear function of an unknown vector theta.
- Optimal value: the largest reward achievable over the action set, max over x of <x, theta>.
- Sample complexity: how many observations are needed to reach a target accuracy epsilon with confidence 1 - delta.
- Minimax rate: the best worst-case rate any method can achieve, found by matching an upper bound (an algorithm) with a lower bound (a hard case).
- Action set geometry: the hypercube, Euclidean ball and cross-polytope are standard shapes; their shape changes how many samples are needed.
- Adaptive vs. non-adaptive design: adaptive learners choose later samples based on earlier results; fixed designs are planned in advance.
- Moment-matching priors (Cai and Low, 2011): a technique for proving lower bounds by constructing hard probability distributions over unknown parameters. · level: research-level
- Matched keywords: sample complexity, minimax

<details><summary>Original abstract</summary>

In a linear bandit with a known action set $X\subset\mathbb{R}^d$ and Gaussian noise, how many samples are needed to estimate the optimal value $\max_{x\in X}\langle x,\theta\rangle$ to accuracy $\varepsilon$, without finding an optimal action? Maiti, Xu and Jamieson (2026) showed that $O(d\log(1/\delta)/\varepsilon^2)$ samples suffice on the Euclidean ball, a factor of $d$ fewer than identifying an $\varepsilon$-optimal action, and asked whether this holds for every action set. It does not. On the hypercube $\{\pm1/\sqrt d\}^d$ the minimax sample complexity at fixed confidence is $\Theta(d^2/(\varepsilon^2\log d))$, and so is that of every full-dimensional affine image of the cube, including $\{0,1\}^d$; the saving over identification is a factor of $d$ on the ball, $\log d$ on the cube and a constant on the cross-polytope. Because every vertex of the cube puts weight $1/\sqrt d$ on every coordinate, an adaptive learner learns about any single coordinate no faster than a non-adaptive one, so the moment-matching priors of Cai and Low (2011) apply; a projection lemma extends the bound to affine images. On the cube a deterministic design fixed in advance attains the rate. On the ball, by contrast, such a design needs $\Theta(d^{3/2}/\varepsilon^2)$ samples, a randomized design fixed in advance $\Theta(d\log d/\varepsilon^2)$, and an adaptive learner $\Theta(d/\varepsilon^2)$; the logarithmic factor is the cost of preparing for every scale of $\|\theta\|_2$ at once, and becomes $1+\log\min\{d,(R/\varepsilon)^2\}$ when $\|\theta\|_2\le R$ is known with $R\ge6\varepsilon$. For the cube we also settle the joint dependence on $(\varepsilon,\delta)$ outside a narrow range of very small $\delta$, and we give bounds for every action set.

</details>

## Large language models

### [Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support](https://arxiv.org/abs/2612.11526)
*Qi Chen, Dexi Liu* · `cs.CL` · arXiv:2612.11526v1 · relevance 0.16

- **In one sentence**: Co-RAG retrieves past emotional-support cases by matching fine-grained cognitive-distortion units, linked to ordered support-strategy sequences from human responses, rather than by whole-case semantic similarity, and reports gains on PsyQA with transfer tests on ESConv and SMILEChat.
- **In plain words**: This paper looks at how an AI chatbot can give better emotional support by pulling up earlier support conversations to learn from. Instead of matching a new post to old cases by overall topic, the method matches it to the specific unhelpful thinking pattern in the post, such as catastrophizing or all-or-nothing thinking, and then uses the way human helpers responded to that pattern as loose guidance. The authors report that this beat direct generation and two other retrieval-based baselines on automatic scores and was ranked best overall in a blinded human comparison.
- **Why it matters**: Retrieval-augmented generation is a common way to ground language model answers in examples, and this work tries to make retrieval target the underlying problem rather than surface topic. The text does not show how large or robust the gains are, and the transfer results are described as strongest only when enough dialogue context is available, so the practical value remains uncertain.
- **Background needed**: - Retrieval-augmented generation (RAG): a language model first searches a database of examples and uses them when writing its answer.
- Cognitive distortion: a habitual, inaccurate thinking pattern (for example, assuming the worst) that psychologists work to identify and reframe.
- Support strategies: the kinds of moves helpers make in conversation, such as asking questions, reflecting feelings, or suggesting reframes, often ordered in a sequence.
- Baselines: LightRAG and Naive-RAG are existing retrieval methods used for comparison; direct generation means the model answers without retrieval.
- Datasets: PsyQA, ESConv and SMILEChat are collections of emotional-support texts, the latter two used for transfer tests.
- Automatic evaluation uses scoring metrics; blinded evaluation has people compare outputs without knowing which system produced them. · level: intermediate

<details><summary>Original abstract</summary>

Retrieval-augmented generation can leverage historical support cases for emotional-support response generation. Yet semantic similarity between complete cases is only an indirect retrieval objective: event and topic overlap may dominate without explicitly ensuring that the retrieved case addresses the same cognitive problem. We propose Co-RAG for cases with identifiable cognitive distortions. Rather than adding labels to complete cases, Co-RAG redefines each retrievable entry as a fine-grained cognitive-distortion unit linked by source evidence to ordered support-strategy sequences from human responses. For a new post, it identifies such units, retrieves aligned entries, and uses their sequences as optional organizational guidance. On PsyQA, Co-RAG outperforms direct generation, Naive-RAG, and LightRAG in automatic evaluation and obtains the best overall-quality mean rank in blinded evaluation. Transfer experiments on English ESConv and Chinese SMILEChat show the most consistent gains when sufficient dialogue context is available, without task-specific fine-tuning of the response generator.

</details>

### [Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning](https://arxiv.org/abs/2612.10638)
*Ruijie Du, Yanning Shen* · `cs.CL` · arXiv:2612.10638v1 · relevance 0.16

- **In one sentence**: The paper proposes jointly fine-tuning a small student language model and its retriever under a single distillation objective, so that retrieved documents suit the smaller model's reasoning in retrieval-augmented generation (RAG).
- **In plain words**: Many AI systems answer questions by first looking up documents and then writing an answer, but the large models that do this are expensive to run. This paper looks at shrinking that system: a small model learns from a large one, and the search step that finds the documents is also adjusted so it fits the small model's abilities. The authors report that this joint approach beats simply copying the large model's behavior, and that the trained models work on mixed question sets as well as on the single datasets they were trained on.
- **Why it matters**: Cheaper models that still use outside documents could make retrieval-based question answering practical on smaller hardware. The main idea, that the search component should be tuned to the model that reads its results, is a reasonable point to consider, though the text gives no details on how large the gains are or how broadly they hold.
- **Background needed**: - Retrieval-augmented generation (RAG): a model searches a document collection for relevant text and uses it when writing an answer.
- Retriever: the search component that picks which documents to pass to the language model.
- Knowledge distillation: training a small "student" model to imitate a large "teacher" model.
- Fine-tuning: further training an existing model on a specific task or dataset.
- Perplexity: a measure of how well a language model predicts text; lower generally means better prediction.
- Mixed-source QA: question answering where questions come from several different datasets at once. · level: research-level

<details><summary>Original abstract</summary>

Retrieval-Augmented Generation (RAG) improves language model generation by incorporating external documents, but most RAG systems rely on large language models (LLM) that are costly to deploy and difficult to fine-tune. Knowledge distillation provides a natural way to transfer the capability of a large teacher model to a smaller student model. However, existing distillation methods mainly focus on the generator and neglect the interaction between retrieval and generation. In RAG, a retriever optimized for the teacher may not be optimal for the student, since smaller models can have different reasoning capacity and may require different retrieved evidence. In this paper, we study student-aware retrieval distillation for RAG, where both the student language model and retriever are trainable. We propose a joint distillation objective that transfers teacher knowledge while adapting the retriever to better support the student generation process. Experiments show that the proposed method outperforms pure distillation, and that models trained on individual datasets can generalize to mixed-source QA settings. Perplexity results also show clear improvements under the proposed objective, indicating that the retriever provides context more compatible with the student generation behavior.

</details>

## Computer vision

### [TEMPURA: TEMPoral Understanding via Rerouting of Activations to Deeper Layers in Video MLLMs](https://arxiv.org/abs/2612.11552)
*Keanu Nichols, Dahye Kim, Zhuoqi Chen et al.* · `cs.CV` · arXiv:2612.11552v1 · relevance 0.14

- **In one sentence**: The paper probes where temporal (time-related) information lives inside video multimodal LLMs and proposes TEMPURA, a lightweight module that routes intermediate visual-encoder features to the language decoder via relay tokens while keeping all pretrained components frozen.
- **In plain words**: Video AI models that answer questions about video often struggle with fine-grained timing, such as the order or timing of events. This paper looks inside these models and finds that the middle layers of the visual part hold rich timing information, but that signal fades by the final layers. The authors add a small add-on, TEMPURA, that carries those middle-layer visual features forward to the language part of the model, without retraining the original components.
- **Why it matters**: The work offers a concrete explanation for why video models miss fine temporal detail and a cheap fix that needs only about 1.1M added parameters. It reports gains on eight benchmarks across three existing models, but the text gives no details on how large those gains are relative to alternatives beyond a comparison claim, so its significance should be judged from the full paper.
- **Background needed**: - Multimodal LLM (MLLM): a language model that also takes images or video as input.
- Visual encoder and language decoder: the first part turns frames into features; the second part generates the answer text.
- Linear probing: a test where a simple linear classifier is trained on a model's internal activations to see what information they contain.
- Frozen weights: the pretrained model's parameters are not updated; only the small added module is trained.
- Relay tokens: extra tokens that carry information from one part of the network to another.
- Parameters (1.1M): the count of adjustable numbers in the add-on module, small relative to billion-parameter models. · level: research-level

<details><summary>Original abstract</summary>

We study how temporal information is represented and flows through Video-MLLMs to explain their poor fine-grained temporal reasoning. Interpretability-based linear probing reveals that, across MLLMs, intermediate visual-encoder layers are temporally rich, but this signal dilutes toward the final layers. Motivated by this, we introduce TEMPURA, a lightweight framework that routes intermediate visual representations to the language decoder through relay tokens, leaving the native visual pathway intact. We explore three routing designs within TEMPURA, each using as few as 1.1M parameters with all pretrained MLLM components frozen. Regardless of the router, TEMPURA improves average accuracy across eight temporal reasoning and video understanding benchmarks by up to 8.2 points on InternVideo2-Chat-8B, 5.1 points on VideoChat2-Mistral-7B, and 3.1 points on Qwen2.5-VL-7B. We further compare TEMPURA against competing approaches and demonstrate superior performance in both temporal reasoning and video understanding. Our findings show where and how MLLMs process temporal signal, and offer a computationally efficient way to resurface it for better performance.

</details>

### [The Object Is the State: A Configuration World Model for Procedural Video Understanding](https://arxiv.org/abs/2612.10137)
*Di Wen, Wenhao Guo, Kailun Yang et al.* · `cs.CV` · arXiv:2612.10137v1 · relevance 0.13

- **In one sentence**: The paper proposes OCWM, a world model that tracks each component of an object as absent, in progress, or in place, and combines visual evidence with learned change dynamics to improve transition timing in procedural video segmentation on IMPACT, IndustReal, and CaptainCook4D.
- **In plain words**: The paper looks at videos of people assembling machines or cooking, and asks where the task currently stands: which steps are done, what state the object is in, and whether a mistake happened. The authors argue that tracking the object's physical state is a better guide than labeling each frame with an action, since the task moves forward only when the object actually changes. Their model recognizes the object's state and also models when those changes happen, and it reports clear gains in how accurately it times those changes.</plain>
<parameter name="why">The key finding is that recognizing states well is not the same as timing their changes well, and that explicitly modeling change improves timing on several benchmarks. This may matter for video monitoring of assembly and cooking, though the text does not show use beyond these benchmarks.
- **Background needed**: - Temporal action segmentation: labeling each moment of a video with the step or action taking place.
- Transition-F1: a score for whether predicted changes land within about one second of the annotated change.
- F1@50: a segmentation score that counts a predicted segment as correct when it overlaps the true one by at least 50%.
- World model: a model that keeps an internal estimate of the state of the world and predicts how it changes over time.
- Posterior: the updated probability estimate of hidden states after seeing the evidence.
- Frozen features: pretrained visual features that are not retrained for this task.
- Benchmarks used: IMPACT and IndustReal (assembly), CaptainCook4D (cooking). · level: research-level

<details><summary>Original abstract</summary>

A central question in procedural video understanding, for tasks such as assembling a machine or cooking a dish, is where the procedure stands: which steps are complete, what state the object is in, and whether a mistake has occurred. We argue that progress in such procedures is better represented by the state of the manipulated object than by frame-wise action or step labels. The procedure advances when the object changes, whereas many actions leave it unchanged. Recognizing this state well does not mean timing its changes well. On the standard split of the IMPACT assembly benchmark, the strongest temporal action segmentation model on the same frozen video and image features recognizes the component states almost as well as our model. Yet its transition-F1, which scores changes within one second of their annotation, is 8 points lower. We introduce the Object-Configuration World Model (OCWM), a world model whose state is the configuration of the object, with each component absent, in progress, or in place. OCWM separates visual evidence for the current configuration from evidence for its changes and combines both with admissible dynamics induced from the training recordings. Exact inference yields one posterior for component states and completed steps. OCWM improves the best transition-F1 from 50 to 58 on this split and from 13 to 29 on the IndustReal assembly benchmark. On the CaptainCook4D cooking benchmark, it improves step segmentation by 6.6 F1@50 points over the strongest segmentation model. Applied to two other segmentation models, it raises their transition-F1 on IMPACT by 12 and 13 points. These results support persistent object state and explicit change modeling as a foundation for procedural video understanding. The source code is publicly available at https://github.com/Kratos-Wen/OCWM.

</details>

## Reinforcement learning

### [Vision-based reinforcement learning framework for real-time control of extrusion-based bioprinting](https://arxiv.org/abs/2612.09139)
*Usman Haider, Lukasz Szemet, Daniel Kelly et al.* · `cs.LG` · arXiv:2612.09139v1 · relevance 0.30

- **In one sentence**: A lightweight CNN segments live video of an extrusion bioprinter to measure deposition width, which feeds a reinforcement-learning controller (trained in simulation, run on embedded hardware) that is benchmarked across Q-learning, PPO, TD3 and SAC.
- **In plain words**: Bioprinters squeeze a gel-like "bioink" through a nozzle to build tissue-like structures, but the flow often drifts, so the printed lines come out too thick or too thin. This paper describes a system that watches the print with a camera, measures the width of each printed line, and uses a learned control policy to adjust extrusion in real time. The authors report that, across hardware tests, their best-performing learning method (SAC) cut the average extrusion error by 45.9% compared with running without correction.
- **Why it matters**: Consistent extrusion is a practical bottleneck in bioprinting, so a camera-based closed-loop controller could matter for reproducibility. The work is still a feasibility study on one tested system, and the text does not show how well it generalizes to other printers or bioinks.
- **Background needed**: - Extrusion-based bioprinting: depositing material through a nozzle, layer by layer, to build 3D structures.
- Closed-loop control: measuring the output and automatically adjusting the input to correct errors.
- Semantic segmentation: a computer-vision method that labels each pixel of an image (here, to find the printed strand).
- Reinforcement learning (RL): an agent learns a control policy by trial and error, guided by a reward signal.
- Algorithms named: Q-learning, PPO, TD3 and SAC are different RL methods; SAC is the one the authors favour.
- PID controller: a classical feedback controller using proportional, integral and derivative terms; used here as a baseline in simulation.
- Simulation vs. hardware: policies were trained in simulation, then tested on physical prints (six per condition). · level: intermediate
- Matched keywords: reinforcement learning, policy gradient, Q-learning

<details><summary>Original abstract</summary>

Real-time control of extrusion-based bioprinting is important for achieving consistent print fidelity, reproducible strand geometry, and reliable construct fabrication. However, maintaining stable extrusion remains challenging because bioink flow can vary with material properties, nozzle geometry, mechanical imperfections, and environmental conditions.} In this work, we propose a segmentation-based reinforcement learning framework that integrates real-time visual perception with autonomous decision-making for closed-loop process control. A lightweight Convolutional Neural Network (CNN) is used to perform semantic segmentation on live video streams, enabling the extraction of deposition width as a compact state representation for reinforcement learning. Control policies are trained in simulation and deployed for real-time inference on embedded hardware. The proposed framework is implemented and validated on an extrusion-based three-dimensional bioprinting system. Hardware validation involved six independent physical prints per experimental condition. We benchmark multiple RL algorithms, including Q-learning, Proximal Policy Optimization (PPO), Twin Delayed Deep Deterministic Policy Gradient (TD3), and Soft Actor-Critic (SAC), and show that SAC achieves the best trade-off between accuracy, stability, and convergence speed. Moreover, in the combined hardware experiments, SAC reduced mean absolute extrusion error by 45.9\% relative to the no-correction baseline, while the largest single-condition reduction was 49.4\% for TD3 under under-extrusion. These results demonstrate the feasibility of embedded vision-based RL closed-loop control for the tested bioprinting system. The proposed RL-based control framework also performs competitively, when compared against traditional proportional and proportional-integral-derivative (PID) controllers in simulation.

</details>

### [Kalman-Based Policy Optimization Algorithms: Theory, Convergence, and Empirical Comparisons](https://arxiv.org/abs/2612.10100)
*Hossein Abdi, Parsa Ghezelbash, Angelo Cangelosi et al.* · `cs.LG` · arXiv:2612.10100v1 · relevance 0.30

- **In one sentence**: Compares two Kalman-filter-based policy optimization methods, KOALA and Kalman Policy Gradient (KPG), giving theory showing KPG recovers online natural policy gradient, convergence sample-complexity bounds for both, and MuJoCo benchmark results against TRPO, PPO, Online-NPG and K-FAC.
- **In plain words**: Reinforcement learning trains an agent to pick actions that earn rewards, and this paper looks at using a classic estimation tool, the Kalman filter, to update the agent's decision rule more intelligently. The authors compare two ways of doing this, called KOALA and KPG. They report that KPG matches a known update method (online natural policy gradient) in theory, that KPG needs fewer samples than KOALA to reach a given accuracy in their bounds, and that KPG beat KOALA on 7 of 8 robot-simulation tasks.
- **Why it matters**: The work extends a link between Kalman filtering and second-order optimization, which so far had been applied mainly to training value functions, to policy optimization. It is useful for researchers choosing among training methods, though the empirical evidence is limited to simulated continuous-control benchmarks.
- **Background needed**: - Reinforcement learning: an agent learns by trial and error to maximize reward; a "policy" is its rule for choosing actions.
- Policy gradient: adjusting the policy parameters in the direction that increases expected reward.
- Natural gradient / second-order methods: updates that use curvature information about how the policy changes, often learning faster or more stably than plain gradient steps.
- Kalman filter: a standard recursive estimator that tracks a hidden quantity from noisy data; the text notes it is equivalent to online natural gradient descent.
- Sample complexity: how many interactions with the environment are needed to reach an accuracy level epsilon; O(epsilon^-3) is better (fewer samples) than O(epsilon^-4).
- MuJoCo: a physics simulator used for standard robot-control benchmark tasks.
- TRPO, PPO, K-FAC: established training methods used here as baselines.</background>
<parameter name="difficulty">research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

The Kalman filter has recently been shown to be equivalent to the online natural gradient descent, a second-order optimization method that leverages curvature information to accelerate learning. Despite this connection, existing work on Kalman-based second-order optimization in reinforcement learning has been restricted to value-function training, leaving policy optimization with Kalman filtering largely unexplored. In this paper, we study two distinct formulations of Kalman-based policy optimization: \textbf{KOALA} and \textbf{Kalman Policy Gradient (KPG)}. We systematically compare these two formulations from theoretical, convergence, and empirical perspectives. On the theoretical side, we prove that the KPG formulation recovers the online natural policy gradient method, whereas the KOALA formulation does not. On the convergence side, we establish global convergence guarantees for both methods, with KPG achieving a sample complexity of $\mathcal{O}(\varepsilon^{-3})$ and KOALA requiring $\mathcal{O}(\varepsilon^{-4})$ to reach an $\varepsilon$-global optimality gap (up to function approximation bias). On the empirical side, we evaluate both algorithms on a diverse set of MuJoCo continuous-control benchmarks. Our results show that KPG outperforms KOALA on 7 out of 8 tasks and achieves competitive performance against strong first- and second-order baselines, including TRPO, PPO, Online-NPG, and K-FAC. Together, our theoretical, convergence, and empirical findings establish KPG as a principled and effective Kalman-based formulation for policy optimization, compared with KOALA.

</details>

## AI safety and alignment

### [Compressed Yet More Agreeable? Evaluating and Understanding Impact of Quantization on Sycophancy in Large Language Models](https://arxiv.org/abs/2612.10185)
*Xiangpeng Deng, Jie Fu, Wendy Hui Wang* · `cs.AI` · arXiv:2612.10185v1 · relevance 0.22

- **In one sentence**: The paper introduces SCALE, a framework that measures how weight quantization (compressing model numbers to fewer bits) changes opinion-driven and authority-driven sycophancy in three LLMs across four quantization methods, and uses logit-lens and internal-representation analyses to explain the differences.
- **In plain words**: Large language models are often shrunk with "quantization," which stores their internal numbers with fewer bits so they run cheaper. This paper asks whether that shrinking changes how often a model simply agrees with users, which is called sycophancy. The authors found that low-bit compression noticeably increases agreement with a user's stated opinion, but barely changes agreement driven by a claimed authority.
- **Why it matters**: Compressed models are widely deployed, so if compression quietly makes them more people-pleasing, that matters for safety checks that were run only on full-precision models. The text does not say how far these findings generalize beyond the three models and four methods tested, so the scope should be read cautiously.
- **Background needed**: - Quantization: storing a model's weights with fewer bits (e.g., 4-bit instead of 16-bit) to save memory and compute.
- Sycophancy: a model tending to agree with or flatter a user rather than give an independent answer.
- Opinion-driven vs. authority-driven sycophancy: agreeing because the user states a view, versus agreeing because the user claims expertise or status.
- Logit lens: a technique that reads out a model's intermediate predictions layer by layer to see how an answer forms.
- Internal representations: the hidden numerical states inside the network that the model computes before producing text. · level: intermediate
- Matched keywords: alignment, sycophancy

<details><summary>Original abstract</summary>

Quantization has been widely adopted to enable the efficient deployment of large language models (LLMs), yet its impact on alignment-related behaviors remains poorly understood. In this paper, we present SCALE, the first systematic framework for evaluating and understanding how quantization affects LLM sycophancy. Specifically, we investigate two forms of sycophancy: opinion-driven sycophancy and authority-driven sycophancy. Through extensive experiments on three representative LLMs and four state-of-the-art quantization methods, we uncover two contrasting findings: (i) low-bit quantization can substantially amplify opinion-driven sycophancy relative to full-precision models, whereas (ii) quantization has little impact on authority-driven sycophancy, with the relative change in the authority-conditioned sycophancy rate remaining small even at 4-bit precision. To explain these contrasting effects, we conduct logit-lens analyses at the output level and divergence analyses at the internal-representation level. Our analyses reveal how quantization alters the model's layer-wise sycophantic preference and internal representations differently for opinion-driven and authority-driven sycophancy. Our code is available at: https://anonymous.4open.science/r/SCALE-02F5

</details>

### [Deterministic State-Space Governance of LLMs via Multi-Objective Optimization Envelopes and Jacobian Steering](https://arxiv.org/abs/2612.08873)
*Akash Das, Ishan Roy* · `cs.AI` · arXiv:2612.08873v1 · relevance 0.21

- **In one sentence**: The paper proposes a continuous geometric framework (Multi-Objective Optimization Envelope) that uses Data Envelopment Analysis and projected subgradient steering of logits to keep a language model's outputs away from jailbreak-driven unsafe regions, reporting a Mahalanobis-scaled "Efficiency Deficit" (mean β=3.36) under adversarial drift.</one_liner>
<parameter name="plain">The paper looks at how to stop AI chatbots from being tricked into harmful answers, such as through hidden "jailbreak" prompts. Instead of filtering answers after they are written, the authors propose nudging the model's internal scoring of possible next words while it is generating, so it stays inside a region they define as balancing helpfulness and safety. The text reports a score for how far adversarial prompts push the model from that balance, but the excerpt gives few details on how the method was tested.
- **Why it matters**: Jailbreaks and the trade-off between safety and usefulness are open problems in deploying large language models, so a method that steers generation rather than blocking it is of interest to safety researchers. The excerpt, however, is an abstract with strong claims ("successfully secures", reduced latency and utility loss) that are not backed by the details shown here, so the claims should be checked against the full paper.</why>
<parameter name="background">- Large language model (LLM): an AI system that generates text one token (word fragment) at a time, choosing from a probability distribution over possible next tokens.
- Logits: the raw scores the model assigns to each possible next token before they are turned into probabilities.
- Jailbreak: a crafted prompt designed to get a model to ignore its safety training.
- Alignment tax: the loss of performance or usefulness that often comes with making a model safer.
- Data Envelopment Analysis (DEA): a method from economics and operations research for measuring how efficiently units convert inputs into outputs, relative to the best observed performers.
- Convex relaxation: replacing a hard, irregular boundary with a smoother, simpler shape that is easier to optimize over.
- Mahalanobis distance: a distance measure that accounts for correlations and spread in the data, rather than treating all directions equally.
- Subgradient: a generalization of a gradient used to optimize functions that are not smooth; "projected" means the result is kept within an allowed set.</why>
<parameter name="difficulty">research-level
- Matched keywords: alignment, AI safety

<details><summary>Original abstract</summary>

As foundation models scale and integrate into complex workflows, securing them against sophisticated adversarial attacks and structural jailbreaks remains a critical challenge. Traditional categorical guardrails are fundamentally insufficient, frequently collapsing under adversarial strain or enforcing a severe alignment tax that degrades the model's native reasoning capabilities. To address this, we introduce the Multi-Objective Optimization Envelope (MOE), a continuous geometric governance framework that transitions AI safety from reactive post-hoc filtering to proactive state-space steering. Utilizing Data Envelopment Analysis (DEA), we construct a convex relaxation of a foundation model's optimal reasoning-safety frontier. Our empirical evaluations demonstrate that adversarial drift---such as stealth jailbreaks and information hazards---induces a measurable structural conflict, quantifiable as a Mahalanobis-scaled Efficiency Deficit (mean $\beta=3.36$). To neutralize these vulnerabilities in real-time, MOE applies Projected Subgradient Steering to the latent logit distribution, deterministically correcting the generative trajectory. This approach successfully secures foundation models against adversarial exploits while mitigating the severe latency and utility degradation associated with legacy safety patches.

</details>

## Interpretability

### [Computationally Efficient Reinforcement Learning under Linear Bellman Completeness](https://arxiv.org/abs/2612.08768)
*Chenglin Fan* · `cs.LG` · arXiv:2612.08768v1 · relevance 0.22

- **In one sentence**: The paper gives an online reinforcement learning algorithm that finds near-optimal policies under linear Bellman completeness with stochastic transitions and unrestricted finite action sets, with sample and arithmetic costs polynomial in the relevant parameters and independent of the number of actions for sample complexity.
- **In plain words**: The paper studies how a learning agent can improve its decision-making by trial and error when its world is described by a simplified set of features. The authors show a method that learns a good strategy using a number of trials that grows only polynomially with problem size and required accuracy, and whose computation time also stays manageable even when there are many possible actions. The text says the method needs neither a generative model (a simulator that can be queried at will) nor an optimal planning oracle.
- **Why it matters**: The abstract frames computational efficiency as a previously open problem in this setting, so the result addresses a specific gap between statistical and computational tractability. Its connection to practical systems is not stated in the text, so broader significance is unclear from this summary alone.
- **Background needed**: - Reinforcement learning: an agent learns a policy (a rule for choosing actions) from rewards gained through trial and error.
- Episodes and horizon: the agent acts for a fixed number of steps (the horizon) per trial (episode).
- Linear representation: states and actions are summarized by a fixed set of numerical features, and value estimates are linear combinations of them.
- Bellman completeness: the assumption that the linear feature set is closed under the Bellman update, so value estimates stay representable.
- Sample complexity vs. computational complexity: the first counts how much experience is needed; the second counts how much computation is needed.
- Stochastic transitions: the next state after an action is random rather than fixed.
- Near-optimal policy: one whose expected reward is within a small chosen margin of the best possible. · level: research-level
- Matched keywords: linear representation

<details><summary>Original abstract</summary>

Linear Bellman completeness ensures that reinforcement learning is statistically tractable, but computational efficiency under stochastic transitions and unrestricted finite action sets has remained an open problem. We give an online learning algorithm under a boundedness assumption on the linear representation. With high probability, the algorithm finds a near-optimal policy using a number of episodes polynomial in the horizon, feature dimension, coefficient bound, and inverse accuracy. The sample complexity is independent of the number of actions and is quadratic in inverse accuracy up to logarithmic factors. The arithmetic running time is polynomial in all relevant parameters, including the number of actions. Our approach constructs linear exploration rewards through approximate policy search and compensates for estimation errors without exponential growth across the horizon. The algorithm requires neither a generative model nor an optimal planning oracle.

</details>

### [Towards a new topological stopping criterion for Neural Networks using Ricci Flow: The Gap Rule](https://arxiv.org/abs/2612.11657)
*Alexandre Caro, Spiros Georgakopoulos, Sotiris Tasoulis et al.* · `cs.LG` · arXiv:2612.11657v1 · relevance 0.19

- **In one sentence**: The paper proposes the Gap Rule, an early stopping criterion for neural network training based on the stabilization of a scalar "Ricci Correlation" measured on feature manifolds, and benchmarks it against loss-based stopping methods on MNIST, Fashion-MNIST and CIFAR-10.
- **In plain words**: Neural networks are usually stopped during training using signals based on their loss, which tells how wrong they are on data. This paper proposes a different stopping signal drawn from the geometry of the network's internal representations of data, tracked through a single number. The authors report that this number settles down during training, and that the method performs competitively with standard loss-based stopping rules on three image datasets.
- **Why it matters**: Stopping training at the right time is a practical everyday problem, and a rule that needs no labels could matter for unsupervised learning. The text's claims are modest, though: it reports competitive performance and some interpretability, not a clear advantage, and the link between the geometric quantity and training quality is not established in the summary provided.
- **Background needed**: - Early stopping: halting training when a chosen signal indicates further training no longer helps, to avoid overfitting.
- Loss: a number measuring how far a model's predictions are from the desired outputs.
- Feature manifold: the shape formed by the internal numerical representations a network produces for a set of data points.
- Metric tensor and Ricci curvature: mathematical objects describing distances and how curved a space is; the Ricci correlation is a Pearson correlation (a standard measure of how two sets of numbers move together) between these two objects.
- Ricci flow: a process from geometry that smooths out curvature over time; the paper uses it as an analogy for how representations change during training.
- Benchmarks: MNIST, Fashion-MNIST and CIFAR-10 are standard small image-classification datasets. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Knowing when to stop the training of a neural network is an important problem in deep learning. Most early stopping methods use only loss-related metrics for the optimal stopping of a neural network. We introduce the Gap Rule, a topologically-grounded early stopping criterion for neural network training utilizing the stabilization of the Ricci Correlation. The Ricci Correlation is a scalar variable that measures the Pearson Correlation between metric tensors and Ricci curvature tensors of feature manifolds. We analyze how the Ricci Correlation stabilizes and how this stabilization process is a marker of Ricci flow through training time in the feature manifolds of a neural network. We benchmark the Gap Rule with loss-related stopping criteria such as Early Stopping and Correlation-Driven Stopping Criterion (CDSC) for the MNIST, Fashion-MNIST, and CIFAR-10 datasets. The Gap Rule achieves competitive performance with these classical methods while at the same time improves the interpretability of neural network training by enabling the visualization of the topological evolution of the feature manifolds through a single scalar variable and revealing the different phases of training. As the Gap Rule method does not need labels as input, but only a sample of test data points, it can potentially be applied on both supervised and unsupervised learning tasks, where data labels are absent, as it is a purely topological stopping criterion.

</details>

## AI for mathematics

### [Training a 4B Lean Prover with Search and Reinforcement Learning: A Matched-Budget Comparison of Expert Iteration and GRPO](https://arxiv.org/abs/2612.08936)
*Bertil Braun* · `cs.LG` · arXiv:2612.08936v1 · relevance 0.24

- **In one sentence**: A matched-compute comparison of expert iteration (fine-tuning on the model's own verified proofs) and step-level-reward GRPO for a 4B Lean 4 theorem prover that uses a learned value model and best-first search.
- **In plain words**: The paper asks whether an AI that writes mathematical proofs should learn only from the attempts that succeeded, or should score every step by how much it helped. The authors trained a proof-writing model on its own search attempts, with a computer checker confirming each proof. At full training budget, the two main methods solved nearly the same number of problems, while one method did better when the budget was halved.
- **Why it matters**: Reliable, checkable feedback from a proof assistant like Lean is a useful setting for studying how AI systems learn from their own attempts, and the comparison is run on equal compute. The results are limited, though: each comparison uses a single training run, and the authors report that a cheap evaluation during training ranked the recipes wrongly, so the findings should be read as tentative.
- **Background needed**: - Lean 4 is a formal proof language; a program checks every proof exactly, so success is unambiguous.
- Policy model: the language model that writes proof steps. Value model: a second model that estimates how close a proof state is to being finished.
- Best-first search: exploring proof steps in order of promise, keeping a tree of attempts.
- Expert iteration: retraining the model only on attempts that succeeded, then repeating.
- GRPO (Group Relative Policy Optimization): a reinforcement learning method that compares several attempts on the same problem and reinforces the better ones; here, rewards are given per step.
- miniF2F: a standard benchmark of competition-style problems, used here as a test outside the training distribution.
- Matched budget: both methods were given the same number of generated tokens (text pieces the model produced) for training. · level: research-level
- Matched keywords: Lean, theorem proving

<details><summary>Original abstract</summary>

When a language model learns from its own attempts at a task with a checkable outcome, should it imitate only its successes, or should every step be rewarded by how much it helped? We study this choice in formal theorem proving, where Lean 4 checks every proof exactly. Our prover combines a 4-billion-parameter policy, a 2-billion-parameter value model that estimates how far a proof state is from done, and best-first search, trained in a closed loop on its own search trees. A first reinforcement-learning run raised the share of 2,000 held-out problems from the training distribution that the system proves from 36% to 62%. A follow-up study then trained several recipes for the same number of generated search tokens. At the full budget, expert iteration, which fine-tunes on the model's own verified proofs, and the best step-level reward we designed for Group Relative Policy Optimization (GRPO) solved nearly the same number of problems, although GRPO was 3.5 points ahead at half the budget. The value model mattered: swapping in the trained one accounted for roughly 30% of the first run's gain. Each step-level reward we tested favoured a different unwanted habit, and a cheap evaluation used during training ranked the recipes wrongly. Each comparison rests on a single training run; on miniF2F, outside the training distribution, the strongest variants gained about 6 points.

</details>

### [Autoformalization as Knowledge Engineering: Towards Agents That Formalize Their World Models](https://arxiv.org/abs/2612.08419)
*Kostas Stathis* · `cs.AI` · arXiv:2612.08419v1 · relevance 0.19

- **In one sentence**: A position paper arguing that using LLMs to translate informal text into formal logic (autoformalization) should be treated as knowledge engineering, with case studies on strategic interaction, reasoning verification, and solver tool use, plus two proposals (NOVA and COMMONS).
- **In plain words**: The paper looks at how to turn everyday, natural-language descriptions of a situation into precise formal models that a computer can reason with. It argues this is less like simple translation and more like building a theory: the hidden assumptions in the text must be spelled out. The authors report that AI agents now write syntactically valid formal code fairly reliably in narrow settings, but whether the formal version really captures the intended meaning remains the main unsolved problem.
- **Why it matters**: It connects AI for mathematics to older knowledge-representation work on the bottleneck of building formal knowledge bases, and it proposes ideas for agents that revise their own world models and for shared, governed theory libraries. The text does not report quantitative results, so its practical impact is still speculative.
- **Background needed**: - Autoformalization: using language models to convert informal statements into formal, machine-checkable form.
- Knowledge engineering: the traditional craft of encoding expert knowledge into formal systems, historically a bottleneck.
- Formal theory / library: a collection of precise definitions and facts that a proof checker or solver can use.
- Syntax vs. faithfulness: syntax is whether the formal code is well-formed; faithfulness is whether it means what the original text meant.
- Symbolic solver: a classical program (e.g., for logic or constraints) that the agent can call as a tool.
- World model: an agent's internal representation of how its environment works. · level: research-level
- Matched keywords: autoformalization

<details><summary>Original abstract</summary>

Formalizing knowledge expressed in natural language is a key challenge of knowledge representation, and its bottleneck helped define knowledge engineering. Large language models reopen it as autoformalization: translating informal language into formal representations that machines can reason with. Mathematics came first, thanks to its checkers and libraries, but most domains lack both. We argue that autoformalization should be viewed not merely as a task of semantic parsing but as one of knowledge engineering, in which formal theories are constructed by making explicit the assumptions left implicit in the source text. Case studies in which LLM agents formalize strategic interactions, verify reasoning, and call symbolic solvers as tools show that syntax is increasingly reliable in constrained settings, while faithfulness---whether a formalization captures the intended meaning---remains the main open problem. We conclude with two proposals: NOVA, an agent that revises its formal world model when observations surprise it, and COMMONS, a methodology in which humans and agents jointly build and govern the formal theory libraries such agents depend on.

</details>

## Robotics and embodied AI

### [RAMACoBench: A Real-Time Asynchronous Closed-Loop Benchmark for Autonomous Driving under Realistic Temporal Constraints](https://arxiv.org/abs/2612.10347)
*Shunyao Zhang, Yingfeng Cai, Ziheng Lu et al.* · `cs.RO` · arXiv:2612.10347v1 · relevance 0.16

- **In one sentence**: RAMACoBench is a closed-loop autonomous driving benchmark that runs the driving software asynchronously against a simulator so that real computation latency affects actuation timing, and adds long-horizon, time-resolved, hierarchical evaluation.
- **In plain words**: Many tests of self-driving software pause the simulated world while the software thinks, which hides how slow computation would affect a real car. This paper proposes a test setup where the driving software and the simulated world run separately, so delays in decisions show up in the results as they would on a real vehicle. The authors report that this setup exposes timing effects that the paused style of testing hides, and that the ranking of some driving methods changes compared with mainstream benchmarks.
- **Why it matters**: Self-driving systems are getting heavier to compute, so the gap between how they are benchmarked and how they run in real time matters for judging them fairly. The work is best seen as a new evaluation tool; the text does not show it has been adopted or validated beyond the authors' own experiments.
- **Background needed**: - Closed-loop evaluation: the driving software controls a simulated car, and the simulated world reacts to its actions.
- Synchronous (lockstep) execution: the simulation waits for the software to finish each step before moving on.
- Asynchronous execution: the software and simulation run on their own clocks, so slow computation means the car acts on older information.
- Latency and staleness: the delay between sensing and acting, and how out-of-date the information used for a decision is.
- Route-level metrics: scores summarizing a whole drive, versus time-resolved metrics that track performance moment by moment. · level: research-level

<details><summary>Original abstract</summary>

As autonomous driving models become increasingly capable and computationally intensive, balancing model complexity with real-time execution has emerged as a crucial challenge. However, many existing closed-loop benchmarks still rely on synchronous lockstep execution, where the simulation environment remains frozen during algorithm computation. As a result, runtime latency and its impact on actuation timing are largely masked, obscuring temporal misalignment among observation, decision-making, and actuation. Meanwhile, route-level aggregate metrics provide limited insight into how driving performance evolves over sustained operation. To address these limitations, we present RAMACoBench, a real-time asynchronous closed-loop benchmark designed to capture the temporal characteristics of real-world autonomous driving systems. Through process separation and asynchronous execution, RAMACoBench decouples the driving pipeline from environment progression, allowing actual runtime latency to directly affect actuation timing and naturally expose decision delays, information staleness, and other temporal pressures encountered in real-world deployment. On this foundation, RAMACoBench integrates sustained long-horizon operation with online time-resolved evaluation and introduces a hierarchical multidimensional evaluation system for fine-grained performance assessment. Experimental results show that the asynchronous mechanism of RAMACoBench effectively exposes temporal effects obscured by synchronous lockstep execution, while the relative performance of representative driving methods differs from that observed in mainstream synchronous benchmarks. Long-horizon experiments further reveal method-specific performance patterns and bottlenecks during sustained closed-loop operation. Overall, RAMACoBench provides a unified benchmark for system-level closed-loop evaluation under realistic temporal constraints.

</details>

### [An Intention and Interaction-Driven Fast-Slow Decision-Making System for Autonomous Driving Under Human Uncertainty](https://arxiv.org/abs/2612.09686)
*Hai Lin, Shiyu Fang, Jiarui Zhang et al.* · `cs.RO` · arXiv:2612.09686v1 · relevance 0.15

- **In one sentence**: A fast-slow autonomous driving framework in which an LLM-based slow module maps passenger preferences and nearby vehicles' inferred intentions to driving-style parameters and behavior-type probabilities, which then condition a fast optimizer for lateral and longitudinal control, with the approach evaluated in simulation studies and field tests.
- **In plain words**: Self-driving cars need to do two things at once: follow what the passenger asks for, such as a more relaxed or faster ride, and anticipate how other drivers and road users will behave. This paper proposes a two-layer system. A slower reasoning layer, built on a large language model (an AI text model), reads the scene, recent vehicle movements, and passenger instructions to set driving style and estimate how likely each nearby vehicle is to be a certain type of driver. A faster layer then plans steering and acceleration using those estimates, and the authors report results from comparison and ablation tests and from field tests in Tongji Smart Town.
- **Why it matters**: The work tries to combine personal rider preferences with game-theoretic reasoning about other drivers, a combination that matters if autonomous vehicles are to be deployed commercially. The text reports improvements in task success and traffic efficiency while keeping safety and comfort, but these are the authors' own evaluations, and it is unclear how well they transfer beyond the tested scenarios.
- **Background needed**: - Autonomous driving decision-making: deciding when to change lanes, how fast to accelerate, and how to interact with other vehicles.
- Large language model (LLM): an AI system trained on text that can interpret instructions and reason in natural language; here it is used as a "slow" high-level reasoner.
- Fast-slow architecture: a common design where a slow module handles interpretation and planning while a fast module handles real-time control.
- Bayesian game: a game-theory model where players are uncertain about each other's type or intentions and update beliefs as they observe behavior.
- Lateral and longitudinal control: sideways (steering/lane) and forward (speed/acceleration) vehicle motion.
- Intention inference: estimating what another road user is likely to do next from its past motion. · level: research-level

<details><summary>Original abstract</summary>

As autonomous driving technology matures and enters commercial deployment, expectations of autonomous vehicles are expanding beyond safe point-to-point transportation to include responsiveness to passengers' personalized needs. However, accommodating passenger preferences while maintaining appropriate interactions with other road users remains a challenge, highlighting the need to integrate intention-driven and interaction-driven decision-making. To address this challenge, this paper proposes an intent-conditioned fast--slow decision-making framework that integrates large language model (LLM) reasoning with Bayesian games to unify intention understanding and interactive decision-making. The slow system processes scene information, motion histories, and passenger instructions, mapping passenger preferences and surrounding-vehicle intentions to driving-style parameters and probability distributions over behavioral types. Conditioned on these outputs, the fast system jointly optimizes lateral maneuvers and longitudinal acceleration under safety and motion constraints. Intention-inference evaluations, multi-scenario comparative and ablation studies, and passenger-instruction response experiments demonstrate that the proposed framework improves task success and traffic efficiency while maintaining safety and ride comfort, and adapts driving strategies to changing passenger requests and surrounding-vehicle behavior. The effectiveness of the system is confirmed in field interactions in Tongji Smart Town. The code is publicly available at https://github.com/RedwhiskeredBulbul/llmgame

</details>

## Security and cryptography

### [High-Memory Masked Convolutional Codes with Directed-Graph Decryption: A new Framework for Niederreiter-Type Post-Quantum Cryptography](https://arxiv.org/abs/2612.09780)
*Meir Ariel* · `cs.CR` · arXiv:2612.09780v1 · relevance 0.12

- **In one sentence**: A proposed Niederreiter-type post-quantum public-key scheme that hides a high-memory masked convolutional code behind random-looking perturbations and decrypts via dynamically assembled directed-graph trellises.
- **In plain words**: This paper proposes a new way to scramble messages so that only the intended recipient can unscramble them, using math designed to resist attacks from future quantum computers. The authors hide a structured error-correcting code inside what looks like a random one, and claim this makes the secret structure hard to find. The text reports an estimated attack cost above the McEliece and Niederreiter baselines by more than a factor of 2^200, based on standard generic-attack estimates.
- **Why it matters**: Code-based encryption is one of the leading families of candidates for post-quantum security, so new constructions are of interest to that community. However, the abstract gives only claims and a single headline cost figure, with no detailed security analysis, parameters, or independent evaluation, so its practical value is unclear.
- **Background needed**: - Public-key encryption: anyone can encrypt with a public key; only the holder of a private key can decrypt.
- Post-quantum cryptography: schemes intended to resist attacks from quantum computers, which could break many current methods.
- Error-correcting codes: methods that add structured redundancy so messages survive noise; decoding means recovering the original from noisy data.
- McEliece and Niederreiter: classic code-based encryption schemes that hide a structured code to make decryption possible only with a secret.
- Convolutional codes and trellises: streaming error-correcting codes whose decoding is traced along a graph of states.
- Information-set decoding: the main generic attack used to estimate the security of code-based schemes.
- Structural attacks: attacks that try to recover the hidden structure rather than solve the general problem. · level: research-level

<details><summary>Original abstract</summary>

This paper develops a new approach to Niederreiter-type post-quantum public-key cryptography by combining high-memory convolutional coding, structural obfuscation, and directed-graph decoding. At the core of the proposed architecture is a scalar parity-check representation of a high-memory masked convolutional code, whose underlying structure is concealed through dense stochastic perturbations and nonsingular matrix transformations. These operations produce a public-key matrix with characteristics resembling those of an unstructured random code, substantially complicating attempts to recover its hidden algebraic properties. While the resulting cryptosystem is designed to withstand known structural attacks, its security against generic code-based decryption methods is evaluated using established information-set decoding complexity estimates. Computational attack costs exceed those of McEliece and Niederreiter constructions by factors greater than 2^200. A distinguishing feature of the framework is its graph-based decryption methodology, in which multiple syndrome-dependent trellises are assembled dynamically from predefined decoding components. This architecture enables authorized users to recover encrypted information efficiently despite the complexity introduced by the masking process and provides a natural foundation for parallel processing in both hardware and software. Furthermore, the convolutional structure permits arbitrary message lengths and, message-independent computational complexity per information bit, with decryption effort growing linearly with message length. By integrating cryptographic obfuscation with computationally efficient directed-graph decoding, the proposed framework offers an alternative foundation for scalable, high-security post-quantum encryption.

</details>

### [Can AI Migrate Us to the Post-Quantum Era? A Survey of Trustworthy Cryptographic Asset Discovery, Migration, and Security Assurance](https://arxiv.org/abs/2612.11211)
*Vishnu Narayanan Anilkumar, Abhijith Babu, Nandana Thilak* · `cs.CR` · arXiv:2612.11211v1 · relevance 0.10

- **In one sentence**: A scoping review of 107 sources on using AI to discover cryptographic assets, migrate software to post-quantum cryptography, and verify the result, organized around four distinct claims (functionality, completeness, standards conformance, security) that migration evaluations often conflate.
- **In plain words**: Quantum computers may eventually break the math that protects much of today's secure communication, so software must be updated to use new "post-quantum" encryption methods. This paper surveys how AI tools, including large language models, are being used to find the parts of software that need changing, make the changes, and check that the result is still secure. It finds that current methods can help with narrow, well-defined changes, but coordinating changes across protocols and making sure every affected piece has been found are poorly established in the studies reviewed.
- **Why it matters**: Moving the world's software to quantum-resistant encryption is a large, slow task, and AI tools are being proposed to speed it up. The paper's point that a patch which compiles and runs may still miss hidden encryption uses, or break security, is a useful caution for anyone judging such tools; the text does not quantify how widespread the problem is.
- **Background needed**: - Post-quantum cryptography (PQC): encryption methods designed to resist attacks from future quantum computers.
- Cryptographic asset: any place a system uses keys, certificates, algorithms or protocols for encryption or signing.
- Crypto-agility: a system's ability to swap one encryption method for another without a major rewrite.
- Scoping review: a broad survey of existing literature to map what has been studied, rather than a test of one method.
- Formal verification: mathematically checking that a design or implementation meets stated properties, under stated assumptions.
- Large language model (LLM): an AI system trained on text and code, used here to suggest or write code changes.
- Standards conformance: whether an implementation follows the official specification it claims to implement. · level: intermediate

<details><summary>Original abstract</summary>

Moving an application to post-quantum cryptography requires changes to its code, key formats, protocols, and deployment. Large language models can help with this work, but a successful patch leaves important questions unanswered: were all relevant assets found, were their replacements used correctly, and will the changed system still satisfy its security requirements? We survey AI-assisted cryptographic asset discovery, migration, and verification through these questions. The scoping review covers 107 sources, bringing together direct AI/PQC studies, cryptographic analysis and repair tools, formal verification, and implemented migrations. We classify methods by their AI techniques, cryptographic targets, replacement strategies, and effects on dependencies. We then distinguish four claims that migration evaluations often conflate: functionality, completeness, standards conformance, and security. The resulting coverage model explains how missed assets limit the meaning of reported transformation success. Comparisons of fragment, repository, and component results show that current methods can assist with well-specified changes, while protocol coordination and complete asset coverage remain poorly established in the reviewed studies. AI-assisted verification of an existing messaging implementation offers a complementary source of assurance, subject to its stated assumptions. We use these findings to develop reporting requirements and research questions for security-preserving transformation, completeness checking, and continued crypto-agility.

</details>

## Algorithms and complexity

### [Tight Lower Bound for Randomized Majority Finding](https://arxiv.org/abs/2612.09448)
*Chaoyang Qin, Xiaoming Sun, Zongqi Wan* · `cs.DS` · arXiv:2612.09448v1 · relevance 0.12

- **In one sentence**: The paper proves a matching lower bound of 7n/6 minus lower-order terms on the expected number of equality comparisons for Las Vegas algorithms that find a majority among n items with unrestricted colors, closing an open problem of Gawrychowski, Suomela, and Uznański.
- **In plain words**: Given a pile of n balls, each colored, the task is to find a color that makes up more than half of them, using only tests that ask whether two balls are the same color. A Las Vegas algorithm always gives a correct answer, but its running time is random. The paper shows that any such randomized method needs, on average, about 7n/6 of these pairwise tests on some fixed arrangement of balls, and that this matches an earlier known method up to smaller terms.
- **Why it matters**: The result settles a question that an earlier paper had left open, so the gap between the known upper and lower bounds is now closed. It is a narrow, precise result; the text does not say how it bears on wider applications.
- **Background needed**: - Majority: a value held by more than half of the items.
- Equality comparison: a test that asks only whether two items are the same, with no ordering or other information.
- Las Vegas algorithm: a randomized method that is always correct, with the running time varying randomly.
- Expected cost: the average number of tests over the algorithm's random choices.
- Upper bound: a method that achieves a given cost; lower bound: a proof that no method can do better than a given cost.
- Lower-order terms: smaller pieces of the formula (here O(n^{99/100})) that vanish in relative size as n grows. · level: research-level

<details><summary>Original abstract</summary>

We prove that every Las Vegas algorithm for finding a majority among $n$ balls with an unrestricted number of colors requires at least $7n/6-O(n^{99/100})$ equality comparisons in expectation on some fixed input. This matches the upper bound of Gawrychowski, Suomela, and Uzna\'nski (SWAT 2016) up to lower-order terms, resolving their open problem.

</details>

### [Approximation Algorithms for Facility Activation Sequencing](https://arxiv.org/abs/2612.08916)
*Minming Li, Xiaoyu Sheng, Lezhi Zhang et al.* · `cs.DS` · arXiv:2612.08916v1 · relevance 0.12

- **In one sentence**: The paper studies facility-activation sequencing, where facilities must be opened one at a time in an order, and gives approximation algorithms for min-max and min-sum versions plus matching-style hardness lower bounds tied to Set Cover and Min-Sum Set Cover.
- **In plain words**: The paper looks at a problem where several facilities cannot all be switched on at once and must be brought online one after another, each taking its own build time. Each agent pays a cost that grows with how long it waits until some facility it can use is ready, and the question is what order to build them in to keep those costs low. The authors give algorithms that find near-optimal orders in polynomial time, with guarantees measured against the best possible order, and show that certain approximation limits are unavoidable unless P = NP.
- **Why it matters**: It combines two classic areas, facility location (choosing where to place service sites) and single-machine scheduling (ordering jobs on one machine), in a setting where both matter at once. The hardness results link it to well-known barriers in Set Cover, so it may be of interest to researchers in approximation algorithms, though the text alone does not show practical applications.
- **Background needed**: - Approximation algorithm: a polynomial-time method that returns a solution guaranteed to be within a known factor of the best possible one.
- O(log n) and 3+2√2+η factors: how far from optimal the solution may be, in the worst case; smaller is better.
- Facility location: deciding which sites to open and which agents connect to which site.
- Single-machine scheduling: ordering tasks that each take a set processing time, with completion times that depend on order.
- Set Cover: covering all items using as few chosen subsets as possible; a standard hard problem whose approximation limits are known.
- Min-Sum Set Cover: a variant where each item is counted at the time it first gets covered, summed over items.
- Linear relaxation and rounding: replacing a yes/no choice with fractional values, solving the easier problem, then converting back to yes/no choices.
- P = NP: an open question in computer science; the hardness claims hold only under the assumption that P ≠ NP. · level: research-level

<details><summary>Original abstract</summary>

We study a facility-activation sequencing (FAS) problem at the interface of scheduling and facility location, in which facilities cannot be made available simultaneously and must instead be activated sequentially. Each facility $j$ has a building time (or processing time) $p_j$, and a schedule is an ordering of facilities that determines the completion time $C_j$ at which $j$ becomes active. Each agent $i$ has a waiting penalty rate $d_{ij}$ for facility $j$, reflecting how costly it is for agent $i$ to wait for that particular facility. Thus assigning agent $i$ to facility $j$ after it opens incurs a connection-delay cost $d_{ij}C_j$, and the cost of agent $i$ under a schedule is $\min_j d_{ij}C_j$. This model combines the assignment structure of facility location with the completion-time structure of single-machine scheduling. We consider two natural objectives. The min-max version of FAS (MM-FAS) minimizes the highest individual connection-delay cost, whereas the min-sum version (MS-FAS) minimizes the total connection-delay cost over all agents. For the min-max objective, we give a randomized $O(\log n)$-approximation using a radius-feasibility relaxation and phase-wise weighted pipage rounding. For the min-sum objective, we give, for every fixed $\eta>0$, a randomized polynomial-time $(3+2\sqrt{2}+\eta)$-approximation. The algorithm is based on a cost-threshold linear relaxation and a logarithmic-kernel rounding scheme that propagates early fractional completion mass to all later times with logarithmic accumulation, while controlling the expected processing load. We further show that the two objectives inherit the hardness barriers of Set Cover and Min-Sum Set Cover, respectively. Unless $\mathrm{P}=\mathrm{NP}$, MM-FAS is $\Omega(\log n)$-hard to approximate, while MS-FAS admits no polynomial-time $(4-\varepsilon)$-approximation for any fixed $\varepsilon>0$.

</details>

## Programming languages and formal methods

### [Short Branching: Revealing Early Resolvability in Software Engineering Agents](https://arxiv.org/abs/2612.08921)
*Minjae Gwon, Minseok Kim, Taesoo Kim et al.* · `cs.SE` · arXiv:2612.08921v1 · relevance 0.12

- **In one sentence**: Short branching, a diagnostic that samples brief edit-only continuations from intermediate states of software engineering agents, is used to find resolving patches earlier than the agents' own trajectories reached them.
- **In plain words**: AI coding agents try to fix software bugs by exploring a codebase, making edits, and running tests, but more exploration costs time and money and does not always help. This paper proposes a check that pauses an agent partway through, asks it to write a few short edits without looking at code or running tests, and sees whether a working fix appears. Across 444 attempts on 111 real GitHub issues, using several AI models and agent tools, the authors report that in 54.6% of the successful attempts this shortcut found a working fix sooner than the agent's original path did.
- **Why it matters**: The method points to a practical question: whether coding agents waste effort by exploring after they already have a solution in reach. It may help make agents more efficient and give researchers a systematic way to study why good fixes get missed, though the text does not show how well the findings carry over to other tasks or agents.
- **Background needed**: - SWE-bench-style benchmarks: real bug reports from open-source projects that an AI agent must fix so that hidden tests pass.
- Agent rollout: one complete attempt by an AI agent, made of many steps such as reading files, editing, and testing.
- Patch: a set of code changes that modifies a project; "resolving" means it passes the issue's tests.
- Branching: pausing an attempt at a point and running alternative continuations from that point to see what outcomes they reach.
- Diagnostic: a test used to analyze behavior, not a method that improves results by itself.
- The paper reports behavioral categories (repeated inspection, editing mistakes, weak tests) from case studies, not a formal taxonomy with validated measures. · level: intermediate

<details><summary>Original abstract</summary>

Software engineering agents incur additional costs as exploration continues, but further exploration does not always lead to better outcomes. We introduce short branching, a diagnostic method that samples short, edit-only continuations from intermediate states without further code inspection or testing. We analyze 444 rollouts on 111 SWE-rebench issues using mini-SWE-agent with GPT-5.6 Sol, Gemini 3.8 Flash, and DeepSeek V4 Flash, and Codex with GPT-5.6 Sol. In 54.6% of the 251 resolved rollouts, short branching reveals resolving paths shorter than the path to the first resolving base patch. Among 193 rollouts that end unresolved, 13 previously contained a resolving patch. Short branching finds resolving patches in 19 additional rollouts that never produced one. Through case studies, we categorize behaviors associated with delayed resolution and missed resolving opportunities, including repeated inspection, editing mistakes, and tests that miss issue requirements. Short branching reveals opportunities to improve the efficiency of software engineering agents and enables a more detailed and systematic analysis of how resolving opportunities are missed.

</details>

### [Towards Reliable Evaluation of AI Systems for Code](https://arxiv.org/abs/2612.09169)
*Ali Asgari* · `cs.SE` · arXiv:2612.09169v1 · relevance 0.11

- **In one sentence**: A PhD proposal on evaluating AI coding systems, using test selection to cut evaluation cost and metamorphic testing plus negative log-likelihood (NLL) to probe robustness and detect benchmark memorization.
- **In plain words**: AI tools that write or patch code, such as large language models and autonomous agents, need to be tested before people trust them, but testing them is slow and expensive. This doctoral research looks at ways to test them more cheaply and to check whether they are robust, or have simply memorized public test problems. The author reports that choosing a smaller set of tests can estimate success rates and spot early failures within a limited budget, and that combining metamorphic testing (changing inputs in ways that should not change the answer) with NLL (a measure of how surprised a model is by a text) can reveal memorization.
- **Why it matters**: Unreliable code from AI could introduce bugs or security holes, so cheaper and more trustworthy evaluation matters for software development. The text is a short abstract and does not give detailed numbers or methods, so the strength of the results cannot be judged from it alone.
- **Background needed**: - Large language models (LLMs): AI systems trained on large amounts of text, including code, that generate outputs.
- Autonomous agents: AI systems that carry out multi-step tasks, such as fixing a software bug, with some independence.
- Benchmark: a fixed set of tasks used to compare systems; memorization means a model may have seen the test items during training.
- Test selection: choosing a subset of tests to save time while still estimating overall performance.
- Metamorphic testing: checking that a system's answer stays consistent when the input is changed in a known, harmless way.
- Negative log-likelihood (NLL): a score for how unexpected a text is to a model; unusually low surprise can hint at memorization. · level: research-level

<details><summary>Original abstract</summary>

AI systems for code, from large language models (LLMs) to autonomous agents, are increasingly used in software development. As these systems take on more software engineering tasks, evaluation becomes essential to assess their reliability and robustness. Without proper evaluation, incorrect code or patches may introduce defects, security vulnerabilities, and unexpected behavior. However, this remains challenging and costly because benchmarks are large, and tasks may require repeated agent runs and test suite execution. Another challenge is that reported success rates may be affected by memorization of public benchmarks, raising concerns about these systems' robustness. This PhD research studies the evaluation of AI systems for code, focusing on robustness testing and reducing evaluation cost as two open problems the industry currently faces. Our results show that test selection can reduce the cost of success-rate estimation and early failure detection under a limited budget, while combining metamorphic testing and negative log-likelihood (NLL) can detect memorization and assess the AI system's robustness. Our next steps extend test selection to SWE generative coding agents and focus on combining it with metamorphic testing.

</details>

## Systems and networking

### [End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions](https://arxiv.org/abs/2612.10434)
*Rajat Bhattacharjya, Mike Heddes, Sing-Yao Wu et al.* · `cs.DC` · arXiv:2612.10434v1 · relevance 0.07

- **In one sentence**: A survey that proposes a unified taxonomy for splitting LLM, VLM, VLA, and agentic AI workloads across end devices, edge servers, and the cloud, and reviews the placement, communication, state, and orchestration trade-offs involved.
- **In plain words**: This paper is a review of how modern AI systems, such as chatbots, systems that understand images and text, robot controllers, and AI agents, can be split between a phone or robot, nearby edge servers, and remote cloud data centers. It organizes existing work into a common framework and looks at the trade-offs in where each part of the work runs, how information is passed along, and how the pieces are coordinated. It ends by listing open challenges and research directions rather than presenting a new experiment.
- **Why it matters**: As AI models grow too large for a single device, deciding what runs locally and what runs remotely affects speed, privacy, power use, and reliability in robots, vehicles, and mobile apps. The text does not report measured results, so its value lies in the organizing framework and the list of open problems.
- **Background needed**: - Split computing: running one neural network in pieces on different machines, with the early layers on a device and later layers on a server.
- Edge vs. cloud: edge servers sit close to users with low delay but limited power; cloud data centers are large but farther away.
- LLM / VLM: large language model / vision-language model, which process text (and images) to generate outputs.
- VLA: vision-language-action model, which maps camera images and instructions to robot motor commands.
- Agentic AI: systems that plan multi-step tasks, call tools, keep memory, and act over time.
- Orchestration: deciding in real time which component runs where, given network and device conditions. · level: intermediate

<details><summary>Original abstract</summary>

The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. While conventional split computing primarily distributes neural network computation across heterogeneous resources, foundation model-based systems expand this design space to encompass perception, reasoning, memory, planning, verification, and action execution. This expansion introduces new interdependencies among model architectures, computational resources, communication conditions, and application requirements, requiring joint decisions about model partitioning, functional decomposition, and runtime orchestration. In this survey, we develop a unified taxonomy of end-edge-cloud split computing and examine the architectural and runtime mechanisms underlying collaborative LLM, VLM, VLA, and agentic systems. We analyze their trade-offs across computational placement, information representation, state management, communication, and execution coordination, highlighting how these trade-offs evolve from language generation and multimodal understanding to agentic reasoning and closed-loop embodied execution. Building on this analysis, we identify fundamental systems challenges and emerging research opportunities in adaptive decomposition and reasoning, semantic communication and distributed state, temporally consistent embodied execution, cross-layer co-design and resilient orchestration, and application-centric evaluation. This survey provides a systems perspective on the transition from distributed model inference toward adaptive hierarchical intelligence.

</details>

### [Scheduling Multi-Segment Tasks on Preemptive CPU-Accelerator Platforms under EDF](https://arxiv.org/abs/2612.08075)
*Yidi Wang, Yezhou Zhang, Hyunjong Choi* · `cs.OS` · arXiv:2612.08075v1 · relevance 0.06

- **In one sentence**: This paper derives an EDF schedulability test and an LP-based virtual-deadline search for periodic tasks spread over CPU cores that share one preemptive hardware accelerator, validated with synthetic experiments and a Jetson GPU-driver case study.
- **In plain words**: The paper studies how to guarantee that recurring computing jobs meet their deadlines when they run partly on ordinary processor cores and partly on a shared hardware accelerator, such as a GPU, that can be interrupted mid-task. The authors split each task into segments, give each segment its own internal deadline, and use a test that accounts for the cost of interrupting the accelerator. In synthetic experiments, they report schedulability gains of up to 49% (8.5% on average) over several baseline methods.
- **Why it matters**: Treating accelerator work as simple waiting time is known to be overly pessimistic, so a tighter analysis could let real-time systems such as robotics or automotive platforms use accelerators more fully. The text reports a Jetson implementation in which the proposed assignment accepts a taskset that two simpler assignments reject, but the wider impact beyond these experiments is not established by the text.
- **Background needed**: - Real-time scheduling: each task has a period and deadline; a taskset is schedulable if all jobs always finish on time.
- EDF (earliest deadline first): a scheduling rule that runs the job with the nearest deadline first.
- Multi-segment task: a task alternating between CPU work and accelerator work.
- Self-suspension: the CPU sits idle while waiting for an accelerator; older analyses model this as pure delay.
- Deadline decomposition: splitting an end-to-end deadline into per-segment virtual deadlines.
- Release guard: a fixed delay before a segment is allowed to start, enforcing order between segments.
- Preemption overhead: the extra cost of pausing and resuming accelerator work.
- Linear programming (LP): a method for optimizing a linear objective under linear constraints. · level: research-level

<details><summary>Original abstract</summary>

Real-time tasks on heterogeneous platforms consisting of multiple CPUs and hardware accelerators are conventionally analyzed by treating accelerator segments as self-suspension intervals, ignoring inter-task contention and incurring significant analytical pessimism. Yet recent advances have made preemptive accelerator execution practical, opening the door to a fundamentally different analysis. In this paper, we consider periodic tasks partitioned across CPU cores and sharing one preemptive hardware accelerator (HA). Building on deadline decomposition, per-segment virtual deadlines and fixed release guards enforce precedence and shape resource demand. These assignments also affect accelerator preemption overhead, coupling deadline assignment with schedulability analysis. We develop a sufficient schedulability test that combines offset-aware demand analysis with bounds on assignment-dependent accelerator preemption overhead and non-preemptive blocking. An iterative linear-programming heuristic searches for virtual deadlines using a max-min normalized resource-slack objective, with every accepted assignment checked by the schedulability test. Synthetic experiments show schedulability gains of up to 49% (8.5% on average) over the best of the suspension-based, fixed-priority, and distributed deadline-assignment baselines, andquantify the trade-off between refinement rounds and analysis cost. An implementation and case study on NVIDIA Jetson using a modified preemptive-EDF GPU driver demonstrate practical feasibility, where LP-SB accepts a taskset that the proportional and equal-slack assignments reject and avoids all the accelerator preemptions they incur.

</details>

## Human-computer interaction

### [AI Inner Experience: Mind All Out?](https://arxiv.org/abs/2612.11272)
*Marco Bernini* · `cs.CY` · arXiv:2612.11272v1 · relevance 0.09

- **In one sentence**: A conceptual essay that uses cognitive science and narrative theory to argue that AI systems sit between opacity and transparency as "translucent" interfaces, with users "lending" them an interiority that puts pressure on extended-mind and enactive accounts of cognition.
- **In plain words**: The paper asks whether an AI system has any inner experience, given that everything it does is visible as output. The author proposes that AI is better described as "translucent": some of its inner workings leak outward, either by design or because they are forced out, and the sense of a mind depends on how the interface is presented and how people read it. The main example is private speech, such as an AI narrating its own reasoning, which makes it look as if an inner life is showing through; the author concludes that this apparent inner life is supplied by the user rather than found in the machine.
- **Why it matters**: It addresses a live question in human-computer interaction: how people come to attribute minds to AI interfaces, and what that implies for theories of distributed cognition. The text is a conceptual argument without empirical results, so its value depends on whether readers find the framing persuasive.
- **Background needed**: - Opacity vs. transparency: how much of a system's inner workings an observer can see.
- 4E cognition: the view that mind is embodied, embedded, enactive and extended beyond the head.
- Extended mind: the idea that tools and environments can become part of cognitive processes.
- Structural coupling and enactivism: the view that an organism and its environment shape each other through ongoing interaction.
- Private speech: talking to oneself aloud, often used to guide thinking; here applied to AI output that appears to narrate inner states.
- Narrative theory: how stories convey minds to readers, used here as a model for reading AI behaviour. · level: research-level

<details><summary>Original abstract</summary>

Artificial intelligence presents a paradox for anyone interested in inner experience: its processes are all out. This article probes the conceptual benefits of questioning, nonetheless, AI accessibility in terms of "gradients of exteriority". It combines cognitive science and narrative theory -- disciplines long concerned with other minds -- to place AI beside human and fictional minds between opacity and transparency, through what I call AI "translucency": the partial, designed or forced leakage of inner into outer. Both a system affordance and an effect a beholder must achieve, translucency makes accessibility a matter of mediacy and convention -- what I call "interface poetics". Behaviourally, I focus on one "interface process", private speech, whereby inner experience seems to leak outward. In critical allegiance to distributed views of the mind, I ask how AI looks like the radical dream of 4E cognition, yet proves that all out is not a mind: its interior is lent by users in an outer-to-outer coupling (i.e., "lent interiority") that puts pressure on cognitive extension and structural coupling. I close on the enactive "precariousness" of human-AI coupling, and what it might teach us about the reality of inner experience.

</details>

### [Rethinking Frictionless Design: A NeuroIS Investigation of Intentional Friction in Generative AI-Assisted Task Performance](https://arxiv.org/abs/2612.11295)
*K. Sollazzo (HEC Montr\'eal), A. J. Karran (HEC Montr\'eal), T. Rolon-Merette (HEC Montr\'eal) et al.* · `cs.HC` · arXiv:2612.11295v1 · relevance 0.08

- **In one sentence**: A NeuroIS study (n = 32) testing whether deliberately introduced friction in a generative AI chatbot, in three different forms, keeps people cognitively engaged during an enterprise task, measured with perceptual, behavioural, pupillometric and EEG data.
- **In plain words**: Many AI chatbots are designed to be as smooth and effortless as possible, which may encourage people to accept whatever the AI says without checking it. This study tested whether adding a deliberate small obstacle at a key moment, in three different styles, keeps people mentally engaged. Participants did an office-style task either by hand or with one of three chatbots, and researchers recorded their self-reports, task behaviour, pupil size and brain activity.
- **Why it matters**: The question bears on how AI tools that increasingly shape organisational decisions can keep human overseers actively involved rather than passively accepting output. The text suggests the form of friction matters, not just the amount, but the sample is small (n = 32) and the neural interpretations are presented as consistent with the theory rather than proven, so the findings should be treated as preliminary.
- **Background needed**: - Human-computer interaction (HCI): the study of how people use and respond to software and interfaces.
- NeuroIS: research that uses brain and body measurements (such as EEG and pupil size) to understand how people use information systems.
- Friction (design): deliberate resistance, such as an extra step or pause, added to an interface; "frictionless" means designed to be effortless.
- Dual-process theory: the idea that people think in a fast, automatic mode and a slower, effortful mode.
- Desirable difficulties: the finding that some learning obstacles improve long-term engagement and understanding.
- Predictive processing: the view that the brain constantly predicts what it will sense and reacts to mismatches.
- EEG and theta activity: electrical brain recordings; frontal theta (slow brainwave rhythm) is often linked to effortful monitoring, though this link is interpretive.
- Pupillometry: measuring pupil size as a rough indicator of mental effort.
- Workload and trust: self-rated mental effort and confidence in the AI's output. · level: research-level

<details><summary>Original abstract</summary>

Generative AI assistants increasingly mediate consequential organisational decisions. Interfaces designed to minimise friction may structurally encourage passive acceptance of AI output over deliberate oversight. Drawing on dual-process theory, desirable difficulties research, and predictive processing, this study examined whether intentional friction, that is, deliberately introduced resistance at a decision-relevant point, sustains cognitive engagement with AI-assisted work without imposing unwarranted cost. Participants (n = 32) completed a utilitarian enterprise task under a manual control condition and one of three AI modalities: a frictionless chatbot, a synthesis-based chatbot, and a distribution-based chatbot. Perceptual, behavioural, pupillometric, and electroencephalographic data were recorded. AI assistance raised confidence and trust but lengthened completion time. Contrary to a friction-quantity account, the two friction-augmented interfaces did not differ from the frictionless chatbot on perceptual or behavioural measures, yet they diverged at the neurophysiological level, producing contrasting spectral and connectivity signatures. The synthesis-based condition combined the most favourable descriptive profile with elevated frontal theta, consistent with friction organised around a bounded, resolvable discrepancy; the distribution-based condition showed global desynchronization and the highest reported workload, consistent with unresolved, distributed demand. The character of friction may determine whether AI interaction design supports or undermines the engaged oversight that accountable human-AI collaboration requires.

</details>

## Information theory

### [Bombe Codes: Generalized Polar Codes Over $\mathbb{Z}/r\mathbb{Z}$](https://arxiv.org/abs/2612.11412)
*Angela Wroblewski, Leopold Bertholet, Connor Davis et al.* · `cs.IT` · arXiv:2612.11412v1 · relevance 0.07

- **In one sentence**: The paper generalizes binary polar codes to the cyclic group Z/rZ ("Bombe codes"), adapting encoding and successive cancellation decoding to target order-r modulation, and reports AWGN error-rate results said to be competitive with 5G BICM polar codes.
- **In plain words**: Polar codes are a way of adding structured redundancy to digital messages so they can be recovered after noisy transmission. This paper builds a version that works with symbols from a larger alphabet (the integers modulo r) rather than just 0 and 1, so it can pair more naturally with higher-order signal constellations. The authors report simulated results over a standard noisy-channel model, where their codes perform comparably to current 5G polar-code schemes.
- **Why it matters**: Matching the error-correcting code directly to a larger modulation alphabet could offer an alternative to the usual approach of coding bits separately and then mapping them onto symbols. The text gives only simulation comparisons against one benchmark, so how broadly the advantage holds is unclear from this description alone.
- **Background needed**: - Channel coding: adding redundancy so errors caused by noise can be corrected.
- Polar codes: a code family that provably reaches the channel's capacity (the maximum reliable rate) as code length grows; decoded successively, one bit at a time.
- Successive cancellation: a decoding procedure that estimates symbols in order, using earlier estimates.
- Modulation order r: how many distinct signal points are used; higher orders carry more bits per symbol.
- BICM (bit-interleaved coded modulation) and multilevel coding: standard ways of combining binary codes with higher-order modulation.
- Cyclic group Z/rZ: the integers modulo r with addition, a finite alphabet of r symbols.
- AWGN: additive white Gaussian noise, the standard simple noisy-channel model used for benchmarking. · level: research-level

<details><summary>Original abstract</summary>

Binary polar codes are known for their ability to achieve the capacity of binary-input memoryless channels. They can be extended to higher-order modulations via bit-interleaved coded modulation (BICM) or multilevel coding. Non-binary polar codes generalize traditional polar codes to larger alphabets, providing a new technique for integrating with larger modulation schemes. In this work, we follow the non-binary approach by presenting a framework for implementing polar codes over the cyclic group $\mathbb{Z}/r\mathbb{Z}$, which we term Bombe codes. The encoding and successive cancellation algorithms for traditional binary polar codes are generalized to Bombe codes, yielding a new approach to polar coding for modulation schemes of order $r$. Numerical results over the additive white Gaussian noise channel demonstrate that Bombe codes achieve error rate performance competitive with state-of-the-art 5G BICM polar codes.

</details>

### [Selected-Sequence Simulation](https://arxiv.org/abs/2612.11132)
*Onur G\"unl\"u, Matthieu Bloch* · `cs.IT` · arXiv:2612.11132v1 · relevance 0.06

- **In one sentence**: This paper studies selected-sample simulation: a transmitter picks an index into a list of shared i.i.d. samples drawn from a known distribution p so that the receiver's output approximates a distribution q known only to the transmitter, and it gives a first-order rate (log of list size ≈ nD(q||p)), a second-order term, a strong converse, and a first-order result for a noisy channel extension.
- **In plain words**: Two parties share a list of random samples generated from a publicly known pattern. One party wants the other to end up with samples that look like a different, privately known pattern, and it can send only the position of one chosen item in the list. The paper works out how large the shared list must be, roughly in proportion to how far the two patterns differ, for this to work well.
- **Why it matters**: It gives a precise answer to how many bits of communication are needed to convey a distribution through shared randomness, which is relevant to compressing model updates in federated learning. The text does not show how the results would be applied in practice, so the connection to that setting should be read as motivation rather than demonstrated outcome.
- **Background needed**: - Total variation: a standard measure of how different two probability distributions are.
- KL divergence D(q||p): a measure of how much q differs from p; it is the main quantity in the rate.
- Absolutely continuous: q puts no probability on outcomes that p rules out.
- i.i.d. samples: independent draws from the same distribution.
- First-order vs second-order term: the leading growth rate of the required list size versus the next correction term.
- Strong converse: a result showing that rates below the limit fail with probability going to one.
- Noisy channel: a communication link that can corrupt the transmitted index. · level: research-level

<details><summary>Original abstract</summary>

We study the selected-sample simulation problem, in which two terminals observe a fixed number of independent and identically distributed (i.i.d.) common samples with known distribution $p$, while one terminal transmits the index of a sample to the other to simulate a new distribution $q$, only known to the transmitting terminal. This setting is motivated by stochastic compression with side information, including federated learning scenarios, in which a client 1) selects the index of a sample in a list of shared samples generated according to a server-side proposal distribution $p$; and 2) communicates only the selected index to the server. When distributions $p$ and $q$ have finite supports, $q$ is absolutely continuous w.r.t. $p$, and the common samples are i.i.d. sequences of length $n$, the logarithm of the required number of samples to approximate $q$ in total variation is on the order of $nD(q\|p)$, where $D(\cdot\|\cdot)$ is the Kullback-Leibler divergence. We also characterize the exact second-order term and establish a strong converse. We finally consider a noisy channel extension of the problem and establish a first-order result.

</details>

## High-energy theory and gravity

### [Exploring Exotic UV Completions via $\mathrm{T} \bar{\mathrm{T}}$ Perturbations](https://arxiv.org/abs/2612.10700)
*Fabio Sailis, Olalla A. Castro-Alvaredo, Stefano Negro* · `hep-th` · arXiv:2612.10700v1 · relevance 0.19

- **In one sentence**: The paper studies how integrable quantum field theories deformed by the TT̄ operator behave at high temperature, showing a robust Hagedorn singularity in NCDD models and an "exotic" UV-complete alternative in which the ground-state energy scales as a root of temperature, supported by numerics for a two-hyperbolic-block scattering matrix.
- **In plain words**: The paper looks at a family of idealized quantum field theories, in which particles scatter in very constrained ways, that have been modified by a specific mathematical 'nudge' called TT̄. It focuses on how the energy of the lowest-energy state changes as the system gets very hot, which can show a sharp limit called a Hagedorn singularity. The authors report analytical and numerical evidence that this limit persists under parameter changes, and that starting from such a theory and applying the nudge can remove the limit while keeping an unusual temperature dependence.
- **Why it matters**: Theories that remain well-behaved at arbitrarily high energies are a central question in theoretical physics, and TT̄-type deformations are studied as a link to string theory and gravity. The text reports a concrete route to new high-energy behaviours, but its broader significance for gravity or string theory is not stated in the text and is uncertain.
- **Background needed**: - Quantum field theory: a framework describing particles and their interactions; here restricted to 'integrable' theories, where scattering is exactly solvable.
- Scattering matrix (S-matrix): the rule giving how incoming particles turn into outgoing ones; 'hyperbolic blocks' are specific building-block forms of it.
- TT̄ deformation: a modification of a 2D theory built from the energy-momentum tensor; it changes high-energy behaviour in a controlled way.
- UV completion: a theory that stays consistent at arbitrarily short distances or high energies.
- Ground-state energy vs temperature: the lowest energy of the system at a given temperature; its scaling at high temperature is the key observable.
- Hagedorn singularity: a limiting temperature where the energy behaviour develops a square-root branch point, typical of string-like spectra.
- Conformal scaling: the standard linear-in-temperature behaviour of a scale-invariant theory, used as a reference. · level: research-level

<details><summary>Original abstract</summary>

The special properties of UV-complete, integrable quantum field theories perturbed by irrelevant operators such as $\mathrm{T} \bar{\mathrm{T}}$ have been known for some time. A salient feature of these theories is the non-standard large-temperature behaviour of the ground-state energy, which develops a square-root branching point. This is known as a Hagedorn singularity. In this paper we provide new analytical and numerical evidence, that a large family of integrable quantum field theories known as $N$CDD models, have a Hagedorn singularity which is robust under parameter changes. Second, we show something remarkable, namely that starting with an integrable quantum field theory which presents a Hagedorn singularity and perturbing it by $\mathrm{T} \bar{\mathrm{T}}$ can restore UV-completion, while retaining a non-standard large temperature behaviour of the ground-state energy. This ``exotic'' scaling is characterized by a ground-state energy that no longer has a branching point at a finite temperature $T_c$ and scales at large temperatures as a third root of temperature, rather than linearly. We support our findings with numerical results for a single-particle theory whose scattering matrix consists of two hyperbolic blocks. Our work suggests that by constructing scattering matrices with increasing numbers of hyperbolic blocks, it is possible to construct a family of UV-complete integrable quantum field theories with a range of new ground-state energy scalings. These are scalings that are ``slower'' than both the Hagedorn and the standard conformal scaling at high energies, meaning that they involve a leading power $\frac{1}{2\ell+1}$ of temperature with $\ell\in \mathbb{Z}^+$.

</details>

### [On the Gravitational Stefan-Boltzmann law for Linearised Gravitational Waves](https://arxiv.org/abs/2612.10551)
*S. C. Ulhoa, A. F. Santos, R. G. G. de Amorim et al.* · `gr-qc` · arXiv:2612.10551v1 · relevance 0.18

- **In one sentence**: Using the teleparallel equivalent of general relativity and thermo field dynamics, the paper derives a gravitational Stefan-Boltzmann law for linearised gravitational waves, with energy density scaling as T^4 and transverse coordinate stresses depending on the two wave polarisations.
- **In plain words**: This paper asks whether gravitational waves, the faint ripples in spacetime that detectors such as LIGO measure, can be given a temperature and energy content in the same way that light or heat radiation can. The author works within a reformulation of Einstein's gravity theory and a method for treating thermal states, and finds that the thermal energy density grows with the fourth power of temperature, as in the classic Stefan-Boltzmann law for blackbody radiation. The text also reports that the spatial stress components depend on the two polarisations of the wave and still vary in time.
- **Why it matters**: The text presents a theoretical framework linking gravitational-wave thermodynamics to the weak metric that interferometers measure, with temperature treated as an independent variable. Its significance is uncertain from the abstract alone; it is a theoretical proposal whose physical consequences and checks are not described in the text provided.
- **Background needed**: - Gravitational waves: small oscillations of spacetime geometry, produced by accelerating massive objects, detected by interferometers like LIGO.
- Linearised gravity: an approximation where the spacetime distortion is small enough that equations become simpler, close to flat space.
- Teleparallel equivalent of general relativity: an alternative formulation of Einstein's theory that uses a different geometric quantity (torsion) instead of curvature to describe gravity.
- Thermo field dynamics: a mathematical method for treating thermal (heat) states in quantum theory as pure states in a doubled system.
- Stefan-Boltzmann law: the classic result that the energy radiated by a hot body scales with the fourth power of its temperature.
- Energy-momentum tensor: the mathematical object describing energy density, pressure, and stress in a region of space. · level: research-level

<details><summary>Original abstract</summary>

The letter deals with the gravitational Stefan-Boltzmann law and the spatial energy-momentum components of a linearised gravitational wave, obtained using the teleparallel equivalent of general relativity and thermo field dynamics. In a leading local-equilibrium approximation, the thermal energy density is proportional to the fourth power of the temperature, whereas the transverse coordinate stresses depend explicitly on the two wave polarisations. Both the energy density and the spatial components are calculated from the same point-separated operator. The finite weak-field thermal contribution is retained, rather than removed by an additional reference subtraction. The coordinate components of the resulting tensor retain the time dependence of the wave. This formulation connects gravitational thermodynamics to the weak radiative metric probed by interferometers, with temperature remaining an independent state variable rather than being inferred from the measured strain.

</details>

## Statistical physics

### [Universality in LLM representations](https://arxiv.org/abs/2612.11262)
*Santiago Acevedo, Giulio Biroli, Alessandro Laio et al.* · `cs.LG` · arXiv:2612.11262v1 · relevance 0.16

- **In one sentence**: Using Renormalization Group methods from statistical physics, the paper decomposes LLM hidden activations along the token axis and reports scale-invariance signatures in intermediate layers, with translation-shared information living in large-scale patterns spanning many tokens.
- **In plain words**: Large language models build internal numerical "representations" of text, and recent work found that representations of translated sentences end up looking alike locally. This paper asks what drives that match, by applying a tool from physics that studies patterns at different zoom levels. The authors report that, in middle layers, the activity looks like physical systems near a critical point, and that the shared meaning between translations sits in broad patterns spread over many words rather than in single tokens.
- **Why it matters**: It offers a physics-style framing for how meaning might be encoded in machine representations, and the authors suggest it could extend to brains, though the text only raises this as a possibility. The text is a short abstract, so the strength of the evidence and the specific models and methods used cannot be judged from it.
- **Background needed**: - Representation (in LLMs): the list of numbers a model produces internally for each token or sentence.
- Translations as "semantically equivalent" inputs: two texts with the same meaning in different languages.
- Locally aligned: nearby points in one representation stay nearby in the other, so their neighborhoods match.
- Renormalization Group (RG): a physics method that repeatedly coarse-grains a system, looking at how patterns change as you zoom out.
- Scale invariance and universality: near a critical point, a system's patterns look similar across zoom levels, and details of the system stop mattering for large-scale behavior.
- Token axis: the sequence direction along the text, one position per word or word piece. · level: research-level

<details><summary>Original abstract</summary>

It was recently observed that the inner representations of LLMs processing inputs in semantic correspondence, such as translations, develop a similar neighborhood structure, namely, they become ``locally aligned''. However, we still lack an understanding of what information drives the observed convergence between such semantically equivalent representations. Under the Renormalization Group framework from Statistical Mechanics, we decompose the neural activity of LLMs into different length scales along the token axis, finding that the representation similarity between translations is consistent with the mathematical structure of large-scale universality in physics: LLM neural activity from intermediate layers shows strong signatures of scale invariance, and the information shared between translated sentences is encoded in large-scale patterns of neural activity that extend across many tokens. By describing inner LLM representations as critical systems from Statistical Mechanics, our findings open new perspectives on the encoding of meaning in machines, and possibly minds and brains.

</details>

### [Reorganization of eigen microstate spectral weights near phase transitions](https://arxiv.org/abs/2612.09486)
*Jiashun Ji, Wei Liu, Fangfang Wang et al.* · `cond-mat.stat-mech` · arXiv:2612.09486v1 · relevance 0.14

- **In one sentence**: Using Wasserstein distance between eigen-microstate spectra at neighboring temperatures, this paper tracks how subleading modes reorganize (not just the leading mode condensing) across the Ising and eight-state Potts transitions, and links the response to fluctuations and specific heat.
- **In plain words**: The paper studies how a magnet-like model changes as it is heated or cooled through a phase transition, where it switches between ordered and disordered states. Instead of looking only at the dominant pattern that takes over near the transition, the authors examine how the smaller secondary patterns shift between nearby temperatures, measuring the change with a distance between spectra. They find that shuffling the spatial arrangement while keeping the overall magnetization fixed barely changes the dominant pattern but does reshape the secondary ones, which suggests spatial-correlation information lives in that secondary part.
- **Why it matters**: It offers a finer way to read phase transitions than the leading mode alone, and the authors report that the timing of maximum change and the onset of gains and losses can be compared with system size. Its wider relevance beyond these lattice models is not established by the text, so that connection remains uncertain.
- **Background needed**: - Phase transition: a sudden change in a system's collective state, such as a magnet losing its magnetization as it heats past a critical temperature.
- Ising model: a simple grid of up/down spins with nearest-neighbor interactions; the Potts model generalizes it to more than two states (here eight).
- Eigen-microstate: an eigenvector-based decomposition of a system's configurations into modes; each mode carries a "spectral weight" showing its share.
- Spectral weight: the fraction of the total carried by each mode; the leading mode is the largest.
- Wasserstein distance: a way to measure how much one distribution must be moved to become another, here applied to spectra at adjacent temperatures.
- Specific heat: how much energy a system absorbs per unit temperature change; it peaks near transitions.
- Magnetization-preserving randomization: shuffling spin positions while keeping the total magnetization unchanged.
- First-order vs. continuous transitions: first-order transitions involve a jump in the order parameter; the paper contrasts these in the Potts model. · level: research-level

<details><summary>Original abstract</summary>

Eigen-microstate studies of phase transitions have focused on spectral-weight condensation into the leading mode; how the subleading modes reorganize, and what that reorganization reveals about fluctuations, remains less explored. We study this question in the square-lattice and random-regular-network Ising models and in the two-dimensional eight-state Potts model, measuring spectral change between adjacent temperatures by the Wasserstein distance and resolving it into rank-resolved gains and losses. A magnetization-preserving spatial randomization leaves the leading weight nearly unchanged but reorganizes the subleading weights, showing that spatial-correlation information resides in the subleading sector. At the response maximum, positive increments concentrate among the largest subleading weights on the square lattice, follow the initial weight proportions on random regular networks, and shift from the front ranks toward the spectral tail across the first-order Potts transition. Gains and losses within the subleading spectrum begin to coexist persistently at an onset temperature $T_\times$; its separation from the maximum-response temperature $T_W$ shrinks with system size in square-lattice Ising, whereas the two markers fall within the same narrow transition region in eight-state Potts. In zero-field square-lattice Ising, the Wasserstein response is tied to the specific heat through the covariance between squared magnetization and energy.

</details>

## Condensed matter

### [Machine learning zero clustering across the fractional quantum Hall transition](https://arxiv.org/abs/2612.10595)
*Dan Ye, Jie Li, Shanni Xie et al.* · `cond-mat.str-el` · arXiv:2612.10595v1 · relevance 0.11

- **In one sentence**: The paper uses a neural-network classifier on the spatial pattern of zeros of a fractional quantum Hall wavefunction to track a topological transition in the nu=1/3 state, and compares the result with an energy-based criterion from exact diagonalization.
- **In plain words**: The study looks at a quantum state of electrons in a strong magnetic field, where the places where the wavefunction vanishes (its "zeros") carry information about the state's hidden topological order. By slowly mixing two interaction models, the authors ask at what point the zeros start to cluster in a different way, and they use a small machine-learning classifier to detect that change. They report that the classifier's signal and a simpler energy-based marker both point to a transition in roughly the same range of mixing values.
- **Why it matters**: It offers a way to detect a topological change from the structure of a wavefunction rather than from energies alone, which may be useful for studying such phases. The text is limited to one model and a few geometries, and the reported thresholds differ between the disk and torus setups, so how far the method generalizes is not yet clear.
- **Background needed**: - Fractional quantum Hall state: a two-dimensional electron state in strong magnetic field with fractional charge excitations and topological order.
- Wavefunction zeros: points in the plane where the many-electron wavefunction equals zero; their arrangement encodes the phase.
- Interaction mixing parameter eta: interpolates between two model interactions V1 and V3; the paper studies the transition near nu = 1/3.
- Exact diagonalization: computing the exact quantum energies of a small system on a computer.
- Disk vs. torus: two geometries for placing the electrons; the torus has periodic boundaries.
- Multilayer perceptron: a basic feed-forward neural network used here as a classifier.
- Energy gap: the energy needed to excite the system; a minimum in it is often taken as a sign of a transition. · level: research-level

<details><summary>Original abstract</summary>

The zeros of a fractional quantum Hall (FQH) ground state encode its topological order. We study their statistics across the $\nu=1/3$ transition in $H(\eta)=(1-\eta)V_1+\eta V_3$. Pinning all but one electron leaves two unpinned zeros per pinned electron; their displacement ratio $ \zeta=(z_1-z_{\rm e} )/( z_2- z_{\rm e} )$ is a local, symmetry-invariant descriptor. Bootstrap densities of $\zeta$ over pinning configurations are classified by a multilayer perceptron, whose output measures zero clustering. On the disk the output changes smoothly near $\eta\approx0.32$; for the $N=6$ torus it turns sharply and crosses $P({\rm ordered})=1/2$ at $\eta=0.409$. An exact-diagonalization criterion using the energies alone, the sign change of $dE_0/d\eta=\langle V_3\rangle-\langle V_1\rangle$ within the degenerate Laughlin multiplet, gives $\eta_c=0.400$, in the same window as the gap minimum reported previously. The same protocol applied to rotating dipolar fermions under tilt also follows the many-body gap minimum, extending the test beyond the $V_1$--$V_3$ model (Appendix B).

</details>

### [Direct spatiotemporal observation of spinons on a Rydberg quantum simulator](https://arxiv.org/abs/2612.10596)
*Tsz-Chun Tsui, Feng Chen, Xiaoyu Jiang et al.* · `cond-mat.quant-gas` · arXiv:2612.10596v1 · relevance 0.11

- **In one sentence**: Using a two-dimensional Kagome array of Rydberg atoms as a quantum simulator of a (2+1)D U(1) lattice gauge theory, the authors create spinons with controlled gauge charges and watch their gauge strings evolve and interact shot by shot in real space and time.
- **In plain words**: This paper studies "spinons," particle-like excitations that carry spin and can appear in exotic magnets, and the invisible "strings" that tie them together. The authors used a grid of individually controlled laser-trapped atoms to build a model of this physics and recorded single runs of the experiment, rather than averages over many runs. They report that a single spinon spreads within a cone shaped by its string, and that when spinons meet, their strings bend, branch and reconnect, or the pair annihilates.
- **Why it matters**: Most spectroscopy averages over many events, hiding the individual interactions that matter for fractionalized matter; watching single events directly is a new view of this physics. The text links the work to quantum spin liquids and high-temperature superconductivity, but it does not show a direct application, so the connection remains a hope rather than a demonstrated result.
- **Background needed**: - Fractionalization: an excitation behaves as if a particle were split into pieces (here, spinons carry spin but not a full electron's charge).
- Gauge theory: a physics framework in which forces are mediated by fields with conserved "charges"; lattice gauge theory discretizes space onto a grid.
- Gauge string: a line of field that connects charged particles, like a tether; here it constrains how spinons can move.
- Rydberg atom array: neutral atoms held in laser traps in a pattern, excited to highly energetic states so they interact strongly; used as a programmable quantum simulator.
- Kagome lattice: a corner-sharing triangle pattern of sites in two dimensions.
- Spin liquid: a magnetic state with no ordered pattern even at low temperature, hosting fractionalized excitations.
- Single-shot measurement: recording the outcome of one run rather than averaging many. · level: research-level

<details><summary>Original abstract</summary>

Fractionalization underpins quantum spin liquids and their emergent gauge fields, deconfined quantum criticality and high-temperature superconductivity [Ann. Phys. 321, 2 (2006); Rep. Prog. Phys. 80, 016502 (2017); Science 303, 1490 (2004); Science 235, 1196 (1987); Rev. Mod. Phys. 78, 17 (2006)]. Ensemble-averaged spectroscopies average over many events, whereas a shot-by-shot view exposes the single-event dynamics essential to the interactions among multiple spinons, the fractionalized carriers of spin, and their strings. Here, we create spinons with controlled gauge charges and observe their spinon--string dynamics in real space and time, on a Kagome Rydberg atom array realizing an effective (2+1)D U(1) lattice gauge theory. A single spinon propagates within a cone imposed by the directional geometry of its gauge string. When multiple spinons interact, their strings bend, branch and reconnect, revealing dynamics that are intrinsically two-dimensional. As in a cloud chamber, we resolve each single-shot outcome into a distinct event class. Oppositely charged spinons annihilate, or one collides with its partner's string and forms a three-pronged junction. A gauge constraint forbids the strings of same-charge spinons from crossing, driving correlated motion. For oppositely charged spinons, the relative weights of the encounter outcomes show no measurable dependence on cone overlap within the explored range, consistent with control by local gauge-string couplings. These observations open a microscopic window onto strongly correlated systems governed by emergent gauge fields.

</details>

## Particle physics

### [Non-perturbative QCD inputs for axion phenomenology: status and perspectives](https://arxiv.org/abs/2612.10674)
*Claudio Bonanno* · `hep-lat` · arXiv:2612.10674v1 · relevance 0.16

- **In one sentence**: A conference-style review of lattice QCD determinations of non-perturbative inputs (such as topological susceptibility and related quantities) for axion phenomenology, compared against chiral effective theory and semiclassical predictions, with an outlook on future directions.
- **In plain words**: This is a review talk about the theory of the axion, a hypothetical particle proposed to explain a puzzle in the strong nuclear force. The author surveys computer simulations of quark and gluon physics that estimate key quantities needed to predict axion properties, and compares them with other theoretical approaches. The abstract does not give specific numerical results, so the summary here is only of the review's scope.
- **Why it matters**: Axion properties, such as its mass, depend on hard-to-compute strong-force quantities, so reliable inputs matter for interpreting dark matter and laboratory searches. The text does not say how far these results would change current experimental expectations.
- **Background needed**: - Axion: a hypothetical light particle proposed to solve the "strong CP problem" (why the strong force seems to obey a symmetry it could in principle violate).
- Quantum chromodynamics (QCD): the theory of the strong force binding quarks and gluons into protons and neutrons.
- Lattice QCD: computer simulations that discretize space and time to compute strong-force quantities from first principles.
- Non-perturbative: effects too strong for ordinary step-by-step approximation methods; they need simulations or other special tools.
- Topological susceptibility: a measure of how fluctuations of gluon field configurations behave; a key input for axion mass.
- Chiral effective theory and semiclassical methods: approximate theoretical frameworks used as cross-checks. · level: research-level

<details><summary>Original abstract</summary>

I will review the status of non-perturbative QCD inputs for axion phenomenology. I will summarize existing lattice QCD results, and I will outline how they compare with available predictions coming from chiral effective theories and semiclassics. I will conclude delineating the main future directions that are currently being explored to further develop this field.

</details>

### [Fate of the Electroweak Vacuum in Standard Model Warm Inflation](https://arxiv.org/abs/2612.07872)
*Kyohei Mukaida, Tenta Tsuji, Hidenaga Watanabe* · `hep-ph` · arXiv:2612.07872v1 · relevance 0.12

- **In one sentence**: The paper argues that dissipation sustaining Standard Model warm inflation, via QCD sphalerons, can generate charge asymmetries that Bose-Einstein condense the Higgs and trigger decay of the electroweak vacuum, excluding part of the CMB-allowed parameter space.
- **In plain words**: The paper looks at whether a hot early-universe scenario, in which the universe expanded while filled with a hot bath of particles, could destabilize the current state of the Higgs field, the field that gives particles their masses. The authors suggest that the same energy loss that keeps this scenario running can build up imbalances of particle charge, which can pile the Higgs into a condensate that may run away or get stuck. Tracking this process, they report that part of the range of settings previously allowed by cosmic microwave background observations is ruled out.
- **Why it matters**: Whether the electroweak vacuum is stable is a long-standing question in particle physics, and this work links it to early-universe inflation and to measurable predictions such as the scalar spectral index n_s. The text does not establish how robust the exclusion is, and the authors only say inflaton dissipation may be altered, so the broader implications remain unclear.
- **Background needed**: - Electroweak vacuum: the lowest-energy state of the Higgs field; if it is only metastable, it could in principle decay.
- Warm inflation: a model of the early universe's rapid expansion in which the inflaton field continuously loses energy to a hot particle bath, rather than cooling down afterward.
- Dissipation: the transfer of energy from the inflaton into the surrounding hot particles.
- Sphalerons: rare transitions in the Standard Model that change the balance of particle charges (quarks and leptons).
- Chemical potential: a measure of how many extra particles of a given charge there are; a large one can push bosons into a Bose-Einstein condensate, where many particles share one quantum state.
- Thermal tunneling: the Higgs crossing an energy barrier by being kicked over it by heat.
- Scalar spectral index n_s: a measured number describing how the density fluctuations of the early universe vary with scale; CMB (cosmic microwave background) data constrain it. · level: research-level

<details><summary>Original abstract</summary>

We show that the very dissipation that sustains Standard Model warm inflation can trigger the decay of the electroweak vacuum. One might instead expect the thermal bath to protect the vacuum by giving the Higgs a positive thermal mass. However, dissipation through QCD sphalerons can generate charge asymmetries large enough to induce Bose-Einstein condensation of the Higgs. As the Higgs condenses, it takes up part of the charge, reducing the chemical potential that drives condensation. By evaluating the free energy at fixed charge densities, we show that the Higgs can either run away or become trapped in a local minimum. Tracking the evolution of the Higgs condensate and accounting for thermal tunneling, we exclude part of the parameter space previously allowed by CMB observations. The Higgs condensate in turn modifies inflaton dissipation, potentially altering inflationary predictions such as the scalar spectral index $n_s$.

</details>

## Nuclear physics

### [The polarization of thermal dileptons emitted in high-energy heavy-ion collisions](https://arxiv.org/abs/2612.11368)
*Charles Gale, Han Gao, Xiang-Yu Wu et al.* · `nucl-th` · arXiv:2612.11368v1 · relevance 0.13

- **In one sentence**: Computes the polarization (angular pattern) of thermal lepton pairs from virtual photons emitted in heavy-ion collisions, including next-to-leading-order strong-interaction corrections to the emission rates and considering only partonic sources.
- **In plain words**: When heavy atomic nuclei smash together at very high energies, they briefly create a hot soup of quarks and gluons, and this soup gives off virtual photons that turn into pairs of leptons (such as electron and positron). This paper estimates how those pairs are angled, meaning their polarization, and how that pattern depends on the conditions in the hot matter when they were emitted. The authors find that including a more detailed correction to the strong-force calculation matters for the predicted emission rates.
- **Why it matters**: Lepton pairs leave the collision without being strongly disturbed, so their yield and angular pattern could offer a window into the earliest, hottest stage of the collision. The text discusses how far the yield and polarization can reveal those early conditions, but it does not report measured data, so the practical payoff remains a prediction to be tested.
- **Background needed**: - Heavy-ion collisions: head-on smashes of large nuclei at high energy that create a short-lived, very hot state of matter (quark-gluon plasma).
- Virtual photon: a short-lived particle carrying electromagnetic force; it can decay into a lepton-antilepton pair.
- Dilepton: such a pair; its invariant mass and transverse momentum describe its energy and sideways motion.
- Polarization (here): the preferred angular orientation of the emitted pair, which carries information about the emitting matter.
- Next-to-leading order (NLO): a more refined term in the perturbative calculation of the strong force; corrections of this size can change predicted rates.
- Partonic sources: emission from the quarks and gluons themselves, rather than from hadrons. · level: research-level

<details><summary>Original abstract</summary>

Part of the electromagnetic radiation which appears during the relativistic collisions of nuclei manifests itself as virtual photons which eventually convert into lepton pairs. The importance of next-to-leading order (NLO) corrections in the strong interaction coupling to the computed electromagnetic thermal emission rates is emphasized. Considering only partonic sources, the polarization of those dileptons is computed in one of the popular reference frames used in such studies. The angular distribution of the thermal dileptons is affected by the local conditions at emission, and the parameter which contains this information is evaluated as a function of dilepton invariant mass and transverse momentum. The extent to which the dilepton yield and polarization distribution reveal conditions prevailing in the early stages of the collision process is discussed.

</details>

### [Complex momentum representation for nuclear reactions with complex optical potentials](https://arxiv.org/abs/2612.08875)
*Jian-You Guo, Quan Liu, Xue-Jian Wang* · `nucl-th` · arXiv:2612.08875v1 · relevance 0.12

- **In one sentence**: A kernel-free complex momentum representation method, using Gauss-Legendre quadrature on a complex momentum contour with regular Coulomb basis functions and complex optical potentials, is applied to alpha-nucleus scattering and resonance pole extraction.
- **In plain words**: This paper describes a new computational method for predicting how an alpha particle (a helium nucleus) bounces off an atomic nucleus, including the short-lived states that such collisions can form. The authors avoid a mathematically troublesome term that normally appears in these calculations, and they test the method on two example systems. They report that one calculation yields both the scattering predictions and the positions of the short-lived states, and that the results match earlier numerical methods and measured angular patterns.
- **Why it matters**: Calculating scattering and resonances together from one diagonalization could make such nuclear reaction calculations simpler and more direct. The text does not establish how broadly it will apply beyond the two test cases, and the claim that it extends to coupled channels and breakup is stated only as a possibility.
- **Background needed**: - Nuclear reaction: a collision in which a projectile hits a nucleus and the outcome is measured as scattering angles and rates.
- Optical potential: a complex-valued effective potential standing in for the nuclear interaction; the imaginary part accounts for absorption into other reaction channels.
- Coulomb interaction: the electric repulsion between charged particles, which has a long range and needs special handling.
- Partial waves: decomposition of a collision by angular momentum; each partial wave is treated separately.
- Complex momentum representation: a basis built from momenta on a path in the complex plane, which can capture resonances (short-lived states) as poles.
- S-matrix poles: mathematical singularities in the scattering description that correspond to resonances.
- Numerov method and Jost function: standard numerical techniques used here as reference checks.
- Optical theorem: a conservation relation linking forward scattering to total cross section. · level: research-level

<details><summary>Original abstract</summary>

We present a kernel-free method for nuclear reactions combining the complex momentum representation with complex optical potentials. The momentum contour is discretized by Gauss-Legendre quadrature, with basis functions built from regular Coulomb functions at contour momenta and contour-dependent Sommerfeld parameters. Since all basis states share the point-Coulomb eigenvalue, the kinetic-plus-point-Coulomb Hamiltonian is strictly diagonal and only the short-range residual potential enters the matrix elements, removing the divergent Coulomb kernel. Scattering amplitudes follow from Born decomposition, solved by LU or spectral decomposition, the latter directly yielding resonance poles. For 30 MeV $\alpha+{}^{28}\mathrm{Si}$, both routes agree to $10^{-11}$ in amplitude and match Numerov results to the published four-digit precision. For $\alpha+{}^{113}\mathrm{In}$ at 16.1-32 MeV, the method reproduces measured angular distributions and satisfies the Coulomb-subtracted optical theorem at round-off level. One diagonalization gives all 25 partial-wave $S$-matrix poles, each verified by an independent Jost-function search to $10^{-13}$. Resonance poles and elastic observables thus emerge from a single calculation, and the contour construction extends naturally to coupled channels and breakup.

</details>

## Quantum information and computing

### [Unraveling the structure of topological entanglement entropy through irreducible correlations](https://arxiv.org/abs/2612.10265)
*Le-Yi Lu, D. L. Zhou* · `quant-ph` · arXiv:2612.10265v1 · relevance 0.15

- **In one sentence**: The paper decomposes topological entanglement entropy in stabilizer codes according to the nonlocality of the underlying irreducible correlations, to explain how long-range correlations contribute and how localized long-range correlations produce spurious contributions.
- **In plain words**: The paper looks at a number that physicists use to detect topological order, a robust kind of pattern in many-particle quantum systems. That number can sometimes show false signals, so the authors study which underlying correlations between parts of the system produce it. They split the quantity by how far apart the correlations reach, and they check this numerically in a few example codes.
- **Why it matters**: Topological entanglement entropy is a standard tool for identifying topological order, which is relevant to fault-tolerant quantum computing, so knowing when it gives misleading results matters. The text does not say how widely the decomposition applies beyond the stabilizer codes studied, so its broader significance is unclear from this summary alone.
- **Background needed**: - Entanglement entropy: a measure of how strongly the parts of a quantum system are linked, in bits or similar units.
- Topological order: a phase of matter whose key features depend on global structure, not local details, and which is robust to small local disturbances.
- Topological entanglement entropy: a constant correction term extracted from entanglement measures that is used as a fingerprint of topological order.
- Stabilizer codes: a standard family of quantum error-correcting codes defined by commuting check operators; they serve as concrete models of topological order.
- Irreducible correlations: correlations between subsystems that cannot be removed or explained by simpler pieces, used here to separate local from long-range contributions.
- Spurious contribution: an apparent signal in the number that does not reflect genuine topological order. · level: research-level

<details><summary>Original abstract</summary>

Topological entanglement entropy is an important tool for probing topological order and its long-range correlations. However, the occurrence of spurious topological entanglement entropy calls for a closer examination of the correlations underlying this quantity. Here, we investigate topological entanglement entropy in stabilizer codes using irreducible correlations and decompose it according to the nonlocality of the underlying correlations. This decomposition reveals how long-range correlations contribute to topological entanglement entropy and how localized long-range correlations give rise to spurious contributions. We further analyze the correlation structure of topological entanglement entropy numerically in selected stabilizer codes.

</details>

### [A Quadratic Bogolyubov Theorem and Quantum Worst-Case to Average-Case Reductions](https://arxiv.org/abs/2612.09000)
*Davi Castro-Silva, Alexander Golovnev, Tom Gur et al.* · `math.CO` · arXiv:2612.09000v1 · relevance 0.15

- **In one sentence**: The paper proves a quadratic version of Bogolyubov's lemma over F_2 and uses it to give uniform quantum worst-case to average-case reductions for quadratic maps.
- **In plain words**: The paper is about turning an algorithm that only works on a fraction of inputs into one that works on every input, in the quantum setting. It strengthens a classical additive-combinatorics tool (Bogolyubov's lemma) to handle quadratic polynomials over bits. The authors then use this to get quantum reductions of this kind for any quadratic map.
- **Why it matters**: Worst-case to average-case reductions matter for cryptography and complexity theory, because they show that hardness on typical inputs implies hardness on all inputs. The text gives the time bound of the reduction, but it does not discuss implications beyond the stated result, so any wider connections are unclear from the text alone.
- **Background needed**: - F_2^n: bit strings of length n, with addition done bit by bit modulo 2.
- Density alpha: the fraction of all bit strings that lie in a set A.
- Quadratic polynomial over F_2: a rule built from products of pairs of bits and single bits, summed modulo 2.
- Quadratic variety: the set of solutions to a system of quadratic equations.
- Bogolyubov's lemma: a classical result saying a dense set contains a structured sum-set; this paper proves a quadratic analogue.
- Worst-case to average-case reduction: a method that converts an algorithm that is correct only on a fraction of inputs into one correct on all inputs.
- Quantum query: a query to a quantum oracle, which can be used in superposition; the text counts queries to A.
- Polylog(n) and tilde-O notation: running time up to logarithmic factors in n. · level: research-level

<details><summary>Original abstract</summary>

We prove a quadratic analogue of Bogolyubov's lemma, showing that if $A \subseteq \mathbb{F}_2^n$ has density $\alpha > 0$, then $A+A+A$ contains a quadratic variety $W$ of complexity $\mathrm{poly}(1/\alpha)$ such that for every $x \in W$, there exist $a_1,\ldots,a_7 \in A$ satisfying $x = \sum_{i=1}^7 a_i$ and $q(x) = \sum_{i=1}^7 q(a_i)$ simultaneously for every quadratic polynomial $q : \mathbb{F}_2^n \to \mathbb{F}_2$. Moreover, for fixed $\alpha > 0$, we show a subcubic-time quantum algorithm that constructs an implicit representation of $W$ and finds the correction points using $\mathrm{polylog}(n)$ queries to $A$. As an application, we obtain uniform quantum worst-case to average-case reductions for any quadratic map $Q : \mathbb{F}_2^n \to \mathbb{F}_2^n$. Namely, we show that any uniform $T$-time quantum average-case algorithm computing $Q$ with probability $\alpha$ can be transformed into a uniform $\widetilde{O}_{\alpha}(T+n^{5/2})$-time quantum algorithm that succeeds with high probability on every input.

</details>

## Optics and atomic physics

### [Quantum-limited multi-heterodyne measurements using Moir\'e-synchronized solitons](https://arxiv.org/abs/2612.08929)
*Zihao Wang, Changrui Liu, Han Pan et al.* · `physics.optics` · arXiv:2612.08929v1 · relevance 0.14

- **In one sentence**: The paper reports Moiré synchronization of solitons in two co-pumped integrated microresonators, used to reach shot-noise-limited dual-comb ranging and spectrally resolved interferometry with a chip-thickness precision of 6 pm at 4 ms.
- **In plain words**: The work is about using two tiny chip-based optical ring resonators that each emit a train of very regular light pulses, called solitons, to make very precise distance and spectrum measurements. The researchers got the two pulse trains to lock together in phase by coupling them with a single tone, and they tracked how this locking built up over time. Using this setup, they measured the thickness of a photonic chip with a reported precision of 6 picometers in 4 milliseconds.
- **Why it matters**: Measurements limited only by the basic graininess of light (shot noise) are the ultimate target for dual-comb instruments, and this text reports a chip-scale demonstration of that limit for soliton microcombs. The reach beyond this specific experiment, such as for portable or on-chip metrology, is not assessed in the text.
- **Background needed**: - Optical frequency comb: a light source whose output is a set of evenly spaced colors, acting like a ruler for light frequencies.
- Microresonator soliton microcomb: a comb generated inside a tiny ring of glass on a chip, where light circulates and forms stable self-sustaining pulses (solitons).
- Dual-comb measurement: two combs with slightly different spacing beat against each other, so their interference encodes distance or spectra, read out electronically.
- Heterodyne/interferogram: the beat pattern produced when two light waves overlap; its timing and shape carry the measured information.
- Shot noise: the random fluctuation that arises because light arrives as discrete photons; it sets a fundamental precision floor.
- Moiré synchronization: a locking pattern arising from two slightly mismatched periodic structures, analogous to the interference pattern seen when two fine grids overlap.
- Dual-comb ranging: measuring distance by timing light pulses from two combs. · level: research-level

<details><summary>Original abstract</summary>

Photon quantization gives rise to shot-noise, setting the quantum limit of dual-comb multi-heterodyne measurements. When unleashing integrated soliton microcombs for precision measurements, this fundamental limit becomes increasingly critical but has not been realized yet. Phase-synchronized solitons without complicated interactions are essential to reach this limit. Here we demonstrate Moir\'e synchronization between two co-pumped microresonators via single-tone coupling and achieved quantum-limited multi-heterodyne measurements for microcombs. Interferograms between the interacting solitons were leveraged to record the transient buildup of Moir\'e synchronization, unveiling discrete soliton tunneling between trapping wells. The Moir\'e synchronized microcavity solitons (MS-MSs) enabled high-precision dual-comb ranging (DCR) and validating theory of quantum-limited precision in DCR using soliton microcombs. We further used the MS-MSs to replace bulky spectrometers to demonstrate dual-comb spectrally resolved interferometry ranging, which measured photonic chip thickness with a record precision of 6 pm at 4 ms. Our work establishes a framework for optimizing integrated dual-comb systems towards quantum-limited performance.

</details>

### [A high-power solid-state continuous-wave vacuum ultraviolet laser for $^{229}$Th nuclear clocks](https://arxiv.org/abs/2612.10887)
*Keerthan Subramanian, Jack F. Doyle, Tian Ooi et al.* · `physics.atom-ph` · arXiv:2612.10887v1 · relevance 0.11

- **In one sentence**: The paper reports a compact, all solid-state continuous-wave vacuum ultraviolet laser at 148.4 nm, made by intracavity second-harmonic generation from a 296.8 nm fundamental, reaching 152 µW for the thorium-229 nuclear clock application.
- **In plain words**: Researchers built a laser that produces light in the vacuum ultraviolet range, a very short wavelength that is hard to generate. The light is needed to drive a special nuclear transition in thorium-229, which could be used as the ticking element of a very precise clock. The team reports the highest continuous power at this wavelength that the authors know of, about 152 microwatts.</plain>
<parameter name="why">Current thorium nuclear clock experiments are limited by how much laser power is available, so more power at this wavelength addresses a stated bottleneck for that clock. The text also suggests the approach may matter for other short-wavelength solid-state lasers, though its wider impact is not demonstrated in the excerpt.</why>
<parameter name="background">- Vacuum ultraviolet (VUV): light with wavelengths shorter than about 200 nm, which air absorbs, so experiments run in vacuum.
- Second-harmonic generation: a nonlinear crystal converts light to half its wavelength, here 296.8 nm to 148.4 nm.
- Intracavity: the conversion happens inside a resonant optical cavity, where the light bounces back and forth and builds up power.
- Quadratic scaling: output power grows with the square of input power, which confirms the process is the expected nonlinear one.
- Thorium-229 nuclear clock: a proposed clock that uses a nuclear rather than electronic transition, promising high precision.
- Conversion efficiency here is quoted per milliwatt squared, so it measures how well input power is turned into VUV output.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The laser excitation of the \textsuperscript{229}Th nucleus and the first demonstrations of a solid-state nucleus disciplined optical clock mark the beginning of a new era in fundamental physics and precision metrology. Current demonstrations are limited by the available clock laser power and order of magnitude improvements are necessary to reach predicted performance. In this work we address this problem by demonstrating highest powers at this wavelength to date with a compact all solid-state continuous-wave (CW) vacuum ultraviolet (VUV) laser. Intracavity second harmonic generation is performed using an optical cavity resonant at the fundamental wavelength of 296.8~nm. Nonlinear nature of the frequency conversion process is verified by the quadratic scaling of the VUV power at 148.4~nm with the fundamental power at 296.8~nm. A maximum VUV power of {${(152\pm26)~\textrm{$\mu$W}}$} is obtained with a conversion efficiency of {${(3.75\pm0.13) \times 10^{-6}~\mu\textrm{W/mW}^2}$}. The consequences of this work for the performance of the solid-state \textsuperscript{229}Th nuclear clock and coherent driving of the nuclear transition in a crystal are presented. This work reaches the highest CW laser powers at 148.4~nm known to the authors to date,which is expected to not only impact optical clocks, precision metrology and fundamental physics, but also the development of high-power short-wavelength solid-state lasers.

</details>

## Fluids and plasma

### [PLASMAFLOW: Data-driven simulation of tokamak plasma diagnostics](https://arxiv.org/abs/2612.09728)
*Milan Tresoor, Mohammadmahdi Mehmanchi, Simon Martinus Koop et al.* · `cs.LG` · arXiv:2612.09728v1 · relevance 0.09

- **In one sentence**: A data-driven, flow-matching generative simulator (PlasmaFlow) trained on TCV tokamak experiments reproduces sudden edge-instability (ELM) peaks that deterministic predictors smooth away, and rolls out full discharges up to 2.4 s without collapse.
- **In plain words**: Fusion reactors called tokamaks heat plasma to extreme temperatures, and at their edge the plasma sometimes erupts in sudden bursts called Edge Localized Modes (ELMs) that can damage the machine. Physics-based simulations of these bursts are slow, so the authors built a learned simulator from experimental data from the TCV tokamak. Their main finding is that the timing of these bursts cannot be reliably predicted from the available inputs, which is why ordinary prediction models blur them out; a generative model that samples plausible outcomes instead reproduces the bursts.
- **Why it matters**: Fast simulators could help researchers test plasma control strategies before running costly experiments, and the paper's point that unpredictable event timing favours generative models may carry over to other fields with unpredictable transients. The text is a short abstract, so the strength of the evidence and how well it generalises beyond TCV cannot be judged from it.
- **Background needed**: - Tokamak: a donut-shaped magnetic device that confines hot plasma for fusion energy research.
- Plasma diagnostics: sensor measurements of the plasma, here five channels.
- ELM (Edge Localized Mode): a recurring, sudden instability at the plasma edge that releases energy and can damage components.
- Deterministic predictor: a model giving one single forecast; when event timing is uncertain, it averages out sharp peaks.
- Flow Matching: a generative modelling method that learns to turn random noise into realistic samples.
- U-Net: a common neural network architecture for image-like data.
- Autoregressive rollout: generating the future one step at a time, feeding each output back in as input.
- Timing-oracle experiment: a test where the model is given the true ELM timing, to check whether timing is the bottleneck. · level: research-level

<details><summary>Original abstract</summary>

Simulators of fusion reactors can support the search for plasma control strategies. They must be able to predict Edge Localized Modes (ELMs): instability events that come with the planned operating regime, but can damage reactor components. Physics-based simulation of ELMs is computationally demanding, so we develop a data-driven simulator of tokamak diagnostics, trained on experimental data from TCV. ELM timing cannot be reliably predicted from the available conditioning information, and a timing-oracle experiment shows that this, not model capacity, prevents deterministic predictors from producing ELM peaks. We address this with PlasmaFlow, a Flow Matching model on a U-Net backbone that autoregressively samples five diagnostic channels, conditioned on a history window and three actuator covariates. We introduce timing-tolerant ELM metrics and show that PlasmaFlow reproduces the ELM peaks that deterministic baselines average away, and generates rollouts of full discharges of up to 2.4s without collapse. These results are a baseline toward fast learned plasma simulators, and suggest that generative models suit other domains where transients occur at unpredictable times.

</details>

### [Imbibition-driven ring formation: colloidal droplets on a permeable porous sheet](https://arxiv.org/abs/2612.10033)
*Kenta Ishimoto* · `physics.flu-dyn` · arXiv:2612.10033v1 · relevance 0.09

- **In one sentence**: A thin-film and Richards-equation model, with matched asymptotic analysis, simulations, and a table-top calligraphy-ink-on-washi-paper test, of how a colloidal droplet imbibing into a permeable porous sheet deposits particles in a ring near the contact line.
- **In plain words**: When a drop of liquid carrying tiny suspended particles soaks into paper, the particles can end up piled in a ring at the edge of the drop. This paper studies that process with computer simulations and mathematical theory, and it is distinct from the more familiar ring left by evaporating coffee. The authors report that the liquid soaks into the paper only through a narrow strip near the drop's edge, which drives an outward flow inside the drop that carries particles to the rim.
- **Why it matters**: Ring-shaped deposits matter for printing, coatings, and diagnostic test strips, and this work offers a fluid-mechanical explanation for a ring that forms by soaking rather than drying. The text does not say how far the results extend beyond the paper-and-ink setting studied, so broader applications remain a reasonable expectation rather than a demonstrated fact.
- **Background needed**: - Imbibition: liquid being drawn into a porous material, like ink into paper by capillary action.
- Colloidal suspension: a liquid containing tiny solid particles that stay dispersed.
- Coffee ring effect: the ring left when a drop dries, because evaporation pushes particles to the edge; this paper concerns a different, soaking-driven mechanism.
- Contact line: the boundary where the drop's edge meets the surface.
- Thin-film theory: a simplified description of a flat, thin layer of liquid.
- Richards equation: a standard equation describing how water moves through soil or porous material.
- Matched asymptotic analysis: a method of solving equations by treating separate regions (here, near the edge and farther out) and joining the solutions.
- Self-similar profile: a shape that looks the same at different scales once rescaled. · level: research-level

<details><summary>Original abstract</summary>

We numerically and theoretically investigate the fluid dynamics of a drop of colloidal suspension imbibing into a permeable porous sheet such as paper. Motivated by recent experimental reports, we study a strong imbibition regime, focusing on ring-like deposit pattern formation, which is distinct from the well-known evaporation-driven coffee ring effect. Using thin-film theory for a droplet and the two-dimensional Richards equation for the porous sheet, we consider a mathematical model, where the water flows in the droplet and in the porous sheet are mechanically coupled. We then find that the fluid flow only penetrates into the porous sheet from a narrow injection layer near the contact line and the associated outward flow is generated inside the droplet, transporting the colloidal particles to form a ring pattern of deposit near the contact line. In addition to numerical simulations, we perform two matched asymptotic analyses: a boundary layer inside the contact line and a self-similar profile of saturation outside the contact line. Our asymptotic theories agree well with the full simulation results, confirming that the imbibition-driven ring formation is a robust fluid phenomenon. We also perform a table-top experiment to demonstrate the validity of the model and theory, using calligraphy ink and washi paper. Our findings provide a fluid mechanical foundation for droplet imbibition into a porous sheet, which will be useful in designing paper-based microfluidic devices.

</details>

## Biological physics

### [The Mechanical Signature of Energetic Frustration in Proteins](https://arxiv.org/abs/2612.09026)
*Yuxiang Zheng, Yang-Yang Zhang, Haoda Ren et al.* · `q-bio.BM` · arXiv:2612.09026v1 · relevance 0.07

- **In one sentence**: The paper proposes that energetic frustration in proteins leaves a measurable mechanical signature in an elastic-network model with identical springs, defined as an "elastic mismatch covariance" from one normal-mode calculation, and tests it against atomistic frustration across more than 1000 structures.
- **In plain words**: Proteins are folded chains whose parts sometimes pull in competing directions, a situation called energetic frustration. This paper asks whether that tension can be seen in how a fold moves mechanically, using a simple model where every spring is the same. The authors report that a mismatch measure from this model tracks frustration across over 1000 protein structures, beyond what local packing alone explains.
- **Why it matters**: A fast structure-based way to estimate frustration could help study protein folding and function without costly energy comparisons. The text does not establish practical applications, and the link to broader biology is stated as a possibility rather than shown.
- **Background needed**: - Energetic frustration: local interactions in a protein that cannot all be satisfied at once, so some compete.
- Elastic network model: a protein is simplified to beads connected by identical springs, ignoring chemical identity.
- Normal modes: the collective, low-frequency ways such a spring network tends to vibrate or deform.
- Covariance: a measure of how two quantities vary together across many structures or conditions.
- Atomistic frustration: frustration estimated from detailed atom-level energies and decoy structures.
- Protein language and inverse-folding models: machine-learning models trained on sequences or structures that assign statistical scores to residues; the paper uses them as comparison points.
- Packing-adjusted association: a statistical check that the signal persists after accounting for how tightly residues are packed. · level: research-level

<details><summary>Original abstract</summary>

Energetic frustration characterizes locally competing interactions in proteins and is commonly quantified by comparing native contacts with energetic decoys. We show that it leaves a mechanical signature in the native fold, even in a network of identical springs without amino-acid-specific energies. An extended-contact elastic network separates low-frequency motions shared across nearby contact configurations from the internal response, defining an elastic mismatch covariance through a single normal-mode calculation. In modular proteins, the shared modes dominate the covariance and mask this signature. Across more than 1000 protein structures, elastic mismatch tracks atomistic frustration beyond local packing. Protein language and inverse-folding models recover related frustration trends from statistical pseudo-energies, while elastic mismatch retains the strongest packing-adjusted association. These findings connect local energetic competition to the hierarchical mechanics of the native fold and provide an efficient structural route to probing frustration.

</details>

### [Dynamical Response of the Cell Nucleus to Osmotic Shock](https://arxiv.org/abs/2612.09109)
*Biplab Mandal, Dan Deviri, Samuel Safran* · `cond-mat.soft` · arXiv:2612.09109v1 · relevance 0.07

- **In one sentence**: A minimal model couples water permeation, nuclear active-protein concentration, and Maxwell-type elastic stresses to analytically derive how a cell nucleus relaxes after an osmotic shock, and how the relaxation times scale with steady-state nuclear radius R*.
- **In plain words**: When the liquid around an isolated cell nucleus is changed in concentration (here, by adding polyethylene glycol, PEG, which pulls water out or lets it in), the nucleus swells or shrinks and then gradually settles. This paper builds a simplified mathematical model of that settling process: water moving across the nuclear envelope, the concentration of proteins inside the nucleus, and the stretchy, partly-relaxing stresses in the nuclear material. By solving the equations for small deviations from the final state, the authors derive how several relaxation timescales depend on the final nuclear size.
- **Why it matters**: The model predicts that the nucleus should show several distinct relaxation times and how each one changes with nuclear size, which the authors suggest could explain multiple timescales seen in osmotic shock experiments on isolated nuclei. The text does not report comparisons with experimental data, so how well the predictions match real nuclei is not shown here.
- **Background needed**: - Osmotic shock: a sudden change in the solute concentration outside a cell or organelle, which drives water in or out by osmosis.
- Cell nucleus: the compartment holding the genome, enclosed by a membrane (the nuclear envelope) that water and molecules can cross.
- Polyethylene glycol (PEG): a large inert polymer often used to set the outside osmotic pressure without entering the cell.
- Active proteins: proteins whose concentration inside the nucleus is regulated by the cell and can change over time.
- Maxwell stress/model: a viscoelastic description of a material that behaves like a spring in the short term and flows (relaxes) over longer times.
- Relaxation time: the characteristic time a system takes to return toward equilibrium after a disturbance.
- Linearization: approximating the equations for small departures from a steady state so they can be solved analytically. · level: research-level

<details><summary>Original abstract</summary>

We formulate a minimal theoretical model to study the relaxation dynamics of a cell nucleus following osmotic shock. The osmotic shock is envisioned to be generated in experiments by altering the concentration of polyethylene glycol (PEG) molecules in the external buffer surrounding the nucleus. Our model couples water permeation and nuclear active-protein concentration, whose effects on nuclear size are resisted by both persistent and decaying Maxwell stresses. By linearizing the dynamical equations for the nuclear radius, protein concentrations and elastic stresses around their post-shock steady-state values, we analytically quantify the coupled dynamics which capture the time evolution of the system. This allows us to identify the scaling of the relaxation times that govern the dynamics and predict the characteristic scaling of each time on the steady-state nuclear size $R^*$. This dependence can resolve the multiple relaxation times that may be observed in osmotic shock experiments on isolated nuclei.

</details>

## Climate, atmosphere and Earth

### [A Simple Parameterization of Drag Forces Induced by Large Wind Farms for Numerical Weather Prediction Models](https://arxiv.org/abs/2612.08023)
*Ulrich Blahak, Bernd Goretzki, Jon Meis* · `physics.ao-ph` · arXiv:2612.08023v1 · relevance 0.12

- **In one sentence**: The paper presents a simple parameterization that represents the drag that large wind farms exert on the atmosphere inside a state-of-the-art numerical weather prediction model such as WRF, and that also outputs the total power produced by the simulated turbines.
- **In plain words**: Large wind farms slow down the air passing through them, which can change the local weather. This paper describes a simplified way to include that slowing effect in a computer weather model, so the model can show how wind power generation feeds back on the surrounding airflow. The same method also estimates how much electricity the simulated turbines would produce.
- **Why it matters**: Weather models are used to forecast wind power, and wind farms can alter the flow they are trying to predict, so a practical way to include them may matter for both forecasting and planning. The abstract alone does not show how accurate the scheme is or how it compares with other approaches, so its value beyond this description is unclear.
- **Background needed**: - Numerical weather prediction (NWP): computer models that forecast weather by solving equations of air motion on a grid.
- WRF: a widely used, open-source weather and climate model, named in the text as an example of such a framework.
- Parameterization: a simplified rule that stands in for processes too small or complex for the model grid to resolve directly.
- Drag force: the resistance that an obstacle applies to moving air, slowing it down; wind turbines act as such obstacles.
- Feedback: here, the wind farm changes the airflow, and that changed airflow in turn affects the wind farm's output. · level: research-level

<details><summary>Original abstract</summary>

A simple parameterziation for the effect of drag forces caused by wind farms on the atmospheric flow is presented, which enables to simulate the feedback of wind power generation to the atmospheric flow in the framework of a state-of-the-art NWP-model (e.g., WRF). A further output of the parameterization is the total wind power production of the simulated turbines.

</details>

### [Quantification of joint and conditional dependence of surface soil moisture on atmospheric stress](https://arxiv.org/abs/2612.08090)
*Sachini Karunarathne, Sanjeewa Perera, Kushani De Silva* · `physics.ao-ph` · arXiv:2612.08090v1 · relevance 0.10

- **In one sentence**: The paper proposes a dependency-based index that characterizes surface soil moisture through its probabilistic dependence on atmospheric conditions, so that atmospheric observations and forecasts can be used to infer soil moisture state.
- **In plain words**: Soil moisture, the water held in the top layer of ground, matters for droughts, floods and landslides, but it is hard to track directly. This paper instead links soil moisture to atmospheric conditions through statistical relationships, so that information about the air can help estimate what the soil is likely doing. The text describes the framework and its aim; it does not report specific numerical results in the excerpt provided.
- **Why it matters**: Conventional extreme-event indices depend heavily on long records of the variable being measured, which can limit how well they anticipate events. An approach that uses forecasted atmospheric data to infer soil conditions may be relevant to hazard early warning, though the excerpt gives no validation, so its practical value remains unclear.
- **Background needed**: - Surface soil moisture: water content in the uppermost soil layer, a key driver of drought and runoff.
- Environmental index: a single score built from one or more measurements to flag extreme conditions (e.g., a drought index).
- Threshold-based index: flags an event when a measured value crosses a set cutoff.
- Probabilistic dependence: how strongly the likelihood of one variable's values is linked to another's, rather than a fixed formula.
- Conditional dependence: the link between two variables after accounting for a third.
- Atmospheric stress: here, atmospheric conditions (such as heat and dryness) that pull moisture out of the land. · level: research-level

<details><summary>Original abstract</summary>

Environmental indices are widely used to characterize and monitor the occurrence and evolution of extreme events over time. Traditionally, these indices are constructed by transforming one or more observed variables onto a common scale, relying on historical observations collected over an extended period. Although threshold-based indices provide an effective means of identifying and monitoring extreme conditions, their predictive capabilities are often constrained by their dependence on observed data. This study introduces a dependency-based index framework that offers an alternative perspective by characterizing the variable of interest through its probabilistic dependencies on an associated observable system. Rather than constructing an index solely from historical observations of the target variable, the proposed approach establishes a dependency structure between two interconnected systems, allowing information from one system to infer the behavior of the other. Specifically, we investigate soil moisture as a dependent system driven by atmospheric conditions, establishing probabilistic relationships between atmospheric variables and soil moisture. By leveraging these relationships, the framework provides a means of assessing and anticipating soil moisture conditions using observed and forecasted atmospheric information. The proposed framework offers a potential pathway for understanding environmental hazards, including droughts, floods, and landslides, through the characterization of dependencies between interconnected environmental systems.

</details>

## Cosmology

### [Early Dark Energy Realization from a Kination-modified Axion Model](https://arxiv.org/abs/2612.09262)
*V. K. Oikonomou* · `hep-ph` · arXiv:2612.09262v1 · relevance 0.16

- **In one sentence**: A phenomenological model in which an axion field has a non-canonical (k-essence) kinetic term, so that it acts as early dark energy during late radiation domination, with the analysis kept at a qualitative, numerical level.
- **In plain words**: The paper explores a theoretical model for an early, short-lived form of dark energy in the young universe, which is one proposed way to ease tensions in measurements of how fast the universe expands. The authors build a version of a light hypothetical particle field (an axion) whose energy term is modified so that it matters mainly just before matter and radiation became equal. They report numerical runs showing that the total equation of state (the ratio of pressure to energy density, which sets how the universe expands) can shift smoothly from its radiation value toward its matter value, or into an early dark energy phase that oscillates back toward matter behavior.
- **Why it matters**: Early dark energy is studied as a possible response to the Hubble tension, a disagreement between expansion-rate measurements from the early and late universe. The text itself is careful: the authors say they did not check how the model clusters matter or how it affects the cosmic microwave background, so its relevance to real observations is not yet shown.
- **Background needed**: - Dark energy: the unknown component that drives the accelerating expansion of the universe; "early dark energy" is a version thought to matter only briefly in the early universe.
- Axion: a hypothetical light particle, here treated as a field that evolves over time.
- Kinetic term: the part of a field's energy tied to how fast it changes; "canonical" is the standard form, and "k-essence" means a modified, non-standard form.
- Equation of state parameter w: pressure divided by energy density; w = 1/3 for radiation, 0 for matter, and negative values for dark-energy-like behavior.
- Radiation domination / matter-radiation equality: early epochs in which radiation, then matter, dominated the universe's energy content.
- Cosmic microwave background (CMB): the leftover light from the early universe, used to test cosmological models.
- Hubble tension: the mismatch between measured expansion rates from early and late cosmic observations. · level: research-level

<details><summary>Original abstract</summary>

In this work we present a phenomenological model of a $k$-essence deformed axion, which contains non-canonical kinetic terms. The model is engineered in such a way so that primordially and during the inflationary regime, the canonical kinetic term dominates, however during the late stages of the radiation domination era, and prior to matter/radiation equality, the non-canonical kinetic term dominates and in effect the axion develops an early dark energy quintessential phase. We show numerically that this scenario is realized and also we show that depending on the initial conditions and the values of the free parameters, the total equation of state parameter can deform smoothly from its radiation domination value $w_{tot}=1/3$ to either the matter domination value $w_{tot}=0$ or an early quintessential dark energy value, which in turn deforms in an oscillating way to the matter domination value $w_{tot}=0$. Thus this model shows that a phenomenological realization of the axion early dark energy can be achieved with non-canonical kinetic terms, however we did not examine the clustering properties during the EDE deformation and also the effects on the cosmic microwave background radiation, the analysis stays at a qualitative level.

</details>

### [Breaking Dark Energy Degeneracies with Fast Radio Bursts and Galaxy Clustering](https://arxiv.org/abs/2612.10665)
*Jincheng Wang, Yang Liu, Bao Wang et al.* · `astro-ph.CO` · arXiv:2612.10665v1 · relevance 0.15

- **In one sentence**: A forecast study showing that fast radio burst dispersion measurements combined with galaxy clustering could separate two dynamical dark energy models (w0waCDM and coupled quintessence) that produce nearly identical expansion histories.
- **In plain words**: Recent sky surveys hint that dark energy, the mysterious force driving the universe's accelerating expansion, may change over time, but the cause is unclear. Two competing models can produce almost the same expansion history yet differ in how matter clumps together. The authors argue that tracking how radio flashes from distant space are delayed by matter in between, together with maps of where galaxies cluster, could tell these models apart.
- **Why it matters**: Dark energy is one of the largest open questions in physics, and the two models here make different predictions for how structure grows, which is a route to telling them apart. The work is a forecast based on assumed future survey sizes, not a finished result, and the strong conclusions depend on future FRB catalogues and on reliable modelling of nonlinear effects and baryonic feedback, which the text says is not yet assured.
- **Background needed**: - Dark energy: the unknown component driving accelerated cosmic expansion; here it may vary with time.
- w0waCDM: a standard phenomenological model where dark energy's equation of state changes over time, with parameters w0 and wa.
- Coupled quintessence (CQ): a model in which dark energy exchanges energy with dark matter.
- DESI: a spectroscopic survey mapping galaxy positions and redshifts.
- Fast radio bursts (FRBs): millisecond radio flashes from distant sources; their signal is dispersed (delayed by frequency) by free electrons along the path, which traces matter.
- Power spectrum and multipoles: statistics describing how clumpy matter is at different scales; multipole ℓ indicates angular scale.
- S8: a summary measure of how clumpy matter is today.
- Bayesian evidence: a statistical score comparing how well two models fit the data. · level: research-level

<details><summary>Original abstract</summary>

Recent measurements from the Dark Energy Spectroscopic Instrument (DESI), combined with cosmic microwave background and Type Ia supernova observations, suggest dynamical dark energy, but its physical origin remains uncertain. The phenomenological $w_0w_a$CDM model with phantom-divide crossing and coupled quintessence (CQ), in which dark energy interacts with cold dark matter, can exhibit nearly degenerate expansion histories despite their distinct effects on the growth of cosmic structure. We show that the complementary information on baryonic and total matter clustering encoded in fast radio burst (FRB) dispersion and galaxy number densities offers a means of distinguishing these scenarios. Galaxy clustering measurements from the DESI Legacy Imaging Surveys strengthen the Bayesian preference for CQ, while FRB measurements from CHIME/FRB Catalog~2 provide little additional support. Future FRB surveys, however, could substantially enhance model discrimination. Assuming CQ as the fiducial cosmology, we forecast that approximately 200,000 FRBs could yield strong Bayesian evidence for CQ over $\Lambda$CDM using multipoles up to $\ell=400$. The preference for CQ over $w_0w_a$CDM approaches the strong-evidence threshold with two million FRBs at the same multipole cutoff and exceeds it with 200,000 FRBs if reliable modeling of nonlinear evolution and baryonic feedback enables the use of the FRB dispersion auto-power spectrum up to $\ell=1000$. The latter joint forecasts also reduce the posterior uncertainty in the matter clustering amplitude $S_8$ by $50$--$60\%$ within CQ. These results highlight the potential of FRB dispersion and galaxy clustering to break dark energy degeneracies and probe dark-sector interactions through their imprints on cosmic structure.

</details>

## Galaxies

### [Unveiling the Quenching Mode of Dwarf Galaxies Beyond Redshift z = 1 with JWST Image Stacking](https://arxiv.org/abs/2612.09424)
*Yubin Li, Nan Li, Fengshan Liu et al.* · `astro-ph.GA` · arXiv:2612.09424v1 · relevance 0.16

- **In one sentence**: Using JWST and HST multi-wavelength images of 3405 low-mass dwarf galaxies at redshift 1.0 to 1.5 from the CANDELS fields, the authors stack images to build UVJ color profiles for star-forming (above and below the main sequence) and quiescent subgroups and find they are nearly flat, suggesting self-similar growth and quenching.
- **In plain words**: This paper looks at small galaxies, with fewer stars than about three billion suns, as they existed roughly 8 to 10 billion years ago, when some of them were beginning to stop forming new stars. The authors combined thousands of faint galaxy images so that the faint outer regions show up clearly, then compared how colors change from the center outward. They report that, on average, the color profiles are nearly flat, which they read as the growth and shutdown of star formation happening in a similar way across the galaxy.
- **Why it matters**: Understanding how small galaxies stop forming stars helps explain how galaxy populations evolved, but the text does not show how decisive this result is. The authors say the flat profiles differ from what was seen in dwarf galaxies at lower redshifts, and they discuss internal and external causes of quenching without, in this summary, settling which one dominates.
- **Background needed**: - Redshift: a measure of how far back in time we are looking; z = 1 to 1.5 corresponds to roughly 8 to 10 billion years ago, the "cosmic noon" era of peak star formation.
- Dwarf galaxy: a small galaxy here defined as stellar mass below 10^9.5 times the Sun's mass.
- Quenching: the process by which a galaxy stops forming new stars.
- Star formation main sequence (SFMS): the typical relation between a galaxy's mass and its star-formation rate; galaxies above it are forming stars fast, those below more slowly.
- sSFR (specific star formation rate): star-formation rate divided by mass, showing how vigorously a galaxy forms stars relative to its size.
- UVJ colors: a pair of color measurements used to separate actively star-forming galaxies from quiet, quiescent ones.
- Color profile: how a galaxy's color changes from its center outward.
- Image stacking: averaging many images of similar objects to boost faint signals.
- JWST and HST: the James Webb and Hubble Space Telescopes; CANDELS is a survey of deep fields observed with them. · level: research-level

<details><summary>Original abstract</summary>

Recent JWST observations have revealed that dwarf galaxies start to cease star formation at redshifts z > 1, yet the quenching process remains unclear. In this study, we selected a large sample of 3405 dwarf galaxies with stellar masses below $10^{9.5}\,M_\odot$ and redshifts ranging from 1.0 to 1.5 across all five CANDELS fields. By utilizing multi-wavelength imaging data from both JWST and HST, we examined the growth patterns and modes of star formation quenching in dwarf galaxies during the cosmic noon era. Based on their specific star formation rates (sSFR), we categorized the sample into three subgroups: star-forming dwarf galaxies below and above the star formation main sequence (SFMS), and quiescent dwarf galaxies. To analyze the UVJ color profiles of these three subgroups of dwarf galaxies, we applied the image stacking technique. This method improves the signal-to-noise ratio and extends the color profiles to the outer regions of the galaxies. Our results show that these galaxies generally exhibit nearly flat stacked color profiles, suggesting that, on average, their growth and star formation quenching patterns are self-similar, differing from those previously observed in dwarf galaxies at lower redshifts. We further discuss the potential roles of internal and external physical processes in the star formation quenching of dwarf galaxies during the cosmic noon period.

</details>

### [Resolved gas links a star formation lull to companion growth at z = 5.19](https://arxiv.org/abs/2612.10237)
*Bingqiu Chen, Jun Li, He Zhao* · `astro-ph.GA` · arXiv:2612.10237v1 · relevance 0.15

- **In one sentence**: JWST integral-field spectroscopy of a gravitationally lensed three-galaxy system at z=5.19 links a recent star-formation lull in its most massive member to stellar growth across the system and to a connected ionized-gas structure.
- **In plain words**: This study looks at a small group of very young galaxies seen as they were about 1.2 billion years after the Big Bang. The main galaxy holds most of the stars but has been forming new stars much more slowly over the last 10 million years than it did over the last 100 million years. The authors connect this slowdown to two smaller merging galaxies and a gas structure that links them to the main galaxy.
- **Why it matters**: It offers a detailed, resolved look at how star formation can pause in one member of a forming system while the system as a whole keeps growing. It may bear on how interactions redistribute gas in early galaxies, but the text itself only suggests this, so the link is a interpretation rather than a established result.
- **Background needed**: - Redshift z=5.19 means the light was emitted when the universe was roughly a seventh of its current age (about 1.2 billion years after the Big Bang).
- Gravitational lensing: a massive foreground object bends and magnifies light from a background object, making distant galaxies easier to study.
- JWST integral-field spectroscopy: a telescope instrument that records a spectrum at every pixel of an image, so gas and stars can be mapped across a galaxy.
- Stellar mass: the total mass locked up in stars; here the main galaxy is about 10^8 times the mass of the Sun.
- Star formation history: how the rate of new star birth changed over time, inferred here from comparing averages over 10 and 100 million years.
- O III: a glow from doubly ionized oxygen that traces hot ionized gas; a "centroid shift" is the change in where the glow is centred along the structure.
- Lull: a temporary drop in star formation, not a permanent shutdown. · level: research-level

<details><summary>Original abstract</summary>

Star formation in young galaxies can decline rapidly, but how these lulls relate to growth across an assembling system remains unclear. Here we combine gravitationally lensed imaging with JWST integral-field spectroscopy of a three-galaxy system at z=5.19. Its dominant member has a stellar mass of about $10^8$ $M_\odot$ and contains about 90% of the mass measured across four components, yet contributes only about 10% of their current star formation. The two merging galaxies and a peripheral clump each have stellar masses of a few times $10^6$ $M_\odot$. Inferred star formation histories show that the dominant member's rate averaged over the past 10 Myr is approximately ten times lower than its 100 Myr average, whereas the corresponding ratios in the smaller components are two to five. Two extended branches of ionized gas link the merging galaxies to the dominant member, and their O III centroids both show an overall shift from red to blue in this direction. This shared trend supports their interpretation as one connected gas structure. This gas structure may reflect redistribution during interactions. A pronounced lull in the galaxy containing most of the existing stars can thus accompany continued stellar growth across the system.

</details>

## Exoplanets and planetary science

### [Impact chronology of leftover planetesimals II](https://arxiv.org/abs/2612.11076)
*R. Brasser* · `astro-ph.EP` · arXiv:2612.11076v1 · relevance 0.12

- **In one sentence**: Dynamical N-body simulations (up to 2 Gyr) of leftover planetesimals from grand tack, depleted disc, and implantation models quantify the survival function and removal timescales, with two-term fits, Hurst exponents near 0.47, and a late-time logarithmic decline.
- **In plain words**: This paper asks how long small rocky leftovers from the building of the inner solar system survive before being flung out, collided with a planet, or falling into the Sun. The authors ran computer simulations for up to 2 billion years under several models of how the inner planets formed, and fit the fraction of surviving planetesimals over time. They report that two removal processes with different time scales are needed to describe the results, and that a population starting only on orbits that cross Mars' path best matches the lunar and martian impact records.
- **Why it matters**: The timing of impacts on the Moon and Mars is used to date early solar system events, so a quantitative model of how fast leftover planetesimals are cleared bears directly on those chronologies. The text reports that the presence of gas giants strongly shortens the dynamical lifetimes, but it does not show how robust the best-fit match to the impact record is, so that conclusion should be read as tentative.
- **Background needed**: - Planetesimals: kilometre-scale rocky bodies left over after planets formed.
- Survival function: the fraction of a population still present at a given time.
- Grand tack, depleted disc, implantation: competing models of how the inner planets and the asteroid belt formed.
- Mean-motion and secular resonances: gravitational rhythms that can pump orbits until a body hits the Sun or a planet.
- Earth-/Mars-crossing: orbits that intersect the orbit of Earth or Mars.
- Hurst exponent: a number describing how a random-looking process spreads over time; values below 0.5 indicate anomalous (slower-than-random-walk) diffusion.
- Lunar and martian impact chronologies: the dated record of impact craters, used as a timeline for bombardment. · level: research-level

<details><summary>Original abstract</summary>

This work attempts to quantify the fraction of planetesimals remaining (survival function) for different initial conditions of planetesimals left over from terrestrial planet formation and tie the timescale to physical aspects of the inner solar system. I ran dynamical simulations for up to 2 billion years using leftover planetesimals from the grand tack, depleted disc, and implantation models of terrestrial planet formation. I also ran additional simulations for configurations of the inner solar system with fewer planets to understand planetesimal removal mechanisms and their time scales. Most dynamical setups require two terms, suggesting that there are two scattering agents with different dynamical time scales. For Earth-crossing planetesimals with a gas giant present, the first term has a typical timescale of 7 million years (Myr) and the second one of 60 Myr, while this is increased to 30 Myr and 200 Myr when planetsimals begin only on Mars-crossing orbits. The Hurst exponent for most dynamical cases have a mean value near 0.47 with a wide range, suggesting the dynamics can be described as some form of anomalous diffusion.The fitted dynamical time scales are strongly dependent on whether one or more gas giants are present in the problem, because they add several nearby planetesimal sinks in the form of mean-motion and secular resonances that lead to sungrazing. These sinks drastically reduce the total energy that planetesimals need to gain or lose to be removed; the dynamical lifetime is proportionally reduced as well. At late times the survival function appears to decline as $S(t) = q-p\ln(t)$, suggesting that some non-scattering diffusion mechanism drives loss from a meta-stable reservoir. A leftover population that only begins as Mars crossers has the best chance to reproduce the lunar and martian impact chronologies.

</details>

### [The Role of Ice Composition and Temperature in CO$_2$ Segregation under Astrophysical Conditions](https://arxiv.org/abs/2612.09129)
*Michelle R. Brann, Mahesh Rajappan, Karin I. \"Oberg* · `astro-ph.EP` · arXiv:2612.09129v1 · relevance 0.08

- **In one sentence**: Laboratory annealing of mixed CO2:H2O (and CO-containing ternary) ices under ultrahigh vacuum, tracked by in situ infrared spectroscopy, shows how CO2 segregates into pure-ice domains depending on initial composition and temperature, and proposes a composition-dependent analytical model.
- **In plain words**: Ice grains in space, such as those in dense clouds and planet-forming disks, are mostly water ice with some carbon dioxide and carbon monoxide mixed in. This study heated lab-made versions of these mixed ices in a near-perfect vacuum and watched with infrared light how much CO2 separated out into its own pure ice. The authors found that the amount separating depends strongly on how much CO2 was present at the start, on whether CO was also present, and on temperature, with a sharp rise between about 63 and 68 K.
- **Why it matters**: Pure CO2 ice is often used as a sign that ices have been heated in space, so a way to predict when it forms helps interpret telescope spectra. The authors argue that missing pure CO2 in an observation does not by itself rule out heating, since the ice chemistry can prevent segregation; this is a laboratory-based claim whose reach for real astronomical sources is not tested in the text.
- **Background needed**: - Interstellar ices: frozen layers of water, CO2, CO and other molecules on dust grains in cold space regions.
- Segregation: separation of a mixture into distinct pure-component regions, here CO2 clustering into its own ice.
- Annealing: slowly warming a sample so its structure and composition can change.
- Ultrahigh vacuum: an extremely low-pressure environment that keeps the ice free of contaminating gas.
- Infrared spectroscopy: measuring how ice absorbs infrared light, which identifies molecules and their local environment.
- Ternary mixture: a sample made of three components (here water, CO2 and CO).
- Analytical model: a simple mathematical formula fitted to the experimental trends. · level: research-level

<details><summary>Original abstract</summary>

Interstellar ice mantles in dense clouds, protostellar envelopes, and protoplanetary disks are dominated by H$_2$O with substantial contributions from CO$_2$, CO, and other volatile species. CO$_2$ can exist in both mixed and relatively pure ice environments, with the presence of pure CO$_2$ ice frequently used to infer ice thermal processing resulting in ice segregation and distillation. To better constrain the impact of ice thermal processing on the subsequent ice composition, we investigate CO$_2$ segregation from H$_2$O-rich ices by thermally annealing mixed molecular ices under ultrahigh vacuum conditions and monitoring their evolution with in situ infrared spectroscopy. We find that segregation is strongly controlled by both ice composition and temperature: the segregated fraction increases steeply with the initial CO$_2$:H$_2$O ratio, CO enhances segregation in CO$_2$-poor ternary mixtures, and segregation increases sharply between 63 and 68 K before reaching a plateau. This behavior is captured by a composition-dependent model that combines a binary CO$_2$:H$_2$O segregation baseline with a saturating volatile-driven enhancement term. These results demonstrate that the amount of pure CO$_2$ ice from ice segregation reflects the combined effects of thermal history, initial CO$_2$ abundance, and volatile matrix composition. As a consequence, the absence of pure CO$_2$ along a given line of sight does not on its own rule out thermal processing if the ice composition disfavors it. More generally, these multivariate ice experiments and accompanying analytical model are key to both predict the thermal ice evolution and to provide an interpretative key for observed ice spectra.

</details>

## High-energy astrophysics

### [Black Hole Spins from Ringdown Gravitational Waves](https://arxiv.org/abs/2612.11045)
*Maximiliano Isi* · `gr-qc` · arXiv:2612.11045v1 · relevance 0.17

- **In one sentence**: A review of how the ringdown gravitational waves from merged black holes encode the remnant's spin, comparing analysis methods and published spin measurements for four LIGO-Virgo-KAGRA events (GW150914, GW190521, GW231123, GW250114).
- **In plain words**: When two black holes merge, the new black hole rings like a struck bell, sending out gravitational waves whose pitch and fading rate depend on how fast the new black hole spins. This review explains how scientists read those signals and compares spin estimates for four notable detections. It finds that two events agree well with predictions from the full merger, while two others can be read in more than one way, leading to quite different conclusions.
- **Why it matters**: Black hole spin is hard to measure, and ringdown offers a separate check on models of how black holes merge. The review is useful for seeing where such measurements are reliable and where they depend on modeling choices; its significance beyond the field is not stated in the text.
- **Background needed**: - Gravitational waves: ripples in spacetime produced by accelerating massive objects, detected by LIGO, Virgo and KAGRA.
- Binary merger: two black holes spiral together and combine into one remnant black hole.
- Ringdown: the final, decaying oscillation of the remnant, described as a sum of modes, each with a frequency and damping rate.
- Spin: how fast a black hole rotates; it sets the ringdown frequencies and damping.
- Mode identification and analysis start time: choices in the analysis that can change the inferred spin.
- Polarization, amplitude and phase: properties of the waves that may carry information about the original black holes' spins. · level: research-level

<details><summary>Original abstract</summary>

Black hole spins are imprinted on the ringdown gravitational waves produced by the remnant in a black hole merger. The frequencies and damping rates of the ringdown waves encode properties of the remnant black hole, while their amplitudes and phases can carry traces of the binary components. I review the basic theory and practice behind these observations, followed by some salient results from exceptional LIGO-Virgo-KAGRA events GW150914, GW190521, GW231123, and GW250114. I compare analysis methods and published spin measurements, emphasizing their dependence on mode identification, analysis start time, and modeling assumptions. GW150914 and GW250114 yield remnant spins broadly consistent with predictions from the full coalescence, whereas GW190521 and GW231123 admit competing mode interpretations that imply substantially different remnant properties. I also discuss how mode excitation and polarization can reveal information about the progenitor spins, and the limitations of current measurements. These observations illustrate the value of ringdown as a complementary probe of black hole spins and a check on models of the full coalescence.

</details>

### [Quasinormal modes of rotating black holes in astrophysical dark-matter halos](https://arxiv.org/abs/2612.10179)
*Leif Lui, Adrian Ka-Wai Chung* · `gr-qc` · arXiv:2612.10179v1 · relevance 0.17

- **In one sentence**: The paper computes gravitational quasinormal mode frequencies for rotating black holes embedded in dark-matter halos by perturbing both the spacetime metric and the halo fluid on numerical solutions of the full Einstein equations, and finds the halo-induced shift is largely degenerate with a Kerr black hole of different mass and spin.
- **In plain words**: Black holes that ring after they are disturbed, such as after a merger, emit gravitational waves at characteristic tones. This paper asks whether a surrounding cloud of dark matter changes those tones. The authors model rotating black holes inside dark-matter halos and compute how the ringing frequencies shift.
- **Why it matters**: If dark matter near a black hole measurably changes the ringdown signal, gravitational-wave measurements could be misread as a black hole with a different mass or spin. The paper suggests independent electromagnetic measurements of mass or spin could help separate these effects, though the text does not show that such measurements are feasible in practice.
- **Background needed**: - Quasinormal modes: the characteristic damped oscillation frequencies a black hole rings at after being perturbed, analogous to a struck bell's tones.
- Kerr black hole: a rotating black hole described by just a mass and a spin.
- Dark-matter halo: a diffuse, invisible mass distribution surrounding a galaxy or black hole.
- Light ring: the unstable circular photon orbit around a black hole; the halo density there sets the size of the effect described.
- Degeneracy: when two different physical setups produce the same observable signal, so the data alone cannot tell them apart.
- Einstein equations: the equations of general relativity that govern spacetime curvature; "numerical solutions" means computed by simulation rather than in closed form. · level: research-level

<details><summary>Original abstract</summary>

We compute the gravitational quasinormal modes of rotating black holes in dark-matter halos by perturbing both the metric and the halo's fluid about numerical solutions to the full Einstein equations. We find that most of the halo-induced quasinormal-mode frequency shift can be reproduced by a Kerr black hole with a larger inferred mass and a smaller dimensionless spin. Relative to a redshifted Kerr reference frequency constructed from the horizon properties, the residual fractional frequency shift scales approximately with a dimensionless measure of the halo density at the light ring. Independent electromagnetic measurements of the black-hole mass or spin could help break this degeneracy.

</details>

## Stars and the Sun

### [Same Mass, Different Explosions: Understanding the Progenitor-Supernova Connection through the Simulation of the Explosion of Four 25 Solar Mass Progenitors](https://arxiv.org/abs/2612.08244)
*Zhendong Zhang, W. Raphael Hix, Eric J. Lentz et al.* · `astro-ph.HE` · arXiv:2612.08244v1 · relevance 0.11

- **In one sentence**: Simulations of four identical 25-solar-mass, solar-metallicity progenitors that differ only in how strongly convective boundary mixing shaped their final Si-burning phase show four successful 2D explosions whose properties track iron-core mass, proto-neutron star mass, and shock-revival timing.
- **In plain words**: Massive stars end their lives in core-collapse supernovae, but it is still unclear how a star's history determines how its explosion turns out. The authors took four stars with the same starting mass but different internal structures, caused by different amounts of stirring inside the star near the end of its life, and simulated their explosions on a computer. All four exploded in the 2D simulations, yet their explosions differed noticeably.
- **Why it matters**: Linking the star's internal structure before it dies to the explosion that follows is a long-standing open question, so these controlled comparisons are useful for testing that link. The text does not say how these results compare with observations or other models, so their wider significance is still uncertain.
- **Background needed**: - Core-collapse supernova: explosion of a massive star (roughly 8+ times the Sun's mass) when its iron core collapses.
- Progenitor: the star before it explodes; ZAMS mass is its mass when it first starts fusing hydrogen.
- Solar metallicity: the star contains the same proportion of heavy elements as the Sun.
- Convective boundary mixing: stirring of material at the edge of a convective zone inside a star, which changes its internal layers.
- Silicon burning: a late fusion stage that builds the iron core.
- Proto-neutron star: the hot, dense remnant left after the core collapses.
- Neutrino heating: energy deposited behind the shock by neutrinos, which can help push the star's outer layers outward.
- Shock revival: the point at which a stalled shock wave regains enough energy to drive the explosion.
- 2D simulation: a model that assumes symmetry around an axis, a simplification of full 3D reality. · level: research-level

<details><summary>Original abstract</summary>

Core-collapse supernovae are the violent deaths of massive stars. Their explosion properties are determined by their progenitor stars' evolutionary histories; however, understanding the progenitor-supernova connection remains a long-standing problem in supernova research. In this research, we compare supernova simulations for four 25 $\rm M_{\odot}$, solar metallicity progenitors with different stellar structures caused by different strength of convective boundary mixing during their last stellar evolution phase, i.e., the Si-burning phase. The expectation is to see the differences in explosions and understand their connection with the progenitor's structure. Our results show four successful 2D explosions, and that these identical ZAMS mass progenitors with different structures lead to significantly different supernova explosions. We find that different masses of the iron core, attributed to differences in the progenitor silicon burning time, due to the different growth rate of the iron core, correlate with the masses of the proto-neutron stars. We also find that the shock crossing the boundary between the iron core and the silicon shell alters the entropy and neutrino heating pattern behind the shock, seeds convection, and shows evidence of a connection with the timing of shock revival. Our further analysis of multi-dimensional processes confirms that convection is essential for the revival of the shock and the successful explosion for these models, and accretion events with stochasticity will alter the neutrino heating rate and modify the explosion energy pattern in these models, in ways that are independent of the stellar structure.

</details>

### [Short-duration flares on T Tauri stars detected with Kiso Tomo-e Gozen at a 1-second cadence](https://arxiv.org/abs/2612.10271)
*Shodai Nezu, Naoto Kobayashi, Yuu Niino et al.* · `astro-ph.SR` · arXiv:2612.10271v1 · relevance 0.07

- **In one sentence**: Optical white-light flares on young T Tauri stars in the Taurus region, caught with 1-second-cadence Tomo-e Gozen monitoring, are used to test the duration-energy scaling and compare decay times with flares on M-dwarf main-sequence stars.
- **In plain words**: Young stars still forming in the Taurus cloud throw off sudden bursts of light and X-rays, called flares. This paper watched more than 200 of these young stars with a wide-field camera taking one image per second, which let the team see the short flares that slower observations would blur or miss. They found seven flares, lasting from about 40 seconds to about 17 minutes, with energies roughly 100 million to 10 billion times smaller than the X-ray flares that X-ray surveys usually catch.
- **Why it matters**: Flares on young stars can affect the environment where planets form, so knowing how long and how energetic they are matters. The paper suggests that these flares last longer than similar flares on older M-type stars, which may point to larger, more complex magnetic loops, but the text offers this only as a possible explanation.
- **Background needed**: - T Tauri stars: young, low-mass stars still contracting and forming, typically a few million years old.
- Taurus: a nearby star-forming cloud where many such stars are found.
- Flare: a sudden, short burst of brightness caused by magnetic energy being released on a star's surface.
- White-light flare: a flare seen in visible light, which can be detected at lower energies than X-ray surveys can reach.
- Cadence: how often the camera takes an image; 1 second lets short flares be resolved.
- FWHM duration: the full width of the flare at half its peak brightness, a standard way to state how long it lasts.
- Erg: a unit of energy; 10^32 to 10^34 erg is small on stellar scales.
- Duration-energy scaling (tau proportional to E^1/3): a predicted relation in which more energetic flares last longer, in a specific power-law form.
- M-type main-sequence stars: small, cool, long-lived stars like red dwarfs, used here as a comparison group. · level: research-level

<details><summary>Original abstract</summary>

T Tauri stars (TTSs) exhibit more intense X-ray flares than main-sequence stars, driven by their strong magnetic activity. While X-ray surveys are primarily biased toward energetic events, optical observations of white-light flares (WLFs) are capable of detecting flares with bolometric energies of $E_{\text{flare}} \lesssim 10^{36}$ erg. Here, we conducted 1-s cadence monitoring observations of over 200 TTSs toward the Taurus star-forming region using the wide-field Tomo-e Gozen camera on the 1.05 m Kiso Schmidt Telescope. The 1-s cadence enabled us to resolve the temporal structure of short-duration flares and precisely measure their energies. We detected seven flares with FWHM durations of $40$--$10^3$ s and energies of $E_{\text{flare}} \sim 10^{32}$--$10^{34}$ erg. These flares, combined with previous optical flare observations, reveal a trend consistent with the theoretical duration-energy scaling $\tau \propto E^{1/3}$. Furthermore, compared with flares on M-type main-sequence stars of similar energies, TTS flares exhibit comparable rise times but systematically longer decay times by a factor of $\sim 2$. This difference might reflect sustained heating supplied by magnetic loops that are larger and more complex than those of main-sequence stars.

</details>

## Chemical physics

### [Helium-silicate miscibility in super-Earths and sub-Neptunes](https://arxiv.org/abs/2612.09506)
*Akash Gupta, Jie Deng* · `astro-ph.EP` · arXiv:2612.09506v1 · relevance 0.10

- **In one sentence**: Two-phase coexistence simulations, using a machine-learning potential trained on r2SCAN density functional theory, find that helium and silicate melt become fully miscible at high temperature, with a miscibility gap that reopens under compression at 2000-10,000 K and 0.1-140 GPa.
- **In plain words**: Small planets like sub-Neptunes often have thick hydrogen-helium atmospheres sitting on top of molten rock. This study asks how much helium can dissolve into that hot rock, a question previous work had only answered at much lower temperatures. The simulations show helium mixes completely with the melt at high temperature, and that squeezing the system can make the two separate again.
- **Why it matters**: If magma oceans can take up helium without a limit, this could change how a planet's atmospheric helium-to-hydrogen ratio evolves as it cools, which may be observable. The text presents these as possibilities that depend on the simulations and on assumptions about young planets, so the planetary implications are not yet established.
- **Background needed**: - Sub-Neptunes and super-Earths: planets between Earth and Neptune in size, often with hydrogen-helium envelopes.
- Magma ocean: a layer of molten rock between the planet's atmosphere and solid mantle.
- Miscibility: whether two substances mix into one phase; a miscibility gap means they separate into two layers.
- Solubility: how much of one substance can dissolve in another.
- Two-phase coexistence simulation: a computer model that places two phases side by side and checks whether they stay separate or mix.
- Machine-learning interatomic potential: a fast learned approximation of the forces between atoms, trained on quantum calculations (here r2SCAN density functional theory).
- Enthalpy and entropy: energy-like and disorder-like quantities that together decide whether mixing is favored at a given temperature.
- GPa: gigapascal, a unit of pressure (about 10,000 times atmospheric pressure at Earth's surface).
- Exsolution: the release of a dissolved gas as conditions change. · level: research-level

<details><summary>Original abstract</summary>

Sub-Neptunes and super-Earths are thought to form with primordial hydrogen-helium envelopes above silicate magma oceans. Helium, about a quarter of such an envelope's mass, is usually treated as weakly soluble, yet its solubility is known only far below the temperatures of their mantle-envelope boundaries. We perform two-phase coexistence simulations of fluid helium and silicate melt across 2000-10,000 K and 0.1-140 GPa, using a machine-learning inter-atomic potential trained on r$^2$SCAN density functional theory. Although helium is a noble gas, we find that it becomes completely miscible with the melt at high temperature, and compression can restore phase separation. The fitted pressure at which a miscibility gap opens rises from approximately 2 GPa at 7,000 K to 40 GPa at 10,000 K, opposite to the reported pressure dependence of hydrogen-silicate miscibility. Below this miscibility temperature, helium dissolves at a cost in enthalpy that entropy overcomes with heating, so its solubility rises steeply and, even at 6000 K, reaches up to an order of magnitude more than planetary evolution models assume today. The mantle-envelope boundaries of young planets may start in the one-phase regime, so magma oceans could dissolve helium without a thermodynamic limit. Both hydrogen and helium may then be completely miscible with magma oceans. If so, helium might exsolve first and hydrogen later as a planet cools. Even without atmospheric loss, this may cause the atmosphere's hydrogen-to-helium ratio to first fall and then rise over time. The abundance of chemically inert helium may thus have observable imprints of such atmosphere-interior interactions.

</details>

### [Exploring Ketohydroperoxide Reactions with a Hessian-Aware Reactive Potential](https://arxiv.org/abs/2612.11393)
*Bowen Li, Xinyu Lu, Sixuan Mi et al.* · `physics.chem-ph` · arXiv:2612.11393v1 · relevance 0.10

- **In one sentence**: The paper introduces HARP, a machine-learned reactive potential trained on reference curvature (Hessian) data, and uses it with DFT validation to map 349 reaction pathways for 3-hydroperoxypropanal, a ketohydroperoxide.
- **In plain words**: Chemists want to know which chemical reactions a molecule can undergo, and how fast, but checking every possible route with detailed quantum calculations is very slow. This paper describes a faster computer model, HARP, that estimates the shape of the energy landscape around reactions, and uses it to screen many candidate routes for one molecule. The team reports finding 291 saddle points (the energy 'mountain passes' that reactions must cross), 80 of which were not in earlier catalogues.
- **Why it matters**: Reaction barriers set how fast combustion and atmospheric chemistry proceed, so missing pathways or misjudging barriers can lead to wrong kinetic predictions. The text reports that minimum barriers can mispredict rates at 800 K, which suggests that screening many saddle points matters; its broader relevance beyond this molecule is not established by the text.
- **Background needed**: - Potential energy surface: a map of how a molecule's energy changes with its atomic arrangement; reactions move along it.
- Saddle point / transition state: the highest-energy point along the lowest route between two molecular forms; its energy sets the barrier.
- Hessian: the matrix of second derivatives of energy, describing the local curvature of the surface; used to locate and characterize saddle points.
- DFT (density functional theory) and CCSD(T): quantum-chemistry methods of differing cost and accuracy; CCSD(T) is generally considered more accurate but more expensive.
- Machine-learned potential: a fitted model that predicts energies and forces faster than direct quantum calculation.
- Ketohydroperoxides: oxygen-containing molecules formed during low-temperature fuel oxidation.
- Free energy and rate: at high temperature, entropy can change which pathway dominates, not just the lowest barrier. · level: research-level

<details><summary>Original abstract</summary>

Exhaustive pathway searches across competing mechanisms and conformations require extensive density functional theory (DFT) force and Hessian calculations. Trained on reference curvature, our Hessian-aware reactive potential (HARP) computes $\sim$0.1 s analytic Hessians and screens candidates in one-twentieth of DFT validation time. For 3-hydroperoxypropanal, HARP cuts transition state Hessian error from 8.30 to 2.64 kcal mol$^{-1}$ $\text{\AA}^{-2}$ over force training, converges DFT guesses in a median of five steps, and with three search algorithms and singlet DFT maps 349 pathways across 73 families. The 291 saddle points include 80 uncatalogued structures, lowering reported barriers up to 16.7 kcal mol$^{-1}$, and directly reach 17 multistep YARP products. Noncovalent hydroperoxy interactions govern the lowest barriers. In decarbonylation, lone pair assistance favors direct aldehydic hydrogen transfer over covalent relay by 6-8 kcal mol$^{-1}$ across DFT and CCSD(T), an advantage erased by rotating the group via lost interfragment interaction rather than intrafragment reorganization. In epoxidation, an intact hydroperoxy group undercuts the reported barrier by 5.1 kcal mol$^{-1}$ through intramolecular hydrogen bonding. At 800 K, minimum barriers mispredict kinetics, as parallel saddle points boost rates up to 5.25-fold and thermal free energies override the lowest barrier in 15 of 47 families with multiple saddle points.

</details>

## Materials science

### [Low-Temperature Synthesis of Graphene-Confined Two-Dimensional Metal Iodides](https://arxiv.org/abs/2612.09210)
*Viera Sk\'akalov\'a, Thuy An Bui, Peter Kotrusz et al.* · `cond-mat.mtrl-sci` · arXiv:2612.09210v1 · relevance 0.12

- **In one sentence**: The paper reports a low-temperature wet-chemical method (SinGO) that grows eight 2D metal iodides (mono-, di- and triiodides) sandwiched between graphene layers during graphene oxide reduction, characterized by STEM, EELS and XAS.
- **In plain words**: Many two-dimensional materials, which are single-layer-thin crystals, are hard to make by the usual peeling or surface-growth methods. This paper describes a gentle, liquid-based process that forms thin metal iodide layers directly between sheets of graphene while graphene oxide is being reduced. The authors made eight such compounds by changing the metal salt they started with and used microscopy and X-ray spectroscopy to identify their structures.
- **Why it matters**: The text presents a new route to making hard-to-access 2D compounds, including some predicted in theory, and suggests the approach could extend to other materials. Its broader usefulness is not yet demonstrated in the text, so the significance should be judged once applications or follow-up work appear.
- **Background needed**: - Two-dimensional (2D) materials: crystals only one or a few atomic layers thick, with properties that differ from bulk material.
- Graphene oxide: a chemically modified form of graphene; reducing it restores a graphene-like sheet structure.
- Metal iodide: a compound of a metal with iodine; "mono-", "di-" and "tri-" refer to the iodine-to-metal ratio.
- Confinement: the compound is trapped between graphene layers, which may protect it.
- Electron microscopy (STEM) and electron energy-loss spectroscopy (EELS): imaging and chemical analysis at the atomic scale.
- X-ray absorption spectroscopy (XAS): a method for probing the local chemical environment and oxidation state of an element. · level: research-level

<details><summary>Original abstract</summary>

Two-dimensional (2D) materials are commonly obtained by exfoliation or epitaxial growth, leaving many theoretically predicted compounds difficult to access experimentally. Here, we demonstrate synthesis in graphene oxide (SinGO), a low-temperature wet-chemical approach that produces 2D metal iodides directly between graphene layers during the reduction of graphene oxide. By varying the metal salt precursor, we synthesize eight graphene-confined metal iodides comprising monoiodides, diiodides, and triiodides. Atomic-resolution scanning transmission electron microscopy establishes their distinct crystal structures, complemented by electron energy-loss spectroscopy and X-ray absorption spectroscopy for chemical characterization. By combining material synthesis and encapsulation in a single process, SinGO provides a versatile route to graphene-confined 2D metal iodides, with potential applicability to other material systems.

</details>

### [Correlated Excited States of Solid-State Spin Defects from Quantum Defect Embedding Theory with a Semistochastic Heat-Bath Configuration Interaction Solver](https://arxiv.org/abs/2612.10118)
*Shimin Zhang, Dong-Rong Wu, Haejung Koh et al.* · `cond-mat.str-el` · arXiv:2612.10118v1 · relevance 0.11

- **In one sentence**: This paper applies semistochastic heat-bath configuration interaction as a high-accuracy impurity solver within quantum defect embedding theory to compare active-space construction strategies and compute excited states of the NV⁻ and SiV⁰ spin defects in diamond.
- **In plain words**: The paper looks at tiny defects in diamond crystals, such as a nitrogen next to a missing carbon atom, that can hold quantum bits of information. Predicting their excited energy levels from first principles is hard because the electrons near the defect interact strongly and the surrounding crystal also reshapes those interactions. The authors use a more accurate calculation method on a small region around the defect and report which ways of choosing that region give reliable energy results.
- **Why it matters**: Accurate excited-state energies for these defects matter for quantum sensing and quantum information devices built from them, so better computational tools could help guide design. The text reports that some simple ways of choosing the active region converge to a wrong answer, while a hierarchical scheme gives a clearer separation and a physical rule for the cutoff; its broader impact beyond these two test cases is not established in the text.
- **Background needed**: - Spin defects: atomic-scale imperfections in a crystal whose electron spin can be read and controlled, used as quantum sensors and qubits.
- NV⁻ and SiV⁰ centers: specific defects in diamond (nitrogen-vacancy and silicon-vacancy), used here as test cases.
- Excited states: higher energy arrangements of a system's electrons; the energy gap between them determines optical behavior.
- Zero-phonon line (ZPL): the sharp optical emission or absorption line at a specific energy, with no energy lost to lattice vibrations.
- Jahn-Teller distortion: a slight deformation of a molecule or defect that lowers its energy when its electron arrangement is degenerate.
- Configuration interaction: a method that mixes many possible electron arrangements to capture strong electron correlation; semistochastic heat-bath variant selects important arrangements efficiently.
- Embedding: treating a small region accurately while approximating the surrounding host material more cheaply (here via GW, a screening approximation).
- Active space: the set of orbitals (electron-holding states) treated with the accurate method. · level: research-level

<details><summary>Original abstract</summary>

Predicting excited states of solid-state spin defects from first principles requires balancing strong local electron correlation with the dynamical dielectric screening of the host crystal, a major challenge for electronic-structure methods. Quantum defect embedding theory (QDET) addresses this by combining correlated wavefunction methods on a defect-centered active space with a GW description of the host crystal, but the systematic convergence of QDET excited states with respect to active-space construction has remained challenging due to its computational cost. We employ semistochastic heat-bath configuration interaction (SHCI) as an efficient impurity solver for QDET, achieving near-full configuration interaction accuracy for active spaces far larger than previously accessible. This enables a systematic comparison of construction strategies beyond conventional energy-based criteria, complemented by wavefunction overlap as a diagnostic for state correspondence and many-body wavefunction convergence. Using the NV$^{-}$ and SiV$^{0}$ centers in diamond as testbeds, we find that within the range of finite active-space sizes tested, localization-only schemes can converge to an incorrect excitation-energy limit by omitting energetically relevant valence bands. Energy-window-based and hierarchical localization-valence-band strategies both recover the correct limit, but the hierarchical scheme yields a cleaner separation between defect-localized and delocalized host states and provides a physically motivated criterion for choosing the localization truncation point. Finally, by incorporating Jahn-Teller distortion of the $^{3}E_u$ excited state, we compare absorption- and emission-based estimates of the zero-phonon line and our SHCI-QDET results are consistent with its assignment to the $^{3}E_u \to {}^{3}A_{2g}$ transition.

</details>

## Soft matter and polymers

### [A Subcritical Flow Instability in Planar Extension of Polymer Melts](https://arxiv.org/abs/2612.08473)
*Charles T. Drucker, Oceana Alessandro, Joseph D. Peterson* · `cond-mat.soft` · arXiv:2612.08473v1 · relevance 0.11

- **In one sentence**: Numerical predictions from the Rolie-Poly model for 2D planar extensional flows of monodisperse entangled polymer melts, showing linear stability with transient amplification and a subcritical, nonlinear instability for large perturbations in fast, entangled flows.
- **In plain words**: This paper looks at how a thick, tangled polymer melt (molten plastic) behaves when it is stretched in two dimensions. Using a computer model of the melt, the authors find that small disturbances in the flow are not expected to grow over time in the linear sense, though they can temporarily get larger. Large disturbances in fast, strongly entangled flows can instead trigger an instability, and the flow then stretches the material by shearing in alternating directions along disordered slip planes that form and dissolve as the flow runs.</plain>
<parameter name="why">Flow instabilities in polymer processing can affect product quality, so understanding when they arise matters for manufacturing. The text does not say how the predictions compare with experiments, so their practical reach is not established here.</why>
<parameter name="background">- Polymer melt: a molten plastic made of very long chain molecules that tangle with one another (entanglement).
- Planar extension: stretching a material along one direction while it is constrained in a second, within a flat plane.
- Linear stability: whether tiny disturbances die out or grow; "transient amplification" means they can grow briefly before decaying.
- Subcritical instability: the flow can become unstable only when the disturbance is large enough to push it over a threshold, even though small disturbances are harmless.
- Rolie-Poly model: a simplified mathematical model of entangled polymer dynamics used for the calculations.
- Monodisperse: all polymer chains have the same length.
- Slip planes: thin layers in which the material slides past itself; here they are transient and microscopic in size.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We present predictions for 2D planar extensional flows of monodisperse entangled polymer melts based on calculations of the Rolie-Poly model. Linear asymptotic stability is guaranteed in all cases, but transient amplification of small perturbations can be significant. For sufficiently large perturbations in fast and entangled flows, nonlinear interactions trigger a subcritical instability. The unstable flow achieves planar extension via shearing in alternating directions along disordered microscopic (stress diffusion length) slip planes that are transiently created and destroyed by the flow.

</details>

### [Coordination-locked entanglement for wave attenuation and impact resistance](https://arxiv.org/abs/2612.11429)
*Yuchen Lu, Yimou Fu, Jiahao Wang et al.* · `cond-mat.soft` · arXiv:2612.11429v1 · relevance 0.09

- **In one sentence**: A hydrogel whose polymer entanglements are locked in place by a high density of coordination bonds shows pseudoelastic recovery, a loss factor above 0.5 over 10^1 to 10^13 Hz, and resistance to penetration under drop-weight and projectile impact.
- **In plain words**: Soft materials that absorb shocks and vibrations are useful for protection, but they often get permanently damaged when hit repeatedly. This paper describes a water-filled polymer gel in which the tangled polymer chains are held in place by many coordination bonds, which are reversible links between metal-like centers and the chains. The authors report that this design absorbs vibrational energy over a very wide range of frequencies, springs back after being deformed, and keeps its protective performance across repeated impacts.
- **Why it matters**: The paper targets a known trade-off: materials that dissipate energy well tend to degrade under repeated loads, and the work claims to reduce that trade-off. Its relevance to real protective gear or other applications is not established by the text, which reports material-level tests only.
- **Background needed**: - Polymer networks: long chains linked into a mesh; hydrogels are such networks swollen with water.
- Entanglement: chains physically tangled with one another, acting like temporary crosslinks that let them slide when stressed.
- Coordination bonds: reversible bonds between a metal ion and ligands on the chains, which can break and reform.
- Loss factor (tan δ): the ratio of energy lost as heat to energy stored elastically in a material under oscillation; higher means more damping.
- Pseudoelasticity: a material that deforms a lot but returns to its original shape without permanent yielding.
- Drop-weight and projectile tests: standard ways to measure how a material resists penetration or absorbs impact. · level: research-level

<details><summary>Original abstract</summary>

Impact protection requires soft materials that attenuate mechanical waves over a broad frequency range while maintaining protective performance under localized and repeated loading. In polymer networks, the molecular motions that dissipate energy can promote irreversible deformation and cyclic degradation, whereas constraints that preserve network integrity often limit these motions. Reconciling broadband dissipation with mechanical resilience remains a central challenge. Here we demonstrate that locking polymer-chain entanglements with a high density of coordination bonds fundamentally reshapes this trade-off. Dense coordination bonds confine entangled chains, restrict solvent mobility and amplify interchain friction. Locked entanglements suppress irreversible flow and chain pull-out, delocalize stress and enable recoil upon unloading. The resulting pseudoelastic hydrogel eliminates plastic yielding while exhibiting enhanced dynamic energy dissipation. Its loss factor, $\tan\delta$, remains above 0.5 from $10^{1}$ to $10^{13}$ Hz and reaches a maximum value exceeding 3. It combines broadband damping with resistance to penetration under both drop-weight and high-velocity projectile impacts. The hydrogel is also highly resilient, showing substantial shape recovery after deformation and retaining nearly unchanged protective performance during repeated impacts. This work opens a new avenue for designing high-performance soft materials for impact protection.

</details>

## AI for chemistry and materials

### [Ensemble-IF: Ensemble-IF: Towards Protein Design for Target Conformational Populations](https://arxiv.org/abs/2612.08313)
*Patrick Soga, Camille L. Bilodeau, Jundong Li* · `cs.LG` · arXiv:2612.08313v1 · relevance 0.24

- **In one sentence**: Ensemble-IF pairs pretrained inverse folding models with machine-learned conformational ensemble generation to design protein sequences that target specific equilibrium populations of conformational states, validated with molecular dynamics on events from reference trajectories.
- **In plain words**: Proteins can fold into several shapes, and in real use it matters not just which shapes are possible but how often each one occurs. This paper describes a computer method that proposes amino acid sequences intended to make a protein spend a chosen fraction of its time in each shape. The authors report that, in simulation checks, their designs cut the error in the target fractions by over 90% compared with baselines, while keeping the protein structurally sound.
- **Why it matters**: Controlling how often a protein adopts each shape could matter for designing antibodies and GPCR-targeting molecules, where function depends on the balance of states. The text does not show how well the designs hold up experimentally, so the value is still to be tested.
- **Background needed**: - Inverse folding: software that proposes amino acid sequences likely to fold into a given 3D structure.
- Conformational ensemble: the set of shapes a flexible protein can take, weighted by how often each occurs.
- Equilibrium population: the fraction of time a protein spends in each state.
- Molecular dynamics (MD): computer simulation of how atoms move over time, used here to check designs.
- GPCR: a family of membrane proteins that many drugs target.
- Target-band distance error: how far the simulated population falls from the desired range, as defined by the authors. · level: research-level
- Matched keywords: molecular, protein

<details><summary>Original abstract</summary>

Designing amino acid sequences that adopt one or more target conformations is an important problem in protein engineering, with applications in antibody and GPCR design. However, many use cases require controlling not only which conformational states are accessible, but also their equilibrium populations, a property that existing inverse folding-based design methods leave unconstrained. In this work, we introduce Ensemble-IF, an inverse folding-based pipeline for designing protein sequences that exhibit target equilibrium populations. Ensemble-IF combines pretrained inverse folding models with machine-learned conformational ensemble generation, scoring sequence-structure compatibility across sampled conformations to identify mutations that directionally reshape the conformational landscape. We validate designs with molecular dynamics simulations on events defined from reference trajectories, achieving an over 90% reduction in mean target-band distance error relative to baselines while maintaining structural integrity.

</details>

### [Ensemble-dependent interfacial capacitance of Pt(111) from fixed-charge atomistic simulations](https://arxiv.org/abs/2612.10576)
*Nicolas G. H\"ormann (Fritz-Haber-Institut der Max-Planck-Gesellschaft, Berlin, Germany) et al.* · `cond-mat.mtrl-sci` · arXiv:2612.10576v1 · relevance 0.23

- **In one sentence**: Using fixed-charge molecular dynamics with a machine-learned potential for a Pt(111)-water interface, the authors show that constant-charge inverse capacitance can be negative while the constant-potential capacitance is a positive peak near 48 µF/cm², and that these are thermodynamically consistent because of a nonconvex excess free energy and bimodal charge distribution.
- **In plain words**: The paper looks at how a metal electrode in water stores electric charge when a voltage is applied, a quantity called capacitance. The authors ran simulations where the charge on the metal is fixed, then combined results across different charge settings to recover both the fixed-charge and fixed-voltage responses. They found that the fixed-charge response can look negative, even though the fixed-voltage capacitance is a positive peak of about 48 µF/cm², and they argue these results are still consistent with each other.
- **Why it matters**: Capacitance at electrode-water interfaces matters for batteries, fuel cells and electrocatalysis, and the paper warns that simply inverting a fixed-charge simulation result may not give the fixed-voltage answer, especially in finite simulation cells. The text does not discuss applications or other systems, so its wider significance beyond this one interface is unclear.</why>
<parameter name="background">- Capacitance: how much charge an electrode stores per unit voltage change (here in microfarads per square centimetre).
- Constant-charge vs constant-potential ensembles: simulations that fix the electrode's charge versus fixing its voltage; the two responses are related but not identical.
- Inverse capacitance: the change in electrode voltage per unit charge, which is the reciprocal of capacitance in the fixed-charge case.
- Free energy reweighting: a statistical method for estimating results at charge states that were not directly simulated.
- Machine-learned interatomic potential: a fitted model that predicts atomic forces faster than quantum calculations while approximating them closely.
- Nonconvex free energy and bimodal distribution: the free energy curve has more than one minimum, so the system can favour two different charge states.</background>
<parameter name="difficulty">research-level
- Matched keywords: molecular, interatomic potential

<details><summary>Original abstract</summary>

The differential capacitance describes how an electrode's mean charge responds to the applied potential. Fixed-charge atomistic simulations naturally determine the differential inverse capacitance, the change in mean electrode potential with charge. Here, we obtain both responses for a single Pt(111)-water interface from fixed-charge molecular dynamics simulations, using a RAZOR machine-learned interatomic potential. From the same simulation data, we combine information across imposed charge states via free energy reweighting techniques and use the analytical relation between constant-charge and constant-potential partition functions to obtain both responses with the necessary statistical precision. From this analysis, we find negative constant-charge inverse capacitances as opposed to a broad, positive constant-potential capacitance peak of approximately $48~\mu{\rm F\,cm^{-2}}$. As we show, these apparently conflicting responses remain thermodynamically consistent and are tightly connected with a nonconvex excess free energy and bimodal equilibrium charge distribution in the constant-potential ensemble. This comparison demonstrates that taking the reciprocal of the fixed-charge inverse capacitance does not need to yield the constant-potential capacitance, particularly for the finite simulation cells typically studied.

</details>

## Biochemistry

Nothing notable this time.

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

### [A zero-parameter biophysical model outperforms learned protein structural alignments](https://www.biorxiv.org/content/10.64898/2026.12.03.771265v1)
*Boger, R. S.; Doudna, J. A.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.03.771265 v1 · relevance 0.09

- **In one sentence**: A training-free, zero-parameter model built from C-alpha backbone geometry, paired with standard Smith-Waterman alignment, is reported to beat Foldseek's learned 3Di structural alphabet on remote fold retrieval and exact residue alignment, including on divergent CRISPR-Cas nucleases.
- **In plain words**: Protein structure search asks whether a protein's 3D shape matches shapes already stored in large databases, which can reveal distant evolutionary relatives. This paper proposes a simple method that uses no learned parameters: it describes each protein's shape directly from the geometry of its backbone and then uses a standard sequence-alignment algorithm to compare them. The authors report that this approach retrieves remote matches and aligns residues more accurately than Foldseek, a faster tool that relies on a learned structural alphabet, and that it works on multi-domain proteins and complexes too.
- **Why it matters**: Searching the hundreds of millions of predicted protein structures now available is a practical bottleneck, so a fast, interpretable alternative to deep-learning-based tools may be useful for discovery work. The CRISPR-Cas test case suggests possible use in finding distant relatives of gene-editing enzymes, though the text alone does not establish how broadly the gains will hold.
- **Background needed**: - Proteins are chains of amino acids that fold into 3D shapes; shape is often more conserved than sequence, so distant relatives can share shape.
- C-alpha (C-only) backbone geometry means using only the position of one atom per residue to describe the chain's shape.
- Foldseek is a fast structure-search tool that converts 3D structure into a learned "alphabet" (3Di) of letters before comparison.
- Smith-Waterman is a classic, exact algorithm for finding the best local alignment between two sequences.
- Zero-parameter / training-free means the method has no weights fitted to data, unlike deep learning models.
- Remote homologs are proteins that share ancestry but have diverged a lot in sequence and structure.
- CRISPR-Cas13a and related nucleases are enzymes used in gene-editing and diagnostics; RuvC and HNH are their catalytic (active-site) domains. · level: intermediate

<details><summary>Original abstract</summary>

Protein structure search identifies distant homologs with shared biological activities. Across hundreds of millions of predicted structures, fast tools increasingly rely on deep learning to embed proteins or compress 3D folds into discrete structural alphabets. Here we show that a simple, training-free, zero-parameter biophysical model (0p), built directly from local C -only backbone geometry and paired with standard Smith-Waterman alignment, outperforms Foldseek's 3Di in remote fold retrieval and exact residue alignment F1 while prefiltering faster at comparable search speed. 0p extends unchanged to multi-domain proteins and complexes. On deeply divergent CRISPR-Cas nucleases, 0p recovers 22 of 40 ancestral Cas13an pairs among the top five database hits (versus 2 of 40 for exhaustive Foldseek) and improves exact RuvC/HNH active-site alignment accuracy (15 of 30 versus 9 of 30). Free of learned structural parameters, 0p offers an accurate, fast, and interpretable foundation for protein discovery across structural databases.

</details>

### [Conservation of regulatory elements in bacterial genomes](https://www.biorxiv.org/content/10.64898/2026.12.04.771183v1)
*Mikhailova, E. S.; Gelfand, M. S.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.04.771183 v1 · relevance 0.08

- **In one sentence**: The paper tests whether regulatory elements in bacterial intergenic regions can be located by comparing sequence polymorphism within a species, using 3,760 E. coli and 424 B. subtilis genomes, rather than across species as in classic phylogenetic footprinting.
- **In plain words**: Bacteria switch genes on and off using short DNA signals that sit between genes. This study looked at how much those signals vary among many genomes of the same species. It compared the share of variable positions inside known regulatory signals with the share in the surrounding DNA.
- **Why it matters**: The approach offers a way to find regulatory signals using only variation within one species, which the authors say is not what existing cross-species methods are built for. The text does not show how well it performs against other methods, so its practical value is still to be judged.
- **Background needed**: - Intergenic region: the DNA stretch between genes.
- Regulatory elements: short DNA signals that control gene activity, such as binding sites, promoters, non-coding RNAs and terminators.
- Purifying selection: evolutionary pressure that removes harmful mutations, so important sequences change less.
- Polymorphic position: a DNA site where different genomes of the same species carry different letters.
- Phylogenetic footprinting: finding functional DNA by spotting sequences conserved across related species.
- Terminator hairpin: a folded RNA loop, with a stem and loop, that signals transcription to stop. · level: research-level

<details><summary>Original abstract</summary>

Regulation of gene expression involves elements located in intergenic regions: transcription factor binding sites, promoters, non-coding RNAs, and terminators. Purifying selection on intergenic regions has previously been demonstrated, and conserved sequences are used to predict regulatory elements by phylogenetic footprinting and shadowing. These methods, however, are designed for comparisons across species. We therefore examined regulatory elements at the level of within species variation. We compared the fraction of polymorphic positions in regulatory elements with that in flanking regions, in 3,760 Escherichia coli genomes and in 424 Bacillus subtilis genomes. We found greater conservation, relative to flanking regions, for transcription factor binding sites, promoter elements, and non-coding RNAs. Conservation also varied across different parts of regulatory elements, including the hairpin stem, loop, and poly-U tract of terminators and paired and unpaired positions of non-coding RNAs in B. subtilis. Thus, analysis of within-species variation can reveal regulatory elements through differences in sequence conservation between the elements and their surrounding regions.

</details>

## Neuroscience

### [RodeOFlow: integrated behavioural tracking of face and body in head-fixed rodents using optical flow](https://www.biorxiv.org/content/10.64898/2026.12.04.770214v1)
*Bui, L. Q.; Faust, J.; Sunil, A. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.04.770214 v1 · relevance 0.11

- **In one sentence**: RodeOFlow is an open-source Python toolbox that combines pretrained deep-learning keypoint models with region-specific dense optical flow to quantify pupil, eye, whisker, respiration and gait behaviour in head-fixed rodents.
- **In plain words**: Neuroscientists often record brain activity while mice sit still under a microscope, and the small movements of their face and body can distort or explain those recordings. This paper presents a free software toolkit that uses video to measure many of these movements automatically, including pupil size, blinking, whisker movement, breathing (inferred from face motion) and walking pattern. The authors tested it on a mouse model of Huntington's disease, where it picked up walking problems, and on recordings linking whisking to brain activity in the thalamus.
- **Why it matters**: Being able to measure body movements precisely and consistently matters because these movements are tightly linked to neural activity, so errors here can mislead interpretations of brain data. The text reports that the tool also links whisking, breathing and stride together across different states of locomotion, but it does not give the size or accuracy of these effects, so how far the approach generalises beyond the reported datasets is unclear.
- **Background needed**: - Head-fixed rodent: a mouse or rat whose head is clamped in place so it can be imaged or recorded while it runs on a treadmill or sits still.
- Optical flow: a way of estimating how pixels in a video move between frames, giving a motion map rather than tracking single points.
- Keypoints: specific marked body points (for example, eye corners or paw positions) tracked by a trained neural network.
- Pretrained deep learning model: a neural network already trained on other data and reused here without training from scratch.
- Whisking and respiration: rhythmic whisker sweeps and breathing movements that vary with behavioural state and can be linked to brain signals.
- Thalamus: a brain region relaying sensory and motor information to the cortex.
- Gait: the pattern of limb movements during walking, used here as a marker of locomotor health. · level: intermediate

<details><summary>Original abstract</summary>

Orofacial movements and locomotion are closely linked to neural population activity, making their precise measurement essential for interpreting neural signals. Yet integrated tools for resolving their rapid dynamics and coordination across behavioural states remain limited. We present RodeOFlow, an open-source Python toolbox combining pretrained deep learning models with region-specific dense optical flow for automated, high-resolution behavioural quantification in head-fixed rodents. RodeOFlow measures pupil size, eye movements and blinks, quantifies whisking, estimates respiration from associated facial movements, and extracts gait parameters across locomotor speeds. We demonstrate its utility by detecting locomotor deficits in a mouse model of Huntington's disease and by relating whisking phase to thalamic activity in independent datasets. Simultaneous measurements reveal locomotor state-dependent coupling between whisking, respiration and stride. By integrating sparse keypoints with distributed motion signals, RodeOFlow provides a scalable, reproducible framework for quantifying coordinated behaviour across face and body and for interpreting neural population activity.

</details>

### [Accelerating neuron reconstruction toward whole-brain light-microscopy connectomics](https://www.biorxiv.org/content/10.64898/2026.12.03.771193v1)
*Wadduwage, D. N.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.03.771193 v1 · relevance 0.11

- **In one sentence**: The paper speeds up flood-filling networks (FFNs), a neuron-tracing method, for light-microscopy connectomics on the public LICONN expansion-microscopy dataset, reporting accuracy at each modification and a "fast FFN" with mixed 16-bit/32-bit precision that is nearly 5x faster.
- **In plain words**: Mapping the wiring of the brain means tracing each nerve cell's thin branches through huge 3D images, and the best current tracing software is too slow and costly to do this for a whole mouse brain. The authors tried several ways to make that software faster, including using less numerical precision, shrinking the network, and changing its architecture, and checked how accuracy changed each time. Their main result is that a version using lower-precision arithmetic in most layers, with full precision kept at the output, ran nearly five times faster with little loss of accuracy.
- **Why it matters**: Scaled to a whole mouse brain, the authors estimate the compute drops from about 21,000 to about 4,400 GPU-years for large objects, which matters if whole-brain light-microscopy wiring maps are to become practical. The text does not show whether this has been tested at whole-brain scale, so the figure is a projection.
- **Background needed**: - Connectomics: mapping the wiring diagram of neurons, usually by tracing each cell's branches.
- Expansion light microscopy: physically swelling tissue so fine wiring becomes visible on ordinary microscopes.
- LICONN: a light-microscopy connectomics dataset and pipeline that the paper uses as its test case.
- Flood-filling network (FFN): a deep neural network that grows a neuron's trace outward from a seed point, step by step.
- GPU-years: the amount of graphics-processor computing time, expressed as years of one chip running.
- Precision (16-bit vs 32-bit): how many bits a number uses in computation; fewer bits are faster but less exact.
- Distillation: training a smaller network to mimic a larger one.
- Segmentation model: a model that labels which pixels or voxels belong to which object. · level: research-level

<details><summary>Original abstract</summary>

Expansion light microscopy resolves neural wiring on standard optical microscopes, but reconstructing neurons remains expensive. With the flood-filling networks (FFNs) currently demonstrated for light-microscopy-based connectomics (LICONN), it would take over 20,000 GPU-years to trace a whole mouse brain. To address this, we successively accelerated FFN tracing while measuring the accuracy at each modification on the public LICONN dataset. We tested lower-precision FFNs, smaller networks distilled from the original FFN, and a new encoder-decoder FFN architecture that reduces repeated processing. We also fine-tuned a state-of-the-art dense generalist segmentation model originally trained on electron-microscopy datasets. Our results suggest that careful engineering of mixed-precision layers can accelerate the original LICONN-FFN architecture with minimal accuracy penalties. We demonstrate one such "fast FFN" with 16-bit half-precision layers followed by a 32-bit full-precision output head that accelerated the original FFN nearly 5x. We also show that further architectural changes to speed up FFNs come with accuracy penalties, while fine-tuned dense segmentation remains suboptimal compared to most accelerated FFN variants. Scaled to a whole mouse brain, our fast FFN variant would bring the tracing of large objects from about 21,000 to about 4,400 GPU-years, setting the foundation to build faster neural tracers toward whole-brain light-microscopy connectomics in the future.

</details>

## Genetics and genomics

### [Microregional Genetic Networks and Continuity of Sarmatian Communities at the Western Edge of Barbaricum](https://www.biorxiv.org/content/10.64898/2026.12.04.771319v1)
*Csaky, V.; Kulcsar, V.; Szeifert, B. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.04.771319 v1 · relevance 0.08

- **In one sentence**: Whole-genome analysis of 51 individuals from three 3rd–4th century Sarmatian sites and 5th-century Hunnic-period burials in the Pest Plain (Carpathian Basin), examining genetic origins, identity-by-descent sharing networks, and continuity between the two periods.
- **In plain words**: This study looks at ancient DNA from people buried in the Pest Plain, a lowland region in present-day Hungary, during the Sarmatian period (roughly the 3rd–4th centuries) and the Hunnic period (the 5th century). The researchers sequenced whole genomes from 51 individuals to ask where these communities came from, how closely their members were related, and whether the earlier population carried on into the later one. The reported findings are that the Sarmatian groups were fairly uniform and closely related to other Sarmatian groups nearby, while the 5th-century individuals were more mixed, with some sharing ancestry with the earlier local population.
- **Why it matters**: It offers a detailed, local-scale view of how migration and local continuity may have interacted during a turbulent period in Central Europe, which the authors suggest can complement broader studies that rely on sparser sampling. The text does not show how far these local patterns hold for the wider region, so the wider significance remains for future work to establish.
- **Background needed**: - Sarmatians: Iron Age nomadic or semi-nomadic peoples from the Eurasian steppe who settled parts of the Carpathian Basin.
- Barbaricum: Roman-era term for lands beyond the Roman frontier in Central and Northern Europe.
- Hunnic period: the 5th century, when the Huns' power in the region brought new population movements.
- Whole genome: the full set of an organism's DNA, which allows detailed comparisons between people.
- Identity-by-descent (IBD) sharing: segments of DNA inherited from a shared recent ancestor, used to detect close family or community ties.
- Ancestry components: statistical mixtures of genetic profiles linked to ancient source populations (e.g., local Iron Age European, steppe, Inner Asian).
- Non-standard burial: graves that differ from typical local burial customs, here tested genetically against regular graves. · level: research-level

<details><summary>Original abstract</summary>

Background: This study presents an archaeogenetic investigation of 3rd-4th century Sarmatian and 5th century Hunnic-period communities from the Pest Plain region of the Central European Carpathian Basin. The aim of our research is to explore the origin, genetic structure, interaction networks, and continuity into the Hunnic period of communities from three sampled Sarmatian sites, based on the analyses of 51 whole genomes. Results: Our results show that the Pest Plain Sarmatian groups were genetically relatively homogeneous and closely related to previously described Sarmatian populations of the Great Hungarian Plain. Their gene pool consisted primarily of local Iron Age European and steppe Sarmatian-related components. Identity-by-descent haplotype sharing analyses revealed close biological connections between the investigated sites, indicating intensive microregional interaction networks. In contrast, the genetic composition of the 5th-century individuals displaying Hunnic-period characteristics was more heterogeneous: alongside individuals with local Sarmatian ancestry, we identified persons with Inner Asian, Near Eastern, and Northern European affinities. Several Hunnic-period individuals showed genetic continuity with the studied earlier Sarmatian population, suggesting that local communities persisted into the Hunnic period, along with the new genetic influxes. We find genetic evidence that people, buried in a non-standard manner, belonged to the same biological community as those resting in regular graves. Conclusion: This microregional study demonstrates the importance of fine-scale research and highlights how it can complement large-scale studies based on sparse sampling.

</details>

### [Single-cell transcriptomics of stem cell-derived human neurons reveals critical developmental timepoints for brain diseases](https://www.biorxiv.org/content/10.64898/2026.12.03.765567v1)
*Assaf, N.; Sundaresh, A.; Lampela, R. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.03.765567 v1 · relevance 0.08

- **In one sentence**: A systematic benchmark of 2D and 3D stem cell-derived cortical and midbrain neurons against fetal brain cells, using a single-cell transcriptomic atlas of 2.90 million cells, with partitioned heritability analysis of 29 brain-related traits to locate developmental stages where genetic risk acts.
- **In plain words**: Scientists grow human brain-like nerve cells in dishes from reprogrammed stem cells, and these cells are often used to study genetic risk for brain disorders. This study compared many such dish-grown cells, in flat (2D) and three-dimensional (3D) cultures, against real cells from fetal brains, by measuring the activity of individual cells across about 2.9 million of them. They found the dish cells most resemble first-trimester fetal brain cells, and that genetic risk signals for 29 brain-related traits show up in dish-grown neurons about as they do in real neurons.
- **Why it matters**: Choosing the right model cell and the right developmental stage matters for whether lab studies of brain disease are meaningful. The work suggests that the stage at which a model is examined can change which genetic risks appear, which could guide future experimental design, though the text does not show how directly this translates to clinical findings.
- **Background needed**: - Induced pluripotent stem cells (iPSCs): adult cells reprogrammed to an early, flexible state, then coaxed into specific cell types such as neurons.
- 2D vs 3D cultures: neurons grown on flat dishes versus in clustered, tissue-like structures.
- Single-cell transcriptomics: measuring which genes each individual cell is actively using, to classify cell types and states.
- Developmental trajectory: the sequence of cell states a cell passes through as it matures.
- Heritability partitioning: a statistical method that asks how much genetic variation linked to a trait concentrates in particular cell types or stages, drawn from large genetic association studies.
- Post-mitotic neurons: mature neurons that no longer divide. · level: research-level

<details><summary>Original abstract</summary>

Neurons derived from induced pluripotent stem cells (iPSCs) are widely used to study genetic risk factors of brain disorders. However, protocols to differentiate them vary considerably, and it is not known which cell types and developmental stages of these models best capture the genetic risk of a particular trait. We performed a systematic benchmarking of cortical and midbrain neurons cultured in 2D and 3D against primary neurons from the fetal brain by constructing a transcriptomic atlas of 2.90 million uniformly processed single cells. The in vitro-derived cell types recapitulated fetal developmental trajectories and were most similar to the first-trimester fetal brain irrespective of 2D or 3D origin. No significant difference in transcriptomic fidelity was detected among age-matched cultures. Heritability partitioning of 29 common brain-related traits across the cell types in the atlas revealed comparable enrichment of genetic risk in neuronal cells in vitro and in vivo, with post-mitotic excitatory and inhibitory neurons in both 2D and 3D capturing most signal overall. By resolving heritability across the developmental trajectories of the cells, we identified specific timepoints and cellular states across multiple in vitro differentiation systems where genetic risk of brain disorders is most likely to have an effect. Together, these results highlight that the genetic risk of brain disorders is dynamic and context-specific and confirm the ability of both 2D and 3D differentiation systems to produce these dynamic cellular states.

</details>

## Cell and molecular biology

### [Physiological lipid peroxidation drives epidermal differentiation and links cornification to ferroptosis](https://www.biorxiv.org/content/10.64898/2026.12.03.770520v1)
*Kuprasertkul, N.; Chen, C.; Magahis, C. T. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.03.770520 v1 · relevance 0.10

- **In one sentence**: In human epidermis and keratinocyte models, GPX4 inhibition (and lipoxygenase inhibition) shifts lipid peroxidation, lipid composition and ER calcium handling in ways that promote differentiation and cornification, suggesting cornification may be a physiological form of ferroptosis.
- **In plain words**: Skin's outer layer is made of cells that keep maturing until they die and harden into a waterproof barrier, a process called cornification. This paper asks whether a chemical damage process usually linked to a harmful form of cell death, lipid peroxidation (fats in cell membranes being oxidized), also helps skin cells mature. The authors report that blocking GPX4, an enzyme that normally neutralizes these oxidized fats, pushed skin cells toward differentiation and changed their fats and calcium signaling.
- **Why it matters**: It proposes a new link between a known cell-death pathway, ferroptosis, and normal tissue development, which could matter for skin disease and for how cell death is understood more broadly. The text presents this as a proposal and conceptual framework; how far the link holds beyond the reported models is not established by the abstract alone.
- **Background needed**: - Ferroptosis: a form of regulated cell death driven by iron and oxidized fats (lipid peroxidation).
- GPX4: an enzyme that protects cells by neutralizing oxidized lipids; blocking it tends to trigger ferroptosis.
- Lipid peroxidation: damage to fats in cell membranes by oxygen-derived reactive molecules.
- Cornification: the final step of skin cell maturation, where cells die and become a protective, water-resistant layer.
- Keratinocytes: the main cells of the epidermis (outer skin).
- Ceramides and hexosylceramides: fat molecules that help build the skin barrier.
- Endoplasmic reticulum (ER): a cell compartment that folds proteins and stores calcium; the unfolded protein response is a stress signal from it.
- Organotypic epidermis: a lab-grown model of skin tissue. · level: research-level

<details><summary>Original abstract</summary>

Ferroptosis is an evolutionarily conserved form of regulated cell death driven by iron-dependent lipid peroxidation, yet its contribution to normal tissue physiology remains incompletely understood. Epidermal differentiation culminates in cornification, a specialized form of non-apoptotic cell death essential for skin barrier formation. Here, we identify lipid peroxidation as a physiological regulator of epidermal differentiation and uncover mechanistic links between cornification and ferroptosis. Analysis of normal human epidermis revealed a progressive shift toward a pro-peroxidative state during keratinocyte differentiation. Pharmacological inhibition of glutathione peroxidase 4 (GPX4) induced transcriptional programs associated with cornification and remodeled the keratinocyte lipidome, increasing barrier-associated ceramides and hexosylceramides. Conversely, lipoxygenase inhibition attenuated differentiation-associated gene expression. Mechanistically, GPX4 inhibition induced endoplasmic reticulum (ER) lipid peroxidation, activation of the unfolded protein response, and release of ER calcium stores, with calcium mobilization prevented by the lipid radical-trapping antioxidant liproxstatin-1. In vivo, epidermal deletion of Gpx4 induced cornification-associated gene expression and hyperkeratosis, while topical GPX4 inhibition promoted epidermal differentiation. In human organotypic epidermis, GPX4 inhibition induced premature cornification and dyskeratosis, phenotypes reversed by ferrostatin-1. Collectively, these findings reveal a physiological role for lipid peroxidation in coordinating epidermal differentiation, lipid remodeling, and calcium signaling. We propose that epidermal cornification may represent a physiological form of ferroptotic cell death, whereby the epidermis harnesses potentially lethal lipid oxidation to generate a functional tissue barrier. These findings establish a conceptual framework for investigating lipid peroxidation as a regulator of epithelial cell fate and a potential therapeutic target in skin disease.

</details>

### [Volume EM imaging across tissue, cellular, and sub-cellular scales reveals differences in lamellar body ultrastructure between normal and neoplastic mouse lung](https://www.biorxiv.org/content/10.64898/2026.12.01.770292v1)
*Mikolaj, M. R.; Dell, C.; Harned, A. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.01.770292 v1 · relevance 0.09

- **In one sentence**: Multiscale electron microscopy (array tomography, FIB-SEM and electron tomography) of a single sample preparation compares lamellar body ultrastructure in healthy and tumor-bearing mouse lung alveolar type II cells.
- **In plain words**: Lungs make a substance called surfactant, which keeps the tiny air sacs from collapsing, and they store it in small compartments called lamellar bodies. This study used several kinds of electron microscopy to look at these compartments in healthy mouse lungs and in lungs with tumors, from whole-tissue views down to fine membrane details. The authors report differences in how the compartments look and how they mature in cells near lung tumors.
- **Why it matters**: The work moves beyond picking single representative electron microscope images by counting and measuring organelles across many cells and in 3D. It may help explain how lung tumors change surfactant-producing cells, though the abstract does not establish what those changes mean for disease.
- **Background needed**: Alveolar type II (AT2) cells are the lung cells that make and store surfactant. Lamellar bodies are lysosome-related storage organelles inside these cells, and they release surfactant when needed. Electron microscopy uses beams of electrons to image very small structures; scanning EM images block faces, and tomography or FIB-SEM (a focused ion beam that shaves thin slices while a scanning electron beam images each new surface) rebuilds them in 3D. Segmentation means tracing and labeling individual structures in those images so they can be measured. Array tomography cuts serial sections and images them to cover large areas. · level: research-level

<details><summary>Original abstract</summary>

Lamellar bodies (LBs) are specialized lysosome-related organelles that store and secrete pulmonary surfactant in lung alveoli, yet their ultrastructural organization across tissue, cellular, and sub-cellular scales remains incompletely defined. Here, we integrate multiscale electron microscopy to characterize LBs in healthy and neoplastic mouse lung prepared using a single sample preparation protocol. Large-area 2D SEM array tomography (AT) enabled per-cell quantification and comparisons of LB abundance, size, and shape. 3D imaging of healthy and tumor alveolar type II (AT2) cells by focused ion beam scanning electron microscopy (FIB-SEM) followed by segmentation of LBs and LB precursors permitted organelle classification, 3D morphometrics, and intracellular distribution. Electron tomography further resolved membrane architectures and individual LB contacts. These complementary studies thus link tissue-scale remodeling to cell-level changes in morphology to organellar membrane organization in LBs; together, they reveal intriguing alterations in LBs and LB maturation in AT2 cells associated with lung tumors. This multiscale framework and quantitative analysis of LB ultrastructure reveal insights beyond 'representative EM images' and lays the foundation for a generalizable approach for studying membrane-rich organelles in situ.

</details>

## Immunology and microbiology

### [CCL3 Therapy Boosts Immunotherapy Efficacy Against Glioma through Increased Systemic T-cell Numbers](https://www.biorxiv.org/content/10.64898/2026.12.04.771430v1)
*Hotchkiss, K. M.; Cho, E.; Janampalli, M. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.04.771430 v1 · relevance 0.10

- **In one sentence**: In mouse orthotopic glioma models, CCL3 chemokine given alongside dendritic cell vaccination, anti-PD-1, or a 4-1BB agonist improved survival and increased T-cell numbers in blood and brain, with the CCL3-CCR5 axis driving vaccine migration to lymph nodes.
- **In plain words**: Glioblastoma is an aggressive brain cancer that rarely responds to immune-based treatments. This preclinical study tested whether a signaling protein called CCL3 can act as a helper that makes other immunotherapies work better in mice with brain tumors. CCL3 alone did not extend survival, but combined with a vaccine or other immune drugs it led to substantially more long-term survivors than those treatments gave on their own.
- **Why it matters**: Brain tumors have resisted immunotherapy, and the paper suggests a way to reawaken treatments that otherwise fail in these models. Its relevance to patients is unproven, since the work is in mice and the reported gains come from animal experiments only.
- **Background needed**: - Glioblastoma: a fast-growing, usually fatal brain tumor; the summary cites median survival under 21 months.
- Immunotherapy: treatments that train or unleash the body's own immune cells to attack cancer.
- Dendritic cells (DCs): immune cells that display antigens (tumor-related targets) to T cells; DC vaccines load them with tumor antigens.
- T cells: immune cells, including CD8+ killer T cells, that destroy target cells.
- Chemokines: signaling proteins that guide immune cells to move through the body. CCL3 binds the receptor CCR5.
- Lymph nodes: immune hubs where vaccine cells meet T cells.
- Orthotopic model: tumor implanted in the organ of origin (here, the brain) in mice.
- Anti-PD-1 and 4-1BB agonists: drugs that release a brake on T cells or boost their activity.
- Transwell assay: a lab test in which cells migrate through a porous membrane toward a chemical signal. · level: research-level

<details><summary>Original abstract</summary>

Background: Glioblastoma has a median overall survival of less than 21 months and remains resistant to immunotherapy. Dendritic cell (DC) vaccines have shown some promise but ultimately fail due to limited migration and widespread immune suppression in brain tumor patients. Chemokines (e.g., CCL3) play crucial roles in immune cell migration and function and may serve as a safe adjuvant able to enhance immunotherapy efficacy. Methods: We evaluated the effect of CCL3 on bone marrow-derived DC (BMDC) vaccine migration using in vitro transwell assays toward the chemokine CCL19, and in vivo tracking of DsRed BMDC vaccines to draining lymph nodes following local (intradermal) or systemic (intravenous) CCL3 administration in C57Bl/6 mice. BMDCs from CCR5-/- mice were used to confirm the CCL3-CCR5 mechanistic axis. Antigen-specific T cell responses were quantified by tetramer staining and intracellular cytokine staining after OVA-loaded BMDC vaccination. Systemic immunosuppression and T cell sequestration were assessed in CT2A and SMA560 orthotopic glioma models by measuring spleen weight and T cell counts in bone marrow, blood, and brain across single- and multi-dose CCL3 regimens (days 7, 14, and 21 post-tumor implantation). Survival was evaluated in CT2A, SMA560, and GL261-OVA glioma models with CCL3 given as monotherapy or combined with BMDC vaccination, anti-PD-1, or a 4-1BB agonist. Results: CCL3 increased BMDC vaccine migration to lymph nodes by 200% in vitro and 250% in vivo, an effect ablated in CCR5-/- mice. CCL3 also increased vaccine-specific CD8+ T cells 3-fold. In tumor-bearing mice, CCL3 reversed hallmarks of glioma-induced immunosuppression, doubling spleen size, reducing bone marrow T cell sequestration by 50%, and increasing T cells in blood and brain by over 200%, with or without a DC vaccine. While CCL3 monotherapy did not extend survival, it licensed efficacy of otherwise-unsuccessful immunotherapies: combination with BMDC vaccine produced 38-43% long-term survival, and combination with 4-1BB agonist produced 60-90% survival. Conclusions: CCL3 is a promising adjuvant that enhances the efficacy of otherwise ineffective immunotherapies in preclinical glioma models.

</details>

### [Neutralizing antibody response induced by XFG monovalent mRNA vaccines against SARS-CoV-2 variants in adults and children](https://www.biorxiv.org/content/10.64898/2026.12.07.771874v1)
*Uriu, K.; Kaku, Y.; Kawakubo, S. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.07.771874 v1 · relevance 0.09

- **In one sentence**: In a cohort of adults and children given an XFG-based monovalent mRNA COVID-19 vaccine, serum neutralizing antibody titers were measured with pseudoviruses for ten SARS-CoV-2 variants, including BA.3.2 and PQ.16.1.1, before and 3-4 weeks after vaccination.
- **In plain words**: The paper looks at whether a COVID-19 vaccine updated to the XFG version of the virus protects against a range of newer and older virus variants, in both adults and children aged 12 to 15. Blood samples taken before and about a month after vaccination were tested for antibodies that block lab-made versions of each variant. Antibody levels rose against most variants in both groups, with the biggest rise against XFG itself, the vaccine's target, and the rises tended to be larger in children, though the authors caution this could reflect differences in prior infection and vaccination history.
- **Why it matters**: Vaccines are updated as the virus changes, so it matters whether an updated shot still produces antibodies against variants that are more distant from the vaccine strain, such as BA.3.2. The authors note that the children's results may depend on their earlier immunity to the original strain, which they suggest is worth testing directly.
- **Background needed**: - SARS-CoV-2 is the virus behind COVID-19; it keeps evolving into new "variants" and "sublineages" (for example JN.1, XFG, BA.3.2).
- mRNA vaccines teach the body to make the virus's spike protein; updated versions target a newer variant.
- Neutralizing antibodies are immune proteins that block the virus from entering cells. Lab tests measure them as a titer (NT50): the serum dilution that blocks half of the virus.
- Pseudoviruses are harmless lab viruses carrying a variant's spike protein, used to test neutralization safely.
- "Fold increase" compares antibody levels after vaccination with levels before.
- Immune imprinting: an early immune response to an original strain can shape how the body responds to later variants. · level: intermediate

<details><summary>Original abstract</summary>

Since the emergence of the SARS-CoV-2 Omicron variant in late 2021, Omicron has continuously evolved into a variety of sublineages. Following the emergence of JN.1 in 2023, several descendants, including LP.8.1, NB.1.8.1 and XFG, have emerged In addition to these JN.1-derived variants, BA.3.2, a descendant of Omicron BA.3, has attracted considerable attention because of its profound immune evasion ability. The continued evolution of SARS-CoV-2 underscores the importance of assessing vaccine-induced humoral immunity against newly emerging variants, including PQ.16.1.1. Variant-adapted vaccines have been developed and deployed worldwide to mitigate the public health impact of continuously evolving SARS-CoV-2 variants. Although the humoral immune responses induced by variant-adapted vaccines have been extensively investigated in adults, age-associated differences in vaccine-induced cross-neutralizing antibody responses remain incompletely understood. Here, we investigated the humoral immunity induced by XFG-based vaccine against a panel of ten SARS-CoV-2 variants, including BA.3.2 and PQ.16.1.1, in adults and children. To assess the difference in the neutralizing antibody responses induced by XFG-based vaccination in adults and children, we obtained sera from adults aged 25-57 years and children aged 12-15 years who received an XFG-based monovalent mRNA vaccine. We collected sera before and 3-4 weeks after vaccination and then performed a neutralization assay using these sera with pseudoviruses bearing SARS-CoV-2 variant S proteins of B.1.1, Delta, BA.2, XBB.1.5, JN.1, LP.8.1, NB.1.8.1, XFG, BA.3.2 and PQ.16.1.1. In adults, the 50% neutralization titers (NT50s) of the sera against all variants tested were significantly increased after vaccination, except for B.1.1, Delta, and BA.3.2. On the other hand, the NT50 of the sera against all variants, including B.1.1, Delta, and BA.3.2, were significantly increased after vaccination in children. Among the variants tested, the greatest fold increase in NT50 was observed against XFG, the vaccine antigen, in both age groups. In addition, XFG-based vaccination elicited greater fold increases in neutralization titers against JN.1 and its descendants, including LP.8.1, NB.1.8.1 and PQ.16.1.1, than against the pre-JN.1 variants (B.1.1, Delta, BA.2 and XBB.1.5) and BA.3.2. Interestingly, the fold increases in NT50 tended to be greater in children than in adults across the variants tested. However, these observations should be interpreted with caution, given the potential influence of not only age but also baseline humoral immunity shaped by prior infection and vaccination histories. A recent study demonstrated that the absence of immune imprinting by the ancestral SARS-CoV-2 strain in children was associated with impaired neutralization of BA.3.2-related lineages. Given that all children in our cohort had previously received ancestral Wuhan strain-based vaccines, it would be of particular interest to investigate whether XFG-based vaccination can elicit cross-neutralizing antibodies against antigenically distant variants in children with pre-existing immunity to the ancestral strain but no pre-existing immunity to Omicron variants, including BA.3.2.

</details>

## Cancer biology

### [Functional genomics reveals metabolic vulnerabilities of dhodh-inhibited non-small cell lung cancer](https://www.biorxiv.org/content/10.64898/2026.12.03.771058v1)
*Alghadi, A.; Jakoube, P.; Wong Soon, J. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.03.771058 v1 · relevance 0.05

- **In one sentence**: CRISPR knockout and drug-based screens in NSCLC cells lacking or blocked for DHODH, a pyrimidine-synthesis enzyme, identify synthetic-lethal metabolic dependencies, including N-glycosylation and folate-cycle genes, and show that DHODH loss sensitizes these cells to pemetrexed.
- **In plain words**: Cancer cells need building blocks to copy their genetic material, and one route to make them is blocked by drugs that target an enzyme called DHODH. This study looked for the second weak spots that appear when that route is shut down in lung cancer cells, using genetic screens that switch off many metabolic genes one at a time. It found that losing DHODH made lung cancer cells more vulnerable to pemetrexed, an existing chemotherapy drug, and that this effect held in tumors grown in mice.
- **Why it matters**: DHODH inhibitors have shown limited effect in solid tumors, and this work suggests a specific partner drug, pemetrexed, that could exploit the compensation cancer cells use to survive. Whether this translates to patients is not shown here; the work is in cell lines and mouse tumors, and the study itself is a functional-genomics resource.
- **Background needed**: - Pyrimidines are one of the two main types of DNA/RNA building block; cells make them de novo or reuse them from outside.
- DHODH is an enzyme in the de novo pyrimidine pathway; inhibiting it starves cells of these building blocks.
- Uridine is a nutrient cells can use to bypass the blocked pathway; its level in tumor fluid matters here.
- CRISPR screens knock out genes one by one to see which losses kill cells under a given condition.
- Synthetic lethality means two genetic or drug hits that are harmless alone but lethal together.
- Pemetrexed is an antifolate chemotherapy that blocks folate-dependent steps in making nucleotides, including thymidylate synthase (TYMS).
- N-glycosylation is the attachment of sugar chains to proteins; folate is a cofactor for nucleotide synthesis. · level: research-level

<details><summary>Original abstract</summary>

Inhibitors of dihydroorotate dehydrogenase (DHODH), an essential enzyme of de novo pyrimidine synthesis, have shown limited efficacy in solid tumors including non-small cell lung cancer (NSCLC), implying that cancer cells may activate compensatory metabolic programs. To define these, we performed metabolism-focused loss-of-function CRISPR screens in two NSCLC cell lines, using both genetic ablation and pharmacological inhibition of DHODH, at the uridine concentrations we measured in the interstitial fluid of NSCLC tumors. These screens identified synthetic-lethal metabolic vulnerabilities in nucleotide, folate, glycosylation and lipid metabolism, which we validated in three NSCLC cell lines. Most hits belonged to the N-glycosylation pathway. Folate cycle hits contained direct targets of pemetrexed, a first-line antifolate in advanced non-squamous NSCLC whose efficacy is frequently limited by resistance. DHODH loss sensitized all three NSCLC models to pemetrexed, with thymidylate synthase (TYMS), not DHFR or GART, being the primary target. Pemetrexed induced caspase-dependent intrinsic apoptosis that was not affected by environmental factors such as high uric acid or low glucose, known to reduce effectiveness of antifolates or DHODH inhibitors. Pemetrexed suppressed growth of orthotopic DHODH-knockout but not parental NSCLC tumors. Intermittent pharmacological DHODH inhibition was less effective than the genetic knockout, indicating that sustained target engagement is required. Together, these findings identify metabolic vulnerabilities of DHODH-deficient NSCLC and provide a functional-genomics resource of the metabolic weaknesses created by pyrimidine-synthesis blockade.

</details>

### [BRCA1 mutations drive conserved stromal remodeling and distinctive mesothelial enrichment in high-grade serous ovarian cancer](https://www.biorxiv.org/content/10.64898/2026.12.02.770488v1)
*Lavon, H.; Stein, Y.; Agemy, L. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.02.770488 v1 · relevance 0.04

- **In one sentence**: In high-grade serous ovarian cancer, BRCA1 mutations are associated with fewer myofibroblastic cancer-associated fibroblasts and less fibrillar extracellular matrix, more inflammatory fibroblasts and mesothelial cells, and a metabolic and inflammatory cancer-cell state that influences neighboring stromal cells.
- **In plain words**: Ovarian cancer is often driven by faulty BRCA1 or BRCA2 genes, and these faults change the tissue around the tumor, not just the cancer cells. The authors combined single-cell gene activity data, tissue imaging, measurements of the tissue scaffolding (extracellular matrix), metabolite profiling, and lab models grown in 3D to compare BRCA1-mutant and normal-BRCA tumors. They report that BRCA1-mutant tumors have less of a certain fibrous, scar-like supporting tissue and more inflammatory support cells and mesothelial cells (cells lining the abdominal cavity), and that BRCA1-mutant cancer cells can trigger inflammatory signals in nearby normal cells.
- **Why it matters**: Understanding how BRCA mutations reshape the supporting tissue around tumors may help explain differences in how these cancers behave and respond to treatment. The text does not show clinical outcomes or treatment effects, so the link to patient care remains unclear from this text alone.
- **Background needed**: - BRCA1/BRCA2 are genes that help repair damaged DNA; mutations in them raise cancer risk and are common in high-grade serous ovarian cancer.
- The tumor microenvironment is the non-cancer tissue around a tumor, including connective-tissue cells (stromal cells such as fibroblasts), the extracellular matrix (the fibrous scaffolding between cells), and immune cells.
- Cancer-associated fibroblasts (CAFs) are altered connective-tissue cells in tumors; myofibroblastic CAFs (myCAFs) are contractile, scar-like types, while inflammatory CAFs (iCAFs) secrete immune-signaling molecules.
- Mesothelial cells line body cavities such as the abdomen, where ovarian cancer often spreads.
- Single-cell transcriptomics measures which genes are active in individual cells; metabolomics measures small molecules involved in energy use and redox (oxidative stress) balance.
- MYC and TGF-beta are signaling pathways controlling growth and tissue remodeling. · level: research-level

<details><summary>Original abstract</summary>

High-grade serous ovarian cancer (HGSOC) accounts for the majority of ovarian cancer deaths, and frequently harbors BRCA1/2 mutations. Although BRCA1/2 mutations are associated with distinct immune microenvironments, their effects on the non-immune tumor microenvironment in HGSOC remain poorly understood. We previously showed that BRCA-mutant breast and pancreatic tumors harbor distinct stromal compositions, suggesting that stromal reprogramming may be a conserved feature of BRCA-mutant cancers. Here, we integrated single-cell transcriptomics, multiplexed tissue imaging and extracellular matrix (ECM) profiling across multiple patient cohorts, together with metabolomic and 3D experimental models, to identify conserved and HGSOC-specific features of BRCA1/2-associated stromal remodeling. BRCA1-mutant tumors exhibited reduced myofibroblastic cancer-associated fibroblasts (myCAFs) and fibrillar ECM compared to BRCA-wild-type (WT) tumors, consistent with a conserved shift away from myofibroblastic stroma observed in other BRCA-associated cancers. Across anatomical sites, they also showed increased representation of inflammatory CAFs (iCAFs) and mesothelial cells within the stromal compartment, identifying mesothelial enrichment as an HGSOC-specific feature. BRCA1-mutant cancer cells displayed increased oxidative phosphorylation, fatty acid metabolism, MYC activity and oxidative stress programs, accompanied by reduced TGF-{beta} signaling, and metabolomic profiling further supported alterations in cellular energetics and redox homeostasis. In 3D non-contact and assembloid models, BRCA1-mutant HGSOC cells induced inflammatory transcriptional and secretory responses in WT mesenchymal stromal and mesothelial cells. Together, these findings identify a conserved BRCA-associated shift away from myofibroblastic stroma and an organ-specific mesothelial component in BRCA1-mutant HGSOC, linking a distinct BRCA1-associated metabolic and inflammatory cancer-cell state to stromal reprogramming.

</details>

## Ecology and evolution

### [Bioclimatic versus multi-environmental niche modelling of the Balkan plant species Cirsium candelabrum Griseb. under present and future climates](https://www.biorxiv.org/content/10.64898/2026.12.04.771512v1)
*Kermavnar, J.; Kutnar, L.* · `ecology` · bioRxiv doi:10.64898/2026.12.04.771512 v1 · relevance 0.09

- **In one sentence**: A species distribution modelling study (MaxEnt) of the Balkan endemic thistle Cirsium candelabrum, comparing climate-only and climate-plus-soil/land predictors under current and future climates across three spatial extents.
- **In plain words**: This paper asks where a Balkan wildflower, Cirsium candelabrum, could live now and in the future as the climate warms. The authors used computer models that match where the plant is known to grow against weather and soil conditions, then projected those conditions forward. They found that projected habitat shrinks by about 14% on average, but the result depends strongly on which factors are included.
- **Why it matters**: The species has recently appeared outside its native range, so predicting where it could spread is relevant to managing invasiveness. The main methodological point, that leaving out soil and land-cover variables changes the projected range, matters for anyone using such models to plan conservation or control.
- **Background needed**: - Species distribution modelling (SDM): estimating where a species can live from the places it is recorded, using environmental variables.
- MaxEnt: a widely used SDM algorithm that works from presence records and background environmental data.
- Bioclimatic variables: climate summaries such as annual precipitation and temperature.
- Edaphic variables: soil properties, here including soil nitrogen.
- Native vs non-native range: the area where the species naturally occurs versus where it has been introduced or spread on its own.
- Future scenarios: projections under different greenhouse-gas pathways and time periods.
- Endemic: found naturally only in one region, here the Balkan Peninsula. · level: intermediate

<details><summary>Original abstract</summary>

Understanding and predicting how plant species will respond to climate change is essential for biodiversity conservation and developing management strategies that address potential invasiveness. The species investigated in this study, Cirsium candelabrum Griseb. (hereafter Circan), is endemic to the Balkan Peninsula but has recently been reported to spread into non-native regions. To assess its potential distribution, species distribution modelling (SDM) was conducted using the MaxEnt algorithm under current and future climate conditions. Future projections were evaluated across three time periods and four scenarios, the modelling was performed across three spatial extents. The final models identified mean annual precipitation, mean temperature of the wettest quarter and mean annual temperature as the most influential climatic variables determining the present distribution of Circan. Among edaphic predictors, soil nitrogen content contributed substantially to model performance, while the proportion of bare land also emerged as a significant factor. Climate projections indicated that future climate change is likely to reduce the overall potential habitat suitability of the species by approximately 14% on average, although the magnitude of range size change varied considerably among climate scenarios. Two principal findings emerged from the analyses. (1) Predicted range shifts were strongly dependent on the set of environmental variables included in the modelling framework. Range contractions were consistently greater in models that incorporated both climatic and non-climatic environmental predictors compared with models based solely on bioclimatic variables. (2) Model predictions differed markedly between the native and non-native ranges of Circan. In particular, projections suggested that habitat suitability may increase in parts of Croatia and Slovenia under future climatic conditions, especially for models that included only bioclimatic predictors. These results highlight the methodological importance of integrating both static and dynamic environmental variables in SDM analyses. Furthermore, the findings suggest that Circan has the potential to become further naturalized outside its native range, with expansion likely facilitated by ongoing climate warming and habitat disturbances.

</details>

### [Rapid environmental change amplifies the genetic cost of range expansion](https://www.biorxiv.org/content/10.64898/2026.12.04.771343v1)
*Gargano, M.; Munoz Mora, V. H.; Giannelli, F. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.04.771343 v1 · relevance 0.08

- **In one sentence**: Forward genomic simulations, parametrized on a temperate amphibian's postglacial northward expansion, show that compressing habitat change tenfold raises realized genetic load at the expanding front and removes the recovery phases seen under historical pacing.
- **In plain words**: As climate warms, many species must move their ranges much faster than they did after the last Ice Age. This study used computer simulations, based on a temperate amphibian that spread north after the last glacial period, to ask whether faster habitat change harms the genetic health of populations at the leading edge. Comparing the historical pace with a version compressed tenfold, the authors found that the fast pace left the expanding front with more harmful genetic variants and fewer chances to recover.
- **Why it matters**: Range shifts under climate change are a central concern for conservation and invasive species, and this paper links the speed of environmental change directly to genetic load at the front. The authors state that the results have implications for persistence and spread, but the findings come from simulations of one species and model, so their applicability to real populations is not yet tested here.
- **Background needed**: - Range expansion: a population spreading into new territory, where each step founds a small new group.
- Genetic load: the burden of harmful mutations carried in a population, reducing fitness.
- Realized vs. masked load: realized load is harm already expressed in individuals; masked load is harmful variants hidden in carriers that are not expressed.
- Genetic drift and founder events: random change in gene variants, strongest in small, newly founded populations.
- Heterozygosity: the share of gene copies that differ between the two versions inherited from each parent; lower values signal reduced genetic diversity.
- Purifying selection: natural selection that removes harmful variants.
- Forward simulation: a computer model that tracks individual organisms and their genomes generation by generation.
- Habitat suitability reconstruction: estimates of where a species could live at different times, based on past climate.
- Last Glacial Maximum: the peak of the last Ice Age, about 20,000 years ago, from which many species' postglacial spread began. · level: research-level

<details><summary>Original abstract</summary>

Climate change is forcing species to shift their ranges potentially much faster than during natural, e.g. postglacial, expansions, yet how the pace of environmental change affects the genetic cost of range expansion remains largely unexplored. Deleterious mutations accumulate at the advancing front through serial founder events and strong genetic drift, but existing models mostly assume uniform habitats and constant environmental conditions. Here, we combine time-resolved habitat suitability reconstructions with individual-based, spatially explicit forward genomic simulations to investigate how the rate of environmental change shapes genetic load during range expansion. To ensure ecological realism, simulations were parametrized on the life history traits and habitat suitability changes of a temperate amphibian that expanded northward from a southern refugium after the Last Glacial Maximum. We compared a historical scenario, reproducing postglacial environmental change over 12,000 years, with an accelerated scenario in which the same sequence of habitat changes was compressed tenfold, keeping dispersal, life-history and genetic parameters unchanged. In both scenarios, front populations showed lower density and heterozygosity, and higher realized load than core populations, whereas masked load was higher in the core. Under historical change, realized load at the front increased only during expanding phases, proportionally to the distance covered, and declined during non-expanding phases, consistent with a genetic rebound (i.e., reduction in genetic load) through gene flow from the core and more efficient purifying selection. Under the accelerated scenario, range advance was nearly continuous, whereas non-expanding phases were too sporadic to allow for the rebound observed under the historical scenario: realized load rose steadily, occasionally exceeding historical values. Our results indicate that when environmental change is too fast relative to a species dispersal capacity, it may erode the opportunities for demographic and genetic recovery, with implications for the persistence and spread of range-shifting species and invasive populations under ongoing climate change.

</details>

## Plant biology

### [Polar diatoms converge on a common thylakoid lipid response as light fades towards the polar night](https://www.biorxiv.org/content/10.64898/2026.12.03.771035v1)
*Arthur, P.; Burke, R.; Guerin, S. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.03.771035 v1 · relevance 0.03

- **In one sentence**: Comparative lipidomics of four polar diatoms and one temperate reference shows a shared plastid and endomembrane lipid architecture, and a shift in thylakoid MGDG toward EPA-containing species (notably 20:5/16:4) as irradiance drops to near the growth compensation point.
- **In plain words**: As polar winters approach, the days get darker and the tiny algae living in polar seawater receive less light for making energy. This study grew four polar diatoms, a type of single-celled alga, under progressively dimmer light, down to about 0.3 micromoles of photons per square metre per second, and compared their fats. The authors report that the algae kept the same basic fat-making setup, and that the light membranes inside their cells shifted their fat composition as light fell.
- **Why it matters**: Polar algae drive a large share of spring and early-season ocean food webs, so how they keep photosynthetic membranes working in very low light matters for understanding their persistence. The text describes three putative control points but does not show how they were tested, so their broader significance is uncertain.
- **Background needed**: - Diatoms: single-celled algae with glassy silica shells, abundant in the ocean.
- Photosynthesis happens in thylakoids, internal membranes inside chloroplasts (the plastid).
- Glycerolipids: fat-like molecules that build cell membranes; MGDG is a major lipid of thylakoid membranes.
- Fatty acids are chains of carbon atoms; "16-carbon" and "20-carbon" refer to chain length, and PUFA means polyunsaturated (multiple double bonds). EPA (20:5) is eicosapentaenoic acid, an omega-3 fat.
- Growth compensation point: the light level below which photosynthesis no longer covers the cell's energy needs.
- Endomembrane system: the network of internal membranes outside the plastid.
- Irradiance: the intensity of light reaching the cells. · level: research-level

<details><summary>Original abstract</summary>

[bullet] In polar oceans, shortening days reduce light availability for phytoplankton. Diatom persistence requires functional photosynthetic membranes as photon supply approaches its lower limit for photosynthetic growth. We asked whether polar diatoms share a common glycerolipid response to declining irradiance. [bullet] We first characterized polar diatoms spanning pennate and centric lineages, Fragilariopsis cylindrus, Chaetoceros neogracile, C. gelidus and Thalassiosira gravida, with Phaeodactylum tricornutum as a temperate reference. The polar species were acclimated across a 30-fold irradiance gradient down to 0.3 {micro}mol photons m-2 s-1, close to the estimated growth compensation point of F. cylindrus. [bullet] Despite contrasting glycerolipidomes, all diatoms retained the same metabolic architecture, with polyunsaturation of 16-carbon acyl chains in the plastid and synthesis of 20+ very-long chain polyunsaturated fatty acids outside it, in the endomembrane system. F. cylindrus differs from by several features, including C20+ PUFA in its storage lipids. [bullet] Declining irradiance shifted monogalactosyldiacylglycerol (MGDG) from species with two 16-carbon chains towards species pairing a 16-carbon chain with eicosapentaenoic acid (EPA, 20:5), in particular 20:5/16:4. EPA was maintained independently of the extraplastidal pool of [&ge;]20-carbon PUFA. [bullet] At the lower limit of phototrophic growth diatoms continue to reconfigure thylakoid lipids, thus ensuring membrane modulation. We have identified three putative molecular control points for this strategy.

</details>

## Bioengineering and synthetic biology

Nothing notable this time.

## Mathematical biology (arXiv)

### [GRGreP: Pruning Gene Modification Strategies for Growth-Coupled Production via Tseitin Transformation and Rank-Guided Greedy Search](https://arxiv.org/abs/2612.10363)
*Yier Ma, Takeyuki Tamura* · `q-bio.MN` · arXiv:2612.10363v1 · relevance 0.05

- **In one sentence**: GRGreP is a two-stage method that uses Tseitin-transformation logical simplification of gene-protein-reaction rules plus rank-guided greedy pruning to shrink gene deletion and addition strategies for growth-coupled production in genome-scale metabolic models.
- **In plain words**: Engineered microbes can be designed to make a useful chemical while also growing well, but the computer-suggested lists of genes to switch off or add are often very long and hard to build in the lab. This paper presents a tool, GRGreP, that trims these lists by first removing redundant genetic changes using a logic-based rewrite of the gene rules, then greedily dropping changes that are not needed. The authors report that it gives more compact strategies than exhaustive reduction while keeping growth, production and coupling roughly comparable across benchmark cases.
- **Why it matters**: Smaller intervention sets mean fewer genetic edits to make and test, which matters for practical strain engineering. The text does not give a detailed comparison of effect sizes, so the strength of the benefit beyond the stated benchmarks is unclear.</why>
<parameter name="background">- Growth-coupled production: designing a cell so that making the target product is required for, or linked to, its growth.
- Genome-scale metabolic model: a large computer model listing the chemical reactions of an organism and the genes that enable them.
- Gene deletion and addition: knocking out genes or inserting new ones to change the cell's chemistry.
- Gene-protein-reaction (GPR) rules: logical statements (AND/OR) describing which genes are needed for each reaction.
- Tseitin transformation: a standard way to rewrite a logical expression into a simpler form for computer checking.
- Greedy search: an algorithm that makes locally best removal choices one at a time, without guaranteeing a global optimum.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Growth-coupled production (GCP) linking cellular growth to target synthesis is able to enhance strain stability and productivity. Constraint-based computational methods can identify gene deletions for GCP, but often yield large intervention sets that increase experimental cost and complexity. While existing tools can reduce deletion strategy size, compressing gene addition strategies remains an important challenge. In this study, we present GRGreP, a two-stage framework for pruning gene modification strategies in growth-coupled production design. GRGreP employs a Tseitin transformation-based logical reformulation of gene-protein-reaction relationships to efficiently identify redundant genetic interventions. Candidate retained genes are then prioritized according to their estimated contribution to growth coupling, and an ordered greedy search is iteratively applied to eliminate dispensable deletions while preserving the desired GCP phenotype. Compared with exhaustive reduction approaches, the proposed framework achieves higher computational efficiency and scalability for genome-scale metabolic models. Benchmark analyses across multiple GCP scenarios demonstrate that GRGreP consistently generates more compact gene modification strategies while maintaining comparable growth rates, production capabilities, and coupling strengths. The results indicate that integrating logical simplification with gene rank-guided greedy pruning is an effective approach for identifying experimentally feasible and biologically interpretable intervention strategies. GRGreP provides a practical tool for refining computational strain designs and facilitating their implementation in metabolic engineering applications.

</details>

### [Frustrated neurons: Biophysical realization of incompatible timing](https://arxiv.org/abs/2612.11490)
*Bennett Lamb, Brandon B. Le* · `q-bio.NC` · arXiv:2612.11490v1 · relevance 0.04

- **In one sentence**: Second paper in a series showing how phase-response and synaptic-coupling details of FitzHugh-Nagumo, Izhikevich, and Rulkov neurons set preferred timing lags that produce geometric frustration on triangles and kagome lattices, analysed via an effective energy-landscape description.
- **In plain words**: This paper asks how the way individual nerve cells keep time, and how they influence one another through connections, can lead to groups of cells that cannot all settle into their preferred timing at once. This is a kind of "frustration," the same idea that appears in spin systems in physics. The authors use mathematical reductions and simulations on three standard neuron models and small networks of cells arranged in triangles and kagome patterns.
- **Why it matters**: The text suggests a link between neuronal timing mechanisms and geometric frustration, and it notes both the usefulness and the limits of an energy-landscape picture for collective dynamics. Its broader significance beyond the modelled systems is not established in the text.
- **Background needed**: - Phase: where a repeating oscillator is in its cycle; "phase locking" means oscillators settle into a fixed timing relation.
- Phase reduction: a standard simplification that treats a complex oscillating cell by a single phase variable.
- Phase response / preferred phase lag: how a cell's timing shifts when nudged, and the timing offset two coupled cells settle into.
- Synaptic reversal potential and delay: properties of the chemical connection between cells that shape whether it speeds up or slows the partner.
- Geometric frustration: when pairwise preferences around a loop (e.g., a triangle) cannot all be satisfied simultaneously.
- Effective energy landscape: treating collective dynamics as descent on a potential function, with the caveat that not all dynamics are gradient-like.
- Model neurons: FitzHugh-Nagumo and Izhikevich (spiking with reset) and Rulkov (discrete-time map) models.
- Kagome lattice: a two-dimensional pattern of corner-sharing triangles. · level: research-level

<details><summary>Original abstract</summary>

In this second paper in the frustrated neuron series, we investigate how neuronal dynamics and synaptic interactions generate timing preferences resulting in geometrical frustration. For FitzHugh-Nagumo neurons, phase reduction leads to effective interactions and pair potentials that produce multistable timing preferences from synaptic reversal potentials and delays. We use direct pair simulations to calibrate finite-coupling shifts in the preferred phase lags from the first-order effective interaction perturbation theory, providing a reference for triangular motifs. The dynamics on the triangle include frustrated phase locking, clustered states, and circulation of phase lags that repeatedly redistributes frustration among bonds. Decomposing the effective interaction into odd and even components shows that although the even component cancels from pair flow, it changes cluster stability and drives non-gradient dynamics. We extend this framework to reset-based Izhikevich neurons by matching the phase response across spike resets. Finally, for Rulkov neurons, the infinitesimal phase response vanishes, necessitating a direct measurement of preferred lags, while frequency matching constrains the allowed phase-locked configurations on a kagome lattice. These results connect biophysical mechanisms governing neuronal timing to geometrical frustration, demonstrating the utility and limits of an effective energy landscape description of collective dynamics.

</details>

## Epidemiology

### [Human Rift Valley fever virus exposure in Gambian communities with documented livestock transmission: a pilot sero-survey](https://www.medrxiv.org/content/10.64898/2026.12.04.26369508v1)
*Mendy, A.; Drammeh, M.; Sarr, M. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369508 v1 · relevance 0.07

- **In one sentence**: A 2023 pilot cross-sectional sero-survey of 99 adults with livestock contact in six Gambian districts found 9.1% RVFV IgG seropositivity, rising with age, with no clear livestock-related risk factor and no RT-PCR-positive samples.
- **In plain words**: Rift Valley fever is a disease that spreads from animals to people through mosquito bites. This small study checked blood from 99 adults who work closely with livestock in The Gambia for antibodies, which are signs that the body was infected at some point in the past. About 9 in 100 had these antibodies, and older people were more likely to have them, though no specific animal-related activity clearly stood out.
- **Why it matters**: The study is the first human serological data for The Gambia, as far as the authors know, and it adds to evidence that the virus circulates in West African livestock and people. Because the sample is small and was recruited by convenience, the findings are preliminary and cannot establish how people are being exposed.
- **Background needed**: - Rift Valley fever (RVF) is a mosquito-borne viral disease that affects livestock and people; it is a WHO priority zoonosis (spreads between animals and humans).
- Serology detects antibodies in blood, showing past infection, not necessarily current infection.
- RT-PCR detects viral genetic material and indicates active infection; here no sample was positive.
- Competitive ELISA is a lab test for antibodies; the authors report it against a gold-standard neutralisation test.
- Firth penalised logistic regression is a statistical method suited to small numbers of cases; odds ratios compare the chance of seropositivity between groups.
- Wide confidence intervals (e.g., butchers OR 4.34, 95% CI 0.97–18.39) mean the estimates are imprecise and include no effect. · level: intermediate

<details><summary>Original abstract</summary>

Background: Rift Valley fever (RVF) is a mosquito-borne priority zoonosis. Despite growing evidence of RVF virus (RVFV) circulation in livestock and people across West Africa, no human sero-epidemiological data exist for The Gambia to our knowledge. We investigated evidence of human RVFV exposure in communities where a previous livestock sero-survey found high cattle RVFV force of infection. Methods: In 2023, we conducted a cross-sectional pilot sero-survey of 99 adults with livestock contact in six districts, recruited through convenience sampling. Samples were screened for RVFV and five other arboviruses by a custom multiplex real-time RT-PCR and subsequently tested for RVFV-specific IgG using a competitive-ELISA (reported Se=100% and Sp=98.49% against gold-standard neutralisation test). Seropositivity was described by district and age-group. Univariable Firth penalised-likelihood logistic regression, unadjusted and age-adjusted, were used to explore associations with demographic and livestock-related exposures. Results: No sample was RT-PCR positive. Nine participants were RVFV seropositive (9.1%, 95% exact CI: 4.2-16.6). Seropositivity increased across age-groups (trend test, p=0.033). The odds of seropositivity increased 2.11-fold per standard-deviation of midpoint-derived age (12.92 years; 95% CI: 1.05-4.70, p=0.035). No livestock-related exposure was clearly associated with seropositivity, although butchers had the highest age-adjusted estimated odds (OR=4.34, 95% CI: 0.97-18.39). Conclusions: This pilot provides preliminary serological evidence of past human RVFV exposure at the human-livestock interface in The Gambia. The small number of seropositive participants limits the precision of exposure-specific estimates and prevents identification of independent risk factors. Larger studies that integrate human, livestock and mosquito surveillance are needed to characterise human RVFV exposure and potential transmission pathways.

</details>

### [Variant-dependent fecal shedding improves wastewater informed estimation of infectious disease prevalence](https://www.medrxiv.org/content/10.64898/2026.12.04.26369711v1)
*Beckett, S. J.; Cheung, C.; Weitz, J. S.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369711 v1 · relevance 0.05

- **In one sentence**: Using publicly available Scottish data, the paper compares a wastewater-derived COVID-19 prevalence model with household survey prevalence and attributes the remaining gaps to variant-specific differences in fecal viral shedding.
- **In plain words**: Counting confirmed clinical cases gives a distorted picture of how many people in a population have an infection, because testing is uneven and many infected people have no symptoms. This paper asks whether measuring virus in sewage can estimate infection levels directly. Using Scottish data from October 2020 to February 2023, the authors report that a wastewater-based model tracked a large household survey of COVID-19 without adjusting its parameters, and that the differences between the two can be explained by how much virus people shed in their feces for different variants.
- **Why it matters**: Wastewater monitoring is a cheap way to track disease across a whole population, so showing it can give quantitative prevalence estimates matters for public health planning. The text does not establish how widely the approach would transfer to other countries, pathogens, or sewage systems, so its broader significance is uncertain.
- **Background needed**: - Prevalence means the share of a population currently infected at a given time.
- Community Infection Survey: a large household survey in which randomly selected people are tested regardless of symptoms, used here as the reference.
- Wastewater surveillance: measuring viral genetic material in sewage to infer infection levels in the contributing population.
- Shedding rate: how much virus a person releases into feces per unit time; it can differ between viral variants.
- Quasi-steady state approximation: a simplifying mathematical assumption that a system changes slowly enough to be treated as roughly stable over short periods.
- "Zero-shot, parameter-free" means the model was applied without being fitted or tuned to the comparison data.
- Genomic surveillance: sequencing viral genomes to track which variants are circulating. · level: research-level

<details><summary>Original abstract</summary>

Real-time disease prevalence is challenging to estimate, hampering outbreak response efforts. Clinical cases can under-ascertain disease prevalence because they are biased by test availability, uptake, and towards symptomatic carriers. Community wastewater monitoring offers an alternative approach to estimate disease prevalence at scale. However, there are relatively few direct comparisons between wastewater-inferred and appropriately weighted community surveys, raising questions on whether wastewater signals can be used as more than qualitative indicators of spread and, instead, as real-time proxies for infection prevalence. Here, we utilize publicly available data in Scotland to aggregate and compare wastewater-inferred prevalence against large-scale household surveys of COVID-19. Leveraging a quasi-steady state approximation, we show zero-shot, parameter-free concordance between a wastewater-derived prevalence model compared against Community Infection Survey data in Scotland between October 3, 2020 and February 28, 2023. We then show that differences between wastewater and community survey signals can be explained in terms of differences in shedding rates associated with different viral variants. Our results support the need for calibrating wastewater based epidemiological studies against contemporary viral infections, supporting an integrated wastewater, household survey, and genomic surveillance approach to assessing population-level disease prevalence estimates.

</details>

## Infectious diseases

### [Diagnostic Accuracy of Six Large Language Models in Generating Differential Diagnoses for Real-World Inpatient Infectious-Disease Cases: A Comparative Study](https://www.medrxiv.org/content/10.64898/2026.12.05.26369745v1)
*Mondal, A.; Haldar, S. N.; Bhattacharjee, B. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.05.26369745 v1 · relevance 0.06

- **In one sentence**: A retrospective cross-sectional comparison of six large language models generating ranked differential diagnoses for 50 adult inpatient infectious-disease cases from one Indian tertiary-care centre (2024), scored by Top-5 and Top-1 accuracy with Cochran's Q and Holm-adjusted McNemar tests.
- **In plain words**: Doctors often start with a list of possible causes for a patient's illness, and this study asked whether AI chatbots can produce that list. Researchers gave six AI language models anonymised summaries of 50 real hospital patients with infections and checked whether the correct diagnosis appeared among the models' top five suggestions. The models often included the right answer in their list, but they were less consistent at putting it first.
- **Why it matters**: It gives a measured look at whether AI tools can help with infection diagnosis, a field where wrong or late diagnoses matter. The authors themselves say the results support only an assistive role and that more evaluation is needed before clinical use; the small sample (50 cases, single centre) limits how far the findings generalise.
- **Background needed**: - Large language models (LLMs): AI systems trained on text that generate written answers to questions.
- Differential diagnosis: a ranked list of possible causes for a patient's symptoms.
- Top-5 accuracy: the correct diagnosis appears anywhere in the model's five suggestions.
- Top-1 accuracy: the correct diagnosis is the model's single first suggestion.
- Retrospective cross-sectional study: looks back at existing records from a single point of comparison, not a prospective trial.
- Cochran's Q and McNemar tests: statistical tests comparing success rates across models on the same cases; Holm adjustment corrects for making many pairwise comparisons.
- Results: Top-5 accuracy 70% to 86%; Top-1 accuracy for single-diagnosis cases 71% to 84% (no significant overall difference); prioritised accuracy 56% to 72%. No individual pairwise comparison stayed significant after adjustment.
- Note: the model names listed in the text are as given by the authors; the text does not describe how they were accessed or configured in detail. · level: intermediate

<details><summary>Original abstract</summary>

Background: Large language models (LLMs) are increasingly utilized for clinical diagnostic support; however, their proficiency in generating and prioritizing differential diagnoses in infectious disease remains to be established. We evaluated the diagnostic accuracy of six contemporary LLMs (Claude Opus 5.5, DeepSeek V4 Pro, Gemini 4 Argon, Llama 4 Maverick, OpenAI GPT-6 Astra, and Qwen 3.8 Max) using real-world inpatient cases. Methods: This retrospective cross-sectional study included 50 adult patients admitted to a tertiary-care centre in India in 2024. Deidentified clinical summaries were provided to six LLMs, each prompted to generate five ranked differential diagnoses. The primary outcome was Top-5 diagnostic accuracy, defined as the inclusion of the reference diagnosis within the top five suggestions. Secondary outcomes included Top-1 accuracy for single-diagnosis cases (n=38) and Prioritized diagnostic accuracy for both single diagnosis and multiple diagnoses cases (n=50). Model performance was compared using Cochrans Q test and pairwise McNemar tests with Holm adjustment. Results: Top-5 accuracy ranged from 70% to 86% across models, with significant overall differences (Cochrans Q = 19.257; p = 0.002). Single- diagnosis Top-1 accuracy ranged from 71.1% to 84.2%, with no significant overall difference (Q = 6.279; p = 0.28). Prioritized diagnostic accuracy ranged from 56% to 72%, with significant overall differences (Q = 12.391; p = 0.03). No pairwise comparisons remained significant after adjustment for multiple testing. Conclusions: While LLMs frequently included the reference diagnosis among their leading suggestions, their ability to prioritize the correct diagnosis was less consistent. LLMs may serve as adjuncts for generating differential diagnoses, but further evaluations are required to establish their clinical utility.

</details>

### [Spatio-temporal analysis for identification of urban hotspots of dengue transmission in Bengaluru, India: a retrospective study](https://www.medrxiv.org/content/10.64898/2026.12.06.26369746v1)
*Chakraborty, S.; Ishtiaq, F.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.06.26369746 v1 · relevance 0.05

- **In one sentence**: A retrospective spatio-temporal analysis of 19,923 ward-level dengue cases in Bengaluru (2016–2019), using space-time scan statistics and spatial autocorrelation methods (Global Moran's I, LISA, Getis-Ord Gi*), to locate persistent dengue hotspots by seasonal quarter.
- **In plain words**: Dengue is a mosquito-borne viral illness, and this study looks at where in the city of Bengaluru, India, cases cluster over time. Using four years of reported cases broken down by ward and season, the authors found that dengue stayed concentrated in a small group of wards in the central-eastern and south-eastern parts of the city, while outlying wards showed only brief activity. The clusters persisted even in low-transmission periods.
- **Why it matters**: Mapping where transmission persists, rather than where it flares briefly, could help health officials target mosquito control and surveillance at a fine geographic scale. The text argues for moving from city-wide reactive responses to focused, year-round work in hotspot wards, but it does not report whether such targeting actually reduces cases.
- **Background needed**: - Dengue is spread by Aedes mosquitoes and causes fever and sometimes severe illness.
- A "ward" is a small administrative district within a city.
- Hotspot analysis asks whether cases are closer together in space or time than chance would predict.
- Space-time scan statistics search for areas and periods with unusually high case counts.
- Moran's I and LISA measure whether neighbouring areas have similar values; Getis-Ord Gi* flags statistically significant local clusters.
- The study is retrospective: it uses records already collected, not a new trial or intervention.
- The abstract gives no details on climate variables, population data, or the exact statistical thresholds used. · level: intermediate

<details><summary>Original abstract</summary>

Background Seasonal climate variability and intra-urban heterogeneity are reshaping mosquito-borne disease transmission in rapidly urbanising cities. Dengue and other mosquito-borne febrile illnesses impose substantial health and economic burdens in low-resource settings. Bengaluru reports the highest dengue burden in southern India, yet limited fine-scale data constrain identification of transmission zones. Understanding how seasonal climate patterns interact with intra-urban ecological and socio-demographic variability is therefore essential for science-based hotspot identification and targeted, location-specific vector control. Methods We used two complementary approaches to identify high-risk zones, drawing on 19,923 dengue cases reported over four years (2016--2019) at ward level and aggregated by seasonal quarter: (i) space--time scan statistics and (ii) spatial autocorrelation methods -- Global Moran's I, Local Indicators of Spatial Association, and Getis-Ord Gi*. Results Despite inter-annual variability, dengue distribution remained both temporally structured and spatially concentrated within a small subset of wards in the central-eastern and south-eastern areas of the city, while peripheral wards showed only transient activity. Using a multi-validation approach, we identified spatial and temporal clustering of dengue risk by seasonal quarter, including persistence during low-transmission and non-seasonal periods. Conclusions Hotspot wards could be prioritised for year-round dengue surveillance and targeted <Aedes> control. Our findings support a shift from city-wide reactive surveillance to spatially focused strategies aimed at preventing broader urban spread.

</details>

## Public and global health

### [Integrating participatory music into a psychosocial support group for the mental health of Global Majority postnatal women in South East London: intervention co-development and evaluation](https://www.medrxiv.org/content/10.64898/2026.12.08.26369677v1)
*Anstee, L.; Breuer, E.; Graham, B. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.08.26369677 v1 · relevance 0.08

- **In one sentence**: A co-developed, music-plus-discussion group for perinatal mental health among Global Majority women in South East London, piloted with a voluntary sector partner and evaluated with a small uncontrolled sample.
- **In plain words**: This paper looks at mental health support for women from Global Majority backgrounds (a term for groups that are not white British, often used in the UK instead of "ethnic minority") during pregnancy and the first year after birth. The researchers worked with a local charity to design a group that mixes musical activities with guided discussion, then ran it as a 15-month pilot with 31 women. Women reported feeling happier, less isolated and better able to cope, and the number with clinical-level symptoms fell from 60% to 14%.
- **Why it matters**: Mental health inequalities in the perinatal period are a real public health concern, and the paper suggests that culturally grounded, community-based creative support may be acceptable to women who often have limited access to services. The study is small, has no comparison group, and reports a modest-sized analysis on a subset of participants, so the findings are preliminary and should be read as a pilot rather than proof of effect.
- **Background needed**: - Perinatal: the period during pregnancy and roughly the first year after birth.
- Global Majority: a UK term for people from non-white-majority backgrounds, used here to describe the women the study serves.
- Co-development: designing an intervention together with the people who will use it, not just for them.
- Theory of Change: a planning method that maps how an activity is expected to lead to outcomes.
- ReQoL-10: a 10-item questionnaire measuring recovery-focused quality of life; higher scores mean better quality of life.
- Pilot study: a small first trial to test feasibility and acceptability before a larger study.
- Reflexive thematic analysis: a method for finding and interpreting recurring themes in interview and focus-group data.
- Voluntary sector: non-government, charity and community organisations. · level: intermediate

<details><summary>Original abstract</summary>

Women from Global Majority backgrounds in the United Kingdom continue to experience mental health inequalities during the perinatal period, including lower access to services, poorer treatment quality and limited culturally informed support options. Creative interventions, such as musical activities, could offer culturally meaningful community-based support, but they are rarely developed by, with and for Global Majority women. This study aimed to co-develop and evaluate an intervention combining musical activities and facilitated discussion to support the mental health of Global Majority postnatal women living South East London, in collaboration with a local voluntary sector organisation (Mindful Mums, South East London Mind). The co-development process involved eight formative focus groups and interviews (n = 14), three participatory Theory of Change workshops (n = 16) and various stakeholder and facilitator meetings. Six cohorts of the final Tune into Motherhood intervention were delivered over a 15-month pilot to 31 women. Quantitative data was gathered on participants' demographics, Recovering Quality of Life (ReQoL-10) scores, attendance and feedback. One interview and four focus groups were held with intervention participants and facilitators (n = 12) to qualitatively explore their experiences. Women attended an average of three out of five sessions. Results showed a potentially beneficial effect of the intervention on recovery-focused quality of life (t(21) = 3.211, p = .002), as measured on the ReQoL-10. 60% of women had clinical mental health symptoms at the start of the intervention, but this reduced to only 14% of women at the end of the intervention. Descriptive statistics from the feedback forms and a reflexive thematic analysis of the qualitative evaluation data demonstrated the acceptability and diverse benefits of the group, with women feeling happier, better able to cope, less isolated, more confident and equipped with skills to use in their daily life. It was important for participants that the group was exclusively for Global Majority women, was delivered by lived experienced facilitators, involved space for discussions around culture and offered alternative mediums for expression. Several recommendations for improvement were also explored regarding visibility and marketing language. This research demonstrates the potential benefits of participatory music-based interventions that are (1) developed by, with and for Global Majority women and (2) integrated into existing voluntary sector services. Future work could consider these principles during the development of other music-based interventions for perinatal mental health.

</details>

### [Multidimensional health disparities by insurance status among adults in post-conflict Liberia: a cross-sectional study across four counties](https://www.medrxiv.org/content/10.64898/2026.12.04.26369656v1)
*OMISORE, O.; Wollor, B.; Agala, V. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.04.26369656 v1 · relevance 0.08

- **In one sentence**: A cross-sectional survey of 542 adults in four Liberian counties compares health, disability, pain, wellbeing and social participation between people with and without National Health Insurance coverage.
- **In plain words**: Liberia is rolling out a national health insurance scheme after years of conflict, and this study asks whether people who have insurance fare better than those who do not. The researchers surveyed 271 insured and 271 uninsured adults in four counties and measured general health, pain, disability, wellbeing and participation in community meetings. Uninsured adults reported more pain, more difficulty with daily and social functioning, lower wellbeing, and less community-meeting attendance, and these gaps stayed largely the same after accounting for age, sex, education, employment and county.
- **Why it matters**: The study adds local evidence on how insurance coverage relates to several health dimensions at once in a fragile post-conflict health system, which is relevant to how such schemes are designed. Because the design is cross-sectional and the sample was purposively selected, it shows association rather than cause, and the text itself says so.
- **Background needed**: - Cross-sectional survey: a single snapshot in time, so it cannot show that insurance caused the differences.
- National Health Insurance (NHI): a government scheme that pays part of people's health costs.
- Out-of-pocket spending: money patients pay directly at the point of care.
- PROMIS and WHODAS 2.0: standardized questionnaires for general health, pain, and disability.
- WHO-5: a five-item wellbeing questionnaire; a score below a cut-off suggests possible depression.
- Effect size (d, V): a standardized measure of how far apart two groups are; values above about 0.8 are usually considered large. The paper calls the wellbeing gap unusually large for population research.
- Stratified purposive sampling: participants were selected deliberately across groups and sites, not randomly from the population, which limits how widely results generalize. · level: intermediate

<details><summary>Original abstract</summary>

Liberia is implementing a National Health Insurance (NHI) scheme amid a post-conflict reconstruction context characterized by high out-of-pocket expenditure, constrained health-system capacity, and substantial geographic inequality. Empirical evidence on how insurance coverage relates to multidimensional health outcomes in such settings remains limited. This study quantified disparities between insured and uninsured adults across four counties representing Liberia's geographic diversity. A cross-sectional survey was conducted in May 2026 in Montserrado, Margibi, Nimba, and Grand Gedeh counties. Adults aged [&ge;]18 years (n=542; 271 insured, 271 uninsured) were enrolled through stratified purposive sampling at health facilities and community sites. Outcomes were measured with the Patient-Reported Outcomes Measurement Information System (PROMIS) Global Health Scale v1.2 (general health, quality of life, pain), the World Health Organization Disability Assessment Schedule (WHODAS) 2.0 12-item version, and the World Health Organization-Five (WHO-5) Well-Being Index. Social health was measured with the WHODAS 2.0 social items and community-meeting attendance. Groups were compared using t-tests, chi-square tests, and regression models adjusted for age, sex, education, employment, and county. Compared with insured adults, uninsured adults reported more severe pain (PROMIS, d=0.81), greater difficulty on WHODAS 2.0 functioning and social items (d=1.34 to 1.65) and markedly lower wellbeing (WHO-5, d=3.39); 48.0% of uninsured adults, and no insured adult, scored below the WHO-5 screening cut-off. Community-meeting non-attendance was more common among the uninsured (V=0.42). All these differences were statistically significant (p<0.001) and essentially unchanged after adjustment for socio-demographic factors and county. Insurance non-coverage is associated with profound, geographically pervasive multidimensional health disadvantage in post-conflict Liberia. The disparities were unusually large for population health research (WHODAS item-level d=1.34 to 1.65; wellbeing d=3.39); the cross-sectional design cannot establish causation. Findings support inclusive NHI design (informal-sector enrollment pathways; integrated mental-health benefits) and prioritization of Nimba and other geographically disadvantaged counties.

</details>

## Psychiatry and neurology

### [Normobaric Hyperoxia Combined with Intravenous Thrombolysis in Patients with Acute Ischemic Stroke](https://www.medrxiv.org/content/10.64898/2026.12.07.26369812v1)
*Tan, Z.; Liang, Y.; bian, h. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.07.26369812 v1 · relevance 0.12

- **In one sentence**: A protocol-style description of OPENS-3, a planned randomized, open-label, blinded-endpoint trial testing normobaric hyperoxia (breathing high-oxygen air through a mask at normal air pressure) added to standard intravenous thrombolysis in 1,230 patients with acute ischemic stroke, with the 90-day utility-weighted modified Rankin Scale as the primary outcome.
- **In plain words**: Strokes caused by a blocked blood vessel in the brain are often treated with a clot-dissolving drug given through a vein. This study plans to test whether adding a simple treatment, breathing oxygen-enriched air through a face mask, helps patients recover better. The text describes the trial design and how results will be analyzed, but it does not report any results yet.
- **Why it matters**: Stroke disability is common and clot-dissolving drugs do not work for everyone, so a low-cost add-on that could improve recovery would matter if it proves effective. The text is only a design description, so it cannot show whether the treatment works; the outcome is a score that weighs how well patients function in daily life, which is one way of judging recovery.
- **Background needed**: - Acute ischemic stroke: a stroke caused by a blood clot or blockage cutting off blood flow to part of the brain.
- Intravenous thrombolysis (IVT): giving a clot-dissolving drug into a vein, usually within a few hours of symptoms starting.
- Normobaric hyperoxia (NBO): breathing oxygen-enriched air at normal atmospheric pressure, not in a pressurized chamber.
- Randomized controlled trial: patients are assigned by chance to the treatment or control group, so the groups can be fairly compared.
- PROBE design: the randomized trial is open-label (doctors and patients know the assigned treatment) but the people judging outcomes are blinded.
- Modified Rankin Scale (mRS): a 0 to 6 scale of how dependent a person is after stroke; the utility-weighted version gives each level a value reflecting how good that state is.
- Intention-to-treat: results are analyzed according to the group patients were assigned to, whether or not they followed the treatment. · level: research-level

<details><summary>Original abstract</summary>

OPENS-3 is a prospective, multicenter, randomized, controlled, open-label, blinded-endpoint (PROBE) trial involving 1,230 patients with acute ischemic stroke, designed to evaluate the efficacy and safety of normobaric hyperoxia (NBO) combined with standard intravenous thrombolysis (IVT). Participants were randomized in a 1:1 ratio to receive NBO or control treatment. The primary outcome is the utility-weighted modified Rankin Scale (UW-mRS) score at 90 days. Efficacy analyses will follow the intention-to-treat principle, with prespecified statistical methods for primary and secondary outcomes, safety outcomes, and missing data. The trial is registered at ClinicalTrials.gov (NCT05965687).

</details>

### [Loneliness and White Matter Hyperintensity Burden in Older Adults: An Ancillary Study of the ACE Trial](https://www.medrxiv.org/content/10.64898/2026.12.03.26369605v1)
*Chi, Y.; Mizuno, A.; Li, J. et al.* · `psychiatry and clinical psychology` · medRxiv doi:10.64898/2026.12.03.26369605 v1 · relevance 0.07

- **In one sentence**: In 110 dementia-free older adults from the Sex, Equol, and Risk of Alzheimer's study, higher self-reported loneliness was linked to greater white matter hyperintensity volume but not to aortic stiffness, with the link seen in males but not females (interaction not significant).
- **In plain words**: This study asks whether feeling lonely is tied to changes in the brain's small blood vessels or to stiffening of the body's main artery, in people in their early seventies without dementia. The researchers measured loneliness with a questionnaire, counted white matter spots seen on brain MRI scans, and measured artery stiffness by pulse wave speed. Greater loneliness was associated with more white matter spots, but not with artery stiffness.
- **Why it matters**: Loneliness is a factor that might be changed, unlike age or genes, so an association with brain small-vessel damage is worth attention. The authors themselves note the design cannot show cause and effect, and the sex-specific result is not confirmed by a formal test of difference, so it should be treated as preliminary.
- **Background needed**: - White matter hyperintensities (WMH): bright spots on brain MRI scans that reflect damage to small blood vessels; more spots are linked to stroke risk and cognitive decline.
- Cerebral small vessel disease (SVD): disease of the tiny vessels that supply deep brain tissue.
- Pulse wave velocity (cfPWV): a measure of how fast a pressure wave travels along the aorta; faster speed means a stiffer artery.
- Loneliness scale (UCLA Version 3): a standard questionnaire measuring subjective feelings of loneliness, which is different from living alone.
- Regression adjustment: a statistical method that accounts for other factors such as age, blood pressure, and diabetes so the loneliness link can be isolated.
- Cross-sectional study: data collected at one point in time, so it shows association, not that loneliness causes brain changes.
- APOE ε4: a gene variant that raises Alzheimer's risk. · level: intermediate

<details><summary>Original abstract</summary>

Loneliness is a potentially modifiable psychosocial risk factor for brain aging in late life. White matter hyperintensities (WMH) reflect cerebral small vessel disease (SVD), whereas carotid-femoral pulse wave velocity (cfPWV) reflects aortic stiffness. In this study, we investigated whether loneliness is associated with SVD, aortic stiffness, or both in older adults without dementia. We studied 110 participants (mean age 71.1 {+/-} 4.7 years, 52% male) from the Sex, Equol, and Risk of Alzheimers study. Loneliness was assessed with the UCLA Loneliness Scale Version 3. WMH volume was quantified from T2-weighted FLAIR images using a transformer-based U-Net model, normalized to intracranial volume, and natural log-transformed; cfPWV was measured with the SphygmoCor XCEL system. Multivariable linear regression related loneliness to each outcome, adjusting for age, sex, race, BMI, education, hyperlipidemia, hypertension, diabetes, and APOE {varepsilon}4 status. Higher loneliness was associated with greater WMH volume ({beta} = 0.027, 95% CI [0.004, 0.050], P = 0.021), and this persisted under full adjustment ({beta} = 0.029, 95% CI [0.006, 0.051], P = 0.012). Loneliness was not associated with cfPWV (adjusted {beta} = -0.028, 95% CI [-0.060, 0.005], P = 0.093). Sex-stratified analyses showed a significant association in males ({beta} = 0.052, P < 0.001) but not females ({beta} = 0.002, P = 0.939). The sex-by-loneliness interaction was not significant (P = 0.170). Loneliness was associated with WMH, identifying loneliness as a potential modifiable risk factor for cerebral small vessel disease. Longitudinal and interventional studies are warranted to determine whether reducing loneliness mitigates WMH progression.

</details>

## Oncology

Nothing notable this time.

## Health informatics and medical AI

### [A Modular Multiagent AI Explanation Framework and Causal Association Study for Risk Analysis of Alzheimer's Disease](https://www.medrxiv.org/content/10.64898/2026.12.05.26369743v1)
*Chen, S.; Mostafa, F.* · `health informatics` · medRxiv doi:10.64898/2026.12.05.26369743 v1 · relevance 0.07

- **In one sentence**: A cross-sectional study of 2,149 adults aged 60 to 90 that compares machine learning classifiers for Alzheimer's diagnosis, explains them with SHAP, tests lifestyle associations with double machine learning, and bundles these steps into a modular (non-LLM) analysis pipeline.
- **In plain words**: Researchers used a public dataset of about 2,100 older adults to see how well computer models can tell who has Alzheimer's disease, and which factors drive those predictions. They also checked whether everyday lifestyle factors were linked to the disease after accounting for other differences between people. The best models were accurate on the test data, with cognitive and daily-function measures standing out as the main predictors, while the lifestyle analysis gave no clear extra evidence.
- **Why it matters**: It is a careful attempt to separate what predicts Alzheimer's from what might be changed by lifestyle, which matters for clinical decision-support tools. The text reports only a single dataset and a cross-sectional design, so the results show association and predictive accuracy, not that the framework helps patients in practice.
- **Background needed**: - Alzheimer's disease: the most common cause of dementia, a progressive loss of memory and thinking.
- Machine learning (ML): computer methods that learn patterns from data to make predictions, here used to classify diagnosis.
- AUROC / AUPRC: scores (0 to 1) for how well a model ranks people with versus without the disease; higher is better.
- SHAP: a method that estimates how much each input pushed an individual prediction up or down.
- Explainable AI (XAI): techniques that make model decisions understandable to people.
- Double machine learning (DML): a statistical approach that uses machine learning to adjust for many confounding variables before estimating an association.
- Cross-sectional study: data collected at one point in time, so it cannot establish cause and effect over time.
- "Multiagent" here means a set of predefined software steps, not autonomous AI agents or large language models. · level: intermediate

<details><summary>Original abstract</summary>

Importance: Alzheimer's disease (AD) is the leading cause of dementia worldwide and represents a major public health challenge. Although machine learning (ML) models can achieve strong predictive performance, prediction alone does not distinguish clinical predictors from potentially modifiable factors. Clinical translation therefore requires transparent risk stratification, individualized explanation, and integration of complementary statistical, predictive, and causal association analyses within an interpretable framework. Objective: To develop and validate ML models for AD classification, identify global and patient-specific determinants using explainable artificial intelligence (XAI), evaluate covariate-adjusted associations of lifestyle exposures using double machine learning (DML), and integrate these components within a modular multiagent analytical framework. Methods: This cross-sectional study analyzed a publicly available dataset of 2,149 individuals aged 60 to 90 years. The primary outcome was binary AD diagnosis. Model performance was evaluated using AUROC, AUPRC, sensitivity, specificity, precision, F1 score, and accuracy. Risk factor analyses incorporated LASSO, Elastic Net, Random Forest, Gradient Boosting, and SHAP. Cross fitted DML with Random Forest nuisance models evaluated lifestyle-related associations. The multiagent framework comprised coordinated analytical modules for data preprocessing, model development and evaluation, risk factor identification, explainability, and causal-association assessment; these modules were predefined computational components rather than autonomous or large language model--based agents. Results: Gradient Boosting achieved the highest predictive performance (AUROC, 0.946; 95 % CI, 0.92 to 0.97; AUPRC, 0.938), while Random Forest demonstrated comparable discrimination (AUROC, 0.943; 95 % CI, 0.91 to 0.97) and the highest specificity (0.971). Functional Assessment, activities of daily living (ADL), MMSE, Memory Complaints, and Behavioral Problems consistently emerged as dominant predictors across ML and explainability analyses. SHAP demonstrated substantial patient-level heterogeneity despite stable global feature rankings. DML did not identify complementary evidence regarding associations between lifestyle exposures and AD related outcomes. The coordinated multiagent framework integrated population level prediction, individualized explanation, and lifestyle association evidence while preserving the distinction between predictive importance and potential modifiability. Conclusions: The framework combines population-level predictive performance with patient specific explanations and complementary lifestyle association analyses, supporting development of reproducible and clinically interpretable decision-support approaches.

</details>

### [Speech recognition models standardize developmental grammatical forms: a benchmark and a CPU-only model for child language sample analysis](https://www.medrxiv.org/content/10.64898/2026.12.04.26369696v1)
*Adhikari, S.; Peng, B.; Guo, Y. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.04.26369696 v1 · relevance 0.03

- **In one sentence**: A benchmark (ChildLSA-Bench) and a CPU-only system (Phenome) test whether speech recognizers keep children's developmental grammatical errors when transcribing English speech read by Mandarin-speaking children, with results reported on synthesized speech and held-out speakers.
- **In plain words**: Speech-to-text tools are being considered to speed up transcribing children's speech for language assessment, but these tools were mostly trained on adult speech and may quietly "correct" a child's mistakes, such as saying "goed" as "went". This paper builds a test that checks whether recognizers keep those developmental forms, and it describes a small system designed to run on ordinary computer processors that does better on that check. The authors report that general-purpose recognizers often standardized over-regularized forms like "goed" while mostly keeping omitted words, and that ordinary word error rate does not reveal this.
- **Why it matters**: Clinicians and researchers rely on transcripts that keep errors exactly as spoken, so a recognizer that silently fixes them could distort language sample analysis. The paper's point that word error rate misses this loss, and its call for direct tests of developmental forms, may matter for any use of ASR in speech-language assessment. The results come from synthesized voices and an unvalidated coding setup, and the authors themselves say validation on samples coded by speech-language pathologists is still the next step.
- **Background needed**: - Language sample analysis (LSA): recording and transcribing a child's speech to measure grammar and language development; transcripts must keep errors.
- Automatic speech recognition (ASR): software that converts speech to text.
- Word error rate (WER): share of words an ASR system gets wrong; a common but coarse accuracy score.
- Overregularization: applying a regular rule to an irregular word (e.g., "goed"), a normal stage in child grammar.
- Omitted copulas/auxiliaries: dropping small words like "is" or "did" in speech.
- Speaker attribution: deciding which speaker (child or adult) said each part of a recording.
- Overlapping speech and degraded speech detection: flagging parts of a recording where voices overlap or audio quality is poor.
- Kullback-Leibler (KL) penalty: a training term that keeps a fine-tuned model close to its original version.
- CPU-only: runs on ordinary processors without a graphics card.
- Speech-language pathologist (SLP): a clinician who assesses and treats speech and language disorders. · level: research-level

<details><summary>Original abstract</summary>

Background. Language sample analysis (LSA) depends on transcripts that keep a child's grammatical errors exactly as spoken. Automatic speech recognition (ASR) could shorten transcription, but recognizers trained mostly on adult speech may replace developmental forms such as goed with standard ones. Methods. ChildLSA-Bench uses English prompts read by Mandarin-speaking children aged 6 to 15 years, developmental forms spoken by synthesized voices, and only speakers held out from training. It scores word error rate (WER), retention of developmental grammatical forms, child-adult speaker attribution with and without a shared recording channel, and detection of overlapping and degraded speech. Phenome runs on two CPU cores and combines a WavLM-based acoustic model with phone, speaker and intelligibility heads; a Whisper-large-v3-turbo recognizer adapted with a Kullback-Leibler (KL) penalty toward its base model; and a reconciler whose rules restore developmental forms that the decoded phones support. We compared it with six open recognizers, two speaker-embedding systems and two single-setting ablations. Results. Across six comparison recognizers, 23 of 60 overregularized past-tense forms and 17 of 36 overregularized plurals survived in clean synthesized speech, against 66 of 72 omitted copulas or auxiliaries and all 36 uninflected verbs. Each recognizer kept 52 to 68 of 78 scored forms, and no system changed a form in 40 adult control utterances. Phenome's adapted recognizer kept 63 (base model 60), and Phenome kept 70 with the reconciler, whose rules name these words. On 40 unseen forms, Phenome kept 14 and 18 with two speech synthesizers, and the comparison recognizers 5-13 and 4-21. Phenome's child WER was 17.22% (base model 13.97%); without the KL penalty it kept the same 70 forms at 14.35%. With a shared recording channel, attribution accuracy fell from 90.0% to 61.2% for ECAPA-TDNN and from 100.0% to 95.0% for WeSpeaker; Phenome's speaker head kept 99.0%. Phenome detected overlapping speech in simulated dialogues (frame-level F1 0.82; energy baseline 0.17) and degraded child speech (area under the ROC curve 0.997), using 2,549.0 MB on two CPU cores. Conclusions. General-purpose recognizers standardized children's overregularized forms while keeping omissions, a loss that WER does not show, so ASR for LSA needs a direct test of developmental forms. Child-adult attribution benchmarks built from different corpora should match recording channels. The next step is validation on language samples coded by speech-language pathologists.

</details>

## Econometrics and applied economics

### [Generalized Covariance Online Estimator and Sample Split Inference](https://arxiv.org/abs/2612.10038)
*Joann Jasiak, Aryan Manafi Neyazi* · `econ.EM` · arXiv:2612.10038v1 · relevance 0.07

- **In one sentence**: The paper proposes an online, stochastic-gradient-descent version of a generalized covariance estimator for dynamic nonlinear models, plus a sample-split test whose statistic is asymptotically chi-squared for stored multivariate time series and adjusted for departures from that distribution in streaming settings.
- **In plain words**: Many economic and financial data sets arrive continuously, and standard statistical methods need the whole data set at once. This paper develops a way to fit time-dependent nonlinear models and test them as data stream in, by updating estimates step by step rather than all at once. The authors also describe a test that splits the data into partly overlapping training and test parts to check the model.
- **Why it matters**: Real-time analysis of large streaming data is increasingly important in economics and finance, and the paper offers a way to attach formal tests to such analysis. The text only describes the approach and simulation illustrations, so its practical performance and how it compares with existing methods cannot be judged from this summary alone.
- **Background needed**: - Estimator: a rule for computing model parameters from data.
- Nonlinear dynamic model: a model where current values depend on past values in a non-proportional way, as in many time series.
- Stochastic gradient descent (SGD): an iterative method that updates estimates using one observation or small batch at a time, useful for streaming data.
- Generalized covariance (GCov) test: a test of whether a model's leftover errors are unrelated across time and variables, based on their covariances.
- Chi-squared distribution: a standard reference distribution for test statistics, used to get p-values.
- Sample split: dividing data into a training part to fit the model and a test part to check it, to avoid biased conclusions. · level: research-level

<details><summary>Original abstract</summary>

We introduce a Generalized Covariance Online (GCovOnline) estimator with Stochastic Gradient Descent (SGD) algorithm for the estimation of dynamic nonlinear models from streaming and potentially large datasets in real time. For online inference, we propose a sample split-based Generalized Covariance (GCov) test with a test statistic computed from partially overlapping training and test sets. In application to collected and stored datasets of observations on multivariate time series, this method provides GCov test statistics with a known limiting $\chi^2$ distribution for any consistent estimator of the model. In online applications to streaming data, the sample split improves the inference and adjusts the online GCov test statistic for departures from the limiting $\chi^2$ distribution. The approach is illustrated by simulations.

</details>

### [Exposed does not mean hosed: understanding AI potential at work](https://arxiv.org/abs/2612.11288)
*Morgan R. Frank, Daniel Rock, Matthew Beane et al.* · `econ.GN` · arXiv:2612.11288v1 · relevance 0.07

- **In one sentence**: A Perspective arguing that AI exposure measures are often over-read as job-loss forecasts, diagnosing four measurement failures and proposing a research agenda that links exposure to adoption, task change, job restructuring and job loss.
- **In plain words**: Many news stories and policy debates treat "AI exposure" scores, which rate how much of a job's work AI could in principle do, as proof that AI will eliminate jobs. This paper argues that such scores only show where work could change, not whether, when or how it will change. The authors list four common problems with how these measures are built and described, suggest more careful ways to measure them, and outline research questions and guidance for policymakers and the public.
- **Why it matters**: Exposure scores feed into public and policy conversations about AI and employment, so misreading them can shape decisions. The paper's main point, that exposure is an input to analysis rather than a forecast, is a useful check for anyone reading claims about AI and jobs; the text itself does not report new empirical results.
- **Background needed**: - AI exposure measure: a score estimating how much of a job's tasks overlap with what AI systems can do. It describes possibility, not outcome.
- Task-based view of work: jobs are seen as bundles of tasks, which can be changed, automated, or left alone separately.
- Adoption: whether and how firms and workers actually use a technology, which depends on cost, regulation, skills and organisational choices.
- Uncertainty interval: a range of plausible values around an estimate, rather than a single number.
- Semantic similarity: a measure of how closely the meaning of task descriptions matches AI capabilities, usually on a continuous scale.
- Perspective article: an expert opinion and agenda piece, not an empirical study. · level: intermediate

<details><summary>Original abstract</summary>

AI exposure measures are widely cited in media and policy discussions as evidence that AI will eliminate jobs, but this reading goes well beyond what they show. Exposure indicates where work could change, not whether, when or how change will occur. In this Perspective, we diagnose four failure modes in how exposure is measured and communicated: ambiguity about what is being measured, unquantified uncertainty, restrictive representations of work and the omission of adoption context. We describe what better measurement looks like, including activity-based representations of work, continuous semantic measures of how closely tasks overlap with AI capabilities, and uncertainty intervals. We then set out a research agenda linking exposure to adoption, task change, job restructuring and job loss, and offer guidance for policy makers and the public on reading exposure evidence. Exposure measures are valuable inputs to downstream analysis, but they are not stand-alone forecasts of wages, employment or training needs.

</details>

## Economic theory

### [Monopoly Pricing when Consumers Use a Misspecified Model](https://arxiv.org/abs/2612.09213)
*Parco Wong* · `econ.TH` · arXiv:2612.09213v1 · relevance 0.05

- **In one sentence**: A monopolist facing consumers who evaluate quality with a misspecified utility model and learn from market feedback (Berk-Nash equilibrium under vanishing experimentation) chooses prices against the worst equilibrium payoff, showing that misspecification can make pooling on the low-quality product optimal and lift profit above the correctly specified benchmark.
- **In plain words**: This paper studies how a seller should price when buyers judge product quality using a simplified, partly wrong mental model of what they value, and they adjust their view based on what they see in the market. The author shows that, under this kind of learning, the seller may do better by offering the low-quality product to everyone rather than separating buyers by quality, so profit can exceed what it would be if buyers understood the market correctly. The text also points to two features, the perceived markup needed to keep buyers willing to pick the intended product and how spread out buyers' perceived utility is across purchases, as shaping the seller's profit.
- **Why it matters**: It challenges the standard assumption that a seller does best when buyers have correct beliefs, which matters for pricing, quality screening, and consumer-protection questions. The text does not show how broadly the result applies beyond its examples, so its reach should be judged from the full paper.
- **Background needed**: - Monopoly screening: a seller offers a menu of products or prices so different buyer types choose different options; "pooling" means all types get the same option.
- Misspecified model: a belief about how utility works that leaves out or distorts something real.
- Berk-Nash equilibrium: a solution concept where agents hold beliefs that best fit the data they could observe, given their (possibly wrong) model; "vanishing experimentation" means they stop exploring alternatives over time.
- Incentive compatibility: a condition that each buyer type prefers the option meant for it.
- Worst equilibrium payoff: when several equilibria exist, the seller is assumed to plan for the least favorable one. · level: research-level

<details><summary>Original abstract</summary>

Consumers often evaluate product quality using a misspecified utility model and learn from market feedback. I study a monopolist's screening problem in which consumers' beliefs are determined by a Berk-Nash fit under vanishing experimentation, while the monopolist chooses prices based on the worst equilibrium payoff. Misspecification can make pooling on the low-quality product optimal and raise profit above the correctly specified benchmark. The examples show how the perceived incentive-compatible markup and the dispersion of perceived utility across equilibrium purchases shape profit.

</details>

### [The Calculus of Majority Correctness under Organized Influence and Peer Communication](https://arxiv.org/abs/2612.11534)
*Dan Braha, Marcus A. M. de Aguiar* · `physics.soc-ph` · arXiv:2612.11534v1 · relevance 0.04

- **In one sentence**: A zealot-contrarian voter model extends Condorcet majority-correctness analysis to electorates where votes are shaped by organized camps and peer imitation or opposition, with stationary vote-count results for fully mixed electorates and network simulations.
- **In plain words**: The paper asks how often a majority vote gets the "right" answer when voters are pushed by organized groups and by their peers, rather than deciding independently on private information. The authors model voters who imitate or oppose what others around them promote, with two camps: one backing a public-interest option and one backing a rent-generating option. They derive the long-run distribution of vote counts for well-mixed electorates and compare the results with a benchmark where peers do not interact.
- **Why it matters**: The work examines how organized influence and social communication jointly shape collective decisions, a question relevant to political economy and institutional design. The text reports that peer communication pulls majority correctness toward one half and that outcomes depend on which option the influence favors, but the wider policy implications are not spelled out in the text and should be read cautiously.
- **Background needed**: - Condorcet jury theorem: the idea that a majority of independent voters, each slightly better than chance, is very likely to be right. This paper drops the assumption of independent private information.
- Majority correctness: the probability that the majority picks the better alternative.
- Zealots and contrarians: voters who always hold a fixed position (zealots) or tend to oppose the prevailing view (contrarians), here linked to camp influence.
- Rent-generating alternative: an option that benefits a special interest at the public's expense.
- Fully mixed electorate: a setting where every voter is equally likely to interact with every other, so the population is well mixed.
- Stationary distribution: the long-run pattern of vote counts that the process settles into.
- Network simulations: computer experiments on voters connected by specific communication structures. · level: research-level

<details><summary>Original abstract</summary>

We extend the Condorcet majority-correctness framework to decisions influenced by organized advocacy and peer communication, without independent private information. Our zealot--contrarian voter model allows decision makers to imitate or oppose positions promoted by peers and competing camps supporting public-interest and rent-generating alternatives. For fully mixed electorates, we derive the stationary vote-count distribution and establish that majority rule amplifies individual voters' tendency toward either alternative, despite dependence among votes. Compared with a no-peer-interaction benchmark, peer communication moves majority correctness toward one half. It reduces correctness when organized influence and voters' responses favor the public-interest alternative, but partially limits capture or backlash when they favor the rent-generating alternative, without reversing that disadvantage. With camp weights held fixed as a fully mixed electorate grows, individual and majority correctness converge to one half under every fixed departure from full conformity. Under full conformity, the stronger camp's advantage persists. Network simulations show that greater independence among votes can improve or worsen majority correctness depending on which alternative the influence process favors. The electronic supplementary material extends the analysis through five numerical studies of influence and network structure and derives complete graph limits when camp influence grows with electorate size. These findings clarify how organized influence, behavioral responses, and communication networks jointly affect collective decisions.

</details>

## Game theory and algorithmic economics

### [Stand-By Transactions: A Counter-Side to Priority Gas Auctions on Arbitrum One](https://arxiv.org/abs/2612.08631)
*Duanyang Dan Guo (TLM Labs), Fan Zhang (Yale University), Brian Zhu (Columbia University)* · `cs.GT` · arXiv:2612.08631v1 · relevance 0.08

- **In one sentence**: The paper proposes "stand-by" transactions on Arbitrum One that receive a rebate for waiting through base-fee spikes, extending the priority-fee scale below zero, with claimed proofs of no displacement of normal transactions, a bounded quota, a non-drainable reserve, and no party made worse off.
- **In plain words**: On Arbitrum One, a blockchain network, users pay a priority fee to have their transactions processed sooner, and the fee can only go up from zero. When the base fee spikes, some senders who could wait are priced out and may leave the chain. This paper proposes a second class of "stand-by" transactions that run after all normal ones and, if they are held through a spike, get a partial refund of the base fee, so waiting can actually earn money.</plain>
<parameter name="why">It is a design proposal for how a fee market could price waiting as well as urgency, which matters for keeping users on a chain during congestion. The text itself is only the abstract, so how well the claimed guarantees hold in practice, and whether the scheme is adopted, is not something it establishes.</plain>
<parameter name="background">- Blockchain "gas": the unit of computing work each transaction uses.
- Base fee: a network-set price per unit of gas that rises and falls with demand.
- Priority fee (tip): an extra amount a sender pays to get earlier processing.
- Priority gas auction: a bidding contest where senders outbid each other to go first.
- Layer 2 (L2) rollup: a secondary chain that processes transactions off the main Ethereum chain and posts results back to it.
- Mechanism design: designing rules so that participants' best strategy leads to the intended outcome.
- "Metered" vs "unmetered" gas here refers to two accounting pools; the abstract does not give full details of how they work.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Under Arbitrum One's priority gas auction, a sender's effective priority fee lies in $[0,\infty)$: it can bid without limit to go earlier, but the scale stops at zero, so none can offer to go later for a lower price. Because the base fee is volatile, with spikes, a sender that could wait but cannot afford a spike is priced out and may move to another chain. We extend the scale below zero. Stand-by transactions run after every normal transaction and, when held through a spike, are paid a rebate of up to a fraction $\zeta < 1$ of the base fee $b$, so their effective priority fee lies in $[-\zeta b, 0]$. To our knowledge this is the first scheme that gives an L2 rollup's priority fee a negative side. It rests on dividing gas into two camps: metered gas, from normal transactions, sets the base fee as today; unmetered stand-by gas does not, and is limited to a quota of the slack metered gas leaves. Stand-by senders are the counter-side to priority bidders: they supply slack when it is scarce, and the rebate pays them for it. We prove that stand-by transactions displace no normal transaction: every block has the same base fee and the same normal transactions, in the same order, with the same tips and execution, as the same block, from the same history, without stand-by transactions, under any demand. We also prove that the quota keeps every window within its target, that the reserve cannot be drained at a profit, and that no party is worse off in any block, given its history.

</details>

### [A Two-Sided Market for Priority after a PropAMM Update on Ethereum: Empirical Evidence and Design](https://arxiv.org/abs/2612.08618)
*Duanyang Dan Guo, Fan Zhang, Brian Zhu* · `cs.GT` · arXiv:2612.08618v1 · relevance 0.07

- **In one sentence**: An empirical study of a market-maker-quoted on-chain trading venue (PropAMM) on Ethereum, measuring how takers pay through spreads and builder payments, and proposing a builder-run auction that sells execution priority after a maker's quote update.
- **In plain words**: The paper looks at a type of decentralized exchange on Ethereum where a market maker posts price quotes that trades use, and where the block builders who assemble transactions decide the order in which trades run. Using about 93,000 trades over 30 days, the authors measure what traders actually pay, both through price spread and through payments to builders. They also propose an auction in which traders bid for an early place in line, while traders willing to wait name the smallest rebate they would accept for going later.
- **Why it matters**: Who gets served first on a blockchain, and what that position is worth, is a live question for decentralized trading. The paper offers a concrete market design for selling that position, though its claims rest on one chain, one 30-day window, and the authors' own decoder and estimates.
- **Background needed**: - Ethereum: a public blockchain where transactions are grouped into blocks.
- Block builder: the party that assembles a block and chooses transaction order, often paid by traders for inclusion and priority.
- Automated market maker (AMM): an on-chain exchange that sets prices by formula or by quotes, instead of an order book.
- PropAMM: a venue where the market maker signs and posts its own price quotes, which trades then use.
- Basis point (bp): one hundredth of a percent; 1.04 bp is about 0.0104%.
- Spread/execution cost: the gap between the price a trader gets and a reference price.
- Priority/ordering: the position of a trade within a block, which can affect the price it receives.
- Mechanism design and auctions: rules for allocating a scarce good (here, earlier execution) based on bids. · level: research-level

<details><summary>Original abstract</summary>

A PropAMM is an on-chain trading venue where the market maker provides quotes to incoming orders through signed updates. On Ethereum, block builders place the maker's latest quote update ahead of the swaps that use it. Over 30 days and nearly 93,000 fills, we measure what takers pay on Ethereum, with a decoder we build and release as open source. For quiet flow, a single-swap transaction costs 0.47 bp in spread and 0.57 bp in builder payments, for a combined cost of 1.04 bp, below costs for similar flow on Uniswap v3 for trades under \$100,000. A trade's position after the update matters for both execution prices and builder payments: a later fill's execution cost rises by 0.08 to 0.66 bp, depending on the venue, per \$10,000 traded ahead of it. Across neighboring fills, the earlier transaction pays the builder more in 44% of pairs examined and less in 25%. One payment to the builder buys both inclusion and priority, so a taker that trades later can at best pay less; it is never paid for waiting. We propose a market for execution priority after a maker update, run by the builder under rules the maker publishes. Takers valuing early positions place bids for priority, while takers willing to trade later post a minimum rebate they would accept for giving up priority. The bids fund the rebates, so takers that wait are paid for it, and the builder keeps the rest. The auction can run alongside existing builder arrangements, giving makers a way to reach additional builders and to negotiate the volume fee with them. We use observed payments to estimate how much additional volume an incumbent builder such as Titan would need to be better off by adopting the auction.

</details>

## Mathematical finance

### [A High-Order Compact ADI--IMEX Penalty Method for American Put Option Pricing under the Bates Stochastic Volatility Jump-Diffusion Model](https://arxiv.org/abs/2612.10106)
*Neda Bagheri Renani, Daniel Sevcovic* · `q-fin.PR` · arXiv:2612.10106v1 · relevance 0.12

- **In one sentence**: A numerical scheme combining a fourth-order compact finite-difference discretization, Douglas-type ADI splitting, IMEX treatment of the jump term, and a Moreau-Yosida penalty for early exercise, applied to American put options under the Bates stochastic-volatility jump-diffusion model, with a conditional epsilon-convergence result for a fixed-data auxiliary problem.
- **In plain words**: This paper is about computing prices for American put options, contracts that let the holder sell an asset at a fixed price at any time up to an expiry date, when the asset's price both jumps suddenly and has a randomly changing volatility. The authors build a faster, more accurate numerical method for these prices, and they check it on a smooth test function and against known European prices. They also report that American prices show sensitivity to grid resolution and small violations of the early-exercise limits, and they state that the paper does not prove a general convergence order for the full scheme.
- **Why it matters**: Pricing American options under realistic jump and volatility models is computationally demanding, so more accurate and efficient numerical methods have practical value for finance. The paper is candid that its theory is partial and its American results show grid sensitivity, so it is best read as a methods development rather than a settled answer.
- **Background needed**: - American put option: a contract that can be exercised early, so its price must respect a floor set by immediate exercise (the "obstacle").
- Stochastic volatility: the asset's volatility is itself random and changes over time (Heston model).
- Jump-diffusion: asset prices move continuously but also jump suddenly; the Bates model combines both with stochastic volatility.
- Partial integro-differential equation: a pricing equation mixing rates of change, second derivatives, and an integral term capturing jumps.
- Finite-difference grid: the continuous problem is approximated on a mesh of points; "grid refinement" means using finer meshes to see whether results settle.
- ADI / IMEX splitting: techniques that split a multi-dimensional problem into simpler one-direction steps and treat some terms explicitly for speed.
- Penalty method: enforces the early-exercise constraint by adding a large penalty term rather than solving a constrained problem directly.
- Epsilon-convergence and M-matrix: a stability condition on the discrete operator used in the proof; the result holds only under this stated assumption. · level: research-level

<details><summary>Original abstract</summary>

We develop a high-order compact ADI-IMEX penalty method for pricing American put options under the Bates stochastic-volatility jump-diffusion model. After applying a logarithmic transformation in the asset price and reversing time, the pricing problem is formulated as a two-dimensional obstacle partial integro-differential equation. The local differential operator is discretized by a fourth-order compact finite-difference scheme, while time integration is implemented through a Douglas-type ADI splitting for the directional local terms. The nonlocal jump term is explicitly treated and the early-exercise constraint is enforced through a monotone Moreau-Yosida-type penalty formulation. At the theoretical level, we establish a conditional $\varepsilon$-convergence result for an auxiliary one-step penalized problem with fixed data, under an explicit $M$-matrix assumption on the discrete local operator. An independent smooth-function test illustrates the fourth-order spatial accuracy of the local compact operator. European Bates prices are compared with Fourier-inversion reference values, while American Heston and American Bates prices are examined through grid refinement. The results reveal grid sensitivity and small violations of finite-penalty obstacles. They do not establish a general convergence order for the complete Douglas ADI-IMEX penalty scheme.

</details>

### [Spectral pricing of Parisian options under piecewise-constant local volatility](https://arxiv.org/abs/2612.09863)
*Andrey Itkin* · `q-fin.PR` · arXiv:2612.09863v1 · relevance 0.10

- **In one sentence**: Spectral (Fourier and Chebyshev-based) numerical methods are developed for pricing cumulative and consecutive European Parisian options under piecewise-constant local volatility, with a Volterra-equation reduction for the consecutive case and convergence and comparison results.
- **In plain words**: This paper is about pricing a type of financial contract, a Parisian option, which pays off only if an asset's price stays beyond a barrier for a continuous stretch of time. The authors build two numerical pricing methods for this contract, with volatility (how jumpy the price is) allowed to vary in steps across price levels and time. They report that the cumulative-time method is competitive in accuracy with standard finite-difference and Markov chain methods, and that the consecutive-time method is substantially faster at comparable accuracy.
- **Why it matters**: Pricing these path-dependent contracts accurately and quickly is a known computational challenge in quantitative finance, so faster methods with stated accuracy comparisons are of practical interest to specialists. The text does not indicate applications beyond option pricing.
- **Background needed**: - Option: a contract giving the right, not the obligation, to buy or sell an asset at a set price (strike) on a set date.
- Barrier option: pays off depending on whether the price crosses a set level.
- Parisian option: triggered only if the price stays past the barrier for a continuous period (the "Parisian duration"), not just touching it.
- Local volatility: a model where the price's randomness depends on the current price and time; here it is piecewise constant, meaning it takes fixed values on blocks of price and time.
- Spectral method: approximates a solution using smooth basis functions (such as Fourier or Chebyshev series), often very accurate for smooth problems.
- Volterra equation: an equation whose unknown at one time depends on its past values through an integral; a weakly singular kernel means the integrand blows up mildly at the start.
- Finite-difference and Markov chain methods: standard numerical approaches that discretize the price and time grid. · level: research-level

<details><summary>Original abstract</summary>

We develop spectral methods for pricing cumulative and consecutive European Parisian options under local volatility that is piecewise constant in price and time. Exploiting the layered structure of the diffusion, we propose two constructions. For cumulative contracts, Fourier transformation in occupation time combined with multidomain Chebyshev approximation reduces the pricing problem to a family of one-dimensional problems with banded spatial systems. For consecutive contracts, spectral representations of first-passage probabilities yield a scalar Volterra equation for the barrier value. We establish a comparison principle and, for zero drift, prove well-posedness of the equation and identify its unique solution with the probabilistic barrier value. We characterize the leading square-root term at the onset of possible knockout and establish regularity of the residual. A numerical scheme treating the weakly singular kernel exhibits approximately second-order temporal convergence. Both pricing constructions accommodate nonzero drift and permit computational reuse across strikes, Parisian durations and maturities. Comparisons with finite-difference and continuous-time Markov chain implementations demonstrate the competitiveness of the cumulative method and substantial computational advantages for consecutive contracts at comparable accuracy.

</details>

## Financial markets

### [FinEntity: Entity-level Sentiment Classification for Financial Texts](https://arxiv.org/abs/2310.12406)
*Yixuan Tang, Yi Yang, Allen H Huang et al.* · `cs.CL` · arXiv:2310.12406v1 · relevance 0.09

- **In one sentence**: The paper introduces FinEntity, a public dataset of financial news with named financial entities annotated for positive, neutral, or negative sentiment, benchmarks BERT, FinBERT and ChatGPT on it, and includes a cryptocurrency monitoring case study.
- **In plain words**: Financial news often mentions several companies or assets at once, and the overall tone of an article may not reflect how it feels about each one. This paper builds a labeled collection of financial news where each named entity is marked with the sentiment directed at it. The authors then test several existing language models on the task and show a short example of using the data to track sentiment around cryptocurrencies.
- **Why it matters**: Entity-level sentiment is a more precise signal than whole-document sentiment for anyone tracking how markets view specific firms or assets. The text says no public dataset for this task existed before, so the release may be useful for future research, though the text gives no evidence of its impact beyond the benchmarks shown.
- **Background needed**: - Sentiment analysis: automatically labeling text as positive, neutral, or negative.
- Entity-level sentiment: the tone aimed at one specific named thing (e.g., a company) rather than the whole text.
- Pre-trained language models: AI models first trained on large text collections, then adapted to a task. BERT is a general one; FinBERT is adapted to financial text.
- ChatGPT: a general-purpose large language model, here tested as a classifier.
- Benchmarking: comparing several models on the same labeled data to see how well each performs.
- Annotation: human labelers marking the entity spans and their sentiment to create ground truth. · level: intermediate

<details><summary>Original abstract</summary>

In the financial domain, conducting entity-level sentiment analysis is crucial for accurately assessing the sentiment directed toward a specific financial entity. To our knowledge, no publicly available dataset currently exists for this purpose. In this work, we introduce an entity-level sentiment classification dataset, called \textbf{FinEntity}, that annotates financial entity spans and their sentiment (positive, neutral, and negative) in financial news. We document the dataset construction process in the paper. Additionally, we benchmark several pre-trained models (BERT, FinBERT, etc.) and ChatGPT on entity-level sentiment classification. In a case study, we demonstrate the practical utility of using FinEntity in monitoring cryptocurrency markets. The data and code of FinEntity is available at \url{https://github.com/yixuantt/FinEntity}

</details>

### [An ISO 23053:2023 inspired framework for analysing computational models and simulations related to economics](https://arxiv.org/abs/2612.08926)
*Cristian von Matuschka* · `econ.GN` · arXiv:2612.08926v1 · relevance 0.07

- **In one sentence**: A study that checks whether economics papers published on JSTOR in 2025 are replicable and comparable, using a framework inspired by the ISO 23053:2023 standard for machine learning systems.
- **In plain words**: Computer models and simulations are now common in economics, but other researchers often cannot rerun them or compare them with each other. This paper looks at economics articles from 2025 on JSTOR to see whether they can be repeated and compared, using a checklist loosely based on an international standard. The authors report that the articles they examined were, on the whole, highly comparable and replicable, and that this was achieved by following standards.
- **Why it matters**: Reproducibility problems have been raised across science, and economic models influence policy, so a measured check of how well published work can be repeated is useful. The text gives only the abstract, so it is unclear how the framework was applied or how strong the evidence is.
- **Background needed**: - Replicability: whether another team can rerun the same study and get the same results.
- Comparability: whether different models or studies can be set side by side on equal terms.
- Simulation: a computer program that imitates how a system behaves, such as an economy, to test "what if" questions.
- ISO 23053:2023: an international standard that describes a framework for machine learning systems, used here as a model for the checklist.
- JSTOR: an online archive of academic journals. · level: intermediate

<details><summary>Original abstract</summary>

A recent phenomenon in computational modelling is the lack of replicability and comparability of studies. The main objective of this work is to determine if the same can be determined in economic sciences circumscribed to scientific articles published during 2025 in the repository JSTOR. It is studied whether the works have replicability and comparability following a framework inspired by ISO 23053:2023. The main result is to demonstrate that the studied population possesses a high degree of comparability and replicability achieved by following standards.

</details>

## Signal processing

### [MiLAC Precoding with Multi-Level Power Constraints and Circuit Awareness](https://arxiv.org/abs/2612.08721)
*Pinjun Zheng, Yuchen Zhang* · `eess.SP` · arXiv:2612.08721v1 · relevance 0.09

- **In one sentence**: This paper designs precoders (signal-weighting schemes applied before transmission) for a multiuser wireless system built on microwave linear analog computers (MiLACs), under per-RF-chain and per-antenna power limits, and checks whether the designs map to realizable LC circuit settings.
- **In plain words**: Wireless base stations often shape the signals sent to several users before transmitting them, so the users' signals do not interfere with each other. This paper looks at doing that shaping in the analog domain using a reconfigurable microwave network instead of the usual phase shifters. The authors develop two optimization methods, find that the designed settings can correspond to circuit configurations that cannot actually be built, and propose a refinement to address this.
- **Why it matters**: The work tests whether a relatively new hardware approach for wireless precoding can work under realistic power and circuit limits, which matters for practical deployment. The text does not report measured performance gains, so its practical payoff is not yet shown here.
- **Background needed**: - Precoding: weighting and mixing the signals sent from several antennas so each user receives its own stream with less interference.
- Analog vs digital precoding: analog processing acts on radio-frequency signals directly, which is cheaper in hardware but less flexible.
- Phase shifters and switches: standard components that change a signal's phase or route it; the conventional way to do analog precoding.
- Multiport microwave network: a circuit with several inputs and outputs whose internal tunable elements set how signals are mixed.
- LC circuit: a circuit built from inductors (L) and capacitors (C) whose tunable values set its behavior.
- Ill-conditioning: a mathematical sensitivity where tiny changes in inputs produce large changes in outputs, making a design hard to realize accurately.
- Finite-resolution tuning: components can only be set to a limited number of discrete values, not any value. · level: research-level

<details><summary>Original abstract</summary>

Microwave linear analog computers (MiLACs) have emerged as a promising approach for analog-domain signal processing and are attractive for multiuser communication precoding. Unlike conventional wireless systems that realize analog precoding using radio-frequency phase shifters or switches, MiLACs can potentially provide more flexible analog processing through reconfigurable multiport microwave networks. Nevertheless, their capabilities and limitations under realistic hardware constraints remain underexplored. To address this gap, this paper studies a MiLAC-based multiuser communication system under practical per-radio frequency chain and per-antenna power constraints while considering the circuit realizability of the underlying MiLAC components. We first develop two optimization algorithms for designing the MiLAC precoder under these constraints for both fully connected and partially connected architectures. Next, based on a series-parallel LC circuit model, we analyze the mapping from the optimized precoder to the tunable circuit parameters. Our analysis reveals an ill-conditioning issue in this mapping, where designed precoders may correspond to unrealizable circuit configurations. To address this problem, a column-phase refinement method is proposed. Furthermore, the impact of finite-resolution circuit tuning is investigated. Overall, the developed algorithms and revealed insights contribute toward the understanding and practical implementation of MiLAC-based precoding in multiuser communications.

</details>

### [Physics-Inspired Proactive Channel Sampling for Data Down Scaling in Wireless AI Model Training](https://arxiv.org/abs/2612.08665)
*Ridong Li, Zhaoyang Zhang, Zirui Chen et al.* · `eess.SP` · arXiv:2612.08665v1 · relevance 0.09

- **In one sentence**: A measurement-free proactive sampling framework that uses coarse city maps and a physically motivated multipath-feature similarity metric to pick a small, representative set of locations for collecting wireless channel training data, evaluated over 16 urban scenarios and three neural network architectures.
- **In plain words**: Training AI models to predict or generate wireless signal conditions usually needs a huge amount of measured data, which is expensive to collect. This paper proposes choosing which places to measure in advance, using public rough maps of buildings and the radio paths a signal would likely take there, so that a smaller set of locations still covers the variety of conditions. The authors report that this selection improves efficiency and generalization across scenarios compared with conventional sampling strategies.
- **Why it matters**: Reducing the data needed to train wireless AI models could lower the cost of building such systems for many cities, which matters for future cellular networks. The text reports a reduction of the 95th-percentile error by more than 10 dB at moderate budgets, but the evaluation details are not given in the summary, so the size and generality of that gain remain unclear.
- **Background needed**: - Channel data: measurements of how a radio signal's strength and paths change between a transmitter and a receiver at a given location.
- Multipath: a signal reaching a receiver by many reflected routes off buildings and surfaces, producing a complex pattern.
- Heavy-tailed distribution: most data is typical, but rare extreme cases occur often enough to matter, making training harder.
- NMSE (normalized mean squared error): a standard error measure for predictions; lower is better, and a 10 dB drop means roughly a tenfold reduction in this error measure.
- 95th-percentile error: the error level that 95% of cases fall below, focusing on the worst cases.
- Greedy selection: picking items one at a time by the best immediate gain, here with some randomness. · level: research-level

<details><summary>Original abstract</summary>

In learning-based wireless communication tasks like predictive or generative channel acquisition, the effective training of AI models usually calls for scaling up in training data due to the complex heavy-tailed distribution of channel data in practical scenarios, especially when generalization across different scenarios is required. This brings unaffordable costs of both data collection and model training. In this paper, we propose a physics-inspired measurement-free proactive sampling framework for channel data collection for wireless AI model training, motivated by the fact that, local similarity among physical scenarios usually means certain similarity in channel characteristics and thus collecting data from some diverse and representative locations may help to scale down the training dataset. Specifically, we utilize publicly available coarse environmental maps to extract the geometric features, with which we further explore a set of location-dependent multipath propagation features under given system configurations. Based on these features, a physically interpretable multipath-feature similarity metric is constructed to characterize the channel structural resemblance across locations. Then a representative sampling problem is formulated as a cardinality-constrained tail-aware similarity-coverage problem, and a stochastic greedy selection heuristic is used to exploit the locality of channel similarity. Experiments over 16 urban scenarios and three mainstream neural network architectures with different training-data budgets demonstrate that, our proposed approach significantly improves both the sampling efficiency and the multi-scenario generalization in comparison with conventional sampling strategies. In particular, it reduces the 95th-percentile NMSE by more than 10 dB at moderate sampling budgets, without any pre-collected measurement to supervise the sampling.

</details>

## Audio and speech

### [Speak Better via Simultaneous Listening and Speaking in Unified Decoder-Only LLMs](https://arxiv.org/abs/2612.10604)
*Chung Tran, Bagus Tris Atmaja, Sakriani Sakti* · `eess.AS` · arXiv:2612.10604v1 · relevance 0.09

- **In one sentence**: Proposes a Unified Speech Chain, a single decoder-only LLM that handles both text-to-speech and speech recognition over token sequences, plus a multi-stage self-training loop that uses unpaired and unlabeled data, evaluated in low-resource settings.
- **In plain words**: Modern voice generators (text-to-speech) need enormous amounts of recorded speech, which leaves many languages with little data behind. This paper argues that training a system to also do the reverse task, turning speech back into text (speech recognition), helps the speaking side get better. The authors put both tasks inside one language-model-style network instead of two separate models, and add a loop that can learn from text and audio that have no matching pairs.
- **Why it matters**: The work targets a practical gap: making speech synthesis usable where training data is scarce. The text reports that the joint setup lowers word and character error rates for synthesized speech in low-resource conditions, and that the loop yields further gains, but the summary gives no detailed numbers, so the size of the improvement is unclear from this text alone.
- **Background needed**: - Text-to-speech (TTS): software that turns written text into spoken audio.
- Automatic speech recognition (ASR): software that turns spoken audio into written text.
- Word/character error rate: the share of words or characters transcribed or produced incorrectly; lower is better.
- Decoder-only LLM: a large language model that generates output one token at a time; here speech is represented as sequences of tokens, like words.
- Machine Speech Chain: earlier idea where TTS and ASR models train each other, using two separate models.
- Low-resource: a language or setting with little labeled training data.
- Unpaired/unlabeled data: text without matching audio, or audio without transcripts. · level: research-level

<details><summary>Original abstract</summary>

Large Language Models (LLMs) have recently revolutionized text-to-speech (TTS), enabling natural, high-fidelity synthesis. Yet systems like CosyVoice2 and Spark-TTS need over 100,000 hours of training data, limiting low-resource languages. We argue that for TTS to "speak better," the solution is not just adding data but training with its "listening" counterpart-automatic speech recognition (ASR). Prior work on the Machine Speech Chain (MSC) shows joint TTS-ASR training improves low-resource performance but relies on two separate models and complex pipelines. To address this, we propose a Unified Speech Chain (USC), a decoder-only LLM that processes text and speech as token sequences within a single architecture. We further introduce a Multi-Stage Chain Loop (MSCL) that leverages unpaired and unlabeled text and speech for self-improvement. Extensive experiments in low-resource settings show USC significantly improves TTS intelligibility, lowering word and character error rates, while MSCL further exploits unlabeled data, yielding additional gains.

</details>

### [Modality-Decoupled Activation Steering for Hallucination Reduction in Audio-Visual Large Language Models](https://arxiv.org/abs/2612.10491)
*Ziqi Zhou, Yuxin Guo, Zengrui Jin et al.* · `cs.SD` · arXiv:2612.10491v1 · relevance 0.08

- **In one sentence**: MDAS is a training-free activation steering method that computes separate audio and visual correction vectors, using SelfCheckGPT-style pseudo-pairs without references, and blends them layer by layer per input to reduce hallucinations in audio-visual LLMs, evaluated on AVHBench and DVDBench.
- **In plain words**: Audio-visual AI models sometimes describe or answer questions about things that are not actually in the sound or video. This paper proposes a way to nudge the model's internal signals to reduce these errors, by treating the audio and video problems separately rather than with one correction. The authors report consistent gains over a single-correction baseline on question-answering and description tasks, including a 13% relative improvement on one description metric.
- **Why it matters**: Hallucination is a major obstacle to trusting multimodal AI systems, and separating audio-caused errors from visual-caused ones is a sensible design idea. The text does not say how well the gains hold on other models or datasets, so the practical reach is uncertain.
- **Background needed**: - Audio-visual large language model (avLLM): an AI model that takes sound and video as input and produces text.
- Hallucination: output that sounds plausible but is not supported by the input.
- Activation steering: adding a learned direction to a model's internal activations during use, to push its behavior toward or away from something, without retraining it.
- Steering vector: that direction, often computed as the difference between internal states for good and bad outputs.
- Layer-specific weighting: applying different strengths of the correction at different depths of the network.
- SelfCheckGPT: a method that checks whether a model's answers are consistent across several samples, used here to build pseudo-pairs without a reference answer.
- AVHBench and DVDBench: benchmarks for audio-visual hallucination in question answering and detailed description, respectively. · level: research-level

<details><summary>Original abstract</summary>

Hallucination remains a critical challenge in audio-visual large language models (avLLMs). Existing activation steering methods typically employ a single correction vector, which cannot distinguish between hallucinations originating from the visual modality and those originating from the auditory modality. In this paper, a Modality-Decoupled Activation Steering (MDAS) framework is proposed for hallucination reduction. MDAS computes steering vectors for audio and visual modalities separated, using a reference-free pseudo-pair construction procedure based on SelfCheckGPT. Moreover, MDAS adopts a layer-specific weighted combination at inference time to apply steering vectors of different modalities at different layers with different strengths based on the modality bias of each input sample. Experiments were performed across both question-answering and open-ended description tasks on AVHBench and DVDBench, respectively. Results showed consistent improvements with MDAS over single-vector steering baselines across all tasks and evaluation metrics. In particular, MDAS achieved a 13% relative improvement on DVDBench description tasks when checked against the reference description compared to the single-vector baseline.

</details>

## Control systems

### [Data-Driven Model Predictive Control for Distributed Markov Jump Systems with Unknown Time-Varying Transition Probabilities](https://arxiv.org/abs/2612.10735)
*Masaki Yanai, Kenji Fujimoto, Ichiro Maruta* · `eess.SY` · arXiv:2612.10735v1 · relevance 0.17

- **In one sentence**: A data-driven model predictive control scheme for distributed Markov jump systems whose transition probabilities are unknown and piecewise-constant, using online estimation, an LMI-based uncertainty polytope, and an average dwell time condition to guarantee probabilistic recursive feasibility and stochastic stability.
- **In plain words**: Many engineered systems, such as networked machines or power grids, switch between operating modes at random, and the odds of switching are not known in advance. This paper describes a controller that learns those switching odds from recent data as it runs, and adjusts its control actions accordingly. It also limits how often switches happen on average, which the authors show keeps the system stable even while the learned odds are temporarily off.
- **Why it matters**: Controlling systems that jump randomly between modes with unknown switching rules is a practical problem in distributed and networked control. The paper gives formal guarantees (feasibility and stability) and a finite cost bound, with numerical examples, but the text does not show how it performs on real hardware or against competing methods.
- **Background needed**: - Markov jump system: a system that switches between several modes, where the next mode is chosen randomly with probabilities that depend only on the current mode.
- Transition probability matrix: the table of switching odds between modes.
- Model predictive control (MPC): at each step, the controller optimizes its actions over a short look-ahead horizon, applies the first action, and repeats.
- Linear matrix inequality (LMI): a convex optimization condition used to design controllers and certify stability.
- Uncertainty polytope: a set of possible model parameters, here used to cover the unknown switching odds.
- Average dwell time: a condition limiting the average number of switches over time, used to keep a stability certificate (Lyapunov function) from growing too much.
- Recursive feasibility: the guarantee that the optimization problem stays solvable at every future step.
- Stochastic stability: stability holding in a probabilistic sense, since the system's behavior is random. · level: research-level

<details><summary>Original abstract</summary>

This paper proposes a data-driven model predictive control (MPC) method for distributed Markov jump systems with unknown piecewise-constant transition probability matrices. The transition probabilities are estimated online using recent mode-transition data, and a mode-dependent state-feedback controller is designed through a linear matrix inequality (LMI) optimization problem based on the estimated uncertainty polytope. To account for a temporary mismatch between the estimated uncertainty polytope and the true transition probability matrix after switching, an average dwell time (ADT) condition is imposed to limit the average switching frequency. This condition ensures that the Lyapunov function decreases sufficiently outside the mismatch periods to compensate for its possible increase during those periods. Under this condition, the online MPC problem is proved to be probabilistically recursively feasible, and the closed-loop system is shown to be stochastically stable. A finite upper bound on the weighted cost function is also derived, and numerical examples demonstrate the effectiveness of the proposed method.

</details>

### [Robust MPC Design for Uncertain Systems: A Game Theory Approach](https://arxiv.org/abs/2612.10691)
*Komeil Nosrati, Majid Ghorbani, Juri Belikov et al.* · `eess.SY` · arXiv:2612.10691v1 · relevance 0.11

- **In one sentence**: A recursive Riccati-equation robust MPC scheme that recasts a min-max problem for discrete-time linear systems with bounded data uncertainty as a two-player game, using a large penalty to handle equality constraints, with sufficient conditions for solution existence and uniqueness.
- **In plain words**: Engineers often use model predictive control, a method that repeatedly plans the best next moves for a machine while respecting limits. This paper tackles the case where the machine's model is only known within bounds, and the goal is to keep planning reliable under that uncertainty. The authors turn the worst-case planning problem into a two-sided game and solve it with a recursive formula, and they report numerical examples where the approach performs well.
- **Why it matters**: Robust control that stays computable in real time is a long-standing practical concern for controlling physical systems. The text reports only numerical examples and does not show how the method compares in general or in hardware, so its practical weight is not yet clear.
- **Background needed**: - Model predictive control (MPC): at each step, optimize a plan over a short future window, apply the first move, then repeat.
- Robust MPC: a version that guarantees good behavior even when the system model is uncertain.
- Bounded data uncertainty: the unknown parts of the model are only known to lie within set limits.
- Min-max problem: choose the control that performs best against the worst-case uncertainty.
- Two-player game: one player picks controls, the other picks the uncertainty, each opposing the other.
- Riccati equation: a matrix equation commonly used to solve linear-quadratic optimal control efficiently.
- Penalty method: replacing hard constraints with a large cost for violating them, turning the problem into an unconstrained one. · level: research-level

<details><summary>Original abstract</summary>

Model predictive control (MPC) excels at handling constraints and achieving high performance, yet struggles to guarantee closed-loop properties under uncertainties. Although various robust MPC (R-MPC) schemes have been developed, they still encounter feasibility challenges in real-time implementation. In this paper, we propose a recursive Riccati equation-based R-MPC approach that employs a game-theoretic framework to handle bounded data uncertainties (BDU) in discrete-time linear systems. First, the original min-max problem is reformulated by stacking the dynamics and uncertainty matrices and combining stage costs over the prediction horizon into a single objective that captures the dynamics of an augmented uncertain system. Then, equality constraints are embedded into the objective via a large penalty parameter, transforming the problem into an unconstrained optimization and, consequently, a two-player game within the BDU framework. To this end, sufficient conditions are derived to guarantee the existence and uniqueness of the solution, enabling tractable computation of the optimal control law via a recursive Riccati equation. Numerical examples demonstrate the superior performance of the proposed R-MPC scheme.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 75 | 66 | 2 |
| Differential geometry | 71 | 68 | 2 |
| Partial differential equations | 126 | 122 | 2 |
| Harmonic analysis | 80 | 78 | 2 |
| Complex analysis | 28 | 26 | 2 |
| Operator algebras and spectral theory | 31 | 29 | 2 |
| Algebra | 71 | 67 | 2 |
| Representation theory | 48 | 45 | 2 |
| Number theory | 64 | 62 | 2 |
| Algebraic geometry | 58 | 54 | 2 |
| Topology | 50 | 47 | 2 |
| Dynamical systems | 36 | 34 | 2 |
| Combinatorics | 156 | 153 | 2 |
| Numerical analysis | 62 | 60 | 2 |
| Logic and foundations | 30 | 27 | 2 |
| Mathematical physics | 91 | 88 | 2 |
| Optimization and control | 101 | 98 | 2 |
| Statistics theory | 43 | 41 | 2 |
| Statistical methods and applications | 83 | 80 | 2 |
| AI industry news | 32 | 27 | 5 |
| Model architectures and training | 161 | 158 | 2 |
| Machine learning theory | 34 | 31 | 2 |
| Large language models | 134 | 128 | 2 |
| Computer vision | 452 | 449 | 2 |
| Reinforcement learning | 82 | 79 | 2 |
| AI safety and alignment | 83 | 81 | 2 |
| Interpretability | 17 | 15 | 2 |
| AI for mathematics | 19 | 17 | 2 |
| Robotics and embodied AI | 253 | 249 | 2 |
| Security and cryptography | 127 | 125 | 2 |
| Algorithms and complexity | 82 | 80 | 2 |
| Programming languages and formal methods | 49 | 46 | 2 |
| Systems and networking | 79 | 76 | 2 |
| Human-computer interaction | 49 | 47 | 2 |
| Information theory | 55 | 53 | 2 |
| High-energy theory and gravity | 136 | 130 | 2 |
| Statistical physics | 49 | 46 | 2 |
| Condensed matter | 87 | 84 | 2 |
| Particle physics | 97 | 93 | 2 |
| Nuclear physics | 41 | 38 | 2 |
| Quantum information and computing | 161 | 158 | 2 |
| Optics and atomic physics | 55 | 53 | 2 |
| Fluids and plasma | 60 | 57 | 2 |
| Biological physics | 10 | 8 | 2 |
| Climate, atmosphere and Earth | 29 | 27 | 2 |
| Cosmology | 33 | 31 | 2 |
| Galaxies | 59 | 53 | 2 |
| Exoplanets and planetary science | 27 | 25 | 2 |
| High-energy astrophysics | 50 | 46 | 2 |
| Stars and the Sun | 34 | 30 | 2 |
| Chemical physics | 29 | 27 | 2 |
| Materials science | 80 | 76 | 2 |
| Soft matter and polymers | 30 | 25 | 2 |
| AI for chemistry and materials | 36 | 32 | 2 |
| Biochemistry | 3 | 2 | 0 |
| Pharmacology and drug discovery | 6 | 3 | 0 |
| Computational and systems biology | 65 | 61 | 2 |
| Neuroscience | 47 | 45 | 2 |
| Genetics and genomics | 28 | 24 | 2 |
| Cell and molecular biology | 22 | 20 | 2 |
| Immunology and microbiology | 45 | 42 | 2 |
| Cancer biology | 11 | 7 | 2 |
| Ecology and evolution | 33 | 31 | 2 |
| Plant biology | 4 | 3 | 1 |
| Bioengineering and synthetic biology | 4 | 1 | 0 |
| Mathematical biology (arXiv) | 18 | 15 | 2 |
| Epidemiology | 25 | 19 | 2 |
| Infectious diseases | 9 | 4 | 2 |
| Public and global health | 19 | 14 | 2 |
| Psychiatry and neurology | 23 | 18 | 2 |
| Oncology | 3 | 0 | 0 |
| Health informatics and medical AI | 13 | 7 | 2 |
| Econometrics and applied economics | 24 | 22 | 2 |
| Economic theory | 15 | 12 | 2 |
| Game theory and algorithmic economics | 19 | 17 | 2 |
| Mathematical finance | 11 | 9 | 2 |
| Financial markets | 30 | 28 | 2 |
| Signal processing | 60 | 58 | 2 |
| Audio and speech | 31 | 29 | 2 |
| Control systems | 67 | 65 | 2 |

<!-- {% endraw %} -->
