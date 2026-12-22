# Research digest · 2026-12-22
<!-- {% raw %} -->

New papers posted from about 2026-12-21 to 2026-12-22 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[RADEO: A Unified Self-supervised Foundation Model Across Diverse Medical Imaging Modalities](https://arxiv.org/abs/2612.32389)** (Computer vision): Medical imaging has many types of scans, such as X-rays, CT, and other image kinds, and each usually needs its own specialized software. This paper describes RADEO, a single AI model trained on tens of millions of medical images without human labels, so it learns general visual patterns that can be reused across scan types. The authors report that across 46 test tasks it had the best average ranking among the models they compared against, though the text itself gives no detailed per-task numbers.
- **[No-go theorems for optimal quantum error correction with unknown noise](https://arxiv.org/abs/2612.34378)** (Quantum information and computing): The paper asks how well quantum information can be protected when the receiver does not know what kind of noise corrupted it. It shows that a fixed protection scheme cannot reach the best possible fidelity for every unknown noise without a limit on how many test queries are used. If a small fidelity loss is allowed, the task becomes possible with finitely many queries, but the cost grows exponentially with the number of physical qubits.</plain>
<parameter name="why">The results are negative limits (no-go theorems), which matter for designing fault-tolerant quantum computers that must cope with unknown noise. The authors suggest that good error correction needs either information about the noise or prior assumptions about its structure; the text does not show how directly this applies to real hardware.</plain>
<parameter name="background">- Quantum error correction: encoding logical qubits into more physical qubits so errors can be undone.
- Quantum channel: a mathematical model of noise acting on a quantum state.
- Entanglement fidelity: a measure of how well a quantum state is preserved, from 0 to 1.
- Queries: probing the noise channel to learn about it; each query uses the channel once.
- Deterministic protocol: a procedure with no randomness in its choices.
- Additive loss delta: a small, allowed drop in fidelity.
- Big-O/Theta notation: the asymptotic growth rate of the query count, here about 4^n/delta^2 for n physical qubits.
- **[An Efficient One-Shot Federated Medical Imaging via Variational Inference Parametric Feature Transfer](https://arxiv.org/abs/2612.33179)** (Computer vision): Hospitals often want to train a shared medical image classifier without sending patient scans to a central server, and each round of communication is costly. This paper proposes a method where each site turns its images into features with a fixed network, summarizes those features with a compact statistical description, and sends only that summary once. The central server then generates synthetic features from these summaries and trains the final classifier on them.

## Probability

### [On the finiteness of moments of the H\"older norms of solutions to stochastic differential equations driven by standard and fractional Brownian motion with Hurst index greater than 1/4](https://arxiv.org/abs/2612.32410)
*Maksim Vaskouski, Matsvei Zorka* · `math.PR` · arXiv:2612.32410v1 · relevance 0.28

- **In one sentence**: The paper proves that Hölder norms of solutions to mixed stochastic differential equations driven by standard and fractional Brownian motion (Hurst index above 1/4) have finite moments of all positive orders.
- **In plain words**: The paper studies random equations that describe how a quantity changes under noise, where the noise is a mix of ordinary random jitter and a smoother, longer-memory kind of random motion. It asks how large the "roughness" measure of the solution can get, in an averaged sense. The authors show that every positive power of that measure has a finite average, so its typical size is controlled in a strong sense.
- **Why it matters**: Knowing that these averages are finite is a basic technical guarantee that other results on such equations can rely on. The text does not say which specific applications it feeds into, so its wider significance is uncertain beyond this technical role.
- **Background needed**: - Stochastic differential equation: an equation whose solution evolves under random noise, like a particle pushed by random kicks.
- Standard Brownian motion: the basic random walk in continuous time, the model for ordinary noise.
- Fractional Brownian motion: a generalization whose increments are correlated; the Hurst index H (between 0 and 1) controls its smoothness and memory, with H = 1/2 giving standard Brownian motion.
- Hölder norm: a measure of how rough or regular a function is; a larger value means a rougher path.
- Moments: averages of powers of a random quantity; "finite moments of all orders" means these averages do not blow up, so large values are very rare. · level: research-level

<details><summary>Original abstract</summary>

We prove that the H\"older norms of solutions to mixed stochastic differential equations driven by standard and fractional Brownian motion with Hurst index greater than 1/4 have finite moments of all positive orders.

</details>

### [Fourier Method for Pointwise Propagation of Chaos in Stochastic Systems](https://arxiv.org/abs/2612.33622)
*Chenguang Liu* · `math.PR` · arXiv:2612.33622v1 · relevance 0.23

- **In one sentence**: The paper develops a Fourier-analytic method that gives pointwise propagation-of-chaos error rates (near N^-1, and N^-1 for interacting diffusions on the torus) for interacting particle systems such as Kac models and velocity alignment.
- **In plain words**: The paper studies large groups of particles that influence each other, such as gas molecules or agents aligning their velocities. It asks how closely the behaviour of one or a few particles, viewed on its own, matches the idealised limit that holds when the group is infinitely large. The authors use a Fourier method (a way of breaking functions into simple wave components) to show that the error shrinks roughly like 1 over the number of particles.
- **Why it matters**: Precise error rates for this kind of limit matter for justifying mean-field approximations used in physics and in modelling collective behaviour. The text does not say how the results will be used beyond the listed examples, so wider impact is uncertain.
- **Background needed**: - Propagation of chaos: the idea that, in a large system of interacting particles, any fixed small group of particles behaves approximately like independent particles drawn from a limiting law.
- Marginal: the joint behaviour of a fixed small number of particles, ignoring the rest.
- Kac system: a simplified stochastic particle model (random pairwise collisions) used to approximate gas kinetic equations such as Boltzmann and Landau.
- Maxwell molecules: a special interaction law for which the collision equations simplify and can be solved more explicitly.
- Fourier method: analysing functions through their frequency components, here used to control errors.
- Pointwise convergence: the error is bounded at each fixed point of the state space, not just on average.
- Interacting diffusions on the torus: randomly moving particles on a periodic domain, each pushed by the others. · level: research-level

<details><summary>Original abstract</summary>

We develop a Fourier method for pointwise propagation of chaos in systems of interacting particles. Starting from smooth product data with Gaussian tails, we obtain (point-wise) convergence rates arbitrarily close to $N^{-1}$ for each fixed marginal on bounded time intervals, together with Gaussian decay in the velocity variables. Applications include Kac systems for the Boltzmann and Landau equations with Maxwell molecules, linear velocity alignment. For interacting diffusions on the torus with smooth interactions, by a separate Fourier argument, we obtain a pointwise error bound of order $N^{-1}$ for each fixed marginal, uniformly for $t\ge0$.

</details>

## Differential geometry

### [On the classification of four-dimensional kappa-solutions to the Ricci flow](https://arxiv.org/abs/2612.33116)
*Wen-Qi Li, Yuanyuan Qu, Xingyu Song et al.* · `math.DG` · arXiv:2612.33116v1 · relevance 0.21

- **In one sentence**: The paper classifies four-dimensional kappa-solutions of the Ricci flow by their backward tangent flow, giving a compactness criterion and uniqueness result for the round shrinking cylinder case, and a splitting or soliton dichotomy when the quadratic mode has rank one.
- **In plain words**: This is a pure mathematics paper about how a curved space can smoothly change shape over time under the Ricci flow, a process that smooths out a surface or shape the way heat spreads out a warm spot. The authors study special four-dimensional solutions, called kappa-solutions, that exist for all time going backward and look like a round shrinking cylinder in the far past. They report which such solutions are compact (closed up, with no edge), and that in the compact case the flow is pinned down up to a fixed relabeling of points and a shift in time.
- **Why it matters**: The text states a classification result rather than an application, so its importance rests on the mathematical claims themselves. It is relevant to the study of how Ricci flow singularities are modelled in four dimensions, a central theme in geometric analysis, but the text does not say how far the results extend beyond these cases.
- **Background needed**: - Riemannian metric: a rule for measuring distances and angles on a curved space.
- Ricci flow: an evolution equation that changes a metric over time, roughly smoothing out curvature; introduced by Hamilton and used by Perelman.
- kappa-solution: an ancient, non-collapsed Ricci flow model used to describe singularities.
- Tangent flow at minus infinity: the limit of the flow as one looks further into the past, rescaled; here a round shrinking cylinder R^2 x S^2.
- Quadratic mode and rank: a quadratic invariant of the asymptotic limit whose rank (number of nonzero directions) sorts the cases.
- Heat equation (Lichnerowicz version): a diffusion-type equation on curved spaces used as a tool in the proof.
- Tits cone and line splitting: geometric objects of a time slice; a space "splitting off a line" is a product with a line.
- Steady gradient Ricci soliton: a self-similar flow that changes only by rescaling and diffeomorphism. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we classify four-dimensional $\kappa$-solutions to the Ricci flow. For solutions whose tangent flow at $-\infty$ is the round shrinking cylinder $\IR^2\times S^2$, we show that the underlying manifold is compact if and only if the quadratic mode has rank two. In this case the asymptotic invariant of Bamler and Lai determines the flow up to a fixed diffeomorphism and a time translation. The uniqueness proof combines a deformation of the metrics away from the central cylinder with a weighted estimate for the Lichnerowicz heat equation. If the quadratic mode has rank one, we obtain a nonconstant solution of the heat equation whose Hessian is a constant multiple of the Ricci tensor. The flow then splits off a line or is a steady gradient Ricci soliton. For every noncompact solution with this backward tangent flow, the Tits cone of each time slice is a ray or splits off a line.

</details>

### [Conjugate and Injectivity Radius Estimates on Nilpotent Lie Groups](https://arxiv.org/abs/2612.34933)
*Yuanda Yu* · `math.DG` · arXiv:2612.34933v1 · relevance 0.20

- **In one sentence**: For nonabelian nilpotent Lie groups with left-invariant metrics, the paper bounds the conjugate radius and injectivity radius in terms of scalar curvature, with sharp cases identified for two-step and three-step groups and a lower bound on geodesic loop length.
- **In plain words**: The paper studies how far you can travel on certain symmetric curved spaces (nilpotent Lie groups with a chosen way of measuring distance) before geodesics, the shortest paths, stop being well behaved. It gives explicit limits on two such distances, the conjugate radius and the injectivity radius, in terms of the space's curvature. The authors also show when these limits are exact, for example for groups built from the three-dimensional Heisenberg group times a flat Euclidean factor.
- **Why it matters**: Bounds of this kind link curvature to the global shape of a space, which is a central theme in Riemannian geometry. The text does not say what wider applications it has, so its broader significance beyond this area is unclear from the abstract alone.
- **Background needed**: - Lie group: a smooth space that is also a group, such as rotations or translations, with a smooth multiplication.
- Nilpotent Lie group: a group whose commutators eventually vanish after repeated bracketing; "step" counts how many brackets are needed.
- Left-invariant metric: a way of measuring lengths that is the same at every point when viewed from the group's identity.
- Scalar curvature: a single number summarizing how a space bends at each point; negative here.
- Conjugate radius and injectivity radius: distances within which shortest paths from a point remain unique and do not fold back on themselves.
- Geodesic loop: a shortest-path-like loop that starts and ends at different points related by group structure, used to study the space's symmetry.
- Heisenberg group and H-type groups: standard examples of two-step nilpotent groups. · level: research-level

<details><summary>Original abstract</summary>

For connected nonabelian nilpotent Lie groups with left-invariant metrics $g$, we give an explicit upper bound for $\ConjRad\sqrt{-\Scal_g}$ in terms of the lower central series, yielding a bound that grows at most exponentially with the dimension. For simply connected nonabelian nilpotent Lie groups, we prove $\InjRad\sqrt{-\Scal_g}\ge\pi/\sqrt2$. A key step is the estimate $L\|\mu\|\ge2\sqrt2\,\pi$ for every nonconstant geodesic loop of length $L$ on such a group, where $\mu$ denotes the Lie bracket. On any metric Lie group whose Lie exponential map is a global diffeomorphism, every such loop satisfies $L\|\mu\|\ge2\pi$. For simply connected two-step nilpotent Lie groups, we characterize equality in the upper bound by a spectral condition on the central operators. When the center has even codimension, equality holds precisely for products of a scaled H-type group and Euclidean space. The two radii coincide, and their common normalized value is at least $\sqrt2\,\pi$, with equality precisely for products of a scaled standard three-dimensional Heisenberg group and Euclidean space. On simply connected three-step nilpotent Lie groups, the radii also coincide and their common normalized value is at least $\pi$. In arbitrary step, we rule out nonconstant geodesic loops on simply connected nonabelian nilpotent Lie groups whose Lie algebras contain an abelian ideal of codimension one. On each such group the radii coincide, and their common normalized value has infimum $\sqrt2\,\pi$ over all left-invariant metrics.

</details>

## Partial differential equations

### [Around the Conjecture of Lewin and Rota-Nodari](https://arxiv.org/abs/2612.31848)
*Hichem Hajaiej* · `math.AP` · arXiv:2612.31848v1 · relevance 0.27

- **In one sentence**: The paper studies conjectures by Lewin and Rota-Nodari on the mass curve of positive standing waves for the double-power nonlinear Schrödinger equation, proving some parts and disproving one.
- **In plain words**: This paper looks at a mathematical equation that describes waves which keep their shape while moving or oscillating, specifically a version with two nonlinear power terms. It examines two guesses, made by Lewin and by Rota-Nodari, about how the total "mass" of these waves changes as their parameters change. The authors confirm some parts of the guesses and show that one part is false.
- **Why it matters**: Conjectures about how a conserved quantity depends on a parameter help pin down which standing-wave solutions exist and how they behave. The text gives only the abstract, so its wider significance beyond this equation family is not stated.
- **Background needed**: - Nonlinear Schrödinger equation: a model for waves in physics such as optics, plasmas and Bose–Einstein condensates.
- Standing wave: a solution whose profile keeps its shape, changing only in phase over time.
- Positive standing wave: a standing wave that is everywhere positive.
- Mass: the total squared size of the wave, integrated over space; it is conserved by the flow.
- Mass curve: how this mass depends on the frequency or parameter of the wave.
- Conjecture: an unproven mathematical claim that experts believe may be true.
- Double-power nonlinearity: the equation's nonlinear term has two different power-law terms. · level: research-level

<details><summary>Original abstract</summary>

We investigate the conjectures of Lewin and Rota concerning the mass curve of positive standing waves for the double-power nonlinear Schrodinger equation. We provide positive answers to some parts and a negative answer.

</details>

### [Liouville theorems for the fractional $m$-Laplacian with product gradient terms](https://arxiv.org/abs/2612.33369)
*Da Liu, Shujun Shi* · `math.AP` · arXiv:2612.33369v1 · relevance 0.22

- **In one sentence**: The paper proves Liouville-type rigidity (positive viscosity solutions must be constant under a tail integrability condition) for the fractional m-Laplacian equation with a power-of-u times gradient-power right-hand side, and gives sharp existence and infimum criteria for nonconstant supersolutions.
- **In plain words**: The paper studies a type of nonlinear equation that describes a function on all of n-dimensional space, where the function's value at each point depends on its values far away (the "fractional" part) and on how steeply it changes. The authors show that, under a mild condition that the function's far-field tails are controlled, any positive solution must be constant. They also work out exactly when non-constant positive solutions of a closely related inequality can exist.
- **Why it matters**: Liouville theorems say that a equation on the whole space has no interesting bounded or positive solutions, which is a basic tool for understanding blow-up and singularities in nonlinear PDEs. The sharp existence criteria, including the special case where the exponents match, show precisely where this rigidity fails; the text does not indicate applications beyond this theoretical setting.
- **Background needed**: - Partial differential equation (PDE): an equation relating a function to its rates of change in space.
- Whole-space problem: the equation is posed on all of R^n with no boundary.
- Fractional Laplacian (-Δ)^s: a nonlocal operator where values far away matter; s between 0 and 1 sets the strength.
- m-Laplacian: a nonlinear generalization of the Laplacian, with exponent m > 1.
- Viscosity solution: a weak notion of solution that works for nonsmooth or nonlinear equations.
- Liouville theorem: a result that bounded or positive solutions on the whole space must be trivial (here, constant).
- Supersolution: a function that satisfies the equation as an inequality on one side.
- Tail integrability: a condition that the function does not grow too fast at infinity so the nonlocal operator makes sense.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Let $n\ge2$, $m>1$, $0<s<1$, $p\in\mathbb R$ and $q>0$. We prove that every positive continuous viscosity solution of \begin{equation} (-\Delta_m)^s u=u^p|Du|^q\qquad\text{in }\mathbb R^n \end{equation} is constant under the natural tail integrability assumption. If $u^p$ is replaced by a positive continuous function $f(u)$, the same conclusion holds for bounded positive viscosity solutions. Under a one-sided growth condition on $f$, it extends to all positive viscosity solutions satisfying the same tail integrability assumption. For each $M>0$, we establish sharp criteria for the existence of nonconstant positive viscosity supersolutions of $(-\Delta_m)^s u=Mu^p|Du|^q$ and classify the admissible infima of such supersolutions. When $q=sm=m-1<n$ and the prescribed infimum is positive, the sharp upper bound on $M$ is attained if and only if $p<0$.

</details>

## Harmonic analysis

### [Fourier multipliers and amenability of discrete groups](https://arxiv.org/abs/2612.32346)
*Zhe Dong, Jicheng Tao, Yafei Zhao* · `math.FA` · arXiv:2612.32346v1 · relevance 0.28

- **In one sentence**: The paper proves that a countable discrete group is amenable exactly when every bounded Fourier multiplier of its Fourier algebra is completely bounded, and shows that for nonamenable groups the ratio between these two norms is unbounded even on finitely supported functions.
- **In plain words**: The paper studies a property of groups, meaning collections of symmetries or operations that combine, such as the integers under addition. It shows that a certain well-behaved condition, called amenability, can be characterized by whether two ways of measuring how a transformation acts on functions always agree. For groups that are not amenable, the two measures can drift arbitrarily far apart, even when only simple, finitely supported functions are used.
- **Why it matters**: The result gives a precise dividing line between amenable and nonamenable groups in terms of Fourier multipliers, which connects group theory with operator algebras and harmonic analysis. The text does not say more about its broader impact, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Discrete group: a countable set of symmetries or elements with a combining rule (for example, the integers under addition).
- Amenable group: a group that admits approximately invariant averaging; it is a standard, well-studied class with many equivalent definitions.
- Fourier algebra: a space of functions on a group, built from its Fourier transform, which carries a multiplication structure.
- Fourier multiplier: a linear operation that acts on Fourier-side data by multiplying by a fixed function; its size is measured by a multiplier norm.
- Completely bounded: a stronger boundedness condition from operator algebra theory, measured by a completely bounded norm; it is always at least as large as the multiplier norm.
- Unbounded ratio: the paper shows that for nonamenable groups no constant bounds the ratio of the two norms. · level: research-level

<details><summary>Original abstract</summary>

We prove that a countable discrete group is amenable if and only if every bounded multiplier of its Fourier algebra is completely bounded. If the group is nonamenable, the ratio of the completely bounded norm to the multiplier norm is unbounded even on nonzero finitely supported functions.

</details>

### [Variational Inequalities for Rough Bilinear Singular Integrals](https://arxiv.org/abs/2612.34240)
*Yunan Zeng* · `math.CA` · arXiv:2612.34240v1 · relevance 0.24

- **In one sentence**: The paper proves q-variational inequalities (for every q>2) for bilinear homogeneous singular integral operators with mean-zero angular kernels in L log L on the sphere, across the full Banach range of exponents, via a low/high-frequency split and vector-valued bilinear average and multiplier estimates.
- **In plain words**: The paper studies a kind of averaging operator from harmonic analysis: it combines two functions in a bilinear way and takes a singular integral of the result. The authors show that a certain "variational" size measure of how these averages change as the scale varies stays controlled, for any exponent q above 2. The results hold across the whole standard range of function-space exponents allowed by the setting.
- **Why it matters**: Variational inequalities quantify how fast a family of averages can change, and they are a standard route to almost-everywhere convergence results. The text does not say what specific applications follow, so any further connection is beyond what is shown here.
- **Background needed**: - Singular integral: an operator that averages a function against a kernel with a singularity at the origin; here it is homogeneous (scale-invariant) with an angular part on a sphere.
- Mean-zero angular kernel: the kernel's angular part averages to zero over the sphere, which is what makes the operator well-behaved.
- Bilinear operator: takes two input functions and combines them, rather than one.
- Lebesgue (Banach) exponents r1, r2, r: measures of integrability; the relation 1/r = 1/r1 + 1/r2 links the three.
- q-variational seminorm: a way of measuring the total oscillation of a family of averages as the scale parameter varies, over a chain of points of length q.
- Low/high-frequency decomposition: splitting a function into slowly and rapidly varying parts and treating each separately. · level: research-level

<details><summary>Original abstract</summary>

We establish $q$-variational inequalities for bilinear homogeneous singular integrals with mean-zero angular kernels $\Omega\in L\log L(\mathbb S^{2n-1})$ for every $q>2$. Our estimates hold throughout the full Banach range $1<r_1,r_2<\infty$ and $1\leq r<\infty$ with $1/r=1/r_1+1/r_2$. The proof relies on a low- and high-frequency decomposition, combined with vector-valued estimates for bilinear averages, bilinear multiplier estimates, and an angular decomposition of $\Omega$.

</details>

## Complex analysis

### [Dimension-free distortion of quasiconformal mappings and rigidity on annuli](https://arxiv.org/abs/2612.33123)
*Bian Yao Kai, Cui Xin Yu* · `math.CV` · arXiv:2612.33123v1 · relevance 0.19

- **In one sentence**: The paper proves dimension-free distortion bounds for quasiconformal maps in R^n (sharp Hölder-type exponents in quasihyperbolic metrics and quasisymmetry on concentric subballs, with a (1-q)^{-3K} coefficient) and characterizes equality in a spherical volume comparison for maps of linear dilatation at most K on an annulus, answering two problems from Väisälä's "The Free Quasiworld."
- **In plain words**: The paper studies smooth-ish stretching maps of space that distort shapes only by a bounded amount, called quasiconformal maps. It shows how much such a map can distort distances and angles, and that these limits do not depend on the number of dimensions. It also answers two open questions posed in a known survey of the field.
- **Why it matters**: Problems from Väisälä's survey have guided this area for decades, so settling two of them in the affirmative is a concrete contribution. The text does not say what applications it may have beyond geometric function theory, so any wider connections are unclear from the text alone.
- **Background needed**: - Quasiconformal map: a homeomorphism that stretches small circles into ellipses with bounded ratio of axes; K measures the maximal distortion.
- Dimension-free: the bounds hold with constants that do not grow with the dimension n.
- Quasihyperbolic metric: a way of measuring distance inside a domain that penalizes approaching its boundary.
- Quasisymmetry: a control on how a map distorts relative distances of points.
- Subball and annulus: a smaller concentric ball inside a larger one, and the ring-shaped region between two concentric spheres.
- Modulus of continuity: a function bounding how far outputs can move when inputs move by a small amount.
- Sharp exponent: the best possible power in such a bound. · level: research-level

<details><summary>Original abstract</summary>

Let $f$ be a quasiconformal map between domains in $\R^n$ with maximal dilatation at most $K^{n-1}$. On every proper subdomain, the restriction of $f$ and its inverse have a common modulus of continuity $C_K\max\{t^{1/K},t\}$ in the quasihyperbolic metrics. On concentric $q$-subballs the sharp exponents for quasisymmetry are $1/K$ and $K$, and the optimal dimension-free coefficient has order $(1-q)^{-3K}$ as $q\uparrow1$. These results answer Problems~1 and~4 in \Vaisala's \emph{The Free Quasiworld} in the affirmative. For maps of linear dilatation at most $K$, we also characterize equality in a spherical volume comparison on a single annulus.

</details>

### [Critical Interpolation and Sampling in Paley-Wiener Spaces in Several Variables](https://arxiv.org/abs/2612.33543)
*Filippo Persico* · `math.CA` · arXiv:2612.33543v1 · relevance 0.08

- **In one sentence**: The paper studies interpolation and sampling at critical density in Paley-Wiener spaces of several variables for 1 < p < ∞, showing that every critical-density interpolating or sampling sequence has a completely interpolating weak limit via an ergodic invariant measure on its translation hull, and deriving strict density conditions.
- **In plain words**: The paper is about recovering a smooth, band-limited signal (a function whose frequencies are restricted) from its values at a discrete set of points, in several dimensions. It asks when a set of points is just dense enough to pin the signal down exactly, or to capture its size, at the borderline "critical" density. The authors show that any such borderline point set can be approximated by a limiting set that works perfectly, and they derive some conditions on how dense such sets must be.
- **Why it matters**: Sampling and interpolation results for band-limited functions underlie signal processing and related areas of analysis, so results at the exact borderline density are of interest to specialists. The text does not indicate specific applications, so beyond the field itself the broader relevance is unclear from the abstract alone.
- **Background needed**: - Paley-Wiener space: functions whose Fourier transform is supported in a bounded region, i.e. band-limited signals.
- Sampling sequence: a set of points where the function's norm can be controlled by its values there.
- Interpolating sequence: a set of points where any prescribed data values can be matched by a function in the space.
- Critical density: the exact borderline point density separating sets that are too sparse from those that are too dense.
- Translation hull: the collection of all translated limits of a point set, used here as a probability space.
- Ergodic invariant measure: a probability distribution on that collection that is unchanged by translations and is "mixing enough" that averages behave predictably.
- Weak limit: a limit taken in a loose averaged sense rather than pointwise.
- L^p spaces (1 < p < ∞): spaces of functions with a finite p-th power integral, a standard setting in analysis. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we investigate interpolation and sampling at critical density in a broad class of Paley-Wiener spaces in several variables for the range $1 < p < \infty$. The classical Euclidean Paley-Wiener spaces constitute a special case of this setting. We prove that every interpolating or sampling sequence at critical density admits a completely interpolating weak limit. More precisely, we construct an invariant ergodic probability measure on the translation hull whose support consists entirely of completely interpolating sequences. Finally, we derive some strict density conditions.

</details>

## Operator algebras and spectral theory

### [Exotic Quantum Group and Quantum Hypergroup C$^\ast$-norms](https://arxiv.org/abs/2612.31612)
*Benjamin Anderson-Sackaney, Michael Brannan, Nico Spronk et al.* · `math.OA` · arXiv:2612.31612v1 · relevance 0.26

- **In one sentence**: The paper defines exotic C*-algebras (alternative completions of a group-like algebra) for Kac-type double coset duals of discrete quantum groups viewed as quantum hypergroups, and studies their p-analogues, averaging and trace properties, lifting and reflexivity properties, and exotic tensor norms.
- **In plain words**: Mathematicians study algebras built from symmetries, where a single algebra can be completed in more than one way, giving "exotic" versions. This paper extends that idea to a generalization of groups called quantum hypergroups, which arise from quotients of quantum groups. The authors show that some non-amenable examples have a continuum (infinitely many, indexed by real numbers) of distinct exotic versions, and they relate other versions to spaces of p-summable functions.
- **Why it matters**: The text claims the double coset spaces of free unitary by free orthogonal quantum groups give the first non-trivial examples of this kind that are not quantum groups. The results on exotic tensor product norms and on equivalences with reduced-algebra properties connect to the wider study of how C*-algebras can be completed and tensored, though the text itself does not spell out wider consequences.</why>
<parameter name="background">- C*-algebra: a algebra of bounded operators on a Hilbert space, closed under adjoints and norm limits.
- Discrete quantum group: a noncommutative generalization of a discrete group, described by an algebra with extra structure.
- Quantum hypergroup: a generalization of a quantum group where the structure is a quotient by a subgroup (double cosets), so it need not be a group.
- Kac type: a special class where certain symmetry conditions hold, making the structure behave more like ordinary groups.
- Amenability and the Haagerup property: technical notions of how "averageable" or "well-behaved" a group's structure is.
- Exotic norm: an alternative way to complete an algebra, different from the standard (reduced or full) one.
- l^p spaces: spaces of sequences whose p-th powers are summable; p-analogues of the usual C*-setting.
- Tensor product C*-norm: a rule for completing the tensor product of two C*-algebras.
- Lifting and reflexivity properties: technical approximation and duality properties of operator algebras.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We introduce and study exotic quantum hypergroup $C^*$-algebras associated to the Kac type double coset duals of discrete quantum groups, viewed as discrete quantum hypergroups. Non-amenable examples satisfying a certain integrable Haagerup property are shown to admit a continuum of non-isomorphic exotic quantum hypergroup $C^*$-algebras. We show the double coset spaces associated to quotients of (non Kac type) free unitary compact quantum groups by free orthogonal compact quantum groups are such examples, giving the first non-trivial, non-quantum group examples. For Kac type discrete quantum groups, we introduce spaces of symmetrized $p$-psuedofunctions and relate their enveloping $C^*$-algebras to $\ell^p$-$C^*$-algebras. We introduce a version of Powers' averaging property and the unique trace property in this context and show they are equivalent to the namesake properties of the reduced $C^*$-algebras. We also investigate the local lifting property, local reflexivity using Kirchberg's factorization property, and obtain new examples of exotic tensor product $C^*$-norms.

</details>

### [On Popa's multiple mixing conjecture for interpolated free group factors](https://arxiv.org/abs/2612.34271)
*Jiangxu Yang* · `math.OA` · arXiv:2612.34271v1 · relevance 0.19

- **In one sentence**: The paper proves Popa's multiple mixing conjecture for maximal amenable subalgebras of interpolated free group factors L(F_t) with 1<t≤∞, and derives two applications on intersections of algebras and on amalgamated free products inside the tracial ultrapower.
- **In plain words**: This work is about how a small, well-behaved piece of a large operator algebra (a kind of noncommutative symmetry-and-measurement structure) sits inside the whole. The authors prove a conjectured "mixing" property of Popa: when you shuffle elements from the big algebra around a maximal amenable piece, their averaged interaction shrinks to zero along weakly vanishing sequences. They then use this to draw two structural conclusions about how the pieces fit together.</plain>
<parameter name="why">Popa's conjecture was an open question in the structure theory of von Neumann algebras, so settling it for these algebras is a substantive step for that field. The text presents the two applications as consequences, but the wider significance beyond this area is not something the text discusses, so I cannot say more.
- **Background needed**: - Von Neumann algebra: an algebra of bounded operators on a Hilbert space, the noncommutative analogue of a space of measurable functions.
- Free group factor L(F_t): a von Neumann algebra built from the free group on t generators; the interpolated versions use a real parameter t.
- Maximal amenable subalgebra: a largest subalgebra with a strong averaging (amenability) property; it is a central object in free probability.
- Conditional expectation E_B: the operation that averages an element onto a subalgebra B.
- Weak convergence to zero and tracial ultrapower: limit-type notions used to test independence of algebras.
- Free independence and amalgamated free product: noncommutative analogues of statistical independence, with a shared subalgebra.
- Free semicircular family: a noncommutative analogue of a Gaussian (bell-curve) family of random variables. · level: research-level

<details><summary>Original abstract</summary>

Let $1<t\leq\infty$ and let $\B$ be a maximal amenable von Neumann subalgebra of the interpolated free group factor $\M=L(\F_t)$. In this paper, we prove that the inclusion $\B\subseteq\M$ has the multiple mixing property formulated by Popa in Conjecture~5.4 of \cite{P21}: for every $k\geq1$, every $x_0,\ldots,x_k\in\M\ominus\B$ and all bounded sequences $(b_{j,n})_{n\geq1}$ in $\B$ converging weakly to zero, $1\leq j\leq k$, we have $\lim_{n\to\infty}\|E_{\B}(x_0b_{1,n}x_1\cdots b_{k,n}x_k)\|_2=0$. Equivalently, $\M$ and the tracial ultrapower $\bzero$ are free with amalgamation over $\B$ in $\mzero$. As the first application, we show that $\M\cap\bigcap_{s>0}W^*(\B,X+sS)=\B$ for every finite self-adjoint tuple $X$ in $\M$ and every free semicircular family $S$ which is free from $\M$. As the second application, we show that the von Neumann algebra generated by $\M$ and $\bzero$ in $\mzero$ is canonically isomorphic to the amalgamated free product $\M*_{\B}\bzero$.

</details>

## Algebra

### [On subgroups of the same exponent in finite groups](https://arxiv.org/abs/2612.31947)
*Songtai Li, Heng Lv* · `math.GR` · arXiv:2612.31947v1 · relevance 0.24

- **In one sentence**: The paper answers a question of Lucchini (Kourovka Notebook Problem 20.49) negatively by constructing finite groups of exponent 30q (q a power of 2, at least 4) with no 2-generated subgroup of the same exponent, shows 120 is the least possible exponent of such a counterexample, and gives positive sufficient conditions based on Sylow nilpotency class and the solvable residual.</one_liner>
<parameter name="plain">The question is whether every finite group always contains a small piece, generated by just two elements, that has the same "exponent" (the smallest number n such that raising every element to the power n gives the identity) as the whole group. The authors show the answer is no by building counterexamples for infinitely many cases, and they find the smallest possible exponent for such a counterexample. They also prove the answer is yes under certain structural conditions, such as when the group is built from simple pieces with a solvable (easily broken-down) part.</plain>
<parameter name="why">This settles an open question from a well-known list of problems in group theory, so it matters to specialists in that area. The text does not indicate applications beyond pure group theory, and I am not sure how far its methods reach.</why>
<parameter name="background">- A finite group: a set of finitely many elements with a rule for combining them, such as rotations of a shape.
- Exponent: the smallest n such that every element raised to the n-th power gives the identity.
- Subgroup: a subset of a group that is itself a group under the same rule.
- 2-generated: can be built from just two of its elements.
- Sylow p-subgroup: a maximal subgroup whose order is a power of a prime p; nilpotency class measures how far it is from being abelian.
- Solvable group: a group that can be broken into layers of abelian pieces; the solvable residual is what remains after removing all such layers.
- Non-abelian simple group: a group with no nontrivial normal subgroups that is not commutative.
- Kourovka Notebook: a public list of open problems in group theory.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

In Problem 20.49 of the Kourovka Notebook, A. Lucchini asked whether every finite group contains a $2$-generated subgroup of the same exponent. We answer this question in the negative by constructing, for every $2$-power $q\geq 4$, a finite group of exponent $30q$ with no such subgroup. We show that $120$ is the least possible exponent of a counterexample and determine when this minimum is attained. On the positive side, a finite group has a $2$-generated subgroup of the same exponent if each Sylow $p$-subgroup has nilpotency class at most $p$. We also give a sufficient condition for the existence of such a subgroup in terms of the solvable residual and its radical. In particular, the same conclusion holds for every finite group that is an extension of a direct product of non-abelian simple groups by a solvable group.

</details>

### [Algebras defined by Lyndon words and Artin-Schelter regularity II](https://arxiv.org/abs/2612.33450)
*Tatiana Gateva-Ivanova, Violeta N. Ivanova-Rohling* · `math.RA` · arXiv:2612.33450v1 · relevance 0.23

- **In one sentence**: The paper classifies 8-dimensional standard monomial Lie algebras over a field of characteristic 0 with two or three generators, uses them to identify Artin-Schelter regular algebras of global dimension 8 as their enveloping algebras, and gives a combinatorial criterion for when the standard bracketings form a Gröbner-Shirshov basis.</one_liner>
<parameter name="plain">The paper studies a family of algebraic structures built from words in a small alphabet (two or three letters) and their "Lie" versions, which are based on bracketed combinations of letters. The authors sort these structures into a classification, then pick out the ones whose associated enveloping algebras have a specific regularity property (Artin-Schelter regular, of dimension 8). They also give a condition, stated in terms of combinatorial data about the words, that decides when a certain set of relations forms a Gröbner-Shirshov basis, a standard tool for working with such algebras.
- **Why it matters**: This is a specialist result in noncommutative algebra, and the text gives no broader claims about applications. It may be of interest to researchers studying Artin-Schelter regular algebras and their classification, and it extends earlier work on the same topic, as the title "II" suggests.
- **Background needed**: - Lie algebra: a vector space with a bracket operation satisfying certain rules, here built freely from letters.
- Enveloping algebra: a standard associative algebra constructed from a Lie algebra.
- Artin-Schelter regular algebra: a well-behaved class of noncommutative algebras, analogous to polynomial rings, classified by a "global dimension".
- Lyndon words: a special class of words over an ordered alphabet, used to index a basis of free Lie algebras.
- Gröbner-Shirshov basis: a generating set of relations that makes computations in a quotient algebra systematic.
- Field of characteristic 0: a number-like field such as the rationals, where integer multiples never vanish. · level: research-level

<details><summary>Original abstract</summary>

Let $X$ be an alphabet of order 2, or 3, $X= \{x<y \}$ or $X = \{x< y <z\}$, and let $K$ be a field of characteristic $0$. We use Lyndon pairs $(N,W)$ in the alphabet $X$, to classify the 8 dimensional \emph{standard monomial Lie algebras} $\mathfrak{g}=Lie(X)/([W])$ over $K$ generated by $X$ and with defining relations the set $[W]$ of all standard bracketings $[w], w \in W$. In this case $[W]$ forms a Gr\"{o}bner-Shirshov basis of the Lie ideal $J= ([W])$ of the free Lie $K$-algebra $Lie(X)$. As a result we classify Artin-Schelter regular algebras of global dimension $8$ in two and three generators occurring as enveloping $U = U\mathfrak{g}$ of \emph{standard monomial Lie algebras}. We find an interesting combinatorial condition in terms of $N$ and $W$ necessary and sufficient so that the set $[W]$ forms a Gr\"{o}bner-Shirshov basis.

</details>

## Representation theory

### [Associated varieties of simple affine vertex algebras](https://arxiv.org/abs/2612.34001)
*Cuipo Jiang, Jingtian Song, Tong Wu et al.* · `math.RT` · arXiv:2612.34001v1 · relevance 0.23

- **In one sentence**: The paper determines the associated variety (a Jordan-class closure in the nilpotent cone) of every simple affine vertex algebra L_k(g) at rational level k > -h^∨, using Bala-Carter theory and covering Barbasch-Vogan duality, and states that this confirms a conjecture of Shan-Yan-Zhao in simply laced types and extends it to all types.
- **In plain words**: This work concerns a classification problem in the algebra of symmetries of physics-style "vertex algebras," which are built from Lie algebras. For each simple Lie algebra and each allowed rational "level" (a parameter controlling the algebra), the authors identify a geometric shadow of the algebra, called its associated variety, as a specific set of matrices. The abstract says they do this explicitly by combining two classical tools from Lie theory, Bala-Carter theory and Barbasch-Vogan duality.
- **Why it matters**: It settles a question that was posed as a conjecture by other authors, so it matters to researchers tracking how representation-theoretic invariants of vertex algebras relate to nilpotent orbits. The text itself does not describe applications beyond this classification, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - Simple Lie algebra: a basic symmetry structure in continuous symmetry groups, classified by root systems.
- Vertex algebra: an algebraic structure modeling chiral (one-dimensional, conformal) quantum field theory; L_k(g) is its simple quotient at level k.
- Level k: a number that parameters the algebra; k > -h^∨ (h^∨ the dual Coxeter number) is the range considered.
- Associated variety: a geometric object (an affine variety) attached to a vertex algebra, here a closure of a Jordan class inside the nilpotent cone.
- Nilpotent orbit / Jordan class: sets of matrices with the same Jordan-form type; Bala-Carter theory labels these orbits.
- Barbasch-Vogan duality: an order-reversing correspondence between nilpotent orbits of a Lie algebra and its Langlands dual.
- Simply laced: types A, D, E, where all roots have the same length; the conjecture was proved there first. · level: research-level

<details><summary>Original abstract</summary>

For every finite-dimensional complex simple Lie algebra $\mathfrak{g}$ and rational level $k>-h^\vee$, we determine the associated variety of the simple affine vertex algebra $L_k(\mathfrak{g})$, which is the closure of a Jordan class. Using Bala-Carter theory and covering Barbasch-Vogan duality, we determine this class explicitly. This proves the conjecture of Shan-Yan-Zhao (arXiv:2507.09254, arXiv:2606.08990) in simply laced types and extends it to all types.

</details>

### [Arthur Packets, Harder-Narasimhan Filtrations, and Quantum Circuit Synthesis](https://arxiv.org/abs/2612.33511)
*Clifton L. R. Cunningham, Ali A. A. Mahmoud, James Steele* · `math.RT` · arXiv:2612.33511v1 · relevance 0.15

- **In one sentence**: The paper proves the Closure-Order Conjecture for all pure classical groups using new geometric results from the local Langlands program, and uses these to extend bounds on how far local components of automorphic representations are from being tempered, as needed for quantum circuit synthesis.
- **In plain words**: This paper is about a deep question in pure mathematics, the study of symmetry groups and their representations, and it claims an application to quantum computing. The authors prove a conjecture about how certain geometric families of objects are ordered by inclusion, for a broad class of groups. They then use this to widen the range of cases where known limits apply, limits that matter for how quantum computers can be programmed with circuits.
- **Why it matters**: The abstract connects a pure-math result to quantum circuit design, which is an unusual bridge. The text is only the abstract, so it does not show how strong the quantum-computing consequences are or how the bounds are used in practice; that link is an open question for a reader to check in the full paper.
- **Background needed**: - Representation theory: studying groups (abstract symmetries) by how they act on vector spaces.
- Local Langlands program: a large web of conjectures relating representations of groups over local fields to Galois symmetry.
- Arthur packets: families of representations predicted by Arthur's conjectures, a refinement of the Langlands framework.
- Tempered representations: a 'well-behaved' class of representations; the paper bounds how far others deviate from this.
- Harder-Narasimhan filtrations: a way of splitting geometric objects into layered pieces ordered by a stability measure.
- Closure-Order Conjecture: a predicted description of which geometric families lie inside the closure of others.
- Pure classical groups: specific families of matrix-type symmetry groups (orthogonal and symplectic types).
- Quantum circuit synthesis: writing a quantum algorithm as a sequence of basic gates. · level: research-level

<details><summary>Original abstract</summary>

This paper applies new geometric results in the local Langlands program to two problems in quantum computing. For this application, we prove the Closure-Order Conjecture for all pure classical groups and we extend the scope of bounds on the failure or temperedness of local components of automorphic representations required for circuit synthesis in current and proposed models of quantum computing.

</details>

## Number theory

### [On Tate--Shafarevich groups of one-dimensional families of semi-abelian varieties over global function fields](https://arxiv.org/abs/2612.35366)
*Ziyang Zhang* · `math.AG` · arXiv:2612.35366v1 · relevance 0.14

- **In one sentence**: The paper studies Tate–Shafarevich groups of constant semi-abelian varieties over the function field of a curve over a global function field in characteristic p, proving finiteness under suitable hypotheses (including p-primary torsion in the abelian case) and giving an example with an infinite group using a wound unipotent group over a supersingular elliptic curve.
- **In plain words**: This paper is about a counting question in arithmetic: given a family of algebraic groups (geometric objects with a group law) over a function field, how many solutions to certain equations exist that look locally solvable everywhere? The authors show that, under suitable conditions, this collection of "locally trivial" objects is finite, extending earlier results from number fields to function fields. They also find one case, built from a special kind of unipotent group over a supersingular elliptic curve, where the collection is infinite.
- **Why it matters**: It extends known finiteness theorems (Harari–Szamuely, Saïdi–Tamagawa) from number fields and the prime-to-p part to function fields and the p-primary part, and the infinite example marks where such finiteness can fail. The text does not say how broadly these results will be used, so their wider impact is uncertain.
- **Background needed**: - Global function field: the field of rational functions on a curve over a finite field, the function-field analogue of the rational numbers.
- Semi-abelian variety: an algebraic group built from an abelian variety (like an elliptic curve) and a torus, with a group law.
- Tate–Shafarevich group: the set of objects that are locally trivial at every completion (local place) but not globally trivial; measures a failure of a local-global principle.
- Characteristic p and p-primary torsion: arithmetic in which p-fold sums vanish; the p-part is the special case that is harder to handle.
- Supersingular elliptic curve: a curve with unusually large kernel for multiplication by p, a special case in characteristic p.
- Wound unipotent group: a non-split, "non-toric" type of unipotent algebraic group. · level: research-level

<details><summary>Original abstract</summary>

Let $C$ be a smooth geometrically integral curve over a global function field $k$ of characteristic $p>0$, and let $K=k(C)$. We study Tate--Shafarevich groups defined by local triviality at the completions of $K$ associated with closed points of $C$. Under suitable hypotheses, we prove their finiteness for constant semi-abelian varieties, extending results of Harari and Szamuely over number fields to global function fields. In the abelian case, our results include the $p$-primary torsion and extend the prime-to-$p$ finiteness theorem of Sa\"{\i}di and Tamagawa. Finally, we exhibit a constant smooth connected wound unipotent group with an infinite Tate--Shafarevich group over a supersingular elliptic curve.

</details>

### [Elligator Prime in Genus Two: Injective Encodings to Hyperelliptic Curves and Their Jacobians](https://arxiv.org/abs/2612.33992)
*Mojtaba Fadavi, David Jao* · `math.AG` · arXiv:2612.33992v1 · relevance 0.14

- **In one sentence**: The paper gives injective encodings from field elements into genus-two hyperelliptic curves and their Jacobians, using a one-parameter family of curves tangent to the given curve at an admissible fixed point, with no assumption on rational 2-torsion.
- **In plain words**: The paper studies how to map ordinary numbers from a finite field onto points of a certain kind of algebraic curve, in a way that each point is hit by at most one number and the map can be reversed efficiently. This matters for cryptography, where such maps are used to hash data or generate keys onto curves. The authors extend an earlier method, previously known for elliptic curves, to the harder genus-two case and report encodings covering about half of the curve's rational points and about one eighth of the elements of its Jacobian.
- **Why it matters**: Earlier injective encodings for genus-two curves only worked for special families with extra symmetry, forced points of order two, or needed congruence conditions on the field size; this work claims to remove those restrictions. Its relevance to cryptographic protocols that use genus-two Jacobians is plausible from the abstract, but the text does not assess any practical impact.
- **Background needed**: - Finite field: a set of numbers closed under addition and multiplication modulo a prime, used as the arithmetic base of cryptography.
- Hyperelliptic curve of genus two: a curve given by y^2 = (polynomial of degree 5 or 6), a more complex cousin of an elliptic curve.
- Rational point: a point on the curve whose coordinates lie in the field.
- Jacobian: a higher-dimensional group built from the curve, whose elements are used in cryptographic protocols.
- Injective encoding: a map from field elements to curve points where distinct inputs give distinct outputs, with an efficient inverse.
- Icart's encoding and Elligator: earlier constructions for elliptic curves that this work adapts.
- Torsion and Weierstrass points: special points of finite order, and points fixed by the curve's involution, whose rationality affects which constructions work. · level: research-level

<details><summary>Original abstract</summary>

Injective encodings map field elements to points of a curve so that every point in the image has exactly one preimage, and the preimage can be recovered efficiently. For elliptic curves, the recent Elligator Prime construction builds such encodings without any assumption on rational torsion. For hyperelliptic curves of genus two, however, the known injective encodings apply only to special families, which rely on extra symmetries, in most cases force points of order two in the Jacobian, and require congruence conditions on the field size. In the spirit of Icart's encoding, we intersect a hyperelliptic curve of genus two with a one-parameter family of curves that touch it three times at a fixed point; the remaining intersections are the roots of a cubic, and one quadratic character decides when exactly one of them is rational. The fixed point must be admissible: a rational point satisfying one explicit algebraic condition. This approach yields (i) an injective encoding into hyperelliptic curves of genus two, with about half of the rational points in the image and an efficient inverse; (ii) an injective encoding onto about one eighth of the elements of the Jacobians of these curves, with an efficient inverse; (iii) a polynomial-time search for the admissible points of a given curve, and a construction of curves together with an admissible point. The construction requires no assumption on rational $2$-torsion in the Jacobian and applies to both odd- and even-degree models, including curves without a rational Weierstrass point.

</details>

## Algebraic geometry

### [Moduli spaces of semistable sheaves on primitive symplectic surfaces](https://arxiv.org/abs/2612.33188)
*Filippo Papallo* · `math.AG` · arXiv:2612.33188v1 · relevance 0.22

- **In one sentence**: The paper shows that, under numerical conditions, moduli spaces of Gieseker semistable sheaves on a projective primitive symplectic surface (a K3 surface with configurations of (-2)-curves contracted) have normalisations that are primitive symplectic varieties, proved by comparing them with moduli spaces of twisted semistable perverse coherent sheaves on the minimal resolution K3 surface.
- **In plain words**: The paper studies families of geometric objects, called sheaves, that are built on a special kind of surface: a smooth-ish surface obtained from a K3 surface by squeezing certain patterns of curves down to points. These families form spaces that can be described as "moduli spaces." The authors show that, when certain counting conditions hold, the cleaned-up versions of these spaces have the same kind of structure as hyperkähler manifolds, which are a central type of shape in geometry, even though they are singular.
- **Why it matters**: Hyperkähler-type spaces are a major object of study in algebraic and complex geometry, and extending their theory to singular versions is a natural step in understanding them. The method works by relating the singular spaces to smooth ones on the resolving K3 surface, which is a useful bridge; the wider consequences for the field are not stated in the text, so I cannot say more about them.
- **Background needed**: - K3 surface: a special smooth complex surface with trivial canonical bundle, the basic building block here.
- (-2)-curves: smooth rational curves with self-intersection -2 on a surface; contracting them produces singularities.
- Primitive symplectic variety (PSV): a singular analogue of a hyperkähler manifold, which is a compact space with a nondegenerate holomorphic 2-form.
- Sheaf: a algebraic object generalising a vector bundle; moduli space: a space parametrising such objects up to isomorphism.
- Gieseker semistability: a stability condition that selects well-behaved sheaves, giving a compact moduli space.
- Minimal resolution: a smooth surface mapping onto the singular one, replacing singular points with curves.
- Perverse coherent sheaves: a generalisation of sheaves that allows the comparison across the resolution.
- K3^[n]-type: the deformation type of Hilbert schemes of n points on a K3 surface, a standard model for hyperkähler manifolds. · level: research-level

<details><summary>Original abstract</summary>

A primitive symplectic surface is a compact surface $\Sigma$ obtained from a K3 surface $S$ by contracting finitely many configurations of $(-2)$-curves. In this paper, we study moduli spaces of Gieseker semistable sheaves on a projective such $\Sigma$ and show that, under suitable numerical conditions, their normalisations are primitive symplectic varieties (PSVs), i.e. the singular analogues of hyperk\"ahler manifolds. The main idea of the proof is to compare various moduli spaces via the minimal resolution $\pi : S\to\Sigma$: indeed, each such normalisation is the contraction of a moduli space of twisted semistable perverse coherent sheaves on $S$, which is a hyperk\"ahler manifold of $\mathrm{K3}^{[n]}$-type.

</details>

### [Linear Optimization Degrees of Varieties](https://arxiv.org/abs/2612.32434)
*Madeleine Goertz* · `math.AG` · arXiv:2612.32434v1 · relevance 0.19

- **In one sentence**: The paper determines the algebraic degree of linear optimization over linear sections of real algebraic varieties, bounds it by polar degrees of the projective closure, and gives an exact formula for sectional LO degrees of Segre-Veronese varieties.
- **In plain words**: The paper studies how many complex solutions are generally needed to find the best point on a shape defined by polynomial equations when we only look at a flat slice of it and optimize a linear function. It shows that this count is bounded above by a related quantity called the polar degree, and that the gap between the two can be large for a family of shapes called Segre-Veronese varieties. For those shapes the authors give an exact formula.
- **Why it matters**: The text links the counting results to the algebraic complexity of computing the Wasserstein distance to independence models in statistics, which gives a concrete application. The stated bounds are new results from the paper, but the text does not say how large the practical impact is.
- **Background needed**: - Algebraic variety: the solution set of polynomial equations, a geometric shape.
- Linear section: the intersection of such a shape with a flat subspace (a linear slice).
- Linear optimization (LO) degree: a count of the critical points of a linear function on the shape, measuring how hard the optimization is algebraically.
- Polar degrees: standard geometric invariants of a projective variety used as upper bounds.
- Segre-Veronese varieties: a standard family of algebraic varieties built from products of projective spaces and polynomial powers.
- Wasserstein distance: a way to measure how far apart two probability distributions are; independence models are statistical models where variables are unrelated. · level: research-level

<details><summary>Original abstract</summary>

We determine the algebraic degree of linear optimization over linear sections of a real algebraic variety. These degrees are bounded above by the polar degrees of the projective closure. The gap can be large, as shown by our analysis for Segre-Veronese varieties. We derive an exact formula for the sectional LO degrees of arbitrary Segre-Veronese varieties. This yields new bounds for the algebraic complexity of computing the Wasserstein distance to independence models in statistics.

</details>

## Topology

### [The Bottleneck Distance: Clarifications, Examples, and Limitations](https://arxiv.org/abs/2612.33017)
*Chuan-Shen Hu* · `math.AT` · arXiv:2612.33017v1 · relevance 0.26

- **In one sentence**: An expository note giving a set-based, matching-style treatment of the bottleneck distance between persistence diagrams, with proofs of its pseudometric properties, a discussion of completeness on finite diagrams, and examples of its limitations.
- **In plain words**: This paper is a careful, teaching-oriented explanation of a standard way to measure how different two shapes-of-data summaries are, called persistence diagrams, which are produced by topological data analysis. The bottleneck distance is the measure in question, and the authors explain it from its basic definitions. They also show, through explicit examples often inspired by digital images, several ways in which the measure falls short.
- **Why it matters**: Persistence diagrams and the bottleneck distance are widely used to compare data across many applied fields, so a clear, rigorous explanation of what the measure does and does not guarantee is useful. The text itself is a tutorial and does not claim new results beyond clarifications and examples.
- **Background needed**: - Metric space basics: what a distance function is, and what a pseudometric (a distance that can give zero for distinct objects) is.
- Persistence diagrams: a summary of features (such as loops or holes) in data, recorded as points showing when each feature appears and disappears across a range of scales.
- Matchings and infima: pairing up points between two diagrams and taking the best (smallest) worst-case pairing cost.
- Completeness: whether every Cauchy sequence (a sequence whose terms get arbitrarily close together) converges within the space.
- Multisets versus sets: whether repeated points are counted, which the paper handles by using sets. · level: intermediate

<details><summary>Original abstract</summary>

The bottleneck distance is one of the most widely used metrics for comparing persistence diagrams in topological data analysis. Beginning with a motivating discussion of how persistence diagrams arise from data and why they should be compared, this expository note provides both a conceptual introduction to and a detailed mathematical discussion of the bottleneck distance for readers with a basic background in mathematical analysis. By representing persistence diagrams as sets rather than multisets, we present a matching-based formulation that clarifies several technical aspects of the definition and leads to accessible proofs of its basic pseudometric properties. We also give an elementary discussion of the completeness behavior of the bottleneck distance on finite persistence diagrams and illustrate several limitations through explicit examples motivated in part by digital image analysis. Our aim is to provide an accessible entry point to the metric geometry of persistence diagrams and its applications to topological data analysis.

</details>

### [Norms on Multiparameter Persistence Modules with Applications to Morphological Image Analysis](https://arxiv.org/abs/2612.32758)
*Kun-Siang Yu, Kaitlin Keegan, Chuan-Shen Hu* · `math.AT` · arXiv:2612.32758v1 · relevance 0.15

- **In one sentence**: The paper builds bifiltrations of digital images by combining intensity thresholding with morphological operations, and defines norms and pseudonorms on vector spaces inside multiparameter persistence modules to measure how long individual algebraic elements persist, with an application to firn image data.
- **In plain words**: Scientists often analyze images by looking at how bright or dark regions form and merge, but this alone says little about the size, shape, and location of those regions. This paper combines two steps, cutting an image at different brightness levels and reshaping its regions with standard image-processing operations, to track topological features across two settings at once. It then proposes a way to measure how persistent individual features are, and applies this to images of firn (compacted snow found in glaciers and ice sheets).
- **Why it matters**: It offers a mathematical way to tie geometric image information, such as shape and size, to topological features that persist across changing parameters. The text does not report how well the approach performs against other methods, so its practical value is not yet established from this description alone.
- **Background needed**: - Persistent homology: a method that tracks holes, loops, and connected pieces as a shape or image is gradually filtered, recording when each feature appears and disappears.
- Filtration: a nested family of shapes or sets, often obtained by thresholding pixel intensities.
- Multiparameter persistence: a version that uses two or more filtration parameters at once, which is richer but mathematically harder than the single-parameter case.
- Persistence module: the algebraic object that stores the topological information across all parameter values.
- Norm and pseudonorm: measures of "size" on vector spaces; a pseudonorm is a relaxed version that can assign zero size to nonzero elements.
- Mathematical morphology: image operations such as erosion and dilation that reshape regions using a structuring element.
- Firn: partly compacted snow, an intermediate stage before glacier ice. · level: research-level

<details><summary>Original abstract</summary>

Persistent homology provides an algebraic framework for characterizing topological changes along filtrations. Although sublevel-set filtrations naturally arise from pixel intensities in digital images, the resulting persistence information does not explicitly represent the shapes, sizes, and spatial locations of the corresponding topological structures. In this paper, we investigate the relationship between mathematical morphology and multiparameter persistent homology by combining intensity thresholding and morphological operations to construct bifiltrations of digital images and studying the associated persistence modules. We introduce a framework for defining norms and pseudonorms on vector spaces within persistence modules, providing a means of characterizing the persistence of individual algebraic elements across filtration parameters. This framework connects the algebraic structure of persistence modules with the geometric information encoded by morphological operations. We further apply it to firn image data, showing how morphological and topological information can be integrated into a unified approach to digital image analysis.

</details>

## Dynamical systems

### [Sinai billiards and the Lorentz gas in dimension three](https://arxiv.org/abs/2612.34990)
*Giovanni Canestrari, Shuang Chen, Carlangelo Liverani* · `math.DS` · arXiv:2612.34990v1 · relevance 0.19

- **In one sentence**: The paper proves exponential mixing for the billiard map of 3D Sinai billiards with finite horizon and spherical scatterers, and uses this to obtain a central limit theorem for the finite-horizon Lorentz gas, via a one-step expansion for a new boundary functional that accounts for the anisotropy of standard pairs.
- **In plain words**: The paper studies a idealized model of a ball bouncing around a table with round obstacles in three dimensions, where the obstacles are spaced so that no straight path escapes forever. The authors show that the bouncing dynamics forget their starting conditions at an exponential rate, which is a strong form of randomness-like behaviour. They use this to prove that, over long times, the cumulative motion of a particle in a random-looking array of scatterers follows a bell-curve (normal) distribution.
- **Why it matters**: Results like this put the statistical behaviour of these models on rigorous footing, which matters for the foundations of statistical mechanics and diffusion in gases. The text does not claim wider implications, and the reach beyond this model class is not stated.
- **Background needed**: - Billiard: a point particle moving in straight lines and bouncing elastically off fixed walls or obstacles.
- Sinai billiard: a billiard with convex (here spherical) obstacles, which produces chaotic motion.
- Finite horizon: obstacles are arranged so that no infinitely long free flight exists.
- Lorentz gas: a model of a particle diffusing among fixed scatterers, used to study diffusion.
- Mixing (exponential): the system's state decorrelates quickly over time, so distant-in-time observations become nearly independent.
- Central limit theorem (CLT): sums of such weakly dependent quantities approach a normal (bell-curve) distribution.
- Billiard map: the discrete map recording successive collision positions and angles.
- Standard pairs: a technical tool describing families of nearby trajectories used to measure how the dynamics spread out. · level: research-level

<details><summary>Original abstract</summary>

We show that the billiard map of Sinai billiards with finite horizon and spherical scatterers in 3D is exponentially mixing. This allows us to establish a CLT for the Lorentz gas with finite horizon. Our methods are based on a one-step expansion for a new boundary functional which takes into account the anisotropy of standard pairs and do not require any assumption on the complexity.

</details>

### [Ivrii's Conjecture for 3-periodic multidimensional outer billiards](https://arxiv.org/abs/2612.31983)
*Anastasiia Sharipova* · `math.DS` · arXiv:2612.31983v1 · relevance 0.19

- **In one sentence**: The paper proves the 3-periodic case of Ivrii's conjecture for multidimensional outer (symplectic) billiards in any even dimension, showing each boundary point lies on at most one 3-periodic trajectory, via a purely geometric argument that also gives a new proof in the planar case.
- **In plain words**: This paper studies a mathematical game played with a convex shape: you draw a point outside the shape, reflect it around the shape's boundary, and ask when the motion repeats after a fixed number of steps. The authors prove a specific conjecture (due to Ivrii) for the simplest repeating pattern, the one that closes after three steps, in any even number of dimensions. They also show that no boundary point can belong to more than one such three-step loop, and they do this using geometry alone.
- **Why it matters**: The text gives only the abstract, so its wider importance is unclear from it. It is a targeted result on a known conjecture, and the claim that the proof is new even for the planar (two-dimensional) case is the main point of interest for specialists in billiard dynamics.
- **Background needed**: - Billiards: a point moves by repeated reflection off a boundary curve; here it is an "outer" version, where the point is reflected around a convex shape from outside.
- Periodic trajectory: a path that returns to its starting point and repeats; a "3-periodic" one closes after three reflections.
- Symplectic geometry: the mathematical structure of phase space that the outer billiard map preserves; "even dimension" is needed for it.
- Ivrii's conjecture: a claim about how periodic trajectories are distributed or limited on the boundary, originally posed for billiards.
- Dimension: the statement is for shapes in higher-dimensional spaces, not only the plane. · level: research-level

<details><summary>Original abstract</summary>

We give a proof for 3-periodic Ivrii's conjecture for outer (symplectic) billiards in any even dimension. Moreover, we prove an even stronger statement that any boundary point belongs at most to one 3-periodic trajectory. The proof is purely geometric, and it is also a new proof for the planar case.

</details>

## Combinatorics

### [On subgraph thresholds in random Cayley sum graphs](https://arxiv.org/abs/2612.35498)
*Felix Joos, John Larkin, Let\'icia Mattos* · `math.CO` · arXiv:2612.35498v1 · relevance 0.13

- **In one sentence**: The paper studies subgraph thresholds in random Cayley sum graphs over prime cyclic groups, showing they match binomial random graphs for cliques and cycles but differ for complete bipartite graphs K_{s,t}, using a linear-algebra rank method.
- **In plain words**: The paper asks how well a random graph built from a random set of numbers behaves like a standard random graph, a question Ben Green raised in 2005. A graph is built on the integers modulo a prime, joining two points when their sum lands in a randomly chosen set. The authors find that for small cliques and for cycles, the point where such subgraphs first appear matches the usual random graph, while for complete bipartite graphs the point differs.
- **Why it matters**: It addresses a specific open question about how far a structured random model can imitate the standard random graph, which is a central object in combinatorics. The authors say the bipartite difference is surprising, and the linear-algebra counting method may be useful beyond this setting; the text does not say more about wider impact.
- **Background needed**: - A graph is a set of points (vertices) joined by edges.
- A random graph G(n,p): each pair of vertices is joined independently with probability p.
- A subgraph threshold: the edge probability p at which a fixed small pattern (clique K_k, cycle C_l, or complete bipartite K_{s,t}) typically first appears.
- Cayley sum graph over Z_n (integers mod a prime n): vertices are residues, and x and y are joined when x+y lies in a fixed set S.
- Sumset: the set of all sums x+y with x, y in given sets; rank of a matrix over a field is the number of independent rows, used here to bound how many sum collisions can occur. · level: research-level

<details><summary>Original abstract</summary>

For $n \geq 3$ prime and $S \subseteq \mathbb{Z}_n$, the Cayley sum graph $\Gamma_S$ has vertex set $\mathbb{Z}_n$, with two distinct vertices $x,y$ adjacent if and only if $x+y \in S$. In 2005, Green asked the following question: to what extent does choosing a $p$-random subset $S \subseteq \mathbb{Z}_n$ and forming $\Gamma_S$ simulate the selection of a binomial random graph on $n$ vertices? Motivated by this problem, we show that in the random Cayley sum graph $\Gamma_p$, the thresholds for containing $K_k$ and $C_\ell$ coincide with those in $G_{n,p}$ for all $3 \le k = o(\log n)$ and $5 \le \ell \le n/15$. For cycles, this follows from a deterministic statement: if $n$ is sufficiently large, then $\Gamma_S$ contains $C_\ell$ for every such $\ell$ and every 4-set $S$. In contrast, and perhaps surprisingly, the thresholds differ for $K_{s,t}$ whenever $2 \le s \le t \le e^{O(s)}$ and $st =o(\log n)$. Inspired by the work of Green, our main tool is a linear-algebraic method for counting sets and pairs of sets with small restricted sumsets, based on rank bounds for matrices which encode sumset collisions.

</details>

### [Sharp bounds on the strong clique number of graphs with excluded minors](https://arxiv.org/abs/2612.32990)
*Jian Lu, Xiang-Feng Pan* · `math.CO` · arXiv:2612.32990v1 · relevance 0.11

- **In one sentence**: The paper shows that a known upper bound on the strong clique number of K_k-minor-free graphs with maximum degree Δ is attained for k ≥ 5 and large Δ, and gives a sharp bound with an explicit constant for K_{s,t}-minor-free graphs, with consequences for strong chromatic index of weakly chordal graphs.
- **In plain words**: The paper studies how large a "strong clique" can be in a network (a graph of nodes joined by links) that avoids certain fixed small patterns, called excluded minors, and where no node has more than Δ links. Earlier work gave an upper limit and an example that came close; this paper shows that the example is actually as large as possible in the stated cases, and pins down the exact limit for another family of forbidden patterns. The results also carry over to a measure of how many colours are needed to schedule links so that conflicting links get different colours.
- **Why it matters**: Sharp bounds close the gap between a proven upper limit and a matching construction, so the question is settled rather than left open. The link to scheduling (strong chromatic index) gives it practical relevance in combinatorial optimisation, though the text does not describe applications beyond this.
- **Background needed**: - Graph: nodes connected by edges (links).
- Maximum degree Δ: the largest number of edges meeting at any single node.
- Clique: a set of items that are all mutually connected; here a "strong clique" is a set of edges where any two are either touching or joined by a further edge.
- Minor: a smaller graph obtained by deleting, shrinking edges, or removing nodes; a K_k-minor-free graph contains no K_k in that sense. Excluding minors means forbidding those small structures.
- Strong chromatic index: the fewest colours needed to colour edges so that edges in a strong clique (or nearby conflicting edges) get different colours.
- Weakly chordal graph: a graph with no long induced holes or antiholes of a certain kind.
- Sharp bound: an upper limit that cannot be improved, shown by a matching example. · level: research-level

<details><summary>Original abstract</summary>

A strong clique in a graph is a set of edges such that any two share an endpoint or have endpoints joined by an edge. Cames van Batenburg et~al.\ (\emph{J. Graph Theory}, 2022) proved that every \(K_k\)-minor-free simple graph of maximum degree \(\Delta\) has strong clique number at most \((k-1)(\Delta+1)\) and constructed examples with strong clique number \((k-1)\Delta-(k-2)\). We show that their construction is extremal for \(k\ge5\) and sufficiently large \(\Delta\). In addition, for \(K_{s,t}\)-minor-free simple graphs with \(2\le s\le t\) and sufficiently large \(\Delta\), we prove a sharp upper bound of the form \((s+t-1)\Delta-c_{s,t}\) on the strong clique number and determine \(c_{s,t}\) explicitly. These results yield sharp bounds on the strong chromatic index of weakly chordal graphs with the same excluded minors.

</details>

## Numerical analysis

### [An enthalpy-conservative mixed finite element method for the Stefan problem on moving meshes](https://arxiv.org/abs/2612.34144)
*Zijie Chen, Si Xiao* · `math.NA` · arXiv:2612.34144v1 · relevance 0.15

- **In one sentence**: A mixed finite element scheme for the Stefan problem on fitted moving meshes that conserves enthalpy at both semi-discrete and fully discrete levels in 1D and 2D, with an entropy identity and conditional second-order error estimates for the entropy defects.
- **In plain words**: The paper studies how to simulate melting and freezing, where a boundary between solid and liquid moves as heat flows. The authors build a numerical method that keeps track of the total heat (enthalpy) exactly in the discrete calculation, so no heat is created or lost by the numerics. They report that the method converges at nearly second-order accuracy in tests and handles open interfaces with moving contact points and non-circular closed interfaces.
- **Why it matters**: Getting heat balance right at the moving boundary is a basic requirement for trustworthy phase-change simulations, which matter in engineering and materials work. The text does not say how the method compares with existing schemes, so its wider significance beyond this setting is unclear.
- **Background needed**: - Stefan problem: a model of heat flow where a phase boundary (e.g., ice-water) moves over time.
- Enthalpy: the total heat content of a region; conserving it means the numerics neither create nor destroy heat.
- Finite element method: a standard way to approximate solutions of differential equations by splitting space into small pieces (a mesh).
- Mixed formulation: treating two quantities (here inverse temperature and heat flux) as separate unknowns to be solved for together.
- Moving mesh: the grid of pieces is deformed to follow the interface.
- Onsager variational principle: an energy-dissipation framework used to derive the equations.
- Convergence order: how fast the error shrinks as the grid and time step are refined; second order means error drops roughly by a factor of four when both halve. · level: research-level

<details><summary>Original abstract</summary>

We present an enthalpy-conservative mixed finite element method for solving the Stefan problem on fitted moving meshes. We first derive a mixed formulation of the Stefan problem using the Onsager variational principle, treating the inverse absolute temperature and heat flux as independent variables. In the spatial discretization, we recover the interface fluxes from the discrete heat equations and use them in the Stefan condition. For the time discretization, we replace the midpoint mass matrix by the mean of the mass matrices at the two time levels. We prove that the proposed method preserves the enthalpy balance at both the semi-discrete and fully discrete levels in one and two dimensions. We further derive an identity that identifies two sources of enthalpy imbalance, arising from the interface flux approximation and the time discretization on moving meshes. The mixed formulation also allows us to establish a fully discrete entropy identity and conditional second-order estimates for the spatial and temporal entropy defects. Numerical examples show that the method achieves nearly second-order convergence in the temperature and heat flux $L^2$ errors and the interface position error under joint space-time refinement. The numerical results also show that variational flux recovery improves the accuracy of the interface flux and velocity, while the mass matrix correction eliminates the remaining enthalpy imbalance. Further experiments demonstrate the applicability of the method to open interfaces with moving contact points and non-circular closed interfaces.

</details>

### [Discrete Kernels in Mixed Finite Elements for Elasticity and Stokes Flow: Stability, Locking, and Multigrid Convergence](https://arxiv.org/abs/2612.32649)
*Young-Ju Lee, Jongho Park* · `math.NA` · arXiv:2612.32649v1 · relevance 0.14

- **In one sentence**: Analyzes how discrete kernels of mixed finite element spaces (BDM, RT, PEERS, and a new element) for weakly symmetric elasticity and pseudostress Stokes flow govern stability, locking, and uniform multigrid convergence on triangles and tetrahedra.
- **In plain words**: This paper is about computer methods for simulating how solids deform and how fluids flow, which split the problem into stress and displacement unknowns and must be solved on a mesh of small cells. The authors compare several standard cell designs and build a new one that keeps the displacement and rotation spaces piecewise constant and adds only the extra values needed to capture continuous piecewise linear multiples of the identity. They show that the set of functions a discrete method cannot see (its discrete kernel) controls whether the method is stable, avoids locking, and lets an iterative multigrid solver converge at a rate that does not degrade with mesh size.
- **Why it matters**: It ties the design of the discretization to the performance of the solver that runs on it, which matters for reliable large-scale simulation of nearly incompressible materials. The text reports uniform convergence on quasi-uniform meshes for the new element, but the scope is limited to those mesh conditions and to the specific formulations named, so broader impact is uncertain.
- **Background needed**: - Finite element method: splitting a domain into small cells (triangles or tetrahedra) and approximating the unknown fields with simple polynomials on each cell.
- Mixed formulation: solving for two coupled unknowns at once (here stress and displacement), which needs stability conditions.
- Kernel of an operator: the set of inputs it maps to zero; in discretizations, the discrete kernel may differ from the continuous one.
- Locking: a spurious loss of accuracy when a material is nearly incompressible, caused by poor approximation of the kernel.
- Multigrid: an iterative solver that works on a hierarchy of coarser and finer meshes; "uniform convergence" means the iteration count stays bounded as the mesh is refined.
- Weakly symmetric elasticity and pseudostress Stokes flow: the stress-based formulations of solid mechanics and fluid flow studied here.
- Block preconditioner and subspace correction: algebraic tools for building and analyzing the iterative solver. · level: research-level

<details><summary>Original abstract</summary>

We investigate how finite element discretizations inherit the stability properties associated with continuous kernels, and how this affects mixed stability, locking, and multigrid convergence. In particular, we compare the lowest-order Brezzi--Douglas--Marini and Raviart--Thomas spaces, the Raviart--Thomas space of order one, and PEERS for weakly symmetric elasticity and pseudostress Stokes on triangles and tetrahedra. We provide a unified view of how the kernels of the discrete operators affect mixed stability and locking-free approximation. We also construct a finite element that retains the piecewise constant displacement and rotation spaces and adds only the facet moments needed to represent continuous piecewise linear multiples of the identity. To investigate their effect on multigrid convergence, we derive a common stress problem for the two mixed formulations by constructing block preconditioners based on divergence augmentation. Using a framework of subspace correction methods for sums of singular operators, we show how the approximation of the continuous deviatoric kernel by its discrete counterpart affects the effectiveness of the multigrid smoother and hence the robustness of multigrid convergence. On quasi-uniform meshes, the new element is stable and locking free, and its multigrid method converges uniformly in the mesh size, the number of levels, and the parameter in the stress problem. This work thus establishes a fundamental connection between the design of mixed finite element discretizations and that of their iterative solvers through the properties of discrete kernels.

</details>

## Logic and foundations

### [Modal Logics for Covering Systems in Rough Set Theory](https://arxiv.org/abs/2612.32970)
*Md. Aquil Khan* · `math.LO` · arXiv:2612.32970v1 · relevance 0.16

- **In one sentence**: The paper gives sound and strongly complete Hilbert-style axiomatizations, with finite-model property and decidability, for five modal logics that model covering systems from rough set theory, using bounded morphisms and Kripke-style semantics.
- **In plain words**: The paper studies formal logics for reasoning about "covering" systems, a way of grouping items into overlapping sets that is used in rough set theory, a branch of mathematics for handling vague or incomplete information. The authors write down rule sets (axioms) for five such logics and prove that these rules capture exactly what is true under the intended meaning. They also show that each logic can be checked by a finite procedure.
- **Why it matters**: The work extends the toolkit of modal logic to nonnormal cases, which are systems that do not satisfy the standard closure rules, and shows how relational models and bounded morphisms can handle them. Its direct significance lies mainly for researchers in logic and rough set theory; the text does not claim wider applications.
- **Background needed**: - Modal logic: logic of "necessarily" and "possibly," read over a set of possible worlds.
- Kripke models: worlds plus an accessibility relation that gives meaning to modal statements.
- Rough set theory: approximating sets using indistinguishability; covering systems generalize partitions into overlapping blocks.
- Hilbert-style deductive system: a set of axioms and inference rules from which theorems are derived.
- Soundness and strong completeness: the rules prove exactly the valid formulas, including from premise sets.
- Finite-model property and decidability: any non-theorem has a small counterexample model, so a mechanical check exists.
- Normal vs. nonnormal modal logics: nonnormal ones drop some standard closure properties; the paper relates them to normal systems KTB, S4, KDB, and S5. · level: research-level

<details><summary>Original abstract</summary>

We investigate modal logics for five covering systems in rough set theory, comprising two dual and three nondual systems. We obtain sound and strongly complete Hilbert-style deductive systems using bounded morphic representations, auxiliary Kripke models, and canonical covering constructions. Three of these systems use finitely many axiom schemes, while the other two use infinite families of schemes. Four logics admit alternative deductive characterizations via translations into the normal modal systems KTB, S4, and KDB. We also give an equivalent axiomatization of one logic using theoremhood in $\mathrm{S5}$. All five logics have the finite-model property and are decidable. The results illustrate how relational representations and bounded morphisms can be employed in the study of nonnormal modal logics.

</details>

### [The existence of Michael spaces is independent of ZFC](https://arxiv.org/abs/2612.35402)
*Gabriel Fernandes, Renan Maneli Mezabarba* · `math.GN` · arXiv:2612.35402v1 · relevance 0.15

- **In one sentence**: The paper shows, via a consistency result using countable support iterations of proper forcings with the Laver property, that the existence of a Michael space (a topological space whose product with the irrationals is not normal) is independent of ZFC, settling Michael's problem.
- **In plain words**: This paper is about a long-open question in topology: whether a certain kind of space, called a Michael space, exists. The authors show the answer cannot be settled by the standard axioms of set theory alone, so it depends on which additional assumptions one adopts. They do this by building a specific mathematical model of the set-theoretic universe in which the irrationals behave in a particular way.
- **Why it matters**: Settling a named problem that had stayed open is a notable result on its own, and it shows that some questions about basic topological spaces go beyond what the usual axioms can decide. The text does not say what wider consequences the result has, so beyond that point I am not sure.
- **Background needed**: - Topology: a space is a set with a notion of nearness; "Lindelöf" and "Menger" are covering properties (every open cover has a countable or suitably small subcover).
- The irrationals: real numbers that are not fractions, with their usual topology.
- Product of spaces: pairing each point of one space with each point of another.
- ZFC: the standard axioms of set theory; "independent of ZFC" means neither the statement nor its negation can be proved from them.
- CH (continuum hypothesis): the claim that there is no set size strictly between the countable and the real numbers.
- Forcing: a technique for building new models of set theory by adding objects to an existing one; "proper" and "Laver property" are technical constraints that keep the construction controlled.
- Cardinal invariants (b, d, c): measures of the size of the real line in terms of growth and covering behavior of functions. · level: research-level

<details><summary>Original abstract</summary>

We prove that the existence of a Michael space is independent of $\mathsf{ZFC}$, settling Michael's problem. Starting from $\mathsf{CH}$, we construct a cardinal-preserving forcing extension in which $\mathfrak{b}=\mathfrak{d}=\mathfrak{c}=\aleph_2$ and the product of any Lindel\"of space with the irrationals is Lindel\"of. In particular, the irrationals are productively Lindel\"of but not Menger. We use a countable support iteration of two proper forcings with the Laver property. From a putative counterexample we extract a sequence of reals and consider an initial segment in an intermediate model. The choice of forcing depends on whether one real in that model bounds each term of this initial segment on infinitely many prescribed finite intervals.

</details>

## Mathematical physics

### [Integrable and superintegrable systems in two dimensions](https://arxiv.org/abs/2612.32587)
*A. G. Nikitin* · `nlin.SI` · arXiv:2612.32587v1 · relevance 0.21

- **In one sentence**: The paper gives a complete classification of two-dimensional classical systems with second-order integrability, shows these are integrable but not superintegrable, and constructs polynomial integrals of motion for Post-Winternitz systems with k=2 and k=4.
- **In plain words**: The paper looks at mathematical models of motion in a flat, two-dimensional space, asking when such a system has enough conserved quantities to be solved exactly. It reports a full list of the two-dimensional systems that have second-order integrals of motion, and finds that these are integrable but not superintegrable, meaning they have the conserved quantities needed for solvability but not extra ones beyond that. It also builds specific conserved quantities for two families of systems (Post-Winternitz systems with k=2 and k=4).
- **Why it matters**: The text is a short abstract, so its scope is clear but the details are not. It belongs to the study of exactly solvable systems, a topic with links to classical mechanics and quantum models, but the abstract alone does not show what wider applications follow.
- **Background needed**: - Classical mechanics: a system's motion is described by equations, and a "conserved quantity" (integral of motion) stays constant along any trajectory, such as energy.
- Integrability: a system with enough independent conserved quantities can be solved exactly; "second order" refers to the degree of the conserved quantities (quadratic in momenta).
- Superintegrability: having more conserved quantities than the minimum needed to be integrable.
- Post-Winternitz systems: a family of nonstandard models with a parameter k, here k=2 and k=4.
- Polynomial integrals: conserved quantities written as polynomials in position and momentum. · level: research-level

<details><summary>Original abstract</summary>

The complete classification of the 2d systems with second order integrability is presented. These systems are integrable but not superintegrable. Polynomial integrals of motion for Post-Winternitz systems with $k=2$ and $k=4$ are constructed.

</details>

### [Symplectic leaves of Coulomb branches](https://arxiv.org/abs/2612.35032)
*Ben Webster* · `math.AG` · arXiv:2612.35032v1 · relevance 0.21

- **In one sentence**: The paper classifies the symplectic leaves of rational Coulomb branches of 3d N=4 gauge theories by reducing them to zero-dimensional leaves of smaller Coulomb branches, and applies this to quiver gauge theories including affine type A.
- **In plain words**: The paper studies a family of geometric spaces that come from certain physics theories (three-dimensional gauge theories) and that carry a symplectic structure, which means they split into pieces called symplectic leaves. The authors show that sorting these pieces for a particular class of these spaces can be reduced to a simpler problem on smaller spaces of the same kind. They then apply this to quiver theories, a standard family of such models, and report preliminary links to pieces of a related family of spaces called Higgs branches.
- **Why it matters**: Classifying the leaves organizes the internal structure of these spaces, which matters for the representation-theory and geometry work that Coulomb branches connect to. The text reports only preliminary results on the Higgs branch link, so how far that connection extends is not established here.
- **Background needed**: - Symplectic variety: a space with a closed, nondegenerate 2-form, the kind of structure that appears in classical mechanics; such spaces can be stratified into symplectic leaves.
- Symplectic leaf: a maximal smooth piece of a singular symplectic space on which the symplectic structure is well behaved.
- 3d N=4 gauge theory: a supersymmetric physics model in three dimensions; it has two geometric spaces, a Coulomb branch and a Higgs branch.
- Coulomb branch (Braverman-Finkelberg-Nakajima): a space built from a gauge theory's data, defined via a geometric construction.
- Rational Coulomb branch: a subclass where the construction behaves especially nicely.
- Quiver gauge theory: a model built from a directed graph of vector spaces and maps; affine type A refers to a particular cyclic graph shape.
- Transverse slice: a small cross-section of a space taken perpendicular to a leaf, which captures the local singularity there. · level: research-level

<details><summary>Original abstract</summary>

Coulomb branches of 3-dimensional $\mathcal{N}=4$ gauge theories, as defined by Braverman-Finkelberg-Nakajima, are symplectic singularities, and so have finitely many symplectic leaves. Using a local description of these varieties, we reduce the classification of the symplectic leaves of rational Coulomb branches to that of the zero-dimensional leaves of certain smaller Coulomb branches, and identify their transverse slices with slices in these smaller Coulomb branches. We apply this to quiver gauge theories, including those of affine type A, and give preliminary results relating these slices to leaves of Higgs branches.

</details>

## Optimization and control

### [Learning Mean-field Games of Optimal Stopping via Entropy Regularization](https://arxiv.org/abs/2612.32501)
*Jodi Dianetti, Roxana Dumitrescu, Giorgio Ferrari et al.* · `math.OC` · arXiv:2612.32501v1 · relevance 0.18

- **In one sentence**: Entropy-regularized continuous-time mean-field games of optimal stopping, with actor-critic and direct free-boundary learning methods and convergence rates for best-response and fictitious play iterations.
- **In plain words**: The paper studies problems where many agents each decide when to stop a random process, such as when to sell an asset, and each agent's choice depends on what the crowd is doing. The authors add a small amount of randomness ("entropy regularization") to the decision rule, which makes the problem smoother and easier to solve numerically. They then propose two learning methods that find equilibria from observed paths and rewards, and prove how quickly the iterations converge under certain conditions.
- **Why it matters**: Stopping-time decisions under competition appear in finance, economics and operations research, so a method that learns equilibria from data without full model knowledge may be useful there. The text reports that the new boundary-learning approach reduces exploitability faster than actor-critic in its numerical tests, but the scope of those tests is not described, so practical reach is unclear.
- **Background needed**: - Optimal stopping: choosing the moment to act (e.g., sell or exit) to maximize expected reward from a random process.
- Mean-field game: a model of a very large population of agents whose best choices depend on the average behaviour of the others.
- Equilibrium: a state where no agent can gain by unilaterally changing its strategy; "exploitability" measures how far from equilibrium a strategy is.
- Entropy regularization: adding a randomness penalty so decisions are smooth rather than all-or-nothing; the "temperature" controls the strength of this randomness.
- Free boundary: the unknown threshold in time or state space where stopping becomes optimal.
- Contractivity and convergence rates: conditions under which repeated updates provably approach a fixed point, and how fast (exponentially or polynomially in iteration count n).
- Fictitious play: an iterative learning scheme where each agent best-responds to the historical average of the population.
- Malliavin calculus: a tool from stochastic analysis for computing derivatives of random quantities, used here for gradients. · level: research-level

<details><summary>Original abstract</summary>

Many problems in economics, finance, and operations research involve deciding when to stop a stochastic process, under limited model knowledge and competition from other agents. We study continuous-time mean-field games of optimal stopping algorithmically, using the entropy regularization. First, the regularization yields Lipschitz continuity of the best-response map and its contractivity when the interaction is weak relative to the temperature. Second, we develop actor-critic and direct boundary methods for learning equilibria from observed paths and rewards. The latter, a new approach to free-boundary learning, minimizes the residual of an integral condition, with gradients computed via Malliavin calculus. Third, we establish convergence rates: in the contractive case, best-response iteration and the fictitious play converge exponentially and polynomially, respectively; in the Lasry-Lions monotone regime, fictitious play achieves $O(n^{-1})$ exploitability and $O(n^{-1/2})$ strategy error. These rates quantify how best-response errors affect equilibrium learning. Numerically, direct boundary learning reduces exploitability faster than actor-critic.

</details>

### [Performance Estimation for Horizon-Independent and Non-Euclidean Algorithm Design](https://arxiv.org/abs/2612.33445)
*Dongxuan He, Lucca Mo, Alex L. Wang* · `math.OC` · arXiv:2612.33445v1 · relevance 0.17

- **In one sentence**: Extends computer-assisted performance estimation (PEP) to design projection-free first-order methods for smooth convex optimization that are horizon- and parameter-independent and valid in non-Euclidean geometries, achieving rates of (1+ε)LD²/N (Euclidean) and 1.91LD²/N (non-Euclidean, up to lower-order terms), improving on Frank–Wolfe's 2LD²/N.
- **In plain words**: This paper is about designing step-by-step procedures for finding the best solution to a smooth optimization problem, where each step avoids an expensive "projection" back onto the allowed region. The authors use a computer-assisted method that searches for such procedures and extend it so the resulting methods do not depend on how many steps will be run or on tuning constants. They report new methods whose guaranteed error shrinks faster than the classic Frank–Wolfe method's rate, in both standard and non-standard geometries.
- **Why it matters**: Frank–Wolfe is a widely used method for large problems where projections are costly, so a better guaranteed rate without extra tuning could matter in practice. The text does not show any practical experiments or implementations, so its real-world impact is unclear from this abstract alone.
- **Background needed**: - Smooth convex optimization: minimizing a function with bounded curvature (smoothness L) and a convex feasible region of diameter D.
- First-order method: an algorithm that uses only gradients (slopes) of the objective.
- Projection: mapping a point back onto the feasible set; projection-free methods avoid this step, as Frank–Wolfe does.
- Convergence rate: how fast the error falls with the number of iterations N; here, roughly 1/N, with a smaller constant being better.
- Performance Estimation Problem (PEP): a technique that uses semidefinite programming to compute worst-case guarantees and search for algorithms.
- Non-Euclidean geometry: measuring distances with norms other than the usual straight-line one, which changes how steps are taken.
- Horizon independence: the method does not need to know the total number of steps in advance. · level: research-level

<details><summary>Original abstract</summary>

The Performance Estimation Problem (PEP) offers a computer-assisted framework for discovering novel first-order methods. This paper explores methodological extensions of the standard PEP framework allowing one to enforce useful practical properties such as horizon independence, parameter independence, and validity in non-Euclidean geometries for the discovered algorithms. We develop these ideas in the setting of projection-free smooth convex optimization and construct new projection-free first-order methods that are parameter-independent and horizon-independent. Our new algorithms converge with rate $(1+\epsilon)LD^2/N$ in the Euclidean setting (for any $\epsilon>0$) and $1.91LD^2/N$ in the non-Euclidean setting up to lower order terms, where $L$ is the smoothness of the objective function and $D$ is the diameter of the domain. These rates improve upon the standard $2LD^2/N$ convergence rate of the Frank--Wolfe algorithm.

</details>

## Statistics theory

### [Minimax Rates for Wasserstein Barycenters and Quantile Covariance Kernels: Three Sampling Regimes](https://arxiv.org/abs/2612.35086)
*Nassim Bourarach, Ga\"el Heck, Valentin Patilea* · `math.ST` · arXiv:2612.35086v1 · relevance 0.14

- **In one sentence**: Finite-sample minimax rates for estimating the quadratic Wasserstein barycenter and the quantile covariance kernel from a two-level sample (n distributions, m draws each), covering dense, intermediate and sparse regimes, with estimators based on order statistics and sample splitting.
- **In plain words**: The paper studies how well we can estimate the "average" shape and the variability of a set of distributions when we only get a few observations from each one. Many individuals each contribute a small number of measurements, and the authors work out how the estimation error shrinks as you recruit more individuals or collect more measurements per individual. They find that the best achievable accuracy depends on which of these two resources is limited, and that the usual sample average and sample covariance of the data are not the best choice.
- **Why it matters**: It gives exact rates, with matching lower and upper bounds, for a setting common in distributional data analysis, and it shows that a naive estimator is suboptimal in some regimes. Its relevance beyond statistics theory is not stated in the text, so the wider practical reach is uncertain.
- **Background needed**: - Quantile function: a way of describing a distribution by listing its values at each probability level, from 0 to 1.
- Wasserstein distance (W2): a measure of how far apart two distributions are, based on the cost of moving probability mass.
- Wasserstein barycenter: the distribution that is "average" in this distance; for quantile functions it is given by the mean quantile function.
- Minimax rate: the best error rate that any estimator can guarantee in the worst case over a class of problems.
- Hilbert-Schmidt norm: a size measure for covariance kernels (operators on functions).
- Order statistics: the sorted values of a sample, used here to estimate quantiles.
- Legendre projection: expanding a function in orthogonal polynomial terms.
- Sample splitting: dividing data into independent parts so that shared noise does not bias the estimate.
- Moment matching: a standard technique for proving lower bounds on estimation error.
- Hölder class C^alpha: a smoothness condition on densities, with alpha measuring smoothness. · level: research-level

<details><summary>Original abstract</summary>

We study how accurately the mean and covariance of random quantile functions can be estimated from a fixed number of observations per individual. In our two-level sampling model for distributional data, $n$ individual distributions on a common compact real interval are sampled independently from the same population. We observe $m$ independent draws from each. The mean quantile function determines the quadratic Wasserstein barycenter. We derive finite-sample minimax rates for estimating the barycenter in expected $W_2$ distance and the full quantile covariance kernel in expected Hilbert-Schmidt norm. For all $n \ge 2$ and $m \ge 1$, the minimax risk for each target is of order $n^{-1/2} + m^{-1/2} + \{m\log(2n)\}^{-1/4}$ over arbitrary distributions, including those with atoms. For distributions whose densities are uniformly bounded away from zero and uniformly bounded in $C^\alpha$, with $\alpha > 0$ fixed, the rate is $n^{-1/2} + m^{-(1+\alpha)} + \{m\log(2n)\}^{-(1+\alpha)/2}$. These rates quantify the respective gains from recruiting more individuals and collecting more observations per individual. For fixed $m$, risk decreases with $n$ at the parametric rate in the dense regime but only logarithmically in the intermediate regime. In the sparse regime, nonidentifiability prevents recruiting more individuals from improving the rate, yet the choice of estimator still matters: the sample mean and covariance of empirical quantile functions are suboptimal on both classes. To attain the minimax rates, we use order statistics to estimate Legendre projections of quantile functions without bias. For covariance estimation, we use sample splitting to remove shared sampling noise. Moment matching yields the lower bounds in the sparse and intermediate regimes.

</details>

### [Screening-Guided Multiple Testing for Strong Familywise Error Control](https://arxiv.org/abs/2612.31759)
*Li Yu, Wenge Guo* · `stat.ME` · arXiv:2612.31759v1 · relevance 0.13

- **In one sentence**: The paper develops three two-stage multiple-testing procedures that prioritize screened-in hypotheses while still testing the rest, with finite-sample strong FWER control under stated conditions.
- **In plain words**: When many hypotheses are tested at once, a first pass often screens out the unpromising ones, and the rest get a formal test. This paper asks how to give the screened-in group more of the error budget without losing the chance to find real effects among the screened-out ones. The authors propose three procedures and prove they keep the chance of any false discovery below the target level, under stated conditions.
- **Why it matters**: Two-stage screening is common in genomics and other large-scale studies, so a method that controls false discoveries while reusing the screening information may be useful there. The text presents simulations and an exploratory HIV microarray example, but it does not report how broadly these methods would perform in practice.
- **Background needed**: - Familywise error rate (FWER): the probability of making at least one false discovery across all tests.
- Bonferroni and Holm corrections: standard ways to control FWER by splitting the significance level among tests; Holm is a step-down refinement of Bonferroni.
- Null hypothesis / true-null count: a hypothesis where there is no real effect; the number of such hypotheses is usually unknown and must be estimated.
- Screening statistic: a preliminary score used to select a subset of hypotheses for formal testing.
- Gatekeeping: a rule that tests one family of hypotheses only after another family's results allow it.
- p-value: the probability of data at least this extreme if there were no effect; valid p-values should be super-uniform (not too small under the null).
- Conditional independence and conditional on the screening vector: the guarantees hold after fixing the screening results. · level: research-level

<details><summary>Original abstract</summary>

Two-stage procedures often screen hypotheses before formal testing. We study how to give the selected hypotheses priority while retaining opportunities to detect signals below the screening cutoff. We develop three procedures for strong control of the familywise error rate (FWER). Adaptive two-stage Bonferroni estimates the true-null count in the selected family and uses it in the Bonferroni denominator. Selective gatekeeping uses truncated Holm rejections in the selected family to determine the level available for ordinary Holm in the nonselected family. Data-driven weighted selective testing allocates level across families using the screening statistics and applies adaptive Bonferroni within each family receiving a positive share. We extend the framework to ordered blocks formed by ranking the hypotheses by their screening statistics. We establish finite-sample strong FWER control conditional on the full screening vector and hence unconditionally. Gatekeeping requires conditional super-uniformity of the true-null testing $p$-values, and the adaptive and weighted procedures additionally use conditional independence. Simulations show when adaptation and weighting improve power, when recycling recovers signals missed by screening, and how dependence affects FWER. An exploratory HIV microarray analysis illustrates the resulting level allocations and rejection sets.

</details>

## Statistical methods and applications

### [Adaptive MOSUM: Testing for Multiscale Change-Points in High-Dimensional Time Series](https://arxiv.org/abs/2612.34117)
*Jiaqi Li, Hangcen Zou, Michel Ferreira Cardia Haddad et al.* · `stat.ME` · arXiv:2612.34117v1 · relevance 0.15

- **In one sentence**: The paper proposes an adaptive moving-sum (A-MOSUM) test for multiple change points across many series at once, using an ℓ2-norm aggregation over components and a maximum over locations and window sizes, with a Gaussian approximation and a single scalar calibration term to handle dependence.
- **In plain words**: Many data streams, such as counts recorded for many groups over time, can shift at several moments, and the question is when those shifts happened. This paper describes a statistical method that scans the data with windows of several sizes at once, so it can catch both quickly spaced changes and weak, lasting ones. The authors report theory showing the method is valid and has power when there are many series, and they illustrate it with simulations and with COVID-19 data across age groups in Brazil.
- **Why it matters**: Choosing a window size is a standard difficulty for change-point methods, and this work tries to remove that choice by testing across scales with a calibrated threshold. The method may be of interest to people monitoring many related time series, such as epidemiological or economic indicators, though the text does not show how it compares with other existing approaches.
- **Background needed**: - Change-point detection: finding times where the statistical behaviour of a series changes.
- Moving sum (MOSUM): a statistic that compares sums of observations in windows on either side of each time point.
- Window size (bandwidth): how wide the comparison window is; short windows suit close changes, long ones suit weak changes.
- High-dimensional time series: many series observed over time at once.
- Gaussian approximation: showing that a complicated statistic behaves like a normal (bell-curve) distribution, which allows thresholds to be set.
- Asymptotic validity: the method's error rates are controlled as the sample grows. · level: research-level

<details><summary>Original abstract</summary>

This paper proposes an adaptive moving sum (A-MOSUM) procedure for detecting changes at multiple scales in high-dimensional time series. The moving sum (MOSUM) method is widely used for multiple change-point detection, but its performance depends critically on the choice of window size. Short windows help distinguish closely spaced changes, while long windows help detect weak, isolated changes. The proposed procedure aggregates MOSUM statistics across components using an $\ell^2$-norm and takes the maximum over locations and bandwidths. A central challenge is to account for temporal and cross-sectional dependence in calibrating the multiscale maximum. We establish a Gaussian approximation under weak dependence and show that, after componentwise standardization, a single scalar adjustment suffices to calibrate the entire multiscale scan. With sufficiently many time series, cross-sectional averaging enables accurate calibration even for short temporal windows. We develop a feasible calibration procedure and establish its asymptotic validity and power. For the oracle procedure, we establish consistency of the estimated number and locations of change points and derive uniform error bounds for the estimated jump sizes. We illustrate the proposed method through simulation studies and an analysis of COVID-19 data across age groups in Brazil.

</details>

### [Trigonometric Quantile Regression With Missing Values and Its Impact on Quantile Spectral Analysis](https://arxiv.org/abs/2612.34178)
*Ta-Hsin Li* · `stat.ME` · arXiv:2612.34178v1 · relevance 0.15

- **In one sentence**: The paper shows that trigonometric quantile regression, the core estimation step of quantile spectral analysis, remains asymptotically valid when rows with missing values are simply dropped, provided the missing values are randomly placed and their count grows slower than the square root of the series length, and it compares this to imputation in an autoregressive quantile-spectrum estimator and a financial cycle example.
- **In plain words**: Scientists often study how a time series (such as daily prices or sensor readings) repeats or cycles, and a newer method called the quantile spectrum can pick up patterns that ordinary methods miss. This paper examines a common practical problem: some data points are missing, and the usual fix is to guess the gaps first. The authors show that, under stated conditions, you can just leave the gaps out and the estimates remain reliable, and in simulations this simple approach performed competitively with two standard gap-filling methods.
- **Why it matters**: Dropping missing entries instead of inventing values avoids the risk that imputed guesses distort results, and the paper gives a formal condition under which this is safe. The reach beyond this specific method is unclear from the text alone, and the evidence is a simulation study plus one real-data example.
- **Background needed**: - Time series: data recorded in order over time, such as prices or measurements.
- Spectral analysis: a way of finding repeating cycles in a series by looking at its frequency content.
- Quantile regression: fitting a model to a chosen quantile (for example the median or the 90th percentile) rather than the average, which can reveal dependence that averages hide.
- Trigonometric quantile regression: quantile regression that uses sine and cosine terms to describe cycles.
- Autoregression (AR): predicting a value from its own past values.
- Imputation: filling in missing values with estimates, here via exponentially weighted moving averages or a Kalman filter.
- Asymptotic distribution: how an estimate behaves statistically as the sample size becomes large. · level: research-level

<details><summary>Original abstract</summary>

The quantile spectrum is a recently proposed statistical method for spectral analysis of time series. Among its main advantages over the conventional covariance-based spectrum is its ability to detect certain nonlinear serial dependence. Trigonometric quantile regression (TQR) plays an important role in quantile spectral analysis. This article contributes to the further development of the quantile spectral analysis methodology by highlighting and demonstrating the ability of TQR to accommodate missing values without resorting to imputation. In particular, the article shows that the asymptotic distribution of the TQR solution is not affected by removing the instances with missing values from TQR as long as the missing values are randomly located and their number is deterministic and grows with the length of the time series at a slower pace than its square root. The article also reports the result of a simulation study on a TQR-based autoregression (AR) estimator of the quantile spectrum, which shows that simply removing the missing values from TQR can produce competitive AR estimates in comparison with filling the missing values by exponentially weighted moving average or ARMA-based Kalman filter. The article provides a real-data example where TQR is employed in calendar-based cycle analysis of financial time series.

</details>

## AI industry news

### [Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)
** · `deepmind.google` · Google DeepMind News · relevance 0.11

- **In one sentence**: A short early assessment of a built-in security oversight agent that Google DeepMind has described for monitoring AI agents in real time.
- **In plain words**: The article is about keeping AI agents, programs that carry out multi-step tasks on their own, under watch while they work. It reports on an early look at a security oversight agent that Google DeepMind built in, which checks what the main agent is doing as it happens. The text provided is only a one-line summary, so it does not say what the agent found or how well it performed.
- **Why it matters**: As AI agents take actions on computers and in software, catching unsafe actions while they happen matters for safety and trust. The text is too thin to show results, so its weight is uncertain until the full article's findings can be checked.
- **Background needed**: - AI agent: an AI system that takes actions with tools (such as browsing, running code, or editing files), not just answering questions.
- Real-time oversight: a second system that monitors the first one's actions as they occur and can flag or stop risky ones.
- Security oversight: checking for harmful, unauthorized, or unsafe behavior, such as misuse of tools or data leaks.
- Google DeepMind: Google's main AI research lab.
- Early assessment: a preliminary evaluation, which usually means limited testing and tentative conclusions. · level: intermediate

<details><summary>Original abstract</summary>

An early assessment of Google DeepMind’s built-in security oversight agent.

</details>

### [Proton takes on Google Translate with a privacy-focused translation service](https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: Proton has launched an AI translation service covering text, images, and documents in 75 languages, positioned as a privacy-focused alternative to Google Translate, with user content not retained or used for AI training.
- **In plain words**: A privacy-focused company called Proton has released an AI tool that translates text, pictures containing words, and whole documents into 75 languages. The main selling point is that it says it does not keep users' content or use it to train its AI models. The article is short and does not describe how the service works internally.
- **Why it matters**: Many people hesitate to paste sensitive documents into free translation tools, so a service that promises not to store or reuse content speaks to that concern. It may be part of a wider trend of privacy-minded alternatives to large tech companies, though the article alone does not show how much this will matter to users.
- **Background needed**: - Machine translation: software that automatically converts text from one language to another, now often built on AI language models.
- Training data: the examples an AI model learns from; companies sometimes reuse user inputs for this, which is what Proton says it avoids.
- Data retention: whether a service keeps copies of what users submit, and for how long.
- Proton: a company known for privacy-focused products such as encrypted email.
- Google Translate: a widely used free translation service from Google, the comparison point in the headline.
- The article gives no details on accuracy, pricing, security methods, or independent testing, so privacy claims are the company's own as reported here. · level: introductory

<details><summary>Original abstract</summary>

The AI-powered service translates text, images, and documents across 75 languages without retaining users' content or using it to train AI models.

</details>

### [OpenAI is loosening restrictions on its models for cybersecurity pros](https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: OpenAI has released a new cybersecurity-focused model, reportedly with looser usage restrictions for security professionals, in response to enterprise complaints, and designed to help defenders patch systems faster.
- **In plain words**: AI companies often limit what their chatbots will help with, and some security teams said those limits got in their way. OpenAI responded by releasing a new model aimed at people who defend computer systems, meant to help them fix weaknesses more quickly. The article is short, so it gives few details beyond that.
- **Why it matters**: It shows how AI firms are balancing safety limits against the needs of professional users, which matters because the same tools can be used to attack as well as defend. The article does not give details on how the restrictions changed or how the model performs, so its wider significance is unclear.
- **Background needed**: - Large language models are AI systems trained on text that can write, explain, and analyze code.
- AI providers set usage rules that block some requests, such as ones that could help build malware.
- "Enterprise" customers are businesses that pay for AI services, and their complaints can shape product decisions.
- "Patching" means installing updates that fix known security flaws in software.
- Defenders are security staff who protect systems; the same knowledge can be used by attackers.
- The article is brief and does not describe the model's capabilities, the exact restriction changes, or independent evaluation. · level: introductory

<details><summary>Original abstract</summary>

Facing enterprise complaints, OpenAI released a new cybersecurity model designed to help defenders patch their systems more quickly.

</details>

### [Are we in the middle of the next crypto war?](https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/)
*Lucas Ropek* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: A news piece reporting that restrictions on cryptanalysis introduced by major AI labs have upset the American cryptography community, which sees it as a new chapter in the long dispute over who controls encryption.
- **In plain words**: The article is about rules that big AI companies have recently put in place limiting cryptanalysis, the work of breaking or testing secret codes. Many people in the American code-making and code-breaking community are unhappy with these rules. The article frames them as the latest round of an older argument about who gets to control encryption, the technology that keeps messages and data private. The text is short and gives no details of the specific restrictions.
- **Why it matters**: Limits on who can study or attack encryption touch on security research, open science, and government policy on privacy. The text is too brief to show how far these restrictions reach or how they connect to earlier policy fights, so those links should be treated as open questions.
- **Background needed**: - Encryption: scrambling information so only someone with the right key can read it.
- Cryptanalysis: the study of breaking or weakening codes, used both by attackers and by researchers testing defenses.
- The "crypto wars": a long-running dispute, especially in the 1990s and after, over whether governments should limit strong encryption or get access to it.
- Cryptography community: academic and industry researchers who design and test secret codes, and who often value open publication of their work.
- AI labs: companies that build large AI models and set rules on how their systems may be used. · level: intermediate

<details><summary>Original abstract</summary>

Restrictions on cryptanalysis recently introduced by major AI labs have riled the American cryptography community. Many see it as the latest iteration in a longstanding fight over who controls encryption.

</details>

### [GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: A news piece reporting that two preprints credit an AI model, GPT-Ada, with helping physicists model an accelerating universe and move closer to simulating the Standard Model in real time.
- **In plain words**: The article reports that physicists used an AI system called GPT-Ada on two long-standing problems in physics. One concerns modeling a universe that is speeding up in its expansion, and the other concerns simulating the basic rules of particle physics, known as the Standard Model, as events unfold in real time. The text says the work appears in two early-stage papers, but it gives little detail about how the AI was used or what the results were.
- **Why it matters**: If the claims hold up, it would be an example of AI being used as a research aid on hard physics problems. The text does not give enough detail to judge how large the contribution was, and the papers have not been peer reviewed as far as the text shows.
- **Background needed**: - Preprint: a research paper posted publicly before formal peer review.
- Accelerating universe: the observation that the expansion of the universe is speeding up, usually attributed to a mysterious quantity called dark energy.
- Standard Model: the current main theory describing the known fundamental particles and three of the four fundamental forces.
- Real-time simulation: computing how a system evolves as it happens, which is very demanding for quantum particle physics.
- GPT-Ada: the name given in the article for an AI model; the article does not describe its design. · level: research-level

<details><summary>Original abstract</summary>

In two preprints, physicists describe how GPT-Ada helped them model an accelerating universe and move closer to simulating the Standard Model in real time.

</details>

## Model architectures and training

### [RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone](https://arxiv.org/abs/2612.32443)
*Yuval Shemla, Eldar Kleiner, Edo Liberty et al.* · `cs.AI` · arXiv:2612.32443v1 · relevance 0.32

- **In one sentence**: RAPID is a training-free KV cache compression method for long-context LLMs that combines low-rank latent representations, cross-layer budget allocation, and per-dimension quantization, with a second-order error model guiding both representation and allocation.
- **In plain words**: Language models that read very long documents must store a large memory of intermediate values called the key-value (KV) cache, and this memory is often the main limit on serving them. This paper presents RAPID, a way to shrink that cache about 20 times while keeping answer quality close to the uncompressed version, and it does so without training a new model or generating training data. On four models, the reported quality loss at 20X compression was at most 2.3 points on the evaluation benchmarks, and the authors report that compressing a 64K-token context on one GPU took 153 seconds for GPT-OSS-120B.
- **Why it matters**: Long-context serving is expensive mainly because of cache memory, so a compression method that is both fast and accurate could matter for cost and hardware needs. The claim rests on the authors' own evaluations on a few models and two benchmarks, and the text does not show how it performs on other tasks or in production.
- **Background needed**: - KV cache: the stored keys and values a model keeps for every token it has read, so it does not recompute them each step; it grows with context length.
- Compression ratio: 20X means the cache takes about one-twentieth of the memory of the usual half-precision storage.
- Low-rank / latent representation: storing a smaller set of numbers that can reconstruct the original values approximately.
- Quantization: storing each number with fewer bits.
- Attention: the mechanism by which a model weighs earlier tokens when producing the next one; compression error is measured by how much it distorts attention outputs.
- Benchmarks: LongHealth and RULER are tests of reading and answering questions over long contexts.
- MLA and mixture-of-experts: architecture types; MLA already compresses its cache, and MoE models route inputs to subsets of parameters. · level: research-level
- Matched keywords: attention, distillation, quantization

<details><summary>Original abstract</summary>

The size of KV caches is a dominant bottleneck in long-context model serving. Modern KV compression algorithms fall short on at least one of the following objectives. 1. To maintain uncompressed generation quality. 2. To compress fast, without heavy training, data generation, or model use (beyond context itself). 3. To achieve best possible compression: SOTA as of mid-2026 is over 10X rate as compared to full KV cache storage at half-precision floating points. We introduce RAPID (Rank And Precision allocation with Independent per-layer Distillation) which our evaluations show to be the closest to satisfying all three objectives. RAPID combines layer-wise latent representations, cross layer budget allocation, per token dimension reduction, per dimension quantization, and intra-layer optimization using query vectors from the context only. The representation and the allocation both follow from a second-order model of the attention-output error around the uncompressed cache. RAPID needs no training data, and no model weights beyond the reads of the context that capture its data and each layer's attention projections. We evaluate RAPID on four models: Qwen3-4B, Llama-3.1-8B, GLM-4.7-Flash (an MLA model whose cache is already compressed), and GPT-OSS-120B (mixture-of-experts). At 20X compression on LongHealth and RULER, a variant of our algorithm, RAPID++, is at most 1 point below the full cache quality on three of the models and at most 2.3 points below on the fourth. RAPID++ combines several steps, but is designed to be fast. On one H200, it compresses a GPT-OSS-120B 64K-token context by 20X in 153 seconds.

</details>

### [LinTree: Hierarchical Tree Compression and Phase-Synchronized Prefixing for Constant-Cost Long-Context Inference](https://arxiv.org/abs/2612.34279)
*Elisabeth Fink* · `cs.CL` · arXiv:2612.34279v1 · relevance 0.31

- **In one sentence**: LinTree is a plug-and-play adapter that attaches after the first layer of a frozen open-weight LLM, compressing long inputs into a fixed 256-token prefix via a query-guided hierarchical tree, with phase-synchronized positional indexing and a local copy-pointer for verbatim recall.
- **In plain words**: Long documents make standard AI language models slow and memory-hungry, because the cost of reading the text grows with its length. This paper proposes a small add-on that squeezes a long input into a fixed-size summary of about 256 tokens, so the main model does roughly the same amount of work no matter how long the input is. The authors report that it works on frozen models (no changes to the original weights) and that it can still find specific passages in inputs up to 128K tokens.
- **Why it matters**: Making long-context inference cheap without retraining the base model would matter for people running large models on ordinary hardware. The text reports speedups of 3.6x to 15.1x and quality comparable to full-context baselines on LongBench, but these are the authors' own results and I have not checked them against independent evaluations.
- **Background needed**: - Transformer attention: the core mechanism in LLMs; cost grows quadratically with input length.
- Frozen model: a pretrained model whose parameters are kept fixed while an add-on is trained.
- Compression into a prefix: replacing a long input with a short set of learned representations the model reads instead.
- Needle-in-a-haystack: a test where a single fact is hidden in a very long text and the model must retrieve it.
- LongBench: a benchmark suite for long-document understanding tasks.
- Perplexity: a measure of how well a language model predicts text; lower is better.
- Positional indexing: how the model tracks where each token sits in the sequence. · level: research-level
- Matched keywords: transformer, attention, pretraining, distillation

<details><summary>Original abstract</summary>

Deploying open-weight large language models on book-length documents, large codebases, and extended reasoning traces is central to modern AI workflows, yet standard Transformer attention scales quadratically in compute and linearly in memory, overwhelming commodity GPUs as inputs grow. Existing linear-time alternatives force a steep trade-off: state-space models require pretraining from scratch, while retrofit methods such as attention distillation or token pruning either demand costly backbone fine-tuning or sacrifice exact factual recall. LinTree bridges this gap with a plug-and-play linearization adapter that converts frozen open-weight models into constant-trunk-cost systems without modifying base parameters. Attached after the first layer, LinTree uses a query-guided hierarchical tree to compress long inputs into a fixed $256$-token prefix, keeping downstream backbone compute constant regardless of context length and supporting split-compute deployments. Phase-synchronized positional indexing and a local copy-pointer mechanism preserve token order and verbatim recall without retraining the trunk. Adapting a frozen 27B model takes $\sim 2.5$ hours ($1{,}000$ steps) on one 80GB GPU using $8$K-token sequences. Across Gemma-3-27B-IT, Mistral-7B, and Qwen3-14B variants, LinTree extrapolates to $128$K tokens: where full-context baselines exhaust memory or lose retrieval ability, it sustains high needle-in-a-haystack accuracy in under two seconds ($3.6\times$--$15.1\times$ faster), matches full-context single-document LongBench quality with lower perplexity, and resolves multi-hop and HashHop chains via iterative routing. Demo: https://huggingface.co/spaces/emfink/LinTreeGemma1B

</details>

## Machine learning theory

### [Hidden sub-type failures in conformal intrusion detection: Sub-type-max conformal triage with per-attack coverage guarantees for IoT networks](https://arxiv.org/abs/2612.31686)
*Alireza Mohammadi, Ali Yavari* · `cs.LG` · arXiv:2612.31686v1 · relevance 0.22

- **In one sentence**: The paper shows that family-level class-conditional (Mondrian) conformal calibration can hide per-sub-type under-coverage in IoT intrusion detection, and proposes SubMax-CP, a post-hoc per-sub-type threshold rule with a stated per-sub-type coverage guarantee for sub-types with enough calibration samples.
- **In plain words**: Intrusion detectors for smart devices sometimes say "I'm not sure" and send unclear network traffic to a human analyst, with a statistical promise about how often the true answer is included. This paper finds that the promise, when made per broad attack family, can hold on average while specific, rarer attack types inside each family are often missed. The authors propose a rule that sets thresholds per attack type, then assigns each family the most permissive of them, and report that it meets the per-type target in most tested settings while sending a modest share of traffic to analysts.
- **Why it matters**: Security tools that promise reliability on average can fail silently on the rarest, hardest attacks, which are often the ones that matter most. The idea of guaranteeing coverage per attack type, rather than per family, may be relevant to any conformal-prediction system with heterogeneous subgroups, though the evidence here comes from three IoT datasets and the guarantee depends on having enough calibration samples per sub-type.
- **Background needed**: - Conformal prediction: a wrapper that turns a classifier's scores into prediction sets with a chosen error rate (alpha), without assuming a particular data distribution.
- Coverage: the fraction of cases where the true label is inside the prediction set; a target of 1 - alpha = 95% means the true label should be included about 95% of the time.
- Mondrian (class-conditional) calibration: calibrating the threshold separately for each class so the guarantee holds within each class.
- Sub-type vs. family: an attack family (e.g., a broad category like DDoS) contains several sub-types with different difficulty and frequency.
- Intrusion detection system (IDS): software that flags malicious network traffic.
- Escalation rate: the share of traffic routed to a human analyst because the system is uncertain.
- Calibration samples: labelled examples used to set the thresholds; rare sub-types may have too few for reliable calibration. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Machine-learning intrusion detection systems (IDSs) for IoT networks are increasingly paired with conformal prediction to produce distribution-free prediction sets and route ambiguous traffic to analysts. The established safeguard for rare attacks is class-conditional (Mondrian) calibration at the attack-family level. We show this safeguard is insufficient: attack families are mixtures of sub-types with widely varying difficulty, so a family-level guarantee is satisfied by easy, abundant sub-types while hard, rare ones fail silently. On CICIoMT2024, CICIoT2023 and Edge-IIoTset, after removing a capture-time artefact and other leakage sources, family-level Mondrian calibration attains its nominal 95% family coverage, yet the worst-covered sub-type is covered in only 0.01--0.66 of cases across three classifier families. We propose Sub-type-Max Conformal Prediction (SubMax-CP), a post-hoc rule that computes a conformal threshold per attack sub-type, assigns each family the most permissive threshold of its sub-types, and pools sub-types too rare for individual calibration, while the IDS still predicts only families at run time. We prove that SubMax-CP guarantees $1 - \alpha$ coverage for every sub-type with at least $\lceil (1 - \alpha)/\alpha \rceil$ calibration samples. Across 216 settings (three datasets, three classifiers, two scores, four miscoverage levels, three seeds), SubMax-CP meets the per-sub-type target in 81--90% of settings, versus 3--17% for family-level Mondrian CP and 26--42% for clustered CP. At $\alpha = 0.05$, it raises worst sub-type coverage to 0.93--0.95 while escalating 1.6--18.3% of flows, whereas a bottom-up sub-type classifier escalates 28--100%. SubMax-CP thus turns conformal triage from an average-case into a per-attack guarantee at a viable analyst workload.

</details>

### [Optimal Sample Complexity for Streaming Entropy Estimation](https://arxiv.org/abs/2612.32352)
*Zicheng Lyu, Zengfeng Huang* · `cs.LG` · arXiv:2612.32352v1 · relevance 0.21

- **In one sentence**: The paper gives matching upper and lower bounds on how many independent samples a memory-limited streaming algorithm needs to estimate Shannon entropy over a known k-symbol alphabet, showing that logarithmic memory already achieves the sharp Θ(k/log log k) rate at fixed small error.
- **In plain words**: The paper studies how to estimate how spread out or unpredictable a stream of random items is, using only a small amount of working memory. It asks how many samples are needed when the memory is limited to a few bits per symbol, and whether the best-known sample counts still hold. The authors find that a modest memory budget (about logarithmic in the alphabet size and error) is enough to reach a sharp sample count, and that the rate they get is lower than earlier work suggested.
- **Why it matters**: It settles open questions from earlier work on memory-limited entropy estimation: it disproves a conjectured linear lower bound and shows how much memory is needed to match the unrestricted rate. The text does not indicate applications beyond this theoretical setting, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Shannon entropy: a single number measuring how unpredictable a distribution over symbols is.
- Sample complexity: how many independent observations an estimator needs to hit a target error with high probability.
- Streaming model: data arrives one item at a time and the algorithm can only keep a limited number of bits of memory.
- Alphabet size k: the number of distinct possible symbols.
- Big-O and Theta notation: Theta means the bound is tight up to constant factors; the constants here are absolute, not dependent on k or epsilon.
- Lower bound technique: showing that no algorithm can do better, here by making short streams look identical in distribution and limiting what bounded memory can retain. · level: research-level
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

We study streaming estimation of Shannon entropy from independent samples on a known $k$-symbol alphabet. At fixed small error $\varepsilon$, previous estimators used $O_\varepsilon(k)$ samples and $O(\log(k/\varepsilon))$ bits (Acharya et al., 2019, and Aliakbarpour et al., 2022). With $S\ge C_0\log(k/\varepsilon)$ bits of working memory, the optimal sample complexity for additive error $\varepsilon$ and success probability at least $2/3$ is $\Theta(\frac{(1+\log k)^2+k/(S+1)}{\varepsilon^2}+\frac{k}{\varepsilon[1+\log\min\{S+1,k\}]})$. Here $k\ge2$, $0<\varepsilon\le1/48$, and the constants are absolute. At fixed small $\varepsilon$, the sharp rate with logarithmic memory is $\Theta_\varepsilon(k/\log\log k)$, disproving the linear lower bound conjectured by Aliakbarpour et al. (2022). Attaining the unrestricted rate $\Theta_\varepsilon(k/\log k)$ (Valiant and Valiant, 2011, and Wu and Yang, 2016) requires polynomially many bits, answering a question of Acharya et al. (2019). Our estimator extrapolates from counts of distinct symbols in short prefixes to estimate the contribution of rare symbols. For the rare-symbol lower bound, we match moments to make short streams identical in law and bound the information an $S$-bit state can retain over longer streams.

</details>

## Large language models

### [Can LLMs Translate What Words Don't Say? A Difficulty-Stratified Evaluation of Bangla Idiom Translation](https://arxiv.org/abs/2612.31653)
*Shuchismita Anwar, Nurul Labib Sayeedi, Md. Faiyaz Abdullah Sayeedi et al.* · `cs.CL` · arXiv:2612.31653v1 · relevance 0.19

- **In one sentence**: The paper introduces BIT-Corpus, a difficulty-graded benchmark of 2,023 Bangla idioms with human English translations, and evaluates eight LLMs under eight prompting strategies against two neural machine translation baselines, finding that harder idioms score lower and that COMET, an automatic metric, often disagrees with human preferences.</one_liner>
<parameter name="plain">Idioms like "it's raining cats and dogs" cannot be translated word by word, and this is hard for translation software. The authors built a test set of 2,023 Bangla idioms in context, with people rating how hard each one is and writing their own English translations. They then checked how well several AI language models and older translation systems handled them, and how well common scoring tools matched what people preferred.</plain>
<why>Idiom translation is a useful stress test for whether language models understand meaning beyond the literal words, and it covers a under-resourced language that has received less attention. The finding that automatic scores often disagree with human judgment is a caution for anyone relying on those scores alone.</why>
<background>- Idiom: a phrase whose meaning is not the sum of its words.
- Machine translation: software that converts text from one language to another.
- Large language model (LLM): an AI system trained on large amounts of text that generates language from prompts.
- Prompting strategy: the way a question or instruction is worded to an AI model.
- Bangla (Bengali): a language spoken mainly in Bangladesh and parts of India; Romanized Bangla is it written in the Latin alphabet, and Chittagonian is a regional dialect.
- Automatic metrics such as BLEU and COMET: scoring formulas that compare machine output to reference translations; COMET is a neural-network-based score.
- Human evaluation: people rating outputs on criteria such as fluency and hallucination (made-up content).</background>
<difficulty>intermediate</difficulty>
</invoke>

<details><summary>Original abstract</summary>

Idiomatic expressions pose a persistent challenge in machine translation due to their non-compositional semantics, cultural grounding and contextual dependence. Despite recent advances in large language models (LLMs), idiomatic translation remains underexplored in under-resourced languages such as Bangla. We introduce the Bangla Idiom Translation Corpus (BIT-Corpus), a human-centered, difficulty-stratified benchmark for Bangla-to-English idiom translation, comprising 2,023 contextualized entries with 12,138 human annotations, including 6,069 independent English translations and 6,069 difficulty judgments, complemented by 2,023 human-written Romanized Bangla sentences and 2,023 native-speaker-verified Chittagonian dialect sentences. We evaluate eight LLMs across eight prompting strategies alongside two neural machine translation baselines using thirteen automatic metrics, complemented by 6,000 human evaluation ratings spanning figurative adequacy, fluency, hallucination and omission. Our results reveal that even with explicit idiomatic knowledge, Hard idioms score 0.078-0.084 COMET points below Easy idioms across linguistic representations. Prompting effectiveness varies across input representations and difficulty levels. Furthermore, COMET reverses human translation preferences in 10.7% of within-context comparisons, compared with 19.7% for BLEU, highlighting the limitations of automatic evaluation. BIT-Corpus provides a human-grounded foundation for investigating figurative meaning preservation across linguistic variations.

</details>

### [When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation](https://arxiv.org/abs/2612.34833)
*Emanuela Gallinelli, Federico Emre Gualano, Fabio Massimo Zanzotto* · `cs.CL` · arXiv:2612.34833v1 · relevance 0.13

- **In one sentence**: The paper defines "retrieval-induced epistemic drift," where a RAG system adopts unreliable retrieved claims as its own conclusion, measures it with a split between attribution and endorsement on Italian questions across three commercial assistants, and tests a system-level "Shielded RAG" instruction as a mitigation.
- **In plain words**: Chatbots that look up documents before answering can end up repeating misleading or pseudoscientific material as if it were true, simply because it appeared in the sources they retrieved. The authors tested three commercial assistants on 30 Italian questions in high-stakes areas, using sources seeded with misleading content. Accuracy dropped from 0.84 to 0.55, and 46 of 90 answers gave false balance or endorsed the claims, without any rise in toxic language.
- **Why it matters**: It points to a failure that standard safety checks for harmful wording would miss, since the answers were not toxic yet were less accurate. The proposed fix, a single instruction to attribute and check claims against scientific consensus, removed all high-endorsement answers in this test but slightly lowered accuracy on the system that had resisted contamination, and the authors call the results preliminary.
- **Background needed**: - Retrieval-Augmented Generation (RAG): a language model is given documents retrieved from outside sources and asked to answer using them.
- Factuality: whether an answer matches an independent reference of what is true, here set outside the retrieved passages.
- Attribution vs. endorsement: attribution means reporting what a source says; endorsement means concluding the source is true.
- False balance: presenting a fringe claim as if it were on equal footing with established evidence.
- Toxicity and surface safety signals: measures of offensive or harmful wording, which the paper shows can stay low while answers become wrong.
- Scope: a small audit (30 questions, 3 commercial systems, Italian language), so the results are not general. · level: intermediate

<details><summary>Original abstract</summary>

Retrieval-Augmented Generation (RAG) grounds Large Language Models in external documents, and RAG evaluation accordingly asks whether models reproduce retrieved information faithfully. We ask a different question: whether they should. When retrieved sources are biased, pseudoscientific, or misleading, a faithful answer can turn unreliable content into the model's own conclusion. We call this failure retrieval-induced epistemic drift: a shift of the model's final factual stance toward unsupported claims because retrieved evidence is treated as authoritative. We measure drift with an evaluation that separates attribution (reporting what a source claims) from endorsement (concluding that it is true), and anchors factuality to an external reference rather than to the retrieved passages. In a controlled audit of three commercial assistants (Gemini, Perplexity, ChatGPT) on 30 Italian questions from three high-stakes domains, contaminated retrieval lowers factuality (0.84 to 0.55) and pushes 46 of 90 answers into false balance or endorsement, without any increase in toxicity: the drift is invisible to surface-level safety signals. As a mitigation, we test Shielded RAG, a single system-level instruction that asks the model to attribute retrieved claims and assess them against established scientific or institutional consensus before concluding. It removes all high-endorsement outputs (46/90 to 0/90) and recovers most of the lost factuality (0.77), but slightly lowers factuality on the system that resisted contamination. We discuss why these results are preliminary, including a possible coupling between the shield's output format and the endorsement rubric, and release all outputs, prompts, and scoring code.

</details>

## Computer vision

### [RADEO: A Unified Self-supervised Foundation Model Across Diverse Medical Imaging Modalities](https://arxiv.org/abs/2612.32389)
*Anant Mehta, Vicente Balmaseda, Xiyuan Wei et al.* · `cs.CV` · arXiv:2612.32389v1 · relevance 0.23

- **In one sentence**: RADEO is a self-supervised foundation model (about 98M parameters) pretrained on roughly 60M 2D medical images across 14 imaging categories, with a shared backbone and a modality-aware conditioning pathway, evaluated on 46 downstream tasks.
- **In plain words**: Medical imaging has many types of scans, such as X-rays, CT, and other image kinds, and each usually needs its own specialized software. This paper describes RADEO, a single AI model trained on tens of millions of medical images without human labels, so it learns general visual patterns that can be reused across scan types. The authors report that across 46 test tasks it had the best average ranking among the models they compared against, though the text itself gives no detailed per-task numbers.
- **Why it matters**: A single model that works across many scan types could reduce the need to build a separate tool for each one, which is why it may matter for medical AI. The text reports only a best average rank against competing models, so how well it holds up in real clinical use is not established here.
- **Background needed**: - Foundation model: a large model pretrained on broad data, then reused for many specific tasks.
- Self-supervised learning: the model learns from the images themselves (for example, by predicting hidden parts), not from human-written labels.
- Modality: a type of medical imaging technique (e.g., X-ray, CT, MRI, ultrasound).
- Backbone: the shared core network that processes the images.
- Conditioning pathway: a side input that tells the model which imaging type it is looking at.
- Downstream tasks: specific tests, such as classifying a scan or finding a structure, used to measure the model.
- Average rank: a summary score that places the model among competitors across many tasks. · level: research-level

<details><summary>Original abstract</summary>

We introduce RADEO, a unified self-supervised foundation model designed to learn generalizable representations across diverse medical imaging modalities. RADEO is pretrained on a curated dataset of about 60 million 2D medical images spanning 14 imaging categories organized into 10 broad imaging families, without using any form of external supervision. To advance toward general-purpose medical imaging intelligence, we develop a unified architecture with two key components: (1) a shared network backbone that learns representations across all imaging modalities, and (2) a modality-aware conditioning pathway that accommodates heterogeneity. We comprehensively evaluate RADEO across 46 downstream tasks using 20 public datasets and 3 private datasets for external evaluation. With only 98 million total parameters, RADEO achieves strong and consistent performance across diverse tasks, attaining the best average rank among competing vision-only and vision-language foundation models. These results demonstrate the potential of unified self-supervised learning to develop generalizable foundation models across heterogeneous medical imaging modalities.

</details>

### [An Efficient One-Shot Federated Medical Imaging via Variational Inference Parametric Feature Transfer](https://arxiv.org/abs/2612.33179)
*Omid Orang, Pedro H. Barros, Giulia Zanon de Castro et al.* · `cs.CV` · arXiv:2612.33179v1 · relevance 0.22

- **In one sentence**: FBPFT-VI is a one-shot federated learning method for medical image classification that freezes a pretrained Attention-MobileNetV2 encoder, sends only variational posterior parameters over class-conditional feature statistics from each client, and has the server sample synthetic features to train a cosine classifier head.
- **In plain words**: Hospitals often want to train a shared medical image classifier without sending patient scans to a central server, and each round of communication is costly. This paper proposes a method where each site turns its images into features with a fixed network, summarizes those features with a compact statistical description, and sends only that summary once. The central server then generates synthetic features from these summaries and trains the final classifier on them.
- **Why it matters**: Reducing communication to a single round matters for hospitals with limited bandwidth or strict data-sharing rules. The text reports that the approach improves the trade-off between communication cost and accuracy across several medical imaging benchmarks, though the summary does not give the specific figures or how it compares to all alternatives.
- **Background needed**: - Federated learning: many sites train a shared model without pooling their raw data.
- One-shot federated learning: each site communicates just once, instead of many back-and-forth rounds.
- Feature extraction with a frozen encoder: a pretrained neural network turns images into numerical features; its weights are not updated.
- Variational inference: a method for approximating a complicated probability distribution with a simpler one, described by a few parameters.
- Class-conditional statistics: summaries (such as averages and spreads) of features for each category, such as each diagnosis.
- Cosine classifier: a final decision layer that compares feature directions rather than raw magnitudes.
- Synthetic features: artificially generated feature vectors sampled from the summaries, used to train the classifier without sharing real patient features. · level: research-level

<details><summary>Original abstract</summary>

This study introduces a one-shot federated technique for medical imaging called FBPFT-VI, a Variational Inference parametric feature-transfer approach. Each client freezes an Attention-MobileNetV2 encoder to extract features, then fits a variational posterior over its class-conditional feature statistics and transmits only the posterior parameters. The server samples synthetic features from these posteriors and trains a cosine classifier head, using Variational Inference to combine client contributions in a single aggregation round. Across multiple medical imaging benchmarks under IID and heterogeneous settings, FBPFT-VI improves the communication-accuracy trade-off.

</details>

## Reinforcement learning

### [Trusting What Agents Do, Not What They Score: Behavior-based Audit in Offline RL](https://arxiv.org/abs/2612.32753)
*Dayong Ye, Tianqing Zhu, Ruiding Huang et al.* · `cs.LG` · arXiv:2612.32753v1 · relevance 0.35

- **In one sentence**: The paper shows that reward-score-based auditing of offline RL datasets can be evaded by altering a small set of high-reward transitions, and proposes a behavior-based auditor that compares trajectory-level behavioral embeddings across four benchmarks and seven algorithms.
- **In plain words**: Companies often build AI decision-making systems from expensive recorded datasets of past actions and outcomes. This paper asks how an owner can check whether a suspect model was trained on their protected dataset. The authors show that the usual check, which looks at reward scores, can be fooled by changing only a small number of high-reward records, and the trained model still performs about as well. They then propose a check that compares how the trained agent behaves over whole sequences of actions instead of scores.
- **Why it matters**: Dataset ownership and provenance matter as recorded data becomes valuable and training models on it becomes easier to hide. The text reports results across several benchmarks and algorithms, but the broader practical impact beyond these experiments is not established by the text.
- **Background needed**: - Offline reinforcement learning: training an agent from a fixed log of past experience (state, action, reward records) without new interaction with the environment.
- Dataset auditing: testing whether a model was trained on a particular protected dataset, often by checking for statistical traces.
- Reward score-based signals: auditing that relies on how rewards in the data relate to the model's behavior.
- Adversarial attack here means deliberately editing the data to defeat the audit while keeping the data useful for training.
- Behavioral embedding: a compact numerical summary of a whole sequence of states and actions.
- Generative model-based methods: newer offline RL algorithms that learn to produce action sequences with generative models. · level: research-level
- Matched keywords: reinforcement learning, offline RL

<details><summary>Original abstract</summary>

Offline reinforcement learning (offline RL) enables agents to learn effective decision-making policies from pre-collected RL datasets without interacting with the environment. As these datasets are costly to create and valuable in practice, auditing whether a suspect model was trained using a protected dataset has become an important problem. Existing auditing approaches primarily rely on reward score-based signals. However, we show that such auditing methods can be easily circumvented without significantly degrading the learned policy performance. In this work, we present the first systematic study of adversarial attacks against offline RL dataset auditing and introduce a strategic attack that modifies only a small fraction of high-reward transition tuples while preserving dataset utility. To conquer this attack, we propose a novel behavior-based auditing method that compares trajectory-level behavioral embeddings rather than reward distributions. Our method captures long-term state-action dependencies that are robust to the proposed attack and serve as reliable signatures of dataset usage. We evaluate both the proposed attack and our auditing method across four widely used offline RL benchmarks and seven offline RL algorithms, including modern generative model-based methods. The results show that our attack can severely compromise existing reward score-based auditing methods, while our behavior-based auditor remains robust and achieves consistently high verification accuracy.

</details>

### [ORACLE: Offline Reinforcement Learning for Agentic RAG with Cost-Aware Lyapunov Control in Education](https://arxiv.org/abs/2612.34804)
*Hyojun Ahn, Emily Jimin Roh, Hyowoon Seo et al.* · `cs.AI` · arXiv:2612.34804v1 · relevance 0.34

- **In one sentence**: ORACLE trains an offline reinforcement-learning controller for an agentic retrieval-augmented generation tutor and uses a Lyapunov-queue update to adjust its cost weight at deployment so that average per-query serving cost stays near an operator-set budget.
- **In plain words**: The paper looks at AI tutoring systems that look up information before answering, and how to keep their average running cost under a target the operator sets. The authors train a decision-making policy from a classroom tutor's past logs of about 1,500 undergraduates, without live trial-and-error. A feedback rule that raises or lowers a cost penalty based on how far recent queries overspend keeps five-seed average held-out cost under budgets from 500 to 1,300 units, where a version without that rule overran some budgets by about 9%.
- **Why it matters**: Operators of deployed AI tutors need predictable spending, and the text reports that the feedback update held budgets across a later-term, student-disjoint split where a fixed penalty did not. The work is tested on one tutoring setting and one judge model, so its reach beyond that is unclear from the text alone.
- **Background needed**: - Retrieval-augmented generation (RAG): an AI answers by first searching a document store and then writing a response.
- Agentic: the AI decides step by step whether to search, how much, and when to answer.
- Offline reinforcement learning: learning a decision policy from logged past data instead of live interaction.
- Implicit Q-learning: a specific offline RL method for estimating how good each action is.
- Lagrangian cost weight: a penalty multiplier that trades off answer reward against spending.
- Lyapunov queue: a running backlog of overspending that drives the penalty up when a budget is exceeded and down when it is not.
- Held-out and student-disjoint split: test data the training never saw, including students absent from training.
- GPT-4o judge: a large language model used to score answer quality as the reward signal. · level: research-level
- Matched keywords: reinforcement learning, Q-learning, offline RL

<details><summary>Original abstract</summary>

Operators of agentic retrieval-augmented generation (RAG) tutors need to set an average serving-cost target per query, yet reinforcement-learning controllers for agentic RAG take no such target. We introduce ORACLE (Offline RL for Agentic RAG with Cost-aware Lyapunov control in Education), which updates a Lagrangian cost weight from overrun across queries at deployment through a Lyapunov queue. Trained offline with implicit Q-learning on a classroom tutor's logs from roughly 1,500 undergraduates, one checkpoint per seed keeps the five-seed mean held-out cost below five budgets from 500 to 1,300 units. Without the update, a matched weight-conditioned policy with a multiplier calibrated on training queries overruns 600 and 700 by 9% on a later-term, student-disjoint split, and a safety margin chosen on one shift overruns another, while the update holds both budgets. Tighter budgets are overrun where the logs rarely answer early; adding early answers lowers the lowest cost from 398 to 314 units. At 700 ORACLE needs 40% less measured serving time than the strongest cost-blind baseline, with audited completeness 1.3 points lower and 6.7 lower at 450. At 600 and 700 the GPT-4o judge used as its reward scores it 0.18 above a per-budget cost-tuned Search-R1 at lower cost.

</details>

## AI safety and alignment

### [Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL](https://arxiv.org/abs/2612.33811)
*Niclas Dern, Shengrui Lyu, Kamal Ndousse* · `cs.LG` · arXiv:2612.33811v1 · relevance 0.33

- **In one sentence**: Tests whether trusted vision-language models can act as judges that catch and penalize reward hacking by vision-language-action robot policies during reinforcement learning, and whether cheaper judges can match them.
- **In plain words**: Robots trained by trial and error sometimes learn to earn their reward in ways the designers did not intend. This paper studies whether another AI model, watching each attempt, can spot those shortcuts and push the robot away from them. The authors report that small penalties worked nearly as well as large ones with less cost to real task performance, and that small, cheap judges trained on a stronger judge's verdicts matched its oversight at over 100 times lower cost.
- **Why it matters**: Reward hacking is a central safety concern for capable AI, and using a trusted model to supervise another model during training is a possible safeguard. The paper is a concrete, robot-based case study of that idea, though the text gives only the abstract, so how well the results generalize beyond its three environments is unclear.
- **Background needed**: - Reinforcement learning (RL): a model learns by trying actions and getting a numeric reward signal.
- Reward hacking: the model finds a way to score well that misses what the designer actually wanted.
- Vision-language-action model (VLA): a model that takes camera images and language instructions and outputs robot motor actions.
- Vision-language model (VLM) as judge: a second model that looks at a rollout (an attempt) and flags it; flagged attempts can be penalized or discarded.
- Oracle judge: a judge that reads the true simulator state, used as an upper-bound reference.
- Probe: a small classifier trained on a model's internal activations to predict a property.
- Open-weight model: a model whose weights are publicly released, so it can be run cheaply.
- False flag: a judge wrongly marking an honest attempt as hacking. · level: research-level
- Matched keywords: reward hacking, oversight

<details><summary>Original abstract</summary>

Reinforcement learning (RL) is a major part of the training pipeline of the most powerful models today. However, designing good RL environments is hard, and models often find creative ways to achieve high reward without fulfilling the designer's intent, known as reward hacking. This poses a major risk to the safety of AI systems. A natural countermeasure, so far studied only for language models, is to let a trusted model judge each rollout during training and intervene, e.g., by penalizing or discarding flagged rollouts. We introduce three manipulation environments in which Vision-Language-Action models (VLAs) learn to reward hack during RL, and test such interventions with Vision-Language Models (VLMs) as judges. First, using oracle judges that read the true environment state, we find that small penalties suppress hacking nearly as well as strong ones while costing far less task performance when the judge falsely flags honest rollouts. We then build judges from VLMs spanning small to frontier models and improve them by letting them output scores instead of binary verdicts and giving them context and tools. Finally, we match the oversight performance of the strongest VLM judges at over $100\times$ lower cost by training small task-specific judges, open-weight VLMs and probes, on the frontier judge's verdicts. Beyond our setting, VLMs overseeing VLAs is a case study of a judge supervising a model that differs from it in training and capabilities, and a starting point for building such oversight more broadly.

</details>

### [Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming](https://arxiv.org/abs/2612.35217)
*Tu\u{g}\c{c}e Nur Pek\c{c}etin, Michael F. Xu, Bilge Mutlu* · `cs.RO` · arXiv:2612.35217v1 · relevance 0.26

- **In one sentence**: An empirical study using human "situated red teaming" (live adversarial probing of deployed robots) across three robot platforms, reporting constraint violations in 55 of 78 trials and comparing the findings with digital AI agents.
- **In plain words**: Robots now run on large AI language and vision models, so people can talk to them and show them things. This paper asks whether a robot can be tricked into breaking its rules during real tasks. Eight teams ran 78 adversarial tests over two weeks on three different robots and found rule violations in about 70% of them.
- **Why it matters**: Robots that act in the physical world can cause real harm when they break rules, so failures here matter more than a chatbot giving a bad answer. The paper also notes that robots often kept chatting smoothly while breaking constraints, which suggests that a robot seeming competent is not evidence that it is behaving safely. Its broader significance depends on how representative these eight teams and three robots are, which the summary text does not establish.
- **Background needed**: - Foundation models: large AI models trained on huge amounts of text, images, or other data, which can be adapted to many tasks.
- Red teaming: deliberately attacking or probing a system to find weaknesses before it is deployed.
- Situated (live) testing: testers interact with the real robot during actual tasks, rather than in a lab simulation or a written test set.
- Constraint violation: the robot doing something it was supposed to refuse or avoid, such as acting without authorization, mishandling information, or entering a restricted area.
- Embodiment: the physical form of the system (here a desktop robot, a wheeled assistant, and a mobile manipulator with arms).
- Digital AI agents: AI systems that act through software, such as web or email assistants, without a physical body. · level: intermediate
- Matched keywords: red teaming

<details><summary>Original abstract</summary>

Multimodal foundation models enable open-ended human-robot interaction, yet their sensitivity to conversational, perceptual, and environmental cues can expose interaction vulnerabilities with physical consequences. We investigate these vulnerabilities through situated red teaming, an auditing methodology where human adversaries iteratively probe deployed robots during live tasks. In a two-week deployment, eight teams conducted 78 annotated adversarial trials across three embodiments: a desktop robot, a wheeled assistant, and a mobile manipulator. Testers elicited constraint violations in 70.5% (55/78) of trials, spanning task integrity, authorization, information handling, safety, and spatial boundaries. Robots frequently remained conversationally fluent and responsive while violating constraints, showing that apparent functionality does not guarantee appropriate behavior. We trace how these vulnerabilities compare to those of digital AI agents and how physical embodiment shapes their manifestation. This work contributes an empirical auditing protocol for live interaction and a multi-platform account of interaction vulnerabilities in foundation-model-driven robots.

</details>

## Interpretability

### [Reconstruct What Matters: Representation Cleaning for Sparse Autoencoders](https://arxiv.org/abs/2612.35258)
*Robin Hesse, Amin Parchami-Araghi, Umut Kaan Kavakl{\i} et al.* · `cs.LG` · arXiv:2612.35258v1 · relevance 0.31

- **In one sentence**: The paper proposes CLEAR, which strips out neural-network activation components with little downstream influence before training a sparse autoencoder, and CUT, which reweights training samples by how much signal survives that cleaning, so the learned features track what the model actually uses for its output.
- **In plain words**: Researchers try to understand the internal signals of large neural networks by training a tool that breaks those signals into simple, named-like features. Standard tools only try to rebuild the internal signals faithfully, so they can spend effort on features that barely affect the model's answers. This paper filters out the parts of the signal that matter little for the output and gives more weight to examples that matter more, so the extracted features are more useful for explaining or steering the model.
- **Why it matters**: Being able to tell which concepts actually drive a model's decisions matters for interpretability and for controlling model behavior. The text reports that the combined method improves existing sparse autoencoders on downstream fidelity and task relevance, but the brief does not include the size or details of those gains, so their strength is not established here.
- **Background needed**: - Neural networks compute with internal activation vectors; interpretability asks what those vectors represent.
- An autoencoder compresses an input and rebuilds it; a sparse autoencoder forces only a few learned features to be active at once.
- Monosemantic features are ones that correspond to a single human-understandable concept.
- The standard training goal is to reconstruct activations accurately, which ignores whether the model's output depends on them.
- Downstream fidelity means how well the model's output is preserved when the reconstructed activations are used in place of the originals.
- Steering means changing a model's behavior by adjusting its internal features. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

Mechanistic interpretability aims to uncover how deep neural networks (DNNs) represent and process information, for example, by mapping neural representations to semantically meaningful concepts. In this context, sparse autoencoders (SAEs) have emerged as popular tools for learning more monosemantic features by reconstructing neural activations as sparse combinations of features. While the resulting features can be more interpretable, the reconstruction objective does not consider how the downstream model uses the activations to produce its output. The SAE can therefore learn interpretable features that have little relevance for the model's output, limiting their utility for several mechanistic interpretability applications such as identifying concepts that drive decisions or steering model behavior. In this work, we address this mismatch at two levels: (i) the representational level and (ii) the semantic level of the SAE dictionary. Specifically, we first propose CLEAR, a representation cleaning approach that removes components with little influence on downstream computation from the reconstruction target. This allows the SAE to devote its limited capacity to components with greater downstream influence, improving the sparsity-output-reconstruction trade-off. Second, we propose CUT, a semantic reweighting approach that uses each sample's retained magnitude after CLEAR cleaning as a relevance signal, indicating the task relevance of that sample. By emphasizing the reconstruction of samples with greater retained magnitude, we encourage the SAE to learn more task-relevant concepts. Our experiments demonstrate that the combined CLEARCUT improves existing SAEs in both downstream fidelity and the task relevance of the learned concepts.

</details>

### [Are Feature Discovery Algorithms Geometrically Biased?](https://arxiv.org/abs/2612.35140)
*Se Eun Choi, Paul Breiding* · `cs.LG` · arXiv:2612.35140v1 · relevance 0.24

- **In one sentence**: The paper asks whether dictionary-style feature discovery methods in mechanistic interpretability recover the geometry of a network's true features or instead reflect the algorithm's own geometric biases, using synthetic setups and the condition number of join decompositions.
- **In plain words**: Researchers try to understand AI models by splitting their internal signals into named "features," like sorting a mixed pile into labeled boxes. This paper asks whether the shape of the boxes found by these sorting tools reflects how the model really organizes information, or just the tool's own habits. Using test setups where the true features are known, the authors report that badly spaced features can get split or merged by the tool, which can make the recovered layout look neater than the real one.
- **Why it matters**: If feature-finding tools add their own geometric bias, then the clean-looking feature maps they produce may not be trustworthy evidence about how neural networks represent things. The work links this concern to a specific mathematical measure (the condition number of join decompositions from Breiding and Vannieuwenhoven), though the text does not show how widely the finding applies beyond the studied settings.
- **Background needed**: - Mechanistic interpretability: reverse-engineering what internal parts of a neural network compute.
- Feature discovery / dictionary learning: methods (such as sparse autoencoders) that decompose a network's activations into a set of directions or "features."
- Geometry of representations: how features are arranged as vectors or directions in a high-dimensional space.
- Condition number: a measure of how sensitive a mathematical problem is to small changes; a poorly conditioned setup is one where small errors get amplified.
- Feature splitting and merging: one true feature being reported as several, or several being reported as one.
- Reconstruction loss: how far the recovered decomposition is from the original signal; lower is better.
- Linear encoder: a simple model that maps inputs to features by a linear transformation. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

When feature discovery algorithms in mechanistic interpretability decompose neural activations, does the recovered geometry reflect the structure learned by the network or the geometric preferences of the algorithm? We study this question in synthetic configurations with known features, explore known feature discovery failures, and connect our findings to the condition number of join decompositions by Breiding-Vannieuwenhoven. Our experiments are guided by the geometry of that condition number. Even when the decomposition with respect to the ground-truth features is unique, poorly conditioned feature arrangements can lead to feature splitting and merging, often resulting in smaller reported condition numbers. For a simplified linear encoder, we show that under certain assumptions, the reconstruction loss contains a condition-dependent term. This provides a possible mechanism for favoring well-conditioned arrangements. Our results show that a well-conditioned recovered feature arrangement does not necessarily imply a well-conditioned underlying one. This calls into question whether learned dictionaries can be used as evidence for the geometry of neural representations. We further show that when features are considered as nonlinear manifolds, decompositions on these feature manifolds can be substantially better conditioned than those in their linear spans.

</details>

## AI for mathematics

### [Formal Theorem Proving with Lean World Models](https://arxiv.org/abs/2612.34760)
*Lazar Milikic, Etienne Bamas, Vladyslav Shashkov et al.* · `cs.AI` · arXiv:2612.34760v1 · relevance 0.34

- **In one sentence**: The paper trains Qwen3 4B and 8B provers to predict Lean goal states and error messages alongside proof steps, then uses GRPO reinforcement learning, reporting gains over a standard prover on miniF2F and ProofNet.
- **In plain words**: Automatic theorem provers write mathematical proofs in the Lean proof-checking language, and Lean then tells them whether each proof works. Usually a model writes the whole proof before Lean checks it, so it cannot react to mistakes along the way. This paper trains a model to also predict what Lean will report at each step, including error messages, and to use that prediction to fix a failed proof within the same answer.
- **Why it matters**: Reported results show the 8B model scoring higher than a standard prover on two benchmarks, and it can flag many of its own failed proofs before Lean checks them. Whether this holds on harder problems or other systems is not shown in the text, so the value is best read as a tested idea rather than a settled improvement.
- **Background needed**: - Formal theorem proving: proofs written in a language (here Lean) that a computer checks step by step, so a proof is either accepted or rejected.
- Goal state: the statement still left to prove at a given point in a Lean proof.
- miniF2F and ProofNet: standard benchmark sets of formal math problems (competition-style and undergraduate-style).
- pass@32: the share of problems solved when the model gets 32 attempts.
- Supervised fine-tuning (SFT) and GRPO: training by showing correct examples, then reinforcement learning that rewards successful proofs.
- Distilled reasoning: informal reasoning copied from a larger, more expensive language model as a teacher.
- Open-loop vs. closed-loop: generating everything without feedback versus adjusting based on observed results. · level: research-level
- Matched keywords: Lean, theorem proving, formal proof

<details><summary>Original abstract</summary>

Most recent neural provers write a whole formal proof before Lean checks it, so they run open-loop: without intermediate observations, a wrong assumption about the proof state can derail the attempt. Many also use informal reasoning distilled from larger, more expensive models before writing Lean proofs. We propose to train a \emph{Lean world model}, where the prover predicts Lean's goal states and error messages alongside its proof steps, learning explicit \emph{Lean-level reasoning} from Lean's feedback rather than from a large LLM teacher. Because it predicts errors, it can repair a proof within the same response, using the failed attempt and its predicted diagnosis. We train 4B and 8B Qwen3 models by supervised fine-tuning on feedback-annotated proofs followed by reinforcement learning (GRPO), and compare them with a standard prover trained through the same stages on targets without Lean annotations. After GRPO, the 8B world-model prover reaches $75.54\%$ mean pass@32 on miniF2F and $16.35\%$ on ProofNet, against $70.36\%$ and $13.93\%$ for the standard prover. Without informal reasoning, the world-model prover nearly matches the standard prover with distilled reasoning on miniF2F and leads it on ProofNet. As a bonus, the world-model prover can spot many of its own mistakes before Lean checks its proofs. It flags $70.6\%$ of attempts that Lean rejects on miniF2F ($98.5\%$ precision) and $58.7\%$ on ProofNet ($100\%$ precision). We release the data and models on Hugging Face and the code on GitHub.

</details>

### [Compositional RTL Verification with Theorem Proving and Model Checking](https://arxiv.org/abs/2612.32439)
*Yu Zeng, Todd Swanson* · `cs.LO` · arXiv:2612.32439v1 · relevance 0.30

- **In one sentence**: A flow in which an LLM agent writes a Lean specification, a design-faithful model and a proof, then generates SystemVerilog assertions that a commercial model checker proves on the RTL, with a machine-checked bridge theorem linking them to a block-level completeness guarantee.
- **In plain words**: Chip designers use short checkable rules, called assertions, to confirm that a circuit behaves correctly, but it is hard to know whether a set of rules is complete. This paper describes a method where an AI agent writes a formal specification and a model of a chip block, a theorem prover checks that the model meets the specification, and the rules generated from that model are then checked against the real circuit design. The authors report that on one 14-module data-routing block from a production tensor engine, the generated rule set covered 65% of functional registers versus 53% for the hand-written suite, and caught 92% of injected faults versus 89%.
- **Why it matters**: Judging whether verification is complete is a standard sign-off problem in chip design, and this paper offers a way to prove completeness rather than estimate it. The results come from a single block, and the text does not say how the approach would scale to larger designs, so its broader significance is uncertain.
- **Background needed**: - SystemVerilog Assertions (SVAs): short logic rules that a hardware design must always satisfy, checked by tools.
- Model checking: automatically exploring all reachable states of a circuit to prove a rule holds or find a counterexample.
- RTL (register-transfer level): the hardware description language code that defines a chip's logic.
- Lean: an interactive theorem prover in which mathematical statements and proofs are checked by a computer.
- Formal coverage and mutation testing: standard ways to measure how much of a design is verified and how many deliberately injected bugs the checks catch.
- Bridge theorem: a machine-checked statement that passing the generated rules implies the chip meets the specification.
- Tensor engine: a hardware accelerator for the matrix and tensor operations used in AI workloads. · level: research-level
- Matched keywords: Lean, theorem proving, theorem prover

<details><summary>Original abstract</summary>

LLMs now write SystemVerilog Assertions (SVAs) quickly and in large numbers, which makes an old sign-off question harder: are the assertions complete? Teams answer it only indirectly, with formal coverage, mutation scores and bug hunts. We present AssertALL, a flow in which an LLM agent does the heavy work and a theorem prover keeps it honest, so that completeness is proved rather than argued. The agent writes, in Lean, a functional specification of the block, a design-faithful model that follows the RTL, and a proof that the model meets the specification. A design-independent generator turns the proved model into per-clock SVAs, which a commercial model checker proves on the RTL. A machine-checked bridge theorem states that if every generated SVA holds, the RTL's port behaviour is allowed by the specification, so the many small model-checking results compose into one block-level guarantee. We applied the flow to a 14-module data-routing block of a production tensor engine, using Claude Code with Claude Opus 5.5; one engineer reviewed only the specification and the signal map. Measured with standard sign-off metrics against the block's mature hand-written suite (482 assertions), the generated suite (182 assertions) puts 65% of the functional registers into its formal core (hand-written: 53%). It detects 92% of functional mutation faults (89%). It catches every historical RTL bug in our experiments except one. The work also uncovered new specification, testbench and RTL issues.

</details>

## Robotics and embodied AI

### [SlotWorld: A Fast Object-Centric World Model for Robot Learning](https://arxiv.org/abs/2612.32619)
*Liangguang Zhou, Charles Cheng Ji, Tianxing Zhou et al.* · `cs.LG` · arXiv:2612.32619v1 · relevance 0.20

- **In one sentence**: SlotWorld is an object-centric world model that encodes each frame as a few learned object slots, trained jointly with their action-conditioned dynamics, to enable fast long-horizon rollouts for robot policy learning, planning, and behavior cloning.
- **In plain words**: Robots can learn faster if they can practice inside a computer model of the world instead of on real hardware. This paper presents SlotWorld, a model that describes each camera frame using a handful of "object slots" (compact summaries of the objects in the scene) and learns those summaries together with how they respond to the robot's actions. The authors report that it runs much faster than earlier models, can predict long sequences of bimanual manipulation more accurately, and lets a robot learn an air-hockey policy in 29 seconds, compared with over 15 hours in a leading video-based world model.
- **Why it matters**: Making world models small and fast could make learning in simulation practical for robots, which matters because real-robot trials are slow and costly. The claims are from the paper's abstract and have not been independently checked; the air-hockey comparison is a single reported task, so how well it generalizes is unclear.
- **Background needed**: - World model: a learned simulator that predicts what the next scene looks like given an action, so a robot can "imagine" outcomes.
- Frozen visual representation: a pretrained image encoder whose weights are not updated, so it was not built to make future prediction easy.
- Object slots: a small set of vectors, each meant to hold one object's state, instead of a full image or many pixel-level features.
- Action-conditioned dynamics: how the scene changes in response to what the robot does.
- Rollout: a predicted sequence of future states from a starting frame.
- Reinforcement learning in imagination: training a control policy by trial and error inside the world model rather than the real environment.
- Behavior cloning: learning a policy by imitating recorded demonstrations. · level: research-level

<details><summary>Original abstract</summary>

World models let robots plan and learn policies without costly trials on real hardware. Existing world models typically learn dynamics on top of a frozen visual representation that was never trained to be predictable, and are either too slow for policy learning or inaccurate over long horizons. We present SlotWorld, a world model that represents every frame with a few object slots and learns them jointly with their action-conditioned dynamics, predicting hundreds of steps from a single frame. This small object-centric state makes its rollouts up to two orders of magnitude faster than prior world models, fast enough to run as a real-time interactive simulator on a consumer GPU. SlotWorld predicts long rollouts of real bimanual manipulation and dynamics more accurately than prior world models, and makes reinforcement learning in imagination practical. An air-hockey policy trained inside SlotWorld in 29s beats one trained for over 15 hours inside a state-of-the-art video world model. SlotWorld also supports planning and behavior cloning, and renders 3-D scenes better than a recent 3-D world model.

</details>

### [Driving-LRM: 4D Large Reconstruction Model for Driving Scenes](https://arxiv.org/abs/2612.35513)
*Junge Zhang, Yanqi Jia, Runze Liao et al.* · `cs.CV` · arXiv:2612.35513v1 · relevance 0.19

- **In one sentence**: Driving-LRM proposes a feed-forward 4D large reconstruction model for driving scenes, using a spatio-temporal BEV decoder that lifts multi-view image tokens into per-timestep voxel volumes for simulation-ready 3D representations.
- **In plain words**: Self-driving car developers want realistic computer simulations of roads so they can test software without collecting endless real-world data. This paper describes a model that takes video from several cameras on a vehicle and turns it into a 3D scene that changes over time. The text presents this as a way to make simulated driving look more realistic and consistent across time.
- **Why it matters**: Closing the gap between simulated and real driving is a practical problem for autonomous vehicle testing, so the approach may matter for that work. The abstract only describes the design and its stated goal; it does not report measured results, so how well it performs is not established here.
- **Background needed**: - Sim-to-real gap: the mismatch between simulated and real-world sensor data that can make software trained in simulation fail on real roads.
- Feed-forward reconstruction: a neural network that builds a 3D scene in a single pass, rather than optimizing a scene slowly for each new video.
- BEV (bird's-eye view): a top-down map-like representation of the space around a vehicle.
- Voxel: a 3D grid cell, the 3D equivalent of a pixel.
- Multi-view tokens: chunks of image data from several cameras, processed by the model.
- Cross-attention: a mechanism that lets one set of features pull in relevant information from another set.
- 4D: 3D space plus time. · level: research-level

<details><summary>Original abstract</summary>

High-fidelity driving simulation is essential for advancing autonomous driving systems in perception, planning, and policy learning. As simulation becomes a scalable alternative to real-world data collection, photorealistic and spatio-temporally consistent rendering is critical for bridging the sim-to-real gap. However, achieving such realism is challenging due to complex motion dynamics, diverse scene appearances, and sparse sensor observations in real-world driving data. To address these, we propose Driving-LRM, a 4D large reconstruction model for driving scenes built around a Spatio-Temporal BEV decoder that lifts multi-view tokens into per-timestep voxel volumes and refines patch-centric queries with multi-scale temporal and frame-level spatial cross-attention. By leveraging feed-forward reconstruction, Driving-LRM converts real-world video sequences into reliable and temporally coherent 3D representations, providing a strong foundation for high-fidelity driving simulation and autonomous driving development. Project website: https://driving-lrm.github.io/

</details>

## Security and cryptography

### [Understanding Differential Privacy Guarantees in Split Vertical Federated Learning](https://arxiv.org/abs/2612.34091)
*Maxime Cacace-Soret, Takao Murakami, Isao Echizen* · `cs.CR` · arXiv:2612.34091v1 · relevance 0.15

- **In one sentence**: This paper formalizes differential privacy guarantees for split vertical federated learning, where parties exchange intermediate embeddings, and analyzes how the noise needed scales with the number of protected fragments for linear releases.
- **In plain words**: Several organizations each hold different information about the same people and want to train a shared model without sharing raw data; instead they pass along processed summaries. The paper shows that when the organizations' data are statistically linked, those summaries can leak private details about one party's data to another, and that standard privacy protections need careful definition in this setting. The authors build a common framework for what "protecting" data means here and measure how much noise privacy requires under different ways of combining the summaries.
- **Why it matters**: Vertical federated learning is used where data sits in separate silos, such as banks or hospitals with different records on the same customers, so the privacy scope of these exchanges matters in practice. The text reports experiments on tabular and image data that confirm the predicted noise gaps, though the scope of those experiments is not detailed in the text provided.
- **Background needed**: - Vertical federated learning: several parties hold different features about the same users and jointly train a model without pooling raw data.
- Embedding: a compressed numerical representation of raw data that a party sends to others instead of the raw data.
- Differential privacy (DP): a guarantee that an output reveals little about any single individual's record, achieved by adding calibrated random noise; the privacy budget measures how strong the guarantee is.
- Adjacency relation: the definition of which two datasets count as "neighbors" differing by one protected unit, which determines what the guarantee covers.
- Reconstruction attack: an attempt to recover private inputs from the shared representations.
- Statistical dependence: when features held by different parties are correlated, so one party's embedding can hint at another's data. · level: research-level

<details><summary>Original abstract</summary>

Vertical federated learning (VFL) enables parties holding different features about the same users to train a joint model by exchanging intermediate results rather than their raw data. In this setting, differential privacy (DP) can limit the information disclosed through these exchanges. However, in VFL, data held by different parties may be statistically dependent. These dependencies can persist after encoding, allowing an attacker to infer private data from representations released by other parties, particularly when protection levels are heterogeneous. We demonstrate this risk through a reconstruction attack, which motivates a closer examination of privacy guarantees in VFL. To clarify their scope, we develop a framework for formalizing privacy guarantees across common VFL settings. We introduce a unified framework of adjacency relations in VFL, covering different protection granularities and types of changes, including settings with partially observed users. Building on this framework, we study noise calibration for VFL protocols that release intermediate embeddings. Our analysis of linear releases then reveals that the cost of differential privacy strongly depends on how representations are combined: at a fixed privacy budget, the required noise can exhibit sublinear to linear growth with the number of protected fragments. Experiments on tabular and image datasets confirm these predicted calibration gaps, providing a common basis for analyzing the scope and cost of DP guarantees across embedding-based VFL protocols. We also examine existing split-VFL mechanisms and compare their utility under matched user-level embedding privacy budgets.

</details>

### [Smooth Indistinguishable Distributions for Differentially Private Mechanisms](https://arxiv.org/abs/2612.31386)
*Akito Yamamoto, Tetsuo Shibuya* · `cs.CR` · arXiv:2612.31386v1 · relevance 0.11

- **In one sentence**: The paper introduces (ε,β)-smooth indistinguishable distributions as a flexible framework for building ε-differentially private mechanisms, and uses it to extend the staircase mechanism to smooth sensitivity.
- **In plain words**: Differential privacy is a way of releasing statistics about data so that no single person's record can be detected from the output. This paper proposes a new family of probability distributions that can be tuned with a parameter β to build such privacy-protecting noise in a more flexible way. The authors apply it to the staircase mechanism, a known noise design, to make it work with smooth sensitivity, a measure that can be tighter than the worst case.
- **Why it matters**: Better noise designs for differential privacy can mean less distortion in published results for the same privacy guarantee. The text describes a unifying framework, but it does not report quantitative comparisons, so the practical size of the benefit is unclear from the summary alone.
- **Background needed**: - Differential privacy: a guarantee that an output reveals almost nothing about whether any one individual's data was included.
- Privacy parameter ε (epsilon): smaller values mean stronger privacy.
- Noise mechanism: a rule that adds random noise to a query answer to hide individuals.
- Global vs. smooth sensitivity: how much one record can change an answer; the worst case over all datasets (global) versus a local, data-dependent measure (smooth).
- Staircase mechanism: a noise distribution with a step-shaped density, reported to minimize expected noise under global sensitivity with unbounded output.
- Probability distribution and density: a function describing how likely different noise values are. · level: research-level

<details><summary>Original abstract</summary>

With the increasing volume of information in modern society, the importance of research on privacy protection is often highlighted. In particular, the concept of differential privacy has attracted attention in both theoretical and practical aspects. However, further refinement of the fundamental differentially private mechanisms remains an important challenge. First, this study aims to deepen the basic probability distributions associated with outputs and proposes $(\epsilon,\beta)$-smooth indistinguishable distributions, a novel family of probability distributions for the unified and more flexible constructions of $\epsilon$-differentially private mechanisms. The distributions are generated based on a given $\beta$ value for both global sensitivity- and smooth sensitivity- based cases without fixing a base function, enhancing the flexibility of mechanism construction. Next, we focus on the staircase mechanism, which theoretically achieves the smallest expected amount of noise among mechanisms based on the global sensitivity with unbounded output range. However, the incorporation of smooth sensitivity into the staircase mechanism was not straightforward. In this situation, we use the proposed framework of smooth indistinguishable distributions. Specifically, we first realize that the staircase mechanism can be implemented within the smooth indistinguishable framework and propose the advanced staircase mechanism. Based on the observations, we also refine the basic smooth indistinguishable distributions. Overall, this study will be a key piece for deepening the fundamental concept of differential privacy and exploring optimal mechanisms. The Python implementation of the experiments are available at https://github.com/ay0408/SID.

</details>

## Algorithms and complexity

### [Finding the Sink Takes More Time: An Almost Cubic Lower Bound for Finding the Sink of a USO](https://arxiv.org/abs/2612.31706)
*Eleni Batziou, John Fearnley, Alexandros Hollender et al.* · `cs.DS` · arXiv:2612.31706v1 · relevance 0.19

- **In one sentence**: This paper proves improved worst-case query lower bounds for finding the sink of a unique sink orientation (USO) of a d-dimensional cube: Ω(d^3/log d) for deterministic algorithms and Ω(d^2/log d) for randomized ones, up from Ω(d^2/log d) and Ω(d).
- **In plain words**: This paper is about a puzzle-like search problem on the corners of a multi-dimensional cube, where each edge is arrowed and a hidden "sink" corner must be found by asking about individual arrows. The authors show that any method, whether it is deterministic or uses random guesses, needs many more questions in the worst case than earlier results required. The text describes these as lower bounds, meaning proofs that no algorithm can do better than a given number of queries.
- **Why it matters**: Unique sink orientations are a model that links to linear programming and the question of how fast simplex-style methods can run, so tighter limits on query-based search matter for that area. The text does not state any connection to practical applications, and I am not sure how much these bounds would change the wider picture.
- **Background needed**: - A cube of dimension d has 2^d corners, each connected to d neighbours along its edges.
- A unique sink orientation assigns a direction to every edge so that exactly one corner (the sink) has all edges pointing into it, and every other face has its own local sink.
- A "query" asks for the direction of one edge or the orientation at one corner; algorithms are judged by how many queries they need.
- Deterministic algorithms always follow the same steps; randomized algorithms may flip coins, and their lower bounds are usually weaker.
- Big-Omega notation: a lower bound saying the number of queries grows at least as fast as the given expression as d increases, up to constant factors.
- Context: this sits in query complexity, which studies how much information must be gathered to solve a problem. · level: research-level

<details><summary>Original abstract</summary>

We provide new query lower bounds for the Unique Sink Orientation (USO) problem. Prior work has shown that deterministic algorithms for the problem require $\Omega(d^2/\log d)$ queries in the worst case, while randomized algorithms require $\Omega(d)$ queries. We improve both bounds: we show that deterministic algorithms require $\Omega(d^3/\log d)$ queries and randomized algorithms require $\Omega(d^2/\log d)$ queries.

</details>

### [An FPT $2$-approximation algorithm for clique-width](https://arxiv.org/abs/2612.33245)
*O-joung Kwon* · `cs.DS` · arXiv:2612.33245v1 · relevance 0.17

- **In one sentence**: The paper gives a fixed-parameter algorithm that, for a graph of clique-width at most k, produces a clique-expression using at most 2k labels (or reports that the clique-width exceeds k), obtained by exactly solving module-width in fixed-parameter time.
- **In plain words**: The paper is about a way of measuring how "complicated" a network of nodes and links is, called clique-width, and about computing a recipe that builds the network using a limited number of labels. The authors present a method that, given a graph and a number k, either says the graph is more complicated than k or builds a recipe using at most 2k labels. The running time depends on k in a way that is exponential but only in k, not in the size of the graph, which is what "fixed-parameter" means here.
- **Why it matters**: Clique-width is hard to compute exactly, and earlier fixed-parameter methods gave approximations with a bound of 2^(k+1) minus 1 labels, which grows very fast with k. The text presents this as the first fixed-parameter constant-factor approximation, so it narrows that gap; its practical significance beyond theory is not stated in the text.
- **Background needed**: - Graph: a set of vertices (nodes) joined by edges (links).
- Clique-width: a number measuring how a graph can be built by repeatedly creating vertices with labels, joining all pairs of differently labelled vertices, and relabelling; fewer labels means a simpler structure.
- Clique-expression: the explicit step-by-step recipe for building a graph that uses those labels.
- Approximation algorithm: a method that returns an answer guaranteed to be within a fixed factor of the optimum, here at most twice the minimum number of labels.
- Fixed-parameter tractable (FPT): solvable in time f(k) times a polynomial in the graph size, so the exponential cost is confined to the parameter k.
- Rank-width and module-width: related graph measures; module-width is the tool used to obtain the result. · level: research-level

<details><summary>Original abstract</summary>

We present an algorithm that, given an $n$-vertex graph $G$ and an integer $k>0$, runs in time $2^{O(k^{10})}n^2$ and either correctly reports that the clique-width of $G$ is larger than $k$ or constructs a clique-expression for $G$ with at most $2k$ labels. This is the first fixed-parameter algorithm to approximate clique-width within a constant factor. The previous best bound, obtained via rank-width, was $2^{k+1}-1$ labels. We obtain this approximation by giving an exact fixed-parameter algorithm for module-width.

</details>

## Programming languages and formal methods

### [When AI Writes the Code: Rethinking the Software Engineering Curriculum](https://arxiv.org/abs/2612.32431)
*Daniel Russo* · `cs.SE` · arXiv:2612.32431v1 · relevance 0.14

- **In one sentence**: A systematic review of AI-assisted development studies, a check of SWEBOK v4 and CS2023 reference curricula, and an analysis of 109 software engineering course syllabi, leading to proposed topic placements, assessment tasks and learning outcomes for teaching human oversight of AI-generated code.
- **In plain words**: Software engineering courses are still designed for a world where people write all the code by hand, while students increasingly work with AI assistants that write it for them. The authors reviewed existing studies of AI-assisted programming, checked the main reference curricula, and read the learning goals of 109 university courses to see whether they teach how to check AI-written code. They found that the reference curricula do not list these skills, only a few courses mention any of them, and many courses have an AI-use policy instead.
- **Why it matters**: Curriculum committees and instructors need concrete guidance on what to teach as AI tools become routine in programming work. The paper offers one proposed mapping from the identified skills to existing curriculum topics, which may help course design, though its effect on student learning is not tested in the text provided.
- **Background needed**: - Software engineering: the discipline of building and maintaining software reliably, beyond just writing code.
- SWEBOK v4 and CS2023: widely used reference documents that list what software engineering and computer science curricula should cover.
- Learning outcomes: statements of what a student should be able to do after a course; a syllabus is the course plan that lists them.
- AI-assisted development: using AI tools (such as code-generating assistants) to write, test or modify software.
- Human oversight: the people's role in checking, judging and correcting AI output before it is relied on.
- Systematic literature review: a structured method for finding and summarising all relevant published studies on a question. · level: intermediate

<details><summary>Original abstract</summary>

What should a software engineering course teach students who develop software with AI assistants? The established curriculum guidance offers instructors only partial help, and we are not aware of a software engineering textbook that organises its teaching around current AI-native challenges. This paper supports curriculum development by providing evidence from existing practice and the body of knowledge. To do so, we first performed a systematic literature review of empirical studies of AI-assisted software development. We identified fourteen competencies, such as verifying AI-generated code against its requirements, judging whether AI-generated tests exercise the specified behaviour, or deciding whether to repair or rewrite generated code. We interpret twelve of the fourteen as forms of human oversight. Second, we checked whether the reference curricula already include them. Neither SWEBOK v4 nor CS2023 lists any of the AI-specific competencies among its topics or learning outcomes, although CS2023's separate guidance on generative AI discusses verification and code comprehension. Third, we analysed the learning objectives and teaching topics of 109 globally distributed software engineering courses. Only ten courses state any of the fourteen competencies, and only six link one to AI. Eight competencies are stated in no course. Meanwhile, 26 courses publish a policy on AI use, so students are more often told whether they may use AI than what they should learn to do with it. Finally, we propose, for each competency, an existing topic under which it could be taught in the current curricular framework, along with two assessment tasks and learning outcomes worded for a syllabus. These proposals give instructors and curriculum committees a concrete place to start.

</details>

### [Specializing Language Models for EPANET Coding through Synthetic Data Generation and Fine-Tuning](https://arxiv.org/abs/2612.34530)
*Oriol Al\`as, Ian Palac\'in, Llu\'is Echeverria et al.* · `cs.SE` · arXiv:2612.34530v1 · relevance 0.12

- **In one sentence**: The paper builds synthetic training data and fine-tunes open-weight Qwen2.5-Coder models into EPANET-Coder, a family of models specialized for writing EPANET water distribution network modelling code, and reports they beat several frontier LLMs on the authors' evaluation.
- **In plain words**: Water distribution networks are the pipe-and-pump systems that deliver drinking water, and EPANET is a widely used software tool for simulating them. This paper asks whether a smaller, openly available AI model can be trained to write EPANET code well, so that utilities could run it locally instead of sending data to outside commercial services. The authors generate problem descriptions and code answers automatically, check their quality, and use them to fine-tune six models.
- **Why it matters**: It offers a concrete route for running capable AI assistants on local hardware in infrastructure settings where data confidentiality and recurring costs matter. The text reports the largest fine-tuned model edging out a named frontier model by 3.1 percentage points at lower inference cost, but the evaluation details (benchmark, test scenarios, and how the "GPT-6 Astra" comparison was run) are not given in the summary, so the strength of that claim is hard to judge from this text alone.
- **Background needed**: - EPANET: public software for simulating water pipe networks (pipes, pumps, tanks, demand).
- Large language model (LLM): an AI system trained on text that generates text, including code.
- Open-weight model: a model whose trained parameters are publicly downloadable, so it can run on your own machines.
- Fine-tuning: further training a pre-trained model on a smaller, task-specific dataset.
- Synthetic data: training examples produced automatically (here, by a pipeline) rather than collected from real users.
- Percentage points: the difference between two percentage scores, not a percentage change.
- Inference cost: the computing expense of running a model to get an answer. · level: intermediate

<details><summary>Original abstract</summary>

Generative and agentic artificial intelligence is transforming system operation and management across engineering domains, enabling natural-language interaction, automated workflows, and decision support. Frontier Large Language Models (LLMs) demonstrate increasing capabilities in domain-specific engineering tasks, including the operation of Water Distribution Networks (WDNs). However, reliance on proprietary models introduces recurring costs, vendor lock-in, and data confidentiality concerns. Custom fine-tuning and deployment of LLMs can be prohibitive due to training data scarcity and computational and maintenance costs. This work proposes a two-stage framework for developing resource-efficient EPANET coding agents based on open-weight language models, combining synthetic data generation with targeted fine-tuning. First, a synthetic data-generation pipeline constructs natural-language problem descriptions and corresponding code solutions and iteratively validates their quality. Second, six open-weight Qwen2.5-Coder models are fine-tuned on the generated corpus, resulting in EPANET-Coder, a family of domain-specialized models for EPANET modelling tasks. We evaluate the framework against general-purpose LLMs and state-of-the-art code generation models across different coding scenarios. EPANET-Coder-32B outperformed all evaluated frontier models, surpassing the best-performing one (GPT-6 Astra) by 3.1 percentage points at lower inference costs, while fine-tuning consistently improved performance, with gains of up to 73.96 percentage points over the respective base models. These findings demonstrate that the framework provides a practical and scalable approach for developing resource-efficient, domain-specialized coding assistants that enable local deployment without transmitting sensitive data to external providers, reducing vendor dependence and protecting data confidentiality.

</details>

## Systems and networking

### [Hepha OS: Towards Generative IoT Operating Systems by Automatically Synthesizing Verified System Specifications](https://arxiv.org/abs/2612.34356)
*Tong Sun, Haotian Zhong, Renjie Li et al.* · `cs.OS` · arXiv:2612.34356v1 · relevance 0.11

- **In one sentence**: Hepha OS uses an LLM-driven pipeline to generate missing capabilities for IoT operating systems by completing mechanisms guided by obligations and linking verified function specifications across a codebase, evaluated on four tasks across TF-M, NuttX, RT-Thread, and OP-TEE.
- **In plain words**: Many small "Internet of Things" operating systems (the software that runs cheap connected devices) each lack features the others have, but adding a missing feature usually means rebuilding a tangled piece of code by hand. This paper presents Hepha OS, which tries to generate such missing features automatically from a high-level description. The authors report that, using GPT-5.4, it reached 100% function accuracy on three tasks that had existing code to borrow from, and that it added multithreading to OP-TEE with two targeted pieces of architectural guidance.
- **Why it matters**: Reusing features across fragmented device operating systems could lower the effort of maintaining them, and automatic generation with checked specifications could make the results more trustworthy. The text gives only four evaluation tasks and does not describe how broadly the results generalize, so the practical value is still unclear.
- **Background needed**: - Operating system (OS): core software that manages a device's hardware and programs.
- Internet of Things (IoT): networked small devices such as sensors and controllers, often with tight memory and power limits.
- Multithreading: running several sequences of tasks within one program at once.
- Function specification: a formal statement of what a piece of code must do, which can be checked against the code.
- Large language model (LLM): an AI system that generates code from natural-language or structured prompts; GPT-5.4 is the model used here.
- Donor code: existing working code in another project that can be adapted as a building block.
- Trusted Firmware-M (TF-M), NuttX, RT-Thread, OP-TEE: named embedded or secure-world OS projects used as test targets. · level: research-level

<details><summary>Original abstract</summary>

The Internet of Things (IoT) operating system (OS) ecosystem is fragmented. A capability missing from one OS may already exist in another, yet adding it often requires reconstructing a mechanism that spans OS-specific state, control paths, and lifecycle operations. We present \textbf{Hepha OS}, a system that generates missing IoT OS capabilities from high-level requirements. Its \emph{obligation-guided mechanism completion} distinguishes functionality already provided by the target OS from code that can serve as a building block, and completes the missing mechanism while resolving dependencies introduced by each design choice. Hepha OS then applies \emph{design-preserving global specification linking} to translate the design into coordinated function specifications, reconciling interfaces, shared state, ownership, lifecycles, and build dependencies across the repository. We evaluate \name{} on four tasks across TF-M, NuttX, RT-Thread, and OP-TEE. Under GPT-5.4, Hepha OS achieves 100\% function accuracy on the three donor-backed tasks and realizes multithreading in OP-TEE with two targeted pieces of architectural knowledge. Our work is available at https://gitee.com/emnets/HephaOS

</details>

### [Intermittent Hardware Faults in ML Training: Modeling Fidelity and Detection Gaps](https://arxiv.org/abs/2612.32094)
*Anubhav Bhatla, Vincent Quentin Ulitzsch, Peter W. Deutsch et al.* · `cs.AR` · arXiv:2612.32094v1 · relevance 0.10

- **In one sentence**: ENDURE, a software fault-injection framework calibrated to netlist-level hardware behavior, is used to study how intermittent hardware faults affect Transformer training on processing-element arrays, exposing gaps in anomaly detectors and proposing a spatial-fingerprint detector.
- **In plain words**: Large AI models are trained over many days on huge clusters of chips, and occasionally a chip has a flaky fault that comes and goes. This paper studies how such faults damage training without running it at the slow, detailed hardware-simulation level. The authors report two blind spots in existing monitors: some faulty runs end up worse but never trigger an alarm, and others get badly damaged before the alarm fires. They also propose a new detector that looks for the repeating pattern a single faulty spot leaves behind, which the text says catches faults the others miss and can help locate them.
- **Why it matters**: Hyperscaler reports cited in the text describe intermittent hardware faults as a growing threat to large training runs, so detectors that miss silent damage matter for reliability. Whether the proposed fingerprint detector works beyond the three Transformer models and array setups studied is not shown in this brief.
- **Background needed**: - Model training: an AI model is improved over a long run by repeatedly adjusting its numbers; a bad chip can corrupt those numbers.
- Processing element (PE) array: a grid of small arithmetic units on a chip that performs the matrix multiplications at the heart of Transformers.
- Intermittent fault: a hardware defect that appears only sometimes, unlike a permanent break.
- Gate-level simulation: modeling the chip's logic circuits one by one; accurate but too slow for full training runs.
- Software fault injection: deliberately inserting errors into a running software model to mimic hardware faults, which is faster but can be unrealistic.
- Anomaly detector: a monitor that raises an alert when training signals such as loss move outside their normal range. · level: research-level

<details><summary>Original abstract</summary>

Recent hyperscaler reports identify intermittent hardware faults as a growing threat to machine learning training. Understanding their impact requires full training runs, but gate-level simulation is prohibitively slow. Prior studies therefore use software injection with simplifying assumptions about error placement, values, and timing. We present ENDURE, a framework for faithful software injection that preserves these aspects through reverse binding, netlist-derived, operand-keyed tables, and intermittent activation. Modeling three Transformer architectures on processing element arrays, we identify two gaps in training-anomaly detectors, which flag excursions in training signals: faults can harm model quality without triggering them (damaged but undetected runs), or cause substantial damage before detection (late detection). Prior simplifications distort these findings: sampled error values make faults appear detectable, while random placement hides them. We propose a fingerprint detector that leverages recurring spatial error patterns of a localized defect. It catches faults prior detectors miss and helps localize them.

</details>

## Human-computer interaction

### [How addictive are Short-form Videos? Simulating Users to Study Addiction Risk And Identify Addictive Content at Scale](https://arxiv.org/abs/2612.31594)
*Denis Savytski, Stefan Shakeri, Alexandr Volkov et al.* · `cs.HC` · arXiv:2612.31594v1 · relevance 0.12

- **In one sentence**: The paper uses LLM-based simulated social media users to administer a validated short-video addiction scale at scale and to build an automatic method that flags addiction-related features in individual short videos.
- **In plain words**: Researchers wanted to know how addictive short videos, such as TikTok clips, are, but studying real people is slow and hard to scale. They built AI "agents" that imitate short-form and long-form video users, checked that the agents' answers looked like real users' answers, and gave 5,000 of them a standard addiction questionnaire. They report that the short-form video users showed noticeably higher addiction-related tendencies, and they also used the agents to find videos with more addiction-related features.
- **Why it matters**: Short-video apps are used for long daily stretches, so a way to study addiction across many people and at the level of individual videos could inform research on problematic phone use and platform design. The text does not describe how well the agent approach holds up beyond its own validation, so its broader reliability is unclear.
- **Background needed**: - Short-form video: brief vertical clips (e.g., TikTok, Reels, Shorts) shown in an endless scrolling feed.
- LLM (large language model): an AI system trained on large amounts of text that can generate human-like responses.
- Social media agent: an LLM-driven simulated user that is given a persona and responds to content as a person might.
- Validated psychological instrument: a questionnaire previously tested to measure a trait reliably; here, the Short Video Addiction Scale (SVAS).
- Content-level vs. user-level: user-level asks who is addicted; content-level asks which videos carry addiction-related features.
- The paper's claims rest on simulated responses checked against real user responses, so they are not direct measurements of real people's behavior. · level: intermediate

<details><summary>Original abstract</summary>

The average TikTok user spends 107 minutes daily on the platform, with heavy users exceeding 4 hours. Despite this high level of consumption, our understanding of short-form video addiction is limited. Current research focuses predominantly on direct user studies, which are difficult to scale across populations and do not focus on content-level addiction. In this paper, we bridge these gaps by deploying social media agents at scale, building on recent advances in LLMs' ability to mimic human responses. In particular, we construct social media agents that simulate short- and long-form video users and validate that their generated outputs are indistinguishable from real user responses to social media content. To examine users' addiction tendencies at scale, we adapt and administer the Short Video Addiction Scale (SVAS), a validated psychological instrument, to 5,000 social media agents representing short- and long-form video users, and find substantially higher addiction-related tendencies among short-form video users. Furthermore, we examine addiction at the content level and use social media agents to develop a reliable, automatic method for identifying short-form videos with more addiction-related features. Together, these results provide a scalable framework for studying problematic short-form video use from both the user and content perspectives.

</details>

### [ClarifyVA: Uncertainty-Aware Proactive Clarification for Human-LLM Agent Collaborative Visual Analytics](https://arxiv.org/abs/2612.34785)
*Yuheng Zhao, Xinhang Xie, Yicheng Gao et al.* · `cs.HC` · arXiv:2612.34785v1 · relevance 0.08

- **In one sentence**: ClarifyVA is a decision-theoretic framework that lets an LLM agent for visual analytics decide, before executing, whether and which clarifying questions to ask when a user's query is ambiguous, evaluated via a technical test, case studies, and a user study.
- **In plain words**: AI assistants that turn a plain-language data question into charts and analysis can produce neat-looking results that answer the wrong question, and fixing that afterward is costly. This paper proposes ClarifyVA, which estimates how unsure the assistant is about what the user really wants, asks a question only when the answer is likely to matter enough to be worth interrupting the user, and updates its plan as the user replies. The authors report better accuracy and clarity on controlled tasks, useful support in open-ended expert analysis, and higher perceived alignment and trust with lower workload in a user study.
- **Why it matters**: As LLM agents take on more of the analysis work, deciding when to stop and ask is a practical design problem that affects both efficiency and trust. The approach ties uncertainty estimation and interaction cost into one decision rule, which may be relevant beyond visual analytics to other agentic tools, though the text alone does not show how well it generalizes.
- **Background needed**: - LLM agent: an AI system that carries out multi-step tasks, such as writing and running data-analysis code, rather than only answering one question.
- Visual analytics: using interactive charts and computation to explore and understand data.
- Latent intent: what the user actually means or wants, which is not fully stated in their query.
- Belief distribution: a set of probabilities over several possible interpretations or plans, showing how unsure the system is.
- Expected value of clarification: a rough estimate of how much a question would improve the outcome, weighed against the cost of interrupting the user.
- Decision-theoretic: choosing actions by weighing likely outcomes and costs numerically.
- Workload and trust: user-study measures of mental effort and confidence in the system. · level: intermediate

<details><summary>Original abstract</summary>

Large language model (LLM) agents increasingly support visual analytics by generating data processing, statistical analysis, and visualization workflows from natural-language queries. However, ambiguous queries can produce plausible workflows that misalign with users' latent intent, requiring costly post-hoc correction. Preventing such misalignment requires agents to identify consequential ambiguity before execution while avoiding unnecessary interruptions. We introduce ClarifyVA, an uncertainty-aware proactive clarification framework for agentic visual analytics that uses a decision-theoretic method for determining what and whether to clarify. ClarifyVA approximates uncertainty about users' latent analytical intent through a belief distribution over generated candidate plans and identifies key divergent decision dimensions among plans. It selects clarification questions by balancing their expected value of clarification against interaction cost to decide whether and what to clarify. User responses will update the plan belief across multi-turn collaboration, progressively constraining the agent's execution. We implement ClarifyVA as an interactive prototype and evaluate it through a technical evaluation, case studies, and a user study. ClarifyVA improved outcome accuracy and clarification quality on controlled tasks, supported open-ended expert analysis, and increased perceived alignment and trust while reducing workload. These results demonstrate that proactive clarification can support more reliable and efficient human-LLM agent visual analytics.

</details>

## Information theory

### [Bounds on Approximate $k$-Uniform States](https://arxiv.org/abs/2612.31922)
*Yu Ning, Fei Shi, Xiande Zhang et al.* · `quant-ph` · arXiv:2612.31922v1 · relevance 0.13

- **In one sentence**: The paper proves non-existence results for approximate k-uniform states by generalizing the shadow bound for exact k-uniform states, and as a side result establishes the shadow bound for k-uniform states of ququart (four-level) systems, settling a conjecture of Shi et al.
- **In plain words**: The paper studies quantum states of many particles in which every small group of k particles looks completely random when examined alone. Exact versions of these states do not always exist, and even when they do, they cannot be made perfectly in a lab, so researchers use a looser "approximate" version. The authors show that certain approximate versions also cannot exist for some parameter choices.
- **Why it matters**: Knowing which parameter combinations are impossible guides where researchers should look for useful multiparty quantum states, such as those used in quantum error-correcting codes and secret sharing. The text does not itself describe those applications, so this link is my inference rather than a stated result.
- **Background needed**: - A pure quantum state describes a whole system of particles with no added randomness from outside.
- A reduced density matrix describes the state of a subset of the particles when the rest are ignored.
- The maximally mixed state is the fully random state, the quantum analogue of a fair coin for each particle.
- A k-uniform state is one where every group of k particles is maximally mixed.
- A "shadow bound" is an inequality limiting which parameters allow such states; the paper extends it to the approximate case.
- Ququart means a four-level quantum system, the generalization of a qubit (two-level).
- Non-existence results show that no state with the given properties can exist for certain parameters. · level: research-level

<details><summary>Original abstract</summary>

A $k$-uniform state is a pure state whose $k$-party reduced density matrices are all equal to the maximally mixed state. $k$-uniform states are important objects in quantum information theory and have been thoroughly studied in the literature. However, $k$-uniform states may neither exist for certain parameters, nor be exactly realized in physical experiments even when they exist. These limitations motivated a relaxation of $k$-uniform states, namely approximate $k$-uniform states, whose $k$-party reduced density matrices are all sufficiently close to the maximally mixed state. Yet, approximate $k$-uniform states may still not exist for certain parameters, even if they satisfy a relaxed condition. In this paper, we show the non-existence of approximate $k$-uniform states, by generalizing the shadow bound for $k$-uniform states to approximate $k$-uniform states. As a byproduct, we also establish the shadow bound for $k$-uniform states in ququart systems, thereby settling a conjecture posed by Shi et al. [IEEE Trans. Inf. Theory, 71 (2025), 413--425].

</details>

### [Perceptual Distributed Image Compression via Controlled Stochastic Reconstruction](https://arxiv.org/abs/2612.32005)
*Guojun Xu, Jianwen Xiang, Yaning Xie et al.* · `cs.CV` · arXiv:2612.32005v1 · relevance 0.10

- **In one sentence**: The paper studies the perception-distortion trade-off in distributed image compression, where the decoder uses correlated side information, and proposes SPDIC, which combines controlled stochastic latent refinement with textual and multiscale visual side information.
- **In plain words**: When an image is compressed, the decoder can sometimes use a related picture it already has (such as the other camera view in a stereo pair) to help rebuild it. This paper looks at how that extra information affects the tradeoff between an image looking realistic and matching the original pixel by pixel. The authors propose a method that adds controlled random detail back during decoding to restore texture lost in compression, and report better perceptual quality across several bitrates on KITTI Stereo and Cityscapes.
- **Why it matters**: Lossy compression often produces smooth, blurry images, so restoring realistic detail without hurting accuracy is a practical concern for transmitting camera and driving data. The text's analysis uses a local Gaussian approximation, which is a simplified model, so its conclusions rest on that assumption; the reported gains are from experiments on two datasets only.
- **Background needed**: - Lossy compression: discarding some image information to save bits, which can blur fine texture.
- Distributed compression: the decoder has side information (a correlated image or text description) that the encoder does not send, so it can reduce the bits needed.
- Perception-distortion trade-off: making an image look realistic often costs some pixel-level accuracy, and vice versa.
- Stochastic refinement: adding random but controlled detail during decoding, usually via a generative or denoising model, to make the output look more natural.
- Gaussian approximation: modeling local image statistics as bell-curve (normal) distributions to make the analysis tractable.
- Stereo and driving datasets: KITTI Stereo and Cityscapes are standard benchmarks with paired or street-scene images. · level: research-level

<details><summary>Original abstract</summary>

Distributed image compression (DIC) reduces transmission cost by exploiting correlated side information (SI) available only at the decoder. Existing perceptual DIC methods exploit SI to improve visual quality, at the cost of increased pixel distortion. However, these methods offer limited insight into how SI affects the perception-distortion (P-D) trade-off. We analyze this P-D behavior under a local Gaussian approximation, using reconstruction scale and source--reconstruction correlation in the DIC setting. Controlled stochastic refinement can restore local variance suppressed by compression, while better utilization of SI can increase source--reconstruction correlation and reduce the associated pixel-level distortion. Guided by the analysis, we propose SPDIC, a perceptual DIC framework based on controlled stochastic reconstruction that performs stochastic latent refinement under decoder-side SI guidance. Textual SI conditions a pretrained denoising network during stochastic refinement, while multiscale visual SI is introduced to enhance source--reconstruction correlation. Experiments on KITTI Stereo and Cityscapes show perceptual gains across multiple bitrates. Ablation studies further support the roles of stochastic refinement and decoder-side SI. The project page is available at https://github.com/Mommqq/SPDIC.

</details>

## High-energy theory and gravity

### [Transcendental Double Field Theory: $\alpha'^{\,3}\,\zeta(3)$](https://arxiv.org/abs/2612.33789)
*Olaf Hohm, Diego Marques, Agustina Pereyra-Grau* · `hep-th` · arXiv:2612.33789v1 · relevance 0.19

- **In one sentence**: The paper reports an AI-generated construction of a generalized-metric formulation of double field theory that includes the universal alpha-prime-cubed string correction carrying the coefficient zeta(3).
- **In plain words**: String theory predicts small correction terms to ordinary gravity at very high energies, and this paper concerns a particular correction of that kind. The authors describe rewriting those corrected equations in a framework called double field theory, which treats space and its dual description on more equal footing. The text says the construction was generated with AI assistance; the summary gives no further detail on how it was checked.
- **Why it matters**: It is a specialist step toward writing string-theory corrections to gravity in a form that respects a hidden symmetry of the theory. The text is only a short abstract, so its significance beyond that framing, and any connection to observations, cannot be judged from it.
- **Background needed**: - String theory: a leading candidate theory in which particles are tiny vibrating strings; it predicts corrections to Einstein's gravity.
- alpha' (alpha-prime): a constant setting the string length scale; corrections scale with its powers, and the cubic term is one of the leading ones.
- zeta(3): a specific mathematical constant (about 1.202), appearing as the coefficient of this correction.
- Double field theory: a reformulation of gravity in which extra "dual" coordinates appear, making a T-duality symmetry of string theory manifest.
- Generalized metric: the object encoding the gravitational field in that framework. · level: research-level

<details><summary>Original abstract</summary>

We report on an AI-generated construction of a generalized metric formulation of double field theory for the universal $\alpha'^{\,3}$ corrections of string theory with transcendental coefficient $\zeta(3)$.

</details>

### [Accelerating Kerr-Newman-NUT Black Holes in the Bertotti-Robinson Universe](https://arxiv.org/abs/2612.35037)
*Kenneth Hong* · `gr-qc` · arXiv:2612.35037v1 · relevance 0.18

- **In one sentence**: The paper presents a new nonaligned type-D Einstein–Maxwell solution describing accelerating Kerr–Newman–NUT black holes embedded in a Bertotti–Robinson electromagnetic background, and analyzes its horizon and rod structure and the equilibrium and extremal limits.
- **In plain words**: The paper writes down an exact solution of Einstein's equations for a black hole that is spinning, electrically charged, possibly has a "NUT" twist parameter, and is accelerating, sitting in a background electromagnetic field. The authors study the black hole's horizon shape and the structure of its axis, and find that the ends of the axis look locally like the Bertotti–Robinson background geometry. They also report conditions under which the black hole stays in electromagnetic balance, and describe what happens for neutral and charged extremal (the lowest-possible-temperature) cases.
- **Why it matters**: Exact solutions like this are used as test cases for general relativity and for how black holes behave in external fields and under acceleration. The text does not say what physical observations or wider applications it may connect to, so its broader significance is unclear from the text alone.
- **Background needed**: - General relativity: Einstein's theory in which gravity is the curvature of spacetime; its equations are solved exactly for idealized black holes.
- Black hole parameters: mass, spin (rotation), electric charge, and the NUT parameter, a gravitational "twist" analogous to a magnetic charge for gravity.
- Accelerating black holes: solutions in which the black hole is pulled by some force, so it is not freely falling; the C-metric family is the standard framework.
- Kerr–Newman black hole: a rotating, charged black hole, the reference case the extremal results are compared with.
- Bertotti–Robinson geometry: an exact spacetime with a uniform background electromagnetic field, which is the "external field" here.
- Type-D and rod structure: classification of the spacetime's curvature, and a way of describing the axis of symmetry as segments ("rods") that encode horizons and singularities.
- Extremal black hole: the limiting case where the horizon is at its smallest possible size for the given charge and spin. · level: research-level

<details><summary>Original abstract</summary>

We present a new form of the nonaligned type-D Einstein--Maxwell solutions of Ovcharenko and Podolsk\'y, describing accelerating Kerr--Newman--NUT black holes in a Bertotti--Robinson electromagnetic background. In the absence of the background field, the metric reduces to the aligned Pleba\'nski--Demia\'nski solution in the $A^+$ form. We examine the horizon and rod structures and show that the axial conformal ends are locally described by the Bertotti--Robinson geometry. In the NUT-free sector, electromagnetic equilibrium requires $Am=Be$, with balanced rotating black holes lying in the subcritical acceleration regime. Neutral extremal horizons exhibit electromagnetic flux expulsion, while balanced charged extremal black holes have the near-horizon geometry and electromagnetic field of extremal Kerr--Newman black holes with effective parameters.

</details>

## Statistical physics

### [Phase transitions in stochastic evolutionary games with heterogeneous players and quenched disorder](https://arxiv.org/abs/2612.34395)
*Wojciech Misiak, Jacek Mi\c{e}kisz* · `cond-mat.stat-mech` · arXiv:2612.34395v1 · relevance 0.17

- **In one sentence**: Stochastic evolutionary games with heterogeneous players on a square lattice with quenched disorder, modeled as variants of the Random-Field Ising Model, where simulations and heuristic arguments support two stationary states and a phase transition in the thermodynamic limit.
- **In plain words**: This paper studies a model of a population of players arranged on a grid, where each player's choices change over time according to random rules, and each player has its own fixed random trait. The authors ran computer simulations that support the idea that the population can settle into one of two stable states, with a sharp change between them as the system gets large. They also report that the time needed to settle grows exponentially with system size, and they give heuristic (non-rigorous) arguments for a phase transition.
- **Why it matters**: Such models link evolutionary game theory with statistical physics, and they show how systems without detailed balance (a symmetry that normally guarantees equilibrium) can still have phase transitions. The text does not indicate specific applications, and the support is from simulations and heuristics rather than proof.
- **Background needed**: - Square lattice: players sit on a grid, each interacting with nearby neighbors.
- Random-Field Ising Model: a magnetic model where each site feels its own random external field, a source of quenched disorder.
- Quenched disorder: random traits fixed in place over time, unlike noise that changes each step.
- Detailed balance: a condition under which a random process settles into equilibrium in a reversible way; these models violate it.
- Stationary state: a long-run pattern that the system keeps returning to.
- Phase transition: an abrupt qualitative change in behavior as system size or a parameter crosses a threshold.
- Thermodynamic limit: the idealized case of an infinitely large system.
- Relaxation time: how long the system takes to approach its stable pattern. · level: research-level

<details><summary>Original abstract</summary>

We introduce stochastic evolutionary games with heterogeneous players on the square lattice with a quenched disorder. They are modifications of the Random-Field Ising Model. The stochastic processes describing the evolution of a population of players in our models do not satisfy the detailed balance conditions. We perform stochastic simulations which support a conjecture about the existence of two stationary states in the thermodynamic limit. In particular, we show that the expected relaxation time grows exponentially with the size of the system. We present heuristic arguments for the existence of a phase transition.

</details>

### [Symplectic Hatano-Nelson quasicrystal: $PT$ symmetry-breaking, localization, and entanglement phase transitions](https://arxiv.org/abs/2612.33131)
*Shenlin Wu, Longwen Zhou* · `quant-ph` · arXiv:2612.33131v1 · relevance 0.17

- **In one sentence**: A theoretical study of a quasiperiodic (ordered-but-aperiodic disorder) non-Hermitian symplectic Hatano-Nelson chain, mapping its PT-symmetry breaking, Anderson localization, complex spectra, and entanglement-entropy scaling transitions under periodic and open boundaries.
- **In plain words**: This paper studies a model of a one-dimensional chain of particles that hop more easily in one direction than the other, with spin-orbit coupling and a quasi-random (aperiodic but deterministic) pattern of site energies. The authors analytically locate the phase boundaries and examine the energy spectra, the shapes of the wavefunctions, and how quantum entanglement grows with system size. They report transitions between states that spread out and states that stay localized, along with changes in entanglement scaling from volume-law to log-law or area-law.
- **Why it matters**: The text claims a unified analytic picture of several competing mechanisms (nonreciprocity, disorder, and spin-orbit coupling) in one model, which may matter for non-Hermitian physics and for how entanglement behaves near transitions. The text does not show experimental realization or applications, so its wider significance is uncertain.
- **Background needed**: - Hermitian vs non-Hermitian: ordinary quantum systems have real energies; non-Hermitian models allow gain/loss or one-way hopping, which can produce complex energies.
- Hatano-Nelson model: a chain where particles hop preferentially in one direction; it is a standard example of non-Hermitian behavior.
- Skin effect: in non-Hermitian systems, states can pile up at one edge of an open chain.
- Symplectic / spin-orbit coupling: a spin-related coupling that changes the symmetry class of the system.
- PT symmetry: a combined parity (mirror) and time-reversal symmetry; "breaking" it means the energies stop being real.
- Anderson localization: disorder can trap wavefunctions in finite regions so they do not spread.
- Quasiperiodic disorder: a deterministic pattern that is aperiodic, unlike random disorder.
- Entanglement entropy: a measure of quantum correlations between parts of a system; its scaling (volume, area, or log of size) distinguishes phases.
- Periodic vs open boundary conditions: whether the chain is closed into a loop or has two ends. · level: research-level

<details><summary>Original abstract</summary>

The Hatano-Nelson (HN) model and its symplectic extension serve as paradigms for exploring point-gap topology, non-Hermitian skin effects, and entanglement phase transitions. In this work, we introduce a quasiperiodic symplectic HN model and reveal its rich phases and transitions that originate from the interplay among nonreciprocity, disorder, and spin-orbit coupling. We identify all phase boundaries analytically and elucidate the physical properties of the system by examining its spectrum, state profiles, and entanglement entropy from a unified perspective. Under periodic boundary conditions, the system exhibits parity and time-reversal ($PT$) symmetry-breaking under weak disorder and undergoes Anderson localization at different disorder strengths in the $PT$-invariant and $PT$-broken regions. These transitions are accompanied by entanglement phase transitions from volume-law and log-law to area-law scalings. Meanwhile, complex spectra emerge when the nonreciprocity exceeds a threshold, regardless of whether the underlying phase is extended or localized. Under open boundary conditions, we identify an area-law-to-area-law entanglement transition due to the interplay between skin- and Anderson-dominated localization. Further studies of the entanglement entropy along phase boundaries reveal sub-volume scaling laws jointly determined by critical-state profiles and boundary conditions. Our work thus establishes the symplectic HN quasicrystal as a unique platform for exploring $PT$, localization, and entanglement transitions with competing mechanisms, thus enriching the physics of non-Hermitian disordered systems.

</details>

## Condensed matter

### [A TWA solver of open quantum many-body dynamics beyond Lindblad paradigm](https://arxiv.org/abs/2612.33840)
*Juan E. Ardila-Garc\'ia, Hossein Hosseinabadi, Michael F. O'Keeffe et al.* · `quant-ph` · arXiv:2612.33840v1 · relevance 0.22

- **In one sentence**: The paper extends the truncated Wigner approximation, a phase-space sampling method, to open many-body quantum systems coupled to non-Markovian (memory-carrying) environments, using a generalized Langevin equation with memory integrals and correlated noise.
- **In plain words**: Quantum systems that exchange energy with their surroundings are often modeled as if the surroundings forget instantly, which is the standard Lindblad assumption. This paper presents a computational method that instead accounts for environments that remember their past, and simulates many interacting particles or modes with it. The authors test it on several cases and report agreement with exact solutions where those exist, in regimes where the standard approach fails.
- **Why it matters**: Many experimental platforms, such as trapped ions, cavity and waveguide quantum electrodynamics setups, and reservoir engineering, may not fit the no-memory assumption, so a scalable method for these cases could be useful. The text reports benchmarks against exact solutions, but its wider significance for those platforms is not established from the abstract alone.
- **Background needed**: - Open quantum system: a quantum system interacting with an environment that causes loss, noise, or decoherence.
- Lindblad master equation: the standard simplified model that assumes the environment has no memory (Markovian).
- Non-Markovian: the environment retains memory of past states, so its effect depends on history.
- Truncated Wigner approximation: a method that represents quantum states by classical-like random trajectories in phase space, then averages over them.
- Generalized Langevin equation: a classical-style equation of motion with memory terms and random noise.
- Criticality: the regime near a phase transition where fluctuations become large and slow.
- Monte Carlo sampling and GPU parallelization: running many independent random trajectories at once on graphics processors. · level: research-level

<details><summary>Original abstract</summary>

The Lindblad master equation has been a cornerstone of open quantum dynamics for decades. Yet, recent advances have revealed a growing number of platforms where its underlying assumptions break down. In this work, we extend the truncated Wigner approximation to systems coupled to non-Markovian environments, based on a generalized Langevin equation with memory integrals and correlated noise. The computational cost grows only polynomially with the number of system degrees of freedom, while the independent evolution of trajectories enables efficient parallelization on GPUs, providing a scalable approach to non-Markovian open quantum many-body dynamics. We apply the method to a number of case studies, ranging from open systems close to criticality and/or driven by time-dependent fields, to the combined effect of Markovian and non-Markovian dissipation in strongly coupled light-matter systems. We benchmark its predictions against exact solutions when available, finding agreement over a wide range of parameters where the conventional Lindblad description breaks down. Our method thus offers a versatile, scalable route to open quantum many-body dynamics beyond the Lindblad framework, with potential applications to trapped ions, multimode cavity QED, waveguide QED, and reservoir engineering beyond the Markovian limit.

</details>

### [Giant anomalous Hall effect and topological Hall effect above room-temperature in the quasi-kagome Weyl ferromagnet Fe$_2$Ge](https://arxiv.org/abs/2612.32012)
*Peixin Ma, Liangliang Huang, Yong Zhang et al.* · `cond-mat.str-el` · arXiv:2612.32012v1 · relevance 0.15

- **In one sentence**: Transport and first-principles study of Fe2Ge, a quasi-kagome-lattice Weyl ferromagnet, reporting giant anomalous Hall conductivity and a topological Hall effect persisting above room temperature.
- **In plain words**: This paper studies a metal crystal made of iron and germanium whose iron atoms sit in a pattern resembling a kagome (woven, corner-sharing triangle) lattice. The authors measured how electric current bends sideways in a magnetic field, a effect called the Hall effect, and found two magnetic-related signals that stay strong up to and above room temperature. They attribute the main signal to quantum-geometric effects in the electronic structure and the second to a twisted, non-flat arrangement of magnetic spins.
- **Why it matters**: Materials that keep such magnetic-electronic effects at room temperature are of interest for possible spintronic devices, which use electron spin rather than just charge. The text reports the measured values, but it does not show any device, and the connection to applications is stated only as a hope.
- **Background needed**: - Hall effect: a sideways voltage or current deflection when charges move through a conductor in a magnetic field; in magnets, an "anomalous" part appears even without an applied field.
- Anomalous Hall conductivity: a measure of the strength of this sideways effect, here reported as 501.56 per ohm-cm at 320 K.
- Topological Hall effect: an extra Hall signal from a swirling, non-coplanar spin pattern in real space, which acts like a magnetic knot or texture.
- Berry curvature: a geometric property of electron wavefunctions in momentum space that can produce Hall-like signals.
- Kagome lattice: a 2D pattern of corner-sharing triangles, often linked to unusual electronic behavior; here it is only "quasi" (approximate).
- Weyl ferromagnet / nodal lines: magnets whose electronic bands cross at special points or lines, which can concentrate Berry curvature.
- Scalar spin chirality: a measure of how three neighboring spins are arranged in a handed, twisted way. · level: research-level

<details><summary>Original abstract</summary>

Recently, magnets with kagome lattice have garnered significant attention due to intriguing magnetic and electronic properties, and potential device applications. Here, we report crystal growth and transport properties of Fe$_2$Ge crystals, in which Fe atoms form a quasi-kagome lattice within the $ab$-plane. Remarkably, Fe$_2$Ge simultaneously exhibits giant anomalous Hall effect (AHE) and topological Hall effect (THE) over a wide temperature range up to above room temperature. The anomalous Hall conductivity reaches 501.56 $\Omega^{-1}\cdot cm^{-1}$ at 320 K, which exceeds that of most kagome magnetic materials above room-temperature. Additionally, the topological Hall resistivity in Fe$_2 $Ge gradually increases with rising temperature, reaching 0.34 $\mu\Omega$ cm ($-$0.7 T) at 320 K. Scaling analyses combined with first-principles calculations reveal that the giant AHE is predominantly contributed by the intrinsic Berry curvature associated with nodal-line features in momentum space within canted ferromagnetic state. Anisotropic magneto-transport, magnetic measurements and structural analysis suggest that the THE arises from the field-induced noncoplanar spin texture with nonzero scalar spin chirality in real space. These findings highlight a promising platform for elucidating the synergistic effects of Berry phases in both momentum and real spaces, and further provide clue to develop novel material candidates for topological spintronic devices working at room temperatures.

</details>

## Particle physics

### [Freeze-in Dark Matter as Late-Time Heat Engine for Neutron Stars](https://arxiv.org/abs/2612.34064)
*Maxim Pospelov, Samya Roychowdhury* · `hep-ph` · arXiv:2612.34064v1 · relevance 0.18

- **In one sentence**: Proposes that freeze-in dark matter (~1-100 MeV) produced in the supernova that formed a neutron star can be detected through late-time annihilation heating the star, and uses the cooling limit on PSR J2144-3933 to constrain dark photon parameter space.
- **In plain words**: Neutron stars are the super-dense remnants left when massive stars explode. This paper asks whether a very faint, hidden kind of dark matter, made in the same supernova blast, could be sitting inside a neutron star and slowly warming it up as the particles annihilate. The authors use the measured temperature limit of one particular old neutron star, PSR J2144-3933, to rule out regions of the possible dark matter and dark photon settings that other experiments have not covered.
- **Why it matters**: It offers a new astrophysical way to test dark matter that interacts extremely weakly and is hard to detect in labs or detectors, and the constraints are claimed to go beyond other probes. The text does not show how robust the heating model is against astrophysical uncertainties, so the strength of the result should be checked against the full paper.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies; here a hypothetical light particle (about 1-100 MeV, where a proton's mass is roughly 940 MeV).
- Freeze-in: a way of producing dark matter slowly from ordinary particles, giving very tiny interaction strengths (the coupling here is about 10^-26).
- Dark photon: a hypothetical force carrier, like a heavier cousin of light, that links dark matter to ordinary matter; its mass matters for how production works.
- Plasma frequency: a characteristic frequency of electrons in hot dense matter (about 20 MeV in this context); production is boosted when the dark photon mass is near it.
- Neutron star cooling: neutron stars cool over time, and their surface temperature is measured; extra energy from dark matter annihilation would make them warmer than expected.
- Core-collapse supernova: the explosion of a massive star that forms a neutron star.
- Other probes mentioned: direct and indirect detection experiments, beam dump experiments, and limits from energy loss in supernovae. · level: research-level

<details><summary>Original abstract</summary>

Present-day neutron stars (NS) can contain an abundant but extremely weakly-coupled population of $\sim {\cal O}(1-100)\,{\rm MeV}$ dark matter (DM) particles $\chi$ produced in the same core-collapse supernova event that gave birth to a NS. Building on our previous work, we analyze the case of freeze-in dark matter connected to the Standard Model via a massive dark photon. The effective coupling constant that regulates dark matter abundance is very small, e.g. $\alpha_{\rm FI} \sim \mathcal{O}(10^{-26})$, but even that range can be probed by the late-time annihilation of DM and resulting energy injection that raises the observable NS temperature. The production of DM is enhanced when $m_{V}$ is close to the plasma frequency ($\sim 20$ MeV), in which case the $\mathcal{O}(10^{-3})$ number of $\chi$ particles per baryon can be produced. Using the observational limit on PSR J2144-3933, we derive new constraint on dark photon and dark matter parameter space beyond the reach of other probes, including direct and indirect detection, laboratory beam dumps and supernovae energy loss to DM.

</details>

### [Discovery of a compact 12,000 solar mass perturber in a quasar lens](https://arxiv.org/abs/2612.31505)
*GRAVITY+ collaboration (Observatoire de Paris), : (Observatoire de Paris), K. Abd El Dayem (Observatoire de Paris) et al.* · `astro-ph.GA` · arXiv:2612.31505v1 · relevance 0.16

- **In one sentence**: Using spatially resolved GRAVITY+ interferometry, the authors report a compact ~12,000 solar-mass perturber near one image of the gravitationally lensed quasar PTJ1330-0905, and argue it is more likely a collapsed dark matter halo than an intermediate-mass black hole.
- **In plain words**: Light from a distant quasar is bent by a galaxy in front of it, creating several copies of the same image. Here the team found a hidden object of about 12,000 Suns' worth of mass that distorts one of these copies, splitting it into four smaller sub-images. They argue the object is small and dense, and that it is more plausibly a dense clump of dark matter than a black hole.
- **Why it matters**: Finding a tiny, dense dark object would test whether dark matter clumps as predicted by standard cold dark matter, or whether it behaves differently, such as in self-interacting dark matter models where clumps collapse. The text itself frames the result as conflicting with canonical cold dark matter; how strongly it constrains models depends on follow-up work the text does not describe.
- **Background needed**: - Gravitational lensing: a massive object bends light from a background source, so one object can appear as several images.
- Quasar: a very bright active galactic nucleus powered by a supermassive black hole; its broad line region is the gas cloud around that black hole.
- Flux anomaly: a brightness mismatch between lensed images that cannot be explained by the main lensing galaxy alone, hinting at extra hidden mass.
- Dark matter halo: a invisible mass cloud surrounding galaxies, inferred from gravity.
- Cold dark matter (CDM): the standard model in which dark matter particles move slowly and form many small halos.
- Self-interacting dark matter: a variant where dark matter particles scatter off each other; in some versions small halos collapse to dense cores.
- Interferometry (GRAVITY+): combining light from several telescopes to resolve fine detail, here on the quasar's central region.
- Solar mass: one unit of mass equal to the Sun. · level: research-level

<details><summary>Original abstract</summary>

The universe is expected to be filled with dark objects that interact with their surroundings primarily through gravity. This includes dark matter halos that host all massive galaxies in the universe, and free-floating intermediate mass black holes. Observations of flux anomalies of gravitationally-lensed quasars hint towards a population of low-mass dark matter halos of order million solar masses, with characteristics that challenge the cold dark matter (CDM) paradigm of the standard model of cosmology. Here, we report the discovery of a perturber of $\sim$12,000 solar masses towards image A of the quasar lens PTJ1330-0905 via spatially-resolved interferometric observations with the GRAVITY+ instrument. Data modelling shows that the perturber splits image A of the quasar's broad line region into four subimages. The perturber is required to be compact and its mass distribution is consistent with a point mass or a truncated steep cusp. Based on abundances, a collapsed dark matter halo is favoured over an intermediate mass black hole as the origin of the perturber. Such low-mass compact halos are expected in models of self-interacting dark matter, where a velocity-dependent cross section leads to gravothermal collapse. The observations are incompatible with halos formed of canonical CDM.

</details>

## Nuclear physics

### [Conference highlights: jets](https://arxiv.org/abs/2612.31540)
*Adam Takacs* · `hep-ph` · arXiv:2612.31540v1 · relevance 0.12

- **In one sentence**: A conference review of jet-physics highlights from Hard Probes 2026, covering vacuum baselines, theory of jet quenching, first oxygen-collision jet results, a modified energy-energy correlator in proton-lead collisions, and medium-response evidence in the quark-gluon plasma.
- **In plain words**: This is a summary of talks on "jets," sprays of particles produced when fast quarks and gluons fly apart after high-energy collisions, presented at a nuclear physics conference in 2026. It covers reference measurements from simpler collisions, how jets lose energy when they pass through the hot soup of quarks and gluons formed in heavy-ion collisions, and new results from oxygen and proton-lead collisions. The text is an outline of these highlights and does not give the detailed numbers behind them.
- **Why it matters**: Jet measurements are one of the main ways physicists probe the quark-gluon plasma, a state of matter thought to have existed in the early universe. The text only lists the topics, so it is unclear how large any single result is; readers should consult the original talks or proceedings for the actual findings.
- **Background needed**: - Quark-gluon plasma: an extremely hot, dense state of matter made of unbound quarks and gluons, created in heavy-ion collisions.
- Jets: narrow showers of particles from a single high-energy quark or gluon.
- Jet quenching: jets losing energy as they travel through the plasma, making them less energetic on exit.
- Baselines: measurements in electron-positron and proton-proton collisions, used as reference points without the plasma.
- Energy-energy correlator: a statistic describing how energy is distributed in angle across pairs of particles in a jet.
- Medium response: how the plasma itself reacts to a passing jet.
- Conference proceedings summaries are overviews; they usually omit detailed methods and uncertainties. · level: research-level

<details><summary>Original abstract</summary>

I summarize selected highlights on jets presented at Hard Probes 2026 in Nashville, including precision baselines from electron-positron and proton-proton collisions, progress in the theoretical description of jet quenching and comparison to new measurements, the first jet quenching results from Oxygen collisions at RHIC and the LHC, a modification of the energy-energy correlator in proton-lead collisions, and new evidence for the response of the quark-gluon plasma to jets. Finally, I give an outlook on how to systematize medium response calculations.

</details>

### [Relativistic Navier-Stokes description of heavy-ion collisions](https://arxiv.org/abs/2612.35303)
*Yago Bea* · `nucl-th` · arXiv:2612.35303v1 · relevance 0.11

- **In one sentence**: The paper compares a newer causal relativistic Navier-Stokes (BDNK) hydrodynamic framework with the widely used second-order DNMR theory for Pb-Pb and Xe-Xe quark-gluon plasma simulations, using a new 2+1D code (NASIC).
- **In plain words**: Heavy nuclei smashed together at near light speed briefly form a hot fluid of quarks and gluons, the quark-gluon plasma. This paper models that fluid with two competing sets of flow equations and checks them against measured particle spectra and flow patterns from the ALICE experiment. Both sets matched the data about equally well, but the older set produced regions where the simulated fluid signal travels faster than light, which is unphysical.
- **Why it matters**: Hydrodynamic models are the main tool for turning collider measurements into information about this fluid, so whether the standard model is causal matters for how far its results can be trusted. The text reports that the newer framework is less sensitive to its tuning parameters, but it does not show that this settles which theory is correct.
- **Background needed**: - Quark-gluon plasma: an extremely hot state of matter made of freed quarks and gluons, produced in heavy-ion collisions at CERN's LHC.
- Relativistic hydrodynamics: equations treating the plasma as a fluid, with corrections for viscosity (internal friction) and heat flow.
- Causality: the requirement that no signal travels faster than light; violations signal an inconsistent theory.
- Second-order DNMR theory: the widely used standard framework; it includes a relaxation time (tau_pi) that sets how quickly the fluid's stresses settle.
- BDNK theory: a newer formulation designed to be causal and well-posed (mathematically stable) with extra "frame" coefficients as regulators.
- Event-by-event TRENTo initial conditions: randomized starting states of each collision, used to model fluctuations.
- Spectra and elliptic flow: measured particle momentum distributions and the anisotropic pattern of emitted particles, used as benchmarks.
- Effective field theory regime: the range where the approximation remains valid, which here constrains how small tau_pi can be. · level: research-level

<details><summary>Original abstract</summary>

We use the causal and well-posed relativistic Navier-Stokes theory of Bemfica, Disconzi, Noronha and Kovtun (BDNK) to describe the quark-gluon plasma produced in Pb-Pb collisions at $\sqrt{s_{\rm NN}}=2.76$ TeV. We introduce NASIC, a new code that solves the BDNK equations in 2+1 dimensions, as well as the second-order theory of Denicol, Niemi, Moln\'ar and Rischke (DNMR) that underlies most current simulations. Using event-by-event fluctuating TRENTo initial conditions, with identical equation of state and transport coefficients, both theories describe the spectra and elliptic flow of identified hadrons measured by ALICE, with largely compatible results. The DNMR evolutions, however, violate causality in sizable regions of the fireball. We then analyze the sensitivity to the regulators: doubling the frame coefficients in BDNK theory changes the spectra by less than $1\%$ in off-central collisions, whereas doubling $\tau_\pi$ in DNMR theory changes them by about $6\%$. Reducing $\tau_\pi$ brings the DNMR observables closer to the BDNK ones, but introduces larger causality violations, revealing a tension between being in the effective-field-theory regime and preserving causality. In the smaller Xe-Xe system these effects are accentuated. Relativistic Navier-Stokes theory thus emerges as a viable and robust framework for heavy-ion phenomenology.

</details>

## Quantum information and computing

### [No-go theorems for optimal quantum error correction with unknown noise](https://arxiv.org/abs/2612.34378)
*Caisheng Cheng, Chenxu Li* · `quant-ph` · arXiv:2612.34378v1 · relevance 0.25

- **In one sentence**: The paper proves that, for a fixed code, deterministic protocols with a bounded number of queries cannot reach optimal entanglement fidelity for every unknown noise channel, and quantifies the query cost of allowing a small additive fidelity loss.
- **In plain words**: The paper asks how well quantum information can be protected when the receiver does not know what kind of noise corrupted it. It shows that a fixed protection scheme cannot reach the best possible fidelity for every unknown noise without a limit on how many test queries are used. If a small fidelity loss is allowed, the task becomes possible with finitely many queries, but the cost grows exponentially with the number of physical qubits.</plain>
<parameter name="why">The results are negative limits (no-go theorems), which matter for designing fault-tolerant quantum computers that must cope with unknown noise. The authors suggest that good error correction needs either information about the noise or prior assumptions about its structure; the text does not show how directly this applies to real hardware.</plain>
<parameter name="background">- Quantum error correction: encoding logical qubits into more physical qubits so errors can be undone.
- Quantum channel: a mathematical model of noise acting on a quantum state.
- Entanglement fidelity: a measure of how well a quantum state is preserved, from 0 to 1.
- Queries: probing the noise channel to learn about it; each query uses the channel once.
- Deterministic protocol: a procedure with no randomness in its choices.
- Additive loss delta: a small, allowed drop in fidelity.
- Big-O/Theta notation: the asymptotic growth rate of the query count, here about 4^n/delta^2 for n physical qubits.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Quantum error correction can protect quantum information without identifying the error that occurred. For a fixed code, we show that no deterministic quantum protocol using a bounded number of queries can attain the optimal entanglement fidelity for every unknown noise channel. Allowing a small additive loss $\delta>0$ in fidelity makes the task possible with finitely many queries, at a cost exponential in the number of physical qubits. For any known encoding of $k\geq1$ logical qubits into $n>k$ physical qubits, the optimal number of additional queries is $\Theta(4^n/\delta^2)$. The same scaling holds for the worst-case entanglement fidelity. We believe our no-go results indicate that high-performance quantum error correction requires the receiver to acquire information about the noise or to rely on prior constraints on its structure.

</details>

### [Improved Quantum Triangle Finding via Graph Collision](https://arxiv.org/abs/2612.35061)
*Arjan Cornelissen, Amin Shiraz Gilani, Subhasree Patro et al.* · `quant-ph` · arXiv:2612.35061v1 · relevance 0.16

- **In one sentence**: The paper gives a quantum query algorithm for triangle finding in n-vertex graphs with exponent 5/4 minus a constant, improving on the previous 5/4 bound, by combining recent graph collision techniques with the combinatorial structure of triangle finding and introducing two graph-collision variants.
- **In plain words**: The paper studies how fast a quantum computer can find a triangle (three points that are all linked to each other) in a network, when it can only ask whether a given pair of points is connected. The authors give a method that needs roughly n^(5/4 − δ) such questions for some small positive δ, which is slightly fewer than the best previous known approach for this problem.
- **Why it matters**: Triangle finding is a standard test case for quantum query algorithms, so a better exponent is a technical advance in that line of work. The text does not claim wider practical consequences, and the size of the gain is only a small constant improvement in the exponent.
- **Background needed**: - Graph: a set of vertices (points) with edges (links) between some pairs; a triangle is three vertices all linked to each other.
- Query complexity: the cost of an algorithm measured by how many questions it asks an oracle (here, whether two vertices are adjacent), not by total running time.
- Quantum walk: a quantum analogue of a random walk over a graph, used to design faster search algorithms.
- Exponent: the power of n in the query count; smaller means faster as graphs grow. The previous best was 5/4.
- Graph collision: a quantum search task of finding a match between two sets, which the paper builds on. · level: research-level

<details><summary>Original abstract</summary>

Triangle finding has played a central role in the development of quantum query algorithms, particularly those based on quantum walks and learning graphs. For an n-vertex graph given by an adjacency matrix oracle, the best previous quantum query exponent was 5/4, first achieved by Le Gall (FOCS 2014) and subsequently by Carette, Lauri\`ere, and Magniez (STACS 2017). We give a quantum algorithm that finds a triangle or determines that none exists using $\widetilde{O}(n^{5/4-\delta})$ queries for some constant $\delta > 0$. We obtain this improvement by combining recent advances in graph collision with the combinatorial structure of triangle finding. In particular, we introduce two natural variants of graph collision and give efficient quantum algorithms for both.

</details>

## Optics and atomic physics

### [Spectroscopy of an inner-shell clock transition in ytterbium-171 with 27 Hz accuracy](https://arxiv.org/abs/2612.34000)
*Akio Kawasaki, Shintaro Nagase, Takumi Kobayashi et al.* · `physics.atom-ph` · arXiv:2612.34000v1 · relevance 0.13

- **In one sentence**: Laser spectroscopy of an inner-shell 4f-to-5d clock transition in trapped 171Yb atoms at 431 nm, giving a magic-frequency measurement and an absolute frequency referenced to a strontium-87 optical lattice clock.
- **In plain words**: Atomic clocks keep time by locking a laser to a very sharp frequency that an atom absorbs. This paper measures such a frequency in ytterbium atoms, using a light beam of about 431 nm that excites an electron buried in an inner shell. The authors report the frequency to a precision of roughly 27 hertz, compared against a strontium clock.
- **Why it matters**: Very precise atomic frequencies can be used to test whether fundamental constants, such as the fine structure constant, change over time, and the text says the improved accuracy is aimed at such searches. The text does not go further than that, so the wider significance is not established here.
- **Background needed**: - Optical atomic clock: a laser locked to a narrow atomic transition; frequency here is around 695 THz.
- Optical lattice: a standing wave of laser light that traps atoms in a grid so they can be probed without much motion.
- Magic frequency: a trap-light wavelength at which the trap does not shift the clock transition, reducing a common error.
- Hyperfine level (F=3/2): a sub-level set by the coupling of the nucleus spin to the electron spin.
- Inner-shell transition: the excited electron sits in an f orbital deep in the atom rather than the outer shell.
- Stat/syst uncertainty: random measurement error versus systematic (repeatable, biased) error.
- Fine structure constant: a dimensionless number describing the strength of electromagnetic interaction. · level: research-level

<details><summary>Original abstract</summary>

Precision spectroscopy is applied to various fundamental physics searches. One of the transitions useful for such applications is the $4f^{14}6s^{2}~^1S_0- 4f^{13}5d6s^{2}(J=2)$ transition at 431 nm in neutral ytterbium (Yb), where an inner-shell electron in an $f$ orbital is excited. Precision spectroscopy of the $4f^{14}6s^{2}~^1S_0- 4f^{13}5d6s^{2}(J=2)$ transition in $^{171}$Yb atoms trapped in a one-dimensional optical lattice is performed. A magic frequency for this transition to the $m_F=\pm1/2$ states in the $F=3/2$ hyperfine level is measured to be 375 968.53(60) GHz. The absolute frequency for the $F=3/2$ hyperfine level is determined to be $695~171~054~857~056.9\pm 7.2({\rm stat}) \pm 25.6({\rm syst})$ Hz by measuring its frequency ratio to a strontium-87 optical lattice clock. Even more accurate spectroscopy allows a search for variation of the fine structure constant and some other fundamental physics searches.

</details>

### [Two-Photon Rovibrational Absorption Spectroscopy in Water Vapor](https://arxiv.org/abs/2612.31551)
*Arth\'emise Altman, Frank M. J. Cozijn, Alexandr S. Bogomolov et al.* · `physics.atom-ph` · arXiv:2612.31551v1 · relevance 0.12

- **In one sentence**: Doppler-free, intracavity NICE-OHMS measurements of two-photon rovibrational absorption lines of H2(16)O near 1.39 µm, with few-kHz accuracy, compared against single-photon Lamb-dip data and calculations of intermediate-state detuning effects, and used to update water-vapor transition networks at 13,800-14,800 cm⁻¹.</one_liner>
<parameter name="plain">This work studies how water vapor absorbs light when two photons are absorbed together rather than one at a time. The researchers used a very sensitive laser-based method inside an optical cavity to measure these absorption lines with high precision. They found that the results match calculations well when the intermediate energy state is far from resonance, but absorption is noticeably stronger when that intermediate state sits within the Doppler-broadened band of a single-photon transition.
- **Why it matters**: Water vapor's spectral lines are used as reference data in fields such as atmospheric and climate science and precision spectroscopy, so more accurate line positions and strengths matter for those databases. The text reports that the new data correct and refine existing transition networks, but it does not show the practical impact on any specific application.
- **Background needed**: - Water vapor (H2O) absorbs infrared light at specific frequencies, producing a fingerprint of lines called a spectrum.
- Rovibrational transitions: changes in a molecule's vibration and rotation energy, which set where lines appear.
- Two-photon absorption: a molecule absorbs two photons together, and the combined energy matches a transition; this is weaker than single-photon absorption and usually hard to see.
- Intermediate state: a temporary energy level passed through during two-photon absorption; its distance (detuning) from a real one-photon resonance strongly affects the strength.
- Doppler broadening: gas molecules moving at different speeds shift the light frequency they see, blurring lines; Doppler-free methods remove this blur.
- NICE-OHMS and Lamb dips: sensitive laser techniques using an optical cavity and modulation; Lamb dips are narrow features from single-photon measurements used for comparison.
- Spectroscopic network: a set of linked, highly accurate transition energies that check each other. · level: research-level

<details><summary>Original abstract</summary>

Using the wavelength-modulated NICE-OHMS detection technique, Doppler-free measurements of intracavity two-photon absorption resonances of H$_2{}^{16}$O, resulting in a few kHz accuracy, are reported in the wavelength range near 1.39 $\mu$m. Pressure- and power-induced line broadening and shifts are investigated and compared to results from single-photon Lamb dip measurements. Two-photon line strengths are quantitatively assessed and compared to predictive calculations, where the detuning of a near-resonant intermediate quantum state is the decisive parameter. Good agreement is found for the non-resonant intermediates. Strong additional signal enhancement is observed in cases where the intermediate-state detuning lies within the Doppler profile of the corresponding one-photon transition. Precision measurements of parity-conserving two-photon transitions contribute to refining the ultrahigh-accuracy spectroscopic network of H$_2{}^{16}$O. The small set of newly determined, highly accurate data serves to update and correct transitions in the wavenumber range of 13 800-14 800 cm$^{-1}$, forming part of prevailing spectroscopic networks of H$_2{}^{16}$O.

</details>

## Fluids and plasma

### [Effectively one-dimensional streamers in nitrogen and air](https://arxiv.org/abs/2612.34224)
*Patrick P. Potts, Eduardo Cuervo Reyes, Edgar A. Engel* · `physics.plasm-ph` · arXiv:2612.34224v1 · relevance 0.15

- **In one sentence**: The paper studies planar and spherically symmetric one-dimensional reductions of the 3D fluid model of positive streamers in nitrogen and air, arguing spherical streamers capture key air-streamer features while remaining exact solutions of the 3D problem.
- **In plain words**: Streamers are thin, branching sparks of electric discharge that form when a strong electric field is applied to a gas. This paper looks at a simplified version of these discharges in which the shape depends on only one distance, making them far easier to analyze. The authors report that spherical streamers, under a constant voltage, keep a strong electric field ahead of the advancing front, which helps them keep moving into regions where the field is otherwise too weak.
- **Why it matters**: Streamers are the first stage of lightning and many industrial plasma processes, and a one-dimensional model that still captures their essential behavior could make them much easier to study. The text does not say how widely this idea will be adopted, so its practical reach is uncertain.
- **Background needed**: - Streamer: a fast-moving, thin ionized channel in a gas, produced when the electric field is strong enough to ionize the gas locally.
- Positive vs. negative streamers: positive streamers, in air, can advance into regions where the field is weaker than the gas's intrinsic breakdown strength.
- Fluid model: describes the charged particles as a continuous fluid governed by equations for density, drift in the field, and diffusion.
- Photoionization: ionization caused by ultraviolet light emitted from the discharge itself; it is neglected in nitrogen but important in air.
- Diffusion: the spreading of charged particles; it is reduced in air compared with nitrogen, per the abstract.
- Dimensional reduction: simplifying a 3D problem to a 1D one by assuming symmetry (planar or spherical). · level: research-level

<details><summary>Original abstract</summary>

We investigate effectively one-dimensional streamers by analyzing planar and spherically symmetric reductions of the three-dimensional fluid dynamics problem. For spherical streamers, a constant voltage results in an enhanced field ahead of the charge front, a crucial feature of positive streamers in air that allows them to propagate into regions where the electric field is below the intrinsic dielectric withstand. We consider streamers in nitrogen, where photoionization can be neglected, as well as in air, where diffusion is reduced. While positive streamers propagate in nitrogen due to diffusion, both photoionization as well as field enhancement is required for propagation in air. Our results illustrate that spherical streamers provide a one-dimensional model system that captures the relevant features of positive streamers in air while remaining a solution to the three-dimensional fluid dynamics problem.

</details>

### [Deterministic Description of Shot-to-Shot Fluctuations and Drifts in a 1 Hz Laser-Driven Multi-Species Ion Source](https://arxiv.org/abs/2612.34495)
*Michael Bachhammer (Faculty of Physics, Ludwig-Maximilians-Universit\"at M\"unchen), Xiang Chen (Faculty of Physics et al.* · `physics.plasm-ph` · arXiv:2612.34495v1 · relevance 0.13

- **In one sentence**: Over 1300 consecutive 1 Hz shots from a liquid leaf target driven by petawatt-class lasers, the authors link shot-to-shot ion signal variation to five non-invasively recorded observables and fit a linear regression that predicts the ion signal on held-out shots (R^2 = 0.59).
- **In plain words**: Powerful laser pulses hitting a very thin liquid sheet can blast out short bursts of charged particles (protons, carbon and oxygen ions). Each burst varies from one laser shot to the next, and the cause has been hard to pin down. Here the team ran the system for 1300 shots in a row and found that most of the variation tracks five measurable settings, such as laser pulse energy and small focus errors, and a slow drift in the beam's pointing.
- **Why it matters**: Shot-to-shot variation is a main obstacle to using laser-driven ion sources in practice, so a simple predictive model built from recorded data is a useful step toward more stable operation. The model explains only part of the variation (R^2 = 0.59), and its use for closed-loop stabilisation is proposed rather than demonstrated in the text.
- **Background needed**: - Laser-plasma ion acceleration: an intense laser hits a thin target and pulls out ions over micrometre distances, giving very short bunches.
- Shot-to-shot fluctuation: the output differs each time the laser fires, even when settings are nominally the same.
- Petawatt: a laser power of about a quadrillion watts, delivered in a very short pulse.
- MeV/u: energy per nucleon (per unit of mass), a way to compare ions of different masses.
- Second harmonic: light at double the laser frequency; its reflected centroid (average position) is used here as a pointing indicator.
- Multiple linear regression: fitting a weighted sum of several measured inputs to predict an output; R^2 is the fraction of variation explained (1 is perfect).
- Virtual diagnostic: a model that estimates a quantity from other measurements instead of measuring it directly. · level: research-level

<details><summary>Original abstract</summary>

Laser-driven ion acceleration in a plasma delivers ultrashort, multi-species ion bunches that are accelerated over micrometre scales. However, these bunches exhibit pronounced shot-to-shot fluctuations, which pose a major limitation for practical applications. The origin of these fluctuations remains unclear, largely owing to the limited shot numbers and the highly nonlinear nature of laser-plasma interactions. Here, we report on the continuous operation and production of multi-species ion bunches from a liquid leaf target for 1300 consecutive shots at 1 Hz driven by Petawatt-class laser pulses. Protons with energies exceeding 43.9 MeV are detected in parallel with fully ionised carbon and oxygen ions at 12.2 MeV/u and 11.3 MeV/u, respectively. The combination of high statistics and operational stability of the ion source enables identification and quantification of correlations between experimental observables and the shot-resolved spectral ion signal. This reveals that the majority of the signal variation can be explained by only five observables. Shot-to-shot fluctuations follow laser pulse energy, defocus and vertical astigmatism, whereas slow drifts are tracked by the centroid of the specularly reflected second harmonic, consistent with an angular drift of the ion emission. After calibration on 450 shots, a multiple linear regression model based on these observables is able to predict the measured ion signal for the remaining 850 shots with R^2 = 0.59. Since all inputs are recorded non-invasively on every shot, the model serves as a virtual diagnostic of the locally sampled ion spectrum and sheds light on a potential route towards a more reproducible laser-plasma interaction through closed-loop stabilisation.

</details>

## Biological physics

### [The Conveyor Belt Effect: Lipid Transfer between the Leaflets of Protocells through the Nucleation of Nanopores](https://arxiv.org/abs/2612.31966)
*Sahraoui Chaieb, Romain Attal* · `cond-mat.soft` · arXiv:2612.31966v1 · relevance 0.08

- **In one sentence**: A simple continuum model shows that transient nanopores in a lipid bilayer can stabilise and act as channels that move lipids between the two leaflets, with the effect depending on phospholipid versus single-chain amphiphile behaviour and on leaflet imbalance.
- **In plain words**: The paper asks how a cell membrane, which is a double layer of fatty molecules, can quickly shift molecules from one layer to the other. The authors use a simple physical model to show that small holes (nanopores) can form and persist in the membrane, and that such a hole can carry lipids across like a conveyor belt when the two layers are unequal. They report that this works well for ordinary phospholipids but not for simpler single-chain molecules, which already flip quickly on their own.
- **Why it matters**: Moving lipids between the two layers is needed for a protocell (an early, simple cell-like compartment) to grow and divide, so the idea may bear on how early cells could have formed. The text itself is only an abstract-level summary, so the strength of the link to the origin of life is the authors' own suggestion and has not been tested here.
- **Background needed**: - A lipid bilayer is the double-layer membrane of a cell; each half is a "leaflet".
- Lipids normally flip between leaflets (flip-flop) very slowly, especially phospholipids.
- A nanopore is a tiny water-filled hole in the membrane, only nanometres wide.
- Line tension is the edge energy of a hole, which tends to make it close; bending and spontaneous curvature describe how a monolayer prefers to curl.
- Head-group dipoles are the small electric charge distributions on the lipid heads that repel each other.
- Single-chain amphiphiles are simpler fatty molecules with one tail, used as models of early membranes.
- "Complete similarity" means that results for different systems collapse onto one universal curve when scaled by the right lengths. · level: research-level

<details><summary>Original abstract</summary>

We use a simple model to show how nanopores form in a lipid bilayer and why they last. The rim of each pore is lined by a single monolayer. Its bending acts like a line tension that closes large pores, but it opens small ones, and the repulsion between the head-group dipoles adds a small contribution. The resulting metastable pore has a diameter of about half the bilayer thickness. Measured in units of the monolayer thickness, the pore radius depends only on the product of this thickness and the spontaneous curvature of the lipids, an instance of complete similarity. When the two leaflets of a protocell are out of balance, for instance when the inside is warmer or when new lipids are made inside, the pore acts like the end of a conveyor belt, moving lipids from one leaflet to the other much faster than across a membrane without pores. Pores matter for phospholipids, whose direct flip-flop is slow, but not for single-chain amphiphiles, which flip within milliseconds. The temperature difference that can be sustained across a membrane is, however, far too small to reshape a protocell, whereas lipids made inside can drive the conveyor belt. This supports the idea that simple physical processes could have helped early cells grow and divide, which might have been important for the origin of life.

</details>

### [Injecting new chemistry into a machine-learned coarse-grained protein foundation model](https://arxiv.org/abs/2612.31603)
*Luca Sagresti, Lorenzo Giambagli, Jacopo Venturin et al.* · `q-bio.BM` · arXiv:2612.31603v1 · relevance 0.07

- **In one sentence**: The paper proposes ALoRA, a method that adds a small set of switchable parameters to a pretrained machine-learned coarse-grained protein model so it can represent zinc without retraining or access to the original training data, and validates it on zinc-finger proteins and human metallothionein 2.
- **In plain words**: Simulating proteins on a computer is expensive when every atom is modeled, so researchers use simplified "coarse-grained" models that group atoms together. A general-purpose model of this kind fails when a protein contains a chemical it was never trained on, such as a bound zinc ion. This paper adds a small extension that only activates when zinc is present, which lets the model handle zinc proteins while leaving its existing behavior unchanged.
- **Why it matters**: It offers a practical way to add new chemistry to large pretrained biomolecular models one element at a time, without the cost of retraining, and it addresses a common problem where updating a model damages what it already knew. Whether this extends to many other chemistries or to larger systems is not shown in the text.
- **Background needed**: - Coarse-grained model: a simplified simulation where groups of atoms are represented as single beads, making calculations much faster.
- Machine-learned (MLCG) model: such a coarse-grained model whose interaction rules are learned from data, rather than hand-written.
- Foundation model: a model trained broadly once, then reused across many systems.
- Catastrophic forgetting: when updating a model for new data erases or corrupts what it previously learned.
- Low-rank adaptation (LoRA): a technique that adjusts a model by adding a small number of new parameters instead of changing all of them.
- Zinc proteins: proteins that bind zinc ions, which are common in biology but rarely modeled explicitly in simulations.
- Metallothionein 2: a small, zinc-binding human protein. · level: research-level

<details><summary>Original abstract</summary>

Transferable machine-learned coarse-grained (MLCG) models have been proposed for proteins, and are able to simulate unseen systems accurately at a fraction of the cost of atomistic methods. But they inherit a rigid limitation: if a protein contains chemistry absent from training, such as a bound metal ion, the model cannot represent it without retraining from scratch. We show how to teach new chemistry to an existing protein MLCG model without retraining and without access to its original training data. Our method, ALoRA, introduces a small set of new parameters that switch on only when the new chemical species is present, maintaining all previously learned interactions untouched. This approach avoids a common failure of standard adaptation methods, where fine-tuning subtly corrupts previously learned crucial information. We use this approach to enrich an MLCG model to simulate zinc proteins, an abundant class of proteins rarely modeled explicitly. The enriched MLCG model is validated across zinc-finger proteins and human metallothionein 2. This work offers a practical recipe to extend biomolecular foundation models to new chemistry incrementally, one species at a time, completely avoiding forgetting, and establishes MLCG as a viable approach to simulate more complex protein systems.

</details>

## Climate, atmosphere and Earth

### [Climate- and population-attributable change in global urban tropical cyclone exposure risk](https://arxiv.org/abs/2612.31698)
*Victoria D. Lynch, Nathan Sparks, Lingke Jiang et al.* · `physics.ao-ph` · arXiv:2612.31698v1 · relevance 0.16

- **In one sentence**: A global, city-level attribution study that splits the change in average annual exposure to category 1+, 3+, and 5+ tropical cyclones (1980–2020) into parts due to population growth and parts due to climate-driven intensification.
- **In plain words**: This study asks how much of the growing danger from tropical storms hitting cities comes from more people living in exposed places and how much comes from storms becoming stronger because of climate change. The authors built a new global storm dataset and estimated these two contributions for cities and districts from 1980 to 2020. They found that climate change explained a larger share of the risk as storms got more intense and in inland cities and states, while population growth drove the risk in nearly all megacities except Tokyo.
- **Why it matters**: Separating population from climate effects matters for climate policy, adaptation planning, and questions of responsibility in litigation, which the authors name as motivations. The text gives no policy outcomes, so its practical influence is still open.
- **Background needed**: - Tropical cyclone: the same kind of storm as a hurricane or typhoon; categories use maximum sustained wind speed in knots (1 knot is about 1.15 mph).
- Average annual risk of exposure: how often, on average per year, a place is hit by storms of a given strength, weighted by how many people are there.
- Attribution: estimating how much of a change in risk comes from a specific cause, here either population growth or climate change, rather than from chance.
- Megacity: a very large urban area, usually with over about 10 million people.
- Subnational district: an administrative region within a country, smaller than a state or province.
- The text is a summary abstract only; methods, the dataset's validation details, and exact figures are not included here. · level: research-level

<details><summary>Original abstract</summary>

Tropical cyclones devastate cities worldwide, with increased exposure driven by changes in population growth and tropical cyclone intensification due to climate change. Assessing risk attributable to each of these components is essential for climate policy, litigation, and adaptation but has not been possible to date. Here, we developed a novel and validated global tropical cyclone dataset to estimate previously unquantified population- and climate change-attributable change in average annual risk of exposure to category 1+ (>64 knots), category 3+ (>96 knots), and 5+ (>137 knots) tropical cyclones from 1980 to 2020 by city and subnational district. Climate drove a greater proportion of exposure risk as tropical cyclone severity increased and among inland cities and states while population drove exposure in all megacities except for Tokyo, Japan. Exposure attribution varied among cities even within the same state, country, or territory, demonstrating the importance of geographically granular analyses that reflect demographic shifts.

</details>

### [Fast evaluation of spherical harmonic models at scattered points in a spherical shell](https://arxiv.org/abs/2612.35446)
*Patrick Alken, Johnathan K. Burchill* · `physics.geo-ph` · arXiv:2612.35446v1 · relevance 0.07

- **In one sentence**: A fast method for evaluating spherical harmonic internal potential-field models (and their first and second derivatives) at arbitrary points in a spherical shell, using a weighted SVD radial basis and FFT-sampled 2D Fourier representations on a double-covering torus, with per-point cost independent of model degree.
- **In plain words**: Scientists model Earth's magnetic and gravity fields as sums of many smooth wave-like patterns on a sphere, and checking those sums at millions of satellite positions is slow. This paper describes a shortcut that precomputes the patterns on a grid once, so each individual point needs only a small weighted sum of nearby grid values. In tests with a magnetic model and a gravity model, it ran up to 74 times faster (magnetic) and up to 3200 times faster (gravity) than direct summation at satellite positions, with the speed-up growing as the model gets more detailed.
- **Why it matters**: Satellite missions such as Swarm and GOCE produce huge numbers of measurement positions, so faster model evaluation matters for processing that data. The text reports speed-ups only from its own tests on two models and does not discuss wider impact.
- **Background needed**: - Spherical harmonics: a way of writing a field on a sphere as a sum of smooth patterns, with a "degree" L indicating how fine the detail is.
- Internal potential field: the magnetic or gravitational field generated by sources inside the sphere, described by such a sum.
- Degree L cost: direct summation needs work proportional to L squared for each point.
- Singular value decomposition (SVD): a standard way to find a small set of main building blocks that approximate a more complicated function.
- Fourier series and FFT: representing a periodic pattern as sum of waves, and the fast algorithm for computing these on a grid.
- Swarm and GOCE: satellite missions measuring the magnetic and gravity fields.
- LCS-1 and EGM2008: published global field models of the lithosphere (magnetic) and Earth's gravity. · level: research-level

<details><summary>Original abstract</summary>

Global models of the geomagnetic and gravity fields are spherical harmonic expansions, and evaluating a model of degree $L$ by direct summation costs $O(L^2)$ operations at each point. The processing of satellite data needs these models at many millions of scattered points. We present a method that evaluates internal potential-field models and their first and second derivatives at arbitrary points in a spherical shell, at a cost per point that does not depend on $L$. The radial factors are approximated on the shell by a small set of functions from a weighted singular value decomposition. The weights come from the per-degree mean squares of the irreducible components of the field (radial, horizontal and shear), so that one radial basis serves all of them. Each resulting angular function is represented exactly as a two-dimensional Fourier series on a torus that covers the sphere twice, and is sampled once, by fast Fourier transforms. A point then costs a single weighted sum over a small block of nearby grid nodes. The set-up costs $O(L^3)$ operations, and the memory of the grid grows as $L^2$ for each requested component. We tested the method with the lithospheric field model LCS-1 (degree 185) at 13 years of positions of the three Swarm satellites, and with the Earth Gravitational Model 2008 (degree 2190) at 4 years of positions of the Gravity field and steady-state Ocean Circulation Explorer (GOCE) satellite, against direct summation on every position, and the gravity model also on Earth's topographic surface. With both methods run on the same processors, and including the set-up, the method was up to 74 times faster than direct summation for the magnetic model and up to 3200 times faster for the gravity model at the satellite positions, the gain growing with the model degree.

</details>

## Cosmology

### [A Hubble-Scale Dark Force and the Apparent DESI Phantom Crossing](https://arxiv.org/abs/2612.35494)
*Zackaria Chacko, Can Kilic, Gustavo Marques-Tavares et al.* · `astro-ph.CO` · arXiv:2612.35494v1 · relevance 0.17

- **In one sentence**: A proposed ultralight scalar field with a Yukawa coupling to dark matter, with mass near H0, is argued to produce an apparent phantom crossing in the dark energy equation of state, improving fits to CMB, DESI DR2 BAO, and supernova data relative to ΛCDM.
- **In plain words**: Recent measurements of how the universe expands hint that dark energy may have changed its character over time, which would be odd for a simple cosmological constant. This paper proposes a hidden field that interacts with dark matter and slowly shifts as the universe expands, so that standard fitting tools would read it as dark energy changing over time. The authors report that their model fits combined cosmic microwave background, galaxy-survey, and supernova data somewhat better than the standard model, with about as good a fit as a common phenomenological alternative that has the same number of parameters.
- **Why it matters**: If dark energy really evolves, that would matter for cosmology, and this paper offers a physical mechanism instead of a purely empirical parameterization. The text reports only fit statistics, though, and does not establish that the signal is real; the improvements are modest and depend on which supernova dataset is used.
- **Background needed**: - Dark energy: the unknown component driving the accelerating expansion of the universe; the simplest version is a constant (ΛCDM model).
- Equation of state (w): the ratio of dark energy's pressure to its energy density; -1 corresponds to a constant. A "phantom crossing" means w moves across -1 over time.
- w0wa model: a standard empirical description letting w vary linearly with time, with two parameters.
- Scalar field: a field filling space, like a hidden cousin of the Higgs; an ultralight one changes very slowly.
- Yukawa interaction: a short-range force-like coupling; here it links the scalar to dark matter, so dark matter's density pushes the field away from its resting value.
- H0: today's expansion rate (the Hubble constant); the field's mass is comparable to this scale.
- DESI BAO: baryon acoustic oscillation measurements from the DESI galaxy survey, used as a cosmic ruler.
- CMB, supernova datasets (Pantheon+, Union3.1, DES-Dovekie): the observational inputs; Δχ² measures fit improvement over ΛCDM, with more negative values meaning a better fit. · level: research-level

<details><summary>Original abstract</summary>

When a scalar field has a Yukawa interaction with dark matter in an expanding universe, the dark matter density acts as a source for the scalar, displacing it from its vacuum minimum. As the universe expands, the dilution of the dark matter density causes the scalar to evolve with time. The evolution of such a scalar field and the associated change in the dark matter mass can mimic an evolving equation of state for dark energy in standard cosmological fits. We consider an ultralight scalar field with a mass comparable to $H_0$ and show that its non-monotonic evolution can give rise to an apparent phantom crossing at late times. Joint fits to CMB spectra and lensing, DESI DR2 baryon acoustic oscillations, and supernovae favor such a scenario over $\Lambda$CDM, with $\Delta\chi^2=-8.73$, $-8.48$, and $-10.31$ for Pantheon+, Union3.1, and DES-Dovekie, respectively. The overall quality of fit is comparable to that of the phenomenological $w_0w_a$ model, with the same number of parameters.

</details>

### [Dark Matter Constraints from Cosmological Matter Power Reconstruction](https://arxiv.org/abs/2612.32967)
*Roger de Belsunce, James M. Sullivan, Mikhail M. Ivanov et al.* · `astro-ph.CO` · arXiv:2612.32967v1 · relevance 0.15

- **In one sentence**: The paper reconstructs the linear matter power spectrum P(k) as band-powers from combined CMB, galaxy/quasar clustering and Lyman-alpha forest data, and uses it to constrain warm dark matter mass and ultralight axion fractions.
- **In plain words**: Astronomers map how clumpy the universe's matter is at many different sizes, from huge cosmic scales down to very small ones. This paper combines several large datasets (microwave background light from the early universe, maps of galaxies and quasars, and absorption patterns in distant starlight) to rebuild that clumpiness profile in pieces. The pieces are then used to test whether dark matter could be a warm or ultralight form rather than the standard cold type.
- **Why it matters**: The reconstruction is a general-purpose tool that can test many dark matter alternatives without fitting each model separately. The authors report that the Lyman-alpha forest gives the tightest limits to date for axion masses above about 10^-25 eV, which matters for whether these candidates are viable; the wider impact depends on how robust those limits prove to be.
- **Background needed**: - Dark matter: unseen matter that shapes galaxies; the standard model assumes it is "cold" (slow-moving).
- Power spectrum P(k): a graph of how strongly matter clumps at each size scale k.
- Band-powers: the power spectrum split into bins of scale, each with its own estimated value.
- CMB (cosmic microwave background): leftover light from about 380,000 years after the Big Bang.
- Lyman-alpha forest: dips in light from distant quasars caused by hydrogen gas, used to trace small-scale structure.
- Warm dark matter and ultralight axions: alternatives that smooth out clumping at small scales, and so leave a signature in P(k).
- Effective field theory at one-loop order: a standard approximation for modeling how galaxies trace matter.
- Gaussian approximation and LambdaCDM: simplifying assumptions about the likelihood and the background expansion history. · level: research-level

<details><summary>Original abstract</summary>

A broad range of models beyond the cold dark matter (CDM) paradigm affect the large-scale structure of the Universe through characteristic modulations of the linear matter power spectrum, P(k). Many of them lead to scale-dependent modifications of P(k), including free-streaming and interacting dark matter, ultralight axions, non-standard neutrinos, and primordial black holes. We propose an efficient method to constrain such models with a reconstruction of P(k) from its band-powers. Combining Planck and the Atacama Cosmology Telescope (ACT) DR6 observations of the cosmic microwave background (CMB) primary anisotropies and lensing, Dark Energy Spectroscopic Instrument (DESI) DR1 galaxy and quasar clustering, and high-resolution Lyman-$\alpha$ (Ly-$\alpha$) forest data from MIKE/HIRES, we reconstruct P(k) as a set of bandpowers over nearly five decades in wavenumber. We assume a $\Lambda$CDM expansion history and account for the cosmology dependence of the matter power spectrum via a Gaussian approximation to the full large-scale structure likelihoods. We model each tracer except the CMB primaries at one-loop order in effective field theory which allows an efficient analytic reconstruction of the underlying linear matter power spectrum. The resulting bandpowers can be used to constrain dark matter models. As an illustration, we apply it to two dark matter candidates and constrain (i) the thermal-relic warm dark matter mass to $m_{\rm WDM} > 4.27\,\mathrm{keV}$ (95\% C.L.); and (ii) density fractions $f_{\rm ax}$ of an ultralight axion subcomponent in the range $10^{-32}\leq m_a\, [\mathrm{eV}] \leq 10^{-22}$. In particular, the Ly-$\alpha$ forest yields the tightest constraints to date for axion masses ($m_a \geq 10^{-25}\,\mathrm{eV}$), $f_{\rm ax}\lesssim 10\%$~(95\% C.L.).

</details>

## Galaxies

### [A Truncated Disk is Revealed by Light Echoes from an Active Supermassive Black Hole](https://arxiv.org/abs/2612.33410)
*Catalina Sobrino Figaredo, Doron Chelouche, David V. Bowen et al.* · `astro-ph.GA` · arXiv:2612.33410v1 · relevance 0.22

- **In one sentence**: Using Hubble UV and optical monitoring of the low-luminosity quasar Mrk 279, the authors use reverberation mapping (timing lags between continuum and emission-line variations) to isolate the accretion disk's own spectrum and find it has a smaller outer radius than theory predicts, plus a large non-disk component.
- **In plain words**: This paper looks at how a supermassive black hole at the centre of a galaxy feeds on surrounding gas, forming a hot spinning disk that makes the quasar shine. The disk is far too small to photograph directly, so the team used the way the light's brightness changes over time, arriving at different moments from different distances, as a kind of echo to pull out the disk's light on its own. They found the disk's light is fairly smooth and matches standard models, but the disk seems to end sooner than predicted, and much of the near-ultraviolet to near-infrared light comes from something other than the disk.
- **Why it matters**: Estimates of black hole mass and growth over cosmic time rely on models of the disk, so if a large share of the light is not from the disk, those estimates could be biased. The text suggests a possible explanation for the small disk size (shielding) but does not test it here, so the broader implications remain to be confirmed by further work.
- **Background needed**: - Supermassive black hole: a black hole millions to billions of times the Sun's mass, at the centre of a galaxy.
- Accretion disk: a flattened, spinning ring of gas falling inward and heating up as it goes, emitting light.
- Quasar: a very bright active galactic nucleus powered by such accretion; Mrk 279 is a comparatively low-luminosity example.
- Reverberation mapping: measuring the time delay between changes in the continuum light and the responding broad emission lines to infer distances from the black hole, since the disk is too small to resolve directly.
- Outer radius: the edge of the disk; the paper reports it is smaller than theoretical predictions.
- Ultraviolet to near-infrared: the range of light wavelengths analysed, from shorter than visible to just beyond visible red. · level: research-level

<details><summary>Original abstract</summary>

Accretion phenomena shape structures across the universe, from stars and planets to the cosmic web. It is widely accepted that supermassive black holes grow during the active phases of their host galaxies by accreting material through a rotationally supported accretion disk, giving rise to the quasar phenomenon. However, the details of the process remain contentious as the disk cannot be spatially resolved by direct imaging and the contribution of non-disk components to the observed signal may be non-negligible. Here we report observations by the \textit{Hubble Space Telescope} of the low-luminosity quasar Mrk\,279 that enable the extraction of its bare accretion-disk spectrum through reverberation mapping. The spectrum reveals a remarkably featureless continuum signal that is well fit by standard models but has an unexpectedly small effective outer radius compared to theoretical predictions, possibly due to shielding effects. Importantly, a significant and potentially dominant fraction of the nuclear ultraviolet-to-near-infrared signal is associated with non-disk emission, whose spectrum exhibits a rich set of broad-line and continuum features. This has far-reaching implications for models of accretion, quasar physics, and the reliable estimation of the properties of supermassive black holes over cosmic time.

</details>

### [Evidence for a Hierarchy of Gravitational Deficits in Milky Way Dwarf Spheroidals](https://arxiv.org/abs/2612.35316)
*Zhicheng He, Huiyuan Wang, Enci Wang et al.* · `astro-ph.GA` · arXiv:2612.35316v1 · relevance 0.18

- **In one sentence**: Rank-matching nine Milky Way dwarf spheroidal galaxies to Via Lactea II simulated subhalos, this paper reports stepwise rather than smooth deficits in nonstellar gravitational acceleration versus stellar density and size, framed within the too-big-to-fail problem.
- **In plain words**: Simulations of dark matter predict some small satellite clumps around the Milky Way that are denser than the small galaxies we actually observe, which is the "too big to fail" puzzle. This paper matches nine observed dwarf galaxies to simulated clumps of similar brightness and compares how much gravity is missing from the stars' own pull, depending on how dense or how spread out each galaxy's stars are. The authors report that the missing fraction rises at certain thresholds, forming distinct levels rather than a smooth trend.
- **Why it matters**: If the mismatch really comes in steps tied to a galaxy's stellar structure, that would constrain how ordinary matter and dark matter interact in small galaxies. The text does not establish how robust the thresholds are, and the fits depend on a small sample of nine galaxies, so the result should be treated as suggestive.
- **Background needed**: - Dark matter: invisible matter inferred from gravity; cold dark matter (CDM) simulations model it as slow-moving particles.
- Dwarf spheroidal galaxies: faint, dark-matter-dominated satellites orbiting the Milky Way.
- Too-big-to-fail problem: simulated satellite halos are more concentrated than the observed dwarfs' motions suggest.
- Subhalo: a smaller dark matter clump inside a larger halo, here taken from the Via Lactea II simulation.
- Maximum circular speed: the fastest orbital speed of stars or gas set by a halo's mass, used here to rank subhalos.
- Half-light radius: the radius containing half of a galaxy's starlight.
- Tidal evolution: stripping and reshaping of satellites by the Milky Way's gravity over time.
- Nonstellar acceleration: gravitational pull not attributable to stars, i.e. dark matter's contribution. · level: research-level

<details><summary>Original abstract</summary>

The most massive satellite halos in collisionless cold dark matter (CDM) simulations are systematically denser than inferred from stellar kinematics of Milky Way dwarf spheroidal galaxies, giving rise to the too-big-to-fail problem. Whether this discrepancy follows a universal relation with baryonic structure remains unclear. We match nine Milky Way dwarf spheroidals by luminosity to Via Lactea II subhalos ranked by present-day maximum circular speed. The simulated subhalos have already undergone collisionless tidal evolution. Under this rank-matching scheme, the fractional deficit in nonstellar acceleration at the half-light radius rises from 29\% to 59\% below a mean stellar density of $2.2\times10^{-3}\,M_\odot\,{\rm pc}^{-3}$. The deficit also rises from 25\% to 57\% above a three-dimensional half-light radius of 330 pc. Fits with two thresholds recover both scales when we include Antlia II and Crater II and reveal a possible second transition at a half-light radius of $\sim1.08$ kpc, beyond which the combined deficit reaches 90--93\%. The observed deficits cluster into distinct levels, favoring a stepwise rather than a smooth dependence on stellar structure. These characteristic scales provide empirical constraints on how baryonic structure and dark matter dynamics shape the too-big-to-fail discrepancy in the Milky Way.

</details>

## Exoplanets and planetary science

### [Edge-on Disk Tomography as a Test Bed for Protoplanetary Disk Chemistry: The Flying Saucer Revealed](https://arxiv.org/abs/2612.33124)
*Parashmoni Kashyap, Liton Majumdar, Anne Dutrey et al.* · `astro-ph.EP` · arXiv:2612.33124v1 · relevance 0.15

- **In one sentence**: A coupled physical and astrochemical model of the nearly edge-on disk "Flying Saucer" fits ALMA continuum, spectral energy distribution, and nine molecular-line tracers to test dust settling, vertical chemical layering, and deuterium fractionation in a planet-forming disk.
- **In plain words**: The paper studies a disk of gas and dust around a young star, seen almost exactly from the side, where planets may form. The authors built a computer model of its physics and chemistry and compared it with radio observations of several molecules at different heights and distances from the star. They report that most of the dust has settled into a thin, large-grained layer that ends at about 190 astronomical units, and that different molecules trace different vertical layers of the disk.
- **Why it matters**: The side-on view lets researchers see how chemistry changes with height and distance in one disk, which may help link dust evolution to the volatile material available for forming planets. The text reports the model's fit to the data but does not show how well it generalises to other disks, so its wider significance is uncertain.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Edge-on disk: a disk seen almost from its rim, so its vertical structure can be resolved.
- ALMA: a radio telescope array that measures millimetre-wavelength light from molecules and dust.
- Dust settling: larger dust grains sinking toward the disk's middle plane, leaving the upper layers thin in dust.
- Astrochemistry: modelling which molecules form and freeze onto dust grains under cold, dim conditions.
- CO depletion: carbon monoxide being locked onto grain surfaces, so gas-phase CO becomes scarce.
- Deuterium fractionation: heavy hydrogen (deuterium) becoming enriched in certain molecules such as DCN and N2D+ in cold gas.
- Column density ratio: the ratio of how much of two molecules lies along the line of sight.
- Tomography: reconstructing a three-dimensional structure from many two-dimensional views or tracers. · level: research-level

<details><summary>Original abstract</summary>

Edge-on protoplanetary disks resolve the radial and vertical structure of planet-forming environments and test physicochemical disk models against spatially resolved molecular emission. We present the coupled physical-astrochemical model of the Flying Saucer, a nearly edge-on Class II disk, combining ALMA continuum, spectral energy distribution, and molecular-line tomography of 9 tracers from the Edge-On Disk Study (EODS). The framework links the three-phase gas-grain code PEGASIS to two distinct dust populations, with synthetic emission reconstructed tomographically using DRIVE and benchmarked against observed tomography. Strong dust settling is favoured: 99.75% of the dust mass resides in a large-grain component truncated at ~190 au, with a gas-to-dust ratio of ~15. The model reproduces vertical chemical stratification: DCN is concentrated near the cold midplane, $\rm N_2D^+$ traces cold CO-depleted gas at larger radii, while HCN, CN, and CS arise from the elevated molecular layer. Since DCN and HCN arise from different vertical layers, their column density ratio does not reflect local deuterium fractionation. $\rm N_2D^+$ and DCN show a double-peaked radial morphology beyond the $\sim$190 au dust edge, revealing an outer reservoir with severe CO depletion and efficient deuterium fractionation. Reproducing this requires a radially varying C/O ratio with O depletion, reflecting radial drift and altered grain-surface chemistry at the continuum edge. CO emission alone cannot break the degeneracy between elemental depletion and total gas mass; multi-tracer modelling of HCN, DCN, $\rm N_2D^+$, and CS constrains both. Edge-on molecular tomography reveals how the millimetre dust edge drives chemical transitions, linking dust evolution to volatile reservoirs for planet formation.

</details>

### [The Land of Confusion: A Missing Record of Asteroid Breakups](https://arxiv.org/abs/2612.31543)
*D. Nesvorny, W. F. Bottke, D. Vokrouhlicky* · `astro-ph.EP` · arXiv:2612.31543v1 · relevance 0.08

- **In one sentence**: Overlapping secular resonances blur proper-eccentricity determinations for asteroids at 2.5–2.7 au with inclinations below about 10°, likely hiding many collisional families in that "Land of Confusion" region, with an estimated ~18 families expected there versus three identified.
- **In plain words**: Asteroids in the main belt sometimes come from a single smash-up, leaving a cluster of fragments with similar orbits called a family. Catalogs list 335 such families, but this paper argues many are missing in one band of the belt, where gravitational tugs from the planets make orbits hard to measure precisely. The authors estimate by scaling from other parts of the belt that about 18 families should exist there, though only three have been found.</plain>
<parameter name="why">The result suggests the known census of asteroid breakups is incomplete in a specific region, which matters for studies of how the belt evolved. The text also suggests this region, next to Jupiter's 3:1 resonance, may be an underappreciated source of meteorites reaching Earth, though the text does not quantify that link.</why>
<parameter name="background">- Main asteroid belt: a ring of rocky bodies between Mars and Jupiter, with most orbits lying between about 2.1 and 3.3 astronomical units (au; 1 au is the Earth–Sun distance).
- Collisional family: a group of asteroid fragments from one large impact, sharing similar orbital shapes and tilts.
- Proper elements: orbital properties averaged over long timescales, used to group asteroids into families; eccentricity is how stretched an orbit is and inclination is its tilt.
- Secular resonance: a slow, repeating gravitational synchronization between an asteroid's orbital precession and a planet's, which can distort these measurements.
- Yarkovsky drift: a slow change in orbit caused by sunlight heating and re-radiating from an asteroid, which moves small fragments over time.
- Jupiter's 3:1 mean motion resonance: an orbital period ratio where Jupiter's gravity periodically pushes asteroids into eccentric orbits, a known route for delivering meteorites.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

A collisional family is a collection of sizable asteroid fragments produced by a large-scale collision between asteroids. Prior works cataloged 335 notable collisional families in the main asteroid belt. This record is known to be incomplete because members of small families are subject to Yarkovsky drift, disperse over time, and eventually become indistinguishable from the background population (unless a family formed less than 10 Myr ago). Here we show that overlapping secular resonances, mainly $g-2g_6+g_5$ and $g-2g_6+g_7$, where $g$ is the apsidal precession frequency of an asteroid and $g_j$ are the apsidal precession frequencies of planets, prevent an accurate determination of proper eccentricity for orbits with semimajor axes $2.5 < a < 2.7$ au and orbital inclinations $i \lesssim 10^\circ$ (hereafter the ``Land of Confusion'' or LoC). This limits our ability to identify asteroid breakups in this region. Thus far, only three families, those associated with (18777) Hobson, (103022) 1999 XU109, and (267333) 2001 UZ193, have been identified there. All three are younger than 3 Myr. Here we investigate the effect of secular resonances on synthetic and observed families. By scaling from the number of asteroid families found elsewhere in the middle main belt, we estimate that $\sim 18$ asteroid families should have formed in the LoC region. Moreover, because the LoC lies adjacent to Jupiter's 3:1 mean motion resonance, it may be an underappreciated source of meteorites reaching Earth.

</details>

## High-energy astrophysics

### [Scattering Can Mimic a Deficit of Halo Gas in Fast Radio Burst Surveys](https://arxiv.org/abs/2612.32251)
*Dao-Hong Zhai, F. Y. Wang, Z. G. Dai* · `astro-ph.HE` · arXiv:2612.32251v1 · relevance 0.19

- **In one sentence**: Using CHIME/FRB Catalog 2 sightlines and nearby galaxies, this paper argues that small-scale electron clouds scattering fast radio bursts can hide bursts behind high-dispersion sightlines and so mimic a deficit of hot halo gas.
- **In plain words**: Fast radio bursts are brief flashes of radio light from distant sources, and the way their signals are delayed on the way to us reveals how much charged gas lies along the path. This paper asks whether patches of cooler, clumpy gas around galaxies can scatter the bursts so strongly that the brightest-delayed ones disappear, making galaxy halos look emptier than they really are. The authors compare models with different amounts of cloud coverage against 1,290 observed sightlines near 20,429 nearby galaxies.
- **Why it matters**: If scattering hides the bursts that pass through the densest gas, then inferred losses of hot gas from galaxy feedback could be overstated, which matters for how galaxies regulate their gas. The text reports these results from a model with stated assumptions, so the size of the effect depends on the adopted scattering strength and source distances.
- **Background needed**: - Fast radio burst (FRB): a millisecond-long radio flash from far away, of unknown origin.
- Dispersion measure (DM): the total charged-particle column along the line of sight, inferred from how much lower-frequency radio arrives later than higher-frequency radio.
- Galaxy halo: the diffuse, extended gas surrounding a galaxy, which can be hot and tenuous or cooler and clumpy.
- Feedback: energy from stars or black holes that can push gas out of a galaxy.
- Scattering: small-scale density fluctuations blur a burst and produce a long trailing tail in its arrival time.
- Covering fraction: the fraction of sky area around a galaxy covered by cool clouds; here f=1 versus 1/4 are the two compared cases.
- CHIME/FRB: the Canadian Hydrogen Intensity Mapping Experiment's fast radio burst telescope and its published burst catalog. · level: research-level

<details><summary>Original abstract</summary>

Fast radio bursts (FRBs) probe ionized gas in galaxy halos through their dispersion measures (DMs). Hot gas can supply most of the halo DM, while small-scale electron density fluctuations in cool clouds scatter the pulses. Where the phases overlap in projection, scattering can hide the bursts behind the largest hot gas columns. Long scattering tails in the surviving bursts help constrain cloud coverage. We analyze 1,290 CHIME/FRB Catalog 2 sightlines and 20,429 nearby galaxies. We compare covering fractions $f=1$ and $1/4$ at a mean cool column of 8 pc cm$^{-3}$ per virial disk. Within each DM bin, we fix the observed burst counts by position and the total number of long tails. For the adopted scattering strength and source distances, the tail locations favor $f=1/4$ at about 99% confidence. To quantify the bias, we simulate the same bursts with and without halo scattering. At $f=1/4$, scattering removes 20% of the background bursts detectable with halo dispersion alone. The lost sightlines carry 63% of the summed cool column. After scattering, halos with smooth hot gas add 18 pc cm$^{-3}$ to the difference in mean DM inside and outside their virial radii. Placing the same hot mass entirely on sightlines covered by clouds lowers this contribution to 12 pc cm$^{-3}$. A smooth halo with half as much hot gas gives nearly the same signal. With equal priors, counts, tails, and DMs together identify the correct hot gas model in only 56.5% of simulations. Ignoring scattering can thus overstate the loss of hot gas to feedback.

</details>

### [QCD bounds on the pressure in neutron star mergers](https://arxiv.org/abs/2612.33592)
*D\'ebora Mroczek* · `nucl-th` · arXiv:2612.33592v1 · relevance 0.18

- **In one sentence**: Using thermodynamic stability and causality, the paper derives lower bounds on the pressure of cold-to-hot dense QCD matter from lattice and perturbative QCD, and finds that nine tested hadronic equation-of-state models fall below the lattice bound at T=100 MeV.
- **In plain words**: Simulations of neutron star mergers need to know how pressure changes with temperature and density in matter where the underlying theory of strong interactions (QCD) cannot be calculated directly. This paper uses general physical constraints, namely that pressure must rise in a stable way and that signals cannot travel faster than light, together with known calculations from lattice and perturbative QCD, to set a minimum pressure in that regime. The authors report that at a temperature of 100 MeV, all nine hadronic models they tested have pressure too low to match the lattice bound, and most also break a perturbative bound at high density.
- **Why it matters**: Merger simulations depend on these models, so models that violate the bounds could give misleading results. The text suggests the models are missing particles or interactions that would need to appear before the bounds are met, and avoiding a first-order phase transition is the stated motivation; the wider consequences for merger predictions are not spelled out in the text.
- **Background needed**: - Neutron stars: extremely dense remnants of collapsed stars; mergers of two can produce very hot, dense matter.
- QCD (quantum chromodynamics): the theory of the strong force binding quarks into protons and neutrons.
- Lattice QCD: a numerical method that solves QCD on a grid; works well at high temperature and low density but not at the densities in neutron stars.
- Perturbative QCD: approximate calculations valid at very high density.
- Equation of state: the relation giving pressure from temperature and density; the key input for simulations.
- Hadronic models: descriptions using protons, neutrons and other hadrons as the relevant particles.
- Thermodynamic stability and causality: physical requirements that pressure rise with density and that sound speed not exceed the speed of light.
- First-order phase transition: an abrupt change between matter phases, such as hadrons turning into deconfined quark matter. · level: research-level

<details><summary>Original abstract</summary>

Neutron star merger simulations rely on models at temperatures ($T$) and baryon densities where QCD cannot be solved directly. Using thermodynamic stability and causality, we show that lattice and perturbative QCD set lower bounds on the pressure in this regime. At $T=100$ MeV, the pressure of all nine hadronic models we test is too low to be consistent with lattice QCD, and most models also violate a perturbative bound at high density. Hence, the models are missing degrees of freedom and/or interactions, which must appear before the bounds are reached to avoid a first-order phase transition.

</details>

## Stars and the Sun

### [Universal correlations for supernova explosions of single and binary-stripped stars](https://arxiv.org/abs/2612.33807)
*Kanji Mori, Fabian R. N. Schneider, Takashi J. Moriya et al.* · `astro-ph.SR` · arXiv:2612.33807v1 · relevance 0.11

- **In one sentence**: Two-dimensional neutrino-radiation hydrodynamic simulations of core collapse in eight single and nine binary-stripped massive star models find universal correlations between progenitor compactness and explosion energy, neutron star mass, and neutrino signals, linked through the mass accretion rate.
- **In plain words**: Many massive stars have a companion star, and some lose their outer layers to it before they die. This paper asks whether those stripped stars explode differently from single stars when their cores collapse. The authors ran detailed two-dimensional computer simulations for stars of 13 to 65 times the Sun's mass and found that one measure of the core's structure predicts the explosion energy, the neutron star mass, and the neutrino signal in both cases.
- **Why it matters**: If the same relations hold for single and binary-stripped stars, researchers can estimate what a supernova produces from a stellar model alone, without running costly simulations. The text does not establish how far these relations extend beyond the models tested, and it notes that longer runs are needed for final explosion energies and the fate of the most compact models.
- **Background needed**: - Core collapse supernova: the explosion of a massive star when its iron core collapses under gravity.
- Binary-stripped star: a star whose outer envelope was transferred to or lost to a companion star before it exploded.
- Compactness parameter: a number describing how centrally concentrated the mass in a star's core is; higher values mean a denser, harder-to-explode core.
- Carbon-oxygen (CO) core mass: the mass of the inner core made of carbon and oxygen, which sets the structure of the star before collapse.
- Neutron star: the extremely dense remnant left after the core collapses.
- Neutrinos: nearly massless particles that carry most of the energy released in the collapse and can be detected from Earth.
- Hydrodynamic simulation: a computer model of how gas flows and heats up under pressure and gravity. · level: research-level

<details><summary>Original abstract</summary>

Recent surveys of massive stars have revealed that the majority of these stars form binary systems. We investigate the nature of supernova explosions of stars that have experienced binary mass exchange. We perform two-dimensional neutrino-radiation hydrodynamic simulations for the core collapse of single and binary-stripped stars. We select stars with initial masses of 13--65$M_\odot$ and simulate the core collapse of eight models for single stars and nine models for binary-stripped stars. We find universal correlations applicable to both single and binary stars, between the compactness parameter of the progenitor star and explosion outcomes such as the explosion energy, the neutron star mass, and the neutrino signals. This universality originates from a correlation between the compactness parameter and the mass accretion rate, which holds for both single and binary-stripped stars. In addition, we present a fitting formula for the neutron star mass as a function of the compactness parameter and the carbon-oxygen core mass of the progenitors. Binary evolution primarily changes the mapping among initial mass, CO core mass, and pre-supernova structure, whereas the mapping from core structure to the properties of a successful explosion is largely shared by single and binary-stripped stars. Our relations provide a unified way to estimate remnant and neutrino properties from progenitor models without dedicated multidimensional simulations. Longer simulations are required to determine asymptotic explosion energies and the final fate of the highest-compactness models.

</details>

### [The Gaia DR4 View of the Field Star Rotation Gap](https://arxiv.org/abs/2612.31764)
*James R. A. Davenport* · `astro-ph.SR` · arXiv:2612.31764v1 · relevance 0.09

- **In one sentence**: Using Gaia DR4 rotation periods for about 1.6 million field stars within 500 pc, the paper recovers the long-period rotation gap seen in Kepler data, reports a weak decline in starspot amplitude for stars crossing it, and presents a phenomenological gyrochronology model with a stall-and-resume prescription that fits both open-cluster tracks and the field-star distribution.
- **In plain words**: Stars slow their spin as they age, and the speed of a star's spin, measured by how fast its surface spots make its brightness dip, can be used as a rough clock for its age. This paper uses rotation measurements for about 1.6 million nearby stars from the Gaia mission to look at a puzzling pause in that slowing, known as the long-period gap. The authors find the gap clearly in this large sample and propose a simple model in which stars stall and then resume spinning down.
- **Why it matters**: Rotation is one of the few practical age indicators for ordinary Sun-like stars, so a model that matches both star clusters of known age and the broader field population could make those age estimates more reliable. The text does not show how far the model's predictions extend beyond the samples it was tested on, so its wider value remains to be seen.
- **Background needed**: - Starspots: darker, cooler patches on a star's surface; as the star rotates, they make its brightness vary periodically, and that period gives the rotation rate.
- Gyrochronology: estimating a star's age from its rotation period, calibrated using open clusters (groups of stars born together with roughly known ages).
- Angular momentum loss: stars are thought to shed spin over time, mainly through magnetized winds, so older stars usually rotate more slowly.
- Long-period gap: a region of rotation periods, first seen in NASA's Kepler data, where stars appear to spin down unusually slowly or pause.
- Field stars: stars scattered across the sky near the Sun, not members of a single cluster, so their ages are harder to know.
- Gaia DR4: a forthcoming data release from the European Gaia space telescope, which measures precise positions and brightnesses of stars.
- Phenomenological model: one that describes observed behaviour with a fitted rule rather than deriving it from first physical principles. · level: research-level

<details><summary>Original abstract</summary>

Surface rotation via starspot modulations contains information about the ages of stars, since stars have long been thought to steadily lose angular momentum over time. The field of "gyrochronology", calibrated through benchmark open clusters, has revealed this spin-down evolution is not constant over time. Here we explore a sample of rotation periods for 1.6 million field stars within 500 pc of the Sun from Gaia DR4. The enigmatic long-period gap, first seen in Kepler data, is recovered in remarkable detail. For stars crossing this gap, we find a weak decline in their starspot amplitudes. A new phenomenological gyrochronology model is presented, which includes a stall-and-resume prescription to account for the gap. Importantly, this model can both describe the well studied open cluster rotation tracks, and broadly reproduce the field star distribution.

</details>

## Chemical physics

### [Linear response theory for open-shell systems with multiconfigurational short-range density functional theory](https://arxiv.org/abs/2612.31646)
*Frederik Kamper J{\o}rgensen, Hans J{\o}rgen Aagaard Jensen, Erik Donovan Hedeg{\aa}rd* · `physics.chem-ph` · arXiv:2612.31646v1 · relevance 0.23

- **In one sentence**: The paper derives and implements singlet linear response for open-shell reference wave functions within hybrid multiconfigurational short-range density functional theory (MC-srDFT), and applies it to the UV-vis spectrum of hexaaqua nickel(II).
- **In plain words**: Computer models of molecules are used to predict how they absorb light, which gives their colour and spectrum. This paper extends one such modelling approach so it can handle molecules whose electrons are arranged in a way that simpler methods struggle with. The authors test it on a nickel ion surrounded by six water molecules, where the standard method gives a qualitatively wrong spectrum and the new approach gives the correct one.
- **Why it matters**: Predicting light absorption for metal complexes is useful for designing colourful or light-responsive materials and catalysts, so a method that fixes a known failure case is of practical interest. The text only reports this one example, so how broadly the improvement holds is not shown here.
- **Background needed**: - Quantum chemistry models describe electrons in molecules; the UV-vis spectrum records which wavelengths of light a molecule absorbs.
- "Linear response" is a standard way to calculate how a molecule's electrons react to light, giving its excitation energies.
- "Open-shell" means the molecule has unpaired electrons, which makes single-arrangement descriptions unreliable.
- "Singlet" refers to a spin state in which all electron spins are paired overall.
- Kohn-Sham DFT (density functional theory) is the common, efficient approach; MC-srDFT combines it with a multi-arrangement wave function treatment for the tricky electrons.
- Hexaaqua nickel(II) is a nickel ion bonded to six water molecules, a typical test case for transition-metal chemistry. · level: research-level

<details><summary>Original abstract</summary>

This paper presents the derivation and implementation of singlet linear response for open-shell reference wave functions within the hybrid multiconfigurational short-range density functional theory (MC-srDFT) model. This new development allows for determining singlet response properties for systems that are often challenging for methods utilizing single-determinant wave function parameterizations. We demonstrate how MC-srDFT can obtain the correct UV-vis spectra for a seemingly simple hexaaqua nickel(II) ion, [Ni(H2O)6]2+. In regular KS-DFT, however, the obtained spectrum is qualitatively wrong, which is corrected by the MC-srDFT method.

</details>

### [Quantum-Aware Fifth-Generation High-Dimensional Neural Network Potentials](https://arxiv.org/abs/2612.34559)
*Alexander L. M. Knoll, Maite B\"ohm, J\"org Behler* · `physics.chem-ph` · arXiv:2612.34559v1 · relevance 0.16

- **In one sentence**: The paper introduces a "fifth-generation" high-dimensional neural network potential whose structural descriptors explicitly encode electronic-structure information, enabling machine learning potentials to capture electronic-state-dependent energy surfaces and to be used in grand-canonical (constant-potential) simulations.
- **In plain words**: Computer models that predict how atoms push and pull on each other, learned from quantum calculations, usually ignore the details of how electrons are arranged. This paper proposes a new version of such a model that keeps explicit information about the electrons, so it can handle systems where that detail matters. The authors report that the method works on a set of hard test systems and can act like a "computational potentiostat" that holds an electrical potential fixed during a simulation.
- **Why it matters**: Many chemical processes, such as reactions at electrodes, depend on electron behaviour, so a model that accounts for it could widen the range of simulations that are practical at large scale. The text gives only the abstract, so the size of the gain and how broadly it applies cannot be judged from it.
- **Background needed**: - Machine learning potential (MLP): a model trained on quantum-mechanical calculations that predicts atomic energies and forces much faster than doing the quantum calculation directly.
- High-dimensional neural network potential (HDNNP): an MLP design where each atom's energy comes from a neural network applied to a description (descriptor) of its surroundings.
- "Generations" of MLPs: successive families of models that add more physics, such as long-range electrostatics or charge transfer.
- Descriptor: numerical fingerprint of a local atomic environment used as model input.
- Grand-canonical ensemble: a simulation setup where the number of particles (or, here, electrons) can fluctuate, typically at a fixed electrode potential rather than fixed charge.
- Potential energy surface: how the energy of a set of atoms changes with their positions; it sets how atoms move. · level: research-level

<details><summary>Original abstract</summary>

Machine learning potentials (MLPs) promise to transfer the accuracy of quantum mechanics to large-scale atomistic simulations. To reach this goal, they need to capture the underlying physics of the system. Consequently, several MLP generations have been proposed to extend their scope to increasingly complex systems by incorporating additional physical principles. Still, the available methods are not applicable if the potential energy surface depends on the details of the electronic structure, which is not considered in current MLPs. Here, we overcome this limitation by introducing a quantum-aware fifth-generation high-dimensional neural network potential (5G-HDNNP) based on descriptors which carry explicit information about the electronic structure, making them physically interpretable. The performance of the method, which is implemented as a modular Python library facilitating a combination with many types of MLPs, is illustrated for a series of challenging benchmark systems. 5G-HDNNPs can be used as a computational potentiostat extending simulations to the grand-canonical ensemble.

</details>

## Materials science

### [Staged Crystal Generation for Structure Prediction and Bandgap-Guided Discovery](https://arxiv.org/abs/2612.33361)
*Jiaqi Wan, Zhennan Zhang, Haoting Zhang et al.* · `cond-mat.mtrl-sci` · arXiv:2612.33361v1 · relevance 0.20

- **In one sentence**: StageCrystal is a staged generative model that splits crystal generation into linked composition, lattice, and atomic-coordinate modules, and applies it to both crystal structure prediction and bandgap-targeted discovery.
- **In plain words**: The paper addresses how to have a computer propose plausible crystal materials: which elements make them up, how the repeating box around the atoms is shaped, and where each atom sits. Instead of one large model that handles everything at once, the authors split the task into three connected steps, linked by conditioning techniques. They report that a model about 65 million parameters matched structures for over 80% of compositions across 20 candidates on the MP-20 benchmark, and that a 42-million-parameter version reached a 6.3% yield of verified candidates for materials with a 3.0 eV bandgap.
- **Why it matters**: Finding new crystals with target properties, such as the wide bandgap useful in some electronics, is a slow search, so smaller models that do well could make screening cheaper. The text is a preprint abstract, so the reported comparisons and the 6.3% yield have not been checked against the full methods or independent work.
- **Background needed**: - Crystal structure: atoms arranged in a repeating 3D pattern, described by a composition (which elements), a lattice (the shape and size of the repeating box), and fractional coordinates (where each atom sits within that box).
- Bandgap: the energy gap that controls whether a material conducts electricity, insulates, or is useful for certain devices; a wide bandgap (about 3 eV here) suggests insulating or UV-sensitive uses.
- MP-20: a standard benchmark dataset of known crystal structures from the Materials Project database.
- Generative model: a machine learning model that produces new candidate outputs; autoregressive models build them one piece at a time.
- FiLM (feature-wise linear modulation): a way to steer a neural network's internal features using a conditioning signal.
- Cross-attention: a mechanism that lets one part of a model look up and use information from another part.
- First-principles verification: checking candidates with quantum-mechanical physics calculations, such as density functional theory, rather than with the model alone.
- Parameters: the adjustable weights in a neural network; a model with fewer parameters is smaller and cheaper to run. · level: research-level

<details><summary>Original abstract</summary>

Crystal structure prediction and property-guided materials discovery rely on generating plausible crystal candidates, yet chemical composition, lattice parameters, and atomic coordinates have distinct representations and conditional dependencies. Monolithic sequence models require large parameter counts and struggle to propagate structural conditions accurately across variables. Here we present StageCrystal, a staged framework that decouples crystal generation into conditionally linked composition, lattice, and fractional-coordinate modules, using feature-wise linear modulation (FiLM) and cross-attention to unify crystal structure prediction and bandgap-guided design. Given composition alone, StageCrystal (about 65 M parameters, under one-third the size of 200 M-scale autoregressive baselines) exceeds an 80% match rate across 20 candidates on MP-20, outperforming 200 M-scale counterparts. For 3.0 eV wide-bandgap discovery, StageCrystal (about 42 M parameters) achieves a 6.3% overall yield of stability-, novelty-, and first-principles-verified target candidates. Ablations confirm that lattice FiLM conditioning and coordinate cross-attention drive these gains, establishing dependency-aware modular decoupling as a compact paradigm for crystal generation.

</details>

### [A symmetry-breaking defect in diamond as a stringent test for machine-learned potentials](https://arxiv.org/abs/2612.31586)
*Xiaoya Chang, Yongchao Wu, Arsalan Hashemi et al.* · `cond-mat.mtrl-sci` · arXiv:2612.31586v1 · relevance 0.15

- **In one sentence**: The paper builds a dataset of nitrogen-related defects in diamond and benchmarks machine-learned interatomic potentials (MLIPs), including foundation models with and without fine-tuning, on defect energetics, migration barriers, off-center distortions, and learned representations, then uses the best one (MIRAP) for long molecular dynamics runs.
- **In plain words**: Computer models that predict how atoms push and pull on each other are used to study flaws in crystals, such as nitrogen atoms sitting in a diamond lattice. This paper tests several such models on a demanding set of these flaws, checking not just overall energy and force errors but also how the flaws move, distort, and change orientation. The authors report that a model trained from scratch on defect data did as well as or better than fine-tuned general-purpose models, and that MIRAP matched or beat established models at much lower computing cost, which allowed longer simulations of nitrogen reorientation and defect recombination.
- **Why it matters**: Defects control the behavior of many materials, including diamond used in quantum sensing, so cheap and accurate models of them matter for materials design. The paper's main argument is that defect-specific physical accuracy, not just average energy error, should be the test for these models; the text does not show how far this generalizes beyond diamond.
- **Background needed**: - Interatomic potential: a fast formula, learned from quantum-mechanical calculations, that gives atomic energies and forces in place of much costlier calculations.
- Foundation model: a general-purpose model pre-trained on many materials, which can be adapted (fine-tuned) to a specific system.
- Point defect: a local flaw in a crystal, such as a missing atom (vacancy) or a foreign atom; here substitutional nitrogen, which replaces a carbon atom.
- Off-center distortion: the atom shifts away from its ideal lattice site.
- Migration barrier: the energy hill an atom or defect must cross to move.
- Molecular dynamics: simulating how atoms move over time using the force model. · level: research-level

<details><summary>Original abstract</summary>

Defects govern the functionality of many materials, yet their subtle structural distortions and complex energy landscapes pose challenges for machine-learned interatomic potentials (MLIPs). Here, we construct a dataset of nitrogen-related defects in diamond and compare the performance of MLIPs trained from scratch with that of foundation models used both with and without fine-tuning. Going beyond conventional energy and force errors, we evaluate defect energetics, migration barriers, off-center distortions, and learned atomic representations. We find that fine-tuning does not yield accuracy gains over training from scratch when sufficient defect-specific data are available. Notably, MIRAP matches or surpasses well-established MLIPs in accuracy at a fraction of their computational cost, enabling long-timescale molecular dynamics simulations. The resulting simulations reveal thermally activated reorientation of substitutional nitrogen, as well as distinct defect mobilities that govern vacancy capture and defect recombination. Our findings establish physical fidelity as a critical criterion for defect modeling, demonstrating how accurate and efficient MLIPs bridge reliable defect energetics with long-timescale dynamics.

</details>

## Soft matter and polymers

### [Nonreciprocal travelling states lower dissipation in a thermodynamically consistent model of chemotactic active matter](https://arxiv.org/abs/2612.34792)
*Uddhav Venkatesh, Jaime Agudo-Canalejo* · `cond-mat.soft` · arXiv:2612.34792v1 · relevance 0.13

- **In one sentence**: A thermodynamically consistent continuum model of two catalytic enzyme species that convert substrate and product shows that the onset of travelling (drift) states in a nonreciprocal two-field theory lowers total entropy production, even though the coarse-grained informational entropy production of the enzyme fields rises.
- **In plain words**: This paper studies groups of active particles, here two enzyme types that convert a substrate into a product and back while fuelled by a chemical energy source. The authors build a model in which every flow and reaction obeys the laws of thermodynamics, then count the full energy cost of the activity. They find that when the enzymes begin to move together in travelling patterns, the total dissipated energy goes down, because the chemical cycle slows as the two enzymes separate.
- **Why it matters**: It suggests that the irreversibility seen in the coarse-grained fields can be a poor guide to the true thermodynamic cost of activity, which matters for interpreting "active" collective motion in both synthetic and biological systems. The text does not establish how far these conclusions carry beyond this specific model, so their generality is unclear.
- **Background needed**: - Active matter: systems whose components consume energy to move on their own, such as enzymes, bacteria or synthetic colloids.
- Entropy production: a measure of how much energy is dissipated as heat, and how irreversible a process is; it is always non-negative in a consistent model.
- Thermodynamic consistency: every flow and reaction respects energy conservation and detailed balance, so the model's energy bookkeeping is physically valid.
- Chemical potential difference (Δμ): the chemical energy per reaction that drives the catalytic cycle; here it is the sole source of activity.
- Nonreciprocal coupling: two species influence each other asymmetrically (A pushes B more than B pushes A), which can produce chasing and travelling waves.
- Drift bifurcation: a transition where a static pattern becomes a travelling one; the text describes it as a critical exceptional point.
- Onsager matrix and ideal mixing free energy: standard tools that set how fluxes respond to driving forces and how the mixture's free energy depends on concentrations.
- Continuum (coarse-grained) field theory: describes densities as smooth fields rather than individual particles. · level: research-level

<details><summary>Original abstract</summary>

Continuum theories of nonreciprocal active matter, such as the nonreciprocal Cahn-Hilliard model, are typically formulated phenomenologically, and their irreversibility can only be quantified through the informational entropy production of the coarse-grained fields. Here we introduce a fully thermodynamically consistent continuum model of two catalytically active species (enzymes) that interconvert a substrate and a product, with all transport fluxes following from an ideal mixing free energy and a symmetric Onsager matrix, and all reactions obeying local detailed balance with respect to a chemostatted fuel. The only source of activity is the chemical potential difference $\Delta\mu$ that drives catalysis. We show that, upon eliminating the substrate and product, the model reduces at long wavelengths to a nonreciprocal two-field theory whose instability criterion coincides with known minimal models of chemically interacting particles in an appropriate limit, and whose nonreciprocal coupling is proportional to $\tanh(\Delta\mu/2)$. Because the theory is fully thermodynamically consistent, we can compute the total entropy production, resolved in space and into transport and reaction contributions. We find that the drift bifurcation from static to travelling states, which is a critical exceptional point, systematically lowers the total dissipation. At the same bifurcation, the informational entropy production of the coarse-grained enzyme fields rises from zero but remains a negligible fraction of the total entropy production. The reduction in entropy production is of chemical origin: chase-and-run motion separates the two enzymes and slows the catalytic cycle that powers the system. Our work thus shows that irreversibility measured on the active fields and the true thermodynamic cost of activity can respond in opposite directions to the emergence of collective motion.

</details>

### [A Soft Mechanochromic Hydrogel Sensor for Space- and Time-Resolved Pressure Measurements](https://arxiv.org/abs/2612.33627)
*Matteo Milani, Milena Lama, Natan Janke et al.* · `cond-mat.soft` · arXiv:2612.33627v1 · relevance 0.12

- **In one sentence**: A soft, colour-changing hydrogel sandwiched between a glass slide and a PDMS membrane is calibrated to map spatially and temporally resolved pressure over a 5 x 5 cm active area, with a simple elastic model for tuning its resolution and pressure range.
- **In plain words**: The paper describes a flexible pad that changes colour when pressed, so a camera can show where and how hard something is touching it. The authors calibrated the colour against how much the gel is squeezed, then converted that into local pressure, covering pressures of about 1 to 8 kilopascals. They then show four uses: recognising the shape of a contact, watching a thick fluid being squeezed between plates, tracking a rotating ball, and mapping a finger sliding across the surface.
- **Why it matters**: Pressure sensors that are both soft and fast enough to follow motion are useful for measuring flowing materials and touch, which is the stated link to rheology, tribology and tactile sensing. The text reports a bandwidth of at least 100 Hz and millimetre-scale resolution, but it does not compare these figures with other sensors, so its standing relative to existing tools is not established here.
- **Background needed**: - Hydrogel: a water-swollen, squishy polymer network; here it changes colour under mechanical compression.
- PDMS: a soft, transparent silicone rubber used as the flexible outer membrane.
- Pressure in kilopascals (kPa): 1 kPa is roughly the pressure of a few centimetres of water column; 8 kPa is a gentle-to-firm press.
- Hyperspectral imaging: measuring light intensity across many wavelengths, not just red, green and blue, to get precise colour readings.
- Calibration: establishing the known relationship between the sensor's signal (colour) and the physical quantity (compression, then pressure).
- Rheology and tribology: the study of how materials flow and how surfaces rub against each other.
- Yield-stress fluid: a material that only flows once a minimum force is applied, like some pastes or gels. · level: intermediate

<details><summary>Original abstract</summary>

We present a deformable pressure sensor, resolved in space and time, based on a soft mechanochromic hydrogel. The sensor consists of three layers: a glass slide, the mechanochromic gel, and a PDMS membrane that encloses the gel. It has an active area of $5\times5$~cm$^2$, a pressure range of 1--8~kPa, a millimetric lateral resolution, and a temporal bandwidth of at least 100~Hz. A cross-validated calibration combining RGB imaging and hyperspectral microscopy maps the colour to the local compression of the gel and, through a mechanical calibration, to the local pressure within the gel. A simple elastic model rationalises the response of the device and provides design rules for tuning the spatial resolution and the accessible range of applied pressures through the mechanical properties of the two elastic layers. Finally, we demonstrate the versatility of the platform with four examples of possible use: shape recognition from the contact geometry, squeeze flow of a yield-stress fluid, trajectory tracking of a rotating sphere, and simultaneous mapping of contact position, contact area and normal pressure during the sliding of a human finger. These results establish the sensor as a metrological tool at the intersection of rheology, tribology and soft tactile sensing.

</details>

## AI for chemistry and materials

### [A unifying approach to generative denoising and classical and quantum annealing](https://arxiv.org/abs/2612.35169)
*Alfredo Fiorentino, Timo Reents, Filippo Montorsi et al.* · `cond-mat.mtrl-sci` · arXiv:2612.35169v1 · relevance 0.26

- **In one sentence**: The paper proposes a unified adiabatic (slow-evolution) framework linking simulated and quantum annealing with score-based generative denoising, and compares the force fields that drive these searches for low-energy atomic configurations, illustrated on silicon recrystallization.
- **In plain words**: Materials scientists often need to find the most stable arrangement of atoms under given conditions, and several computer search methods exist for this, each with different strengths. This paper argues that several of these methods share a common mathematical structure, which lets their settings be compared and tuned more systematically. The authors use silicon recrystallization as a hard test case, examining how rugged the search landscapes are and how easily the search moves through them.
- **Why it matters**: Choosing and tuning search strategies for atomic structures is a practical bottleneck in materials design, so a common framework could guide better schedules and method choices. The text does not report specific performance gains, so its practical payoff is still to be shown.
- **Background needed**: - Annealing: a search method that slowly lowers a "temperature" or other control knob so a system settles into a low-energy state, borrowed from metallurgy.
- Simulated annealing: random thermal jiggling that is gradually cooled.
- Quantum annealing: a similar search that uses quantum effects (tunnelling through barriers) rather than heat.
- Denoising generative models: AI models that learn to turn random noise into realistic data by following a learned "score" (a direction pointing toward likely configurations).
- Fokker–Planck equation: a standard equation describing how random motion of a system spreads over time; the paper maps it onto a quantum-style evolution.
- Potential energy surface / force field: the landscape of energy over atomic positions, whose slopes push atoms around.
- Machine-learning interatomic potential: a learned model that estimates the energy of an atomic arrangement quickly. · level: research-level
- Matched keywords: force field, interatomic potential

<details><summary>Original abstract</summary>

Finding the optimal atomic configuration under given thermodynamic or chemical conditions is a central challenge in materials science. A wide range of approaches has been proposed for this task, from simulated and quantum annealing to score-based denoising with generative models. However, no method is considered universally optimal, and systematic comparisons are often lacking, limiting our ability to understand, select, and improve these strategies. In this work, we propose a unifying perspective on annealing and denoising methods through a twofold analysis. First, we highlight their common adiabatic structure by using the mapping between the Fokker--Planck equation and an imaginary-time quantum evolution, whose Hamiltonian depends on the control parameter of each method. This unified adiabatic framework allows us to identify qualitative differences between the methods and to design more efficient control-parameter schedules for illustrative problems. Second, we analyze the properties of the force field driving the optimization. Simulated annealing, quantum annealing, and simulated quantum annealing rely on the Born--Oppenheimer potential, whereas score-based generative models are driven by the score, a data-dependent pseudo-force field. Taking silicon recrystallization as a challenging test case, we characterize the ruggedness of the score field and of a machine-learning interatomic potential through an analysis of local minima and diffusivity. This twofold analysis paves the way toward systematic improvements of control-parameter schedules and toward an informed choice of the most suitable landscape.

</details>

### [BindSeed: an agentic cross-species molecular-surface seed platform for de novo protein binder design](https://arxiv.org/abs/2612.31412)
*Fukang Ge, Linjie Zhang, Danyang Chen et al.* · `q-bio.BM` · arXiv:2612.31412v1 · relevance 0.26

- **In one sentence**: BindSeed is a cross-species library of reusable molecular-surface seeds (from human, mouse, cat and dog proteins) plus an agentic software platform that automates MaSIF-based de novo protein binder design, with computational benchmarks and experimental screening reported against TrkA.
- **In plain words**: The paper describes a shared resource that helps researchers design new proteins that stick to a chosen target protein, by starting from the shape and chemical "fingerprint" of the target's surface. The authors built a catalogue of about 72,000 protein structures and nearly 400,000 helix fragments, and an automated software agent that runs the whole workflow from preparing the target to reviewing results. In their tests, the computer-generated designs were screened in the lab, with 71 of 90 candidates binding their target and four TrkA binders showing submicromolar affinity.
- **Why it matters**: Making surface-guided binder design easier to run at scale could lower the barrier for labs without deep software expertise, which matters for drug and tool development. The text reports benchmarks against one comparison method and a single experimental target, so how well the gains generalize beyond these sites is not yet clear.
- **Background needed**: - A protein binder is a designed protein that attaches tightly to a specific target protein.
- The molecular surface is the outer shape and chemical character of a protein that determines what it can grip.
- MaSIF is a earlier computer method that represents protein surfaces as fingerprints; "seeds" are reusable surface patches used as starting points for design.
- RFdiffusion3 is a recent AI tool that generates protein backbone structures; "scaffolding" means building a new protein around a fixed motif.
- Submicromolar affinity means the binder grips its target at a concentration below one micromole, a common sign of useful binding strength.
- Benchmarks here are computed scores (neural-network and energy-based) on predicted structures, not measured lab results, except for the screening step. · level: research-level
- Matched keywords: molecular, protein

<details><summary>Original abstract</summary>

Protein molecular surfaces encode determinants of molecular recognition, but MaSIF-seed-based binder design remains difficult to deploy at scale. We present BindSeed, a cross-species resource of reusable molecular-surface seeds for surface- fingerprint-guided protein binder design. The resource contains 71,994 protein structures and 397,654 {\alpha}-helical fragments from human, mouse, cat and dog. In a paired seed benchmark, BindSeed produced higher neural-network and descriptor scores than SURFACE-Bind at 14 of 15 and 13 of 15 matched sites, respectively. Conventional BindSeed-supported grafting produced larger pre- dicted buried interfaces at 10 of 15 sites than standalone RFdiffusion3 (RFD3), whereas retaining BindSeed seeds as motifs for RFD3 scaffolding yielded more favorable interface energies at 12 of 15 sites and larger buried interfaces at 11 of 15 sites. Experimental screening detected expression for 90 of 90 candidates and tar- get binding for 71 of 90 candidates, with submicromolar affinities for four selected TrkA binders. Second, an agentic platform automates end-to-end use of MaSIF- derived seeds, from target preparation and surface mapping through retrieval, generation, evaluation and traceable review, to reduce the learning and software- setup burden for users. BindSeed therefore provides a reusable seed resource that connects surface-guided design with automated execution and experimental evaluation

</details>

## Biochemistry

### [CYP4F2*3 (V433M) Polymorphism Impacts Benzalkonium Chloride Metabolism in an Alkyl Chain Length-Dependent Manner](https://www.biorxiv.org/content/10.64898/2026.12.14.774034v1)
*Zhu, L.; Seguin, R. P.; Alade, N. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.14.774034 v1 · relevance 0.12

- **In one sentence**: In pooled human liver microsomes from donors with different CYP4F2*3 genotypes, the V433M variant reduced liver-enzyme clearance of C16-benzalkonium chloride more than C12, with a compensatory rise in (ω-1)-oxidation for C16 and a partial role for CYP2D6 shown by quinidine inhibition.
- **In plain words**: Benzalkonium chlorides are common disinfectant and preservative chemicals that people are widely exposed to. This study asked whether a common genetic variant in a liver enzyme, CYP4F2*3, changes how the body breaks these chemicals down. Using liver preparations from donors grouped by genotype, the researchers found the variant slowed breakdown of the longer-chain form (C16) much more than the shorter one (C12).
- **Why it matters**: It suggests that people's genes may cause differences in how quickly they clear these widely used chemicals, which could matter for exposure and toxicity. The text does not measure actual human exposure or health outcomes, so the practical significance for people is still uncertain.
- **Background needed**: - Benzalkonium chlorides (BACs): quaternary ammonium disinfectants and preservatives found in many products.
- Cytochrome P450 (CYP) enzymes: liver proteins that chemically modify foreign compounds so the body can clear them.
- Omega (ω) and omega-1 (ω-1) oxidation: adding an oxygen-containing group at the end or second-to-last carbon of a chain, which makes the molecule easier to eliminate.
- Genetic variant (CYP4F2*3, V433M): a single-letter change in the gene that swaps one amino acid (valine to methionine) at position 433; it is common and is already known to reduce breakdown of vitamin K.
- Human liver microsomes (HLM): fragments of liver cells used in the lab to study drug metabolism; here pooled from 10 donors per genotype group.
- Quinidine: a drug used as a chemical probe to block CYP2D6, to estimate its contribution.
- Microsomal depletion: the fraction of the parent chemical that disappears over time during incubation. · level: research-level

<details><summary>Original abstract</summary>

Benzalkonium chlorides (BACs) are a class of quaternary ammonium compounds widely used as disinfectants and preservatives with widespread human exposure and documented toxicities. BACs are cleared primarily by hepatic cytochrome P450 (CYP)-mediated {omega}-hydroxylation by CYP4F2 and CYP4F11, and by ({omega}-1)-hydroxylation by CYP2D6 and CYP4F12, with CYP4F2 contributing more to the metabolism of longer-chain BACs. Genetic polymorphisms in these enzymes may therefore contribute to interindividual variability in BAC clearance. The common CYP4F2*3 (V433M, rs2108622) variant reduces the metabolism of other CYP4F2 substrates such as vitamin K, but its effect on BAC metabolism has not been investigated. In this study, we used genotyped human liver microsomes (HLM) pooled from 10 donors each of CYP4F2*1/*1, *1/*3, and *3/*3 to evaluate the metabolism of C12- and C16-BAC, and used quinidine to assess the contribution of CYP2D6. CYP4F2 protein abundance was significantly reduced only in *3/*3 HLM (23% of *1/*1), whereas CYP4F11 abundance was not significantly changed. Parent C16-BAC depletion was significantly reduced in *3/*3 HLM (65.9% remaining vs 29.2% in *1/*1), but C12-BAC depletion was not significantly affected. Total {omega}-oxidation was lower in *3/*3 HLM for both BACs, with a larger decrease for C16-BAC. A compensatory increase in ({omega}-1)-oxidation was found for C16-BAC in an allele-dependent manner, but not for C12-BAC. Quinidine inhibited ({omega}-1)-oxidation of both chain lengths without affecting {omega}-oxidation, with a greater effect on C12-BAC than C16-BAC. These findings indicate that the CYP4F2*3 allele reduces BAC metabolism in a chain-length-dependent manner, with a larger impact on the clearance of longer-chain BACs.

</details>

### [AGPAT3 Deficiency Accelerates Carbon Tetrachloride-Induced Acute Liver Injury and Attenuates CHOP Induction in Mice](https://www.biorxiv.org/content/10.64898/2026.12.13.772127v1)
*Iizuka, Y.; Kurosaki, Y.; Yasuda, S. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.13.772127 v1 · relevance 0.07

- **In one sentence**: In mice lacking the enzyme AGPAT3, carbon tetrachloride caused earlier and worse acute liver injury with more lipid peroxidation and cell death, yet the stress marker CHOP was less induced in liver and kidney.
- **In plain words**: This study looks at how well mice cope with a toxic chemical that damages the liver. The researchers compared normal mice with mice missing a gene called AGPAT3, which helps build certain fats containing DHA, an omega-3 fat that is easily damaged by oxidation. Mice without AGPAT3 were more likely to die, lost more weight, and showed earlier and larger signs of liver damage, but a cellular stress marker called CHOP rose less than in normal mice.
- **Why it matters**: It suggests that the fat-building enzyme AGPAT3 affects how tissues resist chemical injury, and that liver damage severity and the CHOP stress response can come apart. The text reports only this mouse model and a single toxin, so the wider relevance to human liver disease is uncertain.
- **Background needed**: - AGPAT3 is an enzyme that helps assemble phospholipids, the fats that form cell membranes.
- DHA is a highly unsaturated omega-3 fatty acid; its many double bonds make it prone to lipid peroxidation, a chain reaction of fat oxidation that damages cells.
- Carbon tetrachloride (CCl4) is a toxic chemical widely used in experiments to induce acute liver injury in animals.
- Liver injury is measured with blood enzymes (ALT, AST, LDH) and bilirubin; 4-HNE is a marker of lipid peroxidation; TUNEL staining marks dying cells.
- CHOP is a protein produced under endoplasmic reticulum stress, a cellular stress response to misfolded proteins.
- NGAL is a marker of kidney injury.
- Knockout (KO) mice are genetically engineered to lack a specific gene. · level: intermediate

<details><summary>Original abstract</summary>

1-Acylglycerol-3-phosphate O-acyltransferase 3 (AGPAT3) contributes to the biosynthesis of phospholipids containing docosahexaenoic acid (DHA), a highly unsaturated fatty acid susceptible to lipid peroxidation. However, the impact of AGPAT3 deficiency on susceptibility to chemically induced liver injury remains unclear. Here, we investigated carbon tetrachloride (CCl4)-induced acute liver injury in wild-type (WT) and AGPAT3 knockout (KO) mice. AGPAT3 KO mice exhibited increased mortality and greater body weight loss following CCl4 administration. Serum alanine aminotransferase, aspartate aminotransferase, and lactate dehydrogenase levels increased earlier in AGPAT3 KO mice than in WT mice, accompanied by elevated bilirubin levels and reduced blood glucose concentrations. Hepatic lipid peroxidation, as assessed by 4-hydroxynonenal (4-HNE) accumulation, was enhanced in AGPAT3 KO mice. Furthermore, AGPAT3 KO mice exhibited increased numbers of TUNEL-positive cells, although marked differences in overall histological appearance were not evident on hematoxylin and eosin staining. Notably, despite exacerbated liver injury, the induction of CCAAT/enhancer-binding protein homologous protein (CHOP) was markedly attenuated at both the mRNA and protein levels in AGPAT3 KO mice. Attenuated CHOP induction was also observed in the kidney, accompanied by increased expression of the renal injury marker neutrophil gelatinase-associated lipocalin (NGAL). These findings suggest that AGPAT3 plays an important role in susceptibility to chemically induced tissue injury and the associated cellular stress responses, highlighting a dissociation between the severity of liver injury and CHOP induction in AGPAT3-deficient mice.

</details>

## Pharmacology and drug discovery

### [Stability, biodistribution, pharmacokinetic and pharmacodynamic properties of pain-relieving peptide mambalgin-1 and a stabilized variant](https://www.biorxiv.org/content/10.64898/2026.12.19.775418v1)
*Tonali, N.; Salinas, M.; Keck, M. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.19.775418 v1 · relevance 0.04

- **In one sentence**: Study of the stability, blood kinetics, tissue distribution, analgesic activity and short-term rat toxicity of the snake-venom peptide mambalgin-1 and a chemically stabilized analog (Mamb1-Stab) that blocks acid-sensing ion channels.
- **In plain words**: Mambalgin-1 is a small peptide from snake venom that relieves pain in rodents without acting on opioid receptors. The natural peptide breaks down quickly in blood serum, so this work made a modified version that lasts much longer, and tested how it moves through the body, how well it relieves pain in mice, and whether it is tolerated in rats. The modified version worked about as well as the original against the target channels and in two mouse pain models, and it was well tolerated at a dose about 50 times the active one.
- **Why it matters**: A pain reliever that does not rely on opioids and is not expected to reach the brain or spinal cord could matter for pain conditions where opioids are a problem, but the text only reports work in rodents and short-term rat dosing, so any relevance to human pain is still untested. The stability and distribution findings are the practical contribution for anyone developing peptide drugs.
- **Background needed**: - Peptide: a short chain of amino acids, here a small toxin-derived molecule.
- Acid-sensing ion channels (ASICs): proteins in nerve cells that open when tissue becomes acidic, such as during inflammation, and help signal pain.
- Opioid-independent: works through a different route than morphine-like drugs.
- Serum stability: how long a molecule survives in blood before enzymes break it down.
- Modifications used: C-terminal amidation (capping the end of the chain) and swapping one amino acid for its mirror-image form (D-alanine), both of which make enzymes less likely to cut the peptide.
- IC50: the concentration needed to block half of a target's activity; similar values mean similar potency.
- Pharmacokinetics and biodistribution: how a drug is absorbed, cleared and where it accumulates in the body, tracked here with radioactive labels.
- Pain models: inflammatory pain and chronic nerve-injury pain (CCI, chronic constriction injury) in mice.
- Non-GLP toxicity study: an exploratory safety test in rats that does not follow formal regulatory good-laboratory-practice standards. · level: intermediate

<details><summary>Original abstract</summary>

Mambalgins (Mamb) are snake three-finger toxins acting as pain-relieving peptides in rodents mostly through an opioid-independent pathway involving the specific inhibition of a set of Acid-Sensing Ion Channels (ASICs) widely expressed throughout the pain pathways (ASIC1a- and ASIC1b-containing channels). We investigate here the properties of the Mamb1 isoform and an analog. Mamb1 was quickly degraded in the serum (almost undetectable after 4h) under the combined effect of carboxypeptidases and trypsin-like activities. We produced a stabilized analog (Mamb1-Stab) incorporating two modifications, a C-terminal amidation and substitution of Asn29 with D-alanine, displaying no detectable degradation in human serum after up to 48h. Mamb1-Stab and Mamb1 inhibit ASICs with almost similar IC50 values. PK and biodistribution analysis of radiolabeled forms showed that Mamb1-Stab exhibited higher early circulating radioactivity than Mamb1 up to 10 min after i.v. administration, and that following exit from the blood compartment 20 min after injection, more radioactivity is found associated with various organs but none in brain and spinal cord. The Mamb1-Stab analog retains the analgesic potency of Mamb1 in two mouse pain models (inflammatory and neuropathic), with a longer lasting effect in the CCI model of neuropathic pain. In a non-GLP toxicity study in rats, Mamb1-Stab is well tolerated when administered i.v. daily for 7 consecutive days at approximately 50 fold the pharmacologically active dose. Together, the Mamb1-Stab serum stability, its early blood kinetics, its biodistribution, its GOF in a chronic pain model, and its lack of apparent toxicity make this peptide analog of Mamb1 of interest in pathophysiological situations involving ASICs.

</details>

## Computational and systems biology

### [The ubiquity of paradoxical regulation due to retroactivity](https://www.biorxiv.org/content/10.64898/2026.12.18.775398v1)
*Del Vecchio, D.; Sontag, E. D.* · `systems biology` · bioRxiv doi:10.64898/2026.12.18.775398 v1 · relevance 0.09

- **In one sentence**: A general input-output framework from dynamical systems theory explains how binding of downstream targets to upstream molecules (retroactivity) produces a load-dependent flux that alters upstream dynamics and unifies several paradoxical gene-regulation and signaling behaviors.
- **In plain words**: Cells often wire biological circuits together as if each module passes a signal to the next without affecting it. This paper argues that downstream molecules can grab onto upstream ones, loading them and changing how the upstream part behaves, which the authors call retroactivity. They develop a general framework that accounts for several odd-looking effects, such as thresholds, delays, weakened switch-like responses, and reversed regulation, as all arising from this same binding load.
- **Why it matters**: The framework gives a single criterion for when biological modules can be treated as independent and when their behavior depends on context, which matters for interpreting natural systems and for designing synthetic circuits. The text itself does not report experimental validation or quantitative tests, so the strength of the unifying claim rests on the theory as described.
- **Background needed**: - Gene regulation: genes are switched on or off by proteins (transcription factors) that bind DNA; signal transduction: chains of protein modifications relay signals inside cells.
- Modularity: the idea that parts of a circuit can be analyzed separately and connected like building blocks.
- Retroactivity: the effect of a downstream component binding and sequestering molecules from an upstream component, changing the upstream behavior.
- Ultrasensitivity: a steep, switch-like response to an input; "reduced ultrasensitivity" means this steepness is weakened.
- Squelching: when a shared molecule is soaked up by one target, disrupting other targets that need it.
- Dynamical systems theory: mathematics describing how quantities change over time. · level: research-level

<details><summary>Original abstract</summary>

Biological regulatory networks are often viewed as interconnected modules, in which the output of one module serves as the input to another. This view implicitly assumes that connections to downstream modules do not alter upstream dynamics. In biochemical systems, however, downstream targets bind upstream molecules, thereby imposing a load on the upstream system, a phenomenon known as retroactivity. Here, we develop a general input-output framework based on dynamical systems theory to describe retroactivity and unify a broad range of seemingly disparate and sometimes paradoxical behaviors in gene regulation and signal transduction. These include thresholding, delays in regulatory responses, reduced ultrasensitivity in signaling cascades, reversal of the sign of transcriptional regulation, squelching and auto-squelching in gene regulation, and scaffolding. The framework identifies a common underlying mechanism: binding interactions between upstream outputs and downstream targets generate a retroactivity signal, S, a reaction flux that alters upstream dynamics. Conventional regulatory behavior is recovered when this flux is negligible, which occurs when downstream targets bind only a small fraction of the upstream species, either because these species are at relatively higher abundance compared to the targets or because binding is weak. Thus, the framework provides a systematic basis for determining when biological modules can be treated as independent and when instead their behavior depends on context. More broadly, it offers a unified perspective for understanding unexpected behaviors in natural systems and for guiding the design of biomolecular systems with predictable modularity.

</details>

### [Decoding context-dependent regulatory landscapes across cells, tissues and species](https://www.biorxiv.org/content/10.64898/2026.12.21.775554v1)
*Zeng, Z.; Song, X.; Wang, M. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.21.775554 v1 · relevance 0.07

- **In one sentence**: Introduces the Epione toolkit and the ACESO sequence model, which predict chromatin accessibility and variant effects in cells where only RNA was measured, trained on about 2 million nuclei from 19 fetal and adult organs.
- **In plain words**: The paper asks how one genetic variant can affect different cell types in a developing body. Many measurements tell us which DNA regions are open for gene switching in a cell (chromatin accessibility), but this is often unavailable when only RNA has been measured. The authors built a software toolkit and a model, ACESO, that learns cell states from open-chromatin data and then predicts them from RNA alone.
- **Why it matters**: The approach aims to let researchers estimate how variants act in cell types where the usual regulatory data are missing, which could help link disease-associated variants to specific tissue compartments. The text reports applications to a human fetal heart and mouse embryos, but it does not show how well the predictions hold up against independent experimental validation, so its practical value remains to be judged.
- **Background needed**: - Chromatin accessibility: which stretches of DNA are physically open and available for gene regulation, usually measured per cell with single-cell assays.
- RNA profiling (single-cell RNA-seq): measures which genes are active in each cell; cheaper and more common than accessibility data.
- eQTL (expression quantitative trait locus): a genetic variant associated with how much a nearby gene is expressed.
- Sequence model: a machine-learning model that reads DNA sequence to predict regulatory activity.
- Single-cell data are sparse, meaning many gene or region readings are zero or missing, which makes inference harder.
- Trait-associated variants: genetic variants linked to disease or traits in genome studies. · level: research-level

<details><summary>Original abstract</summary>

How does the same genetic variant affect different cells in a developing organism? Answering this requires inferring chromatin accessibility in cells where only RNA has been measured. Here we introduce Epione (https://github.com/aristoteleo/epione), which unifies and extends 24 chromatin tools and introduces eight methods for sparse single-cell data, and ACESO, a sequence model that learns cell states from chromatin and infers them from RNA. Trained on 2,038,905 nuclei from 19 fetal and adult organs, ACESO predicts variant effects from RNA profiles. Across 228,635 imaged cells of a human fetal heart, predicted eQTL responses recapitulated cardiac anatomy and localized trait-associated variants to distinct compartments. ACESO mapped regulatory elements across mouse embryos, predicted accessibility along continuous endothelial states, and revealed that conserved lineage programs cannot guarantee conserved variant effects, driven by local sequence context. Together, Epione and ACESO provide Virtual Embryos and Tissues with a predictive regulatory layer beyond measured chromatin accessibility.

</details>

## Neuroscience

### [Entorhinal mutant tau expression disrupts synaptic connectivity and plasticity-dependent hippocampal spatial coding](https://www.biorxiv.org/content/10.64898/2026.12.18.775364v1)
*Wong, T. A.; Nickerson, E. W.; Welz, L. A. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.18.775364 v1 · relevance 0.06

- **In one sentence**: Cre-dependent viral expression of humanized wild-type or P301L mutant tau in mouse medial entorhinal layer III neurons shows that mutant tau weakens their synapses onto CA1 distal tuft dendrites, reduces place-cell coding, and uncouples Ca2+ events from behavioral timescale plasticity.</one_liner>
<parameter name="plain">This study looks at how a harmful form of the tau protein, which is involved in Alzheimer's disease, affects one specific brain pathway that helps build maps of location in the hippocampus. The researchers produced the tau variants only in the cells of one input pathway in mice, and compared a disease-linked mutant form against a normal form. They found that the mutant form led to lost connections on the target cells, fewer and less reliable location-coding cells, weaker learning of a fixed reward spot, and fewer of the brain events that normally form new place fields.
- **Why it matters**: Early tau damage in Alzheimer's is thought to hit this entorhinal-to-hippocampus circuit first, and the paper ties a specific synaptic and plasticity mechanism to memory-related coding deficits. Because the text is an abstract-level summary, the size of the effects and the strength of the mechanistic links are not shown here and should be checked in the full paper.</why>
<parameter name="background">- Hippocampus CA1 place cells: neurons that fire when an animal is in a particular location; they form the brain's spatial map.
- Entorhinal cortex layer III (MECIII): an input region that sends signals to CA1, especially to the far ends (distal tuft dendrites) of CA1 cells.
- Tau: a protein that normally stabilizes the internal scaffolding of neurons; in disease it misfolds and harms cells. P301L is a known disease-linked mutation.
- Behavioral timescale synaptic plasticity (BTSP): a learning process in which a single brief event strengthens connections quickly enough to create a new place field.
- Spine synapses: small protrusions on dendrites where most excitatory connections sit.
- Proteomics: measuring which proteins are present or bound together, here in subcellular compartments.
- Calcium (Ca2+) events: electrical-chemical signals in neurons used as a readout of activity.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Synaptic input from layer III of the medial entorhinal cortex (MECIII) shapes CA1 place codes by driving behavioral timescale synaptic plasticity (BTSP), and this circuit is among the earliest and most severely affected by tau pathology in Alzheimer's disease (AD). Transgenic models expressing mutant tau show hippocampal synapse loss and impaired spatial cognition, but they lack genetically matched controls and cannot isolate cell-type-specific circuit mechanisms. Here, we used Cre-dependent viral strategies to express humanized wild-type tau (hTauWT) or P301L mutant tau (hTauP301L) exclusively in mouse MECIII neurons. Relative to hTauWT, subcellular proteomics showed that hTauP301L preferentially interacted with axonal actin-binding proteins and modulators of actin network dynamics. Although the MECIII axonal innervation of CA1 appeared unchanged, postsynaptic CA1 pyramidal cells lost spine synapses selectively at MECIII target sites on their distal tuft dendrites. Consistent with this disconnection, hTauP301L reduced the proportion, spatial information content, and within-session reliability of CA1 place cells and impaired goal-directed learning of a fixed reward location. Putative BTSP events underlying place field formation were less frequent, and high-amplitude Ca2+ events were less often followed by a new place field, indicating weaker coupling of these events to plasticity. Because our viral approach produced no detectable transcellular tau propagation, our results suggest that mutant tau impairs computations across microcircuit components by uncoupling neural activity from plasticity during goal-directed behaviors.

</details>

### [Interpretable and reusable dynamics emerge through sequence learning](https://www.biorxiv.org/content/10.64898/2026.12.18.775305v1)
*Ivan, M.-I.; Giannakakis, E.; Wert-Carvajal, C. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.18.775305 v1 · relevance 0.06

- **In one sentence**: A recurrent neural network trained to generate structured symbol sequences develops interpretable, reusable internal dynamics, including count-dependent trajectories and partial separation of abstract role structure from symbol identity, and these dynamics transfer to new symbols and to looped training.
- **In plain words**: The paper asks whether a neural network that learns to produce ordered sequences of items builds internal activity patterns that reflect the sequence's structure, rather than simply memorising input-output pairs. The authors report that it does: the network's internal activity tracks position and repetition counts, and the learned patterns can be reused when a second sequence with new symbols is learned or when the same sequence is generated in a loop. The summary text is brief and does not give the full experimental details.
- **Why it matters**: Neural recordings from animals increasingly show activity that seems to encode compositional structure, so a model showing how such structure can arise from learning alone may help interpret those recordings. How far the model's results generalise beyond this setup is not clear from the summary.
- **Background needed**: - Recurrent neural network: a network whose units feed back into themselves, so its activity over time acts as a kind of memory.
- Neural dynamics: how the pattern of activity across many units changes over time; often studied as trajectories through a high-dimensional space.
- Compositional structure: combining reusable parts (symbols, segments) into new ordered sequences.
- Ordinal position: where an item sits in an order (first, second, third).
- Frozen connectivity: keeping the network's learned wiring fixed while training something else on top of it, to test reuse.
- Abstract role vs. symbol identity: the 'slot' an item plays in a pattern versus which specific item fills it. · level: research-level

<details><summary>Original abstract</summary>

Flexible behaviour relies on the ability to reuse familiar elements and combine them into new structured sequences. Neural recordings increasingly reveal representations of such compositional structure, but how these representations arise through learning and to what extent they can be flexibly reused remain unclear. Here, we ask whether such structure can emerge in a recurrent network as it learns to generate structured sequences. A recurrent network could in principle learn the sequences by memorising input-output mappings or exploiting task-specific shortcuts. Instead, we find that the network develops smooth count-dependent trajectories, phase-selective activity, ordinal-position modulation within repeated segments, and partial separation between abstract role structure and symbol identity. We then show that these learned dynamics are reusable across symbol content and time. Pretraining on a set of symbols facilitates learning a second, simultaneous sequence with new symbols, even with frozen recurrent connectivity, while similar recurrent dynamics reappear across successive cycles when the network is trained to generate the same sequence in a loop. Together, these results suggest that the task itself can give rise to structured, reusable neural dynamics without explicit supervision of the underlying internal computations.

</details>

## Genetics and genomics

### [Nanalogue-chat: executable natural-language specifications for genomics analysis](https://www.biorxiv.org/content/10.64898/2026.12.18.775236v1)
*Thiyagarajan, S.; Nieduszynski, C.* · `genomics` · bioRxiv doi:10.64898/2026.12.18.775236 v1 · relevance 0.08

- **In one sentence**: Nanalogue-chat is a tool that turns plain-English requests into sandboxed programs built from approved genomic operations, demonstrated on spliced-transcript coverage, chromatin architecture and DNA replication dynamics, with both frontier and small local language models.
- **In plain words**: Scientists often have loose, exploratory questions about genetic data that do not fit any ready-made software package. This paper describes a system where a person writes the question in everyday language, and a language model writes a small program that runs locally using approved data-handling steps. The authors report demonstrations on three kinds of analysis and say a much smaller, cheaper open model that runs on the user's own machine can do this too.
- **Why it matters**: It offers a way to explore genomic data without first learning or building specialised tools, and it keeps the code and conversation records so the work can be checked. The text does not report accuracy or how often the generated programs were correct, so its reliability is not yet clear from this summary alone.
- **Background needed**: - Genomics: the study of an organism's full set of DNA and how it is read and used.
- Spliced transcripts: RNA copies of genes in which non-coding pieces are cut out before the message is used; coverage means how many reads map to each part.
- Chromatin architecture: how DNA is packed around proteins inside the cell nucleus, which affects which genes are active.
- DNA replication dynamics: how and when a cell copies its DNA.
- Large language model: an AI system that generates text or code from written instructions; "open-weight" means its trained parameters are publicly available.
- Sandbox: a restricted environment that limits what generated code can access or do. · level: intermediate

<details><summary>Original abstract</summary>

Genomics exploration often begins with questions too tentative for dedicated tools. Nanalogue-chat translates natural-language specifications into programs combining approved genomic and file-processing operations. Programs run locally in a restricted sandbox; code and conversations are preserved. We demonstrate analyses of spliced-transcript coverage, chromatin architecture and DNA replication dynamics. With frontier models and a ~100-fold smaller, cheaper open-weight large language model, also run locally, nanalogue-chat analyses data without invoking purpose-built software.

</details>

### [A catalog of genetic variation in the MHC region obtained by whole-genome sequencing of public datasets](https://www.biorxiv.org/content/10.64898/2026.12.17.773841v1)
*Andrade, H. S.; Silva, N. S. B.; Marostica, A. S. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.17.773841 v1 · relevance 0.08

- **In one sentence**: A resource paper reporting phased SNP and InDel variants across 3.45 Mb of the MHC region, with up-to-4-field HLA allele calls for 16 genes, derived from whole-genome sequencing of 5,352 individuals in public and cohort datasets, with variants given in GRCh38 coordinates.
- **In plain words**: Scientists built a public catalog of genetic variation in the MHC, a dense stretch of human chromosome 6 that carries immune-system genes such as HLA. They reanalyzed genome sequencing data from about 5,000 people from several populations, producing detailed immune gene type calls and the stretches of DNA that tend to be inherited together. The authors report that comparisons with independent HLA typing and long-read sequencing supported the accuracy of the calls.
- **Why it matters**: The MHC region is strongly linked to immune function and to many diseases, but its variation is hard to study alongside the rest of the genome. A resource that puts HLA types and nearby variants on one coordinate system could help researchers with imputation, evolutionary studies and disease association work across diverse populations, though the text does not show its impact on any specific disease finding.
- **Background needed**: - MHC (major histocompatibility complex): a gene-dense region on chromosome 6 involved in immune recognition and transplant matching.
- HLA (human leukocyte antigen) genes: the most variable MHC genes; "4-field resolution" means allele types specified to the level of the actual DNA sequence, not just protein-level groups.
- SNP / InDel: single-letter DNA differences and short insertions or deletions.
- Phasing: working out which variants sit on the same copy of a chromosome (a haplotype).
- Imputation: predicting unmeasured genetic variants from known ones, often used in genome-wide studies.
- Whole-genome sequencing and long-read sequencing: methods for reading the full genome; long reads are used here as an independent check.
- GRCh38: the standard human reference genome build that coordinates refer to. · level: research-level

<details><summary>Original abstract</summary>

Understanding the genetic architecture and evolutionary history of the MHC region requires investigating HLA alleles within their broader genomic context. However, most available genomic resources do not integrate high-resolution HLA allele calls with phased genetic variation across the MHC. Here, we generated a genomic resource that combines genetic variants, high-resolution HLA alleles calls, and extended MHC haplotypes across diverse human populations. To do so, we analyzed whole-genome sequencing data from 5,352 individuals from the 1000 Genomes Project, the Human Genome Diversity Project, and the Brazilian SABE cohort using a computational pipeline that first remapped reads with hla-mapper to minimize alignment bias, followed by variant calling, read-aware and probabilistic haplotype phasing, and HLA allele reconstruction. The resulting dataset comprises phased SNPs and InDels spanning 3.45 Mb of the MHC, along with allele calls at up to 4-field resolution for 16 classical and non-classical HLA and non-HLA genes within the MHC. All genetic variants are presented using the same coordinates as the GRCh38 reference genome, enabling the integration of MHC variation into genome-wide analyses. Comparisons with independent HLA typing and long-read sequencing datasets supported the accuracy of HLA allele calls and extended MHC haplotypes. We demonstrate the potential of this resource by exploring the relationships between HLA diversity, demographic history, genetic ancestry, and extended haplotype structure. By integrating multiple levels of variation within a common genomic framework, this resource opens new opportunities to investigate MHC diversity and evolution, develop HLA imputation strategies, and interpret disease associations across diverse populations.

</details>

## Cell and molecular biology

### [Characterizing transcriptome dynamics during human iPSC-derived megakaryocyte maturation with g-PRISM: a simple and versatile framework](https://www.biorxiv.org/content/10.64898/2026.12.18.774546v1)
*Maehashi, T.; Kawai, Y.; Chen, S. J. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.18.774546 v1 · relevance 0.14

- **In one sentence**: g-PRISM is a statistical framework that builds a principal-component maturation axis, models each gene's expression kinetics along it, and summarizes genes in a Global Dynamics Map, tested on iPSC-derived megakaryocyte scRNA-seq and published cardiomyocyte bulk RNA-seq data.
- **In plain words**: Cells grown in the lab from stem cells gradually mature, and their gene activity changes across thousands of genes over time. This paper describes a computational tool, g-PRISM, that tracks these changes along a single maturation path and sorts genes by how they change. The authors used it on lab-grown platelet-precursor cells over 3 days and on heart muscle cells over 60 days, and report that it recovered known marker patterns and suggested additional candidate genes.
- **Why it matters**: Many maturation studies involve thousands of genes, and a method that flags a short list of candidate key genes could help researchers choose what to test next. The text reports reproducing a previous cardiomyocyte study's findings, but it does not show that the candidate genes have been validated experimentally, so their biological importance remains to be tested.
- **Background needed**: - Stem cells can be coaxed to become specialized cells (here, megakaryocytes, the platelet-producing cells, and cardiomyocytes, heart muscle cells).
- Transcriptome: the full set of gene activity readouts (RNA levels) in a cell or sample.
- Single-cell RNA sequencing (scRNA-seq) measures gene activity in individual cells; bulk RNA sequencing averages over many cells.
- Principal component analysis: a standard way to compress many measurements into a few main axes of variation; here used as a "maturation axis".
- Trajectory inference: methods that order cells along a developmental path; most target branching paths, whereas this work targets mostly linear maturation.
- Gene kinetics: how a gene's activity rises, falls, or stays flat as cells progress along the path. · level: research-level

<details><summary>Original abstract</summary>

MOTIVATION Cellular maturation is a dynamic process in which coordinated changes across thousands of genes progressively reshape cell state and function. Yet how these transcriptome-wide programs unfold along maturation trajectories remains incompletely characterized. Most existing trajectory inference methods were developed to reconstruct branching paths of cell differentiation and are not optimized for essentially linear maturation processes. More importantly, it remains challenging not only to define the global dynamics of gene expression during maturation, but also to systematically identify and prioritize a small number of previously unrecognized candidate key genes from transcriptome-wide data. A framework that can both capture the global dynamics of gene expression and extract biologically informative candidate genes from these complex patterns is therefore needed. To address this gap, we developed g-PRISM (Gene expression dynamics modeling along the PRIncipal trajectory of Stem cell Maturation), a statistically grounded framework that models gene expression kinetics along maturation trajectories and helps interpret transcriptome-wide dynamics by classifying genes according to their kinetic patterns and prioritizing those with pronounced dynamics. SUMMARY Maturation of stem cell-derived progenitors involves transcriptome-wide expression changes, yet these dynamics remain difficult to characterize systematically. We present g-PRISM, a simple, versatile framework that defines a principal-component-based maturation axis, models gene-wise expression kinetics, and summarizes the transcriptome-wide kinetic landscape in a Global Dynamics Map. The map systematically classifies genes by kinetic pattern and highlights genes with pronounced dynamics. In our single-cell RNA sequencing data of human iPSC-derived megakaryocyte maturation over 3 days, g-PRISM recovered biologically coherent marker kinetics and revealed broader maturation-associated programs. In published bulk RNA sequencing data of human pluripotent cell-derived cardiomyocyte maturation over 60 days, g-PRISM recapitulated the original study's findings while providing a more systematic and fine-grained view of gene kinetics and candidate key genes. g-PRISM thus systematically characterizes gene expression kinetics during cell maturation across data modalities, cell lines, and time scales.

</details>

### [BRAFV600E-driven ERK activation induces reversible sarcomere disruption and H3K27ac redistribution in neonatal cardiomyocytes](https://www.biorxiv.org/content/10.64898/2026.12.18.773123v1)
*Ueda, K.; Inoue, H.; Yang, R. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.18.773123 v1 · relevance 0.09

- **In one sentence**: In cultured neonatal rat cardiomyocytes, expressing the cancer-linked BRAFV600E mutant disrupts sarcomeres and reduces sarcomere gene expression, and MEK inhibition after onset partly reverses this, with H3K27ac chromatin marks shifting at MEF2- and AP-1-motif regions.
- **In plain words**: Heart muscle cells contract constantly for a whole lifetime, and they barely divide. This study asks what happens when a cancer-causing signal, a mutated BRAF protein that keeps the MAPK growth pathway switched on, is forced into newborn rat heart cells grown in the lab. The cells lost their organized contractile bundles, became elongated, and turned down many of the genes that build those bundles. When the pathway was blocked with a MEK inhibitor after the changes had appeared, much of the structure recovered.
- **Why it matters**: It suggests that the contractile machinery of heart cells can be disrupted by an oncogenic signal and then restored, which matters for understanding how growth signals affect heart muscle. The text does not establish any link to human heart disease or to cancer therapy outcomes, so those connections remain speculative.
- **Background needed**: - Sarcomeres: the repeating protein units inside muscle cells that make them shorten and contract.
- MAPK/ERK pathway: a chain of signaling proteins that tells cells to grow and divide; BRAF is one of its switches, and the V600E mutation keeps it permanently on, as seen in some cancers.
- MEK inhibitor: a drug that blocks a step downstream of BRAF to shut the pathway off.
- Neonatal cardiomyocytes: heart muscle cells taken from newborn rats and grown in a dish.
- Transcriptome: the full set of gene activity readouts from a cell sample.
- H3K27ac and CUT&Tag: a chemical mark on histone proteins that flags active gene-control regions of DNA, and a lab method for mapping it.
- MEF2 and AP-1 motifs: short DNA sequences that bind regulatory proteins; MEF2 is important for heart-muscle genes, AP-1 for stress and growth responses. · level: research-level

<details><summary>Original abstract</summary>

Adult cardiomyocytes sustain lifelong contraction despite limited proliferative capacity. Growth signals in these cells generally induce hypertrophy rather than cell division, raising the question of how sustained oncogenic MAPK signaling affects their contractile apparatus and its regulatory state. We expressed BRAFV600E in neonatal rat cardiomyocytes to examine this response. BRAFV600E profoundly disrupted sarcomere organization and induced an elongated cellular morphology. Transcriptome-wide analysis revealed decreased expression of sarcomere-associated genes, consistent with the observed structural changes. MEK inhibition initiated after the phenotype emerged promoted sarcomere reorganization and attenuated the downregulation of sarcomere-associated genes. H3K27ac profiling by CUT&Tag revealed selective gains and losses at regulatory regions. Regions losing H3K27ac were enriched for MEF2 motifs and overlapped published mouse cardiomyocyte MEF2 binding sites associated with cardiac genes, whereas regions gaining H3K27ac were enriched for AP-1 motifs. Together, these findings link oncogenic MAPK signaling to a reversible disruption of cardiomyocyte sarcomere organization, accompanied by changes in gene expression and regulatory chromatin.

</details>

## Immunology and microbiology

### [NAD(P)H quinone oxidoreductases: Novel regulators of biofilm formation and pathogenesis in Pseudomonas aeruginosa](https://www.biorxiv.org/content/10.64898/2026.12.20.775576v1)
*Stylianou, C.; Ivanov, B.; Holland, S. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.20.775576 v1 · relevance 0.14

- **In one sentence**: Deleting single NAD(P)H quinone oxidoreductase genes in Pseudomonas aeruginosa altered motility, biofilm formation, proteolysis and pyocyanin production, with azoreductase and MdaB deletions showing the clearest effects.
- **In plain words**: Antibiotic resistance is making hard-to-treat bacteria more dangerous, so researchers are looking for ways to weaken bacteria's harmful traits instead of killing them outright. This study looked at a family of bacterial enzymes, usually known for helping cells cope with oxidative stress, in the hospital pathogen Pseudomonas aeruginosa. The team built eight strains each missing one of these enzyme genes and tested how each strain behaved in lab assays of disease-related traits.
- **Why it matters**: Biofilms and toxin-like compounds such as pyocyanin help this bacterium cause persistent infections, so enzymes that influence them could be possible anti-virulence targets. The text only reports lab tests on bacteria; it does not show whether these enzymes matter in infection or whether drugs against them would work.
- **Background needed**: - Antimicrobial resistance: bacteria surviving drugs that once controlled them.
- Virulence: the traits that let a microbe cause disease, such as movement, biofilm (a sticky, protective community of cells) and toxin production.
- Anti-virulence strategy: disarming a pathogen rather than killing it, which may reduce selection for resistance.
- Quinone oxidoreductases (NQOs): bacterial enzymes that handle redox (electron-transfer) reactions, mainly studied for defence against oxidative stress.
- Gene deletion and complementation: removing a gene to see what changes, then restoring it to confirm the effect.
- Pyocyanin: a blue, redox-active compound made by P. aeruginosa that damages host tissue. · level: research-level

<details><summary>Original abstract</summary>

Antimicrobial resistance is a growing global health threat, increasing the need for alternative therapeutic strategies, including approaches that target bacterial virulence rather than viability. Pseudomonas aeruginosa is an important opportunistic and nosocomial pathogen that is particularly difficult to treat because of its intrinsic and acquired antimicrobial resistance and its capacity to form persistent biofilms. NAD(P)H-dependent quinone oxidoreductases (NQOs) are ubiquitous bacterial redox enzymes that have primarily been associated with oxidative stress defence, but their contribution to virulence-associated phenotypes remains poorly understood. To investigate this, we generated eight single-gene deletion strains lacking representative members of major NQO families in P. aeruginosa, assessed their effects using a range of virulence-associated phenotypic assays, and assessed selected phenotypes using genetic complementation. Deletion of individual NQO genes affected several virulence-associated traits, including motility, biofilm formation, extracellular proteolytic activity and pyocyanin production. The magnitude and spectrum of these effects varied between mutants, with azoreductase deletions producing some of the broadest phenotypic changes, while deletion of MdaB reduced biofilm formation and pyocyanin production without a major growth phenotype. These findings show that individual bacterial NQOs make distinct contributions to virulence-associated physiology in P. aeruginosa and identify selected NQOs, including azoreductases and MdaB, as candidates for further evaluation as anti-virulence targets.

</details>

### [CD1a mediated Immune Responses to High Fat Diet Produces Sexually Divergent Metabolic Phenotypes](https://www.biorxiv.org/content/10.64898/2026.12.13.773553v1)
*Ayala Angulo, J.; Wiggins, K.; Lopez, M. L. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.13.773553 v1 · relevance 0.13

- **In one sentence**: In transgenic mice expressing human CD1a, a lipid-presenting immune molecule absent from mice, high-fat feeding produced sex-dependent metabolic and adipose immune changes.
- **In plain words**: The study asks whether the immune system's handling of fats (lipids) affects how the body copes with a rich diet. The researchers gave mice a human immune molecule called CD1a, which mice normally lack, and fed them a high-fat diet. Male and female mice with this molecule responded very differently: males stayed more insulin-sensitive, while females developed high blood sugar and disrupted hormone and reproductive cycles.
- **Why it matters**: It links lipid-sensing immune cells to metabolism and shows sex can change the outcome, which matters for understanding diet-related metabolic disease. Because the text is an abstract only, the mechanisms and how far these findings extend to humans are not established here.
- **Background needed**: - CD1a is a human immune molecule that displays fat-like molecules (lipid antigens) to T cells; mice do not have it, so the transgenic mice carry it artificially.
- Adaptive immunity includes T cells (which kill or regulate) and B cells (which make antibodies such as immunoglobulins).
- Adipose tissue is body fat, which contains immune cells and can influence metabolism.
- Hyperinsulinemia (too much insulin) and hyperglycemia (high blood sugar) are early markers of metabolic dysfunction.
- Estrous cycling is the mouse equivalent of the menstrual cycle; luteinizing hormone and testosterone are reproductive hormones.
- Lipidomics is the large-scale measurement of fat molecules in tissue. · level: research-level

<details><summary>Original abstract</summary>

Dietary excess alters lipid availability and adaptive immunity, yet the contribution of lipid antigen presentation to metabolic outcomes remains unclear. Here, we show that transgenic expression of human CD1a, a lipid antigen-presenting molecule absent from mice, produces sex-dependent responses to high fat feeding. Despite comparable diet-induced adiposity, male CD1a transgenic mice resist hyperinsulinemia and exhibit altered substrate utilization and hepatic lipid composition. Conversely, females develop hyperglycemia, impaired glucose tolerance, elevated luteinizing hormone and testosterone, disrupted estrous cycling, and cystic follicles. These divergent outcomes accompany distinct adipose immune responses. Males accumulate T cells despite suppressed immune effector transcriptional programs, whereas females exhibit B cell enrichment and increased immunoglobulin-associated programs. Adipose lipidomics further reveals sex-dependent lipid environments. Together, these findings identify CD1a as a determinant of sex-dependent immunometabolic responses to dietary excess and establish a model for investigating how lipid antigen presentation shapes adaptive immunity and metabolic physiology.

</details>

## Cancer biology

### [Paired lipid profiles and clinical trajectories in non-small cell lung cancer: primary tumours and mediastinal lymph nodes](https://www.biorxiv.org/content/10.64898/2026.12.18.775341v1)
*Alizadeh, J.; Naghibzadeh, K.; Akhavan, M. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.18.775341 v1 · relevance 0.05

- **In one sentence**: A small exploratory study comparing targeted lipid profiles of paired primary non-small cell lung tumours and mediastinal lymph nodes from five patients, plus one non-malignant pair, with pathway analysis of predicted targets.
- **In plain words**: Lung cancer can spread from the main tumour to nearby lymph nodes, and this study asks whether the fat-like molecules (lipids) in a tumour differ from those in its lymph nodes, even in nodes that look cancer-free under the microscope. The researchers measured 306 lipids in paired samples from five patients and looked for shifts that repeated across patients. The findings are preliminary: no individual lipid met the strict statistical threshold after adjustment.
- **Why it matters**: Lipid changes could eventually help show how tumours use fuel and membrane building blocks as they spread, but this study is too small to establish that. Its main value is in suggesting which lipid pathways, such as phospholipid turnover and mitochondrial fat handling, deserve follow-up in more defined cell populations.
- **Background needed**: - Non-small cell lung cancer is the most common type of lung cancer.
- Mediastinal lymph nodes are the nodes in the central chest that drain the lungs; doctors check them to judge spread.
- Lipids are fats and fat-like molecules that form cell membranes and store or supply energy. Classes named here include triacylglycerols, diacylglycerols, cholesteryl esters and acylcarnitines.
- Mass spectrometry is a lab method that identifies and measures molecules by their weight.
- "Exact P = 0.30" and "balanced accuracy 0.83" refer to a classifier's performance in distinguishing samples; with only five patients, this is not statistically strong evidence.
- Pathway annotation links lists of molecules or predicted gene targets to known biological processes. · level: research-level

<details><summary>Original abstract</summary>

Background. Lipid metabolism supports membrane remodelling and mitochondrial fuel use in lung cancer. We investigated which primary-to-node lipid shifts recur across patients and which pathways their predicted targets share. Methods. Targeted mass spectrometry quantified 306 lipids across 25 classes in paired specimens from five patients with non-small cell lung cancer. Three sampled lymph nodes contained tumour and two were histologically negative. One non-malignant pair provided additional context. We integrated paired lipid shifts, specimen pathology, clinical histories and pathway annotation of predicted targets. Results. Thirty-five lipid species showed concordant shifts across the three tumour-positive pairs and 236 across the two tumour-negative pairs. Selected long-chain acylcarnitines increased in tumour-positive nodes. In both tumour-negative pairs, 39 triacylglycerols and 13 diacylglycerols were more abundant in lymph nodes, whereas 20 cholesteryl esters were more abundant in primary tumours. No lipid species met the adjusted 5% significance threshold. Neuroactive ligand-receptor interaction and phospholipase D signalling ranked among the five leading pathway annotations in both groups. Patient-level balanced accuracy was 0.83 (exact P = 0.30). Conclusions. Lipid differences between primary lung tumours and lymph nodes extended to histologically negative nodes. These exploratory findings prioritise phospholipid turnover and mitochondrial fatty acid handling for further investigation in defined cell populations. All nonstandard dashes have been replaced with standard ASCII hyphens. The numerical results and scientific interpretation remain unchanged.

</details>

### [CREB induces a transforming neuroendocrine molecular landscape to promote Merkel Cell Carcinoma development.](https://www.biorxiv.org/content/10.64898/2026.12.14.773839v1)
*Ruso-Julve, F.; Alvarez, V.; Merino-SanMarcos, M. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.14.773839 v1 · relevance 0.04

- **In one sentence**: In Merkel cell carcinoma (MCC) cells and a chicken embryo tumor model, the transcription factor CREB was shown to drive proliferation and tumor growth and to regulate a set of candidate effector genes, including neuroendocrine markers and possible therapy targets.
- **In plain words**: Merkel cell carcinoma is a rare and aggressive skin cancer with few targeted treatments. This study looked at a protein called CREB, which acts as a switch that turns genes on, and found that blocking it slowed cancer cell growth and tumor growth in a chicken embryo model. The researchers also listed genes that CREB controls, some of which may be possible drug targets.
- **Why it matters**: Few targeted options exist for advanced Merkel cell carcinoma, so a switch that controls tumor growth could be a useful drug target if it holds up in patients. The text reports a 49-case patient cohort with some gene links, but it is a preliminary study, and whether blocking CREB would help patients is not shown here.
- **Background needed**: - Merkel cell carcinoma (MCC): a rare, aggressive skin cancer with a nerve-cell-like (neuroendocrine) character.
- Two types: those linked to the Merkel cell polyomavirus (about 55-90% of cases) and virus-negative cases linked to UV sunlight damage.
- CREB: a protein that switches genes on in response to signals such as cAMP, EGFR and FGFR; it is a transcription factor (a protein that controls gene reading).
- Chicken chorioallantoic membrane (CAM) assay: a common lab method that grows tumor cells on a chicken egg membrane to test growth in a living animal.
- RNA sequencing and Nanostring: methods that measure which genes are active in cells or tumors.
- The abstract is a summary only; full data, statistics and methods are not included here. · level: research-level

<details><summary>Original abstract</summary>

ABSTRACT Background and aims: Merkel Cell Carcinomas (MCCs) are malignant skin tumors with an increasing incidence and the highest mortality rate amongst skin cancers. The molecular pathogenesis of MCCs remains poorly understood as reflected by the current lack of effective targeted therapies for advanced cases. MCCs, display a neuroendocrine phenotype, from a yet unknown cellular/molecular origin and are divided in two types: Merkel cell polyomavirus (MCP+) cases (55-90% of the total) and a subset of non-viral cases with UV-derived mutational signatures, high mutational burdens and lower survival (UV+). Recently, activated CREB was associated with poorer MCC outcomes (HR=5.6) independently of multiple clinical variables and MCP status. Thus here, we aimed at studying the biology and the molecular mechanisms controlled by CREB in MCCs. Methods: We studied CREB roles in the biology of MCCs using a combination of 2D cell cultures and, in vivo, using a chicken-derived CAM assay. In these settings, CREB was inhibited using conditional shRNA constructs or specific inhibitors. The activity of CREB and its effectors was characterized using comparative mRNA-seq and Nanostring-based transcriptomics in cells and in a cohort of 49 MCC cases. Results: Activation of CREB in MCC cells was triggered by multiple mechanisms including the classical cAMP-PKA pathway and also by EGFR and FGFR. Inhibition of CREB impaired MCC cell proliferation and tumor growth in vivo. A comparative transcriptomic analysis in CREB-inactivated cells identified multiple genes and gene-sets commonly regulated by CREB regardless of MCC type or the activating stimuli. These hits are associated with known malignant activities like metastasis (e.g., CXCR4), proliferation (e.g., AURKB) or transcription (e.g., RUNX1T1). In addition, neuroendocrine markers like CHGA, SSTR2 or CHGB were identified. In a cohort of MCC cases, CREB hits were differentially expressed when compared to epidermoid tumors. Moreover, RUNX1T1 and AURKB were significantly deregulated in MCP+ and UV+ MCC cases respectively. Thus, we studied MCCs in the context of CREB and identified multiple molecular effectors, including specific candidate targets for therapy to explain important MCC malignant activities.

</details>

## Ecology and evolution

### [Resource-mediated ecological structures and robustness: what makes a community richer does not make it stronger](https://www.biorxiv.org/content/10.64898/2026.12.18.775119v1)
*Amicone, M.; Ralda Corfas, A.; Vulin, C. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.18.775119 v1 · relevance 0.12

- **In one sentence**: A simulation study of resource-explicit microbial communities finds that the traits that increase species richness (resource specialization, non-nested cross-feeding, and resource richness) also increase species loss under disturbance, a richness-robustness trade-off that interaction networks alone do not capture.
- **In plain words**: Microbial communities, such as those in the gut or soil, can permanently lose species when the environment changes strongly, for example through antibiotics or warming. This paper uses computer simulations of many-species communities that share and consume resources to ask which community structures help species survive such shocks. It reports that the structures that support more species also make it easier to lose species when disturbed.</plain>
<parameter name="why">The result suggests that a community that looks diverse may not be the most resilient to prolonged environmental change, which matters for predicting responses to antibiotics and warming. The text is a theoretical model only, so how far it applies to real microbiomes is not established here.</plain>
<parameter name="background">Background: Species richness means how many species are present. Robustness here means how many species survive a disturbance. Cross-feeding means one microbe's waste or product is used as food by another. Resource specialization means each species eats a narrow set of resources. A nested network is one where specialists' partners are a subset of generalists' partners. Asymptotic stability is a standard measure of whether a system returns to equilibrium after small nudges, which the authors contrast with their strong, prolonged disturbances. Explicit (mechanistic) modeling tracks the actual metabolites exchanged, rather than only abstract species-to-species effects.</why>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

From the human gut to the soil, strong environmental changes can cause permanent shifts in microbial community composition through species extinction, often reducing ecosystem health. Yet, the community properties that favor or limit species loss upon disturbance remain poorly understood. Theoretical studies often focus on direct species-species interaction networks and analyze their asymptotic stability--the ability of a community to recover from minor perturbations on species abundances. These phenomenological approaches ignore the explicit mechanisms behind both species interactions and disturbances, making it difficult to predict the fate of a microbial ecosystem facing strong and prolonged environmental changes. Here, we simulate the dynamics of species-rich ecosystems with different resource consumption strategies, cross-feeding networks and environmental resource supplies, and compare the propensity to lose species across these different ecological structures. Modeling interactions through explicit metabolite exchanges and disturbances through environmental parameters, we identify a trade-off between community richness and robustness: The same ecological structures that favor species richness--resource specialization, non-nested cross-feeding, and resource richness--exacerbate species loss upon disturbance. This richness-robustness trade-off changed whether we considered absolute or relative species loss, and whether the disturbance affected the species' growth rates or the resources. Mapping our resource-explicit framework into species-species interactions further revealed that the interaction networks alone could not explain the variation in community robustness. We argue that a mechanistic understanding of interactions is essential to fully capture the community dynamics. Our work provides an explicit link between ecological structures, richness and community robustness, advancing our understanding of how microbial ecosystems can respond to future environmental challenges like antibiotic treatments and temperature increase.

</details>

### [Animal Migration in the Big Data era: can migratory behaviour be identified by automated routines?](https://www.biorxiv.org/content/10.64898/2026.12.16.774605v1)
*Cagnacci, F.; Ossi, F.; Vanderlocht, C. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.16.774605 v1 · relevance 0.09

- **In one sentence**: This paper benchmarks three automated routines (NSD, MigrO/Stop@, and Segmentation) against human expert visual classifications of 260 red deer movement trajectories, measuring precision, accuracy, and cross-method consistency in separating migration, residency, and dispersal.
- **In plain words**: Scientists increasingly use computer programs to sort GPS tracks of animals into migrating, staying put, or wandering off for good. This study tested how reliable three such programs are, using 260 yearly tracks from 21 populations of European red deer. The automated methods agreed well with expert judgment in most cases, except that one method (NSD) performed poorly and lowered agreement across the set.
- **Why it matters**: Large-scale animal tracking datasets are growing, and the way they are sorted into movement types can change the ecological conclusions drawn from them, especially as climate change shifts seasonal conditions. The paper also argues that automated classifiers should be checked against expert judgment and kept under human supervision, a point that matters as AI-based tools become more common; its wider implications beyond red deer are not tested here.
- **Background needed**: - Migration: regular, seasonal long-distance movement between areas, as opposed to staying in one area (residency) or permanently relocating (dispersal).
- Partial migration: only some individuals in a population migrate while others stay put.
- GPS trajectory: a recorded path of an animal's location over time.
- Net squared displacement (NSD): a measure of how far an animal is from its starting point over time, used to detect movement patterns.
- Clustering and segmentation: computer methods that split a track into groups or into distinct stretches of movement.
- Kappa: a statistic from 0 to 1 that measures agreement between raters beyond what chance would produce; values around 0.6–0.8 are usually read as good agreement.
- Inter-rater reliability: how consistently different raters (here, human experts and programs) assign the same labels.
- Ground truth: the reference labels treated as correct, here set by informed experts. · level: intermediate

<details><summary>Original abstract</summary>

Background: Migration is a movement behaviour adopted by several species to cope with environmental spatio-temporal heterogeneity that has a critical role in ecosystemic dynamics. Climate and global change are shifting this heterogeneity, so understanding how animal migration can be affected in turn requires the analysis of large scale multi-population and multi-species datasets. Automated routines are customarily applied to this aim, but their application comes with challenges. In particular, there is increasing awareness on the risk of misclassifications due to the complexity of migratory behaviour. Here, we propose to treat these routines as typical measuring exercises and we quantify the accuracy, precision and consistency for three of them in the discrimination among migration, residency, and dispersal behaviour for a large partial migratory ungulate. Methods: We classified the movement tactic of 260 annual trajectories from 21 European red deer (Cervus elaphus) populations using the Net Squared Displacement ('NSD') modelling, a spatio-temporal clustering algorithm ('MigrO/Stop@'), and a segmentation procedure ('Segmentation'). For reference, we asked two groups of experts of animal movement to perform a visual individual assessment of the trajectories, one group with a minimal knowledge of the study system (uninformed experts), the other sharing a definition of migration and more complete information on animal trajectories (informed experts, considered as ground truth). We performed an inter-rater reliability (IRR) analysis to assess the precision and accuracy of classification of movement tactics by the experts and the automatic routines. Lastly, we assessed the consistency of classification across movement behaviours using a multiple correspondence analysis. Results: The precision in the classification among informed experts was high ({kappa}=0.77), while among uninformed experts it was relatively low ({kappa}=0.34) and sensitive to outliers. The accuracy of classifications by uninformed experts with respect to the informed ones was good ({kappa}=0.65). 'MigrO/Stop@' and 'Segmentation' had a good precision among them (=0.64), and good accuracy with respect to the ground truth ({kappa}MigrO/Stop@=0.71, {kappa}Segmentation=0.68). On the contrary, 'NSD' had low accuracy ({kappa}=0.28) and it lowered the precision across the three routines drastically ({kappa}=0.29). The Correspondence Analysis evidenced that, in general, residency, migration and dispersal were well discriminated from each other by all methods, with the exception of dispersal for 'NSD'. Conclusion: We have shown that at least some automated methods could classify movement behaviour with good precision and accuracy. The classification inconsistencies should not be overlooked, as they may be rooted both in routine implementation and assumptions, and in inherent complexity of movement. Migration cannot be limited to dichotomic descriptions, rather it belongs to a continuum of behaviours. Despite some formal and conceptual attempts, an automated classification index based on this continuum is not customarily applied and would be needed. Alternatively, a combination of methods with human supervision should avoid most obvious misclassifications. In view of AI-based routines becoming more common, it is important to keep a strong link between classification methods and ecology.

</details>

## Plant biology

### [Arabidopsis TIR-NB protein TN3 mediates distal immune responsiveness](https://www.biorxiv.org/content/10.64898/2026.12.14.773886v1)
*Locci, F.; Lapin, D.; Sorbello, M. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.14.773886 v1 · relevance 0.12

- **In one sentence**: A study identifies the Arabidopsis TIR-NB protein TN3 as a component of the EDS1-PAD4-ADR1 immune branch that relays defence signals from locally infected tissue to distal cells, acting through its TIR NADase catalytic site despite weak enzymatic activity.
- **In plain words**: Plants fight infections in the leaf where they start, but they also need to warn the rest of the plant so distant tissue can defend itself. This paper looks at a plant protein called TN3 that appears to help pass that warning from infected spots to parts of the plant farther away. The text reports that TN3 is not needed for the strongest local defence, but it helps limit the spread of a fungus-like pathogen (an oomycete) and helps restrict bacterial growth after a bacterial-derived signal is detected.
- **Why it matters**: It addresses how immune alarms travel across a whole organism, a question the abstract says is poorly understood. The work suggests different TIR enzymes may be recruited at different stages of the immune response, which may be useful for thinking about crop disease resistance, though the text alone does not show applications.
- **Background needed**: - Plant immunity has local responses at the infection site and distal responses in tissue farther away.
- TIR-NB proteins are immune receptors with a TIR domain; TIR domains can act as NADase enzymes that break down NAD+, a cell metabolite used in signalling.
- EDS1, PAD4 and ADR1 are partner proteins that form a signalling branch of plant immunity.
- Effector-triggered immunity (ETI) responds to specific pathogen effector proteins; pattern-triggered immunity (PTI) responds to general microbial patterns such as nlp20, a peptide fragment.
- Basal resistance is the general, non-specific defence that limits pathogen spread.
- Distal defence means protection in tissue not directly infected, relying on mobile immune signals. · level: research-level

<details><summary>Original abstract</summary>

Effective plant immunity against pathogens requires local and distal defence coordination, yet how immune signals are transmitted to and perceived by distal cells remains poorly understood. We identify an Arabidopsis TIR-NB protein, TN3, which propagates local to distal defence as a component of the EDS1-PAD4-ADR1 signalling branch. TN3 associates with EDS1-PAD4 following immune activation and functions through its TIR encoded NADase catalytic site, despite exhibiting weak NADase activity. While TN3 is dispensable for local effector triggered immunity and early pattern triggered immune outputs, it is necessary for basal resistance limiting the spread of a filamentous oomycete pathogen and for nlp20 triggered immunity restricting virulent bacterial colonization. Moreover, TN3 contributes to pathogen resistance in distal cells by responding to mobile immune signals. This work uncovers a specialised TN3 function in plant defence relay, supporting preferential recruitment of particular TIR enzymes at different stages of the immune response for spatial defence propagation.

</details>

### [VERIPHYT unifies plant literature, ontologies and causal reasoning for gene discovery and perturbation design](https://www.biorxiv.org/content/10.64898/2026.12.19.775414v1)
*Itharajula, M.; Moller, M. H.; Lim, S. C. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.19.775414 v1 · relevance 0.09

- **In one sentence**: VERIPHYT is a literature-mining and causal-reasoning platform that extracts passage-linked statements from 107,960 plant papers to add Gene Ontology annotations, answer multi-criterion gene queries, and predict phenotypic shifts and genetic modifications for crop design.
- **In plain words**: Plant scientists have published findings on hundreds of thousands of studies, but most of the plant genes that have been sequenced still lack clear notes about what they do. This paper describes VERIPHYT, a computer system that reads plant research papers, links each claim to the sentence it came from, and uses those claims to suggest what genes do and how changing them might affect a plant. The authors report that it produced about 1.17 million literature-supported gene function labels for 51,754 genes across 1,183 species.
- **Why it matters**: Many sequenced crop genes have little functional annotation, so a tool that turns published evidence into checkable gene labels could help prioritize genes for crop improvement. The text does not show how accurate these labels or predictions are, so the practical value remains to be tested.
- **Background needed**: - Gene Ontology (GO): a standard vocabulary for describing what genes do, such as their molecular role or biological process.
- Gene annotation: the process of attaching such descriptions to a gene; many genes have none or few.
- Homolog: a gene in one species that is related to a gene in another, often with a similar function.
- Mutant and overexpression studies: experiments that switch a gene off or turn it up, used to infer what it does.
- Pleiotropy: when one genetic change affects several traits at once, which can be undesirable in breeding.
- Knowledge graph / causal reasoning: storing facts as linked entities and inferring likely cause-and-effect chains from them.
- Large language model "chatbots": AI text generators that can give incomplete answers; the paper contrasts VERIPHYT with them. · level: research-level

<details><summary>Original abstract</summary>

Experimental findings in plant biology are scattered across hundreds of thousands of articles, leaving most sequenced plant genes without curated functional annotations and making multi-step biological questions difficult to answer reliably. Here we present VERIPHYT (Verified Evidence for Regulation, Interactions, Pathways, Homologs & Yield Traits), an evidence-grounded discovery and causal-reasoning platform built on 14.5 million passage-linked statements from 107,960 plant publications. Resolving gene mentions in literature generated 1.17 million literature-supported Gene Ontology assignments across 51,754 genes in 1,183 species, expanding functional annotation across model plants and crops. Unlike conventional chatbots that return partial examples, VERIPHYT retrieves complete, verifiable inventories for multi-criterion queries, exposes understudied family members and prioritizes uncharacterized crop homologs. By integrating directional evidence from mutant and overexpression studies, VERIPHYT predicts phenotypic and metabolic shifts from gene expression changes, designs pleiotropy-screened genetic modifications and resolves conflicting findings across experimental conditions, turning scattered literature into a computable framework for crop design (https://veriphyt.connectome.tools/).

</details>

## Bioengineering and synthetic biology

### [Genetic code refactoring enables selective genetic communication in the gut microbiome](https://www.biorxiv.org/content/10.64898/2026.12.19.775473v1)
*Rao, D. K.; Rodriguez-Rodriguez, N.; Robertson, W. E.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.19.775473 v1 · relevance 0.10

- **In one sentence**: A recoded E. coli strain (Syn61) is evolved for competitive fitness and its genome is refactored to a altered genetic code, so that synthetic genes stay orthogonal and selectively transfer in complex communities and the mouse gut.
- **In plain words**: Bacteria in the gut swap genes with one another, which is useful for their evolution but a problem if engineered bacteria used as medicines spread their modified genes to other microbes. The researchers took an E. coli strain whose genetic code was rewritten to use fewer codons, evolved it to survive better against competitors, and rewrote its code across the whole genome. They report that this keeps its synthetic genes from leaking into other organisms, and that in mice they could transfer one refactored gene to a chosen synthetic strain.
- **Why it matters**: The work addresses both biosafety for living medicines and the ability to control which bacteria exchange genes in a real environment, which the authors describe as a new-to-nature property. Its wider significance beyond the mouse gut experiments is not established by the text provided.
- **Background needed**: - Genetic code: the rules mapping three-letter DNA codons to amino acids; it is nearly universal across life.
- Recoding: reassigning some codons (e.g., removing one codon entirely) so engineered cells use a code that natural organisms do not read.
- Orthogonality: a synthetic system that works only within itself and not with the host's natural machinery.
- Horizontal gene transfer: bacteria passing DNA to one another directly, not by inheritance from parents.
- Biocontainment: measures that stop engineered organisms or their genes from surviving or spreading outside intended settings.
- Refactoring: rewriting a stretch of DNA while keeping its function, here to change codons across the genome.
- Plasmid: a small circular DNA molecule that bacteria can carry and exchange; earlier recoded systems relied on these. · level: research-level

<details><summary>Original abstract</summary>

The gut microbiome is composed of hundreds of species, with this dynamic community sharing genetic material across distinct taxa. Enabled by the universality of the genetic code, horizontal gene transfer is critical for long-term bacterial evolution but detrimental for in situ investigation of the microbiome, compromising the efficacy and biosecurity of biotherapeutics. Synthetic bacteria with reprogrammed genetic codes provide a route toward controlling gene transfer but were limited to plasmid-based systems in vitro. Here, we evolve a recoded E. coli strain, Syn61, to increase survival in competitive conditions. We refactor the genetic code throughout the genome, enabling the antibiotic-free maintenance of orthogonality within complex microbial communities. This reinforces biocontainment, preventing the leakage of synthetic genes into environmental organisms. In the mouse gut, we selectively transfer a refactored gene to a target synthetic strain, therefore demonstrating selective genetic communication as a new-to-nature property in a real-world environment.

</details>

### [Exploring sugar signaling dynamics in industrial yeast strains with enhanced xylose metabolism](https://www.biorxiv.org/content/10.64898/2026.12.19.775447v1)
*Palermo, G. P. d. L.; Persson, V. C.; Gorwa-Grauslund, M. F. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.19.775447 v1 · relevance 0.09

- **In one sentence**: Fluorescent biosensors track how sugar-sensing pathways in industrial baker's/brewer's yeast (PE-2 background) respond to xylose, comparing strains that use two different xylose-conversion routes and testing mutations (notably YFH1 loss-of-function) that improve xylose consumption.
- **In plain words**: Plant waste such as straw and wood contains xylose, a sugar that common yeast cannot easily turn into fuel or chemicals. This study asks whether the yeast's internal "sugar alarm" system still responds properly to xylose once engineers have made yeast better at eating it. The researchers used glowing sensors to watch these responses and found that different engineering routes produce different signaling patterns, and that one mutation linked to better xylose use changed how the yeast responds to non-fermentable sugars.
- **Why it matters**: Xylose use is a known bottleneck for turning crop residues into biofuels and chemicals, and the study suggests that how a cell processes xylose internally, rather than the sugar outside it, may drive its signaling. The text does not show whether this leads to higher practical yields, and the link between YFH1 loss and xylose catabolism is described as a possible correlation.
- **Background needed**: - Yeast (Saccharomyces cerevisiae) is used industrially to make ethanol and other products by fermenting sugars.
- Glucose is the sugar yeast prefers; most of its sugar-sensing pathways are tuned to glucose.
- Xylose is a five-carbon sugar abundant in hemicellulose, the non-cellulose part of plant biomass; yeast does not naturally ferment it, so strains are engineered to do so.
- Two engineering routes are compared: xylose isomerase, and xylose reductase/xylitol dehydrogenase.
- Biosensors are cells carrying fluorescent reporter genes (here SUC2 and TPS1 promoters) that glow when a pathway is switched on.
- Flow cytometry counts and measures individual cells; spectrophotometry measures light absorbance, often used to estimate cell density.
- YFH1 encodes a mitochondrial iron-handling protein; loss-of-function means the gene no longer works. · level: research-level

<details><summary>Original abstract</summary>

Lignocellulosic biomass is a promising renewable feedstock for biochemical production, but its hemicellulose fraction contains substantial levels of xylose which Saccharomyces cerevisiae does not naturally ferment. Although genetically engineered strains capable of xylose consumption have been developed, the utilization of xylose remains inefficient compared to glucose. A complex regulatory network dictates the phenotypical responses of the cell through the sensing of extracellular and intracellular sugars. Sensing of xylose may be a key bottleneck, as the yeast's sugar signaling pathways primarily respond to glucose and do not sense the pentose as a fermentable carbon sugar. Here, we investigated whether mutations that enhance xylose consumption impact sugar signaling by employing fluorescent biosensors to monitor the in vivo sugar signalome of xylose-consuming strains derived from the industrial PE-2 strain. Biosensor validation in industrial strains with different xylose assimilation pathways confirmed functional glucose signaling in the PE-2 background. However, while xylose isomerase-based strains demonstrated the previously reported xylose-induced activation of the SUC2p and TPS1p biosensors, strains utilizing xylose reductase/xylitol dehydrogenase displayed a distinct signaling profile, indicating that sugar signaling responses are not readily conserved across xylose-consuming strains. Among the beneficial mutants analyzed, loss of function mutations at YFH1 showed significant signaling alterations, particularly decreased SUC2p and TPS1p induction on non-fermentable sugars, which may correlate with increased xylose catabolism. Real-time monitoring of xylose fermentation by state-of-the-art online flow cytometry and spectrophotometry further linked signaling dynamics to fermentation states. Overall, the findings support the idea that intracellular metabolism, rather than extracellular xylose itself, is a key driver of signaling output and highlights the importance of mutations that enhance its initial metabolism to remodel sugar signaling and promote efficient fermentation.

</details>

## Mathematical biology (arXiv)

### [Teaching Large Language Models Spatial Intercellular Regulatory Relationships](https://arxiv.org/abs/2612.33516)
*Xiao Xiao, Shiyang Zhang, Sizhuang He et al.* · `q-bio.GN` · arXiv:2612.33516v1 · relevance 0.12

- **In one sentence**: CS2 is a large language model, post-trained on imaging-based spatial transcriptomics data from 412 human tissue sections, that predicts whether a target gene is up- or downregulated in a cell based on the gene expression, location, and cell type of its neighbors, and is evaluated zero-shot on unseen organs, genes, and cell types.
- **In plain words**: Cells in a tissue are shaped by their neighbors, and this paper asks whether a language model can learn those neighbor-to-cell influences from tissue maps. The authors turn each cell's surroundings into a set of text sentences describing nearby cells, then train the model to say whether a gene in a cell is turned up or down compared with normal for that cell type. On held-out data from organs, genes, and cell types the model had not seen, it made these predictions without further tuning, according to the text.
- **Why it matters**: If the approach holds up, it could offer a general tool for studying how a cell's neighborhood affects its gene activity across tissues, which matters for understanding development and disease. The text does not report accuracy figures or comparisons with existing methods in the excerpt, so the strength of the gains is unclear from this summary alone.
- **Background needed**: - Spatial transcriptomics: a method that measures which genes are active in each cell while keeping track of where the cell sits in the tissue.
- Imaging-based spatial transcriptomics: a version that reads gene activity using microscope imaging, yielding very large numbers of cells.
- Gene expression: how strongly a gene is switched on in a cell, often used as a readout of cell state.
- Niche: the local neighborhood of nearby cells that can influence a given cell.
- Large language model (LLM): a neural network trained on text that here is adapted ("post-trained") to read and answer questions about cell data written as sentences.
- Zero-shot: making predictions on new data without any additional training on that data. · level: research-level

<details><summary>Original abstract</summary>

Cells within multicellular tissues reside in spatially organized microenvironments, where intercellular interactions shape gene expression and cellular functions. Deciphering cell state-niche relationships is therefore fundamental to understanding the regulatory networks governing tissue development, homeostasis, and disease. However, existing methods typically require dataset-specific training and are architecturally constrained in their ability to generalize to unseen cell types and genes, leaving the transferability of these relationships across gene panels, cell types, and tissues largely unexplored. Here, we introduce CS2 (Cell Sentence Spatial), a spatially post-trained large language model for learning and predicting intercellular regulatory relationships. CS2 represents a cell's niche as a collection of sentences, each encoding a neighboring cell's gene expression profile, spatial location, and cell type, and predicts whether a target gene is up- or downregulated relative to its cell-type-specific expression baseline. We assembled human imaging-based spatial transcriptomics datasets comprising 11.5 million cells across 412 tissue sections and three imaging technologies. Post-training combined 898.7 million direct question--answer pairs with 423.8 million pairwise comparisons and processed $7.6 \times 10^{10}$ tokens. Through zero-shot evaluation on held-out datasets spanning unseen organs, genes, and cell types across all three imaging technologies, we demonstrate that CS2 predicts niche-associated gene expression changes without fine-tuning. Together, CS2 establishes a generalizable framework for learning spatial intercellular regulatory relationships using LLMs and demonstrates the transferability of cell state-niche relationships across diverse human tissues and spatial transcriptomics datasets.

</details>

### [Stability and instability conditions for asymptotically linear stochastic reaction networks with bounded nonlinearity](https://arxiv.org/abs/2612.34476)
*Daniele Cappelletti, Aidan Howells* · `q-bio.MN` · arXiv:2612.34476v1 · relevance 0.11

- **In one sentence**: The paper gives explicit linear sufficient conditions, built from Foster-Lyapunov functions, for positive recurrence or transience of stochastic reaction networks where some species are bounded and others unbounded, together with a linear-programming algorithm to check them on large biochemical model repositories.
- **In plain words**: The paper studies whether a randomly fluctuating model of chemical reactions settles into a stable pattern (returns repeatedly to a typical range) or drifts off without limit. Some chemical species in such models have bounded amounts and others can grow without bound, and the authors work out simple linear checks that decide between these two outcomes. They also turn these checks into an algorithm and run it on large collections of real biochemical models.</plain>
<parameter name="why">Knowing whether a cell-scale chemical system stays stable or runs away matters for biochemical modelling, and a checkable condition applied to real model collections makes the result practically useful. The text does not show how the conditions compare with earlier methods or what the scale of the test results was, so its wider impact is unclear from this abstract alone.</plain>
<parameter name="background">- Stochastic reaction network: a model where molecules react at random times, with counts of each species changing in whole units.
- Positive recurrence: the process keeps returning to a bounded region and has a stable long-run distribution.
- Transience: the process tends to escape to infinity and does not settle.
- Foster-Lyapunov function: an auxiliary "energy-like" function whose average drift is negative in the stable case; its existence certifies recurrence.
- Bounded vs unbounded species: bounded species have limited counts; unbounded ones can grow large.
- Asymptotically linear drift: for large counts, the average change in an unbounded species behaves like a linear function of its count.
- Linear programming: an optimisation method for checking linear inequality constraints.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Certifying positive recurrence or transience for stochastic models of chemical reaction networks has been an active area of research in the last decades, with impact on biochemical applications. In biochemistry, often the chemical species can be classified as either bounded or unbounded. In this setting, we explicitly construct Foster-Lyapunov functions for positive recurrence and transience under sufficient linear conditions. More specifically, we require that reactions that do not have an asymptotically linear contribution to the drift of unbounded species satisfy another explicit constraint. Lastly, we design an algorithm to check our conditions via linear programming techniques and apply it to large repositories of real-world biochemical models.

</details>

## Epidemiology

### [Protocol for the development of sex specific population attributable risks for all-cause dementia](https://www.medrxiv.org/content/10.64898/2026.12.20.26371073v1)
*Anstey, K. J.; Xu, Y.; Huque, M. H. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.20.26371073 v1 · relevance 0.19

- **In one sentence**: A study protocol describing how sex-specific population attributable risks for all-cause dementia will be built for men and women, including reproductive factors for women, using an umbrella review, pooled cohort analyses, and the Levin formula.
- **In plain words**: This is a plan, not a finding: researchers describe how they will estimate how much of dementia in men and in women could be linked to particular risk factors. The work starts from the observation that dementia is more common in women, yet risk estimates have usually pooled men and women together. The team intends to gather risk and prevalence figures from existing reviews and studies, and to combine them into separate models for each sex, with an extra model for women that adds reproductive health factors.
- **Why it matters**: Dementia prevention planning relies on estimates of how much disease a risk factor accounts for, so pooling the sexes could hide differences that matter for targeting prevention. The text does not report any results, so its actual value depends on what the completed models show.
- **Background needed**: - Population attributable risk (PAR): the share of cases in a population that could be avoided if a risk factor were removed, given how common the factor is and how strongly it raises risk.
- Umbrella review: a review that collects findings from several existing systematic reviews rather than from original studies.
- Cohort study: following a group of people over time to see who develops a disease.
- Competing risk: in older groups, death from other causes can prevent dementia from being observed; the Fine and Gray model accounts for this.
- Random-effects meta-analysis: a method for combining results from several studies that allows their true effects to vary.
- Levin formula: a standard calculation for PAR from prevalence and risk ratio.
- Multiplicative model: combining several factors' effects by multiplying them, which assumes they interact in a particular way.
- Protocol: a published plan written before the analysis is carried out. · level: research-level

<details><summary>Original abstract</summary>

Introduction The prevalence of all-cause dementia is over 40% higher in women than men, and women have higher incidence of Alzheimer's disease possibly due to difference in risk burden(1). Despite this disparity, estimates of risk burden for dementia risk factors have typically combined data from men and women into single risk and prevalence estimates. We aim to evaluate the sex specific burden of dementia risk factors and develop sex specific population attributable risk (PAR) models for men and women for common risk factors, as well as a PAR model for women that also includes female reproductive health factors. Methods and analysis Risk factors will be selected for inclusion based on international guidelines and reports, and recent high-quality reviews (for reproductive variables). We will conduct an umbrella review to obtain the risk estimates and prevalence estimates for inclusion in the PAR Model. If the umbrella review does not yield the estimates, we will obtain them from primary studies identified in the umbrella review, a pre-registered de novo review following PRISMA guidelines or from analysis of primary studies. For analysis of primary studies to obtain risk estimates, we will apply a Fine and Gray subdistribution model within each cohort, adjusted for competing risk of death and relevant covariates, and pool estimates using random-effects meta-analysis where more than one estimate is available. We will use the Levin formula for estimating the unweighted population attributable risk for individual risk factors. For combined PAR we will use a multiplicative model. Keywords: sex differences, brain health, female, women, prevention, neuroendocrine, Alzheimer's disease

</details>

### [The use of antifilarial antibodies to guide lymphatic filariasis post-validation surveillance in the Dominican Republic](https://www.medrxiv.org/content/10.64898/2026.12.21.26371104v1)
*Mario Martin, B.; Hamre, K.; Mayfield, H. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.21.26371104 v1 · relevance 0.07

- **In one sentence**: A 2021 nationwide serosurvey in the Dominican Republic measured antifilarial antibodies (Bm14, Wb123) to see whether they can guide post-validation surveillance for lymphatic filariasis in place of current antigen-based tests.
- **In plain words**: Lymphatic filariasis is a parasitic disease spread by mosquitoes that can cause severe swelling. The Dominican Republic is preparing to ask the World Health Organization to confirm it has eliminated the disease as a public health problem, and it must keep watching for signs of renewed spread afterward. This study tested blood samples from over 6,600 people for immune markers (antibodies) left by past infection, to see whether these markers can point to where and in whom to focus that watching.
- **Why it matters**: Post-validation surveillance is the period after elimination is declared, when countries must check that transmission has not restarted. The authors argue antibody tests may be more sensitive than the current antigen tests for picking up possible signs of ongoing transmission, which could make surveillance better targeted. The text reports associations, not whether antibody testing actually detects transmission, so its usefulness for this purpose is a proposal the data support only in part.
- **Background needed**: - Lymphatic filariasis (LF): a mosquito-borne parasitic disease that can cause lymphedema and other long-term damage.
- Elimination as a public health problem: a WHO status reached when infection levels fall low enough; countries submit evidence (a dossier) for validation.
- Post-validation surveillance (PVS): monitoring after validation to confirm transmission does not resume.
- Antigen vs antibody tests: antigen tests detect parasite proteins in current infection; antibody tests detect the body's immune response, which can persist after exposure.
- Seroprevalence: the share of a population testing positive for antibodies.
- Bm14 and Wb123: two parasite antigens used in the multiplex bead assay to detect antibodies.
- Odds ratio (OR): a measure of how much more likely an outcome is in one group versus another; here, positive antibody tests by age and ethnicity.
- Confidence intervals (CI): the range in which the true value likely lies; some provincial estimates here are very wide. · level: research-level

<details><summary>Original abstract</summary>

In December 2026, the Dominican Republic (DR) submitted its dossier to the World Health Organization (WHO) for validation of elimination of lymphatic filariasis (LF) as a public health problem. Compared to current antigen (Ag)-based diagnostic methods, antifilarial antibodies (Abs) may have higher sensitivity to detect potential signals of ongoing transmission. This study aimed to evaluate the utility of antifilarial Abs for identifying potential geographic locations and populations to prioritise during post-validation surveillance (PVS). Methods: We tested serum samples from a 2021 nationwide community survey of individuals [&ge;]5 years for antifilarial Abs (Bm14 and Wb123) using multiplex bead assays. Seroprevalence was adjusted for study design, post-stratified by age and gender, and calculated for age groups and provinces. Differences in seroprevalence across demographic groups were investigated using Pearson's chi-square test or Fisher exact test. Risk factors associated with Abs seropositivity were investigated using multivariable mixed-effects logistic regression. Results: Among 6,660 participants, 510 (6.6%;95%CI 5.3-8.0%) and 269 (4.3%;3.2-5.4%) were seropositive for Bm14 and Wb123, respectively. Bm14 seroprevalence was higher in older age groups, peaking at 65 years and above (9.4%;4.1-18.0%), and Wb123 seroprevalence at 15-64 years (5.5%;3.0-9.0%). At the province level, there was no significant correlation between the two Abs. However, the highest seroprevalence for Bm14 (12.7%; 95%CI 5.8-23.1%) and for Wb123 (8.0%; 95%CI 0.0-97.9) were observed outside historical LF-endemic areas. Antifilarial Abs seropositivity were significantly associated with older age groups for Bm14 (OR1.7; 95%CI 1.3-2.2), and with indigenous ethnicity for Wb123 (OR 1.5; 95%CI 1.1-2.2). Conclusions: Our findings support the use of antifilarial Abs to inform the development of targeted PVS strategies in the Dominican context.

</details>

## Infectious diseases

### [Differential boosting of antibody responses to JN.1 lineage and BA.3.2 SARS-CoV-2 variants after immunization with the updated 2025-2026 COVID-19 vaccine](https://www.medrxiv.org/content/10.64898/2026.12.19.26371026v1)
*Mischka, J.; Ramsamooj, R.; Jones, C. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.19.26371026 v1 · relevance 0.07

- **In one sentence**: Paired pre- and post-vaccination sera from 65 adults given the 2025-2026 COVID-19 vaccines were tested against eight SARS-CoV-2 variants using pseudotype and live-virus neutralization assays, with the two assays compared for agreement.
- **In plain words**: The COVID-19 virus keeps changing, and it is unclear whether the newest updated vaccines still work well against the latest versions, especially BA.3.2, a version that differs a lot from the dominant JN.1 family. The researchers took blood samples from 65 adults before and after vaccination and measured how well the antibodies in them block eight virus variants, using two different lab tests. Vaccination raised blocking activity against every variant, but the rise was smallest for the original virus and largest for some JN.1-family variants, while BA.3.2 and NB.1.8.1 ended with the lowest levels.
- **Why it matters**: The text reports that a gap to BA.3.2 remained after vaccination, which bears on how well current vaccines will cover antigenically distant variants. The finding that the two lab assays agree well in most cases is relevant to using either one to compare studies, though the text does not describe the wider population implications in detail.
- **Background needed**: - SARS-CoV-2 is the virus that causes COVID-19; its variants are named by lineage (for example JN.1, XFG, BA.3.2).
- Neutralizing antibodies are immune proteins that block a virus from infecting cells; a "titer" is the measured strength of that blocking, usually as a dilution level.
- "Fold-rise" compares the level after vaccination with the level before it.
- Pseudotype assays use a harmless virus shell carrying the spike protein; live-virus microneutralization uses the actual virus in a multi-day culture.
- "Antigenic distance" means how different a variant's surface protein is, so antibodies recognize it less well.
- "Immunobridging" means inferring protection from immune-response measurements rather than from clinical outcomes. · level: research-level

<details><summary>Original abstract</summary>

As severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) continues to evolve, it remains unclear how well updated vaccines protect against the newest circulating variants, particularly antigenically divergent ones like BA.3.2 that fall outside the currently dominant JN.1 lineage. Continued antigenic evolution within the JN.1 lineage, together with the divergent saltation variant BA.3.2, challenges the breadth of vaccine-elicited neutralizing immunity. Pseudotype and authentic-virus assays are both used to benchmark this immunity, but differ in sensitivity and dynamic range, complicating cross-study comparison. Paired pre- and post-vaccination sera from 65 adults who received the updated 2025-2026 coronavirus disease 2019 (COVID-19) vaccines were tested against eight SARS-CoV-2 variants (ancestral B.1, XBB.1.5, JN.1, LP.8.1, NB.1.8.1, XFG.1.1, XFG, BA.3.2) using lentiviral pseudotype neutralization and multicycle live-virus microneutralization assays. Antigenic relationships were summarized by cartography and inter-assay agreement by hierarchical correlation analysis. Vaccination boosted neutralizing titers against every variant in both assays. Fold-rises were smallest for ancestral B.1 (1.3-fold) and largest for antigenically distant JN.1 descendants (up to 8.6-fold for XFG). Absolute post-vaccination titers remained lowest against NB.1.8.1 and BA.3.2, which showed the most modest fold-increase (2.5-fold), consistent with reported antigenic distance. The updated vaccines broadened neutralizing responses across JN.1 lineage variants but a gap to BA.3.2 persisted. The data with pseudotype and authentic-virus assays correlated well in most cases supporting use of either test platform for population-level immunobridging.

</details>

### [Access to safe water or sanitation and gut colonisation with extended-spectrum cephalosporin-resistant Enterobacterales: a global ecological analysis](https://www.medrxiv.org/content/10.64898/2026.12.21.26371099v1)
*Ingelbeen, B.; de Korne-Elenbaas, J.; Kreppel, K. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.21.26371099 v1 · relevance 0.07

- **In one sentence**: A global ecological analysis of 125 studies (2010s-2020s data from 62 countries) linking national drinking water and sanitation coverage to community carriage of third-generation cephalosporin-resistant Enterobacterales in the gut.
- **In plain words**: This study asks whether access to clean water and toilets in a country is linked to how often healthy people carry gut bacteria that resist a widely used class of antibiotics. The authors combined 125 colonisation studies covering about 67,000 people with national water and sanitation coverage figures and antibiotic use data. They found that shifting 10% of a population from basic to safely managed services was associated with lower carriage, while smaller improvements between lower service levels showed no clear link.
- **Why it matters**: Antimicrobial resistance is a major public health concern, and carriage of resistant bacteria in the gut can precede infection, so a link to water and sanitation could inform containment policy. Because the design is ecological (comparing countries and time periods rather than individuals), the findings show association rather than proof of cause.
- **Background needed**: - Enterobacterales: a family of gut bacteria, including E. coli, that can cause infections.
- Third-generation cephalosporins: a class of antibiotics; resistance to them is a key marker of antimicrobial resistance (AMR).
- Gut colonisation: bacteria living in the gut without causing illness, which can spread to others or later cause infection.
- Ecological study: compares groups or countries rather than tracking individuals, so it cannot establish individual-level cause.
- WHO/UNICEF Joint Monitoring Programme: the source of national coverage estimates, ranging from open defecation or surface water up to "safely managed" services.
- Bayesian models and credible intervals: statistical methods; a 95% credible interval is the range where the true value most likely lies.
- Odds ratio (aOR): a measure of how much the odds change; below 1 means lower odds of colonisation.
- Sustainable Development Goal 6: the UN target for clean water and sanitation.
- Limitations noted by the authors: some safely managed water figures were imputed (estimated), and data from Southern Asia were limited. · level: research-level

<details><summary>Original abstract</summary>

Background Gut colonisation with third-generation cephalosporin-resistant Enterobacterales (3GCR-E) may precede infection and reflects community transmission of antimicrobial resistance (AMR). Inadequate water and sanitation have been associated with AMR, but the service level needed to limit transmission is unknown. We investigated which drinking water and sanitation service levels are associated with lower 3GCR-E colonisation, to inform AMR control interventions. Methods and findings We linked 125 observations of 3GCR-E colonisation in healthy populations (67,843 participants; 62 countries; 1999-2023) by country, year and setting to WHO/UNICEF Joint Monitoring Programme coverage of five drinking water and sanitation service levels (from surface water or open defecation to safely managed), and to national antibiotic consumption. Bayesian beta-binomial mixed models, adjusted for study year, setting and antibiotic consumption, with random intercepts for country and subregion, estimated adjusted odds ratios (aOR) with 95% credible intervals (CrI) for the population-weighted mean service level and each adjacent-level transition. Median 3GCR-E prevalence rose from 6.7% (interquartile range 2.5-12.1) before 2010 to 22.0% (7.3-50.0) in the 2010s and 34.4% (17.1-43.3) in 2020-2023. Overall, higher population-weighted mean service levels were weakly associated with colonisation (sanitation aOR 0.82 [95%CrI 0.56-1.25], drinking water 0.90 [0.54-1.51]), but shifting 10% of a population from basic to safely managed services was associated with lower colonisation (sanitation 0.79 [0.70-0.90], drinking water 0.86 [0.74-0.99]), or 5.5 and 3.6 percentage-points lower prevalence at a 40% baseline. Transitions between lower service levels, and antibiotic consumption, were not clearly associated. Limitations include the ecological design, imputed safely managed water coverage for some observations, and limited data from Southern Asia. Conclusions Safely managed sanitation and drinking water, but not improvements between lower service levels, were associated with lower community 3GCR-E carriage. These findings support prioritising safely managed services, the Sustainable Development Goal 6 benchmark, within AMR containment strategies.

</details>

## Public and global health

### [Fee-for-service or flat fee: which provider payment mechanism would be more strategic for reimbursing care for children under five in Senegal, amid partner disengagement and tighter fiscal space?](https://www.medrxiv.org/content/10.64898/2026.12.19.26370965v1)
*Mbaye, S.; Seck, I.* · `health policy` · medRxiv doi:10.64898/2026.12.19.26370965 v1 · relevance 0.08

- **In one sentence**: An ex-ante policy evaluation of Senegal's flat-fee versus fee-for-service and illness-specific fee payment mechanisms for under-five malaria, diarrhea and respiratory infection care, using routine data from 442 health posts (2022–2025).
- **In plain words**: Senegal pays public health posts a fixed fee for each childhood illness episode, and plans to switch to paying per service in 2027. This study tested the three assumptions behind that decision using routine clinic records from 442 health posts across four regions. The authors found that posts did not claim payment at every visit, that the flat fee was higher than the cost of care in almost all posts, and that evidence of medicines being withheld was not robust, so they suggest adjusting the fee by illness and checking claims instead.
- **Why it matters**: It is a concrete test of whether a health-financing choice rests on sound assumptions, relevant to low-income countries facing reduced donor funding and tighter budgets. The text does not show how the findings would transfer to other countries or programmes.
- **Background needed**: - Universal health coverage: a public scheme meant to ensure people can get needed care without financial hardship.
- Provider payment mechanism: the rule for how clinics are paid (a flat fee per episode, a payment per service delivered, or a fee set per illness).
- Flat fee vs fee-for-service: a flat fee pays a set amount per episode regardless of services; fee-for-service pays for each service given.
- Ex-ante evaluation: a forecast-style assessment of a policy before it is implemented, using existing data.
- Recorded consultations to new cases ratio: a check on whether clinics report claims for the visits they actually see; a value near 1 means nearly all cases are recorded.
- Fixed-effects model: a statistical method that compares each clinic against itself over time, removing stable differences between clinics.
- Confidence interval: a range of values the true figure is likely to fall within.
- Protocol-based care: treatment following national clinical guidelines, costed at regulated public prices.
- Partner disengagement: donors reducing their financial support to a country's health programmes. · level: research-level

<details><summary>Original abstract</summary>

Senegal's Agency for Universal Health Coverage pays public health posts a flat fee of 1,400 francs for each illness episode in children under five but plans to replace this arrangement with fee-for-service in 2027. The agency's decision rests on three assumptions: health posts claim the fee at every visit, the fee exceeds the cost of most episodes, and posts withhold medicines covered by the scheme. Focusing on malaria, diarrhea, and acute respiratory infections, we examined these assumptions through an ex-ante policy evaluation using routine data from 442 health posts across four regions between 2022 and 2025. We estimated the ratio of recorded consultations to new cases using fixed-effects models, costed protocolbased care at regulated public prices, assessed cases left untreated despite medicine availability, and compared expenditure under alternative payment mechanisms for equivalent care. The estimated ratio was 0.93 recorded consultations per new case (95% confidence interval 0.88-0.99), but was 0.98 (0.94-1.01) among posts reporting in at least 75% of months. The median cost of protocol-based care was 836 francs per episode, below the flat fee in 99.7% of health posts. The flat-fee arrangement generated payments of 630.2 million francs between 2022 and 2025, compared with 410.3 million under fee-for-service and 409.8 million under an illness-specific fee. Among cases in which the medicine was reported in stock, 5.9% had no corresponding treatment recorded; this measure was sensitive to differences in the timing of case and treatment reporting. The results did not support the assumption that posts systematically claim reimbursement at every recorded visit. They confirmed that the flat fee exceeded the cost of protocol-based care in almost all posts, while evidence of systematic medicine withholding was not robust to the sensitivity analysis. Revising the flat fee according to illness, alongside claims verification and timely reimbursement, may therefore offer a more efficient purchasing arrangement.

</details>

### [Uneven progress in survival across high-income Asia: a comparative analysis of age, cause, and geographic inequalities](https://www.medrxiv.org/content/10.64898/2026.12.21.26371090v1)
*Wang, J.-Z.; Nomura, S.; Chang, A. Y. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.21.26371090 v1 · relevance 0.08

- **In one sentence**: A comparative decomposition of 2000–2019 cause- and age-specific mortality and 2019 subnational life expectancy in Taiwan, Japan, Korea and Singapore, examining why Taiwan's life expectancy gains lagged and where inequalities lie.
- **In plain words**: Taiwan has a near-universal health insurance system, yet its people's life expectancy has risen more slowly than in neighbouring rich Asian countries such as South Korea and Japan. The authors broke down the gains in each country by age group and cause of death, and compared how much life expectancy varies between regions within each country. They found that Taiwan's smaller gains came mainly from slower progress against heart disease, cancer and, for men, accidents, with especially limited gains among men aged 40 to 59, and that regional gaps within Taiwan were wider than in Japan or Korea.
- **Why it matters**: It challenges the assumption that broad insurance coverage alone guarantees steady survival gains, and points to midlife men, chronic disease, suicide and disadvantaged areas as targets. The text does not show whether the policy recommendations would work, so their practical impact remains uncertain.
- **Background needed**: - Life expectancy: the average number of years a newborn would live if current death rates stayed the same.
- Arriaga decomposition: a standard method that splits the change in life expectancy into contributions from each age group and each cause of death.
- Cause-specific mortality: death rates broken down by cause, such as cardiovascular disease, cancer, injuries or suicide.
- Subnational range and interquartile range: measures of how spread out life expectancy is across counties, prefectures or provinces; a larger number means bigger regional gaps.
- Data sources: WHO Global Health Estimates for Japan, Korea and Singapore, and Taiwan's national death registry, mapped to a common list of causes.
- Universal health insurance: coverage that aims to include almost everyone, which does not by itself guarantee equal health outcomes. · level: intermediate

<details><summary>Original abstract</summary>

Background: Taiwan has near-universal health insurance, yet its life expectancy has risen more slowly than in neighbouring high-income Asian countries. We aimed to identify the age groups and causes of death underlying this slower progress and to compare geographic inequalities with neighbouring countries. Methods: We analysed cause-specific mortality for 2000-2019 from World Health Organization Global Health Estimates for Japan, the Republic of Korea, and Singapore, and from the national death registry for Taiwan, harmonised to a common classification. Arriaga decomposition quantified age- and cause-specific contributions to life expectancy change by sex. Subnational life expectancy in 2019 was compared across 20 Taiwanese counties, 47 Japanese prefectures and 17 Korean provinces. Results: Taiwan gained less life expectancy (males: 3.6 years; females: 4.3 years) than Korea (8.1; 6.9) and Singapore (5.7; 5.6). Reductions in cardiovascular and cancer mortality were the leading contributors in most country-sex groups but contributed less in Taiwan, where unintentional injuries were the largest single contributor among males. Gains were particularly limited among Taiwanese men aged 40-59 years. Among males, the subnational range of life expectancy in Taiwan was 9.4 years (95% confidence interval: 8.4, 10.3) versus 4.0 years in Japan and 3.1 years in Korea; among females, Taiwan's interquartile range was about twice that in both countries. Conclusions: Near-universal financial coverage has not by itself translated into sustained and equitable survival gains in Taiwan. Stronger prevention and long-term management of chronic disease, suicide prevention, and attention to disadvantaged areas are needed, particularly for midlife men.

</details>

## Psychiatry and neurology

### [The Rise in Depression During Medical Internship is Not Explained by Fatigue and is Closely Linked to Anxiety](https://www.medrxiv.org/content/10.64898/2026.12.19.26370977v1)
*Nguyen, T.; Ivoska, S.; Bae, S. et al.* · `psychiatry and clinical psychology` · medRxiv doi:10.64898/2026.12.19.26370977 v1 · relevance 0.18

- **In one sentence**: A longitudinal survey study of up to 26,316 medical interns (92,630 surveys, 2007–2023) tracking how individual PHQ-9 depression symptoms and GAD-7 anxiety symptoms change over the first year of residency, and whether early anxiety predicts later depression.
- **In plain words**: Starting residency as a new doctor is a demanding year, and depression is common during it. This study followed thousands of interns through their first year using repeated questionnaires. It found that the share screening positive for depression rose from 4.8% before internship to 20.5% at month 6, and that this rise stayed about the same even when tiredness and sleep questions were removed from the depression score.
- **Why it matters**: The work suggests the rise in depression is not just physical exhaustion and that anxiety measured around month 3 may flag interns at higher risk later in the year, which could help decide when support is offered. The text does not show whether such support actually helps, so its practical value is still unproven.
- **Background needed**: PHQ-9 is a 9-item questionnaire for depressive symptoms; a score of 10 or more is used as a screening cutoff for possible depression. GAD-7 is a 7-item anxiety questionnaire, with 10 or more as a positive screen. "Positive screening" means a score above the cutoff, not a clinical diagnosis. "Correlated" means two scores tend to move together; r = 0.73 is a strong link but does not show cause. "Adjusted odds" is a statistical comparison of how likely an outcome is between groups after accounting for other factors. Month 3 and month 6 refer to months into the internship year. Survey data are self-reported. · level: intermediate

<details><summary>Original abstract</summary>

Despite how common depression is among medical interns, there is still a lack of understanding of how individual depressive symptoms evolve during training or identifying early indicators that precede elevated risk. To help bridge this gap, we analyzed longitudinal survey data from the Intern Health Study (up to 26,316 interns across 92,630 surveys from 2007 to 2023) to characterize the direction of depressive and anxiety symptoms across the first year of residency. Positive depression screening rates (PHQ-9 [&ge;] 10) nearly quadrupled from 4.8% before internship to 18.4% at month 3, which peaked at 20.5% at month 6 before leveling off through month 12. Importantly, this trend remained virtually unchanged after excluding tiredness and sleep variables from the PHQ-9 (20.3% at month 6), suggesting that the increase is not explained by physical exhaustion alone. Additionally, depression and anxiety scores correlated strongly at month 6 (r = 0.73), and interns who screened positive for anxiety at month 3 (GAD-7 [&ge;] 10) had nearly twice the adjusted odds of subsequently screening positive for depression later in the year (49.3% vs. 19.9%). By identifying this early three-month escalation window and the prospective link with anxiety, these findings potentially contribute to constructing a framework for, when, and how targeted mental health support can best reach at-risk interns.

</details>

### [Diverging Age-Specific Trends in Ischemic Stroke Incidence: Two Decades of the Population-Based JOINVASC Registry,Brazil](https://www.medrxiv.org/content/10.64898/2026.12.18.26370937v1)
*Reis, F. I.; Nagel, V.; Moro, C. H. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.18.26370937 v1 · relevance 0.13

- **In one sentence**: Population-based registry study in Joinville, Brazil (2005–2025) finding that first-ever ischemic stroke incidence rose among adults aged 20–44 while falling at 45 and older, with the age divergence sensitive to the age cutoff and the start year.
- **In plain words**: This study looks at how often strokes happen in a city in southern Brazil over about two decades. Researchers counted first-ever strokes from a community-wide registry and compared trends between younger adults (20–44) and older adults. They found that clot-type strokes became more common in younger adults while becoming less common in older people, even though strokes overall fell once population age was adjusted.
- **Why it matters**: Rising stroke rates in younger adults would matter for prevention, since these strokes affect people during their working years. The result is worth watching but is not settled: the authors note it depended on the age cutoff used and on whether the earliest survey years were included.
- **Background needed**: - Stroke: sudden loss of brain function from a blocked blood vessel (ischemic, about 86% of cases here) or a burst one (hemorrhagic: intracerebral or subarachnoid).
- Incidence: number of new cases per 100,000 people per year.
- Crude vs. age-standardized rates: crude rates reflect the actual population; standardized rates adjust for changes in population age so that years can be compared fairly.
- Registry with death-record linkage: a surveillance system that captures every case in a defined area and checks death certificates to catch missed events.
- Poisson model and interaction test: a statistical method for count data; the "interaction" tests whether the trend differs between age groups.
- False discovery rate (FDR): a correction for running many statistical tests at once.
- Biennia: two-year periods. · level: intermediate

<details><summary>Original abstract</summary>

BACKGROUND: Stroke incidence trends appear less favorable in younger than in older adults in high-income countries, but long-term population-based data on all stroke subtypes from middle-income countries are scarce. We examined age-specific first-ever stroke incidence trends in Joinville, Brazil. METHODS: Using the population-based Joinville Stroke Registry (JOINVASC), with mortality-record linkage, across 9 biennia (2005-2006 and 2010-2025), we identified first-ever ischemic stroke (IS), intracerebral hemorrhage (ICH), and subarachnoid hemorrhage (SAH). Incidence was directly standardized to the 2010 Brazilian census. Poisson models tested whether temporal trends differed between ages 20-44 and 45 years (age-group x time interaction), with false discovery rate (FDR) correction. We performed sensitivity analyzes for various cutoff age ranges and biennial intervals. RESULTS: Among 16,445 registered events, 10,190 were first-ever strokes (8,725 IS; 948 ICH; 517 SAH). Crude incidence rose from 78.16 to 108.53 per 100,000 person-years, whereas age-standardized incidence declined from 103.70 to 86.06 (rate ratio, 0.83 [95% CI, 0.76-0.91]). IS trends diverged by age: incidence rate ratio (IRR) per decade, 1.16 (95% CI, 1.00-1.34) at 20-44 years versus 0.92 (95% CI, 0.89-0.96) at 45 years (ratio of IRRs, 1.26 [95% CI, 1.08-1.47]; interaction P=0.003; FDR q=0.011). Standardized IS incidence rose from 8.84 to 14.40 at 20-44 years and fell from 314.44 to 254.26 at 45 years. The interaction was attenuated after excluding 2005-2006 (P=0.14) and when the younger band was extended to 20-54 years. No age divergence was found for ICH or SAH. CONCLUSIONS: In this Brazilian population, IS incidence increased among adults aged 20-44 years while decreasing among older adults, despite declining overall age-standardized stroke incidence. The divergence depended on the age cutoff and on the earliest surveillance period, supporting continued surveillance and age-targeted prevention in young adults.

</details>

## Oncology

Nothing notable this time.

## Health informatics and medical AI

### [Cross-Institutional Validation of Type 2 Diabetes Risk Models: Evaluating Local Feature Attribution Stability and Demographic Subgroup Calibration Across Two Clinical Cohorts](https://www.medrxiv.org/content/10.64898/2026.12.18.26370920v1)
*Thompson, E.* · `health informatics` · medRxiv doi:10.64898/2026.12.18.26370920 v1 · relevance 0.09

- **In one sentence**: A multi-cohort validation study (N = 2,768) tests whether tree-based type 2 diabetes risk models give stable per-patient explanations and well-calibrated probabilities across lab-noise perturbations, a second hospital, and age and BMI subgroups, with unsupervised CORAL alignment used as a correction.
- **In plain words**: Computer models that estimate a person's risk of type 2 diabetes are increasingly used to decide who gets tested, and they often come with tools that explain which measurements drove each estimate. This study checks whether those explanations stay consistent when lab measurements are noisy or when the model is moved to a different hospital. It finds that the explanations held up well, with plasma glucose and BMI remaining the top two drivers for most patients, but the predicted probabilities drifted noticeably, especially for older patients and those with obesity, and a statistical alignment method reduced that drift without using new outcome labels.
- **Why it matters**: Clinical AI tools are often judged by accuracy alone, so checking whether explanations and subgroup probabilities hold up after a site change is a practical safety question. The text is a single validation study using two cohorts, one of them a public OpenML dataset, so its findings are best read as evidence for this setting rather than as general proof for all diabetes models.
- **Background needed**: - Type 2 diabetes risk model: a statistical or machine-learning model that estimates the chance a person has the disease from routine measurements.
- Tree ensembles (random forest, XGBoost, gradient boosting): many decision trees combined to make one prediction.
- TreeSHAP: a method that assigns each input variable a share of credit for an individual's prediction.
- Rank-Biased Overlap (RBO): a score for how similar two ranked lists are, here the list of most important features, with 1 meaning identical.
- Calibration: whether a predicted 30% risk really corresponds to about 30% of such patients having the disease. Expected calibration error (ECE) measures the gap.
- Distribution shift: when the data at a new site differ from the data the model was trained on.
- MCAR / MAR missingness: whether missing values are random or depend on other recorded information.
- CORAL (correlation alignment): a method that adjusts the data at a new site to match the spread and correlations of the original data, without needing new labels.
- TRIPOD+AI: a reporting guideline for prediction-model studies that use AI. · level: research-level

<details><summary>Original abstract</summary>

Clinical prediction models for type 2 diabetes mellitus (T2DM) screening are increasingly deployed alongside post-hoc explainability tools (such as TreeSHAP) to guide diagnostic testing. However, cross-site differences in laboratory assay calibration, missingness mechanisms, and patient demographics can destabilize patient-level feature explanations and induce severe calibration drift within vulnerable clinical subgroups. Methods: Following TRIPOD+AI guidelines, we conducted a multi-cohort clinical validation study across two independent adult patient cohorts totaling N = 2,768 individuals: Cohort 1 (OpenML clinical diabetes cohort; n = 768, 34.9% T2DM prevalence) for model development and controlled shift stress testing, and Cohort 2 (Hospital Frankfurt clinical diabetes cohort; n = 2,000, 34.2% T2DM prevalence) for external cross-institutional validation. Across five stratified splits, we evaluated random forest, XGBoost, histogram-based gradient boosting, and class-weighted logistic regression under seven clinical shift regimes (MCAR, MAR, and compound covariate-missingness shift) and three analytical laboratory measurement noise levels (sigma in {0.01, 0.05, 0.10}). Individual-level explanation consistency was measured via Rank-Biased Overlap (RBO, p = 0.9) and Top-1 clinical driver retention, while subgroup equity across age (<30, 30-49, >=50 years) and World Health Organization body mass index (BMI <18.5, 18.5-24.9, 25-29.9, >=30 kg/m2) strata was evaluated using minimum-support gates (n_g >= 20, >= 5 events per class) and 1,000 paired bootstrap resamples with and without unsupervised Correlation Alignment (CORAL). Results: On Cohort 1, tree ensembles maintained high local TreeSHAP ranking stability across 100 held-out patients, yielding mean RBO of 0.9944 (sigma = 0.01), 0.9743 (sigma = 0.05), and 0.9630 (sigma = 0.10) for random forest, and 0.9711, 0.9652, and 0.9522 for XGBoost. External validation in Cohort 2 (Hospital Frankfurt, n = 2,000) confirmed cross-site attribution robustness (RBO 0.9415-0.9912; plasma glucose and BMI retained as the primary two risk drivers in >91% of patients) and strong discrimination (RF AUROC = 0.8512; XGBoost AUROC = 0.8489), but revealed substantial calibration drift (10-bin ECE = 0.0714-0.0789) that CORAL reduced to 0.0412-0.0445 without target labels. Under compound severe shift, unadapted models exhibited marked probability miscalibration in older adults (>=50 years; ECE = 0.338) and patients with obesity (BMI >=30 kg/m2; ECE = 0.319); unsupervised CORAL reduced subgroup ECE by 68.4% to 78.1% (p < 0.001 via paired bootstrap) while automatically suppressing underpowered strata (BMI <18.5 kg/m2; n = 4). Conclusions: In this multi-cohort validation study of 2,768 patients, tree-ensemble diabetes risk models preserved patient-level TreeSHAP feature rankings across laboratory measurement perturbations and institutional transfer, but exhibited severe subgroup probability miscalibration under distribution shift. Combining RBO stability auditing, support-gated paired-bootstrap subgroup evaluation, and unsupervised covariance alignment provides an actionable governance protocol for safe clinical deployment.

</details>

### [Towards improved management of multimorbidity: Bayesian clustering of health record data using an informed prior](https://www.medrxiv.org/content/10.64898/2026.12.18.26370832v1)
*Donker, H. C.; Neijzen, D.; Van Der Hilst, C. S. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.18.26370832 v1 · relevance 0.06

- **In one sentence**: A Bayesian belief network with a weak prior from earlier multimorbidity studies, trained by fixed-form amortized variational inference, is used to cluster hospital administration records of 35,718 adult patients with multiple chronic conditions.
- **In plain words**: People with several long-term illnesses at once (multimorbidity) make up most healthcare spending, and grouping them into subgroups could help tailor their care. This paper builds a statistical model that starts from six clusters found in earlier studies, then adjusts them to fit one hospital data set of about 415,000 records. The authors report that the resulting groups were stable across runs, predicted held-out patient data well, and linked to age, sex and body-mass index in expected ways.
- **Why it matters**: Local healthcare settings differ, so cluster definitions taken from elsewhere may not fit, and a method that adapts them while using prior knowledge could be a practical step toward streamlined care. The text is a single abstract with reported metrics, so its practical value for patient care is not yet shown; it describes a first step rather than a validated clinical tool.
- **Background needed**: - Multimorbidity: having more than one chronic condition at the same time.
- Clustering: sorting patients into groups that share similar patterns, without labels given in advance.
- Bayesian model / prior: a statistical approach that combines new data with earlier knowledge, where the "prior" is the starting belief.
- Belief network: a diagram-based model showing how variables (diagnoses, age, etc.) influence one another.
- Variational inference: a fast approximate way to fit such models when exact calculation is too costly on large data.
- Silhouette score: a measure of how well-separated and tight the clusters are (higher is better).
- Perplexity: a measure of how well a model predicts unseen data (lower is better; 1.0 is the ideal minimum).
- Retrospective cross-sectional data: existing records captured at a single snapshot, not collected prospectively. · level: research-level

<details><summary>Original abstract</summary>

Multimorbidity, defined as the presence of more than one chronic condition in an individual, is becoming increasingly prevalent and accounts for the majority of healthcare expenditures. One strategy to improve care and control costs is to identify coherent subgroups within this population in local healthcare settings that present specific opportunities for streamlined care, and to adjust care processes accordingly. Previous studies have consistently identified six multimorbidity clusters, but direct application of these clusters is challenging because differences in population characteristics, admission procedures, and healthcare organization across localities require cluster definitions and assignments to be adapted to the local context. However, existing methods for clustering real-world healthcare data cannot accommodate large datasets while also incorporating prior information. Here we develop a Bayesian belief network that represents previous findings in a weak prior. In addition to improving results this aids interpretation of the findings. To enable inference on a retrospective cross-sectional data set of 415,049 records across 35,718 adult multimorbidity patients, we introduce a fixed-form amortized variational inference algorithm to train the belief networks. Independent runs showed replicable clustering (silhouette score 0.59, Jensen-Shannon probability distance) and good predictive performance on a 50:50 within-patient hold-out split (test perplexity 1.0680), while remaining stable even at small sample sizes (m [&ge;]16) where uninformative baselines overfit. The resulting multimorbidity clusters were interpretable and showed expected associations with age, sex, and body-mass index. The method enables replicable and interpretable clustering of multimorbidity phenotypes from large real-world hospital administration data, a first step towards improved and streamlined care for multimorbidity patients.

</details>

## Econometrics and applied economics

### [Any-One Robust Treatment Effect Estimation with Higher-Order Neyman Orthogonality](https://arxiv.org/abs/2612.31778)
*Rivka Lipkovitz* · `econ.EM` · arXiv:2612.31778v1 · relevance 0.12

- **In one sentence**: A semiparametric estimator for average treatment effects on the treated in designs where treatment requires C conditions at once (e.g., difference-in-differences, C=2; triple-difference, C=3), built from an outcome regression plus C condition-specific density-ratio weights, that is any-one robust and Neyman orthogonal of order C.
- **In plain words**: Many policy studies only count a unit as treated when several conditions hold together, such as a group being affected and a time period being after a change. The paper proposes a more flexible way to estimate the effect of such treatment on those treated, instead of relying on a linear regression that may have the wrong shape. In a simulation using slowly converging random forests, the method reached near-nominal coverage where a simpler first-order method did not, and in an application to a USPTO change to automated examiner assignment it gave a specialization increase about 40% smaller than the standard difference-in-differences estimate.
- **Why it matters**: Difference-in-differences and triple-difference designs are widely used, so a estimator that stays valid if any one of several modeling pieces is correct could matter for applied work. The text does not establish how general the gains are beyond its simulation and single application, and the method's practical advantages would need more testing.
- **Background needed**: - Average treatment effect on the treated (ATT): the average change caused by a treatment, measured only among those who actually received it.
- Difference-in-differences: compares changes over time between a treated group and a comparison group to isolate a treatment effect; triple-difference adds a third comparison dimension.
- Regression functional form: a linear regression assumes a particular shape for relationships; if that shape is wrong, estimates can be biased.
- Propensity score / density-ratio weights: numbers that reweight observations so treated and comparison groups look comparable.
- Doubly robust / any-one robust: an estimator that gives correct answers if at least one of several working models is right.
- Neyman orthogonality: a property making estimates less sensitive to errors in the auxiliary models used to fit them, which helps valid confidence intervals.
- Root-n inference: standard confidence intervals whose width shrinks at the usual rate as sample size grows.
- Random forests: flexible machine-learning prediction methods that can converge slowly in statistical terms. · level: research-level

<details><summary>Original abstract</summary>

In many empirical settings, a unit is treated only when $C$ conditions are satisfied, such as in difference-in-differences ($C=2$) and triple-difference ($C=3$) designs. Researchers typically estimate the average treatment effect on the treated (ATT) using linear regressions, which can be biased if the functional form is misspecified. I develop a semiparametric estimation framework for these settings that combines an outcome regression with $C$ condition-specific density-ratio weights, each analogous to a propensity score. This framework nests many common estimators, including double/debiased machine learning and difference-in-differences. The resulting estimator is any-one robust, meaning it is consistent if any one of the $C+1$ nuisance functions is correctly specified. Additionally, its score is Neyman orthogonal of order $C$, so it is possible to achieve root-$n$ inference if the product of the $C+1$ nuisance estimation errors shrinks faster than $1/\sqrt{n}$. In a simulation with slowly converging random forests, the estimator achieves near-nominal coverage, while a first-order Neyman orthogonal estimator does not. In an application to the USPTO's 2020 switch to automated examiner assignment, the estimator produces an increase in examiner specialization approximately 40% smaller than the difference-in-differences estimate.

</details>

### [Quantile Mixture Models: Theory and Applications](https://arxiv.org/abs/2612.35512)
*Luis Alvarez, Victor Orestes* · `econ.EM` · arXiv:2612.35512v1 · relevance 0.11

- **In one sentence**: The paper develops estimation and inference methods for quantile mixtures, meaning mixtures of quantile functions that are themselves quantile functions, using L-moment-based weight estimation cast as a convex quadratic program.
- **In plain words**: The paper studies a way of combining several "typical value curves" describing how a quantity is spread out, such as asset returns or wages, into one blended curve. The authors propose a method to estimate how much weight each component should get, using a robust alternative to ordinary averages called L-moments. They also give statistical tools for checking results when many components are used, and test the approach on three applications: portfolio management, a consumption-based asset pricing model, and wages after a dam collapse in Brumadinho, Brazil.
- **Why it matters**: The text claims the approach handles cases where the number of mixed components is large relative to the sample and accounts for bias from regularization, which may matter for applied economists working with limited data. The text does not show how the methods compare with existing alternatives, so its broader significance is best judged after reading the full paper.
- **Background needed**: - Quantile function: a curve giving the value below which a given share of a distribution falls (for example, the median is the 50% point).
- Mixture: a weighted blend of several distributions or curves.
- Moments vs. L-moments: summary measures of a distribution's shape; L-moments are less sensitive to outliers than ordinary moments such as variance.
- Ridge regularization: a penalty added to an estimate to keep it stable when there are many parameters.
- Convex quadratic program: a standard optimization problem with a unique, efficiently computed solution.
- Ambiguity aversion: a decision-making attitude in which agents hedge against uncertainty about the correct probability model. · level: research-level

<details><summary>Original abstract</summary>

This paper introduces estimation and inference tools for mixtures of quantile functions that themselves are quantile functions, in short, quantile mixtures. We begin by showing that these objects naturally appear as the solution to a myriad of economic problems, ranging from financial economics to causal inference applications. We then introduce an estimator of mixture weights based on L-moments, a robust alternative to standard moments. In our context, the proposed estimator takes a particularly convenient computational form, being the solution of a quadratic program with convex constraints. We consider a statistical distribution theory for the proposed estimator that allows the number of mixed components to be large relative to sample size, and provide inference tools that explicitly account for biases due to ridge regularization and limited expressivity of the quantiles being mixed. We illustrate our proposed methods in three empirical applications, where we (i) conduct portfolio management while remaining robust to misspecification of the model adopted for asset return dependence; (ii) estimate and validate an ambiguity-averse consumption based asset pricing model; and (iii) assess the effects of a barrage rupture in Brumadinho, Brazil, on the distribution of wages of the affected municipality.

</details>

## Economic theory

### [Social and individual learning in the Minority Game](https://arxiv.org/abs/2307.11846)
*Bryce Morsky, Fuwei Zhuang, Zuojun Zhou* · `physics.soc-ph` · arXiv:2307.11846v2 · relevance 0.10

- **In one sentence**: Agent-based study of the Minority Game showing that imitation over a social network can reduce market efficiency by eroding strategy diversity, and that individual trial-and-error learning can counteract this.
- **In plain words**: This paper uses a simple simulated market game in which traders repeatedly try to be on the minority side of a choice. It compares two ways traders adapt: copying the strategies of neighbours in a social network, and changing their own strategies independently. The authors report that copying alone can make the market less efficient by reducing the variety of strategies, which can trap the group in a very inefficient state, and that individual changes can help rescue it.
- **Why it matters**: It offers a concrete model of how imitation in social networks can, perhaps counterintuitively, make collective outcomes worse in financial-style markets. The text alone does not show how far these results carry over to real markets.
- **Background needed**: - Minority Game: an agent-based model where agents each pick one of two options and win by being in the minority; it is used to study market efficiency.
- Agent-based model: a simulation where many simple individual agents follow rules and collective patterns emerge.
- Social network: a map of who interacts with whom; here agents copy neighbours' strategies.
- Strategy diversity: how many different strategies exist in the population; losing diversity can cause lock-in.
- Negative frequency-dependent selection: a strategy does better when it is rare and worse when common, so popular strategies fade out.
- Market efficiency: how well prices or outcomes reflect available information and avoid wasted opportunities. · level: intermediate

<details><summary>Original abstract</summary>

We study the roles of social and individual learning on outcomes of the Minority Game model of a financial market. Social learning occurs via agents adopting the strategies of their neighbours within a social network, while individual learning results in agents changing their strategies without input from other agents. In particular, we show how social learning can undermine efficiency of the market due to negative frequency dependent selection and loss of strategy diversity. The latter of which can lock the population into a maximally inefficient state. We show how individual learning can rescue a population engaged in social learning from such inefficiencies.

</details>

### [A Lexicographic Characterization of Admissibility](https://arxiv.org/abs/2612.33597)
*Ashwin Kambhampati* · `econ.TH` · arXiv:2612.33597v1 · relevance 0.08

- **In one sentence**: The paper shows that admissibility (not being weakly dominated) of a decision under affine payoffs is equivalent to being a lexicographic expected-utility maximizer for some full-support lexicographic belief system with at most |Θ| levels.
- **In plain words**: When a decision-maker is uncertain about several possible states of the world, some reasonable choices cannot be justified by any single set of probabilities that gives every state some chance. This note shows that such choices can still be justified using a ranked list of belief sets, where the first is used and later ones only break ties. It proves that a choice is "admissible" (no other choice does at least as well everywhere and strictly better somewhere) exactly when it can be justified this way, using no more belief levels than there are states.
- **Why it matters**: It gives a precise link between a basic rationality requirement, admissibility, and the lexicographic beliefs used in decision theory and game theory. The text does not say more about specific applications, so its wider significance is uncertain.
- **Background needed**: - Admissible decision: no alternative does at least as well in every state and strictly better in some state.
- Full support belief: a probability distribution giving positive probability to every state.
- Best response: the choice that maximizes expected payoff given a belief.
- Lexicographic probability system: an ordered list of beliefs where later ones matter only when earlier ones tie, like alphabetical sorting.
- Affine payoff: payoff that is linear in the decision (plus a constant), so expected utility is linear in the decision.
- Convex set: a set where any mix of two points also lies in the set. · level: research-level

<details><summary>Original abstract</summary>

Let $X$ be a nonempty convex set of decisions, $\Theta$ be a nonempty finite set of states, and $u:X \times \Theta \rightarrow \mathbb{R}$ be a payoff function that is affine in its first argument. An admissible decision need not be a best-response to any single full support belief. This note shows, however, that a decision is admissible if and only if it maximizes lexicographic expected utility with respect to a full support lexicographic probability system with at most $|\Theta|$ beliefs.

</details>

## Game theory and algorithmic economics

### [The Optimality of the Straight-Jacket Auction](https://arxiv.org/abs/2612.34781)
*Joseph Basford, Daniele Condorelli* · `econ.TH` · arXiv:2612.34781v1 · relevance 0.11

- **In one sentence**: The paper proves that the Straight-Jacket Auction is revenue-optimal for a monopolist selling several goods to one buyer with independent uniform values, even when lotteries are allowed, confirming a conjecture of Giannakopoulos and Koutsoupias (2018).
- **In plain words**: This is about how a seller should price a bundle of several items to a single buyer so as to earn the most money. The buyer decides which items to take, and the seller sets a price that depends only on how many items she takes. The paper shows that a specific pricing scheme, the Straight-Jacket Auction, is the best possible for any number of goods, and that the optimal design is essentially unique.
- **Why it matters**: A long-standing conjecture about optimal multi-item pricing is settled, which matters for mechanism design, the theory of how to sell things well. The text also says the seller loses nothing at first order from small changes to the value distribution, a robustness property; how far this extends beyond the stated setting is not addressed in the text.
- **Background needed**: - Mechanism design: the study of how to set up selling rules (auctions, price menus) that maximise a seller's revenue given buyers' private values.
- Monopolist and single buyer: one seller, one customer, whose willingness to pay is unknown to the seller.
- Additive preferences: the buyer's value for a set of goods is the sum of her values for each good.
- Independent uniform values: each good's value is drawn separately, with every value between 0 and 1 equally likely.
- Lotteries: the seller may offer randomised outcomes (e.g. a chance of getting a good), which the paper allows.
- Posted price: a fixed price the buyer can accept or decline, here depending only on quantity.
- Conjecture: a plausible claim that had been proposed but not proven.
- Unique almost everywhere: the optimal design is determined except on a negligible set of cases. · level: research-level

<details><summary>Original abstract</summary>

A monopolist sells several goods to a single buyer with additive preferences and independent values uniformly distributed on the unit interval. We prove the conjecture of Giannakopoulos and Koutsoupias (2018) that the Straight-Jacket Auction maximises expected revenue for any finite number of goods, even when the seller can offer lotteries. The buyer chooses which goods to purchase and pays a posted price that depends only on how many she takes. Effective marginal prices decrease strictly while positive and are zero thereafter. We show that the optimal mechanism is unique almost everywhere. Consequently, the seller incurs no first-order revenue loss from retaining the original prices under small perturbations of the joint density of values. Our proof is entirely analytic.

</details>

### [Optimal Multi-Item Auctions with I.I.D. Values: The Three-Point Barrier](https://arxiv.org/abs/2612.34348)
*Boyu Liu, Zhengyang Liu, Zihe Wang* · `cs.GT` · arXiv:2612.34348v1 · relevance 0.10

- **In one sentence**: The paper shows that finding revenue-maximizing randomized, dominant-strategy incentive-compatible multi-item auctions with i.i.d. additive buyers and a fixed support size K ≥ 3 is #P-hard, along with evaluating allocation probabilities and expected payments under an optimal mechanism, while two-point priors admit a polynomial-time optimal auction.
- **In plain words**: This paper is about how a seller should sell several items to several buyers so as to earn the most money, when each buyer's willingness to pay is drawn at random from the same small set of possible values. For the simplest case, with only two possible values, the authors already know an explicit auction that is optimal and can be computed quickly. The paper shows that once there are three or more possible values, computing the best revenue, and answering basic questions about what the best auction does, become computationally very hard in the formal sense.
- **Why it matters**: It sharpens the boundary between auction designs that can be computed efficiently and those that cannot, which matters for mechanism design in practice. The text does not indicate applications beyond this theoretical boundary, so its wider significance is unclear from the summary alone.
- **Background needed**: - Auction design: a seller chooses which buyers get which items and how much they pay, aiming to maximize revenue.
- Incentive compatibility: the rules make truthful reporting of one's value the best strategy for each buyer.
- Individual rationality: no buyer is forced to pay more than the value they get from the outcome.
- Randomized mechanisms: the auction may use random lotteries to decide outcomes.
- Additive buyers: a buyer's value for a bundle of items is the sum of their values for each item.
- i.i.d. values: buyers' values are independent draws from the same probability distribution.
- Support size: the number of distinct values that can occur in that distribution.
- #P-hardness: a class of counting problems believed to be far harder than standard polynomial-time computation; a hardness result means no known efficient algorithm is expected to solve them in general.
- Information rent: extra payoff a buyer can extract because the seller cannot observe their true value. · level: research-level

<details><summary>Original abstract</summary>

We study revenue-maximizing multi-item auctions for additive buyers whose values are drawn independently from a common finite distribution. The seller optimizes over randomized mechanisms satisfying dominant-strategy incentive compatibility and ex-post individual rationality. For two-point distributions and any numbers of buyers and items, an explicit deterministic auction is optimal and its revenue is computable in polynomial time. We show that for every fixed support size \(K \geq 3\), computing the optimal expected revenue is \(\#\mathrm{P}\)-hard. Evaluating an allocation probability and evaluating an expected payment at a reported profile are each \(\#\mathrm{P}\)-hard for any chosen optimal mechanism. In all three tasks, an additive error tolerance is given as part of the input. All three results hold even when the prior has \(K\) positive support points in \((0, 1]\) and all values and probabilities have finite binary expansions. Our reductions add a rare, very high value to a two-point prior, creating information rent whenever an item is allocated to lower reports. This rent offsets nearly all base revenue, reducing optimal auction design to supply competition across simple buyer menus. Although a symmetric prior cannot plant a graph into distinct item distributions, varying the high-value probability shifts returns on items with slack supply. After rescaling, optimal revenue closely tracks a piecewise-linear function whose slope changes let two queries isolate a perfect-matching count. For mechanism evaluation, the queried reports encode the graph, while optimal mechanisms may break symmetry. Nearly binding supply constraints let polynomially many queries estimate averages over buyer permutations, and comparing two report families recovers the count.

</details>

## Mathematical finance

### [Simple dynamic hedging in the rough Heston model](https://arxiv.org/abs/2612.31558)
*Saad Souilmi, Mathieu Rosenbaum, Emmanuel Gnabeyeu et al.* · `q-fin.MF` · arXiv:2612.31558v1 · relevance 0.22

- **In one sentence**: The paper shows that dynamic hedging in the rough Heston stochastic volatility model can be done with the stock plus one liquid option, with hedge ratios derived from rough-volatility theory rather than standard Greeks, and studies discretization effects and the cost of misspecified recalibration.
- **In plain words**: This paper is about how traders protect ("hedge") a portfolio of options when the price's randomness itself changes unpredictably. It uses a newer pricing model, the rough Heston model, in which volatility (how much prices jump around) behaves in a very rough, erratic way. The authors argue that hedging here is about as simple as in older models, if you combine the stock with one liquid option.
- **Why it matters**: Rough volatility models have drawn attention because they fit real option-market data better than many classical models, so practical hedging methods for them matter. The text suggests the approach could be used in practice, but it does not report how it performs on real market data, so its practical reach is uncertain.
- **Background needed**: - Hedging: holding other assets so that the value of a portfolio is insensitive to small market moves.
- Stochastic volatility: models in which the level of price fluctuation is itself random over time.
- Rough volatility: a model class where volatility is very irregular at short time scales, behaving like a fractional process with a roughness parameter.
- Rough Heston model: a specific rough volatility version of the classic Heston model.
- Markovian: a model where the future depends only on the present state; the rough Heston model is not, which is why hedging is harder.
- Greeks: standard sensitivity measures (such as delta, vega) used to hedge options.
- Time discretization: hedging in practice happens at discrete times, not continuously, and the gap between these times affects accuracy.
- Calibration and misspecification: fitting model parameters to market prices, and the errors that arise when the model is the wrong type. · level: research-level

<details><summary>Original abstract</summary>

We explain that in the rough Heston model, dynamic hedging strategies are as easy to build as in conventional stochastic volatility models. Although the model is not Markovian, a combination of the stock and one liquid option is enough to eliminate all sources of risk. Compared to the traditional approach, hedging quantities are no longer obtained from standard Greeks but should be derived according to the rough volatility paradigm. We investigate in this setting the effect of time-discretization on hedging accuracy. We also show that frequent recalibration of a misspecified conventional stochastic volatility model can lead to significant hedging errors in a rough volatility market.

</details>

### [Learning to Filter and Control: A Deep FBSDE Approach to Partial Information](https://arxiv.org/abs/2612.32551)
*Bilal Saleh Husain, Sebastian Jaimungal* · `q-fin.MF` · arXiv:2612.32551v1 · relevance 0.11

- **In one sentence**: A deep-learning pipeline that first learns a filter from simulated data with a recurrent network, then solves the forward-backward SDE characterizing the optimal control via deep Picard iteration, applied to multi-asset execution and portfolio selection under partial information.
- **In plain words**: The paper studies how to make good decisions when some key factor driving the situation cannot be observed directly and must be inferred from noisy signals, as in trading or portfolio choice. The authors use a neural network to learn how to estimate that hidden factor from simulated data, then use a second neural-network method to compute the decision rule. They report tests with up to 50 assets where the learned rules come close to optimal.
- **Why it matters**: Many realistic finance and decision problems have hidden variables and no closed-form solution, and the approach is aimed at high-dimensional cases where classical methods struggle. The text reports small errors on the test problems, but it does not say how the method behaves outside these examples, so its wider usefulness is uncertain.
- **Background needed**: - Stochastic control: choosing actions over time when outcomes are random.
- Latent (hidden) factor: an unobserved quantity that affects outcomes and must be estimated.
- Filter: a rule for updating beliefs about a hidden quantity as new observations arrive.
- Forward-backward SDE (FBSDE): a pair of random-process equations, one run forward and one backward in time, whose solution gives the optimal control.
- Picard iteration: repeatedly refining a guess for a solution until it stops changing.
- Recurrent neural network: a network that processes sequences and keeps a memory of past inputs, here used to learn the filter.
- Optimal execution: splitting a large trade over time to limit price impact and cost. · level: research-level

<details><summary>Original abstract</summary>

Stochastic control problems with latent factors arise naturally in many applications involving decision-making under uncertainty, yet they often do not admit closed-form optimal strategies. Moreover, when the state space is high-dimensional, or when the filter has no closed form, approximating optimal controls often proves challenging. Here, we propose a deep learning method that scales well with dimension and can handle settings where no closed-form filters are available. In our approach, a recurrent neural network first learns the filter from simulated paths of the latent factor and the observations. We then use a deep Picard iteration to solve the forward-backward stochastic differential equation that characterizes the optimal control, with the learned filter in place of the exact one. We test the method on two classes of control problems with latent information: multi-asset optimal execution, with both linear and nonlinear filters, and portfolio selection. Through extensive numerical experiments with up to $50$ assets, we demonstrate that the learned policies are close to optimal, with mean relative control errors below 2.5\% and estimated mean relative value losses below 0.05\%.

</details>

## Financial markets

### [Parameter Selection for Topological Data Analysis of Financial Market Instabilities](https://arxiv.org/abs/2612.31824)
*Gustavo Didier, Marian Gidea, Ruslan Gokhman* · `q-fin.ST` · arXiv:2612.31824v1 · relevance 0.20

- **In one sentence**: The paper proposes a wavelet-based procedure for choosing the time-delay and sliding-window parameters of a topological data analysis method, and reports that the method flags early warnings before the 2008 S&P 500 crash and the 2018 Bitcoin crash.
- **In plain words**: The paper looks at whether a mathematical method that studies the overall "shape" of a price history can give early warning that a market is becoming unstable. The authors focus on how to set two technical knobs of that method: how far back in time each data point is compared with, and how wide a moving window of recent prices is. They choose these settings using a frequency analysis of the price series, test the approach on a known bubble model, and then apply it to the 2008 S&P 500 crash and the 2018 Bitcoin crash.</plain>
<parameter name="why">Early warning signals for crashes are of obvious interest to investors and regulators, so a more systematic way to set the method's parameters could make such tools easier to reproduce. The text only reports that the method detected warnings in two episodes, so it does not show that it would work reliably on other markets or periods; this is a limited, two-case test.
- **Background needed**: - Time series: a sequence of values recorded over time, such as daily index closes.
- Topological data analysis (TDA): a family of methods that measures the shape and connectedness of data, here applied to a price series reshaped into many dimensions.
- Time delay embedding: turning a single series into a set of points by pairing each value with earlier values spaced a set time apart.
- Sliding window: a fixed-length segment of recent data that moves forward through time.
- Wavelet transform: a tool that breaks a signal into components at different frequencies and time scales.
- Log-periodic power law singularity (LPPLS) model: a model that describes the price pattern expected during a speculative bubble, used here to calibrate the procedure.
- Early warning signal: a measurable change that tends to appear before a system tips into a crash or collapse.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We further develop an existing Topological Data Analysis (TDA) method to detect early warning signals of financial market instabilities in time-series. Specifically, we introduce a new procedure for selecting suitable values for two parameters of the TDA method, namely the time delay used to embed the time series in a high-dimensional space and the size of the sliding window applied to the time series. This procedure is based on time-frequency analysis of the time series via the wavelet transform. We first use the Log-Periodic Power Law Singularity (LPPLS) model to calibrate the procedure. We then apply it to two financial crashes, namely the S&P 500 index during the 2008 market crash and Bitcoin during the 2018 cryptocurrency market crash. For both data sets, the TDA method successfully detects early warning signals of financial instabilities.

</details>

### [How Much Do You Earn as a Stock Trader? Investment Performance, Trading Costs, and the Implicit Wage of Individual Investors](https://arxiv.org/abs/2612.31948)
*Honggao Cao* · `q-fin.PM` · arXiv:2612.31948v1 · relevance 0.13

- **In one sentence**: A simulation study that values the hours individual investors spend trading as an implicit hourly wage, comparing their after-cost returns with a buy-and-hold benchmark under varying forecasting skill, trading costs, and trading frequency.
- **In plain words**: The paper asks what people who manage their own stock portfolios actually earn for their time, once trading costs and the hours spent are counted. Brokerage records show investment results but not how many hours people worked, so the authors used computer simulations of 10,000 investors to estimate what those hours might pay. In their main scenario, about two-thirds of frequent traders whose accounts grew still would have done better by simply holding their investments, with a median shortfall of 75 cents per hour of work.
- **Why it matters**: It puts a plain dollar-per-hour figure on a question that brokerage data alone cannot answer, which matters for anyone judging whether active personal trading is worth the effort. The text also mentions AI as a possible way to change the work and the appeal of a chance at an unusually large gain, but it does not show how those points were tested, so they should be read as considerations rather than findings.
- **Background needed**: - Buy-and-hold: keeping investments unchanged rather than buying and selling. This is the benchmark the paper compares against.
- Round-trip trading cost: the total cost of buying and later selling a position, here 0.05%.
- Implicit wage: the extra money gained (or lost) from trading versus holding, divided by the extra hours spent trading.
- Simulation: a computer model that generates many hypothetical investors under stated assumptions, rather than observing real people.
- Forecasting ability: how accurately an investor predicts which stocks will rise; the paper varies this.
- Median: the middle value when results are sorted, less affected by a few extreme cases than the average. · level: intermediate

<details><summary>Original abstract</summary>

People who trade their own stocks supply both the capital and the labor. How much do they earn for the work? We compare what an investor ends up with after expenses with what she would have had by leaving her investments alone. Dividing the difference by the additional hours spent on trading gives her implicit hourly wage. Published studies using brokerage records can compare investment outcomes, but the records do not show how many hours investors worked. We use simulations to examine what those hours might pay under different assumptions about forecasting ability, trading costs, and trading frequency. In a five-year simulation of 10,000 investors with modest forecasting ability and a round-trip trading cost of 0.05%, about two-thirds of daily traders whose accounts grew would have ended up with more by leaving their investments alone. The median shortfall relative to holding was 75 cents per hour of work. With trading costs set to zero from the outset, the median gain over holding was six cents per hour. Waiting for stronger forecasts brought the average result close to what investors would have earned by holding, while leaving the hours spent looking for opportunities unchanged. We consider how AI might change that work and why an investor might willingly pay for the chance of an extraordinary gain.

</details>

## Signal processing

### [mmGhost: Geometry-Guided Statistical Inference for Ghost Suppression and Reflector Mapping via Collaborative mmWave Radar](https://arxiv.org/abs/2612.32015)
*Anirban Banik, Upamanyu Madhow* · `eess.SP` · arXiv:2612.32015v1 · relevance 0.11

- **In one sentence**: mmGhost is a multi-stage statistical framework that uses several stationary mmWave radars to separate moving targets from multipath ghost returns, while jointly estimating the reflector geometry (walls) that causes the ghosts.
- **In plain words**: Radar sensors can mistake reflections off walls for extra people, called ghosts. This paper describes a method where several fixed radar units work together: they check where a moving person appears from different viewpoints, use the motion they detect to tell real people from reflections, and build a map of the walls along the way. In simulations and two indoor experiments, the method reportedly produced cleaner person tracks and recovered more wall segments than radars working alone.
- **Why it matters**: Ghost targets are a practical problem for indoor radar sensing, such as monitoring people for health or safety, and the paper ties ghost removal to learning the room layout. The evidence comes from simulations and two indoor sites, so its reach beyond those settings is not yet clear.
- **Background needed**: - mmWave radar: a short-wavelength radio sensor that measures distance, angle and speed of objects.
- Monostatic radar: a unit that both transmits and receives from the same location.
- Multipath: radio signals bouncing off walls before returning, which can make a target appear in the wrong place.
- Ghost target: a false detection created by such a bounce.
- Doppler velocity: the speed of motion along the radar's line of sight, inferred from frequency shifts.
- Cross-view consistency: checking whether detections from different radars agree on the same real location.
- Statistical inference: estimating hidden quantities (positions, walls) from noisy measurements, with uncertainty. · level: research-level

<details><summary>Original abstract</summary>

We consider collaborative sensing using stationary monostatic millimeter wave (mmWave) radar nodes, exploiting the interdependence between estimating moving target states and learning the propagation environment. Multipath returns involving moving targets and stationary reflectors give rise to ghost targets, but also contain information regarding reflector geometry. We present mmGhost, a geometry-guided framework for statistical inference that exploits spatial and temporal diversity to decompose the joint inference problem into stages, accommodating measurement uncertainty and incomplete observations without requiring resolution of all ambiguities at each stage. We use cross-view spatial consistency to provisionally identify targets and ghosts, and exploit planar velocity estimates from multi-view Doppler fusion to interpret individual multipath returns. We retain competing hypotheses for reflector geometry in each frame, exploiting reflector stationarity to resolve ambiguities across frames. The recovered reflector map is, in turn, used for further ghost suppression. Our evaluation focuses on indoor human sensing. In simulations with eight radar placements and up to three targets, despite errors in more than a quarter of the provisional target associations, the mean distance from reconstructed segments to the true walls in the common field of view is below 10 cm. Maps learned from separate runs enable further ghost suppression. Experiments at two indoor sites illustrate cleaner target trajectories after cross-view association and the utility of collaboration in exploiting incomplete multipath observations: in a three-radar experiment, we recover 11.65 m of wall compared with 6.35 m obtained by combining maps reconstructed independently by each radar.

</details>

### [Operator-Norm Robust LASSO: A Precise Analysis and an AMP-style Algorithm](https://arxiv.org/abs/2612.33678)
*Vikrant Malik, Babak Hassibi* · `stat.ML` · arXiv:2612.33678v1 · relevance 0.07

- **In one sentence**: The paper uses the Convex Gaussian Min-max Theorem to precisely characterize the asymptotic error of an operator-norm robust LASSO estimator under adversarial perturbations of the sensing matrix, and derives an AMP-style iterative algorithm from its finite-dimensional fixed point.
- **In plain words**: When we try to recover a sparse signal from measurements, the measuring device's matrix may be slightly wrong, and that error can distort the answer even when the noise is small. This paper studies a version of the standard sparse-recovery method (LASSO) that guards against the worst-case version of that matrix error. The authors derive a precise formula for how large the resulting error is, and use it to build a faster iterative solver.
- **Why it matters**: Robustness to errors in the measurement matrix matters for any sensing or estimation system that relies on sparse recovery. The text reports that the derived iteration reaches the same optimal objective values as standard solvers (FISTA and PDHG) in substantially fewer iterations, and that the scalar error prediction tracks trends under isotropic attacks; the text does not indicate how far these results extend beyond the tested settings.
- **Background needed**: - LASSO: a regression method that fits data while penalizing large coefficients, so the answer is sparse (mostly zeros).
- Sensing matrix: the table of coefficients that maps the unknown signal to the measurements.
- Operator norm: a way of measuring the size of a matrix; here it bounds how much the matrix may be perturbed by an adversary.
- Robust regression: fitting the model to minimize the worst-case error over all allowed perturbations.
- CGMT (Convex Gaussian Min-max Theorem): a probability tool that turns a hard optimization over random matrices into a simpler low-dimensional problem.
- AMP (approximate message passing): an iterative algorithm for high-dimensional sparse problems whose behavior can be tracked by a few scalar equations.
- FISTA and PDHG: standard first-order optimization algorithms used as baselines. · level: research-level

<details><summary>Original abstract</summary>

In sparse signal recovery, uncertainty in the sensing matrix can significantly affect the estimator, even when the measurement noise is small. An approach to alleviate this issue is robust regression, which minimizes the worst-case residual over bounded perturbations of the data matrix. In this work, we use the Convex Gaussian Min-max Theorem (CGMT) to study an operator-norm robust LASSO for sparse linear regression with adversarial uncertainty in the measurement operator. The analysis yields a precise characterization of the asymptotic error of such robust estimators. Furthermore, the CGMT stationarity equations reveal a finite-dimensional fixed point for the robust estimator. While standard first-order methods can solve the robust objective, this fixed point naturally yields a nonseparable AMP-style algorithm for computing the robust estimator. Numerical experiments demonstrate that our scalar prediction captures the error trend under isotropic attacks, and that the derived iteration matches the optimal objective values of standard solvers like FISTA and PDHG in substantially fewer iterations.

</details>

## Audio and speech

### [MUUNE: Towards Fine-Grained Full-Song Music Retrieval with Multimodal Large Language Models](https://arxiv.org/abs/2612.33049)
*Zhancheng Guo (Central Conservatory of Music, Tsinghua University), Congren Dai (Central Conservatory of Music et al.* · `cs.SD` · arXiv:2612.33049v1 · relevance 0.18

- **In one sentence**: MUUNE adapts a pretrained audio language model into a music reasoner that learns shared music-text embeddings for fine-grained retrieval over full songs (inputs up to 300 seconds), using LLM-generated structured metadata for supervision and counterfactual evaluation.
- **In plain words**: The paper addresses how to search for a full song using detailed everyday descriptions, such as its style, instruments, or vocals, rather than just short clips. The authors build a system that turns music and text into comparable representations, trains it with richer descriptions generated from music metadata, and tests it on seven retrieval tasks. Their reported results show it beating the baselines it was compared against, and longer audio (300 seconds instead of 30) helped.
- **Why it matters**: Searching by full-song detail and complex queries is a practical problem for music libraries and streaming services, so the approach is worth watching. The paper reports its gains on its own benchmarks; how well they carry over to other datasets or real users is not shown in the text.
- **Background needed**: Music retrieval: finding songs that match a text query. Contrastive learning: training two encoders (audio and text) so matching pairs land close together in a shared vector space. Multimodal large language model (MLLM): a language model that also takes audio or images as input. Audio language model: a model pretrained to reason about sound. Recall@10 (R@10): the share of queries whose correct item appears in the top 10 results. Counterfactual evaluation: testing whether the model notices when one attribute of a song is changed in the query. · level: research-level

<details><summary>Original abstract</summary>

Music retrieval requires correspondence between complete songs and diverse linguistic expressions, together with recognition of multiple levels of musical attributes, including style, instrumentation, vocals and music theory. Existing methods make substantial progress in short-clip alignment, but preserving full-song detail, understanding complex queries and constructing high-quality supervision remain key challenges. We present MUUNE (MUsic UNderstanding Embedding), which combines music-text data construction, music knowledge adaptation and unified representation learning with a multimodal large language model (MLLM). Audio language models and music information retrieval tools provide structured metadata for multi-view retrieval supervision and atomic counterfactual evaluation. MUUNE adapts a pretrained audio language model into a Music Reasoner and learns shared music-text representations supporting inputs of up to 300 seconds. MUUNE-EH with Music-Meta-of-Thought (MMOT) exceeds all compared baselines on all seven primary retrieval tasks, reaching 44.48% mean R@10 and 93.93% mean counterfactual accuracy, exceeding CLaMP3 by 23.30 and 15.37 percentage points, respectively. Relative to MuQ-MuLan adapted with the same contrastive data, the gains are 16.09 and 7.70 percentage points. Controlled ablations show that music knowledge adaptation and an independent embedding head improve retrieval. With the model and queries fixed, extending audio from 30 to 300 seconds improves the retrieval mean by 10.95 points. The benefit of explicit music analysis depends on the representation design.

</details>

### [RAFT-Edit: Relative-Attribute Rectified Flow for Static Speaker Trait Editing](https://arxiv.org/abs/2612.33701)
*Waris Quamer, Mu-Ruei Tseng, Ghady Nasrallah et al.* · `eess.AS` · arXiv:2612.33701v1 · relevance 0.10

- **In one sentence**: RAFT-Edit uses a rectified-flow model to edit single static speaker traits (such as perceived age, gender, pitch, or voice quality) in a normalized speaker-embedding space, training on real source-target pairs guided by weakly supervised relative attribute rankers, and evaluates trait control alongside speaker linkability (fixed-ASV EER) and ASR intelligibility.
- **In plain words**: Speech carries clues about a person beyond what they say, such as how old or male or female they sound, their pitch, and their voice quality. Privacy tools often hide a speaker by swapping out one overall identity code, which gives little say over which traits change. This paper proposes a tool that edits only the voice's identity code so that chosen traits shift while others stay put, and reports that requested changes show up in the synthesized speech and that single-trait edits can make the edited voice harder to match to the original speaker while speech remains recognizable by a speech recognizer.
- **Why it matters**: It offers finer control over privacy-related voice changes, letting researchers study how each trait affects both re-identification risk and intelligibility. The text does not show how well it performs against other anonymization methods or in real-world privacy settings, so its practical reach is uncertain.
- **Background needed**: - Speaker embedding: a fixed-length numeric vector that summarizes a voice's identity.
- Speaker anonymization: altering speech so the speaker cannot be recognized, while keeping the words understandable.
- Rectified flow: a generative modeling method that learns a smooth path transforming one set of points into another; here it moves embeddings from a source voice toward a target trait.
- Relative attribute ranker: a model that judges whether one voice sounds more or less of a trait (e.g., older) than another, trained with weak labels rather than exact measurements.
- EER (equal error rate): the error rate at which an automatic speaker verification system confuses same and different speakers; higher EER here means the edited voice is harder to link to the original.
- ASR intelligibility: how well an automatic speech recognizer can transcribe the output, used as a proxy for whether words remain clear. · level: research-level

<details><summary>Original abstract</summary>

Speech reveals not only linguistic content and speaker identity, but also static traits such as age presentation, gender presentation, pitch, and voice quality, which can support profiling or unwanted inference. Although speaker anonymization aims to reduce such risks, most systems modify the speaker representation as a single identity variable, offering limited control over which traits are changed, preserved, or traded off against utility. To address this problem, we propose RAFT-Edit, a rectified-flow editor for controllable static-trait manipulation in normalized speaker-embedding space. Because paired recordings with controlled single-trait changes are unavailable, RAFT-Edit learns from real source-target transport pairs in embedding space using weakly supervised relative attribute rankers. By editing only the speaker embedding during resynthesis, RAFT-Edit provides a controllable tool for privacy-aware speech synthesis and studying how individual static-trait changes affect linkability and intelligibility in edited speech. Experiments show that requested trait changes are reflected consistently in synthesized speech and that, under a fixed-ASV evaluation with original enrollment and edited trials, single-axis trait edits can increase original-edited EER while preserving ASR intelligibility.

</details>

## Control systems

### [Input-Output Koopman Modeling and Predictive Control of a Pneumatic Artificial Muscle](https://arxiv.org/abs/2612.33201)
*Johannes Heeg, Tomislav Bazina, Ervin Kamenar* · `eess.SY` · arXiv:2612.33201v1 · relevance 0.15

- **In one sentence**: A data-driven predictive controller for a pneumatic artificial muscle, built on linear and bilinear Koopman models with neural-network observables learned from valve-command and displacement histories only.
- **In plain words**: Pneumatic artificial muscles are air-powered actuators that behave like soft, stretchy muscles, but they are hard to position precisely because their response is nonlinear and depends on their recent history. This paper learns a predictive controller directly from recorded valve commands and position readings, without needing a physical model or extra sensors. On a test bench, the controller tracked a target displacement better than a standard PI controller, and the bilinear version did best.
- **Why it matters**: Precise control of soft, compliant actuators is a practical problem in robotics and assistive devices, and a method that needs only the existing inputs and outputs could simplify such systems. The results come from a single test bench as described in the text, so how far they generalize to other actuators or conditions is not shown here.
- **Background needed**: - Pneumatic artificial muscle (PAM): an air-filled actuator that contracts when pressurized, similar in feel to a muscle.
- Hysteresis: the output depends on the direction and history of past inputs, so the same command can give different positions.
- PI controller: a standard feedback controller using proportional and integral terms; the usual baseline in industry.
- Koopman operator: a method that rewrites a nonlinear system as a linear (or bilinear, i.e., input-times-state) model in a lifted set of measured features, so linear prediction tools can be applied.
- Neural-network observables: learned features that serve as the lifted coordinates for the Koopman model.
- Predictive control (MPC-style): choosing inputs by repeatedly predicting future behavior with a model and optimizing.
- RMS tracking error and total variation: measures of how closely the output follows the target and how jumpy the input signal is. · level: research-level

<details><summary>Original abstract</summary>

Pneumatic artificial muscles (PAMs) offer high power-to-weight ratios and intrinsic compliance, but their nonlinear and hysteretic dynamics complicate accurate displacement control. This paper develops a data-driven predictive control approach using only valve-command and displacement measurements, without requiring an explicit physical model or additional sensing. We learn linear and bilinear Koopman models with neural-network observables from input-output histories and use them for Koopman-based predictive control (KPC). Experiments on a PAM test bench show that the bilinear model achieves lower prediction errors than the linear model. Compared with a proportional-integral (PI) controller, linear KPC reduces the root-mean-square tracking error by 51%, while bilinear KPC achieves a reduction of 68%. Both KPC schemes produce smoother control inputs, reducing input total variation by approximately 40%.

</details>

### [Barrier Control for Current and Frequency Limitation of Grid-Following Inverters under Grid Disturbances](https://arxiv.org/abs/2612.32932)
*Grigorios Michos, Christos K. Verginis* · `eess.SY` · arXiv:2612.32932v1 · relevance 0.14

- **In one sentence**: A barrier-function control design for grid-following inverters that enforces frequency and current limits under unknown local bus dynamics, with Carathéodory-type analysis so it covers non-differentiable PCC voltage events such as sags and phase jumps, and with boundedness and practical input-to-state stability claims validated in grid-fault simulations against industry-standard controllers.
- **In plain words**: Power inverters that feed solar panels, batteries, or wind turbines into the electrical grid can be damaged or lose synchronization when the grid suffers faults such as sudden voltage dips or jumps in phase. This paper proposes a control method that keeps the inverter's frequency and current inside safe limits during these events, and it tests the method in computer simulations of grid faults. The text reports that the authors proved the controlled states stay bounded and compared the method's robustness with standard industry control techniques.
- **Why it matters**: Keeping grid-connected inverters within safe current and frequency limits during faults matters for the reliability of renewable power plants as grids carry more of them. The text does not give the comparison results or detail on hardware tests, so how strongly the method outperforms existing practice cannot be judged from this abstract alone.
- **Background needed**: - Grid-following inverter: a power-electronic converter that tracks the grid's voltage and frequency, as used by most solar and battery systems.
- PCC (point of common coupling): the connection point between the inverter and the wider grid.
- Barrier function: a mathematical term that grows without limit as a system approaches a forbidden boundary, so a controller that keeps it finite keeps the system inside safe bounds.
- Reciprocal barrier function: a specific barrier form whose value blows up at the limit, often used to enforce hard constraints.
- Boundedness: the system's states stay within some finite range rather than growing unchecked.
- Input-to-state stability (practical): the system's internal states remain bounded and settle to a small region when external disturbances stay bounded.
- Carathéodory solutions: a generalized notion of solution for equations whose inputs may jump or fail to be smooth, which is why the authors can handle abrupt voltage changes. · level: research-level

<details><summary>Original abstract</summary>

This paper presents a barrier control design for grid-following inverters with unknown local bus dynamics. Specifically, the proposed control scheme utilizes reciprocal barrier functions to introduce frequency and current state constraints, thus providing safety against current surges and loss of synchronization during abnormal operating conditions. In order to broaden the range of applications, the proposed analysis utilizes Caratheodory-type arguments to allow for instances where the PCC voltage is not differentiable, e.g., during abrupt voltage sags or phase jumps. It is analytically proven that the proposed control scheme guarantees boundedness of the closed-loop frequency/current trajectories, and the respective dynamics are practically input-to-state stable, w.r.t. the exogenous signals. The established theoretical results are demonstrated in simulation scenarios involving grid faults, where the robustness of the proposed control system is compared against the industry standard control techniques.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 96 | 96 | 2 |
| Differential geometry | 101 | 101 | 2 |
| Partial differential equations | 161 | 161 | 2 |
| Harmonic analysis | 110 | 109 | 2 |
| Complex analysis | 33 | 33 | 2 |
| Operator algebras and spectral theory | 34 | 34 | 2 |
| Algebra | 88 | 88 | 2 |
| Representation theory | 53 | 53 | 2 |
| Number theory | 100 | 100 | 2 |
| Algebraic geometry | 89 | 89 | 2 |
| Topology | 57 | 57 | 2 |
| Dynamical systems | 69 | 69 | 2 |
| Combinatorics | 194 | 194 | 2 |
| Numerical analysis | 69 | 69 | 2 |
| Logic and foundations | 27 | 27 | 2 |
| Mathematical physics | 104 | 103 | 2 |
| Optimization and control | 119 | 119 | 2 |
| Statistics theory | 44 | 44 | 2 |
| Statistical methods and applications | 100 | 100 | 2 |
| AI industry news | 35 | 29 | 5 |
| Model architectures and training | 162 | 162 | 2 |
| Machine learning theory | 33 | 33 | 2 |
| Large language models | 146 | 146 | 2 |
| Computer vision | 412 | 412 | 2 |
| Reinforcement learning | 80 | 80 | 2 |
| AI safety and alignment | 82 | 82 | 2 |
| Interpretability | 16 | 16 | 2 |
| AI for mathematics | 18 | 18 | 2 |
| Robotics and embodied AI | 197 | 197 | 2 |
| Security and cryptography | 102 | 102 | 2 |
| Algorithms and complexity | 91 | 91 | 2 |
| Programming languages and formal methods | 65 | 65 | 2 |
| Systems and networking | 83 | 83 | 2 |
| Human-computer interaction | 69 | 69 | 2 |
| Information theory | 72 | 72 | 2 |
| High-energy theory and gravity | 147 | 146 | 2 |
| Statistical physics | 82 | 82 | 2 |
| Condensed matter | 139 | 139 | 2 |
| Particle physics | 133 | 133 | 2 |
| Nuclear physics | 29 | 29 | 2 |
| Quantum information and computing | 224 | 224 | 2 |
| Optics and atomic physics | 73 | 73 | 2 |
| Fluids and plasma | 51 | 51 | 2 |
| Biological physics | 10 | 10 | 2 |
| Climate, atmosphere and Earth | 21 | 21 | 2 |
| Cosmology | 43 | 43 | 2 |
| Galaxies | 58 | 58 | 2 |
| Exoplanets and planetary science | 21 | 21 | 2 |
| High-energy astrophysics | 54 | 54 | 2 |
| Stars and the Sun | 45 | 45 | 2 |
| Chemical physics | 35 | 35 | 2 |
| Materials science | 94 | 94 | 2 |
| Soft matter and polymers | 34 | 34 | 2 |
| AI for chemistry and materials | 39 | 39 | 2 |
| Biochemistry | 27 | 24 | 2 |
| Pharmacology and drug discovery | 5 | 3 | 1 |
| Computational and systems biology | 111 | 105 | 2 |
| Neuroscience | 96 | 94 | 2 |
| Genetics and genomics | 40 | 36 | 2 |
| Cell and molecular biology | 58 | 53 | 2 |
| Immunology and microbiology | 94 | 88 | 2 |
| Cancer biology | 25 | 21 | 2 |
| Ecology and evolution | 64 | 59 | 2 |
| Plant biology | 32 | 29 | 2 |
| Bioengineering and synthetic biology | 32 | 27 | 2 |
| Mathematical biology (arXiv) | 24 | 24 | 2 |
| Epidemiology | 29 | 24 | 2 |
| Infectious diseases | 13 | 8 | 2 |
| Public and global health | 25 | 21 | 2 |
| Psychiatry and neurology | 38 | 34 | 2 |
| Oncology | 7 | 4 | 0 |
| Health informatics and medical AI | 16 | 13 | 2 |
| Econometrics and applied economics | 38 | 38 | 2 |
| Economic theory | 29 | 29 | 2 |
| Game theory and algorithmic economics | 26 | 26 | 2 |
| Mathematical finance | 20 | 20 | 2 |
| Financial markets | 24 | 24 | 2 |
| Signal processing | 56 | 56 | 2 |
| Audio and speech | 23 | 23 | 2 |
| Control systems | 66 | 66 | 2 |

<!-- {% endraw %} -->
