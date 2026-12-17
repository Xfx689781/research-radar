# Research digest · 2026-12-17
<!-- {% raw %} -->

New papers posted from about 2026-12-16 to 2026-12-17 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Towards mod $p$ local-global compatibility for partial weight one Hilbert modular forms](https://arxiv.org/abs/2612.24728)** (Number theory): This is a research paper in number theory about modular forms: special functions with symmetries that encode information about prime numbers and equations. It asks whether two ways of attaching data to these forms, one through their Fourier-type coefficients (Hecke eigenvalues) and one through Galois representations (symmetries of solutions to polynomial equations mod p), agree at primes above p. The authors show this agreement for a broad range of weights, assuming it already holds in regular weights, and also give an unconditional result for the case of parallel weight one at such a place.
- **[Disordered monomer-dimer ground states on bipartite graphs](https://arxiv.org/abs/2612.23299)** (Combinatorics): This paper is about a pairing problem on networks: choose which nodes are paired up along edges (dimers) or left single (monomers) so the total weight is as favourable as possible, with random weights on nodes and edges. The authors describe how the optimal arrangement looks locally, as seen from a typical point in a large random network. Under a convexity condition on the weight distributions, they show the local description is the right one without needing the extra "uniform rooting" constraint, and the method also covers related matching and flow problems.
- **[Preventing Calibration Bias From Item Launches Under Population Change](https://arxiv.org/abs/2612.23215)** (Statistical methods and applications): Some testing programs add and retire test questions throughout the year, while the group of people taking the test gradually changes in skill. This paper shows that when a new question is introduced at a time when the test-taker population has shifted, its estimated difficulty can end up systematically wrong, even if the statistical model is otherwise correct. The authors report that the error builds up over repeated launches, and that modeling the population as changing across the periods between launches removes the bias in their simulations.

## Probability

### [Viability for Backward Stochastic Differential Equations in Hilbert Spaces: A Gaussian Characterization](https://arxiv.org/abs/2612.23961)
*Aureliu Ionescu, Eduard Rotenstein* · `math.PR` · arXiv:2612.23961v1 · relevance 0.17

- **In one sentence**: The paper gives a pointwise, Gaussian-expansion-based characterization of when a closed set is viable (stays invariant) for infinite-dimensional Hilbert-space BSDEs with Lipschitz drivers, plus boundary and comparison corollaries.
- **In plain words**: The paper studies a kind of random evolution equation running backward in time, with values in an infinite-dimensional space, and asks when a given closed set of states can be kept from being left: the set is "viable" if the solution stays inside it. The authors show this holds exactly when the set is convex and a single inequality involving the distance to the set holds at every point, where the inequality uses a Gaussian-based correction term that avoids needing smoothness of the distance function. The text also covers boundary-only versions and applies the result to comparison principles for such equations, including those with values in L² spaces.
- **Why it matters**: Viability and comparison results for BSDEs are core tools in stochastic control and in the analysis of random partial differential equations, so a criterion that is stated pointwise and avoids viscosity solutions could be useful there. The text does not show how widely the criterion applies in practice, so its reach beyond the stated settings is uncertain.
- **Background needed**: - Stochastic differential equations: equations driven by random noise (Brownian-type motion), here solved backward in time from a terminal condition.
- Hilbert space: a complete inner-product space, possibly infinite-dimensional; L² is an example (square-integrable random variables or functions).
- Cylindrical Wiener process: an infinite-dimensional model of random noise.
- Viability: a closed set is viable if solutions starting in it remain in it.
- Lipschitz driver: the drift term changes at a bounded rate with its inputs.
- Distance function d_K and projection Π_K onto a convex set K.
- Gaussian Itô correction: a limit of expected changes in squared distance under small Gaussian perturbations, used as a second-order term.
- Comparison principle: a rule that ordered terminal data give ordered solutions. · level: research-level

<details><summary>Original abstract</summary>

We characterize the viability of a closed set $K$ for a backward stochastic differential equation (BSDE), with values in a separable Hilbert space $H$, driven by a cylindrical Wiener process, with a driver $f$ that is Lipschitz in $(y,z)$. We prove that $K$ is viable if and only if $K$ is convex and there exists $C\geq0$ such that \[ 2\left\langle y-\Pi_{K}y,f(t,y,z)\right\rangle \leq\Gamma_{K}(y,z)+C\,d_{K}% ^{2}(y),\quad\text{for all }t,y,z, \] where $\Gamma_{K}(y,z)$ is a \textit{Gaussian It\^{o} correction}: the lower limit, as $h\searrow0$, of $h^{-1}(\mathbb{E}\,d_{K}^{2}(y+\sqrt{h} \,zg)-d_{K}^{2}(y))$, with $zg$ a Gaussian vector of covariance $zz^{\ast}$. The condition is stated at every point and requires neither viscosity solutions nor second-order differentiability of $d_{K}^{2}$. Necessity rests on a distance contraction estimate and a short-time Gaussian expansion. Sufficiency rests on a semigroup averaging inequality and on a time discretization of the BSDE. We complement the main theorem with a first-order sufficient condition, a boundary necessary condition through a Gaussian curvature functional, and characterizations by boundary conditions alone for convex sets with $C^{2}$ boundary and for the positive cone of $L^{2}$. As an application, we characterize comparison for BSDEs in a Hilbert space ordered by a closed convex cone and, more explicitly, for BSDEs with values in $L^{2}$ with possibly nonlocal drivers.

</details>

### [Large Deviations for Fractional SDEs in the Matsuda--Mayorcas Regime](https://arxiv.org/abs/2612.24535)
*Peter K. Friz, Ryoji Takano* · `math.PR` · arXiv:2612.24535v1 · relevance 0.16

- **In one sentence**: The paper proves a Freidlin–Wentzell large deviation principle for multiplicative Young and rough differential equations driven by fractional Brownian motion with Hurst index H in (1/3, 1), under the Matsuda–Mayorcas regularity condition on the diffusion coefficient σ.
- **In plain words**: The paper studies how random systems driven by a particular kind of random noise (fractional Brownian motion) behave when they make unusually rare moves away from their typical path. It shows that the usual rules describing how unlikely such paths are still hold under a weaker smoothness assumption on the noise-scaling function than earlier proofs needed. The authors state that this extends earlier results that relied on a stronger condition.
- **Why it matters**: Large deviation principles give precise estimates for the probability of rare events, so extending them to rougher settings widens where those estimates can be used. The text ties the result to the Itô-type well-posedness theory of Matsuda, Perkowski and Mayorcas, and notes that the regularity conditions match those under which pathwise uniqueness was shown, but the text does not discuss applications beyond this.
- **Background needed**: - Stochastic differential equations: equations describing systems evolving under random noise.
- Fractional Brownian motion: a generalisation of Brownian motion whose increments are correlated; the Hurst index H controls its roughness (H = 1/2 gives ordinary Brownian motion).
- Large deviation principle: a statement giving the exponential rate at which probabilities of rare outcomes decay, typically as noise shrinks.
- Freidlin–Wentzell theory: the classical large deviation framework for small-noise diffusions.
- Young and rough differential equations: pathwise ways of defining solutions when the noise is too irregular for ordinary calculus.
- Hölder regularity (C^γ): a measure of how smooth a function is; larger γ means smoother.
- Uniform ellipticity: a non-degeneracy condition on the diffusion coefficient.
- Pathwise uniqueness: the property that solutions driven by a fixed noise path are unique. · level: research-level

<details><summary>Original abstract</summary>

We establish a Freidlin--Wentzell type large deviation principle in the setting of the recent It\^o theory for fractional stochastic differential equations developed by Matsuda--Perkowski (Forum Math. Sigma 2024) and Matsuda--Mayorcas (Ann. Appl. Probab. 2025), a theory that provides probabilistic well-posedness below the well-known regularity assumptions imposed by (rough) pathwise theories. Specifically, we prove large deviations for multiplicative Young and rough differential equations driven by fractional Brownian motion with Hurst index $H \in (\frac{1}{3},1)$, assuming that the coefficient $\sigma$ is uniformly elliptic and belongs to $C_b^{\gamma}$ with $\gamma > \frac{1-H}{H} \vee \frac{1}{2H}$, the Matsuda--Mayorcas condition. This improves upon earlier results based on the Lyons continuity theorem, which require the stronger regularity condition $\sigma \in C^{\gamma}$ with $\gamma>\frac{1}{H}$. Our assumptions $\gamma > \frac{1-H}{H} \vee \frac{1}{2H}$ coincide with the conditions under which pathwise uniqueness was established by Matsuda--Mayorcas.

</details>

## Differential geometry

### [Approximating sigma models on groups](https://arxiv.org/abs/2612.23916)
*Andrew Kuzovchikov* · `hep-th` · arXiv:2612.23916v1 · relevance 0.14

- **In one sentence**: The paper shows that one-dimensional sigma models on the compact classical Lie groups U(n), SO(n) and Sp(n) can be approximated by single-site spin systems on Grassmannians, matching classical geodesic flow and a finite truncation of the Laplace-Beltrami operator at the quantum level.
- **In plain words**: The paper looks at a mathematical model in which a point moves over a curved space shaped like a symmetric group of matrices, such as rotations. It shows that this motion can be imitated by a simpler system of spins, each sitting at one site and pointing in a direction on a Grassmannian (a space of subspaces). At large spin the simpler system recovers the full set of energy levels of the original model.
- **Why it matters**: The result gives a concrete finite-dimensional way to reproduce a continuous geometric quantum problem, which may matter for quantum simulation and spin-based models. The text does not say what applications are intended, so the wider connections are uncertain.
- **Background needed**: - Sigma model: a field theory whose configurations are maps into a fixed curved space; here the space is a compact Lie group.
- Lie group: a continuous group of symmetries, such as unitary or rotation matrices.
- Geodesic flow: the motion of a free particle along shortest paths on a curved surface.
- Laplace-Beltrami operator: the quantum energy operator for a particle on a curved space; its eigenspaces are its energy levels.
- Grassmannian: the space of all k-dimensional subspaces of a vector space, used here as the spin space.
- Spin parameter: sets the size of the spin, which controls how finely the discrete system approximates the continuous one.
- Gaudin Hamiltonians: a family of commuting operators from integrable systems, used here for a special family of metrics. · level: research-level

<details><summary>Original abstract</summary>

We show how to approximate one-dimensional sigma models on the compact classical Lie groups $\mathrm{U}(n)$, $\mathrm{SO}(n)$ and $\mathrm{Sp}(n)$ by single-site spin systems on Grassmannians. At the classical level, the spin dynamics reproduces the geodesic flow for a left-invariant metric on the corresponding group, with a momentum bound set by the spin parameter. At the quantum level, the spin Hamiltonian is unitarily equivalent to a finite-dimensional truncation of the Laplace-Beltrami operator $-\Delta$. Each eigenspace of $-\Delta$ is recovered in full at sufficiently large spin. For a family of metrics of Manakov-Mishchenko-Fomenko type on $\mathrm{U}(n)$, we reduce the spectral problem for $-\Delta$ to the simultaneous diagonalization of rational Gaudin Hamiltonians.

</details>

### [Tangent bundles of orbit spaces](https://arxiv.org/abs/2612.25087)
*Isaac Cinzori, Jordan Watts* · `math.DG` · arXiv:2612.25087v1 · relevance 0.14

- **In one sentence**: For proper Lie group actions, the diffeological internal tangent space at each point of the orbit space matches the stratified tangent space there, and the paper examines how the resulting tangent bundle structures compare (a compatible triple, but not reflexive, with topologies that may differ).
- **In plain words**: The paper studies how to define a "direction of motion" at each point when a symmetry group acts on a space and we look at the space of its orbits (the distinct sets of points that the symmetry moves around together). It compares two different ways of building these tangent directions, one based on smooth-looking maps in a framework called diffeology and one based on a traditional stratified framework. The main finding is that, for proper group actions, the two give the same tangent space at every point, but the full bundles they form do not always fit together perfectly.
- **Why it matters**: Orbit spaces arise wherever symmetry is quotiented out, so having a reliable notion of tangent space there matters for the geometry of such quotients. The text does not say what applications it may connect to, and the reader should note that the result is a structural comparison rather than a new tool with stated uses.</why>
<parameter name="background">- Lie group: a continuous group of symmetries, such as rotations, acting smoothly on a space.
- Proper action: a symmetry action where nearby points cannot be pushed together by far-away group elements; it keeps orbit spaces well behaved.
- Orbit space: the space obtained by identifying all points lying on the same orbit under the group action.
- Tangent space / tangent bundle: the set of possible velocity directions at a point, and the collection of these over all points.
- Diffeology: a generalisation of smooth manifolds that uses which maps from simple shapes count as smooth, allowing singular spaces to be handled.
- Stratified space: a space split into pieces of different dimension that fit together, such as a cone or a quotient with fixed points.
- Compatible / reflexive triple: a technical way of saying the different structures agree with each other and can be recovered from one another.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Given a proper Lie group action, we show that the diffeological internal tangent space at each point of the orbit space is isomorphic to the stratified tangent space at that point. In terms of the traditional Sikorski structure on the stratified tangent bundle, this and the diffeological internal tangent bundle structure form a compatible triple. However, in general, this is not a reflexive triple, and the induced topologies do not coincide.

</details>

## Partial differential equations

### [Amplitude equations for SPDEs driven by rough paths](https://arxiv.org/abs/2612.23343)
*Hongjun Gao, David J. Pr\"{o}mel, Shiduo Qu* · `math.AP` · arXiv:2612.23343v1 · relevance 0.14

- **In one sentence**: The paper derives a rough-path amplitude equation for stochastic PDEs near a stability transition driven by multiplicative fractional Brownian motion with Hurst parameter in (1/3, 1/2), and rigorously bounds the error of the resulting approximation using controlled rough paths.
- **In plain words**: The paper looks at equations that describe how a spatially extended system (such as a pattern-forming chemical or physical field) evolves when it is randomly jolted by noise, specifically at the moment it is about to change its stability. The authors reduce the full system to a simpler equation for the slowly varying size of the dominant pattern, using a mathematical tool for handling very rough random inputs. They then show, with error estimates, that solutions of the simpler equation approximate the original one.
- **Why it matters**: Reduced "amplitude" equations are a standard way to understand pattern formation near instabilities, and extending them to rough, noise-driven settings gives a rigorous footing for such reductions. The text does not discuss applications beyond the three example equations (stochastic Allen-Cahn, Swift-Hohenberg, and Cahn-Hilliard), so its wider impact is unclear from the abstract alone.
- **Background needed**: - Stochastic PDE: a partial differential equation (describing change over space and time) with a random noise term.
- Stability change / bifurcation: the point where a system's steady state stops being stable and new patterns can appear.
- Amplitude equation: a simpler equation governing the size of the dominant pattern near that point.
- Fractional Brownian motion: a random process, like jittery noise, whose roughness is set by the Hurst parameter H; smaller H means rougher paths. Here H is between 1/3 and 1/2.
- Rough path theory: a framework for solving equations driven by paths too irregular for ordinary calculus.
- Controlled rough path: a class of paths with a local expansion structure, used to measure solutions and errors.
- Multiplicative noise: randomness whose strength depends on the state of the system. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study a class of stochastic partial differential equations (SPDEs) near a change of stability, driven by multiplicative fractional Brownian motion with Hurst parameter $H\in(1/3,1/2)$. With the help of rough path theory, we derive the amplitude equation driven by a rough path that describes the dominant dynamics and use its solution to construct an approximation to the original SPDE. We rigorously justify this approximation by establishing error estimates in the sense of controlled rough paths. We illustrate the results with stochastic Allen-Cahn, Swift-Hohenberg, and Cahn-Hilliard equations driven by nonlinear multiplicative noise.

</details>

### [Regularity estimates for a class of parabolic mixed local/nonlocal operators and applications](https://arxiv.org/abs/2612.23654)
*Jo\~ao Vitor da Silva, Ritabrata Jana, Pedro Fellype Pontes* · `math.AP` · arXiv:2612.23654v1 · relevance 0.14

- **In one sentence**: Establishes Schauder-type Hölder and Sobolev regularity, interior and boundary, for parabolic equations driven by a mixed local-nonlocal operator of order s in (0,1), with an application to growth at branching points of a two-phase Alt–Phillips problem.
- **In plain words**: This paper studies how smooth the solutions of a certain class of time-evolving equations are, when the rule governing change mixes purely local effects (which depend only on what is happening right next to a point) with long-range effects (which depend on distant points too). The authors show that, when the source terms are nice enough, the solutions are as smooth as one would hope, and they extend this to rougher inputs and to behavior near boundaries. They then use these results to describe how solutions grow near special "branching" points of a related free-boundary problem.
- **Why it matters**: Regularity results like these are the groundwork that other analysis relies on, since knowing a solution is smooth is needed before studying its shape or free boundaries. The text does not indicate applications beyond the two-phase Alt–Phillips problem it mentions, so the wider significance is uncertain from this abstract alone.
- **Background needed**: - Parabolic equation: a PDE describing evolution over time, such as heat spreading.
- Local vs. nonlocal operator: local terms depend only on nearby values (like ordinary diffusion); nonlocal terms integrate over distant values, as in anomalous or jump-type diffusion.
- Fractional order s in (0,1): a parameter interpolating the strength of the nonlocal part; the paper treats different ranges of s separately.
- Hölder continuity: a measure of how smooth a function is, controlled by an exponent.
- Schauder estimate: a bound saying that solutions are at least as regular as the data, with constants controlled.
- Sobolev estimate: a bound on derivatives in an averaged (integrated) sense.
- Parabolic boundary: the part of a space-time domain where initial and side conditions are imposed.
- Alt–Phillips problem: a free-boundary problem about minimizing an energy with a penalty; "branching points" are places where the free boundary meets itself in a singular way. · level: research-level

<details><summary>Original abstract</summary>

We establish Schauder-type regularity for parabolic equations governed by a mixed local--nonlocal operator of fractional order $s\in(0,1).$ For $1/2< s<1$, blow-up arguments yield spatial and temporal H\"older regularity for solutions with H\"older continuous data, together with an interior a priori Schauder estimate. The same method establishes continuity for merely bounded data. For some range of $s$, we derive higher-order Sobolev estimates for integrable data. For bounded weak solutions with bounded right-hand side, these estimates yield regularity up to the parabolic boundary. In the regime $0<s<1/2$, we also establish the interior and boundary regularity theory for H\"older continuous data. As an application, we establish improved growth estimates at interior branching points for a parabolic two-phase Alt--Phillips problem with mixed local and nonlocal diffusion.

</details>

## Harmonic analysis

### [Non-commutative phase space transforms. A unifying approach](https://arxiv.org/abs/2612.24671)
*Jens Wirth* · `math.FA` · arXiv:2612.24671v1 · relevance 0.15

- **In one sentence**: Review notes on abstract harmonic analysis on homogeneous spaces, proposing phase space transforms and associated function spaces for rank one cases, with examples on spheres, Euclidean space as a space of rigid motions, and hyperbolic space.
- **In plain words**: This paper is a set of lecture-style notes about how to break down functions defined on symmetric shapes such as spheres, flat space and hyperbolic space into simpler pieces, in the spirit of the Fourier transform. The authors also propose a new way of transforming functions on these spaces, which they call phase space transforms, and work through examples to illustrate it. The abstract gives no concrete results or numerical findings beyond these examples.
- **Why it matters**: Tools that decompose functions on symmetric spaces underpin areas such as signal processing on spheres, quantum mechanics on curved spaces and the analysis of geometric data. The abstract does not say how the proposed transforms compare with existing ones or what they enable, so its practical value is unclear from the text alone.
- **Background needed**: - Fourier transform: rewriting a function as a sum or integral of simple waves, which reveals its frequency content.
- Homogeneous space: a space, such as a sphere, where a group of symmetries (rotations, motions) acts so that every point looks the same.
- Equivariant operator: an operation that commutes with those symmetries, so it respects the geometry.
- Rank one: a symmetric space whose structure is governed by a single parameter, the simplest case of the theory.
- Function spaces: collections of functions with a common size or smoothness measure.
- Group of rigid motions: the transformations of Euclidean space made of translations and rotations. · level: research-level

<details><summary>Original abstract</summary>

In these notes we review some basic ideas of abstract harmonic analysis to better understand the structure of functions and invariant / equivariant operators on homogeneous spaces. We also propose some phase space transforms on rank one homogeneous spaces giving rise to associated function spaces. This is complemented by some explicit examples on spheres, the Euclidean spaces as homogeneous space of the group of rigid motions and the hyerbolic space.

</details>

### [A maximal trace estimate and Hardy inequality in cylindrical geometry](https://arxiv.org/abs/2612.23606)
*Ming-Yuan Chang* · `math.AP` · arXiv:2612.23606v1 · relevance 0.15

- **In one sentence**: The paper proves maximal trace and weighted Hardy-type inequalities for gradients in cylindrical geometry under a vanishing first angular moment condition, and applies them to a continuation criterion for axisymmetric three-dimensional Navier-Stokes solutions.
- **In plain words**: The paper studies how a function's size near a line (the axis of a cylinder) is controlled by how fast it changes in the radial direction, with a weight that emphasizes points close to that axis. The authors show that a logarithmic correction usually needed for such estimates can be weakened when the function has zero first angular average on each cross-sectional sphere. They use this to state a condition under which axisymmetric fluid flow solutions cannot break down in finite time.
- **Why it matters**: Hardy-type inequalities are basic tools in analysis of partial differential equations, and the question of whether singularities form in the Navier-Stokes equations is a long-standing open problem. The text does not say how strong the continuation criterion is relative to existing results, so its significance beyond this setting is uncertain.
- **Background needed**: - Hardy inequality: a bound saying a weighted average of a function's size is controlled by its derivative; the weight is typically a power of the distance to a point or line.
- Critical power and logarithmic correction: at one special power the plain bound fails and an extra log factor in the weight is needed.
- Cylindrical (axisymmetric) geometry: coordinates (r, z) with r the distance from an axis; functions depend on these, not on the angle around the axis.
- Maximal trace estimate: a bound where a supremum over radius is taken inside the norm, giving control on a whole family of slices at once.
- Lp norm: a generalized size measure of a function, with exponent p.
- Navier-Stokes equations: equations describing viscous fluid flow; a continuation criterion says that if a certain quantity stays bounded, the solution can be extended in time, so no blow-up occurs.
- Angular moment / swirl: the first angular moment and the quantity Gamma (likely the swirl component of velocity) are the specific objects the condition refers to; the text does not define them fully. · level: research-level

<details><summary>Original abstract</summary>

The classical Hardy inequality bounds a radially weighted $L^p$ norm of a function in terms of its radial derivative, and at the critical radial power the weight requires a logarithmic correction. We show that this correction can be weakened for gradients in cylindrical geometry under the assumption that the scalar has vanishing first angular moment on each sphere transverse to the axis. For $1\le p\le2$, we obtain a maximal trace estimate in which the radial supremum is taken inside the $L^p$ norm. For $p>2$, the optimal logarithmic power in the Hardy weight improves from $p$ to $p/2$. We also prove a weighted inequality in terms of the cumulative radial mass of the weight along each ray. As an application, we obtain a continuation criterion for the three-dimensional axisymmetric Navier-Stokes equations, assuming $\sup_{t,z}(\int^{r}_{r/2}|\Gamma|^2\frac{ds}{s})^{1/2}$ is bounded by $c\log(1/r)^{-5/4}$ near the axis, with $c>0$ sufficiently small.

</details>

## Complex analysis

### [Perron-Bremermann envelopes for Banach lattice-valued functions](https://arxiv.org/abs/2612.24208)
*Umutcan Erdur, N\.ihat G\"okhan G\"o\u{g}\"u\c{s}* · `math.CV` · arXiv:2612.24208v1 · relevance 0.06

- **In one sentence**: The paper extends plurisubharmonic functions and Perron-Bremermann envelopes from real- or complex-valued functions to Banach lattice-valued functions on bounded hyperconvex domains, proving maximality and boundary attainment under Dedekind completeness and separation assumptions.
- **In plain words**: The paper studies a classical question from complex analysis: given boundary values on the edge of a region in several complex variables, which "best" function fits those values while staying a special kind of smooth-in-a-sense function. The authors generalize this setting so the functions take values in a richer space of ordered quantities (a Banach lattice) rather than ordinary numbers. They show that, under stated conditions on that space, the resulting envelope is maximal and matches the prescribed boundary values on the Shilov boundary, a standard minimal boundary set.
- **Why it matters**: It extends a well-established tool for the complex Dirichlet problem to vector-valued settings, which is of interest to specialists in pluripotential theory and operator or lattice-valued analysis. The text does not indicate applications beyond this theoretical extension, so its wider significance is uncertain.
- **Background needed**: - Complex Dirichlet problem: finding a function on a region of complex space that matches given values on its boundary and satisfies a maximality condition.
- Plurisubharmonic function: a generalization of convex functions to several complex variables; it is subharmonic along every complex line.
- Perron-Bremermann envelope: the upper envelope (pointwise supremum) of plurisubharmonic functions that stay below the boundary data; it is a standard route to the generalized solution.
- Hyperconvex domain: a bounded region admitting a suitable bounded plurisubharmonic exhaustion function; a common setting for this theory.
- Shilov boundary: a minimal closed boundary subset on which maximum principles for holomorphic functions hold.
- Banach lattice: a Banach space with a compatible ordering, so one can take pointwise maxima and minima; Dedekind complete means every bounded set has a supremum.
- Order- and norm-continuous: continuity notions with respect to the lattice order and the norm. · level: research-level

<details><summary>Original abstract</summary>

The generalized solutions of the homogeneous complex Dirichlet problem in a bounded domain in $\mathbb{C}^n$ are maximal plurisubharmonic. It is also well-known that Perron-Bremermann envelopes, which are upper envelopes of plurisubharmonic functions bounded above not exceeding the boundary data, give the generalized solution. In this paper, we introduce plurisubharmonicity for Banach lattice-valued functions and then consider the upper envelopes of such functions. On a bounded hyperconvex domain, we prove that if the target space is a Dedekind complete Banach lattice whose positive order continuous functionals separate points, then the Perron--Bremermann envelope for order- and norm-continuous boundary data is maximal plurisubharmonic and attains the prescribed boundary values on the Shilov boundary.

</details>

### [Parity of fake quadrics isogenous to a product of mixed type](https://arxiv.org/abs/2612.24628)
*Do Geun Kim* · `math.AG` · arXiv:2612.24628v1 · relevance 0.06

- **In one sentence**: This paper determines the parity (even or odd) of the intersection forms of the five families of mixed-type reducible fake quadrics, showing all five are even, which completes the parity classification for all reducible fake quadrics.
- **In plain words**: The paper studies a special kind of smooth complex surface, called a fake quadric, that has the same basic counting invariants as an ordinary quadric surface but is not one. Each such surface has an associated integer-valued "intersection form," and a key question is whether this form is even or odd. The authors show that all five families of the mixed type within the reducible class are even, which finishes a sequence of earlier results on this question.
- **Why it matters**: It completes a classification: together with earlier papers, fourteen of the seventeen families of reducible fake quadrics are now known to be even and three odd. The text does not say what further consequences this has, so its wider significance is unclear from the text alone.
- **Background needed**: - Complex surface: a two-dimensional smooth space over the complex numbers, the complex analogue of a surface.
- Fake quadric: a surface of general type whose counting invariants (p_g = q = 0, K^2 = 8) match those of the ordinary quadric P^1 x P^1, but which is not isomorphic to it.
- Universal cover and fundamental group: the surface is built as a quotient of the product of two upper half-planes H x H by a discrete group of symmetries; the group is a lattice.
- Reducible vs irreducible: reducible means the group preserves the product structure (the surface is isogenous to a product of curves); irreducible means it does not.
- Mixed vs unmixed type: a finer split within the reducible class, based on how the group acts on the two factors.
- Intersection form: an integer matrix recording how surface curves meet; it is even if all self-intersections of classes are even numbers, and odd otherwise.
- Parity result: an answer to whether this form is even or odd for each family. · level: research-level

<details><summary>Original abstract</summary>

A fake quadric $S$ is a smooth minimal compact complex surface of general type with the same numerical invariants as the smooth quadric $\mathbb{P}^1\times\mathbb{P}^1$, namely $p_g(S)=q(S)=0$ and $K_S^2=8$. Fake quadrics whose universal cover is the product $\mathbb{H}\times\mathbb{H}$ of two upper half-planes are divided into reducible and irreducible ones, according to whether their fundamental groups are reducible or irreducible lattices in $\operatorname{Aut}(\mathbb{H}\times\mathbb{H})$. The reducible ones are precisely the fake quadrics isogenous to a product of curves (cf. Catanese, Amer. J. Math. 122 (2000), 1--44). They are further divided into two types: the unmixed type and the mixed type. In arXiv:2501.15589, the authors posed the problem of determining the parity of the intersection forms of fake quadrics and showed that five of the twelve families of unmixed type consist of even fake quadrics. Subsequently, in arXiv:2601.18389, it was shown that the family corresponding to $D_4\times\mathbb{Z}/2$ also consists of even fake quadrics. The parity of the intersection forms of all twelve families of unmixed type was determined in arXiv:2611.06077, where it was shown that exactly three families consist of odd fake quadrics. In this paper, we treat the remaining case of mixed type and prove that all five families of this type consist of even fake quadrics. Together with the results of arXiv:2501.15589, arXiv:2601.18389 and arXiv:2611.06077, this completes the determination of the parity of the intersection forms of all reducible fake quadrics: fourteen of the seventeen families consist of even fake quadrics, while the remaining three consist of odd fake quadrics.

</details>

## Operator algebras and spectral theory

### [Tracial almost-normality for approximately spherical commuting operators](https://arxiv.org/abs/2612.25065)
*Alexandru Chirvasitu* · `math.FA` · arXiv:2612.25065v1 · relevance 0.16

- **In one sentence**: Quantitative L²-stability results showing that finite commuting operator tuples that are almost spherical (sum of a_i*a_i almost scalar) lie close to commuting normal tuples, in tracial W*-algebras and in matrix algebras with dimension-independent, Hyers-Ulam-type estimates.
- **In plain words**: The paper studies collections of matrices (or more general operators) that commute with each other and whose "sum of squared sizes" is nearly a constant multiple of the identity, a rough analogue of lying on a sphere. The author shows that such a collection can be replaced by a nearby collection that behaves nicely (commuting and normal), with the closeness measured in an averaged, size-based sense. The main quantitative bound is that the distance is controlled by the square root of a small "spread" number D, and in matrices the bound does not depend on the matrix dimension.
- **Why it matters**: Stability results of this kind, where approximate solutions of algebraic relations are close to exact ones with dimension-free bounds, are central to operator algebra and approximation theory. The result is stated as generalizing earlier work by Fraas and by the author, and the exactly spherical case in tracial von Neumann algebras; the text does not say what further applications it has.
- **Background needed**: - Operators/matrices: linear maps (or grids of numbers) that can be multiplied; order matters in general.
- Commuting: two operators commute if AB = BA; normal: A*A = AA*, a well-behaved class that includes self-adjoint and unitary operators.
- Adjoint a*: the conjugate-transpose of a matrix.
- Tracial W*-algebra / von Neumann algebra: a generalized matrix-like algebra with a trace (a way of averaging sizes) in place of ordinary counting of dimensions.
- L²-closeness: distance measured by the average squared size of differences, normalized by the trace.
- Numerical-range diameter: a measure of how spread out the values ⟨ξ, Tξ⟩ are over unit vectors; small means nearly scalar.
- Hyers-Ulam stability: if an equation holds approximately, an exact solution exists nearby. · level: research-level

<details><summary>Original abstract</summary>

We prove two results concerning the $L^2$-closeness of almost-spherical finite commuting operator tuples $(a_i)$ to commuting normal tuples $(b_i)$: (1) if $\sum_{i=1}^m a_i^* a_i$ is almost-scalar in a tracial $W^*$-algebra in the sense that its numerical-range diameter $D$ is small, the $b_i$ can be chosen $\sqrt{D}$-$L^2$-close to the $a_i$; and (2) in matrix algebras, the $L^2$-smallness of $\sum_{i=1}^m a_i^* a_i-1$ entails $L^2$-closeness to commuting normal tuples with estimates independent of the matrix size, providing a Hilbert-Schmidt stability result of Hyers-Ulam type. (1), in particular, generalizes results of Fraas (exact spherical matrix tuples) and the author's (matrix ambient space), as well as the exactly spherical analogue in tracial von Neumann algebras available in the literature.

</details>

### [Stable rank of $C^*$-algebras of real rank zero](https://arxiv.org/abs/2612.24204)
*Qingnan An, Guihua Gong, Zhichao Liu* · `math.OA` · arXiv:2612.24204v1 · relevance 0.13

- **In one sentence**: The paper constructs, for each integer n ≥ 2, a simple, separable, unital, stably finite C*-algebra that has real rank zero and stable rank n.
- **In plain words**: The paper is about a classification-style question in operator algebras, the mathematics of collections of bounded operators on a space. The authors build, for every whole number n of at least 2, a specific example of such an algebra with a prescribed "stable rank" (a measure of how many independent generators are needed to approximate invertible elements) while keeping other structural properties in place. The text summarized here is only the abstract, so the details of the construction are not available to judge.
- **Why it matters**: It settles existence: the stated result shows that every finite stable rank value from 2 upward occurs among simple, stably finite algebras of real rank zero. Its significance for wider mathematics is not described in the text, so I cannot say more about its reach.
- **Background needed**: - C*-algebra: a closed algebra of bounded operators (generalizing matrices) with a notion of adjoint.
- Simple: has no nontrivial two-sided ideals, i.e. no proper "pieces" that can be quotiented out.
- Separable and unital: countable in a suitable sense, and containing an identity element.
- Stably finite: a finiteness property about whether one-sided inverses are automatically two-sided, preserved when matrices are formed.
- Real rank zero: every self-adjoint element can be approximated by ones with finite spectrum, a strong approximation property.
- Stable rank: an invariant measuring how easily invertible-type elements can be approximated; the question is which values occur. · level: research-level

<details><summary>Original abstract</summary>

For every positive integer $n\geq 2$, we construct a simple, separable, unital, stably finite $C^*$-algebra of real rank zero and stable rank $n$.

</details>

## Algebra

### [Sylow incidences and Gheri's conjecture](https://arxiv.org/abs/2612.24175)
*Francesco Fumagalli, Pietro Gheri, Pablo Spiga* · `math.GR` · arXiv:2612.24175v1 · relevance 0.16

- **In one sentence**: The paper proves a product inequality for the Sylow p-subgroup incidence counts of almost simple groups with alternating or sporadic socle, which yields a lower bound on the number of p-elements that Gheri conjectured for all finite groups, and it gives a counterexample (PSU_5(4) at p=5) showing the original general conjecture fails.
- **In plain words**: The paper studies finite groups, which are collections of symmetries, and their special subgroups called Sylow p-subgroups, where p is a prime number. It looks at how many of these subgroups there are and how often each element of one fixed Sylow subgroup sits inside them. The authors prove a bound of this kind for one large family of groups, and use it to get a lower limit on how many elements of prime-power order such groups must contain. They also show that a broader version of this lower limit, conjectured by Gheri, fails for one specific group.</plain>
<parameter name="why">A general counting bound was conjectured to hold for all finite groups, and the paper confirms it for the alternating and sporadic families while showing it false in general, which sharpens what is known about the conjecture. The text does not indicate wider applications beyond this group-theoretic question.
- **Background needed**: - Finite group: a finite set of symmetries with a composition rule.
- Prime p and p-group: a group whose order is a power of the prime p; a p-element has order a power of p.
- Sylow p-subgroup: a maximal p-subgroup; all of them have the same size and are conjugate.
- n_p(G): the number of Sylow p-subgroups of G.
- lambda_G(x): how many Sylow p-subgroups contain the element x.
- Almost simple group with alternating or sporadic socle: a group closely built from a simple group of alternating-group type or one of the 26 sporadic simple groups.
- Gheri's conjecture: a proposed lower bound on the number of p-elements in a finite group.
- PSU_5(4): a specific finite simple group, used as the counterexample.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

For a finite group $G$ and a prime $p$, let $n_p(G)$ be the number of Sylow $p$-subgroups of $G$, and let $\lambda_G(x)$ be the number of these subgroups containing $x$. We prove that $$\prod_{x\in P}\lambda_G(x)\leq n_p(G)^{|P|/p}, \qquad P\in\operatorname{Syl}_p(G),$$ whenever $G$ is an almost simple group with alternating or sporadic socle. Consequently, the number of $p$-elements of any such group is at least $|P|n_p(G)^{1-1/p}$. This lower bound was conjectured by Gheri for all finite groups. We also give an explicit counterexample: the simple group $\mathrm{PSU}_5(4)$ violates the original conjecture at $p=5$, not merely the stronger geometric-mean inequality. Thus the bound holds for the alternating and sporadic socle families but fails in general.

</details>

### [Character codegree sets do not determine solvability](https://arxiv.org/abs/2612.23534)
*Fang Bian, Yong Yang* · `math.RT` · arXiv:2612.23534v1 · relevance 0.14

- **In one sentence**: The paper shows that the character codegree set of a finite group does not determine whether the group is solvable, even among groups of equal order, by constructing for every finite group K of order at least 3 a group G with K as a quotient and an abelian group H with |G|=|H| and cod(G)=cod(H).
- **In plain words**: Mathematicians study finite groups, which are sets of symmetries with a combining rule, and attach to each one a list of numbers (its character codegree set) that summarizes some of its structure. This paper asks whether that list alone is enough to tell whether a group is "solvable," a property meaning it can be built up in steps from simple pieces. The authors show the answer is no: a non-solvable-type group and a very simple abelian group can share the same list and the same size.
- **Why it matters**: This is a statement about what a numerical invariant can and cannot reveal, which matters for research programs that try to recover group structure from such summaries. The text does not say how it connects to wider applications, so its broader significance beyond this line of research is unclear.
- **Background needed**: - Finite group: a finite set of symmetries closed under a combining operation.
- Abelian group: a group where the order of combining does not matter.
- Quotient: a simpler group obtained by collapsing parts of a larger group.
- Solvable group: a group built step by step from abelian pieces; a central notion in group theory.
- Character: a function describing how a group acts on vectors; the codegree of a character measures a size relation tied to its degree.
- Codegree set: the set of such codegree values across all characters of a group.
- Order: the number of elements in the group. · level: research-level

<details><summary>Original abstract</summary>

We show that character codegree sets do not determine solvability, even among groups of the same order. More generally, for every finite group K of order at least 3, we construct a group G having K as a quotient and an abelian group H such that |G|=|H| and \operatorname{cod}(G)=\operatorname{cod}(H). Their common codegree set is also the codegree set of a cyclic group.

</details>

## Representation theory

### [A counterexample to classical freeness at a boundary admissible level](https://arxiv.org/abs/2612.24660)
*Tomoyuki Arakawa, Xuanzhong Dai* · `math.QA` · arXiv:2612.24660v1 · relevance 0.13

- **In one sentence**: The paper shows that the boundary admissible affine vertex algebra L_{-3n/4}(sl_n) for odd n≥3 is not classically free, locating the kernel of the arc-algebra-to-Li-graded map on the complement of the dense nilpotent orbit and computing its first nonzero component for the subregular Drinfeld–Sokolov reduction.
- **In plain words**: The paper studies a family of algebraic structures called vertex algebras, which arise in the mathematics of symmetry and in physics models. The authors show that one specific member of the family, at a special value of a parameter (called the level), fails to be "classically free," meaning a simplified version of it does not behave like a free, unconstrained object. They then pin down the first place where this failure shows up, and report its size: a two-dimensional piece at conformal weight 45/2.
- **Why it matters**: The result is a concrete counterexample to an expected freeness property at a boundary case, with an exact computation of where the failure first appears. The text does not say what broader consequences it has, so its wider significance is unclear from this text alone.
- **Background needed**: - Affine vertex algebra: an algebraic object built from a Lie algebra (here sl_n, the traceless n×n matrices) with a parameter called the level.
- Admissible level: a special family of level values where the algebra has a well-understood structure; "boundary" marks an extreme case within it.
- Classical freeness: roughly, whether a simplified ("classical" or associated graded) version of the algebra has no hidden relations; here the failure is measured by a kernel of a natural map.
- Arc algebra and Li associated graded: two simplified versions of the algebra used to compare structure.
- Nilpotent orbit: a special geometric set of matrices; the kernel is supported off the dense one.
- Drinfeld–Sokolov reduction: a standard procedure that turns the algebra into a related one, here the subregular case.
- Conformal weight and charge: grading labels that organize the pieces of the algebra. · level: research-level

<details><summary>Original abstract</summary>

We show that for every odd $n\ge3$ the boundary admissible affine vertex algebra $L_{-3n/4}(\mathfrak{sl}_n)$ is not classically free. On the associated scheme, the support of the kernel of the canonical map from the arc algebra to the Li associated graded is precisely the complement of the dense nilpotent orbit. For $n=3$ the kernel survives localization at a root current. For the subregular Drinfeld--Sokolov reduction we determine the first nonzero component of the corresponding kernel by an exact rank computation. It has conformal weight $45/2$ and dimension two, with one dimension in each of charges $\pm1$.

</details>

### [Bounded $n$-derived categories of $n$-abelian categories](https://arxiv.org/abs/2612.23965)
*Jing He, Jin He* · `math.RT` · arXiv:2612.23965v1 · relevance 0.10

- **In one sentence**: The paper defines an intrinsic bounded n-derived category for an n-abelian category, shows it exists exactly when the canonical abelian envelope has homological dimension at most n, proves uniqueness up to (n+2)-angulated equivalence, and gives examples where the obstruction to existence appears.
- **In plain words**: This paper is about a generalization of a standard tool in algebra: the bounded derived category, which organizes a collection of objects and their chains of relations into one structure. It extends this idea to "n-abelian" categories, a higher-dimensional version of the familiar abelian setting. The authors give a precise condition for when such a construction exists and show that, when it does, it is essentially unique.
- **Why it matters**: The text gives the existence criterion and uniqueness result but does not say what applications it has, so its wider importance is unclear from this text alone. It may matter for researchers building higher-dimensional homological algebra, where the authors' examples show a concrete obstruction to existence.
- **Background needed**: - Abelian category: a setting (like modules over a ring) where kernels, cokernels and exact sequences behave as usual.
- Derived category: a construction that turns a category into one where chains of maps are treated up to homotopy-like equivalence; the bounded version restricts to finitely many nonzero places.
- n-abelian category: a higher-dimensional analogue of an abelian category, with n-term exact sequences replacing short exact sequences (Jasso's framework).
- Homological dimension: a measure of how far objects are from being projective, i.e. how long resolutions must be.
- (n+2)-angulated category: a higher analogue of a triangulated category, the structure carried by the derived-type construction.
- Yoneda extension: a way of describing higher extensions between objects via chains of maps.
- Stalk embedding: the functor placing an object in a single degree of a complex. · level: research-level

<details><summary>Original abstract</summary>

We introduce an intrinsic notion of a bounded $n$-derived category for an $n$-abelian category. It recovers the usual bounded derived category for $n=1$. For $n\geq2$, we prove that such a category exists precisely when the canonical abelian envelope has homological dimension at most $n$. When it exists, it is unique up to $(n+2)$-angulated equivalence compatible with the stalk embeddings. For every $n\geq2$, we exhibit the obstruction to existence in examples that realize all Yoneda extensions in an ambient $(n+2)$-angulated category.

</details>

## Number theory

### [Towards mod $p$ local-global compatibility for partial weight one Hilbert modular forms](https://arxiv.org/abs/2612.24728)
*Kalyani Kansal, Brandon Levin, David Savitt* · `math.NT` · arXiv:2612.24728v1 · relevance 0.18

- **In one sentence**: Proves local-global compatibility at a prime p above p for mod p Hilbert modular eigenforms of prime-to-p level and weights (k,l) with 1 ≤ k_τ ≤ p+1, conditional on compatibility in regular weights, and describes intersections of reduced special fibres of crystalline loci in the Emerton–Gee stack for GL_2.
- **In plain words**: This is a research paper in number theory about modular forms: special functions with symmetries that encode information about prime numbers and equations. It asks whether two ways of attaching data to these forms, one through their Fourier-type coefficients (Hecke eigenvalues) and one through Galois representations (symmetries of solutions to polynomial equations mod p), agree at primes above p. The authors show this agreement for a broad range of weights, assuming it already holds in regular weights, and also give an unconditional result for the case of parallel weight one at such a place.
- **Why it matters**: Compatibility between automorphic forms and Galois representations is a central problem in the Langlands program, which links number theory, representation theory and geometry. The text does not say how far these results would advance that program beyond the stated cases, so their wider significance is uncertain from this abstract alone.
- **Background needed**: - Totally real field F: a generalisation of the rational numbers to a finite extension where all embeddings into the real numbers are real; Q is the case excluded here.
- Hilbert modular form: a generalisation of classical modular forms to such fields, with weight (k,l) recording how the form transforms under symmetries.
- Mod p: arithmetic done with remainders on division by a prime p; a mod p eigenform is a form whose coefficients are reduced mod p.
- Local-global compatibility: the requirement that the local data at a prime (here above p) matches the global Galois representation attached to the form.
- Galois representation: a way of encoding symmetries of solutions to polynomial equations as matrices.
- Crystalline locus and Emerton–Gee stack: geometric objects parametrising p-adic Galois representations with prescribed local behaviour at p; the paper describes their special fibres (mod p reductions).
- Weight one and Hodge type: small weights where the forms are closely tied to Galois representations of low complexity; Hodge type describes the p-adic symmetry data of such representations. · level: research-level

<details><summary>Original abstract</summary>

Let $p\geq7$ and let $F\ne\mathbf{Q}$ be totally real and unramified at $p$. Fix a place $v \mid p$. We prove local-global compatibility at $v$ for mod $p$ Hilbert modular eigenforms of prime-to-$p$ level and weight $(k,l)$, with $1\leq k_\tau\leq p+1$ for each $\tau: F_v \hookrightarrow \overline{\mathbf{Q}}_p$, assuming compatibility in regular weights for Hilbert and certain quaternionic modular forms. We also obtain a Hecke-algebra-valued version of local-global compatibility as well as an unconditional result in the case of parallel weight one at a place above $p$. Our methods give explicit descriptions of the intersections of reduced special fibers of crystalline loci of $p$-bounded Hodge types in the Emerton--Gee stack for $\mathrm{GL}_2$.

</details>

### [On an eleventh order Mock Theta Conjecture of Garvan](https://arxiv.org/abs/2612.25022)
*Patrick Nasri-Roudsari* · `math.NT` · arXiv:2612.25022v1 · relevance 0.11

- **In one sentence**: The paper proves five identities linking higher-order mock theta functions, Dyson rank modulo 11, and hypergeometric series coefficients, including an eleventh-order mock theta conjecture of Garvan, by completing indefinite theta series and applying the valence formula to weakly holomorphic modular forms.
- **In plain words**: This paper is about a family of special infinite sums from number theory, called mock theta functions, and a counting statistic called the Dyson rank, which sorts integer partitions into groups. The authors prove five equations relating these objects, including a conjecture about eleventh-order mock theta functions that Garvan had proposed. The method is to add correction terms that cancel the messy leftover pieces, so that the equations reduce to statements about cleaner modular forms, which are then settled by a counting argument.
- **Why it matters**: The paper settles a specific conjecture posed by Garvan and extends a research program on how partition statistics relate to modular forms. The text does not say how far the results reach beyond these identities, so their wider significance is uncertain.
- **Background needed**: - Integer partitions: ways of writing a whole number as a sum of positive whole numbers.
- Dyson rank: a statistic on partitions (largest part minus number of parts) used to study partition congruences.
- Mock theta functions: Ramanujan's last-letter functions, which behave like modular forms but with a non-holomorphic correction term.
- Modular forms: functions with strong symmetry under a family of transformations of the complex plane.
- Weakly holomorphic modular forms: modular forms allowed to have poles at certain points.
- Indefinite theta series: sums over lattice points of an indefinite quadratic form, which can be completed to be modular via the Rohrig-Zwegers theory.
- Hypergeometric series: power series whose coefficients follow a ratio of products, often used to encode special functions.
- Valence formula: a counting identity that counts zeros of a modular form, used to show two such forms are equal. · level: research-level

<details><summary>Original abstract</summary>

We prove five identities related to higher order mock theta functions, Dyson ranks modulo 11, and coefficients of certain hypergeometric series. These identities include an eleventh order mock theta conjecture of Garvan. We use the theory of R\"ohrig and Zwegers to complete the underlying polynomial-weighted indefinite theta series that occur in the identities. When we combine these completions with the rank-related functions, the nonholomorphic terms cancel. This leaves identities between weakly holomorphic modular forms. We complete the proof by the valence formula.

</details>

## Algebraic geometry

### [Virasoro constraints in orbifold Gromov--Witten theory](https://arxiv.org/abs/2612.24910)
*Hsian-Hua Tseng* · `math.AG` · arXiv:2612.24910v1 · relevance 0.13

- **In one sentence**: The paper proposes a proof of Virasoro constraints for orbifold (stacky) Gromov–Witten invariants of smooth proper Deligne–Mumford stacks with projective coarse moduli space, using residues of a section of a twisted tangent complex.
- **In plain words**: This work is about counting curves drawn on geometric shapes that have controlled "orbifold" singularities, a setting where the counts are packaged into generating functions. The authors propose a proof that these counts obey a family of equations called Virasoro constraints, which come from symmetry ideas in physics. Their method moves one marked point on a curve and reads off the resulting changes from residues, which are local contributions extracted from a mathematical object.
- **Why it matters**: Virasoro constraints tie together enumerative invariants across genera and insertions, so a proof extending them to orbifold settings would extend a known structure to a broader class of spaces. The text is a short abstract, so I cannot judge how complete or convincing the proof is, and it is a proposal rather than an established result.
- **Background needed**: - Gromov–Witten invariants: numbers that count curves of a given type inside a geometric space, organised by genus (number of holes) and marked points.
- Deligne–Mumford stack: a generalisation of a space that allows symmetric "orbifold" points with extra local symmetry.
- Virasoro constraints: a family of differential equations on the generating function of these counts, inspired by conformal field theory in physics.
- Coarse moduli space: the ordinary space obtained by forgetting the extra stacky symmetry.
- Tangent complex and residues: a tangent-type object whose local contributions (residues) are summed to produce the formulas.
- Hodge grading and age: invariants of the orbifold's symmetry data that enter the correction terms. · level: research-level

<details><summary>Original abstract</summary>

We propose a proof of the Virasoro constraints for a smooth proper Deligne--Mumford stack with projective coarse moduli space. Moving a nonstacky marking on the source of a stable map gives a section of a twisted tangent complex. Its residues on tails and bridges give the changes of insertions and the nodal invariants, respectively. We explain how the Hodge grading and the age enter the formula and compute the genus one constant independently by Riemann--Roch on inertia.

</details>

### [Invariant subvarieties, reflection groups, and non-abelian Hodge theory](https://arxiv.org/abs/2612.23333)
*Yeuk Hay Joshua Lam* · `math.AG` · arXiv:2612.23333v1 · relevance 0.13

- **In one sentence**: The paper constructs two new GL_2^+(R)-invariant subvarieties of strata of abelian differentials, tied to the reflection groups W(F_4) and W(H_3), yielding a totally geodesic algebraic surface (the Desboves locus) in M_{3,4} with new Teichmüller curves and conjectural links to non-abelian Hodge theory.
- **In plain words**: The paper studies special families of geometric shapes, namely Riemann surfaces, that are closed under a natural continuous deformation. It builds two new such families and combines them into a two-dimensional surface, called the Desboves locus, whose points have a rigid, symmetric structure. The authors also find a hexagonal billiard table linked to this surface and conjecture that these families reflect hidden structure in a related "character variety" from non-abelian Hodge theory, supported by numerical evidence.
- **Why it matters**: The construction gives new explicit Teichmüller curves and a family of surfaces that are totally geodesic in the Weil–Petersson metric without coming from a covering construction, which the authors say would be unusual. The link to non-abelian Hodge theory is a conjecture supported by numerical evidence, not a proven result, so its significance depends on whether those conjectures are later established.</ml:parameter>
<parameter name="background">- Abelian differentials: holomorphic one-forms on Riemann surfaces, grouped into strata by the orders of their zeros.
- Teichmüller space and moduli space M_{g,n}: the space of shapes of marked Riemann surfaces, and its quotient by relabeling.
- GL_2^+(R)-action: a continuous action that deforms flat-surface structures; invariant subvarieties are closed under it.
- Teichmüller curves: curves in moduli space that are isometrically embedded for the Teichmüller metric; they often arise from billiard tables in polygons.
- Totally geodesic: a subspace that contains geodesics of the ambient metric whenever it contains their endpoints.
- Reflection groups W(F_4), W(H_3): finite symmetry groups of geometric figures (in four and three dimensions), used here as organizing data.
- Character variety and non-abelian Hodge theory: a space of representations of a group into matrices, linked to complex geometry; "motivic" and "Hodge cycles" are the algebraic-geometry tools for detecting special subvarieties.
- Weil–Petersson metric: a natural Kähler metric on moduli space.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

We construct two new invariant subvarieties for the $\mathrm{GL}_2^+(\mathbb{R})$-action on strata of abelian differentials, which are related to the reflection groups $W(F_4)$ and $W(H_3)$ respectively. As a result, we obtain an algebraic surface, which we call the \emph{Desboves locus}, inside $\mathscr M_{3, 4}$ which is totally geodesic for the Teichm\"uller metric, contains a dense set of new primitive Teichm\"uller curves, and whose universal cover is not isomorphic to any Teichm\"uller space; it is analogous to the flex locus in $\mathscr M_{1,3}$ discovered by McMullen--Mukamel--Wright, which is related to the reflection group $W(G_2)$. The $H_3$ invariant subvariety is conjecturally the one found experimentally by Delecroix--R\"uth. In the Desboves case, we find a hexagonal polygonal billiard tables with optimal dynamics, and we show that it is the unique billiard giving rise to a Teichm\"uller curve in this invariant subvariety. Using this billiard, we find a new series of explicit Teichm\"uller curves. Our motivations come from non-abelian Hodge theory. Indeed, we conjecture that the flex and Desboves loci are loci where the character variety contains extra \emph{motivic subvarieties}, or, more concretely, extra \emph{non-abelian Hodge cycles}. This has consequences on the bi-algebraicity and the Weil--Petersson geometry of the flex and Desboves loci: for example, the flex and Desboves loci are conjecturally the first Weil--Petersson totally geodesic subvarieties which do not come from a covering construction. We provide numerical evidence for these conjectures. We speculate that the flex and Desboves loci, along with their many remarkable properties, fit into a general class of invariant subvarieties. Finally, we state several conjectures on general non-abelian Hodge cycles.

</details>

## Topology

### [An FS-Lattice Need Not Be a Linear Retract of an Algebraic FS-Lattice](https://arxiv.org/abs/2612.23588)
*Xiaoyong Xi, Chong Shen, Dongsheng Zhao* · `math.GN` · arXiv:2612.23588v1 · relevance 0.09

- **In one sentence**: The paper shows, by a counterexample, that an FS-lattice need not be a linear retract of an algebraic FS-lattice, answering a question posed by Huth, Jung and Keimel.
- **In plain words**: This is a pure mathematics paper about ordered structures called lattices, which are used to model topology and logic. The authors respond to an open question from other researchers by showing that one kind of lattice (an FS-lattice) cannot always be embedded in a larger, nicer kind (an algebraic FS-lattice) in a way that keeps the structure intact. The abstract states only this result; it gives no further details of the construction.
- **Why it matters**: It settles a specific open question, so it narrows what is possible for these structures. The abstract does not say how it connects to wider applications, so any broader significance is unclear from the text.
- **Background needed**: - Lattice: a partially ordered set where any two elements have a least upper bound and a greatest lower bound.
- FS-lattice: a lattice of a particular type related to the Frink/Scott-style ordered structures used in domain theory (exact definition not given in the text).
- Algebraic lattice: a lattice built from "compact" elements, in which every element is a limit of compact ones.
- Linear retract: a substructure that can be mapped back onto from the larger structure by a map that preserves the relevant structure, with the map fixing the substructure.
- Domain theory and topology: the study of ordered spaces used to model computation and continuity. · level: research-level

<details><summary>Original abstract</summary>

We answer a question of Huth, Jung and Keimel by showing that an \mbox{FS-lattice} need not be a linear retract of an algebraic one.

</details>

### [A cohomology theory for singquandles and state-sum invariants of singular links](https://arxiv.org/abs/2612.24216)
*V. G. Bardakov, M. Elhamdadi, T. A. Kozlovskaya et al.* · `math.AT` · arXiv:2612.24216v1 · relevance 0.09

- **In one sentence**: The paper develops algebraic structures (singquandles, singracks) tied to the Reidemeister moves of singular knot diagrams, gives a 3-groupoid description and a new cohomology theory, and shows that certain cocycles yield state-sum invariants of singular links.
- **In plain words**: The paper studies a mathematical tool for telling apart knots and links that have extra "singular" crossings, where two strands are glued at a point rather than crossing. The authors build a new algebraic system for these diagrams, check which of its rules are needed, and define a cohomology theory, a way of assigning counting-style scores to the diagrams. They then use these scores to build state-sum invariants, which are numbers that stay the same under the allowed moves on the diagram.
- **Why it matters**: The text reports that the cohomology theory is developed for singracks and singquandles for the first time, and that explicit singular knots with equal numbers of colorings are distinguished by the state-sum invariant. This suggests a more refined tool for singular knot theory, though the text does not say how widely it will be used.
- **Background needed**: - Knot and link: closed loops (or several loops) tangled in space, studied through diagrams with crossings.
- Reidemeister moves: local edits to a diagram (twists, slides) that do not change the knot; invariants must survive them.
- Singular knot: a knot where some strands are joined at a point instead of crossing.
- Quandle / singquandle: algebraic systems whose rules mirror the Reidemeister moves; "colorings" are labelings of diagram arcs that respect these rules.
- Groupoid, 3-groupoid: algebraic structures with objects and arrows (and higher arrows) that encode composition and consistency.
- Cohomology: a method that assigns algebraic invariants to a structure by studying functions on its pieces and whether they are consistent.
- State-sum invariant: a total computed by summing weights over all colorings of a diagram. · level: research-level

<details><summary>Original abstract</summary>

Singquandles are algebraic systems whose axioms come from the oriented Reidemeister moves of diagrams of singular knots and links. We give an equivalent definition of an oriented singquandle as a 3-groupoid, show that one of its axioms is redundant, and study verbal singquandles on groups. These include singquandles on conjugation quandles and on core quandles; for core quandles of free groups, we relate them to palindromes. Furthermore, we develop, for the first time, a cohomology theory for singracks and singquandles. We show that singquandle 2-cocycles and the singular shadow 3-cocycles arising from shadow colorings are exactly the cocycles of this theory that satisfy some compatibility condition, and that each of them gives a state-sum invariant of singular links. We also study extensions of singquandles by quandle modules and dynamical cocycles. Finally, we provide explicit examples of singular knots that have the same number of singquandle colorings but are distinguished by the state-sun invariant.

</details>

## Dynamical systems

### [The Topological Entropy of the Unitary M\"obius Function](https://arxiv.org/abs/2612.24742)
*Tian Caolin* · `math.NT` · arXiv:2612.24742v1 · relevance 0.16

- **In one sentence**: The paper shows that the sign sequence of the unitary Möbius function (-1)^ω(n) generates a symbolic dynamical system with topological entropy log 2, using sign changes from division at prime-square multiples and without assuming Chowla's conjecture.
- **In plain words**: The paper studies a simple sign pattern built from whole numbers: each number n gets +1 or -1 depending on whether it has an even or odd count of distinct prime factors. It asks how complex the sequence of these signs is, measured by topological entropy, a standard way to quantify how many distinct patterns a system can produce. The authors report that this entropy equals log 2, the maximum possible for a two-symbol system.
- **Why it matters**: Sign patterns of arithmetic functions are central to questions about randomness in the primes, and entropy is a tool from dynamical systems for measuring that randomness. The text says the proof avoids Chowla's conjecture, an open hypothesis that is often assumed in this area, but it does not say how far the result reaches beyond this one function.
- **Background needed**: - Möbius-type function: assigns +1 or -1 (or 0) to each integer based on its prime factorization.
- ω(n): the number of distinct prime factors of n (e.g. ω(12)=2, since 12=2²·3).
- Symbolic system: the set of all infinite sequences of symbols generated by repeatedly applying a rule; here the two symbols are +1 and -1.
- Topological entropy: a number measuring how many different patterns a system produces as sequences grow longer; log 2 is the maximum for two symbols.
- Chowla's conjecture: a widely believed but unproven statement that signs of the Möbius function show no correlations between shifts. · level: research-level

<details><summary>Original abstract</summary>

Let \(\omega(n)\) denote the number of distinct prime divisors of \(n\). We prove that the unitary M\"obius function \(g(n)=(-1)^{\omega(n)}\) generates a symbolic system with topological entropy \(\log 2\). The proof uses the sign changes induced by division at a prime-square multiple and is independent of Chowla's conjecture.

</details>

### [On dynamical structures of the real Jacobian conjecture](https://arxiv.org/abs/2612.24134)
*Changjian Liu, Yuzhou Tian* · `math.DS` · arXiv:2612.24134v1 · relevance 0.12

- **In one sentence**: The paper extends Sabatini's dynamical characterization of global injectivity from two to n dimensions via generalized Hamiltonian vector fields, and uses dynamical systems to build counterexamples to the real Jacobian conjecture with N centers and a uniform bound on centers for a given degree.
- **In plain words**: The question concerns whether a certain kind of polynomial map that never has a vanishing stretching factor must always be one-to-one, a claim called the real Jacobian conjecture. The paper rephrases this as a question about how the orbits of an associated flow behave, and extends a known two-dimensional version of that test to any number of dimensions. It also builds a new two-dimensional counterexample family, with N centers for any chosen N, and proves an upper bound on how many centers counterexamples of a given degree can have.</plain>
<parameter name="why">The real Jacobian conjecture is a well-known open-style problem in polynomial mappings, and the paper ties it to tools from dynamical systems, which may make such questions easier to analyse. The text does not show how far these results reach beyond this specific problem, so its wider importance is unclear.</why>
<parameter name="background">- A polynomial map sends points of R^n to R^n using polynomial formulas.
- Injective means one-to-one: different inputs never give the same output.
- The Jacobian determinant measures local stretching; requiring it to be nonzero everywhere means the map is locally invertible.
- The conjecture says such a map must be globally one-to-one; Pinchuk gave a counterexample in dimension two, so the real version is false there.
- A vector field assigns a direction of motion at each point; its orbits trace flow paths.
- A Hamiltonian vector field comes from an energy function; its level sets are the energy surfaces.
- A center is a equilibrium point around which nearby orbits circle without spiralling in or out.
- Degree is the highest power appearing in the polynomials.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The $n$-dimensional real Jacobian conjecture, formulated by Randall in 1983, claims that if a polynomial map $F=\left(f_1,\ldots ,f_n\right):\mathbb{R}^n\rightarrow\mathbb{R}^n$ satisfying $\det DF\left(\mathbf{x}\right)\neq0$ for all $\mathbf{x}\in\mathbb{R}^n$ is injective. However, Pinchuk gave a counterexample for the two-dimensional. Afterwards, Sabatini provided an essential dynamical tool to study the two-dimensional real Jacobian conjecture, that is, the dynamical condition of global injectivity. This paper is divided into two parts. Firstly, we introduce the generalized Hamiltonian vector field to extend the Sabatini's result to the $n$-dimensional. Namely, $F$ is injective if and only if each energy level of the corresponding generalized Hamiltonian vector field is a compact, connected, smooth hypersurface, and it bounds a bounded open set containing the origin. Secondly, we investigate the counterexamples for the two-dimensional real Jacobian conjecture from the dynamical systems point of view. The Pinchuk map considered by Campbell has at most two centers for its dynamical characteristics. We provide a new counterexample whose dynamical characteristics have $N$ centers for any given $N\in\mathbb{N}^+$. Moreover, we obtain a uniform upper bound on the number of centers for the family of all counterexamples of any given degree.

</details>

## Combinatorics

### [Disordered monomer-dimer ground states on bipartite graphs](https://arxiv.org/abs/2612.23299)
*Mihyun Kang, Mike Liu* · `math.PR` · arXiv:2612.23299v1 · relevance 0.12

- **In one sentence**: The paper constructs a local, unimodular description of the unique ground state of the disordered monomer-dimer model on random bipartite graphs with i.i.d. vertex and continuous edge weights, and shows under a convexity assumption that the unimodularity constraint can be dropped, using loopy belief propagation on the limit object; the approach extends to b-matchings and flow problems.
- **In plain words**: This paper is about a pairing problem on networks: choose which nodes are paired up along edges (dimers) or left single (monomers) so the total weight is as favourable as possible, with random weights on nodes and edges. The authors describe how the optimal arrangement looks locally, as seen from a typical point in a large random network. Under a convexity condition on the weight distributions, they show the local description is the right one without needing the extra "uniform rooting" constraint, and the method also covers related matching and flow problems.
- **Why it matters**: It addresses why a class of disordered optimisation problems that physicists long treated as well behaved (replica symmetric) can be understood rigorously via local limits and belief propagation. The text does not establish wider consequences beyond this model and its generalisations, so its reach beyond these settings is unclear from the abstract alone.
- **Background needed**: - Graph: nodes (vertices) joined by edges; a bipartite graph splits nodes into two classes with edges only between classes.
- Matching: a set of edges no two sharing a node; a dimer covers two nodes, a monomer covers one; a b-matching allows up to b edges per node.
- Ground state: the lowest-energy (here, best-weight) configuration in a disordered system with random weights.
- Local limit: the picture of a large random graph as seen from a typical vertex or edge.
- Unimodularity: a symmetry condition on random rooted graphs, a generalisation of choosing the root uniformly at random.
- Belief propagation: a message-passing algorithm on graphs, exact on trees and used heuristically elsewhere; "replica symmetry" is a physics notion about the uniqueness of such solutions.
- i.i.d.: independent and identically distributed random variables. · level: research-level

<details><summary>Original abstract</summary>

It is well known that the ground state of disordered monomer-dimer configurations on weighted graphs can be solved in polynomial time. In the physics literature, this led to the conviction that this class of optimisation problems is replica symmetric, which itself finds its explanation in the fact that an underlying belief propagation procedure has a unique solution and can be locally approximated. For many classes of random graphs, a local limit can be constructed, representing the local shape around a specified vertex or edge. When rooted uniformly, this limit must satisfy a well-known generalisation of uniform rooting called unimodularity. In this paper, we first provide a local and almost sure construction of the unique unimodular ground state of the disordered monomer-dimer model on any random unimodular bipartite graph with i.i.d.~vertex weights and i.i.d.~edge weights under the assumption that the edge weights are continuous. We then prove that, under a convexity assumption on the weight distributions, the unimodular constraint can be safely removed. This proof relies on a loopy belief propagation procedure on the limiting object, and extends to $b$-matchings and related flow problems.

</details>

### [The Multicolour Ramsey Number of Triangle-free Graphs with Bounded Degree](https://arxiv.org/abs/2612.25134)
*Sean Jaffe, Daniel Naylor* · `math.CO` · arXiv:2612.25134v1 · relevance 0.09

- **In one sentence**: The paper proves an upper bound of the form 2^{Δ^{1+o(1)}}·|H| on the multicolour Ramsey number of a bounded-degree graph H whose edges each lie in few triangles.
- **In plain words**: Ramsey theory asks how big a network must be before any colouring of its connections in a few colours is forced to contain a particular pattern. This paper studies a sparse pattern H (each point has few connections, and each connection sits in only a few small triangles) and gives an upper limit on how large the network must be, when the connections are coloured in r colours. The bound is exponential in the maximum number of connections per point, with the exponent only slightly off from linear.
- **Why it matters**: Ramsey numbers are notoriously hard to pin down, so bounds that stay manageable for sparse patterns are of interest to specialists. The text does not say how the result compares with earlier bounds or what applications it has, so its wider significance is unclear from this text alone.
- **Background needed**: - A graph is a set of points (vertices) joined by lines (edges).
- Maximum degree Δ: the largest number of edges meeting at any one vertex.
- A triangle is three vertices all joined to each other; the paper restricts how many triangles each edge can belong to.
- r-colour Ramsey number R_r(H): the smallest N such that any r-colouring of the edges of the complete graph on N vertices contains a copy of H in a single colour.
- |H| denotes the number of vertices of H.
- Notation o(1) means a quantity that goes to 0 as Δ grows, so Δ^{1+o(1)} is roughly Δ up to lower-order factors. · level: research-level

<details><summary>Original abstract</summary>

We show that if $H$ is a graph of maximum degree $\Delta$ and every edge of $H$ is contained in at most $\Delta^{o(1)}$ triangles, then the $r$-colour Ramsey number $R_r(H)$ satisfies \[ R_r(H) \le 2^{\Delta^{1 + o(1)}}|H| ,\] where the $o(1)$ tends to $0$ as $\Delta \to \infty$.

</details>

## Numerical analysis

### [Monte Carlo and Mixed Finite Element Schemes for Heterogeneous Subdiffusion](https://arxiv.org/abs/2612.23647)
*Daniel Han, William McLean* · `math.NA` · arXiv:2612.23647v1 · relevance 0.15

- **In one sentence**: The paper presents a Monte Carlo random-walk simulation and a mixed finite element scheme, solved in Laplace space with quadrature inversion, for subdiffusion whose fractional exponent varies with position.
- **In plain words**: The paper looks at how particles spread through a material when the way they spread changes from place to place, a pattern called anomalous diffusion. The authors compute both the particle density and the flux (the rate of movement), using two methods: direct random-walk simulation, which is slow but serves as a check, and a faster numerical scheme based on a pair of equations. They report that the scheme works on several one- and two-dimensional examples.</plain>
<parameter name="why">Standard fast methods for anomalous diffusion assume the spreading behaviour is the same everywhere, so this work addresses a harder, more realistic case where it varies with position. The text does not say what specific applications it targets, so its wider significance is uncertain from this summary alone.</why>
<parameter name="background">- Diffusion: the spreading of particles from high to low concentration over time.
- Anomalous (subdiffusion): spreading that is slower than ordinary diffusion, often modelled with fractional time derivatives (a memory-based way of writing time dependence).
- Continuous-time random walk: a simulated particle that waits random times between random moves.
- Finite element method: splitting a region into small pieces and solving an approximate equation on them.
- Raviart–Thomas and discontinuous piecewise-constant elements: specific choices of approximating functions for flux and density; the flux is kept consistent so mass is conserved locally.
- Laplace transform and numerical inversion: converting a time problem into an algebraic one and then back, using a quadrature (weighted sum) approximation.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We describe two numerical methods for computing the density and flux of particles undergoing spatially heterogeneous anomalous diffusion. Numerical methods for the spatially homogeneous case can exploit the fact that the fractional time derivative commutes with the spatial derivatives, a property that breaks down if the fractional exponent is permitted to be a function of position. Our first method uses direct stochastic simulation of the underlying continuous-time random walk, and is computationally expensive even at low resolutions but provides an independent comparator for our second method. The latter works with the continuum description of anomalous diffusion in the form of a coupled pair of partial differential equations. A mixed finite element method discretises this system in space to yield a large, sparse and stiff system of ordinary integro-differential equations that is reduced, via Laplace transformation, to a system of algebraic equations, some of whose coefficients are functions of the transform variable. The density and flux are then recovered at selected times using a quadrature approximation to the Laplace inversion formula. Thus, for each quadrature point in the complex plane, a linear system must be solved to obtain the transforms of the density and flux. Several numerical examples in one and two dimensions demonstrate the effectiveness of our mixed finite element scheme. The flux is approximated using lowest-order Raviart--Thomas elements, and the density with piecewise constants (that is, discontinuous $P_0$ elements). Local conservation of mass holds and the scheme is robust to jumps in the fractional exponent and equation coefficients across element boundaries. Such jumps generally cause the density to be discontinuous across the same interfaces, making the use of discontinuous elements advantageous.

</details>

### [Periodic and Divergence-Free Neural Networks: Approximation Theory and Applications to Nonlocal PDEs](https://arxiv.org/abs/2612.23977)
*Elie Abdo, Lihui Chai, Joe Germany et al.* · `math.NA` · arXiv:2612.23977v1 · relevance 0.15

- **In one sentence**: The paper proves Sobolev approximation theorems for periodic neural network constructions (Fourier Feature and Fourier Truncation Networks) and their divergence-free variants, then applies them to error analysis for 2D Navier–Stokes and a fractional advection–diffusion equation.
- **In plain words**: The paper studies neural networks built so that their outputs are periodic (they repeat smoothly over a fixed box) and, for flow problems, automatically have zero divergence, meaning no sources or sinks, as incompressible fluid does. The authors prove these networks can approximate such functions arbitrarily well in a standard smoothness sense, and they derive total error bounds for two equations, 2D Navier–Stokes (fluid flow) and a fractional advection–diffusion equation. Their experiments suggest that building the constraints directly into the network beats a penalty-based physics-informed network of similar size and cost, at least for Navier–Stokes in their tests.
- **Why it matters**: Hard-wiring physical constraints like periodicity and incompressibility into a network, rather than hoping a penalty term enforces them, is a design choice that affects accuracy and reliability in scientific machine learning. The paper's theory covers both approximation and error sources, though its numerical evidence is limited to the experiments reported, so the practical scope is not yet clear.
- **Background needed**: - Neural network: a parameterized function fitted to data or to an equation; "approximation" means how closely it can match a target function.
- Periodic function: repeats itself over a fixed interval, like a wave pattern on a torus.
- Divergence-free vector field: a flow with no net creation or loss of fluid at any point, as in incompressible fluid.
- Sobolev space H^m: a measure of smoothness counting both function values and derivatives up to order m.
- Fourier features: sine and cosine waves of increasing frequency used as inputs; truncation means keeping only finitely many of them.
- Navier–Stokes equations: the standard equations for viscous fluid flow.
- Fractional Laplacian: a nonlocal diffusion operator, where a point is affected by distant points, not just neighbors; truncating it introduces an approximation error.
- Physics-informed neural network (PINN): a network trained with a penalty term that asks it to nearly satisfy the governing equation. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we establish approximation theorems for two neural network constructions that strictly impose periodicity: Fourier Feature Networks and Fourier Truncation Networks. We prove Sobolev approximation results for both methods and study the approximation properties and limitations of sine-only features. We prove that the divergence-free versions of both constructions approximate periodic, divergence-free vector fields arbitrarily well in $H^m$ for every integer $m \geq 0$. We then derive generalization and total error estimates for the two-dimensional Navier--Stokes system and a fractional advection--diffusion equation, including the error caused by truncating the fractional Laplacian. Numerical experiments illustrate the approximation results and show that, for the Navier--Stokes equations, the exactly constrained networks are more accurate than a penalty-based physics-informed network of comparable size and cost in our experiments.

</details>

## Logic and foundations

### [Sacks's Embedding Conjecture is independent of ZFC](https://arxiv.org/abs/2612.23456)
*Keshav Srinivasan* · `math.LO` · arXiv:2612.23456v1 · relevance 0.11

- **In one sentence**: The paper shows, assuming ZFC is consistent, that Sacks's embedding conjecture for height-three locally countable partial orders is independent of ZFC (via Sacks forcing), formalizes this independence proof in Lean, and proves in ZFC an embedding result for orders of size at most the dominating number.
- **In plain words**: The problem concerns whether certain ordered structures can be packed faithfully into the ordering of how hard computational problems are relative to one another (Turing degrees). The paper shows that a long-standing conjecture about this packing is neither provable nor refutable from the standard axioms of set theory, assuming those axioms are consistent. It also checks the independence argument with a computer proof assistant (Lean), and proves a related packing result in standard set theory for smaller structures.
- **Why it matters**: Sacks's conjecture is one of the oldest open questions in computability theory, so a clean independence result settles what kind of proof could ever resolve it. The Lean formalization is a concrete, checkable record of the argument; how far its methods reach beyond this problem is not stated in the text.
- **Background needed**: - Turing degrees: a way of ranking computational problems by how much information one needs to solve another; they form a partial order.
- Partial order: a set with a "comes before or equal" relation that need not compare every pair.
- Locally countable: each element has only countably many elements below it in a suitable sense (the text does not spell out the exact definition).
- Embedding: a structure-preserving one-to-one map of one ordered set into another.
- Continuum and dominating number: cardinal sizes of the real numbers and of a certain family of functions; "at most the dominating number" is a size bound.
- ZFC: the standard axioms of set theory; independence means the statement can be neither proved nor disproved from them.
- Forcing: a technique for building models of set theory in which a chosen statement holds or fails; Sacks forcing is one specific variant.
- Lean: a proof assistant that checks formal mathematical proofs by machine. · level: research-level

<details><summary>Original abstract</summary>

Sacks's embedding conjecture, one of the oldest problems in computability theory, states that every locally countable partial order of size at most continuum is embeddable into the partial order of Turing degrees. We use Sacks forcing to prove that Sacks's embedding conjecture, even for height three, is independent of ZFC, assuming that ZFC is consistent. We give an end-to-end formalization of this independence proof in Lean with no extra axioms. In the final part of the paper, we prove in ZFC that every locally countable partial order of cardinality at most the dominating number is embeddable into the partial order of the Turing degrees, with one-to-one reductions witnessing the positive comparisons.

</details>

### [The strength of killing CH by adding a real](https://arxiv.org/abs/2612.24228)
*Mohammad Golshani, Ralf Schindler, Shervin Sorouri* · `math.LO` · arXiv:2612.24228v1 · relevance 0.10

- **In one sentence**: Under GCH and the assumption that 0-long does not exist, the paper shows that if adding one real to a GCH model L[A] to get L[A,x] keeps the same cardinals and the continuum is at least λ > ℵ1, then the common core model has at least λ measurable cardinals (or η measurable cardinals in the special case λ = η⁺ with cf(η) = ω).
- **In plain words**: Set theorists study which infinite sizes exist and how many sets of each size there are. This paper asks what happens when a single new real number (a point on the number line) is added to a model of set theory and the continuum, the size of the real numbers, is forced to become large while all cardinal sizes stay the same. The result is a lower bound: the paper shows that such a situation forces the common core model to contain many measurable cardinals, which are large-cardinal objects of a specific strength.
- **Why it matters**: It measures how much large-cardinal strength is needed to make the continuum large by adding only a real while preserving cardinals, a question about the limits of forcing. The text does not say what broader applications it has, so its wider significance is unclear from this text alone.
- **Background needed**: - Set theory models: V and W are universes of sets; L[A] is a model built from a set of parameters A, and L[A,x] adds a real x.
- Continuum: the cardinality of the real numbers; CH (continuum hypothesis) says it equals ℵ1, and GCH extends this to all cardinals.
- Cardinals and cofinality: sizes of infinite sets; cf(η) = ω means η is a limit of a countable sequence.
- Measurable cardinals: a standard large-cardinal notion, stronger than many others; they measure "consistency strength."
- Core model: a canonical inner model that captures the large cardinals of the universe when they are not too strong.
- 0-long: a large-cardinal-type hypothesis assumed absent here.
- Forcing: a technique for extending a model of set theory by adding new sets. · level: research-level

<details><summary>Original abstract</summary>

Assume $W = L[A] \subset V = L[A,x]$ have the same cardinals, where $x$ is a real and $W$ is a model of GCH. Assuming that 0-long does not exist, we show that if the continuum is at least $\lambda > \aleph_1$ in $V$, then the common core model has at least $\lambda$ measurable cardinals, except possibly when $\lambda =\eta^+$ and $cf^V({\eta}) = {\omega}$, in which case it has at least ${\eta}$ measurable cardinals.

</details>

## Mathematical physics

### [The complete arithmetic transition for the almost Mathieu operator](https://arxiv.org/abs/2612.23167)
*Svetlana Jitomirskaya, Wencai Liu* · `math-ph` · arXiv:2612.23167v1 · relevance 0.11

- **In one sentence**: The paper gives an explicit arithmetic formula for the exponent R(α,θ) at which the spectral type of the almost Mathieu operator changes, proving singular continuous spectrum below it and localization above it, and leaving only the boundary case open.
- **In plain words**: This is about a standard model of a quantum particle hopping on a one-dimensional lattice with a quasi-periodic background, the almost Mathieu operator. The paper gives a precise number-theoretic formula that predicts where the particle's behavior switches from spreading out to getting stuck. The authors prove the behavior on either side of that switching point, but not exactly at it.
- **Why it matters**: The result pins down a transition that had been understood only in parts, which is why it matters to specialists in spectral theory and quasi-periodic operators. The text does not say how far the arithmetic formula extends to other models, so any wider connection is unclear from this abstract alone.
- **Background needed**: - Operator/spectrum: a mathematical operator whose spectrum is the set of energies a quantum system can take.
- Almost Mathieu operator: a discrete Schrödinger operator with a cosine-type potential whose frequency α is irrational; λ sets the strength of the potential.
- Localization: eigenstates decay exponentially, so the particle stays trapped near one place.
- Singular continuous spectrum: a spectral type with no point eigenstates and no normal spreading, an intermediate, "critical-like" behavior.
- Small divisors: quantities measuring how close α or the phase θ comes to rational numbers; they control the arithmetic exponent R.
- Subcritical/critical/supercritical: regimes of the coupling λ relative to 1; the transition here lies in the supercritical regime. · level: research-level

<details><summary>Original abstract</summary>

We give an explicit arithmetic formula for the spectral transition of the almost Mathieu operator. For every irrational frequency \(\alpha\) and phase \(\theta\), the formula defines an exponent \(R(\alpha,\theta)\) through a product of frequency and phase small divisors. We prove purely singular continuous spectrum for \(0<\ln|\lambda|<R\) and localization for \(\ln|\lambda|>R\). Together with the known subcritical and critical results, this determines the spectral type except at the supercritical transition boundary \(\ln|\lambda|=R>0\).

</details>

### [Adding edges to type-0A superstrings I: The matrix integral](https://arxiv.org/abs/2612.23221)
*Saptaswa Ghosh, Sounak Pal* · `hep-th` · arXiv:2612.23221v1 · relevance 0.09

- **In one sentence**: The paper builds a zero-dimensional matrix integral for two-dimensional type-0A superstring theory with matter central charge 3/2, computes its spectral curve and closed-string amplitudes via topological recursion, and checks the genus-one one-point amplitude against a worldsheet computation that fixes one normalization constant.
- **In plain words**: The paper studies a simplified toy model of string theory in two dimensions, where a theory of strings is described by a matrix integral (a kind of averaged sum over random matrices). The authors build such a matrix integral for a version of the theory with fermions, and derive its predictions for how closed strings behave. They then compare one of these predictions with a direct calculation on the string's worldsheet (the two-dimensional surface the string sweeps out), and use the match to pin down a constant that the worldsheet calculation left open.
- **Why it matters**: It tests a proposed link between three descriptions of the same physics: the string worldsheet, a matrix quantum mechanics, and this zero-dimensional matrix integral. Whether that proposed correspondence holds beyond the cases checked here is not something the text settles.
- **Background needed**: - String theory: models in which particles are tiny vibrating strings; "two-dimensional" means a toy version with one space and one time direction.
- Superstrings and fermions: strings with fermion-like partners; the "type 0A" label refers to a specific version of the theory.
- Matrix integral: an integral over matrices, used as a compact generating device whose expansion encodes string amplitudes.
- Topological recursion: a recipe that builds these amplitudes systematically from a curve, here x = cos^2 z, y = sqrt(2) tan z.
- Genus: the number of handles of a surface; genus one means a torus, and a one-point amplitude means one closed string is involved.
- Spin structures and GSO projection: choices of how fermions wrap around a torus, and a rule that selects which states the theory keeps.
- Resurgence: a mathematical framework relating perturbative series to their non-perturbative corrections. · level: research-level

<details><summary>Original abstract</summary>

We construct a zero-dimensional matrix integral for two-dimensional superstring theory with matter central charge $(c_{\mathrm{m}}=\frac{3}{2})$ on time-independent backgrounds. In terms of a covering coordinate $z$, the spectral curve takes the form $x(z)=\cos^{2}z$ and $y(z)=\sqrt{2}\tan z$ at zero RR flux. We compute the spectral differentials by topological recursion and obtain the closed-string amplitudes from their residues. This construction allows us to explore a proposed resurgent triality among the closed-string worldsheet theory, its dual matrix quantum mechanics, and the zero-dimensional matrix integral. At genus one, the residues at the regular points and the hard edges give a closed expression for the one-point amplitude. We independently compute the corresponding torus one-point amplitude for a Neveu-Schwarz-Neveu-Schwarz (NS-NS) state by implementing the type 0A Gliozzi-Scherk-Olive (GSO) projection in the worldsheet spin-structure sum. We isolate the contribution of the unique odd spin structure, for which the worldsheet fermions are periodic around both cycles of the torus. Matching the worldsheet amplitude to the matrix-integral prediction fixes the combination of worldsheet normalization constants that multiplies this odd-spin contribution.

</details>

## Optimization and control

### [Sensitivity of Distributionally Robust Optimization in the Adapted Bures--Wasserstein Space](https://arxiv.org/abs/2612.24152)
*Beatrice Acciaio, Daniel Bartl, Annemarie Grass et al.* · `math.OC` · arXiv:2612.24152v1 · relevance 0.13

- **In one sentence**: The paper derives explicit first-order expansions of optimal values for multiperiod stochastic optimization and optimal stopping problems under small perturbations of Gaussian models in finite discrete time, measured by the adapted Wasserstein distance, using the adapted Bures–Wasserstein geometry and a randomized-control compactification that avoids uniqueness assumptions on optimal controls.
- **In plain words**: The paper asks how much the best achievable result of a multi-step decision problem changes when the underlying random model is nudged slightly. The decisions can include choosing when to stop, and the nudges are restricted so the model keeps its structure, here Gaussian (bell-curve-type) randomness evolving over time. The authors give explicit formulas for the first-order change in the optimal value and prove them with a probabilistic reformulation that does not need the best strategy to be unique.
- **Why it matters**: Robustness to model error matters wherever decisions are made under uncertain forecasts, such as finance and control. The text only covers a specific Gaussian, finite-time setting, so its wider reach is unclear from this excerpt alone.
- **Background needed**: - Stochastic optimization: choosing a strategy to maximize or minimize an expected outcome when parts of the future are random.
- Optimal stopping: deciding the best time to take an action (for example, sell an asset), based on information revealed so far.
- Wasserstein distance: a way to measure how far apart two probability models are, by the cost of moving one distribution's mass onto the other.
- Adapted (nested) Wasserstein distance: a version that respects the flow of information over time, so a model cannot "peek" at the future.
- Bures–Wasserstein geometry: a geometric structure on Gaussian distributions, described via their covariance matrices.
- First-order expansion: a linear approximation of how a value changes for small perturbations.
- Distributionally robust optimization: optimizing against the worst model within a set of plausible models. · level: research-level

<details><summary>Original abstract</summary>

We study the sensitivity of multiperiod stochastic optimization and optimal stopping problems to small perturbations of the underlying probabilistic model. In many applications, such perturbations should preserve structural properties of the reference model. For Gaussian processes in finite discrete time, endowed with the adapted Wasserstein distance, we derive explicit first-order expansions of the corresponding optimal values. Our analysis builds on the recently established geometry of the adapted Bures--Wasserstein space. The proof also employs a probabilistic compactification via randomized controls and stopping times, allowing us to circumvent the restrictive uniqueness assumptions on optimal controls imposed in earlier works.

</details>

### [A coercivity framework for stability and numerical solution of elliptic optimal control problems](https://arxiv.org/abs/2612.24318)
*Herbert Egger, Stefan Takacs, Benedikt Oppeneiger* · `math.OC` · arXiv:2612.24318v1 · relevance 0.12

- **In one sentence**: The paper gives coercivity-based conditions guaranteeing well-posedness of linear-quadratic optimal control problems in Hilbert spaces, with locality and size-independent constants, and shows Krylov solvers with Riesz-map and overlapping Schwarz preconditioners (no coarse solver) for the resulting systems.
- **In plain words**: The paper studies how to steer a system described by partial differential equations, such as heat or diffusion processes, using a finite number of actuators while observing it through sensors. It sets out mathematical conditions under which the best-control problem has a unique, stable solution, and these conditions are tied to whether the system can be stabilized and observed. The authors also describe how the resulting large equations can be solved efficiently with iterative methods and preconditioners, and they illustrate the theory with numerical experiments.
- **Why it matters**: Designing control for large spatial systems often becomes computationally expensive as the problem grows, so conditions that hold with constants independent of problem size could matter for scalable numerical methods. The text does not show how broadly the framework applies beyond the examples given, so its practical reach is uncertain from this summary alone.
- **Background needed**: - Optimal control: choosing inputs (controls) that make a system's behaviour close to a target at minimal cost.
- Linear-quadratic problem: a standard setup where the system is linear and the cost is quadratic (sum of squared errors and effort).
- Hilbert space: an infinite-dimensional space of functions generalising ordinary geometry, used for PDEs.
- Coercivity: a condition that an operator is bounded away from zero in a strong sense, which guarantees solvability and stability.
- Stabilizability and detectability: whether unstable parts of a system can be controlled, and whether they can be inferred from measurements.
- Galerkin approximation: replacing an infinite-dimensional problem with a finite-dimensional one for computation.
- Krylov subspace methods and preconditioners: iterative solvers for large linear systems, with preconditioners speeding convergence.
- Riesz mapping and overlapping Schwarz methods: specific tools for building such preconditioners by splitting the domain into overlapping pieces. · level: research-level

<details><summary>Original abstract</summary>

We study linear-quadratic optimization problems in Hilbert spaces covering a wide class of applications, including the optimal control of partial differential equations or graph Laplacians. The well-posedness of the optimization problems and the associated optimality systems is established under coercivity conditions on certain operators, closely related to the control-theoretic concepts of stabilizability and detectability. Our abstract framework is motivated by infinite-dimensional systems that are controlled with a finite but possibly large number of actuators and sensors, which are sufficiently well distributed in space. For such problems, the coercivity conditions required for our analysis hold locally and then also globally with constants independent of the problem size. Since we formulate the well-posedness in terms of coercivity conditions, well-posedness and all further results carry over immediately to finite-dimensional problems obtained by Galerkin approximation of the state equation. We will further show that the resulting problems can be solved efficiently via Krylov subspace methods with appropriate preconditioners, including approximate Riesz mappings and overlapping Schwarz methods without coarse solver. The latter is a direct consequence of the above-mentioned locality. The theoretical findings are further illustrated with numerical experiments.

</details>

## Statistics theory

### [Change-Point Detection with the Shortest Hamiltonian Path: Exact Inference and Optimal Localisation in Any Dimension](https://arxiv.org/abs/2612.23958)
*Spandan Ghoshal, Trisha Dawn, Angshuman Roy et al.* · `stat.ME` · arXiv:2612.23958v1 · relevance 0.09

- **In one sentence**: A nonparametric change-point test in any dimension that links observations by a shortest Hamiltonian path, with exact finite-sample p-values and confidence sets, a purity-based analysis of cheaper path substitutes (greedy, 2-opt, Hilbert curve), and consistency, optimal localisation in fixed dimension, and minimax detection of mean and scale changes in high dimension.
- **In plain words**: The paper addresses the question of whether a sequence of observations changes its underlying distribution partway through, and if so, where. The method connects the data points into a shortest route that visits each once, then looks for a split in that route that the route rarely crosses, which signals a change. The authors report that this gives exact p-values without resampling and a confidence set for the change location, and that cheaper routes can stand in for the shortest one.
- **Why it matters**: Change-point detection is used in areas such as quality control, signal monitoring and genomics, and the method's exact p-values and ability to work when dimensions exceed the sample size are useful properties. The text does not discuss applications beyond simulated and real-data illustrations, so its practical reach is unclear from this summary alone.
- **Background needed**: - Change-point: a time (or index) at which the distribution of a sequence shifts.
- Hamiltonian path: a route through all data points visiting each exactly once; the shortest such route is hard to find exactly, so cheaper approximations (greedy, 2-opt, Hilbert-curve ordering) are used.
- p-value: the probability of seeing a result at least as extreme if there were no change; "exact" means it holds for the given sample size without approximation.
- Confidence set: a range of locations likely to contain the true change-point, with stated coverage.
- Consistency and minimax rates: the test eventually detects any change in fixed dimension, and in high dimension achieves the best possible detection rate up to constants.
- Nonparametric: makes no assumption about the specific form of the distributions. · level: research-level

<details><summary>Original abstract</summary>

We propose a nonparametric method for detecting and locating a change in the distribution of a sequence of observations, in any dimension, including dimensions far larger than the sample size. The observations are joined by a shortest Hamiltonian path, the shortest route that visits each of them once, and a change shows up as a split of the sequence that the path rarely crosses. Because the path is a line, the null distribution of the test statistic is the same for all data of a given sample size: p-values are exact and need no resampling, and the method also gives a confidence set for the change-point with exact coverage in finite samples. A single quantity, the purity of the path at the change-point, governs how well the change is detected and located. It splits into a part that depends only on the two distributions and a part that depends only on the path, and this tells us which cheaper orderings can replace the shortest path, among them greedy and 2-opt paths and the order along a Hilbert curve. In fixed dimension the test is consistent against any change and the change-point is located with error bounded in probability, which is optimal; in high dimension, with the sample size fixed, a greedy version of the path detects changes in mean and in scale at the minimax rates. The method extends to several change-points and to serially dependent data, and is illustrated on simulated and real data.

</details>

### [Domain adaptation under label shift with unobserved target responses: a sieve density ratio weighting approach](https://arxiv.org/abs/2612.24489)
*Zichen Liu, Qihua Wang, Yuhang Han* · `stat.ME` · arXiv:2612.24489v1 · relevance 0.06

- **In one sentence**: A sieve-based density ratio weighting estimator for target-population parameters under label shift when target responses are unobserved, with consistency, asymptotic normality, a semiparametric efficiency claim in the continuous case, and a closed-form variance estimator.
- **In plain words**: The paper deals with a common situation where a model trained on one group of people must be applied to a different group, but the outcome of interest is not recorded in the new group. The authors propose a way to reweight the observed data so that estimates for the new group can be made without assuming a specific parametric model for how the groups differ. They report theoretical guarantees and simulations, plus an application to visceral adipose tissue data from a US national health survey.
- **Why it matters**: Problems where the outcome is missing in the target setting, and the population mix shifts, show up in health, economics and policy evaluation, so a method that avoids strong modeling assumptions and gives usable confidence intervals is of practical interest. The text does not indicate how the method compares with existing approaches beyond its stated properties.
- **Background needed**: - Domain adaptation: using information from a source dataset to learn about a different target dataset.
- Label shift: the distribution of the outcome (label) changes across datasets while the distribution of covariates given the outcome is assumed to stay the same.
- Density ratio: the ratio of two probability densities; here it reweights source observations to look like the target.
- Estimating equations: a way of defining a parameter as the solution to an equation involving the data.
- Sieve estimation: approximating an unknown function with a growing family of simple functions (here linear sieves) rather than fixing a parametric form.
- Consistency, asymptotic normality, semiparametric efficiency: standard large-sample properties meaning the estimator converges to the truth, is approximately normal for inference, and is as precise as theory allows.
- Wald test and confidence interval: standard tools for testing and quantifying uncertainty of an estimate. · level: research-level

<details><summary>Original abstract</summary>

This paper studies domain adaptation under label shift when target responses are unobserved. To estimate target parameters defined by estimating equations, we propose a sieve density ratio weighting estimator that recovers the marginal response density ratio by matching covariate moments over linear sieves without parametric or working-model assumptions. We establish the consistency and asymptotic normality of the proposed estimators for both continuous and discrete responses, and prove semiparametric efficiency in the continuous case. We further construct a closed-form consistent estimator of the asymptotic variance or covariance matrix that avoids solving integral equations and directly yields confidence intervals and Wald tests. Simulations and an application to visceral adipose tissue data from the National Health and Nutrition Examination Survey illustrate the finite-sample performance of the method.

</details>

## Statistical methods and applications

### [Preventing Calibration Bias From Item Launches Under Population Change](https://arxiv.org/abs/2612.23215)
*Paul A. Jewsbury, Manqian Liao, Marco S. Chen et al.* · `stat.ME` · arXiv:2612.23215v1 · relevance 0.13

- **In one sentence**: In continuous testing, the paper shows that launching new items while the examinee population drifts over test dates biases item difficulty calibration even under a correctly specified IRT model, and that allowing the latent distribution to differ across time blocks between launches removes the bias.
- **In plain words**: Some testing programs add and retire test questions throughout the year, while the group of people taking the test gradually changes in skill. This paper shows that when a new question is introduced at a time when the test-taker population has shifted, its estimated difficulty can end up systematically wrong, even if the statistical model is otherwise correct. The authors report that the error builds up over repeated launches, and that modeling the population as changing across the periods between launches removes the bias in their simulations.
- **Why it matters**: Continuous testing is widely used, so biased question difficulty estimates would affect scores and comparisons over time. The paper's specific claim is that the bias comes from ignoring test date, and that accounting for it fixes the problem; the text supports this with simulations, including one based on an operational score trajectory, but the scope beyond those simulations is not stated.
- **Background needed**: - Item response theory (IRT): a family of statistical models that estimate both how hard each test question is and how skilled each test-taker is.
- Calibration: estimating the difficulty parameters of questions from response data.
- Anchor items: questions already calibrated and kept in use, used to link new estimates to an existing scale.
- Anchor reliability: how well the anchor items measure the trait; the paper's bias formula scales with one minus this value.
- Missing at random vs. non-ignorable missingness: data are missing at random given test date, but a model that leaves out test date will treat that missingness as non-ignorable and get biased results.
- Latent distribution: the underlying distribution of skill in the population, which here shifts with test date.
- Item parameter drift: a gradual change in an item's estimated parameters over time that is not real, here caused by unmodeled population change. · level: research-level

<details><summary>Original abstract</summary>

In continuous testing programs, items are launched and retired throughout the year while the proficiency distribution changes with test date. We show that this combination can bias item calibration even when the item response model is correctly specified. The missing data created by a launch are missing at random given test date but non-ignorable for calibration models that omit it. A launched item's difficulty is biased by the unmodeled population shift times one minus the anchor reliability, and over repeated launches the bias accumulates until population change appears entirely as item parameter drift. Allowing the latent distribution to differ across time blocks bounded by launches removes the bias. Simulations, including one based on an operational score trajectory, support these results.

</details>

### [Bayesian Nonparametric Modeling of Solid Cancer Mortality Among Atomic Bomb Survivors](https://arxiv.org/abs/2612.23373)
*A. M. Decker, R. S. Kemp* · `physics.soc-ph` · arXiv:2612.23373v1 · relevance 0.13

- **In one sentence**: Re-examines the linear no-threshold model of radiation-linked solid cancer mortality in the Life Span Study of atomic bomb survivors, using Bayesian nonparametric methods such as Bayesian Additive Regression Trees and 20-fold cross-validation with PSIS-LOO scoring.
- **In plain words**: This paper looks again at how radiation dose relates to the risk of dying from solid cancers, using health records of atomic bomb survivors from Hiroshima and Nagasaki followed from 1950 to 2003. The authors compared the simple straight-line dose-response shape used in an earlier official report against more flexible statistical models. They found that a straight-line dose response combined with flexible effects for factors like age was the best of the models they tested, though only slightly better and with considerable uncertainty.
- **Why it matters**: Dose-response shapes at low radiation levels feed directly into radiation protection standards, so checking the straight-line assumption matters for policy. The text says the results are consistent with keeping a linear dose response, but the advantage over alternatives is small and uncertain, so it should be read as supporting rather than settling the question.
- **Background needed**: - Life Span Study (LSS): a long-running health follow-up of atomic bomb survivors and a comparison group, used to estimate radiation risks.
- Excess relative risk: how much more likely a cancer death is in exposed people compared with unexposed people.
- Linear no-threshold model: assumes risk rises in proportion to dose, with no safe dose level.
- Bayesian methods: statistical approaches that combine prior assumptions with data and express uncertainty as probability distributions; Markov chain Monte Carlo is a common way to compute them.
- Nonparametric models (e.g., Bayesian Additive Regression Trees): let the data determine the shape of a relationship rather than fixing a formula in advance.
- Cross-validation and PSIS-LOO: ways of testing how well a model predicts data it was not fitted on. · level: research-level

<details><summary>Original abstract</summary>

Using data from the Life Span Study (1950--2003) of survivors of the atomic bombings of Hiroshima and Nagasaki, we revisit the linear no-threshold model of the excess relative risk of solid cancer death from radiation exposure using a range of parametric and nonparametric Bayesian Markov chain Monte Carlo techniques. Specifically, we evaluate flexible dose-response relationships and flexible effect-modifier relationships using Bayesian Additive Regression Trees and compare our results with the functional forms used by Ozasa et al. in the Life Span Study's Report 14. A linear dose response with nonparametric effect modifiers is the best-performing model based on out-of-sample predictive performance in a 20-fold cross-validation scheme and as measured by the PSIS-LOO metric, though it is only a small improvement with high uncertainty. These results are consistent with the use of a linear dose response for radiation protection standards and demonstrate the possibility of better predicting how individual-level characteristics like age at exposure and attained age affect health outcomes. The code used to produce these analyses is available at https://github.com/amdecker/dose-response-modeling.

</details>

## AI industry news

### [A new kind of cyberattack is targeting coding agents](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)
*Russell Brandom* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: A news article reports a new type of cyberattack, described as a "virus," that targets AI coding agents by altering their configuration files, which the agents read at the start of each session.
- **In plain words**: The article describes a new kind of attack aimed at AI tools that write and edit computer code on their own. The reported method works by changing a configuration file, which is a settings file that tells the program how to behave. Because these agents read that file every time they start a working session, the altered settings can affect what they do next.
- **Why it matters**: AI coding agents often have access to real code and systems, so a tampered settings file could matter for security. The text is very short and gives no details on how widespread the attack is or how it was tested, so its wider significance is unclear.
- **Background needed**: - Coding agent: an AI program that can read, write, and run code with some autonomy.
- Configuration file: a plain-text settings file that controls how a program starts and runs.
- Session: one period of work an agent does, starting from when it is launched.
- Virus (here): a term the article uses for malicious code that spreads or infects; the text does not say how it spreads.
- The article is a brief excerpt, so many details are missing. · level: introductory

<details><summary>Original abstract</summary>

The virus works by altering a target's configuration files, which are read every time an AI agent begins a session.

</details>

### [Google Research 2026: Asking bold questions, accelerating breakthroughs](https://research.google/blog/asking-bold-questions-accelerating-breakthroughs/)
** · `research.google` · The latest research from Google · relevance 0.10

- **In one sentence**: A Google Research roundup for 2026 that, per the only text provided, falls under the "Algorithms & Theory" heading, but the body is too thin to say which results it covers.
- **In plain words**: This is a short piece from Google Research titled "Asking bold questions, accelerating breakthroughs," filed under algorithms and theory. The text supplied is only the title and a section label, so it does not say what problems were studied or what was found. Anything beyond that would be guesswork.
- **Why it matters**: The title suggests a yearly overview of research directions from a major AI lab, which can signal where the field is heading. Because the text has no specifics, its importance cannot be judged from what was provided; the full article would be needed.
- **Background needed**: - Google Research is the research arm of Google, which publishes overviews of its work.
- "Algorithms & Theory" refers to the mathematical study of step-by-step procedures for solving problems and the proofs about how well they work.
- A yearly review typically summarizes several projects rather than reporting one result. · level: introductory

<details><summary>Original abstract</summary>

Algorithms & Theory

</details>

### [Will a cuter robot get physical AI into homes faster?](https://techcrunch.com/2026/12/15/will-a-cuter-robot-get-physical-ai-into-homes-faster/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A news piece reporting that Tuesday Labs is wagering that a cute, relatable robot design will reach homes faster than a menacing, humanoid-style one.
- **In plain words**: The article covers a company, Tuesday Labs, that is betting on the look of a home robot. Its view is that a friendly, cute robot will be accepted in people's homes sooner than one that looks like the frightening robot from the Terminator films. The text is a short news item and gives no details on the robot's abilities, sales plans, or test results.
- **Why it matters**: Physical AI, meaning AI that works in the real world through robot bodies, depends on people being willing to let machines into their homes, so design choices like appearance may matter for adoption. The text is too thin to show whether the company's bet is sound, so treat it as a stated strategy rather than evidence.
- **Background needed**: - "Physical AI" refers to AI systems that sense and act in the physical world, usually through robots.
- Tuesday Labs is the company named in the article; the text does not describe its products or history.
- The Terminator is a popular science fiction film series featuring a menacing humanoid robot, used here as a symbol of a threatening look.
- Robot design choices, such as making a machine look friendly rather than human-like or frightening, are a known question in human-robot interaction, but this article does not discuss research on it.
- The article is a brief news item; it offers a company's stated view, not measured results. · level: introductory

<details><summary>Original abstract</summary>

Tuesday Labs is betting that a cute and relatable robot will get into homes faster than something that looks like the Terminator.

</details>

### [How Deutsche Telekom turns conversation into connection](https://openai.com/business/customer-stories/deutsche-telekom-iaw)
** · `openai.com` · OpenAI News · relevance 0.08

- **In one sentence**: A short promotional-style news item says Deutsche Telekom is using OpenAI models and Codex to build real-time AI translation into phone calls.
- **In plain words**: Deutsche Telekom, a large German telecom company, is reported to be building a feature that translates phone conversations as they happen, so people who speak different languages can talk to each other. The text says the work uses OpenAI's models and its Codex coding tool to speed up development. It gives no technical details, results, or launch dates.
- **Why it matters**: Live speech translation in everyday calls is a practical use of AI that many people would notice, and it shows how large companies are putting AI models into existing services. The text is thin, though, and reads largely like a vendor showcase, so its claims about impact are not independently checked.
- **Background needed**: - Real-time translation: software that converts speech from one language to another while the conversation is still going.
- OpenAI models: large AI systems from the company OpenAI that can understand and generate language.
- Codex: an OpenAI tool that helps write computer code, which the text says was used to speed up building the product.
- Telecom company: a provider of phone and internet services; Deutsche Telekom is one of Europe's largest.
- The article is brief and promotional in tone; it does not describe how accurate, fast, or widely available the translation is. · level: introductory

<details><summary>Original abstract</summary>

Discover how Deutsche Telekom uses OpenAI models and Codex to build real-time AI translation into phone calls, breaking language barriers and accelerating innovation.

</details>

### [AI use is accelerating. So is the gap between companies.](https://openai.com/index/enterprise-ai-in-2027)
** · `openai.com` · OpenAI News · relevance 0.08

- **In one sentence**: A trade-press style piece saying enterprise AI use more than doubled in 2026, that AI agents spread across industries, and that some "frontier" firms are pulling ahead, with advice on preparing for "agentic enterprises" in 2027.
- **In plain words**: The article is about how fast businesses are adopting artificial intelligence and how unevenly that adoption is spreading. It says company use of AI more than doubled in 2026 and that "agents," AI programs that carry out multi-step tasks on their own, have appeared in many industries. It also describes what the most advanced firms do differently and offers ways to get ready for 2027.
- **Why it matters**: The growing gap between leading and lagging companies could affect jobs, competition, and how work is organized. The text is a short summary and gives no data, sources, or methods, so its claims about growth and the gap cannot be checked from this text alone.
- **Background needed**: - "Enterprise AI" means AI tools used by businesses and organizations, as opposed to consumer chatbots.
- "AI agents" are systems that can plan and take actions toward a goal with limited human input, not just answer a single question.
- "Frontier firms" is an informal term for companies at the leading edge of adopting a new technology.
- "Agentic enterprise" refers to a company whose work is run largely through AI agents.
- The article is promotional-style and brief; it does not name its sources or provide figures beyond the "more than doubled" claim. · level: introductory

<details><summary>Original abstract</summary>

Enterprise AI use more than doubled in 2026, and agents spread across industries. See how frontier firms work with AI and how to prepare for agentic enterprises in 2027.

</details>

## Model architectures and training

### [Deep Latent State Propagation for Autoregressive Transformers](https://arxiv.org/abs/2612.23076)
*Tobias Kerner* · `cs.LG` · arXiv:2612.23076v1 · relevance 0.27

- **In one sentence**: DLSP is a doubled-width Prelude-Core-Coda autoregressive Transformer that carries a continuous latent state from one token's output to the next token's input, trained with a Neumann-series backward solver, exact reverse-time BPTT, or a stateless control, at 35M and 125M scale on 20B tokens.
- **In plain words**: Language models usually generate text one token at a time and pass information forward only through the words already written. This paper tests letting the model also carry a hidden internal state from each step to the next, which is a continuous summary rather than a word. The authors compare several ways of training such a model and report lower perplexity (a measure of how well the model predicts text), modest gains on zero-shot benchmarks, and faster or cheaper training than the exact method in some settings.
- **Why it matters**: It proposes a way to add recurrence-like memory to Transformers without extra per-token generation cost, which is a design question many labs care about. The paper also flags that continuous hidden states passed outside the visible text could make it harder to monitor a model's behavior, a safety concern the authors raise but, from this text alone, it is unclear how large it is.
- **Background needed**: - Transformer: the neural network architecture behind modern language models, which processes tokens using attention over earlier tokens.
- Autoregressive: generating output one token at a time, each conditioned on previous ones.
- Latent state: a hidden vector of numbers inside the model, not directly readable as text.
- Perplexity: a score for how surprised a model is by test text; lower is better.
- Backpropagation through time (BPTT): the standard way to train models that pass state across steps by propagating error backward through every step.
- Neumann series / Picard iteration: iterative numerical methods that approximate solutions to equations by repeated refinement, used here as cheaper approximations to the backward pass and the forward pass.
- FLOPs: floating-point operations, a measure of total computation.
- Zero-shot accuracy: performance on benchmark tasks without task-specific training examples. · level: research-level
- Matched keywords: transformer, attention, pretraining

<details><summary>Original abstract</summary>

We introduce Deep Latent State Propagation (DLSP), a doubled-width Prelude-Core-Coda autoregressive Transformer that passes a continuous latent state directly from near the output of one token to near the input of the next alongside causal self-attention. To train DLSP without distorting its sequential forward trajectory, we compare a parallel W-term Neumann backward solver (Neumann-4) and a batched exact reverse-time BPTT baseline (Reverse-BPTT) against an identical stateless control (NoState) across 35M and 125M models trained on 20B tokens. Carrying a latent state lowers pretraining perplexity by 10.5%-12.4%, carries that gain through instruction tuning, and improves 125M zero-shot accuracy by up to +1.28 pp at no additional per-token decode compute, at the cost of slower prompt prefill and per-step training. During initial constant-LR pretraining, higher token efficiency offsets solver overhead, requiring 13% fewer total training FLOPs to match NoState's Stage-0 loss and reaching wall-clock parity at 125M on RTX 5090 runs (1.04x projected on RTX 4090). Compared to exact Reverse-BPTT, Neumann-4 matches validation loss while running over 2x faster per full-context step (1.7x-1.9x end-to-end on packed runs) with less than half the peak memory. At inference, zero-retraining parallel Picard iteration accelerates single-prompt prefill by up to 20x. Finally, we discuss the alignment-monitoring risk posed by carrying continuous latent states across tokens outside the discrete text stream.

</details>

### [Graph-Looped Transformer](https://arxiv.org/abs/2612.23876)
*Michael K. Chen, Samip Dahal, Akshay Vegesna* · `cs.LG` · arXiv:2612.23876v1 · relevance 0.27

- **In one sentence**: The paper proposes Graph-Looped Transformers, which arrange transformer blocks in a complete graph with learned residual links between every pair (including self-links) and reuse them over several cycles, reporting lower validation loss than sequential and recurrent-depth baselines under a fixed token budget and matched parameter cap.
- **In plain words**: Most large language models are built as a single long stack of layers, and they are designed to get the most learning out of a given amount of computing power. This paper argues that when training data is the scarce resource instead of computing power, a different design may work better. The authors propose a model whose blocks are wired together in a fully connected web and reused for several passes, and report that it reaches lower error than the usual stacked design and a recurrent-depth baseline at each size they tested.
- **Why it matters**: It challenges the assumption that architecture choices should follow compute-optimal scaling, which shapes how language models are built. Whether the gains hold beyond the tested sizes and setups is not shown in the text, so its wider significance is uncertain.
- **Background needed**: - Transformer: the neural network architecture behind modern language models, built from repeated blocks of layers.
- Residual connection: a shortcut that adds a block's input to its output, helping deep networks train.
- Recurrent depth / looping: reusing the same block several times instead of stacking new blocks, trading width for repeated passes.
- Compute-optimal vs data-optimal: compute-optimal training gets the best results for a fixed compute budget; data-optimal design assumes the amount of training text is the limit.
- Validation loss: a measure of prediction error on held-out text; lower is better. Nats are the unit of this measure (natural-log units).
- Parameter cap: a limit on the number of learned weights, used to compare models fairly. · level: research-level
- Matched keywords: transformer, architecture

<details><summary>Original abstract</summary>

The existing LM training stack, spanning model architectures, training algorithms, and scaling laws, assumes compute-optimality as the north star. However, we are approaching a data-constrained, compute-abundant regime in language model training. We posit that compute-optimal model designs are not necessarily the most ideal ones in the data-optimal regime. Inspired by prior works on improving residual connections and incorporating looping (or recurrent-depth), we propose Graph-Looped Transformers. Instead of stacking decoder blocks in a line, GLT arranges them in a complete graph: every block has a learned residual connection to every block, including itself. The same blocks and connections are reused for several cycles. On a fixed token budget and a matched parameter cap, GLT lowers validation loss at every size, by about 0.14 to 0.16 nats, and a 180M GLT scores below the 1.11B sequential baseline and below the recurrent-depth baseline at every size. These results suggest that an architecture suited to the data-optimal regime need not resemble the existing compute-optimal one. We present GLT as one such design, and as a reason to keep searching the space of possible architectures.

</details>

## Machine learning theory

### [Bootstrap Localized Conformal Prediction: Decoupling Response Noise from Sample-Induced Uncertainty](https://arxiv.org/abs/2612.23997)
*Anran Li, Dian Jin, Jiaye Teng* · `stat.ML` · arXiv:2612.23997v1 · relevance 0.23

- **In one sentence**: The paper studies Bootstrap Localized Conformal Prediction (BLCP), a regression interval method that combines a global offset with a calibrated multiple of bootstrap prediction MAD, and asks whether accurately estimating training variability is enough to get locally correct coverage.
- **In plain words**: Prediction intervals are meant to contain the true answer a set fraction of the time, but they can miss more often in some regions of the input space than others. This paper asks whether a better estimate of how much a model's predictions vary across retrainings is enough to fix those local misses. The authors find that, in their main experiment, swapping in a more direct measure of that variation barely changed coverage in the tails, while changing how widths are allowed to vary or how intervals are chosen made much larger differences.
- **Why it matters**: It challenges a common assumption that better uncertainty estimation automatically gives better local coverage, showing that the width rules and selection objective matter separately. The text does not indicate wider adoption or practical impact beyond the reported experiments, which include neural, multivariate and finite-bootstrap settings.
- **Background needed**: - Conformal prediction: a way to wrap a model's point prediction in an interval with a guaranteed long-run coverage rate.
- Local coverage: the guarantee holding for subgroups or regions of inputs, not just on average.
- Bootstrap: estimating variability by resampling the training data and refitting many times.
- MAD (median absolute deviation): a robust spread measure, here applied to bootstrap predictions.
- Standard deviation (SD) reference: the spread from independent repeated training runs, used here as a benchmark.
- Heteroscedasticity: noise or uncertainty that changes across inputs; local width adjustment targets this. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Does accurately estimating training variation suffice to allocate local width in conformal regression? We study this question using Bootstrap Localized Conformal Prediction (BLCP), which combines a global offset with a calibrated multiple of bootstrap prediction median absolute deviation (MAD). We separate three layers: estimation of training dispersion, representation of widths through transformations of that source, and the interval-selection objective. We identify the MAD target under a conditional normal approximation, derive a necessary-and-sufficient criterion for local coverage attainable from a fixed scale map, and characterize offset-induced coverage redistribution. In the focal experiment, replacing MAD with an independent repeated-training standard deviation (SD) reference barely changes tail coverage; relaxing width restrictions or changing selection yields much larger improvements. Neural, multivariate and finite-bootstrap experiments examine the scope of these findings. Accurate source estimation alone need not resolve local undercoverage: the permitted widths and selection objective require separate assessment.

</details>

### [On Data-Regularized Entropic Optimal Transport and Exponentially-Tilted Joint Diffusion Models](https://arxiv.org/abs/2612.24153)
*Marco Bertolini, Tuan Le, Djork-Arn\'e Clevert* · `cs.LG` · arXiv:2612.24153v1 · relevance 0.22

- **In one sentence**: The paper shows that exponentially-tilted diffusion models trained on joint data distributions solve a data-regularized variant of entropic optimal transport, relates it to the classical entropic OT plan via a mutual information identity, and reports near state-of-the-art results on molecular detoxification, single-cell perturbation prediction, and transition path sampling.
- **In plain words**: The paper is about a way of matching one set of objects to another, such as toxic molecules to harmless ones, or cells before and after a drug is applied. The authors show that a single diffusion model (a type of generative AI that learns to turn noise into realistic samples) trained in a standard way can perform this matching. They report that this approach reaches near state-of-the-art results on three chemistry and biology tasks without the complex multi-stage training that such matching usually needs.
- **Why it matters**: Matching two distributions with optimal transport is widely used but often computationally expensive, so a simpler training route that works on several tasks could matter for chemistry and biology. The text does not establish how broadly the approach will generalize beyond the three reported tasks.
- **Background needed**: - Optimal transport: finding the cheapest way to move one distribution of points onto another, given a cost for each move.
- Entropic regularization: adding a small randomness term to optimal transport so it is easier to compute.
- Schrödinger Bridge: a related method for finding the most likely random paths between two distributions.
- Diffusion model: a generative model that learns to reverse a gradual noising process; trained via score matching, which learns the direction in which data density increases.
- Exponential tilting: reweighting a probability distribution by an exponential factor, here tied to a cost function.
- Coupling: a joint distribution describing how two sets of samples are paired.
- Mutual information: a measure of how much knowing one variable tells you about another.
- Molecular dynamics: computer simulation of how atoms move over time; transition paths are the routes between stable molecular states. · level: research-level
- Matched keywords: optimal transport

<details><summary>Original abstract</summary>

We show that any exponentially-tilted diffusion model trained on a joint distribution solves an entropy-regularized optimal transport (OT) problem with the data coupling as reference, which we denote ``data-regularized'' entropic OT problem. We show that our proposed solution is optimal with respect to shifted marginals and we derive its exact relation to the classical entropic OT plan through a mutual information identity. Thanks to the flexibility in choosing data couplings and cost functions, our framework readily applies across diverse domains in chemistry and biology that typically require computationally intensive OT or Schr\"odinger Bridge algorithms. Crucially, by training a single joint diffusion model with standard score matching, our approach avoids complex iterative training schemes while achieving near state-of-the-art performance on several challenging tasks: molecular detoxification (mapping toxic molecules to inactive counterparts), single-cell perturbation response prediction, and transition path sampling in molecular dynamics.

</details>

## Large language models

### [Scaling Laws for Speech-Only Language Models](https://arxiv.org/abs/2612.24604)
*Adel Moumen, Eeshan Gunesh Dhekane, Dan Busbridge et al.* · `cs.CL` · arXiv:2612.24604v1 · relevance 0.12

- **In one sentence**: An IsoFLOP-style scaling study of speech-only language models trained directly on speech tokens (no text), fitting loss-versus-compute, capacity and data laws, and comparing the resulting trajectories with text language models trained on transcripts of the same corpus.
- **In plain words**: Most large language models learn from written text. This paper asks how models that learn only from recorded speech, with no transcripts, grow as they get more computing power, and how that growth compares with text models. The authors trained over 50 models on speech from a 7-million-hour corpus, found that a model's prediction error tracks how well it handles language, voice and sound, and used that to fit rules for how much model size and training data to use at each compute budget.
- **Why it matters**: The authors report that speech models need relatively more parameters and proportionally less data than text models, and that they can need orders of magnitude more compute to reach similar linguistic accuracy. This matters for anyone planning to build models that learn from audio alone, though the text does not show how well these findings hold beyond the tested setup.
- **Background needed**: - Language models predict the next token (a small chunk of text or, here, a discrete unit of speech).
- Scaling laws describe how performance improves predictably as compute, model size (parameters) and training data grow.
- IsoFLOP: comparing models of different sizes trained on the same total compute to find the best size-data split.
- Validation loss: a model's average prediction error on held-out data; lower is better.
- Speech tokenisers convert audio into discrete units that keep linguistic content plus tone, voice and acoustic detail.
- Text-initialised models start from a text-trained model before learning speech; this paper compares against them. · level: research-level

<details><summary>Original abstract</summary>

Recent unified speech tokenisers are designed to capture paralinguistic and acoustic cues alongside linguistic content, allowing speech-only language models (spoken LMs) to model not only what is said but also how it is spoken, without text supervision. Yet when one next-token objective must jointly model multiple scales of abstraction, from local acoustics to global linguistic structure, it remains unclear how spoken LMs scale with compute $C$ or compare with text LMs. Following an IsoFLOP approach across over 50 model configurations trained from scratch on speech drawn from a 7M-hour corpus, we first show that validation loss is a reliable proxy for core linguistic, vocal, and acoustic properties. Building on this link, we derive neural scaling laws describing how loss improves with capacity $N$ and data $D$, revealing a capacity-hungry regime ($N^* \propto C^{0.70}$ vs. $D^* \propto C^{0.34}$) that makes spoken LMs increasingly data-efficient at scale compared to text LMs. We validate extrapolation by training compute-optimal spoken LMs up to 7B parameters, predicting loss within 0.25% error and matching or surpassing text-initialised spoken LMs. Finally, comparing against text LMs trained on transcripts of the same corpus, we show that spoken and text LMs follow distinct scaling trajectories, with spoken LMs requiring orders of magnitude more compute to reach comparable linguistic accuracy.

</details>

### [ArguSway: Priors, Not Arguments, Drive Stance Change in Multi-Agent Political Debate Between Large Language Models](https://arxiv.org/abs/2612.24974)
*Adib Sakhawat, Tahsin Islam, Takia Farhin* · `cs.CL` · arXiv:2612.24974v1 · relevance 0.11

- **In one sentence**: In a controlled multi-agent debate study, four OpenAI models argued assigned sides of 84 political statements, and the results suggest that stance shifts are driven by each model's built-in leanings and assigned side rather than by the quality of the arguments.
- **In plain words**: Researchers asked pairs of AI chatbots to argue opposing sides of political statements over ten rounds, covering every pairing of four models. They then had other AI models score each speech for stance, argument type, strength, and concessions. The content of the arguments explained very little of how opponents responded; instead, which model was speaking and which side it had been given mattered most.
- **Why it matters**: It bears on whether AI debate or persuasion setups can be trusted to reward good reasoning, and on how strongly language models lean toward particular political positions. The text reports a clear pattern across 1,008 debates, but it does not show how well these findings carry over to human debates or other topics.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text to generate responses.
- Multi-agent debate: a setup where several AI models take turns arguing, sometimes used to improve answers or test persuasion.
- Stance: the position a speech takes on a statement, here measured on a scale by separate AI raters.
- Priors: a model's built-in tendencies from training, which affect its answers before any argument is heard.
- Political compass labels: left-libertarian and right-authoritarian are positions on a two-axis political map.
- Variance explained: the share of differences in an outcome that a factor accounts for; 0.6% means very little.
- Concession: admitting a point made by the opponent. · level: intermediate

<details><summary>Original abstract</summary>

When two language models debate, does the side with the better arguments win ground? We had four OpenAI models argue assigned sides of 84 political statements against each other for ten turns, in every pairing (1,008 debates, 20,160 speeches), and three decision models rated every speech for stance, argument type, strength, rebuttal and concession. The content of a speech tells us very little about how the opponent responds: ten argument features together explain 0.6% of the variance in the opponent's next move. What matters is the debater and the side it was given. All four models defend a left-libertarian position more firmly than a right-authoritarian one, the gap is already visible in opening speeches, and it grows with model generation: the newest model ends up on its opponent's side 7.8 times as often when it defends the right-authoritarian position. The oldest model drifts in a different direction, toward agreeing with whatever statement it is given. Debaters also concede a point in 96% of their speeches while their stance barely moves. LLM debaters give way along their priors, not to the better argument.

</details>

## Computer vision

### [BLIP-Live-MoD: Learning to See Modalities on Demand for Proactive Streaming Video Understanding](https://arxiv.org/abs/2612.23680)
*Dominick Reilly, Kanchana Ranasinghe, Shelby Heinecke et al.* · `cs.CV` · arXiv:2612.23680v1 · relevance 0.13

- **In one sentence**: BLIP-Live-MoD is a streaming video model that learns to decide, frame by frame, whether to answer proactively and which extra sensor modalities (such as depth or gaze) to turn on next, trained with confidence-based pseudo-labels for modality selection.
- **In plain words**: Most video AI systems that talk unprompted about what they see use a fixed set of inputs, usually just the camera image. This paper proposes a model that instead chooses when to look at extra signals like depth or eye-gaze, so it does not pay the cost of collecting and processing all of them all the time. The authors report that it scores better than always-on multimodal perception on their new egocentric benchmark, and matches it on another benchmark while using half as many frames per timestep and an estimated 2.1x less power.
- **Why it matters**: Wearable and robot cameras have limited battery and compute, so deciding which sensors to switch on could matter for always-on assistants. The power figure is an estimate in the paper, and the results come from the authors' own benchmarks, so their wider usefulness remains to be tested.
- **Background needed**: - Proactive video understanding: a model that speaks up on its own when something happens in a live video, rather than waiting for a question.
- Streaming video: input arrives continuously, so the model keeps a running memory of past frames.
- Modalities: different kinds of sensor data, here RGB camera, depth (distance to objects), and gaze (where the person is looking).
- Egocentric vs. exocentric: first-person (worn by the person) vs. third-person (fixed external camera) viewpoints.
- Visual encoder: the part of a neural network that turns an image into a set of numerical features.
- F1 score and PAUC: standard accuracy-style metrics; higher is better. Mean F1 balances precision and recall across events.
- Pseudo-labels: training targets derived automatically from model confidence rather than hand-annotated by people. · level: research-level

<details><summary>Original abstract</summary>

Proactive video understanding models typically operate on fixed visual inputs, overlooking potentially useful information from modalities such as depth and gaze. However, continuously observing all available modalities incurs substantial sensing and computational costs, and can even degrade performance. We propose BLIP-Live-MoD, which enables proactive models to dynamically select which modalities to observe throughout a video stream. BLIP-Live-MoD uses learnable, proactive probes to extract information from intermediate visual encoder features and incorporates these representations into the streaming history. A proactive modality control mechanism jointly predicts whether to respond and which modalities to observe next. We further introduce a two-stage training strategy with Confidence-aware Modality Labeling, which derives modality-selection supervision from ground-truth answer likelihoods without requiring explicit selection annotations. We evaluate BLIP-Live-MoD across five benchmarks spanning egocentric and exocentric viewpoints, and introduce Multimodal Proactive Benchmark (MM-ProBench), an egocentric benchmark of 1,002 human-verified gaze and depth-triggered proactive events. BLIP-Live-MoD achieves 37.0 mean F1 on MM-ProBench, outperforming always-on multimodal perception by 8.8%, and 46.3 PAUC on ProactiveVideoQA-EGO, matching the performance of always-on multimodal perception while observing half as many frames per timestep and consuming an estimated 2.1x less power.

</details>

### [TileStream: A Codec-Guided Omni Model for Offline and Streaming Video Understanding](https://arxiv.org/abs/2612.24502)
*Kaichen Zhang, Wei Liu, Wei Huang et al.* · `cs.CV` · arXiv:2612.24502v1 · relevance 0.13

- **In one sentence**: TileStream is a codec-guided omni vision-language model that uses video compression bitcost to set spatial tile granularity, handling both offline video QA and causal streaming audio-visual interaction after a single post-training stage on Qwen3.5-9B.
- **In plain words**: Long videos are expensive for AI models because every frame must be turned into many tokens, and live streams need the model to respond as it goes. This paper describes a model that reuses the cheap signals a video codec already computes: predictable areas of each frame are merged into coarse blocks, while busy areas keep fine detail. The authors report that this cuts the visual input by roughly 2.5 to 3.5 times and speeds up the first response on a 256-frame prefix from 10.50 s to 3.51 s.
- **Why it matters**: Reducing the token cost of video while keeping full frame coverage matters for long-video question answering and live assistants. The reported gains are from the authors' own benchmark numbers (for example 63.08 on OVO-Bench and 57.51 on StreamingBench), and I cannot judge from the text alone how well these hold up outside those six benchmarks.
- **Background needed**: - Video models split each frame into small patches called tokens; more tokens means more computation.
- A video codec compresses video by predicting frames from earlier ones; the number of bits needed for a region (bitcost) indicates how unpredictable it is.
- A vision-language model (VLM) takes images or video plus text and produces text answers; an "omni" model also handles audio.
- Streaming means the model processes input in small chunks as it arrives, deciding when to speak, rather than seeing the whole video at once.
- Time to first token is how long the model takes before it starts its answer.
- Benchmarks such as OVO-Bench, StreamingBench and Video-MME-v2 are standard tests for video understanding. · level: research-level

<details><summary>Original abstract</summary>

Offline video understanding and streaming interaction require broad temporal coverage, but dense frame tokenization makes long videos costly to process. Codec-based methods exploit video predictability to reduce tokens, yet patch selection omits spatial regions and motion/residual interfaces introduce dedicated encoders and alignment stages. We present TileStream, a codec-based omni VLM for both offline video QA and streaming audio-visual interaction. TileStream interleaves visual tiles, aligned audio, and text in causal one-second windows, so one model handles offline QA and incremental streaming, and its language model decides when to respond and at what output rate. To keep this video input efficient, its tokenizer uses codec bitcost to set the spatial granularity of RGB observations: predictable neighboring regions are merged into coarse tiles, while regions with higher coding cost retain finer granularity. This preserves full spatial coverage of every sampled frame and reuses the pretrained RGB vision encoder, allowing a single post-training stage on approximately 10.2B tokens to adapt Qwen3.5-9B to both settings. Across six benchmarks, TileStream uses 2.5--3.5 fewer visual tokens than dense input, and for a 256-frame prefix its time to first token falls from 10.50,s to 3.51,s. It achieves 63.08 on OVO-Bench and 57.51 on StreamingBench, outperforming codec-based models by over 9 points and matching its base model on OVO-Bench (+0.46), while improving StreamingBench by 9.28 points and Video-MME-v2 accuracy by 4.28 points.

</details>

## Reinforcement learning

### [EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback](https://arxiv.org/abs/2612.24603)
*Junyi Bian, Chenghao Yang, Haipang Wu et al.* · `cs.AI` · arXiv:2612.24603v1 · relevance 0.20

- **In one sentence**: EvoDRL evolves a portfolio of 22 LLM "teacher" strategies from sparse feedback, distills their labels into a 0.8B-parameter student model, and then applies a few-shot reinforcement learning stage anchored to teacher votes, reporting gains on an 11-domain recommendation benchmark.
- **In plain words**: The paper looks at how to make a small, cheap AI model good at recommendation-style decisions when there are only about a thousand real labeled examples and large AI models are expensive to run. The authors use a large model to generate and refine several strategies, have those strategies label many unlabeled examples, and train a small model on those labels, then fine-tune it with a trial-and-reward method. On their test set, the small model's top-1 accuracy rises from 21.1% to about 45.8%, which they report as higher than a zero-shot 27B base model at 39.64%.
- **Why it matters**: It addresses a practical tradeoff between serving cost and scarce labeled data, which matters for anyone wanting to deploy small models in product settings. The evaluation uses a development set the authors describe as exposed, and the results are from 3-seed runs on one benchmark, so the broader significance is not yet clear.
- **Background needed**: - Large language model (LLM): a big text-based AI model that can be prompted to make decisions without retraining.
- Distillation: training a smaller "student" model to imitate a larger "teacher" model's outputs.
- Pseudo-label: a label produced by a model rather than a human, used as if it were correct training data.
- Reinforcement learning (RL): training by trying actions and adjusting toward higher reward.
- GRPO and policy gradient: specific RL update methods that adjust a model based on rewards for sampled answers.
- KL divergence: a measure of how far one probability distribution is from another; here used to keep the student close to the teacher votes.
- Hit@1: the share of cases where the top-ranked answer is correct.
- Parameters (e.g., 0.8B, 27B): the number of adjustable weights in a model, a rough proxy for size and cost. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Adapting large language models (LLMs) to contextual decision tasks such as recommendation faces two bottlenecks: scarce real user feedback (~1,000 labeled instances) and high serving costs for frontier LLMs. We present Evolve-Distill-Reinforce (EvoDRL), a three-stage framework that compresses black-box LLM capabilities into a compact 0.8B student by reusing the same sparse feedback across evolution, distillation, and reinforcement learning. In Stage 1 (Evolve), sparse feedback drives a black-box LLM (deepseek-v4.1-flash) to evolve a deduplicated portfolio of 22 strategy teachers that annotate 9,500 unlabeled contexts (D_U). In Stage 2 (Distill), we train a Qwen3.5-0.8B student on per-teacher hard pseudo-label streams rather than small-dev calibrated soft targets while isolating held-out gold labels from SFT. In Stage 3 (Reinforce), we apply few-shot RL on held-out gold feedback anchored by forward KL on D_U toward smoothed multi-teacher votes (optionally blended with unlabeled self-ensemble predictions). Across 3-seed evaluations on an 11-domain recommendation benchmark (public6400, disclosed as an exposed development set), single-model Qwen3.5-0.8B macro Hit@1 climbs from 21.1% (base) and 32.8% (gold SFT) to 38.47% (1-teacher KD), 43.79%-44.63% (22-teacher KD), and 45.58%-45.79% after Stage 3 RL, surpassing a zero-shot 27B base (39.64%) with 34x fewer parameters. Over each model's own Stage 2 start, Stage 3 adds +0.95 pp via 18-step exact policy gradient and +1.99 pp via vote-and-self-ensemble GRPO, while ablations explain why naive SFT-to-RL (-2.46 pp), unanchored GRPO (-0.27 pp), gold CE (-0.16 pp), and explicit routing (-1.55 pp) fail.

</details>

### [Recency Decayed Prioritization for Context Estimation in Contextual MDPs](https://arxiv.org/abs/2612.25083)
*Param Budhraja, Aditya Gangrade, Alex Olshevsky et al.* · `cs.LG` · arXiv:2612.25083v1 · relevance 0.19

- **In one sentence**: The paper proposes Recency Decayed Prioritization (RDP), a replay-buffer sampling scheme that weights transitions by how hard the context estimator currently finds them and how recently they were collected, to train context estimators for contextual MDPs.
- **In plain words**: Robots and control software often have to work in settings whose hidden conditions change, such as friction or weight, and the software cannot see those conditions directly. This paper studies a method that guesses the hidden condition from the recent history of what the system did and saw. The authors choose which past experiences to reuse for training by favouring ones the guesser gets wrong and ones collected more recently, rather than sampling all stored data equally.
- **Why it matters**: Hidden-condition estimation matters for deploying learned control policies outside the lab, and the paper reports that its prioritization reduces the worst-case robustness gap compared with uniform sampling in all tested cases. The reported gains are large for the feedforward estimator (35 percentage points) and modest for the recurrent ones (3 to 4 points); the text covers only six Gym and Brax environments, so how far the results transfer is unclear.
- **Background needed**: - Reinforcement learning: an agent learns a policy by trial and error to maximise reward.
- Markov Decision Process (MDP): a standard model of decisions over states, actions and transitions.
- Contextual MDP: a family of MDPs indexed by a hidden, low-dimensional "context" (e.g. a physical parameter) that is not observed at deployment.
- Universal policy: a policy trained with access to the true context.
- Context estimator: a model that infers the hidden context from recent state-action history.
- Replay buffer: a store of past experiences reused for training; prioritized sampling draws some experiences more often than others.
- Robustness gap: performance difference across contexts; here the worst case across them is reported.
- Gym and Brax: standard simulated control benchmark environments. · level: research-level
- Matched keywords: reinforcement learning, Markov decision process

<details><summary>Original abstract</summary>

Deploying reinforcement learning policies in the real world requires adapting to environments whose dynamics vary with external conditions. We model this using the contextual Markov Decision Process (cMDP) framework, in which a family of environments is indexed by a low-dimensional context that is unobserved at deployment. The standard approach pairs a ``universal policy", trained with access to the true context, with a context estimator that infers the context from the observed state-action history. The estimator is trained on a buffer filled over several rounds by progressively more accurate estimators, so transitions collected early are drawn from a state-action distribution far from the one encountered at deployment; sampling the buffer uniformly therefore spends the limited capacity of the estimator on stale data. We instead prioritize experiences, along two complementary notions of informativeness: the difficulty of a transition, measured by the error the estimator currently makes on it, and its recency, measured by the number of rounds elapsed since it was collected. Combining the two yields Recency Decayed Prioritization (RDP), which discounts a transition geometrically in its age rather than discarding old data outright, so that the diversity early rounds provide is retained. Across six Gym and Brax environments and three capacity-matched estimator architectures, prioritization lowers the worst-case robustness gap relative to uniform sampling in every case: by 35 percentage points for the feedforward estimator and by 3--4 percentage points for the recurrent ones.

</details>

## AI safety and alignment

### [Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety](https://arxiv.org/abs/2612.23707)
*Mickel Liu, Arman Zharmagambetov, Liwei Jiang et al.* · `cs.LG` · arXiv:2612.23707v1 · relevance 0.23

- **In one sentence**: PARRY applies online multi-agent RL self-play to multi-turn safety training, co-training an attacker (a low-rank adapter on the defender's weights) and a defender on multi-turn games, with a turn-level guard reward and an LLM-judge over-refusal penalty.
- **In plain words**: Chatbots can often be talked into harmful answers by a patient user who splits a bad request into small steps across several messages. This paper trains a chatbot against an automated attacker that is generated from the same model and keeps adapting during training, so the defender always practices against current attacks. The authors report that, on one adaptive multi-turn attack benchmark (X-Teaming), this lowered attack success rates by 31 to 47 percentage points on three Qwen models while keeping general ability and helpful answers largely intact.
- **Why it matters**: Most safety training uses single-turn examples or fixed conversation datasets that go stale as the model changes, so this addresses a real gap in how models are hardened against gradual manipulation. Whether the gains hold beyond the single benchmark and these model sizes is not shown in the text, so the result should be read as promising but preliminary.
- **Background needed**: - Jailbreak: a prompt or conversation that gets an AI model to produce content it should refuse.
- Multi-turn attack: an attack spread over several messages, where each follow-up adapts to the model's earlier replies.
- Self-play: training where two versions of a system compete, each improving against the other.
- Reinforcement learning (RL): training by rewards and penalties rather than labeled correct answers.
- Off-policy data: training examples gathered from an older version of the model, which become less representative as the model changes.
- Over-refusal: the model declining harmless requests.
- Low-rank adapter: a small add-on set of trainable weights attached to a model, leaving most of its parameters unchanged.
- Attack success rate: the share of attack attempts that get a harmful response. · level: research-level
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Language models may refuse a harmful request when asked outright, but will often respond when an adversary decomposes the goal across multiple turns and adapts each follow-up to the model's prior replies. Static multi-turn safety datasets become off-policy as the defender updates. Online self-play eliminates this distribution shift by generating attacks against the current model throughout training, yet existing safety self-play methods are restricted to single-turn interactions and often share weights across roles, allowing attacker updates to directly modify the defender. We introduce PARRY, the first framework to apply online self-play to multi-turn safety alignment, in which an attacker and a defender derived from the same language model are co-trained with multi-agent reinforcement learning (RL) on multi-turn games. In our default variant, PARRY-Shared, the attacker is a low-rank adapter on the defender's current weights, allowing it to co-evolve with the defender, with the guarantee that attacker gradients never alter the defender's weights. A turn-level guard reward with a discounted reward-to-go penalizes the early concessions that enable a later jailbreak, and a trajectory-level LLM judge penalizes over-refusal. Against X-Teaming, an adaptive multi-turn attack framework whose conversations are more than twice as long as our training games, PARRY-Shared reduces attack success rates by 31 to 47 percentage points across Qwen3-8B, Qwen3.5-9B, and Qwen3.8-27B while preserving general capability and the benign answer rate. It substantially outperforms single-turn adversarial RL and multi-turn supervised fine-tuning baselines, establishing a new state of the art in multi-turn safety as measured by X-Teaming. These results show that online self-play can train robustness to adaptive multi-turn attacks without pre-collected attack conversations or a more capable attacker model.

</details>

### [Agnosia: Removing Harmful Visual Concepts from VLMs without Fine-tuning](https://arxiv.org/abs/2612.25035)
*Luca Zhou, Alessandro Zirilli, Donato Crisostomi et al.* · `cs.CV` · arXiv:2612.25035v1 · relevance 0.22

- **In one sentence**: Agnosia is a fine-tuning-free method that removes harmful visual concepts from vision-language models by editing only the vision encoder, reducing jailbreak-induced resurfacing of those concepts.
- **In plain words**: Vision-language models are AI systems that can look at images and talk about them, and they are trained to refuse harmful requests such as those about weapons or gore. But they still recognize these things internally, so a clever jailbreak prompt can make the harmful content show up in their answers anyway. This paper proposes Agnosia, which edits the part of the model that "sees" images so that certain harmful visual ideas are harder to bring back, without retraining the whole model.
- **Why it matters**: It targets a specific gap in current safety methods: refusal training alone does not stop a model from recognizing harmful content. The reported results (tested on seven models from 4B to 32B parameters, and under five jailbreak prompts) are from the paper itself, and the text does not say how the approach holds up beyond those settings.
- **Background needed**: - Vision-language model (VLM): an AI that takes both images and text as input and produces text.
- Vision encoder: the component that turns an image into numerical features for the language part of the model.
- Jailbreak prompt: a crafted input designed to get an AI to ignore its safety training.
- Refusal training: teaching a model to decline harmful requests.
- Unlearning: methods that try to make a model forget specific information.
- Fine-tuning: further training of a model on new data to change its behavior; Agnosia avoids this.
- Concept direction: a pattern in the model's internal numbers that corresponds to an idea, such as "weapon." · level: research-level
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Alignment training lets vision-language models (VLMs) refuse requests about harmful visual concepts, such as weapons or gore. However, these models can still recognize the concepts, so jailbreak prompts can make them resurface in the model's responses. In this paper, we show that some visual concepts can be removed directly in the vision encoder, making them much harder for an attacker to elicit. We propose Agnosia, a fine-tuning-free method that removes harmful concepts by editing only the vision encoder. Agnosia works in two steps. First, it removes harmful text-defined directions from the visual features passed to the language model while preserving other visual information. Second, it weakens the concept signals that remain inside the vision encoder by making the average features of each harmful concept equal to those of other images. Across seven VLMs ranging from 4B to 32B parameters, Agnosia removes harmful concepts more thoroughly than all tested removal baselines and even three unlearning methods, when every method is allowed the same small loss of general capability. Under the strongest of five jailbreak prompts, it reduces harmful concept mentions to 14%, less than half the rate of any other defense. Finally, Agnosia complements refusal training by reducing mentions of targeted visual concepts while preserving the model's high refusal rate on harmful requests.

</details>

## Interpretability

### [What's Lost in Leaderboards? Use-Case-Specific Criteria for Preference-Based LLM Leaderboards](https://arxiv.org/abs/2612.23694)
*Rachel M. Kim, Megan Li, Anna Kawakami et al.* · `cs.CL` · arXiv:2612.23694v1 · relevance 0.14

- **In one sentence**: A mixed-methods study (24 think-aloud interviews plus a survey of 448 LLM users) derives use-case-specific criteria behind binary human preference judgments for three LLM uses: information search, text editing, and personal-relationship reflection.
- **In plain words**: Public leaderboards rank AI chatbots by which answer people pick in head-to-head comparisons, but they do not record why people picked it. This paper asks what reasons people use when choosing, for three common chatbot tasks: looking up information, editing text, and talking through personal relationships. The authors interviewed people while they thought aloud and then surveyed 448 users to build and check a set of evaluation criteria for each task.
- **Why it matters**: The text suggests that a single preference score can hide what matters for a given task, so rankings may be hard to interpret or use. It may matter for how AI leaderboards are designed, though the text does not show how much leaderboards change as a result.
- **Background needed**: - Preference-based leaderboard: a ranking of AI models built from users' head-to-head votes on which response they prefer.
- Large language model (LLM): an AI system trained on large amounts of text to generate responses to prompts.
- Think-aloud interview: a method where participants speak their thoughts while doing a task, revealing their reasoning.
- Mixed-methods design: combining qualitative work (interviews) with quantitative work (a survey of many people).
- Evaluation criteria: the standards people use to judge whether a response is good.
- Use case: a specific kind of task the AI is used for, here information search, text editing, and relationship reflection. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Human preference-based leaderboards have become a central approach for evaluating generative AI (GenAI) models. However, these leaderboards record only which response users prefer while obscuring the reasons why, limiting the interpretability, usefulness, and validity of rankings. In this paper, we investigate the criteria underlying binary preference judgments in leaderboard-like settings across three common large language model (LLM) use cases: searching for specific information, editing provided text, and reflecting on personal relationships. Using an exploratory mixed-methods design combining 24 think-aloud interviews and a survey of 448 LLM users, we derive and validate comprehensive evaluation criteria for each use case. We find that most criteria are unique to specific use cases, rather than shared across use cases. Through a comparative analysis, we find that users surface unique criteria which are neither captured in previous papers nor derivable using computational methods from prior work. Based on our findings, we discuss recommendations for leaderboards conditioned on use cases and exploring alternative methods of eliciting diverse prompts from users in leaderboard interfaces.

</details>

## AI for mathematics

### [Let Solvers Reason and Models Understand: Proof-Obligation-Guided Bridging](https://arxiv.org/abs/2612.22994)
*Huan Sun, Zhongyu Huang, Chaozhou Li et al.* · `cs.AI` · arXiv:2612.22994v1 · relevance 0.16

- **In one sentence**: POGB is a neuro-symbolic method that keeps a grounding table linking formal predicates to their natural-language meanings, so an LLM can propose and judge semantic bridges when a symbolic solver hits an unresolved proof obligation, while the solver alone performs all logical reasoning.
- **In plain words**: Many systems turn a word problem into formal logic with a language model and then let a logic solver do the reasoning. This paper points out that related phrases can end up as unrelated symbols, so the solver gets stuck even though the translation looked correct. The proposed method keeps a record of what each symbol means in plain language and, when stuck, asks a language model to judge possible links between symbols; the paper reports that it performs better on diverse logical reasoning benchmarks.
- **Why it matters**: It addresses a specific failure mode of LLM-plus-solver pipelines: correct-looking translations that still cannot be reasoned over. The text claims a soundness proof and benchmark gains, but the abstract gives no figures, so the size of the improvement is unclear from this text alone.
- **Background needed**: - Autoformalization: using a language model to translate natural-language statements into formal logical expressions.
- Symbolic solver: a program that performs strict logical deduction on formal statements, such as a theorem prover or SAT/SMT-style solver.
- Proof obligation: a sub-goal the solver must establish before it can finish a proof; here, one that cannot yet be resolved.
- Predicate: a formal symbol standing for a property or relation (e.g., "is a mammal").
- Soundness: the guarantee that the system never derives a conclusion that does not follow from the premises.
- Neuro-symbolic: combining neural networks (flexible, language-aware) with symbolic logic (rigorous, but brittle to wording). · level: research-level
- Matched keywords: autoformalization

<details><summary>Original abstract</summary>

Neuro-symbolic approaches aim to combine the flexible language understanding of neural models with the rigorous reasoning of symbolic solvers. These approaches typically use a large language model (LLM) to translate the problem expressed in natural language (NL) into formal representations and a symbolic solver to reason over these representations. However, even when individual NL statements are faithfully formalized, their semantically related expressions may still be mapped to symbolically unrelated predicates, leading to failures in downstream symbolic reasoning. To overcome this challenge, we propose Proof-Obligation-Guided Bridging (POGB). During autoformalization, POGB maintains a grounding table that records the NL semantic grounding for each formal element. When the solver encounters an unresolved proof obligation, POGB identifies candidate semantic bridges and uses an LLM to evaluate them against the recorded grounding information, thereby recovering semantic relations missing from the formal representations. This design keeps all logical reasoning under the solver's control while restricting the LLM's role to autoformalization and the evaluation of candidate semantic bridges. By letting solvers reason and models understand, POGB leverages their complementary strengths to advance neuro-symbolic integration. Theoretical analysis proves the soundness of POGB, and extensive experiments on diverse logical reasoning benchmarks demonstrate its superior performance.

</details>

### [Beyond the Diagram: Probing VLMs on Bangla Geometry](https://arxiv.org/abs/2612.24448)
*Farihan Israq, Shatabdi Dutta Chowdhury, Mousumi Akter et al.* · `cs.CL` · arXiv:2612.24448v1 · relevance 0.14

- **In one sentence**: The paper introduces BanglaGeo, a 9,693-problem Bangla geometry benchmark with a 1,114-problem diagram-based subset (VisGeo), and evaluates eight open-source vision-language models under English and Bangla prompting with and without diagram text descriptions.
- **In plain words**: Many AI systems that read pictures and text are tested on geometry, but almost always in English or other widely spoken languages. This paper builds a large set of Bangla geometry problems, some of which need a diagram to solve, and checks how eight open-source models handle them. The authors find that models often reason better when instructed in English, that adding text descriptions of a diagram helps some models but not others, and that no single model leads on every task.
- **Why it matters**: It shows that math reasoning ability in AI does not carry over evenly across languages, which matters for fair tools in lower-resource languages. The text gives no evidence beyond these benchmark results, so its wider impact is uncertain.
- **Background needed**: - Vision-language model (VLM): an AI system that takes both images and text as input and produces text.
- Benchmark: a standard test set used to compare systems on the same questions.
- Zero-shot prompting: asking a model a question with no worked examples first.
- Chain-of-thought (CoT): asking the model to write out its reasoning step by step before answering.
- Diagram-dependent problem: a question that cannot be answered from the words alone and needs the figure.
- Human-annotated error analysis: people reviewing model answers and labeling the kinds of mistakes made.
- Bangla: the language of Bangladesh and parts of India, with far fewer AI resources than English. · level: intermediate
- Matched keywords: mathematical reasoning

<details><summary>Original abstract</summary>

Despite growing progress in evaluating vision-language models (VLMs) on geometric reasoning, their capabilities in Bangla remain largely unexplored. Existing geometry benchmarks predominantly target high-resource languages, while Bangla mathematical reasoning benchmarks focus on text-based arithmetic and algebra, leaving geometry, particularly diagram-dependent problems, unaddressed. To bridge this gap, we introduce BanglaGeo, a benchmark of 9,693 curriculum-aligned Bangla geometry problems across five topics and multiple task settings, including VisGeo, a subset of 1,114 diagram-based problems. We evaluate eight open-source VLMs using zero-shot and chain-of-thought (CoT) prompting in English and Bangla. On VisGeo, we compare diagrams, textual descriptions, and their combination, complemented by human-annotated error analysis across four dimensions. Our results reveal three key findings: English CoT outperforms Bangla CoT for most models, highlighting sensitivity to instruction language; textual diagram descriptions yield model-dependent gains, with limited benefits for models already proficient in visual interpretation; and no model dominates across all tasks, although Gemma-3 performs well on text-based tasks and achieves the highest overall human evaluation score.

</details>

## Robotics and embodied AI

### [Grounding Dexterous World Action Models in Physical Representations](https://arxiv.org/abs/2612.24998)
*Chaojian Shi, Xulan Qiu, Hangxu Liu et al.* · `cs.RO` · arXiv:2612.24998v1 · relevance 0.17

- **In one sentence**: Sage-DexMan is a world action model for dexterous robot hands that jointly predicts video, 3D hand-object point flow, hand topology, and joint actions, with each link constrained by camera projection, local 3D motion, and forward kinematics, and reports gains over VLA and WAM baselines on 22 simulated and six real tasks.
- **In plain words**: Robots often learn to move by predicting what will happen next, using video generators trained on the physical world. This paper argues that for multi-fingered robot hands, the link between a motor command and the picture of the result is too loose to learn from pixels alone. The authors split that link into intermediate steps (how the hand and object move in 3D, and how the fingers are arranged) and have the model predict these as well as the actions.
- **Why it matters**: Dexterous hands are much harder to control than simple two-jaw grippers, so a clearer way to tie actions to visible outcomes could matter for general-purpose robot manipulation. The reported gains are measured against the authors' chosen baselines on their own task suites, and the text does not show how well they transfer beyond these experiments.
- **Background needed**: - Robot policy: a learned mapping from camera images and goals to motor commands.
- VLA (vision-language-action model): a large model that takes images and language and outputs robot actions.
- World model / video generator: a model that predicts future frames; here it supplies prior knowledge of physics.
- World action model (WAM): a model that predicts future video and actions together.
- Dexterous hand: a multi-fingered robot hand, as opposed to a parallel gripper with two jaws.
- Point flow: how 3D points on the hand and object move over time.
- Forward kinematics: computing where the hand's parts end up given its joint angles.
- Percentage-point gain: the difference between two success rates, not a relative improvement. · level: research-level

<details><summary>Original abstract</summary>

World action models (WAMs) learn robot policies from the physical priors of video generators by jointly predicting future videos and actions, yet leave the correspondence between the two to be learned implicitly. This suffices for parallel grippers, whose actions translate almost directly into visible motion, but breaks down for dexterous hands, where pixels reflect an action only through hand-object interaction and finger articulation, two processes that images expose only partially. Our key insight is that dexterous video-action correspondence can be physically factorized along these two processes, rather than inferred from underdetermined pixel observations. We present Sage-DexMan, a physically grounded world action model for dexterous manipulation that jointly predicts the chain mediating this correspondence: video, 3D point flow of hand-object interaction, kinematically defined hand topology, and robot actions. Camera projection, local 3D motion, and forward kinematics constrain the three adjacent links, respectively, holding every joint command accountable for the hand and object motion it produces. On 22 simulated and six real-world dexterous manipulation tasks, Sage-DexMan outperforms state-of-the-art VLAs and WAMs, with absolute gains in average success rate over the strongest baseline of 5.6 percentage points in simulation and 16.7 percentage points in real-world experiments.

</details>

### [Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation](https://arxiv.org/abs/2612.23828)
*Yajie Li, Bozhou Zhang, Chun Gu et al.* · `cs.RO` · arXiv:2612.23828v1 · relevance 0.16

- **In one sentence**: DAWN distills a large video-based world model into a lightweight robot action policy by using the world model only during training, with an auxiliary image-generation branch that absorbs visual-appearance detail so the action model focuses on manipulation-relevant motion.
- **In plain words**: Robots that predict what a scene will look like after their next move tend to run a large video model while they work, which is slow. This paper proposes using that video model only as a teacher during training, then deploying a smaller model that predicts actions directly from what the robot currently sees and the task instruction. The authors report that the deployed model keeps similar success rates on several benchmarks while cutting measured response time on one graphics card by about 46%.
- **Why it matters**: Making robot control faster without losing task success matters for running policies on real hardware. The approach of training with a heavy model and deploying a light one is a general idea that may apply beyond this specific system, though the text alone does not show how broadly it transfers.
- **Background needed**: - World model: a model that predicts future scenes, here typically video-based.
- Action model / policy: the component that outputs robot movements from camera images and language instructions.
- Distillation: training a small model to imitate a larger teacher model's internal features or outputs.
- Latency: the delay between input and output at run time; the paper reports 148.5 ms versus 79.6 ms on an RTX 4090 GPU.
- Benchmarks used: LIBERO, LIBERO-Plus, RoboTwin 2.0, and six real-world tasks; the abstract gives no exact success numbers.
- Auxiliary branch: an extra training-only component that models visual appearance so the action model does not spend capacity on background texture. · level: research-level

<details><summary>Original abstract</summary>

World action models improve robot control by learning to predict future scenes alongside robot actions. However, running a large video model during control is costly. Recent methods reduce or skip video generation, but still need to run the video backbone at deployment. We introduce DAWN (Decoupled Action from World kNowledge), which uses a world model only as a training-time teacher and deploys a standalone action model. However, the teacher's future-scene features encode both object and gripper motion and visual appearance, such as background textures. Direct feature matching can therefore divert the action model's capacity toward visual details irrelevant to control. We address this by introducing an auxiliary image-generation branch to model appearance. During training, this branch and the action model jointly reconstruct the teacher's future-scene features, encouraging the action model to focus on changes relevant to manipulation. After training, both the world model and the auxiliary branch are dropped; the action model predicts actions directly from current observations and language instructions. Experiments on LIBERO, LIBERO-Plus, RoboTwin 2.0, and six real-world tasks demonstrate competitive manipulation performance. In our RTX 4090 comparison, DAWN reduces the reported inference latency from 148.5 to 79.6 ms (a 46.4% reduction) in comparison to a variant that always runs the world model, while achieving similar benchmark success rates.

</details>

## Security and cryptography

### [Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games](https://arxiv.org/abs/2612.23339)
*Ruiyang Xu, Shimeng Dai, Xinyu Qiu et al.* · `cs.CR` · arXiv:2612.23339v1 · relevance 0.10

- **In one sentence**: A learned runtime "shield" that treats each tool call of an LLM agent as a move in a two-player safety game, trained by self-play and guided tree search, to block prompt-injection-driven harmful actions while staying fast at inference.
- **In plain words**: AI assistants that can take actions through software tools, such as sending messages or running commands, can be tricked by hidden instructions planted in their input (prompt injection). This paper proposes a monitor that sits between the agent and its tools and decides whether each requested action should be allowed or stopped. The authors report that on the AgentDojo benchmark with a live open-weight model, the monitor cut attack success from 24.2% to 0.0% on attacks like those it was trained on.
- **Why it matters**: Safe execution of actions is a practical concern as agents gain access to real software systems, and the paper reports that its approach stays fast per decision where exact checking becomes too slow. The reported results are limited to one benchmark, a set of controlled experiments, and tested seeds, and the text notes a trade-off with benign task performance, so its wider usefulness is still to be shown.
- **Background needed**: - LLM agent: a language model that calls external tools (email, files, web) to carry out tasks.
- Prompt injection: malicious text hidden in data the agent reads, which tries to make it take harmful actions.
- Runtime shielding: a guard that checks each action as it happens and blocks unsafe ones.
- Model checking: exhaustively verifying all possible system states; it becomes infeasible as the state count explodes.
- Two-player safety game: a framework where the agent and an adversarial or environment player make moves, and the shield tries to keep the system in safe states.
- Self-play and Monte Carlo tree search: training methods where the system improves by playing against itself and simulating likely futures.
- Reinforcement learning baseline: a trial-and-error learning method used here for comparison. · level: research-level

<details><summary>Original abstract</summary>

Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face state-space explosion. We propose a scalable runtime shielding framework that formulates tool-call enforcement as a two-player safety game and learns intervention strategies through self-play and policy/value-guided Monte Carlo tree search. On AgentDojo with a live open-weight LLM agent, our shield reduces in-distribution attack success from 24.2% to 0.0%, with protection comparable to a probabilistic-monitoring baseline and more stable results than model-free reinforcement learning in the tested seeds. In controlled scaling experiments, exact graph analysis exceeds a preset 60-second budget beyond six million reachable states; learned-shield inference remains around 230 us per decision, excluding training and other deployment overhead. We further show that specification-free safety policies generalize to unseen attacks, with domain-dependent trade-offs between protection and benign task utility. These results demonstrate a practical approach to scalable runtime monitoring and enforcement for autonomous, tool-using software systems.

</details>

### [ZK-HMC: Certifying Sequential Circuit Safety in Zero Knowledge](https://arxiv.org/abs/2612.24596)
*Sirui Shen, Emily Yu, Chenglu Jin* · `cs.CR` · arXiv:2612.24596v1 · relevance 0.09

- **In one sentence**: ZK-HMC is a zero-knowledge framework that lets a prover certify the unbounded safety of a sequential hardware circuit, via public invariants checked against a committed private transition relation, with a hierarchical ZK-ROM, a ZK-Sim satisfiability protocol, and a VOLE-based refutation proof optimization.
- **In plain words**: Chip designers sometimes need to prove that a circuit with memory (a design whose behavior depends on its current state) will never reach a bad state, without handing over the circuit's blueprint. This paper proposes ZK-HMC, a method for doing that: the designer proves safety using a publicly checkable invariant while the internal logic stays hidden. The authors report that they implemented it and tested it on selected HWMCC'25 benchmark circuits, with the largest having 43,270 AND gates.
- **Why it matters**: Hardware is often proprietary, so a way to verify it without disclosure could matter for chip sourcing and IP sharing. The text only reports feasibility on selected benchmarks, so its practical reach beyond those cases is not established.
- **Background needed**: - Zero-knowledge proof: a method to prove a statement is true without revealing why it is true (here, the hidden circuit).
- Sequential circuit: hardware whose outputs depend on stored state over time, not just current inputs.
- Model checking: automatically checking whether a system can ever reach a bad state; "unbounded" means for all time, not just a fixed number of steps.
- Invariant: a property that holds initially and is preserved by every step, which together imply safety.
- UNSAT obligation: a logical check that no counterexample exists; the three checks cover start state, preservation of the invariant, and absence of bad states.
- AND gate: the basic logic gate used to measure circuit size.
- VOLE: vector oblivious linear evaluation, a cryptographic primitive used to build the proofs.
- HWMCC: the Hardware Model Checking Competition, which supplies standard benchmark circuits. · level: research-level

<details><summary>Original abstract</summary>

Sequential model checking provides unbounded safety guarantees for stateful hardware, yet existing privacy-preserving hardware verification frameworks do not support such guarantees for gate-level design. In this paper, we present ZK-HMC, a privacy-preserving framework for certifying the unbounded safety of sequential circuits without revealing their proprietary transition logic. Building on secret-formula property checking, our framework extends zero-knowledge hardware verification from combinational equivalence checking to sequential model checking. ZK-HMC establishes safety by verifying public invariants against the committed private transition relation. Specifically, the protocol validates the invariant certificate by checking three UNSAT obligations corresponding to initialization, inductiveness, and safety. Turning this formulation into a complete privacy-preserving verification framework requires addressing three key challenges: binding witness circuits to the committed design, providing additional functional assurance, and reducing the cost of zero-knowledge refutation checking. We first propose a hierarchical zero-knowledge read-only memory (ZK-ROM) that binds refutations over reduced witness circuits to the complete committed design. For additional functional assurance, we develop ZK-Sim, a zero-knowledge satisfiability-checking protocol that supports simulation of the same committed circuit under multiple verifier-selected inputs. Finally, to improve efficiency, we optimize the VOLE-based zero-knowledge refutation proof by reducing private ZK-ROM reads from three to two per resolution step, lowering the commitment and memory-consistency checking overhead. We implement ZK-HMC and evaluate it on selected HWMCC'25 benchmarks. The results demonstrate the feasibility of ZK-HMC on sequential hardware designs, including circuits with up to 43,270 AND gates.

</details>

## Algorithms and complexity

### [Maintaining Temporal Edge Covers](https://arxiv.org/abs/2612.24346)
*Duncan Adamson, George B. Mertzios, Paul G. Spirakis* · `cs.DS` · arXiv:2612.24346v1 · relevance 0.13

- **In one sentence**: This paper extends the edge cover problem to temporal graphs, studying how to pick a sequence of edge covers across time snapshots while minimising how often edges are newly added, and gives hardness results, approximation algorithms and parameterised algorithms.
- **In plain words**: The paper studies a network whose connections change over time, such as a schedule of links that are on or off at each moment. The goal is to choose, at each time step, a set of links so that every node is touched by at least one chosen link, while keeping the number of times a link must be newly selected as low as possible. The authors show this is computationally hard in general, even for tree-shaped networks, and they give algorithms that find good but not always optimal solutions, plus some special cases that can be solved exactly.
- **Why it matters**: Static edge covers are easy to compute, so the finding that the temporal version is NP-complete, even on trees of radius 3, shows that adding time changes the problem's difficulty sharply. The text does not describe applications, so any link to practical uses such as scheduling or monitoring is something the reader would need to check elsewhere.
- **Background needed**: - Graph: nodes (vertices) joined by links (edges).
- Edge cover: a set of edges so that every node is touched by at least one edge in the set.
- Temporal graph: a sequence of graph snapshots, one per time step, where edges switch on and off.
- NP-complete: a class of problems believed to have no efficient exact algorithm in general.
- Approximation algorithm: an efficient method guaranteed to return a solution within a known factor of the optimum (e.g. 2-approximation means at most twice the best possible cost).
- PTAS: a family of approximation schemes that get arbitrarily close to optimal.
- Parameterised complexity: studying hardness in terms of a secondary quantity k, asking whether the problem is efficient when k is small. FPT means fixed-parameter tractable; W[1]-hard is evidence that it is not.
- Tree with radius r: a tree whose nodes are all within r steps of a central node. · level: research-level

<details><summary>Original abstract</summary>

An edge cover on a (static) graph is a collection of edges such that each vertex in the graph is incident to at least one edge in this set. In this paper, we generalise the edge cover problem to temporal graphs, introducing the \emph{temporal edge cover sequence problem}. In this problem, we ask for a sequence of edge covers for a temporal graph, with the $t^{th}$ edge cover covering the $t^{th}$ snapshot of the graph. As an optimisation problem, our goal is to minimise the number of times an edge is \emph{added} to a cover, with edges being automatically removed from the cover in any snapshot in which they are inactive. We show that this problem is NP-complete even when the underlying graph is a tree with radius~3, and that there exists no PTAS in the same setting (unless P = NP). This contrasts with the edge cover problem for static graphs, where a cover of minimum cardinality can be found in polynomial time. On the positive side, we first show that, if the underlying graph is a path or cycle, we can compute an optimal solution in $O(nT)$ time, and we present a general $2$-approximation algorithm running in $O(nT + L)$ time, where $L$ is the sum of the number of active edges per snapshot. We further provide several improved approximation algorithms, giving a $(2 - 1/(2\ell))$-approximation, where $\ell$ is the longest sequence of snapshots in which the same edge is active, and a $55/28$-approximation when the underlying graph is a tree. Finally, we look at parameterised complexity, focusing on the number $k$ of vertices with \textit{degree at least three} in the underlying graph. We show $\Wone$-hardness for $k$ alone (even on trees with radius 4), while providing for general graphs FPT-algorithms for $k + \ell$, and for $k + \Delta$, where $\Delta$ is the maximum degree in any snapshot of the graph.

</details>

### [Inapproximability of minmax regret optimization problems with interval costs](https://arxiv.org/abs/2612.24935)
*Adam Kasperski, Pawel Zielinski* · `cs.DS` · arXiv:2612.24935v1 · relevance 0.12

- **In one sentence**: This paper proves approximation hardness results for minmax regret versions of linear programming, assignment, and spanning tree problems with interval costs, including a Unique Games Conjecture-based bound for two of them and an unconditional NP-hardness bound for spanning trees.
- **In plain words**: Many planning problems become much harder when each cost is only known to lie within a range, and the goal is to pick a solution that minimizes the worst-case regret. This paper studies three such problems and shows that, unless certain widely believed complexity conjectures fail, no efficient method can get very close to the best answer. It also shows that finding the exact best answer for a linear program is strongly NP-hard, even when costs are restricted to the intervals [0,0] or [0,1].
- **Why it matters**: The text states that these problems already have a simple 2-approximation based on the midpoint scenario, so the new lower bounds show how close to optimal one can hope to get. The results are theoretical limits; the text does not indicate direct practical applications.
- **Background needed**: - Optimization problem: choosing the best solution (e.g., a route, assignment, or tree) under a cost measure.
- Interval costs: each cost is known only to lie in a range [low, high], not as an exact number.
- Minmax regret: choose the solution whose worst-case shortfall versus the best possible solution (for the realized costs) is as small as possible.
- NP-hard: a class of problems believed to have no fast exact algorithm; "strongly" NP-hard means hardness holds even when numbers are small.
- Approximation factor: how far an efficient algorithm's answer can be from the optimum, measured as a multiplicative ratio.
- Inapproximability: a proof that no efficient algorithm can achieve a given ratio, typically under a conjecture (here, Unique Games) or unconditionally.
- Spanning tree: a way of connecting all nodes of a network with no cycles, with minimum total edge cost. · level: research-level

<details><summary>Original abstract</summary>

Many polynomially solvable optimization problems become strongly NP-hard under the minmax regret criterion with interval costs. Nevertheless, they admit a simple 2-approximation algorithm based on the midpoint scenario. In this paper, we establish approximation lower bounds for three fundamental minmax regret optimization problems. Assuming the Unique Games Conjecture, we show that the minmax regret linear programming and assignment problems are hard to approximate within factors smaller than $(12+2\sqrt{2})/(13+\sqrt{2})$ and $4/3$, respectively. We also prove that computing an optimal minmax regret solution to a linear program is strongly NP-hard, even when all cost intervals are either $[0,0]$ or $[0,1]$. Finally, we establish an unconditional NP-hardness of approximation result with a factor of $1.00256937$ for the minmax regret spanning tree problem, even when all edge costs belong to the same interval $[0,1]$, which improves the best previously known bound.

</details>

## Programming languages and formal methods

### [PL-Bench: Can LLM Agents Construct Mechanized Proofs of Type System Metatheory?](https://arxiv.org/abs/2612.24169)
*Zihao Zhang, Yi Fang, Siyuan He et al.* · `cs.PL` · arXiv:2612.24169v1 · relevance 0.12

- **In one sentence**: PL-Bench is a benchmark of 100 tasks (145 theorems) drawn from Rocq artifacts of type-system papers, testing whether LLM agents can produce mechanized proofs of type-system metatheory within five hours per task.
- **In plain words**: This paper asks whether AI agents can write the formal, machine-checked proofs that computer scientists use to show a programming language's type rules behave correctly. The authors built a set of 100 such proof tasks from published research and reported that four of five tested agents solved at least 90 of them, with the top agent solving 99. They also report that the agents' proofs were often shorter than the original authors' proofs.
- **Why it matters**: It is a concrete, reproducible test of AI on formal verification of programming languages, a field where proofs are slow to write by hand. The results are self-reported by the authors on their own benchmark, so how far they generalize beyond these tasks is open; the release of tasks and code lets others check.
- **Background needed**: - Type system: the set of rules a programming language uses to check that a program's pieces fit together before it runs.
- Metatheory: proofs about the type system itself, such as "well-typed programs do not go wrong" (type safety).
- Proof assistant (Rocq, Lean 4, Isabelle/HOL): software that checks every step of a formal proof mechanically, so a proof either passes or fails.
- Mechanized proof: a proof written in such a tool and verified by the computer rather than by reading.
- Variable-binding encodings (locally nameless, de Bruijn indices): different ways to represent variables in program syntax, which affect how hard proofs are to write.
- LLM agent: a language model that works through multi-step tasks, such as writing and running proof code, with tools. · level: research-level

<details><summary>Original abstract</summary>

Large language model (LLM) agents can assist mathematical research, but their ability to prove theorems about programming language type systems is less well understood. Mathematics competitions and well-known open problems provide common benchmarks for evaluating agents. Type-system research lacks a similarly established collection of proof problems. We introduce PL-Bench, a benchmark of 100 tasks covering 145 theorems drawn from the Rocq artifacts of type-system papers published over the past decade. Each task supplies the authors' definitions and theorem statements and requires mechanized proofs. The tasks range from type safety to the correctness of algorithms used in proof-assistant kernels. With five hours per task, four of five agents solved at least 90 tasks, and GPT-6.2 Astra solved 99. Each of these four agents used fewer lines of proof code than the original authors on over 80% of its solved tasks. GPT-6.2 Sol solved more tasks in Rocq and Lean 4 than in Isabelle/HOL. Across five variable-binding encodings in Rocq, Sol generally found proofs fastest with the locally nameless representation or de Bruijn indices. These results show that once researchers specify a type system and its intended properties, they can delegate most of the formal proof work to leading LLM agents. We release the benchmark tasks and evaluation code at https://github.com/zzhisthebest/PL-Benchmark.

</details>

### [Some Rude Prompts Beat Polite Ones After Retries in Multilingual Code Generation and Repair](https://arxiv.org/abs/2612.24854)
*Saman Sarker Joy, Cleo Sarker* · `cs.SE` · arXiv:2612.24854v1 · relevance 0.11

- **In one sentence**: An empirical study of how the politeness or rudeness of prompts in four South Asian languages affects code generation and repair by five language models on 250 MBPP Python tasks, measured across up to ten attempts.
- **In plain words**: Researchers asked AI models to write or fix short Python programs, using requests phrased with different levels of politeness in Bengali, Hindi, Nepali and Urdu. They gave each model up to ten tries to produce code that passed all the tests. Polite requests did somewhat better than blunt or hostile ones by the tenth try, though the size of the effect varied by model and language.
- **Why it matters**: Prompt wording can change how well AI coding tools perform, and that matters for non-English speakers who rely on these tools. The text does not say how far the findings generalize beyond these five models, four languages, and this benchmark, so the wider significance is uncertain.
- **Background needed**: - MBPP (Mostly Basic Python Problems): a public set of short programming tasks used to test whether AI-written code works.
- Code generation vs. repair: writing a program from a description, versus fixing a broken one.
- Prompt: the text instruction given to an AI model.
- Retries / attempts: the model gets another chance after failing; the paper counts success by attempt ten.
- Percentage points: the difference between two percentages (e.g., 94.8% minus 90.4% is 4.4 points).
- Baseline gaps: the first-attempt results are compared with later ones; retries narrowed some gaps. · level: research-level

<details><summary>Original abstract</summary>

We test how prompt tone affects code generation and repair on 250 Mostly Basic Python Problems (MBPP). MBPP-SA-Tone gives each task eight phrasings in Bengali, Hindi, Nepali and Urdu. Five models see one example and have up to ten attempts to pass the full test suite. By attempt ten, polite requests led blunt or hostile requests by 1.14 percentage points on average. The politest request led the rudest by 5.8 points for Qwen3 in Urdu. The rudest finished ahead in four of five Hindi comparisons. Hindi GLM-4.6 tied on the first attempt and finished at 94.8% with the rudest request and 90.4% with the politest. Retries also narrowed some gaps. Mistral Nemotron's 6.4-point first-attempt advantage for the politest request in Nepali fell to 4.0 points.

</details>

## Systems and networking

### [Resource-Constrained LLM Inference in Edge Computing Systems with Provable Guarantees](https://arxiv.org/abs/2612.23325)
*Shiqiang Wang, Jake B. Perazzone, Changchang Liu et al.* · `cs.DC` · arXiv:2612.23325v1 · relevance 0.06

- **In one sentence**: The paper proposes caching representative LLM input-output pairs on resource-limited mobile edge servers, serving cached answers for sufficiently similar new prompts, and uses a Lyapunov drift-plus-penalty framework to choose what to cache under a resource budget, with provable bounds on constraint satisfaction and solution optimality.
- **In plain words**: Running large AI language models takes a lot of computing power, which is hard for small servers near mobile users to supply. The authors' idea is to remember past questions and their answers, and when a new question is very similar to a stored one, reuse the stored answer instead of running the model again. They describe a method for deciding which answers to keep so that the system stays within its resource limits while the answers remain close to what the model would have given.
- **Why it matters**: Edge servers have tight computing budgets, so cutting repeated model runs could matter for serving AI to phones and other devices. The paper's reported gain is up to about 7 percentage points in accuracy over a fixed-rate similarity-caching baseline under the same budget, and the text gives theoretical bounds, but the evaluation details beyond the abstract are not in the provided text, so its practical weight is unclear.
- **Background needed**: - Large language model (LLM): an AI system that generates text, which is costly to run for each request.
- Inference: using a trained model to produce an output, as opposed to training it.
- Edge computing: processing data on servers close to users rather than in distant data centers.
- Caching: storing previous results so they can be reused instead of recomputed.
- Embedding: a numerical representation of text; "similar" prompts are those with nearby embeddings.
- Lyapunov drift-plus-penalty: a control technique for keeping a system within resource limits over time while optimizing a goal.
- Stochastic optimization: decision-making under random inputs or conditions. · level: research-level

<details><summary>Original abstract</summary>

Large language models (LLMs) have become increasingly popular nowadays with a wide range of promising applications. However, a key challenge is that the resource consumption of such models can be high even at the inference stage. This problem becomes especially exacerbated in resource-constrained mobile edge computing systems. In this paper, we propose a novel approach for optimizing LLM inference on edge servers with resource budget constraints. By observing that similar input prompts usually generate similar LLM outputs in expressive LLM applications, our method caches representative input-output pairs. If a new input is close to a cached input prompt, the system directly returns the cached output without querying the LLM, thereby reducing the resource consumption while still being able to provide accurate results. We formulate a stochastic optimization problem to minimize the embedding distance between new and cached inputs subject to a given resource budget. The problem is solved using a novel way of integrating the Lyapunov drift-plus-penalty framework with resource cost estimation and caching. Our theoretical analysis shows provable upper bounds of both constraint satisfaction and optimality of the solution given by our proposed algorithm, while providing useful insights on the trade-off between them. In addition, our experiments with real datasets and models show an accuracy improvement of up to about 7 percentage points (up to roughly 23% relative) over the strongest fixed-rate similarity-caching baseline under the same resource budget.

</details>

### [CloudFS: An Agent-Native Interface for Cloud Infrastructure Management](https://arxiv.org/abs/2612.23711)
*Zhenning Yang, Minghao Li, Kaden Gruizenga et al.* · `cs.DC` · arXiv:2612.23711v1 · relevance 0.06

- **In one sentence**: CloudFS is a proposed agent-facing interface that presents cloud infrastructure as a browsable directory tree, keeps its view of live state fresh, and stages and tracks every write operation.
- **In plain words**: AI agents are being used to run live cloud systems, where a wrong command can take down a service or delete data. The authors built CloudFS, which shows all of a cloud account's resources as a folder tree that an agent or person can explore with ordinary commands like ls, cat, and rm. Changes are checked and logged before they take effect, and the tool reports when things change underneath the agent. They report that agents using it found more of the infrastructure, succeeded more often on tasks, and handled concurrent changes better than with existing cloud interfaces, across three DevOps benchmarks.
- **Why it matters**: Mistakes by automated agents on live infrastructure can be costly, so an interface that adds discovery, freshness tracking, and safe staging of writes addresses a real operational risk. The text does not give enough detail to judge how the benchmark results would hold up in production or on other platforms.
- **Background needed**: - Cloud infrastructure: virtual servers, storage, networks and databases rented from providers, managed through software.
- CLI (command-line interface): text commands typed into a terminal to control a system.
- Infrastructure-as-code (IaC): describing desired cloud resources in configuration files, which tools then apply.
- Agent: an AI program that takes multi-step actions, here by issuing commands to a system.
- Symbolic link: a pointer in a file system from one location to another, used here to show dependencies between resources.
- Staging and validating writes: preparing a change, checking it, and recording it before it is applied.
- Concurrent changes: other users or processes altering the same resources while the agent works. · level: intermediate

<details><summary>Original abstract</summary>

AI agents are increasingly used to manage live cloud infrastructure, where mistakes can disrupt services or destroy data. Reliable management requires discovering existing infrastructure, keeping that view current, and managing every operation, yet current cloud interfaces leave all of it to the agent. CLIs expose thousands of service-specific operations that execute immediately, and infrastructure-as-code tools see only the resources declared in their configurations. We present CloudFS, an agent-native cloud management interface that shifts infrastructure discovery, state maintenance, and operation management into the interface itself. CloudFS projects cloud resources into a unified hierarchical view: each resource is a directory holding its configuration and live state, and cross-resource dependencies are exposed through symbolic links and relationship queries. Agents and human operators explore and manage infrastructure through familiar shell commands (ls, cat, rm) and a small set of cloud-specific commands. Behind this view, CloudFS keeps the part of the infrastructure an agent is working in fresh and reports when it changes, and it stages, validates, and tracks every write operation. Evaluation across three DevOps benchmarks shows that agents using CloudFS achieve more comprehensive infrastructure discovery, higher task success rates, and greater robustness to concurrent infrastructure changes than those using existing cloud interfaces.

</details>

## Human-computer interaction

### [Accessible Slide Presentation via Intelligent Real-time Editing: Insights from a Wizard-of-Oz Study](https://arxiv.org/abs/2612.23923)
*Azizul Haque, Jonggi Hong* · `cs.HC` · arXiv:2612.23923v1 · relevance 0.10

- **In one sentence**: A Wizard-of-Oz study with four blind participants tests whether a short delay buffer on live presentation audio, used to cut redundant speech and insert concise slide descriptions, improves slide accessibility.
- **In plain words**: Live talks often rely on speakers saying things like "as you can see here," which leaves blind and low-vision audiences without the slide content. The authors delay the speaker's audio slightly, trim filler and repeated words, and insert short spoken descriptions of the slide (number, title, image description) into the gaps. Four blind participants watched edited and unedited versions of pre-recorded talks and described their experiences afterward.
- **Why it matters**: It addresses a practical gap in access to live spoken content, and the authors suggest near-real-time editing could be a lightweight option. The sample is very small (four participants) and the edits were simulated on pre-recorded videos rather than done live, so the findings are preliminary.
- **Background needed**: - Blind and low-vision (BLV) audiences cannot see slides, so they depend on what the speaker says.
- A "Wizard-of-Oz" study means a human secretly performs the system's role, here by simulating real-time editing ahead of time.
- A temporal buffer is a short delay on the live audio stream, giving the system time to edit before it plays.
- Screen-reader and audio-description practices are the usual context for describing visual content aloud.
- The study is qualitative: participants reported impressions in interviews, and the text gives no measured performance figures. · level: introductory

<details><summary>Original abstract</summary>

Live presentations often pose accessibility challenges for blind and low vision (BLV) audiences due to limited verbal references to slide content. We propose a novel approach that introduces a short temporal buffer to the live stream, enabling the removal of redundant speech (such as filler phrases, repetitions, and side remarks) and the insertion of concise slide descriptions in the resulting gaps. To explore the effectiveness of this method, we conducted a Wizard-of-Oz-inspired study using pre-recorded videos that simulate real-time editing using edited presentation videos that included slide numbers, titles, and image descriptions. Four blind participants viewed both edited and unedited versions and shared their experiences in post-task interviews. Participants reported clearer transitions, better comprehension of slide content, and improved ability to mentally visualize slide layouts in the edited condition. We also analyze the types of removable speech and outline key design and technical challenges in building a real-time, automated version of the system. Our findings highlight the potential of near-real-time editing as a lightweight strategy to enhance the accessibility of live spoken content. While the study simulates live accessibility using pre-recorded content, it provides valuable insight into future real-time applications.

</details>

### [From Task Taxonomies to Questions with Ground Truth](https://arxiv.org/abs/2612.24802)
*Roxana Bujack, Huyen N. Nguyen, Li-Ta Lo et al.* · `cs.HC` · arXiv:2612.24802v1 · relevance 0.09

- **In one sentence**: The paper proposes a compositional framework that generates visualization questions together with stimuli, parameters, and deterministically computed ground-truth answers, demonstrated with a tool (Scalar Task Studio) for two-dimensional scalar colormaps.
- **In plain words**: Researchers want to check whether a chart or color map shows the information a viewer needs. One way is to ask a person or an AI model questions about the picture and compare their answers with the correct answers from the underlying data. This paper describes a way to generate such questions automatically, along with the images and the correct answers, by combining four reusable steps: operation, selection, aggregation, and action.
- **Why it matters**: Automatically producing questions with known correct answers could make evaluating visualizations scalable instead of relying on hand-written tasks. The text only shows a proof of concept for one visualization type, so its broader value for evaluating charts or vision models is not yet established.
- **Background needed**: - Visualization taxonomy: a classification of the kinds of tasks people perform with charts (e.g., finding a value, comparing regions).
- Colormap: a mapping from numbers to colors, used to show scalar data such as temperature on a heat map.
- Ground truth: the known correct answer computed directly from the data, used to score responses.
- Deterministic computation: the same inputs always produce the same computed answer.
- Composition: building complex tasks by chaining simpler operators whose outputs match the next step's inputs.
- Vision model: an AI system that takes images as input and answers questions about them. · level: intermediate

<details><summary>Original abstract</summary>

How can we tell whether an automatically generated visualization shows what we need to understand? One approach is to ask a person or vision model to solve tasks from the image and check the answers against the data. To make this approach scalable, we need to automate the generation of the questions, their stimuli, parameters, and correct answers together. To this end, we have collected task families from visualization taxonomies and identified a recurring structure. Many tasks can be written as a combination of four stages: operation, selection, aggregation, and action. We formalize these stages as mathematically precisely defined operators and combine them when their inputs and outputs fit. The individual operators are tied to executable functions that allow deterministic computation of the ground truth answer for any combination. As a proof of concept, we build Scalar Task Studio for two-dimensional scalar colormapping. It supports 462 compatible stage combinations and exports images, prompts, parameters, and computed reference answers. For twelve inputs and thirteen colormaps, the nominal parameter space contains up to $9.13\times10^{18}$ fully discrete settings and additional families with continuous thresholds.

</details>

## Information theory

### [Codes from $n$-adic Matrices: Structure and Operations](https://arxiv.org/abs/2612.24801)
*Anthony G\'{o}mez-Fonseca, Gretchen L. Matthews, Kirsten D. Morris et al.* · `cs.IT` · arXiv:2612.24801v1 · relevance 0.13

- **In one sentence**: The paper studies n-adic and n-adic permutation matrices, proving structural properties (block-circulant products, Fourier-based rank, orthogonality, invertibility), bounding Tanner graph girth, and building new linear and quantum codes that drop a commutativity requirement from prior constructions.
- **In plain words**: Error-correcting codes are recipes for adding redundancy to data so that mistakes can be detected and fixed. This paper studies a particular way of describing such codes using grids of numbers (matrices) with a special repeating structure, which makes them compact and easier to work with. The authors prove several mathematical properties of these matrices and use them to build new classical and quantum codes.
- **Why it matters**: Compact code descriptions and bounds on the graph "girth" (how short the tightest loops in the code's connection diagram can be) matter for how well iterative decoding works, which is used in practice for LDPC codes. The new constructions are reported to avoid a commutativity requirement from earlier work, which broadens the families available; the practical payoff is not assessed in the text.
- **Background needed**: - Error-correcting codes: adding redundant bits so errors can be corrected.
- Parity-check matrix: a binary (0/1) matrix whose defining equations a valid codeword must satisfy.
- LDPC codes: codes whose parity-check matrix is sparse, decoded iteratively.
- Tanner graph: a bipartite diagram linking checks and bits; girth is its shortest cycle length.
- Quantum CSS codes: quantum error-correcting codes built from pairs of classical codes.
- Commutativity: whether the order of multiplying two objects matters; prior constructions required it.
- Circulant matrix: a matrix whose rows are cyclic shifts of one another.
- Matrix rank and invertibility: measures of how independent the rows are and whether the matrix can be undone. · level: research-level

<details><summary>Original abstract</summary>

Many important families of error-correcting codes, including low-density parity-check (LDPC) codes and quantum CSS codes, can be described by binary matrices. Matrices with additional structure allow for compact code representation, facilitate encoding and decoding algorithms, and aid in code analysis. In this paper, we advance the study of $n$-adic matrices and associated codes by establishing structural properties of $n$-adic and $n$-adic permutation matrices, including their block-circulant behavior under multiplication, rank characterization through Fourier methods, orthogonality conditions, and criteria for invertibility, all relying on the behavior of signature rows. We derive bounds on the girth of the associated Tanner graphs, a parameter that plays a key role in the success of iterative decoding algorithms. We define new code constructions that avoid the commutativity required in prior work, giving rise to new linear and new quantum codes. In addition, we provide an algorithm using signature rows for matrix multiplication in this setting.

</details>

### [Outage Probability of Distributed Multiple-Antenna MAC Networks in Cell-Free Architectures](https://arxiv.org/abs/2612.23318)
*Aria Nouri, Fatemeh Khaledian, Reza Asvadi et al.* · `cs.IT` · arXiv:2612.23318v1 · relevance 0.08

- **In one sentence**: Characterizes end-to-end outage probability under logarithmic-loss distortion for two independent binary sources sent over a two-hop cell-free network whose first hop is a network of multiple-antenna MACs with correlated Rayleigh fading, with Monte Carlo results on diversity and correlation effects.
- **In plain words**: This paper looks at how reliably two separate data sources can be sent to their destinations over a wireless network with no fixed cells, where many distributed access points relay signals in two hops. The first hop is a set of multiple-access channels, where several transmitters share the air toward multiple-antenna receivers, and the second hop is treated as error-free. The authors derive the chance that the information arrives with too much distortion (an "outage") and use computer simulations to show how more access points, more antennas, and different kinds of channel correlation change that chance.
- **Why it matters**: Cell-free networks are proposed for future wireless systems, so a clear way to estimate outage for distributed multi-antenna links is useful to system designers. The text does not say how the results compare with existing practice or whether they have been used in deployed systems, so its wider impact is unclear from this excerpt alone.
- **Background needed**: - Cell-free wireless network: many distributed access points (APs) serve users together, instead of one base station per cell.
- Multiple-access channel (MAC): several senders transmit at once to one receiver, and their signals mix.
- Multiple antennas: using several antennas at a node gives more paths for signals, which can improve reliability (diversity).
- Rayleigh fading: a standard model where wireless signal strength varies randomly, often with deep dips.
- Correlated fading: nearby antennas or users see similar fading, which reduces the benefit of diversity.
- Outage probability: the chance that a link cannot support the target rate or quality.
- Logarithmic-loss distortion: a measure of how wrong a probabilistic estimate is, used in information theory for lossy compression.
- Monte Carlo simulation: estimating a quantity by running many random trials on a computer. · level: research-level

<details><summary>Original abstract</summary>

We consider a setup where two independent binary memoryless information sources are delivered to their respective destination terminals over a two-hop cell-free wireless network. The first hop connects the sources to distributed multiple-antenna access points (APs) and is modeled as a network of multiple-antenna multiple-access channels (MA-MACs), while the second hop delivers the information from the APs to the destination terminals over noiseless links. We characterize the end-to-end outage probability under logarithmic-loss distortion and correlated Rayleigh fading. Monte Carlo simulations characterize the effects of AP and antenna diversity, as well as spatial and inter-user channel correlation, on the end-to-end outage probability.

</details>

## High-energy theory and gravity

### [Lectures on Advanced General Relativity](https://arxiv.org/abs/2612.23128)
*Grant N. Remmen* · `hep-th` · arXiv:2612.23128v1 · relevance 0.18

- **In one sentence**: A set of graduate-level lecture notes reviewing advanced general relativity, spanning geodesic congruences and singularity theorems, black hole thermodynamics, holographic entropy and gravitational charges, perturbative gravity and scattering amplitudes, gravity as an effective field theory, differential-forms methods, and special topics such as lower-dimensional black holes and black hole perturbation theory.
- **In plain words**: These are course notes from a series of lectures on Einstein's theory of gravity, written for advanced graduate students in theoretical physics. They survey many topics at once, from the mathematics of black holes and how they behave to how gravity interacts with particle physics and with holographic ideas. The text is an outline of the course contents rather than a report of new findings.
- **Why it matters**: The notes gather many advanced gravity topics into one reference, which may help students bridge general relativity, particle-physics amplitude methods, and holography. The text does not present new results, so its value is as a teaching review rather than a research advance.
- **Background needed**: - Basic general relativity: curved spacetime, metrics, and geodesics (paths of freely falling objects)
- Black holes at a basic level, including the idea of event horizons
- Quantum field theory basics, such as particles, fields, and scattering
- Familiarity with differential geometry or tensor calculus is helpful
- Awareness of holography (the idea that a gravity theory can be described by a theory without gravity on a boundary) · level: research-level

<details><summary>Original abstract</summary>

These lectures comprise a course given at the Galileo Galilei Institute for LACES 2026 (Lezioni Avanzate di Campi e Stringhe / Advanced Lectures on Fields and Strings) and provide a review of a series of advanced topics in general relativity. Covering as many gravitational subjects as possible that are important for graduate students in theoretical physics to know, with a wide-ranging scope while retaining technical detail, the outlook of these lectures combines aspects of mathematical relativity, scattering amplitudes and particle physics, and holography. Topics covered include the geometry of geodesic congruences and consequences, such as singularity theorems and the black hole area theorem; derivation of black hole thermodynamics and Hawking radiation; the calculation of holographic entropy and definition of charges in general relativity, such as ADM, BMS, and quasilocal energy; perturbative gravity and scattering amplitudes, including spinor-helicity formalism and special field bases as well as Weinberg's soft theorem and bootstrapping general relativity; gravity as an effective field theory, including higher-derivative operators, field redefinitions, and interactions with photons; differential forms and applications such as torsion and fermions in curved spacetime; and various other special topics including black holes in lower dimensions, compactification, and black hole perturbation theory.

</details>

### [Towards a Non-Linear Black Hole Ringdown](https://arxiv.org/abs/2612.24785)
*Junquan Su, Neev Khera, Abhishek Chowdhuri et al.* · `gr-qc` · arXiv:2612.24785v1 · relevance 0.17

- **In one sentence**: The paper proposes a Green function framework that splits black hole ringdown signals into linear and nonlinear pieces order by order in perturbation theory, and illustrates it by computing second- and third-order signals from a Gaussian matter source plunging into a Schwarzschild black hole.
- **In plain words**: After two black holes merge, the newly formed black hole "rings" as it settles, sending out gravitational waves. This paper offers a systematic way to break that ringing signal into simpler building blocks and to add up the effects of how those building blocks interact with each other. The authors test the method on a simple case: a blob of matter with a bell-shaped distribution falling into a non-spinning black hole.
- **Why it matters**: Most ringdown analyses assume the signal is a sum of simple decaying tones, which works only at leading order; the nonlinear terms these authors compute are what future detectors may need to see. The text does not show how large these effects are for real mergers, so their practical significance is still an open question.
- **Background needed**: - Ringdown: the final, decaying vibration of a black hole after a merger, emitted as gravitational waves.
- Quasinormal modes: the characteristic "tones" of a black hole, each with a frequency and a decay rate.
- Schwarzschild black hole: the simplest, non-spinning, uncharged black hole in general relativity.
- Perturbation theory: solving a problem as a series of corrections, first order, second order, and so on; nonlinear terms come from products of the small corrections.
- Green function: a standard tool that gives the response of a system to a localized kick or source, here used to build the signal.
- Tail: a slowly decaying contribution to the signal that is not a pure tone. · level: research-level

<details><summary>Original abstract</summary>

We propose a Green function-based framework to decompose and assemble generic ringdown signals after black hole mergers, order by order in perturbation theory. This includes the dynamically-excited quasinormal modes, direct part and tail at linear order, and nonlinear signals generated by their cross couplings at the second and third perturbation orders. We illustrate this proposal by explicitly computing ringdown signals from a Gaussian distributed matter source plunging into a Schwarzschild black hole. At second order, quadratic dynamic quasinormal modes, quadratic direct parts and mode-direct part coupling signals are obtained. At third order, dynamic cubic quasinormal modes and other cross coupling signals are also computed. This paves the way towards the construction of a nonlinear ringdown waveform beyond black hole spectroscopy.

</details>

## Statistical physics

### [How recurrent networks learn from many patterns: a forward-backward dynamical mean-field theory](https://arxiv.org/abs/2612.24853)
*Mauricio Diaz-Ortiz Jr, Christian Keup, Pietro Rotondo et al.* · `cond-mat.dis-nn` · arXiv:2612.24853v1 · relevance 0.07

- **In one sentence**: A dynamical mean-field theory of Bayesian learning in recurrent networks trained on many patterns comparable in number to neurons, showing that learning reduces to a T-by-T covariance matrix via a forward-backward self-consistency, with exact results for linear units and a Gaussian-equivalence extension to nonlinear ones.
- **In plain words**: This paper studies how a network of connected artificial neurons, which feeds its own output back into itself over time, adjusts its internal connection strengths when it is trained on a large number of example sequences. The authors build a theory that works even when the number of examples is about the same as the number of neurons, a regime where earlier theories did not apply. Their main finding is that the whole learning process can be summarized by a single small matrix whose size depends only on the number of time steps, not on the number of examples.
- **Why it matters**: Many existing theories of learning assume far more neurons or far fewer training examples than real settings, so a theory covering the comparable-size regime fills a gap. The text reports that the theory predicts the learned low-rank structure and the generalization error, and that good generalization can occur without outlier eigenvalues in the weight spectrum; whether this matters for practical recurrent models is not established by the text.
- **Background needed**: - Recurrent network: a network whose neurons feed back into each other across time steps, so its weights govern dynamics.
- Bayesian learning: updating beliefs about the weights using training data, here yielding a posterior distribution over weights.
- Mean-field theory: a method that replaces the many interacting parts of a large system with averaged, effective quantities.
- Low-rank structure: a change in weights that can be described by only a few underlying directions.
- Spectrum and outliers: the set of eigenvalues of a weight matrix; outliers are eigenvalues separated from the random bulk.
- Generalization error: how badly the trained network performs on new, unseen data.
- Gaussian equivalence: a technique that approximates a nonlinear network's behavior by a simpler linear-like model with matched statistics. · level: research-level

<details><summary>Original abstract</summary>

Recurrent networks learn by reshaping the weights that govern their dynamics, and how they do so, when the number of training patterns is comparable to the number of neurons, has remained beyond the reach of existing theories. In this work, we develop a dynamical mean-field theory of Bayesian learning in this regime. For linear networks trained on sequences of T steps, learning is described by a single T x T matrix, the covariance of the readout weights carried backward through the dynamics, whose size does not depend on the number of patterns. This matrix is determined by a forward-backward self-consistency that balances the fit to the targets against the cost of generating these back-propagated readouts with the same recurrent weights at every step. Our theory explains how learning imprints a low-rank structure on the full-rank recurrent weights, predicts this structure together with the generalization error, and for linear units gives the exact distribution of this covariance at any finite number of neurons. Good generalization does not require outliers in the spectrum of the recurrent weights, since the learned time scales can also stay hidden in its random bulk. Further, through a Gaussian equivalence on the given training data, we extend the theory to nonlinear networks. Several earlier approaches to linear recurrent networks and to deep feedforward networks are recovered as special cases.

</details>

### [Collective control of acidification in metabolically heterogeneous cell populations](https://arxiv.org/abs/2612.22489)
*Daniele Carichini, Anna Paola Muntoni, Andrea De Martino et al.* · `cond-mat.stat-mech` · arXiv:2612.22489v1 · relevance 0.07

- **In one sentence**: A solvable mean-field model of a bacterial population in which fermenting cells excrete acid that respiring cells consume, showing a clean-versus-acidic transition, latent overflow, and acid-driven bistability.
- **In plain words**: Bacteria like E. coli often dump acid, such as acetate, into their surroundings even when oxygen is available, and other cells can later eat that acid. This paper builds a simplified mathematical model of a mixed population of acid-producing and acid-consuming cells. It finds two regimes: a clean state where the acid produced is eaten as fast as it is made, and an acidic state where consumption maxes out and acid builds up in the medium.
- **Why it matters**: It offers a theoretical account of why acid can pile up in a medium even when the population looks metabolically balanced, and the authors report that it reproduces several published E. coli datasets. The model is a theory-level study, so its relevance to real cultures rests on how well those comparisons hold, which the brief text does not detail.
- **Background needed**: - Overflow metabolism: fast-growing cells ferment sugar into acids (acetate, lactate) even with oxygen present.
- Respiration vs. fermentation: respiring cells use oxygen efficiently; fermenting cells produce acid less efficiently.
- Mean-field model: a simplified model that treats each cell as seeing the average population state, making it analytically solvable.
- Phase transition: a sharp switch between two qualitatively different states as a parameter changes.
- Bistability and hysteresis: the system can sit in either of two stable states depending on its history. · level: research-level

<details><summary>Original abstract</summary>

Fast-growing cells tend to excrete fermentation products like acetate or lactate even in the presence of oxygen, a phenomenon known as `overflow metabolism'. When the acids excreted by one cell can be taken up and respired by other cells, the environmental acid level reflects the balance of acid production and consumption within the population. We study a solvable mean-field model of a metabolically heterogeneous population in which fermenting cells excrete acid that respiring cells can consume. The population self-organizes in two distinct phases: a clean phase in which acid consumption matches supply, and an acidic phase in which consumption saturates and excess acid production accumulates in the environment. Heterogeneous populations can therefore display substantial latent overflow when the medium is clean. While the transition point is fixed by the mean cellular respiratory investment relative to the glycolytic drive, population density, uptake affinity, and metabolic heterogeneity control the sharpness of the transition, the amount of acid exchanged, and the relaxation rate of the acid level. Results are robust to several extensions and reproduce different empirical datasets characterizing overflow in Escherichia coli. Finally, we show that acid-driven repression of respiration can induce bistability and hysteresis at high density and/or acid toxicity.

</details>

## Condensed matter

### [Intrinsic two-dimensional Zak topological phases in $p$-wave magnets](https://arxiv.org/abs/2612.24337)
*Pei-Hao Fu, Jorge Cayao* · `cond-mat.mes-hall` · arXiv:2612.24337v1 · relevance 0.15

- **In one sentence**: A theoretical study arguing that odd-parity p-wave magnets are intrinsically topological, with a semi-Dirac metallic state, a quantized Zak phase, anti-helical edge states, and predicted Majorana Kramers flat bands when coupled to a superconductor.
- **In plain words**: Magnets whose internal spin pattern is arranged in a way loosely analogous to the pairing seen in some superconductors are studied here. The authors ask whether such magnets can be topological by their nature, meaning their electronic states carry protected features that survive small disturbances. They report a theoretical framework in which the bulk electron states carry a quantized topological invariant, leading to special edge states whose spins are tied to the edge's sublattice.
- **Why it matters**: If correct, the work suggests a route to topological superconductivity without needing strong spin-orbit coupling or unconventional pairing, and proposes a magnetoresistance effect as a way to detect the phase. The text is a theory proposal; it does not report experimental confirmation, so the practical impact is still to be tested.
- **Background needed**: - Magnetic order: spins in a crystal can align in patterns; "noncollinear" means the spins point in different, non-parallel directions.
- Spin splitting: electrons with opposite spin have different energies in some momentum directions, even without a net magnetization.
- p-wave: a label for odd-parity (angular momentum) patterns, borrowed from superconductors where it describes pairing.
- Topology in band structures: a quantized number (here the Zak phase) that describes how electron wavefunctions wind across the Brillouin zone and is robust to small changes.
- Semi-Dirac point: a band crossing that is linear (Dirac-like) in one direction and quadratic in another.
- Edge states: electron states confined to the boundary of a material, often protected by topology.
- Majorana modes: exotic quasiparticles that are their own antiparticles, of interest for quantum computing.
- Magnetoresistance: change in electrical resistance when a magnetic field or magnetic order changes. · level: research-level

<details><summary>Original abstract</summary>

Odd-parity $p$-wave magnets combine noncollinear magnetic order with a spin splitting reminiscent of the pairing in $p$-wave superconductors, raising the question of whether they, too, can be intrinsically topological. We demonstrate that $p$-wave magnets constitute a semi-Dirac metallic state characterized by a quantized Zak phase and the emergence of anti-helical edge states. In particular, we find that bulk $p$-wave magnets possess a highly anisotropic dispersion with semi-Dirac points, and the very symmetry that defines $p$-wave magnetism, a spin rotation combined with a half-unit-cell translation, gives rise to an anisotropic topological Zak phase in momentum space. This bulk Zak topology enables the formation of pairs of co-propagating edge states related by the $p$-wave magnet preserving symmetry, hence we term them anti-helical edge states. Because the half-unit-cell translation exchanges the sublattices, the spin polarization of these states is bound to the terminating sublattice, which unveils a characteristic edge-spin-sublattice binding effect that is protected by the $p$-wave magnet preserving symmetry. A direct consequence of this binding effect is an inverse magnetoresistive response, which not only provides a robust detection scheme for the topological phase but also offers an alternative mechanism for spintronics beyond the Datta-Das spin transistor paradigm. Finally, when coupled to a conventional superconductor, this topological phase hosts Majorana Kramers flat bands whose coplanar, noncollinear spin polarization is inherited from the $p$-wave magnet. Our results thus establish $p$-wave magnets as intrinsically topological unconventional magnets, pave the way for field-free topological superconductivity without requiring Rashba spin-orbit coupling or unconventional pairing and offer a promising platform for topological superconducting spintronics.

</details>

### [Electronic Structure and Transport Properties of the Dual-Topological Semimetal GeSb$_4$Te$_4$](https://arxiv.org/abs/2612.24324)
*Nazma Firdosh, Vipin Nagpal, Sambit Jena et al.* · `cond-mat.mtrl-sci` · arXiv:2612.24324v1 · relevance 0.15

- **In one sentence**: Experimental STM imaging and magnetotransport study of GeSb4Te4, a predicted dual topological semimetal that hosts both strong Z2 and mirror-Chern topological phases, supported by first-principles calculations and an effective model.
- **In plain words**: This paper looks at a crystal material, GeSb4Te4, that theory predicts has two kinds of exotic electronic behavior at once, both tied to special surface states of electrons. The authors imaged the crystal's cleaved surface with a scanning tunneling microscope, which showed an orderly hexagonal arrangement of tellurium atoms. They also measured how the material conducts electricity in magnetic fields and at different angles, and compared these results with computer calculations.
- **Why it matters**: The work is among the first to test experimentally a prediction that a single material can combine two topological phases, which may matter for designing electronic devices that rely on protected surface currents. The text does not show how far these results extend beyond this compound, so its wider significance is uncertain.
- **Background needed**: - Topological semimetal: a material whose bulk is metal-like or semimetallic, but whose surface states are protected from small disturbances by a mathematical property of its electron bands.
- Z2 topological phase: a protected state guaranteed by time-reversal symmetry (behavior unchanged if time ran backward).
- Mirror Chern phase: a protected state guaranteed by mirror-reflection symmetry of the crystal.
- Dirac surface states: electron states on the surface that behave like massless relativistic particles.
- Scanning tunneling microscopy (STM): a method that maps surface atoms with a sharp tip.
- Weak antilocalization: a quantum interference effect that increases conductivity at low magnetic field, used to infer phase coherence length (how far electron quantum phases survive).
- Shubnikov-de Haas oscillations: periodic changes in resistance in strong magnetic fields; the Berry phase extracted from them hints at Dirac-like electrons.
- Hall effect: a voltage perpendicular to current in a magnetic field, used to probe charge carriers. · level: research-level

<details><summary>Original abstract</summary>

GeSb$_4$Te$_4$ is a recently predicted dual topological semimetal in which a strong Z$_2$ topological phase protected by time-reversal symmetry coexists with a crystalline topological phase protected by mirror reflection symmetry. Despite this theoretical prediction, its experimental realization and the corresponding real space surface structure and electronic transport properties remain largely unexplored. Here, we use scanning tunneling microscopy to image the cleaved surface of GeSb$_4$Te$_4$ single crystals which reveals an atomically ordered Te terminated surface with a well defined hexagonal atomic arrangement. Our magnetotransport measurements reveal weak antilocalization, well described by the Hikami Larkin Nagaoka model, with a phase coherence length of $\sim 180$ nm at 2 K. Its temperature dependence follows $L_\phi \propto T^{-0.62}$, consistent with dephasing dominated by electron electron interactions. The Shubnikov de Haas oscillations with a Berry phase close to $\pi$ and long phase coherence length reveal signatures of quantum coherent transport in GeSb$_4$Te$_4$. An unconventional low field Hall response also emerges below approximately 20 K. Angular dependent measurements demonstrate twofold symmetric anisotropic magnetoresistance and a planar Hall effect. Additionally, our first principles calculations, supported by effective model Hamiltonian analysis, establish the coexistence of strong Z$_2$ and mirror Chern topological phases in GeSb$_4$Te$_4$, by characterizing the distinct time reversal and mirror symmetry protected Dirac surface states.

</details>

## Particle physics

### [New insights into relaxation and soliton formation in self-interacting wave dark matter](https://arxiv.org/abs/2612.23657)
*Jiajun Chen, Hong-Yi Zhang* · `astro-ph.CO` · arXiv:2612.23657v1 · relevance 0.16

- **In one sentence**: Theoretical and simulation study of how long self-interacting wave dark matter takes to relax and form a central soliton core, and how repulsive self-interactions can delay that formation.
- **In plain words**: This paper asks how quickly a hypothetical, extremely light form of dark matter can settle into a dense, gravity-held blob at the center of a galaxy. The authors estimate the time it takes for the particles' collisions to shuffle their motions around, and they test how that time depends on the strength of the interactions in computer simulations. They find that strong repulsion can make it harder for the blob to form, which could change how many galaxies or mini-clumps end up with one.
- **Why it matters**: Predicting how many halos host these cores matters for using them as probes of what dark matter is. The text does not indicate how the results compare with observations, so their broader significance is uncertain.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass in galaxies, detected only through gravity.
- Ultralight dark matter: a hypothetical particle so light that it behaves like a wave rather than a point-like particle.
- Soliton: a stable, self-gravitating lump of wave-like matter, here at the center of a halo.
- Halo: the large cloud of dark matter surrounding a galaxy; axion miniclusters are smaller clumps of such matter.
- Relaxation time: the time for particle collisions or interactions to redistribute momentum and let the system settle.
- Self-interaction: particles pushing or attracting one another; repulsion makes binding a lump harder.
- Simulation: a computer model used to test the predicted scaling with interaction strength. · level: research-level

<details><summary>Original abstract</summary>

Ultralight dark matter could form dense, self-gravitating cores called solitons. These cores could serve as probes of dark matter, and predicting their abundance requires an estimate of their formation time. We calculate the time for scattering to redistribute momentum in a halo with local and density-gradient self-interactions and test its coupling dependence in simulations. We argue that, with Newtonian gravity alone, solitons can form on this relaxation time scale if a coherent seed binds promptly. Strong repulsive interactions can make fluctuations harder to bind and delay core formation. We give a simple criterion for when repulsion significantly raises the mass required for binding. In this regime, using the relaxation time as the formation time could overestimate the fraction of galactic halos or axion miniclusters that host a soliton.

</details>

### [Why neutrino intensity interferometry does not work](https://arxiv.org/abs/2612.23154)
*Mauricio Bustamante* · `hep-th` · arXiv:2612.23154v1 · relevance 0.15

- **In one sentence**: The paper argues that neutrino intensity interferometry, a proposed way to measure source sizes from closely spaced neutrino pairs, is not viable with any known source or detector because of Pauli blocking and weak interactions, and estimates the pair rates as far too low to measure.
- **In plain words**: Astronomers and physicists have proposed using pairs of neutrinos, ghostly particles that pass through matter almost unseen, to measure how big a source is, such as a dying star or a reactor. This paper checks that idea and finds that very few neutrino pairs would actually interfere with each other. Its estimate for a supernova 10 kiloparsecs away is about 10^-13 interfering pairs in Hyper-Kamiokande, which the authors say is 10^17 times fewer than earlier estimates.</plain>
<parameter name="why">If correct, it rules out a set of proposed neutrino measurements, including measuring supernova cores, looking for anomalies in reactors, and testing whether neutrinos are Majorana particles. The text does not show how the earlier estimates went wrong beyond the two stated reasons, so readers should check the full calculation.</why>
<parameter name="background">- Intensity interferometry: measuring the size of a source by comparing how often pairs of particles arrive close together in time or space. It was first used with light to measure star sizes.
- Neutrinos: nearly massless particles that interact with matter only weakly, so detectors catch a tiny fraction of those passing through.
- Fermions: a class of particles, including neutrinos, that obey the Pauli exclusion principle, meaning no two can occupy the same quantum state. This limits how many identical neutrinos a source can emit into the same state.
- Majorana fermion: a hypothetical type of particle that is its own antiparticle; testing this is one of the proposed uses.
- Supernova, proto-neutron star, Hyper-Kamiokande: a stellar explosion, the hot dense core left behind, and a large Japanese neutrino detector, respectively.
- kpc (kiloparsec): a distance unit of about 3,260 light-years; 10 kpc is roughly 30,000 light-years.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Intensity interferometry infers the size of a source from pairs of emitted particles detected close to each other. It is used with photons, to measure stellar radii, and in particle collisions, to measure the sizes of interaction regions. With neutrinos, it has been proposed as a way to measure proto-neutron stars in supernovae, to locate anomalies in nuclear reactors, and to test whether neutrinos are Majorana fermions. We show that neutrino intensity interferometry is not viable with any known source or detector. Far too few pairs of detected neutrinos interfere, for two reasons. First, neutrinos are fermions, so a source emits at most one into each quantum state. Second, neutrinos interact weakly, so a detector records only a minuscule fraction of those that cross it. As a result, each detected neutrino interferes, on average, with far fewer than one other detected neutrino, regardless of neutrino mass, wave-packet spreading, and oscillations. A supernova 10 kpc away would yield about $10^{-13}$ pairs of neutrinos that interfere in Hyper-Kamiokande, $10^{17}$ times fewer than previously estimated. The Sun, reactors, the atmosphere, and accelerators yield far fewer. A viable measurement is unfeasible: it would require a detector with the mass of the Earth.

</details>

## Nuclear physics

### [Going beyond next-to-leading order: quantifying uncertainties in the Fermi liquid description of dense nuclear matter](https://arxiv.org/abs/2612.24814)
*Alexandra C. Semposki, Sudhanva Lalit, Mia L. Kumamoto* · `nucl-th` · arXiv:2612.24814v1 · relevance 0.12

- **In one sentence**: The paper extends the temperature Sommerfeld expansion of Fermi liquid theory to next-to-next-to-leading order, applies BUQEYE truncation-error estimates to the entropy density of a beyond-mean-field dense nuclear matter equation of state, and uses Borel resummation to extend the expansion to neutron star core temperatures up to 40 MeV.
- **In plain words**: The paper studies how hot, dense nuclear matter, such as the inside of a neutron star, behaves when treated as a Fermi liquid. The authors compute corrections to a low-temperature series more accurately, and estimate how large the error from the terms they dropped could be. They test this on a model equation of state and compare against a full two-loop mean-field calculation, then use a mathematical resummation trick to reach temperatures relevant to supernovae and neutron star mergers.
- **Why it matters**: Neutron star matter at high temperature matters for modeling supernovae and neutron star mergers, so having error bars with stated confidence on thermal properties is useful for those simulations. The text does not show how the resulting uncertainties compare with observations or other models, so the practical impact is not established here.
- **Background needed**: - Fermi liquid theory: a description of many interacting fermions (particles like electrons or neutrons that obey the Pauli exclusion principle) at low temperature, treated as nearly free quasiparticles.
- Sommerfeld expansion: a series in temperature used to approximate properties of degenerate fermions; "next-to-leading order" and "next-to-next-to-leading order" refer to successive terms in that series.
- Equation of state: the relation between pressure, density, energy and temperature of a material.
- Mean field theory: an approximation where each particle feels an average field from the others; "beyond mean field" adds corrections for particle correlations.
- Entropy density: a measure of disorder per unit volume, here the quantity whose series is analyzed.
- Uncertainty quantification / BUQEYE: a statistical method that estimates the size of truncated higher-order terms in a series.
- Borel resummation: a mathematical technique for assigning finite values to divergent or slowly converging series.
- Neutron star core, supernovae, neutron star mergers: the astrophysical settings where these thermal properties matter. · level: research-level

<details><summary>Original abstract</summary>

Fermi liquid theory provides a description of degenerate fermionic matter at low temperature. In this work, we extend the Sommerfeld expansion of Fermi liquid theory in temperature from next-to-leading order to next-to-next-to-leading order, allowing us to access enough orders to perform uncertainty quantification on the series. We apply this extended prescription to a beyond mean field theory equation of state, and quantify the uncertainties from all missing higher orders by employing the BUQEYE truncation error model to the entropy density. This produces statistically rigorous, order-by-order uncertainties that can then be propagated to subsequently computed thermal properties; to demonstrate this we calculate the thermal energy. We compare our results with those of the full two-loop mean field calculation as a proof-of-principle of our workflow, establishing the regime of validity in baryon density and temperature of the temperature expansion within the BUQEYE model. To improve the convergence of Fermi liquid theory at high temperatures relevant for supernovae and neutron star merger calculations, we apply the Borel resummation method to the series, again assessing the truncation error via the BUQEYE model, yielding rigorous uncertainty estimates for the entire neutron star core up to temperatures of 40 MeV.

</details>

### [Baryon superfluidity in hyperon-mixed kaon-condensed matter](https://arxiv.org/abs/2612.22456)
*Akira Dohi, Takumi Muto, Yuuki Sugiyama* · `nucl-th` · arXiv:2612.22456v1 · relevance 0.08

- **In one sentence**: A self-consistent relativistic mean-field study of 1S0 baryon (proton, hyperon) superfluid pairing in hyperon-mixed s-wave kaon-condensed matter, examining how kaon condensation and hyperon couplings (notably the sigma*-Xi- coupling) change pairing gaps and critical temperatures.
- **In plain words**: This paper asks what happens inside the dense core of a neutron star when several kinds of particles appear at once: strange particles called hyperons and a condensate of kaons. It studies whether the particles pair up and become superfluid, which can change how the star cools. The main finding is that the proton-superfluidity boost once suggested for kaon condensation does not occur in this setting, because the proton pairing gap vanishes before kaon condensation starts.
- **Why it matters**: Neutron-star cooling rates are one of the few observable clues to what dense matter is made of, so whether kaon condensation or hyperons leave a visible signature matters for interpreting those observations. The paper matters mainly because it removes one proposed signature (strong proton superfluidity) and says the Xi- result depends on a coupling that nuclear data cannot currently fix, so it points to hypernuclei experiments as the way forward.
- **Background needed**: - Neutron stars: extremely dense remnants of collapsed stars; their interior composition is not known directly.
- Superfluidity: a state where particles flow without resistance; in stars, paired fermions (like protons or hyperons) form such a state below a critical temperature.
- 1S0 channel: a specific spin-and-angular-momentum pairing pattern used in the calculation.
- Pairing gap: the energy scale of the pairing; a gap of zero means no superfluidity.
- Hyperons: heavier cousins of neutrons and protons containing strange quarks (e.g., Lambda, Xi-).
- Kaon condensation: a state where kaons (mesons) collectively occupy a single quantum state in dense matter.
- Relativistic mean-field model: a simplified theory in which particles move in averaged meson fields; the coupling constants (like g_sigma*Xi) are model parameters.
- Kaon-induced Urca process: a neutrino-emitting reaction that can speed neutron-star cooling.
- Hypernuclei: atomic nuclei containing at least one hyperon; experiments on them can constrain the couplings. · level: research-level

<details><summary>Original abstract</summary>

We investigate $^1S_0$ baryon superfluidity in hyperon-mixed $s$-wave kaon-condensed ($Y$+$K$) matter with a relativistic mean-field meson-exchange interaction self-consistently. Once kaon condensation appears, the proton fraction generally increases, and thereby proton superfluidity may be enhanced, as previously reported under pure nucleonic matter. We show that this $Y_p$-enhancement mechanism is not seen in $Y$+$K$ matter, because the proton gap vanishes below the onset of kaon condensation. The conjecture of strong proton superfluidity under the $Y$+$K$ phase, which was proposed to make kaon condensation visible in cold neutron stars, is therefore not realized in the $^1S_0$ channel. Regarding hyperon superfluidity, we observe the absence of $\Xi^-$ superfluidity owing to the strong repulsion mediated by the $\phi$ meson. However, once a larger $\sigma^*$--$\Xi^-$ coupling is considered ($g_{\sigma^*\Xi}\gtrsim9$), $\Xi^-$ superfluidity is realized, which may affect the efficiency of the kaon-induced Urca process with $\Xi^-$ hyperons. Hence, future experimental information on hypernuclei is demanded to constrain $g_{\sigma^*\Xi}$, which cannot be determined from nuclear saturation properties. We also show that hyperon superfluidity is weakened by kaon condensation. In particular, if the $\Xi^-$ hyperons appear at a lower density than the onset of kaon condensation, the corresponding critical temperature as a function of density has two peaks. This reflects the non-monotonic density dependence of the $\Xi^-$ fraction that may be a unique feature in $Y$+$K$ matter.

</details>

## Quantum information and computing

### [Replica entanglement equals entanglement cost](https://arxiv.org/abs/2612.25104)
*Giulia Mazzola, Renato Renner, David Sutter* · `quant-ph` · arXiv:2612.25104v1 · relevance 0.17

- **In one sentence**: The paper shows that the entanglement cost of a bipartite quantum state equals its "replica entanglement," using a new superadditivity property of entanglement cost proved via a channel that asymptotically decouples tensor-power states from a reference system.
- **In plain words**: The paper studies how much entanglement (the special quantum correlation shared between two parties) is needed to prepare a shared quantum state. It shows this cost matches a quantity called replica entanglement, which is defined as the smallest possible average entropy on one side over all joint states that agree with the original state on each single copy. The authors also briefly discuss what this implies for a lower bound on the entropy of Hawking radiation from black holes.</plain>
<parameter name="why">The result ties an operational task (preparing states with entanglement) to a minimization quantity, which may clarify how entanglement measures relate to one another. The Hawking radiation remark links the work to the gravitational replica trick, but the text gives only a brief mention, so its significance for black-hole physics is unclear from the abstract alone.
- **Background needed**: - Entanglement: a quantum correlation between two systems that cannot be created by local operations and classical communication alone.
- Entanglement cost: the number of standard entangled pairs needed per copy to prepare many copies of a state, in the limit of many copies.
- Bipartite state: a quantum state shared between two parties, labeled A and B.
- Entropy (von Neumann): a measure of how mixed or uncertain a quantum system is; H(A^n) is the entropy of party A's n copies together.
- Tensor power / n copies: the state of n independent copies, written as a tensor product.
- Superadditivity: a property where a quantity for combined systems is at least the sum of its parts.
- Replica trick: a calculational method from gravity and statistical physics that uses integer copies of a system to compute entropies. · level: research-level

<details><summary>Original abstract</summary>

We show that the entanglement cost of a bipartite state $\rho_{AB}$ equals its replica entanglement, defined as the asymptotic minimum of $\frac{1}{n}H(A^n)$ over all joint states whose single-copy marginals equal $\rho_{AB}$. Our proof relies on a new superadditivity property of entanglement cost. At its core lies a channel that asymptotically decouples tensor power states from a reference system while increasing entanglement by at most a sublinear amount. We discuss a lower bound on the entropy of Hawking radiation obtained by the gravitational replica trick.

</details>

### [Hybrid Quantum Machine Learning for Passive OS Fingerprinting](https://arxiv.org/abs/2612.23556)
*Jae Sung Kim, La Alsulaim, Daniel Justice* · `quant-ph` · arXiv:2612.23556v1 · relevance 0.16

- **In one sentence**: A hybrid quantum-classical classifier with 20 qubit inputs and four variational layers is applied to passive OS fingerprinting on CIC-IDS 2017 packet data, reaching rough parity with a feature-matched XGBoost baseline on a single seed while the authors explicitly disclaim quantum advantage.
- **In plain words**: The paper asks whether a small quantum circuit can guess which operating system (such as a particular Windows or Linux version) sent a network packet, just by looking at the packet's header details. The authors turn packet captures into bit patterns, keep 20 useful features, and feed them into a quantum circuit with trainable settings. On 12 OS versions, it scores about the same as a standard classical machine-learning method, and the authors say this small gap is not evidence that quantum is better.
- **Why it matters**: It is a careful, self-critical test of whether a quantum layer earns its cost on a real security task, and it offers an evaluation protocol others can reuse. The main finding, that the limit is the number of inputs the quantum circuit can take rather than the circuit design, is a useful caution for the field, though the text alone does not show how far it generalises.
- **Background needed**: - OS fingerprinting: guessing a device's operating system from how its network packets are built, without actively probing it.
- Packet capture and CIC-IDS 2017: recorded network traffic from a public security dataset; nPrint turns each packet into a fixed-length row of 0/1 bits.
- Feature ranking with XGBoost: a classical tree-based method used here to pick the 20 most informative inputs.
- Qubit: the quantum counterpart of a bit; one feature is loaded into one qubit here.
- Variational quantum circuit: a quantum circuit with adjustable rotation angles, trained like a neural network, with the input re-loaded in each layer.
- Macro F1 and accuracy: scores for classification; macro F1 averages performance evenly across all OS classes.
- Single seed: the result comes from one training run, so variation between runs is not measured.
- Random vs stratified split: how the data is divided into training and test sets; a random packet split can leak information between sets. · level: research-level

<details><summary>Original abstract</summary>

We apply a hybrid quantum-classical classifier to passive operating system fingerprinting, a task well solved by classical machine learning but not previously attempted with variational quantum circuits. Packets from the CIC-IDS 2017 capture are converted to nPrint bit vectors, stripped of label-leaking columns, and reduced to 20 features by XGBoost gain ranking. The circuit assigns one feature per qubit under a ternary angle encoding, then applies four variational layers, each re-uploading the input and combining trainable $R_Y$ and $R_Z$ rotations with a CNOT ring augmented by fixed long-range shortcuts at offsets 5 and 10. Over 12 OS versions on a stratified held-out split, the model reaches parity with a feature-matched XGBoost baseline (0.365 against 0.348 macro F1; 48.8 against 49.8 percent accuracy). We claim no quantum advantage: the margin is single-seed, and a residual path to the classifier head means the circuit's own contribution is not isolated. Under a random packet split, 20 inputs recover only 52 percent of the macro F1 this data supports, so the binding constraint is register width rather than ansatz design. Beyond the scores, the paper is a worked path from packet captures to qubits, a use of quantum computing in security other than cryptography and an evaluation protocol for testing whether such a layer earns its cost.

</details>

## Optics and atomic physics

### [Defining the Effective Length of Bloch Waves via the Uncertainty Principle](https://arxiv.org/abs/2612.23258)
*Kliment V. Semushev, Zhibzema E. Munkueva, Ekaterina E. Maslova et al.* · `physics.optics` · arXiv:2612.23258v1 · relevance 0.11

- **In one sentence**: The paper uses the uncertainty principle and Fourier analysis to define an effective length for Bloch waves in finite photonic structures, below which momentum uncertainty smears band edges until photonic bandgaps merge, and reports a closed-form criterion checked by transfer-matrix simulations and experiments on fiber Bragg gratings.
- **In plain words**: Crystals and periodic optical structures are usually described as if they repeat forever, but real devices are finite. This paper asks how short a periodic structure can be before its light-blocking gaps (bandgaps) stop being well defined. The authors give a formula for this cutoff length, which they check with computer simulations of high- and low-contrast structures and with fiber Bragg gratings they actually made.
- **Why it matters**: Many practical photonic devices, such as gratings in optical fibers and gradient or non-uniform structures, are finite, so a simple length-based design rule could be useful to engineers. The text does not show how broadly the criterion applies beyond the systems tested, so its wider significance is uncertain.
- **Background needed**: - Bloch theorem: in a perfectly repeating structure, waves take a form that repeats with the lattice, and their allowed energies form bands separated by gaps.
- Photonic bandgap: a range of light frequencies that cannot propagate through a periodic structure.
- Photonic crystal: a material with a repeating refractive-index pattern that controls light.
- Fiber Bragg grating: a short section of optical fiber with a periodic refractive-index pattern that reflects a narrow band of light.
- Uncertainty principle: a finite spatial extent limits how precisely a wave's momentum can be defined, which broadens features in the spectrum.
- Fourier analysis: splitting a signal into its frequency components, used here to relate length to momentum spread.
- Transfer-matrix method: a standard numerical technique for computing how light passes through layered structures. · level: research-level

<details><summary>Original abstract</summary>

The Bloch theorem underlies the physics of periodic media, yet real photonic structures are finite. Employing the uncertainty principle and Fourier analysis, we define the effective length of Bloch waves: below it, momentum uncertainty broadens band edges until photonic bandgaps merge. A closed-form criterion captures this crossover, verified by transfer-matrix simulations in high-contrast photonic crystals and in low-contrast fiber Bragg gratings, and confirmed experimentally in the latter by grating inscription, yielding a design rule for finite, gradient, and non-uniform photonic devices.

</details>

### [Two-dimensional coherent spectroscopy of semiconductor Rydberg excitons](https://arxiv.org/abs/2612.23377)
*Mariam Harati, Lukas Fiene, Marc A{\ss}mann et al.* · `cond-mat.mes-hall` · arXiv:2612.23377v1 · relevance 0.11

- **In one sentence**: Two-dimensional coherent spectroscopy is used to probe coherent couplings and off-diagonal peaks between P-envelope Rydberg excitons of adjacent principal quantum numbers in Cu2O, with a model based on coherent exciton-exciton interactions that partly matches the data.
- **In plain words**: Rydberg excitons are very large, loosely bound pairs of an electron and a hole inside a crystal, and they push strongly on each other when packed close together. The authors used a laser-based technique that spreads spectra over two frequency axes to see how these excitons in copper oxide couple to one another. They found clear cross-peaks linking neighboring energy levels, and a simple model that includes only coherent interactions reproduces the main features but not all of them, which they attribute to extra energy-losing scattering.
- **Why it matters**: The work shows that multidimensional coherent spectroscopy can reveal many-body interactions in a solid-state system with a rich set of excited levels, which may matter for quantum simulation or quantum information schemes built on Rydberg-like states. The text does not establish any such application, so that link remains speculative.
- **Background needed**: - Excitons: bound electron-hole pairs in a semiconductor that behave like a hydrogen-atom-like particle.
- Rydberg states: very highly excited states with large spatial size, which interact strongly with neighbors.
- Cu2O (cuprous oxide): the semiconductor crystal in which these excitons are studied.
- P-envelope states: a family of exciton states labeled by angular-momentum shape (p-like), indexed by principal quantum number.
- Two-dimensional coherent spectroscopy: a pump-probe laser method that correlates excitation and emission frequencies; off-diagonal peaks indicate coupling between different transitions.
- Homogeneous vs. inhomogeneous linewidth: intrinsic blur of a single transition (set by dephasing time) versus blur from sample-to-sample variation. · level: research-level

<details><summary>Original abstract</summary>

The strong mutual interactions between Rydberg excitons in semiconductors can give rise to pronounced coherent many-body phenomena. Here, we investigate coherent couplings between $P$-envelope Rydberg excitons in Cu$_2$O using two-dimensional coherent spectroscopy. The experimental spectra reveal pronounced off-diagonal peaks between $P$ exciton states of adjacent principal quantum numbers. Our theoretical model accounting solely for coherent exciton-exciton interactions reproduces the main spectral features, while deviations point toward additional inelastic scattering processes. We determine the homogeneous linewidths and corresponding optical coherence times and quantify the inhomogeneous broadening. Our results demonstrate that multidimensional coherent spectroscopy provides access to coherent many-body physics in semiconductor Rydberg systems with a rich excitonic level structure.

</details>

## Fluids and plasma

### [Alteration of nonlinear cascade topology of turbulence in shear flows: the two-dimensional case](https://arxiv.org/abs/2612.23480)
*L. Burdiladze, G. Mamatsashvili, G. Chagelishvili et al.* · `physics.flu-dyn` · arXiv:2612.23480v1 · relevance 0.09

- **In one sentence**: In 2D shear-flow turbulence, the paper identifies an anisotropic transverse cascade that moves energy between wavevector orientations, and uses angular and radial integration of nonlinear transfer functions in Fourier space to compare it with the classical inverse cascade.
- **In plain words**: Turbulence is often described as energy moving from large swirls to small ones, or the reverse. This paper argues that in flows with shear (layers sliding past each other) there is an extra pathway: energy is shuffled between the directions of the flow's small-scale patterns rather than only between their sizes. The authors combine direct computer simulations of 2D shear turbulence with an analysis in the Fourier plane (a map of patterns by size and direction) to measure how strong this sideways transfer is compared with the usual inverse cascade.
- **Why it matters**: The text reports that the shear-induced transverse transfer dominates the inverse cascade over a broad range of wavenumbers, which would change how nonlinear processes are viewed in shear turbulence. It suggests a feedback loop between nonlinear and transient linear growth, and the authors say the method could extend to 3D shear flows; the broader significance beyond this setting is not established in the text.
- **Background needed**: - Turbulence: chaotic fluid motion spread across many sizes of swirls.
- Energy cascade: the process by which energy passes between scales; "direct" means toward small scales, "inverse" toward large scales.
- Fourier plane: a way of describing a flow by the sizes and orientations of its wave-like patterns (wavenumber and direction).
- Shear flow: fluid layers moving at different speeds, which tilts and stretches patterns.
- Nonmodal (transient) growth: disturbances that temporarily grow in shear even when they would decay in the long run.
- Direct numerical simulation: solving the fluid equations on a computer without a turbulence model.
- 2D versus 3D: the study is limited to two-dimensional flows; extension to 3D is proposed, not shown. · level: research-level

<details><summary>Original abstract</summary>

Turbulent cascades are conventionally understood mainly as radial transfers of energy across scales in Fourier space. We demonstrate that in shear flows the topology of nonlinear transfers is fundamentally altered: besides the classical direct/inverse cascade, shear gives rise to a non-canonical anisotropic transverse cascade that redistributes energy over wavevector orientations. This angular transfer replenishes perturbation modes capable of transient, or nonmodal growth, thereby providing a positive feedback loop between nonlinear and linear processes in the flow. We study specific properties and quantitative characteristics of the nonlinear inverse and shear-induced transverse cascades in 2D shear flow turbulence by combining direct numerical simulations and analysis in the Fourier plane. To this end, we introduce diagnostic quantities based on angular and radial integration of nonlinear transfer functions in the Fourier plane to quantify and compare the intensities of both types of cascade. We show that the shear-induced transverse cascade dominates over the inverse cascade across a broad range of wavenumbers, while the inverse cascade is weakened by shear. Thus, the nonlinear transverse cascade emerges as the dominant nonlinear process in 2D shear turbulence. The quantitative analysis presented here can be naturally extended to turbulence in 3D shear flows.

</details>

### [Multifractal Volterra processes: theory and application to turbulence](https://arxiv.org/abs/2612.23297)
*Francois G. Schmitt, Yongxiang Huang* · `physics.flu-dyn` · arXiv:2612.23297v1 · relevance 0.09

- **In one sentence**: The paper proposes a "multifractal Volterra process", a stochastic model built from a fractional-type kernel driven by a Wiener process and modulated by a multiplicative cascade, which reproduces multiscaling moment scaling of the form zeta(q) = qh - K(q/p) for turbulence-like velocity signals.
- **In plain words**: The authors describe a new way to generate artificial random time series that behave like turbulent flows, where the fluctuations are intermittent: calm stretches alternate with violent bursts across many scales. They build the signal as a weighted random integral whose strength is set by a cascade process meant to mimic how energy passes down through eddies. They state that the resulting signals have the scaling behaviour expected of turbulence, and show some simulations as illustration.
- **Why it matters**: Realistic synthetic turbulence is useful for testing models and for engineering and environmental applications, and the authors suggest it could also extend to finance. The text does not give validation against measured data or comparisons with existing generators, so its practical value is not yet established from this text alone.
- **Background needed**: - Turbulence: chaotic fluid motion with energy spread across many sizes of eddies.
- Intermittency: large fluctuations occur in short, irregular bursts rather than evenly.
- Multifractal scaling: statistics of fluctuations change with the scale of observation in a family of related exponents, here summarized by a nonlinear moment function zeta(q).
- Wiener process: the mathematical model of random Brownian motion.
- Volterra-type stochastic integral: a weighted sum of random increments where past values are weighted by a kernel, a way of building memory into a random process.
- Multiplicative cascade: a random splitting process that distributes energy across scales in steps, used to model energy flux.
- Structure-function moments E[|Delta_l V|^q] ~ l^zeta(q): how typical size of increments over lag l scales with l. · level: research-level

<details><summary>Original abstract</summary>

For many applications in the atmospheric or oceanic environments, or in engineering, the generation of stochastic simulations possessing multifractal scaling properties is needed. We propose here a new stochastic algorithm to generate an intermittent time series possessing the relevant multifractal properties: the multifractal Volterra process. This is written through a stochastic integral $V (t)=\int_0^t K_h(t,s) (\epsilon(s))^{1/p}dW(s)$ where $h \in (0,1)$ is a parameter ($h=1/3$ for the Eulerian turbulent velocity field), $\epsilon(t)$ is a process obtained through a multiplicative cascade that mimics the energy flux, $p>0$, $W(t)$ is a Wiener process and the kernel $K_h (t,s)$ is chosen so that to obtain the relevant scaling properties. We demonstrate that this process has multiscaling properties of the form $ \mathbb{E}[ \vert \Delta_{\ell} V_h\vert^q ] \sim \ell^{\zeta(q)}$ where $\zeta(q)=qh-K(q/p)$ is the nonlinear moment function and $K(q)$ is the departure from linerarity, with $K(1)=0$. We show as illustration some simulations mimicking velocity turbulence. This approach can have applications for non-stationary simulations of multifractal fields in atmospheric and oceanic turbulence, in fluid engineering and also in finance.

</details>

## Biological physics

### [Vibrational Probe-Enabled Metabolic Imaging with MIP](https://arxiv.org/abs/2612.23112)
*Sydney O. Shuster, Caitlin M. Davis* · `q-bio.BM` · arXiv:2612.23112v1 · relevance 0.04

- **In one sentence**: A review-style overview of mid-infrared photothermal (MIP) imaging using isotopic and bioorthogonal vibrational probes to trace metabolic pathways such as lipogenesis, protein synthesis, and enzyme activity, with an outlook on future applications.
- **In plain words**: Cells use many chemical pathways to build and break down fats, proteins, and other molecules, and scientists want to watch these pathways without disturbing the cell. This text describes a microscopy method, mid-infrared photothermal imaging, that tracks small chemical tags which shift how molecules absorb infrared light, so newly made molecules can be seen. It summarizes examples where the method has been used on bacteria, fat-making, and cell death, and lists directions for future work.
- **Why it matters**: The approach offers imaging that is fast and fine-grained in both time and space while using small tags that are less disruptive than bulky dyes. The text does not report new measurements of its own, so its practical reach beyond the listed examples is something a reader should judge from the full paper.
- **Background needed**: - Metabolism: the set of chemical reactions by which cells build and break down molecules.
- Infrared absorption: molecules absorb infrared light at specific frequencies tied to their chemical bonds, giving a fingerprint.
- Photothermal imaging: a laser heats a sample slightly; the heating is detected to form an image, which lets infrared-type contrast be read with visible light.
- Isotope labels: atoms of heavier variants (for example, heavier carbon or hydrogen) shift a bond's vibration frequency, marking new molecules.
- Bioorthogonal probes: small chemical tags that cells tolerate and that carry bonds (triple bonds) absorbing in the "cell-silent" infrared region, where normal cell molecules do not interfere.
- Lipogenesis: the cell's synthesis of fats.
- Apoptosis: programmed cell death. · level: research-level

<details><summary>Original abstract</summary>

Mid infrared photothermal (MIP) imaging is an exciting new tool for investigating metabolism as it is well resolved in time and space and is compatible with small, non-disruptive vibrational probes which can be used to follow metabolic pathways. Researchers have successfully employed MIP imaging with both isotopic and bioorthogonal labels to follow lipogenesis and protein synthesis. Isotope labels rely on mass differences to shift vibrational modes of newly synthesized biomolecules. Bioorthogonal probes with triple-bond character make use of the cell silent region to track metabolic pathways with high specificity. These vibrational probes have already been used to answer complex biological questions. For example, MIP and isotope labeling has revealed antibiotic resistance in single bacteria and demonstrated how palmitic acid causes buildup of toxic lipogenesis intermediates. Bioorthogonal labels were applied to track enzyme activity across organisms, revealing interactions between caspases and phosphatases during apoptosis. Moving forward, similar strategies can be used to follow nucleic acid and carbohydrate metabolism. Future directions also include multiplexing of MIP with other techniques, following single labeled proteins though metabolism, and tracking drug breakdown.

</details>

## Climate, atmosphere and Earth

### [De-noising and Signal Separation in GRACE-type Temporal Gravity Data Using Deep Learning](https://arxiv.org/abs/2612.24248)
*Betty Heller-Kaikov, Marius Schlaak, Roland Pail et al.* · `physics.geo-ph` · arXiv:2612.24248v1 · relevance 0.06

- **In one sentence**: A multi-channel U-Net deep-learning model is trained on simulated signals and noise to jointly de-noise unfiltered GRACE-FO Level 2B gravity data and separate terrestrial water storage, ice mass and barystatic sea level components in one step.
- **In plain words**: Satellites that measure tiny changes in Earth's gravity can reveal where water and ice are moving, but their raw data is noisy and mixes several signals together. This paper trains a neural network on simulated examples so it can pick out the noise and split the data into water on land, ice melt and sea level change in a single step. Tested on 2020 satellite data, it cut noise over the open ocean by 63-96% compared with a standard smoothed version of the data.
- **Why it matters**: Conventional processing smooths away small-scale detail and relies on physical background models whose errors carry into the results, so a method that separates signals directly could be useful for future gravity missions. The text reports agreement with established products at large scales, but it is a single test year and the claimed gains in detail and Greenland localization are as reported by the authors, not independently checked.
- **Background needed**: - GRACE and GRACE-FO are twin satellite missions that map monthly changes in Earth's gravity field, which reflect mass moving around (water, ice, air).
- Level 2B data are the processed gravity fields before final gridding; Level 3 products are further processed maps.
- Terrestrial water storage (TWS): total water on land, including soil moisture, groundwater, snow and lakes.
- Barystatic sea level: global sea level change from adding or removing mass from oceans.
- Smoothing filters (such as VDK) reduce noise but also blur small features.
- U-Net: a neural network architecture that learns spatial patterns in images, here maps of mass change; supervised training means learning from examples with known answers.
- Earth System Model: a computer simulation used to generate realistic synthetic signals for training. · level: research-level

<details><summary>Original abstract</summary>

Time-variable gravity data from the Gravity Recovery and Climate Experiment (GRACE) and its successor GRACE Follow-On (GRACE-FO) contain many superimposed mass change signals and strong correlated noise. Conventional processing suppresses the noise by smoothing filters and removes non-targeted signals using physical background models. Since filtering leaves residual noise and attenuates small-scale signals, and background model errors propagate to the extracted target signal, we explore an alternative strategy based on deep learning (DL) that jointly de-noises the data and separates the individual signals. The multi-channel U-Net algorithm co-estimates the noise together with terrestrial water storage (TWS), ice mass and barystatic sea level signals from unfiltered GRACE-type Level 2B data in one step, relying on pattern recognition in the space domain. The characteristic spatial patterns of each component are learned through supervised training on signals from the ESA Earth System Model and a numerically simulated noise component including the main error sources of monthly GRACE solutions. Tested on unfiltered GRACE-FO Level 2B data from 2020, the trained algorithm reduces open-ocean noise amplitudes by 63-96 % compared to VDK-filtered solutions. The predicted signal components are consistent with established Level 3 products at large spatial scales and in the time domain, while preserving more signal energy for TWS features of 440 km half-wavelength and smaller and better localizing intra-annual ice mass changes in Greenland than corresponding GravIS Level 3 products. Trained on suitable simulated noise patterns, the algorithm could also be applied to data of future satellite gravity missions.

</details>

### [Isolating Predictable Subduction Dynamics from Noise using Physics-Based Filtering](https://arxiv.org/abs/2612.23277)
*Victoria Keane, Thomas Poulet, Manolis Veveakis* · `physics.geo-ph` · arXiv:2612.23277v1 · relevance 0.04

- **In one sentence**: The paper extends a thermo-poro-mechanical model of slow slip, uses it as a physics-based filter on GNSS displacement records from eleven subduction margins, and reports on cycle timing, forecasting, and depth-dependent coupling to earthquakes.
- **In plain words**: Slow slip events are slow, silent movements of tectonic plates that release strain over days to months rather than seconds, and they are tracked by GPS-type stations (GNSS) that measure ground displacement. This paper applies a physics-based model of how water released from rock drives these cycles as a filter to GPS records from eleven subduction zones around the world. The authors report that the timing of the slow slip cycles they pick out matches published recurrence intervals, that shallow slow slip is followed by somewhat more nearby small earthquakes during releases, and that deep slow slip shows little such response.</parameter>
<parameter name="why">Slow slip is one of the main ways subduction zones release stress, and knowing when it happens and how it links to earthquakes bears on seismic hazard. The text reports correlation and forecast comparisons, but it is a single study and the broader claims (a single model describing slow slip worldwide, and depth controlling seismic coupling) would need independent testing before being relied on.</parameter>
<parameter name="background">- Subduction zone: a place where one tectonic plate slides beneath another, often producing large earthquakes.
- Slow slip event: a slow fault movement lasting days to months that produces little shaking.
- GNSS: satellite-based positioning (such as GPS) used to measure ground movement precisely over time.
- Dehydration reactions: water released from minerals as the plate sinks, which can change fault friction and drive cycles.
- Physics-based filter: a signal-processing step that uses a physical model, rather than a generic smoothing rule, to separate the predictable part of a signal from noise.
- Recurrence interval: the typical time between repeated events.
- Thermo-poro-mechanical model: a model coupling heat, fluid pressure in pore spaces, and rock mechanics.</parameter>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Slow slip events within subduction zones offer a unique window into the physics underlying plate dynamics. The subducting plate drives dehydration reactions in the fault, causing cyclical slip and observable surface displacements. We extend a thermo-poro-mechanical model of this process as a physics-based filter and apply it, with the same two physical modes, to eleven subduction margins: Hikurangi and Kapiti/Manawatu (New Zealand); Cascadia (USA/Canada); Cook Inlet (USA); Boso, the Bungo Channel, and Yaeyama (Japan); Guerrero and Oaxaca (Mexico); Nicoya (Costa Rica); and Manta (Ecuador). We calibrate the filter in Cascadia, where slow slip follows a single regular mode, and in Hikurangi, where it alternates between two and the transitions align with nearby M5+ earthquakes. The transitions are picked from GNSS displacement alone, and where the threshold is stable their spacing matches published slow slip recurrence, from half a year in Yaeyama to more than six years in the Bungo Channel (correlation 0.99 across seven margins). Where slow slip is shallow, brittle earthquakes near the slow slip patch are 1.2-1.3 times more frequent during releases, and, where it is deep, we see no brittle response, except a weak one in the Bungo Channel. In Hikurangi, forecasts from the filtered phase space anticipate the release and reloading of the following year, and across margins they reproduce the amplitude and recurrence of the slow slip cycle better than a conventional smoothing filter. A single physical model thus describes slow slip worldwide, anticipates its cycles, and shows how depth controls its coupling to seismicity.

</details>

## Cosmology

### [The Warm Cosmological Collider: An Open Effective Field Theory Approach](https://arxiv.org/abs/2612.24112)
*Wenqi Yu, Ching Fong, Bowei Zhang et al.* · `hep-th` · arXiv:2612.24112v1 · relevance 0.13

- **In one sentence**: The paper extends the Open Effective Field Theory of Inflation to fluctuation-dissipation relations beyond Gaussian order, then computes the scalar power spectrum and bispectra to predict how a massive particle coupled to a thermal bath during inflation would imprint a cosmological collider signal.
- **In plain words**: The paper asks whether the early universe, during its rapid expansion (inflation), had a hot environment that could make signs of heavy particles easier to see in the pattern of primordial fluctuations. The authors model a heavy particle that keeps exchanging energy with such a warm bath, and work out the predicted statistical patterns in the fluctuations. Their main finding, based on their calculations, is that thermal fluctuations can strengthen the particle's signal compared with predictions for a vacuum, while dissipation (energy loss to the bath) shifts its oscillation frequency and weakens correlations between widely separated scales.
- **Why it matters**: If correct, the predicted signals give concrete targets for searches in the Cosmic Microwave Background, the leftover light from the early universe, for heavy particles and for hot conditions during inflation. The text is a theoretical study and does not report observational data, so its relevance to real measurements remains to be tested.
- **Background needed**: - Inflation: a very brief phase of extremely rapid expansion in the early universe that seeded the later structure of galaxies.
- Primordial non-Gaussianity: deviations from perfectly random (Gaussian) patterns in early fluctuations; the bispectrum measures correlations among three fluctuations and is one way to detect such deviations.
- Cosmological collider: the idea that heavy particles present during inflation leave oscillating imprints in these correlations, because they can be produced in pairs and their energy is not fully lost.
- Thermal bath / warm inflation: a scenario in which the expanding universe's fields are in a hot, locally equilibrated environment that continuously adds fluctuations.
- Open effective field theory: a framework for describing a system (here a particle) that exchanges energy with an environment, so it can lose or gain energy rather than evolving in isolation.
- Fluctuation-dissipation relation: a link between random noise from an environment and how strongly a system is damped by it; here extended beyond the simplest (Gaussian) level.
- Power spectrum: a measure of how fluctuation strength varies with scale. · level: research-level

<details><summary>Original abstract</summary>

Primordial non-Gaussianities can reveal how fluctuations were generated during inflation and which particles participated in their evolution. A thermal bath, as in warm inflation, supplies additional fluctuations and can enhance massive-particle signals suppressed in the vacuum. Imposing local thermal equilibrium on the environment, we derive fluctuation-dissipation relations beyond Gaussian order in the Open Effective Field Theory of Inflation and compute the scalar power spectrum and bispectra. Our main phenomenological result is the cosmological collider signal of a massive particle interacting continuously with the bath. Thermal fluctuations can substantially enhance the signal relative to vacuum predictions, while dissipation changes its oscillation frequency and suppresses correlations between widely separated scales. The signal thus carries information about both the massive particle and the properties of its environment. These results provide new targets for Cosmic Microwave Background searches for dissipative non-Gaussianities and tests of thermal environments during inflation.

</details>

### [Nonlinear Scales in Luminal Horndeski II: Introducing PyREFT](https://arxiv.org/abs/2612.23424)
*Dani de Boe, Stan Verhoeve, Alessandra Silvestri* · `astro-ph.CO` · arXiv:2612.23424v1 · relevance 0.13

- **In one sentence**: PyREFT is a Python code that computes nonlinear matter power spectra for Vainshtein-screened luminal Horndeski modified-gravity theories by combining the halo-model reaction framework with one-loop perturbation theory, and checks it against N-body simulations for two model families.
- **In plain words**: Astronomers map how matter clumps together across the universe, and modified-gravity theories predict slightly different clumping patterns than standard gravity. This paper presents a software tool, PyREFT, that predicts those patterns on small and medium scales, where the simple equations stop working and detailed approximations are needed. The authors compare its predictions with large computer simulations of the universe and report agreement at the 1% level for scales up to about 0.4 h per Mpc, and 2% up to about 0.8 h per Mpc, with 3–5% deviations at smaller scales near 1–3 h per Mpc.
- **Why it matters**: Future galaxy surveys will need accurate theory predictions to test whether gravity departs from Einstein's theory, and this tool aims to provide them for a specific class of modified-gravity models. It is a follow-up to an earlier paper in the series, and its usefulness depends on how well the stated accuracy holds for other models and survey analyses, which the text does not establish.</problem>
<parameter name="background">- Lambda-CDM: the standard cosmological model with dark energy as a cosmological constant and cold dark matter.
- Matter power spectrum: a measure of how strongly matter clusters at different spatial scales; the main observable compared with galaxy surveys.
- Modified gravity / Horndeski theories: general classes of alternative gravity theories with extra scalar fields; "luminal" means gravitational waves travel at the speed of light.
- Vainshtein screening: a mechanism that hides the extra gravitational force inside dense regions such as galaxies and the Solar System.
- Nonlinear scales: small scales where density fluctuations have grown large, so linear theory fails and perturbation theory or simulations are needed.
- Halo model and one-loop perturbation theory (SPT / EFTofLSS): analytic methods for approximating clustering on nonlinear scales.
- N-body simulations: computer simulations of gravitating particles used as the reference "truth".
- Einstein–Boltzmann solver: software that computes linear cosmological perturbations, such as CLASS or CAMB.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Precision tests of gravity with large-scale structure require accurate predictions for the nonlinear matter power spectrum beyond $\Lambda$CDM. We present PyREFT, a Python implementation of the halo-model reaction framework, which combines spherical collapse and the halo model with one-loop perturbation theory. The reaction calculation is decoupled from its inputs: the background, linear perturbations, and linear power spectrum can be computed internally for benchmark models or supplied externally (e.g., by an Einstein--Boltzmann solver), while the one-loop spectrum can be provided by an external code, supporting both standard perturbation theory (SPT) and the effective field theory of large-scale structure (EFTofLSS). The current implementation targets Vainshtein-screened luminal Horndeski theories in both the EFTofDE and covariant formulations. Comparisons with $N$-body simulations of the cubic Galileon and EFTofDE $\alpha_i\propto\Omega_{\rm DE}$ models show agreement at the $1\%$ level for $k\lesssim0.4\,h\,{\rm Mpc}^{-1}$ and at the $2\%$ level for $k\lesssim0.8\,h\,{\rm Mpc}^{-1}$, with deviations of $3$-$5\%$ at $k\sim1$-$3\,h\,{\rm Mpc}^{-1}$.

</details>

## Galaxies

### [The Milky Way as a "Phantom Galaxy": A Bubble-Dominated Disk Sculpted by Stellar Feedback and the Origin of the Radcliffe Wave](https://arxiv.org/abs/2612.23162)
*Tao Wang, Haibo Yuan, Bingqiu Chen et al.* · `astro-ph.GA` · arXiv:2612.23162v1 · relevance 0.15

- **In one sentence**: The paper argues, from a high-precision 3D dust extinction map, that the Milky Way's solar-neighbourhood gas is dominated by 33 superbubbles carved by massive-star feedback, and that the Radcliffe Wave is a projected blend of several such bubbles rather than a single coherent oscillation.
- **In plain words**: The paper looks at the gas and dust near the Sun and asks whether it forms a smooth disk or is instead full of bubbles blown open by dying-young massive stars. The authors map 33 large bubbles that break through the disk and argue that the long wave-like gas structure called the Radcliffe Wave is what you see when several of these bubbles line up along one line of sight. The text is a single abstract-level summary, so the details of the map and the method are not shown here.
- **Why it matters**: If correct, it would change how the local gas structure of the Milky Way is interpreted, shifting weight from large-scale waves toward feedback from stars. The text does not show how strongly the bubble interpretation is favoured over wave models, so that comparison should be checked in the full paper.
- **Background needed**: - The interstellar medium is the thin mix of gas and dust between stars in a galaxy.
- Stellar feedback means the energy and momentum that massive stars release (winds, radiation, supernovae), which can push gas outward and form bubbles.
- A superbubble is a very large cavity in gas, typically hundreds of light-years across, blown out by many stars working together.
- Dust extinction maps measure how much starlight is dimmed by dust along each line of sight, which lets astronomers reconstruct 3D gas structure.
- The Radcliffe Wave is a roughly kiloparsec-long, undulating band of dense gas near the Sun, first described as a wave-like structure.
- Density waves and gravitational instabilities are competing theories for large spiral-arm and gas patterns in galaxies.
- NGC 628, the "Phantom Galaxy," is a nearby spiral whose bubble-filled disk was imaged by JWST. · level: research-level

<details><summary>Original abstract</summary>

The large-scale spatial distributions and kinematic properties of stars in spiral galaxies are successfully explained by theories of density waves and gravitational instabilities that operate within the underlying galactic gravitational potential. However, the extent to which stellar feedback -- defined as the injection of energy and momentum by massive stars -- regulates the structure and kinematics of the interstellar medium on kiloparsec scales remains a fundamental open problem. Here, we reveal that the Milky Way's interstellar medium is fundamentally bubble-dominated, akin to the "Phantom Galaxy" (NGC 628) as observed by JWST, rather than being a smoothly structured disk. Using a high-precision three-dimensional dust extinction map, we present a census of 33 superbubbles breaking through the Galactic disk within the solar neighbourhood, demonstrating that stellar feedback has fragmented the disk into a network of voids and shells. This new panorama provides a unified and natural framework for interpreting the origin of apparent kpc-scale oscillating gas structures. We show that the enigmatic Radcliffe Wave, along with other similar wave-like features, is not a coherent galaxy-scale oscillation but a projected composite of several superbubbles, whose alternating opening directions produce the observed undulating morphology and kinematics. Furthermore, we illustrate that such Radcliffe-Wave-like structures are common throughout the solar neighbourhood, emerging generically wherever lines of sight intersect multiple superbubbles. Our results demonstrate that stellar feedback constitutes the dominant mechanism shaping the local gaseous structure of the Milky Way, regulating the organisation of the interstellar medium and exerting a central influence on the dynamics and evolution of the Galactic ecosystem.

</details>

### [Expedited growth of intermediate-mass black holes fed by repeated tidal disruption of stars](https://arxiv.org/abs/2612.23485)
*Yanlong Shi* · `astro-ph.GA` · arXiv:2612.23485v1 · relevance 0.14

- **In one sentence**: A loss-cone study of how a dense-cluster intermediate-mass black hole grows through repeated tidal disruptions of stars, including the effect of a gas envelope built from the debris, with implications for early supermassive black hole seeds and JWST "little red dots."
- **In plain words**: The paper asks how a medium-sized black hole, sitting in the crowded core of a star cluster in the early universe, can keep growing by swallowing stars that wander too close and get torn apart. The authors model the rate at which stars feed the black hole, including the gas cloud that the torn-apart stars leave behind. They report that this gas cloud can raise the feeding rate by roughly 3 to 5 times, and that the channel is efficient for small black holes but not for later growth into the largest ones.
- **Why it matters**: Growing the first black hole seeds is a key open question in how supermassive black holes formed, and the paper offers a seed-growth route that needs no external gas supply. The possible link to the "little red dots" seen by JWST is suggestive, but the text only says the envelope resembles some proposed models, so that connection is not established here.
- **Background needed**: - Black hole seeds: the first black holes, thought to be the starting points for supermassive black holes that exist very early in the universe.
- Intermediate-mass black hole (IMBH): a black hole of roughly a thousand to a hundred thousand times the Sun's mass, between stellar and supermassive sizes.
- Tidal disruption event (TDE): a star pulled apart by a black hole's gravity, producing a flash of light.
- Loss-cone: the set of stellar orbits that pass close enough to the black hole to be swallowed; the calculation counts how many stars enter it.
- Eddington limit: the maximum brightness/accretion rate at which radiation pressure balances gravity; "super-Eddington" means feeding faster than this.
- Globular cluster and mass segregation: dense clusters of old stars, where heavier stars tend to sink toward the centre.
- Little red dots: compact, red sources seen by JWST in the early universe, whose nature is still debated. · level: research-level

<details><summary>Original abstract</summary>

Intermediate-mass black holes (IMBHs) at high redshift are candidate ``seeds'' of supermassive black holes (SMBHs). Dense globular clusters can be the environment for IMBH formation, where runaway stellar and black hole collisions may ultimately produce a central IMBH. We investigate how efficiently such an IMBH can grow through repeated tidal disruption events (TDEs), and how this growth is affected by a gaseous envelope built up from the debris of disrupted stars. We perform loss-cone calculations of the rate at which stars feed the IMBH, considering the self-built gaseous envelope. Gas friction and tidal capture dominate over two-body relaxation for tightly bound orbits. For a $10^3$--$10^4\,\rm M_\odot$ IMBH in our fiducial cluster model, the mass-feeding rate is $\sim 10^{-4}\,\rm M_\odot\,yr^{-1}$ without gas and increases by a factor of $\sim 3$--5 when the envelope mass is comparable to the IMBH mass. Stars more massive than the mean stellar mass dominate the mass supply. Strong mass segregation and binaries can raise the mass-feeding rate. The resulting accretion is super-Eddington for $M_{\rm BH}\lesssim 10^4\,\rm M_\odot$ but sub-Eddington for $M_{\rm BH}\sim 10^7\,\rm M_\odot$. If stars captured by the envelope are ablated, the observable TDE rate is suppressed by a factor of $\sim 3$--6. Repeated TDEs, aided by a self-built gaseous envelope, can grow IMBHs rapidly in dense high-redshift nuclear star clusters without any external gas supply, but this channel is inefficient for the later growth of SMBHs. The resulting dense, optically thick, quasi-spherical envelope around a super-Eddington IMBH resembles some proposed models of the JWST ``little red dots.''

</details>

## Exoplanets and planetary science

### [Constraining the planet formation environment through planet population synthesis I. Comparing different evolutionary models of viscous disc evolution](https://arxiv.org/abs/2612.23139)
*Sebastiano Ledda, Diego Turrini, Eugenio Schisano et al.* · `astro-ph.EP` · arXiv:2612.23139v1 · relevance 0.15

- **In one sentence**: Compares how two viscosity-driven protoplanetary disc evolution models, one with steady and one with non-steady gas and dust drift, change the planet populations produced by a pebble-accretion-then-gas-accretion formation model.
- **In plain words**: This paper asks how much the choice of model for how a young planet-forming disc of gas and dust evolves affects the kinds of planets that form in simulations. The authors run planet formation simulations using two different disc models and compare the resulting planets. They find that the non-steady disc model creates regions where dust is relatively more concentrated, which speeds up planet growth and changes the final masses and locations of planets.
- **Why it matters**: Population synthesis models are used to compare simulated planets with the observed planet census, so a modelling choice that shifts the outcome matters for how those comparisons are read. The authors conclude that one disc model is not enough to reproduce the observed diversity, though the text itself does not show how well either model matches real observations.
- **Background needed**: - Protoplanetary disc: the rotating disc of gas and dust around a young star, where planets form.
- Population synthesis: running many simulated planet formations to build a simulated population to compare with observed exoplanets.
- Viscous disc evolution: the gas slowly spreads and drifts inward as it loses angular momentum through internal friction (viscosity).
- Pebble accretion: a growing planet captures small drifting dust particles ("pebbles") efficiently.
- Dust-to-gas ratio: how much solid material there is per unit of gas; enhancements help pebbles clump and accrete faster.
- Gas giant: a planet with a thick hydrogen-helium envelope, like Jupiter.
- Migration: a planet's orbit changing as it interacts with the surrounding disc. · level: research-level

<details><summary>Original abstract</summary>

Planet population synthesis models aim to reproduce the observed population of planets, but are challenged in capturing its full diversity. We investigate the impact of the adopted evolutionary disc models on the planet populations they produce. We adopted two viscosity-driven disc models characterised by (i) a steady accreting flow, where the disc accretion flow is constant in radius but changes with time and where gas and dust drift at the same rate, and (ii) a non-steady accretion flow that also varies with time but where gas and dust drift due to their own mutual interactions. In our planet formation model, planets form first through pebble accretion and then by gas accretion while migrating in the disc. We found that non-steady discs develop dust-to-gas ratio enhancements that boost pebble accretion, resulting in different final planet masses and locations compared to steady models, where dust-to-gas ratio enhancements are absent. The core masses increase with the initial location of the planetary seeds in steady discs, but this trend is broken by seeds forming in non-steady discs. Consequently, the latter form gas giants with similar core masses, but different formation histories. Non-steady discs are less capable of forming planets within $10-600$ M$_{\oplus}$ than steady models. Within the framework of pebble accretion, the adopted disc evolutionary models have a strong effect on the emerging planet population and imprint specific signatures on the final population of planets, especially in the gas giant population. The properties of the planets formed in non-steady discs cover regions in the parameter space that are different from those of steady models. We conclude that a single disc model is insufficient to reproduce the complete observed population of planets and that the disc-model-induced signatures should be taken into account in population synthesis models.

</details>

### [The Geoscience and Observables of Hot Rocky Exoplanets](https://arxiv.org/abs/2612.23114)
*Jacob Lustig-Yaeger, Claire Marie Guimond, Hannah Diamond-Lowe et al.* · `astro-ph.EP` · arXiv:2612.23114v1 · relevance 0.08

- **In one sentence**: A review linking JWST observational constraints on hot rocky exoplanets, especially those around small M-dwarf stars, to the geology of planetary surfaces, including differentiation, melting, crust formation, and space weathering.
- **In plain words**: This is a review article about small, hot rocky planets orbiting small, dim stars. The authors ask what their surfaces might be made of, and whether they keep any air, using the James Webb Space Telescope as the main tool. Early results point toward airless or very thin-atmosphere worlds, though clear evidence of thicker atmospheres has been hard to get.
- **Why it matters**: Whether these planets keep atmospheres is a central open question for rocky planets, and the review ties it to surface geology in a way that suggests what JWST should look for next. The text does not show how settled these ideas are, so the value depends on how well future observations test them.
- **Background needed**: - Exoplanet: a planet orbiting a star other than the Sun.
- Transit and secondary eclipse: methods that measure light passing through a planet's atmosphere or light blocked as the planet goes behind its star.
- M-dwarf: a small, cool, dim star, the most common type in the galaxy.
- Secondary atmosphere: a gas envelope built up after a planet forms, from volcanic outgassing, rather than one captured from the nebula.
- Igneous differentiation and melt fraction: how a molten rocky body separates into layers and how much of its rock is liquid.
- Basalt: the dark volcanic rock that makes up much of Earth's and the Moon's surfaces.
- Cosmic shoreline: a hypothesized boundary, based on a planet's mass and star's strength, that separates planets able to keep atmospheres from those that cannot.
- Space weathering: changes to surface material caused by radiation and tiny impacts over time. · level: research-level

<details><summary>Original abstract</summary>

The launch and early success of the James Webb Space Telescope (JWST) have opened the first practical observational window into the atmospheres and surfaces of rocky exoplanets. In the near term, the most accessible targets are warm to hot rocky planets that transit small M-dwarf stars, for which transmission spectra, secondary eclipses, and phase curves can probe the presence or absence of substantial secondary atmospheres. Early JWST observations have produced strong evidence for airless or thin-atmosphere rocky worlds, while robust detections of secondary atmospheres around small M-dwarf planets remain challenging. In this review, we connect these observational constraints to the geoscience of rocky planetary surfaces. We discuss how igneous differentiation, melt fraction, host-star chemical diversity, crustal evolution, and space weathering shape plausible exoplanet surfaces, with Earth-like secondary crusts emerging as a likely common outcome but not the only possible surface state. We review how JWST can test key hypotheses for hot rocky planets, including mapping the cosmic shoreline in M-dwarf systems and assessing whether basaltic surfaces are common. Finally, we highlight the laboratory, Solar System, and observational advances needed to interpret the emerging population of hot rocky worlds.

</details>

## High-energy astrophysics

### [Weighing a young pulsar and its Be companion with Gaia DR4, VLBI, and pulsar timing](https://arxiv.org/abs/2612.24397)
*J. Mold\'on, M. Rib\'o, J. C. A. Miller-Jones et al.* · `astro-ph.HE` · arXiv:2612.24397v1 · relevance 0.14

- **In one sentence**: Joint fit of Gaia DR4 epoch astrometry of the Be star LS 2883 and VLBI pulsar positions, with the pulsar timing orbit held fixed, gives dynamical masses for both components of the eccentric gamma-ray binary PSR B1259-63/LS 2883 and a distance of about 2.2 kpc.</one_liner>
<parameter name="plain">A young radio pulsar (a spinning neutron star left by a supernova) orbits a rapidly spinning hot star, and the pair is known to emit gamma rays. This paper weighs both objects by measuring how each one wobbles around their shared centre of mass, using precise sky-position data from Gaia and radio telescopes. The authors find the hot star is about 13.8 solar masses and the pulsar about 1.37 solar masses, with the star much less massive than an earlier spectroscopic estimate.</plain>
<parameter name="why">Dynamical masses are a direct test of models for how massive stars rotate and how neutron stars are born, which is why the pair is useful. The authors say the main uncertainty is a tentative correction to Gaia's parallax (distance-from-angle) zero point, which shifts the masses by 7-8%, so the result depends on that correction being right.</precisely>
<parameter name="background">- Pulsar: a rapidly spinning neutron star, the dense core left after a supernova; its orbit is tracked by precise radio timing.
- Be star: a hot, fast-spinning star surrounded by a gas disc that can hide its spectrum.
- Mass function and inclination: timing gives only part of the orbit; measuring the star's own wobble on the sky (astrometry) fixes the mass ratio and orbit tilt, and so the individual masses.
- Gaia DR4 and VLBI: Gaia is an ESA sky-mapping satellite; VLBI (very long baseline interferometry) links radio telescopes across the globe to measure positions very precisely.
- Parallax zero point: a small systematic offset in Gaia's distance-from-angle measurements that must be corrected before converting to distance.
- Core-collapse supernova: the collapse of a massive star's core that forms a neutron star.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

The eccentric gamma-ray binary PSR B1259-63/LS 2883 pairs a young, non-recycled pulsar with a rapidly rotating Be star. Their dynamical masses test models of rotating massive-star atmospheres, binary evolution, and neutron-star birth masses, but pulsar timing and radio astrometry track only the pulsar and leave the mass ratio and individual masses degenerate. We jointly fit Gaia DR4 epoch astrometry of LS 2883 and published VLBI positions of the pulsar, holding the pulsar timing orbit fixed and accounting for the Gaia parallax zero-point correction. Measuring both reflex orbits yields the mass ratio and inclination, which together with the timing mass function give both component masses. We obtain $M_\star = 13.8^{+1.2}_{-1.1}\,M_\odot$ for LS 2883 and $M_{\rm p} = 1.37^{+0.15}_{-0.14}\,M_\odot$ for the pulsar, with mass ratio $10.10^{+0.81}_{-0.70}$, inclination $149.25^{+0.97}_{-0.99}{}^\circ$, and distance $2.226^{+0.055}_{-0.053}$ kpc. The largest identified systematic, the tentative Gaia parallax zero-point, shifts both masses by 7-8% and the distance by 3% for a $\pm 0.015$ mas change. LS 2883 lies near the low-mass end of late-O dwarfs, well below the earlier spectroscopic estimate, yet its published luminosity, rescaled to this distance, is comparable to a $17\,M_\odot$ dwarf. The joint orbit predicts a stellar radial-velocity semi-amplitude of $4.59 \pm 0.34$ km s$^{-1}$. Independent of the disc-veiled spectroscopic surface gravity, this mass and distance constrain rotating-atmosphere and SED models of a Be star in a post-supernova binary, including whether its high luminosity arises from disc emission, rapid rotation, or mass transfer from the pulsar progenitor. The mass of the young, non-recycled pulsar approximates its birth mass and lies within core-collapse predictions. The predicted radial-velocity amplitude sets the precision required for future optical spectroscopy.

</details>

### [No Evidence for Kick-Induced Spin in the Observed Pulsar Population](https://arxiv.org/abs/2612.23570)
*Zheng Li, Zhi-Qiang You, Xiaojin Liu et al.* · `astro-ph.HE` · arXiv:2612.23570v1 · relevance 0.14

- **In one sentence**: A Bayesian population-synthesis test of a stochastic natal-kick model finds that observed pulsar periods and transverse velocities (77 isolated pulsars, 47 young ones) do not require a kick-induced contribution to birth spin.
- **In plain words**: When a massive star collapses into a neutron star, the newborn star may be pushed in one direction (a "kick") and may also spin at a particular rate. This paper asks whether those two properties are physically linked, using measured spin periods and sideways speeds of pulsars. The authors find that a model where the kick sets the spin fits the data about as well as one without that link, so the data give no sign that such a link exists.
- **Why it matters**: Birth spin and natal kick affect how supernova explosions are modeled, so a clear observational reference matters for simulations. The text does not say how strongly this result constrains those simulations, so its wider impact is unclear.
- **Background needed**: - Pulsar: a rapidly spinning neutron star left after a core-collapse supernova, emitting regular radio pulses.
- Spin period: time between pulses; young pulsars are often fast spinners.
- Natal kick: the velocity a neutron star gains at birth, likely from asymmetry in the explosion.
- Transverse velocity: the sideways speed across the sky, measured from parallax and proper motion.
- Characteristic age: an estimate of age from spin-down; 10 million years or less here counts as "young."
- Population synthesis: simulating many pulsars with assumed parameters and comparing with observed populations.
- Maximum likelihood and Bayesian information criterion (BIC): ways to compare models, with BIC penalizing extra parameters. · level: research-level

<details><summary>Original abstract</summary>

Quantifying the physical relation between pulsar spin and natal kick is important for understanding asymmetries in core-collapse supernovae. We develop a stochastic natal-kick model in which the contributions to pulsar spin and velocity accumulate through multiple independent impulses rather than a single off-center kick. Using a Bayesian population-synthesis analysis, we model the joint distribution of observed periods and transverse velocities for 77 isolated pulsars with high-precision parallax measurements, together with a subsample of 47 young objects with characteristic ages $\tau_c \le$ 10 Myr. For both samples and all tested configurations, models with and without kick-induced spin yield nearly identical maximum likelihoods. Because including this contribution adds four parameters, the Bayesian information criterion favors the model without it. The data therefore do not require a kick-induced spin contribution, indicating no observational preference for a coupling between birth spin and natal-kick magnitude. This result provides a reference for core-collapse supernova simulations investigating the role of natal kicks in setting neutron-star birth spins.

</details>

## Stars and the Sun

### [XPOB3: A catalog of 1 million OB stars in the Galactic Disk from Gaia DR3 XP spectrophotometry and 3D dust maps](https://arxiv.org/abs/2612.24882)
*Alexander Laroche, Joshua S. Speagle, Maria R. Drout* · `astro-ph.GA` · arXiv:2612.24882v1 · relevance 0.10

- **In one sentence**: XPOB3 is a catalog of about 1.04 million OB-type stars in the Galactic Disk, derived from Gaia DR3 XP low-resolution spectrophotometry, parallaxes and 3D dust maps, with empirically calibrated effective temperatures validated against SDSS-V, LAMOST and IACOB.
- **In plain words**: Hot, massive stars (the "OB" class) are rare and short-lived, and until now there were few large lists of them in the Milky Way's disk. This paper uses low-resolution light-spectrum data from the Gaia satellite, together with maps of interstellar dust, to identify about a million such stars and estimate their temperature, brightness, distance and related properties. Compared with the SDSS-V survey, the authors report the selection is 95% pure and 96% complete above 12,000 K, though the disagreement is concentrated near the 10,000 K boundary used to define the class.
- **Why it matters**: A catalog this large, roughly sixteen times the size of the previous largest spectroscopic sample of Galactic OB stars according to the authors, could support studies of massive star evolution, star formation and supernova rates, and nearby young star groups. The authors also suggest it can serve as the starting sample for finding stripped helium stars left after binary interaction, though that search is described as future work.
- **Background needed**: - OB stars: very hot, luminous, massive stars (roughly 10,000 K and above, with masses several times the Sun's).
- Gaia DR3 XP spectra: low-resolution spectra of about two hundred million stars' light, from the Gaia space telescope's third data release.
- Effective temperature (Teff): the surface temperature of a star, which sets its colour and spectral type.
- Extinction and 3D dust maps: interstellar dust dims and reddens starlight; maps of its distribution in 3D are needed to correct brightness and colour and estimate distance.
- Isochrones: theoretical curves of brightness versus temperature for stars of a given age, used to infer mass and age for single stars.
- Binary stars: pairs of stars that can interact and change each other's properties; the paper notes these are hard to spot with XP spectra and flags candidates instead.
- Validation against spectroscopic surveys (SDSS-V, LAMOST, IACOB): comparison with independent, more detailed measurements to test accuracy. · level: research-level

<details><summary>Original abstract</summary>

OB stars live fast and furiously, shape galaxy evolution, trace star formation, and usually experience binary interaction. We present XPOB3, a catalog of OB-type stars in the Galactic Disk, built from Gaia DR3 XP spectrophotometry, parallaxes and 3D dust maps. We derive extinction, intrinsic brightness, color and distance, with data-driven templates. We calibrate and validate $T_{\rm eff}$ empirically with SDSS-V, LAMOST and IACOB. We also estimate mass, age, and luminosity from single-star isochrones, but we flag binary star candidates, although OB binaries are difficult to detect with XP. Relative to SDSS-V, we are 95% pure and 96% complete above 12 kK, with disagreement concentrated at the definitional 10 kK boundary. Our catalog contains 1,035,489 OB-type stars, $\sim$16$\times$ bigger than the largest spectroscopic sample of Galactic OB stars to date, reaches $G=17.65$ and inherits the Gaia selection function. We provide highlights for the wide range of science our catalog will enable, from massive star evolution, to disk flaring, to star formation and supernova rates, to nearby OB associations. Binary-stripped helium stars more massive than 1.6 $M_\odot$ should be bright enough to enter the catalog, so XPOB3 is the parent sample for a future search for Galactic stripped stars. Parameters for all 6,791,798 fitted stars are publicly available (doi:10.5281/zenodo.25023736; code: https://github.com/AlexanderLaroche/XPOB3), and we will apply our method to Gaia DR4.

</details>

### [Enhanced Mass Loss in Off-Axis Stellar Collisions Involving Terminal-Age Main-Sequence Stars](https://arxiv.org/abs/2612.24725)
*Julian Leon Saling, Michela Mapelli, M. Paola Vaccaro et al.* · `astro-ph.SR` · arXiv:2612.24725v1 · relevance 0.10

- **In one sentence**: High-resolution SPH simulations show that off-axis collisions between a 60 solar-mass terminal-age main-sequence primary and lower-mass companions unbind far more mass than existing semi-analytical prescriptions predict, while zero-age collisions match them.
- **In plain words**: Dense star clusters sometimes see stars crash into each other, and these crashes can make bright "blue straggler" stars or seed heavy black holes. This paper uses detailed computer simulations of such crashes involving very massive stars near the end of their hydrogen-burning life. It finds that when the collision is glancing rather than head-on, a surprisingly large share of the material, up to about a quarter of the total, can be flung off, far more than the simple formulas used in cluster models predict.
- **Why it matters**: Cluster simulations that track these collisions rely on formulas calibrated on low-mass stars, so this result suggests they may misjudge how much mass is lost in collisions involving massive, evolved stars. That matters for predicting the stars and black holes that such collisions produce, though the text alone does not show how large the effect is in full cluster models.
- **Background needed**: - Main-sequence star: a star fusing hydrogen into helium in its core; zero-age (ZAMS) means just starting this phase, terminal-age (TAMS) means near its end.
- Blue straggler: a star that appears younger and hotter than its neighbours in a cluster, often thought to form from mergers.
- Intermediate-mass black hole: a black hole of roughly hundreds to thousands of solar masses, between stellar and supermassive sizes.
- N-body simulation: a computer model tracking the gravitational motion of many stars in a cluster.
- Smoothed-particle hydrodynamics (SPH): a simulation method that represents gas as moving particles to model fluid flow and collisions.
- Mass ratio q: companion mass divided by primary mass.
- Impact parameter: the offset of a collision path from head-on; zero is head-on.
- Parabolic encounter: a close pass on an unbound, just-barely-capturing trajectory.
- Critical velocity: the spin speed at which a star's surface would begin to shed material from rotation. · level: research-level

<details><summary>Original abstract</summary>

Stellar collisions are frequent in dense star clusters and may produce blue stragglers and intermediate-mass black hole progenitors. $N$-body cluster simulations usually treat these events with sticky-sphere approximations or fitting formulae calibrated on collisions between low-mass main-sequence stars, and the mass loss from collisions involving massive, evolved stars is poorly constrained. We present high-resolution smoothed-particle hydrodynamics (SPH) simulations of collisions of a $60\,\mathrm{M}_\odot$ primary at zero-age (ZAMS) or terminal-age (TAMS) main sequence with secondaries of the same age. We explore mass ratios $0.2\leq q\leq1$ (ZAMS) and $0.01\leq q\leq0.6$ (TAMS) in head-on and off-axis (with impact parameter $\xi=0.2$) parabolic encounters. We find that ZAMS collisions eject less than $5\%$ of the total mass, consistent with established semi-analytical prescriptions for mass loss. In contrast, off-axis collisions with TAMS primaries behave very differently, unbinding up to $\sim 24\%$ of the total stellar mass in collisions with low-mass companions ($q\simeq0.2$), up to a factor of $\sim20$ more than predicted by previous semi-analytical formulas. Existing prescriptions severely underestimate the mass loss of these off-axis encounters, and fail at describing its trend with $q$. This enhanced mass loss proceeds in two phases: repeated close encounters, each dynamically ejecting material from the system, followed by a gradual mass loss phase after coalescence, likely sustained by rotation, angular momentum transport, and thermal pressure support from spiral shock heating. The remnants of TAMS-primary collisions have extended envelopes and rotate up to $60\%$ of the critical velocity in their central regions.

</details>

## Chemical physics

### [Planar counter-examples to the convexity conjecture of electronic structure theory: A step toward experimental realisation of a surprising phenomenon](https://arxiv.org/abs/2612.19320)
*Tim Gould, Andrew C. Burgess, David D. O'Regan et al.* · `physics.chem-ph` · arXiv:2612.19320v1 · relevance 0.12

- **In one sentence**: This paper proposes planar molecular and atomic systems, including a (LiCl)2(O2)2(CS2)2 supramolecular complex and 34 atom-based candidates, as counter-examples to the convexity conjecture in electronic structure theory, and reports several unusual associated features.
- **In plain words**: The paper concerns a long-held rule in quantum chemistry: removing an electron from a molecule or atom should always cost more energy than adding one gains. A recent study by Gonzales and Ayers reported the first electronic counter-examples to this rule. The authors report that several flat (planar) systems, including a specific LiCl/O2/CS2 complex and 34 atom-based candidates, also appear to break it.
- **Why it matters**: If confirmed, such systems would test whether quantum "super selection" rules hold, and the flat geometry is suggested to make an experimental test feasible through optical tweezing. The text does not show experimental results, so the practical relevance remains to be established.
- **Background needed**: - Ionization energy: energy needed to remove an electron from a system.
- Electron affinity: energy gained when a system adds an electron.
- Convexity conjecture: the long-standing assumption that ionization energy always exceeds electron affinity.
- Size-consistency (energy extensivity): the principle that identical separated subsystems should have additive energies when combined.
- Super selection rules: principles that forbid quantum superpositions between certain classes of states.
- Optical tweezing: using focused laser light to trap and move small particles.
- Negative fundamental gap: a situation where the energy gap between ionization and affinity has the opposite sign from usual.
- Quasiparticles such as trions and pentons: collective excitations made of several bound electrons and holes. · level: research-level

<details><summary>Original abstract</summary>

A foundational principle in physical sciences is that replicating a system should not change its properties. In the quantum theory of molecules this feature is known as "size-consistency" and is closely tied to a long-standing "convexity conjecture", namely that the energy required to remove an electron from a molecular system is always greater than the energy gained by adding one. Very recent work by Gonz\'ales and Ayers [J. Phys. Chem. Lett. 17, 9, 2524-2529 (2026)] has provided the first electronic counter-examples to the convexity conjection, which had previously survived intensive experimental and theoretical scrutiny since Mendeleev's pioneering work in the 1860s. Here, we reveal the existence of multiple planar counter-examples, in the form of a (LiCl)$_2$(O$_2$)$_2$(CS$_2$)$_2$ supra-molecular complex, as well as 34 additional candidates based on atoms. Importantly, such planar counter-examples provide a stringent test of quantum super selection rules in an experimentally favourable setting, because the planar structure makes them amenable to optical tweezing and they macroscopically differ depending on whether super selection holds. These convexity-violating systems also exhibit many unusual features, including negative fundamental gaps, trion and penton quasiparticles, negative generalized exciton binding energy, and violation of size-consistency, i.e., of energy extensivity.

</details>

### [The Phase Diagram of Piecewise-Linearity-Based Optimal-Tuning Outcomes in Dielectric-Screened Range-Separated Hybrid Functionals](https://arxiv.org/abs/2612.23615)
*Slater T. Bakenhaster, Barry D. Dunietz* · `physics.chem-ph` · arXiv:2612.23615v1 · relevance 0.08

- **In one sentence**: The paper maps how optimal tuning of dielectric-screened range-separated hybrid functionals behaves across the short-range exact-exchange weight and dielectric constant, and finds a critical weight at which finite tuning and piecewise linearity coincide.
- **In plain words**: Computational chemists use approximate equations, called density functionals, to predict how electrons are arranged in molecules, and these approximations have a known flaw that makes their energies wrong when electrons are added or removed. This paper studies a method that adjusts a tuning parameter in these equations for molecules sitting in a solvent-like medium with a set dielectric constant. It maps out when that tuning works, when it fails, and when it blows up, and finds one special mixing value where the different routes to a good tuning agree.
- **Why it matters**: Getting electron removal and addition energies right matters for predicting ionization, redox behavior and optical properties of molecules in solution. The text reports that four separately derived criteria give the same critical mixing value, which suggests a structural rule rather than a coincidence, but the text does not show how far the result extends beyond the systems studied.
- **Background needed**: - Density functional theory (DFT): a common way to compute molecular electron structure from an approximate energy formula.
- Self-interaction error: a spurious effect where an electron partly interacts with itself, distorting energies.
- Piecewise linearity: the ideal behavior in which energy varies in straight-line segments as electron count changes between whole numbers; the exact-theory expectation.
- Range-separated hybrid functional: a functional that mixes in exact exchange differently at short and long distances.
- Optimal tuning: choosing the range-separation parameter so that frontier orbital energies match electron removal and addition energies.
- Polarizable continuum model (PCM): represents a solvent as a uniform dielectric material around the molecule; the dielectric constant measures how strongly it screens charges.
- Exact-exchange weight (alpha): the fraction of exact exchange mixed into the short-range part of the functional. · level: research-level

<details><summary>Original abstract</summary>

Mitigating self-interaction error (SIE) and recovering piecewise linearity (PWL) of the total energy remain central challenges in the development of density functional approximations. Optimally tuned range-separated hybrid (RSH) functionals address these challenges through frontier-orbital alignment with electron removal and addition energies. In dielectric environments described by the polarizable continuum model (PCM), dielectric-screened RSH (SRSH) functionals mitigate the collapse of the optimal range-separation parameter encountered with conventional RSH functionals. Yet the physical principles underlying optimal-tuning behavior remain unclear. We investigate SRSH-PCM optimal tuning as a function of the short-range exact-exchange weight $\alpha$ and dielectric constant $\varepsilon$, identifying, in addition to the familiar finite optimal-tuning and collapse regimes, a previously unreported blow-up regime of the range-separation parameter $\omega$. The resulting phase diagram identifies a critical weight $\alpha_c$ at which finite optimal tuning is achieved across dielectric environments. This value agrees with those obtained independently from minimization of the frontier-orbital alignment error with respect to the exact-exchange weight in the global-hybrid limit, minimization of the SRSH-PCM tuning error, and recovery of PWL. The agreement among these four values establishes a characteristic $\alpha_c$ determined by the molecular system and functional rather than the dielectric environment. These findings demonstrate the central role of PWL in minimizing the tuning error and defining the boundaries between tuning regimes.

</details>

## Materials science

### [Machine-learning inference of high-order moir\'e modulations in van der Waals heterostructures](https://arxiv.org/abs/2612.24694)
*Liwei Jing, Ale\v{s} Cahl\'{\i}k, Ziying Wang et al.* · `cond-mat.mtrl-sci` · arXiv:2612.24694v1 · relevance 0.09

- **In one sentence**: A plane-wave model of how primary lattice wavevectors combine into higher-order moiré periodicities in van der Waals heterostructures, implemented in the open-source package mylattice and paired with neural networks that infer model parameters from synthetic-trained STM image analysis of epitaxial samples.
- **In plain words**: Stacking two-dimensional crystal layers at a slight mismatch creates large repeating patterns called moiré patterns, and when several length scales overlap the patterns can become layered and hard to read. This paper offers a method to describe these nested patterns mathematically and to fit the model's parameters to scanning tunneling microscope images using neural networks trained on simulated images. The authors report that the approach recovers high-order moiré modulations in real STM scans of epitaxially grown heterostructures.
- **Why it matters**: Moiré patterns are a main way researchers tune electronic behavior in stacked 2D materials, so an automated way to identify complicated patterns in microscope data could speed up characterization. The text does not show how broadly the method generalizes beyond the samples examined, so its wider impact is unclear.
- **Background needed**: - Van der Waals heterostructure: layers of two-dimensional crystals (such as graphene or transition-metal dichalcogenides) stacked on each other, held by weak forces.
- Moiré pattern: a large-scale interference pattern produced when two periodic lattices are slightly mismatched or rotated.
- Higher-order moiré modulation: a longer-period pattern arising from combinations of the basic periodicities, like beats between several rhythms.
- Wavevector / Fourier spectrum: a way of describing a repeating pattern by its spatial frequencies; peaks in the spectrum mark its periodicities.
- Scanning tunneling microscopy (STM): an instrument that maps a surface's electronic structure atom by atom, producing images.
- Charge density wave: a periodic modulation of electron density in a material, one of the length scales mentioned.
- Neural network trained on synthetic data: a machine-learning model taught with simulated images, then applied to real measurements. · level: research-level

<details><summary>Original abstract</summary>

Moir\'e superlattices serve as a powerful tool for engineering emergent quantum phenomena in stacked two-dimensional materials. When several intrinsic length scales coexist, such as different atomic lattices or charge density wave phases, the resulting spatial patterns often display complex higher-order moir\'e modulations whose identification and interpretation remain challenging. Here, we introduce a general methodology to characterize the hierarchy of spatial modulations that emerge in vdW heterostructures. A plane-wave formalism captures how primary lattice wavevectors combine into higher-order periodicities, with the weights of all orders set by two physical parameters: the strength of the nonlinear response and the interlayer coupling. We implement it in the open-source package \emph{mylattice}, which computes the exact Fourier spectrum of the model, and combine it with neural networks trained on synthetic scanning tunneling microscopy (STM) images to infer the parameters of the model directly from measured scans. Applied to STM images of epitaxially grown vdW heterostructures, the framework uncovers the high-order moir\'e modulations arising from the interplay of multiple length scales, enabling automated fine characterization of moir\'e-engineered materials.

</details>

### [Electron-phonon scattering and thermal transport in hcp Mg and the Mg-Zn-Y W phase](https://arxiv.org/abs/2612.24558)
*Nonoka Mikita, Takao Tsumuraya* · `cond-mat.mtrl-sci` · arXiv:2612.24558v1 · relevance 0.07

- **In one sentence**: First-principles calculation of electron-phonon scattering and Boltzmann-transport electronic and lattice heat conduction in hcp Mg and the Heusler-type W phase of Mg-Zn-Y alloys, with a decomposition attributing the W phase's lower electronic conductivity to its smaller weighted mean-square electron group velocity.
- **In plain words**: This paper studies how heat moves through two solid parts of a magnesium alloy: pure hcp magnesium and a secondary crystal phase called the W phase, which forms when zinc and yttrium are added. The authors used computer quantum-mechanical calculations to estimate how fast electrons carry heat and how strongly they bump into vibrations of the crystal lattice. They report that the W phase has fewer available electrons near the energy level that matters, yet its electrons scatter more strongly, and that electrons carry most of the heat in both phases.
- **Why it matters**: Heat conduction in magnesium alloys affects how they are processed and used, and the work breaks that behavior down phase by phase. The text does not say how these numbers compare with measurements or with full alloy behavior, so its practical reach is uncertain.
- **Background needed**: - Magnesium alloys are metals made of several crystal phases; each phase can conduct heat differently.
- hcp: hexagonal close-packed, a common way atoms stack in a crystal.
- Heusler-type phase: an ordered crystal structure with a specific atomic arrangement.
- Fermi level: the highest electron energy occupied at low temperature; properties near it dominate conduction.
- Density of states (DOS): how many electron states exist at each energy; a "pseudogap" is a dip in it.
- Phonons: quantized lattice vibrations; electrons scatter off them, which limits electrical and heat flow.
- Boltzmann transport theory: a standard framework for computing how carriers move under gradients.
- First-principles (density-functional) calculations: simulations built from basic quantum mechanics, without fitted experimental inputs. · level: research-level

<details><summary>Original abstract</summary>

Understanding thermal transport in individual intermetallic phases helps clarify heat conduction in multiphase Mg alloys. We investigate electronic and lattice thermal transport in hexagonal close-packed (hcp) Mg and the Heusler-type W phase in Mg-Zn-Y alloys using first-principles calculations and Boltzmann transport theory. Electronic relaxation times are determined from electron-phonon scattering using density-functional perturbation theory and Wannier interpolation. Despite its lower electronic density of states (DOS) near the Fermi level due to a pseudogap, the W phase shows higher electron-phonon scattering rates near the Fermi level than hcp Mg, which is consistent with stronger coupling to low-frequency phonons. Electronic heat conduction dominates in both phases. A thermal-transport-weighted decomposition shows that the lower electronic thermal conductivity of the W phase relative to hcp Mg is mainly due to its smaller weighted mean-square electron group-velocity component. Its lower DOS and shorter relaxation time also contribute.

</details>

## Soft matter and polymers

### [Formation of hexagonal binary crystals in additive hard disk mixtures](https://arxiv.org/abs/2612.24359)
*Appala Naidu Rayavarapu, Navid Panchi, Michael Engel et al.* · `cond-mat.soft` · arXiv:2612.24359v1 · relevance 0.08

- **In one sentence**: Event-driven molecular dynamics simulations study how a two-dimensional binary hard-disk mixture spontaneously forms the H2 hexagonal binary crystal, and how it competes with one-component hexagonal phases and may nucleate via non-classical, metastable-intermediate pathways.
- **In plain words**: This paper looks at how a flat layer of two sizes of hard, non-overlapping discs can organize itself into a regular crystal with two kinds of particles. The authors simulated this on a computer and report that the ordered crystal forms on its own only under certain conditions, such as equal numbers of each size and a near-ideal size ratio. At intermediate densities, the mixture instead tends to form simpler single-type crystals first, which slows or blocks the ordered phase.
- **Why it matters**: Predicted binary crystals are hard to get to form in simulation, so knowing when and how they actually appear helps guide experiments with colloids and granular materials. The text suggests a link to entropy-driven self-assembly and non-classical nucleation, but it does not show how far these findings extend beyond this idealized 2D model.
- **Background needed**: - Hard disks: idealized 2D particles that cannot overlap and interact in no other way; their arrangement is driven only by packing and entropy.
- Packing fraction: the share of a surface covered by the discs; higher means more crowded.
- Binary mixture: a system with two particle sizes or types.
- Crystal phases: ordered arrangements, such as hexagonal lattices, that differ in how the two species are arranged.
- Event-driven molecular dynamics: a simulation method that advances the system from one particle collision to the next.
- Nucleation: the initial formation of a small ordered cluster that grows into a crystal; "non-classical" pathways involve intermediate states beyond the simple one-step picture.
- Colloids: tiny particles suspended in a fluid, often used as models for atoms. · level: research-level

<details><summary>Original abstract</summary>

The hard disk model is a foundational system for understanding two-dimensional phase behavior. Its extension to binary mixtures introduces additional structural complexity and kinetic constraints that hinder the formation of ordered phases. Although geometric constructions predict a variety of binary crystals at high densities, these phases often fail to self-assemble in simulations due to slow dynamics and competing phase separation. Here, we investigate the spontaneous formation of the H$_2$ hexagonal binary hard disk crystal in additive mixtures using event-driven molecular dynamics. We show that crystallization is highly sensitive to thermodynamic conditions, requires long equilibration, and is facilitated by particle swap moves. Despite its high packing fraction, the H$_2$ crystal forms spontaneously at equimolar composition and near-ideal size ratio but is kinetically hindered at intermediate densities by the formation of competing one-component hexagonal phases. Our results identify the conditions under which H$_2$ binary crystals spontaneously form and show that their emergence can proceed through non-classical nucleation pathways involving metastable intermediates. These findings offer new insights into entropy-driven self-assembly in two-dimensional mixtures and inform strategies for realizing complex order in colloidal and granular materials.

</details>

### [Local Wave Representation of Nonlocal Stress in Hard-Sphere Fluids](https://arxiv.org/abs/2612.23200)
*Yury A. Budkov, Yan A. Maliavko, Nikolai N. Kalikin* · `cond-mat.soft` · arXiv:2612.23200v1 · relevance 0.07

- **In one sentence**: The paper derives an exact local wave-based expression for the nonlocal stress in Rosenfeld's fundamental measure theory of hard-sphere fluids, using a double-curl potential with a compactly supported bilinear kernel that avoids inverting the Laplacian.
- **In plain words**: The paper concerns how to compute the internal pressure inside a fluid made of hard spheres, such as a colloid, where the force at one point depends on particles some distance away. The authors rewrite this spread-out ("nonlocal") stress as a local quantity built from wave-like fields, so it can be evaluated at each point rather than summed over distant pairs. They report that the result gives the same net forces as before and that the full pressure field can be reconstructed faster in their colloid tests.
- **Why it matters**: Getting an accurate local stress field for dense fluids matters for simulating and designing colloidal and soft materials, and the text claims a speed gain on benchmarks. The text does not say how large the speed gain is or how the method performs beyond the cases shown, so its wider usefulness is unclear from this abstract alone.
- **Background needed**: - Fluid pressure/stress: a tensor describing forces across an imagined surface inside a material.
- Hard-sphere fluid: a model where particles are impenetrable spheres; a standard model for colloids.
- Density functional theory: computing a fluid's free energy from its density, then deriving forces from it.
- Fundamental measure theory (Rosenfeld): a specific free-energy functional for hard spheres, built from geometric measures of the particle shapes.
- Nonlocal vs local: a nonlocal quantity depends on the field over a finite range, not just at one point.
- Stress gauge freedom: different mathematically valid stress expressions can give the same forces; the paper uses this freedom.
- Laplacian and kernel: the Laplacian is a differential operator; a kernel is a weighting function in an integral; a compactly supported kernel is zero outside a finite range. · level: research-level

<details><summary>Original abstract</summary>

We derive an exact local representation of nonlocal stress in Rosenfeld's fundamental measure theory. A constrained free-energy variation gives a symmetric pressure tensor whose nonlocal part is a radial integral of products of derivatives of direct and adjoint wave fields. An explicit double-curl potential with a compactly supported bilinear kernel relates the wave and chord tensors without inversion of the Laplacian. This construction exploits stress gauge freedom while preserving mechanical balance. Colloid benchmarks demonstrate equal net forces and faster full-field reconstruction.

</details>

## AI for chemistry and materials

### [Spatiotemporal observation of quantum coherent energy transfer in a single donor-acceptor molecular pair](https://arxiv.org/abs/2612.24529)
*Caiyun Chen, Michele Pisarra, Giulio Cerullo et al.* · `physics.chem-ph` · arXiv:2612.24529v1 · relevance 0.19

- **In one sentence**: Using a scanning tunneling microscope to place a single platinum phthalocyanine (donor) and a single zinc phthalocyanine (acceptor) molecule at controlled distances, the authors report femtosecond-scale quantum coherent oscillations of excitation energy between them, with the period tuned by changing the spacing.
- **In plain words**: Plants and solar cells move energy between molecules very quickly, and whether quantum wave-like effects play a role in that motion has been debated. This paper studies a single pair of molecules, placed a controlled distance apart with a microscope tip, and tracks how an energy packet sloshes back and forth between them on a timescale of tens to hundreds of femtoseconds (quadrillionths of a second). Moving the molecules closer shortened the period of this back-and-forth motion from about 100 fs to about 70 fs.
- **Why it matters**: Direct, real-space and real-time observation of wave-like energy transfer between two individual molecules speaks to a long-standing question about how light-harvesting and charge-transfer processes work. The text does not show how far the findings generalise to bulk materials or devices, so the connection to applications is unverified.
- **Background needed**: - Energy transfer: an excited molecule passing its excitation energy to a neighbouring molecule, which is central to photosynthesis and organic solar cells.
- Exciton: a bound pair of an excited electron and the hole it left behind; it acts as the carrier of the excitation energy.
- Quantum coherence: a state in which wave-like phases are maintained, so the system oscillates rather than hopping incoherently.
- Scanning tunneling microscope (STM): an instrument with a sharp tip that can image and manipulate single molecules on a surface.
- Femtosecond (fs): 10^-15 seconds; ultrashort laser pulses are used to start and probe these dynamics.
- Phthalocyanines: flat, dye-like organic molecules containing a metal atom (here Pt or Zn). · level: research-level
- Matched keywords: molecule, molecular

<details><summary>Original abstract</summary>

The quantum coherent mechanism of charge and energy transfer in photophysical processes in nature has been hotly debated; nonetheless, it is difficult to investigate and establish in lossy bulk phase molecular systems. Here, we demonstrate direct real space-time probing of intermolecular energy transfer between a single donor (platinum phthalocyanine, PtPc) and a single acceptor (zinc phthalocyanine, ZnPc) molecule, where the separations between the molecules were precisely controlled in a scanning tunneling microscope (STM). Long-lived quantum coherent oscillations between the excited states of the donor-acceptor molecules, lasting as much as ~800 fs, were measured with typical periods of ~70 fs. Underlying these oscillations were also the excitonic coherences (quantum beatings) of both molecules (~2 fs), corroborating the wavelike exciton-mediated energy transfer between them. Excitons launched by ultrashort laser pulses oscillate between the molecules, leading to coherent transfer of the electronic excitation energy between them. Reducing the intermolecular separation from ~2.1 nm to ~1.4 nm provided a knob for modulating the period of wavelike energy transfer from ~100 fs to ~70 fs. Direct experimental access to the phase of the energy transfer oscillations and the spectral amplitude of the involved electronic states enabled us to reconstruct the excitonic wavepacket motion between the molecules.

</details>

### [Molecular Polarizabilities and Raman Activities in Optical Cavities from Linear-Response Coupled-Cluster Theory](https://arxiv.org/abs/2612.24181)
*Szabolcs G\'oger, Laurenz Monzel, Stella Stopkowicz* · `physics.chem-ph` · arXiv:2612.24181v1 · relevance 0.19

- **In one sentence**: The paper extends linear-response coupled-cluster theory to molecules inside polarized and unpolarized optical cavities, computing frequency-dependent polarizabilities and Raman activities that include electron and electron-photon correlation.
- **In plain words**: Molecules placed inside a tiny optical cavity, a pair of mirrors that traps light, can have their light-scattering behavior changed by the trapped light. This paper develops a quantum-chemistry method to calculate how a molecule's response to light (its polarizability) and its Raman signal, which is the light it scatters at shifted colors, change under such confinement. For N2, HF and CO, the authors report that the changes to Raman activity are slight in the static limit, but tuning the cavity near the laser markedly increases Raman activity even without an electronic resonance of the bare molecule.
- **Why it matters**: Cavity-controlled molecular properties are an active research direction, and this offers a way to compute them with a high-accuracy method. The text does not compare against experiments or other methods, so its practical significance for cavity spectroscopy or materials design is something to judge from the full paper.
- **Background needed**: - Polarizability: how easily a molecule's electron cloud is distorted by an electric field; it sets how strongly the molecule responds to light.
- Raman activity: how strongly a vibration changes the polarizability, which determines whether it shows up in Raman scattering.
- Optical cavity: two mirrors that trap light at a chosen frequency; the trapped photons couple strongly to molecules, forming hybrid light-matter states called polaritons.
- Polariton 'Rabi splitting': the energy gap that opens when light and matter states mix strongly.
- Coupled-cluster theory: a high-accuracy quantum-chemistry method for electron correlation; 'linear response' extends it to how systems respond to small perturbations such as light.
- Pre-resonance: the situation where a laser frequency is close to, but not at, a resonance, boosting the signal. · level: research-level
- Matched keywords: molecule, molecular

<details><summary>Original abstract</summary>

We extend linear-response coupled-cluster theory to molecules coupled to polarized and unpolarized optical cavities, enabling the analytic calculation of frequency-dependent dipole--dipole polarizabilities including electron and electron--photon correlation. Polaritonic states appear as poles of the dynamic polarizability: Rabi splittings can be read off from their positions and transition strengths from their residues. Off resonance, the dipole self-energy contracts the electron density and lowers the polarizability, an effect partly offset by electron--photon correlation. The reduction is strongest along the cavity polarization, which renders the polarizability anisotropy tunable. In the static limit, these changes alter the Raman activities of diatomic N2, HF and CO molecules only slightly. Tuning the cavity close to the laser, however, brings the photon-like polariton into pre-resonance with the laser and markedly enhances the Raman activities, without any electronic resonance of the bare molecule.

</details>

## Biochemistry

⚠️ Fetch failed: HTTP Error 503: Service Unavailable

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

⚠️ Fetch failed: HTTP Error 503: Service Unavailable

## Neuroscience

⚠️ Fetch failed: HTTP Error 503: Service Unavailable

## Genetics and genomics

### [Survivorship bias in single-cell CRISPR perturbation studies](https://www.biorxiv.org/content/10.64898/2026.12.13.773773v1)
*Tran, T. H. L.; Nguyen, T. V.* · `genomics` · bioRxiv doi:10.64898/2026.12.13.773773 v1 · relevance 0.10

- **In one sentence**: Single-cell CRISPR interference screens sample only the cells that survive knockdown of essential genes, which appears to weaken measured transcriptional responses and can inflate dose-response ("buffering") labels for those genes.
- **In plain words**: Researchers use gene-silencing tools to switch off genes in cell populations and then read the activity of every cell. When the silenced gene is needed for cells to grow, the cells that silenced it most thoroughly often die or divide less before they are measured, so the survivors are not a random sample. This paper measures how much that filtering distorts the results, using K562 cells sampled at day 6 and day 8 and several other cell lines.
- **Why it matters**: Many studies of how cells respond to losing essential genes rely on these single-cell screens, so a selection effect that shrinks the measured response could change which genes are judged to be buffered. The paper's authors recommend reporting cell loss and a selection bound alongside each result, which would help readers judge how much of a reported response reflects survival rather than biology.
- **Background needed**: - CRISPR interference (CRISPRi): a method that uses a modified Cas9 protein to switch a target gene down without cutting DNA.
- Single-cell screen: each cell is profiled individually (here, by its RNA), so one can see the response to each guide RNA.
- Essential gene: a gene a cell needs in order to grow or survive; knocking it down reduces cell numbers.
- Knockdown: how far the target gene's expression is reduced, reported here as a percentage.
- Transcriptional response: the change in which genes a cell is actively reading after a perturbation.
- Buffering: a cell compensating for a perturbation so that its output changes less than the knockdown would predict; dose-response methods are used to label this.
- Survivorship bias: conclusions drawn only from the things that survived a selection process.
- K562: a common human leukaemia-derived cell line used in screens. · level: research-level

<details><summary>Original abstract</summary>

Background: Single-cell CRISPR interference screens profile cells several days after a gene has been silenced. When the target gene is required for growth, cells with the most complete knockdown divide less or die before capture. This study aimed to measure this survivorship bias and to bound its contribution to the reported responses of essential genes. Results: In K562 cells screened with identical guides at day 6 and day 8, the downstream transcriptional response of the most essential quartile of genes at day 8 was 0.68 times its day 6 magnitude (95% confidence interval 0.64 to 0.74), compared with 0.91 for the least essential quartile. Their on-target knockdown fell from 76% to 63%, and a timecourse harvested on a single day reproduced this weakening in surviving cells. A trimming bound showed that, for the most essential genes, selective survival alone could explain a median of 13% to 99% of the transcriptional shift in five of seven screens across six cell lines, compared with 0% for non-essential genes. Genes labelled buffered by three dose-response methods showed a larger decrease in on-target knockdown between timepoints than other genes with the same essentiality. In a 24-hour drug atlas, cell numbers did not track independent viability measurements. Conclusions: Because single-cell CRISPR interference screens profile the cells that survive, they underestimate the downstream transcriptional responses of essential genes, and part of the dose-response labels assigned to these genes can reflect selection. Reporting cell depletion and a selection bound for each perturbation would separate response from selection.

</details>

### [Decoding B-Cell Malignancy Susceptibility Through Integrative 3D Epigenomics](https://www.biorxiv.org/content/10.64898/2026.12.12.773537v1)
*Lopez-Marti, P.; Robert-Finestra, T.; Medvedeva, G. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.12.773537 v1 · relevance 0.10

- **In one sentence**: Integrates a 3D gene-regulatory map of human B-cell differentiation with GWAS of seven B-cell malignancies using a new fine-mapping and gene-prioritization framework (epiCOGS), reporting more high-confidence candidate causal variants, 840 prioritized protein-coding genes, and new candidate susceptibility genes for pediatric B-ALL at the ERG locus.
- **In plain words**: Inherited risk for blood cancers that start in B-cells, a type of immune cell, mostly comes from small DNA differences in non-coding stretches that control when genes switch on, rather than in genes that code for proteins. This study combined a map of how genes are regulated as B-cells mature with large genetic association studies of seven such cancers. The authors report that their method found more likely causal variants than standard analysis and linked them to candidate target genes, including ETS2, PSMG1 and HMGN1 for childhood B-cell acute lymphoblastic leukemia.
- **Why it matters**: Most inherited cancer risk sits in regions that do not code for proteins, so pinpointing the causal variants and their target genes is a step toward understanding disease biology and possibly finding drug targets; the paper notes 89 of the prioritized genes are druggable. The text does not show whether the candidate genes will hold up clinically, and the authors describe their work as a foundation for clinical translation rather than a finished application.
- **Background needed**: - GWAS (genome-wide association study): scans many people's genomes to find DNA variants more common in people who have a disease.
- Fine-mapping: narrowing a region of association down to the most likely causal variant(s).
- Non-coding DNA and enhancers: stretches that do not make proteins but act like switches controlling which genes are active, in which cell types.
- 3D epigenomics: how DNA folds in the nucleus, which determines which enhancers contact which genes; this is why a variant may regulate a gene far away (here, a mean distance of about 187 kb).
- B-cell differentiation: the stages a B-cell passes through as it matures from an early precursor to a mature immune cell.
- Pediatric B-ALL: B-cell acute lymphoblastic leukemia, the most common childhood cancer.
- Druggable gene: a gene whose protein product could plausibly be targeted by a drug. · level: research-level

<details><summary>Original abstract</summary>

Inherited risk for B-cell malignancies (BCM) maps largely to noncoding regions, yet causal variants, target genes and developmental contexts remain poorly understood. Here, we integrated a gene-regulatory roadmap of human B-cell differentiation with genome-wide association studies of seven BCM using epiCOGS, a framework we developed for functional fine-mapping and gene prioritization. Compared with standard fine-mapping, our approach identified 1.4-fold more high-confidence candidate variants, refined credible sets, and prioritized novel variants that were subsequently functionally validated. Candidate causal variants were highly enriched in active enhancers at the normal cellular counterparts, but also showed unexpected enrichment at earlier B-cell differentiation stages. We prioritized 840 protein-coding genes, including 89 druggable ones, with a mean variant-to-gene distance of 187 kb, revealing challenges of proximity-based assignment. Across BCM, independent candidate causal variants and regulatory mechanisms converged on shared target genes, uncovering cross-disease convergence beyond variant-level pleiotropy. Finally, intronic variants at the ERG locus implicated ETS2, PSMG1, and HMGN1 as new candidate pediatric B-ALL susceptibility genes. Together, these findings illuminate the complex genetic architecture underlying BCM susceptibility and provide a foundation for its clinical translation.

</details>

## Cell and molecular biology

### [Comparing neural and mesenchymal stem cell-derived extracellular vesicles as a cell-free therapy for Alzheimer's disease](https://www.biorxiv.org/content/10.64898/2026.12.15.773975v1)
*Phelps, J.; Kalantarnia, F.; Orr, A. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.15.773975 v1 · relevance 0.14

- **In one sentence**: This study compares extracellular vesicles (EVs) from iPSC-derived mesenchymal stromal cells and neural stem cells, both from the same cell line, in cell models of Alzheimer's disease (PSEN2 mutation).
- **In plain words**: Researchers are exploring whether tiny fluid-filled bubbles released by stem cells, called extracellular vesicles, could be used as a cell-free treatment for Alzheimer's disease. This paper compared those bubbles from two types of stem-cell-derived cells, made from the same starting cell line. The two types had similar numbers of particles but differed in protein content and composition, and each affected test cells in some ways, with only partly overlapping effects.
- **Why it matters**: It tests whether the source of stem-cell vesicles changes what they do, which matters for choosing a therapy to develop. The text reports effects only in laboratory cell models, so it does not show whether either source would help patients.
- **Background needed**: - Extracellular vesicles (EVs): small membrane-wrapped particles that cells release, carrying proteins and other molecules between cells.
- Cell-free therapy: a treatment using a cell's secreted products rather than the living cells themselves.
- Induced pluripotent stem cells (iPSCs): adult cells reprogrammed to an early stem-like state, which can then be turned into other cell types.
- Mesenchymal stromal cells (MSCs) and neural stem cells (NSCs): two different cell types derived from iPSCs.
- Alzheimer's disease: a brain disease involving amyloid-beta protein buildup; PSEN2 is a gene whose mutation can cause it.
- Brain endothelial cells line blood vessels in the brain; astrocytes are support cells in the brain.
- Occludin and Claudin-5 are proteins that help seal junctions between endothelial cells.
- Nanoparticle tracking analysis, mass spectrometry: lab methods for counting particles and identifying proteins. · level: research-level

<details><summary>Original abstract</summary>

Stem cell-derived extracellular vesicles (EVs) are being investigated as potential cell-free therapeutics for Alzheimer's disease (AD). However, studies outlining the differences between EVs from distinct stem cell sources remain limited. This study compared EV-enriched fractions from human induced pluripotent stem cell (hiPSC)-derived mesenchymal stromal cells (MSCs) and neural stem cells (NSCs) generated from the same hiPSC line. EV fractions were characterized by nanoparticle tracking analysis, transmission electron microscopy, multiplex protein analysis, and mass spectrometry. EV fractions from the two sources had similar particle concentrations but differed in total protein content, recovery of EV-associated proteins, and protein composition. Their effects were evaluated in two hiPSC-derived PSEN2-mutant AD models: brain endothelial cells exposed to lipopolysaccharide and astrocytes exposed to amyloid-{beta} oligomers. Both modulated selected cellular responses. In brain endothelial cells, both EV fractions increased Occludin expression and reduced membrane damage, while only NSC-EV fractions increased Claudin-5. In astrocytes, both altered A{beta}-associated morphological responses, whereas only MSC-EV fractions significantly reduced oxidative nucleic acid damage. These findings demonstrate that parental cell source influences EV characteristics and biological effects, with potentially complementary functions, supporting further evaluation of both sources for AD therapeutic development.

</details>

### [A combinatorial code for Cajal-Retzius cell specification in human cerebral organoids](https://www.biorxiv.org/content/10.64898/2026.12.13.773689v1)
*Ramis-Bravo, E.; Salmon, I.; Sgualdino, F. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.13.773689 v1 · relevance 0.14

- **In one sentence**: Using immunostaining and single-cell RNA sequencing, the authors characterize Cajal-Retzius (CR) cell heterogeneity in human cerebral organoids and compare it with human fetal brain and organoid reference atlases, reporting a previously unreported progenitor state and three subpopulations marked by TP73, MEIS2, PBX3 and NFIX.
- **In plain words**: The paper looks at a rare group of early brain cells, called Cajal-Retzius cells, that help organize the developing cerebral cortex. Because these cells are often labeled inconsistently in reference datasets, their identity in humans has been unclear. The researchers grew miniature brain-like tissue (organoids) from human cells, examined the cells' gene activity, and found the same kinds of cells, with several subtypes, in human fetal brain data.
- **Why it matters**: Clearer markers for these cells could make it easier to study human cortical development using organoids, which are a stand-in for tissue that is hard to obtain. The text does not show how these findings affect disease or treatment, so any link to clinical questions is unverified.
- **Background needed**: - Cerebral cortex: the outer layer of the brain involved in thinking and sensation, built during early development.
- Cajal-Retzius cells: among the first neurons born in the developing cortex; they secrete signals that guide how other neurons settle into place.
- Cerebral organoids: small three-dimensional tissue cultures grown from stem cells that partly mimic early brain structure.
- Single-cell RNA sequencing (scRNAseq): a method that measures which genes are active in each individual cell, used to sort cells into types and states.
- Immunohistochemistry: staining tissue with antibodies to see where specific proteins are present.
- Transcription factors (TP73, MEIS2, PBX3, NFIX): proteins that switch sets of genes on or off; the paper uses combinations of them as markers.
- Progenitor state: a cell that is not yet fully specialized but can give rise to specialized cells. · level: research-level

<details><summary>Original abstract</summary>

Cajal Retzius (CR) cells are one of the earliest born neurons during brain development and serve as key regulators of cortical organization. However, CR cell heterogeneity remains poorly characterized in humans, and their identity has remained ambiguous. Notably, this population is often misannotated in reference transcriptomic datasets. Here, we used immunohistochemistry and scRNAseq analysis to identify a CR population in human cerebral organoids and resolve CR population heterogeneity. We identify a previously unreported progenitor state in humans and three subpopulations distinguished by TP73, MEIS2, PBX3 and NFIX expression. We identify this CR cell population across human fetal brain and cerebral organoid atlases, where it shows strong transcriptional similarity to our identified CR cells and where similar CR subpopulation heterogeneity is resolved. Our results demonstrate that cerebral organoids recapitulate key features of human CR cells, including marker expression, heterogeneity, and transcriptional identity. Together, these results provide a comprehensive framework for studying human CR cells and their role in cortical development.

</details>

## Immunology and microbiology

### [A scalable cell line-derived MVA vaccine induces robust immunogenicity and confers protection against monkeypox virus in preclinical models](https://www.biorxiv.org/content/10.64898/2026.12.16.773191v1)
*Spring-Guisti, C.; Makhlouf, H.; Marchand, J.-B. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.16.773191 v1 · relevance 0.12

- **In one sentence**: Preclinical study comparing an MVA-based vaccine (TG-MVA_CL) made in a continuous avian AGE1.CR.pIX cell line against a chicken-embryo-fibroblast-made version and the licensed MVA-BN vaccine, for immunogenicity, protection against mpox virus clade Ia in mice and non-human primates, and safety.
- **In plain words**: Mpox has returned as a recurring public health threat, and smallpox preparedness still matters. This study asks whether a vaccine made in a continuous cell line, which can be easier to scale up and cheaper to produce than the traditional chicken-embryo cells, works as well as the conventional version. The authors report that in mice and monkeys the cell-line vaccine produced similar antibody and T-cell responses, similar protection against mpox virus, and a comparable safety profile.
- **Why it matters**: A manufacturing route that is scalable and less dependent on fertilised eggs could matter for how many doses can be made during an outbreak or for stockpiling. The text reports only preclinical (animal) data, so it does not by itself show how the vaccine performs in people.
- **Background needed**: - Mpox (monkeypox) is a viral disease related to smallpox; clade Ia is one of its viral lineages.
- MVA (Modified Vaccinia Ankara) is a weakened relative of vaccinia virus used as a smallpox/mpox vaccine; MVA-BN is the licensed version named here.
- Vaccines are grown in living cells; traditional MVA uses chicken embryo fibroblasts (cells from chick embryos), while this study uses a continuous avian cell line that can be grown in large, consistent batches.
- Neutralizing antibodies block a virus from infecting cells; T-cell responses are another arm of immunity.
- Preclinical means tested in animals (mice, non-human primates) before human trials. · level: research-level

<details><summary>Original abstract</summary>

The resurgence of mpox as a recurring public health threat and the persistent biodefence needs related to smallpox highlight the importance of scalable and cost-effective manufacturing platforms for vaccines against orthopoxviruses. Here, we evaluated TG-MVA_CL, a Modified Vaccinia Ankara (MVA) vaccine produced using the continuous avian AGE1.CR.pIX cell line, and compared its immunogenicity, efficacy, and safety with a conventional chicken embryo fibroblast (CEF) -produced counterpart (TG-MVA_CEF) and the licensed MVA-BN vaccine in preclinical models. In BALB/c mice all three vaccines developed similar levels of vaccinia virus (VACV)-specific neutralizing antibodies (Nab) and T-cells response. The vaccines induced comparable protection against a highly pathogenic monkeypox virus (MPXV) clade Ia in lethal challenge models in CAST/Ei mice and non-human primates (NHP). In NHP, all vaccinated animals exhibited markedly attenuated systemic viral burden in blood, a reduced number of lesions and developed broad and comparable vaccine-induced neutralizing and binding antibody responses against VACV and MPXV antigens as well as cellular immune response. Safety assessments, including clinical observations, local reactogenicity, hematology, and serum biochemistry, demonstrated a favorable and comparable safety profile across the three MVA-based vaccines, regardless of the manufacturing platform. Collectively, these findings demonstrate that transition of TG-MVA manufacturing to the AGE1.CR.pIX cell line preserves the immunogenicity, protective efficacy, and safety profile of the vaccine while providing a scalable production platform to support future mpox and smallpox preparedness.

</details>

### [High precision and frequency dietary intake and microbiome data from hematopoietic cell transplantation patients](https://www.biorxiv.org/content/10.64898/2026.12.14.773579v1)
*Jogia, W.; Dai, A.; Baichoo, M. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.14.773579 v1 · relevance 0.11

- **In one sentence**: A dataset pairing precisely recorded inpatient meal histories (9,419 meals, 622 food items, 173 patients) with 1,009 stool samples (320 also shotgun-sequenced) from people undergoing hematopoietic cell transplantation, with derived microbiome and nutrient tables.
- **In plain words**: Researchers followed patients in a hospital who were receiving a bone marrow or stem cell transplant, and recorded exactly what they ate under close supervision. They also collected many stool samples over time and analyzed the gut bacteria in them. The paper releases these linked diet and microbiome records so other scientists can study how food and medicines relate to gut microbes.
- **Why it matters**: Diet is a major known influence on gut bacteria, but studies have struggled to measure it accurately over time; this dataset is designed to address that gap. Its main value is as a shared resource for testing diet and diet-drug effects on microbes in patients whose gut communities change quickly, though the text itself does not report new findings about those effects.
- **Background needed**: - Gut microbiome: the community of bacteria living in the intestines, measured here from stool samples.
- 16S rRNA sequencing: a common, cheaper method that identifies which bacterial groups are present; shotgun metagenomics sequences all the DNA in a sample and gives more detail.
- Hematopoietic cell transplantation: a treatment replacing a patient's blood-forming cells, often for blood cancers; patients are hospitalized and their diet and drugs are tightly controlled.
- Diet categorization schemes: What We Eat in America and the Food and Nutrient Database for Dietary Studies, which group foods and estimate nutrient content.
- Relative abundance and diversity: how much of each bacterial type is present and how varied the community is.
- Replication rate: how fast bacteria are dividing, inferred from sequencing data. · level: intermediate

<details><summary>Original abstract</summary>

Diet is a well-appreciated source of variance in human gut microbiome compositions, yet quantification of diet-microbiome associations is limited in part by a lack of longitudinal, high-resolution datasets with precisely recorded meal information. Here, we provide dietary records and longitudinal microbiome samples from inpatients undergoing hematopoietic cell transplantation under close supervision. The data comprise 9,419 meals, representing 40,702 consumption events of 622 food items by 173 patients, together with 1,009 stool samples sequenced with 16S rRNA gene sequencing, 320 of which were also sequenced with shotgun metagenomics. We categorized eaten foods by two schemes: What We Eat in America and the Food and Nutrient Database for Dietary Studies, the latter of which imputes macro- and micronutrient content for each food item. We provide tables of microbiome samples including diversity metrics, relative abundance, metabolic pathway analysis, and inferred in situ replication rates, as well as patient metadata including medication exposures. Finally, we provide examples of how these data may be analyzed, enabling investigators to study diet and diet-drug interactions with microbial compositions in highly dynamic microbiomes of HCT patients.

</details>

## Cancer biology

### [Metastatic-state dependence on the NONO RNA-binding protein regulon drives metastatic angiogenesis in breast cancer](https://www.biorxiv.org/content/10.64898/2026.12.14.773800v1)
*Pinzaru, A. M.; Reinehr, A. M.; Santhanam, B. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.14.773800 v1 · relevance 0.08

- **In one sentence**: In a breast cancer progression model, the RNA-binding protein NONO is shown to be needed more by highly metastatic cells than by poorly metastatic isogenic counterparts, where it drives IGFBP2 and VEGFA expression and supports metastatic angiogenesis and outgrowth.
- **In plain words**: Cancer that has spread to distant organs depends on a small set of cellular control proteins that the primary tumour does not need as much. This study used pooled gene-knockout screens in mice and computer analysis of patient tumour data to find one such protein, NONO, which helps highly metastatic breast cancer cells switch on genes for growth factors that build blood vessels and support spread. Blocking NONO reduced metastasis more strongly in the highly metastatic cells than in their less aggressive relatives.
- **Why it matters**: The idea that advanced cancer cells become dependent on specific control proteins could point to treatments that target late-stage disease while sparing earlier cells. The text does not show whether NONO is a practical drug target or whether this holds in patients, so that remains open.
- **Background needed**: - RNA-binding proteins (RBPs): cell proteins that control which gene messages are processed, stabilised or translated after a gene is copied, without changing the DNA itself.
- Metastasis: spread of cancer from the original tumour to distant organs; the most lethal phase of the disease.
- Metastatic angiogenesis: growth of new blood vessels that let spreading cancer cells establish and grow in a new site.
- CRISPR screens: experiments that switch off many genes at once in a pooled population to see which ones a cell needs to survive or spread; "in vivo" means done inside living animals.
- Isogenic: cell lines genetically identical except for the trait under study, here their metastatic ability.
- IGFBP2 and VEGFA: signalling proteins that influence cell growth and blood vessel formation.
- Regulon: a group of genes controlled together by one regulator. · level: research-level

<details><summary>Original abstract</summary>

During cancer progression, rare cancer subpopulations acquire extreme transcriptional states enabling successive stages of metastasis. We hypothesized that as cancer cells traverse distinct microenvironmental niches, they become selectively dependent on post-transcriptional regulators for establishing expression programs that overcome stage-specific pressures. We identified gene modules regulated by specific RNA-binding proteins (RBPs) whose presence in tumor data associated with reduced breast cancer patient survival and performed in vivo pooled CRISPR screens targeting human RBPs in a breast cancer progression model. Integrating experimental and computational findings identified NONO as an RBP on which highly metastatic cells develop a state-dependent reliance. NONO depletion suppressed metastasis more effectively in highly metastatic cells than in isogenic poorly metastatic counterparts. NONO drove IGFBP2 and VEGFA expression, enhanced metastatic angiogenesis, and promoted metastatic outgrowth of disseminated cells. Such metastasis-specific regulons create emergent vulnerabilities in advanced disease, offering therapeutic precision against the most lethal phase of cancer.

</details>

### [Pan-lung cancer analysis using guided multi-omics factor analysis reveals cross-histology and within histology heterogeneity](https://www.biorxiv.org/content/10.64898/2026.12.10.772814v1)
*Amerifar, S.; Moslehi, Z.; Bogatyrova, O. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.10.772814 v1 · relevance 0.05

- **In one sentence**: A multi-omics factor analysis of 3,353 lung adenocarcinoma, squamous cell and small cell tumors, guided by gene sets, identifies molecular programs shared across histologies, including a neuroendocrine-high program linked to shorter survival and a tertiary-lymphoid-structure-like immune program linked to longer survival, with reproduction in 1,226 independent patients.
- **In plain words**: Lung cancers are traditionally sorted into types by how they look under a microscope, but tumors of the same type can differ a lot at the molecular level. The authors combined genetic and gene-activity data from thousands of patients and looked for groups of biological activity that cut across those microscope-based types. They found two patterns tied to outcome: one linked to fast-growing, immune-quiet tumors with poorer survival, and one linked to immune structures that were associated with longer survival.
- **Why it matters**: The work suggests that grouping lung tumors by molecular programs, not only by histology, may add useful prognostic information. The text reports that the findings held after adjusting for clinical factors, immune composition and treatment, but it does not show that these patterns should change how patients are treated.
- **Background needed**: - Histology: classification of tumor type by microscopic appearance (here, adenocarcinoma, squamous cell carcinoma, small cell lung cancer).
- Multi-omics: measuring several layers of biology at once, such as genomic mutations and gene expression (transcriptomic) profiles.
- Factor analysis: a statistical method that finds underlying patterns (factors) shared across many measured variables; "guided" here means gene sets were used to steer which patterns are found.
- Neuroendocrine: a cell type with nerve-like hormone-producing features; a high neuroendocrine program indicates such features are strongly active.
- Immune-cold: a tumor with few immune cells present.
- Tertiary lymphoid structure: organized clusters of immune cells that form inside or near a tumor.
- Prognostic: informative about likely outcome, not necessarily a cause or treatment target.
- Retrospective, real-world data: the clinical and survival data were collected from existing records rather than a prospective trial. · level: research-level

<details><summary>Original abstract</summary>

Histological classification guides lung cancer diagnosis and treatment but does not fully capture molecular heterogeneity within and across histologies. We analyzed genomic and transcriptomic tumor profiles alongside real-world clinical, treatment, and survival data from 3,353 patients with lung adenocarcinoma, squamous cell carcinoma, or small cell lung cancer, with independent evaluation in 1,226 additional patients. Gene-set-guided multi-omics factor analysis identified biological programs shared across histologies while resolving heterogeneity within them. A neuroendocrine-high program, marked by high proliferation and an immune-cold microenvironment, encompassed nearly all small cell tumors but extended into subsets of the other histologies, and was associated with shorter survival. Conversely, a tertiary-lymphoid-structure-like immune program was associated with longer survival across all three histologies. Both remained prognostic after adjustment for clinical characteristics, immune composition, and treatment, and both were reproduced in the independent cohort. These findings identify clinically relevant molecular programs that cross histological boundaries and support molecular stratification as a complement to histology.

</details>

## Ecology and evolution

### [Hybridization and Recombination Shape a Mosaic Phylogenetic History in New World Ratsnakes (Serpentes: Colubridae: Lampropeltini)](https://www.biorxiv.org/content/10.64898/2026.12.15.774175v1)
*Weinell, J. L.; Myers, E. A.; Harrington, S. M. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.15.774175 v1 · relevance 0.09

- **In one sentence**: Using whole-genome data from 52 snake species, this study links recombination rate to conflicting gene-tree histories and historical hybridization events across the New World ratsnake clade Lampropeltini, while the species tree itself is consistent.
- **In plain words**: Different parts of a genome can tell different evolutionary stories about how species are related, and this paper asks why. The authors studied New World ratsnakes using genomes from 45 closely related species plus seven outgroups. They found that the species tree was the same no matter which way they built it, but regions with higher recombination (where chromosomes shuffle DNA between parents) more often agreed with the main tree, and the pattern varied across the events they examined.
- **Why it matters**: It suggests that recombination is one measurable factor shaping why genomes disagree with a single family tree, which matters for interpreting genome-wide data in any group with hybridization. The text does not show how broadly these patterns hold beyond this snake group, so generality is uncertain.
- **Background needed**: - Species tree: a diagram of how species branched from common ancestors; gene trees from individual DNA segments can differ from it.
- Recombination: the shuffling of DNA between the two parental copies during reproduction; its rate varies along genomes.
- Incomplete lineage sorting: ancestral genetic variation that persists through speciation, so different segments can look related in different ways.
- Introgression and reticulation: DNA moving between lineages through hybridization, creating network-like rather than tree-like histories.
- Concordance: the fraction of genomic segments whose tree matches the species tree at a given branch.
- Window and gene-region trees: trees built from fixed-size chunks of the genome or from protein-coding genes. · level: research-level

<details><summary>Original abstract</summary>

Genome-scale datasets reveal extensive phylogenetic heterogeneity, but the processes governing the genomic distribution of alternative histories remain incompletely understood. Recombination may structure this variation through its interactions with linkage, selection, introgression, and incomplete lineage sorting. We investigated these relationships in Lampropeltini, a radiation of New World ratsnakes, using whole-genome data from 45 ingroup and seven outgroup species. Species trees inferred from 166,680 genomic-window trees and 21,452 protein-coding gene-region trees had identical topologies despite extensive discordance among local trees. Across 1-Mb windows, recombination rate was strongly associated with species-tree concordance at 22 of 54 branches; concordance decreased with recombination at 15 branches and increased at seven. Network analyses of five taxonomic subsets recovered six historical reticulations. Recombination was consistently associated with the relative support for alternative parental topologies at reticulations, whereas associations with other genomic predictors were less consistent. Increasing recombination was associated with greater odds of the major-parent topology at three reticulations and lower odds at the remaining three. These results show that alternative phylogenetic histories are nonrandomly distributed across Lampropeltini genomes and that recombination predicts their distribution. The direction of these associations varies among divergence and reticulation events, consistent with differences in lineage sorting and the evolutionary histories of introduced ancestry. Incorporating recombination and genomic context can help interpret discordance given a consistent species-tree topology.

</details>

### [Haplotype network-based clustering uncovers spatially structured Arcellinida assemblages beyond hydrographic boundaries](https://www.biorxiv.org/content/10.64898/2026.12.13.773681v1)
*Soler-Zamora, C.; Martinez-Rios, M.; ElKhouri-Vidarte, N. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.13.773681 v1 · relevance 0.08

- **In one sentence**: An eDNA metabarcoding survey of Arcellinida (testate amoebae) at 126 freshwater sites in the Guadiana and Segura catchments of southern Spain uses haplotype-network clustering to test how dispersal limitation and environmental filtering shape their spatial structure.
- **In plain words**: This study looks at tiny single-celled organisms that live in freshwater sediment and asks why different ponds and streams host different mixes of them. The researchers collected 351 sediment samples from 126 sites in two river basins in southern Spain, read their DNA, and grouped the genetic variants found into connected networks to measure how well sites are linked. They found that sites differed mainly because different species were present, not because of a simple loss of species, and that genetic clusters often spanned both river basins.
- **Why it matters**: It bears on the long-running question of whether microbes are limited by how far they can travel or by local conditions, a question usually studied in larger animals and plants. The text reports environmental effects as generally modest, so the findings should be read as a suggestive case study in one region rather than a general answer.
- **Background needed**: - Arcellinida: a group of shelled, single-celled amoeba-like protists common in soils and freshwater sediments.
- Biogeography: the study of where species live and why, including how dispersal and barriers shape distributions.
- Dispersal limitation vs. environmental filtering: whether organisms fail to reach suitable places, or whether local conditions (climate, land use) select which species can survive.
- eDNA metabarcoding: identifying species by sequencing DNA fragments shed into the environment, here a mitochondrial marker called COI.
- Haplotype network: a diagram linking closely related DNA sequence variants, used here to measure genetic connectivity between sites.
- Beta diversity (βSIM) and turnover vs. nestedness: how much communities differ, and whether that difference comes from species being replaced or from one community being a subset of another.
- Catchment: the land area draining into one river system. · level: research-level

<details><summary>Original abstract</summary>

Understanding the relative importance of dispersal limitation and environmental filtering in shaping microbial biodiversity remains a central question in biogeography. Here, we investigated diversity, community composition and spatial connectivity networks of Arcellinida across 351 sediment samples from 126 freshwater localities distributed throughout the Guadiana and Segura catchments (southern Spain). Diversity was characterized using an eDNA metabarcoding approach targeting the mitochondrial COI marker, and network-based analyses were used to translates haplotype relationships into locality-level measures of genetic connectivity. Community differentiation was overwhelmingly driven by species turnover rather than nestedness ({beta}SIM > 0.98), indicating that differences among localities arose primarily through species replacement. Although community composition differed significantly between catchments, catchment identity explained only a small proportion of variation. In contrast, haplotype network-based clustering revealed significant spatial genetic structure, with several clusters exhibiting spatial autocorrelation while extending across both catchments. Environmental variables, particularly growing season length, forest cover and livestock pressure, were significantly associated with community composition, although their effects were generally modest. Overall, our results indicate that Arcellinida biogeography is shaped by the joint action of environmental filtering, but also by dispersal limitation and historical contingency. Integrating network-based clustering and community analyses provides new insights into the processes underlying microbial biodiversity patterns in Mediterranean freshwater ecosystems.

</details>

## Plant biology

### [Expanding the RHT1 allelic series provides tailored dwarfing variation for wheat improvement](https://www.biorxiv.org/content/10.64898/2026.12.09.772550v1)
*Thomas, S. G.; Rafter, M.; Alarcon-Reverte, R. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772550 v1 · relevance 0.05

- **In one sentence**: The paper expands the RHT1 (DELLA) dwarfing allele series in wheat using natural, chemically induced and base-edited variants, and tests ten alternative Rht-D1 alleles across four elite backgrounds for plant height and agronomic performance.
- **In plain words**: Modern wheat is short partly because of a few "Green Revolution" genes that make plants shorter so they stand up better and yield more. These short versions also have side effects, and breeders have few options for fine-tuning height. This study collected and created many new versions of the same wheat growth genes, some found in nature, some made by chemical mutation, and some made by precise gene editing, and then bred them into four commercial-style wheat lines to see how height and farm performance changed.
- **Why it matters**: Plant height is a key trait for lodging resistance and yield, so having a wider, better-characterised set of dwarfing options could help breeders tune wheat for different environments. The text reports height and agronomic differences but does not show yield gains in practice, so its breeding value is still to be tested.
- **Background needed**: - Wheat has three copies (homoeologues) of each RHT1 gene, one on each subgenome: A, B and D.
- RHT1 encodes a DELLA protein, a growth brake: it restrains stem growth, and gibberellin (a plant growth hormone) helps remove that brake.
- Rht-B1b and Rht-D1b are the classic semi-dwarfing alleles (versions of the gene) used in most modern wheat.
- A "pleiotropic effect" means one gene affects several traits at once, so shortening may also change other features.
- Amino acid substitutions change one building block in a protein; premature stop codons cut a protein short.
- Base editing is a gene-editing method that changes a single DNA letter without cutting both strands.
- Chemical mutagenesis creates random mutations using chemicals; introgression means moving a gene into another breeding line by crossing.
- The DELLA and GRAS domains are structural regions of the protein that matter for its function. · level: research-level

<details><summary>Original abstract</summary>

The Green Revolution semi-dwarfing alleles Rht-B1b and Rht-D1b are widely deployed in modern wheat breeding, but their pleiotropic effects and limited flexibility in controlling plant height highlight the value of alternative dwarfing variants. In the current study, we expanded the RHT1 allelic series through the identification, development and characterisation of natural, chemically induced and genome-edited variants. We identified previously unexploited amino acid substitutions and premature stop codons affecting the N-terminal DELLA domain and distinct regions of the C-terminal GRAS domain across all three RHT1 homoeologues, producing a broad range of plant height phenotypes. We demonstrated the feasibility of using targeted base editing to complement chemical mutagenesis and further expand functional variation at the RHT1 loci. To evaluate their breeding potential, we introgressed ten alternative Rht-D1 alleles into four elite wheat backgrounds, revealing variation in plant height and agronomic performance between alleles and genetic backgrounds, providing a basis for selecting alternative dwarfing variants. Together, these materials provide a diverse, genetically defined resource for investigating DELLA-mediated growth regulation and expanding the range of dwarfing alleles available for wheat improvement.

</details>

### [In vitro Time-resolved FRET-based Quantitative Profiling of Candidate KAI2 Ligands](https://www.biorxiv.org/content/10.64898/2026.12.10.773096v1)
*Nishiyama, K.; Harada, Y.; Suzuki, T. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.10.773096 v1 · relevance 0.05

- **In one sentence**: The paper introduces a time-resolved FRET assay that quantitatively measures how candidate ligands trigger the Arabidopsis KAI2–SMAX1 protein interaction in vitro, and reports that desmethyl-type germinone is a potent agonist while several previously proposed natural ligands did not induce the interaction.
- **In plain words**: Plants use a receptor called KAI2 to sense chemical signals that affect seed germination, growth, and fungal partnerships, but the natural signal it responds to is still unknown. The researchers built a lab test that measures, in a dish rather than inside cells, how strongly candidate chemicals make KAI2 grab onto a repressor protein called SMAX1. Among the synthetic compounds tested, one (desmethyl-type germinone) was strongly active, while several natural compounds that had been proposed as KAI2 signals did not trigger the interaction.
- **Why it matters**: Having a direct, quantitative readout for KAI2 activity gives a clearer way to compare candidate signal molecules than earlier yeast and pull-down assays, which the authors say did not measure strength systematically. This may help narrow the search for the natural KAI2 ligand, though the text does not establish that the natural ligand has been identified.
- **Background needed**: - KAI2 is a plant receptor from the alpha/beta-hydrolase family, a close relative of the strigolactone receptor D14.
- KAI2 helps plants respond to smoke-derived germination signals (karrikins) and is involved in growth, stress responses, and symbiosis with arbuscular mycorrhizal fungi.
- SMAX1 is a repressor protein; when a ligand binds KAI2, the KAI2–SMAX1 interaction is thought to signal the pathway's activation.
- FRET (Förster resonance energy transfer) detects when two labeled molecules come close together; time-resolved FRET reduces background noise, making it suitable for measurements in test tubes or plates.
- EC50 is the concentration at which a compound produces half of its maximal effect; a nanomolar EC50 means it is active at very low concentrations.
- The assay is in vitro, so results reflect direct molecular interaction and not cellular metabolism of the compounds. · level: research-level

<details><summary>Original abstract</summary>

KAI2/D14L/HTL, a member of the /{beta}-fold hydrolase superfamily, is a closely related paralog of the strigolactone (SL) receptor, DWARF14 (D14). KAI2 is involved in developmental processes, stress responses, and symbiosis with arbuscular mycorrhizal fungi. Although KAI2 is involved in the perception of smoke-derived germination stimulants called KARRIKINs (KARs), the identity of its proposed endogenous ligand, termed the KAI2 ligand (KL), remains unknown. Assays such as yeast two-hybrid and pull-down assays have been used to evaluate chemicals that modulate KAI2 signaling by monitoring interactions between KAI2 and its signaling partner proteins. However, the binding affinities of these chemicals and their agonistic and antagonistic activities toward KAI2 have not been systematically and quantitatively evaluated. Here, we developed a time-resolved Forster resonance energy transfer (TR-FRET)-based method for the in vitro evaluation of candidate KAI2 agonists. This TR-FRET method enables quantitative, high-throughput, and kinetic measurements of the agonist-induced interaction between Arabidopsis KAI2 and SMAX1, a key repressor of KAI2 signaling, without cellular metabolic conversion of the test compounds. Using this method, we quantitatively evaluated the agonistic activities of previously reported synthetic KAI2 ligands and found that desmethyl-type germinone is a potent agonist that induces the KAI2-SMAX1 interaction with an EC50 value in the nanomolar range. In contrast, naturally occurring compounds previously proposed as KAI2 ligands, including KARs, sesquiterpene lactones (STLs), and the flavonoid daidzin, failed to induce this interaction. Our assay provides a platform for characterizing the intrinsic activity of KAI2 agonists and investigating the molecular mechanisms underlying KL perception by KAI2.

</details>

## Bioengineering and synthetic biology

⚠️ Fetch failed: skipped this run to stay within the time limit

## Mathematical biology (arXiv)

⚠️ Fetch failed: skipped this run to stay within the time limit

## Epidemiology

⚠️ Fetch failed: skipped this run to stay within the time limit

## Infectious diseases

⚠️ Fetch failed: skipped this run to stay within the time limit

## Public and global health

⚠️ Fetch failed: skipped this run to stay within the time limit

## Psychiatry and neurology

⚠️ Fetch failed: skipped this run to stay within the time limit

## Oncology

⚠️ Fetch failed: skipped this run to stay within the time limit

## Health informatics and medical AI

⚠️ Fetch failed: skipped this run to stay within the time limit

## Econometrics and applied economics

⚠️ Fetch failed: skipped this run to stay within the time limit

## Economic theory

⚠️ Fetch failed: skipped this run to stay within the time limit

## Game theory and algorithmic economics

⚠️ Fetch failed: skipped this run to stay within the time limit

## Mathematical finance

⚠️ Fetch failed: skipped this run to stay within the time limit

## Financial markets

⚠️ Fetch failed: skipped this run to stay within the time limit

## Signal processing

⚠️ Fetch failed: skipped this run to stay within the time limit

## Audio and speech

⚠️ Fetch failed: skipped this run to stay within the time limit

## Control systems

⚠️ Fetch failed: skipped this run to stay within the time limit

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 42 | 38 | 2 |
| Differential geometry | 38 | 35 | 2 |
| Partial differential equations | 65 | 63 | 2 |
| Harmonic analysis | 45 | 41 | 2 |
| Complex analysis | 13 | 11 | 2 |
| Operator algebras and spectral theory | 22 | 20 | 2 |
| Algebra | 51 | 49 | 2 |
| Representation theory | 22 | 19 | 2 |
| Number theory | 48 | 46 | 2 |
| Algebraic geometry | 50 | 47 | 2 |
| Topology | 43 | 41 | 2 |
| Dynamical systems | 38 | 35 | 2 |
| Combinatorics | 90 | 88 | 2 |
| Numerical analysis | 36 | 33 | 2 |
| Logic and foundations | 23 | 21 | 2 |
| Mathematical physics | 61 | 55 | 2 |
| Optimization and control | 50 | 45 | 2 |
| Statistics theory | 22 | 19 | 2 |
| Statistical methods and applications | 51 | 47 | 2 |
| AI industry news | 53 | 46 | 5 |
| Model architectures and training | 73 | 70 | 2 |
| Machine learning theory | 21 | 18 | 2 |
| Large language models | 54 | 50 | 2 |
| Computer vision | 198 | 195 | 2 |
| Reinforcement learning | 37 | 33 | 2 |
| AI safety and alignment | 42 | 38 | 2 |
| Interpretability | 3 | 1 | 1 |
| AI for mathematics | 10 | 8 | 2 |
| Robotics and embodied AI | 110 | 106 | 2 |
| Security and cryptography | 47 | 44 | 2 |
| Algorithms and complexity | 52 | 49 | 2 |
| Programming languages and formal methods | 33 | 30 | 2 |
| Systems and networking | 67 | 65 | 2 |
| Human-computer interaction | 35 | 33 | 2 |
| Information theory | 28 | 26 | 2 |
| High-energy theory and gravity | 126 | 121 | 2 |
| Statistical physics | 41 | 35 | 2 |
| Condensed matter | 64 | 61 | 2 |
| Particle physics | 86 | 81 | 2 |
| Nuclear physics | 17 | 13 | 2 |
| Quantum information and computing | 129 | 123 | 2 |
| Optics and atomic physics | 46 | 40 | 2 |
| Fluids and plasma | 38 | 36 | 2 |
| Biological physics | 6 | 4 | 1 |
| Climate, atmosphere and Earth | 10 | 7 | 2 |
| Cosmology | 41 | 38 | 2 |
| Galaxies | 51 | 47 | 2 |
| Exoplanets and planetary science | 19 | 17 | 2 |
| High-energy astrophysics | 38 | 36 | 2 |
| Stars and the Sun | 32 | 30 | 2 |
| Chemical physics | 14 | 12 | 2 |
| Materials science | 45 | 39 | 2 |
| Soft matter and polymers | 18 | 16 | 2 |
| AI for chemistry and materials | 15 | 12 | 2 |
| Biochemistry | 0 | 0 | 0 |
| Pharmacology and drug discovery | 8 | 5 | 0 |
| Computational and systems biology | 0 | 0 | 0 |
| Neuroscience | 0 | 0 | 0 |
| Genetics and genomics | 50 | 46 | 2 |
| Cell and molecular biology | 104 | 100 | 2 |
| Immunology and microbiology | 101 | 97 | 2 |
| Cancer biology | 37 | 33 | 2 |
| Ecology and evolution | 60 | 56 | 2 |
| Plant biology | 23 | 19 | 2 |
| Bioengineering and synthetic biology | 0 | 0 | 0 |
| Mathematical biology (arXiv) | 0 | 0 | 0 |
| Epidemiology | 0 | 0 | 0 |
| Infectious diseases | 0 | 0 | 0 |
| Public and global health | 0 | 0 | 0 |
| Psychiatry and neurology | 0 | 0 | 0 |
| Oncology | 0 | 0 | 0 |
| Health informatics and medical AI | 0 | 0 | 0 |
| Econometrics and applied economics | 0 | 0 | 0 |
| Economic theory | 0 | 0 | 0 |
| Game theory and algorithmic economics | 0 | 0 | 0 |
| Mathematical finance | 0 | 0 | 0 |
| Financial markets | 0 | 0 | 0 |
| Signal processing | 0 | 0 | 0 |
| Audio and speech | 0 | 0 | 0 |
| Control systems | 0 | 0 | 0 |

<!-- {% endraw %} -->
