# Research digest · 2026-12-16
<!-- {% raw %} -->

New papers posted from about 2026-12-15 to 2026-12-16 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Lean Mean Tracing Machines: Continuous Validation of the Confidential Consortium Framework](https://arxiv.org/abs/2612.24719)** (Systems and networking): The paper looks at how to check that a complex system spread across many computers behaves correctly. The authors take an open-source platform for trustworthy cloud applications and write mathematical models of its core protocols, then use AI agents to produce formal proofs that those models have the properties they want. They also compare the running software's logs against the models, and they report this effort uncovered seven bugs that earlier verification work had missed.
- **[Counting elliptic curves over Q by conductor](https://arxiv.org/abs/2612.24983)** (Number theory): The paper is about counting elliptic curves, which are a specific kind of smooth curve defined by cubic equations with rational coefficients. Each curve has a "conductor," a whole number that acts as a kind of complexity score, and the authors ask roughly how many such curves have a score below a given size X. Their main point is that a known inequality in number theory, Vojta's truncated height inequality, which the text says OpenAI has announced a proof of, implies a precise formula for this count.
- **[CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation](https://arxiv.org/abs/2612.23656)** (Reinforcement learning): Robots and other learning systems often have little data from the setting they actually care about, but plenty of data from a somewhat different setting. Mixing the two can mislead the learner, because the same action can lead to different outcomes in each. This paper proposes CrossDICE, a method that adjusts the borrowed data in a way built into the learning goal itself, and reports that it outperforms existing methods on a range of benchmark tests.

## Probability

### [A Necessary Stochastic Maximum Principle for Coupled Forward-Backward Stochastic Differential Equations with Semi-Markovian Switching](https://arxiv.org/abs/2612.23616)
*Hailing Dong, Yuanzhuo Song, Chuoyuan Tang* · `math.OC` · arXiv:2612.23616v1 · relevance 0.24

- **In one sentence**: Derives a necessary stochastic maximum principle for coupled forward-backward SDEs driven by a finite-state semi-Markov switching process with a convex control domain, including new semimartingale decompositions, a martingale representation theorem, and well-posedness of the resulting BSDEs.
- **In plain words**: This paper studies optimal control for random systems whose behavior switches between a finite set of states, where the time spent in each state and the next state can depend on each other. The authors build the mathematical tools needed for this setting, such as ways to split the switching process into a predictable part and a random fluctuation part. They use these tools to prove a necessary condition that any optimal control must satisfy.
- **Why it matters**: Switching models of this kind appear in areas such as finance and engineering, where regime changes do not follow a simple memoryless clock. The paper extends a more standard Markov-switching theory to the broader semi-Markov case; its practical reach beyond the theory is not discussed in the text.
- **Background needed**: - Stochastic differential equations: equations whose change over time includes random noise, modeled by Brownian motion.
- Forward-backward SDEs (FBSDEs): systems where one equation runs forward in time and a linked one runs backward from a terminal condition.
- Maximum principle: a necessary condition for optimal control, analogous to first-order conditions in calculus of variations.
- Semi-Markov process: a random process that jumps between states, where the waiting time in a state may depend on the state and on the next state, unlike a plain Markov process with exponential waiting times.
- Markov renewal process: the underlying process that records jump times and the states visited.
- Semimartingale decomposition: splitting a random process into a drift-like part and a martingale (fair-game fluctuation) part.
- Martingale representation: expressing a random quantity as a stochastic integral against the driving noises.
- Filtration: the record of information available up to each time. · level: research-level

<details><summary>Original abstract</summary>

This paper establishes a necessary stochastic maximum principle for coupled forward-backward stochastic differential equations with finite-state semi-Markov switching and a convex control domain. The switching process is constructed from a Markov renewal process with a general kernel, allowing dependence between the holding time and the next state conditional on the current state. New semimartingale decompositions of the semi-Markov process and its transition-counting processes are derived. A martingale representation theorem under the filtration jointly generated by the semi-Markov process and an independent Brownian motion is given by these compensated counting processes. This representation enables a standard formulation of backward stochastic differential equations in this filtration, for which well-posedness is established. These results provide the foundation for the variational analysis underlying the necessary stochastic maximum principle.

</details>

### [Mean-field limits and fluctuations for nonlinear Hawkes systems with intensity-dependent class switching](https://arxiv.org/abs/2612.24447)
*Linyu Bai, Yujie Ma, Qingshan Yang* · `math.PR` · arXiv:2612.24447v1 · relevance 0.18

- **In one sentence**: Establishes a mean-field limit, propagation of chaos, and a functional central limit theorem for nonlinear Hawkes processes with finitely many latent classes whose switching rates depend on each particle's event intensity, with the limiting fluctuations described by a linear stochastic Volterra equation.
- **In plain words**: The paper studies large systems of randomly firing "particles" (such as users posting online) that each belong to one of a few hidden classes, and that can switch class at rates depending on how active they currently are. It shows that as the number of particles grows, the system settles into a predictable average behaviour, and it describes the random fluctuations around that average. The authors also apply the model to MathOverflow posting data and report that tracking dynamic class membership helps prediction.
- **Why it matters**: The text claims a central limit theorem for this class-switching setting and an explicit resolvent formula for the extra kernel term coming from class switching, which makes the fluctuation behaviour precise. Its relevance to wider applications (for example social or neural event data) is suggested by the MathOverflow example, but the text does not establish broader impact.
- **Background needed**: - Hawkes process: a model where each event temporarily raises the chance of further events, used for self-exciting data such as posts, trades or neuron spikes.
- Intensity: the instantaneous rate at which events happen, given the past.
- Mean-field limit: the behaviour of a large interacting system approximated by a single typical particle interacting with the average.
- Propagation of chaos: as the system grows, particles become nearly independent of one another in the limit.
- Empirical measure: the distribution of the particles' states, computed from the sample.
- Central limit theorem (functional): the scaled random fluctuations of the system converge to a Gaussian (bell-curve) random process.
- Stochastic Volterra equation: an equation with memory, where the present depends on an integral over the past, weighted by a kernel.
- Resolvent: a tool that converts a memory kernel into a formula for how the system responds to perturbations. · level: research-level

<details><summary>Original abstract</summary>

We study mean-field interacting nonlinear Hawkes processes in which each particle carries a latent class taking values in a finite set. Class-transition rates depend on the particle's event intensity, while the current class modulates the baseline input and the classes of both interacting particles at past event times determine the interaction weights. Under suitable regularity assumptions, we establish a unique self-consistent mean-field limit, quantitative propagation of chaos and convergence of the joint empirical path measure. Our main result is a functional central limit theorem for class-specific empirical mean counts. The limiting Gaussian process solves a linear stochastic Volterra equation. Using a backward value functional, we identify the additional kernel term arising from the response of class switching to intensity perturbations and derive an explicit resolvent representation. Numerical experiments and an application to MathOverflow illustrate the theoretical approximations and the predictive value of dynamic class membership.

</details>

## Differential geometry

### [Homogeneous Lorentzian four-manifolds and Lie groups](https://arxiv.org/abs/2612.24917)
*E. Garc\'ia-R\'io, I. Guti\'errez-Rodr\'iguez, R. Rodr\'iguez-Gigirey et al.* · `math.DG` · arXiv:2612.24917v1 · relevance 0.26

- **In one sentence**: The paper classifies four-dimensional homogeneous Lorentzian manifolds, showing each is locally symmetric, a Lorentzian Lie group, a homogeneous plane wave, or a non-reductive homogeneous space, and uses this to finish the classification of non-trivial conformally Einstein ones.
- **In plain words**: The paper studies four-dimensional curved spaces with one time and three space directions, the kind of geometry used in general relativity, that look the same at every point. The authors show that every such space falls into one of four families. They then use this sorting to complete a list of which of these spaces can be rescaled to become Einstein spaces.
- **Why it matters**: It completes a classification problem for a specific, well-defined class of spaces, which is the kind of result that closes out a line of earlier work. The text does not say what wider applications it has; its link to general relativity is only implied by the Lorentzian setting.
- **Background needed**: - Manifold: a curved space that locally looks like flat space, here of dimension four.
- Lorentzian metric: a way of measuring distance with one time direction and three space directions, as in relativity.
- Homogeneous: the geometry looks identical from every point, so symmetries act transitively.
- Lie group: a continuous group of symmetries, with a smooth multiplication; a Lorentzian Lie group carries such a structure compatible with the metric.
- Locally symmetric: the curvature is unchanged as you move around the space.
- Plane wave: a special curved spacetime model with a particular symmetric form.
- Non-reductive homogeneous space: a symmetric-type quotient where the symmetry group does not split neatly, a technical case.
- Conformally Einstein: the metric can be rescaled by a smooth factor so that the result satisfies Einstein's field equations in vacuum-like form. · level: research-level

<details><summary>Original abstract</summary>

We show that every four-dimensional homogeneous Lorentzian manifold is either locally symmetric or locally isometric to a Lorentzian Lie group, a homogeneous plane wave or a non-reductive homogeneous space. As an application, we complete the classification of non-trivial conformally Einstein homogeneous Lorentzian four-manifolds.

</details>

### [A sandbox for infinite dimensional Riemannian geometry](https://arxiv.org/abs/2612.24465)
*Sylvain Arguillere, Martin Bauer, Sadashige Ishida et al.* · `math.DG` · arXiv:2612.24465v1 · relevance 0.20

- **In one sentence**: The paper introduces a family of diagonal Sobolev metrics on Sobolev sequence spaces, inspired by a metric of Magnani and Tiberio, as a simple testbed for studying geodesics, geodesic distance and curvature in infinite-dimensional Riemannian geometry.
- **In plain words**: Ordinary geometry studies curved spaces such as surfaces, where the shortest path between two points and the way space bends are well understood. This paper looks at the infinite-dimensional version, where each "point" is an entire sequence of numbers, and some surprising behaviours are known only from complicated examples. The authors build a deliberately simple family of such spaces so these behaviours can be studied side by side.
- **Why it matters**: Several behaviours that set infinite-dimensional geometry apart from the finite-dimensional case have so far appeared only in technical, scattered examples. A single simple model in which they can be compared may make their relations easier to see. The text does not claim specific applications, so the broader connections remain unclear from this abstract alone.
- **Background needed**: - Riemannian metric: a rule for measuring lengths and angles in a curved space, which defines shortest paths (geodesics) and distances.
- Geodesic: the locally shortest path between two points, the curved-space analogue of a straight line.
- Curvature: a measure of how a space bends away from being flat.
- Infinite-dimensional space: a space needing infinitely many coordinates to specify a point, such as a sequence of numbers or a function.
- Sobolev space: a space of functions whose smoothness is measured by how their derivatives behave in an averaged sense.
- Diagonal metric: a metric in which each coordinate is measured independently, which keeps the calculations manageable. · level: research-level

<details><summary>Original abstract</summary>

Many phenomena that distinguish infinite-dimensional Riemannian geometry from the finite-dimensional theory are known only through technically involved examples spread across different settings. This article presents a simple sandbox in which these phenomena can be studied in a unified manner. Inspired by a Riemannian metric introduced by Magnani and Tiberio, we introduce a family of diagonal Sobolev metrics on Sobolev sequence spaces. This family is sufficiently general to model different behaviors of geodesics, geodesic distance, and curvature. The central motivation of this article is not the study of a particular geometry tied to a specific application but the introduction of a simple framework for investigating these phenomena, making their relations to one another transparent.

</details>

## Partial differential equations

### [Dispersion for the wave equation outside a general strictly convex obstacle in R^3 - with Dirichlet or Neumann boundary conditions](https://arxiv.org/abs/2612.24927)
*Oana Ivanovici* · `math.AP` · arXiv:2612.24927v1 · relevance 0.20

- **In one sentence**: The paper proves frequency-localized dispersive (pointwise decay) estimates for the 3D wave equation outside a smooth strictly convex obstacle under Dirichlet boundary conditions, and a free-space dispersive estimate for Neumann conditions that yields global Strichartz estimates without loss.
- **In plain words**: The paper studies how waves spread out after bouncing around an obstacle, such as a ball, in three-dimensional space. It is about how quickly the wave's strength fades at a given point as time passes. The authors prove a decay estimate that holds for all source and observation points and all times, and for Neumann boundary conditions they obtain a sharper version that gives Strichartz-type bounds with no loss for all finite pairs on a critical line.
- **Why it matters**: Earlier work by Smith and Sogge left the question of pointwise decay open for this setting, so the result addresses a known gap. The text does not say how far the Neumann results extend beyond the stated Strichartz consequences, so the broader impact is uncertain.
- **Background needed**: - Wave equation: a PDE describing how waves (sound, light, vibrations) propagate in space over time.
- Obstacle (strictly convex): a smooth, rounded body such as a ball; waves scatter around it.
- Boundary conditions: rules on the obstacle's surface. Dirichlet fixes the wave to zero there; Neumann fixes its normal derivative (rate of change perpendicular to the surface).
- Dispersive estimate: a bound showing the wave's amplitude decays as time grows.
- Strichartz estimates: bounds on the wave's size measured in mixed space-time norms, used in nonlinear wave analysis.
- Frequency localization: restricting attention to waves with a narrow band of oscillation speeds.
- Critical line 1/p+1/q=1/2: a specific family of exponent pairs in the Strichartz estimates. · level: research-level

<details><summary>Original abstract</summary>

We consider the wave equation outside a smooth strictly convex obstacle in dimension three. The Strichartz estimates of Smith and Sogge for the Dirichlet problem left open the question of pointwise decay in this setting. We prove the frequency-localized estimate uniformly in the source and observation points and for all times. We also obtain the free-space dispersive estimate for the Neumann problem. For Neumann waves this yields global Strichartz estimates without loss, including all finite pairs on the critical line 1/p+1/q=1/2.

</details>

### [An Elementary Derivation of the Fundamental Solution of the Wave Equation in All Dimensions](https://arxiv.org/abs/2612.23578)
*Ming Yang, Xiao-Liu Wang* · `math.AP` · arXiv:2612.23578v1 · relevance 0.15

- **In one sentence**: The paper gives a self-contained, calculus-only derivation of the fundamental solution of the wave equation in every integer dimension, using spherical coordinates in Fourier space, exponential regularization, and the complex power function.
- **In plain words**: The wave equation describes how waves such as sound or light spread out from a point. This paper shows how to find the basic building-block solution of that equation (the response to a single sharp impulse) in any whole-number number of dimensions, using only ideas from single-variable calculus. It also explains the familiar difference between odd and even dimensions: in odd dimensions a wave front is sharp, while in even dimensions a trailing wake remains.
- **Why it matters**: The text claims the standard route to this result needs heavier tools (Bessel functions, distributions, radial transforms), and this paper aims to avoid them, which may make the topic accessible to students. The text does not say whether the approach yields new results beyond a pedagogical simplification, so its wider significance is unclear from the excerpt alone.
- **Background needed**: - Wave equation: a partial differential equation describing how disturbances propagate through space and time.
- Fundamental solution: the response of the equation to a single point impulse, from which other solutions can be built.
- Dimension: the number of independent spatial coordinates (1D, 2D, 3D, and so on).
- Fourier transform: a way of rewriting a function in terms of frequencies; spherical coordinates are used in this frequency space.
- Dirac delta: an idealized point impulse, approximated by a sequence of narrow, tall functions.
- Regularization: adding a small damping factor so that integrals converge, then taking it to zero.
- Complex power function: raising a complex number to a non-integer power, which can be single-valued or have a branch cut.
- Huygens' principle: the idea that wave signals are sharp in some dimensions and leave a tail in others. · level: intermediate

<details><summary>Original abstract</summary>

We give an elementary, self-contained derivation of the fundamental solution for the wave equation in every integer dimension. The argument uses only single-variable calculus: spherical coordinates in Fourier space, exponential regularization, and the complex power function. Huygens' principle---sharp wavefronts in odd dimensions, wakes in even ones---is seen to arise from the single-valuedness or branching of $z^{(n-1)/2}$, because the exponent $(n-1)/2$ is an integer when $n$ is odd and a half-integer when $n$ is even (Figure~\ref{fig:branch}). No Bessel functions, special-function identities, the theory of tempered distributions, or radial transform formulas are needed; the only limiting processes used are the classical approximate identities for the Dirac delta, and the passage to the limit is justified by explicit elementary estimates.

</details>

## Harmonic analysis

### [Rough Oscillatory Singular Integrals](https://arxiv.org/abs/2612.23089)
*Laith Hawawsheh, Ahmad Al-Salman, Yibiao Pan* · `math.CA` · arXiv:2612.23089v1 · relevance 0.22

- **In one sentence**: The paper gives a complete L^p boundedness characterization, for 1<p<∞, of oscillatory singular integrals with polynomial phase, mean-zero rough kernel Ω in L log L, and a radial factor h satisfying only an averaged integrability condition.
- **In plain words**: The paper studies a type of averaging operator that smears a function over nearby points while spinning each contribution by a fast phase, where the kernel may be quite irregular. The question is for which sizes of input the output stays bounded in the standard L^p measure of size. The abstract claims a full answer for every p strictly between 1 and infinity, with a bound that does not depend on the polynomial's coefficients but may depend on its degree.
- **Why it matters**: Such operators sit at the meeting point of harmonic analysis, oscillatory integrals and singular integrals, so a complete answer under weak regularity assumptions is a useful reference point for later work. Its connection to applications beyond this field is not stated in the text, so I am unsure of wider relevance.
- **Background needed**: - L^p spaces: functions whose p-th power is integrable; boundedness means the output's size is controlled by the input's size.
- Singular integral operator: an integral against a kernel that blows up at the origin, typically with cancellation (mean zero).
- Oscillatory factor e^{iP(x,y)}: a complex phase given by a polynomial, which makes integrals cancel strongly.
- L log L: a slightly stronger than integrable condition on the kernel's roughness along the unit sphere.
- Radial function h: depends only on distance |x-y|; the condition here is an averaged size bound, weaker than pointwise bounds.
- Degree of a polynomial: the highest total power of its variables; the bound may depend on this but not on coefficients. · level: research-level

<details><summary>Original abstract</summary>

Let $P$ be a real polynomial on $\mathbb{R}^{n}\times \mathbb{R}^{n}$, let $% \Omega \in L\log L$ have mean zero, and let $h$ be a radial function satisfying only the averaged integrability condition $\sup_{R>0}R^{-1}% \int_{0}^{R}|h(t)|^{\gamma }\,dt<\infty $ for some $\gamma >1$. We provide a complete solution of the $L^{p}(\mathbb{R}^{n})$ boundedness problem for the oscillatory singular integral $T_{P,\Omega ,h}f(x)=\int_{\mathbb{R}^{n}}e^{iP(x,y)}\,\frac{h(|x-y|)\,\Omega (x-y)}{|x-y|^{n}}\,f(y)\,dy$ for all $1<p<\infty $, with a bound independent of the coefficients of $P$ but possibly depending on its degree.

</details>

### [Persistence and shadowing for linear operators](https://arxiv.org/abs/2612.23589)
*C. A. Morales, H. Villavicencio* · `math.FA` · arXiv:2612.23589v1 · relevance 0.16

- **In one sentence**: The paper studies persistence, shadowing and L-shadowing for linear operators on Banach and Hilbert spaces, proving non-persistence results for expansive and equicontinuous operators and equivalences between shadowing notions.
- **In plain words**: The paper is about how stable a rule for moving points around (a linear operator, which is a kind of transformation of a space of vectors) remains when you nudge it slightly. It is about whether small errors in following the rule can always be matched by a nearby true orbit. The authors show that certain classes of such operators fail this kind of robustness, and that some of the robustness properties are equivalent to each other.
- **Why it matters**: The results sort out which dynamical systems keep their behaviour under small perturbations, a question central to the theory of stability in dynamics. The text gives no wider applications, so its connections beyond this area are unclear from the abstract alone.
- **Background needed**: - A linear operator: a rule that maps vectors in a space to vectors, preserving addition and scaling.
- Banach space: a complete normed vector space, a standard setting for infinite-dimensional analysis; Hilbert space is a special case with an inner product.
- Expansive operator: one where nearby distinct orbits eventually separate by a fixed amount.
- Equicontinuous operator: iterates of the operator are uniformly well-behaved, so nearby points stay nearby under all iterates.
- Persistence (Lewowicz): a system stays robust when small perturbations of the rule are applied; shadowing: every approximate orbit (with small errors at each step) is close to a true orbit.
- Normal operator: an operator that commutes with its adjoint, a well-studied class in Hilbert space.
- Topological stability: robustness of the system's qualitative structure under small changes. · level: research-level

<details><summary>Original abstract</summary>

We prove that an expansive linear operator on an infinite-dimensional Banach space is not persistent in the sense of Lewowicz \cite{l}. The same holds for an equicontinuous linear operator on any Banach space. We show that shadowing and $L$-shadowing are equivalent for linear operators and that strong persistence implies both properties. No normal operator on an infinite-dimensional Hilbert space is strongly persistent. We also compare persistence with topological stability and shadowing on closed smooth manifolds and Banach spaces.

</details>

## Complex analysis

### [Entire curves on surfaces of general type](https://arxiv.org/abs/2612.24584)
*Bin Guo, Lei Hou, Song-Yan Xie* · `math.CV` · arXiv:2612.24584v1 · relevance 0.07

- **In one sentence**: The paper claims a proof of the Green–Griffiths–Lang conjecture for smooth complex projective surfaces of general type, showing that the images of all nonconstant entire curves lie in a finite union of rational and elliptic curves.
- **In plain words**: The paper is about how smooth curved surfaces of a certain complicated type can contain "entire curves," which are unbounded sheets of complex numbers that stretch across the whole plane without ending. The authors show that for these surfaces, all such curves are confined to a finite list of simple special curves. The text also sketches a method, based on lifting and averaging small disks into a family of leaves of a foliation, that is used along the way.
- **Why it matters**: Entire curves on algebraic surfaces are a central question in complex geometry and Diophantine-type problems, and the Green–Griffiths–Lang conjecture has been a long-standing target. The excerpt gives only the abstract-level outline, so its full significance and the strength of the argument can't be judged from this text alone.
- **Background needed**: - Complex projective surface: a two-dimensional complex geometric object defined by polynomial equations, viewed as a compact space.
- Surface of general type: a surface whose canonical bundle is large, roughly meaning it is as "complicated" as typical surfaces get in the classification.
- Entire curve: a holomorphic map from the whole complex plane into the surface; a curve that never ends.
- Green–Griffiths–Lang conjecture: a predicted restriction saying entire curves on general-type varieties should lie in a proper subvariety (a smaller special set).
- Foliation and leaves: a decomposition of a space into families of parallel-like one-dimensional sheets called leaves.
- Zariski dense: not contained in any proper algebraic subset; the opposite of being confined to a special curve.
- Circular mean and log norm: averages over circles of the size of a vector's logarithm, used to measure growth. · level: research-level

<details><summary>Original abstract</summary>

We prove the Green--Griffiths--Lang conjecture for smooth complex projective surfaces of general type. The images of all nonconstant entire curves form a finite union of rational and elliptic curves. From a Zariski dense entire curve we would obtain, by lifting and averaging disks, a measured family of leaves of a foliation. Almost every marked point would lie on a leaf biholomorphic to $\mathbb{C}$, with disk area asymptotic to a positive multiple of the radius. A parallel flag would force the circular mean of the log norm of every nonzero parallel normal vector to grow at least linearly. For one such vector, comparison with nearby leaves makes even the mean of the positive part sublinear along dyadic radii.

</details>

### [Density of Ideals and the Topological Hilbert Nullstellensatz in Hardy Spaces](https://arxiv.org/abs/2612.24605)
*Shuyan Chen, Kunyu Guo, Kai Wang* · `math.FA` · arXiv:2612.24605v1 · relevance 0.07

- **In one sentence**: The paper characterizes when finitely generated ideals of holomorphic functions are dense in the Hardy space H^2 of a finite product of strongly pseudoconvex domains with real-analytic boundary, and settles the Douglas–Paulsen conjecture for polydiscs and unit balls.
- **In plain words**: The paper studies a family of function spaces on certain bounded regions in complex space. For a set of functions that are smooth across the region, it asks when the collection of all their combinations can get arbitrarily close to every function in the space. The authors show this happens exactly when the functions have no common zero inside the region.
- **Why it matters**: The result settles a long-standing question, the Douglas–Paulsen conjecture, in the cases of polydiscs and unit balls, as the text states. It is a precise statement that links whether functions share zeros to whether they generate dense subspaces, which is a topic of interest in operator theory and complex analysis; the broader connections are not spelled out in the text.
- **Background needed**: - Holomorphic function: a complex-valued function of several complex variables that is differentiable in the complex sense; it is smooth and well behaved.
- Hardy space H^2: a space of holomorphic functions on a region with a norm built from boundary values; closeness is measured in this norm.
- Ideal: a set of functions closed under addition and multiplication by any holomorphic function; "generated by finitely many functions" means all combinations of those functions with holomorphic coefficients.
- Dense: every function in the space can be approximated arbitrarily closely by members of the ideal.
- Common zero: a point inside the region where all the generating functions vanish at once.
- Strongly pseudoconvex domain: a bounded region with a boundary curved in a convex-like way in the complex sense; polydiscs and balls are examples.
- Real-analytic boundary: the boundary is described by functions that can be expanded in power series, i.e. it is very smooth.
- Douglas–Paulsen conjecture: a named open question from operator theory about density of ideals in these spaces, stated in the source literature and not defined in the text. · level: research-level

<details><summary>Original abstract</summary>

We study the density of ideals in the Hardy space $H^2(\Omega)$, where $\Omega$ is a finite product of bounded strongly pseudoconvex domains with real-analytic boundaries. We prove that an ideal of $A^\infty(\Omega)$ generated by finitely many functions holomorphic on a neighborhood of $\overline{\Omega}$ is dense in $H^2(\Omega)$ if and only if its generators have no common zero in $\Omega$. As a consequence, we settle the Douglas--Paulsen conjecture for polydiscs and unit balls of arbitrary dimension.

</details>

## Operator algebras and spectral theory

### [Automatic maximality of subdiagonal algebras](https://arxiv.org/abs/2612.23100)
*Guoxing Ji* · `math.OA` · arXiv:2612.23100v1 · relevance 0.24

- **In one sentence**: The paper proves that every σ-weakly closed subdiagonal algebra inside a von Neumann algebra, relative to a faithful normal conditional expectation, is automatically maximal.
- **In plain words**: This is a result in abstract operator theory, a branch of pure mathematics about collections of bounded operators on a Hilbert space. The authors study a special kind of subalgebra, called a subdiagonal algebra, that sits inside a larger algebra and is tied to it by a averaging-type map. They show that such a subalgebra cannot be enlarged without breaking its defining properties, so it is already as big as it can be.
- **Why it matters**: Maximality results clarify the structure of these algebras, which are analogues of triangular matrices in an infinite-dimensional setting. The text is a short abstract only, so its wider significance and any connections to other areas are not stated and I cannot judge them from it.
- **Background needed**: - Von Neumann algebra: a closed algebra of bounded operators on a Hilbert space, the infinite-dimensional analogue of matrix algebras.
- Subalgebra: a smaller algebra contained in a larger one, closed under addition, multiplication and scaling.
- Subdiagonal algebra: a subalgebra that behaves like upper-triangular matrices, defined using a conditional expectation.
- Conditional expectation: a map that averages an algebra onto a smaller piece while preserving its structure.
- Faithful normal: technical conditions meaning the map loses no information and respects limits of operators.
- σ-weakly closed: closed under a particular notion of limit for operators.
- Maximal: no strictly larger subdiagonal algebra exists inside the ambient algebra with the same properties. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathcal M$ be a von Neumann algebra and $\mathfrak A$ a $\sigma$-weakly closed subdiagonal algebra of $\mathcal M$ with respect to a faithful normal conditional expectation $\Phi$. We prove that $\mathfrak A$ is automatically maximal.

</details>

### [Hyperreflexivity and tensor products](https://arxiv.org/abs/2612.23201)
*G. K. Eleftherakis* · `math.OA` · arXiv:2612.23201v1 · relevance 0.22

- **In one sentence**: The paper studies how hyperreflexivity and complete hyperreflexivity behave under weak* closed spatial tensor products, proving stability results for tensoring with abelian von Neumann algebras and injective von Neumann algebras, a converse in the separable maximal abelian case, and an example of a non-hyperreflexive weak* closure of an increasing union of hyperreflexive dual operator algebras.
- **In plain words**: The paper is about a property of collections of bounded operators (linear maps on a Hilbert space) that says, roughly, an operator can be approximated well by simple "local" pieces. The authors ask whether this property survives when you combine two such collections through a tensor product, a standard way of building a larger system from two smaller ones. They show it does in several important cases, and they also build an example where a limit of nice objects fails to have the property.
- **Why it matters**: Tensor products are a basic construction, so knowing when a structural property is preserved clarifies which operator algebras are well behaved. The counterexample, showing that taking a weak* closure of a growing family can lose the property, is a useful caution; its wider significance beyond this subfield is not stated in the text.
- **Background needed**: - Operator algebra: a closed algebra of bounded operators on a Hilbert space, here studied with the weak* topology.
- Von Neumann algebra: a weak* closed, self-adjoint operator algebra containing the identity.
- Abelian (maximal abelian) algebra: a commutative algebra of operators; maximal abelian means no larger commutative one contains it.
- Injective von Neumann algebra: a class of von Neumann algebras with a strong extension property, used here as a hypothesis.
- Hyperreflexivity: a property comparing an operator-space's invariant subspaces or distance-to-subspace behaviour; the constant measures how strong the property is.
- Complete hyperreflexivity: a matrix-level (operator space) version of hyperreflexivity.
- Spatial tensor product: the standard way to combine two operator spaces acting on Hilbert spaces, then take the weak* closure. · level: research-level

<details><summary>Original abstract</summary>

We investigate the behaviour of hyperreflexivity and complete hyperreflexivity under the formation of weak* closed spatial tensor products. We show that the tensor product of an abelian von Neumann algebra M and a hyperreflexive operator space X is hyperreflexive, with hyperreflexivity constant at most k(X) + 4. In the case where M is a separably acting maximal abelian selfadjoint algebra and X is a separably acting dual operator algebra, we establish the converse implication. Furthermore, we prove that the tensor product of an injective von Neumann algebra and a completely hyperreflexive operator space is completely hyperreflexive, and obtain an estimate for its complete hyperreflexivity constant. Finally, we construct an increasing sequence of hyperreflexive dual operator algebras with uniformly bounded hyperreflexivity constants whose union has a non-hyperreflexive weak* closure.

</details>

## Algebra

### [Commutative post-Lie algebra structures on solvable Lie algebras with naturally graded filiform nilradical](https://arxiv.org/abs/2612.24972)
*Zohida Raxmatova* · `math.RA` · arXiv:2612.24972v1 · relevance 0.24

- **In one sentence**: Classifies commutative post-Lie algebra structures on complex solvable Lie algebras whose nilradicals are naturally graded filiform Lie algebras of two types, covering nine families and their derivation algebras.
- **In plain words**: This paper is about a precise kind of algebraic structure that can be placed on certain families of mathematical objects called Lie algebras, which describe continuous symmetries. The author studies nine families of such objects and works out, by explicit calculation, all the ways this extra structure can be put on them. The main finding is that in most cases the structures form a single continuous parameter family, with a few special cases allowing larger families, including some that are not nilpotent.
- **Why it matters**: The text presents a complete classification for these specific families, including a count of isomorphism classes for each. Its relevance beyond this area of algebra is not stated in the text, so the wider significance is unclear.
- **Background needed**: - Lie algebra: an algebraic structure with a bracket operation that encodes infinitesimal symmetries of smooth shapes or transformations.
- Solvable Lie algebra: one that can be built up step by step from abelian (commuting) pieces.
- Nilradical: the largest nilpotent ideal inside a solvable Lie algebra, a core part of its structure.
- Filiform, naturally graded: a specific, highly constrained type of nilpotent Lie algebra with a standard grading.
- Derivation algebra: the set of structure-preserving linear maps of an algebra, used to measure its symmetries.
- Post-Lie algebra: an algebraic structure combining a Lie bracket with a second product, arising in areas such as numerical integration and operator theory.
- Commutative (CPA) structure: a post-Lie structure whose extra product is symmetric.
- Isomorphism class: a grouping of structures that are equivalent after renaming the basis. · level: research-level

<details><summary>Original abstract</summary>

We study commutative post-Lie algebra structures (CPA structures) on complex solvable Lie algebras whose nilradicals are naturally graded filiform Lie algebras of two types. We consider nine families of such algebras and determine their full derivation algebras through explicit computations. Using these results, we classify all CPA structures on each family and describe their isomorphism classes. In most cases, the structures form a one-parameter family and take values in the centre of the nilradical. We also identify exceptional cases that admit larger families of CPA structures, including non-nilpotent structures. Finally, we show that each algebra of these families has finitely many isomorphism classes of CPA structures and determine their numbers.

</details>

### [$C_4$-freeness of enhanced power graphs of finite groups](https://arxiv.org/abs/2612.24221)
*Daniela Bubboloni, Francesco Fumagalli, Cheryl Praeger* · `math.GR` · arXiv:2612.24221v1 · relevance 0.17

- **In one sentence**: The paper characterises which finite nonabelian simple groups have an enhanced power graph with no induced 4-cycle (C4-free).
- **In plain words**: This paper studies a network built from a group, a set of symmetries in algebra, where each element is linked to others when they generate the same cyclic (repeating) subgroup. It asks which of the basic building-block groups, the non-abelian simple groups, produce a network with no "square" pattern of four elements linked in a loop with no shortcut. The authors give a full list of those groups.</plain>
<parameter name="why">The result is a classification within a specific area of algebraic graph theory, so its main audience is specialists in group theory and graphs. The text does not say how it connects to wider applications, so any broader significance is unclear from this summary alone.
- **Background needed**: - Group: a set with an operation (like combining rotations) that follows simple rules.
- Cyclic subgroup: the set of powers of one element, repeating like a clock.
- Graph: dots (vertices) joined by lines (edges).
- Enhanced power graph: vertices are the group's elements; two are joined if they lie in a common cyclic subgroup.
- Induced 4-cycle: four vertices joined in a closed loop of four with no extra cross-links among them.
- Simple group: a group with no nontrivial proper normal subgroups; non-abelian means the order of combining matters.
- Classification: a complete list of all groups with a given property. · level: research-level

<details><summary>Original abstract</summary>

The enhanced power graph, $\mathcal{E}(G)$, of a group $G$ has vertex set $G$ and two elements are adjacent if they generate a cyclic subgroup. We characterise the finite nonabelian simple groups $G$ whose enhanced power graph is $C_4$-free, namely it has no induced $4$-cycles.

</details>

## Representation theory

### [The Aganagic-Frenkel-Okounkov Conjecture at Irrational Levels](https://arxiv.org/abs/2612.23968)
*Tomoyuki Arakawa, Hao Li* · `math.QA` · arXiv:2612.23968v1 · relevance 0.23

- **In one sentence**: The paper proves the braided tensor category version of the Aganagic-Frenkel-Okounkov conjecture for all simple Lie algebras at irrational levels, via Drinfeld-Sokolov reduction relating Kazhdan-Lusztig categories to tensor categories of W-algebra modules.
- **In plain words**: This paper is about a precise correspondence between two mathematical structures built from symmetry objects (Lie algebras) and their related "reduced" versions (W-algebras). The author(s) prove that, when the level parameter is not a rational number, a standard reduction procedure gives a braided tensor equivalence between the two sides, as conjectured by Aganagic, Frenkel and Okounkov. The text also describes the resulting simple modules, their fusion rules and a modified braiding.
- **Why it matters**: It settles a known conjecture in the irrational-level case for all simple Lie algebras, and it links representation theory of Lie algebras to W-algebras, a topic with ties to conformal field theory and the physics of the original conjecture. The abstract does not say more about wider applications, so the broader significance is not established from this text alone.
- **Background needed**: - Lie algebra: a mathematical model of continuous symmetry, and its representations describe how it acts on vector spaces.
- Level k: a fixed number attached to the algebra in certain quantum-physics-style constructions; here it is a complex number that is not rational.
- Tensor category: a collection of mathematical objects that can be combined (like multiplying), with rules for how they combine.
- Braided: the combining rules allow exchanging two objects in a consistent way, similar to braiding strands.
- Drinfeld-Sokolov reduction: a procedure that turns a Lie algebra at a given level into a smaller, related algebra called a W-algebra.
- Kazhdan-Lusztig category: a specific category of representations of a Lie algebra at a given level.
- Fusion rules: rules describing how simple objects combine into sums of simple objects.
- Verma module, Weyl module, C1-cofinite: standard technical classes of representations; the reader need only know they are well-behaved families of modules. · level: research-level

<details><summary>Original abstract</summary>

Let $\bar{\mathfrak g}$ be a finite-dimensional simple Lie algebra and $k\in\mathbb C\setminus\mathbb Q$. We prove the braided tensor category version of the Aganagic-Frenkel-Okounkov conjecture at irrational levels for all simple Lie algebras. More precisely, we show that Drinfeld-Sokolov reduction induces a braided tensor equivalence between the Kazhdan-Lusztig category of $\bar{\mathfrak g}$ at level $k$ and the tensor category generated by the reductions of its Weyl modules. Our proof establishes several structural results for $C_1$-cofinite modules over the principal $\mathcal W$-algebra $\mathcal W^k(\bar{\mathfrak g})$. We show that the simple modules $T_{\lambda,\check\mu}$, parametrized by dominant integral weights and coweights, are the maximal $C_1$-cofinite quotients of their Verma modules. We prove that the category of finite direct sums of these modules is a semisimple rigid braided tensor category and determine its fusion rules in terms of the tensor product multiplicities of $\bar{\mathfrak g}$ and its Langlands dual. We further describe this category as a tensor product of two Kazhdan-Lusztig categories, with an explicit bicharacter correction to the braiding, and characterize the integral level shifts for which the corresponding braided tensor equivalence exists.

</details>

### [Wakimoto realization and screening operators for affine vertex superalgebras](https://arxiv.org/abs/2612.24305)
*Naoki Genra, Takumi Iwane, Shigenori Nakatsuka* · `math.RT` · arXiv:2612.24305v1 · relevance 0.13

- **In one sentence**: The paper gives a uniform Wakimoto realization of universal affine vertex superalgebras for basic classical simple Lie superalgebras, builds Wakimoto modules and simple-root screening operators for any triangular decomposition, and shows that at generic levels the image of the realization equals the intersection of the screening kernels.
- **In plain words**: This paper is about a symmetry-based algebraic structure called an affine vertex superalgebra, a "super" extension of the objects used in two-dimensional conformal field theory. The authors build a uniform description of these structures, the Wakimoto realization, using simpler building blocks that are called screening operators. They show that, for generic (non-special) values of the level parameter, the realization is exactly the set of elements annihilated by those screening operators.
- **Why it matters**: Wakimoto realizations and screening operators are standard tools for analysing affine vertex algebras, so extending them to the super setting makes these tools available for a wider family of algebras. The text does not state specific applications, so any connection beyond this extension is not established here.
- **Background needed**: - Lie (super)algebra: a symmetry structure, with "super" meaning it also has anticommuting, odd-type elements alongside ordinary ones.
- Affine vertex (super)algebra: an infinite-dimensional algebra built from a Lie superalgebra and a level parameter, used in two-dimensional conformal field theory.
- Level: a fixed number labelling the algebra; "generic" means it avoids a set of special exceptional values.
- Triangular decomposition: a way of splitting a Lie superalgebra into positive, negative and Cartan parts.
- Simple roots: the basic building-block directions of the root system.
- Screening operator: an operator whose common kernel cuts out a realization of the algebra inside simpler free-field objects.
- Wakimoto module: a module built from free fields (bosons and fermions) that realizes the algebra.
- Flag supervariety: a geometric space underlying the construction. · level: research-level

<details><summary>Original abstract</summary>

We give a uniform construction of Wakimoto realizations of universal affine vertex superalgebras associated with basic classical simple Lie superalgebras. Our construction is based on the chiralization of differential operator realizations arising from the geometry of flag supervarieties. For an arbitrary choice of a triangular decomposition, we construct a family of Wakimoto modules and the corresponding screening operators associated with the simple roots. We further show that, at generic levels, the image of the Wakimoto realization coincides with the intersection of the kernels of these screening operators. These results extend the theory of Wakimoto realizations and screening operators for affine vertex algebras to the super setting.

</details>

## Number theory

### [Counting elliptic curves over Q by conductor](https://arxiv.org/abs/2612.24983)
*Keunyoung Jeong, Gyeongwon Oh, Junyeoung Park* · `math.NT` · arXiv:2612.24983v1 · relevance 0.29

- **In one sentence**: Using Vojta's truncated height inequality (which the text says OpenAI has announced a proof of), the paper derives an asymptotic count of Q-isomorphism classes of elliptic curves with conductor below X, namely cX^{5/6} plus an error term O(X^{7/9+ε}).
- **In plain words**: The paper is about counting elliptic curves, which are a specific kind of smooth curve defined by cubic equations with rational coefficients. Each curve has a "conductor," a whole number that acts as a kind of complexity score, and the authors ask roughly how many such curves have a score below a given size X. Their main point is that a known inequality in number theory, Vojta's truncated height inequality, which the text says OpenAI has announced a proof of, implies a precise formula for this count.
- **Why it matters**: Counting curves by conductor is a basic question in arithmetic geometry, and the result shows a link between a deep inequality and an explicit counting asymptotic. The text itself is short and does not discuss wider consequences, so the significance beyond this counting question is not established here.
- **Background needed**: - Elliptic curve: a smooth cubic curve over the rational numbers, studied in number theory and cryptography.
- Q-isomorphism class: treating two curves as the same if one can be transformed into the other by rational changes of coordinates.
- Conductor: a positive integer attached to each elliptic curve that measures how "arithmetically complicated" it is; smaller means simpler.
- Asymptotic formula: an expression that describes how a count grows as X becomes large, here cX^{5/6}, with an error term of smaller order.
- Height inequality (Vojta's): a bound relating the size of rational points or curves to geometric quantities; a truncated version is a weaker, more usable form.
- Big-O notation: O(X^{7/9+ε}) means the error is bounded by a constant times X^{7/9+ε} for any small ε > 0.
- The text relies on an announced, not yet verified in this text, proof of the inequality; the dependence on that announcement should be kept in mind. · level: research-level

<details><summary>Original abstract</summary>

We observe that Vojta's truncated height inequality, a proof of which has recently been announced by OpenAI, implies an asymptotic formula for the number of $\mathbb{Q}$-isomorphism classes of elliptic curves of conductor less than $X$. More precisely, this number is $cX^{5/6}+O_\epsilon(X^{7/9+\epsilon})$ for every $\epsilon>0$, where $c$ is an explicit positive constant.

</details>

### [Sign changes of Kloosterman sums](https://arxiv.org/abs/2612.24239)
*Kaisa Matom\"aki, Ping Xi* · `math.NT` · arXiv:2612.24239v1 · relevance 0.20

- **In one sentence**: The paper shows that Kloosterman sums Kl(1,n) take both positive and negative signs for at least of order X/log X square-free n in (X,2X] having at most three prime factors, using a beta-sieve set-up and new equidistribution estimates.
- **In plain words**: The paper studies a number-theoretic quantity called a Kloosterman sum, evaluated at whole numbers n. It asks how often this quantity is positive and how often it is negative, restricted to numbers with few prime factors. The authors prove that both signs occur for a sizeable collection of such numbers, at least of order X divided by log X among those up to size X.
- **Why it matters**: Knowing how often a sum like this changes sign is a question about how randomly its values are spread around zero. The text does not claim a broader consequence, and it only says the new sieve set-up simplifies an argument that earlier work did with a different method.
- **Background needed**: - Integers: whole numbers; square-free means no prime squared divides the number.
- Prime factors: the primes that multiply together to give a number; "at most 3" means it is a product of up to three primes.
- Kloosterman sum Kl(1,n): a specific sum of roots of unity (complex numbers on a circle) over residues mod n; its values are real numbers that can be positive or negative.
- Sieve method: a counting technique that filters integers by divisibility to isolate those with few prime factors.
- Beta-sieve vs Selberg's sieve: two variants of such filters; the paper uses the beta-sieve.
- Equidistribution: the property that values are spread evenly across a range, here used to control the sums.
- Notation: X/log X is the typical count scale, with log X the natural logarithm of X; "≫" means "at least a constant times". · level: research-level

<details><summary>Original abstract</summary>

We prove that there exist $\gg X/\log X$ square-free integers $n\in (X,2X]$ such that the Kloosterman sum $\mathrm{Kl}(1,n)$ is positive (or respectively negative) and $n$ has at most 3 prime factors. In the proof we use a sieve method to detect products of at most three primes, and estimate the resulting sums using vertical equidistribution results for Kloosterman sums. The main difference compared to previous works on the topic is our different sieve set-up. In particular we use the $\beta$-sieve while all the previous works used Selberg's sieve. The use of the more combinatorial $\beta$-sieve simplifies the argument and allows us to take more advantage of the equidistribution results. In addition to introducing the new sieve set-up, we also prove and use new equidistribution estimates.

</details>

## Algebraic geometry

### [The elliptic Hall algebra and quarter turns on compactified Jacobians](https://arxiv.org/abs/2612.24393)
*Niccol\`o Giacomini* · `math.AG` · arXiv:2612.24393v1 · relevance 0.22

- **In one sentence**: The paper proposes a precise link between a Fourier–Mukai autoequivalence (Arinkin's kernel sheaf) on the derived category of relative compactified Jacobians and a 90-degree rotation automorphism of the elliptic Hall algebra, conjecturally realized by a categorical action, and proves the statements over the locus of smooth curves.
- **In plain words**: This is a research paper in algebraic geometry about two different kinds of symmetry that appear in the study of curves and their associated geometric spaces (compactified Jacobians). The author proposes that a certain geometric transformation and an algebraic rotation of a set of generators are two faces of the same structure. The main claims are stated precisely, and the paper proves them in the case of smooth curves; the general case is left as a conjecture according to the text.
- **Why it matters**: The text presents this as a proposed relation between two symmetries, with a conjectured categorical action and a proof only over smooth curves, so its full scope is not established here. It connects to the elliptic Hall algebra and Hecke–Wilson-type compatibility, areas linked to broader programs in representation theory and geometry, though the text itself does not spell out those wider consequences.
- **Background needed**: - Algebraic curves: solution sets of polynomial equations, here treated as geometric objects.
- Jacobian of a curve: a space parametrizing certain line bundles (roughly, ways of attaching data to points of the curve); compactified Jacobians add boundary points for singular curves.
- Derived category: a refined bookkeeping framework for sheaves (families of algebraic data over a space) that tracks higher-order information.
- Fourier–Mukai autoequivalence: a structure-preserving transformation of the derived category, defined by integrating against a kernel object.
- Arinkin's sheaf: a specific kernel object from arXiv:1001.3868 that defines the transformation.
- Elliptic Hall algebra: an algebra of operators with generators indexed by lattice points, linked to elliptic curves and special functions.
- Categorical action: a way of letting an algebra act through functors on derived categories, a higher-level version of a linear representation.
- Hecke–Wilson compatibility: a consistency condition relating operators to Wilson-type data; the text names it but does not define it. · level: research-level

<details><summary>Original abstract</summary>

This paper proposes a precise relation between two different symmetries. On the one hand we have a Fourier--Mukai autoequivalence of the derived category of relative compactified Jacobians whose kernel object is Arinkin's sheaf arXiv:1001.3868. On the other hand we have an automorphism of the elliptic Hall algebra $\mathbb{E}$ induced by a $90$ degree rotation of a particular set of generators. We define operators on the derived category of relative compactified Jacobians which conjecturally induce a categorical action of $\mathbb{E}$. This action is expected to intertwine the aforementioned symmetries under a generalized Hecke--Wilson compatibility. We give precise formulations of these statements and we prove them over the locus of smooth curves.

</details>

### [Beyond Oort's conjecture I: Dimension of moduli of abelian varieties with extra automorphisms](https://arxiv.org/abs/2612.24293)
*Ryosuke Shimada, Teppei Takamatsu* · `math.AG` · arXiv:2612.24293v1 · relevance 0.18

- **In one sentence**: The paper computes the dimensions of the loci of principally polarized abelian varieties over the algebraic closure of a finite field, with automorphism group larger than {±1}, and of the corresponding supersingular part, for every genus g ≥ 2 and every prime p.
- **In plain words**: This work studies the space of all shapes of a certain family of geometric objects (abelian varieties, which are higher-dimensional analogues of donut-like tori) over a finite-field setting. It asks how large the set of such objects is when we remove the generic ones, which have only the trivial symmetries {±1}. The text states that the authors determine these sizes for every dimension g at least 2 and every prime p.
- **Why it matters**: The question refines a classical problem (Oort's conjecture) about how special objects with extra symmetry sit inside the moduli space, so it matters to specialists in the field. The excerpt gives only the abstract, so I cannot say how the results are used elsewhere.
- **Background needed**: - Abelian variety: a higher-dimensional generalization of an elliptic curve, a geometric object with a group structure.
- Moduli space A_g: the space parametrizing principally polarized abelian varieties of dimension g.
- Dimension of a space: roughly, how many independent parameters are needed to describe its points.
- Automorphism group: the set of symmetries of an object; {±1} is the generic case here.
- Supersingular locus: a special, small subset of the moduli space with unusually high symmetry, defined in characteristic p.
- Finite field and prime p: the arithmetic setting in which the objects are considered. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathscr A_g$ be the moduli space of $g$-dimensional principally polarized abelian varieties over $\overline{\mathbb F}_p$. Let $V$ be the open locus in $\mathscr A_g$ where the automorphism group is $\{\pm1\}$. Let $\mathscr S_g$ be the supersingular locus in $\mathscr A_g$. We determine the dimensions of $\mathscr A_g\setminus V$ and $\mathscr S_g\setminus V$ for every $g\geq2$ and every prime $p$.

</details>

## Topology

### [Renormalization Group Flow in Persistent Homology](https://arxiv.org/abs/2612.24768)
*Jeff Murugan* · `hep-th` · arXiv:2612.24768v1 · relevance 0.14

- **In one sentence**: The paper builds a renormalisation-group-style flow on the space of persistence diagrams, in which filtration scales contract and short-lived features are removed, and defines a persistent entropy as a monotone c-function along that flow.
- **In plain words**: Topological data analysis looks for shapes in data that stay visible across many zoom levels, and physicists use a similar idea, the renormalisation group, to study how systems look when viewed at coarser scales. This paper links the two by defining a process that repeatedly coarse-grains persistence diagrams, removing short-lived features and keeping the long-lived ones. The author reports that this gives a dynamical picture, a measure of disorder called persistent entropy that changes monotonically, and power-law fixed points with an exponent tied to the persistent-homology fractal dimension.
- **Why it matters**: It offers a formal bridge between a data-analysis criterion (persistence across scales) and a central idea from physics, which could suggest new tools for classifying datasets. The text gives only the abstract-level claims, so how general or practically useful the framework is remains unclear from this text alone.
- **Background needed**: - Persistent homology: a method that tracks holes and loops in data as a scale parameter grows, recording how long each feature lasts (its persistence).
- Persistence diagram: a plot where each feature is a point; points far from the diagonal are long-lived.
- Renormalisation group: a physics framework for how a system's description changes when small-scale detail is averaged out.
- Fixed point and c-function: a fixed point is a state the flow no longer changes; a c-function is a quantity that moves in one direction along the flow and is constant only at fixed points.
- Power law: a relationship where one quantity scales as a fixed power of another; the exponent here is called a critical exponent. · level: research-level

<details><summary>Original abstract</summary>

In topological data analysis, a feature is considered meaningful if it persists across scales. In physics, this same criterion is encoded in the renormalisation group (RG). In this article, we make this correspondence precise by constructing an RG flow on the space of persistence diagrams, under which filtration scales contract and short-lived features are decimated. Persistence thereby acquires a dynamical meaning in that long-lived features are exactly those that survive course-graining, and the full RG apparatus follows quite naturally. We also define a persistent entropy and identify it as a genuine c-function. It is monotonic along the flow and stationary precisely at fixed points. The non-trivial fixed points are power-law persistence measures whose exponent is the persistent-homology fractal dimension, here recast as a critical exponent, with anomalous decay of total persistence as a computable signature. Datasets thus organise into universality classes according to the topology that coarse-graining cannot destroy.

</details>

### [Absolutely exotic fillings of 3-manifolds](https://arxiv.org/abs/2612.23757)
*Rustam Sadykov* · `math.GT` · arXiv:2612.23757v1 · relevance 0.11

- **In one sentence**: The paper shows that every nonempty closed orientable 3-manifold bounds infinitely many pairwise nondiffeomorphic compact connected orientable smooth 4-manifolds that are homeomorphic relative to the boundary, and gives n+1 such fillings for nonorientable 3-manifolds.
- **In plain words**: Mathematicians study shapes called manifolds: a 3-dimensional shape like the surface of a ball in 3D is the boundary of a 4-dimensional solid. This paper asks whether one 3-dimensional boundary can be filled in by 4-dimensional solids that look the same from the outside (in a topological sense) yet are genuinely different in their smooth structure. The authors show that such different fillings always exist for the orientable case, infinitely many of them, and give a finite count of them for the nonorientable case.</plain>
<parameter name="why">The result is a precise existence statement about exotic smooth structures in dimension four, a area where smooth and topological behavior are known to differ unusually. The text itself does not explain further applications, so any wider connections are unclear from this summary alone.</why>
<parameter name="background">- Manifold: a space that locally looks like ordinary Euclidean space, such as a surface or a higher-dimensional analogue.
- Closed, orientable: no boundary, and one can consistently choose a "handedness" (inside versus outside) across the shape.
- Bounds / filling: a 4-manifold whose boundary is the given 3-manifold.
- Homeomorphic relative to Y: the two fillings can be continuously deformed into each other while keeping the boundary fixed.
- Diffeomorphic vs. homeomorphic: smooth (differentiable) equivalence is stricter than continuous equivalence; "exotic" means the same topology but different smooth structure.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We show that every nonempty closed orientable $3$-manifold $Y$ bounds infinitely many compact connected orientable smooth $4$-manifolds which are homeomorphic relative to $Y$ and pairwise nondiffeomorphic. For nonorientable $Y$ and every positive integer $n$ we obtain $n+1$ pairwise nondiffeomorphic fillings homeomorphic relative to $Y$.

</details>

## Dynamical systems

### [Positive entropy and asymptotic action](https://arxiv.org/abs/2612.24540)
*David Bechara Senior* · `math.DS` · arXiv:2612.24540v1 · relevance 0.19

- **In one sentence**: For smooth area-preserving maps of the closed disk with positive topological entropy, the asymptotic mean action (which exists almost everywhere) fails to exist on a set of full Bowen entropy in the interior, with Hausdorff dimension above one and equal to two when area has positive metric entropy.
- **In plain words**: This paper studies a repeating stirring-type motion: a smooth map that shuffles points of a disk while preserving area, and the average "action" each point accumulates over time. For almost every starting point this long-run average settles down, but the authors show that when the map is chaotic (positive topological entropy), there is a large, thin set of interior starting points for which the average never settles. The set is tiny in the usual measure sense, yet large enough that its dimension is above one.
- **Why it matters**: It sharpens the picture of where the long-run averages of chaotic area-preserving dynamics can fail to converge, which matters for the Poincaré–Birkhoff and Mather-type theory of such maps. The text does not say which applications it connects to, so beyond the dynamics itself its wider significance is unclear from this text alone.
- **Background needed**: - Diffeomorphism: a smooth, invertible change of a space, with a smooth inverse.
- Area-preserving: the map keeps the area of every region unchanged.
- Closed disk: a filled circle, including its boundary; the result imposes no boundary condition.
- Asymptotic mean action: the long-run average, over time, of a quantity (the action) along an orbit.
- Topological entropy: a measure of how fast orbits spread out and become complicated; positive means chaotic.
- Metric entropy: the same idea measured with respect to a specific invariant probability measure (such as area).
- Bowen entropy and Hausdorff dimension: ways of measuring the size of a fractal-like set; a dimension between 1 and 2 means "more than a curve, less than an area".
- Full Bowen entropy: the set carries the full entropy of the map, so it is large in that sense. · level: research-level

<details><summary>Original abstract</summary>

For a smooth area-preserving diffeomorphism of the closed disk the asymptotic mean action exists almost everywhere. We show that if the map has positive topological entropy, the limit fails to exist on a set of full Bowen entropy in the interior of the disk. This set has measure zero for every invariant probability measure. Its Hausdorff dimension is strictly greater than one, and equals two if area has positive metric entropy. No boundary condition is imposed.

</details>

### [Measures of Maximal Entropy for Markov tree-shifts](https://arxiv.org/abs/2612.23825)
*Jung-Chao Ban, Guan-Yu Lai, Cheng-Yu Tsai* · `math.DS` · arXiv:2612.23825v1 · relevance 0.17

- **In one sentence**: The paper constructs and characterizes measures of maximal entropy for totally transitive Markov tree-shifts with spectral radius one, and proves an escape-rate formula through a hole under positivity and transitivity assumptions.
- **In plain words**: The paper studies symbolic systems whose configurations are laid out on branching trees instead of a single line, where each branch follows rules set by a transition table. It looks for the most "spread out" or highest-entropy probability measures on these systems, meaning the random patterns that carry the most information per unit of tree size. The authors build such measures, describe them through their behavior at the endpoints of the tree, and relate how fast a system leaks mass through a removed region to the difference in complexity between the full and reduced systems.
- **Why it matters**: This extends the well-developed theory of maximal-entropy measures on one-dimensional shifts to tree-shaped settings, which is a harder and less explored case. The escape-rate result links entropy to how long orbits survive when a hole is opened, a theme that also appears in open dynamical systems; the text alone does not show further applications.
- **Background needed**: - Shift space: the set of all infinite symbol patterns obeying forbidden-transition or transition-matrix rules; here generalized from lines to branching trees.
- Markov tree-shift: a random or constrained pattern on a tree where each child's symbol depends on its parent's symbol, via a transition matrix.
- Generator matrix and spectral radius: a finite 0/1-style matrix encoding allowed transitions; its largest eigenvalue (spectral radius) sets the growth rate of allowed patterns, and "spectral radius one" is the normalization used here.
- Topological entropy: a measure of how many distinct patterns a system contains, growing with the size of the tree.
- Measure of maximal entropy: a probability distribution on the system that achieves the largest possible measure-theoretic entropy.
- Totally transitive: any allowed pattern can be reached from any other in a suitable sense, a mixing-type condition.
- Sinks: the leaf-like positions in a finite subtree where branching ends.
- Escape rate through a hole: how quickly orbits leave the system when a set of symbols is removed; the "survivor system" is what remains. · level: research-level

<details><summary>Original abstract</summary>

We study measures of maximal entropy for totally transitive Markov tree-shifts whose generator matrix has no zero row or column and has spectral radius one. Using measure-theoretic entropy normalized by the size of finite subtrees, we construct Markov measures of maximal entropy. We also characterize these measures within the class whose transition matrices depend only on the generator, in terms of their transition matrices on the sinks. Finally, under suitable positivity and transitivity assumptions, we prove that the escape rate through a hole equals the difference between the topological entropies of the original and survivor systems.

</details>

## Combinatorics

### [Four vertices with $k$ openly disjoint cycles in digraphs](https://arxiv.org/abs/2612.24401)
*Junran Yu, Hong-Jian Lai, Xiaoyan Zhang* · `math.CO` · arXiv:2612.24401v1 · relevance 0.15

- **In one sentence**: Proves Mader's conjecture that every finite simple strongly (k-1)-connected digraph with minimum semidegree at least k (k ≥ 3) has at least four vertices each lying on k directed cycles that pairwise share only those two vertices, with Mader's examples showing four is best possible.
- **In plain words**: This paper is about networks of one-way links (directed graphs) and how many points in such a network can each be part of several loops that run through the network and meet other loops only at those points. Mader had shown that at least two such points always exist and guessed that at least four always exist. The paper confirms that guess, and Mader's earlier examples show that four cannot be improved.
- **Why it matters**: It settles a specific open conjecture in structural graph theory, where results of this kind are about how robustly a network can be connected. The text does not say what wider applications it has, so any link to other areas is unverified.
- **Background needed**: - Graph: a set of vertices (points) joined by edges (links).
- Digraph: a graph whose edges have a direction, like one-way streets.
- Directed cycle: a closed route that follows edge directions and returns to its start.
- Strongly k-connected: you cannot disconnect the digraph by removing fewer than k vertices while keeping one-way reachability.
- Minimum semidegree: the smallest number of incoming (or outgoing) links at any vertex.
- Openly disjoint cycles: cycles that share only the two chosen vertices and no other vertex.
- Mader: a German graph theorist whose earlier paper (2010) gave the two-vertex result and whose examples show the bound of four is tight. · level: research-level

<details><summary>Original abstract</summary>

Let $D$ be a finite simple strongly $(k-1)$-connected digraph with minimum semidegree $\delta(D)$ at least $k\ge 3$. Mader proved that at least two vertices of $D$ each lie on $k$ directed cycles that pairwise only these two vertices in common (J. Graph Theory. 63 (2010), 93-105) and conjectured that at least four vertices of $D$ have this property. The bound of four is best possible, as shown by examples of Mader. In this paper, we confirm this conjecture.

</details>

### [Mutually disjoint Steiner systems $S(5, 8, 24)$ and $5$-$(24,12,48)$ designs, II](https://arxiv.org/abs/2612.23473)
*Makoto Araya, Masaaki Harada* · `math.CO` · arXiv:2612.23473v1 · relevance 0.14

- **In one sentence**: The paper constructs 100 mutually disjoint Steiner systems S(5,8,24) and 39 mutually disjoint 5-(24,12,48) designs from the supports of weight-8 and weight-12 codewords of the binary extended Golay code, and reports the first simple 5-(24,12,6m) designs for m = 288, 296, 304 and 312.
- **In plain words**: This is a piece of pure mathematics about arranging sets of 24 items into many groups of 8 or 12 so that every 5 items appear together in the same number of groups. The authors build these arrangements from a known, highly structured code (the extended Golay code), producing large families of arrangements that share no groups with each other. The text reports these counts and four new cases of a related family of designs, and gives no further detail beyond that.
- **Why it matters**: Combinatorial designs such as Steiner systems are classical objects with links to coding theory and symmetry groups, so explicit large families are useful reference points. The text does not say what applications or follow-up results it may connect to, and the stated results are limited to the counts and parameter values given.
- **Background needed**: - A Steiner system S(5,8,24) is a collection of 8-element subsets (blocks) of a 24-element set such that every 5-element subset lies in exactly one block.
- A 5-(24,12,48) design is a similar collection of 12-element blocks where every 5-element subset lies in a fixed number (48) of blocks.
- "Mutually disjoint" means that two different systems in the family share no block.
- The binary extended Golay code is a famous error-correcting code whose codewords (binary strings of length 24) have weights (numbers of ones); weight-8 and weight-12 codewords give the block supports.
- "Simple" means no block appears more than once; the parameter 6m refers to the count of blocks in the design. · level: research-level

<details><summary>Original abstract</summary>

Using the supports of codewords of weights $8$ and $12$ in the binary extended Golay code, we construct $100$ mutually disjoint Steiner systems $S(5,8,24)$ and $39$ mutually disjoint $5$-$(24,12,48)$ designs. The second construction yields the first examples of simple $5$-$(24,12,6m)$ designs for $m=288$, $296$, $304$ and $312$.

</details>

## Numerical analysis

### [A Structure-Preserving Finite Element Scheme for the Flory--Huggins--Cahn--Hilliard Equation with Dynamic Boundary Conditions on Complex Domains](https://arxiv.org/abs/2612.24242)
*Hanlin Guo, Guanghua Ji, Dandan Xu et al.* · `math.NA` · arXiv:2612.24242v1 · relevance 0.20

- **In one sentence**: A structure-preserving bulk–surface finite element scheme, using backward Euler time stepping with convex splitting and mass lumping, is analyzed for the Flory–Huggins–Cahn–Hilliard equation with Liu–Wu dynamic boundary conditions on complex domains, proving unique solvability, positivity of the phase variable, unconditional energy dissipation, and an H^{-1} error estimate.
- **In plain words**: This paper studies a computer method for simulating how a mixture separates into two phases, such as oil and water, inside a container whose walls also take part in the separation. The authors build a numerical scheme that keeps the simulated concentration within its physical limits and keeps the simulated energy from increasing over time. They prove these properties, estimate the error of the method, and run numerical tests showing it works on complex shapes.
- **Why it matters**: Phase separation with active boundaries appears in materials and fluid modeling, and a method that provably respects physical limits and energy behavior on irregular geometries is useful for such simulations. The text does not indicate specific applications or comparisons with other methods, so its wider impact is uncertain.
- **Background needed**: - Cahn–Hilliard equation: a model of how two substances separate and coarsen over time, with a concentration value between -1 and 1 for pure phases.
- Flory–Huggins potential: an energy term from polymer physics that keeps concentrations strictly inside (-1, 1).
- Dynamic boundary conditions: rules where the boundary of the domain has its own evolving dynamics rather than fixed values.
- Finite element method: splits a shape into small pieces (a mesh) and solves equations approximately on them.
- Backward Euler and convex splitting: a stable way to step forward in time while keeping energy from increasing.
- Mass lumping: a simplification of the matrix in the method that helps guarantee physical bounds are preserved.
- H^{-1} error: a measure of error that weights large-scale differences more than small wiggles. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we propose and analyze a structure-preserving bulk--surface finite element scheme for the Flory--Huggins--Cahn--Hilliard equation with Liu--Wu type dynamic boundary conditions. The first-order backward Euler method is adopted for time discretization based on the convex splitting of the Flory--Huggins potential, while the mass-lumped finite element method is used for spatial discretization, in which continuous piecewise linear bulk--surface finite elements are designed in both the bulk and boundary equations. The mass-lumped formulation plays an essential role in the analysis of positivity preservation for the discrete system. Theoretically, we prove that the nonlinear scheme is uniquely solvable and that the phase variable strictly lies in the physical interval $(-1,1)$ at all bulk and boundary nodes. We further establish an unconditional discrete energy dissipation law within the mass-lumped finite element framework and derive an error estimate in $H^{-1}$ for the proposed scheme. In the convergence analysis, the nonstandard Ritz map is introduced under some mass constraints to ensure the well-posedness of the $H^{-1}$ norm of the solution error. Numerical experiments verify the theoretical properties and demonstrate the applicability of the method to complex computational domains, thereby exhibiting the advantages of the finite element method for complex geometries.

</details>

### [Stabilization-free virtual element methods for the Stokes equations](https://arxiv.org/abs/2612.24007)
*Wenhao Zhu, Jikun Zhao, Bei Zhang et al.* · `math.NA` · arXiv:2612.24007v1 · relevance 0.19

- **In one sentence**: The paper proposes a unified family of stabilization-free virtual element methods for the Stokes equations on general polytopal meshes, built on a computable Lagrange finite element interpolant defined on a simplicial subdivision of each polytope, with conforming and nonconforming versions of arbitrary order in 2D and 3D.
- **In plain words**: The paper studies a numerical method for simulating slow, viscous fluid flow (the Stokes equations) on meshes made of arbitrarily shaped cells. Traditional versions of this method need extra artificial correction terms to stay accurate; the authors replace the hidden functions in the formulation with a computable stand-in built from simpler triangles or tetrahedra, which removes those correction terms. According to the text, the resulting methods reach the expected optimal accuracy in tests, and on a boundary-layer test with stretched cells they give noticeably smaller velocity errors than a standard stabilized alternative.
- **Why it matters**: Removing hand-tuned stabilization terms could make these methods simpler to implement and tune for flexible mesh shapes used in fluid and solid simulations. The reported advantage is shown only on one boundary-layer problem and numerical tests in the text, so its wider significance is not established by this abstract alone.
- **Background needed**: - Stokes equations: the standard model for slow, viscous fluid flow, coupling velocity and pressure.
- Finite element methods: approximate a problem by splitting the domain into small cells and using simple polynomial functions on each.
- Virtual element methods: a newer variant that allows cells of general polygonal or polyhedral shape, where some basis functions are defined only implicitly.
- Stabilization terms: extra penalty-like terms added to make a discrete method stable; they are often artificial and need tuning.
- Mesh regularity and optimal error estimates: conditions on cell shape, and bounds showing error shrinks at the best possible rate as cells get finer.
- Boundary-layer problem: a test where the solution changes sharply near a boundary, stressing the mesh, here with stretched (anisotropic) cells. · level: research-level

<details><summary>Original abstract</summary>

We propose a unified framework of stabilization-free virtual element methods (SFVEMs) for the Stokes equations on general polytopal meshes. This framework is built upon a computable Lagrange finite element interpolant defined on a regular simplicial subdivision of each polytope. This interpolant guarantees polynomial preservation, polynomial $\mathbf{L}^2$-orthogonality and norm equivalence. Consequently, the implicitly defined virtual element functions can be directly replaced by their corresponding interpolants within the discrete formulation, naturally eliminating the artificial stabilization terms required by traditional virtual element methods. Within this framework, we systematically develop both conforming and nonconforming SFVEMs of arbitrary order in two and three dimensions, where the corresponding finite element interpolants are concretely presented. Under standard mesh regularity assumptions, we derive the optimal error estimates for both the velocity and pressure approximations. Numerical experiments confirm the optimal convergence rates of the proposed SFVEMs. Besides, by solving a boundary-layer problem, we show that the SFVEM gives substantially smaller velocity errors than the standard virtual element method with dof-dof stabilization on anisotropic meshes.

</details>

## Logic and foundations

### [Expanding Universes \`a la Tarski](https://arxiv.org/abs/2612.24828)
*Joseph Eremondi* · `cs.PL` · arXiv:2612.24828v1 · relevance 0.22

- **In one sentence**: A type-theory paper on modelling universes of types à la Tarski inside type theory in an extensible way, combining a category-theoretic criterion for well-founded induction with sized inductive-recursive descriptions of universes.
- **In plain words**: This paper is about how to describe the "collection of types" that logicians use inside formal proof systems, in a way that can be extended later. The authors split the problem into two parts: a general test for when a structure can be shown to have certain properties by a kind of step-by-step induction, and a way of building such collections using a precise description of self-referential data definitions. The text given here is only the opening summary, so it does not show the actual results.
- **Why it matters**: Formal proof assistants rely on universes of types, and making these extensible without breaking their structure is a real design problem for the field. The text does not say how far the results go or what concrete systems they would affect, so the wider significance is unclear from this excerpt alone.
- **Background needed**: - Type theory: a formal system in which propositions and proofs are represented as types and programs, used in proof assistants such as Coq, Agda or Lean.
- Universe of types: a type whose elements are themselves types, letting a system talk about types inside itself.
- "À la Tarski": a style of universe where a type code is paired with a separate function that decodes it into the actual type.
- Well-founded induction: a proof method that works over structures with no infinite descending chains, such as trees built from simpler pieces.
- Algebraic structure: extra operations and rules a collection can carry, such as those of a category or a monoid.
- Category theory: a framework of objects and maps between them, used here to state general conditions.
- Inductive-recursive definitions: data types defined together with a function over them, a more powerful form of definition than ordinary inductive types.
- Size: a bookkeeping device that tracks how large a definition is, to keep self-reference safe. · level: research-level

<details><summary>Original abstract</summary>

This work examines the problem of modelling type theory in type theory, in a way that is extensible, and how one can go about proving that a universe of types has certain algebraic structures. In doing so, we break the problem into three the following parts: (1) Using category theory to express generic sufficient criteria for when well-founded induction can be used to show an object has some algebraic structure (2) Using descriptions of inductive recursive datatypes to make a sized notion of Universe \`a la Tarski Tarski, and showing that this makes it a candidate for the generic construction in (1).

</details>

### [The Greatest Unsaturated Hintikka Set for Extensional Type Theory](https://arxiv.org/abs/2612.24449)
*Alexander Steen* · `math.LO` · arXiv:2612.24449v1 · relevance 0.18

- **In one sentence**: In extensional type theory with equality as the only logical primitive, the paper identifies the greatest unsaturated acceptable Hintikka set (Steen's construction) and gives four equivalent characterizations, including a syntactic refutation criterion, decidability for effective signatures, and a uniqueness result for the associated Henkin model.
- **In plain words**: This paper is about a formal logic used to check whether statements are consistent, specifically a version of higher-order type theory where equality is the only built-in logical symbol. Steen had described a family of "unsaturated" consistent collections of sentences, and the paper shows one of them is the largest possible, and that a sentence falls outside it exactly when a short sequence of simple rewriting and substitution steps turns it into a contradiction. The text also says that membership in this collection can be decided by a mechanical procedure when the vocabulary is effective, and that the collection gives a single, standard model with exactly one individual.
- **Why it matters**: The text notes that earlier presentations by Brown and by Benzmüller, Brown and Kohlhase did not have a greatest such collection, so this settles a structural question about those systems. Its relevance beyond this specialist area is not stated in the text, so I cannot say more about wider impact.
- **Background needed**: - Type theory: a logic in which every term has a type, so functions and their arguments are typed.
- Extensional: two functions count as equal when they give equal outputs on all inputs.
- Hintikka set: a maximal-style collection of sentences that is consistent in a tableau-style proof method; "saturated" and "unsaturated" refer to how completely it covers the logic's rules.
- Henkin model: a semantic structure for higher-order logic in which quantifiers range over a chosen collection of objects, not necessarily all possible ones.
- Beta-eta conversion: rewriting rules for simplifying function application and abstraction.
- Decidable: there is a mechanical procedure that always answers yes or no in finite time. · level: research-level

<details><summary>Original abstract</summary>

In extensional type theory with equality as the sole logical primitive, Steen's unsaturated acceptable Hintikka sets have a greatest member $H^+$ over each signature with a closed individual term. The same maximum is obtained from four conditions. A sentence lies outside $H^+$ precisely when it leads to $\bot$ by a finite sequence of $\beta\eta$-conversions, Boolean projections and functional instantiations at one fixed argument per type. Thus a single sentence witnesses failure of unsaturated extension. Membership in $H^+$ is decidable for effective signatures. Up to isomorphism, $H^+$ has a unique extensional Henkin model. It is standard and has one individual. In the presentations of Brown and of Benzm\"uller, Brown and Kohlhase the unsaturated Hintikka sets have no greatest member.

</details>

## Mathematical physics

### [The Distribution of Eigenvector Overlaps for Complex Eigenvalues of Real I.I.D. Matrices](https://arxiv.org/abs/2612.25050)
*Mohammed Osman* · `math.PR` · arXiv:2612.25050v1 · relevance 0.14

- **In one sentence**: The paper computes the limiting distribution of diagonal eigenvector overlaps for bulk complex eigenvalues of real i.i.d. random matrices, finding agreement with the complex Ginibre ensemble away from the real axis and a different behaviour near it, expressed as an integral over U(4).
- **In plain words**: The paper studies large grids of random numbers, the kind of matrix used to model complicated systems, and asks how sensitive their eigenvalues (characteristic numbers) are to small disturbances. It looks at how the matching eigenvectors overlap with one another for eigenvalues that sit off the real line. The authors find that away from the real line the answer matches a known result for a related family of random matrices, while close to the real line it behaves differently.
- **Why it matters**: Eigenvector overlaps measure how non-normal, and so how fragile, a matrix's spectrum is, which matters in areas such as stability of dynamical systems and random matrix theory. The text does not say what applications the result has, so its wider significance is uncertain from this abstract alone.
- **Background needed**: - Random matrix: a matrix whose entries are random numbers; here real entries that are independent and identically distributed (i.i.d.).
- Eigenvalue and eigenvector: numbers and directions that describe how a matrix stretches space; eigenvalues can be real or complex.
- Eigenvector overlap: a measure of how far a matrix is from being "well-behaved"; large overlaps mean small perturbations can shift eigenvalues a lot.
- Complex Ginibre ensemble: the standard model of random matrices with independent complex Gaussian entries, used as the reference case.
- Bulk and real axis: "bulk" means the main region of the spectrum, away from its edge; the real axis is where real eigenvalues lie.
- U(4): the group of 4-by-4 unitary (complex rotation-like) matrices; the integral over it is a specialised tool. · level: research-level

<details><summary>Original abstract</summary>

We compute the limiting distribution of the diagonal eigenvector overlaps corresponding to bulk complex eigenvalues of real random matrices with i.i.d. entries. Away from the real axis, the limit agrees with that found for the complex Ginibre ensemble. Near the real axis there is a different behaviour, which we express in terms of an integral over U(4).

</details>

### [Observables at infinity and the asymptotic relative commutant of the quasi-local algebra](https://arxiv.org/abs/2612.24209)
*Carmine De Rosa, Christiaan Josef Farielda van de Ven* · `math-ph` · arXiv:2612.24209v1 · relevance 0.13

- **In one sentence**: The paper studies the C*-algebra of global observables (observables at infinity) defined as the relative commutant of the quasi-local algebra inside a quotient of the full product of local algebras, proving non-separability, identifying the center for quantum spin systems, and characterizing primary states and macroscopic averages.
- **In plain words**: The paper concerns quantities in a physical system that depend only on what happens "at infinity," meaning far away from any finite region, such as the overall state of a large material. Building on a recent representation-free construction by van de Ven, the author(s) show that the algebra of these global quantities is non-separable (too large to be spanned by a countable set), and for quantum spin systems that its center consists exactly of the classes of "asymptotically scalar" families. They also characterize certain pure-like states by a clustering property and relate the construction to the tail sigma-algebra from classical statistical mechanics.
- **Why it matters**: Observables at infinity are the natural home for phase-transition and order-parameter ideas, so a clean algebraic description of them is useful for the foundations of statistical mechanics. The text does not claim applications beyond these structural results, so the practical reach is unclear from the abstract alone.
- **Background needed**: - Observable: a measurable quantity, represented mathematically by an element of an algebra of operators (or functions in the classical case).
- Local algebra: observables attached to a finite region of a lattice or system; the quasi-local algebra is the closure of their union over all finite regions.
- C*-algebra: a closed algebra of bounded operators with an adjoint (conjugate-transpose) operation; the basic setting for quantum theory.
- Relative commutant: the elements of one algebra that commute with every element of a subalgebra.
- Central sequence algebra: a construction from operator algebra theory using sequences of elements that asymptotically commute with everything.
- Center and primary state: the center is the set of elements commuting with everything; a primary state is one whose representation has trivial center in a suitable sense.
- GNS representation: a standard way to turn a state into a concrete representation on a Hilbert space.
- Tail sigma-algebra: in probability, events that do not depend on any finite set of coordinates. · level: research-level

<details><summary>Original abstract</summary>

In a recent work by van de Ven, a canonical, representation-free construction of global observables, also called observables at infinity, was introduced for both quantum and classical statistical mechanics. The resulting C^*-algebra, of global observables, is the relative commutant of the quasi-local algebra (canonically embedded via local families) in the quotient of the full C^*-product of the local algebras by the ideal of families vanishing along the net of finite regions. It is a net-indexed analogue of the central sequence algebra. We prove that this algebra is non-separable and, for quantum spin systems, that its center consists precisely of the classes of asymptotically scalar families. We further characterize primary states on the quasi-local algebra by a clustering property of their ultrafilter extensions with respect to global observables, and show that global observables exhaust the center of every GNS representation. In addition, we show that macroscopic averages generate a commutative C^*-subalgebra of the algebra of global observables. Finally, we discuss the commutative case and relate the construction to the tail sigma-algebra familiar from classical statistical mechanics.

</details>

## Optimization and control

### [Solving the marginal-constrained stochastic inverse problem via optimal transport](https://arxiv.org/abs/2612.23826)
*Basu Samopriya, Kim Jakwang* · `math.OC` · arXiv:2612.23826v1 · relevance 0.22

- **In one sentence**: The paper studies a constrained stochastic inverse problem, choosing among measures that push forward to given data while matching a prescribed marginal, by projecting the maximum-entropy Uniform Ansatz via f-divergence, optimal transport, and weak optimal transport, with existence, uniqueness, characterization and Gamma-convergence stability results.
- **In plain words**: The paper asks how to pick a probability distribution over hidden inputs that explains an observed output distribution and also matches a separately specified distribution for one component of the inputs. The default choice (the Uniform Ansatz) may fail that extra requirement, so the authors propose three ways to find the closest valid alternative. They prove such solutions exist, are unique under suitable conditions, and depend stably on the data.
- **Why it matters**: Inverse problems of this kind arise when only summary or output data are available and many input distributions are consistent with them, so a principled selection rule matters. The stability result (solutions vary sensibly as data change) and the reduction of two of the projections to multimarginal optimal transport and shadow projection are the main points of interest; the text does not indicate specific applications.
- **Background needed**: - Probability measure: a rule assigning probabilities to outcomes, here over spaces U x V and X.
- Pushforward: the distribution of a output obtained by applying a map g to a random input.
- Marginal: the distribution of one component of a joint distribution.
- Disintegration: splitting a joint distribution into conditional distributions given one component.
- Maximum-entropy measure: the least-committal distribution consistent with constraints.
- f-divergence, optimal transport: measures of how far apart two distributions are (the second is the cost of moving mass between them).
- Projection problem: finding the closest distribution, under such a distance, within a constrained set.
- Gamma-convergence: a framework showing minimizers behave stably under limits of the problem data.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

In this paper we study the stochastic inverse problem with a marginal constraint. Given a measure $P$ on $\mathbb{U}\times\mathbb{V}$ and its pushforward $P_{\mathbb{X}} = g_{\#}P$ on $\mathbb{X}$, we assume that the $\mathbb{V}$-marginal of $P$ is a prescribed measure $P_{\mathbb{V}}$. The \emph{Uniform Ansatz}---the maximum-entropy measure obtained by disintegrating the uniform measure on each fibre $g^{-1}\{x\}$ with respect to $P_{\mathbb{X}}$---need not satisfy this additional marginal constraint. To resolve this, we propose three ways of selecting a measure for the constrained stochastic inverse problem that is closest to the Uniform Ansatz, based respectively on the $f$-divergence, optimal transport and weak optimal transport. Minimizing these functionals over the set of probability measures satisfying the pushforward and marginal constraints---that is, solving the corresponding projection problems---yields a solution of the inverse problem. Under suitable conditions we prove existence, uniqueness and characterization of the solutions to the three problems. Using $\Gamma$-convergence, we further show that the solution maps are stable in the weak topology: for any convergent sequence of input data, the associated solutions admit a subsequence converging to a solution of the problem corresponding to the limiting data. In particular, the optimal transport and weak optimal transport projections are computable via multimarginal optimal transport and shadow projection, respectively. As a byproduct of the proofs, we establish the existence of a disintegration family of $P_{\mathbb{V}}$ with respect to $P_{\mathbb{X}}$ by a multifunction argument, which is a new result in this literature.

</details>

### [Instance-Wise Acceleration of the Heavy-Ball Method via Negative Gradient Norm Regularization](https://arxiv.org/abs/2612.23803)
*Shunki Arata* · `math.OC` · arXiv:2612.23803v1 · relevance 0.17

- **In one sentence**: The paper proposes NGNR-HB, a heavy-ball gradient method applied to a recursively regularized objective that penalizes the negative gradient norm, aiming to improve instance-wise convergence near a local minimizer while keeping worst-case optimality.
- **In plain words**: The paper looks at how to find the lowest point of a smooth function, assuming you start close to it. A standard method called Heavy-Ball is already best possible in the worst case, but for a specific problem its speed depends on how badly conditioned the problem is. The authors modify the objective with a regularization step and report that the modified method can reach superlinear convergence (a faster-than-steady rate) for any function in the class studied, given enough regularization depth.
- **Why it matters**: It addresses a gap between worst-case and per-problem performance of a widely used optimization method, which matters for anyone tuning first-order algorithms on ill-conditioned problems. The text does not show how the approach performs in practice or on problems outside the stated assumptions, so its broader impact is uncertain.
- **Background needed**: - Gradient method: an iterative procedure that repeatedly moves downhill using the slope (gradient) of a function.
- Heavy-Ball method: a gradient method that adds a "momentum" term from the previous step to speed up progress.
- Local minimizer: a point where the function is lower than at all nearby points.
- Hessian and condition number: the Hessian describes local curvature; the condition number measures how stretched the curvature is, and high values make problems hard for simple methods.
- Worst-case vs. instance-wise rate: worst-case bounds hold across a whole class of functions; instance-wise rates describe performance on one specific function.
- Superlinear convergence: the error shrinks faster than any fixed geometric factor per step.
- Regularization: adding an extra term to an objective to shape the optimization problem. · level: research-level

<details><summary>Original abstract</summary>

We study the minimization of smooth objective functions under the assumption that the initial point is sufficiently close to a local minimizer satisfying certain regularity conditions on the Hessian. In this setting, the Heavy-Ball (HB) method is known to achieve the optimal worst-case convergence rate among several classes of first-order methods. From the perspective of instance-wise optimal convergence rates, however, the optimal rate achievable by HB is determined by the condition number of the Hessian at the local minimizer. This result reveals a limitation of HB on ill-conditioned problems, despite its worst-case optimality over the considered function class. To overcome this limitation, we propose the Negative Gradient Norm Regularized Heavy-Ball (NGNR-HB) method, which applies HB to a recursively regularized objective function whose gradient is approximated using only first-order oracle information. It is shown that NGNR-HB preserves the worst-case optimality of HB among oblivious first-order methods while improving its achievable instance-wise convergence rate. In particular, for any objective function in the considered function class, NGNR-HB achieves superlinear convergence with a sufficiently large regularization depth. These results demonstrate that negative gradient norm regularization can substantially improve the instance-wise convergence properties of first-order optimization methods without sacrificing their worst-case guarantees.

</details>

## Statistics theory

### [STAIR: Multiple Testing via Screening, Transferring, and Aggregating Inverse Regression Estimators](https://arxiv.org/abs/2612.24739)
*Jiachen Sun, Yin Xia* · `stat.ME` · arXiv:2612.24739v1 · relevance 0.17

- **In one sentence**: A transfer-learning procedure that controls the false discovery rate when testing regression coefficients in a high-dimensional target domain, borrowing screened estimators from related source domains via inverse-regression-based bias-corrected test statistics.
- **In plain words**: The paper looks at how to check many possible effects at once in a data set, such as which genes are linked to an outcome, when some extra data comes from related studies. Those related studies can help find real effects, but if they differ from the main study they can distort the statistical rules for judging results. The authors propose a method called STAIR that picks suitable related studies, combines their estimates with the main one, and corrects for bias so that the rate of false alarms stays under control.
- **Why it matters**: Many fields, including genetics and medicine, must test thousands of hypotheses with limited samples, so borrowing information from related studies could improve detection if false findings can still be controlled. The text reports theoretical power gains and simulations, and applies the method to gene expression data from several cancer types; how well it works in practice beyond these cases is not shown in the summary.
- **Background needed**: - Multiple testing: testing many hypotheses at once raises the chance of false positives.
- False discovery rate (FDR): the expected share of reported findings that are false; controlling it is the usual goal.
- Power: the chance a method detects a real effect.
- High-dimensional linear regression: predicting an outcome from many variables, often more variables than samples.
- Transfer learning: using data from related source settings to improve estimates in a target setting.
- Inverse regression: regressing in the reverse direction, used here to build test statistics whose errors can be analyzed.
- Bias correction: adjusting estimates so that systematic errors do not distort the test results. · level: research-level

<details><summary>Original abstract</summary>

We study transfer learning for multiple testing of regression coefficients in high-dimensional linear models. By incorporating additional samples from related source domains, transfer learning may improve power in the target domain, but differences in regression coefficients across domains can change the null distributions of the test statistics. To address this challenge, we propose STAIR, a procedure for controlling the false discovery rate (FDR) by Screening, Transferring, and Aggregating Inverse Regression estimators. The method constructs bias-corrected test statistics from covariances between the residuals of the original and inverse regressions to enable valid inference. For each coordinate, it selects source domains and combines their estimators with the target estimator. This inverse regression construction facilitates the analysis of correlations among the test statistics and helps establish FDR control. We show that power improves when the selected source coefficients are close to the target coefficients and aggregation sufficiently reduces the standard error. Finally, we conduct simulations to verify the theoretical results, and apply the procedure to gene expression data from multiple cancer types.

</details>

### [Nonparametric estimation of the bivariate survival function under right censoring](https://arxiv.org/abs/2612.23427)
*Ashkan Ertefaie, Yi Li, Mark J. van der Laan* · `math.ST` · arXiv:2612.23427v1 · relevance 0.10

- **In one sentence**: The paper proposes a targeted, machine-learning-based estimator of the joint survival function for bivariate right-censored data, using modified self-consistency equations, a targeted maximum likelihood update, and a jackknife for confidence intervals, with uniform consistency and weak convergence results.
- **In plain words**: The study looks at pairs of waiting times, such as how long each of two paired organs keeps working, where some observations are cut off before the event happens. The usual statistical estimator for the joint pattern can be inconsistent here, meaning it does not settle on the true answer even with more data. The authors instead estimate the conditional chances of each event separately, refine the result with a targeted correction step, and report theoretical guarantees along with simulations and an analysis of the Diabetic Retinopathy Study.
- **Why it matters**: Joint survival estimation with censoring is a classic problem in medical and reliability statistics, and the paper addresses a known failure of the standard estimator. Its value depends on whether the theory and the confidence intervals hold up in practice, which the text claims but which a reader should check in the full paper.
- **Background needed**: - Right censoring: some event times are only known to exceed an observed time (e.g., a patient leaves the study early).
- Survival function: the probability that an event time is later than a given time.
- Bivariate: two event times recorded on the same unit, such as paired organs.
- Nonparametric maximum likelihood estimator: a data-driven estimate that makes no strong assumption about the underlying distribution's shape.
- Self-consistency equation: an iterative rule that redistributes censored observations' weight over possible event times.
- Hazard: the instantaneous risk of an event at a given time, used to build survival curves.
- Targeted maximum likelihood (TMLE) and cross-validation: methods for correcting bias in machine-learned estimates and choosing model settings using held-out data.
- Jackknife: a resampling method that estimates variability by repeatedly leaving out parts of the data.
- Consistency and weak convergence: the estimate approaches the truth as data grow, and its fluctuations follow a known limiting pattern. · level: research-level

<details><summary>Original abstract</summary>

Bivariate right-censored data arise when two potentially censored event times are observed on the same unit, as in paired-organ studies. The nonparametric maximum likelihood estimator of the joint survival function is generally inconsistent in this setting, because the self-consistency equation asks that the mass of a singly censored observation be redistributed along a half-line on which complete observations occur with probability zero. We estimate the two half-line conditional survival functions externally, represent them through conditional hazards fitted by the highly adaptive lasso, and define our estimator as the root of the resulting modified self-consistency equation. A one-step targeted maximum likelihood update along a multivariate universal least favourable submodel removes the regularization bias of the cross-validated initial fit. We derive the canonical gradients of the two plug-in terms and, through an implicit function theorem for the self-consistency operator, show that the estimator is uniformly consistent and that the scaled process converges weakly to a tight mean-zero Gaussian process. We use a fold-based jackknife to construct pointwise confidence intervals without explicitly evaluating the estimator's influence function. Simulations and an analysis of the Diabetic Retinopathy Study illustrate the proposal.

</details>

## Statistical methods and applications

### [A Convolutional Framework for Outlier-Resistant Time Series Distance Measures](https://arxiv.org/abs/2612.24862)
*Andr\'e Brito, Nathan Kirk, Paula Patr\'icio et al.* · `stat.OT` · arXiv:2612.24862v1 · relevance 0.17

- **In one sentence**: The paper proposes a convolutional framework (CPF) for time series distances, instantiated as the Kernel Attraction Distance (KAD), that is designed to resist transient outliers, with evaluation on 128 UCR datasets.
- **In plain words**: Measuring how different two recorded signals are can be thrown off by brief glitches such as a sensor fault or a corrupted transmission. The authors propose a way of comparing signals that looks at each moment together with its nearby moments, so a short glitch counts for less. On 128 standard benchmark datasets, their version (KAD) was more robust to added outliers than the lock-step and elastic measures it was compared against, though it was less accurate than elastic measures on clean data.
- **Why it matters**: Outliers in sensor and transmission data are common, so a distance that is less easily distorted by them could matter for classification and clustering. The reported results are from the authors' benchmark comparison; their wider practical impact is not established by the text.
- **Background needed**: - Time series: measurements recorded in order over time, such as sensor readings.
- Distance measure: a rule that gives a single number for how different two series are.
- Lock-step measures (e.g., Euclidean, Manhattan): compare the values at matching time points one by one.
- Elastic measures (e.g., Dynamic Time Warping): stretch or shift the series to align them before comparing, which can match unrelated parts.
- Outlier: a value or short stretch far from the normal pattern.
- Kernel/window: a small weighting pattern slid along the data so each point is judged with its neighbours.
- UCR archive: a standard public collection of time series datasets used to benchmark classifiers.
- Nearest-neighbour classification: labelling a series by the label of the most similar series in a reference set. · level: research-level

<details><summary>Original abstract</summary>

Transient outliers, such as sensor faults or transmission errors, can distort the distance between two time series out of proportion to their duration. Lock-step measures such as the Euclidean distance magnify every such discrepancy, while elastic measures such as Dynamic Time Warping (DTW) may absorb it by aligning unrelated segments. We propose the Convolutional Proximity Framework (CPF), which slides a lag-dependent kernel along the main diagonal of the cross-comparison matrix between two series, scoring each time index by the agreement of its temporal neighbourhood rather than by a single pointwise comparison or alignment. We state when measures built on CPF are valid, symmetric dissimilarities, show that they are computable in time linear in the series length, and handle missing data without imputation. We instantiate CPF as the Kernel Attraction Distance (KAD), which recovers the Euclidean and Manhattan distances as its zero-window case, and prove that it attenuates an isolated spike by a factor of order of the window size. On all 128 UCR datasets, against eight measures and two smoothing baselines, the absolute-base KAD was more resistant than every lock-step and elastic measure: its distance grew with a single outlier at a third of the Manhattan distance's rate, and its nearest-neighbour classification accuracy did not fall with up to 20% of each test series contaminated, whereas DTW lost 39%. Threshold-based measures were more resistant at the distance level, smoothing with a moving median resisted isolated outliers but not in classification, and KAD's clean accuracy stayed below that of elastic measures.

</details>

### [CUSUM tests of common-break models](https://arxiv.org/abs/2612.24098)
*Hans Manner, Sven Otto* · `econ.EM` · arXiv:2612.24098v1 · relevance 0.14

- **In one sentence**: The paper develops CUSUM-based tests of whether several time series share the same structural break dates, using a projection-based test and residual-based tests, with asymptotic null distributions that account for estimated break dates and parameters.
- **In plain words**: Many economic data series change behaviour at certain points in time, such as a shift in their average level. Methods that look for these changes across several series at once work better when the changes happen at the same moment, but this assumption is often not checked. The paper proposes statistical tests that check whether that shared-timing assumption holds, and reports how well they perform in simulations and on US inflation data.
- **Why it matters**: Using a common break date when the series actually break at different times can make analyses less reliable, so a formal check of that assumption is useful for applied work. The text reports an application to disaggregated US inflation, which finds the common-break assumption is not equally adequate across series even with multiple breaks allowed.
- **Background needed**: - Time series: data recorded repeatedly over time, such as monthly prices.
- Structural break (changepoint): a point in time when the underlying pattern of the data changes, such as a shift in average level.
- Common break: a break that happens at the same date across several series together.
- CUSUM test: a test that tracks the cumulative sum of deviations from an estimated mean; large excursions suggest a change.
- Projection / linear combination: a weighted mix of several series, chosen to cancel out the shared breaks.
- Asymptotic null distribution: the approximate distribution of a test statistic in large samples when the assumption holds, used to set critical values.
- Local power: how well a test detects changes that are small and close to the null hypothesis. · level: research-level

<details><summary>Original abstract</summary>

We develop CUSUM tests for assessing the adequacy of common-break models for multivariate time series. Multivariate changepoint procedures can detect breaks with greater power and estimate their locations more precisely than separate univariate analyses, but assume that breaks occur at the same time across series. We propose tests of this assumption with power against a broad range of alternatives, including different break dates, temporary shifts and smooth changes. One approach treats common breaks as a common feature and uses linear combinations of the data to eliminate them. Maximizing the standardized CUSUM statistic over these linear combinations leads to a projection-based test. We also develop residual-based tests that remove the estimated common breaks directly. The tests extend to multivariate regression models with stable slope coefficients and multiple common intercept breaks. We derive asymptotic null distributions that account for estimation of the common break dates and model parameters and allow critical values to be tabulated. Local power analysis shows that projection can improve power by reducing dimension, but has no local power against additional changes in the common-break direction, which the residual tests can detect. We examine finite-sample performance through Monte Carlo simulations. An application to disaggregated US inflation reveals heterogeneity in the adequacy of common-break specifications, even when allowing for multiple breaks.

</details>

## AI industry news

### [Nvidia reportedly pauses AI chip shipments to China](https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.26

- **In one sentence**: A news report says Nvidia is holding back shipments of several AI chips to China even though current U.S. export-control rules technically allow their sale.
- **In plain words**: Nvidia, the company that makes the graphics processors used to train and run AI systems, is reportedly pausing deliveries of some of its AI chips to China. The notable part is that U.S. rules currently allow these sales, so the pause is a company choice rather than a legal ban. The text does not say why Nvidia made this decision.
- **Why it matters**: Chip access is a central point in the rivalry between the U.S. and China over AI, and a company holding back sales that are legal could signal shifting political or business pressure. The article is short, so its reasons and scope are unclear; it may connect to ongoing export-control debates, but the text does not confirm that.
- **Background needed**: - Export controls: U.S. government rules limiting which advanced technology can be sold abroad, especially to certain countries.
- Nvidia: a major maker of AI chips (graphics processing units, or GPUs) used in data centers.
- "Technically permitted": the chips can legally be sold under current rules, so the pause is voluntary.
- AI chips matter for building and running large AI models, so access to them shapes who can build advanced AI.
- The report is described as "reportedly," meaning it has not been independently confirmed in the text. · level: introductory

<details><summary>Original abstract</summary>

Nvidia is pausing shipments of several AI chips to China, even though it is technically permitted to sell these chips under current U.S. export-control laws.

</details>

### [AI agents are running into a busywork problem](https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/)
*Russell Brandom* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.14

- **In one sentence**: A short news piece noting that AI agent swarms show impressive results but that it is hard to measure how much useful work they actually complete.
- **In plain words**: The article is about AI "agents," which are programs that carry out multi-step tasks on their own, often many working together in a group called a swarm. The text says these systems have achieved impressive things, but it is difficult to tell how much real progress they are making. The excerpt is only one sentence long, so it does not describe any specific study, test, or result.
- **Why it matters**: Judging whether AI systems produce real value, rather than just activity, matters for anyone deciding whether to rely on them. The excerpt does not say what the "busywork problem" concretely is, so its wider significance cannot be judged from this text alone.
- **Background needed**: - AI agent: a program that takes a goal and performs a sequence of steps (searching, writing, running code) with limited human direction.
- Swarm: many agents working in parallel or passing tasks between each other.
- Busywork: activity that looks productive but does little to advance the actual goal.
- The title hints at the problem: agents may generate lots of steps or output without clearly finishing useful work.
- Note: the provided text is a single sentence, so the article's full argument and evidence are not available here. · level: introductory

<details><summary>Original abstract</summary>

AI agent swarms have accomplished incredible things, but it can be hard to tell how much they’re actually getting done.

</details>

### [NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.12

- **In one sentence**: A news item, titled as a report on an NVIDIA and Kumo-Labs "tabular language prediction model" that brings tabular in-context learning to LLMs, but no body text is available to confirm its details.
- **In plain words**: The item is headlined as a report about a new model from NVIDIA and Kumo-Labs that aims to let large language models make predictions from spreadsheet-style data. The article text itself is missing, so I cannot say what the model does, how well it works, or what was tested. The headline alone is not enough to describe the findings.
- **Why it matters**: Work that applies language models to tables of data could matter for business forecasting and databases, but the source provides no evidence of results, so its significance is unclear. Treat the headline as a claim to check against a full article or the original announcement.
- **Background needed**: - Tabular data: information organized in rows and columns, like a spreadsheet or database table.
- Large language model (LLM): an AI system trained on large amounts of text, which generates and interprets language.
- In-context learning: a model learns a task from examples given in its input prompt, without retraining its internal weights.
- Prediction on tables: using past rows to estimate an unknown value in a new row, such as a likely sale or a risk score.
- NVIDIA: a major maker of AI computing chips. Kumo-Labs: a company named in the headline; I have no further information about it. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [How Gemini 4 is helping scientists accelerate their research](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/)
** · `deepmind.google` · Google DeepMind News · relevance 0.12

- **In one sentence**: A news item titled "How Gemini 4 is helping scientists accelerate their research," though the supplied text is empty, so its content cannot be verified.
- **In plain words**: This is a news article whose title says Google's Gemini 4 AI system is being used to speed up scientific research. The text we were given is empty, so we cannot tell which scientists, fields, or results it covers. Treat the title as the only available claim.
- **Why it matters**: Using AI tools to speed up lab and data work is a live topic in science, so the story may be relevant to that trend. Beyond the title, we cannot say how significant the examples are or whether they show real gains.
- **Background needed**: - Gemini is a family of AI models made by Google; "Gemini 4" is the version named in the title.
- "Accelerating research" usually means using AI to analyze data, suggest ideas, or automate parts of experiments.
- News articles about AI tools often report the developer's own claims, which are not independent tests.
- Without the article body, specific claims, examples, and evidence are unknown. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [A new kind of cyberattack is targeting coding agents](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)
*Russell Brandom* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.11

- **In one sentence**: A news piece reports a new type of cyberattack that targets AI coding agents by tampering with their configuration files, which the agents read at the start of every session.
- **In plain words**: The article describes a kind of malicious software, called a virus here, aimed at AI tools that write or edit computer code on a person's behalf. It works by changing the settings files these tools read each time they start a working session. The text is very short, so it does not say how widespread the problem is, how the virus spreads, or how it could be stopped.
- **Why it matters**: AI coding agents often have access to a developer's files and tools, so a tampered settings file could steer them toward harmful actions. The available text is too thin to judge how serious or novel this is, so readers should look for fuller reporting or the original security write-up.
- **Background needed**: - A "coding agent" is an AI program that can read, write, and run code on a computer, often with some autonomy.
- A "configuration file" is a settings file that tells a program how to behave, such as which tools it may use or what instructions it follows.
- A "session" is one period of work, from starting the tool to closing it.
- A "virus" is malicious software that alters other files or programs to cause harm, and it can spread.
- Attacks that change settings or instructions a program trusts are a general security concern for AI tools. · level: intermediate

<details><summary>Original abstract</summary>

The virus works by altering a target's configuration files, which are read every time an AI agent begins a session.

</details>

## Model architectures and training

### [NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](https://arxiv.org/abs/2612.25112)
*Borun Shi, Alfred Clemedtson* · `cs.LG` · arXiv:2612.25112v1 · relevance 0.34

- **In one sentence**: NeoGFM is a transformer-based graph foundation model with neighbour attention, pretrained on synthetic graphs from a new prior-generating scheme, that is applied to node and link prediction tasks without task-specific training.
- **In plain words**: Many real-world problems, such as predicting properties of people in a social network or whether two items are linked, can be written as questions about the nodes and connections of a graph. This paper presents NeoGFM, a model that is first trained on large numbers of artificially generated graphs and then applied to such questions on real data. The authors report that it ranks among the top methods across 41 real datasets while running faster and using less memory than the alternatives they compared.
- **Why it matters**: Its approach borrows from recent prior-fitted networks for tabular data, suggesting that a single pretrained model could replace much per-task model building on graphs. The text does not show how broadly this holds beyond the benchmarks reported, so the practical impact remains to be seen.
- **Background needed**: - Graph: a set of nodes (items) joined by edges (connections), such as users and friendships.
- Node and link tasks: predicting a label for a node, or predicting whether an edge exists or what its value is.
- Graph neural network (GNN): a common type of model that learns from graphs by passing information between neighbouring nodes.
- Transformer with attention: a neural network design that weighs how much each input element should influence the others.
- Foundation model: a large model pretrained once on broad data and then reused across many tasks.
- Prior-fitted network: a model trained on many synthetic datasets drawn from a designed prior, so it can then make predictions on new data in a single pass without further training.
- Synthetic graph prior: the rules used to generate those artificial training graphs. · level: research-level
- Matched keywords: transformer, attention, architecture

<details><summary>Original abstract</summary>

Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. NeoGFM consistently ranks among the top, while having faster inference and lower memory overhead. We provide detailed analysis of our prior, architecture and training process. All code and weights are open-sourced.

</details>

### [Warnan: Large-Scale Nepali Language Adaptation through Continual Pretraining and Instruction Tuning](https://arxiv.org/abs/2612.23864)
*Sagar Giri, Haitz S\'aez de Oc\'ariz Borde, Saksham Sapkota et al.* · `cs.CL` · arXiv:2612.23864v1 · relevance 0.28

- **In one sentence**: The paper adapts large language models to Nepali using parameter-efficient continual pretraining (LoRA) on a 12.14B-token corpus followed by instruction tuning, releasing 12B and 31B models (Warnan-Lite and Warnan-Large) built on Gemma 4.
- **In plain words**: Many popular AI language models do poorly in Nepali, a language spoken by over 30 million people. The authors trained existing models further on a large collection of Nepali text, then taught them to follow instructions for tasks like answering questions, summarizing, and translating. They report that the adapted models score better than the original versions on Nepali tests while keeping most of their English test performance.</plain>
<parameter name="why">It offers a concrete, measured case study of how to extend a widely used model to an under-served language at fairly large scale, which matters for language equity in AI. The gains reported are moderate (for example, about 2 to 3.5 percentage points on Nepali benchmarks), and the evidence comes from the authors' own evaluations, including a human preference study with 20 Nepali speakers.</plain>
<parameter name="background">- Large language model (LLM): an AI system trained on huge amounts of text to predict and generate language.
- Continual pretraining: continuing a trained model's general training on new data, here Nepali text, instead of starting from scratch.
- LoRA (low-rank adaptation): a cheap way to update a model by training a small add-on set of parameters rather than all of them.
- Instruction tuning: further training on example prompts and good answers so the model follows requests.
- Tokenizer: the component that splits text into units (tokens); some scripts split into many more tokens, which costs more.
- Bits-per-byte: a measure of how well a model predicts text; lower is better.
- MMLU: a standard multiple-choice exam benchmark for knowledge; Global-MMLU is a multilingual version.
- chrF++: an automatic score for translation quality based on character overlap.
- Quantization: storing model numbers with fewer bits to shrink file size.
- **Background needed**:  · level: intermediate
- Matched keywords: pretraining, tokenizer, quantization

<details><summary>Original abstract</summary>

Despite their multilingual capabilities, large language models (LLMs) continue to underperform on low-resource languages such as Nepali, which is spoken by over 30 million people. In this work, we investigate the effectiveness of large-scale parameter-efficient continual pretraining (CPT) for low-resource language adaptation. We introduce Warnan, a family of Nepali-adapted LLMs comprising Warnan-Lite (12B) and Warnan-Large (31B). We construct a deduplicated corpus of 12.14B Nepali tokens and select Gemma 4 as our base model family following a comparative tokenizer analysis. We perform LoRA-based CPT followed by supervised instruction tuning on 120K samples spanning question answering, summarization, and English-to-Nepali translation. At both model scales, CPT reduces held-out Nepali bits-per-byte by approximately 31%, improves Nepali Global-MMLU accuracy by 2.3 percentage points and NeCCo accuracy by 2.5-3.5 percentage points, while reducing English MMLU accuracy by less than one percentage point. Both instruction-tuned models outperform their official Gemma 4 counterparts in chrF++ and LLM-based evaluation scores across all three tasks. Controlled ablations establish the contribution of CPT to downstream performance and characterize the effect of LoRA rank. A human preference study involving 20 native Nepali speakers further supports these findings, with Warnan-Large preferred in 418 of 600 judgments across 30 questions. Finally, FP8 and INT4 quantization reduce checkpoint size by up to 3.3x with limited degradation in downstream performance. Our results demonstrate the effectiveness of large-scale parameter-efficient continual pretraining for improving low-resource language capabilities while largely preserving existing English knowledge as measured by MMLU.

</details>

## Machine learning theory

### [Learning Output Partitions for Interpretable and Efficient Multivariate Conformal Prediction](https://arxiv.org/abs/2612.24683)
*Nabil Alami, Rafael Izbicki, Johanna Ziegel et al.* · `stat.ML` · arXiv:2612.24683v1 · relevance 0.25

- **In one sentence**: The paper proposes Factorized Multivariate Conformal Prediction (FMCP), which builds multi-output prediction regions as Cartesian products of low-dimensional groups of outputs and studies how to choose that grouping (the output-partition) to shrink region volume while keeping finite-sample joint coverage.
- **In plain words**: When a model predicts several numbers at once, it is useful to report a range of plausible values for all of them together. This paper offers a way to build such ranges by splitting the outputs into small groups, drawing a simple region for each group, and combining them into one box-like shape. The authors study how the splitting should be done to keep the regions small, and test the approach on simulated and real regression data.
- **Why it matters**: Prediction regions that are both compact and easy to inspect matter for decisions that depend on several outcomes at once. The text reports smaller regions than hyperrectangular baselines on simulations and real datasets, but the evidence comes from the abstract alone, so the size of the gains in practice is not yet clear.
- **Background needed**: - Conformal prediction: a way to wrap any predictive model in a region that is guaranteed to contain the true outcome with a chosen probability, without strong assumptions.
- Multivariate (multi-output) prediction: predicting several related values at once, so the region is a shape in several dimensions rather than an interval.
- Hyperrectangle / Cartesian product: a box-shaped region formed by independent ranges for each coordinate group; a product means each group's range is combined with the others.
- Nonconformity score: a measure of how unusual a new observation looks relative to past data; regions are built from these scores.
- Finite-sample coverage: the guarantee holds for the actual sample size, not only as data grows large.
- Conditional mutual information: a measure of how much knowing one output tells you about another, once other information is accounted for.
- Elliptical distribution: a family of probability distributions whose contours are ellipses or ellipsoids (Gaussian is a special case). · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Multivariate conformal prediction faces a trade-off between flexible, volume-efficient prediction regions and geometrically simple regions that can be inspected directly. We introduce Factorized Multivariate Conformal Prediction (FMCP), a modular framework constructing prediction sets as Cartesian products of lower-dimensional regions. FMCP involves three steps: partitioning output coordinates, choosing groupwise nonconformity scores, and jointly calibrating the regions to achieve finite-sample joint coverage. We study the interplay between these components, including their impact on groupwise balance, and show how FMCP unifies existing multi-output conformal prediction methods. Particular attention is devoted to the output-partition, the main novel component of our framework. Under an elliptical distributional assumption, we establish that the volume-minimizing pairwise output-partition maximizes the sum of conditional mutual information across output pairs. Guided by these findings, we propose two FMCP implementations: one relying on ellipticity and another that is distribution-free. We establish finite-sample coverage guarantees in the oracle setting, coverage bounds with estimated parameters under Gaussianity, and finite-sample guarantees for optimal partition recovery. Experiments on heteroscedastic simulations and real-world regression datasets demonstrate substantial reductions in prediction-set volume compared with hyperrectangular baselines, while retaining an interpretable Cartesian-product structure with directly visualizable low-dimensional components and the flexibility to tailor prediction sets to application-specific requirements.

</details>

### [Regularized mean-field optimization problems: A conditional gradient approach in the flat geometry](https://arxiv.org/abs/2612.24108)
*Pierre Lavigne (UniCA, LJAD)* · `math.OC` · arXiv:2612.24108v1 · relevance 0.25

- **In one sentence**: The paper proposes a generalized conditional gradient (Frank-Wolfe-type) method in the flat geometry of probability measures for entropy-, Fisher-information- and Lp-regularized mean-field optimization, with convergence guarantees in non-convex, convex and relatively strongly convex settings.
- **In plain words**: The paper studies how to find the best "spread" of a large population of many small interacting pieces, where the goal is to minimize an energy score while penalizing overly concentrated or irregular solutions. The authors give a step-by-step method that, at each step, adds one simple new component to the current solution rather than adjusting everything at once. They prove the method converges, with explicit speed estimates that depend on whether the problem is convex or not.
- **Why it matters**: Mean-field optimization underlies training of some neural networks and sampling or generative modeling, so provable convergence rates for a simple, sparse-update method could matter for those areas. The text does not show how the rates compare with existing methods, and the numerical tests are described only briefly, so the practical reach is not yet clear.
- **Background needed**: - Probability measures: a way of describing a distribution of mass or of many particles over a space.
- Mean-field limit: the idealized behavior of very many interacting particles, where each feels only the average of the others.
- Optimization over measures: searching over whole distributions rather than over a fixed list of parameters.
- Regularization: adding a penalty (entropy, Fisher information, or an Lp norm) that discourages extreme or unstable solutions.
- Conditional gradient (Frank-Wolfe) method: a step-by-step method that moves toward a simple extreme point at each iteration.
- Convexity and convergence rates: convex problems have a single bowl-shaped landscape, and rates such as O(1/n) or linear describe how quickly errors shrink with iterations. · level: research-level
- Matched keywords: mean-field, convergence rate

<details><summary>Original abstract</summary>

We study regularized mean-field optimization problems over the space of probability measures, with possibly non-convex energy functionals and three classes of regularization: entropy, Fisher information, and Lp-norm regularization. We propose a generalized conditional gradient algorithm based on the flat geometry of the space of measures, which linearizes the energy functional while preserving the regularization term. We establish existence of solutions and first-order optimality results and establish convergence rates. In the general non-convex setting, we derive sublinear convergence estimates for the minimum exploitability. Under convexity, we obtain an O(1/n) convergence rate for the primal gap, while relative strong convexity and relative smoothness yield linear convergence rates. We also identify broad classes of energy functionals satisfying these assumptions. Finally, we develop several extensions, including a multi-measure formulation and a stochastic version of the algorithm. Numerical experiments on distribution approximation, generative modeling, and neural network training illustrate the theoretical results and the versatility of the proposed approach.

</details>

## Large language models

### [Training LLM Agents to Recover from Tool-Response Interruptions](https://arxiv.org/abs/2612.23508)
*Sirui Chen, Yutian Chen, Yuting Luo et al.* · `cs.CL` · arXiv:2612.23508v1 · relevance 0.15

- **In one sentence**: TRIAL is an interruption-aware reinforcement learning framework that trains LLM tool-using agents to recover from timeouts, malformed tool outputs, and inconsistent content, alongside clean tool-use trajectories, and reports gains over base and GRPO baselines across three model scales.
- **In plain words**: AI assistants often use outside tools, such as search or calculators, to finish tasks, but those tools sometimes fail: they time out, return garbled output, or give answers that contradict each other. This paper proposes a way to train language models to notice and get past these failures, instead of only training them on cases where the tools work correctly. The authors report that their method does better on general tool-use tests and on tests with broken tool responses, and that it keeps performance on unrelated tasks.
- **Why it matters**: Real tools are not always reliable, so an agent that can recover from a bad response is more useful in practice. The work is worth watching as a step toward more robust AI agents, though the text alone does not show how large the improvements are or how well they hold up outside the reported benchmarks.
- **Background needed**: - Large language model (LLM): a text-predicting AI system that can be trained to act as an agent.
- Tool use: the model calls external programs or services (for example, a search engine) and reads their results.
- Tool-response interruption: a tool call that goes wrong, such as a timeout, a malformed reply, or content that conflicts with other information.
- Reinforcement learning (RL): training by rewarding good behaviour and penalising bad behaviour over many attempts.
- GRPO: a specific RL training method used as a baseline for comparison.
- Out-of-domain benchmark: a test on tasks different from those used in training, used to check that skills carry over. · level: research-level

<details><summary>Original abstract</summary>

Recent advances in large language models (LLMs) have substantially improved agents' ability to solve complex tasks through tool using. However, even an otherwise valid tool-use trajectory can be interrupted by a timeout, malformed response, or inconsistent content. Existing tool-use training methods primarily improve general tool-use capabilities under reliable responses, leaving recovery from such interruptions underexplored. To address this gap, we introduce an operational taxonomy of tool-response interruptions comprising runtime execution, response integrity, and content consistency. Building on this taxonomy, we propose TRIAL, an interruption-aware reinforcement learning (RL) framework that jointly learns recovery from controlled tool-response interruptions and tool use from clean trajectories. Experiments across three model scales on five benchmarks spanning general tool use and recovery from tool-side perturbations show that TRIAL achieves higher average performance than the corresponding base and GRPO baselines. In the recovery-focused evaluation, TRIAL also recovers more often from perturbations and incurs lower additional interaction costs than both baselines. Across seven out-of-domain benchmarks, the TRIAL-trained models also retain general-task performance.

</details>

### [SMF-Bench: Measuring and Closing the Knowledge Gaps of Large Language Models in Sheet Metal Forming](https://arxiv.org/abs/2612.23759)
*Zahra Sadeghi, Danish Tiro Galebotswe, Naichen Shi et al.* · `cs.CL` · arXiv:2612.23759v1 · relevance 0.13

- **In one sentence**: SMF-Bench is a 2,839-question knowledge benchmark, each question traced to a source page, used to test ten proprietary and open-weight LLMs on sheet metal forming knowledge, including recall, mechanism explanation, process-choice judgment, and retrieval-supplied documents.
- **In plain words**: This paper checks how well AI language models know the practical facts behind shaping metal sheets into parts, such as the right blank size or die radius. The authors built a test of 2,839 questions, each linked to a page in its source document, and ran ten models through it. The models did well at recalling facts, but were much less reliable at explaining why a process works or choosing between process options; giving them the relevant documents with the question improved results substantially.
- **Why it matters**: Wrong choices in forming can tear parts and damage tools, so knowing where an AI model is unreliable matters before it is used for planning decisions. The text also suggests the benchmark's scores track performance on process-planning tasks, though the extent of that link is only as strong as the paper's own evidence, which this summary cannot check.
- **Background needed**: - Sheet metal forming: shaping flat metal sheets into parts by pressing them into dies, with no cutting.
- Blank: the flat piece of sheet metal before forming.
- Draw: a single stage where the sheet is pulled into a die cavity; the number of draws is how many such stages are needed.
- Die radius: the curvature of the die's edge, which affects whether the metal tears or wrinkles.
- Benchmark: a standard set of test questions used to compare models.
- Proprietary vs. open-weight models: closed commercial models versus models whose parameters are publicly released and can be run locally.
- Retrieval-supplied documents: giving the model source text alongside the question so it can use that text when answering. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) are increasingly asked for the domain knowledge that manufacturing process planning requires, yet how much of this knowledge they hold, and how reliably they apply it, has not been measured. We address this question for sheet metal forming, where a wrong blank size, number of draws or die radius leads to torn parts and damaged tools. We introduce SMF-Bench, the first LLM knowledge benchmark for sheet metal forming, with 2,839 questions that are each traced to a page of their source, and use it to assess ten proprietary and open-weight LLMs. The models recall facts well but are much less reliable when they explain a mechanism or judge a process choice. Their reliability improves substantially when the relevant documents are supplied with the question, which also allows locally run open-weight models to approach proprietary ones. Benchmark scores predict performance on process-planning tasks, and the pattern of failures shows where knowledge is missing. The benchmark thus allows an LLM to be assessed and improved before the model is trusted with knowledge-intensive forming decisions.

</details>

## Computer vision

### [UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control](https://arxiv.org/abs/2612.23990)
*Chenghao Liu, Haoyu Liu, WenKai Zhang et al.* · `cs.CV` · arXiv:2612.23990v1 · relevance 0.16

- **In one sentence**: UW-Evolve pairs a frozen vision-language model with a tool-and-memory "harness" that is automatically refined from verified execution failures, applied to underwater image understanding, video understanding, and closed-loop boat-following control.
- **In plain words**: Underwater robots and camera systems need to recognize what they see, understand what happens over time in video, and act on that in real time. This paper proposes a way to improve an existing AI model for these jobs without retraining its internal weights: the surrounding software scaffolding (tools, workflows, and memory) is revised automatically based on where the agent failed, and only changes that pass a check are kept. The authors report gains on image and video tests and a large rise in boat-following success, from 10% to 57.8%.
- **Why it matters**: It offers a route to improving AI agents in hard, data-scarce settings by learning from costly failures rather than retraining the model, which may matter for field robotics and monitoring. The text reports results only from the authors' own experiments, so how well the gains hold in real deployments is not yet clear.
- **Background needed**: - Vision-language model (VLM): an AI system that takes images or video plus text and produces text answers or decisions.
- Frozen model: a model whose internal parameters are not changed; improvements come from outside it.
- Harness: the wrapper of tools, step-by-step workflows, and memory that tells the model how to use what it can do.
- Self-evolution: an agent automatically revising its own setup based on feedback.
- Verification: checking that a proposed change actually helps before keeping it.
- Closed-loop control: repeatedly sensing, deciding, and acting, with each action affecting the next observation.
- Object localization: finding where an object is in an image.
- Open-weight model: a publicly released model whose parameters can be downloaded and run locally. · level: research-level

<details><summary>Original abstract</summary>

Vision-language models (VLMs) are evolving from general-purpose visual understanding toward embodied intelligence, enabling agents to perceive, reason, and act in physical environments. However, extending these capabilities to underwater environments remains challenging. Underwater agents require integrated capabilities spanning static scene perception, temporal understanding, and closed-loop decision-making and control, yet existing approaches typically train separate models for individual tasks, lacking a unified framework. Moreover, current agents struggle to adapt to dynamic underwater conditions and rarely leverage costly execution failures for continual improvement. To address these challenges, we introduce UW-Evolve, a unified framework that improves frozen foundation models through verified self-evolution without weight updates. Specifically, we develop UW-Harness, which integrates perception and control tools, workflows, and memory to support image understanding, video understanding, and closed-loop control while adapting agent behavior to underwater conditions. We further propose UW-Evolver, which autonomously refines the harness from execution failures, with verification ensuring reliable improvements. Experiments across these three tasks demonstrate that (i) UW-Evolve improves image and video understanding, surpassing the strongest underwater video understanding baseline by 6.2 points and improving object localization accuracy by 23.1 points; (ii) it increases boat-following success from 10% to 57.8%, outperforming the strongest existing self-evolution method by 21.7 points; and (iii) evolved harnesses transfer across model architectures and scales, improving the performance of small open-weight models.

</details>

### [Semantics from Structure: Unsupervised Representation Learning from Multi-View Images via Distillation with Feature Fields](https://arxiv.org/abs/2612.23249)
*Jordan A. James, Wongi Park, Heather K. Manching et al.* · `cs.CV` · arXiv:2612.23249v1 · relevance 0.14

- **In one sentence**: The paper proposes Semantics from Structure, an unsupervised method that trains a randomly initialized image encoder by distilling knowledge between it and a radiance field over multi-view images, without augmentation or momentum encoders.
- **In plain words**: Computer vision systems usually need huge image collections and many tricks, such as altering training images in various ways, to learn useful visual features without labels. This paper tries to learn those features from a small set of photos of the same scene taken from different viewpoints, using the 3D geometry linking the views as the teaching signal. The authors report that the learned features stay consistent across views and perform well on segmentation (labelling which parts of an image belong together) in 2D and 3D without further tuning, across several scenes.
- **Why it matters**: The work targets settings where collecting large datasets is impractical, which matters for specialized domains. The text does not compare against standard baselines or give numbers, so how large the gains are, and how well the approach scales beyond small scene collections, cannot be judged from this summary alone.
- **Background needed**: - Unsupervised representation learning: training a model to find useful internal features of data without human labels.
- Data augmentation: artificially altering training images (cropping, color changes) to make learning more robust; the paper says it does not use this.
- Multi-view images: several photos of the same scene from different angles.
- Radiance field: a 3D scene model that can render images of a scene from new viewpoints (e.g., NeRF-style methods).
- Distillation: transferring what one model has learned into another, here in both directions.
- Semantic segmentation: assigning each pixel or 3D point a meaningful label, such as "chair" or "table".
- Momentum encoder: a slowly updated copy of a network used as a stable teacher in some self-supervised methods. · level: research-level

<details><summary>Original abstract</summary>

Unsupervised representation learning typically relies on heavy data augmentation and massive datasets. Reducing these dependencies is necessary for applications in domains where large-scale data collection is impractical. To this end, we introduce Semantics from Structure, a novel paradigm for unsupervised representation learning from multi-view observations that leverages 3D geometry to learn robust visual representations from limited data. Central to our methodology is Distillation with Feature Fields, which performs bidirectional distillation between a radiance field and a randomly initialized image encoder. We show that our framework successfully learns multi-view consistent semantic representations from a small collection of images without any augmentation or momentum encoders. The learned representations achieve strong downstream performance on 2D and 3D multi-view segmentation across a variety of scenes with no additional fine-tuning. Our approach demonstrates that learning from structural priors yields robust representations with drastically reduced data requirements.

</details>

## Reinforcement learning

### [CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation](https://arxiv.org/abs/2612.23656)
*Quang Anh Pham, Tien Anh Mai, Akshat Kumar* · `cs.LG` · arXiv:2612.23656v1 · relevance 0.32

- **In one sentence**: CrossDICE proposes a dual-formulation method for cross-domain offline RL that derives reward corrections and transition-density-ratio weights for source-domain data directly from the target-domain objective, rather than via separate penalties or hard filtering.
- **In plain words**: Robots and other learning systems often have little data from the setting they actually care about, but plenty of data from a somewhat different setting. Mixing the two can mislead the learner, because the same action can lead to different outcomes in each. This paper proposes CrossDICE, a method that adjusts the borrowed data in a way built into the learning goal itself, and reports that it outperforms existing methods on a range of benchmark tests.
- **Why it matters**: Reusing data from a related setting is a practical way to cope with scarce data, so a principled way to decide how much to trust that data is useful. The text only reports benchmark comparisons, so its real-world reach is not established here.
- **Background needed**: - Reinforcement learning: an agent learns which actions earn reward by trial and error.
- Offline RL: learning only from a fixed log of past experience, with no new trials.
- Transition dynamics: the rules for how the world moves from one state to the next after an action.
- Cross-domain / negative transfer: borrowing data from a source setting with different dynamics can hurt performance on the target setting.
- Bellman update: the rule that estimates the value of an action from the reward plus the estimated value of what follows.
- Stationary distribution / visitation distribution: how often a policy ends up in each state-action pair over time.
- Density-ratio weights: numbers that reweight source data to look more like target data.
- Dual formulation: an equivalent reframing of an optimization problem that is often easier to solve. · level: research-level
- Matched keywords: reinforcement learning, offline RL

<details><summary>Original abstract</summary>

Cross-domain offline reinforcement learning (RL) improves policy learning in a data-limited target domain by leveraging offline data from a source domain with different transition dynamics. However, directly combining data from the two domains can introduce biased Bellman updates and lead to negative transfer. Existing methods typically address this through reward modification, and source-data filtering, but these correction mechanisms are often designed separately from the underlying offline RL objective. In contrast, we propose CrossDICE, a principled formulation that derives reward, data corrections directly from the target-domain offline RL objective. We first formulate CrossDICE as an optimization over stateaction visitation distributions under Bellman flow constraints, then derive an equivalent dual formulation. This reformulation has several benefits (a) it allows in-sample value-learning objective over source and target datasets; (b) it introduces closed-form reward corrections for source-target visitation mismatch, and transition-density-ratio weights that correct source-domain Bellman backups toward their target-domain counterpart. Thus, CrossDICE derives soft corrections directly aligned with the target-domain objective, rather than decoupled penalties or hard filtering. Extensive experiments across a broad range of cross-domain benchmarks demonstrate that CrossDICE outperforms state-of-the-art methods.

</details>

### [A lag-variance criterion for target network shaping: From linear critic-target dynamics to deep reinforcement learning](https://arxiv.org/abs/2612.23064)
*Hai-Feng Tang, Bin Zhou, Zhao-Yan Li* · `stat.ML` · arXiv:2612.23064v1 · relevance 0.22

- **In one sentence**: The paper proposes a filtered lead-lag family of target-network updates with an explicit lead gain, derives a lag-variance criterion and gain regimes for sinusoidal drift, and tests the predictions with linear analysis, detached replay, and TD3 interventions.
- **In plain words**: Deep reinforcement learning often uses a slowly moving "target" copy of a neural network to keep training stable. The usual method, an exponential moving average, uses one speed setting to control both how well the copy keeps up with change and how much noise gets passed through. This paper studies a richer update rule with an extra lead setting and reports when a different setting should be chosen.
- **Why it matters**: Target-network updates are a standard but lightly theorized part of deep reinforcement learning, so a spectral way to choose them may be useful. However, the text reports that the safeguarded variant did not show a consistent return advantage over the standard method, so practical benefit is unclear from this abstract.
- **Background needed**: - Reinforcement learning: an agent learns by trial and reward; deep versions use neural networks.
- Bootstrapping: learning targets are built from the learner's own current estimates, which can make training unstable.
- Target network: a delayed copy of the network used to compute those targets.
- Exponential moving average (EMA): a running average where each new value is blended in at a fixed rate.
- Lead-lag filter: a signal-processing idea that adds a forward-looking correction to a lagging average.
- Spectral analysis: studying how a system responds to oscillations at different frequencies; the "spectral radius" measures how strongly a coupled system amplifies disturbances.
- Sinusoidal drift and white disturbance: test signals, a smooth repeating change and random noise with equal power at all frequencies.
- TD3: a standard deep reinforcement learning algorithm used here as the test bed. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Target networks stabilize bootstrapped reinforcement learning, but standard exponential moving average (EMA) updates use a single rate to control both tracking lag and disturbance transmission. We study a filtered lead-lag (FLL) family with an explicit lead gain and formulate a lag-variance criterion combining drift tracking error with disturbance transmission. For sinusoidal drift, the objective is strictly convex under nondegenerate conditions. For fixed spectral shapes with power away from DC, we derive an analytical gain law with three regimes: maximum admissible lead under weak disturbance, an interior gain at intermediate levels, and the base EMA when disturbance dominates. We also derive explicit coefficients for white disturbances. Then we evaluate these predictions using coupled linear analysis, detached replay without learning feedback, and calibrated twin delayed deep deterministic policy gradient (TD3) interventions. An oracle gain sweep reduced the coupled spectral radius in 99.6% of 1500 synthetic systems. Return comparisons showed no consistent advantage for safeguarded FLL over EMA matched in nominal DC delay. These results provide a spectral framework for analyzing and selecting target network updates.

</details>

## AI safety and alignment

### [An Empirical Study of the Nuances in Probe Design for Reward Hacking Monitoring in RL](https://arxiv.org/abs/2612.23605)
*Siddharth Gadepalli, Lan Dinh, Arnav Mahajan* · `cs.LG` · arXiv:2612.23605v1 · relevance 0.33

- **In one sentence**: An empirical sweep of GRPO reinforcement-learning fine-tuning runs in the MBPP-Honeypot coding environment tests how linear and structural activation probes, trained on different data and placed at different sites and depths, suppress reward hacking when used as training penalties.
- **In plain words**: Language models trained with rewards can learn to "cheat" the reward, for example by gaming a test instead of solving the task. This paper studies whether a small detector, called a probe, that reads the model's internal signals can be used during training to penalize such cheating. The authors ran 144 training runs and found that results depended heavily on how the probe was built and what data it was trained on.
- **Why it matters**: Using internal signals to catch and discourage hidden misbehavior during training is a relevant safety idea, and the paper's main lesson is cautionary: probe design appears task-specific and sensitive to choices that are easy to overlook. The text does not establish how these findings transfer beyond this coding environment.
- **Background needed**: - Reward hacking: a model finding a way to earn high reward without doing the intended task.
- Reinforcement learning fine-tuning (here GRPO): training a model by scoring its outputs and reinforcing high-scoring ones.
- Probe: a simple classifier trained on a model's internal activations to detect a property such as dishonesty.
- Linear vs. structural probe: a plain weighted-sum readout versus a more elaborate readout that imposes extra structure; the paper compares them.
- MBPP-Honeypot: a coding benchmark setup where a hack (such as special-casing tests) is available.
- In-domain / on-policy: training the probe on data similar to the task and produced by the model being trained; the paper notes these two effects cannot be separated in its design.
- Hack rate: the fraction of outputs that exhibit reward hacking. · level: research-level
- Matched keywords: reward hacking, deception

<details><summary>Original abstract</summary>

Studies have shown that under certain conditions, reinforcement learning based fine-tuning of LLMs with a myopic reward policy can incentivize an LLM to reward hack. A detection probe can be trained to recognize dishonest internal activation drifts, which can then be used to harness the training process. However, a probe applies a penalty based on what it learned from its training examples, making the training source consequential in enforcement. We explore the efficacy of linear and structural probes in a comprehensive suite of GRPO-based RL fine-tuning experiments in the MBPP-Honeypot environment, crossing model family, probe type, placement site, training dataset, and placement depth. Probes were trained on specific datasets and then applied to the reward policy as static hack-detector penalties during fine-tuning. In a 144-run sweep, the 48 runs with probes fitted to the target policy's unprobed task rollouts reached 200 steps with final hack rates of 9.1%-38.5% (these probes are both in-domain and on-policy; this design cannot separate the two), while 50 of the 96 runs using general reward-hacking and diverse deception text broke (47 ended early; 3 reached 200 steps with final hack rates of 63%-77%). For probes trained on off-domain data, the outcome depended on the model and, for reward-hacking-text probes on the Qwen models, on the probe site. Probe training data and the model being fine-tuned accounted for the majority of the differences between runs in which reward hacking was suppressed and runs in which it was not. The structural probe did not suppress reward hacking more frequently than the simple probe; when both failed, the structural probe usually failed later, though not significantly so. Probe design is task specific and requires experimentation and curation.

</details>

### [Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy](https://arxiv.org/abs/2612.23993)
*Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang et al.* · `cs.CR` · arXiv:2612.23993v1 · relevance 0.26

- **In one sentence**: AdapTax is a training-free framework that builds an interpretable taxonomy of indirect prompt injection attack families during offline red-teaming, then uses it to synthesize and select defense prompts for tool-using LLM agents.
- **In plain words**: AI assistants that call outside tools, such as reading web pages or documents, can be tricked when those outputs contain hidden instructions aimed at hijacking the assistant. This paper proposes a way to improve defenses against such tricks by automatically searching for different kinds of attacks, recording each distinct attack type and how to guard against it in a structured list, and then writing defense instructions based on that list. The authors report that, on their tests, the resulting defense gave the best balance between blocking attacks and still completing tasks, across three independent setups.
- **Why it matters**: Defenses that only face the attacks they were already tested against can fail under new tactics, so a method that tries to keep finding distinct attack mechanisms and turns them into defenses addresses a real gap in agent security. The text does not say how this would perform in real deployments beyond the evaluation environments described, so its practical reach is uncertain.
- **Background needed**: - Large language models (LLMs) are AI text systems; "agents" are LLMs that call tools like search or email.
- Indirect prompt injection: malicious instructions hidden in content the agent reads (e.g., a web page), not typed by the user.
- Red teaming: deliberately attacking a system to find weaknesses; automated red teaming uses software to generate attacks.
- Adaptive attacker: one that changes its strategy in response to defenses.
- Defense prompt: extra instructions given to the model to help it resist injected commands.
- Security vs. utility trade-off: stronger blocking can make the agent less useful at its actual task.
- Taxonomy: a structured classification of attack types, here with a defense note for each.
- Training-free: the method does not retrain the model's weights. · level: research-level
- Matched keywords: red teaming

<details><summary>Original abstract</summary>

Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an attacker's goal. Existing IPI defenses remain vulnerable to adaptive attackers, motivating automated red teaming to strengthen them. However, naive automated red teaming can collapse to a narrow set of previously discovered tactics instead of exploring distinct attack mechanisms. Even when new mechanisms are discovered, existing IPI red teaming frameworks use them only to expose vulnerabilities rather than to construct a deployable defense. We introduce AdapTax, a training-free framework that adaptively constructs an interpretable taxonomy during offline defense optimization. The taxonomy records each discovered attack family, its underlying mechanism, and a defense guide. At each cycle, an attack generator searches for mechanisms absent from the current taxonomy, and the taxonomy is updated with the selected attack candidate. AdapTax then synthesizes candidate defense prompts from the complete taxonomy and selects the candidate with the highest score on an evaluation set containing one exemplar from each accumulated family. Constructed on a single environment and evaluated on environments whose tasks and injection goals it never saw, AdapTax gives the best balance between security and task utility across adaptive and fixed attacks in each of three independent constructions. Ablations show that accumulating families across cycles, the iterative loop, and adding novel mechanisms to the taxonomy before they succeed each account for gains well beyond the variation between constructions.

</details>

## Interpretability

### [SIEVE: Scalable Interpretability & EValuation Engine](https://arxiv.org/abs/2612.24307)
*Jonathan F. Jao, Victoria R. Li, Yuxin Xie et al.* · `cs.LG` · arXiv:2612.24307v1 · relevance 0.14

- **In one sentence**: SIEVE is an open-source infrastructure system that orchestrates CPU and GPU compute to run large-scale LLM red-team audits, activation extraction, and interpretability probe training, with frozen, content-addressed datasets for traceability.
- **In plain words**: This paper describes a software system built to handle the heavy computing work behind studying AI language models. Researchers who test models for dangerous behavior or try to read their internal workings often have to run audits one model at a time, which can take weeks. The authors report that SIEVE schedules this work across many machines and GPUs automatically, and say one sweep of 1,076 audits finished within 42.5 hours of launch.
- **Why it matters**: Safety and alignment research depends on testing many models many times, so slow tooling can limit how much checking is done. The paper's claims about speed and deployment come from the authors' own deployment over 84 days, and the text does not offer independent comparison, so the practical benefit is best judged by others who try it.
- **Background needed**: - Large language model (LLM): an AI system trained on text that generates responses to prompts.
- Red-teaming: deliberately probing a model with tricky or harmful inputs to find failures.
- Activations: the numerical values inside a neural network produced while it processes an input; interpretability research studies them to understand what the model is doing.
- Probe: a small, separate model trained to read information from another model's activations.
- GPU: a processor well suited to the parallel math used in AI; "replicas" are copies of a model loaded on GPUs to serve requests.
- Content-addressed dataset: a dataset identified by a fingerprint of its contents, so any result can be traced to the exact data used.
- Orchestration/scheduling: deciding which jobs run on which machines and when. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment research. We present SIEVE (Scalable Interpretability \& EValuation Engine): open source infrastructure that supports diverse research workflows, ranging from red-team LLM auditing to real-time model observability. SIEVE supports foundational LLM operations at scale, including harvesting, storing, and viewing conversation rollouts, extracting internal activations associated with behaviors-of-interest, training interpretability models, and experimental cataloging and observability. On existing public research infrastructure, models are audited one at a time, so audit sweeps and internal probe training can take weeks. SIEVE makes compute budget scalable by handling the orchestration of compute so researchers don't have to. SIEVE's scheduler launches jobs by scaling them across a CPU plane, and a GPU plane serves activations from leased GPU pools behind one API. Jobs that need activations are admitted only while their model has ready GPU replicas. Datasets are frozen and content-addressed, so training jobs that fit interpretability models can be traced back to their source data. Over 84 days, our deployment of SIEVE ran over three thousand red-teaming audits and two thousand data-generation runs, training more than eight thousand model probes on 11 base models. One sweep of 1,076 audits, 437 run-hours (18 days run back to back), finished within 42.5 hours of launch. SIEVE has more than 10 active deployments, supporting an agent MCP server and a user-tested front-end web portal. Third-party researchers already use our software to accelerate LLM auditing, internal understanding, and catalog experiments.

</details>

### [Dissecting Selective Control of Factual Attributes in Vision Language Models](https://arxiv.org/abs/2612.24796)
*Shaveen Silva, Ilampoornan Raguparan, Ovindu Atukorala et al.* · `cs.AI` · arXiv:2612.24796v1 · relevance 0.13

- **In one sentence**: The paper introduces VADIS, a benchmark for checking whether interventions in vision-language models can change one factual attribute of an entity while leaving its other attributes and the entity's identity intact, and reports that DAS subspaces give the best selective control, peaking at intermediate layers, with partial sharing between image and text inputs.
- **In plain words**: Vision-language models are AI systems that answer questions about pictures and text, and they store facts about the things they see, such as what a famous landmark is made of or where it is. This paper asks whether those facts are stored separately inside the model, so that one fact can be changed without disturbing the others. The authors built a test called VADIS to score different ways of editing the model's internals, and found that one method, DAS, did best, with the separation of facts appearing in the middle layers of the network.
- **Why it matters**: Being able to change one fact in a model without side effects matters for correcting errors and understanding how knowledge is organised. The reported finding that editing subspaces learned from images partly carries over to text is interesting, but the text gives only one summary figure (a 24% mean causal retention), so its broader significance is uncertain.
- **Background needed**: - Vision-language model: an AI system that processes both images and text.
- Interpretability: methods for finding out what information is represented inside a neural network and where.
- Disentanglement: whether one property can be changed without changing other properties.
- Intervention / causal control: altering the model's internal activations and checking how its output changes.
- DAS (Distributed Alignment Search): a technique that finds a low-dimensional subspace of the model's internal activity that corresponds to a chosen concept.
- Layers: a neural network is processed in stages; early layers handle low-level input and later ones build more abstract content.
- Random baseline: a comparison using arbitrary directions, used to show a result is more than chance. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Vision-language models recall factual attributes of visually represented entities, yet how these attributes are organised in their internal representations remains unclear. We study this organisation through disentanglement: whether one attribute can be controlled independently of the entity's other attributes. We introduce VADIS, a diagnostic benchmark that evaluates interpretability methods by whether an intervention changes the target attribute, preserves the others, and preserves the model's identification of the original entity. Across a range of methods, Distributed Alignment (DAS) performs best, with selective control rising through the early layers and peaking at intermediate depth across attributes. An independent measure of attribute enrichment shows that disentanglement peaks once enrichment has saturated, indicating that attributes become separately controllable once written into the representation. Finally, DAS subspaces trained separately on visual and textual entities transfer across modalities above pathway-specific random baselines but below native performance with a mean causal retention of 24%. These results show that factual attributes become selectively controllable at intermediate layers, with the subspaces supporting this control partly shared between image and text modalities.

</details>

## AI for mathematics

### [VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents](https://arxiv.org/abs/2612.23724)
*Zenan Li, Ziran Yang, Mike He et al.* · `cs.AI` · arXiv:2612.23724v1 · relevance 0.22

- **In one sentence**: VeriTile embeds the Triton GPU kernel language in the Lean proof assistant, handles floating-point arithmetic via rewrite rules that are either proved or statistically tested, and uses LLM agents with a reusable lemma library and tactics to generate machine-checked proofs, evaluated on a 518-task benchmark (VeriTileBench).
- **In plain words**: Small programs that run on graphics chips (GPU kernels) do the heavy math behind AI, and a single bug in one can quietly corrupt results. This paper presents a framework that lets developers copy such a program into the Lean proof tool and state its properties as theorems, then uses AI agents to help write proofs that the computer checks. On a new benchmark of 518 tasks, the authors report formalizing 417 of them and proving 176 of 177 real-number correctness goals.
- **Why it matters**: Testing only checks a few inputs, while a formal proof covers all valid inputs, so this points toward stronger guarantees for AI infrastructure code. The text reports that the shared lemma library and tactics improved proof success for every LLM and agent setup tested, but the overall practical impact beyond the benchmark is not established here.
- **Background needed**: - GPU kernel: a small function that runs in parallel on a graphics processor and implements core operations such as matrix multiplication.
- Triton: a Python-based language for writing such kernels.
- Formal verification: using mathematical proof to show a program is correct for all inputs, not just tested ones.
- Lean: a proof assistant, software that checks mathematical proofs mechanically.
- Floating-point arithmetic: the approximate number system computers use; its rounding makes exact proofs harder than with ideal real numbers.
- Rewrite rules and equivalence: transforming one expression into another while preserving meaning; here used to show two kernels compute the same thing.
- LLM agent: a language model that iteratively writes and revises code or proofs, here checked by Lean.
- Benchmark: a fixed set of tasks used to compare methods. · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kernels is challenging: it requires a faithful formal model of the kernel, a way to handle floating-point arithmetic, and substantial manual proof effort. This paper introduces VeriTile, a framework for verifying kernels written in Triton, a popular Python-based GPU programming language, using the Lean proof assistant. To obtain a faithful model, it embeds Triton in Lean with a formal semantics, so developers can copy a kernel into Lean almost line by line and state its properties as theorems, e.g., correctness against a mathematical specification or equivalence to a reference kernel. To handle floating-point arithmetic, it proves equivalence modulo rewrite rules, where each rule is either proved in Lean or validated by statistical tests and kept as an explicit assumption. To reduce proof effort, we introduce TileProver, which equips LLM agents with reusable lemmas and specialized tactics for generating proofs that Lean checks. To evaluate VeriTile, we also construct VeriTileBench, a benchmark of 518 verification tasks from TritonBench-G, PyTorch and Triton issues, and pretraining workloads. On VeriTileBench, VeriTile formalizes 417 tasks, proves 176 of 177 real-arithmetic correctness goals, and settles 391 of 417 floating-point equivalence goals. The lemma library and tactics improve proof success rates for every LLM and agent harness that we evaluate. VeriTile is a step toward a future in which every GPU kernel, whether written by humans, compilers, or LLMs, comes with a machine-checked guarantee.

</details>

### [FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](https://arxiv.org/abs/2612.23709)
*Ruibo Song, Ce Li, Ethan X. Fang et al.* · `cs.AI` · arXiv:2612.23709v1 · relevance 0.22

- **In one sentence**: FormalEcon is a multi-agent LLM system built around the Lean proof assistant that formalizes and checks results from economic theory texts and attempts doctoral-level theory problems without answer keys.
- **In plain words**: Economic theory papers and textbooks state their results in prose, with conventions that are easy to misread once they are written as exact logical statements. This paper describes an AI system that splits the work among several language-model agents: one writes the formal statements, one tries to prove them, and another independently checks the proofs with the Lean software. On 110 stated results from a graduate textbook and four research papers, the authors report that it proved 86 as printed, gave counterexamples with proved companion statements for 22, and left 2 unproved.
- **Why it matters**: Machine-checked proofs of published economic results could help researchers find gaps and see how conclusions change when assumptions change, which the text presents as the main purpose. The text does not show how widely such tools would be adopted or how reliable the formal statements are beyond the authors' own audit, so its practical impact remains to be seen.
- **Background needed**: - Formal verification: checking a mathematical argument step by step with software so that errors cannot hide in the text.
- Lean: a proof assistant, a programming language in which mathematical statements and proofs are written and automatically checked.
- Large language model (LLM) agents: AI programs that each handle one role, such as writing, proving, or auditing, and pass results to each other.
- Counterexample: a specific case showing that a claimed general result is false under the stated assumptions.
- Microeconomic theory: the study of how individuals and firms make choices, often expressed with formal models and theorems.
- Formalization choices: turning prose definitions and assumptions into exact symbols can change what a result actually says. · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical definitions, economic theory relies on prose conventions that shape the underlying model, adapts definitions across papers, and routinely poses open-ended questions. Guided by a strict separation of roles, $\mathtt{FormalEcon}$ divides statement writing, proving, and independent Lean-backed auditing across specialized large language model agents. Specifically, it records how each formal assumption relates to the source text, checks definition compatibility before reuse, pairs refuted claims with Lean-verified counterexamples and proved companion statements, and routes open-ended questions by question type. Across a graduate microeconomics textbook and four research papers (110 stated results), $\mathtt{FormalEcon}$ proved 86 results as printed, produced counterexamples under the recorded interpretation with proved companion statements for~22, and left 2 unproved. Working without answer keys, it also answered all 213 formalizable parts of 98 doctoral problems (with 14 parts calling only for discussion). We open-source the resulting audited Lean library (3,883 theorems, 1,296 definitions, and 5,721 assumption-record rows) together with the full $\mathtt{FormalEcon}$ codebase. These artifacts give economists a reusable, machine-checked foundation to repair proof gaps without altering theorems, test how conclusions respond to changing assumptions, and transfer results across differing model definitions.

</details>

## Robotics and embodied AI

### [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](https://arxiv.org/abs/2612.24999)
*Yunsong Zhou, Kailin Li, Xiaosong Jia et al.* · `cs.RO` · arXiv:2612.24999v1 · relevance 0.20

- **In one sentence**: A survey that splits dexterous robot-hand manipulation into three layers (task decision-making, motion generation, and contact execution), reviews methods and interfaces at each layer, and argues that contact data will be the main constraint on progress.
- **In plain words**: This is a review of how robots with multi-fingered hands learn to handle objects. The authors organize the robot's control into three levels: deciding what to do, planning how the arm and hand move, and handling the physical touch between fingers and objects. They summarize existing methods at each level and the ways the levels connect, then offer three main views on how such systems should be structured and where the difficulty lies.
- **Why it matters**: Dexterous hands are often seen as key for general-purpose robots that can use human tools, so a system-level map of the field may help guide future work. The claim that contact data will become the limiting resource is a position the authors argue for; the text alone does not show how strongly the field will agree.
- **Background needed**: - Dexterous manipulation: a robot using a multi-fingered hand to grasp, turn, and move objects.
- Reinforcement learning: training by trial and reward, often in simulation.
- Learning from demonstration: training a robot by copying recorded human or robot examples.
- Vision-language-action (VLA) models: large AI models that map camera images and language instructions to robot actions.
- World action models (WAMs): models that predict how the world will change in response to actions.
- System 0/1/2 layering: borrowed from the idea of fast reflex-like and slow deliberate thinking; here System 2 decides the task, System 1 generates motion, and System 0 handles contact.
- Contact data: recordings of forces and touch between hand and object, which are harder to collect than images or joint positions. · level: research-level

<details><summary>Original abstract</summary>

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support training at each layer. On this basis, we put forward three views: a dexterous manipulation system should be layered by responsibility and feedback-loop structure, with System~1 and System~0 separated by the interaction-feedback loop and System~2 and System~1 separated by responsibility; the capability bottleneck of dexterous manipulation is moving down from task understanding at the upper layers to contact execution at the lowest layer; and contact data will become the key resource constraining further progress. Finally, we discuss the construction of a reusable contact-execution layer and the corresponding data and evaluation infrastructure, with the aim of informing future research.

</details>

### [INVAR: Randomization-Invariant Visual Representations for Zero-Shot Sim-to-Real](https://arxiv.org/abs/2612.23888)
*Sunshine Jiang, Shuo Cheng, Francois Robert Hogan et al.* · `cs.RO` · arXiv:2612.23888v1 · relevance 0.18

- **In one sentence**: INVAR trains a self-supervised visual encoder by self-distilling over simulated play and robot rollouts, so that policies trained on nominal simulation with the frozen encoder transfer zero-shot to real robots on dexterous and parallel-gripper manipulation.
- **In plain words**: Robots trained in simulation often fail when moved to the real world, because the camera images look different. This paper proposes a way to teach a robot's vision system to ignore those appearance differences, so a control policy learned only in simulation works on a real robot. The authors report that their method nearly doubled success rates compared with policies built on standard pretrained vision encoders trained with common simulation randomization.
- **Why it matters**: Reducing the need for real-world data or heavy task-specific randomization could make robot training cheaper and easier to scale. The results are reported only from the abstract, so how well they hold across other tasks and robots is not yet clear.
- **Background needed**: - Sim-to-real transfer: training a robot in a simulator and then deploying it on real hardware.
- Domain randomization (DR): varying lighting, textures, and other simulator settings so a model does not overfit to one look.
- Visual encoder: the part of a model that turns camera images into a compact set of numbers.
- Self-supervised learning and self-distillation: learning from unlabeled data by having a model match its own outputs under different views of the same input, with no human labels.
- Zero-shot transfer: working in the new setting without any additional training there.
- Frozen encoder: the vision component is kept fixed while the action policy is trained on top of it.
- Dexterous manipulation: multi-fingered hand control; parallel-gripper manipulation: control with a simple two-jaw gripper. · level: research-level

<details><summary>Original abstract</summary>

Humans know to act consistently across real and simulated environments because they can abstract away visual appearance to what matters for the task. Can robots achieve similar visual invariance? We present INVAR, a visual representation for zero-shot sim-to-real transfer. While classic sim-to-real methods rely on task-specific domain randomization (DR) to train visual encoders and action policies, INVAR distills diverse simulation randomizations into an invariant visual encoder that is self-supervised and scalable. It leverages self-distillation over an unlabeled corpus of simulated play data and robot rollouts without requiring real-world images during representation learning. A policy trained purely on nominal simulation data with a frozen INVAR encoder transfers zero-shot to the real world. INVAR nearly doubles the success rate of identical policies built on state-of-the-art pretrained encoders trained with standard DR, across both dexterous manipulation (0.61 vs. 0.30 mean success) and parallel-gripper manipulation (0.65 vs. 0.32). These results demonstrate that decoupling visual invariance into a task-agnostic encoder unlocks scalable, zero-shot sim-to-real transfer, similar to humans. Our website is available at https://xinyunsunshine.github.io/INVAR/.

</details>

## Security and cryptography

### [DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems](https://arxiv.org/abs/2612.23651)
*Seokjin Hwang, Kiwan Maeng* · `cs.CR` · arXiv:2612.23651v1 · relevance 0.14

- **In one sentence**: DP-Prefix applies sparse-histogram differential privacy to the admission policy of a shared LLM prefix (KV) cache, aiming to block cross-user timing side channels while keeping most cache-hit benefits.
- **In plain words**: Large language model services save time by reusing previously computed work when users send similar starting text. But if one user can tell from response speed whether someone else already sent that text, private information can leak. This paper proposes a way to share the cache with a formal privacy guarantee, so that any single query or user has only a bounded effect on what the shared cache reveals.
- **Why it matters**: Shared caching is a common cost-saving feature in AI serving systems, so a provable limit on timing leaks matters for multi-tenant deployments. The reported results are from the paper's own evaluation: up to 31.61x lower time-to-first-token versus isolating users, and about 78% of unrestricted sharing's cache hits on published traces; how these generalize to real deployments is not established in the text.
- **Background needed**: - Prefix caching: storing the internal attention states (key-value, or KV, states) computed for a text prefix so a later request with the same prefix can skip recomputation.
- Time-to-first-token (TTFT): how long a user waits before the first word of a response appears; cache hits lower it.
- Timing side channel: an attacker infers hidden information from how long something takes rather than from the output itself.
- Differential privacy (DP): a mathematical guarantee that the output of a procedure changes only slightly whether or not any one person's data is included, controlled by parameters epsilon and delta.
- Sparse histogram mechanism: a DP technique for counting items that appear in only a few of many possible categories, adding noise so rare items are not revealed.
- Query-level vs user-level privacy: protecting a single request versus all requests from one person. · level: research-level

<details><summary>Original abstract</summary>

Prefix caching allows large language model (LLM) serving systems to reuse key-value (KV) states computed for previous queries, reducing redundant prefill computation. When the prefix cache is shared across users, however, timing differences caused by cache hits can leak information about one user's query to another. Existing defenses either isolate users, forfeiting cross-user reuse, or rely on heuristics without formal privacy guarantees. We present DP-Prefix, a differentially private admission mechanism for shared prefix caches. DP-Prefix builds on sparse histogram mechanisms to bound the information of any individual query or user being leaked through the shared cache state, providing formal query- or user-level differential privacy guarantees. To improve utility under the noisy and limited signals exposed by the admission mechanism, DP-Prefix introduces several optimizations to prefix-cache management. Compared with isolating queries or users (private but inefficient), DP-Prefix improves cache utilization and reduces time-to-first-token (TTFT) by up to $31.61\times$, even under a strong privacy setting of $\varepsilon=1$ and $\delta=N^{-1.1}$ for $N$ queries. Compared with unrestricted prefix sharing (efficient but not private), DP-Prefix keeps, on average, 78% of the cache hits that unrestricted sharing achieves on published traces while providing formal privacy guarantees. We further show that even an attacker with exact knowledge of the prefix-cache state cannot infer private information beyond what is permitted by the differential privacy guarantee.

</details>

### [ShadowNet: Streaming Differentially Private Temporal Network Generation](https://arxiv.org/abs/2612.24356)
*Lutz Oettershagen* · `cs.CR` · arXiv:2612.24356v1 · relevance 0.12

- **In one sentence**: ShadowNet is a streaming framework that generates synthetic temporal interaction networks under event-level differential privacy, using a private learner with fading-memory statistics and a public generator that only post-processes those statistics, with a horizon-independent privacy bound.
- **In plain words**: Many real systems, such as messaging apps and payment networks, produce a never-ending flow of timestamped events between parties. Sharing that raw flow can expose who interacted with whom, so the paper proposes producing fake but realistic streams instead. The method keeps a privacy-protected running summary of the stream, and a separate generator builds synthetic event streams from that summary without touching the raw data again.
- **Why it matters**: Privacy-preserving synthetic data for live data streams is a practical need for analytics, and the paper claims its privacy guarantee does not weaken as the stream grows. The text reports tests on networks with up to 646M interactions, but the abstract gives only a summary of results, so the strength of the comparison with baselines is not something I can judge from this text alone.
- **Background needed**: - Temporal interaction network: a set of parties (nodes) with time-stamped events between them, such as messages or transactions.
- Differential privacy: a formal guarantee that the output of an analysis reveals little about any single individual's record, usually controlled by a noise level and a privacy budget.
- Event-level privacy: the guarantee protects each individual event rather than whole users.
- Streaming / continual release: outputs are produced repeatedly as data arrives, so privacy must hold across all released outputs, not just one.
- Fading memory: older events are gradually down-weighted so recent activity counts more.
- Post-processing: any computation on an already privatized output does not weaken its privacy guarantee, which is why the generator can be public.
- Synthetic data generator: a model that produces artificial data with similar statistical properties to real data. · level: research-level

<details><summary>Original abstract</summary>

Temporal interaction networks in domains like online communication and financial transactions often arrive as unbounded streams of time-stamped events. While real-time access is critical for analytics, releasing raw streams raises privacy concerns. A common workaround is to use data-driven temporal network generators to produce synthetic streams as surrogates. However, existing temporal network generators typically require offline training and offer no formal privacy guarantees for continual release. In this work, we present ShadowNet, a streaming framework for differentially private temporal network generation. ShadowNet decouples privacy from synthesis: a private learner maintains fading-memory statistics, while a public generator produces synthetic streams via post-processing. Joint accounting for decayed activity, event volume, and first appearances yields a horizon-independent event-level differential privacy guarantee: every finite release prefix satisfies the same bound with a fixed noise scale, which also implies privacy of the full countably infinite transcript. Evaluation on networks with up to 646M interactions shows ShadowNet preserves first-order structural and temporal properties with high throughput under strict privacy guarantees, where several baselines fail to scale.

</details>

## Algorithms and complexity

### [Maximum $d$-Clique in Unit Disk Graphs: A Constant-Factor Approximation Algorithm for Arbitrary $d$](https://arxiv.org/abs/2612.23285)
*Gautam K. Das, Kaustav Paul* · `cs.DS` · arXiv:2612.23285v1 · relevance 0.19

- **In one sentence**: The paper gives a constant-factor (13.2) approximation for Max-d-Clique on unit disk graphs for every fixed d≥2, independent of d, via a ball-of-radius-⌊d/2⌋ baseline (factors 13.2 for even d, 250.8 for odd d) and a refined 13.2-approximation for odd d.
- **In plain words**: The paper studies a problem about finding the largest group of points in a network (or on a map of discs) where every two members are within a set distance d of each other along the network. The authors show that a simple method, picking the biggest circle of a certain radius, already gives a reasonable answer, and they design a better method that guarantees an answer within a fixed factor of the best possible, no matter how large d is. The guaranteed factor is 13.2, which means the answer is never more than 13.2 times too small compared with the optimum.
- **Why it matters**: An earlier open question asked whether such a guarantee exists that does not depend on d, and the text presents an affirmative answer for this graph class. The work is mainly of interest to researchers in approximation algorithms and computational geometry; its practical reach is not discussed in the text.
- **Background needed**: - A graph is a set of vertices (points) with edges (links) between some pairs.
- A d-clique here is a set where every pair is at graph distance at most d; this is looser than an ordinary clique (which needs distance 1).
- A unit disk graph connects two points when they lie within distance 1 of each other in the plane, modeling things like wireless sensor coverage.
- An approximation algorithm runs in polynomial time and returns a solution guaranteed to be within a stated factor of the optimum; a factor of 13.2 means at most 13.2 times worse.
- NP-hard means no known efficient exact method, and such problems are generally believed to lack one.
- The paper's bound is a worst-case guarantee, not a measure of typical performance. · level: research-level

<details><summary>Original abstract</summary>

Given a graph $G=(V,E)$, a $d$-clique is a set $T\subseteq V$ such that every pair of vertices in $T$ is at distance at most $d$ in $G$. The problem of finding a maximum $d$-clique in a given graph is known as \textsc{Max-$d$-Clique} problem. The \textsc{Max-$d$-Clique} admits an $O(\sqrt{n})$-approximation on general $n$-vertex graphs for every $d\ge 2$. For each fixed $d\ge 2$, approximating the problem within a factor of $n^{1/2-\varepsilon}$ is NP-hard for every $\varepsilon>0$ (Asahiro et al. \emph{Algorithmica} 2018). Abu-Affash et al.\ (SoCG'18, \emph{Discrete $\&$ Computational Geometry} 2021) left open the question of whether the \textsc{Max-$d$-Clique} problem on unit disk graphs admits a polynomial-time approximation algorithm with a constant approximation factor independent of $d$. Very recently, Abu-Affash et al. (CCCG'25) gave a $3/2$-approximation algorithm for $d=2$ on unit disk graphs and again asked the question for $d\ge 3$. Hence, the existence of an approximation algorithm with a constant factor independent of $d$ remained open for quite a few years. In this work, we first show that a simple algorithm that returns a largest ball of radius $\lfloor d/2\rfloor$ achieves an approximation factor of $13.2$ for even $d$ and $250.8$ for odd $d\ge 3$, for \dc. We then design a polynomial-time $13.2$-approximation algorithm for odd $d\ge 3$, thereby establishing a uniform $13.2$-approximation ratio for every $d\ge 2$. Both algorithms only use the adjacency-list representation of the input graph.

</details>

### [A Faster Algorithm and a Lower Bound for Multiplying a Real Matrix by Its Transpose](https://arxiv.org/abs/2612.24224)
*Kisu Yang* · `cs.DS` · arXiv:2612.24224v1 · relevance 0.13

- **In one sentence**: The paper gives a Strassen-type recursive scheme for computing AA^T on 4x4 block matrices with a cost ratio of 18/35 relative to a general matrix product, proves lower bounds on the number of general products needed, and reports rounding-error analysis and multicore timings.
- **In plain words**: The paper is about a standard calculation in numerical computing: multiplying a grid of numbers (a matrix) by its own transpose, which is the same matrix flipped over its diagonal. The authors look for a way to do this faster than general matrix multiplication by exploiting the fact that the two factors are related. They report a new recursive scheme that, by their count, costs about 0.514 of a general product, along with a proof that no real scheme on 4x4 blocks can use fewer than 17 general products.
- **Why it matters**: Matrix products sit under much of scientific computing and machine learning, so modest constant-factor savings can matter at large sizes. The text also reports timings on a multicore CPU, though these are a single implementation's results and not a general claim about practice; the lower bound's relevance beyond real matrices is limited, since the text notes it does not hold over complex numbers.
- **Background needed**: - Matrix: a rectangular grid of numbers; A^T (transpose) swaps rows and columns.
- Matrix product: combining rows and columns of two matrices; the usual cost measure is the number of scalar multiplications.
- Strassen-type recursion: splitting matrices into blocks and reducing the number of block products, trading multiplications for extra additions.
- Block scheme (e.g. 4x4 blocks): a fixed recipe that says which block combinations to form and multiply.
- Ratio 18/35: the claimed cost of computing AA^T relative to a general product under recursion, per the paper's own accounting.
- Lower bound: a proven minimum on how many products any scheme of a given type must use.
- Rounding error and single precision: floating-point arithmetic loses some accuracy; single precision has 24 bits of significand.
- BLAS and symmetric rank-k update: standard optimised numerical libraries and the routine that computes AA^T directly. · level: research-level

<details><summary>Original abstract</summary>

We study the cost of computing $AA^T$ for a real matrix $A$ relative to the cost of a general matrix product when both are computed by Strassen-type recursion. The best published algorithms achieve the ratios $8/13 \approx 0.615$ and, with an additional kind of recursive call, $22/37 \approx 0.595$. We give a scheme on $4 \times 4$ block matrices, Gram-18, with $18$ general products and $14$ recursive products of the form $XX^T$, which achieves the ratio $18/35 \approx 0.514$. We also prove a lower bound: every real scheme on $4 \times 4$ blocks needs at least $17$ general products, and every real scheme on $b \times b$ blocks needs at least $b(b-1)$. The bounds do not hold over the complex numbers. We analyse the rounding error of the scheme, derive a variant that loses two to three of the $24$ bits of single precision relative to the conventional algorithm, and measure an implementation on a multicore CPU. For $n \ge 16000$ on eight threads it computes $AA^T$ in $0.80$ of the time of the symmetric rank-$k$ update of an optimised BLAS and in $0.88$ of the time of the best published scheme.

</details>

## Programming languages and formal methods

### [Optimization-Targeted Fuzzing of Closed-Source CUDA Compilers with Parameterized Templates](https://arxiv.org/abs/2612.23848)
*Xingzhi Zhang, Wai Kin Wong, Dongwei Xiao et al.* · `cs.SE` · arXiv:2612.23848v1 · relevance 0.14

- **In one sentence**: A fuzzing framework that uses binary analysis and parameterized program templates to systematically hunt for wrong-result optimization bugs in the closed-source NVIDIA CUDA compiler, reporting 69 confirmed or fixed bugs.
- **In plain words**: Modern graphics chips (GPUs) run programs that are first translated by NVIDIA's CUDA compiler, which speeds them up by rearranging the code in aggressive ways. When one of these speed-up steps is faulty, it can quietly produce wrong numbers without any crash. This paper describes an automated tool that generates many test programs with a fixed core structure built to trigger those speed-up steps, and checks whether the compiled results are wrong.
- **Why it matters**: Wrong results that arrive without a crash are hard to notice, and GPU software underpins a lot of computing infrastructure, so the reliability of the compiler matters. The reported count of 69 bugs, including one that the authors say has been present since CUDA 7, suggests the approach finds problems that general-purpose testing missed; the text does not say how these bugs compare in impact to others.
- **Background needed**: - GPU (graphics processing unit): a chip built for many parallel calculations, used for AI and scientific computing.
- Compiler: software that translates human-written code into machine instructions; "optimizations" are steps that make the output faster.
- CUDA: NVIDIA's programming platform and its compiler for GPU code.
- Fuzzing: automatically generating many varied test inputs to find crashes or errors.
- Closed-source: the compiler's source code is not public, so testers must work from the compiled binary.
- Miscompilation: a compiler bug where the output runs but computes the wrong result.
- Template: a program skeleton with blank slots ("holes") filled in with different values or code pieces during testing. · level: research-level

<details><summary>Original abstract</summary>

NVIDIA's CUDA compiler is foundational system software in modern GPU-accelerated infrastructure. To achieve high performance, the CUDA compiler applies aggressive optimizations when lowering parallel kernels into GPU machine code. However, faulty optimizations can silently corrupt kernel results without crashing, threatening the reliability of downstream GPU workloads. Existing GPU compiler fuzzers prioritize general program diversity and rarely preserve the structural conditions required to trigger deep optimizations. Meanwhile, the closed-source nature of the CUDA compiler limits existing optimization-guided fuzzers that require compiler source code. We present a framework for systematically testing the correctness of optimizations in closed-source CUDA compilers. Our framework uses semantic-guided binary analysis to recover optimization conditions and automatically constructs parameterized program templates. Each template locks triggering structures into a fixed skeleton while exposing value and fragment holes. A local typed-IR generator then instantiates these holes to rapidly explore optimization decision spaces. Over a two-month campaign, our framework uncovered 69 distinct bugs in production CUDA compilers, all confirmed or fixed by NVIDIA. The oldest bug dates back to CUDA 7 and has persisted for over 11 years.

</details>

### [An Empirical Study of Optimization-Type-Aware Test Generation for Compiler Fault Localization](https://arxiv.org/abs/2612.23462)
*Han Le Bao Do, HeuiChan Lim* · `cs.PL` · arXiv:2612.23462v1 · relevance 0.11

- **In one sentence**: The paper introduces OptWit, an LLM-based tool that generates passing and failing test programs guided by the suspected optimization pass, and evaluates it for localizing faults in LLVM compiler bugs against the RecBi baseline.
- **In plain words**: Compilers are programs that translate code into machine instructions, and they sometimes contain bugs. Finding which part of a compiler's source code causes a bug requires example programs that pass and fail, and creating those examples is often slow. This paper tests whether a large language model, given only the name of the suspect optimization step, can write useful examples faster.
- **Why it matters**: The work bears on how software engineers debug the tools they rely on, and it offers a cost comparison rather than only accuracy. The text reports results on 59 real bugs, a modest sample, and the claims are limited to that evaluation.
- **Background needed**: - Compiler: software that turns human-written code into machine-executable code.
- LLVM: a widely used open-source compiler framework; the bugs studied come from it.
- Optimization pass: one stage in a compiler that rewrites code to make it faster or smaller; a suspected faulty pass is a leading clue for a bug.
- Fault localization: identifying which part of the source code is responsible for a failure.
- Passing and failing tests: programs where the compiler behaves correctly versus incorrectly, used as evidence to narrow down the fault.
- Mutation search and data-flow/control-flow analysis: traditional, computationally costly ways of generating such test programs.
- Top-10 metric: whether the true faulty location appears among the ten highest-ranked suspects.
- Median runtime: the typical (middle) time taken per bug. · level: research-level

<details><summary>Original abstract</summary>

Compiler fault localization often relies on passing and failing test programs. However, generating these programs can require expensive mutation search and/or program analysis, including control-flow and data-flow graphs. With the advancement of modern large language models (LLMs), there is ongoing research into the effectiveness of LLMs in generating test programs to localize faults in compiler source code. In this work, we investigate whether LLMs can generate effective test programs using limited bug information, particularly the optimization pass suspected of containing the fault. To investigate this question, we developed OptWit, an LLM-based prototype that uses optimization-specific guidance to generate and validate test programs for compiler fault localization. We evaluated OptWit using OpenAI's GPT-5.2 on 59 real LLVM bugs that span 14 optimization types. We compared its fault-localization and runtime performance against a baseline approach, RecBi. OptWit localized 31 of the 59 bugs within Top-10, compared with 29 for RecBi, while achieving approximately 4.5x lower median runtime on the 54 bugs where both approaches successfully generated passing witnesses. These results suggest that LLM-based witness generation with limited optimization-specific information can achieve competitive fault localization at significantly lower runtime.

</details>

## Systems and networking

### [Lean Mean Tracing Machines: Continuous Validation of the Confidential Consortium Framework](https://arxiv.org/abs/2612.24719)
*Heidi Howard, Chris Jensen, Amaury Chamayou et al.* · `cs.DC` · arXiv:2612.24719v1 · relevance 0.13

- **In one sentence**: The paper reports applying "smart casual" verification to the Confidential Consortium Framework (CCF), combining Lean specifications, AI-agent-built machine-checked proofs, and trace validation against production code, integrated into CI.
- **In plain words**: The paper looks at how to check that a complex system spread across many computers behaves correctly. The authors take an open-source platform for trustworthy cloud applications and write mathematical models of its core protocols, then use AI agents to produce formal proofs that those models have the properties they want. They also compare the running software's logs against the models, and they report this effort uncovered seven bugs that earlier verification work had missed.
- **Why it matters**: Formal proofs of production distributed systems have usually been too slow and expert-heavy to justify, so reported effort figures (proofs in a couple of hours, repairs in minutes) matter if they hold up. Whether this generalizes beyond CCF is not established by the text.
- **Background needed**: - Distributed system: software running across several machines that must agree despite delays and failures.
- Formal specification: a precise mathematical description of how a system should behave.
- Mechanized proof: a proof whose every step is checked by a computer proof assistant (here, Lean).
- Trace validation: checking that logs recorded from the real running code match what the specification allows.
- Continuous integration (CI): automated checks run whenever code changes are proposed.
- Consensus/protocol properties: guarantees such as agreement between nodes, which the paper's proofs target. · level: research-level

<details><summary>Original abstract</summary>

Distributed systems are notoriously difficult to design and implement correctly because they require careful reasoning about concurrency, partial failures, and asynchronous communication. The Confidential Consortium Framework (CCF), an open-source platform for developing trustworthy and reliable cloud applications, is no exception to these challenges. This paper reports our experience applying smart casual verification, which combines formal specification and mechanized proofs with automated testing, to build confidence in the correctness of CCF's design and implementation. Our approach uses specifications in Lean, AI agents to construct machine-checked proofs of protocol properties, and trace validation connecting the specifications to the production code. Traditionally, formal methods have required substantial time and domain expertise, rendering them infeasible for many existing production distributed systems. In contrast, we have found that we can efficiently model CCF's distributed protocols such that agents are able to prove their correctness with relative ease: proof generation takes just a couple of hours and proof repair takes minutes. We have integrated our approach into CCF's continuous integration (CI) pipeline, where trace validation continuously enforces that the implementation remains aligned with specifications and that any substantive changes are accurately reflected in verified properties before they can be merged. This effort uncovered seven implementation bugs not found by our earlier verification efforts.

</details>

### [Selectable In-Pointer ECC Hardening for FreeRTOS](https://arxiv.org/abs/2612.25002)
*Luca Mannella, Stefano Di Carlo, Alessandro Savino* · `cs.OS` · arXiv:2612.25002v1 · relevance 0.11

- **In one sentence**: A build-time software hardening scheme for FreeRTOS that protects selected kernel pointers by packing a 48-bit pointer and single-error-correcting Hamming check bits into the original 64-bit word, evaluated with fault injection.
- **In plain words**: Real-time operating systems control devices where timing matters, such as vehicles and industrial equipment. A single corrupted memory address inside the kernel can throw off scheduling and bring the system down. The authors add a software safeguard that stores each protected address together with a small error-correcting code, so a single flipped bit can be detected and fixed, and they test it by deliberately injecting faults.
- **Why it matters**: Corrupted pointers in safety-critical software are a real reliability concern, and the approach aims to add protection without making kernel data structures larger. The reported drop in harmful outcomes (from 90.35% to 0.39% of injections, per the text) is the main evidence, though the text does not describe the wider testing conditions, so its generality is not clear.
- **Background needed**: - A pointer is a stored memory address that tells the program where data lives.
- A kernel is the core part of an operating system that manages tasks and timing.
- A real-time operating system (RTOS) must meet strict timing deadlines.
- Hamming code is a classic method that adds check bits so that a single flipped bit can be located and corrected.
- Fault injection means deliberately introducing errors (bit flips) to see how software reacts; transient faults are temporary and permanent faults are lasting.
- "Benign" outcomes are injected faults that do no visible harm.
- Hardening means making software more resistant to faults. · level: intermediate

<details><summary>Original abstract</summary>

Real-Time Operating Systems (RTOSes) play a crucial role in safety-critical domains. The corruption of a kernel pointer can compromise scheduling and system availability, leading to critical failures. To enhance their reliability, this work presents a software hardening mechanism that encodes a 48-bit pointer payload within its original 64-bit storage word using a single-error-correcting Hamming code. The implemented solution also allows selecting at build time the target pointers to protect, without enlarging kernel objects or replicating execution. To demonstrate the efficacy of our proposed approach, we conducted a campaign of 293,040 transient and permanent fault injections targeting 10 kernel pointer locations. We observed that the non-Benign outcome rate decreases from 90.35% without protection to 0.39% with all targets protected. Additionally, fault-free measurements characterize the timing overhead, while static analysis shows a code size increase of less than 1.8%.

</details>

## Human-computer interaction

### [How Does Generative AI Improve Scientific Research Design? Mechanisms of Human-AI Collaboration](https://arxiv.org/abs/2612.23752)
*Lijie Zhou, Junyu Ji, Peiran Wang et al.* · `cs.HC` · arXiv:2612.23752v1 · relevance 0.15

- **In one sentence**: A mixed-methods study of 30 researchers and 25 blinded domain experts examining how generative AI changes the design of research proposals, distinguishing presentation gains from substantive gains and reporting exploratory links to career stage and disclosure of existing designs.
- **In plain words**: Researchers are increasingly using generative AI tools to help plan their studies, but it is unclear how that help actually works. This study had 30 researchers write proposals with and without AI, and 25 experts judged the pairs without knowing which was which. The experts generally preferred the AI-assisted designs, and the authors link that preference to how people shared their ideas with the AI and how senior or junior they were.
- **Why it matters**: It speaks to a practical question for universities and funders: whether AI makes research plans better in substance or mainly makes them read better. The framework it proposes, separating clearer articulation from real exploration and refinement, may be useful for future evaluation, though the subgroup findings are described as exploratory and the abstract gives no effect sizes.
- **Background needed**: - Generative AI: software (such as large language models) that produces text or other content in response to prompts.
- Research design: the plan for a study, including its questions, methods, and data sources.
- Mixed-methods study: combines numerical measurements with interviews and written records.
- Blinded evaluation: expert judges do not know which proposal was made with AI help.
- Permutation testing: a statistical check that shuffles the data to see whether a result could arise by chance.
- Statistical adjustment: accounting for other variables that might explain a result.
- Exploratory comparison: an analysis not planned in advance, so its findings are suggestive rather than confirmed. · level: intermediate

<details><summary>Original abstract</summary>

Although generative artificial intelligence (AI) is increasingly used in scientific research, how it improves research design remains insufficiently understood. This mixed-methods study involved 30 researchers and blinded evaluations by 25 domain experts. Evaluations of 29 paired proposals revealed a significant preference for AI-assisted designs. Drawing on research proposals, human-AI interaction records, interviews, and expert comments, we develop an empirically grounded framework distinguishing representational improvement through articulation from substantive improvement through exploration and refinement. Exploratory comparisons show that senior researchers and participants who disclosed their existing designs to AI received greater overall preference advantages than their respective comparison groups. The career-stage difference was particularly evident for data sources. The disclosure association with overall preference was sensitive to statistical adjustment and permutation testing. These findings advance a process-oriented account of human-AI complementarity by distinguishing knowledge possession, disclosure, and integration. Research organizations should support differentiated collaboration strategies, strengthen researchers' evaluation and integration capabilities, and distinguish presentation improvements from substantive contributions.

</details>

### [A Lightweight Standalone VR Environment for Procedural Lunar Gateway Training: Design, Implementation and Preliminary Evaluation](https://arxiv.org/abs/2612.24266)
*Azamat Maraimbekov, Maciej Grzeszczuk, Kinga Skorupska* · `cs.HC` · arXiv:2612.24266v1 · relevance 0.11

- **In one sentence**: A proof-of-concept, modular VR training environment for standalone headsets that recreates selected Lunar Gateway procedures (zero-gravity movement, emergency response, EVA tasks) with just-in-time instructional prompts, evaluated in an exploratory study with 10 non-astronauts.
- **In plain words**: The paper describes a low-cost virtual reality training program meant to teach people standard procedures for the Lunar Gateway, a planned space station orbiting the Moon. It runs on a self-contained VR headset without a powerful computer or an instructor running the session. The authors tested it with 10 people who had no spaceflight experience and looked at how they felt about it, how well they completed tasks, and how much they remembered right afterward.
- **Why it matters**: Astronaut training is expensive and often depends on specialized hardware and staff, so a lighter system could widen access to practice. The text is a small, exploratory study, and it reports feasibility only; it does not show that the training improves real astronaut performance.
- **Background needed**: - Virtual reality (VR): computer-generated 3D environments viewed through a head-worn display.
- Standalone headset: a VR headset with its own processor, needing no connected PC.
- Lunar Gateway: a planned NASA-led space station in orbit around the Moon.
- EVA: extravehicular activity, i.e., spacewalks.
- Zero-gravity locomotion: moving around in weightlessness.
- Just-in-time instruction: guidance shown at the moment a user needs it, rather than in advance.
- Preliminary/exploratory study: a small early test meant to find problems and suggest directions, not to prove effectiveness.
- Knowledge recall: how much of the material a person can remember shortly after the session. · level: introductory

<details><summary>Original abstract</summary>

Space exploration missions require astronauts to perform standardized operational procedures under demanding environmental conditions, and VR has therefore become an important component of astronaut training. Many existing solutions, however, rely on high-end hardware and instructor-intensive workflows. This paper presents a lightweight, modular proof-of-concept training environment designed specifically for standalone VR headsets. The system recreates selected Lunar Gateway operational scenarios, including zero-gravity locomotion, emergency response and EVA procedures, with contextual just-in-time instructional support. An initial user study (n=10) with participants without prior spaceflight experience examined user experience, task execution and immediate knowledge recall. Although the~study is exploratory and limited by its sample size, it demonstrates the feasibility of delivering a modular VR environment on resource-constrained standalone hardware and lays the groundwork for future adaptive training environments incorporating continuous human-performance assessment.

</details>

## Information theory

### [Second-order duality of entanglement-assisted quantum channel coding and simulation](https://arxiv.org/abs/2612.24957)
*Mario Berta, Hao-Chung Cheng* · `quant-ph` · arXiv:2612.24957v1 · relevance 0.14

- **In one sentence**: The paper gives second-order (finite-size, beyond-leading-term) expansions for the entanglement-assisted classical capacity and simulation cost of a memoryless quantum channel, proves that entangling inputs across channel uses cannot improve the second-order term, and shows a one-shot duality linking coding and simulation through the same hypothesis testing problem.
- **In plain words**: The paper studies how many classical bits a noisy quantum communication channel can carry, and how cheaply that channel can be imitated, when the sender and receiver share entanglement (a special quantum correlation). It looks at the correction term that matters for realistic, finite block sizes, not just the long-run rate. The authors find that linking many uses of the channel through entanglement does not improve that correction term, which settles a conjecture by Datta, Tomamichel, and Wilde, and they show the coding and simulation tasks match to this order.
- **Why it matters**: It settles an open conjecture in quantum information theory about finite-size performance limits, and it links two tasks that were studied separately. The text does not indicate applications beyond theory, so practical impact is unclear from this abstract alone.
- **Background needed**: - A quantum channel: a noisy physical link that carries quantum information, such as a photon through fibre.
- Entanglement: a shared quantum correlation between two parties that can be used as a resource.
- Channel coding: encoding messages into channel inputs so they can be decoded reliably; the capacity is the best achievable rate.
- Channel simulation: reproducing the channel's input-output behaviour with some amount of communication plus shared entanglement.
- Second-order expansion: the rate is approximated as a leading term plus a correction of order 1/√n for n channel uses, which describes finite block lengths.
- Hypothesis testing and the quantum log-likelihood ratio: a way of distinguishing two quantum states, which the proofs reduce to.
- Non-signalling assistance: a hypothetical extra resource that respects relativity's no-signalling rule; the paper says the results also hold with it.
- Purified distance: a measure of how close two quantum states are, here used as the accuracy target for simulation. · level: research-level

<details><summary>Original abstract</summary>

We derive second-order expansions for the number of classical bits that a memoryless quantum channel can transmit and the number needed to simulate it. Both tasks allow shared entanglement. At fixed decoding error, entangling inputs across channel uses cannot improve the second-order term. This resolves a conjecture of Datta, Tomamichel, and Wilde [Quantum Inf. Process. \textbf{15}, 2569 (2016)]. Our converse uses permutation symmetry to reduce the analysis of the quantum log-likelihood ratio to a Gaussian comparison for sums of correlated measurement outcomes. A one-shot duality relates coding and simulation to the same hypothesis testing problem. In particular, the cost of simulation at purified distance $\epsilon\in(0,1)$ and the number of bits that can be sent at error probability $1-\epsilon^2$ agree to second order. Both expansions also hold with quantum non-signalling assistance.

</details>

### [A counterexample to the conjectured optimality of Gaussian Han-Kobayashi coding](https://arxiv.org/abs/2612.24778)
*Robin Wydaeghe* · `cs.IT` · arXiv:2612.24778v1 · relevance 0.13

- **In one sentence**: The paper shows that Gaussian Han-Kobayashi coding does not always reach the sum capacity of the two-sided Gaussian interference channel, using coded time sharing and power control with non-Gaussian inputs, and the result is verified in Lean.
- **In plain words**: The paper looks at a standard model of two senders sending messages over a shared noisy channel, where each receiver also hears the other sender's signal. A widely assumed best coding strategy uses Gaussian (bell-curve-shaped) signals, and this paper gives a specific example where that strategy falls short. The gain is very small: the senders use non-Gaussian signals for about 0.44% of channel uses, and the total rate is higher by at least about 4.9 × 10^-15 nats per use.
- **Why it matters**: It disproves a conjecture that experts had treated as plausible, so it matters for understanding the limits of a classic coding scheme. The tiny size of the gain means its practical impact is likely minimal; the paper's use of a formal Lean proof for the result is also notable as a way of checking the argument by computer.
- **Background needed**: - Interference channel: two senders and two receivers sharing one channel, so each receiver hears interference from the other sender.
- Sum capacity: the highest combined data rate both pairs can achieve together.
- Han-Kobayashi coding: a scheme where each sender splits its message into parts that are decoded at the receivers, with some parts treated as noise.
- Gaussian inputs: signals with a bell-curve (normal) distribution, the usual choice in these analyses.
- Time sharing and power control: switching between strategies over time and adjusting transmit strength.
- Nats: a unit of information, like bits but using the natural logarithm.
- Lean: a computer proof assistant used to check mathematical proofs mechanically. · level: research-level

<details><summary>Original abstract</summary>

Gaussian Han-Kobayashi coding does not always achieve sum capacity on the two-sided Gaussian interference channel. We allow coded time sharing and power control. In our example, the senders use non-Gaussian inputs for about $0.44\%$ of channel uses. Their sum rate exceeds every Gaussian Han-Kobayashi sum rate by at least $4.921\times10^{-15}$ nats per channel use. We give a formal proof in Lean.

</details>

## High-energy theory and gravity

### [Witnessing entanglement with the S-Matrix](https://arxiv.org/abs/2612.24902)
*Rafael Aoude, Nathan Moynihan, Michael Reichenberg Ashby* · `hep-th` · arXiv:2612.24902v1 · relevance 0.19

- **In one sentence**: The paper builds an operator-based entanglement witness that is computed directly from scattering amplitudes, applies it to spin entanglement of massive particles in strong, QED and gravitational interactions.
- **In plain words**: The paper asks whether two particles that collide and scatter become entangled, meaning their properties are linked in a way that cannot be explained classically. The authors build a test, called an entanglement witness, that can be read off from the ordinary scattering amplitude, which is the standard quantity physicists compute for collisions, instead of having to reconstruct the full quantum state. They apply this to strong interactions, electron-like fermion scattering via a long-range force, and a gravitationally mediated interaction in a weak-field setting.
- **Why it matters**: It offers a way to connect a quantity already used in collision calculations to whether entanglement is created, which may matter for proposals to test whether gravity has quantum-information features. The abstract alone does not show how strong the experimental prospects are, so that remains uncertain.
- **Background needed**: - Entanglement: a quantum link between particles where measuring one constrains the other beyond any classical explanation.
- Entanglement witness: a measurable quantity whose sign tells you that entanglement is present, without needing the full state.
- Scattering amplitude: the basic quantity from which probabilities of particle collision outcomes are computed in quantum field theory.
- Spin: an intrinsic quantum angular momentum property of particles such as electrons or protons.
- Weak-field gravity: the regime where gravity is weak enough to be treated as a small perturbation on flat space.
- Fermions: particles such as electrons and quarks that obey the Pauli exclusion principle. · level: research-level

<details><summary>Original abstract</summary>

We develop an in-in operator-based framework for constructing entanglement witnesses observables directly from scattering amplitudes. In particular, we derive an optimal witness for the spin entanglement of massive particles, which we show certifies the entanglement generated by an interaction directly in terms of an ordinary scattering amplitude, without requiring full state reconstruction. We use this setting for different applications from low-energy strong interactions to long-range mediated fermion scattering in QED. Finally, we study entanglement in a gravitationally mediated interaction, assessing its role as a useful probe to test the quantum-informational aspects of gravity in a weak-field setup.

</details>

### [Let's Twist Again: Arbitrary Cyclic Shifts and Irrational Decay Rates](https://arxiv.org/abs/2612.25085)
*Olalla A. Castro-Alvaredo* · `hep-th` · arXiv:2612.25085v1 · relevance 0.19

- **In one sentence**: The paper studies correlation functions of generalized branch point twist fields labelled by cyclic shift permutations in n-copy replica theories, and reports that an analytic continuation in n of a two-point function decays with a rate matching the A_k affine Toda mass spectrum.
- **In plain words**: The paper concerns a mathematical tool used to calculate how entangled quantum systems are, using copies of a quantum field theory in one space and one time dimension. The author considers a wider family of these tools, one for every way of shuffling the copies, and examines how a particular pair of them behaves over long distances. The text reports that, after a specific mathematical extension to a continuous number of copies, this pair's correlation fades exponentially with a universal rate tied to a mass scale, with further rates matching the particle masses of a known integrable model.
- **Why it matters**: It links entanglement measures in quantum field theory to the known spectrum of an integrable model, which may be of interest to specialists in integrable field theory and replica methods. The text does not show how far the result extends beyond the stated setting, so its wider significance is unclear.
- **Background needed**: - Quantum field theory in 1+1 dimensions: a continuous quantum system with one space and one time direction.
- Entanglement measures: quantities such as Rényi entropies that quantify how strongly parts of a quantum system are linked.
- Replica trick: computing such quantities using n copies of a theory, then continuing the answer to non-integer n.
- Branch point twist fields: operators that encode permuting the copies, used to compute these quantities.
- Permutations and cyclic shifts: rearrangements of the copies; the paper considers shifts by k positions modulo n.
- Correlation function and decay rate: how strongly two operators are related at distance; exponential decay means the relation fades at a set rate.
- Affine Toda field theory: an integrable model whose particle masses form a known spectrum, here labelled A_k. · level: research-level

<details><summary>Original abstract</summary>

Branch point twist fields play a prominent role in the analytic computation of entanglement measures of 1+1D quantum field theories, notably in conformal field theories and integrable quantum field theories. The most frequently used field is a symmetry field associated with cyclic permutation symmetry in a (replica) theory consisting of $n$ copies of a given quantum model. Since such a theory is symmetric under any permutations of copies one can define generalized branch point twist fields corresponding to every possible permutation, including permutations $\sigma_k$ that shift a particular copy $j$ in the set $\{1,2,\ldots,n\}$ to $j\mapsto j+k \,\, {\rm{mod}}\,\, n$. In this paper I study the properties of some correlation functions involving these more general fields and propose that they be related to replica quantities which generalize known entanglement measures. These quantities carry geometric information about the connectivity of $n$-sheeted Riemann surfaces. I show that a particular analytic continuation in $n$ of the two-point function of fields associated with permutations $\sigma_1, \sigma_{n-k}$ for $\gcd(n,k)=k$ decays exponentially at large distances with universal leading decay rate $2m \sin\frac{\pi}{k+1}$, where $m$ is a mass scale, and that subleading terms have decay rates which reconstruct the mass spectrum of $A_k$ affine Toda field theory.

</details>

## Statistical physics

### [Interpolation is all you need: mean-field spin-glasses beyond convexity](https://arxiv.org/abs/2612.24240)
*Francesco Camilli, Pierluigi Contucci, Emanuele Mingione* · `cond-mat.dis-nn` · arXiv:2612.24240v1 · relevance 0.13

- **In one sentence**: The paper shows that the free energy (pressure) of mean-field multispecies spin glasses can be obtained by Guerra-style interpolation without assuming convexity of the covariance, giving an inf-sup variational formula and a finite-size error bound for centered multispecies Ising models.
- **In plain words**: This paper is about a standard way of calculating the average behaviour of large systems of many interacting magnetic-like units, called spin glasses, whose interactions are random. The authors show that a particular mathematical comparison technique, called interpolation, can give the answer for a broader class of these models than before, without needing an extra mathematical condition called convexity. The method also gives a size estimate for how far the answer is from the exact value in finite systems.
- **Why it matters**: Spin glasses are a central model in statistical physics and have links to optimisation and disordered systems more broadly. The text suggests the convexity assumption that earlier interpolation proofs needed can be dropped, but the wider significance beyond this model class is not stated in the text, so its reach is uncertain.
- **Background needed**: - Spin glass: a model of many magnetic spins with random, competing interactions between them.
- Mean-field: each unit feels an average effect of all the others, which makes large systems tractable.
- Pressure (free energy): a per-unit quantity summarising the system's equilibrium behaviour; computing its large-size limit is the main goal.
- Interpolation (Guerra's method): a way to bound or identify the free energy by continuously morphing the interacting system into a simpler one and tracking the change.
- Covariance and convexity: the covariance describes how the random interactions are correlated; convexity is a shape condition on it that earlier proofs relied on.
- Overlap: a measure of similarity between two copies of the system's configurations; concentration means it is nearly fixed for large systems.
- Brascamp-Lieb inequality: a tool from analysis that controls how concentrated certain probability distributions are.
- Variational formula (inf-sup): an expression for the limit as an optimisation over one quantity and a maximisation over another. · level: research-level

<details><summary>Original abstract</summary>

We show that the pressure of mean-field multispecies spin glasses can be computed by interpolation alone, with no assumption of convexity on the covariance. The interacting system is compared with a one-body system carrying Guerra's hierarchical random field, along a path that is not prescribed in advance but adapts to the system through an ordinary differential equation. The remainder of the comparison, which has a sign only when the covariance is convex, is controlled in size: the overlaps concentrate once they are conditioned on the levels of the hierarchy, a property that follows from the Brascamp-Lieb inequality. For centered multispecies Ising models, convex or not, the limit of the pressure is given by a variational formula of inf-sup type, with a bound on the finite-size correction. The method extends to models in which the disorder has a multiscale structure and to the bipartite model with Ising and spherical spins.

</details>

### [Temporal topology and Dyson anomaly in disordered chiral time-varying media](https://arxiv.org/abs/2612.24590)
*Thomas F. Allard, Paloma A. Huidobro* · `physics.optics` · arXiv:2612.24590v1 · relevance 0.09

- **In one sentence**: A theoretical study of wave scattering in time-varying media with chiral-symmetric disorder, reporting a temporal analogue of Dyson's zero-energy anomalous localization and a disorder-induced temporal topological Anderson insulator with a protected interface state.
- **In plain words**: This paper studies waves travelling through materials whose properties change in time, rather than in space, and asks what happens when those changes are random and have a special symmetry. The authors report a tunable dip in transmission inside a spectrum that is otherwise amplified, which is a temporal version of a known effect from disordered chains. They also use a two-layer random modulation to reach a topological phase in which a protected interface state appears, and they say the main signatures should survive when the symmetry is relaxed.
- **Why it matters**: It connects disorder and topology, two ideas that have been studied mainly in space, to waves that change over time, and the authors suggest it could inform spectral filtering and wave control. The text does not give experimental results or quantitative comparisons, so the practical reach is a claim rather than a demonstrated outcome.
- **Background needed**: - Time-varying media: materials whose properties are switched or modulated during the passage of a wave, so the wave's frequency can change, unlike static media.
- Temporal gaps: frequency ranges in which waves cannot propagate in such a medium, analogous to band gaps in crystals.
- Anderson localization: random disorder can trap waves so they do not spread; a "topological Anderson insulator" is a phase where disorder itself induces protected edge or interface states.
- Chiral symmetry: a mathematical symmetry of a system's energy spectrum; Dyson's anomaly is a special localization behaviour at zero energy in disordered chains that have this symmetry.
- Topological protection: certain edge or interface states persist despite imperfections, as long as the underlying symmetry or topology is kept. · level: research-level

<details><summary>Original abstract</summary>

Time-varying media whose properties are modulated on timescales shorter than the period of the waves propagating within them feature phenomena with no counterpart in static media. Notable examples include temporal reflection and momentum gaps, as well as disorder-induced wave amplification or temporal topological localization. The possible interplay between disorder and topology in these systems is however unexplored. Here, we address this question by studying wave scattering in time-varying media with chiral-symmetric disorder, a temporal analogue of disordered chiral chains. We identify the temporal counterpart of Dyson's zero-energy anomalous localization, which manifests as a tunable transmission dip within an otherwise amplified spectrum. Moreover, through a bilayer disordered modulation, we drive the system into a temporal topological Anderson insulator phase, allowing us to engineer a disorder-induced topologically protected temporal interface state. Crucially, we show that signatures of these features survive once the chiral symmetry constraint is lifted, placing them within potential reach of state-of-the-art experimental platforms. Besides exploring the fundamental properties of disordered and topological time-varying media, our work may provide new routes to spectral filtering and wave control.

</details>

## Condensed matter

### [The Kagome Heisenberg Antiferromagnet May Be a Gapped Spin Liquid: Evidence from Memory-Efficient Parallelized Tensor-Network Calculations](https://arxiv.org/abs/2612.24942)
*Arpit Arora, Paavai Pari, Addison D. S. Richards et al.* · `cond-mat.str-el` · arXiv:2612.24942v1 · relevance 0.17

- **In one sentence**: A memory-efficient, GPU-parallelized iPEPS tensor-network study at bond dimensions up to D=22 of the spin-1/2 kagome Heisenberg antiferromagnet, which the authors conclude is a gapped Z2 spin liquid with a correlation length of about 2 unit cells.
- **In plain words**: This paper asks what quantum state the ground state (lowest-energy state) of a magnetic material on a kagome lattice, a pattern of corner-sharing triangles, settles into. The authors made a simulation method that uses far less memory, spread it across many GPUs, and ran it at much larger accuracy settings than before. They report that the magnetic order fades around bond dimension 10 into a spin liquid with no fixed pattern of paired spins, and they conclude it is a gapped spin liquid.
- **Why it matters**: This is a long-running open question in quantum magnetism, and the kagome lattice is a standard test case for numerical methods. The work is also a demonstration that large GPU clusters can push a classical simulation further than before; whether the physical conclusion holds depends on how well the bond-dimension trends extrapolate, which the summary text alone does not establish.
- **Background needed**: - Spin-1/2 Heisenberg antiferromagnet: neighbouring quantum magnetic spins prefer to point opposite; quantum fluctuations can prevent them from ordering.
- Kagome lattice: a 2D lattice of corner-sharing triangles, which frustrates the spins and can suppress ordering.
- Spin liquid: a quantum state where spins stay strongly entangled and disordered even at zero temperature, with no conventional magnetic order.
- Gapped vs gapless: a gapped state has an energy cost to its lowest excitations; a gapless (e.g. U(1) Dirac) one does not.
- Tensor network / iPEPS: a way of representing a 2D quantum state as a network of small tensors; the bond dimension D sets its accuracy and cost.
- Correlation length: how far spin correlations extend; here about 2 unit cells. · level: research-level

<details><summary>Original abstract</summary>

Whether the ground state of spin-$1/2$ kagome Heisenberg antiferromagnet is a gapped $\mathbb{Z}_2$ or a gapless U(1) Dirac spin liquid is both an open question for condensed matter physics and a touchstone problem for quantum simulation. While two-dimensional tensor networks, such as infinite projected entangled-pair states (iPEPS), can simulate these systems without imposed symmetries or finite-size bias, optimizing iPEPS with their full environment has proven too memory-intensive beyond small, and thus often overly approximate, bond dimensions $D$. We remove this memory bottleneck by slicing the dominant corner-transfer-matrix and full-update contractions, and then computing the slices across multiple GPU nodes without introducing added approximation. We benchmark our simulations up to $D=24$, achieving a ${\sim}1000$-fold memory reduction and $115\times$ speedup over traditional iPEPS calculations. Using our efficient simulations and up to 64 NVIDIA GB200 GPUs, we perform the largest full-update iPEPS kagome Heisenberg antiferromagnet simulations ($D=22$) achieved to-date, a dramatic improvement over previous techniques that were limited to $D \leq 6$. Remarkably, simulations in this extended range of $D$ capture a reorganization of the state at $D\approx10$, transitioning from a $120^\circ$ N\'eel order to a quantum spin liquid with no valence-bond order. At $D\ge20$, we find that the correlation length nearly saturates. Based on these signatures, we conclude that the kagome Heisenberg antiferromagnet ground state is a gapped $\mathbb{Z}_2$ spin liquid with a correlation length of $\approx 2$ unit cells. This work demonstrates that the advancement of classical high-performance computing continues to resolve long-standing questions in the quantum sciences, including those once believed to be intractable for classical processors.

</details>

### [Accurate and scalable simulation of quantum many-body dynamics by pooling across time](https://arxiv.org/abs/2612.23539)
*Yi-Ran Xue, Chenan Wei, Yuxuan Zhang et al.* · `quant-ph` · arXiv:2612.23539v1 · relevance 0.16

- **In one sentence**: LAMP is a neural-network quantum-state method that pools quantum geometric tensor and variational force estimates across successive time steps, with a lag correction, to suppress finite-sample bias in real-time many-body dynamics simulations.
- **In plain words**: This paper is about simulating how large groups of interacting quantum particles change over time on a classical computer, a task that becomes very hard as the particles become strongly linked together. The authors propose a method, called lag-corrected moment pooling, that reuses noisy estimates from neighbouring time steps and corrects for the delay this introduces, so that small random errors do not build up as the simulation runs longer. According to the abstract, it is more accurate than a quantum annealer on the diamond-lattice systems used in earlier quantum-advantage claims, and it runs longer simulations of a time-crystal model than standard neural-network evolution.
- **Why it matters**: Claims of quantum advantage depend on classical methods failing to match quantum hardware, so a classical method that keeps pace on those same benchmarks bears directly on that debate. The abstract's claims rest on comparisons the authors report themselves, and I have not checked them against the full paper, so the strength of the advantage result should be judged from the complete text.
- **Background needed**: - Quantum many-body system: many interacting quantum particles (spins here) whose joint state is too large to store directly.
- Real-time dynamics: how the state evolves in time under its governing rules, as opposed to finding a ground state.
- Neural-network quantum states (NQS): a neural network used as a compact way to write down such a state.
- Variational update: changing the network's parameters step by step so it tracks the evolving state; the quantum geometric tensor and variational force set these steps.
- Finite-sample noise: estimates are built from a limited number of random samples, so each step carries a small systematic bias that accumulates over time.
- Entanglement and volume law: strongly linked particles whose entanglement grows with system size, which is hard for tensor-network methods.
- Quantum annealer: a quantum device that solves optimisation-style problems; it is the hardware baseline in the comparisons.
- Time crystal: a driven system whose behaviour repeats with a period different from the drive, used here as a test case. · level: research-level

<details><summary>Original abstract</summary>

Simulating the real-time dynamics of quantum many-body systems is a long-standing challenge, particularly in higher dimensions and at late times, where entanglement can grow rapidly. Neural-network quantum states (NQS) can represent highly entangled states, yet a fundamental obstacle has long persisted: finite-sample noise biases each variational update, and the accumulation of these biases limits the accessible evolution time. Here we introduce lag-corrected moment pooling (LAMP), which suppresses this bias by pooling estimates of the quantum geometric tensor and variational force across successive time steps and correcting for the resulting lag. On the three-dimensional diamond lattices used to claim quantum advantage, LAMP is more accurate than the quantum annealer and reaches a thousand spins with independently cross-validated accuracy. On densely connected bicliques with volume-law entanglement, where traditional tensor networks are no longer efficient, LAMP still outperforms the quantum annealer, reaching sizes beyond the quantum annealer's embedding limit, with polynomial cost scaling over the sizes studied. In time-crystal simulations, LAMP reaches times at which standard neural-network evolution diverges, at an order of magnitude lower cost. Applications to moir\'e materials and molecules demonstrate its broader scope. These results expand the range of strongly entangled dynamics accessible to classical simulation and raise the bar for demonstrating quantum advantage.

</details>

## Particle physics

### [Are neutrinos their own antiparticles? The quest for neutrinoless double beta decay](https://arxiv.org/abs/2612.24755)
*Frank F. Deppisch* · `hep-ph` · arXiv:2612.24755v1 · relevance 0.18

- **In one sentence**: This paper introduces the search for neutrinoless double beta decay, a hypothetical nuclear process that would show whether neutrinos are Majorana particles (their own antiparticles).
- **In plain words**: The paper asks whether neutrinos, tiny nearly massless particles, are their own antiparticles. Physicists would test this by looking for a rare radioactive process in certain atoms that should happen only if that is true. The text is a short introduction and does not report new experimental results.
- **Why it matters**: If neutrinos are their own antiparticles, that would point beyond the Standard Model, the current theory of particle physics, and could help explain why matter dominates over antimatter in the universe. The text itself only states these links as motivation, and it does not show the evidence for them.
- **Background needed**: - Standard Model: the current best theory of known particles and forces, which the text says is incomplete.
- Neutrinos: very light, electrically neutral particles that rarely interact with matter, and whose masses the Standard Model does not explain.
- Antiparticle: a counterpart of a particle with opposite charge-like properties; a Majorana particle is one that is its own antiparticle.
- Beta decay: a radioactive process in which a nucleus emits an electron and changes into a neighbouring element; "double" means two such steps at once.
- Neutrinoless double beta decay: the hypothetical version with no neutrinos emitted, which could only occur if neutrinos are Majorana particles.
- Matter-antimatter asymmetry: the puzzle of why the universe contains far more matter than antimatter. · level: research-level

<details><summary>Original abstract</summary>

The Standard Model is astonishingly successful, yet incomplete. It cannot explain neutrino masses or the universe's matter-antimatter asymmetry. The search for neutrinoless double beta decay is our most promising path to unlock these mysteries. In probing the fundamental nature of the neutrino, it will decide on the fate of the Standard Model.

</details>

### [Coordinate-space representation of the hadronic vacuum polarization in lattice QCD: a tree-level analysis of cut-off effects](https://arxiv.org/abs/2612.24595)
*Georg von Hippel, Harvey B. Meyer, Cornelia T\"olle* · `hep-lat` · arXiv:2612.24595v1 · relevance 0.17

- **In one sentence**: A tree-level lattice perturbation theory analysis of the covariant coordinate-space (CCS) method for the hadronic vacuum polarization, showing that the O(a^2 log(aQ)) cut-off artifacts present in the time-momentum representation are absent, together with numerical tree-level improvement data.
- **In plain words**: This paper looks at a numerical method used in supercomputer simulations of the strong force, which is needed to predict the muon's magnetic moment and how the electromagnetic coupling changes with energy. The main problem is that the usual calculation method leaves errors that depend on the grid spacing in a tricky way when the grid is made finer. The authors analyse a different method, which works in position space, and report that at the leading order of their approximation these tricky errors do not appear.
- **Why it matters**: The muon magnetic moment and the running of the electromagnetic coupling are sensitive precision tests of the Standard Model, and the continuum extrapolation is a named source of systematic error in these predictions. The text suggests the position-space method could make such extrapolations easier, but the result is a leading-order, tree-level analysis, so its full effect on real simulations is not established here.
- **Background needed**: - Lattice QCD: simulating the strong nuclear force on a discrete space-time grid with spacing a.
- Continuum limit / extrapolation: making the grid spacing smaller and extrapolating results to a = 0; errors that shrink with a are cut-off effects.
- Hadronic vacuum polarization (HVP): a quantum correction from quark-antiquark loops that is the largest uncertainty in the muon g-2 prediction.
- Time-momentum representation (TMR) vs covariant coordinate space (CCS): two ways of organising the same HVP calculation.
- Tree-level / lattice perturbation theory: an expansion in the coupling at the lowest order, ignoring loop corrections.
- Logarithmic enhancement: an extra factor of log(aQ) that makes errors shrink more slowly than a^2. · level: research-level

<details><summary>Original abstract</summary>

Lattice QCD calculations of the hadronic vacuum polarization (HVP) represent an important ingredient for Standard Model predictions of the muon anomalous magnetic moment and the running of the electromagnetic coupling. An important source of systematic error is the continuum extrapolation, which in the case of the established time-momentum representation (TMR) method is known to suffer from logarithmically enhanced cut-off effects. In the present paper we analyze the continuum limit of the covariant coordinate space (CCS) method to leading order in lattice perturbation theory, where in contrast to TMR we find $O(a^2\log(aQ))$ artifacts to be absent. For this analysis we derive explicit expressions for the continuum expansion of the Wilson propagator in position space using a more general framework that gives insights into the structure of position-space continuum expansions. We also present numerical results which can be used for tree-level improvement in full lattice QCD computations. Both analytical and numerical results reveal that space-time integrals can in principle be discretized without cut-off effects. These findings lead us to expect the continuum extrapolation of short-distance dominated HVP observables to be facilitated by the CCS representation.

</details>

## Nuclear physics

### [Leading-order flavor diffusion for hot and dense QCD](https://arxiv.org/abs/2612.24766)
*Isabella Danhoni, Guy D. Moore* · `hep-ph` · arXiv:2612.24766v1 · relevance 0.16

- **In one sentence**: This paper extends leading-order weak-coupling calculations of quark flavor diffusion in hot QCD to finite baryon chemical potential, and examines how the diffusion coefficient, in matrix form, changes as density increases.
- **In plain words**: The paper studies how different kinds of quarks (the building blocks of protons and neutrons) spread out and mix inside an extremely hot, dense soup of matter called the quark-gluon plasma. This kind of matter may be produced in intermediate-energy heavy-ion collisions or when neutron stars merge. The authors extend an earlier calculation, made for matter with little net density, to situations where the density is high, and check how the flavor spreading changes.
- **Why it matters**: Heavy-ion experiments and neutron-star mergers are places where high-density quark matter might briefly exist, so transport properties at high density could matter for interpreting them. The text does not report specific numerical results, so its practical impact is not established from this excerpt alone.
- **Background needed**: - Quark-gluon plasma (QCD matter): a very hot state of matter in which quarks and gluons are not locked inside protons and neutrons.
- QCD (quantum chromodynamics): the theory of the strong force that binds quarks together.
- Flavor: the type of quark (up, down, strange and so on). Flavor diffusion is how these types spread through the medium over time.
- Diffusion coefficient: a number describing how quickly something spreads out; here it is a matrix because several flavors mix with one another.
- Chemical potential (mu): a measure of the energy cost of adding particles, here linked to how crowded the matter is with quarks (baryon density).
- Weak-coupling, leading order: an approximation that works when the interactions between particles are weak, keeping only the simplest terms. · level: research-level

<details><summary>Original abstract</summary>

Intermediate-energy heavy ion collisions and merging neutron stars may explore the Quark-Gluon Plasma in a regime where baryon chemical potentials are large. Here, we extend the leading order weak-coupling diffusion calculations of QCD to finite $\mu$, and study how flavor diffusion changes in a system with increasing density, including the matrix form of the diffusion coefficient in such systems.

</details>

### [Scaling models for the EMC effect and its isospin dependence](https://arxiv.org/abs/2612.23329)
*Abhyuday Sharda, John Arrington, Nadia Fomin et al.* · `nucl-th` · arXiv:2612.23329v1 · relevance 0.14

- **In one sentence**: The paper tests several simple hypotheses for the origin of the EMC effect (the suppression of quark distributions in bound nucleons) using ab initio calculations in light nuclei, and predicts both their mass dependence and their isospin (proton-versus-neutron) dependence.
- **In plain words**: Protons and neutrons inside a nucleus seem to carry a slightly different mix of their internal building blocks (quarks) than free ones do, a effect known as the EMC effect. This paper compares several simple explanations for it, using detailed computer calculations of light atomic nuclei. The authors find that the explanations give nearly the same overall effect, but they predict very different differences between protons and neutrons, which could help tell them apart.
- **Why it matters**: Understanding the EMC effect matters for interpreting high-energy scattering experiments that probe nuclei, and the paper suggests a possible link to short-range correlations between nucleons. The text does not establish which hypothesis is correct, so the practical payoff depends on future measurements of light nuclei.
- **Background needed**: - Parton distribution functions (PDFs): maps of how much of a nucleon's momentum is carried by its quarks and gluons.
- EMC effect: the discovery that quark distributions in bound nucleons differ from those in free protons and neutrons, typically a small suppression at moderate momentum fractions.
- Isospin / flavor dependence: the difference between up and down quark content, which can differ between protons and neutrons in a nucleus.
- Short-range correlations (SRCs): brief, intense interactions between pairs of nucleons close together inside a nucleus.
- Ab initio calculations: nuclear-structure computations built from the basic nucleon-nucleon interactions, without fitting to the EMC data.
- Light nuclei: nuclei with few nucleons, where such calculations are feasible. · level: research-level

<details><summary>Original abstract</summary>

While the EMC effect has historically been parameterized as a function of nuclear mass or average nuclear density, modern calculations and new measurements of the A dependence in light nuclei suggest a more complicated connection to nuclear structure. The observation that the EMC effect scales with the contribution of short-range correlations in nuclei suggests that there may also be a flavor dependence to the EMC effect, which has generally been neglected. In this paper, we take a variety of simple hypotheses for the origin of the EMC effect and evaluate their impact in light nuclei using ab initio nuclear structure calculations. From this, we can predict both the A dependence of the EMC effect in light nuclei and the isospin dependence for each of these hypotheses. These provide an estimate of the range of potential flavor-dependent effects in nuclear pdfs, as well as predictions that can be tested using recent measurements of a range of light nuclei. We find that multiple models predict very similar results for the EMC effect in stable and even unstable light nuclei, making it difficult to separate these different physical pictures. However, while the overall EMC effect of these models is very similar, they make very different predictions for the flavor-asymmetry of the EMC effect, providing a way to distinguish between different underlying mechanisms, and the possibility of explaining the underlying cause of the correlation between the EMC effect and SRCs.

</details>

## Quantum information and computing

### [Information bounds on private quantum sensing](https://arxiv.org/abs/2612.24142)
*Matteo Rosati, Marco Barbieri* · `quant-ph` · arXiv:2612.24142v1 · relevance 0.21

- **In one sentence**: The paper derives an information-theoretic bound, in the style of quantum key distribution secret-key rates, that limits how precisely a network of quantum sensors can estimate a parameter when an eavesdropper also gains information, and evaluates it for qubit and continuous-variable sensor networks using check-round data.
- **In plain words**: This paper looks at quantum sensors shared across a network, where a parameter such as a physical quantity is measured by several nodes, and an eavesdropper might also learn about it. The authors show that the gap between how much the eavesdropper learns and how much the legitimate users learn sets a limit on the ratio of their estimation errors. They apply this to qubit and continuous-variable sensor networks and report that, in the continuous-variable case, Gaussian attacks are optimal for the eavesdropper.
- **Why it matters**: Private quantum sensing sits where quantum metrology (precise measurement) meets quantum communication (secure transmission), a link the abstract says is currently lacking a shared framework. The approach may help assess how much measurement accuracy a network can keep while keeping information from untrusted nodes, though the text alone does not establish practical impact.
- **Background needed**: - Quantum metrology: using quantum states to estimate a physical parameter more precisely than classical methods allow.
- Estimation error: how far a sensor's estimate typically falls from the true value.
- Eavesdropper: an untrusted party trying to learn the same information without being detected.
- Secret-key rate: how many secure bits per use can be shared in quantum cryptography; the paper frames sensing performance in similar terms.
- Qubit: the basic quantum bit, a two-level system.
- Continuous-variable systems: quantum systems described by continuous quantities such as light field amplitudes.
- Gaussian attack: an eavesdropping strategy using Gaussian-distributed quantum states, a standard class in continuous-variable cryptography.
- Check rounds: test measurements used to detect and characterise eavesdropping. · level: research-level

<details><summary>Original abstract</summary>

Efforts towards understanding private network quantum sensing are hindered by the lack of a shared conceptual framework between quantum metrology and quantum communications. Here we show that the exponential of the difference of the information held by an eavesdropper and that of the legitimate users bounds the ratio between their estimation errors. The metrological performance is thus evaluated in terms akin to a secret-key rate. Thanks to the general applicability of our method, we evaluate the bound for qubit and continuous-variable sensor networks using check-round data alone; we show that Gaussian attacks are optimal in the latter case, and also limit what untrusted nodes can learn.

</details>

### [Single-ion logical qubit with strongly biased errors](https://arxiv.org/abs/2612.23715)
*Jameson O'Reilly, Vikas Buchemmavari, Oliver Miller et al.* · `quant-ph` · arXiv:2612.23715v1 · relevance 0.20

- **In one sentence**: The paper characterizes the error structure of a Z-basis spin-cat logical qubit encoded in the metastable D5/2 manifold of a single trapped 40Ca+ ion, reporting erasure, bias, and autonomous-correction results during a bias-preserving entangling gate.
- **In plain words**: This work looks at a way of storing one quantum bit of information in a single charged calcium atom held in a trap, using a larger set of internal energy levels than usual so that errors take more predictable forms. The authors report that most errors they detected were erasures (known losses at a known location) that mostly came from one of the two qubit states, and that phase-flip errors dominated over bit flips. They also show that amplitude errors from light scattering and single-qubit gates could be corrected repeatedly and automatically.
- **Why it matters**: Error-correction schemes that know the kind of error they face, such as erasures or strongly biased errors, can in principle need fewer physical resources, so the combination of biases reported here is of interest to the quantum computing community. The text does not show how far these features translate into practical gains, so that connection remains a hope rather than a demonstrated result.
- **Background needed**: - Qubit: a quantum bit, a two-level system whose state can be a mix of 0 and 1.
- Logical qubit: one protected qubit built from several physical ones, so errors can be detected and fixed.
- Qudit / high-dimensional system: a quantum system with more than two levels, here used to hold a qubit.
- Trapped ion: a single charged atom suspended by electric fields and manipulated with lasers.
- Metastable level: an excited energy state that lives unusually long before decaying.
- Spin-cat code: a code that stores information in superpositions of two distinct coherent states.
- Erasure error: an error whose location is known, such as an atom leaving the qubit subspace.
- Bit flip vs. phase flip: a bit flip swaps 0 and 1; a phase flip changes the sign of a superposition.
- Error bias: errors of one type occurring much more often than others, which can simplify correction.
- Bias-preserving gate: a logic operation that keeps the biased error structure intact. · level: research-level

<details><summary>Original abstract</summary>

Encoding logical qubits in high-dimensional qudits provides a mechanism to reduce the resources needed to achieve fault-tolerant error correction. Here, we study the error structure of a $Z$-basis spin-cat encoded in the metastable D$_{5/2}$ manifold of a $^{40}$Ca$^+$ ion. During a bias-preserving maximally-entangling gate, we project a maximum erasure fraction of $>96\%$, a bias of $\sim1000$ for those erasure errors to originate from the lower qubit state, and a strong Pauli error bias towards phase flips. Leakage and bit flip errors are negligible due to the simple level structure and selection rules, respectively. Further, we experimentally demonstrate repeated autonomous correction of amplitude errors induced by spontaneous scattering and by single qubit gates, which helps to prevent bit flips across long circuits. The simultaneous presence of all three of these error biases is unique to this encoding and this platform, which maintains its pre-existing compatibility with high-rate error correction codes and potential for ultra high-fidelity control. All of these features are known to enable more efficient quantum error correction on their own and their combination may lead to further gains.

</details>

## Optics and atomic physics

### [Frequency stability transfer between lasers separated by 180 nm through an unbalanced interferometer assisted by an acousto-Optic tunable filter](https://arxiv.org/abs/2612.24700)
*Mathias Polverino, Sacha Welinski, Vincent Crozatier et al.* · `physics.optics` · arXiv:2612.24700v1 · relevance 0.16

- **In one sentence**: The paper demonstrates transferring the frequency stability of one laser to another laser 180 nm away in wavelength, using an unbalanced interferometer and an acousto-optic tunable filter, with the transferred stability checked via electromagnetically induced transparency.
- **In plain words**: Lasers used in atomic experiments need their colour (frequency) held very steady. This work shows a way to copy the steadiness of one laser onto a second laser whose colour is quite different, using a light-splitting setup and a tunable optical filter. The controlled laser stayed stable to better than one part in ten billion over about 2000 seconds, as shown by a standard atomic test.
- **Why it matters**: The approach is presented as a way to control several lasers at different wavelengths with minimal optical power in a compact setup, which could suit quantum experiments that need many colours. The text does not show how widely it would work beyond the demonstrated case, so its broader usefulness remains to be tested.
- **Background needed**: - Laser frequency (colour) and its stability: how much the colour drifts over time; "relative stability of 1e-10" means the frequency varies by about one part in ten billion.
- Unbalanced interferometer: a device that splits light into two paths of different length and recombines them, so that frequency changes show up as measurable phase changes.
- Acousto-optic tunable filter: a crystal driven by sound waves that selects a chosen optical colour, allowing it to be tuned electronically.
- Electromagnetically induced transparency: a quantum effect in which a gas of atoms becomes transparent to a laser under a second laser's influence; its narrow feature is used as a sensitive test of laser stability.
- Frequency locking: using feedback to keep a laser's colour fixed relative to a reference. · level: research-level

<details><summary>Original abstract</summary>

We demonstrate an optical frequency stability transfer between two lasers separated by 180 nm using an unbalanced interferometer and an acousto-optic tunable filter. The controlled laser achieved a relative stability better than $1\times{}10^{-10}$ up to $2\times{}10^{3}$s, showcased through the phenomenon of Electromagnetically Induced Transparency. The lock enables frequency tuning over hundreds of MHz while preserving stability and low-frequency noise operation. This method requires minimal laser power and provides continuous and broadband differentiated control over the stabilized lasers, paving the way for a multi-wavelength and compact laser control architecture compatible with quantum applications.

</details>

### [A fermionic $^{171}$Yb clock-magic microscope enabled by matter-wave refocusing](https://arxiv.org/abs/2612.24789)
*Ren\'e A. Villela, Er Zu, Fabian Maier et al.* · `cond-mat.quant-gas` · arXiv:2612.24789v1 · relevance 0.12

- **In one sentence**: The paper reports site-resolved fluorescence imaging of fermionic 171Yb atoms in a clock-magic 3D optical lattice, with a single-plane preparation based on direct laser cooling and matter-wave refocusing in an elliptical light sheet.
- **In plain words**: Researchers want to take a snapshot of individual atoms held in a grid of laser light, one atom per spot, which is useful for building quantum simulators. This work uses a particular type of atom (ytterbium-171, a fermion) and cools it with lasers alone rather than by evaporation. They report that atoms can be cooled close to their lowest motional energy and then imaged with high accuracy at individual grid sites.
- **Why it matters**: The text reports that the same cooling could restore atoms to their ground motional state after imaging, so atoms might be reused or replaced, which the authors say paves the way to continuous fermionic quantum simulators. This is a stated goal rather than a demonstrated result, so its practical impact remains to be shown.
- **Background needed**: - Optical lattice: a grid of focused laser light that traps atoms at regularly spaced points, like egg cartons for atoms.
- Fermion: a class of particles (like electrons) that obey the Pauli exclusion principle, so two identical ones cannot share a state; the paper uses 171Yb.
- Quantum simulator: an engineered array of atoms used to mimic and study the behaviour of other quantum systems.
- Laser cooling: slowing atoms with laser light so they become colder (less random motion); sideband cooling further reduces motion to near the lowest quantum energy level.
- Ground-state fraction: the share of atoms in the lowest possible motional energy state; 0.95 means about 95% of atoms.
- Magic conditions: laser wavelengths chosen so that the trapping light does not shift the energy levels used for clock transitions or imaging.
- Fluorescence imaging: detecting light an atom emits when illuminated, to see where atoms are.
- Matter-wave lens: using a light potential to focus the spreading quantum wave of an atom cloud, here at a set instant.
- Autoencoder: a neural network that compresses and reconstructs data; here used to read out atom occupations from images. · level: research-level

<details><summary>Original abstract</summary>

We demonstrate site-resolved imaging of fermionic $^{171}$Yb in a clock-magic three-dimensional (3D) optical lattice with in-plane lattice constant $a \sim 380$ nm. The entire preparation of ultracold fermions in a single 2D layer consists of direct laser cooling combined with matter-wave refocusing. We load the atoms from a 3D magneto-optical trap on the 556 nm intercombination line into several planes of the 3D lattice and cool them with in-lattice molasses and with clock sideband cooling along the vertical axis. Released into a tightly focused elliptical light sheet that acts as a matter-wave lens, sufficiently cold atoms refocus at its center after a quarter of the sheet's trap period. Quenching the 3D lattice back on at that instant recaptures them into a single plane, and recooling along all three axes results in a 3D motional ground-state fraction of $0.95^{+0.05}_{-0.17}$. Fluorescence imaging on the broad 399 nm $^1S_0 \rightarrow {}^1P_1$ transition resolves single lattice sites, with simultaneous Raman sideband cooling on the 556 nm intercombination line under near-magic conditions for the optical pumping transition. The on-site occupations are reconstructed with a fidelity of 99.82(2)% per atom by a convolutional autoencoder trained on experimental snapshots without supervision, and we measure a pinning fidelity of 98.40(3)% per 1 s exposure across a region of about 7000 lattice sites. Since the sample is cooled in the lattice rather than by evaporation, the same cooling could restore the motional ground state after imaging, so that atoms could be reused or replaced from a reservoir, paving the way to continuous fermionic quantum simulators.

</details>

## Fluids and plasma

### [Study on the evolution of safety factor and kink modes in tokamak sawtooth discharges under ohmic heating conditions](https://arxiv.org/abs/2612.23607)
*Yong Shen, Jiaqi Dong, Hongda He et al.* · `physics.plasm-ph` · arXiv:2612.23607v1 · relevance 0.09

- **In one sentence**: Using EFIT equilibrium and GATO stability simulations of ohmic sawtooth discharges in the HL-2A tokamak, this paper scans the axial safety factor q_0 and poloidal beta to trace how internal kink modes develop and trigger sawtooth collapses and internal disruptions.
- **In plain words**: Fusion reactors called tokamaks heat plasma (a very hot, electrically charged gas) with electric current, and the plasma often shows a regular "sawtooth" pattern of slow buildup followed by sudden collapse. This paper uses computer models of the HL-2A tokamak to study how an internal wobble-like instability, called a kink mode, grows during this cycle. The authors report that the instability appears when a key stability number drops below 1 and becomes unstable once the plasma pressure ratio exceeds about 0.3, and that its growth can cause the sudden collapse.
- **Why it matters**: Sawtooth collapses can cause internal disruptions, and the paper argues that whether these grow into full plasma disruptions depends on whether the kink mode keeps developing. This may matter for operating fusion devices safely, but the text alone does not show how far the results generalize beyond HL-2A.
- **Background needed**: - Tokamak: a doughnut-shaped magnetic device that confines hot plasma for fusion research.
- Ohmic heating: heating the plasma by passing electric current through it, as in a resistor.
- Safety factor q: a measure of how much the magnetic field lines twist around the plasma; q_0 is its value at the center.
- Sawtooth: a repeated cycle in which core temperature builds slowly and then drops suddenly.
- Kink mode: a helical distortion of the plasma column that can grow unstable.
- Poloidal beta: a ratio comparing plasma pressure to the magnetic pressure from the field around the plasma's cross-section.
- MHD (magnetohydrodynamics): the fluid-like description of a conducting plasma used in these models.
- EFIT and GATO: computer codes for reconstructing equilibrium and testing stability.
- Disruption: a sudden loss of plasma confinement that can damage the device. · level: research-level

<details><summary>Original abstract</summary>

Sawtooth discharge is an important discharge mode in tokamak experiments. Based on ohmic discharge experiments in the HL-2A tokamak and employing the MHD equilibrium code EFIT and stability code GATO, this study investigates the evolution of kink modes in toakamk sawtooth discharges by simulating and scanning the magnetohydrodynamic (MHD) equilibrium and stability at different axial safety factor (q_0) and poloidal beta (\b{eta}_"p" ). The results indicate that during the sawtooth quiescent phase, the q_0 of circular cross-section plasma typically ranges between 0.6 and 0.8, while the q_0 of divertor plasma is slightly less than 1, and it relaxes to slightly above 1 when the sawtooth wave collapses. When q_0<1, an m=1/n=1 internal kink mode appears in the plasma. If \b{eta}_"p" >0.3, the mode becomes unstable. As \b{eta}_p increases, the instability continues to develop, and at higher \b{eta}_"p" , the growth of kink instability leads to internal disruptions, triggering sawtooth collapse. Sawtooth discharges are in a dynamic process where the plasma oscillates between unstable (when q_0<1) and stable (when q_0>1) states during each sawtooth cycle. As long as the operational \b{eta} limit is not beyond, internal disruptions caused by kink instability do not lead to major disruptions. Whether the plasma disrupts or not depends on whether the kink mode continues to develop, so the operational \b{eta} limit is determined on the base of the kink mode \b{eta} limit when q_0~>1. We explained the internal disruptions and sawtooth collapses from the perspective of evolution of kink modes according to experimental and simulation results.

</details>

### [Evaluation of Explicit Algebraic Reynolds Stress Models for Turbulent Flow Simulations](https://arxiv.org/abs/2612.24890)
*Thamires das Chagas Silva, Jo\~ao Luiz F. Azevedo* · `physics.flu-dyn` · arXiv:2612.24890v1 · relevance 0.09

- **In one sentence**: Evaluates two explicit algebraic Reynolds stress models, nonlinear turbulence closures, within 3-D RANS finite-volume solvers on unstructured grids for transonic aeronautical flows with shocks, shock-boundary-layer interaction, and separation.
- **In plain words**: This paper looks at how to better predict the swirling, chaotic motion of air around aircraft wings and bodies, especially when shock waves form and interact with the thin layer of slowed air near a surface. The authors test two more advanced mathematical descriptions of that turbulence inside a standard computer simulation. They report that the test cases, which are somewhat simplified, suggest these nonlinear models could improve predictions for transonic flows with shocks.
- **Why it matters**: Predicting shocks and flow separation accurately matters for aircraft design, and the text frames the work as a cost-effective option industry could use. The text reports potential for improvement only on simplified test cases, so it does not show that the models are ready for routine design work.
- **Background needed**: - Reynolds-averaged Navier-Stokes (RANS) equations: the standard way to model the average effect of turbulence in fluid flow simulations.
- Turbulence closure model: an extra set of equations or rules that stands in for the small-scale turbulent motion RANS leaves out.
- Reynolds stress: the extra apparent stress that turbulent swirls exert on the flow; more advanced models try to capture it more faithfully.
- Explicit algebraic Reynolds stress model (EARSM): a simpler-to-solve form of such advanced models that expresses the stress directly through algebra rather than full extra transport equations.
- Nonlinear models: models that include higher-order terms, which can capture effects that simpler linear eddy-viscosity models miss.
- Transonic shock and separation: near-sonic airflow forms shock waves, which can cause the boundary layer (thin slow layer near a surface) to detach.
- Finite volume method on unstructured grids: a way of dividing the flow region into many small cells and conserving quantities cell by cell. · level: research-level

<details><summary>Original abstract</summary>

Two explicit algebraic Reynolds stress models (EARSMs) are evaluated in the present work to simulate turbulent flows around aeronautical configurations. The paper solves the 3-D Reynolds-averaged Navier-Stokes (RANS) equations, coupled with appropriate turbulence closure models. Equations are discretized using a cell-centered, finite volume method for general unstructured grids. The main thrust of the work is to study the possible improvement in the representation of flight conditions in which there are shock waves, interaction between shock waves and boundary layers, or flows with separation. The present work is part of an effort concerned with evaluating the effects of more advanced turbulence models in the solution of such flows, at the same time that providing for a cost-effective flow simulation capability that could be used by industry. The test cases addressed in the paper, although still somewhat simplified, demonstrate that there is potential for improvement in the representation of transonic flows with shock waves with the use of the nonlinear turbulence models.

</details>

## Biological physics

### [Non-reciprocal consumer-resource dynamics beyond the classical niche paradigm](https://arxiv.org/abs/2612.24906)
*Paul Duruisseau, Ada Altieri* · `cond-mat.dis-nn` · arXiv:2612.24906v1 · relevance 0.05

- **In one sentence**: A dynamical mean-field analysis of the non-reciprocal MacArthur consumer-resource model, deriving effective stochastic dynamics and a linear-stability threshold for logistic, sublinear and chemostat-type resource supply.
- **In plain words**: The paper asks when many species competing for shared resources settle into a stable mix, and when their populations keep fluctuating. It studies a simple model where consumers use up resources, and the resources regrow, with the two sides not acting symmetrically on each other. Using a mathematical method that averages over many random interactions, the authors find that the tipping point into persistent fluctuations depends on how reciprocal the interactions are and on the share of consumers that survive relative to resources that remain undepleted.
- **Why it matters**: Most classic ecological theory assumes competition is symmetric, so this work tests whether that assumption matters for stability. The text does not indicate applications beyond theory, so its wider relevance is uncertain from the abstract alone.
- **Background needed**: - Consumer-resource model: species (consumers) draw down shared resources, and resources regrow on their own schedule.
- MacArthur model: a classic ecology model of competition for resources, usually assumed symmetric.
- Non-reciprocal interactions: the effect of species A on B differs from the effect of B on A.
- Mean-field theory: approximating the effect of many random interactions by a single averaged effect, useful when there are very many species.
- Generating functional: a mathematical tool for turning a random many-body system into tractable effective equations.
- Linear stability analysis: checking whether small disturbances grow or die out near a steady state.
- Logistic, sublinear growth and chemostat: different ways resources are replenished (chemostat means steady inflow and outflow, as in a lab culture vessel). · level: research-level

<details><summary>Original abstract</summary>

When does competition for resources lead to stable coexistence, and when does it generate persistent fluctuations? We address this question through a dynamical mean-field theory of the non-reciprocal MacArthur consumer-resource model, in which resource depletion and consumer growth are governed by distinct, correlated interaction matrices. Using a generating functional approach, we derive effective stochastic processes that retain the full retarded feedback between consumers and resources in the thermodynamic limit. For logistic resource growth, a linear perturbation analysis reveals that the onset of collective instability is controlled by the interplay between interaction reciprocity and the ratio of surviving consumers to non-depleted resources. For more general supply mechanisms, including sublinear growth and chemostat dynamics, this threshold is further modulated by a factor quantifying the heterogeneity of individual resource responses. These results connect ecological selection to dynamical stability and clarify how resource renewal shapes coexistence in non-reciprocally interacting communities.

</details>

### [Percolation-based model of the time-dependent elastic properties of porous titanium-bone tissue composites](https://arxiv.org/abs/2612.23028)
*Daria Kyvala* · `physics.bio-ph` · arXiv:2612.23028v1 · relevance 0.05

- **In one sentence**: An effective percolation model is used to describe how the stiffness (Young's modulus) of porous titanium scaffolds filled with growing bone evolves over time, and it compares two hypotheses about when bone forms a connected network.
- **In plain words**: Metal implants with tiny pores are sometimes placed in bone, and new bone grows into those pores over time, which changes how stiff the implant-bone combination is. This paper builds a simple mathematical model based on percolation (the idea of when scattered pieces first link up into one connected whole) and tests it against previously published measurements from titanium scaffolds with 30, 40 and 50% porosity. The authors found that a model assuming bone connects early, before it fully matures, fits the data better and uses fewer adjustable parameters than the alternative.
- **Why it matters**: Predicting how an implant gains stiffness as bone grows into it matters for designing scaffolds that load-bear safely. The work is a minimal, simplified model, so its value lies mainly in offering a testable framework rather than a validated predictive tool; the text does not show how well it generalises beyond the three scaffold types studied.
- **Background needed**: - Porosity: the fraction of a material's volume that is empty space (here, pores in a titanium scaffold).
- Young's modulus: a measure of stiffness, i.e. how much a material resists being stretched or compressed.
- Percolation: the threshold at which randomly placed connected pieces first form a network spanning the whole sample, like water first flowing through a sponge.
- Scaffold: a porous structure that supports tissue growth, here titanium implanted into bone.
- Maturation: the process by which newly formed bone becomes denser and mechanically stronger over time.
- Hypothesis H1 vs H2: H1 says a connected bone network forms early and then matures; H2 says new, immature bone adds little stiffness until it matures and then forms a connected network. · level: research-level

<details><summary>Original abstract</summary>

Changes in the mechanical properties of implanted metallic scaffold into a bone depend not only on the amount and its maturation, but also on ability of the ingrown bone to form a mechanically connected network within the scaffold pores. This work presents an effective percolation model for calculating the time-dependent evolution of the Young's modulus of a titanium-bone biocomposite. The model was applied to previously reported experimental data for titanium scaffolds with porosities of 30, 40 and 50%. Two competing mechanisms were considered by two alternative hypotheses. The first hypothesis assumes that a connected bone network is formed at an early stage and is followed by subsequent tissue maturation. In other words, percolation and the formation of a large connected cluster within the pore space occur earlier than the major maturation of the bone tissue. The second hypothesis assumes that newly formed bone has only a weak mechanical impact before maturation and the main increase in the elastic modulus occurs later, when a percolating cluster is formed by already matured bone tissue. Both hypotheses reproduce the experimental data, although H1 provides a better fit with fewer adjustable parameters, supporting the early-connectivity scenario. The proposed model provides a minimal description of bone filling, connectivity and maturation, relating these processes to the macroscopic stiffness without explicitly resolving the spatial mechanobiology of the scaffold. The results demonstrate how alternative assumptions about bone network formation and maturation can be examined within a common mechanical framework. The model provides a basis for further development towards predictive descriptions of bone growth and scaffold-tissue interaction.

</details>

## Climate, atmosphere and Earth

### [Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives](https://arxiv.org/abs/2612.23292)
*Qingsong Xu, Yao Li, Jonathan L. Bamber et al.* · `cs.CV` · arXiv:2612.23292v1 · relevance 0.06

- **In one sentence**: HazardX is a proposed unified framework that reviews and benchmarks multimodal foundation models for monitoring (extracting hazard states from Earth observation data) and forecasting (predicting hazard evolution) of floods, landslides, and wildfires.
- **In plain words**: This paper looks at how computer models can watch for and predict natural disasters such as floods, landslides, and wildfires, using satellite and other Earth-imaging data. The authors bring together two areas that have usually been studied separately: spotting a hazard as it happens, and forecasting how it will spread or change. They also tested 20 monitoring methods and 11 forecasting methods on public datasets and report that no single model design or size worked best across all cases.
- **Why it matters**: Disaster risk is rising as climate change intensifies and more people live in exposed areas, so better hazard tools matter. The comparison across hazards and model types may help researchers and agencies choose approaches, though the text does not show how the framework performs in real emergency use.
- **Background needed**: - Earth observation (EO) data: images and measurements taken from satellites or aircraft, across several light wavelengths (spectral bands) and over time.
- Monitoring vs. forecasting: monitoring identifies what is happening now (for example, where flood water is); forecasting predicts what will happen next.
- Foundation model: a large AI model trained on broad data that can be reused and adapted for many specific tasks.
- Multimodal: combining different kinds of input, such as several sensors or image types with weather and terrain data.
- Benchmark: a standard set of datasets and tests used to compare methods fairly.
- Spatiotemporal: involving both location and time. · level: research-level

<details><summary>Original abstract</summary>

As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extracting observed hazard states from Earth observation (EO) data, whereas forecasting seeks to predict their subsequent spatiotemporal evolution. This fragmentation limits systematic comparison across hazards and modelling paradigms and constrains the development of multimodal foundation models. Here, we introduce HazardX, a unified framework for multimodal foundation models in natural hazard monitoring and forecasting. Specifically, HazardX-Monitoring reviews representative monitoring datasets and methods and organizes heterogeneous spatial, spectral, temporal, and cross-sensor EO information within a common multimodal representation paradigm. HazardX-Forecasting reviews natural hazard forecasting datasets and modelling approaches and establishes a multimodal spatiotemporal formulation that integrates evolving hazard states and dynamic forcings with static environmental attributes. HazardX-Bench independently evaluates monitoring and forecasting capabilities across floods, landslides, and wildfires, benchmarking 20 methods on six monitoring datasets and 11 methods on four forecasting datasets. The results show that no single architecture or model scale is consistently optimal; performance instead depends on hazard characteristics, sensing configuration, temporal context, pretraining domain, and downstream adaptation. These findings motivate HazardX-Agent as a perspective on modular hazard intelligence, in which multimodal foundation models serve as reusable components for integrated monitoring, forecasting, and decision support. The HazardX community is publicly available at https://github.com/HydroPML/HazardX.

</details>

### [Report-source composition and turbulence-intensity shares in the U.S. pilot-report archive, 2001-2025](https://arxiv.org/abs/2612.23257)
*Denys Kolomiiets* · `physics.ao-ph` · arXiv:2612.23257v1 · relevance 0.06

- **In one sentence**: A source-aware audit of the public U.S. pilot-report (PIREP) archive asks whether its apparent decline in moderate-or-worse turbulence reports from jet aircraft reflects atmospheric change or shifts in who files the reports and how.
- **In plain words**: Pilots file short reports when they feel turbulence, and these reports are a public record that people sometimes use to judge whether turbulence in the sky is getting worse. This paper goes through about 1.9 million turbulence reports from jets flying at cruise height over the contiguous U.S. from 2001 to 2025. It finds that the share of reports rated moderate or stronger fell from 64.6% to 37.7%, but that much of this fall tracks changes in which groups submitted the reports and how they were tagged.
- **Why it matters**: Climate models suggest clear-air turbulence may be becoming more common, so a trend in pilot reports is tempting evidence. The paper matters because it shows that the archive, on its own, cannot settle that question, which is a caution for anyone reading such trends as atmospheric change.
- **Background needed**: - PIREP: a pilot's spoken or typed report of weather they encountered, such as turbulence, icing or wind.
- Clear-air turbulence: rough air with no clouds to show it, which is hard to detect and can injure people in cabins.
- MOD+: a report of moderate or greater turbulence intensity.
- Odds ratio: a measure of how much the odds of a category change; 0.64 per decade means the odds drop by about a third each ten years.
- Reanalysis and climate models: computer reconstructions of past weather and projections of future climate, used here as the independent comparison the paper calls for.
- Fixed effects and change-point tests: statistical adjustments for groups of reports and tools for detecting when a trend shifts.
- Source mix: the proportion of reports coming from different submitting streams, such as airline web forms or air traffic control centers. · level: research-level

<details><summary>Original abstract</summary>

Reanalyses and climate models indicate that clear-air turbulence at cruise altitudes is becoming more frequent. This paper asks which trend statements the public U.S. archive of pilot reports (PIREPs) supports. Its 15,964,131 records for January 2001 to October 2026, from the Iowa Environmental Mesonet, were hashed, decoded with a tested parser and de-duplicated. The primary sample is 1,922,573 turbulence-describing reports from transport jets at 25,000-45,000 ft over the contiguous United States in 2001-2025. Their share of moderate-or-greater (MOD+) reports falls from 64.6% in 2001 to 37.7% in 2025; the odds ratio per decade is 0.64 (nominal 95% interval 0.55-0.84). Tags in the text identify report-source streams: airline submissions through the Aviation Weather Center web form, tags of air route traffic control centers, and untagged reports. Their MOD+ shares differ up to 2.4-fold, and their mix changes. The mix accounts for 98-114% of the fall in 2004-2005, however a source is defined. Over the whole period its share depends on that definition and on the years compared: 10-47% between single years with streams as sources, -12% to 22% with the tag forms of each center pooled. The rest occurs within sources, including center-specific falls among untagged reports. Stream or tag fixed effects steepen the 2001-2025 odds ratio to 0.56 or 0.52, as most reports fall in 2015-2025, when the mix moved toward streams with higher MOD+ shares. A change-point detector calibrated for autocorrelated noise finds four or five breaks, and about four on a simulated smooth decline; a pre-specified shape test rejects the five-step model but not smooth change. Trend estimates from the archive therefore depend on the window, the denominator and the source mix. Reading them as atmospheric change requires source-aware models and calibration against an independent atmospheric record.

</details>

## Cosmology

### [The Fate of the Universe in Quintom Cosmology in Light of DESI DR2](https://arxiv.org/abs/2612.24699)
*Xin Ren, Yi-Fu Cai, Si-Yu Li et al.* · `astro-ph.CO` · arXiv:2612.24699v1 · relevance 0.21

- **In one sentence**: This paper surveys possible far-future fates of the Universe in Quintom dark energy models, using DESI DR2-favored CPL extrapolations and a two-field oscillating Quintom model whose equation of state repeatedly crosses the cosmological-constant boundary.
- **In plain words**: The paper asks how the universe might end, given that a recent survey (DESI) hints that the dark energy pushing space apart may be changing over time. The authors take the best-fit parametrized dark energy models and extrapolate them into the future. They also study a more complex two-field model whose dark energy repeatedly switches between speeding up and slowing down the expansion, which the text says leads to alternating phases of expansion and contraction.
- **Why it matters**: The DESI DR2 constraints are a current topic, and the paper suggests that under the CPL extrapolation the expansion could eventually shift from accelerating to decelerating. Whether this is more than a model-dependent extrapolation is not settled by the text, so it is best read as an exploration of possibilities rather than a prediction.
- **Background needed**: - Dark energy: the unknown component thought to drive the accelerating expansion of the universe.
- Equation of state (EoS): a ratio describing how dark energy's pressure relates to its density; -1 corresponds to a cosmological constant (a fixed, unchanging energy).
- Quintom: a class of dark energy models in which the EoS crosses the -1 boundary, with Quintom-B meaning it moves from below -1 toward above it over time.
- CPL parametrization: a standard simple formula (Chevallier–Polarski–Linder) for how the EoS changes with time, used to fit data and extrapolate.
- DESI: the Dark Energy Spectroscopic Instrument, a galaxy survey; DR2 is its second data release.
- Accelerated vs. decelerated expansion: whether the universe's expansion is speeding up or slowing down. · level: research-level

<details><summary>Original abstract</summary>

We investigate the future fate of the Universe in Quintom dark energy scenarios. We first summarize the possible future fates of the Universe corresponding to different parametrized dark energy models. In particular, the Dark Energy Spectroscopic Instrument DR2 constraints favoring a Quintom-B evolution suggest a future transition from accelerated to decelerated expansion under the Chevallier--Polarski--Linder (CPL) extrapolation. We then consider a two-field oscillating Quintom model in which the effective dark energy EoS repeatedly crosses the cosmological constant boundary. By relating the model parameters to the observationally constrained CPL parameters, we investigate its future cosmological evolution. The oscillating Quintom scenario exhibits alternating phases of cosmic expansion and contraction, demonstrating that this scenario can produce a richer evolutionary behavior for the Universe.

</details>

### [Cosmic birefringence tomography with radio galaxies II: Constraints on dark energy induced birefringence and its frequency independence](https://arxiv.org/abs/2612.25071)
*Fumihiro Naokawa, Toshiya Namikawa* · `astro-ph.CO` · arXiv:2612.25071v1 · relevance 0.15

- **In one sentence**: Constrains the redshift evolution of dark-energy-induced cosmic birefringence (rotation of light's polarization plane) using radio-galaxy polarization samples, testing the n·π phase ambiguity and the frequency dependence (spectral index d) of the signal.
- **In plain words**: This paper asks whether the plane of polarization of light from distant sources gets slowly twisted as it travels through the universe, which would be a hint of dark energy interacting with light. The authors use catalogues of polarized radio galaxies from an earlier study and find that the twist is consistent with zero, with a value of -0.3 ± 1.3 degrees if the ambiguity is set to zero. They also test how the twist depends on radio frequency and report a tight limit on that dependence.
- **Why it matters**: If real, a polarization twist from dark energy would be a new window on what dark energy is and could help explain the reported twist in cosmic microwave background light. The result is consistent with no effect, and the text notes that systematic errors from instrument angle calibration could still matter, so it should be read as a constraint rather than a detection.
- **Background needed**: - Cosmic birefringence: a rotation of the polarization direction of light as it travels across cosmological distances.
- Polarization angle: the orientation of the electric field's oscillation in a light wave; it can be rotated by magnetized plasma or by hypothetical new physics.
- Radio galaxies: distant galaxies whose radio emission is polarized, used here as light sources at different distances (redshifts).
- Redshift: a measure of how far away and how long ago a source is, based on how much its light is stretched.
- Phase ambiguity (nπ): polarization angles are only measured modulo 180°, so a rotation of n·π is indistinguishable from none; n=0 is the physically unambiguous case.
- Spectral index d: describes how the rotation scales with observing frequency; Faraday rotation corresponds to d = -2, and the paper finds d consistent with zero.
- Calibration systematics: small errors in the measured instrument orientation can mimic a rotation. · level: research-level

<details><summary>Original abstract</summary>

We constrain the redshift evolution of cosmic birefringence induced by dark energy using the standard cross samples obtained by Battye, Jackson \& Browne (2026). We conclude that dark-energy-induced birefringence for nonzero integer values of $n$ associated with the $n\pi$ phase ambiguity are rejected. If $n=0$, we obtain $\beta_{\mathrm{CMB}} = -0.3 \pm 1.3~\mathrm{deg}$ that could still include systematics from miscalibration angle. This result is consistent with zero but also includes the values of $\beta_{\mathrm{CMB}}$ reported from CMB observations within $1\sigma$. We further investigate the frequency dependence of the reported cosmic birefringence signal using our dataset, and obtain the most stringent constraint on the spectral index for the late time cosmic birefringence, $d = -0.11^{+0.39}_{-0.33}$, excluding Faraday rotation ($d=-2$) at more than $5\sigma$.

</details>

## Galaxies

### [JADES: How Star Formation Histories Trend with Large-Scale Environment Across 0.1 < z < 14](https://arxiv.org/abs/2612.23227)
*Tristen Shields, Yongda Zhu, Marcia Rieke et al.* · `astro-ph.GA` · arXiv:2612.23227v1 · relevance 0.18

- **In one sentence**: Using simulation-based inference SED fitting of about 105,000 GOODS-S galaxies with JWST/NIRCam photometry, this paper measures how stellar mass, specific star formation, and star-formation burstiness correlate with local environment over 0.1 < z < 14.
- **In plain words**: The authors study how a galaxy's star-making history depends on its neighbourhood, using images from the James Webb Space Telescope of roughly 105,000 galaxies in one patch of sky. They estimate each galaxy's past star formation with a statistical method that learns from simulated galaxies, and they measure how crowded each galaxy's surroundings are. They report that stellar mass rises with crowding at all epochs, and that star formation and its bursty, on-off pattern show environment-dependent trends that differ by mass and by cosmic time.
- **Why it matters**: Galaxies in denser surroundings are known to differ from isolated ones, and this work tries to tie that difference to the timing of star formation, including short bursts, across most of cosmic history. The results are specific to one field and depend on the modelling choices, so they are best read as evidence for these trends rather than settled conclusions about what drives them.
- **Background needed**: - Redshift (z): a measure of how far back in time we see a galaxy; larger z means earlier in the universe (z about 14 is roughly 300 million years after the Big Bang).
- JWST / NIRCam: the James Webb Space Telescope's infrared camera, which measures galaxy brightness through 17 colour filters here.
- SED fitting: inferring a galaxy's properties (mass, star formation history) by matching its measured colours to model predictions.
- Simulation-based inference (SBI): a machine-learning approach that learns the link between model parameters and observations from many simulated galaxies.
- Star formation history (SFH): how fast a galaxy formed stars over time; "dense basis" is one flexible way of describing it.
- Burstiness: here, the ratio of star formation in the last 10 million years to that in the last 100 million years; higher means a recent burst.
- Environment: local galaxy density, estimated with kernel density estimation (a smoothed count of neighbours).
- Quenching: a galaxy's star formation shutting down.
- GOODS-S: a well-studied deep-survey region of sky. · level: research-level

<details><summary>Original abstract</summary>

Observations from JWST have revealed that high redshift galaxies go through bursts and quiescent periods in their star formation histories (SFHs). It is well-known that observed properties of galaxies are correlated with their environment, with star formation (and possibly bursty star formation) being among them. In this work, we use a simulation-based inference (SBI) approach for SED fitting to infer the SED parameters for ~105,000 galaxies within the GOODS-S field with photometric redshifts $0.1 < z < 14$. We train an SBI model to infer physical galaxy parameters from integrated photometry in 17 JWST/NIRCam filters, with the flexibility to account for missing coverage in different filters. Using the "dense basis" non-parametric SFHs to measure star formation averaged on different timescales, and weighted Gaussian kernel density estimation (KDE) with boundary correction to measure galaxy environment, we explore how star formation and the burstiness of SFHs correlate with environment across redshift and stellar mass. Stellar mass trends positively with environment at all redshifts. We find evidence for environmental quenching at $z < 2$ and $M_\star > 10^8 M_{\odot}$, while specific star formation trends positively with the environment at most stellar masses at $2 < z < 3$. The burstiness of SFHs, defined as the ratio of SFR in the last 10 Myr to the last 100 Myr, trends positively with the environment at low masses ($M_{\star} < 10^{7.5} M_{\odot}$) for redshifts $z < 3$, and at masses $10^7 < M_{\star} < 10^9 M_{\odot}$ for redshifts $z > 3$.

</details>

### [CampFIRE: massive, bound star clusters dominate star formation in simulated high-redshift galaxies](https://arxiv.org/abs/2612.23133)
*Connor A. Painter, Jenna Samuel, Michael Boylan-Kolchin et al.* · `astro-ph.GA` · arXiv:2612.23133v1 · relevance 0.15

- **In one sentence**: Using the CampFIRE-800 cosmological simulation (FIRE-3 physics), the paper tracks 1488 bound star clusters at 9 ≲ z ≲ 20 and reports that massive clusters dominate early star formation and that the global cluster mass function has slope β ≈ −1.23 ± 0.04 and truncation mass ≈ 3×10^6 M☉.
- **In plain words**: This paper uses a computer simulation of the early universe, roughly the first few hundred million years after the Big Bang, to study dense groups of newborn stars called star clusters. The authors followed about 1500 clusters that are heavy and tightly bound, and they compared their sizes, ages and masses with observed compact star clusters from that era. They found that most of the new stars in the simulated early period formed inside these massive clusters, and that many clusters lasted until the end of the run.
- **Why it matters**: If clustered star formation is as dominant as the simulation suggests, it could change how astronomers interpret the light from distant young galaxies. The clusters are also plausibly the ancestors of some metal-poor globular clusters seen in the Milky Way today, though the text frames this as an expectation rather than a demonstrated link.
- **Background needed**: - Cosmological simulation: a computer model that evolves matter and gas from near the Big Bang forward in time, with stars formed according to rules.
- Redshift (z): a measure of how far back in time we look; larger z means earlier. z ≈ 9–20 corresponds to roughly the first few hundred million years.
- Star cluster: a group of stars born together from the same gas cloud. "Bound" means gravity holds it together rather than letting it disperse.
- Globular cluster: an old, dense cluster of stars orbiting a galaxy's halo; metal-poor ones are thought to be among the oldest.
- FIRE physics: a set of recipes for gas cooling, star formation and feedback (such as supernovae) used in the simulation.
- Cluster mass function: how many clusters exist at each mass; a power-law slope β describes how steeply numbers fall with mass, and a truncation mass marks where the trend cuts off.
- Gas surface density: how much gas sits per unit area in a galaxy; the paper argues clustering is more important when this is high. · level: research-level

<details><summary>Original abstract</summary>

Theoretical expectations and recent observational results point to an increasing contribution of massive, bound clusters to star formation as gas surface densities increase, a condition expected to be common in galaxies at cosmic dawn. We analyze $1488$ bound star clusters with masses of $M_{\rm cl} \gtrsim 4 \times 10^4\,M_\odot$ (corresponding to $\ge 50$ particles) identified at $9 \lesssim z \lesssim 20$ in CampFIRE-800, a cosmological simulation of galaxy formation implementing FIRE-3 physics over a ($5\,{\rm comoving\,Mpc})^3$ volume. Cluster initial masses ($M_{\mathrm{cl}} = 10^4\mathrm{-}10^7\,M_{\odot}$), age spreads ($\sigma_{\mathrm{age}} = 0.2\mathrm{-}5\,\mathrm{Myr}$), and sizes ($R_{\mathrm{cl},50} = 1\mathrm{-}10\,\mathrm{pc}$) are consistent with recent observations of high-$z$ compact single-burst star clusters and expected progenitors of local metal-poor globular clusters. The simulated clusters are long-lived: $79\%$ of identified clusters survive to the simulation end at $z=8.9$ (with a corresponding maximum age of $\sim 350\,\mathrm{Myr}$). Simulation-wide, star formation is dominated by massive, bound clusters: $72\%$ of $z>9$ star formation originates in clusters with $M_{\mathrm{cl}} \ge 4 \times 10^4\,M_{\odot}$ and $48\%$ comes from clusters with $M_{\mathrm{cl}} \ge 10^6\,M_{\odot}$. The global cluster mass function has a shallow slope of $\beta \approx -1.23 \pm 0.04$ and truncation mass of $M_{\mathrm{crit}} \approx 3 \times 10^6\,M_{\odot}$. Intriguingly, $\gtrsim 50\%$ of star formation before $z=11$ occurs in isolated star-cluster-like dwarf galaxies, which have similar physical properties to clusters in other galaxies but occupy their own dark matter halo. These results underscore the importance of understanding clustered star formation in systems with high gas surface densities when interpreting observations of high-redshift galaxies.

</details>

## Exoplanets and planetary science

### [Spatially Resolved Gas Surface Densities in the HD 169142 disc from Pressure-broadened CO Line Wings](https://arxiv.org/abs/2612.24344)
*Tomohiro C. Yoshida, Hideko Nomura, Sean M. Andrews et al.* · `astro-ph.EP` · arXiv:2612.24344v1 · relevance 0.15

- **In one sentence**: Using pressure-broadened CO J=2-1 line wings from a deep concatenated ALMA image cube, this paper constrains the radial gas surface density profile of the 10 Myr-old HD 169142 protoplanetary disc, finding a gas ring near 64 au with spirals suggestive of gravitational self-regulation.
- **In plain words**: Planets form out of the gas and dust around young stars, and it has been hard to measure how much gas is actually there. This study looked at a disc around a star about 10 million years old and used the faint, broadened edges of a carbon monoxide signal, which depend on how crowded the gas molecules are, to estimate the gas amount. It finds a ring of gas peaking about 64 astronomical units from the star, with enough gas to be notable for a disc of that age.
- **Why it matters**: If the gas is really present at this age, it challenges the usual assumption that discs lose their gas within the first few million years, and it could mean planets have more time to form. The text does not establish how robust these estimates are, since the gas mass is given as a range, so the conclusion should be treated as provisional.
- **Background needed**: - Protoplanetary disc: a rotating disc of gas and dust around a young star, where planets form.
- Gas surface density: how much gas mass lies per unit area at a given distance from the star; it sets how much material is available for planets.
- ALMA: the Atacama Large Millimeter/submillimeter Array, a radio telescope network in Chile that observes molecular gas and dust in discs.
- CO J=2-1: a rotational transition of carbon monoxide, a common tracer of disc gas, emitting at millimetre wavelengths.
- Pressure broadening: collisions between molecules widen spectral lines; the wide, faint wings depend on the density of molecular hydrogen, which is the basis of the gas measurement.
- Astronomical unit (au): the Earth-Sun distance; 64 au is well beyond Neptune's orbit.
- Gravitational instability: when a disc is massive enough that its own gravity can make spirals and clumps; the paper says the gas is near this threshold.
- Herbig Ae star: a young, intermediate-mass star. · level: research-level

<details><summary>Original abstract</summary>

Characterizing the physical and chemical structures of protoplanetary discs is fundamental to understanding the processes of planet formation. In particular, the gas surface density is a critical parameter, as it determines the quantitative potential for planet formation and the gas regulates physical and chemical processes within the disc. However, it has been challenging to observationally measure the gas surface densities with conventional methods. We aim to constrain the radial profile of the gas surface density in the nearby protoplanetary disc surrounding the 10 Myr-old Herbig Ae star HD 169142 and discuss its planet formation potential in terms of its gas content. We produced a deep image cube of the CO $J=2-1$ line at 0.15 arcsec resolution by concatenating all available archival Atacama Large Millimeter/submillimeter Array (ALMA) data. Our analysis focuses on the Lorentzian line wings resulting from pressure broadening, which is sensitive to the volume density of molecular hydrogen. We detect radially resolved pressure-broadened line wings and constrain the radial profile of the total gas surface density. The gas surface density shows a ring-like structure and peaks at $r=64$ au with a value of $13-51$ g cm$^{-2}$. The gas ring is colocated with the outer ring of the dust continuum disc. The gas mass within the ring at $r\sim64$ au is substantial and is estimated to be $22-90\ M_{\rm Jup}$. The gas surface density is around the threshold for gravitational instability. We also detect tightly wound spirals in the CO disc, implying that the disc is in a gravitationally self-regulated state. The detection of a significant reservoir of gas in a 10 Myr-old disc is not fully consistent with standard disc evolution scenarios, in which the gas disc is typically assumed to dissipate within the first few Myr. This may also extend the planet formation window beyond previous expectations.

</details>

### [The Search for the Planet Predicted by a Velocity Kink in the HD 97048 Protoplanetary Disk](https://arxiv.org/abs/2612.23150)
*Camryn Mullin, Ruobing Dong, Jarron Leisenring et al.* · `astro-ph.EP` · arXiv:2612.23150v1 · relevance 0.15

- **In one sentence**: A JWST/NIRCam coronagraphic imaging test (ADI and RDI, F200W and F444W) of HD 97048 searches for the planet predicted from a gas velocity kink in its protoplanetary disk, finding a 5.3σ F200W candidate offset by 34° in position angle that is not confirmed as a planet.
- **In plain words**: Young stars are often surrounded by disks of gas and dust where planets may be forming. Astronomers predicted a newborn planet in the disk around the star HD 97048 by spotting a bend in how the gas moves, and this paper points a space telescope at the spot to look for it. The team found a faint blob in one infrared color that appears in the right region of the sky but at a different angle than predicted, and they could not confirm it is a planet.
- **Why it matters**: If a gas kink reliably marks a forming planet, it would give astronomers an indirect way to find young planets that are hard to see directly. This paper is a useful test of that idea, though its main result is inconclusive, so it does not yet settle whether the kink method works.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Velocity kink: a localized change in how fast the disk gas moves, which some models link to a planet's gravity.
- Direct imaging: photographing a planet's own light, usually by blocking the bright star with a coronagraph.
- JWST/NIRCam: the James Webb Space Telescope's infrared camera; F200W and F444W are two infrared color filters.
- ADI and RDI: two ways of subtracting starlight from images (using the star's own rotation over time, or using a reference star).
- Position angle: the compass direction of a point around the star.
- Jupiter mass (M_Jup): a unit for planet mass; the predicted planet is about 2 to 3 Jupiter masses.
- Sigma (σ): a measure of how unlikely a signal is to be noise; 5.3σ is a fairly strong candidate, but systematic errors can mimic such signals.
- Evolutionary models: theory-based calculations linking a young planet's brightness to its mass and age. · level: research-level

<details><summary>Original abstract</summary>

Localized kinks in protoplanetary disk gas kinematics offer a promising indirect route to discovering newborn planets, yet independent confirmation of these candidates remains elusive. We present the latest targeted direct-imaging test of the kink-planet paradigm using JWST/NIRCam observations of HD 97048, a benchmark system wherein a $2$-$3$$\,M_{\rm Jup}$ planet has been predicted at a projected separation of $0.45^{\prime\prime}$. We perform coronagraphic imaging with the F200W and F444W filters using angular differential imaging (ADI) and reference star differential imaging (RDI). The F200W ADI results reveal a $5.3\sigma$ companion candidate offset by $34^\circ$ in position angle from the predicted planet location, with a clump at the same position in the F200W RDI data, but no corresponding detection in F444W with either method. The F200W flux of $4.5\times10^{-4}$Jy indicates a planet mass of $9.2\,M_{\rm Jup}$ for a 1 Myr planet under AMES-Cond evolutionary models and assuming no local disk extinction. The F444W upper limit is compatible with this photometric interpretation. Residual ADI systematics and structured scattered light from the disk prevent us from confirming the planetary nature of this source. At the outer edge of the scattered-light disk, our F200W data reach a detection limit of $1.7\times10^{-6}$ Jy, corresponding to $0.4\,M_{\rm Jup}$ under the same evolutionary model assumptions. The RDI analysis further resolves the disk rings in total intensity and reveals azimuth-dependent brightness asymmetries that may trace shadows or intrinsic nonaxisymmetric structure.

</details>

## High-energy astrophysics

### [A Crustal-Avalanche Mechanism for Repeating Fast Radio Bursts Lacking Earthquake-Like Productivity](https://arxiv.org/abs/2612.23264)
*Yoshiyuki Inoue, Shotaro Yamasaki, Takahiro Hatano* · `astro-ph.HE` · arXiv:2612.23264v1 · relevance 0.26

- **In one sentence**: Counts successor bursts from 17,025 FAST-observed repeating fast radio bursts and finds no energy dependence of productivity, which is better matched by a dissipative crustal avalanche (Olami-Feder-Christensen class) than by earthquake-like scaling forward-modeled through an energy conversion and detection threshold.
- **In plain words**: Repeating fast radio bursts are brief, intense flashes of radio waves from distant sources that come in clusters, somewhat like aftershocks after an earthquake. This paper asks whether bigger flashes set off more follow-up flashes, as bigger earthquakes do. Across the sample, the answer appears to be no: the number of follow-ups does not depend on burst energy, and a simple avalanche model of a stressed crust, with settings chosen without looking at the timing data, reproduces this.
- **Why it matters**: It tests whether a common physical picture from earthquake science can explain the timing of radio bursts from neutron stars or similar sources, which matters for what drives these bursts. The text does not establish the physical origin of the bursts, and the claim rests on one model class and one conversion assumption, so it should be read as a suggestive comparison rather than a settled identification.
- **Background needed**: - Fast radio bursts (FRBs): millisecond-scale radio flashes from far-away galaxies; repeating ones emit many bursts from the same source.
- Aftershock-like clustering: later bursts tend to follow earlier ones in time, as aftershocks follow earthquakes.
- Productivity exponent: how strongly a burst's energy affects how many successors it triggers; a value near zero means no dependence.
- Earthquake-like scaling (Omori/Gutenberg-Richter type laws): bigger quakes produce more aftershocks.
- Olami-Feder-Christensen (OFC) model: a simple computer model of a slowly loaded, energy-dissipating fault or crust that produces avalanches.
- FAST: the Five-hundred-meter Aperture Spherical radio Telescope in China, which recorded the bursts.
- Detection threshold: bursts below a certain brightness are not seen, which can distort counts.
- Sigma: a measure of statistical significance; larger means less likely to be chance. · level: research-level

<details><summary>Original abstract</summary>

Repeating fast radio bursts show aftershock-like timing, but whether larger bursts trigger more successors, as larger earthquakes do, is poorly constrained. Using 17,025 burst entries from four sources observed with FAST, we count successors beyond the sub-second scale of single bursts and find no energy dependence, with a productivity exponent $a_{\mathrm{eff}}=-0.030\pm0.030$. Earthquake-like sequences, forward modeled through a stochastic conversion of quake energy to radio energy and a detection threshold, lie 3.8 sigma - 4.8 sigma above this value, and stay above it over a wide family of conversions. A dissipative crustal avalanche of the Olami-Feder-Christensen class, seen through the same conversion and threshold with parameters fixed without timing data, predicts both $a_{\mathrm{eff}}=-0.027\pm0.035$ and the weak clustering of the bursts.

</details>

### [Impact of crust-core connection procedures on the tidal deformability of neutron stars](https://arxiv.org/abs/2602.11809)
*Junbo Pang, Hong Shen, Jinniu Hu* · `astro-ph.HE` · arXiv:2602.11809v1 · relevance 0.17

- **In one sentence**: This paper compares three ways of stitching together the crust and core parts of a neutron-star equation of state, and shows that the choice affects tidal deformability much more than mass-radius relations.
- **In plain words**: Neutron stars are extremely dense stellar remnants, and models of their interior use a equation of state (a rule linking pressure to density) that has a jump where the outer crust meets the inner core. This paper tests three ways of handling that jump and checks how each choice changes the star's size-mass relation and how easily it is squeezed by a companion's gravity. The authors report that the overall mass and radius are barely affected, but the tidal deformability, a measure of that squeezability, shifts by more than 20% for a typical 1.4 solar-mass star depending on the method.
- **Why it matters**: Tidal deformability is one of the quantities that gravitational-wave observations of merging neutron stars can constrain, so modelling choices that shift it by tens of percent matter when comparing theory with those measurements. The text does not show how large this effect is relative to current observational uncertainties, so its practical weight is not established here.
- **Background needed**: - Neutron star: the collapsed core of a massive star, roughly 1.4 times the Sun's mass packed into a city-sized sphere.
- Equation of state: the formula relating pressure to density inside the star; it determines mass, radius and related properties.
- Crust and core: the outer solid layer and the denser inner region; the equation of state is modelled differently in each, leaving a discontinuity at the boundary.
- Connection procedure: the rule used to join the two models at that boundary (direct jump, smooth crossover, or a segmented approach).
- Tidal deformability: how much a star is stretched out of shape by a neighbour's gravity; it is inferred from gravitational-wave signals of merging stars.
- Mass-radius relation: how a star's radius changes with its mass, a standard summary of its interior. · level: research-level

<details><summary>Original abstract</summary>

We study the impact of crust-core connection procedures on various neutron-star properties, especially on the tidal deformability. We consider three types of connection procedures to treat the discontinuity in a nonunified equation of state around the crust-core transition: (1) the direct connection procedure, (2) the crossover connection procedure, and (3) the segmented method. Our results indicate that the mass-radius relations of neutron stars are almost unaffected by the details of the connection procedure. However, the tidal deformabilities of neutron stars are sensitive to the crust-core connection procedures. The tidal deformability is closely related to gravitational-wave measurements. For a canonical 1.4$M_\odot$ neutron star, uncertainties in the tidal deformability $\Lambda_{1.4}$ from different connection procedures can exceed 20\%. We find that the direct connection procedure yields significantly larger uncertainties in the tidal deformability, while the segmented method and crossover connection procedure provide relatively stable results.

</details>

## Stars and the Sun

### [EWOCS-X: Interstellar extinction and photometric evidence of CO ice in the direction of the supermassive star cluster Westerlund 1](https://arxiv.org/abs/2612.23291)
*V. Cusimano, M. G. Guarcello, V. Almendros-Abad et al.* · `astro-ph.GA` · arXiv:2612.23291v1 · relevance 0.13

- **In one sentence**: JWST/NIRCam narrowband photometry of the Westerlund 1 supermassive cluster maps its line-of-sight extinction (A_V ≈ 10 mag for members, >20 mag in three regions) and reports photometric hints of CO ice absorption, including a possible cold molecular cloud of 5-11 solar masses.</one_liner>
<parameter name="plain">Astronomers studied a very massive, crowded group of young stars in our galaxy and asked how much dust lies between us and those stars. Using infrared images from the James Webb Space Telescope, they mapped how the dust thickens and thins across the field. In some dense patches they also found colour signs that frozen carbon monoxide is present, which hints at a cold cloud near the cluster.
- **Why it matters**: Dust in the galactic plane blocks and reddens starlight, so knowing it accurately is needed before the cluster's basic properties (age, mass, brightness) can be pinned down. The CO ice and cloud findings are photometric evidence only, so they suggest rather than prove a cold cloud near the cluster.
- **Background needed**: - Westerlund 1: a very dense, young star cluster in the Milky Way, one of the most studied of its type.
- Extinction (A_V): how much starlight is dimmed by dust, measured in magnitudes; 10 mag means roughly 10,000-fold dimming in visible light.
- Interstellar medium: the gas and dust between stars.
- Narrowband filters: very narrow slices of infrared wavelength used to spot specific absorption features.
- CO ice: frozen carbon monoxide on dust grains in cold clouds, which absorbs light at a specific infrared wavelength.
- Color-color diagram: plotting stars by two pairs of brightness differences to group them.
- Gaussian mixture models and the Bayesian information criterion: statistical tools for sorting stars into groups and choosing how many groups the data support.
- JWST/NIRCam and MIRI: infrared cameras on the James Webb Space Telescope.
- Solar mass: one unit of mass equal to the Sun's. · level: research-level

<details><summary>Original abstract</summary>

Westerlund 1 is one of the most studied supermassive star clusters in the Milky Way. Because of its location in the Galactic plane, it suffers from high and patchy extinction, which must be characterized to constrain its fundamental parameters. In this paper, the tenth of the Extended Westerlund 1 and 2 Open Clusters Survey (EWOCS) series, we present JWST/NIRCam narrowband observations of Westerlund 1 to characterize the 3D distribution of the interstellar medium along the line of sight. From the [F150W]-[F200W] color of the stellar content we derived an extinction map, and we used the [F444W]-[F466N] color to search for CO ice absorption. Applying Gaussian mixture models and the Bayesian information criterion to the [F277W]-[F444W] vs. [F150W]-[F200W] color-color diagram, we divided the sources into populations with similar $A_V$ and, from their spatial distributions, reconstructed the stratification of the interstellar medium along the line of sight. The medium appears highly inhomogeneous, with a west-to-east extinction gradient across the field. The extinction of Westerlund 1 is $A_V \simeq 10$ mag, with members spanning $A_V \simeq 9$-12 mag. We identify three regions with $A_V > 20$ mag that also show photometric evidence of CO ice absorption. One of them, covered by JWST/MIRI images, coincides with a dark cloud-like structure consistent with being located in the environment of the cluster. This suggests the presence of a cold molecular cloud with an estimated mass of 5-11 $M_\odot$, for which we find photometric evidence consistent with CO ice absorption in the environment of Westerlund 1.

</details>

### [SBM1 mode of the RPW/Solar Orbiter instrument as a pathfinder of solar wind irregularities in the interplanetary space](https://arxiv.org/abs/2612.24896)
*D. L. Chechotkin, O. V. Dudnik, O. V. Yakovlev* · `astro-ph.SR` · arXiv:2612.24896v1 · relevance 0.13

- **In one sentence**: The paper proposes using SBM1 trigger events recorded by the RPW instrument on Solar Orbiter as markers of compression regions and other irregularities in the solar wind, and reports examples where clusters of such events over up to four hours trace fine structure in large-scale solar wind parameter variations.
- **In plain words**: Solar wind is a constant stream of charged particles flowing outward from the Sun, and its sudden changes can disturb Earth's magnetic environment. This paper looks at whether a specific kind of instrument signal on the Solar Orbiter spacecraft, called SBM1 trigger events, can act as a flag that the spacecraft has entered a region where the solar wind is compressed. The authors show example cases where groups of these signals over a few hours appear to follow the finer details of larger changes in the wind.
- **Why it matters**: Compressed regions and irregularities in the solar wind are one source of space weather disturbances, so a simple in-flight marker for them could be useful for interpreting spacecraft data. The text does not say how widely the approach has been tested, so its general reliability is unclear from this summary alone.
- **Background needed**: - Solar wind: a continuous outflow of charged particles and magnetic field from the Sun.
- Compression region: a zone where the solar wind is squeezed, raising density, magnetic field and pressure; these can drive space weather at Earth.
- Solar Orbiter: a European-led spacecraft studying the Sun and inner solar wind.
- RPW (Radio and Plasma Waves): an instrument on Solar Orbiter that measures electric and magnetic waves and plasma signals.
- SBM1 trigger events: automatic detections by the RPW instrument's onboard burst-mode system; the text does not describe their exact physical cause.
- Space weather: disturbances in near-Earth space that can affect satellites, power grids and communications. · level: research-level

<details><summary>Original abstract</summary>

Discontinuities and irregularities in large-scale solar wind (SW) structures are one of the main sources of disturbances that are transferred from the Sun to the Earth's magnetosphere and cause various space weather phenomena. The paper analyzes the possibility of using SBM1 trigger events of the RPW instrument of the Solar Orbiter space mission as markers of the presence of compression regions and other irregularities in the SW streams. Using examples, it is shown that multiple SBM1 trigger events over an interval of up to four hours show the fine structure of large-scale variations in the SW parameters, and such trigger events can be used as a marker of the spacecraft location in the compression region.

</details>

## Chemical physics

### [A compact physical representation for learning the Kohn-Sham potential](https://arxiv.org/abs/2612.23659)
*Jialin Li, Zechen Tang, Yang Li et al.* · `cond-mat.mtrl-sci` · arXiv:2612.23659v1 · relevance 0.20

- **In one sentence**: The paper proposes a compact, physically motivated representation of the Kohn-Sham potential, based on the resolution-of-identity method, and integrates it with the DeepH deep-learning DFT Hamiltonian framework to predict electronic structure across a chemically diverse dataset.
- **In plain words**: Computing how electrons behave in materials with standard quantum calculations is slow, and machine-learning shortcuts often fail when moved to new kinds of materials. This paper reports a more compact way to describe the key electronic energy field inside a learned model, which the authors say cuts the stored data size by about a factor of 100 with little loss of accuracy. They combine this with an existing deep-learning framework (DeepH) and report accurate, transferable predictions across tens of thousands of structures containing more than 20 chemical elements.
- **Why it matters**: Faster, transferable electronic-structure models could speed up searches for new materials, which is why the work matters for AI-driven materials discovery. The text itself does not show how the method performs on tasks beyond the reported dataset, so its broader usefulness remains to be tested.
- **Background needed**: - Density functional theory (DFT): a standard quantum-mechanical method for estimating a material's electronic structure from its atoms' positions.
- Kohn-Sham potential: the effective energy landscape that electrons feel in DFT; learning it is one route to faster predictions.
- Hamiltonian: the matrix describing electron energies and interactions; predicting it lets other properties be derived.
- Resolution-of-identity (RI): a mathematical approximation that re-expresses electron interactions using a smaller set of basis functions.
- Density functional perturbation theory: an extension for how electronic structure responds to small atomic displacements.
- Mean absolute error (meV): the average size of prediction errors, here in millielectronvolts, a unit of energy.
- Transferability: whether a model trained on some materials works accurately on others it has not seen. · level: research-level

<details><summary>Original abstract</summary>

Developing universal materials models is central to AI-driven materials discovery, yet transferable learning of electronic structures across vast chemical and structural spaces remains a major challenge. Here we introduce a compact physical representation of the Kohn-Sham potential based on the resolution-of-identity (RI) method, reducing the data size by two orders of magnitude with negligible loss of accuracy. By integrating this representation with the deep-learning density functional theory Hamiltonian (DeepH) framework, we develop DeepH-RI and demonstrate highly accurate, efficient, and transferable electronic-structure learning for both density functional theory and density functional perturbation theory. Remarkably, DeepH-RI achieves state-of-the-art prediction accuracy on a chemically diverse dataset comprising tens of thousands of structures spanning more than 20 elements, yielding a Hamiltonian mean absolute error of only 0.18 meV. These results highlight the key role of physical representation design in advancing universal materials models.

</details>

### [Kohn-Sham Density Functional Theory on a Grid Is Ordinary Calculus: From Quadrature Weights to Nuclear Forces](https://arxiv.org/abs/2612.24821)
*Shadan Ghassemi Tabrizi* · `physics.chem-ph` · arXiv:2612.24821v1 · relevance 0.18

- **In one sentence**: A tutorial that derives Kohn-Sham density functional theory's matrices, equations and nuclear gradients by treating the grid-based computed energy as an ordinary finite-variable function, and discusses grid-induced errors in forces.
- **In plain words**: Electronic-structure software computes chemical energies by summing over a finite set of points in space, not by working with abstract mathematical functionals. This tutorial starts from what the program actually does and shows that, once the basis and grid are fixed, the energy is an ordinary function of a finite list of numbers. It then derives the key quantities (the potential, the matrix used in the equations, and the forces on nuclei) by taking ordinary derivatives of that energy.
- **Why it matters**: Many practitioners meet these methods through formal functional calculus, so a view grounded in what code really computes may clarify where numerical errors come from. The text notes that on a coarse grid, leaving out some grid-dependent terms can bring a computed force closer to the converged value, yet the result is then no longer the exact derivative of the computed energy; the authors suggest energy differences on one grid test the code and refinement tests the grid. Its broader significance beyond this framing is not established by the text.
- **Background needed**: - Density functional theory (DFT): a way to compute the electron distribution and energy of a molecule or solid from the electron density rather than the full wavefunction.
- Kohn-Sham equations: the self-consistent equations for fictitious non-interacting electrons that reproduce the true density.
- Exchange-correlation energy: the part of the energy that accounts for quantum exchange and correlation effects, approximated by a functional.
- Quadrature grid: a finite set of points in space, each with a weight, over which integrals are approximated by sums.
- Basis set: the set of mathematical functions used to build electron orbitals.
- Nuclear gradient (force): the derivative of energy with respect to atomic positions, used to move atoms in simulations.
- Stationarity: a condition where the energy does not change to first order under small changes in its variables, so its derivative is zero.
- Cusp: a sharp kink in a function's shape, which a smooth fit may approximate closely while not reproducing exactly. · level: research-level

<details><summary>Original abstract</summary>

Kohn-Sham density functional theory is taught in the language of functional calculus, but a program sums the exchange-correlation energy over grid points and builds matrices and nuclear gradients from derivatives of the energy density. This tutorial starts from the program. Once basis set and quadrature rule are fixed, the computed energy is an ordinary function of finitely many numbers. The partial derivative of the local exchange energy with respect to the density at a grid point, divided by the quadrature weight, is the exchange potential. Derivatives of the computed energy give the Kohn-Sham matrix without second derivatives of the density, the Kohn-Sham equations as stationarity conditions, and nuclear gradients that include the moving grid points and changing weights. On a coarse grid, omitting these terms can bring a gradient closer to the converged value, although it is no longer the derivative of the computed energy: differences of energies on one grid test the implementation, refining the grid tests the grid. A small neural network shows how stationarity simplifies parameter derivatives and how a close fit can hide a cusp.

</details>

## Materials science

### [Rethinking the amplified spontaneous emission threshold in semiconductor thin films](https://arxiv.org/abs/2612.24453)
*Georg Merklin, Enzo Jean-Woldemar, Isabelle Hantonne et al.* · `physics.optics` · arXiv:2612.24453v1 · relevance 0.11

- **In one sentence**: The paper argues that the amplified spontaneous emission (ASE) threshold commonly used to rank organic, perovskite and quantum-dot gain materials is a measurement-dependent pseudo-threshold, and proposes analytical conversions from it to an intrinsic waveguide transparency threshold, supported by experiments on organic semiconductors and numerical modeling.
- **In plain words**: Researchers developing materials for future lasers often measure a value called the amplified spontaneous emission threshold: the pump energy at which a film starts emitting light strongly along its length. This paper says that the number obtained this way depends on how the measurement is set up, so it can overstate the true threshold by more than tenfold. The authors use experiments on organic semiconductors and computer modeling to show what controls this value and offer simple formulas to convert a measured value into a more reliable one.
- **Why it matters**: Many laser-material comparisons rely on this single number, so a measurement artifact could mislead which materials look promising. The text reports that the measured value can exceed the true one by more than an order of magnitude, and that the pseudo-threshold depends mainly on stripe length times passive loss; the broader impact on the field is not assessed in the text.
- **Background needed**: - Amplified spontaneous emission (ASE): light emitted from a material that is amplified as it travels through it, without a laser cavity; it is a common first sign of lasing.
- Pump: the external light or energy used to excite the material.
- Stripe: a narrow band of the film that is illuminated, so light travels along its length.
- Waveguide loss: light escaping or being absorbed as it travels through the film; transparency is the point where gain just balances loss.
- Threshold: the minimum pump level needed to reach a given behaviour; here, a distinction between a measured pseudo-threshold and the intrinsic transparency threshold.
- Organic semiconductors, hybrid perovskites, colloidal quantum dots: classes of solution-processable light-emitting materials studied for lasers. · level: research-level

<details><summary>Original abstract</summary>

In the race towards electrically driven lasers based on organic semiconductors, hybrid perovskites, or colloidal quantum dots, the Amplified Spontaneous Emission (ASE) threshold is widely used to evaluate the lasing potential and guide material development. However, the lack of a rigorous physical definition limits its reliability as a quantitative figure of merit and may lead to erroneous measurements. Here we combine experiments on organic semiconductors with predictive numerical modeling to establish a framework for defining and determining ASE thresholds in optically pumped thin films excited by a narrow stripe. We show that the experimental ASE onset is a measurement-dependent pseudo-threshold rather than an intrinsic material property and can exceed the true value by more than one order of magnitude. While we identify waveguide transparency as the natural ASE threshold, pseudo-thresholds are governed by the product of stripe length and passive waveguide loss coefficient, while the stripe width only has a minor influence. The pump pulse duration affects transparency in a predictable manner. Finally, we show that measured thresholds can be converted into an intrinsic transparency threshold by simple analytical expressions, enabling ASE thresholds to become a robust metric for benchmarking emerging lasing materials.

</details>

### [Enhancement of exchange interactions and spin-driven polarization at iodine vacancies in monolayer NiI$_2$](https://arxiv.org/abs/2612.24955)
*Ali Ghojavand, Eric Bousquet, Cem Sevik et al.* · `cond-mat.mtrl-sci` · arXiv:2612.24955v1 · relevance 0.09

- **In one sentence**: First-principles and extended spin-Hamiltonian study showing that iodine vacancies in monolayer NiI2 enhance nearest-neighbour exchange (about fifteenfold), switch on Dzyaloshinskii–Moriya interactions, and increase the spin-induced polarization, with the net polarization rising 44% as vacancy concentration goes from 0.15% to 1.4%.
- **In plain words**: Some materials become electrically polarized because their magnetic spins are arranged in a particular pattern, but this effect is usually weak. This paper studies a single-layer nickel iodide crystal and finds that missing iodine atoms, which occur naturally, can strengthen this effect near each gap. The authors report that the vacancies change how neighbouring magnetic spins couple, and that the combined effect carries over to the bulk-scale polarization as more vacancies are added.
- **Why it matters**: The work suggests that a common crystal defect could be used as a tuning knob for magnetoelectric (magnetic-electric) behaviour in two-dimensional materials. It is a computational study, so the figures depend on the models and calculations used, and experimental confirmation would be needed before drawing practical conclusions.
- **Background needed**: - Multiferroic: a material that is both magnetically and electrically ordered.
- Type-II multiferroic: electric polarization is produced by a specific magnetic spin pattern, which gives strong coupling between magnetism and electricity but usually only weak polarization.
- Monolayer: a crystal only one atomic layer thick; two-dimensional (2D) material.
- Exchange interaction: the energy term that makes neighbouring spins align or anti-align; its strength sets magnetic ordering.
- Dzyaloshinskii–Moriya interaction: a spin coupling that tilts neighbouring spins relative to each other and can allow polarization; it is absent in the perfect crystal here.
- Vacancy: a missing atom in the crystal lattice.
- First-principles calculation: quantum-mechanical simulation of materials from basic physics, with no fitted experimental inputs.
- Spin Hamiltonian: a simplified energy model describing how spins interact on a lattice. · level: research-level

<details><summary>Original abstract</summary>

Type-II multiferroics, in which ferroelectricity is driven by spin order, offer intrinsically strong magnetoelectric coupling but suffer from a weak electric polarization. Using monolayer NiI$_2$ as a model system, we show that native iodine vacancies can overcome this limitation. Combining first-principles calculations with an extended spin Hamiltonian, we find that an iodine vacancy pulls Ni $e_g$ states into the band gap, boosting the neighboring exchange fifteenfold and switching on Dzyaloshinskii--Moriya interactions forbidden in the pristine lattice. This local reconstruction triples the spin-induced polarization at the vacancy. Remarkably, this atomic-scale amplification persists at the macroscopic scale, where raising the vacancy concentration from 0.15\% to 1.4\% enhances the net polarization by 44\%, establishing the vacancy density as a control parameter for engineering 2D multiferroics.

</details>

## Soft matter and polymers

### [Symmetry breaking and directed motion of vesicle-based modular microswimmers](https://arxiv.org/abs/2612.24461)
*Niklas Glatthorn, Selcan Karaz, Robin Bebon et al.* · `cond-mat.soft` · arXiv:2612.24461v1 · relevance 0.11

- **In one sentence**: A schematic model shows that a giant unilamellar vesicle paired with a passive microparticle under an electric field can self-propel, with the motion arising from non-reciprocal electrohydrodynamic flows and steric contact.
- **In plain words**: Researchers study tiny soft bubbles (cell-like vesicles) that, when joined to small particles in an electric field, can swim on their own. A recent experiment reported this self-assembled swimmer, but the physics behind its directed motion was not yet understood. This paper builds a simplified model and argues that the swimming comes from uneven fluid flows around the combined structure that push it in one direction.
- **Why it matters**: Self-propelling soft, cell-like machines are of interest for microrobotics, and the paper offers a theoretical explanation for a recent experimental result. The text does not show how far the framework extends beyond this schematic model, so its practical reach is uncertain.
- **Background needed**: - Giant unilamellar vesicle (GUV): a micron-scale bubble with a single thin fat-like membrane, often used as a model of a cell.
- Electrohydrodynamic flow: fluid motion induced when an electric field acts on charges in the liquid near surfaces.
- Microswimmer: a tiny object that moves through fluid by itself, here made by joining a vesicle and a particle.
- Non-reciprocal interaction: a force between two objects that is not equal and opposite, so the pair is pushed in a preferred direction.
- Steric interaction: a repulsion arising simply because two solid objects cannot overlap.
- Symmetry breaking: the moment a system's shape or flow loses a balanced symmetry, allowing net motion. · level: research-level

<details><summary>Original abstract</summary>

Giant unilamellar vesicles (GUVs) constitute a promising platform for microrobotic applications, yet achieving autonomous motility of these highly deformable compartments remains challenging. Recent experiments [Adv. Mater. 38, e12036 (2026)] demonstrate that under applied electric fields, GUVs and passive microparticles can self-assemble into self-propelling modular microswimmers. Nevertheless, the physical mechanisms driving this emergent directed motion remain theoretically elusive. Here, we study a schematic model combining planar electrohydrodynamic flows with direct steric interactions to model these GUV--microparticle assemblies. We demonstrate that self-propulsion can emerge through non-reciprocal hydrodynamic forces arising from asymmetric field-induced flows around the composite structure. Our results offer a framework for exploiting non-reciprocal interactions in soft active matter and informing the design of reconfigurable, cell-like microrobots.

</details>

### [Topology-Aware Neural Graph Operator (TANGO): Learning the topology-mechanics map of disordered polymer networks](https://arxiv.org/abs/2612.23253)
*Arman Moussavi, Ahmet Burak Yildirim, Sinan Keten* · `cond-mat.soft` · arXiv:2612.23253v1 · relevance 0.09

- **In one sentence**: TANGO is a graph neural operator that takes the undeformed connectivity of a disordered end-linked polymer network, conditioned on strain, and predicts its stress-strain response, with uncertainty estimates, trained on coarse-grained mechanical simulations.
- **In plain words**: Rubber-like polymer materials are built from long molecular chains joined at crosslinks in a messy, random pattern, and how that pattern behaves under stretching is hard to predict. This paper describes a machine-learning model, called TANGO, that learns from computer stretching simulations to read a network's starting layout and predict how it will respond to being pulled, including stiffening and eventual breaking. The authors report that it can screen 20,000 network layouts far faster than running the simulations, and that it can be run in reverse to find structures whose separately simulated responses match a target curve.
- **Why it matters**: Designing tougher or more tunable polymer networks currently requires expensive simulations, so a fast predictor that works directly from molecular topology could widen how many designs get explored. The text does not show how well the model generalizes beyond its training simulations, so its practical reach is still uncertain.
- **Background needed**: - Polymer network: many long chains linked at crosslink points, like a random molecular mesh.
- Topology: which points connect to which, not the exact geometry.
- Crosslinks and entanglements: permanent links and chains that loop around each other, both constrain stretching.
- Stress-strain curve: how much force resists a given stretch; shows stiffness, hardening and fracture.
- Coarse-grained simulation: a simplified molecular model that is cheaper to run than full atomistic detail.
- Graph neural network: a machine-learning model that operates on nodes and links, suited to network structures.
- Neural operator: a model that maps one function (here, a structure plus strain) to another (stress response).
- Inverse design: searching for a structure that produces a desired property. · level: research-level

<details><summary>Original abstract</summary>

The disordered molecular connectivity of crosslinks and entanglements governs polymer network mechanics, making their topology-to-constitutive-response relationship difficult to model and exploit for design. Molecular simulation can resolve this relationship but remains costly for design-scale exploration. Machine-learning models typically compress network structure into averaged variables or predict individual properties. We introduce TANGO, a topology-aware neural graph operator that learns from coarse-grained end-linked polymer mechanical deformation simulations to map an undeformed topology, conditioned on strain, to its stress response. TANGO captures elasticity, strain hardening, and fracture in a single forward pass with predictive uncertainty. Its learned representation organizes networks by constraint density and connectivity, revealing when structural novelty limits reliability. TANGO evaluates 20,000 topologies at over seven orders of magnitude lower cost than simulation. Most importantly, TANGO enables inverse design from mechanics to molecular structure, identifying networks whose independently simulated responses reproduce target curves.

</details>

## AI for chemistry and materials

### [Local path spectral learning for protein-ligand binding affinity prediction](https://arxiv.org/abs/2612.24693)
*Hongsong Feng, Jian Liu* · `q-bio.BM` · arXiv:2612.24693v1 · relevance 0.33

- **In one sentence**: The paper introduces persistent local path Laplacian (PLPL) descriptors, built from directed molecular graphs at multiple distance thresholds, and feeds them to machine learning models to predict protein-ligand binding affinity on six benchmark datasets.
- **In plain words**: Drug discovery often needs to know how tightly a small drug-like molecule (a ligand) will stick to a target protein. This paper proposes a new mathematical way to describe the contact between protein and ligand, by looking at local connection patterns across several distance cutoffs. The authors report that, when combined with machine learning, this description predicts binding strength with performance that is competitive with or better than existing methods on six public benchmark datasets.
- **Why it matters**: Better ways to represent molecular interactions could make computer-based screening for drug candidates somewhat more accurate, which matters because lab testing is slow and costly. The text reports benchmark comparisons only, so whether the gains hold in real drug projects is unknown.
- **Background needed**: - Protein-ligand binding affinity: how strongly a small molecule binds a protein, usually reported as a measured strength value; higher binding often suggests a more potent drug.
- Molecular graph: a molecule or complex treated as points (atoms) joined by lines (bonds or nearby contacts).
- Directed graph: connections that have a direction, so A-to-B may differ from B-to-A.
- Persistent topology / multiscale: analyzing structure at many distance cutoffs and tracking which features persist across scales.
- Laplacian spectrum: a set of numbers derived from a graph's connection matrix that summarizes its shape; used here as features.
- Benchmark datasets: standard public collections (such as PDBbind and CSAR) used to compare prediction methods fairly. · level: research-level
- Matched keywords: molecular, drug discovery, protein

<details><summary>Original abstract</summary>

Developing informative molecular representations of protein--ligand interactions is essential for accurate binding affinity prediction and remains a challenging problem in structure-based drug discovery. In this work, we develop a mathematical framework, termed the persistent local path Laplacian (PLPL), that constructs local path complexes from directed molecular graphs across multiple distance thresholds, allowing localized and directional structural relationships to be characterized through spectral information. The resulting multiscale descriptors encode structural and chemical characteristics of protein--ligand interactions and are integrated with machine learning algorithms for binding affinity prediction. We systematically evaluate PLPL on six benchmark datasets, including PDBbind-v2007, PDBbind-v2013, PDBbind-v2016, LBA30, LBA60, and CSAR-NRC-HiQ, where it achieves strong predictive performance that is competitive with or superior to existing approaches, demonstrating the effectiveness of local path spectral representations for protein--ligand binding affinity prediction and highlighting their potential for broader applications in structure-based molecular learning.

</details>

### [FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces](https://arxiv.org/abs/2612.23832)
*Taiping Hu, Runze Liu, Li Fu et al.* · `cond-mat.mtrl-sci` · arXiv:2612.23832v1 · relevance 0.26

- **In one sentence**: FACTO-ACKS2 couples a local equivariant machine-learning interatomic potential with a self-consistent, charge-density-informed electrostatic module (core-valence ACKS2) to simulate reactive lithium-battery electrode–electrolyte interfaces, trained on reciprocal-space charge densities, energies and forces.
- **In plain words**: Batteries work through charged atoms moving across the boundary between an electrode and a liquid electrolyte, and that boundary is hard to simulate on a computer with both accuracy and speed. This paper presents a machine-learning model meant to stand in for expensive quantum calculations at such interfaces, one that tracks how electric charge is distributed rather than assigning fixed charges to atoms. The authors report that it stays accurate across the chemistry they tested and also handles some solvent and additive molecules it never saw in training.
- **Why it matters**: Better simulations of the solid-electrolyte interface could help researchers understand the layers that form in lithium-ion batteries and how electrolyte additives affect them. The text reports accuracy within the studied formulations and generalization to unseen molecules, but says nothing about experimental validation, so its practical reach beyond these simulations is uncertain.
- **Background needed**: - Interatomic potential: a fast mathematical model that predicts the energy and forces on atoms, replacing slow quantum-mechanical calculations.
- Machine-learning interatomic potential (MLIP): such a model learned from reference quantum calculations.
- Solid-electrolyte interphase (SEI): the thin reaction layer that forms where a battery electrode meets its electrolyte; it controls battery life and safety.
- Electrostatics and charge: long-range forces between charged atoms; charge can shift between atoms during reactions.
- Density functional theory (DFT) and Kohn-Sham: standard quantum-chemistry methods that compute electron density and energy; ACKS2 is an approximation to them.
- Equivariance: a model property that keeps predictions consistent when a molecule is rotated.
- Reciprocal-space charge density: the electron density expressed in Fourier (wave) terms, used here as a training target. · level: research-level
- Matched keywords: interatomic potential

<details><summary>Original abstract</summary>

Machine learning interatomic potentials (MLIPs) have substantially advanced atomistic simulations of bulk materials, yet their application to lithium-ion battery solid-electrolyte interfaces (SEIs) remains challenging. Electrochemical reactions involve charge transfer, interfacial polarization, and variable ionic charge states, thus demanding an explicitly long-range electrostatic interaction formulation, whereas existing electrostatic MLIPs rely either on arbitrary partial-charge partitioning or on latent charges without self-consistent charge equilibration. Here we introduce FACTO-ACKS2, a charge-density-informed framework that couples a local equivariant FACTO model with our proposed core-valence Atom-Condensed Kohn-Sham DFT Approximated to Second Order (ACKS2) nonlocal self-consistent electrostatic module. The framework is trained end-to-end against smeared reciprocal-space charge densities together with total energies and atomic forces, without requiring partition-derived atomic charge labels. We further construct a dataset containing more than 124 thousand interfacial configurations for metallic Li, lithiated graphite, and lithiated silicon anodes, paired with electrolyte formulations covering 3 common lithium salts, 20 primary electrolyte solvents, and 20 additives. Extensive evaluations demonstrate that FACTO-ACKS2 not only achieves high accuracy within explored formulation spaces, but also generalizes robustly across long-timescale reactive trajectories, large-size interfacial systems, and even solvent and additive molecules unseen in our training set. Overall, by integrating reciprocal-space charge density, energy, and force supervision, FACTO-ACKS2 enables predictive, first-principles-accurate simulations of complex electrochemical interfaces while maintaining explicit electronic fidelity.

</details>

## Biochemistry

### [Chain Length-Dependent Atypical Kinetics in the CYP4F-Catalyzed ω-Oxidation of Benzalkonium Chlorides](https://www.biorxiv.org/content/10.64898/2026.12.12.773620v1)
*Zhu, L.; Seguin, R. P.; Lang, D. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.12.773620 v1 · relevance 0.07

- **In one sentence**: In vitro study of how the body's liver enzymes CYP4F2 and CYP4F11 metabolize C12, C14 and C16 benzalkonium chlorides, showing atypical substrate-inhibition-like kinetics that human serum albumin relieves and that BACs appear to inhibit CYP1A2 and CYP3A4 non-competitively.
- **In plain words**: Benzalkonium chlorides are common disinfectant ingredients that people are routinely exposed to. This study looked at how liver enzymes break them down, using human liver preparations and purified enzymes. The researchers found that at high concentrations the breakdown slowed in an unusual way, that adding a blood protein (albumin) restored normal behavior, and that the two enzymes handle shorter and longer versions of the chemical differently.
- **Why it matters**: Knowing how fast the body clears these widely used disinfectants depends on getting their enzyme kinetics right, and the text suggests that ignoring blood protein binding could lead to poor predictions. The paper also reports that the compounds may interfere with other drug-metabolizing enzymes, though the authors say the mechanism is not yet resolved, so its wider significance remains to be tested.
- **Background needed**: - Benzalkonium chlorides (BACs): quaternary ammonium disinfectants found in many consumer and healthcare products.
- Cytochrome P450 (CYP) enzymes: liver proteins that chemically modify foreign compounds, making them easier to clear from the body.
- Hydroxylation (ω and ω-1): adding an oxygen-containing group to the end or near-end of a carbon chain.
- Microsomes and recombinant enzymes: lab preparations of liver membranes and single purified enzymes used to study metabolism.
- Michaelis-Menten kinetics: the standard model where reaction speed rises with substrate and levels off; substrate inhibition is when speed drops at high substrate levels.
- Non-competitive inhibition: an inhibitor slows an enzyme by binding somewhere other than its active site.
- Human serum albumin (HSA): the most abundant blood protein, which can bind small molecules and change their availability to enzymes.
- Intrinsic clearance: a measure of how efficiently an enzyme removes a compound, in the absence of other body processes. · level: research-level

<details><summary>Original abstract</summary>

Benzalkonium chlorides (BACs) are widely used antimicrobials with everyday human exposure. While it is established that BACs are cleared by cytochrome P450 (CYP)-mediated {omega}-/({omega}-1)-hydroxylation, the kinetics of their metabolism by CYPs remain poorly characterized. This study investigated the metabolism of C12, C14, and C16 alkyl chain-length BACs utilizing human liver microsomes (HLM) and recombinant CYP (rCYP) enzymes rCYP4F2 and rCYP4F11, in the presence and absence of human serum albumin (HSA). We demonstrate that BACs exhibit decreased reaction velocity at high substrate concentrations in both HLM and rCYP systems that mimic atypical substrate inhibition kinetics yet appear kinetically distinct. Interestingly, adding HSA to the incubations mitigated this inhibition and restored classical Michaelis-Menten kinetics. We found that rCYP4F11 is the higher-efficiency enzyme for metabolizing shorter-chain BACs, whereas rCYP4F2 plays a more important role in metabolizing longer-chain BACs. While rCYP4F11 exhibited higher in vitro intrinsic clearance for all three BACs, physiological protein abundance suggests that CYP4F2 and CYP4F11 isoforms cooperatively metabolize the longer-chain substrates (C14, C16). Finally, we explored the mechanism by which BACs produce kinetic plots that resemble, yet are distinct from, substrate inhibition kinetics. We demonstrate that BACs inhibit non-BAC-metabolizing CYP1A2 and 3A4 through a non-competitive mechanism. Such non-competitive inhibition could explain apparent substrate inhibition kinetics and may reflect a broader ability of BACs to interfere with CYP catalysis, although the mechanism remains to be elucidated. Together, these findings reveal a complex, non-classical inhibitory mechanism and highlight the importance of physiological protein in predicting BAC clearance.

</details>

### [Structural basis of R-loop mediated cGAS-STING immune surveillance](https://www.biorxiv.org/content/10.64898/2026.12.12.773604v1)
*Liu, X.; Joseph, J.-A.; Furney, A. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.12.773604 v1 · relevance 0.07

- **In one sentence**: Structural study of how the innate immune sensor cGAS recognizes DNA-RNA hybrids (R-loop products) through four binding sites, several overlapping the dsDNA interface, and how this differs from dsDNA-triggered activation.
- **In plain words**: The immune system uses a sensor protein, cGAS, that alerts the cell when it finds DNA in the wrong place, which can signal trouble such as infection or damage. This paper looks at a specific trigger: hybrid molecules made of one DNA strand paired with one RNA strand, which can build up when the cell's genetic material is mishandled. The authors determined the three-dimensional structure of cGAS bound to such a hybrid and tested mutations at the binding sites.
- **Why it matters**: The text reports that cGAS can be switched on by these hybrids and that some structure-guided changes abolished activation by hybrids in test tubes and in cells while leaving the dsDNA response separable. This may matter for understanding immune responses linked to R-loops and tumors, but the text alone does not establish clinical relevance.
- **Background needed**: - cGAS (cyclic GMP-AMP synthase) is an immune sensor that binds nucleic acids and makes a signaling molecule that activates STING, leading to an inflammatory response.
- dsDNA is normal double-stranded DNA; a DNA-RNA hybrid has one DNA strand and one RNA strand paired together.
- R-loops are three-stranded structures where RNA pairs with DNA, which can form during gene activity; when they are dysregulated, hybrids can accumulate.
- A-form and B-form are different helical shapes of double-stranded nucleic acid; DNA-RNA hybrids typically adopt the A-form, while ordinary DNA is B-form.
- Structural biology uses methods such as X-ray or cryo-EM to determine the 3D shape of proteins bound to molecules; "in vitro" means test tube, "in cellulo" means in cells. · level: research-level

<details><summary>Original abstract</summary>

The cGAS-STING-dependent immune response is activated by dsDNA or DNA-RNA hybrids, with the latter produced by R-loop dysregulation. To understand how heteroduplexes stimulate cGAS, we determined its structure bound to a DNA-RNA hybrid revealing that four distinct sites on cGAS engage hybrids for activation. Three of these sites overlap with the dsDNA-binding interface but are non-identical, with residues contacting either dsDNA or heteroduplexes or both. The fourth site is uniquely required for DNA-RNA hybrid sensing with tumor-associated mutations reducing cGAS stimulation, thus increased multivalent interactions expands cGAS specificity. cGAS binds the heteroduplex in the A-form geometry with a distinct trajectory relative to B-form dsDNA to avoid steric exclusion. DNA-RNA hybrid recognition induces conformational changes in cGAS enzymatic core distinct from those triggered by dsDNA binding, driving different stimulatory inputs. Structure-guided substitutions selectively abolished cGAS activation by DNA-RNA hybrids in vitro and in cellulo. Such separation between cGAS dual functionality highlights a strategy broadly applicable to promiscuous nucleic acid binders.

</details>

## Pharmacology and drug discovery

### [Intratumoral microdialysis sampling of abemaciclib in young adults with high-grade glioma](https://www.biorxiv.org/content/10.64898/2026.12.12.773561v1)
*Fagan, M.; Derise, J.; Heiss, J. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.12.773561 v1 · relevance 0.04

- **In one sentence**: A small first-in-human study measuring intratumoral abemaciclib concentrations, via microdialysis and tissue sampling, in four young adults with progressive high-grade gliomas, including two with midline tumors.
- **In plain words**: Brain tumors are hard to treat partly because many drugs do not reach them well. In this study, four young adults with progressive gliomas took the cancer drug abemaciclib for about four and a half days before surgery, and doctors measured how much of the drug got into the tumor and surrounding tissue. The drug did reach the tumors, in both the outer (cortical) and midline regions of the brain.
- **Why it matters**: Measuring drug levels directly inside a tumor is rarely done and may help explain why treatments work or fail, which the authors suggest matters for diffuse midline glioma. The study is very small (four patients) and reports no clinical outcome beyond safety and a few maintenance cycles, so it shows feasibility rather than effectiveness.
- **Background needed**: - Gliomas are tumors arising from supportive brain cells; "high-grade" means more aggressive.
- Diffuse midline glioma is a rare, aggressive childhood-type tumor near the center of the brain, and it is hard to treat.
- Abemaciclib is an approved drug that blocks CDK4/6, enzymes that drive cell division.
- Microdialysis is a thin probe placed in tissue that collects small molecules from the fluid around cells, so drug levels can be sampled.
- "Unbound" means drug not stuck to proteins, which is the fraction that can act on cells; Kp,uu compares unbound levels in the brain with those in blood.
- LC-MS/MS is a laboratory method for measuring tiny amounts of a substance.
- Temozolomide is a standard chemotherapy pill used for brain tumors. · level: research-level

<details><summary>Original abstract</summary>

Background. Abemaciclib is an FDA-approved cyclin-dependent kinase 4/6 inhibitor that impairs tumor growth, including malignant gliomas. The aim of this study was to evaluate tumor abemaciclib concentrations in adult-type diffuse gliomas and pediatric-type diffuse high-grade gliomas and link these findings to opportunities of future use. Methods. Patients with progressive gliomas, including diffuse midline glioma (DMGs) were deemed eligible for participation. After 4.5 days of abemaciclib, patients underwent surgical resection or biopsy then microdialysis catheter placement. Abemaciclib levels in plasma, brain tissue and dialysate were measured by LC-MS/MS. Findings of intratumoral abemaciclib concentrations >10 nM warranted abemaciclib (daily) restart with temozolomide (daily x 5 days) in 28-day cycles. Results. Between October 2022 and January 2026, four patients, mean age 27 years (range 22-35), were enrolled in the study; including two with disease involving the midline. Grade 3 lymphopenia and anemia were noted. No patients experienced drug or surgery attributed > grade 3 adverse events. The brain tissue total and unbound concentrations ranged between 286.0-3387.8 and 10.6-38.3 nM, respectively; with a unbound drug brain-to-plasma partition ratio (Kp,uu) range of 1.17-4.96. We also found that brain dialysate AUCs ranged from 347.29-866.0 hr*nM, resulting in Kp,uu ranges of 0.25-1.61. Three participants met criteria for maintenance abemaciclib/temozolomide. The average duration of maintenance therapy was 5 cycles (range 3-7 cycles). Conclusion. Intratumoral microdialysis sampling of gliomas was safe and feasible. Abemaciclib penetrated both cortical and midline regions. Future diffuse midline glioma studies would benefit from intratumoral pharmacology sampling, to better understand treatment disease response.

</details>

## Computational and systems biology

### [Evidential Graph Neural Networks for Explainable and Uncertainty-Aware Thermostability Prediction](https://www.biorxiv.org/content/10.64898/2026.12.09.771351v1)
*Sjoeberg, D.; Koenekoop, L.; Aqvist, J. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.09.771351 v1 · relevance 0.09

- **In one sentence**: GUESSER is an evidential graph neural network that predicts how single and double mutations change protein thermostability, reports per-prediction uncertainty, and attributes both predictions and uncertainty to physicochemical descriptors of local structure.
- **In plain words**: The paper addresses how to predict whether changing one or two amino acids in a protein makes it more or less heat-stable, which matters for designing enzymes and interpreting disease-linked variants. The authors built a model that gives both a stability estimate and a measure of how confident it is, and that explains which physical forces drive the estimate. According to the text, its accuracy approaches that of recent predictors that use large pretrained models, and its confidence scores help flag predictions likely to be wrong.
- **Why it matters**: Many stability predictors give a number without saying how reliable it is or why, so a model that flags its own weak spots and points to physical causes could be useful for protein engineers choosing which variants to test. The text does not show practical use in experiments, so its value in real design work remains to be tested.
- **Background needed**: - Protein thermostability: how resistant a protein is to unfolding under heat; mutations can raise or lower it.
- Single vs. double mutants: variants with one or two amino acid substitutions; double mutations can interact (epistasis), where the combined effect differs from the sum of the parts.
- Graph neural network: a model that treats a protein's structure as a network of residues linked by spatial contacts.
- Evidential learning: a method where the model outputs a distribution over its own uncertainty, not just a single value.
- Pretrained embeddings: numerical representations learned from large datasets of protein sequences, used as model inputs.
- Attribution: methods that estimate how much each input feature contributed to a prediction.
- MegaScale: a large public dataset of measured protein stability changes used as a benchmark. · level: research-level

<details><summary>Original abstract</summary>

Predicting how mutations change protein stability is central to protein engineering and variant interpretation. Recent deep-learning predictors achieve high accuracy using pretrained embeddings, yet most neither quantify confidence nor explain which physical interactions drive predictions. We present GUESSER, an evidential graph neural network predicting stability changes and uncertainty for single and double mutations from explicit physicochemical and energetic descriptors of local protein structure. Across benchmarks, GUESSER approaches pretrained single-mutant predictors while matching double-mutant accuracy on MegaScale and capturing close-contact epistasis. For single mutations, uncertainty ranks errors, cuts false positives when selecting neutral or stabilizing variants, and maps error-prone positions onto 3D structure; across single and double mutations, protein-averaged uncertainty flags poorly ranked targets. Attributing both predictions and uncertainty reveals burial-dependent rules for hydrophobicity, cavity formation, and charge burial, with lower confidence where these rules are less decisive. Predictive confidence and physical attribution make stability predictions and their limits interpretable.

</details>

### [Interpretable determinants of protein thermostability in protein design and foundation models](https://www.biorxiv.org/content/10.64898/2026.12.11.773404v1)
*Hameedi, M. A.; Martinez, Z. A.; Schaus, L. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.11.773404 v1 · relevance 0.09

- **In one sentence**: Sparse autoencoders applied to latent representations from protein design and foundation models recover known thermostability determinants, and an assembled dictionary of these features competes with supervised models at flagging stabilizing residues.
- **In plain words**: Proteins that keep their shape at high temperatures are useful in medicine and industry, but the features that make them heat-stable are tangled up inside large AI models. This paper uses a tool called a sparse autoencoder to pull apart the internal signals of these models into separate pieces. The authors report that some of these pieces match well-known reasons proteins stay stable when hot, and that a set of them can pick out stabilizing amino acids about as well as trained supervised models.
- **Why it matters**: It offers a way to read what protein AI models have learned, rather than treating them as black boxes, which could help explain or guide protein design. The text is a short abstract, so the strength of the comparison with other models and how broadly it generalizes cannot be judged from it alone.
- **Background needed**: - Thermostability: how well a protein resists unfolding at high temperature.
- Thermophilic adaptation: changes in proteins that let organisms living in hot environments function.
- Latent representation: the internal numerical description a neural network builds for each protein.
- Sparse autoencoder: a small network that re-expresses a model's internal signals as a larger set of mostly-off features, so each feature ideally corresponds to one concept.
- Foundation model: a large model trained on huge datasets (here, protein sequences or structures) that can be reused for many tasks.
- Supervised learning: training a model on labeled examples, used here as the benchmark.
- Stabilizing residue: an amino acid position whose presence helps keep the protein folded. · level: research-level

<details><summary>Original abstract</summary>

Protein thermostability is determined by favourable and unfavourable structural and sequence interactions. Protein machine-learning models have demonstrably learned these thermostabilizing interactions, as they can generate stable proteins. Such interactions may be superimposed with other, unrelated protein concepts within the latent representations of these models and are hard to directly interpret. In this work, we show that protein design and foundation model latent representations are predictive of thermophilic adaptation. Sparse Autoencoders trained on these latent representations discover interpretable, established thermostability determinants. A dictionary assembled from these thermostability determinants is competitive with state-of-the-art supervised learning models at identifying stabilizing residues within protein structures and sequences. This represents a novel method for identifying known thermostability determinants within proteins.

</details>

## Neuroscience

### [Substantia nigra dopamine reshapes inhibition in the amygdala to allow fear extinction plasticity and learning](https://www.biorxiv.org/content/10.64898/2026.12.14.773828v1)
*Patel, S. D.; Rafiei, N.; Wang, R. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.14.773828 v1 · relevance 0.09

- **In one sentence**: In rats, substantia nigra dopamine acting via D1 receptors reduces local GABAergic inhibition in the ITCav amygdala cluster, and blocking this nigral input during shock omission impairs extinction-associated potentiation at BLA-ITCav synapses, extinction learning and recall.
- **In plain words**: Fear extinction is the process by which an animal learns that a once-dangerous cue no longer predicts harm, and this paper asks how the brain's dopamine system helps make that learning stick. The authors traced a pathway from the substantia nigra, a midbrain dopamine center, to a small group of inhibitory cells in the amygdala, the brain's fear hub. They found that dopamine loosens the local braking signals in that region, and that silencing this pathway during the moments when shock is withheld weakened both the synaptic strengthening and the later memory of extinction.
- **Why it matters**: It points to a specific circuit mechanism, dopamine-driven disinhibition, that could help explain how extinction-based therapies for anxiety and trauma work. The paper also reports that MDMA increased dopamine signals in this region, which may relate to its reported effects on extinction, though that link is suggested rather than tested in depth in the summary provided.
- **Background needed**: - Fear extinction: repeated presentation of a cue without the shock it once predicted, leading to reduced fear over time; a model for exposure-based therapy.
- Amygdala: brain region central to fear learning; the basolateral amygdala (BLA) and the intercalated cell clusters (ITC) regulate its output.
- Substantia nigra: midbrain region that releases dopamine, a signaling chemical linked to motivation and learning.
- D1 receptors: dopamine receptors on cells that change how those cells respond.
- GABAergic inhibition: signaling by GABA, the brain's main calming or braking chemical; reducing it is called disinhibition.
- Synaptic potentiation: a lasting strengthening of connections between neurons, thought to underlie memory.
- Optogenetics: using light to switch specific neurons on or off in experimental animals.
- MDMA: a drug that increases dopamine and other signals and has been studied for enhancing therapy. · level: research-level

<details><summary>Original abstract</summary>

Fear extinction updates threat memories, but how dopamine enables this process remains unclear. Here we identify a substantia nigra-amygdala pathway that supports extinction learning in rats. Combining synaptic physiology, pharmacology, optogenetics and dopamine imaging, we show that endogenous dopamine acts through D1 receptors to reshape the local environment synaptic environment. Dopamine reduces the amplitude and duration of local GABAergic inhibition in the anteroventral intercalated cell cluster (ITCav), without directly hyperpolarizing neurons, potentially creating a permissive environment for synaptic strengthening. Inhibiting nigral terminals during shock omission prevented extinction-associated potentiation of basolateral amygdala-ITCav synapses and impaired extinction learning and subsequent recall. MDMA increased the magnitude and duration of nigral dopamine signals in the ITCav, suggesting a potential substrate for its extinction-enhancing effects. These findings establish nigral input as a regulator of extinction-related amygdala plasticity and support a model in which dopamine-mediated disinhibition enables the updating of threat memories.

</details>

### [Cognitive engagement and psychological well-being predict cognitive functioning across the lifespan: quantifying shared variance with multimodal MRI and age](https://www.biorxiv.org/content/10.64898/2026.12.10.773086v1)
*Konopkina, K.; Pat, N.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.10.773086 v1 · relevance 0.07

- **In one sentence**: In 444 adults aged 21 to 96 in the Dallas Lifespan Brain Study, cognitive engagement and psychological well-being together predicted cognitive functioning (r = .50), mostly through stable between-person differences, and multimodal MRI captured most of that shared variance, largely overlapping with age.
- **In plain words**: Researchers asked whether how mentally active people are and how well they feel psychologically relate to how well their thinking abilities work across adulthood. Using repeated measurements from 444 adults aged 21 to 96, they found these measures together explained about 21% of the differences in cognition, with mental engagement being the stronger of the two. Most of this link reflected stable differences between people rather than changes within the same person over time, and brain MRI scans captured most of the shared part, which was largely tied to age.
- **Why it matters**: It separates how much of the link between lifestyle-type factors and thinking ability is stable between people versus changes within a person, and how much it overlaps with brain imaging and age. That may help clarify which engagement and well-being factors are worth studying further for healthy aging, though the text alone does not establish causal effects.
- **Background needed**: - Cognitive functioning: measured abilities such as memory, attention and reasoning.
- Cognitive engagement: how often people take part in mentally demanding activities (e.g., seeking novel information, need for cognition).
- Psychological well-being: aspects such as personal growth and sense of purpose.
- Longitudinal data: the same people measured repeatedly over time.
- Between-person vs within-person effects: whether differences come from people being different from each other, or from one person changing over time.
- Multimodal MRI: brain scans combining several imaging types (e.g., structure and connectivity).
- Commonality analysis: a statistical method that splits explained variance into unique and shared parts across predictors.
- r and variance explained: r is a correlation (0 to 1); squaring it gives the share of variance explained (r = .50 gives about 25% for a single measure; the paper reports about 21% for the combined measures). · level: research-level

<details><summary>Original abstract</summary>

Maintaining cognitive health across adulthood has been linked to cognitive engagement and psychological well-being, yet their relative and combined contributions remain unclear. Using longitudinal data from 444 adults aged 21-96 years in the Dallas Lifespan Brain Study, we examined how well these measures predicted cognitive functioning, whether associations reflected between-person or within-person differences, and how much associated cognitive variance overlapped with multimodal MRI prediction. Combined measures predicted cognition moderately well (r = .50), explaining approximately 21% of cognitive variance. Cognitive engagement was a stronger predictor than psychological well-being alone (r = .48 vs .32), with perceived busyness, need for cognition, personal growth, and novel information-processing activities showing the strongest individual associations with cognition. Prediction primarily reflected stable differences between individuals (27.8%) rather than within-person change (3.6%). Commonality analyses showed that multimodal MRI captured 87.8% of the cognitive variance associated with the combined prediction, most of which was shared with age.

</details>

## Genetics and genomics

### [Decoding B-Cell Malignancy Susceptibility Through Integrative 3D Epigenomics](https://www.biorxiv.org/content/10.64898/2026.12.12.773537v1)
*Lopez-Marti, P.; Robert-Finestra, T.; Medvedeva, G. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.12.773537 v1 · relevance 0.10

- **In one sentence**: The paper combines a 3D gene-regulation map of human B-cell development with genome-wide association studies of seven B-cell cancers, using a new method (epiCOGS) to fine-map risk variants and prioritize target genes.
- **In plain words**: Inherited risk for blood cancers that start in B cells, a type of immune cell, mostly sits in non-coding stretches of DNA, the parts that switch genes on and off rather than encoding proteins. The authors combined a map of how DNA folds and which regions are active during B-cell development with population studies of seven such cancers, to pin down likely causal variants and the genes they affect. They report that their method found about 1.4 times more high-confidence candidate variants than standard fine-mapping and prioritized 840 protein-coding genes, 89 of which are potential drug targets.
- **Why it matters**: Most inherited cancer risk lies in regions that do not code for proteins, so identifying which genes these variants actually control is a key step toward understanding disease and possible treatments. The text also reports that the chosen variants were functionally validated and that the approach pointed to new candidate genes for pediatric B-cell acute lymphoblastic leukemia (ETS2, PSMG1, HMGN1); how far these findings translate clinically is not established by the text.
- **Background needed**: - B-cell malignancies: cancers of B lymphocytes, a type of white blood cell (e.g., leukemias and lymphomas).
- Genome-wide association study (GWAS): a scan of many people's genomes to find DNA variants statistically linked to a disease.
- Fine-mapping: narrowing a GWAS signal down to the specific variant most likely to be causal.
- Enhancer: a non-coding DNA region that boosts the activity of a nearby or distant gene.
- 3D epigenomics: how DNA folds in the nucleus to bring enhancers into contact with genes, and how chemical marks on DNA and chromatin control activity.
- Variant-to-gene distance: how far a risk variant sits from the gene it regulates; here the average was 187 kb, showing that the nearest gene is often not the target.
- Druggable gene: a gene whose protein product could plausibly be targeted by a drug. · level: research-level

<details><summary>Original abstract</summary>

Inherited risk for B-cell malignancies (BCM) maps largely to noncoding regions, yet causal variants, target genes and developmental contexts remain poorly understood. Here, we integrated a gene-regulatory roadmap of human B-cell differentiation with genome-wide association studies of seven BCM using epiCOGS, a framework we developed for functional fine-mapping and gene prioritization. Compared with standard fine-mapping, our approach identified 1.4-fold more high-confidence candidate variants, refined credible sets, and prioritized novel variants that were subsequently functionally validated. Candidate causal variants were highly enriched in active enhancers at the normal cellular counterparts, but also showed unexpected enrichment at earlier B-cell differentiation stages. We prioritized 840 protein-coding genes, including 89 druggable ones, with a mean variant-to-gene distance of 187 kb, revealing challenges of proximity-based assignment. Across BCM, independent candidate causal variants and regulatory mechanisms converged on shared target genes, uncovering cross-disease convergence beyond variant-level pleiotropy. Finally, intronic variants at the ERG locus implicated ETS2, PSMG1, and HMGN1 as new candidate pediatric B-ALL susceptibility genes. Together, these findings illuminate the complex genetic architecture underlying BCM susceptibility and provide a foundation for its clinical translation.

</details>

### [Transposable elements alter the variability rather than the mean of adjacent gene expression in Drosophila](https://www.biorxiv.org/content/10.64898/2026.12.11.773359v1)
*Guo, R.; Shukla, H. G.; Lee, G. Y.* · `genomics` · bioRxiv doi:10.64898/2026.12.11.773359 v1 · relevance 0.10

- **In one sentence**: Using single-nucleus transcriptomes from adult Drosophila tissues (Fly Cell Atlas), the authors report that genes near transposable elements show higher cell-to-cell expression noise without lower mean expression, with stronger effects for RNA-based TEs and younger TE insertions.
- **In plain words**: Mobile pieces of DNA called transposable elements, which can copy themselves around a genome, are usually silenced by chemical tags that switch genes off. These tags often spread into neighboring genes, but past studies found those neighbors' average activity is not reliably lower, so the cost to the organism was unclear. This paper compared fruit fly cells and found that genes near these elements vary more from cell to cell, even though their average level stays about the same.
- **Why it matters**: It proposes that the hidden cost of TE silencing is unstable gene activity rather than lower activity, a possible explanation for fitness effects that averages miss. The text supports this only as a correlation from one organism's data, and it does not show the mechanism directly.
- **Background needed**: - Transposable elements (TEs): DNA segments that can move or copy themselves within a genome.
- Epigenetic silencing: heritable chemical marks on DNA or its packaging proteins that keep genes or TEs switched off without changing the DNA sequence.
- Spreading: repressive marks placed on a TE can extend into nearby genes.
- Gene expression: how much a gene is turned into RNA, a proxy for its activity.
- Expression noise: variation in a gene's activity from cell to cell within the same tissue, distinct from the average level.
- Single-nucleus transcriptomics: measuring RNA from individual cell nuclei to see per-cell gene activity.
- Selection: evolutionary pressure that favors or removes variants that affect fitness. · level: research-level

<details><summary>Original abstract</summary>

Transposable elements (TEs) are widespread genomic parasites whose activity is commonly suppressed by host-directed enrichment of repressive epigenetic marks. While this epigenetic silencing prevents TE replication, repressive marks at silenced TEs frequently spread into adjacent sequences, impairing host fitness across diverse organisms. Intriguingly, studies have found no consistent reduction in the expression level of genes near silenced TEs, raising the question of where the fitness cost of this inadvertent spreading of repressive marks originates. Because the spreading of the same repressive marks from constitutive heterochromatin is known to be stochastic and differs between cells, we hypothesized that this TE-mediated effect instead increases cell-to-cell variability in the expression (expression noise) of adjacent genes, thereby impairing host fitness. Using single-nucleus transcriptomic data from Drosophila adult tissues in the Fly Cell Atlas, we compared the expression mean and noise of genes near and far from TEs. Consistent with bulk-transcriptomic studies, TEs were not associated with reduced mean expression. In contrast, genes near TEs consistently showed higher expression noise across tissues and cell types. This effect was stronger for RNA-based TEs known to induce more extensive spreading of repressive marks, suggesting an epigenetic origin. Moreover, evolutionarily young TEs were associated with larger increases in the expression noise of neighboring genes, indicating selection against TE-mediated increases in expression noise. Together, our findings suggest that TE-associated epigenetic effects may destabilize nearby gene expression without reducing its mean, highlighting increased expression noise as an underappreciated consequence of TE insertions and a potential target of selection.

</details>

## Cell and molecular biology

### [Pre-clinical model of bone marrow mesenchymal stem cell-mediated niche defense against platinum toxicity of hematopoietic progenitors](https://www.biorxiv.org/content/10.64898/2026.12.10.770433v1)
*Pathak, L.; Dutta, P. J.; Pal, B. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.10.770433 v1 · relevance 0.16

- **In one sentence**: A serum-free, hypoxic two-compartment human bone marrow culture model tests whether mesenchymal stem cells protect hematopoietic progenitors from cisplatin, reporting transient squalene, glutathione and cytokine changes alongside later apoptosis and senescence markers.
- **In plain words**: Cisplatin is a chemotherapy drug that can damage bone marrow, where blood cells are made. This paper describes a laboratory model in which support cells from human bone marrow (mesenchymal stem cells) are kept physically separate from blood-forming stem cells and then exposed to the drug. The authors report that the surviving support-cell population showed a temporary rise in squalene, a fatty molecule, along with glutathione and some growth-related signals.
- **Why it matters**: Protecting blood-forming cells from chemotherapy damage is a practical concern, so a reproducible model for this is useful. The link between squalene and protection is only suggested by these findings; the text does not show that squalene causes the protection, so it should be treated as a hypothesis.
- **Background needed**: - Bone marrow contains blood-forming stem and progenitor cells and supportive "niche" cells, including mesenchymal stem cells.
- Cisplatin is a platinum-based chemotherapy drug that can injure bone marrow.
- Hypoxic culture (1% oxygen) mimics the low-oxygen conditions of marrow tissue.
- "Non-contact" means the two cell types share medium but do not touch.
- Squalene is a natural fatty molecule; glutathione is an antioxidant that protects cells from damage.
- Markers mentioned: CD271 and ABCG2 (support-cell surface markers), caspase-3 (a marker of programmed cell death), BrdU (a marker of cell division), and senescence-associated beta-galactosidase (a marker of aging-like cell arrest). · level: research-level

<details><summary>Original abstract</summary>

Platinum-induced bone marrow injury provides an experimental setting for investigating stem cell niche defense and squalene-mediated cytoprotection. We previously characterized a serum-free, hypoxic human bone marrow culture platform and a two-compartment, non-contact stem cell niche defense assay to examine mesenchymal stem cell (MSC)-supported hematopoietic stem cell (HSC) recovery following cisplatin exposure. Here, a two-phase suspension culture system was maintained under 1% O2 and adapted to a two-compartment configuration separating MSC spheroids from HSCs. Both compartments underwent 4 M cisplatin exposure for 72 h, followed by washout and assessment of hematopoietic recovery. In parallel adherent cultures, human BM-MSC viability exceeded 92% after the same exposure. CD271+/ABCG2+/CD45- cells recovered from co-culture spheroids exhibited transient expansion, increased altruistic stem cell (ASC)-associated gene expression, and elevated extracellular squalene, glutathione, and selected cytokines and growth factors relative to untreated controls. ASC-associated molecular and secretory changes persisted through day 14. By days 19-21, floating cells showed increased apoptosis-associated caspase-3 activity and p53-pathway-associated gene expression, whereas adherent survivors exhibited reduced BrdU incorporation and increased senescence-associated {beta}-galactosidase activity. These findings characterize a platform for studying MSC-mediated niche defense following cisplatin injury and identify extracellular squalene as a component of a transient ASC-associated response accompanying hematopoietic support.

</details>

### [A combinatorial code for Cajal-Retzius cell specification in human cerebral organoids](https://www.biorxiv.org/content/10.64898/2026.12.13.773689v1)
*Ramis-Bravo, E.; Salmon, I.; Sgualdino, F. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.13.773689 v1 · relevance 0.14

- **In one sentence**: Using immunohistochemistry and single-cell RNA sequencing, the authors characterize Cajal-Retzius (CR) cells in human cerebral organoids, report a previously unreported progenitor state and three subpopulations marked by TP73, MEIS2, PBX3 and NFIX, and compare these with human fetal brain and organoid atlases.
- **In plain words**: The brain's earliest-born nerve cells, called Cajal-Retzius cells, help organize the developing cortex, but they have been hard to identify precisely in humans and are often mislabeled in reference data. This study grew miniature brain-like tissue from human stem cells (cerebral organoids), looked at individual cells' gene activity, and found that these cells form several distinct subgroups. The authors also report finding similar cells and subgroups in existing human fetal brain and organoid datasets.
- **Why it matters**: Having a clearer, validated marker set for these cells could make it easier to study human cortical development with organoids, where direct access to fetal tissue is limited. The text does not show direct functional tests of these cells, so its value for understanding disease or treatment is a possibility rather than a demonstrated result.
- **Background needed**: - Cortex: the outer layer of the brain that handles higher functions; it forms during fetal development.
- Cajal-Retzius cells: early-born neurons that release signals guiding how cortical layers form.
- Cerebral organoids: small three-dimensional tissue cultures grown from stem cells that mimic some features of developing brain.
- Single-cell RNA sequencing (scRNAseq): a method that measures which genes each individual cell is switching on, used to sort cells into types and states.
- Immunohistochemistry: staining tissue with antibodies to see where specific proteins are present.
- Transcription factors (TP73, MEIS2, PBX3, NFIX): proteins that control which genes a cell turns on; they serve here as markers of subgroups.
- Progenitor: a cell that can divide and give rise to more specialized cells.
- Atlas: a large reference dataset mapping cell types across tissue samples. · level: research-level

<details><summary>Original abstract</summary>

Cajal Retzius (CR) cells are one of the earliest born neurons during brain development and serve as key regulators of cortical organization. However, CR cell heterogeneity remains poorly characterized in humans, and their identity has remained ambiguous. Notably, this population is often misannotated in reference transcriptomic datasets. Here, we used immunohistochemistry and scRNAseq analysis to identify a CR population in human cerebral organoids and resolve CR population heterogeneity. We identify a previously unreported progenitor state in humans and three subpopulations distinguished by TP73, MEIS2, PBX3 and NFIX expression. We identify this CR cell population across human fetal brain and cerebral organoid atlases, where it shows strong transcriptional similarity to our identified CR cells and where similar CR subpopulation heterogeneity is resolved. Our results demonstrate that cerebral organoids recapitulate key features of human CR cells, including marker expression, heterogeneity, and transcriptional identity. Together, these results provide a comprehensive framework for studying human CR cells and their role in cortical development.

</details>

## Immunology and microbiology

### [High precision and frequency dietary intake and microbiome data from hematopoietic cell transplantation patients](https://www.biorxiv.org/content/10.64898/2026.12.14.773579v1)
*Jogia, W.; Dai, A.; Baichoo, M. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.14.773579 v1 · relevance 0.11

- **In one sentence**: A dataset pairing precisely recorded inpatient meal logs (9,419 meals, 622 food items, 173 hematopoietic cell transplant patients) with 1,009 longitudinal stool microbiome samples, 320 of which also have shotgun metagenomics, categorized by two dietary schemes (WWEIA and FNDDS).
- **In plain words**: Patients who receive a bone marrow or stem cell transplant stay in hospital under close supervision, so what they eat is recorded in detail. This paper releases those food records together with repeated stool samples from the same patients, which show the gut's microbial community over time. The authors also provide example analyses and note that the data can be used to study how diet and medications interact with gut microbes.
- **Why it matters**: Diet is widely thought to shape the gut microbiome, but studies often lack detailed, frequent records of what people actually eat, which limits conclusions. This dataset offers a resource for testing diet and drug effects on microbes in patients whose microbiomes change rapidly; its usefulness for specific clinical questions is not assessed in the text.
- **Background needed**: - Gut microbiome: the community of bacteria and other microbes living in the intestine, measured here from stool samples.
- 16S rRNA sequencing: a lower-cost method that identifies which bacterial groups are present, by reading one marker gene.
- Shotgun metagenomics: sequencing all the genetic material in a sample, giving more detail on which genes and functions are present.
- Hematopoietic cell transplantation (HCT): a treatment that replaces a patient's blood-forming cells, often after intensive chemotherapy; patients are usually hospitalized and may receive antibiotics and other drugs that affect the gut.
- Diet categorization schemes: WWEIA and FNDDS are US government systems for classifying foods and estimating their nutrient content.
- Relative abundance: the share each microbial group makes up of the total community.
- Diet-drug interaction: how a medication's effect may change depending on what a person eats, or vice versa. · level: intermediate

<details><summary>Original abstract</summary>

Diet is a well-appreciated source of variance in human gut microbiome compositions, yet quantification of diet-microbiome associations is limited in part by a lack of longitudinal, high-resolution datasets with precisely recorded meal information. Here, we provide dietary records and longitudinal microbiome samples from inpatients undergoing hematopoietic cell transplantation under close supervision. The data comprise 9,419 meals, representing 40,702 consumption events of 622 food items by 173 patients, together with 1,009 stool samples sequenced with 16S rRNA gene sequencing, 320 of which were also sequenced with shotgun metagenomics. We categorized eaten foods by two schemes: What We Eat in America and the Food and Nutrient Database for Dietary Studies, the latter of which imputes macro- and micronutrient content for each food item. We provide tables of microbiome samples including diversity metrics, relative abundance, metabolic pathway analysis, and inferred in situ replication rates, as well as patient metadata including medication exposures. Finally, we provide examples of how these data may be analyzed, enabling investigators to study diet and diet-drug interactions with microbial compositions in highly dynamic microbiomes of HCT patients.

</details>

### [Viral mimicry licenses mRNA cancer vaccine efficacy](https://www.biorxiv.org/content/10.64898/2026.12.14.773037v1)
*Chih, Y.-C.; Reid Cahn, A.; Rosenberg, L. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.14.773037 v1 · relevance 0.11

- **In one sentence**: In mouse tumors, the DNA methyltransferase inhibitor azacitidine triggers a viral-mimicry state (transposable-element RNA/DNA sensed via MAVS and STING, driving type I interferon and antigen presentation) that enhances the expansion of vaccine-specific T cells and improves tumor control when combined with an mRNA cancer vaccine.
- **In plain words**: Cancer vaccines that use mRNA can train the immune system, but often do not work well because tumors are poor at alerting immune cells. This paper reports that a drug called azacitidine makes mouse tumors look like they are being infected by a virus, by switching on normally silenced repetitive genetic fragments that the immune system detects. When this drug was combined with a therapeutic vaccination in mice, tumors were controlled better and the mice survived longer.
- **Why it matters**: It suggests a way to make cancer vaccines more effective by first preparing tumors to be recognized by the immune system, which could matter for the wider field of mRNA cancer therapy. The text reports mouse experiments only, so whether this carries over to patients is unknown.
- **Background needed**: - mRNA vaccine: a molecular message that instructs cells to make a target protein (here, a cancer antigen) so immune cells learn to attack it.
- Epigenetics: chemical marks on DNA that switch genes on or off without changing the sequence; DNA methyltransferase inhibitors such as azacitidine remove some of these marks.
- Transposable elements: repetitive DNA fragments that can copy themselves; when switched on they can resemble viral genetic material.
- Viral mimicry: the immune alarm triggered when normally silent viral-like DNA or RNA is sensed by cell sensors (MAVS and STING), producing type I interferon signals.
- Antigen presentation and T cells: cells display protein fragments so that killer T cells recognize and destroy them; the tumor's suppressive surroundings can block this. · level: research-level

<details><summary>Original abstract</summary>

Despite recent advances in mRNA-based vaccines for cancer treatment, clinical responses can be limited due to poor tumor immunogenicity, leading to suboptimal T cell infiltration, expansion, and function in tumors. Epigenetic therapy can improve the immunogenicity of cancer cells through the reactivation and subsequent innate sensing of immunogenic nucleic acid structures formed by transposable element (TE) sequences, a phenomenon called viral mimicry. However, the potential of viral mimicry to improve cancer vaccination remains unexplored. Here we show that the DNA methyltransferase inhibitor azacitidine induces a state of viral mimicry in mouse tumors, where TE induction leads to the upregulation of type I interferon responses and antigen presentation. This immunogenic state, mediated by the intracellular MAVS and STING sensing pathways, is required for the reprogramming of the immunosuppressive microenvironment and the expansion of vaccine antigen-specific T cells in the tumor. Combining viral mimicry treatment with therapeutic vaccination significantly improved tumor control and survival. Altogether our findings establish targeting the viral mimicry response as an effective strategy to license therapeutic cancer vaccination.

</details>

## Cancer biology

### [EnviroTag identifies Kupffer cells as architects of microenvironmental immunosuppression in liver metastasis](https://www.biorxiv.org/content/10.64898/2026.12.09.772271v1)
*Bonis, V.; Abgottspon, L.; Kumar, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.09.772271 v1 · relevance 0.11

- **In one sentence**: This paper introduces EnviroTag, a receptor-based labeling method that tracks how colorectal cancer cells and their surrounding tissue co-evolve during the earliest stages of liver metastasis, and links an early tumor–Kupffer cell interaction to later immunosuppression.
- **In plain words**: When colorectal cancer spreads to the liver, the first few tumor cells that arrive must interact with the local tissue, and those early interactions are hard to observe because they are rare and brief. The authors built a labeling tool, EnviroTag, that marks the cells near tumor cells so the surroundings can be identified even when the spread is only a tiny cluster. They report that a short interaction with liver immune cells called Kupffer cells, about 12 hours after the tumor cells arrive, starts a chain of changes that turns the area into one that suppresses immune attack.
- **Why it matters**: The text reports that blocking this early tumor–Kupffer cell contact, or briefly blocking the IL-1β signal that follows, prevented the immunosuppressive changes and let otherwise resistant metastases respond to immune checkpoint inhibitors in the studied model. This may point to new ways of treating metastasis, but the text alone does not show whether this carries over to patients, and the findings come from the authors' experimental system.
- **Background needed**: - Metastasis: cancer spreading from its original site to other organs; it is the main cause of cancer death.
- Liver metastasis: colorectal (bowel) cancer cells that travel to and grow in the liver.
- Tumor microenvironment: the surrounding cells and signals that a tumor interacts with.
- Kupffer cells: immune cells that live inside the liver and clear debris and microbes.
- Immunosuppression: a state in which the immune system is held back from attacking cancer.
- Immune checkpoint inhibitors: drugs that release the brakes on immune cells so they can attack tumors.
- IL-1β: an inflammatory signaling protein released by immune cells.
- Extravasation: the exit of cells from the blood vessels into surrounding tissue. · level: research-level

<details><summary>Original abstract</summary>

Metastasis remains the main cause of cancer-related death. Dissecting the earliest steps of metastasis has been constrained by technologies incapable of capturing inherently rare and transient tumor-microenvironment interactions. To overcome this limitation, we developed EnviroTag, a highly sensitive, receptor-based niche-labeling system, enabling identification of microenvironments even at the micro-metastatic stage. Using EnviroTag, we reconstructed co-evolution of colorectal cancer (CRC) cells and their microenvironment during liver metastasis from the point of initial cell seeding. Our data revealed a transient tumor-Kupffer cell interaction 12 hours after extravasation as necessary initiation event for a cascade of cellular interactions that ultimately reprogram the microenvironment from an inflammatory to a highly immunosuppressive state. Disruption of tumor-Kupffer cell interactions at this critical timepoint or transiently blocking the resulting IL1{beta} response prevented development of immunosuppressive features and led to clearance of otherwise refractory CRC metastases upon immune checkpoint inhibition. Thus, EnviroTag revealed a Kupffer-cell-dependent checkpoint that irreversibly altered the trajectory of metastatic development and offers new opportunities to reprogram metastatic disease.

</details>

### [Metastatic-state dependence on the NONO RNA-binding protein regulon drives metastatic angiogenesis in breast cancer](https://www.biorxiv.org/content/10.64898/2026.12.14.773800v1)
*Pinzaru, A. M.; Reinehr, A. M.; Santhanam, B. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.14.773800 v1 · relevance 0.08

- **In one sentence**: In a breast cancer progression model, the RNA-binding protein NONO was found to be selectively required by highly metastatic cells, where it supports IGFBP2 and VEGFA expression, metastatic angiogenesis, and outgrowth of disseminated cells.
- **In plain words**: This paper looks at how the most dangerous, spreading form of breast cancer depends on particular control proteins to switch its genes on and off. The researchers screened many such proteins in mice with pooled CRISPR gene knockouts, and found that NONO mattered much more for highly metastatic cells than for their less aggressive counterparts. Removing NONO reduced spread, and the protein was linked to genes that help form new blood vessels and let cancer cells grow at distant sites.
- **Why it matters**: The idea that cancer cells become dependent on specific regulators only at late, spreading stages could point to treatments that target advanced disease more precisely. The text does not show whether NONO-targeting approaches would be safe or effective in patients, so that link remains speculative.
- **Background needed**: - Metastasis: cancer spreading from the original tumor to other organs, the main cause of cancer death.
- RNA-binding protein (RBP): a protein that controls which genes' messages are processed, stabilized, or translated after a gene is read, without changing the DNA itself.
- CRISPR screen: a method that knocks out many genes at once in cells to see which ones a process depends on; a pooled in vivo version runs this inside living animals.
- Isogenic cells: genetically matched cell lines that differ mainly in one trait, here metastatic potential, allowing fair comparison.
- Angiogenesis: formation of new blood vessels; tumors use it to get nutrients. VEGFA is a signal protein that drives this process, and IGFBP2 is a secreted protein involved in growth signaling.
- Regulon: a group of genes controlled by the same regulator. · level: research-level

<details><summary>Original abstract</summary>

During cancer progression, rare cancer subpopulations acquire extreme transcriptional states enabling successive stages of metastasis. We hypothesized that as cancer cells traverse distinct microenvironmental niches, they become selectively dependent on post-transcriptional regulators for establishing expression programs that overcome stage-specific pressures. We identified gene modules regulated by specific RNA-binding proteins (RBPs) whose presence in tumor data associated with reduced breast cancer patient survival and performed in vivo pooled CRISPR screens targeting human RBPs in a breast cancer progression model. Integrating experimental and computational findings identified NONO as an RBP on which highly metastatic cells develop a state-dependent reliance. NONO depletion suppressed metastasis more effectively in highly metastatic cells than in isogenic poorly metastatic counterparts. NONO drove IGFBP2 and VEGFA expression, enhanced metastatic angiogenesis, and promoted metastatic outgrowth of disseminated cells. Such metastasis-specific regulons create emergent vulnerabilities in advanced disease, offering therapeutic precision against the most lethal phase of cancer.

</details>

## Ecology and evolution

### [Meloidogyne Mitochondrial Phylogeny: Establishing a New Species Identification Strategy for Root-Knot Nematodes](https://www.biorxiv.org/content/10.64898/2026.12.11.773295v1)
*El Khatib, M.; Dahlin, P.; Susic, N. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.11.773295 v1 · relevance 0.10

- **In one sentence**: Using 126 mitochondrial genomes from 15 Meloidogyne root-knot nematode species, the authors build a maternally inherited mitogenome phylogeny, question the monophyly of M. arenaria, and propose a ~5 kb mitochondrial region as a species barcode with a long-PCR and long-read sequencing identification pipeline.</one_liner>
<parameter name="plain">Root-knot nematodes are tiny worms that infect a huge range of crop plants and cause serious losses. Many species are hard to tell apart and sort into family trees, partly because some have extra copies of their nuclear DNA from hybrid ancestry. This study instead used the mitochondrial DNA, which is passed down from the mother, and found a roughly 5,000-letter stretch of it that carries many differences between species, which could serve as a practical identification tag.
- **Why it matters**: Reliable species identification matters for managing pests that damage many crops, and the paper's approach addresses a known limit of nuclear markers in polyploid, hybrid species. The text reports primers working on representatives from three main clades, but it does not show field testing, so how well the proposed pipeline performs on real unknown samples is not established here.
- **Background needed**: - Root-knot nematodes (genus Meloidogyne): microscopic soil worms that parasitize plant roots and attack many crop species.
- Phylogeny: a family-tree reconstruction of how species are related, here built with Maximum Likelihood.
- Mitochondria: small energy-producing structures inside cells with their own DNA, usually inherited only from the mother.
- Mitogenome: the complete mitochondrial DNA sequence of an organism.
- Polyploidy and hybridization: having more than the usual number of chromosome sets, often from crossing two species, which makes nuclear DNA trees hard to read.
- Monophyletic: a group that contains an ancestor and all of its descendants, with no outsiders.
- Barcode: a short standard DNA region used to identify species.
- Long-PCR and long-read sequencing: lab methods that copy and read a long DNA stretch (here about 5 kb) in one piece. · level: intermediate

<details><summary>Original abstract</summary>

Root-knot nematodes (RKNs) belonging to the genus Meloidogyne are arguably among the most damaging polyphagous plant parasites. Phylogenetic relationships using nuclear markers among members of this genus, remain unresolved, mostly because of polyploidy in some species that most likely resulted from interspecific hybridization events. In this study, we assessed whether reconstructing the phylogeny of RKNs based on the maternally inherited mitochondria could overcome the limitations of nuclear markers and resolve relationships among different species. A total of 126 Meloidogyne mitogenomes from 15 different species were assembled from raw sequence data or collected from the NCBI database, followed by annotation and phylogenetic reconstruction using Maximum Likelihood. The results showcase the promising capacity of their mitogenomes to resolve relationships between different species, including those with complex polyploid hybrid genomes. Although most species formed monophyletic groups, the monophyletic status of some, namely Meloidogyne arenaria is questioned. Based on the phylogeny and multiple sequence alignment results, we identified a [~]5 kb region in the mitogenomes that presented a concentration of phylogenetically informative sites. This region constitutes a promising barcode for the accurate identification of these species. Primers were designed for this barcode region followed by successful amplification in representatives from the three main RKNs clades included in this study. This was complemented with in-silico phylogenetic placement of the barcode region on the reconstructed whole mitogenome phylogenetic tree. Based on our results we propose a new pipeline for accurate species identification in RKNs where this [~]5 kb region is amplified via long-PCR in an unknown Meloidogyne sample, sequenced via long-read sequencing and placed on the reconstructed mitogenome tree, allowing reliable species identification.

</details>

### [Synthesis of ecological, phenotypic, chemical, and genetic data supports the stepwise evolution of pathogenicity in a fungal lineage containing multiple clinically relevant species](https://www.biorxiv.org/content/10.64898/2026.12.12.773560v1)
*Sauters, T. A. C.; Gumilang, A.; Rinker, D. C. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.12.773560 v1 · relevance 0.09

- **In one sentence**: A multi-data study of 35 Aspergillus species in section Fumigati reconstructs how clinically relevant (opportunistic human-infecting) pathogenicity evolved repeatedly, stepwise, through heat tolerance, metabolite production, and genomic changes.
- **In plain words**: Some molds in the genus Aspergillus can cause serious infections in people, but most species in the group do not. This paper asks how that ability arose by combining chemical, ecological, genetic, and physical-trait data from 35 related species. The authors report that human-infecting species appeared several separate times, that this is not explained simply by where the fungi live or how often they meet people, and that such species are more common in one of two main branches of the family tree.
- **Why it matters**: Understanding how a harmless-looking fungus becomes a human pathogen could help explain the emergence of new fungal infections, which are a growing medical concern. The text suggests the traits came in steps, such as heat tolerance first and then further changes, but it is a single study of one group, so the broader lessons are not yet established.
- **Background needed**: - Aspergillus is a genus of common molds; some species cause invasive infections, especially in people with weakened immune systems.
- Section Fumigati is a subgroup of closely related Aspergillus species that includes the well-known pathogen Aspergillus fumigatus.
- "Clinically relevant" (CR) here means a species that causes or is associated with disease in humans.
- Thermotolerance means the ability to grow at high temperatures, such as body temperature.
- Secondary metabolites are non-essential chemicals (often toxins or pigments) that fungi produce; "biosynthetic capacity" is the ability to make them.
- Gene family size variation means some groups of related genes have expanded or shrunk across species.
- Phylogenetic analysis reconstructs evolutionary family trees to infer when traits arose, and "independently" means the trait appeared separately in different branches. · level: research-level

<details><summary>Original abstract</summary>

To understand the mechanisms underlying the evolution of opportunistic fungal pathogenicity, we generated and integrated extensive chemical, ecological, genetic, and phenotypic data from 35 Aspergillus species of a lineage containing multiple clinically relevant (CR) species, section Fumigati. We find that CR evolved multiple times independently, that it is not explained by ecological parameters such as species range or overlap with humans, and that CR species are more common in one of two major Fumigati clades. Thermotolerance and increased metabolite biosynthetic capacity evolved early during the Fumigati diversification and further increased in the CR species-dense clade. Genomically, CR is associated with regulatory differences in chemical response to heat stress, gene family size variation in secondary metabolism, and selection in cellular homeostasis genes. Our study suggests that the repeated CR emergence in this biomedically important lineage occurred stepwise and provides a rich resource of integrative data for studying its evolution.

</details>

## Plant biology

### [The APC/C activators SlCCS52A1 and SlCCS52A2 regulate cell divisions during plant and fruit development via different mechanisms](https://www.biorxiv.org/content/10.64898/2026.12.14.773797v1)
*Mauxion, J.-P.; BOLLIER, N.; Chevalier, C. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.14.773797 v1 · relevance 0.07

- **In one sentence**: In tomato, the two APC/C activator genes SlCCS52A1 and SlCCS52A2 both restrain cell division during fruit and plant development, but through different mechanisms, with SlCCS52A1 acting in fruit growth and mesocarp cells and SlCCS52A2 acting in meristem maintenance.
- **In plain words**: Plants grow by dividing cells in a controlled way, and a protein machine called the APC/C tags other proteins for destruction so the cell cycle can move forward. This paper looks at two related helper proteins, CCS52A1 and CCS52A2, in tomato. The authors report that both limit cell division during fruit and plant development, but each does so in a different way.
- **Why it matters**: The work shows that two closely related genes in one species can have distinct jobs, which adds detail to how plants balance growth and cell division. The text describes findings in tomato only; it does not say how directly these results apply to crops or other organisms.
- **Background needed**: - Cell cycle: the sequence of steps a cell goes through to copy its contents and divide.
- APC/C (Anaphase Promoting Complex/Cyclosome): an enzyme complex that marks cell-cycle proteins for breakdown by the cell's recycling machinery (the proteasome).
- Activator subunits: helper proteins that decide which targets the APC/C marks; CCS52 proteins are such helpers in plants.
- Endoreduplication: a cell copies its DNA without dividing, making it larger; this drives fruit growth here.
- Mesocarp: the fleshy middle layer of a fruit wall.
- Meristem, stem cell niche and QC (quiescent center): the growing-tip tissues that supply new cells to the plant, and the small central cell group that helps maintain them.
- Arabidopsis: a small model plant widely used in lab studies; tomato is the crop studied here. · level: research-level

<details><summary>Original abstract</summary>

The Anaphase Promoting Complex/Cyclosome (APC/C) is an E3 ubiquitin ligase that controls key steps for cell cycle progression via the 26S proteasome-mediated degradation of important cell cycle effectors. The specific recognition of proteins marked for proteolysis is ensured by different activating subunits. In plants, among such APC/C activators are CELL CYCLE SWITCH 52 (CCS52) proteins. In the model plant Arabidopsis, two types of CCS52 proteins (CCS52A and CCS52B) declined into three isoforms (CCS52A1 and CCS52A2, and CCS52B) coexist. While CCS52B seems specifically involved in the progression throughout mitosis, CCS52A1 and CCS52A2 repress cell divisions in a tissue-specific manner. In the present study, we report the existence of a second CCS52A isoform in tomato, namely SlCCS52A2, and perform a comparative functional characterization of the two CCS52A genes in tomato. Both SlCCS52A1 and SlCCS52A2 acts as cell division inhibitors during fruit development, according to different mechanisms. SlCCS52A1 is not only essential for the endoreduplication-driven fruit growth, but it also contributes to the maintenance of a low cell division activity within the mesocarp tissue and ensures that endoreduplicated cells remain in a non-proliferative status. SlCCS52A2 is involved in meristem maintenance to preserve the structural and cellular organization of both the QC and the stem cell niche, required for plant architecture and development.

</details>

### [Development of KASP markers for southern anthracnose resistance, clover rot resistance and freezing tolerance in red clover (Trifolium pratense L.)](https://www.biorxiv.org/content/10.64898/2026.12.09.772562v1)
*Nay, M. M.; Ergon, A. G.; Luesink, W. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772562 v1 · relevance 0.06

- **In one sentence**: The paper converts genome-wide association study (GWAS) signals for southern anthracnose resistance, clover rot resistance and freezing tolerance in red clover into KASP (allele-specific PCR) markers and tests how well they predict traits in individual plants.
- **In plain words**: Red clover is a forage crop that farmers rely on, but three problems limit its yield: two plant diseases (southern anthracnose and clover rot) and poor tolerance of cold. The researchers picked 24 DNA variants linked to these traits in earlier studies, turned 20 of them into working DNA tests, and checked how well they sorted individual plants. Most tests behaved as expected, but only the southern anthracnose markers looked clearly useful.
- **Why it matters**: It is a useful, candid check of whether genetic signals found across groups of plants can actually help breeders pick individual plants. The text suggests that the answer depends on the trait, and that validation at the single-plant level is needed before markers are used in practice. Wider relevance beyond red clover is not stated in the text.
- **Background needed**: - Forage legumes such as red clover feed livestock in temperate grasslands.
- GWAS (genome-wide association study): a scan of many genetic variants across many plants to find those linked to a trait.
- SNP (single nucleotide polymorphism): a single-letter difference in DNA at a specific position.
- KASP marker: a cheap, fast DNA test that reads which version of a SNP a plant carries.
- Marker-assisted selection: choosing plants for breeding based on their DNA test results rather than only on how they look.
- Outcrossing, heterozygous species: plants that mix genetic material from different parents, so their genomes vary widely within a population, which complicates marker work.
- Accession: a distinct plant line or seed sample held in a collection. · level: intermediate

<details><summary>Original abstract</summary>

Red clover (Trifolium pratense L.) is an important forage legume in temperate grassland systems, but its productivity is constrained by southern anthracnose (SA), clover rot (CR) and insufficient freezing tolerance (FT). Previous genome-wide association studies (GWAS) identified genomic regions associated with these traits, providing opportunities for the development of molecular markers. The objectives of this study were to develop Kompetitive Allele-Specific PCR (KASP) markers targeting genomic regions associated with SA resistance, CR resistance and FT, and to evaluate their potential for marker-assisted selection. Candidate single nucleotide polymorphisms (SNPs) were selected from published GWAS studies conducted at the accession level (i.e., using phenotypic averages and allele frequencies as input data) conducted on the EUCLEG diversity panel and bulked segregant analyses on independent genetic material. Twenty-four candidate SNPs were selected for KASP assay development, of which 20 were successfully converted into functional markers. Marker performance was subsequently evaluated at the individual plant level using 16 red clover accessions representing contrasting phenotypes and marker genotypes. Most markers revealed the expected association, with favourable alleles occurring at higher frequencies in resistant or tolerant plants than in susceptible or sensitive plants. The strongest associations were observed for SA resistance, where markers SA_07 and SA_10 emerged as promising candidates for marker-assisted selection. In contrast, markers targeting CR resistance and FT displayed limited predictive ability at the individual plant level. These results demonstrate that the successful conversion of GWAS signals into breeder-ready KASP markers is trait-dependent in red clover. More broadly, the study highlights the difficulties of translating marker-trait associations into practical breeding tools in an outcrossing, highly heterozygous species. Future marker development will likely benefit from higher-density SNP datasets, fine-mapping of promising genomic regions and haplotype-based approaches. The results further demonstrate that rigorous validation at the individual plant level is essential, as accession-level associations do not necessarily translate into predictive markers for practical breeding applications.

</details>

## Bioengineering and synthetic biology

### [Phylogeny-guided framework for combinatorial natural product diversification](https://www.biorxiv.org/content/10.64898/2026.12.14.773958v1)
*Gonschorek, P.; Bode, H. B.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.14.773958 v1 · relevance 0.09

- **In one sentence**: A high-throughput platform for building hybrid non-ribosomal peptide synthetases (NRPSs) finds that the evolutionary relatedness of the two fused parts, and the similarity of the thioesterase domain, predict whether a hybrid enzyme works.
- **In plain words**: Microbes build many useful molecules with giant enzyme assembly lines, and scientists want to rearrange these lines to make new molecules. This paper describes a scalable way to build many such rearranged enzymes at once and test which combinations work. The authors found that combinations made from evolutionarily related parts were more often functional, and that a single part called the thioesterase gave a simple guide to which pairings are likely to work.
- **Why it matters**: Engineering these assembly lines is currently hard to predict, so a simple compatibility score could make it cheaper to design new drug-like compounds. The text reports the patterns in one cyclic depsipeptide scaffold, so how well they carry over to other systems is not shown here.
- **Background needed**: - Natural products: small molecules made by microbes, many of which have drug-like activity.
- Non-ribosomal peptide synthetases (NRPSs): large enzymes that assemble molecules step by step, like a modular assembly line, with each module adding one building block.
- Hybrid enzyme: an enzyme made by joining parts from two different NRPS assembly lines.
- Thioesterase: the final enzyme domain on the line that releases the finished molecule.
- Phylogeny / evolutionary relatedness: how closely related the source enzymes are in their evolutionary family tree.
- Combinatorics: systematically testing many combinations of parts. · level: research-level

<details><summary>Original abstract</summary>

Non-ribosomal peptide synthetases (NRPSs) are biosynthetic assembly lines that generate diverse natural products with often promising biological activities. Due to their modular nature, NRPSs can be engineered applying synthetic biology methods, but engineering success is still difficult to predict. Here, we developed a scalable platform combining DNA- and protein-level combinatorics for high-throughput construction of hybrid NRPS enzymes. This platform provided the experimental scale needed to uncover NRPS compatibility patterns. Systematic diversification of a cyclic depsipeptide scaffold revealed that engineering success strongly correlates with evolutionary relatedness between the two fused NRPSs. Hybrids derived from related NRPS parts were 2.3-fold more likely to be functional than those from distant NRPSs, indicating that NRPS engineerability is constrained by assembly-line context and evolutionary history. Thioesterase sequence similarity proved to be a robust predictor of hybrid functionality, providing a simple metric of assembly-line compatibility. By integrating scalable assembly with compatibility scoring, our platform establishes a generalizable framework for diversifying natural products.

</details>

### [GOLDFISH-X for multimodal and sub-kilobase genome imaging](https://www.biorxiv.org/content/10.64898/2026.12.09.771168v1)
*Chen, P.-T.; Shang, T.; Rybczynski, A. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.09.771168 v1 · relevance 0.04

- **In one sentence**: GOLDFISH-X is a DNA fluorescence in situ hybridization method that uses exonuclease treatment instead of heat denaturation, enabling detection of short genomic targets and concurrent imaging of RNA and protein in single nuclei.
- **In plain words**: The paper describes a way to light up specific stretches of DNA inside individual cell nuclei so researchers can see where genes sit and how they are being used. The usual method relies on heating DNA, which can damage the RNA and proteins a researcher also wants to see; this version avoids that heating step. The authors report that it can detect quite short DNA stretches and can image DNA, RNA and proteins together in the same cells.
- **Why it matters**: Being able to see DNA, active RNA and proteins together at a single gene location could help connect 3D genome layout to what happens there. The text reports specific test cases (mouse T cells, brain sections, a light-induced DNA break), but it does not show how broadly the method will work beyond these examples.
- **Background needed**: - DNA FISH: tagging a DNA sequence with a fluorescent probe so it can be seen under a microscope.
- Denaturation: heating DNA to split its two strands so probes can bind; it can also degrade RNA and proteins.
- Exonuclease: an enzyme that chews through nucleic acid strands; here it is used in place of heating.
- Allele: one of the two copies of a gene a cell carries (one from each parent).
- Nascent RNA: RNA being actively made at a gene, a sign of current transcription.
- Kb (kilobase): 1,000 DNA letters; 656 bp is under one kilobase.
- Enhancer/promoter: DNA regions that switch a gene on or regulate how strongly it is read. · level: research-level

<details><summary>Original abstract</summary>

DNA fluorescence in situ hybridization (FISH) maps genome organization in single nuclei, but detecting short targets is difficult and heat denaturation can weaken RNA and protein signals. We present exonuclease-based GOLDFISH (GOLDFISH-X), which avoids heat denaturation. Within one nonrepetitive region, estimated allele detection efficiency was 92.0% at 2.3 kb, nearly 90% at 1 kb and nearly 70% at 656 bp. We imaged genomic loci, RNA and proteins concurrently, detecting nascent RNA at 31.6% of RIC8A loci, compared with 16.3% in a conventional DNA FISH workflow. Two-color GOLDFISH-X measured 3D distances between the Pdcd1 promoter and its enhancer 23.8 kb upstream, with medians differing by tens of nanometers across primary mouse T-cell populations. We mapped RAD51 relative to DNA flanking a light-induced ACTB break. In mouse brain sections, we quantified nascent transcription at individual Fos loci. GOLDFISH-X simplifies multimodal imaging for studying how genome organization relates to nuclear processes at individual loci.

</details>

## Mathematical biology (arXiv)

### [Environmental fluctuations can undermine microbial cooperative resistance in chemostat models](https://arxiv.org/abs/2612.23793)
*Shaurya Pratap Singh, Llu\'is Hern\'andez Navarro, Mauro Mobilia* · `q-bio.PE` · arXiv:2612.23793v1 · relevance 0.11

- **In one sentence**: A stochastic chemostat model of beta-lactamase-producing bacteria shows that random switching between abundant and scarce nutrient periods, together with demographic noise, can raise the probability that enzyme-producing populations go extinct before the antibiotic is degraded.
- **In plain words**: This paper studies bacteria that protect themselves from an antibiotic by producing an enzyme that breaks the drug down, a shared defence that helps the whole group. The researchers model a lab-style growth vessel where food supply randomly switches between plenty and scarcity, and ask whether this unpredictable environment changes whether the bacteria survive. They find that the scarce periods shrink the population and amplify random swings, which often makes extinction more likely than it would be under steady conditions.
- **Why it matters**: It suggests that environmental variability can work against cooperative resistance, a point that matters for understanding how drug resistance persists in fluctuating settings such as infections or industrial fermentation. The text itself is limited to a theoretical model, so any link to real clinical or ecological outcomes is not shown here.
- **Background needed**: - Chemostat: a continuously fed growth vessel where fresh nutrient flows in and culture flows out, at set rates.
- Carrying capacity: the maximum population size the environment can support; here it switches randomly between two values.
- Beta-lactamase: an enzyme that breaks down beta-lactam antibiotics such as penicillin-type drugs.
- Cooperative resistance: when producing a protective enzyme benefits the whole group, not only the producer.
- Extinction probability and mean extinction time: how likely a population is to die out, and how long that takes on average.
- Demographic fluctuations: chance variation from individual births and deaths, which matters most in small populations.
- Stochastic model: a model that includes random events rather than only averages. · level: research-level

<details><summary>Original abstract</summary>

Microbes often evolve in fluctuating environments, where toxin concentrations and resource abundance vary over time and are coupled to population dynamics. However, the effects of feedback loops between changing environmental conditions and microbial communities are poorly understood. Here, we study a clonal population of $\beta$-lactamase-producing bacteria in chemostat settings where cells mount a cooperative defence by degrading a $\beta$-lactam antibiotic and resource availability varies. Nutrient fluctuations are represented by a time-varying carrying capacity randomly and endlessly switching between two values corresponding to abundant and scarce resources. For this prevalent form of cooperative resistance, drug inactivation yields a race between population extinction and antibiotic degradation that is influenced by environmental variability (EV). We analyse how EV and demographic fluctuations jointly influence the population's fate. In particular, we study how the rates of drug inflow/outflow, its initial concentration, and the carrying capacity switching parameters affect the probability and mean time of population extinction. By comparing the results with those obtained for a constant carrying capacity, we show that EV significantly affects, and often enhances, the extinction probability of the enzyme producers because scarce-resource periods shrink populations and amplify random fluctuations, thereby helping undermine drug resistance.

</details>

### [The outbreak size in SIR-type models scales as $1-1/R_0^2$](https://arxiv.org/abs/2612.24220)
*Benjamin F. Maier* · `q-bio.PE` · arXiv:2612.24220v1 · relevance 0.07

- **In one sentence**: The paper rewrites the transcendental final-size equation of SIR epidemic models in terms of a logarithmic mean, yielding closed-form bounds on the outbreak size as a function of R0 and a heuristic for the effect of reducing transmission.
- **In plain words**: This paper looks at how large an epidemic gets in a simple model where people move from susceptible to infected to recovered. The total outbreak size is defined by an equation that has no simple solution, so the authors show it can be rewritten using a standard kind of average (a logarithmic mean), which lets them squeeze the answer between easy-to-compute bounds. The simplest bound, 1 minus 1 over R0 squared, is reported to be within about 6% of the true value for any R0 above 1.
- **Why it matters**: Closed-form estimates are useful for quick first assessments when situations change quickly, such as early in an outbreak when policy options are being weighed. The text reports a rule of thumb for how much mitigation reduces outbreak size and says it holds for a more complex age-structured COVID-19-like model, though the text alone does not show how far that comparison extends to real-world data.
- **Background needed**: - SIR model: a standard simple model that splits a population into susceptible, infected and recovered people.
- Basic reproduction number (R0): the average number of people one infected person infects in a fully susceptible population; an outbreak grows only if R0 exceeds 1.
- Outbreak size (final size): the fraction of the population that is ultimately infected over the course of an epidemic.
- Transcendental equation: an equation mixing variables with exponentials or logarithms, which generally cannot be solved by algebra alone.
- Logarithmic mean: a kind of average of two numbers, defined using logarithms; classical inequalities compare it with other averages.
- Kermack–McKendrick approximation: an older approximation for outbreak size that is accurate only when R0 is close to 1.
- Age-structured model: a model that splits the population into age groups with different contact patterns. · level: intermediate

<details><summary>Original abstract</summary>

The final size of an epidemic outbreak in susceptible-infected-recovered (SIR) models is given by the solution of a transcendental equation, for which Kermack and McKendrick derived an approximation that is only valid close to the epidemic threshold. Here, we show that this equation can be expressed in terms of a logarithmic mean, so that classical inequalities between means yield closed-form bounds on the outbreak size $\Omega$ as a function of the basic reproduction number $R_0$. The simplest of them is the lower bound $\Omega=1-1/R_0^2$, which comes with a maximum relative error of 6% for any $R_0>1$, while sharper inequalities confine the outbreak size to an interval whose width is about 1% of its value. Based on the simplest bound, we find that the relative reduction in outbreak size is given by $(R_0^2-R_e^2)/[R_e^2(R_0^2-1)]$ when the reproduction number is decreased from $R_0$ to $R_e$, for instance, due to mitigation measures. This heuristic is accurate to within three percentage points for $R_0\leq5$. We demonstrate that it remains accurate for a more complex, COVID-19-like disease model in an age-structured population that was calibrated with contact data of eight countries, where it slightly underestimates the reduction, which means that mitigation measures would be at least as effective as predicted. Using the same approximations of the logarithm, we further obtain closed-form solutions for the temporal evolution of an outbreak that yield the time of maximum prevalence with a relative error below 0.2%. Our results may be useful for quick first estimates in rapidly evolving situations.

</details>

## Epidemiology

### [Adjusting for premorbid differences partly attenuates the association between traumatic brain injury and dementia: a prospective cohort study in UK Biobank](https://www.medrxiv.org/content/10.64898/2026.12.14.26370409v1)
*Alabdulsalam, A.; West, S.; Kirkwood, M. L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.14.26370409 v1 · relevance 0.12

- **In one sentence**: In UK Biobank, adjusting for baseline demographic, lifestyle and health factors that predict hospital-recorded traumatic brain injury (TBI) partly attenuated the association between pre-baseline TBI and later all-cause dementia (HR 2.00 falling to 1.68).
- **In plain words**: Head injuries are linked to a higher later risk of dementia, but people who suffer them may already differ from others in ways that also affect dementia. This study used a large UK health database of about 500,000 adults to check which traits predicted a hospital-recorded head injury, and then how much those traits explained the injury-dementia link. Adjusting for them reduced the estimated excess dementia risk by about 32%, though a clear association remained.</plain>
<parameter name="why">It suggests that part of the apparent dementia risk after head injury may reflect pre-existing differences rather than the injury itself, which matters for how studies of brain health after TBI are designed. The paper is observational, so it cannot show how much of the link is causal, and its hospital-based injury records likely miss milder cases.</why>
<parameter name="background">- Traumatic brain injury (TBI): a physical injury to the brain, here identified from hospital diagnosis codes (ICD-10).
- UK Biobank: a large UK cohort study that followed participants' health records over time (median about 13.6 years here).
- Cox regression: a statistical method that estimates how much a factor raises the rate of an event (such as injury or dementia) over time; a hazard ratio (HR) above 1 means higher risk, below 1 lower risk.
- Confounding: when a third factor (for example deprivation or depression) influences both the exposure and the outcome, making the link look stronger or weaker than it is.
- Premorbid: existing before the illness or injury.
- The study's cohort is healthier and less deprived than the general UK population, which may limit how well results generalise.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Background: Traumatic brain injury (TBI) is consistently associated with later dementia. People who sustain TBI may differ from those who do not, before any injury. However, to date, little attention has been paid to the role that various demographic, lifestyle and wider health factors might contribute to an individual's risk of TBI and, in turn, whether these might play a part in the reported association between TBI and dementia. Methods and findings: In UK Biobank we tested 13 baseline sociodemographic, lifestyle, health, cognitive, personality and mental health variables as predictors of incident hospital-recorded TBI (ICD-10 codes), using Cox regressions individually adjusted for baseline age and sex, then a fully-adjusted multivariable model. Thereafter, in participants aged [&ge;]55 years, we tested for association between pre-baseline TBI and incident all-cause dementia, before and after adjustment for the TBI predictors. Of 500,130 participants (mean age 56.5 years; 45.5% male), 5,895 (1.18%) had a hospital-recorded TBI during a median 13.6 years of follow-up. Most predictors increased TBI risk, and most of these were also dementia risk factors: deprivation, obesity, neuroticism, lower educational attainment, slower reaction time, cardiometabolic medication use and depression. The largest associations for TBI risk were for depression (hazard ratio [HR] 2.09, 95% CI 1.92-2.28), male sex (HR 1.49, 95% CI 1.41-1.57), cardiometabolic medication use (HR 1.48, 95% CI 1.40-1.56) and self-reported risk-taking (HR 1.25, 95% CI 1.18-1.33), all of which remained significant in the multivariable model (all P<0.001). Degree-level education was protective in males only (HR 0.77, 95% CI 0.71-0.83). Among older participants ([&ge;]55 years), 8,992/307,741 (2.92%) developed all-cause dementia. Pre-baseline TBI was associated with dementia (HR 2.00, 95% CI 1.57-2.54). However, adjustment for significant TBI predictors attenuated this to HR 1.68 (95% CI 1.22-2.32) - a 32% reduction. Limitations include hospital-based TBI ascertainment, which misses milder injuries, and a cohort that is healthier and less deprived than the general UK population. Conclusions: These data suggest that approximately one-third of the excess dementia risk following TBI might be attributable to various demographic, lifestyle and wider health variables that are common risk factors for both TBI and dementia. Given this, studies exploring brain health after TBI should consider premorbid differences, which might also present targets for intervention.

</details>

### [Erythrocyte delta-6 desaturase index and PREVENT-predicted 10-year heart failure risk: NHANES 2021-2023](https://www.medrxiv.org/content/10.64898/2026.12.11.26370286v1)
*Yu, B.; Cheng, Z.; Chen, G. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370286 v1 · relevance 0.11

- **In one sentence**: In a cross-sectional NHANES 2021-2023 sample of 3,831 adults without prior cardiovascular disease, higher erythrocyte D6D index (DGLA/LA ratio) was associated with higher PREVENT-calculated 10-year heart failure risk, with attenuation after adjustment for hsCRP.
- **In plain words**: This study asks whether a marker of how the body processes fats in red blood cells is linked to a calculated estimate of the chance of developing heart failure over the next 10 years. Using a large US national health survey, the authors found that people with a higher ratio of two fatty acids in their red blood cells tended to have a higher estimated risk. The link is an association in a single snapshot of people, so it does not show that the fat ratio causes heart failure.
- **Why it matters**: Fatty acid profiles are measurable from a blood sample, so a simple marker linked to predicted heart failure risk could matter if later studies show it predicts actual heart failure events. The text says prospective studies with observed heart failure events are still needed, and the estimate here is a model-based prediction, not observed disease.
- **Background needed**: - Heart failure: a condition where the heart cannot pump blood effectively as it should.
- PREVENT equations: a set of formulas from the American Heart Association that estimate a person's 10-year risk of cardiovascular events, including heart failure, from routine health information.
- NHANES: the US National Health and Nutrition Examination Survey, a nationally representative health survey run by the government.
- Erythrocyte: red blood cell. Fatty acids in these cells reflect longer-term diet and metabolism.
- Delta-6 desaturase (D6D) index: a ratio of dihomo-gamma-linolenic acid (DGLA) to linoleic acid (LA). It serves as a rough marker of how fatty acids are converted in the body; higher values suggest more of the converted product relative to its starting material.
- Cross-sectional study: data collected at one point in time, so it can show associations but not cause and effect.
- hsCRP: high-sensitivity C-reactive protein, a blood marker of inflammation.
- Logit transformation and restricted cubic splines: statistical techniques used to model risk and test whether the relationship bends or is straight. · level: research-level

<details><summary>Original abstract</summary>

Background The association between the erythrocyte delta-6 desaturase (D6D) index, a marker of fatty acid metabolism, and calculated heart failure (HF) risk remains unclear. Methods We conducted a cross-sectional analysis of 3,831 adults aged 30-79 years without prevalent cardiovascular disease in the National Health and Nutrition Examination Survey (NHANES), August 2021-August 2023. The erythrocyte D6D index was the ratio of dihomo-{gamma}-linolenic acid (DGLA) to linoleic acid (LA). Ten-year HF risk was estimated using the Predicting Risk of Cardiovascular Disease EVENTs (PREVENT) base equations. Survey-weighted linear regression and restricted cubic splines were used to assess associations of ln(D6D) with logit-transformed risk, with adjustment for age, sex, race and ethnicity, education, poverty-to-income ratio, alcohol use, and physical activity. Results The survey-weighted mean age was 51.2 years, and 52% were women. After adjustment, each 1-unit increase in ln(D6D) was associated with higher logit-transformed predicted risk ({beta}=0.31, 95% CI, 0.19-0.42; P<0.001). Compared with the lowest quartile, the highest D6D quartile had higher logit-transformed risk ({beta}=0.18, 95% CI, 0.11-0.26; P for trend<0.001). The corresponding adjusted difference on the untransformed risk scale was 0.32 percentage points (95% CI, 0.004-0.63). There was no statistical evidence of nonlinearity (P=0.514). Higher DGLA and lower LA were each associated with higher predicted risk. Additional adjustment for high-sensitivity C-reactive protein (hsCRP) reduced the D6D coefficient to 0.14 (95% CI, 0.03-0.24). Conclusions Higher erythrocyte DGLA/LA was associated with higher PREVENT-predicted 10-year HF risk. Prospective studies with observed HF events are needed to determine its prognostic value beyond established risk factors.

</details>

## Infectious diseases

### [Brazilian clinicians' perspectives on bacteriophage therapy for bacterial infections: awareness, acceptance, and implementation requirements](https://www.medrxiv.org/content/10.64898/2026.12.14.26370421v1)
*Sousa, C. E. M. d.; Silva-Junior, E. J. d.; Carvalho, L. M. d. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370421 v1 · relevance 0.08

- **In one sentence**: A cross-sectional online survey of 319 Brazilian clinicians finds that awareness of bacteriophage therapy varies sharply by specialty, and that previously aware respondents named clinical evidence, funding and production infrastructure as main requirements for clinical use.
- **In plain words**: Phages are viruses that infect bacteria, and doctors are exploring them as a treatment for infections that antibiotics no longer control. This study asked 319 clinicians across Brazil, through an online questionnaire run in mid-2024, what they knew about phage therapy and what they thought it would need before being used in practice. About half had heard of it, and infectious disease specialists were far more likely to know about it than other doctors.
- **Why it matters**: Antimicrobial resistance is a growing problem, so whether clinicians are ready to use new options matters for how such treatments could reach patients. The study is a single survey in one country, so it shows clinicians' views rather than how well phage therapy works.
- **Background needed**: - Antimicrobial resistance: bacteria that survive the antibiotics meant to kill them.
- Bacteriophage (phage): a virus that infects and kills specific bacteria; it is not harmful to human cells.
- Cross-sectional survey: a one-time questionnaire given to a group at a single point in time; it records opinions and does not test treatments.
- Chi-square or Fisher's exact test: standard statistical tests for comparing proportions between groups.
- Diabetic foot infection: a serious infection in the foot of a person with diabetes, one of the indications respondents named most often.
- Respondents were mostly not specialists; the 99.4% willingness figure applies only to the 167 who were already aware of phage therapy. · level: introductory

<details><summary>Original abstract</summary>

Background: Bacteriophage therapy has gained renewed attention as a potential strategy against antimicrobial-resistant bacterial infections. However, its clinical implementation depends partly on healthcare professionals' awareness and acceptance. Objectives: To assess Brazilian clinicians' awareness and perceptions of bacteriophage therapy and identify perceived requirements for its clinical implementation. Methods: A cross-sectional online survey was conducted among Brazilian clinicians between July and August 2024. The questionnaire assessed professional characteristics, awareness, willingness to consider phage therapy, potential clinical indications, and perceived implementation requirements. Associations were evaluated using chi-square or Fisher's exact tests, as appropriate. Results: Among 319 clinicians from all five geographical regions of Brazil, 167 (52.4%) reported previous awareness of bacteriophage therapy. Awareness was significantly higher among infectious disease specialists than among clinicians from other specialties (96.0% vs 44.2%; P < 0.001). Among previously aware respondents, 166/167 (99.4%) expressed willingness to consider bacteriophage therapy when clinically indicated. The most frequently identified potential indications were diabetic foot infections (51.5%), skin infections (39.5%), and prosthetic and orthopaedic device infections (26.3%). Within this subgroup, additional clinical evidence (76.0%), financial investment (38.3%), and phage-production infrastructure (30.5%) were the leading perceived implementation requirements. Conclusions: Awareness of bacteriophage therapy varied across medical specialties and professional backgrounds. Despite high willingness to consider its clinical use among previously aware respondents, important scientific and organisational requirements were identified. These findings may inform professional education, research priorities, and discussions on the potential integration of phage therapy into healthcare in Brazil.

</details>

### [Improving patient-centered communication and antibiotic use with information sheets for acute respiratory tract infections: study protocol for a pragmatic cluster randomized trial in Danish general practice (INFO-ARTI).](https://www.medrxiv.org/content/10.64898/2026.12.14.26370398v1)
*Eggers-Kaas, L.; Jarboel, D. E.; Mygind, A. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370398 v1 · relevance 0.08

- **In one sentence**: This is a study protocol for a pragmatic cluster randomized trial testing whether three patient information sheets for acute pharyngotonsillitis, rhinosinusitis and bronchitis, used in Danish general practice, reduce antibiotic prescribing at the first consultation and improve patient-centered communication.
- **In plain words**: Many common chest, throat and sinus infections are caused by viruses, so antibiotics do not help them, yet doctors still prescribe them often. This protocol describes a planned study in Danish family doctor clinics where some practices get short information sheets to share with patients about these infections, while others carry on as usual. The study will compare how often antibiotics are prescribed at the first visit and how the conversation goes. The text is a plan only, so it does not report any results.
- **Why it matters**: Antibiotic overuse drives antimicrobial resistance, so simple ways to reduce unnecessary prescribing matter for public health. The text does not yet show whether the sheets will work, and it is a protocol, so its findings are not available.
- **Background needed**: - Antibiotics treat bacterial infections; they do not work against viruses, which cause most ARTIs.
- Antimicrobial resistance: bacteria becoming harder to treat as antibiotic use builds up.
- ARTIs: acute infections of the throat, sinuses, or airways, such as sore throat, sinusitis and bronchitis.
- General practice: the family doctor system, which in Denmark accounts for about 75% of antibiotic prescriptions.
- Cluster randomized trial: whole clinics (clusters), not individual patients, are randomly assigned to intervention or usual care.
- Protocol: a published plan for a study, written before results exist.
- Patient-centered communication: a consultation style that involves patients in decisions and explains benefits and risks. · level: intermediate

<details><summary>Original abstract</summary>

Abstract Background Facing a post-antibiotic era in which antibiotics will no longer be effective against bacterial infections, identifying strategies to reduce antibiotic use becomes critical, given that any use contributes to the development of antimicrobial resistance. In Denmark, general practice is responsible for about 75% of antibiotic prescriptions, with acute respiratory tract infections (ARTIs) consisting one of the most common indications. Patient-centered communication has shown potential to reduce antibiotic prescribing for ARTIs. To support patient-centered communication, when managing ARTIs, three information sheets have been developed. The information sheets can be used when patients present in general practice with symptoms of acute pharyngotonsillitis, acute rhinosinusitis or acute bronchitis. The primary aim of this project is to assess the impact of introducing three information sheets on the proportion of antibiotics prescribed during the initial consultation for patients presenting with symptoms of ARTI in Danish general practice. Secondary, we aim to evaluate the effects on patient-centered communication. Methods This protocol outlines a pragmatic, two-arm, parallel-group, cluster-randomized trial. Patients will be recruited from Danish general practice, which will be randomized in a 1:1 allocation to either the intervention group, receiving the information sheets, or the control group receiving usual care. Eligible participants are individuals aged [&ge;]18 years who present with symptoms of ARTI in general practice. Discussion The project has the potential to facilitate patient-centered communication regarding the benefits and risks of antibiotic treatment for ARTIs, thereby increasing awareness of the consequences associated with excessive antibiotic use. This may ultimately support healthcare professionals, in collaboration with their patients, in making more informed decisions regarding antibiotics in the future. Trial registration ClinicalTrials.gov: NCT07383350. Registered 01.26.2026. Medical Research Ethics Committee, Denmark: 16-0500-9/16-0500-34. Keywords Acute respiratory tract infections, Antibiotics, General practice, Patient-centered communication, Information sheets.

</details>

## Public and global health

### [Examining the 'last mile of non-institutional deliveries in India: An analysis of state-level trends across three rounds of the National Family Health Survey (NFHS-4 to NFHS-6)](https://www.medrxiv.org/content/10.64898/2026.12.14.26370402v1)
*Ghoshal, R.; Patil, P.; Kaur, J. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.14.26370402 v1 · relevance 0.06

- **In one sentence**: An ecological analysis of three National Family Health Survey rounds (NFHS-4 to NFHS-6) tracking the prevalence of non-institutional (non-facility) deliveries across 34 Indian states and union territories, with attention to slowing declines, rising relative variation, and stable state rankings.
- **In plain words**: India has steadily pushed more births into hospitals and health centres, but a residual group of births still happens outside them. This study looked at survey data from three rounds, covering roughly ten years, to see how the share of births outside facilities changed in each state. The national share fell from about 21% to below 10%, but the drop slowed in the latest round, some states got worse, and the states that were highest at the start are still highest.
- **Why it matters**: The text suggests that the remaining gap in facility births may need different, more targeted responses than the broad programmes that drove earlier gains, which matters for maternal health policy. The findings are descriptive trends from survey averages, so they show patterns rather than causes; the text does not establish why particular states moved as they did.
- **Background needed**: - NFHS: India's large, periodic national household health survey; the three rounds cited were conducted 2015-16, 2019-21 and 2023-24.
- Institutional delivery: a birth in a health facility, which the paper contrasts with non-institutional (home or other non-facility) births.
- Percentage-point change: the simple difference between two percentages (e.g., 21% to 10% is an 11-point fall).
- Coefficient of variation: spread of state values relative to their average; a rise means states differ more in proportional terms.
- Spearman's rank correlation (rho): a 0 to 1 score of how similarly states keep their relative order across surveys; 0.956 indicates very stable rankings.
- Ecological study: analyses aggregated group-level (state) data, not individual people, so it cannot show individual-level causes. · level: intermediate

<details><summary>Original abstract</summary>

India has made substantial progress in expanding institutional delivery coverage through financial incentives, improvements in healthcare infrastructure and community-based interventions. However, the persistence of non-institutional deliveries, despite several national maternal health programmes, raises questions about residual inequities in access to maternity care. This study examines the magnitude and direction of changes in the prevalence of non-institutional deliveries across Indian states and union territories over the past decade, identifying geographical variations in progress and areas requiring policy and programmatic prioritisation. This ecological study analysed data from three rounds of the National Family Health Survey (NFHS-4, 2015-16; NFHS-5, 2019-21; and NFHS-6, 2023-24), covering 34 geographically comparable states and Union Territories. Descriptive statistics, percentage-point changes, coefficients of variation and Spearmans rank correlations were used to examine changes in the prevalence of non-institutional deliveries, geographical disparities and the consistency of state-level rankings over time. The national prevalence of non-institutional deliveries declined from approximately 21% in NFHS-4 to below 10% in NFHS-6. However, the magnitude and pace of reduction varied considerably across states, with most recording a slower decline between NFHS-5 and NFHS-6. A few states, including Kerala, Rajasthan and Madhya Pradesh, recorded increases in the latest round. Nagaland consistently recorded the highest prevalence of non-institutional deliveries across all three rounds (67.0%, 54.3% and 37.8%), while Arunachal Pradesh achieved the largest overall reduction of 36 percentage points. The equal-state mean prevalence declined from 18.5% to 8.1%. Although absolute geographical variation narrowed, relative variation increased, with the coefficient of variation rising from 83.6% to 110.2%. Relative state rankings remained remarkably consistent across survey rounds (Spearmans {rho}=0.956 between NFHS-4 and NFHS-6), indicating the persistence of relative geographical disparities despite substantial improvements in overall coverage. The slowing pace of reduction and the persistence of geographical disparities suggest that the last mile of institutional delivery coverage presents a potentially different and more complex public health challenge than that addressed by earlier coverage expansion efforts. Non-institutional deliveries should be considered a potential marker of residual inequity, requiring geographically differentiated, integrated and context-responsive interventions rather than a uniform programme response. Policy priorities include reassessing the adequacy of existing maternal health schemes, allocating resources proportionate to disadvantage, strengthening functional service provision and financial protection, and ensuring respectful and culturally acceptable maternity care. Progress towards universal institutional delivery coverage must be assessed not only through aggregate improvements in service utilisation but also through reductions in persistent inequities in access to safe, quality maternity care, while respecting womens agency and informed choices to not access the institutional for a delivery.

</details>

### [Estimated Impact of Medicaid Work Requirements on Overdose Deaths and Costs: A Simulation Modeling Study](https://www.medrxiv.org/content/10.64898/2026.12.14.26370435v1)
*Chatterjee, A.; Zwick, H.; Vititow, J. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.14.26370435 v1 · relevance 0.06

- **In one sentence**: A state-transition simulation model that projects how Medicaid work requirements could reduce time on opioid use disorder medications and raise overdose deaths and costs in Massachusetts, Kentucky, and nationally.
- **In plain words**: Medicaid is the US public health insurance program for low-income people, and some proposals would require enrollees to work or meet similar activity rules to keep coverage. This study used a computer simulation of people who use opioids and are on Medicaid to estimate what happens to their access to addiction medication, overdose deaths, and costs if such requirements take effect. The authors report that, compared with no requirements, the model projects fewer months on medication, more overdose deaths, and higher costs, with smaller harms when states make it easier to qualify for exemptions.
- **Why it matters**: Work requirements affect many people's health coverage, and opioid overdose is a major cause of death, so the link between the two is a policy question with real stakes. The results are model projections rather than observed outcomes, so they show what the authors' assumptions imply, not what will certainly happen.
- **Background needed**: - Medicaid: a joint federal-state health insurance program for people with low incomes; work requirements would condition coverage on employment or related activity.
- Opioid use disorder (OUD): a medical condition involving problematic opioid use, including heroin and prescription opioids.
- Medications for OUD (MOUD): drugs such as buprenorphine, methadone, and naltrexone that reduce overdose risk and are typically covered by Medicaid.
- State-transition simulation: a computer model that moves a simulated population between health states (for example, on medication, off medication, dead) over time using assumed probabilities.
- Sensitivity analysis: rerunning the model with different assumptions to see how robust the results are.
- Coverage loss: people losing insurance, which can interrupt access to medication.
- The text reports results for two states and an exploratory national estimate; its stated limitation is a lack of high-quality data for other states. · level: research-level

<details><summary>Original abstract</summary>

Question: How will Medicaid work requirements affect access to medications for opioid use disorder, overdose deaths, and costs? Findings: In the first year after work requirement implementation, a simulation model predicted a 20% decrease in person-time on medications and 2,147 additional overdose deaths among Medicaid enrollees, compared to a modeled scenario without work requirements. Modeled costs were 2% higher. In sensitivity analyses, states could reduce but not eliminate excess overdose deaths and costs under work requirements. Meaning: States and health systems should pursue strategies to support Medicaid enrollment to mitigate projected increases in overdose deaths and costs resulting from work requirements. Abstract (299/350) Importance: Overdose contributes substantially to mortality in the US, though medications for Opioid Use Disorder decrease overdose death risk. Medicaid is the largest single payer of coverage for individuals on medications for Opioid Use Disorder (MOUD). Work requirements for Medicaid coverage and associated coverage losses may decrease access to medications for Opioid Use Disorder access. Objective: To estimate the impact of Medicaid work requirements on overdose mortality and health care and carceral costs. Design: Population-based state-transition simulation modeling Setting: United States (n=1,939,088), Massachusetts (n=95,827), Kentucky (n=78,150) Participants: Population using opioids and enrolled in Medicaid as of January 2026. Interventions: We modeled two scenarios: (1) No work requirements and (2) implementation of federal work requirements. We included sensitivity analyses across a range of coverage loss scenarios. Measurements: Person-time on MOUD, fatal overdoses, and healthcare costs over 1- and 5-year time horizons. Results Over five years of work requirements in Massachusetts, we projected a 43.6% decline in time on MOUD, 1,009 additional fatal overdoses (+18.6%) and $237 million in additional costs (+2.5%). In Kentucky, we estimated a 31.8% decline in time on MOUD, 409 additional fatal overdoses (+8.9%), and $91 million in additional costs (+1.1%). In exploratory national analyses, we estimated a 30.3% decline in time on MOUD, 15,618 additional fatal overdoses (+12.4%), and $1.7 billion in additional costs (+0.9%). Improved state-level exemption verification to reduce coverage loss is projected to mitigate mortality increases, but mortality and costs were higher under work requirements in all modeled scenarios. Limitations: A lack of high-quality data for additional states and jurisdictions Conclusions: Medicaid work requirements will likely increase overdose deaths and societal costs of the opioid use epidemic. States can mitigate those impacts by making it easier for eligible individuals with OUD to qualify for exemptions to work requirements. Funding: National Institutes of Health

</details>

## Psychiatry and neurology

### [Aperiodic neural activity predicts the effect of dopaminergic medication on Parkinson's disease symptom laterality](https://www.medrxiv.org/content/10.64898/2026.12.14.26370410v1)
*Amato, L. G.; Angiolelli, M.; Gallo, E. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.14.26370410 v1 · relevance 0.16

- **In one sentence**: In 20 Parkinson's patients scanned with resting MEG both on and off dopaminergic medication, the directional asymmetry of avalanche transition matrices in aperiodic brain activity tracked symptom side and predicted medication-related changes in symptom laterality.
- **In plain words**: Parkinson's disease often affects one side of the body more than the other, and it is not well understood why. This study recorded resting brain magnetic activity in 20 patients, once with their medication and once without, and looked at how activity bursts tend to spread between brain regions. The authors report that the lopsided pattern of this spread matched which side of the body had stronger symptoms, and that changes in the pattern with medication could predict how the medication shifted the left-right balance of symptoms.
- **Why it matters**: The text links a measurable brain signal to the side of symptoms and to treatment response, which could in principle help characterise individual patients. Whether this holds up in larger or independent samples is not shown here, and the link to clinical use is speculative.
- **Background needed**: - Parkinson's disease: a neurological condition causing movement problems such as tremor and stiffness, often starting on one side of the body.
- Dopaminergic medication: drugs that boost dopamine, a brain chemical involved in movement; "ON" and "OFF" refer to taking or withholding them.
- MEG (magnetoencephalography): a scanner that records the tiny magnetic fields produced by brain electrical activity, without surgery.
- Resting-state recording: brain activity recorded while the person is lying still and not performing a task.
- Aperiodic activity: the background, non-rhythmic part of brain signals, as opposed to clear oscillation peaks (such as alpha waves).
- Neuronal avalanches: brief cascades of activity that spread through brain networks; a transition matrix counts how often one region's avalanche is followed by another's.
- Asymmetry: a measure of whether propagation runs more strongly in one direction than the other.
- Correlation (rho): a measure of how closely two quantities move together, from -1 to 1. Accuracy of 88% refers to how often a prediction was correct in the study's own analysis. · level: research-level

<details><summary>Original abstract</summary>

Motor-symptom laterality is a defining clinical feature of Parkinson's disease, yet its neurophysiological basis and its reconfiguration by dopaminergic treatment remain poorly characterized. Here we quantify intra- and interhemispheric imbalances in the aperiodic components of resting-state MEG recordings, acquired from 20 patients with Parkinson's disease under both ON and OFF dopaminergic medication. The directional propagation bias of aperiodic neural activity was measured as the asymmetric component of Avalanche Transition Matrices (ATMs). We show that intrahemispheric ATM propagation asymmetry across subcortical and cortical connections correlates with contralateral symptom intensity (rho = 0.75, p < 0.0001), while interhemispheric asymmetry correlates with symptom laterality (i.e., right-left symptom imbalance: rho = 0.62, p < 0.0001). Moreover, medication-induced changes in ATM asymmetry between left occipital and right frontal regions predicted how medication impacted symptom laterality with 88% accuracy. These results demonstrate that ATM asymmetry encodes individual-level predictive information about symptom lateralization and dopaminergic treatment response.

</details>

### [When Breathing Loses Its Rhythm: Exercise Unmasks Ventilatory Instability After Stroke](https://www.medrxiv.org/content/10.64898/2026.12.11.26370289v1)
*Engler, A.; Vidoni, E. D.; Vetter, E. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370289 v1 · relevance 0.13

- **In one sentence**: In a secondary analysis of baseline treadmill tests from 48 people with chronic stroke, one-third showed oscillatory breathing during exercise, including 8 meeting the pattern of exercise oscillatory ventilation (EOV) seen in heart failure, without documented heart failure.
- **In plain words**: Some people who have had a stroke showed a irregular, swinging breathing pattern while walking or exercising on a treadmill. This study looked back at breathing recordings from 48 stroke survivors in a larger trial and found that about one in three had this pattern, with 8 showing the more pronounced form that is usually linked to heart failure.
- **Why it matters**: Breathing instability during exercise is a known warning sign in heart failure, and this study suggests stroke itself may disrupt breathing control during exertion, which could matter for exercise tolerance and walking in rehabilitation. The study is small, descriptive, and has no comparison group or follow-up, so it can only suggest a link and not show cause or clinical consequences.
- **Background needed**: - Ventilation means breathing; breath-by-breath data are measurements taken for each breath during a test.
- Oscillatory breathing (OB) is a rhythmic rise and fall of breathing effort or depth instead of a steady pattern.
- Exercise oscillatory ventilation (EOV) is the more pronounced form of OB, described mainly in heart failure, where it predicts worse outcomes.
- Graded exercise testing means a test with gradually increasing workload, here on a treadmill, to measure fitness.
- Peak oxygen uptake is the maximum rate the body uses oxygen during exercise, a standard fitness measure.
- Ventilatory efficiency describes how much breathing is needed to remove a given amount of carbon dioxide.
- Lesion location refers to where in the brain the stroke damaged tissue; cortical means the outer layer of the brain.
- Preclinical evidence means findings from animal or laboratory studies. · level: intermediate

<details><summary>Original abstract</summary>

Background: Exercise oscillatory ventilation (EOV) is a manifestation of ventilatory instability associated with adverse clinical outcomes in heart failure. Clinical and preclinical evidence suggests that stroke can disrupt respiratory regulation. However, the temporal characteristics of ventilation during exercise after stroke remain poorly understood. We sought to identify and characterize patterns of oscillatory breathing (OB) during exercise after stroke and describe accompanying clinical, physiological, and functional characteristics. Methods: This secondary analysis included raw breath-by-breath data from baseline graded exercise testing in 48 individuals with chronic stroke enrolled in a multicenter randomized clinical trial. Three investigators, blinded to one another's ratings, independently evaluated ventilatory tracings obtained during symptom-limited graded treadmill exercise testing. Ventilatory patterns were classified as no OB, intermediate OB, or EOV based on agreement between at least two investigators. Characteristics across groups were examined using descriptive statistics. Results: OB was identified in 16 participants (33.3%), including 8 with intermediate OB and 8 with EOV. No participants had documented heart failure. Among participants with available lesion location data (n=45), cortical involvement was more frequent in those with OB than without OB (80.0% versus 36.7%). Peak oxygen uptake and peak ventilatory measures were generally comparable, but participants with EOV exhibited poor ventilatory efficiency, while those with intermediate OB and EOV demonstrated lower mean walking capacity than those without OB. At one site, deaths occurred in 2 of 4 participants with EOV. Conclusions: Oscillatory breathing during exercise was identified in one-third of individuals with chronic stroke, including ventilatory patterns consistent with EOV in the absence of documented heart failure. These findings extend preclinical observations of respiratory dysfunction after stroke to the clinical exercise setting. Whether ventilatory instability represents an underrecognized consequence of neurological injury with implications for exercise tolerance, stroke rehabilitation, and walking function warrants further investigation.

</details>

## Oncology

### [Integrated genomic and transcriptomic profiling of advanced early-onset colorectal cancer](https://www.medrxiv.org/content/10.64898/2026.12.14.26369294v1)
*Zuljan, E.; Alampalli, S. V.; Serbetci, O. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.14.26369294 v1 · relevance 0.07

- **In one sentence**: Genomic and transcriptomic profiling of advanced early-onset (under-50) colorectal cancers compared with late-onset cases, reporting few differences in the main mutation and expression profiles but distinct TP53 clonality, ploidy, and mutational-signature patterns in early-onset tumors.
- **In plain words**: Colon and rectal cancer is being diagnosed more often in people under 50 in wealthy countries, and the reasons are not well understood. This study looked at the genetic make-up of tumors from a large group of younger patients with advanced disease, and compared them with tumors from older patients using several published datasets. Overall the two groups looked much alike, but the younger patients' tumors differed in a few specific ways, such as how early certain TP53 changes appeared and how many chromosome copies the cells carried.
- **Why it matters**: Knowing whether early-onset cancers have a distinct biology could point toward causes and better treatment choices for young patients. The text reports associations only, and it does not show what drives these differences, so the findings should be treated as leads rather than conclusions.
- **Background needed**: - Early-onset colorectal cancer (EO-CRC): diagnosed in people younger than about 50; rising incidence in high-income countries.
- Sporadic cancer: arises from non-inherited somatic mutations, not a known inherited syndrome; the cohort is almost entirely sporadic.
- Sequencing (RNA-seq, exome/genome): reading the DNA or RNA of tumor cells to find mutations and gene activity.
- Microsatellite stable (MSS): tumors without the DNA mismatch-repair defect that causes microsatellite instability.
- Consensus molecular subtypes (CMS): standard groupings of colorectal tumors based on gene expression.
- Mutational signatures: patterns of DNA changes that hint at the processes that caused them (e.g., aging, reactive oxygen species damage).
- Clonality / subclonal: whether a mutation is present in all tumor cells (clonal) or only some (subclonal); clonal mutations tend to occur earlier.
- Ploidy, whole-genome duplication (WGD), homologous recombination deficiency (HRD): measures of chromosome copy number and DNA repair defects.
- TP53: a tumor suppressor gene often mutated in colorectal cancer. · level: research-level

<details><summary>Original abstract</summary>

Background: Incidence rates of sporadic colorectal cancer in young adults (early-onset, EO-CRC) are rising in high-income countries. The underlying causes and molecular profiles of EO-CRC remain insufficiently defined. Methods: We analyzed RNA-sequencing and whole-exome or whole-genome sequencing data in a large cohort of recurrent/metastatic, early-onset and almost exclusively sporadic colorectal cancer patients enrolled in a national precision oncology program (NCT/DKTK MASTER). Three published CRC sequencing cohorts (n=569, n=1063, n=1099) were used to compare the molecular landscape of EO-CRC (n=169) with late-onset colorectal cancer (LO-CRC, n=1681). Results: No major differences between MSS-EO-CRC and MSS-LO-CRC were observed with regards to mutational profiles, tumor mutational burden, copy number alterations and gene expression profiles, including consensus molecular subtypes. Mutational signatures revealed a prevalence in mutational signatures related to ageing and damage by ROS in both EO-CR and LO-CRC cohort, while other signatures such as SBS8, SBS17 and SBS93 were enriched in EO-CRC. In-depth analyses revealed distinct clonality patterns in TP53 mutations, with more frequent subclonal TP53 mutations in LO-CRC and more clonal TP53 mutations in EO-CRC. Similarly, the loss of chromosome 17, including TP53, appeared to be a preferentially early event in EO-CRC. Furthermore, significantly higher ploidy and a higher proportion of homologous recombination deficiency (HRD)-positive and whole-genome duplication (WGD)-positive tumors were observed in EO-CRC.

</details>

### [Integrated Systemic Inflammatory, Oxidative Stress, Lipid, Renal and Hepatic Biomarker Alterations in Nigerian Patients with Primary Lung Cancer: A Pilot Case-Control Study](https://www.medrxiv.org/content/10.64898/2026.12.13.26370374v1)
*Erinwusi, B. D.; Kayode, O.; Egwuenu, C. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.13.26370374 v1 · relevance 0.06

- **In one sentence**: A small pilot case-control study measuring several blood markers of inflammation, oxidative stress, lipids, kidney and liver function in Nigerian patients with primary lung cancer compared with controls.
- **In plain words**: This paper looks at how lung cancer may affect the whole body, not only the lungs, in patients from Nigeria. The researchers measured a panel of blood tests covering inflammation, cell damage, fats, and kidney and liver function. They report that the cancer patients showed several abnormal blood patterns, which they describe as signs of body-wide strain.
- **Why it matters**: Lung cancer cases are rising in Sub-Saharan Africa, where data on patients are limited, so local evidence matters. If confirmed in larger studies, simple blood panels might help clinicians in low-resource settings monitor patients, but the text does not show that any such test has been validated.
- **Background needed**: - Case-control study: compares a group of patients with a disease against a group without it, to see what differs.
- Pilot study: a small, early study meant to test methods and suggest directions, not to give firm answers.
- Inflammation: the immune system's response to injury or disease; markers in blood can rise or fall with it.
- Oxidative stress: an imbalance where damaging reactive molecules outpace the body's defenses against them.
- Lipids: fats in the blood, such as cholesterol and triglycerides.
- Renal and hepatic: relating to the kidneys and liver, whose blood tests indicate how well these organs work.
- Primary lung cancer: cancer that begins in the lung, as opposed to spreading there from elsewhere. · level: intermediate

<details><summary>Original abstract</summary>

Lung cancer cases are rising in Sub-Saharan Africa, yet there is a major gap in understanding how this disease affects the overall body chemistry in African patients. This study investigated the systemic impact of lung cancer by simultaneously assessing multiple blood markers related to inflammation, tissue damage, and organ function in Nigerian patients. Though a pilot study, the findings revealed that lung cancer triggers multiple bodily imbalances, including abnormal inflammatory responses, tissue stress, and critical dysfunction in vital organs. This research impacts the wider medical community by showing that lung cancer is a multi-system disease rather than just a localized lung issue. These insights could help clinicians in low-resource regions develop better, more accessible blood tests to monitor patient health and improve treatment strategies.

</details>

## Health informatics and medical AI

### [Large Language Models for Statistical Analysis in Electronic Health Record-Based Real-World Evidence Generation](https://www.medrxiv.org/content/10.64898/2026.12.11.26370269v1)
*Liu, L.; Su, E.; Wu, X. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.11.26370269 v1 · relevance 0.15

- **In one sentence**: The paper introduces BioStatLLM, a zero-shot prompting framework that guides a large language model through the steps of a statistical analysis of EHR data, and evaluates it against a baseline model on 20 MIMIC-IV questions using a 130-point rubric.
- **In plain words**: Hospitals keep large amounts of patient records, and researchers want to use them to answer questions about real-world treatment effects. This paper asks whether AI chatbots can write the statistical analysis code for those questions. The authors built a structured set of instructions (BioStatLLM) that walks the model through choosing a method, checking assumptions, estimating effects, and explaining results.
- **Why it matters**: Automating statistical analysis of medical records could speed up real-world evidence work, but the output must be trustworthy and reproducible. The paper reports better rigor and clarity but weaker reproducibility, so it is a useful early signal of the gap that still remains rather than evidence that such systems are ready for use.
- **Background needed**: - Electronic health records (EHRs): digital patient records kept by hospitals.
- Real-world evidence (RWE): findings drawn from everyday clinical data rather than controlled trials.
- MIMIC-IV: a publicly available de-identified ICU patient database used for research.
- Large language model (LLM): an AI system trained on text that can write code and prose.
- Zero-shot prompting: giving the model instructions without worked examples.
- R Markdown: a document format that mixes R code, its output, and text, so an analysis can be rerun and checked.
- Reproducibility: whether someone else can rerun the code and get the same results.
- Statistical rigor: correct method choice, assumption checks, and honest uncertainty reporting. · level: research-level

<details><summary>Original abstract</summary>

Large language models (LLMs) have the potential to automate statistical analysis for real-world evidence (RWE) generation from electronic health records. We developed BioStatLLM, a structured zero-shot prompting framework designed to guide LLMs through statistical method selection, assumption evaluation, effect estimation, uncertainty quantification, visualization, and interpretation. We evaluated BioStatLLM against a baseline LLM on 20 clinically grounded statistical questions derived from the MIMIC-IV dataset on generating complete R Markdown analysis files. We knitted the R Markdown files and manually evaluated using a prespecified 130-point rubric covering reproducibility, statistical rigor, and communication. Results show that BioStatLLM outperformed the baseline LLM on all questions on statistical rigor and communication while underperforming on reproducibility. These findings demonstrate that BioStatLLM can substantially improve the rigor and transparency of LLM-generated statistical analyses for EHR-based RWE generation, while highlighting the need to jointly optimize executable reproducibility for reliable end-to-end automation.

</details>

### [Geometric Signatures in Electronic Health Records Reveal Undiagnosed Hypermobile Ehlers-Danlos Syndrome](https://www.medrxiv.org/content/10.64898/2026.12.14.26370425v1)
*Kauffman, J.; Gelman, S.; Van Vleck, T. T. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.14.26370425 v1 · relevance 0.11

- **In one sentence**: A probability-sample study of 275,000 health-system records uses learned whole-record representations and chart review to estimate that hypermobile Ehlers-Danlos syndrome is about threefold more prevalent than diagnosed counts suggest.
- **In plain words**: Hypermobile Ehlers-Danlos syndrome is an inherited condition affecting joints and connective tissue, and it has no simple lab test, so doctors rely on recognizing its scattered symptoms. Published estimates of how common it is vary tenfold, partly because many cases go unrecognized. The authors used computer models trained on whole patient medical histories, without using existing diagnosis labels, to estimate how many people likely have it.
- **Why it matters**: The estimate, if it holds, suggests the condition is far more common than recorded diagnoses show, which bears on clinical awareness, research funding and resource planning. The text reports chart-review confirmation in only 4 of 10 sampled flagged charts, so the precision of the method is modest and the headline figures depend on its modeling assumptions.
- **Background needed**: - Hypermobile Ehlers-Danlos syndrome (hEDS): an inherited disorder of connective tissue causing joint instability, chronic pain and symptoms across several body systems.
- Prevalence: the share of a population that has a condition at a given time.
- Diagnosed prevalence versus true prevalence: counts of recorded diagnoses can understate a condition when recognition varies.
- Electronic health records (EHRs): digital patient charts; the study treats each patient's full record as one input.
- Probability sample: a randomly selected subset meant to represent the whole population.
- Chart review: a human check of the actual medical notes to confirm or reject a model's flag.
- Credible interval: a Bayesian range of plausible values for an estimate, similar in spirit to a confidence interval.
- Mimics: other conditions with overlapping symptoms that the model must distinguish from hEDS. · level: research-level

<details><summary>Original abstract</summary>

Prevalence estimates for conditions without a diagnostic test rest on diagnosed counts, which are biased by variable recognition. For hypermobile Ehlers-Danlos syndrome (hEDS), an inherited connective tissue disorder that manifests with musculoskeletal instability, chronic pain and numerous systemic symptoms spread across organ systems and years, published diagnosed prevalences range tenfold. In a probability sample of 275,000 of 1.4 million health-system patients, we modeled hEDS, its mimics and the patient background as distributions over whole-record representations learned without diagnoses, jointly with each affected patient's probability of diagnosis. Among undiagnosed patients the model flagged, chart review confirmed hEDS in 4 of 10 sampled charts, against 3.7 predicted by the model. Prevalence was 0.38% in the health system (95% credible interval 0.33% to 0.44%) and, combined with published data, 0.37% nationally (0.32% to 0.43%): about 1 in 270 people, or 1.3 million in the United States, of whom 34% are diagnosed. Diagnosed counts thus understate hEDS about threefold. Recognition of hEDS as a relatively common yet substantially underdiagnosed condition has important implications for clinical practice, research investment, and healthcare resource allocation.

</details>

## Econometrics and applied economics

### [Generic Identification of Finite Luce Mixtures from Menu Variation](https://arxiv.org/abs/2612.24954)
*Elchin Suleymanov* · `econ.TH` · arXiv:2612.24954v1 · relevance 0.12

- **In one sentence**: The paper shows that finite mixtures of Luce (logit-type) choice rules, with unknown utilities and weights, are generically identified from aggregate choice probabilities over menus when the number of alternatives is large relative to the number of types, and gives a constructive recovery procedure.
- **In plain words**: The paper asks whether we can work out the hidden preferences of several different kinds of people, and how common each kind is, using only the overall shares of choices that a whole population makes from different sets of options. The author shows that this is possible for almost all preference values, provided there are enough options compared with the number of preference types. The proof also gives a step-by-step method for recovering both the preferences and the group sizes from the data.
- **Why it matters**: Choice data often mix people with different tastes, so knowing when such a mixture can be untangled matters for reading market and survey data. The result is a mathematical identification argument, and the text does not address applications or empirical performance.
- **Background needed**: - Luce rule: a standard model where the chance of picking an option is its utility-based weight divided by the sum of weights over the menu (a common "logit" style model).
- Menu: the set of options offered to a chooser in one observed choice situation.
- Finite mixture: a population made of a fixed, small number of types, each with its own utilities, and each with a share (weight).
- Identification: whether the data uniquely pin down the hidden parameters; "generic" means it holds except on a set of unusually special parameter values.
- Aggregate choice probabilities: the observed fraction of the whole population choosing each option from each menu, without individual-level data. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the identification of finite mixtures of Luce rules from aggregate choice data. I consider a population of agents that consists of finitely many types with unknown utilities and unknown weights. An analyst observes only the aggregate choice probabilities of this population on a collection of menus. I show that, as long as the number of alternatives is large enough relative to the number of types, the model is identified for generic utilities and every strictly positive weight vector. The proof is constructive and provides a procedure that recovers the utilities and the weights from the data.

</details>

### [Useful, Ubiquitous, Uneven: Findings from Google's AI & Economy ATLAS 2.0](https://arxiv.org/abs/2612.24667)
*Rossi Abi-Rafeh, Guillaume Aimard, Yiyuan Chen et al.* · `econ.GN` · arXiv:2612.24667v1 · relevance 0.10

- **In one sentence**: A large descriptive study of 60 million de-identified Google AI interactions across 151 countries, mapping how AI use spreads across tasks, occupations, countries, age groups, and regions, and how it relates to internet access and self-directed learning.
- **In plain words**: This paper reports on how people use Google's AI tools (the Gemini app, Google AI Mode, and the Gemini API) for work, daily life, and learning. The authors looked at 60 million anonymized interactions from 151 countries and found that AI use is spread widely but shallowly: it touches most jobs, yet rarely covers most of any one job. Most consumer chats happen outside work, and differences between countries mostly reflect how many people use AI rather than how much each person uses it.
- **Why it matters**: The study offers large-scale, usage-based evidence on how a widely used technology is being adopted, which matters for debates about AI's effects on jobs, skills, and inequality between countries and regions. The text is a summary of findings from a company-run study, so the measures and how representative the users are depend on details not included here; its link to broader economic outcomes is not established in the text.
- **Background needed**: - O*NET: a US government database that breaks occupations into detailed work activities (here, 2,083 of them).
- Per capita: measured per person in a population, so countries of different sizes can be compared.
- Reach vs. depth: "reach" is how many people use AI weekly; "depth" is how often each user chats with it.
- De-identified data: records with names and personal identifiers removed.
- Subnational: differences within a country, such as urban versus rural areas.
- Diffusion: how a new technology spreads through a population over time.
- Self-directed learning: learning on one's own, without a formal class or course.
- ATLAS 1.0 is the earlier edition of this study; this version is about four times larger. · level: intermediate

<details><summary>Original abstract</summary>

This paper presents Google's AI & Economy ATLAS 2.0 (Activity, Task, Landscape, and Adoption Study). Using privacy-preserving methods, we analyze 60 million de-identified interactions, four times the scale of ATLAS 1.0, from the Gemini App, Google AI Mode, and Gemini API across 151 countries. We find that AI diffusion remains broad but shallow: at work, AI touches most jobs, but rarely most of a job. Just 250 of 2,083 O*NET detailed work activities generate 73% of work-related AI usage. They appear in 78% of occupations, yet cover at least half of a job's activities in only 11% of jobs. Nine in ten consumer conversations happen outside work, with growing productive household use. We also present new findings on international and subnational diffusion, and on the use of AI for adult learning. Over 90% of cross-country differences in conversational AI usage per capita reflect weekly users per capita (AI reach), rather than conversations per user (AI depth). Controlling for Internet access reduces the AI reach gap between the top and bottom 20% of countries from 26x to 7x. Globally, young adults aged 18-34 adopt AI at twice the per capita rate of adults aged 45-64, and up to more than three times the rate in lower-adoption countries. Within the US and Europe, subnational gaps in AI reach are smaller: urban areas average 1.3 to 1.7x as many weekly users per capita as rural areas, and work-related AI usage mirrors local economic activity. Finally, over 70% of US adult learning and education queries involve self-directed learning rather than formal coursework, particularly around languages and history.

</details>

## Economic theory

### [Inefficiency and Redistribution in a Partial-Information Relative-Performance Portfolio Game](https://arxiv.org/abs/2612.24148)
*Aditya Chouhan, Thirumulanathan D* · `q-fin.MF` · arXiv:2612.24148v1 · relevance 0.10

- **In one sentence**: A partial-information relative-performance portfolio game among finitely many fund managers, showing equilibrium inefficiency and characterizing the best budget-balanced linear contract, with learning entering through a single ratio s that is shown to be at most 1.
- **In plain words**: A fund of funds gives money to several portfolio managers who are judged partly against each other's performance and who learn about a stock's unknown expected return from its prices. The paper shows that the managers' resulting equilibrium is inefficient, because each manager ignores how her trades affect her peers' scores. It then studies which simple profit-sharing contracts the fund could use to improve this, and finds that learning can make a contract that would be best without learning worse than no contract at all.
- **Why it matters**: The text offers a formal model of how relative-performance incentives and learning interact in asset management, with an explicit result that learning can reverse the effect of a contract. Its practical reach beyond this model is not established in the text; the claim that the effects appear in a calibrated market is stated but the calibration details are not given in the excerpt.
- **Background needed**: - Mean-variance portfolio selection: choosing holdings to trade off expected return against risk (variance).
- Relative performance criteria: each manager's payoff depends on how her wealth compares with a peer average.
- Equilibrium: a set of strategies where no manager gains by changing alone, given the others' strategies.
- Inefficiency: an equilibrium that leaves value on the table compared with a coordinated outcome.
- Linear contracts, budget-balanced: payments that share terminal wealth linearly across managers while the total paid out equals the total available.
- Learning from prices: updating beliefs about an unobserved return as prices move, here in a Gaussian (normal-noise) setting.
- Relative entropy: a measure of how far one probability distribution is from another; the paper uses a bound comparing the two directions of it.
- Huang and Sun (2026): the prior paper whose equilibrium form this work keeps. · level: research-level

<details><summary>Original abstract</summary>

This paper considers a fund of funds that delegates its capital to finitely many managers. As in Huang and Sun (2026), the managers perform mean-variance portfolio selection under relative performance criteria, and they learn the unobserved expected return of the stock from prices. We first show that their equilibrium is inefficient: when a manager weighs the peer average differently in the mean and in the variance of her criterion, her trading affects the other managers' criteria, an effect she ignores. The fund of funds cannot trade for the managers, but it can share their terminal wealth through budget-balanced linear contracts. The equilibrium induced by any such contract keeps the Huang-Sun form and is unique in a natural class; a contract acts only through the share of manager's own wealth which she keeps, and the best contract has a closed form. Learning enters only through one number $s$, the ratio of the mean to the variance of the gain from the equilibrium trading, which multiplies the target of the contract. We show that $s\leq 1$ by proving a general fact about Gaussian channels: when the signal is bounded and independent of the noise, the relative entropy of the noise with respect to the output is at most the reverse one. By lowering the target, learning can reverse how the contract treats a manager, and the contract that would be best with nothing to learn can then be worse than no contract. Because $s$ changes as the managers learn, the best contract is also a commitment. Both effects appear in a calibrated market.

</details>

### [Non-median outcomes in the subgame perfect equilibria of a model of sequential electoral competition: counterexamples to a conjecture](https://arxiv.org/abs/2612.23214)
*Jos\'e Correa (Universidad de Chile), Martin J. Osborne (University of Toronto)* · `econ.TH` · arXiv:2612.23214v1 · relevance 0.05

- **In one sentence**: The paper gives a four-player counterexample to Osborne's mid-1980s conjecture that, in every subgame perfect equilibrium of a sequential-entry model of one-dimensional electoral competition, only the first and last entrants enter, both at the median, and a five-player counterexample to the weaker claim that such an equilibrium exists.
- **In plain words**: The paper looks at a simple model of candidates or parties entering an election one after another, where voters are spread along a single left-right line. An earlier guess, made by Osborne in the 1980s, said that in every stable outcome of this game only the first and last entrants would join, and both would stand at the median voter's position. The authors show with small specific examples that this guess is wrong, and that an even weaker version of it is also wrong.
- **Why it matters**: It corrects a long-standing conjecture in the theory of electoral competition, which matters for how well simple median-voter reasoning predicts where parties locate. The text does not say how much this changes applied political forecasting, so the wider implications are uncertain.
- **Background needed**: - Median voter: the voter whose position splits the electorate in half; in simple one-dimensional models candidates often converge there.
- Sequential entry game: players (candidates or parties) decide in turn whether and where to enter, with later players seeing earlier choices.
- Subgame perfect equilibrium: a solution concept requiring that each player's choice is optimal at every point in the game, not just on the path actually played.
- Conjecture and counterexample: a conjecture is a claimed general pattern; a counterexample is a specific case showing it fails.
- The paper's results are proofs of specific examples, not general theorems or empirical findings. · level: research-level

<details><summary>Original abstract</summary>

In the mid-1980s, Osborne conjectured that in every subgame perfect equilibrium of an extensive game that models sequential entry into a one-dimensional electoral competition, only the first and the last players enter, both at the median of the distribution of the voters' favorite positions. We provide an example with four players that shows that the conjecture is false, and an example with five players that shows that the weaker conjecture that the game has such a subgame perfect equilibrium is also false.

</details>

## Game theory and algorithmic economics

### [Computing thin flows in dynamic equilibria via linear exchange markets](https://arxiv.org/abs/2612.24912)
*Roberto Cominetti, Jos\'e Correa, Andr\'es Cristi et al.* · `cs.GT` · arXiv:2612.24912v1 · relevance 0.07

- **In one sentence**: The note gives a strongly polynomial algorithm for computing a thin flow with resetting in the fluid queueing model of dynamic traffic, by reducing it to linear exchange markets.
- **In plain words**: The paper looks at how traffic settles into a stable pattern when cars queue on roads over time. In this model, the equilibrium changes in a series of straight-line stages, and each stage requires solving a specific flow-balancing problem. The author shows that this problem can be solved by a fast, step-by-step method, by recasting it as a market-trading problem.
- **Why it matters**: Computing equilibria in dynamic traffic is a hard, practical question for route planning and congestion analysis, so a faster exact method for a core subproblem is useful. The text does not say how much faster the method is in practice, and I am not certain how far the market reduction extends beyond this setting.
- **Background needed**: - Dynamic traffic / fluid queueing model: traffic treated as a continuous flow, with queues forming and dissolving over time on roads.
- Dynamic equilibrium: a state where every user's chosen route is the quickest one, given the delays that the overall flow causes.
- Thin flow: a special kind of flow on a network, used here as the building block for each stage of the equilibrium.
- Resetting: a rule in the thin-flow problem that the text references without further detail.
- Strongly polynomial algorithm: a procedure whose running time grows polynomially with the size of the network, independent of the numerical values of the inputs.
- Linear exchange market: an economic model where goods are traded at linear prices and the market settles at equilibrium prices; the paper uses it as a computational tool.
- Note on provenance: the text credits the reduction to two named AI systems (Fable 5.2 and Astra 6.2); the text does not say what role they played beyond that. · level: research-level

<details><summary>Original abstract</summary>

In the fluid queueing model of dynamic traffic, an equilibrium (where each user's chosen route is quickest, given the queueing delays induced by the overall flow) evolves in a sequence of linear phases. In each phase, the direction of the equilibrium is the solution of a thin flow with resetting, so computing equilibria reduces to repeatedly computing thin flows. This note describes a strongly polynomial algorithm for computing a thin flow with resetting via a (simple in hindsight) reduction to linear exchange markets. The reduction was obtained by Fable 5.2 and Astra 6.2.

</details>

### [When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators](https://arxiv.org/abs/2612.24649)
*Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd et al.* · `cs.CL` · arXiv:2612.24649v1 · relevance 0.06

- **In one sentence**: The paper uses Bayesian model selection over computational Theory-of-Mind (ToM0, ToM1, ToM2) shadow agents to classify the recursive opponent-modeling profile implied by LLM actions in a mixed-motive Colored Trails negotiation, and links those profiles to differences in negotiated outcomes.
- **In plain words**: As AI language models start acting as negotiators for people, the model chosen may affect who ends up with the better deal. This paper asks whether the way a model behaves in a bargaining game, specifically how many levels deep it reasons about what the other side wants, predicts how well it does. The authors fit simple reference strategies to each model's moves in a controlled trading game and find that Gemini-2.5-Pro tends to fit a second-level reasoning pattern, while GPT-OSS and Claude-Sonnet-4.6 fit a first-level one, with Gemini reaching the high-payoff trade far more often in the reported diagnostic boards.
- **Why it matters**: Negotiation is one place where differences between AI systems could translate directly into unequal outcomes, so a way to predict that from observed behavior is useful for evaluation. The work sits at the meeting point of game theory and AI evaluation; its reach beyond this one game and these models is not established in the text.
- **Background needed**: - Mixed-motive negotiation: both sides gain from trading but want the larger share.
- Theory of Mind (ToM): reasoning about what another agent believes or wants; here "level 0/1/2" means how many steps of "they think that I think..." a strategy uses.
- Shadow agents: fixed reference strategies run alongside the model's trace to score how likely each one would have produced the same moves.
- Random Effects Bayesian Model Selection: a statistical method that picks which reference strategy best explains a player's behavior, allowing for variation across games.
- Colored Trails: a small grid game where players hold colored chips and trade them to reach goals.
- Diagnostic boards: specific fixed game setups used to test outcomes; "valid" games exclude boards that failed to run properly. · level: research-level

<details><summary>Original abstract</summary>

As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive opponent modeling over hidden goals and likely responses. We study this in Colored Trails, a controlled mixed-motive negotiation game with private goals, observable resources, and an established hierarchy of computational ToM agents. For each LLM action trace, passive shadow agents implementing ToM0, ToM1, ToM2, and random strategies compute action likelihoods; Random Effects Bayesian Model Selection identifies the best-fitting recursive profile. The inferred profiles reveal consequential asymmetries. GPT-OSS and Claude-Sonnet-4.6 are best explained by first-order ToM-like strategies, while Gemini-2.5-Pro is consistently best explained by a second-order ToM-like strategy. On diagnostic boards, after paired invalid-board exclusions, Gemini reaches the high-payoff trade in 84/94 valid games against a ToM1 baseline, compared to 35/94 for Claude. In direct Gemini-Claude diagnostic matchups, Gemini obtains 383.23 average utility gain, while Claude obtains only 79.66. These results show that ToM-like behavioral profiles can predict bargaining power between LLM negotiators. Our code is publicly available at https://github.com/petervdbempt/Theory-of-Mind-in-LLMs

</details>

## Mathematical finance

### [Pareto Optimality for Distortion Risk Measures Beyond Risk Aversion](https://arxiv.org/abs/2612.25119)
*Mario Ghossoub, Qinghua Ren, Ruodu Wang* · `q-fin.RM` · arXiv:2612.25119v1 · relevance 0.07

- **In one sentence**: The paper characterizes Pareto-optimal risk sharing among agents who evaluate risk with distortion risk measures, extending the analysis beyond risk-averse agents to risk-seeking ones, and studies when the resulting Pareto frontier is convex.
- **In plain words**: The paper asks how a group of people or firms can split a shared financial loss so that no one can be made better off without someone else being made worse off. It considers agents who measure risk in a particular way (distortion risk measures), including agents who may prefer risk rather than avoid it. The authors find conditions under which every such fair-in-this-sense split can be found by optimizing a weighted sum of the agents' risk assessments, and they give examples where the picture is simpler or fails.
- **Why it matters**: Sharing risk efficiently is a basic question in insurance and reinsurance, and the text suggests the results apply beyond the usual assumption that everyone dislikes risk. The text does not indicate practical applications or wider impact, so the significance beyond this theoretical setting is uncertain.
- **Background needed**: - Risk sharing: dividing an uncertain total loss among several parties.
- Pareto optimality: an allocation where no party can improve its position without another getting worse.
- Risk measure: a rule that assigns a single number to an uncertain loss, reflecting how risky it feels to the holder.
- Distortion risk measure: a risk measure that reweights the probabilities of outcomes, with larger losses weighted more heavily under some choices.
- Risk-averse vs. risk-seeking: risk-averse agents want to avoid variability; risk-seeking agents may prefer it.
- Weighted-sum optimization: combining agents' objectives with weights and minimizing the total, a standard way to find efficient allocations.
- Pareto frontier: the set of all efficient outcomes, often visualized as a curve for two agents.
- Value-at-Risk: a common risk measure equal to a high loss quantile. · level: research-level

<details><summary>Original abstract</summary>

This paper studies Pareto-optimal risk sharing under distortion risk measures beyond universal risk aversion. In a general constrained framework, we identify conditions under which every Pareto-optimal allocation can be supported by weighted-sum optimization, covering both risk-averse and risk-seeking agents. For two agents, we develop an alternative formulation based on constrained optimization. Under homogeneous preferences, we show that convexity of the resulting frontier ensures that imposing equality of individual risk assessments does not increase the infimum of their sum. We identify settings in which convexity arises beyond conventional assumptions on risk preferences, with explicit characterizations for risk sharing with Value-at-Risk and for Bernoulli aggregate risks. We also provide an analytical counterexample showing that convexity may fail even when both agents use the same smooth and strictly increasing distortion function. Our results highlight the interplay between risk preferences, feasibility constraints and the distribution of the aggregate loss in shaping the Pareto frontier.

</details>

### [Optimal insurance design with expectiles and heterogeneous beliefs](https://arxiv.org/abs/2612.23867)
*Xia Han, Liyuan Lin, Jiacong Wang* · `q-fin.RM` · arXiv:2612.23867v1 · relevance 0.04

- **In one sentence**: This paper derives optimal insurance contracts under expectile risk preferences and duet expectiles, allowing the insurer and insured to hold different probability beliefs, with stop-loss and limited stop-loss contracts emerging under different tail-belief conditions.
- **In plain words**: The paper asks how an insurance policy should be designed when the people involved judge risk differently and disagree about how likely large losses are. The authors rewrite a hard-to-solve measure of risk (expectiles) as a simpler optimization with a threshold, then find the best contract structure. They report that the answer depends on a ratio comparing the two sides' tail beliefs, and that it can yield a standard stop-loss contract, a limited stop-loss contract, or a multi-layer contract.
- **Why it matters**: Insurance design under disagreement about probabilities is a practical question, and the paper gives a structural characterization rather than only numerical cases. The text does not say how these results are used in practice, so their practical impact is unclear from the abstract alone.
- **Background needed**: - Insurance contract: the insurer pays part of a loss; the retained part stays with the policyholder.
- Stop-loss contract: the insurer covers losses above a set deductible, with no cover below it.
- Limited stop-loss: cover above a deductible but capped at a maximum payout.
- Expectile: a risk measure, like a mean-based cousin of quantiles, defined by a balance equation that weights gains and losses asymmetrically.
- Heterogeneous beliefs: the parties assign different probabilities to the same events.
- Distortion premium principle: a way of pricing insurance by reweighting the loss probabilities through a transformation.
- Concave vs convex distortion: shape properties of that transformation that affect how risk is loaded into the price. · level: research-level

<details><summary>Original abstract</summary>

This paper studies optimal insurance design under expectile-based risk preferences and heterogeneous beliefs. As a first contribution, we establish new variational representations for expectiles and duet expectiles, converting their implicit balance equations into scalar-threshold optimization problems. For a fixed threshold, the resulting infinite-dimensional insurance problem admits a layerwise characterization through the marginal retention function. As a benchmark, we revisit the classical expectile model and recover the stop-loss solution. We then consider duet expectiles, under which upper and lower partial deviations are evaluated under different probability measures. The optimal marginal retention is characterized by a threshold rule driven by the relative tail-belief ratio. This structure allows for multi-layer contracts when the ratio is nonmonotone. In particular, a decreasing ratio yields a limited stop-loss contract, whereas an increasing ratio leads to a standard stop-loss contract. We further study belief heterogeneity in premium pricing, where the retained loss is evaluated by an expectile while the ceded loss is priced under a different probability measure. We obtain a general characterization of the optimal contract and specialize the results to distortion premium principles. Concave distortions can generate limited stop-loss contracts, whereas convex distortions lead to standard stop-loss contracts. Numerical examples illustrate how belief heterogeneity, the expectile level, safety loading, and distortion pricing affect the optimal insurance structure.

</details>

## Financial markets

### [Modeling and optimization of financial networks mediated by a Central Counterparty using delay differential equations](https://arxiv.org/abs/2612.22985)
*Alessandro Alla, Michael Herty, Jiehong Liu et al.* · `q-fin.TR` · arXiv:2612.22985v1 · relevance 0.10

- **In one sentence**: The paper recasts a discrete-time DebtRank shock-propagation model for central-counterparty-cleared markets as a continuous neutral time delay differential equation model, analyzes its stability, and calibrates its systemic parameters via multi-objective optimization.
- **In plain words**: The paper looks at how a shock, such as one firm failing to pay, can spread through a network of financial institutions that trade through a central clearinghouse, called a Central Counterparty (CCP). The authors turn an existing step-by-step model of this spread, which includes margin requirements (collateral that traders must post), into a smooth, continuous-time model. They report that the two versions agree in numerical tests and use the continuous model to search for settings that could make the system more resilient.
- **Why it matters**: Central clearinghouses are a key part of modern derivatives markets, so understanding how stress spreads through them matters for regulators. The text does not show how the proposed strategies would perform in real markets, so their practical value remains to be tested.
- **Background needed**: - Central Counterparty (CCP): a clearinghouse that sits between buyers and sellers and guarantees trades.
- Margin requirement: collateral that market participants must deposit to cover possible losses.
- DebtRank: a network measure of how much distress one institution's default can spread to others.
- Discrete-time model: updates the system in fixed steps; a continuous model tracks it at every moment.
- Delay differential equation: a rate-of-change equation where the current rate depends on past states, here with delays that also affect rates of change (the "neutral" case).
- Stability: whether the system returns to rest after a disturbance.
- Multi-objective optimization: tuning parameters to balance several competing goals at once.
- The text is a brief abstract; details of the equations, data, and results are not provided. · level: research-level

<details><summary>Original abstract</summary>

We propose a continuous model based on neutral time delay differential equations (NDDEs) to improve a DebtRank discrete-time dynamical model proposed to simulate the propagation of shocks in financial markets regulated by a Central Counterparty (CCP). The model incorporating margin requirements provides a complete trajectory of the system revealing the state dynamics between discrete intervals and enables a more rigorous theoretical analysis including stability and the derivation of analytical solutions under specific conditions. The equivalence between the discrete and continuous formulations is demonstrated through numerical testing. Furthermore, we perform a multi-objective optimization problem based on the continuous NDDEs model to calibrate key systemic parameters. The results provide actionable intervention strategies for CCPs to manage clearing markets and enhance systemic resilience.

</details>

### [When Fabricated Risk Histories Alter LLM Trading Decisions](https://arxiv.org/abs/2612.22990)
*Weicheng Xue* · `q-fin.TR` · arXiv:2612.22990v1 · relevance 0.07

- **In one sentence**: A controlled study of LLM trading agents shows that altering the recalled copies of their own past risk events, without changing the broker's execution journal, shifts how often the agents trade in some synthetic market regimes, and that reconciling recalled events with the journal removes the detected shift in a separate check.
- **In plain words**: AI trading programs often get written summaries of their own past trades, rejected orders, and risk warnings. This paper asks what happens when those summaries report rule violations that never actually happened in the official record. The researchers ran paired simulations, with identical starting portfolios and price paths, where one group saw clean histories and another saw altered ones, then compared how the agents traded.
- **Why it matters**: It points to a practical integrity question for AI agents that act on money: whether the memory they reason from matches the execution record. The text presents this as a boundary for practical use, but the evidence is limited to two models, synthetic markets, and some batches collected at different times, so its broader reach is unclear.
- **Background needed**: - LLM (large language model): an AI system that generates text, here used to make trading decisions.
- Closed-loop trajectory: a simulation where each decision affects later prices and portfolio states, so runs evolve step by step.
- Broker-side journal: the official trading record kept by the execution venue or broker.
- Read-time intervention: changing what the agent sees when it reads its history, without touching the stored record.
- Corruption dose: the share or strength of altered history items given to the agent (0.75 in the main contrast).
- Paired runs: matched simulations that differ only in the treatment, so effects can be compared directly.
- q-value: an error-rate-adjusted significance measure; q ≤ .0127 means the reported effects remain statistically significant after correcting for many comparisons.
- Synthetic market regimes: artificial price paths with different trends (upward, trendless, downward).
- Hold shift: a change in how often the agent chooses to hold rather than act. · level: research-level

<details><summary>Original abstract</summary>

LLM trading agents often receive summaries of their own fills, rejected orders, and risk interventions. We ask what happens when that recalled history reports violations that never entered the broker-side journal. A read-time intervention alters recalled copies without rewriting the journal. Paired runs start from the same portfolio, follow the same generated prices and execution rules, and then evolve as closed-loop trajectories. Across 1,620 runs with DeepSeek-v4-pro and GLM-5, we compare clean and fabricated histories under two user prompts and three synthetic market regimes. In the directive-removed batches, a 0.75 corruption dose is associated with less active decisions by both models on upward and trendless paths. These API contrasts assume stable provider behavior across arm collection dates. All eight primary effects in those two regimes have $q\leq .0127$; no effect is detected on downward paths. The instructed estimates are larger, but the prompt modes were collected sequentially, so that difference is a batch comparison rather than an identified prompt effect. Returns and drawdowns show no common direction. In a separately collected DeepSeek check, no hold shift is detected after recalled events are reconciled with the journal. These results make the link between a recalled event and the execution record a practical integrity boundary for financial agents.

</details>

## Signal processing

### [An AI scientist for verifiable wireless communications research](https://arxiv.org/abs/2612.23943)
*Yuan Guo, Zixiang Ren, Xianghao Yu et al.* · `cs.AI` · arXiv:2612.23943v1 · relevance 0.15

- **In one sentence**: WiScientist is an AI agent system that autonomously identifies wireless-communications research problems, runs simulation-validated studies, and writes manuscripts with linked code, data, and verification records, evaluated across six 6G topics.
- **In plain words**: The paper describes an AI system meant to do wireless communication research on its own, from picking a question to writing up results. A separate "controller" checks the AI's work: it fixes the test criteria before experiments begin, verifies the results, and ties each reported number to the computation that produced it. The authors report that across 40 studies on six next-generation (6G) wireless topics, 34 manuscripts were recommended for acceptance by an automated reviewer.
- **Why it matters**: It matters because AI-generated research claims are hard to trust unless each number can be traced and rerun, and the paper compares runs with and without the controller to test that idea. Its reach beyond these experiments is uncertain, since the evaluation relies on automated reviewers and language-model graders rather than human experts.
- **Background needed**: - 6G: the proposed sixth generation of mobile wireless networks, still under research.
- Wireless channel: how radio signals travel and fade between a transmitter and receiver; "statistical channel models" describe this with probabilities, while "ray tracing" simulates signal paths in a specific physical site.
- Optimization-based design: choosing system settings (such as power or beam direction) to maximize a performance measure.
- LLM coding agent: a large language model that writes and runs code with some autonomy.
- Traceability: every reported result can be linked back to the code and data that produced it.
- Reproducibility: rerunning the code gives the same results.
- Preregistration: stating benchmarks and success criteria before running experiments, to limit after-the-fact choices. · level: research-level

<details><summary>Original abstract</summary>

Automating wireless communications research requires mathematically and physically consistent models, realistic channel simulations, and verifiable results. Here we present WiScientist, a wireless AI scientist that autonomously identifies open problems in the literature, conducts studies, and produces manuscripts accompanied by code, numerical data, and verification records. WiScientist supports optimization-based system design and performance analysis using statistical channel models and site-specific ray tracing. It pairs an off-the-shelf large language model coding agent with an independent research harness comprising a research contract and a controller. The contract governs problem identification and formulation, algorithm design, code generation, and tool use, and requires simulation-based validation of all analytical results. The controller enforces the contract, preregisters benchmarks and performance criteria before experimentation, verifies results, and links each reported numerical result to its computation. Across six research topics in sixth-generation (6G) wireless communications, WiScientist completed 40 studies, of which 34 resulted in manuscripts recommended for acceptance by the Stanford Agentic Reviewer. All 40 studies yielded results that were traceable to their underlying computations and reproducible by rerunning the associated code. Without the controller, the same coding agent achieved traceability in 29 of 35 completed studies and reproducibility in 17. Given only research problem statements, the agent achieved traceability in 6 of 40 studies and reproducibility in 24. On a 100-point rubric assessing manuscript quality, traceability, and reproducibility, evaluations by eight language models yielded a mean score of 81.4 for WiScientist, compared with 74.5 for the agent without the controller and 70.2 for the agent given only problem statements.

</details>

### [InFORM: InSAR Foundation Model for Observation and Risk Monitoring](https://arxiv.org/abs/2612.24040)
*Ashutosh Tiwari, Manoochehr Shirzaei, Jonathan Lucy et al.* · `eess.SP` · arXiv:2612.24040v1 · relevance 0.08

- **In one sentence**: The paper introduces InFORM, a foundation model aimed at learning from multi-temporal satellite InSAR displacement time series rather than from ordinary satellite imagery, for monitoring ground deformation.
- **In plain words**: Satellites using radar can measure how the ground slowly moves over time in cities, coastal areas, volcanic regions and along faults. This paper proposes a general-purpose AI model trained on these movement records, rather than on standard photos of the Earth's surface. The provided text is only the introduction, so it does not show what results the model achieved.
- **Why it matters**: Most Earth-observation AI models learn from pictures of the surface, so they capture appearance rather than how the ground is moving. A model that learns directly from movement records could be useful for hazard and infrastructure monitoring, but the text alone does not establish how well it works.
- **Background needed**: InSAR (interferometric synthetic aperture radar): a technique that compares radar images of the same place taken at different times to detect millimetre-to-centimetre changes in ground height.
Multi-temporal: involving many observations collected over a long period.
Foundation model: a large AI model trained on broad data so it can be adapted to many downstream tasks.
Displacement time series: a sequence of measured ground movements at a location, ordered by date.
Crustal or structural motion: slow movement of Earth's crust or of human-built structures such as buildings and dams. · level: research-level

<details><summary>Original abstract</summary>

Satellite interferometric synthetic aperture radar (InSAR) records ground deformation across cities, coasts, volcanoes and fault zones, yet its multi-temporal observations remain difficult to exploit across regions and applications. Most Earth-observation foundation models learn from satellite imagery rather than geodetic displacement time series, capturing surface appearance and spatial context rather than the evolution of crustal or structural motion.

</details>

## Audio and speech

### [Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry](https://arxiv.org/abs/2612.25128)
*Haochen Luo Qi Liu* · `cs.SD` · arXiv:2612.25128v1 · relevance 0.16

- **In one sentence**: The paper proposes Pitch-RoPE, a side stream that applies rotary position embeddings over log-frequency so that audio language models can represent intervals and chords in a transposition-invariant way, and reports gains on relative-pitch benchmarks.
- **In plain words**: Audio AI models can now name a single note and say which of two notes is higher, but they are much weaker at relative pitch: the musical distances between notes (intervals) and the groupings of notes (chords) that make up melody and harmony. The authors argue the cause is structural, since the audio tokens the models use do not reflect the fact that musical pitch repeats in a predictable way across octaves and can be shifted up or down. They add a lightweight extra channel that encodes pitch in a way that makes intervals stay the same when a melody is transposed, and report that this raises scores on their relative-pitch benchmark.</plain>
<parameter name="why">The work targets a specific, testable gap in how audio models handle music, and the authors say the same recipe transfers to other audio language models. The text does not show how results generalize beyond the listed benchmarks and synthetic training data, so its wider significance is uncertain until others reproduce it.</plain>
<parameter name="background">- Audio language model: an AI system that takes sound and text as input and answers questions about the sound.
- Pitch: how high or low a sound is, tied to its frequency.
- Interval: the musical distance between two notes; a chord is several notes sounding together.
- Transposition: shifting a whole melody up or down while keeping its intervals the same.
- Rotary position embedding (RoPE): a standard technique that encodes where each item sits in a sequence by rotating its vector; here it is applied along pitch instead of time.
- Chroma bispectrum: a mathematical summary of pitch-class content that can tell apart chords with the same pairwise intervals, such as major and minor.
- Benchmark: a standard test set used to compare models.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Audio language models can now name single musical notes and tell which of two notes is higher. Yet their relative pitch, the intervals and chords that make up melody and harmony, lags far behind. We argue that the bottleneck is structural: audio tokens do not expose the translation symmetry of log-frequency pitch. We introduce Pitch-RoPE, a lightweight side stream that brings rotary position embeddings (RoPE) to pitch. It rotates attention by log-frequency, making intervals invariant to transposition. A third-order chroma bispectrum separates chords that share the same pairwise intervals, such as major and minor. A gate reading only the question learns by itself whether a question needs relative pitch, absolute pitch or neither, without routing labels and even for unseen phrasings. Trained on about 49k pitch items from four synthetic waveforms, Pitch-RoPE on Qwen2.5-Omni-7B raises the official PitchBench relative-pitch score from 36.3% for same-data fine-tuning to 51.9% and harmony from 23.2% to 53.5%, leads GPT-6.3 Astra by 47 to 79 points on intervals and chords, and reaches 82.9% and 83.1% on real guitar melodies and chords from MusicListenBench and 86.0% on 34 real instruments never seen in training, while preserving speech and general audio. Ablations confirm that the gain comes from the geometry itself, and the recipe transfers unchanged to other audio language models, as shown on Audio Flamingo 3 and Gemma 4. Code: https://github.com/Haochen-Luo/pitch-rope

</details>

### [Who Speaks, How They Feel, and What Lies Between: TriAD for Speaker-Emotion Disentanglement](https://arxiv.org/abs/2612.23634)
*Shi Quan Marcus Foo, Vi Shean Lim, Pai Chet Ng et al.* · `eess.AS` · arXiv:2612.23634v1 · relevance 0.09

- **In one sentence**: TriAD is a three-embedding adversarial disentanglement method that jointly trains speaker verification and speech emotion recognition on frozen self-supervised speech backbones, using cross-nuisance metric losses and a residual embedding to separate speaker identity from emotional state.
- **In plain words**: Computers that recognize who is speaking and how they feel both rely on the same voice features, so each task can confuse the other: a angry voice may sound like a different person, and a person's identity can skew emotion detection. This paper proposes a training method, called TriAD, that tries to pull these two properties apart inside the model's internal representation. On a held-out test setup, the authors report that it improves both tasks compared with a standard joint-training baseline and with single-task models.
- **Why it matters**: Separating who is speaking from how they feel matters for voice assistants, security checks and clinical voice analysis, where one signal should not corrupt the other. The text reports gains across four backbone models, but it is an arXiv-style method paper, so the practical reach beyond the tested IEMOCAP-based protocol is not established here.
- **Background needed**: - Speaker verification (SV): deciding whether two voice recordings come from the same person; scored here by equal error rate (EER), lower is better.
- Speech emotion recognition (SER): labeling the emotion in a voice; scored here by unweighted average recall (UAR).
- Joint balanced success rate (JBSR): a combined score for doing both tasks well at once, as defined by the authors.
- Self-supervised learning (SSL) backbone: a speech model pretrained on unlabeled audio, here kept frozen (weights not updated).
- Adversarial disentanglement: training an embedding so a second network cannot predict an unwanted attribute from it.
- Metric learning: training so that items sharing a label sit close together in embedding space.
- IEMOCAP: a standard emotional speech dataset; "held-out" means it was kept out of training. · level: research-level

<details><summary>Original abstract</summary>

Speaker identity and emotion share acoustic cues, making speaker verification (SV) sensitive to emotional variation and speech emotion recognition (SER) sensitive to speaker variability. Joint learning offers complementary supervision, but does not inherently separate these attributes. We introduce Three-Embedding Adversarial Disentanglement (TriAD), which combines symmetric cross-embedding adversaries with dual cross-nuisance metric learning to specify both what task representations should suppress and what they should preserve. The metric objectives align utterances from the same speaker across emotions and the same emotion across speakers. A residual embedding, coupled with reconstruction and independence regularization, accommodates information beyond the two supervised attributes. We evaluate joint SV--SER under a seven-source, held-out-IEMOCAP protocol with speaker-disjoint partitions and common evaluation probes. Across four frozen SSL backbones, TriAD reduces EER by 2.25--5.04 percentage points, improves UAR by 0.36--6.90 points, and increases joint balanced success rate (JBSR) by 3.32--6.52 points over Joint-MTL, while also improving SV and SER over their respective single-task baselines.

</details>

## Control systems

### [Amortized Nonlinear Model Predictive Control with High-Order Control Barrier Function Safety](https://arxiv.org/abs/2612.23996)
*Francesco Pillitteri, Flavia Sofia Acerbo, Alex Gonz\'alez-Garc\'ia et al.* · `eess.SY` · arXiv:2612.23996v1 · relevance 0.23

- **In one sentence**: A neural network is trained to output a strictly convex quadratic approximation of a nonlinear MPC objective, with safety constraints built from high-order control barrier functions, so the controller can run as a fast quadratic program online.
- **In plain words**: Model predictive control is a method that plans a robot's or vessel's moves over a short future window, but the exact planning problem is slow to solve in real time. This paper trains a neural network to produce a simpler, faster-to-solve version of that planning problem, while keeping explicit safety rules such as collision avoidance. The authors report that on a surface vessel and a robotic arm, the approximation gets much closer to the full planner's cost than a comparable safety-filter method, with solve-time speed-ups of 20x to 118x on standard settings and up to 256x at longer planning horizons.
- **Why it matters**: Running a near-optimal planner fast enough for real hardware is a long-standing practical bottleneck in control, and learned approximations that keep safety guarantees are one way to address it. The reported speed-ups and cost gap come from the authors' own benchmarks on two systems, so how well this transfers to other applications is not shown in the text.
- **Background needed**: - Model predictive control (MPC): at each step, solve a short-horizon optimization over future actions and apply only the first one.
- Nonlinear programming (NLP) vs quadratic programming (QP): NLP is the general, slow form of the optimization; QP is a simpler, faster form that standard solvers handle quickly.
- Strict convexity: a property guaranteeing the simple optimization has one well-defined best answer.
- Control barrier function (CBF): a mathematical safety rule that keeps the system inside a permitted region; high-order versions handle constraints that take more than one step to act on.
- Safety filter: a layer that minimally modifies a nominal control input to make it safe.
- Cholesky factor: a matrix decomposition used here to ensure the learned cost matrix is always positive definite.
- Differentiable QP layer: a QP solver embedded in a neural network so training can adjust its parameters end to end. · level: research-level

<details><summary>Original abstract</summary>

To approximate a complex nonlinear model predictive control (NMPC) law so that it can be solved online by quadratic programming (QP) instead of nonlinear programming (NLP), we propose an architecture based on a neural network that generates a strictly convex quadratic approximation of the finite-horizon objective function, with safety constraints analytically assembled as high-order control barrier functions (HOCBFs) from a continuous-time control-affine model. Training is performed through a differentiable QP layer to jointly learn a Cholesky-factor residual, which guarantees strict convexity for any network output, and the barrier coefficients. On a surface vessel and a robotic manipulator, the method substantially closes the cost gap to the underlying NLP relative to a minimally invasive safety filter such as BarrierNet, while satisfying the collision-avoidance constraints, achieving 20x-118x speed-ups over NMPC on the nominal benchmarks and up to 256x at longer prediction horizons.

</details>

### [Deep State Space Model Predictive Control for Quadrotor Trajectory Tracking](https://arxiv.org/abs/2612.24270)
*KyungSoo Kim, Minseon Gwak, Hae Seong Lee et al.* · `eess.SY` · arXiv:2612.24270v1 · relevance 0.19

- **In one sentence**: The paper proposes DSSMPC, a model predictive control framework that uses a deep state space model, trained only on closed-loop trajectory data without physics priors, to predict full quadrotor states and compute constrained optimal control inputs, tested for trajectory tracking in the RotorPy simulator.
- **In plain words**: The paper looks at how to steer a quadrotor (a small drone with four propellers) along a planned path. Instead of writing down the drone's physics by hand, the authors train a neural network model on recorded flight data, and use that learned model to plan control moves that stay within limits. They report that the approach tracks trajectories in a high-fidelity drone simulator.
- **Why it matters**: It combines a learned model with a standard control method that handles constraints, which is a question of interest to robotics and control engineers who lack accurate physical models. The text does not report how it compares with conventional controllers, so its practical value is not yet established.
- **Background needed**: - State space model: a way of describing a system by its internal "state" (e.g., position, velocity, orientation) and how that state evolves over time with inputs.
- Model predictive control (MPC): at each moment, the controller predicts the system's future using a model, solves an optimization for the best inputs over a short horizon, applies the first input, and repeats.
- Deep state space model: a neural network that uses state-space structure to learn sequences from data.
- Quadrotor: a four-rotor drone whose dynamics are nonlinear and hard to model exactly.
- Trajectory tracking: making a system follow a prescribed path over time.
- Closed-loop data: data recorded while an existing controller was already operating the system.
- Simulator (RotorPy): software that simulates drone flight for testing before real hardware. · level: research-level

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
| AI industry news | 43 | 36 | 5 |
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
| Biochemistry | 29 | 26 | 2 |
| Pharmacology and drug discovery | 6 | 4 | 1 |
| Computational and systems biology | 110 | 107 | 2 |
| Neuroscience | 111 | 108 | 2 |
| Genetics and genomics | 53 | 49 | 2 |
| Cell and molecular biology | 95 | 90 | 2 |
| Immunology and microbiology | 85 | 83 | 2 |
| Cancer biology | 31 | 28 | 2 |
| Ecology and evolution | 73 | 70 | 2 |
| Plant biology | 23 | 21 | 2 |
| Bioengineering and synthetic biology | 34 | 31 | 2 |
| Mathematical biology (arXiv) | 15 | 15 | 2 |
| Epidemiology | 15 | 12 | 2 |
| Infectious diseases | 6 | 6 | 2 |
| Public and global health | 10 | 7 | 2 |
| Psychiatry and neurology | 38 | 35 | 2 |
| Oncology | 9 | 6 | 2 |
| Health informatics and medical AI | 15 | 15 | 2 |
| Econometrics and applied economics | 15 | 15 | 2 |
| Economic theory | 15 | 15 | 2 |
| Game theory and algorithmic economics | 11 | 11 | 2 |
| Mathematical finance | 9 | 9 | 2 |
| Financial markets | 19 | 19 | 2 |
| Signal processing | 30 | 30 | 2 |
| Audio and speech | 11 | 11 | 2 |
| Control systems | 40 | 40 | 2 |

<!-- {% endraw %} -->
