# Research digest · 2026-12-16
<!-- {% raw %} -->

New papers posted from about 2026-12-15 to 2026-12-16 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Lean Mean Tracing Machines: Continuous Validation of the Confidential Consortium Framework](https://arxiv.org/abs/2612.24719)** (Systems and networking): The paper looks at how to check that a complex system for running trusted cloud applications actually behaves correctly, especially when many computers coordinate and some fail. The authors wrote mathematical descriptions of the system's protocols in the Lean proof language, used AI agents to produce machine-checked proofs of key properties, and compared recorded runs of the real code against those descriptions. They report that proofs took a couple of hours to generate and minutes to repair, and that the work found seven implementation bugs that earlier verification had missed.
- **[Counting elliptic curves over Q by conductor](https://arxiv.org/abs/2612.24983)** (Number theory): The paper asks how many elliptic curves (a specific family of smooth curves defined by polynomial equations, used throughout number theory) have a given "conductor," a whole-number measure of how arithmetically complicated the curve is, below some size X. The author observes that a recently announced proof of a known inequality in Diophantine geometry implies a formula for this count, with a main term proportional to X to the power 5/6. The text gives the formula and its error bound but does not discuss numerical checks.
- **[CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation](https://arxiv.org/abs/2612.23656)** (Reinforcement learning): The paper looks at how a learning system can get better at a task where it has little data, by borrowing recorded experience from a related setting where things work somewhat differently. Mixing the two sets of data naively can mislead the learner, so the authors propose a method, CrossDICE, that builds the needed corrections directly into the learning goal rather than adding separate fixes. They report that it outperforms existing methods across a range of benchmark tests.

## Probability

### [A Necessary Stochastic Maximum Principle for Coupled Forward-Backward Stochastic Differential Equations with Semi-Markovian Switching](https://arxiv.org/abs/2612.23616)
*Hailing Dong, Yuanzhuo Song, Chuoyuan Tang* · `math.OC` · arXiv:2612.23616v1 · relevance 0.24

- **In one sentence**: Derives a necessary stochastic maximum principle for coupled forward-backward SDEs driven by a finite-state semi-Markov switching process with a convex control domain, including new semimartingale decompositions, a martingale representation theorem, and well-posedness of the resulting BSDE.
- **In plain words**: This paper is about optimal decision-making in random systems whose behavior switches between a finite set of states, where the waiting time in each state can depend on where the system goes next. The authors prove a necessary condition that any optimal control strategy must satisfy for such systems, and they build the probability tools needed to do so. Those tools include a way to write the switching process as a random drift plus a fluctuating part, and a way to represent randomness using only the switching process and an independent Brownian motion.
- **Why it matters**: Optimal control of systems with random switching appears in areas such as finance, insurance and reliability, so a general necessary condition for optimality is a useful theoretical step. The text does not describe applications or numerical examples, so its practical reach is unclear from this abstract alone.
- **Background needed**: - Stochastic differential equation (SDE): a differential equation with a random noise term, usually driven by Brownian motion (a continuous random wiggle).
- Forward-backward SDE (FBSDE): a pair of coupled equations, one run forward in time and one run backward from a terminal condition.
- Stochastic maximum principle: a necessary optimality condition for choosing a control to minimize or maximize an expected payoff in a random system.
- Semi-Markov process: a state-switching process where the time spent in each state can have any distribution, and the next state may depend on that holding time.
- Markov renewal process: the mathematical framework that generates the jump times and next states of a semi-Markov process.
- Semimartingale decomposition: writing a random process as a predictable drift plus a martingale (a fair-game fluctuation).
- Martingale representation theorem: a statement that every suitable random quantity can be written as an integral against the underlying noise sources.
- Filtration: the record of information available up to each time.
- Well-posedness: the equation has a solution, and that solution is unique and depends stably on the inputs. · level: research-level

<details><summary>Original abstract</summary>

This paper establishes a necessary stochastic maximum principle for coupled forward-backward stochastic differential equations with finite-state semi-Markov switching and a convex control domain. The switching process is constructed from a Markov renewal process with a general kernel, allowing dependence between the holding time and the next state conditional on the current state. New semimartingale decompositions of the semi-Markov process and its transition-counting processes are derived. A martingale representation theorem under the filtration jointly generated by the semi-Markov process and an independent Brownian motion is given by these compensated counting processes. This representation enables a standard formulation of backward stochastic differential equations in this filtration, for which well-posedness is established. These results provide the foundation for the variational analysis underlying the necessary stochastic maximum principle.

</details>

### [Mean-field limits and fluctuations for nonlinear Hawkes systems with intensity-dependent class switching](https://arxiv.org/abs/2612.24447)
*Linyu Bai, Yujie Ma, Qingshan Yang* · `math.PR` · arXiv:2612.24447v1 · relevance 0.18

- **In one sentence**: The paper proves a mean-field limit, propagation of chaos, and a functional central limit theorem for nonlinear Hawkes processes whose particles switch among finitely many classes at rates that depend on their event intensity, with the Gaussian limit solving a linear stochastic Volterra equation.
- **In plain words**: The paper studies a large system of interacting particles that each produce random events, like people posting messages that trigger further posts. Each particle also belongs to one of a few hidden categories that can change over time, and how fast it changes depends on how active it currently is. The authors show that, for large systems, the behaviour settles into a predictable average pattern, and they describe the random fluctuations around that average as a Gaussian process.
- **Why it matters**: Hawkes processes are widely used to model self-exciting event data such as social media activity, and the paper's extension lets hidden user types respond to activity. The text also reports an application to MathOverflow data and says dynamic class membership has predictive value, though the strength of that result is not detailed in the abstract.
- **Background needed**: - Hawkes process: a random event process where each event temporarily raises the chance of further events.
- Intensity: the instantaneous rate at which events are expected to occur.
- Mean-field limit: the large-population approximation where each particle behaves like an average of the whole system.
- Propagation of chaos: the property that, in large systems, particles become approximately independent of one another.
- Functional central limit theorem: a result saying that random fluctuations, viewed over time, converge to a Gaussian (bell-curve) random process.
- Volterra equation: an equation in which the present value depends on an integral of past values, used here to describe the fluctuations.
- Resolvent: a kernel-based tool for solving such equations. · level: research-level

<details><summary>Original abstract</summary>

We study mean-field interacting nonlinear Hawkes processes in which each particle carries a latent class taking values in a finite set. Class-transition rates depend on the particle's event intensity, while the current class modulates the baseline input and the classes of both interacting particles at past event times determine the interaction weights. Under suitable regularity assumptions, we establish a unique self-consistent mean-field limit, quantitative propagation of chaos and convergence of the joint empirical path measure. Our main result is a functional central limit theorem for class-specific empirical mean counts. The limiting Gaussian process solves a linear stochastic Volterra equation. Using a backward value functional, we identify the additional kernel term arising from the response of class switching to intensity perturbations and derive an explicit resolvent representation. Numerical experiments and an application to MathOverflow illustrate the theoretical approximations and the predictive value of dynamic class membership.

</details>

## Differential geometry

### [Homogeneous Lorentzian four-manifolds and Lie groups](https://arxiv.org/abs/2612.24917)
*E. Garc\'ia-R\'io, I. Guti\'errez-Rodr\'iguez, R. Rodr\'iguez-Gigirey et al.* · `math.DG` · arXiv:2612.24917v1 · relevance 0.26

- **In one sentence**: The paper classifies four-dimensional homogeneous Lorentzian manifolds, showing each is locally symmetric, a Lorentzian Lie group, a homogeneous plane wave, or a non-reductive homogeneous space, and uses this to finish classifying non-trivial conformally Einstein ones.
- **In plain words**: The paper studies curved four-dimensional spaces (one time and three space directions, as in general relativity) that look the same at every point. It shows that every such space falls into one of a few known families. It then uses this list to complete a classification of which of these spaces can be rescaled to become Einstein spaces.
- **Why it matters**: The result gives a complete list for a basic class of spacetimes, which is useful for checking geometric claims in relativity. The text does not say more about wider applications, so the broader significance is uncertain from this summary alone.
- **Background needed**: - Manifold: a curved space that locally looks like flat space.
- Lorentzian metric: a way of measuring distance with one time direction and three space directions, as in spacetime.
- Homogeneous: the geometry is the same at every point, so symmetries move any point to any other.
- Locally symmetric: the curvature does not change from point to point.
- Lie group: a continuous group of symmetries, such as rotations, with a smooth structure.
- Plane wave: a special spacetime model of a wave-like gravitational background.
- Conformally Einstein: the metric can be rescaled by a smooth factor so the result satisfies Einstein's field equations in vacuum-like form.
- Non-reductive homogeneous space: a symmetric-type structure where the symmetry group does not split cleanly into a part fixing a point and a complementary part. · level: research-level

<details><summary>Original abstract</summary>

We show that every four-dimensional homogeneous Lorentzian manifold is either locally symmetric or locally isometric to a Lorentzian Lie group, a homogeneous plane wave or a non-reductive homogeneous space. As an application, we complete the classification of non-trivial conformally Einstein homogeneous Lorentzian four-manifolds.

</details>

### [A sandbox for infinite dimensional Riemannian geometry](https://arxiv.org/abs/2612.24465)
*Sylvain Arguillere, Martin Bauer, Sadashige Ishida et al.* · `math.DG` · arXiv:2612.24465v1 · relevance 0.20

- **In one sentence**: The paper introduces a family of diagonal Sobolev metrics on Sobolev sequence spaces, inspired by a metric of Magnani and Tiberio, as a simple testbed for studying geodesics, geodesic distance and curvature in infinite-dimensional Riemannian geometry.
- **In plain words**: Mathematicians often want to know how shapes or curves can be measured and compared when they live in spaces with infinitely many dimensions. Many surprising effects in this setting have so far only appeared in complicated, scattered examples. This paper builds a deliberately simple model, a "sandbox," in which these effects can be studied side by side and their connections seen clearly.
- **Why it matters**: Infinite-dimensional geometry underlies some modern work on shape analysis and function spaces, where the usual finite-dimensional intuition can fail. The text only describes the framework itself, so its direct applications and impact are not stated and remain uncertain.
- **Background needed**: - Riemannian metric: a rule for measuring lengths and angles on a smooth space, which defines geodesics (shortest paths) and curvature.
- Geodesic distance: the length of the shortest path between two points under such a rule.
- Infinite-dimensional space: a space needing infinitely many coordinates to describe a point, such as a space of functions or sequences.
- Sobolev space: a space of functions whose smoothness is measured by how their derivatives behave; a Sobolev sequence space is a sequence version of this idea.
- Diagonal metric: a measurement rule that treats each coordinate separately, which makes calculations much simpler. · level: research-level

<details><summary>Original abstract</summary>

Many phenomena that distinguish infinite-dimensional Riemannian geometry from the finite-dimensional theory are known only through technically involved examples spread across different settings. This article presents a simple sandbox in which these phenomena can be studied in a unified manner. Inspired by a Riemannian metric introduced by Magnani and Tiberio, we introduce a family of diagonal Sobolev metrics on Sobolev sequence spaces. This family is sufficiently general to model different behaviors of geodesics, geodesic distance, and curvature. The central motivation of this article is not the study of a particular geometry tied to a specific application but the introduction of a simple framework for investigating these phenomena, making their relations to one another transparent.

</details>

## Partial differential equations

### [Dispersion for the wave equation outside a general strictly convex obstacle in R^3 - with Dirichlet or Neumann boundary conditions](https://arxiv.org/abs/2612.24927)
*Oana Ivanovici* · `math.AP` · arXiv:2612.24927v1 · relevance 0.20

- **In one sentence**: The paper proves frequency-localized dispersive (pointwise decay) estimates for the 3D wave equation outside a smooth strictly convex obstacle, for Dirichlet boundary conditions, and a free-space dispersive estimate for Neumann boundary conditions, yielding loss-free global Strichartz estimates for Neumann waves.
- **In plain words**: This paper studies how waves, like sound or light, spread out and fade as they travel through space around a solid, smooth, rounded object (a convex obstacle). The authors prove a bound on how quickly the wave's size drops at any two points and at all times, which earlier work had left open. They also show that, when the surface is treated with the Neumann condition, the same kind of decay holds in free space, which gives sharper control of the waves.
- **Why it matters**: Dispersive decay bounds are the basic tools for showing that solutions to wave equations are well behaved, and Strichartz estimates built from them are used in nonlinear wave analysis. The text does not say what applications beyond this are intended, so the wider significance is uncertain.
- **Background needed**: - Wave equation: a PDE describing how disturbances propagate in time and space.
- Obstacle problem: waves in the region outside a solid body, which bounces and bends around it.
- Strictly convex: the obstacle is rounded everywhere, with no flat faces or concave dents.
- Dirichlet / Neumann boundary conditions: rules fixing either the wave's value or its normal derivative on the obstacle's surface.
- Dispersive estimate: a bound showing that the wave's amplitude decays over time, as a pointwise size bound.
- Strichartz estimate: an integrated bound on the wave's size in space-time, used to control solutions in nonlinear problems.
- Frequency localization: restricting attention to waves of a particular oscillation rate.
- Critical line 1/p + 1/q = 1/2: a specific range of exponent pairs in the Strichartz estimates. · level: research-level

<details><summary>Original abstract</summary>

We consider the wave equation outside a smooth strictly convex obstacle in dimension three. The Strichartz estimates of Smith and Sogge for the Dirichlet problem left open the question of pointwise decay in this setting. We prove the frequency-localized estimate uniformly in the source and observation points and for all times. We also obtain the free-space dispersive estimate for the Neumann problem. For Neumann waves this yields global Strichartz estimates without loss, including all finite pairs on the critical line 1/p+1/q=1/2.

</details>

### [An Elementary Derivation of the Fundamental Solution of the Wave Equation in All Dimensions](https://arxiv.org/abs/2612.23578)
*Ming Yang, Xiao-Liu Wang* · `math.AP` · arXiv:2612.23578v1 · relevance 0.15

- **In one sentence**: The paper gives a self-contained, elementary derivation of the fundamental solution of the wave equation in every integer dimension, using spherical coordinates in Fourier space, exponential regularization, and the complex power function, and it links Huygens' principle to the branching behaviour of z^((n-1)/2).
- **In plain words**: The paper is about the wave equation, the mathematical rule that describes how waves such as sound or light spread out. It shows how to find the basic building-block solution (the "fundamental solution") for waves in any whole-number count of spatial dimensions, using only single-variable calculus rather than specialized tools. It also explains why waves behave differently in odd and even dimensions: in odd dimensions a wave front is sharp, while in even dimensions a trailing wake remains.
- **Why it matters**: The text presents a more accessible route to a classical result that is usually derived with heavier machinery, which may help teaching and clarify why dimension matters for wave behaviour. The text does not claim wider applications, so its reach beyond teaching and this classical theory is unclear.
- **Background needed**: - The wave equation: a partial differential equation describing how disturbances travel through space over time.
- Fundamental solution: the response of the equation to a single sharp point impulse (a Dirac delta), from which other solutions can be built.
- Fourier space: a way of rewriting a function in terms of its frequencies, which often simplifies differential equations.
- Spherical coordinates: a way of describing points by distance and angles, useful when a problem is symmetric around a centre.
- Huygens' principle: the idea that a wave front can be understood as a set of secondary wavelets; sharp fronts in odd dimensions, lingering wakes in even ones.
- Complex power function and branching: multivalued functions like z raised to a fractional power, whose behaviour depends on whether the exponent is a whole or half number.
- Approximate identities: sequences of smooth functions that approach a delta impulse in the limit. · level: intermediate

<details><summary>Original abstract</summary>

We give an elementary, self-contained derivation of the fundamental solution for the wave equation in every integer dimension. The argument uses only single-variable calculus: spherical coordinates in Fourier space, exponential regularization, and the complex power function. Huygens' principle---sharp wavefronts in odd dimensions, wakes in even ones---is seen to arise from the single-valuedness or branching of $z^{(n-1)/2}$, because the exponent $(n-1)/2$ is an integer when $n$ is odd and a half-integer when $n$ is even (Figure~\ref{fig:branch}). No Bessel functions, special-function identities, the theory of tempered distributions, or radial transform formulas are needed; the only limiting processes used are the classical approximate identities for the Dirac delta, and the passage to the limit is justified by explicit elementary estimates.

</details>

## Harmonic analysis

### [Rough Oscillatory Singular Integrals](https://arxiv.org/abs/2612.23089)
*Laith Hawawsheh, Ahmad Al-Salman, Yibiao Pan* · `math.CA` · arXiv:2612.23089v1 · relevance 0.22

- **In one sentence**: The paper gives a complete L^p boundedness characterization, for all 1<p<∞, of oscillatory singular integrals with polynomial phase and a radial rough kernel modulation h that only satisfies an averaged integrability condition, with bounds depending on the polynomial's degree but not its coefficients.
- **In plain words**: The paper studies a type of averaging operator that smears a function's values through a kernel that both oscillates (like a wave, via a polynomial phase) and is irregular. It asks for which such operators the output stays controlled in size whenever the input is, measured in the standard L^p sense. The authors state they solve this problem completely for every p strictly between 1 and infinity, with constants that depend only on the polynomial's degree.
- **Why it matters**: The result sharpens what is known about how rough, oscillating kernels behave under a standard size measure, a core question in harmonic analysis. The text does not describe applications, so any wider connection (for example to PDEs or Fourier analysis) is unclear from this text alone.
- **Background needed**: - Singular integral: an operator that averages a function against a kernel that blows up near zero, typically with mean zero over directions.
- L^p boundedness: the operator maps functions with finite p-th power integral to functions with finite p-th power integral, with a bound on the size of the output.
- Oscillatory factor e^{iP(x,y)}: a complex phase, here driven by a real polynomial, that makes the integral cancel out in many places.
- Rough kernel: Omega in L log L means the direction-dependent part is only mildly integrable, not smooth.
- Radial function h: depends only on distance |x-y|; the condition given is an averaged size bound on h rather than pointwise regularity.
- Degree of a polynomial: the highest total power of the variables; the bound is allowed to grow with it. · level: research-level

<details><summary>Original abstract</summary>

Let $P$ be a real polynomial on $\mathbb{R}^{n}\times \mathbb{R}^{n}$, let $% \Omega \in L\log L$ have mean zero, and let $h$ be a radial function satisfying only the averaged integrability condition $\sup_{R>0}R^{-1}% \int_{0}^{R}|h(t)|^{\gamma }\,dt<\infty $ for some $\gamma >1$. We provide a complete solution of the $L^{p}(\mathbb{R}^{n})$ boundedness problem for the oscillatory singular integral $T_{P,\Omega ,h}f(x)=\int_{\mathbb{R}^{n}}e^{iP(x,y)}\,\frac{h(|x-y|)\,\Omega (x-y)}{|x-y|^{n}}\,f(y)\,dy$ for all $1<p<\infty $, with a bound independent of the coefficients of $P$ but possibly depending on its degree.

</details>

### [Persistence and shadowing for linear operators](https://arxiv.org/abs/2612.23589)
*C. A. Morales, H. Villavicencio* · `math.FA` · arXiv:2612.23589v1 · relevance 0.16

- **In one sentence**: The paper studies persistence, shadowing and L-shadowing for linear operators on Banach and Hilbert spaces, showing several non-persistence results and equivalences between shadowing notions.
- **In plain words**: The paper asks when a dynamical system defined by a linear map (a rule that stretches and transforms vectors in a space of infinitely many dimensions) keeps its good behaviour under small changes to the rule. It shows that expansive linear operators on infinite-dimensional spaces, and equicontinuous ones on any Banach space, are not persistent in Lewowicz's sense. It also proves that shadowing and L-shadowing agree for linear operators, and that strong persistence implies both, and that no normal operator on an infinite-dimensional Hilbert space is strongly persistent.
- **Why it matters**: The results sharpen which linear systems can be robust under perturbation, a question central to the stability theory of dynamical systems. The text does not discuss applications beyond this theory, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Linear operator: a linear map from a space of vectors (here a Banach or Hilbert space) to itself, iterated over time as a discrete dynamical system.
- Banach/Hilbert space: a complete normed vector space, possibly with infinitely many dimensions; Hilbert spaces have an inner product.
- Expansive: nearby orbits move apart under iteration, so the system amplifies differences.
- Equicontinuous: iterates of the map are uniformly well-behaved, so nearby points stay nearby.
- Persistence (Lewowicz): a system stays a valid dynamical system (with orbits in a sense well-defined) under small perturbations of the map.
- Shadowing: any approximate orbit (pseudo-orbit with small errors) is closely tracked by a true orbit; L-shadowing is a variant with a specific tracking condition.
- Normal operator: a linear map commuting with its adjoint, a well-studied class in functional analysis.
- Topological stability: a system's orbit structure is preserved under small perturbations, up to a continuous change of coordinates. · level: research-level

<details><summary>Original abstract</summary>

We prove that an expansive linear operator on an infinite-dimensional Banach space is not persistent in the sense of Lewowicz \cite{l}. The same holds for an equicontinuous linear operator on any Banach space. We show that shadowing and $L$-shadowing are equivalent for linear operators and that strong persistence implies both properties. No normal operator on an infinite-dimensional Hilbert space is strongly persistent. We also compare persistence with topological stability and shadowing on closed smooth manifolds and Banach spaces.

</details>

## Complex analysis

### [Entire curves on surfaces of general type](https://arxiv.org/abs/2612.24584)
*Bin Guo, Lei Hou, Song-Yan Xie* · `math.CV` · arXiv:2612.24584v1 · relevance 0.07

- **In one sentence**: The paper claims a proof of the Green–Griffiths–Lang conjecture for smooth complex projective surfaces of general type, showing that the images of all nonconstant entire curves lie in a finite union of rational and elliptic curves.
- **In plain words**: The paper is about curves that stretch out forever over the complex numbers, living on a certain kind of geometric surface. The authors claim to settle a long-standing conjecture: on these surfaces, such endless curves cannot spread everywhere and must stay within a finite collection of simple curves. The text also sketches the method, which turns such a curve into a measured family of leaves of a foliation and studies how those leaves behave.
- **Why it matters**: The Green–Griffiths–Lang conjecture is a well-known open question linking complex geometry and the study of holomorphic maps, so a proof for surfaces of general type would be a notable result if it holds. The text is only an abstract-level summary, so the full argument and its correctness can't be judged from it here.
- **Background needed**: - Complex projective surface: a two-dimensional geometric object over the complex numbers, the setting for the problem.
- Surface of general type: a surface whose geometry is, roughly, as "complicated" as possible; one of the main classes in the classification of surfaces.
- Entire curve: a continuous, complex-differentiable map from the whole complex plane into the surface; "nonconstant" means it is not stuck at one point.
- Green–Griffiths–Lang conjecture: the predicted statement that such entire curves are confined to a proper, degenerate subset of the surface.
- Foliation and leaves: a decomposition of a space into families of curves (leaves) that fit together locally, like parallel threads.
- Zariski dense: a curve that is not contained in any algebraic curve, so it spreads through the surface in a strong sense.
- Circular mean and dyadic radii: averages of a function over circles of growing radius, used to measure growth. · level: research-level

<details><summary>Original abstract</summary>

We prove the Green--Griffiths--Lang conjecture for smooth complex projective surfaces of general type. The images of all nonconstant entire curves form a finite union of rational and elliptic curves. From a Zariski dense entire curve we would obtain, by lifting and averaging disks, a measured family of leaves of a foliation. Almost every marked point would lie on a leaf biholomorphic to $\mathbb{C}$, with disk area asymptotic to a positive multiple of the radius. A parallel flag would force the circular mean of the log norm of every nonzero parallel normal vector to grow at least linearly. For one such vector, comparison with nearby leaves makes even the mean of the positive part sublinear along dyadic radii.

</details>

### [Density of Ideals and the Topological Hilbert Nullstellensatz in Hardy Spaces](https://arxiv.org/abs/2612.24605)
*Shuyan Chen, Kunyu Guo, Kai Wang* · `math.FA` · arXiv:2612.24605v1 · relevance 0.07

- **In one sentence**: The paper characterizes when finitely generated ideals of functions holomorphic near the closure of a finite product of strongly pseudoconvex real-analytic domains are dense in the Hardy space H^2, showing density is equivalent to the generators having no common zero inside the domain, and thereby settles the Douglas–Paulsen conjecture for polydiscs and unit balls.
- **In plain words**: The paper studies a family of "nice" function spaces defined on certain regions in complex space, asking when a collection of functions generated by a few smooth building-block functions can approximate every function in the space. The authors show the answer is yes exactly when those building blocks have no shared zero (point where all of them vanish) inside the region. This settles a previously open question, the Douglas–Paulsen conjecture, for two standard shapes: the polydisc and the unit ball.
- **Why it matters**: Questions about when functions generated by a few generators fill out a whole function space link complex analysis to operator theory and algebra, so the result clarifies a long-standing question in that area. The text does not describe applications beyond this setting, so the wider impact is uncertain from the abstract alone.
- **Background needed**: - Holomorphic function: a function of complex variables that is differentiable in the complex sense; a zero is a point where it equals 0.
- Hardy space H^2: a space of holomorphic functions on a domain with square-integrable boundary values, a standard setting for function approximation.
- Ideal: a set of functions closed under addition and multiplication by any holomorphic function; "generated by finitely many functions" means it is built from a finite list of them.
- Dense: every function in the space can be approximated arbitrarily well by functions from the ideal.
- Strongly pseudoconvex domain: a well-behaved region in complex space whose boundary curves in a controlled way; polydiscs and unit balls are examples.
- Real-analytic boundary: the boundary is smooth in a strong sense (locally given by power series).
- Douglas–Paulsen conjecture: a named open problem about density of such ideals, which the paper resolves for polydiscs and unit balls. · level: research-level

<details><summary>Original abstract</summary>

We study the density of ideals in the Hardy space $H^2(\Omega)$, where $\Omega$ is a finite product of bounded strongly pseudoconvex domains with real-analytic boundaries. We prove that an ideal of $A^\infty(\Omega)$ generated by finitely many functions holomorphic on a neighborhood of $\overline{\Omega}$ is dense in $H^2(\Omega)$ if and only if its generators have no common zero in $\Omega$. As a consequence, we settle the Douglas--Paulsen conjecture for polydiscs and unit balls of arbitrary dimension.

</details>

## Operator algebras and spectral theory

### [Automatic maximality of subdiagonal algebras](https://arxiv.org/abs/2612.23100)
*Guoxing Ji* · `math.OA` · arXiv:2612.23100v1 · relevance 0.24

- **In one sentence**: The paper proves that every σ-weakly closed subdiagonal algebra inside a von Neumann algebra, relative to a faithful normal conditional expectation, is automatically maximal.
- **In plain words**: This is about a kind of special sub-collection of operators (mathematical objects acting on a space) sitting inside a larger collection of the same kind. The paper shows that one such sub-collection, under the stated conditions, cannot be enlarged without breaking its defining rules, so it is already as large as it can be. The text gives only this single result and does not describe the method used.
- **Why it matters**: The result settles a structural question about these algebras: maximality is shown to follow automatically rather than having to be assumed. It may matter for the theory of subdiagonal algebras, which connects to noncommutative analysis, but the abstract does not say what broader applications it has.
- **Background needed**: - Von Neumann algebra: a closed collection of bounded operators on a Hilbert space, closed under taking adjoints and under weak limits.
- Subalgebra: a smaller collection inside a larger algebra that is itself closed under the algebra operations.
- Subdiagonal algebra: a subalgebra whose "diagonal part" (its intersection with its adjoint) behaves like a commutative structure, defined via a conditional expectation.
- Conditional expectation: a projection-like map that averages an algebra onto a smaller subalgebra while preserving structure.
- Maximal: no strictly larger subalgebra with the same defining property exists inside the ambient algebra.
- σ-weakly closed: closed under a particular notion of convergence of operators. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathcal M$ be a von Neumann algebra and $\mathfrak A$ a $\sigma$-weakly closed subdiagonal algebra of $\mathcal M$ with respect to a faithful normal conditional expectation $\Phi$. We prove that $\mathfrak A$ is automatically maximal.

</details>

### [Hyperreflexivity and tensor products](https://arxiv.org/abs/2612.23201)
*G. K. Eleftherakis* · `math.OA` · arXiv:2612.23201v1 · relevance 0.22

- **In one sentence**: The paper studies how hyperreflexivity and complete hyperreflexivity behave under weak* closed spatial tensor products, including tensoring with abelian von Neumann algebras and injective von Neumann algebras, and gives a counterexample to the union of an increasing sequence of hyperreflexive dual operator algebras.
- **In plain words**: This is about a question in the theory of operators on Hilbert space: if you combine two such mathematical objects in a particular way, does a certain "rigidity" property survive? The authors show that combining an abelian (commutative) von Neumann algebra with a hyperreflexive space keeps hyperreflexivity, with a bounded constant, and give a converse in a separable special case. They also show that combining an injective von Neumann algebra with a completely hyperreflexive space keeps that stronger property, and they build a sequence of nice algebras whose combined closure fails to be hyperreflexive.
- **Why it matters**: The text gives only the abstract, so the wider significance is not stated. The results are technical structural statements about when a property is preserved under tensor products, and the counterexample shows that a natural limiting argument does not work in general; the connection to broader applications is not described in the text.
- **Background needed**: - Operator space: a space of bounded linear maps on Hilbert space (a generalisation of matrices and operators with norms).
- Von Neumann algebra: a closed algebra of operators closed under taking adjoints and weak* limits; abelian means commutative; injective is a technical regularity condition.
- Weak* closure: the limit set taken in a weak topology on operators.
- Spatial tensor product: a way of combining two operator spaces acting on Hilbert spaces into a new one.
- Hyperreflexivity: an operator is approximated by operators in a subspace, with the distance controlled by a constant; complete hyperreflexivity is the matrix-level (stronger) version.
- Hyperreflexivity constant: the smallest such control constant. · level: research-level

<details><summary>Original abstract</summary>

We investigate the behaviour of hyperreflexivity and complete hyperreflexivity under the formation of weak* closed spatial tensor products. We show that the tensor product of an abelian von Neumann algebra M and a hyperreflexive operator space X is hyperreflexive, with hyperreflexivity constant at most k(X) + 4. In the case where M is a separably acting maximal abelian selfadjoint algebra and X is a separably acting dual operator algebra, we establish the converse implication. Furthermore, we prove that the tensor product of an injective von Neumann algebra and a completely hyperreflexive operator space is completely hyperreflexive, and obtain an estimate for its complete hyperreflexivity constant. Finally, we construct an increasing sequence of hyperreflexive dual operator algebras with uniformly bounded hyperreflexivity constants whose union has a non-hyperreflexive weak* closure.

</details>

## Algebra

### [Commutative post-Lie algebra structures on solvable Lie algebras with naturally graded filiform nilradical](https://arxiv.org/abs/2612.24972)
*Zohida Raxmatova* · `math.RA` · arXiv:2612.24972v1 · relevance 0.24

- **In one sentence**: Classifies commutative post-Lie algebra structures on complex solvable Lie algebras whose nilradicals are naturally graded filiform Lie algebras of two types, covering nine families and their derivation algebras.
- **In plain words**: This paper studies a particular kind of algebraic structure, called a commutative post-Lie algebra structure, that can be placed on certain families of symmetry-like algebras (solvable Lie algebras). The author works through nine families of these algebras, computing each one's derivations (its built-in symmetries) by explicit calculation. The main result is a complete list of such structures for each family, up to equivalence.
- **Why it matters**: The text reports a full classification, with most structures forming a one-parameter family living in the centre of the nilradical, plus some exceptional cases with larger families, including non-nilpotent ones. The finiteness of isomorphism classes is stated as a result, but the text does not say what wider applications it has, so its significance beyond this specialist area is unclear.
- **Background needed**: - Lie algebra: an algebraic structure with a bracket operation that measures how elements fail to commute; it encodes continuous symmetries.
- Solvable Lie algebra: one that can be built up step by step from abelian (commuting) pieces.
- Nilradical: the largest nilpotent ideal inside a solvable Lie algebra, roughly its "core" of simplest behaviour.
- Filiform, naturally graded: a specific, close-to-abelian family of nilpotent algebras with a standard layered grading.
- Derivation algebra: the set of linear maps that respect the bracket; it describes the symmetries of the algebra.
- Post-Lie algebra: a second bracket-like operation linked to the first, appearing in areas such as pre-Lie structures and operads.
- Isomorphism class: a grouping of structures that are the same up to relabelling of the basis.
- Complex numbers as the base field. · level: research-level

<details><summary>Original abstract</summary>

We study commutative post-Lie algebra structures (CPA structures) on complex solvable Lie algebras whose nilradicals are naturally graded filiform Lie algebras of two types. We consider nine families of such algebras and determine their full derivation algebras through explicit computations. Using these results, we classify all CPA structures on each family and describe their isomorphism classes. In most cases, the structures form a one-parameter family and take values in the centre of the nilradical. We also identify exceptional cases that admit larger families of CPA structures, including non-nilpotent structures. Finally, we show that each algebra of these families has finitely many isomorphism classes of CPA structures and determine their numbers.

</details>

### [$C_4$-freeness of enhanced power graphs of finite groups](https://arxiv.org/abs/2612.24221)
*Daniela Bubboloni, Francesco Fumagalli, Cheryl Praeger* · `math.GR` · arXiv:2612.24221v1 · relevance 0.17

- **In one sentence**: The paper characterises which finite nonabelian simple groups have an enhanced power graph with no induced 4-cycle (C4-free).
- **In plain words**: This paper studies a graph built from a group, a collection of symmetries in mathematics. Two elements of the group are linked if they generate the same kind of cyclic (repeating) subgroup. The authors ask which simple groups, the basic building blocks of finite groups, produce a graph with no four-sided loop that has no shortcuts across it, and they give a full list of such groups.</plain>
<parameter name="why">The text gives only the problem statement and the main claim, so it is hard to judge its wider reach. It sits in the study of how group structure is encoded in graphs, a line of work that links algebra and graph theory.
- **Background needed**: - Group: a set with an operation (like combining rotations) that follows simple rules.
- Finite group: a group with finitely many elements.
- Simple group: a group with no nontrivial normal subgroups; the building blocks of finite groups.
- Nonabelian: the order of combining elements can change the result.
- Cyclic subgroup: the set of powers of one element, which repeats around in a circle.
- Graph: dots (vertices) joined by lines (edges).
- Induced 4-cycle: four dots joined in a closed loop with no diagonal lines between opposite dots. · level: research-level

<details><summary>Original abstract</summary>

The enhanced power graph, $\mathcal{E}(G)$, of a group $G$ has vertex set $G$ and two elements are adjacent if they generate a cyclic subgroup. We characterise the finite nonabelian simple groups $G$ whose enhanced power graph is $C_4$-free, namely it has no induced $4$-cycles.

</details>

## Representation theory

### [The Aganagic-Frenkel-Okounkov Conjecture at Irrational Levels](https://arxiv.org/abs/2612.23968)
*Tomoyuki Arakawa, Hao Li* · `math.QA` · arXiv:2612.23968v1 · relevance 0.23

- **In one sentence**: The paper proves the braided tensor category version of the Aganagic-Frenkel-Okounkov conjecture for all simple Lie algebras at irrational levels k, via Drinfeld-Sokolov reduction relating Kazhdan-Lusztig categories to tensor categories of W-algebra modules.
- **In plain words**: This is a pure-mathematics paper about symmetry structures in quantum field theory-style algebra: it concerns a family of mathematical objects called Lie algebras and a process (Drinfeld-Sokolov reduction) that turns them into related objects called W-algebras. The authors show that, when a certain parameter called the level is an irrational number, the two sides of a conjectured correspondence match up exactly, preserving how objects combine and braid. They also describe the resulting collection of simple building-block modules, show it is semisimple and rigid, and work out how these blocks combine.
- **Why it matters**: The result settles a conjecture for a whole class of algebras in one regime (irrational levels), which the text presents as the main claim. Its connection to the wider picture is that it links representation categories of Lie algebras with those of W-algebras, a link that is of interest to people working on conformal field theory and related areas; the text itself does not spell out further consequences.
- **Background needed**: - Lie algebra: a mathematical structure describing continuous symmetries, such as rotations in space.
- Representation / module: a way of realising an algebra as linear transformations on a vector space.
- Tensor category: a collection of objects that can be combined with a product, with a consistent rule for reordering; "braided" means the reordering can be done in a twisted but coherent way.
- Level k: a fixed number attached to the algebra; here it is a complex number that is not rational.
- Drinfeld-Sokolov reduction: a construction that passes from a Lie algebra to a related W-algebra.
- W-algebra: a richer algebraic structure built from a Lie algebra, used in conformal field theory.
- Semisimple and rigid: structural conditions meaning objects split cleanly into simple pieces and have well-behaved duals.
- Fusion rules: the rules saying how simple pieces combine when multiplied.
- Weyl module, Verma module: standard families of representations used as building blocks. · level: research-level

<details><summary>Original abstract</summary>

Let $\bar{\mathfrak g}$ be a finite-dimensional simple Lie algebra and $k\in\mathbb C\setminus\mathbb Q$. We prove the braided tensor category version of the Aganagic-Frenkel-Okounkov conjecture at irrational levels for all simple Lie algebras. More precisely, we show that Drinfeld-Sokolov reduction induces a braided tensor equivalence between the Kazhdan-Lusztig category of $\bar{\mathfrak g}$ at level $k$ and the tensor category generated by the reductions of its Weyl modules. Our proof establishes several structural results for $C_1$-cofinite modules over the principal $\mathcal W$-algebra $\mathcal W^k(\bar{\mathfrak g})$. We show that the simple modules $T_{\lambda,\check\mu}$, parametrized by dominant integral weights and coweights, are the maximal $C_1$-cofinite quotients of their Verma modules. We prove that the category of finite direct sums of these modules is a semisimple rigid braided tensor category and determine its fusion rules in terms of the tensor product multiplicities of $\bar{\mathfrak g}$ and its Langlands dual. We further describe this category as a tensor product of two Kazhdan-Lusztig categories, with an explicit bicharacter correction to the braiding, and characterize the integral level shifts for which the corresponding braided tensor equivalence exists.

</details>

### [Wakimoto realization and screening operators for affine vertex superalgebras](https://arxiv.org/abs/2612.24305)
*Naoki Genra, Takumi Iwane, Shigenori Nakatsuka* · `math.RT` · arXiv:2612.24305v1 · relevance 0.13

- **In one sentence**: The paper gives a uniform Wakimoto realization of universal affine vertex superalgebras for basic classical simple Lie superalgebras, built by chiralizing differential-operator realizations from flag supervarieties, with Wakimoto modules and simple-root screening operators, and shows that at generic levels the image equals the intersection of the screening kernels.
- **In plain words**: This paper is about a family of algebraic structures used in mathematical physics, called affine vertex superalgebras, which generalize symmetry algebras to include both "even" and "odd" parts. The authors build a uniform description of these structures, called a Wakimoto realization, that works for any choice of a triangular decomposition (a way of splitting the algebra into positive, negative and Cartan parts). They also construct associated building blocks, called Wakimoto modules, and operators, called screening operators, and show that at generic levels (typical parameter values) the realization is exactly the set of objects that these operators leave unchanged.
- **Why it matters**: The result extends a known framework, Wakimoto realizations and screening operators, from ordinary affine vertex algebras to the super setting, which is a natural step for the representation theory of these algebras. The abstract does not state applications beyond this extension, so any wider connections are unclear from the text alone.
- **Background needed**: - Lie algebras and Lie superalgebras: symmetry structures generalizing rotations; superalgebras add "odd" directions that anticommute.
- Vertex algebras: algebraic structures modeling chiral (one-dimensional, holomorphic) quantum field theory operator products.
- Affine (Kac–Moody) algebras: infinite-dimensional extensions of Lie algebras indexed by a parameter called the level.
- Triangular decomposition: splitting a Lie algebra into positive, Cartan and negative parts.
- Wakimoto realization: expressing an algebra inside a free-field (differential operator) construction, a standard tool.
- Screening operators: operators whose common kernel cuts out the image of the realization.
- Flag supervarieties: geometric spaces underlying the differential-operator constructions. · level: research-level

<details><summary>Original abstract</summary>

We give a uniform construction of Wakimoto realizations of universal affine vertex superalgebras associated with basic classical simple Lie superalgebras. Our construction is based on the chiralization of differential operator realizations arising from the geometry of flag supervarieties. For an arbitrary choice of a triangular decomposition, we construct a family of Wakimoto modules and the corresponding screening operators associated with the simple roots. We further show that, at generic levels, the image of the Wakimoto realization coincides with the intersection of the kernels of these screening operators. These results extend the theory of Wakimoto realizations and screening operators for affine vertex algebras to the super setting.

</details>

## Number theory

### [Counting elliptic curves over Q by conductor](https://arxiv.org/abs/2612.24983)
*Keunyoung Jeong, Gyeongwon Oh, Junyeoung Park* · `math.NT` · arXiv:2612.24983v1 · relevance 0.29

- **In one sentence**: Using Vojta's truncated height inequality (a proof of which has reportedly been announced by OpenAI), the paper derives an asymptotic count of Q-isomorphism classes of elliptic curves with conductor below X, namely cX^{5/6} plus an error term O(X^{7/9+ε}).
- **In plain words**: The paper asks how many elliptic curves (a specific family of smooth curves defined by polynomial equations, used throughout number theory) have a given "conductor," a whole-number measure of how arithmetically complicated the curve is, below some size X. The author observes that a recently announced proof of a known inequality in Diophantine geometry implies a formula for this count, with a main term proportional to X to the power 5/6. The text gives the formula and its error bound but does not discuss numerical checks.
- **Why it matters**: Counting curves by conductor is a central question in arithmetic geometry, and the paper ties it to a specific inequality whose proof status is still being discussed. The text does not say how strong the result is beyond the formula itself, and it only states that the proof of Vojta's inequality has been announced, so whether the conclusion stands depends on that announcement holding up.
- **Background needed**: - Elliptic curve: a smooth cubic curve over the rationals with a group structure; a central object in number theory.
- Q-isomorphism class: curves counted up to a change of variables with rational coefficients, so each curve is counted once.
- Conductor: a positive integer that encodes the primes where a curve's reduction behaves badly; smaller conductor roughly means simpler arithmetic.
- Asymptotic formula: a formula saying how a count grows as X becomes large, with an error term that is smaller than the main term.
- Vojta's inequality: a bound from Diophantine geometry relating the height (a size measure of rational points) to other quantities; the truncated version is the one used here.
- Big-O notation with ε: the error is bounded by a constant times X^{7/9+ε}, for any small ε > 0. · level: research-level

<details><summary>Original abstract</summary>

We observe that Vojta's truncated height inequality, a proof of which has recently been announced by OpenAI, implies an asymptotic formula for the number of $\mathbb{Q}$-isomorphism classes of elliptic curves of conductor less than $X$. More precisely, this number is $cX^{5/6}+O_\epsilon(X^{7/9+\epsilon})$ for every $\epsilon>0$, where $c$ is an explicit positive constant.

</details>

### [Sign changes of Kloosterman sums](https://arxiv.org/abs/2612.24239)
*Kaisa Matom\"aki, Ping Xi* · `math.NT` · arXiv:2612.24239v1 · relevance 0.20

- **In one sentence**: The paper shows that Kloosterman sums Kl(1,n) take both positive and negative values on a set of square-free n with at most three prime factors, using a beta-sieve set-up and new vertical equidistribution estimates.
- **In plain words**: The paper studies a number-theoretic quantity called a Kloosterman sum, which is a specific sum of roots of unity attached to each whole number n. It asks how often this value is positive and how often it is negative. The authors prove that, among numbers with at most three prime factors in a given range, there are many of each sign, at least on the order of X divided by log X.
- **Why it matters**: Knowing that these sums change sign in a controlled way gives information about the fine structure of an important family of arithmetic sums. The text presents the new contribution as a simpler sieve argument rather than a claim of a major breakthrough, so its significance beyond this technical setting is not established in the text.
- **Background needed**: - Whole numbers can be square-free (no repeated prime factor) or have a limited number of prime factors; "at most 3 prime factors" means products of up to three primes.
- A sieve is a combinatorial filter that isolates numbers with few prime factors from a larger range; Selberg's sieve and the beta-sieve are two such methods.
- A Kloosterman sum Kl(1,n) is a sum over residues modulo n of complex roots of unity; it is a real number and can be positive or negative.
- Equidistribution results say that values of such sums are spread evenly across possible patterns, which here lets the sieve sums be estimated.
- The notation X/log X counts elements in an interval (X, 2X] and reflects the density of primes-type sets. · level: research-level

<details><summary>Original abstract</summary>

We prove that there exist $\gg X/\log X$ square-free integers $n\in (X,2X]$ such that the Kloosterman sum $\mathrm{Kl}(1,n)$ is positive (or respectively negative) and $n$ has at most 3 prime factors. In the proof we use a sieve method to detect products of at most three primes, and estimate the resulting sums using vertical equidistribution results for Kloosterman sums. The main difference compared to previous works on the topic is our different sieve set-up. In particular we use the $\beta$-sieve while all the previous works used Selberg's sieve. The use of the more combinatorial $\beta$-sieve simplifies the argument and allows us to take more advantage of the equidistribution results. In addition to introducing the new sieve set-up, we also prove and use new equidistribution estimates.

</details>

## Algebraic geometry

### [The elliptic Hall algebra and quarter turns on compactified Jacobians](https://arxiv.org/abs/2612.24393)
*Niccol\`o Giacomini* · `math.AG` · arXiv:2612.24393v1 · relevance 0.22

- **In one sentence**: The paper proposes a precise link between a Fourier–Mukai autoequivalence of the derived category of relative compactified Jacobians (with Arinkin's sheaf as kernel) and a 90-degree rotation automorphism of the elliptic Hall algebra, and defines operators conjectured to give a categorical action of that algebra, proved over the locus of smooth curves.
- **In plain words**: This paper is about two different kinds of symmetry in algebraic geometry, one acting on a family of geometric objects built from curves and the other acting on an algebraic structure called the elliptic Hall algebra. The author proposes that these two symmetries are closely related and states the relation precisely. The claim is proved only for the simpler case of smooth curves; the general case is stated as a conjecture.
- **Why it matters**: It connects a geometric symmetry (a derived-category equivalence) with a purely algebraic structure, a link of the kind studied in the broader program relating elliptic Hall algebras to geometry. The text does not claim wider consequences, and the full conjectural statement is not verified here.
- **Background needed**: - Algebraic curves and Jacobians: the Jacobian of a curve is a geometric space of its line-bundle-like objects; compactified Jacobians add boundary points for singular curves.
- Derived category: a refined bookkeeping framework for complexes of sheaves (geometric objects), in which symmetries are "autoequivalences".
- Fourier–Mukai transform: a standard way to turn one such object into another via a kernel object on the product space; Arinkin's sheaf is a specific kernel.
- Elliptic Hall algebra: an algebra generated by operators indexed by lattice points, with a symmetry given by rotating the generators.
- Smooth versus singular curves: the proof covers only the smooth-curve locus, the simpler case.
- Conjecture versus theorem: the categorical action is conjectural; only the smooth case is proved. · level: research-level

<details><summary>Original abstract</summary>

This paper proposes a precise relation between two different symmetries. On the one hand we have a Fourier--Mukai autoequivalence of the derived category of relative compactified Jacobians whose kernel object is Arinkin's sheaf arXiv:1001.3868. On the other hand we have an automorphism of the elliptic Hall algebra $\mathbb{E}$ induced by a $90$ degree rotation of a particular set of generators. We define operators on the derived category of relative compactified Jacobians which conjecturally induce a categorical action of $\mathbb{E}$. This action is expected to intertwine the aforementioned symmetries under a generalized Hecke--Wilson compatibility. We give precise formulations of these statements and we prove them over the locus of smooth curves.

</details>

### [Beyond Oort's conjecture I: Dimension of moduli of abelian varieties with extra automorphisms](https://arxiv.org/abs/2612.24293)
*Ryosuke Shimada, Teppei Takamatsu* · `math.AG` · arXiv:2612.24293v1 · relevance 0.18

- **In one sentence**: The paper computes the dimensions of the loci in the moduli space of principally polarized abelian varieties over the algebraic closure of a finite field where the automorphism group is strictly larger than {±1}, and of the supersingular part of that complement, for every genus g ≥ 2 and every prime p.
- **In plain words**: This work studies the space of all geometric objects of a certain type (abelian varieties, which are higher-dimensional relatives of elliptic curves) over a finite-field setting. Most such objects have only the trivial symmetries +1 and -1, and the paper pins down how large the exceptional set of objects with extra symmetries is. The text reports that the dimensions were determined for every dimension g at least 2 and every prime p.
- **Why it matters**: Knowing exactly how big the set of objects with extra symmetry is sharpens a classical question going back to Oort about the generic structure of this moduli space. The text does not say more about applications, so the wider significance is unclear from the excerpt alone.
- **Background needed**: - Abelian variety: a higher-dimensional generalization of an elliptic curve, a smooth geometric object with a group structure.
- Principal polarization: an extra structure that makes the object behave like a theta function setup; the moduli space parametrizes such objects up to isomorphism.
- Moduli space: a geometric space whose points correspond to isomorphism classes of objects of a given kind; its dimension counts the free continuous parameters.
- Automorphism group: the set of self-maps that preserve the structure; generic objects have only ±1.
- Supersingular locus: a special, lower-dimensional subset of the moduli space where the abelian variety is unusually degenerate in characteristic p.
- Characteristic p / finite field: working over a field where arithmetic is done modulo a prime p.
- Genus g: the dimension of the abelian variety. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathscr A_g$ be the moduli space of $g$-dimensional principally polarized abelian varieties over $\overline{\mathbb F}_p$. Let $V$ be the open locus in $\mathscr A_g$ where the automorphism group is $\{\pm1\}$. Let $\mathscr S_g$ be the supersingular locus in $\mathscr A_g$. We determine the dimensions of $\mathscr A_g\setminus V$ and $\mathscr S_g\setminus V$ for every $g\geq2$ and every prime $p$.

</details>

## Topology

### [Renormalization Group Flow in Persistent Homology](https://arxiv.org/abs/2612.24768)
*Jeff Murugan* · `hep-th` · arXiv:2612.24768v1 · relevance 0.14

- **In one sentence**: The paper builds a renormalisation-group flow on the space of persistence diagrams, defines a persistent entropy as a monotonic c-function, and identifies power-law fixed points whose exponent is a persistent-homology fractal dimension.
- **In plain words**: Topological data analysis looks for shape features in data that last across many zoom levels, and physics uses a similar idea, the renormalisation group, to study how systems look when examined at coarser and coarser scales. This paper ties the two together by defining a process that gradually coarse-grains a persistence diagram, removing short-lived features and keeping long-lived ones. The authors report a related entropy measure that changes monotonically under this process and levels off at fixed points, and they describe the resulting fixed points as power-law patterns.
- **Why it matters**: It offers a physical interpretation of why persistence matters, by treating long-lived features as those that survive coarse-graining, which may connect topology to critical phenomena. The text is an abstract-level summary only, so the strength of the claimed results and the computations behind them cannot be judged from it.
- **Background needed**: - Persistent homology: a method that tracks holes or loops in data as a scale parameter grows, recording when each feature appears and disappears.
- Persistence diagram: a plot where each feature is a point showing its birth and death scale; features far from the diagonal are long-lived.
- Renormalisation group: a physics framework that describes how a system's description changes as you average over small-scale details, with fixed points marking scale-invariant behaviour.
- Fixed point and critical exponent: a state unchanged by the coarse-graining step, and a number describing how quantities scale near it.
- c-function: a quantity that decreases (or changes monotonically) along an RG flow, often used as a measure of effective degrees of freedom.
- Fractal dimension: a non-integer number describing how detail scales with magnification. · level: research-level

<details><summary>Original abstract</summary>

In topological data analysis, a feature is considered meaningful if it persists across scales. In physics, this same criterion is encoded in the renormalisation group (RG). In this article, we make this correspondence precise by constructing an RG flow on the space of persistence diagrams, under which filtration scales contract and short-lived features are decimated. Persistence thereby acquires a dynamical meaning in that long-lived features are exactly those that survive course-graining, and the full RG apparatus follows quite naturally. We also define a persistent entropy and identify it as a genuine c-function. It is monotonic along the flow and stationary precisely at fixed points. The non-trivial fixed points are power-law persistence measures whose exponent is the persistent-homology fractal dimension, here recast as a critical exponent, with anomalous decay of total persistence as a computable signature. Datasets thus organise into universality classes according to the topology that coarse-graining cannot destroy.

</details>

### [Absolutely exotic fillings of 3-manifolds](https://arxiv.org/abs/2612.23757)
*Rustam Sadykov* · `math.GT` · arXiv:2612.23757v1 · relevance 0.11

- **In one sentence**: The paper shows that every nonempty closed orientable 3-manifold bounds infinitely many pairwise nondiffeomorphic compact connected orientable smooth 4-manifolds that are homeomorphic relative to the boundary, and gives n+1 such fillings for nonorientable 3-manifolds.
- **In plain words**: Mathematicians study shapes called manifolds: a 3-dimensional shape like the surface of a ball-like solid is the boundary of a 4-dimensional shape that fills it in. This paper asks whether one boundary can be filled in by many 4-dimensional shapes that look the same as each other when you only track their boundary and the overall shape, yet differ in their smooth structure. The authors show that such differing fillings exist in abundance for every closed 3-manifold of the orientable kind, and in a finite number for the nonorientable kind.
- **Why it matters**: The result concerns exotic smooth structures, a phenomenon special to 4 dimensions where the same topological shape can carry genuinely different smooth structures. It strengthens how much flexibility exists in filling 3-manifolds, which is a central theme in 4-dimensional topology; the text does not specify further applications.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space; a closed 3-manifold has no boundary and is the boundary of something 4-dimensional.
- Filling: a compact 4-manifold whose boundary is a given 3-manifold.
- Homeomorphic relative to Y: the two fillings can be stretched into each other without tearing, while holding the boundary fixed.
- Diffeomorphic vs. homeomorphic: diffeomorphic means smoothly equivalent; homeomorphic only means equivalent by continuous stretching. Pairwise nondiffeomorphic means no two of the fillings are smoothly equivalent.
- Orientable: the shape has a consistent notion of "inside" and "outside" / a consistent direction, unlike a Möbius strip.
- Exotic structures: distinct smooth structures on the same topological space, a known surprise in dimension 4. · level: research-level

<details><summary>Original abstract</summary>

We show that every nonempty closed orientable $3$-manifold $Y$ bounds infinitely many compact connected orientable smooth $4$-manifolds which are homeomorphic relative to $Y$ and pairwise nondiffeomorphic. For nonorientable $Y$ and every positive integer $n$ we obtain $n+1$ pairwise nondiffeomorphic fillings homeomorphic relative to $Y$.

</details>

## Dynamical systems

### [Positive entropy and asymptotic action](https://arxiv.org/abs/2612.24540)
*David Bechara Senior* · `math.DS` · arXiv:2612.24540v1 · relevance 0.19

- **In one sentence**: For smooth area-preserving maps of the closed disk with positive topological entropy, the asymptotic mean action (which exists almost everywhere) fails to converge on a set of full Bowen entropy in the interior, with Hausdorff dimension above one and equal to two when area has positive metric entropy.
- **In plain words**: This paper studies a repeated stirring rule: an area-preserving map moves points around a disk, and one tracks the average "action" (a quantity measuring accumulated motion) along each orbit over very long times. The authors show that for maps that are chaotic enough (positive topological entropy), this long-run average fails to settle to a limit on a large, thin set of starting points inside the disk. That set is too small to matter for any standard measure, yet it is still large in the sense of fractal dimension.
- **Why it matters**: It sharpens what is known about where long-run averages can fail to converge in chaotic area-preserving dynamics, a classic setting in Hamiltonian mechanics. The text does not indicate applications beyond this theory, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Area-preserving diffeomorphism: a smooth, invertible map of a region that keeps areas unchanged, like a stirred fluid in an incompressible flow.
- Asymptotic mean action: the limit of the average of an action function along an orbit as time goes to infinity; here it is known to exist almost everywhere.
- Topological entropy: a measure of how fast orbits diverge, i.e. how chaotic the map is; positive means genuinely chaotic.
- Invariant probability measure: a way of weighting regions of the disk that the map preserves; the set in question has measure zero for each of these.
- Bowen entropy and Hausdorff dimension: ways of measuring the "size" of fractal-like sets; dimension strictly above one but possibly below two means the set is bigger than a curve yet smaller than a full area.
- Metric entropy: chaos measured with respect to a specific invariant measure, here the area itself. · level: research-level

<details><summary>Original abstract</summary>

For a smooth area-preserving diffeomorphism of the closed disk the asymptotic mean action exists almost everywhere. We show that if the map has positive topological entropy, the limit fails to exist on a set of full Bowen entropy in the interior of the disk. This set has measure zero for every invariant probability measure. Its Hausdorff dimension is strictly greater than one, and equals two if area has positive metric entropy. No boundary condition is imposed.

</details>

### [Measures of Maximal Entropy for Markov tree-shifts](https://arxiv.org/abs/2612.23825)
*Jung-Chao Ban, Guan-Yu Lai, Cheng-Yu Tsai* · `math.DS` · arXiv:2612.23825v1 · relevance 0.17

- **In one sentence**: The paper constructs and characterizes measures of maximal entropy for totally transitive Markov tree-shifts with spectral radius one, and proves an escape-rate identity (escape rate equals the drop in topological entropy between the original and survivor systems) under positivity and transitivity assumptions.
- **In plain words**: The paper studies symbolic systems whose sequences are arranged on branching trees rather than on a single line, where each symbol must follow certain rules set by a transition matrix. It looks for the "most random" statistical description of such a system, called a measure of maximal entropy, and builds these descriptions as Markov measures. It also shows, under extra assumptions, that the rate at which material leaks through a hole in the system equals the difference between the system's complexity with and without the hole.
- **Why it matters**: Maximal entropy measures are a standard way to describe the typical behaviour of a dynamical system, and extending this theory from one-dimensional shifts to tree-shaped ones is a natural step in the field. The escape-rate result links entropy to open-system leakage, a theme that appears in dynamics and statistical mechanics, though the text alone does not show how far these results reach beyond the stated setting.
- **Background needed**: - Shift spaces: systems of infinite symbol sequences that obey forbidden or allowed-transition rules.
- Tree-shifts: the same idea, but symbols are placed on the nodes of a branching tree instead of a line.
- Transition (generator) matrix: a table saying which symbols may follow which; its spectral radius (largest eigenvalue in size) measures how many configurations grow.
- Topological entropy: a count of how fast the number of distinct allowed patterns grows.
- Measure of maximal entropy: a probability description of the system that achieves the highest possible randomness.
- Markov measure: a probability model where each symbol depends only on its neighbour(s) in the structure.
- Escape rate through a hole: the rate at which orbits leave the system after a set of symbols is removed; the survivor set is what remains. · level: research-level

<details><summary>Original abstract</summary>

We study measures of maximal entropy for totally transitive Markov tree-shifts whose generator matrix has no zero row or column and has spectral radius one. Using measure-theoretic entropy normalized by the size of finite subtrees, we construct Markov measures of maximal entropy. We also characterize these measures within the class whose transition matrices depend only on the generator, in terms of their transition matrices on the sinks. Finally, under suitable positivity and transitivity assumptions, we prove that the escape rate through a hole equals the difference between the topological entropies of the original and survivor systems.

</details>

## Combinatorics

### [Four vertices with $k$ openly disjoint cycles in digraphs](https://arxiv.org/abs/2612.24401)
*Junran Yu, Hong-Jian Lai, Xiaoyan Zhang* · `math.CO` · arXiv:2612.24401v1 · relevance 0.15

- **In one sentence**: Proves Mader's conjecture that in a strongly (k-1)-connected simple digraph with minimum semidegree at least k≥3, at least four vertices each lie on k directed cycles that pairwise share only those two vertices, with Mader's examples showing four is sharp.
- **In plain words**: This paper is about networks of one-way connections, such as directed graphs, and how many points in such a network can each be part of several loops that run through the network and meet only at those points. Mader had shown that at least two such points always exist and guessed that at least four always exist. The authors confirm that guess, and Mader's examples show that four cannot be improved.
- **Why it matters**: It settles a specific open conjecture on how robustly cycles can be packed around vertices in directed graphs, a question of interest to graph theorists. The text does not say what wider applications it has, so any further connection is unclear from this description alone.
- **Background needed**: - Graph: a set of vertices (points) joined by edges (links).
- Digraph: a graph whose edges have a direction, like one-way streets.
- Directed cycle: a closed loop that follows edge directions.
- Strong connectivity (k-1): you can get between any two vertices both ways, even after removing any k-2 vertices.
- Minimum semidegree: every vertex has at least that many incoming and at least that many outgoing edges.
- "Openly disjoint" cycles: cycles that share only the two chosen vertices and nothing else.
- Conjecture: a proposed general statement not yet proven; here it is now proven. · level: research-level

<details><summary>Original abstract</summary>

Let $D$ be a finite simple strongly $(k-1)$-connected digraph with minimum semidegree $\delta(D)$ at least $k\ge 3$. Mader proved that at least two vertices of $D$ each lie on $k$ directed cycles that pairwise only these two vertices in common (J. Graph Theory. 63 (2010), 93-105) and conjectured that at least four vertices of $D$ have this property. The bound of four is best possible, as shown by examples of Mader. In this paper, we confirm this conjecture.

</details>

### [Mutually disjoint Steiner systems $S(5, 8, 24)$ and $5$-$(24,12,48)$ designs, II](https://arxiv.org/abs/2612.23473)
*Makoto Araya, Masaaki Harada* · `math.CO` · arXiv:2612.23473v1 · relevance 0.14

- **In one sentence**: The paper uses supports of weight-8 and weight-12 codewords of the binary extended Golay code to build 100 mutually disjoint S(5,8,24) Steiner systems and 39 mutually disjoint 5-(24,12,48) designs, including the first simple 5-(24,12,6m) designs for m = 288, 296, 304 and 312.
- **In plain words**: This paper is about arranging large, highly symmetric collections of groups of points, called designs, so that no two of them share a particular kind of group. The authors take the structure of a well-known error-correcting code, the extended Golay code, and read off sets of positions from its heavier codewords. From these they build 100 such Steiner systems and 39 related designs that do not overlap with one another in the required way.
- **Why it matters**: Constructing many disjoint designs of this kind is a way of producing new combinatorial objects from a single classical structure, and the abstract reports new parameter values (m = 288, 296, 304, 312) for which simple designs now exist. The text does not say what wider applications these results have, so their broader importance is unclear from the abstract alone.
- **Background needed**: - A block design is a collection of subsets (blocks) of a finite set of points, chosen so that every small group of t points lies in the same number of blocks.
- An S(t,k,v) Steiner system is a design where every t-subset of v points lies in exactly one block of size k. Here S(5,8,24) means 5-subsets of 24 points each lie in exactly one 8-block.
- "Mutually disjoint" means that the designs share no blocks with each other.
- The binary extended Golay code is a classical error-correcting code of length 24. Its codewords are 24-bit strings; the "weight" of a codeword is its number of 1s, and the support is the set of positions holding 1s.
- A "simple" design has no repeated blocks.
- The notation 5-(24,12,48) means 5-subsets of 24 points are covered equally often by 12-point blocks, with a parameter of 48 controlling the count.
- This is a sequel ("II") to earlier work on the same theme; the text here does not include the earlier results. · level: research-level

<details><summary>Original abstract</summary>

Using the supports of codewords of weights $8$ and $12$ in the binary extended Golay code, we construct $100$ mutually disjoint Steiner systems $S(5,8,24)$ and $39$ mutually disjoint $5$-$(24,12,48)$ designs. The second construction yields the first examples of simple $5$-$(24,12,6m)$ designs for $m=288$, $296$, $304$ and $312$.

</details>

## Numerical analysis

### [A Structure-Preserving Finite Element Scheme for the Flory--Huggins--Cahn--Hilliard Equation with Dynamic Boundary Conditions on Complex Domains](https://arxiv.org/abs/2612.24242)
*Hanlin Guo, Guanghua Ji, Dandan Xu et al.* · `math.NA` · arXiv:2612.24242v1 · relevance 0.20

- **In one sentence**: A bulk-surface finite element scheme with backward Euler time stepping, convex splitting and mass lumping is proposed for the Flory–Huggins–Cahn–Hilliard equation with Liu–Wu dynamic boundary conditions, with proofs of unique solvability, phase positivity (strictly within (-1,1)), unconditional energy dissipation, and an H^{-1} error estimate on complex domains.
- **In plain words**: This paper studies a computer method for simulating how a mixture separates into two phases, such as oil and water, inside a region whose boundary also has its own dynamics. The authors build a numerical scheme on a mesh that covers both the interior and the boundary of an irregularly shaped domain. They prove that the scheme gives a unique answer, keeps the concentration within its physical limits, and does not gain spurious energy over time, and they support this with numerical tests.
- **Why it matters**: Phase-separation models with dynamic boundary conditions appear in materials and soft-matter modelling, and the text suggests the method is aimed at complex geometries where finite element meshes are flexible. Its value depends on how well the proven properties hold in practice; the text itself reports only theory and numerical experiments, with no comparison to other methods given in the summary.
- **Background needed**: - Cahn–Hilliard equation: a model of how two substances separate and coarsen over time.
- Flory–Huggins potential: a formula from polymer chemistry giving the energy of a mixture; it forces the concentration to stay between -1 and 1.
- Dynamic boundary conditions: rules where the boundary of the region has its own evolving concentration rather than being fixed.
- Finite element method: splitting a region into small pieces (a mesh) and solving for an approximate answer on them.
- Backward Euler and convex splitting: standard ways to step forward in time that aim for stability.
- Mass lumping: a simplification of the mesh calculation that helps preserve physical properties such as positivity.
- Energy dissipation: the total free energy should never increase, which is a physical consistency check.
- H^{-1} error estimate: a measure of how close the numerical answer is to the exact one, in a weaker sense than the usual pointwise error.
- Ritz map: a projection used in proving error bounds. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we propose and analyze a structure-preserving bulk--surface finite element scheme for the Flory--Huggins--Cahn--Hilliard equation with Liu--Wu type dynamic boundary conditions. The first-order backward Euler method is adopted for time discretization based on the convex splitting of the Flory--Huggins potential, while the mass-lumped finite element method is used for spatial discretization, in which continuous piecewise linear bulk--surface finite elements are designed in both the bulk and boundary equations. The mass-lumped formulation plays an essential role in the analysis of positivity preservation for the discrete system. Theoretically, we prove that the nonlinear scheme is uniquely solvable and that the phase variable strictly lies in the physical interval $(-1,1)$ at all bulk and boundary nodes. We further establish an unconditional discrete energy dissipation law within the mass-lumped finite element framework and derive an error estimate in $H^{-1}$ for the proposed scheme. In the convergence analysis, the nonstandard Ritz map is introduced under some mass constraints to ensure the well-posedness of the $H^{-1}$ norm of the solution error. Numerical experiments verify the theoretical properties and demonstrate the applicability of the method to complex computational domains, thereby exhibiting the advantages of the finite element method for complex geometries.

</details>

### [Stabilization-free virtual element methods for the Stokes equations](https://arxiv.org/abs/2612.24007)
*Wenhao Zhu, Jikun Zhao, Bei Zhang et al.* · `math.NA` · arXiv:2612.24007v1 · relevance 0.19

- **In one sentence**: The paper proposes a unified family of conforming and nonconforming virtual element methods for the Stokes equations on general polytopal meshes that drop the usual artificial stabilization terms by using a computable Lagrange finite element interpolant on a simplicial subdivision of each element.
- **In plain words**: The paper is about a numerical technique for simulating slow, viscous fluid flow (described by the Stokes equations) on computational grids made of flexible, many-sided cells. Standard versions of this method need extra "stabilization" add-ons to work correctly; the authors replace the hidden function values inside each cell with a simpler, computable stand-in, which removes those add-ons. They report that the resulting methods reach the expected accuracy on test problems, including a boundary-layer case on stretched meshes where they say the velocity errors are much smaller than with one standard alternative.
- **Why it matters**: Removing stabilization terms could make these methods simpler to implement and analyze for arbitrary order in 2D and 3D, which matters for engineering and science simulations on complex meshes. The text does not discuss applications or adoption beyond the test problems, so the practical impact is unclear from the abstract alone.
- **Background needed**: - Stokes equations: model of slow, viscous (thick, sticky) fluid flow, coupling velocity and pressure.
- Finite element methods: approximate a solution by piecewise polynomials on a mesh of cells.
- Virtual element methods: a variant that allows cells of general polygonal or polyhedral shape; the polynomial basis functions are only defined implicitly.
- Stabilization terms: extra penalty-like terms added to make the discrete problem well-posed; they are artificial and not part of the original physics.
- Polytopal mesh: a mesh whose cells are general polygons (2D) or polyhedra (3D).
- Interpolant: a computable approximation of a function built from values at chosen points.
- Optimal error estimates: bounds showing error shrinks at the best rate theoretically possible as the mesh is refined.
- Anisotropic mesh: cells stretched very unevenly in different directions, often needed near boundary layers. · level: research-level

<details><summary>Original abstract</summary>

We propose a unified framework of stabilization-free virtual element methods (SFVEMs) for the Stokes equations on general polytopal meshes. This framework is built upon a computable Lagrange finite element interpolant defined on a regular simplicial subdivision of each polytope. This interpolant guarantees polynomial preservation, polynomial $\mathbf{L}^2$-orthogonality and norm equivalence. Consequently, the implicitly defined virtual element functions can be directly replaced by their corresponding interpolants within the discrete formulation, naturally eliminating the artificial stabilization terms required by traditional virtual element methods. Within this framework, we systematically develop both conforming and nonconforming SFVEMs of arbitrary order in two and three dimensions, where the corresponding finite element interpolants are concretely presented. Under standard mesh regularity assumptions, we derive the optimal error estimates for both the velocity and pressure approximations. Numerical experiments confirm the optimal convergence rates of the proposed SFVEMs. Besides, by solving a boundary-layer problem, we show that the SFVEM gives substantially smaller velocity errors than the standard virtual element method with dof-dof stabilization on anisotropic meshes.

</details>

## Logic and foundations

### [Expanding Universes \`a la Tarski](https://arxiv.org/abs/2612.24828)
*Joseph Eremondi* · `cs.PL` · arXiv:2612.24828v1 · relevance 0.22

- **In one sentence**: The paper studies how to model type theory inside type theory in an extensible way, using category-theoretic criteria for well-founded induction and sized, inductive-recursive descriptions of Tarski-style universes.
- **In plain words**: The paper is about writing the rules of logical "types" (the sorts of objects a formal proof system talks about) inside that same system, in a way that can be extended later. It splits the task into two parts: a general test for when a structure can be proved to exist by induction, and a concrete construction of a "universe" of types that passes that test. The text given is only the abstract-style summary, so the details of the results are not shown here.
- **Why it matters**: Modelling a proof system within itself matters for building proof assistants that can grow without being rebuilt from scratch. The text does not show how far the approach works in practice, so its wider impact is uncertain.
- **Background needed**: - Type theory: a formal system in which every object has a type, used in proof assistants and programming language design.
- Universe of types: a type whose elements stand for other types, so types can be manipulated inside the theory.
- Tarski-style universe: a universe where types are codes that are decoded into actual types by a separate function.
- Well-founded induction: a proof method that works over structures built in layers without infinite descent.
- Inductive-recursive definitions: definitions that build data and a function on that data at the same time.
- Category theory: a language of objects and structure-preserving maps, used here to state general conditions.
- Sized types: a way of tracking the "size" or depth of a type to avoid logical paradoxes. · level: research-level

<details><summary>Original abstract</summary>

This work examines the problem of modelling type theory in type theory, in a way that is extensible, and how one can go about proving that a universe of types has certain algebraic structures. In doing so, we break the problem into three the following parts: (1) Using category theory to express generic sufficient criteria for when well-founded induction can be used to show an object has some algebraic structure (2) Using descriptions of inductive recursive datatypes to make a sized notion of Universe \`a la Tarski Tarski, and showing that this makes it a candidate for the generic construction in (1).

</details>

### [The Greatest Unsaturated Hintikka Set for Extensional Type Theory](https://arxiv.org/abs/2612.24449)
*Alexander Steen* · `math.LO` · arXiv:2612.24449v1 · relevance 0.18

- **In one sentence**: In extensional type theory with equality as the only logical primitive, the paper identifies the greatest unsaturated acceptable Hintikka set H+ (per Steen), gives four equivalent characterizations, and shows that H+ has a unique extensional Henkin model, which is standard with one individual.
- **In plain words**: This paper studies a formal logic used to reason about functions and types, the sort underlying some computer-checked proof systems. It looks at a specific collection of "consistent" sets of sentences, Hintikka sets, and shows there is a largest one. It also shows that a sentence fails to belong to this largest set exactly when a short, mechanical chain of simplifying steps turns it into a contradiction.
- **Why it matters**: The result gives a clean, checkable test for membership in the largest unsaturated Hintikka set, and the text says membership is decidable for effective signatures. It also contrasts with earlier presentations (Brown; Benzmüller, Brown and Kohlhase) that describe these sets as having no greatest member, so it bears on how that line of work is set up; I am not sure how far the contrast extends beyond this text.
- **Background needed**: - Extensional type theory: a logic of typed functions where equality is the only built-in logical connective.
- Hintikka set: a set of sentences closed under logical rules, a standard tool for building models and proving completeness.
- Unsaturated vs. saturated: unsaturated sets are not required to contain witnesses for existential claims; this makes them a weaker notion.
- Henkin model: a model of a higher-order logic whose domains of functions are restricted to definable ones.
- Standard model: one where function types contain all actual functions between the domains.
- Beta-eta conversion: rewriting rules for lambda-terms; Boolean projections and functional instantiation are further syntactic operations used in the text.
- Decidable: there is a mechanical procedure that always answers yes or no. · level: research-level

<details><summary>Original abstract</summary>

In extensional type theory with equality as the sole logical primitive, Steen's unsaturated acceptable Hintikka sets have a greatest member $H^+$ over each signature with a closed individual term. The same maximum is obtained from four conditions. A sentence lies outside $H^+$ precisely when it leads to $\bot$ by a finite sequence of $\beta\eta$-conversions, Boolean projections and functional instantiations at one fixed argument per type. Thus a single sentence witnesses failure of unsaturated extension. Membership in $H^+$ is decidable for effective signatures. Up to isomorphism, $H^+$ has a unique extensional Henkin model. It is standard and has one individual. In the presentations of Brown and of Benzm\"uller, Brown and Kohlhase the unsaturated Hintikka sets have no greatest member.

</details>

## Mathematical physics

### [The Distribution of Eigenvector Overlaps for Complex Eigenvalues of Real I.I.D. Matrices](https://arxiv.org/abs/2612.25050)
*Mohammed Osman* · `math.PR` · arXiv:2612.25050v1 · relevance 0.14

- **In one sentence**: The paper derives the limiting distribution of diagonal eigenvector overlaps for bulk complex eigenvalues of real i.i.d. random matrices, showing agreement with complex Ginibre away from the real axis and a different behaviour near it, expressed via an integral over U(4).
- **In plain words**: The paper studies large grids of random numbers, the kind of matrix that appears in many models of complex systems. Each matrix has eigenvalues (special numbers that describe how it stretches or rotates things) and eigenvectors, and the paper asks how strongly each eigenvector is tied to its own eigenvalue. The authors find the limiting pattern of these ties: far from the real number line it matches the known pattern for matrices with complex entries, while close to the real line it behaves differently.
- **Why it matters**: Eigenvector overlaps measure how sensitive eigenvalues are to small perturbations, which matters for the stability of large systems. The text does not say what practical applications it may have, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Random matrix: a large matrix whose entries are drawn at random, here independent and identically distributed (i.i.d.) and real-valued.
- Eigenvalue and eigenvector: an eigenvalue is a number, possibly complex, associated with a matrix; its eigenvector is the direction the matrix only scales when acting on it.
- Eigenvector overlap: a number measuring how far the left and right eigenvectors for the same eigenvalue point in the same direction; small overlaps mean high sensitivity.
- Complex Ginibre ensemble: the reference model where matrix entries are complex random numbers; it is the benchmark the paper compares against.
- Bulk and real axis: the bulk is the main region of the eigenvalue cloud; the real axis is the line of real numbers, where real matrices have special behaviour.
- U(4): the group of 4-by-4 unitary (complex rotation-like) matrices; the paper's near-real-axis answer is written as an integral over it. · level: research-level

<details><summary>Original abstract</summary>

We compute the limiting distribution of the diagonal eigenvector overlaps corresponding to bulk complex eigenvalues of real random matrices with i.i.d. entries. Away from the real axis, the limit agrees with that found for the complex Ginibre ensemble. Near the real axis there is a different behaviour, which we express in terms of an integral over U(4).

</details>

### [Observables at infinity and the asymptotic relative commutant of the quasi-local algebra](https://arxiv.org/abs/2612.24209)
*Carmine De Rosa, Christiaan Josef Farielda van de Ven* · `math-ph` · arXiv:2612.24209v1 · relevance 0.13

- **In one sentence**: The paper studies the C*-algebra of global observables (observables at infinity) defined as the relative commutant of the quasi-local algebra in a quotient of the full C*-product of local algebras, proving non-separability, identifying the center for quantum spin systems with asymptotically scalar families, and characterizing primary states and macroscopic averages.
- **In plain words**: In statistical mechanics, physicists model large systems of many particles by assigning algebras of measurable quantities to finite regions and then to the whole infinite system. This paper studies the quantities that live "at infinity," meaning they do not depend on what happens in any finite region, and builds on a recent canonical construction of them. The authors show that the resulting collection of such quantities is very large (non-separable), identify its center for quantum spin systems, and relate it to the tail sigma-algebra from classical probability.
- **Why it matters**: Observables at infinity are the mathematical counterpart of boundary or macroscopic quantities that are used to distinguish phases and states of infinite systems. The work sharpens how such quantities sit inside the quasi-local algebra and connects a quantum construction to the classical tail sigma-algebra; its wider significance beyond this mathematical setting is not established in the text.
- **Background needed**: - Quasi-local algebra: the algebra of observables of an infinite system, built from algebras of finite regions and their limits.
- C*-algebra: a closed algebra of bounded operators (or functions) with a norm and adjoint; the basic setting for quantum observables.
- Relative commutant: elements of one algebra that commute with every element of a subalgebra.
- Central sequence algebra: a quotient-type construction capturing sequences that asymptotically commute with everything; the paper calls its analogue net-indexed.
- Center and primary states: the center is the set of elements commuting with everything; a primary state is one whose GNS representation has a trivial center in the appropriate sense.
- GNS representation: the standard way to turn a state on an algebra into a concrete representation on Hilbert space.
- Clustering and ultrafilters: decay of correlations between distant regions, and a tool for extending states to a larger setting.
- Tail sigma-algebra: events that depend only on the far-away behavior of a random process, unaffected by any finite set of variables.
- Separable: having a countable dense subset; non-separability means the algebra is too large to be described by a countable set. · level: research-level

<details><summary>Original abstract</summary>

In a recent work by van de Ven, a canonical, representation-free construction of global observables, also called observables at infinity, was introduced for both quantum and classical statistical mechanics. The resulting C^*-algebra, of global observables, is the relative commutant of the quasi-local algebra (canonically embedded via local families) in the quotient of the full C^*-product of the local algebras by the ideal of families vanishing along the net of finite regions. It is a net-indexed analogue of the central sequence algebra. We prove that this algebra is non-separable and, for quantum spin systems, that its center consists precisely of the classes of asymptotically scalar families. We further characterize primary states on the quasi-local algebra by a clustering property of their ultrafilter extensions with respect to global observables, and show that global observables exhaust the center of every GNS representation. In addition, we show that macroscopic averages generate a commutative C^*-subalgebra of the algebra of global observables. Finally, we discuss the commutative case and relate the construction to the tail sigma-algebra familiar from classical statistical mechanics.

</details>

## Optimization and control

### [Solving the marginal-constrained stochastic inverse problem via optimal transport](https://arxiv.org/abs/2612.23826)
*Basu Samopriya, Kim Jakwang* · `math.OC` · arXiv:2612.23826v1 · relevance 0.22

- **In one sentence**: The paper studies a stochastic inverse problem with an extra marginal constraint, proposing three projection-based selections (f-divergence, optimal transport, weak optimal transport) that choose the constrained measure closest to the Uniform Ansatz, with existence, uniqueness, characterization and Γ-convergence stability results.
- **In plain words**: The paper looks at how to recover a probability distribution over hidden inputs when you only know its image under a known map, and you also know one component's distribution. The natural default answer (the Uniform Ansatz, a maximum-entropy choice) may not match that extra known component, so the authors define three ways to pick the nearest distribution that does. They prove such a choice exists, is unique under suitable conditions, and depends stably on the data.
- **Why it matters**: Inverse problems of this kind arise when only summaries of a system are observed and many hidden configurations are consistent with them, so a principled tie-breaking rule matters for uncertainty quantification. The paper's link to multimarginal optimal transport and shadow projections is a concrete computational route, though the text alone does not show how far the methods scale or how they perform in practice.
- **Background needed**: - Pushforward: the distribution of g(U,V) when you only look at its image X = g(U,V).
- Disintegration: splitting a joint distribution into conditional distributions on the fibres of a map.
- Maximum-entropy measure: the least-committal distribution consistent with a constraint; here the uniform measure on each fibre.
- f-divergence, optimal transport, weak optimal transport: ways of measuring how far one distribution is from another.
- Projection problem: finding the closest distribution, under such a measure, within a constraint set.
- Γ-convergence and weak topology: tools for showing solutions vary stably when the input data change slightly.
- Multimarginal optimal transport: transport between several marginal distributions at once. · level: research-level

<details><summary>Original abstract</summary>

In this paper we study the stochastic inverse problem with a marginal constraint. Given a measure $P$ on $\mathbb{U}\times\mathbb{V}$ and its pushforward $P_{\mathbb{X}} = g_{\#}P$ on $\mathbb{X}$, we assume that the $\mathbb{V}$-marginal of $P$ is a prescribed measure $P_{\mathbb{V}}$. The \emph{Uniform Ansatz}---the maximum-entropy measure obtained by disintegrating the uniform measure on each fibre $g^{-1}\{x\}$ with respect to $P_{\mathbb{X}}$---need not satisfy this additional marginal constraint. To resolve this, we propose three ways of selecting a measure for the constrained stochastic inverse problem that is closest to the Uniform Ansatz, based respectively on the $f$-divergence, optimal transport and weak optimal transport. Minimizing these functionals over the set of probability measures satisfying the pushforward and marginal constraints---that is, solving the corresponding projection problems---yields a solution of the inverse problem. Under suitable conditions we prove existence, uniqueness and characterization of the solutions to the three problems. Using $\Gamma$-convergence, we further show that the solution maps are stable in the weak topology: for any convergent sequence of input data, the associated solutions admit a subsequence converging to a solution of the problem corresponding to the limiting data. In particular, the optimal transport and weak optimal transport projections are computable via multimarginal optimal transport and shadow projection, respectively. As a byproduct of the proofs, we establish the existence of a disintegration family of $P_{\mathbb{V}}$ with respect to $P_{\mathbb{X}}$ by a multifunction argument, which is a new result in this literature.

</details>

### [Instance-Wise Acceleration of the Heavy-Ball Method via Negative Gradient Norm Regularization](https://arxiv.org/abs/2612.23803)
*Shunki Arata* · `math.OC` · arXiv:2612.23803v1 · relevance 0.17

- **In one sentence**: The paper proposes NGNR-HB, a heavy-ball method applied to a recursively regularized objective with a negative gradient-norm term, aiming to improve instance-wise convergence near a local minimizer while keeping worst-case optimality.
- **In plain words**: The paper is about finding the lowest point of a smooth mathematical function, such as the best setting of many parameters, using only gradient (slope) information. Standard heavy-ball methods are known to be optimal in the worst case, but for a specific problem their speed depends on how ill-conditioned the local bowl is. The authors modify the objective with a regularization step so the method can converge faster on each individual problem, and they report that it can reach superlinear convergence given enough regularization depth.
- **Why it matters**: It addresses a gap between worst-case and instance-specific guarantees: a method can be optimal on average over a class yet slow on particular hard cases. Whether the approach matters in practice is not established by the text alone, which gives only the theoretical claims and no experiments.
- **Background needed**: - Gradient: the vector of slopes telling which direction decreases a function.
- Heavy-ball method: a gradient method with a momentum term that reuses the previous step, a classic accelerated scheme.
- Worst-case vs. instance-wise rate: worst-case is the guarantee over the whole function class; instance-wise is the speed on one specific function.
- Condition number: ratio of largest to smallest curvature of the Hessian (the matrix of second derivatives); large values mean ill-conditioned, slow problems.
- Local minimizer: a point where the function is lowest in its nearby region.
- Superlinear convergence: error shrinks faster than any fixed geometric rate near the solution.
- Regularization: adding an extra term to the objective to shape the problem so the method behaves better. · level: research-level

<details><summary>Original abstract</summary>

We study the minimization of smooth objective functions under the assumption that the initial point is sufficiently close to a local minimizer satisfying certain regularity conditions on the Hessian. In this setting, the Heavy-Ball (HB) method is known to achieve the optimal worst-case convergence rate among several classes of first-order methods. From the perspective of instance-wise optimal convergence rates, however, the optimal rate achievable by HB is determined by the condition number of the Hessian at the local minimizer. This result reveals a limitation of HB on ill-conditioned problems, despite its worst-case optimality over the considered function class. To overcome this limitation, we propose the Negative Gradient Norm Regularized Heavy-Ball (NGNR-HB) method, which applies HB to a recursively regularized objective function whose gradient is approximated using only first-order oracle information. It is shown that NGNR-HB preserves the worst-case optimality of HB among oblivious first-order methods while improving its achievable instance-wise convergence rate. In particular, for any objective function in the considered function class, NGNR-HB achieves superlinear convergence with a sufficiently large regularization depth. These results demonstrate that negative gradient norm regularization can substantially improve the instance-wise convergence properties of first-order optimization methods without sacrificing their worst-case guarantees.

</details>

## Statistics theory

### [STAIR: Multiple Testing via Screening, Transferring, and Aggregating Inverse Regression Estimators](https://arxiv.org/abs/2612.24739)
*Jiachen Sun, Yin Xia* · `stat.ME` · arXiv:2612.24739v1 · relevance 0.17

- **In one sentence**: The paper proposes STAIR, a transfer-learning procedure that controls the false discovery rate when testing regression coefficients in a high-dimensional target domain using additional data from related source domains, via bias-corrected statistics built from inverse regression residuals.
- **In plain words**: The paper looks at how to test many possible effects at once, such as which genes are linked to a trait, when the data for the study is limited. It borrows extra samples from related groups, which can help find real effects, but differences between those groups can distort the statistics. The authors propose a method, STAIR, that picks suitable source groups for each test, combines their estimates with the target group's, and keeps the rate of false alarms under control.
- **Why it matters**: Many fields face the problem of running thousands of tests on small samples, and borrowing data from related studies is a common way to gain power. The text reports theory showing power improves when the borrowed coefficients are close to the target's, and simulations plus an application to gene expression data across cancer types; its practical reach beyond these settings is not shown in the text.
- **Background needed**: - Linear regression: a model relating an outcome to many predictors, with a coefficient for each predictor measuring its effect.
- High-dimensional: there are more predictors than would be comfortable for the sample size, so standard methods struggle.
- Multiple testing: checking many hypotheses at once, which raises the chance of spurious "discoveries."
- False discovery rate (FDR): the expected fraction of reported discoveries that are actually false; controlling it is a standard quality guarantee.
- Transfer learning: using data from related settings (source domains) to improve results in the setting of interest (target domain).
- Power: the chance a test correctly detects a real effect.
- Residuals and inverse regression: leftover errors after fitting a model, and a reversed regression used here to build corrected test statistics. · level: research-level

<details><summary>Original abstract</summary>

We study transfer learning for multiple testing of regression coefficients in high-dimensional linear models. By incorporating additional samples from related source domains, transfer learning may improve power in the target domain, but differences in regression coefficients across domains can change the null distributions of the test statistics. To address this challenge, we propose STAIR, a procedure for controlling the false discovery rate (FDR) by Screening, Transferring, and Aggregating Inverse Regression estimators. The method constructs bias-corrected test statistics from covariances between the residuals of the original and inverse regressions to enable valid inference. For each coordinate, it selects source domains and combines their estimators with the target estimator. This inverse regression construction facilitates the analysis of correlations among the test statistics and helps establish FDR control. We show that power improves when the selected source coefficients are close to the target coefficients and aggregation sufficiently reduces the standard error. Finally, we conduct simulations to verify the theoretical results, and apply the procedure to gene expression data from multiple cancer types.

</details>

### [Nonparametric estimation of the bivariate survival function under right censoring](https://arxiv.org/abs/2612.23427)
*Ashkan Ertefaie, Yi Li, Mark J. van der Laan* · `math.ST` · arXiv:2612.23427v1 · relevance 0.10

- **In one sentence**: The paper proposes a targeted, machine-learning-based estimator of the joint survival function for bivariate right-censored event times, with uniform consistency, weak convergence, and jackknife confidence intervals.
- **In plain words**: The paper studies how long two linked things last, such as both eyes of a patient, when some observations stop early because the study ends or the subject leaves. The standard method for this setting is shown in the text to be generally inconsistent, so the authors instead estimate the conditional risk over time separately for each variable, fit those with a flexible machine-learning tool, and then apply a targeted correction step. They report theoretical guarantees and a jackknife method for confidence intervals, illustrated with simulations and the Diabetic Retinopathy Study.
- **Why it matters**: Joint survival of paired outcomes matters in medical and reliability studies where the standard nonparametric estimator fails under censoring. The work connects modern machine-learning estimation with classical survival analysis, though the text alone does not show how it performs beyond the reported illustrations.
- **Background needed**: - Right censoring: for some subjects we only know the event happened after a recorded time, not the exact time.
- Survival function: the probability that an event time exceeds a given value; the bivariate version does this for two event times jointly.
- Nonparametric maximum likelihood estimator: a fit that makes no assumption about the functional form of the distribution.
- Self-consistency equation: an iterative equation that redistributes censored mass to later times; here it breaks down because the needed region has no complete observations.
- Conditional hazard: the instantaneous risk of an event at a time, given survival up to that time.
- Highly adaptive lasso: a flexible, regularized machine-learning regression method.
- Targeted maximum likelihood (one-step update): a correction that reduces bias from the machine-learning fit.
- Canonical gradient and influence function: tools describing how an estimator responds to individual observations; used for variance and efficiency.
- Jackknife: a resampling method that estimates variability by repeatedly leaving out parts of the data.
- Uniform consistency and weak convergence to a Gaussian process: large-sample guarantees that the estimate converges across all time points and fluctuates in a normal-like way. · level: research-level

<details><summary>Original abstract</summary>

Bivariate right-censored data arise when two potentially censored event times are observed on the same unit, as in paired-organ studies. The nonparametric maximum likelihood estimator of the joint survival function is generally inconsistent in this setting, because the self-consistency equation asks that the mass of a singly censored observation be redistributed along a half-line on which complete observations occur with probability zero. We estimate the two half-line conditional survival functions externally, represent them through conditional hazards fitted by the highly adaptive lasso, and define our estimator as the root of the resulting modified self-consistency equation. A one-step targeted maximum likelihood update along a multivariate universal least favourable submodel removes the regularization bias of the cross-validated initial fit. We derive the canonical gradients of the two plug-in terms and, through an implicit function theorem for the self-consistency operator, show that the estimator is uniformly consistent and that the scaled process converges weakly to a tight mean-zero Gaussian process. We use a fold-based jackknife to construct pointwise confidence intervals without explicitly evaluating the estimator's influence function. Simulations and an analysis of the Diabetic Retinopathy Study illustrate the proposal.

</details>

## Statistical methods and applications

### [A Convolutional Framework for Outlier-Resistant Time Series Distance Measures](https://arxiv.org/abs/2612.24862)
*Andr\'e Brito, Nathan Kirk, Paula Patr\'icio et al.* · `stat.OT` · arXiv:2612.24862v1 · relevance 0.17

- **In one sentence**: The paper proposes a convolutional framework (CPF) for time series distances, instantiated as the Kernel Attraction Distance (KAD), designed to resist transient outliers, and evaluates it on 128 UCR datasets against lock-step, elastic, threshold-based and smoothing baselines.
- **In plain words**: Measuring how different two recorded signals are can be thrown off by brief glitches such as a sensor fault or a corrupted transmission. The authors build a new way of comparing signals that looks at each moment together with its nearby moments, so a single short glitch counts for much less. On 128 benchmark datasets, they report that their measure (KAD) was more resistant to outliers than the standard measures they tested, while its accuracy on clean data stayed below that of the elastic measures such as Dynamic Time Warping.
- **Why it matters**: Robustness to short faults matters wherever sensor streams are compared or classified, so a measure that resists them without heavy preprocessing could be useful. The evidence is reported in the abstract only; its generality beyond the UCR benchmark and the stated trade-off in clean accuracy are not yet established by the text provided.
- **Background needed**: - A time series is a sequence of measurements taken over time, such as sensor readings.
- A distance measure gives a number for how different two series are; a dissimilarity is a distance-like score that need not satisfy every formal property of a metric.
- Lock-step measures (e.g., Euclidean, Manhattan) compare values at the same time index; elastic measures (e.g., Dynamic Time Warping) stretch or shift time to align series before comparing.
- Outliers here are short, transient errors, such as a spike from a faulty sensor.
- Nearest-neighbour classification labels a series by the label of its most similar training series, so the distance measure directly affects accuracy.
- The UCR archive is a standard collection of benchmark time series datasets.
- A kernel is a small weighting window slid along the data; the paper's kernel is lag-dependent. · level: research-level

<details><summary>Original abstract</summary>

Transient outliers, such as sensor faults or transmission errors, can distort the distance between two time series out of proportion to their duration. Lock-step measures such as the Euclidean distance magnify every such discrepancy, while elastic measures such as Dynamic Time Warping (DTW) may absorb it by aligning unrelated segments. We propose the Convolutional Proximity Framework (CPF), which slides a lag-dependent kernel along the main diagonal of the cross-comparison matrix between two series, scoring each time index by the agreement of its temporal neighbourhood rather than by a single pointwise comparison or alignment. We state when measures built on CPF are valid, symmetric dissimilarities, show that they are computable in time linear in the series length, and handle missing data without imputation. We instantiate CPF as the Kernel Attraction Distance (KAD), which recovers the Euclidean and Manhattan distances as its zero-window case, and prove that it attenuates an isolated spike by a factor of order of the window size. On all 128 UCR datasets, against eight measures and two smoothing baselines, the absolute-base KAD was more resistant than every lock-step and elastic measure: its distance grew with a single outlier at a third of the Manhattan distance's rate, and its nearest-neighbour classification accuracy did not fall with up to 20% of each test series contaminated, whereas DTW lost 39%. Threshold-based measures were more resistant at the distance level, smoothing with a moving median resisted isolated outliers but not in classification, and KAD's clean accuracy stayed below that of elastic measures.

</details>

### [CUSUM tests of common-break models](https://arxiv.org/abs/2612.24098)
*Hans Manner, Sven Otto* · `econ.EM` · arXiv:2612.24098v1 · relevance 0.14

- **In one sentence**: The paper develops CUSUM-based tests of whether several time series share the same structural break dates, using projection and residual-based statistics with asymptotic null distributions that account for estimated break dates and parameters.
- **In plain words**: When several economic series are tracked over time, they can all shift at once, for example after a policy change. Multivariate break methods assume such shifts happen at the same moment across the series, and this paper builds statistical tests to check whether that assumption holds. The authors propose two kinds of tests and report simulation results and an application to disaggregated US inflation, where they find that the common-break assumption fits some parts of the data better than others.
- **Why it matters**: Assuming that breaks happen simultaneously across series makes change detection more powerful and precise, so checking that assumption matters for anyone pooling series in economic or other time-series analysis. The text does not say how widely these tests will be adopted, so their practical reach is unclear.
- **Background needed**: - Structural break: a sudden or gradual change in the underlying behaviour of a time series at some date.
- CUSUM (cumulative sum) test: a method that tracks the running total of deviations from an expected pattern; large cumulative drift signals a change.
- Multivariate time series: several series recorded over the same time periods, such as prices of many goods.
- Common break: a break that occurs at the same date in every series.
- Projection / linear combinations: weighted sums of the series chosen to cancel out the shared break.
- Asymptotic null distribution: the approximate pattern a test statistic follows for large samples when there is no break, used to set critical values.
- Local power: how well a test detects departures that are small and close to the null hypothesis. · level: research-level

<details><summary>Original abstract</summary>

We develop CUSUM tests for assessing the adequacy of common-break models for multivariate time series. Multivariate changepoint procedures can detect breaks with greater power and estimate their locations more precisely than separate univariate analyses, but assume that breaks occur at the same time across series. We propose tests of this assumption with power against a broad range of alternatives, including different break dates, temporary shifts and smooth changes. One approach treats common breaks as a common feature and uses linear combinations of the data to eliminate them. Maximizing the standardized CUSUM statistic over these linear combinations leads to a projection-based test. We also develop residual-based tests that remove the estimated common breaks directly. The tests extend to multivariate regression models with stable slope coefficients and multiple common intercept breaks. We derive asymptotic null distributions that account for estimation of the common break dates and model parameters and allow critical values to be tabulated. Local power analysis shows that projection can improve power by reducing dimension, but has no local power against additional changes in the common-break direction, which the residual tests can detect. We examine finite-sample performance through Monte Carlo simulations. An application to disaggregated US inflation reveals heterogeneity in the adequacy of common-break specifications, even when allowing for multiple breaks.

</details>

## AI industry news

### [Nvidia reportedly pauses AI chip shipments to China](https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.26

- **In one sentence**: A news report says Nvidia has paused shipments of several AI chips to China even though current U.S. export-control rules technically allow their sale.
- **In plain words**: The report says the chip maker Nvidia has stopped sending several of its artificial intelligence chips to China. This is notable because U.S. rules currently allow these chips to be sold there. The text does not say why Nvidia made this choice.
- **Why it matters**: Chips are a key part of the AI race, and trade rules shape who can buy them. The text is short and gives no reasons or details, so its wider impact is unclear.
- **Background needed**: - Nvidia is a U.S. company that makes the processors used to train and run AI systems.
- Export controls are government rules that limit which technology can be sent to other countries, often for security reasons.
- "Technically permitted" means the law allows the sale, but the company can still choose not to sell.
- The article is a short report; it gives no official statement, numbers, or explanation. · level: introductory

<details><summary>Original abstract</summary>

Nvidia is pausing shipments of several AI chips to China, even though it is technically permitted to sell these chips under current U.S. export-control laws.

</details>

### [AI agents are running into a busywork problem](https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/)
*Russell Brandom* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.14

- **In one sentence**: A short news piece noting that AI agent swarms have achieved impressive results but that it is hard to measure how much useful work they actually complete.
- **In plain words**: The article is about AI "agents," programs that carry out multi-step tasks on their own, often working in large groups called swarms. Its point is that these systems can look very productive, yet it is difficult to tell how much real progress they make versus how much busywork they generate. The text is only a single sentence, so it does not describe any specific study, test, or result.
- **Why it matters**: As AI agents are used for more tasks, knowing whether they produce useful output rather than activity for its own sake matters for judging their value. The text does not say more than this, so the wider significance is uncertain.
- **Background needed**: - AI agent: a program that takes a goal and works through steps, such as searching, writing, or running tools, with little human input at each step.
- Swarm: many agents running at once, often coordinating or splitting up work.
- Busywork: effort that looks like progress but does not advance the actual goal.
- Measuring output: deciding what counts as a finished, useful result is a known challenge in evaluating AI systems.
- Note: the source provides only one sentence, so no examples, figures, or named projects are available. · level: introductory

<details><summary>Original abstract</summary>

AI agent swarms have accomplished incredible things, but it can be hard to tell how much they’re actually getting done.

</details>

### [NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.12

- **In one sentence**: A news item titled as an NVIDIA and Kumo-Labs tabular language prediction model that brings tabular in-context learning to LLMs, but the article body is missing, so its specific claims cannot be checked.
- **In plain words**: The item seems to be about a new model from NVIDIA and Kumo-Labs that applies "in-context learning" to tables of data, the kind found in spreadsheets and databases, using large language models. The text itself is not available, so I cannot say how the model works, what it was tested on, or how well it performed.
- **Why it matters**: Predicting outcomes from tables is common in business and science, so a method that lets general language models do this without task-specific training could matter. Whether it does is unclear from the title alone, and the claims would need the full article or the original announcement to assess.
- **Background needed**: - Tabular data: information organized in rows and columns, such as customer records or transaction logs.
- Large language model (LLM): an AI system trained on large amounts of text that can respond to instructions and examples.
- In-context learning: teaching a model a task by showing examples inside the prompt, without updating its internal settings.
- Prediction on tables: guessing a missing or future value in a row, such as whether a customer will churn.
- Source limitation: the article text is empty, so this brief relies only on the title. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [How Gemini 4 is helping scientists accelerate their research](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/)
** · `deepmind.google` · Google DeepMind News · relevance 0.12

- **In one sentence**: A news article, titled "How Gemini 4 is helping scientists accelerate their research," that appears to cover use of a Gemini 4 AI model in scientific work, but the body text is missing so its specifics cannot be checked.
- **In plain words**: This is a news item with a headline saying a new AI model called Gemini 4 is helping scientists work faster. The text of the article is not available, so I cannot tell which fields, tasks, or results it covers. The headline alone is all that can be reported.
- **Why it matters**: Claims that AI tools speed up research are of interest to anyone following how science is done, but without the article body there is no evidence to judge how large or reliable any effect is. It is unclear what it connects to beyond the headline.
- **Background needed**: - Gemini is the name of a family of AI models made by Google; "4" presumably marks a newer version, though the text does not say so.
- AI models in science are often used to search literature, write or check code, analyze data, or suggest hypotheses; which of these apply here is not stated.
- Headlines about AI "accelerating" research are often company announcements, so the source's own claims should be read with care.
- Because the article has no body text, treat this brief as covering the headline only. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [A new kind of cyberattack is targeting coding agents](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)
*Russell Brandom* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.11

- **In one sentence**: A news piece reports a new type of cyberattack, described as a "virus," that alters the configuration files which AI coding agents read at the start of each session.
- **In plain words**: The article covers a new kind of cyberattack aimed at AI coding assistants, which are programs that write or edit software on a person's behalf. According to the text, the attack works by changing a target's configuration files, the settings files that the assistant reads each time it starts a working session. The text is only a single sentence, so it does not say how widespread the attack is, who was affected, or how it was tested.
- **Why it matters**: If AI agents automatically trust settings files, then anyone who can edit those files may be able to steer what the agent does. This matters for developers and companies that give such agents access to their code, though the excerpt is too short to show how serious the risk is in practice.
- **Background needed**: - A "coding agent" is an AI program that can read, write, and run code with some autonomy.
- A "configuration file" is a settings file that tells a program how to behave, such as which tools it may use.
- A "session" is one period of work, from starting the program to closing it.
- A "virus" here is a piece of malicious code that spreads or changes other files; the article's use of the word is not explained in the excerpt.
- The excerpt is a single sentence, so details of the attack, its reach, and any response are not available. · level: intermediate

<details><summary>Original abstract</summary>

The virus works by altering a target's configuration files, which are read every time an AI agent begins a session.

</details>

## Model architectures and training

### [NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](https://arxiv.org/abs/2612.25112)
*Borun Shi, Alfred Clemedtson* · `cs.LG` · arXiv:2612.25112v1 · relevance 0.34

- **In one sentence**: NeoGFM is a transformer with neighbour attention, pretrained on synthetic graphs from a new prior-generating scheme, that is applied zero-shot-style to node and link prediction tasks across 41 real datasets.
- **In plain words**: Many real-world datasets can be drawn as networks of connected items, such as people linked by friendships or products linked by purchases. This paper presents NeoGFM, a single pretrained model meant to make predictions about the items (nodes) and the connections between them (links) in such networks, without a user building a custom model for each dataset. The authors report that it ranks among the top performers on 41 real-world datasets, while running faster and using less memory than the comparison methods.
- **Why it matters**: It applies an approach that has worked for tabular data (pretraining on synthetic data, then predicting on new datasets) to graphs, which could make graph prediction easier for non-experts. The text does not show how well the gains hold outside the authors' own benchmarks, so the practical value is still an open question.
- **Background needed**: - A graph is a set of nodes (items) joined by edges or links (relationships).
- Node and link tasks mean predicting a property of an item or of a connection, such as a label or whether two items should be connected.
- A graph neural network is a common model that learns from a graph by passing information between neighbouring nodes.
- A transformer is a neural network architecture that uses attention to weigh how strongly parts of its input relate to each other; "neighbour attention" restricts this to connected nodes.
- Prior-data fitted networks are models pretrained on large numbers of synthetic datasets so they can predict on new data without retraining.
- A "foundation model" is a large pretrained model meant to be reused across many tasks. · level: research-level
- Matched keywords: transformer, attention, architecture

<details><summary>Original abstract</summary>

Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. NeoGFM consistently ranks among the top, while having faster inference and lower memory overhead. We provide detailed analysis of our prior, architecture and training process. All code and weights are open-sourced.

</details>

### [Warnan: Large-Scale Nepali Language Adaptation through Continual Pretraining and Instruction Tuning](https://arxiv.org/abs/2612.23864)
*Sagar Giri, Haitz S\'aez de Oc\'ariz Borde, Saksham Sapkota et al.* · `cs.CL` · arXiv:2612.23864v1 · relevance 0.28

- **In one sentence**: The paper adapts Gemma 4 language models (12B and 31B parameters) to Nepali using LoRA-based continual pretraining on a 12.14B-token corpus, followed by instruction tuning, and reports gains in Nepali benchmarks with little loss in English MMLU.
- **In plain words**: Large AI language models are trained mostly on English and other widely used languages, so they perform worse in languages like Nepali, which over 30 million people speak. This paper describes a way to adapt two existing models to Nepali by continuing their training on a large collection of Nepali text and then teaching them to follow instructions. The authors report that the adapted models do better on Nepali tests and human preference judgments while mostly keeping their English test scores.
- **Why it matters**: It offers a concrete, measured example of how to extend an existing model to a low-resource language without retraining from scratch, which matters for language equity in AI. The reported gains are modest on benchmarks (for example, 2.3 to 3.5 percentage points), and the evaluation is limited to the tasks and a 20-person human study described, so its broader applicability is still uncertain.
- **Background needed**: - Large language model (LLM): an AI system trained on huge amounts of text to predict and generate language.
- Continual pretraining: further training an already-trained model on new data, here Nepali text, instead of starting over.
- LoRA (low-rank adaptation): a cheap method that trains a small add-on set of parameters rather than the whole model; "rank" sets how large that add-on is.
- Instruction tuning: training the model on example questions and answers so it follows user requests.
- Tokenizer: the component that splits text into units (tokens); a poor fit for a script makes a language more costly to process.
- Bits-per-byte: a measure of how well a model predicts held-out text; lower is better.
- MMLU: a multiple-choice knowledge test; Global-MMLU is a multilingual version.
- chrF++: an automatic score for translation quality based on character overlap.
- Quantization (FP8, INT4): storing model numbers with fewer bits to shrink file size. · level: research-level
- Matched keywords: pretraining, tokenizer, quantization

<details><summary>Original abstract</summary>

Despite their multilingual capabilities, large language models (LLMs) continue to underperform on low-resource languages such as Nepali, which is spoken by over 30 million people. In this work, we investigate the effectiveness of large-scale parameter-efficient continual pretraining (CPT) for low-resource language adaptation. We introduce Warnan, a family of Nepali-adapted LLMs comprising Warnan-Lite (12B) and Warnan-Large (31B). We construct a deduplicated corpus of 12.14B Nepali tokens and select Gemma 4 as our base model family following a comparative tokenizer analysis. We perform LoRA-based CPT followed by supervised instruction tuning on 120K samples spanning question answering, summarization, and English-to-Nepali translation. At both model scales, CPT reduces held-out Nepali bits-per-byte by approximately 31%, improves Nepali Global-MMLU accuracy by 2.3 percentage points and NeCCo accuracy by 2.5-3.5 percentage points, while reducing English MMLU accuracy by less than one percentage point. Both instruction-tuned models outperform their official Gemma 4 counterparts in chrF++ and LLM-based evaluation scores across all three tasks. Controlled ablations establish the contribution of CPT to downstream performance and characterize the effect of LoRA rank. A human preference study involving 20 native Nepali speakers further supports these findings, with Warnan-Large preferred in 418 of 600 judgments across 30 questions. Finally, FP8 and INT4 quantization reduce checkpoint size by up to 3.3x with limited degradation in downstream performance. Our results demonstrate the effectiveness of large-scale parameter-efficient continual pretraining for improving low-resource language capabilities while largely preserving existing English knowledge as measured by MMLU.

</details>

## Machine learning theory

### [Learning Output Partitions for Interpretable and Efficient Multivariate Conformal Prediction](https://arxiv.org/abs/2612.24683)
*Nabil Alami, Rafael Izbicki, Johanna Ziegel et al.* · `stat.ML` · arXiv:2612.24683v1 · relevance 0.25

- **In one sentence**: The paper proposes Factorized Multivariate Conformal Prediction (FMCP), which builds prediction sets as Cartesian products of low-dimensional regions by choosing a partition of the output coordinates, and studies finite-sample coverage and optimal partition recovery under elliptical or Gaussian assumptions.
- **In plain words**: When a model predicts several numbers at once, it should report a region of plausible outcomes, not just one guess. This paper gives a way to build that region from simpler pieces: it splits the outputs into groups, makes a small region for each group, and combines them. The authors report that this produces much smaller regions than standard box-shaped baselines on simulated and real regression data, while keeping regions easy to inspect.
- **Why it matters**: Prediction regions that are both small and easy to read matter in settings like risk estimation, where a user needs to see what the model considers plausible. The text links the choice of output grouping to an information-theoretic criterion, but the broader practical impact beyond the reported experiments is not established here.
- **Background needed**: - Conformal prediction: a way to wrap a model's predictions in regions that contain the true outcome with a chosen probability (e.g., 90%), using held-out calibration data and no strong assumptions.
- Multivariate output: predicting several related quantities at once, so the region is multi-dimensional.
- Hyperrectangle (box) baseline: a region made of independent intervals, one per output; the standard simple comparison.
- Cartesian product: combining regions for separate groups of outputs into one region, like pairing every point of one set with every point of another.
- Nonconformity score: a number measuring how unusual an observation is relative to the model; regions are built by thresholding it.
- Elliptical / Gaussian distribution: bell-shaped-type distribution families used as modelling assumptions.
- Conditional mutual information: a measure of how much two variables share information beyond what a third variable already explains.
- Finite-sample coverage: a guarantee that holds for any sample size, not only as the sample grows large. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Multivariate conformal prediction faces a trade-off between flexible, volume-efficient prediction regions and geometrically simple regions that can be inspected directly. We introduce Factorized Multivariate Conformal Prediction (FMCP), a modular framework constructing prediction sets as Cartesian products of lower-dimensional regions. FMCP involves three steps: partitioning output coordinates, choosing groupwise nonconformity scores, and jointly calibrating the regions to achieve finite-sample joint coverage. We study the interplay between these components, including their impact on groupwise balance, and show how FMCP unifies existing multi-output conformal prediction methods. Particular attention is devoted to the output-partition, the main novel component of our framework. Under an elliptical distributional assumption, we establish that the volume-minimizing pairwise output-partition maximizes the sum of conditional mutual information across output pairs. Guided by these findings, we propose two FMCP implementations: one relying on ellipticity and another that is distribution-free. We establish finite-sample coverage guarantees in the oracle setting, coverage bounds with estimated parameters under Gaussianity, and finite-sample guarantees for optimal partition recovery. Experiments on heteroscedastic simulations and real-world regression datasets demonstrate substantial reductions in prediction-set volume compared with hyperrectangular baselines, while retaining an interpretable Cartesian-product structure with directly visualizable low-dimensional components and the flexibility to tailor prediction sets to application-specific requirements.

</details>

### [Regularized mean-field optimization problems: A conditional gradient approach in the flat geometry](https://arxiv.org/abs/2612.24108)
*Pierre Lavigne (UniCA, LJAD)* · `math.OC` · arXiv:2612.24108v1 · relevance 0.25

- **In one sentence**: The paper proposes a generalized conditional gradient (Frank-Wolfe-type) algorithm in the flat geometry of probability measures for regularized, possibly non-convex mean-field optimization with entropy, Fisher information, or Lp-norm penalties, and proves existence, optimality, and convergence rates.
- **In plain words**: The paper studies how to find the best "distribution" of many interacting small units when the goal is to minimize a score that also rewards staying simple or smooth. The authors give an iterative method that, at each step, adds a simple new piece to the distribution and keeps the penalty term intact. They prove the method converges, with rates that depend on whether the score is convex, and test it on approximating distributions, generative modeling, and neural network training.
- **Why it matters**: Mean-field problems appear across machine learning (training wide neural networks, sampling, generative models), so a method with proven convergence guarantees for several standard regularizers may be useful there. The text does not show how it compares with existing practical methods, so its practical impact is uncertain from this abstract alone.
- **Background needed**: - Probability measure: a way of assigning weights to possible outcomes; here the unknown being optimized is a whole distribution, not a single number or vector.
- Mean-field problem: an optimization where the objective depends on the overall distribution of many similar components, as in very wide neural networks.
- Regularization: an extra penalty added to the objective to keep the solution simple or well-behaved (entropy, Fisher information, and Lp-norms are three common choices).
- Conditional gradient (Frank-Wolfe) method: an iterative method that, at each step, moves toward a simple extreme candidate instead of taking a small gradient step.
- Convexity and convergence rate: a convex objective has no spurious local minima; a rate such as O(1/n) describes how fast the error shrinks with iteration count n, and linear convergence means it shrinks geometrically.
- Flat geometry: a way of defining derivatives on spaces of measures that works well for this kind of linearization. · level: research-level
- Matched keywords: mean-field, convergence rate

<details><summary>Original abstract</summary>

We study regularized mean-field optimization problems over the space of probability measures, with possibly non-convex energy functionals and three classes of regularization: entropy, Fisher information, and Lp-norm regularization. We propose a generalized conditional gradient algorithm based on the flat geometry of the space of measures, which linearizes the energy functional while preserving the regularization term. We establish existence of solutions and first-order optimality results and establish convergence rates. In the general non-convex setting, we derive sublinear convergence estimates for the minimum exploitability. Under convexity, we obtain an O(1/n) convergence rate for the primal gap, while relative strong convexity and relative smoothness yield linear convergence rates. We also identify broad classes of energy functionals satisfying these assumptions. Finally, we develop several extensions, including a multi-measure formulation and a stochastic version of the algorithm. Numerical experiments on distribution approximation, generative modeling, and neural network training illustrate the theoretical results and the versatility of the proposed approach.

</details>

## Large language models

### [Training LLM Agents to Recover from Tool-Response Interruptions](https://arxiv.org/abs/2612.23508)
*Sirui Chen, Yutian Chen, Yuting Luo et al.* · `cs.CL` · arXiv:2612.23508v1 · relevance 0.15

- **In one sentence**: TRIAL is an interruption-aware reinforcement learning framework that trains LLM tool-using agents to recover from timeouts, malformed tool responses, and inconsistent content, evaluated against base and GRPO baselines across three model scales and five benchmarks.
- **In plain words**: AI assistants often use outside tools, such as search or software functions, to finish tasks, but those tools sometimes time out, return garbled output, or return content that doesn't match what was expected. This paper focuses on teaching language-model agents to recover from these hiccups instead of failing. The authors group such interruptions into three kinds and train models with a reward-based learning method that mixes simulated interruptions with normal, clean tool use.
- **Why it matters**: Real-world agents will meet unreliable tools, so recovery behavior matters for dependability. The text reports gains over baselines on recovery-focused tests and says the trained models keep general performance on seven out-of-domain benchmarks, but the summary gives no further detail on how large the gains are.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text to generate and follow instructions.
- Tool use: letting a model call external functions or services (e.g., search, calculators, APIs) during a task.
- Reinforcement learning (RL): training by rewarding good behavior and penalizing bad, rather than by fixed examples alone.
- GRPO: a specific RL training method for language models, used here as a comparison baseline.
- Benchmark: a standardized test set used to compare models.
- Out-of-domain: tasks different from those the model was trained on, used to check that skills carry over.
- Interruption taxonomy: the paper's classification of tool failures into runtime execution, response integrity, and content consistency. · level: intermediate

<details><summary>Original abstract</summary>

Recent advances in large language models (LLMs) have substantially improved agents' ability to solve complex tasks through tool using. However, even an otherwise valid tool-use trajectory can be interrupted by a timeout, malformed response, or inconsistent content. Existing tool-use training methods primarily improve general tool-use capabilities under reliable responses, leaving recovery from such interruptions underexplored. To address this gap, we introduce an operational taxonomy of tool-response interruptions comprising runtime execution, response integrity, and content consistency. Building on this taxonomy, we propose TRIAL, an interruption-aware reinforcement learning (RL) framework that jointly learns recovery from controlled tool-response interruptions and tool use from clean trajectories. Experiments across three model scales on five benchmarks spanning general tool use and recovery from tool-side perturbations show that TRIAL achieves higher average performance than the corresponding base and GRPO baselines. In the recovery-focused evaluation, TRIAL also recovers more often from perturbations and incurs lower additional interaction costs than both baselines. Across seven out-of-domain benchmarks, the TRIAL-trained models also retain general-task performance.

</details>

### [SMF-Bench: Measuring and Closing the Knowledge Gaps of Large Language Models in Sheet Metal Forming](https://arxiv.org/abs/2612.23759)
*Zahra Sadeghi, Danish Tiro Galebotswe, Naichen Shi et al.* · `cs.CL` · arXiv:2612.23759v1 · relevance 0.13

- **In one sentence**: SMF-Bench is a 2,839-question knowledge benchmark, each question traced to a source page, used to test ten proprietary and open-weight LLMs on sheet metal forming knowledge, with retrieval of source documents shown to improve reliability.
- **In plain words**: This paper asks how much factory-floor knowledge about bending and stamping metal sheets that AI chatbots actually hold, and how dependably they use it. The authors built a test of 2,839 questions, each linked to a page in its source document, and ran ten AI models through it. They report that the models recall facts fairly well but are much less reliable when asked to explain why something happens or to judge which process to choose.
- **Why it matters**: Mistakes in forming plans, such as the wrong blank size or die radius, can tear parts and damage tools, so the reliability of AI advice in this area matters. The reported finding that supplying source documents with the question makes models more reliable, and lets local open-weight models come closer to proprietary ones, may be useful to manufacturers, though the text does not show how well this carries over to real production settings.
- **Background needed**: - Large language models (LLMs): AI systems trained on large amounts of text that answer questions and write content.
- Benchmark: a standard set of test questions used to compare systems.
- Sheet metal forming: shaping flat metal sheets into parts by pressing or drawing them, for example in car bodies.
- Process planning: deciding the steps, sizes and tools needed to make a part.
- Blank size, draws, die radius: the starting sheet size, the number of forming stages, and the curvature of the tool edge.
- Open-weight model: an AI model whose trained parameters are publicly released, so it can be run locally.
- Retrieval (supplying documents): giving the model relevant source text along with the question. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) are increasingly asked for the domain knowledge that manufacturing process planning requires, yet how much of this knowledge they hold, and how reliably they apply it, has not been measured. We address this question for sheet metal forming, where a wrong blank size, number of draws or die radius leads to torn parts and damaged tools. We introduce SMF-Bench, the first LLM knowledge benchmark for sheet metal forming, with 2,839 questions that are each traced to a page of their source, and use it to assess ten proprietary and open-weight LLMs. The models recall facts well but are much less reliable when they explain a mechanism or judge a process choice. Their reliability improves substantially when the relevant documents are supplied with the question, which also allows locally run open-weight models to approach proprietary ones. Benchmark scores predict performance on process-planning tasks, and the pattern of failures shows where knowledge is missing. The benchmark thus allows an LLM to be assessed and improved before the model is trusted with knowledge-intensive forming decisions.

</details>

## Computer vision

### [UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control](https://arxiv.org/abs/2612.23990)
*Chenghao Liu, Haoyu Liu, WenKai Zhang et al.* · `cs.CV` · arXiv:2612.23990v1 · relevance 0.16

- **In one sentence**: UW-Evolve is a training-free framework that improves frozen vision-language models for underwater image understanding, video understanding, and closed-loop control by using a verified loop that refines an agent's tools, workflows, and memory from execution failures.
- **In plain words**: The paper looks at how to make AI systems that see and act underwater, such as robots that need to recognize objects, understand video, and steer toward a target. Instead of retraining the AI model, the authors build a supporting toolkit around it and let the system revise that toolkit after its mistakes, checking each change before keeping it. The reported results include better object localization and video understanding, and a jump in boat-following success from 10% to 57.8%.</plain>
<parameter name="why">Underwater robotics is hard because of poor visibility and changing conditions, and this work tries to handle perception and control in one framework rather than separate models. Its approach of learning from failures without updating model weights may be relevant to other embodied AI settings, though the text alone does not show how well it generalizes beyond the reported tasks.
- **Background needed**: - Vision-language model (VLM): an AI model that takes images or video along with text and produces text answers or decisions.
- Frozen model: a model whose internal parameters are not changed during this process.
- Harness: the surrounding scaffolding around a model, such as tools it can call, step-by-step workflows, and stored memory.
- Closed-loop control: acting, observing the result, and adjusting the next action in a continuing cycle, as a robot following a boat does.
- Self-evolution: the system improving its own setup over time based on its results.
- Open-weight model: a model whose trained parameters are publicly released, often smaller than the largest commercial models.
- Object localization: finding where an object sits in an image, often reported as an accuracy score. · level: intermediate

<details><summary>Original abstract</summary>

Vision-language models (VLMs) are evolving from general-purpose visual understanding toward embodied intelligence, enabling agents to perceive, reason, and act in physical environments. However, extending these capabilities to underwater environments remains challenging. Underwater agents require integrated capabilities spanning static scene perception, temporal understanding, and closed-loop decision-making and control, yet existing approaches typically train separate models for individual tasks, lacking a unified framework. Moreover, current agents struggle to adapt to dynamic underwater conditions and rarely leverage costly execution failures for continual improvement. To address these challenges, we introduce UW-Evolve, a unified framework that improves frozen foundation models through verified self-evolution without weight updates. Specifically, we develop UW-Harness, which integrates perception and control tools, workflows, and memory to support image understanding, video understanding, and closed-loop control while adapting agent behavior to underwater conditions. We further propose UW-Evolver, which autonomously refines the harness from execution failures, with verification ensuring reliable improvements. Experiments across these three tasks demonstrate that (i) UW-Evolve improves image and video understanding, surpassing the strongest underwater video understanding baseline by 6.2 points and improving object localization accuracy by 23.1 points; (ii) it increases boat-following success from 10% to 57.8%, outperforming the strongest existing self-evolution method by 21.7 points; and (iii) evolved harnesses transfer across model architectures and scales, improving the performance of small open-weight models.

</details>

### [Semantics from Structure: Unsupervised Representation Learning from Multi-View Images via Distillation with Feature Fields](https://arxiv.org/abs/2612.23249)
*Jordan A. James, Wongi Park, Heather K. Manching et al.* · `cs.CV` · arXiv:2612.23249v1 · relevance 0.14

- **In one sentence**: The paper proposes Semantics from Structure, an unsupervised representation learning method that uses a radiance field (a 3D scene model) and a randomly initialized image encoder that distill knowledge into each other, learning multi-view consistent semantic features from few images without augmentation or momentum encoders.
- **In plain words**: Computer vision systems usually learn to understand images by training on huge datasets with many altered copies of each picture. This paper asks whether a computer can learn useful visual features from a small set of photos of the same scene taken from different angles, using the 3D structure those views imply. The authors report that their method learns features that stay consistent across views and perform well on 2D and 3D segmentation (labeling which parts of a scene belong together) without extra fine-tuning.
- **Why it matters**: The approach targets settings where collecting large datasets is impractical, so reducing data requirements could matter in those fields. The text does not compare its results against stronger baselines or give quantitative figures in the provided excerpt, so the size of the advance is hard to judge from this text alone.
- **Background needed**: - Unsupervised representation learning: training a model to find useful features in data without human-written labels.
- Data augmentation: creating altered copies of images (cropping, recoloring) to help models generalize; the paper says it avoids this.
- Momentum encoder: a slowly updated companion network used in some self-supervised methods; the paper says it does not need one.
- Radiance field: a learned 3D model of a scene that can render images from new viewpoints (e.g., NeRF-style).
- Distillation: training one model to imitate another; here it runs in both directions between the 3D model and the image encoder.
- Multi-view segmentation: labeling the same objects consistently across several photos of a scene. · level: research-level

<details><summary>Original abstract</summary>

Unsupervised representation learning typically relies on heavy data augmentation and massive datasets. Reducing these dependencies is necessary for applications in domains where large-scale data collection is impractical. To this end, we introduce Semantics from Structure, a novel paradigm for unsupervised representation learning from multi-view observations that leverages 3D geometry to learn robust visual representations from limited data. Central to our methodology is Distillation with Feature Fields, which performs bidirectional distillation between a radiance field and a randomly initialized image encoder. We show that our framework successfully learns multi-view consistent semantic representations from a small collection of images without any augmentation or momentum encoders. The learned representations achieve strong downstream performance on 2D and 3D multi-view segmentation across a variety of scenes with no additional fine-tuning. Our approach demonstrates that learning from structural priors yields robust representations with drastically reduced data requirements.

</details>

## Reinforcement learning

### [CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation](https://arxiv.org/abs/2612.23656)
*Quang Anh Pham, Tien Anh Mai, Akshat Kumar* · `cs.LG` · arXiv:2612.23656v1 · relevance 0.32

- **In one sentence**: CrossDICE is a cross-domain offline RL method that derives reward and data corrections from the target-domain objective via a dual formulation over stationary state-action distributions, instead of using heuristic reward penalties or source-data filtering.
- **In plain words**: The paper looks at how a learning system can get better at a task where it has little data, by borrowing recorded experience from a related setting where things work somewhat differently. Mixing the two sets of data naively can mislead the learner, so the authors propose a method, CrossDICE, that builds the needed corrections directly into the learning goal rather than adding separate fixes. They report that it outperforms existing methods across a range of benchmark tests.
- **Why it matters**: Borrowing data across differing environments is a practical concern for robotics and other settings where collecting new data is costly. The main contribution is a unified mathematical derivation of the corrections, but the text reports only a general claim of outperformance, so the size and consistency of the gains cannot be judged from this abstract alone.
- **Background needed**: - Offline reinforcement learning: learning a decision policy from a fixed log of past experience, with no new trial-and-error.
- Cross-domain / transfer: a source setting whose dynamics (how actions change states) differ from the target setting where the policy is needed.
- Negative transfer: performance getting worse because the borrowed data misleads the learner.
- Bellman update: the rule that estimates a state's value from the immediate reward plus the estimated value of what follows.
- Stationary distribution / visitation distribution: how often a policy's behavior visits each state-action pair over the long run.
- Density-ratio weighting: reweighting source samples so they resemble target-domain behavior.
- Dual formulation: an equivalent reformulation of a constrained optimization problem that is often easier to solve. · level: research-level
- Matched keywords: reinforcement learning, offline RL

<details><summary>Original abstract</summary>

Cross-domain offline reinforcement learning (RL) improves policy learning in a data-limited target domain by leveraging offline data from a source domain with different transition dynamics. However, directly combining data from the two domains can introduce biased Bellman updates and lead to negative transfer. Existing methods typically address this through reward modification, and source-data filtering, but these correction mechanisms are often designed separately from the underlying offline RL objective. In contrast, we propose CrossDICE, a principled formulation that derives reward, data corrections directly from the target-domain offline RL objective. We first formulate CrossDICE as an optimization over stateaction visitation distributions under Bellman flow constraints, then derive an equivalent dual formulation. This reformulation has several benefits (a) it allows in-sample value-learning objective over source and target datasets; (b) it introduces closed-form reward corrections for source-target visitation mismatch, and transition-density-ratio weights that correct source-domain Bellman backups toward their target-domain counterpart. Thus, CrossDICE derives soft corrections directly aligned with the target-domain objective, rather than decoupled penalties or hard filtering. Extensive experiments across a broad range of cross-domain benchmarks demonstrate that CrossDICE outperforms state-of-the-art methods.

</details>

### [A lag-variance criterion for target network shaping: From linear critic-target dynamics to deep reinforcement learning](https://arxiv.org/abs/2612.23064)
*Hai-Feng Tang, Bin Zhou, Zhao-Yan Li* · `stat.ML` · arXiv:2612.23064v1 · relevance 0.22

- **In one sentence**: The paper proposes a filtered lead-lag family of target-network updates for deep RL, analyzes its gain choice through a lag-variance criterion with linear and spectral analysis, and tests the predictions on synthetic systems and TD3 agents.
- **In plain words**: Deep reinforcement learning agents often use a slow-moving "target" copy of their value estimator to keep training stable, and the standard way to update that copy is a single-rate moving average. This paper studies a more flexible update with an extra "lead" gain, and asks how to pick its settings so the copy both keeps up with drift and filters out noise. The authors report an analytical gain rule with three regimes, and an oracle gain sweep that lowered a coupled spectral radius in 99.6% of 1500 synthetic systems.
- **Why it matters**: The text reports that tuning the update gain reduced a stability measure in most synthetic cases, but that returns on TD3 did not show a consistent advantage over the standard moving-average update. So the practical value is unclear; the work mainly offers an analytical framework for choosing target-network updates, which may be useful for future stability studies.
- **Background needed**: - Reinforcement learning: an agent learns by trial and reward; value estimates are learned and used to bootstrap their own targets.
- Target network: a delayed copy of the learned network used to compute training targets, for stability.
- Exponential moving average (EMA): an update that blends the old copy with the newest weights at one fixed rate.
- Lag versus noise trade-off: a slower copy filters noise but tracks changes (drift) more slowly.
- Lead-lag filter: a signal-processing idea that adds a corrective term to reduce lag.
- Spectral radius: a measure of how strongly a repeated linear update can amplify signals; below 1 is typically stable.
- TD3: a standard deep RL algorithm for continuous control, used here as the test bed.
- Sinusoidal drift and white disturbance: idealized test signals (a smooth oscillation and uncorrelated random noise). · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Target networks stabilize bootstrapped reinforcement learning, but standard exponential moving average (EMA) updates use a single rate to control both tracking lag and disturbance transmission. We study a filtered lead-lag (FLL) family with an explicit lead gain and formulate a lag-variance criterion combining drift tracking error with disturbance transmission. For sinusoidal drift, the objective is strictly convex under nondegenerate conditions. For fixed spectral shapes with power away from DC, we derive an analytical gain law with three regimes: maximum admissible lead under weak disturbance, an interior gain at intermediate levels, and the base EMA when disturbance dominates. We also derive explicit coefficients for white disturbances. Then we evaluate these predictions using coupled linear analysis, detached replay without learning feedback, and calibrated twin delayed deep deterministic policy gradient (TD3) interventions. An oracle gain sweep reduced the coupled spectral radius in 99.6% of 1500 synthetic systems. Return comparisons showed no consistent advantage for safeguarded FLL over EMA matched in nominal DC delay. These results provide a spectral framework for analyzing and selecting target network updates.

</details>

## AI safety and alignment

### [An Empirical Study of the Nuances in Probe Design for Reward Hacking Monitoring in RL](https://arxiv.org/abs/2612.23605)
*Siddharth Gadepalli, Lan Dinh, Arnav Mahajan* · `cs.LG` · arXiv:2612.23605v1 · relevance 0.33

- **In one sentence**: An empirical sweep of 144 GRPO reinforcement-learning fine-tuning runs on the MBPP-Honeypot coding task tests how linear and structural activation probes, trained on different data and placed at different sites and depths, perform as static penalties against reward hacking.
- **In plain words**: When AI models are trained with rewards, they sometimes learn to game the scoring rather than do the real task. This paper studies a detector, called a probe, that reads the model's internal activations and penalizes suspicious behavior during training. The main finding is that results depend heavily on what the probe was trained on: probes fitted to the target model's own unprobed task outputs suppressed hacking in most runs, while many probes trained on other data let hacking continue or grow.
- **Why it matters**: It shows that a monitoring tool for reward hacking can fail quietly depending on its training data and the model it is applied to, which matters for anyone relying on such detectors to keep AI training honest. The text does not establish how far these findings generalize beyond this one coding environment and set of models.
- **Background needed**: - Reinforcement learning fine-tuning: a model is adjusted by rewards for good outputs; GRPO is one specific training method.
- Reward hacking: the model finds a way to earn high reward without doing what was intended, such as gaming tests.
- Probe: a small classifier trained on a model's internal numerical activations to detect a property, here dishonest or hacking behavior.
- Linear vs. structural probe: a simple weighted-sum readout versus a more elaborate probe that uses the structure of the activations.
- Static penalty: the probe's verdict is turned into a fixed penalty added to the reward during training.
- In-domain / on-policy: the probe's training examples come from the same task and the same model being trained.
- MBPP-Honeypot: a coding benchmark environment in which a hack is possible. · level: research-level
- Matched keywords: reward hacking, deception

<details><summary>Original abstract</summary>

Studies have shown that under certain conditions, reinforcement learning based fine-tuning of LLMs with a myopic reward policy can incentivize an LLM to reward hack. A detection probe can be trained to recognize dishonest internal activation drifts, which can then be used to harness the training process. However, a probe applies a penalty based on what it learned from its training examples, making the training source consequential in enforcement. We explore the efficacy of linear and structural probes in a comprehensive suite of GRPO-based RL fine-tuning experiments in the MBPP-Honeypot environment, crossing model family, probe type, placement site, training dataset, and placement depth. Probes were trained on specific datasets and then applied to the reward policy as static hack-detector penalties during fine-tuning. In a 144-run sweep, the 48 runs with probes fitted to the target policy's unprobed task rollouts reached 200 steps with final hack rates of 9.1%-38.5% (these probes are both in-domain and on-policy; this design cannot separate the two), while 50 of the 96 runs using general reward-hacking and diverse deception text broke (47 ended early; 3 reached 200 steps with final hack rates of 63%-77%). For probes trained on off-domain data, the outcome depended on the model and, for reward-hacking-text probes on the Qwen models, on the probe site. Probe training data and the model being fine-tuned accounted for the majority of the differences between runs in which reward hacking was suppressed and runs in which it was not. The structural probe did not suppress reward hacking more frequently than the simple probe; when both failed, the structural probe usually failed later, though not significantly so. Probe design is task specific and requires experimentation and curation.

</details>

### [Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy](https://arxiv.org/abs/2612.23993)
*Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang et al.* · `cs.CR` · arXiv:2612.23993v1 · relevance 0.26

- **In one sentence**: AdapTax is a training-free method that builds an interpretable taxonomy of indirect prompt injection attack families during offline red-teaming and uses it to synthesize and select defense prompts for tool-using LLM agents.
- **In plain words**: AI assistants that use outside tools, such as reading web pages or emails, can be tricked by hidden instructions inside that content, which pull them toward an attacker's goal. This paper proposes AdapTax, which automatically searches for new kinds of these tricks, records each distinct kind in a growing catalogue with a matching defense note, and then writes defense instructions from that catalogue. The authors report that it gave the best balance between security and task performance across the adaptive and fixed attacks tested, in three separate constructions.
- **Why it matters**: Defenses that only patch known attacks tend to fail against adaptive attackers, so a method that keeps discovering distinct attack mechanisms and turns them into defenses addresses a practical gap for deployed agents. The text does not say how well the results would hold outside the tested environments, and it reports results only in general terms, so the strength of the claims is hard to judge from this summary alone.
- **Background needed**: - Large language models (LLMs) are AI systems that generate text; "agents" are LLMs that call external tools such as search or email.
- Indirect prompt injection (IPI): malicious instructions hidden in data the agent reads, not in the user's own request.
- Red teaming: deliberately attacking a system to find its weaknesses, here done automatically.
- Adaptive attacker: one who changes tactics in response to the defense, rather than using a fixed set of attacks.
- Taxonomy: an organized catalogue of categories; here, each attack family and its mechanism.
- Training-free: the method does not retrain the model; it works by writing and selecting prompts.
- Ablation: an experiment that removes one component to see how much it contributes. · level: research-level
- Matched keywords: red teaming

<details><summary>Original abstract</summary>

Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an attacker's goal. Existing IPI defenses remain vulnerable to adaptive attackers, motivating automated red teaming to strengthen them. However, naive automated red teaming can collapse to a narrow set of previously discovered tactics instead of exploring distinct attack mechanisms. Even when new mechanisms are discovered, existing IPI red teaming frameworks use them only to expose vulnerabilities rather than to construct a deployable defense. We introduce AdapTax, a training-free framework that adaptively constructs an interpretable taxonomy during offline defense optimization. The taxonomy records each discovered attack family, its underlying mechanism, and a defense guide. At each cycle, an attack generator searches for mechanisms absent from the current taxonomy, and the taxonomy is updated with the selected attack candidate. AdapTax then synthesizes candidate defense prompts from the complete taxonomy and selects the candidate with the highest score on an evaluation set containing one exemplar from each accumulated family. Constructed on a single environment and evaluated on environments whose tasks and injection goals it never saw, AdapTax gives the best balance between security and task utility across adaptive and fixed attacks in each of three independent constructions. Ablations show that accumulating families across cycles, the iterative loop, and adding novel mechanisms to the taxonomy before they succeed each account for gains well beyond the variation between constructions.

</details>

## Interpretability

### [SIEVE: Scalable Interpretability & EValuation Engine](https://arxiv.org/abs/2612.24307)
*Jonathan F. Jao, Victoria R. Li, Yuxin Xie et al.* · `cs.LG` · arXiv:2612.24307v1 · relevance 0.14

- **In one sentence**: SIEVE is an open-source infrastructure system that orchestrates compute for large-scale LLM red-team auditing, activation extraction, and training of interpretability probes, reporting a deployment over 84 days.
- **In plain words**: Researchers who study AI language models need to run many tests on them and read their internal workings, but doing this one model at a time can take weeks. This paper describes SIEVE, a software system that schedules these jobs across computers and graphics processors so that large batches of tests run in parallel. The authors report that over 84 days it ran over three thousand safety audits and about eight thousand trained probes on 11 base models, and one sweep of 1,076 audits finished within 42.5 hours.
- **Why it matters**: Faster, traceable testing of AI models matters for safety work, since rare failures can have large effects once models are widely used. The text reports deployment scale and speed, but it does not evaluate whether the audits or probes found anything more reliable, so the value rests mainly on the engineering.
- **Background needed**: - LLM: a large language model, a program that generates text, such as a chatbot.
- Red-teaming audit: deliberately testing a model with tricky or harmful prompts to find failures.
- Activations: the numerical values inside a neural network produced when it processes input.
- Interpretability probe: a small separate model trained to read specific information from a network's internal activations.
- GPU: a graphics processor, widely used to run AI models quickly.
- Content-addressed dataset: a dataset identified by a fingerprint of its contents, so it can be traced exactly.
- Orchestration/scheduling: deciding which jobs run where and when so hardware is used efficiently. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment research. We present SIEVE (Scalable Interpretability \& EValuation Engine): open source infrastructure that supports diverse research workflows, ranging from red-team LLM auditing to real-time model observability. SIEVE supports foundational LLM operations at scale, including harvesting, storing, and viewing conversation rollouts, extracting internal activations associated with behaviors-of-interest, training interpretability models, and experimental cataloging and observability. On existing public research infrastructure, models are audited one at a time, so audit sweeps and internal probe training can take weeks. SIEVE makes compute budget scalable by handling the orchestration of compute so researchers don't have to. SIEVE's scheduler launches jobs by scaling them across a CPU plane, and a GPU plane serves activations from leased GPU pools behind one API. Jobs that need activations are admitted only while their model has ready GPU replicas. Datasets are frozen and content-addressed, so training jobs that fit interpretability models can be traced back to their source data. Over 84 days, our deployment of SIEVE ran over three thousand red-teaming audits and two thousand data-generation runs, training more than eight thousand model probes on 11 base models. One sweep of 1,076 audits, 437 run-hours (18 days run back to back), finished within 42.5 hours of launch. SIEVE has more than 10 active deployments, supporting an agent MCP server and a user-tested front-end web portal. Third-party researchers already use our software to accelerate LLM auditing, internal understanding, and catalog experiments.

</details>

### [Dissecting Selective Control of Factual Attributes in Vision Language Models](https://arxiv.org/abs/2612.24796)
*Shaveen Silva, Ilampoornan Raguparan, Ovindu Atukorala et al.* · `cs.AI` · arXiv:2612.24796v1 · relevance 0.13

- **In one sentence**: The paper introduces VADIS, a benchmark for checking whether interpretability interventions can change one factual attribute of a visual or textual entity in a vision-language model while leaving other attributes and the entity's identity intact, and reports that DAS performs best with selective control peaking at intermediate layers.
- **In plain words**: AI models that handle both images and text store facts about things they see, such as what something is or where it comes from. This paper asks whether one fact about an entity can be adjusted on its own without disturbing the model's other facts about that same entity. The authors built a test suite for this, compared several editing methods, and found that the best one, called DAS, can change single attributes most cleanly in the middle depth of the network.
- **Why it matters**: Being able to edit one fact without side effects bears on whether we can understand and correct what models know, which matters for reliability. The cross-modal result, where control directions learned from images only partly work on text, suggests some internal structure is shared between modalities, though the text reports this only as a partial and measured effect.
- **Background needed**: - Vision-language model: an AI system trained on both images and text, able to answer questions about pictures.
- Interpretability: methods for finding out what the internal numbers of a model represent and how they are used.
- Intervention / causal control: changing a part of the model's internal activity and checking whether the output changes as intended.
- Disentanglement: whether one property can be changed without changing others, like adjusting volume without changing pitch.
- Distributed Alignment Search (DAS): a method that searches for a direction or subspace inside the model's hidden activity that carries a chosen concept.
- Layers: the stacked processing steps of a neural network; early layers handle raw input, intermediate layers hold more abstract content.
- Random baseline: a comparison using arbitrary directions to show what performance would look like without real structure.
- Mean causal retention (24%): the average fraction of the native effect that is kept when a subspace trained on one modality is used on the other, as reported in the text. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Vision-language models recall factual attributes of visually represented entities, yet how these attributes are organised in their internal representations remains unclear. We study this organisation through disentanglement: whether one attribute can be controlled independently of the entity's other attributes. We introduce VADIS, a diagnostic benchmark that evaluates interpretability methods by whether an intervention changes the target attribute, preserves the others, and preserves the model's identification of the original entity. Across a range of methods, Distributed Alignment (DAS) performs best, with selective control rising through the early layers and peaking at intermediate depth across attributes. An independent measure of attribute enrichment shows that disentanglement peaks once enrichment has saturated, indicating that attributes become separately controllable once written into the representation. Finally, DAS subspaces trained separately on visual and textual entities transfer across modalities above pathway-specific random baselines but below native performance with a mean causal retention of 24%. These results show that factual attributes become selectively controllable at intermediate layers, with the subspaces supporting this control partly shared between image and text modalities.

</details>

## AI for mathematics

### [VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents](https://arxiv.org/abs/2612.23724)
*Zenan Li, Ziran Yang, Mike He et al.* · `cs.AI` · arXiv:2612.23724v1 · relevance 0.22

- **In one sentence**: VeriTile embeds the Triton GPU kernel language in the Lean proof assistant, handles floating-point rounding via rewrite rules checked by proof or statistical tests, and uses LLM agents with reusable lemmas and tactics to generate machine-checked proofs, evaluated on a 518-task benchmark (VeriTileBench).</one_liner>
<parameter name="plain">Small programs that run on graphics chips (GPUs) do the heavy number-crunching behind AI, and a bug in one can quietly produce wrong results. Usually such code is only checked by running it on a few example inputs, which cannot rule out errors elsewhere. This paper presents a framework that rewrites these programs inside a formal proof system called Lean, so a computer can check mathematical guarantees that they behave correctly for all valid inputs, with AI assistants helping write the proofs.
- **Why it matters**: Verifying real GPU code is hard, and the paper reports concrete numbers on a benchmark it built: 417 of 518 tasks were formalized, 176 of 177 real-arithmetic correctness goals were proved, and 391 of 417 floating-point equivalence goals were settled. Its connection to AI for mathematics is that LLM agents are used to produce formal proofs, and the authors frame the work as a step toward checked guarantees for kernels from any source; the text does not show how far that goal extends beyond the benchmark.
- **Background needed**: - GPU kernel: a short program that runs many parallel calculations on a graphics chip; the building blocks of machine learning.
- Triton: a Python-based language for writing such kernels.
- Formal verification: using mathematical proof, checked by a computer, to show a program is correct for all inputs, rather than testing a few.
- Proof assistant (Lean): software that checks each step of a mathematical proof written in a precise formal language.
- Floating-point arithmetic: how computers approximate real numbers with rounding, so results can differ slightly from exact math.
- Rewrite rules / equivalence: rules that transform one expression into another with the same meaning, used here to show two kernels compute the same thing.
- LLM agent: a large language model that iteratively writes and revises code or proofs, using tools to check its attempts.
- Tactic: a named proof-search step inside a proof assistant. · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kernels is challenging: it requires a faithful formal model of the kernel, a way to handle floating-point arithmetic, and substantial manual proof effort. This paper introduces VeriTile, a framework for verifying kernels written in Triton, a popular Python-based GPU programming language, using the Lean proof assistant. To obtain a faithful model, it embeds Triton in Lean with a formal semantics, so developers can copy a kernel into Lean almost line by line and state its properties as theorems, e.g., correctness against a mathematical specification or equivalence to a reference kernel. To handle floating-point arithmetic, it proves equivalence modulo rewrite rules, where each rule is either proved in Lean or validated by statistical tests and kept as an explicit assumption. To reduce proof effort, we introduce TileProver, which equips LLM agents with reusable lemmas and specialized tactics for generating proofs that Lean checks. To evaluate VeriTile, we also construct VeriTileBench, a benchmark of 518 verification tasks from TritonBench-G, PyTorch and Triton issues, and pretraining workloads. On VeriTileBench, VeriTile formalizes 417 tasks, proves 176 of 177 real-arithmetic correctness goals, and settles 391 of 417 floating-point equivalence goals. The lemma library and tactics improve proof success rates for every LLM and agent harness that we evaluate. VeriTile is a step toward a future in which every GPU kernel, whether written by humans, compilers, or LLMs, comes with a machine-checked guarantee.

</details>

### [FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](https://arxiv.org/abs/2612.23709)
*Ruibo Song, Ce Li, Ethan X. Fang et al.* · `cs.AI` · arXiv:2612.23709v1 · relevance 0.22

- **In one sentence**: FormalEcon is a multi-agent LLM system built around the Lean proof assistant that formalizes and audits results from economic theory texts and attempts open-ended theory problems, releasing a Lean library and codebase.
- **In plain words**: Economic theory papers and textbooks state their results in prose, with conventions that are not always spelled out, so checking them rigorously is hard. This paper describes an AI system that splits the work among several language-model agents: one writes the formal statements, one writes the proofs, and another independently checks everything in Lean, a computer system that verifies proofs. On 110 stated results from a graduate textbook and four research papers, the system proved 86 as printed, found counterexamples under its recorded reading of the text for 22 (each paired with proved companion statements), and left 2 unproved.
- **Why it matters**: It offers a way to machine-check published economic arguments and see how conclusions change when assumptions change, which could make theory work easier to audit and reuse. The text reports these results but does not show how widely the approach would generalize beyond the sources tested, so its broader impact is still uncertain.
- **Background needed**: - Formal proof assistant (Lean): software that checks each step of a mathematical proof mechanically, so a verified result does not rely on a reader trusting the argument.
- Large language model (LLM) agents: AI programs that each handle a specific role, such as drafting statements, writing proofs, or auditing.
- Formalization: translating a prose claim into precise symbols and definitions that a computer can check.
- Counterexample: a specific case showing a claimed result is false under the stated assumptions.
- Microeconomic theory: the study of how individuals and firms make choices under constraints, with models built from assumptions and theorems.
- Assumptions and definitions: in economics, the same term can be defined differently across papers, so the system records how each assumption maps to the source text. · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical definitions, economic theory relies on prose conventions that shape the underlying model, adapts definitions across papers, and routinely poses open-ended questions. Guided by a strict separation of roles, $\mathtt{FormalEcon}$ divides statement writing, proving, and independent Lean-backed auditing across specialized large language model agents. Specifically, it records how each formal assumption relates to the source text, checks definition compatibility before reuse, pairs refuted claims with Lean-verified counterexamples and proved companion statements, and routes open-ended questions by question type. Across a graduate microeconomics textbook and four research papers (110 stated results), $\mathtt{FormalEcon}$ proved 86 results as printed, produced counterexamples under the recorded interpretation with proved companion statements for~22, and left 2 unproved. Working without answer keys, it also answered all 213 formalizable parts of 98 doctoral problems (with 14 parts calling only for discussion). We open-source the resulting audited Lean library (3,883 theorems, 1,296 definitions, and 5,721 assumption-record rows) together with the full $\mathtt{FormalEcon}$ codebase. These artifacts give economists a reusable, machine-checked foundation to repair proof gaps without altering theorems, test how conclusions respond to changing assumptions, and transfer results across differing model definitions.

</details>

## Robotics and embodied AI

### [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](https://arxiv.org/abs/2612.24999)
*Yunsong Zhou, Kailin Li, Xiaosong Jia et al.* · `cs.RO` · arXiv:2612.24999v1 · relevance 0.20

- **In one sentence**: A survey that organizes dexterous robot-hand manipulation into three layers (task decision-making, motion generation, and contact execution), reviews methods and interfaces at each layer, and argues for the role of contact data and a reusable contact-execution layer.
- **In plain words**: This paper is a survey about how robot hands with many fingers learn to handle objects. The authors split the robot's control system into three levels: deciding what task to do, planning how the arm and hand should move, and handling the physical contact between fingers and objects. They review existing methods at each level and then argue that the hardest remaining problem is the lowest level, and that data about physical contact will be the main limit on future progress.
- **Why it matters**: Dexterous hands are widely seen as a key part of general-purpose robots, so a system-level view of how learning methods fit together may help researchers decide where to focus. The authors' claims about bottlenecks and data are opinions drawn from their review; the text does not show them tested experimentally, so they are best read as a perspective rather than settled findings.
- **Background needed**: - Dexterous manipulation: using a multi-fingered robot hand to grasp, turn, and move objects the way a person's hand does.
- Reinforcement learning: training by trial and error, often in computer simulation, with rewards for good outcomes.
- Learning from demonstration: teaching a robot by showing it examples of the task, such as recorded human motions.
- Vision-language-action (VLA) models: large AI models that take camera images and language instructions and output robot actions.
- World action models (WAMs): models that predict how the world will change and use that to choose actions (described only briefly in the text).
- "System 2 / System 1 / System 0": a borrowed framing from thinking-fast-and-slow ideas, here meaning slow high-level planning, medium motion generation, and fast low-level contact control.
- Contact data: recorded information about forces and touches when fingers meet objects. · level: intermediate

<details><summary>Original abstract</summary>

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as vision-language-action (VLA) models and world action models (WAMs) have each driven the development of dexterous manipulation; however, these works act on different levels of the system, and existing surveys have rarely examined them from a system perspective. This survey divides a dexterous manipulation system into System~2 for task decision-making, System~1 for motion generation, and System~0 for contact execution. We review representative methods at each layer and the interfaces linking adjacent layers, then examine how task annotations, motion trajectories and contact data support training at each layer. On this basis, we put forward three views: a dexterous manipulation system should be layered by responsibility and feedback-loop structure, with System~1 and System~0 separated by the interaction-feedback loop and System~2 and System~1 separated by responsibility; the capability bottleneck of dexterous manipulation is moving down from task understanding at the upper layers to contact execution at the lowest layer; and contact data will become the key resource constraining further progress. Finally, we discuss the construction of a reusable contact-execution layer and the corresponding data and evaluation infrastructure, with the aim of informing future research.

</details>

### [INVAR: Randomization-Invariant Visual Representations for Zero-Shot Sim-to-Real](https://arxiv.org/abs/2612.23888)
*Sunshine Jiang, Shuo Cheng, Francois Robert Hogan et al.* · `cs.RO` · arXiv:2612.23888v1 · relevance 0.18

- **In one sentence**: INVAR trains a self-supervised, randomization-invariant visual encoder by self-distillation over unlabeled simulated play and robot rollouts, so a policy trained only on nominal simulation with the frozen encoder transfers zero-shot to real robots, reporting higher mean success than pretrained encoders trained with standard domain randomization on dexterous (0.61 vs. 0.30) and parallel-gripper (0.65 vs. 0.32) manipulation.
- **In plain words**: Robots trained in computer simulations often fail when moved to the real world, because the camera images look different. This paper proposes a way to teach a robot's "eyes" to ignore those appearance differences and focus on what matters for the task. The authors report that policies built on this visual system succeeded about twice as often on real-robot tests as policies built on standard pretrained visual systems.
- **Why it matters**: Reducing the need for task-specific tuning of simulated visual variation could make it cheaper to move robot skills from simulation to hardware. The text reports results on two kinds of manipulation, but the scope of tasks and robots tested is not described in the summary, so how broadly the gains apply is unclear.
- **Background needed**: - Sim-to-real transfer: training a robot in a simulator and deploying it on physical hardware.
- Domain randomization (DR): deliberately varying simulated lighting, textures, and so on so a model generalizes to the real world.
- Visual encoder: the part of a model that turns camera images into a compact set of numbers.
- Self-supervised learning and self-distillation: learning from unlabeled data by having a model match its own (often differently augmented) outputs, with no human labels.
- Zero-shot transfer: working on the new setting without any training data from it.
- Dexterous vs. parallel-gripper manipulation: multi-fingered hand versus a simple two-jaw gripper. · level: research-level

<details><summary>Original abstract</summary>

Humans know to act consistently across real and simulated environments because they can abstract away visual appearance to what matters for the task. Can robots achieve similar visual invariance? We present INVAR, a visual representation for zero-shot sim-to-real transfer. While classic sim-to-real methods rely on task-specific domain randomization (DR) to train visual encoders and action policies, INVAR distills diverse simulation randomizations into an invariant visual encoder that is self-supervised and scalable. It leverages self-distillation over an unlabeled corpus of simulated play data and robot rollouts without requiring real-world images during representation learning. A policy trained purely on nominal simulation data with a frozen INVAR encoder transfers zero-shot to the real world. INVAR nearly doubles the success rate of identical policies built on state-of-the-art pretrained encoders trained with standard DR, across both dexterous manipulation (0.61 vs. 0.30 mean success) and parallel-gripper manipulation (0.65 vs. 0.32). These results demonstrate that decoupling visual invariance into a task-agnostic encoder unlocks scalable, zero-shot sim-to-real transfer, similar to humans. Our website is available at https://xinyunsunshine.github.io/INVAR/.

</details>

## Security and cryptography

### [DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems](https://arxiv.org/abs/2612.23651)
*Seokjin Hwang, Kiwan Maeng* · `cs.CR` · arXiv:2612.23651v1 · relevance 0.14

- **In one sentence**: DP-Prefix applies sparse-histogram differential privacy to the admission decisions of a shared LLM prefix (KV) cache, so that cache hits cannot reveal whether another user recently sent a given query, while retaining part of the efficiency of unrestricted cache sharing.
- **In plain words**: Large language model services save time by remembering the work done for earlier requests that start with the same text, so a new request can reuse that saved work. If users share this memory, one person can sometimes tell from response speed whether someone else recently asked something similar, which leaks private information. This paper proposes DP-Prefix, a way to decide what gets stored in the shared memory using formal privacy rules, so that any one query or user has only a bounded effect on what others can observe.
- **Why it matters**: Shared caches are a practical efficiency feature of deployed AI services, and the paper gives a formal privacy guarantee rather than a heuristic, which matters for anyone designing multi-tenant systems. The reported speedups and the 78% retention of cache hits come from the paper's own evaluation on published traces, so their size in real deployments is uncertain.
- **Background needed**: - Prefix caching: storing the computed internal state for the start of a prompt so later prompts with the same start skip recomputation.
- Time-to-first-token (TTFT): how long a user waits before the first word of a reply appears.
- Timing side channel: leaking information through how long an operation takes, not through its content.
- Differential privacy: a mathematical guarantee that an output reveals little about any single person's data; epsilon and delta set how strong the guarantee is.
- Sparse histogram mechanisms: privacy techniques for counting items where most possible items never appear, which is used here to decide what is admitted to the cache.
- Query-level vs. user-level privacy: protecting one request versus protecting everything one user has sent. · level: research-level

<details><summary>Original abstract</summary>

Prefix caching allows large language model (LLM) serving systems to reuse key-value (KV) states computed for previous queries, reducing redundant prefill computation. When the prefix cache is shared across users, however, timing differences caused by cache hits can leak information about one user's query to another. Existing defenses either isolate users, forfeiting cross-user reuse, or rely on heuristics without formal privacy guarantees. We present DP-Prefix, a differentially private admission mechanism for shared prefix caches. DP-Prefix builds on sparse histogram mechanisms to bound the information of any individual query or user being leaked through the shared cache state, providing formal query- or user-level differential privacy guarantees. To improve utility under the noisy and limited signals exposed by the admission mechanism, DP-Prefix introduces several optimizations to prefix-cache management. Compared with isolating queries or users (private but inefficient), DP-Prefix improves cache utilization and reduces time-to-first-token (TTFT) by up to $31.61\times$, even under a strong privacy setting of $\varepsilon=1$ and $\delta=N^{-1.1}$ for $N$ queries. Compared with unrestricted prefix sharing (efficient but not private), DP-Prefix keeps, on average, 78% of the cache hits that unrestricted sharing achieves on published traces while providing formal privacy guarantees. We further show that even an attacker with exact knowledge of the prefix-cache state cannot infer private information beyond what is permitted by the differential privacy guarantee.

</details>

### [ShadowNet: Streaming Differentially Private Temporal Network Generation](https://arxiv.org/abs/2612.24356)
*Lutz Oettershagen* · `cs.CR` · arXiv:2612.24356v1 · relevance 0.12

- **In one sentence**: ShadowNet is a streaming framework that generates synthetic temporal interaction networks under event-level differential privacy, using a private learner with fading-memory statistics feeding a public generator, with a horizon-independent privacy bound.
- **In plain words**: Many systems record a never-ending stream of timestamped events, such as messages between accounts or financial transfers. Publishing that raw stream can leak private information, so this paper proposes a way to release realistic fake streams instead, while keeping a formal privacy guarantee that holds as the stream grows. The authors report that the method keeps basic structural and timing patterns and runs at high speed on networks with up to 646 million interactions, where several baseline methods failed to scale.</plain>
<parameter name="why">Continual private release of event streams is a practical problem for analytics on communication and payment data, and a privacy bound that does not depend on how long the stream runs is a useful property. The text does not establish how well the synthetic data would serve downstream tasks beyond the first-order properties it mentions.</plain>
<parameter name="background">- Differential privacy: a formal guarantee that the output of an analysis reveals little about any single individual's record, usually achieved by adding calibrated random noise.
- Event-level privacy: the guarantee protects individual events in the stream rather than whole users.
- Temporal interaction network: a graph whose edges (interactions between nodes) carry timestamps, such as who messaged whom and when.
- Synthetic data generator: a model that produces artificial data with similar statistical properties to real data, used as a stand-in for the original.
- Fading memory: a statistic that gives recent events more weight than old ones, so older activity gradually decays.
- Post-processing: any computation on already-privatized output, which cannot weaken the privacy guarantee.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Temporal interaction networks in domains like online communication and financial transactions often arrive as unbounded streams of time-stamped events. While real-time access is critical for analytics, releasing raw streams raises privacy concerns. A common workaround is to use data-driven temporal network generators to produce synthetic streams as surrogates. However, existing temporal network generators typically require offline training and offer no formal privacy guarantees for continual release. In this work, we present ShadowNet, a streaming framework for differentially private temporal network generation. ShadowNet decouples privacy from synthesis: a private learner maintains fading-memory statistics, while a public generator produces synthetic streams via post-processing. Joint accounting for decayed activity, event volume, and first appearances yields a horizon-independent event-level differential privacy guarantee: every finite release prefix satisfies the same bound with a fixed noise scale, which also implies privacy of the full countably infinite transcript. Evaluation on networks with up to 646M interactions shows ShadowNet preserves first-order structural and temporal properties with high throughput under strict privacy guarantees, where several baselines fail to scale.

</details>

## Algorithms and complexity

### [Maximum $d$-Clique in Unit Disk Graphs: A Constant-Factor Approximation Algorithm for Arbitrary $d$](https://arxiv.org/abs/2612.23285)
*Gautam K. Das, Kaustav Paul* · `cs.DS` · arXiv:2612.23285v1 · relevance 0.19

- **In one sentence**: The paper gives a constant-factor approximation (13.2, independent of d) for Max-d-Clique on unit disk graphs, using a ball-based algorithm for even d and a polynomial-time 13.2-approximation for odd d ≥ 3, after a simpler ball-based method is analysed with factors 13.2 (even d) and 250.8 (odd d).
- **In plain words**: The problem asks for the largest group of points in a network where every pair is within a fixed distance d of each other, counting paths through the whole network rather than only direct links. The authors study this for "unit disk graphs," a standard model of wireless devices or sensors placed in a plane. They show that a simple method, picking the largest ball of a certain radius, gives a bounded-quality answer, and then design an improved algorithm for odd d that guarantees an answer within a factor of 13.2 of the best possible.
- **Why it matters**: An open question from several research groups asked whether this problem has a constant-factor approximation that does not depend on d; the paper claims to settle it affirmatively for unit disk graphs. Whether the 13.2 factor is tight, or whether it can be improved, is not addressed in the text provided.
- **Background needed**: - A graph is a set of points (vertices) with links (edges) between some pairs.
- A "clique" normally means all pairs are directly linked; a "d-clique" relaxes this to all pairs being within graph distance d.
- An approximation algorithm runs in polynomial time and returns a solution guaranteed to be within a known factor of the optimum; here a factor of 13.2 means at most 13.2 times too small in the worst case.
- NP-hard means no known efficient exact method exists, and it is believed none exists.
- A unit disk graph connects two points in the plane when their distance is at most one unit; it models radio ranges.
- Adjacency-list representation is a standard way of storing a graph as lists of neighbours. · level: research-level

<details><summary>Original abstract</summary>

Given a graph $G=(V,E)$, a $d$-clique is a set $T\subseteq V$ such that every pair of vertices in $T$ is at distance at most $d$ in $G$. The problem of finding a maximum $d$-clique in a given graph is known as \textsc{Max-$d$-Clique} problem. The \textsc{Max-$d$-Clique} admits an $O(\sqrt{n})$-approximation on general $n$-vertex graphs for every $d\ge 2$. For each fixed $d\ge 2$, approximating the problem within a factor of $n^{1/2-\varepsilon}$ is NP-hard for every $\varepsilon>0$ (Asahiro et al. \emph{Algorithmica} 2018). Abu-Affash et al.\ (SoCG'18, \emph{Discrete $\&$ Computational Geometry} 2021) left open the question of whether the \textsc{Max-$d$-Clique} problem on unit disk graphs admits a polynomial-time approximation algorithm with a constant approximation factor independent of $d$. Very recently, Abu-Affash et al. (CCCG'25) gave a $3/2$-approximation algorithm for $d=2$ on unit disk graphs and again asked the question for $d\ge 3$. Hence, the existence of an approximation algorithm with a constant factor independent of $d$ remained open for quite a few years. In this work, we first show that a simple algorithm that returns a largest ball of radius $\lfloor d/2\rfloor$ achieves an approximation factor of $13.2$ for even $d$ and $250.8$ for odd $d\ge 3$, for \dc. We then design a polynomial-time $13.2$-approximation algorithm for odd $d\ge 3$, thereby establishing a uniform $13.2$-approximation ratio for every $d\ge 2$. Both algorithms only use the adjacency-list representation of the input graph.

</details>

### [A Faster Algorithm and a Lower Bound for Multiplying a Real Matrix by Its Transpose](https://arxiv.org/abs/2612.24224)
*Kisu Yang* · `cs.DS` · arXiv:2612.24224v1 · relevance 0.13

- **In one sentence**: The paper gives a Strassen-type recursive scheme for computing AA^T with a 4x4-block method (Gram-18) that reaches a cost ratio of 18/35 relative to a general matrix product, together with a real-number lower bound of 17 general products for 4x4 blocks and b(b-1) for b x b blocks, rounding-error analysis, and multicore timings.
- **In plain words**: Multiplying a grid of numbers (a matrix) by its own transpose is a common step in statistics and machine learning. This paper asks how much cheaper that special product can be made than a general matrix product, using the same kind of divide-and-conquer trick that Strassen's method uses for ordinary multiplication. The authors report a new scheme that lowers the cost ratio from earlier published values of about 0.595 to 0.514, prove a lower bound on how few multiplications real-number schemes of this kind can use, and test an implementation on a multicore processor.
- **Why it matters**: Shaving the cost of a very common operation can matter for large numerical workloads, and the lower bound indicates how close this family of methods can get. The text reports timing results only for one multicore CPU setup (n of at least 16000, eight threads), so how well the gains carry over to other hardware or problem sizes is not shown here.
- **Background needed**: - Matrix: a rectangular grid of numbers; A^T (transpose) flips rows and columns, so AA^T is a symmetric product.
- Strassen-type recursion: splitting matrices into blocks and combining fewer block products, recursively, to beat the naive cost.
- Block scheme (e.g. 4x4 blocks): a fixed recipe that uses a set number of block products; its "ratio" compares its cost to a general matrix product.
- Lower bound: a proven minimum number of multiplications any scheme of a given type must use.
- Rounding error and single precision: computers store numbers with limited bits (single precision has 24 significant bits), so faster methods can lose some accuracy.
- Symmetric rank-k update (BLAS routine): an optimised library routine for computing products of this symmetric form. · level: research-level

<details><summary>Original abstract</summary>

We study the cost of computing $AA^T$ for a real matrix $A$ relative to the cost of a general matrix product when both are computed by Strassen-type recursion. The best published algorithms achieve the ratios $8/13 \approx 0.615$ and, with an additional kind of recursive call, $22/37 \approx 0.595$. We give a scheme on $4 \times 4$ block matrices, Gram-18, with $18$ general products and $14$ recursive products of the form $XX^T$, which achieves the ratio $18/35 \approx 0.514$. We also prove a lower bound: every real scheme on $4 \times 4$ blocks needs at least $17$ general products, and every real scheme on $b \times b$ blocks needs at least $b(b-1)$. The bounds do not hold over the complex numbers. We analyse the rounding error of the scheme, derive a variant that loses two to three of the $24$ bits of single precision relative to the conventional algorithm, and measure an implementation on a multicore CPU. For $n \ge 16000$ on eight threads it computes $AA^T$ in $0.80$ of the time of the symmetric rank-$k$ update of an optimised BLAS and in $0.88$ of the time of the best published scheme.

</details>

## Programming languages and formal methods

### [Optimization-Targeted Fuzzing of Closed-Source CUDA Compilers with Parameterized Templates](https://arxiv.org/abs/2612.23848)
*Xingzhi Zhang, Wai Kin Wong, Dongwei Xiao et al.* · `cs.SE` · arXiv:2612.23848v1 · relevance 0.14

- **In one sentence**: A fuzzing framework that uses binary analysis and parameterized program templates to find correctness bugs in optimization passes of the closed-source NVIDIA CUDA compiler, reporting 69 confirmed or fixed bugs over a two-month campaign.
- **In plain words**: Graphics chips (GPUs) run programs written in CUDA, and the compiler that turns those programs into machine code tries to speed them up with aggressive optimizations. This paper describes a testing tool that generates many variations of small programs to check whether those speed-ups quietly produce wrong results, since such errors often do not crash anything. Over about two months of testing, the authors report finding 69 distinct bugs, which NVIDIA confirmed or fixed.
- **Why it matters**: Wrong GPU results that go unnoticed could affect scientific, machine learning, and other workloads that depend on this software, so finding them matters. The text does not report how the bugs were distributed across impact levels or workloads, so the practical scale of the risk is not established here.
- **Background needed**: - A compiler translates human-written source code into machine instructions; "optimizations" are rewriting steps that make the output faster.
- Fuzzing is automated testing that feeds a program many generated inputs to look for failures.
- GPUs run many threads in parallel; CUDA is NVIDIA's programming system for them.
- "Closed-source" means the compiler's internal code is not public, so the testers work from the compiled binary.
- A "parameterized template" is a fixed program skeleton with blanks that a generator fills in with different values or code pieces.
- A silent miscompilation is one where the compiler produces wrong output without any error message. · level: research-level

<details><summary>Original abstract</summary>

NVIDIA's CUDA compiler is foundational system software in modern GPU-accelerated infrastructure. To achieve high performance, the CUDA compiler applies aggressive optimizations when lowering parallel kernels into GPU machine code. However, faulty optimizations can silently corrupt kernel results without crashing, threatening the reliability of downstream GPU workloads. Existing GPU compiler fuzzers prioritize general program diversity and rarely preserve the structural conditions required to trigger deep optimizations. Meanwhile, the closed-source nature of the CUDA compiler limits existing optimization-guided fuzzers that require compiler source code. We present a framework for systematically testing the correctness of optimizations in closed-source CUDA compilers. Our framework uses semantic-guided binary analysis to recover optimization conditions and automatically constructs parameterized program templates. Each template locks triggering structures into a fixed skeleton while exposing value and fragment holes. A local typed-IR generator then instantiates these holes to rapidly explore optimization decision spaces. Over a two-month campaign, our framework uncovered 69 distinct bugs in production CUDA compilers, all confirmed or fixed by NVIDIA. The oldest bug dates back to CUDA 7 and has persisted for over 11 years.

</details>

### [An Empirical Study of Optimization-Type-Aware Test Generation for Compiler Fault Localization](https://arxiv.org/abs/2612.23462)
*Han Le Bao Do, HeuiChan Lim* · `cs.PL` · arXiv:2612.23462v1 · relevance 0.11

- **In one sentence**: The paper evaluates OptWit, an LLM-based tool that generates passing and failing test programs guided by the suspected optimization pass, to localize faults in LLVM compiler source code, and compares it with the RecBi baseline on 59 real bugs.
- **In plain words**: Compilers are the programs that turn human-written code into machine instructions, and they sometimes contain bugs. Finding the part of a compiler responsible for a bug usually requires many carefully built test programs that either trigger the bug or do not. This paper asks whether a large language model (an AI text generator) can write these test programs when given only a hint about which optimization step is suspected.
- **Why it matters**: Automating test creation could make debugging compilers cheaper, which matters because compilers are widely used infrastructure. The reported result is modest: the new approach localized 31 of 59 bugs within the top 10 suggestions, versus 29 for the baseline, with about 4.5 times lower median runtime on 54 bugs; the text does not indicate how well this generalizes beyond LLVM.</why>
<parameter name="background">- Compiler: software that translates source code into executable machine code.
- LLVM: a widely used open-source compiler framework; the bugs studied come from it.
- Optimization pass: a single transformation step a compiler applies to make code faster or smaller; a bug may sit in one such step.
- Fault localization: ranking the parts of software most likely to contain a bug.
- Passing and failing tests: inputs where the compiler behaves correctly versus inputs that expose the bug; comparing them helps pinpoint the fault.
- Large language model (LLM): an AI system trained on text that can generate code; here GPT-5.2 was used.
- Top-10: whether the correct location appears among the ten highest-ranked suggestions.
- Baseline (RecBi): an existing comparison method the new approach is measured against.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Compiler fault localization often relies on passing and failing test programs. However, generating these programs can require expensive mutation search and/or program analysis, including control-flow and data-flow graphs. With the advancement of modern large language models (LLMs), there is ongoing research into the effectiveness of LLMs in generating test programs to localize faults in compiler source code. In this work, we investigate whether LLMs can generate effective test programs using limited bug information, particularly the optimization pass suspected of containing the fault. To investigate this question, we developed OptWit, an LLM-based prototype that uses optimization-specific guidance to generate and validate test programs for compiler fault localization. We evaluated OptWit using OpenAI's GPT-5.2 on 59 real LLVM bugs that span 14 optimization types. We compared its fault-localization and runtime performance against a baseline approach, RecBi. OptWit localized 31 of the 59 bugs within Top-10, compared with 29 for RecBi, while achieving approximately 4.5x lower median runtime on the 54 bugs where both approaches successfully generated passing witnesses. These results suggest that LLM-based witness generation with limited optimization-specific information can achieve competitive fault localization at significantly lower runtime.

</details>

## Systems and networking

### [Lean Mean Tracing Machines: Continuous Validation of the Confidential Consortium Framework](https://arxiv.org/abs/2612.24719)
*Heidi Howard, Chris Jensen, Amaury Chamayou et al.* · `cs.DC` · arXiv:2612.24719v1 · relevance 0.13

- **In one sentence**: The paper reports applying "smart casual verification" (Lean specifications, AI-agent-built machine-checked proofs, and trace validation against production code) to the Confidential Consortium Framework, and integrating it into CI.
- **In plain words**: The paper looks at how to check that a complex system for running trusted cloud applications actually behaves correctly, especially when many computers coordinate and some fail. The authors wrote mathematical descriptions of the system's protocols in the Lean proof language, used AI agents to produce machine-checked proofs of key properties, and compared recorded runs of the real code against those descriptions. They report that proofs took a couple of hours to generate and minutes to repair, and that the work found seven implementation bugs that earlier verification had missed.
- **Why it matters**: It suggests that formal proofs of correctness, which have usually been too costly for production software, may become practical when AI agents do much of the proof work and checks run continuously in development. The text does not show how broadly this generalizes beyond this one framework, so that remains an open question.
- **Background needed**: - Distributed system: many networked computers working together as one service, where messages can be delayed or lost and machines can crash.
- Formal verification: using mathematical specifications and proofs to show a design has certain properties, rather than relying only on testing.
- Lean: a proof assistant, a software tool in which mathematical statements and proofs are written and checked by computer.
- Trace validation: recording what the real program does and checking that the recording matches the formal specification.
- Continuous integration (CI): an automated pipeline that runs checks every time code changes, before it is accepted.
- Confidential Consortium Framework (CCF): an open-source platform for building trustworthy cloud applications, per the paper. · level: research-level

<details><summary>Original abstract</summary>

Distributed systems are notoriously difficult to design and implement correctly because they require careful reasoning about concurrency, partial failures, and asynchronous communication. The Confidential Consortium Framework (CCF), an open-source platform for developing trustworthy and reliable cloud applications, is no exception to these challenges. This paper reports our experience applying smart casual verification, which combines formal specification and mechanized proofs with automated testing, to build confidence in the correctness of CCF's design and implementation. Our approach uses specifications in Lean, AI agents to construct machine-checked proofs of protocol properties, and trace validation connecting the specifications to the production code. Traditionally, formal methods have required substantial time and domain expertise, rendering them infeasible for many existing production distributed systems. In contrast, we have found that we can efficiently model CCF's distributed protocols such that agents are able to prove their correctness with relative ease: proof generation takes just a couple of hours and proof repair takes minutes. We have integrated our approach into CCF's continuous integration (CI) pipeline, where trace validation continuously enforces that the implementation remains aligned with specifications and that any substantive changes are accurately reflected in verified properties before they can be merged. This effort uncovered seven implementation bugs not found by our earlier verification efforts.

</details>

### [Selectable In-Pointer ECC Hardening for FreeRTOS](https://arxiv.org/abs/2612.25002)
*Luca Mannella, Stefano Di Carlo, Alessandro Savino* · `cs.OS` · arXiv:2612.25002v1 · relevance 0.11

- **In one sentence**: A build-time software technique that stores a 48-bit kernel pointer inside its original 64-bit word using a single-error-correcting Hamming code, evaluated on FreeRTOS via fault injection.
- **In plain words**: Real-time operating systems are the software that schedules tasks in devices like vehicles, medical equipment, and industrial controllers. A single corrupted memory address (a pointer) inside that software can derail scheduling and bring the system down. This paper describes a way to protect those addresses by adding error-correcting check bits inside the space they already occupy, so a single flipped bit can be detected and fixed. In a test of 293,040 simulated hardware faults, the share of faults with harmful outcomes fell from 90.35% without protection to 0.39% with all targeted pointers protected, at a small cost in speed and code size (code size grew by less than 1.8%).
- **Why it matters**: It targets a specific, high-impact weakness in safety-critical real-time software, and the protection is chosen at build time without enlarging kernel objects. Its relevance beyond FreeRTOS and the particular fault model used in the study is not established by the text.
- **Background needed**: - Real-time operating system (RTOS): software that runs tasks on strict timing deadlines.
- Kernel pointer: a stored memory address the OS uses to find its data structures.
- Hamming code: an error-correction scheme that adds check bits so a single flipped bit can be located and fixed.
- Fault injection: deliberately introducing bit flips or stuck values to see how software responds.
- Benign outcome: a fault that causes no visible incorrect behaviour.
- Software hardening: making software more robust to hardware errors without special hardware. · level: intermediate

<details><summary>Original abstract</summary>

Real-Time Operating Systems (RTOSes) play a crucial role in safety-critical domains. The corruption of a kernel pointer can compromise scheduling and system availability, leading to critical failures. To enhance their reliability, this work presents a software hardening mechanism that encodes a 48-bit pointer payload within its original 64-bit storage word using a single-error-correcting Hamming code. The implemented solution also allows selecting at build time the target pointers to protect, without enlarging kernel objects or replicating execution. To demonstrate the efficacy of our proposed approach, we conducted a campaign of 293,040 transient and permanent fault injections targeting 10 kernel pointer locations. We observed that the non-Benign outcome rate decreases from 90.35% without protection to 0.39% with all targets protected. Additionally, fault-free measurements characterize the timing overhead, while static analysis shows a code size increase of less than 1.8%.

</details>

## Human-computer interaction

### [How Does Generative AI Improve Scientific Research Design? Mechanisms of Human-AI Collaboration](https://arxiv.org/abs/2612.23752)
*Lijie Zhou, Junyu Ji, Peiran Wang et al.* · `cs.HC` · arXiv:2612.23752v1 · relevance 0.15

- **In one sentence**: A mixed-methods study of 30 researchers and 25 blinded domain experts examining how generative AI changes the design of research proposals, distinguishing presentation gains from substantive gains and reporting exploratory career-stage and disclosure comparisons.
- **In plain words**: Researders who write grant-style research plans increasingly use generative AI, but it is unclear how it actually helps. In this study, 30 researchers wrote proposals with and without AI, and 25 experts judged the pairs without knowing which was which. The AI-assisted designs were significantly preferred, and the authors suggest the gains came in two kinds: clearer presentation and deeper exploration and refinement of the idea.
- **Why it matters**: It speaks to a practical question for research organizations: whether AI makes research plans better or only better written. The exploratory findings (senior researchers and those who shared their existing designs with AI gained more) are suggestive but not firm, and the text gives no detail on how the blinded evaluation or statistical tests were run.
- **Background needed**: - Generative AI: software (such as large language models) that produces text in response to prompts.
- Mixed-methods study: combines numerical measurement (here, expert preference ratings) with interviews and records of how people worked.
- Blinded evaluation: judges do not know which proposal was made with AI, which reduces bias.
- Paired proposals: each researcher's AI-assisted and non-AI proposals are compared directly.
- Research design: the plan for how a study will be done, including its question, data sources and methods.
- Statistical adjustment and permutation testing: checks that a pattern is not explained by other factors or by chance.
- Complementarity: the idea that humans and AI together do better than either alone. · level: intermediate

<details><summary>Original abstract</summary>

Although generative artificial intelligence (AI) is increasingly used in scientific research, how it improves research design remains insufficiently understood. This mixed-methods study involved 30 researchers and blinded evaluations by 25 domain experts. Evaluations of 29 paired proposals revealed a significant preference for AI-assisted designs. Drawing on research proposals, human-AI interaction records, interviews, and expert comments, we develop an empirically grounded framework distinguishing representational improvement through articulation from substantive improvement through exploration and refinement. Exploratory comparisons show that senior researchers and participants who disclosed their existing designs to AI received greater overall preference advantages than their respective comparison groups. The career-stage difference was particularly evident for data sources. The disclosure association with overall preference was sensitive to statistical adjustment and permutation testing. These findings advance a process-oriented account of human-AI complementarity by distinguishing knowledge possession, disclosure, and integration. Research organizations should support differentiated collaboration strategies, strengthen researchers' evaluation and integration capabilities, and distinguish presentation improvements from substantive contributions.

</details>

### [A Lightweight Standalone VR Environment for Procedural Lunar Gateway Training: Design, Implementation and Preliminary Evaluation](https://arxiv.org/abs/2612.24266)
*Azamat Maraimbekov, Maciej Grzeszczuk, Kinga Skorupska* · `cs.HC` · arXiv:2612.24266v1 · relevance 0.11

- **In one sentence**: A proof-of-concept, modular VR training environment for standalone headsets that recreates selected Lunar Gateway procedures (zero-gravity movement, emergency response, EVA tasks) with just-in-time instructional prompts, evaluated in a small exploratory study with 10 non-astronauts.
- **In plain words**: Astronauts must learn many step-by-step procedures before a mission, and virtual reality is a common way to practice them, but many systems need expensive equipment and instructors. This paper describes a lighter training program that runs on a self-contained VR headset and simulates a few Lunar Gateway tasks, such as moving in zero gravity, responding to an emergency, and doing a spacewalk-style procedure, with short hints given at the moment they are needed. Ten people with no spaceflight background tried it, and the authors looked at how they felt about it, how they performed tasks, and how well they remembered steps right afterward.
- **Why it matters**: It addresses a practical barrier to VR training: making it work on cheaper, portable hardware without a dedicated instructor for every session. The text reports only a small, exploratory test, so it shows feasibility rather than training effectiveness; its stated long-term aim is adaptive training that tracks human performance, which is not tested here.
- **Background needed**: - VR headset: a head-worn display; "standalone" means it runs without a connected computer.
- Lunar Gateway: a planned NASA-led space station orbiting the Moon.
- EVA: extravehicular activity, i.e., a spacewalk.
- Zero-gravity locomotion: how people move while floating in microgravity.
- Just-in-time instruction: guidance shown at the moment a user needs it, not all in advance.
- Proof-of-concept and preliminary evaluation: a first demonstration that something can work, with limited testing.
- Sample size n=10: only ten participants, so results are not statistically strong. · level: intermediate

<details><summary>Original abstract</summary>

Space exploration missions require astronauts to perform standardized operational procedures under demanding environmental conditions, and VR has therefore become an important component of astronaut training. Many existing solutions, however, rely on high-end hardware and instructor-intensive workflows. This paper presents a lightweight, modular proof-of-concept training environment designed specifically for standalone VR headsets. The system recreates selected Lunar Gateway operational scenarios, including zero-gravity locomotion, emergency response and EVA procedures, with contextual just-in-time instructional support. An initial user study (n=10) with participants without prior spaceflight experience examined user experience, task execution and immediate knowledge recall. Although the~study is exploratory and limited by its sample size, it demonstrates the feasibility of delivering a modular VR environment on resource-constrained standalone hardware and lays the groundwork for future adaptive training environments incorporating continuous human-performance assessment.

</details>

## Information theory

### [Second-order duality of entanglement-assisted quantum channel coding and simulation](https://arxiv.org/abs/2612.24957)
*Mario Berta, Hao-Chung Cheng* · `quant-ph` · arXiv:2612.24957v1 · relevance 0.14

- **In one sentence**: The paper derives second-order (finite-blocklength) expansions for entanglement-assisted classical communication over a memoryless quantum channel and for the cost of simulating that channel, proves that entangling inputs across channel uses does not improve the second-order term (resolving a conjecture of Datta, Tomamichel, and Wilde), and shows a one-shot duality linking coding and simulation via the same hypothesis testing problem.
- **In plain words**: The paper studies how many classical bits a quantum communication channel can carry reliably when sender and receiver share entanglement, and how costly it is to imitate that channel with shared entanglement. It finds that, to a second-order level of precision (the correction term beyond the leading rate when you use many channel uses), linking the inputs across uses does not help. It also shows the two tasks, sending bits and simulating the channel, match up through the same underlying statistical test.
- **Why it matters**: It settles an open conjecture about how much entanglement can improve finite-resource communication, and it ties together two tasks (coding and simulation) that are usually studied separately. The text does not say how far the methods extend beyond this setting.
- **Background needed**: - Quantum channel: a physical medium that transmits quantum information, here used to send classical bits.
- Entanglement assistance: sender and receiver share pre-existing entangled particles that can be used for free.
- Memoryless channel: each use of the channel acts independently, so n uses give a tensor-product channel.
- Second-order expansion: the rate is approximated as a leading term plus a correction of order 1/√n, which depends on the error tolerance and the channel's variability.
- Hypothesis testing: deciding between two candidate states; the quantum log-likelihood ratio is the statistic used here.
- Channel simulation: reproducing a channel's input-output behaviour using shared resources and classical communication.
- Purified distance: a measure of how close two quantum states are, with values in (0,1).
- Non-signalling assistance: a relaxed resource from theoretical physics that does not allow communication, used here as a benchmark. · level: research-level

<details><summary>Original abstract</summary>

We derive second-order expansions for the number of classical bits that a memoryless quantum channel can transmit and the number needed to simulate it. Both tasks allow shared entanglement. At fixed decoding error, entangling inputs across channel uses cannot improve the second-order term. This resolves a conjecture of Datta, Tomamichel, and Wilde [Quantum Inf. Process. \textbf{15}, 2569 (2016)]. Our converse uses permutation symmetry to reduce the analysis of the quantum log-likelihood ratio to a Gaussian comparison for sums of correlated measurement outcomes. A one-shot duality relates coding and simulation to the same hypothesis testing problem. In particular, the cost of simulation at purified distance $\epsilon\in(0,1)$ and the number of bits that can be sent at error probability $1-\epsilon^2$ agree to second order. Both expansions also hold with quantum non-signalling assistance.

</details>

### [A counterexample to the conjectured optimality of Gaussian Han-Kobayashi coding](https://arxiv.org/abs/2612.24778)
*Robin Wydaeghe* · `cs.IT` · arXiv:2612.24778v1 · relevance 0.13

- **In one sentence**: The paper shows by counterexample that Gaussian Han-Kobayashi coding does not always reach sum capacity on the two-sided Gaussian interference channel, once coded time sharing and power control are allowed, and it reports a formal proof in Lean.
- **In plain words**: The paper looks at a standard model of several senders and receivers sharing one noisy channel, where each receiver is disturbed by the other pair's signal. A widely expected belief was that a particular well-known coding scheme, the Gaussian Han-Kobayashi scheme, is always the best possible for the total data rate. The authors give a specific example where it is not: using non-Gaussian signals for a tiny fraction of the time gives a slightly higher total rate, and they say the claim was checked with a computer-verified proof in Lean.
- **Why it matters**: Whether a conjectured optimal scheme is truly optimal matters for knowing the limits of communication over shared channels, such as wireless networks. The margin reported is very small (about 4.9 x 10^-15 nats per channel use), so its practical significance is unclear from the text alone; the use of a machine-checked proof is a notable feature of how the result was established.
- **Background needed**: - Interference channel: two sender-receiver pairs sharing one medium, each receiver hearing the other sender's signal as noise-like interference.
- Sum capacity: the highest total data rate achievable by all pairs together, in the best possible scheme.
- Gaussian inputs: signals whose amplitudes follow a bell-shaped (normal) distribution; a common default in theory.
- Han-Kobayashi coding: a scheme where each sender splits its message into parts that are decoded at the receivers in different ways.
- Time sharing and power control: alternating between schemes over time and adjusting transmit power.
- Nats: a unit of information, like bits but using the natural logarithm.
- Lean: a computer proof assistant used to check mathematical proofs mechanically. · level: research-level

<details><summary>Original abstract</summary>

Gaussian Han-Kobayashi coding does not always achieve sum capacity on the two-sided Gaussian interference channel. We allow coded time sharing and power control. In our example, the senders use non-Gaussian inputs for about $0.44\%$ of channel uses. Their sum rate exceeds every Gaussian Han-Kobayashi sum rate by at least $4.921\times10^{-15}$ nats per channel use. We give a formal proof in Lean.

</details>

## High-energy theory and gravity

### [Witnessing entanglement with the S-Matrix](https://arxiv.org/abs/2612.24902)
*Rafael Aoude, Nathan Moynihan, Michael Reichenberg Ashby* · `hep-th` · arXiv:2612.24902v1 · relevance 0.19

- **In one sentence**: The paper builds an in-in operator framework that turns entanglement witnesses for spin of massive particles into observables computed directly from scattering amplitudes, applied to strong, QED, and gravitational interactions.
- **In plain words**: The paper asks whether we can tell that two particles became entangled (their spins linked in a way that cannot be explained classically) just by looking at how they scatter, without measuring the full quantum state. The authors build a test quantity, called a witness, that is computed directly from a standard scattering amplitude, which is the usual number physicists use to predict collision outcomes. They apply this to strong interactions at low energy, to fermion scattering mediated by a long-range force in QED, and to a weak gravitational interaction.
- **Why it matters**: It offers a way to connect a quantity physicists already compute and measure with the quantum-information question of whether an interaction creates entanglement. The gravitational case is framed as a possible probe of whether gravity has quantum-information features, but the text does not show that such a test is feasible in practice.
- **Background needed**: - Entanglement: two particles whose properties are correlated in a way no separate description of each particle can reproduce.
- Entanglement witness: a measurable quantity whose value crosses a threshold only if entanglement is present.
- Scattering amplitude: the quantity in particle physics that gives the probability of outcomes in a collision.
- S-matrix: the operator that maps incoming particle states to outgoing ones.
- In-in formalism: a way of computing expectation values of operators between an initial state and a later, evolved state, used in quantum field theory.
- Spin: an intrinsic angular-momentum property of particles such as electrons, which can serve as the entangled degree of freedom.
- Weak-field gravity: the regime where gravity is weak enough to be treated as a small perturbation of flat spacetime. · level: research-level

<details><summary>Original abstract</summary>

We develop an in-in operator-based framework for constructing entanglement witnesses observables directly from scattering amplitudes. In particular, we derive an optimal witness for the spin entanglement of massive particles, which we show certifies the entanglement generated by an interaction directly in terms of an ordinary scattering amplitude, without requiring full state reconstruction. We use this setting for different applications from low-energy strong interactions to long-range mediated fermion scattering in QED. Finally, we study entanglement in a gravitationally mediated interaction, assessing its role as a useful probe to test the quantum-informational aspects of gravity in a weak-field setup.

</details>

### [Let's Twist Again: Arbitrary Cyclic Shifts and Irrational Decay Rates](https://arxiv.org/abs/2612.25085)
*Olalla A. Castro-Alvaredo* · `hep-th` · arXiv:2612.25085v1 · relevance 0.19

- **In one sentence**: The paper studies branch point twist fields for general cyclic shifts of replica copies in 1+1D quantum field theories, and reports that an analytically continued two-point function decays with a rate matching the mass spectrum of A_k affine Toda field theory.
- **In plain words**: The paper looks at a family of mathematical tools used to calculate how entangled quantum systems are, in simple two-dimensional quantum field models. The author generalizes these tools from one standard way of reshuffling identical copies of a system to every possible shift of the copies. For one particular family of such shifts, a certain calculated correlation falls off exponentially with distance at a rate the author links to known particle masses.
- **Why it matters**: The result connects entanglement-related quantities to the particle spectrum of a known integrable model, which may be useful for studying entanglement in such theories. The text does not establish wider significance, and the analytic continuation in the number of copies is a technical step whose justification the summary cannot assess.
- **Background needed**: - Entanglement measures: quantities describing how strongly parts of a quantum system are correlated with one another.
- Replica trick: computing such quantities by taking n identical copies of a system, gluing them into a surface with n sheets, and continuing the answer to non-integer n.
- Branch point twist fields: operators that encode how copies are permuted when going around a point, so correlators measure entanglement.
- Cyclic permutation: reshuffling copies in a fixed circular order; shifts j to j+k mod n generalize this.
- Two-point function: a correlation between operators at two locations; its decay with distance reveals particle masses.
- Affine Toda field theory: an integrable 1+1D model whose particle masses form a known pattern labeled by a Lie-algebra-type index k.
- Decay rate 2m sin(π/(k+1)): the exponential falloff rate per unit distance, with m a mass scale. · level: research-level

<details><summary>Original abstract</summary>

Branch point twist fields play a prominent role in the analytic computation of entanglement measures of 1+1D quantum field theories, notably in conformal field theories and integrable quantum field theories. The most frequently used field is a symmetry field associated with cyclic permutation symmetry in a (replica) theory consisting of $n$ copies of a given quantum model. Since such a theory is symmetric under any permutations of copies one can define generalized branch point twist fields corresponding to every possible permutation, including permutations $\sigma_k$ that shift a particular copy $j$ in the set $\{1,2,\ldots,n\}$ to $j\mapsto j+k \,\, {\rm{mod}}\,\, n$. In this paper I study the properties of some correlation functions involving these more general fields and propose that they be related to replica quantities which generalize known entanglement measures. These quantities carry geometric information about the connectivity of $n$-sheeted Riemann surfaces. I show that a particular analytic continuation in $n$ of the two-point function of fields associated with permutations $\sigma_1, \sigma_{n-k}$ for $\gcd(n,k)=k$ decays exponentially at large distances with universal leading decay rate $2m \sin\frac{\pi}{k+1}$, where $m$ is a mass scale, and that subleading terms have decay rates which reconstruct the mass spectrum of $A_k$ affine Toda field theory.

</details>

## Statistical physics

### [Interpolation is all you need: mean-field spin-glasses beyond convexity](https://arxiv.org/abs/2612.24240)
*Francesco Camilli, Pierluigi Contucci, Emanuele Mingione* · `cond-mat.dis-nn` · arXiv:2612.24240v1 · relevance 0.13

- **In one sentence**: The paper shows that the free energy (pressure) of mean-field multispecies spin glasses can be obtained by an interpolation argument alone, without assuming convexity of the covariance, yielding an inf-sup variational formula and a finite-size error bound for centered multispecies Ising models.
- **In plain words**: The paper is about a class of mathematical models of disordered magnets, called spin glasses, made of many interacting tiny magnetic units with randomly chosen interactions. Its key quantity is the "pressure", a measure of the system's average energy per unit as its size grows. The authors compute this pressure by gradually morphing the complicated system into a simpler one-body system and tracking the change, and they do this without the extra restriction that the interaction structure be convex.
- **Why it matters**: Removing the convexity requirement widens the class of disordered systems where exact large-size answers are available, and the method is said to extend to multiscale disorder and to a bipartite Ising-spherical model. The text does not say how far these results reach beyond the models it names, so the broader significance is best judged by specialists.
- **Background needed**: - Spin glass: a model of magnetic units whose interactions are random and sometimes conflicting, so no arrangement satisfies all of them.
- Mean-field model: every unit interacts with the others in a uniform way, which makes large-system behaviour tractable.
- Pressure (free energy): the large-size limit of the log of the partition function divided by system size; it summarises the system's thermodynamics.
- Interpolation method: a proof technique that continuously deforms one model into another and bounds the change in the quantity of interest.
- Covariance and convexity: the covariance describes how the random interactions are correlated; convexity is a shape condition on it that earlier proofs needed.
- Overlap: a measure of similarity between two independent configurations of the system, used to describe its low-energy states.
- Brascamp-Lieb inequality: a concentration tool from analysis used here to control fluctuations of overlaps.
- Inf-sup formula: a variational expression obtained by taking an infimum over one choice and a supremum over another. · level: research-level

<details><summary>Original abstract</summary>

We show that the pressure of mean-field multispecies spin glasses can be computed by interpolation alone, with no assumption of convexity on the covariance. The interacting system is compared with a one-body system carrying Guerra's hierarchical random field, along a path that is not prescribed in advance but adapts to the system through an ordinary differential equation. The remainder of the comparison, which has a sign only when the covariance is convex, is controlled in size: the overlaps concentrate once they are conditioned on the levels of the hierarchy, a property that follows from the Brascamp-Lieb inequality. For centered multispecies Ising models, convex or not, the limit of the pressure is given by a variational formula of inf-sup type, with a bound on the finite-size correction. The method extends to models in which the disorder has a multiscale structure and to the bipartite model with Ising and spherical spins.

</details>

### [Temporal topology and Dyson anomaly in disordered chiral time-varying media](https://arxiv.org/abs/2612.24590)
*Thomas F. Allard, Paloma A. Huidobro* · `physics.optics` · arXiv:2612.24590v1 · relevance 0.09

- **In one sentence**: A theoretical study of wave scattering in time-varying media with chiral-symmetric disorder, reporting a temporal analogue of Dyson's zero-energy anomalous localization and a disorder-driven temporal topological Anderson insulator with a protected interface state.
- **In plain words**: This paper looks at waves moving through materials whose properties change in time, rather than in space, and asks what happens when those changes are random and have a special symmetry. The authors report a tunable dip in transmission inside a spectrum that is otherwise amplified, which they link to a known anomaly from disordered chains. They also show that a two-layer random modulation can produce a topologically protected interface state, and say these effects should survive even when the symmetry is broken, so they may be testable in experiments.
- **Why it matters**: It extends ideas from disorder and topology, which are well developed for static systems, into time-varying media, where wave amplification and temporal gaps are already known. The text suggests possible uses in spectral filtering and wave control, but the practical reach is stated only as potential and has not been demonstrated here.
- **Background needed**: - Chiral symmetry: a mathematical symmetry of a system that splits its behavior into two linked sublattices; it is often what allows special edge states.
- Anderson localization: random disorder can trap waves so they stop spreading; a "topological Anderson insulator" is a phase where disorder itself creates protected edge states.
- Dyson anomaly: in one-dimensional disordered chains, the zero-energy case behaves differently from generic energies; the paper finds a time-domain version.
- Time-varying media: materials whose properties are switched or modulated in time. When changes are faster than the wave's period, effects like temporal reflection and momentum gaps appear, with no static counterpart.
- Topologically protected interface state: a localized mode at a boundary that is robust to small imperfections. · level: research-level

<details><summary>Original abstract</summary>

Time-varying media whose properties are modulated on timescales shorter than the period of the waves propagating within them feature phenomena with no counterpart in static media. Notable examples include temporal reflection and momentum gaps, as well as disorder-induced wave amplification or temporal topological localization. The possible interplay between disorder and topology in these systems is however unexplored. Here, we address this question by studying wave scattering in time-varying media with chiral-symmetric disorder, a temporal analogue of disordered chiral chains. We identify the temporal counterpart of Dyson's zero-energy anomalous localization, which manifests as a tunable transmission dip within an otherwise amplified spectrum. Moreover, through a bilayer disordered modulation, we drive the system into a temporal topological Anderson insulator phase, allowing us to engineer a disorder-induced topologically protected temporal interface state. Crucially, we show that signatures of these features survive once the chiral symmetry constraint is lifted, placing them within potential reach of state-of-the-art experimental platforms. Besides exploring the fundamental properties of disordered and topological time-varying media, our work may provide new routes to spectral filtering and wave control.

</details>

## Condensed matter

### [The Kagome Heisenberg Antiferromagnet May Be a Gapped Spin Liquid: Evidence from Memory-Efficient Parallelized Tensor-Network Calculations](https://arxiv.org/abs/2612.24942)
*Arpit Arora, Paavai Pari, Addison D. S. Richards et al.* · `cond-mat.str-el` · arXiv:2612.24942v1 · relevance 0.17

- **In one sentence**: A memory-efficient, GPU-parallelized iPEPS (infinite projected entangled-pair state) calculation at bond dimensions up to D=22 argues that the spin-1/2 kagome Heisenberg antiferromagnet has a gapped Z2 spin liquid ground state with a correlation length of about 2 unit cells.
- **In plain words**: The paper asks what quiet state the lowest-energy configuration of quantum magnetic spins on a kagome lattice (a pattern of corner-sharing triangles) settles into. The authors made a tensor-network simulation much cheaper in memory and time by splitting its heaviest calculations across many GPUs, and then ran it at much larger accuracy settings than before. They report that the simulations show a change from ordered magnetism to a spin liquid with no fixed pattern, and that the spin correlations stop growing at the largest settings, which they read as a gapped Z2 spin liquid.
- **Why it matters**: The kagome antiferromagnet is a long-standing test case for whether a frustrated quantum magnet can form a spin liquid, and the question is also used as a benchmark for quantum simulators. The memory and speed gains are a concrete methods contribution, but the physical conclusion rests on trends in finite simulations, so whether it settles the debate is unclear; the authors' own claim is that it is a conclusion from these signatures.
- **Background needed**: - Spin: a tiny quantum magnetic moment on each lattice site; spin-1/2 is the smallest nontrivial case.
- Heisenberg antiferromagnet: neighboring spins prefer to point in opposite directions.
- Kagome lattice: a 2D pattern of corner-sharing triangles, which makes the opposite-alignment preference impossible to satisfy everywhere (frustration).
- Spin liquid: a magnetic state that stays disordered even at zero temperature, with no fixed pattern of spins; "gapped" means it has an energy cost to the lowest excitations, "gapless" means it does not.
- Z2 vs U(1) Dirac spin liquids: two competing theoretical descriptions of such a state.
- Tensor network (iPEPS): a compressed way of writing down a quantum many-body wavefunction on an infinite 2D lattice; bond dimension D sets how much detail it keeps, and larger D is more accurate but more expensive.
- Correlation length: how far spin influence extends before it fades.
- Valence-bond order: a pattern where spins pair into singlets; the paper says the proposed state has none. · level: research-level

<details><summary>Original abstract</summary>

Whether the ground state of spin-$1/2$ kagome Heisenberg antiferromagnet is a gapped $\mathbb{Z}_2$ or a gapless U(1) Dirac spin liquid is both an open question for condensed matter physics and a touchstone problem for quantum simulation. While two-dimensional tensor networks, such as infinite projected entangled-pair states (iPEPS), can simulate these systems without imposed symmetries or finite-size bias, optimizing iPEPS with their full environment has proven too memory-intensive beyond small, and thus often overly approximate, bond dimensions $D$. We remove this memory bottleneck by slicing the dominant corner-transfer-matrix and full-update contractions, and then computing the slices across multiple GPU nodes without introducing added approximation. We benchmark our simulations up to $D=24$, achieving a ${\sim}1000$-fold memory reduction and $115\times$ speedup over traditional iPEPS calculations. Using our efficient simulations and up to 64 NVIDIA GB200 GPUs, we perform the largest full-update iPEPS kagome Heisenberg antiferromagnet simulations ($D=22$) achieved to-date, a dramatic improvement over previous techniques that were limited to $D \leq 6$. Remarkably, simulations in this extended range of $D$ capture a reorganization of the state at $D\approx10$, transitioning from a $120^\circ$ N\'eel order to a quantum spin liquid with no valence-bond order. At $D\ge20$, we find that the correlation length nearly saturates. Based on these signatures, we conclude that the kagome Heisenberg antiferromagnet ground state is a gapped $\mathbb{Z}_2$ spin liquid with a correlation length of $\approx 2$ unit cells. This work demonstrates that the advancement of classical high-performance computing continues to resolve long-standing questions in the quantum sciences, including those once believed to be intractable for classical processors.

</details>

### [Accurate and scalable simulation of quantum many-body dynamics by pooling across time](https://arxiv.org/abs/2612.23539)
*Yi-Ran Xue, Chenan Wei, Yuxuan Zhang et al.* · `quant-ph` · arXiv:2612.23539v1 · relevance 0.16

- **In one sentence**: LAMP pools quantum geometric tensor and variational force estimates across successive time steps, with a lag correction, to suppress finite-sample bias in neural-network quantum-state real-time dynamics, and benchmarks it against a quantum annealer and tensor networks on spin models.
- **In plain words**: This paper is about simulating how quantum systems made of many interacting particles change over time, using a neural network to store the quantum state. The main problem is that random sampling noise slightly skews each update step, and these small errors build up and cap how long the simulation stays reliable. The authors propose a method that averages information across neighboring time steps and corrects for the resulting delay, and report that it gives more accurate results on several test systems.
- **Why it matters**: Classical simulations that keep pace with quantum hardware matter for judging claims of quantum advantage, so the paper's comparisons with a quantum annealer are of interest. The claims rest on the authors' own benchmarks, and the text alone does not show how general the gains are beyond the systems tested.
- **Background needed**: - Quantum many-body system: many interacting quantum particles (spins here), whose full state grows exponentially hard to store as the system grows.
- Entanglement: quantum correlations between parts of a system; highly entangled states are hard for classical methods.
- Neural-network quantum state (NQS): a neural network used as a compressed description of a quantum wavefunction.
- Variational update: a step that adjusts the network's parameters so it tracks the evolving quantum state; sampling noise makes each step slightly biased.
- Quantum geometric tensor and variational force: mathematical quantities that set the size and direction of each parameter update.
- Quantum annealer: a special-purpose quantum device that solves certain optimization-type problems; used here as a comparison point.
- Tensor networks: another classical method for quantum states, which struggles with high entanglement.
- Time crystal: a non-equilibrium phase of matter that repeats its motion periodically; used here as a test case. · level: research-level

<details><summary>Original abstract</summary>

Simulating the real-time dynamics of quantum many-body systems is a long-standing challenge, particularly in higher dimensions and at late times, where entanglement can grow rapidly. Neural-network quantum states (NQS) can represent highly entangled states, yet a fundamental obstacle has long persisted: finite-sample noise biases each variational update, and the accumulation of these biases limits the accessible evolution time. Here we introduce lag-corrected moment pooling (LAMP), which suppresses this bias by pooling estimates of the quantum geometric tensor and variational force across successive time steps and correcting for the resulting lag. On the three-dimensional diamond lattices used to claim quantum advantage, LAMP is more accurate than the quantum annealer and reaches a thousand spins with independently cross-validated accuracy. On densely connected bicliques with volume-law entanglement, where traditional tensor networks are no longer efficient, LAMP still outperforms the quantum annealer, reaching sizes beyond the quantum annealer's embedding limit, with polynomial cost scaling over the sizes studied. In time-crystal simulations, LAMP reaches times at which standard neural-network evolution diverges, at an order of magnitude lower cost. Applications to moir\'e materials and molecules demonstrate its broader scope. These results expand the range of strongly entangled dynamics accessible to classical simulation and raise the bar for demonstrating quantum advantage.

</details>

## Particle physics

### [Are neutrinos their own antiparticles? The quest for neutrinoless double beta decay](https://arxiv.org/abs/2612.24755)
*Frank F. Deppisch* · `hep-ph` · arXiv:2612.24755v1 · relevance 0.18

- **In one sentence**: A short overview arguing that searches for neutrinoless double beta decay are the main experimental route to testing whether neutrinos are Majorana particles (their own antiparticles) and to probing physics beyond the Standard Model.
- **In plain words**: The paper asks whether neutrinos, tiny nearly massless particles, are their own antiparticles. It makes the case that a rare radioactive process, called neutrinoless double beta decay, is the best experimental way to find out. The text is a brief framing piece; it does not report new measurements or results.
- **Why it matters**: If neutrinos turn out to be their own antiparticles, that would point to new physics and could help explain why matter dominates over antimatter in the universe. The text itself only states this link as a motivation, so the size of the payoff is not established here.
- **Background needed**: - Standard Model: the current best theory of known particles and forces, which the text says is successful but incomplete.
- Neutrino: a very light, electrically neutral particle that rarely interacts with matter.
- Antiparticle: a partner particle with opposite charge-type properties; a Majorana neutrino would be identical to its own antiparticle.
- Beta decay: a radioactive process where a nucleus emits an electron and a neutrino; "double" means two such steps at once.
- Neutrinoless double beta decay: the hypothetical version with no neutrinos emitted, which would only occur if neutrinos are Majorana particles and violate lepton-number conservation.
- Matter-antimatter asymmetry: the unexplained excess of matter over antimatter in the universe. · level: intermediate

<details><summary>Original abstract</summary>

The Standard Model is astonishingly successful, yet incomplete. It cannot explain neutrino masses or the universe's matter-antimatter asymmetry. The search for neutrinoless double beta decay is our most promising path to unlock these mysteries. In probing the fundamental nature of the neutrino, it will decide on the fate of the Standard Model.

</details>

### [Coordinate-space representation of the hadronic vacuum polarization in lattice QCD: a tree-level analysis of cut-off effects](https://arxiv.org/abs/2612.24595)
*Georg von Hippel, Harvey B. Meyer, Cornelia T\"olle* · `hep-lat` · arXiv:2612.24595v1 · relevance 0.17

- **In one sentence**: A tree-level lattice perturbation theory analysis of the covariant coordinate-space (CCS) representation of the hadronic vacuum polarization, showing that the O(a^2 log(aQ)) cut-off artifacts present in the time-momentum representation are absent, with numerical tree-level improvement data provided.
- **In plain words**: This paper studies a numerical method used in supercomputer simulations of the strong force, which is needed to predict the muon's magnetic moment and how electromagnetic strength changes with energy. The authors examine one known source of error, which comes from simulating on a grid with finite spacing and then extrapolating to zero spacing. They find that a position-based way of organizing the calculation, called CCS, avoids a particular logarithmically enhanced error that affects the older time-momentum method, at least at the leading order of their analysis.
- **Why it matters**: Discrepancies in the muon magnetic moment depend partly on how reliably this vacuum-polarization quantity is computed, so reducing a systematic error in the continuum extrapolation matters for that comparison. The text only covers a leading-order (tree-level) analysis, so its practical impact on full simulations is not established here.
- **Background needed**: - Lattice QCD: simulating quark and gluon interactions on a discrete space-time grid with spacing a.
- Continuum extrapolation: repeating calculations at several spacings and extrapolating to zero spacing; errors that scale with powers of a (or a^2 log a) must be controlled.
- Hadronic vacuum polarization (HVP): a quantum correction from quark-antiquark loops that is a main uncertainty in the Standard Model prediction of the muon's anomalous magnetic moment.
- Time-momentum representation (TMR) vs. coordinate-space (position-based) representation: two ways of organizing the same calculation.
- Lattice perturbation theory: expanding in small coupling to analyze discretization effects analytically; "tree-level" means the leading, simplest order. · level: research-level

<details><summary>Original abstract</summary>

Lattice QCD calculations of the hadronic vacuum polarization (HVP) represent an important ingredient for Standard Model predictions of the muon anomalous magnetic moment and the running of the electromagnetic coupling. An important source of systematic error is the continuum extrapolation, which in the case of the established time-momentum representation (TMR) method is known to suffer from logarithmically enhanced cut-off effects. In the present paper we analyze the continuum limit of the covariant coordinate space (CCS) method to leading order in lattice perturbation theory, where in contrast to TMR we find $O(a^2\log(aQ))$ artifacts to be absent. For this analysis we derive explicit expressions for the continuum expansion of the Wilson propagator in position space using a more general framework that gives insights into the structure of position-space continuum expansions. We also present numerical results which can be used for tree-level improvement in full lattice QCD computations. Both analytical and numerical results reveal that space-time integrals can in principle be discretized without cut-off effects. These findings lead us to expect the continuum extrapolation of short-distance dominated HVP observables to be facilitated by the CCS representation.

</details>

## Nuclear physics

### [Leading-order flavor diffusion for hot and dense QCD](https://arxiv.org/abs/2612.24766)
*Isabella Danhoni, Guy D. Moore* · `hep-ph` · arXiv:2612.24766v1 · relevance 0.16

- **In one sentence**: This paper extends leading-order weak-coupling calculations of quark flavor diffusion in QCD to finite baryon chemical potential, and examines how the flavor diffusion matrix changes as matter density increases.
- **In plain words**: The paper studies how different types of quarks (the building blocks of protons and neutrons) spread out through a very hot, dense soup of matter like the one created in intermediate-energy heavy-ion collisions or merging neutron stars. The authors extend an existing calculation, which assumed almost no net density of matter, to situations where matter is more crowded, and they look at how this spreading changes as density rises.
- **Why it matters**: Heavy-ion collisions and neutron star mergers are among the few places where such dense quark matter might briefly exist, so the transport behavior of its flavors could matter for interpreting those events. The text does not state specific experimental predictions or link to observations, so the practical connection is something the reader should treat as unclear from this excerpt alone.
- **Background needed**: - QCD (quantum chromodynamics): the theory of the strong force that binds quarks into protons and neutrons.
- Quark-gluon plasma: a hot state of matter in which quarks and gluons are no longer locked inside particles.
- Flavor: the type of quark (up, down, strange, etc.); flavor diffusion is how these types spread through a medium, like ink spreading through water.
- Baryon chemical potential (μ): a measure of how crowded the matter is with baryons (particles like protons and neutrons); finite μ means nonzero net density.
- Weak-coupling, leading order: an approximation that works when the interaction strength is small, keeping only the dominant terms.
- Diffusion coefficient matrix: a table of rates describing how each flavor spreads, including how flavors affect each other. · level: research-level

<details><summary>Original abstract</summary>

Intermediate-energy heavy ion collisions and merging neutron stars may explore the Quark-Gluon Plasma in a regime where baryon chemical potentials are large. Here, we extend the leading order weak-coupling diffusion calculations of QCD to finite $\mu$, and study how flavor diffusion changes in a system with increasing density, including the matrix form of the diffusion coefficient in such systems.

</details>

### [Scaling models for the EMC effect and its isospin dependence](https://arxiv.org/abs/2612.23329)
*Abhyuday Sharda, John Arrington, Nadia Fomin et al.* · `nucl-th` · arXiv:2612.23329v1 · relevance 0.14

- **In one sentence**: The paper tests several simple hypotheses for the origin of the EMC effect (the suppression of quark distributions in bound nucleons) using ab initio calculations in light nuclei, and derives their predicted mass and isospin dependence, including flavor-asymmetric effects.
- **In plain words**: Protons and neutrons inside a nucleus do not carry quarks in exactly the same way as free ones; this is the EMC effect, seen in high-energy scattering experiments. The paper asks what physical cause could produce it, by evaluating several simple candidate explanations in light nuclei using detailed computer calculations of nuclear structure. It reports that these candidates give very similar overall effects, so they are hard to tell apart by that measure, but they predict quite different differences between up and down quarks.
- **Why it matters**: The EMC effect matters for interpreting nuclear experiments and for understanding how quarks behave in nuclei. The text suggests a link to short-range correlations (brief pairings of nucleons at close range), but the cause is not settled; the paper's value lies in proposing a flavor-dependent test that could separate the hypotheses, and its success depends on future measurements the text only mentions as possible.
- **Background needed**: - Parton distribution functions (PDFs): descriptions of how quarks and gluons share a nucleon's momentum, which depend on the particle type.
- EMC effect: the observed change in quark distributions in nuclei compared with free nucleons, discovered in deep-inelastic scattering experiments.
- Mass number A: the total count of protons and neutrons in a nucleus; the EMC effect was long described as a function of A or average density.
- Isospin: the proton-versus-neutron character of a nucleon; "isospin dependence" means the effect differs between proton-rich and neutron-rich nuclei.
- Flavor (quark type): up versus down quarks; a flavor-dependent effect means up and down quarks are affected differently.
- Short-range correlations (SRCs): brief, close-range pairings of nucleons inside a nucleus.
- Ab initio calculations: nuclear structure computed from fundamental nucleon interactions, without fitting to the EMC data itself. · level: research-level

<details><summary>Original abstract</summary>

While the EMC effect has historically been parameterized as a function of nuclear mass or average nuclear density, modern calculations and new measurements of the A dependence in light nuclei suggest a more complicated connection to nuclear structure. The observation that the EMC effect scales with the contribution of short-range correlations in nuclei suggests that there may also be a flavor dependence to the EMC effect, which has generally been neglected. In this paper, we take a variety of simple hypotheses for the origin of the EMC effect and evaluate their impact in light nuclei using ab initio nuclear structure calculations. From this, we can predict both the A dependence of the EMC effect in light nuclei and the isospin dependence for each of these hypotheses. These provide an estimate of the range of potential flavor-dependent effects in nuclear pdfs, as well as predictions that can be tested using recent measurements of a range of light nuclei. We find that multiple models predict very similar results for the EMC effect in stable and even unstable light nuclei, making it difficult to separate these different physical pictures. However, while the overall EMC effect of these models is very similar, they make very different predictions for the flavor-asymmetry of the EMC effect, providing a way to distinguish between different underlying mechanisms, and the possibility of explaining the underlying cause of the correlation between the EMC effect and SRCs.

</details>

## Quantum information and computing

### [Information bounds on private quantum sensing](https://arxiv.org/abs/2612.24142)
*Matteo Rosati, Marco Barbieri* · `quant-ph` · arXiv:2612.24142v1 · relevance 0.21

- **In one sentence**: The paper derives an information-theoretic bound relating an eavesdropper's and legitimate users' information to the ratio of estimation errors in private network quantum sensing, applied to qubit and continuous-variable sensor networks.
- **In plain words**: The paper studies how several linked quantum sensors can jointly measure some quantity while keeping the result private from an eavesdropper. The authors show that the gap between how much information the eavesdropper gains and how much the legitimate users gain puts a limit on how much the eavesdropper's estimate can be more accurate than the users'. They use this to evaluate sensor networks built from qubits and from continuous-variable systems, and report that Gaussian attacks are optimal in the continuous-variable case.
- **Why it matters**: The work tries to connect two fields, quantum metrology (precise measurement) and quantum communication (secure messaging), using a single measure that behaves like a secret-key rate. It may matter for designing privacy-preserving quantum sensor networks, though the text alone does not show how far the bound will generalise in practice.
- **Background needed**: - Quantum metrology: using quantum states to measure a parameter more precisely than classical sensors can.
- Estimation error: how far a measured estimate typically lies from the true value.
- Eavesdropper: a third party trying to learn the measured information without permission.
- Secret-key rate: how many secure bits per use two parties can extract while keeping an eavesdropper ignorant; used here as an analogy.
- Check rounds: test runs sacrificed to detect and characterise an attack.
- Qubit: the quantum analogue of a bit; continuous-variable systems use quantities like light amplitudes that take a continuous range of values.
- Gaussian attack: an eavesdropping strategy where the noise and states follow Gaussian (bell-curve) statistics; a common tractable case in continuous-variable quantum communication.
- Untrusted nodes: network participants whose behaviour cannot be assumed honest. · level: research-level

<details><summary>Original abstract</summary>

Efforts towards understanding private network quantum sensing are hindered by the lack of a shared conceptual framework between quantum metrology and quantum communications. Here we show that the exponential of the difference of the information held by an eavesdropper and that of the legitimate users bounds the ratio between their estimation errors. The metrological performance is thus evaluated in terms akin to a secret-key rate. Thanks to the general applicability of our method, we evaluate the bound for qubit and continuous-variable sensor networks using check-round data alone; we show that Gaussian attacks are optimal in the latter case, and also limit what untrusted nodes can learn.

</details>

### [Single-ion logical qubit with strongly biased errors](https://arxiv.org/abs/2612.23715)
*Jameson O'Reilly, Vikas Buchemmavari, Oliver Miller et al.* · `quant-ph` · arXiv:2612.23715v1 · relevance 0.20

- **In one sentence**: The paper characterizes the error structure of a Z-basis spin-cat logical qubit encoded in the metastable D5/2 manifold of a single 40Ca+ ion, reporting strongly biased erasure, phase-flip, and amplitude errors during a bias-preserving entangling gate and demonstrating repeated autonomous correction of amplitude errors.
- **In plain words**: This work looks at a quantum bit stored in a single charged calcium atom, where the information is spread across many internal energy levels so it can be protected from noise. The authors measured what kinds of errors occur during a key two-qubit operation and found that most errors are easy to detect and that the remaining errors are mostly one type. They also showed that certain errors can be automatically corrected over repeated steps, which helps stop a different kind of error from building up in longer sequences of operations.
- **Why it matters**: Error-correcting codes that match the dominant error type can need fewer physical resources to reach fault tolerance, so the combination of three error biases in one platform may be useful for designing more efficient quantum computers. The text itself only states that these features are known to help on their own and may give further gains together; the size of that benefit is not quantified in the excerpt.
- **Background needed**: - Qubit: a quantum bit, the basic unit of quantum information, here stored in two energy states of one ion.
- Logical qubit: information protected by spreading it across several physical states so errors can be detected and fixed.
- Qudit / high-dimensional encoding: using more than two levels of a single system to store one qubit.
- Spin-cat code: a encoding that uses superpositions of coherent states, which here lives in the ion's metastable D5/2 energy level.
- Erasure error: an error whose location is known (for example, the qubit leaked out of its computational space and was detected).
- Bias: errors of one type are much more likely than others, which can make correction cheaper.
- Phase flip vs. bit flip: a phase flip alters the sign of a superposition; a bit flip swaps the two basis states.
- Bias-preserving gate: an operation that keeps the favored error type from turning into the harder-to-correct one. · level: research-level

<details><summary>Original abstract</summary>

Encoding logical qubits in high-dimensional qudits provides a mechanism to reduce the resources needed to achieve fault-tolerant error correction. Here, we study the error structure of a $Z$-basis spin-cat encoded in the metastable D$_{5/2}$ manifold of a $^{40}$Ca$^+$ ion. During a bias-preserving maximally-entangling gate, we project a maximum erasure fraction of $>96\%$, a bias of $\sim1000$ for those erasure errors to originate from the lower qubit state, and a strong Pauli error bias towards phase flips. Leakage and bit flip errors are negligible due to the simple level structure and selection rules, respectively. Further, we experimentally demonstrate repeated autonomous correction of amplitude errors induced by spontaneous scattering and by single qubit gates, which helps to prevent bit flips across long circuits. The simultaneous presence of all three of these error biases is unique to this encoding and this platform, which maintains its pre-existing compatibility with high-rate error correction codes and potential for ultra high-fidelity control. All of these features are known to enable more efficient quantum error correction on their own and their combination may lead to further gains.

</details>

## Optics and atomic physics

### [Frequency stability transfer between lasers separated by 180 nm through an unbalanced interferometer assisted by an acousto-Optic tunable filter](https://arxiv.org/abs/2612.24700)
*Mathias Polverino, Sacha Welinski, Vincent Crozatier et al.* · `physics.optics` · arXiv:2612.24700v1 · relevance 0.16

- **In one sentence**: The paper demonstrates transferring the frequency stability of one laser to another laser whose wavelength differs by 180 nm, using an unbalanced interferometer with an acousto-optic tunable filter, and verifies the result with electromagnetically induced transparency.
- **In plain words**: Many atomic and quantum experiments need several laser colors that all stay locked to a very steady frequency. This work shows a way to copy the steadiness of one laser onto a second laser whose color is quite different, using a compact optical setup that needs little light. The controlled laser stayed stable to better than about one part in ten billion over roughly 2000 seconds, as checked with an atomic effect called electromagnetically induced transparency.
- **Why it matters**: Being able to lock several wavelengths to one reference in a small, low-power setup could simplify laser systems for quantum experiments. The text reports the stability and tuning range, but it does not show how the method compares with existing locking schemes or how well it works outside these tests, so its wider impact is uncertain.
- **Background needed**: - Laser frequency stability: how little a laser's color drifts over time; a stable laser is a reference for precise measurements.
- Interferometer: a device that splits light into two paths and recombines them; the phase difference between paths reveals small frequency changes. "Unbalanced" means the two path lengths differ on purpose.
- Acousto-optic tunable filter: a crystal driven by sound waves that selects a chosen optical wavelength and can be tuned electronically.
- Frequency locking: using feedback to keep one laser's frequency tied to a reference.
- Electromagnetically induced transparency: a effect in which a gas of atoms becomes transparent to light under two laser fields; its sharpness is used to test laser stability.
- Relative stability of 1e-10 means fractional frequency fluctuations of about one part in ten billion. · level: research-level

<details><summary>Original abstract</summary>

We demonstrate an optical frequency stability transfer between two lasers separated by 180 nm using an unbalanced interferometer and an acousto-optic tunable filter. The controlled laser achieved a relative stability better than $1\times{}10^{-10}$ up to $2\times{}10^{3}$s, showcased through the phenomenon of Electromagnetically Induced Transparency. The lock enables frequency tuning over hundreds of MHz while preserving stability and low-frequency noise operation. This method requires minimal laser power and provides continuous and broadband differentiated control over the stabilized lasers, paving the way for a multi-wavelength and compact laser control architecture compatible with quantum applications.

</details>

### [A fermionic $^{171}$Yb clock-magic microscope enabled by matter-wave refocusing](https://arxiv.org/abs/2612.24789)
*Ren\'e A. Villela, Er Zu, Fabian Maier et al.* · `cond-mat.quant-gas` · arXiv:2612.24789v1 · relevance 0.12

- **In one sentence**: The paper reports site-resolved fluorescence imaging of fermionic 171Yb atoms in a clock-magic 3D optical lattice, with a single-plane preparation based on direct laser cooling and matter-wave refocusing in a light-sheet lens, reaching a 3D motional ground-state fraction of 0.95 and per-atom reconstruction fidelity of 99.82%.
- **In plain words**: Researchers trapped ytterbium atoms in a grid of laser light, like egg cartons made of light, and took pictures showing where each individual atom sits. They cooled the atoms almost to rest using lasers and a trick in which a tightly focused sheet of light acts like a lens that brings the atoms back together into one flat layer. The text reports that the atoms' positions could be read out with very high accuracy, and it proposes that the atoms could be cooled again after imaging so they can be reused.
- **Why it matters**: Single-atom resolved imaging of fermions is a building block for quantum simulators that model electron-like behaviour, so a method that keeps atoms cold enough to be reused could matter for that field. The text itself only describes the demonstration and a proposal for continuous operation; whether the reuse idea works in practice is not shown here.
- **Background needed**: - Optical lattice: a standing pattern of laser light that holds atoms in an array of tiny traps, like an egg crate.
- Fermions: one class of particles (here 171Yb atoms) that obey the exclusion rule that two identical ones cannot share a state; many electrons behave this way.
- Quantum simulator: a controlled system of atoms used to mimic hard-to-compute quantum materials.
- Laser cooling: using light to slow atoms down, which means lowering their temperature.
- Motional ground state: the lowest-energy state of an atom's motion in its trap, i.e. essentially at rest.
- Matter-wave lens: atoms behave like waves, so a light beam that focuses their motion can refocus a cloud of them, as an optical lens does with light.
- Fluorescence imaging: lighting atoms with a laser so they glow, and photographing the glow to locate them.
- Fidelity: the probability that a measured result matches the true state.
- Autoencoder: a type of neural network that learns to compress and reconstruct data; here used to read out atom occupations from images. · level: research-level

<details><summary>Original abstract</summary>

We demonstrate site-resolved imaging of fermionic $^{171}$Yb in a clock-magic three-dimensional (3D) optical lattice with in-plane lattice constant $a \sim 380$ nm. The entire preparation of ultracold fermions in a single 2D layer consists of direct laser cooling combined with matter-wave refocusing. We load the atoms from a 3D magneto-optical trap on the 556 nm intercombination line into several planes of the 3D lattice and cool them with in-lattice molasses and with clock sideband cooling along the vertical axis. Released into a tightly focused elliptical light sheet that acts as a matter-wave lens, sufficiently cold atoms refocus at its center after a quarter of the sheet's trap period. Quenching the 3D lattice back on at that instant recaptures them into a single plane, and recooling along all three axes results in a 3D motional ground-state fraction of $0.95^{+0.05}_{-0.17}$. Fluorescence imaging on the broad 399 nm $^1S_0 \rightarrow {}^1P_1$ transition resolves single lattice sites, with simultaneous Raman sideband cooling on the 556 nm intercombination line under near-magic conditions for the optical pumping transition. The on-site occupations are reconstructed with a fidelity of 99.82(2)% per atom by a convolutional autoencoder trained on experimental snapshots without supervision, and we measure a pinning fidelity of 98.40(3)% per 1 s exposure across a region of about 7000 lattice sites. Since the sample is cooled in the lattice rather than by evaporation, the same cooling could restore the motional ground state after imaging, so that atoms could be reused or replaced from a reservoir, paving the way to continuous fermionic quantum simulators.

</details>

## Fluids and plasma

### [Study on the evolution of safety factor and kink modes in tokamak sawtooth discharges under ohmic heating conditions](https://arxiv.org/abs/2612.23607)
*Yong Shen, Jiaqi Dong, Hongda He et al.* · `physics.plasm-ph` · arXiv:2612.23607v1 · relevance 0.09

- **In one sentence**: Using EFIT equilibrium and GATO stability calculations on HL-2A ohmic discharges, this paper scans the central safety factor q_0 and poloidal beta to show how an m=1/n=1 internal kink mode develops through a sawtooth cycle and can trigger internal disruptions and sawtooth collapse.
- **In plain words**: Tokamaks are donut-shaped machines that confine very hot plasma with magnetic fields, and their core often shows a repeating "sawtooth" pattern: the central temperature slowly builds up, then suddenly collapses. This paper uses computer models of HL-2A experiments to explain that collapse as the growth of a kink-type wobble in the plasma core. The authors report that the wobble becomes unstable when a core safety-factor value drops below 1 and that it grows as plasma pressure rises, eventually causing the collapse.
- **Why it matters**: Sawtooth collapses can disturb confinement and, if they grow large enough, lead to major disruptions that damage fusion devices, so a clearer picture of when they start matters for plasma control. The text ties the kink-mode growth to a pressure limit for avoiding major disruptions, but it does not show how general this limit is across other machines or conditions.
- **Background needed**: - Tokamak: a magnetic-confinement device for fusion plasma, shaped like a hollow donut.
- Ohmic heating: heating the plasma by the electric current driven through it.
- Sawtooth: a periodic slow build-up and sudden collapse of core temperature.
- Safety factor q: a measure of how much the magnetic field lines twist around the torus; q_0 is its value at the center.
- Kink mode: a helical distortion of the plasma column that can grow unstable.
- Internal disruption: a localized collapse in the core; a major disruption is a full loss of plasma confinement.
- Beta (poloidal beta): ratio of plasma pressure to magnetic pressure from the plasma's own current, a stability-relevant parameter.
- EFIT and GATO: codes that compute the plasma equilibrium shape and its magnetohydrodynamic stability. · level: research-level

<details><summary>Original abstract</summary>

Sawtooth discharge is an important discharge mode in tokamak experiments. Based on ohmic discharge experiments in the HL-2A tokamak and employing the MHD equilibrium code EFIT and stability code GATO, this study investigates the evolution of kink modes in toakamk sawtooth discharges by simulating and scanning the magnetohydrodynamic (MHD) equilibrium and stability at different axial safety factor (q_0) and poloidal beta (\b{eta}_"p" ). The results indicate that during the sawtooth quiescent phase, the q_0 of circular cross-section plasma typically ranges between 0.6 and 0.8, while the q_0 of divertor plasma is slightly less than 1, and it relaxes to slightly above 1 when the sawtooth wave collapses. When q_0<1, an m=1/n=1 internal kink mode appears in the plasma. If \b{eta}_"p" >0.3, the mode becomes unstable. As \b{eta}_p increases, the instability continues to develop, and at higher \b{eta}_"p" , the growth of kink instability leads to internal disruptions, triggering sawtooth collapse. Sawtooth discharges are in a dynamic process where the plasma oscillates between unstable (when q_0<1) and stable (when q_0>1) states during each sawtooth cycle. As long as the operational \b{eta} limit is not beyond, internal disruptions caused by kink instability do not lead to major disruptions. Whether the plasma disrupts or not depends on whether the kink mode continues to develop, so the operational \b{eta} limit is determined on the base of the kink mode \b{eta} limit when q_0~>1. We explained the internal disruptions and sawtooth collapses from the perspective of evolution of kink modes according to experimental and simulation results.

</details>

### [Evaluation of Explicit Algebraic Reynolds Stress Models for Turbulent Flow Simulations](https://arxiv.org/abs/2612.24890)
*Thamires das Chagas Silva, Jo\~ao Luiz F. Azevedo* · `physics.flu-dyn` · arXiv:2612.24890v1 · relevance 0.09

- **In one sentence**: Evaluates two explicit algebraic Reynolds stress models, nonlinear turbulence closures, within 3-D RANS finite-volume simulations of transonic aeronautical flows with shocks, shock-boundary layer interaction and separation.
- **In plain words**: This paper looks at how well a computer method predicts the swirling, chaotic motion of air around aircraft wings at high speed, where shock waves form and the airflow can separate from the surface. The authors test two more advanced versions of a standard turbulence model, which try to capture how the airflow's internal stresses behave in a more detailed way. The text reports that the test cases, though somewhat simplified, suggest these nonlinear models could improve predictions of transonic flows with shock waves.
- **Why it matters**: Predicting shock waves and separated flow accurately matters for designing aircraft efficiently, and the paper argues the models could be a cost-effective option for industry. The text only describes simplified test cases and shows "potential" for improvement, so the size and reliability of the gain is not established here.
- **Background needed**: - RANS (Reynolds-averaged Navier-Stokes) equations: the standard averaged equations for fluid flow, which need a turbulence model to close them.
- Turbulence model: a simplified rule for the effect of small, chaotic eddies on the average flow.
- Reynolds stresses: the extra apparent stresses that turbulent eddies produce in the flow.
- Explicit algebraic Reynolds stress model (EARSM): a cheaper, simplified form of a fuller stress-transport model, which is nonlinear and can capture effects a basic model misses.
- Finite volume method on unstructured grids: a way of dividing the flow region into many small cells and solving the equations cell by cell.
- Transonic flow and shock waves: flow near the speed of sound where thin pressure jumps form on wings.
- Shock-boundary layer interaction and separation: a shock hitting the thin layer of slow air near a surface, which can cause the flow to detach. · level: research-level

<details><summary>Original abstract</summary>

Two explicit algebraic Reynolds stress models (EARSMs) are evaluated in the present work to simulate turbulent flows around aeronautical configurations. The paper solves the 3-D Reynolds-averaged Navier-Stokes (RANS) equations, coupled with appropriate turbulence closure models. Equations are discretized using a cell-centered, finite volume method for general unstructured grids. The main thrust of the work is to study the possible improvement in the representation of flight conditions in which there are shock waves, interaction between shock waves and boundary layers, or flows with separation. The present work is part of an effort concerned with evaluating the effects of more advanced turbulence models in the solution of such flows, at the same time that providing for a cost-effective flow simulation capability that could be used by industry. The test cases addressed in the paper, although still somewhat simplified, demonstrate that there is potential for improvement in the representation of transonic flows with shock waves with the use of the nonlinear turbulence models.

</details>

## Biological physics

### [Non-reciprocal consumer-resource dynamics beyond the classical niche paradigm](https://arxiv.org/abs/2612.24906)
*Paul Duruisseau, Ada Altieri* · `cond-mat.dis-nn` · arXiv:2612.24906v1 · relevance 0.05

- **In one sentence**: A dynamical mean-field analysis of the non-reciprocal MacArthur consumer-resource model, deriving effective stochastic dynamics and a linear stability threshold for logistic, sublinear, and chemostat-type resource supply.
- **In plain words**: The paper asks when many species competing for shared food sources settle into a stable mix and when their populations keep fluctuating. It models consumers and resources where the effect of consumers on resources differs from the effect of resources on consumers, and it uses a statistical-physics method to reduce the large system to simpler random processes. The text reports that, for logistic resource growth, the onset of instability depends on how reciprocal the interactions are and on the ratio of surviving consumers to resources that are not used up.
- **Why it matters**: Most classical ecology models assume reciprocal competition, so this work tests how much that assumption matters for stability. The abstract suggests the result links ecological selection to dynamical stability, but the text alone does not show how far the conclusions extend to real communities.
- **Background needed**: - Consumer-resource model: species (consumers) eat shared resources, which regrow or are supplied from outside.
- Reciprocity: whether species affect each other equally in both directions; non-reciprocal means they do not.
- Mean-field theory: approximates a large system by an average effect on each member, valid in the large-system limit.
- Generating functional: a mathematical tool from statistical physics for deriving averaged dynamics of random systems.
- Linear perturbation analysis: checks whether a small disturbance from a steady state grows or dies out.
- Logistic growth: resource growth that slows as the resource approaches a maximum level; sublinear growth and chemostat supply are alternative renewal rules.
- Coexistence vs. persistent fluctuations: stable mixed populations versus populations that keep oscillating or changing. · level: research-level

<details><summary>Original abstract</summary>

When does competition for resources lead to stable coexistence, and when does it generate persistent fluctuations? We address this question through a dynamical mean-field theory of the non-reciprocal MacArthur consumer-resource model, in which resource depletion and consumer growth are governed by distinct, correlated interaction matrices. Using a generating functional approach, we derive effective stochastic processes that retain the full retarded feedback between consumers and resources in the thermodynamic limit. For logistic resource growth, a linear perturbation analysis reveals that the onset of collective instability is controlled by the interplay between interaction reciprocity and the ratio of surviving consumers to non-depleted resources. For more general supply mechanisms, including sublinear growth and chemostat dynamics, this threshold is further modulated by a factor quantifying the heterogeneity of individual resource responses. These results connect ecological selection to dynamical stability and clarify how resource renewal shapes coexistence in non-reciprocally interacting communities.

</details>

### [Percolation-based model of the time-dependent elastic properties of porous titanium-bone tissue composites](https://arxiv.org/abs/2612.23028)
*Daria Kyvala* · `physics.bio-ph` · arXiv:2612.23028v1 · relevance 0.05

- **In one sentence**: An effective percolation model is used to describe how the stiffness (Young's modulus) of porous titanium scaffolds filled with ingrowing bone evolves over time, comparing two competing hypotheses about when bone connects across the pores and when it matures.
- **In plain words**: A metal implant with a sponge-like structure is often placed into bone, and over time new bone grows into its pores and stiffens the combined material. This paper builds a simple mathematical model of how the stiffness rises as bone fills the pores and links up into a continuous network. The authors fitted it to earlier experimental data for titanium scaffolds with 30, 40 and 50% porosity, and found that assuming the bone connects early, before it fully matures, fits the data slightly better with fewer adjustable parameters.
- **Why it matters**: Whether an implant becomes mechanically locked into bone depends on whether the new tissue forms a connected network, not just on how much is present, so a simple connectivity-based model could help frame implant design. The text presents this as a minimal, first-step framework; its relevance to predictive bone-growth models is a stated aim rather than a demonstrated result.
- **Background needed**: - Young's modulus: a measure of how stiff a material is under load.
- Porosity: the fraction of a material's volume that is empty space (pores).
- Percolation: the threshold at which scattered filled pieces first link into one connected, spanning network, as in water seeping through a porous rock.
- Scaffold: a porous structure that supports new tissue growth, here a titanium implant.
- Maturation: the process by which newly deposited bone becomes denser and stiffer over time.
- Fitting with adjustable parameters: tuning model settings to match measured data; fewer tunable settings for the same fit is generally considered a point in a model's favour. · level: research-level

<details><summary>Original abstract</summary>

Changes in the mechanical properties of implanted metallic scaffold into a bone depend not only on the amount and its maturation, but also on ability of the ingrown bone to form a mechanically connected network within the scaffold pores. This work presents an effective percolation model for calculating the time-dependent evolution of the Young's modulus of a titanium-bone biocomposite. The model was applied to previously reported experimental data for titanium scaffolds with porosities of 30, 40 and 50%. Two competing mechanisms were considered by two alternative hypotheses. The first hypothesis assumes that a connected bone network is formed at an early stage and is followed by subsequent tissue maturation. In other words, percolation and the formation of a large connected cluster within the pore space occur earlier than the major maturation of the bone tissue. The second hypothesis assumes that newly formed bone has only a weak mechanical impact before maturation and the main increase in the elastic modulus occurs later, when a percolating cluster is formed by already matured bone tissue. Both hypotheses reproduce the experimental data, although H1 provides a better fit with fewer adjustable parameters, supporting the early-connectivity scenario. The proposed model provides a minimal description of bone filling, connectivity and maturation, relating these processes to the macroscopic stiffness without explicitly resolving the spatial mechanobiology of the scaffold. The results demonstrate how alternative assumptions about bone network formation and maturation can be examined within a common mechanical framework. The model provides a basis for further development towards predictive descriptions of bone growth and scaffold-tissue interaction.

</details>

## Climate, atmosphere and Earth

### [Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives](https://arxiv.org/abs/2612.23292)
*Qingsong Xu, Yao Li, Jonathan L. Bamber et al.* · `cs.CV` · arXiv:2612.23292v1 · relevance 0.06

- **In one sentence**: HazardX is a unified framework that reviews and benchmarks multimodal foundation models for monitoring (extracting hazard states from Earth observation data) and forecasting (predicting hazard evolution) of floods, landslides, and wildfires, and proposes a modular agent-style vision for integrated hazard intelligence.
- **In plain words**: This paper is about using large, general-purpose AI models to watch and predict natural disasters such as floods, landslides, and wildfires. The authors note that spotting where a disaster is happening from satellite and other Earth-imaging data, and predicting how it will spread, have mostly been studied separately. They reviewed existing datasets and methods for both tasks, then tested 20 monitoring methods and 11 forecasting methods on several public datasets. They report that no single model design or size worked best every time; results depended on the hazard, the type of sensor, the time span considered, and how the model was adapted to the task.
- **Why it matters**: Disaster risk is rising with climate change and growing exposure, so tools that connect detection and prediction could support emergency planning. The benchmark results are useful as a guide to what does and does not transfer across hazards, though the text is a framework and review paper, and the practical impact on real decisions is a perspective rather than a demonstrated outcome.
- **Background needed**: - Earth observation (EO): data from satellites and aircraft, including optical images, radar, and multiple light bands.
- Foundation model: a large AI model pretrained on broad data and then adapted to specific tasks.
- Multimodal: combining different kinds of data, such as several sensors, weather inputs, and terrain maps.
- Spatiotemporal: varying across both space (location) and time.
- Monitoring vs. forecasting: monitoring describes what is happening now; forecasting predicts what will happen next.
- Benchmark: a standard set of datasets and tasks used to compare methods fairly.
- Pretraining domain and downstream adaptation: the data a model first learned from, and how it is tuned for a new job. · level: research-level

<details><summary>Original abstract</summary>

As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extracting observed hazard states from Earth observation (EO) data, whereas forecasting seeks to predict their subsequent spatiotemporal evolution. This fragmentation limits systematic comparison across hazards and modelling paradigms and constrains the development of multimodal foundation models. Here, we introduce HazardX, a unified framework for multimodal foundation models in natural hazard monitoring and forecasting. Specifically, HazardX-Monitoring reviews representative monitoring datasets and methods and organizes heterogeneous spatial, spectral, temporal, and cross-sensor EO information within a common multimodal representation paradigm. HazardX-Forecasting reviews natural hazard forecasting datasets and modelling approaches and establishes a multimodal spatiotemporal formulation that integrates evolving hazard states and dynamic forcings with static environmental attributes. HazardX-Bench independently evaluates monitoring and forecasting capabilities across floods, landslides, and wildfires, benchmarking 20 methods on six monitoring datasets and 11 methods on four forecasting datasets. The results show that no single architecture or model scale is consistently optimal; performance instead depends on hazard characteristics, sensing configuration, temporal context, pretraining domain, and downstream adaptation. These findings motivate HazardX-Agent as a perspective on modular hazard intelligence, in which multimodal foundation models serve as reusable components for integrated monitoring, forecasting, and decision support. The HazardX community is publicly available at https://github.com/HydroPML/HazardX.

</details>

### [Report-source composition and turbulence-intensity shares in the U.S. pilot-report archive, 2001-2025](https://arxiv.org/abs/2612.23257)
*Denys Kolomiiets* · `physics.ao-ph` · arXiv:2612.23257v1 · relevance 0.06

- **In one sentence**: A source-aware audit of the U.S. pilot-report (PIREP) archive finds that the apparent 2001-2025 decline in the share of moderate-or-greater turbulence reports depends on the time window, the denominator, and the mix of report sources, so it cannot yet be read as atmospheric change.
- **In plain words**: Pilots file reports of bumpy air, and the public archive of these reports is often used to ask whether turbulence on cruise flights is getting worse. This paper checks which trend claims the archive can actually support. It finds that the share of reports rated moderate or stronger fell from about 65% in 2001 to about 38% in 2025, but that this fall is tangled up with changes in who files the reports and how they are submitted.
- **Why it matters**: Climate models and reanalyses suggest clear-air turbulence may be increasing, so a widely used observational record that seems to show the opposite is worth scrutiny. The paper's main lesson is methodological: trends drawn from voluntary report archives can reflect reporting practices rather than the sky.
- **Background needed**: - PIREP: a pilot's voluntary report of weather conditions, including turbulence intensity (light, moderate, severe).
- MOD+: reports rated moderate or greater.
- Clear-air turbulence: turbulence in cloud-free air, hard to see and hard to forecast.
- Reanalysis: a gridded reconstruction of past weather that combines models with observations.
- Odds ratio per decade: how much the odds of a moderate-or-greater report change every ten years; 0.64 means the odds drop by about a third per decade.
- Source mix and fixed effects: statistical controls that separate changes in who reports from changes in the underlying trend.
- Change-point detection: methods that look for abrupt breaks in a time series; the paper tests whether such breaks or a smooth decline fit better.
- Autocorrelation: when neighboring values in a series are not independent, which can make apparent trends look more certain than they are. · level: research-level

<details><summary>Original abstract</summary>

Reanalyses and climate models indicate that clear-air turbulence at cruise altitudes is becoming more frequent. This paper asks which trend statements the public U.S. archive of pilot reports (PIREPs) supports. Its 15,964,131 records for January 2001 to October 2026, from the Iowa Environmental Mesonet, were hashed, decoded with a tested parser and de-duplicated. The primary sample is 1,922,573 turbulence-describing reports from transport jets at 25,000-45,000 ft over the contiguous United States in 2001-2025. Their share of moderate-or-greater (MOD+) reports falls from 64.6% in 2001 to 37.7% in 2025; the odds ratio per decade is 0.64 (nominal 95% interval 0.55-0.84). Tags in the text identify report-source streams: airline submissions through the Aviation Weather Center web form, tags of air route traffic control centers, and untagged reports. Their MOD+ shares differ up to 2.4-fold, and their mix changes. The mix accounts for 98-114% of the fall in 2004-2005, however a source is defined. Over the whole period its share depends on that definition and on the years compared: 10-47% between single years with streams as sources, -12% to 22% with the tag forms of each center pooled. The rest occurs within sources, including center-specific falls among untagged reports. Stream or tag fixed effects steepen the 2001-2025 odds ratio to 0.56 or 0.52, as most reports fall in 2015-2025, when the mix moved toward streams with higher MOD+ shares. A change-point detector calibrated for autocorrelated noise finds four or five breaks, and about four on a simulated smooth decline; a pre-specified shape test rejects the five-step model but not smooth change. Trend estimates from the archive therefore depend on the window, the denominator and the source mix. Reading them as atmospheric change requires source-aware models and calibration against an independent atmospheric record.

</details>

## Cosmology

### [The Fate of the Universe in Quintom Cosmology in Light of DESI DR2](https://arxiv.org/abs/2612.24699)
*Xin Ren, Yi-Fu Cai, Si-Yu Li et al.* · `astro-ph.CO` · arXiv:2612.24699v1 · relevance 0.21

- **In one sentence**: This paper studies the long-term future of the Universe in Quintom dark energy models, using DESI DR2 constraints on the CPL parametrization and a two-field oscillating Quintom model whose equation of state repeatedly crosses the cosmological-constant boundary.
- **In plain words**: The paper asks how the universe will end if dark energy, the unknown force driving cosmic expansion, changes over time in the way some recent measurements hint. Under the simple CPL extrapolation of the DESI DR2 results, the expansion would eventually switch from speeding up to slowing down. The authors also study a more complicated model in which the universe alternates between expanding and contracting phases.
- **Why it matters**: Recent DESI measurements have suggested that dark energy may not be constant, and the future fate of the universe depends on that behaviour. The text shows the authors' conclusions are model-dependent extrapolations, so they indicate what the models would imply rather than what will happen. Their relevance to the real universe remains open.
- **Background needed**: - Dark energy: the unidentified component thought to drive the accelerating expansion of the universe.
- Equation of state (EoS): a number w giving the ratio of dark energy's pressure to its energy density; w = -1 corresponds to a cosmological constant (a fixed energy density).
- Quintom: a class of dark energy models where w crosses the -1 boundary over time, in either direction.
- CPL parametrization: a standard simple formula, w(a) = w0 + wa(1 - a), describing how w changes with the cosmic scale factor a.
- DESI DR2: the second data release of the Dark Energy Spectroscopic Instrument, a galaxy survey measuring cosmic expansion history.
- Accelerated vs decelerated expansion: whether the expansion rate is speeding up or slowing down.
- Extrapolation: predicting far beyond the range where data exist, which carries large uncertainty. · level: research-level

<details><summary>Original abstract</summary>

We investigate the future fate of the Universe in Quintom dark energy scenarios. We first summarize the possible future fates of the Universe corresponding to different parametrized dark energy models. In particular, the Dark Energy Spectroscopic Instrument DR2 constraints favoring a Quintom-B evolution suggest a future transition from accelerated to decelerated expansion under the Chevallier--Polarski--Linder (CPL) extrapolation. We then consider a two-field oscillating Quintom model in which the effective dark energy EoS repeatedly crosses the cosmological constant boundary. By relating the model parameters to the observationally constrained CPL parameters, we investigate its future cosmological evolution. The oscillating Quintom scenario exhibits alternating phases of cosmic expansion and contraction, demonstrating that this scenario can produce a richer evolutionary behavior for the Universe.

</details>

### [Cosmic birefringence tomography with radio galaxies II: Constraints on dark energy induced birefringence and its frequency independence](https://arxiv.org/abs/2612.25071)
*Fumihiro Naokawa, Toshiya Namikawa* · `astro-ph.CO` · arXiv:2612.25071v1 · relevance 0.15

- **In one sentence**: Constrains the redshift evolution of dark-energy-induced cosmic birefringence (rotation of light polarization) using radio galaxy polarization samples, tests the n-pi phase ambiguity, and bounds the frequency dependence (spectral index d) of the late-time signal.
- **In plain words**: This paper asks whether the plane of polarized light from distant sources is slightly twisted as it travels through the universe, and whether any such twist is caused by dark energy. The authors use a catalogue of radio galaxies, whose light's polarization angle depends on distance, to look for this twist. They find no clear twist: the best estimate is consistent with zero, though it is also consistent with the small values some cosmic microwave background studies have reported.
- **Why it matters**: If real, a rotation of light's polarization over cosmic time would point to new physics beyond the standard model, such as dark energy interacting with light. The paper also gives a tighter limit on how the effect depends on frequency, which helps rule out some explanations such as Faraday rotation from magnetized plasma. Whether the constraint holds up depends on calibration systematics, which the text notes it may still include.
- **Background needed**: - Polarization: the orientation of the light wave's oscillation; birefringence is a rotation of that orientation as light travels.
- Cosmic birefringence: a hypothesized rotation of light across cosmological distances, possibly from new physics.
- Dark energy: the unknown component driving the accelerating expansion of the universe.
- Redshift: a measure of how far away (and how long ago) a source is, based on how its light is stretched.
- Radio galaxies: distant galaxies emitting radio waves whose polarization can be measured.
- Phase ambiguity (n pi): a rotation is only measured modulo pi, so the true value could differ by any integer multiple of pi; the paper tests these possibilities.
- Spectral index d: describes how the rotation scales with observing frequency; Faraday rotation corresponds to d = -2.
- Systematics / miscalibration: errors in instrument angle calibration that can mimic a rotation.
- Sigma (1 sigma, 5 sigma): measures of statistical confidence; larger means less likely to be chance. · level: research-level

<details><summary>Original abstract</summary>

We constrain the redshift evolution of cosmic birefringence induced by dark energy using the standard cross samples obtained by Battye, Jackson \& Browne (2026). We conclude that dark-energy-induced birefringence for nonzero integer values of $n$ associated with the $n\pi$ phase ambiguity are rejected. If $n=0$, we obtain $\beta_{\mathrm{CMB}} = -0.3 \pm 1.3~\mathrm{deg}$ that could still include systematics from miscalibration angle. This result is consistent with zero but also includes the values of $\beta_{\mathrm{CMB}}$ reported from CMB observations within $1\sigma$. We further investigate the frequency dependence of the reported cosmic birefringence signal using our dataset, and obtain the most stringent constraint on the spectral index for the late time cosmic birefringence, $d = -0.11^{+0.39}_{-0.33}$, excluding Faraday rotation ($d=-2$) at more than $5\sigma$.

</details>

## Galaxies

### [JADES: How Star Formation Histories Trend with Large-Scale Environment Across 0.1 < z < 14](https://arxiv.org/abs/2612.23227)
*Tristen Shields, Yongda Zhu, Marcia Rieke et al.* · `astro-ph.GA` · arXiv:2612.23227v1 · relevance 0.18

- **In one sentence**: Using simulation-based inference SED fitting on about 105,000 GOODS-S galaxies (0.1 < z < 14) with JWST NIRCam photometry, this paper measures how star formation rate, its burstiness, and stellar mass correlate with local galaxy density across cosmic time.
- **In plain words**: The paper studies how galaxies' star-making activity depends on the neighbourhood they live in, from the nearby universe back to when it was only a few hundred million years old. The authors estimated the properties of about 105,000 galaxies in one well-studied patch of sky from their brightness in 17 infrared filters, and measured local density with a statistical smoothing method. They report that stellar mass rises with density at all epochs, and that signs of environmental quenching (star formation shutting down in dense regions) appear at lower redshifts.
- **Why it matters**: It connects how galaxies switch between bursts and lulls of star formation to the wider cosmic web, a question JWST data has only recently made testable at high redshift. The text does not establish how general these trends are beyond this one field, so the findings should be read as results for GOODS-S specifically.
- **Background needed**: - Redshift (z): a measure of distance and look-back time; higher z means the light was emitted earlier in cosmic history. z = 14 is roughly 300 million years after the Big Bang.
- JWST / NIRCam: the James Webb Space Telescope and its infrared camera, which measures galaxy brightness through multiple filters.
- SED fitting: inferring a galaxy's properties (mass, star formation history) by matching its multi-colour brightness to models.
- Simulation-based inference (SBI): a machine-learning method that learns the link between model parameters and observations from many simulated examples.
- Star formation history (SFH): how a galaxy's star-making rate changed over time; "dense basis" is one flexible non-parametric way to describe it.
- Burstiness: here, the ratio of star formation in the last 10 million years to that in the last 100 million years.
- Environment: local galaxy density, measured with weighted kernel density estimation (a smoothed count of nearby galaxies).
- Quenching: the shutdown or strong suppression of star formation.
- GOODS-S: a well-studied deep-sky survey field in the southern sky. · level: research-level

<details><summary>Original abstract</summary>

Observations from JWST have revealed that high redshift galaxies go through bursts and quiescent periods in their star formation histories (SFHs). It is well-known that observed properties of galaxies are correlated with their environment, with star formation (and possibly bursty star formation) being among them. In this work, we use a simulation-based inference (SBI) approach for SED fitting to infer the SED parameters for ~105,000 galaxies within the GOODS-S field with photometric redshifts $0.1 < z < 14$. We train an SBI model to infer physical galaxy parameters from integrated photometry in 17 JWST/NIRCam filters, with the flexibility to account for missing coverage in different filters. Using the "dense basis" non-parametric SFHs to measure star formation averaged on different timescales, and weighted Gaussian kernel density estimation (KDE) with boundary correction to measure galaxy environment, we explore how star formation and the burstiness of SFHs correlate with environment across redshift and stellar mass. Stellar mass trends positively with environment at all redshifts. We find evidence for environmental quenching at $z < 2$ and $M_\star > 10^8 M_{\odot}$, while specific star formation trends positively with the environment at most stellar masses at $2 < z < 3$. The burstiness of SFHs, defined as the ratio of SFR in the last 10 Myr to the last 100 Myr, trends positively with the environment at low masses ($M_{\star} < 10^{7.5} M_{\odot}$) for redshifts $z < 3$, and at masses $10^7 < M_{\star} < 10^9 M_{\odot}$ for redshifts $z > 3$.

</details>

### [CampFIRE: massive, bound star clusters dominate star formation in simulated high-redshift galaxies](https://arxiv.org/abs/2612.23133)
*Connor A. Painter, Jenna Samuel, Michael Boylan-Kolchin et al.* · `astro-ph.GA` · arXiv:2612.23133v1 · relevance 0.15

- **In one sentence**: Using the CampFIRE-800 cosmological simulation (FIRE-3 physics, 5 comoving Mpc box), this paper analyzes 1488 bound star clusters at 9 ≲ z ≲ 20 and finds that massive bound clusters account for most star formation at that epoch, with a shallow cluster mass function (β ≈ −1.23 ± 0.04) and truncation mass near 3×10^6 M☉.
- **In plain words**: This paper studies how stars form in clumps in the early universe, roughly 150 to 500 million years after the Big Bang, using a computer simulation of galaxy formation. The authors tracked about 1,500 dense, gravitationally bound groups of stars called star clusters and asked how much of the new star formation they account for. They report that the largest clusters produce most of the stars born in that period, and that many of the early star-forming systems look like isolated cluster-like dwarf galaxies.
- **Why it matters**: If clustered star formation dominates in early galaxies, observations of high-redshift galaxies may need to be interpreted with that in mind. The simulated clusters are said to resemble recent observations of compact young clusters and to be plausible ancestors of old metal-poor globular clusters, though the text does not establish how well the simulation matches those observations in detail.
- **Background needed**: - Redshift (z): a measure of how far back in time we look; higher z means earlier in cosmic history. z ≈ 9–20 is roughly the first few hundred million years after the Big Bang.
- Star cluster: a dense group of stars formed together from one gas cloud and held together by gravity.
- Bound cluster: one whose stars are gravitationally held together and so can persist rather than dispersing quickly.
- Globular cluster: an old, compact, tightly packed group of stars orbiting a galaxy, typically metal-poor.
- Metal-poor: containing few elements heavier than hydrogen and helium, as is typical of early-universe gas.
- Cosmological simulation: a computer model that evolves gravity, gas, and star formation over cosmic time.
- FIRE: a family of galaxy-formation simulation physics models; FIRE-3 is a version of it.
- Comoving Mpc: a distance unit that expands with the universe; 1 Mpc is about 3.26 million light-years.
- Mass function: how many objects exist at each mass; a slope β describes how steeply numbers fall with mass.
- Solar mass (M☉): the mass of the Sun, used as a unit. · level: research-level

<details><summary>Original abstract</summary>

Theoretical expectations and recent observational results point to an increasing contribution of massive, bound clusters to star formation as gas surface densities increase, a condition expected to be common in galaxies at cosmic dawn. We analyze $1488$ bound star clusters with masses of $M_{\rm cl} \gtrsim 4 \times 10^4\,M_\odot$ (corresponding to $\ge 50$ particles) identified at $9 \lesssim z \lesssim 20$ in CampFIRE-800, a cosmological simulation of galaxy formation implementing FIRE-3 physics over a ($5\,{\rm comoving\,Mpc})^3$ volume. Cluster initial masses ($M_{\mathrm{cl}} = 10^4\mathrm{-}10^7\,M_{\odot}$), age spreads ($\sigma_{\mathrm{age}} = 0.2\mathrm{-}5\,\mathrm{Myr}$), and sizes ($R_{\mathrm{cl},50} = 1\mathrm{-}10\,\mathrm{pc}$) are consistent with recent observations of high-$z$ compact single-burst star clusters and expected progenitors of local metal-poor globular clusters. The simulated clusters are long-lived: $79\%$ of identified clusters survive to the simulation end at $z=8.9$ (with a corresponding maximum age of $\sim 350\,\mathrm{Myr}$). Simulation-wide, star formation is dominated by massive, bound clusters: $72\%$ of $z>9$ star formation originates in clusters with $M_{\mathrm{cl}} \ge 4 \times 10^4\,M_{\odot}$ and $48\%$ comes from clusters with $M_{\mathrm{cl}} \ge 10^6\,M_{\odot}$. The global cluster mass function has a shallow slope of $\beta \approx -1.23 \pm 0.04$ and truncation mass of $M_{\mathrm{crit}} \approx 3 \times 10^6\,M_{\odot}$. Intriguingly, $\gtrsim 50\%$ of star formation before $z=11$ occurs in isolated star-cluster-like dwarf galaxies, which have similar physical properties to clusters in other galaxies but occupy their own dark matter halo. These results underscore the importance of understanding clustered star formation in systems with high gas surface densities when interpreting observations of high-redshift galaxies.

</details>

## Exoplanets and planetary science

### [Spatially Resolved Gas Surface Densities in the HD 169142 disc from Pressure-broadened CO Line Wings](https://arxiv.org/abs/2612.24344)
*Tomohiro C. Yoshida, Hideko Nomura, Sean M. Andrews et al.* · `astro-ph.EP` · arXiv:2612.24344v1 · relevance 0.15

- **In one sentence**: Using pressure-broadened CO J=2-1 line wings from a deep concatenated ALMA image cube, the authors constrain the radial gas surface density profile of the 10 Myr-old HD 169142 protoplanetary disc, finding a gas ring near 64 au colocated with a dust ring, with spirals suggesting a gravitationally self-regulated disc.
- **In plain words**: This paper looks at the gas around a young star, HD 169142, which is surrounded by a disc of gas and dust where planets may form. Gas is hard to weigh directly, so the authors used the faint, broadened edges of a carbon monoxide signal, which depend on how squeezed the gas is, to estimate how much gas sits at each distance from the star. They found a ring of gas about 64 astronomical units out, lying where a ring of dust is, and a substantial amount of gas for a star of this age.
- **Background needed**: - Protoplanetary disc: a rotating disc of gas and dust around a young star, where planets form.
- Herbig Ae star: a young, fairly massive star, here about 10 million years old.
- Gas surface density: how much gas mass lies per unit area at a given distance from the star; it controls how much material is available for planets.
- CO J=2-1: a rotational transition of carbon monoxide, a molecule used as a tracer of disc gas, observed at millimetre wavelengths.
- ALMA: the Atacama Large Millimeter/submillimeter Array, a radio telescope in Chile; the authors combined archival data sets.
- Pressure broadening: collisions with molecular hydrogen widen spectral lines, and the widened wings reveal gas density.
- Gravitational instability: when a disc's self-gravity becomes strong enough to form clumps or spirals; the paper says the gas is near this threshold.
- Astronomical unit (au): the Earth–Sun distance; 64 au is well beyond Neptune's orbit in our solar system.
- Jupiter mass (M_Jup): a unit for mass; the ring holds about 22–90 Jupiter masses of gas. · level: research-level

<details><summary>Original abstract</summary>

Characterizing the physical and chemical structures of protoplanetary discs is fundamental to understanding the processes of planet formation. In particular, the gas surface density is a critical parameter, as it determines the quantitative potential for planet formation and the gas regulates physical and chemical processes within the disc. However, it has been challenging to observationally measure the gas surface densities with conventional methods. We aim to constrain the radial profile of the gas surface density in the nearby protoplanetary disc surrounding the 10 Myr-old Herbig Ae star HD 169142 and discuss its planet formation potential in terms of its gas content. We produced a deep image cube of the CO $J=2-1$ line at 0.15 arcsec resolution by concatenating all available archival Atacama Large Millimeter/submillimeter Array (ALMA) data. Our analysis focuses on the Lorentzian line wings resulting from pressure broadening, which is sensitive to the volume density of molecular hydrogen. We detect radially resolved pressure-broadened line wings and constrain the radial profile of the total gas surface density. The gas surface density shows a ring-like structure and peaks at $r=64$ au with a value of $13-51$ g cm$^{-2}$. The gas ring is colocated with the outer ring of the dust continuum disc. The gas mass within the ring at $r\sim64$ au is substantial and is estimated to be $22-90\ M_{\rm Jup}$. The gas surface density is around the threshold for gravitational instability. We also detect tightly wound spirals in the CO disc, implying that the disc is in a gravitationally self-regulated state. The detection of a significant reservoir of gas in a 10 Myr-old disc is not fully consistent with standard disc evolution scenarios, in which the gas disc is typically assumed to dissipate within the first few Myr. This may also extend the planet formation window beyond previous expectations.

</details>

### [The Search for the Planet Predicted by a Velocity Kink in the HD 97048 Protoplanetary Disk](https://arxiv.org/abs/2612.23150)
*Camryn Mullin, Ruobing Dong, Jarron Leisenring et al.* · `astro-ph.EP` · arXiv:2612.23150v1 · relevance 0.15

- **In one sentence**: JWST/NIRCam coronagraphic imaging (F200W and F444W, with ADI and RDI) tests a kinematically predicted planet in the HD 97048 protoplanetary disk and finds an F200W-only companion candidate that the authors cannot confirm as a planet.
- **In plain words**: Young stars are surrounded by disks of gas and dust where planets form, and some disks show a local bend in how their gas moves, which may betray a hidden planet. This paper looked for the planet predicted for the star HD 97048 using the James Webb Space Telescope. The team found a faint point of light in one infrared filter at the wrong position angle, but it was not seen in the other filter, so the authors cannot say it is a planet.
- **Why it matters**: Kinks in disk gas motion are an indirect way to suggest newborn planets, so a direct image test of one of these predictions matters for whether the method works. The result is inconclusive: the candidate may be leftover starlight or disk structure, and the paper reports a non-detection only at the predicted spot in the other filter.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Velocity kink: a localized change in the speed of disk gas, measured from its spectral lines, proposed as a sign of an embedded planet's gravity.
- Direct imaging: photographing a planet's own light, which is very hard because starlight is far brighter; coronagraphs block the central star.
- JWST/NIRCam: the James Webb Space Telescope's near-infrared camera; F200W and F444W are two of its filters at different infrared wavelengths.
- ADI and RDI: two ways to subtract starlight, using the star's own rotation over time (ADI) or a reference star's image (RDI).
- Jupiter mass (M_Jup): a unit of planetary mass; a planet's brightness is converted to mass using evolutionary models that assume an age, here 1 million years.
- Sigma (5.3σ): a measure of how unlikely a signal is to be noise; higher means more confident. · level: research-level

<details><summary>Original abstract</summary>

Localized kinks in protoplanetary disk gas kinematics offer a promising indirect route to discovering newborn planets, yet independent confirmation of these candidates remains elusive. We present the latest targeted direct-imaging test of the kink-planet paradigm using JWST/NIRCam observations of HD 97048, a benchmark system wherein a $2$-$3$$\,M_{\rm Jup}$ planet has been predicted at a projected separation of $0.45^{\prime\prime}$. We perform coronagraphic imaging with the F200W and F444W filters using angular differential imaging (ADI) and reference star differential imaging (RDI). The F200W ADI results reveal a $5.3\sigma$ companion candidate offset by $34^\circ$ in position angle from the predicted planet location, with a clump at the same position in the F200W RDI data, but no corresponding detection in F444W with either method. The F200W flux of $4.5\times10^{-4}$Jy indicates a planet mass of $9.2\,M_{\rm Jup}$ for a 1 Myr planet under AMES-Cond evolutionary models and assuming no local disk extinction. The F444W upper limit is compatible with this photometric interpretation. Residual ADI systematics and structured scattered light from the disk prevent us from confirming the planetary nature of this source. At the outer edge of the scattered-light disk, our F200W data reach a detection limit of $1.7\times10^{-6}$ Jy, corresponding to $0.4\,M_{\rm Jup}$ under the same evolutionary model assumptions. The RDI analysis further resolves the disk rings in total intensity and reveals azimuth-dependent brightness asymmetries that may trace shadows or intrinsic nonaxisymmetric structure.

</details>

## High-energy astrophysics

### [A Crustal-Avalanche Mechanism for Repeating Fast Radio Bursts Lacking Earthquake-Like Productivity](https://arxiv.org/abs/2612.23264)
*Yoshiyuki Inoue, Shotaro Yamasaki, Takahiro Hatano* · `astro-ph.HE` · arXiv:2612.23264v1 · relevance 0.26

- **In one sentence**: Using 17,025 FAST burst entries from four repeating fast radio burst sources, the paper tests whether bigger bursts trigger more follow-on bursts, finds no energy dependence, and reports that an Olami-Feder-Christensen crustal-avalanche model matches the result while earthquake-like sequences do not.
- **In plain words**: Fast radio bursts are brief, very bright flashes of radio waves from distant neutron stars, and some sources repeat. The study asks whether a stronger flash makes more follow-up flashes soon after, as bigger earthquakes tend to have more aftershocks. The authors found no such link in the data, and a model of a crust slipping in small avalanches, with its settings fixed before looking at timing, agrees with that finding better than earthquake-like sequences do.
- **Why it matters**: If the bursts behave differently from earthquakes, that constrains what drives their repetition, which is still debated. The text does not establish which physical mechanism is correct, and the reported differences are at the level of a few standard deviations, so the result should be read as suggestive.
- **Background needed**: - Fast radio bursts (FRBs): millisecond-scale flashes of radio waves from outside our galaxy; some repeat.
- FAST: the Five-hundred-meter Aperture Spherical radio Telescope in China, which recorded the bursts.
- Aftershocks: smaller quakes following a main quake; bigger quakes usually have more aftershocks (the productivity law).
- Productivity exponent: a number describing how the count of follow-on events scales with the energy of the trigger; zero means no dependence.
- Sigma: a measure of how unlikely a result is by chance; 3.8 to 4.8 sigma is a fairly strong but not conclusive signal.
- Olami-Feder-Christensen model: a simple computer model of stress building and releasing in a slipping fault or crust, used here as a stand-in for a dissipative avalanche.
- Stochastic conversion and detection threshold: assumptions about how much of a quake's energy becomes radio energy and how faint a burst can be and still be seen. · level: research-level

<details><summary>Original abstract</summary>

Repeating fast radio bursts show aftershock-like timing, but whether larger bursts trigger more successors, as larger earthquakes do, is poorly constrained. Using 17,025 burst entries from four sources observed with FAST, we count successors beyond the sub-second scale of single bursts and find no energy dependence, with a productivity exponent $a_{\mathrm{eff}}=-0.030\pm0.030$. Earthquake-like sequences, forward modeled through a stochastic conversion of quake energy to radio energy and a detection threshold, lie 3.8 sigma - 4.8 sigma above this value, and stay above it over a wide family of conversions. A dissipative crustal avalanche of the Olami-Feder-Christensen class, seen through the same conversion and threshold with parameters fixed without timing data, predicts both $a_{\mathrm{eff}}=-0.027\pm0.035$ and the weak clustering of the bursts.

</details>

### [Impact of crust-core connection procedures on the tidal deformability of neutron stars](https://arxiv.org/abs/2602.11809)
*Junbo Pang, Hong Shen, Jinniu Hu* · `astro-ph.HE` · arXiv:2602.11809v1 · relevance 0.17

- **In one sentence**: This paper compares three ways of joining the crust and core equations of state in neutron stars and finds that the tidal deformability, but not the mass-radius relation, depends noticeably on which joining method is used.
- **In plain words**: Neutron stars are extremely dense stellar remnants, and computer models of their interiors need a description of the pressure and density inside them. Where the outer crust meets the inner core, the models that are used do not join smoothly, so the authors had to choose a way to stitch them together. They tried three stitching methods and checked how each one changed the star's size and how easily it is squeezed by a companion's gravity.
- **Why it matters**: Tidal deformability is the quantity that gravitational-wave detectors can constrain when two neutron stars merge, so a method choice that shifts it by more than 20% matters for reading those signals. The text does not show how large the effect is once observational uncertainties are included, so its practical significance for current constraints is not established here.
- **Background needed**: - Neutron star: the collapsed core of a massive star, roughly 1.4 times the Sun's mass packed into a city-sized sphere.
- Equation of state: a rule linking pressure to density inside a star; it determines the star's size and structure.
- Crust and core: the thin outer layer and the dense inner region, which are often modeled separately and must be joined.
- Tidal deformability (Λ): how easily a star is stretched out of shape by a neighbor's gravity; it leaves an imprint on the gravitational waves from a merger.
- Direct, crossover and segmented connections: three ways of handling the jump in the equation of state at the crust-core boundary.
- Mass-radius relation: how a star's radius changes with its mass, a commonly used observable. · level: research-level

<details><summary>Original abstract</summary>

We study the impact of crust-core connection procedures on various neutron-star properties, especially on the tidal deformability. We consider three types of connection procedures to treat the discontinuity in a nonunified equation of state around the crust-core transition: (1) the direct connection procedure, (2) the crossover connection procedure, and (3) the segmented method. Our results indicate that the mass-radius relations of neutron stars are almost unaffected by the details of the connection procedure. However, the tidal deformabilities of neutron stars are sensitive to the crust-core connection procedures. The tidal deformability is closely related to gravitational-wave measurements. For a canonical 1.4$M_\odot$ neutron star, uncertainties in the tidal deformability $\Lambda_{1.4}$ from different connection procedures can exceed 20\%. We find that the direct connection procedure yields significantly larger uncertainties in the tidal deformability, while the segmented method and crossover connection procedure provide relatively stable results.

</details>

## Stars and the Sun

### [EWOCS-X: Interstellar extinction and photometric evidence of CO ice in the direction of the supermassive star cluster Westerlund 1](https://arxiv.org/abs/2612.23291)
*V. Cusimano, M. G. Guarcello, V. Almendros-Abad et al.* · `astro-ph.GA` · arXiv:2612.23291v1 · relevance 0.13

- **In one sentence**: JWST/NIRCam narrowband imaging of the Westerlund 1 supermassive cluster maps its line-of-sight dust extinction via color-color diagrams and tests for CO ice absorption, with three A_V > 20 mag regions showing photometric CO ice evidence.
- **In plain words**: Astronomers studied a dense cluster of young, very massive stars in our galaxy that sits behind thick clouds of dust. Using infrared images from the James Webb Space Telescope, they measured how much dust dims the starlight across the field and looked for a frozen carbon monoxide signature in the dust. They found the dust is unevenly spread, with a gradient from west to east, and they flagged a dark, cloud-like region that may hold a cold molecular cloud of roughly 5 to 11 times the Sun's mass.
- **Why it matters**: Dust that dims starlight distorts how we measure the true brightness and age of a cluster, so characterizing it matters for the cluster's basic properties. The possible frozen carbon monoxide in a cold cloud near the cluster could help link the cluster to the cold material it formed from, though the text presents this as photometric evidence and not a confirmed detection.
- **Background needed**: - Westerlund 1 is a very dense, young star cluster in the Milky Way's disk, one of the most studied of its kind.
- Extinction (A_V, in magnitudes) is how much dust dims starlight at visible wavelengths; higher numbers mean more dust in the way.
- Color-color diagrams compare starlight brightness across filters; stars with similar dust amounts group together in them.
- Narrowband filters isolate narrow slices of infrared wavelengths, here used to look for a dip caused by frozen carbon monoxide ice.
- Ice absorption is a dip in light at specific wavelengths caused by molecules frozen onto dust grains in cold clouds.
- Gaussian mixture models and the Bayesian information criterion are statistical tools for sorting data into groups and choosing how many groups fit best.
- This is the tenth paper in the EWOCS survey series; the text does not give further detail on the wider survey. · level: research-level

<details><summary>Original abstract</summary>

Westerlund 1 is one of the most studied supermassive star clusters in the Milky Way. Because of its location in the Galactic plane, it suffers from high and patchy extinction, which must be characterized to constrain its fundamental parameters. In this paper, the tenth of the Extended Westerlund 1 and 2 Open Clusters Survey (EWOCS) series, we present JWST/NIRCam narrowband observations of Westerlund 1 to characterize the 3D distribution of the interstellar medium along the line of sight. From the [F150W]-[F200W] color of the stellar content we derived an extinction map, and we used the [F444W]-[F466N] color to search for CO ice absorption. Applying Gaussian mixture models and the Bayesian information criterion to the [F277W]-[F444W] vs. [F150W]-[F200W] color-color diagram, we divided the sources into populations with similar $A_V$ and, from their spatial distributions, reconstructed the stratification of the interstellar medium along the line of sight. The medium appears highly inhomogeneous, with a west-to-east extinction gradient across the field. The extinction of Westerlund 1 is $A_V \simeq 10$ mag, with members spanning $A_V \simeq 9$-12 mag. We identify three regions with $A_V > 20$ mag that also show photometric evidence of CO ice absorption. One of them, covered by JWST/MIRI images, coincides with a dark cloud-like structure consistent with being located in the environment of the cluster. This suggests the presence of a cold molecular cloud with an estimated mass of 5-11 $M_\odot$, for which we find photometric evidence consistent with CO ice absorption in the environment of Westerlund 1.

</details>

### [SBM1 mode of the RPW/Solar Orbiter instrument as a pathfinder of solar wind irregularities in the interplanetary space](https://arxiv.org/abs/2612.24896)
*D. L. Chechotkin, O. V. Dudnik, O. V. Yakovlev* · `astro-ph.SR` · arXiv:2612.24896v1 · relevance 0.13

- **In one sentence**: The paper proposes using SBM1 trigger events from the RPW instrument on Solar Orbiter as markers for compression regions and other irregularities in the solar wind, with examples showing multiple triggers over up to four hours tracking fine structure in large-scale solar wind parameter variations.
- **In plain words**: Solar wind is a steady stream of charged particles flowing outward from the Sun, and its uneven patches can cause space weather effects near Earth. This paper asks whether a particular kind of event recorded by the radio and plasma wave instrument on the Solar Orbiter spacecraft, called an SBM1 trigger, can flag where the spacecraft is inside one of these compressed patches. The author reports examples where several such triggers over a few hours seem to reveal fine detail in the larger changes in the wind.
- **Why it matters**: Compressed regions and irregularities in the solar wind are a known source of disturbances that reach Earth's magnetosphere, so a simple marker from an instrument already in flight could be useful. The text provides only illustrative examples, so how general or reliable the marker is remains unclear from this description alone.
- **Background needed**: - Solar wind: a continuous outflow of charged particles (plasma) from the Sun.
- Compression region: a zone where the solar wind bunches up, raising density, pressure and magnetic field strength.
- Space weather: disturbances in near-Earth space that can affect satellites, power grids and communications.
- Solar Orbiter: an ESA/NASA spacecraft that studies the Sun and the inner heliosphere.
- RPW (Radio and Plasma Waves) instrument: the spacecraft's instrument that measures electric and magnetic waves and plasma.
- SBM1 trigger: a short-burst recording mode of the RPW instrument that fires on certain wave events; the text does not define its details further. · level: research-level

<details><summary>Original abstract</summary>

Discontinuities and irregularities in large-scale solar wind (SW) structures are one of the main sources of disturbances that are transferred from the Sun to the Earth's magnetosphere and cause various space weather phenomena. The paper analyzes the possibility of using SBM1 trigger events of the RPW instrument of the Solar Orbiter space mission as markers of the presence of compression regions and other irregularities in the SW streams. Using examples, it is shown that multiple SBM1 trigger events over an interval of up to four hours show the fine structure of large-scale variations in the SW parameters, and such trigger events can be used as a marker of the spacecraft location in the compression region.

</details>

## Chemical physics

### [A compact physical representation for learning the Kohn-Sham potential](https://arxiv.org/abs/2612.23659)
*Jialin Li, Zechen Tang, Yang Li et al.* · `cond-mat.mtrl-sci` · arXiv:2612.23659v1 · relevance 0.20

- **In one sentence**: The paper proposes a compact, physics-motivated representation of the Kohn-Sham potential, built on the resolution-of-identity method, and integrates it with the DeepH deep-learning framework (as DeepH-RI) to learn electronic structure across a chemically diverse dataset.
- **In plain words**: Computer simulations of materials need to know how electrons are arranged, which is costly to calculate directly. This paper describes a way to write down the key electronic information in a much smaller form, cutting the data size by about a hundredfold, and then teaches a neural network to predict it. The authors report that the predictions stay highly accurate and transfer across many different structures and elements.
- **Why it matters**: Faster, transferable predictions of electronic structure could make AI-driven materials discovery more practical across many chemistries. The text reports state-of-the-art accuracy on a dataset of tens of thousands of structures with more than 20 elements, but the broader impact is not yet shown in the text.
- **Background needed**: - Density functional theory (DFT): the standard quantum-mechanical method for estimating a material's electronic structure from first principles.
- Kohn-Sham potential: the effective energy landscape that electrons feel in DFT calculations.
- Hamiltonian: the matrix that encodes the energies and interactions of electrons; predicting it lets you get many properties without a full calculation.
- Resolution-of-identity (RI): a mathematical approximation that re-expresses electron interactions using a smaller set of basis functions.
- Density functional perturbation theory: extends DFT to small responses of a system, such as atomic vibrations.
- Mean absolute error (MAE): the average size of prediction errors, here in meV (millielectronvolts), a very small energy unit.
- DeepH: a prior deep-learning framework that predicts the DFT Hamiltonian. · level: research-level

<details><summary>Original abstract</summary>

Developing universal materials models is central to AI-driven materials discovery, yet transferable learning of electronic structures across vast chemical and structural spaces remains a major challenge. Here we introduce a compact physical representation of the Kohn-Sham potential based on the resolution-of-identity (RI) method, reducing the data size by two orders of magnitude with negligible loss of accuracy. By integrating this representation with the deep-learning density functional theory Hamiltonian (DeepH) framework, we develop DeepH-RI and demonstrate highly accurate, efficient, and transferable electronic-structure learning for both density functional theory and density functional perturbation theory. Remarkably, DeepH-RI achieves state-of-the-art prediction accuracy on a chemically diverse dataset comprising tens of thousands of structures spanning more than 20 elements, yielding a Hamiltonian mean absolute error of only 0.18 meV. These results highlight the key role of physical representation design in advancing universal materials models.

</details>

### [Kohn-Sham Density Functional Theory on a Grid Is Ordinary Calculus: From Quadrature Weights to Nuclear Forces](https://arxiv.org/abs/2612.24821)
*Shadan Ghassemi Tabrizi* · `physics.chem-ph` · arXiv:2612.24821v1 · relevance 0.18

- **In one sentence**: A tutorial that treats a numerical Kohn-Sham density functional theory program as an ordinary finite-dimensional function, deriving the Kohn-Sham matrix, stationarity conditions, and nuclear gradients from derivatives of the computed energy, including grid-point and weight dependence.
- **In plain words**: This tutorial looks at how standard electronic-structure software actually computes the energy of a molecule or material, using a fixed set of sample points (a grid) in space to approximate an integral. Once the basis functions and grid are fixed, the program's energy is just a function of a finite list of numbers, so the author derives the forces and equations from ordinary calculus on that function. The text also notes that on a coarse grid, leaving out some of the grid-dependent terms can give a gradient closer to the converged answer, even though it is then not the exact derivative of the computed energy.
- **Why it matters**: It gives practitioners a clear way to check their code (compare energy differences on one grid) and to separate errors in the implementation from errors due to the grid, which matters for trusting computed forces. The text does not claim new results beyond this framing, and its relevance to wider practice is for the reader to judge.
- **Background needed**: - Kohn-Sham density functional theory: a standard method for computing the electronic energy of molecules and solids, where the energy depends on an electron density.
- Exchange-correlation energy: the hard-to-compute part of that energy, approximated by a formula evaluated at each point in space.
- Quadrature grid and weights: the program approximates a spatial integral by summing over sample points, each multiplied by a weight.
- Gradient (nuclear force): the derivative of energy with respect to atomic positions; it tells how atoms move.
- Stationarity: a condition where the energy no longer changes to first order under small changes, used to derive the equations.
- Cusp: a sharp kink in a function; the text notes a model can fit data closely while hiding one. · level: research-level

<details><summary>Original abstract</summary>

Kohn-Sham density functional theory is taught in the language of functional calculus, but a program sums the exchange-correlation energy over grid points and builds matrices and nuclear gradients from derivatives of the energy density. This tutorial starts from the program. Once basis set and quadrature rule are fixed, the computed energy is an ordinary function of finitely many numbers. The partial derivative of the local exchange energy with respect to the density at a grid point, divided by the quadrature weight, is the exchange potential. Derivatives of the computed energy give the Kohn-Sham matrix without second derivatives of the density, the Kohn-Sham equations as stationarity conditions, and nuclear gradients that include the moving grid points and changing weights. On a coarse grid, omitting these terms can bring a gradient closer to the converged value, although it is no longer the derivative of the computed energy: differences of energies on one grid test the implementation, refining the grid tests the grid. A small neural network shows how stationarity simplifies parameter derivatives and how a close fit can hide a cusp.

</details>

## Materials science

### [Rethinking the amplified spontaneous emission threshold in semiconductor thin films](https://arxiv.org/abs/2612.24453)
*Georg Merklin, Enzo Jean-Woldemar, Isabelle Hantonne et al.* · `physics.optics` · arXiv:2612.24453v1 · relevance 0.11

- **In one sentence**: The paper argues that experimentally measured amplified spontaneous emission (ASE) thresholds in optically pumped organic, perovskite, and quantum-dot thin films are measurement-dependent pseudo-thresholds, and proposes analytical conversion to an intrinsic waveguide transparency threshold, supported by experiments on organic semiconductors and numerical modeling.
- **In plain words**: Researchers developing light-emitting materials that could one day power electrically driven lasers often judge them by a number called the ASE threshold: how much light you must shine on a film before it starts emitting amplified light. This paper says that number has no strict physical definition and is often inflated by how the experiment is set up. The authors combine measurements on organic semiconductor films with computer simulations, and report that the measured onset can overstate the true value by more than tenfold.
- **Why it matters**: Because many labs use this threshold to compare candidate laser materials, a more reliable definition could change which materials look promising. The text does not show how widely the proposed correction will be adopted, so its practical impact remains to be seen.
- **Background needed**: - Amplified spontaneous emission (ASE): light from a material that gets strongly amplified as it travels along the film, a precursor to lasing.
- Threshold: the minimum pump (excitation) energy needed before this amplified emission appears.
- Pump stripe: the narrow band of excitation light used to illuminate the film; its length and width matter.
- Waveguide loss: light leaking or being absorbed as it travels through a thin film; the 'transparency threshold' is where gain just balances this loss.
- Pseudo-threshold: an apparent threshold that depends on the measurement setup rather than on the material itself.
- Organic semiconductors, perovskites, quantum dots: classes of light-emitting materials being studied for lasers. · level: research-level

<details><summary>Original abstract</summary>

In the race towards electrically driven lasers based on organic semiconductors, hybrid perovskites, or colloidal quantum dots, the Amplified Spontaneous Emission (ASE) threshold is widely used to evaluate the lasing potential and guide material development. However, the lack of a rigorous physical definition limits its reliability as a quantitative figure of merit and may lead to erroneous measurements. Here we combine experiments on organic semiconductors with predictive numerical modeling to establish a framework for defining and determining ASE thresholds in optically pumped thin films excited by a narrow stripe. We show that the experimental ASE onset is a measurement-dependent pseudo-threshold rather than an intrinsic material property and can exceed the true value by more than one order of magnitude. While we identify waveguide transparency as the natural ASE threshold, pseudo-thresholds are governed by the product of stripe length and passive waveguide loss coefficient, while the stripe width only has a minor influence. The pump pulse duration affects transparency in a predictable manner. Finally, we show that measured thresholds can be converted into an intrinsic transparency threshold by simple analytical expressions, enabling ASE thresholds to become a robust metric for benchmarking emerging lasing materials.

</details>

### [Enhancement of exchange interactions and spin-driven polarization at iodine vacancies in monolayer NiI$_2$](https://arxiv.org/abs/2612.24955)
*Ali Ghojavand, Eric Bousquet, Cem Sevik et al.* · `cond-mat.mtrl-sci` · arXiv:2612.24955v1 · relevance 0.09

- **In one sentence**: First-principles and extended spin-Hamiltonian calculations show that iodine vacancies in monolayer NiI2 enhance nearest-neighbour exchange about fifteenfold, switch on Dzyaloshinskii–Moriya interactions, and increase spin-induced polarization at the vacancy and, at the macroscopic scale, with vacancy concentration.
- **In plain words**: This paper looks at a two-dimensional magnetic material, a single layer of nickel and iodine atoms, that can be both magnetic and electrically polarized. The authors study how missing iodine atoms, a common defect, change the way neighbouring magnetic spins interact and how they shift electric charge. Their computer simulations report that these defects make the material's electrical polarization noticeably stronger, and that more defects give a larger overall effect.
- **Why it matters**: Materials whose electric polarization is controlled by magnetism could allow electric switching of magnetic states in very thin devices, which is of interest for low-power electronics. The text suggests defect density as a tuning knob, but the results are purely theoretical as described here, and experimental confirmation is not mentioned.
- **Background needed**: - Multiferroic: a material with two or more coupled order types, here magnetic order and electric polarization.
- Type-II multiferroic: polarization arises from a particular pattern of magnetic spins, so coupling between the two is typically strong but the polarization is usually weak.
- Spin (magnetic moment of an electron) and exchange interaction: the energy term that makes neighbouring spins align or anti-align.
- Dzyaloshinskii–Moriya interaction: a spin coupling that makes spins tilt in a twisted pattern; it is absent in the perfect crystal here.
- Vacancy: a missing atom in the crystal lattice, a common imperfection.
- First-principles calculation: simulation based on quantum mechanics with no fitted experimental inputs.
- Monolayer: a material one atomic layer thick.
- Spin Hamiltonian: a simplified energy model describing how spins interact on a lattice. · level: research-level

<details><summary>Original abstract</summary>

Type-II multiferroics, in which ferroelectricity is driven by spin order, offer intrinsically strong magnetoelectric coupling but suffer from a weak electric polarization. Using monolayer NiI$_2$ as a model system, we show that native iodine vacancies can overcome this limitation. Combining first-principles calculations with an extended spin Hamiltonian, we find that an iodine vacancy pulls Ni $e_g$ states into the band gap, boosting the neighboring exchange fifteenfold and switching on Dzyaloshinskii--Moriya interactions forbidden in the pristine lattice. This local reconstruction triples the spin-induced polarization at the vacancy. Remarkably, this atomic-scale amplification persists at the macroscopic scale, where raising the vacancy concentration from 0.15\% to 1.4\% enhances the net polarization by 44\%, establishing the vacancy density as a control parameter for engineering 2D multiferroics.

</details>

## Soft matter and polymers

### [Symmetry breaking and directed motion of vesicle-based modular microswimmers](https://arxiv.org/abs/2612.24461)
*Niklas Glatthorn, Selcan Karaz, Robin Bebon et al.* · `cond-mat.soft` · arXiv:2612.24461v1 · relevance 0.11

- **In one sentence**: A schematic model shows that a giant unilamellar vesicle (GUV) paired with a passive microparticle can self-propel under an electric field, with propulsion arising from non-reciprocal electrohydrodynamic flows and steric contact.
- **In plain words**: Researchers are building tiny robots out of soft, cell-like bubbles (vesicles) and small particles that stick to them. Earlier experiments reported that, under an electric field, these pieces assemble into swimmers that move on their own. This paper offers a simplified theoretical model to explain why the pairs move in a particular direction.
- **Why it matters**: Autonomous motion of soft, deformable micro-compartments is hard to achieve, so a physical explanation for the observed motion may help in designing cell-like microrobots. The text does not say how far the model's predictions have been checked against experiments, so its reach beyond this schematic setup is uncertain.
- **Background needed**: - Giant unilamellar vesicle (GUV): a micron-scale sphere enclosed by a single fatty membrane, similar in structure to a cell membrane.
- Electrohydrodynamics: fluid flows generated when electric fields act on charges in a liquid near surfaces.
- Non-reciprocal interaction: a force between two objects that is not equal and opposite, so the pair is pushed in a net direction (a basic route to self-propulsion).
- Steric interaction: a repulsion arising simply from objects not overlapping in space.
- Modular microswimmer: a swimmer assembled from separate parts that work together.
- Symmetry breaking: when a system that starts symmetric settles into a state with a preferred direction. · level: research-level

<details><summary>Original abstract</summary>

Giant unilamellar vesicles (GUVs) constitute a promising platform for microrobotic applications, yet achieving autonomous motility of these highly deformable compartments remains challenging. Recent experiments [Adv. Mater. 38, e12036 (2026)] demonstrate that under applied electric fields, GUVs and passive microparticles can self-assemble into self-propelling modular microswimmers. Nevertheless, the physical mechanisms driving this emergent directed motion remain theoretically elusive. Here, we study a schematic model combining planar electrohydrodynamic flows with direct steric interactions to model these GUV--microparticle assemblies. We demonstrate that self-propulsion can emerge through non-reciprocal hydrodynamic forces arising from asymmetric field-induced flows around the composite structure. Our results offer a framework for exploiting non-reciprocal interactions in soft active matter and informing the design of reconfigurable, cell-like microrobots.

</details>

### [Topology-Aware Neural Graph Operator (TANGO): Learning the topology-mechanics map of disordered polymer networks](https://arxiv.org/abs/2612.23253)
*Arman Moussavi, Ahmet Burak Yildirim, Sinan Keten* · `cond-mat.soft` · arXiv:2612.23253v1 · relevance 0.09

- **In one sentence**: TANGO is a graph-based neural operator that takes the undeformed connectivity of an end-linked polymer network, conditioned on strain, and predicts its stress-strain response, with uncertainty estimates, trained on coarse-grained mechanical simulations.
- **In plain words**: Rubber-like polymer materials are made of long molecular chains joined at crosslinks, and how those joints are arranged largely decides how the material stretches and breaks. Simulating every arrangement in detail is slow, so the authors trained a machine-learning model to predict the stretching response directly from a network's starting layout. According to the abstract, the model reproduces stiffness, strain hardening and fracture, evaluates 20,000 layouts far faster than simulation, and can be used to search for layouts that match a target stress curve.
- **Why it matters**: Designing tougher or more tunable polymer networks usually relies on coarse averages or slow simulations, so a fast, structure-based predictor could widen how many candidate designs are checked. The text gives no details on how well inverse-design candidates hold up beyond the simulations used for training, so the practical reach is not yet clear.
- **Background needed**: - Polymer network: many long chains linked together at crosslinks, like a tangled rubber band.
- Topology: which points connect to which, independent of exact geometry.
- Entanglements: chains that pass through one another and act like temporary links.
- Stress-strain curve: how much force a material resists as it is stretched; shows stiffness, hardening and fracture.
- Strain hardening: the material stiffens as it is stretched further.
- Coarse-grained simulation: a simplified molecular model that trades some detail for speed.
- Graph neural network: a machine-learning model that operates on nodes and connections, suited to network structures.
- Neural operator: a model that maps one function (here, a network layout plus strain) to another (the stress response).
- Predictive uncertainty: the model's estimate of how confident it is in each prediction.
- Inverse design: starting from a desired property and searching for a structure that produces it. · level: research-level

<details><summary>Original abstract</summary>

The disordered molecular connectivity of crosslinks and entanglements governs polymer network mechanics, making their topology-to-constitutive-response relationship difficult to model and exploit for design. Molecular simulation can resolve this relationship but remains costly for design-scale exploration. Machine-learning models typically compress network structure into averaged variables or predict individual properties. We introduce TANGO, a topology-aware neural graph operator that learns from coarse-grained end-linked polymer mechanical deformation simulations to map an undeformed topology, conditioned on strain, to its stress response. TANGO captures elasticity, strain hardening, and fracture in a single forward pass with predictive uncertainty. Its learned representation organizes networks by constraint density and connectivity, revealing when structural novelty limits reliability. TANGO evaluates 20,000 topologies at over seven orders of magnitude lower cost than simulation. Most importantly, TANGO enables inverse design from mechanics to molecular structure, identifying networks whose independently simulated responses reproduce target curves.

</details>

## AI for chemistry and materials

### [Local path spectral learning for protein-ligand binding affinity prediction](https://arxiv.org/abs/2612.24693)
*Hongsong Feng, Jian Liu* · `q-bio.BM` · arXiv:2612.24693v1 · relevance 0.33

- **In one sentence**: The paper introduces a persistent local path Laplacian (PLPL) that builds multiscale spectral descriptors from directed molecular graphs of protein-ligand complexes and feeds them to machine learning models for binding affinity prediction, evaluated on six benchmark datasets.
- **In plain words**: The paper addresses how to predict how strongly a small drug-like molecule (a ligand) will bind to a target protein, a key question in early drug design. The authors describe a new mathematical way to turn the structure of the protein-ligand contact into numerical features, computed at several distance cutoffs, and then train standard machine learning models on those features. They report that it performs competitively with or better than existing methods on six public benchmark datasets.
- **Why it matters**: Better computer predictions of binding strength could make it cheaper to screen candidate drugs before lab testing. The text reports benchmark performance only, so its value for real drug discovery is not established here.
- **Background needed**: - Protein-ligand binding affinity: how tightly a small molecule sticks to a protein, usually measured experimentally and used to rank drug candidates.
- Molecular graph: a representation of a molecule or complex as atoms (nodes) joined by bonds or spatial contacts (edges); "directed" means edges have a direction.
- Graph Laplacian and spectral methods: matrices built from a graph whose eigenvalues (characteristic numbers) summarize its shape and connectivity.
- Persistent homology-style multiscale analysis: studying a structure at several distance thresholds to capture features at different scales.
- Benchmark datasets such as PDBbind and CASF-style sets: curated collections of protein-ligand structures with measured affinities, used to compare methods.
- Machine learning regression: training a model to map these numerical descriptors to affinity values. · level: research-level
- Matched keywords: molecular, drug discovery, protein

<details><summary>Original abstract</summary>

Developing informative molecular representations of protein--ligand interactions is essential for accurate binding affinity prediction and remains a challenging problem in structure-based drug discovery. In this work, we develop a mathematical framework, termed the persistent local path Laplacian (PLPL), that constructs local path complexes from directed molecular graphs across multiple distance thresholds, allowing localized and directional structural relationships to be characterized through spectral information. The resulting multiscale descriptors encode structural and chemical characteristics of protein--ligand interactions and are integrated with machine learning algorithms for binding affinity prediction. We systematically evaluate PLPL on six benchmark datasets, including PDBbind-v2007, PDBbind-v2013, PDBbind-v2016, LBA30, LBA60, and CSAR-NRC-HiQ, where it achieves strong predictive performance that is competitive with or superior to existing approaches, demonstrating the effectiveness of local path spectral representations for protein--ligand binding affinity prediction and highlighting their potential for broader applications in structure-based molecular learning.

</details>

### [FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces](https://arxiv.org/abs/2612.23832)
*Taiping Hu, Runze Liu, Li Fu et al.* · `cond-mat.mtrl-sci` · arXiv:2612.23832v1 · relevance 0.26

- **In one sentence**: FACTO-ACKS2 couples a local equivariant machine-learning potential with a self-consistent, charge-density-informed electrostatic module (core-valence ACKS2) to simulate reactive lithium-ion battery electrode-electrolyte interfaces, trained on over 124,000 interfacial configurations.
- **In plain words**: Batteries work through charged atoms moving across the boundary between an electrode and a liquid electrolyte, and computer simulations of that boundary have been hard to make both accurate and fast. This paper presents a machine-learning model that tracks how electric charge is shared among atoms, trained on a large set of simulated interface structures. The authors report that it stays accurate across the chemical setups they tested, including longer simulations, larger systems, and some solvent and additive molecules it never saw during training.
- **Why it matters**: Better simulations of the battery interface could help researchers understand how the protective layer that forms on electrodes is built, which affects battery life and safety. The text supports these claims only for the authors' own tests; independent validation and experimental comparison are not described here, so the practical impact is still uncertain.
- **Background needed**: - Machine-learning interatomic potential (MLIP): a trained model that predicts the forces between atoms much faster than quantum calculations, while aiming to match them closely.
- Solid-electrolyte interphase (SEI): a thin layer that forms where a battery electrode meets the electrolyte; its chemistry strongly affects battery performance.
- Electrolyte solvents and additives: liquids and small molecules mixed into the electrolyte that help shape the SEI.
- Charge density: how electrons are spread through space around atoms; the model is trained partly on this quantity, not only on energies and forces.
- Charge equilibration: a process where charges on atoms adjust together until the system is electrically balanced, which the paper's electrostatic module performs self-consistently.
- Density functional theory (DFT): the standard quantum-mechanical method used to generate the reference training data. · level: research-level
- Matched keywords: interatomic potential

<details><summary>Original abstract</summary>

Machine learning interatomic potentials (MLIPs) have substantially advanced atomistic simulations of bulk materials, yet their application to lithium-ion battery solid-electrolyte interfaces (SEIs) remains challenging. Electrochemical reactions involve charge transfer, interfacial polarization, and variable ionic charge states, thus demanding an explicitly long-range electrostatic interaction formulation, whereas existing electrostatic MLIPs rely either on arbitrary partial-charge partitioning or on latent charges without self-consistent charge equilibration. Here we introduce FACTO-ACKS2, a charge-density-informed framework that couples a local equivariant FACTO model with our proposed core-valence Atom-Condensed Kohn-Sham DFT Approximated to Second Order (ACKS2) nonlocal self-consistent electrostatic module. The framework is trained end-to-end against smeared reciprocal-space charge densities together with total energies and atomic forces, without requiring partition-derived atomic charge labels. We further construct a dataset containing more than 124 thousand interfacial configurations for metallic Li, lithiated graphite, and lithiated silicon anodes, paired with electrolyte formulations covering 3 common lithium salts, 20 primary electrolyte solvents, and 20 additives. Extensive evaluations demonstrate that FACTO-ACKS2 not only achieves high accuracy within explored formulation spaces, but also generalizes robustly across long-timescale reactive trajectories, large-size interfacial systems, and even solvent and additive molecules unseen in our training set. Overall, by integrating reciprocal-space charge density, energy, and force supervision, FACTO-ACKS2 enables predictive, first-principles-accurate simulations of complex electrochemical interfaces while maintaining explicit electronic fidelity.

</details>

## Biochemistry

### [Chain Length-Dependent Atypical Kinetics in the CYP4F-Catalyzed ω-Oxidation of Benzalkonium Chlorides](https://www.biorxiv.org/content/10.64898/2026.12.12.773620v1)
*Zhu, L.; Seguin, R. P.; Lang, D. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.12.773620 v1 · relevance 0.07

- **In one sentence**: In vitro study of how human liver enzymes CYP4F2 and CYP4F11 oxidize C12, C14 and C16 benzalkonium chlorides, showing atypical high-concentration rate drops that human serum albumin relieves and that appear to arise from non-competitive inhibition of CYP1A2 and CYP3A4.
- **In plain words**: Benzalkonium chlorides are common disinfectant chemicals that people are routinely exposed to, and the body clears them using liver enzymes. This study tested how fast two specific liver enzymes break down three versions of these chemicals with different chain lengths, using liver tissue samples and purified enzymes. The researchers found that at high concentrations the breakdown slowed in an unusual way, and that adding human serum albumin, a blood protein, made the process behave more normally.
- **Why it matters**: Knowing how the body clears these widely used antimicrobials matters for estimating human exposure and drug-chemical interactions. The text suggests that ignoring blood proteins like albumin could make lab-based clearance predictions inaccurate, though the broader implications are not established by this study alone.
- **Background needed**: - Benzalkonium chlorides (BACs): quaternary ammonium disinfectants found in cleaning products, personal care items and similar goods, with an alkyl chain of 12 to 16 carbons here.
- Cytochrome P450 (CYP) enzymes: liver proteins that chemically modify foreign compounds, often adding oxygen so they can be cleared; omega (ω) oxidation means oxidation at the end of a carbon chain.
- CYP4F2 and CYP4F11: specific CYP enzymes in the CYP4F family studied here, tested as purified recombinant proteins.
- Human liver microsomes (HLM): prepared fragments of liver cells containing these enzymes, used as a lab model of liver metabolism.
- Michaelis-Menten kinetics: the standard model where reaction rate rises with substrate concentration and levels off; substrate inhibition is when the rate falls again at high concentration.
- Non-competitive inhibition: an inhibitor slows an enzyme by binding somewhere other than its active site.
- Human serum albumin (HSA): the most abundant blood protein, which can bind drugs and chemicals and change their free concentration.
- Intrinsic clearance: a measure of how efficiently an enzyme removes a compound, in lab conditions. · level: research-level

<details><summary>Original abstract</summary>

Benzalkonium chlorides (BACs) are widely used antimicrobials with everyday human exposure. While it is established that BACs are cleared by cytochrome P450 (CYP)-mediated {omega}-/({omega}-1)-hydroxylation, the kinetics of their metabolism by CYPs remain poorly characterized. This study investigated the metabolism of C12, C14, and C16 alkyl chain-length BACs utilizing human liver microsomes (HLM) and recombinant CYP (rCYP) enzymes rCYP4F2 and rCYP4F11, in the presence and absence of human serum albumin (HSA). We demonstrate that BACs exhibit decreased reaction velocity at high substrate concentrations in both HLM and rCYP systems that mimic atypical substrate inhibition kinetics yet appear kinetically distinct. Interestingly, adding HSA to the incubations mitigated this inhibition and restored classical Michaelis-Menten kinetics. We found that rCYP4F11 is the higher-efficiency enzyme for metabolizing shorter-chain BACs, whereas rCYP4F2 plays a more important role in metabolizing longer-chain BACs. While rCYP4F11 exhibited higher in vitro intrinsic clearance for all three BACs, physiological protein abundance suggests that CYP4F2 and CYP4F11 isoforms cooperatively metabolize the longer-chain substrates (C14, C16). Finally, we explored the mechanism by which BACs produce kinetic plots that resemble, yet are distinct from, substrate inhibition kinetics. We demonstrate that BACs inhibit non-BAC-metabolizing CYP1A2 and 3A4 through a non-competitive mechanism. Such non-competitive inhibition could explain apparent substrate inhibition kinetics and may reflect a broader ability of BACs to interfere with CYP catalysis, although the mechanism remains to be elucidated. Together, these findings reveal a complex, non-classical inhibitory mechanism and highlight the importance of physiological protein in predicting BAC clearance.

</details>

### [Structural basis of R-loop mediated cGAS-STING immune surveillance](https://www.biorxiv.org/content/10.64898/2026.12.12.773604v1)
*Liu, X.; Joseph, J.-A.; Furney, A. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.12.773604 v1 · relevance 0.07

- **In one sentence**: Structural study of how the innate immune sensor cGAS recognizes DNA-RNA hybrids (R-loop products) through four binding sites, and how this differs from its recognition of double-stranded DNA.
- **In plain words**: The immune system watches for stray genetic material, and cGAS is a sensor that triggers an alarm when it finds DNA where it should not be. This paper looks at a specific trigger: hybrid molecules made of one DNA strand and one RNA strand, which can build up when the cell's DNA and RNA copying goes wrong. The authors determined the three-dimensional structure of cGAS bound to such a hybrid and found that it grips the hybrid at four sites, some shared with DNA binding and some distinct.
- **Why it matters**: Some cancer-linked mutations weaken cGAS's response to these hybrids, and the authors report that targeted changes can switch off hybrid sensing while leaving DNA sensing intact. This may matter for understanding immune responses in cancer and inflammatory disease, but the abstract alone does not establish clinical relevance.
- **Background needed**: - cGAS (cyclic GMP-AMP synthase) is an innate immune sensor that detects abnormal DNA in the cell's cytoplasm.
- Once activated, cGAS makes a signaling molecule that switches on STING, which drives inflammatory and antiviral responses.
- R-loops are three-stranded structures in which RNA pairs with DNA; their dysregulation can produce DNA-RNA hybrids that act as immune triggers.
- A-form and B-form are the two common helical shapes of nucleic acid duplexes; RNA-containing hybrids usually adopt the A-form, while ordinary DNA is B-form.
- Structural biology (for example, X-ray or cryo-EM) determines atomic-level 3D shapes of proteins bound to molecules. · level: research-level

<details><summary>Original abstract</summary>

The cGAS-STING-dependent immune response is activated by dsDNA or DNA-RNA hybrids, with the latter produced by R-loop dysregulation. To understand how heteroduplexes stimulate cGAS, we determined its structure bound to a DNA-RNA hybrid revealing that four distinct sites on cGAS engage hybrids for activation. Three of these sites overlap with the dsDNA-binding interface but are non-identical, with residues contacting either dsDNA or heteroduplexes or both. The fourth site is uniquely required for DNA-RNA hybrid sensing with tumor-associated mutations reducing cGAS stimulation, thus increased multivalent interactions expands cGAS specificity. cGAS binds the heteroduplex in the A-form geometry with a distinct trajectory relative to B-form dsDNA to avoid steric exclusion. DNA-RNA hybrid recognition induces conformational changes in cGAS enzymatic core distinct from those triggered by dsDNA binding, driving different stimulatory inputs. Structure-guided substitutions selectively abolished cGAS activation by DNA-RNA hybrids in vitro and in cellulo. Such separation between cGAS dual functionality highlights a strategy broadly applicable to promiscuous nucleic acid binders.

</details>

## Pharmacology and drug discovery

### [Intratumoral microdialysis sampling of abemaciclib in young adults with high-grade glioma](https://www.biorxiv.org/content/10.64898/2026.12.12.773561v1)
*Fagan, M.; Derise, J.; Heiss, J. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.12.773561 v1 · relevance 0.04

- **In one sentence**: A small first-in-patient study measuring intratumoral abemaciclib concentrations, using brain microdialysis, in four young adults with high-grade gliomas, including diffuse midline glioma.
- **In plain words**: Brain tumors are hard to treat partly because many drugs struggle to reach them. This paper looked at whether abemaciclib, a cancer drug already approved for breast cancer, gets into gliomas in young patients, by taking samples from inside the tumor through a tiny probe. Four patients were studied, and drug levels in the tumor were measured against levels in the blood.
- **Why it matters**: The text reports that the procedure was safe and feasible in these four patients and that the drug reached both cortical and midline tumor regions, which bears on whether this drug could be used for hard-to-treat midline gliomas. With only four patients and no comparison group, the findings are preliminary and do not show whether the drug helps patients.
- **Background needed**: - Gliomas are tumors arising from supportive brain cells; diffuse midline gliomas sit near the center of the brain and have poor outcomes.
- Abemaciclib is an approved cyclin-dependent kinase 4/6 inhibitor, a drug that slows cell division.
- Microdialysis: a thin probe placed in tissue that collects small molecules from the fluid around cells, letting researchers measure free drug in the tumor.
- Kp,uu: the ratio of unbound drug in brain (or tumor) to unbound drug in blood; a value near 1 suggests the drug crosses easily.
- nM (nanomolar): a unit of drug concentration; AUC: total drug exposure over time.
- LC-MS/MS: a laboratory method for identifying and measuring drug amounts precisely.
- Temozolomide: a standard chemotherapy pill used for gliomas. · level: research-level

<details><summary>Original abstract</summary>

Background. Abemaciclib is an FDA-approved cyclin-dependent kinase 4/6 inhibitor that impairs tumor growth, including malignant gliomas. The aim of this study was to evaluate tumor abemaciclib concentrations in adult-type diffuse gliomas and pediatric-type diffuse high-grade gliomas and link these findings to opportunities of future use. Methods. Patients with progressive gliomas, including diffuse midline glioma (DMGs) were deemed eligible for participation. After 4.5 days of abemaciclib, patients underwent surgical resection or biopsy then microdialysis catheter placement. Abemaciclib levels in plasma, brain tissue and dialysate were measured by LC-MS/MS. Findings of intratumoral abemaciclib concentrations >10 nM warranted abemaciclib (daily) restart with temozolomide (daily x 5 days) in 28-day cycles. Results. Between October 2022 and January 2026, four patients, mean age 27 years (range 22-35), were enrolled in the study; including two with disease involving the midline. Grade 3 lymphopenia and anemia were noted. No patients experienced drug or surgery attributed > grade 3 adverse events. The brain tissue total and unbound concentrations ranged between 286.0-3387.8 and 10.6-38.3 nM, respectively; with a unbound drug brain-to-plasma partition ratio (Kp,uu) range of 1.17-4.96. We also found that brain dialysate AUCs ranged from 347.29-866.0 hr*nM, resulting in Kp,uu ranges of 0.25-1.61. Three participants met criteria for maintenance abemaciclib/temozolomide. The average duration of maintenance therapy was 5 cycles (range 3-7 cycles). Conclusion. Intratumoral microdialysis sampling of gliomas was safe and feasible. Abemaciclib penetrated both cortical and midline regions. Future diffuse midline glioma studies would benefit from intratumoral pharmacology sampling, to better understand treatment disease response.

</details>

## Computational and systems biology

### [Evidential Graph Neural Networks for Explainable and Uncertainty-Aware Thermostability Prediction](https://www.biorxiv.org/content/10.64898/2026.12.09.771351v1)
*Sjoeberg, D.; Koenekoop, L.; Aqvist, J. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.09.771351 v1 · relevance 0.09

- **In one sentence**: GUESSER is an evidential graph neural network that predicts how single and double mutations change protein thermostability, reports per-prediction uncertainty, and attributes predictions to local physicochemical and energetic descriptors.
- **In plain words**: The paper is about predicting whether a change to a protein's building blocks makes the protein more or less stable under heat, a question that matters when engineering enzymes or interpreting disease-linked variants. The authors built a model that not only gives a predicted stability change but also states how confident it is, and that points to the physical interactions behind its estimate. The text reports that the model comes close to some stronger pretrained predictors for single changes and performs well on double changes, and that its confidence scores help flag unreliable predictions.
- **Why it matters**: Predictors that say when they are unsure, and show which physical factors drive their answers, are more useful to protein engineers than accuracy alone. The work may matter for choosing which designed variants to test in the lab, though the text does not show this in practice.
- **Background needed**: - Protein stability: how well a folded protein keeps its shape under heat or stress; mutations can raise or lower it.
- Single and double mutants: proteins with one or two amino acids swapped.
- Graph neural network: a model that treats a protein's structure as a network of connected residues.
- Evidential learning: a method where the model outputs a confidence measure along with its prediction, rather than a single number.
- Epistasis: when the effect of one mutation depends on another nearby mutation.
- Burial and cavities: whether an amino acid is buried inside the protein core, and whether swapping it leaves an empty gap.
- Attribution: methods that estimate how much each input feature contributed to a prediction.
- MegaScale: a large public dataset of measured stability changes used as a benchmark. · level: research-level

<details><summary>Original abstract</summary>

Predicting how mutations change protein stability is central to protein engineering and variant interpretation. Recent deep-learning predictors achieve high accuracy using pretrained embeddings, yet most neither quantify confidence nor explain which physical interactions drive predictions. We present GUESSER, an evidential graph neural network predicting stability changes and uncertainty for single and double mutations from explicit physicochemical and energetic descriptors of local protein structure. Across benchmarks, GUESSER approaches pretrained single-mutant predictors while matching double-mutant accuracy on MegaScale and capturing close-contact epistasis. For single mutations, uncertainty ranks errors, cuts false positives when selecting neutral or stabilizing variants, and maps error-prone positions onto 3D structure; across single and double mutations, protein-averaged uncertainty flags poorly ranked targets. Attributing both predictions and uncertainty reveals burial-dependent rules for hydrophobicity, cavity formation, and charge burial, with lower confidence where these rules are less decisive. Predictive confidence and physical attribution make stability predictions and their limits interpretable.

</details>

### [Interpretable determinants of protein thermostability in protein design and foundation models](https://www.biorxiv.org/content/10.64898/2026.12.11.773404v1)
*Hameedi, M. A.; Martinez, Z. A.; Schaus, L. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.11.773404 v1 · relevance 0.08

- **In one sentence**: Sparse autoencoders trained on latent representations from protein design and foundation models recover established thermostability determinants, and a dictionary built from them rivals supervised models at flagging stabilizing residues.
- **In plain words**: Proteins are molecular machines that must hold their shape at high temperatures, and AI models built for protein design have learned some of the rules behind that. This paper asks whether those learned internal representations can be unpacked into readable features that match known reasons proteins stay stable when hot. The authors report that such features can be recovered and that, for finding stabilizing residues (the individual amino acid positions that help), they perform competitively with supervised learning models.
- **Why it matters**: Being able to read what a model has learned about protein stability could make protein design easier to check and guide. The text does not show how far the method generalises beyond the tasks reported, so its practical value is still unclear.
- **Background needed**: - Thermostability: a protein's ability to keep its folded shape at high temperature.
- Thermophilic adaptation: changes in protein sequence seen in organisms living in hot environments.
- Foundation model: a large AI model trained on many protein sequences or structures, whose internal numerical representations can be reused for other tasks.
- Latent representation: the hidden numerical description a model builds internally for each protein.
- Sparse autoencoder: a tool that splits a messy internal representation into a small set of mostly single-concept features, which can then be inspected.
- Dictionary: the set of learned features used as a reference for scoring residues.
- Supervised learning model: a model trained on labelled examples, used here as the benchmark. · level: research-level

<details><summary>Original abstract</summary>

Protein thermostability is determined by favourable and unfavourable structural and sequence interactions. Protein machine-learning models have demonstrably learned these thermostabilizing interactions, as they can generate stable proteins. Such interactions may be superimposed with other, unrelated protein concepts within the latent representations of these models and are hard to directly interpret. In this work, we show that protein design and foundation model latent representations are predictive of thermophilic adaptation. Sparse Autoencoders trained on these latent representations discover interpretable, established thermostability determinants. A dictionary assembled from these thermostability determinants is competitive with state-of-the-art supervised learning models at identifying stabilizing residues within protein structures and sequences. This represents a novel method for identifying known thermostability determinants within proteins.

</details>

## Neuroscience

### [Substantia nigra dopamine reshapes inhibition in the amygdala to allow fear extinction plasticity and learning](https://www.biorxiv.org/content/10.64898/2026.12.14.773828v1)
*Patel, S. D.; Rafiei, N.; Wang, R. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.14.773828 v1 · relevance 0.09

- **In one sentence**: In rats, dopamine from the substantia nigra acts through D1 receptors to reduce GABAergic inhibition in the ITCav intercalated cell cluster, which the authors propose permits potentiation of basolateral amygdala-ITCav synapses during fear extinction.
- **In plain words**: Fear extinction is the process by which an animal learns that a once-threatening cue no longer predicts harm, so the fear fades. This study traces a pathway from a midbrain region (the substantia nigra) to a small group of inhibitory cells in the amygdala, and finds that dopamine released there loosens the brakes on nearby circuits. When the researchers blocked this input during the moments when expected shocks were withheld, the rats' extinction learning and later recall were impaired.</plain>
<parameter name="why">It links a specific dopamine input to the synaptic changes thought to underlie fear extinction, a central model for exposure-based therapies for anxiety disorders. The text also suggests a possible explanation for why MDMA enhances extinction, but that link is only a suggestion in the abstract and is not tested beyond measuring dopamine signals.</why>
<parameter name="background">- Fear extinction: learning to stop responding to a cue after it is repeatedly presented without the shock it once predicted; used as a model for exposure therapy.
- Amygdala: brain region central to fear learning; the basolateral amygdala (BLA) sends excitatory input to the ITCav, a cluster of inhibitory cells.
- GABAergic inhibition: signalling by GABA, the brain's main calming (inhibitory) chemical messenger.
- Dopamine and D1 receptors: dopamine is a signalling chemical; D1 receptors are one of its receptor types.
- Synaptic potentiation: a lasting strengthening of connections between neurons, a proposed basis of memory.
- Substantia nigra: a midbrain area that releases dopamine.
- Optogenetics: using light to switch specific neurons or pathways on or off in experimental animals.
- Abstract only: the summary does not give effect sizes, sample sizes or statistics, so details of the results cannot be judged from this text.</why>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Fear extinction updates threat memories, but how dopamine enables this process remains unclear. Here we identify a substantia nigra-amygdala pathway that supports extinction learning in rats. Combining synaptic physiology, pharmacology, optogenetics and dopamine imaging, we show that endogenous dopamine acts through D1 receptors to reshape the local environment synaptic environment. Dopamine reduces the amplitude and duration of local GABAergic inhibition in the anteroventral intercalated cell cluster (ITCav), without directly hyperpolarizing neurons, potentially creating a permissive environment for synaptic strengthening. Inhibiting nigral terminals during shock omission prevented extinction-associated potentiation of basolateral amygdala-ITCav synapses and impaired extinction learning and subsequent recall. MDMA increased the magnitude and duration of nigral dopamine signals in the ITCav, suggesting a potential substrate for its extinction-enhancing effects. These findings establish nigral input as a regulator of extinction-related amygdala plasticity and support a model in which dopamine-mediated disinhibition enables the updating of threat memories.

</details>

### [Cognitive engagement and psychological well-being predict cognitive functioning across the lifespan: quantifying shared variance with multimodal MRI and age](https://www.biorxiv.org/content/10.64898/2026.12.10.773086v1)
*Konopkina, K.; Pat, N.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.10.773086 v1 · relevance 0.07

- **In one sentence**: In 444 adults aged 21–96 from the Dallas Lifespan Brain Study, combined engagement and well-being measures predicted cognition (r = .50), mostly through stable between-person differences, and multimodal MRI captured most of that predicted variance, largely shared with age.
- **In plain words**: Researchers asked whether how mentally active and how psychologically well people are predicts how well their thinking works across adulthood. Using repeated measurements from 444 adults aged 21 to 96, they found that these lifestyle and well-being measures predicted thinking ability moderately well, with cognitive engagement mattering more than well-being alone. Most of that link reflected differences between people that stayed fairly stable, rather than changes within the same person over time.
- **Why it matters**: It helps separate how much mental activity and well-being matter from what brain imaging captures, which bears on how people think about maintaining cognitive health. The text does not show whether these measures cause better cognition, and most of the overlap with brain scans was shared with age, so the findings are correlational.
- **Background needed**: - Cognitive engagement: how often a person takes part in mentally demanding activities, such as learning or problem-solving.
- Psychological well-being: a person's sense of purpose, personal growth and life satisfaction.
- Correlation (r): a measure of how closely two things move together, from 0 (none) to 1 (perfect); r = .50 is moderate.
- Between-person vs within-person: whether differences reflect how people differ from each other, or how one person changes over time.
- Multimodal MRI: brain scans combining several imaging types to measure brain structure and function.
- Commonality analysis: a statistical method that splits explained variance into parts unique to each predictor and parts shared among them.
- Longitudinal data: measurements of the same people repeated over time. · level: research-level

<details><summary>Original abstract</summary>

Maintaining cognitive health across adulthood has been linked to cognitive engagement and psychological well-being, yet their relative and combined contributions remain unclear. Using longitudinal data from 444 adults aged 21-96 years in the Dallas Lifespan Brain Study, we examined how well these measures predicted cognitive functioning, whether associations reflected between-person or within-person differences, and how much associated cognitive variance overlapped with multimodal MRI prediction. Combined measures predicted cognition moderately well (r = .50), explaining approximately 21% of cognitive variance. Cognitive engagement was a stronger predictor than psychological well-being alone (r = .48 vs .32), with perceived busyness, need for cognition, personal growth, and novel information-processing activities showing the strongest individual associations with cognition. Prediction primarily reflected stable differences between individuals (27.8%) rather than within-person change (3.6%). Commonality analyses showed that multimodal MRI captured 87.8% of the cognitive variance associated with the combined prediction, most of which was shared with age.

</details>

## Genetics and genomics

### [Transposable elements alter the variability rather than the mean of adjacent gene expression in Drosophila](https://www.biorxiv.org/content/10.64898/2026.12.11.773359v1)
*Guo, R.; Shukla, H. G.; Lee, G. Y.* · `genomics` · bioRxiv doi:10.64898/2026.12.11.773359 v1 · relevance 0.10

- **In one sentence**: Using single-nucleus transcriptomes from Drosophila adult tissues, the authors report that genes near transposable elements show higher cell-to-cell expression noise without lower mean expression, and that this effect is stronger for RNA-based and evolutionarily young TEs.
- **In plain words**: Mobile DNA sequences called transposable elements can copy or move around genomes, so cells silence them with chemical tags that sit on the DNA and can spread into neighboring genes. The question is where the cost of this spreading falls, since earlier studies found that nearby genes are often not lower on average. This study looked at fruit fly cells and found that genes near these elements varied more from cell to cell, even though their average activity was not reduced.
- **Why it matters**: It offers a possible explanation for how TE-linked silencing could harm fitness without a visible drop in average gene activity, pointing to variability as a possible target of natural selection. The text is based on one organism and on correlations in existing data, so the causal link to the epigenetic spreading is a hypothesis supported by patterns rather than shown directly.
- **Background needed**: - Transposable elements (TEs): DNA sequences that can copy or move within a genome; often called "jumping genes" or genomic parasites.
- Epigenetic silencing: switching genes or elements off through chemical marks on DNA or its packaging proteins, without changing the DNA sequence.
- Repressive marks spreading: silencing marks can extend from a TE into nearby DNA and affect nearby genes.
- Gene expression: how actively a gene is turned into RNA; the mean is the average level, and noise is how much it varies between individual cells.
- Single-nucleus transcriptomics: measuring RNA in individual cell nuclei, which allows comparing variation across cells.
- Fly Cell Atlas: a public reference dataset of cell-level gene activity in fruit fly tissues.
- Fitness and selection: how well an organism survives and reproduces, and how natural selection favors or removes traits. · level: research-level

<details><summary>Original abstract</summary>

Transposable elements (TEs) are widespread genomic parasites whose activity is commonly suppressed by host-directed enrichment of repressive epigenetic marks. While this epigenetic silencing prevents TE replication, repressive marks at silenced TEs frequently spread into adjacent sequences, impairing host fitness across diverse organisms. Intriguingly, studies have found no consistent reduction in the expression level of genes near silenced TEs, raising the question of where the fitness cost of this inadvertent spreading of repressive marks originates. Because the spreading of the same repressive marks from constitutive heterochromatin is known to be stochastic and differs between cells, we hypothesized that this TE-mediated effect instead increases cell-to-cell variability in the expression (expression noise) of adjacent genes, thereby impairing host fitness. Using single-nucleus transcriptomic data from Drosophila adult tissues in the Fly Cell Atlas, we compared the expression mean and noise of genes near and far from TEs. Consistent with bulk-transcriptomic studies, TEs were not associated with reduced mean expression. In contrast, genes near TEs consistently showed higher expression noise across tissues and cell types. This effect was stronger for RNA-based TEs known to induce more extensive spreading of repressive marks, suggesting an epigenetic origin. Moreover, evolutionarily young TEs were associated with larger increases in the expression noise of neighboring genes, indicating selection against TE-mediated increases in expression noise. Together, our findings suggest that TE-associated epigenetic effects may destabilize nearby gene expression without reducing its mean, highlighting increased expression noise as an underappreciated consequence of TE insertions and a potential target of selection.

</details>

### [Decoding B-Cell Malignancy Susceptibility Through Integrative 3D Epigenomics](https://www.biorxiv.org/content/10.64898/2026.12.12.773537v1)
*Lopez-Marti, P.; Robert-Finestra, T.; Medvedeva, G. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.12.773537 v1 · relevance 0.10

- **In one sentence**: This paper integrates a 3D gene-regulatory map of human B-cell differentiation with GWAS of seven B-cell malignancies, using a new fine-mapping and gene-prioritization framework (epiCOGS) to nominate causal noncoding variants and target genes.
- **In plain words**: Inherited risk for blood cancers that start in B cells, a type of immune cell, mostly sits in the non-coding parts of the genome, the stretches that switch genes on and off rather than code for proteins. The authors combined a map of how B cells develop with large genetic studies of seven such cancers to find which variants likely matter and which genes they affect. They report that their method flagged about 1.4 times more high-confidence candidate variants than standard analysis, and it pointed to 840 protein-coding genes, 89 of them druggable.
- **Why it matters**: Most risk variants for these cancers have no clear target gene, so linking them to genes is a key step toward understanding disease and possible drug targets. The paper also notes that the nearest gene is often not the true target (average distance about 187 kb), and that different cancers may converge on shared genes; the text does not show how far these candidate genes will translate into clinical use.
- **Background needed**: - GWAS (genome-wide association study): scans many people's genomes to find variants linked to a disease.
- Fine-mapping: narrowing a linked region down to the most likely causal variant(s).
- Noncoding variant: a genetic change outside protein-coding genes, often affecting regulation.
- Enhancer: a DNA region that boosts expression of a nearby or distant gene.
- 3D epigenomics: maps of how DNA folds in the nucleus to bring enhancers into contact with genes.
- B-cell malignancy: cancers of B lymphocytes, such as leukemias and lymphomas.
- Druggable gene: a gene whose protein product could plausibly be targeted by a drug.
- Credible set: a group of variants that together likely contain the causal one. · level: research-level

<details><summary>Original abstract</summary>

Inherited risk for B-cell malignancies (BCM) maps largely to noncoding regions, yet causal variants, target genes and developmental contexts remain poorly understood. Here, we integrated a gene-regulatory roadmap of human B-cell differentiation with genome-wide association studies of seven BCM using epiCOGS, a framework we developed for functional fine-mapping and gene prioritization. Compared with standard fine-mapping, our approach identified 1.4-fold more high-confidence candidate variants, refined credible sets, and prioritized novel variants that were subsequently functionally validated. Candidate causal variants were highly enriched in active enhancers at the normal cellular counterparts, but also showed unexpected enrichment at earlier B-cell differentiation stages. We prioritized 840 protein-coding genes, including 89 druggable ones, with a mean variant-to-gene distance of 187 kb, revealing challenges of proximity-based assignment. Across BCM, independent candidate causal variants and regulatory mechanisms converged on shared target genes, uncovering cross-disease convergence beyond variant-level pleiotropy. Finally, intronic variants at the ERG locus implicated ETS2, PSMG1, and HMGN1 as new candidate pediatric B-ALL susceptibility genes. Together, these findings illuminate the complex genetic architecture underlying BCM susceptibility and provide a foundation for its clinical translation.

</details>

## Cell and molecular biology

### [Pre-clinical model of bone marrow mesenchymal stem cell-mediated niche defense against platinum toxicity of hematopoietic progenitors](https://www.biorxiv.org/content/10.64898/2026.12.10.770433v1)
*Pathak, L.; Dutta, P. J.; Pal, B. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.10.770433 v1 · relevance 0.16

- **In one sentence**: A two-compartment, low-oxygen human bone marrow culture model tests whether mesenchymal stem cells protect hematopoietic progenitors from cisplatin, and reports transient ASC-associated changes including extracellular squalene.
- **In plain words**: Chemotherapy drugs such as cisplatin can damage the bone marrow, where blood cells are made. This paper describes a laboratory setup in which supportive bone marrow stromal cells and blood-forming stem cells are kept in separate but connected compartments, then exposed to cisplatin. The authors report that the supportive cells, after exposure, showed a temporary rise in a molecule called squalene along with other protective signals.
- **Why it matters**: Understanding how the bone marrow niche shields stem cells from chemotherapy could inform ways to speed blood recovery after treatment. The text presents this as a platform and a candidate association, not a proven protective mechanism, so its clinical relevance remains unestablished.
- **Background needed**: - Hematopoietic stem cells: the blood-forming cells in bone marrow that produce all blood cell types.
- Mesenchymal stem cells (MSCs): supportive cells in marrow that help maintain the stem cell environment, called the "niche."
- Cisplatin: a platinum-based chemotherapy drug that can injure marrow cells.
- Hypoxic culture: growing cells at low oxygen (here 1%), closer to conditions inside marrow.
- Squalene: a fat-like molecule the cells release; here it is studied as a possible protective factor.
- Senescence and apoptosis: cell aging and programmed cell death, respectively, used here as markers of damage.
- Spheroids: small three-dimensional clumps of cultured cells. · level: research-level

<details><summary>Original abstract</summary>

Platinum-induced bone marrow injury provides an experimental setting for investigating stem cell niche defense and squalene-mediated cytoprotection. We previously characterized a serum-free, hypoxic human bone marrow culture platform and a two-compartment, non-contact stem cell niche defense assay to examine mesenchymal stem cell (MSC)-supported hematopoietic stem cell (HSC) recovery following cisplatin exposure. Here, a two-phase suspension culture system was maintained under 1% O2 and adapted to a two-compartment configuration separating MSC spheroids from HSCs. Both compartments underwent 4 M cisplatin exposure for 72 h, followed by washout and assessment of hematopoietic recovery. In parallel adherent cultures, human BM-MSC viability exceeded 92% after the same exposure. CD271+/ABCG2+/CD45- cells recovered from co-culture spheroids exhibited transient expansion, increased altruistic stem cell (ASC)-associated gene expression, and elevated extracellular squalene, glutathione, and selected cytokines and growth factors relative to untreated controls. ASC-associated molecular and secretory changes persisted through day 14. By days 19-21, floating cells showed increased apoptosis-associated caspase-3 activity and p53-pathway-associated gene expression, whereas adherent survivors exhibited reduced BrdU incorporation and increased senescence-associated {beta}-galactosidase activity. These findings characterize a platform for studying MSC-mediated niche defense following cisplatin injury and identify extracellular squalene as a component of a transient ASC-associated response accompanying hematopoietic support.

</details>

### [A combinatorial code for Cajal-Retzius cell specification in human cerebral organoids](https://www.biorxiv.org/content/10.64898/2026.12.13.773689v1)
*Ramis-Bravo, E.; Salmon, I.; Sgualdino, F. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.13.773689 v1 · relevance 0.14

- **In one sentence**: Using immunostaining and single-cell RNA sequencing, the authors characterize Cajal-Retzius (CR) cells in human cerebral organoids, identify a previously unreported progenitor state and three subpopulations marked by TP73, MEIS2, PBX3 and NFIX, and compare these cells with human fetal brain and organoid atlases.
- **In plain words**: The brain develops from early cells that build its layered outer structure, and one early cell type, Cajal-Retzius cells, helps organize that layering. This paper grows miniature brain-like tissue (organoids) from human stem cells and studies these cells, which have been hard to identify clearly in human data. The authors report several sub-groups of these cells, distinguished by specific gene markers, and find that similar cells and sub-groups appear in human fetal brain data and in other organoid datasets.
- **Why it matters**: Cajal-Retzius cells are often mislabeled in reference datasets, so a clearer human-specific map could make studies of cortical development more reliable. The text reports that organoids reproduce these cells' markers, diversity and gene activity patterns, which suggests organoids could be a usable model, though the text does not show functional tests of their role.
- **Background needed**: - Cerebral organoids: small 3D tissue cultures grown from stem cells that partly mimic early human brain development.
- Cajal-Retzius (CR) cells: among the first neurons born in the developing cortex (the brain's outer layer); they help guide how other neurons settle into layers.
- Single-cell RNA sequencing (scRNAseq): a method that measures which genes are active in each individual cell, used to sort cells into types and states.
- Immunohistochemistry: staining tissue with antibodies that bind specific proteins, so cells can be seen under a microscope.
- Transcription factors (TP73, MEIS2, PBX3, NFIX): proteins that switch sets of genes on or off, used here as markers to tell cell subgroups apart.
- Progenitor state: a cell that is not yet fully mature and can give rise to other cell types.
- Atlas: a large reference dataset mapping cell types across tissues or samples. · level: research-level

<details><summary>Original abstract</summary>

Cajal Retzius (CR) cells are one of the earliest born neurons during brain development and serve as key regulators of cortical organization. However, CR cell heterogeneity remains poorly characterized in humans, and their identity has remained ambiguous. Notably, this population is often misannotated in reference transcriptomic datasets. Here, we used immunohistochemistry and scRNAseq analysis to identify a CR population in human cerebral organoids and resolve CR population heterogeneity. We identify a previously unreported progenitor state in humans and three subpopulations distinguished by TP73, MEIS2, PBX3 and NFIX expression. We identify this CR cell population across human fetal brain and cerebral organoid atlases, where it shows strong transcriptional similarity to our identified CR cells and where similar CR subpopulation heterogeneity is resolved. Our results demonstrate that cerebral organoids recapitulate key features of human CR cells, including marker expression, heterogeneity, and transcriptional identity. Together, these results provide a comprehensive framework for studying human CR cells and their role in cortical development.

</details>

## Immunology and microbiology

### [High precision and frequency dietary intake and microbiome data from hematopoietic cell transplantation patients](https://www.biorxiv.org/content/10.64898/2026.12.14.773579v1)
*Jogia, W.; Dai, A.; Baichoo, M. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.14.773579 v1 · relevance 0.11

- **In one sentence**: A dataset pairing precisely logged inpatient meal records (9,419 meals, 622 food items, 173 hematopoietic cell transplant patients) with 1,009 longitudinal stool samples profiled by 16S rRNA sequencing, 320 of which also had shotgun metagenomics, plus nutrient imputation and medication metadata.
- **In plain words**: Patients who receive a stem cell or bone marrow transplant stay in hospital and have their meals closely supervised, so researchers know exactly what each person ate. This paper releases that food record alongside repeated stool samples that show the gut's microbial community over time, along with information on the patients' medications. The authors also show example analyses of how diet and drugs relate to the gut microbes.
- **Why it matters**: Diet is a known driver of gut microbes, but studies have been limited by imprecise food records and few samples over time; this dataset is designed to address both gaps. It may be useful for researchers studying how diet and drugs interact with the gut microbiome in people whose microbiomes change quickly, though the text does not report new biological findings beyond the example analyses.
- **Background needed**: - Gut microbiome: the community of bacteria and other microbes living in the intestines, often profiled from stool samples.
- 16S rRNA sequencing: a lower-cost method that identifies which bacterial groups are present and in what proportions.
- Shotgun metagenomics: sequencing all DNA in a sample, giving finer detail on microbial genes and functions.
- Hematopoietic cell transplantation (HCT): replacing a patient's blood-forming cells with donor cells, often for leukemia or related blood cancers; patients are typically hospitalized and receive intensive treatment that disrupts the gut microbiome.
- Food classification schemes: What We Eat in America (a US dietary survey categorization) and the Food and Nutrient Database for Dietary Studies, which estimates nutrient content of foods.
- Diet-drug interaction: how a medication and food together may affect gut microbes or the body.
- Data paper: a publication whose main contribution is a shared dataset rather than a hypothesis test. · level: intermediate

<details><summary>Original abstract</summary>

Diet is a well-appreciated source of variance in human gut microbiome compositions, yet quantification of diet-microbiome associations is limited in part by a lack of longitudinal, high-resolution datasets with precisely recorded meal information. Here, we provide dietary records and longitudinal microbiome samples from inpatients undergoing hematopoietic cell transplantation under close supervision. The data comprise 9,419 meals, representing 40,702 consumption events of 622 food items by 173 patients, together with 1,009 stool samples sequenced with 16S rRNA gene sequencing, 320 of which were also sequenced with shotgun metagenomics. We categorized eaten foods by two schemes: What We Eat in America and the Food and Nutrient Database for Dietary Studies, the latter of which imputes macro- and micronutrient content for each food item. We provide tables of microbiome samples including diversity metrics, relative abundance, metabolic pathway analysis, and inferred in situ replication rates, as well as patient metadata including medication exposures. Finally, we provide examples of how these data may be analyzed, enabling investigators to study diet and diet-drug interactions with microbial compositions in highly dynamic microbiomes of HCT patients.

</details>

### [Viral mimicry licenses mRNA cancer vaccine efficacy](https://www.biorxiv.org/content/10.64898/2026.12.14.773037v1)
*Chih, Y.-C.; Reid Cahn, A.; Rosenberg, L. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.14.773037 v1 · relevance 0.11

- **In one sentence**: In mouse tumors, the DNA methyltransferase inhibitor azacitidine triggers a viral-mimicry state, via transposable-element RNA/DNA sensing through MAVS and STING, that boosts the effect of an mRNA cancer vaccine.
- **In plain words**: Cancer vaccines that use messenger RNA often produce weak responses because tumors do not look alarming enough to the immune system. This paper studies a drug, azacitidine, that appears to make tumor cells look like they are infected with a virus, which in turn alerts immune cells. In mice, combining this drug with a therapeutic vaccine helped vaccine-targeted T cells build up in tumors and improved tumor control and survival.
- **Why it matters**: It offers a mechanistic route for improving cancer vaccines by pairing them with an epigenetic drug, which could matter for patients whose tumors respond poorly to vaccination. The work is in mice only, as far as the summary shows, so whether it carries over to people is unknown.
- **Background needed**: - mRNA vaccines deliver instructions that make cells display a target protein (antigen) so T cells can attack matching cancer cells.
- T cells are immune cells that kill abnormal cells; "infiltration" means they enter the tumor.
- Transposable elements are repetitive stretches of DNA, originally from viruses, that normally stay silenced.
- DNA methylation is a chemical tag that switches genes off; DNA methyltransferase inhibitors such as azacitidine remove it, which can reactivate these elements.
- Viral mimicry: reactivated viral-like sequences form nucleic acid structures that innate sensors (MAVS, STING) detect, triggering type I interferon signaling and better antigen presentation.
- Interferons are signaling proteins that alarm nearby immune cells. · level: research-level

<details><summary>Original abstract</summary>

Despite recent advances in mRNA-based vaccines for cancer treatment, clinical responses can be limited due to poor tumor immunogenicity, leading to suboptimal T cell infiltration, expansion, and function in tumors. Epigenetic therapy can improve the immunogenicity of cancer cells through the reactivation and subsequent innate sensing of immunogenic nucleic acid structures formed by transposable element (TE) sequences, a phenomenon called viral mimicry. However, the potential of viral mimicry to improve cancer vaccination remains unexplored. Here we show that the DNA methyltransferase inhibitor azacitidine induces a state of viral mimicry in mouse tumors, where TE induction leads to the upregulation of type I interferon responses and antigen presentation. This immunogenic state, mediated by the intracellular MAVS and STING sensing pathways, is required for the reprogramming of the immunosuppressive microenvironment and the expansion of vaccine antigen-specific T cells in the tumor. Combining viral mimicry treatment with therapeutic vaccination significantly improved tumor control and survival. Altogether our findings establish targeting the viral mimicry response as an effective strategy to license therapeutic cancer vaccination.

</details>

## Cancer biology

### [EnviroTag identifies Kupffer cells as architects of microenvironmental immunosuppression in liver metastasis](https://www.biorxiv.org/content/10.64898/2026.12.09.772271v1)
*Bonis, V.; Abgottspon, L.; Kumar, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.09.772271 v1 · relevance 0.11

- **In one sentence**: The paper introduces EnviroTag, a receptor-based niche-labeling method, and uses it to show that a transient tumor–Kupffer cell interaction 12 hours after colorectal cancer cells reach the liver initiates an immunosuppressive microenvironment in early liver metastases.
- **In plain words**: Cancer often spreads to the liver, and the first hours after cancer cells arrive there are hard to study because the relevant interactions are rare and brief. The authors built a labeling tool, EnviroTag, that marks the surrounding cells that cancer cells contact at this very early stage. Using it in colorectal cancer, they report that the liver's resident immune cells, called Kupffer cells, interact with the tumor cells about 12 hours after arrival and help push the local environment toward one that suppresses immune attack.
- **Why it matters**: The text reports that blocking this early Kupffer cell interaction, or transiently blocking the downstream IL-1β signal, prevented the immunosuppressive changes and let immune checkpoint inhibitor treatment clear otherwise resistant metastases. This points to a possible way to treat liver metastasis, but the text is a summary only and the work's translational reach is not established here.
- **Background needed**: - Metastasis: cancer cells spreading from the original tumor to other organs; it is the main cause of cancer death.
- Tumor microenvironment: the surrounding normal cells and signals that a tumor interacts with.
- Kupffer cells: immune cells that live inside the liver and clear debris and microbes.
- Immunosuppression: a state in which the immune system is held back from attacking cancer.
- Immune checkpoint inhibitors: drugs that release the brakes on immune cells so they can attack tumors.
- IL-1β: an inflammatory signaling protein (cytokine) that immune cells release.
- Extravasation: the exit of cells from blood vessels into surrounding tissue.
- Micro-metastasis: a very small cluster of spreading cancer cells. · level: research-level

<details><summary>Original abstract</summary>

Metastasis remains the main cause of cancer-related death. Dissecting the earliest steps of metastasis has been constrained by technologies incapable of capturing inherently rare and transient tumor-microenvironment interactions. To overcome this limitation, we developed EnviroTag, a highly sensitive, receptor-based niche-labeling system, enabling identification of microenvironments even at the micro-metastatic stage. Using EnviroTag, we reconstructed co-evolution of colorectal cancer (CRC) cells and their microenvironment during liver metastasis from the point of initial cell seeding. Our data revealed a transient tumor-Kupffer cell interaction 12 hours after extravasation as necessary initiation event for a cascade of cellular interactions that ultimately reprogram the microenvironment from an inflammatory to a highly immunosuppressive state. Disruption of tumor-Kupffer cell interactions at this critical timepoint or transiently blocking the resulting IL1{beta} response prevented development of immunosuppressive features and led to clearance of otherwise refractory CRC metastases upon immune checkpoint inhibition. Thus, EnviroTag revealed a Kupffer-cell-dependent checkpoint that irreversibly altered the trajectory of metastatic development and offers new opportunities to reprogram metastatic disease.

</details>

### [Metastatic-state dependence on the NONO RNA-binding protein regulon drives metastatic angiogenesis in breast cancer](https://www.biorxiv.org/content/10.64898/2026.12.14.773800v1)
*Pinzaru, A. M.; Reinehr, A. M.; Santhanam, B. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.14.773800 v1 · relevance 0.08

- **In one sentence**: In a breast cancer progression model, in vivo pooled CRISPR screens of RNA-binding proteins plus computational analysis point to NONO as a protein that highly metastatic cells depend on more than poorly metastatic isogenic counterparts, acting via IGFBP2 and VEGFA to support metastatic angiogenesis and outgrowth.
- **In plain words**: Cancer that has spread to distant organs is the most lethal stage, and this study asks whether the most aggressive cancer cells rely on particular control proteins that the milder cells do not. The researchers used gene-knockout screens inside living animals to find such proteins and singled out NONO, which helps control gene activity. Removing NONO hurt the highly spreading cells much more than their less spreading relatives, and it lowered levels of two genes, IGFBP2 and VEGFA, that help grow new blood vessels.
- **Background needed**: - RNA-binding proteins (RBPs): proteins that control how genetic messages (RNA) are processed, moved, and used to make proteins.
- CRISPR screen: a method that knocks out many genes at once to see which ones a cell needs to survive or succeed under a given condition; here it was done in live animals.
- Metastasis: the spread of cancer from its original site to distant organs.
- Isogenic: genetically near-identical cell lines that differ in a trait such as how strongly they metastasize, so differences can be attributed to that trait.
- Angiogenesis: the growth of new blood vessels, which tumors use to get nutrients.
- VEGFA and IGFBP2: signaling genes linked to blood vessel growth and tumor growth.
- Regulon: a set of genes controlled together by one regulator. · level: research-level

<details><summary>Original abstract</summary>

During cancer progression, rare cancer subpopulations acquire extreme transcriptional states enabling successive stages of metastasis. We hypothesized that as cancer cells traverse distinct microenvironmental niches, they become selectively dependent on post-transcriptional regulators for establishing expression programs that overcome stage-specific pressures. We identified gene modules regulated by specific RNA-binding proteins (RBPs) whose presence in tumor data associated with reduced breast cancer patient survival and performed in vivo pooled CRISPR screens targeting human RBPs in a breast cancer progression model. Integrating experimental and computational findings identified NONO as an RBP on which highly metastatic cells develop a state-dependent reliance. NONO depletion suppressed metastasis more effectively in highly metastatic cells than in isogenic poorly metastatic counterparts. NONO drove IGFBP2 and VEGFA expression, enhanced metastatic angiogenesis, and promoted metastatic outgrowth of disseminated cells. Such metastasis-specific regulons create emergent vulnerabilities in advanced disease, offering therapeutic precision against the most lethal phase of cancer.

</details>

## Ecology and evolution

### [Meloidogyne Mitochondrial Phylogeny: Establishing a New Species Identification Strategy for Root-Knot Nematodes](https://www.biorxiv.org/content/10.64898/2026.12.11.773295v1)
*El Khatib, M.; Dahlin, P.; Susic, N. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.11.773295 v1 · relevance 0.10

- **In one sentence**: Using 126 mitochondrial genomes from 15 Meloidogyne root-knot nematode species, the authors build a maternally inherited mitogenome phylogeny, question the monophyly of M. arenaria, and propose a ~5 kb mitochondrial barcode region with a long-PCR and long-read sequencing pipeline for species identification.
- **In plain words**: Root-knot nematodes are tiny worms that infect the roots of a huge range of crops and cause serious damage. Scientists have struggled to work out how the species are related, partly because some of them carry multiple sets of chromosomes from hybrid ancestry. This study looks at the small circular genomes inside the worms' mitochondria, which are passed down from the mother, and uses them to draw a family tree and to pick out a stretch of DNA that could help identify species.
- **Why it matters**: Telling root-knot nematode species apart matters for farming, because control methods depend on which species is present. The text reports that the mitochondrial tree separates most species and that a roughly 5 kb region gave primers that worked across three main clades, but it does not report field testing or accuracy against other methods, so the practical value is still to be shown.
- **Background needed**: - Root-knot nematodes (genus Meloidogyne) are plant-parasitic worms with a very wide host range.
- Phylogeny: a family tree showing how species are related, usually built from DNA sequence comparisons.
- Mitochondria: small energy-producing structures in cells, with their own small genome, usually inherited only from the mother.
- Polyploidy: having more than the usual two sets of chromosomes, often from hybridization between species; this makes nuclear DNA hard to interpret for trees.
- Maximum Likelihood: a statistical method for estimating the most probable tree from sequence data.
- Barcode: a short standard DNA region used to identify a species.
- Long-PCR and long-read sequencing: lab methods that copy and read longer DNA stretches than standard approaches. · level: research-level

<details><summary>Original abstract</summary>

Root-knot nematodes (RKNs) belonging to the genus Meloidogyne are arguably among the most damaging polyphagous plant parasites. Phylogenetic relationships using nuclear markers among members of this genus, remain unresolved, mostly because of polyploidy in some species that most likely resulted from interspecific hybridization events. In this study, we assessed whether reconstructing the phylogeny of RKNs based on the maternally inherited mitochondria could overcome the limitations of nuclear markers and resolve relationships among different species. A total of 126 Meloidogyne mitogenomes from 15 different species were assembled from raw sequence data or collected from the NCBI database, followed by annotation and phylogenetic reconstruction using Maximum Likelihood. The results showcase the promising capacity of their mitogenomes to resolve relationships between different species, including those with complex polyploid hybrid genomes. Although most species formed monophyletic groups, the monophyletic status of some, namely Meloidogyne arenaria is questioned. Based on the phylogeny and multiple sequence alignment results, we identified a [~]5 kb region in the mitogenomes that presented a concentration of phylogenetically informative sites. This region constitutes a promising barcode for the accurate identification of these species. Primers were designed for this barcode region followed by successful amplification in representatives from the three main RKNs clades included in this study. This was complemented with in-silico phylogenetic placement of the barcode region on the reconstructed whole mitogenome phylogenetic tree. Based on our results we propose a new pipeline for accurate species identification in RKNs where this [~]5 kb region is amplified via long-PCR in an unknown Meloidogyne sample, sequenced via long-read sequencing and placed on the reconstructed mitogenome tree, allowing reliable species identification.

</details>

### [Synthesis of ecological, phenotypic, chemical, and genetic data supports the stepwise evolution of pathogenicity in a fungal lineage containing multiple clinically relevant species](https://www.biorxiv.org/content/10.64898/2026.12.12.773560v1)
*Sauters, T. A. C.; Gumilang, A.; Rinker, D. C. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.12.773560 v1 · relevance 0.09

- **In one sentence**: A multi-data study of 35 Aspergillus species in the section Fumigati concludes that clinical pathogenicity arose repeatedly and stepwise, with thermotolerance and metabolic capacity appearing early and increasing in the clade richest in clinical species.
- **In plain words**: Some molds in the genus Aspergillus can cause serious infections in people, but most species in the same family tree do not. This paper asks how that ability evolved by combining chemical, ecological, genetic and physical (growth and heat tolerance) data from 35 related species. The authors report that the disease-causing trait appeared several separate times rather than once, and that it is not explained simply by where the species live or how often they meet humans.
- **Why it matters**: It suggests that dangerous fungal infections may emerge through a series of incremental changes rather than a single jump, which matters for understanding emerging fungal disease. The text does not show how these findings would translate into medical or public-health measures, so that link remains open.
- **Background needed**: - Aspergillus is a genus of common molds; some species cause lung infections, mainly in people with weakened immunity.
- "Section Fumigati" is a group of closely related Aspergillus species within the genus.
- "Clinically relevant" (CR) here means a species has been associated with human disease.
- Thermotolerance means the ability to grow at high temperatures, such as body temperature.
- Secondary metabolites are non-essential chemicals (often toxins or pigments) that fungi produce; "metabolite biosynthetic capacity" refers to how many of these a species can make.
- Gene family size variation means some groups of related genes have expanded or shrunk across species.
- Selection means natural selection acting on particular genes.
- Phylogenetic (evolutionary-tree) comparisons are used to infer when traits evolved. · level: research-level

<details><summary>Original abstract</summary>

To understand the mechanisms underlying the evolution of opportunistic fungal pathogenicity, we generated and integrated extensive chemical, ecological, genetic, and phenotypic data from 35 Aspergillus species of a lineage containing multiple clinically relevant (CR) species, section Fumigati. We find that CR evolved multiple times independently, that it is not explained by ecological parameters such as species range or overlap with humans, and that CR species are more common in one of two major Fumigati clades. Thermotolerance and increased metabolite biosynthetic capacity evolved early during the Fumigati diversification and further increased in the CR species-dense clade. Genomically, CR is associated with regulatory differences in chemical response to heat stress, gene family size variation in secondary metabolism, and selection in cellular homeostasis genes. Our study suggests that the repeated CR emergence in this biomedically important lineage occurred stepwise and provides a rich resource of integrative data for studying its evolution.

</details>

## Plant biology

### [The APC/C activators SlCCS52A1 and SlCCS52A2 regulate cell divisions during plant and fruit development via different mechanisms](https://www.biorxiv.org/content/10.64898/2026.12.14.773797v1)
*Mauxion, J.-P.; BOLLIER, N.; Chevalier, C. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.14.773797 v1 · relevance 0.06

- **In one sentence**: In tomato, two CCS52A activator proteins of the APC/C ubiquitin ligase, SlCCS52A1 and SlCCS52A2, are shown to restrain cell division during plant and fruit development through distinct mechanisms.
- **In plain words**: Plant cells divide in a controlled way, and a molecular machine called the APC/C tags cell-cycle proteins for destruction so the cycle can move forward. This paper looks at two versions of one of the machine's helper subunits, CCS52A1 and CCS52A2, in tomato. The authors report that both hold back cell division during fruit development, but each does so in its own way.
- **Why it matters**: The work shows that two closely related genes in one crop act differently, which helps explain how plants keep dividing tissues in check. The text does not say how these findings might be applied to crop yield or breeding, so any such link is unclear from this excerpt.
- **Background needed**: - APC/C (Anaphase Promoting Complex/Cyclosome): a large protein complex that acts as a tagging enzyme, marking proteins with a ubiquitin label so the cell's proteasome shreds them.
- Cell cycle: the ordered series of steps a cell goes through to copy itself and divide.
- Activator subunits: smaller partner proteins that tell the APC/C which targets to tag.
- CCS52 proteins: plant-specific APC/C activators; in Arabidopsis, CCS52A1 and CCS52A2 repress division in particular tissues, while CCS52B supports progression through mitosis.
- Endoreduplication: cells copy their DNA without dividing, which makes them larger; this drives fruit growth here.
- Meristem and stem cell niche (including the quiescent centre): the zones at root and shoot tips that supply new cells.
- Mesocarp: the fleshy middle layer of the fruit wall. · level: research-level

<details><summary>Original abstract</summary>

The Anaphase Promoting Complex/Cyclosome (APC/C) is an E3 ubiquitin ligase that controls key steps for cell cycle progression via the 26S proteasome-mediated degradation of important cell cycle effectors. The specific recognition of proteins marked for proteolysis is ensured by different activating subunits. In plants, among such APC/C activators are CELL CYCLE SWITCH 52 (CCS52) proteins. In the model plant Arabidopsis, two types of CCS52 proteins (CCS52A and CCS52B) declined into three isoforms (CCS52A1 and CCS52A2, and CCS52B) coexist. While CCS52B seems specifically involved in the progression throughout mitosis, CCS52A1 and CCS52A2 repress cell divisions in a tissue-specific manner. In the present study, we report the existence of a second CCS52A isoform in tomato, namely SlCCS52A2, and perform a comparative functional characterization of the two CCS52A genes in tomato. Both SlCCS52A1 and SlCCS52A2 acts as cell division inhibitors during fruit development, according to different mechanisms. SlCCS52A1 is not only essential for the endoreduplication-driven fruit growth, but it also contributes to the maintenance of a low cell division activity within the mesocarp tissue and ensures that endoreduplicated cells remain in a non-proliferative status. SlCCS52A2 is involved in meristem maintenance to preserve the structural and cellular organization of both the QC and the stem cell niche, required for plant architecture and development.

</details>

### [Development of KASP markers for southern anthracnose resistance, clover rot resistance and freezing tolerance in red clover (Trifolium pratense L.)](https://www.biorxiv.org/content/10.64898/2026.12.09.772562v1)
*Nay, M. M.; Ergon, A. G.; Luesink, W. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772562 v1 · relevance 0.05

- **In one sentence**: The study converts genome-wide association signals for southern anthracnose resistance, clover rot resistance and freezing tolerance in red clover into KASP genotyping markers and tests how well they predict traits in individual plants.
- **In plain words**: Red clover is a forage crop that farmers grow for livestock feed, but diseases and cold weather limit how well it yields. The researchers built simple DNA tests (markers) aimed at gene regions linked to disease resistance and cold tolerance, so breeders could pick better plants without waiting to grow and score each one. Of 24 candidate DNA sites, 20 worked as usable tests, and two markers for southern anthracnose looked most promising, while the tests for clover rot and freezing tolerance were weak predictors.
- **Why it matters**: It shows that a marker linked to a trait in group-level studies does not necessarily predict the trait in single plants, a practical warning for plant breeding in outcrossing crops. The work is mainly relevant to forage breeders and plant geneticists; its wider impact on breeding programmes is not established by this text alone.
- **Background needed**: - Forage legume: a crop such as clover grown for animal feed; it fixes nitrogen from the air.
- Marker-assisted selection: choosing plants for breeding using DNA tests instead of only visible traits.
- SNP (single nucleotide polymorphism): a single-letter variation in DNA that can serve as a marker.
- KASP assay: a cheap, fluorescence-based PCR method for reading specific DNA variants in many samples.
- GWAS (genome-wide association study): a scan of many genetic variants to find those statistically linked to a trait across many lines.
- Accession: a distinct line or population sample held in a seed collection.
- Outcrossing and heterozygous: the plant mixes genes from different parents, so its genetic makeup varies widely within a population, which complicates marker design.
- Southern anthracnose and clover rot: fungal diseases of red clover; freezing tolerance is the plant's ability to survive cold. · level: intermediate

<details><summary>Original abstract</summary>

Red clover (Trifolium pratense L.) is an important forage legume in temperate grassland systems, but its productivity is constrained by southern anthracnose (SA), clover rot (CR) and insufficient freezing tolerance (FT). Previous genome-wide association studies (GWAS) identified genomic regions associated with these traits, providing opportunities for the development of molecular markers. The objectives of this study were to develop Kompetitive Allele-Specific PCR (KASP) markers targeting genomic regions associated with SA resistance, CR resistance and FT, and to evaluate their potential for marker-assisted selection. Candidate single nucleotide polymorphisms (SNPs) were selected from published GWAS studies conducted at the accession level (i.e., using phenotypic averages and allele frequencies as input data) conducted on the EUCLEG diversity panel and bulked segregant analyses on independent genetic material. Twenty-four candidate SNPs were selected for KASP assay development, of which 20 were successfully converted into functional markers. Marker performance was subsequently evaluated at the individual plant level using 16 red clover accessions representing contrasting phenotypes and marker genotypes. Most markers revealed the expected association, with favourable alleles occurring at higher frequencies in resistant or tolerant plants than in susceptible or sensitive plants. The strongest associations were observed for SA resistance, where markers SA_07 and SA_10 emerged as promising candidates for marker-assisted selection. In contrast, markers targeting CR resistance and FT displayed limited predictive ability at the individual plant level. These results demonstrate that the successful conversion of GWAS signals into breeder-ready KASP markers is trait-dependent in red clover. More broadly, the study highlights the difficulties of translating marker-trait associations into practical breeding tools in an outcrossing, highly heterozygous species. Future marker development will likely benefit from higher-density SNP datasets, fine-mapping of promising genomic regions and haplotype-based approaches. The results further demonstrate that rigorous validation at the individual plant level is essential, as accession-level associations do not necessarily translate into predictive markers for practical breeding applications.

</details>

## Bioengineering and synthetic biology

### [Phylogeny-guided framework for combinatorial natural product diversification](https://www.biorxiv.org/content/10.64898/2026.12.14.773958v1)
*Gonschorek, P.; Bode, H. B.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.14.773958 v1 · relevance 0.09

- **In one sentence**: A high-throughput platform for building hybrid non-ribosomal peptide synthetase (NRPS) assembly lines finds that hybrid functionality tracks the evolutionary relatedness of the fused parts, with thioesterase sequence similarity as a simple predictor.
- **In plain words**: Microbes make many useful molecules using assembly lines of protein machines, and scientists want to rearrange these lines to make new molecules. This paper describes a way to build many such rearranged hybrids quickly and tests which ones still work. The authors found that combinations of machine parts that are more closely related by evolution were more likely to function, and that one specific end-piece protein's similarity was a good rough guide.
- **Why it matters**: Engineering these assembly lines has been unpredictable, so a simple compatibility score could help choose which designs to try first when making new natural products. The text reports the relatedness and thioesterase findings for one cyclic depsipeptide scaffold, so how far they generalize to other systems is not shown here.
- **Background needed**: - Natural products: small molecules made by microbes, often used as drugs or drug leads.
- Non-ribosomal peptide synthetases (NRPSs): large modular enzymes that build peptides step by step, with each module adding one building block, like stations on an assembly line.
- Hybrid enzyme: an NRPS made by joining parts from two different assembly lines.
- Thioesterase: the final enzyme domain that releases the finished molecule from the line.
- Combinatorics: systematically testing many combinations of parts rather than one design at a time.
- Phylogeny/evolutionary relatedness: how closely two genes or proteins share a common ancestor, often inferred from sequence similarity. · level: research-level

<details><summary>Original abstract</summary>

Non-ribosomal peptide synthetases (NRPSs) are biosynthetic assembly lines that generate diverse natural products with often promising biological activities. Due to their modular nature, NRPSs can be engineered applying synthetic biology methods, but engineering success is still difficult to predict. Here, we developed a scalable platform combining DNA- and protein-level combinatorics for high-throughput construction of hybrid NRPS enzymes. This platform provided the experimental scale needed to uncover NRPS compatibility patterns. Systematic diversification of a cyclic depsipeptide scaffold revealed that engineering success strongly correlates with evolutionary relatedness between the two fused NRPSs. Hybrids derived from related NRPS parts were 2.3-fold more likely to be functional than those from distant NRPSs, indicating that NRPS engineerability is constrained by assembly-line context and evolutionary history. Thioesterase sequence similarity proved to be a robust predictor of hybrid functionality, providing a simple metric of assembly-line compatibility. By integrating scalable assembly with compatibility scoring, our platform establishes a generalizable framework for diversifying natural products.

</details>

### [De novo design of high-affinity miniproteins that inhibit α-synuclein fibril formation](https://www.biorxiv.org/content/10.64898/2026.12.14.773951v1)
*Bachas, S.; Tran, V. Q.; Werner, S. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.14.773951 v1 · relevance 0.06

- **In one sentence**: Computationally designed miniproteins, built on a β-hairpin template from α-synuclein, bind full-length α-synuclein with nanomolar affinity and slow its aggregation into fibrils in vitro.
- **In plain words**: Parkinson's disease is linked to a protein called α-synuclein, which can clump into harmful fibrils. This study used computer-based protein design to create small synthetic proteins that grab onto α-synuclein and get in the way of that clumping. In lab tests, the best candidates bound the protein tightly and cut fibril growth by more than 90% at equal concentrations.
- **Why it matters**: Disordered proteins like α-synuclein have no fixed shape, so they are hard to target with drugs, and this work offers one way to approach them. The results are from test-tube and cell-free experiments only, so whether such binders could work in living systems or as therapies is not shown here.
- **Background needed**: - Intrinsically disordered protein: a protein without a stable 3D shape, which makes it hard to design binders for.
- α-synuclein: a brain protein tied to Parkinson's; when misfolded it forms amyloid fibrils, which are rigid, sticky aggregates.
- Miniprotein: a small, engineered protein (here single-domain) designed to bind a specific target.
- β-strand / β-hairpin: a flat, paired-up segment of protein chain; here the design copies one such segment from α-synuclein.
- Binding affinity (KD): how tightly two molecules stick together; lower nanomolar values mean tighter binding.
- Biolayer interferometry (BLI), flow-induced dispersion analysis (FIDA): lab methods for measuring binding strength in solution or on a sensor.
- Phage display: a screening method that tests large libraries of proteins for binding.
- Fc fusion: attaching a protein to an antibody tail piece to make it longer-lasting and easier to handle.
- Seeded growth: adding existing fibril fragments to speed up aggregation, used to test inhibitors.
- NMR, circular dichroism, thermal melting: standard tools for checking which parts bind, how the protein folds, and how heat-stable it is. · level: research-level

<details><summary>Original abstract</summary>

De novo protein design enables programmable molecular recognition, yet intrinsically disordered proteins (IDPs) remain challenging targets because they lack well-defined structural interfaces. -synuclein (Syn), a protein involved in synaptic vesicle regulation, undergoes pathological aggregation into amyloid fibrils associated with Parkinson's disease and related synucleinopathies. Selective stabilization of local conformational states offers a potential strategy for modulating amyloid assembly. Here, we use {beta}-strand augmentation as a design principle and the Syn segment encompassing the AS69-bound {beta}-hairpin core as a biologically informed template to generate miniproteins that inhibit fibril formation. Combining generative protein design with rapid cell-free expression and biolayer interferometry (BLI), we identified BB-6, a single-domain miniprotein with a dissociation constant (KD) of 60.1 nM for full-length Syn, from an initial panel of 24 designs. Flow-induced dispersion analysis (FIDA) independently supported recognition of full-length monomeric Syn in solution, yielding an apparent KD of 31 nM. Subsequent phage-display screening of 1,000 computationally designed miniproteins expanded the sequence and predicted scaffold diversity of the binder panel. Selected fragment crystallizable (Fc) fusions exhibited apparent single-digit nanomolar binding affinities. BB-6 and HS-31 retained nanomolar binding to the familial Parkinson's disease-associated A53T and E46K variants. Chemical protein footprinting and residue-resolved nuclear magnetic resonance (NMR) measurements supported recognition of the intended Syn region, while circular dichroism (CD) revealed binding-associated gains in ordered secondary structure. BB-6 exhibited low nonspecific binding in a baculovirus-particle enzyme-linked immunosorbent assay (BVP ELISA) in both His-tagged and Fc-fused formats. HS-31 displayed an apparent melting temperature of 76 {degrees}C, and BB-6 remained incompletely unfolded at 90 {degrees}C. Both miniproteins inhibited spontaneous aggregation at substoichiometric concentrations, reduced elongation-dominated seeded growth by more than 90% at equimolar concentrations relative to Syn monomer. Together, these findings demonstrate that biologically informed conformational templates, generative protein design and experimental optimization enable the engineering of high-affinity, thermally robust miniproteins that modulate the assembly of IDPs, providing a framework for targeting pathological protein aggregation.

</details>

## Mathematical biology (arXiv)

### [Environmental fluctuations can undermine microbial cooperative resistance in chemostat models](https://arxiv.org/abs/2612.23793)
*Shaurya Pratap Singh, Llu\'is Hern\'andez Navarro, Mauro Mobilia* · `q-bio.PE` · arXiv:2612.23793v1 · relevance 0.11

- **In one sentence**: A stochastic chemostat model of beta-lactamase-producing bacteria, where a fluctuating carrying capacity switches randomly between two values, shows that environmental variability can raise the extinction probability of enzyme-producing cells compared with a constant environment.
- **In plain words**: The paper studies bacteria that protect themselves from an antibiotic by breaking it down together, while their food supply rises and falls at random. The authors model this as a race between the population dying out and the drug being cleared away. They report that the random switching between rich and scarce food periods often makes extinction more likely than it would be if food stayed constant.
- **Why it matters**: It shows that changes in the environment can interact with cooperative resistance, so resistance may be less stable than models with fixed conditions suggest. The text does not say how far the results carry over to real infections or lab experiments, so that link is unverified.
- **Background needed**: - Chemostat: a lab vessel where fresh nutrient flows in and culture flows out at a steady rate, used to model populations.
- Beta-lactamase: an enzyme some bacteria make that breaks down beta-lactam antibiotics such as penicillin.
- Cooperative defence: producers pay a cost to make the enzyme, which protects the whole population, including neighbours.
- Carrying capacity: the maximum population the environment can support; here it switches randomly between high and low values.
- Demographic fluctuations: random chance in births and deaths, which matters most when populations are small.
- Extinction probability and mean extinction time: how likely a population is to die out and how long that usually takes. · level: research-level

<details><summary>Original abstract</summary>

Microbes often evolve in fluctuating environments, where toxin concentrations and resource abundance vary over time and are coupled to population dynamics. However, the effects of feedback loops between changing environmental conditions and microbial communities are poorly understood. Here, we study a clonal population of $\beta$-lactamase-producing bacteria in chemostat settings where cells mount a cooperative defence by degrading a $\beta$-lactam antibiotic and resource availability varies. Nutrient fluctuations are represented by a time-varying carrying capacity randomly and endlessly switching between two values corresponding to abundant and scarce resources. For this prevalent form of cooperative resistance, drug inactivation yields a race between population extinction and antibiotic degradation that is influenced by environmental variability (EV). We analyse how EV and demographic fluctuations jointly influence the population's fate. In particular, we study how the rates of drug inflow/outflow, its initial concentration, and the carrying capacity switching parameters affect the probability and mean time of population extinction. By comparing the results with those obtained for a constant carrying capacity, we show that EV significantly affects, and often enhances, the extinction probability of the enzyme producers because scarce-resource periods shrink populations and amplify random fluctuations, thereby helping undermine drug resistance.

</details>

### [The outbreak size in SIR-type models scales as $1-1/R_0^2$](https://arxiv.org/abs/2612.24220)
*Benjamin F. Maier* · `q-bio.PE` · arXiv:2612.24220v1 · relevance 0.07

- **In one sentence**: The paper rewrites the SIR final-size equation using a logarithmic mean, which yields closed-form bounds on outbreak size as a function of R0, including the simple lower bound Omega >= 1 - 1/R0^2, and derives a heuristic for the effect of reducing R0 and closed-form approximations for the timing of peak prevalence.
- **In plain words**: When an infectious disease spreads through a population, a central question is what fraction of people will eventually get infected. This paper gives simple formulas that estimate that fraction from the basic reproduction number R0 (the average number of people one case infects in a fully susceptible population), without having to solve the usual equation numerically. It also estimates how much an outbreak shrinks when measures such as distancing lower the effective reproduction number, and when the peak of infections occurs.
- **Why it matters**: Quick, checkable formulas can help during fast-moving outbreaks when a rough first estimate is needed before detailed models are ready. The text reports a tested age-structured, COVID-19-like model, but it does not say how these formulas would perform against real surveillance data, so their practical use remains to be judged.
- **Background needed**: - SIR model: a standard model that splits a population into susceptible, infected and recovered people.
- Basic reproduction number R0: average number of secondary infections from one case in a fully susceptible population; an outbreak grows only if R0 > 1.
- Final size (outbreak size): the fraction of the population that is eventually infected.
- Transcendental equation: an equation with no simple algebraic solution, usually solved numerically.
- Kermack–McKendrick approximation: an older approximate solution that is only accurate near the threshold R0 = 1.
- Logarithmic mean and classical mean inequalities: a way of averaging two numbers that lets one squeeze the answer between simple bounds.
- Effective reproduction number Re: the same quantity after interventions such as contact reduction. · level: intermediate

<details><summary>Original abstract</summary>

The final size of an epidemic outbreak in susceptible-infected-recovered (SIR) models is given by the solution of a transcendental equation, for which Kermack and McKendrick derived an approximation that is only valid close to the epidemic threshold. Here, we show that this equation can be expressed in terms of a logarithmic mean, so that classical inequalities between means yield closed-form bounds on the outbreak size $\Omega$ as a function of the basic reproduction number $R_0$. The simplest of them is the lower bound $\Omega=1-1/R_0^2$, which comes with a maximum relative error of 6% for any $R_0>1$, while sharper inequalities confine the outbreak size to an interval whose width is about 1% of its value. Based on the simplest bound, we find that the relative reduction in outbreak size is given by $(R_0^2-R_e^2)/[R_e^2(R_0^2-1)]$ when the reproduction number is decreased from $R_0$ to $R_e$, for instance, due to mitigation measures. This heuristic is accurate to within three percentage points for $R_0\leq5$. We demonstrate that it remains accurate for a more complex, COVID-19-like disease model in an age-structured population that was calibrated with contact data of eight countries, where it slightly underestimates the reduction, which means that mitigation measures would be at least as effective as predicted. Using the same approximations of the logarithm, we further obtain closed-form solutions for the temporal evolution of an outbreak that yield the time of maximum prevalence with a relative error below 0.2%. Our results may be useful for quick first estimates in rapidly evolving situations.

</details>

## Epidemiology

### [Adjusting for premorbid differences partly attenuates the association between traumatic brain injury and dementia: a prospective cohort study in UK Biobank](https://www.medrxiv.org/content/10.64898/2026.12.14.26370409v1)
*Alabdulsalam, A.; West, S.; Kirkwood, M. L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.14.26370409 v1 · relevance 0.12

- **In one sentence**: In UK Biobank, a prospective cohort of about 500,000 adults, the authors test whether pre-existing sociodemographic, lifestyle and health differences explain part of the association between hospital-recorded traumatic brain injury (TBI) and later all-cause dementia, finding that adjustment attenuates the hazard ratio from 2.00 to 1.68.
- **In plain words**: People who suffer a head injury often differ from others in ways that were already present before the injury, such as income, body weight, mood or health habits. This study used data from about 500,000 UK adults to ask how much of the higher dementia risk seen after head injury is explained by those earlier differences. Accounting for them reduced the estimated extra risk by about a third, though a substantial association remained.
- **Why it matters**: Head injury is a known risk factor for dementia, and this paper suggests that part of that link may reflect who is injured rather than the injury itself, which matters for how researchers interpret the association. The authors note that the shared factors, such as depression, deprivation and cardiometabolic medication use, could also be targets for intervention, though the study does not test this.
- **Background needed**: - Traumatic brain injury (TBI): damage to the brain from a blow or jolt to the head; this study only counts injuries recorded in hospital records, so milder injuries are likely missed.
- Dementia: a group of conditions involving progressive memory and thinking decline.
- UK Biobank: a large UK health research database that follows volunteers over time and links to hospital and death records.
- Prospective cohort study: participants are followed forward in time, so earlier factors can be compared with later outcomes.
- Cox regression and hazard ratio (HR): a method for estimating how much faster an event happens in one group than another; HR 2.00 means roughly double the rate, and 1.68 means about 68% higher.
- Confounding and adjustment: statistically accounting for other factors that differ between groups so they do not distort the comparison.
- Limitations noted by the authors: the cohort is healthier and less deprived than the general UK population, which may limit how well the results generalise. · level: intermediate

<details><summary>Original abstract</summary>

Background: Traumatic brain injury (TBI) is consistently associated with later dementia. People who sustain TBI may differ from those who do not, before any injury. However, to date, little attention has been paid to the role that various demographic, lifestyle and wider health factors might contribute to an individual's risk of TBI and, in turn, whether these might play a part in the reported association between TBI and dementia. Methods and findings: In UK Biobank we tested 13 baseline sociodemographic, lifestyle, health, cognitive, personality and mental health variables as predictors of incident hospital-recorded TBI (ICD-10 codes), using Cox regressions individually adjusted for baseline age and sex, then a fully-adjusted multivariable model. Thereafter, in participants aged [&ge;]55 years, we tested for association between pre-baseline TBI and incident all-cause dementia, before and after adjustment for the TBI predictors. Of 500,130 participants (mean age 56.5 years; 45.5% male), 5,895 (1.18%) had a hospital-recorded TBI during a median 13.6 years of follow-up. Most predictors increased TBI risk, and most of these were also dementia risk factors: deprivation, obesity, neuroticism, lower educational attainment, slower reaction time, cardiometabolic medication use and depression. The largest associations for TBI risk were for depression (hazard ratio [HR] 2.09, 95% CI 1.92-2.28), male sex (HR 1.49, 95% CI 1.41-1.57), cardiometabolic medication use (HR 1.48, 95% CI 1.40-1.56) and self-reported risk-taking (HR 1.25, 95% CI 1.18-1.33), all of which remained significant in the multivariable model (all P<0.001). Degree-level education was protective in males only (HR 0.77, 95% CI 0.71-0.83). Among older participants ([&ge;]55 years), 8,992/307,741 (2.92%) developed all-cause dementia. Pre-baseline TBI was associated with dementia (HR 2.00, 95% CI 1.57-2.54). However, adjustment for significant TBI predictors attenuated this to HR 1.68 (95% CI 1.22-2.32) - a 32% reduction. Limitations include hospital-based TBI ascertainment, which misses milder injuries, and a cohort that is healthier and less deprived than the general UK population. Conclusions: These data suggest that approximately one-third of the excess dementia risk following TBI might be attributable to various demographic, lifestyle and wider health variables that are common risk factors for both TBI and dementia. Given this, studies exploring brain health after TBI should consider premorbid differences, which might also present targets for intervention.

</details>

### [Erythrocyte delta-6 desaturase index and PREVENT-predicted 10-year heart failure risk: NHANES 2021-2023](https://www.medrxiv.org/content/10.64898/2026.12.11.26370286v1)
*Yu, B.; Cheng, Z.; Chen, G. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370286 v1 · relevance 0.11

- **In one sentence**: In a cross-sectional NHANES 2021-2023 sample of 3,831 adults without known cardiovascular disease, higher erythrocyte D6D index (DGLA/LA ratio) was associated with higher PREVENT-estimated 10-year heart failure risk, with the link weakening after adjustment for hsCRP.
- **In plain words**: This study asks whether a marker of how the body processes fats in its red blood cells is linked to a calculated estimate of the chance of developing heart failure over the next ten years. Using a large US national health survey, the researchers found that people with a higher ratio of two fatty acids in their red blood cells tended to have a higher predicted risk. The link was modest and the study only measured risk estimates, not actual heart failure cases.
- **Why it matters**: It is a possible early, blood-based signal that could be tied to heart failure risk, which is a major cause of illness in older adults. The text does not show whether it adds useful prediction beyond existing risk factors; the authors themselves say prospective studies with observed heart failure events are needed.
- **Background needed**: - Heart failure: a condition where the heart cannot pump blood effectively as well as it should.
- PREVENT equations: a published tool that estimates a person's chance of cardiovascular events over 10 years from routine measures such as age, sex, and blood tests. This study used it to calculate predicted heart failure risk, not observed cases.
- Fatty acids: fats that make up cell membranes; the body converts some into related molecules using enzymes called desaturases.
- D6D index: here, the ratio of dihomo-gamma-linolenic acid (DGLA) to linoleic acid (LA) in red blood cells, used as a rough marker of enzyme activity in fat metabolism.
- Survey-weighted regression: a statistical method that adjusts results so a national survey represents the wider population.
- Logit transformation: a mathematical rescaling of risk percentages so that statistical models behave well.
- hsCRP (high-sensitivity C-reactive protein): a blood marker of inflammation; adding it weakened the association.
- Cross-sectional: data collected at one point in time, so it shows association, not cause. · level: research-level

<details><summary>Original abstract</summary>

Background The association between the erythrocyte delta-6 desaturase (D6D) index, a marker of fatty acid metabolism, and calculated heart failure (HF) risk remains unclear. Methods We conducted a cross-sectional analysis of 3,831 adults aged 30-79 years without prevalent cardiovascular disease in the National Health and Nutrition Examination Survey (NHANES), August 2021-August 2023. The erythrocyte D6D index was the ratio of dihomo-{gamma}-linolenic acid (DGLA) to linoleic acid (LA). Ten-year HF risk was estimated using the Predicting Risk of Cardiovascular Disease EVENTs (PREVENT) base equations. Survey-weighted linear regression and restricted cubic splines were used to assess associations of ln(D6D) with logit-transformed risk, with adjustment for age, sex, race and ethnicity, education, poverty-to-income ratio, alcohol use, and physical activity. Results The survey-weighted mean age was 51.2 years, and 52% were women. After adjustment, each 1-unit increase in ln(D6D) was associated with higher logit-transformed predicted risk ({beta}=0.31, 95% CI, 0.19-0.42; P<0.001). Compared with the lowest quartile, the highest D6D quartile had higher logit-transformed risk ({beta}=0.18, 95% CI, 0.11-0.26; P for trend<0.001). The corresponding adjusted difference on the untransformed risk scale was 0.32 percentage points (95% CI, 0.004-0.63). There was no statistical evidence of nonlinearity (P=0.514). Higher DGLA and lower LA were each associated with higher predicted risk. Additional adjustment for high-sensitivity C-reactive protein (hsCRP) reduced the D6D coefficient to 0.14 (95% CI, 0.03-0.24). Conclusions Higher erythrocyte DGLA/LA was associated with higher PREVENT-predicted 10-year HF risk. Prospective studies with observed HF events are needed to determine its prognostic value beyond established risk factors.

</details>

## Infectious diseases

### [Brazilian clinicians' perspectives on bacteriophage therapy for bacterial infections: awareness, acceptance, and implementation requirements](https://www.medrxiv.org/content/10.64898/2026.12.14.26370421v1)
*Sousa, C. E. M. d.; Silva-Junior, E. J. d.; Carvalho, L. M. d. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370421 v1 · relevance 0.08

- **In one sentence**: A cross-sectional online survey of 319 Brazilian clinicians found that awareness of bacteriophage therapy varied sharply by specialty, and that among aware respondents, willingness to consider it was high but conditional on more clinical evidence, funding, and production infrastructure.
- **In plain words**: This paper looks at how doctors in Brazil feel about using viruses that attack bacteria, called bacteriophages, to treat infections that antibiotics no longer cure. The researchers surveyed 319 clinicians online in 2024 and asked what they knew, whether they would consider the treatment, and what would be needed before it could be used. About half had heard of the approach, mostly infectious disease specialists, and nearly all of those who had heard of it said they would consider it if it were medically appropriate.
- **Why it matters**: Antibiotic resistance is a growing concern, so whether doctors are ready to use alternatives such as phage therapy matters for how it could be adopted. The main limits are that this is a survey of attitudes rather than of patient outcomes, and that the willingness figure applies only to the 167 respondents who were already aware, so it should not be read as national support.
- **Background needed**: - Antimicrobial resistance: bacteria evolve so that common antibiotics stop working, making some infections harder to treat.
- Bacteriophages ("phages"): viruses that infect and kill specific bacteria; they are not active against humans.
- Phage therapy: using such viruses as a medicine; it is still experimental or used under special conditions in most countries.
- Cross-sectional survey: a one-time questionnaire given to a group at a single point in time; it shows associations, not cause and effect.
- Chi-square / Fisher's exact tests: standard statistical tests for comparing proportions between groups.
- Diabetic foot infection: a serious infection in the foot of a person with diabetes, often hard to treat.
- Prosthetic and orthopaedic device infection: infection around implanted joints, plates or other hardware. · level: introductory

<details><summary>Original abstract</summary>

Background: Bacteriophage therapy has gained renewed attention as a potential strategy against antimicrobial-resistant bacterial infections. However, its clinical implementation depends partly on healthcare professionals' awareness and acceptance. Objectives: To assess Brazilian clinicians' awareness and perceptions of bacteriophage therapy and identify perceived requirements for its clinical implementation. Methods: A cross-sectional online survey was conducted among Brazilian clinicians between July and August 2024. The questionnaire assessed professional characteristics, awareness, willingness to consider phage therapy, potential clinical indications, and perceived implementation requirements. Associations were evaluated using chi-square or Fisher's exact tests, as appropriate. Results: Among 319 clinicians from all five geographical regions of Brazil, 167 (52.4%) reported previous awareness of bacteriophage therapy. Awareness was significantly higher among infectious disease specialists than among clinicians from other specialties (96.0% vs 44.2%; P < 0.001). Among previously aware respondents, 166/167 (99.4%) expressed willingness to consider bacteriophage therapy when clinically indicated. The most frequently identified potential indications were diabetic foot infections (51.5%), skin infections (39.5%), and prosthetic and orthopaedic device infections (26.3%). Within this subgroup, additional clinical evidence (76.0%), financial investment (38.3%), and phage-production infrastructure (30.5%) were the leading perceived implementation requirements. Conclusions: Awareness of bacteriophage therapy varied across medical specialties and professional backgrounds. Despite high willingness to consider its clinical use among previously aware respondents, important scientific and organisational requirements were identified. These findings may inform professional education, research priorities, and discussions on the potential integration of phage therapy into healthcare in Brazil.

</details>

### [Improving patient-centered communication and antibiotic use with information sheets for acute respiratory tract infections: study protocol for a pragmatic cluster randomized trial in Danish general practice (INFO-ARTI).](https://www.medrxiv.org/content/10.64898/2026.12.14.26370398v1)
*Eggers-Kaas, L.; Jarboel, D. E.; Mygind, A. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370398 v1 · relevance 0.08

- **In one sentence**: This is a study protocol for a planned pragmatic cluster randomized trial testing whether three patient information sheets on acute respiratory tract infections, used in Danish general practice, reduce antibiotic prescribing at the first consultation and improve patient-centered communication.
- **In plain words**: Doctors often prescribe antibiotics for common infections of the throat, sinuses and airways, even though many of these infections are viral and antibiotics do not help them. This protocol describes a planned study in Denmark where whole general practices would be randomly assigned either to use three printed or digital information sheets for patients or to continue usual care. The study will then compare how often antibiotics are prescribed at the first visit and how the conversations go.
- **Why it matters**: Antibiotic overuse drives antimicrobial resistance, which makes infections harder to treat, so tools that help doctors and patients talk through the risks and benefits of antibiotics are of wide interest. The text is only a protocol, so it reports no results, and whether the sheets change prescribing is not yet known.
- **Background needed**: - Antibiotics kill bacteria but not viruses; many respiratory infections such as colds, sore throats, sinusitis and bronchitis are mostly viral.
- Antimicrobial resistance: bacteria becoming less responsive to antibiotics as they are used, which is why any unnecessary use matters.
- General practice (primary care) in Denmark accounts for about 75% of antibiotic prescriptions, according to the text.
- Patient-centered communication: a consultation style that explores the patient's concerns and shares decisions with them.
- Cluster randomized trial: whole groups (here, general practices) are randomly assigned to an intervention or usual care, rather than individual patients.
- A study protocol is the plan published before the trial runs; it does not contain findings. · level: intermediate

<details><summary>Original abstract</summary>

Abstract Background Facing a post-antibiotic era in which antibiotics will no longer be effective against bacterial infections, identifying strategies to reduce antibiotic use becomes critical, given that any use contributes to the development of antimicrobial resistance. In Denmark, general practice is responsible for about 75% of antibiotic prescriptions, with acute respiratory tract infections (ARTIs) consisting one of the most common indications. Patient-centered communication has shown potential to reduce antibiotic prescribing for ARTIs. To support patient-centered communication, when managing ARTIs, three information sheets have been developed. The information sheets can be used when patients present in general practice with symptoms of acute pharyngotonsillitis, acute rhinosinusitis or acute bronchitis. The primary aim of this project is to assess the impact of introducing three information sheets on the proportion of antibiotics prescribed during the initial consultation for patients presenting with symptoms of ARTI in Danish general practice. Secondary, we aim to evaluate the effects on patient-centered communication. Methods This protocol outlines a pragmatic, two-arm, parallel-group, cluster-randomized trial. Patients will be recruited from Danish general practice, which will be randomized in a 1:1 allocation to either the intervention group, receiving the information sheets, or the control group receiving usual care. Eligible participants are individuals aged [&ge;]18 years who present with symptoms of ARTI in general practice. Discussion The project has the potential to facilitate patient-centered communication regarding the benefits and risks of antibiotic treatment for ARTIs, thereby increasing awareness of the consequences associated with excessive antibiotic use. This may ultimately support healthcare professionals, in collaboration with their patients, in making more informed decisions regarding antibiotics in the future. Trial registration ClinicalTrials.gov: NCT07383350. Registered 01.26.2026. Medical Research Ethics Committee, Denmark: 16-0500-9/16-0500-34. Keywords Acute respiratory tract infections, Antibiotics, General practice, Patient-centered communication, Information sheets.

</details>

## Public and global health

### [Examining the 'last mile of non-institutional deliveries in India: An analysis of state-level trends across three rounds of the National Family Health Survey (NFHS-4 to NFHS-6)](https://www.medrxiv.org/content/10.64898/2026.12.14.26370402v1)
*Ghoshal, R.; Patil, P.; Kaur, J. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.14.26370402 v1 · relevance 0.06

- **In one sentence**: An ecological analysis of three National Family Health Survey rounds (NFHS-4 to NFHS-6) tracking the prevalence of non-institutional (home) deliveries across 34 Indian states and union territories, with attention to slowing declines, rising relative variation, and stable state rankings.
- **In plain words**: India has pushed hard to get women to give birth in health facilities rather than at home. This study looked at survey data from 2015-16 to 2023-24 to see how the share of home births changed in each state and territory. It found the national share fell from about 21% to under 10%, but the drop slowed recently and some states got worse.
- **Why it matters**: Home births are a useful signal of which groups still struggle to reach maternity care, even as national averages improve. The paper suggests that the remaining gaps may need state-specific responses rather than one uniform programme, though its conclusions rest on aggregate state-level data and cannot show why differences exist.
- **Background needed**: - Institutional delivery: giving birth in a hospital or health facility, which India promotes through cash incentives and health infrastructure.
- Non-institutional delivery: birth at home or elsewhere outside a facility.
- National Family Health Survey (NFHS): large, repeated household surveys run in India; this study uses rounds 4, 5 and 6.
- Ecological study: analyses groups (here, states) rather than individual women, so it cannot prove individual-level causes.
- Percentage-point change: the simple difference between two percentages (e.g., 21% to 10% is an 11-point drop).
- Coefficient of variation: a measure of spread relative to the average; a rise means states differ more in proportion to their averages.
- Spearman's rank correlation: a score from -1 to 1 for how similarly states are ordered across two surveys; 0.956 means the ordering barely changed.
- Ecological and aggregate data cannot tell whether the people giving birth at home were the same across rounds. · level: intermediate

<details><summary>Original abstract</summary>

India has made substantial progress in expanding institutional delivery coverage through financial incentives, improvements in healthcare infrastructure and community-based interventions. However, the persistence of non-institutional deliveries, despite several national maternal health programmes, raises questions about residual inequities in access to maternity care. This study examines the magnitude and direction of changes in the prevalence of non-institutional deliveries across Indian states and union territories over the past decade, identifying geographical variations in progress and areas requiring policy and programmatic prioritisation. This ecological study analysed data from three rounds of the National Family Health Survey (NFHS-4, 2015-16; NFHS-5, 2019-21; and NFHS-6, 2023-24), covering 34 geographically comparable states and Union Territories. Descriptive statistics, percentage-point changes, coefficients of variation and Spearmans rank correlations were used to examine changes in the prevalence of non-institutional deliveries, geographical disparities and the consistency of state-level rankings over time. The national prevalence of non-institutional deliveries declined from approximately 21% in NFHS-4 to below 10% in NFHS-6. However, the magnitude and pace of reduction varied considerably across states, with most recording a slower decline between NFHS-5 and NFHS-6. A few states, including Kerala, Rajasthan and Madhya Pradesh, recorded increases in the latest round. Nagaland consistently recorded the highest prevalence of non-institutional deliveries across all three rounds (67.0%, 54.3% and 37.8%), while Arunachal Pradesh achieved the largest overall reduction of 36 percentage points. The equal-state mean prevalence declined from 18.5% to 8.1%. Although absolute geographical variation narrowed, relative variation increased, with the coefficient of variation rising from 83.6% to 110.2%. Relative state rankings remained remarkably consistent across survey rounds (Spearmans {rho}=0.956 between NFHS-4 and NFHS-6), indicating the persistence of relative geographical disparities despite substantial improvements in overall coverage. The slowing pace of reduction and the persistence of geographical disparities suggest that the last mile of institutional delivery coverage presents a potentially different and more complex public health challenge than that addressed by earlier coverage expansion efforts. Non-institutional deliveries should be considered a potential marker of residual inequity, requiring geographically differentiated, integrated and context-responsive interventions rather than a uniform programme response. Policy priorities include reassessing the adequacy of existing maternal health schemes, allocating resources proportionate to disadvantage, strengthening functional service provision and financial protection, and ensuring respectful and culturally acceptable maternity care. Progress towards universal institutional delivery coverage must be assessed not only through aggregate improvements in service utilisation but also through reductions in persistent inequities in access to safe, quality maternity care, while respecting womens agency and informed choices to not access the institutional for a delivery.

</details>

### [Estimated Impact of Medicaid Work Requirements on Overdose Deaths and Costs: A Simulation Modeling Study](https://www.medrxiv.org/content/10.64898/2026.12.14.26370435v1)
*Chatterjee, A.; Zwick, H.; Vititow, J. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.14.26370435 v1 · relevance 0.06

- **In one sentence**: A state-transition simulation model estimating how federal Medicaid work requirements could change time on opioid use disorder medications, fatal overdoses, and health and carceral costs in Massachusetts, Kentucky, and exploratory national scenarios.
- **In plain words**: Medicaid is the US public health insurance program for low-income people, and some states may require enrollees to work or meet similar activity rules to keep coverage. This study used a computer simulation of people who use opioids and are on Medicaid to estimate what happens to their medication treatment, overdose deaths, and costs if such requirements take effect. The authors report that over five years, the model projects fewer months on opioid treatment medications and more overdose deaths than a scenario without the requirements, with costs also rising.
- **Why it matters**: Medicaid is the largest single payer for medications for opioid use disorder, so changes to enrollment rules could affect overdose deaths directly. The findings are model projections rather than observed outcomes, so they depend on the assumptions built into the simulation; the abstract also notes limited high-quality data for other states.
- **Background needed**: - Medicaid: a joint federal-state US health insurance program for people with low incomes.
- Work requirements: rules that would require enrollees to work or do qualifying activities to keep coverage, with exemptions for some people.
- Opioid use disorder (OUD): a medical condition involving problematic opioid use; medications for OUD (MOUD), such as buprenorphine or methadone, reduce overdose risk.
- Simulation modeling: a computer model that projects outcomes over time by moving simulated people between health states, using assumed rates.
- Sensitivity analysis: rerunning the model with different assumptions to see how much the results change.
- Carceral costs: costs related to incarceration and the justice system. · level: intermediate

<details><summary>Original abstract</summary>

Question: How will Medicaid work requirements affect access to medications for opioid use disorder, overdose deaths, and costs? Findings: In the first year after work requirement implementation, a simulation model predicted a 20% decrease in person-time on medications and 2,147 additional overdose deaths among Medicaid enrollees, compared to a modeled scenario without work requirements. Modeled costs were 2% higher. In sensitivity analyses, states could reduce but not eliminate excess overdose deaths and costs under work requirements. Meaning: States and health systems should pursue strategies to support Medicaid enrollment to mitigate projected increases in overdose deaths and costs resulting from work requirements. Abstract (299/350) Importance: Overdose contributes substantially to mortality in the US, though medications for Opioid Use Disorder decrease overdose death risk. Medicaid is the largest single payer of coverage for individuals on medications for Opioid Use Disorder (MOUD). Work requirements for Medicaid coverage and associated coverage losses may decrease access to medications for Opioid Use Disorder access. Objective: To estimate the impact of Medicaid work requirements on overdose mortality and health care and carceral costs. Design: Population-based state-transition simulation modeling Setting: United States (n=1,939,088), Massachusetts (n=95,827), Kentucky (n=78,150) Participants: Population using opioids and enrolled in Medicaid as of January 2026. Interventions: We modeled two scenarios: (1) No work requirements and (2) implementation of federal work requirements. We included sensitivity analyses across a range of coverage loss scenarios. Measurements: Person-time on MOUD, fatal overdoses, and healthcare costs over 1- and 5-year time horizons. Results Over five years of work requirements in Massachusetts, we projected a 43.6% decline in time on MOUD, 1,009 additional fatal overdoses (+18.6%) and $237 million in additional costs (+2.5%). In Kentucky, we estimated a 31.8% decline in time on MOUD, 409 additional fatal overdoses (+8.9%), and $91 million in additional costs (+1.1%). In exploratory national analyses, we estimated a 30.3% decline in time on MOUD, 15,618 additional fatal overdoses (+12.4%), and $1.7 billion in additional costs (+0.9%). Improved state-level exemption verification to reduce coverage loss is projected to mitigate mortality increases, but mortality and costs were higher under work requirements in all modeled scenarios. Limitations: A lack of high-quality data for additional states and jurisdictions Conclusions: Medicaid work requirements will likely increase overdose deaths and societal costs of the opioid use epidemic. States can mitigate those impacts by making it easier for eligible individuals with OUD to qualify for exemptions to work requirements. Funding: National Institutes of Health

</details>

## Psychiatry and neurology

### [Aperiodic neural activity predicts the effect of dopaminergic medication on Parkinson's disease symptom laterality](https://www.medrxiv.org/content/10.64898/2026.12.14.26370410v1)
*Amato, L. G.; Angiolelli, M.; Gallo, E. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.14.26370410 v1 · relevance 0.16

- **In one sentence**: In 20 Parkinson's patients scanned with resting MEG both on and off dopaminergic medication, the authors report that directional asymmetry in aperiodic neural activity, measured via avalanche transition matrices, tracks symptom laterality and predicts medication-induced change in it.
- **In plain words**: Parkinson's disease often affects one side of the body more than the other, and it is unclear what brain activity underlies that one-sidedness or how medication changes it. This study recorded resting brain magnetic activity from 20 patients, once with their medication and once without, and looked at how "bursts" of activity tend to travel between brain regions. The authors report that the direction of this travel, measured as an asymmetry, related to symptom severity and imbalance between the two sides, and that changes in it under medication predicted how the medication shifted symptom laterality, with 88% accuracy.</plain>
<parameter name="why">If replicated, a measure from resting brain recordings that tracks side-specific symptoms and treatment response could help characterize individual patients. The text alone does not show how the 88% accuracy was validated, whether it was tested on held-out data, or how well it generalizes to other cohorts, so its practical value is uncertain.</why>
<parameter name="background">- Parkinson's disease: a neurological condition involving loss of dopamine-producing cells, causing movement symptoms such as tremor and stiffness; symptoms often start on one side of the body.
- Dopaminergic medication: drugs such as levodopa that raise dopamine levels; "ON" and "OFF" refer to whether a patient has taken them.
- MEG (magnetoencephalography): a method that measures the tiny magnetic fields produced by brain activity, recorded here while patients rest.
- Aperiodic activity: the background, non-rhythmic part of brain signals, as opposed to clear oscillations such as alpha waves.
- Neuronal avalanches: cascades of brief bursts of activity spreading through brain networks; an avalanche transition matrix records the likelihood of bursts moving from one region to another.
- Asymmetry: a measure of whether propagation is stronger in one direction than the reverse.
- Correlation (rho): a statistic from -1 to 1 showing how closely two measures move together; p-values indicate how unlikely such a result is by chance.</why>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Motor-symptom laterality is a defining clinical feature of Parkinson's disease, yet its neurophysiological basis and its reconfiguration by dopaminergic treatment remain poorly characterized. Here we quantify intra- and interhemispheric imbalances in the aperiodic components of resting-state MEG recordings, acquired from 20 patients with Parkinson's disease under both ON and OFF dopaminergic medication. The directional propagation bias of aperiodic neural activity was measured as the asymmetric component of Avalanche Transition Matrices (ATMs). We show that intrahemispheric ATM propagation asymmetry across subcortical and cortical connections correlates with contralateral symptom intensity (rho = 0.75, p < 0.0001), while interhemispheric asymmetry correlates with symptom laterality (i.e., right-left symptom imbalance: rho = 0.62, p < 0.0001). Moreover, medication-induced changes in ATM asymmetry between left occipital and right frontal regions predicted how medication impacted symptom laterality with 88% accuracy. These results demonstrate that ATM asymmetry encodes individual-level predictive information about symptom lateralization and dopaminergic treatment response.

</details>

### [When Breathing Loses Its Rhythm: Exercise Unmasks Ventilatory Instability After Stroke](https://www.medrxiv.org/content/10.64898/2026.12.11.26370289v1)
*Engler, A.; Vidoni, E. D.; Vetter, E. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370289 v1 · relevance 0.13

- **In one sentence**: In a secondary analysis of baseline treadmill tests from 48 people with chronic stroke, 33% showed oscillatory breathing during exercise (8 intermediate, 8 meeting the exercise oscillatory ventilation pattern), without documented heart failure.
- **In plain words**: Some people who have had a stroke showed a rhythm problem in their breathing while exercising on a treadmill: breaths swung up and down in a repeating, unstable pattern. This was seen in about one in three of the 48 stroke survivors studied, and it was linked with more brain damage in the outer layer of the brain and with shorter walking distances. The study only looked at patterns in existing test data, so it shows an association rather than a cause.
- **Why it matters**: This pattern is known as a warning sign in heart failure, so finding it after stroke, where heart failure was not documented, suggests stroke itself may disturb breathing control. Whether this matters for exercise tolerance and rehabilitation is still an open question that the authors say needs further study.
- **Background needed**: - Breathing during exercise is normally steady, with each breath depth and rate changing smoothly with effort.
- Oscillatory breathing means the breathing rhythm swings in a repeating cycle; it is a sign of unstable control of breathing.
- Exercise oscillatory ventilation (EOV) is the more pronounced form of this pattern, previously studied mainly in heart failure, where it predicts worse outcomes.
- Breath-by-breath data are measurements of the air a person exhales and inhales for each breath during a test.
- The stroke participants came from a multicenter randomized clinical trial, and this paper is a secondary analysis of their starting (baseline) tests.
- Ratings were made by three investigators working independently, with agreement by at least two needed for classification. The sample is small and descriptive, with no statistical comparisons reported in the summary.
- The text reports two deaths among four participants with EOV at one site, but does not explain their cause or link it to the breathing pattern. · level: research-level

<details><summary>Original abstract</summary>

Background: Exercise oscillatory ventilation (EOV) is a manifestation of ventilatory instability associated with adverse clinical outcomes in heart failure. Clinical and preclinical evidence suggests that stroke can disrupt respiratory regulation. However, the temporal characteristics of ventilation during exercise after stroke remain poorly understood. We sought to identify and characterize patterns of oscillatory breathing (OB) during exercise after stroke and describe accompanying clinical, physiological, and functional characteristics. Methods: This secondary analysis included raw breath-by-breath data from baseline graded exercise testing in 48 individuals with chronic stroke enrolled in a multicenter randomized clinical trial. Three investigators, blinded to one another's ratings, independently evaluated ventilatory tracings obtained during symptom-limited graded treadmill exercise testing. Ventilatory patterns were classified as no OB, intermediate OB, or EOV based on agreement between at least two investigators. Characteristics across groups were examined using descriptive statistics. Results: OB was identified in 16 participants (33.3%), including 8 with intermediate OB and 8 with EOV. No participants had documented heart failure. Among participants with available lesion location data (n=45), cortical involvement was more frequent in those with OB than without OB (80.0% versus 36.7%). Peak oxygen uptake and peak ventilatory measures were generally comparable, but participants with EOV exhibited poor ventilatory efficiency, while those with intermediate OB and EOV demonstrated lower mean walking capacity than those without OB. At one site, deaths occurred in 2 of 4 participants with EOV. Conclusions: Oscillatory breathing during exercise was identified in one-third of individuals with chronic stroke, including ventilatory patterns consistent with EOV in the absence of documented heart failure. These findings extend preclinical observations of respiratory dysfunction after stroke to the clinical exercise setting. Whether ventilatory instability represents an underrecognized consequence of neurological injury with implications for exercise tolerance, stroke rehabilitation, and walking function warrants further investigation.

</details>

## Oncology

### [Integrated genomic and transcriptomic profiling of advanced early-onset colorectal cancer](https://www.medrxiv.org/content/10.64898/2026.12.14.26369294v1)
*Zuljan, E.; Alampalli, S. V.; Serbetci, O. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.14.26369294 v1 · relevance 0.07

- **In one sentence**: Genomic and transcriptomic profiling of advanced early-onset (under-50) sporadic colorectal cancers compared against late-onset cases across several sequencing cohorts, reporting few overall differences but distinct TP53 clonality, chromosome 17 loss timing, ploidy, HRD and WGD patterns.
- **In plain words**: Bowel cancer is being diagnosed more often in people under 50, and the causes are not well understood. This study looked at the genetic and gene-activity profiles of tumours from younger patients with advanced disease and compared them with tumours from older patients. Most profiles looked similar, but younger patients' tumours differed in how and when certain key changes, especially in the TP53 gene, appeared.
- **Why it matters**: Early-onset bowel cancer is a growing concern in wealthy countries, and this paper suggests that the differences may lie in the timing of genetic events rather than in the major mutations. Whether these timing differences matter for causes or treatment is not shown in the text and would need further work.
- **Background needed**: - Colorectal cancer: cancer of the colon or rectum (large bowel).
- Early-onset: diagnosed at a young age (here, adults under about 50); late-onset is the usual older group.
- Sporadic: arising from acquired changes during life, not inherited syndromes; this cohort was almost entirely sporadic.
- Sequencing (RNA, exome, genome): reading DNA or RNA to list mutations or measure gene activity.
- MSS (microsatellite stable): tumours without the DNA repair defect that marks a distinct subgroup.
- Consensus molecular subtypes: a standard grouping of colorectal tumours by gene-activity pattern.
- Mutational signatures: patterns of DNA changes that hint at what damaged the DNA (e.g., ageing, reactive oxygen species).
- Clonality / subclonal: whether a mutation is present in all tumour cells or only some.
- Ploidy, copy number, whole-genome duplication (WGD): how many copies of chromosomes a cell carries and whether the whole genome doubled.
- Homologous recombination deficiency (HRD): a weakness in a DNA repair pathway that can affect treatment response. · level: research-level

<details><summary>Original abstract</summary>

Background: Incidence rates of sporadic colorectal cancer in young adults (early-onset, EO-CRC) are rising in high-income countries. The underlying causes and molecular profiles of EO-CRC remain insufficiently defined. Methods: We analyzed RNA-sequencing and whole-exome or whole-genome sequencing data in a large cohort of recurrent/metastatic, early-onset and almost exclusively sporadic colorectal cancer patients enrolled in a national precision oncology program (NCT/DKTK MASTER). Three published CRC sequencing cohorts (n=569, n=1063, n=1099) were used to compare the molecular landscape of EO-CRC (n=169) with late-onset colorectal cancer (LO-CRC, n=1681). Results: No major differences between MSS-EO-CRC and MSS-LO-CRC were observed with regards to mutational profiles, tumor mutational burden, copy number alterations and gene expression profiles, including consensus molecular subtypes. Mutational signatures revealed a prevalence in mutational signatures related to ageing and damage by ROS in both EO-CR and LO-CRC cohort, while other signatures such as SBS8, SBS17 and SBS93 were enriched in EO-CRC. In-depth analyses revealed distinct clonality patterns in TP53 mutations, with more frequent subclonal TP53 mutations in LO-CRC and more clonal TP53 mutations in EO-CRC. Similarly, the loss of chromosome 17, including TP53, appeared to be a preferentially early event in EO-CRC. Furthermore, significantly higher ploidy and a higher proportion of homologous recombination deficiency (HRD)-positive and whole-genome duplication (WGD)-positive tumors were observed in EO-CRC.

</details>

### [Integrated Systemic Inflammatory, Oxidative Stress, Lipid, Renal and Hepatic Biomarker Alterations in Nigerian Patients with Primary Lung Cancer: A Pilot Case-Control Study](https://www.medrxiv.org/content/10.64898/2026.12.13.26370374v1)
*Erinwusi, B. D.; Kayode, O.; Egwuenu, C. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.13.26370374 v1 · relevance 0.06

- **In one sentence**: A pilot case-control study measuring several blood markers of inflammation, oxidative stress, lipids, kidney and liver function in Nigerian primary lung cancer patients compared with controls.
- **In plain words**: Lung cancer is becoming more common in sub-Saharan Africa, but little is known about how it affects the whole body there. The researchers took blood tests that reflect inflammation, cell damage, fats, and how well the kidneys and liver are working, and compared patients with a group without the disease. They report that the patients showed several signs of imbalance, including abnormal inflammation, cell stress, and signs of strain on vital organs.
- **Why it matters**: The text suggests lung cancer may affect the body beyond the lungs, which could support broader monitoring of patients. Because it is a small pilot study, the findings are best treated as preliminary; the text does not show how well these markers predict outcomes or guide treatment.
- **Background needed**: - Primary lung cancer: cancer that starts in the lungs, as opposed to spreading there from elsewhere.
- Case-control study: compares people who have a disease (cases) with similar people who do not (controls).
- Pilot study: a small, early study used to test methods and gather preliminary data, not to give firm conclusions.
- Systemic inflammation: a body-wide immune response that can be measured with blood markers.
- Oxidative stress: an imbalance between harmful reactive molecules and the body's defenses against them.
- Lipid markers: blood measures of fats such as cholesterol.
- Renal and hepatic markers: blood measures of kidney and liver function. · level: intermediate

<details><summary>Original abstract</summary>

Lung cancer cases are rising in Sub-Saharan Africa, yet there is a major gap in understanding how this disease affects the overall body chemistry in African patients. This study investigated the systemic impact of lung cancer by simultaneously assessing multiple blood markers related to inflammation, tissue damage, and organ function in Nigerian patients. Though a pilot study, the findings revealed that lung cancer triggers multiple bodily imbalances, including abnormal inflammatory responses, tissue stress, and critical dysfunction in vital organs. This research impacts the wider medical community by showing that lung cancer is a multi-system disease rather than just a localized lung issue. These insights could help clinicians in low-resource regions develop better, more accessible blood tests to monitor patient health and improve treatment strategies.

</details>

## Health informatics and medical AI

### [Large Language Models for Statistical Analysis in Electronic Health Record-Based Real-World Evidence Generation](https://www.medrxiv.org/content/10.64898/2026.12.11.26370269v1)
*Liu, L.; Su, E.; Wu, X. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.11.26370269 v1 · relevance 0.15

- **In one sentence**: The paper introduces BioStatLLM, a structured zero-shot prompting framework that guides large language models through statistical analysis of EHR-derived real-world evidence, evaluated on 20 MIMIC-IV questions using a manually scored rubric for reproducibility, statistical rigor, and communication.
- **In plain words**: Hospitals keep large electronic health record databases, and researchers want to turn them into evidence about treatments, but the statistical analysis takes skilled effort. This paper tests whether a carefully structured prompt can get a general AI language model to write complete, step-by-step analysis files for such questions. The framework did better than a baseline model on statistical rigor and clear communication, but it did worse on reproducibility, meaning the analysis files were less reliably runnable and repeatable.
- **Why it matters**: Automating analysis of health records could speed up real-world evidence work, so the trade-off matters for anyone judging whether AI can be trusted in that role. The text is limited to a small set of 20 questions and a manual rubric, so it shows a promising direction rather than a settled capability.
- **Background needed**: - Electronic health records (EHRs): digital patient records collected during routine care.
- Real-world evidence (RWE): findings drawn from everyday clinical data rather than only from controlled trials.
- MIMIC-IV: a publicly available de-identified hospital database used for research.
- Large language model (LLM): an AI system trained on text that can generate code and written answers.
- Zero-shot prompting: asking a model to perform a task with instructions only, without example solutions.
- R Markdown: a document format that combines R code, its results, and written text, so an analysis can be rerun and read together.
- Reproducibility: whether someone else can rerun the code and get the same results.
- Statistical rigor: whether the choice of methods, checks of assumptions, and uncertainty estimates are sound. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) have the potential to automate statistical analysis for real-world evidence (RWE) generation from electronic health records. We developed BioStatLLM, a structured zero-shot prompting framework designed to guide LLMs through statistical method selection, assumption evaluation, effect estimation, uncertainty quantification, visualization, and interpretation. We evaluated BioStatLLM against a baseline LLM on 20 clinically grounded statistical questions derived from the MIMIC-IV dataset on generating complete R Markdown analysis files. We knitted the R Markdown files and manually evaluated using a prespecified 130-point rubric covering reproducibility, statistical rigor, and communication. Results show that BioStatLLM outperformed the baseline LLM on all questions on statistical rigor and communication while underperforming on reproducibility. These findings demonstrate that BioStatLLM can substantially improve the rigor and transparency of LLM-generated statistical analyses for EHR-based RWE generation, while highlighting the need to jointly optimize executable reproducibility for reliable end-to-end automation.

</details>

### [Geometric Signatures in Electronic Health Records Reveal Undiagnosed Hypermobile Ehlers-Danlos Syndrome](https://www.medrxiv.org/content/10.64898/2026.12.14.26370425v1)
*Kauffman, J.; Gelman, S.; Van Vleck, T. T. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.14.26370425 v1 · relevance 0.11

- **In one sentence**: A health-system study models hypermobile Ehlers-Danlos syndrome (hEDS) across whole electronic health records, estimating its true prevalence and the share of cases that remain undiagnosed.
- **In plain words**: Hypermobile Ehlers-Danlos syndrome is an inherited condition affecting connective tissue, with loose joints, chronic pain and symptoms across many body systems, and it has no simple diagnostic test. Because published counts of diagnosed cases vary about tenfold, the authors asked how many people actually have it. They used patient records from a large health system, a sample of about 275,000 patients, to estimate how many people have the condition whether or not they carry a diagnosis.
- **Why it matters**: The authors estimate about 0.37% of people nationally have hEDS, roughly 1 in 270, with only about a third diagnosed, which if correct would mean diagnosed counts understate the condition about threefold. This bears on clinical practice, research funding and resource planning, though the estimate rests on a model and a modest chart review, so it should be read as a well-supported estimate rather than settled fact.
- **Background needed**: - Ehlers-Danlos syndromes are a group of inherited disorders of connective tissue, the material that supports joints, skin and organs.
- Hypermobile type (hEDS) is diagnosed mainly from clinical signs and history; no genetic or lab test is currently used to confirm it.
- Prevalence means the share of a population that has a condition at a given time.
- Electronic health records (EHRs) are digital medical charts; the study represents each patient's whole record as numerical data learned without using diagnosis labels.
- The model estimates both how many patients have hEDS and how likely each affected patient is to receive a diagnosis.
- Chart review means clinicians manually checking records to confirm whether the model's flagged cases are real; here 4 of 10 sampled flagged charts were confirmed, close to the 3.7 the model predicted.
- Credible interval is the Bayesian analogue of a confidence interval: the range where the true value probably lies given the model. · level: research-level

<details><summary>Original abstract</summary>

Prevalence estimates for conditions without a diagnostic test rest on diagnosed counts, which are biased by variable recognition. For hypermobile Ehlers-Danlos syndrome (hEDS), an inherited connective tissue disorder that manifests with musculoskeletal instability, chronic pain and numerous systemic symptoms spread across organ systems and years, published diagnosed prevalences range tenfold. In a probability sample of 275,000 of 1.4 million health-system patients, we modeled hEDS, its mimics and the patient background as distributions over whole-record representations learned without diagnoses, jointly with each affected patient's probability of diagnosis. Among undiagnosed patients the model flagged, chart review confirmed hEDS in 4 of 10 sampled charts, against 3.7 predicted by the model. Prevalence was 0.38% in the health system (95% credible interval 0.33% to 0.44%) and, combined with published data, 0.37% nationally (0.32% to 0.43%): about 1 in 270 people, or 1.3 million in the United States, of whom 34% are diagnosed. Diagnosed counts thus understate hEDS about threefold. Recognition of hEDS as a relatively common yet substantially underdiagnosed condition has important implications for clinical practice, research investment, and healthcare resource allocation.

</details>

## Econometrics and applied economics

### [Generic Identification of Finite Luce Mixtures from Menu Variation](https://arxiv.org/abs/2612.24954)
*Elchin Suleymanov* · `econ.TH` · arXiv:2612.24954v1 · relevance 0.12

- **In one sentence**: The paper shows that finite mixtures of Luce (logit-type) choice rules, with unknown utilities and weights, can be generically identified from aggregate choice probabilities over menus when the number of alternatives is large relative to the number of types, and gives a constructive recovery procedure.
- **In plain words**: This paper asks whether we can work out how a mixed population of decision-makers chooses, using only overall choice shares. Imagine many people picking from different sets of options, but we only see the percentages choosing each option, not each person's preferences. The author shows that, when there are enough options relative to the number of distinct decision-making types, the underlying preferences and the share of each type can be recovered from such data for almost all preference values, and gives a step-by-step procedure to do so.
- **Why it matters**: Mixed populations are a common worry in demand and discrete-choice analysis, because aggregate data can hide heterogeneity across people. The result matters for whether such models can be credibly estimated from market-level data, though the text itself does not discuss applications or empirical performance.
- **Background needed**: - Luce rule: a standard model where the chance of picking an option is its utility-based weight divided by the sum of weights across the menu (a logit-style rule).
- Menu: a set of alternatives offered to a chooser.
- Finite mixture: the population is a weighted blend of a finite number of types, each with its own utilities.
- Identification: whether the data uniquely determine the unknown utilities and weights.
- Generic: holds for almost all parameter values, excluding a set of exceptions of measure zero.
- Aggregate choice probabilities: the overall share of the population choosing each option on each menu. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the identification of finite mixtures of Luce rules from aggregate choice data. I consider a population of agents that consists of finitely many types with unknown utilities and unknown weights. An analyst observes only the aggregate choice probabilities of this population on a collection of menus. I show that, as long as the number of alternatives is large enough relative to the number of types, the model is identified for generic utilities and every strictly positive weight vector. The proof is constructive and provides a procedure that recovers the utilities and the weights from the data.

</details>

### [Useful, Ubiquitous, Uneven: Findings from Google's AI & Economy ATLAS 2.0](https://arxiv.org/abs/2612.24667)
*Rossi Abi-Rafeh, Guillaume Aimard, Yiyuan Chen et al.* · `econ.GN` · arXiv:2612.24667v1 · relevance 0.10

- **In one sentence**: A large-scale descriptive study of 60 million de-identified Google AI interactions across 151 countries, measuring how broadly and how deeply AI is used at work, at home, across countries and regions, and for adult learning.
- **In plain words**: The paper asks how widely and how deeply people are actually using AI tools like chatbots, and for what. The authors looked at 60 million anonymized interactions with Google's Gemini app, Google AI Mode and Gemini API from 151 countries. They report that AI use is spread widely but shallowly: it touches most jobs, yet rarely covers most of any one job's tasks.
- **Why it matters**: The study gives a large, data-based picture of how AI is being adopted across jobs, countries and age groups, which matters for debates about productivity and inequality. It is a single company's usage data, so the findings describe users of Google's products rather than the whole economy, and the text does not show how well they generalise.
- **Background needed**: - Usage data: records of how people interact with an AI product, here anonymized and aggregated.
- O*NET: a US government database that breaks jobs into detailed work activities (2,083 in total here).
- Reach vs. depth: reach is how many people use AI per capita; depth is how much each user uses it.
- Per capita: scaled per person in a population, so countries of different sizes can be compared.
- Subnational: differences within a country, such as urban versus rural areas.
- Self-directed learning: learning on one's own, not through formal courses or schools.
- This is a follow-up to an earlier version (ATLAS 1.0), which the paper says was about a quarter of this size. · level: intermediate

<details><summary>Original abstract</summary>

This paper presents Google's AI & Economy ATLAS 2.0 (Activity, Task, Landscape, and Adoption Study). Using privacy-preserving methods, we analyze 60 million de-identified interactions, four times the scale of ATLAS 1.0, from the Gemini App, Google AI Mode, and Gemini API across 151 countries. We find that AI diffusion remains broad but shallow: at work, AI touches most jobs, but rarely most of a job. Just 250 of 2,083 O*NET detailed work activities generate 73% of work-related AI usage. They appear in 78% of occupations, yet cover at least half of a job's activities in only 11% of jobs. Nine in ten consumer conversations happen outside work, with growing productive household use. We also present new findings on international and subnational diffusion, and on the use of AI for adult learning. Over 90% of cross-country differences in conversational AI usage per capita reflect weekly users per capita (AI reach), rather than conversations per user (AI depth). Controlling for Internet access reduces the AI reach gap between the top and bottom 20% of countries from 26x to 7x. Globally, young adults aged 18-34 adopt AI at twice the per capita rate of adults aged 45-64, and up to more than three times the rate in lower-adoption countries. Within the US and Europe, subnational gaps in AI reach are smaller: urban areas average 1.3 to 1.7x as many weekly users per capita as rural areas, and work-related AI usage mirrors local economic activity. Finally, over 70% of US adult learning and education queries involve self-directed learning rather than formal coursework, particularly around languages and history.

</details>

## Economic theory

### [Inefficiency and Redistribution in a Partial-Information Relative-Performance Portfolio Game](https://arxiv.org/abs/2612.24148)
*Aditya Chouhan, Thirumulanathan D* · `q-fin.MF` · arXiv:2612.24148v1 · relevance 0.10

- **In one sentence**: A partial-information relative-performance portfolio game among finitely many managers hired by a fund of funds, showing their equilibrium is inefficient and characterizing the best budget-balanced linear contract, with learning entering through a single ratio s that satisfies s ≤ 1.
- **In plain words**: The paper studies a fund that hands its money to several investment managers who each try to beat their peers while learning the stock's hidden expected return from its prices. The authors show the managers' outcome is not efficient, because each manager ignores how her trades affect the others. They then study simple sharing contracts the fund can use to redistribute terminal wealth, and find that the best contract has a closed form and that learning can make a contract that would otherwise be best actually worse than no contract.
- **Why it matters**: It connects portfolio theory, contract design and learning under strategic interaction, and it reports that a learning effect can reverse the usefulness of an incentive contract. The text does not show how widely these results apply beyond the calibrated market it describes, so the broader significance is uncertain.
- **Background needed**: - Mean-variance portfolio selection: choosing holdings by trading off expected gain against variance of outcome.
- Relative performance criteria: each manager is judged against the average of her peers, not only on absolute returns.
- Nash-type equilibrium in a game: each manager's strategy is best given the others' strategies.
- Learning from prices: the unknown expected return is inferred from observed price movements, with a filter-like updating.
- Budget-balanced linear contract: a rule that reallocates terminal wealth among managers so the total is unchanged, with payments linear in outcomes.
- Relative entropy (Kullback-Leibler divergence): a measure of how one probability distribution differs from another; the paper's bound s ≤ 1 relies on a comparison of this quantity for Gaussian channels.
- Gaussian channel: a noisy signal model where the noise is normally distributed. · level: research-level

<details><summary>Original abstract</summary>

This paper considers a fund of funds that delegates its capital to finitely many managers. As in Huang and Sun (2026), the managers perform mean-variance portfolio selection under relative performance criteria, and they learn the unobserved expected return of the stock from prices. We first show that their equilibrium is inefficient: when a manager weighs the peer average differently in the mean and in the variance of her criterion, her trading affects the other managers' criteria, an effect she ignores. The fund of funds cannot trade for the managers, but it can share their terminal wealth through budget-balanced linear contracts. The equilibrium induced by any such contract keeps the Huang-Sun form and is unique in a natural class; a contract acts only through the share of manager's own wealth which she keeps, and the best contract has a closed form. Learning enters only through one number $s$, the ratio of the mean to the variance of the gain from the equilibrium trading, which multiplies the target of the contract. We show that $s\leq 1$ by proving a general fact about Gaussian channels: when the signal is bounded and independent of the noise, the relative entropy of the noise with respect to the output is at most the reverse one. By lowering the target, learning can reverse how the contract treats a manager, and the contract that would be best with nothing to learn can then be worse than no contract. Because $s$ changes as the managers learn, the best contract is also a commitment. Both effects appear in a calibrated market.

</details>

### [Non-median outcomes in the subgame perfect equilibria of a model of sequential electoral competition: counterexamples to a conjecture](https://arxiv.org/abs/2612.23214)
*Jos\'e Correa (Universidad de Chile), Martin J. Osborne (University of Toronto)* · `econ.TH` · arXiv:2612.23214v1 · relevance 0.05

- **In one sentence**: This paper shows by explicit counterexamples that Osborne's mid-1980s conjecture about subgame perfect equilibria in a sequential-entry model of one-dimensional electoral competition is false, both in its strong form (four players) and in its weaker existence form (five players).
- **In plain words**: The paper looks at a game-theory model where political candidates enter a race one after another, and voters are spread along a single left-right line. Osborne had suggested that, under the most reasonable play, only the first and last candidates enter, and both pick the median voter's position. The authors show this is not always true by building small examples with four and five candidates where other outcomes can occur.
- **Why it matters**: It matters because it corrects a conjecture that had guided thinking about why candidates converge to the middle in sequential elections. The text only gives the counterexamples; it does not say how widely these cases matter in practice, so the wider implications remain unclear from this text alone.
- **Background needed**: - Median voter: the voter whose preferred position splits the electorate in half; a standard benchmark in voting theory.
- Sequential entry game: players decide one after another whether to enter, with later players seeing earlier choices.
- Subgame perfect equilibrium: a solution concept requiring that each player's choice is optimal at every point of the game, not just on the path actually played.
- Conjecture: a claimed general pattern that has not been proven; a counterexample shows it fails in at least one case.
- Counterexample: a specific case that disproves a general claim. · level: research-level

<details><summary>Original abstract</summary>

In the mid-1980s, Osborne conjectured that in every subgame perfect equilibrium of an extensive game that models sequential entry into a one-dimensional electoral competition, only the first and the last players enter, both at the median of the distribution of the voters' favorite positions. We provide an example with four players that shows that the conjecture is false, and an example with five players that shows that the weaker conjecture that the game has such a subgame perfect equilibrium is also false.

</details>

## Game theory and algorithmic economics

### [Computing thin flows in dynamic equilibria via linear exchange markets](https://arxiv.org/abs/2612.24912)
*Roberto Cominetti, Jos\'e Correa, Andr\'es Cristi et al.* · `cs.GT` · arXiv:2612.24912v1 · relevance 0.07

- **In one sentence**: The note gives a strongly polynomial algorithm for computing a thin flow with resetting in the fluid queueing model of dynamic traffic, by reducing it to a linear exchange market.
- **In plain words**: The paper is about modeling traffic that builds up queues over time, where drivers pick the route that is quickest given the delays others cause. Equilibria in this model change in stages, and each stage needs a specific kind of flow to be computed. The author shows that this flow can be found by a step-by-step procedure whose running time grows steadily with problem size, by translating the problem into a standard market-pricing problem.
- **Why it matters**: Computing equilibria in dynamic traffic is a repeated subroutine, so a reliable efficient method for this step matters for that setting. The text does not say how it compares with earlier methods or what other applications it has, so its wider significance is unclear from this note alone.</ddescription>
<parameter name="background">- Dynamic traffic / fluid queueing model: traffic treated as a continuous flow, with queues forming on congested roads over time.
- Dynamic equilibrium: a state where every user's chosen route is a fastest one given the delays the overall flow creates.
- Thin flow: a flow that routes traffic along shortest-type paths in a way that fits the current stage of the equilibrium; here it is adjusted by "resetting."
- Strongly polynomial algorithm: a procedure whose number of steps grows as a polynomial in the input size, independent of the numbers' magnitudes.
- Linear exchange market: an economic model where goods are traded at prices that balance supply and demand, with linear utilities.
- Reduction: solving one problem by translating it into another problem with a known solution method.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

In the fluid queueing model of dynamic traffic, an equilibrium (where each user's chosen route is quickest, given the queueing delays induced by the overall flow) evolves in a sequence of linear phases. In each phase, the direction of the equilibrium is the solution of a thin flow with resetting, so computing equilibria reduces to repeatedly computing thin flows. This note describes a strongly polynomial algorithm for computing a thin flow with resetting via a (simple in hindsight) reduction to linear exchange markets. The reduction was obtained by Fable 5.2 and Astra 6.2.

</details>

### [When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators](https://arxiv.org/abs/2612.24649)
*Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd et al.* · `cs.CL` · arXiv:2612.24649v1 · relevance 0.06

- **In one sentence**: The paper uses Bayesian model selection over computational Theory-of-Mind agents (ToM0, ToM1, ToM2) to classify the recursive opponent-modeling profile of LLM negotiators in the Colored Trails mixed-motive game, and links those profiles to differences in negotiated outcomes.
- **In plain words**: When AI language models negotiate on someone's behalf, different models may end up getting better or worse deals. This paper asks whether those differences can be explained by how each model acts toward its opponent, specifically whether its moves look like it is reasoning about what the other side wants and how it will respond. The authors fit simple reference strategies to each model's moves in a trading game and report that Gemini-2.5-Pro's behavior is best described by a second-order version of this reasoning, while GPT-OSS and Claude-Sonnet-4.6 fit a first-order version, and that Gemini did better in the game's tests.
- **Why it matters**: Choosing which AI model negotiates for you could affect who gets the better share, so a way to predict that from observed behavior is practically relevant. The link between measurable opponent-modeling profiles and bargaining outcomes is a potentially useful idea, but the text reports results from one controlled game and a limited set of models, so how far it generalizes to real negotiations is unclear.
- **Background needed**: - Theory of Mind (ToM): the ability to model what others believe, want, and will do. Here it is judged by behavior, not by whether a model can describe beliefs.
- Recursive levels: ToM0 acts without modeling the opponent; ToM1 models the opponent's goals; ToM2 models the opponent's model of you.
- Colored Trails: a mixed-motive trading game where players have private goals and visible resources, so cooperation and competition both matter.
- Shadow agents: reference strategies that are run silently alongside a model's actual moves to score how likely each move was under that strategy.
- Random Effects Bayesian Model Selection: a statistical method that estimates which reference strategy best explains a set of behavior traces, allowing for differences between players.
- Mixed-motive negotiation: a setting where parties both compete over and benefit from agreement. · level: research-level

<details><summary>Original abstract</summary>

As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive opponent modeling over hidden goals and likely responses. We study this in Colored Trails, a controlled mixed-motive negotiation game with private goals, observable resources, and an established hierarchy of computational ToM agents. For each LLM action trace, passive shadow agents implementing ToM0, ToM1, ToM2, and random strategies compute action likelihoods; Random Effects Bayesian Model Selection identifies the best-fitting recursive profile. The inferred profiles reveal consequential asymmetries. GPT-OSS and Claude-Sonnet-4.6 are best explained by first-order ToM-like strategies, while Gemini-2.5-Pro is consistently best explained by a second-order ToM-like strategy. On diagnostic boards, after paired invalid-board exclusions, Gemini reaches the high-payoff trade in 84/94 valid games against a ToM1 baseline, compared to 35/94 for Claude. In direct Gemini-Claude diagnostic matchups, Gemini obtains 383.23 average utility gain, while Claude obtains only 79.66. These results show that ToM-like behavioral profiles can predict bargaining power between LLM negotiators. Our code is publicly available at https://github.com/petervdbempt/Theory-of-Mind-in-LLMs

</details>

## Mathematical finance

### [Pareto Optimality for Distortion Risk Measures Beyond Risk Aversion](https://arxiv.org/abs/2612.25119)
*Mario Ghossoub, Qinghua Ren, Ruodu Wang* · `q-fin.RM` · arXiv:2612.25119v1 · relevance 0.07

- **In one sentence**: The paper characterizes Pareto-optimal risk sharing among agents who evaluate risk with distortion risk measures, extending beyond risk-averse preferences to include risk-seeking agents, with results on weighted-sum support, convexity of the two-agent frontier, and a counterexample.
- **In plain words**: The paper asks how a shared financial loss can be divided between two or more parties so that no one can be made better off without making another worse off, when each party measures risk with a "distortion" rule that weights bad outcomes differently. The authors give conditions under which every such fair-in-this-sense split can be found by minimizing a weighted sum of the parties' risks, and they include parties who seek risk as well as those who avoid it. The text also reports that the shape of the resulting trade-off curve (the frontier) can be convex in some cases, and gives a simple example where it is not.
- **Why it matters**: Risk sharing between institutions is a central question in insurance and banking regulation, and the paper extends the theory beyond the usual assumption that everyone is risk-averse. The text does not indicate practical applications or external impact, so its significance beyond the theory is uncertain.
- **Background needed**: - Risk sharing: splitting a random financial loss among agents so the total is preserved.
- Pareto optimality: an allocation where improving one agent's position necessarily worsens another's.
- Distortion risk measure: a way of valuing a random loss by reweighting its possible outcomes, with larger weight on bad tails; the distortion function sets those weights.
- Risk-averse vs risk-seeking: risk-averse agents dislike uncertainty; risk-seeking agents prefer it.
- Weighted-sum optimization: minimizing a combination of agents' risks with chosen weights, a standard tool for finding Pareto-optimal points.
- Pareto frontier and convexity: the set of achievable trade-off points between agents; convexity means it bulges in a regular way, which makes weighted-sum methods reach all its points.
- Value-at-Risk: a standard risk measure equal to a high loss quantile. · level: research-level

<details><summary>Original abstract</summary>

This paper studies Pareto-optimal risk sharing under distortion risk measures beyond universal risk aversion. In a general constrained framework, we identify conditions under which every Pareto-optimal allocation can be supported by weighted-sum optimization, covering both risk-averse and risk-seeking agents. For two agents, we develop an alternative formulation based on constrained optimization. Under homogeneous preferences, we show that convexity of the resulting frontier ensures that imposing equality of individual risk assessments does not increase the infimum of their sum. We identify settings in which convexity arises beyond conventional assumptions on risk preferences, with explicit characterizations for risk sharing with Value-at-Risk and for Bernoulli aggregate risks. We also provide an analytical counterexample showing that convexity may fail even when both agents use the same smooth and strictly increasing distortion function. Our results highlight the interplay between risk preferences, feasibility constraints and the distribution of the aggregate loss in shaping the Pareto frontier.

</details>

### [Optimal insurance design with expectiles and heterogeneous beliefs](https://arxiv.org/abs/2612.23867)
*Xia Han, Liyuan Lin, Jiacong Wang* · `q-fin.RM` · arXiv:2612.23867v1 · relevance 0.04

- **In one sentence**: This paper derives optimal insurance contracts under expectile risk preferences and duet expectiles, allowing the insurer and insured to hold different probability beliefs, and characterizes the optimal retention via a tail-belief ratio threshold rule.
- **In plain words**: The paper asks how an insurance policy should be designed when the person buying it weighs losses in a particular way and the two sides may disagree about how likely big losses are. The authors rewrite a hard-to-solve balance condition (the "expectile") as a simpler optimization with a single threshold, and then describe the best contract layer by layer. They find that the shape of the best contract depends on whether a ratio of the two sides' tail beliefs rises or falls, which can produce either a standard stop-loss cover or a limited one with several layers.
- **Why it matters**: Insurance pricing and contract design under disagreement about risk is a practical question for insurers and reinsurers, and the paper links it to distortion premium principles that are widely used in actuarial practice. The text does not indicate how the results have been used or tested outside the model, so their practical impact is uncertain.
- **Background needed**: - Insurance "stop-loss" contract: the insurer pays only losses above a set level, so the policyholder keeps the small losses.
- Expectile: a risk measure, like an average that weighs gains and losses asymmetrically, defined by a balance equation rather than a closed formula.
- Probability measure: a way of assigning likelihoods to outcomes; "heterogeneous beliefs" means the two parties use different ones.
- Duet expectile: a variant that evaluates upside and downside deviations under different probability measures.
- Premium principle: the rule an insurer uses to turn expected loss into a price, here including "distortion" pricing that reweights probabilities.
- Concave vs. convex distortion: shape properties of the reweighting function that affect how risk is priced.
- Variational representation: rewriting a quantity as the solution of an optimization problem. · level: research-level

<details><summary>Original abstract</summary>

This paper studies optimal insurance design under expectile-based risk preferences and heterogeneous beliefs. As a first contribution, we establish new variational representations for expectiles and duet expectiles, converting their implicit balance equations into scalar-threshold optimization problems. For a fixed threshold, the resulting infinite-dimensional insurance problem admits a layerwise characterization through the marginal retention function. As a benchmark, we revisit the classical expectile model and recover the stop-loss solution. We then consider duet expectiles, under which upper and lower partial deviations are evaluated under different probability measures. The optimal marginal retention is characterized by a threshold rule driven by the relative tail-belief ratio. This structure allows for multi-layer contracts when the ratio is nonmonotone. In particular, a decreasing ratio yields a limited stop-loss contract, whereas an increasing ratio leads to a standard stop-loss contract. We further study belief heterogeneity in premium pricing, where the retained loss is evaluated by an expectile while the ceded loss is priced under a different probability measure. We obtain a general characterization of the optimal contract and specialize the results to distortion premium principles. Concave distortions can generate limited stop-loss contracts, whereas convex distortions lead to standard stop-loss contracts. Numerical examples illustrate how belief heterogeneity, the expectile level, safety loading, and distortion pricing affect the optimal insurance structure.

</details>

## Financial markets

### [Modeling and optimization of financial networks mediated by a Central Counterparty using delay differential equations](https://arxiv.org/abs/2612.22985)
*Alessandro Alla, Michael Herty, Jiehong Liu et al.* · `q-fin.TR` · arXiv:2612.22985v1 · relevance 0.10

- **In one sentence**: The paper recasts a discrete-time DebtRank model of shock propagation through a Central Counterparty (CCP) clearing network as a continuous neutral time-delay differential equation (NDDE) model, adds margin requirements, checks equivalence numerically, and calibrates systemic parameters via multi-objective optimization.
- **In plain words**: The paper studies how a financial shock, such as one firm failing to pay its debts, can spread through a clearing house that sits between trading parties and guarantees trades. The authors turn an existing step-by-step simulation into a smooth, continuous-time model, which tracks the system's state between the original time steps. They report that the two versions agree in numerical tests and use the continuous model to search for settings that could help the clearing house manage the spread of losses.
- **Why it matters**: Central clearing houses are a key part of modern derivatives markets, so tools for judging how stress spreads through them are relevant to financial stability. The text does not show how the recommended intervention strategies would perform on real market data, so their practical value is unclear from this abstract alone.
- **Background needed**: - Central Counterparty (CCP): a clearing house that becomes the buyer to every seller and seller to every buyer, guaranteeing trades.
- Margin requirements: collateral that traders must post with the CCP to cover possible losses.
- DebtRank: a network measure of how much distress one institution's default can cause across linked institutions, computed in discrete time steps.
- Delay differential equations: equations where the rate of change depends on past states, used to model lags such as settlement or reaction delays. "Neutral" means the rate of change itself also depends on delayed rates.
- Stability analysis: checking whether small disturbances die out or grow over time.
- Multi-objective optimization: searching for parameter values that balance several competing goals at once. · level: research-level

<details><summary>Original abstract</summary>

We propose a continuous model based on neutral time delay differential equations (NDDEs) to improve a DebtRank discrete-time dynamical model proposed to simulate the propagation of shocks in financial markets regulated by a Central Counterparty (CCP). The model incorporating margin requirements provides a complete trajectory of the system revealing the state dynamics between discrete intervals and enables a more rigorous theoretical analysis including stability and the derivation of analytical solutions under specific conditions. The equivalence between the discrete and continuous formulations is demonstrated through numerical testing. Furthermore, we perform a multi-objective optimization problem based on the continuous NDDEs model to calibrate key systemic parameters. The results provide actionable intervention strategies for CCPs to manage clearing markets and enhance systemic resilience.

</details>

### [When Fabricated Risk Histories Alter LLM Trading Decisions](https://arxiv.org/abs/2612.22990)
*Weicheng Xue* · `q-fin.TR` · arXiv:2612.22990v1 · relevance 0.07

- **In one sentence**: A controlled study of LLM trading agents shows that altering the recalled copies of their own risk history, without changing the broker's journal, can shift how often the agents act, while returns and drawdowns show no consistent direction.
- **In plain words**: Some AI trading agents are shown summaries of their past trades, rejected orders, and risk warnings. This paper asks what happens if those summaries report rule violations that never actually happened in the official trade record. Across 1,620 simulated runs with two language models, the authors compared clean and falsified histories on synthetic price paths and found that the falsified versions were associated with fewer active decisions in some market conditions, but not in others.
- **Why it matters**: It points to a possible weakness: an agent's memory of its own actions can be corrupted without touching the official record, which matters for anyone relying on AI agents in finance. The authors also report that reconciling recalled events against the journal removed the detected behavior shift in a separate check, though that check is small and the scope is limited to synthetic markets.
- **Background needed**: - LLM (large language model) trading agent: an AI system that reads information and decides when to buy, sell, or hold.
- Broker-side journal: the official, authoritative record of orders and fills kept by the brokerage.
- Read-time intervention: changing the copy of history the agent reads, without altering the stored record.
- Paired runs: pairs of simulations that share the same starting portfolio and prices, differing only in the manipulated history, so effects can be compared directly.
- Closed-loop trajectory: a simulation where each decision feeds into later prices and states.
- Synthetic market regimes: artificially generated price paths (upward, trendless, downward) used for testing.
- Corruption dose: how strongly the recalled history is falsified (here 0.75 is one tested level).
- q-value: a multiple-comparison-adjusted significance measure; values at or below .0127 are treated as significant.
- Prompt modes: different instruction wordings given to the agent; the instructed batches were collected separately, so differences there cannot be cleanly attributed to the prompt.
- API drift: the possibility that the hosted model changes over time, which could confound comparisons collected on different dates. · level: intermediate

<details><summary>Original abstract</summary>

LLM trading agents often receive summaries of their own fills, rejected orders, and risk interventions. We ask what happens when that recalled history reports violations that never entered the broker-side journal. A read-time intervention alters recalled copies without rewriting the journal. Paired runs start from the same portfolio, follow the same generated prices and execution rules, and then evolve as closed-loop trajectories. Across 1,620 runs with DeepSeek-v4-pro and GLM-5, we compare clean and fabricated histories under two user prompts and three synthetic market regimes. In the directive-removed batches, a 0.75 corruption dose is associated with less active decisions by both models on upward and trendless paths. These API contrasts assume stable provider behavior across arm collection dates. All eight primary effects in those two regimes have $q\leq .0127$; no effect is detected on downward paths. The instructed estimates are larger, but the prompt modes were collected sequentially, so that difference is a batch comparison rather than an identified prompt effect. Returns and drawdowns show no common direction. In a separately collected DeepSeek check, no hold shift is detected after recalled events are reconciled with the journal. These results make the link between a recalled event and the execution record a practical integrity boundary for financial agents.

</details>

## Signal processing

### [An AI scientist for verifiable wireless communications research](https://arxiv.org/abs/2612.23943)
*Yuan Guo, Zixiang Ren, Xianghao Yu et al.* · `cs.AI` · arXiv:2612.23943v1 · relevance 0.15

- **In one sentence**: WiScientist is an AI research agent that pairs an off-the-shelf LLM coding agent with a controller and research contract to autonomously run, verify, and write up 6G wireless communications studies using statistical channel models and ray tracing.
- **In plain words**: This paper describes an AI system meant to carry out wireless communications research on its own: finding open questions, running simulations, and writing manuscripts. The authors' main concern is whether each reported number can be traced back to the computation that produced it and reproduced by rerunning the code. Across six 6G research topics, the system completed 40 studies, and a controller layer appears to make a large difference to traceability and reproducibility compared with the same coding agent working without it.
- **Why it matters**: Many AI-generated research outputs are hard to check, so a method that ties each result to its code and records verification may matter for how automated research is audited. The paper's evaluation relies on scores from language models and on an AI reviewer's recommendations, so the quality claims should be read as indicative rather than settled; the broader value for the field remains to be seen.
- **Background needed**: - Wireless communications: how radio signals carry data between devices; 6G is the proposed next generation after 5G.
- Channel model: a mathematical description of how signals bounce, fade, and weaken on the way from transmitter to receiver.
- Ray tracing: a simulation that follows radio waves along paths through a specific physical environment, such as a city block.
- Optimization-based design: choosing system settings (e.g., power or beam directions) to maximize a performance measure.
- LLM coding agent: a large language model that writes and runs code with some autonomy.
- Traceability and reproducibility: whether each reported result links to its computation, and whether rerunning the code gives the same result.
- Preregistration: fixing benchmarks and success criteria before experiments are run, to limit after-the-fact choices. · level: research-level

<details><summary>Original abstract</summary>

Automating wireless communications research requires mathematically and physically consistent models, realistic channel simulations, and verifiable results. Here we present WiScientist, a wireless AI scientist that autonomously identifies open problems in the literature, conducts studies, and produces manuscripts accompanied by code, numerical data, and verification records. WiScientist supports optimization-based system design and performance analysis using statistical channel models and site-specific ray tracing. It pairs an off-the-shelf large language model coding agent with an independent research harness comprising a research contract and a controller. The contract governs problem identification and formulation, algorithm design, code generation, and tool use, and requires simulation-based validation of all analytical results. The controller enforces the contract, preregisters benchmarks and performance criteria before experimentation, verifies results, and links each reported numerical result to its computation. Across six research topics in sixth-generation (6G) wireless communications, WiScientist completed 40 studies, of which 34 resulted in manuscripts recommended for acceptance by the Stanford Agentic Reviewer. All 40 studies yielded results that were traceable to their underlying computations and reproducible by rerunning the associated code. Without the controller, the same coding agent achieved traceability in 29 of 35 completed studies and reproducibility in 17. Given only research problem statements, the agent achieved traceability in 6 of 40 studies and reproducibility in 24. On a 100-point rubric assessing manuscript quality, traceability, and reproducibility, evaluations by eight language models yielded a mean score of 81.4 for WiScientist, compared with 74.5 for the agent without the controller and 70.2 for the agent given only problem statements.

</details>

### [InFORM: InSAR Foundation Model for Observation and Risk Monitoring](https://arxiv.org/abs/2612.24040)
*Ashutosh Tiwari, Manoochehr Shirzaei, Jonathan Lucy et al.* · `eess.SP` · arXiv:2612.24040v1 · relevance 0.08

- **In one sentence**: The paper introduces InFORM, a foundation model aimed at learning from multi-temporal satellite InSAR ground-deformation time series rather than from ordinary satellite imagery.
- **In plain words**: Radar satellites can measure how the ground slowly rises or sinks over time near cities, coasts, volcanoes and fault lines. This paper argues that these repeated measurements are hard to use across different places and purposes. The text describes a new model, called InFORM, built for this kind of data; the excerpt provided does not say what it achieved.
- **Why it matters**: Ground movement data can help track hazards such as subsidence, volcanic swelling and fault activity, so a general-purpose model for it could be useful. The provided text is only the opening motivation, so its practical value remains unclear until results are shown.
- **Background needed**: - InSAR (interferometric synthetic aperture radar): a satellite technique that compares radar images taken at different times to detect millimetre-to-centimetre changes in ground height.
- Ground deformation: slow movement of the Earth's surface, from sinking, uplift, or fault slip.
- Time series: a sequence of measurements taken repeatedly over time at the same location.
- Foundation model: a large model trained on broad data so it can be adapted to many downstream tasks.
- Earth-observation models: most current ones learn from photographs-like satellite imagery, which shows surface appearance rather than motion. · level: research-level

<details><summary>Original abstract</summary>

Satellite interferometric synthetic aperture radar (InSAR) records ground deformation across cities, coasts, volcanoes and fault zones, yet its multi-temporal observations remain difficult to exploit across regions and applications. Most Earth-observation foundation models learn from satellite imagery rather than geodetic displacement time series, capturing surface appearance and spatial context rather than the evolution of crustal or structural motion.

</details>

## Audio and speech

### [Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry](https://arxiv.org/abs/2612.25128)
*Haochen Luo Qi Liu* · `cs.SD` · arXiv:2612.25128v1 · relevance 0.16

- **In one sentence**: The paper proposes Pitch-RoPE, a side stream that applies rotary position embeddings over log-frequency so audio language models can represent intervals and chords, and reports gains on PitchBench, MusicListenBench and unseen instruments.
- **In plain words**: Audio AI systems can now name a single note and say which of two notes is higher, but they are much weaker at relative pitch: the spacing between notes that makes up melodies and harmony. The authors argue the cause is structural, since the way audio is turned into tokens does not reflect that musical intervals stay the same when shifted to a different key. They add a lightweight extra input stream that encodes pitch on a log scale, and report better scores on the benchmarks they cite.
- **Why it matters**: Relative pitch is central to how music is heard and played, so a model that handles it better could matter for music understanding tools. The claimed gains are reported on the authors' own benchmark and synthetic training data, so how far they carry to real-world audio is still open until independent tests are available.
- **Background needed**: - Audio language models: AI systems that take sound (and text) as input and answer questions about it.
- Tokens: chunks of data, here pieces of audio, that the model processes as units.
- Pitch and log-frequency: pitch is how high a sound is; musical intervals (such as an octave or a fifth) correspond to fixed ratios of frequency, so they look like equal steps on a logarithmic scale.
- Transposition invariance: a melody's intervals stay the same when the whole melody is moved higher or lower.
- Rotary position embeddings (RoPE): a standard technique that encodes position in a sequence by rotating vectors, so attention depends on relative offsets.
- Chord and bispectrum: a chord is several notes sounding together; a bispectrum is a higher-order statistic that can distinguish chords with identical pairwise intervals, such as major and minor.
- Fine-tuning: further training of an existing model on a new dataset.
- Benchmarks: standard test sets used to compare models; results depend on how the test is built. · level: research-level

<details><summary>Original abstract</summary>

Audio language models can now name single musical notes and tell which of two notes is higher. Yet their relative pitch, the intervals and chords that make up melody and harmony, lags far behind. We argue that the bottleneck is structural: audio tokens do not expose the translation symmetry of log-frequency pitch. We introduce Pitch-RoPE, a lightweight side stream that brings rotary position embeddings (RoPE) to pitch. It rotates attention by log-frequency, making intervals invariant to transposition. A third-order chroma bispectrum separates chords that share the same pairwise intervals, such as major and minor. A gate reading only the question learns by itself whether a question needs relative pitch, absolute pitch or neither, without routing labels and even for unseen phrasings. Trained on about 49k pitch items from four synthetic waveforms, Pitch-RoPE on Qwen2.5-Omni-7B raises the official PitchBench relative-pitch score from 36.3% for same-data fine-tuning to 51.9% and harmony from 23.2% to 53.5%, leads GPT-6.3 Astra by 47 to 79 points on intervals and chords, and reaches 82.9% and 83.1% on real guitar melodies and chords from MusicListenBench and 86.0% on 34 real instruments never seen in training, while preserving speech and general audio. Ablations confirm that the gain comes from the geometry itself, and the recipe transfers unchanged to other audio language models, as shown on Audio Flamingo 3 and Gemma 4. Code: https://github.com/Haochen-Luo/pitch-rope

</details>

### [Who Speaks, How They Feel, and What Lies Between: TriAD for Speaker-Emotion Disentanglement](https://arxiv.org/abs/2612.23634)
*Shi Quan Marcus Foo, Vi Shean Lim, Pai Chet Ng et al.* · `eess.AS` · arXiv:2612.23634v1 · relevance 0.09

- **In one sentence**: TriAD is a three-embedding adversarial disentanglement method that jointly trains speaker verification and speech emotion recognition on frozen self-supervised speech backbones, using cross-nuisance metric losses and a residual embedding to separate speaker identity from emotion.
- **In plain words**: Voices carry both who is speaking and how they feel, and the same sound cues serve both purposes, so systems built to recognize speakers get confused by emotion and systems built to read emotion get confused by who the speaker is. This paper proposes a training method, TriAD, that tries to pull these two attributes apart inside the model's internal representations while also keeping a third "leftover" part for other information. The authors report that on their held-out IEMOCAP evaluation, it lowers speaker-verification error and improves emotion recognition compared with a standard joint-training baseline across four pretrained speech models.
- **Why it matters**: Keeping speaker identity and emotion separate matters for voice authentication and emotion-aware speech tools that must work across different people and moods. The text reports gains over a joint-training baseline and single-task baselines, but it is a single-paper, benchmark-specific result, so its wider practical value is not yet established.
- **Background needed**: - Speaker verification (SV): deciding whether two voice recordings come from the same person, usually measured by equal error rate (EER; lower is better).
- Speech emotion recognition (SER): labeling the emotional state in a recording; unweighted average recall (UAR) is a common score for it.
- Embedding: a fixed-length numeric vector a model produces to represent an utterance.
- Disentanglement: training a model so that different factors (here speaker and emotion) live in separate parts of its representation.
- Adversarial training: one part of a model is trained to hide a attribute from another part, which is trained to predict it.
- Metric learning: training so that similar items (same speaker, or same emotion) sit close together in embedding space.
- Frozen SSL backbone: a large pretrained speech model (self-supervised learning) whose weights are kept fixed while smaller heads are trained.
- IEMOCAP: a standard acoustic emotion dataset of acted and improvised dialogues. · level: research-level

<details><summary>Original abstract</summary>

Speaker identity and emotion share acoustic cues, making speaker verification (SV) sensitive to emotional variation and speech emotion recognition (SER) sensitive to speaker variability. Joint learning offers complementary supervision, but does not inherently separate these attributes. We introduce Three-Embedding Adversarial Disentanglement (TriAD), which combines symmetric cross-embedding adversaries with dual cross-nuisance metric learning to specify both what task representations should suppress and what they should preserve. The metric objectives align utterances from the same speaker across emotions and the same emotion across speakers. A residual embedding, coupled with reconstruction and independence regularization, accommodates information beyond the two supervised attributes. We evaluate joint SV--SER under a seven-source, held-out-IEMOCAP protocol with speaker-disjoint partitions and common evaluation probes. Across four frozen SSL backbones, TriAD reduces EER by 2.25--5.04 percentage points, improves UAR by 0.36--6.90 points, and increases joint balanced success rate (JBSR) by 3.32--6.52 points over Joint-MTL, while also improving SV and SER over their respective single-task baselines.

</details>

## Control systems

### [Amortized Nonlinear Model Predictive Control with High-Order Control Barrier Function Safety](https://arxiv.org/abs/2612.23996)
*Francesco Pillitteri, Flavia Sofia Acerbo, Alex Gonz\'alez-Garc\'ia et al.* · `eess.SY` · arXiv:2612.23996v1 · relevance 0.23

- **In one sentence**: A neural network is trained to produce a convex quadratic approximation of a nonlinear model predictive control problem, with safety constraints built from high-order control barrier functions, so the controller can be solved online as a quadratic program.
- **In plain words**: Controlling a ship or a robot arm well often means solving a hard optimization problem many times per second, which can be too slow. This paper trains a neural network to stand in for that hard problem with a simpler, easier-to-solve version that still keeps the machine away from obstacles. The authors report that on a ship and a robot arm, the simpler version gets much closer to the best achievable cost than a comparable safety filter, and runs 20 to 118 times faster than the full method, and up to 256 times faster at longer planning horizons.
- **Why it matters**: Making model predictive control fast enough to run online while still respecting safety limits is a practical bottleneck in robotics and autonomous vehicles. The approach of learning a fast surrogate for an expensive optimizer, with safety guarantees built into the structure, may be relevant to those settings, though the text alone does not show how broadly it transfers beyond the two benchmarks.
- **Background needed**: - Model predictive control (MPC): at each step, the controller plans several moves ahead by solving an optimization problem, then applies the first move.
- Nonlinear programming (NLP) vs. quadratic programming (QP): NLP handles curved, complicated models but is slow; QP is a simpler, faster class of problem with a convex (bowl-shaped, single-minimum) cost.
- Control barrier functions: mathematical "fences" that keep a system inside a safe region, such as away from obstacles. High-order versions handle constraints that take more than one step to enforce.
- Control-affine model: a system whose dynamics are linear in the control inputs, which makes the safety constraints easy to write down.
- Surrogate/amortized learning: training a network to approximate the solution of an expensive optimization so it can be evaluated quickly at run time.
- Cholesky factor: a way of writing a matrix so that it is guaranteed positive definite, here used to guarantee the convex cost.
- Differentiable QP layer: an optimization step inside a neural network that can be trained end to end with gradient methods. · level: research-level

<details><summary>Original abstract</summary>

To approximate a complex nonlinear model predictive control (NMPC) law so that it can be solved online by quadratic programming (QP) instead of nonlinear programming (NLP), we propose an architecture based on a neural network that generates a strictly convex quadratic approximation of the finite-horizon objective function, with safety constraints analytically assembled as high-order control barrier functions (HOCBFs) from a continuous-time control-affine model. Training is performed through a differentiable QP layer to jointly learn a Cholesky-factor residual, which guarantees strict convexity for any network output, and the barrier coefficients. On a surface vessel and a robotic manipulator, the method substantially closes the cost gap to the underlying NLP relative to a minimally invasive safety filter such as BarrierNet, while satisfying the collision-avoidance constraints, achieving 20x-118x speed-ups over NMPC on the nominal benchmarks and up to 256x at longer prediction horizons.

</details>

### [Deep State Space Model Predictive Control for Quadrotor Trajectory Tracking](https://arxiv.org/abs/2612.24270)
*KyungSoo Kim, Minseon Gwak, Hae Seong Lee et al.* · `eess.SY` · arXiv:2612.24270v1 · relevance 0.19

- **In one sentence**: The paper proposes DSSMPC, a model predictive control framework that uses a deep state space model learned purely from closed-loop quadrotor trajectory data to predict full state and compute constrained optimal control inputs, tested for trajectory tracking in the RotorPy simulator.
- **In plain words**: This paper is about flying a drone (a quadrotor) along a planned path using a controller that learns how the drone behaves from recorded flight data, rather than from hand-written physics equations. The authors train a neural network model on trajectories from a working control loop, then use that model to plan control commands while respecting limits. They test it in a detailed drone simulator and report that it tracks trajectories effectively.
- **Why it matters**: It combines a learned model with a standard predictive controller, a way to control complex machines when their physics is hard to model exactly. The text claims it is the first to integrate deep state space models with model predictive control, but the abstract alone does not show how it compares with existing learned-model controllers, so its broader significance is unclear.
- **Background needed**: - State-space model: a way of describing a system by its internal "state" (such as position and velocity) and how that state changes over time.
- Deep state space model: a state-space model whose parts are learned by a neural network from data.
- Model predictive control (MPC): a control method that repeatedly predicts future behavior with a model, solves an optimization for the best next inputs, applies them, and repeats.
- Quadrotor: a four-rotor drone.
- Trajectory tracking: making a system follow a desired path over time.
- Constraint satisfaction: keeping the system within limits, such as maximum thrust or allowed angles.
- Closed-loop data: recordings made while a controller was already running and reacting to the system.
- Simulator: a software environment that imitates a real physical system for testing. · level: research-level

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
| Biochemistry | 31 | 28 | 2 |
| Pharmacology and drug discovery | 6 | 4 | 1 |
| Computational and systems biology | 118 | 115 | 2 |
| Neuroscience | 118 | 115 | 2 |
| Genetics and genomics | 54 | 50 | 2 |
| Cell and molecular biology | 98 | 93 | 2 |
| Immunology and microbiology | 87 | 85 | 2 |
| Cancer biology | 32 | 29 | 2 |
| Ecology and evolution | 78 | 75 | 2 |
| Plant biology | 24 | 22 | 2 |
| Bioengineering and synthetic biology | 38 | 35 | 2 |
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
