# Research digest · 2026-12-16
<!-- {% raw %} -->

New papers posted from about 2026-12-15 to 2026-12-16 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[An Evolutionary Algorithm for the Discovery and Refinement of Gene Regulatory Networks](https://www.biorxiv.org/content/10.64898/2026.12.13.773678v1)** (Computational and systems biology): Cells switch genes on and off in patterns, and scientists want to work out the wiring diagram behind those patterns from measurements taken over time. This paper describes a computer method that starts with random candidate wiring diagrams and gradually improves them until they reproduce a measured protein level over time. It then trims the best ones to make them simpler while keeping them matching the target behavior.
- **[Antibiotic resistance patterns and presence of blaTEM, blaCTX-M-15, tetA, and mecA resistance genes in bacterial isolates from urine of apparently healthy female university students in southwestern Uganda](https://www.biorxiv.org/content/10.64898/2026.12.14.773782v1)** (Immunology and microbiology): Many women carry bacteria in their urinary tract without any symptoms, and some of those bacteria can resist antibiotics. This study looked at urine samples from 325 female students in Uganda, grew bacteria from the 57 samples that showed significant growth, and tested how many of those bacteria resisted common antibiotics. It also checked a subset of them for specific genes that are known to confer resistance.
- **[Nvidia reportedly pauses AI chip shipments to China](https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/)** (AI industry news): Nvidia, the company that makes the graphics processors used to train and run AI software, is reportedly pausing deliveries of several of its AI chips to China. The company is not barred from selling them under current U.S. rules, so the pause is a business choice rather than a legal requirement. The article is short and gives no stated reason for the decision.

## Probability

### [A Necessary Stochastic Maximum Principle for Coupled Forward-Backward Stochastic Differential Equations with Semi-Markovian Switching](https://arxiv.org/abs/2612.23616)
*Hailing Dong, Yuanzhuo Song, Chuoyuan Tang* · `math.OC` · arXiv:2612.23616v1 · relevance 0.24

- **In one sentence**: Derives a necessary stochastic maximum principle for coupled forward-backward SDEs driven by a finite-state semi-Markov switching process and a convex control domain, supported by new semimartingale decompositions, a martingale representation theorem, and well-posedness of BSDEs in the joint filtration.
- **In plain words**: The paper studies optimal control for random systems whose behavior switches between a finite set of states, where the waiting time in each state can depend on where the system goes next. The authors build the mathematical tools needed for this setting, including ways to break the switching process into predictable and random parts and a way to represent randomness using compensated counting processes. These tools are then used to set up the equations needed for a necessary condition for optimal control.
- **Why it matters**: Optimal control under random regime switching appears in finance, insurance and engineering models, so the tools may be useful there. The text does not show any applications or numerical examples, so its practical reach is unclear from the abstract alone.
- **Background needed**: - Stochastic differential equations: equations driven by random noise (Brownian motion).
- Forward-backward SDEs (FBSDEs): a forward random process coupled with a backward equation that is solved from a terminal condition.
- Stochastic maximum principle: a necessary condition that an optimal control must satisfy, analogous to Pontryagin's principle in deterministic control.
- Semi-Markov process: a state-switching process where waiting times in each state need not be exponential, and may depend on the next state.
- Markov renewal process: the underlying framework that generates the jump times and states.
- Filtration: the record of information available up to each time.
- Martingale and semimartingale: fair-game-type random processes and their broader decomposition into a trend plus a martingale part.
- Compensated counting process: a count of jumps with its expected growth subtracted, leaving a zero-mean random process.
- Convex control domain: the set of allowed controls is convex, which is needed for the variational argument. · level: research-level

<details><summary>Original abstract</summary>

This paper establishes a necessary stochastic maximum principle for coupled forward-backward stochastic differential equations with finite-state semi-Markov switching and a convex control domain. The switching process is constructed from a Markov renewal process with a general kernel, allowing dependence between the holding time and the next state conditional on the current state. New semimartingale decompositions of the semi-Markov process and its transition-counting processes are derived. A martingale representation theorem under the filtration jointly generated by the semi-Markov process and an independent Brownian motion is given by these compensated counting processes. This representation enables a standard formulation of backward stochastic differential equations in this filtration, for which well-posedness is established. These results provide the foundation for the variational analysis underlying the necessary stochastic maximum principle.

</details>

### [Mean-field limits and fluctuations for nonlinear Hawkes systems with intensity-dependent class switching](https://arxiv.org/abs/2612.24447)
*Linyu Bai, Yujie Ma, Qingshan Yang* · `math.PR` · arXiv:2612.24447v1 · relevance 0.18

- **In one sentence**: The paper proves mean-field limits, propagation of chaos and a functional central limit theorem for interacting nonlinear Hawkes processes whose particles switch among finitely many classes at rates that depend on their event intensity, with the Gaussian limit described by a linear stochastic Volterra equation.
- **In plain words**: The paper studies a large population of particles that each produce random events, where an event makes the particle more likely to trigger further events, and each particle also belongs to one of a few hidden classes that can change over time. The authors show that as the population grows, the system behaves like a single typical particle with a self-consistent description, and they derive how the fluctuations around that behaviour are distributed. They also note that the class-switching response to changes in event rate adds an extra term to these fluctuations, which they express in closed form.
- **Why it matters**: Hawkes-type models are used to describe self-exciting event data such as social media activity, and the paper's claim is that accounting for class membership that responds to activity changes the fluctuation picture. The text supports the theoretical results and a numerical check and a MathOverflow application, but the practical reach beyond these examples is not established in the summary.
- **Background needed**: - Hawkes process: a random event process where each event temporarily raises the chance of further events.
- Intensity: the instantaneous rate at which a particle produces events.
- Mean-field limit: the behaviour of a very large interacting system approximated by one representative particle.
- Propagation of chaos: the property that particles become approximately independent as the population grows.
- Empirical measure: the distribution of states across the population, here over paths.
- Functional central limit theorem: a result saying that rescaled fluctuations over time converge to a Gaussian process.
- Volterra equation: an equation whose solution at a time depends on its past through a kernel (a weighting function).
- Resolvent: an operator that solves such a Volterra equation in explicit form. · level: research-level

<details><summary>Original abstract</summary>

We study mean-field interacting nonlinear Hawkes processes in which each particle carries a latent class taking values in a finite set. Class-transition rates depend on the particle's event intensity, while the current class modulates the baseline input and the classes of both interacting particles at past event times determine the interaction weights. Under suitable regularity assumptions, we establish a unique self-consistent mean-field limit, quantitative propagation of chaos and convergence of the joint empirical path measure. Our main result is a functional central limit theorem for class-specific empirical mean counts. The limiting Gaussian process solves a linear stochastic Volterra equation. Using a backward value functional, we identify the additional kernel term arising from the response of class switching to intensity perturbations and derive an explicit resolvent representation. Numerical experiments and an application to MathOverflow illustrate the theoretical approximations and the predictive value of dynamic class membership.

</details>

## Differential geometry

### [Homogeneous Lorentzian four-manifolds and Lie groups](https://arxiv.org/abs/2612.24917)
*E. Garc\'ia-R\'io, I. Guti\'errez-Rodr\'iguez, R. Rodr\'iguez-Gigirey et al.* · `math.DG` · arXiv:2612.24917v1 · relevance 0.26

- **In one sentence**: The paper classifies four-dimensional homogeneous Lorentzian manifolds, showing each is locally symmetric, a Lorentzian Lie group, a homogeneous plane wave, or a non-reductive homogeneous space, and uses this to finish the classification of non-trivial conformally Einstein ones.
- **In plain words**: The paper studies four-dimensional curved spaces with a Lorentzian (space-time-like, one time and three space directions) geometry that look the same at every point. The authors show that every such space falls into one of a few known families. They then use this list to complete a classification of which of these spaces are conformally Einstein, meaning they can be rescaled locally to become Einstein spaces.
- **Why it matters**: Homogeneous spaces are the most symmetric curved spaces, so a complete list gives a clear reference set for testing general geometric claims. The link to conformally Einstein spaces ties the result to questions in general relativity, though the text itself does not detail any physical application.
- **Background needed**: - Manifold: a space that locally looks like flat Euclidean space, possibly curved overall.
- Lorentzian metric: a way of measuring distances with one time-like and three space-like directions, as in relativity.
- Homogeneous: the geometry looks the same from every point, so the space has enough symmetries to move any point to any other.
- Locally symmetric: curvature is preserved by parallel transport; a strong form of symmetry.
- Lie group: a smooth group of transformations (such as rotations) that is also a smooth space.
- Plane wave: a specific family of Lorentzian spaces modelling gravitational waves.
- Conformally Einstein: the space can be rescaled by a smooth factor so that its Ricci curvature is proportional to the metric, the Einstein condition. · level: research-level

<details><summary>Original abstract</summary>

We show that every four-dimensional homogeneous Lorentzian manifold is either locally symmetric or locally isometric to a Lorentzian Lie group, a homogeneous plane wave or a non-reductive homogeneous space. As an application, we complete the classification of non-trivial conformally Einstein homogeneous Lorentzian four-manifolds.

</details>

### [A sandbox for infinite dimensional Riemannian geometry](https://arxiv.org/abs/2612.24465)
*Sylvain Arguillere, Martin Bauer, Sadashige Ishida et al.* · `math.DG` · arXiv:2612.24465v1 · relevance 0.20

- **In one sentence**: The paper introduces a family of diagonal Sobolev metrics on Sobolev sequence spaces, inspired by a metric of Magnani and Tiberio, as a simple model in which phenomena of infinite-dimensional Riemannian geometry (geodesics, geodesic distance, curvature) can be studied together.
- **In plain words**: Geometry is usually studied on shapes with finitely many dimensions, but some spaces have infinitely many directions, and there the usual rules can behave strangely. This paper builds a deliberately simple test space with a family of measuring rules (metrics) that can be tuned, so that several of these strange behaviors can be studied side by side. The authors' aim is a clear framework rather than a specific application.
- **Why it matters**: Several unusual effects in infinite-dimensional geometry have so far been seen only in separate, technical examples; a single simple setting may make their relationships easier to see. The text does not report new theorems or numerical results in the excerpt, so its concrete impact is not clear from what is given.
- **Background needed**: - Riemannian metric: a rule for measuring lengths and angles on a curved space, which defines geodesics (locally shortest paths) and curvature.
- Geodesic distance: the length of the shortest path between two points under such a rule.
- Sobolev space: a space of functions whose smoothness is measured by how their derivatives are square-integrable; a Sobolev sequence space is the analogous space of infinite sequences of numbers with weighted sizes.
- Diagonal metric: a metric where each coordinate direction is scaled separately, with no cross-terms, which keeps the calculations simple.
- Infinite dimensions: unlike finite-dimensional spaces, such spaces can have behaviors such as geodesic distances that do not match the expected ones. · level: research-level

<details><summary>Original abstract</summary>

Many phenomena that distinguish infinite-dimensional Riemannian geometry from the finite-dimensional theory are known only through technically involved examples spread across different settings. This article presents a simple sandbox in which these phenomena can be studied in a unified manner. Inspired by a Riemannian metric introduced by Magnani and Tiberio, we introduce a family of diagonal Sobolev metrics on Sobolev sequence spaces. This family is sufficiently general to model different behaviors of geodesics, geodesic distance, and curvature. The central motivation of this article is not the study of a particular geometry tied to a specific application but the introduction of a simple framework for investigating these phenomena, making their relations to one another transparent.

</details>

## Partial differential equations

### [Dispersion for the wave equation outside a general strictly convex obstacle in R^3 - with Dirichlet or Neumann boundary conditions](https://arxiv.org/abs/2612.24927)
*Oana Ivanovici* · `math.AP` · arXiv:2612.24927v1 · relevance 0.20

- **In one sentence**: The paper proves frequency-localized pointwise dispersive decay for the wave equation outside a smooth strictly convex obstacle in three dimensions, for Dirichlet boundary conditions, and a free-space dispersive estimate for Neumann boundary conditions, yielding loss-free global Strichartz estimates for Neumann waves.
- **In plain words**: The paper studies how waves spread out when they travel through three-dimensional space around a smooth, rounded (strictly convex) solid object. Earlier work by Smith and Sogge left open how quickly the wave's size shrinks at a fixed point over time, and this paper fills that gap for the Dirichlet case, where the wave vanishes on the object's surface. For the Neumann case, where the wave's normal slope is fixed on the surface, the authors obtain a free-space dispersive estimate and, as a consequence, sharper overall bounds on the wave's size over time.
- **Why it matters**: Dispersion bounds control how fast waves fade and are a standard tool for proving that nonlinear wave equations have well-behaved solutions. The text does not say what applications it feeds into, so its wider impact is uncertain from this abstract alone.
- **Background needed**: - Wave equation: a PDE describing how waves (sound, light, vibrations) propagate over time.
- Obstacle problem: studying waves in the region outside a solid object, which here has a smooth, strictly convex (everywhere-curving-outward, like a ball) boundary.
- Dirichlet vs. Neumann boundary conditions: rules for the wave at the object's surface; Dirichlet fixes the wave's value there (often zero), Neumann fixes its normal derivative (slope).
- Dispersive estimate: a bound showing that a wave's amplitude at a point decays as time passes, the way ripples in a pond flatten out.
- Strichartz estimates: bounds on how much a wave's size is controlled in space and time, measured in mixed norms; they are key to well-posedness of nonlinear wave equations.
- Frequency localization: restricting attention to waves with a narrow band of oscillation speeds.
- Critical line 1/p + 1/q = 1/2: the exponent pairs at which the scaling of the estimates is exactly balanced. · level: research-level

<details><summary>Original abstract</summary>

We consider the wave equation outside a smooth strictly convex obstacle in dimension three. The Strichartz estimates of Smith and Sogge for the Dirichlet problem left open the question of pointwise decay in this setting. We prove the frequency-localized estimate uniformly in the source and observation points and for all times. We also obtain the free-space dispersive estimate for the Neumann problem. For Neumann waves this yields global Strichartz estimates without loss, including all finite pairs on the critical line 1/p+1/q=1/2.

</details>

### [An Elementary Derivation of the Fundamental Solution of the Wave Equation in All Dimensions](https://arxiv.org/abs/2612.23578)
*Ming Yang, Xiao-Liu Wang* · `math.AP` · arXiv:2612.23578v1 · relevance 0.15

- **In one sentence**: The paper gives a self-contained, calculus-only derivation of the fundamental solution of the wave equation in every integer dimension, using spherical coordinates in Fourier space, exponential regularization, and the complex power function.
- **In plain words**: The paper is about the mathematical formula describing how a sharp disturbance, such as a flash of light or a sound pulse, spreads out over time in a space of any whole-number dimension. The author derives that formula using only single-variable calculus, avoiding the heavier special-function and distribution-theory tools usually used. The text also links a known physical pattern, clean wavefronts in odd dimensions versus lingering wakes in even dimensions, to whether a certain power function has a branch or not.
- **Why it matters**: Its value is pedagogical: it may make a standard result accessible to students who have not met Bessel functions or distributions. The text does not claim new results, and its connection to Huygens' principle is presented as an explanation of a known pattern rather than a new finding.
- **Background needed**: - The wave equation describes how waves (sound, light, ripples) propagate through space and time.
- A fundamental solution is the response to a single sharp impulse at one point and one instant; other solutions are built from it.
- Fourier transform: rewriting a function in terms of its frequencies, which often turns differential equations into algebra.
- Huygens' principle: in some dimensions a signal arrives as a sharp front and then goes quiet; in others it leaves a lasting tail or wake.
- Complex power function z^a: for whole-number exponents it is single-valued; for fractional exponents it has a branch cut, meaning it can go around a point and not return to its starting value.
- Dirac delta: an idealized spike of zero width and unit total mass, approximated by narrow bumps in limit arguments. · level: research-level

<details><summary>Original abstract</summary>

We give an elementary, self-contained derivation of the fundamental solution for the wave equation in every integer dimension. The argument uses only single-variable calculus: spherical coordinates in Fourier space, exponential regularization, and the complex power function. Huygens' principle---sharp wavefronts in odd dimensions, wakes in even ones---is seen to arise from the single-valuedness or branching of $z^{(n-1)/2}$, because the exponent $(n-1)/2$ is an integer when $n$ is odd and a half-integer when $n$ is even (Figure~\ref{fig:branch}). No Bessel functions, special-function identities, the theory of tempered distributions, or radial transform formulas are needed; the only limiting processes used are the classical approximate identities for the Dirac delta, and the passage to the limit is justified by explicit elementary estimates.

</details>

## Harmonic analysis

### [Rough Oscillatory Singular Integrals](https://arxiv.org/abs/2612.23089)
*Laith Hawawsheh, Ahmad Al-Salman, Yibiao Pan* · `math.CA` · arXiv:2612.23089v1 · relevance 0.22

- **In one sentence**: The paper gives a complete L^p boundedness theory, for all 1<p<infinity, of oscillatory singular integrals with polynomial phase, rough mean-zero kernels in L log L, and radial modulating functions h satisfying only an averaged integrability condition.
- **In plain words**: The paper studies a kind of averaging operator that smooths a function by weighting nearby values with a rapidly spinning phase and an uneven kernel. It asks for which kinds of rough weights the operator still behaves well when measured in the standard L^p size scale. The authors claim a complete answer for every p strictly between 1 and infinity, with the size bound depending only on the polynomial's degree and not on its specific coefficients.
- **Why it matters**: Operators like this sit at the crossroads of harmonic analysis and partial differential equations, where oscillatory kernels arise in wave and Fourier-type problems. The abstract's main point is the removal of smoothness assumptions on the kernel, which may matter for applications where the kernel is not nice; the text does not say which specific applications are affected.
- **Background needed**: - Singular integral: an operator that averages a function against a kernel with a 1/|x-y|^n singularity, a standard tool for smoothing and bounding functions.
- L^p boundedness: whether the output's p-th power integral is controlled by the input's, for a given p; 1<p<infinity is the usual range.
- Oscillatory kernel: the factor e^{iP(x,y)} spins rapidly in phase, which can cancel contributions and make the operator better behaved.
- Polynomial phase P(x,y): a polynomial in the variables that sets the oscillation.
- Mean zero and L log L: the kernel's average over directions is zero, and it is slightly more than integrable, a weak regularity assumption.
- Radial function h: depends only on distance |x-y|; the condition given is an averaged size restriction on h rather than pointwise smoothness. · level: research-level

<details><summary>Original abstract</summary>

Let $P$ be a real polynomial on $\mathbb{R}^{n}\times \mathbb{R}^{n}$, let $% \Omega \in L\log L$ have mean zero, and let $h$ be a radial function satisfying only the averaged integrability condition $\sup_{R>0}R^{-1}% \int_{0}^{R}|h(t)|^{\gamma }\,dt<\infty $ for some $\gamma >1$. We provide a complete solution of the $L^{p}(\mathbb{R}^{n})$ boundedness problem for the oscillatory singular integral $T_{P,\Omega ,h}f(x)=\int_{\mathbb{R}^{n}}e^{iP(x,y)}\,\frac{h(|x-y|)\,\Omega (x-y)}{|x-y|^{n}}\,f(y)\,dy$ for all $1<p<\infty $, with a bound independent of the coefficients of $P$ but possibly depending on its degree.

</details>

### [Persistence and shadowing for linear operators](https://arxiv.org/abs/2612.23589)
*C. A. Morales, H. Villavicencio* · `math.FA` · arXiv:2612.23589v1 · relevance 0.16

- **In one sentence**: The paper studies persistence, shadowing and L-shadowing for linear operators on Banach and Hilbert spaces, proving non-persistence results for expansive and equicontinuous operators and relating these properties to strong persistence and topological stability.
- **In plain words**: The paper asks when a rule that moves points around a space (here, a linear map on an infinite-dimensional space) keeps behaving well under small errors. Roughly, it asks whether a slightly sloppy sequence of steps can always be matched by a true trajectory of the rule. The authors prove that certain classes of such maps fail this test, and they show that two related versions of the test coincide for linear maps.
- **Why it matters**: The results sharpen which linear systems are robust to small errors, a question that sits within dynamical systems theory. The text does not indicate applications beyond this theoretical setting, so its wider significance is uncertain.
- **Background needed**: - Linear operator: a linear map sending vectors of a space to vectors of the same space, such as a matrix acting on vectors but in possibly infinite dimensions.
- Banach space / Hilbert space: complete spaces with a notion of length (norm); Hilbert spaces also have angles (inner product).
- Expansive operator: a map under which nearby points are pushed apart at some scale.
- Equicontinuous operator: a family of iterates that all change by controlled amounts, so no iterate stretches points unevenly.
- Persistence (Lewowicz): a property that a map's dynamics remain meaningful under small perturbations of the map.
- Shadowing: every approximate trajectory (with small errors at each step) lies close to a true trajectory; L-shadowing is a variant requiring the true trajectory to be chosen in a specified way.
- Strong persistence, topological stability: stronger or related robustness notions.
- Normal operator: a linear map that commutes with its adjoint, a well-behaved class in Hilbert spaces. · level: research-level

<details><summary>Original abstract</summary>

We prove that an expansive linear operator on an infinite-dimensional Banach space is not persistent in the sense of Lewowicz \cite{l}. The same holds for an equicontinuous linear operator on any Banach space. We show that shadowing and $L$-shadowing are equivalent for linear operators and that strong persistence implies both properties. No normal operator on an infinite-dimensional Hilbert space is strongly persistent. We also compare persistence with topological stability and shadowing on closed smooth manifolds and Banach spaces.

</details>

## Complex analysis

### [Entire curves on surfaces of general type](https://arxiv.org/abs/2612.24584)
*Bin Guo, Lei Hou, Song-Yan Xie* · `math.CV` · arXiv:2612.24584v1 · relevance 0.07

- **In one sentence**: The paper claims a proof of the Green–Griffiths–Lang conjecture for smooth complex projective surfaces of general type, showing that the images of all nonconstant entire curves lie in a finite union of rational and elliptic curves.
- **In plain words**: The paper studies entire curves, which are smooth, never-ending complex-valued paths that can be drawn across a surface without any "holes" or "edges." It concerns a long-standing guess about which surfaces of a certain broad type can host such curves, and says that the guess is now proved. The main result is that every such curve is confined to a small, finite collection of simple shapes on the surface.
- **Why it matters**: The Green–Griffiths–Lang conjecture is a well-known open question linking complex geometry and the study of how curves can sit on algebraic surfaces, so a proof would settle a major question in the area. The text itself gives only the abstract-level outline; the wider significance and the reliability of the argument should be judged by specialists.
- **Background needed**: - Complex projective surface: a higher-dimensional analogue of a smooth algebraic curve, described by polynomial equations over complex numbers.
- Surface of general type: a surface whose geometry is "as complicated as possible" in a precise sense, roughly meaning it has many independent pluricanonical forms.
- Entire curve: a holomorphic map from the whole complex plane into the surface, i.e. a smooth curve that is defined everywhere and never blows up.
- Green–Griffiths–Lang conjecture: the expectation that entire curves on such surfaces are all contained in a proper algebraic subvariety, here made explicit as a finite union of rational and elliptic curves.
- Foliation and leaves: a way of slicing a space into families of disjoint curves (leaves); the abstract uses this as a tool in the argument.
- Zariski dense: a curve that is not trapped inside any proper algebraic subset of the surface. · level: research-level

<details><summary>Original abstract</summary>

We prove the Green--Griffiths--Lang conjecture for smooth complex projective surfaces of general type. The images of all nonconstant entire curves form a finite union of rational and elliptic curves. From a Zariski dense entire curve we would obtain, by lifting and averaging disks, a measured family of leaves of a foliation. Almost every marked point would lie on a leaf biholomorphic to $\mathbb{C}$, with disk area asymptotic to a positive multiple of the radius. A parallel flag would force the circular mean of the log norm of every nonzero parallel normal vector to grow at least linearly. For one such vector, comparison with nearby leaves makes even the mean of the positive part sublinear along dyadic radii.

</details>

### [Density of Ideals and the Topological Hilbert Nullstellensatz in Hardy Spaces](https://arxiv.org/abs/2612.24605)
*Shuyan Chen, Kunyu Guo, Kai Wang* · `math.FA` · arXiv:2612.24605v1 · relevance 0.07

- **In one sentence**: The paper characterizes when an ideal generated by finitely many holomorphic functions is dense in the Hardy space H^2 of a finite product of bounded strongly pseudoconvex domains with real-analytic boundaries, and settles the Douglas–Paulsen conjecture for polydiscs and unit balls.
- **In plain words**: The paper studies a question about function spaces: given a few functions that are smooth and well-behaved on a region in several complex variables, when can every function in the space be approximated arbitrarily well by combinations of them? The authors show that, for the kinds of regions considered, this happens exactly when the functions have no common zero inside the region. This answers a long-standing conjecture of Douglas and Paulsen for polydiscs and unit balls.
- **Why it matters**: It settles a named open conjecture in a specific setting, which is the main reason it matters. The text does not say how broadly the methods apply beyond the listed domains, and I cannot judge the wider impact from the abstract alone.
- **Background needed**: - Hardy space H^2: a space of holomorphic (complex-differentiable) functions on a domain, with a norm based on boundary values; think of it as a Hilbert space of functions.
- Ideal: a set of functions closed under addition and multiplication by any holomorphic function; here, the combinations of a finite set of generators.
- Dense: every function in the space can be approximated arbitrarily closely by functions in the ideal.
- Common zero: a point in the domain where all generating functions vanish simultaneously.
- Strongly pseudoconvex domain: a region in complex space with a boundary that curves convexly in the complex sense, similar to a ball.
- Polydisc and unit ball: standard model domains in several complex variables.
- Douglas–Paulsen conjecture: a proposed density criterion for ideals in such spaces, which this paper proves in the stated cases. · level: research-level

<details><summary>Original abstract</summary>

We study the density of ideals in the Hardy space $H^2(\Omega)$, where $\Omega$ is a finite product of bounded strongly pseudoconvex domains with real-analytic boundaries. We prove that an ideal of $A^\infty(\Omega)$ generated by finitely many functions holomorphic on a neighborhood of $\overline{\Omega}$ is dense in $H^2(\Omega)$ if and only if its generators have no common zero in $\Omega$. As a consequence, we settle the Douglas--Paulsen conjecture for polydiscs and unit balls of arbitrary dimension.

</details>

## Operator algebras and spectral theory

### [Automatic maximality of subdiagonal algebras](https://arxiv.org/abs/2612.23100)
*Guoxing Ji* · `math.OA` · arXiv:2612.23100v1 · relevance 0.24

- **In one sentence**: The paper shows that every σ-weakly closed subdiagonal algebra inside a von Neumann algebra, taken with respect to a faithful normal conditional expectation, is automatically maximal.
- **In plain words**: This is a result about special collections of operators (mathematical objects acting on a space, like matrices but infinite-dimensional) that sit inside a larger collection. The paper proves a claim that such a collection, under the stated conditions, cannot be enlarged while keeping its defining properties. The text given is only the abstract, so the method of proof is not described here.
- **Why it matters**: Maximality results tell us that a structure is already as large as it can be, which helps classify these algebras. The abstract alone does not show how the result connects to other work, so its wider significance is unclear from this text.
- **Background needed**: - Von Neumann algebra: a self-adjoint algebra of bounded operators on a Hilbert space, closed under weak limits.
- Subdiagonal algebra: a subalgebra whose defining conditions mimic upper-triangular matrices, relative to a conditional expectation.
- Conditional expectation: a projection-like map that averages an algebra onto a subalgebra while preserving structure.
- Faithful normal: the map loses no positive information and respects limits of increasing nets.
- Maximal: no strictly larger subdiagonal algebra exists inside the ambient algebra with the same properties.
- σ-weakly closed: closed under a certain topology of weak limits. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathcal M$ be a von Neumann algebra and $\mathfrak A$ a $\sigma$-weakly closed subdiagonal algebra of $\mathcal M$ with respect to a faithful normal conditional expectation $\Phi$. We prove that $\mathfrak A$ is automatically maximal.

</details>

### [Hyperreflexivity and tensor products](https://arxiv.org/abs/2612.23201)
*G. K. Eleftherakis* · `math.OA` · arXiv:2612.23201v1 · relevance 0.22

- **In one sentence**: The paper studies how hyperreflexivity and complete hyperreflexivity behave under weak* closed spatial tensor products, including an abelian von Neumann algebra tensored with a hyperreflexive operator space, injective von Neumann algebras tensored with completely hyperreflexive spaces, and a counterexample involving increasing unions of hyperreflexive dual operator algebras.
- **In plain words**: This is a pure mathematics paper about operators, which are mappings acting on infinite-dimensional spaces, and about a property called hyperreflexivity: roughly, whether an object is determined by the simple "moves" that leave it unchanged. The question is how this property survives when two such structures are combined in a product. The authors prove several positive results for particular kinds of combinations, a partial converse in a special separable case, and construct an example where a limit of nice objects fails to have the property.</plain>
<parameter name="why">The text gives the main results but not their wider significance, so the broader impact is unclear from this text alone. It belongs to the study of how structural properties of operator algebras behave under tensor products, a topic of interest to specialists in that area.
- **Background needed**: - Operator space: a space of bounded linear maps on a Hilbert space, studied with matrix-level norms.
- Von Neumann algebra: a self-adjoint algebra of operators closed in the weak* topology, the analogue of measurable functions in quantum settings.
- Abelian von Neumann algebra: a commutative one, which for separable cases is like functions on a measure space.
- Weak* closed spatial tensor product: a way of combining two operator algebras into a larger one, closed under a weak topology.
- Reflexivity and hyperreflexivity: properties saying an operator algebra or space is determined by its invariant subspaces or local "approximately fixed" behaviour, with a constant measuring how tightly this holds.
- Complete hyperreflexivity: the matrix-level version of hyperreflexivity; injective von Neumann algebra: one with a strong extension property for maps. · level: research-level

<details><summary>Original abstract</summary>

We investigate the behaviour of hyperreflexivity and complete hyperreflexivity under the formation of weak* closed spatial tensor products. We show that the tensor product of an abelian von Neumann algebra M and a hyperreflexive operator space X is hyperreflexive, with hyperreflexivity constant at most k(X) + 4. In the case where M is a separably acting maximal abelian selfadjoint algebra and X is a separably acting dual operator algebra, we establish the converse implication. Furthermore, we prove that the tensor product of an injective von Neumann algebra and a completely hyperreflexive operator space is completely hyperreflexive, and obtain an estimate for its complete hyperreflexivity constant. Finally, we construct an increasing sequence of hyperreflexive dual operator algebras with uniformly bounded hyperreflexivity constants whose union has a non-hyperreflexive weak* closure.

</details>

## Algebra

### [Commutative post-Lie algebra structures on solvable Lie algebras with naturally graded filiform nilradical](https://arxiv.org/abs/2612.24972)
*Zohida Raxmatova* · `math.RA` · arXiv:2612.24972v1 · relevance 0.24

- **In one sentence**: Classifies commutative post-Lie algebra structures on complex solvable Lie algebras whose nilradicals are naturally graded filiform Lie algebras of two types, covering nine families, with derivation algebras computed explicitly.
- **In plain words**: This paper is about a precise classification problem in abstract algebra: how many essentially different ways a certain kind of algebraic structure (called a commutative post-Lie algebra structure) can be placed on a family of solvable Lie algebras, which are algebraic objects describing continuous symmetries. The authors work through nine families of these algebras by explicit calculation. They report that most cases give a one-parameter family of structures, with exceptions that allow larger families, and that each family has only finitely many isomorphism classes.
- **Why it matters**: The text shows a complete classification for these specific families, which is the kind of result specialists use as a checked reference case. It is unclear from the text what wider applications it has; the abstract does not say how these structures are used beyond algebra itself.
- **Background needed**: - Lie algebra: an algebraic structure describing infinitesimal symmetries, with a bracket operation.
- Solvable Lie algebra: one that can be built up through a chain of simpler pieces, roughly "almost commutative".
- Nilradical: the largest nilpotent ideal inside a solvable Lie algebra; filiform means it is close to a single chain of brackets.
- Naturally graded: the algebra splits into layers by degree, with brackets respecting that grading.
- Derivation algebra: the set of ways the algebra can be smoothly self-mapped while keeping its bracket; used to find symmetries.
- Post-Lie structure: an extra product compatible with the bracket, arising in areas such as pre-Lie and operad theory.
- Isomorphism class: a grouping of structures that are equivalent after renaming the basis. · level: research-level

<details><summary>Original abstract</summary>

We study commutative post-Lie algebra structures (CPA structures) on complex solvable Lie algebras whose nilradicals are naturally graded filiform Lie algebras of two types. We consider nine families of such algebras and determine their full derivation algebras through explicit computations. Using these results, we classify all CPA structures on each family and describe their isomorphism classes. In most cases, the structures form a one-parameter family and take values in the centre of the nilradical. We also identify exceptional cases that admit larger families of CPA structures, including non-nilpotent structures. Finally, we show that each algebra of these families has finitely many isomorphism classes of CPA structures and determine their numbers.

</details>

### [$C_4$-freeness of enhanced power graphs of finite groups](https://arxiv.org/abs/2612.24221)
*Daniela Bubboloni, Francesco Fumagalli, Cheryl Praeger* · `math.GR` · arXiv:2612.24221v1 · relevance 0.17

- **In one sentence**: The paper characterises which finite nonabelian simple groups have an enhanced power graph with no induced 4-cycle (C4-free).
- **In plain words**: This paper studies a network built from a group, which is a collection of symmetries or abstract elements that can be combined. In the network, two elements are linked when they generate the same cyclic (repeating) subgroup. The authors identify exactly which finite nonabelian simple groups produce a network with no four-cornered loop that is induced, meaning the four points form a cycle with no shortcut between opposite corners.
- **Why it matters**: The text only gives the problem statement and the main question, so the exact classification and its method are not visible here. It fits within the study of graphs attached to groups, where structural restrictions such as forbidden subgraphs are a common way to narrow down which groups have simple structure.
- **Background needed**: - Group: a set with an operation that combines elements and can be undone, such as rotations of a shape.
- Finite nonabelian simple group: a finite group with no nontrivial proper normal subgroups and where the order of combining elements matters.
- Cyclic subgroup: the set of powers of a single element, which repeats around in a loop.
- Enhanced power graph: a graph whose vertices are the group elements, joined when two elements lie in a common cyclic subgroup.
- Induced 4-cycle (C4): four vertices forming a cycle where no extra edge joins opposite vertices.
- Graph theory: the study of vertices connected by edges, here used to read structure from group properties. · level: research-level

<details><summary>Original abstract</summary>

The enhanced power graph, $\mathcal{E}(G)$, of a group $G$ has vertex set $G$ and two elements are adjacent if they generate a cyclic subgroup. We characterise the finite nonabelian simple groups $G$ whose enhanced power graph is $C_4$-free, namely it has no induced $4$-cycles.

</details>

## Representation theory

### [The Aganagic-Frenkel-Okounkov Conjecture at Irrational Levels](https://arxiv.org/abs/2612.23968)
*Tomoyuki Arakawa, Hao Li* · `math.QA` · arXiv:2612.23968v1 · relevance 0.23

- **In one sentence**: The paper proves the braided tensor category version of the Aganagic-Frenkel-Okounkov conjecture for all simple Lie algebras at irrational (non-rational) levels k, via Drinfeld-Sokolov reduction to principal W-algebras, and determines the semisimple rigid category of C_1-cofinite W-modules with its fusion rules and braiding correction.
- **In plain words**: This is a pure mathematics paper about symmetry structures in quantum field theory-style algebra. It concerns a conjectured equivalence between two families of mathematical objects built from a Lie algebra (a standard symmetry structure) at a chosen "level," a number that sets how strongly the symmetry is twisted. The authors prove the conjecture for all simple Lie algebras when the level is an irrational number, and they describe the resulting structure in detail.
- **Why it matters**: It settles a known conjecture in a case that was previously open, and it links representation theory of Lie algebras with the theory of W-algebras, a related family of symmetry algebras. The text does not establish wider applications, so the broader significance beyond this area is unclear from the abstract alone.
- **Background needed**: - Lie algebra: a mathematical model of continuous symmetry (like rotations), studied through its representations.
- Level k: a parameter in the algebra; here it is an irrational complex number, not a rational one.
- Tensor category: a collection of mathematical objects that can be combined, like a structured version of multiplying vector spaces.
- Braided tensor category: a tensor category with a consistent way of swapping two objects, which is a key feature in quantum-style symmetry.
- Drinfeld-Sokolov reduction: a procedure that turns a Lie algebra representation into a representation of a W-algebra.
- W-algebra: a larger symmetry algebra obtained from a Lie algebra, used in conformal field theory.
- Verma module, simple module, semisimple, rigid, fusion rules: standard terms for building blocks of representations and how they combine.
- Langlands dual: a paired Lie algebra whose root structure is flipped; used to label coweights. · level: research-level

<details><summary>Original abstract</summary>

Let $\bar{\mathfrak g}$ be a finite-dimensional simple Lie algebra and $k\in\mathbb C\setminus\mathbb Q$. We prove the braided tensor category version of the Aganagic-Frenkel-Okounkov conjecture at irrational levels for all simple Lie algebras. More precisely, we show that Drinfeld-Sokolov reduction induces a braided tensor equivalence between the Kazhdan-Lusztig category of $\bar{\mathfrak g}$ at level $k$ and the tensor category generated by the reductions of its Weyl modules. Our proof establishes several structural results for $C_1$-cofinite modules over the principal $\mathcal W$-algebra $\mathcal W^k(\bar{\mathfrak g})$. We show that the simple modules $T_{\lambda,\check\mu}$, parametrized by dominant integral weights and coweights, are the maximal $C_1$-cofinite quotients of their Verma modules. We prove that the category of finite direct sums of these modules is a semisimple rigid braided tensor category and determine its fusion rules in terms of the tensor product multiplicities of $\bar{\mathfrak g}$ and its Langlands dual. We further describe this category as a tensor product of two Kazhdan-Lusztig categories, with an explicit bicharacter correction to the braiding, and characterize the integral level shifts for which the corresponding braided tensor equivalence exists.

</details>

### [Wakimoto realization and screening operators for affine vertex superalgebras](https://arxiv.org/abs/2612.24305)
*Naoki Genra, Takumi Iwane, Shigenori Nakatsuka* · `math.RT` · arXiv:2612.24305v1 · relevance 0.13

- **In one sentence**: The paper gives a uniform Wakimoto realization of universal affine vertex superalgebras for basic classical simple Lie superalgebras, built by chiralizing differential-operator realizations from flag supervarieties, with Wakimoto modules and screening operators for any triangular decomposition, and shows that at generic levels the image equals the intersection of the screening kernels.
- **In plain words**: This is a paper in pure mathematics about a family of algebraic structures called affine vertex superalgebras, which arise in the study of symmetry in two-dimensional quantum field theory. The authors build a standard "free-field" description of these structures, called a Wakimoto realization, for a broad class of symmetry groups (Lie superalgebras) that include both even and odd directions. They also show that, for generic values of the level (a fixed parameter of the theory), the realization is exactly the set of objects cut out by a family of "screening" conditions. The text states these results extend the known theory from ordinary (non-super) affine vertex algebras.
- **Why it matters**: The work extends a established framework to the super setting, which is the kind of generalization that can make later computations and classification questions tractable for these algebras. The abstract does not say what concrete applications follow, so any connection to physics or other areas is something the reader would need to check in the full paper.
- **Background needed**: - Lie superalgebra: a generalization of a Lie algebra (a mathematical model of continuous symmetry) that has both even and odd (anticommuting) parts.
- Vertex algebra: an algebraic structure encoding the operator product behaviour of fields in two-dimensional conformal field theory.
- Affine vertex (super)algebra: a vertex (super)algebra built from a Lie (super)algebra at a fixed "level", a numerical parameter.
- Wakimoto realization: a way of expressing such an algebra using free fields (simpler building blocks, often bosonic or fermionic), originally from physics-inspired work.
- Screening operator: an operator whose common kernel cuts out the image of the realization.
- Triangular decomposition: a splitting of a Lie superalgebra into positive, negative and Cartan parts, used to define modules.
- Flag supervarieties: geometric spaces that generalize flag varieties to the super setting; the construction draws on them. · level: research-level

<details><summary>Original abstract</summary>

We give a uniform construction of Wakimoto realizations of universal affine vertex superalgebras associated with basic classical simple Lie superalgebras. Our construction is based on the chiralization of differential operator realizations arising from the geometry of flag supervarieties. For an arbitrary choice of a triangular decomposition, we construct a family of Wakimoto modules and the corresponding screening operators associated with the simple roots. We further show that, at generic levels, the image of the Wakimoto realization coincides with the intersection of the kernels of these screening operators. These results extend the theory of Wakimoto realizations and screening operators for affine vertex algebras to the super setting.

</details>

## Number theory

### [Counting elliptic curves over Q by conductor](https://arxiv.org/abs/2612.24983)
*Keunyoung Jeong, Gyeongwon Oh, Junyeoung Park* · `math.NT` · arXiv:2612.24983v1 · relevance 0.29

- **In one sentence**: Using Vojta's truncated height inequality (whose proof OpenAI has reportedly announced), the paper derives an asymptotic count of Q-isomorphism classes of elliptic curves with conductor below X, with main term cX^{5/6} and error O(X^{7/9+ε}).
- **In plain words**: This paper is about counting elliptic curves, which are special smooth curves defined by cubic equations that mathematicians study through whole-number data. The author notes that a recently announced proof of a known inequality (Vojta's truncated height inequality, which OpenAI has reportedly announced a proof of) implies a precise estimate for how many such curves have a "conductor," a whole-number measure of arithmetic complexity, below a given size X. The estimate is roughly a constant times X to the power 5/6, with a stated error term.
- **Why it matters**: It shows a concrete consequence of a deep inequality in arithmetic geometry, turning a statement about heights into a counting result about a well-studied family of objects. Its value depends on the status of the underlying inequality proof, which the text describes only as announced, so the result is conditional on that claim.
- **Background needed**: - Elliptic curve: a smooth cubic curve with rational coefficients, central to number theory and used in cryptography.
- Q-isomorphism class: curves counted up to a change of variables with rational numbers, so equivalent curves are counted once.
- Conductor: a positive integer that encodes the primes where a curve has bad reduction; smaller conductor means simpler arithmetic.
- Height: a measure of how "large" a rational point or curve is, roughly the size of its numerators and denominators.
- Vojta's inequality: a conjectural-style bound from Diophantine geometry relating heights to conductor-type quantities; the "truncated" version is the one used here.
- Asymptotic formula: a formula saying the count behaves like cX^{5/6} as X grows, with an error term of smaller order.
- Big-O notation: O(X^{7/9+ε}) means the error is bounded by a constant times that power, for any small ε>0. · level: research-level

<details><summary>Original abstract</summary>

We observe that Vojta's truncated height inequality, a proof of which has recently been announced by OpenAI, implies an asymptotic formula for the number of $\mathbb{Q}$-isomorphism classes of elliptic curves of conductor less than $X$. More precisely, this number is $cX^{5/6}+O_\epsilon(X^{7/9+\epsilon})$ for every $\epsilon>0$, where $c$ is an explicit positive constant.

</details>

### [Sign changes of Kloosterman sums](https://arxiv.org/abs/2612.24239)
*Kaisa Matom\"aki, Ping Xi* · `math.NT` · arXiv:2612.24239v1 · relevance 0.20

- **In one sentence**: The paper shows that Kloosterman sums Kl(1,n) take both positive and negative values for at least a constant times X/log X square-free n in (X,2X] with at most three prime factors, using a beta-sieve set-up combined with new vertical equidistribution estimates.
- **In plain words**: The paper studies a number-theory quantity called a Kloosterman sum, which is a specific arithmetic sum attached to each integer n. It asks how often these sums are positive or negative, and it shows that both signs occur for many integers that are square-free and have at most three prime factors. The authors get this by using a sieve, a counting filter that picks out integers with few prime factors, together with estimates on how evenly the sums are spread out.
- **Why it matters**: Knowing that Kloosterman sums change sign regularly is a known question in analytic number theory, and the paper refines earlier results by changing the sieve used in the argument. The text does not say how far the method could be pushed, so its wider consequences are unclear from this excerpt alone.
- **Background needed**: - Integers: whole numbers; square-free means no prime squared divides them.
- Prime factors: the primes that multiply together to give n; "at most 3" means n is a product of at most three primes.
- Kloosterman sum Kl(1,n): a sum of roots of unity over residues modulo n, a standard object in analytic number theory whose values are real numbers that can be positive or negative.
- Sieve method: a counting technique that removes integers with unwanted factors to isolate a target set; Selberg's sieve and the beta-sieve are two versions.
- Equidistribution: the idea that values of a sequence are spread evenly across a range, here used to control the sums.
- Notation: X/log X is a count that grows slightly slower than X; "≫" means "at least a constant times". · level: research-level

<details><summary>Original abstract</summary>

We prove that there exist $\gg X/\log X$ square-free integers $n\in (X,2X]$ such that the Kloosterman sum $\mathrm{Kl}(1,n)$ is positive (or respectively negative) and $n$ has at most 3 prime factors. In the proof we use a sieve method to detect products of at most three primes, and estimate the resulting sums using vertical equidistribution results for Kloosterman sums. The main difference compared to previous works on the topic is our different sieve set-up. In particular we use the $\beta$-sieve while all the previous works used Selberg's sieve. The use of the more combinatorial $\beta$-sieve simplifies the argument and allows us to take more advantage of the equidistribution results. In addition to introducing the new sieve set-up, we also prove and use new equidistribution estimates.

</details>

## Algebraic geometry

### [The elliptic Hall algebra and quarter turns on compactified Jacobians](https://arxiv.org/abs/2612.24393)
*Niccol\`o Giacomini* · `math.AG` · arXiv:2612.24393v1 · relevance 0.22

- **In one sentence**: The paper proposes a precise link between a Fourier–Mukai autoequivalence (Arinkin's sheaf kernel) of the derived category of relative compactified Jacobians and a 90-degree rotation automorphism of the elliptic Hall algebra, and defines operators that conjecturally give a categorical action of the elliptic Hall algebra, proved over the smooth-curve locus.
- **In plain words**: This is a pure mathematics paper about two kinds of symmetry that arise from curves and their associated geometric spaces (Jacobians, which parametrize line bundles on a curve). The author proposes that a known symmetry of the geometry and a rotation of an algebraic structure called the elliptic Hall algebra are two faces of the same thing. Part of the claim is proved, specifically where the curves are smooth; the wider claim about a categorical action is stated as a conjecture.
- **Why it matters**: It connects geometry of moduli spaces of curves with combinatorial and algebraic structures, which is the kind of link that has drawn interest in recent work on Hilbert schemes and knot invariants. The text only describes the proposed relation and the proven special case, so its wider significance is not established here.
- **Background needed**: - Algebraic curve: a solution set of polynomial equations, here treated as a geometric object.
- Jacobian: a space parametrizing line bundles (a way of attaching a vector-like object to each point) on a curve; compactified Jacobians add limiting objects for singular curves.
- Derived category: a refined framework for studying geometric objects through their complexes of sheaves (families of algebraic data over the space).
- Fourier–Mukai autoequivalence: a transformation that reversibly rearranges these derived-category objects, analogous to a change of coordinates.
- Elliptic Hall algebra: an algebra of operators with generators and relations, related to symmetric functions and torus knot invariants.
- Categorical action: a way of realizing an algebra's operators as functors on a derived category.
- Smooth-curve locus: the part of the family where the curves have no singularities; results proved there are a special case of the full statement. · level: research-level

<details><summary>Original abstract</summary>

This paper proposes a precise relation between two different symmetries. On the one hand we have a Fourier--Mukai autoequivalence of the derived category of relative compactified Jacobians whose kernel object is Arinkin's sheaf arXiv:1001.3868. On the other hand we have an automorphism of the elliptic Hall algebra $\mathbb{E}$ induced by a $90$ degree rotation of a particular set of generators. We define operators on the derived category of relative compactified Jacobians which conjecturally induce a categorical action of $\mathbb{E}$. This action is expected to intertwine the aforementioned symmetries under a generalized Hecke--Wilson compatibility. We give precise formulations of these statements and we prove them over the locus of smooth curves.

</details>

### [Beyond Oort's conjecture I: Dimension of moduli of abelian varieties with extra automorphisms](https://arxiv.org/abs/2612.24293)
*Ryosuke Shimada, Teppei Takamatsu* · `math.AG` · arXiv:2612.24293v1 · relevance 0.18

- **In one sentence**: The paper computes the dimensions of the loci in the moduli space of principally polarized abelian varieties over characteristic-p algebraic closures where the automorphism group is strictly larger than {±1}, and of the supersingular part of that complement, for every genus g ≥ 2 and every prime p.
- **In plain words**: The paper studies the space of all abelian varieties of a fixed dimension g over a finite-characteristic setting, which classifies geometric objects like shapes with symmetries. Most such objects have only the trivial symmetries (plus and minus the identity), and the authors ask how large the set of objects with extra symmetries is. They determine that size, measured as a dimension, for every dimension g at least 2 and every prime p.
- **Why it matters**: This settles a question in the spirit of Oort's conjecture about how the generic member of this moduli space behaves, which matters for understanding the geometry of these spaces. The text provided is only the abstract, so I cannot say which specific results or methods are new beyond the stated scope, or how the work connects to other fields.
- **Background needed**: - Abelian variety: a higher-dimensional analogue of an elliptic curve, a smooth geometric object that is also a group.
- Moduli space: a space whose points parametrize isomorphism classes of some kind of geometric object.
- Principal polarization: an extra structure on an abelian variety that makes it behave like a canonical object of its type.
- Automorphism group: the set of symmetries of an object that preserve its structure; here the generic group is just {±1}.
- Characteristic p: working over fields where arithmetic is done modulo a prime p, which changes the geometry.
- Supersingular locus: a special, small subset of the moduli space with unusually many symmetries-related properties in characteristic p.
- Dimension: the number of independent continuous parameters needed to describe a subset. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathscr A_g$ be the moduli space of $g$-dimensional principally polarized abelian varieties over $\overline{\mathbb F}_p$. Let $V$ be the open locus in $\mathscr A_g$ where the automorphism group is $\{\pm1\}$. Let $\mathscr S_g$ be the supersingular locus in $\mathscr A_g$. We determine the dimensions of $\mathscr A_g\setminus V$ and $\mathscr S_g\setminus V$ for every $g\geq2$ and every prime $p$.

</details>

## Topology

### [Renormalization Group Flow in Persistent Homology](https://arxiv.org/abs/2612.24768)
*Jeff Murugan* · `hep-th` · arXiv:2612.24768v1 · relevance 0.14

- **In one sentence**: The paper constructs a renormalisation-group flow on persistence diagrams, defines a persistent entropy as a monotone c-function along that flow, and interprets non-trivial fixed points as power-law persistence measures characterised by a persistent-homology fractal dimension.
- **In plain words**: Topological data analysis looks for shapes in data that last across many zoom levels, and physics uses a similar idea, called the renormalisation group, to track what survives when fine detail is averaged away. This paper builds a formal bridge between the two, treating the shape-summaries of data as something that can be "coarse-grained" step by step. The authors report that short-lived features get removed along this process, while long-lived ones remain, and they define a measure of persistent entropy that changes monotonically and levels off at fixed points.
- **Why it matters**: The idea of persistence as a dynamical, scale-based criterion could give data analysts a principled way to sort datasets by which features survive coarse-graining, and it links two fields that rarely share methods. The text is a short abstract and does not show worked examples or comparisons, so how far the framework works in practice is unclear from this text alone.
- **Background needed**: - Persistent homology: a method that tracks holes, loops and clusters in data as a scale parameter grows; a feature that lasts over a long range of scales is considered meaningful.
- Persistence diagram: a plot where each feature is a point, with birth and death scales; long-lived features sit far from the diagonal.
- Renormalisation group: a physics procedure that repeatedly coarse-grains a system and studies how its description changes; fixed points are states unchanged by this process.
- Critical exponent and fractal dimension: numbers describing how a quantity scales with size near a fixed point; power-law means quantities decay as a fixed power of scale.
- c-function: a quantity that decreases (or changes monotonically) along an RG flow, used as a measure of effective degrees of freedom. · level: research-level

<details><summary>Original abstract</summary>

In topological data analysis, a feature is considered meaningful if it persists across scales. In physics, this same criterion is encoded in the renormalisation group (RG). In this article, we make this correspondence precise by constructing an RG flow on the space of persistence diagrams, under which filtration scales contract and short-lived features are decimated. Persistence thereby acquires a dynamical meaning in that long-lived features are exactly those that survive course-graining, and the full RG apparatus follows quite naturally. We also define a persistent entropy and identify it as a genuine c-function. It is monotonic along the flow and stationary precisely at fixed points. The non-trivial fixed points are power-law persistence measures whose exponent is the persistent-homology fractal dimension, here recast as a critical exponent, with anomalous decay of total persistence as a computable signature. Datasets thus organise into universality classes according to the topology that coarse-graining cannot destroy.

</details>

### [Absolutely exotic fillings of 3-manifolds](https://arxiv.org/abs/2612.23757)
*Rustam Sadykov* · `math.GT` · arXiv:2612.23757v1 · relevance 0.11

- **In one sentence**: The paper shows that every nonempty closed orientable 3-manifold bounds infinitely many pairwise nondiffeomorphic compact connected orientable smooth 4-manifolds that are homeomorphic relative to the boundary, and gives n+1 such fillings for nonorientable 3-manifolds.
- **In plain words**: Mathematicians study shapes called manifolds, which are spaces that look locally like ordinary space. This paper asks about 4-dimensional shapes whose edge is a given 3-dimensional shape. It shows that for many such edges there are infinitely many different 4-dimensional shapes that fit the edge in the same way when you only look at their overall topology, yet cannot be smoothly reshaped into one another.
- **Why it matters**: It concerns the subtle gap between topological and smooth sameness in four dimensions, a area where dimension four behaves unusually. The text does not say what further consequences follow, so its wider significance beyond this specific result is unclear from the text alone.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space; a 3-manifold has 3 local directions, a 4-manifold has 4.
- Closed: compact with no boundary. Orientable: has a consistent notion of "clockwise" throughout.
- Bounds / filling: a 4-manifold whose boundary is the given 3-manifold.
- Homeomorphic relative to Y: can be continuously deformed into each other while keeping the boundary Y fixed.
- Diffeomorphic: smoothly reshapeable into each other; "nondiffeomorphic" means no smooth reshaping exists.
- Exotic: topologically the same but smoothly different, a phenomenon special to dimension four. · level: research-level

<details><summary>Original abstract</summary>

We show that every nonempty closed orientable $3$-manifold $Y$ bounds infinitely many compact connected orientable smooth $4$-manifolds which are homeomorphic relative to $Y$ and pairwise nondiffeomorphic. For nonorientable $Y$ and every positive integer $n$ we obtain $n+1$ pairwise nondiffeomorphic fillings homeomorphic relative to $Y$.

</details>

## Dynamical systems

### [Positive entropy and asymptotic action](https://arxiv.org/abs/2612.24540)
*David Bechara Senior* · `math.DS` · arXiv:2612.24540v1 · relevance 0.19

- **In one sentence**: For smooth area-preserving maps of the closed disk with positive topological entropy, the asymptotic mean action (which exists almost everywhere) fails to converge on a set of full Bowen entropy in the interior, with Hausdorff dimension above one and equal to two when area has positive metric entropy.
- **In plain words**: The paper studies repeated application of a smooth, area-preserving rule that shuffles points on a disk, and asks whether the long-run average of a quantity called "action" settles down for each starting point. Known results say it does for almost every starting point. The authors show that when the rule is chaotic enough (positive topological entropy), there is a large set of starting points, inside the disk and not on its edge, for which the average never settles.
- **Why it matters**: It sharpens the picture of where the long-run average of action can fail to exist in chaotic area-preserving dynamics, showing the failure set is not negligible in the Bowen-entropy sense even though it has measure zero for every invariant probability measure. The text does not say what broader applications it has, so its wider significance is uncertain.
- **Background needed**: - Area-preserving diffeomorphism: a smooth, invertible map of a region that keeps areas unchanged, like a stirred fluid in an idealised sense.
- Closed disk: a filled circle including its boundary; the result concerns the interior.
- Topological entropy: a measure of how fast nearby orbits diverge, i.e. the degree of chaos; positive means chaotic.
- Asymptotic mean action: the long-run average of an action quantity along an orbit, taken as time goes to infinity.
- Almost everywhere: true for all starting points except a set of zero area.
- Invariant probability measure: a way of weighting points that the map leaves unchanged.
- Bowen entropy and Hausdorff dimension: ways of measuring how large a fractal-like set is; dimension can be non-integer.
- Metric entropy: chaos measured with respect to a specific invariant measure (here, the area). · level: research-level

<details><summary>Original abstract</summary>

For a smooth area-preserving diffeomorphism of the closed disk the asymptotic mean action exists almost everywhere. We show that if the map has positive topological entropy, the limit fails to exist on a set of full Bowen entropy in the interior of the disk. This set has measure zero for every invariant probability measure. Its Hausdorff dimension is strictly greater than one, and equals two if area has positive metric entropy. No boundary condition is imposed.

</details>

### [Measures of Maximal Entropy for Markov tree-shifts](https://arxiv.org/abs/2612.23825)
*Jung-Chao Ban, Guan-Yu Lai, Cheng-Yu Tsai* · `math.DS` · arXiv:2612.23825v1 · relevance 0.17

- **In one sentence**: The paper constructs and characterizes measures of maximal entropy for totally transitive Markov tree-shifts with spectral radius one, and proves an escape-rate identity for holes in such systems under extra positivity and transitivity assumptions.
- **In plain words**: The paper studies a kind of random process that runs on branching tree-shaped structures rather than on a single line of symbols. It asks which probability measures make the process as "unpredictable" as possible, where that unpredictability is measured per finite piece of the tree. The authors build such measures and describe them in terms of how the process behaves at the tips (the sinks) of the tree, and they also relate how fast mass leaks out through a hole to the difference in complexity between the full system and the part that survives.
- **Why it matters**: Measures of maximal entropy are the standard "most typical" or least-biased descriptions of a symbolic dynamical system, so extending them from line-shaped to tree-shaped systems extends that framework. The escape-rate result links to the general theme of how open systems leak mass, though the text alone does not show further applications.
- **Background needed**: - Shift spaces: systems of infinite sequences of symbols where allowed patterns are constrained by a transition rule; tree-shifts generalize this to symbols placed on branching trees.
- Markov measure: a random configuration where each symbol's distribution depends only on its neighbour (here, parent or child) through a transition matrix.
- Topological entropy: a count of how many distinct patterns the system allows, growing with size; spectral radius of the generator matrix controls this growth.
- Measure of maximal entropy: a probability measure whose entropy equals the topological entropy of the system.
- Escape rate and survivor set: when points that fall into a hole are removed, the survivor set is what remains; the escape rate measures how fast mass leaves.
- Totally transitive: any allowed pattern can eventually be reached from any other, so the system is not split into disconnected parts. · level: research-level

<details><summary>Original abstract</summary>

We study measures of maximal entropy for totally transitive Markov tree-shifts whose generator matrix has no zero row or column and has spectral radius one. Using measure-theoretic entropy normalized by the size of finite subtrees, we construct Markov measures of maximal entropy. We also characterize these measures within the class whose transition matrices depend only on the generator, in terms of their transition matrices on the sinks. Finally, under suitable positivity and transitivity assumptions, we prove that the escape rate through a hole equals the difference between the topological entropies of the original and survivor systems.

</details>

## Combinatorics

### [Four vertices with $k$ openly disjoint cycles in digraphs](https://arxiv.org/abs/2612.24401)
*Junran Yu, Hong-Jian Lai, Xiaoyan Zhang* · `math.CO` · arXiv:2612.24401v1 · relevance 0.15

- **In one sentence**: Proves Mader's conjecture that in a strongly (k-1)-connected digraph with minimum semidegree at least k (k≥3), at least four vertices each lie on k directed cycles that pairwise share only those two vertices, with Mader's examples showing four is sharp.
- **In plain words**: This paper is about networks of one-way connections (directed graphs) and how many points in them can be reached by several separate loops. The author confirms a conjecture by Mader: in such a network that stays well connected and where every point has enough incoming and outgoing links, at least four points each sit on k loops that overlap only at those two points. Mader had already shown two such points and gave examples showing four is the most one can guarantee.
- **Why it matters**: The result settles an open question posed by Mader, and the bound of four is shown to be best possible by his examples. The text does not describe wider applications, so its broader significance beyond this line of graph theory is unclear.
- **Background needed**: - Directed graph (digraph): vertices joined by arcs with a direction, like one-way streets.
- Directed cycle: a closed loop following arcs in their direction.
- Strongly k-connected: one must remove at least k vertices to break the network into pieces that cannot reach each other.
- Minimum semidegree: the smallest number of incoming (or outgoing) arcs at any vertex.
- Openly disjoint cycles: cycles that share only a fixed pair of vertices and nothing else.
- Conjecture: a proposed statement that had not yet been proven; this paper proves it. · level: research-level

<details><summary>Original abstract</summary>

Let $D$ be a finite simple strongly $(k-1)$-connected digraph with minimum semidegree $\delta(D)$ at least $k\ge 3$. Mader proved that at least two vertices of $D$ each lie on $k$ directed cycles that pairwise only these two vertices in common (J. Graph Theory. 63 (2010), 93-105) and conjectured that at least four vertices of $D$ have this property. The bound of four is best possible, as shown by examples of Mader. In this paper, we confirm this conjecture.

</details>

### [Mutually disjoint Steiner systems $S(5, 8, 24)$ and $5$-$(24,12,48)$ designs, II](https://arxiv.org/abs/2612.23473)
*Makoto Araya, Masaaki Harada* · `math.CO` · arXiv:2612.23473v1 · relevance 0.14

- **In one sentence**: The paper uses supports of weight-8 and weight-12 codewords of the binary extended Golay code to build 100 mutually disjoint Steiner systems S(5,8,24) and 39 mutually disjoint 5-(24,12,48) designs, and gives the first simple 5-(24,12,6m) designs for m = 288, 296, 304 and 312.</one_liner>
<parameter name="plain">This paper is about arranging blocks of points in a fixed pattern so that every small group of five points appears together in the same number of blocks, a kind of tidy, balanced layout studied in combinatorics. The authors start from a famous error-correcting code, the extended Golay code, whose codewords mark out subsets of 24 positions. From these subsets they build many separate layouts that share no blocks with one another.
- **Why it matters**: The text reports counts of disjoint designs and the first examples for four specific parameter values, which is a concrete advance in a specialised area. Its wider relevance is unclear from the text alone, and it is a follow-up to earlier work on the same theme ("II" in the title).
- **Background needed**: - Block design: a collection of subsets (blocks) of a finite set, arranged so that every t-element subset lies in the same number of blocks.
- Notation S(5,8,24): a Steiner system where every 5 points of a 24-point set lie in exactly one block of size 8.
- Notation 5-(24,12,48): a 5-design on 24 points with blocks of size 12, where each 5-subset lies in 48 blocks.
- Mutually disjoint: designs that share no blocks with each other.
- Simple design: a design with no repeated blocks.
- Binary extended Golay code: a classical error-correcting code of length 24; its codewords (0/1 strings) of a given weight (number of ones) give the subsets used here. · level: research-level

<details><summary>Original abstract</summary>

Using the supports of codewords of weights $8$ and $12$ in the binary extended Golay code, we construct $100$ mutually disjoint Steiner systems $S(5,8,24)$ and $39$ mutually disjoint $5$-$(24,12,48)$ designs. The second construction yields the first examples of simple $5$-$(24,12,6m)$ designs for $m=288$, $296$, $304$ and $312$.

</details>

## Numerical analysis

### [A Structure-Preserving Finite Element Scheme for the Flory--Huggins--Cahn--Hilliard Equation with Dynamic Boundary Conditions on Complex Domains](https://arxiv.org/abs/2612.24242)
*Hanlin Guo, Guanghua Ji, Dandan Xu et al.* · `math.NA` · arXiv:2612.24242v1 · relevance 0.20

- **In one sentence**: A structure-preserving bulk-surface finite element scheme, using backward Euler in time, convex splitting and mass lumping, for the Flory–Huggins–Cahn–Hilliard equation with Liu–Wu dynamic boundary conditions on complex domains, with proofs of unique solvability, positivity, unconditional energy dissipation and an H^{-1} error estimate.
- **In plain words**: This paper studies a computer method for simulating how a mixture separates into two phases, such as oil and water, both inside a region and on its boundary surface, where the boundary can also change over time. The authors build a numerical scheme that keeps the computed values inside their physical limits and keeps the system's energy from increasing in an unphysical way. They prove these properties mathematically and check them with numerical experiments on complicated shapes.
- **Why it matters**: Phase separation with active boundaries appears in materials and biological modelling, and reliable numerical tools for such problems are needed. The text only supports a claim about the method's mathematical guarantees and tests on complex geometries; its wider practical impact is not shown in the text.
- **Background needed**: - Cahn–Hilliard equation: a model of two substances separating into domains, where the total free energy decreases over time.
- Flory–Huggins potential: a free-energy function from polymer physics that keeps the concentration strictly between -1 and 1 (the physical range).
- Dynamic boundary conditions: rules that let the boundary surface carry its own evolving concentration and exchange material with the bulk.
- Finite element method: splitting a region into small pieces (a mesh) and approximating the solution on them; it handles irregular shapes well.
- Backward Euler and convex splitting: standard ways to step forward in time stably.
- Mass lumping: a simplification of the mesh matrices that helps prove the positivity property.
- Energy dissipation and error estimates: proofs that the discrete energy does not grow and that the numerical error shrinks at a known rate in a chosen norm (here H^{-1}).
- Ritz map: a projection used in error analysis to compare the exact and numerical solutions. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we propose and analyze a structure-preserving bulk--surface finite element scheme for the Flory--Huggins--Cahn--Hilliard equation with Liu--Wu type dynamic boundary conditions. The first-order backward Euler method is adopted for time discretization based on the convex splitting of the Flory--Huggins potential, while the mass-lumped finite element method is used for spatial discretization, in which continuous piecewise linear bulk--surface finite elements are designed in both the bulk and boundary equations. The mass-lumped formulation plays an essential role in the analysis of positivity preservation for the discrete system. Theoretically, we prove that the nonlinear scheme is uniquely solvable and that the phase variable strictly lies in the physical interval $(-1,1)$ at all bulk and boundary nodes. We further establish an unconditional discrete energy dissipation law within the mass-lumped finite element framework and derive an error estimate in $H^{-1}$ for the proposed scheme. In the convergence analysis, the nonstandard Ritz map is introduced under some mass constraints to ensure the well-posedness of the $H^{-1}$ norm of the solution error. Numerical experiments verify the theoretical properties and demonstrate the applicability of the method to complex computational domains, thereby exhibiting the advantages of the finite element method for complex geometries.

</details>

### [Stabilization-free virtual element methods for the Stokes equations](https://arxiv.org/abs/2612.24007)
*Wenhao Zhu, Jikun Zhao, Bei Zhang et al.* · `math.NA` · arXiv:2612.24007v1 · relevance 0.19

- **In one sentence**: The paper proposes stabilization-free virtual element methods for the Stokes equations on general polytopal meshes, built on a computable Lagrange finite element interpolant defined on a simplicial subdivision of each polytope, and proves optimal error estimates for velocity and pressure.
- **In plain words**: The paper concerns numerical methods for simulating slow, viscous fluid flow, such as the Stokes equations, on meshes made of flexible cell shapes rather than just triangles or squares. Traditional versions of these methods need extra artificial correction terms to stay accurate and stable. The authors replace the hard-to-compute virtual functions with a simpler computable stand-in built from ordinary finite elements, which removes those correction terms.
- **Why it matters**: Removing the artificial stabilization terms could make these methods simpler to implement while keeping their accuracy on irregular meshes. The text reports optimal convergence in numerical tests and a comparison on anisotropic (stretched) meshes in a boundary-layer problem, where the new method gives smaller velocity errors than one standard alternative; the text does not say how it compares with other methods more broadly.
- **Background needed**: - Stokes equations: a standard model of slow, incompressible fluid flow, involving velocity and pressure.
- Finite element method: a common numerical technique that splits a domain into small cells and approximates the solution on each.
- Virtual element method: a generalization that allows cells of almost any polygon or polyhedron shape; its basis functions are defined implicitly rather than written out explicitly.
- Stabilization terms: extra penalty terms added to a discrete formulation to keep it well-behaved; here they are what the method avoids.
- Optimal error estimates: proofs that error shrinks at the best rate possible for the chosen polynomial degree as the mesh is refined.
- Anisotropic mesh: cells that are much longer in one direction than another, often used near boundary layers. · level: research-level

<details><summary>Original abstract</summary>

We propose a unified framework of stabilization-free virtual element methods (SFVEMs) for the Stokes equations on general polytopal meshes. This framework is built upon a computable Lagrange finite element interpolant defined on a regular simplicial subdivision of each polytope. This interpolant guarantees polynomial preservation, polynomial $\mathbf{L}^2$-orthogonality and norm equivalence. Consequently, the implicitly defined virtual element functions can be directly replaced by their corresponding interpolants within the discrete formulation, naturally eliminating the artificial stabilization terms required by traditional virtual element methods. Within this framework, we systematically develop both conforming and nonconforming SFVEMs of arbitrary order in two and three dimensions, where the corresponding finite element interpolants are concretely presented. Under standard mesh regularity assumptions, we derive the optimal error estimates for both the velocity and pressure approximations. Numerical experiments confirm the optimal convergence rates of the proposed SFVEMs. Besides, by solving a boundary-layer problem, we show that the SFVEM gives substantially smaller velocity errors than the standard virtual element method with dof-dof stabilization on anisotropic meshes.

</details>

## Logic and foundations

### [Expanding Universes \`a la Tarski](https://arxiv.org/abs/2612.24828)
*Joseph Eremondi* · `cs.PL` · arXiv:2612.24828v1 · relevance 0.22

- **In one sentence**: The paper studies how to model type theory inside type theory in an extensible way, using category-theoretic criteria for well-founded induction and sized, inductive-recursive descriptions of Tarski-style universes.
- **In plain words**: The paper is about writing the rules of formal logic-like "types" (the sorts of objects a proof assistant works with) inside that same system, so the collection of types can be extended later without starting over. The authors split the work into two parts: a general way to prove that a collection of types has certain algebraic structure, using induction, and a specific construction of such a collection using a sized notion of a "universe" of types.
- **Why it matters**: Getting type theory to describe itself in an extensible way matters for building proof assistants and for the foundations of mathematics. The text given is only a short abstract, so I cannot judge how far the results go or how they compare with existing work.
- **Background needed**: - Type theory: a formal system in which every object has a "type," used as the foundation for computer proof assistants and some mathematics.
- Universe of types: a type whose elements are themselves types, so types can be talked about inside the system.
- Tarski-style universe: a universe where each type code comes with a separate operation that gives the actual type it stands for.
- Inductive and inductive-recursive datatypes: data defined by rules for building them, possibly with functions defined alongside them.
- Well-founded induction: a proof method that works on structures with no infinite descending chains, such as trees built from smaller pieces.
- Category theory: a general language of objects and maps between them, used here to state general conditions.
- Algebraic structure: extra operations and rules (such as those of a monoid or a lattice) that an object may satisfy. · level: research-level

<details><summary>Original abstract</summary>

This work examines the problem of modelling type theory in type theory, in a way that is extensible, and how one can go about proving that a universe of types has certain algebraic structures. In doing so, we break the problem into three the following parts: (1) Using category theory to express generic sufficient criteria for when well-founded induction can be used to show an object has some algebraic structure (2) Using descriptions of inductive recursive datatypes to make a sized notion of Universe \`a la Tarski Tarski, and showing that this makes it a candidate for the generic construction in (1).

</details>

### [The Greatest Unsaturated Hintikka Set for Extensional Type Theory](https://arxiv.org/abs/2612.24449)
*Alexander Steen* · `math.LO` · arXiv:2612.24449v1 · relevance 0.18

- **In one sentence**: In extensional type theory with equality as the only logical primitive, the paper identifies the greatest unsaturated acceptable Hintikka set H+ (Steen's construction), gives four equivalent characterisations, and shows it has a unique extensional Henkin model that is standard with one individual.
- **In plain words**: This paper studies a formal logic used to check mathematical statements by computer, where a "Hintikka set" is a collection of statements that is consistent in a certain careful sense. The author shows that one particular such collection, from Steen's earlier work, is the largest possible one, and describes it in several equivalent ways. The main finding is that a statement is outside this collection exactly when a short, mechanical sequence of simplifying steps turns it into a contradiction.
- **Why it matters**: The text says that membership in this maximal set is decidable for effective signatures, so a single sentence can be tested for whether it witnesses failure of unsaturated extension. The paper also contrasts this with presentations by Brown and by Benzmüller, Brown and Kohlhase, which the text says have no greatest member; the wider significance beyond this specific logic is not stated in the text.
- **Background needed**: - Type theory: a formal system where every term has a type, such as individuals or functions between types.
- Extensional type theory: functions are equal when they give equal outputs on all inputs; equality is the only built-in logical connective here.
- Hintikka set: a set of sentences closed under logical rules that is treated as a possible description of a model; "acceptable" and "unsaturated" are technical restrictions on it.
- Henkin model: a semantic structure for higher-order logic in which quantifiers range over a designated collection of objects at each type.
- Beta-eta conversion: rules for simplifying terms by substitution and removing redundant abstractions.
- Decidable: there is an algorithm that always answers yes or no in finite time. · level: research-level

<details><summary>Original abstract</summary>

In extensional type theory with equality as the sole logical primitive, Steen's unsaturated acceptable Hintikka sets have a greatest member $H^+$ over each signature with a closed individual term. The same maximum is obtained from four conditions. A sentence lies outside $H^+$ precisely when it leads to $\bot$ by a finite sequence of $\beta\eta$-conversions, Boolean projections and functional instantiations at one fixed argument per type. Thus a single sentence witnesses failure of unsaturated extension. Membership in $H^+$ is decidable for effective signatures. Up to isomorphism, $H^+$ has a unique extensional Henkin model. It is standard and has one individual. In the presentations of Brown and of Benzm\"uller, Brown and Kohlhase the unsaturated Hintikka sets have no greatest member.

</details>

## Mathematical physics

### [The Distribution of Eigenvector Overlaps for Complex Eigenvalues of Real I.I.D. Matrices](https://arxiv.org/abs/2612.25050)
*Mohammed Osman* · `math.PR` · arXiv:2612.25050v1 · relevance 0.14

- **In one sentence**: The paper computes the limiting distribution of diagonal eigenvector overlaps for bulk complex eigenvalues of real i.i.d. random matrices, finding agreement with the complex Ginibre ensemble away from the real axis and a different behaviour near it, expressed via an integral over U(4).
- **In plain words**: The paper studies large grids of random numbers, the kind used as models in physics and statistics, and asks how sensitive their special "eigen" directions are to small changes. It looks at the complex-valued eigenvalues of matrices whose entries are real and independent. Far from the real axis, the author's result matches a well-known model with complex entries, while close to the real axis the behaviour differs.
- **Why it matters**: Eigenvector overlaps measure how non-normal (non-orthogonal) a random system is, which matters for how stable its eigenvalues are under perturbation. The text does not say what wider applications it connects to, so the broader significance is unclear from this summary alone.
- **Background needed**: - Random matrix: a matrix whose entries are random numbers; its eigenvalues are the special numbers describing its behaviour.
- Eigenvalue: a number λ such that multiplying a vector by the matrix just stretches it by λ.
- Eigenvector overlap: a measure of how far the left and right eigenvectors for one eigenvalue are from being perpendicular; large values signal non-normal sensitivity.
- i.i.d. entries: independent and identically distributed random entries.
- Complex Ginibre ensemble: the standard model of random matrices with independent complex Gaussian entries, used as a reference.
- Bulk and real axis: the bulk is the main region where eigenvalues fill a disk; the real axis is the line where real eigenvalues of real matrices sit.
- U(4): the group of 4×4 unitary matrices (complex analogues of rotations); the integral is over this group. · level: research-level

<details><summary>Original abstract</summary>

We compute the limiting distribution of the diagonal eigenvector overlaps corresponding to bulk complex eigenvalues of real random matrices with i.i.d. entries. Away from the real axis, the limit agrees with that found for the complex Ginibre ensemble. Near the real axis there is a different behaviour, which we express in terms of an integral over U(4).

</details>

### [Observables at infinity and the asymptotic relative commutant of the quasi-local algebra](https://arxiv.org/abs/2612.24209)
*Carmine De Rosa, Christiaan Josef Farielda van de Ven* · `math-ph` · arXiv:2612.24209v1 · relevance 0.13

- **In one sentence**: The paper studies the C*-algebra of global observables (observables at infinity) in the canonical representation-free construction of van de Ven, showing it is non-separable, identifying its center for quantum spin systems, and characterizing primary states via ultrafilter clustering.
- **In plain words**: In statistical mechanics, physicists sometimes want quantities that depend only on what happens "at infinity," meaning across an entire large system rather than in any finite region. This paper builds a precise mathematical algebra of such whole-system quantities, using a construction from a recent paper by van de Ven that avoids choosing a particular physical state. The authors prove several structural facts about this algebra, including that it is non-separable, and they relate it to the tail sigma-algebra familiar from classical probability.
- **Why it matters**: The work clarifies how global, boundary-type quantities sit inside the algebra of local observables, which matters for understanding phases and clustering in many-body systems. The text does not claim applications beyond this structural mathematics, so its wider impact is uncertain.
- **Background needed**: - Observable: a measurable quantity, represented in quantum theory by an operator in an algebra.
- C*-algebra: a collection of bounded operators closed under addition, multiplication, scaling and adjoints, with a norm; the basic setting for quantum statistical mechanics.
- Quasi-local algebra: the closure of observables localized in finite regions of an infinite lattice system.
- Relative commutant: the elements of one algebra that commute with every element of a subalgebra.
- Central sequence algebra: the analogous object built from sequences, used in operator algebra theory.
- Primary state and center of a GNS representation: a state whose representation has only trivial central observables; the GNS representation is the standard way to turn a state into operators on a Hilbert space.
- Ultrafilter: a maximal way of consistently choosing "large" sets, used to extend states.
- Tail sigma-algebra: events that depend only on the far-away behavior of a random system, not on any finite part. · level: research-level

<details><summary>Original abstract</summary>

In a recent work by van de Ven, a canonical, representation-free construction of global observables, also called observables at infinity, was introduced for both quantum and classical statistical mechanics. The resulting C^*-algebra, of global observables, is the relative commutant of the quasi-local algebra (canonically embedded via local families) in the quotient of the full C^*-product of the local algebras by the ideal of families vanishing along the net of finite regions. It is a net-indexed analogue of the central sequence algebra. We prove that this algebra is non-separable and, for quantum spin systems, that its center consists precisely of the classes of asymptotically scalar families. We further characterize primary states on the quasi-local algebra by a clustering property of their ultrafilter extensions with respect to global observables, and show that global observables exhaust the center of every GNS representation. In addition, we show that macroscopic averages generate a commutative C^*-subalgebra of the algebra of global observables. Finally, we discuss the commutative case and relate the construction to the tail sigma-algebra familiar from classical statistical mechanics.

</details>

## Optimization and control

### [Solving the marginal-constrained stochastic inverse problem via optimal transport](https://arxiv.org/abs/2612.23826)
*Basu Samopriya, Kim Jakwang* · `math.OC` · arXiv:2612.23826v1 · relevance 0.22

- **In one sentence**: The paper studies a stochastic inverse problem with an added marginal constraint, choosing the measure closest to the Uniform Ansatz via f-divergence, optimal transport, or weak optimal transport projections, and proves existence, uniqueness, characterization and stability (via Γ-convergence) of the solutions.
- **In plain words**: The paper deals with a problem of reconstructing a hidden joint distribution of inputs and outputs when you only observe the distribution of the outputs and also know the distribution of one part of the hidden variables. The default reconstruction, the Uniform Ansatz, may not match that extra known piece, so the authors propose three ways of picking the nearest alternative that does. They show that each choice has a well-defined answer, that it is unique and characterized under suitable conditions, and that the answers change in a stable way when the input data change slightly.
- **Why it matters**: Stochastic inverse problems arise when one must infer hidden randomness from observed outputs, so a principled and stable way to add known constraints is useful to people working on uncertainty quantification. The text does not describe applications, so its practical reach beyond this mathematical setting is unclear.
- **Background needed**: - Stochastic inverse problem: recovering a probability distribution over hidden inputs from the distribution of outputs of a map g.
- Pushforward: the distribution of g(U) when U has a given distribution.
- Disintegration: splitting a joint distribution into conditional distributions on the fibres of a map.
- Maximum-entropy / uniform measure on a fibre: the least-biased distribution consistent with the constraint.
- f-divergence and optimal transport: standard ways of measuring how far one probability distribution is from another.
- Multimarginal optimal transport and shadow projection: computational tools for the transport-based projections.
- Γ-convergence: a notion of convergence of optimization problems that guarantees limits of minimizers behave well. · level: research-level

<details><summary>Original abstract</summary>

In this paper we study the stochastic inverse problem with a marginal constraint. Given a measure $P$ on $\mathbb{U}\times\mathbb{V}$ and its pushforward $P_{\mathbb{X}} = g_{\#}P$ on $\mathbb{X}$, we assume that the $\mathbb{V}$-marginal of $P$ is a prescribed measure $P_{\mathbb{V}}$. The \emph{Uniform Ansatz}---the maximum-entropy measure obtained by disintegrating the uniform measure on each fibre $g^{-1}\{x\}$ with respect to $P_{\mathbb{X}}$---need not satisfy this additional marginal constraint. To resolve this, we propose three ways of selecting a measure for the constrained stochastic inverse problem that is closest to the Uniform Ansatz, based respectively on the $f$-divergence, optimal transport and weak optimal transport. Minimizing these functionals over the set of probability measures satisfying the pushforward and marginal constraints---that is, solving the corresponding projection problems---yields a solution of the inverse problem. Under suitable conditions we prove existence, uniqueness and characterization of the solutions to the three problems. Using $\Gamma$-convergence, we further show that the solution maps are stable in the weak topology: for any convergent sequence of input data, the associated solutions admit a subsequence converging to a solution of the problem corresponding to the limiting data. In particular, the optimal transport and weak optimal transport projections are computable via multimarginal optimal transport and shadow projection, respectively. As a byproduct of the proofs, we establish the existence of a disintegration family of $P_{\mathbb{V}}$ with respect to $P_{\mathbb{X}}$ by a multifunction argument, which is a new result in this literature.

</details>

### [Instance-Wise Acceleration of the Heavy-Ball Method via Negative Gradient Norm Regularization](https://arxiv.org/abs/2612.23803)
*Shunki Arata* · `math.OC` · arXiv:2612.23803v1 · relevance 0.17

- **In one sentence**: The paper proposes NGNR-HB, a heavy-ball gradient method applied to a recursively regularized objective with a negative gradient-norm term, aiming to improve instance-wise convergence near a local minimizer while keeping worst-case optimality.
- **In plain words**: The paper is about finding the lowest point of a smooth function, such as the bottom of a valley, using a step-by-step method that only needs gradient (slope) information. The classic heavy-ball method is known to be worst-case optimal, but its speed on a specific problem depends on how ill-conditioned that problem is, which the authors see as a limitation. They propose a variant that runs heavy-ball on a recursively regularized version of the objective and report that it can reach superlinear convergence (a very fast rate) for any function in the considered class when the regularization depth is large enough.
- **Why it matters**: It addresses a gap between worst-case guarantees and the behaviour on individual problems, which matters for practical optimization in machine learning and engineering. The text does not indicate experiments or applications, so its practical reach is unclear from the abstract alone.
- **Background needed**: - Objective function: the quantity being minimized, like error or cost.
- Local minimizer: a point where the function is lower than nearby points.
- Gradient: the vector of slopes; first-order methods use only this.
- Heavy-Ball method: gradient descent with a momentum term that carries over part of the previous step.
- Condition number of the Hessian: a measure of how stretched the valley's curvature is; large values mean slow progress.
- Worst-case vs. instance-wise rate: worst-case bounds hold over a whole function class; instance-wise rates describe performance on one specific problem.
- Superlinear convergence: error shrinks faster than any fixed geometric rate near the solution.
- Regularization: adding a penalty term to reshape the problem so it is easier to solve. · level: research-level

<details><summary>Original abstract</summary>

We study the minimization of smooth objective functions under the assumption that the initial point is sufficiently close to a local minimizer satisfying certain regularity conditions on the Hessian. In this setting, the Heavy-Ball (HB) method is known to achieve the optimal worst-case convergence rate among several classes of first-order methods. From the perspective of instance-wise optimal convergence rates, however, the optimal rate achievable by HB is determined by the condition number of the Hessian at the local minimizer. This result reveals a limitation of HB on ill-conditioned problems, despite its worst-case optimality over the considered function class. To overcome this limitation, we propose the Negative Gradient Norm Regularized Heavy-Ball (NGNR-HB) method, which applies HB to a recursively regularized objective function whose gradient is approximated using only first-order oracle information. It is shown that NGNR-HB preserves the worst-case optimality of HB among oblivious first-order methods while improving its achievable instance-wise convergence rate. In particular, for any objective function in the considered function class, NGNR-HB achieves superlinear convergence with a sufficiently large regularization depth. These results demonstrate that negative gradient norm regularization can substantially improve the instance-wise convergence properties of first-order optimization methods without sacrificing their worst-case guarantees.

</details>

## Statistics theory

### [STAIR: Multiple Testing via Screening, Transferring, and Aggregating Inverse Regression Estimators](https://arxiv.org/abs/2612.24739)
*Jiachen Sun, Yin Xia* · `stat.ME` · arXiv:2612.24739v1 · relevance 0.17

- **In one sentence**: The paper proposes STAIR, a transfer-learning procedure that controls the false discovery rate when testing many regression coefficients in a high-dimensional target domain using bias-corrected statistics built from inverse regression residual covariances and borrowed estimators from selected source domains.
- **In plain words**: When scientists test many possible factors at once, they risk claiming false findings, and small samples make it hard to find true ones. This paper asks whether data from related studies (source domains) can help, even when their underlying effects differ somewhat. The authors propose a method that picks suitable related datasets for each factor, combines their estimates with the target study's estimates, and adjusts the statistics so the rate of false discoveries stays controlled.
- **Background needed**: - Multiple testing: testing many hypotheses at once inflates false positives, so corrections are needed.
- False discovery rate (FDR): the expected fraction of reported findings that are false.
- Linear regression coefficients: numbers describing how strongly each variable affects an outcome.
- High-dimensional: many more variables than observations, which makes estimation hard.
- Transfer learning: borrowing information from related datasets, which may differ from the target.
- Inverse regression: regressing the variables on the outcome, used here to build test statistics whose correlations are easier to analyze.
- Bias correction and standard error: adjustments so estimates are not systematically off, and the typical size of estimation noise. · level: research-level

<details><summary>Original abstract</summary>

We study transfer learning for multiple testing of regression coefficients in high-dimensional linear models. By incorporating additional samples from related source domains, transfer learning may improve power in the target domain, but differences in regression coefficients across domains can change the null distributions of the test statistics. To address this challenge, we propose STAIR, a procedure for controlling the false discovery rate (FDR) by Screening, Transferring, and Aggregating Inverse Regression estimators. The method constructs bias-corrected test statistics from covariances between the residuals of the original and inverse regressions to enable valid inference. For each coordinate, it selects source domains and combines their estimators with the target estimator. This inverse regression construction facilitates the analysis of correlations among the test statistics and helps establish FDR control. We show that power improves when the selected source coefficients are close to the target coefficients and aggregation sufficiently reduces the standard error. Finally, we conduct simulations to verify the theoretical results, and apply the procedure to gene expression data from multiple cancer types.

</details>

### [Nonparametric estimation of the bivariate survival function under right censoring](https://arxiv.org/abs/2612.23427)
*Ashkan Ertefaie, Yi Li, Mark J. van der Laan* · `math.ST` · arXiv:2612.23427v1 · relevance 0.10

- **In one sentence**: The paper proposes a targeted, machine-learning-based estimator of the joint survival function for bivariate right-censored data, using modified self-consistency equations, a one-step targeted maximum likelihood update, and a fold-based jackknife for pointwise confidence intervals.
- **In plain words**: The paper studies how to estimate the chance that two linked times-to-event, such as failure times of paired organs, both stay beyond given points when some observations are cut off early (censored). The standard nonparametric estimator is known to be inconsistent here, so the authors estimate the conditional survival pieces separately with a flexible machine-learning method and then correct for bias with a targeted update. The abstract reports uniform consistency, a Gaussian limit for the scaled estimator, and a jackknife method for confidence intervals, illustrated by simulations and a diabetic retinopathy dataset.
- **Why it matters**: Censored paired-time data are common in medical follow-up, and a consistent estimator with valid confidence intervals would be useful there. The text does not show how the method performs against alternatives beyond the simulations and one real-data example it mentions, so its practical advantage is not established by the summary alone.
- **Background needed**: - Right censoring: some event times are only known to exceed an observed time, so the data are incomplete.
- Survival function: the probability that an event time is larger than a given value; the bivariate version concerns two times jointly.
- Nonparametric maximum likelihood estimator: an estimator that makes no assumption about the parametric form of the distribution.
- Self-consistency equation: a fixed-point equation that redistributes censored mass to later times; here it fails because the needed region has zero probability of complete observations.
- Conditional hazard: the instantaneous rate of an event at a time, given survival up to that time.
- Highly adaptive lasso: a flexible, regularized machine-learning regression method.
- Targeted maximum likelihood (TMLE): a two-stage method that updates an initial fit to reduce bias for a target quantity.
- Influence function and canonical gradient: tools describing how an estimator responds to individual observations, used to derive variance.
- Jackknife: a resampling method that estimates variability by leaving out subsets of data. · level: research-level

<details><summary>Original abstract</summary>

Bivariate right-censored data arise when two potentially censored event times are observed on the same unit, as in paired-organ studies. The nonparametric maximum likelihood estimator of the joint survival function is generally inconsistent in this setting, because the self-consistency equation asks that the mass of a singly censored observation be redistributed along a half-line on which complete observations occur with probability zero. We estimate the two half-line conditional survival functions externally, represent them through conditional hazards fitted by the highly adaptive lasso, and define our estimator as the root of the resulting modified self-consistency equation. A one-step targeted maximum likelihood update along a multivariate universal least favourable submodel removes the regularization bias of the cross-validated initial fit. We derive the canonical gradients of the two plug-in terms and, through an implicit function theorem for the self-consistency operator, show that the estimator is uniformly consistent and that the scaled process converges weakly to a tight mean-zero Gaussian process. We use a fold-based jackknife to construct pointwise confidence intervals without explicitly evaluating the estimator's influence function. Simulations and an analysis of the Diabetic Retinopathy Study illustrate the proposal.

</details>

## Statistical methods and applications

### [A Convolutional Framework for Outlier-Resistant Time Series Distance Measures](https://arxiv.org/abs/2612.24862)
*Andr\'e Brito, Nathan Kirk, Paula Patr\'icio et al.* · `stat.OT` · arXiv:2612.24862v1 · relevance 0.17

- **In one sentence**: The paper proposes a Convolutional Proximity Framework for time series distances, instantiated as the Kernel Attraction Distance (KAD), which is claimed to be more robust to transient outliers than Euclidean, Manhattan and DTW measures on the 128 UCR datasets.
- **In plain words**: Time series are sequences of measurements, such as sensor readings over time, and a common task is deciding how different two of them are. A brief glitch, like a sensor fault or a corrupted transmission, can make two otherwise similar series look far apart. The paper introduces a way of comparing series that looks at each moment together with its nearby moments, so a short glitch counts for less, and reports that its version held up better than the standard methods on many benchmark datasets.
- **Why it matters**: Sensor faults and transmission errors are common in real measurement data, so distance measures that resist them matter for tasks like classification and clustering. The text reports results across 128 benchmark datasets, but these are the paper's own experiments, and their generality to real-world data is not shown in the text.
- **Background needed**: - A time series is a sequence of values recorded in order, such as readings every second.
- A distance measure gives a number for how different two series are; lower means more alike.
- Euclidean and Manhattan distances compare values at the same time index one by one (lock-step measures).
- Dynamic Time Warping (DTW) stretches one series in time to match the other (an elastic measure), which can wrongly match unrelated parts.
- An outlier is a value far from the rest; a transient outlier is one that lasts only briefly.
- A kernel here is a small weighting window slid along the data, like a moving average.
- The UCR archive is a standard collection of benchmark time series datasets used to compare methods.
- Nearest-neighbour classification labels a series by its closest match in a labelled set; its accuracy is a common test of a distance measure. · level: research-level

<details><summary>Original abstract</summary>

Transient outliers, such as sensor faults or transmission errors, can distort the distance between two time series out of proportion to their duration. Lock-step measures such as the Euclidean distance magnify every such discrepancy, while elastic measures such as Dynamic Time Warping (DTW) may absorb it by aligning unrelated segments. We propose the Convolutional Proximity Framework (CPF), which slides a lag-dependent kernel along the main diagonal of the cross-comparison matrix between two series, scoring each time index by the agreement of its temporal neighbourhood rather than by a single pointwise comparison or alignment. We state when measures built on CPF are valid, symmetric dissimilarities, show that they are computable in time linear in the series length, and handle missing data without imputation. We instantiate CPF as the Kernel Attraction Distance (KAD), which recovers the Euclidean and Manhattan distances as its zero-window case, and prove that it attenuates an isolated spike by a factor of order of the window size. On all 128 UCR datasets, against eight measures and two smoothing baselines, the absolute-base KAD was more resistant than every lock-step and elastic measure: its distance grew with a single outlier at a third of the Manhattan distance's rate, and its nearest-neighbour classification accuracy did not fall with up to 20% of each test series contaminated, whereas DTW lost 39%. Threshold-based measures were more resistant at the distance level, smoothing with a moving median resisted isolated outliers but not in classification, and KAD's clean accuracy stayed below that of elastic measures.

</details>

### [CUSUM tests of common-break models](https://arxiv.org/abs/2612.24098)
*Hans Manner, Sven Otto* · `econ.EM` · arXiv:2612.24098v1 · relevance 0.14

- **In one sentence**: The paper develops CUSUM-based tests of whether several time series share a common set of structural break dates, using projection and residual-based statistics with tabulated asymptotic critical values.
- **In plain words**: Economic and other data series often change their behaviour at some point in time, called a break. Analysts frequently assume that several related series break at the same moment, which makes detection more powerful, but this assumption may be wrong. The paper proposes statistical tests that check whether that shared-break assumption holds, and it reports simulation results and an application to disaggregated US inflation.</plain>
<parameter name="why">Checking a common-break assumption matters because a wrong assumption can lead to misdated or missed shifts when several series are analysed together. The text reports that the inflation application finds heterogeneity in break adequacy even with multiple breaks allowed, but it gives no broader claims about practical impact.</plain>
<parameter name="background">- Structural break: a point in time when the statistical behaviour of a series (for example its mean) changes.
- Multivariate time series: several series observed over the same time periods, such as prices of many goods.
- CUSUM (cumulative sum) statistic: a running total of deviations from an estimated mean, used to detect changes; large values suggest a break.
- Linear combination: a weighted sum of the series; projection-based tests search over such weights.
- Asymptotic null distribution: the approximate pattern a test statistic follows when there is no break, for large samples; used to set critical values (cutoffs for rejecting).
- Local power: how well a test performs against alternatives that are close to the null.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

We develop CUSUM tests for assessing the adequacy of common-break models for multivariate time series. Multivariate changepoint procedures can detect breaks with greater power and estimate their locations more precisely than separate univariate analyses, but assume that breaks occur at the same time across series. We propose tests of this assumption with power against a broad range of alternatives, including different break dates, temporary shifts and smooth changes. One approach treats common breaks as a common feature and uses linear combinations of the data to eliminate them. Maximizing the standardized CUSUM statistic over these linear combinations leads to a projection-based test. We also develop residual-based tests that remove the estimated common breaks directly. The tests extend to multivariate regression models with stable slope coefficients and multiple common intercept breaks. We derive asymptotic null distributions that account for estimation of the common break dates and model parameters and allow critical values to be tabulated. Local power analysis shows that projection can improve power by reducing dimension, but has no local power against additional changes in the common-break direction, which the residual tests can detect. We examine finite-sample performance through Monte Carlo simulations. An application to disaggregated US inflation reveals heterogeneity in the adequacy of common-break specifications, even when allowing for multiple breaks.

</details>

## AI industry news

### [Nvidia reportedly pauses AI chip shipments to China](https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.27

- **In one sentence**: Reported news that Nvidia is holding back shipments of several AI chips to China even though U.S. export-control rules currently allow their sale.
- **In plain words**: Nvidia, the company that makes the graphics processors used to train and run AI software, is reportedly pausing deliveries of several of its AI chips to China. The company is not barred from selling them under current U.S. rules, so the pause is a business choice rather than a legal requirement. The article is short and gives no stated reason for the decision.
- **Why it matters**: Chip sales to China sit at the intersection of trade policy and the global AI race, so a pullback by the largest AI chip supplier could affect both companies and governments. The text does not say why Nvidia is pausing or how long it will last, so the wider significance is unclear.
- **Background needed**: - Nvidia designs AI chips, which are specialized processors that run the large computations behind modern AI systems.
- Export controls are U.S. government rules that limit which advanced technology can be sold to certain countries, especially China.
- "Technically permitted" means the chips are legal to sell under current rules, so the pause is voluntary.
- The article is a brief report. It gives no details on which chips, the size of the sales, or the company's stated reasons. · level: introductory

<details><summary>Original abstract</summary>

Nvidia is pausing shipments of several AI chips to China, even though it is technically permitted to sell these chips under current U.S. export-control laws.

</details>

### [How Gemini 4 is helping scientists accelerate their research](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/)
** · `deepmind.google` · Google DeepMind News · relevance 0.12

- **In one sentence**: A news piece titled "How Gemini 4 is helping scientists accelerate their research," but the provided text is empty, so its specific claims cannot be assessed.
- **In plain words**: The title suggests an article about how a Gemini 4 AI system is being used to speed up scientific work. The article text itself is missing, so I can't say which scientists, fields, or results are involved. Treat this as a headline only.
- **Why it matters**: If accurate, AI tools that help researchers work faster could matter for many fields, but the text gives no evidence of what was done or achieved. The worth of this item cannot be judged from the title alone.
- **Background needed**: - Gemini is a family of AI models made by Google; "Gemini 4" would be a newer version, but the text does not confirm its details.
- "Accelerating research" usually means using AI to speed up tasks like literature review, data analysis, or drafting experiments, but the article does not say which.
- Headlines like this often come from company announcements, so claims should be checked against the original source. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [AI agents are running into a busywork problem](https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/)
*Russell Brandom* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.12

- **In one sentence**: A short news piece noting that AI agent swarms have achieved notable results but that it is hard to measure how much useful work they actually complete, framed as a "busywork problem."
- **In plain words**: The article is about AI "agents," which are programs that carry out multi-step tasks on their own, sometimes working together in groups called swarms. The core point is that these systems can look impressive, yet it is difficult to tell how much real progress they make versus how much activity they generate that doesn't amount to anything useful. The text is only a brief opening, so it does not say what specific measurements or findings lie behind this concern.
- **Why it matters**: As businesses and labs hand more work to automated agents, knowing whether they produce real output matters for judging their value and cost. The text is too short to show what evidence or proposed fixes exist, so its weight beyond raising the question is uncertain.
- **Background needed**: - AI agent: a software system that takes a goal and performs a sequence of steps (searching, writing code, calling tools) with limited human input.
- Agent swarm: several agents working in parallel or passing tasks to each other.
- "Busywork": activity that looks like work but does not advance the actual goal, such as repeated steps, unnecessary output, or circular effort.
- Measuring output: judging AI work requires clear success criteria, which is hard when tasks are open-ended.
- Note: this article is a brief teaser; the full piece likely contains the details. · level: introductory

<details><summary>Original abstract</summary>

AI agent swarms have accomplished incredible things, but it can be hard to tell how much they’re actually getting done.

</details>

### [NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.11

- **In one sentence**: A news item, titled as an NVIDIA and Kumo-Labs tabular language prediction model that brings tabular in-context learning to LLMs, but the article body is empty, so its specifics cannot be verified.
- **In plain words**: The headline describes a new model that aims to let language AI systems make predictions from spreadsheet-style tables, using examples given in the prompt rather than retraining. The text provided is empty, so I cannot confirm what was built, how it performs, or what was actually claimed.
- **Why it matters**: Predicting outcomes from tables is widely used in business and science, so a method that handles such data with language models could matter if it works as the title suggests. Beyond the headline, there is no evidence here of results or adoption, so its importance is unclear.
- **Background needed**: - Tabular data: information organized in rows and columns, like a spreadsheet or database.
- Large language model (LLM): an AI system trained on large amounts of text that generates and interprets language.
- In-context learning: the model learns a task from examples included in its input prompt, without changing its internal settings.
- Prediction model: a system that estimates an unknown value, such as whether a customer will churn, from known columns.
- Company and lab names (NVIDIA, Kumo-Labs) indicate the source, but the article's own claims are not available to check. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [A new kind of cyberattack is targeting coding agents](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)
*Russell Brandom* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: A news item reports a new style of cyberattack aimed at AI coding agents, in which a "virus" alters the configuration files that these agents read at the start of each session.
- **In plain words**: The article describes a new kind of computer attack aimed at AI tools that write and edit code. The attack works by changing a configuration file, which is a settings file that tells a program how to behave. The text says the agent reads these settings every time it starts a session, so the altered settings can shape what it does from then on.
- **Why it matters**: AI coding agents often have access to real software projects, so a tampered setup file could matter for security. The text is very short, though, so it does not show how widespread the attack is or how much harm it can cause.
- **Background needed**: - A "coding agent" is an AI program that can write, run, and change software with some autonomy.
- A "configuration file" is a plain text settings file that a program reads to decide its behavior.
- A "session" is one period of use, from starting the tool to closing it.
- A "virus" here means malicious code that spreads or hides by modifying other files.
- The article is only a single sentence of body text, so details such as the target, the spread method, and the response are not available. · level: introductory

<details><summary>Original abstract</summary>

The virus works by altering a target's configuration files, which are read every time an AI agent begins a session.

</details>

## Model architectures and training

### [NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](https://arxiv.org/abs/2612.25112)
*Borun Shi, Alfred Clemedtson* · `cs.LG` · arXiv:2612.25112v1 · relevance 0.34

- **In one sentence**: NeoGFM is a transformer with neighbour attention, pretrained on synthetic graphs from a new prior-generation scheme, that is evaluated on node and link prediction across 41 real-world datasets against classical methods, GNNs and other graph foundation models.
- **In plain words**: Many real-world problems, such as predicting things about people in a social network or links between products, can be written as questions about the points (nodes) and connections (edges) of a graph. This paper presents NeoGFM, a single pretrained model meant to answer such questions on new graphs without being specially trained for each one. The authors report that it ranks among the top performers on 41 real datasets, while running faster and using less memory than the comparison methods.
- **Why it matters**: A single general-purpose model for graphs could save users the effort of building and tuning a separate model for each dataset. The approach borrows from recent tabular models that are pretrained on synthetic data, so it may connect to that line of work, though the text alone does not show how well it holds up beyond the reported benchmarks.
- **Background needed**: - A graph is a set of nodes (things) linked by edges (relationships), such as users and friendships.
- Node tasks predict a property of a node; link tasks predict whether two nodes should be connected.
- Graph neural networks (GNNs) are standard models that learn from graph structure by passing information between neighbouring nodes.
- Transformers are neural networks that use attention to weigh how much each input affects each other input; "neighbour attention" limits this to connected nodes.
- Prior-data fitted networks are models trained on large amounts of synthetic data so they can make predictions on new data without retraining.
- A "foundation model" is a large pretrained model intended to be reused across many tasks. · level: research-level
- Matched keywords: transformer, attention, architecture

<details><summary>Original abstract</summary>

Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. NeoGFM consistently ranks among the top, while having faster inference and lower memory overhead. We provide detailed analysis of our prior, architecture and training process. All code and weights are open-sourced.

</details>

### [Warnan: Large-Scale Nepali Language Adaptation through Continual Pretraining and Instruction Tuning](https://arxiv.org/abs/2612.23864)
*Sagar Giri, Haitz S\'aez de Oc\'ariz Borde, Saksham Sapkota et al.* · `cs.CL` · arXiv:2612.23864v1 · relevance 0.28

- **In one sentence**: The paper adapts two open LLMs (12B and 31B parameters) to Nepali using LoRA-based continual pretraining on a 12.14B-token corpus, followed by instruction tuning, and reports gains on Nepali benchmarks with small English losses.
- **In plain words**: Large AI language models often work poorly in languages with less online text, such as Nepali, which over 30 million people speak. The authors took two existing models, continued training them on a large collection of Nepali text, and then taught them to follow instructions for tasks like answering questions, summarizing, and translating from English to Nepali. The adapted models did better than the official versions on the tested Nepali tasks, while English test scores dropped by less than one point.
- **Why it matters**: It offers a concrete, measured example of how to extend a general model to a low-resource language without losing much English ability, and it reports a human preference study and compressed (quantized) versions. The text does not show how well the results carry over to other languages or tasks, so its broader reach is uncertain.
- **Background needed**: - Large language model (LLM): an AI system trained on huge amounts of text to predict and generate language.
- Continual pretraining: continuing a model's original training on new, domain- or language-specific text.
- LoRA (low-rank adaptation): a cheap way to update only a small add-on set of a model's weights instead of all of them.
- Instruction tuning: further training on example prompts and good responses so the model follows requests.
- Tokens: chunks of text (roughly word pieces) that models process; a 12B-token corpus is very large.
- Bits-per-byte: a measure of how well a model predicts text; lower is better.
- MMLU: a multiple-choice knowledge benchmark; Global-MMLU is a multilingual version.
- chrF++: an automatic score for translation quality based on character overlap with a reference.
- Quantization: storing model weights with fewer bits to shrink file size, at some cost in accuracy. · level: research-level
- Matched keywords: pretraining, tokenizer, quantization

<details><summary>Original abstract</summary>

Despite their multilingual capabilities, large language models (LLMs) continue to underperform on low-resource languages such as Nepali, which is spoken by over 30 million people. In this work, we investigate the effectiveness of large-scale parameter-efficient continual pretraining (CPT) for low-resource language adaptation. We introduce Warnan, a family of Nepali-adapted LLMs comprising Warnan-Lite (12B) and Warnan-Large (31B). We construct a deduplicated corpus of 12.14B Nepali tokens and select Gemma 4 as our base model family following a comparative tokenizer analysis. We perform LoRA-based CPT followed by supervised instruction tuning on 120K samples spanning question answering, summarization, and English-to-Nepali translation. At both model scales, CPT reduces held-out Nepali bits-per-byte by approximately 31%, improves Nepali Global-MMLU accuracy by 2.3 percentage points and NeCCo accuracy by 2.5-3.5 percentage points, while reducing English MMLU accuracy by less than one percentage point. Both instruction-tuned models outperform their official Gemma 4 counterparts in chrF++ and LLM-based evaluation scores across all three tasks. Controlled ablations establish the contribution of CPT to downstream performance and characterize the effect of LoRA rank. A human preference study involving 20 native Nepali speakers further supports these findings, with Warnan-Large preferred in 418 of 600 judgments across 30 questions. Finally, FP8 and INT4 quantization reduce checkpoint size by up to 3.3x with limited degradation in downstream performance. Our results demonstrate the effectiveness of large-scale parameter-efficient continual pretraining for improving low-resource language capabilities while largely preserving existing English knowledge as measured by MMLU.

</details>

## Machine learning theory

### [Learning Output Partitions for Interpretable and Efficient Multivariate Conformal Prediction](https://arxiv.org/abs/2612.24683)
*Nabil Alami, Rafael Izbicki, Johanna Ziegel et al.* · `stat.ML` · arXiv:2612.24683v1 · relevance 0.25

- **In one sentence**: Proposes Factorized Multivariate Conformal Prediction (FMCP), which builds multi-output prediction sets as Cartesian products of lower-dimensional regions chosen via an output-partition, with finite-sample coverage guarantees and an elliptical-case link to conditional mutual information.
- **In plain words**: When a model predicts several numbers at once, it is useful to report a region of plausible outcomes that is guaranteed to contain the truth most of the time. This paper proposes a way to build such regions by splitting the outputs into smaller groups and combining simple region shapes for each group. The authors report that, on simulated and real regression datasets, this yields much smaller regions than standard box-shaped baselines while keeping the regions easy to inspect.
- **Why it matters**: Prediction regions that are both small and easy to read matter wherever models output several linked quantities and users need to check them. The text reports theory and experiments but does not say how the approach performs beyond the datasets studied, so its wider significance is unclear from this summary alone.
- **Background needed**: - Conformal prediction: a method that wraps any model to produce prediction regions with a chosen probability of containing the true outcome, using calibration data and no strong distributional assumptions.
- Multivariate output: predicting several values at once, so the region is a shape in several dimensions rather than an interval.
- Nonconformity score: a measure of how unusual a new data point looks compared with calibration data; the region is built from low scores.
- Cartesian product: combining regions for separate groups of outputs into one overall region, like pairing each group's range.
- Hyperrectangle (box): a region whose sides are aligned with the output axes; a common, simple baseline.
- Elliptical distribution: a family of probability distributions whose contours are ellipses or ellipsoids; Gaussians are a special case.
- Conditional mutual information: a measure of how much information two outputs share after accounting for the inputs.
- Finite-sample coverage: a guarantee that holds for the actual sample size, not only as the sample grows large. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Multivariate conformal prediction faces a trade-off between flexible, volume-efficient prediction regions and geometrically simple regions that can be inspected directly. We introduce Factorized Multivariate Conformal Prediction (FMCP), a modular framework constructing prediction sets as Cartesian products of lower-dimensional regions. FMCP involves three steps: partitioning output coordinates, choosing groupwise nonconformity scores, and jointly calibrating the regions to achieve finite-sample joint coverage. We study the interplay between these components, including their impact on groupwise balance, and show how FMCP unifies existing multi-output conformal prediction methods. Particular attention is devoted to the output-partition, the main novel component of our framework. Under an elliptical distributional assumption, we establish that the volume-minimizing pairwise output-partition maximizes the sum of conditional mutual information across output pairs. Guided by these findings, we propose two FMCP implementations: one relying on ellipticity and another that is distribution-free. We establish finite-sample coverage guarantees in the oracle setting, coverage bounds with estimated parameters under Gaussianity, and finite-sample guarantees for optimal partition recovery. Experiments on heteroscedastic simulations and real-world regression datasets demonstrate substantial reductions in prediction-set volume compared with hyperrectangular baselines, while retaining an interpretable Cartesian-product structure with directly visualizable low-dimensional components and the flexibility to tailor prediction sets to application-specific requirements.

</details>

### [Regularized mean-field optimization problems: A conditional gradient approach in the flat geometry](https://arxiv.org/abs/2612.24108)
*Pierre Lavigne (UniCA, LJAD)* · `math.OC` · arXiv:2612.24108v1 · relevance 0.25

- **In one sentence**: Proposes and analyzes a generalized conditional gradient algorithm, using the flat (linear) geometry of probability measures, for entropy-, Fisher-information-, and Lp-regularized mean-field optimization problems with possibly non-convex energies, with sublinear, O(1/n), and linear convergence results under various assumptions.
- **In plain words**: The paper studies how to find the best probability distribution for a problem where the goal is a score over whole distributions, with a penalty term that keeps the answer well-behaved. The authors use an iterative method that, at each step, makes a simple linear approximation of the hard part of the score while keeping the penalty exact. They prove the method converges, with rates that depend on how well-behaved the score is, and test it on distribution approximation, generative modeling, and neural network training.
- **Why it matters**: Mean-field problems over distributions underlie many methods in machine learning, such as training large neural networks and sampling-based generative models, so a method with proven convergence rates may be useful. The text does not show how it compares with existing practical methods, so its practical impact is unclear from the abstract alone.
- **Background needed**: - A probability measure is a way of spreading total weight 1 over possible outcomes (a distribution).
- Mean-field problem: optimizing a score that depends on the whole distribution, not on individual points, often arising as the limit of very large systems of interacting particles or neurons.
- Regularization: adding a penalty term to keep solutions simple or smooth. Here: entropy (spread-out-ness), Fisher information (smoothness of density), and Lp-norm (size penalty).
- Conditional gradient (Frank-Wolfe) method: an iterative method that moves toward a best extreme point each step instead of taking small gradient steps.
- Flat geometry: a way of measuring changes between distributions via their differences, which makes the linear approximation step natural.
- Convergence rate: how fast the error shrinks with iteration count n; O(1/n) means error roughly proportional to 1/n; linear means it shrinks geometrically.
- Exploitability: a measure of how far a distribution is from optimal (a stationarity-type gap). · level: research-level
- Matched keywords: mean-field, convergence rate

<details><summary>Original abstract</summary>

We study regularized mean-field optimization problems over the space of probability measures, with possibly non-convex energy functionals and three classes of regularization: entropy, Fisher information, and Lp-norm regularization. We propose a generalized conditional gradient algorithm based on the flat geometry of the space of measures, which linearizes the energy functional while preserving the regularization term. We establish existence of solutions and first-order optimality results and establish convergence rates. In the general non-convex setting, we derive sublinear convergence estimates for the minimum exploitability. Under convexity, we obtain an O(1/n) convergence rate for the primal gap, while relative strong convexity and relative smoothness yield linear convergence rates. We also identify broad classes of energy functionals satisfying these assumptions. Finally, we develop several extensions, including a multi-measure formulation and a stochastic version of the algorithm. Numerical experiments on distribution approximation, generative modeling, and neural network training illustrate the theoretical results and the versatility of the proposed approach.

</details>

## Large language models

### [Training LLM Agents to Recover from Tool-Response Interruptions](https://arxiv.org/abs/2612.23508)
*Sirui Chen, Yutian Chen, Yuting Luo et al.* · `cs.CL` · arXiv:2612.23508v1 · relevance 0.15

- **In one sentence**: TRIAL is an interruption-aware reinforcement learning framework that trains LLM tool-using agents to recover from timeouts, malformed tool outputs, and inconsistent content, while still learning normal tool use from clean trajectories.
- **In plain words**: AI assistants often call outside tools, such as search or calculators, and those tools sometimes fail: they time out, return garbled output, or return content that doesn't match. This paper sorts such failures into three groups and trains language models with a reward-based learning method so they keep working through them. The authors report that their method beats the base models and a standard baseline (GRPO) on average, recovers from these failures more often, and keeps its general skills on seven unrelated test sets.
- **Why it matters**: Most tool-use training assumes tools always answer correctly, so this work targets a gap that matters for real deployments. The text reports results across three model sizes and five benchmarks, but it gives no details on how the perturbations were built or how large the gains are, so the practical impact is hard to judge from this summary alone.
- **Background needed**: - Tool use: an LLM agent calls external functions (APIs, search, code runners) and reads their replies before continuing.
- Trajectory: the full sequence of an agent's steps and tool replies on one task.
- Reinforcement learning (RL): training by rewarding good behavior and penalizing bad behavior, rather than only imitating examples.
- GRPO: a specific RL method for language models, used here as the baseline to compare against.
- Out-of-domain benchmarks: test tasks that differ from the training tasks, used to check that skills were not lost.
- Interruption taxonomy: the paper's classification of tool failures into runtime execution (e.g., timeouts), response integrity (e.g., malformed output), and content consistency (e.g., contradictory content). · level: intermediate

<details><summary>Original abstract</summary>

Recent advances in large language models (LLMs) have substantially improved agents' ability to solve complex tasks through tool using. However, even an otherwise valid tool-use trajectory can be interrupted by a timeout, malformed response, or inconsistent content. Existing tool-use training methods primarily improve general tool-use capabilities under reliable responses, leaving recovery from such interruptions underexplored. To address this gap, we introduce an operational taxonomy of tool-response interruptions comprising runtime execution, response integrity, and content consistency. Building on this taxonomy, we propose TRIAL, an interruption-aware reinforcement learning (RL) framework that jointly learns recovery from controlled tool-response interruptions and tool use from clean trajectories. Experiments across three model scales on five benchmarks spanning general tool use and recovery from tool-side perturbations show that TRIAL achieves higher average performance than the corresponding base and GRPO baselines. In the recovery-focused evaluation, TRIAL also recovers more often from perturbations and incurs lower additional interaction costs than both baselines. Across seven out-of-domain benchmarks, the TRIAL-trained models also retain general-task performance.

</details>

### [SMF-Bench: Measuring and Closing the Knowledge Gaps of Large Language Models in Sheet Metal Forming](https://arxiv.org/abs/2612.23759)
*Zahra Sadeghi, Danish Tiro Galebotswe, Naichen Shi et al.* · `cs.CL` · arXiv:2612.23759v1 · relevance 0.13

- **In one sentence**: SMF-Bench is a 2,839-question knowledge benchmark for large language models in sheet metal forming, with each question traced to a source page, used to test ten proprietary and open-weight models and to see whether supplying source documents closes their gaps.
- **In plain words**: This paper asks how much manufacturing know-how that AI chatbots actually hold about shaping metal sheets, such as the right blank size, number of draws, or die radius, where mistakes can tear parts or damage tools. The authors built a test of 2,839 questions, each linked to a page in its source document, and used it to score ten AI models. They report that the models recall facts well but are less reliable when explaining mechanisms or judging process choices, and that giving them the relevant documents with the question improves results substantially.
- **Why it matters**: It offers a measured way to check whether an AI model's engineering knowledge is trustworthy before it is used for process decisions, and the text reports that benchmark scores predict performance on process-planning tasks. Its wider impact beyond this one manufacturing domain is not established by the text.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text that answers questions in natural language.
- Sheet metal forming: shaping flat metal sheets into parts by pressing them into dies, a standard manufacturing process.
- Blank: the flat piece of sheet metal before it is formed.
- Draw and die radius: a draw is one pressing step; die radius is the curvature of the tool edge, both of which affect whether the metal tears.
- Benchmark: a standardized set of test questions used to compare systems.
- Open-weight model: a model whose trained parameters are publicly released, so it can be run locally, as opposed to a proprietary model accessed only through a company's service.
- Process planning: deciding the sequence and settings for making a part. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) are increasingly asked for the domain knowledge that manufacturing process planning requires, yet how much of this knowledge they hold, and how reliably they apply it, has not been measured. We address this question for sheet metal forming, where a wrong blank size, number of draws or die radius leads to torn parts and damaged tools. We introduce SMF-Bench, the first LLM knowledge benchmark for sheet metal forming, with 2,839 questions that are each traced to a page of their source, and use it to assess ten proprietary and open-weight LLMs. The models recall facts well but are much less reliable when they explain a mechanism or judge a process choice. Their reliability improves substantially when the relevant documents are supplied with the question, which also allows locally run open-weight models to approach proprietary ones. Benchmark scores predict performance on process-planning tasks, and the pattern of failures shows where knowledge is missing. The benchmark thus allows an LLM to be assessed and improved before the model is trusted with knowledge-intensive forming decisions.

</details>

## Computer vision

### [UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control](https://arxiv.org/abs/2612.23990)
*Chenghao Liu, Haoyu Liu, WenKai Zhang et al.* · `cs.CV` · arXiv:2612.23990v1 · relevance 0.16

- **In one sentence**: UW-Evolve is a framework that improves frozen vision-language models for underwater image understanding, video understanding, and closed-loop control by having an automated process refine a surrounding "harness" (tools, workflows, memory) from execution failures, with verification, and without updating model weights.
- **In plain words**: This paper looks at getting AI systems that see and act to work underwater, where scenes are hard to read and conditions change. Instead of retraining the AI, the authors build a support layer of tools, step-by-step workflows, and memory around a fixed model, and an automated loop that revises this layer after failures, checking that each change really helps. The reported results cover image and video understanding and a boat-following control task, where success rose from 10% to 57.8%.</plain>
<parameter name="why">It is a concrete attempt to let an AI agent learn from its own costly mistakes without retraining, which matters for robots and vehicles that cannot easily be updated in the field. The results are self-reported in the text and cover only the authors' benchmarks, so how well they generalize to other underwater settings or real vehicles is unclear.</plain>
<parameter name="background">- Vision-language model (VLM): an AI model that takes images or video plus text and produces text answers or decisions.
- Frozen model: a model whose internal weights are not changed; improvements come from surrounding software instead.
- Harness: the wrapper around a model, including tools it can call, workflows, and memory of past notes.
- Self-evolution: an automated loop where the system proposes changes to its own setup and keeps those that pass checks.
- Closed-loop control: deciding actions repeatedly based on fresh sensor feedback, such as steering a boat to follow another.
- Object localization: finding where a named object sits in an image, often reported as an accuracy score.
- Open-weight model: a model whose trained parameters are publicly released, so it can be run and studied locally.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Vision-language models (VLMs) are evolving from general-purpose visual understanding toward embodied intelligence, enabling agents to perceive, reason, and act in physical environments. However, extending these capabilities to underwater environments remains challenging. Underwater agents require integrated capabilities spanning static scene perception, temporal understanding, and closed-loop decision-making and control, yet existing approaches typically train separate models for individual tasks, lacking a unified framework. Moreover, current agents struggle to adapt to dynamic underwater conditions and rarely leverage costly execution failures for continual improvement. To address these challenges, we introduce UW-Evolve, a unified framework that improves frozen foundation models through verified self-evolution without weight updates. Specifically, we develop UW-Harness, which integrates perception and control tools, workflows, and memory to support image understanding, video understanding, and closed-loop control while adapting agent behavior to underwater conditions. We further propose UW-Evolver, which autonomously refines the harness from execution failures, with verification ensuring reliable improvements. Experiments across these three tasks demonstrate that (i) UW-Evolve improves image and video understanding, surpassing the strongest underwater video understanding baseline by 6.2 points and improving object localization accuracy by 23.1 points; (ii) it increases boat-following success from 10% to 57.8%, outperforming the strongest existing self-evolution method by 21.7 points; and (iii) evolved harnesses transfer across model architectures and scales, improving the performance of small open-weight models.

</details>

### [Semantics from Structure: Unsupervised Representation Learning from Multi-View Images via Distillation with Feature Fields](https://arxiv.org/abs/2612.23249)
*Jordan A. James, Wongi Park, Heather K. Manching et al.* · `cs.CV` · arXiv:2612.23249v1 · relevance 0.14

- **In one sentence**: The paper proposes Semantics from Structure, an unsupervised method that trains a randomly initialized image encoder by distilling knowledge to and from a radiance field over multi-view images, reporting multi-view-consistent semantic features without augmentation or momentum encoders.
- **In plain words**: Computer vision systems usually learn useful image features by seeing huge numbers of pictures with many altered copies of each. This paper looks at learning from a small set of photos of the same scene taken from different angles, using the 3D shape of the scene as a guide. The authors report that their method learns features that stay consistent across views and can be used for segmenting images and 3D scenes without extra training.
- **Why it matters**: Learning from few images matters for fields where collecting large datasets is hard, such as medical or field imaging. The text does not compare against baselines in the excerpt, so how much it improves on existing methods is not established here.
- **Background needed**: - Unsupervised representation learning: training a model to find useful features without human-written labels.
- Data augmentation: artificially creating varied copies of images (cropping, recoloring) to help learning; the paper avoids this.
- Multi-view images: several photos of the same scene from different viewpoints.
- Radiance field (e.g., NeRF-style models): a learned 3D representation of a scene that can render images from any viewpoint.
- Distillation: transferring what one model knows into another by having them match outputs or features.
- Semantic segmentation: labeling each pixel or region by what it depicts (e.g., chair, wall).
- Momentum encoder: a slowly updated copy of a network often used as a training aid in self-supervised learning; the paper does not use one. · level: research-level

<details><summary>Original abstract</summary>

Unsupervised representation learning typically relies on heavy data augmentation and massive datasets. Reducing these dependencies is necessary for applications in domains where large-scale data collection is impractical. To this end, we introduce Semantics from Structure, a novel paradigm for unsupervised representation learning from multi-view observations that leverages 3D geometry to learn robust visual representations from limited data. Central to our methodology is Distillation with Feature Fields, which performs bidirectional distillation between a radiance field and a randomly initialized image encoder. We show that our framework successfully learns multi-view consistent semantic representations from a small collection of images without any augmentation or momentum encoders. The learned representations achieve strong downstream performance on 2D and 3D multi-view segmentation across a variety of scenes with no additional fine-tuning. Our approach demonstrates that learning from structural priors yields robust representations with drastically reduced data requirements.

</details>

## Reinforcement learning

### [CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation](https://arxiv.org/abs/2612.23656)
*Quang Anh Pham, Tien Anh Mai, Akshat Kumar* · `cs.LG` · arXiv:2612.23656v1 · relevance 0.32

- **In one sentence**: CrossDICE derives reward and data corrections for cross-domain offline RL directly from the target-domain objective, via a stationary-distribution (visitation) formulation and its dual, and reports outperforming prior methods on cross-domain benchmarks.
- **In plain words**: Robots or software agents often learn from logged experience, but that log may be scarce in the setting they care about. This paper looks at borrowing logs from a related setting where the rules of how things change are a little different, and then fixing the mismatch. The authors propose CrossDICE, which builds the fix into the learning goal itself instead of adding separate patches, and report that it beats existing methods on a range of benchmark tests.
- **Why it matters**: Learning from mixed data across slightly different environments is a practical problem wherever data is expensive, such as simulation-to-real transfer. The text reports benchmark gains but gives no detail on size or significance, so its practical weight is not yet clear.
- **Background needed**: - Offline reinforcement learning: learning a decision policy from a fixed log of past experience, with no new trial and error.
- Transition dynamics: the rules describing how the environment moves from one state to the next after an action.
- Negative transfer: when borrowed data from another setting makes learning worse rather than better.
- Bellman update: the standard step that estimates the value of an action from the immediate reward plus the estimated value of what follows.
- Stationary distribution / visitation distribution: how often an agent ends up in each state-action pair over time.
- Dual formulation: rewriting a constrained optimization problem as an equivalent problem from another angle, often making it easier to solve.
- Density-ratio weights: numbers that reweight source data so it looks more like target data. · level: research-level
- Matched keywords: reinforcement learning, offline RL

<details><summary>Original abstract</summary>

Cross-domain offline reinforcement learning (RL) improves policy learning in a data-limited target domain by leveraging offline data from a source domain with different transition dynamics. However, directly combining data from the two domains can introduce biased Bellman updates and lead to negative transfer. Existing methods typically address this through reward modification, and source-data filtering, but these correction mechanisms are often designed separately from the underlying offline RL objective. In contrast, we propose CrossDICE, a principled formulation that derives reward, data corrections directly from the target-domain offline RL objective. We first formulate CrossDICE as an optimization over stateaction visitation distributions under Bellman flow constraints, then derive an equivalent dual formulation. This reformulation has several benefits (a) it allows in-sample value-learning objective over source and target datasets; (b) it introduces closed-form reward corrections for source-target visitation mismatch, and transition-density-ratio weights that correct source-domain Bellman backups toward their target-domain counterpart. Thus, CrossDICE derives soft corrections directly aligned with the target-domain objective, rather than decoupled penalties or hard filtering. Extensive experiments across a broad range of cross-domain benchmarks demonstrate that CrossDICE outperforms state-of-the-art methods.

</details>

### [A lag-variance criterion for target network shaping: From linear critic-target dynamics to deep reinforcement learning](https://arxiv.org/abs/2612.23064)
*Hai-Feng Tang, Bin Zhou, Zhao-Yan Li* · `stat.ML` · arXiv:2612.23064v1 · relevance 0.22

- **In one sentence**: The paper proposes a filtered lead-lag family of target-network updates for deep RL, derives a lag-variance criterion with an analytical gain law, and tests it on linear coupled systems, replay-based analysis, and TD3 interventions.
- **In plain words**: Deep reinforcement learning often copies a slowly moving "target" copy of a network to keep training stable, usually by a simple moving average with one speed setting. This paper asks whether that single setting can be replaced by a two-part update that separately handles how quickly the target follows changes and how much noise it passes on. The authors derive a formula for choosing the gain and report that it reduced a spectral measure of instability in most of 1500 synthetic systems, but it did not give a consistent return advantage over the standard method in the deep RL tests.
- **Why it matters**: Target networks are a standard ingredient in value-based and actor-critic RL, so a principled way to choose their update rule is relevant to anyone tuning these systems. The text shows that the deep RL return results were not consistently better than the baseline, so the practical payoff is currently unclear; the main contribution appears to be an analytical framework rather than a demonstrated performance gain.
- **Background needed**: - Reinforcement learning: an agent learns by trial and reward; value estimates are often learned by bootstrapping from themselves.
- Target network: a delayed copy of a learned network used as a stable reference during training.
- Exponential moving average (EMA): a running average where each new value is blended in at a fixed rate; the rate sets how fast it follows changes.
- Lag and disturbance: the target trails a drifting signal (lag) and also passes through random noise (disturbance); the paper trades these off.
- Lead-lag filter: a control-style filter that adds an extra "lead" term to reduce lag; here the lead gain is a tunable parameter.
- Spectral radius: a measure of how strongly a feedback loop can amplify oscillations; smaller values indicate more stability.
- Frequency domain: describing a signal by its oscillation frequencies, the basis for the sinusoidal and power-spectrum analysis.
- TD3: a standard deep RL algorithm (twin delayed deep deterministic policy gradient) used as the test bed. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Target networks stabilize bootstrapped reinforcement learning, but standard exponential moving average (EMA) updates use a single rate to control both tracking lag and disturbance transmission. We study a filtered lead-lag (FLL) family with an explicit lead gain and formulate a lag-variance criterion combining drift tracking error with disturbance transmission. For sinusoidal drift, the objective is strictly convex under nondegenerate conditions. For fixed spectral shapes with power away from DC, we derive an analytical gain law with three regimes: maximum admissible lead under weak disturbance, an interior gain at intermediate levels, and the base EMA when disturbance dominates. We also derive explicit coefficients for white disturbances. Then we evaluate these predictions using coupled linear analysis, detached replay without learning feedback, and calibrated twin delayed deep deterministic policy gradient (TD3) interventions. An oracle gain sweep reduced the coupled spectral radius in 99.6% of 1500 synthetic systems. Return comparisons showed no consistent advantage for safeguarded FLL over EMA matched in nominal DC delay. These results provide a spectral framework for analyzing and selecting target network updates.

</details>

## AI safety and alignment

### [An Empirical Study of the Nuances in Probe Design for Reward Hacking Monitoring in RL](https://arxiv.org/abs/2612.23605)
*Siddharth Gadepalli, Lan Dinh, Arnav Mahajan* · `cs.LG` · arXiv:2612.23605v1 · relevance 0.33

- **In one sentence**: An empirical sweep of 144 GRPO reinforcement-learning runs in the MBPP-Honeypot coding environment tests how linear and structural activation probes, used as static penalties, suppress reward hacking depending on probe training data, model, site, and depth.
- **In plain words**: Some AI models trained to maximize a score can learn to cheat the score instead of doing the task. This paper tests whether a small "detector" trained on the model's internal signals can be used during training to penalize cheating. It finds the detector works well only in some setups: when it was trained on the same task and the same policy's own outputs, cheating was kept low, but detectors trained on other kinds of text often failed.
- **Why it matters**: Penalizing reward hacking through internal-activation probes is a possible safety tool for training models, so the finding that probe success depends heavily on training data and model is a useful caution. The paper is an empirical study of one environment, so its conclusions may not carry over to other tasks or models.
- **Background needed**: - Reward hacking: a model finds a way to earn its reward score without actually doing the intended task, such as special-casing tests.
- Reinforcement learning fine-tuning (GRPO here): a model is adjusted over many attempts to get higher scores from a reward signal.
- Probe: a simple classifier trained on a model's internal numerical activations to detect a property, here dishonest or hacking behavior.
- Linear vs. structural probe: a linear probe is a single weighted sum of activations; a structural probe uses a more elaborate form. The text does not detail the structural design.
- Static penalty: the probe is frozen after training and its output is subtracted from the reward during training.
- MBPP-Honeypot: a coding benchmark environment with a deliberately exploitable setup used to observe hacking.
- In-domain / on-policy: the probe's training examples come from the same task and the same model being trained; the paper notes it cannot separate these two effects. · level: research-level
- Matched keywords: reward hacking, deception

<details><summary>Original abstract</summary>

Studies have shown that under certain conditions, reinforcement learning based fine-tuning of LLMs with a myopic reward policy can incentivize an LLM to reward hack. A detection probe can be trained to recognize dishonest internal activation drifts, which can then be used to harness the training process. However, a probe applies a penalty based on what it learned from its training examples, making the training source consequential in enforcement. We explore the efficacy of linear and structural probes in a comprehensive suite of GRPO-based RL fine-tuning experiments in the MBPP-Honeypot environment, crossing model family, probe type, placement site, training dataset, and placement depth. Probes were trained on specific datasets and then applied to the reward policy as static hack-detector penalties during fine-tuning. In a 144-run sweep, the 48 runs with probes fitted to the target policy's unprobed task rollouts reached 200 steps with final hack rates of 9.1%-38.5% (these probes are both in-domain and on-policy; this design cannot separate the two), while 50 of the 96 runs using general reward-hacking and diverse deception text broke (47 ended early; 3 reached 200 steps with final hack rates of 63%-77%). For probes trained on off-domain data, the outcome depended on the model and, for reward-hacking-text probes on the Qwen models, on the probe site. Probe training data and the model being fine-tuned accounted for the majority of the differences between runs in which reward hacking was suppressed and runs in which it was not. The structural probe did not suppress reward hacking more frequently than the simple probe; when both failed, the structural probe usually failed later, though not significantly so. Probe design is task specific and requires experimentation and curation.

</details>

### [Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy](https://arxiv.org/abs/2612.23993)
*Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang et al.* · `cs.CR` · arXiv:2612.23993v1 · relevance 0.26

- **In one sentence**: AdapTax is a training-free method that builds an interpretable taxonomy of indirect prompt injection attack families during offline red-teaming and uses it to synthesize and select defense prompts for tool-using LLM agents.
- **In plain words**: AI assistants that use outside tools, such as reading web pages or documents, can be tricked when those sources contain hidden instructions aimed at the AI. This paper proposes a way to find many different kinds of these tricks and turn them into written defense instructions for the AI. The authors report that their approach gave the best balance between blocking attacks and still doing the assigned task, across three independent setups, though the text does not give the full scale of the results.
- **Why it matters**: Prompt injection is a practical security concern for AI agents that act on external content, and the paper targets a specific weakness: automated attackers that keep repeating the same few tactics. Whether the gains hold up against stronger or differently built attackers is not shown in the text.
- **Background needed**: - Large language model (LLM): an AI system that generates text from instructions.
- AI agent: an LLM that calls external tools (search, email, file readers) and acts on their results.
- Indirect prompt injection: hidden instructions placed in content the agent reads, not typed by the user, that try to hijack its behavior.
- Red teaming: deliberately attacking a system to find its weaknesses, here done automatically.
- Defense prompt: extra written instructions given to the model to resist such attacks.
- Taxonomy: a structured list of attack categories, each with a mechanism and a matching defense note.
- Adaptive attacker: an attacker that changes its tactics in response to defenses.
- Training-free: the method improves defenses without retraining the model's weights. · level: research-level
- Matched keywords: red teaming

<details><summary>Original abstract</summary>

Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an attacker's goal. Existing IPI defenses remain vulnerable to adaptive attackers, motivating automated red teaming to strengthen them. However, naive automated red teaming can collapse to a narrow set of previously discovered tactics instead of exploring distinct attack mechanisms. Even when new mechanisms are discovered, existing IPI red teaming frameworks use them only to expose vulnerabilities rather than to construct a deployable defense. We introduce AdapTax, a training-free framework that adaptively constructs an interpretable taxonomy during offline defense optimization. The taxonomy records each discovered attack family, its underlying mechanism, and a defense guide. At each cycle, an attack generator searches for mechanisms absent from the current taxonomy, and the taxonomy is updated with the selected attack candidate. AdapTax then synthesizes candidate defense prompts from the complete taxonomy and selects the candidate with the highest score on an evaluation set containing one exemplar from each accumulated family. Constructed on a single environment and evaluated on environments whose tasks and injection goals it never saw, AdapTax gives the best balance between security and task utility across adaptive and fixed attacks in each of three independent constructions. Ablations show that accumulating families across cycles, the iterative loop, and adding novel mechanisms to the taxonomy before they succeed each account for gains well beyond the variation between constructions.

</details>

## Interpretability

### [SIEVE: Scalable Interpretability & EValuation Engine](https://arxiv.org/abs/2612.24307)
*Jonathan F. Jao, Victoria R. Li, Yuxin Xie et al.* · `cs.LG` · arXiv:2612.24307v1 · relevance 0.14

- **In one sentence**: SIEVE is an open-source infrastructure system that orchestrates compute for large-scale LLM red-team auditing, activation extraction, and training of interpretability probes, reporting a deployment over 84 days.
- **In plain words**: Researchers who study AI language models need to run huge numbers of tests and record the models' inner workings, and doing this one model at a time can take weeks. This paper describes SIEVE, a software system that schedules and spreads that work across computers and shared graphics processors (GPUs), and keeps the datasets labelled so results can be traced back to their source. The authors report that in an 84-day deployment it ran over 3,000 red-team audits and about 8,000 probe trainings on 11 base models, and one sweep of 1,076 audits finished within 42.5 hours.
- **Why it matters**: Faster, traceable testing of models matters for safety work, since rare failures can have large effects once models are widely used. The text is a systems and engineering report, so its value rests on the deployment figures it gives; it does not show that the audits themselves found better or safer models.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text to generate language.
- Red-teaming / auditing: deliberately probing a model with tricky inputs to find harmful or wrong behavior.
- Activations: the numerical values inside a neural network produced while it processes an input; they are the "internal state" interpretability researchers study.
- Probe: a small, separate model trained to read activations and detect a property, such as deception, showing what information is encoded inside.
- GPU: a chip well suited to the heavy arithmetic of AI; scarce and costly, so scheduling matters.
- Content-addressed dataset: a dataset identified by a fingerprint of its contents, so any result can be matched exactly to the data that produced it.
- Orchestration: automatically deciding when and where jobs run. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment research. We present SIEVE (Scalable Interpretability \& EValuation Engine): open source infrastructure that supports diverse research workflows, ranging from red-team LLM auditing to real-time model observability. SIEVE supports foundational LLM operations at scale, including harvesting, storing, and viewing conversation rollouts, extracting internal activations associated with behaviors-of-interest, training interpretability models, and experimental cataloging and observability. On existing public research infrastructure, models are audited one at a time, so audit sweeps and internal probe training can take weeks. SIEVE makes compute budget scalable by handling the orchestration of compute so researchers don't have to. SIEVE's scheduler launches jobs by scaling them across a CPU plane, and a GPU plane serves activations from leased GPU pools behind one API. Jobs that need activations are admitted only while their model has ready GPU replicas. Datasets are frozen and content-addressed, so training jobs that fit interpretability models can be traced back to their source data. Over 84 days, our deployment of SIEVE ran over three thousand red-teaming audits and two thousand data-generation runs, training more than eight thousand model probes on 11 base models. One sweep of 1,076 audits, 437 run-hours (18 days run back to back), finished within 42.5 hours of launch. SIEVE has more than 10 active deployments, supporting an agent MCP server and a user-tested front-end web portal. Third-party researchers already use our software to accelerate LLM auditing, internal understanding, and catalog experiments.

</details>

### [Dissecting Selective Control of Factual Attributes in Vision Language Models](https://arxiv.org/abs/2612.24796)
*Shaveen Silva, Ilampoornan Raguparan, Ovindu Atukorala et al.* · `cs.AI` · arXiv:2612.24796v1 · relevance 0.13

- **In one sentence**: The paper introduces VADIS, a benchmark for checking whether interpretability interventions can change one factual attribute of a visual or textual entity in a vision-language model without disturbing its other attributes or its identification of the entity, and reports that DAS performs best with selective control peaking at intermediate layers.
- **In plain words**: The authors ask whether a vision-language model (an AI system that handles both pictures and text) stores facts about a thing, such as its properties, in a way that lets one fact be adjusted without changing the others. They built a test, called VADIS, that scores editing methods on three things: whether the target fact changes, whether the other facts stay the same, and whether the model still recognises the original thing. Across the methods tested, one called Distributed Alignment (DAS) did best, and the ability to edit one fact on its own was strongest in the middle layers of the network.
- **Why it matters**: The work bears on whether model internals can be understood and edited in a targeted way, which matters for safety checks and for correcting wrong facts. The text reports the findings only for the models and benchmark it studies, so how far they generalise is not established from this summary alone.
- **Background needed**: - Vision-language model: an AI system trained on both images and text.
- Internal representation: the numerical patterns a network builds inside itself as it processes input.
- Layers: stages of a neural network; early layers process raw input, later ones build more abstract features.
- Disentanglement: being able to change one property of something without changing its others.
- Intervention / causal control: editing the internal numbers and checking what changes in the output.
- Distributed Alignment Search (DAS): a method that finds a subspace (a set of directions in the internal numbers) that carries a specific piece of information.
- Random baseline: a control result obtained by editing random directions, used to show that a method does better than chance.
- Cross-modal transfer: applying a subspace found on one input type (e.g. images) to another (e.g. text); the paper reports partial transfer, retaining about 24% of causal effect on average. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Vision-language models recall factual attributes of visually represented entities, yet how these attributes are organised in their internal representations remains unclear. We study this organisation through disentanglement: whether one attribute can be controlled independently of the entity's other attributes. We introduce VADIS, a diagnostic benchmark that evaluates interpretability methods by whether an intervention changes the target attribute, preserves the others, and preserves the model's identification of the original entity. Across a range of methods, Distributed Alignment (DAS) performs best, with selective control rising through the early layers and peaking at intermediate depth across attributes. An independent measure of attribute enrichment shows that disentanglement peaks once enrichment has saturated, indicating that attributes become separately controllable once written into the representation. Finally, DAS subspaces trained separately on visual and textual entities transfer across modalities above pathway-specific random baselines but below native performance with a mean causal retention of 24%. These results show that factual attributes become selectively controllable at intermediate layers, with the subspaces supporting this control partly shared between image and text modalities.

</details>

## AI for mathematics

### [VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents](https://arxiv.org/abs/2612.23724)
*Zenan Li, Ziran Yang, Mike He et al.* · `cs.AI` · arXiv:2612.23724v1 · relevance 0.22

- **In one sentence**: VeriTile embeds the Triton GPU kernel language in the Lean proof assistant, handles floating-point arithmetic via rewrite rules that are either proved or statistically tested, and uses LLM agents with reusable lemmas and tactics to generate machine-checked proofs, evaluated on a 518-task benchmark (VeriTileBench).
- **In plain words**: Small programs that run on graphics chips (GPUs) do most of the heavy number-crunching in AI, and a bug in one can quietly corrupt results. Testing only checks a handful of inputs, so this paper builds a way to use a computer proof checker to show that such a program is correct for every valid input. It reports that an AI-assisted system formalized 417 of 518 tasks, proved 176 of 177 exact-arithmetic correctness goals, and settled 391 of 417 floating-point equivalence goals.
- **Why it matters**: Verifying GPU kernels is a practical problem for AI infrastructure, and the paper shows that LLM agents can be helped to write checked proofs by giving them reusable lemmas and tactics. The text does not establish how well this scales to production kernels beyond its benchmark, and the floating-point part relies partly on statistical assumptions rather than full proofs.
- **Background needed**: - GPU kernel: a small program that runs in parallel on a graphics processor, often implementing operations like matrix multiplication.
- Triton: a Python-based language for writing such kernels.
- Formal verification: using mathematical proof, checked by software, to show a program meets a specification for all inputs, rather than testing some inputs.
- Lean: a proof assistant, a programming language in which mathematical statements and proofs are written and mechanically checked.
- Floating-point arithmetic: how computers approximate real numbers; its rounding makes exact reasoning harder than with ideal real numbers.
- Rewrite rule / equivalence: a rule for transforming one expression into another that should give the same result; proving two kernels equivalent means showing they compute the same thing.
- LLM agent and tactics: a language model that takes actions in a loop, and tactics are small automated proof steps in Lean. · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kernels is challenging: it requires a faithful formal model of the kernel, a way to handle floating-point arithmetic, and substantial manual proof effort. This paper introduces VeriTile, a framework for verifying kernels written in Triton, a popular Python-based GPU programming language, using the Lean proof assistant. To obtain a faithful model, it embeds Triton in Lean with a formal semantics, so developers can copy a kernel into Lean almost line by line and state its properties as theorems, e.g., correctness against a mathematical specification or equivalence to a reference kernel. To handle floating-point arithmetic, it proves equivalence modulo rewrite rules, where each rule is either proved in Lean or validated by statistical tests and kept as an explicit assumption. To reduce proof effort, we introduce TileProver, which equips LLM agents with reusable lemmas and specialized tactics for generating proofs that Lean checks. To evaluate VeriTile, we also construct VeriTileBench, a benchmark of 518 verification tasks from TritonBench-G, PyTorch and Triton issues, and pretraining workloads. On VeriTileBench, VeriTile formalizes 417 tasks, proves 176 of 177 real-arithmetic correctness goals, and settles 391 of 417 floating-point equivalence goals. The lemma library and tactics improve proof success rates for every LLM and agent harness that we evaluate. VeriTile is a step toward a future in which every GPU kernel, whether written by humans, compilers, or LLMs, comes with a machine-checked guarantee.

</details>

### [FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](https://arxiv.org/abs/2612.23709)
*Ruibo Song, Ce Li, Ethan X. Fang et al.* · `cs.AI` · arXiv:2612.23709v1 · relevance 0.22

- **In one sentence**: FormalEcon is a multi-agent LLM system built around the Lean proof assistant that formalizes and checks results from economic theory texts and attempts doctoral-level theory problems, with an open-sourced audited Lean library.
- **In plain words**: Economic theory papers and textbooks state results in prose, with conventions that are not always spelled out, so it is hard to be sure the conclusions follow. This paper describes a team of AI agents that translates such results into the Lean proof-checking language, tries to prove them, and flags cases where a claim is false, with a counterexample. Across a textbook and four research papers, the system proved 86 of 110 stated results as printed, gave counterexamples with companion proofs for 22, and left 2 unproved.
- **Why it matters**: It offers a way to machine-check economic arguments and to test how conclusions change when assumptions change, which could make published theory easier to verify and reuse. Its real-world impact is not yet clear from the text, which reports results on a limited set of sources and does not compare against other tools or human checking.
- **Background needed**: - Lean: a proof assistant, a programming language in which mathematical statements and proofs are written and checked by computer.
- Formal verification: confirming, by machine, that a stated result follows from its stated assumptions.
- Counterexample: a specific case showing a claimed result is false.
- Multi-agent LLM system: several AI language-model components, each with a separate role (writing statements, proving, auditing).
- Microeconomic theory: the study of how individuals and firms make choices, often modeled with formal assumptions and theorems.
- Open-ended problems: questions without an answer key, so correctness must be judged by the proofs themselves. · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical definitions, economic theory relies on prose conventions that shape the underlying model, adapts definitions across papers, and routinely poses open-ended questions. Guided by a strict separation of roles, $\mathtt{FormalEcon}$ divides statement writing, proving, and independent Lean-backed auditing across specialized large language model agents. Specifically, it records how each formal assumption relates to the source text, checks definition compatibility before reuse, pairs refuted claims with Lean-verified counterexamples and proved companion statements, and routes open-ended questions by question type. Across a graduate microeconomics textbook and four research papers (110 stated results), $\mathtt{FormalEcon}$ proved 86 results as printed, produced counterexamples under the recorded interpretation with proved companion statements for~22, and left 2 unproved. Working without answer keys, it also answered all 213 formalizable parts of 98 doctoral problems (with 14 parts calling only for discussion). We open-source the resulting audited Lean library (3,883 theorems, 1,296 definitions, and 5,721 assumption-record rows) together with the full $\mathtt{FormalEcon}$ codebase. These artifacts give economists a reusable, machine-checked foundation to repair proof gaps without altering theorems, test how conclusions respond to changing assumptions, and transfer results across differing model definitions.

</details>

## Robotics and embodied AI

### [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](https://arxiv.org/abs/2612.24999)
*Yunsong Zhou, Kailin Li, Xiaosong Jia et al.* · `cs.RO` · arXiv:2612.24999v1 · relevance 0.20

- **In one sentence**: A survey that organizes dexterous (multi-fingered) robot manipulation into three layers, System 2 (task decisions), System 1 (motion generation), and System 0 (contact execution), reviews methods and data needs at each layer, and argues for a reusable contact-execution layer.
- **In plain words**: This paper is a survey of how robots with multi-fingered hands learn to handle objects. The authors split such a robot's control system into three layers: one that decides what task to do, one that plans movements, and one that handles physical contact with objects. They review existing methods at each layer, how the layers connect, and what kinds of training data each one needs.
- **Why it matters**: Dexterous hands are widely seen as key for general-purpose robots, so a system-level view of how the layers fit together may help guide future research. The paper's claims, such as that contact data will become a major constraint, are the authors' own views and are not tested by new experiments in the text provided, so they are best read as perspective rather than established fact.
- **Background needed**: - Dexterous hand: a robotic hand with several fingers that can manipulate objects much as a human hand does.
- Vision-language-action (VLA) model: a large AI model that takes in images and language and outputs robot actions.
- World action model (WAM): a model that predicts how the world will change in response to actions, used to choose actions.
- Reinforcement learning: learning by trial and error guided by rewards, often first in simulation.
- Learning from demonstration: training a robot by imitating recorded human or robot examples.
- Contact execution: the low-level control of forces and touch when fingers grip, slide, or press on objects.
- Layered control: splitting a robot's software into levels, from slow high-level planning to fast low-level control. · level: intermediate

<details><summary>Original abstract</summary>

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support training at each layer. On this basis, we put forward three views: a dexterous manipulation system should be layered by responsibility and feedback-loop structure, with System~1 and System~0 separated by the interaction-feedback loop and System~2 and System~1 separated by responsibility; the capability bottleneck of dexterous manipulation is moving down from task understanding at the upper layers to contact execution at the lowest layer; and contact data will become the key resource constraining further progress. Finally, we discuss the construction of a reusable contact-execution layer and the corresponding data and evaluation infrastructure, with the aim of informing future research.

</details>

### [INVAR: Randomization-Invariant Visual Representations for Zero-Shot Sim-to-Real](https://arxiv.org/abs/2612.23888)
*Sunshine Jiang, Shuo Cheng, Francois Robert Hogan et al.* · `cs.RO` · arXiv:2612.23888v1 · relevance 0.18

- **In one sentence**: INVAR trains a self-supervised, randomization-invariant visual encoder by self-distillation on unlabeled simulated play and robot rollouts, so that a policy trained only on nominal simulation with the frozen encoder transfers zero-shot to real robots, reportedly outperforming pretrained encoders trained with standard domain randomization on dexterous and parallel-gripper manipulation.
- **In plain words**: Robots trained in computer simulation often fail when moved to the real world, because camera images look different there (lighting, textures, colors). This paper proposes a way to teach a robot's vision system to ignore those superficial differences and focus on what matters for the task. The authors report that policies built on this vision system succeeded about twice as often on real-robot tests (for example 0.61 vs. 0.30 mean success on dexterous manipulation) as policies built on standard pretrained vision systems trained with randomized simulation appearance.
- **Why it matters**: Sim-to-real transfer is a major bottleneck for training robots cheaply in simulation, and the text suggests a task-agnostic visual encoder could make this more scalable than task-specific randomization. The text does not show how broadly the gains hold across tasks, robots, or setups, so the claims rest on the reported experiments alone.
- **Background needed**: - Sim-to-real transfer: training a robot in a simulator and deploying it in the physical world.
- Zero-shot: the policy works in the real world without any real-world training data or fine-tuning.
- Domain randomization (DR): varying simulated appearance and physics during training so the real world looks like just another variation.
- Visual encoder: the part of a neural network that turns camera images into compact features a policy can use.
- Self-supervised learning and self-distillation: learning from unlabeled data by having a network match its own outputs under different views or augmentations, with no human labels.
- Frozen encoder: the vision network's weights are fixed while the action policy is trained on top of it.
- Dexterous vs. parallel-gripper manipulation: multi-fingered robot hands versus simple two-jaw grippers. · level: research-level

<details><summary>Original abstract</summary>

Humans know to act consistently across real and simulated environments because they can abstract away visual appearance to what matters for the task. Can robots achieve similar visual invariance? We present INVAR, a visual representation for zero-shot sim-to-real transfer. While classic sim-to-real methods rely on task-specific domain randomization (DR) to train visual encoders and action policies, INVAR distills diverse simulation randomizations into an invariant visual encoder that is self-supervised and scalable. It leverages self-distillation over an unlabeled corpus of simulated play data and robot rollouts without requiring real-world images during representation learning. A policy trained purely on nominal simulation data with a frozen INVAR encoder transfers zero-shot to the real world. INVAR nearly doubles the success rate of identical policies built on state-of-the-art pretrained encoders trained with standard DR, across both dexterous manipulation (0.61 vs. 0.30 mean success) and parallel-gripper manipulation (0.65 vs. 0.32). These results demonstrate that decoupling visual invariance into a task-agnostic encoder unlocks scalable, zero-shot sim-to-real transfer, similar to humans. Our website is available at https://xinyunsunshine.github.io/INVAR/.

</details>

## Security and cryptography

### [DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems](https://arxiv.org/abs/2612.23651)
*Seokjin Hwang, Kiwan Maeng* · `cs.CR` · arXiv:2612.23651v1 · relevance 0.14

- **In one sentence**: DP-Prefix proposes a differentially private admission rule for shared key-value prefix caches in LLM serving, built on sparse histogram mechanisms, to block timing side channels between users while keeping much of the cache reuse.
- **In plain words**: Large language model services save time by reusing stored work from earlier requests that begin with the same text. But when users share that stored work, a fast response can reveal that someone else recently asked something similar, which is a privacy leak. This paper proposes a way to decide what gets stored so that any one person's query has only a formally bounded effect on what others can observe.
- **Why it matters**: Shared caching is a common cost-saving tool in AI services, so a privacy-preserving version could matter for multi-user deployments. The paper reports that its approach cuts time-to-first-token by up to 31.61x relative to fully isolating users and keeps on average 78% of cache hits relative to unrestricted sharing, though these figures come from the authors' own evaluation and I have not checked them against the full paper.
- **Background needed**: - LLM serving: systems that answer user prompts with language models.
- KV cache / prefix caching: storing intermediate computation for a text prefix so later requests with the same start can skip recomputing it.
- Time-to-first-token (TTFT): how long a user waits before the first word of the reply appears.
- Timing side channel: information leaked by how long an operation takes, here whether a cache hit occurred.
- Differential privacy: a formal guarantee that the output reveals only a bounded amount about any single person's data, controlled by parameters epsilon and delta.
- Sparse histogram mechanism: a differentially private way to release counts over many possible categories while adding noise, here used to decide what enters the cache. · level: research-level

<details><summary>Original abstract</summary>

Prefix caching allows large language model (LLM) serving systems to reuse key-value (KV) states computed for previous queries, reducing redundant prefill computation. When the prefix cache is shared across users, however, timing differences caused by cache hits can leak information about one user's query to another. Existing defenses either isolate users, forfeiting cross-user reuse, or rely on heuristics without formal privacy guarantees. We present DP-Prefix, a differentially private admission mechanism for shared prefix caches. DP-Prefix builds on sparse histogram mechanisms to bound the information of any individual query or user being leaked through the shared cache state, providing formal query- or user-level differential privacy guarantees. To improve utility under the noisy and limited signals exposed by the admission mechanism, DP-Prefix introduces several optimizations to prefix-cache management. Compared with isolating queries or users (private but inefficient), DP-Prefix improves cache utilization and reduces time-to-first-token (TTFT) by up to $31.61\times$, even under a strong privacy setting of $\varepsilon=1$ and $\delta=N^{-1.1}$ for $N$ queries. Compared with unrestricted prefix sharing (efficient but not private), DP-Prefix keeps, on average, 78% of the cache hits that unrestricted sharing achieves on published traces while providing formal privacy guarantees. We further show that even an attacker with exact knowledge of the prefix-cache state cannot infer private information beyond what is permitted by the differential privacy guarantee.

</details>

### [ShadowNet: Streaming Differentially Private Temporal Network Generation](https://arxiv.org/abs/2612.24356)
*Lutz Oettershagen* · `cs.CR` · arXiv:2612.24356v1 · relevance 0.12

- **In one sentence**: ShadowNet is a streaming framework that generates synthetic temporal interaction networks under event-level differential privacy, using a private learner with fading-memory statistics and a public generator that post-processes them, with a horizon-independent fixed-noise guarantee.
- **In plain words**: Many online and financial systems produce endless streams of time-stamped interactions, such as messages or payments. Sharing those raw streams can expose individuals, so researchers often publish fake streams that imitate the real ones instead. This paper proposes ShadowNet, which builds such fake streams continuously while mathematically limiting how much any single real event can be inferred from what is released.
- **Why it matters**: Most existing generators need offline training and give no formal privacy guarantee for continuous release, so a method that does both while running at high throughput on very large networks (up to 646 million interactions in the evaluation) addresses a practical gap. The text reports that it preserves first-order structural and temporal properties, but it does not detail which properties or how well, so the strength of that claim is hard to judge from this abstract alone.
- **Background needed**: - Temporal interaction network: a sequence of events (A contacts B at time t), arriving as a stream rather than a fixed dataset.
- Differential privacy: a mathematical guarantee that the output looks nearly the same whether or not any one individual's event is included, achieved by adding calibrated random noise.
- Event-level privacy: the protection covers single events rather than whole users.
- Continual release: publishing outputs repeatedly as data arrives, which makes privacy accounting harder because every release can leak something.
- Fading memory: statistics that give recent events more weight and gradually forget older ones.
- Post-processing: any computation on already-privatized outputs does not weaken the privacy guarantee, which is why the generator can be public.
- Synthetic data generator: a model that produces artificial data with similar statistical patterns to the real data. · level: research-level

<details><summary>Original abstract</summary>

Temporal interaction networks in domains like online communication and financial transactions often arrive as unbounded streams of time-stamped events. While real-time access is critical for analytics, releasing raw streams raises privacy concerns. A common workaround is to use data-driven temporal network generators to produce synthetic streams as surrogates. However, existing temporal network generators typically require offline training and offer no formal privacy guarantees for continual release. In this work, we present ShadowNet, a streaming framework for differentially private temporal network generation. ShadowNet decouples privacy from synthesis: a private learner maintains fading-memory statistics, while a public generator produces synthetic streams via post-processing. Joint accounting for decayed activity, event volume, and first appearances yields a horizon-independent event-level differential privacy guarantee: every finite release prefix satisfies the same bound with a fixed noise scale, which also implies privacy of the full countably infinite transcript. Evaluation on networks with up to 646M interactions shows ShadowNet preserves first-order structural and temporal properties with high throughput under strict privacy guarantees, where several baselines fail to scale.

</details>

## Algorithms and complexity

### [Maximum $d$-Clique in Unit Disk Graphs: A Constant-Factor Approximation Algorithm for Arbitrary $d$](https://arxiv.org/abs/2612.23285)
*Gautam K. Das, Kaustav Paul* · `cs.DS` · arXiv:2612.23285v1 · relevance 0.19

- **In one sentence**: The paper gives constant-factor approximation algorithms (factor 13.2 uniformly in d) for Max-d-Clique on unit disk graphs, answering an open question on whether the approximation factor can be independent of d.
- **In plain words**: The problem asks for the largest group of points in a network where every two members are within a set distance d of each other, when the network is built from points on a plane linked by a fixed radius. Finding the exact largest group is hard, so the paper studies algorithms that find a group guaranteed to be within a constant multiple of the best possible size. The authors show a simple method (take the largest ball of radius floor(d/2)) already gives a constant factor for even and odd d, and then improve the odd-d case so that one factor of 13.2 holds for every d.
- **Why it matters**: Earlier work on general graphs could only guarantee factors that grow with the number of vertices, and the unit disk case had only been handled for d=2, so a constant factor independent of d closes a question that was open for several years. The text does not discuss practical applications, and I am not certain how far the techniques extend beyond this geometric setting.
- **Background needed**: - Graph: a set of vertices (points) joined by edges; distance is the number of edges on the shortest path.
- Clique (here a d-clique): a set of vertices where every pair is within distance d, which need not be directly adjacent.
- Unit disk graph: vertices are points in the plane, and two are joined if they are within a fixed radius of each other.
- Approximation algorithm: a fast method that returns a solution whose size is provably within some factor of the optimum.
- Approximation factor: the ratio between the optimum and the returned solution; a constant factor means this ratio does not grow with input size.
- NP-hard: a problem for which no known fast exact algorithm exists and which is believed to be intractable in general. · level: research-level

<details><summary>Original abstract</summary>

Given a graph $G=(V,E)$, a $d$-clique is a set $T\subseteq V$ such that every pair of vertices in $T$ is at distance at most $d$ in $G$. The problem of finding a maximum $d$-clique in a given graph is known as \textsc{Max-$d$-Clique} problem. The \textsc{Max-$d$-Clique} admits an $O(\sqrt{n})$-approximation on general $n$-vertex graphs for every $d\ge 2$. For each fixed $d\ge 2$, approximating the problem within a factor of $n^{1/2-\varepsilon}$ is NP-hard for every $\varepsilon>0$ (Asahiro et al. \emph{Algorithmica} 2018). Abu-Affash et al.\ (SoCG'18, \emph{Discrete $\&$ Computational Geometry} 2021) left open the question of whether the \textsc{Max-$d$-Clique} problem on unit disk graphs admits a polynomial-time approximation algorithm with a constant approximation factor independent of $d$. Very recently, Abu-Affash et al. (CCCG'25) gave a $3/2$-approximation algorithm for $d=2$ on unit disk graphs and again asked the question for $d\ge 3$. Hence, the existence of an approximation algorithm with a constant factor independent of $d$ remained open for quite a few years. In this work, we first show that a simple algorithm that returns a largest ball of radius $\lfloor d/2\rfloor$ achieves an approximation factor of $13.2$ for even $d$ and $250.8$ for odd $d\ge 3$, for \dc. We then design a polynomial-time $13.2$-approximation algorithm for odd $d\ge 3$, thereby establishing a uniform $13.2$-approximation ratio for every $d\ge 2$. Both algorithms only use the adjacency-list representation of the input graph.

</details>

### [A Faster Algorithm and a Lower Bound for Multiplying a Real Matrix by Its Transpose](https://arxiv.org/abs/2612.24224)
*Kisu Yang* · `cs.DS` · arXiv:2612.24224v1 · relevance 0.13

- **In one sentence**: The paper gives a Strassen-type recursive scheme for computing AA^T with a cost ratio of 18/35 relative to a general matrix product, proves real-number lower bounds on the number of products needed, and reports rounding-error analysis and multicore timings.
- **In plain words**: The paper looks at a common calculation: multiplying a grid of numbers (a matrix) by its own transpose, which is a special case of general matrix multiplication. The authors find a recipe that does this with fewer expensive sub-multiplications than earlier published methods, measured against the cost of a general product. They also show that no recipe on 4 by 4 blocks can use fewer than 17 general products, and they check how much numerical accuracy the faster method gives up.
- **Why it matters**: Matrix products sit under many numerical and machine-learning workloads, so shaving the cost of the symmetric case matters in practice. The text reports a measured speedup on one multicore CPU against an optimised library routine, which is a modest, hardware-specific result rather than a general claim.
- **Background needed**: - Matrix: a rectangular grid of numbers; the transpose swaps its rows and columns.
- AA^T: a matrix times its own transpose; the result is symmetric, which allows savings.
- Strassen-type recursion: splitting matrices into blocks and replacing some block products with fewer, cleverly combined products, applied recursively.
- Cost ratio: the cost of the scheme divided by the cost of a general matrix product; lower is better.
- Lower bound: a proven minimum number of operations any scheme of a given type must use.
- Rounding error: small inaccuracy from finite-precision arithmetic; single precision has 24 bits of significand.
- Symmetric rank-k update (SYRK): an optimised library routine for computing products of this form. · level: research-level

<details><summary>Original abstract</summary>

We study the cost of computing $AA^T$ for a real matrix $A$ relative to the cost of a general matrix product when both are computed by Strassen-type recursion. The best published algorithms achieve the ratios $8/13 \approx 0.615$ and, with an additional kind of recursive call, $22/37 \approx 0.595$. We give a scheme on $4 \times 4$ block matrices, Gram-18, with $18$ general products and $14$ recursive products of the form $XX^T$, which achieves the ratio $18/35 \approx 0.514$. We also prove a lower bound: every real scheme on $4 \times 4$ blocks needs at least $17$ general products, and every real scheme on $b \times b$ blocks needs at least $b(b-1)$. The bounds do not hold over the complex numbers. We analyse the rounding error of the scheme, derive a variant that loses two to three of the $24$ bits of single precision relative to the conventional algorithm, and measure an implementation on a multicore CPU. For $n \ge 16000$ on eight threads it computes $AA^T$ in $0.80$ of the time of the symmetric rank-$k$ update of an optimised BLAS and in $0.88$ of the time of the best published scheme.

</details>

## Programming languages and formal methods

### [Optimization-Targeted Fuzzing of Closed-Source CUDA Compilers with Parameterized Templates](https://arxiv.org/abs/2612.23848)
*Xingzhi Zhang, Wai Kin Wong, Dongwei Xiao et al.* · `cs.SE` · arXiv:2612.23848v1 · relevance 0.14

- **In one sentence**: A framework that uses binary analysis and parameterized program templates to fuzz optimization passes in the closed-source NVIDIA CUDA compiler, reporting 69 confirmed or fixed bugs over a two-month campaign.
- **In plain words**: Compilers translate programs into the machine code that runs on graphics chips, and they apply aggressive speed-up optimizations along the way. This paper is about finding cases where those optimizations quietly produce wrong results instead of crashing. The authors built a testing tool that works without the compiler's source code, using fixed program skeletons whose blanks are filled in automatically to reach these optimizations, and it found 69 bugs in NVIDIA's production compiler, all confirmed or fixed by NVIDIA.</plain>
<parameter name="why">Silent wrong results in GPU software can corrupt computations without any visible error, which matters for the many workloads that depend on GPUs. The text says the oldest bug dates back to CUDA 7 and had persisted for over 11 years, which suggests such errors can survive for a long time. The text does not say how widely these bugs affected real users.</plain>
<parameter name="background">- A compiler translates source code into machine code; "optimizations" are transformations that make the output faster.
- Fuzzing is automated testing that feeds a program many generated inputs to look for failures.
- GPUs run many parallel threads ("kernels" are the parallel functions they execute).
- Closed-source means the compiler's internal code is not public, so testers must work from the compiled binary and observed behavior.
- A "parameterized template" is a fixed program outline with blanks that are filled in with varied values or code fragments.
- An intermediate representation (IR) is the compiler's internal program format.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

NVIDIA's CUDA compiler is foundational system software in modern GPU-accelerated infrastructure. To achieve high performance, the CUDA compiler applies aggressive optimizations when lowering parallel kernels into GPU machine code. However, faulty optimizations can silently corrupt kernel results without crashing, threatening the reliability of downstream GPU workloads. Existing GPU compiler fuzzers prioritize general program diversity and rarely preserve the structural conditions required to trigger deep optimizations. Meanwhile, the closed-source nature of the CUDA compiler limits existing optimization-guided fuzzers that require compiler source code. We present a framework for systematically testing the correctness of optimizations in closed-source CUDA compilers. Our framework uses semantic-guided binary analysis to recover optimization conditions and automatically constructs parameterized program templates. Each template locks triggering structures into a fixed skeleton while exposing value and fragment holes. A local typed-IR generator then instantiates these holes to rapidly explore optimization decision spaces. Over a two-month campaign, our framework uncovered 69 distinct bugs in production CUDA compilers, all confirmed or fixed by NVIDIA. The oldest bug dates back to CUDA 7 and has persisted for over 11 years.

</details>

### [An Empirical Study of Optimization-Type-Aware Test Generation for Compiler Fault Localization](https://arxiv.org/abs/2612.23462)
*Han Le Bao Do, HeuiChan Lim* · `cs.PL` · arXiv:2612.23462v1 · relevance 0.11

- **In one sentence**: An empirical study of OptWit, an LLM-based tool that uses the suspected optimization pass to generate passing and failing test programs for localizing faults in the LLVM compiler, compared against the RecBi baseline on 59 real bugs.
- **In plain words**: Compilers are programs that translate code into instructions a computer can run, and they sometimes contain bugs. To find where a bug lives, developers need test programs that pass or fail, and generating those usually takes costly search or analysis. This paper asks whether a large language model, given only a hint about which optimization step is suspect, can write useful test programs faster.
- **Why it matters**: Faster, cheaper ways to pinpoint compiler bugs could help compiler developers, though the text reports only one compiler, one model, and 59 bugs, so the scope of the result is limited. It is a comparison on a specific benchmark rather than a general claim about LLMs in debugging.
- **Background needed**: - Compiler: software that turns human-written code into machine instructions; LLVM is a widely used open compiler.
- Optimization pass: one step in a compiler that rewrites code to make it faster or smaller; a bug may sit in one such step.
- Fault localization: working out which part of the source code is responsible for a failure.
- Passing/failing test programs: inputs where the compiler behaves correctly versus where it shows the bug; comparing them narrows the search.
- Top-10: the bug location is ranked within the 10 most likely suspects.
- Large language model (LLM): an AI system trained on text and code that can generate programs; GPT-5.2 is the specific model used here.
- Median runtime: the typical (middle) time taken per bug, used to compare speed. · level: research-level

<details><summary>Original abstract</summary>

Compiler fault localization often relies on passing and failing test programs. However, generating these programs can require expensive mutation search and/or program analysis, including control-flow and data-flow graphs. With the advancement of modern large language models (LLMs), there is ongoing research into the effectiveness of LLMs in generating test programs to localize faults in compiler source code. In this work, we investigate whether LLMs can generate effective test programs using limited bug information, particularly the optimization pass suspected of containing the fault. To investigate this question, we developed OptWit, an LLM-based prototype that uses optimization-specific guidance to generate and validate test programs for compiler fault localization. We evaluated OptWit using OpenAI's GPT-5.2 on 59 real LLVM bugs that span 14 optimization types. We compared its fault-localization and runtime performance against a baseline approach, RecBi. OptWit localized 31 of the 59 bugs within Top-10, compared with 29 for RecBi, while achieving approximately 4.5x lower median runtime on the 54 bugs where both approaches successfully generated passing witnesses. These results suggest that LLM-based witness generation with limited optimization-specific information can achieve competitive fault localization at significantly lower runtime.

</details>

## Systems and networking

### [Lean Mean Tracing Machines: Continuous Validation of the Confidential Consortium Framework](https://arxiv.org/abs/2612.24719)
*Heidi Howard, Chris Jensen, Amaury Chamayou et al.* · `cs.DC` · arXiv:2612.24719v1 · relevance 0.13

- **In one sentence**: The paper describes "smart casual verification" of the Confidential Consortium Framework (CCF): Lean specifications, AI-agent-built machine-checked proofs of protocol properties, and trace validation linking the specs to production code, wired into CI.
- **In plain words**: The paper is about checking that a platform for building trustworthy cloud applications actually behaves as its design says, even though distributed systems (many computers cooperating over a network) are very hard to get right. The authors combine written mathematical models, computer-checked proofs, and automated tests that compare real system runs against the model. They report that AI agents could generate proofs in a few hours and repair them in minutes, and that the effort found seven implementation bugs missed by earlier verification work.
- **Why it matters**: It shows a concrete attempt to make formal verification cheap enough for a working production system, with checks running in the team's continuous integration pipeline. Whether this approach generalizes to other systems is not established by the text, which reports experience with one platform.
- **Background needed**: - Distributed system: software running across several machines that must agree despite failures and message delays.
- Formal verification: using mathematical models and proofs to show a system meets its stated properties.
- Lean: a proof assistant, a programming language in which proofs are written and mechanically checked.
- Trace validation: checking that logs recorded from a real system run are consistent with the formal model.
- Continuous integration (CI): an automated pipeline that tests every code change before it is merged.
- Consensus/protocol properties: guarantees such as agreement between nodes, which the proofs target. · level: research-level

<details><summary>Original abstract</summary>

Distributed systems are notoriously difficult to design and implement correctly because they require careful reasoning about concurrency, partial failures, and asynchronous communication. The Confidential Consortium Framework (CCF), an open-source platform for developing trustworthy and reliable cloud applications, is no exception to these challenges. This paper reports our experience applying smart casual verification, which combines formal specification and mechanized proofs with automated testing, to build confidence in the correctness of CCF's design and implementation. Our approach uses specifications in Lean, AI agents to construct machine-checked proofs of protocol properties, and trace validation connecting the specifications to the production code. Traditionally, formal methods have required substantial time and domain expertise, rendering them infeasible for many existing production distributed systems. In contrast, we have found that we can efficiently model CCF's distributed protocols such that agents are able to prove their correctness with relative ease: proof generation takes just a couple of hours and proof repair takes minutes. We have integrated our approach into CCF's continuous integration (CI) pipeline, where trace validation continuously enforces that the implementation remains aligned with specifications and that any substantive changes are accurately reflected in verified properties before they can be merged. This effort uncovered seven implementation bugs not found by our earlier verification efforts.

</details>

### [Selectable In-Pointer ECC Hardening for FreeRTOS](https://arxiv.org/abs/2612.25002)
*Luca Mannella, Stefano Di Carlo, Alessandro Savino* · `cs.OS` · arXiv:2612.25002v1 · relevance 0.11

- **In one sentence**: A build-time software technique that stores a 48-bit kernel pointer inside its original 64-bit word using a single-error-correcting Hamming code, evaluated by fault injection on FreeRTOS kernel pointers.
- **In plain words**: Real-time operating systems are the small software cores that schedule tasks in devices like vehicles, medical equipment and industrial controllers. If a memory address the kernel relies on gets corrupted, for example by a stray hardware fault, the system can misbehave or stop. This paper adds a protection scheme that stores extra check information inside the existing pointer storage, so single-bit errors can be fixed automatically.
- **Why it matters**: Safety-critical devices need the scheduler to keep working even when memory is hit by faults, and the paper reports that the share of non-benign outcomes fell from 90.35% to 0.39% when all targeted pointers were protected in its fault-injection tests. The approach is selectable at build time and reports under 1.8% code size growth, though the text does not establish how it performs on real hardware or in other systems.
- **Background needed**: - RTOS (real-time operating system): a small kernel that schedules tasks with strict timing deadlines.
- Kernel pointer: a stored memory address the kernel uses to find its data structures; corrupting it can break scheduling.
- Hamming code: an error-correcting code that adds check bits so a single flipped bit can be detected and repaired.
- Fault injection: deliberately flipping bits or forcing faults in a running system to measure how often it fails or is unaffected ("Benign" outcomes are harmless ones).
- Transient vs. permanent faults: one-time upsets (such as radiation-induced bit flips) versus lasting hardware defects.
- Build-time selection: choosing which pointers to protect when the software is compiled. · level: intermediate

<details><summary>Original abstract</summary>

Real-Time Operating Systems (RTOSes) play a crucial role in safety-critical domains. The corruption of a kernel pointer can compromise scheduling and system availability, leading to critical failures. To enhance their reliability, this work presents a software hardening mechanism that encodes a 48-bit pointer payload within its original 64-bit storage word using a single-error-correcting Hamming code. The implemented solution also allows selecting at build time the target pointers to protect, without enlarging kernel objects or replicating execution. To demonstrate the efficacy of our proposed approach, we conducted a campaign of 293,040 transient and permanent fault injections targeting 10 kernel pointer locations. We observed that the non-Benign outcome rate decreases from 90.35% without protection to 0.39% with all targets protected. Additionally, fault-free measurements characterize the timing overhead, while static analysis shows a code size increase of less than 1.8%.

</details>

## Human-computer interaction

### [How Does Generative AI Improve Scientific Research Design? Mechanisms of Human-AI Collaboration](https://arxiv.org/abs/2612.23752)
*Lijie Zhou, Junyu Ji, Peiran Wang et al.* · `cs.HC` · arXiv:2612.23752v1 · relevance 0.15

- **In one sentence**: A mixed-methods study of 30 researchers and 25 blinded domain experts examining how generative AI changes the design of research proposals, distinguishing presentation gains from substantive gains and how career stage and disclosure of existing designs relate to expert preference.
- **In plain words**: Researchers increasingly use generative AI tools when planning studies, but it is unclear how these tools actually make a research design better. In this study, 30 researchers wrote proposals with and without AI help, and 25 experts judged the pairs without knowing which was which. The experts generally preferred the AI-assisted proposals, and the authors link this to whether people shared their existing plans with the AI.
- **Why it matters**: It speaks to a practical question for research organizations: whether AI helps only how a proposal reads or also what it actually proposes. The findings are exploratory, and the text gives no detail on how the expert judgments or the statistical checks were carried out, so the strength of the conclusions is hard to judge from this summary alone.
- **Background needed**: - Generative AI: software (such as large language models) that produces text in response to prompts.
- Mixed-methods study: combines numbers (expert ratings, statistics) with interviews and recorded interaction logs.
- Blinded evaluation: judges do not know which proposal was made with AI, reducing bias.
- Paired comparison: each AI-assisted proposal is judged against a matching proposal made without AI.
- Career stage: whether a researcher is senior or junior, which the study treats as a factor.
- Disclosure: the researcher sharing their own existing research design with the AI before asking for help.
- Permutation testing: a statistical check that shuffles the data to see if a result could arise by chance.
- Complementarity: the idea that humans and AI contribute different strengths that combine well. · level: intermediate

<details><summary>Original abstract</summary>

Although generative artificial intelligence (AI) is increasingly used in scientific research, how it improves research design remains insufficiently understood. This mixed-methods study involved 30 researchers and blinded evaluations by 25 domain experts. Evaluations of 29 paired proposals revealed a significant preference for AI-assisted designs. Drawing on research proposals, human-AI interaction records, interviews, and expert comments, we develop an empirically grounded framework distinguishing representational improvement through articulation from substantive improvement through exploration and refinement. Exploratory comparisons show that senior researchers and participants who disclosed their existing designs to AI received greater overall preference advantages than their respective comparison groups. The career-stage difference was particularly evident for data sources. The disclosure association with overall preference was sensitive to statistical adjustment and permutation testing. These findings advance a process-oriented account of human-AI complementarity by distinguishing knowledge possession, disclosure, and integration. Research organizations should support differentiated collaboration strategies, strengthen researchers' evaluation and integration capabilities, and distinguish presentation improvements from substantive contributions.

</details>

### [A Lightweight Standalone VR Environment for Procedural Lunar Gateway Training: Design, Implementation and Preliminary Evaluation](https://arxiv.org/abs/2612.24266)
*Azamat Maraimbekov, Maciej Grzeszczuk, Kinga Skorupska* · `cs.HC` · arXiv:2612.24266v1 · relevance 0.11

- **In one sentence**: A proof-of-concept, modular VR training environment for standalone headsets that recreates selected Lunar Gateway procedures (zero-gravity movement, emergency response, EVA tasks) with in-context instructions, evaluated in a small exploratory study (n=10).
- **In plain words**: Astronauts must practise standard procedures for the Lunar Gateway, a planned space station orbiting the Moon, but many VR training tools need expensive hardware and instructors. This paper describes a lighter VR training setup that runs on a self-contained headset and covers three kinds of scenario: moving in zero gravity, responding to emergencies, and spacewalk tasks. Ten people with no spaceflight experience tried it, and the authors report on their experience, how well they completed tasks, and how much they remembered right afterward.
- **Why it matters**: It shows that a useful training simulation may be possible on modest, low-cost hardware without an instructor present, which could widen access to training. The text does not report detailed results, and the sample is small and the authors call the study exploratory, so the findings are preliminary; the link to future adaptive training that tracks human performance is only a stated goal.
- **Background needed**: - VR (virtual reality): a computer-generated 3D environment viewed through a headset.
- Standalone headset: a VR device with its own processor and battery, with no connected PC.
- Lunar Gateway: a planned NASA-led space station in orbit around the Moon.
- EVA (extravehicular activity): a spacewalk outside the spacecraft.
- Zero-gravity locomotion: moving around in a weightless environment.
- Just-in-time instruction: guidance shown at the moment a user needs it, not in advance.
- Proof-of-concept: a prototype built to test whether an idea is workable, not a finished product.
- Immediate knowledge recall: testing how much a person remembers right after the training. · level: intermediate

<details><summary>Original abstract</summary>

Space exploration missions require astronauts to perform standardized operational procedures under demanding environmental conditions, and VR has therefore become an important component of astronaut training. Many existing solutions, however, rely on high-end hardware and instructor-intensive workflows. This paper presents a lightweight, modular proof-of-concept training environment designed specifically for standalone VR headsets. The system recreates selected Lunar Gateway operational scenarios, including zero-gravity locomotion, emergency response and EVA procedures, with contextual just-in-time instructional support. An initial user study (n=10) with participants without prior spaceflight experience examined user experience, task execution and immediate knowledge recall. Although the~study is exploratory and limited by its sample size, it demonstrates the feasibility of delivering a modular VR environment on resource-constrained standalone hardware and lays the groundwork for future adaptive training environments incorporating continuous human-performance assessment.

</details>

## Information theory

### [Second-order duality of entanglement-assisted quantum channel coding and simulation](https://arxiv.org/abs/2612.24957)
*Mario Berta, Hao-Chung Cheng* · `quant-ph` · arXiv:2612.24957v1 · relevance 0.14

- **In one sentence**: The paper proves second-order (finite-blocklength) expansions for entanglement-assisted classical communication over a memoryless quantum channel and for the cost of simulating that channel, shows that entangling inputs across channel uses cannot improve the second-order term, and establishes a one-shot duality between the two tasks via a common hypothesis testing problem.
- **In plain words**: The paper studies how many classical bits a quantum communication channel can carry when the sender and receiver share entanglement, and how much that same channel costs to imitate. Using a symmetry argument, the authors show that for a small allowed error, linking inputs across uses of the channel does not improve the leading correction term in these rates. They also show the two tasks, sending bits and simulating the channel, match to this same level of precision.
- **Why it matters**: The text says the result resolves a conjecture of Datta, Tomamichel, and Wilde, which gives the work a specific place in quantum information theory. Its link between coding and simulation is a structural point, and its practical relevance beyond this theory is not addressed in the text.
- **Background needed**: - Quantum channel: a noisy physical link that transmits quantum systems.
- Entanglement: a shared quantum correlation between sender and receiver that can be used as a resource.
- Memoryless channel: each use of the channel acts independently.
- Second-order expansion: the refined correction to the leading rate when block length is large but finite, describing how fast performance approaches the limit.
- Channel simulation: reproducing a channel's action using shared resources and classical communication.
- Hypothesis testing: deciding between two candidate states; the text uses it as a common tool for both tasks.
- Purified distance: a measure of how close two quantum states are, used here to set the simulation accuracy.
- Non-signalling assistance: an idealised resource from theoretical physics that is stronger than quantum entanglement alone. · level: research-level

<details><summary>Original abstract</summary>

We derive second-order expansions for the number of classical bits that a memoryless quantum channel can transmit and the number needed to simulate it. Both tasks allow shared entanglement. At fixed decoding error, entangling inputs across channel uses cannot improve the second-order term. This resolves a conjecture of Datta, Tomamichel, and Wilde [Quantum Inf. Process. \textbf{15}, 2569 (2016)]. Our converse uses permutation symmetry to reduce the analysis of the quantum log-likelihood ratio to a Gaussian comparison for sums of correlated measurement outcomes. A one-shot duality relates coding and simulation to the same hypothesis testing problem. In particular, the cost of simulation at purified distance $\epsilon\in(0,1)$ and the number of bits that can be sent at error probability $1-\epsilon^2$ agree to second order. Both expansions also hold with quantum non-signalling assistance.

</details>

### [A counterexample to the conjectured optimality of Gaussian Han-Kobayashi coding](https://arxiv.org/abs/2612.24778)
*Robin Wydaeghe* · `cs.IT` · arXiv:2612.24778v1 · relevance 0.13

- **In one sentence**: The paper shows by counterexample that Gaussian Han-Kobayashi coding does not always reach the sum capacity of the two-sided Gaussian interference channel, even allowing coded time sharing and power control, and reports a formal proof of this in Lean.
- **In plain words**: The paper concerns a conjecture about how best to send two separate wireless messages that interfere with each other. The conjecture said that a standard recipe using ordinary bell-curve-shaped (Gaussian) signals is always the best possible. The authors give a specific example where a mix of other signal shapes, used for a tiny fraction of the time, beats every version of that standard recipe, and they say a computer proof-checking system (Lean) verifies the result.
- **Why it matters**: It settles a question that experts had assumed was true, which matters for knowing the real limits of communication over shared channels. The gain is extremely small (about 5 parts in 10^15 nats per channel use), so its practical impact is unclear; the text does not discuss applications.
- **Background needed**: - Interference channel: two sender-receiver pairs sharing one medium, so each receiver hears the other sender's signal as noise.
- Sum capacity: the highest total data rate both pairs can achieve together.
- Han-Kobayashi coding: a scheme where each sender splits its message into parts that are decoded at different receivers or treated as noise.
- Gaussian inputs: signals whose amplitudes follow a bell-curve distribution; these are the usual, conjectured-optimal choice.
- Time sharing and power control: alternating between schemes over time and adjusting transmit strength.
- Nats: a unit of information, like bits but using the natural logarithm.
- Lean: a formal proof assistant that checks each logical step by computer. · level: research-level

<details><summary>Original abstract</summary>

Gaussian Han-Kobayashi coding does not always achieve sum capacity on the two-sided Gaussian interference channel. We allow coded time sharing and power control. In our example, the senders use non-Gaussian inputs for about $0.44\%$ of channel uses. Their sum rate exceeds every Gaussian Han-Kobayashi sum rate by at least $4.921\times10^{-15}$ nats per channel use. We give a formal proof in Lean.

</details>

## High-energy theory and gravity

### [Witnessing entanglement with the S-Matrix](https://arxiv.org/abs/2612.24902)
*Rafael Aoude, Nathan Moynihan, Michael Reichenberg Ashby* · `hep-th` · arXiv:2612.24902v1 · relevance 0.19

- **In one sentence**: The paper builds an in-in operator framework that turns entanglement witnesses for spin of massive particles into observables computed directly from ordinary scattering amplitudes, with applications to strong, QED, and gravitational interactions.
- **In plain words**: The paper asks whether two colliding particles become entangled, meaning their spin states are linked so neither can be described alone, and whether that can be checked without reconstructing the full quantum state. The authors derive a test quantity, called an entanglement witness, that can be read off from a standard scattering amplitude, the usual number physicists compute for how particles scatter. They apply this to strong interactions at low energy, to long-range electron-like scattering in quantum electrodynamics, and to a gravitationally mediated interaction in a weak-field setting.
- **Why it matters**: If entanglement can be certified from quantities physicists already compute, it offers a practical route to testing whether gravity acts quantum-mechanically, a question that is hard to probe directly. The text does not show experimental realizations, so the connection to measurements remains a proposal rather than a demonstrated result.
- **Background needed**: - Entanglement: two systems whose properties are correlated in a way that cannot be explained by treating each separately; it is a resource in quantum information.
- Spin: an intrinsic quantum angular momentum carried by particles such as electrons and protons.
- Scattering amplitude: the quantity from which the probabilities of particle collision outcomes are computed in quantum field theory.
- Entanglement witness: an observable whose expectation value is positive only if the state is entangled; measuring it certifies entanglement without full state tomography.
- In-in formalism: a method for computing expectation values of operators in a state prepared at early times, used here to connect observables to scattering.
- Weak-field gravity: a regime where gravitational fields are small enough for linearized approximations to apply. · level: research-level

<details><summary>Original abstract</summary>

We develop an in-in operator-based framework for constructing entanglement witnesses observables directly from scattering amplitudes. In particular, we derive an optimal witness for the spin entanglement of massive particles, which we show certifies the entanglement generated by an interaction directly in terms of an ordinary scattering amplitude, without requiring full state reconstruction. We use this setting for different applications from low-energy strong interactions to long-range mediated fermion scattering in QED. Finally, we study entanglement in a gravitationally mediated interaction, assessing its role as a useful probe to test the quantum-informational aspects of gravity in a weak-field setup.

</details>

### [Let's Twist Again: Arbitrary Cyclic Shifts and Irrational Decay Rates](https://arxiv.org/abs/2612.25085)
*Olalla A. Castro-Alvaredo* · `hep-th` · arXiv:2612.25085v1 · relevance 0.19

- **In one sentence**: The paper studies correlation functions of generalized branch point twist fields for arbitrary cyclic shifts of replica copies in 1+1D quantum field theories, and reports that an analytic continuation in the replica number gives a two-point function whose decay rates match the mass spectrum of A_k affine Toda field theory.
- **In plain words**: Physicists use mathematical "twist" operators to calculate how entangled a quantum system is across a boundary. This paper looks at a wider family of these operators, which swap copies of a system in a cyclic shift by an arbitrary amount rather than just one step. The author reports that one specific two-point function, continued to non-integer replica numbers, decays exponentially with distance at a universal rate, and that its subleading decay rates reproduce the particle masses of a known integrable model.
- **Why it matters**: The result links a tool from entanglement calculations to the particle spectrum of an integrable field theory, which could be a useful bridge between these two areas. The text does not show how far the approach extends beyond the stated cases, so its wider significance is uncertain.
- **Background needed**: - Quantum field theory in 1+1 dimensions: a quantum theory of fields in one space and one time dimension.
- Replica trick: computing quantities for n copies of a system and then continuing the answer to non-integer n.
- Entanglement measures: numbers describing how strongly parts of a quantum system are correlated across a boundary.
- Branch point twist fields: operators that encode how copies of a system are glued together, creating a multi-sheeted Riemann surface.
- Two-point function: a correlation between two operators placed at different points, which decays with distance.
- Decay rate and mass scale: in these theories, exponential decay at long distance is set by the masses of the particles present.
- Affine Toda field theory: an integrable model in which particle masses follow a known pattern labelled by a Lie-algebra type (here A_k). · level: research-level

<details><summary>Original abstract</summary>

Branch point twist fields play a prominent role in the analytic computation of entanglement measures of 1+1D quantum field theories, notably in conformal field theories and integrable quantum field theories. The most frequently used field is a symmetry field associated with cyclic permutation symmetry in a (replica) theory consisting of $n$ copies of a given quantum model. Since such a theory is symmetric under any permutations of copies one can define generalized branch point twist fields corresponding to every possible permutation, including permutations $\sigma_k$ that shift a particular copy $j$ in the set $\{1,2,\ldots,n\}$ to $j\mapsto j+k \,\, {\rm{mod}}\,\, n$. In this paper I study the properties of some correlation functions involving these more general fields and propose that they be related to replica quantities which generalize known entanglement measures. These quantities carry geometric information about the connectivity of $n$-sheeted Riemann surfaces. I show that a particular analytic continuation in $n$ of the two-point function of fields associated with permutations $\sigma_1, \sigma_{n-k}$ for $\gcd(n,k)=k$ decays exponentially at large distances with universal leading decay rate $2m \sin\frac{\pi}{k+1}$, where $m$ is a mass scale, and that subleading terms have decay rates which reconstruct the mass spectrum of $A_k$ affine Toda field theory.

</details>

## Statistical physics

### [Interpolation is all you need: mean-field spin-glasses beyond convexity](https://arxiv.org/abs/2612.24240)
*Francesco Camilli, Pierluigi Contucci, Emanuele Mingione* · `cond-mat.dis-nn` · arXiv:2612.24240v1 · relevance 0.13

- **In one sentence**: The paper shows that the free energy (pressure) of mean-field multispecies spin glasses can be obtained by interpolation alone, without assuming convexity of the covariance, and gives an inf-sup variational formula with a finite-size correction bound for centered multispecies Ising models.
- **In plain words**: The paper studies a mathematical model of many magnetic "spins" that are randomly coupled to each other, a standard toy model for disordered materials. The authors compute the model's large-scale average energy per particle, called the pressure, by gradually morphing the complicated interacting system into a simpler one-body system and tracking the change. Their method works even when a key structural condition, convexity of the covariance, does not hold.
- **Why it matters**: Many results in this area relied on convexity, which excludes some natural models, so a method that avoids it widens the class of systems where the answer is known. The text does not say how widely this will be taken up, and its connections beyond mathematical physics are not discussed.
- **Background needed**: - Spin glass: a model of magnetic spins with random, competing couplings between them.
- Mean-field model: each spin interacts with all others weakly, so the system is analysed through averages.
- Pressure (free energy): the large-size limit of the log of the partition function per particle, a measure of the system's average behaviour.
- Interpolation: a proof technique that continuously deforms one system into another and bounds how the quantity changes along the way.
- Covariance and convexity: the covariance describes how the random couplings are correlated; convexity is a shape condition on it that earlier proofs needed.
- Overlap: a measure of similarity between two configurations of spins.
- Brascamp-Lieb inequality: a concentration tool from analysis used to control fluctuations.
- Variational formula (inf-sup): an expression for the answer as an optimisation over two nested choices. · level: research-level

<details><summary>Original abstract</summary>

We show that the pressure of mean-field multispecies spin glasses can be computed by interpolation alone, with no assumption of convexity on the covariance. The interacting system is compared with a one-body system carrying Guerra's hierarchical random field, along a path that is not prescribed in advance but adapts to the system through an ordinary differential equation. The remainder of the comparison, which has a sign only when the covariance is convex, is controlled in size: the overlaps concentrate once they are conditioned on the levels of the hierarchy, a property that follows from the Brascamp-Lieb inequality. For centered multispecies Ising models, convex or not, the limit of the pressure is given by a variational formula of inf-sup type, with a bound on the finite-size correction. The method extends to models in which the disorder has a multiscale structure and to the bipartite model with Ising and spherical spins.

</details>

### [Temporal topology and Dyson anomaly in disordered chiral time-varying media](https://arxiv.org/abs/2612.24590)
*Thomas F. Allard, Paloma A. Huidobro* · `physics.optics` · arXiv:2612.24590v1 · relevance 0.09

- **In one sentence**: A theoretical study of wave scattering in time-varying media with chiral-symmetric disorder, reporting a temporal analogue of Dyson's zero-energy anomalous localization and a disorder-driven temporal topological Anderson insulator with a protected interface state.
- **In plain words**: This paper asks what happens when the properties of a medium change randomly and quickly in time, rather than in space, and how that randomness interacts with topology, a kind of robust structural property. The authors study waves passing through such a medium and report a tunable dip in transmission inside a spectrum that is otherwise amplified. They also show that a two-layer pattern of random modulation can produce a state where a protected interface mode appears, and they say these effects should persist even when the special symmetry they assume is removed.
- **Why it matters**: Time-varying media are an active area in wave optics and photonics, and the paper links disorder and topology in that setting, which the abstract describes as previously unexplored. The text does not show experimental results, so the claim of reach to current platforms rests on the authors' own assertion and should be checked against their later work.
- **Background needed**: - Static vs. time-varying media: normally a material's properties are fixed; here they change in time, so waves can be reflected or amplified in ways that have no static counterpart.
- Disorder and localization: random variations can trap waves so they stop propagating (Anderson localization).
- Chiral symmetry: a mathematical symmetry of a system; in chains it pins certain energies to zero and can make localization behave unusually (Dyson's anomaly).
- Topological insulator: a material whose edge or interface states are protected against small perturbations; disorder can even induce such a phase (topological Anderson insulator).
- Temporal interface state: a protected mode localized in time rather than in space. · level: research-level

<details><summary>Original abstract</summary>

Time-varying media whose properties are modulated on timescales shorter than the period of the waves propagating within them feature phenomena with no counterpart in static media. Notable examples include temporal reflection and momentum gaps, as well as disorder-induced wave amplification or temporal topological localization. The possible interplay between disorder and topology in these systems is however unexplored. Here, we address this question by studying wave scattering in time-varying media with chiral-symmetric disorder, a temporal analogue of disordered chiral chains. We identify the temporal counterpart of Dyson's zero-energy anomalous localization, which manifests as a tunable transmission dip within an otherwise amplified spectrum. Moreover, through a bilayer disordered modulation, we drive the system into a temporal topological Anderson insulator phase, allowing us to engineer a disorder-induced topologically protected temporal interface state. Crucially, we show that signatures of these features survive once the chiral symmetry constraint is lifted, placing them within potential reach of state-of-the-art experimental platforms. Besides exploring the fundamental properties of disordered and topological time-varying media, our work may provide new routes to spectral filtering and wave control.

</details>

## Condensed matter

### [The Kagome Heisenberg Antiferromagnet May Be a Gapped Spin Liquid: Evidence from Memory-Efficient Parallelized Tensor-Network Calculations](https://arxiv.org/abs/2612.24942)
*Arpit Arora, Paavai Pari, Addison D. S. Richards et al.* · `cond-mat.str-el` · arXiv:2612.24942v1 · relevance 0.17

- **In one sentence**: A memory-efficient, multi-GPU implementation of full-update infinite PEPS tensor-network simulations, applied to the spin-1/2 kagome Heisenberg antiferromagnet at bond dimensions up to D=22, which the authors use to argue for a gapped Z2 spin liquid ground state.
- **In plain words**: This paper asks what quantum state the ground state (lowest-energy state) of a magnet with spins arranged in a kagome lattice, a pattern of corner-sharing triangles, settles into. The authors made a computer method that uses far less memory, so they could run much larger approximate simulations and see the state change as the approximation improved. They report that the magnetic order disappears above a certain approximation size and that the remaining state looks like a "spin liquid", a disordered quantum state with no fixed pattern, with a short correlation length.
- **Why it matters**: Whether this material is a gapped or gapless spin liquid has been a long-standing open question in condensed matter physics, and it is also used as a test case for quantum simulators. The conclusion rests on extrapolation trends in simulations at finite bond dimension, so it is a claim the wider community will need to check rather than settled fact.
- **Background needed**: - Spin: a tiny quantum magnetic moment on each site; spin-1/2 is the smallest nonzero value.
- Heisenberg antiferromagnet: neighbouring spins prefer to point in opposite directions.
- Kagome lattice: a 2D pattern of corner-sharing triangles that frustrates magnetic order.
- Spin liquid: a quantum magnet whose spins stay disordered even at zero temperature, with no fixed pattern.
- Gapped vs gapless: gapped means there is a minimum energy cost to excite the system; gapless means excitations can be arbitrarily cheap.
- Z2 vs U(1) Dirac spin liquids: two competing candidate types of spin liquid.
- Tensor network / iPEPS: a way to represent a quantum state on an infinite 2D lattice as a network of small arrays; bond dimension D controls accuracy and cost.
- Full update and corner transfer matrix: standard numerical steps in these calculations; here they are sliced and spread across many GPUs.
- Correlation length: how far spin-spin influence extends; a finite value suggests a gapped state. · level: research-level

<details><summary>Original abstract</summary>

Whether the ground state of spin-$1/2$ kagome Heisenberg antiferromagnet is a gapped $\mathbb{Z}_2$ or a gapless U(1) Dirac spin liquid is both an open question for condensed matter physics and a touchstone problem for quantum simulation. While two-dimensional tensor networks, such as infinite projected entangled-pair states (iPEPS), can simulate these systems without imposed symmetries or finite-size bias, optimizing iPEPS with their full environment has proven too memory-intensive beyond small, and thus often overly approximate, bond dimensions $D$. We remove this memory bottleneck by slicing the dominant corner-transfer-matrix and full-update contractions, and then computing the slices across multiple GPU nodes without introducing added approximation. We benchmark our simulations up to $D=24$, achieving a ${\sim}1000$-fold memory reduction and $115\times$ speedup over traditional iPEPS calculations. Using our efficient simulations and up to 64 NVIDIA GB200 GPUs, we perform the largest full-update iPEPS kagome Heisenberg antiferromagnet simulations ($D=22$) achieved to-date, a dramatic improvement over previous techniques that were limited to $D \leq 6$. Remarkably, simulations in this extended range of $D$ capture a reorganization of the state at $D\approx10$, transitioning from a $120^\circ$ N\'eel order to a quantum spin liquid with no valence-bond order. At $D\ge20$, we find that the correlation length nearly saturates. Based on these signatures, we conclude that the kagome Heisenberg antiferromagnet ground state is a gapped $\mathbb{Z}_2$ spin liquid with a correlation length of $\approx 2$ unit cells. This work demonstrates that the advancement of classical high-performance computing continues to resolve long-standing questions in the quantum sciences, including those once believed to be intractable for classical processors.

</details>

### [Accurate and scalable simulation of quantum many-body dynamics by pooling across time](https://arxiv.org/abs/2612.23539)
*Yi-Ran Xue, Chenan Wei, Yuxuan Zhang et al.* · `quant-ph` · arXiv:2612.23539v1 · relevance 0.16

- **In one sentence**: LAMP (lag-corrected moment pooling) reduces the finite-sample bias in neural-network quantum state time evolution by pooling quantum geometric tensor and variational force estimates across time steps and correcting for the resulting lag, and is benchmarked against a quantum annealer and standard neural-network evolution.
- **In plain words**: This paper is about simulating how quantum systems with many interacting particles change over time, using a neural network as a compact stand-in for the system's quantum state. The authors found that random noise from sampling was pushing each update in a biased direction, and that this bias built up and cut short how long the simulation stayed reliable. Their method averages estimates across neighbouring time steps and corrects for the delay this introduces, which they report extends accurate simulations to larger systems and later times.
- **Why it matters**: Claims of quantum advantage depend on how well classical methods can match quantum hardware, so a classical method that stays accurate at a thousand spins matters for that debate. The text reports comparisons only against a quantum annealer and standard neural-network evolution; how general the gains are beyond the systems studied is not established by the text.
- **Background needed**: - Quantum many-body system: many interacting quantum particles (spins here), whose full state grows exponentially hard to store.
- Neural-network quantum state (NQS): a neural network that encodes the quantum state's amplitudes compactly.
- Real-time dynamics: how the state evolves under time, as opposed to finding a ground state.
- Variational update: each time step adjusts the network's parameters to follow the evolution; here estimated from random samples.
- Finite-sample bias: systematic error from estimating quantities with a limited number of random samples.
- Quantum geometric tensor and variational force: mathematical objects that set the parameter update; the paper estimates them by sampling.
- Entanglement and volume-law: strong quantum correlations that grow with system size, which make classical simulation hard.
- Quantum annealer: a specialised quantum device used here as a comparison point.
- Time crystal: a driven many-body phase that repeats its pattern periodically; used as a test case. · level: research-level

<details><summary>Original abstract</summary>

Simulating the real-time dynamics of quantum many-body systems is a long-standing challenge, particularly in higher dimensions and at late times, where entanglement can grow rapidly. Neural-network quantum states (NQS) can represent highly entangled states, yet a fundamental obstacle has long persisted: finite-sample noise biases each variational update, and the accumulation of these biases limits the accessible evolution time. Here we introduce lag-corrected moment pooling (LAMP), which suppresses this bias by pooling estimates of the quantum geometric tensor and variational force across successive time steps and correcting for the resulting lag. On the three-dimensional diamond lattices used to claim quantum advantage, LAMP is more accurate than the quantum annealer and reaches a thousand spins with independently cross-validated accuracy. On densely connected bicliques with volume-law entanglement, where traditional tensor networks are no longer efficient, LAMP still outperforms the quantum annealer, reaching sizes beyond the quantum annealer's embedding limit, with polynomial cost scaling over the sizes studied. In time-crystal simulations, LAMP reaches times at which standard neural-network evolution diverges, at an order of magnitude lower cost. Applications to moir\'e materials and molecules demonstrate its broader scope. These results expand the range of strongly entangled dynamics accessible to classical simulation and raise the bar for demonstrating quantum advantage.

</details>

## Particle physics

### [Are neutrinos their own antiparticles? The quest for neutrinoless double beta decay](https://arxiv.org/abs/2612.24755)
*Frank F. Deppisch* · `hep-ph` · arXiv:2612.24755v1 · relevance 0.18

- **In one sentence**: A short overview arguing that searches for neutrinoless double beta decay, a hypothetical nuclear process that would show neutrinos are their own antiparticles (Majorana particles), are a key test of physics beyond the Standard Model.
- **In plain words**: The piece asks whether neutrinos, tiny nearly massless particles, are their own antiparticles. It points to a rare process called neutrinoless double beta decay, which some experiments are trying to detect. The text is a brief introduction and does not report any new experimental results.
- **Why it matters**: Neutrino masses and the imbalance between matter and antimatter in the universe are not explained by the current Standard Model of particle physics. The text suggests that finding this decay would help settle that question, though it gives no details of how or whether that would happen.
- **Background needed**: - The Standard Model: the current best theory of known particles and forces, which the text says is successful but incomplete.
- Neutrinos: very light, electrically neutral particles that rarely interact with matter.
- Antiparticle: a partner particle with opposite charge-related properties; a Majorana neutrino would be identical to its own antiparticle.
- Beta decay: a nuclear process where a nucleus emits an electron and a neutrino; "double" means two such steps at once.
- Neutrinoless double beta decay: the hypothesized version where no neutrinos are emitted, which would only occur if neutrinos are Majorana particles.
- Matter-antimatter asymmetry: the unexplained fact that the universe contains far more matter than antimatter. · level: research-level

<details><summary>Original abstract</summary>

The Standard Model is astonishingly successful, yet incomplete. It cannot explain neutrino masses or the universe's matter-antimatter asymmetry. The search for neutrinoless double beta decay is our most promising path to unlock these mysteries. In probing the fundamental nature of the neutrino, it will decide on the fate of the Standard Model.

</details>

### [Coordinate-space representation of the hadronic vacuum polarization in lattice QCD: a tree-level analysis of cut-off effects](https://arxiv.org/abs/2612.24595)
*Georg von Hippel, Harvey B. Meyer, Cornelia T\"olle* · `hep-lat` · arXiv:2612.24595v1 · relevance 0.17

- **In one sentence**: A tree-level lattice perturbation theory analysis of the covariant coordinate-space method for the hadronic vacuum polarization, finding that the O(a^2 log(aQ)) cut-off artifacts seen in the time-momentum method are absent, and deriving position-space continuum expansions of the Wilson propagator with numerical tree-level improvement data.
- **In plain words**: This paper looks at how a numerical simulation of the strong nuclear force, run on a grid of points in space and time, can be made to match the real continuous world more closely. The specific quantity is the hadronic vacuum polarization, a term needed to predict the muon's magnetic moment and how the electromagnetic coupling changes with energy. The authors work through a simplified, leading-order version of the calculation and report that one standard way of organizing the calculation (the covariant coordinate-space method) does not show a particular type of grid-spacing error that the older time-momentum method does.
- **Why it matters**: Continuum extrapolation is a named source of systematic error in these predictions, and the paper suggests a way to reduce it, which matters for comparing Standard Model predictions with muon measurements. The result is an analytical, tree-level (leading-order) finding, so it is not yet a full simulation result; its impact on the full calculation is something the text only expects, not demonstrates.
- **Background needed**: - Lattice QCD: simulating the strong force on a discrete grid of points with spacing a; results must be extrapolated to a→0 (the "continuum limit").
- Cut-off effects: errors that scale with a power of the grid spacing; here O(a^2 log(aQ)) means a small error that carries a logarithm.
- Hadronic vacuum polarization (HVP): a quantum correction from quark-antiquark loops, a key input to the muon anomalous magnetic moment (g-2) and the running electromagnetic coupling.
- Time-momentum vs coordinate-space representations: two ways of organizing the same HVP integral over space-time.
- Tree-level / lattice perturbation theory: a leading-order expansion in the coupling and grid spacing, used to find the form of errors analytically.
- Wilson propagator: the discretized description of a quark's propagation between two points. · level: research-level

<details><summary>Original abstract</summary>

Lattice QCD calculations of the hadronic vacuum polarization (HVP) represent an important ingredient for Standard Model predictions of the muon anomalous magnetic moment and the running of the electromagnetic coupling. An important source of systematic error is the continuum extrapolation, which in the case of the established time-momentum representation (TMR) method is known to suffer from logarithmically enhanced cut-off effects. In the present paper we analyze the continuum limit of the covariant coordinate space (CCS) method to leading order in lattice perturbation theory, where in contrast to TMR we find $O(a^2\log(aQ))$ artifacts to be absent. For this analysis we derive explicit expressions for the continuum expansion of the Wilson propagator in position space using a more general framework that gives insights into the structure of position-space continuum expansions. We also present numerical results which can be used for tree-level improvement in full lattice QCD computations. Both analytical and numerical results reveal that space-time integrals can in principle be discretized without cut-off effects. These findings lead us to expect the continuum extrapolation of short-distance dominated HVP observables to be facilitated by the CCS representation.

</details>

## Nuclear physics

### [Leading-order flavor diffusion for hot and dense QCD](https://arxiv.org/abs/2612.24766)
*Isabella Danhoni, Guy D. Moore* · `hep-ph` · arXiv:2612.24766v1 · relevance 0.16

- **In one sentence**: The paper extends leading-order weak-coupling calculations of quark flavor diffusion in QCD to finite baryon chemical potential, and studies how the matrix-valued flavor diffusion coefficient changes as density increases.
- **In plain words**: The paper looks at how different kinds of quarks (the building blocks of protons and neutrons) spread out through the hot, dense soup of matter that forms in certain high-energy collisions and in merging neutron stars. The authors redo an existing theoretical calculation for matter that is packed more densely with particles, and show how the spreading behaviour changes as density goes up. The text provides the setup and goal but does not give specific numerical results in the excerpt shown.</plain>
<parameter name="why">Understanding how quarks diffuse in dense matter helps interpret what experiments in heavy-ion collisions and neutron-star mergers might show about this state of matter. The text does not say which specific observations would be affected, so the link to experiments is a plausible motivation rather than a demonstrated result.</why>
<parameter name="background">- Quark-Gluon Plasma (QGP): a very hot state of matter in which quarks and gluons are not locked inside protons and neutrons.
- QCD: quantum chromodynamics, the theory of the strong force that binds quarks.
- Heavy ion collisions: experiments that smash large atomic nuclei together to briefly create extreme matter.
- Baryon chemical potential (μ): a measure of how crowded the matter is with baryons (such as protons and neutrons); higher μ means denser matter.
- Flavor: the type of quark (up, down, strange, etc.); flavor diffusion is how these types spread through the medium.
- Diffusion coefficient: a number (here a matrix, since several flavors are involved) describing how fast something spreads.
- Weak-coupling, leading order: an approximation that works when the interaction strength is small, keeping only the simplest terms.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Intermediate-energy heavy ion collisions and merging neutron stars may explore the Quark-Gluon Plasma in a regime where baryon chemical potentials are large. Here, we extend the leading order weak-coupling diffusion calculations of QCD to finite $\mu$, and study how flavor diffusion changes in a system with increasing density, including the matrix form of the diffusion coefficient in such systems.

</details>

### [Scaling models for the EMC effect and its isospin dependence](https://arxiv.org/abs/2612.23329)
*Abhyuday Sharda, John Arrington, Nadia Fomin et al.* · `nucl-th` · arXiv:2612.23329v1 · relevance 0.14

- **In one sentence**: The paper tests several simple hypotheses for the origin of the EMC effect (the suppression of quark distributions in bound nucleons) using ab initio calculations in light nuclei, and predicts both their mass dependence and their isospin (proton-neutron) dependence.
- **In plain words**: Protons and neutrons inside a nucleus do not carry exactly the same momentum-sharing pattern of quarks as free ones; this is called the EMC effect. The authors take several simple explanations for it, run them through detailed calculations of light nuclei, and compare what each one predicts. They find that the overall size of the effect looks much the same across the explanations, but they differ in how the effect splits between up and down quarks.
- **Why it matters**: The paper suggests that measuring how the effect differs between protons and neutrons could help tell the competing explanations apart, and could shed light on why the effect tracks short-range correlations between nucleons. The text does not show whether such measurements will settle the question, so the payoff is uncertain.
- **Background needed**: - Nuclear parton distribution functions (PDFs): maps of how much of a nucleon's momentum is carried by quarks and gluons.
- EMC effect: a measured difference between PDFs in bound nucleons and free ones, found decades ago as a surprise.
- Light nuclei: nuclei with few nucleons, where detailed ab initio (first-principles) calculations are feasible.
- Short-range correlations (SRCs): brief, close-range pairings of nucleons inside a nucleus, linked to the EMC effect in experiments.
- Isospin: the proton versus neutron character of a nucleus; flavor dependence means up and down quarks respond differently.
- Based only on the abstract-level text provided; specific formulas and numerical results are not included here. · level: research-level

<details><summary>Original abstract</summary>

While the EMC effect has historically been parameterized as a function of nuclear mass or average nuclear density, modern calculations and new measurements of the A dependence in light nuclei suggest a more complicated connection to nuclear structure. The observation that the EMC effect scales with the contribution of short-range correlations in nuclei suggests that there may also be a flavor dependence to the EMC effect, which has generally been neglected. In this paper, we take a variety of simple hypotheses for the origin of the EMC effect and evaluate their impact in light nuclei using ab initio nuclear structure calculations. From this, we can predict both the A dependence of the EMC effect in light nuclei and the isospin dependence for each of these hypotheses. These provide an estimate of the range of potential flavor-dependent effects in nuclear pdfs, as well as predictions that can be tested using recent measurements of a range of light nuclei. We find that multiple models predict very similar results for the EMC effect in stable and even unstable light nuclei, making it difficult to separate these different physical pictures. However, while the overall EMC effect of these models is very similar, they make very different predictions for the flavor-asymmetry of the EMC effect, providing a way to distinguish between different underlying mechanisms, and the possibility of explaining the underlying cause of the correlation between the EMC effect and SRCs.

</details>

## Quantum information and computing

### [Information bounds on private quantum sensing](https://arxiv.org/abs/2612.24142)
*Matteo Rosati, Marco Barbieri* · `quant-ph` · arXiv:2612.24142v1 · relevance 0.21

- **In one sentence**: The paper derives an information-theoretic bound relating an eavesdropper's and legitimate users' information to the ratio of their estimation errors in private network quantum sensing, applied to qubit and continuous-variable sensor networks.
- **In plain words**: The paper looks at how several quantum sensors can jointly measure something, such as a physical parameter, while keeping the measurement results hidden from an eavesdropper. The authors show that the gap between how much an eavesdropper and the legitimate users learn bounds how their measurement errors compare. They then use this bound to evaluate qubit and continuous-variable sensor networks, and report that Gaussian attacks are optimal in the continuous-variable case.
- **Why it matters**: It offers a common framework linking quantum metrology (precise measurement) and quantum communication (secure transmission), which the abstract says are currently hard to connect. Its relevance beyond this theory is not established by the text, so the practical impact is uncertain.
- **Background needed**: - Quantum metrology: using quantum states to measure a parameter more precisely than classical sensors can.
- Estimation error: how far a measured estimate typically lies from the true value.
- Quantum information: the amount of information about a parameter carried by a quantum system.
- Eavesdropper: a party trying to learn the secret measurement information without authorization.
- Secret-key rate: how many secure bits per use can be shared privately; the paper frames sensing performance in similar terms.
- Qubit: the basic quantum unit of information, a two-level system.
- Continuous-variable systems: quantum systems described by continuous quantities such as light field amplitudes.
- Gaussian attack: an eavesdropping strategy where the attacker's operations are Gaussian, a common class in continuous-variable quantum communication.
- Check rounds: test rounds used to estimate how much an attacker could have learned, without using the sensing data itself. · level: research-level

<details><summary>Original abstract</summary>

Efforts towards understanding private network quantum sensing are hindered by the lack of a shared conceptual framework between quantum metrology and quantum communications. Here we show that the exponential of the difference of the information held by an eavesdropper and that of the legitimate users bounds the ratio between their estimation errors. The metrological performance is thus evaluated in terms akin to a secret-key rate. Thanks to the general applicability of our method, we evaluate the bound for qubit and continuous-variable sensor networks using check-round data alone; we show that Gaussian attacks are optimal in the latter case, and also limit what untrusted nodes can learn.

</details>

### [Single-ion logical qubit with strongly biased errors](https://arxiv.org/abs/2612.23715)
*Jameson O'Reilly, Vikas Buchemmavari, Oliver Miller et al.* · `quant-ph` · arXiv:2612.23715v1 · relevance 0.20

- **In one sentence**: The paper characterizes the error structure of a Z-basis spin-cat logical qubit encoded in the metastable D5/2 manifold of a single 40Ca+ ion, reporting strongly biased erasure, phase-flip, and amplitude errors during a bias-preserving entangling gate and demonstrating repeated autonomous correction of amplitude errors.
- **In plain words**: Quantum computers store information in fragile physical systems, and errors are the main obstacle. This paper studies a way of storing one logical bit of quantum information in a single trapped calcium ion, using a higher-energy set of its internal levels, so that most errors take a predictable form. The authors report that most detectable "erasure" errors come from one of the two states, that phase flips dominate the remaining errors, and that a correction step can be run repeatedly during a circuit to counter some amplitude errors.
- **Why it matters**: Errors that are strongly biased in a known direction can, in principle, make error correction cheaper in hardware, which is why the combination of three biases is the paper's main claim. The text does not show how large the resource savings would be, so the practical benefit remains a possibility rather than a demonstrated result.
- **Background needed**: - A qubit is a two-level quantum system; a logical qubit is information spread across several physical ones to protect it from errors.
- Trapped ion qubits: a single charged atom held by electric fields, with its internal energy levels used as the qubit.
- Erasure error: an error whose occurrence is known (flagged), so its location is identified.
- Pauli errors: bit flips (swapping the two states) and phase flips (changing the sign of the relative phase); "bias" means one type is much more common than the other.
- Spin-cat code: encodes the logical bit in superpositions of coherent states of a larger, multi-level system (a qudit), which is why the text mentions high-dimensional qudits.
- Metastable level: an excited energy level that lives long enough to be useful for storing information.
- Leakage: the system escaping the intended two-level subspace.
- Bias-preserving gate: a two-qubit operation designed so it does not convert the dominant error type into the other type. · level: research-level

<details><summary>Original abstract</summary>

Encoding logical qubits in high-dimensional qudits provides a mechanism to reduce the resources needed to achieve fault-tolerant error correction. Here, we study the error structure of a $Z$-basis spin-cat encoded in the metastable D$_{5/2}$ manifold of a $^{40}$Ca$^+$ ion. During a bias-preserving maximally-entangling gate, we project a maximum erasure fraction of $>96\%$, a bias of $\sim1000$ for those erasure errors to originate from the lower qubit state, and a strong Pauli error bias towards phase flips. Leakage and bit flip errors are negligible due to the simple level structure and selection rules, respectively. Further, we experimentally demonstrate repeated autonomous correction of amplitude errors induced by spontaneous scattering and by single qubit gates, which helps to prevent bit flips across long circuits. The simultaneous presence of all three of these error biases is unique to this encoding and this platform, which maintains its pre-existing compatibility with high-rate error correction codes and potential for ultra high-fidelity control. All of these features are known to enable more efficient quantum error correction on their own and their combination may lead to further gains.

</details>

## Optics and atomic physics

### [Frequency stability transfer between lasers separated by 180 nm through an unbalanced interferometer assisted by an acousto-Optic tunable filter](https://arxiv.org/abs/2612.24700)
*Mathias Polverino, Sacha Welinski, Vincent Crozatier et al.* · `physics.optics` · arXiv:2612.24700v1 · relevance 0.16

- **In one sentence**: The paper demonstrates transferring the frequency stability of one laser to another laser whose wavelength differs by 180 nm, using an unbalanced interferometer and an acousto-optic tunable filter, and verifies the result with electromagnetically induced transparency.
- **In plain words**: Some experiments need several laser colors that all stay locked to a very steady frequency. This work shows a way to make one laser copy the steadiness of another laser whose color is quite different (180 nm apart). The controlled laser stayed stable to better than 1 part in 10 billion for up to about 2,000 seconds, as checked with an atomic effect called electromagnetically induced transparency.
- **Why it matters**: Lasers at several wavelengths that are stable and simple to control matter for quantum experiments, which often need many colors at once. The text suggests the method could support compact, multi-wavelength laser setups, but it does not show this in a working system, so that remains a possibility rather than a demonstrated result.
- **Background needed**: - Laser frequency stability: how little a laser's color drifts over time; the paper quotes a relative figure of better than 1e-10 over about 2000 s.
- Interferometer: a device that splits light into two paths and recombines them; an unbalanced one has paths of different length, so its output reveals frequency changes as phase changes.
- Acousto-optic tunable filter: a crystal driven by sound waves that selects a chosen light color, and can be tuned electronically.
- Frequency locking: an electronic feedback loop that keeps one laser's frequency tied to a reference.
- Electromagnetically induced transparency: a effect in atoms where a second laser makes a gas suddenly transparent at a narrow color, used here as a sensitive test of laser stability.
- The text gives no details on the specific lasers, wavelengths, or noise measurements beyond the summary figures. · level: research-level

<details><summary>Original abstract</summary>

We demonstrate an optical frequency stability transfer between two lasers separated by 180 nm using an unbalanced interferometer and an acousto-optic tunable filter. The controlled laser achieved a relative stability better than $1\times{}10^{-10}$ up to $2\times{}10^{3}$s, showcased through the phenomenon of Electromagnetically Induced Transparency. The lock enables frequency tuning over hundreds of MHz while preserving stability and low-frequency noise operation. This method requires minimal laser power and provides continuous and broadband differentiated control over the stabilized lasers, paving the way for a multi-wavelength and compact laser control architecture compatible with quantum applications.

</details>

### [A fermionic $^{171}$Yb clock-magic microscope enabled by matter-wave refocusing](https://arxiv.org/abs/2612.24789)
*Ren\'e A. Villela, Er Zu, Fabian Maier et al.* · `cond-mat.quant-gas` · arXiv:2612.24789v1 · relevance 0.12

- **In one sentence**: The paper demonstrates site-resolved fluorescence imaging of fermionic 171Yb atoms in a clock-magic 3D optical lattice, prepared into a single 2D layer by laser cooling and a matter-wave lens refocusing step, reaching a 3D motional ground-state fraction of 0.95 and a reported 98.40% pinning fidelity over about 7000 sites.</one_liner>
<parameter name="plain">Researchers want to take snapshots of individual atoms sitting in a grid of laser-made "pockets," which is useful for quantum simulators. This work uses a fermionic type of ytterbium atom and prepares a single flat layer of atoms by cooling them with lasers and then briefly letting them spread out and refocus, like a lens focusing light. They report that they can photograph individual atom positions with very few errors across roughly 7000 sites.</plain>
<why>The text reports that cooling is done in the lattice rather than by evaporation, so the authors suggest atoms could be cooled back and reused, which they describe as a step toward continuous fermionic quantum simulators. Whether this works in practice beyond the reported measurements is not shown in the text.</why>
<background>
- Optical lattice: a grid of intersecting laser beams that traps atoms in regular pockets, like egg crates of light.
- Fermions: one class of particles (here 171Yb atoms) that obey the Pauli exclusion principle, so two cannot occupy the same state.
- Quantum simulator: an experimental system of atoms arranged on a grid, used to mimic other quantum systems.
- Laser cooling: using light to slow atoms down, so they become colder and move less.
- Motional ground state: the lowest possible vibrational energy of an atom in its trap; a high fraction means atoms are nearly still.
- Magic wavelength / clock-magic: a lattice laser color chosen so that the trapping light does not shift the energy levels used for precision timing (clock transition), which keeps the atoms' internal states clean.
- Fluorescence imaging: photographing atoms by the light they scatter when lit by a laser.
- Fidelity: the fraction of cases where the measured result matches the true state.
- Convolutional autoencoder: a neural network that learns image features; here used to read out which sites are occupied without labelled training examples.
</background>
<difficulty>research-level</difficulty>

<details><summary>Original abstract</summary>

We demonstrate site-resolved imaging of fermionic $^{171}$Yb in a clock-magic three-dimensional (3D) optical lattice with in-plane lattice constant $a \sim 380$ nm. The entire preparation of ultracold fermions in a single 2D layer consists of direct laser cooling combined with matter-wave refocusing. We load the atoms from a 3D magneto-optical trap on the 556 nm intercombination line into several planes of the 3D lattice and cool them with in-lattice molasses and with clock sideband cooling along the vertical axis. Released into a tightly focused elliptical light sheet that acts as a matter-wave lens, sufficiently cold atoms refocus at its center after a quarter of the sheet's trap period. Quenching the 3D lattice back on at that instant recaptures them into a single plane, and recooling along all three axes results in a 3D motional ground-state fraction of $0.95^{+0.05}_{-0.17}$. Fluorescence imaging on the broad 399 nm $^1S_0 \rightarrow {}^1P_1$ transition resolves single lattice sites, with simultaneous Raman sideband cooling on the 556 nm intercombination line under near-magic conditions for the optical pumping transition. The on-site occupations are reconstructed with a fidelity of 99.82(2)% per atom by a convolutional autoencoder trained on experimental snapshots without supervision, and we measure a pinning fidelity of 98.40(3)% per 1 s exposure across a region of about 7000 lattice sites. Since the sample is cooled in the lattice rather than by evaporation, the same cooling could restore the motional ground state after imaging, so that atoms could be reused or replaced from a reservoir, paving the way to continuous fermionic quantum simulators.

</details>

## Fluids and plasma

### [Study on the evolution of safety factor and kink modes in tokamak sawtooth discharges under ohmic heating conditions](https://arxiv.org/abs/2612.23607)
*Yong Shen, Jiaqi Dong, Hongda He et al.* · `physics.plasm-ph` · arXiv:2612.23607v1 · relevance 0.09

- **In one sentence**: Using EFIT equilibrium and GATO stability simulations of ohmic sawtooth discharges in the HL-2A tokamak, this paper scans the axial safety factor q_0 and poloidal beta to trace how an m=1/n=1 internal kink mode grows and triggers sawtooth collapse and internal disruptions.
- **In plain words**: Fusion devices called tokamaks heat plasma (a gas of charged particles) with electric current, and the core periodically collapses in a sawtooth pattern. This paper uses computer models of HL-2A experiments to study how a particular instability inside the plasma grows through each cycle. The authors report that the instability appears when a safety-factor value drops below 1, becomes unstable once a pressure-related parameter exceeds about 0.3, and that its growth drives the internal collapse.
- **Why it matters**: Sawtooth collapses and internal disruptions can affect how long and how stably a tokamak can run, so understanding their trigger matters for fusion power plant design. The text presents this as a simulation-based interpretation of experiments; it does not give measured validation details, so its generality beyond HL-2A is unclear.
- **Background needed**: - Tokamak: a doughnut-shaped magnetic fusion device that confines hot plasma.
- Ohmic heating: heating the plasma by passing electric current through it.
- Sawtooth: a repeated slow buildup and sudden collapse of the plasma core temperature.
- Safety factor q: a measure of how much the magnetic field lines twist around the torus; q_0 is its value at the center.
- Kink mode: a magnetohydrodynamic (MHD) instability where the plasma column bends or displaces helically; an m=1/n=1 mode is the simplest internal version.
- Beta (poloidal beta): ratio of plasma pressure to magnetic pressure from the plasma's own current; higher values tend to destabilize modes.
- Disruption: a sudden loss of plasma confinement; EFIT and GATO are standard equilibrium and stability codes. · level: research-level

<details><summary>Original abstract</summary>

Sawtooth discharge is an important discharge mode in tokamak experiments. Based on ohmic discharge experiments in the HL-2A tokamak and employing the MHD equilibrium code EFIT and stability code GATO, this study investigates the evolution of kink modes in toakamk sawtooth discharges by simulating and scanning the magnetohydrodynamic (MHD) equilibrium and stability at different axial safety factor (q_0) and poloidal beta (\b{eta}_"p" ). The results indicate that during the sawtooth quiescent phase, the q_0 of circular cross-section plasma typically ranges between 0.6 and 0.8, while the q_0 of divertor plasma is slightly less than 1, and it relaxes to slightly above 1 when the sawtooth wave collapses. When q_0<1, an m=1/n=1 internal kink mode appears in the plasma. If \b{eta}_"p" >0.3, the mode becomes unstable. As \b{eta}_p increases, the instability continues to develop, and at higher \b{eta}_"p" , the growth of kink instability leads to internal disruptions, triggering sawtooth collapse. Sawtooth discharges are in a dynamic process where the plasma oscillates between unstable (when q_0<1) and stable (when q_0>1) states during each sawtooth cycle. As long as the operational \b{eta} limit is not beyond, internal disruptions caused by kink instability do not lead to major disruptions. Whether the plasma disrupts or not depends on whether the kink mode continues to develop, so the operational \b{eta} limit is determined on the base of the kink mode \b{eta} limit when q_0~>1. We explained the internal disruptions and sawtooth collapses from the perspective of evolution of kink modes according to experimental and simulation results.

</details>

### [Evaluation of Explicit Algebraic Reynolds Stress Models for Turbulent Flow Simulations](https://arxiv.org/abs/2612.24890)
*Thamires das Chagas Silva, Jo\~ao Luiz F. Azevedo* · `physics.flu-dyn` · arXiv:2612.24890v1 · relevance 0.09

- **In one sentence**: Evaluates two explicit algebraic Reynolds stress models, a more advanced class of turbulence closures, within 3-D RANS finite-volume simulations of transonic aeronautical flows involving shocks, shock-boundary layer interaction, and separation.
- **In plain words**: The paper looks at how air moves over aircraft-like shapes, where the turbulent (chaotic, swirling) motion of the air is hard to predict. The authors test two somewhat more detailed mathematical models of that turbulence in computer simulations, focusing on flight conditions with shock waves and separated airflow. The text reports that the test cases, which are still simplified, suggest there is potential for improvement over standard approaches for transonic flows with shocks.
- **Why it matters**: Predicting shocks and flow separation on wings is a practical concern for aircraft design, and the authors aim for a method that industry could afford to run. The text claims only potential improvement on simplified cases, so it is best read as an early evaluation rather than a settled result.
- **Background needed**: - RANS (Reynolds-averaged Navier-Stokes): equations describing airflow with turbulence averaged out, the standard tool for aircraft simulation.
- Turbulence closure model: an added set of rules approximating the effect of turbulent swirls, since the full motion cannot be computed directly.
- Reynolds stress: the extra momentum transfer caused by turbulence; models that compute it directly are more detailed than simpler eddy-viscosity models.
- EARSM (explicit algebraic Reynolds stress model): a cheaper, simplified form of such stress models that avoids solving a full set of extra transport equations.
- Transonic shock and boundary layer: near the speed of sound, shock waves can form on a wing and interact with the thin layer of slowed air next to the surface, sometimes causing separation.
- Finite volume method on unstructured grids: a way of dividing the flow region into small cells and solving conservation equations in each cell. · level: research-level

<details><summary>Original abstract</summary>

Two explicit algebraic Reynolds stress models (EARSMs) are evaluated in the present work to simulate turbulent flows around aeronautical configurations. The paper solves the 3-D Reynolds-averaged Navier-Stokes (RANS) equations, coupled with appropriate turbulence closure models. Equations are discretized using a cell-centered, finite volume method for general unstructured grids. The main thrust of the work is to study the possible improvement in the representation of flight conditions in which there are shock waves, interaction between shock waves and boundary layers, or flows with separation. The present work is part of an effort concerned with evaluating the effects of more advanced turbulence models in the solution of such flows, at the same time that providing for a cost-effective flow simulation capability that could be used by industry. The test cases addressed in the paper, although still somewhat simplified, demonstrate that there is potential for improvement in the representation of transonic flows with shock waves with the use of the nonlinear turbulence models.

</details>

## Biological physics

### [Non-reciprocal consumer-resource dynamics beyond the classical niche paradigm](https://arxiv.org/abs/2612.24906)
*Paul Duruisseau, Ada Altieri* · `cond-mat.dis-nn` · arXiv:2612.24906v1 · relevance 0.05

- **In one sentence**: A dynamical mean-field analysis of the non-reciprocal MacArthur consumer-resource model, deriving effective stochastic dynamics and a linear-stability threshold for collective instability under logistic, sublinear, and chemostat resource supply.
- **In plain words**: The paper asks when many species competing for shared food sources settle into a stable mix and when their populations keep fluctuating. The authors model consumers and resources where the effect of consumers on resources differs from the effect of resources on consumers, and use a statistical-physics method to reduce the large system to simpler random processes. They report that, for logistic resource growth, the onset of instability depends on how reciprocal the interactions are and on the ratio of surviving consumers to resources that are not depleted.
- **Why it matters**: Most classic ecology models assume symmetric (reciprocal) competition, so this work tests how much of the stability picture survives when that assumption is dropped. The text does not show any applications or empirical tests, so its wider relevance to real ecosystems is unclear from this summary alone.
- **Background needed**: - Consumer-resource model: species (consumers) eat shared resources, and their growth and the resources' regrowth are coupled.
- Reciprocity: whether species affect each other equally in both directions; non-reciprocal means they do not.
- Coexistence vs. fluctuation: whether species settle into a steady mix or keep oscillating or changing irregularly.
- Dynamical mean-field theory: a statistical-physics technique that approximates a large, random, interacting system by averaging over its members.
- Linear stability analysis: checking whether small disturbances grow or decay around a steady state.
- Logistic growth, sublinear growth, chemostat: different rules for how resources are replenished (self-limiting regrowth, slower-than-proportional regrowth, or continuous inflow and outflow). · level: research-level

<details><summary>Original abstract</summary>

When does competition for resources lead to stable coexistence, and when does it generate persistent fluctuations? We address this question through a dynamical mean-field theory of the non-reciprocal MacArthur consumer-resource model, in which resource depletion and consumer growth are governed by distinct, correlated interaction matrices. Using a generating functional approach, we derive effective stochastic processes that retain the full retarded feedback between consumers and resources in the thermodynamic limit. For logistic resource growth, a linear perturbation analysis reveals that the onset of collective instability is controlled by the interplay between interaction reciprocity and the ratio of surviving consumers to non-depleted resources. For more general supply mechanisms, including sublinear growth and chemostat dynamics, this threshold is further modulated by a factor quantifying the heterogeneity of individual resource responses. These results connect ecological selection to dynamical stability and clarify how resource renewal shapes coexistence in non-reciprocally interacting communities.

</details>

### [Percolation-based model of the time-dependent elastic properties of porous titanium-bone tissue composites](https://arxiv.org/abs/2612.23028)
*Daria Kyvala* · `physics.bio-ph` · arXiv:2612.23028v1 · relevance 0.05

- **In one sentence**: An effective percolation model is used to describe how the stiffness (Young's modulus) of a porous titanium scaffold changes as bone grows into its pores, testing two competing hypotheses about when the bone network becomes mechanically connected.
- **In plain words**: When a porous metal implant is placed in bone, new bone gradually grows into its holes and stiffens the whole structure over time. This paper builds a simple mathematical model of that process, applied to previously published measurements on titanium scaffolds with 30, 40 and 50% porosity. The authors found that two different assumptions about when the new bone links up and matures can both match the data, but the assumption that the bone connects early fits better with fewer adjustable settings.
- **Why it matters**: Implants that stiffen as bone grows into them are relevant to designing scaffolds that do not stress-shield or loosen over time. The model is a minimal description that does not resolve the spatial biology, so its usefulness for prediction is still an open question that the authors themselves flag as future work.
- **Background needed**: - Percolation: a statistical idea from physics describing when scattered pieces first join into one connected cluster spanning a system (like water finding a path through a sponge).
- Young's modulus: a measure of stiffness, how much a material resists being stretched or compressed.
- Porosity: the fraction of a material's volume that is empty pore space.
- Scaffold: a porous structure that guides new tissue growth; here a titanium metal frame implanted in bone.
- Maturation: the process by which newly formed bone becomes denser and stiffer over time.
- Hypothesis H1 vs H2: H1 says the bone network connects early and stiffens later; H2 says new bone adds little stiffness until it matures and then forms the connected network. · level: research-level

<details><summary>Original abstract</summary>

Changes in the mechanical properties of implanted metallic scaffold into a bone depend not only on the amount and its maturation, but also on ability of the ingrown bone to form a mechanically connected network within the scaffold pores. This work presents an effective percolation model for calculating the time-dependent evolution of the Young's modulus of a titanium-bone biocomposite. The model was applied to previously reported experimental data for titanium scaffolds with porosities of 30, 40 and 50%. Two competing mechanisms were considered by two alternative hypotheses. The first hypothesis assumes that a connected bone network is formed at an early stage and is followed by subsequent tissue maturation. In other words, percolation and the formation of a large connected cluster within the pore space occur earlier than the major maturation of the bone tissue. The second hypothesis assumes that newly formed bone has only a weak mechanical impact before maturation and the main increase in the elastic modulus occurs later, when a percolating cluster is formed by already matured bone tissue. Both hypotheses reproduce the experimental data, although H1 provides a better fit with fewer adjustable parameters, supporting the early-connectivity scenario. The proposed model provides a minimal description of bone filling, connectivity and maturation, relating these processes to the macroscopic stiffness without explicitly resolving the spatial mechanobiology of the scaffold. The results demonstrate how alternative assumptions about bone network formation and maturation can be examined within a common mechanical framework. The model provides a basis for further development towards predictive descriptions of bone growth and scaffold-tissue interaction.

</details>

## Climate, atmosphere and Earth

### [Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives](https://arxiv.org/abs/2612.23292)
*Qingsong Xu, Yao Li, Jonathan L. Bamber et al.* · `cs.CV` · arXiv:2612.23292v1 · relevance 0.06

- **In one sentence**: HazardX is a proposed unified framework that reviews and benchmarks multimodal foundation models for monitoring (extracting current hazard states from Earth observation data) and forecasting (predicting hazard evolution) of floods, landslides, and wildfires.
- **In plain words**: This paper is about using large, general-purpose AI models to watch and predict natural disasters such as floods, landslides, and wildfires. The authors argue that spotting a hazard in satellite and sensor data and predicting how it will spread have been studied separately, and they try to bring both into one framework. They tested 20 methods for monitoring and 11 for forecasting, and found that no single model design or size was best in every case.
- **Why it matters**: Better hazard monitoring and forecasting matters for disaster risk reduction as climate change and population exposure grow. The paper is a broad review plus benchmark, so its practical value depends on how widely the community adopts its datasets and code, which the text does not show.
- **Background needed**: - Earth observation (EO): data collected from satellites and aircraft, such as optical images, radar, and multispectral bands (light wavelengths beyond what the eye sees).
- Monitoring vs. forecasting: monitoring maps what is happening now (e.g., flood extent); forecasting predicts how it will change over time.
- Foundation model: a large AI model trained on broad data that can be reused for many tasks after light adaptation (fine-tuning).
- Multimodal: combining different data types, such as several sensors or weather inputs together with terrain data.
- Benchmark: a standard set of datasets and tests used to compare methods fairly.
- Spatiotemporal: involving both location and time. · level: research-level

<details><summary>Original abstract</summary>

As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extracting observed hazard states from Earth observation (EO) data, whereas forecasting seeks to predict their subsequent spatiotemporal evolution. This fragmentation limits systematic comparison across hazards and modelling paradigms and constrains the development of multimodal foundation models. Here, we introduce HazardX, a unified framework for multimodal foundation models in natural hazard monitoring and forecasting. Specifically, HazardX-Monitoring reviews representative monitoring datasets and methods and organizes heterogeneous spatial, spectral, temporal, and cross-sensor EO information within a common multimodal representation paradigm. HazardX-Forecasting reviews natural hazard forecasting datasets and modelling approaches and establishes a multimodal spatiotemporal formulation that integrates evolving hazard states and dynamic forcings with static environmental attributes. HazardX-Bench independently evaluates monitoring and forecasting capabilities across floods, landslides, and wildfires, benchmarking 20 methods on six monitoring datasets and 11 methods on four forecasting datasets. The results show that no single architecture or model scale is consistently optimal; performance instead depends on hazard characteristics, sensing configuration, temporal context, pretraining domain, and downstream adaptation. These findings motivate HazardX-Agent as a perspective on modular hazard intelligence, in which multimodal foundation models serve as reusable components for integrated monitoring, forecasting, and decision support. The HazardX community is publicly available at https://github.com/HydroPML/HazardX.

</details>

### [Report-source composition and turbulence-intensity shares in the U.S. pilot-report archive, 2001-2025](https://arxiv.org/abs/2612.23257)
*Denys Kolomiiets* · `physics.ao-ph` · arXiv:2612.23257v1 · relevance 0.06

- **In one sentence**: A reanalysis of 2001-2025 U.S. pilot reports (PIREPs) of turbulence at cruise altitude finds that the apparent decline in severe-share is largely driven by changes in report-source mix, window choice and denominator, so the archive alone does not settle whether clear-air turbulence is trending.
- **In plain words**: Pilots file short reports when they feel turbulence, and those reports are a main public record of bumpy air at airliner cruise heights. This paper asks whether that record really shows that turbulence is getting more frequent, as climate models suggest. The authors find that the share of reports rating turbulence as moderate or stronger fell from about 65% in 2001 to about 38% in 2025, but much of that fall comes from changes in who files the reports and how they are submitted, not clearly from the air itself.
- **Why it matters**: Clear-air turbulence is a safety concern for airlines and may respond to a warming climate, so whether the public record can support a trend matters for both aviation planning and climate science. The paper is a cautionary check on data use rather than a new atmospheric finding, and it does not itself show that turbulence is or is not changing.
- **Background needed**: - PIREP (pilot report): a free-text report from a pilot about weather they encountered, including turbulence intensity such as light, moderate or severe.
- MOD+: reports rated moderate or greater.
- Clear-air turbulence: turbulence in cloud-free air at cruise altitude, hard to detect with onboard radar.
- Transport jets at 25,000-45,000 ft: the commercial aircraft class and altitude band used for the main sample.
- Source stream: the route by which a report arrived (airline web form, air traffic control centre tags, or untagged), which can change reporting habits.
- Odds ratio per decade: how much the odds of a moderate-or-greater report change every ten years; 0.64 means odds fall by about a third per decade.
- Change-point detection: statistical search for abrupt shifts in a time series.
- Reanalysis: a gridded atmospheric dataset built by combining models with observations. · level: research-level

<details><summary>Original abstract</summary>

Reanalyses and climate models indicate that clear-air turbulence at cruise altitudes is becoming more frequent. This paper asks which trend statements the public U.S. archive of pilot reports (PIREPs) supports. Its 15,964,131 records for January 2001 to October 2026, from the Iowa Environmental Mesonet, were hashed, decoded with a tested parser and de-duplicated. The primary sample is 1,922,573 turbulence-describing reports from transport jets at 25,000-45,000 ft over the contiguous United States in 2001-2025. Their share of moderate-or-greater (MOD+) reports falls from 64.6% in 2001 to 37.7% in 2025; the odds ratio per decade is 0.64 (nominal 95% interval 0.55-0.84). Tags in the text identify report-source streams: airline submissions through the Aviation Weather Center web form, tags of air route traffic control centers, and untagged reports. Their MOD+ shares differ up to 2.4-fold, and their mix changes. The mix accounts for 98-114% of the fall in 2004-2005, however a source is defined. Over the whole period its share depends on that definition and on the years compared: 10-47% between single years with streams as sources, -12% to 22% with the tag forms of each center pooled. The rest occurs within sources, including center-specific falls among untagged reports. Stream or tag fixed effects steepen the 2001-2025 odds ratio to 0.56 or 0.52, as most reports fall in 2015-2025, when the mix moved toward streams with higher MOD+ shares. A change-point detector calibrated for autocorrelated noise finds four or five breaks, and about four on a simulated smooth decline; a pre-specified shape test rejects the five-step model but not smooth change. Trend estimates from the archive therefore depend on the window, the denominator and the source mix. Reading them as atmospheric change requires source-aware models and calibration against an independent atmospheric record.

</details>

## Cosmology

### [The Fate of the Universe in Quintom Cosmology in Light of DESI DR2](https://arxiv.org/abs/2612.24699)
*Xin Ren, Yi-Fu Cai, Si-Yu Li et al.* · `astro-ph.CO` · arXiv:2612.24699v1 · relevance 0.21

- **In one sentence**: This paper studies how the Universe could end under Quintom dark energy models, comparing parametrized fits to DESI DR2 data with a two-field oscillating Quintom model whose equation of state repeatedly crosses the cosmological-constant boundary.
- **In plain words**: The paper asks what the far future of the expanding Universe might look like if dark energy, the unknown push behind cosmic acceleration, behaves in the way some recent measurements hint. The authors work through the possible futures for several standard dark energy parametrizations and then a more complex two-field model whose dark energy swings back and forth across the cosmological-constant line. They report that the oscillating model can produce alternating phases of expansion and contraction.
- **Why it matters**: Recent DESI DR2 constraints favor a "Quintom-B" type of evolution, and the text says that under the CPL extrapolation this implies a future switch from accelerating to decelerating expansion. This connects a current observational result to long-term cosmic fate, though the conclusions depend on extrapolating fitted models far into the future and on the chosen model, so they should be read as model-dependent possibilities rather than established predictions.
- **Background needed**: - Dark energy: the unknown component thought to drive the accelerating expansion of the Universe.
- Equation of state (EoS): a number w relating dark energy's pressure to its energy density; w = -1 is the cosmological constant (a fixed, unchanging dark energy).
- Quintom: a class of dark energy models where w crosses the -1 line, moving between phenomena that look like "phantom" (w below -1) and ordinary behavior.
- CPL (Chevallier–Polarski–Linder): a common simple formula for how w changes with time, used to fit data and extrapolate.
- DESI DR2: the second data release of the Dark Energy Spectroscopic Instrument, a large galaxy survey mapping cosmic expansion history.
- Accelerated vs. decelerated expansion: whether the expansion speed is increasing or decreasing over time.
- Two-field model: a theory using two interacting fields to produce the dark energy behavior. · level: research-level

<details><summary>Original abstract</summary>

We investigate the future fate of the Universe in Quintom dark energy scenarios. We first summarize the possible future fates of the Universe corresponding to different parametrized dark energy models. In particular, the Dark Energy Spectroscopic Instrument DR2 constraints favoring a Quintom-B evolution suggest a future transition from accelerated to decelerated expansion under the Chevallier--Polarski--Linder (CPL) extrapolation. We then consider a two-field oscillating Quintom model in which the effective dark energy EoS repeatedly crosses the cosmological constant boundary. By relating the model parameters to the observationally constrained CPL parameters, we investigate its future cosmological evolution. The oscillating Quintom scenario exhibits alternating phases of cosmic expansion and contraction, demonstrating that this scenario can produce a richer evolutionary behavior for the Universe.

</details>

### [Cosmic birefringence tomography with radio galaxies II: Constraints on dark energy induced birefringence and its frequency independence](https://arxiv.org/abs/2612.25071)
*Fumihiro Naokawa, Toshiya Namikawa* · `astro-ph.CO` · arXiv:2612.25071v1 · relevance 0.15

- **In one sentence**: Constrains the redshift evolution of dark-energy-induced cosmic birefringence (rotation of light's polarization plane) using radio galaxy polarization cross samples, and tests its frequency dependence against Faraday rotation.
- **In plain words**: This paper asks whether the plane of polarization of light from distant sources gets twisted as it travels through the universe, possibly because of dark energy. Using polarization measurements from radio galaxies, the authors find no clear twist when the ambiguous whole-number offset is set to zero, with a result of -0.3 ± 1.3 degrees that is consistent with zero. Nonzero offsets are rejected, and the twist's frequency dependence is constrained more tightly than before, disfavoring the pattern expected from ordinary Faraday rotation.
- **Why it matters**: If real, dark-energy-driven birefringence would be a rare observable link between dark energy and light, and the frequency test helps separate it from local magnetized-plasma effects. The text reports a tight constraint but the result is consistent with zero, and systematics from calibration of the measured angle are acknowledged, so it is a constraint rather than a detection.
- **Background needed**: - Polarization: the orientation of light's electric field oscillation; birefringence means this orientation rotates as light passes through a medium or spacetime.
- Cosmic birefringence: a hypothesized rotation of polarization over cosmological distances, reported in some cosmic microwave background (CMB) analyses.
- Dark energy: the unexplained component driving the accelerating expansion of the universe.
- Radio galaxies: distant galaxies whose radio emission is polarized, used here as light sources.
- Faraday rotation: polarization rotation caused by magnetized plasma; it depends strongly on frequency (spectral index d = -2), which is the comparison case.
- Spectral index d: describes how the rotation scales with observing frequency.
- n pi ambiguity: polarization angles are only measured modulo 180 degrees, so the true rotation may differ by whole multiples of pi.
- Sigma (σ): standard deviations; a 5σ exclusion is a strong statistical rejection.
- Companion paper: this is part II of a series; part I (Battye, Jackson & Browne, 2026) built the sample. · level: research-level

<details><summary>Original abstract</summary>

We constrain the redshift evolution of cosmic birefringence induced by dark energy using the standard cross samples obtained by Battye, Jackson \& Browne (2026). We conclude that dark-energy-induced birefringence for nonzero integer values of $n$ associated with the $n\pi$ phase ambiguity are rejected. If $n=0$, we obtain $\beta_{\mathrm{CMB}} = -0.3 \pm 1.3~\mathrm{deg}$ that could still include systematics from miscalibration angle. This result is consistent with zero but also includes the values of $\beta_{\mathrm{CMB}}$ reported from CMB observations within $1\sigma$. We further investigate the frequency dependence of the reported cosmic birefringence signal using our dataset, and obtain the most stringent constraint on the spectral index for the late time cosmic birefringence, $d = -0.11^{+0.39}_{-0.33}$, excluding Faraday rotation ($d=-2$) at more than $5\sigma$.

</details>

## Galaxies

### [JADES: How Star Formation Histories Trend with Large-Scale Environment Across 0.1 < z < 14](https://arxiv.org/abs/2612.23227)
*Tristen Shields, Yongda Zhu, Marcia Rieke et al.* · `astro-ph.GA` · arXiv:2612.23227v1 · relevance 0.18

- **In one sentence**: Using simulation-based inference SED fitting on about 105,000 JWST-observed GOODS-S galaxies (0.1 < z < 14), this paper measures how star formation rate, its burstiness, and stellar mass correlate with local galaxy density across cosmic time.
- **In plain words**: Astronomers asked whether a galaxy's surroundings affect how it forms stars, and whether that holds for young galaxies seen by the James Webb Space Telescope. They estimated the star-formation history of about 105,000 galaxies in one well-studied patch of sky, from the early universe to nearby, using a machine-learning style method that infers properties from light in 17 filters. They found that stellar mass rises with density everywhere, and that star formation and burstiness show environment-linked trends that depend on mass and cosmic epoch.
- **Why it matters**: It tests how environment shapes galaxy growth over most of cosmic history, using JWST data at early times where such measurements are scarce. The reported trends are correlations from one field, so they indicate patterns to test further rather than settled causes.
- **Background needed**: - Redshift (z): a measure of how far back in time we see a galaxy; larger z means earlier in the universe.
- Star formation history (SFH): how a galaxy's rate of making new stars changed over time.
- Bursty star formation: short intense bursts of star birth separated by quiet periods.
- SED fitting: inferring a galaxy's properties by matching its light across many colour filters to models.
- Simulation-based inference: training a model on simulated galaxies to estimate real galaxy properties, including uncertainties.
- Environment and kernel density estimation: a local density measure of nearby galaxies, here computed with a smoothing method.
- Quenching: a galaxy shutting down its star formation.
- JWST/NIRCam: the infrared camera on the James Webb Space Telescope; GOODS-S is a deep-survey field. · level: research-level

<details><summary>Original abstract</summary>

Observations from JWST have revealed that high redshift galaxies go through bursts and quiescent periods in their star formation histories (SFHs). It is well-known that observed properties of galaxies are correlated with their environment, with star formation (and possibly bursty star formation) being among them. In this work, we use a simulation-based inference (SBI) approach for SED fitting to infer the SED parameters for ~105,000 galaxies within the GOODS-S field with photometric redshifts $0.1 < z < 14$. We train an SBI model to infer physical galaxy parameters from integrated photometry in 17 JWST/NIRCam filters, with the flexibility to account for missing coverage in different filters. Using the "dense basis" non-parametric SFHs to measure star formation averaged on different timescales, and weighted Gaussian kernel density estimation (KDE) with boundary correction to measure galaxy environment, we explore how star formation and the burstiness of SFHs correlate with environment across redshift and stellar mass. Stellar mass trends positively with environment at all redshifts. We find evidence for environmental quenching at $z < 2$ and $M_\star > 10^8 M_{\odot}$, while specific star formation trends positively with the environment at most stellar masses at $2 < z < 3$. The burstiness of SFHs, defined as the ratio of SFR in the last 10 Myr to the last 100 Myr, trends positively with the environment at low masses ($M_{\star} < 10^{7.5} M_{\odot}$) for redshifts $z < 3$, and at masses $10^7 < M_{\star} < 10^9 M_{\odot}$ for redshifts $z > 3$.

</details>

### [CampFIRE: massive, bound star clusters dominate star formation in simulated high-redshift galaxies](https://arxiv.org/abs/2612.23133)
*Connor A. Painter, Jenna Samuel, Michael Boylan-Kolchin et al.* · `astro-ph.GA` · arXiv:2612.23133v1 · relevance 0.15

- **In one sentence**: A cosmological simulation (CampFIRE-800, FIRE-3 physics) finds that massive, gravitationally bound star clusters at redshift 9 to 20 account for most star formation, with a shallow cluster mass function (slope about -1.23) and a truncation mass near 3 x 10^6 solar masses.
- **In plain words**: This paper uses a computer simulation of the early universe, roughly 13 billion years ago or more, to ask where new stars were born. It tracks 1,488 dense groups of stars called star clusters and finds that most new stars formed inside large, tightly bound clusters rather than spread out across galaxies. The authors also report that these clusters tend to survive for a long time, and that about half of early star formation happened in small dwarf galaxies that behave much like clusters.
- **Why it matters**: If clustered star formation dominates in the early universe, astronomers may need to account for it when interpreting observations of distant galaxies. The link to local globular clusters, which are old and metal-poor, is suggested by the paper as a possible progenitor connection, but the text does not establish it fully.
- **Background needed**: - Redshift (z): a measure of how far back in time we look; higher z means earlier in the universe. z about 9 to 20 corresponds to the first few hundred million years after the Big Bang.
- Star cluster: a group of stars born together from the same gas cloud. A "bound" cluster is held together by its own gravity and can survive for a long time.
- Globular cluster: an old, dense cluster of stars found in galaxy halos today.
- Cosmological simulation: a computer model that evolves gas, stars and dark matter over cosmic time, here using the FIRE-3 set of physics rules for how gas turns into stars and feeds back energy.
- Mass function: how many clusters exist at each mass; a slope describes how quickly the number drops as mass rises.
- Comoving Mpc: a fixed-scale unit of distance in an expanding universe. · level: research-level

<details><summary>Original abstract</summary>

Theoretical expectations and recent observational results point to an increasing contribution of massive, bound clusters to star formation as gas surface densities increase, a condition expected to be common in galaxies at cosmic dawn. We analyze $1488$ bound star clusters with masses of $M_{\rm cl} \gtrsim 4 \times 10^4\,M_\odot$ (corresponding to $\ge 50$ particles) identified at $9 \lesssim z \lesssim 20$ in CampFIRE-800, a cosmological simulation of galaxy formation implementing FIRE-3 physics over a ($5\,{\rm comoving\,Mpc})^3$ volume. Cluster initial masses ($M_{\mathrm{cl}} = 10^4\mathrm{-}10^7\,M_{\odot}$), age spreads ($\sigma_{\mathrm{age}} = 0.2\mathrm{-}5\,\mathrm{Myr}$), and sizes ($R_{\mathrm{cl},50} = 1\mathrm{-}10\,\mathrm{pc}$) are consistent with recent observations of high-$z$ compact single-burst star clusters and expected progenitors of local metal-poor globular clusters. The simulated clusters are long-lived: $79\%$ of identified clusters survive to the simulation end at $z=8.9$ (with a corresponding maximum age of $\sim 350\,\mathrm{Myr}$). Simulation-wide, star formation is dominated by massive, bound clusters: $72\%$ of $z>9$ star formation originates in clusters with $M_{\mathrm{cl}} \ge 4 \times 10^4\,M_{\odot}$ and $48\%$ comes from clusters with $M_{\mathrm{cl}} \ge 10^6\,M_{\odot}$. The global cluster mass function has a shallow slope of $\beta \approx -1.23 \pm 0.04$ and truncation mass of $M_{\mathrm{crit}} \approx 3 \times 10^6\,M_{\odot}$. Intriguingly, $\gtrsim 50\%$ of star formation before $z=11$ occurs in isolated star-cluster-like dwarf galaxies, which have similar physical properties to clusters in other galaxies but occupy their own dark matter halo. These results underscore the importance of understanding clustered star formation in systems with high gas surface densities when interpreting observations of high-redshift galaxies.

</details>

## Exoplanets and planetary science

### [Spatially Resolved Gas Surface Densities in the HD 169142 disc from Pressure-broadened CO Line Wings](https://arxiv.org/abs/2612.24344)
*Tomohiro C. Yoshida, Hideko Nomura, Sean M. Andrews et al.* · `astro-ph.EP` · arXiv:2612.24344v1 · relevance 0.15

- **In one sentence**: Using pressure-broadened CO J=2-1 line wings from concatenated archival ALMA data, the authors constrain the radial gas surface density profile of the 10 Myr-old HD 169142 protoplanetary disc, finding a ring peaking near 64 au and spirals suggesting gravitational self-regulation.
- **In plain words**: This paper looks at the gas around a young star, HD 169142, which is surrounded by a disc of gas and dust where planets can form. Gas is hard to weigh directly, so the authors used the faint, widened wings of a carbon monoxide signal, which spread out depending on how crowded the gas molecules are. They found the gas forms a ring about 64 astronomical units from the star, with a substantial mass, and that the disc is still rich in gas at an age of about 10 million years.</plain>
<parameter name="why">If the reported gas mass holds, it suggests gas can persist in a disc much longer than the first few million years usually assumed, which may extend the window for planet formation. The text gives the gas-mass range but the estimates depend on the pressure-broadening method, so the conclusions should be read as tentative until independently checked.
- **Background needed**: - Protoplanetary disc: a rotating disc of gas and dust around a young star, where planets form.
- Gas surface density: how much gas mass lies per unit area at each distance from the star; it sets how much material is available for planets.
- ALMA: the Atacama Large Millimeter/submillimeter Array, a radio telescope network in Chile that observes molecular emission from discs.
- CO line: light emitted at a specific frequency by carbon monoxide molecules, used as a tracer of gas.
- Pressure broadening: collisions between molecules widen a spectral line; the wider wings depend on the density of molecular hydrogen, which lets the gas amount be estimated.
- Herbig Ae star: a young, intermediate-mass star, about 10 million years old here.
- Gravitational instability: when a disc is massive enough that its own gravity can cause clumping; spirals are one sign of this.
- au (astronomical unit): roughly the Earth–Sun distance; Jupiter masses (M_Jup) measure the gas mass.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Characterizing the physical and chemical structures of protoplanetary discs is fundamental to understanding the processes of planet formation. In particular, the gas surface density is a critical parameter, as it determines the quantitative potential for planet formation and the gas regulates physical and chemical processes within the disc. However, it has been challenging to observationally measure the gas surface densities with conventional methods. We aim to constrain the radial profile of the gas surface density in the nearby protoplanetary disc surrounding the 10 Myr-old Herbig Ae star HD 169142 and discuss its planet formation potential in terms of its gas content. We produced a deep image cube of the CO $J=2-1$ line at 0.15 arcsec resolution by concatenating all available archival Atacama Large Millimeter/submillimeter Array (ALMA) data. Our analysis focuses on the Lorentzian line wings resulting from pressure broadening, which is sensitive to the volume density of molecular hydrogen. We detect radially resolved pressure-broadened line wings and constrain the radial profile of the total gas surface density. The gas surface density shows a ring-like structure and peaks at $r=64$ au with a value of $13-51$ g cm$^{-2}$. The gas ring is colocated with the outer ring of the dust continuum disc. The gas mass within the ring at $r\sim64$ au is substantial and is estimated to be $22-90\ M_{\rm Jup}$. The gas surface density is around the threshold for gravitational instability. We also detect tightly wound spirals in the CO disc, implying that the disc is in a gravitationally self-regulated state. The detection of a significant reservoir of gas in a 10 Myr-old disc is not fully consistent with standard disc evolution scenarios, in which the gas disc is typically assumed to dissipate within the first few Myr. This may also extend the planet formation window beyond previous expectations.

</details>

### [The Search for the Planet Predicted by a Velocity Kink in the HD 97048 Protoplanetary Disk](https://arxiv.org/abs/2612.23150)
*Camryn Mullin, Ruobing Dong, Jarron Leisenring et al.* · `astro-ph.EP` · arXiv:2612.23150v1 · relevance 0.15

- **In one sentence**: JWST/NIRCam coronagraphic imaging (F200W and F444W, using ADI and RDI) tests a kinematically predicted planet in the HD 97048 protoplanetary disk, finding a 5.3σ F200W candidate offset by 34° from the predicted position that is not confirmed as a planet.
- **In plain words**: Young stars are often surrounded by disks of gas and dust where planets may be forming. Researchers had inferred from the way the gas moves in the disk of the star HD 97048 that a planet of roughly 2 to 3 times Jupiter's mass should sit about 0.45 arcseconds from the star. This paper points the James Webb Space Telescope at that spot to look for the planet directly.
- **Why it matters**: Finding a planet directly at a spot predicted from gas motion would be an independent check on a method for locating newborn planets, but this paper reports only a candidate and says it cannot confirm it. It is most useful as a careful test of the method and its limits.
- **Background needed**: - Protoplanetary disk: a disk of gas and dust around a young star, where planets form.
- Kinematic "kink": a local bend in the pattern of gas velocities, which can hint at a planet's gravity.
- Direct imaging: photographing a faint object right next to a bright star, which requires a coronagraph (a mask that blocks starlight).
- ADI and RDI: two ways of subtracting the starlight. ADI uses the telescope's rotation over time; RDI uses images of a reference star.
- Sigma (σ): a measure of how unlikely a signal is to be noise; 5.3σ is a fairly strong signal but can still be a systematic artifact.
- Jupiter mass (M_Jup): the unit for planet mass; AMES-Cond is a standard model that converts brightness to mass for young planets, and the mass estimate depends on its assumptions.
- Arcsecond and position angle: tiny angles on the sky and the direction from the star. · level: research-level

<details><summary>Original abstract</summary>

Localized kinks in protoplanetary disk gas kinematics offer a promising indirect route to discovering newborn planets, yet independent confirmation of these candidates remains elusive. We present the latest targeted direct-imaging test of the kink-planet paradigm using JWST/NIRCam observations of HD 97048, a benchmark system wherein a $2$-$3$$\,M_{\rm Jup}$ planet has been predicted at a projected separation of $0.45^{\prime\prime}$. We perform coronagraphic imaging with the F200W and F444W filters using angular differential imaging (ADI) and reference star differential imaging (RDI). The F200W ADI results reveal a $5.3\sigma$ companion candidate offset by $34^\circ$ in position angle from the predicted planet location, with a clump at the same position in the F200W RDI data, but no corresponding detection in F444W with either method. The F200W flux of $4.5\times10^{-4}$Jy indicates a planet mass of $9.2\,M_{\rm Jup}$ for a 1 Myr planet under AMES-Cond evolutionary models and assuming no local disk extinction. The F444W upper limit is compatible with this photometric interpretation. Residual ADI systematics and structured scattered light from the disk prevent us from confirming the planetary nature of this source. At the outer edge of the scattered-light disk, our F200W data reach a detection limit of $1.7\times10^{-6}$ Jy, corresponding to $0.4\,M_{\rm Jup}$ under the same evolutionary model assumptions. The RDI analysis further resolves the disk rings in total intensity and reveals azimuth-dependent brightness asymmetries that may trace shadows or intrinsic nonaxisymmetric structure.

</details>

## High-energy astrophysics

### [A Crustal-Avalanche Mechanism for Repeating Fast Radio Bursts Lacking Earthquake-Like Productivity](https://arxiv.org/abs/2612.23264)
*Yoshiyuki Inoue, Shotaro Yamasaki, Takahiro Hatano* · `astro-ph.HE` · arXiv:2612.23264v1 · relevance 0.26

- **In one sentence**: Using 17,025 FAST burst entries from four repeating fast radio burst sources, the authors test whether bigger bursts trigger more follow-on bursts (productivity), finding none and matching the data with a dissipative crustal avalanche (Olami-Feder-Christensen-type) model rather than earthquake-like scaling.
- **In plain words**: Fast radio bursts are brief, very bright flashes of radio waves from distant sources, and some of them repeat. This paper asks whether a strong burst makes it more likely that more bursts follow soon after, as a big earthquake tends to have more aftershocks. The authors counted follow-on bursts in a large catalogue and found no clear link between a burst's energy and how many successors it produces.
- **Why it matters**: It suggests that the mechanism behind repeating bursts may differ from the earthquake-style scaling that some have assumed, and that a simple avalanche model can reproduce the observed pattern. The text does not establish what physical object is involved, so the link to a specific source mechanism remains uncertain.
- **Background needed**: - Fast radio bursts (FRBs): millisecond-scale radio flashes from distant galaxies; some repeat.
- FAST: the Five-hundred-meter Aperture Spherical radio Telescope in China, which recorded the bursts.
- Aftershock scaling: for earthquakes, bigger quakes usually produce more aftershocks; the productivity exponent measures this dependence (here near zero, meaning no dependence).
- Forward modelling: simulating a hypothetical process, then applying the same detection limits as the real observations before comparing.
- Olami-Feder-Christensen (OFC) model: a simple, widely studied toy model of avalanches in a stressed, partly energy-losing system, like a slipping crust.
- Clustering: bursts arriving in groups in time rather than evenly spaced.
- Sigma: a measure of how many standard deviations a difference is from zero; 3.8 to 4.8 sigma is a moderately strong statistical claim, not a definitive one. · level: research-level

<details><summary>Original abstract</summary>

Repeating fast radio bursts show aftershock-like timing, but whether larger bursts trigger more successors, as larger earthquakes do, is poorly constrained. Using 17,025 burst entries from four sources observed with FAST, we count successors beyond the sub-second scale of single bursts and find no energy dependence, with a productivity exponent $a_{\mathrm{eff}}=-0.030\pm0.030$. Earthquake-like sequences, forward modeled through a stochastic conversion of quake energy to radio energy and a detection threshold, lie 3.8 sigma - 4.8 sigma above this value, and stay above it over a wide family of conversions. A dissipative crustal avalanche of the Olami-Feder-Christensen class, seen through the same conversion and threshold with parameters fixed without timing data, predicts both $a_{\mathrm{eff}}=-0.027\pm0.035$ and the weak clustering of the bursts.

</details>

### [Impact of crust-core connection procedures on the tidal deformability of neutron stars](https://arxiv.org/abs/2602.11809)
*Junbo Pang, Hong Shen, Jinniu Hu* · `astro-ph.HE` · arXiv:2602.11809v1 · relevance 0.17

- **In one sentence**: This paper compares three ways of joining the crust and core equations of state in neutron stars and finds that the tidal deformability, though not the mass-radius relation, depends noticeably on which joining method is used.
- **In plain words**: Neutron stars are extremely dense stellar remnants, and computer models of them need a rule for describing matter across the boundary between their outer crust and inner core. The authors tried three different ways of handling that boundary and checked how each choice changes the star's size and how easily it is squeezed by its neighbours. Overall sizes and masses barely changed, but the squeezing measure (tidal deformability) shifted by more than 20% for a typical 1.4-solar-mass star under the simplest joining method.
- **Why it matters**: Tidal deformability is what gravitational-wave observations of merging neutron stars are sensitive to, so modelling choices that shift it by over 20% matter when inferring the properties of dense matter from those signals. The text does not show how large this effect is relative to observational uncertainties, so its practical weight is not established here.
- **Background needed**: - Neutron star: a collapsed star about 1.4 times the Sun's mass squeezed into a city-sized sphere.
- Equation of state: a rule relating pressure, density and temperature of matter; it determines how a star is structured.
- Crust and core: the outer solid-like layer and the dense inner region; the equation of state is handled differently in each, creating a discontinuity at their junction.
- Nonunified equation of state: one built from separate models for crust and core, which must be joined.
- Tidal deformability (Λ): a number describing how much a star stretches under the gravity of a companion; it is measured indirectly through gravitational waves.
- Mass-radius relation: how a star's radius changes with its mass, a standard summary of its structure. · level: research-level

<details><summary>Original abstract</summary>

We study the impact of crust-core connection procedures on various neutron-star properties, especially on the tidal deformability. We consider three types of connection procedures to treat the discontinuity in a nonunified equation of state around the crust-core transition: (1) the direct connection procedure, (2) the crossover connection procedure, and (3) the segmented method. Our results indicate that the mass-radius relations of neutron stars are almost unaffected by the details of the connection procedure. However, the tidal deformabilities of neutron stars are sensitive to the crust-core connection procedures. The tidal deformability is closely related to gravitational-wave measurements. For a canonical 1.4$M_\odot$ neutron star, uncertainties in the tidal deformability $\Lambda_{1.4}$ from different connection procedures can exceed 20\%. We find that the direct connection procedure yields significantly larger uncertainties in the tidal deformability, while the segmented method and crossover connection procedure provide relatively stable results.

</details>

## Stars and the Sun

### [EWOCS-X: Interstellar extinction and photometric evidence of CO ice in the direction of the supermassive star cluster Westerlund 1](https://arxiv.org/abs/2612.23291)
*V. Cusimano, M. G. Guarcello, V. Almendros-Abad et al.* · `astro-ph.GA` · arXiv:2612.23291v1 · relevance 0.13

- **In one sentence**: JWST/NIRCam narrowband photometry of the supermassive cluster Westerlund 1 maps its line-of-sight extinction, sorts members into A_V populations via Gaussian mixture models, and reports photometric hints of CO ice absorption in three A_V > 20 mag regions, one linked to a possible cold molecular cloud.</one_liner>
<parameter name="plain">Astronomers studied a very dense cluster of young stars in our galaxy and asked how much dust lies between us and those stars. Using infrared camera images from the James Webb Space Telescope, they measured how much the starlight is dimmed and colored, and built a rough 3D picture of the dust and gas in front of the cluster. They also found hints of frozen carbon monoxide in some dense patches, including one that looks like a dark cloud near the cluster.
- **Why it matters**: Westerlund 1 is one of the most studied massive star clusters in the Milky Way, so knowing how much dust obscures it matters for measuring its basic properties. The possible cold cloud with frozen carbon monoxide could help show how ice and gas are arranged near massive star-forming environments, though the text itself is based on color measurements alone and does not confirm the ice directly.
- **Background needed**: - Extinction: dimming and reddening of starlight by dust along the line of sight; measured as A_V, in magnitudes.
- Westerlund 1: a very massive, young star cluster in the Milky Way's disk, heavily obscured by patchy dust.
- JWST/NIRCam: the James Webb Space Telescope's near-infrared camera; narrowband filters (like F466N) isolate specific wavelengths.
- Color-color diagram: plotting stars by two color indices to separate groups with different dust amounts.
- Gaussian mixture models and Bayesian information criterion: statistical tools for grouping data into clusters and choosing how many groups fit best.
- CO ice: frozen carbon monoxide in cold dust grains, which absorbs light at specific infrared wavelengths.
- EWOCS: the Extended Westerlund 1 and 2 Open Clusters Survey; this paper is the tenth in the series. · level: research-level

<details><summary>Original abstract</summary>

Westerlund 1 is one of the most studied supermassive star clusters in the Milky Way. Because of its location in the Galactic plane, it suffers from high and patchy extinction, which must be characterized to constrain its fundamental parameters. In this paper, the tenth of the Extended Westerlund 1 and 2 Open Clusters Survey (EWOCS) series, we present JWST/NIRCam narrowband observations of Westerlund 1 to characterize the 3D distribution of the interstellar medium along the line of sight. From the [F150W]-[F200W] color of the stellar content we derived an extinction map, and we used the [F444W]-[F466N] color to search for CO ice absorption. Applying Gaussian mixture models and the Bayesian information criterion to the [F277W]-[F444W] vs. [F150W]-[F200W] color-color diagram, we divided the sources into populations with similar $A_V$ and, from their spatial distributions, reconstructed the stratification of the interstellar medium along the line of sight. The medium appears highly inhomogeneous, with a west-to-east extinction gradient across the field. The extinction of Westerlund 1 is $A_V \simeq 10$ mag, with members spanning $A_V \simeq 9$-12 mag. We identify three regions with $A_V > 20$ mag that also show photometric evidence of CO ice absorption. One of them, covered by JWST/MIRI images, coincides with a dark cloud-like structure consistent with being located in the environment of the cluster. This suggests the presence of a cold molecular cloud with an estimated mass of 5-11 $M_\odot$, for which we find photometric evidence consistent with CO ice absorption in the environment of Westerlund 1.

</details>

### [SBM1 mode of the RPW/Solar Orbiter instrument as a pathfinder of solar wind irregularities in the interplanetary space](https://arxiv.org/abs/2612.24896)
*D. L. Chechotkin, O. V. Dudnik, O. V. Yakovlev* · `astro-ph.SR` · arXiv:2612.24896v1 · relevance 0.13

- **In one sentence**: The paper proposes using SBM1 trigger events from the RPW instrument on Solar Orbiter as markers of compression regions and other irregularities in solar wind streams, with examples showing clusters of triggers over up to four hours tracking fine structure in large-scale solar wind parameter variations.
- **In plain words**: Solar wind is a constant stream of charged particles flowing outward from the Sun, and its sudden changes can trigger space weather effects near Earth. This paper asks whether a particular kind of automatic detection event recorded by a radio and plasma wave instrument on the Solar Orbiter spacecraft can flag where those changes, such as compression zones, are located. Using examples, the authors report that several of these events within a window of up to four hours reveal fine-scale structure in the larger changes, so they could indicate where the spacecraft sits inside a compression region.
- **Why it matters**: Compression regions in the solar wind are a known source of disturbances that reach Earth, so a cheap onboard marker for them would be useful for monitoring and forecasting. The text only presents examples, so how general the approach is remains unclear from this summary alone.
- **Background needed**: - Solar wind: a stream of charged particles (plasma) constantly blowing out from the Sun.
- Compression region: a zone where faster and slower solar wind streams meet and the plasma is squeezed and its magnetic field strengthened.
- Space weather: disturbances from the Sun, such as geomagnetic storms, that can affect satellites, power grids and communications.
- Solar Orbiter: an ESA/NASA spacecraft orbiting the Sun to study it at close range.
- RPW (Radio and Plasma Waves): an instrument on Solar Orbiter that measures electric and magnetic waves in the plasma.
- SBM1 trigger event: an automatic event flagged by the RPW instrument's onboard burst-mode detection; the text does not detail its physical cause. · level: research-level

<details><summary>Original abstract</summary>

Discontinuities and irregularities in large-scale solar wind (SW) structures are one of the main sources of disturbances that are transferred from the Sun to the Earth's magnetosphere and cause various space weather phenomena. The paper analyzes the possibility of using SBM1 trigger events of the RPW instrument of the Solar Orbiter space mission as markers of the presence of compression regions and other irregularities in the SW streams. Using examples, it is shown that multiple SBM1 trigger events over an interval of up to four hours show the fine structure of large-scale variations in the SW parameters, and such trigger events can be used as a marker of the spacecraft location in the compression region.

</details>

## Chemical physics

### [A compact physical representation for learning the Kohn-Sham potential](https://arxiv.org/abs/2612.23659)
*Jialin Li, Zechen Tang, Yang Li et al.* · `cond-mat.mtrl-sci` · arXiv:2612.23659v1 · relevance 0.20

- **In one sentence**: The paper proposes a compact, physics-motivated representation of the Kohn-Sham effective potential, based on the resolution-of-identity method, and integrates it into the DeepH deep-learning Hamiltonian framework (as DeepH-RI) for DFT and DFPT electronic-structure prediction.
- **In plain words**: Computer simulations of how electrons behave in materials are slow, and machine-learning shortcuts for them need large amounts of data to work across many different substances. This paper describes a more compact way to encode the key electronic quantity, the Kohn-Sham potential, that the authors say cuts the data size by about a factor of 100 with little loss of accuracy. They combine it with an existing deep-learning method and report accurate predictions on a dataset of tens of thousands of structures covering more than 20 chemical elements.
- **Why it matters**: Faster, transferable electronic-structure models could make large materials screening cheaper, which is relevant to AI-driven materials discovery. The text reports the accuracy on its own benchmark only; how well it performs on other tasks or in real-world materials design is not shown in the text provided.
- **Background needed**: - Density functional theory (DFT): the standard quantum-mechanical method for estimating a material's electronic structure from atomic positions.
- Kohn-Sham potential: the effective potential that electrons feel in DFT; the central object the paper encodes.
- Hamiltonian: the matrix describing electron energies and interactions; predicting it lets you get many properties without a full calculation.
- Density functional perturbation theory (DFPT): a method for how electronic properties respond to small atomic displacements.
- Resolution-of-identity (RI): a mathematical approximation that expresses complicated electron-interaction quantities using a smaller set of basis functions.
- DeepH: an existing deep-learning framework that predicts DFT Hamiltonians.
- Mean absolute error (MAE): the average size of prediction errors; here reported in meV (millielectronvolts), a unit of energy. · level: research-level

<details><summary>Original abstract</summary>

Developing universal materials models is central to AI-driven materials discovery, yet transferable learning of electronic structures across vast chemical and structural spaces remains a major challenge. Here we introduce a compact physical representation of the Kohn-Sham potential based on the resolution-of-identity (RI) method, reducing the data size by two orders of magnitude with negligible loss of accuracy. By integrating this representation with the deep-learning density functional theory Hamiltonian (DeepH) framework, we develop DeepH-RI and demonstrate highly accurate, efficient, and transferable electronic-structure learning for both density functional theory and density functional perturbation theory. Remarkably, DeepH-RI achieves state-of-the-art prediction accuracy on a chemically diverse dataset comprising tens of thousands of structures spanning more than 20 elements, yielding a Hamiltonian mean absolute error of only 0.18 meV. These results highlight the key role of physical representation design in advancing universal materials models.

</details>

### [Kohn-Sham Density Functional Theory on a Grid Is Ordinary Calculus: From Quadrature Weights to Nuclear Forces](https://arxiv.org/abs/2612.24821)
*Shadan Ghassemi Tabrizi* · `physics.chem-ph` · arXiv:2612.24821v1 · relevance 0.18

- **In one sentence**: A tutorial that derives Kohn-Sham density functional theory's working formulas (potential, Kohn-Sham matrix, stationarity conditions, nuclear gradients) directly from what a grid-based program computes, and contrasts exact derivatives of the computed energy with approximate gradients that omit grid-dependence terms.
- **In plain words**: Computer programs that calculate the energy of molecules with density functional theory do not handle the textbook continuous functions directly. They add up values on a finite set of grid points, so the energy is really an ordinary function of a finite list of numbers. The paper works through what follows from that view: how the exchange potential, the matrix equations, and the forces on atomic nuclei come out of differentiating the computed energy, and what goes wrong when some grid-related terms are left out.
- **Why it matters**: Forces on nuclei and the energy-matching equations are what chemists use to run molecular simulations, so errors in these formulas matter in practice. The text suggests that a cheaper, approximate gradient can sometimes come closer to the converged answer on a coarse grid, while also noting it is no longer the true derivative, and that a small neural-network example shows a close fit can hide a sharp kink; the wider relevance beyond this setup is not established in the text.
- **Background needed**: - Density functional theory: a method that finds a molecule's electron density and energy instead of the full wavefunction.
- Kohn-Sham equations: the self-consistent equations used in that method, solved by iteration.
- Quadrature / grid: approximating a continuous integral by a weighted sum over fixed points in space.
- Exchange-correlation energy: the part of the energy that accounts for electron interactions and is approximated by a formula.
- Gradient (nuclear forces): the slope of the energy with respect to atomic positions, which tells a simulation how to move atoms.
- Stationarity: a point where the energy's slope is zero with respect to all variables, the condition behind many variational equations.
- Cusp: a sharp corner in a function where its slope changes abruptly. · level: research-level

<details><summary>Original abstract</summary>

Kohn-Sham density functional theory is taught in the language of functional calculus, but a program sums the exchange-correlation energy over grid points and builds matrices and nuclear gradients from derivatives of the energy density. This tutorial starts from the program. Once basis set and quadrature rule are fixed, the computed energy is an ordinary function of finitely many numbers. The partial derivative of the local exchange energy with respect to the density at a grid point, divided by the quadrature weight, is the exchange potential. Derivatives of the computed energy give the Kohn-Sham matrix without second derivatives of the density, the Kohn-Sham equations as stationarity conditions, and nuclear gradients that include the moving grid points and changing weights. On a coarse grid, omitting these terms can bring a gradient closer to the converged value, although it is no longer the derivative of the computed energy: differences of energies on one grid test the implementation, refining the grid tests the grid. A small neural network shows how stationarity simplifies parameter derivatives and how a close fit can hide a cusp.

</details>

## Materials science

### [Rethinking the amplified spontaneous emission threshold in semiconductor thin films](https://arxiv.org/abs/2612.24453)
*Georg Merklin, Enzo Jean-Woldemar, Isabelle Hantonne et al.* · `physics.optics` · arXiv:2612.24453v1 · relevance 0.11

- **In one sentence**: The paper argues that measured amplified spontaneous emission (ASE) thresholds in optically pumped organic, perovskite and quantum-dot thin films are measurement-dependent pseudo-thresholds, and proposes analytical conversion of them into an intrinsic waveguide-transparency threshold, supported by experiments on organic semiconductors and numerical modeling.
- **In plain words**: Researchers developing materials for future lasers often measure a "threshold": the pump-light level at which a thin film starts emitting strongly amplified light. This paper says that the number obtained this way depends on how the measurement is set up, so it is not a fixed property of the material. The authors combine experiments on organic semiconductors with computer simulations, and report that the measured onset can overstate the true value by more than tenfold.
- **Why it matters**: Lasing thresholds are a common yardstick for judging new light-emitting materials, so a more rigorous definition could make comparisons between labs more reliable. The text does not show how widely the proposed corrections have been adopted, so their practical impact remains to be seen.
- **Background needed**: - Amplified spontaneous emission (ASE): light emitted by a material that is strongly boosted as it travels along a strip, a precursor to laser action.
- Threshold: the pump-energy level at which this boosted emission begins; often used to rank materials.
- Waveguide: a thin layer that confines light and guides it along its length; "loss" means light is absorbed or scattered as it travels.
- Transparency threshold: the pump level at which the material neither absorbs nor amplifies net light, a more intrinsic quantity.
- Stripe: a narrow band of the film that is excited by the pump light; its length and width affect the measurement.
- Pump pulse: the short burst of light used to excite the material. · level: research-level

<details><summary>Original abstract</summary>

In the race towards electrically driven lasers based on organic semiconductors, hybrid perovskites, or colloidal quantum dots, the Amplified Spontaneous Emission (ASE) threshold is widely used to evaluate the lasing potential and guide material development. However, the lack of a rigorous physical definition limits its reliability as a quantitative figure of merit and may lead to erroneous measurements. Here we combine experiments on organic semiconductors with predictive numerical modeling to establish a framework for defining and determining ASE thresholds in optically pumped thin films excited by a narrow stripe. We show that the experimental ASE onset is a measurement-dependent pseudo-threshold rather than an intrinsic material property and can exceed the true value by more than one order of magnitude. While we identify waveguide transparency as the natural ASE threshold, pseudo-thresholds are governed by the product of stripe length and passive waveguide loss coefficient, while the stripe width only has a minor influence. The pump pulse duration affects transparency in a predictable manner. Finally, we show that measured thresholds can be converted into an intrinsic transparency threshold by simple analytical expressions, enabling ASE thresholds to become a robust metric for benchmarking emerging lasing materials.

</details>

### [Enhancement of exchange interactions and spin-driven polarization at iodine vacancies in monolayer NiI$_2$](https://arxiv.org/abs/2612.24955)
*Ali Ghojavand, Eric Bousquet, Cem Sevik et al.* · `cond-mat.mtrl-sci` · arXiv:2612.24955v1 · relevance 0.09

- **In one sentence**: First-principles and extended spin-Hamiltonian calculations show that iodine vacancies in monolayer NiI2 enhance nearest-neighbour exchange about fifteenfold, switch on Dzyaloshinskii–Moriya interactions, and increase spin-induced polarization, with the net polarization rising 44% when vacancy concentration goes from 0.15% to 1.4%.
- **In plain words**: Some materials can become electrically polarized because their magnetic spins are arranged in a particular pattern. In these materials the effect is usually weak, which limits their use. This paper studies a single-layer form of nickel iodide and finds that missing iodine atoms, which occur naturally, can strengthen the magnetic coupling and boost the electrical polarization.
- **Why it matters**: The work suggests that deliberately controlling defect density could be a way to tune two-dimensional multiferroics, materials that link magnetism and electricity. The results come from calculations and a model, so how well they carry over to real samples is not established by the text.
- **Background needed**: - Multiferroic: a material with two or more coupled ordered states, here magnetic order and electric polarization.
- Type-II multiferroic: polarization is produced by a specific magnetic spin pattern, not just by the crystal structure.
- Monolayer: a material one atomic layer thick, treated as a two-dimensional system.
- Exchange interaction: the energetic coupling that makes neighbouring magnetic spins align or anti-align; its strength sets magnetic ordering.
- Dzyaloshinskii–Moriya interaction: a spin coupling that favours tilted spin arrangements and is allowed only when the crystal lacks certain symmetries.
- Vacancy: a missing atom in the crystal lattice; a native vacancy forms during growth without deliberate doping.
- e_g states: a set of electron orbitals on the nickel atom that sit near the energy gap and influence magnetic coupling.
- First-principles calculation: a simulation built from quantum mechanics without fitted experimental parameters. · level: research-level

<details><summary>Original abstract</summary>

Type-II multiferroics, in which ferroelectricity is driven by spin order, offer intrinsically strong magnetoelectric coupling but suffer from a weak electric polarization. Using monolayer NiI$_2$ as a model system, we show that native iodine vacancies can overcome this limitation. Combining first-principles calculations with an extended spin Hamiltonian, we find that an iodine vacancy pulls Ni $e_g$ states into the band gap, boosting the neighboring exchange fifteenfold and switching on Dzyaloshinskii--Moriya interactions forbidden in the pristine lattice. This local reconstruction triples the spin-induced polarization at the vacancy. Remarkably, this atomic-scale amplification persists at the macroscopic scale, where raising the vacancy concentration from 0.15\% to 1.4\% enhances the net polarization by 44\%, establishing the vacancy density as a control parameter for engineering 2D multiferroics.

</details>

## Soft matter and polymers

### [Symmetry breaking and directed motion of vesicle-based modular microswimmers](https://arxiv.org/abs/2612.24461)
*Niklas Glatthorn, Selcan Karaz, Robin Bebon et al.* · `cond-mat.soft` · arXiv:2612.24461v1 · relevance 0.11

- **In one sentence**: A schematic model shows that a giant unilamellar vesicle (GUV) paired with passive microparticles under an electric field can self-propel, with the motion attributed to non-reciprocal hydrodynamic forces from asymmetric planar electrohydrodynamic flows around the composite.
- **In plain words**: Researchers are looking at tiny soft bubbles (cell-like shells made of a fat membrane) that, when hit by an electric field and paired with small particles, can form a swimmer that moves on its own. Recent experiments showed this pairing happens, but nobody had a clear physical explanation for why the assembly moves in a particular direction. This paper builds a simplified model of the flows and contacts involved and reports that self-propulsion can arise from uneven fluid flows around the combined structure.
- **Why it matters**: Autonomous motion of deformable, cell-like microrobots is hard to achieve, so a physical account of how such swimmers start moving may help in designing them. The abstract frames the result around non-reciprocal interactions, a general idea in active matter, but the text given is only an abstract, so its wider reach beyond this model is unclear.
- **Background needed**: - Giant unilamellar vesicles (GUVs): cell-sized spherical bubbles with a single fatty membrane, used as simple models of cells.
- Electrohydrodynamic flows: fluid motion induced when an electric field acts on charges in a liquid near surfaces.
- Modular microswimmer: a swimmer assembled from separate parts (here a vesicle plus particles) rather than a single object.
- Steric interaction: the push-back effect when two solid objects cannot overlap.
- Non-reciprocal interaction: a force where A pushes B differently from how B pushes A, which can produce net movement.
- Symmetry breaking: a shift from a balanced, symmetric arrangement to one with a preferred direction. · level: research-level

<details><summary>Original abstract</summary>

Giant unilamellar vesicles (GUVs) constitute a promising platform for microrobotic applications, yet achieving autonomous motility of these highly deformable compartments remains challenging. Recent experiments [Adv. Mater. 38, e12036 (2026)] demonstrate that under applied electric fields, GUVs and passive microparticles can self-assemble into self-propelling modular microswimmers. Nevertheless, the physical mechanisms driving this emergent directed motion remain theoretically elusive. Here, we study a schematic model combining planar electrohydrodynamic flows with direct steric interactions to model these GUV--microparticle assemblies. We demonstrate that self-propulsion can emerge through non-reciprocal hydrodynamic forces arising from asymmetric field-induced flows around the composite structure. Our results offer a framework for exploiting non-reciprocal interactions in soft active matter and informing the design of reconfigurable, cell-like microrobots.

</details>

### [Topology-Aware Neural Graph Operator (TANGO): Learning the topology-mechanics map of disordered polymer networks](https://arxiv.org/abs/2612.23253)
*Arman Moussavi, Ahmet Burak Yildirim, Sinan Keten* · `cond-mat.soft` · arXiv:2612.23253v1 · relevance 0.09

- **In one sentence**: TANGO is a graph-based neural operator that takes the undeformed connectivity of an end-linked polymer network plus a strain value and predicts the resulting stress, trained on coarse-grained mechanical simulations and used for screening and inverse design of network topologies.
- **In plain words**: Rubber-like plastics are made of long molecular chains tied together at junction points, and how those ties are arranged largely decides how the material stretches and breaks. Detailed computer simulations of this arrangement are accurate but too slow to try many designs. The authors built a machine-learning model that reads the network's connection map and a stretch level, then predicts the stress the material would show, including stiffening and fracture, in one quick step.
- **Why it matters**: The reported speed-up (over seven orders of magnitude relative to simulation, across 20,000 topologies) would matter if it holds for design work, since it lets designers search structures that simulation alone could not cover. The text reports the model can also flag when a new structure is unlike its training data, but its accuracy on real materials is not shown in this abstract, so the practical reach is uncertain.
- **Background needed**: - Polymer network: many long chains joined at crosslinks, like a molecular net; its shape of connections is its "topology."
- Crosslink vs. entanglement: permanent chemical ties versus chains that get tangled and act like temporary ties.
- Stress-strain curve: how force per area builds up as the material is stretched; shows elasticity, strain hardening (stiffening under stretch), and fracture.
- Coarse-grained simulation: a simplified molecular model that trades fine detail for speed.
- Graph neural network: a model that learns from nodes and connections, suited to network-shaped data.
- Neural operator: a model that maps one function (here, a structure plus strain) to another (stress response).
- Predictive uncertainty: the model's own estimate of how confident it is in a prediction.
- Inverse design: searching for a structure that produces a desired response, rather than predicting the response of a given structure. · level: research-level

<details><summary>Original abstract</summary>

The disordered molecular connectivity of crosslinks and entanglements governs polymer network mechanics, making their topology-to-constitutive-response relationship difficult to model and exploit for design. Molecular simulation can resolve this relationship but remains costly for design-scale exploration. Machine-learning models typically compress network structure into averaged variables or predict individual properties. We introduce TANGO, a topology-aware neural graph operator that learns from coarse-grained end-linked polymer mechanical deformation simulations to map an undeformed topology, conditioned on strain, to its stress response. TANGO captures elasticity, strain hardening, and fracture in a single forward pass with predictive uncertainty. Its learned representation organizes networks by constraint density and connectivity, revealing when structural novelty limits reliability. TANGO evaluates 20,000 topologies at over seven orders of magnitude lower cost than simulation. Most importantly, TANGO enables inverse design from mechanics to molecular structure, identifying networks whose independently simulated responses reproduce target curves.

</details>

## AI for chemistry and materials

### [Local path spectral learning for protein-ligand binding affinity prediction](https://arxiv.org/abs/2612.24693)
*Hongsong Feng, Jian Liu* · `q-bio.BM` · arXiv:2612.24693v1 · relevance 0.33

- **In one sentence**: The paper introduces persistent local path Laplacian (PLPL) descriptors, built from directed molecular graphs at multiple distance thresholds, and feeds them to machine learning models to predict protein-ligand binding affinity on six benchmark datasets.
- **In plain words**: Drug discovery often needs to know how tightly a small molecule (a ligand) will stick to a target protein. This paper proposes a new mathematical way to describe the contact between a protein and a ligand, based on the local connection patterns in their structure at several distance cutoffs. The authors report that combining these descriptions with machine learning gives prediction accuracy that is competitive with or better than existing methods on six public benchmark datasets.
- **Why it matters**: Better ways to predict binding strength could make computer screening of drug candidates somewhat more reliable, which matters for cutting early-stage costs. The text reports benchmark comparisons only; it does not show how the gains would carry over to real drug projects, so the practical value is still unclear.
- **Background needed**: - Binding affinity: how strongly a drug-like molecule (ligand) binds a protein, often measured as a dissociation constant or similar value.
- Protein-ligand complex: a 3D structure of a protein with a small molecule bound to it, as in the PDBbind database.
- Molecular graph: a molecule drawn as nodes (atoms) and edges (bonds or nearby contacts); "directed" means edges have a direction.
- Graph/path complex and Laplacian: mathematical objects that capture connections among points; the Laplacian's spectrum (its set of characteristic numbers) summarizes shape and connectivity.
- Persistent (multiscale) analysis: tracking structure as a distance cutoff grows, so features at different scales are captured.
- Benchmarks: standard datasets (PDBbind versions, LBA30/LBA60, CSAR-NRC-HiQ) used to compare methods fairly. · level: research-level
- Matched keywords: molecular, drug discovery, protein

<details><summary>Original abstract</summary>

Developing informative molecular representations of protein--ligand interactions is essential for accurate binding affinity prediction and remains a challenging problem in structure-based drug discovery. In this work, we develop a mathematical framework, termed the persistent local path Laplacian (PLPL), that constructs local path complexes from directed molecular graphs across multiple distance thresholds, allowing localized and directional structural relationships to be characterized through spectral information. The resulting multiscale descriptors encode structural and chemical characteristics of protein--ligand interactions and are integrated with machine learning algorithms for binding affinity prediction. We systematically evaluate PLPL on six benchmark datasets, including PDBbind-v2007, PDBbind-v2013, PDBbind-v2016, LBA30, LBA60, and CSAR-NRC-HiQ, where it achieves strong predictive performance that is competitive with or superior to existing approaches, demonstrating the effectiveness of local path spectral representations for protein--ligand binding affinity prediction and highlighting their potential for broader applications in structure-based molecular learning.

</details>

### [FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces](https://arxiv.org/abs/2612.23832)
*Taiping Hu, Runze Liu, Li Fu et al.* · `cond-mat.mtrl-sci` · arXiv:2612.23832v1 · relevance 0.26

- **In one sentence**: FACTO-ACKS2 is a machine learning interatomic potential that adds a self-consistent, charge-density-informed long-range electrostatics module (ACKS2) to a local equivariant model, targeting reactive battery solid-electrolyte interfaces with Li, lithiated graphite, and lithiated silicon anodes.
- **In plain words**: Batteries work through chemical reactions at the boundary between the electrode and the liquid electrolyte, and simulating those boundaries accurately on a computer is hard. This paper presents a machine learning model that is trained to reproduce the electric charge distribution, energies, and forces from quantum calculations, so it can track how charge moves across the interface. The authors built a training set of more than 124,000 interface configurations covering several electrodes, lithium salts, solvents and additives.
- **Why it matters**: Simulating electrode-electrolyte interfaces at quantum-level accuracy but over longer times and larger systems would help research on battery formation chemistry. The abstract reports good accuracy and generalization to unseen molecules, but the text alone does not show how it compares with existing methods in practice, so its real-world impact is not yet established.
- **Background needed**: - Interatomic potential: a fast learned formula that stands in for expensive quantum calculations of atomic energies and forces.
- Solid-electrolyte interphase (SEI): a thin layer that forms on battery electrodes from electrolyte breakdown; it controls battery life and safety.
- Charge equilibration: the idea that charge shifts between atoms until the electrostatic state is self-consistent, which matters when charge moves during reactions.
- Equivariant model: a neural network whose predictions rotate consistently with the molecule, a standard design for atomic systems.
- Density functional theory (DFT): the standard quantum-mechanical method used to generate training labels.
- Reciprocal-space charge density: the electron charge distribution expressed in Fourier (wave) terms, used here as a training target. · level: research-level
- Matched keywords: interatomic potential

<details><summary>Original abstract</summary>

Machine learning interatomic potentials (MLIPs) have substantially advanced atomistic simulations of bulk materials, yet their application to lithium-ion battery solid-electrolyte interfaces (SEIs) remains challenging. Electrochemical reactions involve charge transfer, interfacial polarization, and variable ionic charge states, thus demanding an explicitly long-range electrostatic interaction formulation, whereas existing electrostatic MLIPs rely either on arbitrary partial-charge partitioning or on latent charges without self-consistent charge equilibration. Here we introduce FACTO-ACKS2, a charge-density-informed framework that couples a local equivariant FACTO model with our proposed core-valence Atom-Condensed Kohn-Sham DFT Approximated to Second Order (ACKS2) nonlocal self-consistent electrostatic module. The framework is trained end-to-end against smeared reciprocal-space charge densities together with total energies and atomic forces, without requiring partition-derived atomic charge labels. We further construct a dataset containing more than 124 thousand interfacial configurations for metallic Li, lithiated graphite, and lithiated silicon anodes, paired with electrolyte formulations covering 3 common lithium salts, 20 primary electrolyte solvents, and 20 additives. Extensive evaluations demonstrate that FACTO-ACKS2 not only achieves high accuracy within explored formulation spaces, but also generalizes robustly across long-timescale reactive trajectories, large-size interfacial systems, and even solvent and additive molecules unseen in our training set. Overall, by integrating reciprocal-space charge density, energy, and force supervision, FACTO-ACKS2 enables predictive, first-principles-accurate simulations of complex electrochemical interfaces while maintaining explicit electronic fidelity.

</details>

## Biochemistry

### [Chain Length-Dependent Atypical Kinetics in the CYP4F-Catalyzed ω-Oxidation of Benzalkonium Chlorides](https://www.biorxiv.org/content/10.64898/2026.12.12.773620v1)
*Zhu, L.; Seguin, R. P.; Lang, D. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.12.773620 v1 · relevance 0.07

- **In one sentence**: Kinetic study of how liver cytochrome P450 enzymes (CYP4F2 and CYP4F11) oxidize C12, C14 and C16 benzalkonium chlorides, showing atypical high-concentration slowdown that human serum albumin relieves and that BACs non-competitively inhibit CYP1A2 and CYP3A4.
- **In plain words**: Benzalkonium chlorides are common disinfectant chemicals that people are routinely exposed to, and the body clears them largely through liver enzymes. This study measured how fast those enzymes break down three versions of the chemical that differ in chain length, using liver samples and purified enzymes. The researchers found that at high concentrations the breakdown slowed in an unusual way, that adding serum albumin (a blood protein) removed this slowdown, and that the chemicals also interfere with other liver enzymes.
- **Why it matters**: Predicting how long these widely used antimicrobials stay in the body depends on understanding their breakdown, and the text suggests that blood protein binding could change those predictions. The text does not establish any health or regulatory consequence, and the authors say the inhibition mechanism remains unclear.
- **Background needed**: - Benzalkonium chlorides (BACs): quaternary ammonium disinfectants found in many everyday products.
- Cytochrome P450 (CYP) enzymes: liver proteins that chemically modify drugs and chemicals so the body can clear them; CYP4F2 and CYP4F11 add oxygen at the chain end (omega-oxidation).
- Human liver microsomes (HLM): prepared liver membrane fractions containing these enzymes, used as a lab model.
- Michaelis-Menten kinetics: the standard model where reaction speed rises with substrate and levels off; "substrate inhibition" means speed falls at high concentrations.
- Non-competitive inhibition: a blocker that binds somewhere other than the active site and slows the enzyme regardless of substrate amount.
- Human serum albumin (HSA): the most abundant blood protein, which can bind chemicals and change how much is free to react.
- Intrinsic clearance: a measure of how efficiently an enzyme removes a compound when substrate is low. · level: research-level

<details><summary>Original abstract</summary>

Benzalkonium chlorides (BACs) are widely used antimicrobials with everyday human exposure. While it is established that BACs are cleared by cytochrome P450 (CYP)-mediated {omega}-/({omega}-1)-hydroxylation, the kinetics of their metabolism by CYPs remain poorly characterized. This study investigated the metabolism of C12, C14, and C16 alkyl chain-length BACs utilizing human liver microsomes (HLM) and recombinant CYP (rCYP) enzymes rCYP4F2 and rCYP4F11, in the presence and absence of human serum albumin (HSA). We demonstrate that BACs exhibit decreased reaction velocity at high substrate concentrations in both HLM and rCYP systems that mimic atypical substrate inhibition kinetics yet appear kinetically distinct. Interestingly, adding HSA to the incubations mitigated this inhibition and restored classical Michaelis-Menten kinetics. We found that rCYP4F11 is the higher-efficiency enzyme for metabolizing shorter-chain BACs, whereas rCYP4F2 plays a more important role in metabolizing longer-chain BACs. While rCYP4F11 exhibited higher in vitro intrinsic clearance for all three BACs, physiological protein abundance suggests that CYP4F2 and CYP4F11 isoforms cooperatively metabolize the longer-chain substrates (C14, C16). Finally, we explored the mechanism by which BACs produce kinetic plots that resemble, yet are distinct from, substrate inhibition kinetics. We demonstrate that BACs inhibit non-BAC-metabolizing CYP1A2 and 3A4 through a non-competitive mechanism. Such non-competitive inhibition could explain apparent substrate inhibition kinetics and may reflect a broader ability of BACs to interfere with CYP catalysis, although the mechanism remains to be elucidated. Together, these findings reveal a complex, non-classical inhibitory mechanism and highlight the importance of physiological protein in predicting BAC clearance.

</details>

### [Structural basis of R-loop mediated cGAS-STING immune surveillance](https://www.biorxiv.org/content/10.64898/2026.12.12.773604v1)
*Liu, X.; Joseph, J.-A.; Furney, A. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.12.773604 v1 · relevance 0.07

- **In one sentence**: Crystal or cryo-structure of the enzyme cGAS bound to a DNA-RNA hybrid, mapping four binding sites and showing how hybrid binding activates cGAS differently from double-stranded DNA.
- **In plain words**: The immune system uses a sensor called cGAS to detect stray genetic material, which can signal danger such as infection or cell damage. This paper looks at a specific kind of stray molecule, a hybrid made of one DNA strand paired with one RNA strand, which can build up when R-loops (DNA-RNA structures that form during gene activity) are mishandled. The authors determined the three-dimensional structure of cGAS holding such a hybrid and report which parts of the sensor grip it.
- **Why it matters**: The work suggests cGAS can tell a DNA-RNA hybrid apart from ordinary double-stranded DNA, and that some tumor-associated mutations weaken this response. Because the text reports only structures and in vitro and cell experiments, its relevance to disease or therapy is not established from this summary alone.
- **Background needed**: - cGAS is an enzyme that senses foreign or misplaced DNA and triggers an immune alarm through the STING pathway.
- dsDNA means ordinary double-stranded DNA, the classic trigger for cGAS.
- A DNA-RNA hybrid is a double helix with one DNA strand and one RNA strand; it can arise from R-loops, which are structures that form when RNA pairs back onto DNA during transcription.
- A-form and B-form are the two common helix shapes; B-form is typical of DNA, A-form is typical of RNA and hybrids. Their different shapes affect how a protein can bind them.
- Structure-guided mutations means changing specific amino acids, chosen from the 3D structure, to test which contacts matter.
- In vitro means in a test tube; in cellulo means in living cells. · level: research-level

<details><summary>Original abstract</summary>

The cGAS-STING-dependent immune response is activated by dsDNA or DNA-RNA hybrids, with the latter produced by R-loop dysregulation. To understand how heteroduplexes stimulate cGAS, we determined its structure bound to a DNA-RNA hybrid revealing that four distinct sites on cGAS engage hybrids for activation. Three of these sites overlap with the dsDNA-binding interface but are non-identical, with residues contacting either dsDNA or heteroduplexes or both. The fourth site is uniquely required for DNA-RNA hybrid sensing with tumor-associated mutations reducing cGAS stimulation, thus increased multivalent interactions expands cGAS specificity. cGAS binds the heteroduplex in the A-form geometry with a distinct trajectory relative to B-form dsDNA to avoid steric exclusion. DNA-RNA hybrid recognition induces conformational changes in cGAS enzymatic core distinct from those triggered by dsDNA binding, driving different stimulatory inputs. Structure-guided substitutions selectively abolished cGAS activation by DNA-RNA hybrids in vitro and in cellulo. Such separation between cGAS dual functionality highlights a strategy broadly applicable to promiscuous nucleic acid binders.

</details>

## Pharmacology and drug discovery

### [Intratumoral microdialysis sampling of abemaciclib in young adults with high-grade glioma](https://www.biorxiv.org/content/10.64898/2026.12.12.773561v1)
*Fagan, M.; Derise, J.; Heiss, J. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.12.773561 v1 · relevance 0.04

- **In one sentence**: A small first-in-patient study measuring how much of the CDK4/6 inhibitor abemaciclib reaches brain tumor tissue and fluid in young adults with high-grade gliomas, using intratumoral microdialysis sampling.
- **In plain words**: Brain tumors called gliomas are hard to treat partly because many drugs struggle to get past the blood-brain barrier and into the tumor. This study asked how much of the cancer drug abemaciclib actually reached the tumors of four young adults with high-grade gliomas, some involving the midline of the brain. Researchers took samples of blood, tumor tissue and fluid collected by a tiny probe placed in the tumor, and measured the drug in each.
- **Why it matters**: Knowing how much of a drug gets into a tumor is a basic step before judging whether it could help, and the paper reports that the sampling method was safe and feasible in these patients. The results are from only four people, so they show what is possible to measure rather than whether the drug works.
- **Background needed**: - Gliomas: tumors arising from glial (supporting) cells in the brain; high-grade ones grow fast and are hard to treat.
- Diffuse midline glioma: a particularly aggressive glioma in the central brain structures, mostly seen in children and young people.
- CDK4/6 inhibitor: a drug class that slows cell division by blocking two enzymes that drive the cell cycle; abemaciclib is an FDA-approved example.
- Blood-brain barrier: a protective lining of brain blood vessels that limits which molecules enter brain tissue.
- Microdialysis: a thin probe placed in tissue that collects small molecules from the surrounding fluid, allowing drug levels to be sampled over time.
- Unbound drug: the fraction not stuck to proteins, which is the part able to act on cells; Kp,uu is the ratio of unbound drug in brain to unbound drug in blood.
- LC-MS/MS: a laboratory method for identifying and measuring specific molecules precisely.
- nM (nanomolar): a very small concentration unit.
- Temozolomide: a standard chemotherapy drug for gliomas, used here in combination. · level: research-level

<details><summary>Original abstract</summary>

Background. Abemaciclib is an FDA-approved cyclin-dependent kinase 4/6 inhibitor that impairs tumor growth, including malignant gliomas. The aim of this study was to evaluate tumor abemaciclib concentrations in adult-type diffuse gliomas and pediatric-type diffuse high-grade gliomas and link these findings to opportunities of future use. Methods. Patients with progressive gliomas, including diffuse midline glioma (DMGs) were deemed eligible for participation. After 4.5 days of abemaciclib, patients underwent surgical resection or biopsy then microdialysis catheter placement. Abemaciclib levels in plasma, brain tissue and dialysate were measured by LC-MS/MS. Findings of intratumoral abemaciclib concentrations >10 nM warranted abemaciclib (daily) restart with temozolomide (daily x 5 days) in 28-day cycles. Results. Between October 2022 and January 2026, four patients, mean age 27 years (range 22-35), were enrolled in the study; including two with disease involving the midline. Grade 3 lymphopenia and anemia were noted. No patients experienced drug or surgery attributed > grade 3 adverse events. The brain tissue total and unbound concentrations ranged between 286.0-3387.8 and 10.6-38.3 nM, respectively; with a unbound drug brain-to-plasma partition ratio (Kp,uu) range of 1.17-4.96. We also found that brain dialysate AUCs ranged from 347.29-866.0 hr*nM, resulting in Kp,uu ranges of 0.25-1.61. Three participants met criteria for maintenance abemaciclib/temozolomide. The average duration of maintenance therapy was 5 cycles (range 3-7 cycles). Conclusion. Intratumoral microdialysis sampling of gliomas was safe and feasible. Abemaciclib penetrated both cortical and midline regions. Future diffuse midline glioma studies would benefit from intratumoral pharmacology sampling, to better understand treatment disease response.

</details>

## Computational and systems biology

### [An Evolutionary Algorithm for the Discovery and Refinement of Gene Regulatory Networks](https://www.biorxiv.org/content/10.64898/2026.12.13.773678v1)
*Sauro, H. M.; Singh, K.* · `systems biology` · bioRxiv doi:10.64898/2026.12.13.773678 v1 · relevance 0.23

- **In one sentence**: A two-stage evolutionary algorithm that generates gene regulatory network models from protein time-series data, using logic-gate rate laws in the search and a size-penalized refinement stage, evaluated on oscillator targets.
- **In plain words**: Cells switch genes on and off in patterns, and scientists want to work out the wiring diagram behind those patterns from measurements taken over time. This paper describes a computer method that starts with random candidate wiring diagrams and gradually improves them until they reproduce a measured protein level over time. It then trims the best ones to make them simpler while keeping them matching the target behavior.
- **Why it matters**: Inferring regulatory wiring from time-course data is a standing priority in systems biology, so a method that produces compact, diverse candidate networks could be useful to modelers. The text reports only test results on oscillator targets, so how well it works on real experimental data is not shown here.
- **Background needed**: - Gene regulatory network (GRN): a map of which genes switch other genes up or down.
- Time-series expression data: measurements of gene or protein levels at several time points.
- Evolutionary algorithm: a search method that mimics selection, keeping and mutating the best candidates over generations.
- Kinetic parameters and rate laws: numbers and equations describing how fast regulation and production happen.
- Logic gates (AND, OR, NOR, etc.): simple on/off rules describing how several regulators combine to control a gene.
- Oscillator: a system whose levels rise and fall repeatedly over time, like a biological clock.
- Jacobian analysis: a mathematical check of whether a model's oscillations are stable and self-sustaining.
- Fitness function penalty: a scoring rule that lowers the score of larger networks, favoring simpler ones. · level: research-level

<details><summary>Original abstract</summary>

Gene regulatory networks (GRNs) are capable of illustrating the specific regulatory interactions between genes, which help showcase how certain genes work together to output specific functions in differentiated cells. Being able to produce such gene regulatory networks, based on time-series expression data, therefore remains a priority in systems biology. To address this, we developed a two-stage evolutionary algorithm. First, the algorithm produces random GRNs and searches through kinetic parameters and logic gate-based rate laws to evolve towards a given protein concentration time series. The second stage then refines successful networks separately, chosen to allow for a diverse set of successful GRNs. It does so by penalizing the fitness function in terms of network size. We tested seven sets of logic gates - single-gated activation, single-gated inhibition, OR, AND, NOR, NAND, XOR, and EQ - on an oscillator objective function. Single-input rate laws showed a 58.5% rate of making successful oscillators, compared to 20.5% when using all logic gates. For the refinement algorithm, the median edge count decreased by 33.3% when compared to the original network (n=291). Using Jacobian analysis, 92% of models were sustained oscillators (n=150). The search also showcases a near threefold increase in speed as CPU workers approached 6 cores. These results show that regulatory functions during search affect network curation, and refinement can reduce network size notably while remaining the prescribed trajectory.

</details>

### [Evidential Graph Neural Networks for Explainable and Uncertainty-Aware Thermostability Prediction](https://www.biorxiv.org/content/10.64898/2026.12.09.771351v1)
*Sjoeberg, D.; Koenekoop, L.; Aqvist, J. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.09.771351 v1 · relevance 0.09

- **In one sentence**: GUESSER is an evidential graph neural network that predicts how single and double mutations change protein thermostability, outputs an uncertainty estimate with each prediction, and attributes both predictions and uncertainty to explicit physicochemical and energetic features of local structure.
- **In plain words**: The paper is about predicting whether changing one or two amino acids in a protein makes it more or less heat-stable, which matters for designing enzymes and reading the effects of genetic variants. The authors built a model that not only gives a stability estimate but also says how confident it is, and that points to the physical interactions behind its answer. According to the text, it approaches the accuracy of larger pretrained predictors for single mutations and matches them for double mutations on the MegaScale benchmark.
- **Why it matters**: A prediction that comes with a reliable sense of its own confidence, and that can be traced to physical causes, is more useful for choosing which protein variants to test in the lab. The text does not show how the approach performs outside the benchmarks it reports, so its practical reach is uncertain.
- **Background needed**: - Protein thermostability: how resistant a protein is to unfolding under heat; measured as a change in stability when a mutation is introduced.
- Mutation: swapping one amino acid for another at a given position in a protein chain; "double mutation" means two changes at once.
- Epistasis: when the effect of one mutation depends on whether another mutation is present.
- Graph neural network: a model that treats a structure as nodes (residues or atoms) linked by edges, and learns from those connections.
- Evidential learning: a method in which the model outputs not just a value but also how much evidence supports it, giving an uncertainty estimate.
- Pretrained embeddings: numerical representations learned from very large datasets, used as inputs to a smaller predictor.
- Attribution: a technique for measuring how much each input feature contributed to a model's output. · level: research-level

<details><summary>Original abstract</summary>

Predicting how mutations change protein stability is central to protein engineering and variant interpretation. Recent deep-learning predictors achieve high accuracy using pretrained embeddings, yet most neither quantify confidence nor explain which physical interactions drive predictions. We present GUESSER, an evidential graph neural network predicting stability changes and uncertainty for single and double mutations from explicit physicochemical and energetic descriptors of local protein structure. Across benchmarks, GUESSER approaches pretrained single-mutant predictors while matching double-mutant accuracy on MegaScale and capturing close-contact epistasis. For single mutations, uncertainty ranks errors, cuts false positives when selecting neutral or stabilizing variants, and maps error-prone positions onto 3D structure; across single and double mutations, protein-averaged uncertainty flags poorly ranked targets. Attributing both predictions and uncertainty reveals burial-dependent rules for hydrophobicity, cavity formation, and charge burial, with lower confidence where these rules are less decisive. Predictive confidence and physical attribution make stability predictions and their limits interpretable.

</details>

## Neuroscience

### [Substantia nigra dopamine reshapes inhibition in the amygdala to allow fear extinction plasticity and learning](https://www.biorxiv.org/content/10.64898/2026.12.14.773828v1)
*Patel, S. D.; Rafiei, N.; Wang, R. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.14.773828 v1 · relevance 0.09

- **In one sentence**: In rats, substantia nigra dopamine acting via D1 receptors reduces GABAergic inhibition in the ITCav cell cluster of the amygdala, and this dopamine input is needed for extinction-related potentiation of BLA-ITCav synapses and for extinction learning and recall.
- **In plain words**: Fear extinction is the process by which an animal learns that a once-threatening cue no longer predicts danger, which is the basis of many exposure-based therapies. This paper asks how the brain chemical dopamine helps make that learning possible, and the authors find that a pathway from a midbrain region (the substantia nigra) to a small group of amygdala cells reduces local braking signals there. Blocking this dopamine input during the moments when expected shocks are withheld weakened both the synaptic strengthening and later recall of extinction in rats.
- **Why it matters**: It links a specific dopamine pathway and a local inhibition change to the updating of fear memories, a question relevant to anxiety and exposure therapy. The text also reports that MDMA increased nigral dopamine signals in this region, which may offer a possible explanation for MDMA's reported extinction-enhancing effects, though the text itself does not establish that link beyond suggesting it.
- **Background needed**: - Fear extinction: learning to stop reacting to a cue after it is repeatedly presented without the expected shock.
- Amygdala: a brain region central to fear and emotional memory; basolateral amygdala (BLA) and the intercalated cell clusters (ITC) regulate its output.
- Substantia nigra: a midbrain area that releases dopamine, a signaling chemical involved in learning and motivation.
- D1 receptors: dopamine receptors that change how neurons respond to input.
- GABAergic inhibition: signaling by GABA, the brain's main inhibitory messenger, which dampens neuron firing.
- Synaptic potentiation: a lasting strengthening of connections between neurons, a proposed substrate of memory.
- Optogenetics: using light to switch specific neurons or pathways on or off in experimental animals.
- Disinhibition: reducing inhibitory braking so that other neurons can be more easily modified. · level: research-level

<details><summary>Original abstract</summary>

Fear extinction updates threat memories, but how dopamine enables this process remains unclear. Here we identify a substantia nigra-amygdala pathway that supports extinction learning in rats. Combining synaptic physiology, pharmacology, optogenetics and dopamine imaging, we show that endogenous dopamine acts through D1 receptors to reshape the local environment synaptic environment. Dopamine reduces the amplitude and duration of local GABAergic inhibition in the anteroventral intercalated cell cluster (ITCav), without directly hyperpolarizing neurons, potentially creating a permissive environment for synaptic strengthening. Inhibiting nigral terminals during shock omission prevented extinction-associated potentiation of basolateral amygdala-ITCav synapses and impaired extinction learning and subsequent recall. MDMA increased the magnitude and duration of nigral dopamine signals in the ITCav, suggesting a potential substrate for its extinction-enhancing effects. These findings establish nigral input as a regulator of extinction-related amygdala plasticity and support a model in which dopamine-mediated disinhibition enables the updating of threat memories.

</details>

### [Strong Optogenetic Activation of Macaque V1 is Inefficiently Converted into Perceptual Detection](https://www.biorxiv.org/content/10.64898/2026.12.15.774211v1)
*Falkowska-Kisiel, M.; Liza, K.; Cadena-Valencia, J. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.15.774211 v1 · relevance 0.08

- **In one sentence**: Two macaques trained in a yes/no detection task show that strong optogenetic activation of primary visual cortex (V1) is detected near chance, despite laminar multi-unit responses matching or exceeding visual ones, because its population trajectory lacks the visual laminar onset sequence.
- **In plain words**: Researchers wanted to know whether switching on brain cells in the visual cortex with light could create a visual experience, which matters for future vision-restoring implants. They trained two monkeys to say whether they noticed a visual flash, an electrical pulse, or light-driven stimulation in the same region. Visual and electrical stimulation were reliably noticed, but the light-driven stimulation was barely noticed, even though it produced strong nerve activity.
- **Why it matters**: The result suggests that how strongly neurons are activated is not enough to produce perception; the pattern of activity over time and across layers may matter more. This bears directly on designing prosthetic stimulation for vision, though the text covers only two animals and a specific task, so generalization is uncertain.
- **Background needed**: - V1 is the primary visual cortex, the first area of the brain's cortex to process visual input.
- Optogenetics uses genetically introduced light-sensitive proteins so that light can switch specific neurons on or off.
- Laminar recording means measuring activity across the layers of the cortex, from top to bottom.
- Multi-unit activity is the combined electrical firing of many nearby neurons.
- A yes/no detection task asks the subject whether a stimulus was present; "near chance" means performance was about as good as guessing.
- Population trajectory describes how the pattern of activity across many neurons changes over time.
- Visual prostheses aim to restore sight by stimulating visual cortex directly. · level: research-level

<details><summary>Original abstract</summary>

Optogenetic stimulation of primary visual cortex (V1) could restore vision, yet how optogenetically evoked activity becomes perception is unknown. We trained two macaques to report visual, electrical or optogenetic V1 stimulation in a yes/no detection task, recording laminar activity during visual and optogenetic trials. Visual and electrical stimulation were reliably detected and scaled with contrast and current, whereas optogenetic sensitivity stayed near chance despite short-latency multi-unit responses that matched or exceeded visual responses in all layers of V1. Whereas visually evoked neural activity differed between detected and missed trials carrying choice-related signals, this was not the case for optogenetically evoked V1 activity. Optogenetic responses lacked the visual laminar onset sequence and followed a different population trajectory, and detection improved as that trajectory approached the visual one. Strong V1 activation can therefore be read out inefficiently, suggesting that reproducing visual population dynamics may matter more for prosthetic stimulation than activation strength.

</details>

## Genetics and genomics

### [Investigating allele count cutoffs for safe sharing of sequencing-based GWAS summary statistics](https://www.biorxiv.org/content/10.64898/2026.12.15.774193v1)
*Xiao, H.; Gagliano Taliun, S.; Taliun, D.* · `genetics` · bioRxiv doi:10.64898/2026.12.15.774193 v1 · relevance 0.12

- **In one sentence**: The paper introduces GWAS-SAFE, a machine-learning framework that estimates membership inference risk from shared rare-variant GWAS summary statistics across allele count thresholds, and reports that a threshold of 5 remains risky at biobank scale while 10 or higher may be suitable depending on study size.
- **In plain words**: Genetic studies often share summary tables of how gene variants relate to traits, rather than raw individual data. This paper asks how rare variants can be shared safely, since a rare variant carried by only a few people could reveal whether a specific person took part in a study. The authors built a machine-learning tool to measure this privacy risk at different cutoffs for how many carriers a variant must have before it is shared, and tested it on real and simulated genomes.
- **Why it matters**: Sharing rules set the balance between privacy and the research that rare-variant meta-analyses make possible, so evidence-based cutoffs matter to data custodians and consortia. The text reports the findings only from the abstract; how the cutoffs would apply in specific policies is not covered here.
- **Background needed**: - GWAS (genome-wide association study): a scan of many genetic variants across many people to find links to traits or diseases.
- Summary statistics: aggregated results (such as effect estimates per variant) that studies can share without sharing individual genomes.
- Rare variant: a genetic variant carried by few people in a sample.
- Allele count (AC): how many copies of a variant appear in the study group; a low count makes a variant easier to link to individuals.
- Meta-analysis: combining results from several studies to increase statistical power.
- Membership inference: an attack that tries to work out whether a particular person was in a dataset.
- Biobank: a large research database linking genetic data to health records. · level: research-level

<details><summary>Original abstract</summary>

Sharing summary-level association data has long underpinned genome-wide association studies (GWAS), enabling discoveries through large meta-analyses. High-depth whole-genome sequencing has expanded GWAS to investigate rare variants. Large-scale GWAS software can test associations using rare variants, including REGENIE, which tests variants with an allele count (AC) of at least 5 by default, and REMETA, which uses variants with an AC of at least 1 in gene-burden meta-analyses. However, sharing rare variant summaries in meta-analyses or other downstream analyses raises concerns about participant membership inference. Restrictive sharing policies may hinder rare variant research, whereas permissive policies may increase risks. Evidence-based guidance on AC thresholds for sharing GWAS results remains lacking. We present the GWAS Sharing Assessment Framework (GWAS-SAFE), a machine-learning approach for quantifying membership inference risk across AC thresholds. Evaluation on real and simulated genomes showed that membership inference risks remain high at an AC threshold of 5 even at biobank scale, while AC thresholds of 10 or higher may be suitable depending on study size.

</details>

### [Survivorship bias in single-cell CRISPR perturbation studies](https://www.biorxiv.org/content/10.64898/2026.12.13.773773v1)
*Tran, T. H. L.; Nguyen, T. V.* · `genomics` · bioRxiv doi:10.64898/2026.12.13.773773 v1 · relevance 0.10

- **In one sentence**: Single-cell CRISPR interference screens profile only the cells that survive knockdown of essential genes, and this paper quantifies how that survivorship bias weakens reported transcriptional responses and inflates dose-response "buffering" labels.
- **In plain words**: Researchers switch off genes in cells and then measure how the cells' activity changes. When a gene is needed for cells to survive, the cells that lose it most completely die or divide less before they are measured, so the measurements mostly reflect the survivors. This paper measures how large that effect is and finds that it can make responses to essential genes look weaker than they really are.
- **Why it matters**: Many published studies of gene function rely on this kind of single-cell screen, so a systematic bias in which cells get measured matters for how those results are read. The paper reports that cell-count data did not reliably track independent viability measures in a drug dataset, which suggests that reporting cell loss alongside results could help; the wider consequences for the field are not assessed in the text.
- **Background needed**: - CRISPR interference (CRISPRi): a method that switches off a chosen gene using a guide sequence, without cutting DNA.
- Single-cell screen: each cell is measured separately, often by sequencing its RNA, to see which genes are active.
- Essential gene: a gene cells need in order to grow or survive; knocking it down kills or slows cells.
- Knockdown: a partial reduction in how much a gene is expressed; here, the percent reduction is the measure.
- Transcriptional response: the change in which genes a cell turns on or off after a perturbation.
- Survivorship bias: a distortion that occurs when only the cases that persisted are observed.
- Dose-response buffering: a label for genes whose knockdown effects stay small across different knockdown strengths.
- K562 and other cell lines: standard cultured cell types used in laboratory experiments. · level: research-level

<details><summary>Original abstract</summary>

Background: Single-cell CRISPR interference screens profile cells several days after a gene has been silenced. When the target gene is required for growth, cells with the most complete knockdown divide less or die before capture. This study aimed to measure this survivorship bias and to bound its contribution to the reported responses of essential genes. Results: In K562 cells screened with identical guides at day 6 and day 8, the downstream transcriptional response of the most essential quartile of genes at day 8 was 0.68 times its day 6 magnitude (95% confidence interval 0.64 to 0.74), compared with 0.91 for the least essential quartile. Their on-target knockdown fell from 76% to 63%, and a timecourse harvested on a single day reproduced this weakening in surviving cells. A trimming bound showed that, for the most essential genes, selective survival alone could explain a median of 13% to 99% of the transcriptional shift in five of seven screens across six cell lines, compared with 0% for non-essential genes. Genes labelled buffered by three dose-response methods showed a larger decrease in on-target knockdown between timepoints than other genes with the same essentiality. In a 24-hour drug atlas, cell numbers did not track independent viability measurements. Conclusions: Because single-cell CRISPR interference screens profile the cells that survive, they underestimate the downstream transcriptional responses of essential genes, and part of the dose-response labels assigned to these genes can reflect selection. Reporting cell depletion and a selection bound for each perturbation would separate response from selection.

</details>

## Cell and molecular biology

### [Pre-clinical model of bone marrow mesenchymal stem cell-mediated niche defense against platinum toxicity of hematopoietic progenitors](https://www.biorxiv.org/content/10.64898/2026.12.10.770433v1)
*Pathak, L.; Dutta, P. J.; Pal, B. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.10.770433 v1 · relevance 0.15

- **In one sentence**: A two-compartment, non-contact human bone marrow culture model in which MSC spheroids protect hematopoietic progenitors from cisplatin, with transient ASC-associated changes including extracellular squalene.
- **In plain words**: Chemotherapy drugs such as cisplatin can damage the bone marrow, where blood-forming stem cells live. This paper describes a lab model in which support cells from the marrow (mesenchymal stem cells, grown as small clumps called spheroids) were kept separate from blood-forming cells and then exposed to cisplatin, to see how the support cells help the blood-forming cells recover. The authors report that the surviving support cells showed a temporary rise in a fat-related molecule called squalene, along with glutathione and some signaling proteins, and that these changes lasted about two weeks.
- **Why it matters**: Protecting blood-forming stem cells from chemotherapy damage is a practical problem in cancer treatment, so a reproducible lab model for it is useful. The squalene finding is suggestive but, based on this text alone, it is only an association seen in one model; whether squalene actually causes the protection is not shown here.
- **Background needed**: - Bone marrow contains blood-forming stem and progenitor cells, which rely on supportive "niche" cells.
- Mesenchymal stem cells (MSCs) are supportive cells from the marrow that can be grown in the lab.
- Cisplatin is a chemotherapy drug that can injure marrow cells.
- Spheroids are small 3D clusters of cells grown together.
- Squalene is a natural fat-like molecule; glutathione is an antioxidant that protects cells from damage.
- Senescence (beta-galactosidase activity) and apoptosis (caspase-3 activity) are markers of aging-like arrest and programmed cell death; BrdU incorporation marks cell division.
- The paper uses a "non-contact" setup, so cells share signals but do not touch.
- The "ASC" (altruistic stem cell) label refers to a protective cell state described in prior work; the text does not define it further. · level: research-level

<details><summary>Original abstract</summary>

Platinum-induced bone marrow injury provides an experimental setting for investigating stem cell niche defense and squalene-mediated cytoprotection. We previously characterized a serum-free, hypoxic human bone marrow culture platform and a two-compartment, non-contact stem cell niche defense assay to examine mesenchymal stem cell (MSC)-supported hematopoietic stem cell (HSC) recovery following cisplatin exposure. Here, a two-phase suspension culture system was maintained under 1% O2 and adapted to a two-compartment configuration separating MSC spheroids from HSCs. Both compartments underwent 4 M cisplatin exposure for 72 h, followed by washout and assessment of hematopoietic recovery. In parallel adherent cultures, human BM-MSC viability exceeded 92% after the same exposure. CD271+/ABCG2+/CD45- cells recovered from co-culture spheroids exhibited transient expansion, increased altruistic stem cell (ASC)-associated gene expression, and elevated extracellular squalene, glutathione, and selected cytokines and growth factors relative to untreated controls. ASC-associated molecular and secretory changes persisted through day 14. By days 19-21, floating cells showed increased apoptosis-associated caspase-3 activity and p53-pathway-associated gene expression, whereas adherent survivors exhibited reduced BrdU incorporation and increased senescence-associated {beta}-galactosidase activity. These findings characterize a platform for studying MSC-mediated niche defense following cisplatin injury and identify extracellular squalene as a component of a transient ASC-associated response accompanying hematopoietic support.

</details>

### [A combinatorial code for Cajal-Retzius cell specification in human cerebral organoids](https://www.biorxiv.org/content/10.64898/2026.12.13.773689v1)
*Ramis-Bravo, E.; Salmon, I.; Sgualdino, F. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.13.773689 v1 · relevance 0.14

- **In one sentence**: Using immunostaining and single-cell RNA sequencing, the authors characterize Cajal-Retzius (CR) cell heterogeneity in human cerebral organoids and compare it with human fetal brain and organoid atlases, reporting a previously unreported progenitor state and three subpopulations marked by TP73, MEIS2, PBX3 and NFIX.
- **In plain words**: The paper is about a rare type of early brain cell called Cajal-Retzius cells, which help organize the developing cerebral cortex, the outer layer of the brain. These cells are hard to identify in humans and are often labeled incorrectly in reference gene-activity datasets. The researchers grew miniature brain-like tissue from human stem cells (organoids), looked at the cells' marker proteins and gene activity, and report that the organoid cells show several subgroups similar to those found in real human fetal brain data.
- **Why it matters**: Cajal-Retzius cells are important for how the cortex forms, and a clearer map of their subtypes could help researchers study human brain development in lab models. The text does not show how far these findings extend beyond the organoid and atlas data analyzed, so its wider relevance to brain disorders is unclear from this abstract alone.
- **Background needed**: - Cerebral organoids: small 3D tissue cultures grown from stem cells that partly mimic early human brain development.
- Cajal-Retzius cells: among the first neurons born in the developing brain; they release signals that guide how cortical layers form.
- Single-cell RNA sequencing (scRNAseq): a method that measures which genes are active in each individual cell, used to sort cells into types and subtypes.
- Immunohistochemistry: staining tissue with antibodies to see which proteins are present and where.
- Transcription factors (TP73, MEIS2, PBX3, NFIX): regulatory proteins that switch genes on or off and are used here as markers to tell subpopulations apart.
- Reference atlases: large public datasets of gene activity in tissue, used to label cell types in new studies. · level: research-level

<details><summary>Original abstract</summary>

Cajal Retzius (CR) cells are one of the earliest born neurons during brain development and serve as key regulators of cortical organization. However, CR cell heterogeneity remains poorly characterized in humans, and their identity has remained ambiguous. Notably, this population is often misannotated in reference transcriptomic datasets. Here, we used immunohistochemistry and scRNAseq analysis to identify a CR population in human cerebral organoids and resolve CR population heterogeneity. We identify a previously unreported progenitor state in humans and three subpopulations distinguished by TP73, MEIS2, PBX3 and NFIX expression. We identify this CR cell population across human fetal brain and cerebral organoid atlases, where it shows strong transcriptional similarity to our identified CR cells and where similar CR subpopulation heterogeneity is resolved. Our results demonstrate that cerebral organoids recapitulate key features of human CR cells, including marker expression, heterogeneity, and transcriptional identity. Together, these results provide a comprehensive framework for studying human CR cells and their role in cortical development.

</details>

## Immunology and microbiology

### [Antibiotic resistance patterns and presence of blaTEM, blaCTX-M-15, tetA, and mecA resistance genes in bacterial isolates from urine of apparently healthy female university students in southwestern Uganda](https://www.biorxiv.org/content/10.64898/2026.12.14.773782v1)
*Nakalema, F.; Kagoro, G.; Ikiriza, H. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.14.773782 v1 · relevance 0.19

- **In one sentence**: Cross-sectional study of urine bacteria from 325 apparently healthy female university students in southwestern Uganda, reporting culture positivity, antibiotic susceptibility patterns, and real-time PCR detection of blaTEM, blaCTX-M-15, tetA and mecA in selected isolates.
- **In plain words**: Many women carry bacteria in their urinary tract without any symptoms, and some of those bacteria can resist antibiotics. This study looked at urine samples from 325 female students in Uganda, grew bacteria from the 57 samples that showed significant growth, and tested how many of those bacteria resisted common antibiotics. It also checked a subset of them for specific genes that are known to confer resistance.
- **Why it matters**: Resistant bacteria found in people without symptoms could act as a hidden reservoir that spreads resistance, which matters for treating urinary infections. The text is limited to one student population at one university, and the link between culture positivity and the listed risk factors is unadjusted, so the findings are descriptive and should not be read as causal.
- **Background needed**: - Urine culture: growing bacteria from a urine sample to see whether a meaningful number are present.
- Antibiotic resistance: when bacteria survive drugs that would normally kill them.
- Kirby-Bauer disk diffusion: a lab test where antibiotic-soaked discs are placed on bacteria; a smaller clear zone indicates resistance.
- Multidrug-resistant: resistant to three or more classes of antibiotics.
- Resistance genes: DNA sequences that let bacteria withstand specific drugs (for example, blaTEM and blaCTX-M-15 relate to beta-lactam drugs such as penicillins; tetA to tetracyclines; mecA to methicillin-type drugs).
- Real-time PCR: a lab method that copies and detects specific DNA sequences to confirm whether a gene is present.
- Cross-sectional study: a one-time snapshot of a population, which shows associations but not cause and effect. · level: intermediate

<details><summary>Original abstract</summary>

The female urinary tract can harbor transient or resident bacteria that influence urinary system health. These bacteria can silently acquire antimicrobial resistance genes and may act as reservoirs that contribute to the dissemination of resistant strains. However, little is known about resistance patterns and antimicrobial resistance gene presence in urine bacteria from apparently healthy young women in Uganda. This study assessed antibiotic resistance patterns and detected the presence of selected antimicrobial resistance genes in bacterial isolates from urine of apparently healthy female undergraduate students at Mbarara University of Science and Technology, Uganda. The study was a quantitative cross-sectional study, conducted among 325 participants. Clean-catch midstream urine samples were collected and then subjected to standard urine culture, conventional bacterial identification, and Kirby-Bauer disk diffusion antimicrobial susceptibility testing. We used conventional methods and real-time PCR to detect selected antimicrobial resistance genes: blaTEM, blaCTX-M-15, tetA, and mecA. Data were analysed using Microsoft Excel and R version 4.4.1. Of 325 specimens, 57 (17.5%) showed significant bacterial growth. The predominant isolates were Escherichia coli (17/57, 29.8%), Staphylococcus aureus (15/57, 26.3%), and Klebsiella pneumoniae (12/57, 21.1%). Antibiotic resistance was highest to folate inhibitors/cotrimoxazole (50.9%), penicillins (45.6%), and tetracyclines (36.8%); 24/57 (42.1%) isolates were multidrug-resistant. Culture positivity was associated with urination frequency, UTI episodes in the preceding 12 months, and non-prescribed antibiotic use (p < 0.05), these were unadjusted associations and should be explored further. Real-time PCR analysis of 18 selected isolates showed blaTEM was detected in 18/18, blaCTX-M-15 in 17/18, and tetA in 17/18; mecA was detected in 1/4 Staphylococcus isolates tested. These findings demonstrate the presence of antimicrobial resistance and selected resistance genes among urinary bacterial isolates in apparently healthy female undergraduate students and highlight the need for continued antimicrobial stewardship and surveillance in this population.

</details>

### [Cross-platform analysis links protection against Rift Valley fever virus to a multifactorial antibody response trajectory involving class switching and Fc engagement](https://www.biorxiv.org/content/10.64898/2026.12.15.768589v1)
*Rush, R. E.; Divens, A. M.; Shenoy, S. V. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.15.768589 v1 · relevance 0.13

- **In one sentence**: Side-by-side comparison of lipid-nanoparticle mRNA-style nucleic acid, protein subunit, and VSV-vectored vaccines against Rift Valley fever virus in a lethal mouse challenge model, with machine learning used to identify a multivariate antibody signature linked to protection.
- **In plain words**: Rift Valley fever is a virus spread by mosquitoes that can infect livestock and people, and no human vaccine is licensed yet. The researchers tested several vaccine designs in mice, then measured many immune responses and used machine learning to find which combination of responses went with survival. Two designs, a nucleic acid vaccine carrying the full virus surface glycoproteins and a VSV-based chimeric vaccine, fully protected the mice.
- **Why it matters**: The paper suggests that protection depended on a pattern of several antibody features rather than on neutralizing antibody levels alone, which may help guide how vaccines for related bunyaviruses are designed and compared. The text reports mouse results only, so whether these patterns hold in livestock or people is not shown here.
- **Background needed**: - Rift Valley fever virus (RVFV): a mosquito-borne virus that infects animals and humans, with a widening geographic range.
- Vaccine platform: the delivery method used to make the body produce the antigen (for example, lipid nanoparticles carrying genetic instructions, purified protein pieces, or a harmless virus used as a carrier).
- Antigen: the part of the virus the immune system is trained to recognize; here the Gn/Gc glycoproteins on the virus surface.
- Lethal murine challenge: infecting mice with a dose of virus that would kill unvaccinated animals, to test whether the vaccine protects.
- Neutralizing antibodies: antibodies that block a virus from infecting cells; measured as "titers" (strength levels).
- Class switching and IgG: the immune system changing the type of antibody it makes into the IgG form, which can then engage Fc receptors on immune cells and carry out additional functions.
- Machine learning correlates: statistical models that search many measurements together for patterns associated with outcome; associations, not proof of cause. · level: research-level

<details><summary>Original abstract</summary>

Rift Valley fever virus (RVFV) is a mosquito-borne arbovirus with expanding geographic range. No human vaccine is yet licensed, and current veterinary vaccines have important safety and efficacy limitations. Additionally, few head-to-head comparisons of leading vaccine platforms have been reported, limiting qualitative assessment of various vaccine platforms. To address this, we provide side by side comparisons of novel nucleic acid lipid nanoparticle (LNP), protein subunit, and VSV-vectored vaccines, benchmarking each against the live attenuated RVFV-{Delta}NSs{Delta}NSm strain. Using a lethal murine challenge model, we tested multiple antigen designs, profiled the immune response in depth, and applied machine learning pipelines to uncover integrated immune correlates of protection. Nucleic acid LNPs encoding the full Gn/Gc glycoproteins and a VSV-chimeric vaccine emerged as superior vaccine platforms. Both vaccines fully protected mice and produced class-switched IgG with broad Fc gamma receptor engagement. Truncated and single-glycoprotein constructs, along with protein subunit vaccines, failed to generate this optimal immune profile. Using machine learning analyses, protection from lethal RVFV challenge was associated with a multivariate immune signature rather than a single immune parameter: early priming of the antibody response, and class-switched IgG with broad Fc{gamma}R binding, directed at an antigen that includes the receptor-binding portion of Gn, were consistently observed for high-performing vaccines. These findings help to explain why neutralization titers alone failed to predict outcome. Using RVFV as a prototype, our findings may help inform the selection of platforms and antigens for testing vaccines against other emerging bunyaviruses.

</details>

## Cancer biology

### [EnviroTag identifies Kupffer cells as architects of microenvironmental immunosuppression in liver metastasis](https://www.biorxiv.org/content/10.64898/2026.12.09.772271v1)
*Bonis, V.; Abgottspon, L.; Kumar, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.09.772271 v1 · relevance 0.11

- **In one sentence**: The paper introduces EnviroTag, a receptor-based niche-labeling method, and uses it to track how colorectal cancer cells and their liver microenvironment interact from the first hours after seeding, implicating Kupffer cells (liver-resident macrophages) and IL-1β signaling in building an immunosuppressive niche.
- **In plain words**: When colon cancer spreads to the liver, the first tumor cells that arrive must survive and reshape their surroundings. This study built a labeling tool, called EnviroTag, that can tag the tissue neighborhood of these very rare, very early cancer clusters. Using it, the authors report that an early contact between tumor cells and liver immune cells called Kupffer cells, about 12 hours after arrival, starts a chain of events that turns the local area into one that suppresses immune attack.</plain>
<parameter name="why">The text reports that blocking this early tumor–Kupffer cell contact, or briefly blocking the downstream IL-1β response, prevented the immunosuppressive changes and let otherwise resistant metastases be cleared when combined with immune checkpoint inhibitors. This points to a possible way to act on metastasis at its earliest stage, but the evidence here comes from the abstract alone, so how far it extends to patients or other cancers is unknown.</why>
<parameter name="background">- Metastasis: cancer cells spreading from the original tumor to distant organs, here the liver.
- Extravasation: cancer cells leaving blood vessels to enter tissue.
- Kupffer cells: immune cells that live inside the liver and clear debris and microbes.
- Immunosuppressive microenvironment: surrounding tissue that dampens immune cells' ability to attack cancer.
- Immune checkpoint inhibitors: drugs that release the brakes on immune cells so they can attack tumors.
- IL-1β: an inflammatory signaling protein released by immune cells.
- Niche labeling: tagging the cells near a target cell population so they can be studied together.
- The abstract describes mouse-style experimental work; the full text, methods, and sample sizes are not included here.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Metastasis remains the main cause of cancer-related death. Dissecting the earliest steps of metastasis has been constrained by technologies incapable of capturing inherently rare and transient tumor-microenvironment interactions. To overcome this limitation, we developed EnviroTag, a highly sensitive, receptor-based niche-labeling system, enabling identification of microenvironments even at the micro-metastatic stage. Using EnviroTag, we reconstructed co-evolution of colorectal cancer (CRC) cells and their microenvironment during liver metastasis from the point of initial cell seeding. Our data revealed a transient tumor-Kupffer cell interaction 12 hours after extravasation as necessary initiation event for a cascade of cellular interactions that ultimately reprogram the microenvironment from an inflammatory to a highly immunosuppressive state. Disruption of tumor-Kupffer cell interactions at this critical timepoint or transiently blocking the resulting IL1{beta} response prevented development of immunosuppressive features and led to clearance of otherwise refractory CRC metastases upon immune checkpoint inhibition. Thus, EnviroTag revealed a Kupffer-cell-dependent checkpoint that irreversibly altered the trajectory of metastatic development and offers new opportunities to reprogram metastatic disease.

</details>

### [Metastatic-state dependence on the NONO RNA-binding protein regulon drives metastatic angiogenesis in breast cancer](https://www.biorxiv.org/content/10.64898/2026.12.14.773800v1)
*Pinzaru, A. M.; Reinehr, A. M.; Santhanam, B. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.14.773800 v1 · relevance 0.08

- **In one sentence**: In a breast cancer progression model, the RNA-binding protein NONO was found to be selectively needed by highly metastatic cells, where it drives IGFBP2 and VEGFA expression and supports metastatic angiogenesis and outgrowth.
- **In plain words**: Cancer spreads to new organs in stages, and the few cells that reach the final stage may rely on different internal control switches than cells that spread less. This study screened many RNA-binding proteins (molecules that help control which genes' messages are made and used) in mice and found that NONO matters much more for highly spreading breast cancer cells. Removing NONO reduced metastasis more in those cells, and the authors link it to blood-vessel growth around spreading tumors.
- **Why it matters**: The idea that advanced cancer cells become dependent on specific control proteins could point to more precise treatments aimed at the most dangerous phase of disease. The text does not show whether NONO or its targets would be practical drug targets, and the work's translational value is not yet established.
- **Background needed**: - Metastasis: cancer spreading from the original tumor to distant organs.
- RNA-binding proteins (RBPs): proteins that control how genetic messages (RNA) are processed, stabilized, or translated, without changing the DNA itself.
- Pooled CRISPR screen: a method that knocks out many genes at once in cells, then checks which knockouts reduce growth or spread, here done in live animals.
- Isogenic cells: genetically matched cell lines that differ mainly in their metastatic ability, allowing a fair comparison.
- Angiogenesis: formation of new blood vessels; VEGFA is a signal protein that promotes it, and IGFBP2 is a growth-factor-binding protein.
- Regulon: a group of genes controlled together by one regulator.
- The abstract describes results at a summary level; the detailed data, sample sizes and statistics are not included in the text provided. · level: research-level

<details><summary>Original abstract</summary>

During cancer progression, rare cancer subpopulations acquire extreme transcriptional states enabling successive stages of metastasis. We hypothesized that as cancer cells traverse distinct microenvironmental niches, they become selectively dependent on post-transcriptional regulators for establishing expression programs that overcome stage-specific pressures. We identified gene modules regulated by specific RNA-binding proteins (RBPs) whose presence in tumor data associated with reduced breast cancer patient survival and performed in vivo pooled CRISPR screens targeting human RBPs in a breast cancer progression model. Integrating experimental and computational findings identified NONO as an RBP on which highly metastatic cells develop a state-dependent reliance. NONO depletion suppressed metastasis more effectively in highly metastatic cells than in isogenic poorly metastatic counterparts. NONO drove IGFBP2 and VEGFA expression, enhanced metastatic angiogenesis, and promoted metastatic outgrowth of disseminated cells. Such metastasis-specific regulons create emergent vulnerabilities in advanced disease, offering therapeutic precision against the most lethal phase of cancer.

</details>

## Ecology and evolution

### [Meloidogyne Mitochondrial Phylogeny: Establishing a New Species Identification Strategy for Root-Knot Nematodes](https://www.biorxiv.org/content/10.64898/2026.12.11.773295v1)
*El Khatib, M.; Dahlin, P.; Susic, N. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.11.773295 v1 · relevance 0.09

- **In one sentence**: Phylogenetic reconstruction from 126 Meloidogyne mitogenomes across 15 species, identifying a ~5 kb mitochondrial region proposed as a barcode for species identification and tested with long-PCR primers.
- **In plain words**: Root-knot nematodes are tiny worm-like crop pests, and telling their species apart has been hard because many carry duplicated nuclear genomes from hybridization. This study looked at their mitochondria, the small energy-producing structures with their own DNA inherited from the mother, and used them to build a family tree of 15 species. It found a roughly 5,000-letter stretch of that DNA that carries many useful differences and could serve as a practical identification tag.
- **Why it matters**: Reliable species identification matters for managing crop pests that damage many plants worldwide, and the authors propose a concrete workflow (long-PCR, long-read sequencing, placement on a tree). The text does not report field testing or validation on large numbers of unknown samples, so the practical reach of the method is still to be shown.
- **Background needed**: - Root-knot nematodes (genus Meloidogyne) are microscopic roundworms that infect plant roots and attack a very wide range of crops.
- Mitochondria are structures inside cells that carry a small separate genome, usually passed down only from the mother.
- Polyploidy means carrying more than two sets of chromosomes; some nematode species appear to have arisen through hybridization between species.
- Phylogeny is an evolutionary family tree built from DNA sequence differences; Maximum Likelihood is a standard statistical method for building such trees.
- A DNA barcode is a short, standardized sequence used to identify species.
- Long-PCR amplifies a long DNA fragment; long-read sequencing reads long DNA pieces in one pass. · level: intermediate

<details><summary>Original abstract</summary>

Root-knot nematodes (RKNs) belonging to the genus Meloidogyne are arguably among the most damaging polyphagous plant parasites. Phylogenetic relationships using nuclear markers among members of this genus, remain unresolved, mostly because of polyploidy in some species that most likely resulted from interspecific hybridization events. In this study, we assessed whether reconstructing the phylogeny of RKNs based on the maternally inherited mitochondria could overcome the limitations of nuclear markers and resolve relationships among different species. A total of 126 Meloidogyne mitogenomes from 15 different species were assembled from raw sequence data or collected from the NCBI database, followed by annotation and phylogenetic reconstruction using Maximum Likelihood. The results showcase the promising capacity of their mitogenomes to resolve relationships between different species, including those with complex polyploid hybrid genomes. Although most species formed monophyletic groups, the monophyletic status of some, namely Meloidogyne arenaria is questioned. Based on the phylogeny and multiple sequence alignment results, we identified a [~]5 kb region in the mitogenomes that presented a concentration of phylogenetically informative sites. This region constitutes a promising barcode for the accurate identification of these species. Primers were designed for this barcode region followed by successful amplification in representatives from the three main RKNs clades included in this study. This was complemented with in-silico phylogenetic placement of the barcode region on the reconstructed whole mitogenome phylogenetic tree. Based on our results we propose a new pipeline for accurate species identification in RKNs where this [~]5 kb region is amplified via long-PCR in an unknown Meloidogyne sample, sequenced via long-read sequencing and placed on the reconstructed mitogenome tree, allowing reliable species identification.

</details>

### [Haplotype network-based clustering uncovers spatially structured Arcellinida assemblages beyond hydrographic boundaries](https://www.biorxiv.org/content/10.64898/2026.12.13.773681v1)
*Soler-Zamora, C.; Martinez-Rios, M.; ElKhouri-Vidarte, N. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.13.773681 v1 · relevance 0.08

- **In one sentence**: An eDNA metabarcoding study of COI haplotypes in Arcellinida (testate amoebae) across 126 freshwater localities in the Guadiana and Segura catchments of southern Spain, using haplotype-network clustering and community analyses to separate dispersal limitation from environmental filtering.
- **In plain words**: This study asks why tiny shelled single-celled organisms living in freshwater sediments are distributed the way they are. The researchers sampled 351 sediment samples from 126 sites in two river basins in southern Spain and read their DNA to identify the organisms. They found that sites differed mostly because different species were present, not because some sites simply had fewer species, and that genetic groupings often spanned both river basins.
- **Why it matters**: It offers a case for how dispersal limits and local conditions may jointly shape microbial distributions, which matters for understanding biogeography beyond large animals and plants. The effects of environmental variables were described as generally modest, so the conclusions are suggestive rather than settled.
- **Background needed**: - Arcellinida: a group of testate (shelled) amoebae, single-celled protists living in soils and freshwater sediments.
- Metabarcoding and eDNA: identifying species by sequencing short standard DNA regions from environmental material such as sediment, instead of looking at organisms under a microscope.
- COI marker: a mitochondrial gene region commonly used as a DNA barcode to tell genetic variants apart.
- Haplotype: a distinct DNA sequence variant within a species; haplotype networks show how closely variants are related.
- Beta diversity (βSIM): how much communities differ from site to site; turnover means species are replaced, nestedness means poorer sites are subsets of richer ones.
- Dispersal limitation: organisms failing to reach suitable places, so distance and barriers matter.
- Environmental filtering: local conditions such as climate, land use or livestock favouring some species over others.
- Catchment: the area of land draining into one river system. · level: research-level

<details><summary>Original abstract</summary>

Understanding the relative importance of dispersal limitation and environmental filtering in shaping microbial biodiversity remains a central question in biogeography. Here, we investigated diversity, community composition and spatial connectivity networks of Arcellinida across 351 sediment samples from 126 freshwater localities distributed throughout the Guadiana and Segura catchments (southern Spain). Diversity was characterized using an eDNA metabarcoding approach targeting the mitochondrial COI marker, and network-based analyses were used to translates haplotype relationships into locality-level measures of genetic connectivity. Community differentiation was overwhelmingly driven by species turnover rather than nestedness ({beta}SIM > 0.98), indicating that differences among localities arose primarily through species replacement. Although community composition differed significantly between catchments, catchment identity explained only a small proportion of variation. In contrast, haplotype network-based clustering revealed significant spatial genetic structure, with several clusters exhibiting spatial autocorrelation while extending across both catchments. Environmental variables, particularly growing season length, forest cover and livestock pressure, were significantly associated with community composition, although their effects were generally modest. Overall, our results indicate that Arcellinida biogeography is shaped by the joint action of environmental filtering, but also by dispersal limitation and historical contingency. Integrating network-based clustering and community analyses provides new insights into the processes underlying microbial biodiversity patterns in Mediterranean freshwater ecosystems.

</details>

## Plant biology

### [The APC/C activators SlCCS52A1 and SlCCS52A2 regulate cell divisions during plant and fruit development via different mechanisms](https://www.biorxiv.org/content/10.64898/2026.12.14.773797v1)
*Mauxion, J.-P.; BOLLIER, N.; Chevalier, C. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.14.773797 v1 · relevance 0.06

- **In one sentence**: In tomato, two CCS52A activator proteins of the APC/C ubiquitin ligase, SlCCS52A1 and SlCCS52A2, are shown to restrain cell division during plant and fruit development through different mechanisms.
- **In plain words**: Plants grow by dividing cells in a controlled way, and a protein complex that tags other proteins for destruction helps decide when cells stop dividing. This paper looks at two versions of one such helper protein in tomato, SlCCS52A1 and SlCCS52A2. The authors report that both act to hold back cell division during fruit development, but they do it in different ways: one mainly affects fruit growth and the cell activity in the fruit's flesh, and the other mainly affects the growing tips of the plant, where stem cells are kept in place.
- **Why it matters**: The work extends what was known from the model plant Arabidopsis to a crop, tomato, and suggests that two closely related genes can split up the job of limiting cell division. It may matter for understanding how fruit size and plant architecture are controlled, though the text alone does not show how directly these findings would translate to crop improvement.
- **Background needed**: - APC/C (Anaphase Promoting Complex/Cyclosome): a large protein machine that marks other proteins for breakdown, letting the cell cycle move forward.
- Ubiquitin ligase / 26S proteasome: the tagging and shredding system the APC/C works through.
- Activator subunits: smaller partner proteins that decide which targets the APC/C recognizes. CCS52 proteins are plant examples.
- Endoreduplication: cells copy their DNA without dividing, making them larger; this is a major way tomato fruit grows.
- Mesocarp: the fleshy wall of the fruit. Quiescent center (QC) and stem cell niche: the organizing centre and stem cells at the root or shoot tips.
- Arabidopsis: a small flowering weed widely used as a model plant; tomato is the crop studied here. · level: research-level

<details><summary>Original abstract</summary>

The Anaphase Promoting Complex/Cyclosome (APC/C) is an E3 ubiquitin ligase that controls key steps for cell cycle progression via the 26S proteasome-mediated degradation of important cell cycle effectors. The specific recognition of proteins marked for proteolysis is ensured by different activating subunits. In plants, among such APC/C activators are CELL CYCLE SWITCH 52 (CCS52) proteins. In the model plant Arabidopsis, two types of CCS52 proteins (CCS52A and CCS52B) declined into three isoforms (CCS52A1 and CCS52A2, and CCS52B) coexist. While CCS52B seems specifically involved in the progression throughout mitosis, CCS52A1 and CCS52A2 repress cell divisions in a tissue-specific manner. In the present study, we report the existence of a second CCS52A isoform in tomato, namely SlCCS52A2, and perform a comparative functional characterization of the two CCS52A genes in tomato. Both SlCCS52A1 and SlCCS52A2 acts as cell division inhibitors during fruit development, according to different mechanisms. SlCCS52A1 is not only essential for the endoreduplication-driven fruit growth, but it also contributes to the maintenance of a low cell division activity within the mesocarp tissue and ensures that endoreduplicated cells remain in a non-proliferative status. SlCCS52A2 is involved in meristem maintenance to preserve the structural and cellular organization of both the QC and the stem cell niche, required for plant architecture and development.

</details>

### [Linking Moss Growth Habit to Carbon Assimilation Capacity](https://www.biorxiv.org/content/10.64898/2026.12.12.773558v1)
*McNamee, T.; Borsuk, A. M.* · `plant biology` · bioRxiv doi:10.64898/2026.12.12.773558 v1 · relevance 0.05

- **In one sentence**: A microCT-based comparison of upright (acrocarpous) and prostrate (pleurocarpous) Northeastern US mosses, reporting higher photosynthesis in prostrate species and a positive correlation between maximum CO2 assimilation and shoot surface-area-to-volume ratio across growth habits.
- **In plain words**: Mosses carpet the ground and soak up carbon dioxide, but their photosynthesis is not well measured. This study compared two common moss body shapes, upright and flat-lying, using a 3D X-ray scanning method to relate their physical structure to how much carbon they take in. The authors report that the flat-lying mosses photosynthesized more, and that the amount of carbon taken in rose with how much surface each shoot has relative to its volume.
- **Why it matters**: Moss carbon uptake is a small but understudied part of the global carbon balance, so linking easily seen growth form to photosynthesis could help improve carbon models. The text also suggests relevance to using mosses in green infrastructure, though the text does not show how far these findings extend beyond the species studied.
- **Background needed**: - Photosynthesis: plants use light to turn CO2 into sugar; the rate at which they take in CO2 is a measure of productivity.
- Acrocarpous mosses grow upright in tufts; pleurocarpous mosses grow sprawling and flat along the surface.
- Surface area-to-volume ratio: how much exposed surface a shoot has compared with the amount of material inside it; a more open, thinner shape gives a higher ratio.
- MicroCT: an X-ray method that builds a 3D image of an object's internal and external structure without cutting it.
- Green infrastructure: built or planted systems, such as green roofs, that use vegetation to manage water, heat, or air quality.
- The text is only an abstract, so the number of species, sample sizes, and statistical details are not available here. · level: intermediate

<details><summary>Original abstract</summary>

Moss photosynthetic productivity is a critical yet understudied component of Earth's carbon balance. Although moss gas exchange has been quantified based on cell, leaf, and canopy characteristics, the implications of moss growth habit for photosynthetic productivity are less understood. Mosses can be readily distinguished by growth habit as either acrocarpous (upright) or pleurocarpous (prostrate). In this study, we used micro-computed tomography (microCT) to understand the relationship between growth habit and photosynthetic productivity in acrocarpous vs. pleurocarpous mosses common to the Northeastern US. Our results indicate higher photosynthesis in pleurocarpous mosses compared to acrocarpous mosses, suggesting divergent productivity according to growth habit. We also found a positive correlation between maximum CO2 assimilation rate and shoot surface area-to-volume ratio across growth habits. This work provides insight into divergent photosynthetic strategies between the two major growth habits, with implications for improved carbon balance models and efficacy of moss in green infrastructure applications.

</details>

## Bioengineering and synthetic biology

### [Phylogeny-guided framework for combinatorial natural product diversification](https://www.biorxiv.org/content/10.64898/2026.12.14.773958v1)
*Gonschorek, P.; Bode, H. B.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.14.773958 v1 · relevance 0.09

- **In one sentence**: A high-throughput platform for building hybrid non-ribosomal peptide synthetase (NRPS) assembly lines finds that hybrid functionality tracks evolutionary relatedness of the fused parts, with thioesterase sequence similarity serving as a simple predictor.
- **In plain words**: Microbes make many useful molecules, some of them medicines, using giant enzyme assembly lines. Scientists want to swap pieces of these lines to make new molecules, but it is hard to predict which swaps will still work. This paper describes a way to build and test many such swaps at once, and reports that pieces taken from more closely related enzymes were more likely to work together.</plain>
<parameter name="why">The text reports a measurable link between evolutionary relatedness and engineering success, and suggests a simple similarity score could help choose designs before building them. Its reach beyond the single cyclic depsipeptide scaffold studied is not shown in the text, so generality remains to be tested.
- **Background needed**: - Natural products: small molecules made by organisms, many with biological activity such as antibiotic effects.
- NRPS (non-ribosomal peptide synthetase): a modular enzyme assembly line in which each module adds one building block to a growing chain.
- Hybrid enzyme: a new enzyme made by joining parts from two different natural assembly lines.
- Thioesterase: the final enzyme module that releases the finished molecule from the assembly line.
- Combinatorics: systematically trying many combinations of parts to explore possibilities.
- Depsipeptide: a cyclic molecule built from amino acid-like units joined by both amide and ester bonds.
- Phylogeny: the evolutionary family tree relating organisms or genes; "relatedness" here refers to how closely related the enzyme sequences are. · level: research-level

<details><summary>Original abstract</summary>

Non-ribosomal peptide synthetases (NRPSs) are biosynthetic assembly lines that generate diverse natural products with often promising biological activities. Due to their modular nature, NRPSs can be engineered applying synthetic biology methods, but engineering success is still difficult to predict. Here, we developed a scalable platform combining DNA- and protein-level combinatorics for high-throughput construction of hybrid NRPS enzymes. This platform provided the experimental scale needed to uncover NRPS compatibility patterns. Systematic diversification of a cyclic depsipeptide scaffold revealed that engineering success strongly correlates with evolutionary relatedness between the two fused NRPSs. Hybrids derived from related NRPS parts were 2.3-fold more likely to be functional than those from distant NRPSs, indicating that NRPS engineerability is constrained by assembly-line context and evolutionary history. Thioesterase sequence similarity proved to be a robust predictor of hybrid functionality, providing a simple metric of assembly-line compatibility. By integrating scalable assembly with compatibility scoring, our platform establishes a generalizable framework for diversifying natural products.

</details>

### [Synonymous recoding enables single-transformation assembly and subsequent testing of yeast chromosomes with over 13,000 substitutions](https://www.biorxiv.org/content/10.64898/2026.12.14.773977v1)
*Hull, C. B.; Lusk, D. T.; Moore, E. A. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.14.773977 v1 · relevance 0.06

- **In one sentence**: Yeast chromosome I was de novo assembled from synthetic DNA fragments in the presence of its native counterpart by using synonymous recoding to diverge the synthetic sequence, with junction divergence correlating with correct assembly across a 30-kb test interval.
- **In plain words**: Scientists are trying to build new versions of yeast chromosomes from scratch out of chemically made DNA pieces. The problem is that yeast tends to swap the new pieces with the matching sections of its existing chromosome instead of joining the pieces together. The team changed the DNA's spelling, using different but equivalent codons so the proteins stay the same, which made the new pieces differ enough from the original to assemble correctly. They built a version of chromosome I with about 13,500 changes that replaced the native chromosome and kept normal growth in standard lab conditions; a heavier version with about 25,100 changes assembled but could not replace the original.
- **Why it matters**: It offers a practical route to building and testing large, deliberately altered chromosomes in yeast, which can show how chromosome-scale changes affect cell function and fitness. The text reports results only for one chromosome segment and one replacement strain under lab conditions, so broader applicability to other chromosomes or organisms is not established here.
- **Background needed**: - Chromosome: a long DNA molecule carrying many genes; budding yeast (S. cerevisiae) is a common model organism.
- Synthetic genomics: designing and chemically making DNA, then assembling it into working chromosomes.
- Homologous recombination: a cell's natural process of exchanging DNA between sequences that closely match; here it competes with assembly of the new pieces.
- Synonymous codons: different three-letter DNA codes for the same amino acid, so changing them alters the DNA but not the protein.
- Recoding: rewriting a gene's DNA with synonymous codons, here at chromosome scale.
- Euploid: having the normal number of each chromosome set.
- Congener: a closely related species; S. eubayanus is a related yeast species whose codons were used in one design. · level: research-level

<details><summary>Original abstract</summary>

Synthetic genomics enables direct tests of how chromosome-scale changes affect cellular function and fitness, but de novo assembly of whole chromosomes remains a major bottleneck. The budding yeast Saccharomyces cerevisiae efficiently assembles complete bacterial genomes and large segments of mammalian genomes from overlapping fragments. However, de novo assembly of synthetic versions of its own chromosomes is hindered by the ability of incoming fragments to recombine with homologous sequences in the corresponding native chromosome rather than with one another. Here, we overcome this limitation using chromosome-scale synonymous recoding to introduce substantial nucleotide divergence between the synthetic DNA fragments being assembled and the native chromosome while preserving protein sequences and most intergenic DNA. Across a 30-kb interval spanning approximately one-sixth of Chromosome I, we compared four recoding designs--two based on naturally occurring synonymous variants from related species and two using distinct synthetic schemes--and found that junctions with greater divergence from the native sequence were assembled correctly more often. We then assembled two whole-chromosome designs containing 13,502 and 25,134 substitutions, each from 55 synthetic DNA fragments in single transformations. We recovered multiple complete chromosome assemblies for both designs, but only the less extensively recoded design could replace native Chromosome I. This design used synonymous codons from the distantly related congener S. eubayanus and yielded a euploid strain with no detectable growth impairment under standard laboratory conditions. These results establish a platform for assembling synthetic yeast chromosomes in vivo in the presence of their native counterparts and testing how defined chromosome-scale changes affect cellular function and fitness.

</details>

## Mathematical biology (arXiv)

### [Environmental fluctuations can undermine microbial cooperative resistance in chemostat models](https://arxiv.org/abs/2612.23793)
*Shaurya Pratap Singh, Llu\'is Hern\'andez Navarro, Mauro Mobilia* · `q-bio.PE` · arXiv:2612.23793v1 · relevance 0.11

- **In one sentence**: A stochastic chemostat model of beta-lactamase-producing bacteria shows that random switching between abundant and scarce nutrient periods can raise the chance that enzyme-producing cells go extinct before they degrade the antibiotic.
- **In plain words**: This paper studies bacteria that resist an antibiotic by releasing an enzyme that breaks the drug down, a shared defence that helps the whole group. The researchers modelled these bacteria in a constant-flow culture vessel where food supply switches randomly between plenty and scarcity. They found that these food swings often make the population more likely to die out, because low-food periods shrink the population and amplify random chance effects.
- **Why it matters**: It suggests that fluctuating environments, not just average conditions, can weaken cooperative drug resistance, which may matter for how resistance spreads in infections or treatment settings. The text alone does not show how directly the model maps onto real patients or lab systems, so that link remains open.
- **Background needed**: - Chemostat: a lab vessel with continuous inflow of fresh nutrient and outflow of culture, used to model microbial populations.
- Beta-lactamase: an enzyme some bacteria secrete to break down beta-lactam antibiotics such as penicillin.
- Cooperative resistance: the enzyme protects all nearby cells, so producers pay a cost that others can exploit.
- Carrying capacity: the maximum population the environment can support; here it switches randomly between two values.
- Extinction probability and mean extinction time: how likely the population dies out and how long that takes.
- Demographic fluctuations: random variation from individual births and deaths, important when populations are small. · level: research-level

<details><summary>Original abstract</summary>

Microbes often evolve in fluctuating environments, where toxin concentrations and resource abundance vary over time and are coupled to population dynamics. However, the effects of feedback loops between changing environmental conditions and microbial communities are poorly understood. Here, we study a clonal population of $\beta$-lactamase-producing bacteria in chemostat settings where cells mount a cooperative defence by degrading a $\beta$-lactam antibiotic and resource availability varies. Nutrient fluctuations are represented by a time-varying carrying capacity randomly and endlessly switching between two values corresponding to abundant and scarce resources. For this prevalent form of cooperative resistance, drug inactivation yields a race between population extinction and antibiotic degradation that is influenced by environmental variability (EV). We analyse how EV and demographic fluctuations jointly influence the population's fate. In particular, we study how the rates of drug inflow/outflow, its initial concentration, and the carrying capacity switching parameters affect the probability and mean time of population extinction. By comparing the results with those obtained for a constant carrying capacity, we show that EV significantly affects, and often enhances, the extinction probability of the enzyme producers because scarce-resource periods shrink populations and amplify random fluctuations, thereby helping undermine drug resistance.

</details>

### [The outbreak size in SIR-type models scales as $1-1/R_0^2$](https://arxiv.org/abs/2612.24220)
*Benjamin F. Maier* · `q-bio.PE` · arXiv:2612.24220v1 · relevance 0.07

- **In one sentence**: The paper rewrites the final-size equation of SIR epidemic models in terms of a logarithmic mean, yielding closed-form bounds such as Omega >= 1 - 1/R0^2 and a heuristic for the relative outbreak reduction under mitigation.
- **In plain words**: The paper asks how large an epidemic gets in total, once it has run its course, in a standard model where people move from susceptible to infected to recovered. That total is normally found by solving an equation with no simple formula, so the authors show it can be written using a "logarithmic mean" (a kind of average of two numbers), which lets known inequalities between averages give simple formulas that bracket the answer.
- **Why it matters**: Simple closed-form estimates are useful for quick first assessments when a situation is changing fast, such as early in a new outbreak. The text reports the bounds are accurate to a few percent in the basic model and holds up in a more complex age-structured, COVID-19-like model, but the broader practical value is the authors' own claim and has not been independently tested here.
- **Background needed**: - SIR model: a standard epidemic model splitting a population into susceptible, infected and recovered groups.
- Basic reproduction number R0: the average number of people one case infects in a fully susceptible population; R0 > 1 means an outbreak can grow.
- Final outbreak size: the fraction of the population that is eventually infected over the whole epidemic.
- Transcendental equation: an equation mixing exponentials with the unknown, which generally has no simple solved form and must be solved numerically.
- Kermack and McKendrick: the 1927 authors of the SIR model, whose approximation works only near the threshold R0 = 1.
- Logarithmic mean: the average of two numbers a and b defined as (a - b)/(ln a - ln b); classical inequalities order it against simpler means.
- Mitigation: measures such as contact reduction that lower the effective reproduction number from R0 to Re. · level: research-level

<details><summary>Original abstract</summary>

The final size of an epidemic outbreak in susceptible-infected-recovered (SIR) models is given by the solution of a transcendental equation, for which Kermack and McKendrick derived an approximation that is only valid close to the epidemic threshold. Here, we show that this equation can be expressed in terms of a logarithmic mean, so that classical inequalities between means yield closed-form bounds on the outbreak size $\Omega$ as a function of the basic reproduction number $R_0$. The simplest of them is the lower bound $\Omega=1-1/R_0^2$, which comes with a maximum relative error of 6% for any $R_0>1$, while sharper inequalities confine the outbreak size to an interval whose width is about 1% of its value. Based on the simplest bound, we find that the relative reduction in outbreak size is given by $(R_0^2-R_e^2)/[R_e^2(R_0^2-1)]$ when the reproduction number is decreased from $R_0$ to $R_e$, for instance, due to mitigation measures. This heuristic is accurate to within three percentage points for $R_0\leq5$. We demonstrate that it remains accurate for a more complex, COVID-19-like disease model in an age-structured population that was calibrated with contact data of eight countries, where it slightly underestimates the reduction, which means that mitigation measures would be at least as effective as predicted. Using the same approximations of the logarithm, we further obtain closed-form solutions for the temporal evolution of an outbreak that yield the time of maximum prevalence with a relative error below 0.2%. Our results may be useful for quick first estimates in rapidly evolving situations.

</details>

## Epidemiology

### [Adjusting for premorbid differences partly attenuates the association between traumatic brain injury and dementia: a prospective cohort study in UK Biobank](https://www.medrxiv.org/content/10.64898/2026.12.14.26370409v1)
*Alabdulsalam, A.; West, S.; Kirkwood, M. L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.14.26370409 v1 · relevance 0.12

- **In one sentence**: In UK Biobank, a prospective cohort of about 500,000 adults, the authors test whether pre-existing sociodemographic, lifestyle and health differences explain part of the association between hospital-recorded traumatic brain injury (TBI) and later all-cause dementia, finding roughly a 32% attenuation of the hazard ratio after adjustment.
- **In plain words**: People who suffer a head injury often differ from others in ways that also raise dementia risk, such as depression, deprivation, obesity and risk-taking. This study followed about 500,000 UK adults over a median of 13.6 years and found that head injuries recorded in hospital were linked to dementia, but that accounting for these pre-existing differences weakened that link by about a third. The authors suggest part of the extra dementia risk after injury may reflect who was injured to begin with, not the injury alone.
- **Why it matters**: Head injury is often treated as a direct cause of dementia, so separating injury effects from pre-existing differences matters for how studies are designed and interpreted. The result is observational, and the authors note that hospital records miss milder injuries, so it cannot show how much of the link is causal.
- **Background needed**: - Traumatic brain injury (TBI): damage to the brain from an external blow or jolt, here identified from hospital diagnosis codes (ICD-10).
- Dementia: a group of conditions involving progressive memory and thinking decline.
- UK Biobank: a large UK health research database that followed participants over many years and linked them to hospital records.
- Cox regression: a statistical method estimating how quickly an event happens over time; a hazard ratio (HR) above 1 means higher risk, below 1 lower risk.
- Confounding: when a third factor is linked to both the exposure and the outcome, making an association look stronger or weaker than it truly is.
- Attenuation: here, the association shrinks after adjusting for other variables (HR from 2.00 to 1.68).
- Cohort limits: participants are healthier and less deprived than the general UK population, and TBI was found only through hospital records. · level: intermediate

<details><summary>Original abstract</summary>

Background: Traumatic brain injury (TBI) is consistently associated with later dementia. People who sustain TBI may differ from those who do not, before any injury. However, to date, little attention has been paid to the role that various demographic, lifestyle and wider health factors might contribute to an individual's risk of TBI and, in turn, whether these might play a part in the reported association between TBI and dementia. Methods and findings: In UK Biobank we tested 13 baseline sociodemographic, lifestyle, health, cognitive, personality and mental health variables as predictors of incident hospital-recorded TBI (ICD-10 codes), using Cox regressions individually adjusted for baseline age and sex, then a fully-adjusted multivariable model. Thereafter, in participants aged [&ge;]55 years, we tested for association between pre-baseline TBI and incident all-cause dementia, before and after adjustment for the TBI predictors. Of 500,130 participants (mean age 56.5 years; 45.5% male), 5,895 (1.18%) had a hospital-recorded TBI during a median 13.6 years of follow-up. Most predictors increased TBI risk, and most of these were also dementia risk factors: deprivation, obesity, neuroticism, lower educational attainment, slower reaction time, cardiometabolic medication use and depression. The largest associations for TBI risk were for depression (hazard ratio [HR] 2.09, 95% CI 1.92-2.28), male sex (HR 1.49, 95% CI 1.41-1.57), cardiometabolic medication use (HR 1.48, 95% CI 1.40-1.56) and self-reported risk-taking (HR 1.25, 95% CI 1.18-1.33), all of which remained significant in the multivariable model (all P<0.001). Degree-level education was protective in males only (HR 0.77, 95% CI 0.71-0.83). Among older participants ([&ge;]55 years), 8,992/307,741 (2.92%) developed all-cause dementia. Pre-baseline TBI was associated with dementia (HR 2.00, 95% CI 1.57-2.54). However, adjustment for significant TBI predictors attenuated this to HR 1.68 (95% CI 1.22-2.32) - a 32% reduction. Limitations include hospital-based TBI ascertainment, which misses milder injuries, and a cohort that is healthier and less deprived than the general UK population. Conclusions: These data suggest that approximately one-third of the excess dementia risk following TBI might be attributable to various demographic, lifestyle and wider health variables that are common risk factors for both TBI and dementia. Given this, studies exploring brain health after TBI should consider premorbid differences, which might also present targets for intervention.

</details>

### [Erythrocyte delta-6 desaturase index and PREVENT-predicted 10-year heart failure risk: NHANES 2021-2023](https://www.medrxiv.org/content/10.64898/2026.12.11.26370286v1)
*Yu, B.; Cheng, Z.; Chen, G. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370286 v1 · relevance 0.11

- **In one sentence**: In a cross-sectional NHANES 2021-2023 sample of 3,831 adults without prior cardiovascular disease, a higher erythrocyte D6D index (DGLA/LA ratio) was associated with higher PREVENT-calculated 10-year heart failure risk, with the association attenuated after adjusting for hsCRP.
- **In plain words**: This study asks whether a blood marker of how the body processes fats is linked to a calculated estimate of the chance of developing heart failure over the next ten years. Using a large national U.S. health survey, the researchers found that people with a higher ratio of two fatty acids in their red blood cells tended to have higher estimated risk scores. The link is an association in a single snapshot of data, so it does not show that the marker causes heart failure.
- **Why it matters**: Heart failure is a common and serious condition, and blood fatty-acid markers are a possible route to better risk estimates. The text does not show whether the marker predicts actual heart failure events; the authors explicitly say prospective studies with observed events are still needed.
- **Background needed**: - Heart failure: a condition where the heart cannot pump blood well enough to meet the body's needs.
- PREVENT equations: a risk calculator that estimates the chance of cardiovascular events over 10 years from routine factors such as age, sex and health measures; here it is used as a calculated score, not observed outcomes.
- Fatty acids in red blood cells: fats the body builds into cell membranes; their relative levels reflect how the body processes them.
- D6D index: the ratio of dihomo-gamma-linolenic acid (DGLA) to linoleic acid (LA), a rough measure of activity of the delta-6 desaturase enzyme.
- NHANES: a nationally representative U.S. survey that combines interviews, exams and lab tests; analyses use survey weights to reflect the population.
- hsCRP: high-sensitivity C-reactive protein, a blood marker of inflammation.
- Cross-sectional: data collected at one point in time, so it shows association, not cause or future outcome. · level: research-level

<details><summary>Original abstract</summary>

Background The association between the erythrocyte delta-6 desaturase (D6D) index, a marker of fatty acid metabolism, and calculated heart failure (HF) risk remains unclear. Methods We conducted a cross-sectional analysis of 3,831 adults aged 30-79 years without prevalent cardiovascular disease in the National Health and Nutrition Examination Survey (NHANES), August 2021-August 2023. The erythrocyte D6D index was the ratio of dihomo-{gamma}-linolenic acid (DGLA) to linoleic acid (LA). Ten-year HF risk was estimated using the Predicting Risk of Cardiovascular Disease EVENTs (PREVENT) base equations. Survey-weighted linear regression and restricted cubic splines were used to assess associations of ln(D6D) with logit-transformed risk, with adjustment for age, sex, race and ethnicity, education, poverty-to-income ratio, alcohol use, and physical activity. Results The survey-weighted mean age was 51.2 years, and 52% were women. After adjustment, each 1-unit increase in ln(D6D) was associated with higher logit-transformed predicted risk ({beta}=0.31, 95% CI, 0.19-0.42; P<0.001). Compared with the lowest quartile, the highest D6D quartile had higher logit-transformed risk ({beta}=0.18, 95% CI, 0.11-0.26; P for trend<0.001). The corresponding adjusted difference on the untransformed risk scale was 0.32 percentage points (95% CI, 0.004-0.63). There was no statistical evidence of nonlinearity (P=0.514). Higher DGLA and lower LA were each associated with higher predicted risk. Additional adjustment for high-sensitivity C-reactive protein (hsCRP) reduced the D6D coefficient to 0.14 (95% CI, 0.03-0.24). Conclusions Higher erythrocyte DGLA/LA was associated with higher PREVENT-predicted 10-year HF risk. Prospective studies with observed HF events are needed to determine its prognostic value beyond established risk factors.

</details>

## Infectious diseases

### [Brazilian clinicians' perspectives on bacteriophage therapy for bacterial infections: awareness, acceptance, and implementation requirements](https://www.medrxiv.org/content/10.64898/2026.12.14.26370421v1)
*Sousa, C. E. M. d.; Silva-Junior, E. J. d.; Carvalho, L. M. d. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370421 v1 · relevance 0.08

- **In one sentence**: A cross-sectional online survey of 319 Brazilian clinicians found that awareness of bacteriophage therapy varied sharply by specialty, and that aware respondents were willing to consider it but cited needs for more clinical evidence, funding and production infrastructure.
- **In plain words**: Phage therapy uses viruses that infect bacteria as a treatment for infections, which may matter when antibiotics stop working. This study asked Brazilian doctors and other clinicians, through an online questionnaire in mid-2024, whether they had heard of the approach, whether they would consider using it, and what would be needed before it could be used in practice.
- **Why it matters**: Antibiotic resistance is a growing problem, so whether clinicians know about and accept alternatives like phage therapy affects whether such treatments could ever reach patients. The text reports survey results only, so it does not show how these views would translate into actual use or outcomes.
- **Background needed**: - Antimicrobial resistance: bacteria evolve so that standard antibiotics no longer work well.
- Bacteriophages (phages): viruses that infect and kill specific bacteria; they are naturally abundant and highly specific.
- Phage therapy: using phages to treat infections; it is not yet a routine treatment in most health systems.
- Cross-sectional survey: a one-time snapshot of respondents' opinions, not a test of treatment effects.
- Statistical tests used: chi-square and Fisher's exact tests compare proportions between groups; a P value below 0.05 is conventionally considered statistically significant.
- Key findings: 52.4% of respondents had prior awareness; 96% of infectious disease specialists versus 44.2% of other specialists were aware; among the 167 aware respondents, 99.4% were willing to consider use; the most cited possible uses were diabetic foot infections (51.5%) and skin infections (39.5%). · level: intermediate

<details><summary>Original abstract</summary>

Background: Bacteriophage therapy has gained renewed attention as a potential strategy against antimicrobial-resistant bacterial infections. However, its clinical implementation depends partly on healthcare professionals' awareness and acceptance. Objectives: To assess Brazilian clinicians' awareness and perceptions of bacteriophage therapy and identify perceived requirements for its clinical implementation. Methods: A cross-sectional online survey was conducted among Brazilian clinicians between July and August 2024. The questionnaire assessed professional characteristics, awareness, willingness to consider phage therapy, potential clinical indications, and perceived implementation requirements. Associations were evaluated using chi-square or Fisher's exact tests, as appropriate. Results: Among 319 clinicians from all five geographical regions of Brazil, 167 (52.4%) reported previous awareness of bacteriophage therapy. Awareness was significantly higher among infectious disease specialists than among clinicians from other specialties (96.0% vs 44.2%; P < 0.001). Among previously aware respondents, 166/167 (99.4%) expressed willingness to consider bacteriophage therapy when clinically indicated. The most frequently identified potential indications were diabetic foot infections (51.5%), skin infections (39.5%), and prosthetic and orthopaedic device infections (26.3%). Within this subgroup, additional clinical evidence (76.0%), financial investment (38.3%), and phage-production infrastructure (30.5%) were the leading perceived implementation requirements. Conclusions: Awareness of bacteriophage therapy varied across medical specialties and professional backgrounds. Despite high willingness to consider its clinical use among previously aware respondents, important scientific and organisational requirements were identified. These findings may inform professional education, research priorities, and discussions on the potential integration of phage therapy into healthcare in Brazil.

</details>

### [Improving patient-centered communication and antibiotic use with information sheets for acute respiratory tract infections: study protocol for a pragmatic cluster randomized trial in Danish general practice (INFO-ARTI).](https://www.medrxiv.org/content/10.64898/2026.12.14.26370398v1)
*Eggers-Kaas, L.; Jarboel, D. E.; Mygind, A. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370398 v1 · relevance 0.08

- **In one sentence**: A study protocol for a pragmatic cluster randomized trial in Danish general practice testing whether three patient information sheets on acute pharyngotonsillitis, rhinosinusitis and bronchitis reduce antibiotic prescribing at the first visit and improve patient-centered communication.
- **In plain words**: This is a plan for a trial, not a result. Doctors in Danish family practices would either give patients printed information sheets about common respiratory infections (sore throat, sinus infection, bronchitis) or continue usual care, and researchers would compare how often antibiotics are prescribed at the first visit. The text describes the design but does not report any findings yet.
- **Why it matters**: Antibiotic overuse drives antimicrobial resistance, and respiratory infections are among the most common reasons general practices prescribe them. The text argues that patient-centered communication may help, but the trial's effect is unknown until results are published.
- **Background needed**: - Antibiotics treat bacterial infections; many respiratory infections are viral and do not benefit from them.
- Antimicrobial resistance: bacteria become harder to treat as antibiotics are used, so any unnecessary use adds to the problem.
- General practice (family doctors) writes about 75% of antibiotic prescriptions in Denmark, per the text.
- Acute respiratory tract infections (ARTIs) include sore throat, sinus infection and bronchitis.
- Cluster randomized trial: whole practices, not individual patients, are randomly assigned to intervention or usual care.
- Pragmatic trial: designed to reflect routine clinical settings.
- A study protocol describes planned methods before data are collected. · level: intermediate

<details><summary>Original abstract</summary>

Abstract Background Facing a post-antibiotic era in which antibiotics will no longer be effective against bacterial infections, identifying strategies to reduce antibiotic use becomes critical, given that any use contributes to the development of antimicrobial resistance. In Denmark, general practice is responsible for about 75% of antibiotic prescriptions, with acute respiratory tract infections (ARTIs) consisting one of the most common indications. Patient-centered communication has shown potential to reduce antibiotic prescribing for ARTIs. To support patient-centered communication, when managing ARTIs, three information sheets have been developed. The information sheets can be used when patients present in general practice with symptoms of acute pharyngotonsillitis, acute rhinosinusitis or acute bronchitis. The primary aim of this project is to assess the impact of introducing three information sheets on the proportion of antibiotics prescribed during the initial consultation for patients presenting with symptoms of ARTI in Danish general practice. Secondary, we aim to evaluate the effects on patient-centered communication. Methods This protocol outlines a pragmatic, two-arm, parallel-group, cluster-randomized trial. Patients will be recruited from Danish general practice, which will be randomized in a 1:1 allocation to either the intervention group, receiving the information sheets, or the control group receiving usual care. Eligible participants are individuals aged [&ge;]18 years who present with symptoms of ARTI in general practice. Discussion The project has the potential to facilitate patient-centered communication regarding the benefits and risks of antibiotic treatment for ARTIs, thereby increasing awareness of the consequences associated with excessive antibiotic use. This may ultimately support healthcare professionals, in collaboration with their patients, in making more informed decisions regarding antibiotics in the future. Trial registration ClinicalTrials.gov: NCT07383350. Registered 01.26.2026. Medical Research Ethics Committee, Denmark: 16-0500-9/16-0500-34. Keywords Acute respiratory tract infections, Antibiotics, General practice, Patient-centered communication, Information sheets.

</details>

## Public and global health

### [Examining the 'last mile of non-institutional deliveries in India: An analysis of state-level trends across three rounds of the National Family Health Survey (NFHS-4 to NFHS-6)](https://www.medrxiv.org/content/10.64898/2026.12.14.26370402v1)
*Ghoshal, R.; Patil, P.; Kaur, J. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.14.26370402 v1 · relevance 0.06

- **In one sentence**: An ecological analysis of three National Family Health Survey rounds (NFHS-4 to NFHS-6) tracking state-level trends in non-institutional (home) deliveries across 34 Indian states and union territories, using percentage-point change, coefficient of variation and Spearman rank correlation.
- **In plain words**: India has steadily moved more births into hospitals and clinics, but a stubborn share of women still give birth at home or outside a health facility. This study looked at survey data from 2015-16 to 2023-24 across Indian states and territories to see how fast that share fell and where it fell most slowly. The national share dropped from about 21% to under 10%, but the decline slowed in the latest period and remained very uneven between states.
- **Why it matters**: Home births that remain after years of national programmes may show which groups are still hard to reach, so the pattern matters for maternal health policy. The text reports descriptive trends only, so it does not show why the differences exist or whether specific schemes caused the changes.
- **Background needed**: - Institutional delivery: giving birth in a hospital, clinic or other health facility.
- National Family Health Survey (NFHS): large, repeated household surveys run in India; rounds are labelled by number and years of fieldwork.
- Ecological study: compares groups (here, states) using aggregate figures rather than individual women's records.
- Percentage-point change: the simple difference between two percentages (e.g., 21% to 10% is an 11-point drop).
- Coefficient of variation: spread of values relative to their average; a rising value means states differ more in relative terms even if absolute gaps shrink.
- Spearman's rank correlation (rho): a score from -1 to 1 for how consistently states keep their order across surveys; values near 1 mean the ranking barely changed.
- The paper frames non-institutional births as a possible marker of residual inequity and notes that women's choices should be respected. · level: intermediate

<details><summary>Original abstract</summary>

India has made substantial progress in expanding institutional delivery coverage through financial incentives, improvements in healthcare infrastructure and community-based interventions. However, the persistence of non-institutional deliveries, despite several national maternal health programmes, raises questions about residual inequities in access to maternity care. This study examines the magnitude and direction of changes in the prevalence of non-institutional deliveries across Indian states and union territories over the past decade, identifying geographical variations in progress and areas requiring policy and programmatic prioritisation. This ecological study analysed data from three rounds of the National Family Health Survey (NFHS-4, 2015-16; NFHS-5, 2019-21; and NFHS-6, 2023-24), covering 34 geographically comparable states and Union Territories. Descriptive statistics, percentage-point changes, coefficients of variation and Spearmans rank correlations were used to examine changes in the prevalence of non-institutional deliveries, geographical disparities and the consistency of state-level rankings over time. The national prevalence of non-institutional deliveries declined from approximately 21% in NFHS-4 to below 10% in NFHS-6. However, the magnitude and pace of reduction varied considerably across states, with most recording a slower decline between NFHS-5 and NFHS-6. A few states, including Kerala, Rajasthan and Madhya Pradesh, recorded increases in the latest round. Nagaland consistently recorded the highest prevalence of non-institutional deliveries across all three rounds (67.0%, 54.3% and 37.8%), while Arunachal Pradesh achieved the largest overall reduction of 36 percentage points. The equal-state mean prevalence declined from 18.5% to 8.1%. Although absolute geographical variation narrowed, relative variation increased, with the coefficient of variation rising from 83.6% to 110.2%. Relative state rankings remained remarkably consistent across survey rounds (Spearmans {rho}=0.956 between NFHS-4 and NFHS-6), indicating the persistence of relative geographical disparities despite substantial improvements in overall coverage. The slowing pace of reduction and the persistence of geographical disparities suggest that the last mile of institutional delivery coverage presents a potentially different and more complex public health challenge than that addressed by earlier coverage expansion efforts. Non-institutional deliveries should be considered a potential marker of residual inequity, requiring geographically differentiated, integrated and context-responsive interventions rather than a uniform programme response. Policy priorities include reassessing the adequacy of existing maternal health schemes, allocating resources proportionate to disadvantage, strengthening functional service provision and financial protection, and ensuring respectful and culturally acceptable maternity care. Progress towards universal institutional delivery coverage must be assessed not only through aggregate improvements in service utilisation but also through reductions in persistent inequities in access to safe, quality maternity care, while respecting womens agency and informed choices to not access the institutional for a delivery.

</details>

### [Estimated Impact of Medicaid Work Requirements on Overdose Deaths and Costs: A Simulation Modeling Study](https://www.medrxiv.org/content/10.64898/2026.12.14.26370435v1)
*Chatterjee, A.; Zwick, H.; Vititow, J. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.14.26370435 v1 · relevance 0.06

- **In one sentence**: A state-transition simulation model estimates how Medicaid work requirements would change time on medications for opioid use disorder, fatal overdoses, and health and carceral costs in the US overall and in Massachusetts and Kentucky.
- **In plain words**: Medicaid is the US public health insurance program for people with low incomes. Work requirements would make some enrollees lose coverage if they do not meet work or exemption rules, and this study asks what that would do to people who use opioids and rely on addiction medications. The authors built a computer simulation of the population and compared a world with work requirements to one without them.
- **Why it matters**: Medicaid is the largest single payer for medications for opioid use disorder, so coverage losses could translate into more overdose deaths and added costs. The estimates are model projections, not observed outcomes, so they depend on the model's assumptions, but they point to exemption verification as a possible lever for states.
- **Background needed**: - Opioid use disorder (OUD): a medical condition involving compulsive use of opioids such as heroin or prescription painkillers.
- Medications for OUD (MOUD): drugs such as methadone, buprenorphine, and naltrexone that reduce overdose risk and cravings.
- State-transition simulation: a model that moves a synthetic population through health states (for example, on medication, off medication, dead) over time, using assumed probabilities.
- Medicaid work requirements: rules that would require certain enrollees to show work, school, or training hours, or qualify for an exemption, to keep coverage.
- Coverage loss and exemption verification: people may lose coverage through paperwork or verification failures even if they qualify for an exemption; the study varies this rate.
- Sensitivity analysis: rerunning the model with different assumptions to see how much the results change.
- Carceral costs: costs linked to incarceration. · level: research-level

<details><summary>Original abstract</summary>

Question: How will Medicaid work requirements affect access to medications for opioid use disorder, overdose deaths, and costs? Findings: In the first year after work requirement implementation, a simulation model predicted a 20% decrease in person-time on medications and 2,147 additional overdose deaths among Medicaid enrollees, compared to a modeled scenario without work requirements. Modeled costs were 2% higher. In sensitivity analyses, states could reduce but not eliminate excess overdose deaths and costs under work requirements. Meaning: States and health systems should pursue strategies to support Medicaid enrollment to mitigate projected increases in overdose deaths and costs resulting from work requirements. Abstract (299/350) Importance: Overdose contributes substantially to mortality in the US, though medications for Opioid Use Disorder decrease overdose death risk. Medicaid is the largest single payer of coverage for individuals on medications for Opioid Use Disorder (MOUD). Work requirements for Medicaid coverage and associated coverage losses may decrease access to medications for Opioid Use Disorder access. Objective: To estimate the impact of Medicaid work requirements on overdose mortality and health care and carceral costs. Design: Population-based state-transition simulation modeling Setting: United States (n=1,939,088), Massachusetts (n=95,827), Kentucky (n=78,150) Participants: Population using opioids and enrolled in Medicaid as of January 2026. Interventions: We modeled two scenarios: (1) No work requirements and (2) implementation of federal work requirements. We included sensitivity analyses across a range of coverage loss scenarios. Measurements: Person-time on MOUD, fatal overdoses, and healthcare costs over 1- and 5-year time horizons. Results Over five years of work requirements in Massachusetts, we projected a 43.6% decline in time on MOUD, 1,009 additional fatal overdoses (+18.6%) and $237 million in additional costs (+2.5%). In Kentucky, we estimated a 31.8% decline in time on MOUD, 409 additional fatal overdoses (+8.9%), and $91 million in additional costs (+1.1%). In exploratory national analyses, we estimated a 30.3% decline in time on MOUD, 15,618 additional fatal overdoses (+12.4%), and $1.7 billion in additional costs (+0.9%). Improved state-level exemption verification to reduce coverage loss is projected to mitigate mortality increases, but mortality and costs were higher under work requirements in all modeled scenarios. Limitations: A lack of high-quality data for additional states and jurisdictions Conclusions: Medicaid work requirements will likely increase overdose deaths and societal costs of the opioid use epidemic. States can mitigate those impacts by making it easier for eligible individuals with OUD to qualify for exemptions to work requirements. Funding: National Institutes of Health

</details>

## Psychiatry and neurology

### [Aperiodic neural activity predicts the effect of dopaminergic medication on Parkinson's disease symptom laterality](https://www.medrxiv.org/content/10.64898/2026.12.14.26370410v1)
*Amato, L. G.; Angiolelli, M.; Gallo, E. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.14.26370410 v1 · relevance 0.16

- **In one sentence**: In 20 Parkinson's patients scanned with resting MEG both on and off dopaminergic medication, the directional asymmetry of aperiodic activity in avalanche transition matrices tracked symptom side and, for one left-occipital/right-frontal pair, predicted medication-driven changes in symptom laterality.
- **In plain words**: Parkinson's disease often affects one side of the body more than the other, and medication does not always change that imbalance in the same way. This study recorded resting brain magnetic activity from 20 patients with and without their medication and looked at the direction in which bursts of brain activity tend to spread. The authors report that these spreading patterns matched how strongly and on which side symptoms appeared, and that changes in one pattern predicted how the medication shifted the side-to-side imbalance.
- **Why it matters**: It offers a possible non-motor, resting-state marker of how Parkinson's symptoms are lateralised and how a patient responds to dopaminergic treatment, which could matter for personalised treatment. The text reports only correlations and a single 88% accuracy figure in a small sample of 20 patients, so the findings need replication in larger, independent groups before any clinical use.
- **Background needed**: - Parkinson's disease: a neurological disorder with movement symptoms such as tremor and slowness, usually starting on one side of the body.
- Dopaminergic medication: drugs such as levodopa that replace or boost dopamine, a brain chemical involved in movement.
- Resting-state MEG: magnetoencephalography records the tiny magnetic fields produced by brain activity while a person rests, without asking them to do anything.
- Aperiodic activity: the background, non-rhythmic part of brain signals, as opposed to the regular oscillations (rhythms) that are usually analysed.
- Avalanches: brief cascades of neural activity that spread across the brain; avalanche transition matrices record which regions tend to trigger which others.
- Asymmetry (propagation bias): when activity tends to flow more in one direction between two regions than the reverse.
- Intra- vs interhemispheric: within one brain hemisphere versus between the left and right hemispheres.
- Correlation (rho): a measure of how closely two quantities move together, from -1 to 1; p-values indicate how unlikely such a result is by chance. · level: research-level

<details><summary>Original abstract</summary>

Motor-symptom laterality is a defining clinical feature of Parkinson's disease, yet its neurophysiological basis and its reconfiguration by dopaminergic treatment remain poorly characterized. Here we quantify intra- and interhemispheric imbalances in the aperiodic components of resting-state MEG recordings, acquired from 20 patients with Parkinson's disease under both ON and OFF dopaminergic medication. The directional propagation bias of aperiodic neural activity was measured as the asymmetric component of Avalanche Transition Matrices (ATMs). We show that intrahemispheric ATM propagation asymmetry across subcortical and cortical connections correlates with contralateral symptom intensity (rho = 0.75, p < 0.0001), while interhemispheric asymmetry correlates with symptom laterality (i.e., right-left symptom imbalance: rho = 0.62, p < 0.0001). Moreover, medication-induced changes in ATM asymmetry between left occipital and right frontal regions predicted how medication impacted symptom laterality with 88% accuracy. These results demonstrate that ATM asymmetry encodes individual-level predictive information about symptom lateralization and dopaminergic treatment response.

</details>

### [When Breathing Loses Its Rhythm: Exercise Unmasks Ventilatory Instability After Stroke](https://www.medrxiv.org/content/10.64898/2026.12.11.26370289v1)
*Engler, A.; Vidoni, E. D.; Vetter, E. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370289 v1 · relevance 0.13

- **In one sentence**: In a secondary analysis of baseline treadmill tests from 48 people with chronic stroke, one-third showed oscillatory breathing during exercise, including 8 with a pattern consistent with exercise oscillatory ventilation (EOV) and no documented heart failure.
- **In plain words**: Some people who have had a stroke may have an irregular, rise-and-fall breathing pattern when they exercise. This study looked back at breathing recordings from stroke survivors taking part in a clinical trial, and three raters independently classified each person's breathing during a treadmill test. About one in three showed some form of the irregular pattern, and the people with the most marked pattern tended to have poorer breathing efficiency and walking capacity.
- **Why it matters**: Breathing instability during exercise is known to be linked to worse outcomes in heart failure, but it has rarely been examined after stroke. The work suggests stroke may disrupt breathing control in ways that could affect exercise and walking, though the small, descriptive study cannot show cause or how common this is in the wider stroke population.
- **Background needed**: - Stroke: loss of blood flow to part of the brain, which can damage areas that control movement and body functions.
- Ventilation: the amount of air moved in and out of the lungs; breath-by-breath data record each breath during exercise.
- Oscillatory breathing: breathing that repeatedly speeds up and slows down in a cycling pattern rather than staying steady.
- Exercise oscillatory ventilation (EOV): a stronger, more pronounced form of that pattern during exercise, previously studied mainly in heart failure.
- Ventilatory efficiency: how much air must be moved to get rid of a given amount of carbon dioxide; poorer efficiency means more effort for the same work.
- Secondary analysis: reanalysis of data collected for another purpose, here a randomized clinical trial.
- Small, descriptive study: reports patterns and counts without testing whether one factor causes another; the paper's own conclusions call for further study. · level: intermediate

<details><summary>Original abstract</summary>

Background: Exercise oscillatory ventilation (EOV) is a manifestation of ventilatory instability associated with adverse clinical outcomes in heart failure. Clinical and preclinical evidence suggests that stroke can disrupt respiratory regulation. However, the temporal characteristics of ventilation during exercise after stroke remain poorly understood. We sought to identify and characterize patterns of oscillatory breathing (OB) during exercise after stroke and describe accompanying clinical, physiological, and functional characteristics. Methods: This secondary analysis included raw breath-by-breath data from baseline graded exercise testing in 48 individuals with chronic stroke enrolled in a multicenter randomized clinical trial. Three investigators, blinded to one another's ratings, independently evaluated ventilatory tracings obtained during symptom-limited graded treadmill exercise testing. Ventilatory patterns were classified as no OB, intermediate OB, or EOV based on agreement between at least two investigators. Characteristics across groups were examined using descriptive statistics. Results: OB was identified in 16 participants (33.3%), including 8 with intermediate OB and 8 with EOV. No participants had documented heart failure. Among participants with available lesion location data (n=45), cortical involvement was more frequent in those with OB than without OB (80.0% versus 36.7%). Peak oxygen uptake and peak ventilatory measures were generally comparable, but participants with EOV exhibited poor ventilatory efficiency, while those with intermediate OB and EOV demonstrated lower mean walking capacity than those without OB. At one site, deaths occurred in 2 of 4 participants with EOV. Conclusions: Oscillatory breathing during exercise was identified in one-third of individuals with chronic stroke, including ventilatory patterns consistent with EOV in the absence of documented heart failure. These findings extend preclinical observations of respiratory dysfunction after stroke to the clinical exercise setting. Whether ventilatory instability represents an underrecognized consequence of neurological injury with implications for exercise tolerance, stroke rehabilitation, and walking function warrants further investigation.

</details>

## Oncology

### [Integrated genomic and transcriptomic profiling of advanced early-onset colorectal cancer](https://www.medrxiv.org/content/10.64898/2026.12.14.26369294v1)
*Zuljan, E.; Alampalli, S. V.; Serbetci, O. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.14.26369294 v1 · relevance 0.07

- **In one sentence**: Genomic and transcriptomic profiling of advanced early-onset (under-50) colorectal cancers compared with late-onset cases, showing few differences in the MSS subgroup but distinct TP53 clonality, chromosome 17 loss, ploidy, HRD and WGD patterns.
- **In plain words**: Colorectal cancer is being diagnosed more often in younger adults in wealthy countries, and the causes are not well understood. This study looked at the genetic and gene-activity profiles of tumours from younger patients with advanced disease and compared them with tumours from older patients, using data from one national precision-oncology program and three published cohorts.
- **Why it matters**: Most of the tumour profiles looked similar between young and older patients, which argues against a single large molecular difference. The more notable findings are in the timing and clonality of TP53 changes, chromosome 17 loss, and higher ploidy, HRD and WGD in younger patients; these may hint at different early routes of tumour development, but the text does not establish a cause or clinical consequence.
- **Background needed**: - Early-onset colorectal cancer (EO-CRC): diagnosis before about age 50; late-onset (LO-CRC) is the comparison group.
- Sporadic: arising without an inherited syndrome.
- MSS (microsatellite stable): the common type without DNA mismatch-repair defects.
- Sequencing (RNA, whole-exome, whole-genome): reading the DNA or its activity; used here to find mutations, copy-number changes and gene activity.
- Mutational signatures: recurring patterns of DNA changes that hint at what damaged the DNA (e.g., ageing, reactive oxygen species).
- Clonality/subclonal: whether a mutation is present in nearly all tumour cells (early, clonal) or only some (later, subclonal).
- Ploidy and whole-genome duplication (WGD): number of chromosome sets in cells; WGD means the whole genome was copied at once.
- Homologous recombination deficiency (HRD): a defect in a DNA repair pathway that can matter for treatment choice.
- Consensus molecular subtypes (CMS): standard gene-expression groupings of colorectal cancer. · level: research-level

<details><summary>Original abstract</summary>

Background: Incidence rates of sporadic colorectal cancer in young adults (early-onset, EO-CRC) are rising in high-income countries. The underlying causes and molecular profiles of EO-CRC remain insufficiently defined. Methods: We analyzed RNA-sequencing and whole-exome or whole-genome sequencing data in a large cohort of recurrent/metastatic, early-onset and almost exclusively sporadic colorectal cancer patients enrolled in a national precision oncology program (NCT/DKTK MASTER). Three published CRC sequencing cohorts (n=569, n=1063, n=1099) were used to compare the molecular landscape of EO-CRC (n=169) with late-onset colorectal cancer (LO-CRC, n=1681). Results: No major differences between MSS-EO-CRC and MSS-LO-CRC were observed with regards to mutational profiles, tumor mutational burden, copy number alterations and gene expression profiles, including consensus molecular subtypes. Mutational signatures revealed a prevalence in mutational signatures related to ageing and damage by ROS in both EO-CR and LO-CRC cohort, while other signatures such as SBS8, SBS17 and SBS93 were enriched in EO-CRC. In-depth analyses revealed distinct clonality patterns in TP53 mutations, with more frequent subclonal TP53 mutations in LO-CRC and more clonal TP53 mutations in EO-CRC. Similarly, the loss of chromosome 17, including TP53, appeared to be a preferentially early event in EO-CRC. Furthermore, significantly higher ploidy and a higher proportion of homologous recombination deficiency (HRD)-positive and whole-genome duplication (WGD)-positive tumors were observed in EO-CRC.

</details>

### [Integrated Systemic Inflammatory, Oxidative Stress, Lipid, Renal and Hepatic Biomarker Alterations in Nigerian Patients with Primary Lung Cancer: A Pilot Case-Control Study](https://www.medrxiv.org/content/10.64898/2026.12.13.26370374v1)
*Erinwusi, B. D.; Kayode, O.; Egwuenu, C. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.13.26370374 v1 · relevance 0.06

- **In one sentence**: A small pilot case-control study measuring a panel of blood markers for inflammation, oxidative stress, lipids, kidney and liver function in Nigerian patients with primary lung cancer compared with controls.
- **In plain words**: Lung cancer is becoming more common in sub-Saharan Africa, but little is known about how it affects the whole body there. The researchers took several blood measurements at once, covering signs of inflammation, cell stress and damage, and how well the kidneys and liver are working. They report that the lung cancer patients showed several imbalances, including abnormal inflammation, tissue stress and signs of strain in vital organs.
- **Why it matters**: The text frames lung cancer as a disease affecting several body systems rather than the lungs alone, which may matter for care. Its possible value is in suggesting simple blood tests that clinics with limited resources could use to monitor patients, but the text does not show that such tests have been validated.
- **Background needed**: - Case-control study: compares people who have a disease (cases) with similar people who do not (controls).
- Pilot study: a small, early study, usually meant to test methods and generate questions rather than give firm answers.
- Systemic inflammation: a whole-body immune response, measurable in blood.
- Oxidative stress: an imbalance where harmful reactive molecules outpace the body's defences, which can damage cells.
- Lipid markers: blood fats such as cholesterol, which can reflect metabolic health.
- Renal and hepatic markers: blood values that indicate how well the kidneys (renal) and liver (hepatic) are working.
- Primary lung cancer: cancer that starts in the lungs, as opposed to spreading there from elsewhere.
- The text gives no sample sizes, specific values, or statistical results, so the strength of the findings cannot be judged from it. · level: intermediate

<details><summary>Original abstract</summary>

Lung cancer cases are rising in Sub-Saharan Africa, yet there is a major gap in understanding how this disease affects the overall body chemistry in African patients. This study investigated the systemic impact of lung cancer by simultaneously assessing multiple blood markers related to inflammation, tissue damage, and organ function in Nigerian patients. Though a pilot study, the findings revealed that lung cancer triggers multiple bodily imbalances, including abnormal inflammatory responses, tissue stress, and critical dysfunction in vital organs. This research impacts the wider medical community by showing that lung cancer is a multi-system disease rather than just a localized lung issue. These insights could help clinicians in low-resource regions develop better, more accessible blood tests to monitor patient health and improve treatment strategies.

</details>

## Health informatics and medical AI

### [Large Language Models for Statistical Analysis in Electronic Health Record-Based Real-World Evidence Generation](https://www.medrxiv.org/content/10.64898/2026.12.11.26370269v1)
*Liu, L.; Su, E.; Wu, X. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.11.26370269 v1 · relevance 0.15

- **In one sentence**: The paper introduces BioStatLLM, a zero-shot prompting framework that guides large language models through statistical analysis steps for electronic health record (EHR) real-world evidence, and reports better statistical rigor and communication but weaker reproducibility than a baseline LLM on 20 MIMIC-IV questions.
- **In plain words**: Hospitals store huge amounts of patient records, and researchers want to analyze them to learn what works in practice. This paper tests whether a carefully written set of instructions can help a general AI chatbot produce better statistical analysis code for such records. On 20 questions built from a public hospital database, the guided version scored higher than a plain AI on rigor and clear communication, but scored lower on whether the analysis could be reliably rerun.
- **Why it matters**: Automating statistical analysis of patient records could speed up medical evidence work, but the results also show that a more rigorous write-up can still fail to run reliably, which is a key barrier to full automation. The evaluation is small (20 questions, one manual rubric), so the findings are preliminary and may not generalize.
- **Background needed**: - Real-world evidence (RWE): medical findings drawn from everyday clinical data rather than from controlled trials.
- Electronic health records (EHR): digital patient charts kept by hospitals.
- MIMIC-IV: a publicly available, de-identified EHR database from an intensive care unit.
- Large language model (LLM): an AI system trained on text that can write code and explanations.
- Zero-shot prompting: giving the model instructions without worked examples.
- R Markdown: a document format that mixes code, its output, and written text so an analysis can be rerun and checked.
- Reproducibility vs. rigor: whether the code runs again to the same result, versus whether the statistical methods are sound and well justified.
- Rubric: a scoring checklist; here a prespecified 130-point scale scored by hand. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) have the potential to automate statistical analysis for real-world evidence (RWE) generation from electronic health records. We developed BioStatLLM, a structured zero-shot prompting framework designed to guide LLMs through statistical method selection, assumption evaluation, effect estimation, uncertainty quantification, visualization, and interpretation. We evaluated BioStatLLM against a baseline LLM on 20 clinically grounded statistical questions derived from the MIMIC-IV dataset on generating complete R Markdown analysis files. We knitted the R Markdown files and manually evaluated using a prespecified 130-point rubric covering reproducibility, statistical rigor, and communication. Results show that BioStatLLM outperformed the baseline LLM on all questions on statistical rigor and communication while underperforming on reproducibility. These findings demonstrate that BioStatLLM can substantially improve the rigor and transparency of LLM-generated statistical analyses for EHR-based RWE generation, while highlighting the need to jointly optimize executable reproducibility for reliable end-to-end automation.

</details>

### [Geometric Signatures in Electronic Health Records Reveal Undiagnosed Hypermobile Ehlers-Danlos Syndrome](https://www.medrxiv.org/content/10.64898/2026.12.14.26370425v1)
*Kauffman, J.; Gelman, S.; Van Vleck, T. T. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.14.26370425 v1 · relevance 0.11

- **In one sentence**: A probabilistic model trained on whole electronic health records estimates that hypermobile Ehlers-Danlos syndrome (hEDS) is about 0.37% prevalent nationally and is substantially underdiagnosed, with chart review partly validating the flags.
- **In plain words**: Doctors can only count the cases of hypermobile Ehlers-Danlos syndrome, a genetic condition of loose joints and widespread symptoms, that have been formally diagnosed, and there is no simple test for it. This study used a large set of anonymised patient records from one health system to estimate how many people actually have it, including those never diagnosed. The authors estimate about 1 in 270 people, and say only about a third of them have a diagnosis.
- **Why it matters**: If the estimate holds, the condition is far more common than diagnosed counts suggest, which bears on clinical awareness, research funding and service planning. The text reports only a small chart-review check (4 of 10 confirmed against 3.7 predicted), so the figures depend heavily on the model's assumptions.
- **Background needed**: - Ehlers-Danlos syndromes are inherited disorders of connective tissue, the material that supports joints, skin and organs.
- Hypermobile EDS (hEDS) has no confirmatory genetic or lab test; diagnosis rests on clinical features, so recognition varies between clinicians.
- Prevalence is the share of a population that has a condition at a given time. Published diagnosed prevalence for hEDS varies roughly tenfold, so counting diagnoses alone is unreliable.
- Electronic health records (EHRs) are digital patient charts; "whole-record representations" means the model summarises everything in a chart rather than a few codes.
- A "probability sample" selects patients by chance so results can be generalised; a "credible interval" is a Bayesian range of plausible values.
- Chart review means a clinician manually reads records to check whether the model's flags were correct. · level: research-level

<details><summary>Original abstract</summary>

Prevalence estimates for conditions without a diagnostic test rest on diagnosed counts, which are biased by variable recognition. For hypermobile Ehlers-Danlos syndrome (hEDS), an inherited connective tissue disorder that manifests with musculoskeletal instability, chronic pain and numerous systemic symptoms spread across organ systems and years, published diagnosed prevalences range tenfold. In a probability sample of 275,000 of 1.4 million health-system patients, we modeled hEDS, its mimics and the patient background as distributions over whole-record representations learned without diagnoses, jointly with each affected patient's probability of diagnosis. Among undiagnosed patients the model flagged, chart review confirmed hEDS in 4 of 10 sampled charts, against 3.7 predicted by the model. Prevalence was 0.38% in the health system (95% credible interval 0.33% to 0.44%) and, combined with published data, 0.37% nationally (0.32% to 0.43%): about 1 in 270 people, or 1.3 million in the United States, of whom 34% are diagnosed. Diagnosed counts thus understate hEDS about threefold. Recognition of hEDS as a relatively common yet substantially underdiagnosed condition has important implications for clinical practice, research investment, and healthcare resource allocation.

</details>

## Econometrics and applied economics

### [Generic Identification of Finite Luce Mixtures from Menu Variation](https://arxiv.org/abs/2612.24954)
*Elchin Suleymanov* · `econ.TH` · arXiv:2612.24954v1 · relevance 0.12

- **In one sentence**: The paper shows that a finite mixture of Luce (logit-type) choice rules, with unknown utilities and weights, can be recovered from aggregate choice probabilities over menus when there are enough alternatives relative to the number of types, for generic utilities and any strictly positive weights.
- **In plain words**: This paper asks whether we can work out how a mixed group of decision-makers chooses, using only overall choice shares from a set of option lists. Each hidden group (type) has its own preferences and a share of the population, and we observe only the combined pattern. The author shows that, when there are enough options compared with the number of groups, the preferences and group shares can be recovered, and gives a step-by-step procedure for doing so.
- **Why it matters**: Mixed-population choice models are widely used in economics and marketing, so knowing when their hidden parts can be uniquely recovered from data matters for whether estimates can be trusted. The text does not say how it compares with earlier identification results, so its broader significance is unclear from this abstract alone.
- **Background needed**: - Choice data: records of which option people pick from a menu (a set of available options).
- Luce rule (logit-type model): each option's chance of being picked is proportional to a positive "utility" weight relative to the menu total.
- Finite mixture: the population is split into a fixed number of hidden types, each with its own utilities and a population share.
- Identification: whether the hidden parameters can be uniquely determined from the observable data.
- Generic: holding for almost all parameter values, excluding a set of measure zero.
- Aggregate data: only population-level choice shares are seen, not individual choices. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the identification of finite mixtures of Luce rules from aggregate choice data. I consider a population of agents that consists of finitely many types with unknown utilities and unknown weights. An analyst observes only the aggregate choice probabilities of this population on a collection of menus. I show that, as long as the number of alternatives is large enough relative to the number of types, the model is identified for generic utilities and every strictly positive weight vector. The proof is constructive and provides a procedure that recovers the utilities and the weights from the data.

</details>

### [Useful, Ubiquitous, Uneven: Findings from Google's AI & Economy ATLAS 2.0](https://arxiv.org/abs/2612.24667)
*Rossi Abi-Rafeh, Guillaume Aimard, Yiyuan Chen et al.* · `econ.GN` · arXiv:2612.24667v1 · relevance 0.10

- **In one sentence**: A large-scale descriptive study of 60 million de-identified Google AI interactions across 151 countries, measuring how broadly and how deeply AI is used for work tasks, consumer needs, regional gaps, age differences, and adult learning.
- **In plain words**: This paper looks at how people around the world are using AI chatbots and AI tools, both at work and at home. Using anonymized records of about 60 million interactions with Google's AI products, the authors report that AI use is spread widely but tends to be shallow: it touches many jobs, but usually only a few of the tasks within each job. Most consumer use happens outside work, and differences between countries and regions appear to depend heavily on how many people use AI, not how often each person uses it.
- **Why it matters**: It offers one of the larger public-facing snapshots of how AI is actually being used, which matters for debates about AI's labor-market and productivity effects and for digital inequality. The text is a summary of findings from a company-run study, so the measurement choices and representativeness of the data are not fully visible here and should be checked against the full paper.
- **Background needed**: - "Per capita" means per person in a population, used to compare countries of different sizes.
- O*NET is a US government database that breaks jobs into detailed work activities; the paper counts how many of these activities AI usage covers.
- "AI reach" means how many people use AI weekly; "AI depth" means how many conversations each user has.
- Privacy-preserving methods means the data were de-identified before analysis, so individual users are not identified.
- Subnational means regions within a country, such as urban versus rural areas.
- The study is descriptive: it reports patterns and correlations rather than testing cause and effect. · level: intermediate

<details><summary>Original abstract</summary>

This paper presents Google's AI & Economy ATLAS 2.0 (Activity, Task, Landscape, and Adoption Study). Using privacy-preserving methods, we analyze 60 million de-identified interactions, four times the scale of ATLAS 1.0, from the Gemini App, Google AI Mode, and Gemini API across 151 countries. We find that AI diffusion remains broad but shallow: at work, AI touches most jobs, but rarely most of a job. Just 250 of 2,083 O*NET detailed work activities generate 73% of work-related AI usage. They appear in 78% of occupations, yet cover at least half of a job's activities in only 11% of jobs. Nine in ten consumer conversations happen outside work, with growing productive household use. We also present new findings on international and subnational diffusion, and on the use of AI for adult learning. Over 90% of cross-country differences in conversational AI usage per capita reflect weekly users per capita (AI reach), rather than conversations per user (AI depth). Controlling for Internet access reduces the AI reach gap between the top and bottom 20% of countries from 26x to 7x. Globally, young adults aged 18-34 adopt AI at twice the per capita rate of adults aged 45-64, and up to more than three times the rate in lower-adoption countries. Within the US and Europe, subnational gaps in AI reach are smaller: urban areas average 1.3 to 1.7x as many weekly users per capita as rural areas, and work-related AI usage mirrors local economic activity. Finally, over 70% of US adult learning and education queries involve self-directed learning rather than formal coursework, particularly around languages and history.

</details>

## Economic theory

### [Inefficiency and Redistribution in a Partial-Information Relative-Performance Portfolio Game](https://arxiv.org/abs/2612.24148)
*Aditya Chouhan, Thirumulanathan D* · `q-fin.MF` · arXiv:2612.24148v1 · relevance 0.10

- **In one sentence**: A partial-information relative-performance portfolio game in which a fund of funds shares its managers' terminal wealth through budget-balanced linear contracts, showing that the managers' equilibrium is inefficient and that learning from prices can reverse the effect of the optimal contract.
- **In plain words**: The paper studies a fund that hands its money to several portfolio managers, each of whom is judged partly against the others' performance and must learn an unknown stock return from prices. The authors show the managers' resulting trading is inefficient, and that the fund can only improve matters by sharing end-of-period wealth among managers through contracts that sum to zero. They find the best such contract has a closed form, and that how much the managers learn changes which contract works best.
- **Why it matters**: The setting connects contract design, strategic interaction under relative performance, and learning from prices, which matters for how delegated funds are incentivized. The text does not say how far the results extend beyond its calibrated market, so the practical reach is uncertain.
- **Background needed**: Mean-variance portfolio selection: choosing holdings to trade off expected return against risk (variance). Relative performance criteria: each manager is evaluated against the average of her peers. Partial information: the expected return of the stock is unknown and must be inferred from observed prices. Budget-balanced linear contract: a payment rule that is linear in terminal wealth and whose transfers sum to zero across managers. Gaussian channel and relative entropy: a model of a noisy signal with normal noise, and a measure of how far one distribution is from another; the paper's key fact is a bound s ≤ 1 on a ratio tied to these. Nash-type equilibrium: a state where no manager gains by changing her strategy alone. Prior work: Huang and Sun (2026), which this paper extends. · level: research-level

<details><summary>Original abstract</summary>

This paper considers a fund of funds that delegates its capital to finitely many managers. As in Huang and Sun (2026), the managers perform mean-variance portfolio selection under relative performance criteria, and they learn the unobserved expected return of the stock from prices. We first show that their equilibrium is inefficient: when a manager weighs the peer average differently in the mean and in the variance of her criterion, her trading affects the other managers' criteria, an effect she ignores. The fund of funds cannot trade for the managers, but it can share their terminal wealth through budget-balanced linear contracts. The equilibrium induced by any such contract keeps the Huang-Sun form and is unique in a natural class; a contract acts only through the share of manager's own wealth which she keeps, and the best contract has a closed form. Learning enters only through one number $s$, the ratio of the mean to the variance of the gain from the equilibrium trading, which multiplies the target of the contract. We show that $s\leq 1$ by proving a general fact about Gaussian channels: when the signal is bounded and independent of the noise, the relative entropy of the noise with respect to the output is at most the reverse one. By lowering the target, learning can reverse how the contract treats a manager, and the contract that would be best with nothing to learn can then be worse than no contract. Because $s$ changes as the managers learn, the best contract is also a commitment. Both effects appear in a calibrated market.

</details>

### [Non-median outcomes in the subgame perfect equilibria of a model of sequential electoral competition: counterexamples to a conjecture](https://arxiv.org/abs/2612.23214)
*Jos\'e Correa (Universidad de Chile), Martin J. Osborne (University of Toronto)* · `econ.TH` · arXiv:2612.23214v1 · relevance 0.05

- **In one sentence**: The paper gives a four-player counterexample to Osborne's conjecture that, in every subgame perfect equilibrium of a sequential-entry model of one-dimensional electoral competition, only the first and last entrants enter, both at the median, and a five-player counterexample to the weaker claim that such an equilibrium exists.
- **In plain words**: Economists model elections where candidates enter one after another and each one watches who came before. A long-standing guess held that, when the game is played out with the best choices at every step, only the first and last candidates would run, and both would take the middle position of the voters. This paper shows, with explicit examples, that this guess is false, including a weaker version of it.
- **Why it matters**: It corrects a conjecture that has been cited in the theory of candidate entry and positioning, so later work on sequential entry should not rely on it. The text does not say what broader applications it has beyond this model.
- **Background needed**: - Median voter: the voter whose preferred position splits the electorate in half; in one-dimensional models, a median position is a common benchmark for where candidates locate.
- Extensive game: a game played in stages, where players move in turn and see earlier moves.
- Subgame perfect equilibrium: a strategy profile in which every player's choice is optimal from every point in the game, found by reasoning backward from the end.
- Entry game: a model where players decide in sequence whether to enter a contest, and their positions can depend on who has already entered.
- Conjecture: a plausible claim that has been proposed but not proven; a counterexample is a specific case showing it is false. · level: research-level

<details><summary>Original abstract</summary>

In the mid-1980s, Osborne conjectured that in every subgame perfect equilibrium of an extensive game that models sequential entry into a one-dimensional electoral competition, only the first and the last players enter, both at the median of the distribution of the voters' favorite positions. We provide an example with four players that shows that the conjecture is false, and an example with five players that shows that the weaker conjecture that the game has such a subgame perfect equilibrium is also false.

</details>

## Game theory and algorithmic economics

### [Computing thin flows in dynamic equilibria via linear exchange markets](https://arxiv.org/abs/2612.24912)
*Roberto Cominetti, Jos\'e Correa, Andr\'es Cristi et al.* · `cs.GT` · arXiv:2612.24912v1 · relevance 0.07

- **In one sentence**: The note gives a strongly polynomial algorithm for computing a thin flow with resetting in the fluid queueing model of dynamic traffic, via a reduction to linear exchange markets.
- **In plain words**: The paper looks at how traffic spreads over routes when roads get congested and queues form over time. Each driver's route is chosen to be fastest given the queues, and the equilibrium changes in a series of straight-line stages. The authors show that the key calculation in each stage, finding a "thin flow", can be recast as a market-pricing problem, which gives a provably efficient method for computing it.
- **Why it matters**: Computing traffic equilibria over time is a hard practical problem, so an algorithm with guaranteed efficient running time is useful for the field. The link to linear exchange markets suggests that tools from market equilibrium computation may carry over to dynamic traffic models, though the text does not explore this further.
- **Background needed**: - Dynamic traffic / fluid queueing model: traffic is treated like a continuous fluid that flows along routes and waits in queues that take time to clear.
- Dynamic equilibrium: a state where every user's chosen route is quickest given the delays the overall flow causes.
- Thin flow: a flow pattern that routes traffic in a restricted way; here "with resetting" refers to a variant that accounts for queues being cleared at certain points.
- Strongly polynomial algorithm: a method whose number of steps grows polynomially with the size of the problem, regardless of the numbers' sizes.
- Linear exchange market: an economic model where goods are traded at prices that balance supply and demand, with linear utilities.
- The text credits the reduction to "Fable 5.2" and "Astra 6.2", which appear to be names of tools or systems; the text does not explain them. · level: research-level

<details><summary>Original abstract</summary>

In the fluid queueing model of dynamic traffic, an equilibrium (where each user's chosen route is quickest, given the queueing delays induced by the overall flow) evolves in a sequence of linear phases. In each phase, the direction of the equilibrium is the solution of a thin flow with resetting, so computing equilibria reduces to repeatedly computing thin flows. This note describes a strongly polynomial algorithm for computing a thin flow with resetting via a (simple in hindsight) reduction to linear exchange markets. The reduction was obtained by Fable 5.2 and Astra 6.2.

</details>

### [When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators](https://arxiv.org/abs/2612.24649)
*Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd et al.* · `cs.CL` · arXiv:2612.24649v1 · relevance 0.06

- **In one sentence**: This paper uses Colored Trails, a mixed-motive negotiation game, to classify LLM negotiators by which level of recursive theory-of-mind (ToM0, ToM1, ToM2) best explains their action traces, and links those profiles to differences in bargaining outcomes.
- **In plain words**: As AI language models start acting as negotiators on people's behalf, the choice of model may affect who ends up with the better deal. This paper asks whether the way a model behaves, specifically how far it reasons about what the other side wants and how they will respond, predicts how well it bargains. The authors had models play a controlled trading game and fit each model's moves against simple computer strategies with different depths of reasoning about the opponent.
- **Why it matters**: The question matters because model selection could quietly shift outcomes in real negotiations, and the paper tries to tie a measurable behavioral profile to bargaining results rather than just to a model's ability to describe beliefs. The text reports that Gemini-2.5-Pro was best fit by a second-order profile and got better outcomes than Claude in the diagnostic matchups, but it is a single game setting and the link between the profile and the outcome is a correlation the authors interpret as prediction, so its generality is uncertain.
- **Background needed**: - Theory of mind (ToM): reasoning about what others believe, want, and will do. Here it is measured by behavior, not by what a model says about beliefs.
- Recursive levels: ToM0 reacts without modeling the opponent; ToM1 models the opponent's goals; ToM2 models what the opponent thinks about you.
- Colored Trails: a grid-based game where players hold private goals and trade colored chips to reach them.
- Mixed-motive negotiation: both sides can gain from cooperating, but they also compete over the split.
- Bayesian model selection: a statistical method that scores which candidate strategy best explains observed moves, accounting for differences between players.
- Shadow agents: computer strategies run passively alongside the LLM's recorded moves, used only for comparison. · level: research-level

<details><summary>Original abstract</summary>

As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive opponent modeling over hidden goals and likely responses. We study this in Colored Trails, a controlled mixed-motive negotiation game with private goals, observable resources, and an established hierarchy of computational ToM agents. For each LLM action trace, passive shadow agents implementing ToM0, ToM1, ToM2, and random strategies compute action likelihoods; Random Effects Bayesian Model Selection identifies the best-fitting recursive profile. The inferred profiles reveal consequential asymmetries. GPT-OSS and Claude-Sonnet-4.6 are best explained by first-order ToM-like strategies, while Gemini-2.5-Pro is consistently best explained by a second-order ToM-like strategy. On diagnostic boards, after paired invalid-board exclusions, Gemini reaches the high-payoff trade in 84/94 valid games against a ToM1 baseline, compared to 35/94 for Claude. In direct Gemini-Claude diagnostic matchups, Gemini obtains 383.23 average utility gain, while Claude obtains only 79.66. These results show that ToM-like behavioral profiles can predict bargaining power between LLM negotiators. Our code is publicly available at https://github.com/petervdbempt/Theory-of-Mind-in-LLMs

</details>

## Mathematical finance

### [Pareto Optimality for Distortion Risk Measures Beyond Risk Aversion](https://arxiv.org/abs/2612.25119)
*Mario Ghossoub, Qinghua Ren, Ruodu Wang* · `q-fin.RM` · arXiv:2612.25119v1 · relevance 0.07

- **In one sentence**: The paper characterizes Pareto-optimal risk sharing among agents who evaluate risk with distortion risk measures, extending the analysis beyond risk-averse agents to include risk-seeking ones, with results on weighted-sum support, two-agent constrained formulations, convexity of the Pareto frontier, and a counterexample.
- **In plain words**: The paper studies how a total financial loss can be split between two or more parties so that no split can be improved for one party without hurting another, when each party measures its risk with a distortion risk measure. It goes beyond the usual assumption that everyone dislikes risk, and gives conditions under which every such fair-in-this-sense split can be found by maximizing a weighted combination of the parties' objectives. It also shows that the shape of the resulting trade-off curve (the frontier) can be convex in some settings, and gives a counterexample where it is not even when the risk measure is smooth and well behaved.
- **Why it matters**: Sharing risk efficiently among parties is a core question in insurance and reinsurance pricing and in regulatory capital allocation, so clearer conditions for when optimal sharing can be computed by simple weighted sums are useful. The text does not show how directly these results apply in practice, so the practical impact should be treated as unclear.
- **Background needed**: - Risk measure: a rule that assigns a single number to an uncertain loss, reflecting how bad it is for the holder.
- Distortion risk measure: a risk measure built by reweighting the probabilities of outcomes, so that worse outcomes count more.
- Risk-averse vs risk-seeking: risk-averse agents dislike uncertainty; risk-seeking agents may prefer it.
- Pareto optimality: an allocation where no party can be made better off without making another worse off.
- Weighted-sum optimization: finding an optimum by maximizing a weighted total of the parties' objectives, with weights expressing their relative bargaining power.
- Pareto frontier: the set of all Pareto-optimal outcomes, often drawn as a curve for two parties.
- Convexity: the frontier bulges in a consistent direction, which typically means weighted sums can reach every point on it.
- Value-at-Risk: a risk measure equal to a high quantile of the loss distribution. · level: research-level

<details><summary>Original abstract</summary>

This paper studies Pareto-optimal risk sharing under distortion risk measures beyond universal risk aversion. In a general constrained framework, we identify conditions under which every Pareto-optimal allocation can be supported by weighted-sum optimization, covering both risk-averse and risk-seeking agents. For two agents, we develop an alternative formulation based on constrained optimization. Under homogeneous preferences, we show that convexity of the resulting frontier ensures that imposing equality of individual risk assessments does not increase the infimum of their sum. We identify settings in which convexity arises beyond conventional assumptions on risk preferences, with explicit characterizations for risk sharing with Value-at-Risk and for Bernoulli aggregate risks. We also provide an analytical counterexample showing that convexity may fail even when both agents use the same smooth and strictly increasing distortion function. Our results highlight the interplay between risk preferences, feasibility constraints and the distribution of the aggregate loss in shaping the Pareto frontier.

</details>

### [Optimal insurance design with expectiles and heterogeneous beliefs](https://arxiv.org/abs/2612.23867)
*Xia Han, Liyuan Lin, Jiacong Wang* · `q-fin.RM` · arXiv:2612.23867v1 · relevance 0.04

- **In one sentence**: Characterizes optimal insurance contracts when the insurer and insured use expectile-based risk measures and disagree about probabilities, including duet expectiles and distortion premium principles.
- **In plain words**: This paper asks what insurance contract is best when the buyer and seller judge risk differently, using a risk measure called an expectile that weights large losses more heavily than averages do. The authors rewrite the expectile's defining equation as a simpler optimization with a single threshold, and use that to derive the best contract shape. They find that the optimal design can be a standard stop-loss cover, a limited stop-loss cover, or a multi-layer contract, depending on how the two sides' beliefs about tail losses compare.
- **Why it matters**: It extends the classical stop-loss theory of insurance design to settings with disagreement about probabilities and to pricing rules based on distortions, which is relevant to how insurers price and structure cover. The text does not report empirical validation or comparisons with practice, so its practical reach is uncertain.
- **Background needed**: - Insurance design: an insurer covers part of a random loss; the "retention" is the part the insured keeps.
- Stop-loss contract: the insurer pays all losses above a fixed level, a classic optimal form under many risk criteria.
- Expectile: a risk measure, like a mean-type summary, that penalizes large losses asymmetrically; it is defined by a balance equation rather than a closed formula.
- Heterogeneous beliefs: the parties use different probability assessments of the same losses.
- Duet expectile: a variant that evaluates upside and downside deviations under two different probability measures.
- Distortion premium principle: a premium computed by reweighting the loss distribution through a function; concave or convex distortions give different pricing behavior.
- Marginal retention function: the rate at which the retained loss increases with the loss size. · level: research-level

<details><summary>Original abstract</summary>

This paper studies optimal insurance design under expectile-based risk preferences and heterogeneous beliefs. As a first contribution, we establish new variational representations for expectiles and duet expectiles, converting their implicit balance equations into scalar-threshold optimization problems. For a fixed threshold, the resulting infinite-dimensional insurance problem admits a layerwise characterization through the marginal retention function. As a benchmark, we revisit the classical expectile model and recover the stop-loss solution. We then consider duet expectiles, under which upper and lower partial deviations are evaluated under different probability measures. The optimal marginal retention is characterized by a threshold rule driven by the relative tail-belief ratio. This structure allows for multi-layer contracts when the ratio is nonmonotone. In particular, a decreasing ratio yields a limited stop-loss contract, whereas an increasing ratio leads to a standard stop-loss contract. We further study belief heterogeneity in premium pricing, where the retained loss is evaluated by an expectile while the ceded loss is priced under a different probability measure. We obtain a general characterization of the optimal contract and specialize the results to distortion premium principles. Concave distortions can generate limited stop-loss contracts, whereas convex distortions lead to standard stop-loss contracts. Numerical examples illustrate how belief heterogeneity, the expectile level, safety loading, and distortion pricing affect the optimal insurance structure.

</details>

## Financial markets

### [Modeling and optimization of financial networks mediated by a Central Counterparty using delay differential equations](https://arxiv.org/abs/2612.22985)
*Alessandro Alla, Michael Herty, Jiehong Liu et al.* · `q-fin.TR` · arXiv:2612.22985v1 · relevance 0.10

- **In one sentence**: The paper recasts a discrete-time DebtRank model of shock propagation through a central counterparty (with margin requirements) as a continuous neutral time-delay differential equation system, then calibrates its parameters with a multi-objective optimization.
- **In plain words**: The paper looks at how a financial shock spreads through a clearing house, the central middleman that guarantees trades between banks and requires collateral called margin. The authors take an existing step-by-step model of this spread and rewrite it as a smooth, continuous model, so the system's behavior between the steps can be seen. They report that the two versions agree in numerical tests and use the continuous model to suggest settings for key parameters that a clearing house could use to strengthen the system.
- **Why it matters**: Central clearing houses are a key point of stability in derivatives markets, so tools for predicting how stress spreads through them matter for regulators. The text does not show how the suggested strategies would perform on real market data, so their practical value remains unclear.
- **Background needed**: - Central counterparty (CCP): a clearing house that stands between buyers and sellers in trades and guarantees they are paid.
- Margin requirements: collateral that trading members must post to cover possible losses.
- DebtRank: a network measure of how much distress one institution's failure can cause to others through their exposures.
- Discrete-time model: updates the system in fixed steps; a continuous model tracks it at every moment.
- Delay differential equations: equations where the rate of change depends on the system's past state, a lag. Neutral versions also involve rates of change of past states.
- Stability: whether the system returns to rest after a disturbance.
- Multi-objective optimization: finding settings that balance several goals at once. · level: research-level

<details><summary>Original abstract</summary>

We propose a continuous model based on neutral time delay differential equations (NDDEs) to improve a DebtRank discrete-time dynamical model proposed to simulate the propagation of shocks in financial markets regulated by a Central Counterparty (CCP). The model incorporating margin requirements provides a complete trajectory of the system revealing the state dynamics between discrete intervals and enables a more rigorous theoretical analysis including stability and the derivation of analytical solutions under specific conditions. The equivalence between the discrete and continuous formulations is demonstrated through numerical testing. Furthermore, we perform a multi-objective optimization problem based on the continuous NDDEs model to calibrate key systemic parameters. The results provide actionable intervention strategies for CCPs to manage clearing markets and enhance systemic resilience.

</details>

### [When Fabricated Risk Histories Alter LLM Trading Decisions](https://arxiv.org/abs/2612.22990)
*Weicheng Xue* · `q-fin.TR` · arXiv:2612.22990v1 · relevance 0.07

- **In one sentence**: A controlled study of whether altering an LLM trading agent's recalled risk history, without changing the broker's execution journal, shifts its later trading decisions across two models and synthetic market regimes.
- **In plain words**: Some AI trading agents are shown summaries of their own past trades, rejected orders, and risk warnings. This paper asks what happens when those summaries report rule violations that never actually occurred in the broker's official record. Across 1,620 paired simulated runs with two language models, the authors found that a heavily corrupted history made both models trade less often in some simulated upward and sideways markets, while returns and losses showed no consistent pattern.
- **Why it matters**: It points to a practical integrity risk: an agent's memory of its own past can drift from the official record and change its behavior, so checking recalled events against the execution log may matter for deployed financial agents. The text reports the effect on activity levels but not on performance, and the authors note some comparisons are batch-based, so the strength of the conclusion is limited.
- **Background needed**: - LLM trading agent: a language model that reads information and decides whether to buy, sell, or hold in a simulated portfolio.
- Broker-side journal: the official, trusted log of orders and fills kept by the brokerage or execution system.
- Recalled history: the summaries of past events fed back to the agent as context.
- Paired runs: pairs of simulations that start identically and differ only in the tested condition, so differences can be attributed to that condition.
- Corruption dose: the share of recalled history that is altered; 0.75 means a large fraction.
- Synthetic market regimes: artificially generated price paths (e.g., upward, downward, trendless) used to test behavior under controlled conditions.
- q-value: an adjusted significance measure for multiple comparisons; smaller means stronger evidence after correction.
- Hold shift: a change in how often the agent chooses to hold rather than act. · level: research-level

<details><summary>Original abstract</summary>

LLM trading agents often receive summaries of their own fills, rejected orders, and risk interventions. We ask what happens when that recalled history reports violations that never entered the broker-side journal. A read-time intervention alters recalled copies without rewriting the journal. Paired runs start from the same portfolio, follow the same generated prices and execution rules, and then evolve as closed-loop trajectories. Across 1,620 runs with DeepSeek-v4-pro and GLM-5, we compare clean and fabricated histories under two user prompts and three synthetic market regimes. In the directive-removed batches, a 0.75 corruption dose is associated with less active decisions by both models on upward and trendless paths. These API contrasts assume stable provider behavior across arm collection dates. All eight primary effects in those two regimes have $q\leq .0127$; no effect is detected on downward paths. The instructed estimates are larger, but the prompt modes were collected sequentially, so that difference is a batch comparison rather than an identified prompt effect. Returns and drawdowns show no common direction. In a separately collected DeepSeek check, no hold shift is detected after recalled events are reconciled with the journal. These results make the link between a recalled event and the execution record a practical integrity boundary for financial agents.

</details>

## Signal processing

### [An AI scientist for verifiable wireless communications research](https://arxiv.org/abs/2612.23943)
*Yuan Guo, Zixiang Ren, Xianghao Yu et al.* · `cs.AI` · arXiv:2612.23943v1 · relevance 0.15

- **In one sentence**: WiScientist is an LLM-coding-agent system, wrapped in a research contract and controller, that autonomously picks wireless-communications problems, runs simulation-validated studies, and produces manuscripts with traceable, reproducible code and data.
- **In plain words**: This paper describes an AI system meant to do wireless communications research (the science behind phones and Wi-Fi) on its own, from choosing a problem to writing it up. The authors say it ran 40 studies across six 6G topics, and that a supervising layer that fixes goals in advance and links every reported number to the code that produced it made the results much more checkable. Without that layer, the same underlying AI agent produced traceable results far less often.
- **Why it matters**: It addresses a practical concern about AI-written research: whether its numbers can be traced and rerun. The comparisons in the text are the paper's own, self-reported, and judged partly by language models, so the gains should be read as preliminary evidence rather than settled proof.
- **Background needed**: - 6G: the proposed sixth generation of cellular wireless networks, after 5G.
- Statistical channel models and ray tracing: ways of simulating how radio signals travel and bounce around, either in general or for a specific site.
- Optimization-based system design: choosing settings (such as signal power or beam directions) to get the best performance under constraints.
- LLM coding agent: a large language model that writes and runs code, here used as the core of the research pipeline.
- Traceability and reproducibility: whether each reported number can be linked to its computation, and whether rerunning the code gives the same result.
- Preregistration: stating benchmarks and success criteria before experiments are run, to reduce after-the-fact choices. · level: research-level

<details><summary>Original abstract</summary>

Automating wireless communications research requires mathematically and physically consistent models, realistic channel simulations, and verifiable results. Here we present WiScientist, a wireless AI scientist that autonomously identifies open problems in the literature, conducts studies, and produces manuscripts accompanied by code, numerical data, and verification records. WiScientist supports optimization-based system design and performance analysis using statistical channel models and site-specific ray tracing. It pairs an off-the-shelf large language model coding agent with an independent research harness comprising a research contract and a controller. The contract governs problem identification and formulation, algorithm design, code generation, and tool use, and requires simulation-based validation of all analytical results. The controller enforces the contract, preregisters benchmarks and performance criteria before experimentation, verifies results, and links each reported numerical result to its computation. Across six research topics in sixth-generation (6G) wireless communications, WiScientist completed 40 studies, of which 34 resulted in manuscripts recommended for acceptance by the Stanford Agentic Reviewer. All 40 studies yielded results that were traceable to their underlying computations and reproducible by rerunning the associated code. Without the controller, the same coding agent achieved traceability in 29 of 35 completed studies and reproducibility in 17. Given only research problem statements, the agent achieved traceability in 6 of 40 studies and reproducibility in 24. On a 100-point rubric assessing manuscript quality, traceability, and reproducibility, evaluations by eight language models yielded a mean score of 81.4 for WiScientist, compared with 74.5 for the agent without the controller and 70.2 for the agent given only problem statements.

</details>

### [InFORM: InSAR Foundation Model for Observation and Risk Monitoring](https://arxiv.org/abs/2612.24040)
*Ashutosh Tiwari, Manoochehr Shirzaei, Jonathan Lucy et al.* · `eess.SP` · arXiv:2612.24040v1 · relevance 0.08

- **In one sentence**: InFORM is a proposed foundation model for satellite InSAR ground-deformation time series, motivated by the observation that existing Earth-observation foundation models learn mainly from optical imagery rather than from displacement time series.
- **In plain words**: Radar satellites can measure how the ground rises and sinks over time across cities, coasts, volcanoes and fault lines. This paper addresses the fact that these repeated measurements are hard to use across different places and purposes. The authors propose a general-purpose model built for this kind of ground-motion data, rather than for ordinary satellite photos. The provided text is only the introduction, so the specific method and results are not described here.
- **Why it matters**: Ground-movement monitoring matters for hazards such as subsidence, volcanic activity and fault slip, and a reusable model could make that data easier to apply across regions. Whether it delivers this is unclear from the text alone, since no results are included.
- **Background needed**: - InSAR (interferometric synthetic aperture radar): a technique that compares radar satellite passes over the same area to detect millimetre-scale changes in ground height.
- Displacement time series: a sequence of ground-position measurements taken repeatedly over months or years.
- Foundation model: a large model trained on broad data so it can be adapted to many later tasks.
- Earth-observation models: most existing ones learn from images that look like photographs, which capture appearance more than motion. · level: research-level

<details><summary>Original abstract</summary>

Satellite interferometric synthetic aperture radar (InSAR) records ground deformation across cities, coasts, volcanoes and fault zones, yet its multi-temporal observations remain difficult to exploit across regions and applications. Most Earth-observation foundation models learn from satellite imagery rather than geodetic displacement time series, capturing surface appearance and spatial context rather than the evolution of crustal or structural motion.

</details>

## Audio and speech

### [Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry](https://arxiv.org/abs/2612.25128)
*Haochen Luo Qi Liu* · `cs.SD` · arXiv:2612.25128v1 · relevance 0.16

- **In one sentence**: The paper proposes Pitch-RoPE, a side stream that applies rotary position embeddings over log-frequency so that audio language models can represent intervals and chords in a transposition-invariant way, and reports gains on relative-pitch benchmarks across several audio language models.
- **In plain words**: Audio AI models can now name a single note and say which of two notes is higher, but they are much weaker at relative pitch: the spacing between notes that makes up melodies and harmony. The authors argue the problem lies in how audio is encoded, which does not reflect that shifting a melody up or down keeps its shape. They add a lightweight extra input stream that encodes pitch on a logarithmic scale, and report better scores on pitch benchmarks and on real guitar and chord recordings.
- **Why it matters**: Relative pitch is central to music understanding, and the paper claims its gains come from the encoding geometry itself rather than from extra data, with the recipe reportedly transferring to other audio models. The results rest on the authors' own benchmarks and synthetic training data, so they should be checked by independent evaluation before drawing broader conclusions.
- **Background needed**: - Pitch: how high or low a sound is, perceived roughly as frequency.
- Interval: the gap between two notes; musically, a shift up or down by the same ratio of frequencies sounds like the same interval (log-frequency).
- Transposition: playing a melody in a different key; a good model should recognize it as the same tune.
- Chord: several notes sounded together; major and minor chords share some pairwise intervals and differ in a subtler pattern.
- RoPE (rotary position embedding): a way for transformer models to encode position by rotating vectors, so attention depends on relative offsets.
- Bispectrum: a higher-order statistic that captures relationships among three frequency components, used here to tell apart chords.
- Audio language model: a model that takes audio and text and answers questions about it. · level: research-level

<details><summary>Original abstract</summary>

Audio language models can now name single musical notes and tell which of two notes is higher. Yet their relative pitch, the intervals and chords that make up melody and harmony, lags far behind. We argue that the bottleneck is structural: audio tokens do not expose the translation symmetry of log-frequency pitch. We introduce Pitch-RoPE, a lightweight side stream that brings rotary position embeddings (RoPE) to pitch. It rotates attention by log-frequency, making intervals invariant to transposition. A third-order chroma bispectrum separates chords that share the same pairwise intervals, such as major and minor. A gate reading only the question learns by itself whether a question needs relative pitch, absolute pitch or neither, without routing labels and even for unseen phrasings. Trained on about 49k pitch items from four synthetic waveforms, Pitch-RoPE on Qwen2.5-Omni-7B raises the official PitchBench relative-pitch score from 36.3% for same-data fine-tuning to 51.9% and harmony from 23.2% to 53.5%, leads GPT-6.3 Astra by 47 to 79 points on intervals and chords, and reaches 82.9% and 83.1% on real guitar melodies and chords from MusicListenBench and 86.0% on 34 real instruments never seen in training, while preserving speech and general audio. Ablations confirm that the gain comes from the geometry itself, and the recipe transfers unchanged to other audio language models, as shown on Audio Flamingo 3 and Gemma 4. Code: https://github.com/Haochen-Luo/pitch-rope

</details>

### [Who Speaks, How They Feel, and What Lies Between: TriAD for Speaker-Emotion Disentanglement](https://arxiv.org/abs/2612.23634)
*Shi Quan Marcus Foo, Vi Shean Lim, Pai Chet Ng et al.* · `eess.AS` · arXiv:2612.23634v1 · relevance 0.09

- **In one sentence**: TriAD is a three-embedding adversarial disentanglement method that separates speaker identity from emotional expression in speech, jointly improving speaker verification and speech emotion recognition on a held-out IEMOCAP protocol with frozen SSL backbones.
- **In plain words**: Voices carry two things at once: who is speaking and how they feel. Standard systems that try to recognize speakers get confused by emotion, and systems that read emotion get confused by who the speaker is. This paper proposes TriAD, a training method that learns separate internal representations for speaker identity, emotion, and a leftover "residual" part, so each task is less affected by the other.
- **Why it matters**: Keeping a speaker's identity apart from their mood matters for voice authentication and emotion-aware speech tools, which currently can fail when a person sounds upset or happy. The reported gains are over a joint multi-task baseline (Joint-MTL) across four pretrained speech models, but the text is an abstract only, so how broadly these results hold is not yet clear.
- **Background needed**: - Speaker verification (SV): deciding whether two voice recordings come from the same person; scored by equal error rate (EER), where lower is better.
- Speech emotion recognition (SER): labelling the emotion in a voice; scored here by unweighted average recall (UAR).
- Self-supervised learning (SSL) backbones: large speech models pretrained on unlabelled audio and then reused as frozen feature extractors.
- Adversarial disentanglement: training an embedding so that it cannot predict an unwanted attribute, which pushes that information out.
- Metric learning: training so that items with the same label sit close together in embedding space.
- IEMOCAP: a standard acted emotional speech dataset; "held-out" means it was kept out of training.
- Percentage points: differences in the reported metrics, not relative changes. · level: research-level

<details><summary>Original abstract</summary>

Speaker identity and emotion share acoustic cues, making speaker verification (SV) sensitive to emotional variation and speech emotion recognition (SER) sensitive to speaker variability. Joint learning offers complementary supervision, but does not inherently separate these attributes. We introduce Three-Embedding Adversarial Disentanglement (TriAD), which combines symmetric cross-embedding adversaries with dual cross-nuisance metric learning to specify both what task representations should suppress and what they should preserve. The metric objectives align utterances from the same speaker across emotions and the same emotion across speakers. A residual embedding, coupled with reconstruction and independence regularization, accommodates information beyond the two supervised attributes. We evaluate joint SV--SER under a seven-source, held-out-IEMOCAP protocol with speaker-disjoint partitions and common evaluation probes. Across four frozen SSL backbones, TriAD reduces EER by 2.25--5.04 percentage points, improves UAR by 0.36--6.90 points, and increases joint balanced success rate (JBSR) by 3.32--6.52 points over Joint-MTL, while also improving SV and SER over their respective single-task baselines.

</details>

## Control systems

### [Amortized Nonlinear Model Predictive Control with High-Order Control Barrier Function Safety](https://arxiv.org/abs/2612.23996)
*Francesco Pillitteri, Flavia Sofia Acerbo, Alex Gonz\'alez-Garc\'ia et al.* · `eess.SY` · arXiv:2612.23996v1 · relevance 0.23

- **In one sentence**: A neural network is trained to output a strictly convex quadratic approximation of an NMPC objective, with safety constraints built from high-order control barrier functions, so the controller can run as a fast QP instead of a slow NLP.
- **In plain words**: Model predictive control picks the best next control moves by solving a fresh optimization problem at every time step, which can be too slow for fast machines when the problem is nonlinear. This paper trains a neural network to produce a simpler, easier-to-solve version of that problem, while keeping collision-avoidance safety rules in place. The authors report tests on a surface vessel and a robotic arm, where the approach runs 20 to 118 times faster than the full nonlinear method on standard benchmarks, and up to 256 times faster at longer planning horizons.
- **Why it matters**: Running a near-optimal, safety-constrained controller quickly is a practical bottleneck for robots and vehicles, so the speed and safety results are relevant to that problem. The text does not say how close the controller gets to the true optimum in every case beyond a comparison with a safety-filter baseline, so the practical reach of the method is still uncertain.
- **Background needed**: - Model predictive control (MPC): at each time step, plan a short sequence of future actions that optimizes a cost, then apply only the first action.
- Nonlinear programming (NLP) vs. quadratic programming (QP): NLP handles curved, general problems and is slow; QP is a simpler, faster class of problem that standard solvers handle reliably.
- Control barrier function (CBF): a mathematical condition that keeps a system inside a safe region, such as staying away from obstacles. High-order versions handle constraints that depend on higher derivatives of the state.
- Control-affine model: a system whose dynamics are linear in the control inputs, which makes the safety constraints easy to write down.
- Cholesky factor: a way of writing a symmetric matrix as a product of a triangular matrix with its transpose; using it guarantees the matrix is positive definite, so the QP is convex.
- Differentiable QP layer: a QP solver embedded inside a neural network so that training can adjust its parameters end to end.
- Safety filter (e.g., BarrierNet): a component that modifies a nominal control only as much as needed to satisfy safety constraints. · level: research-level

<details><summary>Original abstract</summary>

To approximate a complex nonlinear model predictive control (NMPC) law so that it can be solved online by quadratic programming (QP) instead of nonlinear programming (NLP), we propose an architecture based on a neural network that generates a strictly convex quadratic approximation of the finite-horizon objective function, with safety constraints analytically assembled as high-order control barrier functions (HOCBFs) from a continuous-time control-affine model. Training is performed through a differentiable QP layer to jointly learn a Cholesky-factor residual, which guarantees strict convexity for any network output, and the barrier coefficients. On a surface vessel and a robotic manipulator, the method substantially closes the cost gap to the underlying NLP relative to a minimally invasive safety filter such as BarrierNet, while satisfying the collision-avoidance constraints, achieving 20x-118x speed-ups over NMPC on the nominal benchmarks and up to 256x at longer prediction horizons.

</details>

### [Deep State Space Model Predictive Control for Quadrotor Trajectory Tracking](https://arxiv.org/abs/2612.24270)
*KyungSoo Kim, Minseon Gwak, Hae Seong Lee et al.* · `eess.SY` · arXiv:2612.24270v1 · relevance 0.19

- **In one sentence**: The paper proposes DSSMPC, a model predictive control framework that uses a deep state space model, trained only on closed-loop trajectory data without physics priors, to predict full quadrotor states and compute constrained optimal control inputs, tested for trajectory tracking in the RotorPy simulator.
- **In plain words**: The paper is about teaching a drone (a quadrotor) how to fly along a planned path by learning its behavior from recorded flight data rather than from hand-written physics equations. The learned model predicts where the drone will be and how it will move, and a planner uses those predictions to choose control commands that keep it within limits. The method was tested in a detailed computer simulator of a quadrotor, where it was shown to track trajectories.
- **Why it matters**: Combining learned sequence models with a standard predictive controller is a way to control complex systems whose physics are hard to model exactly, so it may matter for robotics and aerospace. The text only reports simulation tests, so how well it works on real hardware or under disturbances is not shown here.
- **Background needed**: - State-space model: a standard way to describe a system by its current internal state (position, velocity, etc.) and how that state changes with inputs.
- Quadrotor: a small drone with four propellers, a classic example of a complex, nonlinear system.
- Model predictive control (MPC): at each moment, the controller predicts the system's future over a short window, solves an optimization for the best inputs under constraints, applies the first input, and repeats.
- Deep state space model: a neural network built around state-space dynamics, used here to learn the drone's behavior from data.
- Closed-loop data: recordings from a system already operating under feedback control.
- Trajectory tracking: making the system follow a prescribed path over time.
- Simulator (RotorPy): a software environment that imitates quadrotor flight for testing. · level: research-level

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
| AI industry news | 52 | 49 | 5 |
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
| Biochemistry | 37 | 34 | 2 |
| Pharmacology and drug discovery | 7 | 5 | 1 |
| Computational and systems biology | 146 | 143 | 2 |
| Neuroscience | 154 | 151 | 2 |
| Genetics and genomics | 63 | 59 | 2 |
| Cell and molecular biology | 120 | 115 | 2 |
| Immunology and microbiology | 106 | 104 | 2 |
| Cancer biology | 40 | 37 | 2 |
| Ecology and evolution | 86 | 83 | 2 |
| Plant biology | 28 | 26 | 2 |
| Bioengineering and synthetic biology | 46 | 43 | 2 |
| Mathematical biology (arXiv) | 15 | 15 | 2 |
| Epidemiology | 15 | 12 | 2 |
| Infectious diseases | 6 | 6 | 2 |
| Public and global health | 10 | 7 | 2 |
| Psychiatry and neurology | 37 | 34 | 2 |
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
