# Research digest · 2026-12-11
<!-- {% raw %} -->

New papers posted from about 2026-12-10 to 2026-12-11 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Assessing the performance of symbolic regression on the recovery of mechanistic mathematical models of biological systems](https://www.biorxiv.org/content/10.64898/2026.12.08.772326v1)** (Computational and systems biology): Biologists often describe how a living system changes over time using equations they choose in advance, based on assumptions. This paper tests a data-driven alternative, symbolic regression, which searches for equations that fit the observed data without fixing the form beforehand. The authors checked how often it recovered known models when data were noisy, sparse, or collected at coarse time intervals, and found that how often measurements were taken mattered most.
- **[TopGAE: A topology-informed regulatory influence-weighted graph autoencoder for gene regulatory network reconstruction from single-cell transcriptomics](https://www.biorxiv.org/content/10.64898/2026.12.07.771964v1)** (Computational and systems biology): Cells switch genes on and off through a web of regulators: some proteins (transcription factors) control other genes. This paper presents a computer method that tries to rebuild that web, including which direction each control runs, from noisy single-cell activity measurements. The authors report that their method outperformed eight other approaches on simulated data and on curated real datasets, and did better on human stem-cell perturbation experiments than using a chromatin-binding prior alone.
- **[Proof of the girth conjecture for $D(k,q)$ in characteristic 2](https://arxiv.org/abs/2612.15984)** (Combinatorics): This paper is about a family of highly structured networks, called Lazebnik-Ustimenko graphs, that are built from simple algebra over finite fields. These graphs have a measure called "girth," the length of their shortest cycle, and a 1995 conjecture predicts exactly what that length is. The paper confirms this prediction for the case where the underlying number system has characteristic 2, meaning arithmetic works modulo 2.

## Probability

### [Convergence of Particle Systems to the Porous Medium Equation in the Full Moderate Interaction Regime](https://arxiv.org/abs/2612.15945)
*Inwon Kim, Sangmin Park* · `math.AP` · arXiv:2612.15945v1 · relevance 0.22

- **In one sentence**: This paper proves convergence of interacting particle systems with anti-crowding (pressure-like) interactions to the porous medium equation and related free-boundary problems in the joint limit of many particles and vanishing interaction length, using a generalized modulated free energy and its dissipation along the particle flow.
- **In plain words**: The paper studies systems of many randomly moving particles that push away from nearby neighbours, so crowding is resisted. As the number of particles grows and the distance over which they interact shrinks, the particle crowd behaves like a smooth spreading fluid governed by the porous medium equation, which can have a sharp moving edge. The authors state that their results give the optimal relation between the particle count and the interaction length, improving on earlier work going back to Oelschläger (1985).
- **Why it matters**: Deriving continuum equations from particle models is a central question in probability and mathematical physics, and the stated optimality of the N-versus-epsilon scaling matters for how far such limits can be pushed. The text does not show specific applications, so any connection beyond the mathematics is unclear from this excerpt alone.
- **Background needed**: - Interacting particle system: many random particles whose motion depends on their neighbours.
- Macroscopic limit: the large-scale description obtained when particle number grows and interaction range shrinks.
- Porous medium equation: a diffusion equation where density spreads with a nonlinear rule, producing degenerate behaviour and sharp fronts.
- Free-boundary problem: a problem where the edge of the region is itself unknown and must be solved for.
- Relative entropy: a measure of how different two probability distributions are; used here to compare the particle distribution with a reference Gibbs measure.
- Modulated free energy: a free-energy functional adjusted by a local reference profile; its decrease along the dynamics drives the convergence proof.
- Gradient flow: a dynamics that steadily decreases an energy, which the paper exploits. · level: research-level

<details><summary>Original abstract</summary>

In this paper we study interacting particle systems that exhibit anti-crowding effects by pressure from nearby neighbors. The particle distribution then converges to degenerate diffusion and free-boundary problems in the macroscopic limit, where the number of particles $N$ goes to infinity and interaction length $\varepsilon$ tends to zero. Our results establish the optimal version of convergence results in terms of $N$ and $\varepsilon$, which have been actively pursued since the pioneering work of Oelschl\"{a}ger [Z. Wahrsch. Verw. Gebiete 69 (1985), 279--322]. Our approach builds on the notion of generalized modulated free energy, which approximates the relative entropy between the particle distribution and a modulated Gibbs measure. The core of our argument is then a dissipation estimate of this energy along the particle flow, taking advantage of its gradient flow structure. Our approach is inspired by the work of Oelschl\"{a}ger as well as the modulated (free) energy method of Serfaty and Bresch--Jabin--Wang.

</details>

### [Propagation of chaos for normalized Gaussian attention: noncompact laws and joint limits](https://arxiv.org/abs/2612.16942)
*Soumya Ganguly, Anirvan M. Sengupta* · `math.PR` · arXiv:2612.16942v1 · relevance 0.20

- **In one sentence**: Establishes well-posedness, Wasserstein stability, and propagation-of-chaos results (fixed and joint limits, with various initial-law regimes) for a normalized Gaussian attention particle system on R^d, plus empirical Bayes reconstruction bounds for Gaussian priors.
- **In plain words**: The paper studies a system of many interacting "particles" that move according to a softmax-style attention rule, the same kind of weighting used in transformer models. It asks when, as the number of particles grows, each particle behaves like an independent draw from a limiting distribution ("propagation of chaos"). The authors report conditions on the starting spread of particles, the inverse-temperature setting, and time under which this holds, and they also apply related ideas to estimating a hidden signal from noisy data.
- **Why it matters**: Attention-style interacting particle systems link probability theory to the analysis of transformer-like models, so the sharp conditions here may matter for that line of work. The text does not state how directly these results transfer to practical AI systems, so that connection should be treated as a possibility rather than a demonstrated one.
- **Background needed**: - Particle system: many interacting random points whose motion depends on each other.
- Propagation of chaos: in the large-particle limit, any fixed few particles act like independent copies of a single limiting random process.
- Gaussian attention: weights given to other particles by a Gaussian (bell-shaped) distance kernel, normalized to sum to one, as in softmax attention.
- Inverse temperature: a parameter controlling how sharply the weights favor nearby particles; higher values make the weighting more concentrated.
- Wasserstein distance: a way of measuring how far apart two probability distributions are, by the cost of moving mass between them.
- Empirical Bayes: estimating a prior distribution from data, then using it to compute posterior estimates.
- Bandwidth: the width of the kernel, which sets the scale of the Gaussian weights. · level: research-level

<details><summary>Original abstract</summary>

We study propagation of chaos for normalized Gaussian attention on R^d in discrete and continuous time. For initial laws with finite first moment, we prove global well-posedness, quantitative Wasserstein stability, and fixed-bandwidth propagation of chaos. We give sharp empirical approximation bounds in truncated Wasserstein distances for laws with bounded first moment. We obtain quantitative propagation of chaos in joint limits where particle number, inverse temperature, and time may grow. Admissible inverse-temperature ranges depend on the initial law and improve for compactly supported and Gaussian laws, certain orthogonal products, and Gaussian mixtures. Results include uniform-in-time convergence for compactly supported laws at fixed bandwidth and for products of uniform laws on positive-dimensional spheres at logarithmic inverse temperatures. For Gaussian laws, we obtain convergence on polynomially growing time intervals and uniform-in-time convergence of the maximum coupled trajectory error under explicit conditions. For atomic, mixed, and singular continuous initial laws, propagation of chaos holds on bounded rescaled time intervals for arbitrary vanishing bandwidths. Conversely, for every such initial law, the maximum particle displacement vanishes in mean and almost surely when inverse temperature grows sufficiently rapidly relative to particle number. We give dimension-dependent conditions for failure of chaos for Gaussian and spherical laws. For empirical Bayes estimation, we prove quantitative reconstruction and posterior-mean bounds for Gaussian priors with arbitrary covariance. We construct data-dependent stopping rules and determine optimal orders of reconstruction error and excess squared risk among common scalar stopping rules for positive-definite anisotropic and intermediate-rank priors, including dependence on the admissible stopping horizon.

</details>

## Differential geometry

### [Minimal surfaces associated with stable harmonic convex mappings](https://arxiv.org/abs/2612.16103)
*B. Bhowmik, S. Majee* · `math.DG` · arXiv:2612.16103v1 · relevance 0.26

- **In one sentence**: The paper shows that minimal surfaces built as graphs over the range of stable harmonic convex mappings, and their convolution-generated companions, are graphs over convex domains and hence globally area-minimizing.
- **In plain words**: The paper studies soap-film-like surfaces, the shapes a film takes when it spans a boundary while using as little area as possible. It asks whether a family of these surfaces, obtained from a given one by a specific mathematical "blending" operation, keeps the best-possible property of being area-minimizing. The authors report that, under the stated conditions, it does, and they also give example maps and surfaces that satisfy them.
- **Why it matters**: Showing that a whole family of surfaces inherits the area-minimizing property from a single one gives a way to produce new, provably optimal surfaces. The connection to other areas is not stated in the text, so its wider relevance is uncertain.
- **Background needed**: - Minimal surface: a surface that locally has the least area for its boundary, like a soap film; "globally area-minimizing" means least area over the whole domain.
- Graph over a domain: a surface written as the height function z = f(x,y) over a planar region.
- Harmonic mapping: a map between planar regions whose coordinate functions solve Laplace's equation, a standard smoothness-type equation.
- Convex mapping/domain: the image region has no dips; any segment joining two of its points stays inside it.
- Stable harmonic mapping: a mapping that is locally optimal, so small perturbations do not reduce its energy.
- Convolution operation: a way of combining two functions by a weighted average, used here to generate new surfaces from old ones. · level: research-level

<details><summary>Original abstract</summary>

We prove that if a minimal surface $X$ is represented as a graph over the range of a stable harmonic convex mapping, then the minimal surfaces generated from $X$ by means of a certain convolution operation are graphs over convex domains, and therefore, are globally area-minimizing. We also derive that all associated minimal surfaces of a minimal graph over the range of stable harmonic convex mappings are globally area-minimizing. Furthermore, we generate examples of stable harmonic convex mappings and associated globally area-minimizing surfaces.

</details>

### [A class of compact complex manifolds covered by Lie groups](https://arxiv.org/abs/2612.16757)
*Kexiang Cao, Fangyang Zheng* · `math.DG` · arXiv:2612.16757v1 · relevance 0.18

- **In one sentence**: The paper gives necessary and sufficient conditions for a class of simply-connected solvable Lie groups with a complex structure, whose Lie algebra has a codimension-two abelian ideal and non-abelian quotient, to admit cocompact lattices, covering the generic, half-generic, degenerate and J-invariant cases.
- **In plain words**: This paper studies a family of smooth, symmetric shapes (Lie groups) that carry a compatible "complex" structure, a rule for rotating directions in a way similar to complex numbers. The question is whether such a shape can be cut down to a compact quotient, roughly a finite, closed piece that repeats in a regular pattern. For each of several types of complex structure, the authors state exactly when this is possible.
- **Why it matters**: The result is a complete answer, case by case, to an existence question for compact complex manifolds built from Lie groups, which the text describes as a special class of complex solvmanifolds of step 2 or 3. The text does not indicate wider consequences beyond this area of geometry.
- **Background needed**: - Lie group: a continuous group of symmetries that is also a smooth manifold; its Lie algebra is its tangent space at the identity with a bracket operation.
- Complex structure J: a linear map on tangent directions with J squared equal to minus the identity, making the manifold locally look like complex space.
- Lattice / cocompact lattice: a discrete subgroup whose quotient is compact; the quotient is a compact manifold.
- Solvable, nilpotent, step: solvable groups are built from successive abelian layers; the step measures how many layers of non-commuting brackets appear.
- Abelian ideal of codimension two: a commuting subspace whose complement is two-dimensional, closed under the bracket with the whole algebra.
- Generic, half-generic, degenerate: the three classes of complex structures, distinguished by how J acts on the abelian ideal. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a simply-connected Lie group of real dimension $2n$, whose Lie algebra $\g$ contains an abelian ideal $\aaa$ of codimension two and admits a complex structure $J$. We study the existence of cocompact lattices in $G$ when $\g/\aaa$ is non-abelian, in this case $\g$ is not nilpotent but is solvable of step at most $3$. Cao and Zheng studied the complex structures $J$ on such $\g$ and divided them into three cases when $J\aaa \neq \aaa$: the generic, the half-generic, and the degenerate cases. When $J\aaa = \aaa$, the situation is simpler and was studied by Guo and Zheng earlier. For each type of $J$, we give in this paper the necessary and sufficient condition for $G$ to admit a cocompact lattice. We will discuss the biholomorpism type of $(G,J)$ and the topology of the compact quotients, and will also give a number of explicit examples. They form a special class of complex solvmanifolds of step $2$ or $3$.

</details>

## Partial differential equations

### [Global Well-Posedness for the Quintic Neumann Wave Equation in the 3D Friedlander Model](https://arxiv.org/abs/2612.15869)
*Len Meas* · `math.AP` · arXiv:2612.15869v1 · relevance 0.17

- **In one sentence**: The paper proves global-in-time well-posedness in the energy space for the defocusing energy-critical quintic wave equation with Neumann boundary conditions on the 3D Friedlander cylindrical model domain, using dispersive and Strichartz estimates, Neumann elliptic regularity, localized Morawetz multipliers, and boundary trace estimates.
- **In plain words**: This paper studies how a wave, governed by a nonlinear wave equation, moves inside a region with a reflecting boundary, here a half-space shaped like a cylinder. It shows that, for a specific nonlinear wave equation of this type, solutions starting from finite-energy initial data exist and stay well-behaved for all time, with no blow-up. The authors reach this by combining several existing estimate tools for waves, with an adaptation of boundary techniques from earlier work.
- **Why it matters**: Global well-posedness at the energy-critical level is a hard question, and extending it to a domain with a curved boundary is a technical step beyond the whole-space case. The text does not say how broadly the methods apply beyond this specific model, so the wider significance is uncertain.
- **Background needed**: - Wave equation: a PDE describing how disturbances (like vibrations or waves) propagate over time.
- Nonlinear wave equation: the wave's behavior depends on its own size, here through a fifth-power term (quintic).
- Energy-critical: the scaling at which the problem's energy is exactly the borderline for controlling solutions; this is the hardest case to handle.
- Defocusing: the nonlinearity tends to spread waves out rather than concentrate them, which helps prevent blow-up.
- Well-posedness: solutions exist, are unique, and depend continuously on the starting data. Global means for all time.
- Neumann boundary condition: the normal derivative of the solution is zero at the boundary (a reflecting, no-flux-type condition).
- Energy space: the natural function space where the total energy of the wave is finite.
- Strichartz and dispersive estimates: bounds on how waves spread and decay over time, used to control solutions.
- Morawetz multiplier: an integral identity method for proving solutions cannot concentrate too much.
- Friedlander model: a standard model domain with a cylindrical convex boundary, used to study boundary effects. · level: research-level

<details><summary>Original abstract</summary>

We establish global-in-time well-posedness in the energy space $\mathcal{H}^1_N(\Omega) \times L^2(\Omega)$ for the defocusing energy-critical quintic nonlinear wave equation with homogeneous Neumann boundary conditions in the three-dimensional Friedlander cylindrical model $\Omega = \big\{ \mathbf{x} = (x, y, z) \in \mathbb{R}^3 : x \geq 0, \; (y, z) \in \mathbb{R}^2 \big\}$ equipped with $\Delta = \partial_x^2 + (1+x)\partial_y^2 + \partial_z^2$, which serves as the canonical normal form for cylindrical convex boundaries. The proof combines sharp dispersive and Strichartz estimates without loss of derivatives \cite{Meas2026Neumann}, $L^p$ Neumann elliptic regularity, localized Morawetz multiplier arguments, and boundary trace estimates adapted from Burq, Lebeau, and Planchon \cite{BLP2008} and Burq and Planchon \cite{BP2009}.

</details>

### [Direct proofs of Harnack inequalities for elliptic and parabolic equations in double divergence form](https://arxiv.org/abs/2612.16117)
*Hongjie Dong, Seick Kim, Sungjin Lee* · `math.AP` · arXiv:2612.16117v1 · relevance 0.15

- **In one sentence**: The paper gives direct, compactness-free proofs of Harnack inequalities and Gaussian bounds for elliptic and parabolic equations in double divergence form, under Dini mean oscillation coefficient conditions, and shows the L^1 condition is strictly weaker than its L^p counterpart.
- **In plain words**: This paper is about a family of equations that describe how heat or density spreads through a material whose properties vary from place to place. The authors prove a key "Harnack" property, which says a nonnegative solution cannot be very large at one point while being very small at nearby points, using more direct arguments than earlier methods that relied on adjoint solutions or compactness. They also give new proofs of Gaussian bounds, which control how quickly heat from a single source spreads out.
- **Why it matters**: Harnack inequalities and Gaussian bounds are standard tools in the analysis of these equations, so simpler proofs can make the theory easier to use and extend. The text also notes that the proof of the upper Gaussian bound works for systems of equations, and that a counterexample shows one coefficient condition is strictly weaker than another. The text does not say more about wider impact.
- **Background needed**: - Elliptic equations describe steady states (no time); parabolic equations describe evolution over time, such as heat diffusion.
- "Double divergence form" is a specific way of writing the second-order differential operator; coefficients are the material-dependent factors in it.
- A nonnegative solution is one that never goes below zero.
- Harnack inequality: a quantitative statement that a nonnegative solution is roughly comparable across nearby points.
- Fundamental solution: the response to a point source; Gaussian bounds say it decays like a bell curve.
- Dini mean oscillation: a mild regularity condition on how much coefficients vary, measured at small scales; L^p versions measure this in an averaged sense with exponent p.
- Compactness argument: a proof technique that takes limits of sequences of solutions. · level: research-level

<details><summary>Original abstract</summary>

We give direct proofs of the Harnack inequalities for nonnegative solutions of elliptic and parabolic equations in double divergence form without relying on the theory of normalized adjoint solutions or compactness arguments. The coefficients are assumed to have Dini mean oscillation, only in the spatial variables in the parabolic case. We also give alternative proofs of Gaussian bounds for the fundamental solution. The proof of the upper bound uses only an exponential decay estimate and the semigroup property and applies equally to systems. We also construct a counterexample showing that the $L^1$ Dini mean oscillation condition is strictly weaker than its $L^p$ counterpart for every $p>1$.

</details>

## Harmonic analysis

### [A Bridging Identity Between the Group Fourier Transform and the Strichartz Fourier Transform on the Heisenberg Group](https://arxiv.org/abs/2612.17219)
*R. Lakshmi Lavanya* · `math.CA` · arXiv:2612.17219v1 · relevance 0.13

- **In one sentence**: The paper proves a pointwise identity linking the classical Weyl transform and the Strichartz Weyl transform, and uses it to transport results between the operator-valued group Fourier transform and the Strichartz Fourier transform on the Heisenberg group.
- **In plain words**: This is a pure-mathematics paper about two ways of decomposing functions on a particular curved-space-like group (the Heisenberg group). The authors show that the two transforms are tied together by an exact identity, stronger than an earlier relation that only held for squared norms. Because of this link, results proved on one side can be carried over to the other.
- **Why it matters**: The identity lets known theorems (such as Hardy's and Ingham's theorems, Pitt's inequality, and Bochner-Riesz thresholds) be moved between two transforms in both directions, which may simplify proofs and extend results to new settings. The text does not say how far beyond the Heisenberg group the method reaches, so its wider significance is uncertain.
- **Background needed**: - Fourier transform: a tool that rewrites a function in terms of its frequencies; generalised here to non-commutative groups, where the transform takes operator values.
- Heisenberg group: a standard non-commutative group from quantum mechanics and analysis.
- Weyl transform: a map that turns functions on the group into operators on a Hilbert space (a space of quantum-style states).
- Strichartz Fourier transform: a second, different transform on the same group, which the paper relates to the first.
- Sublaplacian: a differential operator on the group, analogous to the ordinary Laplacian.
- Bochner-Riesz multiplier: a standard smoothing operator in harmonic analysis; "sharp threshold" means the exact range of parameters where boundedness holds.
- Lp-boundedness and interpolation: whether an operator keeps functions in an Lp space bounded in size; interpolation is a general method for deducing such bounds.
- Pitt, Paley, and Hardy/Ingham inequalities: classical weighted norm and decay inequalities for Fourier transforms. · level: research-level

<details><summary>Original abstract</summary>

We record a pointwise identity relating the classical Weyl transform and the Strichartz Weyl transform, and show that it specialises to an analogous identity relating the classical, operator-valued group Fourier transform(GFT) on the Heisenberg group to the Strichartz Fourier transform(SFT). This sharpens the previously known relation between these two transforms, which held only at the level of squared norms. This bridging identity transports results in both directions. From the GFT-side, it yields simplified, unified proofs of existing SFT results, including Hardy's and Ingham's theorems. It also yields a kernel-free proof that Strichartz Fourier multiplier operators coincide with classical joint spectral multipliers, recovering the $L^p$-boundedness and translation-invariance results of Dasgupta and Gulia without the explicit convolution-kernel computation. The same mechanism yields a positivity transfer and a weighted Plancherel identity linking the SFT to Sobolev norms. Conversely, the same identity transports a family of weighted norm inequalities for the SFT, including Pitt's inequality, a Heisenberg-Pauli-Weyl uncertainty principle, and Paley's inequality, into corresponding statements for the GFT, previously unavailable outside the case $p=q=2$. We carry both the classical and the recent sharp Bochner-Riesz boundedness thresholds for the sublaplacian to the SFT-side, where this result was previously obtained via the Strichartz Weyl transform. We show that interpolation, the natural argument available on the SFT- side alone, cannot reproduce the sharp threshold. We do not reprove the existing theorems on either side. Our contribution is the bridging identity itself, and the two-directional transport of results between the group Fourier transform and the Strichartz Fourier transform.

</details>

### [Strong comparison principles for the homogeneous fractional $p$-Laplace equation and applications](https://arxiv.org/abs/2612.16154)
*Jiang Li, Zhuang Wang* · `math.AP` · arXiv:2612.16154v1 · relevance 0.11

- **In one sentence**: The paper proves a strong comparison principle for fractional p-harmonic functions (solutions of a nonlocal, nonlinear generalization of the Laplace equation), and uses it for three applications concerning maxima, gradients, and affine rigidity of Lipschitz solutions.
- **In plain words**: This is about "smooth-as-possible" balanced functions that solve a nonlocal version of a classical equation, where the value at one point depends on values everywhere else. The authors show that if one such function lies below another and they touch at even a single point inside a region, then the two must be identical. They then use this rule to answer three questions about when maxima, gradients, and slopes of these functions behave in a controlled way.
- **Why it matters**: Strong comparison principles are basic tools in the theory of nonlinear elliptic and nonlocal equations, so a clean statement with applications is useful to specialists. The text does not indicate links to applied problems beyond this area, so broader impact is uncertain.
- **Background needed**: - Harmonic function: a function that balances its value with the average of nearby values; the classical case solves the Laplace equation.
- p-Laplace equation: a nonlinear generalization of the Laplace equation, with a parameter p controlling the nonlinearity.
- Fractional (nonlocal) operator: the equation at a point depends on values across the whole space, not only nearby points; the parameter s in (0,1) sets the strength of this long-range effect.
- Sobolev-type space W^{s,p}: a space of functions with controlled fractional smoothness and integrability.
- Comparison principle: if one solution is below another, and they touch, they must coincide; "strong" means this holds with touching at one point.
- Lipschitz function: a function whose slope is bounded.
- Affine rigidity: a conclusion that the function must be a straight-line (affine) function. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we establish a strong comparison principle for fractional $p$-harmonic functions. More precisely, for $n\ge1$, $0<s<1$, $1<p<\infty$ and a nonempty open set $\Omega\subset\mathbb R^n$, let \[ u,v\in W^{s,p}_{\mathrm{loc}}(\Omega) \cap L_{sp}^{p-1}(\mathbb R^n), \qquad u\le v\quad\text{a.e. in }\mathbb R^n, \] be fractional $p$-harmonic functions in $\Omega$. We prove that if $u(x_0)=v(x_0)$ at some $x_0\in\Omega$, then $u=v$ almost everywhere in $\mathbb R^n$ and pointwise in $\Omega$. {Furthermore, we present three applications of our comparison principles. First, we give a necessary and sufficient condition for finite maxima of fractional \(p\)-harmonic functions to remain fractional \(p\)-harmonic. Second, we establish a maximum principle for the gradients of fractional $p$-harmonic functions. Third, we establish an affine rigidity result for Lipschitz fractional \(p\)-harmonic functions attaining their Lipschitz constant at two distinct points, with at least one of the points lying in \(\Omega\).

</details>

## Complex analysis

### [Rouch\'e's theorem for meromorphic functions: two proofs and a pointwise caveat](https://arxiv.org/abs/2612.15893)
*Marco C. Mandap (Bulacan State University)* · `math.CV` · arXiv:2612.15893v1 · relevance 0.11

- **In one sentence**: The paper gives two proofs of a meromorphic version of Rouché's theorem (allowing poles inside the disk, with the zero-count statement phrased via positive parts of divisors), reduces it to the holomorphic case by clearing poles with a polynomial, and gives an elementary counterexample showing that a naive pointwise formulation fails without a normal-form hypothesis.
- **In plain words**: Rouché's theorem is a standard tool that says two functions have the same number of zeros inside a circle if one is small compared with the other on the circle. This paper extends that result to functions that may blow up (have poles) inside the circle, and gives two different proofs. It also shows, with a simple example, that a tempting version of the statement that only compares values on the boundary can be false.
- **Why it matters**: The text is a self-contained expository and technical note; it is worth attention mainly for its clear treatment of a standard theorem and its warning about pointwise hypotheses. The text does not say how it connects to wider research, so I cannot say more about its reach.
- **Background needed**: - Holomorphic function: a complex-valued function that is smooth in the complex sense, with no poles.
- Meromorphic function: like holomorphic, but allowed to have isolated poles (points where it blows up).
- Zeros and poles: points where a function equals zero or becomes infinite; the "divisor" records them with multiplicities.
- Rouché's theorem: a counting result for zeros, usually proved via the argument principle (counting how many times a curve winds around the origin).
- Argument principle: the number of zeros minus poles inside a contour equals the winding number of the image curve.
- Germ: the behaviour of a function near a single point, as opposed to its values on a whole curve. · level: intermediate

<details><summary>Original abstract</summary>

Rouch\'e's theorem is usually stated for holomorphic functions: if $|g| < |f|$ on the boundary of a disk, then $f$ and $f+g$ have the same number of zeros inside. We give two complete proofs of the meromorphic zero-count form, in which $f$ may have poles inside the disk and $g$ is analytic, and in which the conclusion is the equality of the positive parts of the divisors. The first proof uses a homotopy of contour integrals and a contour-divisor bridge; the second uses a principal logarithm and the argument principle. Both reduce the meromorphic case to the analytic one by clearing the poles with an explicit polynomial. We then explain a pointwise caveat: the boundary inequality is a statement about values, while the divisor is germ-determined, and the naive pointwise formulation is false without a normal-form hypothesis. An elementary counterexample isolates the mechanism. We close with a survey of the argument principle and related Rouch\'e-type theorems.

</details>

### [Holomorphic retracts of Cartan domains of type IV](https://arxiv.org/abs/2612.15783)
*Gargi Ghosh, W{\l}odzimierz Zwonek* · `math.CV` · arXiv:2612.15783v1 · relevance 0.10

- **In one sentence**: The paper classifies all holomorphic retracts (up to automorphism) of the type IV Cartan domain, the Lie ball L_n, and writes down the corresponding holomorphic retractions.
- **In plain words**: This paper studies a special bounded region in complex space, called the Lie ball, which is one of the classical symmetric domains. The author asks which smaller "pieces" of this region can be smoothly mapped back onto themselves in a structure-preserving way, and answers that question completely. The stated result is that every such piece is either a smaller Lie ball or an ordinary round ball in complex space.
- **Why it matters**: Holomorphic retracts describe how a complicated domain can contain and fold onto simpler ones, which helps in understanding its geometry and its automorphisms. The text gives only the classification statement, so its wider connections are not shown here.
- **Background needed**: - Complex space C^n: n-tuples of complex numbers, the setting for complex analysis.
- Holomorphic map: a complex-differentiable map between complex spaces, a rigid, structure-preserving kind of map.
- Retract and retraction: a subset R of a domain D such that a holomorphic map from D onto R fixes every point of R; the map is the retraction.
- Cartan domain of type IV (Lie ball): a bounded symmetric domain in C^n, one of the classical families classified by Cartan.
- Automorphism: a one-to-one holomorphic self-map of a domain; "up to automorphism" means shapes related by such maps are counted as the same.
- Biholomorphic: equivalent under a holomorphic bijection with holomorphic inverse. · level: research-level

<details><summary>Original abstract</summary>

Let $L_n$ denote the Cartan domain of type IV or Lie ball of dimension $n.$ In this article, we explicitly describe all holomorphic retracts (up to an automorphism) of $L_n$ and determine the associated holomorphic retractions. Any holomorphic retract $L_n$ is biholomorphic either to the lower dimensional Lie ball $L_k$ for $1\leq k \leq n$ or to the open unit ball $\mb B_k$ (with respect to the Euclidean norm) in $\mb C^k$ for $1\leq k \le \frac{n}{2}.$

</details>

## Operator algebras and spectral theory

### [The 2-local derivations of C$^{\ast}$-algebras and group algebras](https://arxiv.org/abs/2612.15620)
*Wenbo Huang, Jiankui Li, Shan Li* · `math.FA` · arXiv:2612.15620v1 · relevance 0.23

- **In one sentence**: The paper proves that every 2-local derivation on any C*-algebra or group algebra is a derivation.
- **In plain words**: The paper studies a rule for how a mathematical structure can change, called a derivation, which follows the usual product rule. It asks whether a weaker version, where the rule is only checked on pairs of elements at a time, still forces the full rule. The authors report that for C*-algebras and group algebras, it does.
- **Why it matters**: The result settles a question about these algebras by showing the weaker, local condition is enough. The provided text is only the abstract, so details of the proof and its wider reach are not visible here.
- **Background needed**: - Algebra: a collection of objects (here, operators or functions) that can be added and multiplied.
- C*-algebra: a closed algebra of bounded operators on a space, used widely in quantum physics and analysis.
- Group algebra: an algebra built from a group, linking abstract symmetry groups to analysis.
- Derivation: a linear map D satisfying the product rule D(xy) = D(x)y + xD(y), like differentiation.
- k-local map: a map whose behaviour is checked on every set of k elements at once; 2-local means on pairs. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we prove that every 2-local derivation on any C$^{\ast}$-algebra or group algebra is a derivation.

</details>

### [Ulam stability characterizes nuclearity for $C^*$-algebras](https://arxiv.org/abs/2612.17058)
*Jean Roydor* · `math.OA` · arXiv:2612.17058v1 · relevance 0.17

- **In one sentence**: The paper proves that a C*-algebra is Ulam stable with respect to von Neumann algebras exactly when it is nuclear, mirroring the known group-theoretic characterization of amenability by strong Ulam stability.
- **In plain words**: The paper studies when a mathematical object made of operators (a C*-algebra) keeps its structure approximately intact under small errors. Ulam stability asks whether any map that nearly respects the rules can be replaced by a truly rule-following map that is close to it. The authors show that this property holds exactly for the "nuclear" algebras, a well-behaved class, and they also show that the non-nuclear ones fail in a specific, measurable way.
- **Why it matters**: It gives a clean dividing line between well-behaved and badly-behaved operator algebras, stated in terms of approximation, and it parallels a known result for groups. The text does not say more about its wider impact, so the broader significance is unclear from this summary alone.
- **Background needed**: - C*-algebra: a collection of bounded operators on a Hilbert space closed under addition, multiplication, scaling and adjoint (the "conjugate transpose"), used to model quantum systems and symmetries.
- Von Neumann algebra: a C*-algebra closed in a stronger topology; these are the "measurable" versions.
- Nuclear: a regularity condition on C*-algebras, roughly meaning they can be approximated by simple finite-dimensional pieces in a consistent way.
- Ulam stability: whether an approximate solution of an equation (here, an approximate *-homomorphism, a structure-preserving map) is close to an exact one.
- Amenability: a property of groups that allows a kind of averaging; the group analogue of nuclearity.
- Free group factor, measure equivalence, local lifting property: specialised terms from operator algebra theory; the text uses them without definition. · level: research-level

<details><summary>Original abstract</summary>

We prove that a $C^*$-algebra is Ulam stable with respect to von Neumann algebras if and only if it is nuclear. This is the $C^*$-algebraic analogue of the characterization of amenability by strong Ulam stability for countable discrete groups. For nuclear $C^*$-algebras, we show that approximate $*$-homomorphisms almost preserve convex combinations in order to approximate them by linear maps. For each nonnuclear $C^*$-algebra $A$, we obtain a measure equivalence embedding of the free group factor $L(\mathbb F_\infty)$ into $A^{**}$. Using this embedding and the failure of the local lifting property for $C^*(\mathbb F_2\times\mathbb F_2)$, we construct almost multiplicative complete contractions from $A$ into a semifinite factor that witness instability.

</details>

## Algebra

### [Every finite-dimensional Lie algebra is a deformation of the abelian Lie algebra](https://arxiv.org/abs/2612.16475)
*A. L. Agore* · `math.RA` · arXiv:2612.16475v1 · relevance 0.22

- **In one sentence**: The paper shows that every n-dimensional Lie algebra arises as a complement of the subalgebra of formal vector fields vanishing at the origin in W_n, and describes these complements as deformations of the abelian Lie algebra via generalized Chevalley–Eilenberg 1-cocycles, with analogous statements for universal enveloping algebras and a negative result for finite-dimensional Hopf algebras.
- **In plain words**: The paper studies a way of building every small algebraic structure of a given size, n, out of vector fields (rules for how a direction changes from point to point) on n-dimensional space. It shows that every Lie algebra of dimension n appears this way, as a "complement" to a standard piece, and that such structures can be seen as gentle twists of the simplest case, where all the building blocks commute. The authors also check whether the same picture holds for Hopf algebras, a related algebraic object, and find that it does not in general.</plain>
<why>The result gives a single, concrete geometric model that captures all n-dimensional Lie algebras, which may be useful for classification and deformation questions. The link to pre-Lie and Rota–Baxter structures suggests connections to other areas of algebra, though the text alone does not show how far these connections extend.</why>
<background>- Lie algebra: a vector space with a bracket operation that is antisymmetric and satisfies the Jacobi identity; it measures how symmetries fail to commute.
- Abelian Lie algebra: one where all brackets are zero, the simplest case.
- Formal vector fields: power-series rules assigning a direction at each point near the origin, over a field of characteristic zero.
- Complement / factorization: writing a big algebra as a combination of two subalgebras that meet only trivially.
- Deformation: a continuous-style twist of a structure; here generalized Chevalley–Eilenberg 1-cocycles.
- Hopf algebra: an algebra with extra compatible structure, common in quantum groups and symmetry theory.
- Pre-Lie (left-symmetric) and right-symmetric algebras, and Rota–Baxter operators: related algebraic structures appearing in the abstract.</background>
<difficulty>research-level</difficulty>

<details><summary>Original abstract</summary>

Let $W_n$ denote the Lie algebra of formal vector fields in $n$ variables over a field $\kk$ of characteristic zero and $L_0$ its subalgebra of vector fields vanishing at the origin. We show that the complements of $L_0$ in $W_n$ are, up to isomorphism, precisely the $n$-dimensional Lie algebras. The Lie bracket of any $n$-dimensional Lie algebra is thereby described as a deformation of the abelian Lie algebra of constant vector fields using deformation maps, a notion that generalizes the Chevalley--Eilenberg $1$-cocycles. Moreover, isomorphic complements are conjugate by a formal change of coordinates, and every isomorphism between them is induced by a unique formal change of coordinates. Similar results hold for universal enveloping algebras, but not for finite-dimensional Hopf algebras: in general, no factorization of a Hopf algebra has all $n$-dimensional Hopf algebras as complements. Finally, we show that the deformation maps with values in the linear vector fields correspond bijectively to the right-symmetric algebra structures on $\kk^n$ and to the relative Rota--Baxter operators of weight zero on $\mathfrak{gl}_n(\kk)$ with respect to its natural module $\kk^n$. The Lie algebras they realize are exactly those admitting a left-symmetric (pre-Lie) structure.

</details>

### [Double Poisson pseudoalgebras over cocommutative Hopf algebras](https://arxiv.org/abs/2612.16816)
*Youjun Tan, Yong Zheng* · `math.RA` · arXiv:2612.16816v1 · relevance 0.16

- **In one sentence**: The paper introduces double Poisson H-pseudoalgebras over a cocommutative Hopf algebra H, builds a noncommutative Schouten–Nijenhuis bracket on double H-pseudoderivations, and uses it to derive Hamiltonian equations and integrable hierarchies.
- **In plain words**: This is a theory paper in abstract algebra that extends a known family of structures (double Poisson algebras and their vertex and multiplicative variants) to a more general setting governed by a Hopf algebra, a kind of symmetry-bookkeeping algebra. The authors show how these structures relate to "noncommutative bivectors," a generalized way of encoding the structure, and state that a key consistency condition (the double Jacobi identity) is equivalent to several other compatibility conditions. They apply this to define Hamiltonian-type equations and to construct integrable hierarchies, which are families of equations that share conserved structure, from operators in a smash product.
- **Why it matters**: It contributes to the algebraic framework behind Poisson structures, which connect to classical and quantum mechanics and to integrable systems. The text does not claim wider impact, and its relevance beyond this algebraic setting is unclear from the abstract alone.
- **Background needed**: - Poisson algebra: an algebra with a bracket that satisfies the Jacobi identity; it models the structure of classical mechanics.
- Noncommutative setting: the order of multiplication matters, so ideas must be generalized carefully.
- Hopf algebra: an algebraic structure that generalizes symmetry groups; a cocommutative one behaves symmetrically under a certain swap.
- Vertex algebras and pseudoalgebras: algebraic frameworks for infinite-dimensional symmetries, often used in integrable systems.
- Schouten–Nijenhuis bracket: a bracket on multivector fields used to express Poisson structures.
- Integrable hierarchy: an infinite family of compatible evolution equations with conserved quantities. · level: research-level

<details><summary>Original abstract</summary>

We introduce double Poisson $H$-pseudoalgebras over a cocommutative Hopf algebra $H$, generalizing double Poisson algebras, double Poisson vertex algebras and double multiplicative Poisson vertex algebras, and prove that their representation algebras carry Poisson $H$-pseudoalgebra structures. To relate double Poisson $H$-pseudoalgebra structures to noncommutative bivectors, we construct a double Schouten--Nijenhuis $H$-pseudobracket on the tensor algebra of double $H$-pseudoderivations for finitely generated $H$-differential algebras and relate this tensor algebra to multi-fold $H$-pseudobrackets. The associated noncommutative differential calculus shows that the double Jacobi identity is equivalent both to closure of the graph under the Dorfman $H$-pseudobracket and to compatibility of the double Koszul and Schouten--Nijenhuis $H$-pseudobrackets. As an application, we use the Lie algebra of local functionals induced by a double Poisson $H$-pseudobracket and its action on the underlying algebra to formulate Hamiltonian equations associated to double Poisson $H$-pseudoalgebras and construct integrable hierarchies from operators in a smash product.

</details>

## Representation theory

### [Quantum and $\imath$quantum dualities for metaplectic Gelfand--Graev spaces](https://arxiv.org/abs/2612.16767)
*Valentin Buciumas* · `math.RT` · arXiv:2612.16767v1 · relevance 0.16

- **In one sentence**: The paper builds actions of the quantum group U_q(sl_m-hat) (for GL_r) and an affine iquantum group of type AIII (for Sp_2r) on the Iwahori and spherical components of Gelfand-Graev spaces of metaplectic covers over non-archimedean local fields, relating p-adic intertwining operators to R- and K-matrices.
- **In plain words**: This is about the representation theory of certain symmetry groups (metaplectic covers of GL_r and Sp_2r) over p-adic number fields, a number system used in modern number theory. The authors find that spaces built from these groups, which encode how the groups act on special functions, carry hidden symmetries described by quantum groups. Using these symmetries, they identify some of these spaces with known objects such as the finite Fock space of Kashiwara-Miwa-Stern and dimensions of Whittaker models with dimensions of representations of quantum groups.
- **Why it matters**: The work links p-adic harmonic analysis to quantum groups and combinatorics, and it gives a computable route to dimensions of Whittaker models in type A via known results of Frenkel-Mukhin and Nakajima. It also gives new proofs of some results of Gao-Gurevich-Karasiewicz; the broader significance beyond this research area is not clear from the text.
- **Background needed**: - Representation theory: studying how groups act linearly on vector spaces.
- Metaplectic cover: a non-linear extension (a twofold-type covering group) of a classical group such as GL_r or Sp_2r.
- p-adic (non-archimedean local) field: a number system completing the rationals with respect to a prime-based size measure.
- Gelfand-Graev space / Whittaker model: a space of functions built from a unipotent subgroup and a character, used to study representations.
- Iwahori and spherical components: pieces of a representation fixed by a small or maximal compact subgroup; they are modules over Hecke algebras.
- Quantum groups and iquantum groups: deformations of symmetry algebras (Lie algebras) with a parameter q; iquantum groups are their twisted, symmetric-space-type variants.
- R-matrices and K-matrices: solutions of algebraic consistency equations used in integrable systems and quantum groups.
- Fock space and Schur algebras: standard algebraic objects in combinatorics and quantum group theory. · level: research-level

<details><summary>Original abstract</summary>

We study the Iwahori and spherical components of the Gelfand-Graev space associated to Savin's metaplectic $n$-cover of $\operatorname{GL}_r$ and the metaplectic $n$ cover of $\operatorname{Sp}_{2r}$ over a local non-archimedean field. The structure of these spaces as modules over the corresponding Hecke algebras has been described by the work of Gao-Gurevich-Karasiewicz and the author and Patnaik. Using affine Schur-Weyl dualities, we endow these spaces with actions of quantum group $U_q(\widehat{\mathfrak{sl}}_{m})$ in the case of $\operatorname{GL}_r$ and of an affine $\imath$quantum group $U_q^{\mathfrak{c}}(\widehat{\mathfrak{sl}}_{m})$ of type AIII in the case of $\operatorname{Sp}_{2r}$; the actions commute with the action of the corresponding Hecke algebra. Under these identifications, $p$-adic intertwining operators can be connected to R-matrices and K-matrices. As applications, we identify the endomorphism algebras of the Iwahori Gelfand-Graev space over the Iwahori Hecke algebra in terms of quantum affine Schur algebras of type A or C, and we identify the spherical Gelfand-Graev module with the finite Fock space of Kashiwara-Miwa-Stern or with a new type C analogue. We show that dimensions of Whittaker models for Iwahori-spherical representations of the two metaplectic groups can be identified with dimensions of certain representations of affine ($\imath$)quantum groups. In type A, these dimensions are computable by the work of Frenkel-Mukhin and Nakajima. Some of the results in type A are proved by Gao-Gurevich-Karasiewicz, for which we give new proofs.

</details>

### [Regularity of vertex operator algebras and their fixed-point subalgebras](https://arxiv.org/abs/2612.16197)
*Jiancai Sun, Ruochen Yang* · `math.QA` · arXiv:2612.16197v1 · relevance 0.16

- **In one sentence**: For a simple vertex operator algebra of CFT type with a finite group G of automorphisms, the paper shows, without assuming self-contragredience, that V is regular if and only if its fixed-point subalgebra V^G is regular.
- **In plain words**: This paper is about algebraic structures that mathematicians use to model symmetries of two-dimensional quantum field theories. It studies a structure V with a finite group of symmetries and asks when V and the part of it left unchanged by all those symmetries (the fixed-point part) share a key well-behaved property called regularity. The authors show that the two are equivalent: V is regular exactly when the fixed-point part is regular.
- **Why it matters**: The result says regularity passes down to the symmetry-invariant part under any finite symmetry group, and it does so without the extra assumption that V is self-contragredient. Regularity is a standard tidiness condition in this area, so the result may matter for classifying representations, but the text itself does not spell out further applications.
- **Background needed**: - Vertex operator algebra (VOA): an algebraic model of the chiral part of a two-dimensional conformal field theory, from physics and mathematics.
- CFT type: a VOA whose lowest-energy part is one-dimensional, the standard setting in the field.
- Simple: has no nontrivial proper ideals, so it cannot be split into smaller pieces of the same kind.
- Automorphism group: the set of structure-preserving symmetries of V; G is a finite subgroup of these.
- Fixed-point subalgebra V^G: the elements of V unchanged by every symmetry in G.
- Regular: a strong condition on V meaning every module decomposes nicely (in the paper's sense, the VOA is rational-like with well-behaved representations).
- Self-contragredient: a duality condition on representations that the paper does not need to assume.
- Representation theory: the study of how algebraic structures act on vector spaces. · level: research-level

<details><summary>Original abstract</summary>

Let $(V,Y,\mathbf{1},\omega)$ be a simple vertex operator algebra of CFT type, and let $G$ be a finite subgroup of $\mathrm{Aut}(V,\omega)$. We prove, without assuming that $V$ is self-contragredient, that $V$ is regular if and only if the fixed-point subalgebra $V^G$ is regular. In particular, the fixed-point subalgebra of a regular vertex operator algebra of CFT type under any finite group of automorphisms is regular.

</details>

## Number theory

### [Trilinear Rankin--Cohen Brackets via Representation Theory](https://arxiv.org/abs/2612.16919)
*Andrei Mandelshtam, Shaul Zemel* · `math.NT` · arXiv:2612.16919v1 · relevance 0.38

- **In one sentence**: The paper constructs minimal trilinear operators on modular forms using vector-valued modular forms, and defines maps intended for a follow-up paper on multilinear operators of more than three modular forms.
- **In plain words**: This work is about a family of mathematical rules that take three special symmetric functions (modular forms) and combine them into a new one. The author builds the simplest such combining rules by using a more general kind of symmetric function, found through representation theory, which is the study of how symmetries can be described by matrices. The text says these maps will be used in a later paper that handles combinations of more than three forms.
- **Why it matters**: Rankin–Cohen brackets are classical tools for producing new modular forms from old ones, so extending them to three inputs is a natural step in that line of work. The provided text is only a short abstract, so its broader significance and connections are not stated and should be checked against the full paper.
- **Background needed**: - Modular forms: highly symmetric complex functions on the upper half-plane that transform in a controlled way under a family of substitutions; they appear throughout number theory.
- Rankin–Cohen brackets: known operations that combine two modular forms into another modular form, the three-input version is the subject here.
- Vector-valued modular forms: modular forms whose outputs are lists (vectors) of functions, used as a flexible building tool.
- Representation theory: the study of how groups of symmetries act on vector spaces, used here to organize and construct the operators.
- Multilinear operator: a rule that is linear in each of several inputs separately. · level: research-level

<details><summary>Original abstract</summary>

We construct minimal trilinear operators on modular forms using vector-valued modular forms, and define maps that will be used in a sequel paper for considering multilinear operators of more modular forms.

</details>

### [Integral of meromorphic modular forms via a two-variable kernel](https://arxiv.org/abs/2612.17278)
*Kam Cheong Au* · `math.NT` · arXiv:2612.17278v1 · relevance 0.24

- **In one sentence**: The paper evaluates real parts of integrals of meromorphic modular forms with poles at CM points, expressing them via real-analytic Eisenstein series and, for small class groups, via Dirichlet L-functions, using a two-variable integration kernel and a creative-telescoping identity.
- **In plain words**: The paper studies a family of integrals built from special symmetric functions on the complex plane, called modular forms, that are allowed to blow up at certain special points. The authors show that the real part of these integrals can be written in terms of known families of functions (Eisenstein series), provided a certain space of forms is trivial. In the special case where the blow-up points are tied to a small set of number-theoretic objects, they obtain explicit values in terms of Dirichlet L-functions, some of which the text says have not been recorded before.
- **Why it matters**: Explicit evaluations of such integrals link analytic objects (integrals and L-values) to arithmetic ones, which is the kind of result number theorists use to test and extend known relations. The text also names connections to magnetic modular forms, non-critical L-values, Shintani L-functions and polylogarithms, but it does not show how far these connections go, so their significance is unclear from the abstract alone.
- **Background needed**: - Modular forms: highly symmetric complex functions under a group of transformations of the upper half-plane.
- Meromorphic: functions allowed to have poles (points where they blow up), but otherwise well-behaved.
- CM points: special points of the upper half-plane tied to quadratic number fields with complex multiplication.
- Class group: a finite group measuring how far a number field is from having unique factorization; "small" means few classes.
- Eisenstein series: explicit standard families of modular forms, here in a real-analytic (non-holomorphic) version.
- Dirichlet L-functions: infinite series over integers with a character, central to number theory.
- L-values: special values of L-functions, often encoding arithmetic information.
- Creative telescoping: a technique for proving identities by finding a simpler expression whose differences give the target. · level: research-level

<details><summary>Original abstract</summary>

We evaluate the real parts of a class of integrals of meromorphic modular forms in terms of real-analytic Eisenstein series, provided the corresponding cusp space is trivial. When the poles lie at CM points and the class group is small, we obtain explicit evaluations in terms of Dirichlet $L$-functions, including examples that have not yet been recorded in the literature. Our method uses a two-variable integration kernel and a creative-telescoping style identity. We also discuss connections to magnetic modular forms, non-critical $L$-values of CM forms, Shintani $L$-functions, and the algebraic theory of polylogarithms.

</details>

## Algebraic geometry

### [A $(-2)$-shifted symplectic structure for the $PU(r)$ monopole equations](https://arxiv.org/abs/2612.15810)
*Martijn Kool, Jan Manschot, Richard P. Thomas* · `math.AG` · arXiv:2612.15810v1 · relevance 0.16

- **In one sentence**: The paper builds a new enumerative invariant on algebraic surfaces from nonabelian Seiberg-Witten equations using a (-2)-shifted symplectic structure, with a C* action splitting the moduli space into instanton and monopole fixed loci.
- **In plain words**: This paper is about counting objects attached to smooth geometric surfaces, the kind of counts that mathematicians use to tell surfaces apart. The authors build a new counting tool from equations that come from physics (Seiberg-Witten equations, generalised to a nonabelian setting). They report that the counts reduce to integrals over a known family of spaces called Hilbert schemes, and that this gives a simpler route to an existing formula of Mochizuki's.
- **Why it matters**: The text claims the framework simplifies a known proof, extends earlier calculations, and proposes a mathematical definition of a physics partition function (for a supersymmetric gauge theory with a fundamental hypermultiplet). Whether these claims hold up depends on the full technical argument, which is not in the summary, so the significance should be treated as provisional.
- **Background needed**: - Algebraic surface: a smooth, complex geometric surface studied with algebraic tools.
- Moduli space: a space whose points are classes of geometric objects (here, sheaves or bundles) of a fixed type.
- Enumerative invariant: a number or class that counts such objects and is unchanged under deformation of the surface.
- Seiberg-Witten and Donaldson invariants: counts from gauge theory in physics, known to be equivalent in many cases, that distinguish smooth 4-manifolds.
- Shifted symplectic structure: a derived-geometry generalisation of the symplectic form used in classical mechanics, giving a way to define virtual counts.
- C* action: a symmetry by rescaling, whose fixed points simplify calculations (localisation).
- Partition function: a physics quantity, here a generating function of invariants for a twisted gauge theory.
- Hilbert scheme: a space parametrising subschemes of a surface, whose integrals are well studied. · level: research-level

<details><summary>Original abstract</summary>

We define a new enumerative sheaf theory on algebraic surfaces using nonabelian Seiberg-Witten equations and $(-2)$-shifted symplectic structures. The compact moduli space admits a $\mathbb C^*$ action with two fixed loci: the instanton locus (the moduli space of stable sheaves) and the monopole locus parametrising lower rank objects. This ultimately reduces all instanton invariants to known integrals over Hilbert schemes. It gives a much simpler proof of Mochizuki's formula and proves two generalisations. It has applications to the universality of Segre invariants, the equivalence of Donaldson and Seiberg-Witten invariants, and it extends known Vafa-Witten calculations. We argue the invariants provide a mathematical definition of the partition function of topologically twisted $\mathcal N=2$ supersymmetric Yang-Mills theory with gauge group $SU(r)$ and a hypermultiplet in the fundamental representation (SQCD), formulated on an algebraic surface.

</details>

### [Cuspic representation of class-three curves and the attainment problem for numerical ranges](https://arxiv.org/abs/2612.16531)
*Petr Blaschke* · `math.FA` · arXiv:2612.16531v1 · relevance 0.10

- **In one sentence**: The paper completely solves the attainment problem for 3x3 complex matrices by classifying which admissible sets arise as numerical ranges, using Kippenhahn curves of class three and a new "cuspic" representation of those curves.
- **In plain words**: The paper asks which closed, bounded shapes in the complex plane can be produced as "numerical ranges" of small grids of numbers called matrices. For grids of size 3 by 3, it gives a full answer. The authors do this by studying a family of curves tied to these shapes and rewriting them in a new form that makes the conditions easy to state geometrically.
- **Why it matters**: Numerical ranges link matrix theory to geometry and operator theory, so a complete answer for the 3x3 case closes a long-standing question in that area. The text does not say how far the methods extend beyond 3x3, so broader impact is uncertain.
- **Background needed**: - Matrix: a rectangular grid of complex numbers; a 3x3 matrix has three rows and three columns.
- Numerical range: the set of all values z*Ax (for unit vectors x), plotted as points in the complex plane; it is always closed, bounded and convex.
- Attainment problem: deciding which closed, bounded planar sets can be exactly the numerical range of some finite matrix.
- Kippenhahn curve: a real algebraic curve associated with a matrix whose dual description determines its numerical range boundary.
- Algebraic curve and class: a curve given by polynomial equations; its class is the number of tangent lines through a generic point, and class three is the case studied here.
- Cusp: a sharp point on a curve where it folds back on itself. · level: research-level

<details><summary>Original abstract</summary>

The attainment problem asks which closed and bounded subsets of the complex plane can be realized as numerical ranges of finite matrices. In this paper, we provide a complete solution to this problem for $3\times3$ matrices. Our approach is based on the study of algebraic curves of class three arising as Kippenhahn curves. We introduce a new representation of these curves, called the cuspic representation, which allows us to formulate necessary and sufficient conditions for attainability in simple geometric terms. Moreover, we explicitly construct a matrix attaining any admissible curve and provide a geometric characterization of the flat portions of its numerical range.

</details>

## Topology

### [Chern-Simons invariants of statistical 3-manifolds](https://arxiv.org/abs/2612.16806)
*Taiju Suzuki* · `math.DG` · arXiv:2612.16806v1 · relevance 0.13

- **In one sentence**: The paper defines an R/Z-valued Chern-Simons invariant for closed oriented statistical 3-manifolds using their torsion-free connection, shows it is invariant under conformal-projective changes, and proves its critical points are exactly the conformally-projectively flat statistical structures.
- **In plain words**: The paper studies a geometric "shape score" for three-dimensional spaces that carry an extra structure called a statistical structure, which describes how distances and directions are compared between nearby points. The authors assign a number, modulo one, to such a space in the same spirit as the Chern-Simons invariant used for ordinary curved spaces. They show the number does not change under certain allowed reshapings, and that the spaces where it is "stationary" are exactly the ones that look flat in a suitable sense.
- **Why it matters**: This extends a known result of Chern and Simons, which characterized locally conformally flat metrics, to the more general setting of statistical manifolds. It is a mathematical characterization result; the text does not indicate applications beyond this geometric setting.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space, here of dimension 3 and closed (no boundary) and oriented (consistent sense of handedness).
- Connection: a rule for comparing vectors at nearby points, which determines how one moves "straight" across a curved space.
- Statistical structure: a pair of a metric and a torsion-free connection satisfying a compatibility condition; it arises in information geometry, where it models families of probability distributions.
- Torsion-free: the connection has no twisting term, so it is the usual kind of comparison rule used in geometry.
- Chern-Simons invariant: a number built from a connection over a 3-dimensional space, taken modulo 1, that tracks global shape information.
- Conformal-projective change: a reshaping that rescales the metric and alters the connection in a controlled way, preserving angles and the "straightness" of paths up to reparametrization.
- Critical point: a configuration where the invariant does not change to first order under small deformations, analogous to a peak or valley of a function.
- Conformally-projectively flat: locally equivalent to the simplest flat model under these allowed reshapings. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we define an $\mathbb{R}/\mathbb{Z}$-valued Chern-Simons invariant of a closed oriented statistical 3-manifold from the associated torsion-free connection. We first show that this invariant is preserved under conformal-projective changes. Next, viewing this invariant as a functional on the space of all statistical structures on a closed oriented 3-manifold, we prove that its critical points are precisely the conformally-projectively flat statistical structures. This extends the characterization of locally conformally flat metrics by Chern and Simons to statistical manifolds.

</details>

### [Counterexamples to Rognes' connectivity conjecture](https://arxiv.org/abs/2612.16744)
*Benjamin Br\"uck, Jeremy Miller, Kevin Ivan Piterman* · `math.AT` · arXiv:2612.16744v1 · relevance 0.06

- **In one sentence**: The paper disproves Rognes' conjecture that the common basis complex is highly connected for Euclidean domains and local rings, by exhibiting counterexamples among 15 Euclidean rings of integers of quadratic number fields, and it also finds nonzero high-dimensional rational cohomology of special linear groups for those rings.
- **In plain words**: This paper concerns a conjecture by Rognes, from work in the 1990s, about a geometric object tied to the algebraic K-theory of rings (a way of counting structure in number systems). The authors show the conjecture is false for 15 specific number rings. They also find nonzero patterns in certain high-dimensional algebraic invariants of special linear groups, which answers a question posed by Brück, Santos Rego and Sroka in the negative.
- **Why it matters**: The conjecture gave a hoped-for general pattern for a central object in K-theory, so a clear counterexample shows that the pattern cannot be assumed in general. The text does not say how far the result reaches beyond these 15 rings, so its wider consequences are uncertain.
- **Background needed**: - Algebraic K-theory: a family of invariants that assign algebraic data to a ring, studied with tools from homotopy theory.
- Rank filtration: a way of sorting the pieces of K-theory by a rank-like index.
- Simplicial complex: a space built from points, segments, triangles and their higher analogues; "highly connected" means it has no holes up to a high dimension.
- Euclidean domain: a ring where a division-with-remainder procedure works, like the integers.
- Quadratic number field and its ring of integers: number systems obtained by adjoining a square root to the rationals.
- Special linear group: the group of matrices with determinant 1 over a ring.
- Rational cohomology: an algebraic invariant of a group or space, computed with rational numbers. · level: research-level

<details><summary>Original abstract</summary>

In the 1990s, Rognes proved that the associated graded of the rank filtration of the algebraic $K$-theory spectrum of a ring is given by the homotopy orbits of the general linear group acting on the suspension of the suspension spectrum of a simplicial complex called the common basis complex. He conjectured that this complex is highly connected for all Euclidean domains and local rings. We disprove this conjecture for 15 Euclidean rings of integers of quadratic number fields. For the same rings, we find nonzero classes in the high-dimensional rational cohomology of special linear groups, which gives a negative answer to a question of Br\"uck--Santos Rego--Sroka.

</details>

## Dynamical systems

### [Second-Type Carleman Linearization of equivariant Dynamical Systems with Permutation Symmetry](https://arxiv.org/abs/2612.15962)
*Panpan Chen, Nader Motee, Qiyu Sun* · `math.DS` · arXiv:2612.15962v1 · relevance 0.19

- **In one sentence**: The paper proposes a symmetry-aware second-type Carleman linearization for analytic, permutation-equivariant nonlinear dynamical systems, proves exponential convergence of its finite truncation over a finite time interval when the initial state is near the linearization point, and tests it on the Lorenz-96 system against conventional Carleman linearization.
- **In plain words**: Many nonlinear systems, such as weather-like models, behave the same way when their components are swapped or rearranged. The authors turn such a system into a larger but linear system, a standard trick called Carleman linearization, and use the symmetry to reduce how many extra variables that larger system needs. They linearize around the starting state rather than an equilibrium point, and prove that approximating the system this way gets accurate exponentially fast when the starting state is not too far from the reference point.
- **Why it matters**: Linear systems are far easier to analyze and compute with, so cutting the size of the linearized approximation while keeping its accuracy could matter for simulating large symmetric systems. The text reports numerical tests only on the Lorenz-96 system, so its broader practical value is not yet established from this text alone.
- **Background needed**: - Dynamical system: a rule that describes how a state (a list of numbers) changes over time.
- Equivariant under a symmetry group: the rule behaves consistently when the components are permuted or transformed by the symmetry; this can reduce the effective dimension of the problem.
- Carleman linearization: rewrites a nonlinear system as a very large linear system by adding auxiliary variables for monomials (products of state components); a finite truncation gives an approximation.
- First vs. second type: the first type expands around an equilibrium point; the second type expands around the initial state.
- Exponential convergence: the approximation error shrinks at an exponential rate as the truncation order grows, within a time window and near the reference point.
- Lorenz-96: a standard test model of chaotic atmospheric-like dynamics with cyclic symmetry. · level: research-level

<details><summary>Original abstract</summary>

Equivariant dynamical systems, whose dynamics are equivariant under the action of a symmetry group, arise naturally in numerous applications and exhibit rich structures in which symmetries reduce the effective dimensionality, organize solutions into invariant subspaces, and constrain the possible bifurcation behaviors. In this paper, we propose a symmetry-aware Carleman linearization that incorporates the symmetry structure of the dynamical system to reduce the number of auxiliary variables introduced during linearization, while retaining the exponential convergence of its finite-section approximation. Carleman linearization is commonly classified into two types: one performed around an equilibrium point and the other around the initial state of the dynamical system. In this paper, we introduce a novel Carleman linearization of the second type for nonlinear dynamical systems whose governing vector field is analytic in a neighborhood of the linearization point, and prove that its finite-section approximation converges exponentially over a finite time interval whenever the initial state lies not too far away from the linearization point. Numerical experiments on the Lorenz-96 system are performed to demonstrate the effectiveness of the proposed Carleman linearization and to compare its performance with that of the conventional Carleman linearization.

</details>

### [Computing freezing potentials from prescribed ergodic measures](https://arxiv.org/abs/2612.15809)
*C. Evans Hedges* · `math.DS` · arXiv:2612.15809v1 · relevance 0.12

- **In one sentence**: For a given ergodic measure with its entropy, the paper constructs a continuous potential that makes that measure the unique equilibrium state for every inverse temperature beta at or above 1, for continuous actions of countably infinite discrete amenable groups on compact metric spaces with bounded upper semicontinuous entropy.
- **In plain words**: The paper studies how to build an energy-like rule for a system so that one particular long-run statistical pattern is the only stable outcome at every temperature above a set threshold. Given a target pattern and its entropy (a measure of how much disorder it carries), the authors show how to compute such a rule as a continuous function of that pair. The result is stated in the abstract as a computability statement: the rule can be found by a search through open balls, given some assumptions about computing norms and approximating pressure from above.
- **Why it matters**: The text shows a constructive, computable answer to a question about which statistical patterns can be made uniquely stable under changing temperature, which is of interest to people studying phase transitions and equilibrium states. I have not checked the full proofs or the scope of the assumptions, and the text does not say how the results relate to specific physical or applied systems.
- **Background needed**: - Ergodic measure: a statistical description of long-run behaviour of a system that cannot be split into smaller invariant pieces.
- Entropy of a measure: a number quantifying the disorder or information rate of that pattern.
- Potential: a function on the system's states that assigns an energy-like value.
- Equilibrium state: the statistical pattern that maximises entropy plus average potential, weighted by inverse temperature beta; higher beta means lower temperature.
- "Freezing" potential: a potential for which the equilibrium state stays fixed for all beta at or above a threshold, so the system stops changing as it cools.
- Amenable group: a generalised notion of symmetry (acting on space or time) that allows averaging, used here as the setting for the dynamics.
- Uniform norm: the largest absolute value a function takes, used to measure how close two potentials are.
- Upper semicontinuity: a mild continuity condition on the entropy function. · level: research-level

<details><summary>Original abstract</summary>

Given an ergodic measure $\mu$ and its entropy, we compute a continuous potential for which the measure is the unique equilibrium state at every inverse temperature $\beta\geq1$. We can choose this potential as a computable continuous function of the pair $(\mu,h(\mu))$, where the space of potentials carries the uniform norm. We consider continuous actions of countably infinite discrete amenable groups on compact metric spaces with bounded upper semicontinuous entropy. We assume that, given a basic potential, we can compute its norm and approximate its pressure from above. Overt choice gives a freezing potential by a search through open balls.

</details>

## Combinatorics

### [Proof of the girth conjecture for $D(k,q)$ in characteristic 2](https://arxiv.org/abs/2612.15984)
*Chen Zhang, Lingchao Meng, Xiaoyan Cheng et al.* · `math.CO` · arXiv:2612.15984v1 · relevance 0.21

- **In one sentence**: The paper proves the Füredi et al. girth conjecture for the Lazebnik-Ustimenko graphs D(k,q) in the case of characteristic 2 (q a power of 2), which the text says was previously open in full generality.
- **In plain words**: This paper is about a family of highly structured networks, called Lazebnik-Ustimenko graphs, that are built from simple algebra over finite fields. These graphs have a measure called "girth," the length of their shortest cycle, and a 1995 conjecture predicts exactly what that length is. The paper confirms this prediction for the case where the underlying number system has characteristic 2, meaning arithmetic works modulo 2.
- **Why it matters**: Graphs with large girth and high symmetry are useful in coding theory and related areas, so pinning down their exact girth matters for that work. The text does not say what further applications the result has, so the wider significance beyond this specific conjecture is unclear from the text alone.
- **Background needed**: - Graph: a set of points (vertices) joined by lines (edges); bipartite means the points split into two groups with edges only between groups.
- Girth: the length of the shortest cycle in a graph; larger girth means fewer short loops.
- Finite field (over q elements): a finite number system where addition and multiplication wrap around; characteristic 2 means 1+1=0.
- Lazebnik-Ustimenko graphs D(k,q): an explicit algebraic construction of graphs with parameter k and field size q.
- Füredi et al. (1995) conjecture: a proposed formula for the exact girth of D(k,q), stated in the original paper; the text says it is not yet fully proven.
- Coding theory: the study of error-correcting codes, where graphs like these are used. · level: research-level

<details><summary>Original abstract</summary>

Lazebnik-Ustimenko graphs $D(k,q)$ are a well-known family of bipartite graphs with high symmetry and large girth, widely studied in algebraic graph theory and coding theory. In 1995 F\"{u}redi et al. put forward a celebrated conjecture concerning the exact girth of $D(k,q)$, which is still unresolved in full generality. In this paper we settle the conjecture in characteristic 2.

</details>

### [Two-distance embeddings in $\mathbb{R}^d$ with fixed clique covering number](https://arxiv.org/abs/2612.17329)
*Roman Pervutinskiy, Oleg R. Musin* · `math.CO` · arXiv:2612.17329v1 · relevance 0.18

- **In one sentence**: The paper defines dim_2({n_1,...,n_c}), the minimum dimension in which a graph with prescribed clique sizes and clique covering number admits a two-distance embedding, and gives bounds on it and links to combinatorial designs.
- **In plain words**: This paper is about placing the points of a network in space so that only two different straight-line distances occur between connected or unconnected pairs. The authors ask how many dimensions are needed to do this when the network is built from a given set of groups of mutually connected points (cliques) and a fixed number of such groups is needed to cover it. They define a function that gives this minimum dimension, prove several bounds on it, and note connections to known problems about arrangements called combinatorial designs.
- **Why it matters**: Two-distance sets are a classical question in discrete geometry, and the paper connects that question to combinatorial designs, a well-studied area. The text given is only the abstract, so I cannot judge how strong the bounds are or how central the connection is.
- **Background needed**: - A graph is a set of points (vertices) with some pairs joined by edges.
- A clique is a set of points that are all joined to each other; a clique covering number is the fewest cliques needed to cover every edge.
- A two-distance embedding places the points in R^d so that every pair of points is at one of only two distances.
- The dimension d is the number of coordinates needed for the placement.
- Combinatorial designs are arrangements of points into blocks with balance properties, studied in discrete mathematics. · level: research-level

<details><summary>Original abstract</summary>

We introduce the function $\dim_2(\{n_1, \dots, n_c\})$ that gives the minimum dimension of a two-distance embedding of a graph with prescribed clique sizes and clique covering number. We give several bounds on this function and observations on the corresponding constructions and relate it to known problems in combinatorial designs.

</details>

## Numerical analysis

### [Efficient computation of uncertainty for statistical finite elements using domain decomposition](https://arxiv.org/abs/2612.15562)
*Brandon John O'Connell, Keith Worden, Timothy James Rogers* · `math.NA` · arXiv:2612.15562v1 · relevance 0.20

- **In one sentence**: The paper proposes restricting uncertainty modelling in statistical finite element methods (statFEM) to non-overlapping subdomains chosen by engineering judgement, to cut the cost of propagating uncertainty over static elasticity problems.
- **In plain words**: Engineers use computer simulations of structures, such as how a bridge part bends under load, but those simulations are only as reliable as their assumptions. This paper describes a way to attach honest uncertainty estimates to such simulations while spending less computing effort, by treating uncertainty as present only in the parts of the model where engineers are least sure. The authors report that, in their tests on static elasticity problems, this saved substantial computation while keeping the predictions accurate.
- **Why it matters**: Full uncertainty quantification is often too expensive for large or complex models, so a method that focuses it where it matters could make such analysis more practical. The text does not show how the approach performs beyond the static elasticity tests it describes, so its wider value is not yet established.
- **Background needed**: - Finite element method: a standard way of computing how a physical object deforms or stresses by splitting it into many small pieces (elements).
- Statistical/stochastic finite element method: an extension that treats material properties or model inputs as uncertain (random) and reports the resulting uncertainty in the prediction.
- Subdomain / domain decomposition: dividing a model into regions and treating each region separately.
- Dimensionality: the number of uncertain quantities that must be tracked; fewer means cheaper computation.
- Static elasticity: calculating how an elastic body deforms under a steady load. · level: research-level

<details><summary>Original abstract</summary>

Finite element methods underpin modern computational mechanics, however their predictive capabilities are fundamentally limited by modelling uncertainties arising from idealised assumptions, variability, and incomplete knowledge. Consequently, statistical and stochastic finite element methods have been developed as principled tools for appropriately considering and incorporating uncertainty into models. Whilst these methods provide a principled means to quantify uncertainty, their required computational cost can often render them impractical for large-scale or complex systems. However, practical engineering judgement suggests that confidence in model fidelity is often spatially localised to specific materials, components, or subregions of a model; whilst the rest of a domain can be considered well-characterised. This observation motivates a subdomain-based approach to modelling uncertainty, one in which stochasticity is confined to specific regions, where the resulting uncertainty is then propagated to the rest of the solution field. This paper proposes a new approach for modelling structural uncertainty through a subdomain-based approach for stochastic and statistical finite element models. By only considering uncertainty in specific (non-overlapping) subdomains, identified using engineering insight, the proposed method can substantially reduce the dimensionality of the stochastic problem whilst preserving a global estimate of the uncertainty. In this work, the proposed approach is demonstrated for the statistical finite element method (statFEM) and applied to static elasticity problems. Numerical studies show significant computational savings compared to conventional approaches, whilst maintaining prediction accuracy. This framework provides a scalable pathway towards practical stochastic finite element modelling for complex engineering systems with domain knowledge of uncertainty.

</details>

### [Finite element method with fractional left-rectangular and L1 temporal discretizations on a uniform temporal mesh for nonlinear constant-delay subdiffusion equations](https://arxiv.org/abs/2612.16522)
*Kaile Qiu, Weiping Bu* · `math.NA` · arXiv:2612.16522v1 · relevance 0.19

- **In one sentence**: A fully discrete finite element scheme, using the fractional left-rectangular and L1 time discretizations on a uniform mesh, is analyzed for nonlinear subdiffusion equations with a constant time delay in the source term, yielding local truncation error bounds and local-in-time stability and convergence without growing Mittag-Leffler function terms.
- **In plain words**: This paper studies a numerical method for a type of slow-spreading process modeled by a differential equation with memory, where the rate of change depends on the present state and on the state at a fixed earlier moment. The authors build a computer scheme that discretizes time with two standard fractional-order rules and space with the finite element method. They report error estimates and stability results, and check these with numerical tests.
- **Why it matters**: Subdiffusion models with time delay appear in areas such as anomalous transport, and reliable numerical schemes are needed to simulate them. The text says the key difficulty, handling a nonlinear term that mixes the current value with a delayed value, is addressed by a new matrix decomposition; its broader significance beyond this class of problems is not established in the text.
- **Background needed**: - Subdiffusion: diffusion slowed by memory effects, modeled with fractional (non-integer-order) derivatives.
- Riemann–Liouville fractional derivative: an operator that encodes the full history of a function.
- Constant time delay: the source term depends on the solution at a fixed earlier time.
- Finite element method: a standard way to approximate solutions of PDEs by piecewise simple functions on a mesh.
- Uniform temporal mesh: time split into equal steps.
- L1 formula and fractional left-rectangular rule: standard numerical approximations of fractional derivatives/integrals.
- Local truncation error: the error made by one step of the scheme, assuming exact previous values.
- Stability and convergence: the scheme stays bounded and its approximations approach the true solution as the mesh is refined.
- Mittag-Leffler functions: special functions that typically appear in solutions of fractional equations. · level: research-level

<details><summary>Original abstract</summary>

This paper develops a numerical method for nonlinear subdiffusion equations with a Riemann--Liouville fractional derivative and a nonlinear source term that depends on both the current value of the unknown function and its value at a constant time delay. By employing the fractional left rectangular rule and the L1 formula for time discretization on a uniform temporal mesh and the finite element method for spatial discretization, a fully discrete finite element scheme is proposed for the considered problems. Under broader time regularity assumptions and a Lipschitz condition, the local truncation error estimates are established for the above two temporal fractional discretizations, thereby extending the classical results. Since the discretization of the fractional integral of the nonlinear term involves both the unknown function and the delay term, existing methods cannot be directly applied to derive the stability and convergence of the numerical scheme. To overcome this difficulty, we introduce a novel matrix decomposition for the matrix form of the numerical scheme, which enables us to establish stability and local-in-time convergence results for the numerical scheme that do not involve growing Mittag-Leffler functions. Finally, these established theoretical results are validated by some numerical tests.

</details>

## Logic and foundations

### [When is the Rezk completion of a polynomial closed under $\Sigma$ and $\Pi$?](https://arxiv.org/abs/2612.16604)
*Eric Makoto Schmid Jr* · `math.CT` · arXiv:2612.16604v1 · relevance 0.19

- **In one sentence**: The paper gives an exact criterion for when the Rezk completion (a univalent replacement) of a non-univalent polynomial remains closed under Σ and Π type formers, with a sufficient projectivity condition and counterexamples showing the condition cannot be dropped.
- **In plain words**: The paper studies a way of modelling dependent type theory, the formal language underlying some proof assistants and programming languages, using mathematical objects called polynomials. Such a model is not always "clean"; the authors ask when the cleaned-up version, called the Rezk completion, still supports the basic ways of building new types. They show that it does exactly when the original structure does, and that a certain choice-type condition is enough, with examples showing the condition cannot simply be removed.
- **Why it matters**: It settles an open question left by Abbott-style work on polynomial universes (Aberlé and Spivak) by giving a precise answer, which matters for building semantic models of type theory. The text does not indicate wider applications beyond this area.
- **Background needed**: - Dependent type theory: a logical system where types can depend on values, used in proof assistants.
- Homotopy type theory: a version of type theory where equality is treated geometrically, with types as spaces.
- Univalence: the principle that equivalent types can be identified; a polynomial is univalent when this holds for its structure.
- Polynomial (in this sense): a mathematical way of describing a family of types indexed by positions, used as a semantic model.
- Rezk completion: a universal way of replacing a structure by a univalent one.
- Σ and Π: the formers for forming dependent pair types (like "for some x") and dependent function types (like "for all x").
- Projectivity / choice principle: a condition resembling the axiom of choice, which lets one pick elements uniformly.
- Cartesian lens: a formal device for expressing closure of a structure under type formers. · level: research-level

<details><summary>Original abstract</summary>

Aberl\'e and Spivak axiomatise models of dependent type theory as polynomial universes: univalent polynomials in homotopy type theory equipped with cartesian lenses expressing closure under type formers. Every polynomial has a universal univalent quotient, its Rezk completion, and they leave open which conditions on a non-univalent polynomial guarantee that its completion is again closed under $\Sigma$ or $\Pi$. We answer this as follows. (1) The completion of $u$ is closed under a dependent type former $F$ exactly when the image of $u$ in the universe is closed under $F$. (2) A sufficient condition is that $u$ is merely closed under $F$ and that the fibres of $u$ are projective with respect to the unit of the completion, a choice principle that holds automatically for univalent polynomials and for polynomials with finite fibres. (3) The condition cannot be dropped: we exhibit a polynomial with $\Sigma$- and $\Pi$-structures whose completion has no $\Pi$-structure, and a polynomial with a $\Sigma$-structure whose completion has no $\Sigma$-structure. Both counterexamples are theorems of plain homotopy type theory with a circle; no choice-violating model is required. Projectivity is not necessary.

</details>

### [A universe operator and a successor for polynomial universes](https://arxiv.org/abs/2612.16606)
*Eric Makoto Schmid Jr* · `math.CT` · arXiv:2612.16606v1 · relevance 0.11

- **In one sentence**: In homotopy type theory, the paper defines a univalent closure of Palmgren's universe operator for polynomial universes, proves it is the initial univalent Martin-Löf polynomial with unit, Σ and Π structure, and uses it to define a successor operation, leaving open whether a univalent superuniverse exists.
- **In plain words**: The paper works in a formal foundation for mathematics that treats types as spaces, and asks how to add a "successor" operation to a system of type universes (collections of types closed under basic constructions). Awodey's version of such a system lacks a successor, and the authors build one: a closure operation whose result is the smallest univalent system with the needed structure. They also reformulate the extra structure needed for a successor as a single mathematical object called a cartesian lens, though they do not show that a univalent version of this exists.
- **Why it matters**: It addresses a stated gap in Awodey's Martin-Löf algebras, which matter for relating type theory to algebraic set theory. The text does not indicate wider applications, so its broader significance is unclear from this abstract alone.
- **Background needed**: - Type theory: a formal system where mathematical objects are "types" and statements are checked by construction.
- Homotopy type theory: a version where equality of types corresponds to equivalence of spaces; univalence says equivalent types can be identified.
- Universe: a type whose elements are themselves types, closed under operations like Σ (dependent pairs) and Π (dependent functions).
- Polynomial functor: a standard way of describing a family of constructions by a set of positions and directions.
- Inductive-recursive definition: defining a universe and a decoding function for it simultaneously.
- Closure operator: an operation that returns the smallest object with a given property containing the input.
- Successor: the operation sending a universe to a larger one containing it, analogous to n+1 for numbers. · level: research-level

<details><summary>Original abstract</summary>

Awodey's Martin-L\"of algebras are a type-theoretic counterpart of the Zermelo-Fraenkel algebras of algebraic set theory, with one acknowledged gap: they have no successor operation. Working with the polynomial universes of Aberl\'e and Spivak in homotopy type theory, we study what a successor can be. For a polynomial $p$ we consider Palmgren's universe operator, the inductive-recursive universe $\mathcal{U}(p)$ generated by $p$ under $\mathbf{1}$, $\Sigma$ and $\Pi$, and we introduce its univalent closure $\overline{\mathcal{U}}(p)$, defined by a proposition-valued inductive predicate on the universe. We prove that $\overline{\mathcal{U}}(p)$ is the initial univalent polynomial with unit, $\Sigma$- and $\Pi$-structures under $p$, so that $\overline{\mathcal{U}}$ is a closure operator; that the Rezk completion of $\mathcal{U}(p)$ embeds in $\overline{\mathcal{U}}(p)$, with equality exactly when that completion is closed under $\Sigma$ and $\Pi$; that equality holds for finitary $p$ and fails for the polynomial of pointed types. The successor of a polynomial $u$ is $\mathrm{succ}(u)=\overline{\mathcal{U}}(u^{+})$, where $u^{+}$ adjoins a name for the type of positions of $u$; it is the least univalent Martin-L\"of polynomial containing $u$ as an internal family, and it is closed under the polynomial functor of $u$. Finally we formulate a superuniverse structure on a polynomial universe as a single cartesian lens, on a par with the lenses for $\Sigma$ and $\Pi$, and derive from it a universe operator and a successor on positions. Whether a univalent superuniverse can be constructed is left open.

</details>

## Mathematical physics

### [Supersymmetric transfer operators, functional saddle points and sparse random matrices](https://arxiv.org/abs/2612.14776)
*Oleg Evnin* · `cond-mat.dis-nn` · arXiv:2612.14776v1 · relevance 0.14

- **In one sentence**: A review-style talk on applying supersymmetric integral formulations of matrix resolvents, building on Bray-Rodgers and Fyodorov-Mirlin, to ensemble averages for large sparse random matrices, with links to disordered tight-binding chains and random trees.
- **In plain words**: The text is an abstract for a talk about random matrices, which are grids of numbers used to model systems of many interacting parts. Most real networks are sparse, meaning each part connects to only a few others, and the classic tools for dense random matrices do not work well for them. The speaker reviews a field-theory method that handles these sparse cases and shows how it relates to older work on disordered chains and random trees.
- **Why it matters**: Sparse random matrices model realistic systems such as social networks and ecological interaction webs, where stability depends on how connections are arranged. The text only describes a review and does not report new results, so its specific contribution cannot be judged from it.
- **Background needed**: - Random matrix: a matrix whose entries are random; its eigenvalues (characteristic numbers) describe how a system behaves.
- Sparse matrix: most entries are zero, so each node has only a few links on average (c stays finite as the system size N grows).
- Resolvent: a matrix function whose averages reveal the eigenvalue distribution.
- Ensemble averaging: averaging a quantity over many random draws of the matrix.
- Supersymmetric integral: a mathematical trick that combines bosonic and fermionic variables to make such averages tractable.
- Tight-binding chain: a simple model of a particle hopping along a line of sites, used in studies of disorder.
- Free probability: an alternative framework for large random matrices that does not apply to sparse cases here. · level: research-level

<details><summary>Original abstract</summary>

Sparse matrices appear naturally in our description of the real world as they encode interactions between multiple agents/degrees-of-freedom/subsystems/nodes where the number of agents N becomes large while the average number of links per agent c remains finite. This limitation may emerge from the inherent properties of the nodes that enable them to interact with only a limited number of other nodes, as in social networks, or the well-known propensity of large systems with all-to-all interactions to form instabilities, originally outlined by May, which forces such systems to settle on more sparse, or modular, interaction patterns. Conventional random matrix methods going back to Wigner and Dyson cannot be applied to such large, sparse random matrices, and nor are they accessible to the free probability methods that gained currency in recent years. A viable approach is to rely instead on statistical field theory technology for the ensemble averaging of matrix resolvents, as pioneered by Bray and Rodgers and recast in the attractive format of supersymmetric integrals by Fyodorov and Mirlin. I will review the latter formulation and its practical uses, as well as displaying connections with the literature on disorder in tight-binding chains and random trees.

</details>

### [Absence of Phase Transitions in the Repulsive Blume--Emery--Griffiths Model on the Square and Honeycomb Lattices](https://arxiv.org/abs/2612.15911)
*Paulo C. Lima* · `math-ph` · arXiv:2612.15911v1 · relevance 0.09

- **In one sentence**: The paper proves uniqueness of the Gibbs measure, exponential strong spatial mixing, and joint real analyticity of the pressure for the spin-one Blume–Emery–Griffiths model in the region x≤0, y≤−1 on the square and honeycomb lattices, using a connective-constant correlation-decay method adapted to a three-state system.
- **In plain words**: This is about a simple model of magnets in which each site can be pointing up, pointing down, or be empty, and the question is whether the material can settle into ordered phases as the temperature changes. The authors show that across a broad range of interaction settings on two common two-dimensional grids, the system has a single well-behaved equilibrium state at every positive temperature, so the ordered phases predicted by an earlier approximate theory do not occur there.
- **Why it matters**: The results sharpen a question left open by a mean-field (approximate) theory of this model, showing that certain predicted transitions are absent in two dimensions for the stated parameter region. The text does not indicate applications beyond this model class, so its wider significance is best judged by specialists.
- **Background needed**: - Spin-one model: each lattice site takes values −1, 0, or +1 (down, empty, up).
- Gibbs measure: the probability distribution describing the system in equilibrium at a given temperature; uniqueness means only one such distribution exists.
- Phase transition: a sudden qualitative change in behavior (e.g., spontaneous magnetization) as temperature or parameters vary.
- Strong spatial mixing: correlations between distant sites decay exponentially, so local influence fades quickly with distance.
- Pressure: the free-energy density; real analyticity means it is smooth in the parameters, which rules out sharp transitions.
- Connective constant: a lattice-geometry number counting self-avoiding walks, used to bound how far correlations can spread.
- Mean-field theory: an approximate method that ignores detailed fluctuations; the paper tests its predictions rigorously.
- Square and honeycomb lattices: standard two-dimensional arrangements of sites. · level: research-level

<details><summary>Original abstract</summary>

We consider the spin-one Blume-Emery-Griffiths model on the square lattice with nearest-neighbor pair energy $-[\sigma_i\sigma_j+y\sigma_i^2\sigma_j^2+x(\sigma_i^2+\sigma_j^2)]$. Throughout the region $x\leq0$, $y\leq-1$ we prove that, at every positive temperature, the Gibbs measure is unique, it satisfies exponential strong spatial mixing with constants uniform over the region, and the pressure is jointly real analytic in the inverse temperature and both interaction parameters; uniqueness also holds for the limiting zero-temperature specification. The region contains the whole antiquadrupolar-disordered (AD) line, where previous results gave absence of magnetization under additional restrictions and uniqueness and analyticity only at sufficiently high temperature, and the ferromagnetic-antiquadrupolar-disordered (FAD) triple point, where we recover uniqueness and add analyticity of the pressure. In the disordered region it covers the whole sector $x<0$, $y\leq-1$, substantially extending earlier criteria. Consequently, in two dimensions none of the phase transitions predicted by the mean-field theory of Hoston and Berker at FAD and on AD, nor the reentrant ordering it predicts in the disordered region, occur. The same results hold on the honeycomb lattice. The proof adapts the correlation-decay method based on the connective constant of self-avoiding walks, developed for the hard-core model, to this three-state system. It combines an exact multicomponent ratio recursion, a quadratic contraction estimate in nonlinear potential coordinates and an extension of the recursion to complex parameters; a finite algebraic positivity certificate supplies the key quantitative inequality.

</details>

## Optimization and control

### [A Fully Adaptive Method for the Optimal Control of Semilinear Elliptic PDEs Under Uncertainty Using Low-Rank Tensors](https://arxiv.org/abs/2612.16997)
*Sebastian Garreis, Michael Ulbrich* · `math.OC` · arXiv:2612.16997v1 · relevance 0.19

- **In one sentence**: The paper develops an adaptive, inexact trust-region optimal control algorithm for semilinear elliptic PDEs with uncertain coefficients, using low-rank tensor representations to balance discretization and solver errors in the physical and stochastic variables.
- **In plain words**: The paper studies how to steer a system described by an equation (a partial differential equation) when some of its inputs are uncertain, so the best control has to be chosen without knowing those inputs exactly. The authors prove that a solution to this control problem exists, derive the gradient needed for optimization, and extend error bounds from the deterministic case to the uncertain case. They then describe a numerical method that uses compressed tensor representations and adjusts its accuracy as it runs, and they report numerical experiments that illustrate how it behaves.
- **Why it matters**: Optimal control under uncertainty appears in engineering and science problems where material properties or loads are not known precisely, so a method that controls computational cost while keeping error guarantees is of practical interest. The text does not indicate specific applications or how the method compares with existing approaches, so its wider impact is unclear from this summary alone.
- **Background needed**: - Optimal control: choosing inputs to make a system's behaviour as close as possible to a goal, at minimal cost.
- Elliptic PDE: a steady-state equation (for example, describing heat or pressure distribution) where the solution is determined by the whole domain at once.
- Semilinear: the equation is linear in its highest-order term but may contain nonlinear terms in the unknown.
- Uncertain coefficients: some parameters of the equation are random, so the solution is a function of both space and random variables.
- Adjoint equation and reduced gradient: an auxiliary equation used to compute efficiently how the objective changes with the control.
- Trust-region algorithm: an optimization method that takes steps only within a region where a simplified model is trusted; "inexact" means the function and gradient are only computed to a set accuracy.
- Low-rank tensors: compressed representations of high-dimensional arrays, used here to handle many random variables efficiently.
- Discretization: replacing continuous space and randomness with finite grids or basis functions. · level: research-level

<details><summary>Original abstract</summary>

In this paper, an adaptive algorithm for the numerical solution of optimal control problems under uncertainty is presented. A class of semilinear elliptic partial differential equations (PDEs) with uncertain coefficients is analyzed. It governs an optimal control problem, for which the existence of a solution is shown and an adjoint-based expression of the reduced gradient is derived. Error estimates for a deterministic problem are generalized to the stochastic setting to apply an inexact trust-region algorithm to the problem. This method requires the evaluation of the objective function of the optimal control problem and its gradient up to a certain accuracy. These error bounds are transferred to bounds on the solution of the state and adjoint equation. An adaptive solution technique with low-rank tensors for the arising PDEs is presented. It balances the error contributions stemming from the discretization of the physical and stochastic spaces as well as from the inexact solution of the discrete system. Numerical results illustrate the operation and the properties of the algorithm.

</details>

### [An Inexact Trust-Region Algorithm for Constrained Problems in Hilbert Space and Its Application to the Adaptive Solution of Optimal Control Problems with PDEs](https://arxiv.org/abs/2612.16978)
*Sebastian Garreis, Michael Ulbrich* · `math.OC` · arXiv:2612.16978v1 · relevance 0.18

- **In one sentence**: An adaptive inexact trust-region method for minimizing a differentiable function over a closed convex set in Hilbert space, with global convergence proof and application to a semilinear elliptic PDE optimal control problem using a posteriori error estimators.
- **In plain words**: This paper studies how to find the best setting for a system described by equations, when the computations used to judge each candidate setting are only approximate. The authors design a step-by-step search method that tolerates rough objective values, rough gradients, and rough projections onto the allowed set, and they prove it still converges. They apply it to a control problem governed by a partial differential equation, using error estimates to decide how finely to discretize at each step.
- **Why it matters**: Many real optimal control problems are too costly to solve exactly, so a method that proves convergence while allowing approximation and adaptive mesh refinement is practically useful. The text suggests the framework is meant to extend to settings such as optimal control under uncertainty, but the text does not show results in those settings.
- **Background needed**: - Optimization: minimizing a function, possibly subject to constraints (here, a closed convex set of allowed choices).
- Trust-region method: an iterative method that only trusts a simple local model of the function within a shrinking or growing radius.
- Hilbert space: an infinite-dimensional generalization of ordinary Euclidean space used for functions.
- Gradient: the vector of slopes showing how the objective changes as the choice changes.
- Projection: mapping a point to the nearest allowed point in the constraint set.
- Partial differential equation (PDE): an equation relating a function to its rates of change in space; a semilinear elliptic PDE is a steady-state type with a mildly nonlinear term.
- Optimal control: choosing an input to a system governed by equations so that a cost is minimized.
- A posteriori error estimator: a computable quantity, calculated from an approximate solution, that bounds how far it is from the true solution.
- Adaptive discretization: refining the computational grid only where needed. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates an adaptive, inexact trust-region algorithm for minimizing a continuously differentiable function on a closed convex set in a Hilbert space. It allows for inexact objective function and gradient evaluations as well as an inexactly computed projection onto the feasible set. The global convergence of the method is proved and the implementation of the algorithm is discussed. The method is applied to the reduced formulation of an optimal control problem governed by a semilinear elliptic partial differential equation. A posteriori error estimators for the state and the adjoint state are developed and it is shown how they can be used to control the adaptive discretization such that all error bounds required by the algorithm are satisfied. The investigations of this paper are carried out in a way that makes them extendible to other settings, such as optimal control problems under uncertainty. Numerical experiments illustrate the adaptive behavior of the method.

</details>

## Statistics theory

### [Interaction in Private Estimation for Gaussian Time Series: More Pain, No Gain](https://arxiv.org/abs/2612.16890)
*Yann Issartel, Timoth\'ee Ly, Fran\c{c}ois Roueff* · `math.ST` · arXiv:2612.16890v1 · relevance 0.10

- **In one sentence**: Minimax rates for spectral density and fixed-lag autocovariance estimation of Gaussian stationary time series under sequentially interactive local differential privacy, showing the effective sample size stays at N·α⁴ rather than improving to N·α².
- **In plain words**: The paper looks at how accurately one can estimate the patterns in a time-ordered signal (how strongly its values are related over time and across frequencies) when each data point is privatized before anyone sees it. Earlier work suggested that letting the data collector talk back and forth with each contributor could recover the accuracy of ordinary, non-private data. The authors show this does not happen here: the simple one-round methods already reach the best achievable accuracy.
- **Why it matters**: It settles a question about whether a more complicated protocol is worth its cost in privacy-preserving statistics, with a clear answer for these two problems. The text does not say how far the conclusion extends beyond Gaussian time series, so its wider reach is uncertain.
- **Background needed**: - Local differential privacy (LDP): each person adds noise to their own data before sharing it, so the collector never sees raw values; the parameter α measures how strong the privacy is (smaller α means more privacy and more noise).
- Effective sample size: how many clean, independent observations the privatized data is worth; here it is N·α⁴ versus N·α² for independent data, so privacy costs much more for this setting.
- Non-interactive vs. sequentially interactive mechanisms: in the first, each contributor's privatized report is sent once and independently; in the second, the collector can use earlier reports to shape later questions.
- Minimax rate: the best worst-case error any estimator can achieve; a lower bound shows no method can beat it.
- Stationary Gaussian process: a random time series whose statistical behavior does not change over time and whose values follow a normal distribution.
- Spectral density and autocovariance: ways of describing how a time series' values correlate across lags or frequencies.
- KL divergence: a measure of how different two probability distributions are, used here to prove lower bounds. · level: research-level

<details><summary>Original abstract</summary>

We study two estimation problems for centered stationary Gaussian processes under local differential privacy (LDP): spectral density estimation and fixed-lag autocovariance estimation. When restricted to non-interactive LDP mechanisms, the minimax rates for both problems are known to involve an effective sample size $N\alpha^4$. For small $\alpha$, this is much smaller than the usual $N\alpha^2$ for independent observations. Interestingly, previous work reports that allowing sequentially interactive mechanisms restores the larger effective sample size $N\alpha^2$. Our main result, however, shows that no such improvement is possible: for both problems, the effective sample size remains $N\alpha^4$. Thus, the extra effort of designing sequentially interactive estimators brings no gain: simple non-interactive estimators are already minimax optimal. Our lower bounds rely on a new control of the KL divergence between privatized Gaussian laws, valid uniformly over all sequentially interactive LDP mechanisms.

</details>

### [Softmax Transformers Adaptively Learn Heterogeneous Functions in In-Context Nonparametric Regression](https://arxiv.org/abs/2612.17155)
*Thomas Anato, Mana Sakai, Masaaki Imaizumi* · `stat.ML` · arXiv:2612.17155v1 · relevance 0.10

- **In one sentence**: The paper proves that softmax-attention Transformers can, in-context, adaptively learn regression functions whose smoothness varies across the input domain over Besov classes (including small integrability index), reaching a minimax rate up to a log factor by mimicking a multiscale bandwidth-selection kernel estimator.
- **In plain words**: The paper asks whether a Transformer, the type of neural network behind many chatbots, can learn a curve from example input-output pairs given in its prompt when that curve is smooth in some places and rough in others. The authors prove that softmax attention lets a Transformer copy a procedure that picks, for each region, a suitable smoothing window size, and that this achieves the best possible accuracy up to a logarithmic factor. The text is a theoretical result; no experiments are described in the excerpt.
- **Why it matters**: Most earlier in-context learning theory assumes one smoothness level across the whole domain, so this extends the theory to more realistic, spatially uneven functions. It connects statistical nonparametric theory (adaptive estimation) with the mechanism of attention, though the practical relevance to real models is not established by the text.
- **Background needed**: - In-context learning: a model learns a task from examples supplied in its input prompt, without changing its weights.
- Nonparametric regression: estimating an unknown function from noisy data without assuming a fixed formula.
- Smoothness: how gently a function changes; rougher functions are harder to estimate.
- Besov classes: broad function families that describe varying smoothness, including sharp local features.
- Minimax rate: the best worst-case error rate any method can achieve; "optimal" means matching this.
- Adaptive / multiscale estimation: choosing the smoothing window (bandwidth) locally based on the data.
- Softmax attention: the weighting mechanism in Transformers that lets each position focus on relevant others. · level: research-level

<details><summary>Original abstract</summary>

We investigate the generalization performance of Transformers in an in-context nonparametric regression setting. While Transformers have been shown to learn general classes of smooth functions in-context, it remains unclear whether Transformers can learn functions whose smoothness varies across the input domain. In this study, we show that softmax Transformers can adapt to spatially heterogeneous smoothness in in-context nonparametric regression over Besov classes, including those with a small integrability index. Specifically, we prove that Transformers can achieve a minimax optimal rate up to a logarithmic factor by adapting to local variations in smoothness across the input domain. A key aspect of our proof is that softmax attention enables Transformers to approximate a multiscale estimation procedure that selects among bandwidths of a fixed-order kernel.

</details>

## Statistical methods and applications

### [Conditional Gaussian Graphical Models for Replicated Multivariate Time Series](https://arxiv.org/abs/2612.16878)
*Zeda Li, Qi Xia* · `stat.ME` · arXiv:2612.16878v1 · relevance 0.20

- **In one sentence**: A frequency-domain conditional graphical model for replicated multivariate time series that estimates covariate-dependent spectral precision matrices by smoothing across frequencies and covariates, with convergence rates under a double-asymptotic regime.
- **In plain words**: This paper addresses how the web of relationships between several signals recorded over time (such as brain-wave channels) changes depending on a person's characteristics, like age or clinical status. The authors propose a statistical method that handles many subjects at once, borrowing information from subjects with similar covariate values and from neighboring frequencies. They report theoretical convergence rates, simulation studies comparing favorably with existing alternatives, and an application to resting-state EEG from patients with first-episode psychosis.
- **Why it matters**: Many studies record several time series per person and want to know how connectivity depends on individual traits, so a method that pools information across subjects could be useful in neuroscience and public health. The text does not establish how well it performs on real datasets beyond the single EEG application it describes.
- **Background needed**: - Multivariate time series: several signals recorded over time for one subject (e.g., EEG channels).
- Graphical model: a network where nodes are signals and edges mark direct, conditional dependence between two signals after accounting for the others.
- Spectral (frequency-domain) view: describes how the signals' relationships differ across oscillation frequencies, such as brain-wave bands.
- Spectral precision matrix: the frequency-specific analogue of the inverse covariance matrix, whose zero patterns encode the network.
- Covariate-dependent: the network is allowed to change smoothly with a person-level variable.
- Double-asymptotic regime: theory where both the number of subjects and the series length grow.
- Smoothing: estimates are averaged over nearby frequencies and nearby covariate values to reduce noise. · level: research-level

<details><summary>Original abstract</summary>

Understanding how conditional dependence structures in multivariate time series vary with covariates is essential in many scientific fields, including neuroscience, public health, and economics. Existing frequency-domain approaches based on the spectral precision (inverse spectral) matrix are effective for graphical modeling but are typically limited to a {\it single multivariate time series} and cannot accommodate subject-level heterogeneity. We introduce a frequency-domain conditional graphical model for {\it replicated multivariate time series} that allows estimation of covariate-dependent conditional networks. The proposed method facilitates not only the estimation of covariate-dependent spectral precision matrices but also inference on summary measures such as frequency-band-specific connectivity. Model estimates are obtained by jointly smoothing spectral matrices across both frequencies and covariates, efficiently borrowing information across neighboring subjects. We establish convergence rates under a double-asymptotic regime, demonstrating the efficiency gains from joint estimation across subjects. Simulation studies confirm the accuracy and efficiency of the proposed method compared with existing alternatives. An application to resting-state EEG data from patients with first-episode psychosis reveals clinically meaningful associations between brain connectivity and cognitive performance.

</details>

### [Discrete HAR models for persistent count time series](https://arxiv.org/abs/2612.17081)
*Keerthi Venkatesh, Luiza Piancastelli, Wagner Barreto-Souza* · `stat.ME` · arXiv:2612.17081v1 · relevance 0.16

- **In one sentence**: The paper proposes discrete HAR (dHAR) observation-driven models for count time series, with conditional means built from daily, weekly and monthly lag averages, and establishes stationarity and ergodicity, conditional maximum likelihood estimation, Monte Carlo checks, and applications to NYC COVID-19 deaths and Boeing trading counts.
- **In plain words**: Many things we measure come as whole-number counts, such as daily deaths or the number of trades in a stock per minute. This paper offers a model for such counts that lets today's value depend on recent days, the past week and the past month, so long-lasting patterns are captured. The authors test the model on simulated data and on two real datasets, daily New York City COVID-19 deaths and Boeing trading counts.
- **Why it matters**: Count data with long memory show up in health, finance and other fields, and a simple model that captures persistence at several time scales may be useful to people in those areas. The text does not compare the model against competing count models, so its advantage over existing approaches is not shown here.
- **Background needed**: - Count time series: a sequence of whole-number observations recorded over time (e.g., deaths per day).
- Autoregressive model: a model that predicts the present from past values of the same series.
- HAR (Heterogeneous AutoRegressive) model: a model by Corsi (2009) that averages past values over short, medium and long windows to capture persistence; originally designed for continuous financial volatility.
- Conditional mean: the expected value of today's count given the past.
- Stationarity and ergodicity: technical conditions meaning the series' statistical behaviour is stable over time, so long-run averages are meaningful.
- Conditional maximum likelihood: a standard way to estimate model parameters by finding the values that make the observed data most probable.
- Monte Carlo simulation: testing a method on artificially generated data with known settings. · level: research-level

<details><summary>Original abstract</summary>

This paper introduces discrete Heterogeneous AutoRegressive (dHAR) models designed to capture persistent dependencies in count time series inspired by the continuous HAR models by Corsi (2009). The proposed observation-driven framework assumes a discrete conditional distribution given the past observations and incorporates short-term (daily), medium-term (weekly) and long-term (monthly) dependencies into the conditional mean using lag averages of past observations and conditional means. Stationarity and ergodicity of the dHAR models are established. Model parameters are estimated via conditional maximum likelihood, with finite-sample properties evaluated through Monte Carlo simulations alongside a comparison of Hessian-based and parametric bootstrap standard errors. Empirical applications to daily New York City COVID-19 mortality counts (public health) and Boeing trading intensity counts (finance) demonstrate that the dHAR model effectively captures multi-horizon temporal persistence across distinct fields.

</details>

## AI industry news

### [Phonon TTS now speaks 15 languages](https://huggingface.co/blog/phonon-15-languages)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.15

- **In one sentence**: A news item titled "Phonon TTS now speaks 15 languages," about a text-to-speech system's expansion to 15 languages, but the body text is missing so its details cannot be verified.
- **In plain words**: The item says a text-to-speech tool, called Phonon TTS, can now produce spoken audio in 15 languages. The article body is empty, so there is no information about how it was built, how well it performs, or who made it.
- **Why it matters**: Expanding a voice tool to more languages can matter for accessibility and for people who read or hear content in languages with fewer resources. The text is too thin to say whether this is a significant step or a minor update, so treat the claim as unconfirmed.
- **Background needed**: - Text-to-speech (TTS): software that turns written text into spoken audio.
- Languages: each one needs its own sound patterns, pronunciation rules, and training data, so supporting more of them is real work.
- The title alone is the only confirmed content; no methods, results, or company claims are available in the source. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [The Open Data Behind Nemotron Models](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.12

- **In one sentence**: A news item titled "The Open Data Behind Nemotron Models" that, as provided, has no body text, so its specific content about the datasets used for NVIDIA's Nemotron models cannot be confirmed.
- **In plain words**: This item appears to be about the public data used to train a family of AI language models called Nemotron. The text supplied with it is empty, so I cannot tell what data was released, how it was used, or what was found. Treat this as a headline only until the full article is available.
- **Why it matters**: Openly shared training data for AI models matters to researchers who want to check or reproduce results, and to companies deciding what they can legally and safely build on. Beyond the title, I cannot say what it connects to, so the weight of this item is unclear.
- **Background needed**: - Nemotron: a series of AI language models; the title suggests they were released with open data, but the text does not say which.
- Training data: the large collections of text or other material an AI model learns from. Its source and licensing often affect how transparent and reusable a model is.
- Open data: data that is published so others can inspect, reuse or check it, usually under stated license terms.
- Limitation: this brief is based only on the title, so no claims about specific datasets, results or numbers are made. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [AI agent Instinct rolls out its own app ahead of WhatsApp removal](https://techcrunch.com/2026/12/10/ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.12

- **In one sentence**: A short news item reporting that the AI agent Instinct is launching its own standalone app after being removed from WhatsApp, with the startup Twin also said to be pushed off the platform.
- **In plain words**: The article is about AI "agents" (programs that carry out tasks for a user, such as answering messages or booking things) that had been running inside WhatsApp, the messaging app. According to the text, Instinct is being removed from WhatsApp and is responding by offering its own app. The article says other startups, naming Twin, face the same removal. The text does not explain why the removals are happening.
- **Why it matters**: It points to a possible tension between independent AI services and the large messaging platforms that host them, which could affect how people reach AI assistants in everyday apps. The text is very brief, so the wider significance is unclear from this piece alone.
- **Background needed**: - An AI agent is software that acts on a user's behalf, not just a chatbot that answers questions.
- WhatsApp is a messaging app owned by Meta, and it has rules about which automated services may operate on it.
- Startups often build AI tools that rely on a platform's messaging channel to reach users.
- Being removed from a platform can force a company to build its own app to keep users.
- The article gives no reasons or policy details, so the cause of the removals is not known from this text. · level: introductory

<details><summary>Original abstract</summary>

Instinct isn't the only AI agent being pushed off WhatsApp; startups such as Twin are, too.

</details>

### [Accelerating Color’s beta development with open models](https://huggingface.co/blog/color-speech)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.09

- **In one sentence**: A news item titled "Accelerating Color's beta development with open models" that, as provided, has no body text, so its specific content cannot be confirmed.
- **In plain words**: The item's title suggests a company called Color used open AI models to speed up the testing stage of a beta (an early, pre-release version) of its product. The text itself is missing, so I cannot say which models were used, how much faster development became, or what the product does.
- **Why it matters**: Open models, which anyone can download and adapt, are a growing alternative to closed commercial AI, so a report on one team's switch could be of interest. However, with no body text, I cannot judge how significant the work is.
- **Background needed**: - "Beta" means an early version of software released for testing before the full launch.
- "Open models" are AI models whose trained files are publicly available, so developers can run and modify them, unlike closed services accessed only through a company's interface.
- Companies often publish such pieces to show how they use AI tools internally or to promote a product.
- Without the full article, treat the title as the only reliable information. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [Instinct brings its AI agent to Google Messages with RCS support](https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: Instinct's AI agent is now reachable through Google Messages via RCS, through a Google partnership, without requiring a separate app download.
- **In plain words**: A company called Instinct has made its AI assistant available inside Google Messages, the default texting app on many Android phones. Users can talk to the assistant through RCS, the newer version of text messaging, so they don't need to install anything new. The article is short and mainly describes this partnership and access route.
- **Why it matters**: It shows one way AI assistants may reach people: inside messaging apps they already use, rather than through separate downloads. The text gives no details on usage, performance, or how many people will use it, so its wider importance is unclear.
- **Background needed**: - AI agent: a software assistant that can carry out tasks for a user, not just answer questions.
- RCS (Rich Communication Services): an upgraded form of SMS texting that supports features like read receipts and richer media; it is the standard successor to standard text messages on Android.
- Google Messages: Google's messaging app, preinstalled on many Android phones.
- Partnership: a business agreement under which the two companies work together; the article does not describe its terms.
- The article is a brief announcement with little technical detail. · level: introductory

<details><summary>Original abstract</summary>

The AI assistant is expanding its reach through a Google partnership that lets users interact with it via RCS, with no new app to download.

</details>

## Model architectures and training

### [LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine](https://arxiv.org/abs/2612.15928)
*Guanxiong Luo, Qianjun Zheng, Tianchi Yu et al.* · `cs.LG` · arXiv:2612.15928v1 · relevance 0.28

- **In one sentence**: LoopBit converts a dense language model checkpoint into a low-bit (mostly ternary) looped model via distillation, adds small 16-bit per-pass corrections, and then applies reinforcement learning to train only the loop, reporting gains on reasoning benchmarks for Qwen3.5-4B.
- **In plain words**: Large language models are often shrunk by storing each weight with very few bits, which makes them small but tends to hurt multi-step reasoning. This paper tries to win some of that reasoning back by reusing the same compressed core several times in a loop, with a small full-precision correction added at each pass. On Qwen3.5-4B, the authors report that their 1.42 GB model beats a 1.30 GB unlooped ternary model trained on the same data, and that a further reinforcement-learning step on the loop improves several benchmark averages.
- **Why it matters**: It addresses a real trade-off: extra computation through looping can be added without adding storage bits, which matters for running models on small devices. The results are reported only for one model family and size in this text, so how far they generalize is unclear.
- **Background needed**: - Weights: the numbers a neural network stores; "bits per weight" measures how coarsely each is stored.
- bf16 vs. ternary: bf16 uses 16 bits per weight; ternary uses only about three values (roughly 1.6 bits), giving a much smaller file.
- Quantization error: the rounding loss when weights are squeezed into fewer bits.
- Distillation: training a small or compressed model to imitate a larger original model's outputs.
- Looped model: a network that applies the same block of layers repeatedly, trading extra computation for no extra parameters.
- Low-rank correction: a small add-on matrix with few parameters that adjusts the main computation.
- Reinforcement learning (RL): training by trial and reward on the model's own generated answers, here applied only to the loop parameters.
- Benchmarks used here: AIME (competition math problems), plus "core," agentic, and reasoning suites; scores are averages reported by the authors. · level: research-level
- Matched keywords: pretraining, distillation, quantization

<details><summary>Original abstract</summary>

Below two bits per weight, distilled language models keep most of their knowledge but lose long-chain reasoning: a $1.30$ GB ternary Qwen3.5-4B retains $86\%$ of the bf16 core score but only $29\%$ of its AIME score. Looping layers adds computation without adding bits, yet strong looped models are pretrained as loops from scratch. We present LoopBit, which converts a dense checkpoint into a low-bit looped model by distillation, with no looped pretraining. Every pass reuses one shared ternary core, and each refinement pass adds its own 16-bit low-rank correction, initialized from the quantization error the previous pass leaves, so the loop learns to refine rather than repeat. Because all pass-specific parameters are 16-bit, reinforcement learning can then train the loop alone, leaving the ternary core, the one-pass model and the file size unchanged; we train it on rollouts decoded with LoopCD, which extrapolates the change a loop makes to the hidden state at no extra compute. On Qwen3.5-4B, the $1.42$ GB LoopBit model ($5.9\times$ smaller than bf16) beats a $1.30$ GB unlooped ternary model trained on the same data by $1.9$ points on the thinking-mode core average and $3.8$ on AIME. Loop-only RL with LoopCD decoding then raises every benchmark average (core $+2.1$, AIME 2025/26 $+6.5$, agentic & reasoning $+7.0$, non-thinking core $+3.1$) with no significant loss on any benchmark, and widens the looped model's lead over its own single pass, which RL leaves unchanged, from $3.4$ to $4.8$ core and from $7.1$ to $11.5$ AIME points.

</details>

### [Darija Transformer: A From-Scratch Transformer Encoder for Algerian Dialect Sentiment Classification](https://arxiv.org/abs/2612.15576)
*Lotfi Djebbar* · `cs.CL` · arXiv:2612.15576v1 · relevance 0.27

- **In one sentence**: A from-scratch Transformer encoder for binary sentiment classification of Algerian Darija social-media comments, benchmarked against a character n-gram TF-IDF SVM and a fine-tuned DziriBERT on an identical split, with a manual audit of test errors that attributes many apparent errors to corpus labels.
- **In plain words**: This paper looks at teaching a computer to tell whether comments written in Algerian Arabic dialect are positive or negative. The authors built a small neural network from scratch, without any prior training on large text collections, and compared it with a simpler word-counting method and with a model that had been pretrained on this dialect. The from-scratch model scored clearly below the pretrained model and below the simpler method, and the authors also found that many of the mistakes were actually wrong labels in the dataset.
- **Why it matters**: Algerian Darija is a low-resource language, so the paper's main practical point is that a simple sparse-features baseline can beat a from-scratch Transformer on about 9,000 examples, and that pretraining is what helps. The finding that roughly a quarter of apparent errors are label mistakes suggests that benchmark scores for such languages may be understated by noisy data; this is a result on one corpus, so its wider reach is uncertain.
- **Background needed**: - Sentiment classification: sorting text into positive or negative categories.
- Transformer encoder: a neural network design that uses "self-attention" to relate words in a text to each other; "from scratch" means its weights are learned only from this task's data, with no pretraining.
- Pretraining and fine-tuning: a model first learns general language patterns from large text collections (DziriBERT here, adapted to Algerian Arabic), then is adjusted to the specific task.
- TF-IDF with a linear SVM: a classic method that counts weighted word or character fragments and draws a dividing line between classes.
- Low-resource language: a language with little digital text and no standard spelling; Darija mixes Arabic script, French, and "arabizi" (Arabic written in Latin letters with digits).
- Macro-F1 and test accuracy: scores of overall correctness; macro-F1 averages performance across classes.
- Label noise: errors in the human-assigned category labels of the dataset. · level: intermediate
- Matched keywords: transformer, attention, pretraining

<details><summary>Original abstract</summary>

Algerian Darija is a low-resource language for NLP: it has no standardized orthography and is written with a constant mix of Arabic script, French, and arabizi (Latin-script Arabic with digits standing in for letters), often within a single message. We implement a Transformer encoder entirely from scratch in PyTorch and train it, without any pretraining, for binary sentiment classification of Algerian social-media comments, then place it between two controlled reference points evaluated on the identical split: a TF-IDF linear SVM and a fine-tuned DziriBERT. Before training, we audit candidate corpora quantitatively and reject two commonly used "Algerian dialect" datasets, one of which contains no Latin-script text at all. On the retained corpus (11,658 comments), the 4.65M-parameter from-scratch model reaches 79.4% test accuracy (macro-F1 0.794). This is well above the neural baselines published with the corpus, but below a character n-gram TF-IDF SVM trained on the same split (84.5%) and below DziriBERT (87.4%, 124M parameters); all pairwise differences are statistically significant. With roughly 9,000 labelled examples, self-attention trained from scratch therefore does not match sparse lexical features, and pretraining is what moves beyond them. Finally, a manual re-annotation of a stratified sample of test errors indicates that about a quarter of all apparent errors, and a majority of the errors shared by both neural models, are corpus labelling mistakes rather than model mistakes.

</details>

## Machine learning theory

### [Affine invariant convergence of Fisher--Rao gradient flows and their discretizations for Gaussian variational inference](https://arxiv.org/abs/2612.16109)
*Zheyuan Lai, Yifan Chen* · `math.ST` · arXiv:2612.16109v1 · relevance 0.32

- **In one sentence**: Proves global convergence and affine invariance of the Fisher–Rao (natural-gradient) flow for Gaussian variational inference, derives two affine-invariant discretizations with convergence guarantees, and gives near-optimum rates that depend logarithmically on the condition number in fixed dimension.
- **In plain words**: The paper studies a way of approximating a complicated probability distribution with a simple bell-shaped (Gaussian) one by smoothly adjusting the simple one's center and spread. The authors show that this adjustment process reaches the right answer no matter how the problem is stretched or shifted by an invertible rescaling, unlike a competing standard method. They also build practical step-by-step versions of the process and report how fast they converge.
- **Why it matters**: Variational inference is a standard tool in Bayesian statistics and machine learning, so a clean guarantee that does not depend on how the coordinates are chosen is useful for understanding when these methods behave well. The text reports experiments on synthetic targets and Bayesian logistic regression, but the strength of the practical claims beyond those experiments is not something this brief can judge.
- **Background needed**: - Variational inference: approximating a hard-to-compute probability distribution (the target) with a simpler family, here Gaussians, by minimizing a divergence.
- Gradient flow: a continuous-time version of gradient descent that moves parameters downhill on a loss; discretizations are the step-by-step algorithms.
- Fisher–Rao / natural gradient: a descent direction that measures distance using the information geometry of the probability family, rather than plain Euclidean distance on parameters.
- Wasserstein gradient flow: an alternative geometry from optimal transport, which the paper contrasts with.
- Affine invariance: results are unchanged when the problem is linearly rescaled or shifted.
- Strong log-concavity and condition number: the target has a well-behaved single peak; the condition number measures how stretched that peak is, and convergence rates typically worsen with it.
- Logarithmic vs. linear dependence: a log dependence means the cost grows very slowly as the problem becomes more stretched. · level: research-level
- Matched keywords: optimal transport, convergence rate

<details><summary>Original abstract</summary>

Gradient flows provide a common geometric approach to sampling and variational inference. We study the Fisher--Rao gradient flow, also known as the natural-gradient flow, for Gaussian variational inference. In addition to the often-quoted invariance under reparameterization of the variational family, the flow is \emph{affine invariant}: applying an invertible affine map to the target and the initial Gaussian transforms the whole trajectory accordingly, unlike standard Wasserstein gradient flows in optimal transport geometry. For smooth, strongly log-concave targets, we first prove global convergence of the flow at a rate that depends only on the condition number in the best linear coordinates. We derive two natural affine-invariant discretizations using Riemannian gradient descent and Bregman proximal methods. Both have global convergence guarantees with exact or sampled Gaussian expectations, and variance reduction improves the sampling bounds. Near the optimum, the convergence rate of the flow exhibits \textit{logarithmic} rather than linear dependence on the condition number in fixed dimension, and we also provide sharp rates when the dimension and condition number grow together in different scaling regimes. Experiments on synthetic targets and Bayesian logistic regression illustrate the theory and show practical advantages of the Fisher--Rao methods.

</details>

### [Understanding Neural Network Reparameterization in Geophysical Inversion from an Optimization Perspective](https://arxiv.org/abs/2612.16121)
*Anran Xu, Lindsey J. Heagy, Kamran Karimi et al.* · `cs.LG` · arXiv:2612.16121v1 · relevance 0.30

- **In one sentence**: This paper studies how the learning rate and optimizer dynamics, rather than only the network architecture, shape the implicit regularization of neural-network reparameterization used in geophysical inversion, tested on synthetic muon tomography, DC resistivity, and seismic tomography examples.
- **In plain words**: Scientists use neural networks to recover pictures of underground structure from indirect measurements, such as sensor readings from the ground or cosmic-ray particles. This paper asks how the training process itself, not just the network's design, affects the final picture. The authors report that a larger learning rate (how big each adjustment step is) tends to give sharper edges and more compact shapes, and they link this to how the optimizer settles into a flatter region of the loss landscape.
- **Why it matters**: Neural-network methods are increasingly tried in geophysics, and choices like learning rate are often set by trial and error, so a clearer account of why they affect results could guide practice. The evidence shown is on synthetic test cases, so how far the findings carry to real field data is not established by the text.
- **Background needed**: - Geophysical inversion: estimating hidden subsurface properties (density, resistivity, seismic speed) from surface measurements.
- Reparameterization: instead of solving for the model directly, a neural network is fitted to produce the model, so the network's structure acts as a built-in constraint.
- Implicit regularization: a constraint on the solution that comes from the method's structure or training process, not from an explicit penalty term.
- Learning rate: the step size an optimizer takes when adjusting parameters during training.
- Loss landscape and sharpness: the error surface being minimized; sharpness measures how curved it is near the solution. Flatter minima are often considered more stable.
- Catapult effect and two-phase learning: early rises in loss followed by convergence, seen with large learning rates in supervised learning.
- Positional encoding: transforming input coordinates so the network can represent fine detail. · level: research-level
- Matched keywords: implicit bias, convergence rate

<details><summary>Original abstract</summary>

Neural network reparameterization methods, also called test-time learning (TTL) methods or implicit neural representation methods, have recently emerged as a promising approach for geophysical inversion. These methods provide implicit regularization effects, that can complement explicit regularization. Previous studies have focused on effective neural network architectures, but how these methods learn during an inversion has received little attention. Drawing on studies of implicit regularization in supervised learning, we show that the benefits of TTL come not only from the inductive bias of the network but also from the implicit bias of the optimizer. We find that the learning rate can be tuned to control smoothness of boundaries and compactness of target in inverted geophysical models. We compare sharpness values (curvature of the loss landscape at a limit) and show the catapult effect (loss increases at beginning of learning, before decreasing and converging). We find that a larger learning rate tends to cause the optimization to land in a flatter minimum and that flatter minima are associated with sharper boundaries of the recovered target. We argue that the effect of a large learning rate is associated with two-phase learning, which is a process that allows the optimization to escape a sharp region, which is observed and explained in supervised learning methods. We also find that positional encoding introduces an inductive bias that affects the convergence rate and the features recovered. We test our hypotheses using synthetic examples in three-dimensional muon tomography surveys, two-dimensional direct current resistivity surveys, and two-dimensional seismic tomography surveys.

</details>

## Large language models

### [BAE: Machine Translation Evaluation Beyond Semantic Adequacy](https://arxiv.org/abs/2612.15964)
*Ching Wing Kwok, Yichen Lu, Yuxuan Wang et al.* · `cs.CL` · arXiv:2612.15964v1 · relevance 0.22

- **In one sentence**: BAE proposes a reference-free, rubric-grounded, interpretable method for machine translation evaluation that goes beyond semantic adequacy, backed by a new preference-graded benchmark and a family of 4B–9B evaluation models.
- **In plain words**: This paper is about grading the quality of machine translations, such as software that turns English into French. Existing automatic graders mostly check whether the meaning was kept correctly, and they often give little explanation for their scores. The authors built a graded rubric for translation quality, a training and test set made by deliberately altering high-quality translations, and a set of small evaluation models that give multidimensional scores with written reasons.
- **Why it matters**: Automatic translation graders are used to compare and improve translation systems, so more explainable scores could be useful for developers and researchers. The reported gains are measured on the authors' own benchmark and a few external tests, so how well they hold up in practice is still open.
- **Background needed**: - Machine translation: software that converts text from one language to another.
- Automatic evaluation metrics: programs that score translation quality without a human, such as COMET.
- Reference-free evaluation: scoring a translation without needing a human-written reference translation to compare against.
- Large language models (LLMs): AI text models; here they are fine-tuned to act as graders.
- Correlation (Spearman, Pearson): statistics showing how closely a grader's scores track human judgments; higher is better.
- Rubric: a structured checklist of quality criteria used for scoring.
- MQM: a standard framework in which human annotators label translation errors.
- Zero-shot generalization: performing on a new language or dataset without being trained on it. · level: research-level

<details><summary>Original abstract</summary>

Machine translation metrics and LLM-based evaluators have made substantial progress in translation evaluation. However, existing methods such as COMET primarily focus on translation correctness and offer limited interpretability. Evaluating overall translation quality beyond semantic adequacy remains challenging. We present BeyondAdeEval (BAE), a reference-free and interpretable method for evaluating translation quality from semantic adequacy to finer-grained quality beyond semantic adequacy. We design BAE-Rubric, a principled, human-aligned hierarchical rubric that formalizes translation quality, guides data construction, and enables our model to learn structured, rubric-grounded rationales. Building on this rubric, we introduce (i) BAE-Bench, a preference-graded translation benchmark constructed through controlled modification of high-quality translations, with 6,960 training samples and a human-annotated test set supporting pointwise scoring and pairwise ranking; and (ii) BAE-Series, a family of evaluation models from 4B to 9B parameters that produces human-aligned, multidimensional, and explainable translation evaluations. On BAE-Bench, our models outperform all evaluated baselines, achieving relative improvements of 28% and 24% in Spearman and Pearson correlation over the strongest learned metrics. We also achieve state-of-the-art performance on T-index (Human) and demonstrate zero-shot cross-lingual generalization on MQM24. Our code and data are available at https://github.com/SeleiXi/BAE

</details>

### [Fixed Memory, Long Context: Semantic Gravity Fields for Unmodified Language Models](https://arxiv.org/abs/2612.17084)
*Curtis Siemens* · `cs.CL` · arXiv:2612.17084v1 · relevance 0.14

- **In one sentence**: A training-free method (Semantic Gravity Fields) replaces a language model's growing key-value cache with a fixed-size field plus an on-disk "orbital memory" for exact details, reporting RULER and long-conversation results on an unmodified Gemma 4 E2B model out to 4M tokens.
- **In plain words**: Language models normally need more and more memory the longer a conversation or document gets, which limits how much they can keep track of. This paper proposes a way to keep the model's working memory at a fixed small size, saving the exact details to disk and pulling them back in when needed. The authors report that on one small model, the memory stayed around 19 MB from 4,000 to 4 million tokens, and accuracy on a long-context test held up better than a simple sliding-window baseline.
- **Why it matters**: If the reported results hold, a fixed-memory way to handle very long context without retraining could matter for long conversations and document work. The text is only the authors' own evaluation, though, and the comparisons rest on their chosen benchmarks and setup, so independent replication would be needed before drawing firm conclusions.
- **Background needed**: - Key-value (KV) cache: the stored per-token memory a transformer keeps so it does not reread earlier text; it grows with length.
- Context window: how much text a model can attend to at once; models are trained up to a certain length (here 128K tokens).
- Token: a chunk of text, roughly a word or part of a word; 1M tokens is on the order of several hundred thousand words.
- RULER: a benchmark of long-context tasks, such as finding and reasoning over facts buried in long text.
- Streaming cache: a baseline that keeps only the most recent tokens and discards the rest.
- Training-free: the method changes how the model is run, not its weights.
- Retrieval pipeline: an external system that searches stored text and feeds relevant pieces to the model. · level: research-level

<details><summary>Original abstract</summary>

A transformer's key-value (KV) cache grows with every token it reads, so long context is usually paid for with memory, with retraining, or with a retrieval pipeline outside the model. We evaluate Semantic Gravity Fields (SGF), a training-free replacement for the KV cache of an unmodified model. SGF keeps a fixed-size field that represents the whole history the model has read, not a window of recent tokens. Beside the field it writes the exact details it may need later to an orbital memory on disk, and brings them back into the model's context when a later turn needs them (orbital recall). On Gemma 4 E2B, a model of about 2B effective parameters trained to 128K tokens, SGF's resident state, what it holds in RAM and GPU memory, is about 19 MB at every length from 4K to 4M tokens. On the 13 RULER tasks SGF matches or beats full KV at five of six lengths up to the trained context, finishing at 87.1 against 72.5 at 128K, and keeps going: 86.3 at 1M, 80.7 at 2M and 82.4 at 4M, where a full-KV cache would need 25.8 GB. The decline from 128K to 4M is not distinguishable from zero. A streaming cache of the same size falls to 10.6 by 128K. At 2M the curve is within a point of the strongest published result, from a 9B model retrained on about 2T tokens. These are the highest scores we found at 1M and 2M for a method that does not train the model. At 4M it is the only full RULER result we found for a method that does not train the model. Two 20,000-turn conversations (8.4M and 9.2M tokens, two model families) run with flat memory, speed and hand-checked failure rate. In a four-year, 2M-token conversation with 424 questions about facts mentioned in passing, E2B answers 71% correctly with thinking on. Most of the remaining misses come from how the model uses what orbital recall gives it, so these scores should rise with larger models.

</details>

## Computer vision

### [Latent Attention Models: Self-Supervised Representation Learning for Geometry Foundation Models](https://arxiv.org/abs/2612.15965)
*Zhengqing Wang, Samuel Li, Pujith Kachana et al.* · `cs.CV` · arXiv:2612.15965v1 · relevance 0.14

- **In one sentence**: A self-supervised method that learns geometry- and motion-focused video representations by encoding cross-frame attention maps as spatiotemporal latent tokens, with asymmetric latent spaces and appearance-free attention to keep appearance out of the representation.
- **In plain words**: This paper is about teaching a computer vision model to understand how the 3D shape and movement of a scene change over video, without needing human labels and without being confused by colors and textures. The authors build on latent action models, which learn from pairs of video frames, and instead store dense links between pixels across frames. They report that their approach beats other self-supervised methods on most geometry and motion tests and gets close to a strong supervised optical flow model (UFM) with far fewer labeled examples.
- **Why it matters**: Learning geometry and motion from unlabeled video could reduce the need for expensive labeled data in tasks like optical flow and camera pose estimation. The text reports results only under controlled evaluation settings, and the claim of a new paradigm is the authors' own framing, so its broader significance is not yet established.
- **Background needed**: - Self-supervised learning: training on data without human-written labels, using the data's own structure as the training signal.
- Optical flow: estimating how each pixel moves between two video frames.
- Camera pose estimation: working out where a camera is and how it is oriented.
- Latent action models: models that infer a hidden description of what changed between two frames.
- Attention maps: grids showing which parts of one image relate to which parts of another; they can serve as dense correspondences (matching points across frames).
- Appearance leakage: when a model's internal representation encodes color and texture rather than shape and motion.
- Benchmarks such as Sintel Final (a standard optical flow test set) and out-of-distribution data (inputs unlike the training data). · level: research-level

<details><summary>Original abstract</summary>

We propose Latent Attention Models, a novel self-supervised learning method for geometry- and motion-focused representations disentangled from appearance in videos. Going beyond latent action models (LAMs), we represent dense scene dynamics using a spatiotemporal array of latent tokens that directly encode the cross-frame attention maps computed in standard LAMs, thereby capturing dense correspondences. To prevent appearance leakage, we introduce two key techniques: asymmetric latent spaces between inverse and forward dynamics models, and appearance-free KQ attention for structure-appearance disentanglement. Under controlled evaluation settings, our approach outperforms leading self-supervised methods on nearly all geometry and motion benchmarks. On Sintel Final, we achieve competitive optical flow accuracy against state-of-the-art UFM with 444x fewer labeled training pairs, while reducing error by 29% under matched supervision. For camera pose estimation, our approach outperforms all existing state-of-the-art methods, including VGGT-Omega, on out-of-distribution hand-mounted camera videos. Our results position Latent Attention Models as a potential new paradigm for self-supervised representation learning focused on geometry and motion.

</details>

### [PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990)
*Jiaxing Yu, Dongyang Ren, Yishuo Xu et al.* · `cs.CV` · arXiv:2612.16990v1 · relevance 0.13

- **In one sentence**: PersistentMem adds a continually updated RGB-D (color plus depth) 3D memory, built through geometric alignment, to a video world model so that long generated rollouts stay spatially consistent, especially when revisiting earlier scenes.
- **In plain words**: This paper is about AI systems that imagine how a scene will look as you move through it, by generating video frame by frame. Over long sequences, these generated worlds tend to drift and stop matching earlier parts of the scene when the camera returns to them. The authors propose a memory that stores a 3D picture of the scene, updated as it goes, and a training method for using that memory in long videos.
- **Why it matters**: Keeping a generated world consistent over time is a known obstacle for video world models, which matter for simulation, robotics and interactive content. The text claims more stable consistency than existing methods over extended rollouts, but the summary gives no quantitative results, so the size of the gain is unclear from this text alone.
- **Background needed**: - Video world model: a generative model that predicts future video frames given past frames and user actions (such as camera movement).
- Spatial consistency: whether the generated scene stays the same shape and layout when the camera revisits it.
- RGB-D: images with color (RGB) plus a depth value for each pixel, giving distance to surfaces.
- Geometric alignment: lining up new views with the existing 3D memory so the pieces fit together.
- Rollout: a long chain of generated frames produced one after another, where small errors can accumulate. · level: research-level

<details><summary>Original abstract</summary>

Video world models predict future states through video generation conditioned on scene history and interactive controls.Maintaining spatial consistency remains challenging over long-horizons, particularly when revisiting previously established scenes. Recent advances in memory mechanisms have improved generation consistency, yet their effectiveness degrades as generation extends. We present PersistentMem, a continual 3D memory mechanism for long-horizon video world models. Our method maintains a persistent RGB-D memory through geometric alignment and constructs 3D geometry for subsequent video generation. We further introduce a training strategy to effectively integrate this memory into long-term video generation. Extensive experiments demonstrate that PersistentMem maintains more stable spatial consistency than existing methods over extended rollouts.

</details>

## Reinforcement learning

### [Context-Aware Intrinsic Reward for LLM Exploration](https://arxiv.org/abs/2612.16560)
*Ruiqi Shi, Sinno Jialin Pan* · `cs.AI` · arXiv:2612.16560v1 · relevance 0.17

- **In one sentence**: CaIR adds an intrinsic reward, computed from how large each cluster of similar rollouts is (clusters formed by an auxiliary LLM), to counteract premature convergence and encourage diverse solutions in LLM reinforcement learning.
- **In plain words**: Training language models with reward-based learning often makes them settle on a small set of similar answers too early. This paper proposes a way to nudge the model toward trying different kinds of answers: a second language model groups the model's attempts into families of similar patterns, and attempts that fall into rarely seen groups earn a bonus. The authors report experiments in math, coding, and professional question answering, with a headline result of a 15.0% improvement in Pass@16 on Codeforces.
- **Why it matters**: Getting models to explore more widely rather than collapsing onto one style of answer is a recognized limit on further gains from this kind of training. The text does not give enough detail to judge how large or general the improvement is, so its significance should be checked against the full paper's baselines and variance.
- **Background needed**: - Reinforcement learning (RL): a model improves by receiving rewards for good outputs and adjusting its behavior.
- Premature convergence: the model locks onto a narrow set of answers before exploring alternatives.
- Intrinsic reward: an extra, self-generated bonus that rewards novelty or exploration, in addition to the task reward.
- Rollouts: complete sampled attempts (answers or solutions) the model produces during training.
- Pass@k: the chance that at least one of k sampled attempts solves a problem; higher k rewards diversity.
- Clustering: automatically grouping similar items; here, grouping attempts by pattern. · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Reinforcement Learning (RL) has significantly advanced the capabilities of Large Language Models (LLMs) across a variety of complex tasks. However, RL training for LLMs often suffers from premature convergence to a narrow set of patterns or solutions, which limits the effective exploration of the vast generation space, and restricts further performance gains. In this paper, we propose Context-aware Intrinsic Reward (CaIR), a method designed to motivate LLMs to discover diverse patterns and solutions. CaIR uses an auxiliary LLM to adaptively cluster training rollouts into distinct pattern groups, with respect to the context or task. Intrinsic rewards are then assigned based on group sizes, thereby encouraging the discovery of novel and diverse behaviors. We conduct experiments across different domains including mathematics, coding, and professional QA. Results show that CaIR effectively alleviates the convergence problem. Notably, CaIR improves Pass@16 on Codeforces by 15.0%.

</details>

### [Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards](https://arxiv.org/abs/2612.16076)
*Yeyao Tao, Liaoyaqi Wang, Elias Stengel-Eskin et al.* · `cs.CV` · arXiv:2612.16076v1 · relevance 0.17

- **In one sentence**: Video-CER trains video question-answering models with reinforcement learning, using only question-answer labels, to cite the time segments that support their answers, rewarding segments that are sufficient and necessary for the answer as scored by a frozen evidence scorer.
- **In plain words**: Video AI models can often answer a question about a video correctly without showing which part of the video the answer comes from, so the answer is hard to check. This paper proposes a training method that teaches a model to point to the relevant moments in a video using only the question and correct answer, without the costly hand-labeled timestamps usually needed. The authors report that this improves the model's ability to locate evidence on two benchmarks, with grounded answer accuracy up 7.6 points on NExT-GQA and 7.2 points on ReXTime compared with the base model.
- **Why it matters**: Being able to see where an AI's answer comes from makes its output easier to verify, which matters for trust in video analysis. Learning this without manual timestamp labels could make the approach easier to scale, though the text does not show how well it would transfer beyond the benchmarks tested.
- **Background needed**: - Video question answering (VideoQA): a model answers a question about a video.
- Temporal grounding: identifying the specific time span in a video that supports an answer.
- Reinforcement learning (RL): a model is trained by receiving rewards for good outputs rather than from labeled examples.
- GRPO (Group Relative Policy Optimization): an RL method that compares several sampled answers to the group's average to decide which to reinforce.
- Sufficiency vs. necessity: sufficiency asks whether a segment alone supports the answer; necessity asks whether removing it weakens support.
- Counterfactual: reasoning about what would happen if some evidence were absent.
- Frozen scorer: a separate evaluator whose parameters are not updated during training. · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Video question answering models often answer correctly without revealing where in the video the answer is supported, making predictions hard to verify. Temporal grounding tries to address this, but training it typically relies on temporal annotations that are expensive, noisy, and hard to scale. We propose Video-CER (Video understanding with Counterfactual Evidence Rewards), a reinforcement learning framework that learns grounding from question-answer labels alone. During Group Relative Policy Optimization (GRPO) training, the policy cites temporal segments alongside its answer, and a frozen evidence scorer evaluates them with two counterfactual rewards. The sufficiency reward favors segments that alone support the answer, and the necessity reward favors segments whose removal weakens support for the answer. Across grounded VideoQA, temporal grounding, and general VideoQA benchmarks, Video-CER improves localization without any temporal supervision: over the base model, grounded answer accuracy improves by 7.6 points on NExT-GQA and 7.2 points on ReXTime.

</details>

## AI safety and alignment

### [Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models](https://arxiv.org/abs/2612.16507)
*Tao Han, Haiyan Yin, Jie-Jing Shao* · `cs.CR` · arXiv:2612.16507v1 · relevance 0.33

- **In one sentence**: The paper shows that adversarial image perturbations crafted on a public "sibling" model adapted from the same pretrained checkpoint transfer well to private decision models, and that fusing a bank of public models improves this transfer, with adversarial training helping mainly within the training domain.
- **In plain words**: Companies often build decision-making AI, such as tools for financial risk, by quickly adapting a few shared public base models. This paper argues that this shared lineage makes such private models easier to attack: small tweaks to images, crafted on a public relative of the target, can flip many of the target's correct decisions. The authors also report that combining several public models improves the attack, and that adversarial training helps mostly on the domain it was trained for.
- **Why it matters**: The text reports that a sibling-based attack flipped 55.9% of initially correct decisions on six held-out targets, versus 15.4% for the shared ancestor, and that fusion raised attack success on several benchmarks; it also tests two commercial APIs. These are the paper's own reported figures and have not been independently verified here. The practical point, that attackers may not need access to the private model, bears on how safety teams think about model supply chains, though the scope of the findings beyond these benchmarks is not established by the text.
- **Background needed**: - Adversarial attack: a small, often imperceptible change to an input (here an image) that causes a model to give a wrong output.
- Transfer attack: an attack crafted on one model (a stand-in) that also works on a different model, without access to the target's internals.
- White-box attack: an attack using full access to the target model's internals, used here as a strong baseline.
- Pretrained backbone / checkpoint: a general model trained once and then adapted ("fine-tuned") for specific tasks; sibling models share this origin.
- ASR (attack success rate): the share of attacks that change the model's decision.
- Adversarial training: retraining a model on attacked examples to make it more robust.
- Multimodal benchmarks named in the text: Hateful Memes, FinMME, KIE (key information extraction), and DecisionRobust. · level: research-level
- Matched keywords: alignment, AI safety, red teaming

<details><summary>Original abstract</summary>

Typed decision models are cheap to build: developers quickly adapt a few public backbone checkpoints and deploy them for sensitive decisions such as financial risk assessment. We show that this also makes them easy to attack. The sibling attack crafts adversarial image perturbations on a public sibling adapted from the same checkpoint as a private target. Across six held-out targets, sibling-crafted perturbations flip 55.9\% of initially correct decisions, compared with 15.4\% for the shared ancestor and 62.5\% for white-box attacks on the same targets. Layer-depth and gradient analyses reveal that this sibling advantage crystallizes at the final decision readout and siblings retain shared spatial sensitivities and aligned perturbation directions. We then propose alignment-based fusion rules on a bank of public models to improve transfer across scales. Across six held-out targets and three seeds, fusion raises the mean ASR over a single D3-9B source from 12.9\% to 27.3\% on Hateful Memes, 20.1\% to 48.7\% on FinMME, 13.6\% to 39.6\% on KIE, and 21.0\% to 52.1\% on DecisionRobust. We also evaluate the model-bank attack on two commercial APIs, including Jev. Adversarial training mitigates model-bank attacks within the training domain, whereas its effects on other domains are smaller and less consistent, underscoring the need for lineage-aware defenses for private decision models. Keywords: AI Safety, Jev, System One Models, Adversarial Attacks, Red Teaming

</details>

### [Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts](https://arxiv.org/abs/2612.17306)
*Augusto Camargo* · `cs.AI` · arXiv:2612.17306v1 · relevance 0.29

- **In one sentence**: A conceptual perspective that reframes AI alignment through seven analogies (tobacco, urban planning, oncology, philosophy of technology) and proposes a Dual Alignment Framework that pairs checks on system behavior with checks on who sets and revises AI objectives.
- **In plain words**: This paper argues that making AI systems do what they are meant to do is not enough; we also need to ask whose goals count and who is accountable for them. It uses comparisons with the tobacco industry, city planning, cancer medicine and philosophy of technology, plus discussion of published talks by Shannon Vallor and Demis Hassabis, to lay out its ideas. The authors offer a set of conceptual tools rather than tested results, and they say their analogies do not prove that the industries are alike or that the proposed fixes would work.
- **Why it matters**: It addresses the governance side of AI safety, which technical testing alone does not settle, and it asks who can authorize, contest and revise AI goals. Its value is as a way of organizing that question; the text itself says it is not an empirically validated solution.
- **Background needed**: - AI alignment: getting an AI system to pursue the objectives its designers or users intend.
- Normative vs. technical alignment: normative asks which values should guide a system; technical asks whether the system reliably follows its objectives.
- Tobacco precedent: an industry that claimed good intentions while outside, independent evidence of safety was lacking.
- Urban planning: separating whether a city's systems work safely from the contested question of what the city is for.
- Oncology (cancer medicine): assessing risk in differentiated ways and adjusting treatment as results come in.
- Epistemic dispossession: losing control over how knowledge is produced and judged, a term the paper draws from Vallor's talk abstract.
- Analytical framework: a structured lens for asking questions, not a method that has been tested on data. · level: intermediate
- Matched keywords: alignment, AI safety

<details><summary>Original abstract</summary>

AI alignment involves both making systems follow intended objectives and deciding whose intentions and values should guide them. Technical control and independent safety evaluation do not, by themselves, establish the legitimacy of those choices or the accountability of the institutions making them. This perspective examines alignment through seven representational shifts drawing on sociology, industrial history, urban planning, oncology, and philosophy of technology. The tobacco precedent distinguishes declared benevolence from independently supported assurance; urban planning separates operational safety from contested social purposes; oncology motivates differentiated risk assessment and adaptive intervention. A dialogue with Shannon Vallor's AI mirror raises questions about human agency and, drawing on her published talk abstract, epistemic dispossession. Demis Hassabis's call for research outside technology companies connects technical safeguards with independent scrutiny. Each shift makes its assumptions, questions, and limits explicit. Building on work on normative and technical alignment, the article develops a definition-matching distinction, five conceptual propositions, and a Dual Alignment Framework. The framework examines system behavior alongside institutional accountability: who can authorize, contest, and revise objectives, and what evidence supports confidence in the resulting behavior? Reliable behavior and legitimate objective-setting require distinct but interacting forms of scrutiny. The contribution is an analytical instrument for AI safety and governance, not an empirically validated solution. Its analogies establish neither equivalence between industries nor the effectiveness of proposed interventions.

</details>

## Interpretability

### [Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design](https://arxiv.org/abs/2612.16837)
*Niki van Stein* · `cs.AI` · arXiv:2612.16837v1 · relevance 0.29

- **In one sentence**: The paper applies mechanistic interpretability (reading and editing a language model's internal activations) to the LLM used as a mutation operator in LLM-driven automated design of metaheuristics, probing what it encodes, what it attends to in the prompt, and whether activation steering can bias it toward exploration or exploitation.
- **In plain words**: Researchers now use language models to write optimization algorithms automatically, but the model acts as a sealed box whose inner workings are unclear. This paper looks inside that box: it reads the model's internal signals while it writes code, and nudges those signals to change the style of algorithm it produces. They report that the signals can predict whether a generated algorithm will crash, and that the model relies mostly on the parent code and the error message in its prompt rather than on the parent's score.
- **Why it matters**: It offers a way to understand and control an LLM component inside an automated search loop, which matters for anyone relying on such systems. The text reports results on one benchmark (MA-BBOB) and the wider significance beyond this setting is not established by the text.
- **Background needed**: - Metaheuristics: general-purpose search procedures (like evolutionary or local search methods) for hard optimization problems.
- Automated algorithm design: using software, here an LLM, to write or evolve such algorithms instead of humans.
- Variation operator: the step that creates new candidates from existing ones, analogous to mutation or crossover in evolution.
- Mechanistic interpretability: studying a neural network's internal activations to see what information it uses.
- Activation steering: adding a learned direction to internal activations to push the model's output in a chosen direction.
- Exploration vs. exploitation: trying broadly new options versus refining known good ones.
- AUROC: a 0 to 1 score for how well a signal separates two classes; 0.85 indicates fairly good separation.
- AOCC: an area-under-curve performance measure for optimizers; the reported drop of -0.19 is on this scale. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what it listens to and how to control it. We can read from the model's state of the code it writes, if a generated algorithm will crash or not (AUROC 0.85) and this transfers to an unseen problem. We also show that the models do not act on the score of a single parent, they mostly follow the parent code and the error trace in the prompt. Finally, we propose to steer the language model mechanistically to generate either more exploration or exploitation focused algorithms. Steering towards exploitation narrows the design space and lowers performance on MA-BBOB (-0.19 AOCC), while exploring after an unsteered start improves it. Which steering strength and direction help depends on the problem. Steering gives us a continuous parameter to control next to the prompt and the temperature.

</details>

### [Can we intervene in a Deep Learning Weather Prediction Model? --- Opportunities and Perspectives](https://arxiv.org/abs/2612.16160)
*Philine L. Bommer, Marlene Kretschmer, Anna Hedstr\"om et al.* · `cs.LG` · arXiv:2612.16160v1 · relevance 0.25

- **In one sentence**: The paper applies linear probing and four mechanistic interventions (vanilla, multi-layer and MERA steering, and probe-initialized LoRA) to the deep learning weather model Aurora, testing them on ENSO phase responses and tropical cyclone wind-speed bias correction.
- **In plain words**: Deep learning weather models make forecasts well but are hard to inspect, so it is unclear whether they have learned real physical processes. This paper borrows tools from language-model research: it looks for internal signals that represent climate states, then nudges those signals to see how the forecast changes. The authors report that nudging the model's El Niño/La Niña signal shifted predicted phases and produced expected far-field weather patterns, and that a targeted adjustment reduced tropical cyclone wind-speed errors by 24% overall.
- **Why it matters**: It suggests a route to checking whether AI weather models follow physical dynamics and to correcting their forecasts without retraining, which matters for trust in these systems. The text does not show how broadly the methods generalize beyond the one model and the cases studied, so the wider significance is still open.
- **Background needed**: - Numerical weather prediction: forecasts from physics equations run on supercomputers.
- Deep learning weather prediction (DLWP): neural networks trained on past data to forecast weather; Aurora is one such model.
- Interpretability: methods for understanding what a model has internally learned.
- Linear probe: a simple readout that tests whether a concept (e.g., ENSO phase) can be decoded from the model's internal activations.
- Steering or intervention: adding a direction to internal activations to change the model's output.
- LoRA: a lightweight way to adjust a trained model by training a small set of extra parameters.
- ENSO: El Niño–Southern Oscillation, a recurring Pacific warming/cooling cycle that affects weather worldwide.
- Tropical cyclone maximum sustained wind: the peak wind speed of a storm, a key forecast quantity. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

Deep learning weather prediction (DLWP) models achieve competitive global skill compared to numerical weather prediction, yet their opacity limits verification of underlying physical dynamics. Explainable AI techniques, such as Integrated Gradients, approximate input-output sensitivities or partial gradients without revealing internal concepts or enabling internal model adaptation. In contrast, mechanistic interpretability research on large language models uses linear probes to read out internal concepts and mechanistic interventions to steer predictions directly. In DLWP, such methods could validate whether the model learned physical dynamics and enable targeted forecast corrections without retraining or post-processing, but their application remains largely unexplored. Here, we apply linear probing to the DLWP model Aurora, followed by four mechanistic interventions: vanilla steering, multi-layer steering, and MERA steering, alongside probe-initialized low-rank adaptation (Probe-LoRA). We study two cases: (A) assessing the dynamical response to interventions in the El~Ni\~no-Southern Oscillation (ENSO) activations, and (B) correcting forecast biases in tropical cyclone (TC) maximum sustained winds. For ENSO, vanilla additive steering both intensifies and reverses predicted El~Ni\~no and La~Ni\~na phases across all studied events, eliciting canonical teleconnection patterns that validate Aurora's learned dynamics. For TC maximum sustained winds, Probe-LoRA reduces mean wind speed error by $24\%$ pooled and up to $35\%$ in individual basins. Statistical post-processing yields lower scalar wind errors, but unlike mechanistic interventions, it does not maintain physical consistency across forecast variables. To support broader use and further research, we release all methods in the open-source Mechanistic Interpretability and Steering Toolkit for Intelligent Climate (MISTIC).

</details>

## AI for mathematics

### [LeanNTBench: A Lean 4 Benchmark of Textbook and Monograph Number Theory](https://arxiv.org/abs/2612.16713)
*Dakai Guo, Ruichen Qiu, Yunfei Li et al.* · `cs.CL` · arXiv:2612.16713v1 · relevance 0.32

- **In one sentence**: LeanNTBench is a Lean 4 benchmark of 474 source-attributed number theory problems (707 public proof obligations) drawn from 12 textbooks and monographs, used to measure how four automated proof systems cover different subareas of number theory.
- **In plain words**: This paper introduces a test set of hundreds of number theory problems, taken from standard textbooks, written in the Lean proof-checking language so a computer can verify each answer. The authors ran four automated proof-writing systems on it and recorded which problems each could fully solve within two hours. Simpler divisibility and congruence problems were solved by all four systems, while most of the problems none of them solved came from harder areas like algebraic number theory and arithmetic geometry.
- **Why it matters**: It offers a finer-grained way to see where AI proof tools are strong or weak inside a single field, rather than a single overall score. The text reports results only for the evaluated configurations and supplied contexts, so it does not show how these systems would do on broader mathematics.
- **Background needed**: - Proof assistant: software (here Lean 4) that checks each step of a mathematical proof mechanically.
- Formal vs informal statement: a plain-language statement of a theorem versus its precise, machine-checkable version.
- Autoformalization: automatically translating an informal statement or proof into the formal language.
- Number theory: the study of whole numbers and their properties; divisibility and congruences are its elementary core.
- Algebraic number theory, elliptic curves, Iwasawa theory, p-adic Hodge theory: advanced subareas built on heavier algebra and geometry.
- Proof obligation: one piece of a problem that must be proved, such as a construction or a specific instance.
- Benchmark: a standard set of tasks used to compare systems. · level: research-level
- Matched keywords: Lean, autoformalization, formal proof, mathematical reasoning

<details><summary>Original abstract</summary>

Evaluating mathematical reasoning within a single subject requires problems that span different mathematical objects, prerequisites, and proof methods. We introduce \bench{}, a Lean~4 benchmark of 474 source-attributed problems with 707 public proof obligations from 12 textbooks and monographs. The collection covers elementary and analytic number theory, algebraic and local number theory, elliptic curves, Iwasawa theory, and $p$-adic Hodge theory, together with supporting commutative algebra. Every problem includes paired informal and formal statements and reference proofs, supporting statement autoformalization, informal and formal proof generation, and proof autoformalization on the same mathematical content. Our experiments evaluate formal proof generation in a fixed supplied context, with reference proofs withheld and success requiring completion of every public obligation of a problem, including constructions and instances. Four proof-generating systems achieve whole-problem coverage of 54.9--92.4\% under a two-hour per-problem solving budget. All four solve all 46 divisibility, congruence, and residue problems, whereas 33 of the 36 problems left unsolved by all four belong to algebraic number theory or arithmetic geometry. The strongest system solves every problem solved by any of the other three. These results identify differences and remaining gaps in coverage within number theory under the evaluated system configurations and supplied contexts. The accompanying materials provide source attribution, formal targets, reference proofs, and problem-level solver outcomes and checkpoint evidence.

</details>

### [Consensus-Gated Lateral Prompting for Mathematical Discovery](https://arxiv.org/abs/2612.17067)
*Matteo Fischetti* · `cs.AI` · arXiv:2612.17067v1 · relevance 0.28

- **In one sentence**: A black-box multi-agent prompting protocol (CG-Lateral) for frontier LLMs combines parallel solver waves, counterexample-only auditing, Lean 4 checks, and stall-triggered de Bono "provocation" prompts, and reports a set of 28 open-conjecture preprints plus controlled open-weight ablations showing non-significant accuracy gaps under matched compute caps.
- **In plain words**: The paper describes a way of coordinating several AI models so they work on hard math problems without getting stuck on one line of thinking. The authors ran this on publicly available models from Google, Anthropic and OpenAI, and report 28 write-ups of partial results, each with a computer proof-checker check. In controlled tests on smaller open models, the fancier prompting did not clearly beat simpler baselines when compute was equalised, though it ran faster than sequential runs.
- **Why it matters**: It bears on whether multi-agent prompting actually adds value for research mathematics or mainly adds cost, which matters for how AI is used to search for proofs. The ablation results are a useful cautionary note, but the paper's own reporting is largely author-run, so the claims should be checked independently.
- **Background needed**: - LLM (large language model): an AI system that generates text, here used to attempt math proofs.
- Multi-agent prompting: running several model instances in parallel or in sequence and combining their outputs.
- Majority vote (Maj@8): taking the most common answer among 8 sampled attempts.
- Lean 4: a programming language and proof assistant that mechanically checks whether a proof is valid.
- Conjecture: a mathematical statement believed to be true but not yet proved.
- Ablation: a controlled test that removes or varies one component to see its effect.
- Statistical significance: whether an observed difference is likely to be real rather than chance.
- de Bono provocation: a lateral-thinking technique of deliberately introducing a disruptive prompt to break habitual thinking. · level: research-level
- Matched keywords: Lean, mathlib, mathematical reasoning

<details><summary>Original abstract</summary>

Frontier LLMs can execute deep mathematical reasoning, yet routinely become trapped in familiar "idea basins." We present Consensus-Gated Lateral Prompting (CG-Lateral), a reproducible black-box multi-agent protocol separating two complementary layers: (i) verification-disciplined orchestration combining parallel waves, counterexample-only auditing, hard answer quarantine vs. conditional framing tabu memory, and--for open conjectures--a cumulative certified ledger with parallel cross-family dual auditing; and (ii) stall-gated de Bono Provocation Operations (PO). Deployed on publicly available frontier Google Gemini, Anthropic Claude, and OpenAI GPT models (as of Dec. 6, 2026) across instances from AlphaEvolve, FrontierMath, geometric covering catalogues, and classical conjectures, the open-research protocol yielded a curated existence case series of 28 Zenodo preprints (13 closed, 15 proved subcases; median active wall-clock 3.8 h; author-logged PO attribution on 10/28). Every archive carries a Lean 4 kernel check (27 zero-dependency Pure Lean 4.36.0; 7 pure + 1 Mathlib/native_decide full statements, 18 finite/algebraic certificate cores, 2 axiomatic interfaces with external DRAT checkers). Five end-to-end journeys trace verbatim cues, audit catches, and Lean 4 formalization alongside non-PO contrast cases. Controlled open-weight ablations (Qwen3.5-9B, Qwen3-32B-FP8; 2,560 matched-cap plus 280 nominal-budget evaluations per method) show that under matched caps accuracy differences vs. Adaptive-Consistency, Wave44-Simple, and Maj@8 are non-significant (not replicating the nominal Block 1 lead over Maj@8), static automated PO templates remain indistinguishable from zero, and 4-wide wave parallelism cuts solver latency by 1.5-2.1x vs. sequential Adaptive-Consistency (while remaining slower than Maj@8 and Wave44-Simple).

</details>

## Robotics and embodied AI

### [ContactFlow: A video action conditioning that transfers across embodiments](https://arxiv.org/abs/2607.26579)
*Sami Azirar, Enrico Pallotta, Jan Nogga et al.* · `cs.RO` · arXiv:2607.26579v2 · relevance 0.18

- **In one sentence**: ContactFlow proposes an embodiment-agnostic action representation, the 3D trajectories of contact points between an actor and its environment, to condition video world models and transfer manipulation dynamics across robots, backed by a 335K-sample dataset and a cross-embodiment benchmark.
- **In plain words**: Robots that learn by watching often need to be told what action to take, and that instruction is usually tied to one specific robot's joints or controls. This paper describes ContactFlow, which instead describes an action by where contact happens between the robot (or a human hand) and objects, and how those contact points move over time. The authors report that a video model guided this way predicts how a scene will change and transfers to robots it was not trained on better than models conditioned on robot-specific controls, using mostly human and simulated data.
- **Why it matters**: If contact-based descriptions hold up, robots could learn from human videos and simulations without needing matching real-robot data for every new body, which would lower data costs. The text is a preprint summary, so the strength of the reported gains and how broadly they generalize cannot be judged from it alone.
- **Background needed**: - A "video world model" is a neural network that predicts how future video frames will look, given a starting image and an action.
- "Conditioning" means feeding extra information (here, the action) into the model to steer its predictions.
- "Embodiment" is the physical body doing the task, such as a particular robot arm or a human hand.
- "Zero-shot" means the model is tested on something it was not specifically trained on.
- "Sim-to-real" means training in a physics simulator and then deploying on real hardware.
- "Kinematics" refers to the joint angles and motion geometry of a body. · level: research-level

<details><summary>Original abstract</summary>

We propose ContactFlow, an embodiment-agnostic action representation for video world models that encodes manipulation through the spatiotemporal trajectories of 3D contact points between an actor and the environment. We introduce the ContactFlow-335K dataset and a cross-embodiment benchmark, where a ContactFlow-conditioned video world model outperforms published world models zero-shot. Existing approaches condition on embodiment-specific actions, poses, or kinematics, tying the learned dynamics to a particular actor or control space. ContactFlow captures where contact occurs and how it moves over time, which determines how actions affect the environment, providing a common interface across different embodiments. We condition a video world model on ContactFlow to predict future scene evolution from an initial observation. Leveraging human and simulated data alone, the model transfers to unseen robots better than actor-centric conditioning trained with real-robot data. ContactFlow can also be obtained at inference time, which we validate for sim-to-real transfer and action selection.

</details>

### [DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing](https://arxiv.org/abs/2612.16385)
*Zirui Li, Zhiqi Mao, Dongming Wu et al.* · `cs.RO` · arXiv:2612.16385v1 · relevance 0.16

- **In one sentence**: DriveSurgeon uses an LLM agent to repair a frozen end-to-end driving policy by directly editing a small set of its weights (weight-space programming), without backpropagation or expert actions in the failing situation, and reports CARLA and MetaDrive results with retention checks.
- **In plain words**: Self-driving car software sometimes fails in a particular situation, such as another car cutting in and needing a hard brake. The usual fix is to retrain it on expert examples, which need correct answers for that exact failure and can make the car forget things it already did well. This paper instead has an AI agent change a few of the model's internal numbers directly, test the change in simulated driving, and keep it only if ordinary driving still works.
- **Why it matters**: It offers a different way to patch a driving model that does not need expert demonstrations for the failure and that explicitly checks for regressions on normal driving. The text reports simulator results only (CARLA and MetaDrive), so how well this carries to real vehicles or other failures is not shown here.
- **Background needed**: - End-to-end driving policy: a neural network that maps sensor input directly to steering, throttle and braking.
- Fine-tuning: retraining an existing model on new examples, usually needing correct actions for the failure.
- Weights: the numbers inside a neural network that set its behaviour; editing them directly is "weight-space" editing.
- Backpropagation: the standard training step that adjusts weights from errors; this method does not use it.
- Closed-loop rollout: running the car in a simulator where its own actions affect what it sees next.
- CARLA and MetaDrive: driving simulators used for testing.
- Retention check: testing that previously working behaviour still works after a change.
- LLM agent: a large language model that reads information, proposes edits and runs tests in a loop. · level: research-level

<details><summary>Original abstract</summary>

A driving policy that fails in a specific situation is usually repaired by fine-tuning on demonstrations, which needs expert actions where it fails and can erode behaviour that worked before. We present DriveSurgeon, to our knowledge the first application of weight-space programming (WSP) to end-to-end autonomous driving: a large language model (LLM) agent repairs a frozen driving policy by editing a few of its weights directly. The agent reads weights and recorded features, writes new values in closed form, tests them in budgeted closed-loop rollouts, and may submit only a candidate that passes retention checks on ordinary driving; it uses no backpropagation and no expert actions in the failing situation. In CARLA, the agent edits 265 of the 69 million parameters of a TransFuser v6 policy, turning a never-active neuron into a detector of a car cutting in and wiring it to the brake. On cut-in-and-brake routes in two towns the agent never drove, strict success rises from 25.0 % to 83.3 %, and to 75.0 % in a repeat pass, with no route broken, and on 141 ordinary routes it completes 93.6 % in a single pass with no reproducible regression and unchanged route times; an agent that practised only on the failing scenario instead stalled the car on 27.7 % of them. In MetaDrive, all 18 sessions significantly improve a policy under localization drift; with retention checks, drifted success doubles from 21.0 % to 42.9 % while clean success stays at 98.8 %.

</details>

## Security and cryptography

### [Post-quantum cryptography readiness in higher education: Institutional governance, barriers and external prompts](https://arxiv.org/abs/2612.16781)
*Andrew Holmes, Hsia-Ching Chang, Brady D. Lund et al.* · `cs.CY` · arXiv:2612.16781v1 · relevance 0.17

- **In one sentence**: A qualitative interview study of 13 U.S. college and university IT and cybersecurity leaders, analyzed through the technology-organization-environment framework and collective action and assemblage perspectives, on how these institutions are governing and preparing for post-quantum cryptography migration.
- **In plain words**: Quantum computers may eventually break the encryption that protects today's data, and some data (student records, health information, research) must stay private for decades. This paper looks at how U.S. universities are preparing to switch to encryption that quantum computers cannot easily break. Based on interviews with 13 campus IT and security leaders, it finds that about half had no such plans, and only one described concrete goals.
- **Why it matters**: The paper suggests that where no federal rule applies directly, readiness depends on outside connections to agencies, vendors and sector groups as much as on internal staff and budget. This may matter for other organizations without direct mandates, though the study covers only 13 institutions and its findings are not a national measure.
- **Background needed**: - Post-quantum cryptography (PQC): encryption methods designed to resist attacks from future quantum computers.
- Migration: replacing existing encryption across systems, which is slow because it touches many devices and software.
- Legacy systems and IoT devices: older or connected equipment that is hard to update.
- Federal mandates: government rules that require agencies to adopt specific security standards; these do not directly cover most universities.
- Qualitative interview study: a small set of in-depth conversations, used to understand reasons and experiences rather than to measure prevalence.
- Technology-organization-environment (TOE) framework: a model that looks at technology, the organization, and its outside environment when explaining adoption. · level: intermediate

<details><summary>Original abstract</summary>

Post-quantum cryptography (PQC) migration is usually framed as a technical problem, but for organizations outside direct government mandates it is largely a governance problem. Universities hold student, health and research data that stay sensitive for decades, yet U.S. federal PQC mandates do not name them. We interviewed 13 IT and cybersecurity leaders at U.S. colleges and universities in summer 2026 and analyzed the data with the technology-organization-environment framework, collective action and assemblage perspectives. Vulnerability stemmed from legacy systems, IoT devices and older encrypted records; resilience rested on general security controls. Decentralization hindered visibility. About half of participants reported no PQC plans, and only one described concrete goals. Funding, knowledge and capacity were the main barriers, and progress was tied to federal mandates, dedicated funding and vendor adoption. Where mandates do not apply directly, readiness depends as much on connection to agencies, vendors and sector bodies as on internal capacity.

</details>

### [$f$-Differential Privacy Auditing without Distributional Assumptions](https://arxiv.org/abs/2612.15603)
*Antti Koskela* · `cs.LG` · arXiv:2612.15603v1 · relevance 0.14

- **In one sentence**: The paper proposes a black-box auditing method for f-differential privacy that needs no monotone likelihood ratio, smoothness, or parametric trade-off family, and gives high-confidence lower bounds on privacy loss.
- **In plain words**: Privacy guarantees for machine learning models are often checked by testing whether an attacker can tell if a particular data record was used in training. The usual checking method reduces the model's output to one number and tries many cutoffs, which can miss the true privacy loss when the score behaves in certain ways. This paper offers a checking method that makes fewer assumptions about how the scores are distributed and attaches confidence levels to its estimates.
- **Why it matters**: Auditing tells us whether a privacy claim is actually true, so tighter and more trustworthy estimates matter for deployed systems like DP-SGD training. The text reports tighter high-confidence bounds than threshold-based audits on toy problems and on black-box DP-SGD auditing, and notes that some baselines without confidence guarantees can overstate privacy loss; broader real-world impact is not stated.
- **Background needed**: - Differential privacy (DP): a formal guarantee that an output reveals little about any single person's data.
- Trade-off curve (f-DP): a curve describing how well an attacker can simultaneously avoid false alarms and miss detections when guessing whether a record was used.
- Likelihood ratio: how much more likely an observed score is under one case than the other; "monotone" means it moves steadily in one direction as the score rises.
- Auditing: empirically estimating a system's real privacy loss by running attacks, rather than relying only on the proof.
- Threshold sweep: trying many cutoffs on a score to build an attack, then measuring its success.
- High-confidence bound: a lower bound on privacy loss that holds with a stated probability, not just on average.
- DP-SGD: a standard way of training neural networks with differential privacy. · level: research-level

<details><summary>Original abstract</summary>

Empirical auditing of differential privacy guarantees is commonly carried out by reducing a mechanism's output to a one-dimensional score and sweeping a threshold to infer whether a sample was used in training. Such a sweep is able to recover the full trade-off curve only if the score distributions have a monotone likelihood ratio. Notably, this is a property of the chosen score and not of the mechanism, and arbitrary post-processing does not generally preserve this property. Moreover, fitting a parametric trade-off curve to test points can produce invalid privacy lower bounds. Due to these reasons, most of the existing auditing methods may either lead to pessimistic lower bounds or give false lower bounds. We propose an auditing method that assumes neither monotonicity nor smoothness nor a parametric trade-off family, is able to accurately approximate the trade-off function and comes with high-confidence guarantees. On toy problems with non-monotone likelihood ratios and in black-box auditing of DP-SGD, it gives considerably tighter high-confidence bounds than threshold-based audits, whereas baselines without confidence guarantees can overstate the privacy loss.

</details>

## Algorithms and complexity

### [Improved Approximation Algorithms for Two Spanning Tree Problems](https://arxiv.org/abs/2612.16418)
*Zhenrui Zhang, An Zhang* · `cs.DS` · arXiv:2612.16418v1 · relevance 0.22

- **In one sentence**: Deterministic approximation algorithms improving the previous 1/2 ratio to 7/10 for Maximum Weight Internal Spanning Tree (nonnegative vertex weights) and to (2/3+ε) for Maximum Leaf Spanning Tree, via concave-function optimization with max-entropy rounding and cycle repair, derandomized by conditional expectations.
- **In plain words**: This paper looks at two ways of picking a tree-shaped subnetwork out of a connected network so that it scores as high as possible: one rewards tree nodes that have children (internal nodes), the other rewards the number of endpoints (leaves). Computing the very best tree for these tasks is hard, so the authors design fast procedures that are guaranteed to get within a stated fraction of the best possible score. Their procedures beat the earlier guarantee of one half for both problems, reaching 7/10 and roughly 2/3 respectively.</plain>
<parameter name="why">Improving a long-standing approximation guarantee on classic hard problems is a measured advance within algorithm design; the text does not show practical impact or wider consequences beyond this area. The techniques (rounding fractional solutions, derandomization) may be reusable for related covering and tree-selection problems, but the paper itself does not claim this.</plain>
<parameter name="background">- Spanning tree: a subset of a network's links that connects all nodes with no loops.
- Approximation algorithm: a fast method guaranteed to reach at least a stated fraction of the optimal score, e.g. 7/10 of the best possible.
- Internal vs. leaf nodes: internal nodes have at least one child in the tree; leaves are endpoints with no children.
- Fractional relaxation and rounding: solve an easier version allowing partial choices, then convert it back to a whole-number tree.
- Maximum-entropy rounding: a way of choosing among many near-equivalent options as evenly as possible, avoiding bias.
- Derandomization by conditional expectations: turning a random selection procedure into a deterministic one that makes the best choice at each step.
- Girth: the length of the shortest cycle in a graph; large girth means few short loops.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

We present deterministic approximation algorithms for two spanning tree problems on connected undirected graphs, improving upon the previous $1/2$-approximation for both. For Maximum Weight Internal Spanning Tree with nonnegative vertex weights, we obtain a $7/10$-approximation algorithm. For Maximum Leaf Spanning Tree, we obtain a $(2/3+\epsilon)$-approximation algorithm. For the first problem, we optimize a concave function of the fractional degrees and use a maximum-entropy rounding scheme on a sparse support with the same degrees. For the second, we round a fractional cover by small rooted trees via a random ordering of the trees followed by cycle repair. To exceed the local $2/3$ bound, we compare additional trees obtained from high-degree vertices, short cycles, and a large-girth leaf bound. Both rounding schemes are derandomized by the method of conditional expectations.

</details>

### [Optimal Bounds for Differentially Private All-Pairs Shortest Paths](https://arxiv.org/abs/2612.16669)
*Anders Aamand, Rasmus Pagh, Lukas Retschmeier* · `cs.DS` · arXiv:2612.16669v1 · relevance 0.13

- **In one sentence**: The paper gives a differentially private algorithm that releases a noisy synthetic copy of a weighted graph whose shortest-path distances have maximum additive error O(n/ε), matching a known lower bound up to constant factors.
- **In plain words**: The paper looks at how to publish a version of a network (such as a road map with travel times) so that shortest routes can be computed from it without revealing the exact private edge values. The authors show that a simple method, adding random Laplace noise to each edge weight and then clipping the result to a minimum value, gives shortest-path distances that are off by at most a bounded amount. They also state that this amount matches, up to constant factors, a lower bound from earlier work, so the earlier bound cannot be improved in its order of growth.
- **Why it matters**: It settles the accuracy question for privately releasing shortest paths: the earlier gap between an upper bound with an extra log factor and a lower bound is closed. The text is limited to the abstract, so the broader practical impact and the details of the proof are not visible here.
- **Background needed**: - Differential privacy: a guarantee that the output of an algorithm barely changes if any one person's data (here, one edge weight) is changed, so individual values stay hidden.
- Epsilon (ε): the privacy parameter; smaller means stronger privacy and typically more noise.
- Laplace noise: random noise drawn from a double-exponential distribution, commonly used to make outputs private.
- Weighted graph: a network of nodes and links where each link has a number (like distance or travel time).
- Shortest path: the route between two nodes with the smallest total weight.
- Additive error: the amount by which a computed distance can be above or below the true one.
- Lower bound: a proof that no algorithm can do better than a certain error level.
- ℓ1 neighboring: two weight vectors count as neighbors if their total absolute difference is small. · level: research-level

<details><summary>Original abstract</summary>

For an $n$-vertex graph $G=(V,E,w)$, we consider the problem of privately releasing a synthetic graph $\tilde G=(V,E,\tilde w)$ under the $\ell_1$ neighboring relationship on the vector $w$ of non-negative weights, such that the shortest paths in $\tilde G$ are approximate shortest paths in $G$ within some additive error. This problem was introduced by Sealfon [PODS 2016] who showed that there exists an $\varepsilon$-differentially private algorithm for the problem with error $O(n\log(n)/\varepsilon)$ and provided a worst-case lower bound which, after a simple rescaling, implies $\Omega(n/\varepsilon)$ expected maximum error for any $\varepsilon$-differentially private algorithm. We show that the private algorithm which draws independent $Z_e\sim \operatorname{Lap}(1/\varepsilon)$ for each $e\in E$ and defines \[\tilde w(e)=\max(1/\varepsilon,w(e)+Z_e),\] yields a synthetic graph that, with probability $1-\exp(-\Omega(n))$, has maximum error $O(n/\varepsilon)$, thus matching Sealfon's lower bound within constant factors.

</details>

## Programming languages and formal methods

### [How AI Agents Refactor, and How We Perceive It](https://arxiv.org/abs/2612.17282)
*Eman Abdullah AlOmar, Vaansh Virral Sanghrajka, Xing Qian et al.* · `cs.SE` · arXiv:2612.17282v1 · relevance 0.12

- **In one sentence**: An empirical study of refactoring-related pull requests from human developers and five AI coding agents (OpenAI Codex, Devin, GitHub Copilot, Cursor, Claude Code), drawn from 11,345 PRs in the AIDev dataset, examining what is documented, why, how, and with what review effort.
- **In plain words**: Software teams increasingly ask AI coding agents to tidy up existing code, a task called refactoring, which means restructuring code without changing what it does. This paper looks at how people ask for these changes in GitHub pull requests (proposed code changes that reviewers check before merging), and how AI agents respond. The authors analyzed 11,345 such requests from humans and five AI agents, mining their text and changes to see what was described, the stated reasons, the kinds of refactoring done, and how much review effort followed.
- **Why it matters**: As AI agents take on more routine maintenance work, understanding how they refactor and how reviewers react bears on whether their changes save or add effort for teams. The text provided does not report specific findings, so its conclusions cannot be judged from this summary alone.
- **Background needed**: - Refactoring: changing the internal structure of code while keeping its behavior the same, such as renaming or splitting functions.
- Pull request (PR): a proposed set of code changes on GitHub that other people review before accepting.
- AI coding agent: a tool that writes and submits code changes with limited human direction, here including OpenAI Codex, Devin, GitHub Copilot, Cursor, and Claude Code.
- AIDev dataset: a collection of PRs created by AI agents and humans, used here as the source data.
- Text mining: using software to search and classify large volumes of written text, such as PR descriptions.
- Review effort: the time and attention reviewers spend checking a change. · level: intermediate

<details><summary>Original abstract</summary>

Artificial intelligence (AI) coding agents are rapidly gaining traction and are increasingly employed across a wide range of software engineering tasks. As AI-assisted refactoring tools become more integrated into development workflows, there remains a limited understanding of how devel- opers articulate their refactoring needs when interacting with these agents in GitHub pull requests (PRs), as well as how AI agents process and respond to such refactoring-related PRs. Aims. To address this gap, our objective is to understand the practice of refactoring in human and AI agent PRs, from what (documentation), why (intent), how (refactoring operation), and finally impact (review effort). Method. This paper investigates PRs created by human developers and five widely-used AI agents, includ- ing OpenAI Codex, Devin, GitHub Copilot, Cursor, and Claude Code, analyzing 11,345 refactoring-related PRs derived from the AIDev dataset. Our method involves text mining GitHub PRs for refactoring-related changes and examining developers' and agents' refactoring practices.

</details>

### [Does One Question Suffice? Single-Turn Clarification for Underspecified Code Generation](https://arxiv.org/abs/2612.17115)
*Md Zahidul Haque, Saima Afrin, Antonio Mastropaolo* · `cs.SE` · arXiv:2612.17115v1 · relevance 0.08

- **In one sentence**: A system for the ICSE 2027 Clarification Challenge that lets a code model ask a user one clarifying question for underspecified prompts, comparing an information-gain question strategy with a read-back strategy, scored by turn-discounted success on HumanEval-style tasks.
- **In plain words**: Programmers often give a code-writing AI a vague request, and the AI has to guess what the program should do. This paper asks what single question an AI should ground such a guess with, and finds that a question can sometimes lock in a wrong assumption. The authors instead tried having the AI describe what its draft code does and invite the user to correct it, and this version scored better in their tests.
- **Why it matters**: It addresses a practical gap in AI coding assistants: how to resolve ambiguity cheaply when a user can only answer once. The reported results come from a shared challenge and a validation set, so they show a relative gain for this setup rather than a general solution; it is unclear how well they carry over to real users or larger tasks.
- **Background needed**: - Underspecified prompt: a request that leaves some program behavior open to interpretation.
- HumanEval-style tasks: short, standard programming problems used to test code-writing models, usually a single function.
- Function signature: the function's name and parameter list.
- Turn-discounted success (TDS): a score that rewards passing code but penalizes each clarifying question asked.
- Read-back: the AI summarizes what its draft does and asks the user to confirm or correct it.
- Held-out test: a test set kept hidden from the participants, used to check results. · level: research-level

<details><summary>Original abstract</summary>

A natural-language prompt can leave the behavior of a program open to interpretation. If a code model can ask the user one question to clarify that behavior, what should it ask? In the Clarification Challenge at the 2027 International Conference on Software Engineering (ICSE), our initial system, InfoGain, asked a simulated user to choose between plausible behaviors. Failed tests and clarification exchanges showed that answering the question could leave a mistaken assumption in the code. Drawing on two other entries, we tried read-back, describing the draft's behavior and inviting a correction. On HumanEval-style validation tasks, one version combined revised coding instructions with read-back when the prompt supplied a function signature (name and parameters). In two paired comparisons with GPT-4.1-mini, it outscored the initial system by 11.25 and 8.51 points in turn-discounted success (TDS), which discounts passing solutions for each question asked. The final system also used read-back without signatures and adapted calls to generated functions. It scored 78.07% TDS on validation and 75.43% on the organizers' hidden test, sixth among 17 ranked entries. It solved 44 of 121 validation tasks whose prompts omitted at least three requirements.

</details>

## Systems and networking

### [Beyond the Homogeneity Wall: A System-Level Perspective on Emerging Accelerators for Heterogeneous Agent Serving Clusters](https://arxiv.org/abs/2612.15798)
*Haoran Wu, Can Xiao, Hanzhang Shen et al.* · `cs.DC` · arXiv:2612.15798v1 · relevance 0.10

- **In one sentence**: The paper introduces QuettaSim, a simulator that predicts end-to-end latency, throughput, power, and cost of cluster-scale LLM serving across existing and proposed AI accelerators, and reports a "homogeneity wall" that heterogeneous device mixes may overcome.
- **In plain words**: Companies and researchers keep proposing new chips for running AI models, but few studies test how these chips behave when many are wired together to serve real users. This paper builds a simulator, QuettaSim, that estimates how a large cluster of such chips would perform on realistic multi-turn workloads, using a small set of measured chip-level tests as its basis. The authors report that clusters made of only one hardware type hit a performance ceiling, which they call the "homogeneity wall," and that mixing devices assigned to the tasks each does best can get past it.
- **Why it matters**: Choosing hardware for AI services is expensive, and chip-level benchmarks do not show how a whole cluster will behave. If the simulator's predictions hold up, it could help operators plan mixed-hardware deployments, though the text alone does not show how accurate its predictions are beyond the validation it describes.
- **Background needed**: - LLM inference: running a trained language model to generate responses, which is the work these clusters do.
- Accelerator: a specialized chip (such as a GPU) used to speed up AI computation.
- KV cache: stored intermediate results from earlier tokens, reused to avoid recomputation; "hierarchical" means spread across memory tiers.
- Prefill vs. decode: the first pass that reads the prompt (prefill) and the step-by-step generation of output (decode). Disaggregation means running these stages on separate hardware.
- Speculative decoding: a method where a cheap draft predicts several tokens that a larger model then checks at once, to speed generation.
- Parallelization: splitting one model across several chips to work together.
- Simulation: estimating system behavior with a model rather than running the full hardware. · level: research-level

<details><summary>Original abstract</summary>

Over the past three years, academic researchers have proposed more than 150 accelerator designs for AI inference, and 48 hardware vendors and startups have announced approximately 500 accelerators. Few studies, however, examine how these accelerators perform in large, interconnected serving systems. We present QuettaSim, a composable framework for cluster-scale LLM serving simulation that enables system-level evaluation of existing and emerging accelerators. QuettaSim extrapolates from a small set of kernel-level measurements to predict end-to-end latency, throughput, power, and cost for realistic multi-turn workloads. It explores parallelization strategies, hierarchical KV caching, PD/AF/PDAF disaggregation, and speculative decoding. We validate QuettaSim using more than 10,000 profiling runs covering 16 device types from five vendors, measurements from a production-scale 96-GPU cluster, and real human-agent traces spanning six task types and multiple modalities, including language, image, video, and speech generation. We then use published specifications to simulate more than 100 types of commercially available and emerging accelerators. Our simulations identify a performance limit for clusters built from a single hardware type today, which we call the homogeneity wall. Heterogeneous deployments can surpass this limit by assigning different devices to the serving stages they execute most efficiently.

</details>

### [HELIOS: An HBM-Based Architecture for End-to-End Hyperdimensional Computing](https://arxiv.org/abs/2612.15743)
*Ahmed Mamdouh, Sabrina Hassan Moon, John Taylor Maurer et al.* · `cs.AR` · arXiv:2612.15743v1 · relevance 0.09

- **In one sentence**: HELIOS is a hardware architecture that runs hyperdimensional computing (encoding, training and inference) inside High-Bandwidth Memory stacks using processing-in-memory, reporting large speedups and energy savings over CPU and GPU baselines on MNIST, ISOLET, UCIHAR and LANG.
- **In plain words**: Computers often waste time and energy shuttling data back and forth between the processor and memory. This paper proposes HELIOS, a design that does the work for a particular kind of machine learning, called hyperdimensional computing, directly inside a special stacked memory chip. The authors report that this speeds up training and classification compared with a CPU and a GPU, and cuts energy use by more than a thousandfold, across four standard datasets.
- **Why it matters**: It targets the data-movement bottleneck that limits many data-heavy workloads, and it suggests memory-side computing could make a lightweight learning method practical for low-power devices. The text alone does not show how the comparisons were set up or how well the results hold beyond these benchmarks, so the headline numbers should be read as the authors' claims.
- **Background needed**: - Hyperdimensional computing (HDC): represents data as very long vectors of numbers (thousands of dimensions); it is compact, tolerant of errors, and can learn from few examples.
- Encoding, training, inference: turning raw data into these vectors, adjusting class representations from labeled data, and then classifying new data.
- Data movement bottleneck: in conventional computers, moving data between processor and memory often costs more time and energy than the computation itself.
- Processing-in-memory (PIM): placing simple computation inside or next to memory to avoid moving data.
- High-Bandwidth Memory (HBM): DRAM chips stacked vertically with very wide data paths and many independent banks that can work in parallel.
- Speedup and energy figures are relative to specific CPU and GPU baselines; the text does not detail those setups. · level: research-level

<details><summary>Original abstract</summary>

Hyperdimensional computing (HDC) represents information in a high-dimensional space, offering advantages over deep neural networks (DNNs) such as compact models, robustness to soft errors, and the ability to perform one/few-shot learning without significant accuracy loss. Despite its potential, encoding data into hyperdimensional representations is bottlenecked by data movement between processors and memory in conventional systems. Processing-in-memory (PIM) mitigates this by embedding computation near or within memory, reducing latency and energy consumption. High-Bandwidth Memory (HBM) is a 3D-stacked DRAM technology that provides high internal bandwidth and bank-level parallelism, making it well suited for data-intensive workloads. In this work, we present HELIOS, the first hyperdimensional in-HBM system for fast and energy-efficient classification. By performing encoding, training, and inference near memory, HELIOS eliminates off-chip data movement and fully exploits bank-level parallelism, achieving up to 39.5x training speedup over a CPU and up to 3.2x over a GPU. For inference, near-memory parallelism delivers even larger gains, reaching up to 1247.6x over the CPU and up to 100.0x over the GPU. These performance improvements come with energy reductions of over three orders of magnitude, while maintaining minimal impact on memory capacity, demonstrating HELIOS's hardware and energy-efficient performance on datasets such as MNIST, ISOLET, UCIHAR, and LANG.

</details>

## Human-computer interaction

### [Heads-Up Agentic Interactions: Opportunities and Challenges](https://arxiv.org/abs/2612.16150)
*Shengdong Zhao, Hai-Ning Liang, Haiming Liu et al.* · `cs.HC` · arXiv:2612.16150v1 · relevance 0.10

- **In one sentence**: This position paper proposes a Specify-Monitor-Evaluate cycle for delegating work to AI agents and argues that optical see-through smart glasses could support it, while listing three open research challenges.
- **In plain words**: As AI systems grow from answering questions into agents that plan and carry out multi-step tasks, people need to hand off work, check on it, and judge the results. The paper describes this as a repeating three-step rhythm: say what you want, keep an eye on progress, and check the output. It argues that smart glasses, which show information over the real world, could let people do this without stopping what they are physically doing.
- **Why it matters**: The text is a position piece rather than a study, so its claims are proposals, not tested findings. It may matter for how people manage several AI agents at once, and for the design of hands-free computing, but the text does not show that smart glasses work well for this.
- **Background needed**: - Large language models (LLMs): AI systems trained on large amounts of text that generate and reason over language.
- AI agents: systems that plan steps, use tools such as apps or search, and run tasks over time with limited supervision.
- Human-AI alignment: making sure an AI's behavior matches what people actually intend; the paper builds on a split into specification, process, and evaluation.
- Optical see-through smart glasses: wearable displays that project digital content onto a transparent lens so the user still sees the real world.
- Glanceable display: information designed to be understood in a brief look. · level: intermediate

<details><summary>Original abstract</summary>

Large language models are moving from question-answering systems toward agents that plan, call tools, and execute tasks over extended periods. Building on recent work that decomposes human-AI collaboration into specification, process, and evaluation alignment, we describe three recurring human actions in delegated work: specifying a goal, monitoring progress, and evaluating output. We refer to this pattern as the Specify-Monitor-Evaluate (S-M-E) cycle. When users coordinate multiple concurrent agents, the cycle creates an intermittent rhythm of attention, with high involvement at the beginning and end of a task and lighter monitoring during autonomous execution. The interaction problem is therefore not only how to control an agent, but how to support repeated specification, monitoring, and evaluation without drawing users away from ongoing physical activity. We argue that optical see-through smart glasses are a promising platform for this problem because they combine persistent availability with situated presentation in the physical world. We identify three research challenges for heads-up agentic interaction: low-friction specification, glanceable but information-rich monitoring, and precise correction.

</details>

### [Is it Explanation or Control? An Experimental Study of Counterfactual Explanations and User Control in News Recommender Systems](https://arxiv.org/abs/2612.17106)
*Fehmican Aydemir, Jasmin Kareem, Martijn C. Willemsen* · `cs.HC` · arXiv:2612.17106v1 · relevance 0.08

- **In one sentence**: A 2x2 between-subjects study (pilot N=70, main N=258 on Prolific) of counterfactual explanations and reading-history control in a custom news recommender interface, modeling how perceived agency, transparency, trust and satisfaction relate.
- **In plain words**: News apps pick which stories you see using rules you usually cannot inspect or change. This paper tests two possible fixes in a custom news app: explanations of the form "if you had read differently, you would have seen different stories," and letting people edit their reading history. Participants in two studies were compared across the combinations of these features.
- **Why it matters**: It asks which of two common transparency tools, explanation or user control, actually helps people trust a recommender more, a question the text says prior work left unclear. The findings are reported as converging across two studies, but the text is a short summary, so the strength of the effects and the broader applicability are not established here.
- **Background needed**: - Recommender system: software that ranks items (here, news articles) for each user based on their past behavior.
- Counterfactual explanation: an explanation of the form "had your input been different, the output would have been different."
- Between-subjects design: each participant experiences only one condition, so groups are compared with each other.
- 2x2 design: two factors, each with two levels (explanation on/off, control on/off), giving four groups.
- Perceived agency: a user's sense that they can influence the system's outcomes.
- Pilot study: a small preliminary test used to refine the design before the main study.
- Prolific: an online platform where researchers recruit paid survey participants. · level: intermediate

<details><summary>Original abstract</summary>

Personalized news recommender systems shape what information users encounter online, yet they often operate according to criteria that users cannot easily understand or control. Prior work has studied transparency and control mechanisms in recommender systems, but it remains unclear which of the two drives better user outcomes, and whether counterfactual explanations in particular support user agency. We investigate this through NewsFlow, a custom news recommender interface supporting counterfactual explanations and reading-history control. In a $2 \times 2$ between-subjects design, we vary explanation and control features to evaluate their individual and joint effects on user satisfaction and engagement. We report a pilot study (N=70) that informed our design, followed by a main study (N=258) on Prolific. Combining self-report measures with behavioral interaction data, we model the relationships between perceived transparency, agency, personalization, trust, and satisfaction. Across both studies, we find converging evidence for the role of counterfactual explanations and control in shaping trust and transparency. Explanations increased users' sense of agency, which in turn drove perceived transparency, and transparency positively predicted both trust and satisfaction. Control showed the opposite pattern, reducing rather than enhancing transparency. Combining explanations with control further reduced satisfaction in the main study, but not in the pilot, possibly due to recommendation quality. These results suggest that explanations, more than control, should be prioritized to build trust in news recommender systems, and motivate future work on the role of recommendation quality and longer-term user behavior in explanation and control mechanisms.

</details>

## Information theory

### [Connections between Information Theory and Estimation Theory in Noisy Coded Networks: Precoding on Network Level](https://arxiv.org/abs/2612.15913)
*Samah A. M. Ghanem, Muriel Medard* · `cs.IT` · arXiv:2612.15913v1 · relevance 0.20

- **In one sentence**: The paper designs precoding (pre-processing of transmitted signals) for noisy linear network-coded flows, using known links between mutual information and estimation error, and proposes piggy-backing stronger source inputs onto weaker ones to reach the cut-set upper bound at high and high/low mixed SNR.
- **In plain words**: The paper studies how to send several data streams through a shared network where relay nodes mix the signals together, and the receivers must also estimate the original signals from noisy observations. The authors use a recent link between how much information gets through and how accurately the signals can be estimated, and they design a way to pre-process the sent signals so that a stronger source's signal is "piggy-backed" on a weaker one. The text says this scheme is both necessary and sufficient for reaching the cut-set bound (a standard upper limit on network throughput) in high-signal-to-noise and mixed regimes. It also says the order in which the sink nodes estimate signals determines which input should carry the other.
- **Why it matters**: It connects information theory with estimation theory in a network setting, a combination the abstract presents as a new class of problems. The text is a short abstract, so its practical reach beyond the stated regimes is unclear from this excerpt alone.
- **Background needed**: - Information theory: the mathematics of how much data can be reliably sent over a noisy channel.
- Estimation theory: the mathematics of inferring an unknown signal from noisy measurements.
- Network coding: relay nodes combine (mix) incoming data rather than just forwarding it.
- Precoding: transforming the signal before transmission to suit the channel.
- SNR (signal-to-noise ratio): how strong the signal is relative to noise; "high SNR" means low noise.
- Cut-set bound: a standard upper limit on how much information a network can carry between nodes.
- Sink node: a receiver where the data is collected. · level: research-level

<details><summary>Original abstract</summary>

In this paper, a new class of problems are high- lighted capitalizing on recent proofs of fundamental relations between information theory and estimation theory in noisy linear network-coded flows. Capitalizing on such relations, we provide precoding designs that are adapted to the equivalent network level. In particular, the scheme proposes piggy-backing strong source inputs the weaker ones, a precoding scheme necessary and sufficient to achieve the cut-set upper bound at the high- and high/low mixed-snr regimes. We show that the order of estimation at the sink nodes is fundamental to the selection of which input to piggyback the other.

</details>

### [Quantum Channel Simulation With Unreliable Resources](https://arxiv.org/abs/2612.15748)
*Husein Natur, Uzi Pereg* · `quant-ph` · arXiv:2612.15748v1 · relevance 0.14

- **In one sentence**: The paper extends quantum reverse Shannon (channel simulation) to settings where shared entanglement and quantum communication may be unavailable, with the transmitter unaware of availability and the receiver aware, using sequential decoding built from blind source compression and state redistribution.
- **In plain words**: The paper asks how to send a quantum channel's behaviour to a receiver when the helpful resources, such as pre-shared entanglement, may or may not exist, and the sender cannot tell which case holds. The receiver knows the status and must produce a guaranteed output in the unavailable case and a larger, extended output when the resources are present. The authors give one-shot achievability bounds for a fixed input state and regularized inner and outer bounds on the asymptotic communication rates, using a two-stage decoding scheme.
- **Why it matters**: Entanglement is hard to generate and keep, so protocols that degrade gracefully when it fails are practically relevant to quantum networks, and the text notes heralded entanglement generation as the motivation. The paper also states a side result on the optimal rate for universal transfer of a quantum system to a receiver with side information, which it presents as of independent interest. Its broader impact beyond this model is not established in the text.
- **Background needed**: - Shannon's theory: the minimum communication needed to convey information, extended to quantum systems.
- Quantum channel simulation: reproducing the effect of a noisy quantum channel using communication and shared entanglement.
- Entanglement: a correlation between quantum systems that is fragile and hard to create and maintain.
- Heralded entanglement generation: a process where success is signalled to one party, which motivates the asymmetric knowledge setup.
- Source compression and state redistribution: quantum information tasks that compress or move quantum systems using side information.
- One-shot versus asymptotic: single-use bounds versus limits for many repeated uses; "regularized" bounds involve a limit over many copies. · level: research-level

<details><summary>Original abstract</summary>

We study the quantum reverse Shannon problem with unreliable resources. In the conventional setting, quantum channel simulation relies on noiseless quantum communication and pre-shared entanglement. However, these resources may not always be available, particularly since entanglement is fragile and difficult to generate and maintain. We consider a model in which the transmitter does not know whether the unreliable resources are available, whereas the receiver knows their status. This asymmetry is motivated by heralded entanglement generation. When the unreliable resources are unavailable, the receiver is required to reconstruct a guaranteed output of the target channel. When the resources are available, the receiver reconstructs an extended output. The challenge is to satisfy both reconstruction requirements using a common encoding scheme that is independent of resource availability. We derive one-shot achievability bounds for a fixed input state and establish regularized inner and outer bounds on the asymptotic quantum communication rate region. Our coding scheme employs sequential decoding. In the first stage, blind quantum source compression enables the receiver to reconstruct the guaranteed output along with auxiliary quantum information. In the second stage, quantum state redistribution enables the reconstruction of the extended output when the unreliable resources are available, using the systems reconstructed in the first stage and the receiver's share of the entanglement resource as side information. As a tool of independent interest, we determine the optimal rate for the universal transfer of a quantum system to a receiver whose quantum side information is generated from the input by a given isometry.

</details>

## High-energy theory and gravity

### [2D Yang-Mills, topological string theory and the AdS/CFT correspondence](https://arxiv.org/abs/2612.15662)
*Matthias R. Gaberdiel, Bob Knighton, Kiarash Naderi* · `hep-th` · arXiv:2612.15662v1 · relevance 0.25

- **In one sentence**: The paper builds a topological string theory whose genus expansion reproduces the 1/N expansion of free chiral 2D Yang-Mills theory via a deformed symmetric product orbifold, and interprets it as a zero-tension sigma model on AdS3.
- **In plain words**: The paper studies a simplified version of gauge theory (the mathematical framework behind particle physics forces) in two dimensions. It shows that a particular kind of string theory, built from counting ways a surface can be covered by other surfaces, can reproduce the calculations of this simpler theory. It then links this string picture to a model living on a curved space called AdS3.
- **Why it matters**: It offers a concrete, solvable example connecting gauge theory and string theory, which is the kind of link the AdS/CFT (holographic) correspondence is meant to describe. The text does not say how far the construction extends beyond this case, so its wider significance is uncertain.
- **Background needed**: - Yang-Mills theory: a quantum field theory of forces, here in only two spacetime dimensions.
- SU(N) gauge group: the symmetry group; N is the size of the matrices involved.
- 1/N expansion: approximating a result as a series in powers of 1/N, with large N as the leading term.
- Genus expansion: string theory's series organised by the topology (number of handles) of the worldsheet.
- Branched covering maps: ways of wrapping one surface over another with special branch points; their counts give the topological data.
- Symmetric product orbifold: a string-theory target space built from identical copies of a space, with identical points identified.
- AdS/CFT correspondence: the duality between a gravity theory in anti-de Sitter space and a quantum field theory on its boundary.
- AdS3 sigma model: a string worldsheet theory on three-dimensional anti-de Sitter space; zero string tension means the strings are treated as classical in a limiting sense. · level: research-level

<details><summary>Original abstract</summary>

The large-$N$ limit of two-dimensional Yang-Mills (YM) theory with gauge group $\text{SU}(N)$ has long been known to be closely related to perturbative string theory. 2D YM theory admits a $1/N$ expansion whose coefficients can be organised into topological data of branched covering maps. We construct a topological string theory whose genus expansion recovers the $1/N$ expansion of free chiral 2D YM theory by relating the latter to a deformation of a symmetric product orbifold. We further show how this topological string theory can be understood in terms of a worldsheet sigma model on $\text{AdS}_3$ in the limit of zero string tension, providing a holographic realisation of the worldsheet dual of 2D YM theory.

</details>

### [Instantons in Two-dimensional Yang-Mills from D1-Branes in Dual String Theory](https://arxiv.org/abs/2612.17330)
*Pronobesh Maity* · `hep-th` · arXiv:2612.17330v1 · relevance 0.22

- **In one sentence**: The paper proposes that Euclidean D1-branes wrapping the target torus in a bosonic string dual to chiral 2D Yang-Mills at large N and finite 't Hooft coupling describe its instanton sectors, and reports disc partition function and one-point function checks supporting this.
- **In plain words**: The paper is about a proposed link between a simplified toy version of gauge theory (the kind of mathematics used to describe the strong nuclear force) and a string theory. The authors suggest that certain flux-carrying objects in that string theory, called D1-branes, correspond to the "instanton" configurations of the gauge theory, which are special solutions that matter for non-perturbative effects. They report that calculations on the string side reproduce a known quadratic dependence of the instanton action on flux and show the expected holonomy phase.
- **Why it matters**: It offers a concrete test of a proposed duality beyond the perturbative regime, which is where many gauge-string correspondences are hardest to check. The text presents this as evidence for a non-perturbative extension, not as a settled proof, and its wider significance depends on how well the proposal holds up in further work.
- **Background needed**: - Two-dimensional Yang-Mills: a simplified gauge theory on a 2D surface, solvable in many cases.
- Large N_c and 't Hooft coupling: a limit where many colour degrees of freedom are treated together, making string-like descriptions possible.
- Instanton: a non-perturbative, tunnelling-type configuration in gauge theory, with an associated action (cost) and sector labels given by flux.
- D1-brane: an extended object in string theory on which open strings can end; Euclidean means it lives in imaginary-time signature.
- Holonomy: a phase acquired when transporting something around a closed loop, here around the torus.
- Disc partition function and one-point function: string-theory quantities computed on a disc-shaped worldsheet, used as the calculable checks here.
- Non-critical string theory: a string theory not tied to the usual critical dimension; the text describes the dual as a generalization of non-relativistic string theory. · level: research-level

<details><summary>Original abstract</summary>

Recently, a bosonic string dual to chiral two-dimensional Yang-Mills at large $N_c$ and finite 't Hooft coupling has been put forward as a non-critical generalization of non-relativistic string theory. We propose that the flux-carrying Euclidean D1-branes that wrap the target torus in this string theory describe the instanton sectors of two-dimensional Yang-Mills. Using a target space regularization, the renormalized disc partition function reproduces the quadratic flux dependence of the instanton action with no Born-Infeld correction, while the disc one-point function exhibits the expected holonomy phase. These results provide evidence for a non-perturbative extension of the duality.

</details>

## Statistical physics

### [Diffusion in systems with quenched random rates: exponential-like tails and log-normal fluctuations](https://arxiv.org/abs/2612.16730)
*Lucianno Defaveri, Eli Barkai* · `cond-mat.stat-mech` · arXiv:2612.16730v1 · relevance 0.13

- **In one sentence**: Using thermal and athermal trap models with quenched random hopping rates, the paper shows that the disorder-averaged propagator has universal large-distance tails set by rate moments, that sample-to-sample fluctuations are log-normal, and that backtracking paths create slowly decaying corrections.
- **In plain words**: The paper studies how particles spread out through messy, disordered materials, where the spreading often follows a bell-like "exponential" pattern rather than the usual Gaussian one. The authors trace where this pattern comes from in simple trap models, where particles hop between sites with fixed but random rates. They report two kinds of regularity: the averaged spread has a universal shape set by the hopping rates, and the variation between different samples follows a log-normal pattern.
- **Why it matters**: Exponential-like spreading is reported across many experiments and simulations, so a microscopic explanation is useful for interpreting them. The text links the fluctuations of the spreading packet to fluctuations of the underlying energy landscape, but how far this extends beyond the models studied is not stated in the text.
- **Background needed**: - Propagator: the probability of finding a particle at position x at time t.
- Trap model: a random walk in which particles get stuck in sites for random waiting times set by the site's depth or rate.
- Quenched disorder: randomness that is frozen in place and does not change over time, so each sample has its own fixed landscape.
- Thermal vs athermal: thermal rates come from an energy landscape and temperature; athermal rates are set directly without energies.
- Normal vs anomalous diffusion: normal spreading grows with time in the usual way; anomalous spreading grows at a different rate.
- Log-normal: a distribution whose logarithm is normally distributed, so it is skewed with a long tail.
- Laplace's first law of errors: the exponential (double-sided) error law that Laplace proposed in place of the Gaussian. · level: research-level

<details><summary>Original abstract</summary>

Across experiments and simulations, particle spreading in a wide range of disordered systems often exhibits exponential statistics reminiscent of Laplace's first law of errors. We investigate the microscopic origin of this behavior for diffusion in systems with quenched random rates, using thermal and athermal trap models, and uncover two distinct forms of universality. The disorder-averaged propagator exhibits universal large-distance statistics governed by the hopping rates and their moments. At the same time, the sample-to-sample fluctuations become log-normal. For thermal models we find a direct relation between fluctuations of $\ln P(x,t)$ and those of the underlying energy landscape, linking fluctuations of the spreading packet to fluctuations of the disordered medium. Athermal models have no energies, and the logarithm of the rates plays the role of the energy. A path expansion further reveals that backtracking trajectories generate correlations between the spreading dynamics and the quenched environment, producing slowly decaying corrections that remain significant over broad spatial ranges. Together, these results connect the mean and fluctuations of the propagator to distinct statistical properties of the disordered landscape and show why Laplace-like statistics arise broadly, irrespective of whether the long-time dynamics is normal or anomalous and of whether the rates are of thermal origin.

</details>

### [Ising theory of topological transitions in planar dimer-loop models](https://arxiv.org/abs/2612.16539)
*Jay Pandey, Kedar Damle* · `cond-mat.stat-mech` · arXiv:2612.16539v1 · relevance 0.12

- **In one sentence**: An effective field theory built on local and dual Ising variables describes the Ising-type transitions between two topologically distinct liquid phases in a class of frustrated S=1 spin models, mapped onto fully-packed dimer-loop models on planar lattices.
- **In plain words**: The paper studies a kind of phase change between two liquid-like states of a magnetic material made of tiny spins on a flat lattice. Using a mathematical stand-in built from pairs of two-valued variables (Ising variables), the authors give a theory that matches the observed behavior of the transition. They report that the transition behaves like the familiar two-dimensional Ising model, and that in one lattice case an extra oscillating component also appears, which they link to a known height-field description.
- **Why it matters**: Transitions between topologically distinct phases are of general interest in statistical physics, and the paper ties a specific magnetic system to a well-understood universality class. The text does not indicate applications beyond this model class, so wider significance is uncertain.
- **Background needed**: - Ising model: a simple model of two-valued spins on a grid, with a known phase transition in two dimensions.
- Universality class: systems with different details that share the same critical behavior.
- Dimer model: a covering of a lattice by pairs of neighbouring sites; "fully packed loop" versions form closed loops of bonds.
- Height field: a coarse-grained surface description used to capture long-range fluctuations in such models.
- Topological phase: a phase distinguished by global structure (such as how loops wind) rather than a local order parameter.
- Bipartite vs nonbipartite lattice: whether the lattice splits into two sublattices with all bonds joining them; this changes the oscillating behavior. · level: research-level

<details><summary>Original abstract</summary>

We develop an effective theory for the Ising character of recently identified phase transitions between two topologically-distinct liquid phases in a class of two-dimensional frustrated spin $S=1$ magnets with competing anisotropies, whose low-temperature physics admits a description in terms of fully-packed dimer-loop models on planar lattices. The key ingredient of this theory is our identification of local Ising variables $\zeta$ and the corresponding dual Ising variables $\tau$, both of which admit a precise operational definition in terms of the original dimer-loop model and its observables. In nonbipartite dimer-loop models, we demonstrate that $\sigma(\vec{r})$, the local uniform magnetization density of $\zeta$, has critical behavior characteristic of the ferromagnetic Ising transition in two dimensions, while the test defect correlators of the dimer-loop model are correctly described by correlators of the dual Ising spin $\tau$. In the bipartite case, we argue that long-distance correlations of the Ising variables $\zeta$ have two components. One of these is controlled by the correlations of $\sigma(\vec{r})$, while the other is an oscillatory component with interesting critical behavior. We parametrize the strength of the corresponding oscillatory part of $\zeta$ by a coarse-grained field $\psi_{I}(\vec{r})$, and relate $\psi_{I}(\vec{r})$ to the height field $h(\vec{r})$ of the usual coarse-grained height theory for such fully-packed models. This provides a complete description of all observed critical properties, as well as properties of the two phases.

</details>

## Condensed matter

### [Quantum metrology with time-reversed interactions in Rydberg atom arrays](https://arxiv.org/abs/2612.16934)
*Qian Liang, Chenxi Huang, Mingsheng Tian et al.* · `cond-mat.quant-gas` · arXiv:2612.16934v1 · relevance 0.20

- **In one sentence**: Experimental demonstration that switching between two spin encodings in dipolar-interacting Rydberg atom arrays can effectively reverse the many-body dynamics, and that doing so before measurement improves metrological sensitivity by exposing signal information in spin correlations.
- **In plain words**: This work is about using a kind of "rewind" on a group of interacting atoms to make measurements more precise. The researchers arranged single atoms in a programmable array and, by switching how their spins are encoded, reversed the way the atoms interact over time. Reversing the dynamics before measuring let them read out extra information hidden in correlations between the atoms, which they report gives better sensitivity and is less affected by experimental flaws.
- **Why it matters**: Entangled many-body systems are hard to use for sensing, and this paper offers one experimental route to extracting more signal from them. The text does not give a quantitative size of the improvement in the abstract, so the scale of the gain and its relevance to practical sensors remain to be judged from the full paper.
- **Background needed**: - Quantum entanglement: atoms whose states are linked so that measuring one tells you about the others; it can boost measurement precision.
- Rydberg atoms: atoms excited to very high energy levels, which interact strongly over relatively large distances; arrays of them can be arranged and controlled by lasers.
- Dipolar interaction: an interaction between atoms that depends on direction and distance, similar in spirit to magnetic interaction between small magnets.
- Spin encoding: storing a quantum bit in the internal state of an atom; switching encodings can flip the sign of the interaction.
- Time reversal of dynamics: running the interactions backward in effect, so the system returns toward its starting state, with signal information left in correlations.
- Metrological sensitivity: how small a change in a physical quantity a measurement can detect. · level: research-level

<details><summary>Original abstract</summary>

Many-body dynamics can generate quantum entanglement, yet the resulting complex correlations make this resource challenging to harness efficiently for quantum technologies. Here, we realize time reversal of many-body dynamics in programmable arrays of dipolar-interacting Rydberg atoms by coherently switching between two spin encodings with opposite exchange interactions. As a metrological application, we show that reversing the dynamics prior to measurement enables access to additional signal information encoded in spin correlations. By characterizing both the signal response and its fluctuations, we demonstrate enhanced metrological sensitivity with reduced susceptibility to experimental imperfections. Our work establishes reversible control of dipolar interactions as a tool for exploring quantum correlations and many-body dynamics in neutral atom arrays.

</details>

### [Proposal of a Topological Space-Time Crystal in the Honeycomb Lattice Fermion System Driven by Surface Acoustic Waves](https://arxiv.org/abs/2612.16299)
*Naoki Itsui, Masafumi Udagawa, Takashi Oka* · `cond-mat.mes-hall` · arXiv:2612.16299v1 · relevance 0.16

- **In one sentence**: A theoretical proposal for noninteracting fermions on a honeycomb lattice whose hoppings are modulated by a surface acoustic wave, analyzed with generalized Floquet-Bloch theory to find gapped and anomalous Floquet phases with chiral edge modes.
- **In plain words**: The paper asks what happens to electrons moving on a honeycomb lattice (the layout found in graphene) when a sound wave travelling along the surface periodically stretches the lattice. Because the wave moves through space and also repeats in time, the authors treat the driven system as a "space-time crystal" and compute its energy spectrum. They report that circularly polarized waves open gaps at the Dirac points, and that at suitable frequencies the system enters an anomalous Floquet phase with edge modes that run through two different energy gaps.
- **Why it matters**: It offers a concrete, experimentally motivated way to create topological driven phases using surface acoustic waves, and it proposes links to graphene and to the Majorana gap in the Kitaev material α-RuCl3. The text is a theory proposal only; it does not report experiments, so how practical it is remains unclear from this text alone.
- **Background needed**: - Periodic driving: repeatedly shaking a quantum system at a fixed rate changes its allowed energies, which are called quasienergies.
- Floquet theory: the framework for such periodically driven systems, analogous to Bloch bands for crystals in space.
- Space-time crystal: a state that repeats in a combined shift of space and time, here produced by a travelling wave.
- Honeycomb lattice and Dirac points: the atomic layout of graphene; Dirac points are where the energy bands touch.
- Chern number and chiral edge modes: topological labels; chiral edge modes are one-way conducting states on a sample's boundary.
- Surface acoustic wave (SAW): a sound wave travelling along a solid surface that strains the material.
- Van Vleck expansion: a high-frequency approximation that yields an effective static Hamiltonian.
- Kitaev spin liquid and Majorana fermions: exotic magnetic states and their emergent particles; α-RuCl3 is a candidate material. · level: research-level

<details><summary>Original abstract</summary>

Periodic driving is a powerful tool for controlling quantum matter and realizing phases without equilibrium counterparts. Most studies consider spatially uniform drives; a propagating wave instead breaks spatial and temporal translations separately while preserving a combined space-time translation, thereby realizing a space-time crystal. Here we study noninteracting fermions on the honeycomb lattice whose nearest-neighbor hoppings are modulated by the strain field of a surface acoustic wave (SAW), a setting motivated by graphene and Kitaev quantum spin liquids. Using the generalized Floquet--Bloch theory of space-time crystals, we compute the bulk and edge quasienergy spectra as functions of the SAW polarization, wave vector, amplitude, and frequency. Circularly polarized SAWs gap out the Dirac points, whereas linearly polarized SAWs leave them gapless. When the SAW frequency is comparable to the bandwidth, the system enters an anomalous Floquet phase, in which chiral edge modes traverse both the zero- and $\pi$-quasienergy gaps while all bulk Floquet bands have zero Chern number. A van Vleck expansion traces the gap to an effective Haldane-type next-nearest-neighbor hopping and relates its magnitude to the strain amplitude, wave vector, and frequency. Finally, we discuss applications to graphene and Kitaev quantum spin liquids and show that a SAW-induced Majorana gap in $\alpha$-RuCl$_3$ can be opened.

</details>

## Particle physics

### [Delayed soliton formation in fuzzy dark matter](https://arxiv.org/abs/2612.17281)
*Wei-Ming Qin, Chen Sun* · `hep-ph` · arXiv:2612.17281v1 · relevance 0.20

- **In one sentence**: Simulations and galaxy rotation-curve fits show that inter-species dynamical friction (speeds up) and diffusion (slows down) in multicomponent ultralight dark matter shift when solitons form, changing the resulting constraints relative to ULDM mixed with heavy cold dark matter.
- **In plain words**: This paper looks at a proposed form of dark matter made of many extremely light particle types that behave like waves rather than tiny balls. The authors ask how mixing several of these types changes the dense central blobs, called solitons, that such waves are expected to form in galaxies. They report that one effect speeds up soliton formation while another delays it, and they check both with simulations. Using galaxy rotation-curve data, they find the limits on this kind of dark matter can differ noticeably from limits for a mix of light dark matter and ordinary heavy dark matter.
- **Why it matters**: If dark matter is an ultralight wave-like field, its central cores and galaxy rotation curves could help rule particle masses in or out, so how multiple components change those limits matters for experiments and observations. The text does not say how large the effect is across real galaxies or how robust the constraints are beyond the cases studied.
- **Background needed**: - Ultralight dark matter (ULDM): hypothetical particles so light they behave like a wave spread over galactic scales, sometimes called "fuzzy" dark matter.
- Soliton: a stable, dense, smooth clump of wave-like matter that can sit at the centre of a galaxy.
- Multicomponent: more than one type of such particle present at once, each with its own mass or share of the total.
- Dynamical friction: a drag-like exchange of momentum that pulls heavier clumps toward each other, speeding up clustering.
- Diffusion: random jostling that spreads matter out and can slow the build-up of a soliton.
- Rotation curve: a plot of how fast stars orbit at each distance from a galaxy's centre; used to test dark matter models.
- Heavy cold dark matter: conventional dark matter made of particles that move slowly and act like tiny particles. · level: research-level

<details><summary>Original abstract</summary>

We study how the wave nature of multicomponent ultralight dark matter (ULDM) affects gravitational observables through soliton formation. Inter-species dynamical friction and diffusion have competing effects: friction accelerates soliton formation, while diffusion delays it. We verify both effects with numerical simulations. Using galaxy rotation-curve data, we show that the resulting constraints on multicomponent ULDM can differ substantially from those for a mixture of ULDM and heavy cold dark matter.

</details>

### [Swallowed by the Sun: Neutrino Signals from Dark Matter Absorption](https://arxiv.org/abs/2612.15658)
*Sulagna Bhattacharya (Tata Inst., Mumbai), Anupam Ray (Queen's University et al.* · `hep-ph` · arXiv:2612.15658v1 · relevance 0.19

- **In one sentence**: Proposes that dark matter particles crossing the solar interior can be absorbed by solar electrons (chi + e -> nu + e), yielding a mono-energetic neutrino line, and searches Super-Kamiokande and IceCube data for it, with cold neutron stars suggested as a complementary target.
- **In plain words**: Dark matter is thought to pass through the Sun, and this paper asks whether a dark matter particle can occasionally be swallowed by an electron inside the Sun, releasing a single neutrino with an energy set by the dark matter's mass. The authors looked for such a sharp neutrino signal coming from the Sun's direction in existing data from two neutrino detectors and found no statistically significant excess. That absence is used to set limits on how likely this absorption process is for masses from MeV to GeV.
- **Why it matters**: It offers a new way to search for dark matter in the sub-GeV range, where standard solar searches lose sensitivity, and the text claims it works even for dark matter that does not annihilate. The text also suggests future observations of cold neutron stars could add complementary sensitivity, but the strength of that claim rests on the paper's own projections, which this brief has not checked.
- **Background needed**: - Dark matter: invisible matter inferred from gravity; its particle nature is unknown.
- Neutrinos: nearly massless, weakly interacting particles produced in the Sun and detected by large underground or ice-based detectors.
- Mono-energetic line: a signal at one specific energy, which stands out clearly against background.
- Cross section: a measure of how likely an interaction is; limits on it are what the search delivers.
- Capture-annihilation: the standard idea that dark matter gets trapped in the Sun and destroys itself; this paper's mechanism does not need that.
- Evaporation threshold: below about 4 GeV, light dark matter tends to escape the Sun rather than be trapped, which is why conventional solar searches miss it.
- Super-Kamiokande and IceCube: neutrino observatories in Japan and Antarctica. · level: research-level

<details><summary>Original abstract</summary>

We introduce dark matter absorption on celestial bodies as a novel probe for dark matter detection. Dark matter particles from the Galactic halo, while transiting through the solar interior, can be absorbed by solar electrons via $\chi + e \to \nu + e$, producing a mono-energetic neutrino with energy set by the dark matter mass - a sharp spectral signature pointing directly at the Sun and detectable at terrestrial neutrino observatories. We search for this neutrino line with Super-Kamiokande and IceCube data and find no statistically significant excess from the solar direction, placing significant constraints on the dark matter absorption cross section across the MeV - GeV mass range. This absorption mechanism is notably distinct from the canonical solar capture-annihilation paradigm in two key respects: it produces a signal even for non-annihilating dark matter, and remains efficient well below the $\sim 4$ GeV evaporation threshold that renders conventional solar searches insensitive to sub-GeV candidates. We further demonstrate that future observations of cold neutron stars with next-generation telescopes provide strong and complementary sensitivity to this absorption mechanism, probing parameter space inaccessible to solar searches. Taken together, our results establish stellar absorption as a powerful new window to hunt for dark matter.

</details>

## Nuclear physics

### [Experimental Reevaluation of the 68.75 keV $\gamma$-Ray Energy in $^{73}$Ge and Recommended Nuclear Data Value](https://arxiv.org/abs/2612.16131)
*Ethan Todd, Valentin Fondement, Alexander Kavner et al.* · `nucl-ex` · arXiv:2612.16131v1 · relevance 0.11

- **In one sentence**: The paper remeasures the energy of the 68.75 keV gamma ray from the 7/2+ to 9/2+ transition in 73Ge with a CdZnTe detector, and recommends an updated nuclear data value of 68.7544 ± 0.0037 keV.
- **In plain words**: Germanium detectors are used to search for rare particle interactions, and their response to very low-energy nuclear bumps is being questioned. That response depends on an old reference number for a specific gamma ray emitted by germanium-73. The authors measured that gamma-ray energy again with a more modern detector and report a new recommended value.
- **Why it matters**: Recent measurements suggested germanium ionizes more strongly than expected at very low recoil energies, and that conclusion rests on this old reference value. A more careful value helps check whether the unexpected sensitivity is real, which matters for neutrino and dark matter experiments that use germanium. The text does not establish how large the effect on those conclusions would be.
- **Background needed**: - Nuclear recoil: a whole atomic nucleus knocked backward after being hit by a particle, here at about 255 eV energy.
- Ionization yield: the fraction of deposited energy that a detector converts into measurable electric charge.
- High-purity germanium (HPGe): a crystal detector widely used to detect radiation and in dark matter and neutrino searches.
- Gamma ray: high-energy light emitted when a nucleus drops from one energy state to a lower one; its energy is a known reference value in nuclear data tables.
- Nuclear data evaluation: the process of compiling and recommending agreed values for nuclear properties.
- CdZnTe: cadmium zinc telluride, a semiconductor radiation detector used here for the new measurement.
- Coherent elastic neutrino-nucleus scattering (CEvNS) and WIMP dark matter: rare-interaction processes that such detectors aim to observe. · level: research-level

<details><summary>Original abstract</summary>

Understanding the response of radiation detectors to nuclear recoils is crucial for coherent elastic neutrino-nucleus scattering measurements and dark matter direct detection experiments. Recent measurements of the response of high-purity germanium to 255 eV$_\mathrm{nr}$ nuclear recoils suggest a substantially higher-than-expected ionization yield in this low-energy regime. However, these results are directly dependent on a decades-old nuclear data value for the $\gamma$ ray corresponding to the $^{73}$Ge $7/2^+ \rightarrow 9/2^+$ transition. We remeasure the $\sim$68.75 keV $\gamma$ ray with a modern CdZnTe detector to avoid systematic effects that may have affected past reported measurements. We find a value of $68.7523 \pm 0.0144$ keV and ultimately recommend a value of $68.7544 \pm 0.0037$ keV for future nuclear data evaluations. The result suggests that the higher-than-expected sensitivity of germanium to low-energy recoils may be genuine and motivates future systematic studies of detector sensitivity to neutrinos and WIMP dark matter.

</details>

### [Sampling correlated nucleons in $^{16}$O with flow matching generative model](https://arxiv.org/abs/2612.16201)
*Jia-Nan Lu, Yu-Jing Huang, Long-Gang Pang et al.* · `nucl-th` · arXiv:2612.16201v1 · relevance 0.10

- **In one sentence**: The paper benchmarks normalizing flows, diffusion models, and Transformer-based flow matching for generating correlated nucleon positions in oxygen-16, using a Monte Carlo sampler built from two- and three-body correlations of VMC-based ab initio configurations.
- **In plain words**: The paper asks whether modern AI generators can produce realistic arrangements of protons and neutrons inside an oxygen-16 nucleus. These arrangements matter because they set the lumpy shape of nuclei that collide at high energy. The authors report that common generators struggle with the close-range links between nucleons, while a Transformer-based flow-matching model handles them better and samples nucleon positions about 32 times faster.
- **Why it matters**: Faster and more faithful sampling of nuclear shapes could make Monte Carlo simulations of heavy-ion collisions and the Bayesian comparisons built on them cheaper to run. The text does not show how much this changes final physics results, so the practical impact is still an open question.
- **Background needed**: - Atomic nucleus: a dense cluster of protons and neutrons (nucleons); oxygen-16 has 16 of them.
- Ab initio calculation: a first-principles simulation starting from the forces between nucleons, here using variational Monte Carlo (VMC) to produce sample configurations.
- Correlations: nucleons are not placed independently; the position of one depends on its neighbours, especially at short range (two- and three-body correlations).
- Monte Carlo sampling: generating many random configurations to estimate averages; the cost of producing them is the bottleneck.
- Generative models: neural networks that learn a distribution from examples and produce new samples. Normalizing flows, diffusion models and flow matching are three families; Transformers use an attention mechanism that relates all parts of the input to each other.
- Heavy-ion collisions: experiments that smash nuclei together; the initial overlap geometry is set by nucleon positions.
- Bayesian analysis: inferring model parameters by comparing simulations with data. · level: research-level

<details><summary>Original abstract</summary>

Correlated nucleon configurations are needed to describe the fluctuating geometry of nuclear collisions. Generative models have demonstrated potential in accelerating Monte Carlo sampling for physical simulations, yet their capability to handle strongly correlated point cloud data, such as atomic nuclei structures, remains unclear, which directly affects their reliability in nuclear physics simulations. Taking the oxygen-16 nucleus as an example, this paper systematically evaluates the performance of generative models-including normalizing flows, diffusion models, and flow matching(FM)-in learning nuclear structures. To construct suitable training data, we developed a Monte Carlo sampler that extracts and reproduces the two- and three-body correlation structures of VMC-based ab initio configurations. By analyzing the single-nucleon distributions, two-nucleon relative-distance densities, and three-nucleon midpoint densities, we find that conventional models face difficulties in precisely reproducing short-range correlations among nucleons. In contrast, Transformer-based flow-matching models are able to effectively capture the underlying patterns of nucleon correlations. The study indicates that the choice of neural network architecture is crucial: the attention mechanism in Transformers provides a key pathway for modeling two-body and three-body correlations. Using the optimized generative model, we achieved a sampling speed improvement of approximately 32 times for nucleon positions. This offers a more efficient solution for Monte Carlo simulations of high-energy nuclear collisions and holds promise for advancing subsequent Bayesian analysis and refined quantitative estimation.

</details>

## Quantum information and computing

### [Optimizing Quantum Error Correction Codes for Biased Noise with Spatial Non-Uniformity and Correlations](https://arxiv.org/abs/2612.16200)
*Remmy Zen, Giacomo Pantaleoni, Omprakash Chandra et al.* · `quant-ph` · arXiv:2612.16200v1 · relevance 0.14

- **In one sentence**: The paper presents a framework for tailoring quantum error correction codes (surface, color, and bivariate bicycle codes) to biased, spatially non-uniform, and correlated noise, using patch Clifford deformation, global Clifford deformation, and direct code search, in both code-capacity and circuit-level settings.
- **In plain words**: Quantum computers store information in fragile physical bits that make errors, and protective "error-correcting codes" are usually tested assuming errors are random and even everywhere. This paper asks what happens when real hardware has errors that lean toward one type, differ from place to place, and are linked between bits. The authors adjust the codes to fit a measured error profile and report that a cheap adjustment to a small repeating patch already gives a large improvement.
- **Why it matters**: Quantum error correction is a central bottleneck for useful quantum computers, so a low-cost way to match codes to a device's actual noise could matter for experiments. The text reports gains (up to 30–90 times on the largest codes studied under strong bias) but these are simulation results on the tested codes and noise models, so how far they carry to real hardware is not established here.
- **Background needed**: - Qubit: a quantum bit, the basic unit of quantum information, which is easily disturbed.
- Quantum error correction (QEC): spreading one logical bit of information over many physical qubits so errors can be detected and fixed.
- Code: the specific pattern of how qubits are linked and checked.
- Pauli error: the basic kinds of qubit error (bit flip, phase flip, and both); "biased" noise means one kind dominates.
- Code capacity vs. circuit-level noise: idealized errors on stored qubits versus errors during the actual gate operations that run the code.
- Clifford deformation: a structured rewiring of a code's checks that keeps it a valid code while changing how it responds to noise.
- Logical error rate: how often the protected information is still corrupted after correction. · level: research-level

<details><summary>Original abstract</summary>

Quantum error correction (QEC) codes are often designed and evaluated using independent and identically distributed noise. In physical devices, however, the noise is often biased toward one Pauli error, varies across the device, and can be correlated between qubits. We introduce a framework that tailors QEC codes to such noise in both the code-capacity and circuit-level settings. It combines three approaches of increasing cost: patch Clifford deformation, which optimizes a small repeating unit of qubits; global Clifford deformation; and direct code search. We test our framework on the surface, color, and bivariate bicycle codes. First, we find that the optimization needs an accurate model of the target noise. Deformations optimized in the code-capacity setting transfer poorly to the circuit-level setting, the code size matters, and the bias strength need not be known exactly but should not be underestimated. Second, the more costly approaches can give larger gains, but the cheapest one still gives a large gain. Direct code search often finds the best small codes, while patch deformation comes close to global deformation with a search space that does not grow with the code size. The patch improves the logical performance of the largest codes we study by 30-90$\times$ under strong bias. These results suggest that tailoring codes to a characterized device, at least with a patch, is a low-cost way to improve QEC experiments.

</details>

### [A simple route to Heisenberg-limited sensing beyond weak static signals](https://arxiv.org/abs/2612.16230)
*Anjun Chu, Martin Koppenh\"{o}fer, Aashish A. Clerk* · `quant-ph` · arXiv:2612.16230v1 · relevance 0.14

- **In one sentence**: A proposal for continuous quantum sensing in which cavity-based dissipative spin squeezing and signal acquisition happen simultaneously, with information read out by homodyne monitoring of emitted light, targeting quasi-static and weak broadband time-dependent signals.
- **In plain words**: The paper asks whether a quantum sensor can be used to measure a signal while it is also being put into a useful quantum state, rather than preparing the state first and measuring afterwards. The authors propose such a scheme based on a cloud of atomic spins in an optical cavity, where light leaking out is continuously recorded. According to the abstract, this approach can estimate slowly varying signals over a wide range and also track weak, rapidly changing waveforms, with sensitivity described as near the Heisenberg limit (the best precision quantum physics allows).
- **Why it matters**: Most quantum-enhanced sensors are limited to small, fixed signals, so combining squeezing with sensing in one step could widen their use to larger and time-varying signals. The abstract is a proposal and gives no experimental demonstration or practical error budget, so how well it works outside theory is unclear.
- **Background needed**: - Spin squeezing: arranging many atomic spins so that the uncertainty in one measurement is reduced below the usual limit, at the cost of increasing it in a complementary one.
- Heisenberg limit: the best achievable precision for estimating a parameter given a fixed resource, scaling as 1/N rather than the classical 1/sqrt(N).
- Dissipative squeezing: using controlled loss (light leaking from a cavity) to drive the spins into a squeezed steady state, instead of coherent pulses.
- Homodyne measurement: mixing the emitted light with a reference beam to read out one quadrature of its field continuously.
- Quasi-static vs. time-dependent signals: slowly drifting parameters versus waveforms that change over time.
- Steady state: the long-run stable condition a driven, lossy system settles into. · level: research-level

<details><summary>Original abstract</summary>

Spin squeezing is a powerful resource for quantum-enhanced metrology, but its high sensitivity to small, static signals is usually viewed as incompatible with more general sensing tasks involving a large dynamic range, or truly broadband, time-dependent signals. Here we propose a continuous sensing protocol that extends cavity-based dissipative spin squeezing to address these more challenging regimes. Rather than the usual approach of separating squeezed-state preparation from signal interrogation, we combine these steps: signal acquisition and dissipative squeezing occur simultaneously. Information is extracted through continuous monitoring of the emitted light via a simple homodyne measurement. For quasi-static signals, our scheme produces a family of parameter-dependent spin-squeezed steady states, enabling quantum-enhanced estimation over an extended dynamic range with sensitivity near the $\pi$-corrected Heisenberg limit. For weak time-dependent signals, the same sensing framework provides broadband quantum-enhanced sensitivity for waveform estimation with Heisenberg scaling. Our results establish dissipative spin squeezing as a dynamical sensing resource rather than solely a state-preparation tool, providing a unified approach to continuous quantum sensing beyond local estimation of static parameters.

</details>

## Optics and atomic physics

### [Tunable Optical Forces in Anisotropic ENZ Pore Metamaterials](https://arxiv.org/abs/2612.15744)
*Atefeh Habibpourmoghadam, Bharan Jac Benny, Thomas Herzog et al.* · `physics.optics` · arXiv:2612.15744v1 · relevance 0.13

- **In one sentence**: A numerical study proposing porous indium-tin-oxide (ITO) metamaterials, operating near and away from their epsilon-near-zero regime, as tunable platforms for optical forces on dielectric nanoparticles, with a tungsten underlayer used to adjust trap stiffness and loss in the near-IR.
- **In plain words**: This paper looks at using light to push and pull tiny particles, such as nanoparticles, held near a patterned surface full of nanoscale pores. The authors report that the pore structure creates cavity-like light modes that can switch the force between pulling particles in and pushing them away, with the effect depending on the light's wavelength, polarization, and angle. They also say that adding a tungsten layer under the surface changes how strongly the trap holds particles and how much light is lost.
- **Why it matters**: Light-based trapping of nanoscale objects is useful for sorting and handling particles and molecules, so a way to switch these forces by changing the illumination or the surface design could matter for nanoscale manipulation. The text is an abstract with calculations only, so its practical reach beyond simulation is not established here.
- **Background needed**: - Epsilon-near-zero (ENZ) material: a material whose electrical permittivity (how it responds to electric fields) is close to zero at a certain wavelength, which strongly concentrates light.
- Metamaterial: an engineered structure whose behaviour comes from its nanoscale pattern rather than its chemistry.
- Optical force: the push or pull that light exerts on a small object; attractive means pulling toward the surface, repulsive means pushing away.
- Plasmon: a collective oscillation of electrons at a material's surface, excited by light.
- Maxwell stress tensor: a standard calculation method for finding the net force from electromagnetic fields on an object.
- Trap stiffness: how strongly a light trap holds an object in place.
- Near-IR: infrared light just beyond visible red, roughly 0.7 to 2 micrometres. · level: research-level

<details><summary>Original abstract</summary>

Porous epsilon near zero (ENZ) metamaterials can act as light-driven sieves by trapping or repelling nanoparticles and selective molecules at the nanoscale range. Here, we present novel platforms to actively control optical forces acting on dielectric nanoparticles founded on ITO pore-based metamaterials operating in and out of their ENZ regime. In contrast to flat ENZ substrates, where optical levitation is primarily governed by optical field confinement between a nanoparticle and substrate, the porous nanostructures support formation of plasmon-modulated cavity modes as a function of incident beam properties. These modes strongly modify the optical force landscape inside and above the pores and enable tunable transitions between attractive and repulsive force regimes, while illumination wavelength, polarization, and incidence angle tune the location and stability of optical traps. Using Maxwell stress tensor calculations, we analyze the influence of the structural composition and anisotropy of the introduced metamaterial on the electrodynamic behaviour of dielectric nanoparticles. Introducing a tungsten underlayer in the substrate further modifies the balance between field confinement and optical loss, leading to modulation of trap stiffness, stability, and spectral conditions for effective force switching and tuning in the near-IR. These results establish a new design principle for optically controlled metamaterials capable of effectively reshaping the force landscape both inside and above pore structures.

</details>

### [Low-noise erbium-doped NALM fiber laser with dispersion wedges for precision applications](https://arxiv.org/abs/2612.16615)
*N. A. Koliada (Institute of Laser Physics SB RAS, Novosibirsk, Russia et al.* · `physics.optics` · arXiv:2612.16615v1 · relevance 0.12

- **In one sentence**: A figure-9 erbium-doped fiber laser mode-locked by a nonlinear amplifying loop mirror is studied across three net cavity dispersion settings, reporting ~90 dB intermode beat-note SNR at near-zero dispersion and intracavity dispersion wedges used to tune pulse duration (200 to 110 fs) and spectral width (25 to 40 nm).
- **In plain words**: This paper describes a compact pulsed laser built from erbium-doped optical fiber, the same kind of glass fiber used in telecom amplifiers. The authors tuned how light's colours travel through the laser's fiber loop and measured how clean the pulse train is. They report very low intrinsic noise in one configuration and show that adding dispersion wedges can make the pulses shorter and the spectrum wider while the repetition rate and average power stay about the same.
- **Why it matters**: A laser whose pulse train is very quiet and whose pulse length and spectrum can be adjusted without losing stable self-starting operation may suit precision metrology, microwave photonics, and spectroscopy, as the authors suggest. The text does not test any of these applications, so these links are the authors' proposals rather than demonstrated results.
- **Background needed**: - Mode-locked laser: a laser that emits a train of very short light pulses, evenly spaced in time, at a fixed repetition rate.
- Erbium-doped fiber: glass optical fiber doped with the element erbium, which amplifies light near 1550 nm (the telecom band).
- Nonlinear amplifying loop mirror (NALM): a fiber loop whose behaviour depends on light intensity; it acts as a switch that favours short pulses and starts mode-locking.
- Net cavity dispersion: the total amount by which different colours of light travel at different speeds around one laser loop; it controls pulse length and shape. "Normal" dispersion refers to one sign of this effect.
- Intermode beat-note SNR: a measure of how clean the laser's repetition-rate signal is, read on a spectrum analyzer; higher dB means less noise. Resolution bandwidth (RBW) is the frequency window used for that reading.
- Dispersion wedge: an optical element whose thickness varies, used to adjust dispersion in a controlled way.
- Femtosecond (fs) and picosecond (ps): time units of 10^-15 s and 10^-12 s. · level: research-level

<details><summary>Original abstract</summary>

In this work, we propose and experimentally investigate a low-noise figure-9 erbium-doped fiber laser mode-locked via a nonlinear amplifying loop mirror (NALM). We studied the effect of the net cavity dispersion (NCD) on the laser output characteristics. Cavity configurations with NCD values near zero, 0.18 ps^2, and 1.9 ps^2 were realized. At near-zero NCD, a record intermode beat-note signal-to-noise ratio (SNR) of approximately 90 dB was achieved at a 10 kHz resolution bandwidth (RBW), indicating an extremely low level of intrinsic laser noise. To the best of our knowledge, this is the first study of an erbium-doped NALM fiber laser operating at a pulse repetition rate exceeding 50 MHz with a normal NCD greater than 0.18 ps^2, as well as the first demonstration of such a laser with a record-high normal NCD of 1.9 ps^2. In all cases, stable self-starting mode-locking was observed upon increasing the pump laser diode power. Furthermore, intracavity dispersion wedges (DW) were applied for the first time to control the NCD in such lasers, compressing the pulse duration from 200 fs to 110 fs and broadening the optical spectrum from 25 nm to 40 nm while maintaining the pulse repetition rate and average output power. Thus, the laser parameters can be flexibly tailored to specific applications without compromising self-starting mode-locking or output quality. Owing to these capabilities, the developed laser can advance precision optical metrology, microwave photonics, high-resolution spectroscopy, optical remote sensing, and precision navigation and communication systems.

</details>

## Fluids and plasma

### [Influence of polymers on coherent vortices in 2d turbulence](https://arxiv.org/abs/2612.16643)
*G. A. Costanzo, I. V. Kolokolov, V. V. Lebedev* · `physics.flu-dyn` · arXiv:2612.16643v1 · relevance 0.11

- **In one sentence**: A theoretical study of how dilute polymer additives modify the stress tensor and damp the coherent central vortex produced by the inverse energy cascade in 2D turbulence, below the coil-stretch transition.
- **In plain words**: This paper looks at what happens when long polymer molecules are dissolved in a thin layer of swirling fluid that behaves as two-dimensional turbulence. The large, organized vortex that forms in such flows can be weakened by the polymers. The authors calculate the first-order effect of the polymers on this vortex and find that it adds extra damping, which is strongest toward the vortex center.
- **Why it matters**: Polymer additives are known to alter turbulence, and the authors show a specific mechanism by which a large coherent vortex can be slowed in its core. The text is limited to theory and does not report experiments or numerical tests, so its practical reach is uncertain.
- **Background needed**: - Two-dimensional turbulence: chaotic flow confined to a plane, such as a thin soap film or a shallow layer of fluid.
- Inverse cascade: energy moves from small swirls to larger ones, which can form a big coherent vortex.
- Coherent vortex: a large, organized rotating structure that persists within the turbulent flow.
- Polymers in flow: long chain molecules added in small amounts that stretch and store elastic stress, feeding back on the flow.
- Stress tensor: a mathematical object describing internal forces in a fluid; here the polymer part of it.
- Coil-stretch transition: the point where a polymer chain, coiled up, suddenly unfolds under strong flow; the paper works below this threshold.
- Bottom friction and viscosity: two dissipation mechanisms (drag from a floor, and internal fluid friction) that drain energy from the flow. · level: research-level

<details><summary>Original abstract</summary>

We investigate theoretically the influence of polymers on the profile of a coherent vortex generated by the inverse cascade in two-dimensional turbulence. Using analytical calculations, we determine the first contribution to the polymer stress tensor below the coil-stretch transition within the coherent vortex. This contribution leads to an additional damping of the coherent vortex. We demonstrate that for two different cases of domination, either bottom friction or viscosity, the damping grows towards the center of the vortex, suppressing the coherent velocity in the central part of the vortex.

</details>

### [Benchmarking of Quantum Linear System Algorithms for Computational Fluid Dynamics in Aerospace Engineering](https://arxiv.org/abs/2612.16714)
*Mohammad Alhawwary, Andrew Gallo, Ishan Gore et al.* · `quant-ph` · arXiv:2612.16714v1 · relevance 0.11

- **In one sentence**: This paper benchmarks two quantum linear-system algorithms, HHL and the QPE-optimized LuGo, inside a hybrid quantum-classical Newton solver for the 1D Euler equations of supersonic nozzle flow, on ideal statevector and finite-shot simulators.
- **In plain words**: Engineers want faster computer simulations of airflow, and quantum computers have been proposed as one possible accelerator. This paper tests two quantum methods for the core linear-algebra step of such a simulation, using a simple one-dimensional supersonic nozzle flow as the test case, and runs them on simulators rather than real quantum hardware.
- **Why it matters**: It gives a concrete, reproducible yardstick for whether quantum linear solvers could help industrial fluid simulation, and it reports that the optimized method's circuits are still too deep for current hardware. The text only covers a 1D test case on simulators, so its relevance to realistic three-dimensional turbulent flows is not shown here.
- **Background needed**: - CFD (computational fluid dynamics): computer simulation of how fluids such as air flow.
- Euler equations: a simplified set of flow equations that ignore viscosity; used here for supersonic (faster-than-sound) flow.
- Newton loop: an iterative method that repeatedly solves a large linear system until the nonlinear equations converge.
- Linear system solver: the step that finds unknowns satisfying a set of linear equations; the main cost in many simulations.
- HHL algorithm: a quantum method for solving linear systems, with a claimed exponential speed-up under strict conditions.
- QPE (quantum phase estimation): a quantum subroutine used inside HHL; LuGo is an optimized version of it.
- Condition number: a measure of how sensitive a linear system is to errors; large values make the problem harder.
- CFL number: a stability parameter controlling the time-step size in simulations.
- Statevector vs. finite-shot simulators: ideal noise-free simulation versus simulation with a limited number of measurements (shots), which adds statistical error.
- NISQ: "noisy intermediate-scale quantum", the current era of small, error-prone quantum computers. · level: research-level

<details><summary>Original abstract</summary>

Quantum computing for computational fluid dynamics (CFD) has become an active research topic due to its potential to accelerate CFD simulations, especially of high-Reynolds-number (Re) turbulent flows that remain intractable classically. In particular, quantum linear system algorithms (QLSAs) have been projected to offer an exponential speed-up in comparison to linear or polynomial scaling for classical solvers. In this work, we benchmark QLSAs within a hybrid quantum classical CFD workflow in which the linear system arising from the implicit discretization of the Euler equations is solved at every iteration of a nonlinear (Newton) loop, with the goal of establishing a credible and reproducible benchmark of industrial utility. Two algorithms are considered: the canonical Harrow Hassidim Lloyd (HHL) algorithm and LuGo, an optimized quantum phase estimation (QPE) implementation that reduces the cost of constructing the QPE block of HHL. The benchmark is the supersonic flow in a 1D divergent nozzle, solved on ideal statevector and finite-shot simulators. HHL reproduces the classical solution, but about 100k shots are needed to reach 2% relative error, and the matrix condition number, which grows with the CFL number, governs circuit cost, accuracy, and trial-to-trial variability. LuGo delivers 28-56x end-to-end speed-ups over baseline HHL with no loss of accuracy or fidelity, and a structured rewrite of its QPE circuit reduces the depth by about another order of magnitude, yet the resulting circuits remain too deep for current quantum hardware. We also discuss how the evolving quantum software stack affects benchmark reproducibility and identify key improvements required before QLSAs can accelerate industrial CFD in the noisy intermediate-scale quantum (NISQ) era.

</details>

## Biological physics

### [Active thermofluidic transport driven by living microswimmers](https://arxiv.org/abs/2612.17251)
*Nilanjan Mondal, Soumitree Mishra, Anupam Sengupta* · `physics.bio-ph` · arXiv:2612.17251v1 · relevance 0.10

- **In one sentence**: A numerical study using a finite volume model with a first-moment closure of the Fokker-Planck equation shows how collective swimming of microorganisms (bioconvection) can alter heat transfer in thermally driven flows across different temperature gradients and confinements.
- **In plain words**: Some tiny swimming microbes, when they crowd together, can stir the liquid they live in by creating their own currents. This paper uses computer simulations, based on experimental data, to ask whether those currents can help move heat through a fluid. The authors report that, across the conditions they tested, this microbial stirring raised the average heat transfer by up to 31% and the local heat transfer in rising-flow regions by up to 60%, compared with the same setup without microbes.
- **Why it matters**: It suggests living swimmers could be a new, self-powered way to improve mixing and cooling at small scales, which may matter for sustainable thermal management. The text is a simulation study, so the gains are model predictions and would need experimental confirmation before any practical use is claimed.
- **Background needed**: - Bioconvection: swimming microorganisms that tend to gather or align can drive fluid motion on their own, similar to how warm fluid rises in a heated pot.
- Thermal (natural) convention: fluid moves because warmer, lighter parts rise and cooler parts sink.
- Rayleigh number: a dimensionless number that indicates how strongly buoyancy-driven flow is expected; here there are two versions, one for heat and one for microbes.
- Nusselt number: a measure of how much heat is transferred by fluid motion compared with conduction alone; higher means better heat transfer.
- Finite volume model: a standard numerical method that divides a space into small cells and solves the flow and heat equations in each.
- Fokker-Planck equation: a statistical equation describing how the swimming directions of many microbes spread and change over time; a first-moment closure is a simplification that tracks only the average orientation. · level: research-level

<details><summary>Original abstract</summary>

Self-propelled particles are increasingly being explored for mixing and thermal management, yet the potential of living microswimmers to enhance heat transfer through collective motion remains largely unexplored. Bioconvection, a phenomenon in which swimming microorganisms collectively generate fluid flows, offers an interesting route to explore active thermal transport. Here, using numerical modelling based on experimental data, we investigate how bioconvection develops and influences heat transfer under different thermal conditions. We develop a finite volume model that accounts for microbial reorientation dynamics through a first-moment closure of the Fokker-Planck equation. We identify the swimming conditions that favour stable bioconvective flows and investigate how their interaction with thermally driven flows influences fluid mixing and temperature redistribution across different temperature gradients and confinement. Over a range of thermal and bioconvective Rayleigh numbers, bioconvection enhances spatially averaged heat transfer by up to 31%, while local Nusselt numbers increase by up to 60% within upwelling regions compared with bioconvection-free systems. Our findings reveal how collective microbial swimming can enhance thermal transport, demonstrating a promising avenue in exploring living microswimmers as active thermofluidic agents for sustainable thermal management applications.

</details>

### [Massively Parallel Simulation of Peptide Interactions](https://arxiv.org/abs/2612.17267)
*Charlie B. Tan, Sebastian Pujalte Ojeda, Alex Abrudan et al.* · `q-bio.BM` · arXiv:2612.17267v1 · relevance 0.04

- **In one sentence**: The paper presents Replix, a GPU-based replica exchange molecular dynamics code that runs many distinct peptide systems concurrently, and ReplixDB, a dataset of about 278,000 all-atom implicit-solvent simulations of peptide chains and dimers.
- **In plain words**: Scientists want to know how a short chain of amino acids (a peptide) folds and sticks to other chains, but detailed computer simulations of these are expensive, so existing collections have mostly covered single short chains. This work builds a faster simulation tool and uses it to produce a large public dataset of peptide simulations, including pairs of chains and some single-residue swaps. The authors also ran a subset of cases with two different force fields (the sets of rules that describe how atoms attract and repel) and report that the two gave substantially different predictions of how compact chains were and how strongly they associated.</plain>
<parameter name="why">A large, openly available set of detailed peptide simulations could be useful for training and testing machine-learning methods that predict structure and interactions from sequence, which is a stated aim of the authors. The reported cost reduction (an estimated 93%) is their own estimate, and the force-field disagreement is a useful caution about how much the simulation rules themselves shape the results.</why>
<parameter name="background">- Peptide: a short chain of amino acids, here 1 to 20 residues long.
- Molecular dynamics: computer simulation of how atoms move over time under physical forces.
- All-atom, implicit-solvent: every atom is modeled, but water is approximated as a continuous background rather than simulated molecule by molecule.
- Replica exchange: running several copies at different temperatures and swapping them so the simulation explores shapes more thoroughly.
- GPU (graphics processing unit): chip type well suited to running many calculations in parallel.
- Force field: the set of mathematical rules describing atomic interactions; different choices can give different results.
- Dimer: two peptide chains interacting with each other.
- Point mutant: a version of a sequence with one amino acid changed.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Large-scale simulation datasets offer insight into the relationship between peptide sequence, conformation, and interaction. However, computational cost has largely limited existing all-atom peptide datasets to short, isolated chains. Here we introduce Replix, an implementation of replica exchange molecular dynamics that enables concurrent simulation of many distinct molecular systems on graphics processing units. Using Replix, we generate ReplixDB, a dataset of 277,886 all-atom implicit-solvent simulations of 233,179 systems, including 127,340 dimers, at an estimated 93% lower cost than equivalent simulations with OpenMM / OpenMMTools. Chains range from 1 to 20 residues in length, with dimers covering all length pairings. The dataset spans naturally occurring sequences and sparsely populated regions of sequence space, and includes 28,344 point mutants. To probe sensitivity to the choice of force field, we simulate 19% of the systems with two force fields, finding substantial differences in predicted chain compaction and intermolecular association. Replix and ReplixDB are openly available and provide a basis for developing physics-based and machine-learning methods to predict peptide conformations and interactions from sequence.

</details>

## Climate, atmosphere and Earth

### [Ensemble Mean vs. Multiple Climates in Earth System Models: A Proof of Concept Based on the El Ni\~no-Southern Oscillation](https://arxiv.org/abs/2612.16966)
*Dmitry Mukhin, Semyon Safonov* · `physics.ao-ph` · arXiv:2612.16966v1 · relevance 0.14

- **In one sentence**: Proposes a nonlinear, network-based way to group Earth System Model ensemble members into distinct "multiple climates" using a geometric similarity of dominant dynamical modes and spectral modularity, demonstrated as a proof of concept on ENSO with MMLEA2 experiments.
- **In plain words**: Climate models are run many times, and their results are usually averaged to give one projection. This paper argues that averaging can blur real differences, because the models may settle into several different stable climate states. The authors group the model runs into clusters by how similar their dominant patterns are, and test this on El Niño-Southern Oscillation (ENSO), the recurring warm and cool swings in the Pacific.
- **Why it matters**: If the approach holds up, it could change how future ENSO projections are read, since averaging might hide distinct climate states and understate observed changes. The text is a proof of concept on one phenomenon, so its broader reliability and the claimed reduction in projection uncertainty are not yet shown in this text.
- **Background needed**: - Earth System Models (ESMs): computer models of the climate, run many times as an "ensemble" with small starting differences.
- Multi-model mean: the average across different models, often used for future projections.
- Internal variability vs. forced change: natural fluctuations versus changes driven by external factors such as greenhouse gases.
- Nonlinearity: when effects do not add up proportionally, so averages can mislead.
- Metastable regimes: climate states that persist for a while but can shift to another state.
- ENSO: a Pacific climate oscillation with a typical period of a few years; its period (dominant periodicity) can shift between model clusters.
- Network modularity: a graph-splitting measure that groups nodes (here, model runs) into densely connected clusters.
- Power spectrum and skewness: tools describing how much variation occurs at each timescale and how lopsided the distribution of values is. · level: research-level

<details><summary>Original abstract</summary>

Traditional analysis of Earth System Model (ESM) ensembles relies on a linear decomposition of dynamics into forced and internal components, often using the multi-model mean to project future climate changes. However, this approach overlooks the fundamentally nonlinear nature of the climate system and the hypothesis that models can generate heterogeneous metastable regimes (``multiple climates''). Focusing solely on the ensemble mean obscures the underlying physics and underestimates the amplitude of observed climate changes. In this paper, we propose a nonlinear paradigm for ESM ensemble analysis. We introduce a variance-weighted geometric similarity measure between individual climate realizations, based on intersecting phase subspaces of dominant dynamical modes. Using this metric alongside Newman's spectral modularity maximization, we represent the multi-model ensemble as a network graph and partition it into clusters corresponding to distinct climates. As a proof of concept, we apply this method to the El Ni\~no-Southern Oscillation (ENSO) using MMLEA2 experiments. We demonstrate that the identified clusters transcend individual model boundaries and exhibit unique dynamical properties, revealing significant differences in power spectra (e.g., shifts in dominant periodicities from $\sim$3.5 to 5 years) and statistical skewness. Classifying historical reanalysis observations by evaluating their specific contribution to network modularity allows us to match the real world with a specific generated climate without disrupting the network topology. This approach avoids the physical distortions inherent to linear averaging and may significantly reduce the uncertainty of future ENSO projections.

</details>

### [Spatial Bayesian Quantile Regression for Post-Processing Decadal Climate Forecasts of Extremes](https://arxiv.org/abs/2612.16631)
*Philipp Ertz, Petra Friederichs* · `physics.ao-ph` · arXiv:2612.16631v1 · relevance 0.14

- **In one sentence**: A spatially adaptive Bayesian hierarchical quantile regression model that post-processes decadal climate hindcasts of daily maximum temperature, pooling information across grid cells via 2D Gaussian random fields to calibrate extremes up to the 99th percentile.
- **In plain words**: Climate models that forecast conditions several years ahead tend to drift toward their own typical climate, so their raw predictions are biased. This paper presents a statistical correction method, tested on daily maximum temperatures from the German Weather Service's decadal forecast system compared against the ERA5 reanalysis, that adjusts the whole range of values including rare hot extremes. The authors report that the method significantly improves reliability of the forecasts, including extremes up to the 99th percentile.
- **Why it matters**: Decision-makers in farming and forestry have asked for forecasts of extreme events over the next decade, and the text reports that correcting the tails separately from the average is needed. Beyond the reported test on German temperature data, the text does not say how broadly the method generalises to other variables or regions.
- **Background needed**: - Decadal prediction: forecasts of the climate averaged over roughly the next 1 to 10 years, starting from observed conditions.
- Model drift: over time, a forecast model's output slides toward its own internal climate, creating systematic bias that must be corrected.
- Post-processing: statistically adjusting raw model output using past forecasts (hindcasts) and observations so it matches reality.
- Quantile regression: a method that models specific percentiles (e.g., the 99th, meaning a value exceeded only 1% of the time) rather than just the average.
- Bayesian hierarchical model: a model that shares information across related parts of the data (here, neighbouring grid cells) so that rare cases are estimated more stably.
- Gaussian random field: a smoothly varying spatial pattern used to tie together the model coefficients across the map.
- ERA5: a widely used reanalysis dataset that blends observations with a model to give a best-estimate history of the atmosphere. · level: research-level

<details><summary>Original abstract</summary>

Decadal climate prediction is a key source of near-term information for climate sensitive sectors such as agriculture and forestry. But numerical climate models drift to their own model climate. This drift introduces biases that need to be corrected with statistical post-processing to provide reliable forecasts products. Decision-makers expressed a particular demand for forecasts of climate variability and extreme events. Since the model drift for extremes may differ from the mean drift, flexible post-processing models for the full distribution of a variable, including tail properties, are necessary. We propose a spatially adaptive Bayesian hierarchical quantile regression model for the calibration of extreme events and non-Gaussian variables. To be able to calibrate extreme quantiles, we pool data in space by modeling the coefficients as 2-dimensional Gaussian random fields. This hierarchical approach enables information sharing across grid cells and makes better use of the information from the prediction system while avoiding overfitting. Compared to independent calibration at each grid cell, the model estimation and spatial consistency are improved. This research is conduct within the German Government (BMFTR) funded project Coming Decade. We train the model on daily maximum temperature hindcasts from the operational decadal prediction system at the German Weather Service (DWD) against ERA5 reanalysis data. The spatial post-processing approach significantly improves the reliability of decadal forecast products, including extremes up to the 99th percentile. This contributes to better decision making for climate-sensitive stakeholders.

</details>

## Cosmology

### [Can peculiar flows drive apparent phantom dark energy?](https://arxiv.org/abs/2612.15859)
*Orlando Luongo, Marco Muccino* · `astro-ph.CO` · arXiv:2612.15859v1 · relevance 0.15

- **In one sentence**: The paper tests whether peculiar (local, non-Hubble) motions of matter, reconstructed jointly with the matter density contrast via Gaussian process and Bézier fits to DESI, cosmic chronometer, SH0ES, Cosmicflows-4 and K-band data, can mimic the Hubble tension and an apparent phantom dark energy equation of state, and explores a thermodynamic energy-conversion picture for the latter.
- **In plain words**: Astronomers measure the universe's expansion rate in different ways and get slightly different answers, and recent data hint that dark energy may behave oddly. This paper asks whether the local pull of nearby matter moving around, rather than new physics, could explain part of that. The authors reconstruct the expansion and local motions from several datasets and find a narrow bump in the expansion residual near redshift 0.1, plus a reduced local "jerk" (a measure of how the expansion is speeding up or slowing down).
- **Why it matters**: If local flows can account for part of the expansion anomalies, that bears directly on the Hubble tension and on whether dark energy is evolving. The text does not show that peculiar motions resolve either problem: the authors state the proposed conversion does not independently alleviate the Hubble tension, and they only say the results suggest peculiar motions "may contribute".
- **Background needed**: - Hubble constant (H0): the present expansion rate of the universe; local measurements and early-universe inferences disagree (the "Hubble tension").
- Lambda-CDM: the standard model of cosmology, with dark energy as a cosmological constant and cold dark matter.
- Equation of state (w): the ratio of dark energy pressure to density; w = -1 corresponds to a constant vacuum-like component; "phantom" means w below -1, and "crossing the phantom divide" means w moves across that value.
- Peculiar velocity: the motion of galaxies relative to the smooth Hubble flow, caused by nearby mass concentrations.
- Deceleration parameter and jerk: derivatives of the scale factor describing whether expansion is slowing down and how that rate changes; "cosmographic" means model-independent expansion description.
- Baryon acoustic oscillations (BAO), cosmic chronometers, redshift (z): standard distance and age tracers used to map expansion history.
- Gaussian process regression and Bézier interpolation: smoothing methods used to reconstruct functions from noisy data.
- Linear perturbation theory: small-amplitude approximation for density and velocity fluctuations. · level: research-level

<details><summary>Original abstract</summary>

We investigate whether the Hubble tension and the departures from the $\Lambda$CDM expansion history can be interpreted in terms of peculiar motions. Within linear perturbation theory, we relate the apparent variation in the Hubble constant $H_0$ to the matter density contrast and the radial peculiar velocity monopole and jointly reconstruct them by means of Gaussian process regression and B\'ezier interpolation, combining DESI baryonic acoustic oscillations, cosmic chronometers, the SH0ES local determination of $H_0$, Cosmicflows-4 radial velocities and K-band luminosity density measurements. Both reconstructions exhibit a narrow peak in the expansion residual at $z\simeq0.1$ and broader departures at intermediate redshifts. We derive the corresponding cosmographic corrections, finding that peculiar motions leave the present deceleration parameter almost unaltered while reducing the local jerk to $\simeq0.72$. Interpreting the reconstructed expansion within a homogeneous cosmological picture, we obtain an apparent dark energy equation of state that crosses the phantom divide several times. Thus, we explore a finite episode of energy conversion between a vacuum component and a relativistic dark fluid, showing that apparent phantom regimes can coexist with a physically nonphantom dark sector. We further discuss the thermodynamic interpretation of this process in terms of latent heat, entropy production and specific heat. Although the proposed conversion does not independently alleviate the Hubble tension, our results suggest that peculiar motions may contribute to the inferred departures from the standard cosmological model.

</details>

### [Total neutrino mass bounds and evidence for dynamical dark energy: dependence on parametrization and supernova sample](https://arxiv.org/abs/2612.16569)
*Sonej Alam, Md. Wali Hossain* · `astro-ph.CO` · arXiv:2612.16569v1 · relevance 0.14

- **In one sentence**: Compares how cosmological bounds on the total neutrino mass shift under three two-parameter dynamical dark energy equation-of-state parametrizations (CPL, PL, MPL) versus ΛCDM, using Planck 2018, DESI DR2 BAO, and three supernova compilations (Pantheon+, DESY5, Union3), and checks whether lower χ² translates into Bayesian evidence for dynamical dark energy.
- **In plain words**: The paper asks how much the total mass of neutrinos can be constrained from cosmological data, and whether that answer depends on the mathematical form chosen for how dark energy changes over time. The authors fit several dark-energy models to combined data from the cosmic microwave background, galaxy-clustering measurements, and supernova catalogues. They report that the neutrino mass limit does change with the chosen model, and that models with a better raw fit to the data are not always favoured once model complexity is accounted for.
- **Why it matters**: Neutrino mass limits and the question of whether dark energy evolves over time both feed into current debates about the standard cosmological model, so sensitivity of one to the other matters for interpreting results. The text does not establish how decisive these findings are; the evidence values for DESY5 and Union3 are described by the authors as inconclusive or weak.
- **Background needed**: - Standard model of cosmology (ΛCDM): the baseline model with a constant dark energy term (Λ) and cold dark matter.
- Dark energy equation of state w: a number describing the ratio of dark energy's pressure to its energy density; ΛCDM fixes w = -1.
- Parametrizations CPL, PL, MPL: simple formulas that let w vary with time using two free parameters.
- Neutrino mass sum Σm_ν: the combined mass of the three neutrino types, constrained indirectly through its effect on cosmic structure growth; reported in electronvolts (eV).
- Data sources: Planck 2018 (cosmic microwave background), DESI DR2 BAO (baryon acoustic oscillations, a standard-ruler measurement of galaxy distribution), and Type Ia supernova compilations (distance measurements).
- χ² (chi-squared): a goodness-of-fit measure; lower is a better fit.
- Bayesian evidence (ln Z): a measure that penalizes extra model complexity; a difference of about 1 or less is generally considered inconclusive. · level: research-level

<details><summary>Original abstract</summary>

We investigate how cosmological constraints on the total neutrino mass, $\sum m_\nu$, depend on the parametrization of dynamical dark energy. Alongside $\Lambda$CDM, we consider three two-parameter equation of state parametrizations: Chevallier-Polarski-Linder (CPL), Power-Law (PL), and Modified Power-Law (MPL), comparing the more flexible PL and MPL forms with CPL at fixed parameter dimensionality. CPL and MPL asymptote to a constant equation of state at high redshift, whereas PL evolves monotonically unless its evolution is frozen at early times. We constrain the models using Planck 2018 CMB, DESI DR2 BAO, and three Type Ia supernova compilations: Pantheon+, DESY5, and Union3. For Pantheon+, the $95\%$ CL upper limits on $\sum m_\nu$ are $0.061$, $0.090$, $0.071$, and $0.095$ eV for $\Lambda$CDM, CPL, PL, and MPL, respectively, with PL giving the tightest bound among the dynamical models. For DESY5 and Union3, CPL allows the largest neutrino mass, while PL again yields the tightest bound. These results demonstrate the sensitivity of neutrino mass constraints to the assumed dark energy parametrization. All three dynamical models improve the minimum $\chi^2$ relative to $\Lambda$CDM, but the Bayesian evidence does not consistently favour them. For Pantheon+, $\Delta\ln\mathcal{Z}=-2.75$, $-2.66$, and $-2.80$ for CPL, PL, and MPL, respectively, favouring $\Lambda$CDM. For DESY5, the values ($0.57$, $0.40$, and $0.38$) indicate inconclusive evidence, with a very small numerical preference for dynamical dark energy. For Union3, the values ($-0.544$, $-1.694$, and $-0.684$) favour $\Lambda$CDM, with inconclusive evidence for CPL and MPL and weak evidence for PL. These results demonstrate that neutrino mass constraints depend on the assumed dark energy parametrization and that improved bestfit $\chi^2$ values do not necessarily translate into Bayesian evidence favouring dynamical dark energy.

</details>

## Galaxies

### [Dual AGNs from Supermassive Black Hole Pairs in Horizon Run 5](https://arxiv.org/abs/2612.15611)
*Juhan Kim, Jihye Shin, Jaehyun Lee et al.* · `astro-ph.GA` · arXiv:2612.15611v1 · relevance 0.16

- **In one sentence**: Using the Horizon Run 5 cosmological hydrodynamic simulation, the authors census supermassive black hole pairs and dual AGNs, track sink-particle removals as possible binary captures, and compare dual-AGN host and merger statistics with single-AGN controls.
- **In plain words**: This study looks at pairs of supermassive black holes, the giant black holes at the centres of galaxies, that are close enough to both be feeding on gas at once, which is called a dual active galactic nucleus. It uses a large computer simulation of the universe rather than direct observations. The authors count such pairs across many snapshots in time and compare them with systems that have only one active black hole.
- **Why it matters**: Dual active nuclei are a way to study how galaxies merge and how their central black holes eventually pair up, which matters for understanding black hole growth. The paper's main caveat is that its "primary" black holes are inferred, not directly identified partners, so the reported excess in later captures is only a descriptive difference and not evidence of accelerated orbital decay.
- **Background needed**: - Supermassive black hole (SMBH): a black hole of millions to billions of solar masses at a galaxy's centre.
- Active galactic nucleus (AGN): a black hole actively pulling in gas and shining brightly.
- Dual AGN: two AGNs active at once in a close pair.
- Simulation with kiloparsec resolution: the computer model tracks structures a few thousand light-years across; "pkpc" is a physical distance unit in the expanding universe.
- Sink particle: a simplified stand-in for a black hole inside a simulation.
- Redshift z: a measure of look-back time; z near 3 corresponds to roughly 2 billion years after the Big Bang.
- Number density (cMpc^-3): how many such pairs exist per cubic megaparsec of comoving space.
- Control sample: a comparison group of single-AGN systems matched on properties. · level: research-level

<details><summary>Original abstract</summary>

We present the demographics of supermassive black hole (SMBH) pairs and dual active galactic nuclei (AGNs) in Horizon Run 5 (HR5), a cosmological hydrodynamic simulation with a gigaparsec-scale volume and kiloparsec resolution. During the run, HR5 removes 789,115 SMBH sink particles from close pairs. The recovered sink-particle histories resolve 73 percent of the removals between consecutive outputs. For each resolved removal we assign a primary, the surviving SMBH most likely to have swallowed the removed SMBH, and call the resulting event a possible binary capture. The histories identify neither the actual partner nor any subsequent physical coalescence. Most removed SMBHs remain near the seed mass and dominate the measured rate of possible binary captures. Across the 17 outputs with AGN catalogues, we select 12,620 active pairs with three-dimensional separations from 0.5 to 30 pkpc inside the uncontaminated high-resolution region. Among them, 11,617 reside in two distinct galaxies. At $z=2.848$ the distinct-host pairs have a number density of $(1.45 \pm 0.12) \times 10^{-4}$ cMpc$^{-3}$. A Madau-Dickinson double power law fitted to the measured densities peaks at $z=2.97^{+0.23}_{-0.88}$. Using the control sample of single-AGN systems, we find that the fraction of dual-AGN systems whose two host galaxies merge within 0.5 Gyr agrees with the single-AGN fraction at $z=3.394$ and $z=1.499$. When the matching uses only the SMBH properties, dual AGN candidates undergo later binary captures more frequently than single-AGN pairs. The excess is not robust: it survives the FABLE mass selection and the matching of host properties separately but disappears when both are applied. The assigned primary is not a directly identified partner. We therefore treat the excess as a descriptive difference rather than as evidence for orbital decay accelerated by simultaneous activity.

</details>

### [Stellar streams as a way to classify the tiniest satellites of the Milky Way](https://arxiv.org/abs/2612.17222)
*Ze'ev Vladimir, Andrey Kravtsov, Neal Dalal* · `astro-ph.GA` · arXiv:2612.17222v1 · relevance 0.15

- **In one sentence**: N-body simulations test whether the faint Milky Way satellite UNIONS1/Ursa Major III could be a star cluster that survived to the present, and how stellar evolution, binary fraction, initial size and the Galactic and Large Magellanic Cloud potentials set the required initial mass and predicted stellar stream.
- **In plain words**: The paper asks whether a very faint object near our Milky Way, called U1/UMaIII, is a dense star cluster or a small galaxy. The authors simulate it as a cluster on an orbit, varying assumptions about its stars and its path, to see how massive it must have started to last until today. They find it would need to have begun with roughly 2,600 to 34,000 times the Sun's mass, with most of that now spread out in a stream of stars along its orbit.
- **Why it matters**: Telling clusters from tiny galaxies matters for understanding the smallest satellites of the Milky Way and how they formed. The paper proposes that detecting the predicted stream would help settle which interpretation is right; the text does not show that such a stream has yet been observed.
- **Background needed**: - Satellite galaxies: small systems orbiting the Milky Way; the faintest are hard to classify as clusters or galaxies.
- Star cluster: a gravitationally bound group of stars formed together.
- N-body simulation: a computer model that tracks the gravitational motion of many bodies (here, stars) over time.
- Initial mass function and stellar remnants: massive stars die and leave dense remnants (neutron stars, black holes) that can speed up a cluster's loss of stars.
- Binary fraction: the share of stars that come in pairs, which affects how fast a cluster loses mass.
- Stellar stream: a trail of stars pulled off a cluster or galaxy as it orbits.
- Galactic potential: the gravitational field of the Milky Way; the Large Magellanic Cloud is a nearby satellite galaxy whose pull can perturb orbits. · level: research-level

<details><summary>Original abstract</summary>

Compelling classification of the tiniest satellites of the Milky Way, such as the UNIONS1/Ursa Major III (U1/UMaIII) system, has proved to be elusive so far. We present $N$-body simulations of the U1/UMaIII as a star cluster, exploring the impact of stellar and orbit model choices on its required initial mass and evolution. We find that to survive until the present, the cluster must have started with the mass of $\approx 2.6\times10^3-3.4\times10^4\,M_\odot$, nearly all of which now resides in a stellar stream along its orbit. The required initial mass is higher in models that retain a larger fraction of massive remnants due to their well-known role in accelerating mass loss. The initial size and binary fraction are also important factors: clusters of smaller size ($r_{\rm h,0}\lesssim 1\,\rm pc$) and higher binary fraction require smaller initial mass due to a smaller number of massive remnants. Evolution of the MW potential and inclusion of the Large Magellanic Cloud reduce the required initial mass by another $\approx 30\%$. Even in the most conservative models, the total stream mass should be $\gtrsim 2600\, M_\odot$ and there should be $\gtrsim 80$ observable stream stars within $\pm 3^\circ$ of the remnant. Detecting the stream of the predicted prominence and mass should provide a way to distinguish between cluster and galaxy interpretations of U1/UMaIII and other tiny stellar satellites orbiting near the Milky Way.

</details>

## Exoplanets and planetary science

### [How Pressure Bump Morphology Dictates Planet Formation Efficiency in Protoplanetary Disks](https://arxiv.org/abs/2612.17332)
*Ramadilen Moodelly, Ralph E. Pudritz, Tommy Chi Ho Lau et al.* · `astro-ph.EP` · arXiv:2612.17332v1 · relevance 0.16

- **In one sentence**: Using DustPy dust/gas evolution coupled with the SyMBAp N-body code, this paper varies the amplitude and width of a Gaussian pressure bump at 10 au across a 7x7 grid and two fragmentation Stokes number configurations, finding that the disk's fragmentation Stokes number controls whether planets form in one or several generations while amplitude mainly sets the largest planet's mass and total planetary mass in the first generation.
- **In plain words**: Young planet-forming disks of gas and dust sometimes show bright rings, which may mark pockets where pressure traps dust and small rocky bodies start to clump together. This paper runs computer simulations of such a pocket, changing how tall and how wide it is, to see how many planets form and how big they get. It finds that how sticky and easily shattered the dust is matters most for whether one batch or several batches of planets form, while the height of the pressure bump mainly decides how massive the biggest planet becomes.
- **Why it matters**: Dust rings seen by ALMA are often linked to where planets begin, so knowing which bump properties set planet masses and how many generations form helps interpret those observations. The link to real disks is still a modelling claim, and the text does not show direct comparison with observed systems.
- **Background needed**: - Protoplanetary disk: a disk of gas and dust around a young star, where planets form.
- Pressure bump: a local region where gas pressure peaks, which traps drifting dust particles.
- ALMA: a radio telescope array that images dust rings in these disks.
- Planetesimal: a kilometre-scale solid body, the building block of planets.
- Stokes number: a measure of how strongly dust particles are coupled to the gas; the fragmentation Stokes number sets the size at which particles shatter in collisions.
- N-body integrator: software that tracks gravitational interactions among many bodies to follow their growth into planets.
- Logarithmic pressure gradient: how quickly pressure changes with distance, relative to pressure itself; steeper gradients trap dust more effectively. · level: research-level

<details><summary>Original abstract</summary>

Pressure bumps in protoplanetary disks are commonly proposed as the locations where ALMA-observed dust rings originate and where the first planetesimals form. We present a planet formation model in which the pressure bump's initial morphology is dictated by a Gaussian gap with amplitude (\(A\)) and width parameter (\(w\)). We explore how these gap parameters affect the resulting distribution of planetesimals and planets formed in the bump. Our simulation framework uses DustPy, a dust and gas evolution code, coupled with SyMBAp, an \(N\)-body integrator, with the initial Gaussian gap centred at 10~au. Our simulations span a $7\times7$ parameter grid ($A$, $w$) under two disk configurations characterised by two values of the fragmentation Stokes number ($\mathrm{St}_{\mathrm{frag}} \propto v_{\mathrm{frag}}^2/\alpha$) that result in planetesimal formation within 1 Myr. Independent of gap geometry, the disk's $\mathrm{St}_{\mathrm{frag}}$ determines whether planet formation proceeds in one generation or several: the higher-\(\mathrm{St}_{\mathrm{frag}}\) configuration imposes a minimum amplitude threshold below which no planet forms at all, and once massive first-generation planets form they consume so much material that a second generation emerges in only 7.7\% of runs. On the other hand, the lower-\(\mathrm{St}_{\mathrm{frag}}\) configuration more readily permits sequential formation across two generations (32.7\% of runs). Within both configurations, we find that \(A\) is the primary factor governing both the mass of the single largest planet and the total planetary mass assembled within the first generation, and that the maximum logarithmic pressure gradient \(G_{\mathrm{max}}\), which combines \(A\) and \(w\), performs comparably well. On the other hand, \(w\) alone plays a secondary role, postponing the onset of planetesimal formation.

</details>

### [Gaia Data Release 4: The Exoplanet Candidate Catalogue](https://arxiv.org/abs/2612.15775)
*Gaia Collaboration, A. Sozzetti, M. Pinamonti et al.* · `astro-ph.EP` · arXiv:2612.15775v1 · relevance 0.11

- **In one sentence**: This paper presents the Gaia DR4 exoplanet candidate catalogue, built from 66 months of Gaia data, with about 8,200 astrometric candidates, about 1,000 transit candidates, and several newly confirmed planets (Gaia-7b to Gaia-14b).
- **In plain words**: The Gaia space telescope measures precise star positions and how they wobble over time, and a wobble can reveal an orbiting planet. This paper releases a large list of possible planets found this way, along with some spectroscopic and light-dip (transit) candidates, using about five and a half years of observations. The authors also check how well the list matches other data and confirm a small set of new planets.
- **Why it matters**: A large, catalogue-scale sample of giant planets measured by astrometry could help measure how common different planets are and how they relate to their host stars. The text does not show how these candidates will change planet population models, so that wider impact remains to be tested.
- **Background needed**: - Astrometry: measuring the precise sky position of a star over time; a companion planet makes the star wobble slightly.
- Candidate vs. confirmed planet: a candidate is a likely signal that still needs independent follow-up to be confirmed.
- Exoplanet probability: a statistical estimate of how likely a companion is to be a planet rather than a more massive object such as a brown dwarf.
- Mass thresholds: the paper uses limits of 30 and 13 Jupiter masses to separate planets from heavier objects.
- Transit: a small dip in starlight when a planet passes in front of its star.
- Occurrence rate: the fraction of stars that host a planet of a given type.
- Gaia DR4: the fourth public data release of the Gaia mission, which the paper uses as its data source. · level: research-level

<details><summary>Original abstract</summary>

Exoplanetary science has long been awaiting for key contributions to exoplanet demographics from high-precision astrometry with the Gaia mission. Leveraging 66 months of Gaia data utilized to produce the Data Release 4 (DR4) archive, we present a large catalogue of candidate exoplanets and illustrate some aspects of its impact in the field based on investigations of its information content, quality, and limitations aimed at demonstrating the planet discovery potential achieved by Gaia within the DR4 boundaries. We selected candidates detected by Gaia astrometry, spectroscopy and photometry using a combination of criteria, which include mass thresholds ($< 30$ $M_J$), statistical measures of the confidence of a companion being in the planetary regime, period searches, and visual inspection. The catalogue of astrometric candidates contains $\sim8\,200$ entries, including $\sim500$ in multiple systems and $\sim100$ known exoplanets. Of these, $\sim3\,600$ have mass $< 13$ $M_J$, and $\sim2\,800$ candidates are classified as high-confidence detections (exoplanet probability $>50\%$). About 40 new short-period spectroscopic candidates are selected. The sample of transit candidates amounts to $\sim1\,000$, approximately one third of which are new detections. We discuss the basic statistical properties of the candidates, including benchmark statements on planetary parameters distributions and correlations with stellar properties. We further demonstrate Gaia performance by comparison with external data and catalogues, producing a small sample of new confirmed exoplanets (Gaia-7b through Gaia-14b). Finally, we provide examples of the future scientific exploitation of the catalogue, with a special focus on candidates around the nearest stars, young stars, binaries, white dwarfs, ultra-cool dwarfs, as well as a representative exercise of giant planet occurrence rate calculation within 100 pc.

</details>

## High-energy astrophysics

### [Off by a mile? Identifying lensed gravitational waves from binary black holes in supermassive black hole disks by redshift mismatch](https://arxiv.org/abs/2612.16611)
*Laura Uronen, Justin Janquart, Otto Hannuksela* · `astro-ph.HE` · arXiv:2612.16611v1 · relevance 0.21

- **In one sentence**: Proposes that gravitational-wave events from lensed binary black holes localised to galactic centres can be tied to formation in supermassive black hole accretion disks, using a redshift mismatch between lensed and luminosity-distance information.
- **In plain words**: The paper looks at gravitational waves, ripples in spacetime from merging black holes, that have been bent by a gravitational lens and traced back to the centre of their host galaxy. The authors argue that if such a merger is pinned to a galaxy's core, the mismatch between the distance implied by the wave's signal and the redshift (how much its light is stretched by travel and by the strong gravity nearby) can reveal whether the pair formed in the disk of gas around the galaxy's central supermassive black hole. The text suggests this could work for binaries up to roughly a hundred times the black hole's Schwarzschild radius from the centre, without relying on models of how such binaries are typically produced.
- **Why it matters**: If it holds up, it offers a way to tell apart competing explanations for how black hole pairs form, using direct localisation rather than population models. The text presents this as a prospect for next-generation detectors; the actual feasibility depends on details (localisation precision, lens reconstruction) that this brief-level text does not quantify.
- **Background needed**: - Gravitational waves: ripples in spacetime emitted when massive objects such as black holes merge, detected by observatories like LIGO and Virgo.
- Gravitational lensing: massive objects bend light and gravitational waves from behind them, which can create multiple or distorted images of a source.
- Supermassive black hole: a black hole of millions to billions of solar masses at a galaxy's centre, surrounded by a gas disk.
- Migration trap: a region in such a disk where orbiting objects tend to gather and can merge into binaries.
- Redshift: stretching of signals to longer wavelengths, caused by distance, motion, and strong gravity near a black hole (gravitational and relativistic effects).
- Schwarzschild radius (R_S): a characteristic size scale tied to a black hole's mass; distances are quoted in multiples of it.
- Population synthesis: computer models of how binaries form and evolve across the universe, which the paper aims to bypass. · level: research-level

<details><summary>Original abstract</summary>

Localisation of lensed gravitational waves with multi-messenger lens reconstruction can identify binary black holes formed at the centres of their host galaxies. We show that for a gravitational wave event localised to the centre of their host galaxies, we can identify binaries formed in supermassive black hole disks using the relativistic and gravitational redshift caused by proximity to the central black hole. Thus for lensed binary black holes localised to galactic centres, the luminosity distance information of a gravitational-wave event can determine the formation channel of binaries formed in migration traps up to $r \sim O(100)R_S$ independently of population synthesis models. Next-generation detectors will allow us to identify lensed binary black hole mergers close to central supermassive black holes, and thus disentangle formation channels through direct localisation.

</details>

### [Gravitational-Wave Signatures of Cosmic Strings Falling into Black Holes](https://arxiv.org/abs/2612.16390)
*Ishan Swamy, Deobrat Singh* · `hep-th` · arXiv:2612.16390v1 · relevance 0.19

- **In one sentence**: The paper models a cosmic string as a perturbation on a non-rotating black hole and estimates the gravitational-wave signal produced when such a string falls into a stellar-mass black hole, reporting a signal-to-noise ratio above 8 for some representative cases and polarization properties for equatorial motion.
- **In plain words**: Cosmic strings are hypothetical thin, string-like flaws left over from the early universe, and nobody has seen one yet. This paper asks whether a string falling into a black hole could give off ripples in spacetime (gravitational waves) that detectors like LIGO might catch. The authors report that, for some representative stellar-mass black holes, the predicted signal is strong enough to be within the sensitivity range of current detectors.
- **Why it matters**: If cosmic strings exist, they would be a window into very early-universe physics, so a new search method that current detectors could use is worth noting. The text does not say whether any real detector data has been checked against these predictions, so the practical reach remains to be tested.
- **Background needed**: - Cosmic strings: hypothetical one-dimensional defects (like cracks in the fabric of the early universe) that have not been observed.
- Gravitational waves: ripples in spacetime produced by accelerating massive objects, detected by instruments such as LIGO.
- Black hole spacetime: the curved geometry around a black hole; "non-rotating" means the black hole does not spin.
- Perturbation: a small disturbance added to a background system, here a string disturbing the black hole geometry.
- Signal-to-noise ratio (SNR): how strongly a signal stands out above detector noise; values around 8 are a common rough threshold for a detection candidate.
- Polarization: the two independent shape patterns a gravitational wave can stretch and squeeze space in ("plus" and "cross"). Equatorial motion means the string moves in the black hole's equatorial plane.
- Stellar-mass black hole: a black hole a few to tens of times the Sun's mass. · level: research-level

<details><summary>Original abstract</summary>

Cosmic strings --- hypothetical one-dimensional topological defects formed in the early universe --- are yet to be observed, with multiple detection methods such as particle radiation, gravitational waves and lensing being proposed. Here we present a novel framework to search for cosmic strings by modelling them as perturbations within non-rotating black hole spacetime, focusing on their imprint on the resulting gravitational wave emission. We demonstrate that strings falling into stellar mass black holes can produce signals within the sensitivity range of current detectors, with signal-to-noise ratio exceeding 8 for certain representative black holes. For motion confined to the equatorial plane, we find that the cross polarization vanishes, while the plus polarization carries a characteristic dependence on the string tension and the black hole mass and distance. Our results establish black hole-cosmic string interactions as a potential new channel for probing cosmic strings through gravitational-wave observations.

</details>

## Stars and the Sun

### [Three-dimensional hydrodynamical simulations of an eccentric main-sequence star merger: implications for blue straggler formation](https://arxiv.org/abs/2612.17161)
*Jing-Qi Chen, Chen Wang, Taeho Ryu et al.* · `astro-ph.SR` · arXiv:2612.17161v1 · relevance 0.11

- **In one sentence**: A 3D smoothed particle hydrodynamics simulation (Gadget-4) of an eccentric (e = 0.75) 2+1 solar-mass main-sequence binary merging at first periastron, characterizing the remnant's oblateness, differential rotation, angular momentum, and mass loss as a possible blue straggler progenitor.
- **In plain words**: Blue straggler stars are bright, young-looking stars that sit above the turnoff point in star clusters, and one suggested origin is two stars merging into one. This paper simulates a close pair of Sun-like stars (about 2 and 1 times the Sun's mass) on a highly stretched orbit that crashes together on its first close pass. The authors report that the merged star is flattened like a pancake and spins unevenly, and that only a small amount of material (about 1.2% of the total mass) is lost during the merger itself.
- **Why it matters**: It offers a concrete, physically modeled route for how some blue stragglers could form, which matters for interpreting the ages and populations of star clusters. The text does not show how well this pathway accounts for the observed blue straggler population, so its wider significance is uncertain.
- **Background needed**: - Main-sequence star: a star fusing hydrogen in its core, like the Sun; the mass of a star sets how bright and how long-lived it is.
- Main-sequence turnoff (MSTO): the point in a cluster's color-brightness diagram where stars are currently leaving the main sequence; a cluster's age is read from it.
- Blue straggler: a star that looks younger or hotter than the rest of its cluster's population, so it must have gained mass or been rejuvenated.
- Eccentric orbit: a stretched elliptical orbit; e = 0.75 means quite elongated, so the two stars pass very close at closest approach (periastron).
- Smoothed particle hydrodynamics (SPH): a simulation method that models a gas or star as many moving particles that feel pressure and gravity.
- Angular momentum and differential rotation: spin quantities; differential rotation means different layers spin at different rates.
- Keplerian velocity: the speed at which material would orbit under gravity alone; comparing spin to it indicates how close the remnant is to flying apart. · level: research-level

<details><summary>Original abstract</summary>

Blue straggler stars (BSSs) are found above the main-sequence turnoff (MSTO) of star clusters and are thought to form through mass transfer, stellar mergers, or collisions. Recent Gaia surveys show BSSs are abundant in intermediate-age open clusters with MSTO masses of 1.7 to 2.2 M_sun. Mergers of MS stars on eccentric orbits offer a possible pathway to BSSs formation, but the associated mass loss, angular-momentum redistribution, and remnant structure remain poorly understood. We carry out three dimensional (3D) smoothed particle hydrodynamics (SPH) simulations with the Gadget-4 code of the dynamical coalescence of a 2 M_sun and a 1 M_sun MS binary. The binary is initialized on a bound eccentric orbit (e = 0.75), leading to deep contact and coalescence during the first periastron passage. The merger remnant is strongly oblate and differentially rotating. It contains \sim 72% of its angular momentum contained within a cylindrical radius of 3 R_sun, and its angular velocity remains below about 60% of the local Keplerian value. The dynamical mass loss is modest (\sim 0.037 M_sun, or 1.2% of the initial binary mass). If the full rotational energy adopted in our spin down estimate goes into unbinding material, the total mass loss could reach \sim 8.4%. Our results explore a possible pathway to BSS formation through the dynamical coalescence of an eccentric MS binary and the immediate structural and rotational properties of a potential BSS progenitor.

</details>

### [How Low Can You Go? Gaia Black Hole Companions Constrain the Binary Mass Ratio Distribution for Extremely Low Values of q](https://arxiv.org/abs/2612.16140)
*D. M. Rowan, Serat M. Saad, K. Z. Stanek et al.* · `astro-ph.GA` · arXiv:2612.16140v1 · relevance 0.10

- **In one sentence**: Using 21 black hole + star binaries found by Gaia DR4, the authors estimate the initial mass ratio distribution of massive binaries down to q of about 0.01, fitting a power law after modeling Gaia's selection effects with mock catalogs.
- **In plain words**: Many stars come in pairs that orbit each other, and the ratio of the companion's mass to its partner's mass tells us how pairs are typically formed. This paper uses black holes that were found orbiting ordinary stars in the Gaia space telescope's fourth data release, which reach mass ratios far lower than earlier studies of massive stars could measure. The authors find that a flat spread of mass ratios predicts too many heavy companions, while a steeper preference for low-mass companions fits better under a constant star formation rate.
- **Why it matters**: It tests how massive binaries form in a range of companion masses that had not been directly probed before, which matters for predicting black hole and gravitational-wave sources. The result depends on assumptions (that black hole masses reflect helium core masses, and a chosen star formation history), and the text itself notes that an older population with a flat distribution is also consistent, so the conclusion is not settled.
- **Background needed**: - Binary star: two stars orbiting a common center of mass.
- Mass ratio q: companion mass divided by the mass of the more massive progenitor star (here, the black hole's progenitor). Small q means a very light companion.
- Power-law distribution: a rule where the number of systems scales as q raised to a power gamma; gamma = 0 is flat, negative gamma favors small q.
- Gaia: a European space observatory that measures star positions and motions precisely; a selection function describes which systems it can detect.
- Mock catalog: a simulated sky survey used to test what Gaia would and would not see.
- Helium core: the central core left after a massive star burns hydrogen; used here as a proxy for black hole mass.
- Star formation history: how the rate of new star birth changed over time, which affects the ages of stars in the sample.
- White dwarf: the dense remnant of a Sun-like star; the paper proposes counting these as a test. · level: research-level

<details><summary>Original abstract</summary>

The black holes (BHs) discovered in Gaia DR4 allow us to constrain the mass ratio distribution of massive binaries in a regime that was previously inaccessible to observations. Assuming that observed BH masses are set by the helium core masses of their progenitors, we construct the initial mass ratios $q$, the companion mass divided by the initial mass of the BH progenitor, for 21 of the Gaia BH binaries. These mass ratios lie between $q \approx 0.01$ and $0.1$, below the range where the distribution has been measured for O-stars. We fit a power-law distribution, $p(q) \propto q^{\gamma}$, after modeling the Gaia selection function with mock astrometric catalogs of analogs of each system. For a constant star formation rate, we find that a flat distribution ($\gamma = 0$) predicts too many companions more massive than the Sun, and the sample favors $\gamma=-1.46^{+0.42}_{-0.40}$. In this case, reconciling a flat initial mass ratio distribution with the observations would require a binary evolution mechanism where binaries with low-mass companions preferentially survive as star+BH binaries in au-scale orbits. If we instead jointly fit an exponential star formation history and $\gamma$, we find the Gaia BH sample prefers a population that is mostly older than $\sim8$ Gyr with a slope of $\gamma=+0.9^{+1.2}_{-1.1}$, consistent with a flat distribution. The number of BHs with white dwarf (WD) companions can distinguish these two cases: an old population with a flat mass ratio distribution predicts about four times more WD+BH binaries for each star+BH binary than the fit with a constant star formation rate.

</details>

## Chemical physics

### [When the Code Writes Itself: AI Agents Are Reshaping the Development of Complex Software in Quantum Chemistry](https://arxiv.org/abs/2612.15591)
*Kalman Szenes, Markus Reiher* · `physics.chem-ph` · arXiv:2612.15591v1 · relevance 0.15

- **In one sentence**: The paper reports VibeMaquis, a spin-adapted, GPU-accelerated DMRG quantum chemistry program that the authors say was written almost entirely by AI agents under domain-expert guidance, and benchmarks it against other open-source multi-GPU DMRG codes and a 1024-core CPU code.
- **In plain words**: Researchers built a specialized scientific computing program for simulating the electrons in molecules, and say AI coding agents wrote nearly all of it over a few months, with a human expert steering the work. On standard test molecules, the authors report it ran several times faster than other open-source multi-GPU versions and more than ten times faster than a CPU-based alternative using 1024 processor cores. The paper also reflects on what this way of making software might mean for future scientific programming and for training scientists.
- **Why it matters**: It is a concrete, documented case of AI agents producing a large, performance-critical scientific code, which bears on how research software may be built and who builds it. The speed claims come from the authors' own benchmarks as described in the text, so independent checks and details of the comparison would be needed before weighing them heavily.
- **Background needed**: - Quantum chemistry: computing how electrons arrange themselves in molecules, which helps predict chemical behaviour.
- DMRG (density matrix renormalization group): a numerical method that handles molecules with many strongly interacting electrons, where simpler methods struggle.
- Spin-adapted: the code is designed to respect the electrons' spin symmetry, which usually makes calculations more efficient.
- GPU: a graphics processor used to speed up heavy numerical arithmetic; the paper uses four GPUs on one node.
- Open-source: the code's source is publicly available for others to read and use.
- AI agents: software systems that write, test and revise code with limited step-by-step human instruction. · level: research-level

<details><summary>Original abstract</summary>

Autonomous artificial intelligence (AI) agents are rapidly changing how scientific research and software are produced. We present VibeMaquis, an open-source, spin-adapted, and GPU-accelerated density matrix renormalization group (DMRG) program for quantum chemistry written entirely by AI agents. Guided by domain expertise with comparatively little effort, the agents built the package from scratch in a few months, a task that has traditionally required years of dedicated development. In our measurements on standard benchmark systems, executed on a single node with four GH200 GPUs, VibeMaquis is several times faster than other open-source multi-GPU DMRG programs and more than an order of magnitude faster than the a CPU alternative executed on 1024 cores. Finally, we discuss what this new mode of software development, prompted by a domain expert and facilitated by AI agents, implies for the future quantum chemical software development and the training of domain experts.

</details>

### [Learning Transition States and Reaction Barriers Efficiently through Uncertainty-Driven Dynamics with Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.15586)
*Moin Uddin Maruf, Sungmin Kim, Zeeshan Ahmad* · `physics.chem-ph` · arXiv:2612.15586v1 · relevance 0.14

- **In one sentence**: The paper introduces uncertainty-driven dynamics with active learning (UDD-AL), which biases molecular dynamics toward structures where an ensemble of machine-learning interatomic potentials disagrees, to efficiently gather training data for transition states and reaction barriers.
- **In plain words**: Chemical reactions pass through brief, strained arrangements of atoms, and the energy needed to reach them sets how fast a reaction runs. Fast computer models trained on atomic simulations tend to underestimate these energies because they mostly see calm, near-equilibrium arrangements. The authors steer simulations toward the arrangements where several models disagree, which gathers the needed training examples more efficiently.
- **Why it matters**: Getting reaction barriers right is central to predicting how fast materials and surface chemistry processes run, so a data-efficient way to fix a known weakness of these models is useful. The text reports results for two test systems (lithium-ion migration in Li3OCl and benzotriazole deprotonation on Cu(111)), and it does not show how broadly the approach transfers to other systems.
- **Background needed**: - Potential energy surface (PES): a map of how a system's energy changes with atomic positions; reactions follow paths across it.
- Transition state: the highest-energy point along a reaction path; the barrier is the energy needed to reach it.
- Machine-learning interatomic potential (MLIP): a fast learned substitute for expensive quantum calculations of atomic forces and energies.
- Ab initio molecular dynamics (AIMD): simulating atomic motion using quantum-mechanical energies computed on the fly; accurate but costly.
- Active learning: iteratively choosing which new data to compute based on where the model is unsure.
- Ensemble disagreement: training several models and using their spread in predictions as a measure of uncertainty.
- Farthest point sampling: picking a set of structures that are spread out from one another to avoid redundancy.
- Density functional theory (DFT): the quantum-chemistry reference method used to judge barrier accuracy. · level: research-level

<details><summary>Original abstract</summary>

Transition states and reaction barriers govern the rates of chemical transformations, yet they remain among the most difficult features of the potential energy surface (PES) for machine learning interatomic potentials (MLIPs) to reproduce. Trained mostly on near-equilibrium configurations, MLIPs tend to underestimate the energies of the distorted, bond-breaking and bond-forming structures that control reactivity. Here, we show that uncertainty-driven dynamics with active learning (UDD-AL), which biases molecular dynamics toward configurations on which an ensemble of MLIPs disagrees, efficiently generates the data needed to describe transition states. For Li$^+$ migration in the solid electrolyte Li$_3$OCl, MLIPs trained on ab initio molecular dynamics (AIMD) data underestimate the migration barrier unless trained at 700 K, whereas UDD-AL samples the relevant configurations even at 300 K, reducing the barrier error relative to density functional theory from 53.8% to 2.6% and improving the transition-state geometry. Selecting uncertain structures that are also diverse, through farthest point sampling, further reduces the number of active learning iterations required. For the deprotonation of benzotriazole (BTAH) on Cu(111), which couples proton transfer with Cu-N bond formation and molecular reorientation, the uncertainty bias alone is insufficient, but seeding the biased dynamics from images interpolated between reactant and product reproduces the barrier to within 0.05 eV with fewer training structures and iterations. The improved PES also yields MD trajectories that track AIMD more closely. These results show that UDD-AL mitigates the systematic softening of MLIPs and offers a data-efficient route to modeling reaction pathways and the PES away from equilibrium.

</details>

## Materials science

### [Alloy Engineering of Chiral-Anomaly Transport Signatures into a Group-IV Semiconductor](https://arxiv.org/abs/2612.16474)
*Michael D. Randle, Omar Concepci\'on, Patrick Zellekens et al.* · `cond-mat.mes-hall` · arXiv:2612.16474v1 · relevance 0.11

- **In one sentence**: Dilute carbon alloying of GeSn films produces negative longitudinal magnetoresistance and a planar Hall effect whose field, angle, temperature and composition dependence match chiral-anomaly transport reported in topological materials, though the paper does not establish the underlying band topology.
- **In plain words**: Chips are built from silicon-compatible semiconductors, and certain electrical signatures of exotic "chiral" behavior have so far been seen mostly in rare, hard-to-process materials. This paper reports adding a small amount of carbon to germanium-tin films, which produces electrical responses to magnetic fields that look like those exotic signatures. The authors say the trend changes systematically as more carbon is added.
- **Why it matters**: If the effect holds up, it would suggest chiral-type electron transport could be explored in a material compatible with existing chip manufacturing. The text does not show any device application, and its claim that the origin is not explained by current theory is an open question the authors themselves flag for future work.
- **Background needed**: - Chiral anomaly: a transport effect in certain crystals where electrons with opposite "handedness" are pumped between states when electric and magnetic fields are parallel, lowering electrical resistance as the field grows. It is usually taken as evidence for topological (special band-structure) materials.
- Negative longitudinal magnetoresistance: resistance drops when a magnetic field is applied along the current; a main experimental fingerprint of the chiral anomaly.
- Planar Hall effect: a voltage that depends on the angle between current and magnetic field within the film plane.
- GeSn and CMOS: germanium-tin is a group-IV semiconductor alloy; CMOS is the standard chip-making technology.
- Dilute alloying: adding a small fraction of another element to change a material's properties.
- Topological electronic structure: a global property of a material's electron bands, which the paper says is not yet characterized for this material. · level: research-level

<details><summary>Original abstract</summary>

Integration of chiral transport phenomena into the CMOS platform underlying modern computation has the potential to transform information processing. However, transport signatures associated with the chiral-anomaly have remained confined largely to low-symmetry, difficult to process materials and have been essentially unexplored in conventional CMOS-compatible semiconductors. Here we show that dilute carbon alloying drives the group-IV semiconductor germanium-tin (GeSn) into a distinct magnetotransport regime. Carbon-alloyed GeSn (CGeSn) films exhibit pronounced negative longitudinal magnetoresistance together with a robust planar Hall effect. The magnetic field, angular, temperature, and composition dependence of these responses follow the transport phenomenology of the chiral-anomaly and closely mirror that reported for established topological materials. Remarkably, these signatures emerge in a material whose global topological electronic structure is as of yet unexplored, revealing an unexpected transport regime beyond current theoretical descriptions of GeSn based alloys. The systematic evolution of this behavior with carbon incorporation demonstrates that material design approaches focused on dilute alloy engineering provide a powerful route to realizing chiral-anomaly transport signatures in conventional semiconductors. These results establish CGeSn as a CMOS-compatible platform for exploring emergent chiral transport phenomena and motivate the development of a microscopic theory capable of explaining their origin.

</details>

### [Large electrostrain ~ 1% in thin polycrystalline BaTiO3 piezoceramic without defect dipoles](https://arxiv.org/abs/2612.16008)
*Getaw Abebe Tina, Gobinda Das Adhikary, Rajeev Ranjan* · `cond-mat.mtrl-sci` · arXiv:2612.16008v1 · relevance 0.10

- **In one sentence**: Shows that thin polycrystalline BaTiO3 piezoceramics can reach about 1% electrostrain without defect dipoles, with thickness reduction (less intergranular clamping) and oxygen vacancies playing the key roles.
- **In plain words**: Some lead-free ceramics that change shape under an electric field were reported to reach about 1% strain only when chemical additives created tiny built-in electrical dipoles. This paper uses plain barium titanate as a test case and argues that the large shape change can instead come from making the ceramic thinner, so that individual grains are less squeezed by their neighbours. The authors also report that oxygen vacancies, which form naturally when the material is made at high temperature, influence this behaviour.
- **Why it matters**: Lead-free piezoelectric materials are sought as replacements for lead-based ones in compact, energy-efficient actuators and sensors, so a route to large strain without special chemistry could matter for design. The text does not report application tests, so practical impact remains to be shown.
- **Background needed**: - Piezoelectric/ferroelectric ceramic: a solid that changes shape when a voltage is applied, used in actuators and sensors.
- Electrostrain: fractional change in length under an electric field; about 1% is large for these materials.
- Polycrystalline: made of many small crystal grains; neighbouring grains constrain each other (clamping).
- Domain switching: regions of aligned electric polarization flipping direction, which produces strain.
- Defect dipoles: pairs of charged defects (e.g., dopant plus oxygen vacancy) that align and affect how the material responds.
- Oxygen vacancies: missing oxygen atoms in the crystal, formed during high-temperature processing.
- Lead-free: contains no lead, motivated by environmental and health concerns. · level: research-level

<details><summary>Original abstract</summary>

Ferroelectric materials exhibit electric field driven electric field driven phase change and/or reorientation of the ferroelectric-ferroelastic domains. The strain developed in this process makes them useful in the design of compact and energy efficient precision actuators. Recently claims have been made that certain types of chemical modifications which create defect dipoles in Pb-free oxide ferroelectrics can enable them exhibit very large electrostrain ~1% or higher. Using the classical Pb-free BaTiO3 as a model example, we demonstrate here that such large electrostrain can be achieved even without defect dipoles. We show that large electrostrain of ~1% or higher is rather enabled when the thickness is reduced to such an extent that a large fraction of the grains becomes less triaxially constrained and increase their domain switching capability. We also show that the often-ignored oxygen vacancies, formed inevitably during high temperature synthesis of such oxides, play a deterministic role in influencing the electrodeformation behaviour in such a thickness regime. Our results confirm that large electrostrain in Pb-free polycrystalline piezoceramics is primarily caused by the decrease in the intergranular clamping in small thickness regime and is not driven by defect dipoles (created deliberately through chemical modifications or formed unintentionally due to escape of lattice oxygen during the synthesis process). The understanding developed here regarding the control of the electrodeformation behaviour of Pb-free piezoceramics through the control of the thickness and oxygen vacancies can be used for the design and development of miniaturized monolithic multiaxial sensors/actuators

</details>

## Soft matter and polymers

### [Polymer Dynamics in Low-$cis$ Polybutadiene Probed by Diamagnetic Muon Spin Relaxation: Molecular Weight Dependence](https://arxiv.org/abs/2612.16162)
*S. Takeshita, H. Okabe, M. Hiraishi et al.* · `cond-mat.soft` · arXiv:2612.16162v1 · relevance 0.11

- **In one sentence**: Muon spin relaxation measurements of local chain dynamics and packing in amorphous low-cis polybutadiene across molecular weights spanning the entanglement threshold, reporting shifts in the onset temperature T* and the emergence of cooperative Johari-Goldstein-type relaxation modes at shorter chain lengths.
- **In plain words**: Polymers are long chains of repeated molecular units, and their local wiggling and packing change with chain length. This paper uses tiny charged particles called muons, implanted in a rubbery polybutadiene, as probes that sense the magnetic fields of nearby hydrogen nuclei. The authors report that shorter chains pack more densely, that the temperature at which the chains start moving rises as chains get shorter, and that a more coordinated style of motion appears mainly in the shorter chains.
- **Why it matters**: The work offers a direct microscopic view of how chain length affects molecular motion in a polymer, which is a question that has been studied indirectly for a long time. Its relevance to broader theories of glass transition and secondary relaxation is suggested by the text but not established by it, so the link should be treated as a hypothesis for now.
- **Background needed**: - Polybutadiene: a synthetic rubber; "low-cis" means it is mostly amorphous (no ordered crystal structure).
- Molecular weight (Mn): the average mass of the polymer chains; chains above a threshold become entangled, like tangled cords.
- Glass transition temperature (Tg): the temperature at which a polymer goes from rigid glass-like to soft rubbery behaviour.
- Muon spin relaxation: an implanted muon acts as a magnetic probe; how its spin decays reveals the local magnetic environment and how fast nearby molecules fluctuate.
- Linewidth and fluctuation frequency: the measured signal's width reflects how many nearby magnetic nuclei there are, and the fluctuation frequency reflects how fast motion happens.
- Johari-Goldstein (JG) process: a secondary, localized relaxation found in glass-forming materials; the elemental (E) process is a broader local motion. The text does not explain these in detail. · level: research-level

<details><summary>Original abstract</summary>

The molecular weight ($M_{\rm n}$) dependence of local polymer dynamics and molecular packing in low-$cis$ (amorphous) polybutadiene across the entanglement threshold ($M_{\rm n} = 0.45$k--3.3M Da) was systematically investigated via spin relaxation of diamagnetic muons bonded to the polymer chains. The observed effective linewidth $\Lambda_{\rm eff}(T)$ at the low-temperature limit exhibits a remarkable increase with decreasing $M_{\rm n}$, providing direct microscopic evidence for an increased spatial density of surrounding proton nuclear moments due to the enhanced local packing density in shorter chain systems. With increasing $T$, $\Lambda_{\rm eff}(T)$ exhibits a sharp decrease above $T^*$ due to the molecular motion, where $T^*$ shifts upward from $\approx$100 K to 150 K with decreasing $M_{\rm n}$ (opposite to the glass transition temperature $T_{\rm g}$). Furthermore, the effective fluctuation frequency $\nu_{\rm eff}(T)$ reveals a distinct dichotomy in relaxation modes: while a broad fluctuation mode attributed to the elemental (E) process featuring a distribution of activation energies persists across all molecular weights, highly cooperative multiple modes attributed to the Johari-Goldstein (JG) process emerges predominantly in the shorter-chain regime. These findings demonstrate the unique capability of muon spin relaxation to unravel spatial and temporal correlation of relaxation dynamics in polymers.

</details>

### [SOFIA: An AI agent for dynamical particle simulations, from scientific objective to validated complex materials](https://arxiv.org/abs/2612.16800)
*Narges Mirdamadi, Paniz Haghighi, Achuth Chandrasekhar et al.* · `cond-mat.soft` · arXiv:2612.16800v1 · relevance 0.07

- **In one sentence**: SOFIA is an LLM-agent framework that turns natural-language simulation goals into validated Brownian and dissipative particle dynamics workflows in HOOMD-blue, with physics-based checks on the results, evaluated on DPD solvent calibration, colloidal gel formation, invalid-request handling, and fault diagnosis.
- **In plain words**: Computer simulations of tiny particles suspended in liquids, such as gels or paints, usually need expert setup and judgment about when the results can be trusted. This paper describes SOFIA, an AI assistant that takes a research question written in plain language, sets up the simulation through a set of checked templates, and runs it on a computing cluster. The authors tested it on several tasks, including building gels and spotting faulty simulations, and report that the biggest sources of error were choices about how long to run and when to stop, not bugs in the code the AI wrote.
- **Why it matters**: It shows that an AI agent can run particle simulations with its results checked against physical criteria, which matters for automating a slow expert task. The text does not show how well this carries over to other simulation types or to real experiments, so its broader reach is unclear.
- **Background needed**: - Particle-based simulation: modeling many small particles moving under simple rules to predict bulk material behavior.
- Brownian dynamics: simulating particles jostled by a surrounding fluid, a model for colloids (fine particles in liquid).
- Dissipative particle dynamics (DPD): a coarse-grained method that represents a solvent with soft, averaged-out particles.
- Colloidal gel: a network of particles linked together, giving a jelly-like solid; the coordination number is the average number of neighbors each particle touches.
- Percolation: whether connections span the whole sample, a sign of gelation.
- Self-diffusion coefficient: how fast a particle wanders randomly in a fluid; used here to calibrate the solvent.
- LLM agent: a large language model that plans and runs tasks through tools, here via a Model Context Protocol server.
- HOOMD-blue: an open-source simulation software package. · level: research-level

<details><summary>Original abstract</summary>

Particle-based simulations connect microscopic interactions to the macroscopic behavior of soft materials; however, setting up a physically meaningful simulation and deciding when its results can be trusted still rely heavily on human expertise. Here, we develop SOFIA (SOFt-matter Intelligent Agent), an agentic framework in which a large language model (LLM) agent translates a scientific objective stated in natural language into Brownian dynamics (BD) and dissipative particle dynamics (DPD) workflows in HOOMD-blue, through a Model Context Protocol server that provides validated templates, pre-flight parameter checks, fixed analysis routines, and access to a high-performance computing cluster. We evaluate SOFIA on tasks of increasing complexity: calibrating a DPD solvent against experimental self-diffusion coefficients, forming colloidal gels in implicit and explicit solvent, handling invalid requests, and diagnosing faulty simulations from their trajectories alone. With four commercial LLMs, SOFIA reproduces the coordination number of a converged reference gel within its seed-to-seed variation once a physical stopping criterion replaces a fixed run length, whereas percolation and dynamical observables remain sensitive to run length and system size. In a blind test, SOFIA detected all ten faulted trajectories and identified the exact cause in six; given invalid requests, it caught all seven confidently wrong automated verdicts and never accepted a wrong result. Our results show that the dominant sources of error lie in protocol choices, such as stopping criteria, run length, and system size, rather than in agent-written code, and that physically grounded validation is the key ingredient for autonomous particle-based simulation.

</details>

## AI for chemistry and materials

### [Glutathione Reactivity of Covalent Warheads: Laying the Groundwork for Fault-Tolerant Quantum Computing in Drug Discovery](https://arxiv.org/abs/2612.16840)
*Borna Zandkarimi, Christopher Malbon, Abhishek Mitra et al.* · `physics.chem-ph` · arXiv:2612.16840v1 · relevance 0.29

- **In one sentence**: A quantum-classical workflow benchmarks computed glutathione-reaction barriers of covalent drug warheads against measured data for 50 compounds, comparing DFT, CCSD/CBS, and DMRG, and sketches resource estimates for fault-tolerant quantum computing.
- **In plain words**: Some drugs work by forming a permanent chemical bond with a target protein, and a key question is how quickly they react with glutathione, a natural molecule in the body that can also bind them. This paper computes the energy barriers for those reactions and checks the results against lab measurements for 50 compounds. The authors find that a more accurate quantum-chemistry method cuts the error substantially compared with a cheaper standard method, and they estimate how many quantum computer qubits would be needed to go further.
- **Why it matters**: It proposes a specific, experimentally checked test case for when future quantum computers might help drug design, which gives the field a concrete target to aim at. Whether quantum hardware will reach the estimated qubit numbers is uncertain, and the text does not establish that quantum computing will improve drug discovery in practice.
- **Background needed**: - Covalent warhead: a chemical group in a drug that forms a lasting bond with its target.
- Glutathione (GSH): an abundant body molecule that can react with such groups, affecting drug safety and behavior.
- Activation free energy (energy barrier): how much energy a reaction needs to proceed; lower means faster.
- DFT (density functional theory): a fast, approximate standard method for computing molecular energies.
- Coupled-cluster (CCSD/CBS): a more accurate but expensive classical method; CBS refers to correcting for the size of the mathematical basis set.
- DMRG: a classical technique for approximating electron correlation in a chosen subset of orbitals, used here as a check.
- Fault-tolerant quantum computing: quantum computers with error correction, not yet available at scale; logical qubits are the error-corrected units.
- Quantum phase estimation: a quantum algorithm for finding molecular energies.
- MAE and Spearman correlation: average size of errors, and how well the predicted ranking matches the measured ranking. · level: research-level
- Matched keywords: molecular, drug discovery

<details><summary>Original abstract</summary>

Fault-tolerant quantum computing (FTQC) could improve molecular electronic-structure predictions, but its near-term value for drug discovery requires experimentally grounded targets. We develop a quantum-classical workflow for predicting glutathione (GSH) reactivity of covalent warheads and benchmark activation free energies against measurements for 50 compounds. Density functional theory (DFT) gives a mean absolute error (MAE) of 6.0 kcal/mol and systematically underestimates reaction barriers. Coupled-cluster singles and doubles with complete-basis-set correction (CCSD/CBS) lowers the MAE to 1.9 kcal/mol and gives a Spearman rank correlation of 0.70. For four diverse warheads, density matrix renormalization group (DMRG) calculations extrapolated to infinite bond dimension reveal coupled-cluster correlation-energy errors of up to 7 kcal/mol. Nevertheless, reactant and transition-state errors largely cancel, keeping barrier errors at or below 0.6 kcal/mol across these cases. Thus, accurate barriers alone do not establish that coupled-cluster correlation energies are accurate, and the extent of cancellation cannot be known in advance. We use these results to define an Additive-Subtractive Composite Reaction-Energy (A-SCORE) workflow that combines full-system coupled-cluster energies, complete-basis-set corrections, active-space corrections, and DFT thermal and entropic contributions. The active-space correction maps to quantum phase estimation. Resource estimates for four transition states span 247-1224 logical qubits, depending on the space-time tradeoff; even the largest active space (84 electrons in 59 orbitals) requires 426 logical qubits at maximum batching, suggesting that all targets may fall within the logical-qubit budgets projected for near-term FTQC hardware. These results establish GSH reactivity as an experimentally validated benchmark for FTQC in drug discovery.

</details>

### [Force-Field-Aligned Equivariant Path Complex Neural Networks for Learning Interatomic Potentials](https://arxiv.org/abs/2612.16752)
*Long Nguyen, Cuong Pham, Kelin Xia et al.* · `cs.LG` · arXiv:2612.16752v1 · relevance 0.28

- **In one sentence**: EPiC is an E(3)-equivariant path complex neural network that lifts molecules into atoms, pairs, angles, and torsions with typed relations, for predicting energies, forces, and future atomic positions.
- **In plain words**: This paper proposes a new neural network for predicting how molecules behave: how much energy a molecule's shape holds, and what forces push its atoms. Instead of only looking at pairs of atoms, the model also explicitly tracks groups of atoms that form angles and twisted bonds, the many-body arrangements that real force fields rely on. The authors report that it performs competitively on standard molecular benchmarks, though the text gives no detailed comparison here.
- **Why it matters**: Accurate, fast force predictions are central to molecular simulation for chemistry and materials, and this work tries to build the physics of those force fields directly into the network's structure. Its practical impact is unclear from the text alone, since it reports only that results are competitive.
- **Background needed**: - Interatomic potential / force field: a rule that gives a molecule's energy from its atom positions; forces are its negative gradient.
- Graph neural network: a model that passes messages between connected atoms (pairs).
- Higher-order / topological deep learning: models that also represent groups of more than two items (angles, torsions) as their own objects.
- Equivariance (E(3)): predictions rotate, move, and mirror along with the molecule, so the model does not depend on how it is oriented.
- Conservative forces: forces derived from an energy, so they are consistent with energy conservation.
- Benchmarks MD17 / rMD17: standard datasets of molecular dynamics trajectories used to test force prediction. · level: research-level
- Matched keywords: molecular, force field

<details><summary>Original abstract</summary>

Graph neural networks naturally model pairwise interactions but do not explicitly represent the hierarchy of many-body configurations underlying molecular force fields. Topological deep learning provides higher-order computational domains, but molecular path complex models mainly target invariant prediction, while general equivariant frameworks lack force-field-specific path relations. We introduce EPiC, a force-field-aligned E(3)-equivariant path complex architecture for molecular energy, force, and future position prediction. EPiC lifts a molecular configuration into rank-0 atoms, rank-1 local pairs, rank-2 angle paths, and rank-3 torsion paths, and equips them with typed relations that explicitly encode pairwise, angular, proper-torsion, improper-torsion, selected five-body, and cross-rank interactions. Relation-specific invariant geometry is integrated with path complex message passing, while equivariant coordinate updates preserve translation, rotation, and reflection symmetries. The resulting backbone supports invariant energy prediction with conservative forces and direct equivariant position prediction. We establish the permutation and E(3) symmetry properties of EPiC and characterize the primitive interaction orders induced by its typed path relations. Experiments on MD17, rMD17, chemically diverse force field benchmarks, and molecular future position prediction demonstrate competitive performance, highlighting the benefit of making interaction order, atom roles, and geometric context explicit within a unified higher-order representation.

</details>

## Biochemistry

### [PIP3-mediated relief of autoinhibition licenses PDK1 autoactivation](https://www.biorxiv.org/content/10.64898/2026.12.07.771854v1)
*Piëch, L.; Antonioli, S.; De Guzman, L. I. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.07.771854 v1 · relevance 0.08

- **In one sentence**: This paper proposes a structural model in which the PH domain of PDK1 autoinhibits its kinase domain, and shows that PIP3 lipid binding relieves this inhibition via the PH-kinase linker, enabling dimerization, membrane engagement and autophosphorylation.
- **In plain words**: Cells use a signalling enzyme called PDK1 to pass messages that control growth and division, but how PDK1 itself gets switched on has been disputed. This study proposes that PDK1 folds so one of its parts blocks its active site, and that a fat-soluble signal molecule (PIP3) on the cell membrane releases that block. The authors report that a few single-point changes break the blocking contact, and that the activation steps they describe depend on PIP3 in a lab system and in cells.
- **Why it matters**: Understanding how PDK1 is switched on matters because it sits in the PI3K growth-signalling pathway, which is relevant to cancer and other diseases. The authors suggest the structural detail could guide more specific allosteric inhibitors, though that is a proposal, not something the text demonstrates.
- **Background needed**: - Kinases are enzymes that add phosphate groups to other proteins, acting as switches in signalling.
- PDK1 is a 'master' kinase that activates several downstream kinases in the PI3K pathway.
- PIP3 is a lipid on the inner cell membrane that recruits signalling proteins.
- PH (pleckstrin homology) domains are protein parts that often bind membrane lipids.
- Autoinhibition means a protein's own part blocks its active site until a signal removes the block.
- Dimerization means two protein copies pairing up; autophosphorylation means a kinase phosphorylating itself.
- Nanodiscs are small lipid disc particles used to mimic a membrane in the lab.
- Allosteric inhibitors bind away from the active site yet still block function. · level: research-level

<details><summary>Original abstract</summary>

3-phosphoinositide-dependent kinase 1 (PDK1) is a key signal transducer in the PI3K pathway, which regulates cellular growth and proliferation. Despite its designation as a master kinase that regulates several downstream effector kinases, it remains controversial how PDK1 activity itself is regulated. In this study, we elucidate how phosphatidylinositol-3,4,5-trisphosphate (PIP3) drives kinase activation by relieving PDK1 autoinhibition. We present a structural model of the autoinhibited conformation in which the Pleckstrin homology (PH) domain inhibits the kinase domain and demonstrate that single point mutations are sufficient to disrupt the inhibitory interface. We establish a direct mechanistic link between relief of autoinhibition and activation of PDK1 via dual, but mutually exclusive roles of the PH-kinase interdomain linker. Relief of autoinhibition liberates the linker from its autoinhibitory conformation, thereby promoting dimerization and activation of PDK1. We demonstrate that the autoinhibited conformation is sterically incompatible with membrane engagement, establishing a direct link between PIP3 binding and PDK1 activation. In vitro reconstitution of PDK1 activation on lipid nanodiscs demonstrates that autophosphorylation is strictly dependent on PIP3. In cells, we show that autoinhibited PDK1 is primarily cytoplasmic, while a constitutively active point mutant is localized to the plasma membrane. Our findings establish a mechanistic framework for the activation of PDK1 by PIP3 and provide a structural foundation for the development of more specific allosteric inhibitors with both chemical biology and therapeutic potential.

</details>

### [Local Destabilization Yields Substrate-Specific Alterations in Disease Variants of Human Glutamine Synthetase](https://www.biorxiv.org/content/10.64898/2026.12.06.771785v1)
*Mejia, E.; Tecson, M. C. B.; Martinez, K. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.06.771785 v1 · relevance 0.08

- **In one sentence**: Cryo-EM structures of apo, turnover and transition-state complexes (2.2–2.8 Å) plus kinetics and thermal stability show that four disease-linked variants at R324 and R341 of human glutamine synthetase raise substrate KM through local, state-specific disorder rather than global destabilization.
- **In plain words**: Human glutamine synthetase is an enzyme that makes glutamine and helps the body remove ammonia; some inherited mutations in it cause severe, often fatal disease. The authors studied four such mutations at two positions and found that the enzyme still works at nearly normal top speed, but binds one of its two key substrates much less well. Structural snapshots show that each mutation disturbs a different small region of the enzyme at a different step of its reaction.
- **Why it matters**: It explains how a disease-causing change can weaken an essential enzyme without breaking it apart, which may help in understanding similar variants in other large enzymes. The text does not describe any treatment or clinical application, so its link to therapy is an open question.
- **Background needed**: - Enzymes speed up chemical reactions; their activity depends on shape and flexibility.
- KM is a measure of how tightly an enzyme grabs its substrate; a higher KM means weaker binding.
- kcat is the maximum turnover rate once substrate is bound.
- Glutamine synthetase assembles into a ring-like complex of 10 subunits (a decamer) and uses glutamate and ammonia to make glutamine.
- Cryo-electron microscopy (cryo-EM) freezes molecules and images them to build 3D atomic models.
- Transition state is the brief high-energy intermediate during a reaction; structures of it show how the enzyme acts mid-reaction.
- Differential scanning fluorimetry measures how much heat it takes to unfold a protein. · level: research-level

<details><summary>Original abstract</summary>

Disease-associated variants of essential enzymes diminish, but do not eliminate, activity, making them natural probes of how sequence shapes the conformational landscape that governs catalysis. Human glutamine synthetase (GS), the sole enzyme of de novo glutamine synthesis and a major route of ammonia detoxification, carries pathogenic variants that cause severe, often fatal, disease. Here, we combined steady-state kinetics, differential scanning fluorimetry, and matched cryo-electron microscopy (cryo-EM) structures of apo, turnover, and transition-state complexes between 2.2 - 2.8 [A] resolution to define how four variants at R324 and R341 impair GS. All variants assembled into decameric complexes with kcat values within 3.3-fold of wild-type and displayed only modest changes in thermal stability;yet, each mutation raised the KM for a specific substrate by up to 36-fold. The R341C variant led to disorder in Helix8, the substrate-gating E-flap, and adjacent regions, which form the glutamate binding site, in the apo and turnover states, but, adopted a wild-type-like transition state, accounting for its 28-fold increase in KM,Glu with unimpaired kcat. R324C instead largely preserved wild-type-like apo ground state but induced heterogeneity in the {beta}-grasp loop covering the ammonia binding site specifically in the transition state, consistent with its 36-fold increase in KM,NH4+. Additionally, R324C partially dissociated the decamer into constituent pentamers. These results show that these pathogenic GS variants act through local, state-specific structural disorder rather than global destabilization, and they illustrate how matched, multi-state cryo-EM datasets can resolve the local conformational changes that underlie disease in large enzymes.

</details>

## Pharmacology and drug discovery

### [Biochemical characterization of Wuchereria bancrofti vaccinia-related kinase identifies chemical starting points with antiparasitic activity against filarial parasites](https://www.biorxiv.org/content/10.64898/2026.12.08.772196v1)
*Sulyman, A. O.; Ruiz Perez, M.; Partridge, F. A. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.08.772196 v1 · relevance 0.04

- **In one sentence**: Biochemical characterization of Wuchereria bancrofti vaccinia-related kinase (Wb-VRK), with three small-molecule inhibitors that block the enzyme and kill Brugia malayi microfilariae in a phenotypic assay.
- **In plain words**: Filarial worms cause lymphatic filariasis, a disabling neglected tropical disease, and current drugs do not reliably kill the adult worms. This study looked at an enzyme from the worm, a kinase called VRK, as a possible drug target. The researchers made the enzyme in the lab, screened a library of kinase-blocking compounds, and found three that slow it down and also reduce the activity of worm larvae grown in culture.
- **Background needed**: - Filarial nematodes are parasitic roundworms spread by insects; they cause lymphatic filariasis and other diseases.
- Microfilariae are the young larval stage of these worms, often used as a laboratory stand-in for testing drugs.
- Kinases are enzymes that switch other proteins on or off by adding phosphate groups; they are common drug targets.
- VRK (vaccinia-related kinase) is a kinase that the text says is essential for worm development, reproduction and survival.
- IC50 is the concentration of a compound needed to halve an enzyme's activity; lower means more potent.
- ATP-competitive inhibitors block the same site where the cell's energy molecule ATP binds.
- Differential scanning fluorimetry detects compounds that bind a protein by measuring how much they raise its melting temperature.
- Molecular docking is a computer method that predicts how a small molecule fits into a protein. · level: research-level

<details><summary>Original abstract</summary>

Filarial nematodes are responsible for debilitating neglected tropical diseases, including lymphatic filariasis, and there is a need for new therapeutic targets and macrofilaricidal agents. Vaccinia-related kinase (VRK) is a serine/threonine protein kinase with essential roles in nematode development, reproduction and survival, but its potential as a therapeutic target in filarial parasites has not been explored. Here, we biochemically characterized VRK from Wuchereria bancrofti (Wb-VRK), and identified small-molecule inhibitors that inhibit Wb-VRK and have activity against the closely related human filarial pathogen, Brugia malayi, in a phenotypic assay. Recombinant Wb-VRK was expressed, purified and demonstrated ATP-dependent kinase activity, with an apparent ATP Km of 84 {micro}M. Screening of the opnMe kinase compound collection using differential scanning fluorimetry identified Wb-VRK binders, three of which produced thermal shifts greater than 2.5 {degrees}C. Subsequent biochemical analysis identified BI-605906, BI-4732 and BI-8128 as concentration-dependent inhibitors of Wb-VRK, with IC50 values of 4.0, 1.8 and 1.6 {micro}M, respectively. BI-605906 preferentially inhibited Wb-VRK over human VRK1, whereas BI-4732 and BI-8128 inhibited both kinases. ATP competition experiments supported an ATP-competitive mechanism of inhibition. All three compounds with Wb-VRK inhibitory activity in biochemical assays were also active against B. malayi microfilariae, in both a motility and 3-(4,5-dimethylthiazol-2-yl)-2,5-diphenyltetrazolium bromide (MTT) assay, a measure of metabolic activity, which is a proxy for viability. The potency in the phenotypic assay tracked biochemical activity suggesting an on-target effect via VRK. Molecular docking predicted binding within the ATP-binding cleft and identified differences in the predicted interactions of BI-605906 with the parasite and human kinase that may contribute to its selectivity. These findings establish Wb-VRK as a tractable biochemical target and identify chemical starting points with preliminary antiparasitic activity, providing a basis for further investigation and development of filarial kinase inhibitors.

</details>

### [Variations in the Inhibition of Human, Mushroom, and Bacterial Isozymes of Tyrosinase](https://www.biorxiv.org/content/10.64898/2026.12.05.771629v1)
*Jin, W.; Yuan, Y.; Ziora, Z. M. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.05.771629 v1 · relevance 0.04

- **In one sentence**: The paper compares how reported tyrosinase inhibitors and resorcinol derivatives behave against human, mushroom, and bacterial forms of the enzyme, after expressing human and bacterial tyrosinase in the lab.
- **In plain words**: Tyrosinase is an enzyme that helps make melanin, the pigment behind skin color. Drug researchers often screen candidate blockers using the mushroom version of the enzyme because it is cheap and easy to get, even though the human version is what matters for skin treatments. This study expressed the human and a bacterial version and compared how the same set of inhibitors performed against all three.
- **Why it matters**: Many published inhibitor studies rely on mushroom tyrosinase, so if its results do not carry over to the human enzyme, a large part of that screening work may point in the wrong direction. The authors also note possible relevance to melanoma and Parkinson's disease, though the text itself does not develop those links.
- **Background needed**: - Tyrosinase: a copper-containing enzyme that drives the first steps of melanin production.
- Hyperpigmentation: patchy skin darkening, a main target for tyrosinase-blocking drugs.
- Mushroom tyrosinase (mTYR): a cheap, widely sold stand-in used in early screening.
- Inhibitor: a molecule that slows or blocks an enzyme's activity.
- Isozyme/isoform: a version of the same enzyme from a different species or source.
- Resorcinol derivatives: a family of related small chemical compounds tested as inhibitors here.
- Structure-activity relationship: how changes in a molecule's shape and chemistry change its effect.
- Expression: producing a protein in host cells (here, lab-grown bacteria or similar systems) so it can be studied. · level: intermediate

<details><summary>Original abstract</summary>

Tyrosinase is a copper-containing enzyme found in animals, plants and microorganisms which controls the synthesis of melanin, via hydroxylation of monophenols to o-diphenols and oxidation of o-diphenols to their corresponding o-quinones. Human tyrosinase is a key biological target to treat hyperpigmentation, with inhibitors also attracting attention for potential as therapeutics for melanoma and Parkinson's disease. However, screening for new tyrosinase inhibitors widely uses mushroom tyrosinase (mTYR) as a substitute for the human isoform due to the limited accessibility of hTYR and widespread commercial availability of mTYR. The approach is based on the rationale that the highly conserved nature of the copper-containing active pocket would provide consistent structure-activity relationships across tyrosinase isoforms, regardless of the intended therapeutic target. However, a number of inhibitors developed through this strategy have shown poor activity when tested against human tyrosinase (hTYR), raising concerns about the applicability of mTYR as a reliable model to develop hTYR inhibitors. In this work, we successfully expressed both hTYR and a bacterial tyrosinase (bTYR), then compared the inhibitory activity of a set of reported tyrosinase inhibitors, as well as a set of resorcinol derivatives, against mTYR, hTYR and bTYR. The results show large variations in activity patterns across the different tyrosinases, demonstrating that the use of mTYR as a model for the routine screening of inhibitors (as seen in almost all published literature) is not a promising avenue for obtaining genuine human tyrosinase inhibitors.

</details>

## Computational and systems biology

### [Assessing the performance of symbolic regression on the recovery of mechanistic mathematical models of biological systems](https://www.biorxiv.org/content/10.64898/2026.12.08.772326v1)
*Sordo Vieira, L.; Sauro, H.; Sego, T. J.* · `systems biology` · bioRxiv doi:10.64898/2026.12.08.772326 v1 · relevance 0.20

- **In one sentence**: A benchmark study of how well symbolic regression recovers known ODE-based mechanistic models of systems-biology dynamics under noise, time-resolution, and sampling-sparsity constraints, with a blood-coagulation case study.
- **In plain words**: Biologists often describe how a living system changes over time using equations they choose in advance, based on assumptions. This paper tests a data-driven alternative, symbolic regression, which searches for equations that fit the observed data without fixing the form beforehand. The authors checked how often it recovered known models when data were noisy, sparse, or collected at coarse time intervals, and found that how often measurements were taken mattered most.
- **Why it matters**: It addresses a practical limit on using automated equation discovery with messy biological data, which matters for building interpretable models. The blood-clotting case study suggests the method can propose several candidate mechanisms that differ from an existing published model, though the text does not show these candidates are correct.
- **Background needed**: - Mechanistic model: a set of equations meant to reflect how a system actually works, not just fit its numbers.
- Ordinary differential equations (ODEs): equations describing how quantities change continuously over time, such as a chemical concentration.
- Symbolic regression: a search over possible mathematical expressions to find one that fits data while staying readable.
- Systems biology: the study of how many biological parts interact as a whole network.
- Sparse, noisy, low-resolution data: few measurements, with random error, taken at coarse time steps, which makes inference harder.
- Blood coagulation: the process by which blood forms clots; the study uses in vitro (lab-dish) experiments. · level: research-level

<details><summary>Original abstract</summary>

Mechanistic mathematical modeling of biological dynamical systems is a commonly used approach to formalize assumptions of the underlying biological system and to make predictions on how to manipulate such system. Such models are often made by rational assumptions of how the system works, with such assumptions often being made under opaque and underinformed conditions due to limited knowledge. Ordinary differential equations offer a commonly used framework to formalize dynamical models in systems biology. Symbolic regression offers a complementary, data-driven approach: search for mathematical expressions that explain observed dynamics while retaining an interpretable form, rather than choosing equations in advance, thus limiting a priori hypotheses of how the system works. However, symbolic regression in the field of system biology is challenged by sparse, noisy, and low-resolution data. To assess the robustness of symbolic regression in systems biology, we tested the performance of symbolic regression against a slate of mechanistic models from a variety of disciplines within systems biology, with increasing constraints related to observation noise, time-resolution, and sampling sparsity. We found that time resolution had the most critical effect on recovery of equations. In a case study using data from in vitro experiments in human blood coagulation and a prior model developed from that data, we found that symbolic regression can generate multiple empirically supported mechanistic models that explain clot formation through mechanisms that are distinct from the prior model.

</details>

### [TopGAE: A topology-informed regulatory influence-weighted graph autoencoder for gene regulatory network reconstruction from single-cell transcriptomics](https://www.biorxiv.org/content/10.64898/2026.12.07.771964v1)
*Priyadarshi, S.; Natarajan, K.* · `systems biology` · bioRxiv doi:10.64898/2026.12.07.771964 v1 · relevance 0.19

- **In one sentence**: TopGAE is a graph autoencoder that scores directed transcription factor-to-gene edges in gene regulatory networks inferred from single-cell RNA-seq data, using constrained allocation and bound-factor terms plus a joint link-prediction and masked-expression decoder.
- **In plain words**: Cells switch genes on and off through a web of regulators: some proteins (transcription factors) control other genes. This paper presents a computer method that tries to rebuild that web, including which direction each control runs, from noisy single-cell activity measurements. The authors report that their method outperformed eight other approaches on simulated data and on curated real datasets, and did better on human stem-cell perturbation experiments than using a chromatin-binding prior alone.
- **Why it matters**: Mapping which regulators control which genes is a central goal in understanding cell identity and disease, so better network reconstruction could help prioritise experiments. The text reports benchmark gains but does not show biological discoveries or independent validation beyond the datasets described, so its practical value remains to be tested by others.
- **Background needed**: - Gene regulatory network (GRN): a map of which transcription factors (proteins that switch genes on or off) act on which target genes.
- Single-cell RNA sequencing (scRNA-seq): measures gene activity in individual cells; data are sparse, with many zero readings from technical dropout.
- Prior network: an existing partial map (here, from chromatin binding data such as ChIP-seq) used as a starting point.
- Graph neural network / autoencoder: a machine-learning model that learns compressed representations of nodes and connections in a network, then reconstructs parts of it.
- Link prediction: guessing whether a connection exists between two nodes, here used to score regulator-gene edges.
- AUROC / AUPRC: standard scores for how well predicted edges rank true edges above false ones.
- Perturbation experiments: knocking down or overexpressing a regulator and measuring which genes change, used as a test. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing directed gene regulatory networks (GRNs) from single-cell RNA sequencing (scRNA-seq) data is difficult due to technical dropout, high sparsity and cellular heterogeneity. While supervised graph neural networks and autoencoder can leverage incomplete prior networks for representation learning, they aggregate neighbour embeddings, mask individual TF-influence on target genes and overfit these sparse priors over expression variation. Here, we present a topology-informed graph autoencoder (TopGAE) for directed GRN inference from single-cell transcriptomics. TopGAE scores each observed TF-gene edge using two constrained quantities derived from their joint representations (i) an allocation coefficient, normalised over the TFs of each target and (ii) positive, bound factor that independently modulates interaction strength. By keeping TF and gene embedding separate, TopGAE preserves regulatory asymmetry where target genes can pass messages back to their TFs. Furthermore, TopGAE includes a link-prediction-decoder that is optimised together with a feature decoder to reconstruct masked expression profiles, such that latent space retains both network topology and transcriptional state. Using simulated data, TopGAE recovered held-out interactions across six trajectory topologies and three network densities. Applying TopGAE to curated scRNA-seq data in 42 configurations, it provided highest performance (AUROC, AUPRC) among eight different methods, and under cell- and GRN-edge subsampling. Across hESC perturbations (13 TF-knockdown, 36 TF-overexpression), TopGAE scored higher perturbation-induced differential expression performance than with ChIP-seq prior alone. TopGAE offers a practical approach for integrating incomplete chromatin-priors with noisy single-cell expression profiles to infer context-specific regulatory interactions.

</details>

## Neuroscience

### [Understanding to what extent machine learning models for motor imagery decoding base their predictions on trustworthy neurophysiological markers](https://www.biorxiv.org/content/10.64898/2026.12.08.770144v1)
*Zorzet, B. J.; Peterson, V.; Milone, D. H. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.08.770144 v1 · relevance 0.09

- **In one sentence**: Audit of four deep learning and two classical decoders for left-versus-right motor imagery EEG across three public datasets, testing whether they rely on canonical mu/beta sensorimotor rhythms and central electrodes or on out-of-band and non-motor signal.
- **In plain words**: Brain-computer interfaces read brain signals from the scalp to tell what a person is imagining, such as moving their left or right hand, so they can control a device or support rehabilitation. This paper asks whether the computer programs that do this decoding are truly using the brain rhythms linked to movement, or are picking up other signals that happen to correlate with the task. The authors tested six decoders on data from 166 people across three public datasets and found that the answer depended mostly on how each experiment was run, not on the type of model.
- **Why it matters**: If a decoder reaches high accuracy by exploiting experimental shortcuts, it may not work for patients whose movement-related brain activity differs, which matters for neurorehabilitation. The paper argues that such decoders should be audited for which features they use and that experiments should be designed to avoid spurious cues. The text does not report how this would translate into clinical tools.</why>
<parameter name="background">- EEG (electroencephalography): recording electrical activity of the brain through electrodes placed on the scalp.
- Motor imagery: mentally rehearsing a movement without actually moving.
- Sensorimotor rhythms: oscillations in the mu (8–13 Hz) and beta (13–30 Hz) frequency bands over the motor cortex that change with movement and imagined movement.
- Decoder / classifier: a model that maps brain signal patterns to a label such as "left" or "right".
- Deep learning architectures (EEGNet, CTNet, ATCNet, SincNet): neural network designs tailored to EEG.
- Common spatial patterns (CSP): a classical method that finds spatial filters separating two classes of EEG.
- Ablation vs. isolation: removing a frequency band or electrodes from the input versus keeping only those, to see how much the model depends on them.
- Shortcut / spurious correlation: a model succeeding because of an unrelated feature of the experiment, such as the cue type.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Objective: To quantify the extent to which machine learning decoders for motor imagery (MI) brain-computer interfaces (BCIs) rely on canonical sensorimotor rhythms, namely (8--13 Hz) and {beta} (13--30 Hz), and on activity over the sensorimotor cortex, instead of non-sensorimotor signal components that may undermine their utility in neurorehabilitation. Approach: We evaluated four deep learning architectures (EEGNet, CTNet, ATCNet, and SincNet) alongside two classical common spatial pattern pipelines for within-subject left- versus right-hand MI decoding across three public electroencephalography (EEG) datasets (166 participants) differing in cue modality, cue persistence, and feedback. To disentangle feature reliance from intrinsic decoding capacity, we ablated or isolated +{beta} bands (8--30 Hz) and five central sensorimotor electrodes at test time in unconstrained models. Models were retrained on these isolated bands and electrodes. Main results: Reliance on +{beta} rhythms depended primarily on the dataset rather than on the model class. In the cohort with word cues and no feedback, removing +{beta} had minimal impact on nearly all models, whereas restricting inputs to +{beta} caused severe performance drops that persisted after retraining, indicating heavy reliance on out-of-band signals. In contrast, in both cohorts using arrow cues, both manipulations reduced accuracy across most models, with deep networks losing more under +{beta} isolation than ablation, showing that they combine sensorimotor rhythms with complementary out-of-band information. Spatially, restricting inputs to the five central electrodes lowered the accuracy of every model at test time, yet deep networks retrained on these electrodes largely recovered their baseline performance. Significance: High accuracy does not guarantee that motor imagery decoders rely on sensorimotor rhythms, as experimental protocols may introduce shortcuts that models exploit. It is hence critical for decoders intended for neurorehabilitation to be audited in terms of the features they rely upon, and for experimental protocols to be designed to avoid spurious correlations.

</details>

### [Information-guided neuronal sampling for efficient prediction of brain hemodynamics](https://www.biorxiv.org/content/10.64898/2026.12.08.772120v1)
*Singh, S.; Sendi, M. S.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.08.772120 v1 · relevance 0.09

- **In one sentence**: A study that uses active learning to pick which individual neurons to record from in awake mice, combining single-cell calcium imaging with brain-wide fMRI to predict local BOLD hemodynamic signals using small neuron subsets.
- **In plain words**: Modern recording tools can measure thousands of brain cells at once, but it is unclear which cells matter most for a given goal. The authors built a method that adaptively chooses which neurons to record, and tested it in awake mice by linking the activity of single cells to blood-flow signals seen in brain-wide scans.
- **Why it matters**: It suggests that a well-chosen handful of neurons can predict a brain-wide blood-flow signal nearly as well as the full population, which could make recordings cheaper and more efficient. The text reports mixed results: the advantage held under random time-point validation but was animal-dependent under stricter held-out-trial validation, and the mouse-level analysis covered only two of five animals, so the result is preliminary.
- **Background needed**: - Calcium imaging: a method that lights up neurons when they fire, letting researchers track single cells.
- fMRI / BOLD signal: functional MRI measures changes in blood oxygen as a proxy for brain activity, and these changes are slow and indirect.
- Active learning: a machine-learning approach where the model chooses which data points to collect next, to learn with fewer measurements.
- Predictive performance: how well a model's predictions match held-out measured data.
- Random time-point vs. held-out-trial validation: two ways of testing a model, with the second being the stricter test because whole trials are withheld.
- Expected model change: a selection criterion that favors the data point expected to most alter the model. · level: research-level

<details><summary>Original abstract</summary>

Advances in neural recording technologies have substantially increased measurement capacity, yet how to identify the most informative neurons for a specific biological objective remains unresolved. Here, we introduce an information-guided neuronal sampling framework integrating active learning with simultaneous single-cell calcium imaging and brain-wide functional magnetic resonance imaging in awake mice. Under random time-point-based validation, strategically selected subsets of 20 neurons recovered approximately 97% of full-population predictive performance for local blood-oxygen-level-dependent fluctuations, compared with 63% for random selection. Model-driven strategies outperformed diversity-driven approaches, highlighting the value of prioritizing target-specific predictive information over neuronal diversity alone. Under more stringent held-out-trial validation, these advantages were animal-dependent. Exploratory analyses in two of five mice showed that expected model change recovered 90% of full-population predictive performance using 12 and 14 neurons, compared with 27 and 28 neurons under random sampling, respectively. Our findings establish a computational foundation for information-efficient neural recording and motivate adaptive experimental systems that prioritize the predictive utility, rather than simply the quantity, of neuronal measurements.

</details>

## Genetics and genomics

### [Genome-wide CRISPR Screens Link β-glucocerebrosidase Regulators to the Genetic Architecture of Parkinson's Disease](https://www.biorxiv.org/content/10.64898/2026.12.10.773003v1)
*Roberts, M. A.; Andrews, S.; Puri, N. M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.10.773003 v1 · relevance 0.13

- **In one sentence**: Parallel genome-wide CRISPR knockout screens in wild-type and GBA1 E326K-variant cells identify positive and negative regulators of β-glucocerebrosidase (GCase) activity, which are then linked to PD GWAS heritability and to rare-variant burden in PD whole-genome sequencing cohorts.
- **In plain words**: Some people carry a variant in the GBA1 gene, which raises their risk of Parkinson's disease, yet most carriers never get the disease. This paper asks what other genes control how active the GBA1 enzyme (GCase) is inside cells, since that activity may decide who gets sick. The researchers switched off genes one at a time across the genome in cells with and without a weakened GBA1 variant, then checked patient genetic data for links to those genes.
- **Why it matters**: It points to a possible explanation for why GBA1 carriers differ in risk, and it suggests that genetic changes that boost enzyme activity may protect against Parkinson's. The text reports this as a first line of evidence; how strong and general it is would need follow-up in other cohorts and experiments.
- **Background needed**: - Parkinson's disease (PD) is a progressive brain disorder involving loss of dopamine-producing neurons.
- GBA1 encodes the enzyme glucocerebrosidase (GCase), which breaks down fats in the lysosome, the cell's recycling compartment.
- Heterozygous means a person carries one altered copy of a gene; "incomplete penetrance" means not everyone with the variant gets the disease.
- CRISPR knockout screens switch off genes one at a time to see which ones change a measured trait.
- GWAS (genome-wide association studies) find common genetic variants linked to disease across populations; "heritability" is the share of risk explained by genetics.
- Rare damaging variants are uncommon changes that disrupt gene function; "burden" compares how many such variants people carry across groups.
- E326K is a specific GBA1 variant that reduces GCase activity. · level: research-level

<details><summary>Original abstract</summary>

Heterozygous GBA1 variants are the most common genetic risk factor for Parkinson's disease (PD), yet only a minority of GBA1 variant carriers develop disease. This incomplete penetrance suggests that additional factors, including genetic modifiers, ultimately determine individual disease risk. One contributing factor may be endolysosomal GCase activity itself, whose regulation remains poorly understood. To identify positive and negative regulators of GCase activity, we performed parallel genome-wide CRISPR knockout screens in wild type cells and cells expressing a PD-linked GBA1 variant (E326K) that has reduced GCase activity, revealing shared and divergent genetic modifiers, including some that rescue variant activity. Screen hits define regions enriched for PD GWAS heritability and nominate potential causal genes at PD loci. Across several whole-genome sequencing cohorts, PD cases exhibit evidence of increased burden of rare, damaging variants in GCase enhancer genes and decreased burden of these variants in E326K-specific suppressor genes. Taken together, our results implicate GCase activity in PD through both common and rare genetic drivers, providing the first evidence that genetic variation boosting GCase activity is protective against PD.

</details>

### [LD score regression estimates are biased when indirect genetic effects contribute to trait variation](https://www.biorxiv.org/content/10.64898/2026.12.08.772432v1)
*Hatton, A.; EVANS, D. M.* · `genetics` · bioRxiv doi:10.64898/2026.12.08.772432 v1 · relevance 0.12

- **In one sentence**: The paper shows that LD score regression, which estimates SNP heritability and genetic correlation from GWAS summary statistics, is biased when indirect genetic effects (such as effects of relatives' genotypes) contribute to trait variation, and that genomic structural equation modelling can yield unbiased variance component estimates.
- **In plain words**: Researchers use a statistical shortcut, called LD score regression, to estimate how much of a trait's variation comes from genes and how strongly two traits share genetic roots, using only summary results from large genetic association studies. This paper argues that the shortcut assumes only a person's own genes matter, and shows that it gives predictably skewed answers when genes from relatives also influence the trait. The authors then describe how a related modelling approach, genomic structural equation modelling, can give unbiased estimates, including in the presence of hidden family or population relatedness.
- **Why it matters**: Many widely used heritability and genetic correlation estimates come from this method, so a systematic bias would affect how those numbers are interpreted. The text does not report how large the bias is in practice for any real trait, so its practical size remains unclear from this summary alone.
- **Background needed**: - SNP heritability: the share of trait variation explained by common genetic variants across the genome.
- Genetic correlation: how much two traits share genetic influences, on a scale from -1 to 1.
- GWAS (genome-wide association study): scans many people's DNA to find variants linked to a trait; "summary results" are the per-variant statistics published from such studies.
- Linkage disequilibrium (LD): nearby genetic variants tend to be inherited together; LD scores measure how much each variant is tied to its neighbours.
- Direct vs indirect genetic effects: direct effects are a person's own genes acting on their own trait; indirect effects come through relatives' genes, such as a parent's genotype shaping a child's environment.
- Cryptic relatedness: hidden genetic similarity between study participants that was not recorded.
- Structural equation modelling: a method for fitting networks of relationships between latent variables; genomic versions apply it to genetic data. · level: research-level

<details><summary>Original abstract</summary>

Linkage disequilibrium (LD) score regression is a method to estimate SNP heritability and genetic correlation between traits using summary results genome-wide association study (GWAS) data. However, the LD score estimator was derived under the assumption that only direct genetic effects contribute to heritable trait variation. In this manuscript we show that LD score estimators are biased by predictable amounts in the presence of indirect genetic effects. We demonstrate how genomic structural equation modelling can be used to obtain unbiased estimates of the variance components and their standard errors even in the presence of cryptic relatedness. The corollary is that unbiased estimates of the proportion of trait variance due to direct and indirect genetics effects and their covariances can be obtained from marginal summary results GWAS data.

</details>

## Cell and molecular biology

### [Temporal adaptations of neural stem cells drive brain sparing during fetal growth restriction](https://www.biorxiv.org/content/10.64898/2026.12.07.771965v1)
*Zhang, Y.; Serpente, P.; Mau, T. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.07.771965 v1 · relevance 0.16

- **In one sentence**: In mouse-style maternal malnutrition and hypoxia models of fetal growth restriction, slowed neurogenesis preserves radial glia, and an Atf4-Ddr2 pathway in these neural stem cells is reported to be needed for brain sparing and later catch-up neurogenesis.
- **In plain words**: Some babies grow more slowly in the womb, and their brains often still get priority over the rest of the body; this is called brain sparing. This paper studies how the developing brain manages this in two experimental models of poor fetal growth, one based on maternal malnutrition and one on low oxygen. The authors report that the brain slows the pace at which it makes new neurons early on, which keeps its stem-like cells in reserve so that later-made neurons and glia can catch up.
- **Why it matters**: Fetal growth restriction affects about one in seven pregnancies, according to the paper, so understanding the brain's protective response matters. The paper points to a specific molecular chain (Atf4 turning on Ddr2) that could in principle be a future target, but the text does not show any treatment or clinical application, so that link remains speculative.
- **Background needed**: - Fetal growth restriction: a fetus that grows smaller than expected in the womb.
- Brain sparing: the body's redirection of nutrients and growth toward the brain at the expense of other organs.
- Neurogenesis: the process of generating new nerve cells.
- Radial glia: stem-like cells in the developing brain that both divide to make new cells and guide newborn neurons to their places.
- Atf4: a protein that switches on genes in response to cellular stress, such as low nutrients or oxygen.
- Ddr2: a cell-surface receptor protein that signals to cells; here it is reported to be needed for radial glia to keep dividing.
- Animal models: laboratory animals (here, rodent-type models implied by the study design) used to mimic human conditions. · level: research-level

<details><summary>Original abstract</summary>

Fetal growth restriction affects one in seven pregnancies. It is often accompanied by brain sparing - a compensatory redistribution of growth that prioritizes the brain over peripheral organs. This is a critical adaptive response but its underlying mechanisms remain unclear. Here, we examine brain sparing in maternal malnutrition and hypoxia models of fetal growth restriction. In both models, we find that the embryonic tempo of neurogenesis is slowed. This strategy conserves proliferative neural stem cells (radial glia), enabling late-born progeny neurons and glia to catch up during subsequent development. Mechanistically, brain sparing requires induction of Activating Transcription Factor 4 (Atf4) in radial glia. In turn, Atf4 upregulates Discoidin Domain Receptor Tyrosine Kinase 2 (Ddr2), which is critical for sustaining radial glial proliferation and catch-up neurogenesis. These findings identify a molecular mechanism for brain sparing, revealing how neural stem cells temporally adapt to metabolic stress to safeguard the developing brain.

</details>

### [Cryo-EM and cryo-ET reveal organelle-scale spiral filaments of a malaria parasite dynamin-related protein for membrane fission](https://www.biorxiv.org/content/10.64898/2026.12.08.766550v1)
*Riccio, A. A.; Rahman, A.; Bouvette, J. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.08.766550 v1 · relevance 0.14

- **In one sentence**: Cryo-EM and cryo-ET structures show that the malaria parasite dynamin-related protein PfDyn2 assembles into large spiral filaments whose diameter matches target organelles, and that these filaments are sufficient to drive membrane fission.
- **In plain words**: This paper looks at a protein from the malaria parasite that helps cut membranes apart, the way a tiny ring of cord can pinch a balloon in two. The authors show that this protein wraps itself into large spiral coils, and that the coils are enough on their own to split membranes. Using frozen-sample imaging at near-atomic and three-dimensional scales, they describe how the coils are built and how their size relates to the size of the organelles they cut.
- **Why it matters**: Dynamin-related proteins are central to cell processes such as taking material into cells and dividing organelles, so knowing how they build wide filaments for large structures adds to basic cell biology. The text does not establish any medical or therapeutic application; any link to malaria biology would need further work.
- **Background needed**: - Membrane fission: splitting one membrane into two, for example when a vesicle pinches off or an organelle divides.
- Dynamin-related proteins (Drps): a family of proteins that form rings or spirals around membranes and constrict them.
- Oligomerization: many copies of a protein joining together into a larger assembly.
- Cryo-electron microscopy (cryo-EM): imaging of samples frozen in ice to determine protein structures at near-atomic detail.
- Cryo-electron tomography (cryo-ET): building 3D images of whole frozen cellular structures from many tilted views.
- Alpha-helices: spiral-shaped segments of a protein chain; the paper reports that repositioning of these is linked to larger filament diameter.
- Rung-offset spiral: a description of how the protein subunits are arranged along the spiral. · level: research-level

<details><summary>Original abstract</summary>

Dynamin-related proteins (Drps) catalyze membrane fission in key processes including endocytosis and organelle division, acting at sites ranging from narrow necks of endocytic vesicles to large multi-membrane organelles. However, the structural principles governing how Drps assemble large-diameter filaments for organelle fission remain unknown. Here, we show the malaria parasite Drp, PfDyn2, forms large spiral filaments and is sufficient for fission. A cryo-electron microscopy structure identifies oligomerization interfaces, and comparative analysis suggests that repositioning of -helices is associated with increased diameter. Cryo-electron tomography reveals spiral filaments in a rung-offset organization with diameters comparable to target organelles, with implications for membrane constriction and fission. Together, these findings provide structural insight into how Drps assemble spiral filaments of distinct diameters for fission across membrane substrates of different scales.

</details>

## Immunology and microbiology

### [DHX36 binds abasic sites and prevents cGAS-mediated immune detection](https://www.biorxiv.org/content/10.64898/2026.12.07.771726v1)
*Pandya, P.; Zhang, Y.; Newcomb, E. S. P. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.07.771726 v1 · relevance 0.11

- **In one sentence**: dU-containing DNA fails to activate cGAS; SMUG1 excises dU to create abasic sites that DHX36 recognizes, unwinding the DNA and dampening cGAS-driven IFN-β induction, with DHX36 loss restoring immune activation.
- **In plain words**: Cells have sensors that detect stray DNA in the cytoplasm and switch on an immune alarm, which helps fight infections and tumors. This paper looks at a rare, unusual DNA building block, 2'-deoxyuridine (dU), that builds up in cancer DNA after certain chemotherapy drugs or enzyme activity. The authors report that dU-containing DNA does not set off the alarm, because a repair enzyme removes the dU and a helicase protein called DHX36 recognizes the resulting gap and unwinds the DNA, which holds back the sensor; removing DHX36 restored the alarm.
- **Why it matters**: It suggests a possible way that tumors avoid immune detection after DNA-damaging chemotherapy, and that blocking DHX36 might boost immunotherapy. The text is only an abstract, so the strength of the evidence, the experimental systems used, and whether this works in patients are not shown here.
- **Background needed**: - cGAS is a cytosolic sensor that detects DNA where it should not be and triggers interferon-β (IFN-β), an antiviral and anti-tumor immune signal.
- 2'-deoxyuridine (dU) is a normal-looking DNA letter that is usually a misincorporated or deaminated form of a standard letter; it can accumulate in cancer DNA, especially with antimetabolite chemotherapy.
- SMUG1 is a DNA repair enzyme that removes dU, leaving an "abasic site" (a gap with no base).
- DHX36 is a helicase, an enzyme that unwinds double-stranded DNA or RNA.
- Immunotherapy works partly by getting the immune system to recognize tumors; this study links DNA damage to that recognition. · level: research-level

<details><summary>Original abstract</summary>

Cytosolic DNA activates cGAS-dependent innate immune responses, including interferon-{beta} (IFN-{beta}) production, essential for controlling infection and tumor growth. The noncanonical base 2'-deoxyuridine (dU) is prevalent in the cancer genome due to incorporation during antimetabolic chemotherapy and cytidine deaminase activity, yet its impact on immune activation remains unexplored. We show that dU-containing DNA fails to activate cGAS. Instead, dU is excised by SMUG1, generating abasic sites that are recognized by the DHX36 helicase, which unwinds the DNA and antagonizes cGAS activation. Disruption of DHX36 restores immune activation by dU-containing DNA. These findings identify DHX36 as a suppressor of DNA sensing and a potential target to enhance immunotherapy, particularly in the context of dU-inducing chemotherapeutics.

</details>

### [Local and systemic immune responses following challenge with human vaginal bacteria in gnotobiotic and germ-free mice](https://www.biorxiv.org/content/10.64898/2026.12.07.772057v1)
*Mejia, M. E.; Ogilvie, L.; Branthoover, H. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.07.772057 v1 · relevance 0.10

- **In one sentence**: Mouse study testing how human vaginal bacteria (including health-linked Lactobacillus crispatus and the pathobionts group B Streptococcus and Prevotella bivia) shape local vaginal, uterine and splenic immune responses in germ-free and humanized-microbiota mice.
- **In plain words**: The vaginal microbiome is the community of bacteria living in the vagina, and in women without protective Lactobacillus it can be varied and linked to infection and symptoms. This study used mice raised without any microbes, and mice given human vaginal bacteria, to see how those microbes affect local and whole-body immune cells. The researchers found that the mouse models did not keep stable communities like those in human vaginas, but brief exposure to microbes still changed some immune cell patterns.
- **Why it matters**: It points to how the vaginal microbiome might influence immunity beyond the vagina, including the spleen, which matters for infection defence and reproductive health. The text itself says the murine models have limits in copying human vaginal communities, so its value lies mainly in showing what these models can and cannot be used to test.
- **Background needed**: - Germ-free mice are raised with no microbes, so they show what immunity looks like without microbial input.
- Gnotobiotic or humanized mice are given known or human-derived microbes to study their effects.
- Lactobacillus crispatus is a bacterium linked to a healthy vaginal environment.
- Group B Streptococcus and Prevotella bivia are pathobionts: normally present bacteria that can cause disease under some conditions.
- Neutrophils, Siglec-F+ myeloid cells and splenic B cell subsets are immune cell types measured in the study.
- The abstract is brief and gives no effect sizes, so specific magnitudes of the findings cannot be reported here. · level: research-level

<details><summary>Original abstract</summary>

In the absence of health-associated Lactobacillus, the human vaginal microbiota may comprise diverse communities, often accompanied by pathobiont colonization and symptoms. Yet, how endogenous vaginal microbes shape mucosal immunity at baseline and following pathobiont exposure remains poorly understood. To investigate this, we generated humanized vaginal microbiota mice by colonizing germ-free (GF) mice with pooled human vaginal communities (HVM) or primarily human vaginal Lactobacillus isolates (HVML). Neither model established persistent communities resembling the human vaginal microbiota. We therefore examined how transient microbial exposure influences mucosal and systemic immunity by administering health-associated L. crispatus or the pathobionts group B Streptococcus (GBS) or Prevotella bivia to GF mice or an established humanized microbiota (HMb) mouse line. Bacterial burdens and immune cell populations in vaginal, uterine, and splenic tissues were assessed over time. Following microbial challenge, GF mice exhibited altered vaginal neutrophil dynamics and reduced uterine Siglec-F+ myeloid frequencies compared with HMb mice. Despite transient colonization, vaginal microbial exposure resolved differences in splenic B cell subsets between GF and HMb mice, supporting that mucosal microbial interactions can influence systemic immunity. These findings highlight the limitations of murine models in recapitulating the human vaginal microbiota while also demonstrating their utility for investigating microbiota-driven immune responses.

</details>

## Cancer biology

### [CD40 agonism and epigenetic reprogramming enhance immunotherapy response in high-risk neuroblastoma](https://www.biorxiv.org/content/10.64898/2026.12.07.772100v1)
*Gao, A.; Reinthaler, S. N.; Feils, A. S. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.07.772100 v1 · relevance 0.05

- **In one sentence**: In mouse models of high-risk neuroblastoma, adding CD40 agonism and the epigenetic drugs guadecitabine and entinostat to anti-GD2 immunotherapy improved tumor control and survival, with single-cell and metabolic profiling of the tumor and its surroundings.
- **In plain words**: Neuroblastoma is a childhood cancer that often survives standard immune treatments, partly because tumor cells hide from the immune system. This study tested whether boosting immune signaling with a CD40 drug and resetting the tumor's gene switches with two epigenetic drugs could help. In mouse models, the combination with anti-GD2 therapy controlled tumors better and extended survival, and the authors report that it restored signals that help immune cells see the tumor.
- **Why it matters**: Children with high-risk neuroblastoma have poor outcomes even with anti-GD2 antibody therapy, so a way to make tumors more visible to the immune system is of clear interest. The results come from mouse and cell-based work, and the text does not establish whether this would work in patients.
- **Background needed**: - Neuroblastoma: a cancer of immature nerve cells, mostly in young children; high-risk cases often relapse.
- Anti-GD2 therapy: an antibody treatment that targets a sugar-marker (GD2) on neuroblastoma cells.
- CD40 agonism: drugs that activate the CD40 receptor on immune cells to boost an anti-tumor response.
- Epigenetics: chemical marks on DNA and its packaging that switch genes on or off without changing the DNA sequence. DNA methyltransferase and histone deacetylase inhibitors are drugs that alter these marks.
- MHC-I and antigen presentation: molecules that display pieces of a cell's proteins so immune T cells can recognize it.
- Syngeneic models: mice with immune systems matched to the tumor, used to study immunotherapy.
- Single-cell transcriptomics: measuring gene activity cell by cell to map cell types and states. · level: research-level

<details><summary>Original abstract</summary>

High-risk neuroblastoma remains a leading cause of pediatric cancer mortality despite anti-GD2 immunotherapy, owing in part to poor immunogenicity, defective antigen presentation, and an immunosuppressive tumor microenvironment. Here, we investigated whether CD40 agonism and epigenetic reprogramming could overcome mechanisms of immune resistance in high-risk neuroblastoma. In syngeneic flank and orthotopic high-risk neuroblastoma models, CD40 agonism augmented the antitumor activity of anti-GD2 therapy, while the addition of the DNA methyltransferase inhibitor guadecitabine and the histone deacetylase inhibitor entinostat further improved tumor control and survival. These epigenetic modifier inhibitors restored tumor expression of antigen-processing machinery and MHC-I in murine and human neuroblastoma models, consistent with reversal of immune-evasion programs. Single-cell transcriptomics, ex vivo live-tissue metabolic imaging, and flow cytometric analyses revealed extensive remodeling of tumor, stromal, and immune compartments, including shifts in tumor-cell states, fibroblast composition, extracellular matrix organization, and myeloid-cell activation programs. These changes were accompanied by broad metabolic reprogramming and preceded the delayed accumulation activated, cytotoxic CD8+ T-cells required for therapeutic efficacy. Collectively, these findings identify epigenetic reprogramming as a strategy that restores tumor immunogenicity and promotes coordinated remodeling of the tumor microenvironment, thereby enabling effective anti-GD2/CD40-based immunotherapy in high-risk neuroblastoma.

</details>

### [Patient-derived neuroendocrine tumour organoids reveal apoptotic vulnerabilities targeted by Cabozantinib and Pelcitoclax](https://www.biorxiv.org/content/10.64898/2026.12.08.769866v1)
*Wang, Z. Z.; Kale, J.; Kulathunga, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.08.769866 v1 · relevance 0.05

- **In one sentence**: Patient-derived organoids of gastroenteropancreatic neuroendocrine tumours show intact apoptosis (programmed cell death) and respond to BH3-mimetic drugs, with Pelcitoclax and Cabozantinib acting together to kill them in vitro.
- **In plain words**: Slow-growing hormone-producing tumours of the gut and pancreas are hard to shrink with current drugs, partly because there are few good lab models of them. The researchers grew three-dimensional "mini-tumours" (organoids) from patient samples and tested many drugs on them. They found the cells can still self-destruct, and that a drug called Pelcitoclax combined with Cabozantinib triggered strong cell death.
- **Why it matters**: The work suggests a possible new combination approach for low-grade neuroendocrine tumours that current treatments struggle to regress, and it points toward future clinical trials. The text is an abstract-level summary, so how well these lab findings carry over to patients is not shown here.
- **Background needed**: - Neuroendocrine tumours (NETs): slow-growing tumours arising from hormone-producing cells, here in the gut and pancreas (GEP-NETs).
- Organoids: small 3D cell clusters grown in the lab from a patient's own tumour tissue, used as test models.
- Apoptosis: programmed cell death, the cell's built-in self-destruct process.
- BH3-mimetics: drugs that block cell survival proteins, releasing the cell's apoptosis machinery.
- BIM: a pro-apoptotic protein that pushes cells toward death.
- MAPK/ERK: a growth-signalling pathway that tumour cells often use to keep dividing.
- Cabozantinib: an approved standard-of-care cancer drug; Pelcitoclax: a BH3-mimetic described as clinically well tolerated.
- Findings are from laboratory models; the text does not report patient outcomes. · level: research-level

<details><summary>Original abstract</summary>

Regression of low-grade, well-differentiated gastroenteropancreatic neuroendocrine tumours (GEP-NETs) remains challenging with current therapies, and therapeutic advancements have been hindered by a lack of robust preclinical models. Here, we established a large-scale, reproducible platform for generating GEP-NET patient-derived organoids (PDOs) that faithfully retain neuroendocrine marker expression and low proliferation rate. Functional drug screening revealed that GEP-NET PDOs are apoptosis-competent and sensitive to BH3-mimetics. Pelcitoclax, a clinically well-tolerated BH3-mimetic, synergised with the standard-of-care agent Cabozantinib to induce robust apoptosis in GEP-NET PDOs. Mechanistically, we show that Cabozantinib lowers the apoptotic threshold of NETs by suppression of MAPK/ERK signalling and upregulation of the BH3-only, pro-apoptotic protein BIM. Together, our findings highlight a novel therapeutic vulnerability of low-grade, well-differentiated GEP-NETs, prompting future clinical studies of combination regimens involving BH3-mimetics.

</details>

## Ecology and evolution

### [Contingency, parallelism, and polygenic adaptation underlie insecticide resistance in laboratory Drosophila populations](https://www.biorxiv.org/content/10.64898/2026.12.08.772266v1)
*Darwin, L. J.; Brown, C. P.; Lemieux, F. A. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.08.772266 v1 · relevance 0.11

- **In one sentence**: Experimental evolution in replicate Drosophila populations, with a shared population-splitting history, under insecticide or control selection, tracking whole-genome changes over 60 generations to test how history shapes polygenic adaptation.
- **In plain words**: This study asks whether a population's past shapes how it later adapts to a harsh condition. The researchers split fruit flies into related groups, exposed some to insecticide and others to no insecticide, and sequenced their genomes at several points over 60 generations. They found that adaptation mostly came from partial sweeps, where a gene variant rises in frequency but does not fully take over, and that which sweeps occurred depended partly on each population's history, though many were shared across populations.
- **Why it matters**: It offers a controlled look at how chance and history can steer evolution toward different genetic solutions, even when the selective pressure is the same. The text also points to several paralogous detoxification genes (copies of related genes) as involved, which may matter for understanding insecticide resistance in pest insects, though the text does not make broader claims about applications.
- **Background needed**: - Experimental evolution: keeping populations in the lab under controlled conditions and watching them change over generations.
- Selective sweep: when a beneficial genetic variant spreads and takes nearby DNA along with it; "partial" means it has not reached fixation.
- Polygenic adaptation: adaptation driven by many genes, each with a small effect, rather than one gene.
- Historical contingency: the idea that outcomes depend on the particular sequence of past events.
- Parallelism: independent populations evolving the same genetic changes.
- Standing variation: genetic differences already present in a population before selection begins.
- Paralogous genes: gene copies that arose by duplication within a genome and may share functions.
- Gene expression: how actively a gene is turned on, measured here as changes in its activity. · level: research-level

<details><summary>Original abstract</summary>

Adaptive evolution fundamentally depends on the genetic architecture of the trait under selection and the genetic variation available within a population. Accordingly, our understanding of the genetic basis of adaptation now spans a wide spectrum, from selective sweeps at a few independent loci to coordinated polygenic shifts across many. How this process unfolds across recently diverged populations is complicated by their unique demographic histories that form the genetic landscape from which evolution proceeds. Here, we use experimental evolution of increasingly divergent replicate populations of Drosophila to characterize the role of historical contingency in polygenic adaptation. Twelve pairs of large experimental populations, which shared a defined history of population splitting, were exposed to either control or insecticide selection and whole-genome sequenced at intermediate time points over 60 generations of evolution. We show that partial selective sweeps were the dominant mode of evolution and were contingent on a population's history, though many additional sweeps were parallel across diverged populations. Additionally, associated changes in gene expression implicated several paralogous detoxification genes in the evolution of insecticide resistance. Our results highlight how functional redundancy among genes and differences in standing variation create opportunity for historical contingency. This work more broadly contributes to our understanding of the genetic response to directional selection across closely related, but divergent populations and the factors that contribute to differences in their adaptive outcome.

</details>

### [Detecting constraints on mammalian gene order with a neutral model of genome evolution](https://www.biorxiv.org/content/10.64898/2026.12.08.772239v1)
*Moffett, A. S.; Di Pierro, M.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.08.772239 v1 · relevance 0.10

- **In one sentence**: The paper introduces SASQUATCH, a method that uses a branch-dependent correlated breakage model of gene order evolution, fit to microsynteny block sizes, to flag gene blocks whose order looks constrained by selection across therian (placental and marsupial) mammals, using human and possum comparisons.
- **In plain words**: Over millions of years, chromosomes get rearranged, so the order of genes along a chromosome drifts between species. This paper asks which stretches of genes have kept their order more than chance would predict, which would suggest natural selection is preserving them. The authors build a statistical "neutral" model of how gene order should change if nothing is selected, then look for blocks in human and possum genomes that deviate from it.
- **Why it matters**: The text reports that the candidate constrained blocks have shorter gaps between genes, more conserved genes, and more co-expressed genes than unconstrained blocks, and that the results agree with earlier reports that mammalian gene order evolves mostly neutrally. This is a methods paper with computational predictions; the text does not show experimental confirmation, so the functional meaning of the flagged regions remains to be tested.
- **Background needed**: - Genome: the full set of an organism's DNA, organized into chromosomes containing genes.
- Gene order / synteny: genes that sit together in the same order on chromosomes in two species; a "microsynteny block" is a short run of such genes.
- Neutral evolution: changes that occur by chance without affecting survival; a neutral model is the baseline of what chance alone would produce.
- Purifying selection: natural selection that removes harmful changes, so a constrained region changes less than expected.
- Therian mammals: placental mammals and marsupials, the group that includes humans and possums.
- Breakage model: a mathematical description of how chromosomes break and rejoin, rearranging gene order.
- Co-expression: genes that switch on and off together, often a hint of shared function. · level: research-level

<details><summary>Original abstract</summary>

We present a method, called SASQUATCH, which detects potential evolutionary constraints on gene order from comparative analyses of genomes. SASQUATCH relies on an analytical neutral model of gene order evolution, the branch-dependent correlated breakage model (CBM), which we develop here, fit to microsynteny block size distributions. SASQUATCH then detects deviations from the expected behavior under the neutral CBM to identify evolutionary constraints on gene order. Among microsynteny blocks between human and possum, we identify candidate blocks of genes that may be under evolutionary constraint throughout all therian mammals. As compared with unconstrained gene blocks, constrained gene blocks have shorter inter-gene distances, a higher degree of gene conservation, and a higher degree of gene co-expression. Our results are consistent with previous reports that gene order evolution in mammals is mostly neutral, while predicting regions of the ancestral mammalian genome that may be under purifying selection for their gene order. The branch-dependent CBM and SASQUATCH provide powerful tools to study many other aspects of genome evolution and gene-order based phylogenetics.

</details>

## Plant biology

### [Genotype-dependent differential chromatin accessibility and gene expression under salinity stress in chickpea](https://www.biorxiv.org/content/10.64898/2026.12.08.772170v1)
*Singh, S.; Garg, R.* · `plant biology` · bioRxiv doi:10.64898/2026.12.08.772170 v1 · relevance 0.16

- **In one sentence**: ATAC-seq mapping of open chromatin, combined with gene expression and activating histone mark data, compares salt-sensitive and salt-tolerant chickpea genotypes under control and salt-stress conditions.
- **In plain words**: Salt in soil harms crops like chickpea, and some varieties cope better than others. This study compared a salt-sensitive and a salt-tolerant chickpea variety, looking at which parts of their DNA are open and accessible (and so can be switched on) with and without salt. The authors linked those open regions to which genes were active, and found a few candidate genes tied to root growth, transport, cell wall changes and detoxification.
- **Why it matters**: Understanding why some crop varieties tolerate salt better could help breeders select or engineer more resilient chickpea, which is an important food crop. The text only describes candidate genes; it does not show that these genes cause the difference in tolerance, so the practical value is still to be tested.
- **Background needed**: - Chromatin: DNA wrapped around proteins; tightly packed regions are generally hard for gene switching machinery to reach.
- ATAC-seq: a lab method that finds regions of open, accessible chromatin across the genome.
- Histone marks: chemical tags on the proteins that DNA wraps around; some tags are linked to active genes.
- Gene expression: how much a gene is turned on, measured as the RNA it produces.
- Genotype: the genetic makeup of a particular variety or line within one species.
- Abiotic stress: non-living stress such as salt, drought or heat. · level: research-level

<details><summary>Original abstract</summary>

Upon exposure to abiotic stresses plants induce stress responses which in turn confers tolerance and better chances of survival. Within the same species, these responses can vary among different genotypes making them either susceptible or resilient to the stress conditions. Chickpea is one of the major crop plant whose growth and yield is impacted by various biotic or abiotic stresses with salinity being one of the major contributors. In this study, we selected salt-sensitive and salt-tolerant genotypes to understand the molecular mechanisms underlying salinity stress responses and the difference between the two genotypes that might contribute towards the differential response to salinity stress. We performed ATAC-seq to identify genome-wide accessible regions in both genotypes under control as well as salt-stressed conditions followed by integration with gene expression data to observe the role of regulatory elements in gene expression. We have also associated activating histone marks to investigate their association with accessible chromatin regions in the two genotypes under control and salt-stress conditions. The analyses identified few candidate genes associated with root growth, transporter activity, cell wall remodelling and detoxification processes that highlight the genotype-dependent stress responses in chickpea.

</details>

### [Thermal acclimation sustains photosynthesis in cotton through increased carboxylation capacity per unit Rubisco under low water availability](https://www.biorxiv.org/content/10.64898/2026.12.08.772465v1)
*Devkota, P.; Smith, N.; van Gestel, N.* · `plant biology` · bioRxiv doi:10.64898/2026.12.08.772465 v1 · relevance 0.08

- **In one sentence**: In two cotton species grown at two temperatures and two water levels, high growth temperature raised the thermal optimum of photosynthesis and increased Rubisco carboxylation capacity per unit of Rubisco, while low water changed the temperature shift of Vcmax and the RCA isoform response in a species-specific way.
- **In plain words**: Plants can adjust how they photosynthesize when it gets hotter, and this study asks how that works when water is also short, which often happens together with heat. The researchers grew two cotton species under warmer or cooler conditions and under more or less water, then measured how fast their leaves fixed carbon and how their key enzymes behaved. Warm-grown cotton kept photosynthesis at its growth temperature mainly by getting more work out of each unit of its main enzyme, Rubisco, rather than by making more of it.
- **Why it matters**: It suggests that heat acclimation in crops can rely on how efficiently existing enzymes work, not only on how much enzyme is present, which matters for breeding cotton for hot, dry fields. The text does not address yield or field performance, so its link to practical outcomes is unclear.
- **Background needed**: - Photosynthesis: the process by which plants turn light, carbon dioxide and water into sugars.
- Rubisco: the main enzyme that captures carbon dioxide in photosynthesis; it is often the limiting step.
- Vcmax and Jmax: standard measures of Rubisco's carboxylation capacity and of the light-driven electron transport that supplies energy; the "25" means values standardised to 25 °C.
- Thermal optimum: the temperature at which a process runs fastest; a higher optimum means the plant performs well at higher temperatures.
- Rubisco activase (RCA): a helper enzyme that keeps Rubisco active; it exists in several isoforms (versions), here called RCA-alpha and RCA-beta.
- Field capacity: the amount of water soil holds after drainage; 40% means a substantial water deficit.
- Pima and Upland: two commercially grown cotton species (Gossypium barbadense and G. hirsutum). · level: research-level

<details><summary>Original abstract</summary>

High temperature and low water availability frequently co-occur, yet how they jointly shape the biochemical basis of photosynthetic thermal acclimation is poorly studied. We grew Pima (Gossypium barbadense) and Upland (G. hirsutum) cotton at two growth temperatures (32/24 and 40/32 {degrees}C, day/night) and two water levels (80% and 40% field capacity), and measured temperature responses of light-saturated photosynthesis (Asat), maximum Rubisco carboxylation (Vcmax) and electron transport (Jmax) rates, together with Rubisco content and Rubisco activase (RCA) isoform expression. High growth temperature raised the thermal optimum of Asat by 1.3 {degrees}C and maintained Asat at growth temperature. Vcmax25 and Jmax25 increased by 49% and 40% without any change in Rubisco content, so apparent carboxylation capacity per unit Rubisco increased, while RCA- expression decreased 2.7-fold. Low water availability did not reduce Vcmax25 or Jmax25, but it constrained the upward shift in the thermal optimum of Vcmax and reduced Rubisco content only in plants grown at low temperature. Under low water availability, Upland shifted RCA expression from RCA- towards RCA-{beta}, whereas Pima did not. Thermal acclimation in cotton therefore relies on greater carboxylation capacity per unit Rubisco rather than greater Rubisco investment, with species-specific RCA regulation under water limitation.

</details>

## Bioengineering and synthetic biology

### [Inert decoy lipid nanoparticles for safer RNA therapies](https://www.biorxiv.org/content/10.64898/2026.12.08.772329v1)
*Patel, S. K.; Kim, D. M.; Chakraborty, K. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.08.772329 v1 · relevance 0.15

- **In one sentence**: The paper tests DIVERT, a co-injection of cargo-free "decoy" lipid nanoparticles (DIVERT-NP) with mRNA-loaded LNPs, which in mice shifts mRNA-LNP uptake from liver Kupffer cells toward hepatocytes and raises protein output and Cas9 editing without added liver toxicity.
- **In plain words**: Messenger RNA (mRNA) drugs are often packaged in tiny fat-based bubbles called lipid nanoparticles, but at effective doses these can strain the liver. The authors add empty "decoy" bubbles alongside the loaded ones, so that liver immune cells called Kupffer cells take up the decoys instead of the drug-carrying particles, letting more of the drug reach the liver's main cells, the hepatocytes. They report that this increased protein production and gene editing without extra liver damage.
- **Why it matters**: Liver side effects are a known limit on mRNA-LNP therapies, so a way to raise efficacy without raising toxicity could matter for clinical translation. The text reports animal-model results only, so whether the approach works safely in people is unknown.
- **Background needed**: - Lipid nanoparticles (LNPs): fatty microscopic capsules that carry RNA into cells; they are the delivery vehicle used in mRNA vaccines and some drugs.
- mRNA: a temporary genetic message that cells read to make a protein.
- Hepatocytes: the main functional cells of the liver.
- Kupffer cells: liver-resident immune cells that engulf foreign particles and can trigger inflammation.
- Hepatotoxicity / transaminases: liver injury, measured by blood enzyme levels.
- Endosomal escape: the step where a particle breaks out of the cell's internal compartments; linked to LNP toxicity here.
- Cas9: a gene-editing enzyme; "editing efficiency" is the share of target DNA changed.
- Protein corona: the layer of blood proteins that coats a particle and influences where it goes.
- Co-administration: giving two substances together. · level: research-level

<details><summary>Original abstract</summary>

Given the central role the liver plays in several biological processes, gene therapies targeting the liver have emerged over the past decade as a promising modality to treat conditions ranging from cardiovascular disease to metabolic disorders. Several nanomedicine approaches have been developed to deliver these gene therapies to the liver parenchyma, hepatocytes, in vivo. Amongst those approaches, mRNA-loaded lipid nanoparticles (mRNA-LNPs) have seen the most clinical adoption in recent years. However, mRNA-LNPs are not without toxicity concerns. In several early-stage clinical studies, doses that achieve therapeutic efficacy are often associated with elevations in hepatic transaminases, sometimes resulting in dose-limiting toxicities and limiting clinical translation. This hepatotoxicity is caused, in part, by the rapid sequestration of mRNA-LNPs by Kupffer cells, liver-resident phagocytes that produce inflammatory responses and reduce the delivery of gene therapies to hepatocytes. While some approaches have been proposed to enable the evasion of these phagocytes and thereby improve on-target efficacy, they require high doses, act systemically, or produce modest improvements in hepatocyte delivery. Therefore, there exists a need for more effective strategies to shift mRNA-LNPs away from Kupffer cells and towards hepatocytes without eliciting additional toxicity. Here, we present Decoy Inert Vehicles for Enhanced RNA Translation (DIVERT), a strategy involving the co-administration of cargo-free lipid nanoparticles alongside mRNA-loaded LNPs to improve the efficacy of hepatocyte-directed gene therapies without additional toxicity. First, we identify an optimized decoy nanoparticle formulation (DIVERT-NP) with a reduced amount of ionizable lipid as compared to its mRNA-loaded counterpart. DIVERT-NP is designed to effectively compete with mRNA-LNPs for cellular uptake in vivo without driving endosomal escape, a precursor of LNP-associated cytotoxicity. Next, we demonstrate that co-administration of DIVERT-NP rapidly shifts mRNA-LNP from Kupffer cells to hepatocyte populations and improves hepatic protein production through near-quantitative competition for uptake. We further demonstrate that effective redistribution of mRNA-LNP by DIVERT correlates with the maintenance of a protein corona profile, specifically the presence of opsonins and apolipoproteins, comparable to its mRNA-LNP counterpart. Finally, we demonstrate that this approach can double the production of secreted protein in a model of protein replacement therapy and can increase the gene editing efficiency of a Cas9-based therapy by more than double without additional hepatotoxicity. We present DIVERT-NP co-administration as a safe and generalizable approach to improve the efficacy of mRNA-LNP for gene therapies without additional hepatotoxicity, thereby decoupling toxicity and efficacy of mRNA-LNPs.

</details>

### [Engineering a generalist biosensor for medium-chain oleochemicals](https://www.biorxiv.org/content/10.64898/2026.12.07.771908v1)
*Talla, P.; Zhao, N. N.; Stoler, E. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.07.771908 v1 · relevance 0.10

- **In one sentence**: The paper reports an engineered version (MtrR-FAT) of the Neisseria gonorrhoeae repressor MtrR that works as a genetically encoded biosensor for medium-chain fatty acids, alcohols, diols and some monoterpene alcohols in E. coli.
- **In plain words**: Industry uses medium-chain oleochemicals (fat-derived chemicals with carbon chains of about 7 to 12 atoms) in lubricants, fuels and cosmetics, but making them efficiently is hard, and measuring the products usually requires slow lab equipment. The authors took a protein from a bacterium that normally responds to drugs, found it also reacts to these chemicals, and used machine learning to redesign it into a sensor that glows or changes signal when the chemicals are present. The text reports a dynamic range above 40-fold and a detection limit of about 10 micromolar for nonanoic acid, and a sensor that responds to a range of related molecules.
- **Why it matters**: A cell-based sensor that reports product levels quickly could help engineers screen many microbial strains for better chemical production, instead of relying on slow chromatography. The text does not show this being used in production workflows, so its practical value is still to be tested.
- **Background needed**: - Genetically encoded biosensor: a engineered gene circuit that makes a cell produce a measurable signal (such as fluorescence) when a target molecule is present.
- Transcriptional repressor: a protein that switches genes off until a small molecule binds it and releases the switch.
- Oleochemicals: chemicals made from plant or animal fats or from their synthetic equivalents, used in everyday products.
- Medium-chain: molecules with a carbon backbone of roughly 6 to 12 carbons.
- Dynamic range: the ratio between the sensor's signal when the target is absent versus present.
- Limit of detection: the lowest concentration the sensor can reliably pick up.
- Chromatography: standard lab method for separating and quantifying chemicals, accurate but slow.
- Machine learning-guided design: using a model trained on measured variants to predict which new protein variants to build and test. · level: research-level

<details><summary>Original abstract</summary>

Medium-chain oleochemicals compose a multibillion-dollar industry of lubricants, fuels, and cosmetics among others, but their sustainable biosynthesis is limited by poor chain-length selectivity and the slow chromatographic measurements needed to quantify products. Genetically-encoded biosensors could relieve this bottleneck, yet none have been reported for medium-chain fatty alcohols or diols. Here, we identify that the multidrug repressor MtrR from Neisseria gonorrhoeae is responsive to medium-chain fatty acids in Escherichia coli. Using machine learning-guided design, we engineer a variant (MtrR-FAT) with a dynamic range over 40-fold and a limit of detection of ~10 uM for nonanoic acid. A systematic analysis of chemical selectivity reveals that MtrR-FAT is broadly responsive to C7-C12 fatty alcohols, C8-C11 diols, and C8-C12 fatty acids, as well as the acyclic monoterpene alcohols geraniol, citronellol, and nerol. MtrR represents a versatile scaffold for genetically-encoded measurement of diverse medium-chain oleochemicals.

</details>

## Mathematical biology (arXiv)

### [Beyond homogeneous mixing: saturation and shielding in epidemic models](https://arxiv.org/abs/2612.16652)
*Juan C. Negro, Guillermo Abramson* · `q-bio.PE` · arXiv:2612.16652v1 · relevance 0.16

- **In one sentence**: The paper proposes two nonlinear modifications of the standard bilinear incidence term (saturation of accessible susceptibles and shielding within an expanding infected domain) to capture non-homogeneous mixing in low-dimensional SI and SEIF epidemic models, and compares their thresholds, equilibria and stability.
- **In plain words**: Standard epidemic models assume every infected person can meet every susceptible person at the same rate, which is unrealistic when contacts are local or limited. This paper keeps the models simple (a handful of equations, no explicit space or contact network) but changes how infections spread, so that transmission slows down when there are many susceptible people or when infected people are partly sheltered by others already infected. The authors analyse a basic susceptible-infected model with growing population, then apply the same ideas to a larger model that also includes contamination from the environment.
- **Why it matters**: The text reports that the saturation version can produce sustained oscillations where the well-mixed and shielding versions settle to a steady endemic state, which shows that the choice of transmission term alone can change qualitative dynamics. Its relevance to real outbreaks is not established by the text, which is purely theoretical and does not fit the models to data.
- **Background needed**: - Compartmental epidemic models split a population into groups such as susceptible (S), infected (I), exposed (E), and so on, and write equations for how people move between them.
- "Homogeneous mixing" means everyone is assumed equally likely to contact everyone else; the "bilinear" term (proportional to S times I) encodes this.
- An "incidence" term describes the rate of new infections; modifying it changes how fast disease spreads as populations grow.
- An "endemic equilibrium" is a steady state where the disease persists at a constant level.
- A "Hopf bifurcation" is a point where a steady state loses stability and gives way to repeating oscillations.
- "Invasion threshold" is the parameter value above which a disease can take hold in a population.
- "Mean-field" models average out individual differences, so they ignore who contacts whom. · level: intermediate

<details><summary>Original abstract</summary>

We investigate how departures from the homogeneous-mixing assumption can be incorporated into low-dimensional epidemic models without introducing explicit spatial or network structure. We propose two modifications of the classical bilinear contagion term that represent complementary mechanisms limiting disease transmission: saturation of the susceptible population effectively accessible to each infected individual, and shielding of infected individuals within an expanding infected domain. Both mechanisms recover the standard incidence term for small populations while departing from it at larger population sizes. We first analyse these extensions in a simple SI model with logistic population growth. The three models share a common locus of endemic equilibria, but differ in their invasion thresholds, equilibrium stability, and dependence of prevalence on the transmission parameter. In particular, the saturation model exhibits a Hopf bifurcation and sustained oscillations in a parameter regime where the well-mixed and shielding models approach stable endemic equilibria. We then apply the same ideas to a more detailed SEIF model that includes environmental transmission. These results illustrate how phenomenological nonlinear incidence functions can alter epidemic dynamics while retaining a low-dimensional mean-field description.

</details>

### [CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis](https://arxiv.org/abs/2612.15808)
*Jingfeng Pan, Manuel Sch\"urch, Guoye Guan* · `q-bio.QM` · arXiv:2612.15808v1 · relevance 0.10

- **In one sentence**: Frozen embeddings from a pretrained multimodal LLM (Gemma 3 4B), fed text-serialized cell size, age and reporter gene expression (with an optional segmented image), are used with lightweight predictors to forecast fate, division timing and future measurements of individual cells in one C. elegans embryo, roughly matching conventional baselines.
- **In plain words**: The paper asks whether a large language model that was built for text and images can be reused to predict what individual cells in a worm embryo will do next, such as what type of cell they will become and when they will divide. The authors turn each cell's recent history into a short text description, optionally add a picture of the cell, and train small predictors on top of the model's internal representations. On the test splits, the approach performed about as well as the best standard methods, and adding the image improved fate prediction.
- **Why it matters**: It is a measured test of whether general-purpose multimodal models can carry useful biological information from time-lapse data, offering a shared benchmark for cell-level developmental prediction. The text does not show that it outperforms specialized methods in a meaningful way, and the evaluation uses only one wild-type embryo, so generality is unproven.
- **Background needed**: - C. elegans is a small roundworm widely used in developmental biology because its cell lineage is well mapped.
- Embryogenesis is the process by which a fertilized egg develops into an embryo; cells divide and take on specific fates (cell types).
- Time-lapse imaging records cells over time; cell size, age, and reporter gene expression (a fluorescent marker showing a gene is active) are measured from it.
- A large language model (LLM) is a neural network trained on text; a multimodal version also takes images. Here it is used only as a frozen feature extractor, with no retraining of the model itself.
- Embeddings are numerical vectors that summarize an input; lightweight predictors are simple models trained on those vectors.
- Baselines are established conventional methods used for comparison; fate accuracy is the share of cells correctly classified among seven fate types; mean absolute error measures average timing error. · level: intermediate

<details><summary>Original abstract</summary>

Here we ask whether representations from a pretrained multimodal large language model can predict the behavior of individual cells during Caenorhabditis elegans embryogenesis. Our framework, CellDev-LLM, serializes a short window of a cell's history (cell size, age and reporter-based gene expression assigned by cell identity) as text, optionally adds an image of the cell, extracts frozen embeddings from Gemma 3 4B and trains lightweight predictors on them. Using cell-resolved time-lapse data from one wild-type embryo and five cell-level train-test splits, we evaluated prediction of terminal fate, time to division and future measurements. Given the same measurements, CellDev-LLM performed comparably to the best conventional baselines: averaged over the five splits, its seven-class fate accuracy was 73.9% (baseline, 73.0%) and its mean absolute error for time to division was 5.50 time points (baseline, 5.55). Adding a segmented image raised fate accuracy to 79.3%. For both tasks, adding cell size and age to gene expression and lengthening the input window improved performance. Together, these tasks and matched baselines provide a benchmark for cell-level developmental prediction with multimodal large language models, in which text and images enter through a single input interface.

</details>

## Epidemiology

### [Recombinant zoster vaccine and the risk of epilepsy in older adults](https://www.medrxiv.org/content/10.64898/2026.12.09.26369918v1)
*Schmick, A.; Schubert, K.-M.; Stattmann, M. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.09.26369918 v1 · relevance 0.16

- **In one sentence**: A US electronic health records study compares seven-year epilepsy incidence in adults aged 60 and older who received the recombinant versus the live zoster (shingles) vaccine, using the 2017 switch between vaccines as a natural experiment.
- **In plain words**: The study asks whether the newer shingles vaccine, which replaced the older live version in the US in 2017, is linked to a lower chance of developing epilepsy later in life. Researchers compared matched older adults who got the new vaccine in its first season with matched adults who got the live vaccine a year earlier, tracking new epilepsy diagnoses over seven years. People who got the newer vaccine had about a 12% lower hazard (rate of new diagnoses over time) of epilepsy.
- **Why it matters**: If the link holds, it would suggest a possible added benefit of a vaccine already in wide use, and it fits earlier work linking the switch to less dementia and heart disease, which are risk factors for late-onset epilepsy. The text itself says the findings need confirmation in prospective studies, and the authors note that part of the difference may come from the comparison season rather than the vaccine.</p>
<parameter name="background">- Zoster (shingles) is a painful rash caused by reactivation of the chickenpox virus; vaccines prevent it.
- The older vaccine was live (weakened virus); the recombinant vaccine uses a virus protein and is not live.
- Epilepsy: recurrent seizures; late-onset epilepsy often starts in older adults and is linked to dementia and vascular disease.
- Electronic health records: routine clinical records used for large observational studies.
- Natural experiment: a policy or market change that splits people into groups almost by chance, here the vaccine switch.
- Hazard ratio: the relative rate of an event over time between two groups; 12% lower means about 0.88 times the rate.
- Observational design: associations, not proof of cause; confounding and coding errors are possible.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

The United States replaced the live zoster vaccine with the recombinant vaccine in 2017. Natural experiments of this transition have associated the recombinant vaccine with less dementia and cardiovascular disease, both risk factors for late-onset epilepsy. Using US electronic health records, we compare seven-year epilepsy incidence between adults aged [&ge;]60 years vaccinated with the recombinant vaccine in its first season and matched adults vaccinated with the live vaccine a year earlier. Recipients of the recombinant vaccine had a 12% lower hazard of a new epilepsy diagnosis. Sensitivity analyses addressing vaccine coding, calendar trends and early-vaccinee selection pointed in the same direction, although the association attenuated in some. Two live-vaccine seasons also differed by a similar margin, so part of this difference may reflect the reference season. These findings suggest that the recombinant vaccine may protect against epilepsy, by reducing risk factors or modulating epileptogenesis, which needs confirmation in prospective studies.

</details>

### [Modelling RSV transmission dynamics and impact of immunisation in the tropical north of Western Australia](https://www.medrxiv.org/content/10.64898/2026.12.07.26369904v1)
*Giannini, F.; Hogan, A. B.; Taye, B. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.07.26369904 v1 · relevance 0.06

- **In one sentence**: An age-structured transmission model calibrated to linked administrative RSV-hospitalisation data from tropical northern Western Australia estimates how maternal RSVpreF vaccination plus nirsevimab infant immunisation would reduce hospitalisations under different seasonal scenarios.
- **In plain words**: Respiratory syncytial virus (RSV) is a common virus that can send young children to hospital, and its yearly waves are less predictable in the tropical north of Western Australia than in cooler parts of the country. The researchers built a computer model of how the virus spreads through children of different ages, fitted it to hospital records, and tested how well Australia's new infant protection programme would work under different assumptions about when and how strong each year's outbreak is. They found the programme would cut hospitalisations in the youngest infants by a sizeable share, but the size of the benefit would change from year to year.
- **Why it matters**: It gives region-specific evidence for planning a year-round RSV immunisation programme in a setting where outbreak timing is hard to predict, and the scenario approach may be reusable elsewhere. The text does not describe how well the model was validated, so the specific percentages should be read as model projections rather than observed outcomes.
- **Background needed**: - RSV: a common respiratory virus that causes bronchiolitis and pneumonia, mainly in infants and toddlers.
- Transmission model: a mathematical simulation of how an infection passes between people in different age groups over time.
- Calibration: adjusting a model's settings so its output matches real observed data, here hospitalisation counts.
- RSVpreF: a maternal vaccine given during pregnancy so the baby receives protective antibodies.
- Nirsevimab: a long-acting antibody injected into infants to protect them during their first RSV season.
- Hybrid programme: combining maternal vaccination and infant antibody injection.
- Seasonality: the regular yearly rise and fall of an infection; here it is irregular in the tropics.
- Aboriginal and/or Torres Strait Islander children: a group with higher RSV disease burden, modelled separately. · level: research-level

<details><summary>Original abstract</summary>

Introduction Respiratory syncytial virus (RSV) activity in tropical northern Western Australia (WA) exhibits less predictable seasonality than in temperate regions where epidemics typically coincide with winter. Variability in epidemic timing and magnitude presents challenges for the design and evaluation of RSV prevention programs. Since 2025, Australia has implemented a hybrid RSV infant immunisation program comprising maternal RSVpreF vaccination and nirsevimab. In WA, nirsevimab is available year-round in the Kimberley and Pilbara to align with local RSV epidemiology. Methods We developed an age-structured dynamic transmission model calibrated to RSV-hospitalisation time series derived from linked administrative data for children under 5 years in northern WA. The model was stratified to account for the higher disease burden experienced by Aboriginal and/or Torres Strait Islander children. Using observed 2025/2026 coverage of RSVpreF and nirsevimab, we evaluated program impact under alternative assumptions regarding the timing and magnitude of seasonal RSV activity. Results Although annual epidemics occur in tropical northern WA, there is substantial variability in timing and magnitude. Under an average seasonal assumption, the model predicted a 45-49% reduction in RSV-hospitalisations in infants <3 months, and an approximately 25% reduction in 3-to-6-month olds. The predicted reduction in hospitalisations of infants aged <3 months decreased to 35-39% under the assumption of low-seasonality, and increased to 62-65% when high-seasonality was assumed. Slight seasonality in nirsevimab uptake resulted in greater reductions in hospitalisations when epidemic peaks occurred later in the year. Conclusion Scenario analysis supports the use of a year-round infant RSV immunisation program in northern WA. However, program benefits are likely to vary yearly depending on the timing and intensity of epidemics, and some older infants may be unprotected when first exposed to peak RSV activity. This study provides region-specific evidence to inform RSV prevention planning and a framework for future evaluations in similar settings.

</details>

## Infectious diseases

### [Effectiveness of typhoid conjugate vaccine among children after national introduction in Malawi: a test-negative design study](https://www.medrxiv.org/content/10.64898/2026.12.09.26370017v1)
*Patel, P. D.; Driscoll, A. J.; Liang, Y. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.09.26370017 v1 · relevance 0.09

- **In one sentence**: A test-negative case-control study in Blantyre, Malawi, estimating how well a single dose of typhoid conjugate vaccine (TYPHIBEV) protected children against blood-culture-confirmed typhoid after its national rollout in 2023.
- **In plain words**: Typhoid is a serious fever caused by a bacterium, and a new vaccine was given to children across Malawi in 2023. This study checked hospital records from children with fever in Blantyre: it compared those whose blood grew the typhoid bacterium with those whose blood did not, and looked at how many in each group had been vaccinated. The authors found the single dose was associated with about 59% lower odds of typhoid in the main analysis.
- **Why it matters**: Real-world estimates of how well a vaccine works after it is rolled out are still limited in sub-Saharan Africa, where typhoid burden is high, so this adds evidence beyond the controlled trials. The result rests on only 37 typhoid cases and the confidence intervals are wide (roughly 15% to 80% in the main analysis), so it should be read as a useful but preliminary estimate.
- **Background needed**: - Typhoid is caused by Salmonella Typhi bacteria, usually spread through contaminated food or water; confirmation here is by blood culture (growing the bacterium in a lab sample).
- A typhoid conjugate vaccine (TCV) is a newer vaccine designed to give stronger, longer protection than older typhoid vaccines, especially in young children.
- Vaccine effectiveness (VE) is the reduction in disease among vaccinated people in routine conditions, not in a controlled trial. It is computed as (1 minus the odds ratio) times 100%.
- A test-negative design compares people who all came in with fever: those who test positive for the disease (cases) and those who test negative (controls), then compares how often each group was vaccinated.
- A confidence interval gives the range of values consistent with the data; wide intervals mean more uncertainty.
- "Documented" vaccination means a vaccine record was seen; "caregiver reported" means a parent or carer said the child was vaccinated. · level: intermediate

<details><summary>Original abstract</summary>

Background While randomised trials demonstrate high typhoid conjugate vaccine (TCV) efficacy, post introduction effectiveness estimates remain limited, particularly in sub Saharan Africa. Malawi introduced TYPHIBEV TCV nationally in May 2023 through catch up and routine immunisation. We estimated the effectiveness of a single dose against blood culture confirmed typhoid. Methods We conducted a test negative case control study nested within a prospective facility based surveillance in Blantyre. Children aged 9 months to <15 years at campaign start who presented with fever between 22 June 2023 and 29 May 2025 were included. Cases were blood culture positive for Salmonella Typhi; controls were culture negative for S. Typhi. Vaccine effectiveness (VE) was estimated as (1- odds ratio) x100% using two participant-based samples (TND A and TND B) and one specimen-based sample (TND C). Primary analyses combined documented and caregiver reported vaccination; sensitivity analyses required documentation of vaccination. Findings Overall, 2998 children contributed 3067 specimens; 37 (1{middle dot}2%) were S{middle dot} Typhi positive. Vaccination coverage was lower among cases than controls (27{middle dot}0% vs 47{middle dot}3%). In the primary specimen based analysis, VE was 58{middle dot}8% (95% CI 14{middle dot}5-80{middle dot}1) and remained similar after adjustment (59{middle dot}3%, 95% CI 15{middle dot}5-80{middle dot}4). Estimates were consistent across primary participant based analyses (58{middle dot}5%, 95% CI 13{middle dot}9 - 80{middle dot}0 for TND A; 58{middle dot}5%, 95% CI 14{middle dot}0 - 80{middle dot} 0 for TND B). In sensitivity analyses restricted to documented vaccination, VE was 79{middle dot}5% (95% CI 32{middle dot}2 - 93{middle dot}8). TCV was not associated with bacteraemia caused by pathogens other than S{middle dot} Typhi. Interpretation A single TCV dose protected against culture confirmed typhoid under programmatic conditions, supporting continued TCV introduction and routine post introduction monitoring in high burden settings.

</details>

### [malariafwd: a genetically explicit forward simulator of Plasmodium vivax transmission with known parasite genealogies](https://www.medrxiv.org/content/10.64898/2026.12.09.26370038v1)
*Ruybal-Pesantez, S.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.09.26370038 v1 · relevance 0.08

- **In one sentence**: malariafwd is an R package that runs forward simulations of Plasmodium vivax transmission, tracking meiotic recombination in mosquitoes and the accumulation and reactivation of hypnozoite lineages in humans, while recording each parasite's origin and genealogy.
- **In plain words**: This is a software tool for building computer simulations of how the malaria parasite Plasmodium vivax spreads between people and mosquitoes. Because the simulated parasites come with a full family history, researchers can check how dormant liver-stage parasites and transmission shape infections and how closely related parasites are. The text describes the tool itself rather than reporting new findings about real outbreaks.
- **Why it matters**: Genomic surveillance methods for malaria need test cases where the true answer is known, and this tool is meant to provide them. The text does not report any validation or comparison against real data, so its usefulness in practice is untested from this description alone.
- **Background needed**: - Plasmodium vivax is a malaria parasite that can lie dormant for months in the liver as hypnozoites, then reactivate to cause new infections.
- Forward simulation means generating synthetic populations step by step over time, so the full history of each simulated parasite is known.
- Meiotic recombination is the shuffling of genetic material that happens when parasites reproduce inside mosquitoes.
- Parasite genealogy is the family tree linking parasites by descent; relatedness between parasites is used to track transmission.
- Genomic surveillance means using parasite genetic data to monitor disease spread and control efforts. · level: research-level

<details><summary>Original abstract</summary>

malariafwd is an R package for forward simulation of Plasmodium vivax transmission and genome-wide parasite ancestry, linking meiotic recombination in mosquitoes with the accumulation and reactivation of genetically explicit hypnozoite lineages in humans. By recording the origin and genealogy of each parasite, malariafwd enables users to examine infection histories, trace parasite genealogies and generate marker genotypes to investigate how dormancy and transmission shape infection burden and parasite relatedness, or to evaluate genomic surveillance methods under known simulated conditions.

</details>

## Public and global health

### [Evaluating Screening and DoxyPEP Interventions for Syphilis-HIV Co-infection in Men Who Have Sex with Men in Los Angeles County](https://www.medrxiv.org/content/10.64898/2026.12.08.26369935v1)
*Liang, C.; Miyashita Ochoa, A.; Avendano, A. C. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.08.26369935 v1 · relevance 0.07

- **In one sentence**: A model-based economic evaluation of expanded syphilis screening and doxycycline post-exposure prophylaxis (DoxyPEP) for men who have sex with men in Los Angeles County, 2027–2035, including their costs per early syphilis case and HIV infection averted and how targeting by care engagement changes the trade-offs.
- **In plain words**: Syphilis is a sexually transmitted infection that is still common among gay and bisexual men in the United States, and it often travels alongside HIV. This study used a computer simulation of Los Angeles County's men who have sex with men to ask whether testing more people for syphilis, giving a preventive antibiotic pill (DoxyPEP) after sex, or doing both would prevent cases and at what cost. The simulated results suggest that more testing and more DoxyPEP both prevent cases, with DoxyPEP cheaper per syphilis case prevented and testing generally cheaper per HIV infection prevented.
- **Why it matters**: Health departments face limited budgets and need to decide who to target with testing and preventive antibiotics, so the cost trade-offs are practically relevant. The findings are model projections for one county, and the authors say they would need recalibration before applying them elsewhere.
- **Background needed**: - Syphilis: a bacterial sexually transmitted infection; "early syphilis" is the treatable, more infectious stage, and it is curable with antibiotics.
- HIV: a virus that weakens the immune system; syphilis infection can increase HIV transmission risk.
- DoxyPEP: a course of the antibiotic doxycycline taken after sex to reduce the chance of bacterial STIs; it is a newer practice.
- Agent-based simulation: a computer model that tracks individual people over time, with their behaviour, infection, testing and treatment.
- Incremental cost: the extra spending compared with the status quo, here from the health care sector's point of view and in 2024 US dollars.
- Uncertainty interval (UI): a range showing how much the projections could vary given uncertain model inputs.
- Care engagement: whether a person is already in regular contact with the health system. · level: research-level

<details><summary>Original abstract</summary>

Background Syphilis incidence remains high among men who have sex with men (MSM) in the United States, and Los Angeles County (LAC) has the largest MSM population of any U.S. county, making it a priority setting for syphilis control. As doxycycline post-exposure prophylaxis (DoxyPEP) enters sexually transmitted infection (STI) prevention practice, expanding syphilis screening and DoxyPEP is a timely policy question with uncertain health and economic effects. Because syphilis and HIV share transmission networks and care pathways, we evaluated alternative syphilis prevention strategies using an integrated HIV-syphilis modeling framework. Methods and Findings We used an individual-level dynamic simulation model that captured HIV and syphilis prevention, transmission, disease progression, screening, diagnosis, treatment, and care engagement among MSM in LAC, and was calibrated to local surveillance data. We evaluated outreach screening expansion, DoxyPEP expansion, their combinations, and strategies targeted by care engagement status from 2027 through 2035. Outcomes included cumulative early syphilis cases and HIV infections averted and incremental costs from the health care sector perspective in 2024 US dollars. Under the status quo, the model projected 20,340 (95% uncertainty interval [UI]: 19,894 to 20,776) early syphilis cases and 9,009 (95% UI: 8,989 to 9,029) HIV infections from 2027 through 2035. Outreach screening of 4,000 to 12,000 additional MSM per month averted 7,093 to 13,951 early syphilis cases and 243 to 474 HIV infections, at incremental costs of $107.1 million to $260.6 million. DoxyPEP expansion (6- to 18-fold increases in initiation probability) averted 5,107 to 11,282 early syphilis cases and 60 to 173 HIV infections, at incremental costs of $37.1 million to $116.0 million ($7,264 to $10,286 per early syphilis case averted). Combined strategies averted the most, up to 16,149 (79%) early syphilis cases, at an incremental cost of $357.8 million. Additional HIV treatment accounted for 43% to 55% of the incremental cost of screening expansion. Targeting interventions to individuals engaged in care yielded the lowest costs per early syphilis case averted among main interventions ($5,396 for 12-fold DoxyPEP expansion and $5,975 for outreach screening of 8,000 MSM per month). However, at equal screening volumes, targeting individuals not engaged in care averted more early syphilis cases (11,731 versus 8,652) and HIV infections (424 versus 62). Main limitations include LAC-specific calibration and uncertainty in future transmission intensity and outreach costs. Conclusions In this model-based evaluation, expanding syphilis screening and DoxyPEP reduced projected early syphilis cases and HIV infections, but their economic performance differed by prevention objective and target population. DoxyPEP expansion had lower costs per early syphilis case averted than untargeted screening, whereas screening generally had lower costs per HIV infection averted. Combined strategies achieved the greatest reductions at higher costs. These allocation decisions recur across high-burden settings, so the modeling framework and the trade-offs identified here may inform prevention prioritization in other jurisdictions after local recalibration, helping decision-makers act under care delivery and budget constraints.

</details>

### [The hidden cost of free care: catastrophic out-of-pocket expenditure for outpatient care at a public tertiary hospital in Pakistan](https://www.medrxiv.org/content/10.64898/2026.12.07.26369826v1)
*Awan, P.; Ara, H.; Awan, S. et al.* · `health economics` · medRxiv doi:10.64898/2026.12.07.26369826 v1 · relevance 0.06

- **In one sentence**: A cross-sectional study of 234 outpatients at a public tertiary hospital in Islamabad quantifies out-of-pocket visit costs, their concentration across income groups (concentration, Gini and Kakwani indices), catastrophic-expenditure shares, and awareness of the hospital's financial-aid programme.
- **In plain words**: Pakistan's public hospitals are officially free, but patients still pay for each visit. This study surveyed 234 outpatients at one large public hospital in Islamabad about what they spent, how long they stayed, and their household income. The median cost of one visit was PKR 8,300, about 19% of a typical month's household income, mostly for medicines and tests.
- **Why it matters**: It gives concrete evidence that "free" public care can still be a heavy financial burden, which bears directly on universal health coverage goals. Findings come from a single hospital and a single visit type, so they show what happened at PIMS rather than across Pakistan.
- **Background needed**: - Out-of-pocket (OOP) cost: money patients pay directly, as opposed to through insurance or taxes.
- Catastrophic expenditure: a common threshold where a health cost exceeds a set share of income; here 10% and 25% of monthly income.
- Regressive payment: a cost that takes a larger share of income from poorer people than from richer people.
- Concentration, Gini and Kakwani indices: statistics that measure how unequally a cost or income is spread, and whether payments are fair relative to income.
- Universal health coverage (UHC): the goal that everyone can use needed health services without financial hardship.
- Tertiary hospital: a large specialist referral hospital.
- Regression models (gamma GLM, quantile regression): statistical tools used to explain what drives costs.
- Limits: the study is cross-sectional (a single snapshot), small and single-site; the abstract does not report the detailed model results. · level: intermediate

<details><summary>Original abstract</summary>

Public hospitals in Pakistan are nominally free, yet patients routinely pay out of pocket for care. We quantified the out-of-pocket (OOP) cost of a single outpatient visit at a major public tertiary hospital. We assessed how the burden is distributed across household income and examined awareness of the facility's financial-aid programme. In a cross-sectional study at the outpatient department of the Pakistan Institute of Medical Sciences (PIMS), Islamabad, 234 attendees were surveyed on itemized visit costs (medicines, diagnostics, other), total time at the facility, household income and experience, plus in-depth interviews. Income-related inequality was measured with concentration, Gini and Kakwani indices. The share of visits exceeding catastrophic-expenditure thresholds (10% and 25% of monthly income) was computed; and OOP cost was modelled with a gamma (log-link) generalized linear model and median quantile regression, with sensitivity analyses on outliers and time valuation. The median OOP cost of one visit was PKR 8,300 (IQR 4,525-14,300), equivalent to 19% of median monthly household income, and was dominated by medicines (median PKR 5,000) and diagnostic tests (PKR 3,000). A single visit exceeded 10% of monthly household income for 75% of patients and 25% for 36%. Payments were regressive: roughly flat in absolute terms (concentration index +0.08, 95% CI-0.01 to +0.17) but regressive against unequal incomes (Kakwani index-0.105, 95% CI-0.20 to-0.01), with the poorest spending a median 23% of monthly income per visit versus 10% for the richest. Administrative friction was large in time (median 5.5 hours) but minor in money (about PKR 800). Strikingly, 99.6% were unaware PIMS operates a financialaid programme, and none had applied. A nominally free public hospital visit imposes catastrophic, regressive OOP costs its own financial-protection mechanism fails to reach. Publicizing financial aid and closing medicine and diagnostic supply gaps should be central to the universal-health-coverage agenda.

</details>

## Psychiatry and neurology

### [A Multi-Cohort Modeling Framework for Parkinson's Disease Motor Progression Using Hoehn & Yahr Staging](https://www.medrxiv.org/content/10.64898/2026.12.06.26369716v1)
*Jones, L.; Kuznetsov, N.; Markopolou, K. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.06.26369716 v1 · relevance 0.10

- **In one sentence**: An exploratory multi-cohort study that models how Parkinson's patients move through Hoehn & Yahr stages, using reaching Stage 3 (HY3) as the endpoint, and tests which variables (age, sex, disease duration) predict it, using logistic and Cox models pooled by meta-analysis.
- **In plain words**: Parkinson's disease gets worse at different speeds in different people, and doctors track this with the Hoehn & Yahr scale, which ranks movement problems from stage 1 to stage 5. This study pooled data from 38 patient groups (about 14,250 people) to see how long it takes to reach stage 3, a point linked to losing some independence, and which factors such as age, sex and years since diagnosis are linked to reaching it sooner. The authors also checked whether taking medication at the time of measurement changed when people reached stage 3, and found it made little difference early in the disease.</plain>
<parameter name="why">Reaching stage 3 is a simple, widely used marker, so a reproducible way to model it could help choose patients for clinical trials and support later genetic studies of progression. The paper calls itself exploratory, and the text does not show that its framework has been tested beyond these datasets.</why>
<parameter name="background">- Parkinson's disease is a progressive brain disorder causing tremor, slowness and stiffness.
- Hoehn & Yahr (HY) scale: a 1 to 5 clinical rating of movement disability; stage 3 means balance is impaired but the person is still largely independent.
- Cohort: a group of people followed over time for a study; pooling many cohorts increases sample size but adds variation between groups.
- Logistic regression: a method estimating the odds of an outcome (here, reaching HY3) at one point in time.
- Cox proportional hazards model: a method estimating how factors affect the timing of an event (time to HY3) in followed-up people.
- Meta-analysis: statistically combining results from several separate studies.
- I-squared: a percentage showing how much results differ across cohorts beyond chance; 88.8% here is high.
- GP2 and PPMI: large Parkinson's research datasets used as sources.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Objective Using the Hoehn & Yahr (HY) staging scale, we sought to evaluate the longitudinal trajectory of HY staging following motor symptom onset and diagnosis and identify critical variables for robust analysis of clinical disease progression. The broader aim of this exploratory analysis is to identify reproducible approaches for motor progression modeling and provide insight into patient stratification that can facilitate participation in clinical trials. Background Motor progression in Parkinson's disease is heterogeneous, and factors influencing patient trajectories are not well characterized. Reaching HY Stage 3 (HY3) is a time-sensitive marker for PD functional status, thus making it a useful clinical outcome to monitor progression. A reproducible modeling framework for motor progression utilizing HY3 as an endpoint has not yet been established. Methods 38 cohorts with a total of 14,250 individuals with Hoehn & Yahr scores and clinical data in GP2 Release 12 were available for assessment. We validated HY3 as a clinically meaningful outcome in our models, and assessed its robustness against medication effects by measuring time-to-HY3 differences between medication ON and OFF states in PPMI data. To assess whether critical variables such as age, sex, and disease duration are associated with a higher probability of a HY3 outcome, we performed logistic regression on cross-sectional data. Cox proportional hazard models were used to determine which of these variables influence disease progression. A total of 31 cohorts and 13,727 individuals were analyzed in the cross-sectional model while 16 cohorts with 6,936 were analyzed in the longitudinal model. Final models were selected via a multivariate meta-analysis, excluding non-significant terms. Results There was no significant difference in time-to-HY3 between ON and OFF states suggesting that medication status has a limited impact on the HY3 outcome in early disease. In the logistic regression analysis, age, sex, and disease duration were significant with low heterogeneity. The squared terms for age and disease duration were also significant indicating a non-linear pattern at baseline. In Cox proportional hazard models, age and disease duration at baseline were significantly associated with time to HY3, but the effect of age showed heterogeneity across cohorts (I-squared = 88.8%), and was therefore not suitable for pooled cross-cohort analyses. Conclusion We found that for a baseline severity analysis, HY3 could be analyzed by a model with age, sex and disease duration plus squared terms of age and disease duration in a pooled single-model analysis. In contrast, for longitudinal analysis, the base model of age, sex and disease duration without a higher order term is sufficient, but should be analyzed at a cohort-level. The analytical framework established by this study using a relatively stable clinical outcome such as HY3 is designed to be transferable to multi-ancestry, multi-cohort consortia to enable reliable motor progression modeling for downstream genetic analyses.

</details>

### [LSVT BIG Combined with Repetitive Transcranial Magnetic Stimulation for Gait Function and Neuroplasticity in Parkinson's Disease: A Randomized Controlled Trial](https://www.medrxiv.org/content/10.64898/2026.12.06.26369768v1)
*Xu, X. J.; Wei, X. C.; Qi, L. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.06.26369768 v1 · relevance 0.10

- **In one sentence**: A single-centre, single-blind randomized trial (n=60, per-protocol 28 vs 27) comparing LSVT BIG training with and without 10 Hz rTMS over M1 and SMA in Parkinson's gait, reporting 3-month durability and EMG/fNIRS correlates, without a sham rTMS arm.
- **In plain words**: People with Parkinson's disease often have trouble walking, and standard exercise therapy helps but its gains tend to fade. This trial tested whether adding magnetic stimulation to the scalp over the brain's movement areas, alongside an intensive large-movement exercise program (LSVT BIG), helps more and lasts longer. The combined group showed larger improvements in walking and balance, and those gains were still there three months later, while the exercise-only group's gains faded.
- **Why it matters**: Gait problems are a major, hard-to-treat source of disability in Parkinson's, so a durable add-on would matter if confirmed. The brain and muscle measurements offer a possible mechanism, but the lack of a sham stimulation group and the single-centre, unblinded design mean the authors themselves call the results hypothesis-generating.
- **Background needed**: - Parkinson's disease: a progressive brain disorder affecting movement; Hoehn-Yahr stage 2-3 denotes mild-to-moderate severity.
- LSVT BIG: an intensive exercise program emphasizing large, full-amplitude movements.
- rTMS (repetitive transcranial magnetic stimulation): repeated magnetic pulses through the scalp that modulate activity in targeted brain regions; 10 Hz is a frequency often used to excite cortex.
- M1 and SMA: primary motor cortex and supplementary motor area, brain regions that plan and execute movement.
- Resting motor threshold: the stimulation intensity needed to trigger a small muscle response, used to calibrate dose.
- Surface EMG: electrodes on the skin that record muscle activity; co-contraction means opposing muscles firing together, which can make walking less efficient.
- fNIRS: optical imaging that tracks blood oxygen changes in the outer brain as a proxy for activity.
- Per-protocol vs intention-to-treat: analysis of only completers versus everyone randomized, with missing data filled in.
- Sham control: a fake treatment used to separate real effects from expectation; absent here. · level: intermediate

<details><summary>Original abstract</summary>

Abstract Background: Gait disturbance is among the most disabling and treatment refractory motor symptoms of Parkinson's disease (PD). Stand alone LSVT BIG improves amplitude and gait performance, yet its benefits often attenuate after training ends, and the program does not directly address the cortical circuit dysfunction that underlies disordered locomotion. Repetitive transcranial magnetic stimulation (rTMS) offers a top down means of priming the motor cortex, but whether pairing it with LSVT BIG produces genuinely synergistic, durable effects has not been tested. Objective: To evaluate the efficacy, 3 month durability, and neurophysiological correlates of LSVT BIG combined with rTMS, versus LSVT BIG alone, in PD patients with gait dysfunction, using a multimodal "behavior~muscle~brain" assessment platform. Methods: In this prospective, single blind, randomized controlled trial conducted at the rehabilitation department of a single Chinese hospital, 60 patients with idiopathic PD (Hoehn~Yahr stage 2~3) were randomized 1:1 to LSVT BIG plus rTMS (10 Hz, 100% resting motor threshold, M1 and supplementary motor area, 1,200 pulses per side per session) or LSVT BIG alone; both groups trained 5 days per week for 8 weeks and were followed for 3 months. Clinical scales, three dimensional gait analysis, surface electromyography, and functional near infrared spectroscopy were administered at baseline, post intervention, and follow up. The reported outcome statistics are based on the per protocol completer set (28 experimental, 27 control); intention to treat analysis with last observation carried forward imputation was performed for the primary outcome as a sensitivity check. Results: Both groups improved, but the combined intervention produced larger gains in motor function, balance, mobility, and freezing of gait, with large between group effect sizes for UPDRS III at post intervention and further separation at follow up . Gait speed, stride length, and hip range of motion improved more in the experimental group, together with lower muscle co contraction and higher M1 and SMA oxygenated hemoglobin during walking . Gait gains correlated moderately with both cortical activation and reduced co contraction . Experimental group benefits remained stable at 3 months, whereas control group gains attenuated significantly. Only mild, self limiting headache (n = 3) and dizziness (n = 2) occurred in the experimental group. Conclusion: Adding rTMS to LSVT BIG yielded superior and more durable gait outcomes accompanied by coherent cortical and neuromuscular changes, supporting a central~peripheral closed loop framework for PD locomotor rehabilitation. Given the single center design, the unblinded nature of training, and the absence of a sham rTMS comparator, these findings should be read as hypothesis generating pending multi center, sham controlled confirmation. Keywords: Parkinson's disease; LSVT BIG; repetitive transcranial magnetic stimulation; gait disorder; neuroplasticity; functional near infrared spectroscopy; surface electromyography; multimodal rehabilitation

</details>

## Oncology

Nothing notable this time.

## Health informatics and medical AI

### [Simple linear models match automated machine learning and a tabular foundation model for detecting cognitive impairment from routine clinical data](https://www.medrxiv.org/content/10.64898/2026.12.09.26370043v1)
*Cobo-Arroniz, M.; Cole, J. H.; Wyllie, D. M. J. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.09.26370043 v1 · relevance 0.11

- **In one sentence**: On NHANES data (n=3,014, adults 60+), a tabular foundation model (TabPFN), an AutoML search over thousands of pipelines, and 12 default classifiers all performed about the same as simple linear models for flagging cognitive impairment, with sociodemographic variables dominating the predictions.
- **In plain words**: Researchers tested whether fancy automated and pre-trained machine learning tools could spot possible cognitive impairment in older adults better than simple statistical models, using routine survey health data. They found that the simple linear models performed essentially as well, and the automated search mostly chose them. The predictions leaned heavily on education, age, race and ethnicity, income relative to poverty level, and sex, which the authors suggest means the measure reflects social factors as well as thinking ability.
- **Why it matters**: It is a useful check on hype: complex AI tools did not beat a simple baseline on this task. The finding that social factors drive the prediction raises fairness concerns for any screening tool built on such data, though the text does not show how it would apply in practice.
- **Background needed**: - Cognitive impairment: reduced thinking and memory ability, here defined by a score below 44 on the Digit Symbol Substitution Test (a timed symbol-matching task).
- NHANES: a large US national health survey (2011-2014) that combines interviews, exams and lab tests.
- Classifier: a method that sorts cases into categories (here, impaired or not).
- Balanced accuracy: an accuracy score that averages performance across both groups, so the larger group does not dominate.
- AutoML: software that automatically tries many model setups and picks the best.
- Tabular foundation model (TabPFN): a model pre-trained on many synthetic spreadsheet-style datasets, applied to new tables without task-specific training.
- Linear models: simple models that weight each input and add them up.
- Shapley values (SHAP): a method for estimating how much each input contributed to a prediction.
- Resampled t-test: a significance test adjusted for repeated random train/test splits. · level: intermediate

<details><summary>Original abstract</summary>

Background: Automated machine learning and tabular foundation models are increasingly used for clinical prediction, but it is unclear whether they improve on simple models for detecting cognitive impairment from routine clinical data. Methods: We studied 3,014 adults aged 60 years or older from the National Health and Nutrition Examination Survey (2011-2014). Cognitive impairment was defined as a Digit Symbol Substitution Test score below 44, and 41 demographic, socioeconomic, anthropometric and laboratory variables were used as predictors. We compared AutoML-Multiverse, which searches thousands of machine learning pipelines, the tabular foundation model TabPFN, 12 default classifiers and a stacked ensemble of default classifiers across 100 resampling runs with identical train/test splits. We also examined pipeline selection, error overlap and feature importance with Shapley additive explanations. Results: Balanced accuracy was practically identical for TabPFN (0.763), logistic regression (0.761), a linear support vector machine (0.760) and AutoML-Multiverse (0.759); none of these differences was significant with a corrected resampled t-test. AutoML-Multiverse selected a linear classifier in 94% of runs and never formed an ensemble of more than one model. AutoML-Multiverse, the linear support vector machine and TabPFN shared 72% of their errors and relied on the same main predictors: education, age, race and ethnicity, poverty-to-income ratio and sex. Conclusion: Simple linear models matched a tabular foundation model, and automated machine learning selected such models without an a priori choice of algorithm. The dominance of sociodemographic predictors suggests that the outcome reflects educational and social factors as well as cognition, with implications for fair screening.

</details>

### [Measurement of performance bias in an AI based Type II Diabetes co-morbidity decision support tool](https://www.medrxiv.org/content/10.64898/2026.12.04.26369667v1)
*Ryan, P.; Ozturk, B.; Fearnley, L. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.04.26369667 v1 · relevance 0.04

- **In one sentence**: A test of an AI tool for predicting co-morbidities in Type II diabetes patients finds higher false positive and false negative rates for the most deprived patients, with the gap larger when missing data were imputed.
- **In plain words**: This paper asks whether an AI tool that helps doctors spot other conditions in people with Type II diabetes works equally well for patients from different economic backgrounds. The researchers split patients into the most deprived and the more affluent groups, using a UK area-based deprivation index, and compared how often the tool made wrong calls for each group. They found the tool made more errors for the most deprived patients, and the gap was bigger when missing data had been filled in by estimation.
- **Why it matters**: Hidden unequal error rates in clinical AI can mean some patients are missed or wrongly flagged, and the authors argue this should be disclosed before tools are used. The paper also suggests that a common data-cleaning step (imputation) may make this unfairness worse, though the text gives only limited detail on how large this effect was.
- **Background needed**: - Co-morbidity: a second health condition that occurs alongside the main one (here, Type II diabetes).
- Machine learning model: a program that learns patterns from past patient records to make predictions.
- False positive: the tool flags a condition that is not there. False negative: the tool misses a condition that is there.
- Index of Multiple Deprivation (IMD): a UK measure of how deprived an area is, often used as a proxy for socio-economic background.
- Data imputation: filling in missing values with estimates so more records can be used for training.
- Algorithmic bias: when a system performs noticeably worse for some groups than others, even if its overall accuracy looks good. · level: intermediate

<details><summary>Original abstract</summary>

ObjectiveTo determine whether an AI-based Type II diabetes (T2D) co-morbidity decision support tool exhibited bias for patients with different socio-economic backgrounds. Methods and AnalysisTraining and test data was extracted including information on the Index of Multiple Deprivation (IMD) for T2D patients. Test sets were divided across two groups of the most deprived and more affluent patients. Two different versions of the AI model were created, one used data imputation to compensate for missing data across a large data set, the second used a much smaller number of complete records. Tests were run for both models to measure the false positive (FP) and false negative (FN) rates across both patient groups. ResultsTests indicated that the most deprived patients had a higher proportion of FP and FN predictions i.e., worse performance for those patients. The bias appeared greater when using data imputation. ConclusionsA plausible AI model with good performance can hide different error rates across different deprivation groups, leading to less accurate diagnoses hence less positive outcomes for one group of patients. Transparency about the AIs uneven performance should be provided to clinicians and patients prior to deployment. Improvements in data collection, particularly for more deprived patients, could increase training data available, thus reducing the need for imputation and, hence, the risk of bias. Key MessageO_ST_ABSWhat is already known on this topicC_ST_ABSO_LIThe performance of Artificial Intelligence (AI) and Machine Learning (ML) systems is dependent on the quality of training data used for its development. Imbalanced data can lead to bias, meaning the AI has better performance for some demographics than others. C_LI What this study addsO_LIThe study demonstrated that the AI tool had a measurably poorer performance for patients with a background of higher deprivation in testing. The use of data imputation may inflate the rate of bias. C_LI How this study might affect research, practice or policyO_LIProvides a method for quantitative assessment of bias, supporting transparency about known risks and bias to inform clinicians, patients and decision makers. Data collection practice could be improved to reduce the problems of missing data. C_LI

</details>

## Econometrics and applied economics

### [Analytical Average Treatment Effect Bounds with Outcome-Dependent Instruments](https://arxiv.org/abs/2612.17164)
*Santiago Acerenza, Ot\'avio Bartalotti, Hannah Wich et al.* · `econ.EM` · arXiv:2612.17164v1 · relevance 0.11

- **In one sentence**: The paper derives explicit analytical bounds on the average treatment effect using instruments that are independent of latent treatment resistance but still linked to potential outcomes within resistance types, under known directional restrictions.
- **In plain words**: The paper addresses a common problem in program evaluation: when people's choice to take a treatment is partly driven by hidden traits, it is hard to say how much the treatment really helps. The authors show how a particular kind of instrument, a variable that influences who gets treated without being tied to those hidden traits, can be used to produce upper and lower limits on the average effect. They say these limits can be computed in closed form, without assuming a specific statistical dependence structure or solving complex optimization problems.
- **Why it matters**: Bounding treatment effects when selection is driven by unobserved traits is a central concern in applied economics and policy evaluation, so a formula-based approach may be practically useful. The text does not report empirical applications or comparisons with existing bounds, so its practical advantage is not shown here.
- **Background needed**: - Average treatment effect (ATE): the average difference in outcomes if everyone versus no one received a treatment.
- Instrumental variable: a factor that nudges people toward or away from treatment but does not directly affect the outcome except through treatment.
- Potential outcomes: the outcome each person would have with and without treatment; only one is ever observed.
- Latent treatment resistance: an unobserved trait describing how reluctant someone is to take treatment, which can also relate to outcomes.
- Marginal treatment effect: the effect for people who are on the margin of switching into treatment as the instrument changes.
- Bounds (partial identification): a range of plausible values for the effect, used when the data cannot pin down a single number.
- Copula: a mathematical tool for describing how two variables are jointly related; the paper's approach avoids needing one. · level: research-level

<details><summary>Original abstract</summary>

We study instruments that are independent of latent treatment resistance but remain associated with potential outcomes within resistance type. Known directional restrictions then yield outer bounds on the average treatment effect. With continuous variation, the treated and untreated local instrumental variable components bound diagonal marginal responses and hence the marginal treatment effect from above or below. With discrete variation, average potential outcomes are additionally assumed to move in a known direction with resistance, extending local response bounds to the full population. The analytical bounds are explicit and require neither copula specification nor functional set optimization; an optional refinement imposes all observed discrete outcome levels.

</details>

### [Robust US climate migration projections from a multi-disciplinary model comparison](https://arxiv.org/abs/2612.15701)
*Tom Bearpark, Jordan Rosenthal-Kay, Nic Choquette-Levy et al.* · `econ.GN` · arXiv:2612.15701v1 · relevance 0.08

- **In one sentence**: A multi-approach intercomparison of causal-inference, agent-based, gravity and general-equilibrium models projecting temperature-driven US internal migration, with a decomposition of how much each source of disagreement contributes.
- **In plain words**: The paper asks how rising temperatures could shift where Americans live within the country. Four different modelling traditions from economics and related fields were run on the same question, and the authors combined their many model variants into one set of projections. They report that the approaches broadly agree that about half a million to two million people would move from hot states to cold ones over 25 years under roughly 2°C of warming, though they disagree on which states and routes carry the most movement.
- **Why it matters**: Climate-driven migration is a policy-relevant question, and the paper's finding that researcher choices add about as much uncertainty as the choice of modelling method is a useful caution for anyone reading single-model forecasts. Its broader significance depends on whether the proposed framework is adopted and extended, which the text only proposes rather than shows.
- **Background needed**: - Internal migration: people moving between regions within one country (here, US states).
- Causal inference: statistical methods that try to isolate the effect of one factor, such as temperature, on outcomes.
- Agent-based model: a simulation of many individual people or households following rules.
- Gravity model: a model in which flows between two places scale with their sizes and distance, adjusted for other factors.
- General equilibrium model: an economic model that tracks how prices and markets adjust together across the whole economy.
- Model ensemble: many model variants run together, so the spread of results shows uncertainty.
- Statistical uncertainty: the error from estimating parameters from limited data, which studies usually report; the paper argues that researcher choices add more. · level: research-level

<details><summary>Original abstract</summary>

How will climate change reshape migration patterns? Different disciplines answer this question with different modelling assumptions, and often reach divergent results. Here, we present a systematic intercomparison of four leading approaches to modelling climate migration: causal inference, agent-based, gravity, and general equilibrium. We introduce a conceptual framework that nests the four approaches as estimators of a common target, and use it to produce the first multi-approach ensemble projection of temperature-driven internal migration across U.S. states, built from over one hundred models per approach. Despite their structural differences, the approaches agree on the pattern and magnitude of warming-driven redistribution. Under roughly 2C of warming, climate change moves between half a million and two million people from hot states to cold ones over a 25-year horizon. However, the models disagree over which states and corridors carry them. Residual disagreement is dominated by researcher implementation choices: these contribute as much variance as the choice of approach and roughly twice as much as statistical uncertainty, the only source that studies conventionally report. Our framework offers a transparent, reproducible way to identify the characteristics of climate migration that are robust across modelling traditions. Like the intercomparison efforts that transformed climate and crop science, it can be extended to other regions, hazards beyond heat, and new modelling approaches.

</details>

## Economic theory

### [Social influence and collective wisdom in sequential estimation](https://arxiv.org/abs/2612.17048)
*Marina Kontalexi, Alexandros Gelastopoulos, Pantelis P. Analytis* · `cs.SI` · arXiv:2612.17048v1 · relevance 0.08

- **In one sentence**: A theoretical and experimental study showing that when people in a sequential estimation task see the running mean of earlier answers, the crowd converges to a unique equilibrium without losing accuracy, whereas showing the running median produces path-dependent equilibria and can degrade collective performance, with a proposed fix of excluding pure copiers from the displayed signal.
- **In plain words**: Groups often make numerical guesses one after another, and each person may see what earlier people said. This paper asks when that social information helps the group's average guess and when it hurts. The authors prove that showing the average keeps the group stable and no worse than independent guessing, while showing the middle value can lock the group into many different outcomes depending on the path taken, and they test this with an experiment covering 399 estimation tasks.
- **Why it matters**: Social influence is commonly blamed for undermining the "wisdom of crowds," and this work gives a formal account of when that happens in estimation. The proposed correction (leaving out people who just copied the signal) is a concrete, testable design change, though the text does not show how it works outside the reported experiment.
- **Background needed**: - Wisdom of crowds: averaging many independent estimates often beats individual estimates.
- Sequential estimation: each person answers after seeing some or all earlier answers.
- Mean vs. median: the mean is the arithmetic average; the median is the middle value when answers are sorted.
- Equilibrium: a state where, once reached, no one's response changes further under the rule.
- Path dependence: the final outcome depends on the order or history of earlier responses.
- Copying: some people simply adopt the displayed signal rather than blending it with their own belief. · level: research-level

<details><summary>Original abstract</summary>

Social influence is widely believed to undermine collective wisdom in sequential decision making, yet so far we lack a theoretical account of when it does so in estimation settings. Here, we develop a general framework for studying how the aggregate signal shown to people affects the accumulation of collective wisdom in sequential estimation. We prove that social systems displaying the mean of previous responses converge to a unique equilibrium, and collective performance is no worse than if people answered independently. By contrast, social systems displaying the median are path-dependent with a continuum of possible equilibria, the size of which depends only on the proportion of people who copy the signal. We test a set of new predictions for social systems displaying the median using data from a large-scale experiment on crowd wisdom covering 399 estimation tasks. We find that in settings where many people copy the observed median, the social system converges quickly to an equilibrium response and collective performance deteriorates substantially compared with independent responses. We then propose a simple correction that preserves both the social signal and collective performance, namely excluding from the displayed signal the responses of people who simply copied the signal. Our framework allows for arbitrary continuous rules by which people combine their own belief with the social signal and can be extended to other aggregation metrics.

</details>

### [Coarse Learning in Markov Decision Problems](https://arxiv.org/abs/2612.17088)
*Aviman Satpathy* · `econ.TH` · arXiv:2612.17088v1 · relevance 0.05

- **In one sentence**: The paper studies coarse Q-learning in finite communicating Markov decision processes, where a decision maker groups state-action pairs into similarity classes, and derives continuous-time learning dynamics whose steady states are smooth Markov valuation equilibria.
- **In plain words**: The paper asks how a decision maker who lumps similar situations together learns the value of her choices over time when each choice also changes which situations she meets next. The author derives equations for how her valuations and visit frequencies evolve, and reports that the resting points of these equations are the equilibria, which exist at every sensitivity level. The text also reports several examples: learning can settle, circle in a cycle, or be destabilized by greater patience, depending on the setup.
- **Why it matters**: It connects machine-learning-style reinforcement learning with bounded-rationality models in economics, where agents cannot distinguish every situation. The text does not say how it compares with existing equilibrium concepts or how the results would be applied, so its wider significance is uncertain from this summary alone.
- **Background needed**: - Markov decision process: a model where an agent picks actions in states, receives rewards, and moves to new states according to probabilities.
- Q-learning: a standard method where an agent learns a value for each state-action pair from experience.
- Coarse representation: grouping many state-action pairs into classes that share one valuation, so the agent cannot tell them apart.
- Steady state / equilibrium: a point where the learning dynamics stop changing; an attracting cycle is a repeating pattern the dynamics settle into instead.
- Discount factor ("patience"): how much future rewards count relative to present ones.
- Almost-sure convergence: learning reaches the claimed outcome with probability one. · level: research-level

<details><summary>Original abstract</summary>

We study coarse Q-learning in finite communicating Markov decision processes. A decision maker partitions state-action pairs into similarity classes and updates the chosen class's valuation using its realized reward and the discounted continuation value she assigns to the next menu. Her stochastic choices shape both the observations she pools today and the states she learns from tomorrow. We derive continuous-time dynamics for valuations and class visit frequencies. Their steady states are precisely the smooth Markov valuation equilibria, which exist at every finite sensitivity. In equilibrium, valuations guide choices, and each valuation equals the expected dynamic payoff conditional on choosing its class under the stationary state distribution those choices induce. As exploration vanishes, a rarely chosen class is assessed where the combined rarity of reaching a state and choosing the class is lowest. This can sustain both adoption and non-adoption of a profitable technology, since infrequent trials primarily reveal what the technology pays a novice. Under self-correcting feedback, as when overtime improves the performance of subsequent regular shifts, learning converges almost surely to a unique equilibrium. In a three-state economy, learning can instead approach a cycle almost surely despite a unique equilibrium. Greater patience can lower long-run reward and, in a two-state job market, destabilize a unique equilibrium and give rise to an attracting cycle. Even when the coarse representation admits the Bellman-optimal policy, learning with a more informative diagnostic can worsen patient outcomes by concentrating home visits on patients already in a flare, and a public benchmark can become less informative about the skills LLMs bring to training as an AI lab learns to fine-tune to it.

</details>

## Game theory and algorithmic economics

### [Policy Gradient Methods for Continuous-Time Linear Quadratic Games](https://arxiv.org/abs/2612.16431)
*Felix Th\"ommes, Lucas G\"unther, Karl Handwerker et al.* · `math.OC` · arXiv:2612.16431v1 · relevance 0.09

- **In one sentence**: The paper formulates vanilla, natural, and quasi-Newton policy gradient methods for continuous-time linear quadratic games, shows their stationary points coincide with feedback Nash equilibria, compares convergence and cost numerically, and builds counterexamples with saddle-induced divergence and attracting limit cycles in continuous time.
- **In plain words**: The paper studies how several decision-makers, each adjusting their strategy by following the slope of their own payoff, behave when they act continuously over time rather than in discrete steps. It sets up three versions of this gradient-following learning for a common class of games with linear dynamics and quadratic costs. The authors report that all three versions settle only at the stable balance points known as feedback Nash equilibria, compare their speed and computational cost numerically, and give examples where the learning fails to settle (it diverges or circles endlessly).
- **Why it matters**: The text claims that non-convergence seen in discrete-time games is not caused by discretizing time, which matters for anyone designing multi-agent learning systems. The text does not show how broadly this extends beyond the linear quadratic class studied, so the scope of that claim should be read with care.
- **Background needed**: - Game theory: a setting where several agents each choose actions to minimize their own cost, and a Nash equilibrium is a point where no one benefits from switching alone.
- Feedback strategy: a rule that picks actions based on the current state of the system, not a fixed plan.
- Policy gradient: a learning method that nudges a strategy's parameters in the direction that improves its payoff.
- Linear quadratic model: linear system dynamics with costs that are quadratic (squared-error-like) in states and actions.
- Continuous time: changes are modeled as flowing differential equations rather than discrete steps.
- Stationary point, saddle point, limit cycle: points where the learning stops moving, points that are stable in some directions and unstable in others, and closed loops the dynamics can repeat forever.
- Natural and quasi-Newton gradients: variants that rescale the slope using curvature-related information to change speed and stability. · level: research-level

<details><summary>Original abstract</summary>

This paper presents the vanilla, natural, and quasi-Newton policy gradients for continuous-time linear quadratic games, providing the first formulation of gradient-based adaptation in this setting. We show that all variants share exactly the set of feedback Nash equilibria as their stationary points and complement the theory with a numerical comparison of convergence rates and computational costs. We further construct counterexamples exhibiting saddle-induced divergence and attracting limit cycles known from discrete-time games, demonstrating that such non-convergent phenomena are not artifacts of temporal discretization but inherent to multi-agent gradient-based learning itself.

</details>

### [Don't Differentiate Your Future Self: Deep Learning with Best-Response Gradients for a Markov Perfect Equilibrium](https://arxiv.org/abs/2612.15847)
*Mahdi Ebrahimi Kahou, Lilia Maliar* · `econ.GN` · arXiv:2612.15847v1 · relevance 0.07

- **In one sentence**: The paper uses neural networks trained with a "best-response gradient," which treats the future self's investment rule as fixed, to compute Markov perfect equilibria of an optimal growth model with quasi-geometric discounting and a related fish-war dynamic game.
- **In plain words**: The paper looks at a planning problem where a series of "selves" (today's you and future you, or successive decision-makers) each want different things, so they play a game against one another. Computing the stable outcome of that game has been hard for about 25 years. The authors combine a particular training method for neural networks with the observation that neural networks tend to learn smooth patterns first, and report that this recovers known closed-form solutions where they exist.
- **Why it matters**: The text claims the method matches known solutions and avoids the oscillations that standard polynomial and spline methods show, and it reports similar results on a second game, the fish war. Its wider significance beyond these two test models is not established in the text, so the impact is best judged after checking the full paper.
- **Background needed**: - Markov perfect equilibrium: a stable outcome in a repeated game where each player responds optimally to others' current strategies.
- Quasi-geometric (hyperbolic-style) discounting: a way of modeling people who value the near future much more than the distant future, so their preferences shift over time.
- Euler equation: a condition from optimal planning saying that the marginal cost and marginal benefit of saving or investing balance out.
- Best-response gradient: a training update that holds the other selves' behaviour fixed, as each self does when choosing its own move.
- Spectral bias: the tendency of neural networks to fit smooth, low-frequency patterns before fine detail.
- Polynomials, Chebyshev polynomials and splines: standard mathematical function families used to approximate solutions; the paper reports they oscillate in this setting.
- Fish war: a classic game-theory model of several parties competing over a shared renewable resource. · level: research-level

<details><summary>Original abstract</summary>

The optimal growth model with quasi-geometric discounting, as a dynamic game, has resisted reliable computation for a quarter century. We solve it with two ingredients, the best-response gradient and the spectral bias of neural networks. The equilibrium condition, a generalized Euler equation, contains the future self's marginal propensity to invest, the term that reflects the game between the selves. In minimizing the residual of this equation, the best-response gradient takes this term as given, as the current self does. It recovers the closed-form solution where one exists. Ordinary and Chebyshev polynomials and splines oscillate, while neural networks do not, due to their spectral bias. We show the same results hold in another dynamic game, the great fish war.

</details>

## Mathematical finance

### [Exact Simulation of the SABR Model: The General Case](https://arxiv.org/abs/2612.15979)
*Haodong Gao, Siyi Wang* · `q-fin.RM` · arXiv:2612.15979v1 · relevance 0.08

- **In one sentence**: The paper gives an exact Monte Carlo sampling method for the SABR stochastic volatility model under general parameters (with absorbing or reflecting boundary at zero), extending the earlier exact method of Cai et al. (2017) that covered only beta=1 or rho=0.
- **In plain words**: The SABR model is a standard formula for how prices and their volatility move together in interest rate and currency markets, and traders simulate it on computers to measure risk. Until now, there was no way to draw sample paths from it exactly for most settings, so simulations relied on approximations. This paper develops an exact sampling scheme for general parameter values by deriving a transform of the needed probability distribution from the solution of a second-order differential equation.
- **Why it matters**: Exact simulation removes approximation bias from risk and pricing calculations that rely on simulated paths, which matters for practitioners. The paper also quantifies the small errors that are usually ignored in exact-simulation work and states that their combined effect can be made arbitrarily small; the text does not show how large these errors are in practice beyond the numerical experiments it reports.</why>
<parameter name="background">- SABR model: a stochastic volatility model in which an asset's price and its volatility are both random and correlated, widely used in interest rate and currency options.
- Monte Carlo simulation: estimating quantities by generating many random sample paths on a computer.
- Exact simulation: drawing samples whose distribution matches the model exactly, rather than through a discretized approximation.
- Elasticity beta and correlation rho: parameters controlling how volatility depends on price and how price and volatility move together.
- Boundary at zero: the model's volatility or price can reach zero; the absorbing boundary stops there, the reflecting boundary bounces back.
- Fourier-Laplace transform: a mathematical tool that converts a distribution into a function that is easier to work with; the sampling is built on it.
- Second-order ODE: an ordinary differential equation involving second derivatives, whose exact solution gives the transform.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The stochastic alpha-beta-rho (SABR) model is widely used in interest rate and foreign exchange markets, where practitioners rely on Monte Carlo simulation for risk management and model calibration. The exact simulation of the SABR model has remained an open problem for over two decades since its introduction by Hagan et al. (2002). Cai et al. (2017) proposed an exact simulation method when the elasticity $\beta=1$ or the correlation $\rho=0$; otherwise, their method serves as an interesting approximation. In this paper, we provide a complete solution to this problem by developing an exact simulation method under general parameter settings, with either the absorbing or the reflecting boundary condition at zero. We construct a Fourier-Laplace transform of the conditional distribution function required for sampling and derive an exact formula for the resulting transform by solving a second-order linear ordinary differential equation (ODE). We quantify various sources of error that are conventionally treated as negligible in the exact simulation literature, and theoretically show that their combined effect can be easily made arbitrarily small. The numerical experiments demonstrate that our method outperforms other competing simulation methods when the exact simulation of the SABR model has previously been unavailable.

</details>

### [Robust Stochastic Optimization in Diffusion Markets](https://arxiv.org/abs/2612.16151)
*Jaehyun Kim, Hoi Ying Wong* · `q-fin.MF` · arXiv:2612.16151v1 · relevance 0.08

- **In one sentence**: A unified framework for robust stochastic optimization in diffusion markets under nondominated model uncertainty, covering regular and singular controls, stopping, and path-dependent objectives, with a saddle-point characterization and an application to robust consumption and investment with shortfall aversion.
- **In plain words**: This paper studies how to make the best investment and spending decisions when you are not sure which probability model describes how prices move. The authors build one general method that covers many kinds of decisions, such as trading in discrete or continuous amounts, choosing when to stop, and objectives that depend on the whole price path. They show that the worst-case outcome can be paired with a best strategy, forming a stable "saddle point," and they apply this to consumption and investment where falling short of a target is penalized.
- **Why it matters**: Robust decision-making under model uncertainty matters for finance and risk management, where any single model may be wrong. The text does not say how the results would be used in practice, and its main technical conditions (the Continuum Hypothesis or a càdlàg volatility assumption) are set-theoretic and specialised, so the scope of applicability beyond the stated settings is unclear.
- **Background needed**: - Diffusion market: asset prices modelled as continuous random motion (like Brownian motion), with a volatility parameter.
- Model uncertainty: not knowing which probability law governs prices; a set of candidate laws is considered instead.
- Nondominated set of laws: a family of models with no single reference model that dominates all of them.
- Robust optimization: choosing the strategy that does best against the worst model in the family.
- Regular vs singular control: small continuous adjustments versus lump-sum interventions (e.g., instant trades).
- Stopping problem: deciding the optimal time to act or exit.
- Saddle point: a strategy and a worst-case model such that neither can improve by unilateral change.
- Shortfall aversion: penalizing outcomes that fall below a target level.
- Continuum Hypothesis: a standard but unprovable-from-ZFC set-theory assumption used here as a technical tool. · level: research-level

<details><summary>Original abstract</summary>

We develop a unified framework for solving a broad class of robust stochastic optimization problems in diffusion markets with nondominated model uncertainty. The framework accommodates regular and singular controls, stopping decisions, and path-dependent objectives and constraints. We characterize the robust value and identify a saddle point consisting of an optimal strategy and a worst-case law. A common strategy construction allows the method to accommodate different objectives, control structures, and pathwise admissibility requirements under suitable conditions. The required aggregation is established under either the Continuum Hypothesis or a c\`adl\`ag volatility assumption. We apply the framework to robust consumption and investment with shortfall aversion, with and without discounting.

</details>

## Financial markets

### [Asymmetric Information-Based Stock Trading Statistical Modeling and Data Analysis: An Information Transmission Approach](https://arxiv.org/abs/2612.16128)
*Yuan Zhao, Atah Abdi, Ali Abdi* · `eess.SP` · arXiv:2612.16128v1 · relevance 0.15

- **In one sentence**: The paper proposes an information transmission framework that treats daily information-event states as channel inputs and buy/sell order counts as outputs, defining new parameters for estimating event types and information content, and applies it to 17 years of data on over 500 US stocks alongside the standard probability of informed trading (PIN).
- **In plain words**: Some traders act on private information that others do not have, which can make markets less fair. Existing methods estimate how often such informed trading happens, but they say little about what kind of news hits the market on a given day. This paper models each trading day as a hidden information state that shows up in the counts of buy and sell orders, and then measures how reliably those counts reveal the type of event.
- **Why it matters**: The approach aims to add day-level detail to a widely used measure of information asymmetry, which may help researchers and market overseers characterize informed trading more precisely. The text reports trends and relations with PIN across a long dataset, but it does not show how much the new parameters change practical conclusions, so their usefulness is still for the reader to judge.
- **Background needed**: - Informed trading: buying or selling by people who know something the wider market does not.
- Information asymmetry: when some participants know more than others, which can undermine fairness.
- PIN (probability of informed trading): a standard statistic estimating the share of trades driven by private information, usually fitted to daily buy and sell order counts.
- Information transmission/channel: an engineering-style idea, borrowed from communication theory, where a hidden input is sent through a channel and a noisy output is observed; the paper asks how well the output reveals the input.
- Estimation and inference from order counts: the paper infers hidden daily event types from observable trade counts. · level: research-level

<details><summary>Original abstract</summary>

Informed trading, where some participants act on private information unavailable to others, creates information asymmetries that undermine fairness in financial markets. Several models have been developed to estimate the probability of informed trading (PIN) from trading data. While PIN quantifies the fraction of trades based on private information, it does not offer detailed insights on daily information events. In this paper, we introduce an information transmission framework to model and analyze informed trading. Within this framework, the transmission channel inputs are the underlying states of information events on trading days, while its outputs are the number of buy and sell orders. We define and calculate two parameters that shed more light on informed trading: the probability of correct estimation of various information event types and the amount of information about the event types that can be inferred from the number of buy and sell orders. Using seventeen years of trading history of over five hundred US stocks, we calculate these parameters and explore their trends, as well as their possible relations with PIN. The results demonstrate that the introduced approach complements and expands the existing methods for better understanding and characterizing information asymmetry and informed trades in financial markets.

</details>

### [Portfolio Selection Forecasts Are a Belle Art, Not Economics or Finance](https://arxiv.org/abs/2612.15702)
*Victor Olkhov* · `econ.GN` · arXiv:2612.15702v1 · relevance 0.09

- **In one sentence**: The paper argues that Markowitz portfolio variance holds only under constant trade volumes, derives a market-based variance with random volumes, and claims that reliable forecasts of portfolio risk need predictions of higher statistical moments of trades and macroeconomic variables that are largely unavailable.
- **In plain words**: Investors often choose portfolios by estimating how much their value might swing, and the classic formula for this assumes a simplified picture of trading. This paper argues that the formula only fits when the number of shares traded in each step is roughly fixed, and it derives a version that allows trading volumes to vary randomly. The author then contends that predicting these risks would require forecasts of several deeper statistical properties that are hard to obtain, so portfolio choice rests more on judgment than on solid economic forecasting.
- **Why it matters**: Mean-variance portfolio selection is the standard textbook tool in finance, so questioning when its risk measure applies matters for how it is used in practice. The text gives only the abstract-level claims, so how strong the argument is, and whether the proposed alternative works in practice, cannot be judged from it alone.</why>
<parameter name="background">- Portfolio variance: a standard measure of how much the value of a set of investments can fluctuate, usually built from each asset's volatility and how the assets move together.
- Markowitz portfolio selection: the classic approach (1950s) of picking a mix of assets that balances expected return against variance.
- Statistical moments: summary properties of a distribution. The mean is the first moment, variance the second, skewness the third, and kurtosis (how fat the tails are) the fourth.
- Trade volume: the number of shares or units exchanged in a trade; here it is treated as random rather than fixed.
- Macroeconomic variables: broad economy-wide quantities such as inflation, interest rates, or growth.</background>
<difficulty>research-level</difficulty>
</invoke>

<details><summary>Original abstract</summary>

We discuss three obstacles that forbid deriving economically justified forecasts of portfolio variance and risks and thus bar optimal portfolio selection. 1. We show that Markowitz's variance describes the portfolios traded at the exchange only in the approximation of constant volumes of consecutive trades. We derive the market-based variance that accounts for random volumes of consecutive trades. 2. We show that the measure of risks that actual future returns and variances may deviate from their current forecasts depends on the predictions of up to 4th statistical moments of values and volumes of successive trades with portfolio securities. 3. We explain that the assessments of these market risks depend on corresponding forecasts of up to the 4th statistical moments of macroeconomic variables, which are almost absent. That essentially limits the econometric basis and theoretical economic rationale of the predictions of portfolio variance and market risks. Without econometrically and economically justified forecasts of market risks, optimal portfolio selection becomes more of an investment artwork of empirical anticipations and AI methods.

</details>

## Signal processing

### [Improving Noise Robustness in Frame-Potential-Based Graph Signal Sampling](https://arxiv.org/abs/2612.16814)
*Jana M. Hauer, Michael T. Schaub Vincent P. Grande* · `eess.SP` · arXiv:2612.16814v1 · relevance 0.17

- **In one sentence**: The paper proposes two noise-aware node-sampling strategies (pruning low-energy nodes before greedy normalized frame-potential optimization, and a noise-dependent penalty on node weights) for reconstructing bandlimited graph signals, and extends the framework to edge sampling on simplicial complexes.
- **In plain words**: When you only measure a signal at a few points on a network, such as sensors in a graph, the choice of which points to measure strongly affects how well you can rebuild the full signal, especially when measurements are noisy. This paper points out that a common selection rule favors weak measurements, which makes it fragile under noise. The authors propose two ways to balance keeping measurements spread out against keeping them strong enough, and report improved reconstruction over the standard normalized method in low- and high-noise settings on synthetic and real data.
- **Why it matters**: Choosing which nodes to measure is a practical problem for sensor networks and similar settings where measurements are costly and noisy. The text claims gains over a normalized baseline, but the size and consistency of those gains cannot be judged from this summary alone.
- **Background needed**: - Graph: a set of nodes (points) connected by edges, such as sensors linked by communication links.
- Graph signal: a set of values, one per node, such as temperature readings at each sensor.
- Bandlimited signal: a smooth signal that varies slowly across the graph and can be described by a few basic patterns.
- Sampling and reconstruction: measuring the signal at a subset of nodes and estimating the rest.
- Frame potential: a score measuring how close to orthogonal (non-redundant) a set of measurements is; lower is more spread out.
- Row norm / energy: how strong an individual measurement is; the frame potential alone favors weak measurements.
- Submodular function: a diminishing-returns property that allows a simple greedy selection with provable approximation guarantees.
- Simplicial complex: a generalization of graphs that also includes higher-order structures such as triangles, used here for flows on edges. · level: research-level

<details><summary>Original abstract</summary>

Graph signal processing (GSP) extends classical signal-processing tools to data on irregular domains. A central problem in GSP is the reconstruction of a bandlimited graph signal based on its values on a small subset of nodes. The quality of this reconstruction depends critically on which nodes are sampled, and a common strategy for selecting the nodes is to minimize the frame potential (FP) of the sampled rows of the bandlimited graph Fourier basis. This promotes near-orthogonal measurements. However, the FP also decreases with row norm, so it is biased toward low-energy measurements, which makes reconstruction more sensitive to noise. Normalizing the rows removes this bias, but it also discards row energy, which directly governs reconstruction error under noise. In this work, we start from the mean-squared reconstruction error under additive noise, and propose two noise-aware sampling strategies that balance measurement orthogonality against measurement energy. First, a pruning strategy removes low-energy nodes before greedy optimization of the normalized FP (NFP). Second, we introduce a penalty-based approach that adjusts node weightings according to the noise level. Both objectives remain submodular and can therefore be greedily optimized with approximation guarantees. Across benchmark experiments on synthetic and real-world data, we show how our methods can improve reconstruction accuracy over normalized FP in low- and high-noise regimes. In addition, we extend the framework to edge sampling for flows on simplicial complexes.

</details>

### [HumaRadar: A High-Fidelity Differentiable Millimeter-Wave Radar Simulator for Human Sensing](https://arxiv.org/abs/2612.15604)
*Runnan Si, Raied Caromi, Samuel Berweger et al.* · `eess.SP` · arXiv:2612.15604v1 · relevance 0.12

- **In one sentence**: HumaRadar is a differentiable, physics-inspired mmWave radar simulator calibrated on NIST's large-array (64 transmit, 256 receive) human-sensing datasets, using regional material-parameter tuning to match simulated heatmaps and echo energy.
- **In plain words**: Radar that senses people can produce useful data without a camera, but collecting high-resolution radar recordings needs costly, complicated hardware. This paper builds a computer simulator that generates synthetic radar signals for people, and tunes it against real measurements from a large antenna array so the fake data looks and behaves like the real thing.
- **Why it matters**: Simulation could ease the shortage of radar training data for human sensing, which matters for privacy-sensitive or low-visibility settings. The reported gains (7.6% and 16.8% better heatmap correlation over the strongest baselines on two datasets) are measured results on the authors' own data, so their broader significance is still unclear.
- **Background needed**: - mmWave radar: short-wavelength radio waves that bounce off objects; used to detect people and motion without images.
- Antenna array: many small antennas whose combined signals give finer spatial detail; more antennas generally means sharper radar images.
- Bistatic: transmitter and receiver are placed at separate locations.
- Heatmap: a 2D map showing where reflected radar energy comes from.
- Echo energy: the strength of the reflected signal.
- Simulator calibration: adjusting model settings (here, material properties of body regions) so simulated output matches real measurements.
- Differentiable: the simulator can be used in gradient-based optimization, so its settings can be tuned automatically.
- Cross-subject evaluation: testing on people not seen during calibration, to check generalization. · level: research-level

<details><summary>Original abstract</summary>

Millimeter-wave (mmWave) radar enables reliable human sensing in settings where camera use is constrained by limited visibility or privacy concerns. However, collecting high-resolution radar data requires expensive, complex hardware, making large-scale acquisition challenging. Simulation offers a scalable way to address this shortage, but its fidelity depends on accurate modeling and calibration with high-quality real measurements. The National Institute of Standards and Technology (NIST) developed a bistatic radar platform with 64 transmit and 256 receive antennas and collected two high-resolution human sensing datasets. To our knowledge, its physical receive array is the largest publicly reported for such datasets, with approximately 5.3 times the previous maximum antenna count. Using these datasets, we develop HumaRadar, a high-fidelity, physics-inspired and differentiable mmWave radar simulator that can accurately synthesize radar signals for large antenna arrays. To reproduce both the spatial structure and strength of human reflections, we introduce a calibration strategy that optimizes regional material parameters by jointly matching simulated and measured spatial heatmaps and echo energy. Cross-subject evaluation on the Walking and Gesture datasets shows that HumaRadar improves average heatmap correlation by 7.6% and 16.8%, respectively, while reducing absolute echo energy error by 8.3% and 16.8% over the strongest evaluated baselines. Demo videos and more technical details are in supplementary materials. Project repository: https://github.com/Pervasive-Intelligence-Lab/humaradar-project

</details>

## Audio and speech

### [Adapting Speech Foundation Models for Target-Speaker ASR via Prefix-Based Enrollment-Mixture Attention](https://arxiv.org/abs/2612.17066)
*Yushi Wang, Xiaobin Rong, Zeyan Song et al.* · `eess.AS` · arXiv:2612.17066v1 · relevance 0.08

- **In one sentence**: FAME adapts pretrained speech foundation models for target-speaker ASR by prepending enrollment speech frames to mixture frames and reusing pretrained self-attention (PEMA) without new parameters, with a frozen LLM decoder and a transcript-based speaker error rate.
- **In plain words**: The paper looks at how to make a speech model transcribe one chosen person when several people talk at once. The user supplies a short sample of that person's voice, and the system uses it to pick out their words from the mixture. The authors found that WavLM, a model trained mainly on sound rather than text, did best among the four models they compared, and that the pretrained models needed adapting rather than being used as-is.
- **Why it matters**: Picking out one speaker in a crowded conversation is a practical problem for meeting transcription and voice assistants. The paper reports competitive results on real meeting data (AMI-SDM and NOTSOFAR-1), but the text does not establish how it compares with the best existing systems beyond the listed tests, so its wider significance is uncertain.
- **Background needed**: - Speech foundation model (SFM): a large neural network pretrained on lots of audio, later adapted to specific tasks.
- Target-speaker ASR (TS-ASR): speech recognition that transcribes only a named or enrolled speaker in a mixture.
- Enrollment: a short sample of the target speaker's voice given to the system as a reference.
- Self-attention: the mechanism that lets each part of an input look at other parts; here it is reused so enrollment and mixture audio can interact.
- Frozen LLM decoder: a large language model that turns speech representations into text, with its own weights left unchanged.
- WER (word error rate): share of words transcribed wrongly; SER (speaker error rate), introduced here, measures whether the wrong speaker was transcribed.
- Probing: testing what information is present in frozen representations without further training. · level: research-level

<details><summary>Original abstract</summary>

Target-speaker automatic speech recognition (TS-ASR) requires a model to identify a designated speaker and recognize their speech within an acoustic mixture. Adapting speech foundation models (SFMs) for TS-ASR has largely focused on designing intricate conditioning modules, while overlooking a fundamental question: what makes a pretrained SFM inherently suitable for TS-ASR? To investigate this, we propose FAME (Foundation model Adaptation for Enrollment-Mixture Encoding), a straightforward and effective framework for adapting an SFM to produce target-speaker-conditioned representations for transcription by a frozen large language model decoder. Its core mechanism, Prefix-based Enrollment-Mixture Attention (PEMA), prepends enrollment frames to mixture frames and repurposes the pretrained self-attention layers for bidirectional cross-sequence interaction, leveraging pretrained speech modeling capabilities without introducing any new parameters. We systematically compare four speech foundation models across acoustically self-supervised (HuBERT, WavLM) and text-supervised (Whisper, AuT) paradigms. Notably, WavLM consistently outperforms the other backbones--including Whisper--under different conditioning methods. Probing and adaptation experiments further show that frozen representations perform poorly, highlighting the importance of adapting pretrained speech modeling capabilities to the target task. We also introduce a transcript-based speaker error rate (SER) to complement word error rate (WER) in assessing target-speaker selection. On LibriMix and LibriSpeechMix, FAME-WavLM achieves an overall WER of 4.64% and SER of 0.45%, with the lowest WER across all six test conditions among the evaluated systems. Further evaluation on AMI-SDM and NOTSOFAR-1 demonstrates competitive performance on real-world meeting transcription.

</details>

### [MT-Sidon: Speaker-Activity-Guided Joint Target Speech Extraction and Restoration](https://arxiv.org/abs/2612.16446)
*Wataru Nakata, Yuki Saito, Hiroshi Saruwatari* · `cs.SD` · arXiv:2612.16446v1 · relevance 0.06

- **In one sentence**: MT-Sidon extends the Sidon speech restoration model with speaker-activity guidance from a diarization model and speaker kernels, so it can extract and clean one speaker's track per forward pass from multi-speaker monaural recordings.
- **In plain words**: Recordings made in everyday settings often mix several people talking, with noise and poor audio quality, and the number of speakers is usually unknown. This paper proposes a system that uses estimates of when each person is speaking to pull out and clean up one speaker's voice at a time. The authors report competitive results on cleaning single-speaker audio and improved results on extracting voices from multi-speaker conversations.
- **Why it matters**: Clean per-speaker audio is a practical bottleneck for training spoken dialogue models, so a tool that produces it from messy real-world recordings could be useful. The text does not give details on how large or consistent the gains are, so the practical impact is not yet clear.
- **Background needed**: - Speech separation: splitting a mixed recording into individual speakers' voices.
- Speech restoration: removing noise, reverberation and distortion so audio sounds clean.
- Diarization: a model that estimates who is speaking when in a recording.
- Target speech extraction: isolating one chosen speaker from a mixture, guided by side information such as speaking times.
- Monaural audio: a single-channel recording, with no separate microphones to help split voices.
- Spoken dialogue models: AI systems that converse by speech and need clean training audio. · level: research-level

<details><summary>Original abstract</summary>

Spoken dialogue models need clean per-speaker audio. Collecting such data from in-the-wild monaural audio is challenging. This is because not only is the speech degraded, but the number of speakers is also often unknown. To acquire per-speaker clean audio from such recordings, we need a separation and restoration model that is robust to in-the-wild recordings with an unknown number of speakers. To this end, we propose MT-Sidon. MT-Sidon extends the speech restoration model Sidon to speaker-activity-guided joint target speech extraction and restoration, with the speaker activity estimated by a diarization model. To achieve this, we use speaker kernels that condition the restoration model on the estimated activity to restore one speaker's track per forward pass. We evaluated MT-Sidon on tasks ranging from single-speaker restoration to speech extraction from multi-speaker conversations. The results show competitive performance on single-speaker restoration and improved performance on speech extraction from multi-speaker conversations.

</details>

## Control systems

### [Distributed Proximal Parameterized Optimization with Applications to Safe Distributed Control](https://arxiv.org/abs/2612.15790)
*Sze Zheng Yong, Tarun Pati* · `math.OC` · arXiv:2612.15790v1 · relevance 0.10

- **In one sentence**: A continuous-time distributed algorithm, built on contraction theory, for parameterized constraint-coupled optimization that claims constraint satisfaction, efficient communication, and exponential convergence even as parameters change, applied to safe distributed control and simulated on a multi-agent coordination task.
- **In plain words**: This paper proposes a way for many interconnected agents, such as robots or controllers in a networked system, to jointly pick the best action while obeying shared safety limits. Each agent works mostly from local information and exchanges messages with neighbors. The authors report that the method keeps the limits satisfied, converges quickly to the optimal answer even when the problem's settings change, and is tested in simulation on a multi-agent coordination example.
- **Why it matters**: Safe coordination of many networked systems is a practical need, and the paper aims to handle changing conditions without temporarily violating limits. The text only supports simulation results on one example, so how well it generalizes to real systems is not established here.
- **Background needed**: - Constraint-coupled optimization: finding the best choice for each agent when their limits are linked together (for example, shared resources or safe distances).
- Distributed algorithm: a procedure where agents compute using local data and communicate only with neighbors, rather than through a central controller.
- Parameterized / time-varying problem: the goal or limits change over time, so the solution must keep tracking a moving target.
- Continuous-time: the algorithm is described as an ongoing differential equation rather than discrete update steps.
- Contraction theory: a stability tool showing that trajectories from different starting points converge together at an exponential rate.
- Exponential convergence: the error shrinks by a fixed fraction per unit time, so it approaches zero quickly. · level: research-level

<details><summary>Original abstract</summary>

This work presents a novel distributed algorithm for solving parameterized constraint-coupled optimization problems in continuous time. Our approach, based on contraction theory, guarantees constraint satisfaction with continuous solutions, maintains efficient communication, and achieves exponential convergence arbitrarily close to the optimal solution, even when parameters change rapidly. We also apply our algorithm to safe distributed control problems, ensuring both safety and optimal performance while the system states evolve continuously. Furthermore, our method can be seen as a new distributed and violation-free approach for a class of time-varying convex optimization problems in networked systems. Simulations of a safe coordination problem in a multi-agent system demonstrate the effectiveness and efficiency of our proposed approach.

</details>

### [Asymptotically Optimal Sampling Grids for Bilinear Control Systems with Application to Open Quantum Systems](https://arxiv.org/abs/2612.16753)
*Leonardo J. Colombo, Asier Ibeas, Pedro Balaguer* · `math.OC` · arXiv:2612.16753v1 · relevance 0.07

- **In one sentence**: Derives asymptotically optimal non-uniform time grids for piecewise-constant controls in multivariable bilinear systems, gives the sharp N^{-2} excess-cost coefficient, and applies the results to Hamiltonian-controlled Lindblad (open quantum) systems with a numerical qubit example.
- **In plain words**: The paper studies how to best split a fixed time window into a limited number of control pulses when steering a system whose response depends on its own state, such as a quantum bit losing energy to its environment. It shows that near a smooth optimum, the best time slots become finer in regions where the control changes quickly, and it gives the exact shape of that fine-grained distribution. A numerical test on a damped qubit is reported as consistent with the predicted law.
- **Why it matters**: Choosing where to place control switches efficiently matters for quantum hardware and other engineered systems where each switch has a cost. The text does not compare this to existing methods or report applications beyond the single qubit example, so its wider practical reach is unclear from the abstract alone.
- **Background needed**: - Bilinear control system: a system whose dynamics are a state-dependent drift plus a control input multiplied by the state.
- Piecewise-constant control: the control is held fixed on each time interval, then switched; N is the maximum number of intervals.
- Sampling grid: the set of switching times that divide the time window into those intervals.
- Excess cost: how much worse a given design is than the best possible; here it scales as N^{-2}.
- Second-order coercivity: a curvature condition guaranteeing the optimum is well-behaved (a clear bowl shape around it).
- Bang-bang control: optimal controls that switch abruptly between extreme values.
- Lindblad system: the standard equation for an open quantum system exchanging energy with its environment; a completely positive, trace-preserving map is a physically valid evolution of a quantum state. · level: research-level

<details><summary>Original abstract</summary>

We study asymptotically optimal sampling grids for multivariable bilinear systems with piecewise-constant controls on at most $N$ intervals. Near a smooth interior minimizer, under second order coercivity and a nondegeneracy condition on the control derivative, near optimal grids refine endogenously with maximum cell length $O(N^{-2/3})$. Their cell densities converge strongly in $L^1$ to a density proportional to the cube root of the squared control derivative weighted by the local part of the reduced Hessian. This density determines the sharp leading coefficient of the $N^{-2}$ excess cost. Under joint regularity and coercivity, these results extend to free terminal time. Finite bang-bang optima admit exact representations, and we establish local switching time stability on prescribed patterns. For Hamiltonian controlled Lindblad systems with fixed dissipators, each constant pulse generates an exact completely positive, trace-preserving map. Numerical experiments for a dissipative qubit support the predicted asymptotic law and provide evidence consistent with the second order coercivity assumptions.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 36 | 36 | 2 |
| Differential geometry | 40 | 40 | 2 |
| Partial differential equations | 61 | 61 | 2 |
| Harmonic analysis | 41 | 41 | 2 |
| Complex analysis | 15 | 15 | 2 |
| Operator algebras and spectral theory | 23 | 23 | 2 |
| Algebra | 29 | 29 | 2 |
| Representation theory | 17 | 17 | 2 |
| Number theory | 37 | 37 | 2 |
| Algebraic geometry | 27 | 27 | 2 |
| Topology | 18 | 18 | 2 |
| Dynamical systems | 25 | 25 | 2 |
| Combinatorics | 77 | 77 | 2 |
| Numerical analysis | 22 | 22 | 2 |
| Logic and foundations | 7 | 7 | 2 |
| Mathematical physics | 40 | 40 | 2 |
| Optimization and control | 60 | 59 | 2 |
| Statistics theory | 15 | 15 | 2 |
| Statistical methods and applications | 43 | 43 | 2 |
| AI industry news | 49 | 44 | 5 |
| Model architectures and training | 54 | 54 | 2 |
| Machine learning theory | 9 | 9 | 2 |
| Large language models | 64 | 64 | 2 |
| Computer vision | 186 | 186 | 2 |
| Reinforcement learning | 29 | 29 | 2 |
| AI safety and alignment | 42 | 42 | 2 |
| Interpretability | 9 | 9 | 2 |
| AI for mathematics | 7 | 7 | 2 |
| Robotics and embodied AI | 95 | 95 | 2 |
| Security and cryptography | 54 | 54 | 2 |
| Algorithms and complexity | 24 | 24 | 2 |
| Programming languages and formal methods | 14 | 14 | 2 |
| Systems and networking | 66 | 66 | 2 |
| Human-computer interaction | 33 | 33 | 2 |
| Information theory | 28 | 28 | 2 |
| High-energy theory and gravity | 100 | 100 | 2 |
| Statistical physics | 33 | 33 | 2 |
| Condensed matter | 71 | 71 | 2 |
| Particle physics | 79 | 79 | 2 |
| Nuclear physics | 17 | 17 | 2 |
| Quantum information and computing | 122 | 122 | 2 |
| Optics and atomic physics | 31 | 31 | 2 |
| Fluids and plasma | 24 | 24 | 2 |
| Biological physics | 4 | 4 | 2 |
| Climate, atmosphere and Earth | 14 | 14 | 2 |
| Cosmology | 31 | 31 | 2 |
| Galaxies | 53 | 53 | 2 |
| Exoplanets and planetary science | 21 | 21 | 2 |
| High-energy astrophysics | 31 | 31 | 2 |
| Stars and the Sun | 36 | 36 | 2 |
| Chemical physics | 19 | 19 | 2 |
| Materials science | 37 | 37 | 2 |
| Soft matter and polymers | 9 | 9 | 2 |
| AI for chemistry and materials | 20 | 20 | 2 |
| Biochemistry | 41 | 36 | 2 |
| Pharmacology and drug discovery | 16 | 11 | 2 |
| Computational and systems biology | 158 | 153 | 2 |
| Neuroscience | 155 | 149 | 2 |
| Genetics and genomics | 60 | 55 | 2 |
| Cell and molecular biology | 123 | 117 | 2 |
| Immunology and microbiology | 133 | 127 | 2 |
| Cancer biology | 44 | 38 | 2 |
| Ecology and evolution | 73 | 67 | 2 |
| Plant biology | 35 | 30 | 2 |
| Bioengineering and synthetic biology | 42 | 37 | 2 |
| Mathematical biology (arXiv) | 16 | 16 | 2 |
| Epidemiology | 25 | 20 | 2 |
| Infectious diseases | 17 | 11 | 2 |
| Public and global health | 18 | 13 | 2 |
| Psychiatry and neurology | 39 | 33 | 2 |
| Oncology | 5 | 3 | 0 |
| Health informatics and medical AI | 17 | 11 | 2 |
| Econometrics and applied economics | 13 | 13 | 2 |
| Economic theory | 10 | 9 | 2 |
| Game theory and algorithmic economics | 11 | 11 | 2 |
| Mathematical finance | 8 | 8 | 2 |
| Financial markets | 15 | 15 | 2 |
| Signal processing | 39 | 39 | 2 |
| Audio and speech | 12 | 12 | 2 |
| Control systems | 46 | 46 | 2 |

<!-- {% endraw %} -->
