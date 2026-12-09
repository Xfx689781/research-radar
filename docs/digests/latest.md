# Research digest · 2026-12-09
<!-- {% raw %} -->

New papers posted from about 2026-12-08 to 2026-12-09 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Improved global accuracy in RNA structure prediction with Nucleo](https://www.biorxiv.org/content/10.64898/2026.12.07.771142v1)** (Computational and systems biology): Nucleo is an RNA co-folding model built on AlphaFold 3 and Protenix, with RNA-specific alignments, template and constraint modules, self-distillation from over 800,000 predicted structures, and an agentic workflow that curates inputs and selects predictions, reported to improve global RNA structure accuracy on a 60-structure benchmark and in CASP17.</one_liner>
<parameter name="plain">The paper describes a computer program that predicts the three-dimensional shape of RNA molecules, which are chains of genetic letters that fold into complex shapes that determine what they do in cells. The authors adapted a protein-folding AI to RNA, added tools for using known templates and chemical probing data, and trained it on many predicted structures to make up for the small number of experimentally solved RNA shapes. They report that it outperforms AlphaFold 3 and Protenix on their benchmark and ranked first by the Z-score measure in the blind CASP17 competition.</plain>
<why>Predicting RNA shape is much harder than predicting protein shape, so better global accuracy could matter for biologists studying RNA and for designing RNA molecules, where a reliable predictor can help rank candidate designs. The text does not establish how far these gains translate to routine lab use, and the results are the authors' own benchmark and competition claims.</why>
<background>
- RNA is a single-stranded molecule whose folded 3D shape governs its function, as proteins' shapes do.
- AlphaFold 3 is a DeepMind-style deep learning model that predicts structures of biomolecular complexes; Protenix is an open-weights reproduction of it.
- The PDB (Protein Data Bank) is the public archive of experimentally solved structures; RNA entries are scarce compared with proteins.
- Self-distillation means training a model partly on its own predictions to enlarge the training set.
- Templates are known related structures used as hints; contact constraints are specified pairs of positions expected to be close.
- CASP is a biennial blind contest for structure prediction; the Z-score is one of its ranking measures.
- RibonanzaNet is another RNA deep learning model used as a comparison; ribozymes are catalytic RNAs, and pseudoknots are a particular RNA fold.
- "Zero-shot" means the model is applied without task-specific retraining.
</background>
<difficulty>research-level</difficulty>
- **[Data-Driven Model Predictive Control for Distributed Markov Jump Systems with Unknown Time-Varying Transition Probabilities](https://arxiv.org/abs/2612.10735)** (Control systems): This paper looks at systems that jump between several operating modes at random, such as a multi-part plant whose parts can switch states, where the odds of each jump are not known in advance. The authors estimate those odds from recent switching data as the system runs, and use that estimate to choose control actions at each step. They show, under a condition that limits how often switches happen on average, that the controller stays feasible with high probability and the system remains stable in a probabilistic sense.
- **[The maximum degree of H-free process](https://arxiv.org/abs/2612.09053)** (Combinatorics): This paper proves the Bollobás–Riordan-style conjecture (from Invent. Math. 2010) that, for strictly 2-balanced H, the maximum degree of the random maximal H-free graph produced by the H-free process is at most c_H n^{1-(v_H-2)/(e_H-1)} (log n)^{1/(e_H-1)} with high probability, matching the known minimum-degree lower bound.</parameter>
<parameter name="plain">The paper studies a random process that builds a graph on n points by adding edges one at a time, choosing at random among those that do not create a fixed forbidden pattern H. The process stops when no more edges can be added, giving a random "maximal" graph. The authors confirm a conjecture about how large the biggest number of connections at any single point can be in that final graph: it stays within a predictable size, matching the already-known lower bound on the smallest number of connections.</parameter>
<parameter name="why">Pinning down both the smallest and largest degrees shows that the final graph is quite evenly structured, which is useful for understanding extremal and random graph theory. The text does not say beyond this what further applications it has, so any wider connection is unclear from the text alone.</parameter>
<parameter name="background">- A graph is a set of points (vertices) joined by lines (edges); the degree of a point is how many lines meet it.
- "With high probability" means the statement holds with probability tending to 1 as n grows large.
- H-free: a graph containing no copy of a fixed small pattern H as a subgraph.
- The H-free process: random edge-adding that never creates H; it ends at a maximal H-free graph.
- Strictly 2-balanced: a technical condition on H about how densely its sub-patterns are connected.
- The expression n^{...}(log n)^{...} gives the typical size of degrees, with n the number of vertices and log the natural logarithm.
- The conjecture and lower bound come from a 2010 Inventiones Mathematicae paper; this paper's proof details are not included in the given text.</parameter>
<parameter name="difficulty">research-level

## Probability

### [Mean-Field Limit and Long Time Stability of Stochastic Stein Interacting Particle Systems on Digraph Measures](https://arxiv.org/abs/2612.08490)
*Haihan Yang, Xueru Liu, Yan Lv et al.* · `math.PR` · arXiv:2612.08490v1 · relevance 0.25

- **In one sentence**: The paper proves well-posedness, exponential convergence to a Gibbs equilibrium, and uniform-in-time mean-field approximation with long-time stability for stochastic Stein interacting particle systems defined on digraph measures, under convexity, regularity, and small-coupling conditions.
- **In plain words**: This paper studies a large system of many interacting "particles" that move randomly and influence each other through a network of directed connections. The authors show that the idealized limit of such a system is well behaved and settles toward a standard equilibrium distribution over time, provided the interactions are weak enough compared with the randomness. They also bound how far the finite particle system stays from that idealized limit over long periods.
- **Why it matters**: Interacting particle systems of this kind are used to sample from probability distributions and to model large networks, so guarantees on long-run accuracy matter for those uses. The text does not show applications or numerical tests, so the practical reach is unclear from this abstract alone.
- **Background needed**: - Interacting particle system: many random particles whose motion depends on the others.
- Mean-field limit: the behavior as the number of particles grows large, where each particle feels an average effect of the rest.
- McKean–Vlasov dynamics: a random process whose drift depends on its own probability distribution.
- Gibbs equilibrium: the stable distribution proportional to exp(−potential), the target the system settles into.
- Digraph measure: a probability weighting over directed networks (who influences whom).
- Exponential convergence: the distance to equilibrium shrinks at a geometric rate over time.
- Bounded Lipschitz distance: a way of measuring how close two probability distributions are.
- Stein interacting particles: a sampling method that uses a Stein-type (score-based) drift to move particles toward a target distribution. · level: research-level

<details><summary>Original abstract</summary>

We study stochastic Stein interacting particle systems on digraph measures associated with large network structures. Under uniform convexity and regularity conditions on the confining potential, we establish global well-posedness of the heterogeneous McKean--Vlasov dynamics. We prove exponential convergence of the limiting system to the Gibbs equilibrium when the interaction strength is sufficiently small relative to the squared noise intensity. To handle the long time behavior of empirical measures, we develop a weighted bounded Lipschitz framework and obtain a uniform-in-time mean-field approximation estimate under a sufficient coupling threshold that is uniform in the particle number. Combining these results, we derive a long time stability estimate for the particle system, with an error decomposition accounting for particle coupling and sampling, label discretization, and digraph measure approximation.

</details>

### [Probability density with respect to Lebesgue measure for the solution of the rough Feynman-Kac equation with Brownian input via Malliavin calculus](https://arxiv.org/abs/2612.08064)
*Mehdi Thaoui* · `math.PR` · arXiv:2612.08064v1 · relevance 0.17

- **In one sentence**: The paper shows that the solution of a rough-path Feynman-Kac equation driven by a Brownian rough path is Malliavin differentiable, with moments of all orders for its derivative, and that under conditions its law has a Lebesgue density via a non-degenerate Malliavin matrix.
- **In plain words**: The paper studies a quantity that averages a random process along the paths of a noisy system, where the noise is described by a Brownian rough path (a refined way of encoding a random path and its iterated integrals). The authors show that this quantity is smooth enough, in the Malliavin sense, to be differentiated with respect to the noise. Under some conditions they conclude that its probability distribution has a density, so it is not concentrated on a lower-dimensional set.
- **Why it matters**: Knowing that a random quantity has a density is a basic regularity fact that underlies many later results, such as density estimates and tail bounds. The text itself does not describe applications, so any further connection is uncertain from this abstract alone.
- **Background needed**: - Stochastic differential equation: an equation for a system evolving under random noise.
- Brownian motion: the standard continuous random path used to model noise.
- Rough path: an extension of a path that also records its iterated integrals, allowing equations driven by very irregular noise to be defined.
- Feynman-Kac functional: an expectation-type quantity linking a random process to a partial differential equation.
- Malliavin calculus: a way of differentiating functions of random inputs, used to study their smoothness.
- Malliavin matrix: a matrix built from these derivatives; if non-degenerate, it implies the distribution has a density.
- Lebesgue measure: the usual notion of length, area and volume on real space. · level: research-level

<details><summary>Original abstract</summary>

We consider the Feynman--Kac functional \(u(s,x;\mathbf W)\) associated with a stochastic differential equation perturbed by a Brownian rough path \(\mathbf W\). We show that \(u(s,x;\mathbf W)\) is Malliavin differentiable with respect to \(\mathbf W\), that its derivative has moments of all orders, and that, under some conditions, its Malliavin matrix is non-degenerate. As a consequence, the law of \(u(s,x;\mathbf W)\) has a density with respect to Lebesgue measure.

</details>

## Differential geometry

### [Frobeniusian Invariants of Solvable Lie Groups](https://arxiv.org/abs/2612.09042)
*Abdelhak Abouqateb, Charif Bourzik, Othmane Dani et al.* · `math.DG` · arXiv:2612.09042v1 · relevance 0.19

- **In one sentence**: The paper studies which homogeneous spaces G/H of connected solvable Lie groups carry a G-invariant primitive of a symplectic form, gives an existence criterion via adjoint weights, and introduces a "Frobeniusian index" that bounds the dimension of such quotients, with explicit classifications for metabelian, almost abelian, and upper triangular 3×3 groups.
- **In plain words**: The paper looks at spaces built by quotienting a symmetric group of continuous transformations (a solvable Lie group) by a subgroup, asking when those spaces carry a certain invariant structure tied to symplectic geometry, the geometry behind phase space in classical mechanics. The authors give a test for when this is possible, a way to compute the allowed subgroups, and a new counting tool, the Frobeniusian index, which gives the largest dimension such a quotient can have. They apply these to specific families of groups, including the 3×3 upper triangular matrices, and list four classes of subgroups with quotient dimensions 0, 2, 4 and 4.
- **Why it matters**: The work gives concrete, checkable answers for specific families of Lie groups, and it shows that an existing index (the ordinary index) cannot separate two three-dimensional examples that the new Frobeniusian index does separate. The text does not say how these results connect to wider applications, so any broader significance is uncertain.
- **Background needed**: - Lie group: a smooth space that is also a group, such as rotations or invertible matrices with a given structure.
- Solvable group: a group built up from abelian (commutative) pieces in layers; a 'metabelian' or 'almost abelian' group is a simple special case.
- Homogeneous space G/H: the set of cosets of a subgroup H inside G; it looks the same from every point.
- Symplectic form: a special way of measuring area in pairs of directions, central to Hamiltonian mechanics; a 'primitive' is a form whose derivative gives it back.
- Isotropy subgroup: the part of the group that fixes a point; here H is the subgroup being quotiented out.
- Adjoint weights and covectors: linear-algebra data (how the group acts on its Lie algebra and on its dual) used to state the criteria.
- Automorphism classes: subgroups considered the same if one can be mapped to another by a symmetry of the group. · level: research-level

<details><summary>Original abstract</summary>

We study the homogeneous spaces \(G/H\) of a connected solvable Lie group \(G\) that admit a \(G\)-invariant primitive of a symplectic form, with \(H\) closed and connected. Adjoint weights give an existence criterion, and restriction of covectors to the derived ideal yields a procedure for computing the admissible stabilizers. We give explicit formulas for metabelian and almost abelian Lie algebras and determine the automorphism classes in the simply connected almost abelian case when the abelian ideal is characteristic. The Frobeniusian index, obtained by restricting the ordinary index calculation to Frobeniusian covectors, determines the largest dimension of such a quotient. Two three-dimensional examples have the same ordinary index and different Frobeniusian indices. For the group of real upper triangular \(3\times3\) matrices with positive diagonal, we classify the connected isotropy subgroups up to automorphism. The four classes have quotient dimensions \(0,2,4,4\), and the two four-dimensional models are a product of affine groups and the symplectization of the Heisenberg group.

</details>

### [On Meeks' connected graph conjecture](https://arxiv.org/abs/2612.11404)
*Hongbing Qiu, Jiabin Yin* · `math.DG` · arXiv:2612.11404v1 · relevance 0.12

- **In one sentence**: The paper studies Meeks' connected graph conjecture for minimal surface equation solutions with zero continuous boundary values on open subsets of R^n, showing such a solution is nonzero on at most two components of its domain (sharp in every dimension n≥2), with further results on sublinear-growth solutions.
- **In plain words**: The paper is about soap-film-like surfaces, described by a function whose graph is a minimal surface. It asks how many separate pieces of the region the surface can be non-flat on, when it is pinned to zero at the edges. The authors show that such a surface can be nonzero on at most two pieces, and that two is the best possible bound.
- **Why it matters**: This settles a bound that was posed as a conjecture, and the text says the bound is sharp, so it is not just an estimate. The text does not describe wider applications, so its connection to other areas is unclear from the abstract alone.
- **Background needed**: - Minimal surface equation: a partial differential equation whose solutions describe surfaces with locally least area, like soap films.
- Graph of a function: the surface formed by plotting the function's values above a planar region.
- Boundary values: the surface is required to equal zero at the edge of the region.
- Connected components: separate, non-touching pieces of an open set.
- Sublinear growth: the function grows more slowly than any straight-line function far from the origin.
- Meeks' conjecture: a proposed statement about how many components of the domain a solution can be nonzero on. · level: research-level

<details><summary>Original abstract</summary>

We study Meeks' connected graph conjecture for solutions of the minimal surface equation with continuous zero boundary values on open subsets of $\R^n$. We prove that, in every dimension $n\ge2$, such a solution is nonzero on at most two components of its domain, and that this bound is sharp. Moreover, a nonzero component on which the solution has sublinear growth is the only nonzero component, and a solution of sublinear growth on its entire domain does not change sign. In geometric terms, the graph of such a solution has at most two nonplanar components, and it is connected if the solution has sublinear growth and the graph has no planar components.

</details>

## Partial differential equations

### [Optimal logarithmic stabilization for a weakly degenerate wave equation with boundary feedback](https://arxiv.org/abs/2612.10614)
*Dong-Hui Yang, Mengze Gu, Ghadir Shokor et al.* · `math.AP` · arXiv:2612.10614v1 · relevance 0.18

- **In one sentence**: The paper proves strong stability and an optimal logarithmic energy decay rate, [log(2+t)]^{-(2-α)}, for a boundary-damped weakly degenerate wave equation on the unit square, using semigroup theory, resolvent estimates, the Batty–Duyckaerts theorem, and quasimodes.
- **In plain words**: The paper studies a wave-like equation on a square where the material's stiffness weakens near an edge, and damping is applied only at the boundary on one side. It shows that the vibrations still die away over time, but only slowly, on a logarithmic timescale. The authors also build test functions showing that this slow rate cannot be improved.
- **Why it matters**: It gives a precise answer to how fast a degenerate system can be damped from its boundary, and the optimality result means the rate is sharp rather than just an upper bound. The text does not say which applications it targets, so any link to engineering or physics would be speculative.
- **Background needed**: - Wave equation: a model for vibrations, where energy is conserved without damping.
- Degenerate equation: the coefficient controlling the wave speed or stiffness goes to zero at some part of the domain, which makes analysis harder.
- Boundary feedback/damping: energy is removed only through the edge of the domain, not inside it.
- Semigroup and generator: a way to write the evolution in time as an operator; the Lumer–Phillips theorem gives conditions for this to be a contraction (energy never grows).
- Strong stability: every solution eventually decays to zero, though no rate is guaranteed.
- Logarithmic decay: energy falls like 1/(log t)^p, much slower than exponential or polynomial decay.
- Resolvent analysis and the Batty–Duyckaerts theorem: standard tools that convert frequency-domain estimates into time-decay rates.
- Quasimodes: approximate eigenfunctions used to show a bound cannot be improved. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the boundary feedback stabilization of a degenerate wave equation on the unit square with velocity damping on the top boundary. Using weighted Sobolev spaces and the Lumer--Phillips theorem, we establish the generation of a contraction $C_0$-semigroup and obtain a modal decomposition. Through resolvent analysis and the Batty--Duyckaerts theorem, we prove strong stability and establish a logarithmic energy decay estimate of order $[\log(2+t)]^{-(2-\alpha)}$ for initial data in the domain of the generator. We construct quasimodes to show that this rate is optimal.

</details>

### [Finite-time blow-up for a dissipative $p$-biharmonic wave equation with logarithmic nonlinearity at arbitrary positive initial energy](https://arxiv.org/abs/2612.10850)
*Guangyang Fu, Yichun Zhao, Jiang Zhou* · `math.AP` · arXiv:2612.10850v1 · relevance 0.17

- **In one sentence**: Proves that weak solutions of a fourth-order strongly damped p-biharmonic wave equation with logarithmic nonlinearity blow up in finite time from arbitrarily large positive initial energy, using Galerkin local existence, an invariant unstable set and a modified concavity argument, and gives an explicit upper bound on the maximal existence time.
- **In plain words**: The paper studies a nonlinear wave-type equation that models vibrations in a bounded region with damping and a particular nonlinear term. It shows that, for any starting energy above a certain level, the solution can grow so large that it stops existing after a finite time, and it gives a computable bound on how long it can last. The text describes this as a mathematical proof rather than a physical experiment.
- **Why it matters**: Blow-up results show where a nonlinear model stops being valid, which matters for understanding the limits of such equations. The text does not indicate applications beyond this mathematical setting, so its wider relevance is unclear from the abstract alone.
- **Background needed**: - Partial differential equation (PDE): an equation relating a function of several variables to its rates of change in space and time.
- Wave equation: describes vibrations or waves; here fourth-order, meaning it involves up to fourth spatial derivatives.
- p-biharmonic: a generalized form of the biharmonic (fourth-order) operator with an exponent p controlling how it behaves.
- Strong damping: energy loss term that smooths and dissipates the motion.
- Logarithmic nonlinearity: a nonlinear term involving a logarithm of the solution.
- Weak solution: a solution understood in an integrated, averaged sense rather than pointwise.
- Galerkin method: approximating the solution by finite combinations of basis functions and passing to a limit.
- Blow-up: the solution becomes unbounded in finite time.
- Initial energy: the total energy of the system at time zero; "arbitrarily positive" means it can be chosen as large as desired above zero.
- Concavity argument: showing a function of time is concave, so it must reach infinity in finite time. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates the initial-boundary value problem for a fourth-order strongly damped $p$-biharmonic wave equation with logarithmic nonlinearity in a bounded smooth domain. We first establish the local existence of weak solutions via the Galerkin method. By constructing an auxiliary functional and an invariant unstable set combined with a modified concavity argument, we prove finite-time blow-up of weak solutions at arbitrarily positive initial energy, and derive an explicit upper bound for the maximal existence time.

</details>

## Harmonic analysis

### [Gelfand-Shilov Operators and Quantum Time-Frequency Analysis](https://arxiv.org/abs/2612.11307)
*Franz Luef, Edoardo Pucci* · `math.FA` · arXiv:2612.11307v1 · relevance 0.15

- **In one sentence**: Defines Gelfand-Shilov classes of operators (the operator analogue of Gelfand-Shilov test functions), characterizes them via phase-space short-time Fourier transforms of Weyl symbols for polarized Cohen's class operators, and gives a characterization in terms of Garg-Thangavelu Hermite operators.
- **In plain words**: This paper extends a known toolkit for smooth, rapidly decaying functions to the setting of quantum operators, which are the mathematical objects describing quantum states and measurements. The authors define operator versions of the Gelfand-Shilov classes and show they can be described using the short-time Fourier transform, a standard tool that breaks a signal into local frequency content. The text indicates that these descriptions go through the "Weyl symbol" of an operator, a function on phase space that encodes the operator.
- **Why it matters**: It gives a precise way to test how regular and well-localized a quantum operator is, using tools from time-frequency analysis. The text does not state specific applications, so any link to quantum physics or signal processing beyond this framework is speculative.
- **Background needed**: - Operator: a rule that maps functions to functions; in quantum mechanics, observables and states are operators.
- Weyl symbol: a function on phase space (position and momentum together) that represents an operator.
- Short-time Fourier transform: a windowed Fourier transform that shows how frequency content changes locally.
- Gelfand-Shilov classes: function spaces of very smooth functions that decay very fast, controlled by growth conditions.
- Cohen's class: a family of time-frequency distributions; the "polarized" version is a variant on operators.
- Hermite operators: operators built from Hermite functions, the standard orthogonal basis tied to the quantum harmonic oscillator. · level: research-level

<details><summary>Original abstract</summary>

We introduce the class of Gelfand-Shilov operators that plays the same role as the class of test functions of Gelfand-Shilov plays in harmonic analysis, and the $\epsilon$-Gelfand-Shilov classes. In the case of functions, there is a characterization of these classes of functions in terms of the short-time Fourier transform. We derive analogous results for the polarized Cohen's class of operators, which rely on expressing the latter in terms of the phase space short-time Fourier transform of their respective Weyl symbols. Finally, we prove a characterization of the Gelfand-Shilov classes of operators in terms of Garg-Thangavelu's Hermite operators.

</details>

### [Sharp Lipschitz retraction constants for hyperspaces of convex sets](https://arxiv.org/abs/2612.09350)
*Leonid V. Kovalev* · `math.FA` · arXiv:2612.09350v1 · relevance 0.14

- **In one sentence**: The paper determines sharp Lipschitz retraction constants for the Hausdorff hyperspace of bounded closed convex subsets of a closed convex set in a Banach space, including the value 2e universally, √(8e) for Hilbert spaces, and bounds for compact convex values.
- **In plain words**: The paper studies the collection of all bounded closed convex pieces of a convex region in a space of points, and asks how well this collection can be "folded back" onto a smaller copy of itself while keeping distances from stretching too much. The authors report that the best possible stretching factor is 2e in general, and that it is √(8e) in Hilbert spaces (the familiar setting of Euclidean-style geometry). The text also gives related bounds for the smaller case of compact convex sets.
- **Why it matters**: The result pins down exact constants where earlier work would typically give only estimates, which is useful for anyone tracking how geometric structures of sets embed into nicer ones. Its connection to wider areas such as nonlinear functional analysis is plausible from the abstract, but the text alone does not spell out those applications, so I am not certain of the broader reach.
- **Background needed**: - Banach space: a complete normed vector space, a general setting for measuring length and distance in infinite dimensions.
- Hilbert space: a Banach space whose norm comes from an inner product, so angles and lengths behave like ordinary Euclidean geometry.
- Convex set: a set containing the straight segment between any two of its points.
- Hausdorff hyperspace: the space whose points are themselves sets, with distance between two sets measured by how far apart their points are.
- Lipschitz map: a map whose output distances are at most a fixed constant times its input distances; the constant measures how much it stretches.
- Retract / retraction: a continuous map back onto a subset that leaves that subset fixed; an absolute Lipschitz retract is a set that can be retracted in this controlled way inside any space containing it.
- Sharp constant: the smallest value that works, shown to be optimal rather than just an upper bound.
- Affine dimension: the number of independent directions a convex set spans, after shifting it to contain the origin. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathcal{H}(C)$ be the Hausdorff hyperspace of nonempty bounded closed convex subsets of a nonempty closed convex set $C$ in a real Banach space. We prove that $2e$ is the sharp universal absolute Lipschitz retract constant of $\mathcal{H}(C)$. A compact convex subset of a separable reflexive Banach space attains it. For Hilbert spaces the sharp bound is $\sqrt{8e}$, attained for every closed convex set of infinite affine dimension. For compact convex values the constant is below $14$ in separable Banach spaces and can be infinite in nonseparable ones.

</details>

## Complex analysis

### [Approximation in the mean and bounded point evaluations on reduced Stein curves](https://arxiv.org/abs/2612.10102)
*Mihai Putinar* · `math.CV` · arXiv:2612.10102v1 · relevance 0.13

- **In one sentence**: For a finite positive measure with compact support on an open Riemann surface, analytic functions fail to be dense in the L^p space for the measure (1 ≤ p < ∞) exactly when there is a nonempty open set of analytic bounded point evaluations, with extensions to reduced Stein curves and closed analytic curves in affine space.
- **In plain words**: This paper studies when simple "analytic" functions (smooth, complex-valued functions of a complex variable) can approximate every function in a given measure-based sense on a curved complex surface. The authors show that the approximation fails exactly when the functions can be pinned down in a strong, point-by-point way on an open region. They build the argument from known planar estimates plus new kernel constructions on curved surfaces, and they extend the result to more general singular curves.
- **Why it matters**: It gives a clean dichotomy (density fails if and only if bounded point evaluations exist) that extends a planar result to a much wider class of curved spaces. It connects complex analysis, approximation theory and moment problems, though the text alone does not show how far these links reach beyond the stated settings.
- **Background needed**: - Riemann surface: a one-dimensional complex curve, locally like the complex plane.
- Analytic function: a function that is complex-differentiable, locally given by a convergent power series.
- L^p space: functions whose p-th power is integrable with respect to a measure; "dense" means any such function can be approximated arbitrarily well by the given class.
- Bounded point evaluation: a point where the value of an analytic function is controlled by its size in the L^p norm, so approximation pins values down there.
- Analytic capacity: a planar measure of how large a set is for bounded analytic functions; used here as a known input.
- Stein curve: a complex curve with enough analytic functions to separate points; reduced means no nilpotent (hidden multiplicity) structure.
- Cauchy kernel: a function used to reconstruct or represent analytic functions, analogous to the Cauchy integral formula. · level: research-level

<details><summary>Original abstract</summary>

Let M be an open Riemann surface and let m be a finite positive measure with compact support in M. For every p finite and greater or equal than 1, the analytic functions on M fail to be dense in Lebesgue space of order p associated to m, if and only if they admit a nonempty open set of analytic bounded point evaluations. The proof combines the planar analytic capacity estimates of Aleman, Richter, Sundberg and Tolsa with a global Cauchy kernel of Scheinberg-Forstneric type on the surface. Analytic normalization and a global conductor transfer the result to reduced Stein curves, allowing infinitely many singular points and atomic measures; on a closed analytic curve in complex affine space the same dichotomy holds for restrictions of polynomials and of entire functions. Explicit kernels on elliptic and transcendental curves, a Swiss-cheese example for unrestricted rational approximation, and a comparison with moment problems on non-compact one-dimensional supports delimit the hypotheses.

</details>

### [Spread relation for slowly moving hypersurfaces and growth of holomorphic curves into projective varieties with radially distributed targets](https://arxiv.org/abs/2612.08095)
*Duc Quang Si, Thi Nhung Nguyen* · `math.CV` · arXiv:2612.08095v1 · relevance 0.06

- **In one sentence**: The paper proves a spread relation for holomorphic curves from the complex plane into projective space, measured against hypersurfaces that move slowly outside a set of finite measure, and applies it to growth bounds for curves into projective varieties with deficient and radially distributed targets.
- **In plain words**: This is a pure mathematics paper about how fast certain smooth complex-valued maps from the complex plane can grow, and how often they hit a fixed collection of surfaces. The authors study maps that hit "slowly moving" surfaces, meaning surfaces whose defining equations change slowly with the radius, except on a set of small total size. They report a relation that limits how these maps spread across the surfaces and use it to derive growth bounds, and they say examples show the bound is sharp and some assumptions are needed.
- **Why it matters**: Results of this type belong to Nevanlinna-style value distribution theory, which quantifies how often functions take given values; the text does not claim wider importance. It is most relevant to specialists in complex analysis and related areas of geometry.
- **Background needed**: - Holomorphic curve: a complex-differentiable map from the complex plane C into a space, here projective space.
- Projective space and hypersurface: the set of complex points of a fixed polynomial equation; a "target" that the map may hit.
- Value distribution theory (Nevanlinna theory): the study of how often a function takes given values and how fast it grows.
- Slowly moving hypersurface: a target whose equation changes slowly as the radius grows, so its growth is controlled.
- Finite-measure exception set: the rule only has to hold outside a set of small total radial length.
- Deficient and radially distributed targets: conditions on how much a hypersurface is missed, and on how the family of targets is spread out in angle/radius.
- Sharpness: the examples show the bound cannot be improved in general. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we give a spread relation for holomorphic curves from $\mathbb C$ into a projective space and slowly moving hypersurfaces. The hypersurfaces are slow only outside a set of finite measure. As an application, we study the growth of holomorphic curves from $\mathbb C$ into a projective variety with a deficient slowly moving hypersurface and an arbitrary family of radially distributed ones. Some consequences are given, and examples show that the bound is sharp and some assumptions cannot be omitted.

</details>

## Operator algebras and spectral theory

### [Proper infiniteness does not imply \(K_1\)-injectivity](https://arxiv.org/abs/2612.11305)
*Alexander G. Ravnanger, Mikael R{\o}rdam, Ryo Toyota* · `math.OA` · arXiv:2612.11305v1 · relevance 0.12

- **In one sentence**: The paper shows that there is a properly infinite unital C*-algebra that fails to be K_1-injective, answering in the negative the implication that proper infiniteness alone forces K_1-injectivity.
- **In plain words**: This is a result about a family of mathematical objects called C*-algebras, which are collections of operators (generalized "number-like" objects acting on spaces). The author asks whether one natural property, being "properly infinite" (a way of containing copies of itself in a strong sense), automatically brings along another property, K_1-injectivity, which concerns how certain algebraic invariants behave. The paper's finding is that the answer is no: there is an example that is properly infinite but lacks K_1-injectivity.
- **Why it matters**: The text gives only the main statement, so its wider significance is unclear from the excerpt alone. It is a counterexample, which matters for the field because it rules out a plausible implication between two classes of algebras and so narrows what can be assumed in classification and K-theory arguments.
- **Background needed**: - C*-algebra: a algebra of bounded operators on a Hilbert space, closed under adjoints and norm limits, used to model quantum systems and symmetries.
- Unital: the algebra contains an identity element, the operator analogue of the number 1.
- Properly infinite: the identity can be split into two orthogonal pieces, each equivalent to the whole; a strong form of "infinite size."
- K-theory: an invariant that assigns groups K_0, K_1 to an algebra, measuring its structure through projections and unitaries.
- K_1-injectivity: a property about how the K_1 group of the algebra embeds into that of larger algebras containing it; the precise definition is not given in the text.
- Counterexample: a single example showing a general implication is false. · level: research-level

<details><summary>Original abstract</summary>

We prove that there exists a properly infinite unital \(C^*\)-algebra that is not \(K_1\)-injective.

</details>

### [$\mathbb{R}$-linear preservers of nilpotence and quasinilpotence in semisimple Banach algebras](https://arxiv.org/abs/2612.08409)
*Zakariae Aznay, Fadil Chabbabi* · `math.FA` · arXiv:2612.08409v1 · relevance 0.12

- **In one sentence**: The paper studies real-linear surjections between Banach algebras that preserve nilpotence (and related nilpotence-index and quasinilpotence properties) in both directions, showing that for semisimple domains under spanning hypotheses they are central invertible multiples of Jordan isomorphisms, and it gives kernel formulas via the prime and Jacobson radicals.
- **In plain words**: This is about maps between two mathematical systems of operators (Banach algebras) that keep the "nilpotent" elements, meaning elements that some power sends to zero, exactly where they were. The authors ask what such maps must look like when they are invertible and only linear over the real numbers. They find that, under the stated conditions, the maps are essentially Jordan isomorphisms (structure-preserving maps) scaled by a central invertible element, and they describe which elements get sent to zero.
- **Why it matters**: This is a result in the classification of "preserver" problems, which ask how structure-preserving maps of algebras are forced to look once a property is kept. The text does not indicate applications beyond this area, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Banach algebra: a space of bounded linear operators or functions that can be multiplied and has a norm (a notion of size) under which it is complete.
- Nilpotent element: an element x for which some power x^n equals zero; quasinilpotent means powers shrink to zero in norm.
- Preserver problem: asking which maps keep a given property or set unchanged, and what form they must take.
- Jordan isomorphism: a bijective map preserving the "Jordan product" (x y + y x), a weaker notion than preserving full multiplication.
- Semisimple algebra: one with no nonzero nilpotent-like "radical" part; the prime and Jacobson radicals measure such hidden nilpotent pieces.
- Central invertible multiple: a map obtained by multiplying by a fixed invertible element that commutes with everything. · level: research-level

<details><summary>Original abstract</summary>

We study $\mathbb{R}$-linear surjections between Banach algebras preserving nilpotence, nilpotence of index at most $n$, nilpotence of index exactly $n$, or quasinilpotence in both directions. If the domain is semisimple and either algebra is spanned by the corresponding nilpotents, these maps are central invertible multiples of Jordan isomorphisms. For quasinilpotence preservers, the spanning hypothesis concerns all nilpotents. We also establish kernel formulas in terms of the prime and Jacobson radicals.

</details>

## Algebra

### [Post-Lie Structures on the Complex Four-Dimensional Oscillator Lie Algebra](https://arxiv.org/abs/2612.08520)
*Zhiqi Chen, Zhen Zheng, Yiyi Zhu* · `math.RT` · arXiv:2612.08520v1 · relevance 0.18

- **In one sentence**: The paper classifies, up to automorphisms, all post-Lie algebra structures on the complex four-dimensional oscillator Lie algebra, a solvable Lie algebra carrying a bi-invariant Lorentzian metric, reducing the post-Lie identities to thirty polynomial equations in twenty coefficients.
- **In plain words**: This paper is about a family of algebraic structures, called post-Lie structures, that can be placed on one specific four-dimensional algebraic object, the complex oscillator Lie algebra. The authors sort every such structure into isomorphism classes, meaning versions that are equivalent after relabelling. They do this by splitting the cases according to a central generator's associated operator and the diagonal parts of two other operators, then giving normal forms or torus-action descriptions for each case.
- **Why it matters**: The text claims a complete classification without an extra assumption on the product, which is what makes it notable for specialists in this area. Its wider relevance beyond algebra is not stated in the text, so I cannot say what it may connect to.
- **Background needed**: - Lie algebra: a vector space with a bracket operation that measures how elements fail to commute; it encodes continuous symmetries.
- Solvable Lie algebra: one that can be built up through a chain of simpler pieces, loosely a 'mildly non-commutative' structure.
- Centre: the elements that commute with everything in the algebra.
- Bi-invariant Lorentzian metric: a way of measuring lengths and angles compatible with the bracket, with one time-like direction, as in relativity.
- Post-Lie algebra structure: an extra product built from the bracket and a linear map, used in studying geometry and integration on Lie groups.
- Automorphism and isomorphism class: a symmetry of the algebra, and a grouping of structures that are equivalent after change of coordinates.
- Normal form: a standard simplest representative chosen for each class.
- Semisimple / nilpotent operator: loosely, diagonalisable-type versus eventually-vanishing-type linear maps. · level: research-level

<details><summary>Original abstract</summary>

Up to automorphisms, we classify post-Lie algebra structures on the complex four-dimensional oscillator Lie algebra, which is solvable Lie algebras carrying bi-invariant Lorentzian metrics. We determine its derivation algebra and automorphism group, express the post-Lie identities as thirty polynomial equations in twenty coefficients. The classification is organized by the left multiplication associated with a generator of the centre. When this operator is nonzero, the identities force it to be either semisimple or nilpotent of square zero, and we obtain an irredundant list of normal forms. When it vanishes, we stratify the solution set by the diagonal parts of the left multiplications associated with the two noncentral generators of the derived ideal. The strata with one or two nonzero diagonal columns admit unique normal forms. For the remaining stratum, we describe the isomorphism classes by explicit torus actions on quotient vector spaces, together with the identifications induced by the second component of the automorphism group. These results give a complete description of the isomorphism classes without imposing an additional ansatz on the product.

</details>

### [Simple modules of restricted Lie algebras](https://arxiv.org/abs/2612.08351)
*Yu Shi* · `math.RT` · arXiv:2612.08351v1 · relevance 0.18

- **In one sentence**: Classifies simple modules of restricted Lie algebras over algebraically closed fields of characteristic p > dim q, reducing them via a Morita-type functor to reductive Lie algebras, and derives the first Kac-Weisfeiler conjecture together with precise corrected forms of the second Kac-Weisfeiler and Humphreys conjectures.</one_liner>
<parameter name="plain">This paper is about the representation theory of a particular kind of symmetry structure (a restricted Lie algebra) when working in arithmetic where you count modulo a prime p. The authors show that the simple building blocks of these representations can be matched with simpler ones coming from a reductive group, keeping track of dimensions up to a power of p. They use this to confirm the first Kac-Weisfeiler conjecture and to state precise conditions under which two other long-standing conjectures hold.
- **Why it matters**: Kac-Weisfeiler-type conjectures concern how large representations of these algebras must be in terms of their structure, and resolving or sharpening them is a central goal in modular representation theory. The abstract also claims a partial proof of Kac's conjecture for small subgroups of GL(E), with a sharpness bound on dimension; how far these results extend beyond the stated hypotheses is not something the abstract settles.
- **Background needed**: - Lie algebra: an algebra of infinitesimal symmetries, here over a field of characteristic p (arithmetic where p = 0 in the field).
- Restricted Lie algebra: one with a p-th power operation compatible with the bracket.
- Simple module: a representation with no nontrivial proper subrepresentations, the basic building block.
- p-character: a linear-form invariant that records how the p-th power map behaves on the algebra.
- Reductive group: a group built from semisimple parts and a central torus, whose Lie algebra is the simpler target here.
- Nilradical: the largest nilpotent ideal, the part that acts 'trivially' in the reduction.
- Kac-Weisfeiler conjectures: bounds relating the dimensions of representations to the half-rank of a form, in characteristic p.
- Humphreys' conjecture: a related statement about support and dimensions of modules in the same setting. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathfrak{q}$ be a restrictable Lie algebra over an algebraically closed field of characteristic $p>\dim\mathfrak{q}$. Then $\mathfrak{q}=(S\oplus T)\ltimes N$, with $N$ the nilradical and $S\oplus T$ the Lie algebra of a reductive group; $\mathfrak{q}$ has a $p$-map $P_0$ natural on $S\oplus T$ and zero on $N$; and every $p$-map is $P_0$ plus a central $p$-semilinear map. We classify the simple $\mathfrak{q}$-modules. For a linear form $v$ on a Lie algebra, let $d(v)$ be half the rank of the form $v([x,y])$. To every $u\in\mathfrak{q}^*$ we attach canonically the Lie algebra $\mathfrak{l}$ of a reductive group and a linear form $\psi$ on $\mathfrak{l}$, and prove that the simple $\mathfrak{l}$-modules with $p$-character $\psi$ correspond bijectively to the simple $\mathfrak{q}$-modules with $p$-character $u$ for $P_0$, with dimensions multiplied by $p^{d(u)-d(\psi)}$. This bijection comes from an exact, fully faithful functor induced by a surjection, with nilpotent kernel, of the reduced enveloping algebra of $\mathfrak{q}$ at $u$ onto a matrix algebra over that of $\mathfrak{l}$ at $\psi$. For another $p$-map $P$, the simple modules are the same, and an explicit surjective map $\mathfrak{q}^*\to\mathfrak{q}^*$ takes their $P_0$-characters to their $P$-characters. As corollaries we prove the first Kac-Weisfeiler conjecture, and we show that the second Kac-Weisfeiler conjecture and Humphreys' conjecture hold for every $p$-map once the half-rank $d(\chi)$ of a $p$-character $\chi$ is replaced by its corrected half-rank, the least $d(u)$ over the $P_0$-characters $u$ sent to $\chi$ by this map. This gives precise criteria for the original conjectures; for $P_0$, both original conjectures hold at every $p$-character. Finally, we prove Kac's conjecture for connected closed subgroups $G$ of $\mathrm{GL}(E)$ with $\dim G<p$ and $\dim E\le p$; the bound on $\dim E$ is sharp.

</details>

## Representation theory

### [Multicomponent bosonic hierarchies associated with affine and toroidal Lie algebras of type $A$](https://arxiv.org/abs/2612.10908)
*Yi Yang* · `math-ph` · arXiv:2612.10908v1 · relevance 0.10

- **In one sentence**: The paper builds affine and toroidal bosonic hierarchies of Hirota bilinear equations from level -1 charged-boson representations of sl_n-type affine and toroidal Lie algebras, using multicomponent bosonization, and derives reductions, low-order equations (cylindrical KdV, Painlevé XXXIV) and explicit tau-function solutions.
- **In plain words**: This is a mathematical paper about a family of equations that describe how certain quantities change over several "time" variables. The authors start from a known algebraic structure (Lie algebras, which encode symmetries) and translate it into equations by a standard bosonization procedure, splitting the variables into several groups according to a partition. From this they obtain specific equations, including a cylindrical version of the KdV equation and Painlevé XXXIV, and they give explicit solutions built from group orbits.
- **Why it matters**: The work extends a well-developed route from infinite-dimensional Lie algebras to integrable nonlinear equations, and it links that route to named equations from mathematical physics. The text does not say how these results compare with other constructions or what applications they have, so the wider significance is unclear from the text alone.
- **Background needed**: - Lie algebra: an algebraic structure describing continuous symmetries; affine and toroidal versions are infinite-dimensional extensions.
- Level: a fixed integer label on a representation that controls its structure.
- Charged-boson representation: a way of realising the algebra using boson-type (commuting) oscillator variables with charges.
- Bosonization (Friedan–Martinec–Shenker): a technique that rewrites these algebraic objects in terms of boson fields, here in a multicomponent form.
- Hirota bilinear equation: a compact polynomial-type form of nonlinear integrable equations, written in terms of a tau function.
- Tau function: a single scalar function from which the solution of a nonlinear equation is recovered.
- Orbit vector and reduction: special states and a restriction of time variables that simplify the equations.
- KdV and Painlevé equations: classical nonlinear equations from integrable systems and special functions. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we construct affine and toroidal bosonic hierarchies from level $-1$ charged-boson representations of affine Lie algebra $\widehat{\mathfrak{sl}}_n$ and toroidal Lie algebra $\mathfrak{sl}^{\mathrm{tor}}_n$. For each partition $[n_1,\ldots,n_N]$, relabelling the charged-boson modes yields their multicomponent forms. Applying multicomponent Friedan--Martinec--Shenker bosonization, we derive explicit Hirota bilinear equations. For affine orbit vectors $\tau_j$ with $|j|\leq n$, we establish a reduction of the time variables in the associated scalar tau functions. Under stated time assumptions, we derive low-order nonautonomous equations, including the cylindrical KdV and Painlev\'e XXXIV equations. We also construct explicit affine and toroidal tau-function solutions from group orbits.

</details>

### [Knizhnik--Zamolodchikov connection and a Kazhdan--Lusztig correspondence at admissible levels](https://arxiv.org/abs/2612.08440)
*Jianqi Liu, Xingting Wang* · `math.QA` · arXiv:2612.08440v1 · relevance 0.10

- **In one sentence**: The paper shows that, at admissible levels, the braided tensor category of ordinary modules for the simple affine vertex algebra L_ℓ(g) is described by solutions of the Knizhnik–Zamolodchikov equations, and proves a ribbon equivalence with semisimplified tilting modules of U_q(g) at q=e^{πi/(ℓ+h^∨)} for types A, D, E, thereby establishing the Creutzig–Huang–Yang conjecture for all simple g together with a companion paper.
- **In plain words**: This work is about a precise correspondence between two mathematical worlds: the symmetries of certain infinite-dimensional algebras that arise in quantum physics, and the representation theory of quantum groups. The authors study a family of differential equations (the KZ equations) attached to these symmetries, and use their solutions to describe how the symmetric objects combine and move around each other. For the simple Lie algebra types A, D and E, they establish that the two worlds give equivalent structures, and they say the other types are handled by a companion paper.
- **Why it matters**: The result matches two sides of a conjecture by Creutzig, Huang and Yang, so it ties together conformal field theory and quantum group theory in a precise way. The text does not describe wider applications, so any further significance is beyond what it shows.
- **Background needed**: - Lie algebra: a continuous symmetry structure, classified into types A, D, E and others.
- Affine Lie algebra and vertex operator algebra: infinite-dimensional symmetry algebras used in two-dimensional conformal field theory.
- Admissible level: a special numerical parameter (the level ℓ) for which the algebra has well-behaved representations.
- Knizhnik–Zamolodchikov (KZ) equations: differential equations whose solutions encode how the symmetry algebra's building blocks combine as points move around in a configuration space.
- Braided tensor category: a collection of objects and maps between them, with a consistent way of swapping (braiding) objects.
- Quantum group U_q(g) at a root of unity, and its tilting modules; semisimplification removes negligible objects.
- Ribbon equivalence: a structure-preserving equivalence between such categories that also respects a twist (a notion of rotation). · level: research-level

<details><summary>Original abstract</summary>

Let $g$ be a finite-dimensional simple Lie algebra, and let $\ell$ be an admissible level for the affine Lie algebra of $g$. In this paper, we study the Knizhnik-Zamolodchikov (KZ) connection on the vector bundles of coinvariants of the simple affine vertex operator algebra $L_\ell(g)$ over the configuration spaces $X_n$. We prove that the bundle of contracted products of ordinary $L_\ell(g)$-modules is the quotient of the trivial bundle with the KZ connection by an explicit flat subbundle, which is generated by the singular vectors. As a consequence, the morphism spaces of the braided tensor category $O_{\ell,Ord}$ of ordinary $L_\ell(g)$-modules are the spaces of solutions of the KZ equations that vanish on this subbundle, and the associativity isomorphisms and the braiding of $O_{\ell,Ord}$ are given by analytic continuation. As an application, for $g$ of type $A$, $D$ and $E$, we follow an idea of Finkelberg and show that the duality between the KZ connections at the shifted levels $\ell+h^\vee$ and $-\ell-h^\vee$ gives a ribbon equivalence between $O_{\ell,Ord}$ and the semisimplification of the category of tilting modules for the quantum group $U_q(g)$ at $q=e^{\pi i/(\ell+h^\vee)}$, which preserves the highest weights. This proves a conjecture of Creutzig, Huang and Yang in these types. For the other types, we obtain the same equivalence from the Kazhdan-Lusztig equivalence at the level $-\ell-2h^\vee$, which we prove in a forthcoming companion paper. Together, these results establish the conjecture of Creutzig, Huang and Yang for all finite-dimensional simple Lie algebras.

</details>

## Number theory

### [Cyclic Triple Covers of Elliptic Curves and a Hermitian Modular Fourfold I: The Prym Map](https://arxiv.org/abs/2612.10122)
*Ryunosuke Nakano* · `math.AG` · arXiv:2612.10122v1 · relevance 0.23

- **In one sentence**: The paper shows that, for cyclic triple covers of a complex elliptic curve branched at four points, the polarized Prym variety with its induced automorphism determines the cover, and that the Prym map identifies the moduli space of these covers with the complement of an irreducible divisor in a Hermitian modular fourfold.
- **In plain words**: The paper studies a family of geometric objects: three-sheeted "wrapped" surfaces built over a torus-shaped curve, branched at four points. It asks whether a companion object, the Prym variety, carries enough information to recover the original cover and its parameters. The authors show that it does, and they link the space of these covers to a known type of higher-dimensional symmetric space.
- **Why it matters**: The result gives a precise dictionary between a classification problem about covers and a known family of modular objects, which is the kind of link that can make both sides easier to study. The text does not describe applications beyond this identification, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Elliptic curve: a torus-like smooth curve over the complex numbers, which can be written in Hesse form.
- Cyclic triple cover: a surface mapping to the curve with three sheets, where going around a branch point cycles the sheets; the cube root defines it.
- Branch points: points where the sheets come together.
- Prym variety: a lower-dimensional abelian variety attached to a cover, used to study its structure.
- Moduli space: the space whose points are the isomorphism classes of the objects being studied.
- Hermitian modular fourfold: a four-dimensional complex analogue of classical modular forms and symmetric spaces; the paper's title refers to this as "I", so it is the first part of a series.
- Theta functions: special analytic functions on the Prym variety used here to write down explicit coefficients. · level: research-level

<details><summary>Original abstract</summary>

We study smooth cyclic triple covers of a complex elliptic curve that are branched at four points. Both the elliptic curve and the four branch points vary. We show that the polarized Prym variety with its induced automorphism determines the cover with its chosen deck generator. Moreover, the Prym map identifies the coarse moduli space of these covers with the complement of an irreducible divisor in a Hermitian modular fourfold. On a dense open subset of the moduli space, we recover the elliptic curve in Hesse form from three lines whose coefficients are values of theta functions on the Prym variety. These lines also recover the branch divisors and the cube root that defines the cover.

</details>

### [A classification of simple congruences for modular and mock modular forms of weights $1/2$ and $3/2$](https://arxiv.org/abs/2612.08983)
*Wei Wang* · `math.NT` · arXiv:2612.08983v1 · relevance 0.21

- **In one sentence**: The paper classifies when weight 1/2 and 3/2 (weakly holomorphic and mock) modular forms with rational coefficients have simple congruences at infinitely many primes, showing these are exactly the unary theta series combinations, and applies this to specific mock theta functions and the spt_omega function.
- **In plain words**: The paper studies a pattern in the coefficients of certain infinite series that arise in number theory: whether, for a prime number, all coefficients on some fixed residue class (remainders when divided by that prime) are zero. It proves that for forms of weight 1/2 and 3/2 with rational coefficients, this happens for infinitely many primes exactly when the form is built from unary theta series, a specific simple family. The authors then use these results to determine all such patterns for several named functions from the theory of mock theta functions.
- **Why it matters**: The result gives a complete answer to a classification question, so it is a clean statement rather than a partial one. It connects to the broader study of congruences for partition-type functions and mock theta functions, though the text does not say more about wider impact.
- **Background needed**: - Fourier series/coefficients: an infinite series whose terms are the sequence of numbers that encode a function.
- Congruence modulo a prime: two integers agree when their difference is divisible by the prime; "vanish modulo l" means every coefficient on that class is divisible by l.
- Modular forms: highly symmetric functions on the complex plane; weight is a measure of how they transform under those symmetries.
- Weakly holomorphic forms: modular forms allowed to have poles at the cusp (a boundary point), giving a broader class.
- Theta series: sums over integer lattice points of exponentials, the classic example of weight 1/2 and 3/2 forms.
- Mock modular forms: functions that behave like modular forms up to a correction term called the shadow.
- Mock theta functions: Ramanujan's 20th-century functions with mock modular properties; the paper treats the third-order ones.
- Smallest parts function spt: a partition-counting function related to counting smallest parts in integer partitions. · level: research-level

<details><summary>Original abstract</summary>

A Fourier series has a simple congruence modulo a prime $\ell$ if its coefficients vanish modulo $\ell$ on some residue class modulo $\ell$. We prove that a weakly holomorphic modular form of weight $1/2$ or $3/2$ with rational Fourier coefficients admits simple congruences at infinitely many primes if and only if it is a linear combination of unary theta series. The same characterization holds for mock modular forms with rational Fourier coefficients whose shadows lie in the unary theta subspace. In both weights, we also study simple congruences for linear combinations of a fixed finite family of forms, allowing the scalars to depend on $\ell$. We apply our general results to determine all simple congruences for the third-order mock theta functions $f_{\mathrm R}$, $\omega$, and $\nu$, as well as for the smallest parts function $\spt_\omega$.

</details>

## Algebraic geometry

### [Semi-admissible toric resolution of Newton non-degenerate surface singularities](https://arxiv.org/abs/2612.11191)
*Christophe Eyral, Mutsuo Oka, \"Oznur Turhan* · `math.AG` · arXiv:2612.11191v1 · relevance 0.16

- **In one sentence**: The paper introduces a "semi-admissible" subdivision procedure for toric resolutions of Newton non-degenerate surface singularities, aiming to avoid the non-compact exceptional divisors that standard admissible subdivisions produce in the non-convenient case.
- **In plain words**: This paper is about smoothing out pointed or pinched spots on geometric surfaces defined by polynomial equations. The standard method for doing this sometimes adds unnecessary extra steps when the shape involved is "non-convenient." The authors propose a new way of slicing up the relevant geometric diagram that avoids those extra steps while still being practical to compute with.
- **Why it matters**: The text presents this as a fix to a known drawback of an existing method, so its value is mainly to specialists who compute resolutions of singularities. The text does not say how large the saving is or what wider applications it may have, so further impact is unclear from this text alone.
- **Background needed**: - Singularity: a point where a curve or surface fails to be smooth, e.g. a sharp cone tip.
- Resolution of singularities: replacing a singular point with a smooth shape, usually by blowing up (swapping the point for a larger surface of new points).
- Toric methods: a technique that turns a polynomial's geometry into a picture of lattice points and polygons, which makes the resolution easier to compute.
- Newton polygon / dual Newton diagram: a convex shape built from the exponents of a polynomial's terms; its geometry controls the singularity.
- Non-degenerate: a genericity condition on the polynomial's coefficients.
- Subdivision: cutting that shape into smaller pieces; "admissible" and "semi-admissible" name two kinds of allowed cuts.
- Compact exceptional divisor: the new surface created by the resolution is bounded (finite), which is the desired outcome. · level: research-level

<details><summary>Original abstract</summary>

Toric resolutions of Newton non-degenerate functions and surfaces with isolated singularities based on subdivisions of the dual Newton diagram (known as "admissible" subdivisions) typically produce non-compact exceptional divisors in the non-convenient case, thereby introducing unnecessary blow-ups in the resolution of the surface singularity. In the present paper, we introduce a new subdivision procedure, which we refer to as the "semi-admissible subdivision procedure", that overcomes this drawback and is still well-suited to effective computations.

</details>

### [Tropical algebraic dimensions](https://arxiv.org/abs/2612.08734)
*Shu Kawaguchi, Kazuhiko Yamaki* · `math.AG` · arXiv:2612.08734v1 · relevance 0.15

- **In one sentence**: Introduces tropical algebraic independence and tropical algebraic dimension for polyhedral spaces, computes these for curves and tropicalized varieties, and constructs smooth compact irreducible tropical varieties of every dimension n with every tropical algebraic dimension k from 0 to n, using real tori with integral structures and universal tropical abelian varieties.
- **In plain words**: This paper studies a way of measuring the "size" of shapes built from piecewise-straight pieces, called polyhedral spaces, by translating a familiar idea from algebra (whether quantities can be chosen freely without satisfying a hidden relation) into the simpler piecewise-linear setting of tropical geometry. The authors define a dimension of this kind for such shapes and check it on basic examples. They show that for every dimension n of at least 2 and every value k between 0 and n, there is a smooth, compact, irreducible tropical shape whose value is k.
- **Why it matters**: The result shows that this new dimension can take any value between 0 and the ordinary dimension, so it is a genuinely different invariant from the usual one. The text does not say how far this will lead, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - Algebraic geometry studies solution sets of polynomial equations (varieties) and their dimension.
- Algebraic independence: a set of numbers or functions is independent if no nonzero polynomial relation holds among them.
- Tropical geometry replaces multiplication and addition with addition and minimum (or maximum), turning varieties into piecewise-linear polyhedral complexes; the image of a variety under this process is its tropicalization.
- Polyhedral space: a shape glued together from flat convex pieces; "compact" means bounded and "irreducible" means it cannot be split into smaller pieces of the same kind.
- Tori and abelian varieties: standard examples of geometric objects with a group structure; "integral structure" refers to a choice of integer lattice. · level: research-level

<details><summary>Original abstract</summary>

Translating algebraic independence into tropical language yields the notion of tropical algebraic independence. Using this, we introduce the notion of tropical algebraic dimensions for certain classes of polyhedral spaces. A compact irreducible polyhedral curve has tropical algebraic dimension one, while the tropicalization of an irreducible projective variety of dimension $n$ has tropical algebraic dimension $n$. For any $n \geq 2$ and $0 \leq k \leq n$, we show the existence of a compact irreducible smooth tropical variety of dimension $n$ with tropical algebraic dimension $k$. In fact, such examples are given by real tori with integral structures. A key ingredient of the proof is universal tropical abelian varieties under real tori with integral structures, which are also of independent interest.

</details>

## Topology

### [Hard knot diagrams and hard triangulations](https://arxiv.org/abs/2612.08508)
*Alexander He, Corentin Lunel* · `cs.CG` · arXiv:2612.08508v1 · relevance 0.10

- **In one sentence**: The paper gives procedures that generate knot diagrams and triangulations of the solid torus and 3-sphere that resist simplification by standard software (Regina, SnapPy), including 8720 1-vertex 3-sphere triangulations that counter Burton's conjecture on simplification via excess height at most 2.
- **In plain words**: The paper is about how hard it is, in practice, to simplify mathematical descriptions of knots and of 3D shapes. Knots can be drawn in many ways, and some drawings need extra tangles added before they can be reduced to a simpler one. The authors build procedures that produce such stubborn examples, including ones for the unknot (the plain loop), and show that current computer tools struggle with them.
- **Why it matters**: It matters because it shows that the computer tools used by topologists can fail on inputs that are hard in theory, and it supplies a public collection of such test cases. The text reports 8720 triangulations that counterexample a conjecture of Burton, so it bears directly on that conjecture; its wider implications beyond this area are not stated in the text.
- **Background needed**: - Knot: a closed loop tangled in 3D space; a diagram is a 2D drawing of it with crossings.
- Reidemeister moves: local rewrites of a diagram that keep the knot the same; simplifying means applying them to reduce crossings.
- Triangulation: a description of a 3D space built by gluing tetrahedra (triangular-pyramid pieces) together.
- Solid torus and 3-sphere: standard 3D spaces (a doughnut and the 3D analogue of a sphere).
- 1-vertex triangulation: a triangulation in which all corners are identified to a single point.
- Excess height: a complexity measure used in simplification algorithms for triangulations, from Burton's work.
- Regina and SnapPy: widely used software for working with 3-manifolds and knots. · level: research-level

<details><summary>Original abstract</summary>

It is widely known that there exist diagrams of knots which require additional crossings to be simplified using Reidemeister moves. However, these diagrams are hard only in theory, and experimentally they are easily handled by long-refined heuristics. In this work, we provide procedures to generate diagrams of knots, including the trivial knot, that are hard in theory, and also hard in practice for the state-of-the-art software packages Regina and SnapPy. Furthermore, we exhibit the first ever experimentally hard triangulations of the solid torus and the $3$-sphere, together with procedures to generate them; this includes $8720$ triangulations which are counterexamples to Burton's conjecture that all $1$-vertex $3$-spheres can be simplified using excess height at most $2$. We compile thousands of such hard instances, together with implementations of our procedures, in a public repository.

</details>

### [Generation of Rational Hyperbolic Surfaces](https://arxiv.org/abs/2612.08907)
*Vincent Despr\'e, Auguste H. Gezalyan, Benedikt Kolbe et al.* · `cs.CG` · arXiv:2612.08907v1 · relevance 0.10

- **In one sentence**: The paper gives an exact-arithmetic method, implemented in CGAL, for generating fundamental polygons of closed genus-g hyperbolic surfaces in the Poincaré disk, using Keen-style parametrized generators, and studies how translation length affects the resulting one-vertex Delaunay triangulations.
- **In plain words**: The paper describes a practical way to build exact, explicit models of certain curved surfaces (closed hyperbolic surfaces with genus at least 2, meaning at least two "holes"). The builder starts from a point and repeatedly applies carefully chosen geometric moves, with all coordinates kept as exact rational numbers. Experiments show that the translation-length setting must be large enough to get valid shapes, but making it larger further changes little about the resulting triangulations.
- **Why it matters**: Exact, reproducible instances of hyperbolic surfaces give computational geometers a concrete test set for triangulation studies, which is the stated purpose. The text does not claim wider impact, and its relevance beyond this niche is not established.
- **Background needed**: - Hyperbolic surface: a surface of constant negative curvature, here closed and of genus g ≥ 2 (g = number of handles).
- Poincaré disk model: a way to draw the hyperbolic plane inside a circle.
- Fundamental domain/polygon: a single polygon whose edge-pairings tile the whole surface.
- Fuchsian group and surface-group relation: the symmetry group that tiles the plane, and the algebraic rule its generators must satisfy.
- Hyperbolic generator / translation length: a motion along a geodesic axis; its translation length is how far it shifts points.
- Delaunay triangulation (one-vertex): a triangulation with optimal empty-circle-type properties, here with a single vertex on the surface.
- Moduli space: the space of all hyperbolic surfaces of a given genus, up to shape-preserving equivalence.
- Exact arithmetic: computing with rationals rather than floating-point approximations. · level: research-level

<details><summary>Original abstract</summary>

We present a practical method for generating fundamental domains of closed hyperbolic surfaces of genus $g\geq 2$ in the Poincar\'e disk model. Our construction is inspired by Keen's approach to canonical polygons for Fuchsian groups and uses parametrized hyperbolic generators whose translation axes have endpoints distributed around the boundary of the disk. Given a translation length range, we construct corresponding generators and obtain the vertices of a fundamental polygon by successively applying them from a given point according to the surface-group relation. The construction has both rational coordinates and matrix coefficients and is designed with exact arithmetic. We implemented the method using the CGAL library and conducted experiments to study the influence of the translation length on the generated surfaces. The results show that while sufficiently large translation lengths are needed to obtain valid configurations, further increases in translation length have little influence on the geometric characteristics of the resulting one-vertex Delaunay triangulations. We explain that the construction densely explores a restricted, non-degenerate region of the moduli space of hyperbolic surfaces. Our approach provides a simple and effective way to generate exact geometric instances of hyperbolic surfaces for the study of triangulations and other computational geometry problems.

</details>

## Dynamical systems

### [Weighted Entropy and Pressure of Induced Amenable Group Actions](https://arxiv.org/abs/2612.10441)
*Xiaochen Wang* · `math.DS` · arXiv:2612.10441v1 · relevance 0.14

- **In one sentence**: Studies weighted measure-theoretic and topological entropy, and weighted pressure, for induced actions of countably infinite discrete amenable groups on finite factor towers of compact metrizable systems, including a zero-infinity dichotomy and a counterexample for Feng-Huang weighted entropy of subsets.
- **In plain words**: This paper is about a way of measuring how complicated or unpredictable the behaviour of a symmetry-driven system is, when each part of the system is given its own weight. The setting is a group of symmetries that acts on a stack of linked spaces, and the authors work out the smallest and largest possible weighted entropy for certain averaged measures. They also give exact formulas for a related quantity called pressure, and they show that weighted entropy either vanishes or is infinite in several cases.
- **Why it matters**: The text supports this only as a technical result in dynamical systems: it extends entropy and pressure theory to weighted and induced settings. Its wider connections are not stated in the text, so any link to other areas would be a guess.
- **Background needed**: - Group action: a group (here, countable, infinite, and amenable, meaning it has a suitable averaging property) acts on a space by transformations.
- Entropy: a number measuring how fast a system generates new distinguishable information; measure-theoretic entropy uses a probability measure, topological entropy uses only the space.
- Weighted entropy: a variant where different parts of the system or sample are counted with nonnegative weights.
- Factor map / factor tower: a structure-preserving map between systems, stacked into a sequence.
- Empirical measure: an average of point masses over a sample of fixed size.
- Barycenter: the average (center of mass) of a measure, used as a constraint.
- Pressure: a generalisation of entropy that takes a potential function into account.
- Zero-infinity dichotomy: the quantity is either exactly zero or infinite, with nothing in between. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a countably infinite discrete amenable group, and let $\mathbf X$ be a finite factor tower of compact metrizable $G$-systems. For nonnegative weights with a positive first weight, we determine the minimum and maximum weighted measure-theoretic entropies at a prescribed barycenter on empirical measure towers with a fixed sample size, and we obtain exact pressure formulas for barycentric potentials. We establish the zero--infinity dichotomy for the weighted topological entropy of the induced tower and classify its weighted pressure. For $\mathbb Z$-actions with a single factor map, we prove that the zero--infinity dichotomy of covering weighted entropy of subsets is preserved. For the Feng--Huang weighted entropy of subsets on finite towers, we illustrate that zero weighted entropy result no longer holds.

</details>

### [On the Dynamical Information Contained in Finite Koopman Models](https://arxiv.org/abs/2612.09023)
*Derek DeSantis, Yen Ting Lin* · `math.DS` · arXiv:2612.09023v1 · relevance 0.14

- **In one sentence**: The paper asks which dynamical properties of a measure-preserving system can be recovered from a fixed finite-dimensional Koopman model, showing that finite models certify some properties (ergodicity failure, weak mixing failure, common rotation factors) but cannot pin down entropy over a broad class of maps, while restricting to generalized baker maps with bounded branching lets a fixed polynomial observable space identify entropy via eigenvalues.
- **In plain words**: Scientists often approximate a system's behaviour with a small finite matrix built from measurements, called a Koopman model. This paper asks which facts about the underlying system such a small model can actually reveal, as opposed to just converging to the full model in the limit. The authors find that some properties can be read off reliably, while for a broad class of systems the same finite model fits systems with very different entropy (a measure of how unpredictable they are).
- **Why it matters**: It cautions that a good-looking finite approximation does not by itself justify conclusions about every property of a system, and it proposes a clear framework for deciding when such conclusions are justified. The text does not show how widely these ideas will be adopted or applied beyond the theoretical setting.
- **Background needed**: - Dynamical system: a rule that evolves a state over time, here studied with a measure that keeps total probability fixed (measure-preserving).
- Koopman operator: a linear operator that tracks how functions of the state (observables) change under the dynamics, letting nonlinear dynamics be studied with linear algebra.
- Finite Koopman model: a matrix acting on a fixed, finite set of observables, used as an approximation.
- Ergodicity and weak mixing: properties saying that, over long times, the system explores its space thoroughly and forgets its starting point, in increasing strength.
- Kolmogorov–Sinai entropy: a number measuring how quickly a system generates new information, i.e. how unpredictable it is.
- Baker map: a simple stretch-and-fold model of chaos on the unit square; "generalized affine" versions are a parameterized family of such maps.
- Eigenvalues: special numbers of a matrix that characterise its long-term modes of behaviour. · level: research-level

<details><summary>Original abstract</summary>

Finite-dimensional approximations of the Koopman operator are widely used to study dynamical systems from data. However, convergence of these approximations to the full Koopman operator does not establish which dynamical properties can be recovered from a fixed finite model. In this work, we formulate a notion of dynamical identification for measure-preserving transformations, asking whether transformations within an admissible class that have identical finite Koopman models necessarily agree on a given dynamical quantity. We first show that a finite Koopman model determines the largest Koopman-invariant subspace contained in its observable space and the action of the Koopman operator on that subspace. These results yield finite certificates for the failure of ergodicity and weak mixing, as well as the identification of common compact rotation factors. In contrast, we show that, for every prescribed finite-dimensional observable space on the unit square, there exists a finite Koopman model compatible with automorphisms of every finite nonnegative Kolmogorov--Sinai entropy. This ambiguity persists even when finitely many exact lagged compressions are retained. However, by restricting the admissible class to generalized affine baker maps with a bounded number of branches, we show that a fixed polynomial observable space identifies entropy through the eigenvalues of the finite model. Together, these results demonstrate that dynamical identification depends jointly on the admissible class, the choice of observable space, and the dynamical quantity of interest. This work advocates for a complementary direction of research in Koopman theory centered on establishing which questions about dynamical systems finite Koopman models can answer, and under what assumptions their use is justified.

</details>

## Combinatorics

### [The maximum degree of H-free process](https://arxiv.org/abs/2612.09053)
*Changxiang He* · `math.CO` · arXiv:2612.09053v1 · relevance 0.17

- **In one sentence**: This paper proves the Bollobás–Riordan-style conjecture (from Invent. Math. 2010) that, for strictly 2-balanced H, the maximum degree of the random maximal H-free graph produced by the H-free process is at most c_H n^{1-(v_H-2)/(e_H-1)} (log n)^{1/(e_H-1)} with high probability, matching the known minimum-degree lower bound.</parameter>
<parameter name="plain">The paper studies a random process that builds a graph on n points by adding edges one at a time, choosing at random among those that do not create a fixed forbidden pattern H. The process stops when no more edges can be added, giving a random "maximal" graph. The authors confirm a conjecture about how large the biggest number of connections at any single point can be in that final graph: it stays within a predictable size, matching the already-known lower bound on the smallest number of connections.</parameter>
<parameter name="why">Pinning down both the smallest and largest degrees shows that the final graph is quite evenly structured, which is useful for understanding extremal and random graph theory. The text does not say beyond this what further applications it has, so any wider connection is unclear from the text alone.</parameter>
<parameter name="background">- A graph is a set of points (vertices) joined by lines (edges); the degree of a point is how many lines meet it.
- "With high probability" means the statement holds with probability tending to 1 as n grows large.
- H-free: a graph containing no copy of a fixed small pattern H as a subgraph.
- The H-free process: random edge-adding that never creates H; it ends at a maximal H-free graph.
- Strictly 2-balanced: a technical condition on H about how densely its sub-patterns are connected.
- The expression n^{...}(log n)^{...} gives the typical size of degrees, with n the number of vertices and log the natural logarithm.
- The conjecture and lower bound come from a 2010 Inventiones Mathematicae paper; this paper's proof details are not included in the given text.</parameter>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The $H$-free process, for some fixed graph $H$, is the random graph process defined by starting with an empty graph on $n$ vertices and then adding edges one at a time, chosen uniformly at random subject to the constraint that no $H$ subgraph is formed. Let $G$ be the random maximal $H$-free graph obtained at the end of the process. When $H$ is strictly $2$ -balanced, (\textit{ Invent. Math.} 181(2010), 291- 336 ) showed that for some $c> 0$, with high probability as $n\to\infty$, the minimum degree in $G$ is at least $cn^{1-\frac{v_H-2}{e_H-1}}(\log n)^{\frac{1}{e_H-1}}$, and conjectured that the maximum degree $\Delta(G)\leq c_Hn^{1-\frac{v_H-2}{e_H-1}}(\log n)^{\frac{1}{e_H-1}}$, where $c_H$ is a constant depending only on $H$. In this paper, we verify this conjecture.

</details>

### [Difference families of block size $6$ over non-abelian groups](https://arxiv.org/abs/2612.11212)
*Xiao-Nan Lu* · `math.CO` · arXiv:2612.11212v1 · relevance 0.13

- **In one sentence**: Studies difference families with block size 6 over odd-order groups, showing that non-abelian groups with a non-normal subgroup of order 3 are needed for certain short base blocks, and uses this to construct Steiner systems S(2,6,v) for many new orders.
- **In plain words**: The paper is about arranging teams or groups of six items so that every pair of items appears together in exactly one group, a classic problem in combinatorial design. The authors show that for certain sizes of the underlying symmetric structure, the arrangement must rely on a non-commutative group (one where the order of operations matters). Using this, they build such arrangements for 15 new sizes and report that, with earlier nonexistence results, the question is now settled for all sizes below 1000.
- **Why it matters**: The work closes a list of open cases from a standard reference handbook, so it resolves a concrete existence question for a well-known family of designs. Its connection to broader areas is not stated in the text, so any wider significance is unclear from this summary alone.
- **Background needed**: - Steiner system S(2,6,v): a collection of 6-element blocks on v points where every pair of points lies in exactly one block.
- Difference family: a way of building such a design from a group by taking differences of base blocks; "point-regular" means the group acts regularly on the points.
- 1-rotational design: a variant with a fixed point and a cyclic symmetry, used when the point-regular version does not exist.
- Group theory basics: abelian (commutative) versus non-abelian groups; normal versus non-normal subgroups; cosets; cyclic groups Z_n and finite fields F_q.
- Congruence notation: v ≡ 21 (mod 30) means v leaves remainder 21 when divided by 30. · level: research-level

<details><summary>Original abstract</summary>

We study (relative) difference families of block size $6$ over groups of odd order. Such difference families give point-regular Steiner systems $S(2,6,v)$ with $v \equiv 21 \pmod{30}$ and $1$-rotational ones with $v \equiv 16 \pmod{30}$. In these two cases, short base blocks are unavoidable. We show that every short base block is a union of two cosets of a non-normal subgroup of order $3$. In contrast to block sizes $3$, $4$, and $5$, the group must be non-abelian. We also determine which odd integers are orders of groups with a non-normal subgroup of order $3$. We construct point-regular designs for $15$ new orders and $1$-rotational designs for $17$ new orders. These include the orders $v \in \{231,286,316,351,376,406,471,646,651,676\}$, which were listed as unsolved in the Handbook of Combinatorial Designs (2007). Together with nonexistence results, our constructions determine the existence of both types of designs for $v<1000$. For $A$ trivial or $A=\mathbb{Z}_5$, we determine the prime powers $q$ for which there is a difference family with only full base blocks over $A \times(\mathbb{F}_q \rtimes \mathbb{Z}_3)$ relative to the subgroup $A \times \mathbb{Z}_3$. A recursive construction based on these difference families then yields point-regular designs over $\mathbb{F}_q \rtimes \mathbb{Z}_3$ for infinitely many $q \equiv 7 \pmod{30}$ and $1$-rotational designs over $\mathbb{Z}_5 \times(\mathbb{F}_q \rtimes \mathbb{Z}_3)$ for infinitely many $q \equiv 1 \pmod 6$, and more generally over $R \rtimes \mathbb{Z}_3$ and $\mathbb{Z}_5 \times(R \rtimes \mathbb{Z}_3)$, where $R$ is a product of finite fields.

</details>

## Numerical analysis

### [Numerical Approximation of Quasilinear Hyperbolic Problems: A Comparison of PINNs and HHT-$\alpha$ Finite Element Methods](https://arxiv.org/abs/2612.08037)
*Ram Manohar, S. M. Mallikarjunaiah* · `math.NA` · arXiv:2612.08037v1 · relevance 0.15

- **In one sentence**: The paper compares a finite element method with HHT-α time stepping against physics-informed neural networks (PINNs) for solving one-dimensional, nonlinear strain-limiting elastodynamic problems with manufactured solutions.
- **In plain words**: The paper looks at how to compute the motion of a solid material that vibrates or moves while its stiffness depends on how much it is strained, a setting called strain-limiting elasticity. The authors test two numerical approaches: a standard mesh-based method with a special time-stepping scheme, and a neural network trained to satisfy the governing equations. They check both against exact answers that were built into the test problems.
- **Why it matters**: Strain-limiting models are an alternative to classical elasticity for materials under large deformation, so reliable solvers matter for that field. The paper is a methods comparison on simple one-dimensional test cases, so its value lies in showing how the two approaches behave, not in a new physical finding; its broader relevance beyond these test cases is not established by the text.
- **Background needed**: - Elastodynamics: the study of how elastic solids move and vibrate over time.
- Strain-limiting models: materials whose stress stays bounded even as strain grows, unlike classical linear elasticity.
- Hyperbolic PDE: a class of equations describing waves and vibrations.
- Finite element method: splitting a domain into small pieces and solving approximately on each piece.
- HHT-α scheme: a time-stepping rule that damps spurious high-frequency noise in vibration simulations.
- PINN: a neural network trained so its output obeys the physical equations and boundary conditions.
- Manufactured solution: a chosen exact answer used to test a solver, since the true solution is otherwise unknown.
- Convergence order: how fast the error shrinks as the mesh is refined (second order in L2, first order in H1 seminorm here). · level: research-level

<details><summary>Original abstract</summary>

The numerical approximation of a class of quasilinear hyperbolic problems occurring in dynamic strain-limiting elasticity is investigated in this article. To address these problems, two computational approaches are employed: a finite element technique combined with the Hilber-Hughes-Taylor ($HHT-\alpha$) time-integration scheme and a physics-informed neural network ($PINN$) technique. Furthermore, the lifting technique is utilized for the nonhomogeneous Dirichlet boundary value problem, and spatial discretization is performed using continuous piecewise linear elements. Newton's method is applied to solve the resulting nonlinear algebraic systems. The efficiency of the proposed $HHT-\alpha$ techniques is demonstrated for two manufactured solutions with both homogeneous and nonhomogeneous Dirichlet boundary conditions, exhibiting good agreement with exact solutions in key quantities such as displacement, velocity, acceleration, strain, stress, tangent wave speed, and mechanical energies. Additionally, roughly second-order convergence in the spatial $L^2$-norm is revealed by the finite element findings, whereas first-order convergence is observed in the $H^1$-seminorm. Excellent agreement with precise solutions is achieved by the PINN approximations, and the effects of network width and collocation points on approximation precision are highlighted through learning history and sensitivity investigations. Finally, the performance of both strategies in resolving the one-dimensional nonlinear strain-limiting elastodynamic challenges discussed in this investigation is confirmed by the numerical results.

</details>

### [Uncertainty quantification for nonlocal traffic flow: Sensitivity analysis and polynomial chaos methods](https://arxiv.org/abs/2612.09910)
*Jan Friedrich, Simone G\"ottlich, Elisa Iacomini et al.* · `math.NA` · arXiv:2612.09910v1 · relevance 0.14

- **In one sentence**: The paper studies how uncertain parameters propagate through a nonlocal traffic flow model, proving differentiability in the parameter and first-order convergence of a truncated Legendre generalized polynomial chaos expansion, and comparing stochastic Galerkin and stochastic collocation methods.
- **In plain words**: Traffic models use data and settings that are never known exactly, so their forecasts carry uncertainty. This paper asks how that uncertainty spreads through a model of traffic flow where each car's behaviour depends on conditions over a stretch of road rather than at a single point. The authors show the solution changes smoothly with the uncertain parameter, and they test two numerical ways of tracking that uncertainty, which converge quickly when the dependence on the parameter is smooth.
- **Why it matters**: Reliable forecasts from traffic models need honest error bars, so the question of how input uncertainty feeds into predictions matters for planning and control. The text reports only analysis and numerical experiments; it does not say how the methods perform on real traffic data, so practical impact is not established here.
- **Background needed**: - Traffic flow models: equations describing density and speed of vehicles along a road, often as conservation laws (mass is conserved, so cars are neither created nor lost).
- Nonlocal model: the speed or flux at one point depends on traffic over a neighbourhood, not just the local value.
- Uncertainty quantification: estimating how randomness in inputs (here a parameter) affects outputs.
- Generalized polynomial chaos (gPC): representing a random output as a weighted sum of orthogonal polynomials in the random parameter; Legendre polynomials are used for uniformly distributed parameters.
- Stochastic Galerkin: builds coupled equations for the polynomial coefficients, solved as one system.
- Stochastic collocation: solves the deterministic model at chosen parameter values and combines results using quadrature (weighted sums).
- Hyperbolic equations: a class of PDEs describing wave-like transport; "symmetric hyperbolic" refers to a well-behaved structure of the principal part.
- Convergence rate: how quickly the approximation error shrinks as more polynomial terms are used. · level: research-level

<details><summary>Original abstract</summary>

Traffic flow models depend on data and parameters that are inherently uncertain, so assessing the reliability of model forecasts requires understanding how this uncertainty propagates. In this work, we consider a nonlocal traffic flow model and focus on its approximation by generalized polynomial chaos methods. We show that the solution is differentiable with respect to the uncertain parameter. For a uniformly distributed parameter, this yields a first-order convergence rate for the truncated Legendre gPC expansion. Moreover, we consider both the stochastic Galerkin method and stochastic collocation with quadrature-based computation of the coefficients, and show that the stochastic Galerkin system consists of a symmetric hyperbolic principal part and a nonlocal term without derivatives of the modes. Numerical experiments show fast convergence of both methods when the dependence on the parameters is smooth.

</details>

## Logic and foundations

### [A solution to the Erd\H{o}s-Evans-Welsh problem](https://arxiv.org/abs/2612.09330)
*G Conant, J Freitag, D Mubayi et al.* · `math.CO` · arXiv:2612.09330v1 · relevance 0.13

- **In one sentence**: The paper proves that every finite partial projective plane embeds in a finite projective plane, answering a long-standing question of Evans, Welsh and Erdős, and confirms a stronger conjecture of Moorhouse and Williford.
- **In plain words**: The paper settles a question about geometric structures called planes, where any two points lie on exactly one line and any two lines meet at one point. The question asks whether an incomplete version of such a plane (a "partial plane") can always be filled in to form a complete one. The authors prove that it can, and say the proof was found with help from ChatGPT.
- **Why it matters**: The question has been open since 1960 and was raised again by Welsh and Erdős, so resolving it is a clear result within finite geometry. The text also links it to model theory, saying it yields a prime model for the theory of existentially closed projective planes, which is a connection to logic; the text does not go further than that.
- **Background needed**: - Projective plane: a geometry of points and lines where every two lines meet and every two points share exactly one line; a finite one has finitely many points.
- Partial plane: a structure that satisfies the plane axioms only partly, so some pairs of points may lack a connecting line.
- Embedding: placing a smaller structure inside a larger one without changing its relations.
- Model theory: the branch of logic that studies which mathematical structures satisfy a given set of axioms.
- Existentially closed model and prime model: model-theoretic notions for the most "complete-looking" and most basic models of a theory.
- Semifield: an algebraic structure similar to a field, but with weaker multiplication rules; the proof uses a construction of this kind due to Kantor and Williams. · level: research-level

<details><summary>Original abstract</summary>

We prove that any finite partial plane embeds in a finite projective plane. This answers a question asked by Evans in 1960, Welsh in 1976, and Erd\H{o}s in 1979. The proof also confirms a stronger conjecture of Moorhouse and Williford from 2009. Via work of the first author and Kruckman, we obtain a prime model for the theory of existentially closed projective planes. The proof of the main result was found with ChatGPT and uses a semifield construction due to Kantor and Williams.

</details>

### [On computability-theoretic aspects of infinite pictures](https://arxiv.org/abs/2612.09734)
*Nikolay Bazhenov, Manat Mustafa, Nuraly Yerimbet* · `math.LO` · arXiv:2612.09734v1 · relevance 0.11

- **In one sentence**: The paper classifies, using computability-theoretic index sets, how hard it is to decide whether infinite words and two-dimensional pictures are periodic, quasiperiodic, or multi-scale quasiperiodic, and shows the first-order theory of the coverability poset of finite pictures is undecidable.
- **In plain words**: This paper studies repeating patterns in infinite strings of symbols and in infinite two-dimensional grids of symbols, where a repeat may overlap with other copies of itself. The authors ask how hard it is, in the sense of computability, to decide whether such an object has a given kind of repetition. They also study the collection of all finite pictures ordered by this overlapping-repeat relation, and show that the logical theory of that collection cannot be decided by any algorithm.
- **Why it matters**: Repetition structure underlies compression and the description of symbolic data, so precise limits on how hard it is to detect it are of interest to theoretical computer science. The undecidability result for the ordered collection of pictures connects the study of repetitions to general questions about logic and decidability; the text alone does not show further applications.
- **Background needed**: - Infinite word: an endless sequence of symbols; a picture is a two-dimensional grid of symbols.
- Periodic: the object is built by repeating one finite block over and over.
- Quasiperiodic (coverable): every position is covered by some copy of a fixed block, but copies may overlap.
- Computability theory: the study of what can and cannot be decided by an algorithm, and how hard a problem is to decide.
- Index sets technique: a method that measures the difficulty of a class of objects by the logical complexity of the set of indices that describe them.
- Poset: a set with a partial order; here, finite pictures ordered by the coverability relation.
- First-order theory undecidable: no algorithm can settle every first-order logical statement about the structure. · level: research-level

<details><summary>Original abstract</summary>

Repetitions play an important role in the compact representation of symbolic data. Coverability (or quasiperiodicity) captures a form of repetition in which occurrences of a common pattern may overlap. In this paper we investigate two-dimensional coverability for infinite pictures from the viewpoint of modern computability theory. We use the index sets technique to find the computability-theoretic complexity of the following classes of right-infinite words: periodic words, quasiperiodic words, multi-scale quasiperiodic words. We extend these results to coverable and multi-scale coverable infinite pictures. We also consider algebraic and structural properties of the poset of all finite two-dimensional pictures with respect to the coverability relation. In particular, we prove that the first-order theory of this poset is undecidable.

</details>

## Mathematical physics

### [Reduction and superselection of General Relativity on a null surface with boundary](https://arxiv.org/abs/2612.10036)
*Oleksandra Hrytseniak, Luca Mrini, Aldo Riello et al.* · `math-ph` · arXiv:2612.10036v1 · relevance 0.12

- **In one sentence**: Using the Kijowski–Tulczyjew covariant phase space method and reduction by stages, the paper constructs the reduced phase space of General Relativity on a null hypersurface with boundary, compares three corner-term choices, and describes the resulting partial Poisson structure with coadjoint-orbit leaves and a Hamiltonian Lie algebroid description.</one_liner>
<parameter name="plain">The paper studies Einstein's theory of gravity restricted to a light-like surface (a surface traced by light rays, like the edge of a light cone) that has an edge of its own. It asks how to count the independent physical configurations of the system once the constraints and the edge symmetries are taken into account. The authors find that three common ways of handling the edge give equivalent reduced spaces, up to a relabelling of the edge data, and they describe the final structure in terms of symmetry orbits at the two edge points.
- **Why it matters**: Null surfaces and their boundaries are used in approaches to gravitational edge modes, horizons and holography, so a clean description of their phase space may matter there. The text does not itself show applications, so any connection to those areas is a plausible direction rather than a demonstrated result.
- **Background needed**: - General Relativity: Einstein's theory of gravity, where spacetime geometry is the dynamical field.
- Phase space: the space of all possible states of a system, together with a structure (symplectic form) that governs how states evolve.
- Null hypersurface: a surface whose normal direction is light-like, like a light cone's sheet.
- Constraints and Hamiltonian reduction: removing redundant gauge directions and fixing constraint equations to get the true physical state space.
- Corners and boundary terms: edge contributions that are needed for the variational principle and symmetry to be well defined.
- Carrollian boosts and corner diffeomorphisms: symmetries acting on the edge of a null surface.
- Poisson and symplectic structures: mathematical rules for brackets and for conserved flow; coadjoint orbits are standard symmetry-labelled families in this setting.
- Lie algebroid: a generalisation of a Lie algebra that allows the symmetry structure to vary from point to point. · level: research-level

<details><summary>Original abstract</summary>

We compute the fully reduced phase space of General Relativity on null hypersurfaces with boundary using the Kijowski--Tulczyjew (KT) procedure and Hamiltonian reduction by stages. We find that, for the main choices of corner terms for the codimension $1$ presymplectic form considered in the literature (Dirichlet, Iyer--Wald and ADM-compatible) the resulting KT symplectic spaces of kinematical codimension $1$ configurations are equivariantly symplectomorphic up to an identification of the respective flux groups. The resulting symplectic space admits a Hamiltonian action, setting up Hamiltonian reduction by stages of the Raychaudhuri and the Damour constraints, including reduction by the action of residual corner Carrollian boosts. The first-stage reduced space is weakly symplectic. Under regularity assumptions, the fully reduced phase space is given the structure of a partial Poisson manifold, whose admissible leaves are weakly symplectic and are labelled, at each of the two corners, by coadjoint orbits of the flux group $\mathrm{Diff}(S^2)\ltimes C^\infty(S^2)$ of corner diffeomorphisms and Carrollian boosts. Finally, we provide a description of reduction in terms of Hamiltonian Lie algebroids.

</details>

### [A q-deformed Hamiltonian for the one-dimensional Ising model](https://arxiv.org/abs/2612.08472)
*Ignacio S. Gomez, Ian de Jesus Fontenele Lopes* · `math-ph` · arXiv:2612.08472v1 · relevance 0.08

- **In one sentence**: The paper proposes a q-deformed, nonadditive Hamiltonian for the one-dimensional Ising model, using the q-sum from nonextensive statistics, and shows that at zero field its finite-size partition function can be written as a sum over even numbers of domain walls.
- **In plain words**: The Ising model is a standard toy model of magnets: tiny spins on a line that prefer to align with their neighbours. This paper changes the energy rule for that model using a mathematical "q-deformation" borrowed from nonextensive statistical mechanics, which is a framework for systems where energies do not simply add up. The author keeps the usual Boltzmann weighting of energies and shows that, for a finite ring of spins, the resulting sum can be regrouped into only floor(N/2)+1 groups instead of 2^N separate configurations.
- **Why it matters**: The main point is an exact, checkable reduction of a counting problem for a small, well-understood model, and the text says the conventional Ising partition function is recovered as q goes to 1. Its wider relevance to magnetism or nonextensive thermodynamics is a stated direction for future work rather than a demonstrated result, so the significance remains to be judged.
- **Background needed**: - Ising model: a chain of spins, each pointing up or down, with energy from neighbouring pairs; a standard solvable model of magnetism.
- Partition function: the sum of Boltzmann weights (exp(-energy/temperature)) over all configurations; it encodes thermodynamic behaviour.
- Domain wall: a boundary between regions of up and down spins; counting these is a common way to solve the model.
- Transfer matrix: a 2x2 matrix whose products around a chain give the partition function.
- Nonextensive statistics / q-deformation: generalisations (e.g. Tsallis) where a parameter q changes how energies combine; q = 1 gives ordinary statistics.
- Nonadditive Hamiltonian: an energy function that is not simply a sum over local terms. · level: research-level

<details><summary>Original abstract</summary>

We propose a deformation of the one-dimensional Ising Hamiltonian based on the $q$-sum associated with the algebra of nonextensive statistical mechanics. By introducing a fixed energy scale, the deformation acts directly on dimensional local energies and yields a temperature-independent, nonadditive Hamiltonian. Its product representation induces effective couplings between bonds at arbitrary separations, including many-spin contributions. In contrast to formulations based on generalized statistical weights, we retain the ordinary canonical Boltzmann factor. For a finite periodic chain in an arbitrary uniform magnetic field, expansion of this factor gives an absolutely convergent series of traces of $2\times2$ transfer matrices. At zero field, the binomial structure of the corresponding eigenvalues allows the series to be resummed exactly into a finite sum over even numbers of domain walls, with explicit combinatorial multiplicities. For $N$ spins, this reduces the sum over $2^N$ configurations to $\lfloor N/2\rfloor+1$ sectors. The conventional Ising partition function is recovered in the limit $q\to1$ at fixed $N$. These results establish a finite-size analytical framework for subsequent investigations of magnetic observables, nonextensivity and thermodynamic scaling.

</details>

## Optimization and control

### [On Pareto and Nash equilibria for Boussinesq fluids governed by multiplicative controls](https://arxiv.org/abs/2612.08343)
*E. Fern\'andez-Cara, J. L\'imaco, D. Menezes et al.* · `math.OC` · arXiv:2612.08343v1 · relevance 0.15

- **In one sentence**: The paper studies Pareto and Nash equilibrium problems in optimal control for a generalized Boussinesq fluid system (velocity, pressure, temperature) with multiplicative controls acting in both the velocity and temperature equations.
- **In plain words**: The paper looks at how to steer a heated, viscous, incompressible fluid, where the controls act on the fluid's flow and its temperature at the same time. It considers several goals at once, and several competing decision-makers, and asks which control choices are reasonable compromises or stable outcomes. The authors report that the mapping from controls to the resulting fluid state is smooth, that a weighted combination of goals yields Pareto optimal controls, and that a competitive version has at least one Nash quasi-equilibrium.
- **Why it matters**: Mathematical tools for several objectives and several players acting on coupled physical systems, such as heating and flow, are of interest to control theory and to engineering settings where fluid and thermal processes are steered. The text is an abstract only, so its practical reach and the strength of its results beyond the stated contributions cannot be judged from it.
- **Background needed**: - Optimal control: choosing inputs (controls) to make a system behave as desired, often by minimizing a cost.
- Boussinesq model: a simplified set of equations for fluids where temperature changes drive buoyancy-induced flow, as in convection.
- Multiplicative controls: inputs that scale existing terms in the equations rather than adding a separate forcing term.
- Pareto optimality: a choice where no criterion can be improved without worsening another.
- Nash equilibrium: a set of strategies where no player can gain by changing only their own strategy; a quasi-equilibrium is a weaker version under a relaxed definition.
- Control-to-state mapping: the map from a chosen control to the resulting fluid state; "class C-infinity" means it is infinitely smooth. · level: research-level

<details><summary>Original abstract</summary>

In this work, we analyze Pareto and Nash equilibrium problems in an optimal control setting for a generalized Boussinesq model describing the evolution of the velocity field, the pressure and the temperature of a viscous, incompressible fluid subject to thermal effects. The system features multiplicative controls acting simultaneously in the velocity and temperature equations, thereby creating a tightly coupled dynamical setting in which strategic interactions naturally emerge. The main contributions are as follows: (a) We show that the control-to-state mapping is of class $C^\infty$ with respect to the $L^\infty$ norm of the controls; (b) we present and analyze a framework to address multiple control criteria: by assigning positive weights to each criterion, the multi-criteria problem is reduced to a single minimization problem, whose solutions are shown to exist for every choice of the weights and to be Pareto optimal controls; (c) finally, we show that the competitive multiplayer model associated with the system, equipped with quadratic cost functions and appropriate control sets, admits at least one Nash quasi-equilibrium, which can be appropriately characterized by a coupled optimality system.

</details>

### [Gradient descent algorithm for lower-level constrained bilevel optimisation](https://arxiv.org/abs/2612.11217)
*Samuel J. Ward, Alain B. Zemkoho, Selin D. Ahipa\c{s}ao\u{g}lu* · `math.OC` · arXiv:2612.11217v1 · relevance 0.13

- **In one sentence**: Extends the Approximate Implicit Differentiation (AID) gradient method for bilevel programs to constrained, nonsmooth lower-level problems, using generalised Jacobians and Clarke stationarity with a gradient descent rate under strong semismoothness.
- **In plain words**: This paper is about optimisation problems where one problem is nested inside another: an outer decision must be chosen while an inner problem is solved optimally each time. The authors show how a standard trick for estimating the slope of the outer objective can still work when the inner problem has constraints and its solution changes in abrupt, non-smooth ways. The text reports that the method is competitive on small and medium problems and clearly faster on inner problems with tens of thousands of variables.
- **Why it matters**: Many machine learning tasks, such as hyperparameter tuning and meta-learning, have this nested structure, so handling constraints and non-smooth behaviour broadens where gradient-based methods can be applied. The text claims the assumptions hold for four named machine learning applications, but the details of those are not given in the brief, and the wider impact is not established here.
- **Background needed**: - Bilevel optimisation: an outer problem whose objective depends on the solution of an inner optimisation problem.
- Gradient descent: repeatedly stepping downhill along the slope of an objective to find a good solution.
- Implicit function theorem: a calculus result that gives a slope of a solution defined indirectly through equations.
- Approximate Implicit Differentiation (AID): solving the inner problem only approximately, then estimating the outer slope from that.
- Non-smooth functions and Clarke subdifferential: generalised slopes that exist even where a function has kinks or jumps.
- Generalised Jacobian and semismoothness: generalised derivative objects and a regularity condition that make convergence analysis possible.
- Karush–Kuhn–Tucker (KKT) and value function reformulations: standard alternative ways of turning bilevel problems into single-level ones. · level: research-level

<details><summary>Original abstract</summary>

Finding a descent direction for a bilevel program is very difficult, because its feasible set depends on the optimality of the lower-level problem. A popular way to overcome this challenge is the Approximate Implicit Differentiation (AID) approach: the lower-level problem is first solved inexactly, and the hypergradient is then computed via the implicit function theorem. AID has good theoretical convergence rates and is well suited to parallelisation. However, it has typically been developed only for bilevel programs with unconstrained lower-level problems whose optimal solution mappings are differentiable. We drop both assumptions. Without differentiability, the hypergradient may not exist. We therefore introduce a mechanism for computing a generalised gradient within AID, together with a framework guaranteeing that it lies in the Clarke subdifferential of the implicit objective. We then derive a necessary and sufficient condition on the generalised Jacobians involved, along with an algorithmic procedure for selecting Jacobians that satisfy it. Together, these results extend AID to constrained lower-level problems with nonsmooth optimal solution mappings. Under a strong semismoothness assumption, we establish a gradient descent convergence rate to Clarke stationarity of the same order as in the unconstrained case. We also prove that our assumptions hold for four well-known machine learning applications. Numerical experiments compare our approach with the Karush--Kuhn--Tucker and value function reformulations, and other algorithms from the literature. Our method is competitive on small- and medium-scale problems, but significantly outperforms them once the lower-level problem is scaled up to tens of thousands of variables.

</details>

## Statistics theory

### [Mathematical Foundations of Statistical Distances and Divergences](https://arxiv.org/abs/2612.09398)
*Zhengqi Lin* · `math.ST` · arXiv:2612.09398v1 · relevance 0.08

- **In one sentence**: A set of mathematical lecture notes that organizes probability metrics, information divergences, integral probability metrics, kernel mean embeddings, energy distance, and optimal transport by the mechanism each uses to compare probability distributions, and relates these to convergence modes, variational forms, and estimation.
- **In plain words**: This is a set of notes on how to measure how different two probability distributions are, such as two sets of outcomes a model might produce or two populations a test might compare. It sorts the many standard yardsticks for this into families, explains what kind of convergence each one controls, and separates the abstract measures from the practical methods used to estimate them from data. The notes also cover comparing statistical experiments and how Markov operators (rules for random step-by-step change) contract distances, with examples from testing, distribution shift, model evaluation, and robust decision-making.
- **Why it matters**: Many tools in modern statistics and machine learning, such as hypothesis tests and model checks under distribution shift, rely on choosing one of these distance measures, and the choice affects what conclusions are valid. The text is a framework rather than a reported result, so its value lies in clarifying those distinctions; the text does not show specific new findings.
- **Background needed**: - What a probability distribution is, and what it means for two to be "close"
- Basic ideas of convergence (when a sequence of distributions settles toward a limit)
- Rough meaning of "divergence" (a non-symmetric measure of difference, such as one based on information or likelihood)
- Basic notion of a supremum or variational formula (a distance defined as a maximum over a class of test functions)
- Familiarity with hypothesis testing and estimation from samples
- Optional: the idea of "optimal transport" as the cheapest way to move one distribution's mass to match another's · level: research-level

<details><summary>Original abstract</summary>

These notes develop the mathematics of comparing probability laws. The treatment organizes probability metrics, information divergences, integral probability metrics, kernel mean embeddings, energy distance, and optimal transport by the mechanism that defines each comparison. It distinguishes the modes of convergence controlled by the different families, examines their variational representations, and separates population discrepancies from the estimators and algorithms used to compute them. The notes also treat the comparison of statistical experiments and contraction of Markov operators, and use examples from testing, distribution shift, model evaluation, and robust decision-making to connect the mathematical distinctions to applications.

</details>

### [Minimax Optimality of the Moderated MMD and Empirical Moderated MMD Based Two-Sample Test](https://arxiv.org/abs/2612.09468)
*Tong Li, Ming Yuan* · `math.ST` · arXiv:2612.09468v1 · relevance 0.07

- **In one sentence**: The paper studies a moderated maximum mean discrepancy (MMD) two-sample test, introduces a "maximal marginal degrees of freedom" quantity to control its variance and the sample size needed for an empirical kernel, and proves minimax optimality of the test along with adaptive variants and permutation-based Monte Carlo error control.
- **In plain words**: The paper is about a statistical test that asks whether two sets of data come from the same underlying distribution. The authors show that, under a stated assumption about a complexity measure they call the maximal marginal degrees of freedom, this test performs about as well as any test possibly could. They also propose versions that adapt without needing to know how smooth the underlying distributions are, and they say how many random resamples are needed to keep the error rate under control.
- **Why it matters**: Two-sample testing is a basic tool across science and industry, and "minimax optimal" means the test's power cannot be beaten in the worst case, so the result addresses a core question in the theory. The text does not discuss applications, and its significance beyond this theoretical setting is unclear from the abstract alone.
- **Background needed**: - Two-sample test: deciding whether two samples were drawn from the same distribution.
- Kernel / reproducing kernel Hilbert space (RKHS): a way of comparing distributions by mapping data into a space of functions where differences can be measured.
- Maximum mean discrepancy (MMD): a distance between distributions computed in that function space; larger values suggest the distributions differ.
- Moderated kernel: a kernel built from a family of base kernels, weighted to improve the test.
- Minimax optimality: the best achievable worst-case performance over a class of problems, up to constant factors or rates.
- Degrees of freedom (effective): a measure of how complex or flexible a function space is.
- Permutation test with Monte Carlo approximation: calibrating a test by randomly shuffling labels many times, which keeps the type I error (false alarm) rate under control.
- Type I error: rejecting the null hypothesis when it is actually true. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we consider the moderated MMD-based two-sample test. An important quantity called maximal marginal degrees of freedom is introduced. Similar in spirit to the effective degrees of freedom, the maximal marginal degrees of freedom can also represent the complexity of the reproducing kernel Hilbert space. In this work, it plays an important role in the following two aspects. First, it controls the variance of the moderated MMD-based test statistic and therefore determines whether the minimax optimality can be attained. Second, it determines how many samples are required to make the empirical moderated kernel sufficiently close to the moderated kernel. We show that under proper assumption of the maximal marginal degrees of freedom, the moderated MMD-based two-sample test is minimax optimal, and present a condition on the size of the empirical moderated kernel so that the associated test is minimax optimal as well. Adaptive tests are proposed, which achieve an almost optimal rate without having to know the regularity condition of the underlying distributions. All tests are performed using the permutation approach with Monte Carlo approximation so that the type I error rate is controlled rigorously. The number of required Monte Carlo samples is also provided.

</details>

## Statistical methods and applications

### [On empirical-measure large deviations for piecewise deterministic Markov processes](https://arxiv.org/abs/2612.11541)
*Cinja Arndt, Pierre Nyquist* · `math.PR` · arXiv:2612.11541v1 · relevance 0.15

- **In one sentence**: The paper proves empirical-measure large deviation upper and lower bounds for position-velocity piecewise deterministic Markov processes, using the weak convergence approach and a control-theoretic rate function, with explicit results for the zig-zag process in one dimension.
- **In plain words**: The paper studies how unlikely it is for the long-run time average of a randomly moving particle (a continuous-time sampling process) to drift away from its expected long-run distribution. The authors give general conditions under which the probabilities of such deviations decay at a known exponential rate, with an upper bound and a matching lower bound. For the zig-zag process, they confirm the upper-bound conditions in any dimension and the lower-bound conditions in one dimension, where they also compute the optimal controls and an explicit rate function.
- **Why it matters**: The empirical measure of a sampler is a natural way to judge how well it samples a target distribution, and rate functions can indicate how fast it converges. The text does not say how these results will be used in practice beyond this, so the practical reach is unclear from the abstract alone.
- **Background needed**: - Markov process: a random process whose next step depends only on its current state.
- Piecewise deterministic Markov process (PDMP): a process that moves along deterministic paths between random jumps or switches; the zig-zag process is a standard example.
- Position-velocity process: the state includes both a location and a velocity, as in some Monte Carlo sampling schemes.
- Invariant measure: the long-run probability distribution the process settles into.
- Empirical measure: the distribution of time spent in each region over a long run of the process.
- Large deviations: the theory of how the probability of rare, atypical behaviour decays exponentially, quantified by a rate function.
- Weak convergence approach and control problems: a technique that expresses deviation probabilities as optimal-control problems.
- Lyapunov function: an auxiliary function used to show a process is stable and returns to typical behaviour. · level: research-level

<details><summary>Original abstract</summary>

In this paper we consider empirical measure large deviations for position-velocity piecewise deterministic Markov processes (PDMPs), arising in applications such as continuous-time Markov chain Monte Carlo (MCMC) sampling. The empirical measures associated with such processes are natural candidates for assessing the performance of a given sampling method, and large deviation results can be used to study for example the speed of convergence to the target measure. We use the weak convergence approach to large deviations and provide a control-theoretic characterisation of deviations from the invariant measure of the underlying process. For a general class of position-velocity PDMPs we prove a large deviation upper bound under assumptions on existence of an appropriate Lyapunov function, and a matching lower bound under an additional approximation condition involving ergodic controlled processes. For the zig-zag process on $\mathbb{R} ^d$, we verify the assumptions for the upper bound in arbitrary dimension, and the lower-bound assumptions in dimension one. In the one-dimensional setting we also characterise the domain of finite cost for the underlying control problems, compute the optimal controls and derive an explicit formula for the large deviation rate function.

</details>

### [Survival analysis with nonrandomly missing censoring times](https://arxiv.org/abs/2612.11229)
*Takahiro Hoshino, Taisuke Otsu, Tomoki Toyabe* · `stat.ME` · arXiv:2612.11229v1 · relevance 0.15

- **In one sentence**: The paper proposes a likelihood-based estimator for survival analysis when censoring times are missing not at random for participants without an observed event, and studies its efficiency, simulated performance, and a fitted breast cancer model.
- **In plain words**: In long clinical studies, some patients are followed up and their last known time is later lost or never recorded, which makes standard survival estimates unreliable. The authors build a new statistical method that uses the times that were recorded, plus how many were missing, and assumes the chance of recording depends on the time itself. Under stated assumptions, they show the method can recover survival from the full cohort's event data and the complete pairs of times for patients who had events.
- **Why it matters**: Many public cohort datasets drop or impute censoring times, which can bias results, so a method that uses this information directly may matter to people reanalysing such data. The text reports simulations with 800 subjects in which two common alternatives had 1.96 to 2.48 times the proposed estimator's mean squared error, and a breast cancer example; these results are limited to the paper's own settings and assumptions.
- **Background needed**: - Survival analysis: estimating how long until an event (here, recurrence or death) for a group, when some people are still event-free at the end of follow-up (censored).
- Censoring time: the time at which a person's follow-up stopped without an event; here some of these are missing.
- Missing not at random: the chance a value is missing depends on the value itself, so simply ignoring missing cases biases results.
- Likelihood: a function scoring how well a set of parameters explains the observed data; maximising it gives estimates.
- Asymptotic variance bound: a theoretical lower limit on how precise an estimator can be with large samples.
- Inverse probability weighting and multiple imputation: common ways of handling missing data, used here as comparisons.
- Hazard ratio and standardized risk: measures comparing event rates between groups and an overall risk estimate. · level: research-level

<details><summary>Original abstract</summary>

Investigators have excluded patients known to be alive or imputed follow-up for recurrence-free patients when censoring times were missing. To address this problem, which arises in several public clinical cohorts, we develop a new likelihood for estimating survival when censoring times of participants without an observed event may be missing not at random. We use the recorded times and the number missing, allowing recording to depend on the time itself at fixed covariates. Under conditional independent censoring and support conditions, the event status of the full cohort and complete event-censoring pairs for all positives identify survival through the analysis endpoint without censoring times of negatives. Retaining times leaves the asymptotic variance bound unchanged at distributions where unrestricted recording can offset local changes in the censoring-time distribution among negatives. Under a correctly specified structured recording model, we characterize exactly which targets gain precision with estimated recording coefficients. In a two-time example, only the later-risk variance bound falls. In two simulations with 800 subjects and preferential recording of long follow-up, inverse probability weighting and multiple imputation have 1.96-2.48 times the proposed estimator's mean squared error for standardized risk. In the fitted Duke breast cancer model, retaining times lowers the variance bound proportionally more for recurrence risk than for the log hazard ratio comparing oestrogen receptor groups.

</details>

## AI industry news

### [Nori launches an AI agent to help families manage their everyday lives](https://techcrunch.com/2026/12/08/nori-launches-an-ai-agent-to-help-families-manage-their-everyday-lives/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: A news item reports that Nori has launched SuperNori, an AI agent aimed at helping families with everyday tasks such as meal planning, grocery ordering, phone calls, and organizing documents.
- **In plain words**: A company called Nori has released a new AI assistant named SuperNori, designed to help families run day-to-day life. According to the announcement summary, it can plan meals, order groceries, make phone calls, and sort family paperwork. The text is very short, so it does not say how well any of these tasks work or how the product was built.
- **Why it matters**: It is a product launch in the growing market for AI "agents," programs meant to carry out tasks for a user rather than only answer questions. The available text gives no details on performance, privacy, or pricing, so its wider significance is unclear.
- **Background needed**: - AI agent: software that takes actions on a user's behalf, such as ordering items or making calls, instead of only generating text.
- Consumer AI assistants: chatbots and helper apps aimed at ordinary households rather than businesses.
- Product launch claims: company announcements describe intended features, which may not match real-world reliability.
- Missing context: the article is a brief summary with no independent testing, user numbers, or technical details. · level: introductory

<details><summary>Original abstract</summary>

SuperNori can plan meals, order groceries, make phone calls, organize family documents, and more.

</details>

### [Suno wants to redefine what counts as AI-generated music with new label](https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: Suno, an AI music generator, has introduced a new label meant to redefine what counts as AI-generated music, though the excerpt provided is only one sentence long.
- **In plain words**: The AI music company Suno has announced a new label for songs, and the headline says it aims to change what people consider "AI-generated" music. The only text available says the label does not mean there was little or no AI involved in making a song. The article itself is too short to show the label's exact rules or how it will be applied.
- **Why it matters**: Labels that mark how music was made could affect listeners, streaming platforms, and artists who are deciding how to disclose their use of AI tools. The provided text is too thin to say how much this will matter, so the wider impact remains unclear.
- **Background needed**: - Suno is a company whose AI tools can generate complete songs from text prompts.
- "AI-generated" labels are used by platforms and publishers to tell listeners how much AI was involved in a work.
- A label that says AI was not "minimal" or "absent" suggests the category is being defined in a particular way, but the excerpt does not give the definition.
- The excerpt does not say which platforms, rules, or criteria the label uses. · level: introductory

<details><summary>Original abstract</summary>

The new label doesn't indicate that there was no or minimal use of AI in the creation process.

</details>

### [Nvidia’s secret deal with Beijing regulators helped Chinese AI labs catch up](https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: A news report says DeepSeek stated it used Nvidia technology covered by a reported secret arrangement between Nvidia and Chinese government regulators to train a frontier large language model in 2024.
- **In plain words**: The article reports that the Chinese AI company DeepSeek said it used certain Nvidia chip technology to build a leading AI language model in 2024. According to the headline, that use was tied to a secret deal between Nvidia and Beijing regulators, which the article says helped Chinese AI labs catch up with rivals. The text provided is only a single sentence, so the details of the deal and the evidence for the claim are not available here.
- **Why it matters**: Export controls and chip access shape which AI labs can build the most capable models, so an arrangement of this kind could matter for the competition between US and Chinese AI development. Because the source text is very short and the deal is described as secret, the full scope and accuracy of the claim cannot be judged from this item alone.
- **Background needed**: - LLM (large language model): an AI system trained on huge amounts of text to generate and understand language, such as chatbots.
- Frontier model: one of the most capable, cutting-edge AI models available at a given time.
- Nvidia: a US company that makes the graphics processing units (GPUs) widely used to train AI models.
- Export controls: US government limits on selling advanced chips and related technology to China.
- DeepSeek: a Chinese AI company that develops LLMs.
- Note: the source is a single sentence; the headline's claims about a secret deal and its effects are not detailed in the text provided. · level: introductory

<details><summary>Original abstract</summary>

DeepSeek said it used technology subject to a secret deal between Nvidia and the Chinese government to train a frontier LLM in 2024.

</details>

### [Instinct and DoorDash team up for agent-led deliveries](https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/)
*Lucas Ropek* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: A short news item reporting a new partnership between Instinct and DoorDash aimed at letting AI agents place food delivery orders on a user's behalf.
- **In plain words**: The article covers a new partnership between two companies, Instinct and DoorDash, that would let an AI assistant handle ordering food for you. The text says the deal "threatens to bring a new level of automation" to food delivery, but it gives few specifics about how the system works or how it will be offered to customers.
- **Why it matters**: It is a small example of AI "agents" (programs that take actions for a person, not just answer questions) being connected to a real consumer service. The text does not give enough detail to judge how significant it will be in practice.
- **Background needed**: - AI agent: software that carries out multi-step tasks, such as placing an order, on a user's behalf.
- Food delivery platform: a service like DoorDash that connects customers, restaurants and drivers.
- Partnership announcements often describe plans before products are widely available, so details may change.
- The article is brief and gives no figures, timelines, or technical description. · level: introductory

<details><summary>Original abstract</summary>

Want AI to order a burrito for you? A new partnership between Instinct and DoorDash threatens to bring a new level of automation to food delivery.

</details>

### [Quiver debuts a newsreader that uses AI to organize articles by topic](https://techcrunch.com/2026/12/08/quiver-debuts-a-newsreader-that-uses-ai-to-organize-articles-by-topic/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: Quiver has launched a news reader app that combines articles, podcasts, videos, and social posts into one timeline and uses on-device AI to let users filter that content by topic.
- **In plain words**: A new app called Quiver puts news stories, podcasts, videos, and social media posts into one single feed. It uses AI that runs directly on your phone or computer, rather than on a remote server, to sort and filter the content by subject. The text is brief and does not say how well the sorting works.
- **Why it matters**: It is a small example of AI being built into everyday consumer software to deal with information overload. The source does not give details on accuracy, privacy terms, or user uptake, so its wider significance is unclear.
- **Background needed**: - A "news reader" is an app that gathers content from many sources into one list.
- "On-device AI" means the AI model runs locally on the user's hardware instead of sending data to a company's cloud servers, which can affect privacy and speed.
- "Filtering by topic" means automatically grouping items under subjects such as sports or science so users see only what they choose.
- The article is a short product announcement, so it reflects the company's own description of the app. · level: introductory

<details><summary>Original abstract</summary>

Quiver's new app brings news, podcasts, videos, and social media posts into a single timeline, using on-device AI to help you filter content by topic.

</details>

## Model architectures and training

### [All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis](https://arxiv.org/abs/2612.09309)
*David Litman, Terrence J. Sejnowski* · `cs.AI` · arXiv:2612.09309v1 · relevance 0.31

- **In one sentence**: Across chess-playing neural networks that differ in architecture, training objective, and size, the authors report that blunder detection tracks playing strength and that internal representations align (via nearest neighbors, linear stitching, attention-head similarity, and training-time convergence), offered as evidence for the Platonic Representation Hypothesis in a controlled domain.
- **In plain words**: Researchers asked whether different artificial intelligence programs that play chess end up building the same internal picture of the board, even when they were built in very different ways. They compared public chess models trained by imitating humans, by playing themselves, or by distillation, using different designs and sizes. They found that how well a model spots tempting blunders depends on how strong it is rather than how it was trained, and that the models' internal workings show several signs of lining up with each other.
- **Why it matters**: If strong models converge on a shared internal representation, that is a concrete test of an idea about how capable AI systems might behave in general, and chess offers a setting where the true answer is known. The text itself raises the open question of whether expert human brains share these representations, citing early brain imaging evidence, but this is only mentioned as an open question and is not established here.
- **Background needed**: - Neural network: a program whose behavior is learned from data; its "activations" are the numbers inside it when it processes an input.
- Representation: the internal encoding a network uses to organize what it knows, such as the layout of a chess board.
- Platonic Representation Hypothesis: the proposal that more capable networks, whatever their design or data, converge toward a shared model of the world.
- Blunder: a move that loses material or the game badly; "decodability" means a simple probe can read out from the network's internals whether a position contains a blunder.
- Linear stitching: connecting one network's early layers to another's later layers through a single learned mapping, to test whether they speak a common internal language.
- Attention head: a component of a transformer model that weighs which parts of the input to focus on.
- Self-play and distillation: training by playing against oneself, or by learning from another model's outputs. · level: research-level
- Matched keywords: transformer, attention, distillation, architecture

<details><summary>Original abstract</summary>

The Platonic Representation Hypothesis posits that as neural networks become more capable, their internal representations converge toward a shared model of the world that generated their data, regardless of architectures, objectives, or modalities. Chess is a natural testbed: positions have ground truth value, and public models differ widely in training data, training objective (human imitation, self-play, distillation), architecture (square-token transformers, a convolutional network, a transformer that reads the position as text), and size. We began with the hypothesis that outcome-trained networks would build better machinery to recognize tempting blunders than imitation-trained ones. This prediction failed. The decodability of blunders from a model's activations follows playing strength, not training regime. We then directly tested the convergence of representations: (i) In middle layers, nearest neighbors are shared by each pair of models. (ii) A single learned linear map stitches the early layers of one model into the late layers of another, including a convolutional neural network stitched with a transformer, and the stitched models remain strong. (iii) Highly similar attention heads are learned independently across square-token transformers. (iv) Two networks with different architectures and data grow increasingly aligned with each other as they train. Together, these results indicate that strong chess models, however built, converge on a shared internal representation of the board, evidence for the Platonic Hypothesis in a controlled domain. Whether expert human brains converge on the same representations is an important open question, with early brain imaging evidence suggesting they do.

</details>

### [Hands-on Policy Distillation for Diffusion](https://arxiv.org/abs/2612.10977)
*Kuanning Wang, Tianyi Xu, Chuyu Shen et al.* · `cs.LG` · arXiv:2612.10977v1 · relevance 0.30

- **In one sentence**: HOPD is a method for distilling a large pretrained diffusion teacher into a smaller student across different model spaces over long denoising trajectories, using Additive Jump Backpropagation (AJB) to pass supervision through sparsely sampled rollout steps.
- **In plain words**: Image and video generators work by starting from noise and cleaning it up over many steps. This paper looks at teaching a smaller generator to copy a larger one, even when the two models work in different internal spaces, and does so without changing the number of steps the student uses. The authors propose a method, Hands-on Policy Distillation (HOPD), that keeps training stable with a small computation budget by matching outputs in the teacher's space.
- **Why it matters**: Training signals that pass backward through long chains of steps are hard to make stable, and the paper reports that simply spending more compute does not fix this. The reported result that adding HOPD during pretraining reached a GenEval score of 66.55% in 9 extra GPU-hours, versus about 37.73% for standard pretraining with roughly ten times the compute, suggests the approach may be cost-effective, though this is a single reported comparison and its broader reliability is not established by the text.
- **Background needed**: - Diffusion models generate samples by iteratively denoising random noise over many steps.
- Distillation: training a smaller or faster "student" model to imitate a larger "teacher" model.
- Backpropagation: the standard way neural networks compute how to adjust their weights; through many steps it can become unstable or expensive.
- Reinforcement learning (RL): learning from reward signals, here noted as facing a similar difficulty when rewards only depend on final outputs.
- GenEval: a benchmark that scores how well text-to-image models follow prompts.
- GPU-hours: a measure of computing cost. · level: research-level
- Matched keywords: attention, pretraining, distillation

<details><summary>Original abstract</summary>

We study cross-space long-trajectory distillation, a setting that has received limited research attention despite its substantial potential to advance diffusion models across both pretraining and post-training. In this setting, diffusion students inherit generative skills from pretrained teachers while preserving their original sampling schedules. Nonetheless, backpropagating supervision from generated samples through long denoising trajectories remains challenging, as increasing computation alone does not ensure steady convergence, a limitation also well known in Reinforcement Learning (RL) when optimizing rewards on final outputs. We present Hands-on Policy Distillation (HOPD), which achieves stable learning even with a small backward budget by matching distributions in teacher space. At its core is Additive Jump Backpropagation (AJB), a novel method that approximates trajectory outputs with bounded error using sparsely selected rollout steps and propagates supervision through independent local gradients. Moreover, AJB extends to and improves conventional step distillation and RL. Experiments demonstrate effective knowledge transfer even between vastly different models, e.g., from 22B LTX-2.5 to a 1.3B Wan2.1 student. Notably, incorporating HOPD during pretraining boosts the GenEval score to 66.55% in just 9 additional GPU-hours, while standard pretraining from the same checkpoint hovers around 37.73% despite about ten times as much compute. Our project page is available at https://sressers.github.io/HOPD

</details>

## Machine learning theory

### [A Sample Complexity Bound for Deep Neural Networks with Frobenius and Operator Norm Constraints](https://arxiv.org/abs/2612.08890)
*Ohad Shamir* · `cs.LG` · arXiv:2612.08890v1 · relevance 0.25

- **In one sentence**: The paper proves a size-independent Rademacher complexity bound for feedforward networks with Lipschitz coordinate-wise activations and weight matrices constrained in operator and Frobenius norm, where the Frobenius dependence is a sum of squared products of consecutive layer bounds.
- **In plain words**: The paper studies how many training examples a neural network needs before what it learns from them carries over to new data. It gives a mathematical guarantee for a broad family of networks in which each weight matrix is kept within size limits. The main claim is that the guarantee does not depend on how wide the network is and grows in a controlled way as the network gets deeper.
- **Why it matters**: Bounds that ignore network width help explain why very large networks can still generalize, which is a central open question in learning theory. The text does not say how tight the bound is or how it compares numerically with other bounds in practice, so its practical significance is uncertain from this summary alone.
- **Background needed**: - Sample complexity: how much training data is needed for a model to generalize reliably.
- Rademacher complexity: a measure of how well a function class can fit random noise; smaller values imply better generalization guarantees.
- Feedforward neural network: layers of weight matrices with a nonlinear activation applied between them.
- Lipschitz activation: a nonlinearity whose output changes by at most a bounded amount when its input changes.
- Operator norm and Frobenius norm: two ways of measuring the size of a matrix (largest stretching factor versus overall entry size).
- Size-independent bound: a guarantee that does not grow with the number of parameters or the width of layers. · level: research-level
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

We prove a new size-independent Rademacher complexity bound (which implies sample complexity bounds) on the class of feedforward neural networks with Lipschitz activations, and weight matrices with bounded operator and Frobenius norms. For fixed operator norms, its dependence on the Frobenius norms scales as $\sum_{j}(b_jb_{j+1})^2$, where $b_j$ is a bound on the Frobenius norm of the matrix at layer $j$. Unlike existing bounds, it is simultaneously independent of the network width, has Frobenius-norm dependence that scales gracefully with the network depth, and applies to general Lipschitz coordinate-wise activations.

</details>

### [Optimal-Value Estimation in Linear Bandits: Geometry, Randomization, and Adaptivity](https://arxiv.org/abs/2612.11476)
*Amirhossein Meisami* · `cs.LG` · arXiv:2612.11476v1 · relevance 0.24

- **In one sentence**: The paper shows that estimating the optimal reward value in a linear bandit (without identifying the best action) needs a sample complexity that depends on the geometry of the action set, giving tight minimax rates for the hypercube and the ball and bounds for general action sets, and it refutes a conjectured universal d-fold saving.
- **In plain words**: The question is how much data you need to learn the best possible score in a setting where you choose options and receive noisy feedback, without needing to pin down which option is best. The paper answers this for several shapes of option sets: it shows the earlier claim of a factor-of-d saving holds for a ball-shaped set but not in general, since for a cube-shaped set the saving is only logarithmic. It also compares fixed designs, randomized designs and adaptive learners on the ball.
- **Why it matters**: It qualifies a recent claim that estimating the optimal value is cheaper than finding the optimal action, showing the size of that saving depends on the shape of the action set. The text does not say how it bears on practical applications.
- **Background needed**: - Linear bandit: a repeated choice problem where each option is a vector x, and the reward is the inner product of x with an unknown parameter vector theta, observed with Gaussian (bell-curve) noise.
- Sample complexity: the number of observations needed to reach a target accuracy epsilon with confidence 1 minus delta.
- Minimax rate: the best worst-case guarantee achievable by any method, up to constant factors.
- Action set geometry: the shape of the set of allowed options (ball, cube, cross-polytope); the shape changes the answer.
- Adaptive vs. non-adaptive design: whether later choices can depend on earlier observations.
- Moment-matching priors (Cai and Low 2011): a standard technique for proving lower bounds by comparing two indistinguishable distributions.
- Big-O and Theta notation: Theta means the rate is tight up to constants. · level: research-level
- Matched keywords: sample complexity, minimax

<details><summary>Original abstract</summary>

In a linear bandit with a known action set $X\subset\mathbb{R}^d$ and Gaussian noise, how many samples are needed to estimate the optimal value $\max_{x\in X}\langle x,\theta\rangle$ to accuracy $\varepsilon$, without finding an optimal action? Maiti, Xu and Jamieson (2026) showed that $O(d\log(1/\delta)/\varepsilon^2)$ samples suffice on the Euclidean ball, a factor of $d$ fewer than identifying an $\varepsilon$-optimal action, and asked whether this holds for every action set. It does not. On the hypercube $\{\pm1/\sqrt d\}^d$ the minimax sample complexity at fixed confidence is $\Theta(d^2/(\varepsilon^2\log d))$, and so is that of every full-dimensional affine image of the cube, including $\{0,1\}^d$; the saving over identification is a factor of $d$ on the ball, $\log d$ on the cube and a constant on the cross-polytope. Because every vertex of the cube puts weight $1/\sqrt d$ on every coordinate, an adaptive learner learns about any single coordinate no faster than a non-adaptive one, so the moment-matching priors of Cai and Low (2011) apply; a projection lemma extends the bound to affine images. On the cube a deterministic design fixed in advance attains the rate. On the ball, by contrast, such a design needs $\Theta(d^{3/2}/\varepsilon^2)$ samples, a randomized design fixed in advance $\Theta(d\log d/\varepsilon^2)$, and an adaptive learner $\Theta(d/\varepsilon^2)$; the logarithmic factor is the cost of preparing for every scale of $\|\theta\|_2$ at once, and becomes $1+\log\min\{d,(R/\varepsilon)^2\}$ when $\|\theta\|_2\le R$ is known with $R\ge6\varepsilon$. For the cube we also settle the joint dependence on $(\varepsilon,\delta)$ outside a narrow range of very small $\delta$, and we give bounds for every action set.

</details>

## Large language models

### [Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support](https://arxiv.org/abs/2612.11526)
*Qi Chen, Dexi Liu* · `cs.CL` · arXiv:2612.11526v1 · relevance 0.16

- **In one sentence**: Co-RAG reframes retrieval-augmented generation for emotional support by indexing historical cases as fine-grained cognitive-distortion units linked to ordered support-strategy sequences, rather than retrieving whole cases by semantic similarity.
- **In plain words**: Chatbots that give emotional support often look up similar past conversations to help write a reply, but they tend to match on surface topics like shared events. This paper proposes instead matching on the specific unhelpful thinking pattern (a "cognitive distortion", such as catastrophizing) that a person shows, and on the sequence of support moves that human helpers used for that pattern. The authors report that this approach beat direct generation and two other retrieval baselines in automatic scoring on PsyQA, and got the best overall-quality average rank in a blinded human comparison.
- **Why it matters**: It targets a specific weakness of similarity-based retrieval: similar stories can still need different help. The transfer results on two other datasets suggest it may generalize, but the text says the gains were most consistent only when enough dialogue context was available, so the benefit is conditional.
- **Background needed**: - Retrieval-augmented generation (RAG): a language model first fetches relevant stored examples and uses them while writing its answer.
- Cognitive distortion: a habitual, often inaccurate way of thinking (e.g., all-or-nothing thinking) that psychology literature links to emotional distress.
- Support strategies: the kinds of moves a helper makes, such as asking questions, reflecting feelings, or offering suggestions, often used in order.
- PsyQA, ESConv, SMILEChat: public emotional-support datasets (PsyQA and SMILEChat are Chinese-language; ESConv is English).
- Automatic evaluation vs. blinded human evaluation: machine scores versus judges who do not know which system produced each reply.
- Fine-tuning: further training a model on task data; Co-RAG does not do this for the response generator. · level: research-level

<details><summary>Original abstract</summary>

Retrieval-augmented generation can leverage historical support cases for emotional-support response generation. Yet semantic similarity between complete cases is only an indirect retrieval objective: event and topic overlap may dominate without explicitly ensuring that the retrieved case addresses the same cognitive problem. We propose Co-RAG for cases with identifiable cognitive distortions. Rather than adding labels to complete cases, Co-RAG redefines each retrievable entry as a fine-grained cognitive-distortion unit linked by source evidence to ordered support-strategy sequences from human responses. For a new post, it identifies such units, retrieves aligned entries, and uses their sequences as optional organizational guidance. On PsyQA, Co-RAG outperforms direct generation, Naive-RAG, and LightRAG in automatic evaluation and obtains the best overall-quality mean rank in blinded evaluation. Transfer experiments on English ESConv and Chinese SMILEChat show the most consistent gains when sufficient dialogue context is available, without task-specific fine-tuning of the response generator.

</details>

### [Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning](https://arxiv.org/abs/2612.10638)
*Ruijie Du, Yanning Shen* · `cs.CL` · arXiv:2612.10638v1 · relevance 0.16

- **In one sentence**: Proposes jointly fine-tuning a small student language model and its retriever under a distillation objective, so the retriever learns to fetch evidence suited to the student rather than to the large teacher.
- **In plain words**: Retrieval-augmented systems answer questions by first looking up documents and then writing an answer from them, but the best systems use very large language models that are expensive to run. This paper asks how to train a smaller model to do the same job well, and argues that the search component should be trained alongside it, since a small model may need different documents than a large one. The authors report that their joint method beats plain distillation, that models trained on single datasets carry over to mixed-source question answering, and that perplexity (a measure of how well a model predicts text) improves.
- **Why it matters**: Making question-answering systems cheaper to run without losing accuracy matters for deployment, and the idea of tailoring the retriever to the model that reads its output is a sensible extension of existing distillation work. The text gives only the abstract, so the size of the gains and how well they hold up across settings cannot be judged from it.
- **Background needed**: - Retrieval-augmented generation (RAG): a system first searches a document collection for relevant passages, then has a language model write an answer using them.
- Retriever: the search component that selects the passages.
- Knowledge distillation: training a small "student" model to imitate a large "teacher" model.
- Fine-tuning: further training an existing model on a specific task.
- Perplexity: a score for how well a language model predicts text; lower is better.
- Mixed-source QA: question answering over questions drawn from several different datasets. · level: intermediate

<details><summary>Original abstract</summary>

Retrieval-Augmented Generation (RAG) improves language model generation by incorporating external documents, but most RAG systems rely on large language models (LLM) that are costly to deploy and difficult to fine-tune. Knowledge distillation provides a natural way to transfer the capability of a large teacher model to a smaller student model. However, existing distillation methods mainly focus on the generator and neglect the interaction between retrieval and generation. In RAG, a retriever optimized for the teacher may not be optimal for the student, since smaller models can have different reasoning capacity and may require different retrieved evidence. In this paper, we study student-aware retrieval distillation for RAG, where both the student language model and retriever are trainable. We propose a joint distillation objective that transfers teacher knowledge while adapting the retriever to better support the student generation process. Experiments show that the proposed method outperforms pure distillation, and that models trained on individual datasets can generalize to mixed-source QA settings. Perplexity results also show clear improvements under the proposed objective, indicating that the retriever provides context more compatible with the student generation behavior.

</details>

## Computer vision

### [TEMPURA: TEMPoral Understanding via Rerouting of Activations to Deeper Layers in Video MLLMs](https://arxiv.org/abs/2612.11552)
*Keanu Nichols, Dahye Kim, Zhuoqi Chen et al.* · `cs.CV` · arXiv:2612.11552v1 · relevance 0.14

- **In one sentence**: The paper probes how temporal (over-time) information flows through video multimodal LLMs and proposes TEMPURA, a lightweight add-on that routes intermediate visual-encoder features to the language decoder via relay tokens while keeping pretrained components frozen.
- **In plain words**: Video AI models that answer questions about videos often struggle with fine-grained questions about timing and order of events. The authors checked inside these models and found that the visual part's middle layers carry more time-related information, which fades by the final layers. They then add a small trainable module, about 1.1 million parameters, that passes those middle-layer features directly to the language part of the model.
- **Why it matters**: It offers a concrete account of where temporal signal gets lost in video models and a cheap way to recover some of it, with reported gains on several benchmarks. The text reports gains of up to 8.2, 5.1 and 3.1 points on three models, but it does not show how general these gains are beyond the paper's own tests.
- **Background needed**: - Multimodal LLM (MLLM): a language model that also takes images or video as input.
- Visual encoder and language decoder: the video is first processed by a vision network, then its output is read by a text-generating model.
- Layers: stacked processing steps inside a neural network; earlier and middle layers often hold more low-level detail than final layers.
- Linear probing: training a simple classifier on a layer's internal activations to test whether a property (here, timing) is readable from them.
- Frozen components: the large pretrained parts are not updated; only the small added router is trained.
- Relay tokens: extra special tokens that carry the routed features into the language model.
- Temporal reasoning: answering questions about order, timing, or duration of events in a video. · level: research-level

<details><summary>Original abstract</summary>

We study how temporal information is represented and flows through Video-MLLMs to explain their poor fine-grained temporal reasoning. Interpretability-based linear probing reveals that, across MLLMs, intermediate visual-encoder layers are temporally rich, but this signal dilutes toward the final layers. Motivated by this, we introduce TEMPURA, a lightweight framework that routes intermediate visual representations to the language decoder through relay tokens, leaving the native visual pathway intact. We explore three routing designs within TEMPURA, each using as few as 1.1M parameters with all pretrained MLLM components frozen. Regardless of the router, TEMPURA improves average accuracy across eight temporal reasoning and video understanding benchmarks by up to 8.2 points on InternVideo2-Chat-8B, 5.1 points on VideoChat2-Mistral-7B, and 3.1 points on Qwen2.5-VL-7B. We further compare TEMPURA against competing approaches and demonstrate superior performance in both temporal reasoning and video understanding. Our findings show where and how MLLMs process temporal signal, and offer a computationally efficient way to resurface it for better performance.

</details>

### [The Object Is the State: A Configuration World Model for Procedural Video Understanding](https://arxiv.org/abs/2612.10137)
*Di Wen, Wenhao Guo, Kailun Yang et al.* · `cs.CV` · arXiv:2612.10137v1 · relevance 0.13

- **In one sentence**: The paper proposes OCWM, a world model that tracks each component of an assembled object as absent, in progress, or in place, and combines per-frame visual evidence with learned rules for how states can change, to improve the timing of state transitions in procedural videos.
- **In plain words**: The paper is about watching a video of someone building a machine or cooking a dish and working out where they are in the process: which parts are finished, what state the object is in, and whether something went wrong. The authors argue that tracking the object's physical state is a better way to do this than labeling each frame with an action, because the procedure moves forward when the object changes. Their model recognizes the states about as well as a strong existing baseline but times the moments of change more accurately.
- **Why it matters**: Reported gains in transition timing are sizable on the IMPACT and IndustReal assembly benchmarks and a cooking benchmark, which suggests that explicit state tracking may matter for procedure monitoring in factories and kitchens. The text does not show how well this transfers beyond these benchmarks, so the practical reach is uncertain.
- **Background needed**: - Temporal action segmentation: labeling every frame of a video with the step or action happening then.
- Transition F1: a score for whether the model places state changes within a set time window (here one second) of the annotated change.
- World model: a model that keeps an internal estimate of the state of the world and predicts how it changes over time.
- Posterior / exact inference: the updated probability of each hidden state given the evidence seen so far, computed exactly rather than approximated.
- Frozen features: a pretrained visual encoder whose weights are not retrained for this task.
- Benchmarks named: IMPACT and IndustReal (industrial assembly videos) and CaptainCook4D (cooking videos). · level: research-level

<details><summary>Original abstract</summary>

A central question in procedural video understanding, for tasks such as assembling a machine or cooking a dish, is where the procedure stands: which steps are complete, what state the object is in, and whether a mistake has occurred. We argue that progress in such procedures is better represented by the state of the manipulated object than by frame-wise action or step labels. The procedure advances when the object changes, whereas many actions leave it unchanged. Recognizing this state well does not mean timing its changes well. On the standard split of the IMPACT assembly benchmark, the strongest temporal action segmentation model on the same frozen video and image features recognizes the component states almost as well as our model. Yet its transition-F1, which scores changes within one second of their annotation, is 8 points lower. We introduce the Object-Configuration World Model (OCWM), a world model whose state is the configuration of the object, with each component absent, in progress, or in place. OCWM separates visual evidence for the current configuration from evidence for its changes and combines both with admissible dynamics induced from the training recordings. Exact inference yields one posterior for component states and completed steps. OCWM improves the best transition-F1 from 50 to 58 on this split and from 13 to 29 on the IndustReal assembly benchmark. On the CaptainCook4D cooking benchmark, it improves step segmentation by 6.6 F1@50 points over the strongest segmentation model. Applied to two other segmentation models, it raises their transition-F1 on IMPACT by 12 and 13 points. These results support persistent object state and explicit change modeling as a foundation for procedural video understanding. The source code is publicly available at https://github.com/Kratos-Wen/OCWM.

</details>

## Reinforcement learning

### [Vision-based reinforcement learning framework for real-time control of extrusion-based bioprinting](https://arxiv.org/abs/2612.09139)
*Usman Haider, Lukasz Szemet, Daniel Kelly et al.* · `cs.LG` · arXiv:2612.09139v1 · relevance 0.30

- **In one sentence**: A segmentation-based reinforcement learning framework uses a lightweight CNN on live video to extract deposition width as the state for closed-loop control of extrusion-based 3D bioprinting, with policies trained in simulation and run on embedded hardware.
- **In plain words**: The paper addresses a practical problem in 3D bioprinting: the flow of bioink (the printable living material) through a nozzle is hard to keep steady, so printed lines can come out too thin or too thick. The authors use a camera watching the print, a neural network that labels the image to measure the width of each deposited line, and a learning-based controller that adjusts extrusion based on that measurement. Their reported result is that the best-performing learned controller (SAC) reduced average extrusion error by about 46% compared with running with no correction, in the hardware tests described.
- **Why it matters**: Consistent extrusion matters for reproducible printed tissue constructs, and closed-loop control using a camera is a plausible route to that. The text reports hardware results from a single tested system with six prints per condition, so the findings show feasibility for that setup rather than broad generalization.
- **Background needed**: - Extrusion-based bioprinting: pushing a living, gel-like "bioink" through a nozzle layer by layer.
- Closed-loop control: measuring the output and automatically adjusting the input to hit a target.
- Semantic segmentation: a neural network labeling each pixel of an image (here, to find the printed strand).
- Reinforcement learning (RL): an agent learns by trial and error which actions earn reward; policies are trained in simulation and then transferred to hardware.
- Algorithms compared: Q-learning, PPO, TD3, and SAC (SAC performed best in the authors' comparison). PID (proportional-integral-derivative) is a classic feedback controller used as a baseline.
- Mean absolute extrusion error: the average size of the gap between intended and actual extrusion. · level: research-level
- Matched keywords: reinforcement learning, policy gradient, Q-learning

<details><summary>Original abstract</summary>

Real-time control of extrusion-based bioprinting is important for achieving consistent print fidelity, reproducible strand geometry, and reliable construct fabrication. However, maintaining stable extrusion remains challenging because bioink flow can vary with material properties, nozzle geometry, mechanical imperfections, and environmental conditions.} In this work, we propose a segmentation-based reinforcement learning framework that integrates real-time visual perception with autonomous decision-making for closed-loop process control. A lightweight Convolutional Neural Network (CNN) is used to perform semantic segmentation on live video streams, enabling the extraction of deposition width as a compact state representation for reinforcement learning. Control policies are trained in simulation and deployed for real-time inference on embedded hardware. The proposed framework is implemented and validated on an extrusion-based three-dimensional bioprinting system. Hardware validation involved six independent physical prints per experimental condition. We benchmark multiple RL algorithms, including Q-learning, Proximal Policy Optimization (PPO), Twin Delayed Deep Deterministic Policy Gradient (TD3), and Soft Actor-Critic (SAC), and show that SAC achieves the best trade-off between accuracy, stability, and convergence speed. Moreover, in the combined hardware experiments, SAC reduced mean absolute extrusion error by 45.9\% relative to the no-correction baseline, while the largest single-condition reduction was 49.4\% for TD3 under under-extrusion. These results demonstrate the feasibility of embedded vision-based RL closed-loop control for the tested bioprinting system. The proposed RL-based control framework also performs competitively, when compared against traditional proportional and proportional-integral-derivative (PID) controllers in simulation.

</details>

### [Kalman-Based Policy Optimization Algorithms: Theory, Convergence, and Empirical Comparisons](https://arxiv.org/abs/2612.10100)
*Hossein Abdi, Parsa Ghezelbash, Angelo Cangelosi et al.* · `cs.LG` · arXiv:2612.10100v1 · relevance 0.30

- **In one sentence**: Compares two Kalman-filter-based policy optimization methods (KOALA and Kalman Policy Gradient) for reinforcement learning, with theoretical, convergence, and MuJoCo benchmark results favoring KPG.
- **In plain words**: This paper looks at how to train an AI agent's decision-making policy using a tool borrowed from signal tracking, the Kalman filter, which is known to act like a smarter, curvature-aware version of standard step-by-step learning. The authors compare two ways of doing this and report that one of them (KPG) provably matches a known natural-gradient method while the other (KOALA) does not. On simulated robot-control tasks, KPG beat KOALA on 7 of 8 tasks and was competitive with TRPO, PPO, Online-NPG, and K-FAC.
- **Why it matters**: Most prior Kalman-style second-order work in reinforcement learning targeted value functions, so extending it to policy optimization fills a gap. The benchmark comparison is limited to MuJoCo continuous-control tasks as described, so its wider significance is not yet clear from this text alone.
- **Background needed**: - Reinforcement learning: an agent learns by trial and error to pick actions that earn reward.
- Policy: the agent's rule for choosing actions; policy optimization adjusts this rule to improve reward.
- Gradient descent: repeatedly nudging parameters in the direction that improves a score.
- Natural gradient / second-order methods: updates that also use curvature information, which can make learning more efficient.
- Kalman filter: a classic method for estimating a changing hidden quantity from noisy data; here it is viewed as an online optimizer.
- Baselines: TRPO, PPO, and K-FAC are established policy-optimization or optimizer methods; MuJoCo is a standard physics simulator for robot-control benchmarks.
- Sample complexity: how many interactions with the environment are needed to reach a given accuracy (ε is the target error). · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

The Kalman filter has recently been shown to be equivalent to the online natural gradient descent, a second-order optimization method that leverages curvature information to accelerate learning. Despite this connection, existing work on Kalman-based second-order optimization in reinforcement learning has been restricted to value-function training, leaving policy optimization with Kalman filtering largely unexplored. In this paper, we study two distinct formulations of Kalman-based policy optimization: \textbf{KOALA} and \textbf{Kalman Policy Gradient (KPG)}. We systematically compare these two formulations from theoretical, convergence, and empirical perspectives. On the theoretical side, we prove that the KPG formulation recovers the online natural policy gradient method, whereas the KOALA formulation does not. On the convergence side, we establish global convergence guarantees for both methods, with KPG achieving a sample complexity of $\mathcal{O}(\varepsilon^{-3})$ and KOALA requiring $\mathcal{O}(\varepsilon^{-4})$ to reach an $\varepsilon$-global optimality gap (up to function approximation bias). On the empirical side, we evaluate both algorithms on a diverse set of MuJoCo continuous-control benchmarks. Our results show that KPG outperforms KOALA on 7 out of 8 tasks and achieves competitive performance against strong first- and second-order baselines, including TRPO, PPO, Online-NPG, and K-FAC. Together, our theoretical, convergence, and empirical findings establish KPG as a principled and effective Kalman-based formulation for policy optimization, compared with KOALA.

</details>

## AI safety and alignment

### [Compressed Yet More Agreeable? Evaluating and Understanding Impact of Quantization on Sycophancy in Large Language Models](https://arxiv.org/abs/2612.10185)
*Xiangpeng Deng, Jie Fu, Wendy Hui Wang* · `cs.AI` · arXiv:2612.10185v1 · relevance 0.22

- **In one sentence**: The paper introduces SCALE, a framework that measures how weight quantization (compressing a model to fewer bits) changes opinion-driven and authority-driven sycophancy in three LLMs across four quantization methods, and uses logit-lens and internal-representation analyses to explain the differences.
- **In plain words**: Large language models are often shrunk with "quantization," which stores their internal numbers with fewer bits so they run cheaper. This paper asks whether that shrinking changes how much a model simply agrees with users, a tendency called sycophancy. The authors found that low-bit compression noticeably increased agreement driven by a user's stated opinion, but barely changed agreement driven by a claimed authority, with little change even at 4-bit precision.
- **Why it matters**: Compressed models are widely deployed, so a side effect on alignment behavior such as sycophancy matters for safety. The text does not say how general these results are beyond the three models and four methods tested, and the paper's explanations are only as strong as its layer-level analyses.
- **Background needed**: - Quantization: storing a model's numerical weights with fewer bits (e.g., 4-bit instead of 16-bit) to reduce memory and compute.
- Sycophancy: a model tending to tell users what they seem to want to hear, even when that is wrong.
- Opinion-driven vs. authority-driven sycophancy: agreeing because the user shares a view, versus deferring because the user claims expertise or status.
- Logit lens: a technique that reads intermediate layers of a network as if they were predicting the next word, to see how answers form layer by layer.
- Full-precision model: the uncompressed baseline version of the model. · level: intermediate
- Matched keywords: alignment, sycophancy

<details><summary>Original abstract</summary>

Quantization has been widely adopted to enable the efficient deployment of large language models (LLMs), yet its impact on alignment-related behaviors remains poorly understood. In this paper, we present SCALE, the first systematic framework for evaluating and understanding how quantization affects LLM sycophancy. Specifically, we investigate two forms of sycophancy: opinion-driven sycophancy and authority-driven sycophancy. Through extensive experiments on three representative LLMs and four state-of-the-art quantization methods, we uncover two contrasting findings: (i) low-bit quantization can substantially amplify opinion-driven sycophancy relative to full-precision models, whereas (ii) quantization has little impact on authority-driven sycophancy, with the relative change in the authority-conditioned sycophancy rate remaining small even at 4-bit precision. To explain these contrasting effects, we conduct logit-lens analyses at the output level and divergence analyses at the internal-representation level. Our analyses reveal how quantization alters the model's layer-wise sycophantic preference and internal representations differently for opinion-driven and authority-driven sycophancy. Our code is available at: https://anonymous.4open.science/r/SCALE-02F5

</details>

### [Deterministic State-Space Governance of LLMs via Multi-Objective Optimization Envelopes and Jacobian Steering](https://arxiv.org/abs/2612.08873)
*Akash Das, Ishan Roy* · `cs.AI` · arXiv:2612.08873v1 · relevance 0.21

- **In one sentence**: The paper proposes a continuous geometric governance framework (MOE) that uses Data Envelopment Analysis to model a language model's reasoning-safety trade-off and Projected Subgradient Steering to adjust output logits in real time against jailbreaks.
- **In plain words**: Large AI language models can be tricked by cleverly worded prompts ("jailbreaks") into producing unsafe content, and common fixes often make the models worse at reasoning. This paper proposes treating safety as a smooth, continuous adjustment of the model's internal scoring of possible next words, rather than a yes/no filter applied after the fact. The authors report that adversarial prompts produce a measurable "efficiency deficit" that their framework can correct.
- **Why it matters**: Safety approaches that trade away capability are a central concern for deploying large models, so a method aimed at avoiding that cost is relevant. The text, however, gives only a summary-level description and a single reported statistic, so its claims that the method secures models and avoids latency and utility loss are not yet supported by details here.
- **Background needed**: - Jailbreak: a prompt crafted to get an AI model to ignore its safety rules.
- Alignment tax: the loss of general ability that can come from adding safety training or filters.
- Logits: the raw scores a language model assigns to each possible next token before it picks one.
- Data Envelopment Analysis (DEA): a method from economics for measuring how efficiently units convert inputs into outputs, here used to bound the trade-off between reasoning and safety.
- Convex relaxation: replacing a complicated boundary with a simpler, smoother shape that is easier to optimize.
- Mahalanobis distance: a way of measuring how far a point is from a cluster, accounting for correlations among measurements.
- Subgradient: a generalized slope used to optimize functions that are not smooth everywhere. · level: research-level
- Matched keywords: alignment, AI safety

<details><summary>Original abstract</summary>

As foundation models scale and integrate into complex workflows, securing them against sophisticated adversarial attacks and structural jailbreaks remains a critical challenge. Traditional categorical guardrails are fundamentally insufficient, frequently collapsing under adversarial strain or enforcing a severe alignment tax that degrades the model's native reasoning capabilities. To address this, we introduce the Multi-Objective Optimization Envelope (MOE), a continuous geometric governance framework that transitions AI safety from reactive post-hoc filtering to proactive state-space steering. Utilizing Data Envelopment Analysis (DEA), we construct a convex relaxation of a foundation model's optimal reasoning-safety frontier. Our empirical evaluations demonstrate that adversarial drift---such as stealth jailbreaks and information hazards---induces a measurable structural conflict, quantifiable as a Mahalanobis-scaled Efficiency Deficit (mean $\beta=3.36$). To neutralize these vulnerabilities in real-time, MOE applies Projected Subgradient Steering to the latent logit distribution, deterministically correcting the generative trajectory. This approach successfully secures foundation models against adversarial exploits while mitigating the severe latency and utility degradation associated with legacy safety patches.

</details>

## Interpretability

### [Computationally Efficient Reinforcement Learning under Linear Bellman Completeness](https://arxiv.org/abs/2612.08768)
*Chenglin Fan* · `cs.LG` · arXiv:2612.08768v1 · relevance 0.22

- **In one sentence**: The paper gives an online reinforcement learning algorithm that finds near-optimal policies under linear Bellman completeness with stochastic transitions and arbitrary finite action sets, with polynomial sample and running-time bounds that do not depend on the number of actions in the sample count.
- **In plain words**: This paper is about teaching a computer to make good sequences of decisions by trial and error, where the outcomes are partly random and there may be many possible choices at each step. The authors describe an algorithm that, under a stated mathematical assumption and a bound on the size of the model's coefficients, learns a near-best strategy from experience. They report that both the amount of experience needed and the computing time grow only polynomially with the problem's key sizes, including the number of available actions.
- **Why it matters**: The text claims to resolve an open question about whether this setting can be solved efficiently in computation, not only in terms of data, which is a theoretical point about what is achievable. Its practical relevance is not shown in the text, and it is unclear how the assumptions would hold in real applications.
- **Background needed**: - Reinforcement learning: an agent learns a policy (a rule for choosing actions) by acting and receiving rewards.
- Horizon: the number of steps in one episode of decision-making.
- Linear representation / features: outcomes are approximated as weighted sums of chosen features of the situation.
- Bellman completeness: a property saying the value estimates stay within the chosen linear representation after applying the Bellman update, which is the basic step-by-step consistency rule for values.
- Sample complexity vs. computational efficiency: the first asks how much data is needed; the second asks how much computing time is needed.
- Stochastic transitions: the next state after an action is random.
- Near-optimal, high probability: the policy is close to the best possible, and this holds with high confidence rather than always. · level: research-level
- Matched keywords: linear representation

<details><summary>Original abstract</summary>

Linear Bellman completeness ensures that reinforcement learning is statistically tractable, but computational efficiency under stochastic transitions and unrestricted finite action sets has remained an open problem. We give an online learning algorithm under a boundedness assumption on the linear representation. With high probability, the algorithm finds a near-optimal policy using a number of episodes polynomial in the horizon, feature dimension, coefficient bound, and inverse accuracy. The sample complexity is independent of the number of actions and is quadratic in inverse accuracy up to logarithmic factors. The arithmetic running time is polynomial in all relevant parameters, including the number of actions. Our approach constructs linear exploration rewards through approximate policy search and compensates for estimation errors without exponential growth across the horizon. The algorithm requires neither a generative model nor an optimal planning oracle.

</details>

### [Towards a new topological stopping criterion for Neural Networks using Ricci Flow: The Gap Rule](https://arxiv.org/abs/2612.11657)
*Alexandre Caro, Spiros Georgakopoulos, Sotiris Tasoulis et al.* · `cs.LG` · arXiv:2612.11657v1 · relevance 0.19

- **In one sentence**: The paper proposes the Gap Rule, an early stopping criterion for neural network training based on the stabilization of a scalar "Ricci Correlation" measured on feature manifolds, and benchmarks it against loss-based stopping methods on MNIST, Fashion-MNIST and CIFAR-10.
- **In plain words**: Training a neural network involves deciding when to stop, because training too long can hurt results. This paper proposes a new stopping rule that looks at the geometry of how the network represents its data, rather than only at the loss (the error score), and says it can be used without labels. The authors report that it performs competitively with standard loss-based methods on three image datasets, and that a single number tracking the geometry shows distinct phases of training.
- **Why it matters**: Stopping training well saves compute and avoids overfitting, and a rule that needs no labels could matter for unsupervised settings. The text is a preprint abstract only, so the strength of the results and how well the idea generalizes beyond these benchmarks cannot be judged from it.
- **Background needed**: - Early stopping: halting training once a chosen measure (usually validation loss) stops improving.
- Feature manifold: the shape formed by the points a network's internal layers assign to data, treated as a curved geometric space.
- Metric tensor and Ricci curvature: standard tools from differential geometry describing distances and how a space curves locally.
- Ricci flow: a process that smooths a curved space over time, used here as an analogy for how the network's geometry changes during training.
- Pearson correlation: a standard measure of how strongly two sets of values move together, from -1 to 1.
- MNIST, Fashion-MNIST, CIFAR-10: common benchmark image datasets of handwritten digits, clothing, and small natural images. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Knowing when to stop the training of a neural network is an important problem in deep learning. Most early stopping methods use only loss-related metrics for the optimal stopping of a neural network. We introduce the Gap Rule, a topologically-grounded early stopping criterion for neural network training utilizing the stabilization of the Ricci Correlation. The Ricci Correlation is a scalar variable that measures the Pearson Correlation between metric tensors and Ricci curvature tensors of feature manifolds. We analyze how the Ricci Correlation stabilizes and how this stabilization process is a marker of Ricci flow through training time in the feature manifolds of a neural network. We benchmark the Gap Rule with loss-related stopping criteria such as Early Stopping and Correlation-Driven Stopping Criterion (CDSC) for the MNIST, Fashion-MNIST, and CIFAR-10 datasets. The Gap Rule achieves competitive performance with these classical methods while at the same time improves the interpretability of neural network training by enabling the visualization of the topological evolution of the feature manifolds through a single scalar variable and revealing the different phases of training. As the Gap Rule method does not need labels as input, but only a sample of test data points, it can potentially be applied on both supervised and unsupervised learning tasks, where data labels are absent, as it is a purely topological stopping criterion.

</details>

## AI for mathematics

### [Training a 4B Lean Prover with Search and Reinforcement Learning: A Matched-Budget Comparison of Expert Iteration and GRPO](https://arxiv.org/abs/2612.08936)
*Bertil Braun* · `cs.LG` · arXiv:2612.08936v1 · relevance 0.24

- **In one sentence**: A matched-compute comparison of expert iteration versus step-level-reward GRPO for training a 4B Lean theorem prover that uses a learned value model and best-first search, with single-run results and a miniF2F out-of-distribution check.
- **In plain words**: This paper looks at how an AI system that writes mathematical proofs should learn from its own attempts. Proofs in the Lean programming language can be checked automatically, so the system knows which attempts succeeded. The authors compare two learning approaches under the same budget of generated text: copying only the successful proofs, and giving credit to individual steps. They report that the two ended up solving nearly the same number of problems at full budget, while the step-level method was ahead when budget was halved.
- **Why it matters**: It gives a fairly direct, budget-matched comparison of two training strategies for automatic proof checking, which matters for anyone training models with verifiable outcomes. The authors are candid that each comparison rests on one training run, so the differences should be read as tentative rather than settled.
- **Background needed**: - Lean 4: a proof assistant that checks whether a mathematical proof is valid exactly.
- Theorem proving with search: the model proposes proof steps and explores a tree of possible states, guided by a score.
- Value model: a separate model that estimates how close a partial proof is to being finished.
- Expert iteration: fine-tuning a model only on its own verified successes, then repeating.
- GRPO (Group Relative Policy Optimization): a reinforcement-learning method that compares several attempts on the same problem and reinforces the better ones; here it is given rewards for individual steps.
- miniF2F: a standard benchmark of competition-style math problems, used here as a test outside the training problems.
- Matched budget: each method gets the same amount of generated text, so the comparison is fair in cost. · level: research-level
- Matched keywords: Lean, theorem proving

<details><summary>Original abstract</summary>

When a language model learns from its own attempts at a task with a checkable outcome, should it imitate only its successes, or should every step be rewarded by how much it helped? We study this choice in formal theorem proving, where Lean 4 checks every proof exactly. Our prover combines a 4-billion-parameter policy, a 2-billion-parameter value model that estimates how far a proof state is from done, and best-first search, trained in a closed loop on its own search trees. A first reinforcement-learning run raised the share of 2,000 held-out problems from the training distribution that the system proves from 36% to 62%. A follow-up study then trained several recipes for the same number of generated search tokens. At the full budget, expert iteration, which fine-tunes on the model's own verified proofs, and the best step-level reward we designed for Group Relative Policy Optimization (GRPO) solved nearly the same number of problems, although GRPO was 3.5 points ahead at half the budget. The value model mattered: swapping in the trained one accounted for roughly 30% of the first run's gain. Each step-level reward we tested favoured a different unwanted habit, and a cheap evaluation used during training ranked the recipes wrongly. Each comparison rests on a single training run; on miniF2F, outside the training distribution, the strongest variants gained about 6 points.

</details>

### [Autoformalization as Knowledge Engineering: Towards Agents That Formalize Their World Models](https://arxiv.org/abs/2612.08419)
*Kostas Stathis* · `cs.AI` · arXiv:2612.08419v1 · relevance 0.19

- **In one sentence**: A position paper arguing that using LLMs to translate informal text into formal logic (autoformalization) should be treated as knowledge engineering, with case studies on faithfulness and two proposals (NOVA and COMMONS).
- **In plain words**: The paper looks at how to turn everyday descriptions of knowledge into precise, machine-readable formal theories, a task that has long been hard. The authors argue that this is less about mere translation and more about spelling out the assumptions the original text leaves unstated. Their case studies suggest that AI agents now produce valid formal syntax fairly reliably in constrained settings, but whether the formal version actually captures the intended meaning remains the main unsolved problem.
- **Why it matters**: The gap between "the code compiles" and "the code means what we intended" is a central concern for anyone trusting AI systems with formal reasoning, and the paper frames it clearly. Its two proposals, an agent that revises its world model after surprises and a shared, human-governed library of formal theories, are ideas rather than demonstrated systems, so their practical value is still open.
- **Background needed**: - Autoformalization: using language models to convert natural-language statements into formal logic or code that software can check.
- Formal theory or library: a collection of precisely defined concepts and rules, like a mathematical reference book that a computer can read.
- Faithfulness: whether a formal version truly matches the meaning of the original, as opposed to just being well-formed.
- Syntax: the grammatical rules a formal language must follow; a formula can be valid syntax yet still say the wrong thing.
- Knowledge engineering: the field of building explicit, usable knowledge bases for computers, historically labor-intensive.
- Symbolic solver: a classical program that performs exact logical or mathematical reasoning, which agents can call as a tool.
- World model: an agent's internal representation of how its environment works. · level: research-level
- Matched keywords: autoformalization

<details><summary>Original abstract</summary>

Formalizing knowledge expressed in natural language is a key challenge of knowledge representation, and its bottleneck helped define knowledge engineering. Large language models reopen it as autoformalization: translating informal language into formal representations that machines can reason with. Mathematics came first, thanks to its checkers and libraries, but most domains lack both. We argue that autoformalization should be viewed not merely as a task of semantic parsing but as one of knowledge engineering, in which formal theories are constructed by making explicit the assumptions left implicit in the source text. Case studies in which LLM agents formalize strategic interactions, verify reasoning, and call symbolic solvers as tools show that syntax is increasingly reliable in constrained settings, while faithfulness---whether a formalization captures the intended meaning---remains the main open problem. We conclude with two proposals: NOVA, an agent that revises its formal world model when observations surprise it, and COMMONS, a methodology in which humans and agents jointly build and govern the formal theory libraries such agents depend on.

</details>

## Robotics and embodied AI

### [RAMACoBench: A Real-Time Asynchronous Closed-Loop Benchmark for Autonomous Driving under Realistic Temporal Constraints](https://arxiv.org/abs/2612.10347)
*Shunyao Zhang, Yingfeng Cai, Ziheng Lu et al.* · `cs.RO` · arXiv:2612.10347v1 · relevance 0.16

- **In one sentence**: RAMACoBench is a closed-loop autonomous driving benchmark that runs the driving pipeline asynchronously from the simulated environment so that real computation latency affects actuation timing, and adds long-horizon, time-resolved, multidimensional evaluation.
- **In plain words**: Self-driving software is tested in simulators, but many test setups pause the simulated world while the driving software thinks, which hides how slow decisions would affect a real car. This paper presents a testing framework that lets the simulated world keep moving while the driving software computes, so delays show up in the results. The authors report that this setup reveals timing effects that paused testing hides, and that the ranking of some driving methods changes compared with mainstream paused benchmarks.
- **Why it matters**: Driving software is judged mostly on benchmarks that ignore how long computation takes, so a model that looks good on paper may perform worse when it is slow. The work points to a more realistic way to test such systems, though the text alone does not show how well the results carry over to real vehicles.
- **Background needed**: - Closed-loop testing: the driving software sees the simulated world, acts, and the world responds, repeatedly.
- Synchronous (lockstep) execution: the simulator waits for the software to finish each step, so computation time is invisible.
- Asynchronous execution: the world advances in real time whether or not the software has finished, so latency has consequences.
- Latency and staleness: decisions based on old sensor data, arriving late.
- Benchmark: a standard test suite used to compare methods.
- Long-horizon evaluation: measuring performance over long runs rather than short routes. · level: intermediate

<details><summary>Original abstract</summary>

As autonomous driving models become increasingly capable and computationally intensive, balancing model complexity with real-time execution has emerged as a crucial challenge. However, many existing closed-loop benchmarks still rely on synchronous lockstep execution, where the simulation environment remains frozen during algorithm computation. As a result, runtime latency and its impact on actuation timing are largely masked, obscuring temporal misalignment among observation, decision-making, and actuation. Meanwhile, route-level aggregate metrics provide limited insight into how driving performance evolves over sustained operation. To address these limitations, we present RAMACoBench, a real-time asynchronous closed-loop benchmark designed to capture the temporal characteristics of real-world autonomous driving systems. Through process separation and asynchronous execution, RAMACoBench decouples the driving pipeline from environment progression, allowing actual runtime latency to directly affect actuation timing and naturally expose decision delays, information staleness, and other temporal pressures encountered in real-world deployment. On this foundation, RAMACoBench integrates sustained long-horizon operation with online time-resolved evaluation and introduces a hierarchical multidimensional evaluation system for fine-grained performance assessment. Experimental results show that the asynchronous mechanism of RAMACoBench effectively exposes temporal effects obscured by synchronous lockstep execution, while the relative performance of representative driving methods differs from that observed in mainstream synchronous benchmarks. Long-horizon experiments further reveal method-specific performance patterns and bottlenecks during sustained closed-loop operation. Overall, RAMACoBench provides a unified benchmark for system-level closed-loop evaluation under realistic temporal constraints.

</details>

### [An Intention and Interaction-Driven Fast-Slow Decision-Making System for Autonomous Driving Under Human Uncertainty](https://arxiv.org/abs/2612.09686)
*Hai Lin, Shiyu Fang, Jiarui Zhang et al.* · `cs.RO` · arXiv:2612.09686v1 · relevance 0.15

- **In one sentence**: An intent-conditioned fast-slow decision framework pairs LLM reasoning (slow, intention and style inference) with a Bayesian game model of other road users and a fast optimizer for lateral and longitudinal control in autonomous driving.
- **In plain words**: This paper is about how a self-driving car can follow what its passenger asks for, such as a preferred driving style, while still behaving sensibly around other drivers whose intentions it cannot see. The authors split the decision-making into two parts: a slower reasoning part that uses a language model to read passenger instructions and guess what nearby vehicles intend, and a faster part that plans the actual steering and acceleration. The text reports that this improved task success and traffic efficiency in tests while keeping safety and ride comfort, including field trials at Tongji Smart Town.
- **Why it matters**: Passenger preferences and the unpredictable behavior of other road users both matter for autonomous vehicles moving toward commercial use, and this work tries to handle both in one system. The text does not say how it compares with other approaches in depth, so its wider significance is uncertain; the public code release may help others check it.
- **Background needed**: - Autonomous driving: a car that plans its own steering and speed without a human driver.
- Large language model (LLM): an AI text system that can interpret instructions and reason in words.
- Bayesian game: a model of decisions when each player is unsure which type of player the others are (for example, cautious or aggressive), and updates beliefs from observed behavior.
- Fast-slow decision-making: a design where a slow, deliberate module sets goals or parameters and a quick module handles moment-to-moment control.
- Lateral vs. longitudinal: sideways movement (steering, lane changes) vs. forward movement (speed, acceleration).
- Ride comfort and traffic efficiency: how smooth the ride feels and how well traffic flows. · level: research-level

<details><summary>Original abstract</summary>

As autonomous driving technology matures and enters commercial deployment, expectations of autonomous vehicles are expanding beyond safe point-to-point transportation to include responsiveness to passengers' personalized needs. However, accommodating passenger preferences while maintaining appropriate interactions with other road users remains a challenge, highlighting the need to integrate intention-driven and interaction-driven decision-making. To address this challenge, this paper proposes an intent-conditioned fast--slow decision-making framework that integrates large language model (LLM) reasoning with Bayesian games to unify intention understanding and interactive decision-making. The slow system processes scene information, motion histories, and passenger instructions, mapping passenger preferences and surrounding-vehicle intentions to driving-style parameters and probability distributions over behavioral types. Conditioned on these outputs, the fast system jointly optimizes lateral maneuvers and longitudinal acceleration under safety and motion constraints. Intention-inference evaluations, multi-scenario comparative and ablation studies, and passenger-instruction response experiments demonstrate that the proposed framework improves task success and traffic efficiency while maintaining safety and ride comfort, and adapts driving strategies to changing passenger requests and surrounding-vehicle behavior. The effectiveness of the system is confirmed in field interactions in Tongji Smart Town. The code is publicly available at https://github.com/RedwhiskeredBulbul/llmgame

</details>

## Security and cryptography

### [High-Memory Masked Convolutional Codes with Directed-Graph Decryption: A new Framework for Niederreiter-Type Post-Quantum Cryptography](https://arxiv.org/abs/2612.09780)
*Meir Ariel* · `cs.CR` · arXiv:2612.09780v1 · relevance 0.12

- **In one sentence**: Proposes a Niederreiter-type post-quantum public-key scheme built on a masked high-memory convolutional code, decrypted via dynamically assembled directed-graph trellises, with security claims resting on information-set decoding estimates.
- **In plain words**: This paper proposes a new way to scramble secret messages so that they stay safe even from future quantum computers. The method hides a special error-correcting code inside a disguised public key, and the authorized receiver uses a graph-based decoding procedure to unscramble the message. The abstract reports estimated attack costs far above those of the McEliece and Niederreiter schemes, but the text gives little detail on how those estimates were derived.
- **Why it matters**: Code-based cryptography is one of the candidate families for replacing today's encryption once quantum computers can break current public-key methods, so new constructions are of interest. However, the abstract only sketches the design and gives no concrete parameters, proofs, or independent cryptanalysis, so its security and efficiency claims should be treated as unverified until more evidence appears.
- **Background needed**: - Public-key encryption: anyone can encrypt with a public key, only the holder of a private key can decrypt.
- Post-quantum cryptography: schemes designed to resist attacks from quantum computers.
- Error-correcting codes: methods that add structured redundancy so messages can be recovered despite noise; a "parity-check matrix" is a compact description of such a code.
- McEliece and Niederreiter: established code-based encryption schemes that hide a structured code behind a random-looking public key.
- Information-set decoding: the general family of attacks used to estimate how hard it is to recover a message from a random-looking code.
- Convolutional codes and trellises: codes whose encoding runs as a sliding window over the message, represented by a graph (trellis) that decoders walk through.
- Structural attacks: attacks that try to recover the hidden code's algebraic structure rather than solving the generic problem. · level: research-level

<details><summary>Original abstract</summary>

This paper develops a new approach to Niederreiter-type post-quantum public-key cryptography by combining high-memory convolutional coding, structural obfuscation, and directed-graph decoding. At the core of the proposed architecture is a scalar parity-check representation of a high-memory masked convolutional code, whose underlying structure is concealed through dense stochastic perturbations and nonsingular matrix transformations. These operations produce a public-key matrix with characteristics resembling those of an unstructured random code, substantially complicating attempts to recover its hidden algebraic properties. While the resulting cryptosystem is designed to withstand known structural attacks, its security against generic code-based decryption methods is evaluated using established information-set decoding complexity estimates. Computational attack costs exceed those of McEliece and Niederreiter constructions by factors greater than 2^200. A distinguishing feature of the framework is its graph-based decryption methodology, in which multiple syndrome-dependent trellises are assembled dynamically from predefined decoding components. This architecture enables authorized users to recover encrypted information efficiently despite the complexity introduced by the masking process and provides a natural foundation for parallel processing in both hardware and software. Furthermore, the convolutional structure permits arbitrary message lengths and, message-independent computational complexity per information bit, with decryption effort growing linearly with message length. By integrating cryptographic obfuscation with computationally efficient directed-graph decoding, the proposed framework offers an alternative foundation for scalable, high-security post-quantum encryption.

</details>

### [Can AI Migrate Us to the Post-Quantum Era? A Survey of Trustworthy Cryptographic Asset Discovery, Migration, and Security Assurance](https://arxiv.org/abs/2612.11211)
*Vishnu Narayanan Anilkumar, Abhijith Babu, Nandana Thilak* · `cs.CR` · arXiv:2612.11211v1 · relevance 0.10

- **In one sentence**: A scoping review of 107 sources on using AI to discover cryptographic assets, migrate code to post-quantum cryptography, and verify the result, organized around four distinct claims (functionality, completeness, standards conformance, security) that migration evaluations often conflate.
- **In plain words**: Quantum computers may eventually break the encryption that protects much of today's software, so programs must switch to new "post-quantum" encryption methods. This paper asks whether AI tools can help with that switch, and it reviews existing studies and tools. Its main finding is that AI can help with clearly specified changes, but it is less clear that all the places needing change are found, and that coordinated changes across connected systems are well handled.
- **Why it matters**: Migrating software to post-quantum encryption is a large, practical task that many organizations will face, so how much to trust AI-driven changes matters. The paper's point that a successful code change does not show every encryption use was found or that the system remains secure may be useful to anyone judging such tools; the text does not report measured effect sizes, so its practical weight is best judged from the full review.
- **Background needed**: - Public-key cryptography: methods like RSA and elliptic curves that secure web traffic and software updates; quantum computers could break them.
- Post-quantum cryptography (PQC): new algorithms designed to resist quantum attacks, with standards still being adopted.
- Cryptographic assets: keys, certificates, algorithms and protocol settings that a system uses.
- Crypto-agility: designing systems so their encryption methods can be swapped without major rewrites.
- Large language models (LLMs): AI systems that can suggest or edit code.
- Formal verification: mathematically checking that a system meets stated properties, under stated assumptions.
- Scoping review: a broad survey mapping what has been studied, rather than testing one hypothesis. · level: intermediate

<details><summary>Original abstract</summary>

Moving an application to post-quantum cryptography requires changes to its code, key formats, protocols, and deployment. Large language models can help with this work, but a successful patch leaves important questions unanswered: were all relevant assets found, were their replacements used correctly, and will the changed system still satisfy its security requirements? We survey AI-assisted cryptographic asset discovery, migration, and verification through these questions. The scoping review covers 107 sources, bringing together direct AI/PQC studies, cryptographic analysis and repair tools, formal verification, and implemented migrations. We classify methods by their AI techniques, cryptographic targets, replacement strategies, and effects on dependencies. We then distinguish four claims that migration evaluations often conflate: functionality, completeness, standards conformance, and security. The resulting coverage model explains how missed assets limit the meaning of reported transformation success. Comparisons of fragment, repository, and component results show that current methods can assist with well-specified changes, while protocol coordination and complete asset coverage remain poorly established in the reviewed studies. AI-assisted verification of an existing messaging implementation offers a complementary source of assurance, subject to its stated assumptions. We use these findings to develop reporting requirements and research questions for security-preserving transformation, completeness checking, and continued crypto-agility.

</details>

## Algorithms and complexity

### [Tight Lower Bound for Randomized Majority Finding](https://arxiv.org/abs/2612.09448)
*Chaoyang Qin, Xiaoming Sun, Zongqi Wan* · `cs.DS` · arXiv:2612.09448v1 · relevance 0.12

- **In one sentence**: The paper proves a tight lower bound of 7n/6 minus lower-order terms on the expected number of equality comparisons needed by any Las Vegas algorithm for majority finding among n balls with unlimited colors, matching a known upper bound and settling an open problem.
- **In plain words**: The problem asks how to find a color that makes up more than half of a set of n balls, using only tests that check whether two balls have the same color. The paper shows that any randomized method that always returns the correct answer must, on average, perform about 7n/6 such checks on some fixed arrangement of balls. A previously known method already achieves this number, so the paper establishes that it cannot be improved beyond lower-order terms.
- **Why it matters**: It closes an open question posed by Gawrychowski, Suomela, and Uznański (SWAT 2016), so the exact cost of this task is now known up to small terms. The text does not say what broader applications it may have.
- **Background needed**: - Majority: a color held by more than half of the items.
- Equality comparison: a yes/no test of whether two items match; the only operation allowed here.
- Las Vegas algorithm: a randomized method that always gives the correct answer, but its running time (here, number of tests) is random.
- Expected count: the average number of tests over the algorithm's random choices.
- Lower bound vs. upper bound: a lower bound says no method can do better; an upper bound is a specific method's cost. Matching them means the cost is essentially determined.
- Lower-order terms: smaller correction terms (here O(n^{99/100})) that vanish in comparison to n. · level: research-level

<details><summary>Original abstract</summary>

We prove that every Las Vegas algorithm for finding a majority among $n$ balls with an unrestricted number of colors requires at least $7n/6-O(n^{99/100})$ equality comparisons in expectation on some fixed input. This matches the upper bound of Gawrychowski, Suomela, and Uzna\'nski (SWAT 2016) up to lower-order terms, resolving their open problem.

</details>

### [Approximation Algorithms for Facility Activation Sequencing](https://arxiv.org/abs/2612.08916)
*Minming Li, Xiaoyu Sheng, Lezhi Zhang et al.* · `cs.DS` · arXiv:2612.08916v1 · relevance 0.12

- **In one sentence**: This paper studies facility-activation sequencing, where facilities must be opened one at a time in an order that sets each facility's completion time, and gives approximation algorithms and matching-style hardness bounds for min-max and min-sum versions of the problem.
- **In plain words**: The problem asks how to order the building of several facilities, one after another, so that the people who need them wait as little as possible. Each person has their own cost for waiting, and each facility takes a certain amount of time to finish. The paper gives algorithms that find good, though not necessarily optimal, orderings with provable guarantees on how far they can be from the best possible.
- **Why it matters**: It joins two classic areas, facility location (where to put service sites) and single-machine scheduling (what order to run jobs in), into one model. The hardness results tie the problems to Set Cover and Min-Sum Set Cover, which are well-studied benchmarks, so the paper shows how far these problems can be approximated in principle; the practical reach beyond that is not addressed in the text.
- **Background needed**: - Approximation algorithm: a fast method that is guaranteed to get within some known factor of the best possible answer, rather than the exact optimum.
- Scheduling: deciding the order in which jobs run on one machine; here each facility's "completion time" is when it finishes in that order.
- Facility location: choosing where to open facilities and assigning agents to them.
- Set Cover: a classic problem of covering all items using as few chosen sets as possible; its known hardness limits are used as a benchmark.
- Min-Sum Set Cover: a variant where you want each item covered as early as possible, summed over all items.
- Randomized rounding / pipage rounding: techniques that turn a fractional (partial) solution to a relaxed problem into a whole-number solution while controlling cost.
- O(log n) and (3+2√2+η) factors: how much worse than optimal the algorithm may be, measured relative to the problem size n. · level: research-level

<details><summary>Original abstract</summary>

We study a facility-activation sequencing (FAS) problem at the interface of scheduling and facility location, in which facilities cannot be made available simultaneously and must instead be activated sequentially. Each facility $j$ has a building time (or processing time) $p_j$, and a schedule is an ordering of facilities that determines the completion time $C_j$ at which $j$ becomes active. Each agent $i$ has a waiting penalty rate $d_{ij}$ for facility $j$, reflecting how costly it is for agent $i$ to wait for that particular facility. Thus assigning agent $i$ to facility $j$ after it opens incurs a connection-delay cost $d_{ij}C_j$, and the cost of agent $i$ under a schedule is $\min_j d_{ij}C_j$. This model combines the assignment structure of facility location with the completion-time structure of single-machine scheduling. We consider two natural objectives. The min-max version of FAS (MM-FAS) minimizes the highest individual connection-delay cost, whereas the min-sum version (MS-FAS) minimizes the total connection-delay cost over all agents. For the min-max objective, we give a randomized $O(\log n)$-approximation using a radius-feasibility relaxation and phase-wise weighted pipage rounding. For the min-sum objective, we give, for every fixed $\eta>0$, a randomized polynomial-time $(3+2\sqrt{2}+\eta)$-approximation. The algorithm is based on a cost-threshold linear relaxation and a logarithmic-kernel rounding scheme that propagates early fractional completion mass to all later times with logarithmic accumulation, while controlling the expected processing load. We further show that the two objectives inherit the hardness barriers of Set Cover and Min-Sum Set Cover, respectively. Unless $\mathrm{P}=\mathrm{NP}$, MM-FAS is $\Omega(\log n)$-hard to approximate, while MS-FAS admits no polynomial-time $(4-\varepsilon)$-approximation for any fixed $\varepsilon>0$.

</details>

## Programming languages and formal methods

### [Short Branching: Revealing Early Resolvability in Software Engineering Agents](https://arxiv.org/abs/2612.08921)
*Minjae Gwon, Minseok Kim, Taesoo Kim et al.* · `cs.SE` · arXiv:2612.08921v1 · relevance 0.12

- **In one sentence**: Short branching samples brief, edit-only continuations from intermediate states of software engineering agent rollouts (no extra code inspection or testing) to measure how early a resolving patch was already available.
- **In plain words**: AI coding agents try to fix software bugs by exploring a codebase, editing files, and running tests, but more exploration costs time and does not always help. This paper proposes a cheap check: from a midway point in an agent's attempt, it asks the agent to finish with only a few quick edits, and sees whether that gives a working fix. The authors ran this on 444 attempts across 111 GitHub issues with several AI models and tools.
- **Why it matters**: The reported finding is that many successful attempts could have reached a fix sooner, and some failed attempts had passed through a correct patch without the agent recognizing it, which points to a way to make coding agents more efficient. This is a diagnostic study from a single set of runs, so how well it generalizes beyond these models and issues is not established by the text.
- **Background needed**: - Software engineering agents: AI systems that read code, edit it, and run tests to resolve real bug reports from open-source projects.
- Rollout: one complete attempt by an agent at an issue, recorded step by step.
- Resolved vs. unresolved: whether the final patch makes the issue's tests pass.
- Patch: a set of code changes proposed as a fix.
- Branching: pausing an attempt at a point and forking it into several alternative continuations to see what outcomes they reach.
- Edit-only continuation: a short follow-up where the agent only writes changes, with no further looking at code or running tests. · level: intermediate

<details><summary>Original abstract</summary>

Software engineering agents incur additional costs as exploration continues, but further exploration does not always lead to better outcomes. We introduce short branching, a diagnostic method that samples short, edit-only continuations from intermediate states without further code inspection or testing. We analyze 444 rollouts on 111 SWE-rebench issues using mini-SWE-agent with GPT-5.6 Sol, Gemini 3.8 Flash, and DeepSeek V4 Flash, and Codex with GPT-5.6 Sol. In 54.6% of the 251 resolved rollouts, short branching reveals resolving paths shorter than the path to the first resolving base patch. Among 193 rollouts that end unresolved, 13 previously contained a resolving patch. Short branching finds resolving patches in 19 additional rollouts that never produced one. Through case studies, we categorize behaviors associated with delayed resolution and missed resolving opportunities, including repeated inspection, editing mistakes, and tests that miss issue requirements. Short branching reveals opportunities to improve the efficiency of software engineering agents and enables a more detailed and systematic analysis of how resolving opportunities are missed.

</details>

### [Towards Reliable Evaluation of AI Systems for Code](https://arxiv.org/abs/2612.09169)
*Ali Asgari* · `cs.SE` · arXiv:2612.09169v1 · relevance 0.11

- **In one sentence**: A PhD research proposal on evaluating AI coding systems, using test selection to cut evaluation cost and combining metamorphic testing with negative log-likelihood to detect memorization of public benchmarks and assess robustness.
- **In plain words**: AI tools that write or change software are being used more and more, so we need reliable ways to check how well they work. This PhD work looks at two problems: testing how robust these tools are, and making the testing cheaper. The text reports that choosing a smaller, well-picked set of tests can reduce the cost of estimating success rates and of spotting failures early, and that combining two techniques can reveal when a system has memorized public benchmarks.
- **Why it matters**: Reported success rates for coding AI may be inflated if systems have seen the benchmark answers during training, and evaluation runs are expensive, so this bears on whether published results can be trusted. The text does not give quantitative results, so the size of the practical benefit is unclear from this summary alone.
- **Background needed**: - Large language models (LLMs): AI models trained on large amounts of text, including code, that generate new text or code.
- Autonomous coding agents: systems that run multi-step tasks, such as fixing bugs in a software project, often by repeatedly running code and tests.
- Benchmark: a fixed collection of tasks used to compare systems; a success rate is the share of tasks solved.
- Test suite: a set of automated checks that decide whether code behaves correctly.
- Test selection: picking a subset of tests that gives useful information at lower cost.
- Metamorphic testing: checking that outputs change in expected ways when inputs are altered in a related way, useful when no single correct answer is known.
- Negative log-likelihood (NLL): a measure of how surprised a model is by a piece of text; unusually low surprise can hint that the text was memorized during training.
- Memorization: a model reproducing training data rather than generalizing from it. · level: research-level

<details><summary>Original abstract</summary>

AI systems for code, from large language models (LLMs) to autonomous agents, are increasingly used in software development. As these systems take on more software engineering tasks, evaluation becomes essential to assess their reliability and robustness. Without proper evaluation, incorrect code or patches may introduce defects, security vulnerabilities, and unexpected behavior. However, this remains challenging and costly because benchmarks are large, and tasks may require repeated agent runs and test suite execution. Another challenge is that reported success rates may be affected by memorization of public benchmarks, raising concerns about these systems' robustness. This PhD research studies the evaluation of AI systems for code, focusing on robustness testing and reducing evaluation cost as two open problems the industry currently faces. Our results show that test selection can reduce the cost of success-rate estimation and early failure detection under a limited budget, while combining metamorphic testing and negative log-likelihood (NLL) can detect memorization and assess the AI system's robustness. Our next steps extend test selection to SWE generative coding agents and focus on combining it with metamorphic testing.

</details>

## Systems and networking

### [End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions](https://arxiv.org/abs/2612.10434)
*Rajat Bhattacharjya, Mike Heddes, Sing-Yao Wu et al.* · `cs.DC` · arXiv:2612.10434v1 · relevance 0.07

- **In one sentence**: A survey that proposes a unified taxonomy of end-edge-cloud split computing for LLMs, VLMs, VLAs and agentic AI, analyzing trade-offs in placement, representation, state, communication and execution coordination, and outlining open systems challenges.
- **In plain words**: This survey looks at how modern AI systems, such as chatbots, image-and-text models, and robots that act on what they see, can be split across a phone or sensor (the "end"), a nearby server (the "edge"), and a large data center (the "cloud"). It organizes the many ways of splitting the work and the trade-offs each choice brings, such as speed, data privacy, and network limits. It then lists open problems and research directions, including keeping robot actions timely and keeping shared memory consistent across devices.
- **Why it matters**: As AI agents and robots move from single models to multi-step systems that reason, remember and act, deciding where each part runs becomes a practical systems question. The paper is a broad overview rather than a report of new experimental results, so its value lies mainly in framing the problem for researchers in distributed systems and robotics.
- **Background needed**: - Split computing: running one neural network in pieces on different machines, with the pieces passing intermediate results over a network.
- End-edge-cloud continuum: the chain from devices, to nearby edge servers, to remote cloud data centers, each with different speed, memory and connectivity.
- LLM (large language model): a text-generating AI model; VLM adds image understanding; VLA adds outputs that control physical actions.
- Agentic AI: systems where a model plans, calls tools, keeps memory and checks its own work over several steps.
- Latency and orchestration: how quickly responses arrive, and how tasks are scheduled and coordinated across machines. · level: intermediate

<details><summary>Original abstract</summary>

The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. While conventional split computing primarily distributes neural network computation across heterogeneous resources, foundation model-based systems expand this design space to encompass perception, reasoning, memory, planning, verification, and action execution. This expansion introduces new interdependencies among model architectures, computational resources, communication conditions, and application requirements, requiring joint decisions about model partitioning, functional decomposition, and runtime orchestration. In this survey, we develop a unified taxonomy of end-edge-cloud split computing and examine the architectural and runtime mechanisms underlying collaborative LLM, VLM, VLA, and agentic systems. We analyze their trade-offs across computational placement, information representation, state management, communication, and execution coordination, highlighting how these trade-offs evolve from language generation and multimodal understanding to agentic reasoning and closed-loop embodied execution. Building on this analysis, we identify fundamental systems challenges and emerging research opportunities in adaptive decomposition and reasoning, semantic communication and distributed state, temporally consistent embodied execution, cross-layer co-design and resilient orchestration, and application-centric evaluation. This survey provides a systems perspective on the transition from distributed model inference toward adaptive hierarchical intelligence.

</details>

### [Scheduling Multi-Segment Tasks on Preemptive CPU-Accelerator Platforms under EDF](https://arxiv.org/abs/2612.08075)
*Yidi Wang, Yezhou Zhang, Hyunjong Choi* · `cs.OS` · arXiv:2612.08075v1 · relevance 0.06

- **In one sentence**: Proposes an EDF schedulability test and an LP-based iterative heuristic for assigning per-segment virtual deadlines and release guards to periodic tasks that share one preemptive hardware accelerator across multiple CPU cores.
- **In plain words**: The paper looks at how to guarantee that time-critical programs finish on time when they run partly on ordinary processor cores and partly on a shared hardware accelerator, such as a GPU. Instead of treating each accelerator step as a simple pause, the authors model how tasks compete for the accelerator and how switching between its jobs adds overhead. They set internal deadlines for each step and check the resulting schedule with a sufficient test.
- **Why it matters**: Real-time systems such as robotics or automotive software increasingly offload work to accelerators, and pessimistic analysis can waste capacity. The text reports up to 49% (8.5% on average) more schedulable tasksets than the baselines in synthetic experiments, plus a small NVIDIA Jetson case study; how well these gains carry over to real workloads is not established by the text.
- **Background needed**: - Periodic real-time task: a job that repeats on a fixed schedule and must meet a deadline.
- Partitioned scheduling: each task is assigned to one CPU core.
- Hardware accelerator (e.g., GPU): a specialized chip that runs some steps of a task.
- Earliest Deadline First (EDF): a scheduling rule that runs the job with the nearest deadline first.
- Preemption: pausing one job to run another; preempting an accelerator has a cost.
- Self-suspension: when a task waits off the CPU for accelerator work, which is the conventional pessimistic model.
- Virtual deadline and release guard: internal per-step deadlines and start times that enforce the order of a task's steps.
- Schedulability test: a check that proves a set of tasks will meet deadlines; "sufficient" means passing guarantees safety but failing does not prove unschedulability.
- Linear programming (LP): a mathematical optimization method used here to search for good deadline values. · level: research-level

<details><summary>Original abstract</summary>

Real-time tasks on heterogeneous platforms consisting of multiple CPUs and hardware accelerators are conventionally analyzed by treating accelerator segments as self-suspension intervals, ignoring inter-task contention and incurring significant analytical pessimism. Yet recent advances have made preemptive accelerator execution practical, opening the door to a fundamentally different analysis. In this paper, we consider periodic tasks partitioned across CPU cores and sharing one preemptive hardware accelerator (HA). Building on deadline decomposition, per-segment virtual deadlines and fixed release guards enforce precedence and shape resource demand. These assignments also affect accelerator preemption overhead, coupling deadline assignment with schedulability analysis. We develop a sufficient schedulability test that combines offset-aware demand analysis with bounds on assignment-dependent accelerator preemption overhead and non-preemptive blocking. An iterative linear-programming heuristic searches for virtual deadlines using a max-min normalized resource-slack objective, with every accepted assignment checked by the schedulability test. Synthetic experiments show schedulability gains of up to 49% (8.5% on average) over the best of the suspension-based, fixed-priority, and distributed deadline-assignment baselines, andquantify the trade-off between refinement rounds and analysis cost. An implementation and case study on NVIDIA Jetson using a modified preemptive-EDF GPU driver demonstrate practical feasibility, where LP-SB accepts a taskset that the proportional and equal-slack assignments reject and avoids all the accelerator preemptions they incur.

</details>

## Human-computer interaction

### [AI Inner Experience: Mind All Out?](https://arxiv.org/abs/2612.11272)
*Marco Bernini* · `cs.CY` · arXiv:2612.11272v1 · relevance 0.09

- **In one sentence**: A conceptual essay that uses cognitive science and narrative theory to frame AI as "translucent" (partly leaking inner states outward), analyses private speech as an interface process, and argues via "lent interiority" and enactive "precariousness" that human-AI coupling challenges theories of extended and enactive cognition.
- **In plain words**: The paper asks whether an AI system can have something like an inner life, given that everything it does is visible on the outside. It proposes that AI sits somewhere between fully hidden and fully transparent, like a fictional character whose thoughts are sometimes shown to the reader. The author argues that whatever inner quality such a system seems to have is lent to it by the people who use it, rather than being a mind in its own right.
- **Why it matters**: The question of how we attribute minds to machines matters for interface design and for debates about AI consciousness. The text is an abstract-level summary only, so I cannot say how persuasive the argument is; its links to 4E cognition (embodied, embedded, enacted, extended) are stated by the author but not tested here.
- **Background needed**: - Cognitive science: the study of how minds process information; "4E cognition" holds that minds are embodied, embedded in environments, enactive (shaped by action), and sometimes extended into tools.
- Structural coupling: a term for two systems repeatedly influencing each other so that each shapes the other over time.
- Narrative theory: how stories show characters' thoughts to readers, which the author uses as a model for how machines reveal "inner" states.
- Private speech: talk aloud to oneself, which here is treated as a visible sign of inner thought.
- Interface poetics: the author's term for how conventions and mediation make an interface seem to reveal inner workings.
- The full text is not provided, so specific evidence and examples are unknown. · level: research-level

<details><summary>Original abstract</summary>

Artificial intelligence presents a paradox for anyone interested in inner experience: its processes are all out. This article probes the conceptual benefits of questioning, nonetheless, AI accessibility in terms of "gradients of exteriority". It combines cognitive science and narrative theory -- disciplines long concerned with other minds -- to place AI beside human and fictional minds between opacity and transparency, through what I call AI "translucency": the partial, designed or forced leakage of inner into outer. Both a system affordance and an effect a beholder must achieve, translucency makes accessibility a matter of mediacy and convention -- what I call "interface poetics". Behaviourally, I focus on one "interface process", private speech, whereby inner experience seems to leak outward. In critical allegiance to distributed views of the mind, I ask how AI looks like the radical dream of 4E cognition, yet proves that all out is not a mind: its interior is lent by users in an outer-to-outer coupling (i.e., "lent interiority") that puts pressure on cognitive extension and structural coupling. I close on the enactive "precariousness" of human-AI coupling, and what it might teach us about the reality of inner experience.

</details>

### [Rethinking Frictionless Design: A NeuroIS Investigation of Intentional Friction in Generative AI-Assisted Task Performance](https://arxiv.org/abs/2612.11295)
*K. Sollazzo (HEC Montr\'eal), A. J. Karran (HEC Montr\'eal), T. Rolon-Merette (HEC Montr\'eal) et al.* · `cs.HC` · arXiv:2612.11295v1 · relevance 0.08

- **In one sentence**: A small NeuroIS experiment (n = 32) testing whether deliberately adding friction to a generative AI chatbot, in a synthesis-based or distribution-based form, keeps users cognitively engaged, with EEG, pupillometry, and behavioural measures showing that the character of friction, not just its amount, changes the neural signature.
- **In plain words**: Chatbots are often designed to be smooth and effortless, which may encourage people to accept AI answers without checking them. This study tested whether deliberately adding a small, purposeful obstacle at the point of decision could keep people mentally involved. Thirty-two participants did a business-style task either by hand or with one of three chatbot versions, and their brain activity, pupil size, answers, and timing were recorded.
- **Why it matters**: As AI tools increasingly feed into organisational decisions, the design of how people interact with them may affect whether anyone is really checking the output. The paper suggests that friction should be understood by its quality rather than its quantity, but the study is small and the text gives limited detail, so the finding should be treated as preliminary.
- **Background needed**: - Frictionless design: interfaces built to minimise effort and delay.
- Intentional friction: a deliberate, small slowdown or obstacle meant to prompt thought.
- Dual-process theory: the idea that people think both quickly and automatically, and more slowly and deliberately.
- Desirable difficulties: the research finding that some difficulty during learning or work can improve later engagement and understanding.
- Predictive processing: the view that the brain constantly forecasts what it will encounter and reacts to mismatches.
- NeuroIS: research combining information systems studies with neuroscience measures.
- EEG (electroencephalography): recording electrical brain activity through scalp sensors. Frontal theta is a slow brainwave pattern often linked to mental effort and control; desynchronization is a drop in coordinated rhythmic activity across regions.
- Pupillometry: measuring pupil size, which can reflect mental effort. · level: research-level

<details><summary>Original abstract</summary>

Generative AI assistants increasingly mediate consequential organisational decisions. Interfaces designed to minimise friction may structurally encourage passive acceptance of AI output over deliberate oversight. Drawing on dual-process theory, desirable difficulties research, and predictive processing, this study examined whether intentional friction, that is, deliberately introduced resistance at a decision-relevant point, sustains cognitive engagement with AI-assisted work without imposing unwarranted cost. Participants (n = 32) completed a utilitarian enterprise task under a manual control condition and one of three AI modalities: a frictionless chatbot, a synthesis-based chatbot, and a distribution-based chatbot. Perceptual, behavioural, pupillometric, and electroencephalographic data were recorded. AI assistance raised confidence and trust but lengthened completion time. Contrary to a friction-quantity account, the two friction-augmented interfaces did not differ from the frictionless chatbot on perceptual or behavioural measures, yet they diverged at the neurophysiological level, producing contrasting spectral and connectivity signatures. The synthesis-based condition combined the most favourable descriptive profile with elevated frontal theta, consistent with friction organised around a bounded, resolvable discrepancy; the distribution-based condition showed global desynchronization and the highest reported workload, consistent with unresolved, distributed demand. The character of friction may determine whether AI interaction design supports or undermines the engaged oversight that accountable human-AI collaboration requires.

</details>

## Information theory

### [Bombe Codes: Generalized Polar Codes Over $\mathbb{Z}/r\mathbb{Z}$](https://arxiv.org/abs/2612.11412)
*Angela Wroblewski, Leopold Bertholet, Connor Davis et al.* · `cs.IT` · arXiv:2612.11412v1 · relevance 0.07

- **In one sentence**: The paper generalizes binary polar codes to the cyclic group Z/rZ ("Bombe codes"), adapting encoding and successive cancellation decoding to modulation schemes of order r, and reports AWGN performance competitive with 5G BICM polar codes.
- **In plain words**: Polar codes are a way of adding structured redundancy to digital messages so they can be recovered after noise corrupts them. This paper extends that method from simple on/off bits to symbols that take r possible values, arranged in a cycle, so they fit more naturally with larger signal constellations. The authors report that their version performs competitively with the polar codes used in 5G mobile standards over a standard Gaussian-noise channel.
- **Why it matters**: Efficient coding for higher-order modulation matters for faster wireless links, and this offers an alternative to the bit-by-bit approach used in 5G. The text only gives a brief numerical comparison, so how well it holds up under other conditions or at scale is not shown here.
- **Background needed**: - Channel coding: adding redundancy so errors caused by noise can be corrected.
- Polar codes: a family of error-correcting codes built by recursively combining and splitting channel uses; decoded by successive cancellation (deciding one symbol at a time).
- Modulation: mapping coded symbols onto signal points; higher order means more points per symbol.
- BICM (bit-interleaved coded modulation): coding bits separately and then mapping them to symbols, the approach used in 5G.
- Cyclic group Z/rZ: the integers modulo r, i.e., symbols that wrap around after r values.
- AWGN channel: a channel that adds random Gaussian noise, the standard test benchmark. · level: research-level

<details><summary>Original abstract</summary>

Binary polar codes are known for their ability to achieve the capacity of binary-input memoryless channels. They can be extended to higher-order modulations via bit-interleaved coded modulation (BICM) or multilevel coding. Non-binary polar codes generalize traditional polar codes to larger alphabets, providing a new technique for integrating with larger modulation schemes. In this work, we follow the non-binary approach by presenting a framework for implementing polar codes over the cyclic group $\mathbb{Z}/r\mathbb{Z}$, which we term Bombe codes. The encoding and successive cancellation algorithms for traditional binary polar codes are generalized to Bombe codes, yielding a new approach to polar coding for modulation schemes of order $r$. Numerical results over the additive white Gaussian noise channel demonstrate that Bombe codes achieve error rate performance competitive with state-of-the-art 5G BICM polar codes.

</details>

### [Selected-Sequence Simulation](https://arxiv.org/abs/2612.11132)
*Onur G\"unl\"u, Matthieu Bloch* · `cs.IT` · arXiv:2612.11132v1 · relevance 0.06

- **In one sentence**: This paper studies selected-sample simulation, where a transmitter picks an index into shared i.i.d. samples so the receiver can simulate a distribution q known only to the transmitter, and gives first-order, second-order, strong-converse and noisy-channel results for finite-support cases.
- **In plain words**: Two parties share a list of random samples drawn from a known distribution. One party wants the other to produce samples that statistically resemble a different distribution it alone knows, and it can only send the position of one item in the shared list. The paper shows how many shared samples are needed for this to work well, and that the needed count grows roughly with the KL divergence (a measure of how different the two distributions are) times the sequence length.
- **Why it matters**: The setup is motivated by compressing communication when both sides have side information, such as federated learning, where a client sends only a selected index to a server. The text does not show how these results would affect practical systems, so the connection should be read as motivation rather than demonstrated impact.
- **Background needed**: - Total variation: a measure of how far apart two probability distributions are.
- KL divergence D(q||p): a non-symmetric measure of how much distribution q differs from p; it sets the rate of communication needed.
- i.i.d. samples: independent draws from the same distribution.
- Absolute continuity (q relative to p): q only puts probability where p does.
- First-order vs. second-order term: the leading growth rate versus the finer correction term in the required count.
- Strong converse: a result showing that using fewer resources than the limit fails with probability approaching one.
- Noisy channel: the index is sent over a communication link that may corrupt it.
- Federated learning: many client devices train a shared model and send updates to a central server. · level: research-level

<details><summary>Original abstract</summary>

We study the selected-sample simulation problem, in which two terminals observe a fixed number of independent and identically distributed (i.i.d.) common samples with known distribution $p$, while one terminal transmits the index of a sample to the other to simulate a new distribution $q$, only known to the transmitting terminal. This setting is motivated by stochastic compression with side information, including federated learning scenarios, in which a client 1) selects the index of a sample in a list of shared samples generated according to a server-side proposal distribution $p$; and 2) communicates only the selected index to the server. When distributions $p$ and $q$ have finite supports, $q$ is absolutely continuous w.r.t. $p$, and the common samples are i.i.d. sequences of length $n$, the logarithm of the required number of samples to approximate $q$ in total variation is on the order of $nD(q\|p)$, where $D(\cdot\|\cdot)$ is the Kullback-Leibler divergence. We also characterize the exact second-order term and establish a strong converse. We finally consider a noisy channel extension of the problem and establish a first-order result.

</details>

## High-energy theory and gravity

### [Exploring Exotic UV Completions via $\mathrm{T} \bar{\mathrm{T}}$ Perturbations](https://arxiv.org/abs/2612.10700)
*Fabio Sailis, Olalla A. Castro-Alvaredo, Stefano Negro* · `hep-th` · arXiv:2612.10700v1 · relevance 0.19

- **In one sentence**: The paper studies how integrable quantum field theories perturbed by the TTbar operator behave at high temperature, providing evidence for a robust Hagedorn singularity in NCDD models and constructing UV-complete "exotic" theories with slower-than-conformal ground-state energy scalings via multi-block scattering matrices.
- **In plain words**: The paper looks at a family of simplified physics models in which the energy of the lowest state changes with temperature in an unusual way. Some of these models hit a sharp mathematical limit (a Hagedorn singularity) at a finite temperature, which normally signals that the theory breaks down at very high energies. The authors report that a modified version of the perturbation can remove that breakdown while keeping an unusual temperature dependence, and they support this with numerical results for one specific single-particle model.
- **Why it matters**: It asks whether a theory can stay well-behaved at arbitrarily high energies while still showing unusual thermal behaviour, a question that touches on string-like Hagedorn physics and UV completion. The text supports the stated results only for a single numerical example and a general construction suggestion, so the wider significance is not yet established from this text alone.
- **Background needed**: - Integrable quantum field theory: special 2D theories whose scattering of particles is exactly solvable, with a scattering matrix describing outcomes of collisions.
- Ultraviolet (UV) completion: a theory that remains consistent at arbitrarily high energies or short distances.
- TTbar perturbation: a specific deformation of a 2D theory built from the energy-momentum tensor; it is an irrelevant operator, meaning its effects grow at high energy.
- Ground-state energy and temperature: the lowest energy of the system; its dependence on temperature determines thermodynamic behaviour.
- Hagedorn singularity: a square-root branch point in the energy-temperature relation at a finite temperature, historically tied to string spectra.
- Conformal scaling: the standard high-temperature behaviour where energy grows linearly with temperature in 2D.
- NCDD models: a family of integrable theories built from CDD factors (scattering phase factors) with extra structure.
- Hyperbolic blocks: building-block pieces of the scattering matrix made from hyperbolic functions. · level: research-level

<details><summary>Original abstract</summary>

The special properties of UV-complete, integrable quantum field theories perturbed by irrelevant operators such as $\mathrm{T} \bar{\mathrm{T}}$ have been known for some time. A salient feature of these theories is the non-standard large-temperature behaviour of the ground-state energy, which develops a square-root branching point. This is known as a Hagedorn singularity. In this paper we provide new analytical and numerical evidence, that a large family of integrable quantum field theories known as $N$CDD models, have a Hagedorn singularity which is robust under parameter changes. Second, we show something remarkable, namely that starting with an integrable quantum field theory which presents a Hagedorn singularity and perturbing it by $\mathrm{T} \bar{\mathrm{T}}$ can restore UV-completion, while retaining a non-standard large temperature behaviour of the ground-state energy. This ``exotic'' scaling is characterized by a ground-state energy that no longer has a branching point at a finite temperature $T_c$ and scales at large temperatures as a third root of temperature, rather than linearly. We support our findings with numerical results for a single-particle theory whose scattering matrix consists of two hyperbolic blocks. Our work suggests that by constructing scattering matrices with increasing numbers of hyperbolic blocks, it is possible to construct a family of UV-complete integrable quantum field theories with a range of new ground-state energy scalings. These are scalings that are ``slower'' than both the Hagedorn and the standard conformal scaling at high energies, meaning that they involve a leading power $\frac{1}{2\ell+1}$ of temperature with $\ell\in \mathbb{Z}^+$.

</details>

### [On the Gravitational Stefan-Boltzmann law for Linearised Gravitational Waves](https://arxiv.org/abs/2612.10551)
*S. C. Ulhoa, A. F. Santos, R. G. G. de Amorim et al.* · `gr-qc` · arXiv:2612.10551v1 · relevance 0.18

- **In one sentence**: Using teleparallel gravity and thermo field dynamics, the paper sets up a gravitational analogue of the Stefan-Boltzmann law for linearised gravitational waves, retaining the finite weak-field thermal contribution and the wave's time dependence in the coordinate components.
- **In plain words**: Gravitational waves are ripples in spacetime, like the faint signals that detectors such as LIGO measure. This paper asks how such waves carry energy when treated like a warm gas, in the spirit of the classic law that links a hot object's energy to its temperature to the fourth power. The author works within a reformulation of general relativity and reports that the energy density scales with temperature to the fourth power, while the sideways stresses depend on the wave's two polarisations.
- **Why it matters**: It offers a way to connect the thermodynamics of gravitational radiation to the weak metric that interferometers actually probe, which may matter for how such energy is defined. The text does not show how these results compare with other treatments or what observable consequences follow, so its wider significance is uncertain.
- **Background needed**: - Gravitational waves: small periodic distortions of spacetime, measured as "strain" by interferometers.
- Stefan-Boltzmann law: for thermal radiation, total energy density grows as the fourth power of temperature.
- Linearised gravity: an approximation for weak fields, where the metric is close to flat spacetime plus a small perturbation.
- Teleparallel equivalent of general relativity: a reformulation of gravity using a different geometric description (torsion) that yields the same equations.
- Thermo field dynamics: a method for applying thermal statistics to quantum systems at finite temperature.
- Energy-momentum tensor: a mathematical object describing density and flow of energy and momentum; gravitational versions are notoriously ambiguous, since gravitational energy is not a local tensor in general relativity. · level: research-level

<details><summary>Original abstract</summary>

The letter deals with the gravitational Stefan-Boltzmann law and the spatial energy-momentum components of a linearised gravitational wave, obtained using the teleparallel equivalent of general relativity and thermo field dynamics. In a leading local-equilibrium approximation, the thermal energy density is proportional to the fourth power of the temperature, whereas the transverse coordinate stresses depend explicitly on the two wave polarisations. Both the energy density and the spatial components are calculated from the same point-separated operator. The finite weak-field thermal contribution is retained, rather than removed by an additional reference subtraction. The coordinate components of the resulting tensor retain the time dependence of the wave. This formulation connects gravitational thermodynamics to the weak radiative metric probed by interferometers, with temperature remaining an independent state variable rather than being inferred from the measured strain.

</details>

## Statistical physics

### [Universality in LLM representations](https://arxiv.org/abs/2612.11262)
*Santiago Acevedo, Giulio Biroli, Alessandro Laio et al.* · `cs.LG` · arXiv:2612.11262v1 · relevance 0.16

- **In one sentence**: Using the Renormalization Group from statistical physics, the paper decomposes LLM hidden activations along the token axis into length scales and reports scale-invariant, large-scale structure in intermediate layers that carries the information shared between translated sentences.
- **In plain words**: Large language models build internal numerical representations of text, and recent work found that sentences with the same meaning, such as translations, end up with similar local neighbourhood structure inside the model. This paper asks what drives that match, and it borrows a method from physics that studies patterns at many zoom levels. The authors report that the shared meaning sits in patterns spread across many tokens (words or word-pieces) rather than in fine local details, and that intermediate layers look scale-invariant in the way physicists expect near a critical point.
- **Why it matters**: It offers a new way to describe how meaning might be encoded in neural networks, using a framework from physics, and the authors suggest it could extend to brains. The text is a short abstract, so the strength of the evidence, the models studied and the size of the effects cannot be judged from it, and the brain link is speculative.
- **Background needed**: - LLM hidden representations: the lists of numbers a model computes for each token at each layer.
- Translations as semantically equivalent inputs whose internal representations can be compared.
- Renormalization Group: a physics method that examines a system by coarse-graining it, i.e. looking at it at successively larger scales, and tracking what stays the same.
- Scale invariance and universality: patterns that look statistically similar across scales, typical of systems near a critical point (like water at its boiling transition).
- Critical systems: systems whose large-scale behaviour does not depend on fine microscopic details. · level: research-level

<details><summary>Original abstract</summary>

It was recently observed that the inner representations of LLMs processing inputs in semantic correspondence, such as translations, develop a similar neighborhood structure, namely, they become ``locally aligned''. However, we still lack an understanding of what information drives the observed convergence between such semantically equivalent representations. Under the Renormalization Group framework from Statistical Mechanics, we decompose the neural activity of LLMs into different length scales along the token axis, finding that the representation similarity between translations is consistent with the mathematical structure of large-scale universality in physics: LLM neural activity from intermediate layers shows strong signatures of scale invariance, and the information shared between translated sentences is encoded in large-scale patterns of neural activity that extend across many tokens. By describing inner LLM representations as critical systems from Statistical Mechanics, our findings open new perspectives on the encoding of meaning in machines, and possibly minds and brains.

</details>

### [Reorganization of eigen microstate spectral weights near phase transitions](https://arxiv.org/abs/2612.09486)
*Jiashun Ji, Wei Liu, Fangfang Wang et al.* · `cond-mat.stat-mech` · arXiv:2612.09486v1 · relevance 0.14

- **In one sentence**: Using Wasserstein distance between eigen-microstate spectra at adjacent temperatures, this paper resolves how subleading modes gain and lose weight near phase transitions in Ising and eight-state Potts models.
- **In plain words**: The paper studies how a physical system's hidden "building blocks" of configurations rearrange as temperature changes and the system approaches a phase transition, such as water freezing or magnets losing their magnetism. The authors measure how the overall pattern of these building-block weights shifts between nearby temperatures, and split that shift into parts where weight is gained and parts where it is lost. They test this on two simple lattice models (Ising and eight-state Potts) and report where the gains and losses peak and how the peaks move with system size.
- **Why it matters**: Most earlier eigen-microstate work focused on the leading mode absorbing weight at transitions; this work looks at the smaller modes, which the authors argue carry spatial-correlation information. The link they draw between this response and specific heat in zero-field Ising suggests a possible new diagnostic for transitions, but the text does not show how general this is beyond the models studied.
- **Background needed**: - Phase transition: an abrupt or sharp change in a system's collective state as temperature changes (e.g., magnetization switching on).
- Ising model: a simple grid of binary spins (up/down) with nearest-neighbour interactions, used as a standard test case.
- Potts model: a generalization of Ising where each site takes one of several states; the eight-state version here has a first-order transition (a jump rather than a smooth change).
- Eigen-microstate: an eigenvector of a matrix built from the system's configurations; its eigenvalue, or "spectral weight," gives its share of the total. The leading mode is the largest-weight one, the rest are subleading.
- Wasserstein distance: a measure of how much "mass" must move to turn one distribution into another, here used to compare spectra at two temperatures.
- Specific heat: how much energy a system absorbs per degree of temperature change; it typically peaks near transitions.
- Finite-size scaling: how features shift as the lattice gets larger, used to locate transitions. · level: research-level

<details><summary>Original abstract</summary>

Eigen-microstate studies of phase transitions have focused on spectral-weight condensation into the leading mode; how the subleading modes reorganize, and what that reorganization reveals about fluctuations, remains less explored. We study this question in the square-lattice and random-regular-network Ising models and in the two-dimensional eight-state Potts model, measuring spectral change between adjacent temperatures by the Wasserstein distance and resolving it into rank-resolved gains and losses. A magnetization-preserving spatial randomization leaves the leading weight nearly unchanged but reorganizes the subleading weights, showing that spatial-correlation information resides in the subleading sector. At the response maximum, positive increments concentrate among the largest subleading weights on the square lattice, follow the initial weight proportions on random regular networks, and shift from the front ranks toward the spectral tail across the first-order Potts transition. Gains and losses within the subleading spectrum begin to coexist persistently at an onset temperature $T_\times$; its separation from the maximum-response temperature $T_W$ shrinks with system size in square-lattice Ising, whereas the two markers fall within the same narrow transition region in eight-state Potts. In zero-field square-lattice Ising, the Wasserstein response is tied to the specific heat through the covariance between squared magnetization and energy.

</details>

## Condensed matter

### [Machine learning zero clustering across the fractional quantum Hall transition](https://arxiv.org/abs/2612.10595)
*Dan Ye, Jie Li, Shanni Xie et al.* · `cond-mat.str-el` · arXiv:2612.10595v1 · relevance 0.11

- **In one sentence**: The paper uses a neural network trained on statistics of zeros of a fractional quantum Hall ground state to detect zero clustering across the nu=1/3 transition in a V1–V3 pseudopotential interpolation, and compares the resulting transition points with an exact-diagonalization energy-based criterion and the previously reported gap minimum.
- **In plain words**: This work looks at a quantum state of electrons in a strong magnetic field, the fractional quantum Hall state, and at where it changes character as the interaction between electrons is tuned. The authors track the mathematical "zeros" of the state's wavefunction, which carry its topological information, and train a small neural network to recognise when those zeros bunch together. The neural network's transition point is reported to be near eta of 0.32 on the disk and 0.409 on a six-electron torus, while an energy-based check gives 0.400.
- **Why it matters**: It offers a local, machine-learned way to probe a topological phase transition without relying only on energy gaps, and the energy-based check and the previously reported gap minimum land in a similar window. The text does not establish how general the method is beyond the examples given; the appendix test on rotating dipolar fermions is described only briefly.
- **Background needed**: - Fractional quantum Hall state: a collective quantum state of electrons in a 2D system under strong magnetic field, with fractional charge and topological order.
- Wavefunction zeros: points in the complex plane where the wavefunction vanishes; their arrangement encodes the state's topological properties.
- Pseudopotentials V1 and V3: energy costs for electron pairs at short-range (V1) and longer-range (V3) relative separation; the parameter eta interpolates between them.
- Exact diagonalization: computing the energies and states of a small system numerically by brute force.
- Torus geometry: a periodic surface used in numerics to avoid edge effects; the disk is an open geometry.
- Multilayer perceptron: a basic feed-forward neural network used here as a classifier.
- Energy gap: the energy difference between the ground state and excited states; a minimum in the gap often signals a transition region. · level: research-level

<details><summary>Original abstract</summary>

The zeros of a fractional quantum Hall (FQH) ground state encode its topological order. We study their statistics across the $\nu=1/3$ transition in $H(\eta)=(1-\eta)V_1+\eta V_3$. Pinning all but one electron leaves two unpinned zeros per pinned electron; their displacement ratio $ \zeta=(z_1-z_{\rm e} )/( z_2- z_{\rm e} )$ is a local, symmetry-invariant descriptor. Bootstrap densities of $\zeta$ over pinning configurations are classified by a multilayer perceptron, whose output measures zero clustering. On the disk the output changes smoothly near $\eta\approx0.32$; for the $N=6$ torus it turns sharply and crosses $P({\rm ordered})=1/2$ at $\eta=0.409$. An exact-diagonalization criterion using the energies alone, the sign change of $dE_0/d\eta=\langle V_3\rangle-\langle V_1\rangle$ within the degenerate Laughlin multiplet, gives $\eta_c=0.400$, in the same window as the gap minimum reported previously. The same protocol applied to rotating dipolar fermions under tilt also follows the many-body gap minimum, extending the test beyond the $V_1$--$V_3$ model (Appendix B).

</details>

### [Direct spatiotemporal observation of spinons on a Rydberg quantum simulator](https://arxiv.org/abs/2612.10596)
*Tsz-Chun Tsui, Feng Chen, Xiaoyu Jiang et al.* · `cond-mat.quant-gas` · arXiv:2612.10596v1 · relevance 0.11

- **In one sentence**: Using a two-dimensional Kagome array of Rydberg atoms that emulates a (2+1)D U(1) lattice gauge theory, the authors create spinons with controlled gauge charges and image their single-shot spinon-string dynamics in space and time.
- **In plain words**: The paper studies "spinons," which are fractional particles that carry spin and act like the building blocks of exotic magnetic states of matter. Using a grid of individually controlled laser-trapped atoms as a simulator, the authors create pairs of these particles, watch them move and interact in each single run of the experiment, and sort what happens into distinct outcomes. Reported outcomes include annihilation of oppositely charged spinons, and a three-pronged junction when one spinon collides with another's string.
- **Why it matters**: Most earlier measurements of such fractional particles average over many events, which hides individual interaction histories; watching single events directly is the paper's main contribution. The text links the work to quantum spin liquids and high-temperature superconductivity, but it does not show a direct application, so the connection to those fields remains a hope rather than a demonstrated result.
- **Background needed**: - Spin: a quantum property of particles that behaves like a tiny magnet.
- Spin liquid: a magnetic state where spins stay disordered even at low temperature, with excitations that split into fractional pieces.
- Spinon: a fractional excitation carrying spin but no electric charge, one of the pieces mentioned above.
- Gauge theory / gauge string: a framework from particle physics in which forces are carried by fields; here, a "string" of field lines connects spinons, somewhat like a rope between charges.
- Lattice gauge theory: the same framework discretized on a grid, which is what the atom array emulates.
- Rydberg atoms: atoms excited to very high energy levels, which interact strongly over long distances and can be arranged in patterns by lasers.
- Kagome lattice: a two-dimensional pattern of corner-sharing triangles.
- Shot-by-shot measurement: recording each individual experimental run rather than averaging many runs. · level: research-level

<details><summary>Original abstract</summary>

Fractionalization underpins quantum spin liquids and their emergent gauge fields, deconfined quantum criticality and high-temperature superconductivity [Ann. Phys. 321, 2 (2006); Rep. Prog. Phys. 80, 016502 (2017); Science 303, 1490 (2004); Science 235, 1196 (1987); Rev. Mod. Phys. 78, 17 (2006)]. Ensemble-averaged spectroscopies average over many events, whereas a shot-by-shot view exposes the single-event dynamics essential to the interactions among multiple spinons, the fractionalized carriers of spin, and their strings. Here, we create spinons with controlled gauge charges and observe their spinon--string dynamics in real space and time, on a Kagome Rydberg atom array realizing an effective (2+1)D U(1) lattice gauge theory. A single spinon propagates within a cone imposed by the directional geometry of its gauge string. When multiple spinons interact, their strings bend, branch and reconnect, revealing dynamics that are intrinsically two-dimensional. As in a cloud chamber, we resolve each single-shot outcome into a distinct event class. Oppositely charged spinons annihilate, or one collides with its partner's string and forms a three-pronged junction. A gauge constraint forbids the strings of same-charge spinons from crossing, driving correlated motion. For oppositely charged spinons, the relative weights of the encounter outcomes show no measurable dependence on cone overlap within the explored range, consistent with control by local gauge-string couplings. These observations open a microscopic window onto strongly correlated systems governed by emergent gauge fields.

</details>

## Particle physics

### [Non-perturbative QCD inputs for axion phenomenology: status and perspectives](https://arxiv.org/abs/2612.10674)
*Claudio Bonanno* · `hep-lat` · arXiv:2612.10674v1 · relevance 0.16

- **In one sentence**: A conference-style review of lattice QCD results for the non-perturbative quantities (such as topological susceptibility and axion-related couplings) that feed into axion phenomenology, compared against chiral effective theory and semiclassical predictions, with an outlook on future directions.
- **In plain words**: This is a review talk about how physicists calculate certain properties of the strong nuclear force that matter for the axion, a hypothetical particle proposed as a candidate for dark matter. The author summarizes existing supercomputer calculations (lattice QCD), compares them with results from simpler theoretical models, and outlines where the field is heading. The text is an abstract only, so it does not give the specific numbers or conclusions.
- **Why it matters**: Axion searches and cosmological estimates depend on how strongly these hard-to-compute quantities are known, so a status review helps show how reliable those inputs are. The abstract alone does not say how far the comparisons agree, so the practical significance is unclear from this text.
- **Background needed**: - Axion: a hypothetical light particle proposed to solve a puzzle about the strong force (the strong CP problem) and a candidate for dark matter.
- QCD (quantum chromodynamics): the theory of the strong force that binds quarks into protons and neutrons.
- Non-perturbative: effects that cannot be computed with the usual step-by-step approximation and need other methods.
- Lattice QCD: computing QCD on a discretized grid of space-time using supercomputers.
- Topological susceptibility: a measure of how QCD vacuum fluctuations of twisted field configurations behave; a key input for axion mass.
- Chiral effective theory and semiclassics: simplified theoretical frameworks used to estimate the same quantities analytically. · level: research-level

<details><summary>Original abstract</summary>

I will review the status of non-perturbative QCD inputs for axion phenomenology. I will summarize existing lattice QCD results, and I will outline how they compare with available predictions coming from chiral effective theories and semiclassics. I will conclude delineating the main future directions that are currently being explored to further develop this field.

</details>

### [Fate of the Electroweak Vacuum in Standard Model Warm Inflation](https://arxiv.org/abs/2612.07872)
*Kyohei Mukaida, Tenta Tsuji, Hidenaga Watanabe* · `hep-ph` · arXiv:2612.07872v1 · relevance 0.12

- **In one sentence**: The paper argues that dissipation sustaining Standard Model warm inflation, via QCD sphalerons, can generate charge asymmetries that Bose-Einstein condense the Higgs and trigger decay of the electroweak vacuum, excluding part of the CMB-allowed parameter space.
- **In plain words**: The paper looks at whether a hypothetical early-universe inflation driven by a hot particle bath could make the Higgs field's current state unstable. Its proposed mechanism is that the same energy loss that keeps this inflation going can build up imbalances in particle charge, which may cause the Higgs to pile up into a condensate. The authors report that this can either let the Higgs run away or leave it stuck in a local minimum, and that accounting for this rules out some parameter values previously allowed by cosmic microwave background data.
- **Why it matters**: Whether the electroweak vacuum is stable is a long-standing question in particle physics, and the paper ties it to observations of the early universe through the CMB. The text does not say how robust the exclusion is or how it compares with other constraints, so its significance should be judged after reading the full analysis.
- **Background needed**: - Warm inflation: a model of the early universe's rapid expansion in which the expanding field continuously loses energy to a hot bath of particles, rather than cooling down separately.
- Higgs field: the field whose value gives elementary particles their masses; the electroweak vacuum is the state the universe is believed to sit in.
- Vacuum decay: the possibility that the current state is only metastable and could tunnel to a lower-energy state.
- Sphalerons: rare, energy-barrier-crossing processes in the hot early universe that shift the balance of particle charges.
- Bose-Einstein condensation: many bosons (particles like the Higgs) collapsing into the same lowest-energy state when their density or chemical potential gets high enough.
- Chemical potential and free energy: measures of how much a system's energy changes with added particles; used to decide which state is favored.
- CMB (cosmic microwave background): the leftover radiation from the early universe, whose patterns constrain inflation models such as through the spectral index n_s. · level: research-level

<details><summary>Original abstract</summary>

We show that the very dissipation that sustains Standard Model warm inflation can trigger the decay of the electroweak vacuum. One might instead expect the thermal bath to protect the vacuum by giving the Higgs a positive thermal mass. However, dissipation through QCD sphalerons can generate charge asymmetries large enough to induce Bose-Einstein condensation of the Higgs. As the Higgs condenses, it takes up part of the charge, reducing the chemical potential that drives condensation. By evaluating the free energy at fixed charge densities, we show that the Higgs can either run away or become trapped in a local minimum. Tracking the evolution of the Higgs condensate and accounting for thermal tunneling, we exclude part of the parameter space previously allowed by CMB observations. The Higgs condensate in turn modifies inflaton dissipation, potentially altering inflationary predictions such as the scalar spectral index $n_s$.

</details>

## Nuclear physics

### [The polarization of thermal dileptons emitted in high-energy heavy-ion collisions](https://arxiv.org/abs/2612.11368)
*Charles Gale, Han Gao, Xiang-Yu Wu et al.* · `nucl-th` · arXiv:2612.11368v1 · relevance 0.13

- **In one sentence**: Computes the polarization (angular anisotropy) of thermal lepton pairs from virtual photons emitted in heavy-ion collisions, including next-to-leading-order strong-interaction corrections and partonic sources only.
- **In plain words**: When heavy nuclei collide at very high energy, they briefly create a hot soup of matter, and that soup gives off virtual photons that turn into pairs of leptons (such as electron-positron pairs). This paper looks at the direction pattern of those pairs, which depends on the conditions where they were produced. The authors find that higher-order corrections to the calculated emission rates matter, and they estimate how the pairs' angular pattern varies with their mass and transverse momentum.
- **Why it matters**: The lepton pairs leave the collision without being strongly disturbed, so their yield and angular pattern may carry information about the earliest, hottest stage of the collision. The text does not say how well this could be measured, so the practical reach of these predictions is uncertain from the abstract alone.
- **Background needed**: - Heavy-ion collisions: experiments that smash heavy atomic nuclei together at near light speed to create a short-lived hot, dense state of matter.
- Virtual photon: a transient, unobservable carrier of the electromagnetic force; it can decay into a lepton-antilepton pair.
- Dilepton: such a pair, here typically electron and positron (or muon pair).
- Thermal emission: radiation given off by a hot medium in equilibrium-like conditions, rather than from initial hard collisions.
- Polarization / angular distribution: the preferred direction in which the pair's leptons fly out; it encodes the local conditions where the photon was made.
- Next-to-leading order (NLO) corrections: refinements to a perturbative calculation that add the next level of terms in the strong-force coupling.
- Partonic sources: emission computed from quarks and gluons rather than from hadrons.
- Invariant mass and transverse momentum: standard kinematic variables describing the pair's total mass and its momentum perpendicular to the beam. · level: research-level

<details><summary>Original abstract</summary>

Part of the electromagnetic radiation which appears during the relativistic collisions of nuclei manifests itself as virtual photons which eventually convert into lepton pairs. The importance of next-to-leading order (NLO) corrections in the strong interaction coupling to the computed electromagnetic thermal emission rates is emphasized. Considering only partonic sources, the polarization of those dileptons is computed in one of the popular reference frames used in such studies. The angular distribution of the thermal dileptons is affected by the local conditions at emission, and the parameter which contains this information is evaluated as a function of dilepton invariant mass and transverse momentum. The extent to which the dilepton yield and polarization distribution reveal conditions prevailing in the early stages of the collision process is discussed.

</details>

### [Complex momentum representation for nuclear reactions with complex optical potentials](https://arxiv.org/abs/2612.08875)
*Jian-You Guo, Quan Liu, Xue-Jian Wang* · `nucl-th` · arXiv:2612.08875v1 · relevance 0.12

- **In one sentence**: A kernel-free complex momentum representation method, using Gauss-Legendre quadrature on a complex momentum contour and regular Coulomb basis functions, is applied to alpha-nucleus scattering with complex optical potentials to get elastic observables and S-matrix resonance poles from one diagonalization.
- **In plain words**: This paper describes a new numerical way to calculate how a small charged particle (an alpha particle, i.e. a helium nucleus) scatters off an atomic nucleus, and to locate the short-lived resonance states that scattering can reveal. The authors reshape the calculation so that the long-range electric repulsion is handled exactly, which removes a troublesome divergent term from the equations. They test it on alpha scattering from silicon-28 and indium-113 and report agreement with an established method and with measured angular distributions.
- **Why it matters**: Resonance poles and elastic scattering usually need separate calculations, so getting both from one diagonalization could simplify such work if the approach holds up more widely. The text claims it extends naturally to coupled channels and breakup, but those extensions are stated only as possibilities and are not demonstrated here.
- **Background needed**: - Scattering: sending a particle at a target and measuring where it goes; the angular distribution is the pattern of outgoing counts versus angle.
- Optical potential: a complex-valued effective interaction standing in for the many-body nuclear forces; the imaginary part represents loss of flux to other reactions.
- Coulomb interaction: the long-range electric repulsion between charged particles, which makes naive numerical methods diverge.
- Partial waves: decomposition of scattering by orbital angular momentum; each gets its own S-matrix.
- S-matrix poles: complex-energy singularities that correspond to resonances (short-lived states), with the real part giving energy and the imaginary part related to width.
- Optical theorem: a conservation-of-flux relation linking total scattering to forward scattering.
- Numerov method and Jost function: established numerical reference techniques for solving the radial scattering equation. · level: research-level

<details><summary>Original abstract</summary>

We present a kernel-free method for nuclear reactions combining the complex momentum representation with complex optical potentials. The momentum contour is discretized by Gauss-Legendre quadrature, with basis functions built from regular Coulomb functions at contour momenta and contour-dependent Sommerfeld parameters. Since all basis states share the point-Coulomb eigenvalue, the kinetic-plus-point-Coulomb Hamiltonian is strictly diagonal and only the short-range residual potential enters the matrix elements, removing the divergent Coulomb kernel. Scattering amplitudes follow from Born decomposition, solved by LU or spectral decomposition, the latter directly yielding resonance poles. For 30 MeV $\alpha+{}^{28}\mathrm{Si}$, both routes agree to $10^{-11}$ in amplitude and match Numerov results to the published four-digit precision. For $\alpha+{}^{113}\mathrm{In}$ at 16.1-32 MeV, the method reproduces measured angular distributions and satisfies the Coulomb-subtracted optical theorem at round-off level. One diagonalization gives all 25 partial-wave $S$-matrix poles, each verified by an independent Jost-function search to $10^{-13}$. Resonance poles and elastic observables thus emerge from a single calculation, and the contour construction extends naturally to coupled channels and breakup.

</details>

## Quantum information and computing

### [Unraveling the structure of topological entanglement entropy through irreducible correlations](https://arxiv.org/abs/2612.10265)
*Le-Yi Lu, D. L. Zhou* · `quant-ph` · arXiv:2612.10265v1 · relevance 0.15

- **In one sentence**: The paper decomposes topological entanglement entropy in stabilizer codes according to the nonlocality of the irreducible correlations that underlie it, and numerically examines that correlation structure in selected codes.
- **In plain words**: Topological entanglement entropy is a number physicists use to detect exotic "topological" order in quantum materials and quantum error-correcting codes. Sometimes this number picks up false, or spurious, contributions. This paper looks at the hidden correlations behind the number and sorts them by how far apart the linked parts of the system are.
- **Why it matters**: Knowing which correlations genuinely carry the topological signal, and which only mimic it, helps make the diagnostic reliable. The text does not say how far the results extend beyond the stabilizer codes it studied.
- **Background needed**: - Entanglement entropy: a measure of how strongly a region of a quantum system is linked to the rest of it.
- Topological order: a phase of matter whose key features depend on global shape rather than local details, and which is robust to local noise.
- Topological entanglement entropy: a constant correction to entanglement entropy used as a fingerprint of topological order.
- Stabilizer codes: quantum error-correcting codes defined by commuting Pauli operator checks; they are a common testbed for topological order.
- Irreducible correlations: correlations between subsystems that cannot be explained by simpler pieces alone; here they are split by how nonlocal they are.
- Spurious contribution: an apparent topological signal that comes from short-range or local correlations rather than genuine long-range topological structure. · level: research-level

<details><summary>Original abstract</summary>

Topological entanglement entropy is an important tool for probing topological order and its long-range correlations. However, the occurrence of spurious topological entanglement entropy calls for a closer examination of the correlations underlying this quantity. Here, we investigate topological entanglement entropy in stabilizer codes using irreducible correlations and decompose it according to the nonlocality of the underlying correlations. This decomposition reveals how long-range correlations contribute to topological entanglement entropy and how localized long-range correlations give rise to spurious contributions. We further analyze the correlation structure of topological entanglement entropy numerically in selected stabilizer codes.

</details>

### [A Quadratic Bogolyubov Theorem and Quantum Worst-Case to Average-Case Reductions](https://arxiv.org/abs/2612.09000)
*Davi Castro-Silva, Alexander Golovnev, Tom Gur et al.* · `math.CO` · arXiv:2612.09000v1 · relevance 0.15

- **In one sentence**: The paper proves a quadratic version of Bogolyubov's lemma over F_2 and uses it to give uniform quantum worst-case-to-average-case reductions for quadratic maps, with a subcubic-time quantum algorithm for the construction.
- **In plain words**: The paper studies how hard it is to compute a fixed type of mathematical function (a "quadratic map" on bit strings) on every input, given only an algorithm that works on a fraction of inputs. It shows that a quantum algorithm that is right on a chance-α slice of inputs can be converted into one that is right on every input, at a cost that is only modestly larger. The work relies on a new additive-combinatorics result about sets of bit strings, proved in a way that also yields an efficient quantum procedure.
- **Why it matters**: Worst-case-to-average-case reductions matter for cryptography and complexity theory, since they show that being hard on typical inputs implies being hard on all inputs. The text does not say how this compares with prior reductions or what concrete cryptographic consequences follow, so the broader significance is unclear from the abstract alone.
- **Background needed**: - F_2^n: all bit strings of length n, with bitwise XOR as addition.
- Density α: the fraction of all bit strings that a set A contains.
- Bogolyubov's lemma: a classical result saying a dense set's sums contain a large structured subspace; this paper gives a quadratic (degree-2 polynomial) analogue.
- Quadratic polynomial/map: functions over bits where each output is a sum of products of pairs of input bits.
- Worst-case vs. average-case: worst-case means correct on every input; average-case means correct on a fraction α of inputs.
- Reduction: a method converting an algorithm for one problem into one for another, here turning a partially correct algorithm into a fully correct one.
- Quantum query model: the algorithm accesses the set A through queries, and counts of queries and running time are the cost measures. · level: research-level

<details><summary>Original abstract</summary>

We prove a quadratic analogue of Bogolyubov's lemma, showing that if $A \subseteq \mathbb{F}_2^n$ has density $\alpha > 0$, then $A+A+A$ contains a quadratic variety $W$ of complexity $\mathrm{poly}(1/\alpha)$ such that for every $x \in W$, there exist $a_1,\ldots,a_7 \in A$ satisfying $x = \sum_{i=1}^7 a_i$ and $q(x) = \sum_{i=1}^7 q(a_i)$ simultaneously for every quadratic polynomial $q : \mathbb{F}_2^n \to \mathbb{F}_2$. Moreover, for fixed $\alpha > 0$, we show a subcubic-time quantum algorithm that constructs an implicit representation of $W$ and finds the correction points using $\mathrm{polylog}(n)$ queries to $A$. As an application, we obtain uniform quantum worst-case to average-case reductions for any quadratic map $Q : \mathbb{F}_2^n \to \mathbb{F}_2^n$. Namely, we show that any uniform $T$-time quantum average-case algorithm computing $Q$ with probability $\alpha$ can be transformed into a uniform $\widetilde{O}_{\alpha}(T+n^{5/2})$-time quantum algorithm that succeeds with high probability on every input.

</details>

## Optics and atomic physics

### [Quantum-limited multi-heterodyne measurements using Moir\'e-synchronized solitons](https://arxiv.org/abs/2612.08929)
*Zihao Wang, Changrui Liu, Han Pan et al.* · `physics.optics` · arXiv:2612.08929v1 · relevance 0.14

- **In one sentence**: The paper reports Moiré synchronization of solitons in two co-pumped integrated microresonators, enabling quantum-limited dual-comb multi-heterodyne ranging and spectrally resolved interferometry on a photonic chip.
- **In plain words**: The work concerns "frequency combs" on small chips: sets of evenly spaced laser colors used as very precise rulers for measuring distance and light absorption. The authors coupled two tiny glass ring resonators so that their light pulses (solitons) locked in step, using a pattern called a Moiré synchronization. They then used these locked combs for distance measurement and for measuring the thickness of a chip, reporting a precision of 6 pm at 4 ms.
- **Why it matters**: Shot noise, the random noise set by the graininess of light, is the fundamental floor for these measurements, and the paper claims to reach it with integrated chip-based combs, which could make compact precision measurement tools more practical. The text does not show how broadly the approach will transfer beyond these demonstrations.
- **Background needed**: - Frequency comb: a laser output made of many equally spaced colors, usable as a ruler for light.
- Microresonator / soliton microcomb: a tiny ring on a chip that generates a comb through a self-sustaining light pulse (soliton).
- Dual-comb measurement: mixing two combs so their beat signal encodes distance or spectra, without moving parts.
- Heterodyne / interferogram: an interference pattern from overlapping light waves, used to read out phase and frequency.
- Shot noise: the irreducible random noise from photons arriving in discrete packets.
- Phase synchronization: two oscillators locking to a common timing or phase.
- Moiré pattern: an interference pattern from two slightly mismatched periodic structures; here it describes the locking condition between two resonators. · level: research-level

<details><summary>Original abstract</summary>

Photon quantization gives rise to shot-noise, setting the quantum limit of dual-comb multi-heterodyne measurements. When unleashing integrated soliton microcombs for precision measurements, this fundamental limit becomes increasingly critical but has not been realized yet. Phase-synchronized solitons without complicated interactions are essential to reach this limit. Here we demonstrate Moir\'e synchronization between two co-pumped microresonators via single-tone coupling and achieved quantum-limited multi-heterodyne measurements for microcombs. Interferograms between the interacting solitons were leveraged to record the transient buildup of Moir\'e synchronization, unveiling discrete soliton tunneling between trapping wells. The Moir\'e synchronized microcavity solitons (MS-MSs) enabled high-precision dual-comb ranging (DCR) and validating theory of quantum-limited precision in DCR using soliton microcombs. We further used the MS-MSs to replace bulky spectrometers to demonstrate dual-comb spectrally resolved interferometry ranging, which measured photonic chip thickness with a record precision of 6 pm at 4 ms. Our work establishes a framework for optimizing integrated dual-comb systems towards quantum-limited performance.

</details>

### [A high-power solid-state continuous-wave vacuum ultraviolet laser for $^{229}$Th nuclear clocks](https://arxiv.org/abs/2612.10887)
*Keerthan Subramanian, Jack F. Doyle, Tian Ooi et al.* · `physics.atom-ph` · arXiv:2612.10887v1 · relevance 0.11

- **In one sentence**: The paper reports a compact, all solid-state continuous-wave vacuum ultraviolet laser at 148.4 nm, made by intracavity second-harmonic generation from a 296.8 nm fundamental, reaching 152 µW for the thorium-229 nuclear clock application.
- **In plain words**: Researchers built a laser that produces a steady beam of very short-wavelength ultraviolet light, which is needed to excite the nucleus of thorium-229 for a possible ultra-precise nuclear clock. The beam is made by doubling the frequency of a 296.8 nm laser inside an optical cavity, and the team reports a maximum output of about 152 microwatts. The paper says this is the highest continuous power at this wavelength the authors know of.
- **Why it matters**: Current thorium nuclear clock experiments are limited by how much laser power they can get at this wavelength, so more power could enable the performance that has been predicted for such clocks. The text presents the work as relevant to precision metrology, fundamental physics and short-wavelength solid-state lasers, but it does not show how far the power gain will translate into actual clock results.
- **Background needed**: - Thorium-229 nucleus: unusually low-energy nuclear transition that can be driven by ultraviolet light, making it a candidate for a nuclear clock.
- Optical clock: a clock that counts oscillations of laser light, far more precise than microwave atomic clocks.
- Vacuum ultraviolet (VUV): light with wavelengths below about 200 nm, absorbed by air, so it needs vacuum paths.
- Second harmonic generation: a nonlinear crystal process that turns two photons of one wavelength into one photon at half the wavelength; output power scales with the square of input power, which the paper verifies.
- Continuous-wave (CW): a steady beam rather than pulses.
- Conversion efficiency: the fraction of input power turned into output, here given per milliwatt squared. · level: research-level

<details><summary>Original abstract</summary>

The laser excitation of the \textsuperscript{229}Th nucleus and the first demonstrations of a solid-state nucleus disciplined optical clock mark the beginning of a new era in fundamental physics and precision metrology. Current demonstrations are limited by the available clock laser power and order of magnitude improvements are necessary to reach predicted performance. In this work we address this problem by demonstrating highest powers at this wavelength to date with a compact all solid-state continuous-wave (CW) vacuum ultraviolet (VUV) laser. Intracavity second harmonic generation is performed using an optical cavity resonant at the fundamental wavelength of 296.8~nm. Nonlinear nature of the frequency conversion process is verified by the quadratic scaling of the VUV power at 148.4~nm with the fundamental power at 296.8~nm. A maximum VUV power of {${(152\pm26)~\textrm{$\mu$W}}$} is obtained with a conversion efficiency of {${(3.75\pm0.13) \times 10^{-6}~\mu\textrm{W/mW}^2}$}. The consequences of this work for the performance of the solid-state \textsuperscript{229}Th nuclear clock and coherent driving of the nuclear transition in a crystal are presented. This work reaches the highest CW laser powers at 148.4~nm known to the authors to date,which is expected to not only impact optical clocks, precision metrology and fundamental physics, but also the development of high-power short-wavelength solid-state lasers.

</details>

## Fluids and plasma

### [PLASMAFLOW: Data-driven simulation of tokamak plasma diagnostics](https://arxiv.org/abs/2612.09728)
*Milan Tresoor, Mohammadmahdi Mehmanchi, Simon Martinus Koop et al.* · `cs.LG` · arXiv:2612.09728v1 · relevance 0.09

- **In one sentence**: A data-driven, flow-matching generative simulator trained on TCV tokamak diagnostics that autoregressively samples plasma channels and reproduces stochastic edge-localized mode (ELM) peaks that deterministic predictors average away.
- **In plain words**: The paper is about predicting sudden bursts of energy that leak out of the edge of a fusion plasma, called edge-localized modes (ELMs), which can damage reactor parts. The authors trained a learned simulator on experimental data from the TCV tokamak, and found that the exact timing of these bursts cannot be reliably predicted from the available information. Their generative model, PlasmaFlow, instead produces realistic bursts at plausible times and can run simulated discharges of up to 2.4 seconds.
- **Why it matters**: Fast learned simulators could help researchers test plasma control strategies without costly physics-based runs, and the paper argues the same generative approach could suit other systems where sudden events occur at unpredictable times. The text does not show how far this transfers beyond tokamak diagnostics, so that broader claim remains a suggestion.
- **Background needed**: - Tokamak: a donut-shaped magnetic device that confines hot plasma for fusion research.
- Edge-localized mode (ELM): a periodic instability at the plasma edge that releases energy in bursts; useful for operation but harmful to walls if large.
- Diagnostics: sensor measurements (five channels here) recorded from the plasma.
- Actuators/covariates: control inputs, here three of them, that the model is conditioned on.
- Deterministic predictor vs. generative model: a deterministic model outputs one best-guess value, which blurs out unpredictable spikes; a generative model samples plausible outcomes, so spikes remain sharp.
- Flow Matching: a training method for generative models that learns to transform noise into data samples.
- U-Net: a neural network architecture commonly used for image-like data.
- Autoregressive rollout: generating the future one step at a time, feeding each output back in. · level: research-level

<details><summary>Original abstract</summary>

Simulators of fusion reactors can support the search for plasma control strategies. They must be able to predict Edge Localized Modes (ELMs): instability events that come with the planned operating regime, but can damage reactor components. Physics-based simulation of ELMs is computationally demanding, so we develop a data-driven simulator of tokamak diagnostics, trained on experimental data from TCV. ELM timing cannot be reliably predicted from the available conditioning information, and a timing-oracle experiment shows that this, not model capacity, prevents deterministic predictors from producing ELM peaks. We address this with PlasmaFlow, a Flow Matching model on a U-Net backbone that autoregressively samples five diagnostic channels, conditioned on a history window and three actuator covariates. We introduce timing-tolerant ELM metrics and show that PlasmaFlow reproduces the ELM peaks that deterministic baselines average away, and generates rollouts of full discharges of up to 2.4s without collapse. These results are a baseline toward fast learned plasma simulators, and suggest that generative models suit other domains where transients occur at unpredictable times.

</details>

### [Imbibition-driven ring formation: colloidal droplets on a permeable porous sheet](https://arxiv.org/abs/2612.10033)
*Kenta Ishimoto* · `physics.flu-dyn` · arXiv:2612.10033v1 · relevance 0.09

- **In one sentence**: A numerical and asymptotic (matched-asymptotics) study of a colloidal drop imbibing into a permeable porous sheet, showing how strong imbibition, rather than evaporation, can produce a ring-shaped deposit near the contact line, checked against a table-top experiment with ink and washi paper.
- **In plain words**: A drop of liquid carrying tiny suspended particles is placed on a porous sheet like paper, and the liquid soaks in. The authors show that this soaking alone can push the particles outward and leave a ring of deposit near the edge of the drop, which is a different mechanism from the familiar coffee-ring stain caused by evaporation. They model the drop and the paper together, check the model with computer simulations and simplified mathematical theory, and compare it with a simple ink-on-paper experiment.
- **Why it matters**: Ring-shaped deposits matter for printing, diagnostic test strips, and paper-based microfluidic devices, where how particles end up distributed on paper affects performance. The text does not say how broadly the mechanism applies beyond the set-up studied, so its wider significance is uncertain.
- **Background needed**: - Imbibition: liquid being drawn into a porous material by capillary action, like ink spreading into paper.
- Colloidal suspension: a liquid containing very fine solid particles that do not settle quickly.
- Coffee-ring effect: the well-known stain ring left when a drop dries, because evaporation carries particles to the edge.
- Contact line: the boundary where the drop meets the surface.
- Thin-film theory: a simplified way to describe a very flat liquid layer by its height and flow.
- Richards equation: a standard equation describing how water moves through unsaturated porous material.
- Saturation: the fraction of a porous material's pore space filled with liquid.
- Matched asymptotic analysis: a method that solves separate simplified problems for thin regions and far regions and joins them.
- Washi: a traditional Japanese paper; calligraphy ink is a common test liquid. · level: research-level

<details><summary>Original abstract</summary>

We numerically and theoretically investigate the fluid dynamics of a drop of colloidal suspension imbibing into a permeable porous sheet such as paper. Motivated by recent experimental reports, we study a strong imbibition regime, focusing on ring-like deposit pattern formation, which is distinct from the well-known evaporation-driven coffee ring effect. Using thin-film theory for a droplet and the two-dimensional Richards equation for the porous sheet, we consider a mathematical model, where the water flows in the droplet and in the porous sheet are mechanically coupled. We then find that the fluid flow only penetrates into the porous sheet from a narrow injection layer near the contact line and the associated outward flow is generated inside the droplet, transporting the colloidal particles to form a ring pattern of deposit near the contact line. In addition to numerical simulations, we perform two matched asymptotic analyses: a boundary layer inside the contact line and a self-similar profile of saturation outside the contact line. Our asymptotic theories agree well with the full simulation results, confirming that the imbibition-driven ring formation is a robust fluid phenomenon. We also perform a table-top experiment to demonstrate the validity of the model and theory, using calligraphy ink and washi paper. Our findings provide a fluid mechanical foundation for droplet imbibition into a porous sheet, which will be useful in designing paper-based microfluidic devices.

</details>

## Biological physics

### [The Mechanical Signature of Energetic Frustration in Proteins](https://arxiv.org/abs/2612.09026)
*Yuxiang Zheng, Yang-Yang Zhang, Haoda Ren et al.* · `q-bio.BM` · arXiv:2612.09026v1 · relevance 0.07

- **In one sentence**: The paper proposes that energetic frustration in protein native folds leaves a measurable mechanical signature in an elastic-network model, separated from shared low-frequency motions via an extended-contact normal-mode calculation, and tests it across more than 1000 structures against atomistic frustration and language/inverse-folding model signals.
- **In plain words**: Proteins are folded chains whose parts sometimes pull in competing directions; researchers call this "frustration." This paper asks whether that hidden energetic tension also shows up in how the folded structure flexes, using a simple model where every spring is identical. The authors report that a single normal-mode calculation yields a measure, called elastic mismatch, that tracks standard frustration measures across more than 1000 protein structures.
- **Why it matters**: If mechanical flexibility can stand in for energetic frustration, it offers a fast structural way to flag regions of competing interactions without full energy calculations. The text does not establish how useful this is in practice, and its link to function or design is not shown here.
- **Background needed**: - Protein folding: a chain folds into a 3D shape held together by many weak contacts.
- Energetic frustration: some contacts are locally in conflict, so not every interaction can be optimally satisfied.
- Elastic network model: a protein is modeled as beads joined by identical springs; its vibration patterns (normal modes) are cheap to compute.
- Low-frequency modes: slow, large-scale collective motions of the whole structure, often shared across similar shapes.
- Covariance: a statistical measure of how two quantities vary together.
- Protein language and inverse-folding models: machine-learning models trained on sequences or structures that assign statistical scores to residues.
- Packing-adjusted association: a correlation checked after accounting for how tightly the residues are packed, so packing is not the sole explanation. · level: research-level

<details><summary>Original abstract</summary>

Energetic frustration characterizes locally competing interactions in proteins and is commonly quantified by comparing native contacts with energetic decoys. We show that it leaves a mechanical signature in the native fold, even in a network of identical springs without amino-acid-specific energies. An extended-contact elastic network separates low-frequency motions shared across nearby contact configurations from the internal response, defining an elastic mismatch covariance through a single normal-mode calculation. In modular proteins, the shared modes dominate the covariance and mask this signature. Across more than 1000 protein structures, elastic mismatch tracks atomistic frustration beyond local packing. Protein language and inverse-folding models recover related frustration trends from statistical pseudo-energies, while elastic mismatch retains the strongest packing-adjusted association. These findings connect local energetic competition to the hierarchical mechanics of the native fold and provide an efficient structural route to probing frustration.

</details>

### [Dynamical Response of the Cell Nucleus to Osmotic Shock](https://arxiv.org/abs/2612.09109)
*Biplab Mandal, Dan Deviri, Samuel Safran* · `cond-mat.soft` · arXiv:2612.09109v1 · relevance 0.07

- **In one sentence**: A minimal model couples water permeation and nuclear active-protein concentration, resisted by persistent and decaying Maxwell stresses, to derive how relaxation times after osmotic shock scale with steady-state nuclear radius R*.
- **In plain words**: This paper studies how the nucleus (the compartment holding a cell's DNA) changes size and settles back after its surroundings are made more or less concentrated. In experiments, this change is produced by altering the amount of polyethylene glycol (a large, water-attracting polymer) in the liquid bathing the isolated nucleus. The authors build a simple mathematical model of water flowing in and out, protein levels inside, and the elastic stresses in the nuclear envelope, then solve the linearized equations to find how the relaxation times depend on the final nuclear size.
- **Why it matters**: The model predicts how the nucleus's several relaxation times should scale with its final size, which the authors suggest could explain the multiple relaxation times seen in osmotic shock experiments on isolated nuclei. The text does not report direct comparisons with experimental data, so how well the model matches real nuclei is not established here.
- **Background needed**: - Osmotic shock: a sudden change in the solute concentration outside a cell or organelle, which drives water to move across its membrane and changes its volume.
- Cell nucleus: the organelle enclosing DNA, bounded by a nuclear envelope that can stretch and deform.
- Polyethylene glycol (PEG): a large polymer used experimentally to set the outside concentration without entering the cell.
- Relaxation time: how long a system takes to settle toward a new steady state after a disturbance.
- Maxwell stress (viscoelastic model): a material element that behaves elastically over short times and flows over long times; "persistent" and "decaying" refer to the parts of the stress that do and do not relax away.
- Linearization: approximating nonlinear equations near a steady state so they can be solved analytically. · level: research-level

<details><summary>Original abstract</summary>

We formulate a minimal theoretical model to study the relaxation dynamics of a cell nucleus following osmotic shock. The osmotic shock is envisioned to be generated in experiments by altering the concentration of polyethylene glycol (PEG) molecules in the external buffer surrounding the nucleus. Our model couples water permeation and nuclear active-protein concentration, whose effects on nuclear size are resisted by both persistent and decaying Maxwell stresses. By linearizing the dynamical equations for the nuclear radius, protein concentrations and elastic stresses around their post-shock steady-state values, we analytically quantify the coupled dynamics which capture the time evolution of the system. This allows us to identify the scaling of the relaxation times that govern the dynamics and predict the characteristic scaling of each time on the steady-state nuclear size $R^*$. This dependence can resolve the multiple relaxation times that may be observed in osmotic shock experiments on isolated nuclei.

</details>

## Climate, atmosphere and Earth

### [A Simple Parameterization of Drag Forces Induced by Large Wind Farms for Numerical Weather Prediction Models](https://arxiv.org/abs/2612.08023)
*Ulrich Blahak, Bernd Goretzki, Jon Meis* · `physics.ao-ph` · arXiv:2612.08023v1 · relevance 0.12

- **In one sentence**: The paper presents a simple parameterization that represents the drag that large wind farms exert on the atmosphere inside a state-of-the-art numerical weather prediction model such as WRF, and that also outputs the total power produced by the simulated turbines.
- **In plain words**: Large wind farms slow down the air passing through them, which can change the weather around them. This paper describes a simple way to include that slowing effect in the computer models used for weather forecasting, so the models can show how wind power generation feeds back into the flow of air. The method also estimates how much electricity the simulated turbines would produce.
- **Why it matters**: Wind farms are growing in size, and their effect on local airflow matters both for forecasting and for estimating how much power they will deliver. The text only summarizes the method at a high level, so it is unclear from this excerpt how accurate it is or how it compares with other approaches.
- **Background needed**: - Numerical weather prediction (NWP): computer models that forecast weather by solving equations of atmospheric motion on a grid.
- WRF: the Weather Research and Forecasting model, a widely used NWP model.
- Parameterization: a simplified rule that stands in for processes too small to resolve directly in a model grid, such as turbine effects.
- Drag force: the resistance a solid object exerts on moving air, which slows the flow.
- Wind power feedback: the idea that extracting energy from wind also changes the wind itself downstream. · level: research-level

<details><summary>Original abstract</summary>

A simple parameterziation for the effect of drag forces caused by wind farms on the atmospheric flow is presented, which enables to simulate the feedback of wind power generation to the atmospheric flow in the framework of a state-of-the-art NWP-model (e.g., WRF). A further output of the parameterization is the total wind power production of the simulated turbines.

</details>

### [Quantification of joint and conditional dependence of surface soil moisture on atmospheric stress](https://arxiv.org/abs/2612.08090)
*Sachini Karunarathne, Sanjeewa Perera, Kushani De Silva* · `physics.ao-ph` · arXiv:2612.08090v1 · relevance 0.10

- **In one sentence**: The paper proposes a dependency-based index that characterizes surface soil moisture through its probabilistic links to atmospheric conditions, so atmospheric observations and forecasts can be used to assess soil moisture.
- **In plain words**: Soil moisture, the water held in the top layer of ground, matters for droughts, floods and landslides, but it is often hard to judge from past records alone. This paper proposes an alternative way to build a monitoring index: instead of relying only on historical soil moisture measurements, it models how soil moisture statistically depends on atmospheric conditions. The authors use these links to suggest that observed or forecast atmospheric data can help assess and anticipate soil moisture.
- **Why it matters**: Indices that depend on long observation records can struggle to anticipate extremes, so a framework that uses atmospheric information to infer ground conditions could be useful for early warning. The text does not report specific results or validation, so its practical value is not yet shown.
- **Background needed**: - Soil moisture: the amount of water in the upper layer of soil, which affects drought, flooding and slope stability.
- Environmental index: a single number that summarizes how severe or unusual conditions are, often compared against historical thresholds.
- Probabilistic dependence: a statistical relationship in which knowing one quantity changes the likelihood of another (for example, conditional probability).
- Atmospheric stress: here, loosely, atmospheric conditions (such as weather variables) that drive changes in the land surface.
- The abstract describes the framework only in general terms; the methods and results are not included in the provided text. · level: intermediate

<details><summary>Original abstract</summary>

Environmental indices are widely used to characterize and monitor the occurrence and evolution of extreme events over time. Traditionally, these indices are constructed by transforming one or more observed variables onto a common scale, relying on historical observations collected over an extended period. Although threshold-based indices provide an effective means of identifying and monitoring extreme conditions, their predictive capabilities are often constrained by their dependence on observed data. This study introduces a dependency-based index framework that offers an alternative perspective by characterizing the variable of interest through its probabilistic dependencies on an associated observable system. Rather than constructing an index solely from historical observations of the target variable, the proposed approach establishes a dependency structure between two interconnected systems, allowing information from one system to infer the behavior of the other. Specifically, we investigate soil moisture as a dependent system driven by atmospheric conditions, establishing probabilistic relationships between atmospheric variables and soil moisture. By leveraging these relationships, the framework provides a means of assessing and anticipating soil moisture conditions using observed and forecasted atmospheric information. The proposed framework offers a potential pathway for understanding environmental hazards, including droughts, floods, and landslides, through the characterization of dependencies between interconnected environmental systems.

</details>

## Cosmology

### [Early Dark Energy Realization from a Kination-modified Axion Model](https://arxiv.org/abs/2612.09262)
*V. K. Oikonomou* · `hep-ph` · arXiv:2612.09262v1 · relevance 0.16

- **In one sentence**: A phenomenological model in which an axion field has a non-canonical (k-essence) kinetic term, so that it acts as early dark energy during late radiation domination, with the authors showing this numerically but only at a qualitative level.
- **In plain words**: This paper studies a theoretical model of a hypothetical particle-like field, the axion, that might briefly act like a form of "dark energy" in the early universe. The authors tune how the field's energy depends on its motion so that it behaves normally during inflation and then changes behavior shortly before matter took over from radiation as the main content of the universe. They report numerical runs showing that, depending on starting conditions and parameter values, the field's overall pressure-to-energy ratio can shift smoothly or in an oscillating way. The authors say they did not check how the model clusters matter or affects the cosmic microwave background, so the work is qualitative.
- **Why it matters**: Early dark energy is one proposed way to ease a known tension between early-universe and late-universe measurements of how fast the universe expands. This paper offers one possible construction, but the text does not show that it resolves that tension, and the missing checks against cosmic microwave background data mean its observational relevance is uncertain.
- **Background needed**: - Axion: a hypothetical light field proposed in particle physics, often a candidate for dark matter.
- Inflation: a brief, very rapid expansion of the early universe.
- Radiation and matter domination: eras in which radiation or matter, respectively, dominated the universe's energy content.
- Equation of state parameter w: the ratio of pressure to energy density; 1/3 for radiation, 0 for matter, and negative values for dark-energy-like behavior.
- Quintessence and k-essence: dynamic dark-energy fields; k-essence has a kinetic term that is not the standard quadratic form.
- Early dark energy (EDE): a component that briefly contributes before recombination, proposed in connection with the Hubble tension.
- Cosmic microwave background (CMB): the leftover radiation from the early universe, used to test cosmological models. · level: research-level

<details><summary>Original abstract</summary>

In this work we present a phenomenological model of a $k$-essence deformed axion, which contains non-canonical kinetic terms. The model is engineered in such a way so that primordially and during the inflationary regime, the canonical kinetic term dominates, however during the late stages of the radiation domination era, and prior to matter/radiation equality, the non-canonical kinetic term dominates and in effect the axion develops an early dark energy quintessential phase. We show numerically that this scenario is realized and also we show that depending on the initial conditions and the values of the free parameters, the total equation of state parameter can deform smoothly from its radiation domination value $w_{tot}=1/3$ to either the matter domination value $w_{tot}=0$ or an early quintessential dark energy value, which in turn deforms in an oscillating way to the matter domination value $w_{tot}=0$. Thus this model shows that a phenomenological realization of the axion early dark energy can be achieved with non-canonical kinetic terms, however we did not examine the clustering properties during the EDE deformation and also the effects on the cosmic microwave background radiation, the analysis stays at a qualitative level.

</details>

### [Breaking Dark Energy Degeneracies with Fast Radio Bursts and Galaxy Clustering](https://arxiv.org/abs/2612.10665)
*Jincheng Wang, Yang Liu, Bao Wang et al.* · `astro-ph.CO` · arXiv:2612.10665v1 · relevance 0.15

- **In one sentence**: Forecasts and data analysis showing that fast radio burst dispersion measurements combined with galaxy clustering can help distinguish two dark-energy models (w0waCDM and coupled quintessence) that produce nearly identical expansion histories but differ in how cosmic structure grows.
- **In plain words**: Astronomers have recently seen hints that dark energy, the mysterious force speeding up the universe's expansion, may change over time. Several models can match the expansion history equally well, so this paper asks whether other measurements can tell them apart. The authors show that fast radio bursts, brief flashes of radio waves from distant sources, and the clustering of galaxies both carry information about how matter is distributed, which can separate the models.
- **Why it matters**: Dark energy is one of the largest open questions in physics, and this work proposes a new kind of observation to test it. The text reports that current data give only modest support from fast radio bursts, while the authors forecast that future surveys with many more bbursts could strongly favour one model; whether that holds in practice depends on future data and on modelling nonlinear effects and baryonic feedback, which the text says is still uncertain.
- **Background needed**: - Dark energy: the unknown component driving the universe's accelerating expansion; the standard model is a constant value (Lambda CDM).
- DESI: a large spectroscopic survey that has reported hints that dark energy may evolve over time.
- w0waCDM: a flexible parameterized model in which dark energy's equation of state changes with time.
- Coupled quintessence: a model in which dark energy exchanges energy with dark matter, altering how structure grows.
- Fast radio burst (FRB): a millisecond-long radio flash from far away; its signal is delayed by free electrons along the path (dispersion), which traces the total matter between us and the source.
- Matter clustering amplitude S8: a measure of how strongly matter clumps together on large scales.
- Multipole ell: a measure of angular scale on the sky; higher ell means smaller structures.
- Bayesian evidence: a statistical measure of how strongly data favour one model over another. · level: research-level

<details><summary>Original abstract</summary>

Recent measurements from the Dark Energy Spectroscopic Instrument (DESI), combined with cosmic microwave background and Type Ia supernova observations, suggest dynamical dark energy, but its physical origin remains uncertain. The phenomenological $w_0w_a$CDM model with phantom-divide crossing and coupled quintessence (CQ), in which dark energy interacts with cold dark matter, can exhibit nearly degenerate expansion histories despite their distinct effects on the growth of cosmic structure. We show that the complementary information on baryonic and total matter clustering encoded in fast radio burst (FRB) dispersion and galaxy number densities offers a means of distinguishing these scenarios. Galaxy clustering measurements from the DESI Legacy Imaging Surveys strengthen the Bayesian preference for CQ, while FRB measurements from CHIME/FRB Catalog~2 provide little additional support. Future FRB surveys, however, could substantially enhance model discrimination. Assuming CQ as the fiducial cosmology, we forecast that approximately 200,000 FRBs could yield strong Bayesian evidence for CQ over $\Lambda$CDM using multipoles up to $\ell=400$. The preference for CQ over $w_0w_a$CDM approaches the strong-evidence threshold with two million FRBs at the same multipole cutoff and exceeds it with 200,000 FRBs if reliable modeling of nonlinear evolution and baryonic feedback enables the use of the FRB dispersion auto-power spectrum up to $\ell=1000$. The latter joint forecasts also reduce the posterior uncertainty in the matter clustering amplitude $S_8$ by $50$--$60\%$ within CQ. These results highlight the potential of FRB dispersion and galaxy clustering to break dark energy degeneracies and probe dark-sector interactions through their imprints on cosmic structure.

</details>

## Galaxies

### [Unveiling the Quenching Mode of Dwarf Galaxies Beyond Redshift z = 1 with JWST Image Stacking](https://arxiv.org/abs/2612.09424)
*Yubin Li, Nan Li, Fengshan Liu et al.* · `astro-ph.GA` · arXiv:2612.09424v1 · relevance 0.16

- **In one sentence**: Using JWST and HST imaging stacked over 3405 low-mass dwarf galaxies at redshift 1.0 to 1.5, the authors measure UVJ color profiles for star-forming (above and below the main sequence) and quiescent subgroups to infer how their star formation quenching proceeds.
- **In plain words**: Galaxies stop making new stars at some point, a process called quenching, and this paper looks at small "dwarf" galaxies about 9 to 10 billion years into the universe's history. The authors averaged many galaxy images together, which makes faint outer regions easier to measure, and checked how the colors change from center to edge. They found the colors are mostly flat across the galaxies, which suggests growth and quenching look similar throughout each galaxy on average.
- **Why it matters**: Dwarf galaxies are numerous and small, so how they stop forming stars helps test models of galaxy growth; this study extends earlier color-profile work on dwarfs to higher redshift. The text does not establish which physical mechanisms are responsible, only that internal and external processes are discussed as possibilities.
- **Background needed**: - Redshift: a measure of how far back in time we look; z around 1 to 1.5 corresponds to roughly 9 to 10 billion years ago, the "cosmic noon" era of peak star formation.
- Dwarf galaxy: a galaxy with low stellar mass (here below 10^9.5 times the Sun's mass).
- Quenching: the shutdown of new star formation in a galaxy.
- Star formation main sequence (SFMS): the typical relation between a galaxy's mass and its star formation rate; galaxies above it are forming stars unusually fast, those below it more slowly.
- sSFR (specific star formation rate): star formation rate divided by mass, showing how vigorously a galaxy forms stars relative to its size.
- UVJ colors: two color measurements that separate young, star-forming galaxies from older, quiescent ones.
- Color profile: how these colors change with distance from a galaxy's center.
- Image stacking: averaging many similar images to boost faint signal.
- JWST and HST: the James Webb and Hubble Space Telescopes; CANDELS is a survey of fields observed by Hubble. · level: research-level

<details><summary>Original abstract</summary>

Recent JWST observations have revealed that dwarf galaxies start to cease star formation at redshifts z > 1, yet the quenching process remains unclear. In this study, we selected a large sample of 3405 dwarf galaxies with stellar masses below $10^{9.5}\,M_\odot$ and redshifts ranging from 1.0 to 1.5 across all five CANDELS fields. By utilizing multi-wavelength imaging data from both JWST and HST, we examined the growth patterns and modes of star formation quenching in dwarf galaxies during the cosmic noon era. Based on their specific star formation rates (sSFR), we categorized the sample into three subgroups: star-forming dwarf galaxies below and above the star formation main sequence (SFMS), and quiescent dwarf galaxies. To analyze the UVJ color profiles of these three subgroups of dwarf galaxies, we applied the image stacking technique. This method improves the signal-to-noise ratio and extends the color profiles to the outer regions of the galaxies. Our results show that these galaxies generally exhibit nearly flat stacked color profiles, suggesting that, on average, their growth and star formation quenching patterns are self-similar, differing from those previously observed in dwarf galaxies at lower redshifts. We further discuss the potential roles of internal and external physical processes in the star formation quenching of dwarf galaxies during the cosmic noon period.

</details>

### [Resolved gas links a star formation lull to companion growth at z = 5.19](https://arxiv.org/abs/2612.10237)
*Bingqiu Chen, Jun Li, He Zhao* · `astro-ph.GA` · arXiv:2612.10237v1 · relevance 0.15

- **In one sentence**: A lensed JWST integral-field study of a three-component system at z=5.19 finds that its most massive member has a strongly suppressed recent star formation rate (about tenfold below its 100 Myr average) while two extended ionized-gas branches link the merging companions to it, with an O III centroid shift hinting at a single connected gas structure.
- **In plain words**: Astronomers studied a cluster of three very young, small galaxies seen as they were about 1 billion years after the Big Bang. The largest one holds most of the system's stars but has recently slowed its star birth sharply, while two smaller merging galaxies and a clump nearby are still forming stars. Glowing gas stretching between them appears to be shifting in a way that suggests it is one connected structure, possibly being rearranged by the interactions.
- **Why it matters**: It links a sharp, recent drop in star formation inside a young galaxy to the ongoing assembly of its neighbours, a question about how early galaxies grow in lumps. The interpretation of the gas structure is suggested by the text rather than firmly established, so the link should be treated as a working hypothesis from a small sample of one system.
- **Background needed**: - Redshift z=5.19 means the light was emitted when the universe was roughly 1 billion years old.
- Gravitational lensing: a massive foreground object bends light from a background source, magnifying it so fine detail can be seen.
- Integral-field spectroscopy: takes a spectrum at every pixel, so one can map gas motion and chemistry across a galaxy.
- Stellar mass: the total mass locked up in stars; here the main galaxy is about 10^8 solar masses.
- Star formation history: how a galaxy's star-birth rate changed over time, inferred from its stellar light; comparing the last 10 million years with the last 100 million years shows a recent lull.
- O III: a glow from doubly ionized oxygen used to trace hot ionized gas; a centroid shift is the change in the average position of that glow along a direction.
- Merger: two galaxies colliding and gradually combining. · level: research-level

<details><summary>Original abstract</summary>

Star formation in young galaxies can decline rapidly, but how these lulls relate to growth across an assembling system remains unclear. Here we combine gravitationally lensed imaging with JWST integral-field spectroscopy of a three-galaxy system at z=5.19. Its dominant member has a stellar mass of about $10^8$ $M_\odot$ and contains about 90% of the mass measured across four components, yet contributes only about 10% of their current star formation. The two merging galaxies and a peripheral clump each have stellar masses of a few times $10^6$ $M_\odot$. Inferred star formation histories show that the dominant member's rate averaged over the past 10 Myr is approximately ten times lower than its 100 Myr average, whereas the corresponding ratios in the smaller components are two to five. Two extended branches of ionized gas link the merging galaxies to the dominant member, and their O III centroids both show an overall shift from red to blue in this direction. This shared trend supports their interpretation as one connected gas structure. This gas structure may reflect redistribution during interactions. A pronounced lull in the galaxy containing most of the existing stars can thus accompany continued stellar growth across the system.

</details>

## Exoplanets and planetary science

### [Impact chronology of leftover planetesimals II](https://arxiv.org/abs/2612.11076)
*R. Brasser* · `astro-ph.EP` · arXiv:2612.11076v1 · relevance 0.12

- **In one sentence**: Dynamical N-body simulations (up to 2 Gyr) of leftover planetesimals from grand tack, depleted disc, and implantation models quantify survival functions, two-timescale decay fits, Hurst exponents, and late-time logarithmic decline, linked to lunar and martian impact chronologies.
- **In plain words**: The paper asks how long small rocky leftovers from the building of the inner solar system survive before being flung out or crashing into planets, which matters for dating the impacts recorded on the Moon and Mars. The author ran computer simulations for up to 2 billion years under several starting setups, including cases with and without a gas giant. Survival times were roughly 7 and 60 million years when a gas giant was present and planetesimals started crossing Earth's orbit, and longer (about 30 and 200 million years) when they started only on Mars-crossing orbits.
- **Why it matters**: The text reports that a population starting only as Mars-crossers best matches the lunar and martian impact records, which bears on when late impacts happened on the inner planets. The text does not give a comparison in detail, so how strong this match is should be checked in the full paper.
- **Background needed**: - Planetesimals: kilometre-scale rocky bodies left over after planets formed.
- Survival function: the fraction of bodies still in orbit at a given time.
- Earth-crossing / Mars-crossing orbits: orbits that cross the paths of Earth or Mars, making collisions possible.
- Gas giant and resonances: Jupiter-like planets whose gravity pumps up orbits (mean-motion and secular resonances) so bodies fall into the Sun or are ejected.
- Grand tack, depleted disc, implantation: competing models of how the inner planets formed and how the leftover bodies were distributed.
- Hurst exponent: a number describing how random-walk-like a process is; values below 0.5 indicate anomalous (sub-diffusive) spreading.
- Logarithmic decline S(t) = q - p ln(t): a slow, non-exponential decay in the surviving fraction at late times.
- Lunar and martian impact chronologies: timelines of impact craters dated from samples and crater counts. · level: research-level

<details><summary>Original abstract</summary>

This work attempts to quantify the fraction of planetesimals remaining (survival function) for different initial conditions of planetesimals left over from terrestrial planet formation and tie the timescale to physical aspects of the inner solar system. I ran dynamical simulations for up to 2 billion years using leftover planetesimals from the grand tack, depleted disc, and implantation models of terrestrial planet formation. I also ran additional simulations for configurations of the inner solar system with fewer planets to understand planetesimal removal mechanisms and their time scales. Most dynamical setups require two terms, suggesting that there are two scattering agents with different dynamical time scales. For Earth-crossing planetesimals with a gas giant present, the first term has a typical timescale of 7 million years (Myr) and the second one of 60 Myr, while this is increased to 30 Myr and 200 Myr when planetsimals begin only on Mars-crossing orbits. The Hurst exponent for most dynamical cases have a mean value near 0.47 with a wide range, suggesting the dynamics can be described as some form of anomalous diffusion.The fitted dynamical time scales are strongly dependent on whether one or more gas giants are present in the problem, because they add several nearby planetesimal sinks in the form of mean-motion and secular resonances that lead to sungrazing. These sinks drastically reduce the total energy that planetesimals need to gain or lose to be removed; the dynamical lifetime is proportionally reduced as well. At late times the survival function appears to decline as $S(t) = q-p\ln(t)$, suggesting that some non-scattering diffusion mechanism drives loss from a meta-stable reservoir. A leftover population that only begins as Mars crossers has the best chance to reproduce the lunar and martian impact chronologies.

</details>

### [The Role of Ice Composition and Temperature in CO$_2$ Segregation under Astrophysical Conditions](https://arxiv.org/abs/2612.09129)
*Michelle R. Brann, Mahesh Rajappan, Karin I. \"Oberg* · `astro-ph.EP` · arXiv:2612.09129v1 · relevance 0.08

- **In one sentence**: Laboratory annealing of mixed CO2:H2O (and CO-containing ternary) ices under ultrahigh vacuum, tracked by in situ infrared spectroscopy, shows how CO2 segregates into pure ice depending on composition and temperature, and proposes a composition-dependent model of that segregation.
- **In plain words**: Ice grains in space, such as those in dense clouds and planet-forming disks, are mostly water ice with some carbon dioxide and carbon monoxide mixed in. The authors heated lab-made versions of these mixed ices in a vacuum chamber and used infrared light to watch when CO2 separates out into its own pure ice. They found that how much separates depends on how much CO2 was present, whether CO was also present, and the temperature, with a sharp increase between about 63 and 68 kelvin.
- **Why it matters**: Pure CO2 ice seen in telescope spectra is often used as a sign that ice has been heated, so the paper's finding that its absence does not by itself rule out heating matters for reading those observations. The work is a laboratory study; how well it transfers to real astronomical environments is not addressed in the text provided.
- **Background needed**: - Interstellar ice: frozen layers of water, CO2, CO and other molecules on dust grains in cold space regions.
- Segregation: when a mixture separates so that one component forms its own pure ice phase.
- Annealing: heating a material slowly so its structure and composition can change.
- Ultrahigh vacuum: an extremely low-pressure environment that keeps contaminants out of the sample.
- Infrared spectroscopy: measuring how ice absorbs infrared light; different molecules leave distinct fingerprints, which show composition and phase.
- Kelvin: absolute temperature scale; 63 to 68 K is roughly -210 to -205 degrees Celsius.
- Ternary mixture: a three-component mixture (here H2O, CO2 and CO). · level: research-level

<details><summary>Original abstract</summary>

Interstellar ice mantles in dense clouds, protostellar envelopes, and protoplanetary disks are dominated by H$_2$O with substantial contributions from CO$_2$, CO, and other volatile species. CO$_2$ can exist in both mixed and relatively pure ice environments, with the presence of pure CO$_2$ ice frequently used to infer ice thermal processing resulting in ice segregation and distillation. To better constrain the impact of ice thermal processing on the subsequent ice composition, we investigate CO$_2$ segregation from H$_2$O-rich ices by thermally annealing mixed molecular ices under ultrahigh vacuum conditions and monitoring their evolution with in situ infrared spectroscopy. We find that segregation is strongly controlled by both ice composition and temperature: the segregated fraction increases steeply with the initial CO$_2$:H$_2$O ratio, CO enhances segregation in CO$_2$-poor ternary mixtures, and segregation increases sharply between 63 and 68 K before reaching a plateau. This behavior is captured by a composition-dependent model that combines a binary CO$_2$:H$_2$O segregation baseline with a saturating volatile-driven enhancement term. These results demonstrate that the amount of pure CO$_2$ ice from ice segregation reflects the combined effects of thermal history, initial CO$_2$ abundance, and volatile matrix composition. As a consequence, the absence of pure CO$_2$ along a given line of sight does not on its own rule out thermal processing if the ice composition disfavors it. More generally, these multivariate ice experiments and accompanying analytical model are key to both predict the thermal ice evolution and to provide an interpretative key for observed ice spectra.

</details>

## High-energy astrophysics

### [Black Hole Spins from Ringdown Gravitational Waves](https://arxiv.org/abs/2612.11045)
*Maximiliano Isi* · `gr-qc` · arXiv:2612.11045v1 · relevance 0.17

- **In one sentence**: A review of how black hole spins can be measured from the ringdown gravitational waves of merger remnants, covering GW150914, GW190521, GW231123 and GW250114, and the sensitivity of those spin measurements to mode identification, analysis start time and modeling assumptions.
- **In plain words**: When two black holes merge, the newly formed black hole rings like a struck bell, sending out gravitational waves whose pitch and fade rate depend on how fast the new black hole spins. This review explains the theory and methods used to read those signals and compares published spin estimates for four notable detected events. It finds that two events agree well with predictions from the full merger, while two others can be explained in more than one way, giving quite different results.
- **Why it matters**: Gravitational-wave ringdown offers an independent way to check the spins of black holes and the models used to describe mergers. The review is useful because it is candid about where the measurements are fragile; the text does not indicate broader implications beyond that.
- **Background needed**: - Gravitational waves: ripples in spacetime produced by accelerating massive objects, detected by LIGO, Virgo and KAGRA.
- Binary black hole merger: two black holes spiral together and combine; the final stage is the "ringdown," when the remnant settles down.
- Quasinormal modes: the characteristic tones of the remnant, each with a frequency (pitch) and damping rate (how quickly it fades); these depend on the remnant's mass and spin.
- Mode identification: deciding which tone a given signal component corresponds to, which can change the inferred spin.
- Analysis start time: the moment from which the ringdown model is fitted; choosing it differently can change results.
- Black hole spin: how fast and in which direction a black hole rotates, often given as a dimensionless number between 0 and 1. · level: research-level

<details><summary>Original abstract</summary>

Black hole spins are imprinted on the ringdown gravitational waves produced by the remnant in a black hole merger. The frequencies and damping rates of the ringdown waves encode properties of the remnant black hole, while their amplitudes and phases can carry traces of the binary components. I review the basic theory and practice behind these observations, followed by some salient results from exceptional LIGO-Virgo-KAGRA events GW150914, GW190521, GW231123, and GW250114. I compare analysis methods and published spin measurements, emphasizing their dependence on mode identification, analysis start time, and modeling assumptions. GW150914 and GW250114 yield remnant spins broadly consistent with predictions from the full coalescence, whereas GW190521 and GW231123 admit competing mode interpretations that imply substantially different remnant properties. I also discuss how mode excitation and polarization can reveal information about the progenitor spins, and the limitations of current measurements. These observations illustrate the value of ringdown as a complementary probe of black hole spins and a check on models of the full coalescence.

</details>

### [Quasinormal modes of rotating black holes in astrophysical dark-matter halos](https://arxiv.org/abs/2612.10179)
*Leif Lui, Adrian Ka-Wai Chung* · `gr-qc` · arXiv:2612.10179v1 · relevance 0.17

- **In one sentence**: Numerical computation of gravitational quasinormal mode frequencies for rotating black holes embedded in dark-matter halos, with both metric and halo fluid perturbed, finding the shift is largely degenerate with a Kerr black hole of altered mass and spin.
- **In plain words**: The paper asks how a surrounding cloud of dark matter would change the "ringing" a black hole makes after it is disturbed, the faint gravitational-wave tones that fade away like a struck bell. The authors solved the full Einstein equations numerically for spinning black holes sitting in dark-matter halos, letting both spacetime and the halo's fluid respond. They report that most of the change in the tone frequency can be mimicked by an ordinary spinning black hole with a different inferred mass and spin.
- **Why it matters**: If dark matter around black holes shifts their ringing tones, future gravitational-wave measurements could be misread as a black hole of the wrong mass or spin. The text suggests independent electromagnetic measurements of mass or spin could help separate these effects; the broader astrophysical implications are not spelled out in the text.
- **Background needed**: - Quasinormal modes: the decaying gravitational-wave oscillations a black hole emits after a disturbance, set by its mass and spin.
- Kerr black hole: the standard model of a rotating black hole in general relativity, described by mass and spin alone.
- Dark-matter halo: a diffuse, invisible mass distribution surrounding a galaxy or black hole, here modeled as a fluid.
- Light ring: the circular orbit where light can travel around the black hole; its properties largely control the ringing frequency.
- Degeneracy: when two different physical causes produce the same observable signal, so the data alone cannot tell them apart.
- Einstein equations: the equations of general relativity linking spacetime geometry to matter and energy. · level: research-level

<details><summary>Original abstract</summary>

We compute the gravitational quasinormal modes of rotating black holes in dark-matter halos by perturbing both the metric and the halo's fluid about numerical solutions to the full Einstein equations. We find that most of the halo-induced quasinormal-mode frequency shift can be reproduced by a Kerr black hole with a larger inferred mass and a smaller dimensionless spin. Relative to a redshifted Kerr reference frequency constructed from the horizon properties, the residual fractional frequency shift scales approximately with a dimensionless measure of the halo density at the light ring. Independent electromagnetic measurements of the black-hole mass or spin could help break this degeneracy.

</details>

## Stars and the Sun

### [Same Mass, Different Explosions: Understanding the Progenitor-Supernova Connection through the Simulation of the Explosion of Four 25 Solar Mass Progenitors](https://arxiv.org/abs/2612.08244)
*Zhendong Zhang, W. Raphael Hix, Eric J. Lentz et al.* · `astro-ph.HE` · arXiv:2612.08244v1 · relevance 0.11

- **In one sentence**: Supernova simulations of four identical 25-solar-mass, solar-metallicity progenitors that differ only in how strongly convective boundary mixing shaped their final silicon-burning phase show that these structural differences produce markedly different 2D explosions, linked to iron-core mass, proto-neutron star mass, and shock revival timing.
- **In plain words**: Massive stars end their lives in core-collapse supernovae, but it is still unclear how a star's internal history determines how its explosion turns out. This paper simulates four stars that start with the same mass but have different internal layouts, caused by how much the gas inside them mixed during the last stage of their life. All four produced successful explosions in the simulations, yet the explosions differed significantly.
- **Why it matters**: The work tries to connect a star's internal structure before it dies to the energy and behavior of its explosion, a long-standing open question in supernova research. The text reports correlations and mechanisms seen in these four models, so it is best read as a case study rather than a general rule; how far the findings hold for other stars is not established here.
- **Background needed**: - Core-collapse supernova: explosion of a massive star (roughly 8 or more times the Sun's mass) when its iron core collapses.
- Progenitor: the star before it explodes; ZAMS mass is its mass when it first starts fusing hydrogen.
- Solar metallicity: the star has the same proportion of heavy elements as the Sun.
- Convective boundary mixing: stirring of material at the edge of a convective zone inside a star, which changes its internal layers.
- Silicon burning: a late fusion stage that builds up the iron core.
- Proto-neutron star: the hot, dense remnant left after core collapse.
- Neutrino heating: neutrinos deposit energy behind the stalled shock, helping push it outward and revive the explosion.
- Shock revival: the point at which the stalled shock wave gains enough energy to drive the explosion.
- 2D simulation: a model that resolves two dimensions (for example radius and angle), which allows convection to be captured but is simpler than full 3D. · level: research-level

<details><summary>Original abstract</summary>

Core-collapse supernovae are the violent deaths of massive stars. Their explosion properties are determined by their progenitor stars' evolutionary histories; however, understanding the progenitor-supernova connection remains a long-standing problem in supernova research. In this research, we compare supernova simulations for four 25 $\rm M_{\odot}$, solar metallicity progenitors with different stellar structures caused by different strength of convective boundary mixing during their last stellar evolution phase, i.e., the Si-burning phase. The expectation is to see the differences in explosions and understand their connection with the progenitor's structure. Our results show four successful 2D explosions, and that these identical ZAMS mass progenitors with different structures lead to significantly different supernova explosions. We find that different masses of the iron core, attributed to differences in the progenitor silicon burning time, due to the different growth rate of the iron core, correlate with the masses of the proto-neutron stars. We also find that the shock crossing the boundary between the iron core and the silicon shell alters the entropy and neutrino heating pattern behind the shock, seeds convection, and shows evidence of a connection with the timing of shock revival. Our further analysis of multi-dimensional processes confirms that convection is essential for the revival of the shock and the successful explosion for these models, and accretion events with stochasticity will alter the neutrino heating rate and modify the explosion energy pattern in these models, in ways that are independent of the stellar structure.

</details>

### [Short-duration flares on T Tauri stars detected with Kiso Tomo-e Gozen at a 1-second cadence](https://arxiv.org/abs/2612.10271)
*Shodai Nezu, Naoto Kobayashi, Yuu Niino et al.* · `astro-ph.SR` · arXiv:2612.10271v1 · relevance 0.07

- **In one sentence**: Optical white-light flares on young T Tauri stars in the Taurus region, caught with 1-second-cadence Tomo-e Gozen monitoring, reveal short flares (40 s to ~1000 s FWHM, ~10^32–10^34 erg) that are consistent with a duration–energy scaling of τ ∝ E^(1/3), with decay times about twice those of M-dwarf flares of similar energy.
- **In plain words**: Young, still-forming stars often flare violently, and this paper looks at small, brief flashes of visible light from over 200 of them in the Taurus star-forming region. The team used a wide-field camera that takes a picture every second, which let them see the shape of short flares and estimate their energies. They found seven flares and compared them with earlier observations and with flares on smaller, older stars.
- **Why it matters**: Flares that are too faint or brief for X-ray surveys to catch can be seen in visible light, which extends the energy range over which flare behaviour is measured. The reported longer decay times may point to larger, more complex magnetic loops on young stars, but the text presents this only as a possible explanation, and the sample is just seven flares.
- **Background needed**: - T Tauri stars: young, low-mass stars still contracting and surrounded by gas and dust disks.
- Stellar flare: a sudden burst of energy from a star's magnetic field, released as light and X-rays.
- White-light flare: a flare seen in visible light, as opposed to X-rays.
- Erg: a unit of energy (very small; 10^34 erg is a tiny fraction of the Sun's output per second).
- FWHM (full width at half maximum): a standard way to measure how long a flare's brightness peak lasts.
- Duration–energy scaling: a theoretical rule that larger flares last longer, here τ ∝ E^(1/3).
- M-type main-sequence stars: small, cool, long-lived stars such as red dwarfs, often used as flare comparisons.
- Cadence: how often the camera takes an image; 1 second allows resolving quick flare shapes. · level: research-level

<details><summary>Original abstract</summary>

T Tauri stars (TTSs) exhibit more intense X-ray flares than main-sequence stars, driven by their strong magnetic activity. While X-ray surveys are primarily biased toward energetic events, optical observations of white-light flares (WLFs) are capable of detecting flares with bolometric energies of $E_{\text{flare}} \lesssim 10^{36}$ erg. Here, we conducted 1-s cadence monitoring observations of over 200 TTSs toward the Taurus star-forming region using the wide-field Tomo-e Gozen camera on the 1.05 m Kiso Schmidt Telescope. The 1-s cadence enabled us to resolve the temporal structure of short-duration flares and precisely measure their energies. We detected seven flares with FWHM durations of $40$--$10^3$ s and energies of $E_{\text{flare}} \sim 10^{32}$--$10^{34}$ erg. These flares, combined with previous optical flare observations, reveal a trend consistent with the theoretical duration-energy scaling $\tau \propto E^{1/3}$. Furthermore, compared with flares on M-type main-sequence stars of similar energies, TTS flares exhibit comparable rise times but systematically longer decay times by a factor of $\sim 2$. This difference might reflect sustained heating supplied by magnetic loops that are larger and more complex than those of main-sequence stars.

</details>

## Chemical physics

### [Helium-silicate miscibility in super-Earths and sub-Neptunes](https://arxiv.org/abs/2612.09506)
*Akash Gupta, Jie Deng* · `astro-ph.EP` · arXiv:2612.09506v1 · relevance 0.10

- **In one sentence**: Two-phase coexistence simulations, using a machine-learning potential trained on r2SCAN density functional theory, find that helium and silicate melt become fully miscible at high temperature (2000–10,000 K, 0.1–140 GPa), with a miscibility gap that reopens under pressure at a pressure that rises with temperature.
- **In plain words**: Some small planets may have thick helium-and-hydrogen atmospheres sitting on top of molten rock. This paper asks how much helium can dissolve into that hot rock, and the simulations suggest that at high temperatures helium mixes completely with the melt rather than staying separate. Below that temperature, the helium dissolves more and more as the rock heats up, possibly far more than current planet models assume.
- **Why it matters**: If helium dissolves into magma oceans, the atmosphere's hydrogen-to-helium ratio could change over a planet's life even without gas escaping to space, which could leave observable signs. The text itself is a simulation study with proposed implications; it does not test these against observations, so the link to real planets remains a hypothesis.
- **Background needed**: - Sub-Neptunes and super-Earths: planets a few times Earth's size or somewhat larger, with thick gas envelopes over a rocky or molten interior.
- Magma ocean: a layer of molten silicate rock at the top of the planet's interior, in contact with the gas above.
- Miscibility: whether two substances mix into one uniform phase. A miscibility gap means they separate into two phases under some conditions.
- Solubility: how much of a gas can dissolve into a liquid.
- Two-phase coexistence simulation: a computer model that places two phases side by side and checks which way they mix or separate.
- Machine-learning inter-atomic potential: a fast, learned stand-in for quantum calculations of how atoms push and pull on each other, trained on density functional theory (a standard quantum-chemistry method).
- Enthalpy and entropy: enthalpy is roughly the energy cost of a process including pressure effects; entropy measures disorder. Heating favors mixing because it raises entropy.
- Exsolution: gas coming out of a melt as it cools, like bubbles forming in a cooling soda.
- Noble gas: an unreactive element such as helium, which normally does not form chemical bonds. · level: research-level

<details><summary>Original abstract</summary>

Sub-Neptunes and super-Earths are thought to form with primordial hydrogen-helium envelopes above silicate magma oceans. Helium, about a quarter of such an envelope's mass, is usually treated as weakly soluble, yet its solubility is known only far below the temperatures of their mantle-envelope boundaries. We perform two-phase coexistence simulations of fluid helium and silicate melt across 2000-10,000 K and 0.1-140 GPa, using a machine-learning inter-atomic potential trained on r$^2$SCAN density functional theory. Although helium is a noble gas, we find that it becomes completely miscible with the melt at high temperature, and compression can restore phase separation. The fitted pressure at which a miscibility gap opens rises from approximately 2 GPa at 7,000 K to 40 GPa at 10,000 K, opposite to the reported pressure dependence of hydrogen-silicate miscibility. Below this miscibility temperature, helium dissolves at a cost in enthalpy that entropy overcomes with heating, so its solubility rises steeply and, even at 6000 K, reaches up to an order of magnitude more than planetary evolution models assume today. The mantle-envelope boundaries of young planets may start in the one-phase regime, so magma oceans could dissolve helium without a thermodynamic limit. Both hydrogen and helium may then be completely miscible with magma oceans. If so, helium might exsolve first and hydrogen later as a planet cools. Even without atmospheric loss, this may cause the atmosphere's hydrogen-to-helium ratio to first fall and then rise over time. The abundance of chemically inert helium may thus have observable imprints of such atmosphere-interior interactions.

</details>

### [Exploring Ketohydroperoxide Reactions with a Hessian-Aware Reactive Potential](https://arxiv.org/abs/2612.11393)
*Bowen Li, Xinyu Lu, Sixuan Mi et al.* · `physics.chem-ph` · arXiv:2612.11393v1 · relevance 0.10

- **In one sentence**: A machine-learned reactive potential trained on reference curvature (Hessians) is used to screen 349 reaction pathways of 3-hydroperoxypropanal, identifying 291 saddle points, many previously uncatalogued, and examining how noncovalent hydroperoxy interactions and parallel pathways shape barriers and kinetics at 800 K.
- **In plain words**: This paper looks at how a fuel-related molecule, 3-hydroperoxypropanal, can break apart and rearrange through many possible chemical routes. The authors built a faster computer model, called HARP, that estimates how energy changes around each reaction step, so they could search far more possible routes than expensive quantum calculations would allow. They report finding many routes that were not catalogued before, some with lower energy hurdles than previously reported, and show that the lowest hurdle does not always decide which reaction runs fastest.
- **Why it matters**: Mapping reaction routes for oxygen-containing fuel molecules is relevant to combustion chemistry, and the text suggests that counting parallel routes and their free energies can change kinetic predictions. The text does not establish how far these specific results transfer to other molecules or to real engines.
- **Background needed**: - A reaction pathway is a sequence of molecular rearrangements from reactant to product.
- A transition state (saddle point) is the highest-energy point along a pathway; its height is the energy barrier that controls how fast a reaction runs.
- DFT (density functional theory) and CCSD(T) are quantum-chemistry methods of different cost and accuracy; CCSD(T) is generally considered more accurate but far more expensive.
- A Hessian is the matrix of how forces change with position; it describes the curvature of the energy landscape and is needed to locate and characterize transition states.
- A reactive potential is a fast, approximate energy model that can simulate bond breaking and forming.
- Thermal free energy includes entropy and temperature effects, so it can differ from the raw energy barrier.
- Hydroperoxy groups (–OOH) are the reactive functional groups studied here; noncovalent interactions are weak attractions such as hydrogen bonds. · level: research-level

<details><summary>Original abstract</summary>

Exhaustive pathway searches across competing mechanisms and conformations require extensive density functional theory (DFT) force and Hessian calculations. Trained on reference curvature, our Hessian-aware reactive potential (HARP) computes $\sim$0.1 s analytic Hessians and screens candidates in one-twentieth of DFT validation time. For 3-hydroperoxypropanal, HARP cuts transition state Hessian error from 8.30 to 2.64 kcal mol$^{-1}$ $\text{\AA}^{-2}$ over force training, converges DFT guesses in a median of five steps, and with three search algorithms and singlet DFT maps 349 pathways across 73 families. The 291 saddle points include 80 uncatalogued structures, lowering reported barriers up to 16.7 kcal mol$^{-1}$, and directly reach 17 multistep YARP products. Noncovalent hydroperoxy interactions govern the lowest barriers. In decarbonylation, lone pair assistance favors direct aldehydic hydrogen transfer over covalent relay by 6-8 kcal mol$^{-1}$ across DFT and CCSD(T), an advantage erased by rotating the group via lost interfragment interaction rather than intrafragment reorganization. In epoxidation, an intact hydroperoxy group undercuts the reported barrier by 5.1 kcal mol$^{-1}$ through intramolecular hydrogen bonding. At 800 K, minimum barriers mispredict kinetics, as parallel saddle points boost rates up to 5.25-fold and thermal free energies override the lowest barrier in 15 of 47 families with multiple saddle points.

</details>

## Materials science

### [Low-Temperature Synthesis of Graphene-Confined Two-Dimensional Metal Iodides](https://arxiv.org/abs/2612.09210)
*Viera Sk\'akalov\'a, Thuy An Bui, Peter Kotrusz et al.* · `cond-mat.mtrl-sci` · arXiv:2612.09210v1 · relevance 0.12

- **In one sentence**: The paper reports SinGO, a low-temperature wet-chemistry method that grows eight kinds of 2D metal iodides (mono-, di-, and triiodides) sandwiched between graphene layers while graphene oxide is reduced, characterized by atomic-resolution STEM, EELS, and XAS.
- **In plain words**: Many two-dimensional materials that theory predicts are hard to make, because the usual methods (peeling layers off bulk crystals or growing them on surfaces at high heat) don't work for them. This paper describes a gentler route: metal salts are reduced inside graphene oxide, so thin metal iodide layers form directly between graphene sheets and are protected by them. The authors made eight such compounds and used microscopy and X-ray techniques to determine their structures and chemistry.
- **Why it matters**: It offers a simpler, lower-temperature way to access 2D compounds that are otherwise difficult to prepare, and the encapsulation by graphene may help protect them. The text does not show specific applications or performance results, so the practical value remains to be tested.
- **Background needed**: - Two-dimensional (2D) materials: crystals only a few atoms thick, with properties different from their bulk forms.
- Graphene: a single-atom-thick carbon sheet; graphene oxide is a chemically modified form that can be reduced back toward graphene.
- Metal iodides: compounds of a metal with iodine; "mono-, di-, triiodide" refers to one, two, or three iodine atoms per metal atom.
- Exfoliation vs. epitaxial growth: peeling layers from a bulk crystal vs. growing a crystal layer on a matching surface.
- Scanning transmission electron microscopy (STEM): imaging that can resolve individual atoms.
- EELS and XAS: techniques that identify which elements are present and their chemical state, using electron energy loss and X-ray absorption. · level: research-level

<details><summary>Original abstract</summary>

Two-dimensional (2D) materials are commonly obtained by exfoliation or epitaxial growth, leaving many theoretically predicted compounds difficult to access experimentally. Here, we demonstrate synthesis in graphene oxide (SinGO), a low-temperature wet-chemical approach that produces 2D metal iodides directly between graphene layers during the reduction of graphene oxide. By varying the metal salt precursor, we synthesize eight graphene-confined metal iodides comprising monoiodides, diiodides, and triiodides. Atomic-resolution scanning transmission electron microscopy establishes their distinct crystal structures, complemented by electron energy-loss spectroscopy and X-ray absorption spectroscopy for chemical characterization. By combining material synthesis and encapsulation in a single process, SinGO provides a versatile route to graphene-confined 2D metal iodides, with potential applicability to other material systems.

</details>

### [Correlated Excited States of Solid-State Spin Defects from Quantum Defect Embedding Theory with a Semistochastic Heat-Bath Configuration Interaction Solver](https://arxiv.org/abs/2612.10118)
*Shimin Zhang, Dong-Rong Wu, Haejung Koh et al.* · `cond-mat.str-el` · arXiv:2612.10118v1 · relevance 0.11

- **In one sentence**: This paper applies semistochastic heat-bath configuration interaction (SHCI) as the impurity solver in quantum defect embedding theory (QDET) to compute excited states of the NV⁻ and SiV⁰ spin defects in diamond, and compares active-space construction strategies.
- **In plain words**: The paper is about predicting the energy levels of tiny defects in diamond, such as missing or swapped atoms, that can act as quantum bits. The authors use a more accurate calculation method for the part of the problem near the defect and test how to choose which electrons and orbitals to include. They report that one simple selection scheme can settle on a wrong energy value, while two other schemes reach the correct one.
- **Why it matters**: Solid-state spin defects are candidates for quantum sensing and quantum information hardware, so reliable first-principles energy predictions matter for interpreting measurements. The work is a methods study on NV⁻ and SiV⁰ in diamond, and its broader relevance to other defects is not established in the text.
- **Background needed**: - Spin defect: an atomic-scale imperfection in a crystal whose electron spin can be read and controlled, e.g., the nitrogen-vacancy (NV) center in diamond.
- Excited state: a higher energy configuration of the defect's electrons; light absorption and emission correspond to transitions between states.
- Zero-phonon line (ZPL): the sharp optical emission or absorption energy with no lattice vibration involved; a key spectroscopic fingerprint.
- Electron correlation: the way electrons avoid and influence each other, which simple models handle poorly.
- Embedding: treating a small region (the defect) with an accurate method while the surrounding crystal is handled with a cheaper approximation (here, GW, a standard many-body approach for screening in solids).
- Active space: the subset of orbitals and electrons treated accurately; its size and choice strongly affect results.
- Configuration interaction (CI): a method that expands the wavefunction in many electron configurations; "full CI" is exact within a basis, and SHCI is an efficient approximation to it.
- Jahn-Teller distortion: a geometric change of a molecule or defect that lowers its symmetry and energy in certain electronic states. · level: research-level

<details><summary>Original abstract</summary>

Predicting excited states of solid-state spin defects from first principles requires balancing strong local electron correlation with the dynamical dielectric screening of the host crystal, a major challenge for electronic-structure methods. Quantum defect embedding theory (QDET) addresses this by combining correlated wavefunction methods on a defect-centered active space with a GW description of the host crystal, but the systematic convergence of QDET excited states with respect to active-space construction has remained challenging due to its computational cost. We employ semistochastic heat-bath configuration interaction (SHCI) as an efficient impurity solver for QDET, achieving near-full configuration interaction accuracy for active spaces far larger than previously accessible. This enables a systematic comparison of construction strategies beyond conventional energy-based criteria, complemented by wavefunction overlap as a diagnostic for state correspondence and many-body wavefunction convergence. Using the NV$^{-}$ and SiV$^{0}$ centers in diamond as testbeds, we find that within the range of finite active-space sizes tested, localization-only schemes can converge to an incorrect excitation-energy limit by omitting energetically relevant valence bands. Energy-window-based and hierarchical localization-valence-band strategies both recover the correct limit, but the hierarchical scheme yields a cleaner separation between defect-localized and delocalized host states and provides a physically motivated criterion for choosing the localization truncation point. Finally, by incorporating Jahn-Teller distortion of the $^{3}E_u$ excited state, we compare absorption- and emission-based estimates of the zero-phonon line and our SHCI-QDET results are consistent with its assignment to the $^{3}E_u \to {}^{3}A_{2g}$ transition.

</details>

## Soft matter and polymers

### [A Subcritical Flow Instability in Planar Extension of Polymer Melts](https://arxiv.org/abs/2612.08473)
*Charles T. Drucker, Oceana Alessandro, Joseph D. Peterson* · `cond-mat.soft` · arXiv:2612.08473v1 · relevance 0.11

- **In one sentence**: Calculations with the Rolie-Poly model predict that 2D planar extensional flows of monodisperse entangled polymer melts are linearly stable yet can undergo a subcritical instability at large perturbations, relieved by alternating shear along transient microscopic slip planes.
- **In plain words**: This paper looks at how molten plastic-like materials (polymer melts) behave when they are stretched in two directions at once. The authors used a computer model of the melt to predict the flow. They report that small disturbances fade away, but sufficiently large disturbances in fast, strongly entangled flows can set off an instability, and the flow then stretches the material by shearing back and forth along disordered slip planes that form and vanish as the flow proceeds.
- **Why it matters**: Stretching flows of polymer melts matter for processing plastics, where unexpected instabilities can ruin product quality. The text is a modelling study only, so its predictions would need experimental checking, and the text does not say how directly it applies to real processing.
- **Background needed**: - Polymer melt: a plastic heated until it flows, made of very long molecular chains.
- Entangled: the long chains tangle with one another, making the melt act like a thick, elastic-ish fluid.
- Planar extension: stretching a material along two axes while holding the third fixed.
- Linear stability: whether tiny disturbances grow or decay; here they decay overall, though they can temporarily grow.
- Subcritical instability: a flow can be disturbed into an unstable state by a large enough push even though small pushes do not destabilise it.
- Rolie-Poly: a named constitutive model, i.e. a set of equations describing how entangled melts deform and store stress.
- Monodisperse: all chains in the melt have the same length.
- Slip planes: thin layers along which the material shears, here formed and destroyed by the flow itself. · level: research-level

<details><summary>Original abstract</summary>

We present predictions for 2D planar extensional flows of monodisperse entangled polymer melts based on calculations of the Rolie-Poly model. Linear asymptotic stability is guaranteed in all cases, but transient amplification of small perturbations can be significant. For sufficiently large perturbations in fast and entangled flows, nonlinear interactions trigger a subcritical instability. The unstable flow achieves planar extension via shearing in alternating directions along disordered microscopic (stress diffusion length) slip planes that are transiently created and destroyed by the flow.

</details>

### [Coordination-locked entanglement for wave attenuation and impact resistance](https://arxiv.org/abs/2612.11429)
*Yuchen Lu, Yimou Fu, Jiahao Wang et al.* · `cond-mat.soft` · arXiv:2612.11429v1 · relevance 0.09

- **In one sentence**: A hydrogel whose polymer entanglements are locked in place by a high density of coordination bonds shows pseudoelastic behavior, broadband mechanical damping (tan δ above 0.5 from 10^1 to 10^13 Hz, peaking above 3), and resistance to penetration under drop-weight and projectile impacts.
- **In plain words**: This paper describes a soft, water-rich gel designed to absorb shocks and vibrations without tearing or permanently deforming. The authors tie the long polymer chains together at many points with reversible chemical bonds, which keeps the chains from sliding past each other. They report that the gel absorbs energy across a very wide range of vibration frequencies, resists being punctured by impacts, and springs back into shape after being deformed.
- **Why it matters**: Materials that dampen waves over a broad range of frequencies while staying intact under repeated hits are relevant to protective gear and impact-absorbing devices. The text gives measured damping values and impact tests, but it does not show how the gel performs in real protective equipment, so its practical use remains open.
- **Background needed**: - Hydrogel: a soft material made of a polymer network swollen with water.
- Polymer entanglement: long chains that loop through one another, acting like temporary knots that resist flow.
- Coordination bond: a reversible bond between a metal ion and a ligand, which can break and reform.
- Loss factor (tan δ): the ratio of energy lost as heat to energy stored elastically in a material under oscillation; higher means more damping.
- Pseudoelasticity: a material that deforms a lot but returns to its original shape after unloading, without permanent yielding.
- Drop-weight and projectile tests: standard ways to measure how a material resists penetration under sudden impact. · level: intermediate

<details><summary>Original abstract</summary>

Impact protection requires soft materials that attenuate mechanical waves over a broad frequency range while maintaining protective performance under localized and repeated loading. In polymer networks, the molecular motions that dissipate energy can promote irreversible deformation and cyclic degradation, whereas constraints that preserve network integrity often limit these motions. Reconciling broadband dissipation with mechanical resilience remains a central challenge. Here we demonstrate that locking polymer-chain entanglements with a high density of coordination bonds fundamentally reshapes this trade-off. Dense coordination bonds confine entangled chains, restrict solvent mobility and amplify interchain friction. Locked entanglements suppress irreversible flow and chain pull-out, delocalize stress and enable recoil upon unloading. The resulting pseudoelastic hydrogel eliminates plastic yielding while exhibiting enhanced dynamic energy dissipation. Its loss factor, $\tan\delta$, remains above 0.5 from $10^{1}$ to $10^{13}$ Hz and reaches a maximum value exceeding 3. It combines broadband damping with resistance to penetration under both drop-weight and high-velocity projectile impacts. The hydrogel is also highly resilient, showing substantial shape recovery after deformation and retaining nearly unchanged protective performance during repeated impacts. This work opens a new avenue for designing high-performance soft materials for impact protection.

</details>

## AI for chemistry and materials

### [Ensemble-IF: Ensemble-IF: Towards Protein Design for Target Conformational Populations](https://arxiv.org/abs/2612.08313)
*Patrick Soga, Camille L. Bilodeau, Jundong Li* · `cs.LG` · arXiv:2612.08313v1 · relevance 0.24

- **In one sentence**: Ensemble-IF pairs pretrained inverse folding models with machine-learned conformational ensemble generation to design protein sequences that target specific equilibrium populations of conformational states, validated by molecular dynamics on events from reference trajectories.
- **In plain words**: The paper looks at how to design a protein's building blocks (its amino acid sequence) so that the protein spends a chosen share of its time in each of several shapes, not just so that it can take those shapes at all. The authors propose a pipeline called Ensemble-IF that scores candidate sequences across many sampled shapes and suggests mutations that push the balance between shapes in a desired direction. They report that, in computer simulations, the designs cut the average error in hitting the target balance by over 90% compared with baselines while keeping the protein's structure intact.
- **Why it matters**: Protein function often depends on how much time a protein spends in each shape, which matters for designs such as antibodies and GPCR-targeting molecules, so controlling populations rather than just accessible states could be useful. The evidence here is computational only (molecular dynamics simulations, not wet-lab experiments), so its practical value is not yet established.
- **Background needed**: - Protein sequence: the chain of amino acids that a protein is built from; mutations change single positions in this chain.
- Conformation: a particular 3D shape a protein can adopt; proteins are flexible and shift between shapes.
- Equilibrium population: the fraction of time a protein spends in each shape at steady state.
- Inverse folding: computational methods that, given a target 3D structure, propose sequences likely to fold into it.
- Molecular dynamics (MD) simulation: computer simulation of how atoms move over time, used here to check designs.
- Ensemble generation: machine learning that produces many plausible shapes a protein can take.
- GPCR (G protein-coupled receptor): a membrane protein family that many drugs target. · level: research-level
- Matched keywords: molecular, protein

<details><summary>Original abstract</summary>

Designing amino acid sequences that adopt one or more target conformations is an important problem in protein engineering, with applications in antibody and GPCR design. However, many use cases require controlling not only which conformational states are accessible, but also their equilibrium populations, a property that existing inverse folding-based design methods leave unconstrained. In this work, we introduce Ensemble-IF, an inverse folding-based pipeline for designing protein sequences that exhibit target equilibrium populations. Ensemble-IF combines pretrained inverse folding models with machine-learned conformational ensemble generation, scoring sequence-structure compatibility across sampled conformations to identify mutations that directionally reshape the conformational landscape. We validate designs with molecular dynamics simulations on events defined from reference trajectories, achieving an over 90% reduction in mean target-band distance error relative to baselines while maintaining structural integrity.

</details>

### [Ensemble-dependent interfacial capacitance of Pt(111) from fixed-charge atomistic simulations](https://arxiv.org/abs/2612.10576)
*Nicolas G. H\"ormann (Fritz-Haber-Institut der Max-Planck-Gesellschaft, Berlin, Germany) et al.* · `cond-mat.mtrl-sci` · arXiv:2612.10576v1 · relevance 0.23

- **In one sentence**: Using fixed-charge molecular dynamics with a machine-learned potential for a Pt(111)-water interface, the authors show that constant-charge inverse capacitance can be negative while the constant-potential capacitance is a positive peak near 48 µF/cm², and that the two are thermodynamically consistent because of a nonconvex excess free energy and bimodal charge distribution.
- **In plain words**: This paper looks at how a metal electrode in water stores electric charge when a voltage is applied. The researchers ran computer simulations in which the electrode charge was fixed, then combined those runs to estimate the response at fixed voltage. They found that the two standard ways of measuring this response seem to disagree, with one giving negative values, yet both can be consistent with thermodynamics.
- **Why it matters**: Capacitance at electrode-water interfaces matters for batteries, fuel cells and electrochemical catalysis, so getting it right in simulations matters. The text suggests that simply inverting a fixed-charge result may not give the constant-voltage capacitance for the finite simulation cells usually used, which is a useful caution for this field; its wider impact beyond this system is not established in the text.
- **Background needed**: - Differential capacitance: how much charge an electrode stores per unit change in voltage, here in microfarads per square centimetre.
- Constant-charge vs constant-potential ensembles: simulations that fix the electrode charge versus fix the voltage.
- Inverse capacitance: the change in voltage per unit charge; in principle the reciprocal of capacitance.
- Free energy reweighting: a statistical method that reuses simulation data from one set of conditions to estimate another.
- Machine-learned interatomic potential: a fast learned model of atomic forces, used here in place of expensive quantum calculations.
- Nonconvex free energy and bimodal distribution: the system can sit in two preferred charge states, which breaks simple reciprocal relations. · level: research-level
- Matched keywords: molecular, interatomic potential

<details><summary>Original abstract</summary>

The differential capacitance describes how an electrode's mean charge responds to the applied potential. Fixed-charge atomistic simulations naturally determine the differential inverse capacitance, the change in mean electrode potential with charge. Here, we obtain both responses for a single Pt(111)-water interface from fixed-charge molecular dynamics simulations, using a RAZOR machine-learned interatomic potential. From the same simulation data, we combine information across imposed charge states via free energy reweighting techniques and use the analytical relation between constant-charge and constant-potential partition functions to obtain both responses with the necessary statistical precision. From this analysis, we find negative constant-charge inverse capacitances as opposed to a broad, positive constant-potential capacitance peak of approximately $48~\mu{\rm F\,cm^{-2}}$. As we show, these apparently conflicting responses remain thermodynamically consistent and are tightly connected with a nonconvex excess free energy and bimodal equilibrium charge distribution in the constant-potential ensemble. This comparison demonstrates that taking the reciprocal of the fixed-charge inverse capacitance does not need to yield the constant-potential capacitance, particularly for the finite simulation cells typically studied.

</details>

## Biochemistry

### [A mechanism of bacterial nickel import](https://www.biorxiv.org/content/10.64898/2026.12.04.770990v1)
*Mueller, S. L.; Wallis, C.; Pan, J. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.04.770990 v1 · relevance 0.10

- **In one sentence**: Cryo-EM and AlphaFold structures of the Proteus mirabilis Ynt Type I ABC nickel importer, including a 2.1 Å structure of its YntBCDE membrane complex, identify residues that bind nickel in the transmembrane region.
- **In plain words**: Bacteria need the metal nickel for several enzymes that help them grow, survive stress, and cause infection. This paper studies the molecular machine that pulls nickel into the bacterial cell, using the urinary-tract bacterium Proteus mirabilis as the model. The authors determined five protein structures, including a detailed 3D picture of the membrane part of the importer at 2.1 ångström resolution, and identified specific amino acids that hold nickel.
- **Why it matters**: The work offers a structural explanation of how nickel crosses the bacterial inner membrane, which the text describes as providing new insight into the transport mechanism. The text does not discuss applications, and any link to treatment or to other nickel transporters would be speculative beyond what is described.
- **Background needed**: - Metals such as nickel are needed in small amounts as cofactors, the non-protein parts that let enzymes work.
- Cell membranes block most molecules, so importers are needed to move nutrients or metals inside.
- ABC transporters are protein machines that use energy from ATP (the cell's fuel molecule) to move substances across membranes.
- Type I ABC importers here have a binding protein outside the membrane, two membrane-spanning parts, and two nucleotide-binding parts that power transport.
- Cryo-electron microscopy freezes molecules and images them to reveal their 3D shape; AlphaFold is an AI tool that predicts protein structures.
- An ångström is one ten-billionth of a metre; smaller values mean finer detail. · level: research-level

<details><summary>Original abstract</summary>

Nickel is an essential cofactor for the function of widely conserved bacterial enzyme families that drive metabolic and detoxifying processes required for virulence and fitness. In many bacteria, nickel transport across the inner membrane is mediated by Type I ATP-binding cassette (ABC) transporter systems. These systems are composed of five proteins: one periplasmic nickel binding protein, heterodimeric transmembrane domains and heterodimeric nucleotide binding domains. Here we present five experimentally determined structures of the Ynt nickel transport system from the uropathogen Proteus mirabilis, including a 2.1 [A] cryogenic electron microscopy structure of the YntBCDE transmembrane complex. These structures uncover key residues involved in nickel binding within the transmembrane region of nickel ABC transporters and together with AlphaFold modelling, provide new insights into the mechanism for nickel transport across the bacterial inner membrane.

</details>

### [Consistent Mesenteric Lymph Incretin Output Across Three Common Wild-Type Mouse Strains: Reference Values for GIP and GLP-1 Secretion](https://www.biorxiv.org/content/10.64898/2026.12.04.771209v1)
*Wills, R.; Drda, J.; Goslin, P. D. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.04.771209 v1 · relevance 0.05

- **In one sentence**: This paper measures lymphatic secretion of the incretin hormones GIP and GLP-1 after nutrient stimulation in three common wild-type mouse strains (C57BL/6J, 129X1/SvJ, FVB/N) using mesenteric lymph cannulation, aiming to provide baseline reference values.
- **In plain words**: The gut releases hormones that help the body handle a meal, and some of them travel through the intestinal lymph (a fluid-carrying vessel system) rather than the blood. Researchers collected this lymph from mice of three commonly used laboratory strains after feeding them nutrients, and measured how much of two hormones, GIP and GLP-1, was present. The text describes the goal as establishing baseline reference values so that scientists can choose a suitable mouse strain for future studies.
- **Why it matters**: Most incretin measurements have been made in blood, so data on the lymphatic route is comparatively scarce; the reference values may help researchers pick strains and compare results across studies. The provided text does not show how the findings bear on any specific disease or treatment.
- **Background needed**: - Incretins (GIP and GLP-1) are hormones released by gut cells after eating; they help control insulin and blood sugar after meals.
- The intestinal lymph is a fluid drainage system near the gut that carries some of these hormones before they reach the bloodstream.
- Mesenteric lymph cannulation is a surgical method in which a thin tube is placed in the lymph vessel draining the intestine so its fluid can be collected.
- Wild-type mouse strains are standard, genetically defined laboratory mice; different strains can differ in physiology, so the choice of strain can affect results.
- The abstract provided is brief; details such as sample sizes, statistics, and exact values are not in the supplied text. · level: research-level

<details><summary>Original abstract</summary>

The incretin hormones glucose-dependent insulinotropic polypeptide (GIP) and glucagon-like peptide-1 (GLP-1) are released from enteroendocrine K- and L-cells in response to nutrient ingestion, functioning as central regulators of postprandial metabolism. While the majority of incretin hormones are transported systemically via the bloodstream, a significant and highly concentrated amount is secreted directly into the intestinal lymph. Circulating incretin concentrations have been extensively studied in the blood, yet far less is known about their concentrations and secretion kinetics within the intestinal lymphatic compartment, where hormones are secreted directly from the gut prior to dilution, degradation, and hepatic extraction. Using the mesenteric lymph cannulation model, we quantified lymphatic GIP and GLP-1 secretion following nutrient stimulation in three commonly used wild-type mouse strains (C57BL/6J, 129X1/SvJ, and FVB/N). These data establish baseline reference values for lymphatic incretin secretion in commonly used strains and may support specific strain selection in studies of incretin biology and metabolic physiology.

</details>

## Pharmacology and drug discovery

### [Discovery of an in-vivo active VHL-recruiting STAT6 PROTAC degrader for the treatment of type 2 inflammatory diseas](https://www.biorxiv.org/content/10.64898/2026.12.05.771224v1)
*Zollman, D.; Rius, J.; Bach, J. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.05.771224 v1 · relevance 0.05

- **In one sentence**: The paper reports a VHL-recruiting PROTAC degrader of the transcription factor STAT6, built by optimizing a weak fragment-like binder from a screen into a cooperative ternary-complex molecule that degrades STAT6 in human cells and mice.
- **In plain words**: Many allergic and inflammatory conditions, such as eczema and asthma, are driven by a single internal control protein called STAT6. Current treatments mostly block signals upstream of it, usually by injection, and STAT6 has been hard to target with ordinary drugs. The authors found a weak binder for STAT6 in a previously unknown pocket, then used its crystal structures to build a molecule that tags STAT6 for destruction by the cell's own disposal machinery.
- **Why it matters**: Degrading STAT6 directly, rather than blocking its upstream signals, could offer an oral-style alternative to injected antibodies for type 2 inflammatory diseases, though the text reports only cell and mouse work and says nothing about clinical use. It also offers a general lesson: weak binders at unused sites can be developed into potent degraders by tuning the three-part complex.
- **Background needed**: - STAT6 is a transcription factor: a protein that switches on genes in response to signals such as IL-4 and IL-13, which drive allergy-type inflammation.
- Type 2 inflammatory diseases include atopic dermatitis (eczema) and asthma.
- PROTAC (proteolysis-targeting chimera): a bifunctional molecule with one end binding the target protein and the other recruiting an E3 ubiquitin ligase, here VHL, so the target is tagged for breakdown by the cell's proteasome.
- Ternary complex: the three-part assembly of target, degrader and ligase; its stability strongly affects degradation.
- Co-crystal structure: an X-ray structure of a small molecule bound to its protein, used to guide design.
- Nanomolar concentration: a very low dose range, roughly billionths of a mole per litre. · level: research-level

<details><summary>Original abstract</summary>

Hundreds of millions of people live with allergic and inflammatory diseases, including atopic dermatitis and asthma, that converge on one intracellular master switch: the transcription factor STAT6. Antibodies blocking the signals feeding this switch must be injected, and STAT6 itself has resisted conventional drugs. Screening for compounds binding anywhere on STAT6, we found a weak one binding in a previously unknown pocket. Guided by co-crystal structures, we converted it into a cooperative bifunctional molecule that recruits the ubiquitin ligase VHL to STAT6 and enhanced the affinity and lifetime of the three-component complex to drive STAT6 degradation. The resulting molecule selectively eliminates STAT6 at nanomolar concentrations in human cells, silences the inflammatory programme it controls, and depletes it in mice after a single dose. Our work illustrates how weak binders at unexploited sites can seed potent degraders by optimizing the ternary complex.

</details>

## Computational and systems biology

### [Improved global accuracy in RNA structure prediction with Nucleo](https://www.biorxiv.org/content/10.64898/2026.12.07.771142v1)
*Joshi, C. K.; Porebski, P. J.; Lee, Y. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.07.771142 v1 · relevance 0.18

- **In one sentence**: Nucleo is an RNA co-folding model built on AlphaFold 3 and Protenix, with RNA-specific alignments, template and constraint modules, self-distillation from over 800,000 predicted structures, and an agentic workflow that curates inputs and selects predictions, reported to improve global RNA structure accuracy on a 60-structure benchmark and in CASP17.</one_liner>
<parameter name="plain">The paper describes a computer program that predicts the three-dimensional shape of RNA molecules, which are chains of genetic letters that fold into complex shapes that determine what they do in cells. The authors adapted a protein-folding AI to RNA, added tools for using known templates and chemical probing data, and trained it on many predicted structures to make up for the small number of experimentally solved RNA shapes. They report that it outperforms AlphaFold 3 and Protenix on their benchmark and ranked first by the Z-score measure in the blind CASP17 competition.</plain>
<why>Predicting RNA shape is much harder than predicting protein shape, so better global accuracy could matter for biologists studying RNA and for designing RNA molecules, where a reliable predictor can help rank candidate designs. The text does not establish how far these gains translate to routine lab use, and the results are the authors' own benchmark and competition claims.</why>
<background>
- RNA is a single-stranded molecule whose folded 3D shape governs its function, as proteins' shapes do.
- AlphaFold 3 is a DeepMind-style deep learning model that predicts structures of biomolecular complexes; Protenix is an open-weights reproduction of it.
- The PDB (Protein Data Bank) is the public archive of experimentally solved structures; RNA entries are scarce compared with proteins.
- Self-distillation means training a model partly on its own predictions to enlarge the training set.
- Templates are known related structures used as hints; contact constraints are specified pairs of positions expected to be close.
- CASP is a biennial blind contest for structure prediction; the Z-score is one of its ranking measures.
- RibonanzaNet is another RNA deep learning model used as a comparison; ribozymes are catalytic RNAs, and pseudoknots are a particular RNA fold.
- "Zero-shot" means the model is applied without task-specific retraining.
</background>
<difficulty>research-level</difficulty>

<details><summary>Original abstract</summary>

Accurately predicting the three-dimensional structure of RNA molecules remains a grand challenge despite the parallel deep learning revolution in protein structure prediction. Here we present Nucleo, a co-folding model for RNA and its complexes that builds on AlphaFold 3 and its open-weights reproduction Protenix, with design decisions tailored to RNA: RNA-specific sequence alignments and templates, new modules for conditioning on 3D templates, contact constraints and chemical reactivity, and self-distillation from over 800,000 predicted RNA structures, which expand scarce PDB training data nearly 150-fold. Nucleo substantially improves global accuracy over AlphaFold 3 and Protenix on a benchmark of 60 challenging RNA structures. Performance is boosted by an Agentic Folding workflow in which an AI agent researches the literature on a target, curates Nucleo's inputs and selects among its predictions. In the blind CASP17 assessment, Nucleo ranked first among all groups by CASP's Z-score method. In prospective tests on zero-shot ranking designed RNA pseudoknots and polymerase ribozymes, Nucleo exceeds RibonanzaNet and Protenix at identifying top designs. Together, these results bring the global accuracy of automated RNA structure prediction to a level where it may serve as a useful tool for non-expert biologists and as an oracle for RNA design.

</details>

### [Network toxicology identifies candidate diagnostic genes and C5AR1-linked myeloid remodeling in aromatic amine-related NSCLC](https://www.biorxiv.org/content/10.64898/2026.12.04.771515v1)
*Cai, H.; Chen, P.; Tao, L. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.04.771515 v1 · relevance 0.11

- **In one sentence**: A computational network-toxicology study that links three aromatic amines to NSCLC through candidate target genes, prioritizing C5AR1 as a myeloid-cell-associated gene with possible ties to the tumor immune environment.
- **In plain words**: This paper looks at whether chemicals called aromatic amines, which are known to cause cancer, are connected to non-small cell lung cancer at the level of genes. The authors combined existing data on the genes these chemicals target with lung cancer gene activity data, then used machine learning and single-cell data to narrow things down. They report one gene, C5AR1, that appears mainly in immune cells called myeloid cells and may relate to how those cells behave in tumors.
- **Why it matters**: Understanding how cancer-causing chemical exposures connect to specific genes and immune cells could eventually guide diagnosis or exposure-based studies. However, the findings are predictions from computer analyses and simulations, not tested in experiments or patient outcomes, so they should be treated as hypotheses only.
- **Background needed**: - Aromatic amines: a family of chemicals, some established carcinogens, found in certain industrial settings and tobacco smoke.
- Non-small cell lung cancer (NSCLC): the most common type of lung cancer.
- Network toxicology: predicting how chemicals affect the body by mapping their likely protein or gene targets onto disease networks.
- Differential expression and co-expression: comparing how strongly genes are active in tumor versus normal tissue, and which genes rise and fall together.
- Machine learning: algorithms that rank which genes best distinguish cases, here used to prioritize candidates.
- Single-cell sequencing: measuring gene activity in individual cells to see which cell types express a gene.
- Myeloid cells: a family of immune cells that includes macrophages and related cells.
- Pseudotime: a computational method that orders cells along a inferred path of change, not actual elapsed time.
- Molecular simulation: computer modeling of how small molecules might physically bind a protein; suggestive, not proof of binding. · level: research-level

<details><summary>Original abstract</summary>

Background Aromatic amines are established carcinogens, but their potential molecular associations with non-small cell lung cancer (NSCLC) remain poorly understood. Methods: Candidate targets of three aromatic amines were integrated with NSCLC transcriptomic signatures using differential expression and co-expression analyses. Machine learning, immune infiltration analysis, single-cell sequencing, and molecular simulations were employed to identify candidate genes and investigate their biological relevance. Results: Among 297 aromatic amine-related targets, 142 overlapped with NSCLC-associated genes. Machine learning prioritized nine candidate genes, with C5AR1 showing substantial predictive contribution and predominant expression in myeloid cells. C5AR1-positive myeloid cells exhibited distinct predicted intercellular communication patterns involving inflammatory and antigen-presentation pathways. Pseudotime analysis suggested declining C5AR1 expression during inferred macrophage state transitions, while molecular simulations indicated potential interactions between selected aromatic amines and C5AR1. Conclusions: This integrative study identifies C5AR1-associated myeloid remodeling as a potential molecular link between aromatic amine-related signatures and the NSCLC immune microenvironment, providing a framework for future exposure-stratified studies and experimental validation.

</details>

## Neuroscience

### [Accelerating neuron reconstruction toward whole-brain light-microscopy connectomics](https://www.biorxiv.org/content/10.64898/2026.12.03.771193v1)
*Wadduwage, D. N.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.03.771193 v1 · relevance 0.11

- **In one sentence**: The paper speeds up flood-filling networks (FFNs), a neuron-tracing method, for light-microscopy connectomics on the public LICONN expansion-microscopy dataset, reporting accuracy alongside speed for each change.
- **In plain words**: Researchers want to map the wiring of whole brains using ordinary microscopes on specially expanded tissue, but tracing each neuron's branches by computer is very slow. This paper tested several ways to make the tracing software faster and checked how much accuracy each change cost. The main result is that running most of the network at lower numerical precision, with a full-precision final output, sped up the original method nearly fivefold with only small accuracy losses.
- **Why it matters**: Tracing is the expensive step in building wiring diagrams of brains, and the authors estimate that their faster version would cut the cost of tracing a whole mouse brain from about 21,000 to about 4,400 GPU-years. The text presents this as groundwork for future faster tracers rather than a finished whole-brain map.
- **Background needed**: - Connectomics: mapping the neurons and the connections between them in a brain.
- Expansion light microscopy: physically swelling tissue so fine wiring becomes visible on a standard microscope, instead of needing an electron microscope.
- Neuron reconstruction / tracing: software that follows a neuron's branches through a 3D image to recover its shape.
- Flood-filling network (FFN): a deep-learning method that grows a neuron's outline step by step from a seed point.
- GPU-years: the time one graphics processing unit would take to do the job; a common measure of computing cost.
- Precision: how many bits a computer uses to store each number; 16-bit (half) is cheaper and faster than 32-bit (full).
- Distillation: training a smaller network to imitate a larger one.
- Segmentation: labelling which pixels or voxels belong to which object. · level: research-level

<details><summary>Original abstract</summary>

Expansion light microscopy resolves neural wiring on standard optical microscopes, but reconstructing neurons remains expensive. With the flood-filling networks (FFNs) currently demonstrated for light-microscopy-based connectomics (LICONN), it would take over 20,000 GPU-years to trace a whole mouse brain. To address this, we successively accelerated FFN tracing while measuring the accuracy at each modification on the public LICONN dataset. We tested lower-precision FFNs, smaller networks distilled from the original FFN, and a new encoder-decoder FFN architecture that reduces repeated processing. We also fine-tuned a state-of-the-art dense generalist segmentation model originally trained on electron-microscopy datasets. Our results suggest that careful engineering of mixed-precision layers can accelerate the original LICONN-FFN architecture with minimal accuracy penalties. We demonstrate one such "fast FFN" with 16-bit half-precision layers followed by a 32-bit full-precision output head that accelerated the original FFN nearly 5x. We also show that further architectural changes to speed up FFNs come with accuracy penalties, while fine-tuned dense segmentation remains suboptimal compared to most accelerated FFN variants. Scaled to a whole mouse brain, our fast FFN variant would bring the tracing of large objects from about 21,000 to about 4,400 GPU-years, setting the foundation to build faster neural tracers toward whole-brain light-microscopy connectomics in the future.

</details>

### [RodeOFlow: integrated behavioural tracking of face and body in head-fixed rodents using optical flow](https://www.biorxiv.org/content/10.64898/2026.12.04.770214v1)
*Bui, L. Q.; Faust, J.; Sunil, A. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.04.770214 v1 · relevance 0.11

- **In one sentence**: RodeOFlow is an open-source Python toolbox that combines pretrained deep learning keypoint models with region-specific dense optical flow to quantify pupil, eye, whisker, respiration and gait behaviour in head-fixed rodents.
- **In plain words**: Neuroscientists often record brain activity while mice are held still with their heads fixed, and the small movements of the face and body can shape those recordings. This paper presents a free software toolbox that automatically measures pupil size, blinks, whisking, breathing-related facial motion and walking pattern from video. The authors report using it to detect walking problems in a mouse model of Huntington's disease and to link whisking to activity in the thalamus, a brain relay region.
- **Why it matters**: Accurate, automatic tracking of face and body movement matters because these movements can be confounded with neural signals, and the paper suggests the toolbox could make such measurements more consistent across labs. The text does not give comparisons against other tools or quantitative accuracy figures, so how much it improves on existing methods cannot be judged from this summary alone.
- **Background needed**: - Head-fixed rodent: a mouse or rat whose head is clamped in place, often so it can run on a treadmill during brain recordings.
- Optical flow: a computer-vision method that estimates how pixels move between video frames, giving a motion signal across an image region.
- Dense optical flow vs. keypoints: keypoints track a few marked points (such as an eye corner); dense flow measures motion at every pixel in a region.
- Pretrained deep learning model: a neural network already trained on other data, used here to locate body features without training from scratch.
- Whisking and whisking phase: rhythmic back-and-forth movement of the whiskers, and where the animal is within that cycle.
- Gait: the pattern of limb movement during walking, including stride length and timing.
- Thalamus: a brain region that relays sensory and motor signals to the cortex. · level: intermediate

<details><summary>Original abstract</summary>

Orofacial movements and locomotion are closely linked to neural population activity, making their precise measurement essential for interpreting neural signals. Yet integrated tools for resolving their rapid dynamics and coordination across behavioural states remain limited. We present RodeOFlow, an open-source Python toolbox combining pretrained deep learning models with region-specific dense optical flow for automated, high-resolution behavioural quantification in head-fixed rodents. RodeOFlow measures pupil size, eye movements and blinks, quantifies whisking, estimates respiration from associated facial movements, and extracts gait parameters across locomotor speeds. We demonstrate its utility by detecting locomotor deficits in a mouse model of Huntington's disease and by relating whisking phase to thalamic activity in independent datasets. Simultaneous measurements reveal locomotor state-dependent coupling between whisking, respiration and stride. By integrating sparse keypoints with distributed motion signals, RodeOFlow provides a scalable, reproducible framework for quantifying coordinated behaviour across face and body and for interpreting neural population activity.

</details>

## Genetics and genomics

### [A genome-scale siRNA perturbation atlas mapped by HiMAP-seq](https://www.biorxiv.org/content/10.64898/2026.12.07.771289v1)
*Wang, Y.; Zhang, X.; Luo, Y. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.07.771289 v1 · relevance 0.09

- **In one sentence**: The authors build HiGPA, a large arrayed siRNA knockdown atlas profiled with bulk transcriptomics across 9,286 gene knockdowns, and use it to map gene regulatory networks, test specific regulators, and benchmark AI virtual cell models.
- **In plain words**: Cells can be studied by switching off one gene at a time and watching which other genes change their activity. This paper describes a very large map of these effects, built by turning off about 9,300 human genes one at a time and measuring the resulting gene activity in bulk. The authors use the map to infer how genes regulate each other, to find one regulator of the immune-related protein PD-L1, and to suggest a possible drug target, and they say it can serve as a test set for AI models that predict cell behavior.
- **Why it matters**: The dataset is large and is offered as a public-style resource, which may help researchers who study gene regulation or look for drug targets. The text does not show how the drug-target or AI benchmark findings hold up outside this study, so those claims need independent checking.
- **Background needed**: - siRNA (small interfering RNA): short molecules that reduce the activity of a chosen gene, so the gene is "knocked down."
- Arrayed vs. pooled screens: arrayed means each gene is knocked down in its own separate well; pooled mixes many perturbations together and sorts them afterward.
- Bulk transcriptome profiling: measuring the overall set of active genes in a sample, averaged over many cells, instead of cell by cell.
- CRISPR interference and single-cell sequencing: the prior approach the paper contrasts with, which has gaps (dropouts) and can be biased by cell fitness.
- Gene regulatory network: a map of which genes control which other genes.
- PD-L1 (CD274): a protein that helps tumors evade the immune system.
- Virtual cell models: AI systems that try to predict how cells respond to a perturbation. · level: research-level

<details><summary>Original abstract</summary>

Although combining single-cell transcriptome sequencing with pooled CRISPR interference has transformed functional mapping, it remains constrained by dropouts and fitness bias. Here, we overcome these limitations using arrayed siRNA knockdown and targeted bulk transcriptome profiling to generate the HiMAP-seq Genetic Perturbation Atlas (HiGPA), encompassing 29,449 transcriptomes from 9,286 gene knockdowns, yielding robust signatures for an unprecedented and confident set of 8,119 perturbed genes. Using this arrayed, bulk and dense dataset, we reconstruct global human gene regulatory networks, identify ZNF816 as a direct transcriptional activator of CD274 (PD-L1), and assign pathway-level annotations to uncharacterized genes. Furthermore, integrative analysis of genetic and chemical perturbations identifies the G protein subunit Gz as a new druggable target. Crucially, HiGPA provides a solid benchmark for Artificial Intelligence Virtual Cell models, improving their predictive accuracy and cross-context generalizability. Collectively, HiGPA offers an information-rich resource for decoding human gene regulation and accelerating therapeutic discovery.

</details>

### [Polyploidy drives DNA methylation patterns and gene expression variability differences in the stony coral Pocillopora acuta](https://www.biorxiv.org/content/10.64898/2026.12.07.772048v1)
*Strand, E. L.; Stephens, T. G.; Chille, E. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.07.772048 v1 · relevance 0.09

- **In one sentence**: Study of how ploidy (number of chromosome sets) and heat plus acidification stress shape DNA methylation, gene body methylation, and expression variability in diploid versus two triploid clades of the coral Pocillopora acuta.
- **In plain words**: Reef-building corals are struggling as oceans warm and become more acidic. This paper looks at whether differences in how many copies of their chromosomes corals carry, and chemical tags on their DNA called methylation, help them cope. The authors found that the number of chromosome sets mattered more than the stress treatment for methylation patterns, while the corals still bleached and died under extended heat and acidification.
- **Why it matters**: It links genome structure (extra chromosome sets) to epigenetic regulation of genes in a climate-stressed species, which bears on how reefs may adapt. The text reports that the species still showed substantial bleaching and mortality, so the molecular differences did not translate into clear protection in this experiment; the broader implications for reef resilience remain uncertain.
- **Background needed**: - Ploidy: the number of full sets of chromosomes in a cell; diploid has two sets, triploid three.
- DNA methylation: adding a small chemical tag to DNA that can switch genes up or down without changing the DNA sequence (an epigenetic mark).
- Gene body methylation: methylation within the coding part of a gene, often linked to stable expression.
- Gene expression variability: how much activity of a gene differs between individuals or samples.
- Histone modifications: chemical marks on the proteins DNA wraps around, which also regulate genes.
- Bleaching: loss of the symbiotic algae that give corals color and much of their energy.
- Ocean acidification: lower seawater pH caused by absorbed carbon dioxide, which stresses calcifying organisms.
- Eco-evolutionary: concerning the interplay between ecological change and evolutionary adaptation. · level: research-level

<details><summary>Original abstract</summary>

Climate change is creating challenges for coral survival, making it critical to understand the mechanisms of organismal resilience in changing environments. Epigenomic changes may regulate gene expression to alleviate cellular stress, but this capacity is based on genome content and structure. In this study, we evaluated the effects of both environmental stress treatment and polyploidy on DNA methylation patterns in the Hawaiian reef building coral, Pocillopora acuta. Polyploidy primarily explained global DNA methylation levels and gene body DNA methylation patterns, with diploid corals exhibiting the highest levels, in comparison to two clades of triploid P. acuta (triploid 1 and triploid 2). In diploids, higher methylation was associated with DNA maintenance and cell cycle integrity, metabolic processes, and chromatin and transcriptional regulation. Triploids showed higher methylation of functions related to structural organization, buffering cellular imbalance, and maintaining homeostasis. Differential expression analyses revealed that epigenetic machinery related genes, including most types of histone modifications, were more highly expressed in triploids. Overall, polyploidy drove differences in DNA methylation patterns, gene expression variability, and expression of genes involved in epigenetic mechanisms. Despite these molecular pattern differences, P. acuta fragments showed substantial bleaching and mortality in extended heatwave and ocean acidification conditions, suggesting this species will be sensitive to future climate change. Future work focused on uncoupling genetic influences on epigenetic regulation will be critical for eco-evolutionary understanding of reef resilience under climate change.

</details>

## Cell and molecular biology

### [Volume EM imaging across tissue, cellular, and sub-cellular scales reveals differences in lamellar body ultrastructure between normal and neoplastic mouse lung](https://www.biorxiv.org/content/10.64898/2026.12.01.770292v1)
*Mikolaj, M. R.; Dell, C.; Harned, A. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.01.770292 v1 · relevance 0.10

- **In one sentence**: Multiscale electron microscopy (array tomography, FIB-SEM, and electron tomography) of a single sample preparation is used to compare lamellar body ultrastructure in healthy and tumor-bearing mouse lung alveolar type II cells.
- **In plain words**: Lungs store and release a slippery coating fluid called surfactant, using small compartments called lamellar bodies inside certain lung cells. This study looked at those compartments in healthy mouse lungs and in lungs with tumors, using several kinds of electron microscopy that zoom from whole tissue down to the fine membranes inside single cells. The authors report differences in how these compartments look and mature in cells near lung tumors.
- **Why it matters**: Changes in surfactant-storing organelles in tumor-associated cells may matter for understanding lung disease, though the text alone does not establish what those changes mean functionally. The paper also presents a multiscale imaging workflow that the authors suggest could be applied to other membrane-rich organelles.
- **Background needed**: - Alveolar type II (AT2) cells are lung cells in the tiny air sacs that make and secrete surfactant, which keeps air sacs from collapsing.
- Lamellar bodies are specialized storage compartments in AT2 cells, related to lysosomes (cellular recycling compartments); they hold surfactant before release.
- Electron microscopy uses beams of electrons instead of light to image very fine structures far beyond the reach of ordinary microscopes.
- Array tomography cuts a sample into many ultrathin serial sections imaged in 2D and stacked to reconstruct structure.
- FIB-SEM (focused ion beam scanning electron microscopy) removes thin slices of a block with an ion beam while imaging the face, building a 3D picture of a whole cell.
- Electron tomography tilts a thin sample to reconstruct fine 3D detail, here used to examine membranes and contacts between lamellar bodies.
- Segmentation means labeling and tracing each structure in the images so it can be measured. · level: research-level

<details><summary>Original abstract</summary>

Lamellar bodies (LBs) are specialized lysosome-related organelles that store and secrete pulmonary surfactant in lung alveoli, yet their ultrastructural organization across tissue, cellular, and sub-cellular scales remains incompletely defined. Here, we integrate multiscale electron microscopy to characterize LBs in healthy and neoplastic mouse lung prepared using a single sample preparation protocol. Large-area 2D SEM array tomography (AT) enabled per-cell quantification and comparisons of LB abundance, size, and shape. 3D imaging of healthy and tumor alveolar type II (AT2) cells by focused ion beam scanning electron microscopy (FIB-SEM) followed by segmentation of LBs and LB precursors permitted organelle classification, 3D morphometrics, and intracellular distribution. Electron tomography further resolved membrane architectures and individual LB contacts. These complementary studies thus link tissue-scale remodeling to cell-level changes in morphology to organellar membrane organization in LBs; together, they reveal intriguing alterations in LBs and LB maturation in AT2 cells associated with lung tumors. This multiscale framework and quantitative analysis of LB ultrastructure reveal insights beyond 'representative EM images' and lays the foundation for a generalizable approach for studying membrane-rich organelles in situ.

</details>

### [Genomic insertion sites of the Scl-CreERT and Mx1-Cre transgenes disrupt mitochondrial gene expression](https://www.biorxiv.org/content/10.64898/2026.12.04.771498v1)
*Swann, J. W.; Stewart, E. M.; Olson, O. C. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.04.771498 v1 · relevance 0.10

- **In one sentence**: Long- and short-read whole genome sequencing maps the insertion sites and structures of the widely used Scl-CreERT and Mx1-Cre transgenes in mouse hematopoietic (blood-forming) cells, reporting an altered Echdc2 expression and reduced Micu1 expression linked to them.
- **In plain words**: Researchers often use genetically engineered mice in which a gene-cutting tool called Cre is inserted into the genome to switch genes on or off in blood stem cells. The exact spot where these inserted pieces of DNA land has often been unclear, which can make breeding plans harder and can hide side effects. This study used two kinds of DNA sequencing to pin down where the two common Cre inserts sit and what they look like.
- **Why it matters**: Mice carrying these tools are used across many experiments, so an unrecognized disruption of a nearby gene could confound results and should be considered when interpreting them. The paper's findings concern gene expression changes near the insertions; the text does not show how much these changes affect the blood-related experiments themselves.
- **Background needed**: - Cre-LoxP: a genetic tool where the Cre enzyme cuts DNA at specific sites, used to delete or switch on genes in chosen cells.
- Transgene: a foreign DNA piece deliberately inserted into an animal's genome.
- Hematopoietic stem and progenitor cells (HSPC): immature blood-forming cells in bone marrow.
- Whole genome sequencing: reading an organism's full DNA; short-read methods are accurate but fragment-sized, long-read methods capture longer stretches needed to resolve complex insertions.
- Intron: a non-coding segment within a gene that is normally removed before the gene's message is made; intron retention means it is wrongly kept.
- Micu1: a protein that moves calcium into mitochondria, the cell's energy-producing structures.
- Echdc2: a gene whose function is less characterized in the text. · level: research-level

<details><summary>Original abstract</summary>

Mouse Cre-LoxP systems are used widely to test gene functions, including the transgenic Scl-CreERT and Mx1-Cre lines that target hematopoietic stem and progenitor cells (HSPC). However, the genomic locations and structures of many transgenes remain incompletely defined, complicating breeding strategies and obscuring potential insertion-associated effects. Here, we combined short and long read whole genome sequencing to resolve insertion sites and structures of the well-established Scl-CreERT and Mx1-Cre transgenes. We find that the Scl-CreERT transgene is integrated into chromosome 4, ~5kb upstream of the gene Echdc2, causing deletion of native genomic sequence and forming a complex insertion containing multiple transgene copies together with an unexpected 28.5kb fragment of bacterial DNA derived from Streptococcus oralis. This insertion is associated with marked overexpression of Echdc2 in hematopoietic cells. We further show that the Mx1-Cre transgene is inserted within an intron of the gene Micu1 on chromosome 10, where it causes local intron retention and reduced expression of the mitochondrial calcium transporter Micu1. Collectively, these findings resolve the genomic structures of two widely used hematopoietic Cre lines, uncover previously unrecognized insertion-associated genetic alterations, and provide practical tools and important context for future studies using these models.

</details>

## Immunology and microbiology

### [CCL3 Therapy Boosts Immunotherapy Efficacy Against Glioma through Increased Systemic T-cell Numbers](https://www.biorxiv.org/content/10.64898/2026.12.04.771430v1)
*Hotchkiss, K. M.; Cho, E.; Janampalli, M. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.04.771430 v1 · relevance 0.10

- **In one sentence**: In mouse models of glioma, the chemokine CCL3 (acting via CCR5) increased dendritic cell vaccine migration to lymph nodes and T-cell numbers in blood and brain, and enhanced survival when combined with DC vaccination, anti-PD-1, or a 4-1BB agonist, though CCL3 alone did not extend survival.
- **In plain words**: Glioblastoma is an aggressive brain cancer that current immune-based treatments rarely overcome. This preclinical study tested whether a signaling protein called CCL3, which helps guide immune cells, could make other immunotherapies work better in mice with brain tumors. The authors report that CCL3 helped vaccine cells reach lymph nodes and raised T-cell counts, and that combined with other treatments it was associated with long-term survival in a share of the mice.
- **Why it matters**: Glioblastoma has a median survival under 21 months and has resisted immunotherapy, so a way to make existing treatments work better is of clear interest. The results are limited to mice and to a few tumor models, so they show a promising direction rather than evidence that the approach will work in patients.
- **Background needed**: - Glioblastoma: a fast-growing, usually fatal brain tumor.
- Immunotherapy: treatments that use the body's own immune system to attack cancer.
- Dendritic cell (DC) vaccine: immune cells grown in a lab, loaded with tumor-related antigens (targets), and injected to train T cells.
- T cells: immune cells that can kill tumor cells; a 'tetramer' stain detects T cells that recognize one specific target.
- Chemokines: small signaling proteins that direct immune cells where to move; CCL3 acts through its receptor CCR5.
- Transwell assay: a lab test in which cells are watched as they migrate through a membrane toward a chemical signal.
- Anti-PD-1 and 4-1BB agonists: drugs that release a brake on T cells or stimulate them, respectively.
- Orthotopic model: tumor cells implanted in the organ of origin (here, the brain) in mice.
- Preclinical: tested in cells and animals, not yet in human patients. · level: research-level

<details><summary>Original abstract</summary>

Background: Glioblastoma has a median overall survival of less than 21 months and remains resistant to immunotherapy. Dendritic cell (DC) vaccines have shown some promise but ultimately fail due to limited migration and widespread immune suppression in brain tumor patients. Chemokines (e.g., CCL3) play crucial roles in immune cell migration and function and may serve as a safe adjuvant able to enhance immunotherapy efficacy. Methods: We evaluated the effect of CCL3 on bone marrow-derived DC (BMDC) vaccine migration using in vitro transwell assays toward the chemokine CCL19, and in vivo tracking of DsRed BMDC vaccines to draining lymph nodes following local (intradermal) or systemic (intravenous) CCL3 administration in C57Bl/6 mice. BMDCs from CCR5-/- mice were used to confirm the CCL3-CCR5 mechanistic axis. Antigen-specific T cell responses were quantified by tetramer staining and intracellular cytokine staining after OVA-loaded BMDC vaccination. Systemic immunosuppression and T cell sequestration were assessed in CT2A and SMA560 orthotopic glioma models by measuring spleen weight and T cell counts in bone marrow, blood, and brain across single- and multi-dose CCL3 regimens (days 7, 14, and 21 post-tumor implantation). Survival was evaluated in CT2A, SMA560, and GL261-OVA glioma models with CCL3 given as monotherapy or combined with BMDC vaccination, anti-PD-1, or a 4-1BB agonist. Results: CCL3 increased BMDC vaccine migration to lymph nodes by 200% in vitro and 250% in vivo, an effect ablated in CCR5-/- mice. CCL3 also increased vaccine-specific CD8+ T cells 3-fold. In tumor-bearing mice, CCL3 reversed hallmarks of glioma-induced immunosuppression, doubling spleen size, reducing bone marrow T cell sequestration by 50%, and increasing T cells in blood and brain by over 200%, with or without a DC vaccine. While CCL3 monotherapy did not extend survival, it licensed efficacy of otherwise-unsuccessful immunotherapies: combination with BMDC vaccine produced 38-43% long-term survival, and combination with 4-1BB agonist produced 60-90% survival. Conclusions: CCL3 is a promising adjuvant that enhances the efficacy of otherwise ineffective immunotherapies in preclinical glioma models.

</details>

### [Persistent but spatially and temporally varying IFN-γ responses of enterocytes in celiac disease before and after gluten avoidance](https://www.biorxiv.org/content/10.64898/2026.12.07.771953v1)
*Agrawal, K.; Zhang, F.; Taleb, S. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.07.771953 v1 · relevance 0.10

- **In one sentence**: Spatial transcriptomics (CosMX) of duodenal biopsies from active, treated and control celiac disease patients, including paired pre- and post-gluten-free-diet samples, mapping interferon-gamma responses across crypt-to-villus enterocyte states.
- **In plain words**: Celiac disease is an immune reaction to gluten that damages the lining of the small intestine. This study looked at tiny tissue samples from the duodenum (the first part of the small intestine) of people with active disease, healthy controls, and patients on a gluten-free diet, measuring which genes were active in each cell and where it sat in the tissue. It reports that an immune signal called IFN-gamma becomes stronger as cells move from the crypts (the deep, stem-cell-rich pits) toward the tips of the villi (the finger-like folds that absorb food), while the cells' absorbing functions drop off in active disease.
- **Why it matters**: The text suggests that after a gluten-free diet the intestinal lining does not fully return to its normal state, which may help explain why some patients keep having symptoms and points toward a possible treatment target. The provided text is an abstract only and is cut off mid-sentence, so the strength of the findings and the size of the effects cannot be judged from it.
- **Background needed**: - Celiac disease: an autoimmune-type reaction to gluten (a protein in wheat, barley and rye) that injures the small intestine lining.
- Gluten-free diet (GFD): the only current treatment; some patients still do not fully heal.
- Duodenum: first section of the small intestine, where biopsies are usually taken.
- Villi and crypts: villi are absorptive finger-like folds; crypts are the pits at their base that hold stem cells which renew the lining.
- Enterocytes: the main absorptive cells lining the gut.
- Intraepithelial cytotoxic T cells: immune cells within the lining that can kill cells; in active disease they release IFN-gamma, a signalling molecule that drives inflammation.
- Spatial transcriptomics (CosMX): a method that measures gene activity in individual cells while keeping their position in the tissue. · level: research-level

<details><summary>Original abstract</summary>

Abstract Celiac disease (CeD) is a pathological adaptive immune response to gluten that affects duodenal enterocytes. A gluten-free diet (GFD) is the only current treatment, yet many patients have incomplete clinical, histologic, or molecular recovery. In active disease, IFN-{gamma}-producing intraepithelial cytotoxic T lymphocytes mediate enterocyte injury, but responses vary spatially with loss of villous cells but expansion of crypts. CosMX spatial transcriptomic analysis of duodenal mucosal biopsies from active (18), normal control (17) and GFD-treated (13) celiac patients, including twelve paired pre- and post-GFD samples, reveal an increasing magnitude of IFN-{gamma} responses from crypt stem to transit-amplifying to villous absorptive cells with corresponding reduction in absorptive programs in active disease. Recovery after GFD showed incomplete restoration to epithelial states compared with providing an explanation and a therapeutic target for mucosal dysfunction.

</details>

## Cancer biology

### [Tumor endothelial cells promote metastasis as functional components of heterotypic tumor clusters](https://www.biorxiv.org/content/10.64898/2026.12.04.771535v1)
*Maishi, N.; Kikuchi, H.; Maeki, M. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.04.771535 v1 · relevance 0.11

- **In one sentence**: In renal cell carcinoma and a melanoma model, tumor-associated endothelial cells inside circulating tumor cell clusters, via TGF-β2 signaling to tumor-cell MMP2, enhance transendothelial migration and lung metastasis.
- **In plain words**: Cancer often spreads when clumps of tumor cells travel through the bloodstream and settle in distant organs such as the lungs. This study looked at whether the blood-vessel lining cells (endothelial cells) that get caught up in these clumps help the cancer spread. The authors found such tumor-plus-vessel-cell clusters in kidney cancer tissue and in patient blood, and in mouse experiments, clusters that included tumor-associated endothelial cells spread to the lungs more than clusters without them.
- **Why it matters**: It suggests that the blood-vessel cells in these clusters are active helpers of spread rather than bystanders, which could matter for how spread is understood and measured. The text links the clinical finding to shorter progression-free survival only in patients without distant metastasis, so its clinical weight is still to be tested in larger studies.
- **Background needed**: - Metastasis: cancer spreading from its original site to other organs.
- Circulating tumor cells (CTCs): cancer cells shed into the blood; clusters are groups of them travelling together.
- Endothelial cells: the thin cells lining blood vessels.
- Heterotypic cluster: a clump made of different cell types (here, tumor cells plus vessel cells).
- Transendothelial migration: cells squeezing through a vessel wall to leave the bloodstream.
- TGF-β2 and MMP2: a signaling protein secreted by cells and an enzyme that breaks down tissue barriers; here, the signal from endothelial cells raises MMP2 in tumor cells.
- Renal cell carcinoma (RCC): kidney cancer. Progression-free survival: time before the disease worsens.
- Mouse models are experiments in animals and do not directly prove effects in people. · level: research-level

<details><summary>Original abstract</summary>

Circulating tumor cell (CTC) clusters play an important role in hematogenous metastasis, and interactions with nonmalignant cells can enhance their metastatic potential. However, the presence and functional significance of endothelial cells (ECs) within heterotypic tumor clusters remain unclear. Here, we investigated the clinical relevance and metastatic function of heterotypic tumor-EC clusters in renal cell carcinoma (RCC). Histopathological analysis identified intravascular tumor cell clusters surrounded by ECs in primary RCC specimens, and their presence was associated with shorter progression-free survival in patients without distant metastasis. Using a marker-independent microfluidic device, multicellular clusters containing tumor cells and EC-associated components were detected in the peripheral blood of patients with RCC. To investigate the functional contribution of tumor endothelial cells (TECs), we established an experimental model of heterotypic tumor clusters that recapitulated the endothelial organization observed in clinical specimens. Clusters containing TECs exhibited enhanced pulmonary metastasis compared with tumor-only or normal EC-containing clusters despite comparable initial lung accumulation. This metastatic advantage was accompanied with increased transendothelial migration, survival under nutrient-restricted conditions, and tumorigenic potential. Mechanistically, TEC-derived TGF{beta}2 induced the expression of MMP2 in tumor cells, and the knockdown of either TEC-derived TGF{beta}2 or tumor cell MMP2 suppressed transendothelial migration. Similar metastasis-promoting effects of TECs were observed in a melanoma model. Collectively, these findings indicate the previously underappreciated role of TECs as functional components of heterotypic tumor clusters that promote hematogenous metastasis, thereby highlighting the potential clinical significance of tumor-EC clusters.

</details>

### [Not Just Passengers: Shotgun Metagenomics Indicates Structured Tumour-Associated Microbiome in Non-Small Cell Lung Carcinoma](https://www.biorxiv.org/content/10.64898/2026.12.04.771359v1)
*Devgan, S.; Chakraborty, T.; Yadav, K. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.04.771359 v1 · relevance 0.09

- **In one sentence**: Shotgun metagenomic profiling of paired lung tumour and normal-adjacent tissue from NSCLC patients (with healthy-donor controls) reports tumour-enriched, phylogenetically clustered microbial clades with a denser co-occurrence network and distinct functional pathways.
- **In plain words**: This study asks whether microbes found in lung tumours are really linked to the cancer or are just the normal bacteria that live in the airways. The researchers sequenced all the microbial DNA in tumour tissue and nearby healthy lung tissue from lung cancer patients in New Delhi, and compared both with healthy donor lungs. They report a small set of microbes that were consistently higher in tumours and grouped into related families of microbes rather than appearing at random.
- **Why it matters**: Earlier reports of lung microbes in cancer may have reflected background airway bacteria, so separating true tumour signals from background matters for any future biomarker or microbe-targeted idea. The paired design of tumour versus nearby tissue from the same patient is a useful way to reduce that confusion, though the text alone does not show whether these microbes affect cancer or are merely present in it.
- **Background needed**: - NSCLC (non-small cell lung carcinoma): the most common type of lung cancer.
- Lung microbiome: the community of bacteria, fungi and viruses found in the lungs; lung tissue has very few microbes (low biomass), so contamination is a concern.
- Shotgun metagenomics: sequencing all DNA in a sample at once and matching it against reference genomes to identify which microbes are present.
- Paired sampling: comparing tumour and nearby normal tissue from the same patient to control for individual differences.
- Taxa / clades: groups of related microbes; a clade is a branch of the evolutionary family tree.
- Co-occurrence network: a map of which microbes tend to appear together, where "central" microbes have many connections.
- Pathway analysis: estimating which metabolic functions the microbial genes perform. · level: research-level

<details><summary>Original abstract</summary>

Non-small cell lung carcinoma (NSCLC) is the leading cause of cancer-related deaths worldwide. Although the lung microbiome has been linked to NSCLC biology, it remains unclear whether reported microbial signals are truly tumour-associated or reflect background airway microbiota. To address this, we performed shotgun metagenomic sequencing of microbial DNA extracted from resected tumour and matched normal-adjacent lung tissue from NSCLC patients recruited at a tertiary healthcare centre in New Delhi, India, along with healthy-donor lung controls. Taxonomic and functional profiles were generated using Woltka and HUMAnN3, followed by a three-step taxonomic filtering strategy to remove healthy control-enriched taxa and shared disease-associated background signals before paired differential abundance, compositional, phylogenetic, network, and pathway analyses. The filtered paired analysis identified a small but reproducible set of tumour-enriched microbial taxa that distinguished tumour tissue from matched normal-adjacent tissue. These taxa were not randomly distributed across the microbial phylogeny, but grouped into coordinated tumour-associated clades that were elevated across most patient pairs. Tumour tissue also showed a denser co-occurrence network, with tumour-associated taxa occupying more central positions, and these clades were linked to functional programmes distinct from those associated with normal tissue. Together, these findings suggest that the NSCLC tumour microenvironment supports a structured and functionally coherent microbial community rather than a passive collection of colonising microbes. This study also highlights the value of paired resection-based sampling for identifying tumour-associated microbial signals in low-biomass lung tissue. Keywords: NSCLC, Lung Microbiome, Metagenomics, Intratumoural Microbiota, Genomics

</details>

## Ecology and evolution

### [Decoupled drivers of presence, richness, and speciation in island adaptive radiations](https://www.biorxiv.org/content/10.64898/2026.12.04.771451v1)
*Martinet, K. M.; Roman-Palacios, C.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.04.771451 v1 · relevance 0.09

- **In one sentence**: Tests whether island-area thresholds for in situ speciation, first described in Caribbean Anolis lizards, hold across six island radiations, and separates the drivers of species presence from those of species richness.
- **In plain words**: Scientists studying island life have long noticed that big islands tend to hold more species, and that past a certain island size, most of those species seem to have evolved right there rather than arriving from elsewhere. This paper asks whether that rule holds across different island groups and plant and animal families. The authors found that the size thresholds often matched across groups, but only the Caribbean lizard and frog groups showed a strong jump in richness above that size, and island area alone did not predict the patterns well.
- **Why it matters**: It challenges a widely cited rule of thumb in island biogeography by showing that crossing an island-size threshold does not reliably signal local evolution of new species. The separation of drivers for presence and richness may matter for how conservationists and evolutionary biologists model island biodiversity, though the text alone does not show how broadly the conclusions will generalize.
- **Background needed**: - Adaptive radiation: a group of related species diversifying rapidly into many forms to fill different ecological roles, often after colonizing a new area.
- Species-area relationship: the general pattern that larger islands hold more species.
- Breakpoint or threshold: an island size above which the species-area curve changes shape.
- In situ speciation: new species forming on the same island where their ancestors lived, as opposed to colonists arriving from elsewhere.
- Species richness vs. presence: richness is how many species live on an island; presence is whether a given species (or lineage) is found there at all.
- Regression model: a statistical method for estimating how predictors such as area, elevation, and distance relate to a measured outcome.
- Study systems: Caribbean Anolis lizards and Eleutherodactylus frogs, Galapagos finches and Scalesia plants, Hawaiian Tetragnatha spiders and silverswords. · level: intermediate

<details><summary>Original abstract</summary>

Islands have served as natural laboratories for understanding the origins of biodiversity, yet the degree to which general principles govern diversification across isolated systems remains unclear. We tested whether two features of island biodiversity generalize across archipelagos and independently radiating lineages. Losos and Schluter (2000) identified a threshold island area above which in situ speciation accounts for the majority of species richness in Caribbean Anolis lizards, but whether this threshold holds across lineages and archipelagos has not been tested. We inferred species- and speciation-area relationships for Caribbean Anolis and Eleutherodactylus, Galapagos finches and Scalesia, and Hawaiian Tetragnatha and silverswords. Breakpoints in species-area relationships occurred at consistent island areas across four of the six radiations, but richness strongly increased above the breakpoint only in Caribbean lineages. Exceeding the threshold area therefore does not reliably indicate speciation-driven richness. We then fit regression models incorporating geological, environmental, and lineage-specific predictors to identify drivers of species richness and presence. Variables governing richness and presence were largely non-overlapping: island area and elevation predicted richness, while distance-based variables predicted presence. Together, these results show that species richness and presence are driven by distinct ecological filters, and that island area alone is insufficient to predict biodiversity patterns.

</details>

### [Patchy resource distribution promotes phenotypic specialization and genomic differentiation in freely dispersing populations of Pseudomonas fluorescens](https://www.biorxiv.org/content/10.64898/2026.12.07.772036v1)
*Onyeaghala, C.; Asenuga, O.; Kosiorek, D. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.07.772036 v1 · relevance 0.08

- **In one sentence**: Experimental evolution of Pseudomonas fluorescens on agar plates shows that concentrating a glucose food source in one central patch, rather than spreading it evenly, led to greater genomic differentiation, divergent growth and chemotaxis traits, and signs of local adaptation.
- **In plain words**: Researchers asked whether the way food is spread out in space changes how a population of bacteria evolves, even when the bacteria can swim freely around their environment. They grew replicate bacterial populations for about 150 generations either with glucose spread evenly across a plate or with the same total glucose packed into a small 1-cm central patch. Bacteria in the patchy plates diverged more in their genomes and showed differences in growth and movement toward chemicals, and subpopulations did better at home than away.</plain>
<parameter name="why">The study gives a direct experimental test of a long-standing question in evolutionary ecology: whether spatial heterogeneity can drive divergence when movement between habitats is high. The text does not say how far the findings extend beyond this lab system, so their wider relevance is uncertain.</why>
<parameter name="background">- Experimental evolution: following populations of microbes over many generations in controlled conditions to watch changes in their genes and traits.
- Pseudomonas fluorescens: a common soil and water bacterium used as a lab model.
- Genomic differentiation: how much the genetic makeup of separate subpopulations has diverged.
- Chemotaxis: a cell's ability to move toward or away from chemicals, such as food.
- Local adaptation: when a subpopulation performs better in its own location than in other locations, shown here with competitive fitness assays (head-to-head competition between strains).
- Gene flow/migration: movement of cells that can mix populations and counteract divergence.
- Generations: roughly the number of reproductive cycles; about 150 is a substantial span for bacteria.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Evolving populations are shaped by the complex environments that they inhabit. Spatial structure and heterogeneity can drive genomic and phenotypic divergence through their impacts on selection and genetic drift. However, when individual movement rates are high, migration across heterogeneous environments may overwhelm divergent evolution. Direct tests of the impacts and balance of these processes in spatially structured environments remain difficult. Here, we use a microbial experimental evolution approach to test how spatial heterogeneity of a food resource (glucose) affects replicate populations of Pseudomonas fluorescens, evolved on solid agar plates with a semi-solid agar overlay allowing free movement of cells throughout their environment. After ~150 generations of evolution in two contrasting environments: 1) uniform (glucose distributed evenly throughout the agar plate), and 2) patchy (the same total glucose concentrated in a 1-cm central patch), we quantified genomic and phenotypic evolution. Genomic and, to a lesser extent, phenotypic divergence was observed within all populations, however populations evolved in the patchy environments exhibited significantly greater genomic differentiation alongside divergence in growth dynamics and chemotactic behavior. Competitive fitness assays showed that local adaptation had emerged within the patchy environment - significant fitness trade-offs were seen when comparing subpopulations assayed in their home versus away locations within their agar plate environment. These results provide a direct look at how the spatial arrangement of resources can drive specialization and shape divergent evolutionary trajectories in populations evolving in a continuous yet spatially heterogeneous environment.

</details>

## Plant biology

### [Biochemical constraints limit photosynthesis in cowpea under a heatwave](https://www.biorxiv.org/content/10.64898/2026.12.04.771414v1)
*Biney, R. E.; Robertson, I.; Carmo-Silva, E. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.04.771414 v1 · relevance 0.10

- **In one sentence**: A controlled five-day heatwave (38/28°C day/night) during vegetative growth was used to compare leaf gas exchange, Rubisco and electron-transport capacity, and biomass across two heat-tolerant and two heat-sensitive cowpea genotypes.
- **In plain words**: Cowpea is an important protein crop in Sub-Saharan Africa, and heatwaves are expected to reduce its yields. This study grew four cowpea varieties and exposed them to a simulated five-day heatwave, 10°C above normal, while measuring how well their leaves made sugar from sunlight. Heat raised leaf water loss through the pores and lowered a key carbon-fixing enzyme's activity for most varieties, but one tolerant variety (CB27) kept its photosynthesis roughly steady.
- **Why it matters**: Photosynthesis limits how much plant matter a crop can build, so knowing which internal step fails under heat could guide breeding for heat-tolerant varieties. The authors suggest that keeping Rubisco (the main carbon-fixing enzyme) active is linked to heat tolerance, but this is a small comparison of four genotypes under one simulated heatwave, so the link is suggestive rather than settled.
- **Background needed**: - Photosynthesis: plants turn light, water and carbon dioxide into sugars; net photosynthesis (Anet) is the overall rate.
- Stomata: tiny leaf pores; stomatal conductance (gsw) measures how open they are, which controls gas exchange and water loss.
- Rubisco: the main enzyme that captures carbon dioxide; Vcmax is a measure of its maximum capacity, normalised to 25°C for comparison.
- Jmax and TPU: other limits on photosynthesis, tied to light-driven electron transport and sugar export.
- PhiPSII: a measure of how efficiently photosystem II, the light-capturing machinery, uses absorbed light.
- Heat-tolerant vs heat-sensitive genotypes: varieties of the same crop that differ in how they cope with high temperature.
- Vegetative stage: the growth phase before flowering and seed set, distinct from reproductive (flowering/pod) stages that prior cowpea heat work focused on. · level: intermediate

<details><summary>Original abstract</summary>

Cowpea (Vigna unguiculata (L.) Walp.) is a major source of protein in Sub-Saharan Africa and its crop yield is expected to decline due to exacerbated heatwaves threatening future production. To date, studies on heat resilience in cowpea have focused on reproductive resilience. However, understanding the factors limiting photosynthesis during heatwaves is essential to breed climate resilient highly productive varieties. This study evaluated cowpea leaf physiology (Anet, gsw, PhiPSII), including biochemical capacity (Vcmax,25C, Jmax,25C, TPU25C), and biomass accumulation under a simulated five-day heatwave of 38/28C (day/night), 10C above control temperature, during the vegetative-growth stage. Two heat-tolerant (CB27, Yacine) and two heat-sensitive (IT82E-18, IT86D-1010) genotypes were evaluated. The heatwave impacted net photosynthesis (Anet) by increasing stomatal conductance (gsw) and Photosystem II efficiency (PhiPSII) while decreasing temperature normalised maximum Rubisco carboxylation (Vcmax,25C) and chlorophyll content for most genotypes; however, CB27 showed a marginal improvement in Anet under heat, linked with no significant decline in Vcmax,25C. The among genotype pattern of resilience to heat in photosynthetic performance did not strictly align with their vegetative-stage biomass accumulation but was aligned with expectations of yield resilience in response to heat. These insights into genetic variation in cowpea leaf physiological resilience to heat have potential to inform breeding strategies and suggest a link between maintenance of Rubisco activity and improved heat tolerance in cowpea.

</details>

### [Temporal characterization of the pea-Botrytis cinerea interaction reveals coordinated transcriptional responses associated with plant defense and sugar metabolism](https://www.biorxiv.org/content/10.64898/2026.12.04.770011v1)
*Couturier, L.; Artault, C.; Gmyr, M. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.04.770011 v1 · relevance 0.07

- **In one sentence**: Time-course study of pea leaves infected with the grey mould fungus Botrytis cinerea, tracking hydrogen peroxide, lesion growth, and host and fungal gene expression over seven days on detached leaves.
- **In plain words**: Grey mould is a fungal disease that can seriously reduce yields of pea, an important protein-rich crop. The researchers infected cut pea leaves with the fungus and followed the infection for seven days, recording early chemical signals, visible spots, and how the plant and the fungus switched genes on and off over time. They report that the plant's defence and sugar-handling genes changed in a coordinated way during infection.
- **Why it matters**: Understanding which plant defence and sugar pathways respond to grey mould may point to candidate targets for breeding more resistant pea varieties. The text does not show that these candidates work in practice, so their usefulness for crop protection remains to be tested.
- **Background needed**: - Pea (Pisum sativum) is a legume grown for protein; grey mould (Botrytis cinerea) is a necrotrophic fungus, meaning it kills host tissue and feeds on the dead material.
- Detached leaves are leaves cut from the plant and studied off the plant, a common lab shortcut.
- Hydrogen peroxide is a reactive oxygen molecule plants produce early in defence and stress.
- Gene expression means how actively a gene is being read to make its product; measuring it over time shows which genes switch on or off during infection.
- Jasmonate, phenylpropanoid and isoflavonoid pathways are plant chemical-signalling and defence routes; PR proteins are pathogenesis-related defence proteins.
- Sugar transporters and cell-wall invertases move and break down sugars, which can matter for both plant and pathogen nutrition. · level: intermediate

<details><summary>Original abstract</summary>

Fungal diseases threaten agricultural productivity and crop quality, particularly under increasingly variable environmental conditions. Pea (Pisum sativum) is an important protein-rich legume crop, but its production is affected by numerous pathogens. Among them, grey mould, caused by the necrotrophic fungus Botrytis cinerea, is a major disease that can cause substantial yield losses, yet the molecular basis of pea responses to this pathogen remains poorly understood. Elucidating the physiological and molecular mechanisms underlying the pea-B. cinerea interaction may help identify candidate processes that could support the development of more resilient pea varieties. Here, we investigated pea-B. cinerea interaction using detached leaves inoculated with a fungal culture plug and monitored over seven days post-inoculation. Disease development was characterized by early hydrogen peroxide accumulation, followed by visible necrotic symptoms from and progressive lesion expansion. We then examined the expression of pea defense-related genes and fungal genes associated with virulence. In the host, infection was associated with changes in the expression of genes involved in oxidative stress responses (PsOXII), jasmonate-related signaling (PsOPR1), phenylpropanoid metabolism (PsPAL, PsCHS3), isoflavonoid biosynthesis (PsIFS, PsIFR), and pathogenesis-related proteins (PsPR10, PsDRR230). Expression of the sugar transporter PsSTP13.1 and the cell-wall invertase PsCWINV1.3 also varied during infection, highlighting sugar transport and metabolism as potential components of the host response. In parallel, fungal virulence-associated genes displayed distinct temporal expression profiles. Together, these findings provide a temporal overview of physiological and transcriptional changes associated with the pea-B. cinerea interaction and identify candidate defense and sugar-metabolism pathways for further applications in crop protection strategies.

</details>

## Bioengineering and synthetic biology

### [Engineering a Dynamic 3D Fibrin-Based Model of Osteosarcoma Hematogenous Dissemination and Metastatic Seeding](https://www.biorxiv.org/content/10.64898/2026.12.04.771456v1)
*Neumiller, H. M.; Nguyen, A. G.; Pipis, N. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.04.771456 v1 · relevance 0.07

- **In one sentence**: A two-stage fibrin-then-collagen 3D hydrogel platform, with cells first cultured under spinner-flask flow, is presented as a New Approach Methodology for modeling osteosarcoma cell dissemination and secondary-matrix seeding.
- **In plain words**: Bone cancer (osteosarcoma) often spreads through the bloodstream, and the cancer cells pass through a blood-clot-like gel before settling into tissue. This study built a lab model that mimics that path: cancer cells were first grown in a fibrin (clot-like) gel while being gently stirred in a spinning flask, then moved onto a collagen gel that resembles tissue. Flow caused many cells to be lost, but the cells that remained were more numerous and more metabolically active later on, with fewer of them dividing.
- **Why it matters**: Few lab models capture the sequence of environments that cancer cells meet during spread, so a tool that lets flow and matrix change be controlled separately may help researchers study metastasis. The text does not show that the model predicts real patient outcomes, so its usefulness beyond the lab is still unproven.
- **Background needed**: - Metastasis: cancer spreading from its original site to other organs; the main cause of treatment failure in osteosarcoma, a bone tumor mostly in young people.
- Hydrogel: a water-swollen gel network used as a scaffold for growing cells in the lab.
- Fibrin: the protein mesh that forms blood clots; here it stands in for the provisional matrix cells meet in circulation.
- Collagen type I: the main structural protein of tissue, used here as the secondary-site matrix.
- Spinner-flask bioreactor: a flask stirred to create fluid flow around cells.
- Computational fluid dynamics: computer simulation of how fluid moves.
- ATP: a molecule that indicates cellular energy and metabolic activity; Ki67 is a marker of cells that are actively dividing.
- Dynamic mechanical analysis and confocal reflectance microscopy: tests of the gel's stiffness and imaging of its fiber structure. · level: research-level

<details><summary>Original abstract</summary>

Osteosarcoma (OS) is the most common primary malignant bone tumor in adolescents and young adults, with metastatic disease the primary cause of treatment failure. Few 3D biomaterial models reproduce the successive extracellular environments tumor cells encounter as they transit from a provisional, coagulation-derived matrix to the extracellular matrix (ECM) of a secondary site. We developed a sequential fibrin-collagen (FIB-COL) biomaterial platform that couples dynamic culture of a cell-laden provisional matrix with subsequent transfer onto a distinct secondary matrix, modeling selected features of hematogenous dissemination and metastatic seeding. Human 143B OS cells were encapsulated in FIB hydrogels and maintained under static conditions or exposed to flow in a spinner-flask bioreactor for 24 h, then transferred onto type I COL hydrogels for an additional 72 h. Computational fluid dynamics simulations characterized the bioreactor's bulk hydrodynamic environment, and acellular FIB hydrogels were characterized by dynamic mechanical analysis and confocal reflectance microscopy. FIB hydrogels retained their fibrillar network and macroscopic integrity under flow despite greater compaction than static controls. Flow-exposed constructs contained markedly fewer cells and lower ATP content at the end of dynamic culture, consistent with substantial cell loss during flow. After subsequent COL culture, constructs with prior flow exposure exhibited greater nuclear abundance and ATP content but a lower proportion of Ki67-positive cells. This platform establishes a biomaterials-based New Approach Methodology in which flow exposure and ECM transition can be manipulated as independent variables, and shows OS metabolic activity shifts between dynamic and secondary-matrix phases of culture.

</details>

### [Designing de-novo proteins with low host-cell toxicity through protein language model screening](https://www.biorxiv.org/content/10.64898/2026.12.04.771467v1)
*Chang, D. H.; Zhang, H.; El-Guindy, A. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.04.771467 v1 · relevance 0.05

- **In one sentence**: A study that uses a protein language model (ESM-C) to predict which computationally designed peptide binders are toxic to host bacteria, and proposes a combined filter (ToxSynFilter) plus a ProteinMPNN sampling-temperature adjustment to reduce such toxicity.
- **In plain words**: Scientists who design new proteins on computers often find that many of them harm the bacteria used to make them, which wastes effort when the proteins are tested. In a library of about 7,000 designed peptides, roughly 30% were toxic in a pooled growth test. The authors trained a predictor that flags likely toxic designs from the amino acid sequence alone, and found that it also works on designs made by other popular design programs.
- **Why it matters**: Toxicity to the production host is an overlooked cause of failed screens in protein design, so a cheap sequence-based filter could save time and money. Whether the approach generalizes beyond the tested peptide binders and bacterial growth assay is not established by the text provided.
- **Background needed**: - De-novo protein design: using computer tools to invent new protein sequences and structures from scratch.
- Peptide binders: short designed proteins that stick to a chosen target molecule.
- Host-cell toxicity: a designed protein harming the bacteria that produce it, so the cells grow poorly.
- Protein language model (ESM-C): a neural network trained on large collections of natural protein sequences; its learned representations can be used to predict properties.
- Classifier: a model that sorts inputs into categories, here toxic vs. non-toxic.
- ProteinMPNN: a widely used tool that proposes sequences fitting a given protein shape; sampling temperature controls how varied its outputs are (low temperature gives less varied, more repetitive outputs).
- Pooled growth assay: many variants grown together in one culture, with toxicity inferred from which variants drop out or grow poorly. · level: research-level

<details><summary>Original abstract</summary>

De-novo protein-design pipelines currently do not account for host-cell toxicity that may arise during and after expression of designed constructs. As a consequence, toxicity of designed constructs can lead to otherwise avoidable attrition during functional screening. We observe that in a library of ~7,000 computationally designed peptide binders, approximately 30% are toxic to host bacteria in a pooled growth assay. Using a classifier built on top of the protein language model ESM-C, we demonstrate that toxicity can be predicted from amino acid sequence alone. Notably, the toxicity of proteins generated by leading binder design programs such as BindCraft, RFdiffusion3, or BoltzGen can be predicted by a classifier trained exclusively on BindCraft-designed sequences. In addition to our toxicity metric, we also develop natural-sequence similarity as a metric that enriches for less-toxic and more recoverable designs. Our combined predictor, which we call ToxSynFilter (Toxicity and Syntheticness Filter), integrates host-toxicity prediction with optional natural-sequence-similarity prediction for identification of the most promising non-toxic candidates. Furthermore, we identify the widely used inverse folding model ProteinMPNN as a major source of toxic designs, and we demonstrate that the default low sampling temperature is particularly problematic. However, toxic sequences can be resurfaced at higher ProteinMPNN sampling temperatures and subsequently scored for toxicity with ToxSynFilter. In combination, these strategies enable the design of de-novo proteins with substantially reduced risk of host-cell toxicity.

</details>

## Mathematical biology (arXiv)

### [GRGreP: Pruning Gene Modification Strategies for Growth-Coupled Production via Tseitin Transformation and Rank-Guided Greedy Search](https://arxiv.org/abs/2612.10363)
*Yier Ma, Takeyuki Tamura* · `q-bio.MN` · arXiv:2612.10363v1 · relevance 0.05

- **In one sentence**: GRGreP is a two-stage method that uses Tseitin transformation-based logical simplification of gene-protein-reaction rules and a rank-guided greedy search to shrink gene deletion and addition strategies for growth-coupled production in genome-scale metabolic models.
- **In plain words**: The paper addresses how to engineer microbes so that making a useful chemical is tied to the microbe's own growth, which can make production more stable. Computer methods often suggest long lists of genetic changes, and this work presents a tool that trims those lists. The authors report that it produces more compact strategies than exhaustive approaches while keeping growth, production and coupling roughly comparable across the benchmark cases they tested.
- **Why it matters**: Smaller lists of genetic edits are cheaper and easier to test in the lab, so a tool that prunes them could make computer-designed strains more practical. The text does not show experimental validation, so its practical value remains to be tested; its relevance is mainly to metabolic engineering software.
- **Background needed**: - Metabolic model: a computer representation of all the chemical reactions a cell can run, built from its genome.
- Growth-coupled production: a design where the cell must grow well to make the target chemical, so the two goals reinforce each other.
- Gene deletion/addition strategy: a set of genes to switch off or add to reshape the cell's metabolism.
- Gene-protein-reaction (GPR) rules: logic statements saying which genes are needed for which reactions (for example, enzyme subunits that must all be present).
- Tseitin transformation: a standard way to rewrite logic statements into a simpler form for computer checking.
- Greedy search: repeatedly removing an item if the result still works, going in a chosen order. · level: research-level

<details><summary>Original abstract</summary>

Growth-coupled production (GCP) linking cellular growth to target synthesis is able to enhance strain stability and productivity. Constraint-based computational methods can identify gene deletions for GCP, but often yield large intervention sets that increase experimental cost and complexity. While existing tools can reduce deletion strategy size, compressing gene addition strategies remains an important challenge. In this study, we present GRGreP, a two-stage framework for pruning gene modification strategies in growth-coupled production design. GRGreP employs a Tseitin transformation-based logical reformulation of gene-protein-reaction relationships to efficiently identify redundant genetic interventions. Candidate retained genes are then prioritized according to their estimated contribution to growth coupling, and an ordered greedy search is iteratively applied to eliminate dispensable deletions while preserving the desired GCP phenotype. Compared with exhaustive reduction approaches, the proposed framework achieves higher computational efficiency and scalability for genome-scale metabolic models. Benchmark analyses across multiple GCP scenarios demonstrate that GRGreP consistently generates more compact gene modification strategies while maintaining comparable growth rates, production capabilities, and coupling strengths. The results indicate that integrating logical simplification with gene rank-guided greedy pruning is an effective approach for identifying experimentally feasible and biologically interpretable intervention strategies. GRGreP provides a practical tool for refining computational strain designs and facilitating their implementation in metabolic engineering applications.

</details>

### [Frustrated neurons: Biophysical realization of incompatible timing](https://arxiv.org/abs/2612.11490)
*Bennett Lamb, Brandon B. Le* · `q-bio.NC` · arXiv:2612.11490v1 · relevance 0.04

- **In one sentence**: Second paper in a frustrated-neuron series: phase reduction of FitzHugh-Nagumo, Izhikevich and Rulkov neurons yields effective pair interactions whose frustration is tested on triangular and kagome motifs, with odd/even decomposition of the interaction and non-gradient circulation dynamics.
- **In plain words**: The paper studies how groups of coupled nerve-like cells settle into timing patterns when their preferred timing offsets cannot all be satisfied at once, a situation called frustration. The authors reduce the cells' rhythms to simple phase-based interaction rules, check them with direct simulations of pairs, and then look at small triangle and lattice arrangements. They report multiple stable timing patterns, circulating phase offsets that move frustration from bond to bond, and limits for some neuron models where the simple approach breaks down.
- **Why it matters**: It links a concrete biophysical picture of neuronal timing to the broader idea of geometric frustration and an effective energy-landscape description of collective rhythms. The text does not establish applications beyond these model neurons, so its wider relevance is uncertain.
- **Background needed**: - Phase: where a cell is within its repeating cycle; phase lag is the timing offset between two cells.
- Phase reduction: approximating a complicated oscillating cell by a single phase variable and an interaction rule.
- Frustration: when pairwise preferences form a loop (e.g., three cells in a triangle) that cannot all be satisfied simultaneously.
- Effective energy landscape: treating the dynamics as flow downhill on a surface; gradient dynamics always descend, non-gradient dynamics can circulate.
- Synaptic reversal potential and delay: properties of chemical synapse coupling that shape the timing preference.
- FitzHugh-Nagumo, Izhikevich, Rulkov: standard simplified mathematical models of neuron spiking.
- Kagome lattice: a periodic pattern of corner-sharing triangles. · level: research-level

<details><summary>Original abstract</summary>

In this second paper in the frustrated neuron series, we investigate how neuronal dynamics and synaptic interactions generate timing preferences resulting in geometrical frustration. For FitzHugh-Nagumo neurons, phase reduction leads to effective interactions and pair potentials that produce multistable timing preferences from synaptic reversal potentials and delays. We use direct pair simulations to calibrate finite-coupling shifts in the preferred phase lags from the first-order effective interaction perturbation theory, providing a reference for triangular motifs. The dynamics on the triangle include frustrated phase locking, clustered states, and circulation of phase lags that repeatedly redistributes frustration among bonds. Decomposing the effective interaction into odd and even components shows that although the even component cancels from pair flow, it changes cluster stability and drives non-gradient dynamics. We extend this framework to reset-based Izhikevich neurons by matching the phase response across spike resets. Finally, for Rulkov neurons, the infinitesimal phase response vanishes, necessitating a direct measurement of preferred lags, while frequency matching constrains the allowed phase-locked configurations on a kagome lattice. These results connect biophysical mechanisms governing neuronal timing to geometrical frustration, demonstrating the utility and limits of an effective energy landscape description of collective dynamics.

</details>

## Epidemiology

### [Peanut Consumption, Circulating Metabolites, and Coronary Heart Disease: A Two-stage Prospective Metabolomic Study among Multi-ethnic Populations](https://www.medrxiv.org/content/10.64898/2026.12.07.26369883v1)
*Wang, L.; Zhang, Y.; Qi, Q. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.07.26369883 v1 · relevance 0.08

- **In one sentence**: A two-stage metabolomic study across several multi-ethnic cohorts that identifies blood metabolites associated with peanut intake, and then with coronary heart disease risk, and tests whether a combined peanut-related metabolite score holds up in external populations.
- **In plain words**: This study asks whether eating peanuts leaves a measurable trace in the blood that relates to heart disease. Researchers compared blood samples and diet records from several groups of adults, first in a discovery set and then in separate validation groups. They found a set of blood chemicals linked to peanut intake, and a combined score built from them was linked to lower coronary heart disease risk in some, but not all, of the groups tested.
- **Why it matters**: Peanuts are a common food, and the study links a reproducible blood pattern to heart disease outcomes, which may help explain diet-disease links. The authors state that causal pathways still need to be clarified, so this is an association study and does not show that peanuts prevent heart disease.
- **Background needed**: - Coronary heart disease (CHD): narrowing or blockage of the arteries that supply the heart, which can cause heart attacks.
- Metabolomics: measuring many small molecules (metabolites) in blood to see what the body is doing, including traces of food.
- Metabolite: a small chemical produced by the body or broken down from food.
- Nested case-control study: researchers pick people who developed a disease and matched people who did not, from within a larger cohort, and compare their stored samples.
- Discovery and validation: findings from one dataset are tested in separate datasets to check they are not chance results.
- Odds ratio (OR): a measure of how much more or less likely an outcome is; values below 1 suggest lower risk.
- False discovery rate (FDR): a correction for the many statistical tests run at once.
- Ridge regression: a statistical method used to build a weighted score from many measurements.
- Sphingolipids: a family of fat-like molecules found in cell membranes. · level: research-level

<details><summary>Original abstract</summary>

Aims: To identify and validate circulating metabolites associated with peanut intake and coronary heart disease (CHD). Methods: Discovery included 1,740 participants from a nested case-control study of incident CHD within the Southern Community Cohort Study (SCCS), Shanghai Women's Health Study (SWHS), and Shanghai Men's Health Study (SMHS); validation was conducted in the Prostate, Lung, Colorectal, and Ovarian Cancer Screening Trial (PLCO; N=2,315) and Hispanic Community Health Study/Study of Latinos (HCHS/SOL; N=5,164). Baseline peanut intake was estimated using food frequency questionnaires or dietary recalls, and circulating metabolites were profiled using untargeted metabolomics. Covariate-adjusted linear and conditional logistic regression assessed peanut-metabolite and metabolite-CHD associations, respectively. Significant findings (FDR <0.1) underwent validation in external cohorts. Peanut metabolite signatures (MetSigs) were constructed by summing validated metabolites weighted by ridge regression coefficients. Results: Discovery identified 92 peanut-related metabolites, including 24 associated with CHD risk (FDR <0.1). Of these, 38 were replicated with peanut intake, mainly lipids (e.g., sphingolipids); seven were further replicated for associations with CHD incidence/mortality, including S-carboxyethylcysteine, N-acetylphenylalanine, sphingomyelin (d18:1/24:1, d18:2/24:0), gamma-glutamylvaline (pooled standardized ORs: 1.15-1.25), and three unnamed metabolites (ORs: 0.76-0.83). The SCCS-derived MetSig was associated with 16% lower CHD risk in SCCS (standardized OR [95%CI]: 0.84 [0.73, 0.97]) and 23% lower CHD mortality in PLCO (0.77 [0.63, 0.94]); the SWHS/SMHS-derived MetSig showed inverse but nonsignificant associations with CHD outcomes in SWHS/SMHS, PLCO, and HCHS/SOL. Conclusions: Peanut intake was associated with a reproducible circulating metabolite profile linked to lower CHD risk. Further research should clarify causal pathways and population differences.

</details>

### [Human Rift Valley fever virus exposure in Gambian communities with documented livestock transmission: a pilot sero-survey](https://www.medrxiv.org/content/10.64898/2026.12.04.26369508v1)
*Mendy, A.; Drammeh, M.; Sarr, M. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369508 v1 · relevance 0.07

- **In one sentence**: A 2023 pilot cross-sectional sero-survey of 99 adults with livestock contact in six Gambian districts found 9.1% RVFV-IgG seropositivity, with seropositivity rising with age and no clear livestock-related risk factor.
- **In plain words**: Rift Valley fever is a disease that spreads from animals to people through mosquito bites, and it is a concern in West Africa. This study tested blood samples from 99 adults who work with livestock in The Gambia to see whether they had been infected in the past. About 9% had antibodies showing earlier exposure, and older people were more likely to show them, while no active virus was found in any sample.
- **Why it matters**: It is the first human serological data for RVF in The Gambia, to the authors' knowledge, and it fills a gap in a region where the virus already circulates in livestock. The small sample and lack of identified risk factors mean the findings are preliminary and mainly point toward the need for larger human, animal and mosquito studies.
- **Background needed**: - Rift Valley fever (RVF): a viral disease spread mainly by mosquitoes, affecting livestock such as cattle, sheep and goats, and sometimes people.
- Serology / sero-survey: testing blood for antibodies, which show whether a person was exposed to a virus in the past, rather than whether they are currently infected.
- RT-PCR: a lab test that detects the virus's genetic material, indicating active infection; here, no sample was positive.
- ELISA (IgG): a lab antibody test; the competitive version was reported in the text as very accurate against a gold-standard neutralisation test.
- Seroprevalence with confidence interval: the share of people with antibodies, with a range showing uncertainty (here 4.2% to 16.6%).
- Firth logistic regression: a statistical method suited to small numbers of cases; odds ratios compare how likely an outcome is across groups.
- Convenience sampling: participants were recruited by availability rather than random selection, so results may not represent the wider population. · level: intermediate

<details><summary>Original abstract</summary>

Background: Rift Valley fever (RVF) is a mosquito-borne priority zoonosis. Despite growing evidence of RVF virus (RVFV) circulation in livestock and people across West Africa, no human sero-epidemiological data exist for The Gambia to our knowledge. We investigated evidence of human RVFV exposure in communities where a previous livestock sero-survey found high cattle RVFV force of infection. Methods: In 2023, we conducted a cross-sectional pilot sero-survey of 99 adults with livestock contact in six districts, recruited through convenience sampling. Samples were screened for RVFV and five other arboviruses by a custom multiplex real-time RT-PCR and subsequently tested for RVFV-specific IgG using a competitive-ELISA (reported Se=100% and Sp=98.49% against gold-standard neutralisation test). Seropositivity was described by district and age-group. Univariable Firth penalised-likelihood logistic regression, unadjusted and age-adjusted, were used to explore associations with demographic and livestock-related exposures. Results: No sample was RT-PCR positive. Nine participants were RVFV seropositive (9.1%, 95% exact CI: 4.2-16.6). Seropositivity increased across age-groups (trend test, p=0.033). The odds of seropositivity increased 2.11-fold per standard-deviation of midpoint-derived age (12.92 years; 95% CI: 1.05-4.70, p=0.035). No livestock-related exposure was clearly associated with seropositivity, although butchers had the highest age-adjusted estimated odds (OR=4.34, 95% CI: 0.97-18.39). Conclusions: This pilot provides preliminary serological evidence of past human RVFV exposure at the human-livestock interface in The Gambia. The small number of seropositive participants limits the precision of exposure-specific estimates and prevents identification of independent risk factors. Larger studies that integrate human, livestock and mosquito surveillance are needed to characterise human RVFV exposure and potential transmission pathways.

</details>

## Infectious diseases

### [Diagnostic Accuracy of Six Large Language Models in Generating Differential Diagnoses for Real-World Inpatient Infectious-Disease Cases: A Comparative Study](https://www.medrxiv.org/content/10.64898/2026.12.05.26369745v1)
*Mondal, A.; Haldar, S. N.; Bhattacharjee, B. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.05.26369745 v1 · relevance 0.06

- **In one sentence**: A retrospective comparison of six large language models generating ranked differential diagnoses for 50 real inpatient infectious-disease cases from one Indian tertiary-care centre, scored by Top-5, Top-1 and prioritized accuracy with Cochran's Q and McNemar tests.
- **In plain words**: Doctors often start with a list of possible diseases that could explain a patient's illness, and AI chatbots are increasingly being tried for this. This study gave summaries of 50 past hospital patients with infections to six AI models and checked whether the correct diagnosis appeared in each model's top five suggestions. Most models usually included the right answer somewhere in their list, but ranking it first was less consistent.
- **Why it matters**: It offers a measured, head-to-head look at how current AI models handle infection cases, which matters if such tools are used to support clinical decisions. The small sample (50 cases from one hospital) and the use of model names the text presents as current mean the findings are limited and not yet a basis for clinical use; the authors themselves call for further evaluation.
- **Background needed**: - Differential diagnosis: a ranked list of possible causes for a patient's symptoms.
- Top-5 accuracy: the correct diagnosis appears anywhere in the model's five suggestions.
- Top-1 accuracy: the correct diagnosis is the model's first suggestion.
- Retrospective cross-sectional study: looks back at existing records at one point in time, rather than running a trial.
- Cochran's Q and McNemar tests: statistical tests for comparing success rates across models on the same cases; Holm adjustment corrects for making many comparisons.
- Overall differences were significant, but no individual pairwise comparison remained significant after correction. · level: intermediate

<details><summary>Original abstract</summary>

Background: Large language models (LLMs) are increasingly utilized for clinical diagnostic support; however, their proficiency in generating and prioritizing differential diagnoses in infectious disease remains to be established. We evaluated the diagnostic accuracy of six contemporary LLMs (Claude Opus 5.5, DeepSeek V4 Pro, Gemini 4 Argon, Llama 4 Maverick, OpenAI GPT-6 Astra, and Qwen 3.8 Max) using real-world inpatient cases. Methods: This retrospective cross-sectional study included 50 adult patients admitted to a tertiary-care centre in India in 2024. Deidentified clinical summaries were provided to six LLMs, each prompted to generate five ranked differential diagnoses. The primary outcome was Top-5 diagnostic accuracy, defined as the inclusion of the reference diagnosis within the top five suggestions. Secondary outcomes included Top-1 accuracy for single-diagnosis cases (n=38) and Prioritized diagnostic accuracy for both single diagnosis and multiple diagnoses cases (n=50). Model performance was compared using Cochrans Q test and pairwise McNemar tests with Holm adjustment. Results: Top-5 accuracy ranged from 70% to 86% across models, with significant overall differences (Cochrans Q = 19.257; p = 0.002). Single- diagnosis Top-1 accuracy ranged from 71.1% to 84.2%, with no significant overall difference (Q = 6.279; p = 0.28). Prioritized diagnostic accuracy ranged from 56% to 72%, with significant overall differences (Q = 12.391; p = 0.03). No pairwise comparisons remained significant after adjustment for multiple testing. Conclusions: While LLMs frequently included the reference diagnosis among their leading suggestions, their ability to prioritize the correct diagnosis was less consistent. LLMs may serve as adjuncts for generating differential diagnoses, but further evaluations are required to establish their clinical utility.

</details>

### [Spatio-temporal analysis for identification of urban hotspots of dengue transmission in Bengaluru, India: a retrospective study](https://www.medrxiv.org/content/10.64898/2026.12.06.26369746v1)
*Chakraborty, S.; Ishtiaq, F.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.06.26369746 v1 · relevance 0.05

- **In one sentence**: A retrospective spatio-temporal study of 19,923 ward-level dengue cases in Bengaluru (2016–2019) that combines space-time scan statistics with spatial autocorrelation measures (Global Moran's I, LISA, Getis-Ord Gi*) to map persistent dengue hotspots by seasonal quarter.
- **In plain words**: Dengue is a mosquito-borne viral illness, and this paper asks where in the city of Bengaluru, India, its cases cluster over time. Using four years of case reports broken down by ward and season, the authors found that cases concentrated in a small group of wards in the central-eastern and south-eastern parts of the city, and that these clusters persisted even in low-transmission periods. They suggest these wards could be targeted for year-round monitoring and mosquito control.
- **Why it matters**: Mosquito control is costly, so knowing which neighbourhoods carry most of the risk could help health agencies spend effort where it matters most. The text does not report how well targeting these wards would work in practice, so the practical benefit is a proposal rather than a demonstrated result.
- **Background needed**: - Dengue is spread to people by Aedes mosquitoes, which breed in standing water and are common in cities.
- "Ward" is a small administrative district within a city.
- Space-time scan statistics search for areas and periods where cases are unusually high.
- Spatial autocorrelation measures ask whether nearby places tend to have similar values; Global Moran's I gives one overall score, LISA and Getis-Ord Gi* flag specific hot or cold spots.
- "Retrospective" means the study used past records rather than a new trial or prospective collection.
- Seasonal quarter means the year was split into four three-month periods.
- The abstract gives no detail on case definitions, population denominators, or climate variables, so those aspects cannot be assessed from this text alone. · level: intermediate

<details><summary>Original abstract</summary>

Background Seasonal climate variability and intra-urban heterogeneity are reshaping mosquito-borne disease transmission in rapidly urbanising cities. Dengue and other mosquito-borne febrile illnesses impose substantial health and economic burdens in low-resource settings. Bengaluru reports the highest dengue burden in southern India, yet limited fine-scale data constrain identification of transmission zones. Understanding how seasonal climate patterns interact with intra-urban ecological and socio-demographic variability is therefore essential for science-based hotspot identification and targeted, location-specific vector control. Methods We used two complementary approaches to identify high-risk zones, drawing on 19,923 dengue cases reported over four years (2016--2019) at ward level and aggregated by seasonal quarter: (i) space--time scan statistics and (ii) spatial autocorrelation methods -- Global Moran's I, Local Indicators of Spatial Association, and Getis-Ord Gi*. Results Despite inter-annual variability, dengue distribution remained both temporally structured and spatially concentrated within a small subset of wards in the central-eastern and south-eastern areas of the city, while peripheral wards showed only transient activity. Using a multi-validation approach, we identified spatial and temporal clustering of dengue risk by seasonal quarter, including persistence during low-transmission and non-seasonal periods. Conclusions Hotspot wards could be prioritised for year-round dengue surveillance and targeted <Aedes> control. Our findings support a shift from city-wide reactive surveillance to spatially focused strategies aimed at preventing broader urban spread.

</details>

## Public and global health

### [Integrating participatory music into a psychosocial support group for the mental health of Global Majority postnatal women in South East London: intervention co-development and evaluation](https://www.medrxiv.org/content/10.64898/2026.12.08.26369677v1)
*Anstee, L.; Breuer, E.; Graham, B. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.08.26369677 v1 · relevance 0.08

- **In one sentence**: A small pilot study co-developing and evaluating a music-plus-discussion group for perinatal mental health among Global Majority postnatal women in South East London, delivered with a local voluntary sector partner.
- **In plain words**: Women from Global Majority backgrounds (a term for people of Black, Asian, and minority ethnic backgrounds) in the UK have worse access to mental health care during and after pregnancy. This study built a group that mixes musical activities with facilitated discussion, designed with local women and a community charity, and tested it with 31 women over a 15-month pilot. Women's quality-of-life scores improved, and clinical-level symptoms dropped from 60% to 14% at the end, though the study had no control group and the results are preliminary.
- **Why it matters**: It addresses a documented gap in culturally informed perinatal support by centring the community being served in both design and delivery, which is a useful model for other services. The small sample, lack of a comparison group, and the "potentially beneficial" wording in the text mean the findings should be treated as early evidence rather than proof of effect.
- **Background needed**: - "Global Majority" is a term used in the UK for people who are Black, Asian, or from minority ethnic backgrounds.
- Perinatal period: the time during pregnancy and the first year after birth.
- Co-development: designing an intervention together with the people it is meant to help, rather than for them.
- Voluntary sector: non-government charities and community organisations.
- ReQoL-10: a short 10-item questionnaire measuring recovery-focused quality of life.
- Theory of Change: a planning method that maps how activities are expected to lead to outcomes.
- Reflexive thematic analysis: a qualitative method for finding and interpreting themes in interview and focus group data.
- Pilot study: a small early trial to test feasibility and acceptability before a larger study. · level: intermediate

<details><summary>Original abstract</summary>

Women from Global Majority backgrounds in the United Kingdom continue to experience mental health inequalities during the perinatal period, including lower access to services, poorer treatment quality and limited culturally informed support options. Creative interventions, such as musical activities, could offer culturally meaningful community-based support, but they are rarely developed by, with and for Global Majority women. This study aimed to co-develop and evaluate an intervention combining musical activities and facilitated discussion to support the mental health of Global Majority postnatal women living South East London, in collaboration with a local voluntary sector organisation (Mindful Mums, South East London Mind). The co-development process involved eight formative focus groups and interviews (n = 14), three participatory Theory of Change workshops (n = 16) and various stakeholder and facilitator meetings. Six cohorts of the final Tune into Motherhood intervention were delivered over a 15-month pilot to 31 women. Quantitative data was gathered on participants' demographics, Recovering Quality of Life (ReQoL-10) scores, attendance and feedback. One interview and four focus groups were held with intervention participants and facilitators (n = 12) to qualitatively explore their experiences. Women attended an average of three out of five sessions. Results showed a potentially beneficial effect of the intervention on recovery-focused quality of life (t(21) = 3.211, p = .002), as measured on the ReQoL-10. 60% of women had clinical mental health symptoms at the start of the intervention, but this reduced to only 14% of women at the end of the intervention. Descriptive statistics from the feedback forms and a reflexive thematic analysis of the qualitative evaluation data demonstrated the acceptability and diverse benefits of the group, with women feeling happier, better able to cope, less isolated, more confident and equipped with skills to use in their daily life. It was important for participants that the group was exclusively for Global Majority women, was delivered by lived experienced facilitators, involved space for discussions around culture and offered alternative mediums for expression. Several recommendations for improvement were also explored regarding visibility and marketing language. This research demonstrates the potential benefits of participatory music-based interventions that are (1) developed by, with and for Global Majority women and (2) integrated into existing voluntary sector services. Future work could consider these principles during the development of other music-based interventions for perinatal mental health.

</details>

### [Multidimensional health disparities by insurance status among adults in post-conflict Liberia: a cross-sectional study across four counties](https://www.medrxiv.org/content/10.64898/2026.12.04.26369656v1)
*OMISORE, O.; Wollor, B.; Agala, V. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.04.26369656 v1 · relevance 0.08

- **In one sentence**: A cross-sectional survey of 542 adults in four Liberian counties compares health, disability, pain, wellbeing and social participation between people with and without National Health Insurance coverage, with adjustment for demographics and county.
- **In plain words**: Liberia is rolling out a national health insurance scheme after years of civil conflict, when many people pay for care out of their own pockets. In May 2026, researchers surveyed 271 insured and 271 uninsured adults in four counties and compared their reported health, disability, pain, wellbeing and community participation. Uninsured adults reported worse results on every measure, and the gaps stayed largely the same after accounting for age, sex, education, job and county.
- **Why it matters**: Insurance coverage is a major policy lever in low-income countries, and this paper offers a multi-measure snapshot from a post-conflict setting where such evidence is scarce. Because the design is cross-sectional, it shows association only; it cannot show that insurance itself causes the differences, and the sampling was purposive rather than random, so the results may not generalise to all of Liberia.
- **Background needed**: - National Health Insurance (NHI): a government scheme in which enrolled people have part or all of their health costs covered.
- Out-of-pocket expenditure: money patients pay directly for care.
- Cross-sectional survey: data collected from many people at a single point in time; it shows patterns, not cause and effect.
- Purposive sampling: participants are chosen deliberately by researchers rather than randomly drawn from the population.
- PROMIS, WHODAS 2.0, WHO-5: standardised questionnaires measuring general health and pain, disability, and wellbeing, respectively.
- Effect size d: how far apart two group averages are, in standard-deviation units; values above 0.8 are conventionally called large. The WHO-5 value of 3.39 is unusually large, as the authors note.
- Chi-square and V: tests and a measure of strength for associations between categories.
- p<0.001: a very small probability that the difference arose by chance alone. · level: intermediate

<details><summary>Original abstract</summary>

Liberia is implementing a National Health Insurance (NHI) scheme amid a post-conflict reconstruction context characterized by high out-of-pocket expenditure, constrained health-system capacity, and substantial geographic inequality. Empirical evidence on how insurance coverage relates to multidimensional health outcomes in such settings remains limited. This study quantified disparities between insured and uninsured adults across four counties representing Liberia's geographic diversity. A cross-sectional survey was conducted in May 2026 in Montserrado, Margibi, Nimba, and Grand Gedeh counties. Adults aged [&ge;]18 years (n=542; 271 insured, 271 uninsured) were enrolled through stratified purposive sampling at health facilities and community sites. Outcomes were measured with the Patient-Reported Outcomes Measurement Information System (PROMIS) Global Health Scale v1.2 (general health, quality of life, pain), the World Health Organization Disability Assessment Schedule (WHODAS) 2.0 12-item version, and the World Health Organization-Five (WHO-5) Well-Being Index. Social health was measured with the WHODAS 2.0 social items and community-meeting attendance. Groups were compared using t-tests, chi-square tests, and regression models adjusted for age, sex, education, employment, and county. Compared with insured adults, uninsured adults reported more severe pain (PROMIS, d=0.81), greater difficulty on WHODAS 2.0 functioning and social items (d=1.34 to 1.65) and markedly lower wellbeing (WHO-5, d=3.39); 48.0% of uninsured adults, and no insured adult, scored below the WHO-5 screening cut-off. Community-meeting non-attendance was more common among the uninsured (V=0.42). All these differences were statistically significant (p<0.001) and essentially unchanged after adjustment for socio-demographic factors and county. Insurance non-coverage is associated with profound, geographically pervasive multidimensional health disadvantage in post-conflict Liberia. The disparities were unusually large for population health research (WHODAS item-level d=1.34 to 1.65; wellbeing d=3.39); the cross-sectional design cannot establish causation. Findings support inclusive NHI design (informal-sector enrollment pathways; integrated mental-health benefits) and prioritization of Nimba and other geographically disadvantaged counties.

</details>

## Psychiatry and neurology

### [Normobaric Hyperoxia Combined with Intravenous Thrombolysis in Patients with Acute Ischemic Stroke](https://www.medrxiv.org/content/10.64898/2026.12.07.26369812v1)
*Tan, Z.; Liang, Y.; bian, h. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.07.26369812 v1 · relevance 0.12

- **In one sentence**: A protocol for OPENS-3, a planned multicenter, randomized, open-label, blinded-endpoint trial testing normobaric hyperoxia (breathing high-oxygen air through a mask at normal air pressure) added to standard intravenous thrombolysis in 1,230 acute ischemic stroke patients, with the 90-day utility-weighted modified Rankin Scale as the primary outcome.
- **In plain words**: Ischemic stroke happens when a clot blocks blood flow to part of the brain, and the standard first treatment is a clot-dissolving drug given through a vein. This text describes a planned study that tests whether giving patients extra oxygen through a face mask, on top of that drug, helps them recover better. The text describes only the study design; it does not report any results.
- **Why it matters**: Brain tissue that is starved of oxygen is a central problem in stroke, so a low-cost add-on that might improve oxygen supply is worth watching. The text does not show whether the approach works, so its value depends on the results, which are not given here.
- **Background needed**: - Acute ischemic stroke: a stroke caused by a blocked blood vessel in the brain.
- Intravenous thrombolysis (IVT): a clot-dissolving drug given into a vein, usually within a few hours of symptoms starting.
- Normobaric hyperoxia (NBO): breathing oxygen-enriched air at normal atmospheric pressure, not in a pressure chamber.
- Randomized controlled trial: patients are assigned to treatment groups by chance so the groups can be fairly compared.
- PROBE design: open-label, meaning doctors and patients know which treatment is given, but the outcome assessors are blinded to it.
- Modified Rankin Scale (mRS): a 0 to 6 scale of how dependent a person is after stroke; the utility-weighted version gives each level a value reflecting how good that state is.
- Intention-to-treat: results are analyzed by the group patients were originally assigned to, regardless of what they actually received. · level: research-level

<details><summary>Original abstract</summary>

OPENS-3 is a prospective, multicenter, randomized, controlled, open-label, blinded-endpoint (PROBE) trial involving 1,230 patients with acute ischemic stroke, designed to evaluate the efficacy and safety of normobaric hyperoxia (NBO) combined with standard intravenous thrombolysis (IVT). Participants were randomized in a 1:1 ratio to receive NBO or control treatment. The primary outcome is the utility-weighted modified Rankin Scale (UW-mRS) score at 90 days. Efficacy analyses will follow the intention-to-treat principle, with prespecified statistical methods for primary and secondary outcomes, safety outcomes, and missing data. The trial is registered at ClinicalTrials.gov (NCT05965687).

</details>

### [Feasibility of Home Based LSVT BIG Training on Quality of Life and Motor Function in Patients with Parkinson's Disease:A Randomized Controlled Feasibility Trial](https://www.medrxiv.org/content/10.64898/2026.12.06.26369763v1)
*Xiu, L. X.; Xu, X. J.; Dong, X. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.06.26369763 v1 · relevance 0.11

- **In one sentence**: A single-center randomized feasibility trial (72 patients with Parkinson's disease, 8 weeks) testing home-based LSVT BIG training augmented with a smartphone app giving real-time movement-amplitude feedback and brief remote therapist guidance, versus a conventional home exercise program.
- **In plain words**: Parkinson's disease often makes people shrink their movements without noticing, so exercises done at home tend to lose their effect. This study tested whether a home version of a big-movement exercise program, paired with a phone app that shows how large each movement is and short daily online coaching, could be carried out and help. Compared with a standard home exercise routine, the group using the app scored better on a motor-function scale, walked faster, reported better quality of life, and stayed in the program more often.
- **Why it matters**: Home-based rehabilitation is a practical way to keep people with Parkinson's active between clinic visits, and the study targets a specific reason home practice fails: patients misjudge how small their movements have become. The text presents the results as hypothesis-generating from a small feasibility trial, so they justify larger confirmatory studies rather than establishing that the approach works.
- **Background needed**: - Parkinson's disease is a progressive neurological condition affecting movement; UPDRS III is a standard clinical scale of motor symptoms (lower is better).
- LSVT BIG is an established exercise program that trains patients to make large, deliberate movements ("amplitude-based" training).
- A randomized controlled trial assigns people by chance to groups to compare outcomes; a feasibility trial checks whether the study design, recruitment, adherence and tools work before a full efficacy test.
- Cohen's d is a standardized effect-size measure; values around 0.8 or above are usually considered large.
- Intention-to-treat analyzes everyone as originally assigned; per-protocol analyzes only those who followed the protocol. Last-observation-carried-forward fills in missing data by repeating the last value, which can bias results.
- PDQ-39 is a 39-item questionnaire on quality of life in Parkinson's disease. · level: intermediate

<details><summary>Original abstract</summary>

Background:The LSVT BIG program is among the most effective amplitude based exercise interventions for Parkinson's disease(PD),yet its home based implementation has repeatedly fallen short of supervised results.A central reason is a perceptual one:many patients with PD cannot accurately sense how much they are shrinking their movements,so unsupervised practice drifts back toward sub therapeutic amplitude.Objective:This feasibility trial asked whether a home based LSVT BIG protocol,augmented by a smartphone application(APP)providing real time amplitude monitoring and by brief daily online therapist guidance,could close this amplitude perception gap and yield clinically meaningful gains in motor function and quality of life.Methods:In this single center,prospective,parallel group randomized controlled feasibility trial,72 patients with idiopathic PD(Hoehn Yahr stages I-III,aged 50-80 years)were randomly assigned 1:1 to an experimental group receiving 8 weeks of home based LSVT BIG training with APP based real time amplitude feedback,15 minutes of daily online therapist guidance,and face to face reviews every 2 weeks,or to a control group receiving a conventional home exercise program with biweekly telephone follow up.The primary outcome was change in the motor section of the Unified Parkinson's Disease Rating Scale(UPDRS III)from baseline(T0)to post intervention(T1);secondary outcomes were the 10 meter walk test(10MWT),the 39 item Parkinson's Disease Questionnaire(PDQ 39),adherence,dropout,and user satisfaction.Assessments were repeated at 1 month follow up(T2).Analyses followed the intention to treat(ITT)and per protocol(PP)principles,with last observation carried forward imputation.Results:At T1 the experimental group scored better than the control group on UPDRS III(18.23{+/-}5.01 vs.25.34{+/-}6.12,P<0.001,Cohen's d=1.28,95%CI 0.73-1.83),10MWT(7.96{+/-}1.95 vs.10.43{+/-}2.46 s,P<0.001,d=1.05,95%CI 0.52-1.58),and PDQ 39 total score(25.1{+/-}7.8 vs.35.9{+/-}8.4,P<0.001,d=1.08,95%CI 0.54-1.62).During follow up the experimental group continued to improve(UPDRS III 15.67{+/-}4.45 at T2,P<0.05 vs.T1)while the control group plateaued.Training compliance was higher(94.4%vs.66.7%,{chi}2=8.741,P=0.003)and dropout lower(5.6%vs.22.2%,{chi}2=4.153,P=0.042)in the experimental group,and mean APP satisfaction was 83.3{+/-}7.5.No serious adverse events occurred in either group.Conclusion:In this feasibility setting,home based LSVT BIG training supported by smartphone based real time amplitude feedback and remote therapist guidance was feasible,well tolerated,and associated with large,sustained improvements in motor function and quality of life.The findings are hypothesis generating and justify multi center,confirmatory randomized trials with longer follow up and attention matched comparators.

</details>

## Oncology

### [AI-driven ambispective analysis and constrained optimization of phase 3 oncology trial eligibility using historical protocols and real-world patient data](https://www.medrxiv.org/content/10.64898/2026.12.07.26369707v1)
*Zhao, K.; Lin, C. Y.; Ali, S. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.07.26369707 v1 · relevance 0.06

- **In one sentence**: ASPECT, an AI framework combining mining of historical trial protocols, simulated enrollment using real-world patient records, and constrained multi-objective optimization, is applied to redesign eligibility criteria for 249 Phase 3 oncology trials.
- **In plain words**: Cancer clinical trials often struggle to enroll enough patients, partly because their rules about who can join are very strict. This paper describes an AI tool called ASPECT that studies those rules using old trial protocols and records from real patients, then suggests looser rules that would let more people in while keeping safety risks in check. In the authors' simulations, most real patients would have been excluded by typical rules, and in one example trial the simulated enrollment rose sharply under the suggested changes.
- **Why it matters**: Trials that fail to recruit waste time and money and can leave treatments untested in the people who would actually use them, so the question of how eligibility rules shape enrollment matters. The results are simulations and model predictions rather than actual trial outcomes, so they show a possible direction for redesign rather than proof that the revised criteria would work in practice.
- **Background needed**: - Eligibility criteria: rules such as age, lab values, or prior treatment that decide who can join a trial.
- Phase 3 trial: a large late-stage study comparing a treatment against the standard care to test whether it works.
- Accrual / enrollment: the process of recruiting enough participants; many trials miss their targets.
- Primary efficacy endpoint: the main measure of whether the treatment worked; the trials discussed did not meet it.
- Real-world patient data: health records collected outside controlled studies (here, the All of Us research database).
- Multi-objective optimization: a method for balancing several goals at once, here more enrolled patients versus a limited safety risk.
- Simulation: a computer model that estimates outcomes under different rules; it is not a real trial.
- Ambispective: combining looking back at past records with following patients forward in a simulated setting. · level: research-level

<details><summary>Original abstract</summary>

Clinical trial eligibility criteria define study populations in oncology, yet their impact on real-world inclusion remains poorly quantified. A previous study showed that up to 71% of NCI-sponsored Phase 3 cancer trials failed to meet accrual goals, often because of restrictive eligibility criteria. Here, we present ASPECT, an AI-driven ambispective framework that integrates retrospective semantic mining of historical protocols, prospective simulation using real-world patient data, and clinically constrained multi-objective optimization (MOO) to support evidence-based eligibility redesign. Applied to 249 Phase 3 oncology trials spanning five cancer types, with reference to 1,937 historical trials and 20,126 real-world patients, ASPECT showed that frequently used criteria were not associated with improved recruitment efficiency and changed little over two decades. On average, 86% of real-world patients were excluded in simulations using the All of Us patient database, driven by a small subset of highly exclusionary rules, with older adults disproportionately affected. In the ATLANTIS Phase 3 case study, which did not meet its primary efficacy endpoint, constrained MOO increased simulated enrollment from 69 to 243 (252.2%), while the model-predicted trial-level serious-adverse-event occurrence probability remained essentially unchanged (0.989 to 0.986). Furthermore, across 10 additional Phase 3 trials that did not meet their primary efficacy endpoints, MOO produced a mean increase in simulated enrollment of 654.3%, while the model-predicted serious-adverse-event occurrence probability decreased in nine trials and increased slightly in one. These findings offer a practical pathway toward more inclusive, evidence-based oncology trial design.

</details>

## Health informatics and medical AI

### [A scalable pipeline for extracting structured phenotype metadata using large language models with few-shot prompting](https://www.medrxiv.org/content/10.64898/2026.11.05.26367376v1)
*Murray, M. R.; Ho, Y.-L.; Chae, J. et al.* · `health informatics` · medRxiv doi:10.64898/2026.11.05.26367376 v1 · relevance 0.09

- **In one sentence**: The paper describes a multistep pipeline (keyword search, a classifier, LLM-based structured extraction, and manual review) for pulling computable EHR phenotype metadata from published articles, and tests the classifier and LLM stages against subject-matter-expert extractions.
- **In plain words**: Researchers who study patient groups often need precise written definitions of medical conditions, called phenotypes, that can be run against health records. Writing these by hand is slow, so this paper proposes a semi-automated way to gather them from published articles using a keyword filter, a classifier, and large language models (AI text tools), followed by a human check. The text says the team compared the AI's output with expert-extracted phenotypes for accuracy, but the abstract does not report the actual accuracy figures.</plain>
<parameter name="why">Collecting usable phenotype definitions at scale could speed up health-records research, which is why the topic is worth watching. The abstract, however, offers only a qualitative claim that the workflow is "sufficiently fast and scalable," without the numbers needed to judge how well it performs.</why>
<parameter name="background">- EHR (electronic health record): the digital medical records kept by hospitals and clinics.
- Phenotype: a defined set of traits or criteria that identify a patient group, such as people with a given disease, written so a computer can apply it to records.
- Large language model (LLM): an AI system trained on large amounts of text that can read and generate language.
- Few-shot prompting: giving an AI a handful of worked examples in the instruction so it can imitate the task without retraining.
- Classifier: a model that sorts items (here, articles) into categories such as "contains a phenotype" or "does not."
- Subject matter experts (SMEs): people with domain knowledge who produce the reference answers the AI is judged against.
- Manual review: a final human check of automated output.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

The collection of EHR phenotypes requires time and effort prohibitive to large-scale efforts. We propose an automated pipeline to collect structured phenotype metadata from printed articles at scale. Our multistep process uses a keyword search, a classification module, LLMs for structured data extraction, and concludes with manual review. We tested both the classification module and LLM stage. First, we labeled papers as containing a phenotype or not and used these labels to determine a predictive score cutoff for the classification module. To test the LLMs, we had subject matter experts extract phenotypes from papers and prompted LLMs to extract phenotypes from the same article. We compared the models' output to the SMEs' phenotypes in terms of accuracy. We show that our workflow is sufficiently fast and scalable to collect large amounts of computable phenotypes.

</details>

### [A Modular Multiagent AI Explanation Framework and Causal Association Study for Risk Analysis of Alzheimer's Disease](https://www.medrxiv.org/content/10.64898/2026.12.05.26369743v1)
*Chen, S.; Mostafa, F.* · `health informatics` · medRxiv doi:10.64898/2026.12.05.26369743 v1 · relevance 0.07

- **In one sentence**: A cross-sectional study of 2,149 adults aged 60 to 90 that compares machine learning classifiers for Alzheimer's diagnosis, explains them with SHAP, tests lifestyle associations with double machine learning, and packages these steps as a modular (non-LLM) multiagent pipeline.
- **In plain words**: Researchers used a public dataset of older adults to see how well computer models can tell who has Alzheimer's disease, and which factors drive those predictions. They also checked whether everyday lifestyle habits were linked to the disease after accounting for other differences between people. The models predicted diagnosis well, with the same few clinical measures (such as daily-living ability and memory test scores) standing out, but the lifestyle analysis did not yield clear new evidence.
- **Why it matters**: Prediction alone does not show which factors could be changed, and this paper tries to keep that distinction visible while making results explainable to individual patients. Its value is mainly methodological and it is a single, cross-sectional dataset, so any clinical use would need external validation; the paper itself does not claim it is ready for practice.
- **Background needed**: - Alzheimer's disease: the most common cause of dementia; diagnosis label is the outcome being predicted.
- Machine learning (ML) classifier: a model trained on past records to sort people into groups; performance is reported with AUROC (overall ranking ability, 1.0 is perfect) and AUPRC, sensitivity and specificity.
- LASSO, Elastic Net, Random Forest, Gradient Boosting: different statistical/ML methods for building prediction models.
- SHAP: a method that assigns each input variable a share of credit for a single person's prediction.
- Double machine learning (DML): a technique that estimates the association between an exposure and an outcome while using flexible models to adjust for other variables.
- Cross-sectional study: data collected at one point in time, so it shows association, not cause and effect.
- "Multiagent" here means a set of predefined software modules run in sequence, not autonomous AI agents or large language models. · level: intermediate

<details><summary>Original abstract</summary>

Importance: Alzheimer's disease (AD) is the leading cause of dementia worldwide and represents a major public health challenge. Although machine learning (ML) models can achieve strong predictive performance, prediction alone does not distinguish clinical predictors from potentially modifiable factors. Clinical translation therefore requires transparent risk stratification, individualized explanation, and integration of complementary statistical, predictive, and causal association analyses within an interpretable framework. Objective: To develop and validate ML models for AD classification, identify global and patient-specific determinants using explainable artificial intelligence (XAI), evaluate covariate-adjusted associations of lifestyle exposures using double machine learning (DML), and integrate these components within a modular multiagent analytical framework. Methods: This cross-sectional study analyzed a publicly available dataset of 2,149 individuals aged 60 to 90 years. The primary outcome was binary AD diagnosis. Model performance was evaluated using AUROC, AUPRC, sensitivity, specificity, precision, F1 score, and accuracy. Risk factor analyses incorporated LASSO, Elastic Net, Random Forest, Gradient Boosting, and SHAP. Cross fitted DML with Random Forest nuisance models evaluated lifestyle-related associations. The multiagent framework comprised coordinated analytical modules for data preprocessing, model development and evaluation, risk factor identification, explainability, and causal-association assessment; these modules were predefined computational components rather than autonomous or large language model--based agents. Results: Gradient Boosting achieved the highest predictive performance (AUROC, 0.946; 95 % CI, 0.92 to 0.97; AUPRC, 0.938), while Random Forest demonstrated comparable discrimination (AUROC, 0.943; 95 % CI, 0.91 to 0.97) and the highest specificity (0.971). Functional Assessment, activities of daily living (ADL), MMSE, Memory Complaints, and Behavioral Problems consistently emerged as dominant predictors across ML and explainability analyses. SHAP demonstrated substantial patient-level heterogeneity despite stable global feature rankings. DML did not identify complementary evidence regarding associations between lifestyle exposures and AD related outcomes. The coordinated multiagent framework integrated population level prediction, individualized explanation, and lifestyle association evidence while preserving the distinction between predictive importance and potential modifiability. Conclusions: The framework combines population-level predictive performance with patient specific explanations and complementary lifestyle association analyses, supporting development of reproducible and clinically interpretable decision-support approaches.

</details>

## Econometrics and applied economics

### [Generalized Covariance Online Estimator and Sample Split Inference](https://arxiv.org/abs/2612.10038)
*Joann Jasiak, Aryan Manafi Neyazi* · `econ.EM` · arXiv:2612.10038v1 · relevance 0.07

- **In one sentence**: The paper proposes an online, stochastic-gradient-based estimator for dynamic nonlinear models on streaming data, together with a sample-split Generalized Covariance test whose statistic is claimed to have a known chi-squared limit for multivariate time series.
- **In plain words**: Many economic and financial models are updated as new data arrive, and re-running a full analysis on every new batch is slow. This paper describes a way to fit such models one observation at a time as data stream in, and a way to test whether the model fits, using part of the data to fit and part to check.
- **Why it matters**: Real-time estimation and testing matter for large streaming datasets, where storing everything and re-fitting is costly. The text only describes the method and says it is illustrated by simulations; it does not report how well it performs against alternatives, so its practical value is not yet established from this text alone.
- **Background needed**: - Nonlinear dynamic model: a model where current values depend on past values in a non-straight-line way, as in many time-series settings.
- Stochastic gradient descent (SGD): an iterative method that updates an estimate a little with each new observation instead of using all data at once.
- Generalized covariance (GCov) test: a statistical test checking whether model residuals are unrelated across time and variables; here it is adjusted so its reference distribution is known.
- Chi-squared distribution: a standard reference distribution used to judge how surprising a test statistic is.
- Sample splitting: dividing data into a training part (for fitting) and a test part (for checking), which here partly overlap.
- Multivariate time series: several variables recorded repeatedly over time. · level: research-level

<details><summary>Original abstract</summary>

We introduce a Generalized Covariance Online (GCovOnline) estimator with Stochastic Gradient Descent (SGD) algorithm for the estimation of dynamic nonlinear models from streaming and potentially large datasets in real time. For online inference, we propose a sample split-based Generalized Covariance (GCov) test with a test statistic computed from partially overlapping training and test sets. In application to collected and stored datasets of observations on multivariate time series, this method provides GCov test statistics with a known limiting $\chi^2$ distribution for any consistent estimator of the model. In online applications to streaming data, the sample split improves the inference and adjusts the online GCov test statistic for departures from the limiting $\chi^2$ distribution. The approach is illustrated by simulations.

</details>

### [Exposed does not mean hosed: understanding AI potential at work](https://arxiv.org/abs/2612.11288)
*Morgan R. Frank, Daniel Rock, Matthew Beane et al.* · `econ.GN` · arXiv:2612.11288v1 · relevance 0.07

- **In one sentence**: A Perspective that critiques how AI exposure measures of occupations are built and communicated, diagnosing four failure modes and proposing better measurement, a research agenda linking exposure to adoption and job outcomes, and reading guidance for policymakers.
- **In plain words**: Many media and policy discussions treat "AI exposure" scores for jobs as proof that AI will eliminate those jobs. This paper argues that such scores only show where work could change, not whether, when, or how it will change. The authors identify four problems in how these scores are made and described, and suggest better approaches, such as measuring work as a set of activities and giving uncertainty ranges, plus a research agenda and guidance for reading the evidence.
- **Why it matters**: Exposure scores are widely cited in debates about AI and employment, so how they are interpreted affects public and policy expectations. The text does not report new empirical results, so its value rests on the critique and proposed agenda rather than on measured findings.</why>
<parameter name="background">- "AI exposure" usually means how closely an occupation's tasks overlap with what AI systems can currently do; it is a measure of possibility, not a prediction.
- Occupation-level measures often rely on task lists or job descriptions, so choices about how work is represented shape the result.
- "Adoption" means how far and how fast firms and workers actually use a technology, which is a separate question from capability.
- Uncertainty intervals show a plausible range around an estimate rather than a single number.
- Wages, employment and training needs are downstream outcomes that exposure alone does not forecast.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

AI exposure measures are widely cited in media and policy discussions as evidence that AI will eliminate jobs, but this reading goes well beyond what they show. Exposure indicates where work could change, not whether, when or how change will occur. In this Perspective, we diagnose four failure modes in how exposure is measured and communicated: ambiguity about what is being measured, unquantified uncertainty, restrictive representations of work and the omission of adoption context. We describe what better measurement looks like, including activity-based representations of work, continuous semantic measures of how closely tasks overlap with AI capabilities, and uncertainty intervals. We then set out a research agenda linking exposure to adoption, task change, job restructuring and job loss, and offer guidance for policy makers and the public on reading exposure evidence. Exposure measures are valuable inputs to downstream analysis, but they are not stand-alone forecasts of wages, employment or training needs.

</details>

## Economic theory

### [Monopoly Pricing when Consumers Use a Misspecified Model](https://arxiv.org/abs/2612.09213)
*Parco Wong* · `econ.TH` · arXiv:2612.09213v1 · relevance 0.05

- **In one sentence**: A monopolist facing consumers who evaluate quality with a misspecified utility model and learn from market outcomes studies screening with Berk-Nash equilibrium beliefs and worst-case equilibrium payoffs.
- **In plain words**: This paper asks what happens when buyers judge a product's quality using a simplified, slightly wrong model of how they value it, and they correct that model by watching what the market does. A single seller chooses prices knowing this. The author finds that the wrong model can make it best for the seller to offer one low-quality product that all buyers take, and that this can earn the seller more than it would if buyers understood quality correctly.
- **Why it matters**: It shows that a seller can gain from consumers' mistaken beliefs, which matters for pricing and product-design policy. The text gives only the abstract, so the scope and robustness of the result are not clear from here; it appears to link screening theory with learning models of misspecified beliefs.
- **Background needed**: - Screening: a seller offers a menu of products or prices so that different buyer types choose different options.
- Monopoly pricing: a single seller sets prices without competition.
- Misspecified model: a belief about how the world works that leaves out or distorts part of the true structure.
- Berk-Nash equilibrium: a solution concept where beliefs are the best fit, within the wrong model, to the data that feedback generates.
- Vanishing experimentation: learning from the market slows down over time, so beliefs settle.
- Pooling: different buyer types end up choosing the same product.
- Incentive compatibility: each buyer type prefers the option meant for it. · level: research-level

<details><summary>Original abstract</summary>

Consumers often evaluate product quality using a misspecified utility model and learn from market feedback. I study a monopolist's screening problem in which consumers' beliefs are determined by a Berk-Nash fit under vanishing experimentation, while the monopolist chooses prices based on the worst equilibrium payoff. Misspecification can make pooling on the low-quality product optimal and raise profit above the correctly specified benchmark. The examples show how the perceived incentive-compatible markup and the dispersion of perceived utility across equilibrium purchases shape profit.

</details>

### [The Calculus of Majority Correctness under Organized Influence and Peer Communication](https://arxiv.org/abs/2612.11534)
*Dan Braha, Marcus A. M. de Aguiar* · `physics.soc-ph` · arXiv:2612.11534v1 · relevance 0.04

- **In one sentence**: Extends Condorcet's majority-correctness framework to a zealot-contrarian voter model in which peer communication and two competing camps (public-interest vs. rent-generating) shift individual and majority correctness, with stationary vote-count results for fully mixed electorates and network simulations.
- **In plain words**: This paper studies how a group vote can go wrong when voters are pushed by organized lobbying and by their peers, rather than relying on their own private information. The authors use a model where some voters are fixed partisans (zealots), others tend to oppose whatever their peers say (contrarians), and voters copy or resist peer positions. They find that peer communication pulls the chance of a correct majority toward one half, which hurts when the influence favors the public-interest option and only partly limits capture when it favors the rent-seeking option.
- **Why it matters**: It addresses a practical question about whether majority voting reliably picks the better option when influence campaigns and social networks shape votes. The text does not indicate links to specific policy or applied settings beyond the general framing, so its wider relevance is unclear from the abstract alone.
- **Background needed**: - Condorcet jury theorem: a classic result that majority votes of independent, better-than-chance voters tend to be correct; this paper drops the independence and private-information assumptions.
- Majority correctness: the probability that the majority picks the better alternative.
- Zealots and contrarians: voters who always hold a fixed position, or who tend to take the opposite of their peers.
- Stationary distribution: the long-run pattern of vote counts that the model settles into over time.
- Fully mixed electorate: a setting where every voter is equally likely to interact with every other voter.
- Rent-generating alternative: an option that benefits a special interest at the public's expense.
- Complete graph limit: the limiting case of a network where everyone is connected to everyone, used to study large electorates. · level: research-level

<details><summary>Original abstract</summary>

We extend the Condorcet majority-correctness framework to decisions influenced by organized advocacy and peer communication, without independent private information. Our zealot--contrarian voter model allows decision makers to imitate or oppose positions promoted by peers and competing camps supporting public-interest and rent-generating alternatives. For fully mixed electorates, we derive the stationary vote-count distribution and establish that majority rule amplifies individual voters' tendency toward either alternative, despite dependence among votes. Compared with a no-peer-interaction benchmark, peer communication moves majority correctness toward one half. It reduces correctness when organized influence and voters' responses favor the public-interest alternative, but partially limits capture or backlash when they favor the rent-generating alternative, without reversing that disadvantage. With camp weights held fixed as a fully mixed electorate grows, individual and majority correctness converge to one half under every fixed departure from full conformity. Under full conformity, the stronger camp's advantage persists. Network simulations show that greater independence among votes can improve or worsen majority correctness depending on which alternative the influence process favors. The electronic supplementary material extends the analysis through five numerical studies of influence and network structure and derives complete graph limits when camp influence grows with electorate size. These findings clarify how organized influence, behavioral responses, and communication networks jointly affect collective decisions.

</details>

## Game theory and algorithmic economics

### [Stand-By Transactions: A Counter-Side to Priority Gas Auctions on Arbitrum One](https://arxiv.org/abs/2612.08631)
*Duanyang Dan Guo (TLM Labs), Fan Zhang (Yale University), Brian Zhu (Columbia University)* · `cs.GT` · arXiv:2612.08631v1 · relevance 0.08

- **In one sentence**: The paper proposes "stand-by" transactions on Arbitrum One that receive a rebate, extending the priority-fee scale below zero, and claims proofs that they displace no normal transaction and keep the fee mechanism's windows, reserve, and participants safe.
- **In plain words**: On Arbitrum One, a network that processes transactions for the Ethereum blockchain, users who pay extra to jump the queue can get stuck or priced out when the base fee spikes, and some may leave for another chain. This paper proposes letting some senders volunteer to wait through a spike in exchange for a rebate, so their priority fee can go negative. The text says the design splits gas into metered gas, which sets the base fee as today, and a capped unmetered "stand-by" share that fills spare room.
- **Why it matters**: It tries to address a fee-market problem where only bidding upward is possible, which matters for how rollups price congestion. The text does not show real-world deployment or measured effects, so how well it works in practice is unclear.
- **Background needed**: - Rollup (Layer 2): a chain that runs transactions off the main blockchain and posts results back to it, here Arbitrum One on Ethereum.
- Gas: the unit of computational work a transaction uses; senders pay per unit.
- Base fee: a network-wide per-unit price that rises and falls with demand.
- Priority fee (tip): an extra amount a sender pays to be processed earlier; a priority gas auction is a race of rising bids to go first.
- Rebate: a payment back to the sender; here it is capped at a fraction of the base fee.
- Quota and window: a limit on how much unmetered stand-by gas is allowed within a time period, meant to keep it within a target.
- Reserve: a pool of funds that pays the rebates.
- Mechanism design: the study of rules for how participants act and pay, including proofs about incentives and outcomes. · level: research-level

<details><summary>Original abstract</summary>

Under Arbitrum One's priority gas auction, a sender's effective priority fee lies in $[0,\infty)$: it can bid without limit to go earlier, but the scale stops at zero, so none can offer to go later for a lower price. Because the base fee is volatile, with spikes, a sender that could wait but cannot afford a spike is priced out and may move to another chain. We extend the scale below zero. Stand-by transactions run after every normal transaction and, when held through a spike, are paid a rebate of up to a fraction $\zeta < 1$ of the base fee $b$, so their effective priority fee lies in $[-\zeta b, 0]$. To our knowledge this is the first scheme that gives an L2 rollup's priority fee a negative side. It rests on dividing gas into two camps: metered gas, from normal transactions, sets the base fee as today; unmetered stand-by gas does not, and is limited to a quota of the slack metered gas leaves. Stand-by senders are the counter-side to priority bidders: they supply slack when it is scarce, and the rebate pays them for it. We prove that stand-by transactions displace no normal transaction: every block has the same base fee and the same normal transactions, in the same order, with the same tips and execution, as the same block, from the same history, without stand-by transactions, under any demand. We also prove that the quota keeps every window within its target, that the reserve cannot be drained at a profit, and that no party is worse off in any block, given its history.

</details>

### [A Two-Sided Market for Priority after a PropAMM Update on Ethereum: Empirical Evidence and Design](https://arxiv.org/abs/2612.08618)
*Duanyang Dan Guo, Fan Zhang, Brian Zhu* · `cs.GT` · arXiv:2612.08618v1 · relevance 0.07

- **In one sentence**: An empirical study of a market-maker-quoted on-chain exchange (PropAMM) on Ethereum, measuring what takers pay in spread and builder payments and proposing a builder-run auction for execution priority after a maker quote update.
- **In plain words**: Some decentralized exchanges on Ethereum let a market maker post prices that block builders then place into a block before the trades that use them. The paper looks at about 93,000 fills over 30 days, finding that a quiet single-swap trade costs about 1.04 basis points in total (spread plus payment to the builder), and that trades placed later after the update tend to cost more in execution. It then proposes an auction where traders bid for early position and traders willing to wait are paid a rebate.
- **Why it matters**: It shows how block-building payments and trade ordering shape what ordinary traders pay on-chain, and it offers a concrete mechanism design for sharing that value. The text does not show how the proposal would perform in practice, so its real-world effect remains untested.
- **Background needed**: - Ethereum: a public blockchain where transactions are grouped into blocks by "builders."
- Automated market maker (AMM): an on-chain exchange where trades execute against pooled prices rather than a traditional order book.
- PropAMM: a venue where a market maker signs and posts its own quotes, which are then used by incoming trades.
- Block builder: the party that assembles a block and decides transaction order; takers can pay builders to include and prioritize their transactions.
- Basis point (bp): one hundredth of a percent; 1.04 bp is about 0.0104%.
- Spread: the gap between the price a trader gets and a reference price.
- Priority/ordering: the position of a trade relative to others in the same block, which can affect its price.
- Mechanism design: designing rules (here, an auction) so participants' choices produce a chosen outcome. · level: research-level

<details><summary>Original abstract</summary>

A PropAMM is an on-chain trading venue where the market maker provides quotes to incoming orders through signed updates. On Ethereum, block builders place the maker's latest quote update ahead of the swaps that use it. Over 30 days and nearly 93,000 fills, we measure what takers pay on Ethereum, with a decoder we build and release as open source. For quiet flow, a single-swap transaction costs 0.47 bp in spread and 0.57 bp in builder payments, for a combined cost of 1.04 bp, below costs for similar flow on Uniswap v3 for trades under \$100,000. A trade's position after the update matters for both execution prices and builder payments: a later fill's execution cost rises by 0.08 to 0.66 bp, depending on the venue, per \$10,000 traded ahead of it. Across neighboring fills, the earlier transaction pays the builder more in 44% of pairs examined and less in 25%. One payment to the builder buys both inclusion and priority, so a taker that trades later can at best pay less; it is never paid for waiting. We propose a market for execution priority after a maker update, run by the builder under rules the maker publishes. Takers valuing early positions place bids for priority, while takers willing to trade later post a minimum rebate they would accept for giving up priority. The bids fund the rebates, so takers that wait are paid for it, and the builder keeps the rest. The auction can run alongside existing builder arrangements, giving makers a way to reach additional builders and to negotiate the volume fee with them. We use observed payments to estimate how much additional volume an incumbent builder such as Titan would need to be better off by adopting the auction.

</details>

## Mathematical finance

### [A High-Order Compact ADI--IMEX Penalty Method for American Put Option Pricing under the Bates Stochastic Volatility Jump-Diffusion Model](https://arxiv.org/abs/2612.10106)
*Neda Bagheri Renani, Daniel Sevcovic* · `q-fin.PR` · arXiv:2612.10106v1 · relevance 0.12

- **In one sentence**: A high-order compact ADI-IMEX penalty scheme for American put prices under the Bates stochastic-volatility jump-diffusion model, with a conditional epsilon-convergence result for an auxiliary one-step penalized problem and numerical tests showing grid sensitivity and small obstacle violations.
- **In plain words**: This paper is about a numerical method for working out the fair price of an American put option, a contract that can be exercised at any time before expiry, when the underlying asset's volatility itself moves randomly and its price can jump. The authors build a fourth-order accurate computational grid scheme for this two-dimensional problem and check it on a smooth test function, on European prices against reference values, and on American prices under grid refinement. They report that the results show grid sensitivity and small violations of the finite-penalty constraint, and they state that the paper does not establish a general convergence order for the full scheme.
- **Why it matters**: Accurate American option pricing under jump and volatility models is a standard but computationally demanding task in quantitative finance, so faster or more accurate grid methods are of practical interest. The paper's own caveats are important: the convergence theory covers only an auxiliary problem under an assumed matrix condition, so it is best read as a methods study with partial theory rather than a settled improvement.
- **Background needed**: - Option: a contract giving the right to buy or sell an asset at a fixed price; an American put can be exercised any time before expiry.
- Stochastic volatility: the assumption that the asset's volatility (size of price swings) itself changes randomly over time (Heston model).
- Jump-diffusion: price model combining smooth random movement with sudden jumps (Bates model adds jumps to Heston).
- Partial differential equation on a grid: the pricing equation is solved numerically by discretizing price and volatility onto a mesh; "two-dimensional" means two state variables.
- Finite-difference and compact schemes: approximation methods for derivatives on a grid; "fourth-order" means error shrinks roughly with the fourth power of grid spacing in smooth cases.
- ADI / IMEX splitting: techniques that split the problem into simpler one-direction steps and treat some terms explicitly to save computation.
- Penalty method: enforces the early-exercise constraint by adding a large penalty term rather than an exact constraint.
- M-matrix: a matrix property that guarantees stable, sign-preserving discrete solutions; the theory here assumes it.
- Fourier inversion: a closed-form-type reference method used to check European prices. · level: research-level

<details><summary>Original abstract</summary>

We develop a high-order compact ADI-IMEX penalty method for pricing American put options under the Bates stochastic-volatility jump-diffusion model. After applying a logarithmic transformation in the asset price and reversing time, the pricing problem is formulated as a two-dimensional obstacle partial integro-differential equation. The local differential operator is discretized by a fourth-order compact finite-difference scheme, while time integration is implemented through a Douglas-type ADI splitting for the directional local terms. The nonlocal jump term is explicitly treated and the early-exercise constraint is enforced through a monotone Moreau-Yosida-type penalty formulation. At the theoretical level, we establish a conditional $\varepsilon$-convergence result for an auxiliary one-step penalized problem with fixed data, under an explicit $M$-matrix assumption on the discrete local operator. An independent smooth-function test illustrates the fourth-order spatial accuracy of the local compact operator. European Bates prices are compared with Fourier-inversion reference values, while American Heston and American Bates prices are examined through grid refinement. The results reveal grid sensitivity and small violations of finite-penalty obstacles. They do not establish a general convergence order for the complete Douglas ADI-IMEX penalty scheme.

</details>

### [Spectral pricing of Parisian options under piecewise-constant local volatility](https://arxiv.org/abs/2612.09863)
*Andrey Itkin* · `q-fin.PR` · arXiv:2612.09863v1 · relevance 0.10

- **In one sentence**: Spectral (Fourier and Chebyshev-based) numerical methods for pricing cumulative and consecutive European Parisian options under piecewise-constant local volatility, including a scalar Volterra equation for the barrier value in the consecutive case.
- **In plain words**: This paper is about a type of financial contract, a Parisian option, that pays out or is cancelled only if an asset's price stays beyond a barrier for a continuous stretch of time, not just touching it once. The authors build two computational pricing methods for this setting, where volatility (the size of price swings) depends on price level and time in a stepwise way. They report that one method is competitive with standard finite-difference and Markov chain approaches, and the other is much faster for the consecutive version of the contract.
- **Why it matters**: Parisian options are path-dependent contracts that are harder to price than standard options, so faster and accurate pricing methods matter to practitioners and to researchers in computational finance. The text does not say how widely these methods would be adopted, so their practical reach is uncertain.
- **Background needed**: - Option: a contract whose payoff depends on an asset's future price, such as a stock.
- Barrier option: an option that is switched on or off when the price crosses a set level.
- Parisian option: a barrier option where the price must stay past the barrier for a continuous period (the "window") before the knockout takes effect.
- Local volatility: a model where price swings depend on the current price level and time.
- Piecewise-constant: the volatility takes fixed values over separate bands of price and time, like steps.
- Spectral method: a numerical technique that approximates a solution using smooth basis functions such as Fourier series or Chebyshev polynomials.
- Volterra equation: an equation in which the unknown at one time depends on its past values through an integral; here it has a weakly singular kernel, meaning the integrand blows up mildly at one point and needs special handling.
- Finite-difference method: a standard numerical method that approximates derivatives on a grid.
- Comparison principle and well-posedness: mathematical guarantees that the equation has a unique, stable solution. · level: research-level

<details><summary>Original abstract</summary>

We develop spectral methods for pricing cumulative and consecutive European Parisian options under local volatility that is piecewise constant in price and time. Exploiting the layered structure of the diffusion, we propose two constructions. For cumulative contracts, Fourier transformation in occupation time combined with multidomain Chebyshev approximation reduces the pricing problem to a family of one-dimensional problems with banded spatial systems. For consecutive contracts, spectral representations of first-passage probabilities yield a scalar Volterra equation for the barrier value. We establish a comparison principle and, for zero drift, prove well-posedness of the equation and identify its unique solution with the probabilistic barrier value. We characterize the leading square-root term at the onset of possible knockout and establish regularity of the residual. A numerical scheme treating the weakly singular kernel exhibits approximately second-order temporal convergence. Both pricing constructions accommodate nonzero drift and permit computational reuse across strikes, Parisian durations and maturities. Comparisons with finite-difference and continuous-time Markov chain implementations demonstrate the competitiveness of the cumulative method and substantial computational advantages for consecutive contracts at comparable accuracy.

</details>

## Financial markets

### [FinEntity: Entity-level Sentiment Classification for Financial Texts](https://arxiv.org/abs/2310.12406)
*Yixuan Tang, Yi Yang, Allen H Huang et al.* · `cs.CL` · arXiv:2310.12406v1 · relevance 0.09

- **In one sentence**: The paper introduces FinEntity, a public dataset of financial news with entity spans annotated for positive, neutral, or negative sentiment, benchmarks BERT, FinBERT and ChatGPT on it, and includes a cryptocurrency monitoring case study.
- **In plain words**: Financial news often mentions several companies or assets in one article, and the tone toward each one can differ. This paper builds a labeled collection of financial news where each named company or financial entity is marked and tagged as positive, neutral, or negative. The authors test several existing language models on this task and show one example of using the labels to track sentiment in cryptocurrency markets.
- **Why it matters**: The authors say no public dataset existed for entity-level sentiment in finance, so this release may give other researchers a common benchmark. Its practical value for investors or analysts is suggested by the crypto case study, but the text does not report how well that monitoring works in practice.
- **Background needed**: - Sentiment analysis: automatically labeling text as positive, neutral or negative.
- Entity-level sentiment: the tone aimed at one specific named thing (e.g., a company), not the whole document.
- Annotated dataset: texts that humans have labeled with the correct answers, used to train and test software.
- BERT and FinBERT: language models pre-trained on text; FinBERT is adapted to financial text.
- ChatGPT: a general-purpose large language model, tested here as a baseline.
- Benchmarking: comparing models on the same test data to see which performs better. · level: intermediate

<details><summary>Original abstract</summary>

In the financial domain, conducting entity-level sentiment analysis is crucial for accurately assessing the sentiment directed toward a specific financial entity. To our knowledge, no publicly available dataset currently exists for this purpose. In this work, we introduce an entity-level sentiment classification dataset, called \textbf{FinEntity}, that annotates financial entity spans and their sentiment (positive, neutral, and negative) in financial news. We document the dataset construction process in the paper. Additionally, we benchmark several pre-trained models (BERT, FinBERT, etc.) and ChatGPT on entity-level sentiment classification. In a case study, we demonstrate the practical utility of using FinEntity in monitoring cryptocurrency markets. The data and code of FinEntity is available at \url{https://github.com/yixuantt/FinEntity}

</details>

### [An ISO 23053:2023 inspired framework for analysing computational models and simulations related to economics](https://arxiv.org/abs/2612.08926)
*Cristian von Matuschka* · `econ.GN` · arXiv:2612.08926v1 · relevance 0.07

- **In one sentence**: A study that applies a framework inspired by the ISO 23053:2023 standard to assess whether economics papers from 2025 on JSTOR are replicable and comparable as computational models and simulations.
- **In plain words**: Computer models and simulations are often hard to repeat or compare across studies, which makes their results harder to trust. This paper looks at economics articles published in 2025 in the JSTOR archive and asks whether they can be repeated and compared with one another. The authors report that the group of articles they examined was largely comparable and replicable, which they attribute to following standards.
- **Why it matters**: Repeatability is a central concern for computer-based research, and a standards-based check on economics papers could inform how such work is reported. The text is short and gives no detail on how the assessment was done or how many papers were examined, so the strength of the conclusion is hard to judge from it alone.
- **Background needed**: - Replicability: whether another team can repeat a study and get the same result using the same methods.
- Comparability: whether results from different studies can be meaningfully placed side by side.
- Computational model/simulation: a computer program that imitates an economic system to test ideas or predict outcomes.
- ISO 23053:2023: an international standard describing a framework for machine learning and artificial intelligence systems; the paper uses a framework inspired by it.
- JSTOR: an online archive of academic journals and books. · level: intermediate

<details><summary>Original abstract</summary>

A recent phenomenon in computational modelling is the lack of replicability and comparability of studies. The main objective of this work is to determine if the same can be determined in economic sciences circumscribed to scientific articles published during 2025 in the repository JSTOR. It is studied whether the works have replicability and comparability following a framework inspired by ISO 23053:2023. The main result is to demonstrate that the studied population possesses a high degree of comparability and replicability achieved by following standards.

</details>

## Signal processing

### [MiLAC Precoding with Multi-Level Power Constraints and Circuit Awareness](https://arxiv.org/abs/2612.08721)
*Pinjun Zheng, Yuchen Zhang* · `eess.SP` · arXiv:2612.08721v1 · relevance 0.09

- **In one sentence**: This paper designs MiLAC (microwave linear analog computer) precoders for multiuser wireless communication under per-RF-chain and per-antenna power limits, and checks whether the resulting precoders can be realized with a series-parallel LC circuit.
- **In plain words**: Wireless base stations often steer signals to several users at once using a stage of analog processing before the antennas. This paper looks at a newer way to do that stage, using a reconfigurable network of microwave circuit components instead of simple phase shifters. The authors develop two optimization algorithms for this setup, find that the ideal designs can map to circuit settings that are not physically realizable, and propose a fix along with an analysis of limited tuning resolution.
- **Why it matters**: The text positions MiLACs as a possibly more flexible alternative to conventional analog precoding, but says their practical capabilities and limits are still underexplored. The paper's main contribution is identifying an ill-conditioning problem between designed precoders and realizable circuit parameters, which is relevant to whether this hardware can be built as intended. The text does not report measured hardware results, so its practical impact remains to be seen.
- **Background needed**: - Precoding: adjusting the signals sent from multiple antennas so each user receives its own stream with less interference.
- Analog precoding: doing that adjustment in the radio-frequency hardware rather than in digital processing.
- Phase shifters and switches: the usual components used for analog precoding in conventional systems.
- Multiport microwave network: a circuit with several inputs and outputs whose behavior can be tuned by adjusting component values.
- LC circuit: a combination of inductors (L) and capacitors (C); tuning these values changes how the network behaves.
- Power constraints: limits on transmit power per radio chain and per antenna.
- Ill-conditioning: a mapping that is very sensitive to small errors, so small tuning errors can produce large deviations in the result.
- Finite-resolution tuning: the circuit components can only be set to a limited set of discrete values. · level: research-level

<details><summary>Original abstract</summary>

Microwave linear analog computers (MiLACs) have emerged as a promising approach for analog-domain signal processing and are attractive for multiuser communication precoding. Unlike conventional wireless systems that realize analog precoding using radio-frequency phase shifters or switches, MiLACs can potentially provide more flexible analog processing through reconfigurable multiport microwave networks. Nevertheless, their capabilities and limitations under realistic hardware constraints remain underexplored. To address this gap, this paper studies a MiLAC-based multiuser communication system under practical per-radio frequency chain and per-antenna power constraints while considering the circuit realizability of the underlying MiLAC components. We first develop two optimization algorithms for designing the MiLAC precoder under these constraints for both fully connected and partially connected architectures. Next, based on a series-parallel LC circuit model, we analyze the mapping from the optimized precoder to the tunable circuit parameters. Our analysis reveals an ill-conditioning issue in this mapping, where designed precoders may correspond to unrealizable circuit configurations. To address this problem, a column-phase refinement method is proposed. Furthermore, the impact of finite-resolution circuit tuning is investigated. Overall, the developed algorithms and revealed insights contribute toward the understanding and practical implementation of MiLAC-based precoding in multiuser communications.

</details>

### [Physics-Inspired Proactive Channel Sampling for Data Down Scaling in Wireless AI Model Training](https://arxiv.org/abs/2612.08665)
*Ridong Li, Zhaoyang Zhang, Zirui Chen et al.* · `eess.SP` · arXiv:2612.08665v1 · relevance 0.09

- **In one sentence**: A measurement-free, physics-informed method that uses coarse city maps and multipath-feature similarity to pick a small, diverse set of locations for collecting wireless channel training data, evaluated on 16 urban scenarios with three neural network architectures.
- **In plain words**: Training AI models for wireless communication needs large amounts of channel data, which is expensive to collect. This paper proposes choosing which locations to measure in advance, using public rough maps of buildings and a physics-based estimate of how radio signals travel, so that a smaller set of places still represents the variety of channels well.
- **Why it matters**: Reducing the amount of measured data needed to train wireless AI could lower the cost of building such systems, which matters for future cellular networks. The text reports a reduction of more than 10 dB in 95th-percentile error at moderate budgets, but the details behind that figure are not given here, so its strength is hard to judge from this summary alone.
- **Background needed**: - Channel data: measurements of how a radio signal changes as it travels from a transmitter to a receiver, shaped by buildings and reflections.
- Multipath: a signal arriving along several paths after bouncing off surfaces.
- Heavy-tailed distribution: a few rare, extreme cases dominate, so typical samples alone can miss them.
- NMSE (normalized mean squared error): a standard error measure for channel prediction; lower is better. A 10 dB drop means the error power falls about tenfold.
- 95th-percentile error: the error level that 95% of cases fall below, used to capture poor-performing cases.
- Greedy selection: picking items one at a time by the best immediate gain, with randomness added here.
- Generalization: how well a model trained in some scenarios works in new ones. · level: research-level

<details><summary>Original abstract</summary>

In learning-based wireless communication tasks like predictive or generative channel acquisition, the effective training of AI models usually calls for scaling up in training data due to the complex heavy-tailed distribution of channel data in practical scenarios, especially when generalization across different scenarios is required. This brings unaffordable costs of both data collection and model training. In this paper, we propose a physics-inspired measurement-free proactive sampling framework for channel data collection for wireless AI model training, motivated by the fact that, local similarity among physical scenarios usually means certain similarity in channel characteristics and thus collecting data from some diverse and representative locations may help to scale down the training dataset. Specifically, we utilize publicly available coarse environmental maps to extract the geometric features, with which we further explore a set of location-dependent multipath propagation features under given system configurations. Based on these features, a physically interpretable multipath-feature similarity metric is constructed to characterize the channel structural resemblance across locations. Then a representative sampling problem is formulated as a cardinality-constrained tail-aware similarity-coverage problem, and a stochastic greedy selection heuristic is used to exploit the locality of channel similarity. Experiments over 16 urban scenarios and three mainstream neural network architectures with different training-data budgets demonstrate that, our proposed approach significantly improves both the sampling efficiency and the multi-scenario generalization in comparison with conventional sampling strategies. In particular, it reduces the 95th-percentile NMSE by more than 10 dB at moderate sampling budgets, without any pre-collected measurement to supervise the sampling.

</details>

## Audio and speech

### [Speak Better via Simultaneous Listening and Speaking in Unified Decoder-Only LLMs](https://arxiv.org/abs/2612.10604)
*Chung Tran, Bagus Tris Atmaja, Sakriani Sakti* · `eess.AS` · arXiv:2612.10604v1 · relevance 0.09

- **In one sentence**: Proposes a Unified Speech Chain, a single decoder-only LLM that handles both text-to-speech and speech recognition over token sequences, plus a multi-stage self-training loop that uses unpaired text and speech, evaluated in low-resource settings.
- **In plain words**: Modern voice generators (text-to-speech, or TTS) need huge amounts of recorded speech to sound natural, which leaves many languages with little data behind. This paper argues that training a system to also do the reverse task, turning speech back into text (speech recognition), helps the speaking side improve. The authors put both tasks inside one language-model-style network instead of two separate systems, and report that this makes generated speech easier to understand in low-resource settings.
- **Why it matters**: Low-resource languages are often left out of speech technology because data collection is expensive, so approaches that get more from less data matter. The text reports lower word and character error rates for TTS, but the summary gives no exact figures, so the size of the gain is not clear from this text alone. It builds on the earlier Machine Speech Chain idea, and the unified design is meant to remove the complexity of running two models.
- **Background needed**: - Text-to-speech (TTS): software that turns written text into spoken audio.
- Automatic speech recognition (ASR): software that turns spoken audio into written text; the reverse of TTS.
- Decoder-only LLM: the type of large language model that generates output one token at a time; here speech and text are both converted into tokens.
- Tokens: small units (pieces of words or sound codes) that the model reads and produces.
- Word/character error rate: the share of words or characters a recognizer gets wrong; used here as a proxy for how intelligible generated speech is.
- Machine Speech Chain: a prior idea where TTS and ASR models train each other in a loop.
- Unpaired data: text without matching audio, or audio without transcripts.
- Low-resource: languages or settings with little labeled data. · level: research-level

<details><summary>Original abstract</summary>

Large Language Models (LLMs) have recently revolutionized text-to-speech (TTS), enabling natural, high-fidelity synthesis. Yet systems like CosyVoice2 and Spark-TTS need over 100,000 hours of training data, limiting low-resource languages. We argue that for TTS to "speak better," the solution is not just adding data but training with its "listening" counterpart-automatic speech recognition (ASR). Prior work on the Machine Speech Chain (MSC) shows joint TTS-ASR training improves low-resource performance but relies on two separate models and complex pipelines. To address this, we propose a Unified Speech Chain (USC), a decoder-only LLM that processes text and speech as token sequences within a single architecture. We further introduce a Multi-Stage Chain Loop (MSCL) that leverages unpaired and unlabeled text and speech for self-improvement. Extensive experiments in low-resource settings show USC significantly improves TTS intelligibility, lowering word and character error rates, while MSCL further exploits unlabeled data, yielding additional gains.

</details>

### [Modality-Decoupled Activation Steering for Hallucination Reduction in Audio-Visual Large Language Models](https://arxiv.org/abs/2612.10491)
*Ziqi Zhou, Yuxin Guo, Zengrui Jin et al.* · `cs.SD` · arXiv:2612.10491v1 · relevance 0.08

- **In one sentence**: MDAS proposes computing separate audio and visual activation-steering vectors, built from SelfCheckGPT-style pseudo-pairs without reference labels, and combining them with layer-specific weights per input to reduce hallucinations in audio-visual LLMs.
- **In plain words**: Large AI models that handle both sound and video sometimes describe things that are not actually in the clip, such as hearing a sound that never happened or seeing an object that isn't there. This paper proposes a way to nudge the model's internal workings toward more accurate answers, handling the audio and the video problems separately instead of with one general correction. The authors report consistent gains over a single-correction approach on question-answering and open-ended description tests.
- **Why it matters**: Hallucination is a main obstacle to trusting multimodal AI, and separating the audio and visual causes may be a more targeted fix than one shared correction. The text reports results on two benchmarks but gives limited detail, so how broadly the gains hold is unclear.
- **Background needed**: - Large language models (LLMs) generate text; "audio-visual" versions also take sound and video as input.
- Hallucination: confident output that is not supported by the input.
- Activation steering: adding a learned direction to a model's internal signals during inference to shift its behaviour, without retraining.
- SelfCheckGPT: a method that detects made-up content by checking whether a model's sampled answers agree with each other, used here to build pairs of accurate and inaccurate examples without human labels.
- Benchmarks named: AVHBench (question answering) and DVDBench (open-ended descriptions).
- The "13% relative improvement" is a percentage gain relative to the baseline score, not a percentage-point gain. · level: research-level

<details><summary>Original abstract</summary>

Hallucination remains a critical challenge in audio-visual large language models (avLLMs). Existing activation steering methods typically employ a single correction vector, which cannot distinguish between hallucinations originating from the visual modality and those originating from the auditory modality. In this paper, a Modality-Decoupled Activation Steering (MDAS) framework is proposed for hallucination reduction. MDAS computes steering vectors for audio and visual modalities separated, using a reference-free pseudo-pair construction procedure based on SelfCheckGPT. Moreover, MDAS adopts a layer-specific weighted combination at inference time to apply steering vectors of different modalities at different layers with different strengths based on the modality bias of each input sample. Experiments were performed across both question-answering and open-ended description tasks on AVHBench and DVDBench, respectively. Results showed consistent improvements with MDAS over single-vector steering baselines across all tasks and evaluation metrics. In particular, MDAS achieved a 13% relative improvement on DVDBench description tasks when checked against the reference description compared to the single-vector baseline.

</details>

## Control systems

### [Data-Driven Model Predictive Control for Distributed Markov Jump Systems with Unknown Time-Varying Transition Probabilities](https://arxiv.org/abs/2612.10735)
*Masaki Yanai, Kenji Fujimoto, Ichiro Maruta* · `eess.SY` · arXiv:2612.10735v1 · relevance 0.17

- **In one sentence**: A data-driven model predictive control scheme for distributed Markov jump systems that estimates unknown, piecewise-constant transition probabilities online, designs mode-dependent state feedback via LMIs over an estimated uncertainty polytope, and uses an average dwell time condition to handle mismatch after switching.
- **In plain words**: This paper looks at systems that jump between several operating modes at random, such as a multi-part plant whose parts can switch states, where the odds of each jump are not known in advance. The authors estimate those odds from recent switching data as the system runs, and use that estimate to choose control actions at each step. They show, under a condition that limits how often switches happen on average, that the controller stays feasible with high probability and the system remains stable in a probabilistic sense.
- **Why it matters**: Control of systems with randomly switching modes is a practical concern in networked and distributed engineering settings, and the paper addresses the realistic case where the switching statistics are unknown and change over time. The text reports a finite bound on the cost and numerical examples, but gives no detail on the size or realism of those examples, so its practical reach is hard to judge from the abstract alone.
- **Background needed**: - Markov jump system: a system that switches between modes, where the next mode depends randomly on the current one, following a transition probability matrix.
- Model predictive control (MPC): at each time step, the controller solves a short optimization over future behavior, applies the first action, and repeats.
- Transition probability matrix: a table of the chances of moving from each mode to each other mode.
- Uncertainty polytope: a bounded set of possible models, here used to cover the range of plausible transition probabilities.
- Linear matrix inequality (LMI): a convex algebraic condition that can be solved numerically to design controllers and certify stability.
- Lyapunov function: an energy-like measure; if it keeps decreasing, the system settles toward a stable state.
- Average dwell time: a limit on the average number of switches per unit time, so that periods of higher energy are outweighed by periods of decrease.
- Probabilistic recursive feasibility and stochastic stability: the optimization remains solvable at each step, and the system is stable with a probability, not with certainty. · level: research-level

<details><summary>Original abstract</summary>

This paper proposes a data-driven model predictive control (MPC) method for distributed Markov jump systems with unknown piecewise-constant transition probability matrices. The transition probabilities are estimated online using recent mode-transition data, and a mode-dependent state-feedback controller is designed through a linear matrix inequality (LMI) optimization problem based on the estimated uncertainty polytope. To account for a temporary mismatch between the estimated uncertainty polytope and the true transition probability matrix after switching, an average dwell time (ADT) condition is imposed to limit the average switching frequency. This condition ensures that the Lyapunov function decreases sufficiently outside the mismatch periods to compensate for its possible increase during those periods. Under this condition, the online MPC problem is proved to be probabilistically recursively feasible, and the closed-loop system is shown to be stochastically stable. A finite upper bound on the weighted cost function is also derived, and numerical examples demonstrate the effectiveness of the proposed method.

</details>

### [Robust MPC Design for Uncertain Systems: A Game Theory Approach](https://arxiv.org/abs/2612.10691)
*Komeil Nosrati, Majid Ghorbani, Juri Belikov et al.* · `eess.SY` · arXiv:2612.10691v1 · relevance 0.11

- **In one sentence**: A recursive Riccati-equation-based robust MPC scheme for discrete-time linear systems with bounded data uncertainties, cast as a two-player game and made unconstrained via a large penalty term, with sufficient conditions for solution existence and uniqueness.
- **In plain words**: Engineers often use model predictive control, which repeatedly plans a short sequence of control actions while respecting limits. This paper addresses the case where the system's model is only known approximately, and it aims to keep such controllers reliable and easy to compute in real time. The authors treat the problem as a game between the controller and an adversarial uncertainty, and they turn the constrained plan into an unconstrained one using a penalty term.
- **Why it matters**: Robust predictive control that stays feasible in real-time use is a practical concern in process, vehicle and robotics control, so a tractable formulation has clear relevance. The text reports numerical examples showing better performance, but it does not give details, so how broadly the gains hold is unclear from this summary alone.
- **Background needed**: - Model predictive control (MPC): at each step, optimize a control plan over a short future horizon and apply only the first action, then repeat.
- Robust control: design controllers that still work when the system model is uncertain.
- Min-max problem: choose the best control while assuming the worst-case uncertainty.
- Two-player game: the controller and the uncertainty are treated as opponents with competing objectives.
- Riccati equation: a matrix equation whose solution gives optimal linear feedback gains in control.
- Penalty method: adds a large cost for violating a constraint, turning a constrained problem into an unconstrained one.
- Discrete-time linear system: a model updated in fixed time steps, with linear dynamics. · level: research-level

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
| Biochemistry | 15 | 14 | 2 |
| Pharmacology and drug discovery | 8 | 5 | 1 |
| Computational and systems biology | 103 | 99 | 2 |
| Neuroscience | 66 | 64 | 2 |
| Genetics and genomics | 36 | 33 | 2 |
| Cell and molecular biology | 50 | 48 | 2 |
| Immunology and microbiology | 56 | 53 | 2 |
| Cancer biology | 26 | 22 | 2 |
| Ecology and evolution | 42 | 40 | 2 |
| Plant biology | 17 | 16 | 2 |
| Bioengineering and synthetic biology | 23 | 20 | 2 |
| Mathematical biology (arXiv) | 18 | 15 | 2 |
| Epidemiology | 29 | 23 | 2 |
| Infectious diseases | 11 | 6 | 2 |
| Public and global health | 21 | 16 | 2 |
| Psychiatry and neurology | 27 | 22 | 2 |
| Oncology | 4 | 1 | 1 |
| Health informatics and medical AI | 16 | 10 | 2 |
| Econometrics and applied economics | 24 | 22 | 2 |
| Economic theory | 15 | 12 | 2 |
| Game theory and algorithmic economics | 19 | 17 | 2 |
| Mathematical finance | 11 | 9 | 2 |
| Financial markets | 30 | 28 | 2 |
| Signal processing | 60 | 58 | 2 |
| Audio and speech | 31 | 29 | 2 |
| Control systems | 67 | 65 | 2 |

<!-- {% endraw %} -->
