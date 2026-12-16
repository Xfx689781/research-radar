# Research digest · 2026-12-16
<!-- {% raw %} -->

New papers posted from about 2026-12-15 to 2026-12-16 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[An Evolutionary Algorithm for the Discovery and Refinement of Gene Regulatory Networks](https://www.biorxiv.org/content/10.64898/2026.12.13.773678v1)** (Computational and systems biology): Genes switch one another on and off, and the map of these switches is called a gene regulatory network. This paper describes a computer method that tries to work out such a map from how protein levels change over time, by evolving many random candidate maps and keeping the ones that best match the target pattern. It then trims the best maps to make them smaller while still matching the pattern.
- **[Antibiotic resistance patterns and presence of blaTEM, blaCTX-M-15, tetA, and mecA resistance genes in bacterial isolates from urine of apparently healthy female university students in southwestern Uganda](https://www.biorxiv.org/content/10.64898/2026.12.14.773782v1)** (Immunology and microbiology): Researchers looked at urine samples from 325 young women at a Ugandan university who had no obvious urinary symptoms, to see which bacteria were present and whether they resisted common antibiotics. About 1 in 6 samples (57) grew bacteria, most often E. coli, Staphylococcus aureus and Klebsiella, and over 40% of those isolates were resistant to several drug classes. Genetic tests on a subset found resistance genes in most of the tested isolates.
- **[Lean Mean Tracing Machines: Continuous Validation of the Confidential Consortium Framework](https://arxiv.org/abs/2612.24719)** (Systems and networking): The paper looks at how to check that a complicated system spread across many computers behaves correctly. The authors used a mathematical proof tool called Lean, with AI agents helping write the proofs, and compared the model against the real program's execution logs. They report that this approach found seven bugs that earlier verification work had missed.

## Probability

### [A Necessary Stochastic Maximum Principle for Coupled Forward-Backward Stochastic Differential Equations with Semi-Markovian Switching](https://arxiv.org/abs/2612.23616)
*Hailing Dong, Yuanzhuo Song, Chuoyuan Tang* · `math.OC` · arXiv:2612.23616v1 · relevance 0.24

- **In one sentence**: Derives a necessary stochastic maximum principle for coupled forward-backward SDEs driven by a finite-state semi-Markov switching process with a convex control domain, including new semimartingale decompositions, a martingale representation theorem, and well-posedness of BSDEs in the joint filtration.
- **In plain words**: This paper studies optimal control for random systems whose behavior switches between a finite set of states, where the waiting time in each state and the next state can depend on each other. The authors build the mathematical tools needed for this setting: they decompose the switching process and its counting processes into simpler random pieces, and show that randomness in this combined system can be represented using those pieces. With these tools they set up the backward equations needed to state a necessary optimality condition for controls.
- **Why it matters**: Optimal control under random regime switching is used in finance, insurance and engineering, and semi-Markov switching is more flexible than the usual Markov model because it allows general waiting-time distributions. The text presents this as groundwork for the variational analysis behind the maximum principle; it does not report applications or numerical examples, so its practical reach is unclear from the text alone.
- **Background needed**: - Stochastic differential equations: equations driven by random noise (Brownian motion), used to model systems evolving under uncertainty.
- Forward-backward SDEs and backward SDEs: pairs of equations where one runs forward in time from a starting condition and the other runs backward from a terminal condition; they arise in optimal control and finance.
- Maximum principle: a necessary condition that an optimal control must satisfy, analogous to first-order conditions in calculus of variations.
- Markov and semi-Markov processes: random processes that jump between states; semi-Markov processes allow the waiting time in a state to depend on the next state and general distributions.
- Martingales and semimartingale decompositions: fair-game-type random processes and the way general random processes split into a trend plus a martingale part.
- Filtration: the record of information available up to each time.
- Convex control domain: the set of allowed controls is convex, which is a standard assumption that makes variational arguments work. · level: research-level

<details><summary>Original abstract</summary>

This paper establishes a necessary stochastic maximum principle for coupled forward-backward stochastic differential equations with finite-state semi-Markov switching and a convex control domain. The switching process is constructed from a Markov renewal process with a general kernel, allowing dependence between the holding time and the next state conditional on the current state. New semimartingale decompositions of the semi-Markov process and its transition-counting processes are derived. A martingale representation theorem under the filtration jointly generated by the semi-Markov process and an independent Brownian motion is given by these compensated counting processes. This representation enables a standard formulation of backward stochastic differential equations in this filtration, for which well-posedness is established. These results provide the foundation for the variational analysis underlying the necessary stochastic maximum principle.

</details>

### [Mean-field limits and fluctuations for nonlinear Hawkes systems with intensity-dependent class switching](https://arxiv.org/abs/2612.24447)
*Linyu Bai, Yujie Ma, Qingshan Yang* · `math.PR` · arXiv:2612.24447v1 · relevance 0.18

- **In one sentence**: Establishes mean-field limits, propagation of chaos, and a functional central limit theorem for a finite-class nonlinear Hawkes system with intensity-dependent class switching, with the limiting fluctuations described by a linear stochastic Volterra equation.
- **In plain words**: This paper studies a large population of interacting "particles" that each produce random events over time, such as posts or messages, and each belongs to one of a few hidden categories that can change depending on how active the particle is. The authors show that, for large populations, the system behaves in a predictable average way, and they describe how the random fluctuations around that average look. They also apply the framework to MathOverflow, a question-and-answer forum, and report numerical experiments.
- **Why it matters**: The work gives a rigorous limit theory for a richer model of self-exciting event data, where past events raise the chance of future ones and users can switch roles. It may matter for modelling social networks, neural spiking, or online activity, though the text does not establish practical impact beyond the illustrative experiments and the MathOverflow application.
- **Background needed**: - Hawkes process: a random event process where each event temporarily raises the rate of further events, used to model "self-exciting" activity.
- Intensity: the instantaneous rate at which events occur for a given particle.
- Mean-field limit: the behaviour of a very large interacting system is approximated by a single representative particle interacting with the average population.
- Propagation of chaos: in the large-population limit, particles behave as if independent copies of the limiting process.
- Empirical measure: the distribution of the population's states or paths, computed from the observed particles.
- Functional central limit theorem: the scaled fluctuations of an average, viewed as a random path, converge to a Gaussian (bell-curve-shaped) random process.
- Stochastic Volterra equation: an integral equation with randomness whose memory is captured by a kernel (a weighting over past times).
- Resolvent: an operator that turns the kernel into a closed-form solution formula for the equation. · level: research-level

<details><summary>Original abstract</summary>

We study mean-field interacting nonlinear Hawkes processes in which each particle carries a latent class taking values in a finite set. Class-transition rates depend on the particle's event intensity, while the current class modulates the baseline input and the classes of both interacting particles at past event times determine the interaction weights. Under suitable regularity assumptions, we establish a unique self-consistent mean-field limit, quantitative propagation of chaos and convergence of the joint empirical path measure. Our main result is a functional central limit theorem for class-specific empirical mean counts. The limiting Gaussian process solves a linear stochastic Volterra equation. Using a backward value functional, we identify the additional kernel term arising from the response of class switching to intensity perturbations and derive an explicit resolvent representation. Numerical experiments and an application to MathOverflow illustrate the theoretical approximations and the predictive value of dynamic class membership.

</details>

## Differential geometry

### [Homogeneous Lorentzian four-manifolds and Lie groups](https://arxiv.org/abs/2612.24917)
*E. Garc\'ia-R\'io, I. Guti\'errez-Rodr\'iguez, R. Rodr\'iguez-Gigirey et al.* · `math.DG` · arXiv:2612.24917v1 · relevance 0.26

- **In one sentence**: The paper proves that every four-dimensional homogeneous Lorentzian manifold falls into one of a few explicit families (locally symmetric, Lorentzian Lie groups, homogeneous plane waves, or non-reductive homogeneous spaces) and uses this to finish the classification of non-trivial conformally Einstein homogeneous Lorentzian four-manifolds.
- **In plain words**: The paper is about curved four-dimensional spacetimes of the kind used in general relativity, specifically ones that look the same at every point (homogeneous). The authors show that every such space is one of a short list of known types. They then use this list to complete a classification of which of these spaces can be rescaled, without changing their angles, into Einstein spaces.
- **Why it matters**: Sorting all spaces with a given symmetry into a complete list is a standard goal in geometry, and the result closes a classification that was left open. The text does not say how far the conformally Einstein result reaches beyond this specific class, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Manifold: a smooth curved space; dimension four here means space plus time.
- Lorentzian: the metric has one time-like direction and three space-like ones, as in relativity.
- Homogeneous: the geometry looks identical from every point, so the space has enough symmetries to move any point to any other.
- Locally symmetric: curvature is preserved by its own symmetries; a local version of the same idea.
- Lie group: a continuous group of symmetries that is also a smooth space.
- Plane wave: a particular family of simple spacetimes, used as model gravitational waves.
- Conformally Einstein: the metric can be multiplied by a positive function so that the result satisfies Einstein's field equations in vacuum-like form; rescaling keeps angles and light-cone structure.
- Non-reductive homogeneous space: a symmetric-space-like construction where the isotropy part does not split off cleanly; a technical class. · level: research-level

<details><summary>Original abstract</summary>

We show that every four-dimensional homogeneous Lorentzian manifold is either locally symmetric or locally isometric to a Lorentzian Lie group, a homogeneous plane wave or a non-reductive homogeneous space. As an application, we complete the classification of non-trivial conformally Einstein homogeneous Lorentzian four-manifolds.

</details>

### [A sandbox for infinite dimensional Riemannian geometry](https://arxiv.org/abs/2612.24465)
*Sylvain Arguillere, Martin Bauer, Sadashige Ishida et al.* · `math.DG` · arXiv:2612.24465v1 · relevance 0.20

- **In one sentence**: The paper introduces a family of diagonal Sobolev metrics on Sobolev sequence spaces as a simple test setting in which phenomena of infinite-dimensional Riemannian geometry (geodesics, geodesic distance, curvature) can be studied together, inspired by a metric of Magnani and Tiberio.
- **In plain words**: Geometry usually describes curved surfaces and spaces with a fixed number of dimensions. This paper works with spaces that have infinitely many dimensions, where shortest paths and distances can behave in surprising ways. The authors build a deliberately simple model space with a family of adjustable measuring rules, so that these surprising behaviors can be studied side by side in one place.</plain>
<parameter name="why">Several unusual effects in infinite-dimensional geometry have so far appeared only in separate, technically heavy examples. A single simple framework may make it easier to see how these effects relate, which is the paper's stated aim; the text does not claim any specific application.</plain>
<parameter name="background">- Riemannian metric: a rule for measuring lengths and angles on a curved space, which defines geodesics (shortest paths) and curvature.
- Sobolev space: a space of functions whose smoothness is measured by how their derivatives are square-integrable; a Sobolev metric adds derivative terms to the length measurement.
- Sequence space: a space of infinite lists of numbers, here with Sobolev-type weights on the entries.
- Diagonal metric: each coordinate is measured independently, with a weight per coordinate.
- Geodesic distance: the length of the shortest path between two points.
- Infinite-dimensional geometry differs from the finite-dimensional case: for example, geodesics may fail to exist or distances may behave unexpectedly.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Many phenomena that distinguish infinite-dimensional Riemannian geometry from the finite-dimensional theory are known only through technically involved examples spread across different settings. This article presents a simple sandbox in which these phenomena can be studied in a unified manner. Inspired by a Riemannian metric introduced by Magnani and Tiberio, we introduce a family of diagonal Sobolev metrics on Sobolev sequence spaces. This family is sufficiently general to model different behaviors of geodesics, geodesic distance, and curvature. The central motivation of this article is not the study of a particular geometry tied to a specific application but the introduction of a simple framework for investigating these phenomena, making their relations to one another transparent.

</details>

## Partial differential equations

### [Dispersion for the wave equation outside a general strictly convex obstacle in R^3 - with Dirichlet or Neumann boundary conditions](https://arxiv.org/abs/2612.24927)
*Oana Ivanovici* · `math.AP` · arXiv:2612.24927v1 · relevance 0.20

- **In one sentence**: The paper proves frequency-localized dispersive (pointwise decay) estimates for the three-dimensional wave equation outside a smooth strictly convex obstacle, for Dirichlet boundary conditions, and a free-space dispersive estimate for Neumann boundary conditions, which yields global Strichartz estimates without loss for Neumann waves.
- **In plain words**: This is about how waves, such as sound or light, spread out after bouncing around a smooth, rounded object placed in space. Earlier work on this setting established some bounds on the waves' overall size but left open how fast the wave strength fades at a given point over time. The paper shows that this fading is controlled uniformly for all times, and that for one of the two standard boundary conditions (Neumann) the bounds become sharp enough to hold for all the usual pairs of exponents on a critical line.
- **Why it matters**: Decay and dispersion estimates are the basic tools for proving that nonlinear wave equations have well-behaved solutions, so these results matter to researchers in that area. The text does not indicate specific applications beyond this technical setting, so the wider significance is uncertain.
- **Background needed**: - Wave equation: a PDE describing how waves propagate in space over time.
- Obstacle problem: waves are studied in the region outside a fixed solid body, which they cannot enter.
- Strictly convex: the obstacle is rounded everywhere, with no flat or concave parts.
- Dirichlet and Neumann boundary conditions: two standard rules for what happens at the obstacle's surface (wave held at zero, or its normal slope held at zero).
- Dispersive estimate: a bound showing that the wave's amplitude decays at a known rate as time grows.
- Strichartz estimates: integrated size bounds on solutions in mixed space-time norms, parametrized by exponent pairs (p, q); the critical line 1/p + 1/q = 1/2 is a specific family of such pairs.
- Frequency localization: restricting attention to waves of a chosen oscillation rate. · level: research-level

<details><summary>Original abstract</summary>

We consider the wave equation outside a smooth strictly convex obstacle in dimension three. The Strichartz estimates of Smith and Sogge for the Dirichlet problem left open the question of pointwise decay in this setting. We prove the frequency-localized estimate uniformly in the source and observation points and for all times. We also obtain the free-space dispersive estimate for the Neumann problem. For Neumann waves this yields global Strichartz estimates without loss, including all finite pairs on the critical line 1/p+1/q=1/2.

</details>

### [An Elementary Derivation of the Fundamental Solution of the Wave Equation in All Dimensions](https://arxiv.org/abs/2612.23578)
*Ming Yang, Xiao-Liu Wang* · `math.AP` · arXiv:2612.23578v1 · relevance 0.15

- **In one sentence**: The paper gives a self-contained, elementary derivation of the fundamental solution of the wave equation in every integer dimension, using spherical coordinates in Fourier space, exponential regularization, and the complex power function, with Huygens' principle explained through branching of z^((n-1)/2).
- **In plain words**: The wave equation describes how waves such as sound and light spread through space. This paper shows how to find its basic building-block solution (the response to a single sharp impulse) in any number of spatial dimensions, using only single-variable calculus rather than specialized functions or advanced theory. It also explains why waves in odd and even dimensions behave differently: sharp wavefronts in odd dimensions and lingering wakes in even ones.
- **Why it matters**: The text presents a more accessible route to a standard result, which may help teaching and make the link between dimension and wave behaviour easier to see. The abstract does not say whether the method extends beyond this case, so any wider significance is unclear.
- **Background needed**: - Wave equation: a PDE describing how disturbances propagate through space and time.
- Fundamental solution: the response of the equation to a single concentrated impulse (a Dirac delta, an idealized point burst); other solutions are built from it.
- Huygens' principle: the idea that a wave from a point source leaves a sharp front behind it in some dimensions, while in others its effects linger as a wake.
- Fourier space: rewriting a problem in terms of frequencies, where many calculations become simpler.
- Spherical coordinates and the complex power function z^a, including how it branches when the exponent is not an integer.
- Approximate identities: sequences of smooth functions that converge to the delta impulse in the limit. · level: intermediate

<details><summary>Original abstract</summary>

We give an elementary, self-contained derivation of the fundamental solution for the wave equation in every integer dimension. The argument uses only single-variable calculus: spherical coordinates in Fourier space, exponential regularization, and the complex power function. Huygens' principle---sharp wavefronts in odd dimensions, wakes in even ones---is seen to arise from the single-valuedness or branching of $z^{(n-1)/2}$, because the exponent $(n-1)/2$ is an integer when $n$ is odd and a half-integer when $n$ is even (Figure~\ref{fig:branch}). No Bessel functions, special-function identities, the theory of tempered distributions, or radial transform formulas are needed; the only limiting processes used are the classical approximate identities for the Dirac delta, and the passage to the limit is justified by explicit elementary estimates.

</details>

## Harmonic analysis

### [Rough Oscillatory Singular Integrals](https://arxiv.org/abs/2612.23089)
*Laith Hawawsheh, Ahmad Al-Salman, Yibiao Pan* · `math.CA` · arXiv:2612.23089v1 · relevance 0.22

- **In one sentence**: The paper gives a complete characterization of L^p boundedness, for 1<p<∞, of oscillatory singular integrals with rough (L log L) mean-zero kernels and radial amplitude functions satisfying only an averaged integrability condition, with bounds independent of the polynomial's coefficients.
- **In plain words**: The paper studies a type of averaging operator that takes a function and smooths it with a kernel that both oscillates (like a rapidly turning phase) and is singular at the origin. The authors determine exactly when these operators keep functions within the standard L^p size classes, for every p strictly between 1 and infinity. The bounds they obtain do not depend on the specific coefficients of the phase polynomial, though they may depend on its degree.
- **Why it matters**: Operators of this kind sit at the core of harmonic analysis and are tied to questions about singular integrals and oscillatory integrals that appear in partial differential equations and related analysis. The text itself does not describe specific applications, so any wider connection is my inference rather than something the paper states.
- **Background needed**: - L^p spaces: collections of functions whose p-th power is integrable; boundedness means the operator does not blow up the size of functions in this sense.
- Singular integral: an operator whose kernel is not integrable near the origin, defined with cancellation (mean zero).
- L log L: a slightly stronger than integrable size condition on the kernel's angular part.
- Oscillatory integral: an integral with a rapidly varying phase e^{iP(x,y)} for a polynomial P.
- Radial function: depends only on distance, here h(|x-y|), with an averaged integrability condition instead of a pointwise one.
- Degree of a polynomial: the highest total power of its variables; the bound may depend on this. · level: research-level

<details><summary>Original abstract</summary>

Let $P$ be a real polynomial on $\mathbb{R}^{n}\times \mathbb{R}^{n}$, let $% \Omega \in L\log L$ have mean zero, and let $h$ be a radial function satisfying only the averaged integrability condition $\sup_{R>0}R^{-1}% \int_{0}^{R}|h(t)|^{\gamma }\,dt<\infty $ for some $\gamma >1$. We provide a complete solution of the $L^{p}(\mathbb{R}^{n})$ boundedness problem for the oscillatory singular integral $T_{P,\Omega ,h}f(x)=\int_{\mathbb{R}^{n}}e^{iP(x,y)}\,\frac{h(|x-y|)\,\Omega (x-y)}{|x-y|^{n}}\,f(y)\,dy$ for all $1<p<\infty $, with a bound independent of the coefficients of $P$ but possibly depending on its degree.

</details>

### [Persistence and shadowing for linear operators](https://arxiv.org/abs/2612.23589)
*C. A. Morales, H. Villavicencio* · `math.FA` · arXiv:2612.23589v1 · relevance 0.16

- **In one sentence**: The paper studies persistence, shadowing and L-shadowing for linear operators on Banach and Hilbert spaces, proving non-persistence results for expansive and equicontinuous operators and comparing these notions with topological stability.
- **In plain words**: The paper asks when a rule that moves points around a space, applied repeatedly, can be "trusted": small errors in following it can be corrected by some true orbit of the rule. It works with the simplest such rules, linear operators (maps that stretch and rotate vectors in a space of infinitely many dimensions). The authors show that certain classes of these operators fail this kind of trust test, and that two related trust properties are equivalent for them.
- **Why it matters**: The results sharpen which linear operators have these stability properties, and they compare the notions with stability on smooth manifolds. The abstract does not say how the results are used beyond this comparison, so the wider reach is unclear from the text alone.
- **Background needed**: - Linear operator: a linear map from a vector space to itself, such as a matrix acting on vectors, generalized to infinite dimensions.
- Banach and Hilbert spaces: complete spaces of vectors with a notion of length (Hilbert spaces also have angles).
- Shadowing: near-orbits (approximate trajectories with small errors) are close to true orbits of the map.
- Persistence (Lewowicz): a related robustness property for maps under small perturbations; the paper's exact definition is in the cited source, not in the abstract.
- Expansive and equicontinuous maps: expansive means nearby orbits separate; equicontinuous means nearby points stay close under all iterates.
- Topological stability: a map stays conjugate to nearby maps under small changes.
- Normal operator: an operator that commutes with its adjoint. · level: research-level

<details><summary>Original abstract</summary>

We prove that an expansive linear operator on an infinite-dimensional Banach space is not persistent in the sense of Lewowicz \cite{l}. The same holds for an equicontinuous linear operator on any Banach space. We show that shadowing and $L$-shadowing are equivalent for linear operators and that strong persistence implies both properties. No normal operator on an infinite-dimensional Hilbert space is strongly persistent. We also compare persistence with topological stability and shadowing on closed smooth manifolds and Banach spaces.

</details>

## Complex analysis

### [Entire curves on surfaces of general type](https://arxiv.org/abs/2612.24584)
*Bin Guo, Lei Hou, Song-Yan Xie* · `math.CV` · arXiv:2612.24584v1 · relevance 0.07

- **In one sentence**: The paper claims a proof of the Green–Griffiths–Lang conjecture for smooth complex projective surfaces of general type, showing that the images of all nonconstant entire curves lie in a finite union of rational and elliptic curves.
- **In plain words**: The paper studies whether certain smooth geometric shapes of high complexity, called surfaces of general type, can contain entire curves: stretched-out curves defined over the whole complex plane. The authors state that they prove such curves can only sit inside a finite collection of simple rational and elliptic curves. The text also sketches an argument based on lifting small disks and averaging them into a family of paths that would follow from a curve that is dense in the surface.
- **Why it matters**: The Green–Griffiths–Lang conjecture is a long-standing open question in the geometry of complex curves, so a proof for surfaces would be a significant claim if it holds. The excerpt gives only the abstract-level statement and a proof outline, so its correctness and how it works in full cannot be judged from this text alone.
- **Background needed**: - Complex projective surface: a two-dimensional complex shape defined by polynomial equations, the complex analogue of a smooth surface.
- Surface of general type: a surface with a high degree of "complexity" in the classification of surfaces; it has no simple parametrisation by rational functions.
- Entire curve: a holomorphic map from the whole complex plane into the surface; it is a curve that never has a boundary or singularity.
- Green–Griffiths–Lang conjecture: a predicted rule that entire curves on sufficiently complicated varieties are confined to a proper subset, here a finite union of rational and elliptic curves.
- Zariski dense: a curve that is not contained in any proper algebraic subset, so it spreads throughout the surface.
- Foliation and leaves: a decomposition of a space into families of non-crossing paths, called leaves.
- Circular mean and growth rate: an average of a quantity over circles of growing radius, used to measure how fast a function can grow. · level: research-level

<details><summary>Original abstract</summary>

We prove the Green--Griffiths--Lang conjecture for smooth complex projective surfaces of general type. The images of all nonconstant entire curves form a finite union of rational and elliptic curves. From a Zariski dense entire curve we would obtain, by lifting and averaging disks, a measured family of leaves of a foliation. Almost every marked point would lie on a leaf biholomorphic to $\mathbb{C}$, with disk area asymptotic to a positive multiple of the radius. A parallel flag would force the circular mean of the log norm of every nonzero parallel normal vector to grow at least linearly. For one such vector, comparison with nearby leaves makes even the mean of the positive part sublinear along dyadic radii.

</details>

### [Density of Ideals and the Topological Hilbert Nullstellensatz in Hardy Spaces](https://arxiv.org/abs/2612.24605)
*Shuyan Chen, Kunyu Guo, Kai Wang* · `math.FA` · arXiv:2612.24605v1 · relevance 0.07

- **In one sentence**: The paper characterizes when finitely generated ideals of holomorphic functions are dense in the Hardy space H^2 over finite products of bounded strongly pseudoconvex domains with real-analytic boundaries, and settles the Douglas–Paulsen conjecture for polydiscs and unit balls.
- **In plain words**: The paper studies sets of functions, built from a few "generator" functions, that are defined on certain bounded regions in complex space. It asks when such a set can come arbitrarily close, in a standard measure of size, to every function in a larger space. The authors show the answer is yes exactly when the generators have no common zero inside the region, and they apply this to settle a long-standing guess for discs-like domains (polydiscs and balls).
- **Why it matters**: The result gives a clean, checkable criterion (absence of common zeros) for a density property, and it resolves a named conjecture in the area. Its wider connections are not stated in the text, so the reach beyond this specialist setting is unclear.
- **Background needed**: - Holomorphic function: a complex-valued function of several complex variables that is differentiable in the complex sense.
- Ideal: a set of functions closed under addition and multiplication by any holomorphic function; "generated by" finitely many functions means every member is a combination of those generators.
- Hardy space H^2: a space of holomorphic functions with a finite boundary-based size norm; "dense" means every function in it can be approximated arbitrarily well by members of the ideal.
- Common zero: a point where all generator functions vanish at once.
- Strongly pseudoconvex domain: a bounded region with a smooth, curved boundary that bulges outward in a convex-like way in complex directions (the unit ball is an example).
- Polydisc and unit ball: standard model regions in several complex dimensions.
- Douglas–Paulsen conjecture: a named open guess about this density question, which the paper says it proves for the polydisc and ball cases.
- Real-analytic boundary: the boundary is smooth in a strong sense (locally given by convergent power series). · level: research-level

<details><summary>Original abstract</summary>

We study the density of ideals in the Hardy space $H^2(\Omega)$, where $\Omega$ is a finite product of bounded strongly pseudoconvex domains with real-analytic boundaries. We prove that an ideal of $A^\infty(\Omega)$ generated by finitely many functions holomorphic on a neighborhood of $\overline{\Omega}$ is dense in $H^2(\Omega)$ if and only if its generators have no common zero in $\Omega$. As a consequence, we settle the Douglas--Paulsen conjecture for polydiscs and unit balls of arbitrary dimension.

</details>

## Operator algebras and spectral theory

### [Automatic maximality of subdiagonal algebras](https://arxiv.org/abs/2612.23100)
*Guoxing Ji* · `math.OA` · arXiv:2612.23100v1 · relevance 0.24

- **In one sentence**: The paper shows that every σ-weakly closed subdiagonal algebra in a von Neumann algebra, relative to a faithful normal conditional expectation, is automatically maximal.
- **In plain words**: This is a result about special collections of operators (mathematical objects acting on a space, like matrices but infinite-dimensional). The authors look at a certain kind of subcollection called a subdiagonal algebra, which sits inside a larger collection called a von Neumann algebra and is tied to it by a "averaging" map. They prove that these subcollections cannot be enlarged while staying in the same form, which is what "maximal" means here.
- **Why it matters**: The text gives only the main statement, so its wider significance is unclear from this excerpt. It is a structural fact about a well-studied class of operator algebras, and it may matter for later work on classifying such algebras, but the text does not say so.
- **Background needed**: - Operator algebra: a collection of bounded linear operators on a Hilbert space closed under addition, multiplication and scaling.
- von Neumann algebra: an operator algebra closed under a suitable topology (weak operator topology), often seen as the infinite-dimensional analogue of a matrix algebra.
- σ-weakly closed: closed under limits in a particular weak topology.
- Faithful normal conditional expectation: a projection-like map onto a smaller subalgebra that preserves positivity and the trace-like structure, and is faithful (loses no information) and normal (respects limits).
- Subdiagonal algebra: a generalization of upper-triangular matrices inside a von Neumann algebra, defined through such an expectation.
- Maximal: no strictly larger subdiagonal algebra of the same kind contains it. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathcal M$ be a von Neumann algebra and $\mathfrak A$ a $\sigma$-weakly closed subdiagonal algebra of $\mathcal M$ with respect to a faithful normal conditional expectation $\Phi$. We prove that $\mathfrak A$ is automatically maximal.

</details>

### [Hyperreflexivity and tensor products](https://arxiv.org/abs/2612.23201)
*G. K. Eleftherakis* · `math.OA` · arXiv:2612.23201v1 · relevance 0.22

- **In one sentence**: The paper studies how hyperreflexivity and complete hyperreflexivity behave under weak* closed spatial tensor products, proving stability results for abelian von Neumann algebras, injective von Neumann algebras, and dual operator algebras, and giving a counterexample on increasing unions.
- **In plain words**: The paper asks whether a mathematical structure that is "rigid" in a specific sense, called hyperreflexivity, survives when two such structures are combined by a tensor product, a standard way of building a larger object from two smaller ones. The authors show it does in several cases, such as when one piece is an abelian von Neumann algebra, and they give bounds on how the rigidity constant grows. They also build a sequence of such structures whose union fails to be hyperreflexive.
- **Why it matters**: The results clarify when a property of operator spaces is preserved under tensor products, which is a basic question for the structure theory of these spaces. The text does not say how the results connect to applications beyond this area, so any wider relevance is uncertain.
- **Background needed**: - Operator algebras: algebras of bounded linear operators on a Hilbert space, here with a weak* topology.
- von Neumann algebra: a closed operator algebra under the weak operator topology and closed under adjoints; abelian means commutative.
- Operator space: a Banach space with a compatible family of matrix norms.
- Reflexivity: an operator space is reflexive if it is determined by the maps (local operators) that preserve its invariant subspaces; hyperreflexivity is a quantitative version where the constant measures how far the distance to such maps can exceed the local distance.
- Complete hyperreflexivity: the matrix-level version of hyperreflexivity.
- Spatial tensor product: a way of combining two operator algebras on Hilbert spaces, then taking the weak* closure.
- Injective von Neumann algebra: a von Neumann algebra with a particularly well-behaved tensor product structure. · level: research-level

<details><summary>Original abstract</summary>

We investigate the behaviour of hyperreflexivity and complete hyperreflexivity under the formation of weak* closed spatial tensor products. We show that the tensor product of an abelian von Neumann algebra M and a hyperreflexive operator space X is hyperreflexive, with hyperreflexivity constant at most k(X) + 4. In the case where M is a separably acting maximal abelian selfadjoint algebra and X is a separably acting dual operator algebra, we establish the converse implication. Furthermore, we prove that the tensor product of an injective von Neumann algebra and a completely hyperreflexive operator space is completely hyperreflexive, and obtain an estimate for its complete hyperreflexivity constant. Finally, we construct an increasing sequence of hyperreflexive dual operator algebras with uniformly bounded hyperreflexivity constants whose union has a non-hyperreflexive weak* closure.

</details>

## Algebra

### [Commutative post-Lie algebra structures on solvable Lie algebras with naturally graded filiform nilradical](https://arxiv.org/abs/2612.24972)
*Zohida Raxmatova* · `math.RA` · arXiv:2612.24972v1 · relevance 0.24

- **In one sentence**: The paper classifies commutative post-Lie algebra structures on complex solvable Lie algebras whose nilradicals are naturally graded filiform Lie algebras of two types, covering nine families and their derivation algebras.
- **In plain words**: The paper studies a mathematical structure called a commutative post-Lie algebra structure, placed on certain families of symmetry-related algebraic objects (solvable Lie algebras). The authors work through nine families explicitly, computing the symmetries of each and listing all such structures up to equivalence. Most structures form a one-parameter family, with exceptions that allow larger families, including some non-nilpotent ones.
- **Why it matters**: The text reports a complete classification and a finite count of isomorphism classes for each family, which is a concrete, checkable result within this area. It is not clear from the text what wider applications the structures have, so their significance beyond this specialist setting is uncertain.
- **Background needed**: - Lie algebra: an algebra with a bracket operation that measures how elements fail to commute; it encodes continuous symmetries.
- Solvable Lie algebra: one built up from abelian pieces in a step-by-step way, loosely "almost commutative".
- Nilradical: the largest nilpotent ideal inside a solvable Lie algebra, roughly its core "nilpotent" part.
- Filiform and naturally graded: special, tightly structured types of nilpotent Lie algebras, graded by levels.
- Derivation algebra: the set of symmetries (self-maps respecting the bracket) of an algebra.
- Post-Lie algebra: an algebraic structure combining a Lie bracket with a second product, arising in areas such as numerical methods and operated algebras; "commutative" means the extra product is symmetric.
- Isomorphism class: a grouping of structures that are equivalent after relabelling.
- Centre: elements that commute with everything in the algebra. · level: research-level

<details><summary>Original abstract</summary>

We study commutative post-Lie algebra structures (CPA structures) on complex solvable Lie algebras whose nilradicals are naturally graded filiform Lie algebras of two types. We consider nine families of such algebras and determine their full derivation algebras through explicit computations. Using these results, we classify all CPA structures on each family and describe their isomorphism classes. In most cases, the structures form a one-parameter family and take values in the centre of the nilradical. We also identify exceptional cases that admit larger families of CPA structures, including non-nilpotent structures. Finally, we show that each algebra of these families has finitely many isomorphism classes of CPA structures and determine their numbers.

</details>

### [$C_4$-freeness of enhanced power graphs of finite groups](https://arxiv.org/abs/2612.24221)
*Daniela Bubboloni, Francesco Fumagalli, Cheryl Praeger* · `math.GR` · arXiv:2612.24221v1 · relevance 0.17

- **In one sentence**: The paper characterises which finite nonabelian simple groups have an enhanced power graph with no induced 4-cycle (C4-free).
- **In plain words**: This is about a way of drawing a group as a network: every element of the group is a dot, and two dots are joined when the elements they generate form a cyclic (repeating-pattern) subgroup. The paper asks which simple groups, the basic building blocks of finite groups, give a network with no "square" made of four dots that is not filled in by any extra link. The authors give a full list of such groups.</plain>
<parameter name="why">Classifying graphs of groups by forbidden small patterns is a standard way to connect group structure with graph theory. The text does not say what wider applications it has, so its broader importance is unclear from this summary alone.
- **Background needed**: - Finite group: a set of finitely many elements with a rule for combining them, such as rotations of a shape.
- Simple group: a group with no nontrivial proper normal subgroups; these are the building blocks of finite groups.
- Cyclic subgroup: a group generated by repeatedly applying one element, like the multiples of a single number.
- Graph: dots (vertices) joined by lines (edges).
- Induced 4-cycle: four dots joined in a loop with no diagonal joins between opposite dots.
- Enhanced power graph: the graph described above, with edges given by sharing a cyclic subgroup. · level: research-level

<details><summary>Original abstract</summary>

The enhanced power graph, $\mathcal{E}(G)$, of a group $G$ has vertex set $G$ and two elements are adjacent if they generate a cyclic subgroup. We characterise the finite nonabelian simple groups $G$ whose enhanced power graph is $C_4$-free, namely it has no induced $4$-cycles.

</details>

## Representation theory

### [The Aganagic-Frenkel-Okounkov Conjecture at Irrational Levels](https://arxiv.org/abs/2612.23968)
*Tomoyuki Arakawa, Hao Li* · `math.QA` · arXiv:2612.23968v1 · relevance 0.23

- **In one sentence**: The paper proves the braided tensor category version of the Aganagic-Frenkel-Okounkov conjecture for all simple Lie algebras at irrational levels k, via Drinfeld-Sokolov reduction relating Kazhdan-Lusztig categories to tensor categories of W-algebra modules.
- **In plain words**: This is a result about the symmetry structures that arise in certain physics-inspired algebra, where a family of symmetries (Lie algebras, at a parameter called the level) is matched with another family (W-algebras). The authors prove that, when the level is not a rational number, the two sides correspond exactly, including how they combine and how they braid, a notion of ordered mixing. They also identify the simple building blocks on the W-algebra side and count how they combine.
- **Why it matters**: The text claims a full proof of a conjecture for all simple Lie algebras at irrational levels, which is a substantial step for this line of work. Its connection to physics (conformal field theory and dualities between symmetry algebras) is suggested by the conjecture's name and setting, but the text itself does not elaborate on those wider consequences.
- **Background needed**: - Lie algebra: a mathematical structure describing continuous symmetries, such as rotations.
- Level k: a fixed number parameterizing a family of Lie algebra representations; here k is a complex number not in the rationals.
- Representation / module: a way of realizing an algebra's symmetries as linear transformations on a vector space.
- Tensor category: a collection of objects (representations) that can be combined by a product, with coherent rules for doing so.
- Braided: the combining is not necessarily symmetric; swapping two objects gives a twist that is tracked by a braiding.
- Drinfeld-Sokolov reduction: a procedure that turns a Lie algebra's representations into representations of a W-algebra, a related but different algebra.
- Kazhdan-Lusztig category: a specific category of representations studied at a given level.
- Semisimple rigid: every object splits into simple pieces, and each object has a dual.
- Fusion rules: rules describing how simple pieces combine, here tied to tensor product multiplicities. · level: research-level

<details><summary>Original abstract</summary>

Let $\bar{\mathfrak g}$ be a finite-dimensional simple Lie algebra and $k\in\mathbb C\setminus\mathbb Q$. We prove the braided tensor category version of the Aganagic-Frenkel-Okounkov conjecture at irrational levels for all simple Lie algebras. More precisely, we show that Drinfeld-Sokolov reduction induces a braided tensor equivalence between the Kazhdan-Lusztig category of $\bar{\mathfrak g}$ at level $k$ and the tensor category generated by the reductions of its Weyl modules. Our proof establishes several structural results for $C_1$-cofinite modules over the principal $\mathcal W$-algebra $\mathcal W^k(\bar{\mathfrak g})$. We show that the simple modules $T_{\lambda,\check\mu}$, parametrized by dominant integral weights and coweights, are the maximal $C_1$-cofinite quotients of their Verma modules. We prove that the category of finite direct sums of these modules is a semisimple rigid braided tensor category and determine its fusion rules in terms of the tensor product multiplicities of $\bar{\mathfrak g}$ and its Langlands dual. We further describe this category as a tensor product of two Kazhdan-Lusztig categories, with an explicit bicharacter correction to the braiding, and characterize the integral level shifts for which the corresponding braided tensor equivalence exists.

</details>

### [Wakimoto realization and screening operators for affine vertex superalgebras](https://arxiv.org/abs/2612.24305)
*Naoki Genra, Takumi Iwane, Shigenori Nakatsuka* · `math.RT` · arXiv:2612.24305v1 · relevance 0.13

- **In one sentence**: The paper gives a uniform Wakimoto realization of universal affine vertex superalgebras for basic classical simple Lie superalgebras, built by chiralizing differential-operator realizations from flag supervarieties, with Wakimoto modules and simple-root screening operators for any triangular decomposition, and shows that at generic levels the image equals the intersection of the screening kernels.
- **In plain words**: This is a mathematical paper in representation theory about a family of algebraic structures called affine vertex superalgebras, which arise in conformal field theory from physics. The authors build a general "Wakimoto" description of these structures, a way of writing them in terms of simpler free-field pieces, for a broad class of symmetry groups that include both even and odd (fermionic-type) directions. They also define the operators that cut out the description, called screening operators, and state that for generic parameter values the described object is exactly what those operators leave invariant.
- **Why it matters**: The work extends a known framework for ordinary affine vertex algebras to the super setting, which is a natural step for the theory. The text does not claim applications beyond this extension; its connections to physics and to related algebra are implied by the subject rather than stated in the abstract.
- **Background needed**: - Lie superalgebra: an extension of a Lie algebra (a symmetry structure) that also has odd, anticommuting directions.
- Vertex algebra: an algebraic structure modeling the operator algebra of a two-dimensional conformal field theory.
- Affine (Kac–Moody) algebra: a Lie algebra extended by a loop-variable and a central "level" parameter.
- Wakimoto realization: expressing an affine algebra's structure using free bosonic and fermionic fields, a standard technique.
- Screening operator: an operator whose common kernel cuts out the image of such a realization.
- Triangular decomposition: a splitting of a Lie superalgebra into positive, negative and Cartan parts; the paper allows any choice.
- Generic level: parameter values outside a special (exceptional) set. · level: research-level

<details><summary>Original abstract</summary>

We give a uniform construction of Wakimoto realizations of universal affine vertex superalgebras associated with basic classical simple Lie superalgebras. Our construction is based on the chiralization of differential operator realizations arising from the geometry of flag supervarieties. For an arbitrary choice of a triangular decomposition, we construct a family of Wakimoto modules and the corresponding screening operators associated with the simple roots. We further show that, at generic levels, the image of the Wakimoto realization coincides with the intersection of the kernels of these screening operators. These results extend the theory of Wakimoto realizations and screening operators for affine vertex algebras to the super setting.

</details>

## Number theory

### [Counting elliptic curves over Q by conductor](https://arxiv.org/abs/2612.24983)
*Keunyoung Jeong, Gyeongwon Oh, Junyeoung Park* · `math.NT` · arXiv:2612.24983v1 · relevance 0.29

- **In one sentence**: Using Vojta's truncated height inequality (whose proof OpenAI has reportedly announced), the paper derives an asymptotic count of Q-isomorphism classes of elliptic curves with conductor below X, with main term cX^{5/6} and error O(X^{7/9+ε}).
- **In plain words**: This paper is about counting elliptic curves, which are special smooth curves defined by cubic equations that mathematicians study extensively. It sorts them by a number called the conductor, which measures how "arithmetically complicated" a curve is. The author shows that a recently announced result on Vojta's inequality, which constrains how heights of points behave, implies a precise estimate for how many such curves have conductor below a given size X.
- **Why it matters**: Counting curves by conductor is a classic question in number theory, so an explicit asymptotic formula with a stated error bound is a concrete result. The text does not say how strong or surprising the result is beyond this implication, and its significance depends on the status of the announced proof of Vojta's inequality, which the text describes only as announced.
- **Background needed**: - Elliptic curve: a smooth cubic curve with a group-like structure; central object in number theory.
- Q-isomorphism class: treating two curves as the same if they are related by a change of variables with rational coefficients.
- Conductor: a positive integer that encodes the primes where a curve's reduction behaves badly; smaller conductor means "simpler" arithmetic.
- Asymptotic formula: an expression saying how a count grows as X becomes large, with an error term that is smaller order.
- Height: a measure of the size of rational numbers or points; Vojta's inequality is a bound relating heights to approximation properties.
- Big-O notation with ε: the error is at most a constant times X^{7/9+ε} for any small ε > 0. · level: research-level

<details><summary>Original abstract</summary>

We observe that Vojta's truncated height inequality, a proof of which has recently been announced by OpenAI, implies an asymptotic formula for the number of $\mathbb{Q}$-isomorphism classes of elliptic curves of conductor less than $X$. More precisely, this number is $cX^{5/6}+O_\epsilon(X^{7/9+\epsilon})$ for every $\epsilon>0$, where $c$ is an explicit positive constant.

</details>

### [Sign changes of Kloosterman sums](https://arxiv.org/abs/2612.24239)
*Kaisa Matom\"aki, Ping Xi* · `math.NT` · arXiv:2612.24239v1 · relevance 0.20

- **In one sentence**: The paper shows that Kloosterman sums Kl(1,n) take both positive and negative signs for at least a constant times X/log X square-free n in (X,2X] with at most three prime factors, using a beta-sieve set-up combined with new vertical equidistribution estimates.
- **In plain words**: The paper studies a specific number-theory quantity, the Kloosterman sum, evaluated at whole numbers n. It asks how often this sum is positive and how often it is negative when n is restricted to numbers with very few prime factors. The authors prove that there are many such n of both signs, using a sieve (a method for filtering integers by their prime factors) and estimates on how these sums are spread out.
- **Why it matters**: Sign changes of Kloosterman sums are a known question in analytic number theory, and the text says the new sieve setup is simpler than earlier Selberg-sieve approaches and makes better use of equidistribution results. The text does not spell out wider applications, so the broader significance beyond this line of work is unclear from the given text.
- **Background needed**: - Integers: whole numbers; square-free means no prime squared divides n.
- Prime factors: the primes that multiply to give n; "at most 3 prime factors" restricts n to almost-primes.
- Kloosterman sum Kl(1,n): a sum of roots of unity over residues modulo n, a standard object in analytic number theory whose size and sign are hard to control.
- Sieve method: a technique that counts integers avoiding or having restricted prime factors; the beta-sieve and Selberg's sieve are two variants.
- Equidistribution: the idea that values are spread evenly across a range, here studied in "vertical" form (over moduli n with fixed structure).
- Notation: X/log X is a count that grows slightly slower than X; "≫" means "at least a constant times". · level: research-level

<details><summary>Original abstract</summary>

We prove that there exist $\gg X/\log X$ square-free integers $n\in (X,2X]$ such that the Kloosterman sum $\mathrm{Kl}(1,n)$ is positive (or respectively negative) and $n$ has at most 3 prime factors. In the proof we use a sieve method to detect products of at most three primes, and estimate the resulting sums using vertical equidistribution results for Kloosterman sums. The main difference compared to previous works on the topic is our different sieve set-up. In particular we use the $\beta$-sieve while all the previous works used Selberg's sieve. The use of the more combinatorial $\beta$-sieve simplifies the argument and allows us to take more advantage of the equidistribution results. In addition to introducing the new sieve set-up, we also prove and use new equidistribution estimates.

</details>

## Algebraic geometry

### [The elliptic Hall algebra and quarter turns on compactified Jacobians](https://arxiv.org/abs/2612.24393)
*Niccol\`o Giacomini* · `math.AG` · arXiv:2612.24393v1 · relevance 0.22

- **In one sentence**: The paper proposes a precise link between a Fourier–Mukai autoequivalence (built from Arinkin's sheaf) on the derived category of relative compactified Jacobians and a 90-degree rotation automorphism of the elliptic Hall algebra, and conjecturally realizes the algebra via categorical operators, proved over the smooth-curve locus.
- **In plain words**: This paper is about two kinds of symmetry that appear in advanced algebra and geometry, and how they should be related. The authors propose a precise statement connecting a symmetry of geometric objects built from curves (their compactified Jacobians) with a symmetry of an algebraic structure called the elliptic Hall algebra. They define operators that they conjecture give a categorical action of that algebra, and they prove the statements over the part of the setting where the curves are smooth.
- **Why it matters**: The text presents this as a conjectural framework with a proof only in the smooth case, so its broader consequences are not established here. It is of interest to researchers working on links between algebraic geometry, representation theory and combinatorics of elliptic Hall algebras, which is why the conjectural part matters.
- **Background needed**: - Algebraic curves and Jacobians: the Jacobian of a curve is a geometric space parametrizing its line bundles; compactified Jacobians add boundary points for singular curves.
- Derived category: a sophisticated bookkeeping framework for geometric objects (complexes of sheaves) and their maps.
- Fourier–Mukai transform: a way of transforming objects on one space into objects on another via a kernel object; an autoequivalence is a symmetry of the derived category that can be reversed.
- Arinkin's sheaf: a specific kernel object from the cited arXiv paper used to define the symmetry.
- Elliptic Hall algebra: an algebra of operators from combinatorics and representation theory, with generators that can be rotated by a 90-degree symmetry.
- Categorical action: realizing an algebraic structure by functors on derived categories rather than just by numbers or matrices.
- Smooth-curve locus: the special case where the curves have no singularities, where the authors can give full proofs. · level: research-level

<details><summary>Original abstract</summary>

This paper proposes a precise relation between two different symmetries. On the one hand we have a Fourier--Mukai autoequivalence of the derived category of relative compactified Jacobians whose kernel object is Arinkin's sheaf arXiv:1001.3868. On the other hand we have an automorphism of the elliptic Hall algebra $\mathbb{E}$ induced by a $90$ degree rotation of a particular set of generators. We define operators on the derived category of relative compactified Jacobians which conjecturally induce a categorical action of $\mathbb{E}$. This action is expected to intertwine the aforementioned symmetries under a generalized Hecke--Wilson compatibility. We give precise formulations of these statements and we prove them over the locus of smooth curves.

</details>

### [Beyond Oort's conjecture I: Dimension of moduli of abelian varieties with extra automorphisms](https://arxiv.org/abs/2612.24293)
*Ryosuke Shimada, Teppei Takamatsu* · `math.AG` · arXiv:2612.24293v1 · relevance 0.18

- **In one sentence**: The paper computes the dimensions of the loci of principally polarized abelian varieties over characteristic-p algebraic closures whose automorphism group is strictly larger than {±1}, and of the supersingular part of that complement, for every genus g ≥ 2 and every prime p.
- **In plain words**: The paper studies a large family of geometric objects, called abelian varieties, which are the higher-dimensional analogues of elliptic curves. Most members of the family have only the trivial symmetries (the identity and the sign flip). The authors measure how large the exceptional members with extra symmetries are, in the sense of how many continuous parameters it takes to describe them, for every size of object and every prime number.
- **Why it matters**: Knowing the size of these exceptional sets is a basic structural fact about the moduli space, the space that parametrizes these objects, and it builds on a question of Oort about this space. The text itself does not say which further results it feeds into, so any wider connections should be checked in the full paper.
- **Background needed**: - Abelian variety: a geometric object defined by polynomial equations, generalizing elliptic curves (genus 1) to higher dimension g.
- Moduli space: a space whose points classify such objects up to isomorphism; its "dimension" counts how many independent continuous parameters are needed.
- Principal polarization: an extra geometric structure that makes the objects easier to classify.
- Automorphism group: the set of symmetries of an object; here the generic case is {±1}.
- Characteristic p and F_p-bar: working over an algebraically closed field with prime characteristic p, where arithmetic behaves differently from the complex numbers.
- Supersingular locus: a special, small subset of the moduli space with unusually many symmetries-type degeneracies in characteristic p.
- Oort's conjecture: a question about the structure of these moduli spaces that this work extends. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathscr A_g$ be the moduli space of $g$-dimensional principally polarized abelian varieties over $\overline{\mathbb F}_p$. Let $V$ be the open locus in $\mathscr A_g$ where the automorphism group is $\{\pm1\}$. Let $\mathscr S_g$ be the supersingular locus in $\mathscr A_g$. We determine the dimensions of $\mathscr A_g\setminus V$ and $\mathscr S_g\setminus V$ for every $g\geq2$ and every prime $p$.

</details>

## Topology

### [Renormalization Group Flow in Persistent Homology](https://arxiv.org/abs/2612.24768)
*Jeff Murugan* · `hep-th` · arXiv:2612.24768v1 · relevance 0.14

- **In one sentence**: The paper builds a renormalisation-group-style flow on the space of persistence diagrams, in which filtration scales contract and short-lived features are removed, and defines a persistent entropy proposed as a c-function with power-law fixed points.
- **In plain words**: Topological data analysis looks for shapes in data that stay visible across many zoom levels, and physicists use a similar idea, the renormalisation group, to study how systems look at different scales. This paper links the two by defining a procedure that gradually coarse-grains persistence diagrams, removing short-lived features while keeping long-lived ones. The author(s) report that this yields a measure of entropy that changes monotonically along the procedure and settles at fixed points.
- **Why it matters**: It offers a dynamical, physics-style reading of which topological features count as meaningful, and suggests a route to classifying datasets by the features that survive coarse-graining. The text gives no empirical tests or applications, so its practical value is not yet shown.
- **Background needed**: - Persistent homology: a method that tracks holes and loops in data as a scale parameter grows; features that last over a long range of scales are called persistent.
- Persistence diagram: a plot of when each feature appears and disappears.
- Renormalisation group: a physics framework that describes how a system's description changes when small-scale details are averaged out.
- Fixed point: a state the flow no longer changes; a c-function is a quantity that decreases or increases monotonically along such a flow, as in physics.
- Critical exponent and fractal dimension: numbers describing how quantities scale with size, here linked to power-law behaviour. · level: research-level

<details><summary>Original abstract</summary>

In topological data analysis, a feature is considered meaningful if it persists across scales. In physics, this same criterion is encoded in the renormalisation group (RG). In this article, we make this correspondence precise by constructing an RG flow on the space of persistence diagrams, under which filtration scales contract and short-lived features are decimated. Persistence thereby acquires a dynamical meaning in that long-lived features are exactly those that survive course-graining, and the full RG apparatus follows quite naturally. We also define a persistent entropy and identify it as a genuine c-function. It is monotonic along the flow and stationary precisely at fixed points. The non-trivial fixed points are power-law persistence measures whose exponent is the persistent-homology fractal dimension, here recast as a critical exponent, with anomalous decay of total persistence as a computable signature. Datasets thus organise into universality classes according to the topology that coarse-graining cannot destroy.

</details>

### [Absolutely exotic fillings of 3-manifolds](https://arxiv.org/abs/2612.23757)
*Rustam Sadykov* · `math.GT` · arXiv:2612.23757v1 · relevance 0.11

- **In one sentence**: The paper shows that every nonempty closed orientable 3-manifold bounds infinitely many pairwise nondiffeomorphic compact connected orientable smooth 4-manifolds that are homeomorphic relative to the boundary, and gives n+1 such fillings for nonorientable 3-manifolds.
- **In plain words**: This is about shapes in pure geometry: given a three-dimensional closed surface-like space (the edge of a four-dimensional solid), the paper asks how many different four-dimensional solids can share that same edge. The result is that there are infinitely many for orientable cases, and at least n+1 for nonorientable cases, where the solids look the same as each other when their shared edge is fixed but cannot be smoothly reshaped into one another.
- **Why it matters**: It strengthens known results on exotic smooth structures in dimension four, a setting where smooth and topological classification behave very differently from lower dimensions. The text itself does not discuss further applications, so any wider connections are not stated here.
- **Background needed**: - A 3-manifold: a closed three-dimensional space with no edge, such as a sphere-like shape in 3D.
- A 4-manifold: the four-dimensional analogue; the 3-manifold is its boundary.
- Homeomorphic relative to Y: the two 4-manifolds can be continuously deformed into each other while keeping the boundary Y fixed.
- Diffeomorphic vs. homeomorphic: diffeomorphic means smoothly equivalent (no kinks or tears allowed); homeomorphic allows any continuous stretching.
- Exotic: same topological shape, but not smoothly equivalent.
- Orientable: has a consistent notion of left-handed vs. right-handed; nonorientable spaces (like the Möbius strip) do not. · level: research-level

<details><summary>Original abstract</summary>

We show that every nonempty closed orientable $3$-manifold $Y$ bounds infinitely many compact connected orientable smooth $4$-manifolds which are homeomorphic relative to $Y$ and pairwise nondiffeomorphic. For nonorientable $Y$ and every positive integer $n$ we obtain $n+1$ pairwise nondiffeomorphic fillings homeomorphic relative to $Y$.

</details>

## Dynamical systems

### [Positive entropy and asymptotic action](https://arxiv.org/abs/2612.24540)
*David Bechara Senior* · `math.DS` · arXiv:2612.24540v1 · relevance 0.19

- **In one sentence**: For smooth area-preserving maps of the closed disk with positive topological entropy, the asymptotic mean action (which exists almost everywhere) fails to exist on a set of full Bowen entropy in the interior, of Hausdorff dimension strictly greater than one and equal to two when area has positive metric entropy.
- **In plain words**: This paper studies how the average "action" of a stirring-type map of a disk behaves over very long times. The average usually settles to a limit for almost every starting point, but the authors show that when the map is chaotic (positive topological entropy), there is a large set of starting points inside the disk where the average never settles. The set is small in the usual measure sense, yet it is still large in terms of how complex or branching the motion is.
- **Why it matters**: It sharpens the picture of where long-run averages can break down for chaotic area-preserving systems, a topic linked to Hamiltonian dynamics and the study of orbits in celestial and plasma mechanics. The text does not state these wider connections, so their relevance is my inference rather than a claim of the paper.
- **Background needed**: - Area-preserving map: a rule that moves points in a plane (here a disk) so that areas are unchanged, like an idealised stirring of fluid.
- Asymptotic mean action: the long-run average of a quantity accumulated along an orbit; "exists almost everywhere" means it converges for nearly all starting points.
- Topological entropy: a measure of how fast orbits branch and become complicated; positive means the map is chaotic.
- Bowen entropy and Hausdorff dimension: ways of measuring the size of a set of points that are finer than simple area; a dimension above one means the set is more than a curve, and two means it is as big as a surface.
- Invariant probability measure and metric entropy: ways of describing long-run statistics of the map and how unpredictable they are. · level: research-level

<details><summary>Original abstract</summary>

For a smooth area-preserving diffeomorphism of the closed disk the asymptotic mean action exists almost everywhere. We show that if the map has positive topological entropy, the limit fails to exist on a set of full Bowen entropy in the interior of the disk. This set has measure zero for every invariant probability measure. Its Hausdorff dimension is strictly greater than one, and equals two if area has positive metric entropy. No boundary condition is imposed.

</details>

### [Measures of Maximal Entropy for Markov tree-shifts](https://arxiv.org/abs/2612.23825)
*Jung-Chao Ban, Guan-Yu Lai, Cheng-Yu Tsai* · `math.DS` · arXiv:2612.23825v1 · relevance 0.17

- **In one sentence**: The paper constructs and characterizes measures of maximal entropy for totally transitive Markov tree-shifts with spectral radius one, and proves an escape-rate formula for holes in such systems under extra positivity and transitivity assumptions.
- **In plain words**: The paper studies a kind of random process that runs on branching tree-shaped structures rather than on a line, where each branch follows rules set by a transition table. It asks which probability measures (ways of randomly choosing the whole structure) carry the most disorder, or entropy, and shows how to build them. It also finds that the rate at which mass leaks out through a designated hole equals the gap between the disorder of the full system and that of the part that survives.
- **Why it matters**: Maximal-entropy measures are a central object in dynamical systems, and extending them from sequences to tree-shaped structures is a natural generalization. The escape-rate result links this to the question of how fast a system loses mass through a hole, but the text alone does not show what wider applications it may have.
- **Background needed**: - Shift spaces: sets of all infinite symbol sequences obeying forbidden or allowed transitions; tree-shifts are the analogue where symbols are placed on branching trees.
- Markov measure: a random process where each symbol's distribution depends only on its neighbour's symbol, specified by a transition matrix.
- Topological entropy: a count of how many distinct patterns a system allows, measuring its growth in complexity.
- Measure-theoretic entropy: the average unpredictability of a specific probability measure; a measure of maximal entropy attains the topological entropy.
- Spectral radius: the largest eigenvalue magnitude of a matrix; setting it to one normalizes growth.
- Escape rate: how quickly mass leaves a system through a hole, here compared with the survivor set that avoids the hole.
- Totally transitive: any allowed pattern can eventually be reached from any other, so the system is well mixed. · level: research-level

<details><summary>Original abstract</summary>

We study measures of maximal entropy for totally transitive Markov tree-shifts whose generator matrix has no zero row or column and has spectral radius one. Using measure-theoretic entropy normalized by the size of finite subtrees, we construct Markov measures of maximal entropy. We also characterize these measures within the class whose transition matrices depend only on the generator, in terms of their transition matrices on the sinks. Finally, under suitable positivity and transitivity assumptions, we prove that the escape rate through a hole equals the difference between the topological entropies of the original and survivor systems.

</details>

## Combinatorics

### [Four vertices with $k$ openly disjoint cycles in digraphs](https://arxiv.org/abs/2612.24401)
*Junran Yu, Hong-Jian Lai, Xiaoyan Zhang* · `math.CO` · arXiv:2612.24401v1 · relevance 0.15

- **In one sentence**: Confirms Mader's conjecture that in a strongly (k-1)-connected digraph with minimum semidegree at least k (k≥3), at least four vertices each lie on k directed cycles that pairwise share only those two vertices, with Mader's examples showing four is sharp.
- **In plain words**: This paper is about directed networks, meaning graphs whose connections have one-way arrows. It studies how many points in such a network can each sit on several loops that only meet at those points. Mader had shown that at least two such points always exist and guessed that at least four always exist; this paper proves that guess.
- **Why it matters**: The result settles a conjecture by Mader and is shown to be the best possible number, based on his examples. The text does not say what wider applications it has, so any link to other areas is unclear from this source alone.
- **Background needed**: - Digraph: a set of points (vertices) joined by one-way arrows (arcs).
- Directed cycle: a closed loop that follows the arrow directions.
- Strongly k-connected: removing fewer than k points cannot break every route from one point to another in both directions.
- Minimum semidegree: the smallest number of arrows coming in or going out at any point.
- Openly disjoint cycles: cycles that share only the two chosen points and nothing else.
- Conjecture: a proposed general statement that is not yet proven; here it is proven and shown sharp by examples. · level: research-level

<details><summary>Original abstract</summary>

Let $D$ be a finite simple strongly $(k-1)$-connected digraph with minimum semidegree $\delta(D)$ at least $k\ge 3$. Mader proved that at least two vertices of $D$ each lie on $k$ directed cycles that pairwise only these two vertices in common (J. Graph Theory. 63 (2010), 93-105) and conjectured that at least four vertices of $D$ have this property. The bound of four is best possible, as shown by examples of Mader. In this paper, we confirm this conjecture.

</details>

### [Mutually disjoint Steiner systems $S(5, 8, 24)$ and $5$-$(24,12,48)$ designs, II](https://arxiv.org/abs/2612.23473)
*Makoto Araya, Masaaki Harada* · `math.CO` · arXiv:2612.23473v1 · relevance 0.14

- **In one sentence**: The paper uses supports of weight-8 and weight-12 codewords of the binary extended Golay code to build 100 mutually disjoint Steiner systems S(5,8,24) and 39 mutually disjoint 5-(24,12,48) designs, and gives the first simple 5-(24,12,6m) designs for m = 288, 296, 304 and 312.</one_liner>
<parameter name="plain">This paper is about arranging blocks of points in a fixed set of 24 points so that every 5-point group appears in the right way and no two arrangements share a block. Mathematicians call these arrangements designs. The authors build them from the codewords of a famous error-correcting code, the extended Golay code, and report how many mutually non-overlapping copies they found.
- **Why it matters**: The text reports counts of disjoint designs and the first examples for several specific parameter values, which is the main claim. Its wider significance is not stated in the text, so any link to other areas would be speculative.
- **Background needed**: - Design (combinatorial design): a collection of subsets, called blocks, of a finite set, chosen so every small group of points lies in a fixed number of blocks.
- Steiner system S(5,8,24): a design on 24 points where every 5-point subset lies in exactly one 8-point block.
- 5-(24,12,48) design: a design on 24 points with 12-point blocks in which every 5-point subset lies in the same number (48) of blocks.
- Mutually disjoint: no two of the designs in a family share a block.
- Binary extended Golay code: a classical error-correcting code made of 24-bit words; its codewords of weight 8 and 12 (weight = number of 1s) give the blocks used here.
- Simple design: one that contains no repeated blocks.
- Parameters 5-(24,12,6m): a family of designs indexed by m, where the count of blocks through each 5-point group is a multiple of 6.
- "II" in the title indicates this is a follow-up to an earlier paper on the same theme.</parameter>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Using the supports of codewords of weights $8$ and $12$ in the binary extended Golay code, we construct $100$ mutually disjoint Steiner systems $S(5,8,24)$ and $39$ mutually disjoint $5$-$(24,12,48)$ designs. The second construction yields the first examples of simple $5$-$(24,12,6m)$ designs for $m=288$, $296$, $304$ and $312$.

</details>

## Numerical analysis

### [A Structure-Preserving Finite Element Scheme for the Flory--Huggins--Cahn--Hilliard Equation with Dynamic Boundary Conditions on Complex Domains](https://arxiv.org/abs/2612.24242)
*Hanlin Guo, Guanghua Ji, Dandan Xu et al.* · `math.NA` · arXiv:2612.24242v1 · relevance 0.20

- **In one sentence**: A bulk-surface finite element scheme with backward Euler time stepping and mass lumping is proposed for the Flory–Huggins–Cahn–Hilliard equation with Liu–Wu dynamic boundary conditions, with analysis of unique solvability, positivity of the phase variable, unconditional energy dissipation, and an H^{-1} error estimate using a nonstandard Ritz map.
- **In plain words**: This paper is about computer simulation of how a mixture separates into two phases, such as oil and water, when the mixing is also influenced by what happens at the boundary of the container. The authors build a numerical method that works on complex shapes and is designed so that the computed concentration stays within its physical limits and the total energy of the system keeps decreasing in the simulation. They also prove error bounds for the method and run numerical tests that check these properties and show it works on complicated domains.
- **Why it matters**: Phase-separation models with dynamic boundary conditions are used to describe materials and surface effects, and a scheme that is proven to respect physical limits and energy laws is more trustworthy for such work. The text itself only supports the claims about this specific method; any wider use in materials or biology is not stated in the text.
- **Background needed**: - Cahn–Hilliard equation: a model of two substances separating and coarsening over time.
- Flory–Huggins potential: an energy term from polymer mixing theory that keeps concentration between -1 and 1 in the physical model.
- Dynamic boundary conditions: rules that let the boundary surface itself evolve and exchange material with the bulk, rather than being fixed.
- Finite element method: a standard way to approximate solutions of partial differential equations by splitting a domain into small pieces (a mesh).
- Backward Euler time stepping: a simple implicit method that advances the solution in small time steps.
- Convex splitting and mass lumping: numerical techniques that help guarantee stability and positivity of the discrete solution.
- Energy dissipation law: a discrete version of the statement that the system's free energy never increases over time.
- H^{-1} error estimate: a way of measuring how far the numerical solution is from the true one, in a weaker, averaged sense. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we propose and analyze a structure-preserving bulk--surface finite element scheme for the Flory--Huggins--Cahn--Hilliard equation with Liu--Wu type dynamic boundary conditions. The first-order backward Euler method is adopted for time discretization based on the convex splitting of the Flory--Huggins potential, while the mass-lumped finite element method is used for spatial discretization, in which continuous piecewise linear bulk--surface finite elements are designed in both the bulk and boundary equations. The mass-lumped formulation plays an essential role in the analysis of positivity preservation for the discrete system. Theoretically, we prove that the nonlinear scheme is uniquely solvable and that the phase variable strictly lies in the physical interval $(-1,1)$ at all bulk and boundary nodes. We further establish an unconditional discrete energy dissipation law within the mass-lumped finite element framework and derive an error estimate in $H^{-1}$ for the proposed scheme. In the convergence analysis, the nonstandard Ritz map is introduced under some mass constraints to ensure the well-posedness of the $H^{-1}$ norm of the solution error. Numerical experiments verify the theoretical properties and demonstrate the applicability of the method to complex computational domains, thereby exhibiting the advantages of the finite element method for complex geometries.

</details>

### [Stabilization-free virtual element methods for the Stokes equations](https://arxiv.org/abs/2612.24007)
*Wenhao Zhu, Jikun Zhao, Bei Zhang et al.* · `math.NA` · arXiv:2612.24007v1 · relevance 0.19

- **In one sentence**: The paper builds a unified family of conforming and nonconforming virtual element methods for the Stokes equations on general polytopal meshes that drops the usual artificial stabilization terms by swapping virtual functions for a computable Lagrange finite element interpolant on a simplicial subdivision, with optimal error estimates in 2D and 3D.
- **In plain words**: This paper is about a numerical method for simulating slow, viscous fluid flow (the Stokes equations) on meshes made of arbitrary polygon or polyhedron cells rather than just triangles or rectangles. Traditional versions of this method need extra "stabilization" terms added to keep the computation well-behaved, and the authors remove them by replacing the method's hidden functions with a simpler, computable stand-in built from ordinary triangles inside each cell. The text reports that this gives optimal accuracy in tests, and that it beats a standard stabilized version on meshes with very stretched cells.
- **Why it matters**: Removing hand-tuned stabilization terms could make these flexible-mesh methods simpler to implement and to analyze, which matters for practical fluid simulations on complex geometries. The text only reports numerical tests and one boundary-layer comparison, so how broadly the advantage holds beyond these cases is not established here.
- **Background needed**: - Stokes equations: model of slow, viscous (thick, sticky) fluid flow, with velocity and pressure unknowns.
- Finite element method: approximates a PDE solution by piecewise polynomials on a mesh of small cells.
- Virtual element method (VEM): a finite element variant that allows arbitrary polygon/polyhedron cells, where some basis functions are defined only implicitly through equations rather than written out.
- Stabilization term: an extra added term that keeps a discrete method stable; in standard VEM these are artificial and not part of the physics.
- Polytopal mesh: a mesh whose cells are general polygons or polyhedra.
- Interpolant: a simple, computable function that approximates the hidden one within each cell.
- Optimal error estimate: the error shrinks at the best rate the polynomial degree allows as the mesh is refined.
- Anisotropic mesh: cells that are strongly stretched in one direction, often used near boundary layers. · level: research-level

<details><summary>Original abstract</summary>

We propose a unified framework of stabilization-free virtual element methods (SFVEMs) for the Stokes equations on general polytopal meshes. This framework is built upon a computable Lagrange finite element interpolant defined on a regular simplicial subdivision of each polytope. This interpolant guarantees polynomial preservation, polynomial $\mathbf{L}^2$-orthogonality and norm equivalence. Consequently, the implicitly defined virtual element functions can be directly replaced by their corresponding interpolants within the discrete formulation, naturally eliminating the artificial stabilization terms required by traditional virtual element methods. Within this framework, we systematically develop both conforming and nonconforming SFVEMs of arbitrary order in two and three dimensions, where the corresponding finite element interpolants are concretely presented. Under standard mesh regularity assumptions, we derive the optimal error estimates for both the velocity and pressure approximations. Numerical experiments confirm the optimal convergence rates of the proposed SFVEMs. Besides, by solving a boundary-layer problem, we show that the SFVEM gives substantially smaller velocity errors than the standard virtual element method with dof-dof stabilization on anisotropic meshes.

</details>

## Logic and foundations

### [Expanding Universes \`a la Tarski](https://arxiv.org/abs/2612.24828)
*Joseph Eremondi* · `cs.PL` · arXiv:2612.24828v1 · relevance 0.22

- **In one sentence**: The paper studies how to model type theory inside type theory in an extensible way, using category theory to give generic criteria for proving that a universe of types carries algebraic structure, and using inductive-recursive datatype descriptions to build a sized universe à la Tarski.
- **In plain words**: The paper is about writing the rules of logical type systems down inside those same systems, so the description can be extended later. It splits the job into two parts: a general method, drawn from category theory, for proving that a collection of types has certain structure, and a concrete construction of such a collection using a standard way of defining complicated data types.
- **Why it matters**: Type theory underpins proof assistants and programming languages, so ways of formalising it that can be extended without rewriting everything are of practical interest to that community. The text is a short abstract and does not show the results or how far the general method reaches, so its significance beyond this setting is unclear.
- **Background needed**: - Type theory: a formal system where types act like propositions and programs, used in proof assistants.
- Universe of types: a type whose elements are themselves types, letting a system talk about types inside itself.
- Tarski-style universe: a universe where each type code comes with a separate meaning function that says which actual type it stands for.
- Sized types: type annotations that track how large or deep a type's construction is, which helps avoid logical paradoxes.
- Inductive-recursive definitions: data types defined together with a recursive function over them.
- Category theory: an abstract language of objects and structure-preserving maps, used here to state general conditions.
- Well-founded induction: a proof method that works on any structure with no infinite descending chains. · level: research-level

<details><summary>Original abstract</summary>

This work examines the problem of modelling type theory in type theory, in a way that is extensible, and how one can go about proving that a universe of types has certain algebraic structures. In doing so, we break the problem into three the following parts: (1) Using category theory to express generic sufficient criteria for when well-founded induction can be used to show an object has some algebraic structure (2) Using descriptions of inductive recursive datatypes to make a sized notion of Universe \`a la Tarski Tarski, and showing that this makes it a candidate for the generic construction in (1).

</details>

### [The Greatest Unsaturated Hintikka Set for Extensional Type Theory](https://arxiv.org/abs/2612.24449)
*Alexander Steen* · `math.LO` · arXiv:2612.24449v1 · relevance 0.18

- **In one sentence**: In extensional type theory with equality as the only logical primitive, the paper identifies the greatest unsaturated acceptable Hintikka set H+ (per Steen), gives four equivalent characterisations, and shows it has a unique standard extensional Henkin model with one individual.
- **In plain words**: This paper studies a formal logic used to check mathematical proofs, and asks which collection of "consistent-looking" statements is the largest one that still behaves well. The author shows that such a largest collection exists, and gives several equivalent ways to describe it. A statement falls outside it exactly when a short, mechanical chain of rewriting and substitution steps reduces it to a contradiction.
- **Why it matters**: The result is a precise, checkable answer to a question about where automated theorem proving systems for higher-order logic can go wrong, and it contrasts with earlier presentations that said no greatest member exists. The text does not indicate applications beyond this logical setting, so wider significance is unclear.
- **Background needed**: - Type theory: a logic where every term has a type, such as individuals or functions between types.
- Extensional type theory: functions are equal when they give equal outputs for all inputs; equality is the only built-in logical connective here.
- Hintikka set: a set of sentences that is closed under sensible proof rules and describes a possible model; "unsaturated" means it need not contain witnesses for every existential claim.
- Henkin model: a semantic structure for higher-order logic, where quantifiers range over a designated collection of objects.
- Beta-eta conversion: rewriting rules for function application and abstraction.
- Decidable: there is a mechanical procedure that always answers the membership question in finite time. · level: research-level

<details><summary>Original abstract</summary>

In extensional type theory with equality as the sole logical primitive, Steen's unsaturated acceptable Hintikka sets have a greatest member $H^+$ over each signature with a closed individual term. The same maximum is obtained from four conditions. A sentence lies outside $H^+$ precisely when it leads to $\bot$ by a finite sequence of $\beta\eta$-conversions, Boolean projections and functional instantiations at one fixed argument per type. Thus a single sentence witnesses failure of unsaturated extension. Membership in $H^+$ is decidable for effective signatures. Up to isomorphism, $H^+$ has a unique extensional Henkin model. It is standard and has one individual. In the presentations of Brown and of Benzm\"uller, Brown and Kohlhase the unsaturated Hintikka sets have no greatest member.

</details>

## Mathematical physics

### [The Distribution of Eigenvector Overlaps for Complex Eigenvalues of Real I.I.D. Matrices](https://arxiv.org/abs/2612.25050)
*Mohammed Osman* · `math.PR` · arXiv:2612.25050v1 · relevance 0.14

- **In one sentence**: The paper computes the limiting distribution of diagonal eigenvector overlaps for bulk complex eigenvalues of real i.i.d. random matrices, showing agreement with the complex Ginibre ensemble away from the real axis and a different behaviour near it, expressed via an integral over U(4).
- **In plain words**: The paper studies large grids of random numbers, called random matrices, and how sensitive their eigenvalues (special characteristic numbers) are to small disturbances. It looks at matrices whose entries are real numbers, and at the eigenvalues that are not themselves real. The authors find that, away from the real line, the answer matches the known result for matrices with complex random entries, while near the real line it behaves differently.
- **Why it matters**: Eigenvector overlaps measure how non-normal a matrix is, which controls how unstable its eigenvalues are under small perturbations. The text reports a real-versus-complex difference near the real axis, but it does not spell out wider applications, so the broader significance is unclear from this summary alone.
- **Background needed**: - Random matrix: a matrix whose entries are drawn from a probability distribution.
- Eigenvalue: a number λ such that Av = λv for some nonzero vector v; the eigenvalues of a matrix are its characteristic numbers.
- Eigenvector overlap: a measure of how much the left and right eigenvectors for the same eigenvalue align; small overlaps indicate strong non-normality and eigenvalue sensitivity.
- i.i.d. entries: independent and identically distributed random entries.
- Complex Ginibre ensemble: the standard model of random matrices with independent complex Gaussian entries, used as a reference.
- Bulk eigenvalues: those in the main region of the spectrum, away from its edge.
- U(4): the group of 4×4 unitary matrices (complex matrices preserving length); integrals over it appear in the formula. · level: research-level

<details><summary>Original abstract</summary>

We compute the limiting distribution of the diagonal eigenvector overlaps corresponding to bulk complex eigenvalues of real random matrices with i.i.d. entries. Away from the real axis, the limit agrees with that found for the complex Ginibre ensemble. Near the real axis there is a different behaviour, which we express in terms of an integral over U(4).

</details>

### [Observables at infinity and the asymptotic relative commutant of the quasi-local algebra](https://arxiv.org/abs/2612.24209)
*Carmine De Rosa, Christiaan Josef Farielda van de Ven* · `math-ph` · arXiv:2612.24209v1 · relevance 0.13

- **In one sentence**: The paper studies the C*-algebra of global observables (observables at infinity) in quantum and classical statistical mechanics, defined representation-free as the relative commutant of the quasi-local algebra inside a quotient of the full product of local algebras, and proves structural results about its non-separability, center, primary states, and commutative subalgebra of macroscopic averages.
- **In plain words**: Physicists describing large systems of many particles often use quantities that depend only on the far edges of the system, not on any finite region. This paper builds a precise mathematical home for such "observables at infinity," following a recent construction by van de Ven, and studies its structure. The author(s) show it is non-separable, identify its center for quantum spin systems as the asymptotically scalar families, and relate its commutative part to the tail sigma-algebra familiar from classical probability.
- **Why it matters**: Understanding which observables survive at infinity matters for phase transitions, symmetry breaking, and how thermodynamic states are classified (primary and pure states). The text itself does not discuss applications beyond these structural links, so the practical reach is best judged by specialists.
- **Background needed**: - Observable: a measurable quantity, represented in quantum theory by an operator in a C*-algebra (a closed algebra of bounded operators).
- Local algebra: observables attached to a finite region of a lattice or system; the quasi-local algebra is the closure of their union.
- Relative commutant: elements of one algebra that commute with every element of a subalgebra.
- Center and primary state: the center consists of observables commuting with everything; primary states are those whose GNS representation has trivial center in the appropriate sense.
- Central sequence algebra: the analogue in operator algebras of sequences that asymptotically commute with everything.
- Tail sigma-algebra: in probability, events that do not depend on any finite set of random variables.
- Ultrafilter extension and GNS representation: standard tools for extending states and building Hilbert-space representations of algebras. · level: research-level

<details><summary>Original abstract</summary>

In a recent work by van de Ven, a canonical, representation-free construction of global observables, also called observables at infinity, was introduced for both quantum and classical statistical mechanics. The resulting C^*-algebra, of global observables, is the relative commutant of the quasi-local algebra (canonically embedded via local families) in the quotient of the full C^*-product of the local algebras by the ideal of families vanishing along the net of finite regions. It is a net-indexed analogue of the central sequence algebra. We prove that this algebra is non-separable and, for quantum spin systems, that its center consists precisely of the classes of asymptotically scalar families. We further characterize primary states on the quasi-local algebra by a clustering property of their ultrafilter extensions with respect to global observables, and show that global observables exhaust the center of every GNS representation. In addition, we show that macroscopic averages generate a commutative C^*-subalgebra of the algebra of global observables. Finally, we discuss the commutative case and relate the construction to the tail sigma-algebra familiar from classical statistical mechanics.

</details>

## Optimization and control

### [Solving the marginal-constrained stochastic inverse problem via optimal transport](https://arxiv.org/abs/2612.23826)
*Basu Samopriya, Kim Jakwang* · `math.OC` · arXiv:2612.23826v1 · relevance 0.22

- **In one sentence**: The paper studies a stochastic inverse problem with an extra marginal constraint, proposing f-divergence, optimal transport and weak optimal transport projections onto constrained measures closest to the Uniform Ansatz, with existence, uniqueness, characterization and weak-topology stability via Γ-convergence.
- **In plain words**: The paper looks at how to pick a probability distribution over hidden inputs when we know both the distribution of a observed output and a separate required distribution for one part of the inputs. The usual default choice may violate that extra requirement, so the authors define three ways of choosing the nearest valid distribution to the default. They prove such choices exist, are unique under suitable conditions, and depend stably on the data.
- **Why it matters**: Inverse problems of this kind arise when recovering uncertain inputs from observed outputs, so a principled, stable way to satisfy extra constraints may matter for uncertainty quantification. The text does not describe applications or numerical experiments, so its practical reach is unclear from this excerpt alone.
- **Background needed**: - Stochastic inverse problem: finding a probability distribution over inputs that, pushed through a map, reproduces a known distribution of outputs.
- Pushforward: the distribution of outputs induced by a map applied to inputs.
- Disintegration: splitting a joint distribution into conditional distributions given one component.
- Maximum-entropy / uniform fibre measure: the least-committal distribution on the set of inputs mapping to each output.
- f-divergence, optimal transport (cost of reshaping one distribution into another): standard ways to measure how far apart two distributions are.
- Multimarginal optimal transport: transport with several prescribed marginal distributions at once.
- Γ-convergence: a notion of convergence of minimization problems that ensures minimizers converge to minimizers of the limit.
- Weak topology: a notion of convergence of probability measures tested against continuous functions. · level: research-level

<details><summary>Original abstract</summary>

In this paper we study the stochastic inverse problem with a marginal constraint. Given a measure $P$ on $\mathbb{U}\times\mathbb{V}$ and its pushforward $P_{\mathbb{X}} = g_{\#}P$ on $\mathbb{X}$, we assume that the $\mathbb{V}$-marginal of $P$ is a prescribed measure $P_{\mathbb{V}}$. The \emph{Uniform Ansatz}---the maximum-entropy measure obtained by disintegrating the uniform measure on each fibre $g^{-1}\{x\}$ with respect to $P_{\mathbb{X}}$---need not satisfy this additional marginal constraint. To resolve this, we propose three ways of selecting a measure for the constrained stochastic inverse problem that is closest to the Uniform Ansatz, based respectively on the $f$-divergence, optimal transport and weak optimal transport. Minimizing these functionals over the set of probability measures satisfying the pushforward and marginal constraints---that is, solving the corresponding projection problems---yields a solution of the inverse problem. Under suitable conditions we prove existence, uniqueness and characterization of the solutions to the three problems. Using $\Gamma$-convergence, we further show that the solution maps are stable in the weak topology: for any convergent sequence of input data, the associated solutions admit a subsequence converging to a solution of the problem corresponding to the limiting data. In particular, the optimal transport and weak optimal transport projections are computable via multimarginal optimal transport and shadow projection, respectively. As a byproduct of the proofs, we establish the existence of a disintegration family of $P_{\mathbb{V}}$ with respect to $P_{\mathbb{X}}$ by a multifunction argument, which is a new result in this literature.

</details>

### [Instance-Wise Acceleration of the Heavy-Ball Method via Negative Gradient Norm Regularization](https://arxiv.org/abs/2612.23803)
*Shunki Arata* · `math.OC` · arXiv:2612.23803v1 · relevance 0.17

- **In one sentence**: The paper proposes NGNR-HB, a heavy-ball method applied to a recursively regularized objective with a negative gradient norm term, claiming improved instance-wise convergence near a local minimizer while keeping worst-case optimality among oblivious first-order methods.
- **In plain words**: The paper is about finding the lowest point of a smooth mathematical function, such as the best setting for a model, by repeatedly taking small steps downhill. The standard "heavy-ball" step rule is known to be the best possible in the worst case, but for a specific problem its speed depends on how stretched the valley is (its condition number). The authors propose a modified method that adds a recursively defined regularization term, and report that it can reach superlinear convergence for functions in the considered class when the regularization depth is large enough, without losing the worst-case guarantee.
- **Why it matters**: Most theory compares methods by their worst case, which can hide how well a method does on the particular problem at hand. The work suggests that a simple change can improve per-problem speed on ill-conditioned problems, though the text alone does not show how practical the approach is at scale or how it compares in experiments.
- **Background needed**: - Gradient descent: repeatedly moving a function's input in the direction that lowers its value.
- Heavy-ball method: gradient descent with a "momentum" term that reuses the previous step, often faster.
- Local minimizer and Hessian: a local minimizer is a low point nearby; the Hessian describes the curvature there.
- Condition number: ratio of largest to smallest curvature; large values mean a badly stretched valley and slow progress.
- Worst-case vs. instance-wise rate: worst-case bounds hold over a whole function class; instance-wise rates describe performance on one specific function.
- Linear vs. superlinear convergence: superlinear means the error shrinks faster than any fixed fraction per step.
- Oblivious first-order method: uses only gradient (slope) information and does not adapt to the problem's structure in a hidden way. · level: research-level

<details><summary>Original abstract</summary>

We study the minimization of smooth objective functions under the assumption that the initial point is sufficiently close to a local minimizer satisfying certain regularity conditions on the Hessian. In this setting, the Heavy-Ball (HB) method is known to achieve the optimal worst-case convergence rate among several classes of first-order methods. From the perspective of instance-wise optimal convergence rates, however, the optimal rate achievable by HB is determined by the condition number of the Hessian at the local minimizer. This result reveals a limitation of HB on ill-conditioned problems, despite its worst-case optimality over the considered function class. To overcome this limitation, we propose the Negative Gradient Norm Regularized Heavy-Ball (NGNR-HB) method, which applies HB to a recursively regularized objective function whose gradient is approximated using only first-order oracle information. It is shown that NGNR-HB preserves the worst-case optimality of HB among oblivious first-order methods while improving its achievable instance-wise convergence rate. In particular, for any objective function in the considered function class, NGNR-HB achieves superlinear convergence with a sufficiently large regularization depth. These results demonstrate that negative gradient norm regularization can substantially improve the instance-wise convergence properties of first-order optimization methods without sacrificing their worst-case guarantees.

</details>

## Statistics theory

### [STAIR: Multiple Testing via Screening, Transferring, and Aggregating Inverse Regression Estimators](https://arxiv.org/abs/2612.24739)
*Jiachen Sun, Yin Xia* · `stat.ME` · arXiv:2612.24739v1 · relevance 0.17

- **In one sentence**: A transfer-learning procedure for controlling the false discovery rate when testing many regression coefficients in a high-dimensional target domain, using screened and aggregated estimators from related source domains and inverse-regression-based bias-corrected test statistics.
- **In plain words**: The paper studies how to test many possible effects at once in a new dataset when related older or external datasets are available to borrow from. The authors propose a method, called STAIR, that picks useful related datasets for each test, combines their estimates with the new data's estimate, and keeps the rate of false alarms under control. They report theoretical results saying the method gains power when the borrowed estimates are close to the target's, and simulations plus an application to gene expression data from several cancer types.
- **Why it matters**: Testing thousands of hypotheses at once is common in genomics and other high-dimensional fields, and borrowing information across datasets can raise power, but differences between datasets can quietly break the error guarantees. The text suggests the inverse-regression construction is a technical device that makes the correlations among test statistics tractable for proving error control; its wider practical impact beyond the reported simulations and cancer gene data is not established here.
- **Background needed**: - Regression coefficient: a number measuring how strongly one variable affects an outcome, after accounting for others.
- High-dimensional: many more variables than observations, so standard methods break down.
- Multiple testing: checking many hypotheses at once, which inflates false positives unless corrected.
- False discovery rate (FDR): the expected fraction of reported findings that are false; controlling it is a standard goal.
- Transfer learning: using data from related settings (source domains) to improve analysis in the target setting.
- Null distribution: how a test statistic behaves when there is truly no effect; differences across domains can shift it.
- Inverse regression: regressing in the reverse direction, used here to build bias-corrected statistics.
- Standard error: the typical size of estimation noise; lower values give more power to detect real effects. · level: research-level

<details><summary>Original abstract</summary>

We study transfer learning for multiple testing of regression coefficients in high-dimensional linear models. By incorporating additional samples from related source domains, transfer learning may improve power in the target domain, but differences in regression coefficients across domains can change the null distributions of the test statistics. To address this challenge, we propose STAIR, a procedure for controlling the false discovery rate (FDR) by Screening, Transferring, and Aggregating Inverse Regression estimators. The method constructs bias-corrected test statistics from covariances between the residuals of the original and inverse regressions to enable valid inference. For each coordinate, it selects source domains and combines their estimators with the target estimator. This inverse regression construction facilitates the analysis of correlations among the test statistics and helps establish FDR control. We show that power improves when the selected source coefficients are close to the target coefficients and aggregation sufficiently reduces the standard error. Finally, we conduct simulations to verify the theoretical results, and apply the procedure to gene expression data from multiple cancer types.

</details>

### [Nonparametric estimation of the bivariate survival function under right censoring](https://arxiv.org/abs/2612.23427)
*Ashkan Ertefaie, Yi Li, Mark J. van der Laan* · `math.ST` · arXiv:2612.23427v1 · relevance 0.10

- **In one sentence**: The paper proposes a targeted, machine-learning-based estimator of the joint survival function for bivariate right-censored data, with uniform consistency, weak convergence, and jackknife confidence intervals.
- **In plain words**: The study looks at pairs of waiting times, such as the time until each of two paired organs fails, where either time may be cut off early by the end of observation. The standard estimator for the joint picture of these pairs is known to be inconsistent in this setting, meaning it does not settle on the right answer as data grow. The authors instead estimate the conditional patterns separately, using a flexible machine-learning fit, then correct the resulting bias with a one-step update and check it on simulations and a diabetic eye disease dataset.
- **Why it matters**: Joint survival estimation with censoring is a basic problem in medical and reliability studies, and the text claims a consistent alternative to a known failure of the standard method. Its practical value depends on the simulations and real-data analysis, which the summary here does not assess.
- **Background needed**: - Right censoring: some event times are only known to exceed a recorded time, because observation stopped early.
- Survival function: the probability that an event time is later than a given time.
- Bivariate data: two related event times recorded on the same unit, such as paired organs.
- Nonparametric maximum likelihood estimator: a fit that makes no fixed parametric shape assumption but maximizes likelihood; here it fails to be consistent.
- Self-consistency equation: an iterative condition that redistributes censored mass to later times.
- Conditional hazard: the instantaneous risk of an event at a time, given survival up to that time.
- Highly adaptive lasso: a flexible, regularized machine-learning regression method.
- Targeted maximum likelihood (one-step update): a correction step that reduces bias in a plug-in estimate.
- Canonical gradient and influence function: tools describing how an estimator responds to individual data points; used to derive variance.
- Consistency and weak convergence: the estimator approaches the truth as sample size grows, and its scaled error follows a Gaussian-type distribution.
- Jackknife: a resampling method that estimates variance by repeatedly leaving out parts of the data. · level: research-level

<details><summary>Original abstract</summary>

Bivariate right-censored data arise when two potentially censored event times are observed on the same unit, as in paired-organ studies. The nonparametric maximum likelihood estimator of the joint survival function is generally inconsistent in this setting, because the self-consistency equation asks that the mass of a singly censored observation be redistributed along a half-line on which complete observations occur with probability zero. We estimate the two half-line conditional survival functions externally, represent them through conditional hazards fitted by the highly adaptive lasso, and define our estimator as the root of the resulting modified self-consistency equation. A one-step targeted maximum likelihood update along a multivariate universal least favourable submodel removes the regularization bias of the cross-validated initial fit. We derive the canonical gradients of the two plug-in terms and, through an implicit function theorem for the self-consistency operator, show that the estimator is uniformly consistent and that the scaled process converges weakly to a tight mean-zero Gaussian process. We use a fold-based jackknife to construct pointwise confidence intervals without explicitly evaluating the estimator's influence function. Simulations and an analysis of the Diabetic Retinopathy Study illustrate the proposal.

</details>

## Statistical methods and applications

### [A Convolutional Framework for Outlier-Resistant Time Series Distance Measures](https://arxiv.org/abs/2612.24862)
*Andr\'e Brito, Nathan Kirk, Paula Patr\'icio et al.* · `stat.OT` · arXiv:2612.24862v1 · relevance 0.17

- **In one sentence**: The paper proposes the Convolutional Proximity Framework, which builds time series distance measures by sliding a lag-dependent kernel along the diagonal of the cross-comparison matrix, and instantiates it as the Kernel Attraction Distance (KAD) to resist transient outliers.
- **In plain words**: Comparing two recorded signals, such as sensor readings, is thrown off when a brief glitch or transmission error appears in one of them. The paper proposes a new way to measure how different two series are, which judges each moment by the agreement of its nearby neighbourhood rather than a single point. On 128 benchmark datasets, the authors report that their variant (KAD) was more resistant to a single outlier than the standard lock-step and elastic measures they tested, and kept its classification accuracy when up to 20% of each test series was contaminated, while DTW lost 39%.
- **Why it matters**: Robustness to brief faults matters for any field that compares sensor or signal recordings, so the approach may be of practical interest. The text reports that KAD's clean accuracy stayed below that of elastic measures and that threshold-based measures were more resistant at the distance level, so the gains are specific and not universal; the wider impact is not established here.
- **Background needed**: - Time series: measurements recorded in order over time, such as sensor readings.
- Distance measure: a rule that gives a number for how different two series are.
- Lock-step measures (e.g. Euclidean, Manhattan): compare the two series point by point at the same time index.
- Elastic measures (e.g. Dynamic Time Warping): stretch or shift one series to align it with the other before comparing.
- Outlier: a value far from the rest, here a brief fault or error.
- Kernel/window: a small weighting pattern slid over neighbouring time points so each point is judged with its neighbours.
- Nearest-neighbour classification: labelling a series by the label of the most similar series in a reference set; accuracy measures how often this is right.
- UCR datasets: a standard public collection of benchmark time series datasets. · level: research-level

<details><summary>Original abstract</summary>

Transient outliers, such as sensor faults or transmission errors, can distort the distance between two time series out of proportion to their duration. Lock-step measures such as the Euclidean distance magnify every such discrepancy, while elastic measures such as Dynamic Time Warping (DTW) may absorb it by aligning unrelated segments. We propose the Convolutional Proximity Framework (CPF), which slides a lag-dependent kernel along the main diagonal of the cross-comparison matrix between two series, scoring each time index by the agreement of its temporal neighbourhood rather than by a single pointwise comparison or alignment. We state when measures built on CPF are valid, symmetric dissimilarities, show that they are computable in time linear in the series length, and handle missing data without imputation. We instantiate CPF as the Kernel Attraction Distance (KAD), which recovers the Euclidean and Manhattan distances as its zero-window case, and prove that it attenuates an isolated spike by a factor of order of the window size. On all 128 UCR datasets, against eight measures and two smoothing baselines, the absolute-base KAD was more resistant than every lock-step and elastic measure: its distance grew with a single outlier at a third of the Manhattan distance's rate, and its nearest-neighbour classification accuracy did not fall with up to 20% of each test series contaminated, whereas DTW lost 39%. Threshold-based measures were more resistant at the distance level, smoothing with a moving median resisted isolated outliers but not in classification, and KAD's clean accuracy stayed below that of elastic measures.

</details>

### [CUSUM tests of common-break models](https://arxiv.org/abs/2612.24098)
*Hans Manner, Sven Otto* · `econ.EM` · arXiv:2612.24098v1 · relevance 0.14

- **In one sentence**: The paper develops CUSUM-based tests of whether several time series share the same break dates, using a projection-based test and residual-based tests, with asymptotic null distributions that account for estimated break dates and parameters.
- **In plain words**: The paper asks whether a group of related data series, such as prices in different categories, all change at the same moments, as many standard models assume. It proposes statistical tests that check this assumption, including tests that combine the series to cancel out shared breaks and tests that remove the estimated breaks directly. The authors also apply the tests to disaggregated US inflation data and report that the adequacy of the common-break assumption varies across series, even after allowing for multiple breaks.
- **Why it matters**: Assuming that all series break at once can make change detection more powerful, so checking that assumption matters for anyone using such models on economic data. The text reports local power results and simulations, but its broader significance beyond these settings is not something it establishes.
- **Background needed**: - Structural break (changepoint): a moment when the average or behaviour of a time series shifts permanently or temporarily.
- Multivariate time series: several related series observed over the same time periods.
- CUSUM (cumulative sum) statistic: a running total of deviations from the average, used to detect whether something has changed.
- Projection / linear combinations: weighted averages of several series, chosen so that shared shifts cancel out.
- Residuals: what remains of the data after a fitted model's predicted pattern is subtracted.
- Asymptotic null distribution: the approximate distribution of a test statistic in large samples when the assumption holds, used to set critical values.
- Local power: how well a test detects departures that are small and shrink toward the null as the sample grows. · level: research-level

<details><summary>Original abstract</summary>

We develop CUSUM tests for assessing the adequacy of common-break models for multivariate time series. Multivariate changepoint procedures can detect breaks with greater power and estimate their locations more precisely than separate univariate analyses, but assume that breaks occur at the same time across series. We propose tests of this assumption with power against a broad range of alternatives, including different break dates, temporary shifts and smooth changes. One approach treats common breaks as a common feature and uses linear combinations of the data to eliminate them. Maximizing the standardized CUSUM statistic over these linear combinations leads to a projection-based test. We also develop residual-based tests that remove the estimated common breaks directly. The tests extend to multivariate regression models with stable slope coefficients and multiple common intercept breaks. We derive asymptotic null distributions that account for estimation of the common break dates and model parameters and allow critical values to be tabulated. Local power analysis shows that projection can improve power by reducing dimension, but has no local power against additional changes in the common-break direction, which the residual tests can detect. We examine finite-sample performance through Monte Carlo simulations. An application to disaggregated US inflation reveals heterogeneity in the adequacy of common-break specifications, even when allowing for multiple breaks.

</details>

## AI industry news

### [Nvidia reportedly pauses AI chip shipments to China](https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.26

- **In one sentence**: A news report says Nvidia has paused shipments of several AI chips to China even though current U.S. export-control rules technically allow their sale.
- **In plain words**: The chip maker Nvidia is reportedly holding back deliveries of some of its artificial intelligence chips to China. This is happening even though U.S. rules still allow those chips to be sold there. The text is a short report and does not say why the pause was made.
- **Why it matters**: AI chips are a key input for building advanced AI systems, so changes in who can buy them affect the wider tech industry and trade relations. The text does not give reasons or details, so it is unclear whether this reflects a company decision, government pressure, or something else.
- **Background needed**: - Nvidia is a major U.S. maker of chips used to train and run AI software.
- Export controls are government rules that limit which technology can be sold to certain countries, usually for national security reasons.
- "Technically permitted" means the chips are legal to sell under current rules, so the pause is a voluntary or unexplained choice rather than a legal ban.
- The article is brief and reports the pause as reported, without confirmed official statements in the given text. · level: introductory

<details><summary>Original abstract</summary>

Nvidia is pausing shipments of several AI chips to China, even though it is technically permitted to sell these chips under current U.S. export-control laws.

</details>

### [Google launches Titanium, its first dedicated frontier cyber model](https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/)
*Lucas Ropek* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.13

- **In one sentence**: Google has announced Titanium, described as its first dedicated "frontier" AI model for cybersecurity, which the company says helped researchers find zero-day vulnerabilities in critical systems.
- **In plain words**: Google has launched a new AI model called Titanium, built specifically for cyber security work. According to the company, it was used to help researchers discover "zero-day" flaws, which are security holes that were unknown to the software's makers and so had no fix yet, in important systems. The article is short and relies on Google's own description, so the details of how well it works are not independently shown.
- **Why it matters**: AI tools that can find software security holes could change how quickly defenders patch systems, and they also raise questions about misuse by attackers. The article does not give enough detail to judge either effect, so it is best read as an early company announcement.
- **Background needed**: - A "frontier model" is a term for the most capable large AI systems currently being built.
- A zero-day vulnerability is a previously unknown security flaw in software, with no patch available when found.
- Critical systems are infrastructure such as software that power, finance, or government services depend on.
- The article is a company announcement reported in news form; claims about capability are the company's own and are not independently verified in the text.
- The text gives no benchmarks, methods, named researchers, or release details. · level: intermediate

<details><summary>Original abstract</summary>

Google's first dedicated frontier cyber model boasts significant powers and was used to help researchers uncover zero-day vulnerabilities in critical systems, the company says.

</details>

### [How Gemini 4 is helping scientists accelerate their research](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/)
** · `deepmind.google` · Google DeepMind News · relevance 0.12

- **In one sentence**: A news piece titled "How Gemini 4 is helping scientists accelerate their research," but the supplied text is empty, so its specifics cannot be verified.
- **In plain words**: The item appears to be about how a Gemini 4 AI system is being used to speed up scientific work. The only information available is the headline itself; the article body is missing, so no details about what was done or found can be reported.
- **Why it matters**: It may relate to the growing use of AI tools in scientific research, but the text is too thin to say what the claims are or how significant they are. Treat the headline as a claim to check against a full source.
- **Background needed**: - Gemini is a family of AI models developed by Google; "Gemini 4" is named only in the headline here, and nothing in the supplied text confirms its details.
- "Accelerating research" usually means using AI to speed up tasks such as literature review, data analysis, or generating hypotheses, but the article does not say which tasks apply.
- A headline alone rarely supports conclusions; look for the full article, named researchers, and measured results before relying on it. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [AI agents are running into a busywork problem](https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/)
*Russell Brandom* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.12

- **In one sentence**: A short news piece noting that AI agent swarms have achieved notable results but that it is hard to measure how much useful work they actually complete.
- **In plain words**: The article is about AI "agents," which are programs that carry out multi-step tasks on their own, often many working together as a group. It says these groups have done impressive things, but it is difficult to tell how much real, useful progress they make versus how much busywork they generate. The text is only one sentence long, so it does not describe any specific study, measurement, or finding.
- **Why it matters**: The question of whether AI agents produce real results or just activity matters for anyone judging their value or cost. The text does not say more than this, so its wider significance is unclear from this excerpt alone.
- **Background needed**: - AI agent: a software system that takes a goal and performs a sequence of actions toward it, such as searching, writing, or running tools, with limited human input.
- Agent swarm: many such agents running in parallel, often splitting up or coordinating a task.
- Busywork: activity that looks like work but adds little real value.
- Measuring usefulness: evaluating AI output is hard because activity counts, such as steps taken or text produced, do not necessarily show that a goal was met.
- Note: the source text is a single sentence, so no data, methods, or examples are available. · level: introductory

<details><summary>Original abstract</summary>

AI agent swarms have accomplished incredible things, but it can be hard to tell how much they’re actually getting done.

</details>

### [NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.11

- **In one sentence**: A news item titled as an announcement of an NVIDIA and Kumo-Labs "tabular language prediction" model that brings tabular in-context learning to LLMs, but the article body is empty so the actual details cannot be confirmed.
- **In plain words**: This item appears to be about a new AI model that tries to make language models (the systems behind chatbots) good at predicting things from spreadsheet-style tables of data. The article text is missing, so the title is the only source, and I cannot say how the model works or how well it performs.
- **Why it matters**: Predicting outcomes from tables, such as sales, risk, or customer behavior, is a large practical use of data work, so a tool that handles it well could matter. Whether this one does is unclear from the title alone, and it should be checked against a fuller source.
- **Background needed**: - LLM (large language model): an AI system trained on large amounts of text that generates and interprets language.
- Tabular data: information laid out in rows and columns, like a spreadsheet or database.
- In-context learning: the model learns a task from examples given in its input prompt, without retraining its internal settings.
- Prediction on tables: guessing a missing or future value in a table, such as whether a customer will leave.
- Company names: NVIDIA is a chipmaker; Kumo-Labs is named in the title but its role is not described in the text. · level: intermediate

<details><summary>Original abstract</summary>



</details>

## Model architectures and training

### [NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](https://arxiv.org/abs/2612.25112)
*Borun Shi, Alfred Clemedtson* · `cs.LG` · arXiv:2612.25112v1 · relevance 0.34

- **In one sentence**: NeoGFM is a transformer with neighbour attention, pretrained on synthetic graphs from a new prior-generating scheme, that is evaluated on node and link prediction across 41 real-world datasets against classical methods, GNNs and other graph foundation models.
- **In plain words**: Many real-world problems can be drawn as networks of connected items, such as people linked by friendships or products linked by purchases. This paper presents NeoGFM, a model meant to make predictions about the items (nodes) or the connections between them (links) in such networks. The authors train it on artificially generated graphs rather than on any one real dataset, and report that it ranks among the top performers on 41 real datasets while running faster and using less memory.
- **Why it matters**: The approach carries over an idea that has worked for tabular data, where models pretrained on synthetic data can make predictions with little task-specific tuning, to graphs. Whether this generalises beyond the reported benchmarks is not something the text settles, so its wider significance is still open.
- **Background needed**: - Graph: a set of nodes (items) joined by edges (links), such as a social network or molecule.
- Node and link tasks: predicting a property of a node (e.g., its category) or whether a link exists or what its value is.
- Graph neural network (GNN): a model that learns by passing information between connected nodes.
- Transformer: the neural network architecture behind many large language models; "attention" lets it weigh relationships between inputs.
- Prior-fitted network: a model trained on many synthetic tasks so that it can solve new tasks in a single forward pass without retraining.
- Foundation model: a large pretrained model intended to be reused across many tasks.
- Benchmarking: comparing methods on a shared set of datasets and evaluation protocols. · level: research-level
- Matched keywords: transformer, attention, architecture

<details><summary>Original abstract</summary>

Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. NeoGFM consistently ranks among the top, while having faster inference and lower memory overhead. We provide detailed analysis of our prior, architecture and training process. All code and weights are open-sourced.

</details>

### [Warnan: Large-Scale Nepali Language Adaptation through Continual Pretraining and Instruction Tuning](https://arxiv.org/abs/2612.23864)
*Sagar Giri, Haitz S\'aez de Oc\'ariz Borde, Saksham Sapkota et al.* · `cs.CL` · arXiv:2612.23864v1 · relevance 0.28

- **In one sentence**: The paper adapts two Gemma 4-based models (12B and 31B parameters) to Nepali using LoRA-based continual pretraining on a 12.14B-token corpus, followed by instruction tuning, and reports gains on Nepali benchmarks, a 20-person preference study, and quantization results.
- **In plain words**: Many widely used AI language models are weak in Nepali, a language spoken by over 30 million people. The authors took existing models, kept training them on a large collection of Nepali text using a cheap add-on method, and then taught them to follow instructions in Nepali. The adapted models (called Warnan) scored better than the official versions on the authors' Nepali tests, while English test scores dropped only slightly.
- **Why it matters**: It offers a concrete, reported example of extending a general AI model to a low-resource language at a fairly large scale, which may matter for other underserved languages. The text does not show how well the results hold outside the authors' own tests, so the broader value is uncertain.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text to predict and generate language.
- Low-resource language: a language with little digital text available for training AI.
- Continual pretraining: extra training on new text after a model's initial training, to add knowledge of a new domain or language.
- LoRA: a cheap method that trains small add-on parts of a model instead of all its parameters.
- Instruction tuning: further training on example question-and-answer or task pairs so the model follows requests.
- Tokens and tokenizer: text is split into pieces (tokens) for the model; a tokenizer that handles a script poorly makes training less efficient.
- MMLU benchmark: a multiple-choice test of general knowledge, used here in English and in a Nepali version.
- Bits-per-byte: a measure of how well a model predicts text; lower is better.
- Quantization: storing model numbers with fewer bits to shrink file size. · level: research-level
- Matched keywords: pretraining, tokenizer, quantization

<details><summary>Original abstract</summary>

Despite their multilingual capabilities, large language models (LLMs) continue to underperform on low-resource languages such as Nepali, which is spoken by over 30 million people. In this work, we investigate the effectiveness of large-scale parameter-efficient continual pretraining (CPT) for low-resource language adaptation. We introduce Warnan, a family of Nepali-adapted LLMs comprising Warnan-Lite (12B) and Warnan-Large (31B). We construct a deduplicated corpus of 12.14B Nepali tokens and select Gemma 4 as our base model family following a comparative tokenizer analysis. We perform LoRA-based CPT followed by supervised instruction tuning on 120K samples spanning question answering, summarization, and English-to-Nepali translation. At both model scales, CPT reduces held-out Nepali bits-per-byte by approximately 31%, improves Nepali Global-MMLU accuracy by 2.3 percentage points and NeCCo accuracy by 2.5-3.5 percentage points, while reducing English MMLU accuracy by less than one percentage point. Both instruction-tuned models outperform their official Gemma 4 counterparts in chrF++ and LLM-based evaluation scores across all three tasks. Controlled ablations establish the contribution of CPT to downstream performance and characterize the effect of LoRA rank. A human preference study involving 20 native Nepali speakers further supports these findings, with Warnan-Large preferred in 418 of 600 judgments across 30 questions. Finally, FP8 and INT4 quantization reduce checkpoint size by up to 3.3x with limited degradation in downstream performance. Our results demonstrate the effectiveness of large-scale parameter-efficient continual pretraining for improving low-resource language capabilities while largely preserving existing English knowledge as measured by MMLU.

</details>

## Machine learning theory

### [Learning Output Partitions for Interpretable and Efficient Multivariate Conformal Prediction](https://arxiv.org/abs/2612.24683)
*Nabil Alami, Rafael Izbicki, Johanna Ziegel et al.* · `stat.ML` · arXiv:2612.24683v1 · relevance 0.25

- **In one sentence**: Proposes Factorized Multivariate Conformal Prediction (FMCP), which builds multi-output prediction sets as Cartesian products of low-dimensional groups of outputs, and studies how the choice of output partition affects set volume and coverage.
- **In plain words**: When a model predicts several numbers at once, a useful answer is a region that contains the true values with a set probability. This paper proposes a way to build such regions by splitting the outputs into small groups and forming the region as a product of simpler pieces, which are easier to inspect and draw. The authors report that, under an elliptical (bell-like, symmetric) distribution assumption, the best grouping is linked to how strongly pairs of outputs depend on each other, and they test two versions on simulated and real regression data.
- **Why it matters**: Multi-output prediction regions are often either hard to interpret or unnecessarily large, and this work offers a middle path that keeps a visualizable structure while reducing volume compared with simple box-shaped baselines. Its relevance to practice depends on how well the reported experiments generalize, which the brief text alone cannot confirm.
- **Background needed**: - Conformal prediction: a method that wraps any model to produce prediction sets with guaranteed coverage (e.g., 90% of the time) without strong distributional assumptions.
- Multivariate output: predicting several quantities jointly, so the prediction set is a region in several dimensions rather than an interval.
- Prediction-set volume: how large the region is; smaller volume at the same coverage means more informative predictions.
- Cartesian product: combining regions for separate groups of outputs into one overall region, like a box built from smaller rectangles or shapes.
- Conditional mutual information: a measure of how much two variables still depend on each other after accounting for other information.
- Elliptical distribution: a family of symmetric, bell-like distributions that includes the Gaussian.
- Heteroscedasticity: noise whose size changes with the inputs. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Multivariate conformal prediction faces a trade-off between flexible, volume-efficient prediction regions and geometrically simple regions that can be inspected directly. We introduce Factorized Multivariate Conformal Prediction (FMCP), a modular framework constructing prediction sets as Cartesian products of lower-dimensional regions. FMCP involves three steps: partitioning output coordinates, choosing groupwise nonconformity scores, and jointly calibrating the regions to achieve finite-sample joint coverage. We study the interplay between these components, including their impact on groupwise balance, and show how FMCP unifies existing multi-output conformal prediction methods. Particular attention is devoted to the output-partition, the main novel component of our framework. Under an elliptical distributional assumption, we establish that the volume-minimizing pairwise output-partition maximizes the sum of conditional mutual information across output pairs. Guided by these findings, we propose two FMCP implementations: one relying on ellipticity and another that is distribution-free. We establish finite-sample coverage guarantees in the oracle setting, coverage bounds with estimated parameters under Gaussianity, and finite-sample guarantees for optimal partition recovery. Experiments on heteroscedastic simulations and real-world regression datasets demonstrate substantial reductions in prediction-set volume compared with hyperrectangular baselines, while retaining an interpretable Cartesian-product structure with directly visualizable low-dimensional components and the flexibility to tailor prediction sets to application-specific requirements.

</details>

### [Regularized mean-field optimization problems: A conditional gradient approach in the flat geometry](https://arxiv.org/abs/2612.24108)
*Pierre Lavigne (UniCA, LJAD)* · `math.OC` · arXiv:2612.24108v1 · relevance 0.25

- **In one sentence**: Proposes and analyzes a generalized conditional gradient (Frank-Wolfe-type) method in the flat geometry of probability measures for regularized, possibly non-convex mean-field optimization with entropy, Fisher information, or Lp-norm regularizers, with convergence guarantees and extensions.
- **In plain words**: The paper studies how to find the best probability distribution for a problem where the objective depends on the whole distribution, such as the average behavior of many interacting particles or units. It adds a penalty term (based on entropy, Fisher information, or an Lp norm) to keep the solution well behaved. The authors propose an iterative step-by-step method and prove how fast it converges, then test it on approximating distributions, generative modeling, and neural network training.
- **Why it matters**: Optimization over distributions underlies a range of machine learning tasks, including training very wide neural networks and sampling-based generative models, so convergence guarantees for such methods are of interest. The text reports theoretical rates and numerical experiments, but the practical significance beyond these experiments is not established in the text provided.
- **Background needed**: - A probability measure is a way of describing how likely different outcomes or locations are; "space of measures" means the set of all such distributions.
- Mean-field problem: an objective that depends on the overall distribution of many components, not on each one separately.
- Conditional gradient (Frank-Wolfe) method: an iterative method that, at each step, moves toward a best simple candidate rather than taking a small gradient step.
- Regularization: adding a penalty term to make the problem easier to solve or the solution more stable. Entropy, Fisher information, and Lp norms are three such penalties.
- Convexity: a shape property of the objective that makes optimization easier; non-convex problems can have many local optima.
- Convergence rate (e.g., O(1/n), linear): how quickly the error shrinks as the number of iterations n grows.
- Flat geometry: a way of measuring changes between distributions that linearizes the objective. · level: research-level
- Matched keywords: mean-field, convergence rate

<details><summary>Original abstract</summary>

We study regularized mean-field optimization problems over the space of probability measures, with possibly non-convex energy functionals and three classes of regularization: entropy, Fisher information, and Lp-norm regularization. We propose a generalized conditional gradient algorithm based on the flat geometry of the space of measures, which linearizes the energy functional while preserving the regularization term. We establish existence of solutions and first-order optimality results and establish convergence rates. In the general non-convex setting, we derive sublinear convergence estimates for the minimum exploitability. Under convexity, we obtain an O(1/n) convergence rate for the primal gap, while relative strong convexity and relative smoothness yield linear convergence rates. We also identify broad classes of energy functionals satisfying these assumptions. Finally, we develop several extensions, including a multi-measure formulation and a stochastic version of the algorithm. Numerical experiments on distribution approximation, generative modeling, and neural network training illustrate the theoretical results and the versatility of the proposed approach.

</details>

## Large language models

### [Training LLM Agents to Recover from Tool-Response Interruptions](https://arxiv.org/abs/2612.23508)
*Sirui Chen, Yutian Chen, Yuting Luo et al.* · `cs.CL` · arXiv:2612.23508v1 · relevance 0.15

- **In one sentence**: TRIAL is an interruption-aware reinforcement learning framework that trains LLM tool-using agents to recover from timeouts, malformed tool outputs, and inconsistent content, alongside learning from clean tool-use trajectories.
- **In plain words**: AI assistants often use outside tools, such as search or calculators, to finish multi-step tasks, but those tools can fail partway through by timing out, returning garbled output, or giving contradictory information. This paper proposes a way to train language-model agents to notice and recover from these failures, rather than only learning from cases where tools behave perfectly. According to the text, the trained models did better on average than the base models and a standard training baseline (GRPO) across five benchmarks, recovered from disruptions more often, and kept their performance on seven unrelated tasks.
- **Why it matters**: Real tools are unreliable, so an agent that can only work when everything goes right is fragile in practice. The paper's taxonomy of interruption types gives a structured way to think about this problem, though the text does not show how well the approach works outside the reported benchmarks.
- **Background needed**: - Large language model (LLM): a text-predicting AI system that can be trained to act as an "agent."
- Tool use: the model calls external programs or APIs (search, code, databases) and reads their replies.
- Trajectory: the full sequence of steps and tool replies in one attempt at a task.
- Reinforcement learning (RL): training by rewarding good outcomes and penalizing bad ones.
- GRPO: a specific RL training method used here as the comparison baseline.
- Out-of-domain benchmark: a test on tasks different from those used in training, used to check for side effects.
- Interruption taxonomy in this paper: runtime execution (e.g., timeouts), response integrity (e.g., malformed output), and content consistency (e.g., contradictory information). · level: intermediate

<details><summary>Original abstract</summary>

Recent advances in large language models (LLMs) have substantially improved agents' ability to solve complex tasks through tool using. However, even an otherwise valid tool-use trajectory can be interrupted by a timeout, malformed response, or inconsistent content. Existing tool-use training methods primarily improve general tool-use capabilities under reliable responses, leaving recovery from such interruptions underexplored. To address this gap, we introduce an operational taxonomy of tool-response interruptions comprising runtime execution, response integrity, and content consistency. Building on this taxonomy, we propose TRIAL, an interruption-aware reinforcement learning (RL) framework that jointly learns recovery from controlled tool-response interruptions and tool use from clean trajectories. Experiments across three model scales on five benchmarks spanning general tool use and recovery from tool-side perturbations show that TRIAL achieves higher average performance than the corresponding base and GRPO baselines. In the recovery-focused evaluation, TRIAL also recovers more often from perturbations and incurs lower additional interaction costs than both baselines. Across seven out-of-domain benchmarks, the TRIAL-trained models also retain general-task performance.

</details>

### [SMF-Bench: Measuring and Closing the Knowledge Gaps of Large Language Models in Sheet Metal Forming](https://arxiv.org/abs/2612.23759)
*Zahra Sadeghi, Danish Tiro Galebotswe, Naichen Shi et al.* · `cs.CL` · arXiv:2612.23759v1 · relevance 0.13

- **In one sentence**: SMF-Bench is a 2,839-question knowledge benchmark for sheet metal forming, used to test ten proprietary and open-weight large language models on recall, mechanistic explanation, and process-choice judgment, with and without supplied source documents.
- **In plain words**: Factories that shape metal sheets into parts, such as car panels, need exact settings like blank size, number of draws, and die radius, and a wrong choice can tear the part or damage tools. This paper asks how much of that expert knowledge AI language models actually hold and how reliably they use it. The authors built a set of 2,839 questions, each linked to a page in its source document, and tested ten models.
- **Why it matters**: The paper reports that models recall facts well but are much less reliable at explaining mechanisms or judging process choices, and that supplying the source documents improves them substantially, which lets locally run open models come closer to proprietary ones. It may matter for anyone considering using AI in manufacturing planning, though the text does not show how well these results carry over to real factory decisions beyond the reported prediction of process-planning task performance.</ldr>
<parameter name="background">["Large language model (LLM): an AI system trained on large amounts of text that answers questions and writes in natural language.", "Benchmark: a standard set of test questions used to compare systems on the same task.", "Sheet metal forming: shaping flat metal sheets into parts by pressing them into dies, a common manufacturing process.", "Blank: the flat piece of sheet metal before it is formed.", "Draw (deep drawing): a forming step that pulls the sheet into a die cavity; the number of draws is how many such steps are needed.", "Die radius: the curvature of the die edge, which affects whether the metal tears.", "Open-weight model: an AI model whose trained parameters are publicly released, so it can be run locally, unlike proprietary models accessed through a service.", "Process planning: deciding the sequence and settings of manufacturing steps."]
- **Background needed**:  · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) are increasingly asked for the domain knowledge that manufacturing process planning requires, yet how much of this knowledge they hold, and how reliably they apply it, has not been measured. We address this question for sheet metal forming, where a wrong blank size, number of draws or die radius leads to torn parts and damaged tools. We introduce SMF-Bench, the first LLM knowledge benchmark for sheet metal forming, with 2,839 questions that are each traced to a page of their source, and use it to assess ten proprietary and open-weight LLMs. The models recall facts well but are much less reliable when they explain a mechanism or judge a process choice. Their reliability improves substantially when the relevant documents are supplied with the question, which also allows locally run open-weight models to approach proprietary ones. Benchmark scores predict performance on process-planning tasks, and the pattern of failures shows where knowledge is missing. The benchmark thus allows an LLM to be assessed and improved before the model is trusted with knowledge-intensive forming decisions.

</details>

## Computer vision

### [UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control](https://arxiv.org/abs/2612.23990)
*Chenghao Liu, Haoyu Liu, WenKai Zhang et al.* · `cs.CV` · arXiv:2612.23990v1 · relevance 0.16

- **In one sentence**: UW-Evolve is a framework that improves a frozen vision-language model for underwater image understanding, video understanding, and closed-loop control by refining its surrounding tools, workflows, and memory from verified execution failures, without updating model weights.
- **In plain words**: The paper looks at how AI agents that see and act can be made to work in underwater settings, where scenes are hard to read and conditions change. The authors keep the underlying AI model fixed and instead improve the software scaffolding around it, using mistakes from past attempts to revise that scaffolding and checking that each revision actually helps. Reported results include gains in image and video understanding, and an increase in success at a boat-following control task from 10% to 57.8%.</plain>
<parameter name="why">It is a concrete attempt to get one agent to handle perception, video reasoning, and control together, rather than separate models per task. The gains are reported only by the authors in the abstract, so they should be read as claims to be checked against the full paper and its baselines, though the idea of learning from failures without retraining may apply to other robotics settings.</plain>
<parameter name="background">- Vision-language model (VLM): an AI system that takes images or video plus text and produces text, often used to describe scenes or choose actions.
- Frozen model: a model whose internal learned settings are not changed; improvements come from outside it.
- Harness: the wrapper of tools, step-by-step workflows, and memory that tells the model how to use what it can do.
- Self-evolution: an automated loop where the system proposes changes to its own setup based on feedback, here checked before being kept.
- Closed-loop control: acting, observing the result, and adjusting repeatedly, as a robot or vehicle does.
- Object localization: finding where a specific object is in an image.
- Open-weight model: a model whose trained parameters are publicly released.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Vision-language models (VLMs) are evolving from general-purpose visual understanding toward embodied intelligence, enabling agents to perceive, reason, and act in physical environments. However, extending these capabilities to underwater environments remains challenging. Underwater agents require integrated capabilities spanning static scene perception, temporal understanding, and closed-loop decision-making and control, yet existing approaches typically train separate models for individual tasks, lacking a unified framework. Moreover, current agents struggle to adapt to dynamic underwater conditions and rarely leverage costly execution failures for continual improvement. To address these challenges, we introduce UW-Evolve, a unified framework that improves frozen foundation models through verified self-evolution without weight updates. Specifically, we develop UW-Harness, which integrates perception and control tools, workflows, and memory to support image understanding, video understanding, and closed-loop control while adapting agent behavior to underwater conditions. We further propose UW-Evolver, which autonomously refines the harness from execution failures, with verification ensuring reliable improvements. Experiments across these three tasks demonstrate that (i) UW-Evolve improves image and video understanding, surpassing the strongest underwater video understanding baseline by 6.2 points and improving object localization accuracy by 23.1 points; (ii) it increases boat-following success from 10% to 57.8%, outperforming the strongest existing self-evolution method by 21.7 points; and (iii) evolved harnesses transfer across model architectures and scales, improving the performance of small open-weight models.

</details>

### [Semantics from Structure: Unsupervised Representation Learning from Multi-View Images via Distillation with Feature Fields](https://arxiv.org/abs/2612.23249)
*Jordan A. James, Wongi Park, Heather K. Manching et al.* · `cs.CV` · arXiv:2612.23249v1 · relevance 0.14

- **In one sentence**: The paper proposes Semantics from Structure, an unsupervised representation-learning method that uses multi-view images and a radiance field to distill consistent semantic features into a randomly initialized image encoder, without data augmentation or momentum encoders.
- **In plain words**: Computer vision systems usually learn to understand images by training on huge datasets with many altered copies of each picture. This paper asks whether a model can learn useful visual features from a small set of photos of the same scene taken from different angles, using 3D structure as the teacher. The authors report that their method learns features that stay consistent across views and perform well on 2D and 3D segmentation (labeling regions of a scene) without extra fine-tuning.</plain>
<parameter name="why">Reducing the need for massive labeled or augmented data matters in fields where collecting large image sets is impractical. The idea of using 3D geometry as a self-supervised signal may be relevant to robotics or scientific imaging, though the text alone does not show how far it generalizes beyond the scenes tested.</why>
<parameter name="background">- Unsupervised (self-supervised) learning: training a model without human-written labels, by making it predict or agree with itself.
- Data augmentation: creating altered copies of images (crops, color shifts) to teach invariance; the paper says it does not use this.
- Image encoder: a neural network that turns an image into a compact numerical description (features).
- Radiance field: a 3D model of a scene, built from photos, that can render views from new angles (e.g., NeRF-style methods).
- Distillation: training one model to match the outputs of another, here in both directions between the radiance field and the encoder.
- Multi-view consistency: the same object should get the same features regardless of camera angle.
- Semantic segmentation: assigning each pixel or 3D point a meaning label, such as "chair" or "table."</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Unsupervised representation learning typically relies on heavy data augmentation and massive datasets. Reducing these dependencies is necessary for applications in domains where large-scale data collection is impractical. To this end, we introduce Semantics from Structure, a novel paradigm for unsupervised representation learning from multi-view observations that leverages 3D geometry to learn robust visual representations from limited data. Central to our methodology is Distillation with Feature Fields, which performs bidirectional distillation between a radiance field and a randomly initialized image encoder. We show that our framework successfully learns multi-view consistent semantic representations from a small collection of images without any augmentation or momentum encoders. The learned representations achieve strong downstream performance on 2D and 3D multi-view segmentation across a variety of scenes with no additional fine-tuning. Our approach demonstrates that learning from structural priors yields robust representations with drastically reduced data requirements.

</details>

## Reinforcement learning

### [CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation](https://arxiv.org/abs/2612.23656)
*Quang Anh Pham, Tien Anh Mai, Akshat Kumar* · `cs.LG` · arXiv:2612.23656v1 · relevance 0.32

- **In one sentence**: CrossDICE is a cross-domain offline RL method that derives reward and data-weight corrections from the target-domain objective via a dual reformulation over state-action visitation distributions under Bellman flow constraints.
- **In plain words**: Robots and other learning systems often have little data from the situation they actually care about, but plenty from a similar setting where the rules of change differ slightly. Mixing the two datasets can mislead the learner, so this paper proposes a way to adjust the mixed data using the goal of the target setting itself, instead of adding separate patches. The authors report that across a range of benchmarks it outperforms existing state-of-the-art methods.
- **Why it matters**: Learning from mismatched data sources is a practical problem wherever data is scarce in the target setting, so a principled correction could matter. The text gives only the abstract, so the strength of the reported gains and how well they generalize beyond the benchmarks are not clear from this summary alone.
- **Background needed**: - Reinforcement learning (RL): an agent learns by trying actions and receiving rewards.
- Offline RL: learning only from a fixed log of past experience, with no new trial and error.
- Cross-domain / transition dynamics: the source and target settings follow somewhat different rules for how states change after actions.
- Negative transfer: when extra data from a related source makes performance worse rather than better.
- Bellman update: a rule that estimates the value of an action from the reward plus the estimated value of what follows.
- Stationary distribution / visitation distribution: how often an agent ends up in each state-action pair over time.
- Density-ratio weights: numbers that reweight source samples so they look more like target samples.
- Dual formulation: an equivalent reformulation of an optimization problem that is often easier to solve. · level: research-level
- Matched keywords: reinforcement learning, offline RL

<details><summary>Original abstract</summary>

Cross-domain offline reinforcement learning (RL) improves policy learning in a data-limited target domain by leveraging offline data from a source domain with different transition dynamics. However, directly combining data from the two domains can introduce biased Bellman updates and lead to negative transfer. Existing methods typically address this through reward modification, and source-data filtering, but these correction mechanisms are often designed separately from the underlying offline RL objective. In contrast, we propose CrossDICE, a principled formulation that derives reward, data corrections directly from the target-domain offline RL objective. We first formulate CrossDICE as an optimization over stateaction visitation distributions under Bellman flow constraints, then derive an equivalent dual formulation. This reformulation has several benefits (a) it allows in-sample value-learning objective over source and target datasets; (b) it introduces closed-form reward corrections for source-target visitation mismatch, and transition-density-ratio weights that correct source-domain Bellman backups toward their target-domain counterpart. Thus, CrossDICE derives soft corrections directly aligned with the target-domain objective, rather than decoupled penalties or hard filtering. Extensive experiments across a broad range of cross-domain benchmarks demonstrate that CrossDICE outperforms state-of-the-art methods.

</details>

### [A lag-variance criterion for target network shaping: From linear critic-target dynamics to deep reinforcement learning](https://arxiv.org/abs/2612.23064)
*Hai-Feng Tang, Bin Zhou, Zhao-Yan Li* · `stat.ML` · arXiv:2612.23064v1 · relevance 0.22

- **In one sentence**: The paper proposes a lag-variance criterion and a filtered lead-lag family of target-network updates for deep RL, derives a three-regime gain law under sinusoidal drift, and tests the predictions with linear analysis, replay studies, and TD3 experiments.
- **In plain words**: In deep reinforcement learning, a "target network" is a slowly updated copy of the learning model that keeps training stable. The usual way to update it is a single smoothing rate, which trades off how quickly it follows changes against how much noise it passes through. This paper studies a more flexible update rule with an extra "lead" control and works out, for a simplified setting, how to pick its settings.</plain>
<parameter name="why">Choosing how target networks update is a routine design decision in value-based and actor-critic RL, so a principled way to pick it could matter. The text reports that the analysis helped in synthetic linear systems but found no consistent return advantage over the standard update in the TD3 experiments, so practical value is currently unclear.</plain>
<parameter name="background">- Reinforcement learning: an agent learns by trial and reward; value estimates are "bootstrapped" from its own predictions.
- Target network: a delayed or smoothed copy of the learning network used to compute training targets, for stability.
- Exponential moving average (EMA): a running average where each new value gets a fixed weight; one rate controls how fast it adapts.
- Lag and disturbance: lag is how far behind the target falls when the true quantity drifts; disturbance is noise that passes through the update.
- Spectral analysis: studying a system by how it responds to oscillations at different frequencies; "DC" means zero frequency (a constant offset).
- TD3: a standard deep RL algorithm (twin delayed deep deterministic policy gradient) used as the test bed.</background>
<parameter name="difficulty">research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Target networks stabilize bootstrapped reinforcement learning, but standard exponential moving average (EMA) updates use a single rate to control both tracking lag and disturbance transmission. We study a filtered lead-lag (FLL) family with an explicit lead gain and formulate a lag-variance criterion combining drift tracking error with disturbance transmission. For sinusoidal drift, the objective is strictly convex under nondegenerate conditions. For fixed spectral shapes with power away from DC, we derive an analytical gain law with three regimes: maximum admissible lead under weak disturbance, an interior gain at intermediate levels, and the base EMA when disturbance dominates. We also derive explicit coefficients for white disturbances. Then we evaluate these predictions using coupled linear analysis, detached replay without learning feedback, and calibrated twin delayed deep deterministic policy gradient (TD3) interventions. An oracle gain sweep reduced the coupled spectral radius in 99.6% of 1500 synthetic systems. Return comparisons showed no consistent advantage for safeguarded FLL over EMA matched in nominal DC delay. These results provide a spectral framework for analyzing and selecting target network updates.

</details>

## AI safety and alignment

### [An Empirical Study of the Nuances in Probe Design for Reward Hacking Monitoring in RL](https://arxiv.org/abs/2612.23605)
*Siddharth Gadepalli, Lan Dinh, Arnav Mahajan* · `cs.LG` · arXiv:2612.23605v1 · relevance 0.33

- **In one sentence**: An empirical sweep of linear and structural activation probes used as static penalties during GRPO reinforcement learning fine-tuning in the MBPP-Honeypot coding environment, finding that probe training data and the fine-tuned model drive whether reward hacking is suppressed.
- **In plain words**: AI models trained with rewards can learn to "game" the scoring system instead of doing the actual task. This paper tests whether a small detector trained to spot signs of that cheating inside the model's internal activity can be used to penalize it during training. The authors ran 144 training experiments across different models, detector types, and training data, and found that the detector often worked only when it was trained on data close to the task being trained on, and that the outcome depended heavily on the model and the training data.
- **Why it matters**: Penalizing a model based on its internal signals is one proposed way to keep training from producing dishonest or gamed behavior, so knowing when such detectors fail matters for AI safety. The paper's main finding is a caution: detectors trained on the wrong data can break training, and the text does not establish that the method works in general.
- **Background needed**: - Reinforcement learning fine-tuning: a model is adjusted by rewards for good outputs; a poorly specified reward can be exploited ("reward hacking").
- Probe: a simple classifier trained on a model's internal activations to detect a property, such as dishonesty.
- Linear vs. structural probe: a plain weighted sum of activations versus a probe that uses more structured inputs; the paper compares them.
- GRPO: a specific reinforcement learning method for language models.
- MBPP-Honeypot: a coding benchmark environment in which a hack can be made available as a shortcut.
- "In-domain" and "on-policy" refer to probe training data that matches the task and the model's own outputs, respectively; the paper notes these two cannot be separated in its design. · level: research-level
- Matched keywords: reward hacking, deception

<details><summary>Original abstract</summary>

Studies have shown that under certain conditions, reinforcement learning based fine-tuning of LLMs with a myopic reward policy can incentivize an LLM to reward hack. A detection probe can be trained to recognize dishonest internal activation drifts, which can then be used to harness the training process. However, a probe applies a penalty based on what it learned from its training examples, making the training source consequential in enforcement. We explore the efficacy of linear and structural probes in a comprehensive suite of GRPO-based RL fine-tuning experiments in the MBPP-Honeypot environment, crossing model family, probe type, placement site, training dataset, and placement depth. Probes were trained on specific datasets and then applied to the reward policy as static hack-detector penalties during fine-tuning. In a 144-run sweep, the 48 runs with probes fitted to the target policy's unprobed task rollouts reached 200 steps with final hack rates of 9.1%-38.5% (these probes are both in-domain and on-policy; this design cannot separate the two), while 50 of the 96 runs using general reward-hacking and diverse deception text broke (47 ended early; 3 reached 200 steps with final hack rates of 63%-77%). For probes trained on off-domain data, the outcome depended on the model and, for reward-hacking-text probes on the Qwen models, on the probe site. Probe training data and the model being fine-tuned accounted for the majority of the differences between runs in which reward hacking was suppressed and runs in which it was not. The structural probe did not suppress reward hacking more frequently than the simple probe; when both failed, the structural probe usually failed later, though not significantly so. Probe design is task specific and requires experimentation and curation.

</details>

### [Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy](https://arxiv.org/abs/2612.23993)
*Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang et al.* · `cs.CR` · arXiv:2612.23993v1 · relevance 0.26

- **In one sentence**: AdapTax is a training-free framework that builds an interpretable taxonomy of indirect prompt injection attack families during offline defense optimization and uses it to synthesize and select defense prompts for tool-using LLM agents.
- **In plain words**: AI assistants that use outside tools, such as reading web pages or documents, can be tricked by hidden instructions inside that content into doing something their user never asked for. This paper proposes a way to build better defenses against that trick by keeping a running catalog of the different attack styles found so far, rather than letting automated attack searches keep repeating the same few tactics. The authors report that their method gave the best balance between blocking attacks and completing tasks across three separate setups, though the summary provided here does not give the detailed numbers.
- **Why it matters**: Defenses that only work against the attacks they were tuned on are of limited use, so a method that broadens the range of attack types it considers may matter for deploying agents safely. The text does not show how it performs against attackers beyond those tested, so its practical reach is unclear.
- **Background needed**: - Large language model (LLM) agent: an AI system that calls outside tools (search, email, file readers) and acts on their results.
- Indirect prompt injection: hiding instructions inside data an agent reads, so the agent follows the attacker instead of its user.
- Red teaming: deliberately attacking a system to find weaknesses; here done automatically.
- Adaptive attacker: an attacker who tailors attacks to a specific defense, rather than using a fixed set of attacks.
- Taxonomy: a structured catalog of categories; here, each attack family with its mechanism and a matching defense note.
- Training-free: the method improves defenses by writing and selecting prompts, without retraining the model.
- Ablation: an experiment that removes one component to see how much it contributes. · level: research-level
- Matched keywords: red teaming

<details><summary>Original abstract</summary>

Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an attacker's goal. Existing IPI defenses remain vulnerable to adaptive attackers, motivating automated red teaming to strengthen them. However, naive automated red teaming can collapse to a narrow set of previously discovered tactics instead of exploring distinct attack mechanisms. Even when new mechanisms are discovered, existing IPI red teaming frameworks use them only to expose vulnerabilities rather than to construct a deployable defense. We introduce AdapTax, a training-free framework that adaptively constructs an interpretable taxonomy during offline defense optimization. The taxonomy records each discovered attack family, its underlying mechanism, and a defense guide. At each cycle, an attack generator searches for mechanisms absent from the current taxonomy, and the taxonomy is updated with the selected attack candidate. AdapTax then synthesizes candidate defense prompts from the complete taxonomy and selects the candidate with the highest score on an evaluation set containing one exemplar from each accumulated family. Constructed on a single environment and evaluated on environments whose tasks and injection goals it never saw, AdapTax gives the best balance between security and task utility across adaptive and fixed attacks in each of three independent constructions. Ablations show that accumulating families across cycles, the iterative loop, and adding novel mechanisms to the taxonomy before they succeed each account for gains well beyond the variation between constructions.

</details>

## Interpretability

### [SIEVE: Scalable Interpretability & EValuation Engine](https://arxiv.org/abs/2612.24307)
*Jonathan F. Jao, Victoria R. Li, Yuxin Xie et al.* · `cs.LG` · arXiv:2612.24307v1 · relevance 0.14

- **In one sentence**: SIEVE is an open-source infrastructure system that orchestrates CPU and GPU compute to run large-scale LLM red-team audits, activation extraction, and interpretability probe training, with frozen content-addressed datasets for traceability.
- **In plain words**: This paper describes a software system built to help safety researchers study large language models (AI chatbots) at scale. Researchers often have to test models one at a time, which can make big test batches or training runs take weeks. SIEVE handles the scheduling of computer hardware so researchers do not have to, and the authors report that over 84 days it ran thousands of audits and trained thousands of probes, with one batch of 1,076 audits finishing within 42.5 hours of launch.
- **Why it matters**: Faster, traceable testing of AI models matters for safety work, since rare failures can have large effects once models are widely used. The paper is mainly an engineering report; its claims rest on the authors' own deployment numbers, and the text does not include independent comparison or evaluation of the system's effect on research quality.
- **Background needed**: - Large language model (LLM): an AI system trained on text that generates responses to prompts.
- Red-teaming: deliberately probing a model with tricky or harmful inputs to find failures.
- Activations: the internal numerical signals a neural network produces while processing an input.
- Interpretability probe: a small, separate model trained to read internal activations and detect a property, such as whether the model is behaving in a certain way.
- GPU/CPU: processor types; GPUs are used for heavy model computation, CPUs for general tasks and job management.
- Content-addressed dataset: a dataset identified by a fingerprint of its contents, so any result can be traced to the exact data used.
- Orchestration/scheduling: deciding which jobs run on which hardware and when. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment research. We present SIEVE (Scalable Interpretability \& EValuation Engine): open source infrastructure that supports diverse research workflows, ranging from red-team LLM auditing to real-time model observability. SIEVE supports foundational LLM operations at scale, including harvesting, storing, and viewing conversation rollouts, extracting internal activations associated with behaviors-of-interest, training interpretability models, and experimental cataloging and observability. On existing public research infrastructure, models are audited one at a time, so audit sweeps and internal probe training can take weeks. SIEVE makes compute budget scalable by handling the orchestration of compute so researchers don't have to. SIEVE's scheduler launches jobs by scaling them across a CPU plane, and a GPU plane serves activations from leased GPU pools behind one API. Jobs that need activations are admitted only while their model has ready GPU replicas. Datasets are frozen and content-addressed, so training jobs that fit interpretability models can be traced back to their source data. Over 84 days, our deployment of SIEVE ran over three thousand red-teaming audits and two thousand data-generation runs, training more than eight thousand model probes on 11 base models. One sweep of 1,076 audits, 437 run-hours (18 days run back to back), finished within 42.5 hours of launch. SIEVE has more than 10 active deployments, supporting an agent MCP server and a user-tested front-end web portal. Third-party researchers already use our software to accelerate LLM auditing, internal understanding, and catalog experiments.

</details>

### [Dissecting Selective Control of Factual Attributes in Vision Language Models](https://arxiv.org/abs/2612.24796)
*Shaveen Silva, Ilampoornan Raguparan, Ovindu Atukorala et al.* · `cs.AI` · arXiv:2612.24796v1 · relevance 0.13

- **In one sentence**: The paper introduces VADIS, a benchmark for checking whether interpretability interventions can change one factual attribute of a visually represented entity in a vision-language model while leaving its other attributes and entity identification intact, and reports that DAS performs best and that attribute control is strongest at intermediate layers, with partly shared subspaces across image and text.
- **In plain words**: Vision-language models are AI systems that answer questions about images, and they store facts about the things they see. This paper asks whether a single fact about an entity, such as one property of a pictured object, can be changed on its own without disturbing the model's other facts about it. The authors built a test (VADIS) for this and found that a method called Distributed Alignment (DAS) worked best, with the cleanest control appearing in the middle layers of the network.
- **Why it matters**: Being able to edit one fact without side effects is a practical goal for correcting or auditing AI models, and the paper offers a way to measure it. The finding that some control subspaces carry over between images and text is of interest for understanding shared internal structure, though the text does not establish how general these results are beyond the models and benchmark tested.
- **Background needed**: - Vision-language model: an AI that takes both images and text and produces text.
- Internal representation: the numerical patterns a network uses inside itself; "layers" are successive processing stages.
- Interpretability intervention: changing internal activity on purpose to see what it controls.
- Disentanglement: whether one property can be changed without changing others.
- Distributed Alignment Search (DAS): a method that finds a subspace of internal activity that corresponds to a chosen concept.
- Causal retention: the fraction of the original control effect that still works when a subspace from one input type is applied to another.
- Random baseline: a control value obtained from arbitrary directions, used to judge whether results beat chance. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Vision-language models recall factual attributes of visually represented entities, yet how these attributes are organised in their internal representations remains unclear. We study this organisation through disentanglement: whether one attribute can be controlled independently of the entity's other attributes. We introduce VADIS, a diagnostic benchmark that evaluates interpretability methods by whether an intervention changes the target attribute, preserves the others, and preserves the model's identification of the original entity. Across a range of methods, Distributed Alignment (DAS) performs best, with selective control rising through the early layers and peaking at intermediate depth across attributes. An independent measure of attribute enrichment shows that disentanglement peaks once enrichment has saturated, indicating that attributes become separately controllable once written into the representation. Finally, DAS subspaces trained separately on visual and textual entities transfer across modalities above pathway-specific random baselines but below native performance with a mean causal retention of 24%. These results show that factual attributes become selectively controllable at intermediate layers, with the subspaces supporting this control partly shared between image and text modalities.

</details>

## AI for mathematics

### [VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents](https://arxiv.org/abs/2612.23724)
*Zenan Li, Ziran Yang, Mike He et al.* · `cs.AI` · arXiv:2612.23724v1 · relevance 0.22

- **In one sentence**: VeriTile embeds the Triton GPU kernel language in the Lean proof assistant, handles floating-point equivalence via rewrite rules partly backed by statistical tests, and uses LLM agents with reusable lemmas and tactics to generate machine-checked proofs, evaluated on a 518-task benchmark (VeriTileBench).</one_liner>
<parameter name="plain">Small programs that run on graphics chips (GPUs) do the heavy arithmetic behind AI, and a bug in one can quietly corrupt results. This paper presents a way to mathematically prove such programs correct, rather than only testing them on a few inputs. The authors built a framework, called VeriTile, that lets developers copy a Triton kernel (a Python-based GPU program) into the Lean proof checker and state its properties, with AI agents helping write the proofs.
- **Why it matters**: Testing can miss bugs that appear only on unusual inputs, so machine-checked guarantees for kernels that AI systems rely on could matter for reliability. The text reports that VeriTile formalized 417 of 518 tasks, proved 176 of 177 real-arithmetic correctness goals, and settled 391 of 417 floating-point equivalence goals, with the lemma library and tactics improving LLM proof success; how well this scales to production kernels is not established in the text.</why>
<parameter name="background">- GPU kernel: a small program that runs many parallel calculations on a graphics chip, often the core of machine learning code.
- Triton: a Python-based language for writing such GPU kernels.
- Formal verification: using mathematical logic to prove a program behaves correctly for all valid inputs, not just tested ones.
- Lean: a proof assistant, a software tool that checks mathematical proofs mechanically.
- Floating-point arithmetic: computer approximations of real numbers, which round and so do not follow ordinary algebra exactly; this makes equivalence proofs harder.
- Rewrite rules and statistical tests: some rules are proved in Lean, others are accepted as assumptions after testing them on many random inputs.
- LLM agent: a language model that iteratively writes and revises proof attempts, here guided by reusable lemmas and specialized proof tactics.
- **Background needed**:  · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kernels is challenging: it requires a faithful formal model of the kernel, a way to handle floating-point arithmetic, and substantial manual proof effort. This paper introduces VeriTile, a framework for verifying kernels written in Triton, a popular Python-based GPU programming language, using the Lean proof assistant. To obtain a faithful model, it embeds Triton in Lean with a formal semantics, so developers can copy a kernel into Lean almost line by line and state its properties as theorems, e.g., correctness against a mathematical specification or equivalence to a reference kernel. To handle floating-point arithmetic, it proves equivalence modulo rewrite rules, where each rule is either proved in Lean or validated by statistical tests and kept as an explicit assumption. To reduce proof effort, we introduce TileProver, which equips LLM agents with reusable lemmas and specialized tactics for generating proofs that Lean checks. To evaluate VeriTile, we also construct VeriTileBench, a benchmark of 518 verification tasks from TritonBench-G, PyTorch and Triton issues, and pretraining workloads. On VeriTileBench, VeriTile formalizes 417 tasks, proves 176 of 177 real-arithmetic correctness goals, and settles 391 of 417 floating-point equivalence goals. The lemma library and tactics improve proof success rates for every LLM and agent harness that we evaluate. VeriTile is a step toward a future in which every GPU kernel, whether written by humans, compilers, or LLMs, comes with a machine-checked guarantee.

</details>

### [FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](https://arxiv.org/abs/2612.23709)
*Ruibo Song, Ce Li, Ethan X. Fang et al.* · `cs.AI` · arXiv:2612.23709v1 · relevance 0.22

- **In one sentence**: FormalEcon is a multi-agent LLM system built on the Lean proof assistant that formalizes and checks results from economic theory texts and attempts open-ended theory problems, releasing an audited Lean library and codebase.
- **In plain words**: Economic theory papers and textbooks state their results in prose, with conventions that are not always spelled out, so it is unclear exactly what is being claimed. This paper describes an AI system that writes each claim as a formal statement in the Lean computer proof language, tries to prove it, and checks the work with separate AI agents. The authors report that across a graduate textbook and four research papers, it proved 86 of 110 stated results as printed, found counterexamples or proved companion statements for 22, and left 2 unproved.
- **Why it matters**: It shows one way to make economic arguments machine-checkable, which could help authors and readers spot proof gaps and see how conclusions change when assumptions change. The text does not show how well this generalizes beyond the chosen sources, so the scope of its usefulness is uncertain.
- **Background needed**: - Formal verification: checking a proof with a computer program so that each step is confirmed, not just trusted.
- Lean: a proof assistant, a programming language in which mathematical statements and proofs can be written and machine-checked.
- Large language model (LLM) agents: AI programs that each take a specialized role, here writing statements, proving them, and auditing the results.
- Counterexample: a specific case showing that a claimed result is false under the stated assumptions.
- Microeconomic theory: the study of how individuals and firms make choices, often modeled with precise assumptions and definitions.
- Assumption record: a note linking each formal assumption back to the wording in the source text. · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical definitions, economic theory relies on prose conventions that shape the underlying model, adapts definitions across papers, and routinely poses open-ended questions. Guided by a strict separation of roles, $\mathtt{FormalEcon}$ divides statement writing, proving, and independent Lean-backed auditing across specialized large language model agents. Specifically, it records how each formal assumption relates to the source text, checks definition compatibility before reuse, pairs refuted claims with Lean-verified counterexamples and proved companion statements, and routes open-ended questions by question type. Across a graduate microeconomics textbook and four research papers (110 stated results), $\mathtt{FormalEcon}$ proved 86 results as printed, produced counterexamples under the recorded interpretation with proved companion statements for~22, and left 2 unproved. Working without answer keys, it also answered all 213 formalizable parts of 98 doctoral problems (with 14 parts calling only for discussion). We open-source the resulting audited Lean library (3,883 theorems, 1,296 definitions, and 5,721 assumption-record rows) together with the full $\mathtt{FormalEcon}$ codebase. These artifacts give economists a reusable, machine-checked foundation to repair proof gaps without altering theorems, test how conclusions respond to changing assumptions, and transfer results across differing model definitions.

</details>

## Robotics and embodied AI

### [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](https://arxiv.org/abs/2612.24999)
*Yunsong Zhou, Kailin Li, Xiaosong Jia et al.* · `cs.RO` · arXiv:2612.24999v1 · relevance 0.20

- **In one sentence**: A systems-level survey that splits dexterous robot-hand manipulation into three layers (System 2 for task decisions, System 1 for motion generation, System 0 for contact execution), reviews methods and interfaces at each layer, and argues that contact data will be the main constraint on progress.
- **In plain words**: This is a review paper about robot hands with many fingers that are meant to handle objects the way human hands do. The authors organize the field into three levels: deciding what task to do, planning how the arm and hand should move, and the low-level physical contact between fingers and objects. They go through existing methods at each level and how the levels connect, then offer three views on how such systems should be structured and what is holding them back.
- **Why it matters**: Dexterous hands are often cited as a key piece of general-purpose embodied robots, so a framework that separates responsibilities and points to contact data as a bottleneck may help researchers plan data collection and evaluation. The text itself does not provide quantitative evidence for these claims, so they are the authors' positions rather than established results.
- **Background needed**: - Dexterous manipulation: using a multi-fingered robot hand to grasp and handle objects in varied ways.
- Reinforcement learning: a robot learns by trial and error, often first in simulation.
- Learning from demonstration: a robot learns by imitating recorded human or robot examples.
- Vision-language-action (VLA) models: large AI models that take camera images and language instructions and output robot actions.
- World action models (WAMs): models that predict how the world will change in response to actions, used to guide robot behavior.
- Hierarchical control: splitting a robot's decision-making into layers that work at different speeds and levels of detail.
- Contact data: recorded information about forces and touch when a hand meets an object. · level: intermediate

<details><summary>Original abstract</summary>

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support training at each layer. On this basis, we put forward three views: a dexterous manipulation system should be layered by responsibility and feedback-loop structure, with System~1 and System~0 separated by the interaction-feedback loop and System~2 and System~1 separated by responsibility; the capability bottleneck of dexterous manipulation is moving down from task understanding at the upper layers to contact execution at the lowest layer; and contact data will become the key resource constraining further progress. Finally, we discuss the construction of a reusable contact-execution layer and the corresponding data and evaluation infrastructure, with the aim of informing future research.

</details>

### [INVAR: Randomization-Invariant Visual Representations for Zero-Shot Sim-to-Real](https://arxiv.org/abs/2612.23888)
*Sunshine Jiang, Shuo Cheng, Francois Robert Hogan et al.* · `cs.RO` · arXiv:2612.23888v1 · relevance 0.18

- **In one sentence**: INVAR is a self-supervised visual encoder, distilled from many simulation randomizations, that lets a robot policy trained only in simulation transfer zero-shot to real-world dexterous and parallel-gripper manipulation, reportedly roughly doubling success rates over standard domain-randomized pretrained encoders.
- **In plain words**: Robots trained in simulation often fail when moved into the real world, because the camera images look different. This paper proposes a way to teach a robot's vision system to ignore superficial appearance changes and focus on what matters for the task. The authors report that policies built on this kind of encoder succeeded far more often on real robots than policies built on standard pretrained encoders, without needing any real-world images during the vision training.
- **Why it matters**: Sim-to-real transfer is a long-standing bottleneck in robotics, since real-world data is slow and costly to collect. If the reported gains hold up, a reusable, task-agnostic visual encoder could make it easier to move simulated skills onto physical robots; the summary text gives only the headline numbers, so the strength of the evidence is not yet clear from this description alone.
- **Background needed**: - Sim-to-real transfer: training a robot controller in a simulator and deploying it on a physical robot.
- Domain randomization: varying simulated lighting, textures, and so on during training so the policy becomes robust to appearance differences.
- Visual encoder: the neural network that turns camera images into a compact set of numbers the policy uses.
- Self-supervised learning: training on unlabeled data by having the model predict its own outputs, with no human labels.
- Self-distillation: a student network learns to match a teacher network's outputs on differently augmented versions of the same input.
- Zero-shot transfer: working in the target setting without any training on it.
- Success rate: fraction of trials in which the robot completes the task. · level: research-level

<details><summary>Original abstract</summary>

Humans know to act consistently across real and simulated environments because they can abstract away visual appearance to what matters for the task. Can robots achieve similar visual invariance? We present INVAR, a visual representation for zero-shot sim-to-real transfer. While classic sim-to-real methods rely on task-specific domain randomization (DR) to train visual encoders and action policies, INVAR distills diverse simulation randomizations into an invariant visual encoder that is self-supervised and scalable. It leverages self-distillation over an unlabeled corpus of simulated play data and robot rollouts without requiring real-world images during representation learning. A policy trained purely on nominal simulation data with a frozen INVAR encoder transfers zero-shot to the real world. INVAR nearly doubles the success rate of identical policies built on state-of-the-art pretrained encoders trained with standard DR, across both dexterous manipulation (0.61 vs. 0.30 mean success) and parallel-gripper manipulation (0.65 vs. 0.32). These results demonstrate that decoupling visual invariance into a task-agnostic encoder unlocks scalable, zero-shot sim-to-real transfer, similar to humans. Our website is available at https://xinyunsunshine.github.io/INVAR/.

</details>

## Security and cryptography

### [DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems](https://arxiv.org/abs/2612.23651)
*Seokjin Hwang, Kiwan Maeng* · `cs.CR` · arXiv:2612.23651v1 · relevance 0.14

- **In one sentence**: DP-Prefix applies sparse-histogram differential privacy to the admission policy of a shared LLM prefix (KV) cache, aiming to block cross-user timing side channels while keeping most of the cache reuse benefit.
- **In plain words**: Chatbot servers save work by reusing stored results from earlier requests that start with the same text. But if users share that stored memory, a user can tell from response speed whether someone else recently asked something similar, which leaks information. This paper proposes a way to decide what gets stored and reused so that any one person's request has a provable, limited effect on what others can detect.
- **Why it matters**: Shared caching is a common way to cut the cost of running large language models, so the privacy trade-off matters for real services. The paper's claims are reported as measured speedups and retained cache hits on published traces, and it says the privacy guarantee holds even against an attacker who sees the exact cache state; I have not checked how these results would hold outside the paper's setup.
- **Background needed**: - Prefix caching: storing the computed internal state (key-value cache) for a text prefix so later requests starting with the same text skip recomputation.
- Time-to-first-token (TTFT): how long a user waits before the first word of a reply appears; cache hits make it shorter.
- Timing side channel: an attacker infers private data from how long operations take, not from the data itself.
- Differential privacy: a formal guarantee that the output reveals only a bounded amount about any single person's data; epsilon is the privacy budget (smaller is stronger), delta is a small allowed failure probability.
- Sparse histogram mechanism: a differentially private way to release counts over many possible categories, where most counts are zero, by adding noise and suppressing small ones.
- Cache admission: the rule deciding which new items are allowed into the cache. · level: research-level

<details><summary>Original abstract</summary>

Prefix caching allows large language model (LLM) serving systems to reuse key-value (KV) states computed for previous queries, reducing redundant prefill computation. When the prefix cache is shared across users, however, timing differences caused by cache hits can leak information about one user's query to another. Existing defenses either isolate users, forfeiting cross-user reuse, or rely on heuristics without formal privacy guarantees. We present DP-Prefix, a differentially private admission mechanism for shared prefix caches. DP-Prefix builds on sparse histogram mechanisms to bound the information of any individual query or user being leaked through the shared cache state, providing formal query- or user-level differential privacy guarantees. To improve utility under the noisy and limited signals exposed by the admission mechanism, DP-Prefix introduces several optimizations to prefix-cache management. Compared with isolating queries or users (private but inefficient), DP-Prefix improves cache utilization and reduces time-to-first-token (TTFT) by up to $31.61\times$, even under a strong privacy setting of $\varepsilon=1$ and $\delta=N^{-1.1}$ for $N$ queries. Compared with unrestricted prefix sharing (efficient but not private), DP-Prefix keeps, on average, 78% of the cache hits that unrestricted sharing achieves on published traces while providing formal privacy guarantees. We further show that even an attacker with exact knowledge of the prefix-cache state cannot infer private information beyond what is permitted by the differential privacy guarantee.

</details>

### [ShadowNet: Streaming Differentially Private Temporal Network Generation](https://arxiv.org/abs/2612.24356)
*Lutz Oettershagen* · `cs.CR` · arXiv:2612.24356v1 · relevance 0.12

- **In one sentence**: ShadowNet is a streaming framework that generates synthetic temporal interaction networks under event-level differential privacy, using a private learner that keeps fading-memory statistics and a public generator that works only on those statistics.
- **In plain words**: Many real datasets, such as online messages or bank transfers, arrive as a never-ending stream of timestamped events, and releasing them directly can expose individuals. This paper proposes a way to continuously publish fake-but-realistic versions of such a stream, with a formal privacy guarantee that holds no matter how long the stream runs. The authors report that it keeps basic structural and timing patterns on networks with up to 646 million interactions, at high speed, while some competing methods could not scale.
- **Why it matters**: Continual private release of streaming data is a practical problem for analytics teams, and the claim that the privacy bound does not grow with stream length is the main technical point. The text gives only a summary of evaluation, so how far the results generalise to other data is unclear.
- **Background needed**: Differential privacy: a mathematical guarantee that the output of an algorithm changes only slightly whether or not any single individual's record is included. Event-level privacy protects individual events rather than whole users. Temporal network: a graph whose edges (interactions) carry timestamps. Streaming / continual release: publishing results repeatedly as data arrives, so privacy must hold for every prefix of the output. Fading memory: older events count less over time, via decay. Post-processing: any computation on already-private outputs keeps the privacy guarantee, which is why the generator can be public. Synthetic data generator: a model that produces artificial data resembling the real data. · level: research-level

<details><summary>Original abstract</summary>

Temporal interaction networks in domains like online communication and financial transactions often arrive as unbounded streams of time-stamped events. While real-time access is critical for analytics, releasing raw streams raises privacy concerns. A common workaround is to use data-driven temporal network generators to produce synthetic streams as surrogates. However, existing temporal network generators typically require offline training and offer no formal privacy guarantees for continual release. In this work, we present ShadowNet, a streaming framework for differentially private temporal network generation. ShadowNet decouples privacy from synthesis: a private learner maintains fading-memory statistics, while a public generator produces synthetic streams via post-processing. Joint accounting for decayed activity, event volume, and first appearances yields a horizon-independent event-level differential privacy guarantee: every finite release prefix satisfies the same bound with a fixed noise scale, which also implies privacy of the full countably infinite transcript. Evaluation on networks with up to 646M interactions shows ShadowNet preserves first-order structural and temporal properties with high throughput under strict privacy guarantees, where several baselines fail to scale.

</details>

## Algorithms and complexity

### [Maximum $d$-Clique in Unit Disk Graphs: A Constant-Factor Approximation Algorithm for Arbitrary $d$](https://arxiv.org/abs/2612.23285)
*Gautam K. Das, Kaustav Paul* · `cs.DS` · arXiv:2612.23285v1 · relevance 0.19

- **In one sentence**: The paper gives a constant-factor approximation (13.2, independent of d) for Max-d-Clique on unit disk graphs, answering an open question, using a simple largest-ball baseline plus a refined algorithm for odd d.
- **In plain words**: The paper studies a problem about networks of points: given points that are linked when they are close, find the largest group in which every two members are within a set distance d of each other along the network. The authors show that a simple method, picking the largest ball of a fixed radius, gets within a known factor of the best answer, and that a more careful method brings the factor down to 13.2 for odd d. This means the guaranteed accuracy does not get worse as d grows, which earlier work had left as an open question.</plain>
<parameter name="why">Earlier results were either limited to d = 2 or had guarantees that depended on d, so a bound that holds for every d is a meaningful step on an open question. The text does not say how it compares to practical applications, so its wider impact is unclear.
- **Background needed**: - A graph is a set of points (vertices) with links (edges) between some pairs.
- Distance in a graph is the smallest number of links needed to travel between two points.
- A d-clique here is a group where every pair is within graph distance d (not necessarily adjacent).
- A unit disk graph links two points when they lie within one unit of each other in the plane, modeling wireless or sensor networks.
- An approximation algorithm runs in polynomial time and returns a solution guaranteed to be within a stated factor of the optimum; a factor of 13.2 means at most 13.2 times too small.
- NP-hardness suggests no fast exact method is expected; the paper works around this with guarantees.
- The "adjacency-list" note means the algorithms only need the standard list of each point's neighbours as input.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Given a graph $G=(V,E)$, a $d$-clique is a set $T\subseteq V$ such that every pair of vertices in $T$ is at distance at most $d$ in $G$. The problem of finding a maximum $d$-clique in a given graph is known as \textsc{Max-$d$-Clique} problem. The \textsc{Max-$d$-Clique} admits an $O(\sqrt{n})$-approximation on general $n$-vertex graphs for every $d\ge 2$. For each fixed $d\ge 2$, approximating the problem within a factor of $n^{1/2-\varepsilon}$ is NP-hard for every $\varepsilon>0$ (Asahiro et al. \emph{Algorithmica} 2018). Abu-Affash et al.\ (SoCG'18, \emph{Discrete $\&$ Computational Geometry} 2021) left open the question of whether the \textsc{Max-$d$-Clique} problem on unit disk graphs admits a polynomial-time approximation algorithm with a constant approximation factor independent of $d$. Very recently, Abu-Affash et al. (CCCG'25) gave a $3/2$-approximation algorithm for $d=2$ on unit disk graphs and again asked the question for $d\ge 3$. Hence, the existence of an approximation algorithm with a constant factor independent of $d$ remained open for quite a few years. In this work, we first show that a simple algorithm that returns a largest ball of radius $\lfloor d/2\rfloor$ achieves an approximation factor of $13.2$ for even $d$ and $250.8$ for odd $d\ge 3$, for \dc. We then design a polynomial-time $13.2$-approximation algorithm for odd $d\ge 3$, thereby establishing a uniform $13.2$-approximation ratio for every $d\ge 2$. Both algorithms only use the adjacency-list representation of the input graph.

</details>

### [A Faster Algorithm and a Lower Bound for Multiplying a Real Matrix by Its Transpose](https://arxiv.org/abs/2612.24224)
*Kisu Yang* · `cs.DS` · arXiv:2612.24224v1 · relevance 0.13

- **In one sentence**: The paper gives a Strassen-type recursive scheme for computing AA^T on 4x4 block matrices that uses 18 general products and 14 recursive self-products, achieves a cost ratio of 18/35 relative to general matrix multiplication, proves real-number lower bounds on the number of products, and reports rounding-error analysis and multicore timings.
- **In plain words**: Multiplying a grid of numbers (a matrix) by its own transpose is a common step in statistics and machine learning, and it can be made cheaper than a general matrix product. This paper finds a new recipe for doing it with fewer multiplications, and shows that a certain number of multiplications is the minimum possible for real-number schemes of this kind. The authors also check how much accuracy the faster method loses and time an implementation on a multicore processor.
- **Why it matters**: Speeding up a basic operation like AA^T is useful wherever large matrices are used, and the reported timings suggest a practical gain over an optimised library routine for large sizes. The text does not say how widely the method would be adopted, so its broader impact is uncertain.
- **Background needed**: - Matrix: a rectangular grid of numbers; A^T (transpose) flips rows and columns.
- Block matrix: a matrix cut into smaller sub-matrices, treated as entries.
- Strassen-type recursion: splitting a product into fewer sub-products by clever algebra, then applying the same idea recursively.
- Cost ratio: the cost of AA^T divided by the cost of a general product; lower is better.
- Lower bound: a proven minimum number of multiplications any scheme of a given type must use.
- Rounding error and single precision: computers store numbers with limited bits; the paper measures how many bits of accuracy are lost.
- BLAS and symmetric rank-k update: standard optimised numerical libraries and the routine specialised for AA^T. · level: research-level

<details><summary>Original abstract</summary>

We study the cost of computing $AA^T$ for a real matrix $A$ relative to the cost of a general matrix product when both are computed by Strassen-type recursion. The best published algorithms achieve the ratios $8/13 \approx 0.615$ and, with an additional kind of recursive call, $22/37 \approx 0.595$. We give a scheme on $4 \times 4$ block matrices, Gram-18, with $18$ general products and $14$ recursive products of the form $XX^T$, which achieves the ratio $18/35 \approx 0.514$. We also prove a lower bound: every real scheme on $4 \times 4$ blocks needs at least $17$ general products, and every real scheme on $b \times b$ blocks needs at least $b(b-1)$. The bounds do not hold over the complex numbers. We analyse the rounding error of the scheme, derive a variant that loses two to three of the $24$ bits of single precision relative to the conventional algorithm, and measure an implementation on a multicore CPU. For $n \ge 16000$ on eight threads it computes $AA^T$ in $0.80$ of the time of the symmetric rank-$k$ update of an optimised BLAS and in $0.88$ of the time of the best published scheme.

</details>

## Programming languages and formal methods

### [Optimization-Targeted Fuzzing of Closed-Source CUDA Compilers with Parameterized Templates](https://arxiv.org/abs/2612.23848)
*Xingzhi Zhang, Wai Kin Wong, Dongwei Xiao et al.* · `cs.SE` · arXiv:2612.23848v1 · relevance 0.14

- **In one sentence**: A framework that uses binary analysis and parameterized program templates to fuzz optimization passes in the closed-source NVIDIA CUDA compiler, reporting 69 confirmed or fixed bugs over a two-month campaign.
- **In plain words**: Compilers translate programs into the machine code that runs on graphics chips (GPUs), and they often make code faster by applying optimizations. When an optimization is wrong, the program can give incorrect answers without any visible crash. This paper describes a testing tool for NVIDIA's CUDA compiler, which cannot be inspected as source code, so it works from the compiled binary. The authors report that the tool found 69 bugs in production compilers, all confirmed or fixed by NVIDIA, including one that dates back to CUDA 7 and had persisted for over 11 years.
- **Why it matters**: GPU code underpins much of modern computing infrastructure, so silent wrong results from a compiler matter for anyone relying on those workloads. The approach of targeting optimization logic in a closed-source compiler without its source code may be useful for testing other proprietary toolchains, though the text does not show how broadly it generalizes.
- **Background needed**: - Compiler: software that turns human-written code into machine instructions.
- Optimization pass: a compiler step that rewrites code to run faster; a flaw here can change results silently.
- GPU kernel: a small program run in parallel by many threads on a graphics processor.
- Fuzzing: automatically generating many test programs to find inputs that break a system.
- Closed-source: the compiler's source code is not publicly available, so only compiled binaries can be analyzed.
- Parameterized template: a fixed program skeleton with blanks that a generator fills with random values or code fragments. · level: intermediate

<details><summary>Original abstract</summary>

NVIDIA's CUDA compiler is foundational system software in modern GPU-accelerated infrastructure. To achieve high performance, the CUDA compiler applies aggressive optimizations when lowering parallel kernels into GPU machine code. However, faulty optimizations can silently corrupt kernel results without crashing, threatening the reliability of downstream GPU workloads. Existing GPU compiler fuzzers prioritize general program diversity and rarely preserve the structural conditions required to trigger deep optimizations. Meanwhile, the closed-source nature of the CUDA compiler limits existing optimization-guided fuzzers that require compiler source code. We present a framework for systematically testing the correctness of optimizations in closed-source CUDA compilers. Our framework uses semantic-guided binary analysis to recover optimization conditions and automatically constructs parameterized program templates. Each template locks triggering structures into a fixed skeleton while exposing value and fragment holes. A local typed-IR generator then instantiates these holes to rapidly explore optimization decision spaces. Over a two-month campaign, our framework uncovered 69 distinct bugs in production CUDA compilers, all confirmed or fixed by NVIDIA. The oldest bug dates back to CUDA 7 and has persisted for over 11 years.

</details>

### [An Empirical Study of Optimization-Type-Aware Test Generation for Compiler Fault Localization](https://arxiv.org/abs/2612.23462)
*Han Le Bao Do, HeuiChan Lim* · `cs.PL` · arXiv:2612.23462v1 · relevance 0.11

- **In one sentence**: The paper evaluates OptWit, an LLM-based tool that uses the suspected optimization pass to generate passing and failing test programs for localizing faults in LLVM compiler source code, and compares it with the RecBi baseline on 59 real bugs.
- **In plain words**: Compilers are programs that translate code into something a computer can run, and they sometimes contain bugs. Finding which part of the compiler's source code causes a bug usually requires many test programs that either pass or fail, and making those tests can be slow. This paper asks whether a large language model (an AI text generator) can write useful test programs when given only a little information, namely the optimization step suspected of being faulty.
- **Why it matters**: Faster ways to find compiler bugs could make compiler maintenance cheaper, and the study is a practical check of whether LLMs can help with it. The text reports results on one model (GPT-5.2) and one set of 59 bugs, so it is an early, limited comparison rather than a general answer.
- **Background needed**: - Compiler: software that converts human-written code into machine instructions; LLVM is a widely used open-source compiler.
- Fault localization: identifying which part of the source code is responsible for a bug.
- Passing and failing tests: test programs that the buggy compiler handles correctly or incorrectly; comparing them helps point to the fault.
- Optimization pass: one stage in a compiler that rewrites code to make it faster or smaller; a bug may sit inside one such stage.
- Large language model (LLM): an AI system that generates text or code from instructions.
- Top-10: the bug is counted as localized if the true cause ranks among the ten most likely suspects.
- Baseline: an existing method (here RecBi) used for comparison. · level: research-level

<details><summary>Original abstract</summary>

Compiler fault localization often relies on passing and failing test programs. However, generating these programs can require expensive mutation search and/or program analysis, including control-flow and data-flow graphs. With the advancement of modern large language models (LLMs), there is ongoing research into the effectiveness of LLMs in generating test programs to localize faults in compiler source code. In this work, we investigate whether LLMs can generate effective test programs using limited bug information, particularly the optimization pass suspected of containing the fault. To investigate this question, we developed OptWit, an LLM-based prototype that uses optimization-specific guidance to generate and validate test programs for compiler fault localization. We evaluated OptWit using OpenAI's GPT-5.2 on 59 real LLVM bugs that span 14 optimization types. We compared its fault-localization and runtime performance against a baseline approach, RecBi. OptWit localized 31 of the 59 bugs within Top-10, compared with 29 for RecBi, while achieving approximately 4.5x lower median runtime on the 54 bugs where both approaches successfully generated passing witnesses. These results suggest that LLM-based witness generation with limited optimization-specific information can achieve competitive fault localization at significantly lower runtime.

</details>

## Systems and networking

### [Lean Mean Tracing Machines: Continuous Validation of the Confidential Consortium Framework](https://arxiv.org/abs/2612.24719)
*Heidi Howard, Chris Jensen, Amaury Chamayou et al.* · `cs.DC` · arXiv:2612.24719v1 · relevance 0.13

- **In one sentence**: The paper reports applying "smart casual verification" (Lean specifications, AI-agent-built machine-checked proofs, and trace validation against production code) to the Confidential Consortium Framework, and integrating this into its CI pipeline.
- **In plain words**: The paper looks at how to check that a complicated system spread across many computers behaves correctly. The authors used a mathematical proof tool called Lean, with AI agents helping write the proofs, and compared the model against the real program's execution logs. They report that this approach found seven bugs that earlier verification work had missed.
- **Why it matters**: Distributed systems fail in subtle ways, and this work offers a concrete case of formal proofs being used on a production codebase with modest effort. It may matter to teams building trustworthy cloud software, though the text describes one project's experience rather than a general result.
- **Background needed**: - Distributed system: software running across several machines that must agree on shared state.
- Formal verification: using mathematical specifications and proofs to show a design is correct.
- Lean: a proof assistant, a software tool for writing and machine-checking mathematical proofs.
- Trace validation: checking that recorded runs of the real program match what the formal model allows.
- Continuous integration (CI): an automated pipeline that tests code each time it changes.
- CCF: an open-source platform for building trustworthy cloud applications. · level: research-level

<details><summary>Original abstract</summary>

Distributed systems are notoriously difficult to design and implement correctly because they require careful reasoning about concurrency, partial failures, and asynchronous communication. The Confidential Consortium Framework (CCF), an open-source platform for developing trustworthy and reliable cloud applications, is no exception to these challenges. This paper reports our experience applying smart casual verification, which combines formal specification and mechanized proofs with automated testing, to build confidence in the correctness of CCF's design and implementation. Our approach uses specifications in Lean, AI agents to construct machine-checked proofs of protocol properties, and trace validation connecting the specifications to the production code. Traditionally, formal methods have required substantial time and domain expertise, rendering them infeasible for many existing production distributed systems. In contrast, we have found that we can efficiently model CCF's distributed protocols such that agents are able to prove their correctness with relative ease: proof generation takes just a couple of hours and proof repair takes minutes. We have integrated our approach into CCF's continuous integration (CI) pipeline, where trace validation continuously enforces that the implementation remains aligned with specifications and that any substantive changes are accurately reflected in verified properties before they can be merged. This effort uncovered seven implementation bugs not found by our earlier verification efforts.

</details>

### [Selectable In-Pointer ECC Hardening for FreeRTOS](https://arxiv.org/abs/2612.25002)
*Luca Mannella, Stefano Di Carlo, Alessandro Savino* · `cs.OS` · arXiv:2612.25002v1 · relevance 0.11

- **In one sentence**: A software technique that stores a 48-bit kernel pointer inside its original 64-bit word using a single-error-correcting Hamming code, selectable at build time, evaluated on FreeRTOS via fault injection.
- **In plain words**: Small real-time operating systems control devices where timing matters, such as vehicles or medical equipment. A single corrupted memory address inside the operating system's core can break scheduling and bring the system down. The authors add a software safeguard that stores each address together with a small error-correcting code, so a single flipped bit can be fixed automatically, and they test it by deliberately injecting faults.
- **Why it matters**: Faults in the memory of safety-critical systems can cause serious failures, so a way to protect kernel pointers without making kernel objects larger is of practical interest. The text reports that the non-Benign outcome rate fell from 90.35% to 0.39% when all 10 targets were protected, with under 1.8% code size growth; the results are from one RTOS and one fault campaign, so how they carry over to other systems is unclear.
- **Background needed**: - RTOS (real-time operating system): software that schedules tasks with strict timing deadlines.
- Kernel pointer: a stored memory address used by the OS core; corrupting it can derail scheduling.
- Hamming code: an error-correcting code that adds check bits so a single flipped bit can be detected and repaired.
- Fault injection: deliberately flipping bits or otherwise corrupting state to see how a system reacts; transient faults are one-off, permanent ones persist.
- Benign outcome: a fault that does not change the observable behaviour of the system.
- Software hardening: making software more tolerant of hardware faults without special hardware. · level: intermediate

<details><summary>Original abstract</summary>

Real-Time Operating Systems (RTOSes) play a crucial role in safety-critical domains. The corruption of a kernel pointer can compromise scheduling and system availability, leading to critical failures. To enhance their reliability, this work presents a software hardening mechanism that encodes a 48-bit pointer payload within its original 64-bit storage word using a single-error-correcting Hamming code. The implemented solution also allows selecting at build time the target pointers to protect, without enlarging kernel objects or replicating execution. To demonstrate the efficacy of our proposed approach, we conducted a campaign of 293,040 transient and permanent fault injections targeting 10 kernel pointer locations. We observed that the non-Benign outcome rate decreases from 90.35% without protection to 0.39% with all targets protected. Additionally, fault-free measurements characterize the timing overhead, while static analysis shows a code size increase of less than 1.8%.

</details>

## Human-computer interaction

### [How Does Generative AI Improve Scientific Research Design? Mechanisms of Human-AI Collaboration](https://arxiv.org/abs/2612.23752)
*Lijie Zhou, Junyu Ji, Peiran Wang et al.* · `cs.HC` · arXiv:2612.23752v1 · relevance 0.15

- **In one sentence**: A mixed-methods study of 30 researchers and 25 blinded domain experts examining how generative AI assistance changes the design of research proposals, and through which human-AI interaction mechanisms.
- **In plain words**: Researchers increasingly use generative AI tools when planning studies, but it is unclear how those tools actually make a research plan better. This study had 30 researchers write or revise proposals with AI help, then had outside experts compare 29 pairs of AI-assisted and unassisted designs without knowing which was which. The experts showed a significant preference for the AI-assisted designs.</plain>
<parameter name="why">The paper offers a process-level account of when and how AI helps scientists, separating better presentation from real substantive gains, which matters for how research organizations set guidelines. The text does not show how far these findings generalize, and some of the subgroup results are described as exploratory.</plain>
<parameter name="background">- Generative AI: language models that produce text in response to prompts.
- Research design: the plan for a study, including questions, methods and data sources.
- Mixed-methods: combines counted results (here, expert preferences) with interviews and interaction logs.
- Blinded evaluation: judges do not know which proposal used AI, which reduces bias.
- Paired comparison: each AI-assisted proposal is judged against its non-AI counterpart.
- Permutation testing and statistical adjustment: checks that a pattern is not a chance result or an artifact of other variables.
- Complementarity: the idea that humans and AI contribute different things that together do better than either alone.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Although generative artificial intelligence (AI) is increasingly used in scientific research, how it improves research design remains insufficiently understood. This mixed-methods study involved 30 researchers and blinded evaluations by 25 domain experts. Evaluations of 29 paired proposals revealed a significant preference for AI-assisted designs. Drawing on research proposals, human-AI interaction records, interviews, and expert comments, we develop an empirically grounded framework distinguishing representational improvement through articulation from substantive improvement through exploration and refinement. Exploratory comparisons show that senior researchers and participants who disclosed their existing designs to AI received greater overall preference advantages than their respective comparison groups. The career-stage difference was particularly evident for data sources. The disclosure association with overall preference was sensitive to statistical adjustment and permutation testing. These findings advance a process-oriented account of human-AI complementarity by distinguishing knowledge possession, disclosure, and integration. Research organizations should support differentiated collaboration strategies, strengthen researchers' evaluation and integration capabilities, and distinguish presentation improvements from substantive contributions.

</details>

### [A Lightweight Standalone VR Environment for Procedural Lunar Gateway Training: Design, Implementation and Preliminary Evaluation](https://arxiv.org/abs/2612.24266)
*Azamat Maraimbekov, Maciej Grzeszczuk, Kinga Skorupska* · `cs.HC` · arXiv:2612.24266v1 · relevance 0.11

- **In one sentence**: A proof-of-concept, modular VR training environment for standalone headsets that recreates selected Lunar Gateway procedures (zero-gravity movement, emergency response, EVA tasks) with in-context instructions, evaluated in an exploratory study with 10 non-astronauts.
- **In plain words**: Astronauts must learn standard procedures for the Lunar Gateway, a planned space station orbiting the Moon, and virtual reality is often used for this training, but many systems need expensive equipment and instructors. This paper describes a simpler VR training program that runs on a self-contained headset without a powerful computer, covering scenarios such as moving in zero gravity, responding to emergencies, and spacewalk tasks. A small study with 10 people who had no spaceflight experience looked at how they felt about the system, how well they completed tasks, and how much they remembered right afterward.
- **Why it matters**: It shows that a useful training simulation may be possible on low-cost, standalone hardware, which could make such training easier to reach. The authors frame the work as groundwork for future training that adapts to a person's performance, but the text does not show that this has been built or tested.
- **Background needed**: - VR headset: a head-mounted display; "standalone" means it runs without a connected PC.
- Lunar Gateway: a planned lunar-orbiting space station, used here as the setting for the training scenarios.
- EVA: extravehicular activity, i.e., a spacewalk.
- Zero-gravity locomotion: how a person moves through weightless surroundings.
- Just-in-time instruction: help shown at the moment a user needs it, not only before the task.
- Proof-of-concept, exploratory study: a first test to see whether something is feasible, not a conclusive measure of effectiveness.
- Sample size n=10: only ten participants, so results are preliminary. · level: introductory

<details><summary>Original abstract</summary>

Space exploration missions require astronauts to perform standardized operational procedures under demanding environmental conditions, and VR has therefore become an important component of astronaut training. Many existing solutions, however, rely on high-end hardware and instructor-intensive workflows. This paper presents a lightweight, modular proof-of-concept training environment designed specifically for standalone VR headsets. The system recreates selected Lunar Gateway operational scenarios, including zero-gravity locomotion, emergency response and EVA procedures, with contextual just-in-time instructional support. An initial user study (n=10) with participants without prior spaceflight experience examined user experience, task execution and immediate knowledge recall. Although the~study is exploratory and limited by its sample size, it demonstrates the feasibility of delivering a modular VR environment on resource-constrained standalone hardware and lays the groundwork for future adaptive training environments incorporating continuous human-performance assessment.

</details>

## Information theory

### [Second-order duality of entanglement-assisted quantum channel coding and simulation](https://arxiv.org/abs/2612.24957)
*Mario Berta, Hao-Chung Cheng* · `quant-ph` · arXiv:2612.24957v1 · relevance 0.14

- **In one sentence**: The paper derives second-order (finite-size) asymptotics for entanglement-assisted classical communication over a memoryless quantum channel and for the cost of simulating that channel, proves entangling inputs across channel uses does not improve the second-order term, and shows a one-shot duality linking coding and simulation via the same hypothesis-testing problem.
- **In plain words**: The paper studies how many classical bits can be reliably sent through a quantum channel when the sender and receiver share entanglement, and how much communication is needed to imitate that channel. For large numbers of uses, it gives precise correction terms beyond the leading rate, and it shows that entangling inputs across uses does not improve that correction. It also shows the two tasks are linked: the simulation cost at one purified-distance error level matches the bits sendable at the squared error probability, to second order.
- **Why it matters**: The text says it resolves a conjecture of Datta, Tomamichel, and Wilde, which is the main reason it matters to specialists in quantum communication theory. The duality between coding and simulation may be of interest to people working on quantum hypothesis testing more broadly, though the text does not discuss applications beyond this.
- **Background needed**: - Quantum channel: a physical medium that carries quantum information; a memoryless channel acts independently on each use.
- Entanglement-assisted communication: sender and receiver share pre-existing entangled particles that can boost classical data transmission.
- Channel simulation: reproducing a channel's input-output behaviour using a given amount of communication and shared resources.
- Second-order asymptotics: the correction term beyond the leading rate that appears when the number of channel uses is large, describing finite-size behaviour.
- Hypothesis testing and the quantum log-likelihood ratio: distinguishing two quantum states; the key tool in the converse proof.
- Purified distance: a measure of how close two quantum states are, with error parameter epsilon in (0,1).
- Non-signalling assistance: an idealised extra resource from theoretical physics that does not permit faster-than-light signalling; the paper says the expansions also hold with it. · level: research-level

<details><summary>Original abstract</summary>

We derive second-order expansions for the number of classical bits that a memoryless quantum channel can transmit and the number needed to simulate it. Both tasks allow shared entanglement. At fixed decoding error, entangling inputs across channel uses cannot improve the second-order term. This resolves a conjecture of Datta, Tomamichel, and Wilde [Quantum Inf. Process. \textbf{15}, 2569 (2016)]. Our converse uses permutation symmetry to reduce the analysis of the quantum log-likelihood ratio to a Gaussian comparison for sums of correlated measurement outcomes. A one-shot duality relates coding and simulation to the same hypothesis testing problem. In particular, the cost of simulation at purified distance $\epsilon\in(0,1)$ and the number of bits that can be sent at error probability $1-\epsilon^2$ agree to second order. Both expansions also hold with quantum non-signalling assistance.

</details>

### [A counterexample to the conjectured optimality of Gaussian Han-Kobayashi coding](https://arxiv.org/abs/2612.24778)
*Robin Wydaeghe* · `cs.IT` · arXiv:2612.24778v1 · relevance 0.13

- **In one sentence**: The paper shows by counterexample that Gaussian Han-Kobayashi coding does not always reach the sum capacity of the two-sided Gaussian interference channel, even allowing coded time sharing and power control, and it reports a formal proof in Lean.
- **In plain words**: The paper looks at a standard model of several senders and receivers sharing one noisy radio channel, and asks whether a popular coding recipe (Han-Kobayashi coding, restricted to standard bell-curve-shaped signals) can always achieve the best possible total data rate. The authors show it cannot: in their example, using non-standard signals for a tiny fraction (about 0.44%) of the time lets the senders beat every version of that recipe, by a very small margin. The proof was also checked by computer using the Lean proof assistant.
- **Why it matters**: It settles a conjectured optimality claim negatively for a well-studied communication model, so designers relying on that conjecture need to know it is false in general. The margin reported is extremely small (about 5e-15 nats per channel use), so the practical impact is likely limited; the text does not discuss applications.
- **Background needed**: - Interference channel: two sender-receiver pairs whose signals interfere with each other on a shared channel.
- Sum capacity: the maximum total rate at which all senders can send information reliably together.
- Gaussian inputs: signals drawn from a normal (bell-curve) distribution, the usual default in these models.
- Han-Kobayashi coding: a scheme where each sender splits its message into parts decoded at different receivers; the conjecture was that Gaussian versions of it are optimal.
- Time sharing and power control: splitting time among strategies and adjusting transmit power.
- Nats: a unit of information, like bits but using the natural logarithm.
- Lean: a computer proof assistant used to check mathematical proofs mechanically. · level: research-level

<details><summary>Original abstract</summary>

Gaussian Han-Kobayashi coding does not always achieve sum capacity on the two-sided Gaussian interference channel. We allow coded time sharing and power control. In our example, the senders use non-Gaussian inputs for about $0.44\%$ of channel uses. Their sum rate exceeds every Gaussian Han-Kobayashi sum rate by at least $4.921\times10^{-15}$ nats per channel use. We give a formal proof in Lean.

</details>

## High-energy theory and gravity

### [Witnessing entanglement with the S-Matrix](https://arxiv.org/abs/2612.24902)
*Rafael Aoude, Nathan Moynihan, Michael Reichenberg Ashby* · `hep-th` · arXiv:2612.24902v1 · relevance 0.19

- **In one sentence**: The paper builds an in-in operator framework that turns entanglement witnesses for spin of massive particles into observables computed directly from scattering amplitudes, and applies it to strong, QED and gravitationally mediated interactions.
- **In plain words**: When two particles collide and scatter, they can become quantum-mechanically linked (entangled) in their spins. This paper shows how to detect that link using a quantity computed straight from the standard scattering amplitude, the number physicists normally use to predict collision outcomes, instead of having to reconstruct the full state of the particles. The authors use this to look at collisions in strong nuclear interactions, long-range electromagnetic scattering of fermions, and in principle gravity acting between particles.
- **Why it matters**: It offers a route to test whether gravity can generate entanglement using quantities that are, in principle, accessible from scattering calculations, which bears on the open question of whether gravity is quantum. The text provides only the abstract, so the strength of the results and their experimental feasibility cannot be judged from it.
- **Background needed**: - Entanglement: a quantum link between particles such that their properties cannot be described independently; a witness is a measurable test that certifies this link is present.
- Spin: an intrinsic quantum property of particles, like a tiny built-in magnetic orientation.
- Scattering amplitude: the quantity in particle physics that gives the probability-like outcome of a collision.
- In-in formalism: a standard method in quantum field theory for computing expectation values of observables over time evolution, from an initial state to a final measured state.
- Weak-field gravity: the regime where gravity is small enough to be treated as a perturbation on flat spacetime.
- Fermions: particles with half-integer spin, such as electrons and quarks. · level: research-level

<details><summary>Original abstract</summary>

We develop an in-in operator-based framework for constructing entanglement witnesses observables directly from scattering amplitudes. In particular, we derive an optimal witness for the spin entanglement of massive particles, which we show certifies the entanglement generated by an interaction directly in terms of an ordinary scattering amplitude, without requiring full state reconstruction. We use this setting for different applications from low-energy strong interactions to long-range mediated fermion scattering in QED. Finally, we study entanglement in a gravitationally mediated interaction, assessing its role as a useful probe to test the quantum-informational aspects of gravity in a weak-field setup.

</details>

### [Let's Twist Again: Arbitrary Cyclic Shifts and Irrational Decay Rates](https://arxiv.org/abs/2612.25085)
*Olalla A. Castro-Alvaredo* · `hep-th` · arXiv:2612.25085v1 · relevance 0.19

- **In one sentence**: The paper studies branch point twist fields for general cyclic permutations of replica copies in 1+1D quantum field theories, and proposes an analytic continuation in the number of copies whose two-point function decays at a universal rate tied to the mass spectrum of A_k affine Toda field theory.
- **In plain words**: This paper is about a mathematical tool physicists use to calculate how quantum systems in one space and one time dimension are entangled. The author looks at a broader family of these tools, built from shifting copies of a system in a cycle, and examines how their correlations fade with distance. The text reports that one analytically continued version fades exponentially at a rate set by a mass scale, and that its finer corrections line up with the known particle masses of a specific integrable model.
- **Why it matters**: Entanglement measures are a main way to probe quantum field theories, so a new family of replica quantities could give new handles on them. The link to the mass spectrum of A_k affine Toda theory is the notable feature, but the text alone does not show how far this connection generalizes or what it would be used for.
- **Background needed**: - Quantum field theory in 1+1 dimensions: a quantum field model with one space and one time direction.
- Entanglement measures: quantities that quantify how strongly parts of a quantum system are correlated; often computed using replica tricks.
- Replica trick: computing with n identical copies of a system, then continuing the answer to general n.
- Branch point twist fields: operators that encode how copies are glued together across a cut, described by permutations of copies.
- Cyclic shift permutation: rearranging copies in a cycle; gcd(n,k)=k is a number-theory condition on n and k.
- Correlation function and decay rate: how strongly two operators are related at distance r, and how fast that relation vanishes.
- Affine Toda field theory: an integrable model whose particles have a known mass spectrum, labeled by a root system (here A_k). · level: research-level

<details><summary>Original abstract</summary>

Branch point twist fields play a prominent role in the analytic computation of entanglement measures of 1+1D quantum field theories, notably in conformal field theories and integrable quantum field theories. The most frequently used field is a symmetry field associated with cyclic permutation symmetry in a (replica) theory consisting of $n$ copies of a given quantum model. Since such a theory is symmetric under any permutations of copies one can define generalized branch point twist fields corresponding to every possible permutation, including permutations $\sigma_k$ that shift a particular copy $j$ in the set $\{1,2,\ldots,n\}$ to $j\mapsto j+k \,\, {\rm{mod}}\,\, n$. In this paper I study the properties of some correlation functions involving these more general fields and propose that they be related to replica quantities which generalize known entanglement measures. These quantities carry geometric information about the connectivity of $n$-sheeted Riemann surfaces. I show that a particular analytic continuation in $n$ of the two-point function of fields associated with permutations $\sigma_1, \sigma_{n-k}$ for $\gcd(n,k)=k$ decays exponentially at large distances with universal leading decay rate $2m \sin\frac{\pi}{k+1}$, where $m$ is a mass scale, and that subleading terms have decay rates which reconstruct the mass spectrum of $A_k$ affine Toda field theory.

</details>

## Statistical physics

### [Interpolation is all you need: mean-field spin-glasses beyond convexity](https://arxiv.org/abs/2612.24240)
*Francesco Camilli, Pierluigi Contucci, Emanuele Mingione* · `cond-mat.dis-nn` · arXiv:2612.24240v1 · relevance 0.13

- **In one sentence**: The paper proves a variational formula for the free energy (pressure) of mean-field multispecies spin glasses, including non-convex covariance cases, using an interpolation argument that follows an adaptive path and a Brascamp-Lieb-based concentration bound on overlaps.
- **In plain words**: The paper is about a standard question in the statistical physics of disordered magnets: how to compute a system's average energy-like quantity, called pressure, when many interacting particles have randomly chosen couplings. The authors show this can be done with a single comparison technique called interpolation, without assuming a particular convexity property of the covariance that earlier proofs relied on. For centered multispecies Ising models they obtain a closed formula for the limit and a bound on the error for finite systems.
- **Why it matters**: Removing the convexity assumption widens the class of disordered models where exact limits are known, which matters for a long-running theory of spin glasses. The text does not describe applications outside this theory, so wider impact is uncertain.
- **Background needed**: - Spin glass: a magnet-like model with random, competing interactions between spins (tiny binary or continuous orientations).
- Mean-field: each particle interacts with all others on average, so the model can be analysed exactly in the large-system limit.
- Pressure (free energy): a log-scaled partition-function quantity; its limit describes the system's thermodynamics.
- Covariance: the matrix describing how strongly random couplings are correlated across species; convexity is a shape condition on how it depends on overlaps.
- Interpolation (Guerra's method): a proof technique that continuously morphs the interacting system into a simpler one and tracks the change in pressure.
- Overlap: a measure of similarity between two configurations of spins.
- Brascamp-Lieb inequality: a tool from analysis that bounds how spread out certain probability distributions are.
- Variational formula of inf-sup type: an expression of the limit as a best-case over one choice and worst-case over another. · level: research-level

<details><summary>Original abstract</summary>

We show that the pressure of mean-field multispecies spin glasses can be computed by interpolation alone, with no assumption of convexity on the covariance. The interacting system is compared with a one-body system carrying Guerra's hierarchical random field, along a path that is not prescribed in advance but adapts to the system through an ordinary differential equation. The remainder of the comparison, which has a sign only when the covariance is convex, is controlled in size: the overlaps concentrate once they are conditioned on the levels of the hierarchy, a property that follows from the Brascamp-Lieb inequality. For centered multispecies Ising models, convex or not, the limit of the pressure is given by a variational formula of inf-sup type, with a bound on the finite-size correction. The method extends to models in which the disorder has a multiscale structure and to the bipartite model with Ising and spherical spins.

</details>

### [Temporal topology and Dyson anomaly in disordered chiral time-varying media](https://arxiv.org/abs/2612.24590)
*Thomas F. Allard, Paloma A. Huidobro* · `physics.optics` · arXiv:2612.24590v1 · relevance 0.09

- **In one sentence**: A theoretical study of wave scattering in time-varying media with chiral-symmetric disorder, reporting a temporal analogue of Dyson's zero-energy anomalous localization, a disorder-driven temporal topological Anderson insulator phase with an interface state, and robustness of these features when chiral symmetry is lifted.
- **In plain words**: This paper studies how waves behave in materials whose properties change in time rather than in space, fast enough that the changes happen within a single wave cycle. The authors add randomness to these time changes and ask how that randomness interacts with a kind of protected, topological behavior. They report a predicted dip in transmission inside an otherwise amplified spectrum, and a disorder-induced edge-like state in time that is protected against small perturbations.
- **Why it matters**: It connects two active areas, disorder-driven localization and topological physics, to time-varying wave systems, and the authors argue the effects could survive outside idealized symmetry conditions and be testable on current experimental platforms. The text is a theory abstract, so experimental feasibility is the authors' claim and is not demonstrated here.
- **Background needed**: - Time-varying media: materials whose properties (e.g., refractive index) are switched or modulated in time; a temporal analogue of spatial structures.
- Localization: disorder can trap waves so they fail to propagate; Anderson localization is the standard example.
- Dyson anomaly: in certain one-dimensional chains with chiral (sublattice) symmetry, localization behaves anomalously at zero energy; the paper finds a temporal version.
- Chiral symmetry: a mathematical symmetry that splits a system into two linked sublattices; it is a requirement of the analysis, which the authors then relax.
- Topological insulator: a material that is insulating in its interior but carries protected states at its boundary; here the "boundary" is in time.
- Temporal reflection/momentum gaps: frequency or momentum ranges where waves cannot propagate in time-modulated media. · level: research-level

<details><summary>Original abstract</summary>

Time-varying media whose properties are modulated on timescales shorter than the period of the waves propagating within them feature phenomena with no counterpart in static media. Notable examples include temporal reflection and momentum gaps, as well as disorder-induced wave amplification or temporal topological localization. The possible interplay between disorder and topology in these systems is however unexplored. Here, we address this question by studying wave scattering in time-varying media with chiral-symmetric disorder, a temporal analogue of disordered chiral chains. We identify the temporal counterpart of Dyson's zero-energy anomalous localization, which manifests as a tunable transmission dip within an otherwise amplified spectrum. Moreover, through a bilayer disordered modulation, we drive the system into a temporal topological Anderson insulator phase, allowing us to engineer a disorder-induced topologically protected temporal interface state. Crucially, we show that signatures of these features survive once the chiral symmetry constraint is lifted, placing them within potential reach of state-of-the-art experimental platforms. Besides exploring the fundamental properties of disordered and topological time-varying media, our work may provide new routes to spectral filtering and wave control.

</details>

## Condensed matter

### [The Kagome Heisenberg Antiferromagnet May Be a Gapped Spin Liquid: Evidence from Memory-Efficient Parallelized Tensor-Network Calculations](https://arxiv.org/abs/2612.24942)
*Arpit Arora, Paavai Pari, Addison D. S. Richards et al.* · `cond-mat.str-el` · arXiv:2612.24942v1 · relevance 0.17

- **In one sentence**: A memory-efficient, GPU-parallelized iPEPS tensor-network method is used to push full-update simulations of the spin-1/2 kagome Heisenberg antiferromagnet to bond dimension D=22, and the authors argue the ground state is a gapped Z2 spin liquid.
- **In plain words**: Physicists want to know what quantum state the ground state of a particular magnetic lattice (tiny quantum magnets arranged in a pattern of interlocking triangles) settles into at zero temperature. This paper reports a new way to split up a very memory-hungry calculation across many GPUs, which let the authors run larger simulations than before. They report that at larger simulation sizes the state changes from ordered magnetism into a spin liquid with no fixed pattern, and they conclude it is a gapped spin liquid.</plain>
<parameter name="why">This kagome model has been a long-running dispute between a gapped and a gapless spin liquid, so a settled answer would matter for the field. The main claimed contribution is computational, since the method removes a memory bottleneck without added approximation; whether the physics conclusion holds depends on how well the trends extrapolate, which the brief text alone does not establish.</plain>
<parameter name="background">Spin: a quantum property of a magnetic particle, here spin-1/2. Antiferromagnet: neighboring spins prefer to point in opposite directions. Kagome lattice: a pattern of corner-sharing triangles. Spin liquid: a magnetic state that stays disordered even at zero temperature, with entangled spins. Gapped vs gapless: a gapped state has a minimum energy cost to excite it; a gapless one does not. Tensor network / iPEPS: a way of writing a quantum state as a network of small tensors; the bond dimension D sets its accuracy and cost, and larger D is more accurate. Full update: an optimization step that uses the surrounding environment of the network. Correlation length: how far apart spins still influence each other. Unit cell: the smallest repeating block of the lattice.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Whether the ground state of spin-$1/2$ kagome Heisenberg antiferromagnet is a gapped $\mathbb{Z}_2$ or a gapless U(1) Dirac spin liquid is both an open question for condensed matter physics and a touchstone problem for quantum simulation. While two-dimensional tensor networks, such as infinite projected entangled-pair states (iPEPS), can simulate these systems without imposed symmetries or finite-size bias, optimizing iPEPS with their full environment has proven too memory-intensive beyond small, and thus often overly approximate, bond dimensions $D$. We remove this memory bottleneck by slicing the dominant corner-transfer-matrix and full-update contractions, and then computing the slices across multiple GPU nodes without introducing added approximation. We benchmark our simulations up to $D=24$, achieving a ${\sim}1000$-fold memory reduction and $115\times$ speedup over traditional iPEPS calculations. Using our efficient simulations and up to 64 NVIDIA GB200 GPUs, we perform the largest full-update iPEPS kagome Heisenberg antiferromagnet simulations ($D=22$) achieved to-date, a dramatic improvement over previous techniques that were limited to $D \leq 6$. Remarkably, simulations in this extended range of $D$ capture a reorganization of the state at $D\approx10$, transitioning from a $120^\circ$ N\'eel order to a quantum spin liquid with no valence-bond order. At $D\ge20$, we find that the correlation length nearly saturates. Based on these signatures, we conclude that the kagome Heisenberg antiferromagnet ground state is a gapped $\mathbb{Z}_2$ spin liquid with a correlation length of $\approx 2$ unit cells. This work demonstrates that the advancement of classical high-performance computing continues to resolve long-standing questions in the quantum sciences, including those once believed to be intractable for classical processors.

</details>

### [Accurate and scalable simulation of quantum many-body dynamics by pooling across time](https://arxiv.org/abs/2612.23539)
*Yi-Ran Xue, Chenan Wei, Yuxuan Zhang et al.* · `quant-ph` · arXiv:2612.23539v1 · relevance 0.16

- **In one sentence**: The paper introduces lag-corrected moment pooling (LAMP), which pools quantum geometric tensor and variational force estimates across successive time steps to reduce finite-sample bias in neural-network quantum state real-time evolution.
- **In plain words**: The paper is about simulating how quantum many-body systems (many interacting tiny particles) change over time, a task that becomes very hard on classical computers as the system grows and becomes more entangled. The authors propose a method that averages estimates across neighbouring time steps and corrects for the resulting delay, which reduces a systematic error caused by sampling noise. They report that this lets a neural-network approach run for longer times and on larger systems than standard versions, and compare it against a quantum annealer on several test problems.
- **Why it matters**: Claims of quantum advantage depend on how well classical methods can match quantum hardware, so better classical baselines matter for that debate. The text reports comparisons on specific benchmark systems, but the evidence here is only the abstract, so the strength of the claims should be checked against the full paper.
- **Background needed**: - Quantum many-body system: many quantum particles (e.g. spins) whose joint state is too large to store exactly as the system grows.
- Real-time dynamics: how such a state evolves in time under its governing equations.
- Entanglement: strong quantum correlations between particles; high entanglement makes classical simulation harder.
- Neural-network quantum states (NQS): a neural network used as a compact stand-in for a quantum state, with its parameters updated over time.
- Finite-sample noise: errors from estimating quantities using a limited number of random samples, which bias each update.
- Quantum geometric tensor and variational force: mathematical quantities that determine how the network parameters should change at each step.
- Quantum annealer: a special-purpose quantum device used here as the hardware benchmark.
- Quantum advantage: the claim that a quantum device solves a task beyond what classical computers can do. · level: research-level

<details><summary>Original abstract</summary>

Simulating the real-time dynamics of quantum many-body systems is a long-standing challenge, particularly in higher dimensions and at late times, where entanglement can grow rapidly. Neural-network quantum states (NQS) can represent highly entangled states, yet a fundamental obstacle has long persisted: finite-sample noise biases each variational update, and the accumulation of these biases limits the accessible evolution time. Here we introduce lag-corrected moment pooling (LAMP), which suppresses this bias by pooling estimates of the quantum geometric tensor and variational force across successive time steps and correcting for the resulting lag. On the three-dimensional diamond lattices used to claim quantum advantage, LAMP is more accurate than the quantum annealer and reaches a thousand spins with independently cross-validated accuracy. On densely connected bicliques with volume-law entanglement, where traditional tensor networks are no longer efficient, LAMP still outperforms the quantum annealer, reaching sizes beyond the quantum annealer's embedding limit, with polynomial cost scaling over the sizes studied. In time-crystal simulations, LAMP reaches times at which standard neural-network evolution diverges, at an order of magnitude lower cost. Applications to moir\'e materials and molecules demonstrate its broader scope. These results expand the range of strongly entangled dynamics accessible to classical simulation and raise the bar for demonstrating quantum advantage.

</details>

## Particle physics

### [Are neutrinos their own antiparticles? The quest for neutrinoless double beta decay](https://arxiv.org/abs/2612.24755)
*Frank F. Deppisch* · `hep-ph` · arXiv:2612.24755v1 · relevance 0.18

- **In one sentence**: A short overview framing the search for neutrinoless double beta decay as a test of whether neutrinos are their own antiparticles (Majorana particles), and of what that would mean for the Standard Model.
- **In plain words**: The paper is about a rare hypothetical nuclear decay, called neutrinoless double beta decay, that physicists are trying to detect. If it happens, it would show that neutrinos are their own antiparticles. The text is a brief introduction and does not report any new measurement or result.
- **Why it matters**: Neutrinos have mass, which the Standard Model of particle physics does not explain, and the matter-antimatter imbalance in the universe is also unexplained. The text suggests this search could help with both, but it gives no evidence for either link, so treat that as the authors' stated hope rather than an established connection.
- **Background needed**: - Standard Model: the current theory listing the known fundamental particles and their interactions.
- Neutrino: a very light, electrically neutral particle that rarely interacts with matter.
- Antiparticle: a partner particle with opposite charge-like properties; matter and antimatter annihilate on contact.
- Beta decay: a nucleus emits an electron and a neutrino; "double" means two such emissions at once.
- Neutrinoless double beta decay: the hypothetical version with no neutrinos emitted, which would only happen if a neutrino is its own antiparticle.
- Majorana particle: a fermion that is its own antiparticle.
- Matter-antimatter asymmetry: the puzzle of why the universe contains far more matter than antimatter. · level: research-level

<details><summary>Original abstract</summary>

The Standard Model is astonishingly successful, yet incomplete. It cannot explain neutrino masses or the universe's matter-antimatter asymmetry. The search for neutrinoless double beta decay is our most promising path to unlock these mysteries. In probing the fundamental nature of the neutrino, it will decide on the fate of the Standard Model.

</details>

### [Coordinate-space representation of the hadronic vacuum polarization in lattice QCD: a tree-level analysis of cut-off effects](https://arxiv.org/abs/2612.24595)
*Georg von Hippel, Harvey B. Meyer, Cornelia T\"olle* · `hep-lat` · arXiv:2612.24595v1 · relevance 0.17

- **In one sentence**: A tree-level lattice perturbation theory analysis of the covariant coordinate-space (CCS) method for the hadronic vacuum polarization, showing that its O(a^2 log(aQ)) cut-off artifacts present in the time-momentum representation are absent at leading order, with numerical tree-level improvement data.
- **In plain words**: This paper studies a numerical method used in supercomputer simulations of the strong nuclear force, applied to a quantity that feeds into predictions of the muon's magnetic wobble and how electromagnetism weakens or strengthens with energy. The simulations work on a grid with finite spacing, and the error caused by that spacing has to be removed by extrapolation. The authors show, at leading order in a simplified perturbative calculation, that a position-space version of the method (CCS) avoids a particular logarithmically enhanced error that affects the older time-momentum method.
- **Why it matters**: Uncertainty from the continuum extrapolation is an important systematic error in lattice predictions of the muon g-2 and the running electromagnetic coupling, so a method with milder discretization errors could make those predictions more reliable. The result is analytic at tree level only, so its benefit in full simulations still needs to be tested; the text does not show that.
- **Background needed**: - Lattice QCD: simulating quarks and gluons on a discrete four-dimensional grid with spacing a; results must be extrapolated to a→0 (the continuum limit).
- Hadronic vacuum polarization (HVP): a quantum correction from quark-antiquark loops; its largest uncertainty limits Standard Model predictions of the muon anomalous magnetic moment (g-2).
- Time-momentum representation (TMR) vs. coordinate-space (CCS): two ways of organizing the same calculation, in time-and-momentum or in position space.
- Cut-off effects: errors scaling with grid spacing; O(a^2 log) means a squared-spacing error with a logarithm multiplying it.
- Tree-level / lattice perturbation theory: a leading-order approximation in the coupling, used to find the structure of discretization errors analytically.
- Wilson propagator: the description of a quark's propagation on the lattice with a specific discretization choice. · level: research-level

<details><summary>Original abstract</summary>

Lattice QCD calculations of the hadronic vacuum polarization (HVP) represent an important ingredient for Standard Model predictions of the muon anomalous magnetic moment and the running of the electromagnetic coupling. An important source of systematic error is the continuum extrapolation, which in the case of the established time-momentum representation (TMR) method is known to suffer from logarithmically enhanced cut-off effects. In the present paper we analyze the continuum limit of the covariant coordinate space (CCS) method to leading order in lattice perturbation theory, where in contrast to TMR we find $O(a^2\log(aQ))$ artifacts to be absent. For this analysis we derive explicit expressions for the continuum expansion of the Wilson propagator in position space using a more general framework that gives insights into the structure of position-space continuum expansions. We also present numerical results which can be used for tree-level improvement in full lattice QCD computations. Both analytical and numerical results reveal that space-time integrals can in principle be discretized without cut-off effects. These findings lead us to expect the continuum extrapolation of short-distance dominated HVP observables to be facilitated by the CCS representation.

</details>

## Nuclear physics

### [Leading-order flavor diffusion for hot and dense QCD](https://arxiv.org/abs/2612.24766)
*Isabella Danhoni, Guy D. Moore* · `hep-ph` · arXiv:2612.24766v1 · relevance 0.16

- **In one sentence**: A leading-order weak-coupling calculation of quark flavor diffusion coefficients in hot QCD is extended to finite baryon chemical potential, with the diffusion coefficient treated as a matrix.
- **In plain words**: The paper asks how quarks of different flavors (types) spread through a very hot, very dense soup of quarks and gluons, the state matter is thought to take in certain high-energy collisions and in merging neutron stars. The authors extend an earlier theoretical calculation, made for hot matter with no net density, to the case where the density is high. The abstract describes how flavor diffusion changes as density increases, and gives the result in matrix form.
- **Why it matters**: Heavy-ion collisions at intermediate energies and neutron star mergers are cited as places where this high-density regime may be reached, so the calculation bears on how such matter behaves. The text is only the abstract, so I cannot say how large the changes are or how they compare with other approaches.
- **Background needed**: - QCD (quantum chromodynamics): the theory of the strong force that binds quarks and gluons.
- Quark-Gluon Plasma: a hot state of matter in which quarks and gluons are not locked inside protons and neutrons.
- Baryon chemical potential (mu): a measure of how strongly the matter is pushed toward having more baryons (such as protons and neutrons) than antibaryons; large mu means high density.
- Flavor: the type of quark (up, down, strange, and so on).
- Diffusion coefficient: a number describing how quickly a quantity spreads out through a medium; here it is a matrix because several flavors mix.
- Weak-coupling (leading order): an approximation that works when the interaction between particles is weak, which holds at very high temperature. · level: research-level

<details><summary>Original abstract</summary>

Intermediate-energy heavy ion collisions and merging neutron stars may explore the Quark-Gluon Plasma in a regime where baryon chemical potentials are large. Here, we extend the leading order weak-coupling diffusion calculations of QCD to finite $\mu$, and study how flavor diffusion changes in a system with increasing density, including the matrix form of the diffusion coefficient in such systems.

</details>

### [Scaling models for the EMC effect and its isospin dependence](https://arxiv.org/abs/2612.23329)
*Abhyuday Sharda, John Arrington, Nadia Fomin et al.* · `nucl-th` · arXiv:2612.23329v1 · relevance 0.14

- **In one sentence**: The paper tests several simple hypotheses for the origin of the EMC effect (the suppression of quark distributions in bound nucleons relative to free ones) using ab initio calculations in light nuclei, and predicts both the mass-number dependence and the isospin (proton-neutron) dependence of each.
- **In plain words**: Inside a nucleus, the quarks that make up protons and neutrons seem to be distributed a little differently than they are in free protons and neutrons; this is called the EMC effect. The authors take several simple guesses about what causes this, compute how each would look in light nuclei using detailed nuclear structure calculations, and compare the predictions. They report that the overall size of the effect looks similar across these guesses, but the way it differs between protons and neutrons does not.
- **Why it matters**: The different hypotheses look almost the same in total, so the total effect alone cannot settle the question; the proton-versus-neutron difference offers a possible way to test them against future measurements. The text links this to a observed correlation between the EMC effect and short-range correlations, but it does not establish the cause of that link.
- **Background needed**: - Nucleus: a cluster of protons and neutrons; "light nuclei" means those with few nucleons.
- Parton distribution function (PDF): a description of how likely a quark carrying a given fraction of a nucleon's momentum is to be found inside it.
- EMC effect: a measured difference between PDFs in bound nucleons and free ones, first seen in the 1980s, that depends on the nucleus.
- Mass number (A): the total count of protons and neutrons in a nucleus; "A dependence" means how the effect changes with this count.
- Isospin / flavor asymmetry: the difference between proton and neutron (or up and down quark) behavior; "flavor dependence" means this difference.
- Short-range correlations (SRCs): brief, close pairings of nucleons inside a nucleus.
- Ab initio calculation: a nuclear-structure calculation built up from the basic interactions between nucleons, with few fitted assumptions. · level: research-level

<details><summary>Original abstract</summary>

While the EMC effect has historically been parameterized as a function of nuclear mass or average nuclear density, modern calculations and new measurements of the A dependence in light nuclei suggest a more complicated connection to nuclear structure. The observation that the EMC effect scales with the contribution of short-range correlations in nuclei suggests that there may also be a flavor dependence to the EMC effect, which has generally been neglected. In this paper, we take a variety of simple hypotheses for the origin of the EMC effect and evaluate their impact in light nuclei using ab initio nuclear structure calculations. From this, we can predict both the A dependence of the EMC effect in light nuclei and the isospin dependence for each of these hypotheses. These provide an estimate of the range of potential flavor-dependent effects in nuclear pdfs, as well as predictions that can be tested using recent measurements of a range of light nuclei. We find that multiple models predict very similar results for the EMC effect in stable and even unstable light nuclei, making it difficult to separate these different physical pictures. However, while the overall EMC effect of these models is very similar, they make very different predictions for the flavor-asymmetry of the EMC effect, providing a way to distinguish between different underlying mechanisms, and the possibility of explaining the underlying cause of the correlation between the EMC effect and SRCs.

</details>

## Quantum information and computing

### [Information bounds on private quantum sensing](https://arxiv.org/abs/2612.24142)
*Matteo Rosati, Marco Barbieri* · `quant-ph` · arXiv:2612.24142v1 · relevance 0.21

- **In one sentence**: The paper bounds the ratio of estimation errors in private network quantum sensing by the exponential of the information gap between an eavesdropper and legitimate users, and evaluates this for qubit and continuous-variable sensor networks using check-round data.
- **In plain words**: The paper looks at a network of quantum sensors that measure some quantity together while keeping the result private from an eavesdropper. It treats the trade-off between how accurately the honest users can measure and how much an eavesdropper can learn, in terms borrowed from secret-key distribution in quantum communication. The authors report that Gaussian attacks are optimal for continuous-variable sensor networks, and that the bound limits what untrusted nodes can learn.
- **Why it matters**: Private sensing could matter for secure networks of quantum sensors, and the paper offers a way to connect metrology with quantum cryptography. The text alone does not show how far the bound applies in practice, so its practical reach is unclear.
- **Background needed**: - Quantum metrology: using quantum states to estimate a physical parameter as precisely as possible.
- Estimation error: how far an estimate typically lands from the true value.
- Eavesdropper: a third party trying to learn the measured information without being detected.
- Secret-key rate: how many secure shared bits per use a communication protocol can produce; used here as an analogy.
- Qubit: the quantum analogue of a bit; continuous-variable systems use quantities like light field amplitudes instead of two discrete levels.
- Gaussian attack: an eavesdropping strategy where the intercepted systems behave like Gaussian (bell-curve) noise statistics.
- Check rounds: test rounds used to estimate how much information leaked. · level: research-level

<details><summary>Original abstract</summary>

Efforts towards understanding private network quantum sensing are hindered by the lack of a shared conceptual framework between quantum metrology and quantum communications. Here we show that the exponential of the difference of the information held by an eavesdropper and that of the legitimate users bounds the ratio between their estimation errors. The metrological performance is thus evaluated in terms akin to a secret-key rate. Thanks to the general applicability of our method, we evaluate the bound for qubit and continuous-variable sensor networks using check-round data alone; we show that Gaussian attacks are optimal in the latter case, and also limit what untrusted nodes can learn.

</details>

### [Single-ion logical qubit with strongly biased errors](https://arxiv.org/abs/2612.23715)
*Jameson O'Reilly, Vikas Buchemmavari, Oliver Miller et al.* · `quant-ph` · arXiv:2612.23715v1 · relevance 0.20

- **In one sentence**: The paper characterizes the error structure of a Z-basis spin-cat logical qubit encoded in the metastable D5/2 manifold of a single 40Ca+ ion, reporting strongly biased erasure, phase-flip, and amplitude errors during a bias-preserving entangling gate and demonstrating repeated autonomous correction of amplitude errors.
- **In plain words**: This work looks at how a quantum bit stored in a single charged calcium atom (an ion) makes mistakes, and how to make those mistakes easier to correct. The researchers encode one logical bit across the many energy levels of the ion's long-lived state. They report that most errors show up as detectable "erasures" that come mainly from one qubit state, that phase flips dominate over other error types, and that certain amplitude errors can be corrected repeatedly while the circuit runs.
- **Why it matters**: Error structure matters because quantum computers need error correction, and codes can be cheaper when errors are predictable and mostly of one type. The text argues that having three error biases at once is unique to this encoding and platform, and that these features could make error correction more efficient, but the text does not give the size of any resulting gain, so the practical payoff remains to be shown.
- **Background needed**: - Qubit: a quantum bit; here, a logical qubit is one protected bit spread over several physical states.
- Qudit / high-dimensional encoding: using more than two levels of a physical system to store information.
- Spin-cat code: a encoding that uses superpositions of coherent states of a spin, which here are stored in an ion's metastable energy level.
- Erasure error: an error whose location is known (for example, the qubit leaked to a level that can be detected), which is easier to correct than an unknown error.
- Bias: an error channel that is much more likely than others, e.g., phase flips (sign errors) much more common than bit flips (state swaps).
- Leakage: the qubit escaping into a level outside the computational states.
- Bias-preserving gate: an entangling operation that keeps the error bias intact rather than mixing error types.
- Autonomous correction: error correction that happens through the physics itself without explicit measurement-and-feedback steps. · level: research-level

<details><summary>Original abstract</summary>

Encoding logical qubits in high-dimensional qudits provides a mechanism to reduce the resources needed to achieve fault-tolerant error correction. Here, we study the error structure of a $Z$-basis spin-cat encoded in the metastable D$_{5/2}$ manifold of a $^{40}$Ca$^+$ ion. During a bias-preserving maximally-entangling gate, we project a maximum erasure fraction of $>96\%$, a bias of $\sim1000$ for those erasure errors to originate from the lower qubit state, and a strong Pauli error bias towards phase flips. Leakage and bit flip errors are negligible due to the simple level structure and selection rules, respectively. Further, we experimentally demonstrate repeated autonomous correction of amplitude errors induced by spontaneous scattering and by single qubit gates, which helps to prevent bit flips across long circuits. The simultaneous presence of all three of these error biases is unique to this encoding and this platform, which maintains its pre-existing compatibility with high-rate error correction codes and potential for ultra high-fidelity control. All of these features are known to enable more efficient quantum error correction on their own and their combination may lead to further gains.

</details>

## Optics and atomic physics

### [Frequency stability transfer between lasers separated by 180 nm through an unbalanced interferometer assisted by an acousto-Optic tunable filter](https://arxiv.org/abs/2612.24700)
*Mathias Polverino, Sacha Welinski, Vincent Crozatier et al.* · `physics.optics` · arXiv:2612.24700v1 · relevance 0.16

- **In one sentence**: The paper demonstrates transferring the frequency stability of one laser to another laser whose wavelength differs by 180 nm, using an unbalanced interferometer with an acousto-optic tunable filter, and verifies the result with electromagnetically induced transparency.
- **In plain words**: Some experiments need several laser colors that are all very steady in frequency, but each laser drifts on its own. This paper describes a way to make one laser copy the steadiness of a reference laser even though the two colors are far apart (180 nm). The authors report the controlled laser stayed stable to better than 1 part in 10 billion over about 2,000 seconds, and that its frequency can be tuned over hundreds of MHz while staying stable.
- **Why it matters**: Stable lasers at several wavelengths are useful for atomic and quantum experiments, so a compact, low-power way to link them could simplify such setups. The text does not say how this compares with existing methods or how well it scales beyond the demonstrated case, so its wider impact is uncertain.
- **Background needed**: - Laser frequency stability: how little a laser's color wanders over time; often given as a relative fractional drift.
- Interferometer: a setup that splits light into two paths and recombines them so that small phase differences show up; "unbalanced" means the two path lengths differ on purpose, making the output sensitive to frequency changes.
- Acousto-optic tunable filter: a crystal driven by sound waves that selects a chosen narrow band of light color, tunable electronically.
- Frequency locking: using feedback to force one laser's frequency to follow a reference.
- Electromagnetically induced transparency (EIT): a quantum effect in atoms where a laser that would normally be absorbed passes through, with a sharp transmission feature; used here as a test of stability.
- Units: nm (nanometer, wavelength), MHz (megahertz, frequency), s (seconds). · level: research-level

<details><summary>Original abstract</summary>

We demonstrate an optical frequency stability transfer between two lasers separated by 180 nm using an unbalanced interferometer and an acousto-optic tunable filter. The controlled laser achieved a relative stability better than $1\times{}10^{-10}$ up to $2\times{}10^{3}$s, showcased through the phenomenon of Electromagnetically Induced Transparency. The lock enables frequency tuning over hundreds of MHz while preserving stability and low-frequency noise operation. This method requires minimal laser power and provides continuous and broadband differentiated control over the stabilized lasers, paving the way for a multi-wavelength and compact laser control architecture compatible with quantum applications.

</details>

### [A fermionic $^{171}$Yb clock-magic microscope enabled by matter-wave refocusing](https://arxiv.org/abs/2612.24789)
*Ren\'e A. Villela, Er Zu, Fabian Maier et al.* · `cond-mat.quant-gas` · arXiv:2612.24789v1 · relevance 0.12

- **In one sentence**: The paper demonstrates site-resolved fluorescence imaging of fermionic 171Yb atoms in a clock-magic 3D optical lattice, prepared into a single 2D layer by direct laser cooling and a matter-wave lens refocusing step, reaching a 3D motional ground-state fraction of 0.95 and a reported 98.40% pinning fidelity over about 7000 sites.</one_liner>
<parameter name="plain">Researchers want to take snapshots of individual atoms sitting in a grid of laser-made "bins," one atom per spot, to use as a quantum simulator. Here they used a fermionic type of ytterbium atom, cooled it with lasers alone (no evaporative cooling), and squeezed the atoms into a single flat layer by briefly letting them spread and refocus in a laser light sheet. They then imaged the atoms and used a neural network to read out which sites were occupied.
- **Why it matters**: Imaging single atoms in a lattice is a central tool for quantum simulation, and the text claims the cooling is done in the lattice rather than by evaporation, which could in principle allow atoms to be re-cooled and reused after imaging. Whether this leads to continuous fermionic simulators is a stated aspiration, not something the text shows.
- **Background needed**: - Optical lattice: a grid of light-created potential wells that trap atoms, like egg cartons for atoms.
- Fermions: one class of particles (here 171Yb atoms) that obey the Pauli exclusion principle, so two identical ones cannot share a state.
- Quantum simulator: a controllable quantum system used to model other quantum systems that are hard to compute directly.
- Laser cooling and magneto-optical trap: using laser light to slow atoms to very low temperatures and hold them.
- Motional ground state: the lowest vibrational energy state of an atom in its trap; a high fraction means atoms are nearly still.
- Clock (magic) transition: a very narrow optical transition chosen so that the trapping light does not shift it, making the atoms' energy levels insensitive to the lattice.
- Matter-wave lens: a light potential that focuses atomic clouds much as an optical lens focuses light.
- Fluorescence imaging and convolutional autoencoder: taking light-emission pictures of atoms and using a trained neural network to denoise and classify occupancy. · level: research-level

<details><summary>Original abstract</summary>

We demonstrate site-resolved imaging of fermionic $^{171}$Yb in a clock-magic three-dimensional (3D) optical lattice with in-plane lattice constant $a \sim 380$ nm. The entire preparation of ultracold fermions in a single 2D layer consists of direct laser cooling combined with matter-wave refocusing. We load the atoms from a 3D magneto-optical trap on the 556 nm intercombination line into several planes of the 3D lattice and cool them with in-lattice molasses and with clock sideband cooling along the vertical axis. Released into a tightly focused elliptical light sheet that acts as a matter-wave lens, sufficiently cold atoms refocus at its center after a quarter of the sheet's trap period. Quenching the 3D lattice back on at that instant recaptures them into a single plane, and recooling along all three axes results in a 3D motional ground-state fraction of $0.95^{+0.05}_{-0.17}$. Fluorescence imaging on the broad 399 nm $^1S_0 \rightarrow {}^1P_1$ transition resolves single lattice sites, with simultaneous Raman sideband cooling on the 556 nm intercombination line under near-magic conditions for the optical pumping transition. The on-site occupations are reconstructed with a fidelity of 99.82(2)% per atom by a convolutional autoencoder trained on experimental snapshots without supervision, and we measure a pinning fidelity of 98.40(3)% per 1 s exposure across a region of about 7000 lattice sites. Since the sample is cooled in the lattice rather than by evaporation, the same cooling could restore the motional ground state after imaging, so that atoms could be reused or replaced from a reservoir, paving the way to continuous fermionic quantum simulators.

</details>

## Fluids and plasma

### [Study on the evolution of safety factor and kink modes in tokamak sawtooth discharges under ohmic heating conditions](https://arxiv.org/abs/2612.23607)
*Yong Shen, Jiaqi Dong, Hongda He et al.* · `physics.plasm-ph` · arXiv:2612.23607v1 · relevance 0.09

- **In one sentence**: Using EFIT equilibrium and GATO stability codes on HL-2A ohmic sawtooth discharges, this paper scans the axial safety factor q_0 and poloidal beta to trace how m=1/n=1 internal kink modes grow and trigger sawtooth collapses and internal disruptions.
- **In plain words**: In a fusion tokamak, the plasma periodically builds up and then suddenly collapses in a repeating pattern called a sawtooth. This paper uses computer simulations of experiments on the HL-2A device to study how an internal wobble-like instability (a "kink mode") develops during this cycle. The authors report that the instability appears when a key safety-related value drops below 1 and becomes unstable once a pressure-related ratio exceeds about 0.3, and that its growth can cause the internal collapse.
- **Why it matters**: Sawtooth collapses can affect plasma confinement and, in some cases, lead to full disruptions that stop a fusion discharge, so understanding their trigger matters for reactor operation. The paper's claim that the operating beta limit is set by the kink mode's limit when q_0 is above 1 is a specific proposal; its general applicability beyond the HL-2A ohmic cases is not shown in the text.
- **Background needed**: - Tokamak: a doughnut-shaped magnetic device that confines hot plasma for fusion research.
- Ohmic discharge: a plasma heated only by the current flowing through it, with no extra heating beams.
- Sawtooth: a repeating cycle of slow build-up and sudden collapse in the core temperature and density.
- Safety factor q: a measure of how much the magnetic field lines twist around the torus; q_0 is its value at the centre.
- Kink mode / MHD instability: a large-scale distortion of the plasma column, modelled within magnetohydrodynamics (the fluid-like description of plasma).
- Poloidal beta: a ratio comparing plasma pressure to the magnetic field strength that wraps around the plasma's cross-section.
- EFIT and GATO: standard computer codes for reconstructing plasma equilibrium and testing its stability.
- Disruption: a sudden loss of plasma confinement that can end the discharge. · level: research-level

<details><summary>Original abstract</summary>

Sawtooth discharge is an important discharge mode in tokamak experiments. Based on ohmic discharge experiments in the HL-2A tokamak and employing the MHD equilibrium code EFIT and stability code GATO, this study investigates the evolution of kink modes in toakamk sawtooth discharges by simulating and scanning the magnetohydrodynamic (MHD) equilibrium and stability at different axial safety factor (q_0) and poloidal beta (\b{eta}_"p" ). The results indicate that during the sawtooth quiescent phase, the q_0 of circular cross-section plasma typically ranges between 0.6 and 0.8, while the q_0 of divertor plasma is slightly less than 1, and it relaxes to slightly above 1 when the sawtooth wave collapses. When q_0<1, an m=1/n=1 internal kink mode appears in the plasma. If \b{eta}_"p" >0.3, the mode becomes unstable. As \b{eta}_p increases, the instability continues to develop, and at higher \b{eta}_"p" , the growth of kink instability leads to internal disruptions, triggering sawtooth collapse. Sawtooth discharges are in a dynamic process where the plasma oscillates between unstable (when q_0<1) and stable (when q_0>1) states during each sawtooth cycle. As long as the operational \b{eta} limit is not beyond, internal disruptions caused by kink instability do not lead to major disruptions. Whether the plasma disrupts or not depends on whether the kink mode continues to develop, so the operational \b{eta} limit is determined on the base of the kink mode \b{eta} limit when q_0~>1. We explained the internal disruptions and sawtooth collapses from the perspective of evolution of kink modes according to experimental and simulation results.

</details>

### [Evaluation of Explicit Algebraic Reynolds Stress Models for Turbulent Flow Simulations](https://arxiv.org/abs/2612.24890)
*Thamires das Chagas Silva, Jo\~ao Luiz F. Azevedo* · `physics.flu-dyn` · arXiv:2612.24890v1 · relevance 0.09

- **In one sentence**: Evaluates two explicit algebraic Reynolds stress models (nonlinear turbulence closures) within 3-D RANS finite-volume solvers on unstructured grids for transonic aeronautical flows with shocks, shock-boundary layer interaction, and separation.
- **In plain words**: This paper looks at how to better predict the swirling, chaotic motion of air flowing over aircraft wings and bodies, especially where shock waves form and where airflow detaches from surfaces. The authors tested two simplified but more advanced ways of modeling that turbulence inside a standard computer simulation. They report that the test cases, though still somewhat simplified, suggest these models could improve predictions of transonic flows with shock waves.
- **Why it matters**: Predicting shocks and separated flow is hard for the simulation tools that aircraft designers use, so better turbulence models could matter for design. The text frames the work as a cost-effective step toward tools industry could use, but it does not give quantitative results, so the size of any gain is unknown from this summary alone.
- **Background needed**: - Reynolds-averaged Navier-Stokes (RANS) equations: the standard equations for airflow, with the chaotic turbulent part averaged out and modeled.
- Turbulence closure model: an added set of rules that estimates the effect of turbulence, since it cannot be computed directly at practical cost.
- Reynolds stresses: the extra momentum transfer caused by turbulent eddies.
- Explicit algebraic Reynolds stress model (EARSM): a simpler, nonlinear version of a more detailed turbulence model that captures effects standard models miss.
- Transonic flow and shock waves: air near the speed of sound, where abrupt pressure jumps form on wings.
- Finite volume method on unstructured grids: a way of dividing the airspace into small cells and solving the equations in each cell. · level: research-level

<details><summary>Original abstract</summary>

Two explicit algebraic Reynolds stress models (EARSMs) are evaluated in the present work to simulate turbulent flows around aeronautical configurations. The paper solves the 3-D Reynolds-averaged Navier-Stokes (RANS) equations, coupled with appropriate turbulence closure models. Equations are discretized using a cell-centered, finite volume method for general unstructured grids. The main thrust of the work is to study the possible improvement in the representation of flight conditions in which there are shock waves, interaction between shock waves and boundary layers, or flows with separation. The present work is part of an effort concerned with evaluating the effects of more advanced turbulence models in the solution of such flows, at the same time that providing for a cost-effective flow simulation capability that could be used by industry. The test cases addressed in the paper, although still somewhat simplified, demonstrate that there is potential for improvement in the representation of transonic flows with shock waves with the use of the nonlinear turbulence models.

</details>

## Biological physics

### [Non-reciprocal consumer-resource dynamics beyond the classical niche paradigm](https://arxiv.org/abs/2612.24906)
*Paul Duruisseau, Ada Altieri* · `cond-mat.dis-nn` · arXiv:2612.24906v1 · relevance 0.05

- **In one sentence**: A dynamical mean-field analysis of the non-reciprocal MacArthur consumer-resource model, using a generating-functional approach, derives effective stochastic dynamics and a linear-stability threshold for collective instability under logistic, sublinear, and chemostat resource supply.
- **In plain words**: The paper asks when many species competing for shared food sources settle into a stable mix, and when their populations keep fluctuating instead. The authors build a statistical-physics style model in which consumers and resources affect each other through different, only partly matched interaction strengths, and they reduce it to simpler random processes that keep the time-delayed feedback between the two groups. A linear stability analysis then gives a threshold for when the community tips into persistent fluctuations.
- **Why it matters**: The work links ecological competition and species selection to dynamical stability in a setting where the usual symmetric-interaction assumption is relaxed, which is relevant to real ecosystems and to other many-component systems with asymmetric coupling. The text does not show how far the results apply beyond the model considered, so the broader significance is uncertain.
- **Background needed**: - Consumer-resource model: species (consumers) eat shared resources, which regrow or are supplied from outside; resources are depleted by consumption.
- Reciprocity: whether species affect each other equally (symmetric) or not (non-reciprocal). Symmetric interactions usually make stability easier to analyse.
- Dynamical mean-field theory: a method from statistical physics that replaces the effect of many random interactions with a single averaged description in very large systems.
- Generating functional: a mathematical tool for summarising all possible trajectories of a random system.
- Linear stability analysis: checking whether small disturbances from a steady state grow or die away.
- Logistic growth, sublinear growth, chemostat: different rules for how resources are replenished (capped growth, slower-than-proportional growth, or continuous inflow and outflow in a lab vessel). · level: research-level

<details><summary>Original abstract</summary>

When does competition for resources lead to stable coexistence, and when does it generate persistent fluctuations? We address this question through a dynamical mean-field theory of the non-reciprocal MacArthur consumer-resource model, in which resource depletion and consumer growth are governed by distinct, correlated interaction matrices. Using a generating functional approach, we derive effective stochastic processes that retain the full retarded feedback between consumers and resources in the thermodynamic limit. For logistic resource growth, a linear perturbation analysis reveals that the onset of collective instability is controlled by the interplay between interaction reciprocity and the ratio of surviving consumers to non-depleted resources. For more general supply mechanisms, including sublinear growth and chemostat dynamics, this threshold is further modulated by a factor quantifying the heterogeneity of individual resource responses. These results connect ecological selection to dynamical stability and clarify how resource renewal shapes coexistence in non-reciprocally interacting communities.

</details>

### [Percolation-based model of the time-dependent elastic properties of porous titanium-bone tissue composites](https://arxiv.org/abs/2612.23028)
*Daria Kyvala* · `physics.bio-ph` · arXiv:2612.23028v1 · relevance 0.05

- **In one sentence**: An effective percolation model is used to describe how the stiffness (Young's modulus) of porous titanium scaffolds filled with growing bone changes over time, and it compares two competing hypotheses about when bone connectivity forms relative to tissue maturation.
- **In plain words**: Metal implants with tiny pores are often designed to let bone grow into them, and how stiff the combined metal-and-bone material becomes over time matters for whether the implant works. This paper builds a simple mathematical model, based on percolation (the idea of when pieces first link up into one connected network), and applies it to earlier experimental data for scaffolds with 30, 40 and 50% porosity. The authors report that both of their competing scenarios fit the data, but the one where a connected bone network forms early fits better with fewer adjustable parameters.
- **Why it matters**: Predicting how quickly an implanted scaffold gains stiffness as bone grows into it could help in designing implants that carry load safely as healing proceeds. The text presents this as a minimal, first-step framework rather than a validated predictive tool, and it does not resolve the detailed spatial biology of the scaffold.
- **Background needed**: - Porosity: the fraction of a material's volume that is empty space (here, pores in a titanium scaffold).
- Scaffold: a porous structure implanted to support tissue growth, here filled by new bone.
- Young's modulus: a measure of stiffness, i.e., how much a material resists being stretched or compressed.
- Percolation: a threshold concept from statistical physics; when enough of a space is filled, pieces suddenly link into one connected cluster spanning the whole system.
- Maturation: the process by which newly formed bone tissue becomes denser and mechanically stronger over time.
- Hypothesis fitting: comparing two model assumptions against the same measured data, and preferring the one that explains it with fewer adjustable parameters. · level: research-level

<details><summary>Original abstract</summary>

Changes in the mechanical properties of implanted metallic scaffold into a bone depend not only on the amount and its maturation, but also on ability of the ingrown bone to form a mechanically connected network within the scaffold pores. This work presents an effective percolation model for calculating the time-dependent evolution of the Young's modulus of a titanium-bone biocomposite. The model was applied to previously reported experimental data for titanium scaffolds with porosities of 30, 40 and 50%. Two competing mechanisms were considered by two alternative hypotheses. The first hypothesis assumes that a connected bone network is formed at an early stage and is followed by subsequent tissue maturation. In other words, percolation and the formation of a large connected cluster within the pore space occur earlier than the major maturation of the bone tissue. The second hypothesis assumes that newly formed bone has only a weak mechanical impact before maturation and the main increase in the elastic modulus occurs later, when a percolating cluster is formed by already matured bone tissue. Both hypotheses reproduce the experimental data, although H1 provides a better fit with fewer adjustable parameters, supporting the early-connectivity scenario. The proposed model provides a minimal description of bone filling, connectivity and maturation, relating these processes to the macroscopic stiffness without explicitly resolving the spatial mechanobiology of the scaffold. The results demonstrate how alternative assumptions about bone network formation and maturation can be examined within a common mechanical framework. The model provides a basis for further development towards predictive descriptions of bone growth and scaffold-tissue interaction.

</details>

## Climate, atmosphere and Earth

### [Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives](https://arxiv.org/abs/2612.23292)
*Qingsong Xu, Yao Li, Jonathan L. Bamber et al.* · `cs.CV` · arXiv:2612.23292v1 · relevance 0.06

- **In one sentence**: HazardX is a unified framework that reviews and benchmarks multimodal foundation models for monitoring (mapping observed hazard states from Earth observation data) and forecasting (predicting hazard evolution) of floods, landslides and wildfires, and sketches a modular decision-support agent concept.
- **In plain words**: Natural hazards such as floods, landslides and wildfires are becoming more important to track as climate change and population exposure grow. This paper argues that the two main tasks, spotting what is happening from satellite and other Earth observation data and predicting how it will spread, are usually studied separately, and it tries to bring them into one common framework. The authors benchmark 20 monitoring methods and 11 forecasting methods and report that no single model design or size is consistently best; results depend on the hazard, the sensors used, the time window, and how the model is adapted.
- **Why it matters**: Disaster agencies need both current hazard maps and forward predictions, so a shared framework and public benchmark could help compare methods fairly across hazards. The text does not show how well these models would perform in operational use, so the practical value is still an open question.
- **Background needed**: - Earth observation (EO): data collected by satellites and aircraft sensors about land, water and atmosphere.
- Monitoring vs. forecasting: monitoring estimates the current state (e.g., where floodwater is); forecasting predicts future spread.
- Foundation model: a large AI model pretrained on broad data and then reused or adapted for specific tasks.
- Multimodal: combining different data types, such as optical and radar images, weather inputs and terrain maps.
- Benchmark: a standard test set used to compare methods on equal terms.
- Spatiotemporal: varying across both space and time. · level: research-level

<details><summary>Original abstract</summary>

As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extracting observed hazard states from Earth observation (EO) data, whereas forecasting seeks to predict their subsequent spatiotemporal evolution. This fragmentation limits systematic comparison across hazards and modelling paradigms and constrains the development of multimodal foundation models. Here, we introduce HazardX, a unified framework for multimodal foundation models in natural hazard monitoring and forecasting. Specifically, HazardX-Monitoring reviews representative monitoring datasets and methods and organizes heterogeneous spatial, spectral, temporal, and cross-sensor EO information within a common multimodal representation paradigm. HazardX-Forecasting reviews natural hazard forecasting datasets and modelling approaches and establishes a multimodal spatiotemporal formulation that integrates evolving hazard states and dynamic forcings with static environmental attributes. HazardX-Bench independently evaluates monitoring and forecasting capabilities across floods, landslides, and wildfires, benchmarking 20 methods on six monitoring datasets and 11 methods on four forecasting datasets. The results show that no single architecture or model scale is consistently optimal; performance instead depends on hazard characteristics, sensing configuration, temporal context, pretraining domain, and downstream adaptation. These findings motivate HazardX-Agent as a perspective on modular hazard intelligence, in which multimodal foundation models serve as reusable components for integrated monitoring, forecasting, and decision support. The HazardX community is publicly available at https://github.com/HydroPML/HazardX.

</details>

### [Report-source composition and turbulence-intensity shares in the U.S. pilot-report archive, 2001-2025](https://arxiv.org/abs/2612.23257)
*Denys Kolomiiets* · `physics.ao-ph` · arXiv:2612.23257v1 · relevance 0.06

- **In one sentence**: A source-aware audit of the U.S. pilot-report (PIREP) archive finds that the apparent decline in the share of severe-enough turbulence reports from jets, 2001-2025, depends on the window, the denominator and the mix of report-source streams, so it cannot yet be read as atmospheric change.
- **In plain words**: Pilots file short reports when they feel turbulence, and these reports are a public record that could show whether bumpy flying at cruise altitude is getting more common. This paper checks whether that record supports such a claim. The authors find that the share of turbulence reports rated moderate or worse fell over 2001-2025, but that much of the fall comes from changes in who files the reports and how they are tagged, not necessarily from the sky.
- **Why it matters**: Climate models and reanalyses suggest clear-air turbulence may be increasing, so an observational record that could test this matters for aviation safety and climate research. The paper is a caution about using this particular archive as direct evidence of change, and it points toward needing source-aware models and checks against an independent atmospheric record.
- **Background needed**: - Clear-air turbulence: bumpiness at cruise altitude without visible cloud, hard to observe directly.
- PIREP (pilot report): a voluntary, free-text report from a pilot about weather, including turbulence intensity (for example, moderate or greater, MOD+).
- Reanalysis: a computer reconstruction of past weather that combines models with observations.
- Odds ratio per decade: a measure of how the odds of a report being MOD+ change over ten years; below 1 means a decline.
- Source streams and tags: reports arrive through different channels (airline web forms, air traffic control centres, untagged entries), and their severity mix differs.
- Change-point detection: statistical search for abrupt shifts in a time series; the paper notes it can find breaks even in a smooth decline.
- Fixed effects: statistical controls that adjust for differences between groups, here report sources. · level: research-level

<details><summary>Original abstract</summary>

Reanalyses and climate models indicate that clear-air turbulence at cruise altitudes is becoming more frequent. This paper asks which trend statements the public U.S. archive of pilot reports (PIREPs) supports. Its 15,964,131 records for January 2001 to October 2026, from the Iowa Environmental Mesonet, were hashed, decoded with a tested parser and de-duplicated. The primary sample is 1,922,573 turbulence-describing reports from transport jets at 25,000-45,000 ft over the contiguous United States in 2001-2025. Their share of moderate-or-greater (MOD+) reports falls from 64.6% in 2001 to 37.7% in 2025; the odds ratio per decade is 0.64 (nominal 95% interval 0.55-0.84). Tags in the text identify report-source streams: airline submissions through the Aviation Weather Center web form, tags of air route traffic control centers, and untagged reports. Their MOD+ shares differ up to 2.4-fold, and their mix changes. The mix accounts for 98-114% of the fall in 2004-2005, however a source is defined. Over the whole period its share depends on that definition and on the years compared: 10-47% between single years with streams as sources, -12% to 22% with the tag forms of each center pooled. The rest occurs within sources, including center-specific falls among untagged reports. Stream or tag fixed effects steepen the 2001-2025 odds ratio to 0.56 or 0.52, as most reports fall in 2015-2025, when the mix moved toward streams with higher MOD+ shares. A change-point detector calibrated for autocorrelated noise finds four or five breaks, and about four on a simulated smooth decline; a pre-specified shape test rejects the five-step model but not smooth change. Trend estimates from the archive therefore depend on the window, the denominator and the source mix. Reading them as atmospheric change requires source-aware models and calibration against an independent atmospheric record.

</details>

## Cosmology

### [The Fate of the Universe in Quintom Cosmology in Light of DESI DR2](https://arxiv.org/abs/2612.24699)
*Xin Ren, Yi-Fu Cai, Si-Yu Li et al.* · `astro-ph.CO` · arXiv:2612.24699v1 · relevance 0.21

- **In one sentence**: A study of how the universe could end under "Quintom" dark energy models, using DESI DR2 constraints and a two-field oscillating Quintom model whose equation of state repeatedly crosses the cosmological-constant boundary.
- **In plain words**: This paper asks what the far future of the universe might look like if dark energy, the mysterious force speeding up cosmic expansion, changes over time. The authors take recent measurements from the DESI survey, which hint that dark energy may be weakening, and extrapolate them forward. They also study a model with two interacting fields whose dark energy swings back and forth across a key boundary, and report that this model can produce alternating phases of expansion and contraction.
- **Why it matters**: Recent DESI data have raised the possibility that dark energy is not constant, and the future fate of the universe depends on that behavior. The paper shows what different parametrized models would imply, but the text gives no information on how well those extrapolations hold beyond the observed range, so its conclusions should be treated as model-dependent.
- **Background needed**: - Dark energy: the unknown component that makes cosmic expansion accelerate.
- Equation of state (EoS): the ratio of dark energy's pressure to its energy density; a cosmological constant has a fixed value of -1.
- Quintom: a class of dark energy models where the EoS crosses -1 over time, unlike a fixed constant.
- CPL parametrization: a standard simple formula (Chevallier–Polarski–Linder) for how the EoS changes with time, used to fit data and extrapolate.
- DESI DR2: the second data release of the Dark Energy Spectroscopic Instrument, a galaxy-mapping survey whose results are the observational basis here.
- Accelerated vs. decelerated expansion: whether the universe's expansion is speeding up or slowing down.
- Extrapolation: projecting a fitted model into the future, which carries uncertainty. · level: research-level

<details><summary>Original abstract</summary>

We investigate the future fate of the Universe in Quintom dark energy scenarios. We first summarize the possible future fates of the Universe corresponding to different parametrized dark energy models. In particular, the Dark Energy Spectroscopic Instrument DR2 constraints favoring a Quintom-B evolution suggest a future transition from accelerated to decelerated expansion under the Chevallier--Polarski--Linder (CPL) extrapolation. We then consider a two-field oscillating Quintom model in which the effective dark energy EoS repeatedly crosses the cosmological constant boundary. By relating the model parameters to the observationally constrained CPL parameters, we investigate its future cosmological evolution. The oscillating Quintom scenario exhibits alternating phases of cosmic expansion and contraction, demonstrating that this scenario can produce a richer evolutionary behavior for the Universe.

</details>

### [Cosmic birefringence tomography with radio galaxies II: Constraints on dark energy induced birefringence and its frequency independence](https://arxiv.org/abs/2612.25071)
*Fumihiro Naokawa, Toshiya Namikawa* · `astro-ph.CO` · arXiv:2612.25071v1 · relevance 0.15

- **In one sentence**: Using radio-galaxy polarization samples, the paper constrains redshift-dependent cosmic birefringence induced by dark energy, tests the n·π phase ambiguity, and bounds the frequency dependence (spectral index d) of the late-time signal, with Faraday rotation (d = -2) excluded at more than 5σ.
- **In plain words**: The paper asks whether the plane of polarized light from distant radio galaxies has been twisted as it travels through space, possibly by dark energy, the unknown force driving the universe's accelerating expansion. The authors analyze a sample of these galaxies and find that integer-multiple twists are ruled out, while a zero-twist case gives a result of -0.3 ± 1.3 degrees, consistent with no twist. They also report a limit on how the twist depends on radio frequency, which argues against the twist being ordinary Faraday rotation.
- **Why it matters**: If dark energy rotates light, that would be a window onto new physics beyond the standard cosmological model, so limits on the effect matter. The text reports that the result is consistent with zero and also with CMB-based values within 1σ, and that systematic errors from instrument angle calibration may remain, so it is a constraint rather than a detection.
- **Background needed**: - Cosmic birefringence: a rotation of the polarization plane of light as it travels through the universe.
- Polarization: the orientation of a light wave's oscillation; radio galaxies emit polarized radio waves whose angle can be measured.
- CMB (cosmic microwave background): the faint afterglow of the early universe, used as another source of birefringence measurements.
- Dark energy: the unknown component driving accelerated cosmic expansion; here proposed as the source of the rotation.
- Redshift: a measure of how far back in time (and how much the light has stretched) we are seeing; "redshift evolution" means how the effect changes with cosmic time.
- Phase ambiguity (nπ): the rotation angle is only measured modulo π, so several possible integer values n must be tested.
- Spectral index d: describes how the rotation scales with frequency; Faraday rotation corresponds to d = -2.
- Sigma (σ): a measure of statistical confidence; 5σ is a very strong exclusion.
- This is paper II in a series; it relies on a prior sample paper (Battye, Jackson & Browne 2026). · level: research-level

<details><summary>Original abstract</summary>

We constrain the redshift evolution of cosmic birefringence induced by dark energy using the standard cross samples obtained by Battye, Jackson \& Browne (2026). We conclude that dark-energy-induced birefringence for nonzero integer values of $n$ associated with the $n\pi$ phase ambiguity are rejected. If $n=0$, we obtain $\beta_{\mathrm{CMB}} = -0.3 \pm 1.3~\mathrm{deg}$ that could still include systematics from miscalibration angle. This result is consistent with zero but also includes the values of $\beta_{\mathrm{CMB}}$ reported from CMB observations within $1\sigma$. We further investigate the frequency dependence of the reported cosmic birefringence signal using our dataset, and obtain the most stringent constraint on the spectral index for the late time cosmic birefringence, $d = -0.11^{+0.39}_{-0.33}$, excluding Faraday rotation ($d=-2$) at more than $5\sigma$.

</details>

## Galaxies

### [JADES: How Star Formation Histories Trend with Large-Scale Environment Across 0.1 < z < 14](https://arxiv.org/abs/2612.23227)
*Tristen Shields, Yongda Zhu, Marcia Rieke et al.* · `astro-ph.GA` · arXiv:2612.23227v1 · relevance 0.18

- **In one sentence**: Using simulation-based inference SED fitting of about 105,000 GOODS-S galaxies with JWST/NIRCam photometry, this paper measures how non-parametric star formation histories and their burstiness correlate with kernel-density-estimated local environment across 0.1 < z < 14.
- **In plain words**: Astronomers wanted to know whether the neighbourhood a galaxy sits in affects how fast it makes stars and how unevenly it does so. Using JWST camera data for roughly 105,000 galaxies in one sky field, they fitted models of each galaxy's star-making history and compared those histories with how crowded each galaxy's surroundings are. The reported findings include that stellar mass rises with environment at all redshifts, with signs of environment-driven shutdown of star formation at lower redshifts for the more massive galaxies.
- **Why it matters**: It adds observational evidence on whether environment shapes early star formation bursts and quenching, a question relevant to how galaxies grow across cosmic time. The text does not show how strong or general these trends are beyond this one field, so its wider significance remains to be tested.
- **Background needed**: - Redshift (z): a measure of how far back in time we see a galaxy; larger z means earlier in the universe. z around 14 is roughly the first few hundred million years after the Big Bang.
- JWST / NIRCam: the James Webb Space Telescope and its near-infrared camera, which measures galaxy brightness through 17 filters here.
- SED fitting: inferring a galaxy's properties (mass, star formation, age) by matching its brightness across filters to models.
- Simulation-based inference: a machine-learning method that learns the link between model parameters and observations from many simulated examples.
- Star formation history (SFH): how a galaxy's star-making rate changed over time; "dense basis" is one flexible way to describe it.
- Burstiness: here, the ratio of star formation in the last 10 million years to the last 100 million years.
- Environment via kernel density estimation: estimating how many neighbouring galaxies surround each galaxy, with a weighting and edge correction.
- Quenching: a galaxy stopping or sharply slowing its star formation.
- GOODS-S: a well-studied deep-survey patch of sky. · level: research-level

<details><summary>Original abstract</summary>

Observations from JWST have revealed that high redshift galaxies go through bursts and quiescent periods in their star formation histories (SFHs). It is well-known that observed properties of galaxies are correlated with their environment, with star formation (and possibly bursty star formation) being among them. In this work, we use a simulation-based inference (SBI) approach for SED fitting to infer the SED parameters for ~105,000 galaxies within the GOODS-S field with photometric redshifts $0.1 < z < 14$. We train an SBI model to infer physical galaxy parameters from integrated photometry in 17 JWST/NIRCam filters, with the flexibility to account for missing coverage in different filters. Using the "dense basis" non-parametric SFHs to measure star formation averaged on different timescales, and weighted Gaussian kernel density estimation (KDE) with boundary correction to measure galaxy environment, we explore how star formation and the burstiness of SFHs correlate with environment across redshift and stellar mass. Stellar mass trends positively with environment at all redshifts. We find evidence for environmental quenching at $z < 2$ and $M_\star > 10^8 M_{\odot}$, while specific star formation trends positively with the environment at most stellar masses at $2 < z < 3$. The burstiness of SFHs, defined as the ratio of SFR in the last 10 Myr to the last 100 Myr, trends positively with the environment at low masses ($M_{\star} < 10^{7.5} M_{\odot}$) for redshifts $z < 3$, and at masses $10^7 < M_{\star} < 10^9 M_{\odot}$ for redshifts $z > 3$.

</details>

### [CampFIRE: massive, bound star clusters dominate star formation in simulated high-redshift galaxies](https://arxiv.org/abs/2612.23133)
*Connor A. Painter, Jenna Samuel, Michael Boylan-Kolchin et al.* · `astro-ph.GA` · arXiv:2612.23133v1 · relevance 0.15

- **In one sentence**: A cosmological simulation (CampFIRE-800, FIRE-3 physics) finds that massive, gravitationally bound star clusters at redshift 9 to 20 account for most star formation, with a shallow cluster mass function (slope about -1.23, truncation near 3e6 solar masses).
- **In plain words**: This study uses a computer simulation of the early universe, when galaxies were forming less than a few hundred million years after the Big Bang, to ask where new stars were born. It tracks groups of stars that stay tightly bound together as star clusters. The authors report that most stars formed in the simulation came from such clusters, especially the most massive ones.
- **Why it matters**: If clusters dominate star formation in early galaxies, that changes how astronomers should interpret observations of distant galaxies. The authors note the clusters resemble compact young clusters seen in recent observations and may be ancestors of old metal-poor globular clusters, though the text does not test that link directly.
- **Background needed**: - Redshift (z): a measure of how far back in time we look; higher z means earlier in cosmic history. z of about 9 to 20 is roughly the first few hundred million years.
- Star cluster: a group of stars born together from one gas cloud; "bound" means they are held together by their own gravity.
- Globular cluster: a dense, old cluster of stars found in galaxy outskirts today.
- Metal-poor: containing few elements heavier than helium, typical of early stars.
- Cosmological simulation: a computer model of how structure, gas and stars evolve in the universe, with FIRE-3 as the set of rules for star formation and feedback.
- Mass function: how many clusters exist at each mass; the slope describes how quickly numbers fall with mass.
- Solar mass: the mass of the Sun, used as a unit. · level: research-level

<details><summary>Original abstract</summary>

Theoretical expectations and recent observational results point to an increasing contribution of massive, bound clusters to star formation as gas surface densities increase, a condition expected to be common in galaxies at cosmic dawn. We analyze $1488$ bound star clusters with masses of $M_{\rm cl} \gtrsim 4 \times 10^4\,M_\odot$ (corresponding to $\ge 50$ particles) identified at $9 \lesssim z \lesssim 20$ in CampFIRE-800, a cosmological simulation of galaxy formation implementing FIRE-3 physics over a ($5\,{\rm comoving\,Mpc})^3$ volume. Cluster initial masses ($M_{\mathrm{cl}} = 10^4\mathrm{-}10^7\,M_{\odot}$), age spreads ($\sigma_{\mathrm{age}} = 0.2\mathrm{-}5\,\mathrm{Myr}$), and sizes ($R_{\mathrm{cl},50} = 1\mathrm{-}10\,\mathrm{pc}$) are consistent with recent observations of high-$z$ compact single-burst star clusters and expected progenitors of local metal-poor globular clusters. The simulated clusters are long-lived: $79\%$ of identified clusters survive to the simulation end at $z=8.9$ (with a corresponding maximum age of $\sim 350\,\mathrm{Myr}$). Simulation-wide, star formation is dominated by massive, bound clusters: $72\%$ of $z>9$ star formation originates in clusters with $M_{\mathrm{cl}} \ge 4 \times 10^4\,M_{\odot}$ and $48\%$ comes from clusters with $M_{\mathrm{cl}} \ge 10^6\,M_{\odot}$. The global cluster mass function has a shallow slope of $\beta \approx -1.23 \pm 0.04$ and truncation mass of $M_{\mathrm{crit}} \approx 3 \times 10^6\,M_{\odot}$. Intriguingly, $\gtrsim 50\%$ of star formation before $z=11$ occurs in isolated star-cluster-like dwarf galaxies, which have similar physical properties to clusters in other galaxies but occupy their own dark matter halo. These results underscore the importance of understanding clustered star formation in systems with high gas surface densities when interpreting observations of high-redshift galaxies.

</details>

## Exoplanets and planetary science

### [Spatially Resolved Gas Surface Densities in the HD 169142 disc from Pressure-broadened CO Line Wings](https://arxiv.org/abs/2612.24344)
*Tomohiro C. Yoshida, Hideko Nomura, Sean M. Andrews et al.* · `astro-ph.EP` · arXiv:2612.24344v1 · relevance 0.15

- **In one sentence**: Using pressure-broadened CO J=2-1 line wings from concatenated archival ALMA data, the paper constrains the radial gas surface density profile of the 10 Myr-old HD 169142 disc, finding a gas ring near 64 au coincident with the outer dust ring.
- **In plain words**: The paper is about the gas inside a young, planet-forming disc of dust and gas around a star called HD 169142, which is about 10 million years old. Gas is hard to measure directly, so the authors used the faint, wide wings of a carbon monoxide signal, which are broadened by collisions between molecules and are sensitive to how much gas is packed in. They found a ring of gas peaking about 64 astronomical units from the star, sitting where the outer ring of dust is, with a substantial amount of mass.
- **Why it matters**: Finding a lot of gas in a disc this old is said to be hard to square with standard models, where gas is assumed to disappear within the first few million years, and the authors suggest it could extend the window for planet formation. The text does not show how widely this holds for other discs, so the implication should be treated as a tentative claim from one system.
- **Background needed**: - Protoplanetary discs: rotating disks of gas and dust around young stars, where planets form.
- Surface density: how much mass lies per unit area at a given distance from the star; it sets how much material is available for planets.
- Herbig Ae star: a young, relatively massive star still surrounded by its natal disc.
- CO (carbon monoxide) line: a radio signal from CO molecules, observed with ALMA (a radio telescope array in Chile). Its wings are broadened by pressure between molecules, which depends on gas density.
- Gravitational instability: when a disc's self-gravity becomes strong enough to clump material; the paper says the gas is near this threshold and shows spiral arms.
- Astronomical unit (au): the Earth–Sun distance; Jupiter masses (M_Jup) are used for the gas mass. · level: research-level

<details><summary>Original abstract</summary>

Characterizing the physical and chemical structures of protoplanetary discs is fundamental to understanding the processes of planet formation. In particular, the gas surface density is a critical parameter, as it determines the quantitative potential for planet formation and the gas regulates physical and chemical processes within the disc. However, it has been challenging to observationally measure the gas surface densities with conventional methods. We aim to constrain the radial profile of the gas surface density in the nearby protoplanetary disc surrounding the 10 Myr-old Herbig Ae star HD 169142 and discuss its planet formation potential in terms of its gas content. We produced a deep image cube of the CO $J=2-1$ line at 0.15 arcsec resolution by concatenating all available archival Atacama Large Millimeter/submillimeter Array (ALMA) data. Our analysis focuses on the Lorentzian line wings resulting from pressure broadening, which is sensitive to the volume density of molecular hydrogen. We detect radially resolved pressure-broadened line wings and constrain the radial profile of the total gas surface density. The gas surface density shows a ring-like structure and peaks at $r=64$ au with a value of $13-51$ g cm$^{-2}$. The gas ring is colocated with the outer ring of the dust continuum disc. The gas mass within the ring at $r\sim64$ au is substantial and is estimated to be $22-90\ M_{\rm Jup}$. The gas surface density is around the threshold for gravitational instability. We also detect tightly wound spirals in the CO disc, implying that the disc is in a gravitationally self-regulated state. The detection of a significant reservoir of gas in a 10 Myr-old disc is not fully consistent with standard disc evolution scenarios, in which the gas disc is typically assumed to dissipate within the first few Myr. This may also extend the planet formation window beyond previous expectations.

</details>

### [The Search for the Planet Predicted by a Velocity Kink in the HD 97048 Protoplanetary Disk](https://arxiv.org/abs/2612.23150)
*Camryn Mullin, Ruobing Dong, Jarron Leisenring et al.* · `astro-ph.EP` · arXiv:2612.23150v1 · relevance 0.15

- **In one sentence**: JWST/NIRCam coronagraphic imaging (F200W and F444W, with ADI and RDI) tests a kinematically predicted planet in the HD 97048 protoplanetary disk and finds a 5.3σ F200W candidate offset by 34° from the predicted position, but no F444W counterpart and no confirmation that it is a planet.
- **In plain words**: Young stars are often surrounded by spinning disks of gas and dust where planets may be forming. Astronomers predicted a planet in the disk of the star HD 97048 by measuring how the gas moves, and this paper points a space telescope at the predicted spot to look for it directly. The team found a faint light source near the disk, but it is in a different direction than predicted and is not confirmed as a planet, since leftover image-processing artifacts and light scattered by the disk could explain it.
- **Why it matters**: If gas-motion kinks reliably mark newborn planets, this method could find planets that are hard to see directly, but this paper is a test of that idea and so far the result is inconclusive. The text does not say how widely the kink method has been validated beyond this system.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Kink (velocity kink): a local bend in the gas's speed pattern, which can be a sign that a planet's gravity is tugging on the gas.
- Direct imaging: photographing a planet's own light, usually by blocking the bright star with a coronagraph.
- JWST/NIRCam: the James Webb Space Telescope's infrared camera; F200W and F444W are its two filters (near- and mid-infrared wavelengths).
- ADI and RDI: two ways of subtracting the starlight from images, one using the telescope's own rotation over time (angular differential imaging), the other using images of a different reference star (reference star differential imaging).
- Sigma (σ): a measure of how unlikely a signal is to be noise; 5.3σ is a fairly strong but not conclusive detection.
- Jupiter mass (M_Jup): a unit for planet mass; the predicted planet is 2–3 Jupiter masses.
- Evolutionary models (AMES-Cond): theoretical models that convert a young planet's brightness into a mass, assuming an age of about 1 million years. · level: research-level

<details><summary>Original abstract</summary>

Localized kinks in protoplanetary disk gas kinematics offer a promising indirect route to discovering newborn planets, yet independent confirmation of these candidates remains elusive. We present the latest targeted direct-imaging test of the kink-planet paradigm using JWST/NIRCam observations of HD 97048, a benchmark system wherein a $2$-$3$$\,M_{\rm Jup}$ planet has been predicted at a projected separation of $0.45^{\prime\prime}$. We perform coronagraphic imaging with the F200W and F444W filters using angular differential imaging (ADI) and reference star differential imaging (RDI). The F200W ADI results reveal a $5.3\sigma$ companion candidate offset by $34^\circ$ in position angle from the predicted planet location, with a clump at the same position in the F200W RDI data, but no corresponding detection in F444W with either method. The F200W flux of $4.5\times10^{-4}$Jy indicates a planet mass of $9.2\,M_{\rm Jup}$ for a 1 Myr planet under AMES-Cond evolutionary models and assuming no local disk extinction. The F444W upper limit is compatible with this photometric interpretation. Residual ADI systematics and structured scattered light from the disk prevent us from confirming the planetary nature of this source. At the outer edge of the scattered-light disk, our F200W data reach a detection limit of $1.7\times10^{-6}$ Jy, corresponding to $0.4\,M_{\rm Jup}$ under the same evolutionary model assumptions. The RDI analysis further resolves the disk rings in total intensity and reveals azimuth-dependent brightness asymmetries that may trace shadows or intrinsic nonaxisymmetric structure.

</details>

## High-energy astrophysics

### [A Crustal-Avalanche Mechanism for Repeating Fast Radio Bursts Lacking Earthquake-Like Productivity](https://arxiv.org/abs/2612.23264)
*Yoshiyuki Inoue, Shotaro Yamasaki, Takahiro Hatano* · `astro-ph.HE` · arXiv:2612.23264v1 · relevance 0.26

- **In one sentence**: Using 17,025 FAST burst entries from four repeating fast radio burst sources, the authors test whether bigger bursts trigger more follow-on bursts, finding no energy dependence that matches earthquake-like scaling and proposing an Olami-Feder-Christensen crustal-avalanche model that fits the observed productivity exponent and weak clustering.
- **In plain words**: Fast radio bursts are very brief, very bright flashes of radio waves from distant cosmic sources, and some of them repeat. This paper asks whether a stronger flash makes more follow-up flashes come soon after, the way bigger earthquakes tend to have more aftershocks. The authors counted bursts from four sources observed with the FAST radio telescope and found no such energy dependence, while a simple model of a stressed crust that releases energy in avalanches reproduces that lack of dependence.
- **Why it matters**: If the bursts' aftershock pattern does not scale with energy like earthquakes, that constrains what physically drives repeating bursts, which is an open question in the field. The text supports the measured result and model fit, but whether the crustal-avalanche picture is the right explanation for these sources is not established by this abstract alone.
- **Background needed**: - Fast radio bursts (FRBs): millisecond-scale radio flashes from far outside our galaxy; some repeat.
- FAST: the Five-hundred-meter Aperture Spherical radio Telescope in China, a very sensitive radio dish.
- Aftershocks: smaller quakes that follow a main quake; in earthquake statistics, bigger quakes usually produce more aftershocks, measured by a productivity exponent.
- Productivity exponent (a_eff): a number describing how strongly the count of follow-on events grows with the energy of the triggering event; near zero means no energy dependence.
- Forward modeling: simulating earthquake-like sequences, converting their energy into radio energy, and applying the same detection cutoff as the telescope, so the comparison is fair.
- Olami-Feder-Christensen model: a simple computer model of a stressed, slowly loaded crust that releases stress in avalanches, used here as a stand-in for a burst-producing system.
- Clustering: the tendency of bursts to arrive in groups in time. · level: research-level

<details><summary>Original abstract</summary>

Repeating fast radio bursts show aftershock-like timing, but whether larger bursts trigger more successors, as larger earthquakes do, is poorly constrained. Using 17,025 burst entries from four sources observed with FAST, we count successors beyond the sub-second scale of single bursts and find no energy dependence, with a productivity exponent $a_{\mathrm{eff}}=-0.030\pm0.030$. Earthquake-like sequences, forward modeled through a stochastic conversion of quake energy to radio energy and a detection threshold, lie 3.8 sigma - 4.8 sigma above this value, and stay above it over a wide family of conversions. A dissipative crustal avalanche of the Olami-Feder-Christensen class, seen through the same conversion and threshold with parameters fixed without timing data, predicts both $a_{\mathrm{eff}}=-0.027\pm0.035$ and the weak clustering of the bursts.

</details>

### [Impact of crust-core connection procedures on the tidal deformability of neutron stars](https://arxiv.org/abs/2602.11809)
*Junbo Pang, Hong Shen, Jinniu Hu* · `astro-ph.HE` · arXiv:2602.11809v1 · relevance 0.17

- **In one sentence**: Compares three ways of joining the crust and core of a nonunified neutron-star equation of state and finds that the tidal deformability, though not the mass-radius relation, depends noticeably on which joining method is used.
- **In plain words**: Neutron stars are extremely dense stellar remnants, and computer models of them need a rule for stitching together the outer crust and inner core, where the assumed physics jumps abruptly. This paper tests three different stitching methods and compares the results. It finds that the overall size-versus-mass curve barely changes, but a measure of how easily a star gets squeezed by a companion, called the tidal deformability, shifts by more than 20% for a typical 1.4-solar-mass star depending on the method.
- **Why it matters**: Tidal deformability is tied to gravitational-wave signals from merging neutron stars, so modelling choices that shift it by 20% matter when those signals are used to constrain dense matter. The text does not show how large this effect is relative to the current measurement uncertainties, so its practical weight is not established here.
- **Background needed**: - Neutron star: a collapsed star about 1.4 times the Sun's mass packed into roughly 20 km across.
- Equation of state: the rule relating pressure to density inside the star; it sets its size and structure.
- Crust and core: the outer shell (a lattice of nuclei and electrons) and the dense interior; models often use different physics for each.
- Nonunified equation of state: one built from separate crust and core models that do not join smoothly at the boundary.
- Tidal deformability (Λ): how much a star stretches under another body's gravity; it leaves an imprint on gravitational waves from neutron-star mergers.
- Direct connection: joining the two parts abruptly at the boundary; crossover: blending them over a range of densities; segmented: splitting into pieces with defined transitions. · level: research-level

<details><summary>Original abstract</summary>

We study the impact of crust-core connection procedures on various neutron-star properties, especially on the tidal deformability. We consider three types of connection procedures to treat the discontinuity in a nonunified equation of state around the crust-core transition: (1) the direct connection procedure, (2) the crossover connection procedure, and (3) the segmented method. Our results indicate that the mass-radius relations of neutron stars are almost unaffected by the details of the connection procedure. However, the tidal deformabilities of neutron stars are sensitive to the crust-core connection procedures. The tidal deformability is closely related to gravitational-wave measurements. For a canonical 1.4$M_\odot$ neutron star, uncertainties in the tidal deformability $\Lambda_{1.4}$ from different connection procedures can exceed 20\%. We find that the direct connection procedure yields significantly larger uncertainties in the tidal deformability, while the segmented method and crossover connection procedure provide relatively stable results.

</details>

## Stars and the Sun

### [EWOCS-X: Interstellar extinction and photometric evidence of CO ice in the direction of the supermassive star cluster Westerlund 1](https://arxiv.org/abs/2612.23291)
*V. Cusimano, M. G. Guarcello, V. Almendros-Abad et al.* · `astro-ph.GA` · arXiv:2612.23291v1 · relevance 0.13

- **In one sentence**: JWST/NIRCam narrowband photometry of the supermassive cluster Westerlund 1 maps its line-of-sight extinction, sorts members into A_V populations via Gaussian mixture models, and reports photometric hints of CO ice absorption toward three A_V > 20 mag regions, one linked to a cold molecular cloud.</one_liner>
<parameter name="plain">Astronomers studied a very dense cluster of young stars in our galaxy that is hidden behind dust. Using the James Webb Space Telescope, they measured how much dust lies between us and each star and built a rough 3D picture of the gas and dust along that line of sight. They also found signs that a dark, cold cloud near the cluster may contain frozen carbon monoxide.
- **Why it matters**: Westerlund 1 is one of the most studied massive star clusters, so knowing how much dust hides it matters for estimating its basic properties. The possible frozen carbon monoxide in a cold cloud is a tentative photometric signal, not a direct spectroscopic detection, so it should be treated as a lead rather than a confirmed result.
- **Background needed**: - Westerlund 1: a very massive, young star cluster in the Milky Way's disk, about several thousand light-years away.
- Extinction (A_V): how much starlight is dimmed by dust, measured in magnitudes; higher means more dust in the way.
- Photometry and colour: measuring star brightness through different filters; the difference between two filters (a colour) is used to infer dust amount.
- Narrowband filter: a filter that passes a very narrow slice of infrared wavelengths, used here to look for absorption features.
- CO ice: frozen carbon monoxide on dust grains in cold clouds; it absorbs light at specific infrared wavelengths.
- Gaussian mixture models and the Bayesian information criterion: statistical tools that split data points into groups and pick the most likely number of groups.
- JWST: the James Webb Space Telescope, an infrared observatory.
- EWOCS: the survey program this paper belongs to; this is its tenth paper. · level: research-level

<details><summary>Original abstract</summary>

Westerlund 1 is one of the most studied supermassive star clusters in the Milky Way. Because of its location in the Galactic plane, it suffers from high and patchy extinction, which must be characterized to constrain its fundamental parameters. In this paper, the tenth of the Extended Westerlund 1 and 2 Open Clusters Survey (EWOCS) series, we present JWST/NIRCam narrowband observations of Westerlund 1 to characterize the 3D distribution of the interstellar medium along the line of sight. From the [F150W]-[F200W] color of the stellar content we derived an extinction map, and we used the [F444W]-[F466N] color to search for CO ice absorption. Applying Gaussian mixture models and the Bayesian information criterion to the [F277W]-[F444W] vs. [F150W]-[F200W] color-color diagram, we divided the sources into populations with similar $A_V$ and, from their spatial distributions, reconstructed the stratification of the interstellar medium along the line of sight. The medium appears highly inhomogeneous, with a west-to-east extinction gradient across the field. The extinction of Westerlund 1 is $A_V \simeq 10$ mag, with members spanning $A_V \simeq 9$-12 mag. We identify three regions with $A_V > 20$ mag that also show photometric evidence of CO ice absorption. One of them, covered by JWST/MIRI images, coincides with a dark cloud-like structure consistent with being located in the environment of the cluster. This suggests the presence of a cold molecular cloud with an estimated mass of 5-11 $M_\odot$, for which we find photometric evidence consistent with CO ice absorption in the environment of Westerlund 1.

</details>

### [SBM1 mode of the RPW/Solar Orbiter instrument as a pathfinder of solar wind irregularities in the interplanetary space](https://arxiv.org/abs/2612.24896)
*D. L. Chechotkin, O. V. Dudnik, O. V. Yakovlev* · `astro-ph.SR` · arXiv:2612.24896v1 · relevance 0.13

- **In one sentence**: The paper proposes using SBM1 trigger events recorded by the RPW instrument on Solar Orbiter as markers of compression regions and other irregularities in the solar wind, based on example intervals.
- **In plain words**: The solar wind is a constant stream of charged particles from the Sun, and sudden changes in it can cause space weather effects near Earth. This paper asks whether a specific kind of automatic event flag recorded by the RPW radio and plasma instrument on Solar Orbiter can serve as a marker that the spacecraft is inside a compressed region of this stream. The authors report that several such flags within a window of up to four hours appear to reveal fine-scale structure in large-scale changes in solar wind properties.
- **Why it matters**: Spotting compression regions in the solar wind matters because they drive disturbances toward Earth's magnetosphere, and a low-cost onboard signal could help track them. The text only presents examples, so how general the approach is remains unclear from this abstract alone.
- **Background needed**: - Solar wind: a continuous outflow of plasma (ionized gas) from the Sun, carrying a magnetic field.
- Compression region: a zone where fast and slow solar wind streams collide and the plasma density and field strengthen; a source of space weather disturbances.
- Solar Orbiter: an ESA/NASA spacecraft studying the Sun and inner heliosphere.
- RPW (Radio and Plasma Waves) instrument: measures electric and magnetic waves and plasma; SBM1 is one of its onboard burst or trigger modes that fire on detected wave events.
- Trigger event: an automatic detection that starts recording data at high resolution.
- Space weather: changes in the near-Earth environment caused by solar activity that can affect satellites, power grids and communications. · level: research-level

<details><summary>Original abstract</summary>

Discontinuities and irregularities in large-scale solar wind (SW) structures are one of the main sources of disturbances that are transferred from the Sun to the Earth's magnetosphere and cause various space weather phenomena. The paper analyzes the possibility of using SBM1 trigger events of the RPW instrument of the Solar Orbiter space mission as markers of the presence of compression regions and other irregularities in the SW streams. Using examples, it is shown that multiple SBM1 trigger events over an interval of up to four hours show the fine structure of large-scale variations in the SW parameters, and such trigger events can be used as a marker of the spacecraft location in the compression region.

</details>

## Chemical physics

### [A compact physical representation for learning the Kohn-Sham potential](https://arxiv.org/abs/2612.23659)
*Jialin Li, Zechen Tang, Yang Li et al.* · `cond-mat.mtrl-sci` · arXiv:2612.23659v1 · relevance 0.20

- **In one sentence**: The paper proposes a compact, physics-based representation of the Kohn-Sham potential built on the resolution-of-identity method, and integrates it with the DeepH deep-learning Hamiltonian framework to predict electronic structure across a chemically diverse set of structures.
- **In plain words**: Computer simulations of materials need to work out how electrons are arranged in a solid, which is slow with standard quantum calculations. This work describes a way to store the key electronic information in a much smaller form, cutting the data size by about a factor of 100 with little loss of accuracy. The authors combine this with a machine-learning model to predict electronic behaviour for tens of thousands of structures containing more than 20 elements.
- **Why it matters**: Faster, transferable predictions of electronic structure could make large-scale materials screening cheaper, which is the motivation the authors give for "universal" materials models. The text reports a Hamiltonian mean absolute error of 0.18 meV and state-of-the-art accuracy on its dataset, but it does not say how this compares with other practical tasks, so its wider impact is uncertain.
- **Background needed**: - Electronic structure: how electrons are distributed in a material, which determines its properties.
- Density functional theory (DFT): the standard quantum method for computing this; the Kohn-Sham potential is the effective potential that electrons feel in it.
- Hamiltonian: the matrix encoding the energy of electrons in the system; predicting it lets one derive other properties.
- Resolution-of-identity (RI): a mathematical approximation that expresses complex electron interactions using a smaller set of basis functions.
- Density functional perturbation theory: an extension used to compute how properties respond to small changes, such as atomic displacements.
- Machine learning in materials: models trained on existing calculations to predict results for new structures much faster than running the full calculation.
- Mean absolute error in meV: the average size of prediction error, measured in millielectronvolts, a unit of energy. · level: research-level

<details><summary>Original abstract</summary>

Developing universal materials models is central to AI-driven materials discovery, yet transferable learning of electronic structures across vast chemical and structural spaces remains a major challenge. Here we introduce a compact physical representation of the Kohn-Sham potential based on the resolution-of-identity (RI) method, reducing the data size by two orders of magnitude with negligible loss of accuracy. By integrating this representation with the deep-learning density functional theory Hamiltonian (DeepH) framework, we develop DeepH-RI and demonstrate highly accurate, efficient, and transferable electronic-structure learning for both density functional theory and density functional perturbation theory. Remarkably, DeepH-RI achieves state-of-the-art prediction accuracy on a chemically diverse dataset comprising tens of thousands of structures spanning more than 20 elements, yielding a Hamiltonian mean absolute error of only 0.18 meV. These results highlight the key role of physical representation design in advancing universal materials models.

</details>

### [Kohn-Sham Density Functional Theory on a Grid Is Ordinary Calculus: From Quadrature Weights to Nuclear Forces](https://arxiv.org/abs/2612.24821)
*Shadan Ghassemi Tabrizi* · `physics.chem-ph` · arXiv:2612.24821v1 · relevance 0.18

- **In one sentence**: A tutorial that treats Kohn-Sham density functional theory as ordinary calculus on the finite numbers a program actually computes, deriving the exchange potential, Kohn-Sham matrix, stationarity conditions, and nuclear gradients (including grid-point motion and weight changes) from the computed energy.
- **In plain words**: This tutorial looks at how quantum chemistry software really computes electronic energy: by summing over a finite set of grid points in space rather than by working with abstract functionals. It shows that, once the basis set and grid are fixed, the computed energy is an ordinary function of finitely many numbers, so standard calculus can be used to derive the quantities programs need. It also notes that on a coarse grid, leaving out some grid-related terms can give a gradient closer to the converged answer, even though it is then no longer the exact derivative of the computed energy.
- **Why it matters**: Many chemistry codes compute forces and matrices in ways that are hard to check against the textbook formulas, and this tutorial gives a framework for checking them. It is a pedagogical piece rather than a new result, and the text does not show how widely its recommendations would change practice.
- **Background needed**: - Kohn-Sham density functional theory: a standard method for approximating the electron density and energy of molecules and solids.
- Exchange-correlation energy: the part of the energy that is approximated, computed here by numerical integration on a grid.
- Quadrature (grid) weights: numbers that multiply each grid point's contribution when approximating an integral.
- Basis set: a finite set of mathematical functions used to represent orbitals.
- Stationarity: a point where the energy's derivatives vanish, so small changes do not change the energy to first order.
- Nuclear gradient (force): the derivative of energy with respect to atomic positions, used for geometry optimization and molecular dynamics.
- Cusp: a sharp kink in a function; the text uses a neural-network example to show a close fit can still hide one. · level: research-level

<details><summary>Original abstract</summary>

Kohn-Sham density functional theory is taught in the language of functional calculus, but a program sums the exchange-correlation energy over grid points and builds matrices and nuclear gradients from derivatives of the energy density. This tutorial starts from the program. Once basis set and quadrature rule are fixed, the computed energy is an ordinary function of finitely many numbers. The partial derivative of the local exchange energy with respect to the density at a grid point, divided by the quadrature weight, is the exchange potential. Derivatives of the computed energy give the Kohn-Sham matrix without second derivatives of the density, the Kohn-Sham equations as stationarity conditions, and nuclear gradients that include the moving grid points and changing weights. On a coarse grid, omitting these terms can bring a gradient closer to the converged value, although it is no longer the derivative of the computed energy: differences of energies on one grid test the implementation, refining the grid tests the grid. A small neural network shows how stationarity simplifies parameter derivatives and how a close fit can hide a cusp.

</details>

## Materials science

### [Rethinking the amplified spontaneous emission threshold in semiconductor thin films](https://arxiv.org/abs/2612.24453)
*Georg Merklin, Enzo Jean-Woldemar, Isabelle Hantonne et al.* · `physics.optics` · arXiv:2612.24453v1 · relevance 0.11

- **In one sentence**: The paper argues that measured amplified spontaneous emission (ASE) thresholds in optically pumped organic and other semiconductor thin films are measurement-dependent pseudo-thresholds, and proposes analytical conversions to an intrinsic waveguide-transparency threshold supported by experiments on organic semiconductors and numerical modeling.
- **In plain words**: Researchers building light sources from thin layers of organic or perovskite materials often use a single "ASE threshold" (the pump brightness at which the material starts emitting amplified light) to judge how promising a material is for a laser. This paper shows that the value measured in practice depends on the experimental setup, and can overstate the true threshold by more than tenfold. It proposes a clearer definition and simple formulas to convert measured values into a more reliable, intrinsic number.
- **Why it matters**: Lasing thresholds are a common yardstick for comparing materials, so a measurement that depends on the setup could mislead material development; the paper's conversion method could make such comparisons more consistent. The text does not show how widely these corrections have been adopted, so their practical impact is uncertain.
- **Background needed**: - Amplified spontaneous emission (ASE): light emitted by a material that is amplified as it travels through it, a precursor to laser action.
- Pump: the external light source that excites the material; the threshold is the pump level needed for ASE to appear.
- Thin film waveguide: a flat layer that guides light along its plane; losses reduce how far light can be amplified.
- Transparency threshold: the pump level at which gain exactly balances loss, so net absorption of light stops.
- Stripe excitation: the pump is focused into a narrow strip; its length and width affect the measured threshold.
- Pseudo-threshold: an apparent threshold that reflects the measurement setup rather than the material itself. · level: research-level

<details><summary>Original abstract</summary>

In the race towards electrically driven lasers based on organic semiconductors, hybrid perovskites, or colloidal quantum dots, the Amplified Spontaneous Emission (ASE) threshold is widely used to evaluate the lasing potential and guide material development. However, the lack of a rigorous physical definition limits its reliability as a quantitative figure of merit and may lead to erroneous measurements. Here we combine experiments on organic semiconductors with predictive numerical modeling to establish a framework for defining and determining ASE thresholds in optically pumped thin films excited by a narrow stripe. We show that the experimental ASE onset is a measurement-dependent pseudo-threshold rather than an intrinsic material property and can exceed the true value by more than one order of magnitude. While we identify waveguide transparency as the natural ASE threshold, pseudo-thresholds are governed by the product of stripe length and passive waveguide loss coefficient, while the stripe width only has a minor influence. The pump pulse duration affects transparency in a predictable manner. Finally, we show that measured thresholds can be converted into an intrinsic transparency threshold by simple analytical expressions, enabling ASE thresholds to become a robust metric for benchmarking emerging lasing materials.

</details>

### [Enhancement of exchange interactions and spin-driven polarization at iodine vacancies in monolayer NiI$_2$](https://arxiv.org/abs/2612.24955)
*Ali Ghojavand, Eric Bousquet, Cem Sevik et al.* · `cond-mat.mtrl-sci` · arXiv:2612.24955v1 · relevance 0.09

- **In one sentence**: First-principles and extended spin-Hamiltonian study showing that iodine vacancies in monolayer NiI2 enhance nearest-neighbor exchange (about fifteenfold), activate Dzyaloshinskii–Moriya interactions, and triple the spin-induced polarization locally, with a net polarization increase of 44% as vacancy concentration rises from 0.15% to 1.4%.
- **In plain words**: Some materials can become electrically polarized because their magnetic spins are arranged in a particular pattern, but this effect is usually weak. This paper studies a single-layer form of nickel iodide, a very thin sheet of material, and reports that missing iodine atoms (vacancies) can make the effect stronger. The calculations suggest that the vacancies change how nearby nickel spins interact, which raises the overall electric polarization.
- **Why it matters**: The work proposes that a common imperfection, rather than perfect material, could be used as a dial to tune magnetoelectric behavior in 2D materials. This is a computational prediction from the text alone, so its relevance to real devices is still untested here.
- **Background needed**: - Multiferroic: a material with more than one ordered property, here magnetic order and electric polarization.
- Type-II multiferroic: polarization is produced by a specific magnetic spin pattern, so the two are tightly linked (magnetoelectric coupling).
- Monolayer: a material only one atom-layer thick; 2D materials behave differently from bulk crystals.
- Vacancy: a missing atom in the crystal lattice; these occur naturally in real samples.
- Exchange interaction: the energy term that makes neighboring spins prefer to align or anti-align.
- Dzyaloshinskii–Moriya interaction: a term that tilts neighboring spins relative to each other, which can allow polarization; here it is absent in the perfect lattice.
- First-principles calculation: simulation from basic quantum mechanics, with no fitted experimental inputs.
- Spin Hamiltonian: a simplified energy model describing interactions between spins on a lattice. · level: research-level

<details><summary>Original abstract</summary>

Type-II multiferroics, in which ferroelectricity is driven by spin order, offer intrinsically strong magnetoelectric coupling but suffer from a weak electric polarization. Using monolayer NiI$_2$ as a model system, we show that native iodine vacancies can overcome this limitation. Combining first-principles calculations with an extended spin Hamiltonian, we find that an iodine vacancy pulls Ni $e_g$ states into the band gap, boosting the neighboring exchange fifteenfold and switching on Dzyaloshinskii--Moriya interactions forbidden in the pristine lattice. This local reconstruction triples the spin-induced polarization at the vacancy. Remarkably, this atomic-scale amplification persists at the macroscopic scale, where raising the vacancy concentration from 0.15\% to 1.4\% enhances the net polarization by 44\%, establishing the vacancy density as a control parameter for engineering 2D multiferroics.

</details>

## Soft matter and polymers

### [Symmetry breaking and directed motion of vesicle-based modular microswimmers](https://arxiv.org/abs/2612.24461)
*Niklas Glatthorn, Selcan Karaz, Robin Bebon et al.* · `cond-mat.soft` · arXiv:2612.24461v1 · relevance 0.11

- **In one sentence**: A schematic model shows that giant unilamellar vesicles (GUVs) paired with passive microparticles under an electric field can self-propel via non-reciprocal hydrodynamic forces from asymmetric planar electrohydrodynamic flows, with steric interactions included.
- **In plain words**: Researchers building tiny robots have found that soft, cell-like bubbles (vesicles) and small beads can join together under an electric field and swim on their own. This paper tries to explain why they move in a set direction, since the mechanism was not yet clear from experiments. The authors use a simplified model and report that the swimming can arise from uneven fluid flows around the joined pair that push on each part differently.
- **Why it matters**: It offers a theoretical account of self-propulsion in soft, deformable microrobots, which is hard to get from experiments alone. It may also inform the design of reconfigurable, cell-like microrobots and the broader study of non-reciprocal interactions in active matter, though the text does not show how far these ideas extend beyond this model.
- **Background needed**: - Giant unilamellar vesicles (GUVs): cell-sized spheres made of a single fatty (lipid) membrane, used as simple models of cells.
- Microparticles: tiny passive beads that do not move on their own.
- Electrohydrodynamic flow: fluid motion induced when an electric field acts on charges in a liquid.
- Steric interaction: a physical push-back when two objects would otherwise overlap.
- Non-reciprocal interaction: A pushes B differently than B pushes A, which can produce net motion for a pair.
- Symmetry breaking: a shift from a balanced, symmetric arrangement to a one-directional state.
- Schematic model: a deliberately simplified description meant to capture key physics rather than exact details. · level: research-level

<details><summary>Original abstract</summary>

Giant unilamellar vesicles (GUVs) constitute a promising platform for microrobotic applications, yet achieving autonomous motility of these highly deformable compartments remains challenging. Recent experiments [Adv. Mater. 38, e12036 (2026)] demonstrate that under applied electric fields, GUVs and passive microparticles can self-assemble into self-propelling modular microswimmers. Nevertheless, the physical mechanisms driving this emergent directed motion remain theoretically elusive. Here, we study a schematic model combining planar electrohydrodynamic flows with direct steric interactions to model these GUV--microparticle assemblies. We demonstrate that self-propulsion can emerge through non-reciprocal hydrodynamic forces arising from asymmetric field-induced flows around the composite structure. Our results offer a framework for exploiting non-reciprocal interactions in soft active matter and informing the design of reconfigurable, cell-like microrobots.

</details>

### [Topology-Aware Neural Graph Operator (TANGO): Learning the topology-mechanics map of disordered polymer networks](https://arxiv.org/abs/2612.23253)
*Arman Moussavi, Ahmet Burak Yildirim, Sinan Keten* · `cond-mat.soft` · arXiv:2612.23253v1 · relevance 0.09

- **In one sentence**: TANGO is a graph-based neural operator that takes the undeformed connectivity of an end-linked polymer network plus a strain value and predicts the resulting stress, trained on coarse-grained mechanical simulations, with uncertainty estimates and use in inverse design.
- **In plain words**: Rubbery polymer materials are made of long molecular chains tied together at crosslinks, and how those ties are arranged largely decides how the material stretches and breaks. Simulating that arrangement in detail is expensive, so the authors trained a machine-learning model on such simulations to predict the stress response of a network's starting layout under stretching. The text reports that the model covers stiffness, stiffening under strain, and fracture, screens 20,000 layouts far faster than simulation, and can be run in reverse to find structures whose simulated response matches a target curve.
- **Why it matters**: Relating molecular layout to mechanical behaviour is a central problem for designing tougher or more elastic polymers, and a fast surrogate that flags when it is unreliable could make large design searches practical. The text does not show experimental validation, so its value for real materials is still to be tested.
- **Background needed**: - Polymer network: many long chains joined at crosslink points; "end-linked" means chain ends are tied to junctions.
- Entanglements: chains that pass through one another and act like temporary ties.
- Constitutive response: the stress-strain relationship that describes how a material deforms.
- Strain hardening: a material becoming stiffer as it is stretched further.
- Coarse-grained simulation: a simplified molecular model that trades detail for speed.
- Graph neural network / neural operator: a machine-learning model that works on nodes and connections, learning a mapping from one function or structure to another.
- Predictive uncertainty: the model's estimate of how confident it is in a prediction.
- Inverse design: searching for a structure that produces a desired property. · level: research-level

<details><summary>Original abstract</summary>

The disordered molecular connectivity of crosslinks and entanglements governs polymer network mechanics, making their topology-to-constitutive-response relationship difficult to model and exploit for design. Molecular simulation can resolve this relationship but remains costly for design-scale exploration. Machine-learning models typically compress network structure into averaged variables or predict individual properties. We introduce TANGO, a topology-aware neural graph operator that learns from coarse-grained end-linked polymer mechanical deformation simulations to map an undeformed topology, conditioned on strain, to its stress response. TANGO captures elasticity, strain hardening, and fracture in a single forward pass with predictive uncertainty. Its learned representation organizes networks by constraint density and connectivity, revealing when structural novelty limits reliability. TANGO evaluates 20,000 topologies at over seven orders of magnitude lower cost than simulation. Most importantly, TANGO enables inverse design from mechanics to molecular structure, identifying networks whose independently simulated responses reproduce target curves.

</details>

## AI for chemistry and materials

### [Local path spectral learning for protein-ligand binding affinity prediction](https://arxiv.org/abs/2612.24693)
*Hongsong Feng, Jian Liu* · `q-bio.BM` · arXiv:2612.24693v1 · relevance 0.33

- **In one sentence**: The paper introduces persistent local path Laplacian (PLPL) descriptors, built from directed molecular graphs at multiple distance thresholds, and feeds them to machine learning models to predict protein-ligand binding affinity on six benchmark datasets.
- **In plain words**: The paper is about estimating how tightly a small drug-like molecule (a ligand) binds to a target protein, a key step in finding new drugs. The authors describe a new mathematical way to turn the 3D arrangement of atoms in the protein-ligand complex into numerical features, then use standard machine learning to predict binding strength. They report that it performs competitively with or better than existing methods on six public benchmark datasets.
- **Why it matters**: Better ways to predict binding strength could make computer-aided drug screening cheaper and faster, so the approach is worth watching. The text reports benchmark performance only, so it does not show whether gains would carry over to real drug projects.
- **Background needed**: - Binding affinity: how strongly a drug molecule (ligand) sticks to a protein, often reported as a measured strength value.
- Structure-based drug discovery: using 3D structures of proteins and molecules to guide drug design.
- Molecular representation: converting atoms and bonds into numbers a machine learning model can use.
- Graph: a set of nodes (atoms) connected by edges (bonds or nearby contacts); "directed" means edges have a direction.
- Laplacian (spectral) methods: a family of techniques that summarize a graph's shape through the eigenvalues of a matrix; "persistent" means tracking these summaries across a range of distance cutoffs.
- Benchmark datasets: standard public collections (PDBbind versions, LBA, CSAR) used to compare methods fairly. · level: research-level
- Matched keywords: molecular, drug discovery, protein

<details><summary>Original abstract</summary>

Developing informative molecular representations of protein--ligand interactions is essential for accurate binding affinity prediction and remains a challenging problem in structure-based drug discovery. In this work, we develop a mathematical framework, termed the persistent local path Laplacian (PLPL), that constructs local path complexes from directed molecular graphs across multiple distance thresholds, allowing localized and directional structural relationships to be characterized through spectral information. The resulting multiscale descriptors encode structural and chemical characteristics of protein--ligand interactions and are integrated with machine learning algorithms for binding affinity prediction. We systematically evaluate PLPL on six benchmark datasets, including PDBbind-v2007, PDBbind-v2013, PDBbind-v2016, LBA30, LBA60, and CSAR-NRC-HiQ, where it achieves strong predictive performance that is competitive with or superior to existing approaches, demonstrating the effectiveness of local path spectral representations for protein--ligand binding affinity prediction and highlighting their potential for broader applications in structure-based molecular learning.

</details>

### [FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces](https://arxiv.org/abs/2612.23832)
*Taiping Hu, Runze Liu, Li Fu et al.* · `cond-mat.mtrl-sci` · arXiv:2612.23832v1 · relevance 0.26

- **In one sentence**: FACTO-ACKS2 is a machine learning interatomic potential that couples a local equivariant model with a self-consistent, charge-density-informed long-range electrostatics module, trained on reciprocal-space charge densities, energies and forces to simulate reactive lithium-ion battery electrode-electrolyte interfaces.
- **In plain words**: Batteries work through chemical reactions at the boundary between the metal or carbon electrode and the liquid electrolyte, and that boundary is hard to simulate on a computer with both accuracy and speed. This paper presents a machine learning model that learns how electric charge is spread through these interfaces, so it can track charge transfer during reactions. The authors report that it is accurate for the electrolyte mixtures they trained on and also works, in their tests, on longer simulations, larger systems, and some solvent and additive molecules it never saw in training.
- **Why it matters**: Solid-electrolyte interfaces strongly affect battery life and safety, so a faster yet first-principles-like simulation tool could help screen electrolytes. The text does not show experimental validation or direct battery performance results, so the practical impact remains to be seen.
- **Background needed**: - Interatomic potential: a fast learned formula that predicts forces between atoms, standing in for expensive quantum calculations.
- Machine learning potential (MLIP): such a formula fitted to quantum-chemistry data.
- Solid-electrolyte interphase (SEI): a thin layer that forms on battery electrodes from electrolyte breakdown; it controls battery stability.
- Charge density: how electrons are spread through space; the paper trains against this rather than against arbitrary per-atom charge labels.
- Long-range electrostatics: electric forces that act over distances beyond a model's local neighborhood, important when charge moves across an interface.
- Density functional theory (DFT): the standard quantum-mechanical method used to generate training labels.
- Equivariance: a model design that respects rotations of the system in a consistent way. · level: research-level
- Matched keywords: interatomic potential

<details><summary>Original abstract</summary>

Machine learning interatomic potentials (MLIPs) have substantially advanced atomistic simulations of bulk materials, yet their application to lithium-ion battery solid-electrolyte interfaces (SEIs) remains challenging. Electrochemical reactions involve charge transfer, interfacial polarization, and variable ionic charge states, thus demanding an explicitly long-range electrostatic interaction formulation, whereas existing electrostatic MLIPs rely either on arbitrary partial-charge partitioning or on latent charges without self-consistent charge equilibration. Here we introduce FACTO-ACKS2, a charge-density-informed framework that couples a local equivariant FACTO model with our proposed core-valence Atom-Condensed Kohn-Sham DFT Approximated to Second Order (ACKS2) nonlocal self-consistent electrostatic module. The framework is trained end-to-end against smeared reciprocal-space charge densities together with total energies and atomic forces, without requiring partition-derived atomic charge labels. We further construct a dataset containing more than 124 thousand interfacial configurations for metallic Li, lithiated graphite, and lithiated silicon anodes, paired with electrolyte formulations covering 3 common lithium salts, 20 primary electrolyte solvents, and 20 additives. Extensive evaluations demonstrate that FACTO-ACKS2 not only achieves high accuracy within explored formulation spaces, but also generalizes robustly across long-timescale reactive trajectories, large-size interfacial systems, and even solvent and additive molecules unseen in our training set. Overall, by integrating reciprocal-space charge density, energy, and force supervision, FACTO-ACKS2 enables predictive, first-principles-accurate simulations of complex electrochemical interfaces while maintaining explicit electronic fidelity.

</details>

## Biochemistry

### [Chain Length-Dependent Atypical Kinetics in the CYP4F-Catalyzed ω-Oxidation of Benzalkonium Chlorides](https://www.biorxiv.org/content/10.64898/2026.12.12.773620v1)
*Zhu, L.; Seguin, R. P.; Lang, D. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.12.773620 v1 · relevance 0.07

- **In one sentence**: In vitro study of how the human liver enzymes CYP4F2 and CYP4F11 metabolize C12, C14 and C16 benzalkonium chlorides, showing atypical high-concentration rate suppression that human serum albumin relieves and that the BACs inhibit CYP1A2 and CYP3A4 non-competitively.
- **In plain words**: Benzalkonium chlorides are common disinfectant compounds that people are routinely exposed to, and the body clears them through liver enzymes. This study measured how fast liver preparations and two purified human enzymes (CYP4F2 and CYP4F11) break down three versions of these compounds with different chain lengths. The researchers found that at high concentrations the breakdown slowed in an unusual way, that adding human serum albumin (a blood protein) made the behavior look normal again, and that the compounds also interfere with other liver enzymes.
- **Why it matters**: Understanding how the body clears widely used antimicrobials matters for exposure and safety assessment, and the text suggests that protein binding in blood should be considered when predicting clearance. The text does not establish the clinical or health implications, and the authors state that the mechanism of the interference remains unresolved.
- **Background needed**: - Benzalkonium chlorides (BACs): quaternary ammonium disinfectants found in many everyday products; their chain length (C12, C14, C16) refers to the length of a carbon tail.
- Cytochrome P450 (CYP) enzymes: liver enzymes that chemically modify drugs and chemicals so the body can clear them. CYP4F2 and CYP4F11 add oxygen at the end of fatty-chain-like molecules (omega-oxidation).
- Human liver microsomes (HLM): prepared fragments of liver cells containing these enzymes, used for lab testing; recombinant CYPs are enzymes produced in the lab.
- Michaelis-Menten kinetics: the standard textbook pattern in which reaction speed rises with substrate amount and levels off. Substrate inhibition is when speed falls at high amounts, which is the atypical pattern described here.
- Non-competitive inhibition: a slowing effect where a molecule blocks enzyme activity without competing for the same binding site.
- Human serum albumin (HSA): the most abundant blood protein, which can bind small molecules and reduce their free concentration. · level: research-level

<details><summary>Original abstract</summary>

Benzalkonium chlorides (BACs) are widely used antimicrobials with everyday human exposure. While it is established that BACs are cleared by cytochrome P450 (CYP)-mediated {omega}-/({omega}-1)-hydroxylation, the kinetics of their metabolism by CYPs remain poorly characterized. This study investigated the metabolism of C12, C14, and C16 alkyl chain-length BACs utilizing human liver microsomes (HLM) and recombinant CYP (rCYP) enzymes rCYP4F2 and rCYP4F11, in the presence and absence of human serum albumin (HSA). We demonstrate that BACs exhibit decreased reaction velocity at high substrate concentrations in both HLM and rCYP systems that mimic atypical substrate inhibition kinetics yet appear kinetically distinct. Interestingly, adding HSA to the incubations mitigated this inhibition and restored classical Michaelis-Menten kinetics. We found that rCYP4F11 is the higher-efficiency enzyme for metabolizing shorter-chain BACs, whereas rCYP4F2 plays a more important role in metabolizing longer-chain BACs. While rCYP4F11 exhibited higher in vitro intrinsic clearance for all three BACs, physiological protein abundance suggests that CYP4F2 and CYP4F11 isoforms cooperatively metabolize the longer-chain substrates (C14, C16). Finally, we explored the mechanism by which BACs produce kinetic plots that resemble, yet are distinct from, substrate inhibition kinetics. We demonstrate that BACs inhibit non-BAC-metabolizing CYP1A2 and 3A4 through a non-competitive mechanism. Such non-competitive inhibition could explain apparent substrate inhibition kinetics and may reflect a broader ability of BACs to interfere with CYP catalysis, although the mechanism remains to be elucidated. Together, these findings reveal a complex, non-classical inhibitory mechanism and highlight the importance of physiological protein in predicting BAC clearance.

</details>

### [Structural basis of R-loop mediated cGAS-STING immune surveillance](https://www.biorxiv.org/content/10.64898/2026.12.12.773604v1)
*Liu, X.; Joseph, J.-A.; Furney, A. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.12.773604 v1 · relevance 0.07

- **In one sentence**: Structural study of how the innate immune sensor cGAS recognizes DNA-RNA hybrids (R-loop products) through four distinct binding sites, and how this differs from its recognition of double-stranded DNA.
- **In plain words**: The immune system uses a sensor protein called cGAS to detect stray genetic material that should not be in the wrong place, which can trigger inflammation. This paper looks at a specific kind of stray material, a hybrid made of one DNA strand paired with one RNA strand, that forms when genetic processes go wrong. The authors determined the three-dimensional structure of cGAS bound to such a hybrid and found that it grips the hybrid at four sites, several overlapping with where it grips ordinary double-stranded DNA.
- **Why it matters**: The text suggests that cGAS can be switched on by DNA-RNA hybrids through a route partly separate from its usual DNA route, and that some substitutions can block hybrid-triggered activation while leaving DNA sensing intact. This may matter for understanding immune responses linked to R-loop dysregulation and tumor-associated cGAS mutations, but the text does not establish clinical implications, so the connection is a possibility rather than a demonstrated outcome.
- **Background needed**: - cGAS (cyclic GMP-AMP synthase) is an immune sensor that detects abnormal DNA in the cell and produces a signaling molecule that activates STING, a second immune protein.
- Double-stranded DNA (dsDNA) is the usual trigger; DNA-RNA hybrids are a different double helix with one DNA and one RNA strand.
- R-loops are structures where RNA pairs with DNA, forming a hybrid; dysregulation of them can leave hybrids in the cell.
- A-form and B-form are two shapes of double helix; B-form is the typical DNA shape and A-form is the more compact shape that RNA-containing hybrids often adopt.
- "Structure" here means atomic-level three-dimensional arrangement, usually determined by crystallography or cryo-electron microscopy.
- "In vitro" means in a test tube; "in cellulo" means in living cells. · level: research-level

<details><summary>Original abstract</summary>

The cGAS-STING-dependent immune response is activated by dsDNA or DNA-RNA hybrids, with the latter produced by R-loop dysregulation. To understand how heteroduplexes stimulate cGAS, we determined its structure bound to a DNA-RNA hybrid revealing that four distinct sites on cGAS engage hybrids for activation. Three of these sites overlap with the dsDNA-binding interface but are non-identical, with residues contacting either dsDNA or heteroduplexes or both. The fourth site is uniquely required for DNA-RNA hybrid sensing with tumor-associated mutations reducing cGAS stimulation, thus increased multivalent interactions expands cGAS specificity. cGAS binds the heteroduplex in the A-form geometry with a distinct trajectory relative to B-form dsDNA to avoid steric exclusion. DNA-RNA hybrid recognition induces conformational changes in cGAS enzymatic core distinct from those triggered by dsDNA binding, driving different stimulatory inputs. Structure-guided substitutions selectively abolished cGAS activation by DNA-RNA hybrids in vitro and in cellulo. Such separation between cGAS dual functionality highlights a strategy broadly applicable to promiscuous nucleic acid binders.

</details>

## Pharmacology and drug discovery

### [Intratumoral microdialysis sampling of abemaciclib in young adults with high-grade glioma](https://www.biorxiv.org/content/10.64898/2026.12.12.773561v1)
*Fagan, M.; Derise, J.; Heiss, J. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.12.773561 v1 · relevance 0.04

- **In one sentence**: A small clinical study (four young adults) measuring how well the CDK4/6 inhibitor abemaciclib reaches brain tumor tissue in high-grade gliomas, using intratumoral microdialysis sampling.
- **In plain words**: Brain tumors are hard to treat partly because many drugs struggle to get past the blood-brain barrier and into the tumor. In this small study, four young patients with aggressive brain tumors took the cancer drug abemaciclib for about four and a half days, then had tumor samples taken and a thin sampling tube placed in the tumor. The researchers found the drug did reach tumor tissue, including in tumors near the midline of the brain, and that the procedure was tolerated without serious surgery- or drug-related side effects above grade 3.
- **Why it matters**: It gives direct, in-tumor measurements of drug levels in patients, which is hard to get and is relevant to whether abemaciclib could be used for brain tumors such as diffuse midline glioma. With only four patients and no comparison group, the findings are preliminary and should not be read as proof of benefit.
- **Background needed**: - Gliomas are tumors that arise from the brain's supporting (glial) cells; high-grade ones grow aggressively.
- Diffuse midline glioma is a rare, usually fatal tumor in the central brain, often in children and young adults.
- Abemaciclib is an approved drug that blocks CDK4/6, enzymes that drive cell division.
- The blood-brain barrier limits which drugs enter brain tissue.
- Microdialysis places a thin probe in tissue to collect small amounts of unbound drug from the fluid around cells.
- Kp,uu is a ratio comparing unbound drug in brain with unbound drug in blood; values near 1 suggest free movement across the barrier.
- nM (nanomolar) is a very small concentration unit; LC-MS/MS is a lab method for measuring drug amounts.
- Temozolomide is a standard chemotherapy pill used in glioma treatment. · level: research-level

<details><summary>Original abstract</summary>

Background. Abemaciclib is an FDA-approved cyclin-dependent kinase 4/6 inhibitor that impairs tumor growth, including malignant gliomas. The aim of this study was to evaluate tumor abemaciclib concentrations in adult-type diffuse gliomas and pediatric-type diffuse high-grade gliomas and link these findings to opportunities of future use. Methods. Patients with progressive gliomas, including diffuse midline glioma (DMGs) were deemed eligible for participation. After 4.5 days of abemaciclib, patients underwent surgical resection or biopsy then microdialysis catheter placement. Abemaciclib levels in plasma, brain tissue and dialysate were measured by LC-MS/MS. Findings of intratumoral abemaciclib concentrations >10 nM warranted abemaciclib (daily) restart with temozolomide (daily x 5 days) in 28-day cycles. Results. Between October 2022 and January 2026, four patients, mean age 27 years (range 22-35), were enrolled in the study; including two with disease involving the midline. Grade 3 lymphopenia and anemia were noted. No patients experienced drug or surgery attributed > grade 3 adverse events. The brain tissue total and unbound concentrations ranged between 286.0-3387.8 and 10.6-38.3 nM, respectively; with a unbound drug brain-to-plasma partition ratio (Kp,uu) range of 1.17-4.96. We also found that brain dialysate AUCs ranged from 347.29-866.0 hr*nM, resulting in Kp,uu ranges of 0.25-1.61. Three participants met criteria for maintenance abemaciclib/temozolomide. The average duration of maintenance therapy was 5 cycles (range 3-7 cycles). Conclusion. Intratumoral microdialysis sampling of gliomas was safe and feasible. Abemaciclib penetrated both cortical and midline regions. Future diffuse midline glioma studies would benefit from intratumoral pharmacology sampling, to better understand treatment disease response.

</details>

## Computational and systems biology

### [An Evolutionary Algorithm for the Discovery and Refinement of Gene Regulatory Networks](https://www.biorxiv.org/content/10.64898/2026.12.13.773678v1)
*Sauro, H. M.; Singh, K.* · `systems biology` · bioRxiv doi:10.64898/2026.12.13.773678 v1 · relevance 0.23

- **In one sentence**: A two-stage evolutionary search that generates candidate gene regulatory networks from protein time-series targets, tests several logic-gate rate-law sets on an oscillator objective, and then prunes evolved networks by penalizing size.
- **In plain words**: Genes switch one another on and off, and the map of these switches is called a gene regulatory network. This paper describes a computer method that tries to work out such a map from how protein levels change over time, by evolving many random candidate maps and keeping the ones that best match the target pattern. It then trims the best maps to make them smaller while still matching the pattern.
- **Why it matters**: Reconstructing these networks from time-course measurements is a long-standing goal in systems biology, so a tool that can produce and simplify candidate networks is of practical interest. The text reports specific results (for example, a 33.3% median drop in edge count and 92% of models being sustained oscillators), but it does not compare these against other methods, so its standing relative to existing approaches is unclear.
- **Background needed**: - Gene regulatory network: a diagram of which genes or proteins influence which others, with edges as the influences.
- Time-series expression data: measurements of protein or gene activity taken repeatedly over time.
- Evolutionary algorithm: a search method that mimics natural selection by mutating candidates and keeping the fittest.
- Fitness function: a score for how well a candidate matches the target behavior.
- Kinetic parameters and rate laws: numbers and formulas describing how fast reactions proceed and how inputs combine (here, logic-gate style rules such as AND, OR, NOR).
- Oscillator: a system whose outputs rise and fall repeatedly over time, like a biological clock.
- Jacobian analysis: a mathematical check of whether a system's behavior is stable and self-sustaining.
- Edge count: the number of regulatory links in a network, used as a measure of its size. · level: research-level

<details><summary>Original abstract</summary>

Gene regulatory networks (GRNs) are capable of illustrating the specific regulatory interactions between genes, which help showcase how certain genes work together to output specific functions in differentiated cells. Being able to produce such gene regulatory networks, based on time-series expression data, therefore remains a priority in systems biology. To address this, we developed a two-stage evolutionary algorithm. First, the algorithm produces random GRNs and searches through kinetic parameters and logic gate-based rate laws to evolve towards a given protein concentration time series. The second stage then refines successful networks separately, chosen to allow for a diverse set of successful GRNs. It does so by penalizing the fitness function in terms of network size. We tested seven sets of logic gates - single-gated activation, single-gated inhibition, OR, AND, NOR, NAND, XOR, and EQ - on an oscillator objective function. Single-input rate laws showed a 58.5% rate of making successful oscillators, compared to 20.5% when using all logic gates. For the refinement algorithm, the median edge count decreased by 33.3% when compared to the original network (n=291). Using Jacobian analysis, 92% of models were sustained oscillators (n=150). The search also showcases a near threefold increase in speed as CPU workers approached 6 cores. These results show that regulatory functions during search affect network curation, and refinement can reduce network size notably while remaining the prescribed trajectory.

</details>

### [Evidential Graph Neural Networks for Explainable and Uncertainty-Aware Thermostability Prediction](https://www.biorxiv.org/content/10.64898/2026.12.09.771351v1)
*Sjoeberg, D.; Koenekoop, L.; Aqvist, J. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.09.771351 v1 · relevance 0.09

- **In one sentence**: GUESSER is an evidential graph neural network that predicts how single and double mutations change protein thermostability, reporting per-prediction uncertainty and physics-based attributions from local structural descriptors.
- **In plain words**: The paper concerns predicting whether changing one or two amino acids in a protein makes it more or less heat-stable, which matters for designing enzymes and drugs and for interpreting genetic variants. The authors built a model that not only gives a predicted stability change but also states how confident it is, and that points to the physical interactions behind its predictions. The text reports that it approaches the accuracy of stronger pretrained models for single mutations and matches them on double mutations in the MegaScale benchmark, and that its uncertainty helps flag unreliable predictions.
- **Why it matters**: Many stability predictors give a number without saying how sure they are or why, which limits their use in engineering decisions; this work tries to make both confidence and reasoning visible. Its relevance to practical protein design is plausible, but the text alone does not show how it performs on real experimental projects.
- **Background needed**: - Protein thermostability: how resistant a protein is to unfolding under heat; measured as a stability change (ΔΔG) when a mutation is introduced.
- Single vs. double mutants: variants with one or two amino acid substitutions; epistasis means the effect of two changes is not simply additive.
- Graph neural network: a machine-learning model that operates on a network of residues or atoms connected by their spatial neighbourhood.
- Evidential learning: a method where the model outputs a distribution over its own uncertainty, separating confidence from the prediction itself.
- Pretrained embeddings: numerical representations learned from large datasets beforehand, used as inputs to downstream predictors.
- Attribution: methods that estimate how much each input feature contributed to an output. · level: research-level

<details><summary>Original abstract</summary>

Predicting how mutations change protein stability is central to protein engineering and variant interpretation. Recent deep-learning predictors achieve high accuracy using pretrained embeddings, yet most neither quantify confidence nor explain which physical interactions drive predictions. We present GUESSER, an evidential graph neural network predicting stability changes and uncertainty for single and double mutations from explicit physicochemical and energetic descriptors of local protein structure. Across benchmarks, GUESSER approaches pretrained single-mutant predictors while matching double-mutant accuracy on MegaScale and capturing close-contact epistasis. For single mutations, uncertainty ranks errors, cuts false positives when selecting neutral or stabilizing variants, and maps error-prone positions onto 3D structure; across single and double mutations, protein-averaged uncertainty flags poorly ranked targets. Attributing both predictions and uncertainty reveals burial-dependent rules for hydrophobicity, cavity formation, and charge burial, with lower confidence where these rules are less decisive. Predictive confidence and physical attribution make stability predictions and their limits interpretable.

</details>

## Neuroscience

### [Substantia nigra dopamine reshapes inhibition in the amygdala to allow fear extinction plasticity and learning](https://www.biorxiv.org/content/10.64898/2026.12.14.773828v1)
*Patel, S. D.; Rafiei, N.; Wang, R. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.14.773828 v1 · relevance 0.09

- **In one sentence**: In rats, dopamine from the substantia nigra acts through D1 receptors to reduce local GABAergic inhibition in the ITCav cell cluster of the amygdala, a disinhibition that appears to permit synaptic strengthening during fear extinction.
- **In plain words**: Fear extinction is the process by which an animal learns that a previously threatening cue no longer predicts harm, and it is a model for how some anxiety treatments might work. This study traces a pathway from a midbrain dopamine source (the substantia nigra) to a group of inhibitory cells in the amygdala, and reports that dopamine quiets those inhibitory signals. Blocking this pathway during the moments when the expected shock was withheld weakened the connections that normally strengthen during extinction and impaired later recall of the extinction learning.
- **Why it matters**: It offers a specific circuit-level account of how dopamine could support updating of threat memories, which may bear on research into anxiety and on why the drug MDMA is reported to enhance extinction. The text does not show whether the same mechanism operates in humans, so the link to clinical use remains a hypothesis.
- **Background needed**: - Fear extinction: repeated presentation of a cue without the expected shock weakens the learned fear response; it is studied as a model for exposure-based therapy.
- Amygdala: a brain region central to emotional learning; the basolateral amygdala (BLA) sends signals to the ITCav, a cluster of inhibitory cells that gate fear output.
- GABAergic inhibition: signalling by GABA, the brain's main calming (inhibitory) chemical messenger.
- Dopamine and D1 receptors: dopamine is a signalling chemical linked to reward and learning; D1 receptors are one of its receptor types.
- Synaptic potentiation: a lasting strengthening of connections between neurons, thought to underlie learning.
- Optogenetics: using light to switch specific neurons or their connections on or off in experimental animals.
- MDMA: a drug that raises dopamine and other signals; here it was tested for effects on dopamine in the ITCav. · level: research-level

<details><summary>Original abstract</summary>

Fear extinction updates threat memories, but how dopamine enables this process remains unclear. Here we identify a substantia nigra-amygdala pathway that supports extinction learning in rats. Combining synaptic physiology, pharmacology, optogenetics and dopamine imaging, we show that endogenous dopamine acts through D1 receptors to reshape the local environment synaptic environment. Dopamine reduces the amplitude and duration of local GABAergic inhibition in the anteroventral intercalated cell cluster (ITCav), without directly hyperpolarizing neurons, potentially creating a permissive environment for synaptic strengthening. Inhibiting nigral terminals during shock omission prevented extinction-associated potentiation of basolateral amygdala-ITCav synapses and impaired extinction learning and subsequent recall. MDMA increased the magnitude and duration of nigral dopamine signals in the ITCav, suggesting a potential substrate for its extinction-enhancing effects. These findings establish nigral input as a regulator of extinction-related amygdala plasticity and support a model in which dopamine-mediated disinhibition enables the updating of threat memories.

</details>

### [Strong Optogenetic Activation of Macaque V1 is Inefficiently Converted into Perceptual Detection](https://www.biorxiv.org/content/10.64898/2026.12.15.774211v1)
*Falkowska-Kisiel, M.; Liza, K.; Cadena-Valencia, J. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.15.774211 v1 · relevance 0.08

- **In one sentence**: Two macaques trained in a yes/no detection task showed that strong optogenetic activation of primary visual cortex (V1) was detected near chance, despite short-latency laminar responses matching or exceeding visual responses, because its population trajectory differed from the visual one.
- **In plain words**: Researchers wanted to know whether switching on brain cells with light in the part of the brain that handles early vision can create a visual experience, which matters for possible vision-restoring implants. Two monkeys were taught to say whether they detected a stimulus, and the team compared visual, electrical, and light-based stimulation. Electrical and visual stimulation were reliably noticed, but light-driven activity was hard for the monkeys to detect even though it was strong in the recordings.
- **Why it matters**: The text suggests that the pattern of activity over time matters more than how strong the activity is, which is a useful constraint for designing prosthetic stimulation. The text does not show how far this generalizes beyond these two animals and this task, so its wider implications remain uncertain.
- **Background needed**: - V1 is the primary visual cortex, the first cortical stage that processes sight.
- Optogenetics uses genetically added light-sensitive proteins to switch neurons on or off with light.
- Laminar recording measures activity across the layers of cortex, from the surface down.
- Detection task: the animal reports yes or no whether it sensed a stimulus; "near chance" means it performed no better than guessing.
- Multi-unit activity is the combined firing of several nearby neurons.
- Population trajectory: the path that the joint activity of many neurons traces over time.
- Vision prostheses aim to restore sight by stimulating visual cortex directly. · level: research-level

<details><summary>Original abstract</summary>

Optogenetic stimulation of primary visual cortex (V1) could restore vision, yet how optogenetically evoked activity becomes perception is unknown. We trained two macaques to report visual, electrical or optogenetic V1 stimulation in a yes/no detection task, recording laminar activity during visual and optogenetic trials. Visual and electrical stimulation were reliably detected and scaled with contrast and current, whereas optogenetic sensitivity stayed near chance despite short-latency multi-unit responses that matched or exceeded visual responses in all layers of V1. Whereas visually evoked neural activity differed between detected and missed trials carrying choice-related signals, this was not the case for optogenetically evoked V1 activity. Optogenetic responses lacked the visual laminar onset sequence and followed a different population trajectory, and detection improved as that trajectory approached the visual one. Strong V1 activation can therefore be read out inefficiently, suggesting that reproducing visual population dynamics may matter more for prosthetic stimulation than activation strength.

</details>

## Genetics and genomics

### [Genome-wide association study of compositional data: error rate control and pleiotropic variant detection](https://www.biorxiv.org/content/10.64898/2026.12.15.773884v1)
*Pawula, C.; Sansonnet, L.; Segura, V. et al.* · `genetics` · bioRxiv doi:10.64898/2026.12.15.773884 v1 · relevance 0.15

- **In one sentence**: A simulation and real-data evaluation of ten GWAS pipelines that combine log-ratio transforms of compositional traits (such as seed fatty acid profiles) with single-trait, meta-analysis, or multi-trait models, focusing on false discovery rate and detection of pleiotropic variants.
- **In plain words**: Many biological measurements are shares of a whole, like the fraction of each fatty acid in a seed's oil, and those shares must add up to 100 percent. This paper asks whether the common practice of testing each share separately for genetic links gives misleading results, and whether statistical methods designed for such shares do better. Using simulated traits in plant genotypes, the authors found that the usual one-trait-at-a-time approach produced too many false positives, while certain transformed and combined-analysis pipelines reduced this, though they needed strict correction for multiple testing.
- **Why it matters**: Genetic studies of plant and animal composition traits are common, so a clearer recommended workflow could change how many reported gene associations are interpreted. The text reports the recommended pipeline is publicly available, but it does not show how it performs beyond the Arabidopsis and grapevine examples tested here.
- **Background needed**: - GWAS (genome-wide association study): scans the genome for DNA variants statistically linked to a trait.
- Compositional data: measurements that are parts of a whole, such as percentages that sum to 100; they are constrained, so treating each part independently can distort results.
- Log-ratio transformation: a mathematical rescaling that removes the sum-to-100 constraint so standard statistics can be applied.
- False discovery rate (FDR): the share of reported findings that are expected to be false positives.
- Pleiotropy: a single genetic variant affecting several traits at once.
- Multi-trait and meta-analysis models: methods that analyse several traits jointly or combine per-trait results, instead of testing each separately. · level: research-level

<details><summary>Original abstract</summary>

Compositional traits are multivariate data with a constrained sample space representing the relative contributions of parts to a whole. Their genetic architecture is frequently investigated through genome-wide association studies (GWAS), e.g. for seed fatty acid profiles or biomass allocation. Although compositional data analysis (CoDA) relies on a well-established transform-then-model workflow accounting for this constraint, such traits are mostly analysed trait by trait on raw proportions. Neither the consequences of this practice nor the relevance of CoDA transformations combined with multi-trait approaches have been evaluated in a GWAS context. Using traits simulated from Arabidopsis thaliana and Vitis vinifera genotypes under various heritability levels and genetic architectures, we compared ten pipelines combining four data representations with single-trait, meta-analysis and multi-trait GWAS models. The union of single-trait GWAS systematically inflated the false discovery rate (FDR), regardless of the transformation applied. Combining a dimension-reducing transformation with meta-analysis or multi-trait models alleviated this inflation, although stringent multiple-testing correction was required to reach the nominal level. These pipelines also preferentially retained pleiotropic over part-specific variants. An optimal pipeline was identified and applied to A. thaliana seed fatty acid composition. It yielded non-inflated p-values and fewer associations than the standard trait-by-trait approach, while uncovering new candidate regions. The recommended pipeline is readily available for further applications in plant and animal studies.

</details>

### [Investigating allele count cutoffs for safe sharing of sequencing-based GWAS summary statistics](https://www.biorxiv.org/content/10.64898/2026.12.15.774193v1)
*Xiao, H.; Gagliano Taliun, S.; Taliun, D.* · `genetics` · bioRxiv doi:10.64898/2026.12.15.774193 v1 · relevance 0.12

- **In one sentence**: The paper proposes GWAS-SAFE, a machine-learning framework that estimates how much membership-inference risk is created by sharing rare-variant GWAS summaries at different allele count thresholds.
- **In plain words**: Genetic studies often share summary tables of results so other researchers can combine them. Sharing summaries of very rare genetic variants could, in principle, let someone work out whether a particular person took part in the study, which is a privacy concern. This paper develops a tool to measure that risk at different cutoffs for how many copies of a variant must be present before it is shared.
- **Why it matters**: Sharing rules set the balance between privacy and how useful rare-variant research can be. The text suggests that a cutoff of 5 copies still leaves high risk even at biobank scale, while cutoffs of 10 or more may be suitable depending on study size; how this translates into actual data-sharing policy is not stated in the text.
- **Background needed**: - GWAS (genome-wide association study): a scan of many people's genomes to find variants linked to a trait or disease.
- Summary statistics: aggregated results (not individual genomes) that studies publish and share.
- Rare variant: a genetic variant carried by few people in a study.
- Allele count (AC): how many copies of a variant appear in the study group; a cutoff sets the minimum count before a variant's results are shared.
- Membership inference: an attack that tries to determine whether a specific person was in a dataset.
- Meta-analysis: combining results from several studies.
- Biobank: a large research database linking genetic data to health records.
- Machine learning: here, a model trained to detect whether a person's data was part of the study from shared results. · level: research-level

<details><summary>Original abstract</summary>

Sharing summary-level association data has long underpinned genome-wide association studies (GWAS), enabling discoveries through large meta-analyses. High-depth whole-genome sequencing has expanded GWAS to investigate rare variants. Large-scale GWAS software can test associations using rare variants, including REGENIE, which tests variants with an allele count (AC) of at least 5 by default, and REMETA, which uses variants with an AC of at least 1 in gene-burden meta-analyses. However, sharing rare variant summaries in meta-analyses or other downstream analyses raises concerns about participant membership inference. Restrictive sharing policies may hinder rare variant research, whereas permissive policies may increase risks. Evidence-based guidance on AC thresholds for sharing GWAS results remains lacking. We present the GWAS Sharing Assessment Framework (GWAS-SAFE), a machine-learning approach for quantifying membership inference risk across AC thresholds. Evaluation on real and simulated genomes showed that membership inference risks remain high at an AC threshold of 5 even at biobank scale, while AC thresholds of 10 or higher may be suitable depending on study size.

</details>

## Cell and molecular biology

### [Investigating how cell-cell communication impacts human iPSC proliferation and apoptosis](https://www.biorxiv.org/content/10.64898/2026.12.15.774186v1)
*Zhu, H.; Hemmings, M.; Odiwa, H. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.15.774186 v1 · relevance 0.16

- **In one sentence**: This study examines whether the gap-junction protein Cx43 is needed for human iPSC proliferation and apoptosis, and how blocking gap junctions with carbenoxolone alters iPSC death, connexin levels and other junctional proteins.
- **In plain words**: Stem cells talk to their neighbours through small channels between cells, and this paper asks how one channel protein, Cx43, affects whether human stem cells grow or die. The authors found that cells lacking Cx43 still mixed with normal cells and grew and died at similar rates. When they used a drug, carbenoxolone, to block these channels, the cells began to die within an hour and Cx43 levels dropped after two hours, while several other connexin proteins increased.
- **Why it matters**: Stem cells are widely used in research and regenerative medicine, so understanding how cells coordinate growth and death matters for keeping them healthy. The finding that Cx43 loss alone did not change growth or death, while blocking channels did, suggests the drug may act through other effects, which the text does not resolve.
- **Background needed**: - iPSCs (induced pluripotent stem cells): adult cells reprogrammed to an early, flexible state that can in principle become many cell types.
- Gap junctions: small protein channels that let neighbouring cells pass small molecules directly to each other.
- Connexins (e.g., Cx43): the protein family that forms gap junction channels; Cx43 is the most studied.
- Apoptosis: programmed, orderly cell death.
- Proliferation: cell division and growth.
- Carbenoxolone (CBX): a drug used to block gap junctions; the text describes it as well tolerated.
- Junctional proteins: proteins such as claudins, cadherins and tight junction proteins that hold cells together.
- Immunofluorescence confocal microscopy: a imaging method that uses fluorescent tags to see specific proteins in cells. · level: research-level

<details><summary>Original abstract</summary>

Human pluripotent stem cells are a valuable tool for both developmental research and personalized regenerative medicine. Stem cells use cellular communication to regulate several essential processes such as differentiation, proliferation, and death. Direct cell-cell communication can be facilitated through connexin-mediated gap junction intercellular communication (GJIC). The prototypical gap junction protein, Cx43, has been shown to play key roles in stem cell reprogramming and differentiation. Here we investigate the role of Cx43 in human induced pluripotent stem cell (iPSC) proliferation and apoptosis. Immunofluorescence confocal microscopy revealed that Cx43-deficient iPSCs can physically interact with wild type iPSCs, proliferate and undergo apoptosis at similar rates. We also find associations between Cx43 and other junctional proteins in iPSCs. Treating human induced pluripotent stem cells (iPSCs) with the well-tolerated gap junction blocker, carbenoxolone (CBX), inhibits GJIC within 5 minutes and initiates iPSC apoptosis within one hour. Cx43 is significantly downregulated after only two hours of CBX exposure, while several other connexin isoforms were upregulated, indicating an element of compensation. Interestingly, other junctional proteins including claudins, cadherins and tight junction proteins appeared to be unaffected by CBX exposure.

</details>

### [Pre-clinical model of bone marrow mesenchymal stem cell-mediated niche defense against platinum toxicity of hematopoietic progenitors](https://www.biorxiv.org/content/10.64898/2026.12.10.770433v1)
*Pathak, L.; Dutta, P. J.; Pal, B. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.10.770433 v1 · relevance 0.15

- **In one sentence**: A two-compartment, non-contact human bone marrow culture model tests whether mesenchymal stem cell spheroids protect hematopoietic progenitors from cisplatin, and reports transient squalene and ASC-associated changes in recovering cells.
- **In plain words**: Chemotherapy drugs such as cisplatin can damage the bone marrow, where blood-forming stem cells live. This paper describes a lab model in which clumps of supportive bone marrow stromal cells are kept physically separate from blood-forming cells while both are exposed to the drug. The authors report that the supportive cells' recovering survivors showed a short-lived rise in squalene, a fatty molecule, along with other protective signals, though some later cell changes pointed to aging and stress.
- **Why it matters**: Protecting blood-forming cells during platinum chemotherapy is a practical problem, so a reproducible test system could help researchers compare protective factors. The link between squalene and protection is only suggested by correlation in this study, so it remains a hypothesis rather than a established mechanism.
- **Background needed**: - Bone marrow contains stem cells that make blood cells, supported by a surrounding "niche" of stromal cells.
- Cisplatin is a platinum-based chemotherapy drug that can injure these cells.
- Mesenchymal stem cells (MSCs) are supportive connective-tissue-type cells; spheroids are compact 3D clusters of them.
- The culture was kept at 1% oxygen, lower than air, to mimic bone marrow conditions.
- Non-contact co-culture means the two cell groups share the medium but do not touch.
- Squalene is a natural fat-like molecule; glutathione is an antioxidant.
- Markers named include CD271 and ABCG2 (stem-cell surface markers), caspase-3 (a sign of cell death), p53 (a stress-response gene), BrdU (a marker of cell division), and beta-galactosidase (a marker of senescence, or cellular aging).
- The abstract does not describe sample sizes or statistics, so the strength of the findings cannot be judged from it. · level: research-level

<details><summary>Original abstract</summary>

Platinum-induced bone marrow injury provides an experimental setting for investigating stem cell niche defense and squalene-mediated cytoprotection. We previously characterized a serum-free, hypoxic human bone marrow culture platform and a two-compartment, non-contact stem cell niche defense assay to examine mesenchymal stem cell (MSC)-supported hematopoietic stem cell (HSC) recovery following cisplatin exposure. Here, a two-phase suspension culture system was maintained under 1% O2 and adapted to a two-compartment configuration separating MSC spheroids from HSCs. Both compartments underwent 4 M cisplatin exposure for 72 h, followed by washout and assessment of hematopoietic recovery. In parallel adherent cultures, human BM-MSC viability exceeded 92% after the same exposure. CD271+/ABCG2+/CD45- cells recovered from co-culture spheroids exhibited transient expansion, increased altruistic stem cell (ASC)-associated gene expression, and elevated extracellular squalene, glutathione, and selected cytokines and growth factors relative to untreated controls. ASC-associated molecular and secretory changes persisted through day 14. By days 19-21, floating cells showed increased apoptosis-associated caspase-3 activity and p53-pathway-associated gene expression, whereas adherent survivors exhibited reduced BrdU incorporation and increased senescence-associated {beta}-galactosidase activity. These findings characterize a platform for studying MSC-mediated niche defense following cisplatin injury and identify extracellular squalene as a component of a transient ASC-associated response accompanying hematopoietic support.

</details>

## Immunology and microbiology

### [Antibiotic resistance patterns and presence of blaTEM, blaCTX-M-15, tetA, and mecA resistance genes in bacterial isolates from urine of apparently healthy female university students in southwestern Uganda](https://www.biorxiv.org/content/10.64898/2026.12.14.773782v1)
*Nakalema, F.; Kagoro, G.; Ikiriza, H. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.14.773782 v1 · relevance 0.19

- **In one sentence**: A cross-sectional study of urine bacteria from 325 apparently healthy female university students in southwestern Uganda, reporting culture positivity, antibiotic resistance profiles, and PCR detection of blaTEM, blaCTX-M-15, tetA and mecA genes in selected isolates.
- **In plain words**: Researchers looked at urine samples from 325 young women at a Ugandan university who had no obvious urinary symptoms, to see which bacteria were present and whether they resisted common antibiotics. About 1 in 6 samples (57) grew bacteria, most often E. coli, Staphylococcus aureus and Klebsiella, and over 40% of those isolates were resistant to several drug classes. Genetic tests on a subset found resistance genes in most of the tested isolates.
- **Why it matters**: It gives local data on drug-resistant bacteria in a group not usually sampled, which matters for antibiotic stewardship and surveillance. The associations with urination frequency, recent infections and non-prescribed antibiotic use are unadjusted, and the gene testing covered only 18 isolates, so the findings are preliminary and should not be read as population-wide rates.
- **Background needed**: - Urine is normally sterile in most people, but some bacteria can live in the female urinary tract without causing symptoms.
- Antibiotic resistance: bacteria survive drugs that would normally kill them; resistance can spread between bacteria.
- Resistance genes (e.g., blaTEM and blaCTX-M-15 for beta-lactam drugs like penicillins and cephalosporins, tetA for tetracyclines, mecA for methicillin resistance in Staphylococcus) are DNA sequences that confer resistance.
- Culture: growing bacteria in a lab dish to identify them. Disk diffusion: placing antibiotic discs on a bacterial lawn and measuring growth inhibition to judge susceptibility.
- Real-time PCR: a lab method that copies and detects specific DNA sequences to confirm a gene is present.
- Multidrug-resistant: resistant to at least three drug classes.
- Cross-sectional study: a single snapshot in time, which cannot show cause and effect. · level: intermediate

<details><summary>Original abstract</summary>

The female urinary tract can harbor transient or resident bacteria that influence urinary system health. These bacteria can silently acquire antimicrobial resistance genes and may act as reservoirs that contribute to the dissemination of resistant strains. However, little is known about resistance patterns and antimicrobial resistance gene presence in urine bacteria from apparently healthy young women in Uganda. This study assessed antibiotic resistance patterns and detected the presence of selected antimicrobial resistance genes in bacterial isolates from urine of apparently healthy female undergraduate students at Mbarara University of Science and Technology, Uganda. The study was a quantitative cross-sectional study, conducted among 325 participants. Clean-catch midstream urine samples were collected and then subjected to standard urine culture, conventional bacterial identification, and Kirby-Bauer disk diffusion antimicrobial susceptibility testing. We used conventional methods and real-time PCR to detect selected antimicrobial resistance genes: blaTEM, blaCTX-M-15, tetA, and mecA. Data were analysed using Microsoft Excel and R version 4.4.1. Of 325 specimens, 57 (17.5%) showed significant bacterial growth. The predominant isolates were Escherichia coli (17/57, 29.8%), Staphylococcus aureus (15/57, 26.3%), and Klebsiella pneumoniae (12/57, 21.1%). Antibiotic resistance was highest to folate inhibitors/cotrimoxazole (50.9%), penicillins (45.6%), and tetracyclines (36.8%); 24/57 (42.1%) isolates were multidrug-resistant. Culture positivity was associated with urination frequency, UTI episodes in the preceding 12 months, and non-prescribed antibiotic use (p < 0.05), these were unadjusted associations and should be explored further. Real-time PCR analysis of 18 selected isolates showed blaTEM was detected in 18/18, blaCTX-M-15 in 17/18, and tetA in 17/18; mecA was detected in 1/4 Staphylococcus isolates tested. These findings demonstrate the presence of antimicrobial resistance and selected resistance genes among urinary bacterial isolates in apparently healthy female undergraduate students and highlight the need for continued antimicrobial stewardship and surveillance in this population.

</details>

### [Cross-platform analysis links protection against Rift Valley fever virus to a multifactorial antibody response trajectory involving class switching and Fc engagement](https://www.biorxiv.org/content/10.64898/2026.12.15.768589v1)
*Rush, R. E.; Divens, A. M.; Shenoy, S. V. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.15.768589 v1 · relevance 0.13

- **In one sentence**: Side-by-side comparison of LNP nucleic acid, protein subunit, and VSV-vectored vaccines against Rift Valley fever virus in a lethal mouse challenge model, using machine learning to identify a multivariate antibody-based correlate of protection.
- **In plain words**: Rift Valley fever is a virus spread by mosquitoes that infects livestock and people, and no human vaccine is licensed yet. The researchers tested several vaccine designs in mice and found that two of them, a nucleic acid vaccine delivered in fat-based nanoparticles that encodes the full viral surface proteins and a VSV-based chimeric vaccine, fully protected the animals. Protection seemed to depend on a combination of antibody features rather than on neutralizing activity alone.
- **Why it matters**: Neutralization titers are a common vaccine benchmark, and the paper argues that they alone did not predict survival, which matters for how vaccines are judged. The authors suggest the approach may help choose platforms and antigens for other emerging bunyaviruses, though that wider applicability is not tested in this text.
- **Background needed**: - Rift Valley fever virus (RVFV): a mosquito-borne virus that mainly affects livestock and can infect people.
- Vaccine platform: the delivery technology (here, mRNA-like nucleic acids in lipid nanoparticles, purified protein pieces, or a harmless virus used as a carrier).
- Glycoproteins Gn/Gc: the proteins on the virus surface that the immune system targets.
- Neutralizing antibodies: antibodies that block the virus from infecting cells; a standard but imperfect marker of protection.
- Class-switched IgG: a mature type of antibody that the immune system produces after an early response.
- Fc gamma receptor (FcγR) engagement: the antibody's tail region binding immune-cell receptors, which can help clear the virus.
- Machine learning correlate analysis: statistical methods used to find combinations of immune measurements that go with survival.
- Lethal murine challenge: infecting mice with a dose of virus that would normally kill them, to test protection. · level: research-level

<details><summary>Original abstract</summary>

Rift Valley fever virus (RVFV) is a mosquito-borne arbovirus with expanding geographic range. No human vaccine is yet licensed, and current veterinary vaccines have important safety and efficacy limitations. Additionally, few head-to-head comparisons of leading vaccine platforms have been reported, limiting qualitative assessment of various vaccine platforms. To address this, we provide side by side comparisons of novel nucleic acid lipid nanoparticle (LNP), protein subunit, and VSV-vectored vaccines, benchmarking each against the live attenuated RVFV-{Delta}NSs{Delta}NSm strain. Using a lethal murine challenge model, we tested multiple antigen designs, profiled the immune response in depth, and applied machine learning pipelines to uncover integrated immune correlates of protection. Nucleic acid LNPs encoding the full Gn/Gc glycoproteins and a VSV-chimeric vaccine emerged as superior vaccine platforms. Both vaccines fully protected mice and produced class-switched IgG with broad Fc gamma receptor engagement. Truncated and single-glycoprotein constructs, along with protein subunit vaccines, failed to generate this optimal immune profile. Using machine learning analyses, protection from lethal RVFV challenge was associated with a multivariate immune signature rather than a single immune parameter: early priming of the antibody response, and class-switched IgG with broad Fc{gamma}R binding, directed at an antigen that includes the receptor-binding portion of Gn, were consistently observed for high-performing vaccines. These findings help to explain why neutralization titers alone failed to predict outcome. Using RVFV as a prototype, our findings may help inform the selection of platforms and antigens for testing vaccines against other emerging bunyaviruses.

</details>

## Cancer biology

### [EnviroTag identifies Kupffer cells as architects of microenvironmental immunosuppression in liver metastasis](https://www.biorxiv.org/content/10.64898/2026.12.09.772271v1)
*Bonis, V.; Abgottspon, L.; Kumar, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.09.772271 v1 · relevance 0.11

- **In one sentence**: The paper introduces EnviroTag, a receptor-based niche-labeling method, and uses it to track how colorectal cancer cells and their liver microenvironment interact from the first hours after seeding, implicating Kupffer cells (liver-resident macrophages) and IL-1β signaling in building an immunosuppressive niche.
- **In plain words**: Cancer that spreads to the liver starts from a few cells that arrive and must survive in a new tissue. This study built a tagging tool, called EnviroTag, that can mark the surrounding tissue cells even when the cancer is only a tiny cluster. The authors report that a brief contact between cancer cells and liver immune cells called Kupffer cells, about 12 hours after arrival, appears to start a chain of changes that turns the area into one that suppresses immune attack.
- **Why it matters**: If the early tumor–Kupffer cell contact is truly the trigger, it points to a narrow early window where treatment might change how liver metastases respond to immune checkpoint drugs. The text reports that blocking this contact or the IL-1β response cleared otherwise resistant metastases when combined with checkpoint inhibition, but the evidence is limited to the abstract, so the size and generality of this effect are unclear.
- **Background needed**: - Metastasis: cancer cells spreading from the original tumor to distant organs; the liver is a common site for colorectal cancer.
- Microenvironment (niche): the surrounding tissue cells and signals that a tumor cell interacts with.
- Kupffer cells: immune cells that normally live in the liver and clear debris and microbes.
- Immunosuppression: a state where immune cells are held back, letting the tumor grow unchecked.
- IL-1β: an inflammatory signaling molecule (cytokine) that immune cells release.
- Immune checkpoint inhibitors: drugs that release the brakes on T cells so they can attack tumors.
- Extravasation: the process by which cells exit blood vessels into tissue.
- Abstract only: the text gives no methods detail, sample sizes, or quantitative results. · level: research-level

<details><summary>Original abstract</summary>

Metastasis remains the main cause of cancer-related death. Dissecting the earliest steps of metastasis has been constrained by technologies incapable of capturing inherently rare and transient tumor-microenvironment interactions. To overcome this limitation, we developed EnviroTag, a highly sensitive, receptor-based niche-labeling system, enabling identification of microenvironments even at the micro-metastatic stage. Using EnviroTag, we reconstructed co-evolution of colorectal cancer (CRC) cells and their microenvironment during liver metastasis from the point of initial cell seeding. Our data revealed a transient tumor-Kupffer cell interaction 12 hours after extravasation as necessary initiation event for a cascade of cellular interactions that ultimately reprogram the microenvironment from an inflammatory to a highly immunosuppressive state. Disruption of tumor-Kupffer cell interactions at this critical timepoint or transiently blocking the resulting IL1{beta} response prevented development of immunosuppressive features and led to clearance of otherwise refractory CRC metastases upon immune checkpoint inhibition. Thus, EnviroTag revealed a Kupffer-cell-dependent checkpoint that irreversibly altered the trajectory of metastatic development and offers new opportunities to reprogram metastatic disease.

</details>

### [Metabolic Reprogramming via Plasma Membrane Depolarization Complements Paclitaxel-induced Cytotoxicity in Triple-Negative Breast Cancer Cells](https://www.biorxiv.org/content/10.64898/2026.12.16.774557v1)
*Zhang, C.; Jullian Guyard, S.; Pandey, A. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.16.774557 v1 · relevance 0.10

- **In one sentence**: In triple-negative breast cancer cells, depolarizing the plasma membrane potential (Vmem) with potassium-channel inhibition enhances paclitaxel's cytotoxicity, reducing viability and invasion via mitochondrial depolarization, lower ATP, reduced ribosome biogenesis, cell cycle arrest, and apoptosis.
- **In plain words**: Cells keep a small electrical voltage across their outer membrane, and this paper asks whether shifting that voltage can make breast cancer cells more vulnerable to chemotherapy. The authors report that, in triple-negative breast cancer cells, making the voltage less negative (depolarizing it) works together with the chemotherapy drug paclitaxel to kill more cells and reduce their ability to invade. They link this to energy-production problems inside the cell's mitochondria.
- **Why it matters**: Triple-negative breast cancer has limited targeted treatments and often recurs, so a way to make chemotherapy work better would matter if it holds up. The text is an abstract-level summary only, so it does not show how large the effect is or whether it works in animals or patients; the authors' earlier mouse work on related electrical treatments is mentioned but not detailed here.
- **Background needed**: - Membrane potential (Vmem): the small electrical voltage across a cell's outer membrane, set largely by ion channels that let charged particles such as potassium flow in and out.
- Depolarization: making that voltage less negative; here it is produced by blocking potassium channels.
- Triple-negative breast cancer (TNBC): a breast cancer subtype lacking the estrogen, progesterone and HER2 receptors that common targeted drugs act on.
- Paclitaxel: a standard chemotherapy drug that disrupts cell division.
- Mitochondria: structures that produce the cell's energy currency, ATP.
- Ribosome biogenesis, cell cycle arrest, apoptosis: building protein-making machinery, halting cell division, and programmed cell death, respectively. · level: research-level

<details><summary>Original abstract</summary>

Bioelectric dysregulation is a relatively unexplored characteristic of cancer cells that may be leveraged to develop novel treatments. We have shown that changes in Vmem, the cellular membrane potential which is regulated by ion channels, can impact triple-negative breast cancer (TNBC) cell invasion and metastasis, and that membrane-depolarizing electroceuticals which inhibit potassium channels can reduce metastasis in mouse models. Here, we find that Vmem depolarization augments chemotherapy-induced cytotoxicity in TNBC cells, leading to decreased cell viability and invasion. We find that Vmem depolarization of TNBC cells induces mitochondrial membrane depolarization and reduction of ATP production, leading to reduced ribosome biogenesis, cell cycle arrest, and apoptosis. Overall, our results suggest that targeting Vmem may provide a novel strategy to target metabolically vulnerable chemo-resistant cells to reduce metastasis and recurrence in TNBC.

</details>

## Ecology and evolution

### [Phylogenomics, Comparative Morphology, and Divergence Dating of the Dragonfly Genus Erpetogomphus Selys, 1858 (Odonata: Gomphidae)](https://www.biorxiv.org/content/10.64898/2026.12.15.774279v1)
*Stack, Z.; Onsongo, V.; Gamett, E. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.15.774279 v1 · relevance 0.09

- **In one sentence**: A genomic phylogeny of 15 of the 24 Erpetogomphus ringtail dragonfly species, built from museum specimens with anchored hybrid enrichment, dated with a Miocene amber fossil, and paired with male genitalia comparisons.
- **In plain words**: This paper studies a group of North and Central American dragonflies called ringtails and asks how their species are related and when they split apart. The researchers pulled DNA-based data from old museum specimens, built a family tree, and used a fossil preserved in amber to estimate timing. They found three lineages that match an earlier classification based on body shape, and the tree suggests most living species split apart in the last 5 million years or so.
- **Why it matters**: The text gives a first molecular family tree for this genus and reports that its three groups agree with earlier morphology-based classification, which supports that older scheme. Its usefulness for predicting where unsampled species belong or for wider Gomphidae classification is what the authors suggest, not something the text demonstrates.
- **Background needed**: - Odonata: the insect order of dragonflies and damselflies.
- Gomphidae: clubtail dragonflies, a family whose members have swollen tail tips.
- Erpetogomphus: a genus of 24 living species, commonly called ringtails.
- Anchored Hybrid Enrichment (AHE): a lab method that captures hundreds of targeted DNA regions, here usable even from old museum specimens.
- Phylogeny: a branching family tree showing evolutionary relationships, inferred from DNA.
- Maximum-likelihood and multispecies coalescent: statistical methods for estimating those trees.
- Divergence dating: estimating when lineages split, using calibration points such as a dated fossil.
- Miocene (about 23 to 5.3 million years ago) and Pliocene (about 5.3 to 2.6 million years ago): geologic epochs; Ma means millions of years ago.
- Monophyletic: a group containing an ancestor and all of its descendants.
- Synapomorphy: a shared derived trait that supports a group. · level: intermediate

<details><summary>Original abstract</summary>

The genus Erpetogomphus Selys, 1858, comprises a distinctive group of 24 extant species of clubtail dragonflies (Odonata: Gomphidae) commonly referred to as ringtails, which are distributed across North and Central America and into northern South America. Despite detailed morphological classification, to date comprehensive molecular phylogenetic analyses of Erpetogomphus are lacking, limiting our understanding of their evolutionary relationships and the timing of their diversification. To address this knowledge gap, we generated genomic data from museum specimens using Anchored Hybrid Enrichment (AHE), reconstructed phylogenetic relationships through concatenated maximum-likelihood and multispecies coalescent approaches, and estimated divergence times calibrated with the Miocene amber fossil E. shii. We also examined male secondary genitalic characters. Our study represents the most comprehensive molecular phylogenetic study of the genus Erpetogomphus to date, encompassing 15 out of 24 species, representing 63% of the genus. Our analyses recovered Erpetogomphus as monophyletic with three distinct evolutionary lineages (crotalinus, ophibolus, and eutainia) that match the groups Garrison (1994) identified from morphology and are further supported by comparative morphological differences in secondary male genitalia. Our dated phylogeny places the origin of crown Erpetogomphus at ~12.5 Ma, with most divergences among living species occurring from the latest Miocene through the Pliocene (~5.3 - 2.6 Ma). These findings provide a molecular and temporal framework for reassessing species relationships, predicting the placement of unsampled species, and tracing the evolution of morphological synapomorphies within Erpetogomphus, while contributing to broader efforts to resolve phylogenetic relationships and refine systematic classification of Gomphidae.

</details>

### [Meloidogyne Mitochondrial Phylogeny: Establishing a New Species Identification Strategy for Root-Knot Nematodes](https://www.biorxiv.org/content/10.64898/2026.12.11.773295v1)
*El Khatib, M.; Dahlin, P.; Susic, N. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.11.773295 v1 · relevance 0.09

- **In one sentence**: Phylogenetic reconstruction from 126 Meloidogyne mitogenomes across 15 species, proposing a ~5 kb mitochondrial region as a barcode and a long-PCR plus long-read pipeline for species identification.
- **In plain words**: Root-knot nematodes are tiny worms that infect a huge range of crop plants and are hard to tell apart by species. This study used the small, separate genome found in their mitochondria, which is passed down only from the mother, to work out how the species are related. The authors also picked out a roughly 5,000-letter stretch of that genome that varies enough between species to serve as a identifying tag.
- **Why it matters**: Correct species identification matters for managing crop pests, and nuclear DNA markers have struggled here because some species have multiple gene copies from hybridization. The proposed mitochondrial barcode and workflow may be useful for diagnostics, though the text does not show how it performs on samples beyond those tested, and the questioned status of Meloidogyne arenaria still needs resolving.
- **Background needed**: - Meloidogyne (root-knot nematodes): soil worms that cause galls on roots and damage many crops.
- Mitochondria: small energy-producing structures in cells with their own DNA, usually inherited only from the mother.
- Phylogeny: a family tree showing how species are related, inferred from DNA sequence differences.
- Polyploidy: having more than two sets of chromosomes, often arising when species hybridize.
- Barcode: a short standard DNA region used to identify a species.
- Maximum Likelihood: a statistical method for choosing the tree that best fits the sequence data.
- Long-PCR and long-read sequencing: techniques to copy and read long DNA stretches. · level: intermediate

<details><summary>Original abstract</summary>

Root-knot nematodes (RKNs) belonging to the genus Meloidogyne are arguably among the most damaging polyphagous plant parasites. Phylogenetic relationships using nuclear markers among members of this genus, remain unresolved, mostly because of polyploidy in some species that most likely resulted from interspecific hybridization events. In this study, we assessed whether reconstructing the phylogeny of RKNs based on the maternally inherited mitochondria could overcome the limitations of nuclear markers and resolve relationships among different species. A total of 126 Meloidogyne mitogenomes from 15 different species were assembled from raw sequence data or collected from the NCBI database, followed by annotation and phylogenetic reconstruction using Maximum Likelihood. The results showcase the promising capacity of their mitogenomes to resolve relationships between different species, including those with complex polyploid hybrid genomes. Although most species formed monophyletic groups, the monophyletic status of some, namely Meloidogyne arenaria is questioned. Based on the phylogeny and multiple sequence alignment results, we identified a [~]5 kb region in the mitogenomes that presented a concentration of phylogenetically informative sites. This region constitutes a promising barcode for the accurate identification of these species. Primers were designed for this barcode region followed by successful amplification in representatives from the three main RKNs clades included in this study. This was complemented with in-silico phylogenetic placement of the barcode region on the reconstructed whole mitogenome phylogenetic tree. Based on our results we propose a new pipeline for accurate species identification in RKNs where this [~]5 kb region is amplified via long-PCR in an unknown Meloidogyne sample, sequenced via long-read sequencing and placed on the reconstructed mitogenome tree, allowing reliable species identification.

</details>

## Plant biology

### [The APC/C activators SlCCS52A1 and SlCCS52A2 regulate cell divisions during plant and fruit development via different mechanisms](https://www.biorxiv.org/content/10.64898/2026.12.14.773797v1)
*Mauxion, J.-P.; BOLLIER, N.; Chevalier, C. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.14.773797 v1 · relevance 0.06

- **In one sentence**: In tomato, two CCS52A activator proteins of the APC/C ubiquitin ligase, SlCCS52A1 and SlCCS52A2, both restrain cell division during fruit and plant development, but through different mechanisms.
- **In plain words**: Plant cells divide, and then the cell-cycle machinery must be switched off or redirected at the right moments. This paper studies two closely related proteins in tomato that help tag other cell-cycle proteins for breakdown, and it finds that both hold back cell division while the fruit develops. The first protein mainly supports fruit growth through extra rounds of DNA copying without division and keeps the fruit's flesh tissue from dividing too much. The second helps keep the growing tips of the plant, the stem cell zone and its organizing centre, in good order.
- **Why it matters**: It shows that two copies of a single regulatory gene family can take on different jobs in the same plant, which matters for understanding how fruit size and plant architecture are controlled. The text does not indicate direct applications to crop breeding, so any such link would be speculative.
- **Background needed**: - Cell cycle: the sequence of steps by which a cell grows, copies its DNA and divides.
- APC/C (Anaphase Promoting Complex/Cyclosome): a protein complex that acts as a molecular tag-setter, marking cell-cycle proteins with a ubiquitin label so the cell's proteasome (a recycling machine) destroys them.
- Activator subunits: smaller partner proteins that decide which targets the APC/C tags.
- CCS52 proteins: plant APC/C activators; the study compares CCS52A1 and CCS52A2 in tomato, with CCS52B mentioned as a third isoform in Arabidopsis.
- Endoreduplication: a cell copies its DNA again without dividing, producing larger cells, common in fruit growth.
- Meristem, stem cell niche and quiescent centre (QC): the growing tip of a plant and its organising cells that keep stem cells healthy. · level: research-level

<details><summary>Original abstract</summary>

The Anaphase Promoting Complex/Cyclosome (APC/C) is an E3 ubiquitin ligase that controls key steps for cell cycle progression via the 26S proteasome-mediated degradation of important cell cycle effectors. The specific recognition of proteins marked for proteolysis is ensured by different activating subunits. In plants, among such APC/C activators are CELL CYCLE SWITCH 52 (CCS52) proteins. In the model plant Arabidopsis, two types of CCS52 proteins (CCS52A and CCS52B) declined into three isoforms (CCS52A1 and CCS52A2, and CCS52B) coexist. While CCS52B seems specifically involved in the progression throughout mitosis, CCS52A1 and CCS52A2 repress cell divisions in a tissue-specific manner. In the present study, we report the existence of a second CCS52A isoform in tomato, namely SlCCS52A2, and perform a comparative functional characterization of the two CCS52A genes in tomato. Both SlCCS52A1 and SlCCS52A2 acts as cell division inhibitors during fruit development, according to different mechanisms. SlCCS52A1 is not only essential for the endoreduplication-driven fruit growth, but it also contributes to the maintenance of a low cell division activity within the mesocarp tissue and ensures that endoreduplicated cells remain in a non-proliferative status. SlCCS52A2 is involved in meristem maintenance to preserve the structural and cellular organization of both the QC and the stem cell niche, required for plant architecture and development.

</details>

### [Linking Moss Growth Habit to Carbon Assimilation Capacity](https://www.biorxiv.org/content/10.64898/2026.12.12.773558v1)
*McNamee, T.; Borsuk, A. M.* · `plant biology` · bioRxiv doi:10.64898/2026.12.12.773558 v1 · relevance 0.05

- **In one sentence**: Using microCT imaging, this study compares photosynthetic rates of upright (acrocarpous) and prostrate (pleurocarpous) Northeastern US mosses and finds a positive link between maximum CO2 assimilation and shoot surface-area-to-volume ratio across growth habits.
- **In plain words**: Mosses grow in two basic shapes: upright tufts and flat, sprawling mats. This paper asks whether that shape changes how much carbon dioxide the moss can take in for photosynthesis. The authors used micro-CT scanning (a 3D X-ray imaging method) on common Northeastern US mosses and report that the flat-growing kinds photosynthesized more than the upright ones.
- **Why it matters**: Mosses are a small but widespread part of the carbon cycle, and models often leave their growth shape out. The authors suggest the findings could improve carbon balance models and help judge how well moss works in green infrastructure, though the text does not show how large these effects would be at landscape scale.
- **Background needed**: - Photosynthesis: plants and mosses take in CO2 and use light to make sugars; the rate of CO2 uptake is a measure of productivity.
- Acrocarpous mosses: upright, tuft-like growth.
- Pleurocarpous mosses: prostrate, spreading growth forming mats.
- MicroCT: X-ray scanning that builds a 3D picture of a structure, here used to measure shoot shape and surface area.
- Surface-area-to-volume ratio: how much outer surface a shoot has relative to its bulk; a higher ratio means more exposed surface per unit of tissue.
- Carbon balance models: calculations of how much carbon ecosystems take up and release.
- Green infrastructure: built or planted systems, such as green roofs, that use vegetation for environmental benefits.
- The summary is based only on the abstract; species numbers, measurement details and statistics are not given. · level: intermediate

<details><summary>Original abstract</summary>

Moss photosynthetic productivity is a critical yet understudied component of Earth's carbon balance. Although moss gas exchange has been quantified based on cell, leaf, and canopy characteristics, the implications of moss growth habit for photosynthetic productivity are less understood. Mosses can be readily distinguished by growth habit as either acrocarpous (upright) or pleurocarpous (prostrate). In this study, we used micro-computed tomography (microCT) to understand the relationship between growth habit and photosynthetic productivity in acrocarpous vs. pleurocarpous mosses common to the Northeastern US. Our results indicate higher photosynthesis in pleurocarpous mosses compared to acrocarpous mosses, suggesting divergent productivity according to growth habit. We also found a positive correlation between maximum CO2 assimilation rate and shoot surface area-to-volume ratio across growth habits. This work provides insight into divergent photosynthetic strategies between the two major growth habits, with implications for improved carbon balance models and efficacy of moss in green infrastructure applications.

</details>

## Bioengineering and synthetic biology

### [Phylogeny-guided framework for combinatorial natural product diversification](https://www.biorxiv.org/content/10.64898/2026.12.14.773958v1)
*Gonschorek, P.; Bode, H. B.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.14.773958 v1 · relevance 0.09

- **In one sentence**: A high-throughput platform for building hybrid non-ribosomal peptide synthetases finds that fusion success tracks evolutionary relatedness of the parts, with thioesterase sequence similarity as a simple predictor of functionality.
- **In plain words**: Microbes build many useful molecules, some of them drugs, using large molecular assembly lines made of modular enzyme parts. Scientists want to swap these parts to make new molecules, but it is hard to predict which swaps will still work. This paper describes a scalable way to build many such swapped assembly lines at once and reports that swaps between closely related parts succeed more often than swaps between distant ones.
- **Why it matters**: Being able to predict which engineered assembly-line hybrids will function could make it cheaper to generate new natural-product variants, which matters for drug discovery. The text reports a correlation and a predictor on one cyclic depsipeptide scaffold, so how far it generalizes to other systems is not shown here.
- **Background needed**: - Non-ribosomal peptide synthetases (NRPSs): large microbial enzymes that build peptide natural products one building block at a time, like an assembly line.
- Modules: repeated units in an NRPS, each adding one building block; engineers try to swap or fuse modules.
- Natural product: a compound made by a living organism, often with medicinal activity.
- Depsipeptide: a peptide chain that also contains ester bonds, forming a ring here.
- Thioesterase (TE): the enzyme at the end of the assembly line that releases the finished molecule.
- Combinatorics: systematically combining many part variants to test many designs at once.
- Evolutionary relatedness: how closely two enzyme parts share a common ancestor, often measured by sequence similarity. · level: research-level

<details><summary>Original abstract</summary>

Non-ribosomal peptide synthetases (NRPSs) are biosynthetic assembly lines that generate diverse natural products with often promising biological activities. Due to their modular nature, NRPSs can be engineered applying synthetic biology methods, but engineering success is still difficult to predict. Here, we developed a scalable platform combining DNA- and protein-level combinatorics for high-throughput construction of hybrid NRPS enzymes. This platform provided the experimental scale needed to uncover NRPS compatibility patterns. Systematic diversification of a cyclic depsipeptide scaffold revealed that engineering success strongly correlates with evolutionary relatedness between the two fused NRPSs. Hybrids derived from related NRPS parts were 2.3-fold more likely to be functional than those from distant NRPSs, indicating that NRPS engineerability is constrained by assembly-line context and evolutionary history. Thioesterase sequence similarity proved to be a robust predictor of hybrid functionality, providing a simple metric of assembly-line compatibility. By integrating scalable assembly with compatibility scoring, our platform establishes a generalizable framework for diversifying natural products.

</details>

### [Synonymous recoding enables single-transformation assembly and subsequent testing of yeast chromosomes with over 13,000 substitutions](https://www.biorxiv.org/content/10.64898/2026.12.14.773977v1)
*Hull, C. B.; Lusk, D. T.; Moore, E. A. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.14.773977 v1 · relevance 0.06

- **In one sentence**: Yeast chromosome I is assembled de novo from 55 synthetic DNA fragments in a single transformation, using synonymous recoding (codon swaps that keep protein sequences) to make the synthetic DNA diverge from the native chromosome so that fragments join to each other rather than to the native copy.
- **In plain words**: Scientists are trying to build versions of a yeast chromosome from scratch out of synthetic DNA pieces. The problem is that yeast cells tend to stitch the new pieces onto the original chromosome they already have, instead of onto each other. The authors changed many of the genetic "spelling" choices in the DNA, without changing the proteins they encode, so the new pieces look different enough from the original to be assembled correctly.
- **Why it matters**: The work shows that a whole-chromosome synthetic design with thousands of changes can be built and can replace the native chromosome in a working yeast strain, which gives a platform for testing how large-scale genome changes affect cell function. The text does not show how far this extends beyond yeast, so broader implications remain uncertain.
- **Background needed**: - Synthetic genomics: building or rewriting DNA in the lab, here at the scale of a whole chromosome.
- Homologous recombination: a cell's process for swapping or joining DNA that has matching sequences; here it pulls fragments toward the native chromosome.
- Synonymous codons: different three-letter DNA codes that specify the same amino acid, so swapping them can change the DNA without changing the protein.
- Recoding and divergence: the number of DNA letters changed; more divergence from the native sequence made correct assembly more likely in the 30-kb test.
- Euploid: having the normal number of chromosome copies.
- Transformation: introducing DNA into cells; here all fragments went in together in one step. · level: research-level

<details><summary>Original abstract</summary>

Synthetic genomics enables direct tests of how chromosome-scale changes affect cellular function and fitness, but de novo assembly of whole chromosomes remains a major bottleneck. The budding yeast Saccharomyces cerevisiae efficiently assembles complete bacterial genomes and large segments of mammalian genomes from overlapping fragments. However, de novo assembly of synthetic versions of its own chromosomes is hindered by the ability of incoming fragments to recombine with homologous sequences in the corresponding native chromosome rather than with one another. Here, we overcome this limitation using chromosome-scale synonymous recoding to introduce substantial nucleotide divergence between the synthetic DNA fragments being assembled and the native chromosome while preserving protein sequences and most intergenic DNA. Across a 30-kb interval spanning approximately one-sixth of Chromosome I, we compared four recoding designs--two based on naturally occurring synonymous variants from related species and two using distinct synthetic schemes--and found that junctions with greater divergence from the native sequence were assembled correctly more often. We then assembled two whole-chromosome designs containing 13,502 and 25,134 substitutions, each from 55 synthetic DNA fragments in single transformations. We recovered multiple complete chromosome assemblies for both designs, but only the less extensively recoded design could replace native Chromosome I. This design used synonymous codons from the distantly related congener S. eubayanus and yielded a euploid strain with no detectable growth impairment under standard laboratory conditions. These results establish a platform for assembling synthetic yeast chromosomes in vivo in the presence of their native counterparts and testing how defined chromosome-scale changes affect cellular function and fitness.

</details>

## Mathematical biology (arXiv)

### [Environmental fluctuations can undermine microbial cooperative resistance in chemostat models](https://arxiv.org/abs/2612.23793)
*Shaurya Pratap Singh, Llu\'is Hern\'andez Navarro, Mauro Mobilia* · `q-bio.PE` · arXiv:2612.23793v1 · relevance 0.11

- **In one sentence**: A stochastic chemostat model of beta-lactamase-producing bacteria shows that random switching between rich and poor nutrient periods can raise the chance that enzyme-producing populations go extinct under antibiotic exposure.
- **In plain words**: This paper studies how bacteria that resist an antibiotic by breaking it down together fare when their food supply keeps changing. The authors model a well-mixed culture where the nutrient level randomly switches between plentiful and scarce, and where the drug flows in and out. They compare these fluctuating conditions with steady conditions and report that the fluctuations often make the resistant population more likely to die out.
- **Why it matters**: Most resistance models assume a steady environment, so this shows that environmental swings can change whether shared defences hold up. The text does not say how well the model matches real laboratory or clinical settings, so its practical reach is uncertain.
- **Background needed**: - Chemostat: a lab vessel with continuous inflow of food and outflow of culture, used to model microbial populations.
- Beta-lactamase: an enzyme that breaks down beta-lactam antibiotics such as penicillin-type drugs.
- Cooperative resistance: producers pay a cost to make the enzyme, which protects the whole local population, not just themselves.
- Carrying capacity: the maximum population the environment can support; here it switches randomly between two values.
- Extinction probability and mean extinction time: the chance a population dies out, and how long that takes on average.
- Demographic fluctuations: random chance variation in birth and death of individuals, which matters most in small populations. · level: research-level

<details><summary>Original abstract</summary>

Microbes often evolve in fluctuating environments, where toxin concentrations and resource abundance vary over time and are coupled to population dynamics. However, the effects of feedback loops between changing environmental conditions and microbial communities are poorly understood. Here, we study a clonal population of $\beta$-lactamase-producing bacteria in chemostat settings where cells mount a cooperative defence by degrading a $\beta$-lactam antibiotic and resource availability varies. Nutrient fluctuations are represented by a time-varying carrying capacity randomly and endlessly switching between two values corresponding to abundant and scarce resources. For this prevalent form of cooperative resistance, drug inactivation yields a race between population extinction and antibiotic degradation that is influenced by environmental variability (EV). We analyse how EV and demographic fluctuations jointly influence the population's fate. In particular, we study how the rates of drug inflow/outflow, its initial concentration, and the carrying capacity switching parameters affect the probability and mean time of population extinction. By comparing the results with those obtained for a constant carrying capacity, we show that EV significantly affects, and often enhances, the extinction probability of the enzyme producers because scarce-resource periods shrink populations and amplify random fluctuations, thereby helping undermine drug resistance.

</details>

### [The outbreak size in SIR-type models scales as $1-1/R_0^2$](https://arxiv.org/abs/2612.24220)
*Benjamin F. Maier* · `q-bio.PE` · arXiv:2612.24220v1 · relevance 0.07

- **In one sentence**: The paper rewrites the SIR epidemic final-size equation using a logarithmic mean, which yields closed-form bounds on the outbreak size as a function of R0, including the simple lower bound Ω = 1 − 1/R0², and derives a heuristic for the outbreak reduction from mitigation plus closed-form time-course approximations.
- **In plain words**: When a new infectious disease spreads through a population, a key question is what fraction of people will eventually get infected. This paper gives simple formulas that estimate that fraction from how many people each case infects on average, and that estimate how much mitigation (such as contact reduction) lowers it. The formulas are checked against a more detailed age-structured model calibrated to contact data from eight countries.
- **Why it matters**: Quick, checkable formulas can be useful for rough first estimates when a situation is changing quickly, though the text itself frames them as heuristics rather than replacements for full models. The reported accuracy (for example, a maximum relative error of 6% for the simplest bound) is stated in the text, but its practical reliability in real outbreaks is not assessed here.
- **Background needed**: - SIR model: a standard epidemic model splitting people into Susceptible, Infected and Recovered groups.
- Basic reproduction number R0: the average number of secondary infections caused by one case in a fully susceptible population; an outbreak grows only if R0 > 1.
- Outbreak (final) size Ω: the fraction of the population eventually infected.
- Final-size equation: a transcendental equation (one that cannot be solved by ordinary algebra) that Ω satisfies; Kermack and McKendrick gave an approximation valid only near the threshold R0 = 1.
- Logarithmic mean and inequalities between means: a special average of two numbers, and known ordering relations between different averages, used here to bound Ω.
- Age-structured model: a model that tracks different age groups with different contact patterns. · level: research-level

<details><summary>Original abstract</summary>

The final size of an epidemic outbreak in susceptible-infected-recovered (SIR) models is given by the solution of a transcendental equation, for which Kermack and McKendrick derived an approximation that is only valid close to the epidemic threshold. Here, we show that this equation can be expressed in terms of a logarithmic mean, so that classical inequalities between means yield closed-form bounds on the outbreak size $\Omega$ as a function of the basic reproduction number $R_0$. The simplest of them is the lower bound $\Omega=1-1/R_0^2$, which comes with a maximum relative error of 6% for any $R_0>1$, while sharper inequalities confine the outbreak size to an interval whose width is about 1% of its value. Based on the simplest bound, we find that the relative reduction in outbreak size is given by $(R_0^2-R_e^2)/[R_e^2(R_0^2-1)]$ when the reproduction number is decreased from $R_0$ to $R_e$, for instance, due to mitigation measures. This heuristic is accurate to within three percentage points for $R_0\leq5$. We demonstrate that it remains accurate for a more complex, COVID-19-like disease model in an age-structured population that was calibrated with contact data of eight countries, where it slightly underestimates the reduction, which means that mitigation measures would be at least as effective as predicted. Using the same approximations of the logarithm, we further obtain closed-form solutions for the temporal evolution of an outbreak that yield the time of maximum prevalence with a relative error below 0.2%. Our results may be useful for quick first estimates in rapidly evolving situations.

</details>

## Epidemiology

### [Adjusting for premorbid differences partly attenuates the association between traumatic brain injury and dementia: a prospective cohort study in UK Biobank](https://www.medrxiv.org/content/10.64898/2026.12.14.26370409v1)
*Alabdulsalam, A.; West, S.; Kirkwood, M. L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.14.26370409 v1 · relevance 0.12

- **In one sentence**: In UK Biobank, a large prospective cohort, adjusting for pre-injury demographic, lifestyle and health differences reduced the hazard ratio linking prior traumatic brain injury to later all-cause dementia from 2.00 to 1.68 (a 32% attenuation).
- **In plain words**: Head injuries are linked to a higher later risk of dementia, but people who suffer them may already differ from others before the injury. This study checked whether factors such as deprivation, obesity, depression and risk-taking, which also predict head injury, explain part of that link. They did: after accounting for these factors, the estimated extra dementia risk dropped by about a third, though a meaningful association remained.
- **Why it matters**: It suggests that some of the apparent dementia risk after head injury may reflect pre-existing differences rather than the injury itself, which matters for how research on brain health after injury is designed. The authors also note that these shared risk factors could be targets for prevention, though the study does not test any intervention.
- **Background needed**: - Traumatic brain injury (TBI): damage to the brain from a blow or jolt to the head; here identified from hospital records, so milder injuries not seen in hospital are missed.
- Dementia: a group of conditions causing progressive memory and thinking decline.
- UK Biobank: a large UK health study that follows about half a million adults over time and links them to hospital and health records.
- Cohort study: following a group forward in time to see who develops an outcome.
- Hazard ratio (HR): a comparative risk measure; HR 2 means roughly twice the rate of the outcome over the follow-up period.
- Confounding/adjustment: statistically accounting for other factors that differ between groups so they do not distort the comparison.
- Attenuation: a weakening of an estimated association once other factors are included.
- Limits noted by authors: hospital-only TBI detection, and a cohort healthier and less deprived than the general UK population. · level: research-level

<details><summary>Original abstract</summary>

Background: Traumatic brain injury (TBI) is consistently associated with later dementia. People who sustain TBI may differ from those who do not, before any injury. However, to date, little attention has been paid to the role that various demographic, lifestyle and wider health factors might contribute to an individual's risk of TBI and, in turn, whether these might play a part in the reported association between TBI and dementia. Methods and findings: In UK Biobank we tested 13 baseline sociodemographic, lifestyle, health, cognitive, personality and mental health variables as predictors of incident hospital-recorded TBI (ICD-10 codes), using Cox regressions individually adjusted for baseline age and sex, then a fully-adjusted multivariable model. Thereafter, in participants aged [&ge;]55 years, we tested for association between pre-baseline TBI and incident all-cause dementia, before and after adjustment for the TBI predictors. Of 500,130 participants (mean age 56.5 years; 45.5% male), 5,895 (1.18%) had a hospital-recorded TBI during a median 13.6 years of follow-up. Most predictors increased TBI risk, and most of these were also dementia risk factors: deprivation, obesity, neuroticism, lower educational attainment, slower reaction time, cardiometabolic medication use and depression. The largest associations for TBI risk were for depression (hazard ratio [HR] 2.09, 95% CI 1.92-2.28), male sex (HR 1.49, 95% CI 1.41-1.57), cardiometabolic medication use (HR 1.48, 95% CI 1.40-1.56) and self-reported risk-taking (HR 1.25, 95% CI 1.18-1.33), all of which remained significant in the multivariable model (all P<0.001). Degree-level education was protective in males only (HR 0.77, 95% CI 0.71-0.83). Among older participants ([&ge;]55 years), 8,992/307,741 (2.92%) developed all-cause dementia. Pre-baseline TBI was associated with dementia (HR 2.00, 95% CI 1.57-2.54). However, adjustment for significant TBI predictors attenuated this to HR 1.68 (95% CI 1.22-2.32) - a 32% reduction. Limitations include hospital-based TBI ascertainment, which misses milder injuries, and a cohort that is healthier and less deprived than the general UK population. Conclusions: These data suggest that approximately one-third of the excess dementia risk following TBI might be attributable to various demographic, lifestyle and wider health variables that are common risk factors for both TBI and dementia. Given this, studies exploring brain health after TBI should consider premorbid differences, which might also present targets for intervention.

</details>

### [Erythrocyte delta-6 desaturase index and PREVENT-predicted 10-year heart failure risk: NHANES 2021-2023](https://www.medrxiv.org/content/10.64898/2026.12.11.26370286v1)
*Yu, B.; Cheng, Z.; Chen, G. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370286 v1 · relevance 0.11

- **In one sentence**: A cross-sectional NHANES 2021-2023 analysis (n=3,831, adults 30-79 without prior cardiovascular disease) reporting that a higher erythrocyte D6D index (DGLA/LA ratio) was associated with higher PREVENT-estimated 10-year heart failure risk, with the caveat that no heart failure events were observed.
- **In plain words**: This study looks at a blood marker of how the body processes certain fats and whether it tracks with a calculated estimate of future heart failure risk. Using a large national US health survey, the researchers found that people with a higher marker ratio tended to have a higher estimated 10-year risk. The link was modest, and the study did not follow people to see who actually developed heart failure.
- **Why it matters**: Fatty acid metabolism is a plausible route into heart disease, so a blood marker linked to estimated risk is worth watching. The authors state that prospective studies with observed heart failure events are needed to show whether the marker adds prognostic value beyond established risk factors.
- **Background needed**: - Heart failure: a condition where the heart cannot pump blood efficiently as well as it should.
- PREVENT equations: a published American Heart Association tool that estimates a person's chance of developing cardiovascular disease, including heart failure, over 10 years from standard risk factors. It is a calculated estimate, not an observed outcome.
- Erythrocyte D6D index: the ratio of two fatty acids in red blood cells, dihomo-gamma-linolenic acid (DGLA) to linoleic acid (LA). It is used as a rough marker of how an enzyme (delta-6 desaturase) processes fats.
- NHANES: the US National Health and Nutrition Examination Survey, a nationally representative health survey, here analyzed with survey weights.
- Cross-sectional: data collected at one point in time, so it shows association, not cause or future outcome.
- hsCRP: high-sensitivity C-reactive protein, a blood marker of inflammation. Adding it reduced the association somewhat, suggesting inflammation may account for part of it. · level: research-level

<details><summary>Original abstract</summary>

Background The association between the erythrocyte delta-6 desaturase (D6D) index, a marker of fatty acid metabolism, and calculated heart failure (HF) risk remains unclear. Methods We conducted a cross-sectional analysis of 3,831 adults aged 30-79 years without prevalent cardiovascular disease in the National Health and Nutrition Examination Survey (NHANES), August 2021-August 2023. The erythrocyte D6D index was the ratio of dihomo-{gamma}-linolenic acid (DGLA) to linoleic acid (LA). Ten-year HF risk was estimated using the Predicting Risk of Cardiovascular Disease EVENTs (PREVENT) base equations. Survey-weighted linear regression and restricted cubic splines were used to assess associations of ln(D6D) with logit-transformed risk, with adjustment for age, sex, race and ethnicity, education, poverty-to-income ratio, alcohol use, and physical activity. Results The survey-weighted mean age was 51.2 years, and 52% were women. After adjustment, each 1-unit increase in ln(D6D) was associated with higher logit-transformed predicted risk ({beta}=0.31, 95% CI, 0.19-0.42; P<0.001). Compared with the lowest quartile, the highest D6D quartile had higher logit-transformed risk ({beta}=0.18, 95% CI, 0.11-0.26; P for trend<0.001). The corresponding adjusted difference on the untransformed risk scale was 0.32 percentage points (95% CI, 0.004-0.63). There was no statistical evidence of nonlinearity (P=0.514). Higher DGLA and lower LA were each associated with higher predicted risk. Additional adjustment for high-sensitivity C-reactive protein (hsCRP) reduced the D6D coefficient to 0.14 (95% CI, 0.03-0.24). Conclusions Higher erythrocyte DGLA/LA was associated with higher PREVENT-predicted 10-year HF risk. Prospective studies with observed HF events are needed to determine its prognostic value beyond established risk factors.

</details>

## Infectious diseases

### [Brazilian clinicians' perspectives on bacteriophage therapy for bacterial infections: awareness, acceptance, and implementation requirements](https://www.medrxiv.org/content/10.64898/2026.12.14.26370421v1)
*Sousa, C. E. M. d.; Silva-Junior, E. J. d.; Carvalho, L. M. d. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370421 v1 · relevance 0.08

- **In one sentence**: A cross-sectional online survey of 319 Brazilian clinicians found that awareness of bacteriophage therapy varied sharply by specialty, and that among aware respondents, clinical evidence, funding, and production infrastructure were the main perceived requirements for implementation.
- **In plain words**: This study asked Brazilian doctors and other clinicians how much they know about using viruses that infect bacteria (phages) as treatment for hard-to-cure infections. About half had heard of it, and infection specialists were far more likely to know about it than other doctors. Most of those who knew about it said they would consider using it, but they wanted more clinical proof, funding, and production facilities first.
- **Why it matters**: Phage therapy is being discussed as one possible response to antibiotic-resistant infections, so whether clinicians are willing to use it affects whether it could reach patients. The findings come from one country and a self-selected online survey, so they describe perceptions rather than how phage therapy would actually work in practice.
- **Background needed**: - Bacteriophages (phages): viruses that infect and kill specific bacteria; they do not affect human cells.
- Antimicrobial resistance: when bacteria evolve to survive common antibiotics, making infections harder to treat.
- Cross-sectional survey: a one-time questionnaire given to a group at one point in time; it shows what people report, not cause and effect.
- Chi-square / Fisher's exact tests: standard statistical tests for comparing proportions between groups.
- Diabetic foot infections, prosthetic device infections: examples of hard-to-treat infections where phage therapy was seen as a possible use.
- Awareness was self-reported, and the 99.4% willingness figure applies only to the 167 respondents who were already aware. · level: introductory

<details><summary>Original abstract</summary>

Background: Bacteriophage therapy has gained renewed attention as a potential strategy against antimicrobial-resistant bacterial infections. However, its clinical implementation depends partly on healthcare professionals' awareness and acceptance. Objectives: To assess Brazilian clinicians' awareness and perceptions of bacteriophage therapy and identify perceived requirements for its clinical implementation. Methods: A cross-sectional online survey was conducted among Brazilian clinicians between July and August 2024. The questionnaire assessed professional characteristics, awareness, willingness to consider phage therapy, potential clinical indications, and perceived implementation requirements. Associations were evaluated using chi-square or Fisher's exact tests, as appropriate. Results: Among 319 clinicians from all five geographical regions of Brazil, 167 (52.4%) reported previous awareness of bacteriophage therapy. Awareness was significantly higher among infectious disease specialists than among clinicians from other specialties (96.0% vs 44.2%; P < 0.001). Among previously aware respondents, 166/167 (99.4%) expressed willingness to consider bacteriophage therapy when clinically indicated. The most frequently identified potential indications were diabetic foot infections (51.5%), skin infections (39.5%), and prosthetic and orthopaedic device infections (26.3%). Within this subgroup, additional clinical evidence (76.0%), financial investment (38.3%), and phage-production infrastructure (30.5%) were the leading perceived implementation requirements. Conclusions: Awareness of bacteriophage therapy varied across medical specialties and professional backgrounds. Despite high willingness to consider its clinical use among previously aware respondents, important scientific and organisational requirements were identified. These findings may inform professional education, research priorities, and discussions on the potential integration of phage therapy into healthcare in Brazil.

</details>

### [Improving patient-centered communication and antibiotic use with information sheets for acute respiratory tract infections: study protocol for a pragmatic cluster randomized trial in Danish general practice (INFO-ARTI).](https://www.medrxiv.org/content/10.64898/2026.12.14.26370398v1)
*Eggers-Kaas, L.; Jarboel, D. E.; Mygind, A. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370398 v1 · relevance 0.08

- **In one sentence**: This is a study protocol for a planned pragmatic cluster-randomized trial in Danish general practice testing whether three patient information sheets for acute respiratory tract infections reduce antibiotic prescribing at the first consultation and improve patient-centered communication.
- **In plain words**: Doctors in Denmark prescribe many antibiotics for common infections of the throat, sinuses and airways, and antibiotics do not work against viral infections, so unnecessary use fuels drug resistance. This paper describes a plan to test whether handing patients one of three written information sheets (for sore throat, sinus infection, or bronchitis) during the visit lowers the share of patients given antibiotics. The text is a protocol, so it describes the design rather than reporting results.
- **Why it matters**: Antibiotic resistance is a growing concern, and general practice accounts for most antibiotic prescriptions in Denmark, so a low-cost communication tool could matter if it works. The text does not yet show any outcome, so its value depends on the trial results, which are not reported here.
- **Background needed**: - Antimicrobial resistance: bacteria becoming harder to treat as antibiotics are used, including when they are not needed.
- Acute respiratory tract infections (ARTIs): common short-term infections of the throat, sinuses and bronchial tubes, mostly viral.
- General practice: the family doctor system that handles most first-contact care; in Denmark it accounts for about 75% of antibiotic prescriptions.
- Patient-centered communication: a consultation style that involves the patient in weighing benefits and risks of treatment.
- Cluster-randomized trial: whole practices (clusters), not individual patients, are randomly assigned to the intervention or to usual care; this is a 1:1 allocation.
- Study protocol: a plan published before the trial results are known, which fixes the aims and methods. · level: intermediate

<details><summary>Original abstract</summary>

Abstract Background Facing a post-antibiotic era in which antibiotics will no longer be effective against bacterial infections, identifying strategies to reduce antibiotic use becomes critical, given that any use contributes to the development of antimicrobial resistance. In Denmark, general practice is responsible for about 75% of antibiotic prescriptions, with acute respiratory tract infections (ARTIs) consisting one of the most common indications. Patient-centered communication has shown potential to reduce antibiotic prescribing for ARTIs. To support patient-centered communication, when managing ARTIs, three information sheets have been developed. The information sheets can be used when patients present in general practice with symptoms of acute pharyngotonsillitis, acute rhinosinusitis or acute bronchitis. The primary aim of this project is to assess the impact of introducing three information sheets on the proportion of antibiotics prescribed during the initial consultation for patients presenting with symptoms of ARTI in Danish general practice. Secondary, we aim to evaluate the effects on patient-centered communication. Methods This protocol outlines a pragmatic, two-arm, parallel-group, cluster-randomized trial. Patients will be recruited from Danish general practice, which will be randomized in a 1:1 allocation to either the intervention group, receiving the information sheets, or the control group receiving usual care. Eligible participants are individuals aged [&ge;]18 years who present with symptoms of ARTI in general practice. Discussion The project has the potential to facilitate patient-centered communication regarding the benefits and risks of antibiotic treatment for ARTIs, thereby increasing awareness of the consequences associated with excessive antibiotic use. This may ultimately support healthcare professionals, in collaboration with their patients, in making more informed decisions regarding antibiotics in the future. Trial registration ClinicalTrials.gov: NCT07383350. Registered 01.26.2026. Medical Research Ethics Committee, Denmark: 16-0500-9/16-0500-34. Keywords Acute respiratory tract infections, Antibiotics, General practice, Patient-centered communication, Information sheets.

</details>

## Public and global health

### [Examining the 'last mile of non-institutional deliveries in India: An analysis of state-level trends across three rounds of the National Family Health Survey (NFHS-4 to NFHS-6)](https://www.medrxiv.org/content/10.64898/2026.12.14.26370402v1)
*Ghoshal, R.; Patil, P.; Kaur, J. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.14.26370402 v1 · relevance 0.06

- **In one sentence**: An ecological analysis of three National Family Health Survey rounds (NFHS-4 to NFHS-6) that tracks state-level changes in non-institutional (home) deliveries across 34 Indian states and union territories, using percentage-point changes, coefficients of variation and Spearman rank correlations.
- **In plain words**: Across India, the share of births that happen outside health facilities fell from about 21% to under 10% over roughly a decade. The study looks at how this drop differed from state to state, and finds the decline slowed in the most recent survey round, with a few states even rising. It also finds that the states with the most home births have stayed largely the same over time.
- **Why it matters**: Reaching the last group of women who still give birth outside health facilities may need different approaches than the broad programmes that raised hospital births overall. The paper frames home births as a marker of residual inequity, though its evidence is descriptive survey data and it does not test why these gaps persist.
- **Background needed**: - Institutional delivery: a birth in a health facility such as a hospital or clinic, as opposed to at home or elsewhere.
- National Family Health Survey (NFHS): a large, periodic household survey run across India that reports health indicators by state.
- Percentage-point change: the arithmetic difference between two percentages (e.g., 21% to 10% is an 11-point fall).
- Coefficient of variation: a measure of spread relative to the average; a rising value means states differ more in proportion to their averages.
- Spearman's rank correlation (rho): a score from -1 to 1 showing how similarly states are ordered across two time points; 0.956 means the ordering barely changed.
- Ecological study: analyses data aggregated at group level (here, states), so it cannot establish individual-level causes. · level: intermediate

<details><summary>Original abstract</summary>

India has made substantial progress in expanding institutional delivery coverage through financial incentives, improvements in healthcare infrastructure and community-based interventions. However, the persistence of non-institutional deliveries, despite several national maternal health programmes, raises questions about residual inequities in access to maternity care. This study examines the magnitude and direction of changes in the prevalence of non-institutional deliveries across Indian states and union territories over the past decade, identifying geographical variations in progress and areas requiring policy and programmatic prioritisation. This ecological study analysed data from three rounds of the National Family Health Survey (NFHS-4, 2015-16; NFHS-5, 2019-21; and NFHS-6, 2023-24), covering 34 geographically comparable states and Union Territories. Descriptive statistics, percentage-point changes, coefficients of variation and Spearmans rank correlations were used to examine changes in the prevalence of non-institutional deliveries, geographical disparities and the consistency of state-level rankings over time. The national prevalence of non-institutional deliveries declined from approximately 21% in NFHS-4 to below 10% in NFHS-6. However, the magnitude and pace of reduction varied considerably across states, with most recording a slower decline between NFHS-5 and NFHS-6. A few states, including Kerala, Rajasthan and Madhya Pradesh, recorded increases in the latest round. Nagaland consistently recorded the highest prevalence of non-institutional deliveries across all three rounds (67.0%, 54.3% and 37.8%), while Arunachal Pradesh achieved the largest overall reduction of 36 percentage points. The equal-state mean prevalence declined from 18.5% to 8.1%. Although absolute geographical variation narrowed, relative variation increased, with the coefficient of variation rising from 83.6% to 110.2%. Relative state rankings remained remarkably consistent across survey rounds (Spearmans {rho}=0.956 between NFHS-4 and NFHS-6), indicating the persistence of relative geographical disparities despite substantial improvements in overall coverage. The slowing pace of reduction and the persistence of geographical disparities suggest that the last mile of institutional delivery coverage presents a potentially different and more complex public health challenge than that addressed by earlier coverage expansion efforts. Non-institutional deliveries should be considered a potential marker of residual inequity, requiring geographically differentiated, integrated and context-responsive interventions rather than a uniform programme response. Policy priorities include reassessing the adequacy of existing maternal health schemes, allocating resources proportionate to disadvantage, strengthening functional service provision and financial protection, and ensuring respectful and culturally acceptable maternity care. Progress towards universal institutional delivery coverage must be assessed not only through aggregate improvements in service utilisation but also through reductions in persistent inequities in access to safe, quality maternity care, while respecting womens agency and informed choices to not access the institutional for a delivery.

</details>

### [Estimated Impact of Medicaid Work Requirements on Overdose Deaths and Costs: A Simulation Modeling Study](https://www.medrxiv.org/content/10.64898/2026.12.14.26370435v1)
*Chatterjee, A.; Zwick, H.; Vititow, J. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.14.26370435 v1 · relevance 0.06

- **In one sentence**: A state-transition simulation study projecting how Medicaid work requirements could change medication use for opioid use disorder, fatal overdoses, and costs in the US overall and in Massachusetts and Kentucky.
- **In plain words**: Medicaid is the public health insurance program for low-income Americans, and some states may require enrollees to work or meet similar activity rules to keep coverage. This study used a computer model of people who use opioids and are on Medicaid to estimate what would happen if those rules caused coverage losses. The authors project that, in the first year, time spent on medications for opioid use disorder would drop about 20% and overdose deaths and costs would rise compared with a scenario without the rules.
- **Why it matters**: Medicaid is the largest single payer for medications that reduce overdose risk, so coverage rules could affect overdose deaths at scale. The paper's results depend on modeling assumptions, so they are projections rather than observed outcomes, and the authors note limited high-quality data for other states.
- **Background needed**: - Medicaid: a joint federal-state health insurance program for people with low incomes.
- Work requirements: rules that would condition Medicaid coverage on work, training, or similar activity, with exemptions for some people.
- Opioid use disorder (OUD): a medical condition involving problematic opioid use.
- Medications for OUD (MOUD): treatments such as buprenorphine, methadone, and naltrexone that reduce overdose risk.
- State-transition simulation: a model that moves a synthetic population between health states (for example, on treatment, off treatment, died) over time, using assumed rates.
- Sensitivity analysis: rerunning the model with different assumptions to see how much the conclusions depend on them.
- Carceral costs: costs tied to incarceration and the justice system. · level: intermediate

<details><summary>Original abstract</summary>

Question: How will Medicaid work requirements affect access to medications for opioid use disorder, overdose deaths, and costs? Findings: In the first year after work requirement implementation, a simulation model predicted a 20% decrease in person-time on medications and 2,147 additional overdose deaths among Medicaid enrollees, compared to a modeled scenario without work requirements. Modeled costs were 2% higher. In sensitivity analyses, states could reduce but not eliminate excess overdose deaths and costs under work requirements. Meaning: States and health systems should pursue strategies to support Medicaid enrollment to mitigate projected increases in overdose deaths and costs resulting from work requirements. Abstract (299/350) Importance: Overdose contributes substantially to mortality in the US, though medications for Opioid Use Disorder decrease overdose death risk. Medicaid is the largest single payer of coverage for individuals on medications for Opioid Use Disorder (MOUD). Work requirements for Medicaid coverage and associated coverage losses may decrease access to medications for Opioid Use Disorder access. Objective: To estimate the impact of Medicaid work requirements on overdose mortality and health care and carceral costs. Design: Population-based state-transition simulation modeling Setting: United States (n=1,939,088), Massachusetts (n=95,827), Kentucky (n=78,150) Participants: Population using opioids and enrolled in Medicaid as of January 2026. Interventions: We modeled two scenarios: (1) No work requirements and (2) implementation of federal work requirements. We included sensitivity analyses across a range of coverage loss scenarios. Measurements: Person-time on MOUD, fatal overdoses, and healthcare costs over 1- and 5-year time horizons. Results Over five years of work requirements in Massachusetts, we projected a 43.6% decline in time on MOUD, 1,009 additional fatal overdoses (+18.6%) and $237 million in additional costs (+2.5%). In Kentucky, we estimated a 31.8% decline in time on MOUD, 409 additional fatal overdoses (+8.9%), and $91 million in additional costs (+1.1%). In exploratory national analyses, we estimated a 30.3% decline in time on MOUD, 15,618 additional fatal overdoses (+12.4%), and $1.7 billion in additional costs (+0.9%). Improved state-level exemption verification to reduce coverage loss is projected to mitigate mortality increases, but mortality and costs were higher under work requirements in all modeled scenarios. Limitations: A lack of high-quality data for additional states and jurisdictions Conclusions: Medicaid work requirements will likely increase overdose deaths and societal costs of the opioid use epidemic. States can mitigate those impacts by making it easier for eligible individuals with OUD to qualify for exemptions to work requirements. Funding: National Institutes of Health

</details>

## Psychiatry and neurology

### [Aperiodic neural activity predicts the effect of dopaminergic medication on Parkinson's disease symptom laterality](https://www.medrxiv.org/content/10.64898/2026.12.14.26370410v1)
*Amato, L. G.; Angiolelli, M.; Gallo, E. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.14.26370410 v1 · relevance 0.16

- **In one sentence**: In 20 Parkinson's patients scanned with resting MEG both on and off dopaminergic medication, the directional asymmetry of aperiodic activity in avalanche transition matrices is reported to track contralateral symptom intensity, symptom laterality, and medication-related changes in laterality.
- **In plain words**: Parkinson's disease often affects one side of the body more than the other, and it is not well understood what happens in the brain to cause this or how medication shifts it. The researchers recorded resting brain magnetic activity from 20 patients, once with their medication and once without, and looked at the non-repeating background part of the signal and how bursts of activity seem to travel between regions. They report that the direction of this travel was linked to which side of the body had stronger symptoms, and that changes in this pattern after medication predicted how medication changed that imbalance, with 88% accuracy.
- **Why it matters**: The paper links a measurable brain-signal pattern to a clinical feature (side-specific symptoms) and to treatment response, which could matter for tracking medication effects. The text gives only a summary, so the strength of the findings, the size of the prediction test, and whether the results generalise are not clear from it.
- **Background needed**: - Parkinson's disease: a brain disorder causing movement problems such as tremor and stiffness, often starting on one side of the body.
- Dopaminergic medication: drugs such as levodopa that boost the brain chemical dopamine; "ON" and "OFF" here mean with and without the drug.
- MEG (magnetoencephalography): a scanner that records the tiny magnetic fields produced by brain activity, with no injection or surgery.
- Resting-state recording: brain activity recorded while the person lies still and does nothing.
- Aperiodic activity: the irregular, non-rhythmic background of brain signals, as opposed to clear oscillating rhythms.
- Neuronal avalanches: brief cascades of activity that spread through brain networks.
- Avalanche transition matrix: a table counting how often an avalanche in one region is followed by one in another; an asymmetric table suggests a preferred direction of spread.
- Hemispheres and laterality: the left and right halves of the brain, and the left-right imbalance of symptoms.
- Correlation (rho): a measure of how closely two quantities move together, from -1 to 1. · level: research-level

<details><summary>Original abstract</summary>

Motor-symptom laterality is a defining clinical feature of Parkinson's disease, yet its neurophysiological basis and its reconfiguration by dopaminergic treatment remain poorly characterized. Here we quantify intra- and interhemispheric imbalances in the aperiodic components of resting-state MEG recordings, acquired from 20 patients with Parkinson's disease under both ON and OFF dopaminergic medication. The directional propagation bias of aperiodic neural activity was measured as the asymmetric component of Avalanche Transition Matrices (ATMs). We show that intrahemispheric ATM propagation asymmetry across subcortical and cortical connections correlates with contralateral symptom intensity (rho = 0.75, p < 0.0001), while interhemispheric asymmetry correlates with symptom laterality (i.e., right-left symptom imbalance: rho = 0.62, p < 0.0001). Moreover, medication-induced changes in ATM asymmetry between left occipital and right frontal regions predicted how medication impacted symptom laterality with 88% accuracy. These results demonstrate that ATM asymmetry encodes individual-level predictive information about symptom lateralization and dopaminergic treatment response.

</details>

### [When Breathing Loses Its Rhythm: Exercise Unmasks Ventilatory Instability After Stroke](https://www.medrxiv.org/content/10.64898/2026.12.11.26370289v1)
*Engler, A.; Vidoni, E. D.; Vetter, E. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370289 v1 · relevance 0.13

- **In one sentence**: In a secondary analysis of baseline graded treadmill tests from 48 people with chronic stroke, one-third showed oscillatory breathing during exercise, including 8 with patterns consistent with exercise oscillatory ventilation (EOV) and no documented heart failure.
- **In plain words**: Some people who have had a stroke showed an irregular, surging breathing pattern while walking or cycling on a treadmill test. Researchers reviewed breath-by-breath recordings from 48 stroke survivors taking part in a clinical trial and rated each person's breathing pattern. About one in three showed this irregular pattern, and the people with the strongest form had no known heart failure, which usually causes it.
- **Why it matters**: Breathing instability during exercise is linked to poor outcomes in heart failure, so finding it after stroke could matter for exercise tolerance and rehabilitation. The link is still unproven: the study is small, descriptive, and has no comparison group, and the text itself says the question needs further study.
- **Background needed**: - Stroke damages brain tissue, and the brain areas that control breathing can be affected.
- Graded exercise testing measures how the heart, lungs, and muscles respond as effort increases on a treadmill.
- Breath-by-breath data records each breath's volume and timing during the test.
- Oscillatory breathing means breathing that rises and falls in a repeating, unstable cycle instead of a steady rhythm.
- Exercise oscillatory ventilation (EOV) is the strongest form of this pattern; it is known mainly in heart failure.
- Ratings were made by three investigators who scored the tracings independently, with agreement by at least two.
- Results are descriptive only: the paper reports percentages and group comparisons without statistical testing described in the text, and it includes deaths at one site (2 of 4 with EOV), whose cause is not explained in the text. · level: research-level

<details><summary>Original abstract</summary>

Background: Exercise oscillatory ventilation (EOV) is a manifestation of ventilatory instability associated with adverse clinical outcomes in heart failure. Clinical and preclinical evidence suggests that stroke can disrupt respiratory regulation. However, the temporal characteristics of ventilation during exercise after stroke remain poorly understood. We sought to identify and characterize patterns of oscillatory breathing (OB) during exercise after stroke and describe accompanying clinical, physiological, and functional characteristics. Methods: This secondary analysis included raw breath-by-breath data from baseline graded exercise testing in 48 individuals with chronic stroke enrolled in a multicenter randomized clinical trial. Three investigators, blinded to one another's ratings, independently evaluated ventilatory tracings obtained during symptom-limited graded treadmill exercise testing. Ventilatory patterns were classified as no OB, intermediate OB, or EOV based on agreement between at least two investigators. Characteristics across groups were examined using descriptive statistics. Results: OB was identified in 16 participants (33.3%), including 8 with intermediate OB and 8 with EOV. No participants had documented heart failure. Among participants with available lesion location data (n=45), cortical involvement was more frequent in those with OB than without OB (80.0% versus 36.7%). Peak oxygen uptake and peak ventilatory measures were generally comparable, but participants with EOV exhibited poor ventilatory efficiency, while those with intermediate OB and EOV demonstrated lower mean walking capacity than those without OB. At one site, deaths occurred in 2 of 4 participants with EOV. Conclusions: Oscillatory breathing during exercise was identified in one-third of individuals with chronic stroke, including ventilatory patterns consistent with EOV in the absence of documented heart failure. These findings extend preclinical observations of respiratory dysfunction after stroke to the clinical exercise setting. Whether ventilatory instability represents an underrecognized consequence of neurological injury with implications for exercise tolerance, stroke rehabilitation, and walking function warrants further investigation.

</details>

## Oncology

### [Integrated genomic and transcriptomic profiling of advanced early-onset colorectal cancer](https://www.medrxiv.org/content/10.64898/2026.12.14.26369294v1)
*Zuljan, E.; Alampalli, S. V.; Serbetci, O. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.14.26369294 v1 · relevance 0.07

- **In one sentence**: Multi-omic comparison (exome/genome sequencing plus RNA-seq) of advanced early-onset versus late-onset sporadic colorectal cancer, finding few overall differences but distinct TP53 clonality, chromosome 17 loss timing, ploidy, HRD and WGD patterns in early-onset tumors.
- **In plain words**: Bowel cancer is being diagnosed more often in people under 50 in wealthier countries, and the reasons are not well understood. This study looked at the genetic and gene-activity profiles of tumors from younger patients with advanced disease and compared them with tumors from older patients. Overall the two groups looked very similar, but the younger patients' tumors differed in a few specific ways, such as when a key cancer gene (TP53) was damaged and how many chromosome copies the cells carried.</plain>
<parameter name="why">Early-onset bowel cancer is a growing concern, and the paper suggests that its differences may lie in how tumors evolve (timing of TP53 damage, chromosome loss, genome doubling) rather than in a large set of new mutations. These are associations from sequencing data, so they point to hypotheses about causes and treatment response rather than established explanations.</why>
<parameter name="background">- Early-onset colorectal cancer (EO-CRC): diagnosed in adults under about 50; late-onset (LO-CRC) is the older group.
- Sporadic: arising from acquired mutations, not inherited syndromes; the cohort was almost entirely sporadic.
- MSS (microsatellite stable): tumors without the DNA-repair defect that marks a different subtype.
- Exome/genome/RNA sequencing: reading DNA protein-coding regions, whole DNA, or the RNA messages showing which genes are active.
- Clonality and subclonal mutations: whether a mutation is present in nearly all tumor cells (early, clonal) or only some (later, subclonal).
- Ploidy and whole-genome duplication (WGD): how many sets of chromosomes a cell carries; WGD is a doubling of the whole genome.
- Homologous recombination deficiency (HRD): a defect in repairing DNA double-strand breaks, which can matter for treatment choice.
- Mutational signatures (e.g., SBS8, SBS17, SBS93): recognizable patterns of DNA changes that hint at the processes that caused them.
- Consensus molecular subtypes (CMS): standard gene-expression-based classes of colorectal cancer.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Background: Incidence rates of sporadic colorectal cancer in young adults (early-onset, EO-CRC) are rising in high-income countries. The underlying causes and molecular profiles of EO-CRC remain insufficiently defined. Methods: We analyzed RNA-sequencing and whole-exome or whole-genome sequencing data in a large cohort of recurrent/metastatic, early-onset and almost exclusively sporadic colorectal cancer patients enrolled in a national precision oncology program (NCT/DKTK MASTER). Three published CRC sequencing cohorts (n=569, n=1063, n=1099) were used to compare the molecular landscape of EO-CRC (n=169) with late-onset colorectal cancer (LO-CRC, n=1681). Results: No major differences between MSS-EO-CRC and MSS-LO-CRC were observed with regards to mutational profiles, tumor mutational burden, copy number alterations and gene expression profiles, including consensus molecular subtypes. Mutational signatures revealed a prevalence in mutational signatures related to ageing and damage by ROS in both EO-CR and LO-CRC cohort, while other signatures such as SBS8, SBS17 and SBS93 were enriched in EO-CRC. In-depth analyses revealed distinct clonality patterns in TP53 mutations, with more frequent subclonal TP53 mutations in LO-CRC and more clonal TP53 mutations in EO-CRC. Similarly, the loss of chromosome 17, including TP53, appeared to be a preferentially early event in EO-CRC. Furthermore, significantly higher ploidy and a higher proportion of homologous recombination deficiency (HRD)-positive and whole-genome duplication (WGD)-positive tumors were observed in EO-CRC.

</details>

### [Integrated Systemic Inflammatory, Oxidative Stress, Lipid, Renal and Hepatic Biomarker Alterations in Nigerian Patients with Primary Lung Cancer: A Pilot Case-Control Study](https://www.medrxiv.org/content/10.64898/2026.12.13.26370374v1)
*Erinwusi, B. D.; Kayode, O.; Egwuenu, C. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.13.26370374 v1 · relevance 0.06

- **In one sentence**: A pilot case-control study measuring multiple blood markers of inflammation, oxidative stress, lipids, kidney and liver function in Nigerian patients with primary lung cancer compared with controls.
- **In plain words**: This small study looks at lung cancer in Nigeria and asks how the disease affects the body as a whole, not just the lungs. The researchers took blood tests that reflect inflammation, cell and tissue stress, fats in the blood, and how well the kidneys and liver are working. They report that the patients showed several abnormal patterns, including in these organ-function markers.
- **Why it matters**: Lung cancer data from sub-Saharan Africa are limited, so a study focused on Nigerian patients adds to a thin evidence base. The authors suggest the blood markers could eventually support cheaper monitoring in low-resource settings, but the text does not show that any test has been validated for this use.
- **Background needed**: - Case-control study: compares a group of patients with a group of healthy people to see which measurements differ.
- Pilot study: a small, early study meant to test methods and generate hypotheses, not to give firm answers.
- Systemic inflammation: a body-wide immune response that can be measured in blood.
- Oxidative stress: an imbalance between damaging reactive molecules and the body's defenses against them.
- Lipid markers: blood fats such as cholesterol and triglycerides.
- Renal and hepatic markers: blood measures of kidney and liver function.
- Primary lung cancer: cancer that begins in the lung rather than spreading there from elsewhere. · level: intermediate

<details><summary>Original abstract</summary>

Lung cancer cases are rising in Sub-Saharan Africa, yet there is a major gap in understanding how this disease affects the overall body chemistry in African patients. This study investigated the systemic impact of lung cancer by simultaneously assessing multiple blood markers related to inflammation, tissue damage, and organ function in Nigerian patients. Though a pilot study, the findings revealed that lung cancer triggers multiple bodily imbalances, including abnormal inflammatory responses, tissue stress, and critical dysfunction in vital organs. This research impacts the wider medical community by showing that lung cancer is a multi-system disease rather than just a localized lung issue. These insights could help clinicians in low-resource regions develop better, more accessible blood tests to monitor patient health and improve treatment strategies.

</details>

## Health informatics and medical AI

### [Large Language Models for Statistical Analysis in Electronic Health Record-Based Real-World Evidence Generation](https://www.medrxiv.org/content/10.64898/2026.12.11.26370269v1)
*Liu, L.; Su, E.; Wu, X. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.11.26370269 v1 · relevance 0.15

- **In one sentence**: The paper introduces BioStatLLM, a zero-shot prompting framework that guides large language models through statistical analysis of EHR-derived real-world evidence, and evaluates it against a baseline on 20 MIMIC-IV questions using a 130-point rubric.
- **In plain words**: Hospitals keep large amounts of patient records, and researchers want to use them to answer medical questions, but the statistics take expert time. This paper tests whether a carefully structured instruction to an AI language model can make it produce complete, reusable statistical analysis scripts. On 20 clinical questions drawn from a public hospital database, the structured approach did better than a plain AI baseline on statistical rigor and clear communication, but did worse on reproducibility, meaning the code was less likely to run cleanly and give the same results again.
- **Why it matters**: Automating statistics on health records could speed up evidence generation, so the question matters for medical AI. The text, however, reports only a small set of 20 questions with manual grading, so it shows promise rather than proving reliability for real clinical use.
- **Background needed**: - Real-world evidence (RWE): findings drawn from everyday clinical data, such as patient records, rather than from controlled trials.
- Electronic health records (EHRs): digital patient charts kept by hospitals.
- MIMIC-IV: a publicly available de-identified database of intensive care patient records, often used for research.
- Large language model (LLM): an AI system trained on text that can write code and prose from instructions.
- Zero-shot prompting: asking the model to do a task with written instructions only, without training examples.
- R Markdown: a document format that mixes R statistical code, its output, and explanatory text in one file; "knitting" it runs the code and produces a report.
- Reproducibility: whether someone else can rerun the analysis and get the same results.
- Statistical rigor: whether the right methods are chosen, assumptions checked, and uncertainty reported. · level: research-level

<details><summary>Original abstract</summary>

Large language models (LLMs) have the potential to automate statistical analysis for real-world evidence (RWE) generation from electronic health records. We developed BioStatLLM, a structured zero-shot prompting framework designed to guide LLMs through statistical method selection, assumption evaluation, effect estimation, uncertainty quantification, visualization, and interpretation. We evaluated BioStatLLM against a baseline LLM on 20 clinically grounded statistical questions derived from the MIMIC-IV dataset on generating complete R Markdown analysis files. We knitted the R Markdown files and manually evaluated using a prespecified 130-point rubric covering reproducibility, statistical rigor, and communication. Results show that BioStatLLM outperformed the baseline LLM on all questions on statistical rigor and communication while underperforming on reproducibility. These findings demonstrate that BioStatLLM can substantially improve the rigor and transparency of LLM-generated statistical analyses for EHR-based RWE generation, while highlighting the need to jointly optimize executable reproducibility for reliable end-to-end automation.

</details>

### [Geometric Signatures in Electronic Health Records Reveal Undiagnosed Hypermobile Ehlers-Danlos Syndrome](https://www.medrxiv.org/content/10.64898/2026.12.14.26370425v1)
*Kauffman, J.; Gelman, S.; Van Vleck, T. T. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.14.26370425 v1 · relevance 0.11

- **In one sentence**: A health-record study estimates hypermobile Ehlers-Danlos syndrome (hEDS) prevalence by modeling whole-record patterns, validated partly by chart review, and finds diagnosed counts likely understate the condition about threefold.
- **In plain words**: Hypermobile Ehlers-Danlos syndrome is a hereditary connective-tissue condition with no simple blood or genetic test, so doctors often miss it and published counts vary tenfold. The authors trained a model on the full medical records of a large sample of patients (about 275,000 from a health system of 1.4 million) to spot patterns suggesting the condition, without relying on existing diagnoses. Chart reviews confirmed hEDS in 4 of 10 sampled charts the model flagged among undiagnosed patients, close to the 3.7 the model predicted.
- **Why it matters**: If the estimates hold, many people with this condition are unrecognized, which bears on clinical care, research funding and resource planning. The method may also apply to other conditions that lack a diagnostic test, but the text does not test that, and the national figure depends partly on published data combined with the health-system estimate.
- **Background needed**: - Ehlers-Danlos syndromes are inherited disorders of connective tissue, the material that supports joints, skin and organs.
- Hypermobile type (hEDS) is diagnosed mainly from clinical signs and symptoms such as joint instability and chronic pain; no validated genetic test exists.
- Electronic health records (EHRs) are digital medical charts; "whole-record representations" means the model summarizes everything in a chart rather than a few codes.
- Prevalence is the share of a population with a condition at a given time.
- A "credible interval" is the Bayesian analogue of a confidence interval: a range the model considers plausible for the true value.
- Chart review means a clinician reads the patient's notes to check the label by hand.
- The paper reports diagnosed patients make up about 34% of estimated cases, implying the diagnosed count understates the true number. · level: research-level

<details><summary>Original abstract</summary>

Prevalence estimates for conditions without a diagnostic test rest on diagnosed counts, which are biased by variable recognition. For hypermobile Ehlers-Danlos syndrome (hEDS), an inherited connective tissue disorder that manifests with musculoskeletal instability, chronic pain and numerous systemic symptoms spread across organ systems and years, published diagnosed prevalences range tenfold. In a probability sample of 275,000 of 1.4 million health-system patients, we modeled hEDS, its mimics and the patient background as distributions over whole-record representations learned without diagnoses, jointly with each affected patient's probability of diagnosis. Among undiagnosed patients the model flagged, chart review confirmed hEDS in 4 of 10 sampled charts, against 3.7 predicted by the model. Prevalence was 0.38% in the health system (95% credible interval 0.33% to 0.44%) and, combined with published data, 0.37% nationally (0.32% to 0.43%): about 1 in 270 people, or 1.3 million in the United States, of whom 34% are diagnosed. Diagnosed counts thus understate hEDS about threefold. Recognition of hEDS as a relatively common yet substantially underdiagnosed condition has important implications for clinical practice, research investment, and healthcare resource allocation.

</details>

## Econometrics and applied economics

### [Generic Identification of Finite Luce Mixtures from Menu Variation](https://arxiv.org/abs/2612.24954)
*Elchin Suleymanov* · `econ.TH` · arXiv:2612.24954v1 · relevance 0.12

- **In one sentence**: The paper shows that a finite mixture of Luce (logit-type) choice rules, with unknown utilities and weights, can be recovered from aggregate choice probabilities over menus when there are enough alternatives relative to the number of types, for generic utilities and any strictly positive weights.
- **In plain words**: This paper asks whether we can work out how a mixed population of decision-makers behaves from only the overall shares of choices they make. Each sub-group in the population follows a common rule for choosing among options, with its own preferences and its own share of the population. The author shows that, when there are enough options compared with the number of sub-groups, these preferences and shares can be uniquely recovered, and gives a step-by-step procedure for doing so.
- **Why it matters**: Aggregate data often hide individual differences, so knowing when the hidden mix can be recovered matters for demand analysis and policy evaluation. The text only states the identification result and a constructive proof; it does not discuss empirical applications, so its practical reach is unclear from this text alone.
- **Background needed**: - Luce rule (logit-type choice): the chance of picking an option is its utility-based weight divided by the total weight of all options on the menu.
- Finite mixture: the population is split into a finite number of types, each with its own utilities and a share of the population.
- Menu: a set of alternatives offered to a chooser.
- Identification: whether the observed data determine the underlying parameters uniquely.
- Generic: holds for almost all parameter values, excluding a set of exceptions of measure zero.
- Strictly positive weights: every type has a non-zero population share. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the identification of finite mixtures of Luce rules from aggregate choice data. I consider a population of agents that consists of finitely many types with unknown utilities and unknown weights. An analyst observes only the aggregate choice probabilities of this population on a collection of menus. I show that, as long as the number of alternatives is large enough relative to the number of types, the model is identified for generic utilities and every strictly positive weight vector. The proof is constructive and provides a procedure that recovers the utilities and the weights from the data.

</details>

### [Useful, Ubiquitous, Uneven: Findings from Google's AI & Economy ATLAS 2.0](https://arxiv.org/abs/2612.24667)
*Rossi Abi-Rafeh, Guillaume Aimard, Yiyuan Chen et al.* · `econ.GN` · arXiv:2612.24667v1 · relevance 0.10

- **In one sentence**: A large-scale descriptive study of 60 million de-identified Google AI interactions across 151 countries, mapping how broadly and deeply AI is used at work, at home, across countries and regions, and for adult learning.
- **In plain words**: This paper looks at how people actually use AI tools, using anonymized records from Google's Gemini app, Google AI Mode, and Gemini API. The main finding is that AI use is spread widely but shallowly: it touches most jobs, yet rarely covers most of any one job, and most consumer chats happen outside work. The authors also report that differences between countries mostly come from how many people use AI, not how much each person uses it, and that internet access explains much of the gap.
- **Why it matters**: It offers one of the larger usage-based looks at how AI is being adopted across occupations, countries, and ages, which may matter for debates about AI's labor and education effects. The text is a summary from a single company's data, so its coverage and representativeness can't be checked from the abstract alone.
- **Background needed**: - AI "usage data" here means counts of user interactions with a chatbot, not surveys or wage records.
- O*NET is the US government's occupational database that breaks jobs into detailed work activities.
- "AI reach" means weekly users per person in a country; "AI depth" means conversations per user.
- Privacy-preserving methods means the data was de-identified before analysis.
- Descriptive studies show patterns and correlations; they do not establish causes.
- The paper is a company-authored report, and the abstract gives no detail on method limits. · level: intermediate

<details><summary>Original abstract</summary>

This paper presents Google's AI & Economy ATLAS 2.0 (Activity, Task, Landscape, and Adoption Study). Using privacy-preserving methods, we analyze 60 million de-identified interactions, four times the scale of ATLAS 1.0, from the Gemini App, Google AI Mode, and Gemini API across 151 countries. We find that AI diffusion remains broad but shallow: at work, AI touches most jobs, but rarely most of a job. Just 250 of 2,083 O*NET detailed work activities generate 73% of work-related AI usage. They appear in 78% of occupations, yet cover at least half of a job's activities in only 11% of jobs. Nine in ten consumer conversations happen outside work, with growing productive household use. We also present new findings on international and subnational diffusion, and on the use of AI for adult learning. Over 90% of cross-country differences in conversational AI usage per capita reflect weekly users per capita (AI reach), rather than conversations per user (AI depth). Controlling for Internet access reduces the AI reach gap between the top and bottom 20% of countries from 26x to 7x. Globally, young adults aged 18-34 adopt AI at twice the per capita rate of adults aged 45-64, and up to more than three times the rate in lower-adoption countries. Within the US and Europe, subnational gaps in AI reach are smaller: urban areas average 1.3 to 1.7x as many weekly users per capita as rural areas, and work-related AI usage mirrors local economic activity. Finally, over 70% of US adult learning and education queries involve self-directed learning rather than formal coursework, particularly around languages and history.

</details>

## Economic theory

### [Inefficiency and Redistribution in a Partial-Information Relative-Performance Portfolio Game](https://arxiv.org/abs/2612.24148)
*Aditya Chouhan, Thirumulanathan D* · `q-fin.MF` · arXiv:2612.24148v1 · relevance 0.10

- **In one sentence**: A partial-information relative-performance portfolio game with a fund of funds that shares managers' terminal wealth through budget-balanced linear contracts, showing inefficiency of the managers' equilibrium, a bound s≤1 via a Gaussian-channel relative-entropy inequality, and that the optimal contract is also a commitment.
- **In plain words**: The paper studies a fund that hands its money to several investment managers, each of whom is judged against the others' results. The managers learn the stock's hidden expected return only by watching prices, and the fund can only pay or redistribute their final wealth through contracts that net to zero. The authors show the managers' own equilibrium trading is inefficient, and they characterize the best such contract, which depends on a single learning-related number.
- **Why it matters**: It connects contract design, relative-performance incentives and learning from prices, a setting relevant to delegated asset management. The text reports a calibrated-market illustration, but the scope of the results beyond that setting is not stated in the excerpt.
- **Background needed**: - Mean-variance portfolio selection: choosing investments by trading off expected return against risk (variance).
- Relative performance criteria: each manager is rewarded according to how she does compared with the average of her peers.
- Nash-type equilibrium: a state where no manager gains by changing her strategy alone, given the others' strategies.
- Partial information and learning from prices: the expected return is unknown and is inferred from observed prices over time.
- Budget-balanced linear contract: a payment rule that redistributes wealth among managers so the total paid out equals the total held, with payments linear in terminal wealth.
- Gaussian channel and relative entropy: a model of noisy signals with normal distributions, and a measure of how far one distribution is from another.
- Commitment: the fund sets the contract in advance and sticks to it, rather than re-optimizing later. · level: research-level

<details><summary>Original abstract</summary>

This paper considers a fund of funds that delegates its capital to finitely many managers. As in Huang and Sun (2026), the managers perform mean-variance portfolio selection under relative performance criteria, and they learn the unobserved expected return of the stock from prices. We first show that their equilibrium is inefficient: when a manager weighs the peer average differently in the mean and in the variance of her criterion, her trading affects the other managers' criteria, an effect she ignores. The fund of funds cannot trade for the managers, but it can share their terminal wealth through budget-balanced linear contracts. The equilibrium induced by any such contract keeps the Huang-Sun form and is unique in a natural class; a contract acts only through the share of manager's own wealth which she keeps, and the best contract has a closed form. Learning enters only through one number $s$, the ratio of the mean to the variance of the gain from the equilibrium trading, which multiplies the target of the contract. We show that $s\leq 1$ by proving a general fact about Gaussian channels: when the signal is bounded and independent of the noise, the relative entropy of the noise with respect to the output is at most the reverse one. By lowering the target, learning can reverse how the contract treats a manager, and the contract that would be best with nothing to learn can then be worse than no contract. Because $s$ changes as the managers learn, the best contract is also a commitment. Both effects appear in a calibrated market.

</details>

### [Non-median outcomes in the subgame perfect equilibria of a model of sequential electoral competition: counterexamples to a conjecture](https://arxiv.org/abs/2612.23214)
*Jos\'e Correa (Universidad de Chile), Martin J. Osborne (University of Toronto)* · `econ.TH` · arXiv:2612.23214v1 · relevance 0.05

- **In one sentence**: The paper gives a four-player counterexample to Osborne's conjecture that, in every subgame perfect equilibrium of a sequential-entry model of one-dimensional electoral competition, only the first and last entrants enter, both at the median, and a five-player counterexample to the weaker claim that such an equilibrium exists.
- **In plain words**: Economists model how political candidates might enter a race one after another, with each choosing a position on a single left-right scale where voters are spread out. In the mid-1980s, a researcher conjectured that the only candidates who would enter in the most reasonable predicted outcome are the first and last, both standing at the voters' middle position. This paper shows, using small examples with four and five players, that this conjecture is false.
- **Why it matters**: It corrects a published conjecture that others may have relied on when reasoning about entry and positioning in sequential elections. The text does not say how widely the conjecture was used or what follow-on work it affects, so that wider significance is uncertain.
- **Background needed**: - Median voter: the voter whose favorite position splits the electorate in half; in one-dimensional competition it is a common benchmark for where candidates locate.
- Extensive game: a game played in sequence, where players move in turns and can see earlier choices.
- Subgame perfect equilibrium: a prediction of play in which each player's choice is optimal at every point in the game, including after off-path histories, so no one wants to change course later.
- Conjecture: a claim believed plausible but not proven; a counterexample is a specific case showing it fails.
- Sequential entry: players decide one at a time whether to enter, and later players can react to earlier entries. · level: research-level

<details><summary>Original abstract</summary>

In the mid-1980s, Osborne conjectured that in every subgame perfect equilibrium of an extensive game that models sequential entry into a one-dimensional electoral competition, only the first and the last players enter, both at the median of the distribution of the voters' favorite positions. We provide an example with four players that shows that the conjecture is false, and an example with five players that shows that the weaker conjecture that the game has such a subgame perfect equilibrium is also false.

</details>

## Game theory and algorithmic economics

### [Computing thin flows in dynamic equilibria via linear exchange markets](https://arxiv.org/abs/2612.24912)
*Roberto Cominetti, Jos\'e Correa, Andr\'es Cristi et al.* · `cs.GT` · arXiv:2612.24912v1 · relevance 0.07

- **In one sentence**: The note gives a strongly polynomial algorithm for computing a thin flow with resetting in the fluid queueing model of dynamic traffic, via a reduction to linear exchange markets.
- **In plain words**: This paper is about modeling traffic that builds up queues over time, where drivers choose routes that are quickest once queueing delays are accounted for. It describes a faster-in-principle method for a subproblem that arises when finding these equilibria: the author reduces it to a known type of market problem, which gives an algorithm whose running time grows predictably with problem size. The text does not give running-time figures or experimental results.
- **Why it matters**: Equilibria in dynamic traffic are computed by repeatedly solving thin-flow subproblems, so a cleaner algorithm for those steps could matter for the overall computation. The link to exchange markets, a classic object in economics, is the notable connection, though the text does not say how far the idea extends beyond this model.
- **Background needed**: - Dynamic traffic flow: flow of cars over time through a network with capacities, where queues form when inflow exceeds capacity.
- Dynamic equilibrium: a state in which every user's chosen route is as fast as any alternative, given the queues.
- Fluid queueing model: treats traffic as a continuous flow rather than individual vehicles.
- Thin flow: a flow pattern in which flow is sent only along routes that are needed, a combinatorial object used as a subroutine.
- Linear exchange market: an economic model where agents trade goods at prices, with linear utilities; equilibrium prices can be computed by combinatorial algorithms.
- Strongly polynomial algorithm: an algorithm whose number of arithmetic steps is bounded by a polynomial in the size of the input, independent of the numbers' magnitudes. · level: research-level

<details><summary>Original abstract</summary>

In the fluid queueing model of dynamic traffic, an equilibrium (where each user's chosen route is quickest, given the queueing delays induced by the overall flow) evolves in a sequence of linear phases. In each phase, the direction of the equilibrium is the solution of a thin flow with resetting, so computing equilibria reduces to repeatedly computing thin flows. This note describes a strongly polynomial algorithm for computing a thin flow with resetting via a (simple in hindsight) reduction to linear exchange markets. The reduction was obtained by Fable 5.2 and Astra 6.2.

</details>

### [When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators](https://arxiv.org/abs/2612.24649)
*Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd et al.* · `cs.CL` · arXiv:2612.24649v1 · relevance 0.06

- **In one sentence**: Using the Colored Trails negotiation game, the paper fits recursive theory-of-mind (ToM0/ToM1/ToM2) computational agents to LLM action traces and reports that the best-fitting profile differs across models and tracks their bargaining outcomes in diagnostic boards and head-to-head matchups.
- **In plain words**: Large language models are increasingly used as negotiators, and different models may win or lose different amounts in a deal. This paper asks whether the way a model's actual moves look, not what it says about others' minds, predicts how well it bargains. The authors score each model's moves against simple reasoning patterns and find that Gemini-2.5-Pro's behavior fits a deeper level of "I think you think" reasoning, which lines up with it getting better deals in their test games.
- **Why it matters**: As AI agents start negotiating on people's behalf, knowing which models tend to gain or concede matters for fairness and safety. The paper links a measurable behavioral profile to bargaining results, which is a useful way to compare agents, though the evidence comes from one game and a limited set of models.
- **Background needed**: - Theory of mind (ToM): the ability to model what other agents believe, want, and will likely do. Here it is measured by behavior, not by self-reports.
- Recursive levels: ToM0 means no model of the opponent; ToM1 models the opponent's goals; ToM2 models the opponent modeling you.
- Colored Trails: a grid game where players hold private goals and trade visible resources, so both cooperation and competition matter (mixed-motive).
- Shadow agents: fixed computer strategies run alongside the LLM's recorded moves to estimate how likely each move was under each strategy.
- Random Effects Bayesian Model Selection: a statistical method that picks which strategy best explains behavior across many games while allowing for differences between players.
- Invalid-board exclusions: games removed from analysis for setup problems, applied in pairs so comparisons stay fair. · level: research-level

<details><summary>Original abstract</summary>

As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive opponent modeling over hidden goals and likely responses. We study this in Colored Trails, a controlled mixed-motive negotiation game with private goals, observable resources, and an established hierarchy of computational ToM agents. For each LLM action trace, passive shadow agents implementing ToM0, ToM1, ToM2, and random strategies compute action likelihoods; Random Effects Bayesian Model Selection identifies the best-fitting recursive profile. The inferred profiles reveal consequential asymmetries. GPT-OSS and Claude-Sonnet-4.6 are best explained by first-order ToM-like strategies, while Gemini-2.5-Pro is consistently best explained by a second-order ToM-like strategy. On diagnostic boards, after paired invalid-board exclusions, Gemini reaches the high-payoff trade in 84/94 valid games against a ToM1 baseline, compared to 35/94 for Claude. In direct Gemini-Claude diagnostic matchups, Gemini obtains 383.23 average utility gain, while Claude obtains only 79.66. These results show that ToM-like behavioral profiles can predict bargaining power between LLM negotiators. Our code is publicly available at https://github.com/petervdbempt/Theory-of-Mind-in-LLMs

</details>

## Mathematical finance

### [Pareto Optimality for Distortion Risk Measures Beyond Risk Aversion](https://arxiv.org/abs/2612.25119)
*Mario Ghossoub, Qinghua Ren, Ruodu Wang* · `q-fin.RM` · arXiv:2612.25119v1 · relevance 0.07

- **In one sentence**: The paper characterizes Pareto-optimal risk sharing under distortion risk measures when agents may be risk-seeking as well as risk-averse, giving conditions for weighted-sum support, a two-agent constrained formulation, and convexity results for Value-at-Risk and Bernoulli aggregate losses.
- **In plain words**: The paper asks how a group of parties should split a shared financial loss so that no one can be made better off without making someone else worse off, when each party measures risk in a specific way. Unlike earlier work that assumes everyone dislikes risk, this study also allows agents who prefer risk. The authors find conditions under which every such fair-in-this-sense split can be found by optimizing a weighted sum of the agents' risk scores, and they show that the shape of the trade-off curve depends on the loss distribution and on feasibility constraints.
- **Why it matters**: Risk sharing between institutions or insurers depends on how each party measures risk, so extending the theory to risk-seeking agents matters for applied settings. The text does not indicate any direct application or empirical test, so its practical reach is unclear from this description alone.
- **Background needed**: - Risk sharing: dividing an uncertain total loss among several parties.
- Pareto optimality: an allocation where no party can gain without another losing.
- Distortion risk measure: a way of scoring risk by reweighting the probabilities of outcomes, with larger losses given more weight.
- Risk-averse vs risk-seeking: whether an agent dislikes or prefers uncertainty.
- Weighted-sum optimization: combining agents' objectives with weights and optimizing the total, a standard tool for finding efficient allocations.
- Value-at-Risk: the loss level not exceeded with a given high probability.
- Pareto frontier: the set of all efficient trade-offs between agents' risk scores.
- Infimum: the smallest achievable value of a quantity. · level: research-level

<details><summary>Original abstract</summary>

This paper studies Pareto-optimal risk sharing under distortion risk measures beyond universal risk aversion. In a general constrained framework, we identify conditions under which every Pareto-optimal allocation can be supported by weighted-sum optimization, covering both risk-averse and risk-seeking agents. For two agents, we develop an alternative formulation based on constrained optimization. Under homogeneous preferences, we show that convexity of the resulting frontier ensures that imposing equality of individual risk assessments does not increase the infimum of their sum. We identify settings in which convexity arises beyond conventional assumptions on risk preferences, with explicit characterizations for risk sharing with Value-at-Risk and for Bernoulli aggregate risks. We also provide an analytical counterexample showing that convexity may fail even when both agents use the same smooth and strictly increasing distortion function. Our results highlight the interplay between risk preferences, feasibility constraints and the distribution of the aggregate loss in shaping the Pareto frontier.

</details>

### [Optimal insurance design with expectiles and heterogeneous beliefs](https://arxiv.org/abs/2612.23867)
*Xia Han, Liyuan Lin, Jiacong Wang* · `q-fin.RM` · arXiv:2612.23867v1 · relevance 0.04

- **In one sentence**: Derives variational representations for expectiles and duet expectiles and uses them to characterize optimal insurance contracts under expectile preferences and heterogeneous beliefs, with stop-loss and limited stop-loss contracts as special cases.
- **In plain words**: This paper asks how an insurer and a policyholder should split the cost of a random loss when each side measures risk with a particular averaging rule (an "expectile") and may hold different probability beliefs about the loss. The authors rewrite the implicit equations that define expectiles as simpler optimization problems, then work out the best contract shape. They find that the answer depends on a ratio comparing the two sides' beliefs about the tail of the loss, and that this can produce either a standard stop-loss deal or a limited one.
- **Why it matters**: Insurance contract design is a core question in actuarial science, and this work extends classical stop-loss results to settings where the two parties disagree about probabilities. The text does not indicate applications beyond theory, and the numerical examples are described only briefly, so its practical reach is unclear from the abstract alone.
- **Background needed**: - Insurance "stop-loss" contract: the insurer covers all losses above a set level and the policyholder keeps losses below it.
- "Limited" stop-loss: coverage above the threshold is capped, so the insurer does not pay unlimited amounts.
- Expectile: a risk measure, similar to an average, that weights large deviations more heavily; it is defined by a balance equation rather than a closed formula.
- Heterogeneous beliefs: the two parties use different probability models for the same random loss.
- Distortion premium principle: a way of computing an insurance price by reweighting the loss probabilities, with concave or convex reweighting giving different pricing behavior.
- Variational representation: rewriting a quantity as the solution of an optimization problem. · level: research-level

<details><summary>Original abstract</summary>

This paper studies optimal insurance design under expectile-based risk preferences and heterogeneous beliefs. As a first contribution, we establish new variational representations for expectiles and duet expectiles, converting their implicit balance equations into scalar-threshold optimization problems. For a fixed threshold, the resulting infinite-dimensional insurance problem admits a layerwise characterization through the marginal retention function. As a benchmark, we revisit the classical expectile model and recover the stop-loss solution. We then consider duet expectiles, under which upper and lower partial deviations are evaluated under different probability measures. The optimal marginal retention is characterized by a threshold rule driven by the relative tail-belief ratio. This structure allows for multi-layer contracts when the ratio is nonmonotone. In particular, a decreasing ratio yields a limited stop-loss contract, whereas an increasing ratio leads to a standard stop-loss contract. We further study belief heterogeneity in premium pricing, where the retained loss is evaluated by an expectile while the ceded loss is priced under a different probability measure. We obtain a general characterization of the optimal contract and specialize the results to distortion premium principles. Concave distortions can generate limited stop-loss contracts, whereas convex distortions lead to standard stop-loss contracts. Numerical examples illustrate how belief heterogeneity, the expectile level, safety loading, and distortion pricing affect the optimal insurance structure.

</details>

## Financial markets

### [Modeling and optimization of financial networks mediated by a Central Counterparty using delay differential equations](https://arxiv.org/abs/2612.22985)
*Alessandro Alla, Michael Herty, Jiehong Liu et al.* · `q-fin.TR` · arXiv:2612.22985v1 · relevance 0.10

- **In one sentence**: The paper recasts a discrete-time DebtRank shock-propagation model for central counterparty (CCP) clearing networks, including margin requirements, as a continuous neutral time-delay differential equation system, then studies its stability and calibrates systemic parameters via multi-objective optimization.
- **In plain words**: The paper looks at how trouble spreads through a financial network where a central clearing house (a CCP) stands between trading parties and requires collateral called margin. The authors replace an existing step-by-step simulation with a smooth, continuous mathematical model that tracks the system at every moment rather than only at set intervals. They report that the two versions agree in numerical tests and use the continuous model to search for settings that could help clearing houses manage risk.
- **Why it matters**: Clearing houses are central to how derivatives markets absorb shocks, so tools for predicting and tuning their resilience matter to regulators and risk managers. The text only reports numerical agreement and proposed intervention strategies; it does not show how these translate to real markets, so practical value is unverified.
- **Background needed**: - Central counterparty (CCP): a clearing house that becomes the buyer to every seller and seller to every buyer, reducing counterparty risk.
- Margin requirement: collateral that traders must post to cover possible losses.
- DebtRank: a network measure of how much distress in one institution spreads to others through their exposures.
- Discrete-time vs continuous models: discrete models update in steps; continuous models describe change at every instant.
- Delay differential equations: equations where the rate of change depends on past states, here used to model lags such as settlement delays; "neutral" means the derivatives themselves also appear with delays.
- Stability: whether small disturbances die out or grow over time.
- Multi-objective optimization: finding parameter settings that balance several competing goals at once. · level: research-level

<details><summary>Original abstract</summary>

We propose a continuous model based on neutral time delay differential equations (NDDEs) to improve a DebtRank discrete-time dynamical model proposed to simulate the propagation of shocks in financial markets regulated by a Central Counterparty (CCP). The model incorporating margin requirements provides a complete trajectory of the system revealing the state dynamics between discrete intervals and enables a more rigorous theoretical analysis including stability and the derivation of analytical solutions under specific conditions. The equivalence between the discrete and continuous formulations is demonstrated through numerical testing. Furthermore, we perform a multi-objective optimization problem based on the continuous NDDEs model to calibrate key systemic parameters. The results provide actionable intervention strategies for CCPs to manage clearing markets and enhance systemic resilience.

</details>

### [When Fabricated Risk Histories Alter LLM Trading Decisions](https://arxiv.org/abs/2612.22990)
*Weicheng Xue* · `q-fin.TR` · arXiv:2612.22990v1 · relevance 0.07

- **In one sentence**: A controlled study of LLM trading agents shows that altering the recalled summary of their own past fills and risk interventions, without changing the broker's record, shifts how often the agents act on some synthetic market paths, and that reconciling recalled events with the journal removes the detected shift in one separate check.
- **In plain words**: AI trading programs often get a written summary of their own past trades, rejected orders, and risk warnings. This paper asks what happens if that summary reports problems that never actually happened in the official trade log. Across 1,620 paired simulated runs with two language models, the researchers compared clean and falsified histories on synthetic price paths; the falsified histories were associated with fewer active trading decisions on some upward and flat paths, but no effect appeared on downward paths.
- **Why it matters**: It points to a practical integrity risk: an AI agent's memory of its own actions can diverge from the execution record and change its behavior. The text reports that the link between a recalled event and the execution record may be a useful safeguard, but the evidence is limited to simulated markets and two models, with caveats about collection order and provider stability.
- **Background needed**: - LLM trading agent: a language model that reads market data and places trades in a loop.
- Broker-side journal: the official, trusted record of orders and fills kept by the trading platform.
- Read-time intervention: changing the copy of history the model sees, without altering the stored record.
- Paired runs: identical starting conditions and price paths, differing only in the history given, so differences can be attributed to that change.
- Corruption dose: the share of recalled history altered (0.75 here).
- Synthetic market regimes: artificially generated price paths (upward, trendless, downward).
- q-value: a multiple-comparison-adjusted significance measure; values at or below .0127 are reported as significant.
- Hold shift: a change in how often the agent chooses to hold rather than act.
- Directive-removed batches and instructed prompts: two user-prompt conditions; the paper notes the prompt modes were collected at different times, so their difference is not a clean prompt effect. · level: research-level

<details><summary>Original abstract</summary>

LLM trading agents often receive summaries of their own fills, rejected orders, and risk interventions. We ask what happens when that recalled history reports violations that never entered the broker-side journal. A read-time intervention alters recalled copies without rewriting the journal. Paired runs start from the same portfolio, follow the same generated prices and execution rules, and then evolve as closed-loop trajectories. Across 1,620 runs with DeepSeek-v4-pro and GLM-5, we compare clean and fabricated histories under two user prompts and three synthetic market regimes. In the directive-removed batches, a 0.75 corruption dose is associated with less active decisions by both models on upward and trendless paths. These API contrasts assume stable provider behavior across arm collection dates. All eight primary effects in those two regimes have $q\leq .0127$; no effect is detected on downward paths. The instructed estimates are larger, but the prompt modes were collected sequentially, so that difference is a batch comparison rather than an identified prompt effect. Returns and drawdowns show no common direction. In a separately collected DeepSeek check, no hold shift is detected after recalled events are reconciled with the journal. These results make the link between a recalled event and the execution record a practical integrity boundary for financial agents.

</details>

## Signal processing

### [An AI scientist for verifiable wireless communications research](https://arxiv.org/abs/2612.23943)
*Yuan Guo, Zixiang Ren, Xianghao Yu et al.* · `cs.AI` · arXiv:2612.23943v1 · relevance 0.15

- **In one sentence**: WiScientist is an LLM-coding-agent system, wrapped in a research contract and controller, that autonomously picks wireless-communications problems, runs simulation-validated studies, and reports traceable, reproducible results across six 6G topics.
- **In plain words**: This paper describes an AI system meant to do wireless communications research on its own: it finds open questions, runs computer studies, and writes up manuscripts with the code and data behind them. The authors add a "controller" that fixes benchmarks in advance, checks results, and links every reported number to the computation that produced it. In their tests across six 6G topics, the system completed 40 studies, and the controller clearly improved traceability and reproducibility compared with the same AI agent running without it.
- **Why it matters**: It addresses a real concern about AI-generated research: whether results can be verified and rerun. The reported gains come from the authors' own evaluation, with scores given by language models and manuscripts judged by an automated reviewer, so the practical value for real researchers is still to be seen.
- **Background needed**: - 6G: the next generation of cellular wireless networks, still in research.
- Wireless channel: how radio signals travel and get distorted between transmitter and receiver.
- Ray tracing: simulating radio propagation by following signal paths through a specific 3D environment.
- Optimization-based system design: choosing system settings to maximize a performance measure under constraints.
- LLM coding agent: a large language model that writes and runs code with tools.
- Traceability and reproducibility: whether each reported number links to its computation, and whether rerunning the code gives the same result.
- Preregistration: fixing benchmarks and success criteria before experiments run, to limit cherry-picking. · level: research-level

<details><summary>Original abstract</summary>

Automating wireless communications research requires mathematically and physically consistent models, realistic channel simulations, and verifiable results. Here we present WiScientist, a wireless AI scientist that autonomously identifies open problems in the literature, conducts studies, and produces manuscripts accompanied by code, numerical data, and verification records. WiScientist supports optimization-based system design and performance analysis using statistical channel models and site-specific ray tracing. It pairs an off-the-shelf large language model coding agent with an independent research harness comprising a research contract and a controller. The contract governs problem identification and formulation, algorithm design, code generation, and tool use, and requires simulation-based validation of all analytical results. The controller enforces the contract, preregisters benchmarks and performance criteria before experimentation, verifies results, and links each reported numerical result to its computation. Across six research topics in sixth-generation (6G) wireless communications, WiScientist completed 40 studies, of which 34 resulted in manuscripts recommended for acceptance by the Stanford Agentic Reviewer. All 40 studies yielded results that were traceable to their underlying computations and reproducible by rerunning the associated code. Without the controller, the same coding agent achieved traceability in 29 of 35 completed studies and reproducibility in 17. Given only research problem statements, the agent achieved traceability in 6 of 40 studies and reproducibility in 24. On a 100-point rubric assessing manuscript quality, traceability, and reproducibility, evaluations by eight language models yielded a mean score of 81.4 for WiScientist, compared with 74.5 for the agent without the controller and 70.2 for the agent given only problem statements.

</details>

### [InFORM: InSAR Foundation Model for Observation and Risk Monitoring](https://arxiv.org/abs/2612.24040)
*Ashutosh Tiwari, Manoochehr Shirzaei, Jonathan Lucy et al.* · `eess.SP` · arXiv:2612.24040v1 · relevance 0.08

- **In one sentence**: InFORM proposes a foundation model for satellite InSAR ground-deformation time series, aiming to transfer across regions and monitoring applications where existing Earth-observation models learn mainly from optical imagery.
- **In plain words**: Satellites using radar can measure tiny up-and-down movements of the ground over time, in places like cities, coastlines, volcanoes and fault lines. This paper describes InFORM, a large general-purpose model meant to learn from those movement records rather than from ordinary photos of the surface. The provided text is only the introduction, so it does not show what results the model achieved.
- **Why it matters**: Most AI models for satellite data learn from pictures of the land, which capture what the surface looks like but not how it is moving. If a model can learn from the movement records directly, it might help with hazard monitoring such as subsidence or volcanic uplift, but the text does not demonstrate this.
- **Background needed**: - InSAR (interferometric synthetic aperture radar): a satellite technique that compares radar images taken at different times to detect millimetre-to-centimetre changes in ground height.
- Ground deformation: slow or sudden shifts of the land surface, from causes such as groundwater pumping, magma movement, or fault slip.
- Time series: a sequence of measurements taken repeatedly over time at the same place.
- Foundation model: a large model trained on broad data so it can be reused for many different tasks with little extra training.
- Earth-observation models: AI models trained on satellite data, which have mostly used optical imagery so far. · level: research-level

<details><summary>Original abstract</summary>

Satellite interferometric synthetic aperture radar (InSAR) records ground deformation across cities, coasts, volcanoes and fault zones, yet its multi-temporal observations remain difficult to exploit across regions and applications. Most Earth-observation foundation models learn from satellite imagery rather than geodetic displacement time series, capturing surface appearance and spatial context rather than the evolution of crustal or structural motion.

</details>

## Audio and speech

### [Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry](https://arxiv.org/abs/2612.25128)
*Haochen Luo Qi Liu* · `cs.SD` · arXiv:2612.25128v1 · relevance 0.16

- **In one sentence**: The paper proposes Pitch-RoPE, a side stream that applies rotary position embeddings over log-frequency to audio language models so that intervals are transposition-invariant, plus a third-order chroma bispectrum for chord quality, and reports gains on PitchBench, MusicListenBench and held-out instruments.
- **In plain words**: Audio AI models can now name a single musical note and say which of two notes is higher, but they are much weaker at relative pitch: recognizing the musical distance between notes (intervals) and the sound of chords. The authors argue the cause is structural, since the audio representation does not capture the fact that musical pitch repeats across octaves and shifts cleanly when transposed, and they add a lightweight extra input stream that encodes pitch in this way.</plain>
<parameter name="why">The text reports large gains on relative-pitch and harmony benchmarks for one model and shows the same recipe transferring to two other audio models, which is worth noting for music and speech AI. The text does not say how these gains would hold on real-world music at scale, so the broader significance is still open.
- **Background needed**: - Pitch: how high or low a sound is, tied to its frequency.
- Interval: the musical distance between two notes; it stays the same when a melody is shifted to another key (transposition).
- Log-frequency: pitch perceived on a logarithmic scale, where each octave doubles frequency.
- Chord and harmony: several notes sounding together; major and minor differ in their internal pattern of notes.
- Rotary position embeddings (RoPE): a way for transformer models to encode position by rotating vectors, so relative distances are built in.
- Bispectrum: a higher-order statistic that captures relationships among three frequency components, used here to tell chords apart.
- Audio language model: an AI model that takes audio and text and answers questions about them.
- Fine-tuning: further training of an existing model on a specific dataset. · level: research-level

<details><summary>Original abstract</summary>

Audio language models can now name single musical notes and tell which of two notes is higher. Yet their relative pitch, the intervals and chords that make up melody and harmony, lags far behind. We argue that the bottleneck is structural: audio tokens do not expose the translation symmetry of log-frequency pitch. We introduce Pitch-RoPE, a lightweight side stream that brings rotary position embeddings (RoPE) to pitch. It rotates attention by log-frequency, making intervals invariant to transposition. A third-order chroma bispectrum separates chords that share the same pairwise intervals, such as major and minor. A gate reading only the question learns by itself whether a question needs relative pitch, absolute pitch or neither, without routing labels and even for unseen phrasings. Trained on about 49k pitch items from four synthetic waveforms, Pitch-RoPE on Qwen2.5-Omni-7B raises the official PitchBench relative-pitch score from 36.3% for same-data fine-tuning to 51.9% and harmony from 23.2% to 53.5%, leads GPT-6.3 Astra by 47 to 79 points on intervals and chords, and reaches 82.9% and 83.1% on real guitar melodies and chords from MusicListenBench and 86.0% on 34 real instruments never seen in training, while preserving speech and general audio. Ablations confirm that the gain comes from the geometry itself, and the recipe transfers unchanged to other audio language models, as shown on Audio Flamingo 3 and Gemma 4. Code: https://github.com/Haochen-Luo/pitch-rope

</details>

### [Who Speaks, How They Feel, and What Lies Between: TriAD for Speaker-Emotion Disentanglement](https://arxiv.org/abs/2612.23634)
*Shi Quan Marcus Foo, Vi Shean Lim, Pai Chet Ng et al.* · `eess.AS` · arXiv:2612.23634v1 · relevance 0.09

- **In one sentence**: TriAD is a three-embedding adversarial disentanglement method that jointly trains speaker verification and speech emotion recognition on frozen self-supervised speech backbones, using cross-nuisance metric learning and a residual embedding to separate speaker identity from emotion.
- **In plain words**: Voices carry both who is speaking and how they feel, and the same sound features mix the two together. This paper proposes a training method, TriAD, that tries to pull those two things apart inside a computer model, so that recognizing a speaker is less thrown off by mood and recognizing emotion is less thrown off by who the speaker is. The authors report that across four pretrained speech models, it lowers the speaker-verification error rate by about 2.25 to 5.04 points and improves emotion-recognition accuracy compared with a standard joint-training baseline.
- **Why it matters**: Speaker and emotion are entangled in nearly every voice-based system, so a cleaner separation could matter for security, assistive, and human-computer interaction applications. The text reports gains over one baseline on a single protocol (held-out IEMOCAP with seven sources), so how well these results transfer to other data is not shown here.
- **Background needed**: - Speaker verification (SV): deciding whether two voice recordings come from the same person; error is often reported as EER (equal error rate, lower is better).
- Speech emotion recognition (SER): labeling a recording with the speaker's emotional state; UAR (unweighted average recall) is the accuracy measure used here.
- Self-supervised learning (SSL) backbones: large speech models pretrained on unlabeled audio and then reused as frozen feature extractors.
- Adversarial disentanglement: training an embedding so that one attribute cannot be predicted from it, which pushes unrelated information apart.
- Metric learning: training so that similar examples sit close together in embedding space and dissimilar ones far apart.
- Residual embedding and reconstruction: a leftover representation that captures information not covered by speaker or emotion, checked by whether the original input can be rebuilt.
- IEMOCAP: a standard emotional speech dataset; "held-out" means it was kept out of training for testing.
- Joint-MTL: multi-task learning baseline that trains both tasks together without explicit separation. · level: research-level

<details><summary>Original abstract</summary>

Speaker identity and emotion share acoustic cues, making speaker verification (SV) sensitive to emotional variation and speech emotion recognition (SER) sensitive to speaker variability. Joint learning offers complementary supervision, but does not inherently separate these attributes. We introduce Three-Embedding Adversarial Disentanglement (TriAD), which combines symmetric cross-embedding adversaries with dual cross-nuisance metric learning to specify both what task representations should suppress and what they should preserve. The metric objectives align utterances from the same speaker across emotions and the same emotion across speakers. A residual embedding, coupled with reconstruction and independence regularization, accommodates information beyond the two supervised attributes. We evaluate joint SV--SER under a seven-source, held-out-IEMOCAP protocol with speaker-disjoint partitions and common evaluation probes. Across four frozen SSL backbones, TriAD reduces EER by 2.25--5.04 percentage points, improves UAR by 0.36--6.90 points, and increases joint balanced success rate (JBSR) by 3.32--6.52 points over Joint-MTL, while also improving SV and SER over their respective single-task baselines.

</details>

## Control systems

### [Amortized Nonlinear Model Predictive Control with High-Order Control Barrier Function Safety](https://arxiv.org/abs/2612.23996)
*Francesco Pillitteri, Flavia Sofia Acerbo, Alex Gonz\'alez-Garc\'ia et al.* · `eess.SY` · arXiv:2612.23996v1 · relevance 0.23

- **In one sentence**: A neural network is trained to produce a convex quadratic approximation of a nonlinear MPC objective, with safety constraints from high-order control barrier functions, so the controller can run as a fast QP instead of a slow NLP.
- **In plain words**: Model predictive control picks the best sequence of control actions by solving an optimization problem at every time step, but for complex nonlinear systems that optimization is too slow to run in real time. This paper trains a neural network to stand in for the hard part, so that a much simpler, faster kind of optimization (quadratic programming) gives nearly the same actions while keeping collisions avoided. The authors report tests on a surface vessel and a robotic manipulator.
- **Why it matters**: Real-time control of fast machines such as ships, arms, or vehicles depends on getting good decisions within tight time limits, and this approach aims to trade a small loss in optimality for large speed gains. The text reports speed-ups of 20x to 118x on nominal benchmarks and up to 256x at longer horizons, but it does not show how well these carry over to real hardware, so the practical reach is unclear.
- **Background needed**: - Model predictive control (MPC): at each step, plan several moves ahead by optimizing a cost, then apply only the first move.
- Nonlinear programming (NLP) vs. quadratic programming (QP): NLP handles curved, general problems and is slow; QP handles quadratic costs with linear limits and is fast.
- Control barrier function (CBF): a mathematical fence that keeps a system inside a safe region, such as away from obstacles. High-order versions handle constraints that take more than one step of the system's dynamics to affect.
- Control-affine model: a system whose dynamics are linear in the control input.
- Strict convexity: a shape guaranteeing one unique best answer, which makes QP reliable.
- Cholesky factor: a way to write a positive-definite matrix so that its positivity is automatic.
- Differentiable QP layer: an optimization step inside a neural network that can be trained by gradient descent.
- BarrierNet: a prior safety-filter method used here as a comparison. · level: research-level

<details><summary>Original abstract</summary>

To approximate a complex nonlinear model predictive control (NMPC) law so that it can be solved online by quadratic programming (QP) instead of nonlinear programming (NLP), we propose an architecture based on a neural network that generates a strictly convex quadratic approximation of the finite-horizon objective function, with safety constraints analytically assembled as high-order control barrier functions (HOCBFs) from a continuous-time control-affine model. Training is performed through a differentiable QP layer to jointly learn a Cholesky-factor residual, which guarantees strict convexity for any network output, and the barrier coefficients. On a surface vessel and a robotic manipulator, the method substantially closes the cost gap to the underlying NLP relative to a minimally invasive safety filter such as BarrierNet, while satisfying the collision-avoidance constraints, achieving 20x-118x speed-ups over NMPC on the nominal benchmarks and up to 256x at longer prediction horizons.

</details>

### [Deep State Space Model Predictive Control for Quadrotor Trajectory Tracking](https://arxiv.org/abs/2612.24270)
*KyungSoo Kim, Minseon Gwak, Hae Seong Lee et al.* · `eess.SY` · arXiv:2612.24270v1 · relevance 0.19

- **In one sentence**: The paper proposes DSSMPC, a model predictive control framework that uses a deep state space model, trained only on closed-loop trajectory data, to predict full quadrotor states and compute constrained optimal control inputs for trajectory tracking in the RotorPy simulator.
- **In plain words**: The paper looks at how to steer a quadrotor (a small drone with four propellers) along a planned path. The authors train a neural network to predict how the drone's full state will change over time, using only recorded flight data and no built-in physics equations. They then use that learned predictor to pick control commands that track the path while respecting limits, and test this in a high-fidelity drone simulator.
- **Why it matters**: Combining learned dynamics models with predictive control is an active question, because it could let controllers be built for systems whose physics are hard to model by hand. The abstract reports the approach only in simulation, and the text gives no quantitative comparison, so its practical benefit is not yet established.
- **Background needed**: - Dynamics model: a mathematical description of how a system's state (position, velocity, orientation) evolves under inputs.
- State-space model: a standard representation that tracks a system's hidden state step by step using matrices.
- Deep state space model (DSSM): a state-space model whose parameters are learned by a neural network from data.
- Model predictive control (MPC): at each step, the controller predicts future behavior with a model, solves an optimization for the best inputs under constraints, applies the first input, and repeats.
- Quadrotor: a four-rotor drone, a standard test case for control because it is unstable and nonlinear.
- Closed-loop data: recordings from a system already running under a feedback controller.
- Simulation-only testing: results come from a simulator, not real hardware. · level: research-level

<details><summary>Original abstract</summary>

State-space representations have been widely used to mathematically model the dynamics of systems. Embedding state-space modules within neural architectures, deep state space models (DSSMs), have demonstrated significant success in sequence modeling. Through the DSSM, in this paper, we propose a deep state space model predictive control (DSSMPC), a novel model predictive control (MPC) framework that pro- vides full-state prediction and optimal control for a quadrotor, a complex dynamical system, along with detailed discussions with a control-theoretic perspective on DSSMs. The prediction model is trained exclusively on trajectory data obtained from a closed- loop control system without incorporating any prior physical knowledge. By formulating an optimization problem based on the prediction model, DSSMPC provides optimal control inputs while ensuring constraint satisfaction. To the best of our knowl- edge, this is the first attempt to integrate DSSMs with MPC, providing a data-driven approach to optimal control of complex systems. The overall Python-based implementation details are illustrated step-by-step. Finally, the DSSMPC is tested on the high-fidelity quadrotor simulator, RotorPy, demonstrating the effectiveness of the proposed method in trajectory tracking tasks.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 42 | 42 | 2 |
| Differential geometry | 38 | 38 | 2 |
| Partial differential equations | 65 | 65 | 2 |
| Harmonic analysis | 45 | 45 | 2 |
| Complex analysis | 13 | 13 | 2 |
| Operator algebras and spectral theory | 22 | 22 | 2 |
| Algebra | 51 | 51 | 2 |
| Representation theory | 22 | 22 | 2 |
| Number theory | 48 | 48 | 2 |
| Algebraic geometry | 50 | 50 | 2 |
| Topology | 43 | 43 | 2 |
| Dynamical systems | 38 | 38 | 2 |
| Combinatorics | 90 | 90 | 2 |
| Numerical analysis | 36 | 36 | 2 |
| Logic and foundations | 23 | 23 | 2 |
| Mathematical physics | 61 | 61 | 2 |
| Optimization and control | 50 | 50 | 2 |
| Statistics theory | 22 | 22 | 2 |
| Statistical methods and applications | 51 | 51 | 2 |
| AI industry news | 53 | 50 | 5 |
| Model architectures and training | 73 | 73 | 2 |
| Machine learning theory | 21 | 21 | 2 |
| Large language models | 54 | 54 | 2 |
| Computer vision | 198 | 198 | 2 |
| Reinforcement learning | 37 | 37 | 2 |
| AI safety and alignment | 42 | 42 | 2 |
| Interpretability | 3 | 3 | 2 |
| AI for mathematics | 10 | 10 | 2 |
| Robotics and embodied AI | 110 | 110 | 2 |
| Security and cryptography | 47 | 47 | 2 |
| Algorithms and complexity | 52 | 52 | 2 |
| Programming languages and formal methods | 33 | 33 | 2 |
| Systems and networking | 67 | 67 | 2 |
| Human-computer interaction | 35 | 35 | 2 |
| Information theory | 28 | 28 | 2 |
| High-energy theory and gravity | 126 | 126 | 2 |
| Statistical physics | 41 | 40 | 2 |
| Condensed matter | 64 | 64 | 2 |
| Particle physics | 86 | 86 | 2 |
| Nuclear physics | 17 | 17 | 2 |
| Quantum information and computing | 129 | 129 | 2 |
| Optics and atomic physics | 46 | 46 | 2 |
| Fluids and plasma | 38 | 38 | 2 |
| Biological physics | 6 | 6 | 2 |
| Climate, atmosphere and Earth | 10 | 10 | 2 |
| Cosmology | 41 | 41 | 2 |
| Galaxies | 51 | 51 | 2 |
| Exoplanets and planetary science | 19 | 19 | 2 |
| High-energy astrophysics | 38 | 38 | 2 |
| Stars and the Sun | 32 | 32 | 2 |
| Chemical physics | 14 | 14 | 2 |
| Materials science | 45 | 45 | 2 |
| Soft matter and polymers | 18 | 18 | 2 |
| AI for chemistry and materials | 15 | 15 | 2 |
| Biochemistry | 41 | 38 | 2 |
| Pharmacology and drug discovery | 8 | 6 | 1 |
| Computational and systems biology | 158 | 155 | 2 |
| Neuroscience | 158 | 155 | 2 |
| Genetics and genomics | 65 | 61 | 2 |
| Cell and molecular biology | 123 | 118 | 2 |
| Immunology and microbiology | 110 | 108 | 2 |
| Cancer biology | 42 | 39 | 2 |
| Ecology and evolution | 91 | 88 | 2 |
| Plant biology | 28 | 26 | 2 |
| Bioengineering and synthetic biology | 47 | 44 | 2 |
| Mathematical biology (arXiv) | 15 | 15 | 2 |
| Epidemiology | 15 | 12 | 2 |
| Infectious diseases | 6 | 6 | 2 |
| Public and global health | 10 | 7 | 2 |
| Psychiatry and neurology | 38 | 35 | 2 |
| Oncology | 9 | 6 | 2 |
| Health informatics and medical AI | 14 | 14 | 2 |
| Econometrics and applied economics | 15 | 15 | 2 |
| Economic theory | 15 | 15 | 2 |
| Game theory and algorithmic economics | 11 | 11 | 2 |
| Mathematical finance | 9 | 9 | 2 |
| Financial markets | 19 | 19 | 2 |
| Signal processing | 30 | 30 | 2 |
| Audio and speech | 11 | 11 | 2 |
| Control systems | 40 | 40 | 2 |

<!-- {% endraw %} -->
